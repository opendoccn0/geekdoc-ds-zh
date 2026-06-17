
# 量子化学的 Python 全栈编程指南

## 前言

Python在科学计算和数值数据处理领域已被广泛采用。尽管如此，关于Python在量子化学计算方面的能力，仍存在一些固有的刻板印象。有人认为Python效率低下，只适用于玩具项目，无法与编译型语言竞争。还有人认为Python的并行性能较差。这些观点既有真实的一面，也有不准确之处。

由于其解释型语言的特性，Python在执行基本操作时需要额外的工作负载，这使得它在某些场景下比C++和Fortran等编译型语言更慢。然而，解释型执行并非影响量子化学程序性能的唯一因素。在许多场景中，硬件、操作系统以及编程语言的特性也会影响程序的执行速度。此外，在计算密集型场景中，Python提供了丰富的库和工具，可以提升Python程序的性能，使其有可能达到与编译型语言编写的程序相当的速度。在本书中，我们将分析影响Python程序性能的各种因素，并展示优化Python程序的技术。我们希望读者通过阅读本书，能够改变对*Python速度慢*的看法，并能够分析和利用各种Python工具来编写高效的量子化学程序。

学习Python编程的基础知识通常比学习大多数其他编程语言更容易。然而，在Python中开发一个实用的计算项目仍然可能带来巨大的挑战。一方面，开发者会面临程序开发中的技术挑战，例如管理Python包、确保可维护性、优化性能以及利用第三方库。另一方面，开发者可能会遇到标准教科书中未涵盖的技术，例如并发编程、异构编程、自动微分、动态规划、符号编程和云计算。这些技术挑战与入门教科书中的基本编程概念大相径庭。

许多技术问题乍看之下可能显得复杂。在实际应用中，其中一些技术可能以各种形式出现，或与大量的代码细节交织在一起，使其难以识别。事实上，它们的底层原理通常很简单。从基本的角度理解这些原理并不像看起来那么困难。通过阅读本书，我们希望读者在未来面对这些复杂的技术挑战时，不会感到沮丧或气馁。

近年来，GPT和各种AI（人工智能）大语言模型（LLMs）的性能经历了数次重大进步，展现出前所未有的“智能”水平。人们可能会想，我们能否依靠AI来解决这些技术挑战？

不可否认，AI大语言模型非常擅长总结基础知识，这使我们能够快速且交互式地学习一个领域的基础。然而，AI大语言模型的总结能力也导致了一种误解，让人们认为AI的全面技术总结等同于对特定领域的理解，甚至是解决挑战的能力。虽然AI可能能够完成80%的详细编码工作，但它仍然需要我们理解技术挑战的本质，并指导它该做什么。各种使用大语言模型的经验表明，要有效利用AI，关键在于为AI提供清晰的任务目标、直观的指导和明确的指令[1]。当这些条件满足时，AI可以“编写”专业的代码，有时甚至比人类编写的代码更规范。AI参与代码开发实际上需要对技术有更全面和深刻的理解，而不仅仅是口述答案。在AI时代，理解编程技术背后的*为什么*变得比仅仅知道*如何*更重要。本书将引导你掌握分析技术和理解其逻辑的方法。有了扎实的原理理解，你将能够理解一项技术是如何设计的，一个系统如何优化，一个特定的工具何时适用，以及如何有效地使用它们。

### 本书的范围

本书既不是Python编程教科书，也不是特定工具的教程，更不是量子化学理论教科书。它代表了学术研究和工业实践相结合的经验。本书的内容旨在帮助你更好地理解高级Python编程技术，以及如何将这些技术应用于实际的量子化学程序。

- 本书并非量子化学理论的教程。在介绍量子化学应用时，我们将简要描述量子化学理论的背景和形式体系，但会省略详细的推导。如需更深入地理解理论，建议参考更专业的量子化学教科书，例如Szabo的《现代量子化学》[2]、Helgaker的《分子电子结构理论》[3]和McWeeny的《分子量子力学方法》[4]。
- 本书不教授Python编程语法。在深入阅读本书之前，建议读者掌握一些Python编程的基础知识。关于Python编码的基础知识，读者可以参考Python文档或其他Python编程教科书，例如Ramalho的《流畅的Python》[5]和Downey的《像计算机科学家一样思考Python》[6]。此外，本书涉及一些C/C++、网络和操作系统的知识。虽然这些不是先决条件，但具备这些领域的知识将有助于理解本书呈现的内容。
- 本书不打算提供如何安装或使用特定软件包的详细说明。相反，我们讨论各种Python包的原理、设计和权衡。
- 尽管本书中的许多技术和见解源自Python量子化学包PySCF [7]，但本书并非旨在作为PySCF的编程参考或用户指南。
- 本书讨论的示例可能不代表最新或最高效的算法和实现。我们的重点不在于理论模型、方法论或最优算法。相反，我们的目标是展示如何将一项技术或Python特性应用于量子化学。一些技术可能看起来与量子化学程序的传统实现不同。我们希望这种方法能启发你在自己的项目中使用这些技术。

在选择本书内容时，我们考虑了许多新技术对现代软件的影响，例如异构计算、云计算。我们特意加入了对新技术的讨论以丰富内容。如果你对这些领域感兴趣，你将在书中找到相关的应用示例。

我们强烈鼓励使用AI工具来探索技术。一些非常基础的知识可以委托给ChatGPT或其他AI工具，这是快速学习新技术的有效方法。虽然本书并非专门关于如何使用AI工具，但在某些章节中，我们直接展示了AI提示词。这些示例可以作为使用AI编码工具的参考。本书内容深入，我们特意省略了许多基础主题。我们力求避免呈现那些可以通过搜索引擎或AI工具轻松获取的知识和技术。

### 目标读者

本书旨在通过量子化学的示例，提供对Python编程技术的深入见解。它可以作为在量子化学背景下学习Python编程的技术参考。尽管书名为《量子化学的Python编程》，但所讨论的技术也适用于科学计算和高性能Python编程的其他领域。此外，如果你遇到以下任何情况，本书也将是回答你问题的有用资源：

- 你在应用中广泛使用数值计算工具，例如NumPy、SciPy和Pandas。你希望更深入地理解它们的设计，以提高程序的效率和健壮性。
- 你正在开发一个用于解决特定科学问题的Python包。随着包功能的增加和更多人员的参与，

## 前言

- 项目代码库可能变得复杂且难以组织。你希望学习如何有效地管理、维护、分享和发布你的工作。
- 你对优化科学应用的性能感兴趣。通过在Google或Stack Overflow上搜索，你可以找到几种建议的选项和技术，例如Cython编译、JIT编译、GPU加速、JAX分布式计算和多进程并行化。你想了解这些选项的优缺点，以及哪种技术最适合你当前的场景。
- 你想在Python程序中利用并行计算。Python中有各种并行计算方法和技术。你好奇每种并行计算方法的工作原理，以及它们的优缺点。
- 你对新合并的技术感兴趣，例如异构计算、云计算和自动微分。你想了解这些工具是什么，以及如何在科学计算工作中利用它们。
- Python似乎远离底层系统和硬件。你好奇底层系统和硬件如何影响程序效率，以及底层系统如何与Python解释器协调来影响Python程序的效率和设计。

### 本书大纲

本书分为三个部分：

- 第一部分专注于用于开发量子化学和科学应用的实用Python工具。
  - 第1章涵盖Python运行时知识、Python包系统、隔离的Python环境以及管理Python项目的方法。
  - 第2章探讨NumPy库的设计，并提供利用NumPy和Pandas库的实用建议。
  - 第3章展示量子化学结果的2D和3D可视化技术。
  - 第4章概述各种科学计算工具，重点介绍线性代数、张量运算和傅里叶变换。
  - 第5章探讨元编程技术，包括代码生成、符号计算和自动微分。
  - 第6章解决Python中的输入输出问题，重点介绍序列化、文件I/O和网络I/O。
  - 第7章简要介绍云计算概念和用例。
- 第二部分专注于Python中的程序优化技术。
  - 第8章讨论Python与其他编程语言（特别是C/C++和Fortran等编译语言）之间的接口。这些技术为通过混合编程方法优化Python提供了可能性。
  - 第9章深入探讨代码优化技术，包括如何通过成本估算和性能分析识别性能问题、如何分析Python字节码、如何使用Python编译来提高执行速度以及如何减少I/O开销。此外，本章还探讨了预计算、记忆化和惰性求值等特殊优化技术。
  - 第10章简要讨论和比较各种并行编程方法，包括多线程、多进程、异步计算和MPI（消息传递接口）。它解决了每种并行计算方法相关的竞态条件，并演示了如何使用同步原语和生产者-消费者模型来解决这些问题。
  - 第11章简要讨论如何将GPU计算逐步集成到Python程序中。它研究了利用GPU计算的Python库，并提供了关于自定义GPU内核并将其嵌入Python应用程序的见解。
- 第三部分展示了先前讨论的知识和技术的应用，使用量子化学的示例。
  - 第12章介绍量子化学程序中积分的计算，广泛利用第9章讨论的优化技术。
  - 第13章探讨平均场程序的开发，包括代码设计和组织，以及增强程序性能的技术考虑。
  - 第14章解决组态相互作用中的程序优化挑战，作为第9章程序分析和第10章并行计算方法的示例。
  - 第15章展示耦合簇理论中元编程技术的应用。它详细介绍了符号编程的开发步骤。
  - 第16章专注于计算解析核梯度。本章详细演示了使用JAX包自定义自动微分程序。

第一部分的章节在很大程度上彼此独立，可以按任何顺序探索。第二部分的章节表现出一定程度的依赖性。建议按顺序阅读它们以获得全面的理解。尽管第三部分建立在第一部分和第二部分介绍的知识和技术之上，但在继续第三部分之前并非必须阅读这些部分。如果你的主要兴趣在于量子化学编程示例，你可以选择直接从第三部分的章节开始，并在需要时参考前面的章节。当第三部分使用前两部分的技术时，我们将在其中列出相关的早期章节。

### 在哪里找到支持信息

本书中使用的所有代码示例均可在GitHub仓库 [https://github.com/sunqm/py-qc-book/](https://github.com/sunqm/py-qc-book/) 中获取。鼓励读者在该仓库的GitHub issues板上发表评论和问题。

### 致谢

在撰写本书的过程中，我与吴晓杰进行了频繁的技术讨论。完成初稿后，他仔细审阅了草稿并提供了许多宝贵的建议。我要特别感谢吴晓杰的宝贵帮助。

许多人通过审阅草稿并提供反馈做出了贡献。我衷心感谢Matthew Chan、Leopold Talirz、Bin Shao、Chong Sun、Kori Elizabeth Smyser和Sandeep Sharma提供的宝贵反馈和建议。他们的建议极大地帮助我完成了本书。

本书中探讨的许多技术问题源于PySCF项目在GitHub上的issues板上的问题和讨论。我要感谢PySCF社区为本书提供的素材。

我还从Boxiao Zheng、Jing Chen及其团队在AxiomQuant Investment Management LLC进行的研究中学到了很多关于Python项目管理、DevOps工作流、云计算和数据处理技术的知识和经验。我感谢他们在这些技术问题上的见解和启发。

为了让这本书成为现实，我要感谢我的策划编辑Charles Bath。起初，我对于是否要写这样一本专注于量子化学中Python技术的书感到不确定。他的建议和鼓励是我决定继续这个项目的关键。

### 参考文献

- [1] J. Wei, X. Wang, D. Schuurmans, M. Bosma, B. Ichter, F. Xia, E.H. Chi, Q.V. Le, D. Zhou, Chain-of-thought prompting elicits reasoning in large language models, in: Proceedings of the 36th International Conference on Neural Information Processing Systems, NIPS '22, Curran Associates Inc., Red Hook, NY, USA, 2024, pp. 24824–24837.
- [2] A. Szabo, N.S. Ostlund, Modern Quantum Chemistry: Introduction to Advanced Electronic Structure Theory, 1st edition, Dover Publications, Inc., Mineola, 1996.
- [3] T. Helgaker, P. Jørgensen, J. Olsen, Molecular Electronic Structure Theory, John Wiley & Sons, LTD, Chichester, 2000, [https://www.amazon.com/Molecular-Electronic-Structure-Theory-Trygve-Helgaker/dp/1118531477/](https://www.amazon.com/Molecular-Electronic-Structure-Theory-Trygve-Helgaker/dp/1118531477/).
- [4] R. McWeeny, B. Sutcliffe, Methods of Molecular Quantum Mechanics, Pure and Applied Mathematics, Academic Press, 1969, [https://books.google.com/books?id=D_Ph20OZu0YC](https://books.google.com/books?id=D_Ph20OZu0YC).
- [5] L. Ramalho, Fluent Python: Clear, Concise, and Effective Programming, O'Reilly Media, 2015, [https://books.google.co.in/books?id=blZHCgAAQBAJ](https://books.google.co.in/books?id=blZHCgAAQBAJ).

### 参考文献

[6] A. Downey, 《Think Python. How to Think Like a Computer Scientist》, 第2版, Green Tea Press, Needham, Massachusetts, 2014.

[7] The PySCf Developers, 《Quantum chemistry with Python》, https://pyscf.org/, 2024.


## 第一章
Python 编程环境

Python 程序语法简洁，代码结构高度可读。这些特性使得 Python 编程易于上手，编写 Python 程序也变得简单。随着你对 Python 的深入学习，你可能会经常遇到与 Python 包系统和 Python 项目管理相关的挑战，例如：

- 我的系统中安装了多个版本的 Python 库，我如何知道我正在使用哪个库？
- 我有多个相互引用的模块，有时我的程序会因导入错误而崩溃。这是怎么回事？
- 我想将我的工作作为一个 Python 包来管理。我应该如何组织我的项目？
- 我已经开发了一个 Python 包。我如何发布它供他人使用？分发我的程序包的最佳选择是什么？
- 我想将我的 Python 程序作为命令行工具运行。我该如何实现？
- 我需要在不同的机器上运行一个 Python 程序。我如何确保它们在相同的环境中运行？
- 我有一个继承自多个基类的类。我如何知道是否正确调用了基类中的某个特定方法？
- 我想尝试一些很酷的 Python 包，但安装新包会破坏我的环境。我如何保持我的运行时环境稳定且不受影响？

这些问题，由于与编程技能没有直接关系，在 Python 编程教科书中通常被省略。然而，它们极大地影响了 Python 编程的能力和效率。我们将从这些技术方面开始我们的 Python 编程学习之旅。

在本章中，我们将探讨 Python 运行时系统和包管理系统。这些系统与管理 Python 项目和分发 Python 包的方法密切相关。为了有效地管理一个 Python 项目，我们需要各种工具，而不仅限于 Python 特定的工具。我们还将讨论现代软件开发工具的使用，例如 Git 和 Docker。Docker 的使用，虽然不是 Python 工具，但在 Python 生态系统中尤为重要。它将在本书中贯穿使用。

### 1.1 Python 包系统

#### 1.1.1 Python 运行时

Python 的强大之处在于其丰富的包资源。要在 Python 程序中使用一个包，我们只需从该包中 `import` 所需的模块。要执行一个 Python 程序，我们只需输入以下命令：

```
python my_script.py
```

然而，你是否曾想过计算机如何理解我们的需求并相应地执行程序？计算机无法神奇地理解我们的需求。具体来说，除了编码本身，还有三个问题与 Python 程序的正确执行相关：

- 正在调用哪个 Python 可执行文件？
- 是否有任何配置或环境变量会影响程序的执行？
- 实际导入了哪些依赖库？

##### 1.1.1.1 Python 可执行文件

命令行中的 `python` 一词仅仅是一个特定 Python 可执行文件的快捷方式。一个系统可能安装了多个不同版本的 CPython 可执行文件。这包括操作系统安装的默认 Python 可执行文件（通常是旧版本），以及其他来源的 Python 可执行文件，例如 Anaconda。

通常，不同版本的 Python 3 解释器在大多数 Python 代码上表现一致。然而，在每个新的 Python 3 版本中，Python 不断引入新的语法并修改其内置库中的函数。这偶尔会导致使用不同 Python 版本的可执行文件时出现错误和可复现性问题。

使用错误的 Python 可执行文件带来的一个更严重的问题是访问错误路径包的风险。每个 Python 可执行文件可能安装了不同的包或这些包的不同版本。这可能导致导入错误或与我们程序中使用的包不兼容的问题。

如果我们的程序使用了需要新版本 Python 的新编程语法，我们可以使用变量 `sys.version_info` 在程序中检查 Python 版本。例如，下面的代码确保程序仅在 Python 3.10 上运行：

```
assert (3, 9) < sys.version_info < (3, 11)
```

在本书中，我们的讨论和示例基于 Python 3.10 标准。

##### 1.1.1.2 Python 运行时路径

在 Python 中，运行时路径是指 Python 搜索模块和包的位置。以下是 Python 搜索模块的一些典型位置：

- 当前目录。
- 标准库目录，例如 `/usr/lib/python3.10`。
- site-packages 目录，例如 `~/.local/lib/python3.10/site-packages`。

运行时路径存储在一个名为 `sys.path` 的列表中。当导入一个库时，Python 会按顺序在 `sys.path` 中指定的每个路径中搜索该库。Python 将加载它找到的第一个匹配项，后续路径中的任何潜在匹配项都将被忽略。

如果系统中不同位置安装了多个包副本，我们如何确定程序中实际使用的是哪个版本？一种方法是导入模块并检查其 `__file__` 属性。例如，

```
In [1]: import numpy
        numpy.__file__
Out[1]: '/home/ubuntu/miniconda3/lib/python3.10/site-packages/numpy/__init__.py'
```

通过在终端中运行命令 `python -h`，你可以找到一个以 `PYTHON` 为前缀的环境变量列表。一些环境变量可以改变 Python 的默认行为。例如，`PYTHONHOME` 和 `PYTHONPATH` 环境变量可以影响 Python 搜索包的位置。虽然调整这些变量对于测试新包很方便，但它可能导致意外后果，例如意外地将有缺陷或不兼容的模块导入到 Python 运行时中。

##### 1.1.1.3 检查依赖项

在 Linux 系统上，`ldd` 命令可以显示依赖共享库的确切路径。是否有类似的命令可以显示 Python 程序的依赖库位置？

受 `ldd` 命令的启发，我们可以创建一个简单的工具 `pyldd` 来检查 Python 包的所有依赖库。基本思想是遍历包中的所有文件，并从这些文件中提取导入语句。此功能可以使用以下代码片段实现：

```
import importlib
from pipreqs import pipreqs

imports = pipreqs.get_all_imports(path)
for name in imports:
    mod = importlib.import_module(name)
    print(mod)
```

对于指定的路径，我们利用工具 `pipreqs` 从位于该路径的包中提取 `import` 语句。然后我们使用 `importlib` 库动态执行这些导入语句。这个过程使我们能够收集导入模块的位置。

一些 Python 模块是用 C 或 C++ 实现的共享库。这些模块可以在 Python `site-packages` 路径中找到，名称遵循以下约定

```
{module_name}.cpython-{python_version}-{platform_info}.so
```

例如，名为 `_yaml.cpython-310m-x86_64-linux-gnu.so` 的模块可以在 `site-packages/yaml/` 目录中找到。这样的模块可以直接导入到 Python 中。

```
from yaml import _yaml
```

##### 1.1.1.4 `importlib` 库

`importlib.import_module` 函数是允许在运行时动态加载模块的工具。使用语句

```
b = importlib.import_module('a')
```

加载模块与标准导入语句

```
import a as b
```

具有相同的效果。

无论 `import_module` 函数被调用多少次以及在何处调用，该模块以及在该模块中注册的函数和全局变量都*仅在第一次导入模块时初始化一次*。Python 将所有活动模块存储在字典 `sys.modules` 中。要判断一个模块是否已被导入，可以检查其名称是否存在于 `sys.modules` 中。

动态模块加载器 `importlib.import_module` 是灵活的。它允许我们在运行时根据模块名称按需加载模块。它可以减少 Python 启动的开销和导入失败的风险。考虑在 Python 中加载 GPU 内核的场景。为了优化 GPU 性能，不同的硬件可能有不同的 GPU 内核可用。在初始化模块时同时导入所有 GPU 内核可能会导致兼容性问题或巨大的开销。通过使用动态导入，程序可以在运行时检测 GPU 设备并选择性地加载适当的内核。

然而，使用 `importlib.import_module` 可能会损害 Python 程序的清晰度，因为它引入了额外的间接层。动态导入也使静态代码分析复杂化。静态代码分析器，如 `flake8` 和 `pylint`，可能无法分析动态模块，忽略相关模块，或发出不准确的警告。为了保持代码清晰并促进有效的静态代码分析，如果模块名称可以提前确定，建议使用标准的 `import` 语句。

#### 1.1.2 包、子包和模块

Python 包和模块是基于文件系统构建的。Python 中的模块通常对应于单个 `.py` 文件。而包则是一个

##### 1.1.2.1 添加包

`pip install` 和 `conda install` 命令是安装新 Python 包最常用的方法。`pip` 命令可以从以下来源安装 Python 包：

- 官方 PyPI（Python 包索引）服务器 https://pypi.org 或任何 PyPI 镜像。
- 第三方 PyPI 服务器，或通过选项 `--extra-index-url <host-url>` 使用自托管的 PyPI 服务器。
- 包 URL 中带有 `git+` 前缀的 Git 仓库，例如 `pip install git+https://github.com/pypa/pip`。
- 本地文件系统上的包。

如果由于网络连接不佳导致从 pypi.org 下载包速度缓慢，可以使用选项 `--index-url <mirror-host-url>` 从镜像安装包。

此选项可以永久添加到 `pip` 命令中。例如，

```
$ pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

此命令会将配置写入 Linux 系统上的文件 `~/.config/pip/pip.conf` 或 `~/.pip/pip.conf`。配置文件 [1] 的内容将类似于

```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
```

在安装 TensorFlow 或 PyTorch 等大型包时，即使使用镜像也可能无法提供我们期望的下载速度。在这种情况下，可以考虑在自托管的 PyPI 服务器上缓存 PyPI 包。搭建自托管 PyPI 服务器的过程并不复杂。它只需要一个基本的 Web 服务器来管理文件系统和索引页面。有关详细指导，您可以参考 Packaging Python 网站 [2] 上提供的说明。这可以手动完成，或者更简单地，通过使用 Docker 容器部署服务器来实现。

我们将在第 1.2 节介绍一个使用 Docker 托管私有 PyPI 服务器的示例。在操作自托管的 PyPI 服务器时，可能需要指定 `--trusted-host` 选项以绕过 SSL（安全套接字层）验证错误。

在处理正在开发的 Python 项目时，通常需要使用未安装在 `site-packages` 目录中的包。在这种情况下，可编辑模式 `pip install -e` 是一种从本地路径安装包的有用方法。在可编辑模式下，Python 可以立即检测到对包所做的任何更改。可编辑模式依赖于 Python `.pth` 文件（路径文件的缩写）。这些文件通常位于 `site-packages` 文件夹中。`.pth` 文件中的每一行都指定了一个将被追加到模块搜索路径 `sys.path` 的目录。例如，在目录

```
~/.local/lib/python3.10/site-packages
```

中可能存在一个 `easy_install.pth` 文件。

假设 `easy_install.pth` 文件包含以下内容

```
/home/ubuntu/workspace/pytest/src
/home/ubuntu/workspace/geomeTRIC
```

这两个目录将被追加到 `sys.path` 列表的末尾，从而扩展包搜索路径。请注意，Python 按以下顺序搜索模块和包：

1. 输入脚本的目录；
2. `PYTHONPATH` 中的目录；
3. `site-packages` 目录；
4. `.pth` 文件中列出的目录。

##### 1.1.2.2 包依赖

在处理复杂的 Python 包模块系统时，我们可能会遇到两种类型的依赖问题：

- 版本冲突；
- 循环依赖。

在 Python 项目中，依赖库通常列在 `pyproject.toml` 配置文件、`setup.py` 脚本和 `requirements.txt` 文件中。这些文件指定了 Python 包的直接依赖项。此外，还有*间接依赖项*，它们是由依赖库递归引入的。间接依赖项有时会导致版本冲突。与 Linux 中的共享库不同，后者可以在其文件中编码依赖项的版本和路径信息，Python 的导入机制不支持指定版本信息。如果由于不相关的项目共存于同一 Python 环境中而导致版本冲突，使用虚拟环境可能会降低版本冲突的风险。*然而，Python 缺乏解决间接依赖项之间版本冲突的标准解决方案。*

模块之间的循环依赖是 Python 项目中的另一个常见问题。考虑一个具有如下布局的包

```
mypkg
├── __init__.py
├── module_a.py
└── module_b.py
```

`module_a` 和 `module_b` 的实现如下

```
$ cat module_a.py
from . import module_b                # (1)
def factory():
    return module_b.B()

$ cat module_b.py
from . import module_a                # (2)
class B:
    def new():
        return module_a.factory()      # (3)
```

它们在导入语句中相互引用，从而产生了循环依赖。然而，导入任一模块都不会导致导入错误。

当 Python 处理语句 `import module_a` 时，它首先定位 `module_a.py` 文件，为 `module_a.py` 创建一个模块对象，并将此对象注册到 `sys.modules` 中。随后，Python 开始初始化 `module_a`。在 `module_a.py` 中，执行第 (1) 行的导入语句。这里，由于 `module_b` 在 `sys.modules` 中不可用，Python 为其创建一个模块对象。接下来，Python 继续初始化 `module_b`。在 `module_b.py` 中，第 (2) 行的语句需要 `module_a`，此时 `module_a` 已创建并注册在 `sys.modules` 中，但尚未完成初始化。解释器检测到符号 `module_a` 已经被定义。它继续处理 `module_b.py` 中剩余代码的初始化。在 `B.new` 方法内部，引入了对 `module_a` 的依赖，如第 (3) 行所示。然而，这并不会破坏 `module_b` 的初始化，因为对 `module_a` 的依赖仅在方法被调用时才会实现。至此，Python 已成功完成 `module_b` 的创建和初始化，以及 `module_a.py` 中的第 (1) 行。然后它继续执行 `module_a` 中的其余初始化步骤，包括将 `factory` 函数加载到 `module_a` 的命名空间中。尽管 `module_b` 在 `module_a` 的 `factory` 函数中被使用，但这并不妨碍 Python 解释器在初始化 `module_a` 期间解析和加载该函数。

下面的代码示例展示了 `module_a` 和 `module_b` 之间另一种循环依赖的情况，这将导致 `ImportError`。

```
$ cat module_a.py
from . import module_b                # (1)
class A:
    pass
def factory():
    return module_b.B()

$ cat module_b.py
from . import module_a
class B(module_a.A):
    pass
```

当执行 `import module_a` 时，Python 在 `sys.modules` 中为 `module_a.py` 创建一个模块对象。由于第 (1) 行的语句，此操作让位于 `module_b.py` 的模块创建和初始化。在初始化 `module_b` 期间，加载 `class B` 会触发对 `module_a` 中 `class A` 的访问。此时将引发 `ImportError`，因为 `class A` 尚未在 `module_a` 的命名空间中初始化。

有一个变通方法，虽然不是很直观，可以规避此错误。在使用此包时，可以先导入 `module_b`。这将触发 `module_a` 的完全初始化，从而使 `class A` 在 `module_a` 的命名空间中可访问。这种方法可以防止在 `module_b` 中加载 `class B` 时出现导入错误。之后导入 `module_a` 也会成功，因为两个模块都已初始化并在 `sys.modules` 中可访问。

在此示例中，导入顺序对于解决循环依赖很重要。为确保以正确的顺序处理导入，一种方法是在包初始化阶段显式管理两个模块的导入。这可以通过在包的 `__init__.py` 文件中添加以下导入语句来实现：

```
from . import module_b
from . import module_a
```

当从此包导入模块时，无论首先导入哪个模块，`__init__.py` 文件都会首先执行，其中两个模块按正确的顺序导入。

虽然调整导入顺序以解决循环导入有时可行，但这种方法有缺点。它以隐式的方式解决问题，这可能使解决方案变得脆弱且代码难以理解。此外，当程序被重构或添加新功能时，这种解决方案可能会出现问题。为了解决这些问题，一种替代方法是在实际使用模块的地方附近导入模块，而不是在模块的顶层导入。例如，在以下代码片段中，`module_b` 不是在 `module_a` 的初始化阶段导入的。相反，它仅在 `module_a` 中的 `factory` 函数被调用时才导入。这种延迟导入方法有助于在模块初始化阶段解耦循环依赖。

##### 1.1.2.3 命名空间包

在管理复杂的软件项目时，我们可以根据模块的功能将其组织成子包。一个包的模块和子包不一定都放在同一个文件夹中。Python允许将一个包拆分成更小的组件，并分布在不同的位置。

每个Python包都有一个`__path__`属性。该属性是一个目录列表，指明了其子包和子模块的位置。与`sys.path`的功能类似，Python会按照`__path__`中列出的目录顺序进行搜索，并选择第一个匹配请求名称的模块或子包。

例如，考虑一个包含核心仓库和扩展的项目，其文件结构如下所示

```
...
├── core_repo
│   └── mypkg
│       └── __init__.py
└── extensions
    └── mypkg_ext
        └── module_a.py
...
```

父包名为`mypkg`，它包含一个`__init__.py`文件。当导入`mypkg`时，`mypkg.__path__`属性会包含该包的所有目录。此时，Python无法导入`module_a.py`，因为它不知道去哪里找到这个模块。然而，一旦将包含`module_a.py`的目录添加到`mypkg.__path__`中，Python就能成功定位并导入这个模块。如果修改后的`__path__`是在`core_repo/mypkg/__init__.py`文件中定义的，那么每次导入`mypkg`时，扩展模块都会在项目中自动注册。

```
In [1]: import mypkg
        print(mypkg.__path__)
Out[1]:
['/ubuntu/home/core_repo/mypkg']

In [2]: import mypkg.module_a
...
ModuleNotFoundError: No module named 'mypkg.module_a'

In [3]: mypkg.__path__.append('/ubuntu/home/extensions/mypkg_ext')
        import mypkg.module_a
        print(mypkg.module_a.__file__)
Out[3]:
'/ubuntu/home/extensions/mypkg_ext/module_a.py'
```

Python中的这个特性被称为命名空间包，它允许多个包共享一个公共的命名空间前缀。创建命名空间包有多种方法，详见Python文档[3]。此外，PEP 420[4]引入了一种组织命名空间包的策略。在这些方法中，`__path__`属性以更系统化和自动化的方式进行管理或生成。尽管如此，其基本原理与我们在此描述的过程是相似的。

#### 1.1.3 Python程序作为CLI工具

在执行数据处理或工作流自动化任务时，命令行界面（CLI）是与Python程序交互的一种高效方法。Python库可以轻松地集成为CLI工具。在Python中创建CLI有几种方法：

- Python命令`python -m`。
- 标准库`argparse`。
- 第三方工具，如`click`[5]、`Typer`[6]和`Fire`[7]。

`python -m`命令是启用CLI最简单的方法。它只需要在模块中定义代码块

```
if __name__ == '__main__':
    ...
```

如果这样的模块可以在`sys.path`中访问，执行命令`python -m package.module.name`将导入该模块并运行此代码块中的代码。例如，标准Python库`json.tool`提供了CLI

```
python -m json.tool
```

用于格式化JSON数据（关于JSON数据格式的更多细节将在第6章讨论）。

`argparse`和`click`库可以提供更高级的CLI功能。`argparse`包含在Python标准库中，这使得它在任何Python环境中都可用。对于可以接受额外依赖项的项目，`click`库是一个极好的选择，因为它创建CLI的方法直观且直接。

`argparse`库往往需要更多的编码，因为它需要指定CLI配置的所有细节。相反，`click`可以利用Python装饰器高效地定义命令和选项。此外，`click`包含一些额外的功能，如shell补全[8]，以增强CLI功能。在下面的示例中，我们使用这两个库为之前开发的依赖检查工具`pyldd.py`实现了一个CLI。`pyldd` CLI接受一个参数`path`用于目标包，以及一个可选标志`--depth`来控制依赖分析的深度。以下是使用`argparse`的实现：

```
#!/usr/bin/env python
"""
Find and print all dependent libraries required by a package.
"""
import importlib
import argparse
import pathlib

def main():
    parser = argparse.ArgumentParser('pyldd', description=__doc__)
    parser.add_argument('path', type=pathlib.Path)
    parser.add_argument('--depth', type=int, default=0,
                        help='The maximum depth of sub-packages to inspect'
    )
    args = parser.parse_args()

    imports = get_all_imports(args.path)
    imports = [imp for imp in imports if imp.count('.') <= args.depth]
    for name in set(imports):
        try:
            mod = importlib.import_module(name)
            print(mod)
        except Exception:
            print(f'Module {name} not found')

if __name__ == '__main__':
    main()
```

以下版本使用了click：

```
#!/usr/bin/env python
'''
Find and print all dependent libraries required by a package.
'''
import importlib
import click

@click.command(name='pyldd', help=__doc__)
@click.option('--depth', type=int, default=0, help='The maximum depth of sub-packages to inspect')
@click.argument('path', type=click.Path(exists=True, dir_okay=True))
def main(path, depth):
    imports = get_all_imports(path)
    imports = [imp for imp in imports if imp.count('.') <= depth]
    for name in set(imports):
        try:
            mod = importlib.import_module(name)
            print(mod)
        except Exception:
            print(f'Module {name} not found')

if __name__ == '__main__':
    main()
```

如果您希望以最少的编码工作量快速开发CLI，Fire和Typer等库是极好的选择。这些库可以通过将函数的位置参数和关键字参数分别映射到CLI参数和可选标志来自动生成CLI。我们在此不深入探讨细节。

通常，要从命令行执行Python脚本，可以将脚本文件作为参数传递给Python解释器，例如

```
python script.py arg1 arg2
```

或者，可以使用命令

```
python -m module.name
```

来执行CLI脚本。然而，这些方法有些不便，因为它们要求我们反复输入python一词以及脚本路径或模块名称。能否简化从CLI执行Python脚本的过程？

执行Python脚本的一个简单方法是授予脚本可执行权限：

```
$ chmod +x script.py
```

此外，我们需要在CLI脚本的顶部包含所谓的*shebang*（sharp-bang #!的缩写）行。shebang行至关重要，因为它告知Unix shell应如何执行脚本。shebang

```
#!/usr/bin/env python
```

在大多数情况下通常就足够了。如果系统上安装了多个Python解释器，并且需要使用特定的一个，可以在shebang行中直接指定所需的Python可执行文件。例如：

```
#!/usr/bin/python3.10
```

如果CLI工具旨在作为Python包的一个功能，可以使用更标准化的方法，例如使用`setup.py`脚本或包配置文件`pyproject.toml`来创建可执行命令。
在`setup.py`脚本中，如以下示例所示，`setup()`的可选关键字`entry_points`定义了CLI工具的可执行文件名（`pyldd`）和相应的函数（`pyldd.cli`模块中的`main`）：

```
from setuptools import setup, find_packages
setup(
    name='pyldd',
    packages=find_packages(),
    entry_points={
        "console_scripts": [
            'pyldd = pyldd.cli:main'
        ]
    }
)
```

或者，在包配置文件`pyproject.toml`中，`[project.scripts]`部分指示Python包系统为CLI创建一个命令。例如，

```
[project.scripts]
pyldd = "pyldd.cli:main"
```

关于`pyproject.toml`配置的更多细节将在1.3.4节中探讨。
安装包后，可以直接从命令行执行`pyldd`命令。

#### 1.1.4 虚拟环境

在 C/C++ 或 Fortran 中，为了将程序与运行时环境中安装的共享库隔离，可以构建静态链接的可执行文件。与这些编译型语言不同，Python 没有类似静态编译的机制来隔离依赖。它依赖于包的正确安装和运行时环境的正确配置。为了解决这个问题，Python 中引入了*虚拟环境*的概念，以隔离运行时环境。在虚拟环境中运行 Python 程序有几个好处，例如

-   将测试环境与生产环境分离。
-   确保在不同平台上的可复现性。
-   减少不同项目之间的依赖冲突。

在开发 Python 软件项目时，强烈建议使用虚拟环境。通常，管理 Python 虚拟环境有两个流行的选择：Python `venv` 模块和 `conda env`。

使用 `venv` 管理虚拟环境非常直接。要在目录中创建一个新的虚拟环境，我们可以执行以下命令：

```
$ python -m venv new-env-dir
```

要激活虚拟环境，我们可以执行 shell 命令：

```
$ source new-env-dir/bin/activate
```

激活虚拟环境后，使用 `pip` 安装的任何包都仅限于虚拟环境的目录。具体来说，新安装的包被放置在 `new-env-dir/lib/site-packages` 目录中，可执行文件则在 `new-env-dir/bin` 目录中创建。此外，`pip uninstall` 仅限于删除在 `new-env-dir` 目录中找到的包。这可以防止意外卸载系统级的包。同时，在系统范围的 `site-packages` 目录中所做的更改，例如更新或卸载包，不会影响虚拟环境。每个 `venv` 都是自包含且独立的。

清除虚拟环境也很简单。只需删除虚拟环境的目录，即可移除所有包及其依赖项，而不会影响其他项目或系统级包。

虽然虚拟环境解决了运行时环境隔离的问题，但它能否提供静态链接可执行文件那样的可复现性？此外，如果我们需要在另一台机器上使用特定环境运行 Python 程序，应该如何操作？

`venv` 创建的环境不能像静态链接的可执行文件那样重命名或移动。将 `venv` 目录移动到不同的位置会破坏 `venv` 环境。这意味着 `venv` 仅适用于本地使用。它不适合用于归档或分发项目。

要将 `venv` 环境转移到不同的文件夹或不同的机器，主要挑战是确保在新的 `venv` 环境中安装的库保持一致，并且它们的版本与原始环境中的版本匹配。我们可以执行以下命令来列出当前 `venv` 中所有已安装的包，并将它们保存到 `requirements.txt` 文件中。

```
$ pip freeze --local > requirements.txt
```

接下来，在不同的机器或目录上创建一个新的 `venv`，并通过执行以下命令来复制安装：

```
$ pip install -r requirements.txt
```

#### 1.1.5 Conda

科学软件通常涉及使用许多 Python 之外的工具和库。Python 包系统可能不足以管理涉及多种编程语言或各种系统库的项目。Conda 为管理使用多种编程语言开发的科学计算项目提供了解决方案。此外，Conda 通过 Anaconda 发行版和 Anaconda 云 [9] 提供了对广泛科学计算库的访问。

Conda 不仅仅是一个 Python 包，尽管可以通过以下命令安装一个名为 `conda` 的 CLI 工具

```
pip install conda
```

Conda 提供了一个全面的系统，包括 Python 可执行文件、包和系统库。Conda 系统可以通过 Miniconda 或 Anaconda 发行版安装。Miniconda 是一个轻量级应用程序，仅包含 Python 可执行文件。Anaconda 发行版则附带了许多预装的库。例如，本书中使用的 Python 环境由 Miniconda 提供，使用以下命令安装：

```
$ curl https://repo.anaconda.com/miniconda/Miniconda3-py310_23.3.1-0-Linux-x86_64.sh | bash
```

使用 `conda` 命令安装、更新和卸载包与使用 `pip` 的方式非常相似。然而，Conda 中的包依赖解析不仅涉及 Python 包，还涉及相关的系统库。这个全面的系统往往使得 Conda 操作比 `pip` 操作更慢。为了解决这个问题，开发了一个名为 Mamba [10] 的独立项目，以增强 Conda 包管理系统的速度。它可以作为 Conda 的直接替代品。

Conda 还提供虚拟环境 [11] 来隔离运行时环境。其概念和用法与 `venv` 类似。可以使用以下命令创建一个空的 Conda 环境：

```
$ conda create -y --name env-name
```

## 第 1 章 Python 编程环境

可以使用以下命令激活此环境：

```
$ source activate env-name
```

与 `venv` 类似，Conda 环境的目录不可移植。要在不同机器之间转移 Conda 环境，需要将已安装的 Conda 包导出到配置文件：

```
$ conda env export --file environment.yaml
```

然后，可以使用导出的配置创建新环境：

```
$ conda env create -y --name new_env_name --file environment.yaml
```

这里，你可能会有一个问题：Conda 和 PyPI 包可以一起使用、互换使用吗？

通过 `conda` 命令安装的 Python 包在 Conda 包管理系统中有自己的记录。通常，`pip` 可以无错误地卸载或升级 `conda` 安装的 Python 包。然而，Conda 无法检测到 `pip` 所做的更改。混合使用 `pip` 和 `conda` 安装可能会破坏 Conda 包管理系统。

Conda 建议尽可能使用它作为安装 Python 包的主要工具。它建议使用 Conda 安装任何在 Conda 中可用的包。如果某个包在 Conda 中不可用，建议首先使用 Conda 安装尽可能多的依赖包，然后使用 `pip` 安装剩余的包。

在实践中，按照建议梳理 Conda 可用的包并不方便。为了简化这个过程，可以遵循一些简单的规则来确定何时使用 `conda` 或 `pip`。例如，可以使用 Conda 来设置基础 Python 环境，管理一些性能敏感的 Python 包，如 NumPy、SciPy 和 `scikit-learn`，以及所有系统（非 Python）库。对于其他 Python 包，则可以始终使用 `pip`。

### 1.2 Docker 中的 Python 程序

Docker 提供了一个轻量级、隔离且可复现的运行时环境，称为容器，用于运行应用程序。与传统的虚拟机相比，Docker 容器消耗更少的资源，并且性能开销可以忽略不计 [12,13]。容器技术简化了 Python 应用程序的打包和分发。它允许应用程序*一次构建，随处运行*。开发者可以将应用程序及其所有依赖项打包到一个容器镜像中，然后可以在各种机器和操作系统上部署和执行。由于容器固有的隔离特性，在 Docker 中使用虚拟环境（如 `venv` 或 `conda env`）是不必要的。

在本节中，我们展示一些在 Python 程序开发和应用中使用 Docker 的场景。关于 Docker 的技术背景和基本概念，读者可以参考 Docker 官方文档 [14]。Docker 及其底层的虚拟化技术对云技术有重大影响。在第 7 章中，你将找到更多关于 Docker 及其在云计算应用中使用的示例。

#### 以非 root 用户身份运行 Docker

在大多数 Linux 发行版上，可以使用包管理系统安装 Docker，例如在 Ubuntu 上使用以下命令：

```
$ sudo apt install docker
```

然而，以这种方式安装的 Docker 需要 `sudo` 权限才能执行 `docker` 命令。这种方法可能会在允许多个用户访问的集群上带来安全风险。此外，授予普通用户 `sudo` 权限可能并不总是可行的。

为了使 Docker 能够以非 root 用户身份运行，可以使用以下命令安装 Docker 无根模式 [15]：

```
$ curl -fsSL https://get.docker.com/rootless | sh
```

在安装过程中，你将被提示在 shell 启动配置文件（例如 `~/.bashrc`）中设置环境变量，如 `DOCKER_HOST`。安装后，你可以通过执行 `hello world` 服务（无需 `sudo`）来验证无根 Docker 的安装：

```
$ docker run hello-world
```

为了确保无根 Docker 在系统启动时作为守护进程启动，应执行以下命令进行额外配置：

```
$ systemctl --user enable docker
$ sudo loginctl enable-linger $USER
```

如果你有兴趣在不破坏现有环境的情况下尝试新工具，Docker 提供了一个便捷的解决方案。例如，假设我们想评估 PyPy 解释器 [16] 的性能，这是一个以比 CPython 解释器性能更优越而闻名的 JIT 编译器。使用 Docker，我们可以轻松地测试这个解释器，使用以下命令

```
$ docker run --rm -it -v /path/to/applications:/opt/app pypy:latest bash
```

此命令创建一个带有 bash 会话的 Docker 容器，并将主机上的 `/path/to/applications` 目录映射到容器内的 `/opt/app`。在容器内，我们可以像使用标准 Python 解释器一样使用 PyPy 解释器，例如运行应用程序

```
pypy application.py
```

## 第一章 Python编程环境

#### 访问一个活跃的容器

Docker容器是一种轻量级的虚拟机。与传统虚拟机一样，容器可以被关闭和重启。可以使用以下命令检查可用容器的状态，无论它们是运行中还是已停止：

```
$ docker ps -a
```

此命令将显示每个容器的状态及其ID。要停止一个正在运行的容器，我们可以使用命令：

```
$ docker stop <container_id>
```

要启动一个已停止的容器，我们可以使用命令：

```
$ docker start <container_id>
```

我们可能希望使用同一个容器来执行各种任务。在这种情况下，我们需要从终端登录到容器。与需要远程登录shell（如OpenSSH）的传统虚拟机不同，Docker容器内无需安装或配置任何登录工具。我们可以执行以下命令登录到容器：

```
$ docker exec -it <container_id> bash
```

这里的`bash`命令可以更改为其他命令。

#### 检查镜像

本质上，Docker镜像是Docker容器的一个快照。它可以用作创建新容器的模板。要检查镜像是如何创建的或镜像中安装了什么，我们可以使用`docker history`命令：

```
$ docker history --no-trunc <image_id>
```

其中`image_id`可以通过以下命令获取：

```
$ docker images
```

`docker history`命令揭示了构成镜像的所有层。从其输出中，我们可以识别在每一层中执行的脚本或操作。

#### 创建Docker镜像

Docker镜像可以通过使用`docker commit`命令保存正在运行的Docker容器的快照来创建。创建Docker镜像更常规的方法是使用`Dockerfile`。假设我们想为一个私有PyPI服务器[17]创建一个Docker镜像。该服务的`Dockerfile`可以如下创建：

```
FROM python:3.10
RUN pip install --no-cache pypiserver && \
    mkdir /data/packages
ENV PACKAGES_DIRECTORY=/data/packages
CMD pypi-server run -v -a . -P .
```

接下来，我们可以使用`docker build`命令基于此Dockerfile创建一个镜像：

```
$ docker build -t local-pypi:0.1 -f Dockerfile .
```

这里的`-t`选项为此镜像指定一个标签，通常包含两部分：镜像名称（`local-pypi`）和版本ID（`0.1`）。
定义`Dockerfile`是构建Docker镜像的关键步骤。`Dockerfile`中的几个关键字用于指定如何构建Docker镜像[18]。在此示例中，`Dockerfile`指定新镜像基于`python:3.10`基础镜像，如`FROM`行所示。以关键字`RUN`开头的行指定了在`docker build`过程中将在shell中执行的命令。`ENV`行配置新的环境变量。`CMD`关键字定义了为该镜像启动Docker容器时要执行的默认命令。

#### 部署私有PyPI服务器

正如我们在第1.1.2.1节中提到的，自托管的PyPI服务可用于分发私有包或作为缓存以加速大型Python包的下载。使用我们之前创建的镜像，我们可以使用以下`docker run`命令启动一个私有PyPI服务器：

```
$ docker run -d -p 8080:8080 -v /data/pypi-mirror:/data/packages local-pypi:0.1
```

`-d`选项以守护进程模式运行容器。`-p`选项将容器的8080端口暴露出来，允许我们通过URL `http://localhost:8080`访问该服务。
`-v`选项将主机上的`/data/pypi-mirror`目录挂载到容器内的`/data/packages`。
Python包`twine`可用于测试本地PyPI服务。`twine`需要一个配置文件`~/.pypirc`来定义PyPI服务器，包括URL和登录方法。

```
[distutils]
index-servers =
    local
```

```
[local]
repository: http://localhost:8080
username: placeholder
password: placeholder
```

然后我们可以将一个包上传到服务器，例如命令：

```
$ twine upload -r local dist/pyldd-0.1.0.tar.gz
```

文件`dist/pyldd-0.1.0.tar.gz`是`pyldd`包的源代码分发（sdist）版本。关于发布Python包的更多细节将在第1.3.4节讨论。如果私有PyPI服务正常运行，上传的包应该可以在主机上的`/data/pypi-mirror`目录中找到。此PyPI服务也可以作为PyPI镜像服务器。要在此服务器上缓存更多包，我们可以从`pypi.org`下载`wheel`文件，然后使用`twine upload`命令将包上传到私有PyPI服务器。

上面提到的`docker run`命令可以转换为更易读和可管理的YAML格式配置文件，名为`docker-compose.yml`。`docker-compose`旨在定义和运行多容器Docker应用程序。以下是一个`docker-compose.yml`文件示例，它实现了与之前`docker run`命令相同的结果：

```
version: '3.7'
services:
  pypi-local-mirror:
    image: local-pypi:0.1
    env:
      - PACKAGES_DIRECTORY=/data/packages
    ports:
      - 8080:8080
    volumes:
      - /data/pypi-mirror:/data/packages
    command: pypi-server run -v -a . -P .
    restart: always
```

我们可以使用`docker-compose`命令启动服务：

```
$ docker-compose up -d
```

要停止或重启服务，我们可以调用：

```
$ docker-compose stop pypi-local-mirror
$ docker-compose restart pypi-local-mirror
```

要终止并清理服务，我们可以执行：

```
$ docker-compose down
```

#### 执行遗留Python代码

在量子化学研究中，我们可能会遇到需要运行遗留程序的场景。在最新的操作系统或Python环境中，这些程序可能由于各种原因而失败，例如：

- 程序不再维护，无法在新系统上安装。
- 程序依赖于旧版本的库、编译器、Python解释器或包，而这些在新系统上不可用。
- 程序仅在旧平台上产生正确结果。

Docker容器可以充当时间机器，使我们能够重建旧的计算环境并运行遗留代码。例如，假设我们需要运行一个为Python 2.7开发的Python程序。要使用此程序，我们可以启动一个运行Python 2.7的Docker容器。

```
$ docker run -it python:2.7
```

Docker镜像`python:2.7`基于Debian Linux 10构建。当在此容器内使用pip命令安装Python包时，它会自动安装旧版本的包。

### 1.3 管理Python项目

#### 1.3.1 版本控制

Git是Python项目中最常用的版本控制工具，尽管它不是Python专用的工具。它可用于管理项目的各个方面，包括数据、配置和源代码。下面，我们将使用Python程序开发中的一些常见场景来演示Git命令和功能。我们不会深入探讨Git概念（如Git索引、Git工作树）或每个Git命令的细节，因为它们超出了本书的范围。对于那些有兴趣掌握高级Git技术的人，书籍*Pro Git* [19]是一个很好的参考。

##### 从GitHub下载项目

我们可以使用命令`git clone`以及仓库的URL来创建远程仓库的本地副本。例如，本书中的代码示例可以通过以下方式下载：

```
$ git clone https://github.com/sunqm/py-qc-book
```

如果仓库有较长的提交历史或包含大文件，`git clone`命令可能会很慢。为了加快克隆过程，我们可以使用选项`--depth 1`仅下载最新的提交并忽略提交历史。

## 第一章 Python编程环境

##### 将远程仓库同步到本地仓库

将远程仓库的更改应用到本地仓库的一个简单方法是使用 `git pull` 命令。例如，要将远程仓库 `dev` 分支的新功能合并到我们的本地仓库，我们可以执行以下命令：

```
$ git pull https://github.com/sunqm/py-qc-book dev
```

如果我们在本地仓库中进行了更改，`git pull` 可能会提示本地仓库和远程仓库之间存在冲突，需要我们解决冲突。在这种情况下，我们可以将 `git pull` 命令分解为不同的步骤，并在每一步解决冲突。

```
# 设置一个远程分支
git remote add upstream https://github.com/sunqm/py-qc-book

# git fetch 可以下载所有远程更改，而不修改本地分支
git fetch upstream dev

# 合并远程仓库 dev 分支中所做的更改。
git merge upstream/dev

# "git merge" 可能会产生冲突。
# 编辑有问题的文件，然后创建一个提交来保存修改。
git commit -a

# 最后，如果需要，清理提交历史
git rebase -i upstream/dev
```

这里，`git rebase` 命令通过将本地分支记录的提交重新应用到另一个分支的 HEAD 上（本例中是 `upstream/dev` 分支）来重建提交历史。选项 `-i` 允许在编辑器（默认为 Vim）中交互式地操作提交历史。在交互模式下，Git 会显示一个提交列表，并允许我们选择如何修改或合并它们。执行 `git rebase` 后，本地分支将在目标分支之上拥有线性的提交历史。

如果本地分支中有未提交的更改，`git pull` 或 `git merge` 将被中断。为了解决这个问题，可以使用 `git stash` 命令临时存储本地更改。之后，执行 `git stash pop` 将恢复未提交的文件。

##### 为 GitHub 仓库做贡献

要为远程仓库添加功能或修复错误，我们可以首先使用以下命令创建一个本地分支：

```
$ git checkout -b <branch_name>
```

Git 分支使我们能够同时处理项目的各种功能，而不会相互影响。我们可以使用命令

```
git checkout <branch_name>
```

在不同的分支之间切换。修改源代码后，我们可以利用 **Git 命令，如** `git status`、`git add` **和** `git commit` **等** 将更改保存在本地分支中。

```
# 创建并切换到一个新分支
git checkout -b new-feature

# 进行更改并提交
git add .
git commit -m "Add new feature"
```

![](img/74e895dd743e9154cc4757af34beb267_39_0.png)

**图 1.1** 创建 GitHub 拉取请求的流程。

在上传本地更改之前，建议执行命令 `git fetch origin` 以从远程仓库检索所有更改。然后，如前所述，我们可以执行 `git merge` 并解决本地分支中的更改与远程分支中的更改之间可能存在的任何冲突。最后，使用命令 `git push` 上传本地提交。如果远程仓库是 GitHub 或 GitLab 上的派生仓库，我们可以通过创建拉取请求（PR）来贡献我们本地仓库的更新，如图 1.1 所示。提交 PR 时，我们应该检查目标仓库、本地仓库及其各自的分支。GitHub PR 中自动生成的仓库和分支有时是不正确的。

当多个贡献者在同一个项目上工作时，使用标准合并操作合并 PR 可能使提交历史变得复杂。当不同的 PR 中存在冲突的更改时，这个问题会变得特别严重。合并一个 PR 后，在另一个 PR 中，我们可能需要同步这些更新，解决冲突，然后将更改合并到主分支。这个过程可能导致提交历史混乱，使得跟踪提交之间的关系变得困难。保持线性的提交历史有助于防止这种混乱。这要求 PR 使用压缩合并或变基合并 [20] 来合并。虽然强制线性的提交历史可能导致中间提交的丢失，但它有效地降低了提交历史的复杂性，使其适合管理有多个贡献者的项目。

保持线性的提交历史需要仓库管理员和贡献者之间的合作。例如，假设我们正在为 `py-qc-book` 项目做贡献。当我们需要添加或修改代码时，我们可以派生仓库并为新功能创建一个分支。在新分支上完成功能后，我们可以使用以下命令将远程仓库的可能更新合并到我们的本地分支：

```
git pull https://github.com/sunqm/py-qc-book main
```

这个合并过程可能会产生冲突。解决冲突后，我们可以将本地分支推送到我们派生的 GitHub 仓库，然后提交一个拉取请求。项目经理在合并这个 PR 时，应该使用压缩合并或变基合并（图 1.2）。新功能合并后，我们可以将父仓库中所做的更改与我们的派生仓库同步 [21]。

为了防止派生仓库和远程仓库之间的同步问题，我们应该避免直接修改主分支。如果所有贡献者和项目经理都遵循这个流程来维护项目，它可以确保干净的提交历史并最大限度地减少代码冲突。

##### 检查另一个分支中所做的更改

在某些项目中，我们可能已经在本地分支上工作了一段时间。本地分支可能已经与主分支产生分歧。要找出如果合并两个分支，哪些更改将应用于主分支，我们可以首先同步仓库，然后使用 `git diff` 命令显示差异，如下所示：

![](img/74e895dd743e9154cc4757af34beb267_41_0.png)

**图 1.2**
合并 GitHub 拉取请求的选项。

```
# 下载远程仓库中进行的新提交
git fetch origin main

# 将本地分支与主分支上的最新提交进行比较。
git diff ...origin/HEAD
```

通常，并排模式查看差异更具可读性。为此，可以使用命令

`git difftool -t vimdiff ...origin/HEAD`

它会启动 `vimdiff` 来显示两个分支之间的差异。

##### 撤销修改

Git 提供了几个命令来撤销修改并恢复到以前的状态。如果您希望删除源代码中的更改并回滚提交历史，请使用

`git reset --hard <commit-id> <file-or-dir>`

如果您只需要回滚提交历史，同时保留源代码中的更改，请使用

`git reset --mixed <commit-id> <file-or-dir>`

要撤销之前的提交，请使用

`git revert <commit-id>`

这会创建一个新的提交，该提交撤销了 `<commit-id>` 中所做的更改，同时保留了提交历史。要丢弃所有本地更改或恢复到最新的已提交状态，请使用

```
git checkout -- <file-or-dir>
```

如果您意外执行了上述任何撤销操作并希望恢复它们，请使用 `git reflog` 找到正确的回滚状态。例如：

```
# 使用 git reflog 撤销意外的 git reset 操作
git reflog
git reset HEAD@{2}
```

##### 识别引入错误的提交

`git bisect` 是一个用于追踪有问题提交的工具。假设我们有一个过去运行正常的测试脚本，我们可以使用 `git bisect run` 来识别有问题的提交。

```
$ git bisect run python test.py
```

此命令将切换到特定的提交，然后执行我们指定的命令，例如本例中的命令 `python test.py`。
或者，我们可以手动运行 `bisect` 命令来搜索有问题的提交。例如：

```
git bisect start
# 将当前提交标记为有问题
git bisect bad
# 将提交 v2.0.0 标记为良好（无错误）
git bisect good v2.0.0
```

`bisect` 命令将在 `v2.0.0` 和最新提交之间的提交历史中执行二分搜索，生成一个用于测试的状态。我们可以将每个生成的状态标记为

```
git bisect good
```

或

```
git bisect bad
```

`git bisect` 将继续搜索，直到它识别出导致问题的提交。发现后，它将显示一条消息，指定有问题的提交以及该提交更改的文件。

##### 分布在不同仓库中的子包

在某些项目中，部分模块是在独立的仓库中开发的。Git 子模块功能允许将其他仓库作为子目录包含在主仓库中。这些子模块的详细信息存储在 `.gitmodules` 文件中。

我们可以使用 `git clone` 命令的 `--recurse-submodules` 标志来克隆一个包含子模块的仓库。此命令首先克隆主项目。如果项目包含 `.gitmodules` 文件，则会根据该文件的内容下载子模块。例如，

```
$ git clone --recurse-submodules https://github.com/numpy/numpy
```

#### 1.3.2 测试 Python 程序

在 Python 编程中，由于语言的动态特性，测试尤为重要。与编译型语言不同，Python 没有编译阶段来检查语法和数据类型正确性。许多错误仅在运行时才会暴露。在开发量子化学程序时，开发者通常需要添加新功能或优化现有算法。测试用例对于验证新实现的代码是否产生预期输出且不破坏现有功能至关重要。测试有其自身的理论和方法论。如果你对此方面感兴趣，《软件测试经验教训》[22] 是一本学习如何有效设计和管理测试的优秀书籍。

##### 1.3.2.1 测试工具

有几种测试框架可用于管理 Python 程序中的测试。`pytest` 是最受欢迎的测试框架之一。要使用 `pytest` [23]，只需将测试代码放在一个函数中，并在函数名前加上 `test_` 前缀。在终端中执行以下命令时，`pytest` 可以自动发现这些测试函数：

```
$ pytest <filename_or_dir>
```

如果参数是一个目录，`pytest` 可以自动查找并运行该目录中的所有测试。完成后，`pytest` 可以生成一份全面的报告，包括发现的测试数量、通过的测试数量以及失败测试的详细信息。

开发者会创建 *单元测试* 和 *集成测试* 来验证代码的正确性和功能。单元测试旨在测试代码的单个函数或组件，确保它们产生预期的结果。通常，单元测试侧重于确认早期开发的函数在修改后仍能正确运行。关于开发量子化学解析积分的单元测试示例，可以在第 12 章的第 12.1.3.6 节中找到。另一方面，集成测试侧重于验证应用程序的各个组件能否协同工作。此外，测试中还有其他方面需要考虑：

- 代码覆盖率，可以帮助识别可能需要更多测试的区域。有各种指标来衡量代码覆盖率，例如语句覆盖率（衡量执行的行数）和分支覆盖率（评估所有可能分支中已执行的分支）。`pytest` 插件 `pytest-cov` 可用于报告这些覆盖率指标。
- 文档测试，利用文档字符串中的代码片段来测试 API 的功能。命令 `pytest --doctest-modules` 可以启动文档测试。
- 静态分析，检查源代码以识别编码风格、未使用变量、语法错误、类型相关错误以及其他潜在问题。Python 有几种流行的静态分析工具，例如 Pylint [24]、Ruff [25]、Flake8 [26]、mypy [27]。

测试应在干净且可重现的环境中执行。这可以通过使用 Python 虚拟环境或 Docker 容器来实现。例如，要在 Docker 容器中执行测试，我们可以创建一个名为 `test_all.sh` 的测试脚本

```
#!/bin/bash
pip install .
pytest .
```

并使用 docker 命令执行该脚本

```
$ docker run --rm --volume `pwd`:/src --workdir /src python:3.10 bash test_all.sh
```

##### 1.3.2.2 测试自动化

像 `pytest` 这样的工具简化了测试任务的执行和结果的汇总。测试自动化是实践中需要考虑的另一个重要事项。如果项目托管在 GitHub 或 GitLab 上，测试任务通常设置为持续集成（CI）作业，利用 GitHub Actions 或 GitLab CI/CD 运行器。我们将在第 1.3.5 节更详细地讨论 CI。

##### 1.3.2.3 配置测试以选择性执行

运行整个软件包的测试套件可能是一个耗时的过程。这可能会影响代码开发效率和计算资源的有效利用。为了减少测试持续时间，可以将测试作业配置为在遇到任何错误时提前终止。这在 `pytest` 中可以通过使用 `pytest -x` 选项来实现。此外，可以根据测试的特性将其组织成子集。通过选择性地执行测试，我们可以跳过资源密集型测试或不太关键的测试。在 `pytest` 中，这需要在 `pyproject.toml` 文件中配置一个 `[tool.pytest.ini_options]` 部分，该部分定义用于标记测试的特殊标签，例如，

```
[tool.pytest.ini_options]
markers = [
    "quick": marks tests as quick,
    "slow": marks tests as slow,
    "high_mem": marks tests with high memory usage,
]
```

单个测试可以用这些标记进行标注，例如，

```
import pytest
@pytest.mark.quick
def test_small_array():
    ...

import pytest
@pytest.mark.slow
def test_sparse_array():
    ...
```

当执行以下命令时：

```
$ pytest -m quick
```

只有标注了 `@pytest.mark.quick` 的测试才会被处理。

#### 1.3.3 编码风格和静态检查

PEP 8 [28] 是 Python 社区推荐的编码风格指南。它涵盖了缩进、行长度、空格、命名约定等方面，以增强代码的可读性和一致性。可以使用 Flake8 [26]、Ruff [25] 和 Pylint [24] 等工具来检查我们的 Python 程序是否符合这些推荐的指南。此外，这些工具还可以作为静态代码分析器来检测 Python 代码中的潜在错误。

这些工具使用起来非常简单。在命令行中，我们可以执行诸如 `flake8 path/to/your/code` 或 `pylint path/to/your/code` 之类的命令来报告代码中的风格违规和任何潜在问题。此外，它们可以在 IDE（集成开发环境）或代码编辑器中进行配置，提供实时反馈和建议 [29]。

这些工具默认强制执行的风格规则相当严格。在实践中，可能需要忽略某些规则。可以通过配置文件自定义 lint 规则。此外，一个常见的做法是在源代码中添加特定的派生标记来绕过某些检查。例如，如果在语句末尾添加标记

```
# noqa: rule-ID
```

则会绕过 Flake8 和 Ruff [30,31] 中的特定规则。Pylint 的自定义使用不同的标记：

```
# pylint: disable=rule-name
```

其中 `rule-name` 在 Pylint 文档 [32] 中指定。

#### 1.3.4 发布 Python 包

如果我们希望分发我们的程序供他人使用，有几种分发 Python 库的方法。在最简单的设置中，用户可以复制源代码并配置环境变量 `PYTHONPATH` 以访问新的 Python 功能。然而，这种方法不具有可扩展性。建议通过标准化流程发布程序项目，将库作为 PyPI 包或 Conda 包分发。以下是将库作为 PyPI 包分发的步骤：

1. 根据 Python 的打包约定组织源代码。
2. 在项目根目录中创建一个配置文件来存储元数据，例如包名称、版本和依赖项。
3. 构建程序并生成分发文件。
4. 将分发文件上传到 PyPI。

对于 Conda 包，过程类似。不同之处在于我们需要使用 Conda 构建系统来创建包文件，并将包文件上传到 Conda 仓库。

##### 1.3.4.1 Python 项目结构

按照惯例，建议 Python 项目的源代码遵循结构化的布局（例如 https://github.com/pypa/sampleproject）。关于 Python 项目的文件结构，一个非常好的参考可以在官方文档 *Python 打包用户指南* [33] 中找到。以下展示了一个 Python 包的常见布局。

```
.
├── doc
│   ├── conf.py
│   └── index.rst
├── LICENSE.txt
├── README.md
├── package_name
│   ├── __init__.py
│   ├── module1.py
│   └── subpackage
│       ├── __init__.py
│       └── module2.py
│       ...
├── ...
├── pyproject.toml
└── requirements.txt
```

## 1.3 管理 Python 项目

```
setup.py
└── tests
```

-   `doc` 目录包含以 reStructuredText 或 Markdown 格式编写的文档文件。可以使用文档工具 Sphinx [34] 从这些文件生成网页或 PDF 文档。
-   `README.md` 文件应包含包的简要介绍、简洁的安装说明以及简单的使用示例。
-   `pyproject.toml` 文件指定了包的元数据，包括项目信息、构建环境和安装选项。它也可用于存储测试、CI 任务和其他相关工具的配置。
-   `setup.py` 文件存储项目元数据、依赖项以及构建项目的配置。`setup.py` 脚本曾长期作为标准的包配置文件。它至今仍广泛存在于许多 Python 包中，作为管理项目的唯一配置。然而，现在更鼓励将项目元数据与构建脚本分离，并使用 `pyproject.toml` 管理元数据。
-   许多 Python 项目包含一个 `requirements.txt` 文件，它明确记录了所有依赖项，包括直接和间接依赖项的名称和版本。`requirements.txt` 文件主要用于设置可复现的环境。
-   可选地，可以创建一个 `MANIFEST.in` 文件来指定应包含（或排除）在包中的文件和目录。
-   包、子包和模块的源代码被组织并存储在 `src` 文件夹或以项目名称命名的文件夹中。

##### 1.3.4.2 用于 Python 包配置的 pyproject.toml 和 setup.py

包的元数据和安装选项可以在 `pyproject.toml` 文件、`setup.cfg` 文件中指定，或者直接在 `setup.py` 文件中的 `setup()` 函数参数中指定。如今，推荐的配置方法是使用 `pyproject.toml` 文件。让我们以 `pyldd` 工具为例来演示 `pyproject.toml` [35] 的配置。

`pyldd` 的 `pyproject.toml` 文件可以配置如下：

```
[project]
name = "pyldd"
version = "0.1.0"
description = "Tool for inspecting Python package dependencies"
readme = "README.md"
keywords = ["pychem-book", "ldd"]
dependencies = [
    "pipreqs>=0.4",
    "click"
]

[project.scripts]
pyldd = "pyldd.cli:main"
```

当一个包发布在 PyPI 上时，`[project]` 部分指定的字段会显示在项目的 PyPI 页面上，这有助于用户了解包的基本信息。在 `[project]` 部分，`name` 和 `version` 字段是必需的。其他字段，如 `description`、`readme` 和 `keywords`，是可选的。`dependencies` 字段指定了项目正常运行所需的包。为避免不同包之间潜在的冲突，通常不会严格指定依赖项的版本。

假设我们已经激活了一个虚拟环境 `/home/ubuntu/chem-env`。根据上面定义的 `pyproject.toml`，运行 `pip install` 将把 `pyldd` 包安装到 `/home/ubuntu/chem-env/lib/python3.10/site-packages` 目录中。此外，得益于 `[project.scripts]` 部分定义的字段，将创建一个名为 `/home/ubuntu/chem-env/bin/pyldd` 的可执行脚本。

当一个 Python 项目包含用 C 或 C++ 编写的模块时，需要在 `setup.py` 文件中配置编译设置。下面是一个用于 C/C++ 扩展的最小化 `setup.py` 文件示例。

```
from setuptools import setup, Extension
setup(ext_modules=[
    Extension(
        'example.simple_cpp',
        sources=['src/cpp/example_A.cpp', 'src/cpp/example_B.cpp'],
        language='c++',
    )],
)
```

在 `setup.py` 文件中，我们可以利用 `setuptools` 库中的 `setup()` 函数来定义扩展模块。`setup()` 的 `ext_modules` 选项指定了这些扩展应如何编译。它接受一个 `Extension` 对象列表，这些对象定义了构建每个扩展模块的源文件、编译器选项和其他设置。一旦配置好 `setup.py` 文件，运行 `python setup.py build_ext` 将编译并链接它们成共享库，这些库可以像普通 Python 模块一样被导入和使用。

请注意，`setup()` 函数和一些其他功能（如 `Extension`）在 `setuptools` 包和 Python 标准库 `distutils` 中都可用。`setuptools` 包提供了基于 `distutils` 的功能，但更适合由 `pip` 命令处理。尽管 `setuptools` 和 `distutils` 紧密相关，但在同一个 `setup.py` 脚本中同时使用它们可能会导致兼容性问题。建议仅使用 `setuptools` 包中的函数。我们将在第 8 章更详细地探讨编译扩展模块的方法。

在某些项目中，可能需要 Cython 来编译扩展模块。这意味着在运行 `setup.py` 文件进行编译之前，必须安装 Cython。

构建依赖项可以在 `pyproject.toml` 文件 [35] 中指定。例如，可以在 `[build-system]` 部分定义先决条件 `setuptools`、`wheel` 和 `cython`，如下所示：

```
[build-system]
requires = ['setuptools', 'wheel', 'cython']
```

构建依赖项应与 `[project]` 部分的 `dependencies` 字段中列出的安装要求区分开来。`[build-system]` 部分中提到的包仅在构建阶段安装。这些包不会包含在包的最终分发中。

##### 1.3.4.3 构建 wheels

Python 包有两种分发格式：

-   源码分发（`sdist`）。
-   二进制分发（`bdist`）。

`sdist` 是一个 `.tar.gz` 文件，包含构建和安装包所需的所有源代码和必要文件。如果包由 `setup.py` 管理，我们可以运行以下命令在项目的 `dist/` 目录下创建一个 `sdist` 文件，例如 `pyldd-0.1.0.tar.gz`。

```
$ python setup.py sdist
```

对于由 `pyproject.toml` 管理的项目，我们需要使用第三方库 `build` 包来生成 `sdist` 文件。

```
$ pip install build
$ python -m build -s .
```

`bdist` 也称为 `wheel`，它是一个 ZIP 归档文件，文件名后缀为 `.whl`。这意味着 wheel 文件的内容可以使用 `unzip` 命令解压。wheel 文件包含针对特定平台的预构建二进制文件。如果一个 Python 项目包含 C/C++ 扩展，安装其 `sdist` 包需要在安装时编译扩展，这可能不方便。wheel 发行版消除了在安装过程中编译扩展的需要，简化了安装。

要生成 wheel 文件，我们可以使用以下 `bdist_wheel` 命令。它会在 `dist/` 目录中生成一个 wheel 文件 `pyldd-0.1.0-py3-none-any.whl`。

```
$ pip install wheel
$ python setup.py bdist_wheel
```

对于由 `pyproject.toml` 管理的项目，可以使用 `build` 包编译 `bdist_wheel`：

```
$ pip install build
$ python -m build -w .
```

请注意，上述命令生成的 wheel 文件可能无法在其他用户的本地 Python 环境中运行。wheel 文件中的 C 扩展可能依赖于仅存在于构建 wheel 包的系统上的特定系统库。尽管在不同的 Python 环境中安装 `bdist` 包文件可能不会显示任何错误，但程序在运行时可能会因缺少依赖库而崩溃。

为确保跨平台兼容性，在发布 wheel 供公众使用之前，我们需要使用一个名为 `auditwheel` 的工具来验证和修复 wheel 文件中的二进制依赖项：

```
$ auditwheel -v repair dist/pyldd-0.1.0-py3-none-any.whl -w wheelhouse/
```

此命令将在 `wheelhouse/` 目录中生成一个新的 wheel 文件，其文件名包含平台特定信息。生成的 wheel 文件名不能随意更改。正如 PEP-0427 [36] 所述，wheel 的命名约定反映了该 wheel 支持的平台。`pip install` 命令依赖此命名约定来搜索兼容的 wheel。通过读取 wheel 的文件名，我们可以识别兼容的操作系统和 Python 版本。例如，文件名 `pyldd-0.1.0-py3-none-any.whl` 表明它是一个纯 Python 包，可以在任何平台上由任何 Python 3 解释器执行。相反，文件名 `numpy-1.26.4-cp310-cp310-macosx_11_0_arm64.whl` 表明此 wheel 专用于 Apple Silicon 平台，并且仅与 Python 3.10 兼容。托管在 `pypi.org` 服务器上的所有包都遵循此约定。

`sdist` 和 `bdist` 都可以使用 `twine` 等工具上传到 PyPI 服务器。

```
$ twine upload dist/pyldd-0.1.0.tar.gz
```

PyPI 服务器对包版本有非常严格的规则。如果上传历史中已存在某个版本，服务器将拒绝任何具有相同版本号的新上传，即使原始文件已从服务器中删除。版本检查基于 `pyproject.toml` 或 `setup.py` 中指定的元数据进行。仅更改文件名无法绕过版本检查。因此，在将包上传到 PyPI 服务器之前，应确保其正确性。

##### 1.3.4.4 PyPI 包中的文件

当以 `sdist` 或 wheel 格式打包项目时，`setup.py` 中的 `setuptools.find_packages` 函数，或 `pyproject.toml` 中的 `[options.packages.find]` 部分，可以自动定位并包含包中的所有 Python 模块，前提是存在 `__init__.py` 文件。因此，为确保包含所有 Python 源代码，我们可以在所有目录中创建 `__init__.py` 文件，即使它是一个空文件。

这些文件可以在 `MANIFEST.in` 中指定。除了单个文件，`MANIFEST.in` 配置还允许提供规则来匹配需要

##### 1.3.4.5 构建 Conda 包

除了为 PyPI 打包 wheel 发行版外，Conda 是另一个流行的分发包选项。虽然 wheel 提供了打包预编译二进制库的能力，但它们无法有效管理超出 Python 扩展范围的二进制库的复杂依赖树。由于打包和运行时环境之间的差异，`auditwheel` 对二进制库施加了严格的限制，以确保在各种系统上的兼容性。许多 `bdist` wheel 因这些限制而在 `auditwheel` 检查中失败。相比之下，Conda 不仅可以管理 Python 库，还可以管理系统库。Conda 包管理器可以为包构建和运行时提供一致的环境。Conda 包内对二进制库的限制要少得多。

要构建 Conda 包，我们需要一个 *Conda 配方* 文件 `meta.yaml` 来指定包的元数据。类似于 `pyproject.toml` 中记录的元数据，我们可以在 Conda 配方文件中定义名称、版本、描述、依赖项和其他信息。`conda-build` 工具需要这些信息来构建 Conda 包。

以 `pyldd` 项目为例，我们在 `pyldd` 仓库根目录下的 `conda-recipe` 目录中创建了一个 `meta.yaml` 文件。`meta.yaml` 文件的最小配置如下所示。

```
package:
  name: pyldd
  version: 0.1.0

source:
  path: ..

build:
  script: pip install --no-deps .

requirements:
  host:
    - python
  run: # List runtime dependencies here
    - python
    - click
```

接下来，我们可以安装 `conda-build` 包，并在 `pyldd` 根目录下执行以下命令来编译配方。

```
$ conda-build conda-recipe
```

此命令生成一个名为 `pyldd-0.1.0-py310_0.tar.bz2` 的 Conda 包。为了分发该包供他人使用，我们可以在 Conda 云上创建一个频道，并将新包上传到该频道。有关如何上传包的更多详细信息，请参阅 Conda 文档 [38]。

您可能已经注意到，在 `pyproject.toml` 文件（第 1.3.4.2 节）中，`pipreqs` 包在 `dependency` 字段中被列为必要依赖项。然而，在 Conda `meta.yaml` 中，该包并未被指定为依赖项。我们绕过了这个库，因为 Conda 包的依赖项必须是 Conda 包。Conda 包不能引用外部包，例如在 PyPI 上分发的包。例如，`pipreqs` 在 Conda 中不可用，因此不能在 `requirements` 条目中列出。

那么，我们如何在 Conda 包中管理外部依赖项呢？

一种策略是添加额外的频道，例如 `conda-forge` 频道。`conda-forge` 频道托管着大量的包。我们可以配置 `~/.condarc` 文件，在默认频道之外添加新频道，如下所示：

```
channels:
  - defaults
  - conda-forge
```

请注意，由于 `conda-forge` 上托管的包数量庞大，启用此频道可能会显著降低 Conda 命令的性能。

另一种方法是为 `pipreqs` 库创建一个 Conda 包，并将其发布到 Conda 云上的特定频道。然后可以将该频道添加到 `~/.condarc` 文件中。随后，`pipreqs` 包就可以作为运行时依赖项包含在 `meta.yaml` 中。

#### 1.3.5 CI 和 DevOps 工作流

持续集成和持续部署（CI/CD）是软件项目中常用的工作流，用于简化工程操作。CI/CD 工作流可以包含各种类型的作业。工作流的常见组件包括：

- *自动化测试*，确保对代码库所做的任何更改在合并到主分支之前都经过验证。
- *代码质量分析*，保持代码的可读性和一致性。
- *自动化构建*，编译代码并解析依赖项。如果代码构建正确，此作业会生成用于测试或发布的应用程序工件。
- *代码发布*，生成文档和发布说明，并将构建阶段生成的工件推送到特定的仓库。
- *通知*，将工作流生成的错误、警告或其他信息报告给特定用户。

当在 GitHub 等平台上托管代码库时，使用 GitHub Actions 执行 CI 工作流非常简单。GitHub Actions 在位于仓库 `.github/workflows` 目录中的 YAML 文件中定义。例如，让我们考虑一个用例：多个开发人员正在处理项目的不同功能，新功能通过 GitHub 拉取请求（PR）合并到主分支。为了确保新的拉取请求不会破坏代码库，我们可以创建一个在每次发出拉取请求时自动运行的操作。`.github/workflows/pr_test.yml` 可以配置为：

```yaml
name: Testing for PR
on: pull_request
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4                    # (1)
      - name: Set up Python
        uses: actions/setup-python@v4                # (2)
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: pip install -e . pytest                  # (3)
      - name: Static analysis
        uses: py-actions/flake8@v2                   # (4)
        with:
          max-line-length: 120
          path: src
      - name: Test with pytest                       # (5)
        run: |
          pytest tests/
```

此工作流定义了一个名为 `test` 的作业，该作业在 Ubuntu 环境上运行。每个作业可以包含多个步骤。在每个步骤中，可以使用预定义的 GitHub Action 来执行一系列流程，如第 (1)、(2)、(4) 行所示，或者运行由第 (3) 和 (5) 行中 `run` 键指定的 shell 脚本。预定义的 GitHub Actions 可以在 GitHub Marketplace 中找到。

使用 GitHub Actions 时，还有几个额外的要点需要注意：

- 令牌和安全风险。在某些工作流中，我们可能需要使用密码或令牌访问私有资源。密码和令牌不应硬编码在工作流或项目源代码的任何位置。推荐的方法是使用 GitHub 内置的 secrets 功能（图 1.3）来存储和管理令牌 [39]。
- 运行工作流的成本。GitHub 为工作流提供了一定的免费使用配额。在设计在 GitHub Actions 中运行的单元测试或其他类型的测试时，建议尽量减少其资源使用。

![](img/74e895dd743e9154cc4757af34beb267_54_0.png)

图 1.3
使用 GitHub secrets 管理密码和令牌。

##### 1.3.5.1 自托管运行器

GitHub Actions 可以配置为在 Microsoft Azure 云上执行。但是，如果作业需要专用硬件（例如 GPU）或需要访问不便通过互联网传输的数据，Microsoft Azure 云可能不是理想的选择。在这些情况下，自托管运行器可以是一个有用的替代方案。

为了说明如何使用自托管运行器，在以下示例中，我们将创建一个专门配置为运行依赖 GPU 的作业的运行器：

1. 在 GitHub 网页上进行配置，如图 1.4 所示。
2. 按照 GitHub 页面提供的说明下载并安装运行器包（图 1.5）。
3. 为本地运行器构建一个 Docker 镜像，其中包含 Nvidia GPU 运行时依赖项。

```
FROM nvidia/cuda:12.1.1-base-ubuntu22.04
RUN apt update && \
    apt install -y ca-certificates curl git python3 && \
    mkdir -p /home/runner
WORKDIR /home/runner
```

可以在本地创建名为 `local-gpu-runner:latest` 的 Docker 镜像：

## 1.3 管理 Python 项目

![](img/74e895dd743e9154cc4757af34beb267_55_0.png)

图 1.4
配置 GitHub 自托管运行器。

![](img/74e895dd743e9154cc4757af34beb267_55_1.png)

图 1.5
GitHub 自托管运行器的安装说明。

```bash
$ docker build -t local-gpu-runner:0.1 .
```

4. 创建一个 `docker-compose.yml` 文件来管理自托管运行器。

```yaml
version: "3.7"
services:
  runner:
    image: local-gpu-runner:latest
    volumes:
      - /data/github-runner:/home/runner
      - /data/modelA:/data
    command: /home/runner/run.sh
    runtime: nvidia
```

目录 `/data/github-runner` 是我们解压 actions-runner 包的文件夹。该目录包含一个脚本文件 `run.sh`，可以启动本地 action 运行器。请注意，`docker-compose` 文件中的 `runtime` 键被设置为 `nvidia`，这是一个为 Nvidia GPU 定制的 Docker 运行时。Docker 运行时需要在操作系统上单独安装 `nvidia-container-runtime` 包 [40]。然后我们可以通过执行以下命令来启动运行器：

```bash
$ docker-compose up -d
```

##### 1.3.5.2 PyPI 发布工作流

构建 wheel 包并通过 GitHub Action 将其发布到 PyPI 是一项非常常见的任务。因此，GitHub Marketplace 中有一些预定义的 action 可以自动化这项工作。在下面的配置中，我们利用预定义的 action 来自动化 PyPI 包的发布：

```yaml
name: Wheels
on:
  release:
    types:
      # 当新版本被标记时触发工作流
      - released
jobs:
  build_wheels:
    name: Wheels for Mac OS
    runs-on: macos-13
    steps:
      - uses: actions/checkout@v4
      - name: Build wheels
        uses: pypa/cibuildwheel@v2.14.1
      - name: Upload package to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          password: ${{ secrets.PYPI_API_TOKEN }}
```

### 1.4 模块化设计与面向对象编程

随着程序项目的发展和功能扩展，这些功能可以根据其共同特性进行组织。这导致了模块化设计，有时也形成了面向对象的代码结构。*面向对象编程*（OOP）是一种非常成功的编程范式，被许多编程项目所采用。在各种场景下，它提供了一种将编程抽象映射到待解决问题的自然方式。鉴于其流行性，不难找到关于 Python 中 OOP 的书籍和课程，例如 Luciano Ramalho 的 *Fluent Python* [41] 或 Allen B. Downey 的 *Think Python* [42]。

在量子化学领域，各种对象和概念都可以适应 OOP 框架。例如，原子、分子、波函数和哈密顿量等实体可以使用 OOP 类进行有效建模。此外，量子化学方法之间通常存在密切的联系。在量子化学方法之间通常可以观察到清晰的层次结构。因此，通过继承使用 OOP 类来组织这些方法是合乎逻辑的。如何将 OOP 设计应用于量子化学程序？关于这个主题的详细讨论将在第 13 章中呈现，届时我们将以平均场程序的设计为例。

尽管 OOP 是一种非常有用的范式，但应用 OOP 有时会带来各种挑战。其中一个挑战是*多重继承*。鉴于量子化学方法之间的复杂关系，可能希望使用多重继承来建模这些关系。然而，多重继承可能导致复杂性增加，并使代码难以理解。

OOP 中的另一个挑战出现在*并行编程*的背景下。并行计算是量子化学程序的一个重要方面。在处理可变对象（如波函数）时，必须仔细同步线程或进程之间的对象状态，以确保其一致性。同步的成本可能对并行程序的效率产生重大影响。这个问题将在第 10 章中进一步讨论。

#### 1.4.1 多重继承中的方法解析顺序

类继承允许子类访问在父类中开发的方法。在单继承的情况下，要确定子类将使用哪个方法，我们可以简单地递归跟踪父类，直到找到相关方法。在多重继承的情况下，确定要调用的正确方法更为复杂。当父类中发生方法名冲突时，实际调用哪个方法可能会有歧义。

例如，假设我们有一个自洽场（SCF）基类，其中有一个检查 SCF 收敛性的方法。我们可以为 Hartree-Fock 方法定义一个子类，该子类继承自 SCF 基类。此外，我们可能有一个用于 Kohn-Sham 密度泛函理论（DFT）方法的类，它使用不同的收敛性检查器。为了实现一个结合 Hartree-Fock 和 DFT 方法的混合 DFT 方法，我们创建一个同时继承自 Hartree-Fock 和 Kohn-Sham DFT 类的子类（图 1.6），这就导致了多重继承的使用。

![](img/74e895dd743e9154cc4757af34beb267_58_0.png)

图 1.6
Hartree-Fock、Kohn-Sham 和混合 DFT 类的简单类继承。

```python
class SelfConsistentField:
    def check_convergence(self):
        print('Default convergence checker')

class HartreeFock(SelfConsistentField):
    pass

class KohnShamDFT:
    def check_convergence(self):
        print('Convergence checker for DFT')

class HybridDFT(HartreeFock, KohnShamDFT):
    pass
```

当在 `HybridDFT` 类的实例中调用 `check_convergence` 方法时，它继承自哪个父类？
作为 DFT 类，我们可能希望 `HybridDFT` 类重用在父类 `KohnShamDFT` 中定义的方法。然而，在这个具有多重继承的类中，这个期望没有得到满足。通过执行下面的代码，我们可以观察到 `check_convergence` 方法实际上解析为在基类 `SelfConsistentField` 中实现的方法。

```
In [1]: HybridDFT().check_convergence()
Out[1]:
Default convergence checker
```

如果我们对 `KohnShamDFT` 类的实现做一个小改动（图 1.7）：

```python
class KohnShamDFT(SelfConsistentField):
    def check_convergence(self):
        print('Convergence checker for DFT')
```

![](img/74e895dd743e9154cc4757af34beb267_59_0.png)

图 1.7
Hartree-Fock、Kohn-Sham 和混合 DFT 类的修改版类继承。

那么 `check_convergence` 方法将转而使用 `KohnShamDFT` 类中的实现

```
In [2]: HybridDFT().check_convergence()
Out[2]:
Convergence checker for DFT
```

为什么如此微小的差异会导致这种情况？
以下是 Python 继承机制中发生的情况。当调用 `HybridDFT.check_convergence` 方法时，Python 按照称为方法解析顺序（MRO）的特定序列搜索该方法。如果方法名在多个类中找到，Python 会选择在 MRO 中首先出现的那个。
MRO 可以通过类的 `__mro__` 属性访问。在这个例子中，使用第一个版本的 `KohnShamDFT` 类，`HybridDFT` 类的 MRO 是

```
In [3]: HybridDFT.__mro__
Out[3]:
(<class 'HybridDFT'>, <class 'HartreeFock'>, <class 'SelfConsistentField'>,
 <class 'KohnShamDFT'>, <class 'object'>)
```

根据 MRO，Python 首先在 `SelfConsistentField` 基类中找到 `check_convergence` 方法。当使用第二个版本的 `KohnShamDFT` 类时，`HybridDFT` 类的 MRO 变为

```
(<class 'HybridDFT'>, <class 'HartreeFock'>, <class 'KohnShamDFT'>, <class
 'SelfConsistentField'>, <class 'object'>)
```

在这种情况下，Python 在 `KohnShamDFT` 类中定位到第一个可用的 `check_convergence` 方法。
Python 通过一种称为 C3 线性化 [43] 的特定算法来构建 MRO，以唯一确定 MRO。该算法旨在建立一个一致的

## 第一章 Python编程环境

对于多重继承类，这种方法能提供一致且可重现的MRO。虽然它保证了MRO的确定性，但这并不意味着多重继承类中的歧义性会降低。例如，我们上面展示的`HybridDFT`类的两个MRO之间的差异，是由次要父类`KohnShamDFT`中一个微小的层次结构差异引起的，这在处理子类`HybridDFT`时可能很容易被忽略。

为了减少面向对象程序中的歧义和混淆，建议尽可能限制多重继承的使用。如果多重继承不可避免，建议在子类中显式定义任何有歧义的方法，以确保清晰性。这可以通过直接调用所需父类的实现来实现。例如，可以在`HybridDFT.check_convergence`方法中显式调用`KohnShamDFT.check_convergence`方法：

```python
class HybridDFT(HartreeFock, KohnShamDFT):
    def check_convergence(self):
        return KohnShamDFT.check_convergence(self)
```

或者，可以将父类的方法显式赋值给子类的一个属性。

```python
class HybridDFT(HartreeFock, KohnShamDFT):
    check_convergence = KohnShamDFT.check_convergence
```

值得注意的是，在这个例子中，我们显式地拼写了父类的名称，而不是使用Python内置函数`super()`来确定父类。为什么我们在这里不使用`super()`函数呢？这是因为`super()`依赖于MRO来定位超类中的方法。在这个例子中，我们的目标是调用特定父类的方法，而不依赖于MRO。使用`super()`会重新引入MRO并导致歧义。

这就引出了一个相关的问题：在哪些场景下使用`super()`是有利的？考虑一种情况，我们需要访问父类中的每个重载方法。在这种场景下使用`super()`可以自动沿着MRO链定位并执行可用的方法，如下例所示：

```python
class SelfConsistentField:
    def check_convergence(self):
        print('Default convergence checker')
        # Some code to test convergence
        converged = ...
        return converged

class HartreeFock(SelfConsistentField):
    pass

class KohnShamDFT(SelfConsistentField):
    def check_convergence(self):
        print('Convergence checker for DFT')
        converged = ...
        return super().check_convergence() and converged

class HybridDFT(HartreeFock, KohnShamDFT):
    def check_convergence(self):
        print('Convergence checker for HybridDFT')
        converged = ...
        return super().check_convergence() and converged
```

在子类中无需指定要引用哪个父类。当从子类调用`check_convergence`方法时，它会触发父类中**每一个**`check_convergence`方法的执行。

```
In [1]: HybridDFT().check_convergence()
Out[1]:
Convergence checker for HybridDFT
Convergence checker for DFT
Default convergence checker
```

#### 1.4.2 Mixins

*Mixin*是面向对象程序中的一种设计策略，旨在促进代码重用并最小化继承层次结构中的方法冲突。本质上，Mixin是一组用于增强其他类功能的方法。从技术上讲，为了提供复杂的功能，可以通过类的多重继承来组合多个Mixin。理想情况下，类中的每个Mixin应该提供不同的功能。不同的Mixin应该提供正交的功能，以减少方法冲突的风险。

例如，通过采用Mixin的设计，`HybridDFT`类及其父类可以构建如下：

```python
class SelfConsistentField:
    pass

class HartreeFockMixin:
    pass

class KohnShamDFTMixin:
    pass

class SCFOptimizationMixin:
    def check_convergence(self):
        print('Default convergence checker')

class DFTOptimizationMixin(SCFOptimizationMixin):
    def check_convergence(self):
        super().check_convergence()
        print('Convergence checker for DFT')

class HartreeFock(SelfConsistentField, HartreeFockMixin,
    SCFOptimizationMixin):
    pass

class KohnShamDFT(SelfConsistentField, KohnShamDFTMixin,
    DFTOptimizationMixin):
    pass

class HybridDFT(SelfConsistentField, HartreeFockMixin, KohnShamDFTMixin,
    DFTOptimizationMixin):
    pass
```

`check_convergence`方法被放置在专门用于波函数优化的类中。类似地，每个理论模型的其他特性被分组并在各自的Mixin中实现。当开发一个新模型，例如`HybridDFT`类时，新类通过组装相关理论模型的Mixin来派生。这种类层次结构消除了`HybridDFT`类中`check_convergence`方法的歧义，因为唯一可用的候选方法由`DFTOptimizationMixin`类提供。

需要注意的是，Mixin并不能自动解决多重继承中的歧义。它需要仔细的设计和实现，以确保每个父类（包括基类和Mixin）都贡献一组不同的方法。Mixin方法本质上是多重继承的一种更复杂的形式。使用Mixin可能会使多重继承的场景进一步复杂化，并导致子类中出现各种意外的名称冲突。

例如，假设我们基于`HybridDFT`开发了一个新模型`ConstrainedHybridDFT`，它使用了一种新的优化算法，支持对电子密度局域性的约束。如果新类实现如下，我们将在`check_convergence`方法中遇到歧义。这是由于`OptimizationMixin`系列中的菱形继承结构（图1.8）造成的。

```python
class ConstrainedOptimizationMixin(SCFOptimizationMixin):
    def check_convergence(self):
        super().check_convergence()
        print('constrained optimization convergence checker')

class ConstrainedHybridDFT(HybridDFT, ConstrainedOptimizationMixin):
    pass
```

![](img/74e895dd743e9154cc4757af34beb267_63_0.png)

图1.8
`ConstrainedHybridDFT`类中的菱形继承。

### 1.5 使用IPython和Jupyter

IPython和Jupyter在数据科学和科学计算中被广泛使用。IPython是一个增强的Python shell，具有额外的功能，如智能制表符补全和可编辑的历史记录。Jupyter是一个基于Web的交互式计算平台，支持多种编程语言，如Python、R和Julia。Jupyter提供了一个notebook环境，允许在Web浏览器中进行交互式代码执行。

IPython和Jupyter的使用非常直观。输入一个问号

`<keyword>?`

可以访问函数的*文档字符串*，而输入两个问号

`<keyword>??`

则会额外显示源代码。在网上很容易找到IPython和Jupyter的生动演示。如果您以前从未使用过IPython或Jupyter，建议从这些优秀工具的在线教程开始学习[44]。

#### 1.5.1 启动配置

IPython和Jupyter Notebook共享相同的启动配置，这些配置是位于`~/.ipython/profile_default/startup/`文件夹中的Python脚本。我们可以在此目录中创建一个脚本来导入常用的库，例如：

```python
# Import regularly used libraries
import numpy as np
import pandas as pd
```

启动文件夹中的Python脚本将根据其文件名的顺序依次执行。如果不同脚本中配置了不同的启动操作，所有配置都将被执行。但是，对于在全局命名空间中定义的变量，后执行的脚本中的定义将覆盖先前脚本中的定义。

#### 1.5.2 扩展

Jupyter提供了多种扩展来增强Jupyter Notebook的功能。要在Jupyter中激活这些扩展，我们需要安装额外的库：

```
$ pip install jupyter jupyter_contrib_nbextensions "notebook~=6.0"
```

请注意，可能需要`notebook`包的旧版本，因为最新版本与Jupyter Notebook扩展不完全兼容。有许多常见的扩展可用，包括用于调试、自动补全、自动缩进、可视化、Git等的扩展。要在Jupyter中启用这些扩展，可以使用以下命令：

```
$ jupyter nbextension install extension-name --user
$ jupyter nbextension enable extension-name --user
$ jupyter nbextension list
```

此外，我们可以选择在Jupyter Notebook中加载哪些扩展，如图1.9所示。

在某些系统上，您可能实际上安装的是JupyterLab [45]而不是Jupyter Notebook。尽管这两个项目密切相关，但它们的扩展不可互换。之前的`jupyter nbextension`命令不适用于JupyterLab。要在JupyterLab中管理扩展，应使用`jupyter labextension`命令。

#### 1.5.3 Magics

IPython（和Jupyter）中的一个显著特性被称为*magics*。IPython magics是特殊的命令，它们将IPython单元格的内容作为输入并执行特定任务。例如，我们可以使用`%time` magic来测量代码块的执行时间。

```
In [1]: %%time
        a = set()
        for i in range(100000):
            a.add(i)
```

## 第1章 Python编程环境

![](img/74e895dd743e9154cc4757af34beb267_65_0.png)

**图 1.9**
在Jupyter Notebook中配置扩展。

```
CPU times: user 24 ms, sys: 4.05 ms, total: 28.1 ms
Wall time: 27.6 ms
```

IPython提供了哪些魔法命令？我们可以使用`%lsmagic`命令列出所有可用的魔法命令。除了IPython内置的魔法命令，我们还可以使用`%load_ext`命令加载魔法扩展。例如，可以将一个用于Cython编译器（更多细节见第9章）的魔法命令加载到IPython中。以标准方式使用Cython通常涉及复杂的设置。`%cython`魔法命令使我们能够以简单的方式在IPython shell中编译函数。

```
In [2]: %load_ext cython

In [3]: %%cython
        def incremental_set():
            a = set()
            for i in range(100000):
                a.add(i)

In [4]: %time incremental_set()
CPU times: user 1.74 ms, sys: 8.2 ms, total: 9.94 ms
Wall time: 10 ms
```

此外，我们可以通过IPython提供的接口来自定义魔法命令[46]。例如，我们可以创建一个魔法命令，将AI工具集成到我们的编程工作流中。这里，我们以OpenAI的ChatGPT为例，自定义一个魔法命令，使其充当AI编程助手：

```python
try:
    import openai
except ImportError:
    pass
else:
    from IPython.core.magic import register_cell_magic

    @register_cell_magic
    def hello_gpt(line, cell):
        client = openai.OpenAI(api_key='YOUR OPENAI TOKEN STRING')
        prompts = [{'role': 'system', 'content': '''
- You are an AI programming assistant.
- The output should be in a single code block.
- Skip any installation instructions or basic usages.
- When explaining the techniques, write them as comments within the generated code.
- Avoid wrapping the response in triple backticks.
'''}, {'role': 'user', 'content': f'Create a Python function\n{cell}.'}]
        ret = client.chat.completions.create(
            model='gpt-4-turbo',
            messages=prompts,
            max_tokens=1000,
            timeout=20,
            temperature=0.7,
        )
        print(ret.choices[0].message.content)
```

此代码应放置在IPython启动目录内的脚本文件中。当启动IPython或Jupyter Notebook时，新的单元格魔法命令`%%hello_gpt`将被自动注册。在Jupyter Notebook中，我们可以使用此单元格魔法命令根据单元格块中指定的需求生成代码。

```
In [2]: %%hello_gpt
        # This function uses chatgpt API to generate code as requested
        def query_gpt(request):
Out[2]:
def query_gpt(request):
    import openai
    ...
    try:
        response = openai.Completion.create(
            engine=model,
            prompt=request,
            max_tokens=150
)
...
```

#### 1.5.4 远程执行

Jupyter Notebook不仅限于在本地机器上使用。我们可以在远程机器上启动一个Jupyter内核，并通过本地Web浏览器与其交互。以下命令可以启动一个Jupyter Notebook内核并显示登录方式，其中包括服务器URL和用于登录的密码令牌。使用此URL和密码令牌，我们可以访问远程Jupyter Notebook服务器。

```
$ jupyter notebook --no-browser --ip "*"
```

![](img/74e895dd743e9154cc4757af34beb267_67_0.png)

**图 1.10**
通过中间服务器远程执行Jupyter Notebook。

如果Jupyter内核是在公网访问受限的集群上启动的，我们可以通过SSH隧道访问Jupyter Notebook内核，如图1.10所示。假设存在一个*中间服务器*，Jupyter内核和客户端都可以连接到该服务器，我们可以建立一个SSH隧道，将请求从中间服务器转发到远程计算服务器。要配置此隧道，可以在*远程服务器*上执行以下命令：

```
$ ssh -fN -R 18888:localhost:8888 intermediate_server_ip
```

然后，通过访问URL https://<intermediate_server_ip>:18888，我们就可以访问远程的Jupyter Notebook。

### 总结

本章探讨了Python编程环境和Python包生态系统的各个方面，包括：

- Python运行时的机制。
- Python包管理系统。
- 如何创建和管理隔离的Python运行时环境。
- 如何管理Python项目。
- 如何发布Python包。
- 面向对象Python项目的设计原则。
- IPython和Jupyter Notebook的配置。

这些主题在学习Python编程的过程中经常被忽视。然而，在实践中，它们是人们可能经常遇到的常见问题。投入时间理解这些技术方面是有益的。像Git、Docker和CI/CD工作流这样的技术，虽然并非Python编程所独有，但在Python应用程序开发中被广泛使用。熟悉这些技术可以大大提高程序开发和科学研究的效率。

### 参考文献

[1] The pip developers, Configuration of pip, https://pip.pypa.io/en/stable/topics/configuration/, 2024.
[2] Python Packaging Authority, Hosting your own simple repository, https://packaging.python.org/en/latest/guides/hosting-your-own-index/, 2024.
[3] Python Packaging Authority, Packaging namespace packages, https://packaging.python.org/en/latest/guides/packaging-namespace-packages/, 2024.
[4] E.V. Smith, Pep 420 – implicit namespace packages, https://peps.python.org/pep-0420/, Apr. 2012.
[5] A. Ronacher, Click documentation, https://click.palletsprojects.com/en/8.1.x/, 2024.
[6] S. Ramírez, Typer, https://typer.tiangolo.com/, 2024.
[7] Google, Python fire, https://google.github.io/python-fire/, 2024.
[8] A. Ronacher, Click documentation - shell completion, https://click.palletsprojects.com/en/8.1.x/shell-completion/, 2024.
[9] Conda Development Team, Anaconda documentation, https://docs.anaconda.com/anaconda/index.html, 2024.
[10] QuantStack & mamba contributors, Mamba documentation, https://mamba.readthedocs.io/en/latest/, 2024.
[11] Conda Development Team, Manage environments - conda documentation, https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html, 2023.
[12] W. Felter, A. Ferreira, R. Rajamony, J. Rubio, An updated performance comparison of virtual machines and Linux containers, in: 2015 IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), 2015, pp. 171–172, https://doi.org/10.1109/ISPASS.2015.7095802.
[13] P. Saha, A. Beltre, P. Uminski, M. Govindaraju, Evaluation of docker containers for scientific workloads in the cloud, in: Proceedings of the Practice and Experience on Advanced Research Computing: Seamless Creativity, PEARC '18, Association for Computing Machinery, New York, NY, USA, 2018, pp. 1–8, https://doi.org/10.1145/3219104.3229280.
[14] Docker, Inc., Docker documentation, https://docs.docker.com/manuals/, 2024.
[15] Docker, Inc., Run the docker daemon as a non-root user (rootless mode), https://docs.docker.com/engine/security/rootless/, 2024.
[16] The PyPy Team, PyPy documentation, https://pypy.org/features.html, 2024.
[17] M. Herman, Setting up a private PyPI server, https://testdriven.io/blog/private-pypi/, Jul. 2022.
[18] Docker, Inc., Dockerfile reference, https://docs.docker.com/reference/dockerfile/, 2024.
[19] S. Chacon, B. Straub, Pro Git: Everything You Need to Know About Git, 2nd edition, Apress, 2014, https://git-scm.com/book/en/v2.
[20] GitHub, Inc., Incorporating changes from a pull request, https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request, 2024.
[21] GitHub, Inc., Syncing a fork, https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork, 2024.
[22] C. Kaner, J. Bach, B. Pettichord, Lessons Learned in Software Testing, John Wiley & Sons, Inc., USA, 2001.
[23] D. Hillard, Effective Python testing with pytest, https://realpython.com/pytest-python-testing/, 2020.
[24] Logilab and Pylint contributors, Pylint documentation, https://pylint.readthedocs.io/en/stable/, 2024.
[25] Astral, Ruff documentation, https://docs.astral.sh/ruff/, 2024.
[26] I. Cordasco, Flake8 documentation, https://flake8.pycqa.org/en/latest/, 2024.
[27] J. Lehtosalo, Mypy documentation, https://mypy.readthedocs.io/en/stable/, 2024.
[28] G. van Rossum, B. Warsaw, N. Coghlan, Pep 8 – style guide for Python code, https://peps.python.org/pep-0008/, 2001.
[29] Microsoft, Pylint extension for visual studio code, https://marketplace.visualstudio.com/items?itemName=ms-python.pylint, 2024.
[30] G. McConnaughey, The big ol’ list of rules, https://www.flake8rules.com/, 2024.
[31] Astral, The Ruff Linter - error suppression, https://docs.astral.sh/ruff/linter/#error-suppression, 2024.
[32] Logilab and Pylint contributors, Pylint checkers’ options and switches, https://pylint.readthedocs.io/en/latest/user_guide/checkers/features.html, 2024.
[33] Python Packaging Authority, Packaging Python projects, https://packaging.python.org/en/latest/tutorials/packaging-projects/, 2024.
[34] Read the Docs, Inc & contributors, Getting started with sphinx, https://docs.readthedocs.io/en/stable/intro/getting-started-with-sphinx.html, 2024.
[35] Python Packaging Authority, pyproject.toml specification, https://packaging.python.org/en/latest/specifications/pyproject-toml/#pyproject-toml-spec, 2024.
[36] D. Holth, Pep 427 – the wheel binary package format 1.0, https://peps.python.org/pep-0427/#file-name-convention, Sep. 2012.
[37] Python Packaging Authority, Controlling files in the distribution, https://setuptools.pypa.io/en/latest/userguide/miscellaneous.html, 2024.
[38] Anaconda, Inc., Channels and packages, https://enterprise-docs.anaconda.com/en/latest/data-science-workflows/packages/channels.html#uploading-a-package-to-a-channel, 2024.
[39] GitHub, Inc., Using secrets in GitHub actions, https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions, 2024.
[40] NVIDIA Corporation, Installing the NVIDIA container toolkit, https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html, 2024.
[41] L. Ramalho, Fluent Python: Clear, Concise, and Effective Programming, O’Reilly Media, 2015, https://books.google.co.in/books?id=bIZHCgAAQBAJ.
[42] A. Downey, Think Python. How to Think Like a Computer Scientist, 2nd edition, Green Tea Press, Needham, Massachusetts, 2014.
[43] M. Simionato, The Python 2.3 method resolution order, https://www.python.org/download/releases/2.3/mro/, 2003.

## 第1章 Python编程环境

[44] Jupyter团队，《Jupyter Notebook》，https://jupyter-notebook.readthedocs.io/en/latest/notebook.html，2024年。

[45] Jupyter项目，《Jupyterlab文档》，https://jupyterlab.readthedocs.io/en/latest/，2024年。

[46] IPython开发团队，《IPython文档 - 定义自定义魔法命令》，https://ipython.readthedocs.io/en/stable/config/custommagics.html#defining-custom-magics，2024年。

## 第2章 数据处理

NumPy和Pandas是Python数据处理和科学计算生态系统的基石。使用NumPy和Pandas进行数据处理通常很直接。你可能已经在工作中使用它们很长时间了。然而，在应用中使用这些工具时，你可能遇到过各种问题，例如：

- 当我修改一个数组时，为什么另一个数组的数据也随之改变？
- 如何在不使用循环的情况下访问高维数组的一小块数据？
- 我知道NumPy的花式索引功能强大，但我觉得它难以理解。如何更有效地读写NumPy花式索引代码？
- 为什么我的NumPy程序比预期使用更多内存？这些内存都用到哪里去了？
- 我偶尔在程序中遇到`nan`。这些`nan`值从何而来，如何避免它们？
- 有时我可以使用类似NumPy数组的索引方法访问Pandas对象的元素，但有时这要么失败，要么行为不正确。Pandas和NumPy的索引方法之间是否存在联系？

为了解答这些问题，我们需要更深入地理解NumPy和Pandas的工作原理。这种理解涉及两个关键方面：

1. NumPy和Pandas对象中的数据是如何组织的？
2. 数据类型是如何管理的？

本章的讨论将基于这些考量展开。

理解NumPy和Pandas中的数据结构和数据类型管理至关重要。这些知识不仅能让我们更有效地使用这些工具，也是进一步利用编译技术进行优化的基础知识。数值计算的编译优化技术将在第8章和第9章中更详细地讨论。

在本章中，我们将偶尔从硬件和操作系统的角度分析数值计算技术。理解这些技术背景有助于编写高效的程序。但是，如果你对底层系统的细节不感兴趣，可以跳过这些技术讨论。这些见解旨在加深我们对数值计算工具设计的理解，但它们对于使用这些工具并非必需。

### 2.1 使用NumPy进行向量化数据处理

在使用Python列表时，处理每个元素除了基本的算术计算外，还涉及多个操作。这些操作包括类型检查、访问底层方法以及管理对象生命周期。在数值计算中，列表的元素通常具有相同的数据类型。以向量化的方式将它们作为NumPy数组处理更为高效。NumPy的高效率可以归因于几个关键方面：

- 消除了与类型检查相关的开销。
- 在编译代码中执行算术运算。
- 由于固定的数据类型和大小，加速了元素的访问。
- 由于更高效的内存使用，提高了缓存利用率。

NumPy模块通常使用别名`np`导入：

```python
import numpy as np
```

在本书中，我们将遵循这一导入约定。

#### 2.1.1 NumPy基础

如果你是NumPy的初学者，有许多资源可以帮助你快速学习其基础知识。除了NumPy官方教程[https://numpy.org/doc/stable/user/absolute_beginners.html](https://numpy.org/doc/stable/user/absolute_beginners.html)之外，还有几份有用的材料可供参考。

- Justin Johnson的《*Python Numpy Tutorial (with Jupyter and Colab)*》，可在[https://cs231n.github.io/python-numpy-tutorial/](https://cs231n.github.io/python-numpy-tutorial/)访问。这是一个交互式教程，允许你在Jupyter Notebook中使用NumPy代码示例。
- 《*Scientific Python Lectures*》全面介绍了NumPy的基础和高级功能，并附有许多说明性图表。本书可在[https://lectures.scientific-python.org/](https://lectures.scientific-python.org/)获取。
- NumPy学习文档可在[https://numpy.org/learn/](https://numpy.org/learn/)获取。该网页收集了针对不同水平NumPy（和SciPy）用户的多种学习材料。

我们无意复制现有优秀NumPy学习资源的内容。下面，我们将简要分类介绍NumPy的基本功能，并列出每个类别中最常用的一些函数：

- *创建用于存储数据的数组。* 创建数组最直接的方法是`np.array`函数，它可以将Python列表或元组转换为NumPy数组。此外，还有各种用于创建数组的函数，例如
  - `np.zeros`
  - `np.zeros_like`
  - `np.empty`
  - `np.empty_like`
  - `np.ones`
  - `np.full`
  - `np.identity`
  - `np.eye`
  - `np.random.rand`
  - `np.arange`
- *重组数组。* 常用函数包括
  - `np.reshape`
  - `np.split`
  - `np.roll`
  - `np.transpose`
  - `np.concatenate`
  - `np.stack`
  - `np.hstack`
  - `np.vstack`
  - `np.append`
  - `np.ravel`
  - `np.flatten`
  - `np.swapaxes`
  - `np.rollaxis`
  - `np.sort`
  - `np.partition`
- *访问数组的某些元素，例如*
  - `np.diag`
  - `np.tril`
  - `np.triu`
- *数组中某些元素的索引，例如*
  - `np.where`
  - `np.argwhere`
  - `np.argmax`
  - `np.argmin`
  - `np.argpartition`
  - `np.argsort`
  - `np.diag_indices`
  - `np.tril_indices`
  - `np.triu_indices`
  - `np.unique`
- *逐元素算术运算，例如*
  - `np.exp`
  - `np.sum`
  - `np.cumsum`
  - `np.any`
  - `np.min`
- *线性代数运算，例如*
  - `np.dot`
  - `np.roots`
  - `np.linalg.norm`
  - `np.linalg.eigh`
  - `np.linalg.solve`
- *用于附加功能的子模块*
  - `linalg`模块用于线性代数函数。
  - `polynomial`模块用于特殊多项式。
  - `random`模块用于随机数生成。
  - `ma`模块用于掩码数组，支持对包含缺失值或无效值的数组进行操作。
  - `ctypeslib`模块包含Python ctypes模块的实用函数。
  - `fft`模块用于离散傅里叶变换。

#### 2.1.2 通用函数（ufunc）

通用函数（ufunc）是NumPy数组的基本操作。Ufunc可以对NumPy数组中的元素执行逐元素操作。基本的算术运算符（+、-、*、/、**、//、<<、>>、|和^）都以ufunc风格运行。大多数算术函数，如`np.sqrt`、`np.add`、`np.floor`、`np.log`和`np.cos`，也是ufunc [1]。

Ufunc允许我们用单个命令操作整个数组对象，从而避免了缓慢的Python循环。NumPy的ufunc在内部对算术运算进行向量化，这使得它们在处理单个元素时比Python循环更高效。

为了提高ufunc的性能，有几个策略值得考虑：

- 最好在具有相似连续数据布局的数组对象上使用ufunc。在这种情况下，NumPy可以制定一个最优的遍历计划来遍历数组中的元素。在具有完全相反数据布局的数组上应用ufunc会导致性能下降。例如，对于方阵`a`，操作`a + a.T`比`a + a`慢得多。在第2.1.7节中，我们将进一步探讨NumPy数组的数据布局及其对ufunc的影响。
- Ufunc提供了一个关键字参数`out`，允许指定一个输出数组来存储结果。这个关键字参数可以提高ufunc的性能，因为它消除了为输出重复分配内存的需要。

让我们通过以下示例来说明使用 `out` 关键字进行输出存储的优势。考虑在分布函数 $P(x) = x \exp(-ax^2)$ (2.1) 中，沿正 $x$ 轴寻找满足 $P(x) = \epsilon$ 的点的任务。

这个问题可以使用不动点迭代来求解：

$x_{i+1} = \sqrt{\frac{1}{a} \log\left(\frac{x_i}{\epsilon}\right)}$ (2.2)

我们可以使用 ufuncs 来实现这个迭代：

```python
def search(a, eps=1e-9):
    x = np.full_like(a, 1e3)
    xlast = np.zeros_like(a)
    while np.any(abs(x - xlast) > eps):
        xlast = x
        x = np.sqrt(np.log(x/eps)/a)
    return x
```

在每次迭代中，中间步骤会创建四个额外的临时数组，分别对应于 `x/eps`、`np.log`、`/a` 和 `np.sqrt` 操作。考虑到 `x` 和 `xlast` 数组，此函数所需的内存空间是 `a` 数组的六倍多。分配和管理这些额外数组可能会带来显著的开销，尤其是对于大型输入数组。为了解决这个开销，我们可以为输出存储指定 `out` 关键字，从而得到以下实现：

```python
def search(a, eps=1e-9):
    x = np.full_like(a, 1e3)
    xlast = np.zeros_like(a)
    while np.any(abs(x - xlast) > eps):
        xlast, x = x, np.sqrt(np.divide(np.log(np.divide(
            x, eps, out=xlast), out=xlast), a, out=xlast), out=xlast)
    return x
```

这个版本重用了 `xlast` 数组的内存空间来存储中间结果。调用 `np.sqrt` 函数后，更新后的结果存储在 `xlast` 中。然后我们交换 `x` 和 `xlast` 对象以更新 `x` 的值。这种实现只需要 `x` 和 `xlast` 的内存空间，有效地减少了内存消耗和内存分配的开销。

重用 ufuncs 的输出存储与就地操作密切相关。

#### 2.1.3 就地操作

当使用标准 Python 运算符（+、-、*、/、**、//、<<、>>）应用 ufuncs 时，它会生成一个新对象来保存结果。这意味着原始数组保持不变。相比之下，*就地操作*（带有等号的标准运算符，如 +=、>>=）直接在其自身的内存空间中修改数据，而不是创建一个新对象来保存结果。

通常，就地操作比普通操作更快，因为它们提高了内存效率：

- 它们通过消除分配新内存的需要来减少内存管理开销。
- 它们减少了*缺页错误* [2] 的发生频率，因为缺页错误通常在访问新分配的内存时发生。
- 重用的内存空间更有可能已经映射在 CPU 缓存中，从而提高了*缓存命中率*。

然而，使用就地操作需要额外的谨慎，并对程序中的数据关系有更深入的理解。当用就地操作替换普通操作时，可能会遇到在普通操作中不会出现的错误。对一个数组执行就地操作可能会无意中改变其他数组的内容，因为 NumPy 数组可能与其他数组共享数据。为了安全地实现就地操作，确保一个数组是否与其他数组共享内存至关重要。在第 2.1.8 节中，我们将通过数组视图技术讨论更多关于数组之间数据共享的技术细节。

就地操作无法自动处理结果的数据类型转换。当操作涉及不同数据类型的数组时，如果操作预期产生与输出数组提供的数据类型不同的数据类型，此限制可能导致程序失败。例如，对于不兼容的数据类型，可能会收到以下错误：

```
In [1]: a = np.arange(3)
        a /= 2
UFuncTypeError: Cannot cast ufunc 'divide' output from dtype('float64') to
dtype('int64') with casting rule 'same_kind'
```

幸运的是，NumPy 可以检测到由就地操作引起的大多数数据类型不兼容性并引发错误。这些错误通常很容易根据打印的错误信息捕获和修复。

#### 2.1.4 广播

如果 ufuncs 的输入数组具有不同的形状，ufuncs 会使用一种称为广播的方法对输入数组应用操作。广播遵循两条规则：

- 填充维度。如果数组的维度数量不同，广播会自动扩展维度。维度较少的数组会自动在左侧填充新的轴，每个轴的维度大小为 1，直到数组具有相同数量的维度。例如，语句 `np.eye(3) * 5` 等同于

```python
np.eye(3) * np.array(5)[np.newaxis, np.newaxis]
```

其中 `np.array(5)[np.newaxis, np.newaxis]` 将产生一个 1 × 1 的数组，等同于 `array([[5]])`。

- 兼容维度。如果对应维度的大小相同，或者其中一个等于 1，则维度是兼容的。当一个数组的某个维度大小为 1 时，广播会将该维度中的元素视为被复制以匹配另一个数组对应维度的大小。例如，前面的语句 `np.eye(3) * 5` 等同于

```python
np.eye(3) * np.array([[5, 5, 5]])
```

并且第二个数组可以进一步跨行广播，就像执行

```python
np.eye(3) * np.array([[5, 5, 5], [5, 5, 5], [5, 5, 5]])
```

在前面的例子中，我们提到了使用 `np.newaxis` 为数组添加新维度。通过在数组中的任何位置插入 `np.newaxis`，我们可以在该位置添加一个维度大小为 1 的新轴。Python 内置关键字 `None` 与 `np.newaxis` 同义，并且在许多程序中经常使用。例如，语句 `np.array(5)[np.newaxis, np.newaxis]` 和 `np.array(5)[None, None]` 将产生相同的结果。

应该注意的是，添加了 `np.newaxis` 的数组只是原始数组的一个视图。此操作等同于使用 `reshape` 函数，在输出形状中添加一个大小为 1 的额外维度，例如 `np.array(5).reshape((1, 1))`。使用 `np.newaxis` 进行维度扩展比 `reshape` 更直接，因为它无需考虑数组的原始形状。

通过结合 `np.newaxis`、广播和 ufuncs，我们可以用简洁的代码完成原本需要使用嵌套循环的任务。例如，考虑一个场景，我们有一组点的笛卡尔坐标，需要计算成对距离。使用嵌套循环的传统方法需要以下代码：

```python
points = np.random.rand(10, 3)
dist = np.zeros((10, 10))
for i, ri in enumerate(points):
    for j, rj in enumerate(points):
        rij = ri - rj
        dist[i,j] = sum(rij**2)**.5
```

使用广播，这段代码简化为一行：

```python
dist = np.sum((points[:,None] - points)**2, axis=-1)**.5
```

广播与 ufuncs 结合使用，是极大地提高 NumPy 代码效率和表达力的基本工具。它们在 NumPy 的各种场景中被广泛使用，尤其是在数组索引中。

#### 2.1.5 花式索引

NumPy 中的花式索引允许我们通过单个索引操作访问多个元素。对于一维数组，理解花式索引的工作原理并不困难，例如下面的例子：

```
In [1]: a = np.arange(0, 20, 3)
        idx = [4, 1, 3]
        print(a[idx])
Out[1]:
array([12, 3, 9])
```

一些程序员在处理高维数组时可能会觉得花式索引代码难以理解。这里有一种理解花式索引的方法，可以分解为三个步骤。

1. 使用索引构建地址数组。在地址构建过程中应应用广播规则。
2. 确定输出数组的形状和数据类型。具体来说，地址数组（来自上一步）的形状决定了输出数组的形状。输出数组保留与输入数组相同的数据类型。
3. 将地址数组展平，并使用它从展平的输入数组中选择元素。然后将选定的元素填充到输出数组中。

以下函数演示了此元素选择过程：

```python
def fancy_index_decomposed(a, idxs):
    # 步骤 1，构建地址
    addr = 0
    for i, idx in enumerate(idxs):
        stride = np.prod(a.shape[i+1:], dtype=int)
        if isinstance(idx, slice):
            addr = addr + stride * np.arange(idx.start, idx.stop, idx.step)
        else:
            addr = addr + stride * np.array(idx)

    # 步骤 2，获取数据，作为一维数组
    data = a.ravel()[addr.ravel()]
    # 步骤 3，格式化数据
    output = data.reshape(addr.shape)
    return output
```

### 2.1 使用NumPy进行向量化数据处理

这种分解方法可以帮助我们理解复杂的花式索引代码。例如，考虑以下从矩阵中选择元素的嵌套循环：

```python
output = np.empty((len(idx1), len(idx2)), dtype=a.dtype)
for i, n in enumerate(idx1):
    for j, m in enumerate(idx2):
        output[i,j] = a[n,m]
```

输出数组的形状是 `(len(idx1), len(idx2))`。为了匹配这个形状，地址数组应该通过 `idx1[:,None]` 和 `idx2` 之间的广播来构建。输出数组的行来自 `idx1`，列来自 `idx2`。因此，`idx1` 应该位于数组 `a` 的行维度，而 `idx2` 位于列维度。可以推导出一个高效的花式索引表达式来替代嵌套循环：

```python
output = a[idx1[:,None], idx2]
```

接下来，让我们交换索引 `idx1` 和 `idx2` 的形状，并考察以下花式索引表达式的效果：

```python
output = a[idx1, idx2[:,None]]
```

由于 `idx1` 和 `idx2[:,None]` 之间的广播，我们可以预期 `idx2` 选择的元素将贡献给输出数组的行，而 `idx1` 将贡献给列。`idx1` 中的元素选择数组 `a` 的行，并在 `fancy_index_decomposed` 函数中充当地址数组的列。当地址数组被展平时，它对应于最内层的循环。因此，花式索引代码的效果等同于以下嵌套循环：

```python
for j, m in enumerate(idx2):
    for i, n in enumerate(idx1):
        output[j,i] = a[n,m]
```

这是一个使用二维索引的更复杂的例子。

```python
a = np.zeros((n, m))
b = np.random.rand(n, m)
lookup = np.random.rand(n, m).argsort(axis=1)
a[np.arange(n)[:,None], lookup] = b
```

尽管被索引的数组 `a` 作为赋值的输出，我们仍然可以利用花式索引操作的规则来选择数组 `a` 中的元素。然后，这些选中的元素被数组 `b` 中对应的元素替换。数组 `a` 的行使用连续的整数序列 `np.arange(n)[:,None]` 进行索引，这意味着输出中的行位置直接映射自原始数组。输出数组中的列选择由二维数组 `lookup` 控制。`lookup` 是一个 $n \times m$ 的整数矩阵，其中 $n$ 行可以提供不同的列位置。当应用地址数组

```python
np.arange(n)[:,None] * m + lookup
```

到 `a` 时，第 i 行的地址与使用语句 `a[i,lookup[i,:]]` 索引 `a` 的元素具有相同的效果。因此，花式索引赋值代码以等同于以下嵌套循环的方式执行元素选择。

```python
for i in range(n):
    a[i,lookup[i,:]] = b[i,:]
```

此代码将数组 `b` 的每一行分配到数组 `a` 的相应行中，位置由 `lookup` 数组指定。

如果我们想获得一个数组 `at`，使得 `at = a.T`，换句话说，将 `b` 分配到 `at.T`，如下所示：

```python
b -> (at.T)[np.arange(n)[:,None], lookup]
```

以下哪个花式索引赋值可以实现这个要求？此外，其他语句中可能存在什么问题？我们将这个问题留给读者。你可以运用上述相同的程序来分析花式索引以及过程中可能出现的任何错误。

```python
# at = np.zeros((m, n))
at[np.arange(n), lookup] = b
at[np.arange(n), lookup.T] = b.T
at[lookup, np.arange(n)] = b
at[lookup.T, np.arange(n)] = b.T
at[lookup, np.arange(n)[:,None]] = b
at[lookup.T, np.arange(n)[:,None]] = b.T
```

在各种场景中，你可能会遇到 `np.ix_` 方法，它用于选择高维数组的子块，例如：

```python
a[np.ix_(idx1, idx2, idx3)]
```

`np.ix_` 方法可以为参数中的索引添加适当的 `newaxis`，将其转换为花式索引语法。前面的 `np.ix_` 索引代码等同于以下花式索引：

```python
a[idx1[:,None,None], idx2[:,None], idx3]
```

花式索引和切片可以一起使用，但组合多个索引和切片可能导致更复杂的索引行为。考虑以下示例中索引和切片的组合：

```python
In [2]: a = np.ones((5,5,5,5))
       idx = np.arange(2)
       print(a[idx,idx,:,:].shape)
       print(a[:,idx,idx,:].shape)
       print(a[:,:,idx,idx].shape)
       print(a[:,idx,:,idx].shape)
       print(a[idx,:,:,idx].shape)
       print(a[idx,:,idx,:].shape)
Out[2]:
(2, 5, 5)
(5, 2, 5)
(5, 5, 2)
(2, 5, 5)
(2, 5, 5)
(2, 5, 5)
```

关于多个索引的位置，有两种不同的情况，如本例所示。它们使用不同的方法处理：

- 当索引彼此相邻时，它们的作用类似于切片操作。与索引对应的维度被聚合，并插入到输出数组中它们在原始数组中占据的相同位置。其他维度的位置在输出数组中保持不变。
- 如果索引被切片分隔，它们首先被处理并放置在输出数组的前导维度中。然后，剩余的维度被安排在输出数组的后续位置。

涉及多个索引和切片的代码通常可能具有误导性且难以维护。特别是在第二种情况下，输出数组的维度可能与原始数组的维度大不相同。为了简化涉及此类复杂索引的代码，一种策略是插入转置操作，将原始数组转换为更有序的结构。这将把索引和切片分组在一起在转置后的数组中。通过这样做，可以应用第一种情况的规则来选择元素。例如，为了清晰起见，语句 `a[idx,:,:,idx]` 可以重写为：

```python
a.transpose(0,3,1,2)[idx,idx]
```

#### 2.1.6 掩码数组

花式索引允许根据特定模式选择元素。然而，当目标是选择满足某些条件的元素时，数据的分布可能不遵循任何特定模式。这正是掩码数组变得有用的情况。

例如，掩码数组的一个常见应用是从数组中识别并过滤掉 `nan` 值。

```python
a = np.sqrt(np.random.rand(5,5) - .5)
a[np.isnan(a)] = 0.
```

在这个例子中，`np.isnan(a)` 生成一个掩码数组。这个数组可以用来选择所有为 `nan` 的元素，并将它们替换为零。

掩码数组本质上是一个由 `True` 和 `False` 值组成的二进制数组。它可以跨多个维度选择元素。当使用掩码数组“索引”另一个数组时，结果是一个展平的数组，其中包含与掩码数组的 `True` 值对应的元素。使用掩码数组索引元素受两条规则约束：

- 掩码数组的形状必须与被索引数组的形状匹配。
- 对于被掩码的维度，输出始终是一个展平的（一维）对象。

第二条规则意味着掩码数组选择无法保留数据的原始维度，即使掩码数组中的 `True` 值以结构化模式排列。当值被赋给掩码指定的元素时，数据源必须被重塑以匹配展平的目标数组的形状。例如，

```python
In [3]: a = np.zeros((4, 4, 4))
        mask = np.ones((4, 4), dtype=bool)
        print(a[mask].shape)
Out[3]:
(16, 4)

In [4]: a[mask] = np.arange(16.)[:,np.newaxis]
```

掩码数组和花式索引的操作方式不同。在效率方面，它们在不同场景下各有优势。让我们考虑以下四种场景。

## 索引稠密数组

如果我们想操作方阵的上三角部分，可以使用如下所示的花式索引：

```python
a = np.ones((n, n))
idx = np.triu_indices_from(a)
a[idx] += 1.5
```

`np.triu_indices_from` 函数生成矩阵上三角部分的索引。如果我们使用掩码数组，实现变为：

```python
a = np.ones((n, n))
idx = np.arange(n)
a[idx[:,None] <= idx] += 1.5
```

语句 `idx[:,None] <= idx` 通过广播规则创建了一个方阵。该语句比较两个索引的值。只有上三角部分满足第一个索引小于（或等于）第二个索引的条件，从而在这些位置生成一个由 `True` 值组成的掩码。

对于足够大的数组，本例中演示的掩码数组方法可能优于花式索引方法，速度可能快三倍。这是因为 `True` 值在掩码数组的上三角部分连续分布。这种有序分布可以使 CPU 实现高成功率的分支预测。唯一的开销是创建一个 $n \times n$ 的二进制数组作为中间变量。另一方面，使用 `triu_indices` 函数的花式索引方法会产生两个整数向量，每个向量的大小为 $\frac{1}{2}n(n+1)$。这两个索引向量消耗更多的临时内存，导致 CPU 与内存之间数据传输的开销更高。此外，索引代码采用了间接寻址模式 [3]。这种寻址模式本质上效率较低，因为它阻碍了 CPU 有效预测数据访问模式。

## 稀疏数组的索引

如果要选择的数据相对稀疏，掩码数组方法可能不如花式索引高效。例如，当对数组的对角线元素执行操作时，

```python
a = np.ones((n, n))
mask = np.eye(n, dtype=bool)
a[mask] *= .5
```

使用花式索引的以下代码更高效。

```python
a = np.ones((n, n))
idx = np.diag_indices_from(a)
a[idx] *= .5
```

在此示例中，掩码数组性能较慢可归因于必须遍历整个二进制数组，这导致复杂度为 $O(n^2)$。相比之下，花式索引方法使用一个大小为 $n$ 的整数向量进行索引，对应复杂度为 $O(n)$。

## 随机分布的掩码数组

当 `True` 值在掩码数组中随机分布时，掩码数组方法效率低下。假设我们可以在随机分布的掩码数组和其对应的索引之间选择用于元素选择。在这种情况下，使用花式索引选择数据更高效

```python
a[indices] *= .5
```

而不是使用掩码数组

```python
a[mask] *= .5
```

即使所需的操作数量接近选择上三角数组示例中的数量，掩码数组方法的执行时间也可能增加十倍，而花式索引方法所需的时间基本保持不变。掩码数组方法的性能大幅下降可归因于 if-else 分支的高开销。CPU 无法对随机掩码数组进行有效的分支预测。预测错误的分支会导致显著的执行惩罚。

## 高维数组的索引

计算高维数组中元素的地址（例如量子化学应用中的四维电子排斥积分张量）计算成本高昂。地址计算过程需要一系列整数乘法和加法，这可能是一项要求很高的任务。这种计算成本会极大地影响花式索引方法的性能。尽管存在分支预测错误的潜在缺点，但掩码数组方法有时可以提供更优的性能。

#### 2.1.7 NumPy ndarray 的数据结构

NumPy 库的设计旨在对底层内存数据布局透明。然而，理解 NumPy 数组的数据结构可以增强对某些复杂 NumPy 代码的理解。NumPy 数组结构的知识会影响代码优化实践、程序稳定性，甚至算法设计。此外，当目标是通过 C/C++ 扩展优化 NumPy 代码时，就有必要熟悉 NumPy 数组的结构。

计算机中的内存空间是线性的。对于一维数据（如向量），每个元素可以轻松映射到内存空间中的特定位置。然而，当处理多维数组时，NumPy 如何使用线性内存存储来组织和表示数组对象？

NumPy 中的数组是一块内存加上一些描述数据布局的元数据。NumPy 引入了以下属性来表示数组：

- `dtype` 属性表示数组元素的数据类型。它决定了每个元素占用的内存大小（可通过 `itemsize` 属性访问）。
- `ndim` 属性是一个整数，表示维度数。
- `shape` 属性是一个元组，表示每个维度的大小。`shape` 的长度与 `ndim` 相同。
- `data` 属性表示存储原始数据的缓冲区。缓冲区的内存地址可以通过 `ctypes.data` 属性或 `_array_interface_['data'][0] [4].` 属性获取。
- `strides` 属性是一个元组，表示沿数组每个维度从一个元素移动到下一个元素时应在内存中跳过的字节数。

这些属性可以直接访问，例如：

```python
In [1]: import numpy as np
        a = np.random.rand(3,5,2)
        print(a.dtype, a.itemsize)
        print(a.ndim)
        print(a.shape)
        print(a.strides)
        print(a.ctypes.data)
Out[1]:
dtype('float64'), 8
3
(3, 5, 2)
(80, 16, 8)
20823872
```

`strides` 属性被 NumPy 核心库用于计算数组中各个元素的内存地址。在此示例中，数组元素 `a[i,j,k]` 的地址可以计算为

20823872 + i * 80 + j * 16 + 8

其中 `20823872` 是数组 `a` 的数据缓冲区的地址。`(80, 16, 8)` 的步幅是如何得到的？步幅等于

(8 * 5 * 2, 8 * 2, 8)

其中数字 8 来自数组的 `itemsize`，数字 5 和 2 来自数组的形状。该计算可以使用 Python 表达式来表征

```python
[a.itemsize * np.prod(a.shape[i+1:], dtype=int) for i in range(a.ndim)]
```

##### 2.1.7.1 灵活数组结构的 `strides` 属性

在上述示例中，`strides` 属性的值是从数组的其他属性派生出来的。乍一看，`strides` 属性似乎可能是多余的。它实际上是 NumPy 的一个优雅设计，提供了一种灵活高效的方式来表示多维数组。`strides` 属性允许我们重用内存并在不同数组之间共享数据，这有效地减少了内存消耗和数组间数据复制的成本。

为了说明这个优势，让我们考虑汉克尔矩阵

$$H = \begin{pmatrix} a_0 & a_1 & a_2 & \cdots & a_{n-1} \\ a_1 & a_2 & a_3 & & a_n \\ a_2 & a_3 & & \ddots & \vdots \\ \vdots & & \ddots & & a_{2n-3} \\ a_{n-1} & a_n & \cdots & a_{2n-3} & a_{2n-2} \end{pmatrix}$$

(2.3)

汉克尔矩阵是一个方阵，其元素源自一个向量。每个元素由公式 $H_{ij} = a_{i+j}$ 定义。要构造汉克尔矩阵，可以使用嵌套循环实现代码

```python
def hankel_matrix(a):
    n = (a.size + 1) // 2
    out = np.empty((n, n), dtype=a.dtype)
    for i in range(n):
        for j in range(n):
            out[i,j] = a[i+j]
    return out
```

此代码可以使用 NumPy ufunc 风格的赋值进行轻微优化。

```python
def hankel_matrix(a):
    n = (a.size + 1) // 2
    out = np.empty((n, n), dtype=a.dtype)
    for i in range(n):
        out[i] = a[i:n]
    return out
```

通过使用 `strides` 属性来改变向量的布局，我们可以在不需要分配新内存或复制数据的情况下构造汉克尔矩阵。这种方法比上述任何实现都快得多。

```python
def hankel_matrix(a):
    n = (a.size + 1) // 2
    return np.ndarray(shape=(n,n), dtype=a.dtype,
                     strides=(a.itemsize, a.itemsize), buffer=a)
```

在这里，我们调用类实例化方法 `np.ndarray` 并传入数据缓冲区来初始化一个数组实例。`ndarray` 可以接受 `shape`、`dtype`、`buffer` 和 `strides` 等关键字来定义一个新数组。这些关键字对应于我们之前讨论的数组的元数据。由于 `buffer` 参数，生成了原始数组对象的一个 `view`（视图）。

让我们考虑 `view` 如何根据原始向量表示汉克尔矩阵。输出数组的步幅是 `(a.itemsize, a.itemsize)`。因此，矩阵元素 `H[i, j]` 对应于存储在地址

##### 2.1.7.2 C连续与F连续存储

`strides` 属性与数组的存储布局密切相关。高维数组通常采用两种存储布局：*C连续* 和 *F连续*。以二维数组为例，C顺序和Fortran顺序存储布局如图 2.1 所示。

![](img/74e895dd743e9154cc4757af34beb267_87_0.png)

**图 2.1**
C连续和F连续存储格式。

C连续存储采用C编程语言中存储多维数组的方式。它将最后一个维度的元素在内存中相邻放置。在这种布局中，`strides` 的最后一个元素等于 `itemsize`。`strides` 属性中的元素按降序排列。

Fortran编程语言中的多维数组采用不同的布局，它将第一个维度的元素在内存中相邻排列。在F连续布局中，`strides` 元组的第一个元素等于 `itemsize`。`strides` 属性中的元素按升序排列。

初始化新数组时，NumPy默认采用C连续布局作为存储模式。然而，由于数组视图的存在，数组可能既不是C连续也不是F连续。例如，我们之前演示的Hankel矩阵就属于这种情况。要确定数组的存储布局，我们可以检查其 `flags` 属性：

```python
a.flags['C_CONTIGUOUS']
a.flags['F_CONTIGUOUS']
```

这两个标志分别揭示数组是否以C风格或Fortran风格的连续模式存储。

理解数据集的存储布局对于优化NumPy代码的性能至关重要。当遍历数组中的数据时，最好先遍历*步幅最小的维度*，因为这有助于遍历*连续的内存*位置。访问连续的内存位置有几个性能优势：

- 当数据被读入CPU时，它以称为缓存行的单位加载 [5]。即使只访问缓存行中的一个字节，也必须加载整个缓存行。通过遍历小步幅，下一个数据元素很可能已经在同一个缓存行中被获取。CPU不需要再次从内存加载数据。相反，遍历大步幅可能导致内存带宽的浪费。
- CPU可以为顺序内存访问预取数据。它可以在当前缓存行完全处理之前加载下一个缓存行。
- 以小步幅访问的数据很可能驻留在同一个内存页中。对于大步幅，访问不同页面数据的可能性更高，这可能导致页面错误。页面错误会显著降低数据访问性能。我们将在第9章探讨这个问题。

存储布局会极大地影响ufunc操作的性能。当ufunc应用于两个具有相同布局的数组对象时，NumPy能够检测操作数的数据布局并选择最优的迭代方案来遍历数组。

例如，考虑两个具有C连续存储的数组：

```python
a = np.ones((100,100,100,100))
b = np.ones((100,100,100,100))
```

以下两个操作所花费的时间几乎相同。

```python
c = a + b
c = a.transpose(2,0,3,1) + b.transpose(2,0,3,1)
```

如果两个数组的最小步幅位于对应的维度上，无论它是第一个、最后一个还是任何中间维度，NumPy都能识别出最小步幅并将其放在最内层的迭代中，从而实现高效的内存访问。请注意，ufunc的输出不保证是C连续布局。为了优化内存访问效率，NumPy可能会选择一个与操作数布局接近的输出布局。例如，以下代码片段中输出数组 `c` 的布局与第一个操作数 `a.transpose(2,0,3,1)` 的布局相同：

```python
c = a.transpose(2,0,3,1) + b.transpose(2,1,3,0)
```

如果ufunc的操作数具有不同的数据布局，更具体地说，如果它们的最小步幅不在对应的维度上，NumPy就无法优化内存访问模式。在这种情况下，NumPy将使用默认的C连续存储布局作为输出。处理ufunc操作时，NumPy会按照C连续内存访问模式遍历所有维度。这只对输出数据的布局是最优的。如果我们遇到最小步幅不在对应维度上的数组，我们至少应该尝试优化一个操作数的访问模式。这可以通过将该操作数的最小步幅与输出的最小步幅对齐来实现，即将其放在最后一个维度。这种方法确保只有一个操作数被低效访问。例如，在下面的两种转置求和中，第一种比第二种更高效。

```python
c = a.transpose(0,3,2,1) + b
c = a.transpose(3,1,0,2) + b.transpose(1,3,0,2)
```

#### 2.1.8 数组视图

数组视图是一种以不同方式解释数组数据的机制。它重用原始数组的数据缓冲区，但拥有不同的数组属性，如 `strides`、`shape` 和 `dtype`。这种机制使得数据可以在NumPy数组之间共享，允许NumPy代码更高效地使用内存。对数组视图所做的任何修改也会出现在原始数组中。

处理高维数组时，我们经常需要修改数组中一个小块内的元素。在这种情况下，我们可以创建一个低维数组作为特定子块的视图。我们可以修改这个低维数组视图，而不是操作原始的高维数组。这是简化NumPy代码的有效方法。例如，考虑以下代码，它修改一个形状为 `(2,n,2,n,2,n,2,n)` 的8维数组：

```python
for s in range(2):
    for ip, i in enumerate(idx1):
        for jp, j in enumerate(idx2):
            a[s,i,s,j,s,j,s,i] += b[ip,jp]
```

在量子化学的背景下，这个8维数组可以用来表示电子排斥积分。这段代码片段可以看作是对Hartree-Fock交换项的调整（`b` 矩阵）。通过引入8维数组的一个4维数组视图，我们可以将代码片段重写为更易读的形式。

```python
for s in range(2):
    # Extract a spin component of array a
    a_view = a[s,:,s,:,s,:,s,:]
    a_view[idx1[:,None],idx2,idx2,idx1[:,None]] += b
```

数组视图也可以用来简化花式索引代码，提高其可读性。例如，上一个示例中的任务可以使用以下花式索引的一行代码完成。

```python
diag = np.arange(2)[:,None,None]
a[diag,idx1[:,None],diag,idx2,diag,idx2,diag,idx1[:,None]] += b
```

通过使用数组视图重构数组并降低其维度，花式索引部分可以更容易理解。

```python
a_view = np.einsum('sisjsjsi->sij', a)
a_view[:,idx1[:,None],idx2] += b
```

这里，我们利用了 `einsum` 函数来创建一个数组视图，这是 `np.einsum` 文档中描述的一个特性：

> 当只有一个操作数，没有求和轴，并且没有提供输出参数时，返回的是操作数的视图而不是新数组。因此，取对角线“np.einsum(‘ii->i’, a)”会产生一个视图（在1.10.0版本中更改）。

利用低维数组作为高维数组的子块，除了可读性之外还有一个额外的好处。访问低维数组中的元素比访问高维数组中的元素开销更低。由于索引的效率，这种性能优势在量子化学积分计算程序中很明显，这将在第12章中讨论。

数组视图并不总是对计算性能或内存效率有积极影响。

数组视图会影响基础数组的生命周期。基础数组及其所有视图共享相同的生命周期。即使基础数组的单个元素被任何视图引用，整个基础数组也无法被释放，这可能导致内存消耗增加。这个问题的解决方案很简单。通过显式复制数组视图，我们可以消除对基础数组的引用。这允许基础数组在退出其创建的作用域时立即被释放。

数组视图可能导致非连续的内存访问。例如，`np.real` 函数可以返回复数数组的实部，它只是具有不同 `dtype` 和 `strides` 属性的复数数组的视图。实值数组中的元素不是连续存储的。因此，访问此数组不提供连续的内存读写操作，这会降低CPU缓存利用率和内存带宽。

数组视图在某些NumPy代码中可能引入潜在的错误，更具体地说，是在原地操作和使用ufunc的`out`关键字的上下文中。这些操作可能会意外地改变另一个数组的内容。因此，确保这些操作是否应用于数组视图非常重要。

我们如何判断一个数组是否为视图？我们可以使用数组的`base`属性来确定这一特性。如果`base`为`None`，则数组拥有数据，它不是另一个数组的视图。否则，当前数组是另一个数组对象的视图，`base`属性指向原始数组或数据缓冲区。例如：

```
In [1]: a = np.random.rand(3,5,2)
        b = a[:2]
        c = a[[0,1]]
        print(b.base is None)  # b是一个数组视图
        print(c.base is None)  # c不是一个数组视图
Out[1]:
False
True
```

为了避免数组视图引起的潜在错误，理解哪些NumPy操作可以产生数组视图至关重要。通常，数组视图在以下场景中创建。

## 切片数组

当使用切片选择子数组时，输出是原始数组的视图，其形状和步幅已调整。子数组的数据缓冲区（可通过属性`.ctypes.data`访问）指向原始数组的同一数据缓冲区，但带有地址偏移。例如：

```
In [2]: a = np.random.rand(3,5,2)
        print(a.strides, a.shape, a.ctypes.data)
Out[2]:
(80, 16, 8) (3, 5, 2) 61128864

In [3]: b = a[:,1:5:2]
        print(b.strides, b.shape, b.ctypes.data)
Out[3]:
(80, 32, 8) (3, 2, 2) 61128880

In [4]: c = a[::-1]
        print(c.strides, c.shape, c.ctypes.data)
Out[4]:
(80, -16, 8) (3, 5, 2) 61128928
```

让我们检查原始数组和子数组的数据缓冲区地址：

- 对于数组`b`，其第一个元素的地址是61128880 = 61128864 + 16，这与`a[0,1,0]`的地址匹配。
- 对于数组`c`，其第一个元素的地址是61128928 = 61128864 + 64，这与`a[0,4,0]`的地址匹配。

## 返回输入数组视图的NumPy函数

函数`np.transpose`和`np.diagonal`是此类别的两个例子。`np.transpose`函数的输出仅交换输入数组的步幅。`np.diagonal`函数生成一个步幅为`(itemsize * (n+1),)`的视图，以表示$n \times n$方阵的对角线元素。此外，在适用的情况下，像`np.reshape`、`np.ravel`和`np.einsum`这样的函数也会生成数组视图。

## 使用关键字参数`buffer`调用`np.ndarray()`

我们已经在Hankel矩阵的示例中使用了这种技术。这种技术允许我们为数组使用预分配的数据缓冲区。请注意，数据缓冲区不限于NumPy对象。数据缓冲区有多种选择，包括`bytearray`、共享内存[6]和内存映射。

#### 2.1.9 reshape函数

大多数NumPy函数以确定性方式运行，要么返回数组的视图，要么返回数据的新副本。`np.reshape`和`np.ravel`是例外。它们可能返回视图或新数组，具体取决于输入数组的布局。`ravel`函数可以被视为`reshape`函数的特例，它本质上执行`np.reshape(a, -1)`来展平输入数组。下面，我们将重点介绍`reshape`函数的功能。

`reshape`函数在可能的情况下返回输入数组的视图，如下例所示。

```
In [1]: a = np.zeros((3,4,3))
        print(a.reshape((3,1,2,2,3)).base is a)
        print(a.reshape((6,6)).base is a)
        print(a.transpose(2,1,0).reshape((6,6)).base is a)
        print(a.transpose(2,1,0).reshape((3,1,2,2,3)).base is a)
Out[1]:
True
True
False
True
```

如果使用`reshape`函数将现有维度分解为更小的维度，它总是返回数组的视图。然而，合并维度的任务更为复杂。如果要合并的维度是C连续顺序的，`reshape`函数可以高效地返回数组的视图。否则，如果维度不是C连续顺序的，`reshape`函数将生成数组的副本。第二种情况通常发生在`reshape`与`transpose`函数一起使用时。例如，操作`a.transpose(2,1,0)`将数组布局更改为F连续存储。在这种情况下，不重新排列数据就无法合并维度。

### 2.2 NumPy中的数据类型

NumPy和基于NumPy的库（如Pandas、CuPy、JAX和PyTorch）根据各种隐式规则处理数据类型。这种隐式管理有时可能会影响程序的性能甚至正确性。在本节中，我们将探讨Python数值计算中与数据类型相关的问题。

#### 2.2.1 类型转换

NumPy提供多种数据类型，涵盖整数、浮点数、复数、字符串、日期时间、字节和匿名Python对象类型。NumPy内置数据类型的完整列表可在字典`np.sctypeDict`中找到。当从Python列表（或元组）创建NumPy数组对象时，Python内置类型会映射到其对应的NumPy类型：

- 布尔值（`bool`）：映射到`np.bool_`，它与单字节整数类型`np.int8`兼容。请注意，在NumPy 2.*中，`np.bool_`被`np.bool`取代。
- 整数（`int`）：映射到`np.int_`，它是`np.int64`类型的别名。但是，Python长整数（大于2^63的整数）不被任何NumPy整数类型支持，而是转换为`np.object_`类型。
- 浮点数（`float`）：映射到`np.float64`。
- 复数（`complex`）：映射到`np.complex128`。
- 字符串（`str`）：映射到`np.str_type`。
- 对象（`object`）：如果数组包含不属于上述类别的Python对象，或涉及字符串的混合对象，则数据类型映射到`np.object_`。在处理泛型类型（`np.object_`）时，NumPy相对于标准Python列表没有实质性的性能优势。

当在两个NumPy数组之间，或在NumPy数组和Python对象之间执行算术运算时，可能会隐式发生类型转换。当使用不同数据类型的数组进行操作时，会执行*类型提升*，以确保结果类型具有更高的精度或更多位数。结果类型可以使用`np.result_type`函数确定：

```
In [1]: print(np.result_type(np.int32([2]), np.float32([3])))
        print(np.result_type(np.float32([2]), np.array([3.5])))
        print(np.result_type(np.int32([2]), np.zeros(3)))
Out[1]:
float64
float64
float64
```

请注意，当其中一个操作数是标量时，类型转换可能并不总是产生更多位数或更高精度的类型。此外，类型转换的行为在NumPy 2.*和NumPy 1.*版本之间有所不同。例如，在NumPy 1.*中，浮点数之间的类型转换产生：

```
In [2]: print(np.result_type(np.float32([2]), 3))
        print(np.result_type(np.float32([2]), np.float64(3)))
        print(np.result_type(np.float32(2), 3))
        print(np.result_type(np.float32(2), np.float64(3)))
Out[2]:
float32
float32
float64
float64
```

`float32`数组和`float64`标量之间的操作被降级为`float32`类型。我们可能在此转换过程中意外丢失计算精度。在NumPy 2.*中，这些类型转换产生不同的输出，如下所示：

```
In [3]: print(np.result_type(np.float32([2]), 3))
        print(np.result_type(np.float32([2]), np.float64(3)))
        print(np.result_type(np.float32(2), 3))
        print(np.result_type(np.float32(2), np.float64(3)))
Out[3]:
float32
float64
float32
float64
```

`float32`标量和Python内置浮点数之间的操作被降级为`float32`类型。在`int32`、`int64`和Python内置整数之间也观察到类似的不一致性和歧义。

有许多场景会产生标量，例如索引数组的元素或调用计算单个结果的归约函数。当从NumPy操作返回标量，并且如果该标量需要与其他数组或Python标量一起用于进一步操作时，仔细处理类型以防止精度损失或整数溢出至关重要。

请注意，这些类型转换规则特定于NumPy。基于NumPy的库（如CuPy、PyTorch、JAX）可能采用不同的类型转换约定规则。当在同一程序中结合使用NumPy和这些库时，为了保证适当的数据类型，通常需要在任何数组创建函数中显式指定`dtype`参数。

#### 2.2.2 标量类型与零维数组

可以通过向 `np.array` 传递一个标量变量来创建零维数组。

```
In [1]: type(np.array(3))
Out[1]:
numpy.ndarray
```

然而，在基于 NumPy 的程序中，你可能会注意到零维数组很少出现。当遇到零维数组时，例如归约函数（`np.sum`、`np.mean`、`np.prod`）的输出，NumPy 的 `ndarray` 类会巧妙地将零维数组转换为标量变量。

```
In [2]: print(isinstance(np.zeros(3).sum(), np.ndarray))
        print(isinstance(np.array(3) + 5, np.ndarray))
        print(isinstance(np.max(np.zeros(3)), np.ndarray))
Out[2]:
False
False
False
```

在使用 NumPy `ndarray` 的子类时，零维数组由 NumPy 的归约函数和通用函数（ufuncs）产生。

```
In [3]: class Array(np.ndarray):
            pass
        print(isinstance(Array(3).sum(), np.ndarray))
        print(isinstance(Array(3) + 5, np.ndarray))
        print(isinstance(np.max(Array(3)), np.ndarray))
Out[3]:
True
True
True
```

在一些基于 NumPy 的库中也能发现这种情况，这些库可能普遍返回类数组对象，而不是标量变量，用于归约函数和通用函数。

```
In [4]: print(type(jax.numpy.arange(3).sum()))
        print(type(jax.numpy.array(3) + 5))
        print(type(jax.numpy.count_nonzero(np.zeros(3))))
Out[4]:
<class 'jaxlib.xla_extension.ArrayImpl'>
<class 'jaxlib.xla_extension.ArrayImpl'>
<class 'jaxlib.xla_extension.ArrayImpl'>
```

在许多场景下，标量和零维数组的行为相似，看起来可以互换。例如，它们在通用函数中遵循相同的广播规则。此外，当作为参数传递给 NumPy 函数时，两者都可以用作常规整数。

```
In [5]: i3 = np.int64(3)
        a = np.zeros((i3, i3))
        a += i3
        a.max(axis=np.int64(1))
Out[5]:
array([3., 3., 3.])

In [6]: a3 = np.array(3)
        a = np.zeros((a3, a3))
        a += a3
        a.max(axis=np.array(1))
Out[6]:
array([3., 3., 3.])
```

你可能会想：零维数组和标量变量是否完全相同？从数学上讲，它们是等价的。然而，在编程中它们的功能不同。NumPy 标量变量的行为类似于常规的 Python 内置标量，而零维数组更接近于 NumPy 数组。它们的差异可以在以下场景中观察到。

- *视图*：对于零维数组，变量可以通过数组视图与其他对象共享。当对零维数组执行原地操作时，关联对象的内容也会改变。相反，对于标量变量，赋值会创建新对象，不共享内存。例如：

```
In [7]: a = np.array(3)
        x = a
        a *= 2
        print(a, x)
Out[7]:
(6, 6)

In [8]: a = np.int64(3)
        x = a
        a *= 2
        print(a, x)
Out[8]:
(6, 3)
```

- *可哈希性*：零维数组不可哈希，就像任何 NumPy 数组对象一样。这意味着它们不能用作字典中的键，也不能使用集合函数来消除重复项。相反，标量变量可以在字典和集合中使用。

在某些场景下，需要确保我们使用的是标量变量而不是零维数组。有两种方法可以确保标量类型：

- 通过索引语法 `a[()]` 获取标量值。
- 显式地将数组转换为特定的数据类型。

```
In [9]: print(type(np.array(2)[()]))    # 访问标量值
        print(type(int(np.array(2))))    # 显式转换为 int 类型
        print(type(float(np.array(2))))   # 显式转换为 float 类型
Out[9]:
<class 'numpy.int64'>
<class 'int'>
<class 'float'>
```

#### 2.2.3 无穷大（inf）与非数字（nan）

在数值计算中，我们偶尔会遇到 `nan`（非数字）和 `inf`（无穷大）。哪些情况会导致这些值出现在我们的程序中？除了故意赋值 `nan` 或 `inf` 外，这些数字可能在以下情况下出现：

- 除以零可能导致 `inf` 或 `-inf`，具体取决于分子的符号。例如：

```
In [1]: np.ones(3) / np.zeros(3)
RuntimeWarning: divide by zero encountered in divide
Out[1]:
array([inf, inf, inf])
```

- 无效操作，例如对负数取平方根或对负数取对数，可能产生 `nan`。

```
In [2]: np.sqrt(-np.ones(3))
RuntimeWarning: invalid value encountered in sqrt
Out[2]:
array([nan, nan, nan])
```

- 浮点运算溢出，例如 `np.exp(1e3)` 和 `np.log(0)`，可能导致 `inf`。
- 不定式 [7] 会导致 `nan`，例如：

```
In [3]: np.zeros(3) / np.zeros(3)
RuntimeWarning: invalid value encountered in divide
Out[3]:
array([nan, nan, nan])

In [4]: np.inf * 0
Out[4]:
nan
```

由于不定式的存在，应避免使用 `a *= 0` 这样的语句，因为它可能导致意外结果。应使用 `a[:] = 0` 或 `a.fill(0)` 来将数组清零。

- Pandas 中的缺失数据：当使用 Pandas 读取数据时，缺失的条目可能会用 `nan` 填充。当 Pandas 对象转换为 NumPy 数组时，`nan` 值会被引入到结果数组中。

在使用 Python 内置浮点数时，这些有问题的算术运算可能会触发异常，如 `ZeroDivisionError`、`OverflowError` 或 `ValueError`。这些异常可以帮助我们识别错误并修复问题。然而，默认情况下，NumPy 只会发出 `RuntimeWarning` 消息，而不会中断计算。计算会继续进行，`inf` 或 `nan` 会保留在数组中。这样的警告消息很容易被忽略。

为了避免由 `inf` 和 `nan` 值引起的数值问题，可以配置 NumPy 在遇到浮点问题时引发错误，使用错误处理器：

```
np.seterr(all='raise')
```

此配置确保每当发生浮点问题时都会引发错误，而不仅仅是打印警告消息。

在程序中遇到 `inf` 和 `nan` 可能是不可避免的，尤其是在处理来自外部源的数据输入时。这些值需要仔细考虑和特殊处理，以确保程序的正确性。以下是一些实用建议：

- 与 `nan` 的比较总是返回 false，即使 `nan` 与自身比较也是如此。

```
In [5]: np.nan == np.nan
Out[5]:
False
```

要确定一个值是否为 `nan`，我们应该使用 NumPy 提供的 `np.isnan` 函数。

- 要将 `inf` 和 `nan` 替换为有限值，`np.nan_to_num` 函数是一个合适的工具。此函数可以将 `nan` 替换为零，将 `inf` 替换为大的有限数或用户指定的任何数字。

- 当数组包含 `nan` 值时，归约函数会返回 `nan` 作为结果。为了处理这个问题，我们可以使用这些函数的相应 `nan` 版本（函数名中带有 `nan` 前缀），例如 `np.nansum` 和 `np.nanmean`，它们在执行计算时会丢弃 `nan` 值。

- 类型转换问题。在保留 `inf` 和 `nan` 值的同时将浮点数转换为整数是不可行的。当使用 `ndarray.astype()` 方法执行此类类型转换时，`inf` 和 `nan` 都会导致整数 -9223372036854775808（= -2^63），并且转换会发出警告以指示存在这些无效值。

```
In [6]: np.array([np.inf, np.nan]).astype(int)
RuntimeWarning: invalid value encountered in cast
    np.array([np.inf, np.nan]).astype(int)
Out[6]:
array([-9223372036854775808, -9223372036854775808])
```

为避免此类问题，应在类型转换之前过滤掉 `inf` 和 `nan` 值，例如使用 `np.nan_to_num` 函数。此外，可以配置 `np.seterr`（或 `np.errstate`）函数以防止这些不适当的类型转换。

#### 2.2.4 高精度数据

NumPy 可以通过将数据类型指定为 `np.float128` 来支持四精度（128位浮点数）数组。如果128位浮点数不能满足我们的精度要求，可以使用 `mpmath` 库 [8] 进行高精度计算。`mpmath` 可以通过以下命令安装：

```
pip install mpmath[gmpy]
```

可选依赖项 `gmpy` 可以提高 `mpmath` 在高精度算术计算中的效率。

`mpmath` 库实现了大量用于基本函数、特殊函数和一些线性代数功能的计算例程。初始化 `mpmath` 模块时，我们可以设置计算精度和打印格式。

```
import mpmath as mp
mp.mp.dps = 25
mp.mp.pretty = True
```

在下面的代码示例中，我们将使用别名 `mp` 来指代 `mpmath`。为避免舍入错误，传递给 `mpmath` 函数的浮点常量应作为字符串字面量引用。

```
In [1]: print(mp.mpf('0.0'))
        print(mp.mpf('0.1'))
        print(mp.mpf(0.1))
Out[1]:
```

## 第2章 数据处理

```
0.0
0.1
0.1000000000000000055511151231
```

`mpmath.mpf` 对象可以集成到 NumPy 数组 [9] 中，从而赋予 NumPy 以任意精度执行算术运算的能力。要启用此功能，我们可以将 `mpf` 数字列表转换为 NumPy 数组，并利用 NumPy 代码来管理 `mpf` 对象。例如，当使用运算符 `*` 在两个 `mpf` 对象数组之间执行广播时，NumPy 会为每对对应的 `mpf` 元素执行 `mpmath` 乘法。

```
In [2]: def mparange(n):
            return np.array(mp.arange(n))

In [3]: idx = mparange(3)
        idx[:,None] * idx
Out[3]:
array([[mpf('0.0'), mpf('0.0'), mpf('0.0')],
       [mpf('0.0'), mpf('1.0'), mpf('2.0')],
       [mpf('0.0'), mpf('2.0'), mpf('4.0')]], dtype=object)
```

在这种情况下，NumPy 数组的 `dtype` 显示为 `object`。这表明元素不是 NumPy 内置的数据类型。相反，数组的元素被视为常规的 Python 对象。

请注意，大多数 NumPy 通用函数（ufuncs）与 `mpf` 对象不兼容。要将 `mpmath` 函数集成到通用函数中，我们可以使用 `np.vectorize` 来扩展 `mpmath` 函数，使其能够处理 `mpf` 对象数组。`np.vectorize` 函数有助于标量函数的广播，生成行为类似于原生 NumPy 函数的通用函数。通过这种向量化增强，对 `mpf` 数组的算术运算现在可以像处理常规 NumPy 数组一样执行。

```
In [4]: mpexp = np.vectorize(mp.exp)
        mpsqrt = np.vectorize(mp.sqrt)

In [5]: print(mpexp(mparange(3)))
        print(mpsqrt(mparange(3)))
Out[5]:
array([mpf('1.0'), mpf('2.718281828459045235360287496'),
       mpf('7.389056098930650227230427434')], dtype=object)
array([mpf('0.0'), mpf('1.0'), mpf('1.414213562373095048801688713')], dtype=object)
```

通过结合 `mpf` 数组和 `np.vectorize` 通用函数，我们可以启动更复杂的 NumPy 功能。例如，NumPy 有一个用于执行离散傅里叶变换（DFT）操作的模块 `np.fft`。其核心函数包括用于 DFT 公式的 `np.fft.fft`

$$f_m = \sum_{n=0}^{N-1} x_n e^{-i 2\pi k_m n}, \quad (2.4)$$

以及用于逆 DFT 的 `np.fft.ifft`

$$x_n = \frac{1}{N} \sum_{m=0}^{N-1} f_m e^{i 2\pi k_m n}, \quad (2.5)$$

其中采样频率 $k_m$ 由 `np.fft.fftfreq` 函数生成，居中于一个周期内。

$$k_m \in [0, \frac{1}{n}, \dots, \frac{n/2-1}{n}, -\frac{1}{2}, \dots, -1], \quad n \text{ 为偶数}, \quad (2.6)$$
$$k_m \in [0, \frac{1}{n}, \dots, \frac{n-1}{2n}, -\frac{n-1}{2n}, \dots, -1], \quad n \text{ 为奇数}. \quad (2.7)$$

任意精度的 DFT 及其逆变换可以实现为：

```
import numpy as np, mpmath as mp
mp.mp.dps = 30

def mpfftfreq(n):
    if n % 2 == 0:
        p1 = mp.arange(0, n//2)
        p2 = mp.arange(-n//2, 0)
    else:
        p1 = mp.arange(0, (n+1)//2)
        p2 = mp.arange(-(n-1)//2, 0)
    return np.append(p1, p2) / n

mpexp = np.vectorize(mp.exp)

def mpfft(a):
    n = a.shape[-1]
    kx = 2j*mp.pi * mpfftfreq(n)
    fac = mpexp(-np.arange(n)[:,None] * kx)
    return a.dot(fac)

def mpifft(a):
    n = a.shape[-1]
    kx = 2j*mp.pi * mpfftfreq(n)
    fac = mpexp(np.arange(n)[:,None] * kx)
    return a.dot(fac) / n
```

## 第2章 数据处理

表 2.1 mpmath 与 NumPy/SciPy 线性代数函数的比较。

| scipy.linalg | np.linalg | mpmath | 注释 |
|---|---|---|---|
| solve | solve | lu_solve<sup>a</sup><br>qr_solve<br>cholesky_solve | 求解线性方程 $ax = b$。 |
| lu | | lu<sup>c</sup> | 矩阵的 LU 分解。 |
| qr | qr | qr<sup>c</sup> | 矩阵的 QR 分解。 |
| cholesky | cholesky | cholesky<sup>c</sup> | 矩阵的 Cholesky 分解。 |
| inv | inv | inverse | 矩阵的逆。 |
| det | det | det | 矩阵的行列式。 |
| | cond | cond<sup>b</sup> | 矩阵的条件数。 |
| eigh | eigh | eigh | 求解对称矩阵的特征值问题。 |
| svd | svd | svd | 奇异值分解。 |
| schur | | schur | 矩阵的 Schur 分解。 |
| hessenberg | | hessenberg | 矩阵的 Hessenberg 形式。 |
| eig | eig | eig<sup>c</sup> | 求解方阵的特征值问题。 |
| norm | norm | norm<sup>b</sup> | 矩阵范数。 |
| expm | | expm | 数组的矩阵指数。 |
| logm | | logm | 矩阵对数。 |
| cosm | | cosm<sup>c</sup> | 矩阵余弦。 |
| sinm | | sinm<sup>c</sup> | 矩阵正弦。 |
| sqrtm | | sqrtm | 矩阵平方根。 |

<sup>a</sup> mpmath 没有直接的 `solve` 函数。我们可以使用这三个函数之一来代替。<br><sup>b</sup> mpmath 中的 `cond` 行为类似于 NumPy 中的 `np.linalg.cond(a, p=1)`。<br><sup>c</sup> 这些函数与 `mparray` 类不兼容（参见正文中的讨论）。它们只能与 `mpmath.matrix` 对象一起使用。

如果我们需要对 `mpf` 数组执行涉及线性代数的计算，例如特征值分解，我们就不能使用 NumPy 的内置线性代数函数。这是因为 NumPy 使用 BLAS 和 LAPACK 例程进行线性代数运算，而这些例程仅支持单精度和双精度类型。在这里，我们需要使用 `mpmath` 提供的线性代数函数。在表 2.1 中，我们总结了 NumPy 和 SciPy 库中常用的线性代数函数，以及它们在 `mpmath` 库中的等效函数。

`mpmath` 中的线性代数函数（截至 1.3 版本）是基于其内置的 `mpmath.matrix` 类开发的。这些函数与 NumPy 的 `ndarray` 类不完全兼容。主要区别之一是 `mpmath` 矩阵类中使用了 `rows` 和 `cols` 属性。为了适应这种差异，我们通过子类化 NumPy `ndarray` 来引入这两个属性，这得益于 Python 的鸭子类型 [10]。

```
class mparray(np.ndarray):
    @property
    def rows(self):
        return self.shape[0]
    @property
    def cols(self):
        return self.shape[1]

    def __array_wrap__(self, out, context=None):
        if out.ndim == 0:
            out = out[()]
        return out
```

请注意，在这个自定义数组类中，我们重写了下划线方法 `__array_wrap__`。此修改将零维数组转换为标量变量，用于归约函数。如第 2.2 节所述，NumPy 归约函数在处理 `ndarray` 的子类时不会自动执行此转换。为了确保我们的 `mparray` 行为尽可能接近标准 NumPy 数组，我们在 `__array_wrap__` 方法中手动执行转换。关于 NumPy 子类化相关规则的更详细描述，我们建议读者参考 NumPy 文档 [11]。

`mparray` 对象现在可以用于多个 `mpmath` 线性代数函数，例如 `expm`、`svd` 和 `eigh`。

```
In [4]: idx = mparange(3).view(mparray)
        a = idx[:,None] * idx
        array([[0.0, 0.0, 0.0],
               [0.0, 1.0, 2.0],
               [0.0, 2.0, 4.0]], dtype=object)
        print(mp.eigh(a))
Out[4]:
(matrix(
[['0.0'],
 ['0.0'],
 ['5.0']]),
mparray([[mpf('1.0'), mpf('0.0'), mpf('0.0')],
         [mpf('0.0'), mpf('-0.8944271909999158785636694691'), mpf('0.4472135954999579392818347346')],
         [0, mpf('0.4472135954999579392818347346'), mpf('0.8944271909999158785636694691')]], dtype=object))
```

然而，将 `mparray` 对象与 `lu`、`qr`、`cholesky`、`norm` 等函数一起使用会导致错误。这些函数包含针对 `mpmath.matrix` 类定制的类型检查和操作。因此，在调用这些函数之前，有必要将 NumPy 数组显式转换为 `mpmath` 矩阵。在这些情况下，我们可以开发一个包装器来简化此过程。

## 第2章 数据处理

```
from functools import wraps
def adapt_to_numpy(f):
    @wraps(f)
    def np_wrapper(a):
        if isinstance(a, np.ndarray):
            a = mp.matrix(a)
        return f(a)
    return np_wrapper

mplu = adapt_to_numpy(mp.lu)
mpcholesky = adapt_to_numpy(mp.cholesky)
mpnorm = adapt_to_numpy(mp.norm)
```

此外，为了简化在 NumPy 代码中集成 `mpmath` 数组，我们可以实现一些 NumPy 风格的函数来适配 `mparray` 类，例如

```
def mpzeros(shape):
    return np.full(shape, mp.mpf(0)).view(mparray)

def mpempty(shape):
    return np.empty(shape, dtype=object).view(mparray)

def mpeye(n):
    out = mpzeros((n, n))
    idx = np.arange(n)
    out[idx, idx] = mp.mpf(1)
    return out.view(mparray)
```

更多使用 NumPy 与 `mpmath` 库进行积分求积计算的实用示例将在第 12 章中介绍。

#### 2.2.5 结构化数组

除了标准的数值数据类型外，NumPy 还支持具有自定义类型的结构化数组，用于带标签的数据。例如，以下结构化数组使用 `atom_type` 来表示分子中的原子信息：

```
In [1]: atom_type = np.dtype([
            ('symbol', 'U2'),
            ('x', float),
            ('y', float),
            ('z', float)
        ])
        mole = np.array([('H', 0.5, 0.5, 0.5), ('H', 0, 0, 0)],
```

### 2.3 带标签的数据：Pandas

在数据分析任务中，我们可能会经常遇到带标签的数据。虽然NumPy结构化数组提供了一定的处理带标签数据的功能，但Pandas被公认为是处理此类任务的首选工具。如果我们将NumPy视为对列表进行向量化操作的工具，那么Pandas可以看作是专为字典设计的向量化工具包。

在本节中，我们将探讨Pandas的基本用法。鉴于化学领域的数据分析任务通常并不复杂，我们不会深入探讨高级或特殊的Pandas技巧。对于有兴趣深入了解的读者，Pandas官方文档是一个极好的资源。此外，还有几本高质量的书籍提供了全面而详细的示例，以帮助掌握Pandas库的基础知识，例如Jake Vanderplas所著的《Python数据科学手册：数据处理必备工具，第2版》[12]和William McKinney所著的《利用Python进行数据分析，第3版》[13]。

在许多数据分析程序中，为了方便，通常使用缩写`pd`来代替`pandas`。在本节中，我们将一直使用这个缩写。

#### 2.3.1 Pandas数据对象

##### 2.3.1.1 Series

Pandas的`Series`本质上是一个一维数组，其特点是元素带有标签。它可以从字典、列表或NumPy数组构建。例如，我们可以创建一个`Series`对象来表示分子中的一个原子：

```
In [1]: an_atom = pd.Series({'symbol': 'O', 'x': 0.5009, 'y': 2.7238, 'z': 0.8464})
```

在这个例子中，字典的键充当了`Series`对象中元素的标签。标签可以通过`Series`对象的`index`属性访问（有点像字典的`.keys()`方法）。

```
In [2]: an_atom.index
Out[2]:
Index(['symbol', 'x', 'y', 'z', 'Znuc'], dtype='object')
```

`Series`对象也可以从列表或NumPy数组构建：

```
In [3]: coordinates = pd.Series(np.random.rand(2, 3))

In [4]: an_atom = pd.Series(['O', 0.5009, 2.7238, 0.8464],
                           index=['symbol', 'x', 'y', 'z'])
```

标签在一个列表中指定，并通过关键字参数`index`传递给`Series`构造函数。索引标签的数量必须与列表的大小匹配。如果未指定关键字`index`，`Series`对象会自动生成一个连续的`RangeIndex`，其功能类似于`range(n)`索引，其中`n`是Series的大小。

当把`Series`对象视为一个整体时，它的功能类似于NumPy数组。它支持使用整数、切片、整数列表、NumPy数组或Pandas `Index`对象进行索引。此外，`Series`对象可以与NumPy无缝集成。Series对象可以作为大多数NumPy通用函数（ufuncs）的参数传递，这些函数随后执行逐元素操作并返回一个新的Series对象。例如：

```
In [5]: np.sqrt(pd.Series([0, 1, 4]))
Out[5]:
0    0.0
1    1.0
2    2.0
dtype: float64
```

Series对象可以被视为一个固定大小的字典。我们可以使用字符串或字符串列表来索引Series对象：

```
In [6]: an_atom[['z', 'y', 'x']]
Out[6]:
z    0.8464
y    2.7238
x    0.5009
dtype: object

In [7]: an_atom['x'] += 0.5
```

我们可以使用一个Series对象来更新另一个Series对象的值，这类似于字典的.update()方法：

```
In [8]: an_atom.update({'x': 1.5, 'z': 2.5})
```

此外，字典推导式语法也适用于Series对象：

```
In [9]: {**an_atom}
Out[9]:
{'symbol': 'O', 'x': 1.5, 'y': 2.7238, 'z': 2.5}
```

##### 2.3.1.2 DataFrame

Pandas DataFrame是另一种用于存储表格数据的基本数据结构，其功能类似于二维数组。DataFrame本质上是一系列Series对象的集合，这些对象沿列堆叠。例如，分子的几何结构可以存储在DataFrame表中：

```
In [1]: mole = pd.DataFrame({
        'symbol': ['O', 'H', 'H'],
        'x': [0.5009, 1.4049, -0.0934],
        'y': [2.7238, 2.4390, 1.9786],
        'z': [0.8464, 0.6938, 0.7321],
    })
```

```
print(mole)
Out[1]:
  symbol      x      y      z
0      O  0.5009  2.7238  0.8464
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321
```

DataFrame有两组标签来索引其元素。标签可以通过index属性（对应于表格的行）和columns属性访问。由于这种双重标签系统，DataFrame可以被视为一个嵌套字典，其中行和列都可以使用标签进行索引。DataFrame中的元素可以通过两个标签访问，首先是列，然后是行：

```
In [2]: mole.index
Out[2]:
RangeIndex(start=0, stop=3, step=1)

In [3]: mole.columns
Out[3]:
Index(['symbol', 'x', 'y', 'z'], dtype='object')

In [4]: mole['symbol'][0]
Out[4]:
'O'
```

Pandas提供了多种方法来访问DataFrame中的元素。我们将在第2.3.3节中探讨Pandas索引方法的更多细节。

DataFrame对象可以从可迭代对象构建，例如字典、Series列表、NumPy数组等。当从字典构建DataFrame时，如前面的示例所示，字典的键成为DataFrame的列标签。字典的每个条目都像构建Series对象一样处理，遵循前面提到的Series对象构建规则。Series的标签被导入到DataFrame的行标签中，可以通过DataFrame.index属性访问。

当从字典列表构建DataFrame时，列表中的每个字典都被转换为一个Series对象。这些Series对象的标签随后用作DataFrame的列标签。DataFrame的行标签形成一个RangeIndex，对应于列表中每个字典的位置。

```
In [5]: mole = pd.DataFrame([
        {'symbol': 'O', 'x': 0.5009, 'y': 2.7238, 'z': 0.8464},
        {'symbol': 'H', 'x': 1.4049, 'y': 2.4390, 'z': 0.6938},
        {'symbol': 'H', 'x': -0.0934, 'y': 1.9786, 'z': 0.7321},
    ])
```

```
print(mole)
Out[5]:
  symbol      x      y      z
0      O  0.5009  2.7238  0.8464
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321
```

这种方法与从字典构建DataFrame有显著不同，后者的行标签源自Series.index。为了消除索引和列标签的任何歧义，我们可以在构建DataFrame时显式指定index和columns。

```
In [6]: mole = pd.DataFrame(
        [('O',  0.5009, 2.7238, 0.8464),
         ('H',  1.4049, 2.4390, 0.6938),
         ('H', -0.0934, 1.9786, 0.7321)],
        index=range(3), columns=['symbol', 'x', 'y', 'z']
    )
```

当从其他可迭代对象构建DataFrame时，该过程在概念上可以分为两个步骤。首先，可迭代对象的每个元素都被转换为一个Series。接下来，根据可迭代对象是映射还是类似列表的容器，构建过程被归类为前面提到的两种场景之一。例如，可以从结构化数组构建DataFrame：

```
In [7]: atom_type = np.dtype([
            ('symbol', 'U2'),
            ('x', float),
            ('y', float),
            ('z', float)])
    mole_array = np.array([
            ('O',  0.5009, 2.7238, 0.8464),
            ('H',  1.4049, 2.4390, 0.6938),
            ('H', -0.0934, 1.9786, 0.7321)], dtype=atom_type)
    pd.DataFrame(mole_array)
Out[7]:
  symbol      x      y      z
0      O  0.5009  2.7238  0.8464
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321
```

DataFrame的列标签源自结构化数组的dtype，因为结构化数组的每个元素都可以像字典一样操作。

DataFrame也可以从各种文件类型和字符串创建，例如从CSV、JSON和数据库。例如，我们可以从CSV字符串初始化一个DataFrame，如下所示：

- 结构化数组的`dtype`类似于C/C++结构体的类型定义。这种相似性在实现与C/C++程序的接口时很有用。因此，结构化数组可以表示C/C++结构体的数组。有关此主题的更多详细信息，请参见第8章。
- 结构化数组的工作方式类似于Pandas库提供的`DataFrame`类。与`DataFrame`相比，结构化数组提供的功能较少。对于日常使用场景，Pandas通常是处理带标签数据的更合适选择。
- 当结构化数组和Pandas `DataFrame`都提供某些功能时，由于其更好的数据对齐和更简单的数据索引方法，结构化数组在性能上可能更高效。当性能成为关注点时，可以使用结构化数组来优化Pandas `DataFrame`代码。

有两种方法可以索引结构化数组。第一种方法将其视为常规数组，允许使用整数和切片索引来访问结构化数组的单个元素或子块。我们之前讨论的所有索引方法，如花式索引和掩码数组，都可以用于索引结构化数组。结果元素是复合数据类型的数组或元素。

```
In [2]: mole[0]
Out[2]:
('H', 0.5, 0.5, 0.5)

In [3]: mole[0].dtype
Out[3]:
dtype([('symbol', '<U2'), ('x', '<f8'), ('y', '<f8'), ('z', '<f8')])
```

访问结构化数组中元素的第二种方法是通过复合类型的字段，例如

```
In [4]: m['x']
Out[4]:
array([0.5, 0. , 0. ])
```

## 第2章 数据处理

```python
In [8]: !cat water.csv
Out[8]:
symbol,x,y,z
0,0.5009,2.7238,0.8464
H,1.4049,2.4390,0.6938
H,-0.0934,1.9786,0.7321

In [9]: mole = pd.read_csv('water.csv')
```

DataFrame结构适合存储二维数据。在某些场景下，我们可能需要更多维度来存储数据。例如，假设我们有一系列分子运动轨迹的几何构型。为了方便管理数据，增加一个时间刻度维度可能会更便捷。为了在DataFrame中整合这些额外信息，可以使用MultiIndex [14]的嵌套索引方法，沿一个维度对数据进行“分组”。

```python
In [10]: pd.concat([0: mole, 1: mole], names=['tick', 'Id'])
Out[10]:
          symbol        x        y        z
tick Id
0    0         0  0.5009  2.7238  0.8464
     1         H  1.4049  2.4390  0.6938
     2         H -0.0934  1.9786  0.7321
1    0         0  0.5009  2.7238  0.8464
     1         H  1.4049  2.4390  0.6938
     2         H -0.0934  1.9786  0.7321
```

然而，使用MultiIndex在解释和操作方面都比较复杂。对于涉及高维带标签数据的场景，xarray库 [15] 是一个更合适的选择，它提供了更直接的方法。

#### 2.3.2 广播

虽然Pandas数据对象与NumPy数组有许多相似之处，但广播规则略有不同。Pandas支持在其数据对象、NumPy数组和标量变量之间进行广播。当对Series或DataFrame应用常规算术运算或NumPy ufunc操作时，广播机制遵循与NumPy中相同的原则。在这种情况下，Pandas对象被视为数组，另一个操作数的形状必须与Pandas对象的形状兼容。

当在两个Pandas Series对象之间进行操作时，Pandas会对齐它们的标签。这意味着两个Series对象的大小可以不同。对于两个Series之间任何不匹配的标签，Pandas会将NaN（非数字）赋给相应的字段。因此，即使Series对象没有完全相同的标签，也可以进行操作。例如，将一个带有标签数据的Series与另一个带有RangeIndex标签的Series相加，结果如下：

```python
In [11]: s1 = pd.Series([0.1, 0.2, 0.3])
        s2 = an_atom
        s1 + s2
Out[11]:
0          NaN
1          NaN
2          NaN
symbol     NaN
x          NaN
y          NaN
z          NaN
dtype: object
```

这个过程可以理解为两个字典的迭代代码：

```python
out = {}
for key in (*s1.keys(), *s2.keys()):
    if key in s1 and key in s2:
        out[key] = s1[key] + s2[key]
    else:
        out[key] = np.nan
```

这里，表达式 `(*s1.keys(), *s2.keys())` 生成了两个Series对象的键的并集。

当在两个DataFrame表之间执行ufunc操作时，Pandas会对齐索引和列标签。如果DataFrame表有不匹配的标签，类似于Series的处理方式，Pandas会在结果中包含相应的行或列，并将NaN赋给这些字段。

```python
In [12]: mole = pd.read_csv('water.csv')
        mole1 = pd.DataFrame([
            {'x': 1.0},
            {'x': -1.0},])
        mole - mole1
Out[12]:
   symbol       x    y    z
0     NaN -0.4991  NaN  NaN
1     NaN  2.4049  NaN  NaN
2     NaN     NaN  NaN  NaN
```

当对DataFrame和Series进行操作时，默认情况下Series是沿列应用的。DataFrame的列标签和Series的索引将对齐。如果目标是沿行应用Series，有几种方法可用。一种选择是使用`to_numpy()`方法将`Series`对象转换为NumPy数组。然后我们可以重塑NumPy数组（通过添加一个新轴作为列）以实现与`DataFrame`的广播。或者，我们可以直接使用ufunc方法，通过`axis`参数指定应用方向。方向可以设置为`axis='index'`（或等效地`axis=0`）以跨行操作，或设置为`axis='columns'`（`axis=1`）以跨列操作。以下示例展示了计算分子质心的两种方法。

```python
mass = pd.Series([15.999, 1.008, 1.008])
# 选项1
charge_center = np.sum(mole[['x', 'y', 'z']] * mass.to_numpy()[:,None],
                      axis=0)
# 选项2
charge_center = np.sum(mole[['x', 'y', 'z']].mul(mass, axis=0), axis=0)
```

在Pandas对象之间进行广播时，我们需要谨慎对待标签对齐特性。有时，这个特性可能导致与直觉相反的结果。Pandas对象中的数据可能不会按照它们显示的顺序进行处理。*即使两个Pandas对象的标签是整数索引，Pandas仍然将它们视为广播的键。*例如，当使用索引`[::-1]`反转`Series`中的数据时，它也会改变`Series`的标签。因此，如下所示执行`ser + ser[::-1]`会产生与`ser * 2`相同的输出。

```python
In [13]: ser = pd.Series([2, 3, 4])
        ser + ser[::-1]
Out[13]:
0    4
1    6
2    8
dtype: int64
```

如果我们希望按照Pandas对象出现的顺序进行广播，一个有效的方法是使用`to_numpy()`从其中一个对象中剥离标签。这将Pandas广播转换为Pandas对象和NumPy数组之间的操作，然后遵循NumPy数组的广播规则。

```python
In [14]: ser + ser[::-1].to_numpy()
Out[14]:
0    6
1    6
2    6
dtype: int64
```

#### 2.3.3 索引

Pandas对象中的元素索引类似于NumPy数组中的元素索引。它常用于选择元素和修改Pandas数据对象的特定内容。Pandas索引比NumPy数组的索引方法更复杂。Pandas为Series和DataFrame对象中的元素索引制定了几种约定，包括：

- 基于位置的索引方法。
- 基于标签的索引方法。
- 基于属性的索引方法。

##### 2.3.3.1 基于位置的索引

在基于位置的索引方法中，Series被视为一维数组，DataFrame类似于二维数组。可以根据元素的位置进行索引，类似于在NumPy数组中索引元素的方式。Pandas允许直接在[]内使用切片（例如[2:4]）来索引数据对象。输出是Series的子集或DataFrame的一行范围。

当使用单个整数作为索引器时，Series和DataFrame对象的行为有所不同。对于Series对象，它检索指定位置的元素。对于DataFrame，整数索引器不会像在二维数组中那样选择一行。相反，它被解释为列标签。要选择所需位置的行，可以使用DataFrame的.iloc属性。.iloc索引方法支持多种NumPy花式索引选项，包括整数、索引列表、切片和掩码数组。

```python
mole.iloc[:2]
mole.iloc[2,2]
mole.iloc[1:,1:]
mole.iloc[[0,2,1]]
mole.iloc[1:,[False, True, False, True]]
```

.iloc属性在索引中不支持广播规则，例如使用二维索引np.arange(3)[:,None]。因此，NumPy花式索引中的许多技术不能直接应用于pandas数据结构。无需像NumPy那样考虑索引如何通过广播规则协调。要从Pandas DataFrame中选择子表，我们只需将子表的行索引和列索引放在.iloc属性中。例如，

```python
In [15]: mole.iloc[[1,2], [False,True,False,True]]
Out[15]:
          x       z
1  1.4049  0.6938
2 -0.0934  0.7321
```

##### 2.3.3.2 基于标签的索引

基于标签的索引通过 Pandas 数据对象的 `.loc` 属性实现。在基于标签的索引方法中，索引器——无论是整数、字符串还是字符串列表——都被视为键。访问索引器就像在传统字典中使用键检索值一样。一对键可用于索引 `DataFrame` 表中的特定元素。我们可以使用 `.loc` 属性配合索引器元组来访问元素。

```
mole.loc[:, 'x']
mole.loc[[0, 2], ['x','z']]
mole.loc[:2, 'x':'z']
```

请注意，在 `.loc` 标签索引模式下，整数被视为标签，而非其数值。Pandas 对象中的整数标签可能不是按升序排列的。例如，考虑以下代码片段，其中 `index` 被反转。索引表达式 `.loc[2]` 的输出将与索引 `.iloc[2]` 的输出不同。

```
In [16]: mole_inv = mole.iloc[::-1]
        mole_inv.loc[2]
Out[16]:
symbol          H
x         -0.0934
y          1.9786
z          0.7321
Name: 2, dtype: object

In [17]: mole_inv.iloc[2]
Out[17]:
symbol          0
x          0.5009
y          2.7238
z          0.8464
Name: 0, dtype: object
```

标签索引方法允许我们使用标签作为切片的边界，例如 `mole.loc[:,'x':'z']`。与位置索引切片（结束位置被排除）不同，使用标签切片方法时，结束位置是包含在内的。请注意，当在 `.loc` 属性的切片中指定整数时，这些整数也被解释为标签，而非位置指示符。因此，结束整数包含在输出中。这与 `.iloc` 索引模式中使用的约定非常不同。例如，以下整数切片虽然看起来相似，但对 `.loc` 和 `.iloc` 产生不同的输出。

```
In [18]: mole.loc[:2, 'x':'z']
Out[18]:
          x       y       z
0  0.5009  2.7238  0.8464
1  1.4049  2.4390  0.6938
2 -0.0934  1.9786  0.7321

In [19]: mole.iloc[:2]
Out[19]:
  symbol       x       y       z
0      0  0.5009  2.7238  0.8464
1      H  1.4049  2.4390  0.6938

In [20]: mole_inv.loc[2:1]
Out[20]:
  symbol       x       y       z
2      H -0.0934  1.9786  0.7321
1      H  1.4049  2.4390  0.6938

In [21]: mole_inv.iloc[2:1]
Out[21]:
Empty DataFrame
Columns: [symbol, x, y, z]
Index: []
```

如果指定的切片整数不在轴标签内，输出将是一个空的数据对象。因此，在 Python 索引中常用的环绕表示法 `:-1` 在 `.loc` 索引方法中不适用。

```
In [22]: mole.loc[0:-1]
Out[22]:
Empty DataFrame
Columns: [symbol, x, y, z, Z]
Index: []
```

##### 2.3.3.3 基于属性的索引

在属性索引方法中，访问 `Series` 或 `DataFrame` 的属性被转换为标签索引。如果 `Series` 或 `DataFrame` 的标签是字符串，它可以被视为对象的属性。例如

```
In [23]: print(mole.symbol)
Out[23]:
0    0
1    H
2    H
Name: symbol, dtype: object
```

尽管这种索引方法不如前两种方法灵活，但由于其简单性，它在 Pandas 代码中也经常使用。

##### 2.3.3.4 DataFrame 中的元素索引

DataFrame 的索引符号 []（即 `__getitem__` 方法）同时支持位置和标签索引约定。Pandas 需要根据索引器的类型或结构来确定使用哪种索引模式。结果可能是表的某些行（通过基于位置的索引返回）或某些列（作为基于标签索引的结果）。这种灵活性可能会使程序难以理解。为了清晰和易于理解，通常建议使用 `.loc` 和 `.iloc` 属性在 DataFrame 中选择元素。

要从 DataFrame 中选择元素，需要两个索引器，一个用于行，另一个用于列。虽然从技术上讲可以使用链式索引（例如 `df[lvl1][lvl2]`）从 DataFrame 中选择元素，但由于以下几个原因，不鼓励使用这种方法：

-   它具有歧义性，因为索引语法 [] 可能访问行或列，具体取决于索引器的类型。
-   第一个索引器将创建一个中间对象，这是低效的。
-   使用链式索引时，禁止修改 DataFrame 的元素 [16]。

`.iloc` 和 `.loc` 方法分别专为基于位置和基于标签的索引方法设计。不支持在任一模式中混合使用这两种索引方法。这样做可能导致输出不正确。如果我们希望对 DataFrame 的行和列使用不同的索引方法，可以采取什么方法？

一个解决方案是在使用 `.loc` 或 `.iloc` 选择元素之前，将一种类型的索引器转换为另一种类型。将位置索引转换为标签索引很简单。通过使用位置索引从 Index 对象中选择标签，我们可以获得标签列表。然后，这些标签可以在 `.loc` 索引模式中使用。反向转换，将标签索引映射到位置索引，需要使用 Index 类的 `get_indexer` 方法。此方法可以生成标签在 Index 中的位置，例如

```
In [24]: num_idx = np.array([0, 2])
        key_idx = ['x', 'y', 'z']
        mole.loc[mole.index[num_idx], key_idx]
Out[24]:
        x       y       z
0  0.5009  2.7238  0.8464
2 -0.0934  1.9786  0.7321

In [25]: mole.iloc[num_idx, mole.columns.get_indexer(key_idx)]
Out[25]:
          x       y       z
0  0.5009  2.7238  0.8464
2 -0.0934  1.9786  0.7321
```

另一个可行的选择是使用掩码数组，它可以与位置索引和标签索引自由组合。Pandas 的 `.loc` 和 `.iloc` 索引模式都支持这种方法。例如，我们可以使用掩码数组通过三种不同的索引语法选择分子中的氢原子：

```
In [26]: h_mask = (mole.symbol == 'H').to_numpy()
        mole[h_mask]
Out[26]:
  symbol       x       y       z
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321

In [27]: mole.loc[h_mask]
Out[27]:
  symbol       x       y       z
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321

In [28]: mole.iloc[h_mask]
Out[28]:
  symbol       x       y       z
1      H  1.4049  2.4390  0.6938
2      H -0.0934  1.9786  0.7321
```

在此示例中，显式调用了 `to_numpy` 方法，将布尔类型的 Series 对象 `mole.symbol == 'H'` 转换为 NumPy 掩码数组。请注意，尽管布尔类型的 Series 看起来与 NumPy 布尔数组相似，但当用作掩码数组索引器时，它们是不同的。我们应该将布尔类型的 Series 索引器视为基于标签的索引器，它不能应用于 `.iloc` 方法。

```
In [29]: out = mole[mole.symbol == 'H']

In [30]: out = mole.loc[mole.symbol == 'H']

In [31]: out = mole.iloc[mole.symbol == 'H']
...
NotImplementedError: iLocation based boolean indexing on an integer type is
not available
```

换句话说，布尔类型 Series 的 `index` 属性必须与目标对象的标签匹配。此匹配过程与使用字典的循环代码相同

```
# out = mole.loc[mole.symbol == 'H']
bool_series = {0: False, 1: True, 2: True}
for key in df.index:
    if key in bool_series and bool_series[key]:
        out.loc[key] = mole.loc[key]
```

#### 2.3.4 query 和 eval 方法

从 DataFrame 中选择行时，根据特定列过滤行是一项常见任务。例如，要选择位于小立方体内的氢原子，我们可以使用以下代码：

```
In [32]: mole[(mole['symbol'] == 'H') &
            (mole['x'] > 0 & mole['x'] < 3.0) &
            (mole['y'] > 0 & mole['y'] < 3.0) &
            (mole['z'] > 0 & mole['z'] < 3.0)]
Out[32]:
  symbol      x      y      z
1      H  1.4049  2.439  0.6938
```

尽管此选择代码没有错误，但它看起来相当繁琐。DataFrame 类提供了一个 `query()` 方法，允许通过字符串表达式进行选择。使用 `query()`，上述选择代码可以简化为：

```
mole.query('symbol == "H" & x > 0 & x < 3.0 & y > 0 & y < 3.0 & z > 0 & z < 3.0')
```

或者以更 Pythonic 的方式编写：

```
mole.query('symbol == "H" & 0 < x < 3.0 & 0 < y < 3.0 & 0 < z < 3.0')
```

实际上，字符串表达式不仅限于选择元素。通过使用 DataFrame 类的 `eval` 方法，字符串表达式也可以促进简单的数值计算。例如，使用 `eval` 方法评估先前的字符串值过滤器可以创建一个掩码数组。通过使用此掩码数组选择元素，我们实现了与使用 `query` 方法获得的相同输出：

```
In [33]: mask = mole.eval('symbol == "H" & 0 < x < 3.0 & 0 < y < 3.0 & 0 < z < 3.0')
        print(mole[mask])
Out[33]:
  symbol      x      y      z
1      H  1.4049  2.439  0.6938
```

`eval` 方法可用于更通用的计算。例如，以下代码片段演示了如何计算分子中原子的距离

#### 2.3.5 更改DataFrame的结构

涉及更改`DataFrame`对象结构的典型场景有几种，例如

-   更改轴标签；
-   添加或删除行或列；
-   重新排列行或列。

##### 2.3.5.1 更改轴标签

要修改`DataFrame`的行或列标签，`set_axis()`和`rename()`是两个常用的方法。`set_axis`方法可以接受列表或Pandas `Index`来替换行或列标签。

```
In [35]: mole = pd.read_csv('water.csv')
        mole = mole.set_axis(['00', 'H1', 'H2'], axis=0)
        print(mole)
Out[35]:
  symbol        x        y        z
00     0  0.5009  2.7238  0.8464
H1     H  1.4049  2.4390  0.6938
H2     H -0.0934  1.9786  0.7321
```

如果任务只是修改轴上的少数几个标签，`rename`方法是更合适的选择。此方法需要一个字典来指定替换规则。

```
In [36]: mole = mole.rename(['00': 'O', 'H1': 'H0', 'H2': 'H1'], axis=0)
        mole = mole.rename(['symbol': 'name'], axis=1)
        print(mole)
Out[36]:
        name        x        y        z
0        O  0.5009  2.7238  0.8464
H0       H  1.4049  2.4390  0.6938
H1       H -0.0934  1.9786  0.7321
```

##### 2.3.5.2 插入或删除行和列

要向DataFrame中插入几行或几列，我们可以将数据赋值给新的标签：

```
mole = pd.read_csv('water.csv')
In [37]: mole.loc[:, ['mass', 'Znuc']] = \
                np.array([[15.999, 1.008, 1.008], [8, 1, 1]]).T
        mole.loc['01'] = mole.iloc[0]
        print(mole)
Out[37]:
        name        x        y        z   mass  Znuc
0        O  0.5009  2.7238  0.8464  15.999     8
H0       H  1.4049  2.4390  0.6938   1.008     1
H1       H -0.0934  1.9786  0.7321   1.008     1
01       O  0.5009  2.7238  0.8464  15.999     8
```

或者，我们可以将新数据放在一个单独的表中，然后使用pd.concat函数将新表与原始表合并。

```
In [38]: mole = pd.read_csv('water.csv')
        info = pd.DataFrame([[15.999, 8],
                            [ 1.008, 1],
                            [ 1.008, 1]], columns=['mass', 'Znuc'])
        pd.concat([mole, info], axis=1)
Out[38]:
        symbol        x        y        z   mass  Znuc
0        O  0.5009  2.7238  0.8464  15.999     8
1        H  1.4049  2.4390  0.6938   1.008     1
2        H -0.0934  1.9786  0.7321   1.008     1
```

pd.concat函数会自动对齐标签。如果两个DataFrame的标签不完全相同，多余的标签将被放置在新的列（或行）中。

```
In [39]: mole1 = pd.DataFrame([[
                'symbol': 'H', 'z': 0.5843, 'x': 0.2245, 'y': 3.6050,
                'Zeff': 0.5]])
```

```
pd.concat([mole, mole1], axis=1)
Out[39]:
   symbol    x      y      z  Zeff
0       O  0.5009  2.7238  0.8464  NaN
1       H  1.4049  2.439   0.6938  NaN
2       H -0.0934  1.9786  0.7321  NaN
0       H  0.2245  3.605   0.5843  0.5
```

在向表中添加新列时，我们可能希望根据另一列中的类别信息来合并数据。这个过程类似于关系数据库中的`join`操作。`DataFrame`中的`join`方法提供了将一个表合并到另一个表的功能。例如，考虑一个存储各种原子常数的表，如原子质量和核电荷数。我们可以根据原子类型将这些信息插入到`mole`表的新列中。`join`方法可以高效地从第二个表中提取属性，而无需遍历`mole`中的每个原子并逐一赋值额外的属性。

```
In [40]: mole = pd.read_csv('water.csv')
        atom_prop = pd.DataFrame({
            'mass': {'H': 1.008, 'C': 12.01, 'O': 15.999},
            'Znuc': {'H': 8, 'C': 1, 'O': 1},})
        mole.join(atom_prop, on='symbol', how='left')
Out[40]:
   symbol    x      y      z    mass  Znuc
0       O  0.5009  2.7238  0.8464  15.999     1
1       H  1.4049  2.4390  0.6938   1.008     8
2       H -0.0934  1.9786  0.7321   1.008     8
```

在这个例子中，关键字`on='symbol'`指定了`symbol`列中的元素被用作键，以从第二个表中选择相应的元素。此命令可以被视为下面列出的一系列操作的结果。

```
In [41]: on = mole.loc[:, 'symbol']
        df1 = atom_prop.loc[on]
        df2 = df1.reset_index(drop=True)
        pd.concat([mole, df2], axis=1)
```

除了`join`方法，也可以使用`pd.merge`来连接两个`DataFrame`。`pd.merge`函数支持使用更广泛的数据合并控制选项来连接两个表。然而，其基本概念与`join`方法并无显著不同。在设置合并选项时，`pd.merge`函数需要为每个表指定选项，而在`DataFrame.join`的情况下，我们只需要为一个表进行设置。例如，我们可以使用`pd.merge`来实现与上一个示例中`join`命令相同的结果。

```
In [42]: pd.merge(mole, atom_prop,
            left_on='symbol', right_index=True, how='left')
Out[42]:
   symbol      x      y      z    mass  Znuc
0       0  0.5009  2.7238  0.8464  15.999     1
1       H  1.4049  2.4390  0.6938   1.008     8
2       H -0.0934  1.9786  0.7321   1.008     8
```

第一个表的合并键由关键字`left_on`和`left_index`指定，而第二个表的键由`right_on`和`right_index`确定。关键字`left_on`指定第一个表中的列将用作连接键。如果设置了`left_index=True`，则第一个表的索引应作为连接键。类似地，关键字`right_on`和`right_index`对第二个表应用相同的逻辑。大致上，`pd.merge`函数的输出可以被视为以下四个步骤的结果。

1.  从两个表中提取键。
2.  合并这些键以创建一组用于索引的联合键。
3.  使用联合键索引两个表中的元素。
4.  连接输出，类似于之前为`join`方法演示的过程。

通过为关键字`how`设置不同的值，`DataFrame.join`方法和`pd.merge`函数可以以各种方式合并表并扩展表的行或列。指定`how='left'`意味着输出表将仅使用第一个表的键。换句话说，输出表中不会扩展额外的行。

JOIN是关系数据库（SQL DB）中的基本操作。Pandas中的join和merge方法与SQL中JOIN操作的设计密切相关。因此，除了Pandas文档外，也可以查阅SQL文档以获取有关表连接的规则和示例。Pandas官方文档[19]中提供了SQL与Pandas之间JOIN操作的全面比较。

##### 2.3.5.3 重新组织行和列

在许多情况下，重新排列行和列只需要索引操作。例如，要更改`DataFrame`中的列顺序，我们可以使用新顺序的标签列表来索引列：

```
In [43]: mole.loc[:, ['x', 'y', 'z', 'symbol']]
Out[43]:
        x      y      z symbol
0  0.5009  2.7238  0.8464      0
1  1.4049  2.4390  0.6938      H
2 -0.0934  1.9786  0.7321      H
```

其他方法，例如 `pd.reindex` 和 `pd.sort_index`，也提供了重新排列行或列的功能。`pd.reindex` 与 `.loc` 索引方法非常相似。该函数的增强之处在于能够处理缺失的标签。`pd.reindex` 可以为缺失的标签创建新的行或列，从而避免了 `.loc` 索引方法可能引发的 `KeyError`。

```
In [44]: mole.reindex([2, 3, 1, 3, 0], axis=0)
Out[44]:
   symbol      x      y      z
2       H -0.0934  1.9786  0.7321
3     NaN     NaN     NaN     NaN
1       H  1.4049  2.4390  0.6938
3     NaN     NaN     NaN     NaN
0       O  0.5009  2.7238  0.8464

In [45]: mole.reindex([2, 3, 1, 3, 0], axis=0).sort_index(axis=0)
Out[45]:
   symbol      x      y      z
0       O  0.5009  2.7238  0.8464
1       H  1.4049  2.4390  0.6938
2       H -0.0934  1.9786  0.7321
3     NaN     NaN     NaN     NaN
3     NaN     NaN     NaN     NaN
```

在某些场景下，我们可能希望使用特定列的内容作为行和列的新标签，并根据这些新的行和列来重组表格。函数 `pd.pivot` 和 `pd.pivot_table` 专为这类重组而设计。例如，让我们考虑一个水分子簇。

```
In [46]: import io
        cluster = pd.read_csv(io.StringIO('''
        symbol,x,y,z,monomer,Q
        O0, 2.8340, 0.1692,-1.5178, 1,-0.65
        H1, 3.0891,-0.0804,-2.4090, 1, 0.33
        H2, 2.5136, 1.0741,-1.5178, 1, 0.33
        O0, 0.5009, 2.7238, 0.8464, 2,-0.64
        H1, 1.4049, 2.4390, 0.6938, 2, 0.31
        H2,-0.0934, 1.9786, 0.7321, 2, 0.32
        '''))
```

在此表中，`monomer` 标签下为不同的水分子分配了唯一标识符。`Q` 列记录了簇中原子的有效电荷。为了研究簇中原子的有效电荷，我们可以使用 `pd.pivot` 函数将它们提取到一个单独的表中：

```
In [47]: cluster.pivot(columns='symbol', index='monomer', values='Q')
Out[47]:
symbol      H1    H2    OO
monomer
1         0.33  0.33 -0.65
2         0.31  0.32 -0.64
```

在输出表中，原始表中的 `monomer` 和 `symbol` 列被重组为行和列，每行每列都有唯一的标签。`Q` 列的数据被相应地放置在新表中。

使用 `pd.pivot` 函数重组表格时，它对 `DataFrame` 的内容有一些约束。例如，它要求 `columns` 和 `index` 的组合不能包含重复的标签对。这个限制可以通过更强大的工具 `pd.pivot_table` [20] 来克服。`pd.pivot_table` 的原理与 `pd.pivot` 函数类似。然而，`pd.pivot_table` 引入了对具有重复标签的数据应用聚合方法的能力。

#### 2.3.6 数据类型

Pandas 的 `Series` 对象要求所有字段具有单一数据类型。要检查 `Series` 的数据类型，我们可以查看其 `.dtype` 属性。对于 `DataFrame`，一个 `DataFrame` 对象可以包含多个 `Series` 作为其列，从而为不同的列容纳不同的数据类型。`.dtypes` 属性可用于检查每列的数据类型。

创建 `DataFrame` 时，如果未明确定义数据类型，Pandas 将自动推断每列的数据类型。这种自动推断通常是准确的。然而，当某些字段存在缺失数据时，它可能会变得不准确。Pandas 基于可用数据推断数据类型，这可能并不总是与预期的数据类型匹配。

让我们考虑以下示例。`Znuc` 列旨在使用整数类型记录每个原子的质子数。此信息在两行中缺失。这些缺失的条目在 Pandas 中被标记为 `NaN`。由于整数类型无法表示 `NaN`，Pandas 自动将此列的 `dtype` 推断为 `float` 以容纳 `NaN` 值。

```
In [48]: mole = pd.DataFrame([
            {'symbol': 'O', 'x': 0.5009, 'y': 2.7238, 'z': 0.8464, 'Znuc': 8},
            {'symbol': 'H', 'x': 1.4049, 'y': 2.4390, 'z': 0.6938,},
            {'symbol': 'H', 'x': -0.0934, 'y': 1.9786, 'z': 0.7321,}])
        print(mole.dtypes)
Out[48]:
symbol    object
x          float64
y          float64
z          float64
Znuc       float64
dtype: object
```

我们能否在构建 DataFrame 时强制 Pandas 遵循我们为该列指定的数据类型？遗憾的是，截至 2.2 版本，Pandas 在实例化 DataFrame 时不支持为特定列指定数据类型。

一些函数，例如 `pd.read_csv`，在创建 DataFrame 时提供了为列指定数据类型的功能。如果 DataFrame 是从 CSV 文件创建的，如以下示例所示，我们可以使用字典来强制指定每列的数据类型。对于未明确指定数据类型的列，Pandas 会自动推断其数据类型。

```
In [49]: pd.read_csv(io.StringIO('''
    symbol,x,y,z,Znuc
    0, 0.5009,2.7238,0.8464,8
    H, 1.4049,2.4390,0.6938,
    H,-0.0934,1.9786,0.7321,
    '''), dtype={'Znuc': pd.Int64Dtype()})
Out[49]:
  symbol      x      y      z  Znuc
0      0  0.5009  2.7238  0.8464     8
1      H  1.4049  2.4390  0.6938  <NA>
2      H -0.0934  1.9786  0.7321  <NA>
```

您可能已经注意到，在此示例中，`Znuc` 列的数据类型被定义为 `pd.Int64Dtype()`，而不是 Python 的 `int` 或 NumPy 的 `np.integer` 类型。`pd.Int64Dtype` 是 Pandas 引入的一种扩展整数类型，旨在克服传统整数类型无法表示缺失值或 NaN 数据的限制。扩展整数类型使用 `pd.NA` 来表示缺失值。类似地，为了解决其他 Python 和 NumPy 内置数据类型的缺失值表示问题，Pandas 还引入了扩展类型，例如 'Int32'、'Int16'、'boolean'、'Float64'、'Float32' 等。常量变量 `pd.NA` 用于表示这些扩展类型的缺失值 [21]。

#### 2.3.7 缺失数据

与使用 NumPy 的计算代码不同，缺失值（或 NaN）在 Pandas 数据对象和操作中非常常见。让我们列出一些可能引入缺失值的典型场景：

- 当两个 `Series`（或 `DataFrame`）对象相加时，仅存在于其中一个对象中的字段会生成 NaN 值。
- 如果存在不匹配的标签，在合并或连接两个 `DataFrame` 对象时可能会出现缺失值。
- 从外部源（如 CSV 文件）读取数据时经常会遇到缺失值。

在 Pandas 应用中，与在 NumPy 中一样，仔细处理 NaN 值至关重要。以下函数（以及 `DataFrame` 和 `Series` 的方法）通常用于过滤或处理 NaN 值：

- `isna` 生成一个布尔掩码，指示缺失值的存在。
- `notna` 识别非缺失值，与 `isna` 相反。
- `dropna` 移除任何包含 NaN 值的行或列。
- `fillna` 用指定的数据替换 NaN 值。

#### 2.3.8 分组与聚合

`groupby` 方法将 *拆分-应用-合并* 操作封装到一个过程中。例如，考虑我们用于 `pd.pivot` 函数的示例。我们可以使用拆分-应用-合并方法来实现 `pd.pivot` 的功能，如下所示：

```
In [50]: out = []
        index = []
        for monomer in set(cluster['monomer']):
            # split
            df = cluster[cluster['monomer'] == monomer]
            # apply
            data = df.set_index('symbol').Q
            index.append(monomer)
            out.append(df)
        # combine
        out = pd.DataFrame(out, index=index)
        print(out)
Out[50]:
symbol      H1      H2      00
1         0.33    0.33   -0.65
2         0.31    0.32   -0.64
```

使用 `groupby`，只需一行代码即可实现相同的功能。

```
out = cluster.groupby('monomer').apply(lambda df: df.set_index('symbol').Q)
```

在 *拆分* 步骤中，`groupby` 根据指定列的值对表格进行分类。对于每个类别，它生成一个 `DataFrame`，然后将其作为参数传递给 `apply` 方法指定的函数。

## 114 第2章 数据处理

In [51]: for monomer, df in cluster.groupby('monomer'):
            print(monomer)
            print(df)
Out[51]:
1
  symbol    x      y      z  monomer     Q
0     00  2.8340  0.1692 -1.5178       1 -0.65
1     H1  3.0891 -0.0804 -2.4090       1  0.33
2     H2  2.5136  1.0741 -1.5178       1  0.33
2
  symbol    x      y      z  monomer     Q
3     00  0.5009  2.7238  0.8464       2 -0.64
4     H1  1.4049  2.4390  0.6938       2  0.31
5     H2 -0.0934  1.9786  0.7321       2  0.32

为了提高效率，Pandas不会生成一个实际的中间`DataFrame`。相反，`groupby`方法返回一个`GroupBy`对象，它代表了分割过程的结果。

除了使用`DataFrame`中的列，`groupby`方法还可以根据自定义标签或任何能够对Pandas对象的`index`进行分类的函数来分割`DataFrame`（或`Series`）。例如，以下代码中使用了自定义标签进行`groupby`：

In [52]: cluster['Q'].groupby(['A', 'B', 'A', 'B', 'A', 'B']).max()
Out[52]:
A    0.33
B    0.33
Name: Q, dtype: float64

`groupby`也支持使用函数来生成标签：

In [53]: cluster['Q'].groupby(lambda index: index % 2).max()
Out[53]:
0    0.33
1    0.33
Name: Q, dtype: float64

在`apply`步骤中，我们可以自定义一个Python函数并将其传递给`GroupBy.apply`方法。然后，每个组的自定义函数输出被聚合成一个单独的Pandas对象。聚合的结果可以是不同类型的Pandas对象，这取决于自定义函数的输出数据类型。如果输出不是Pandas数据对象，例如一个标量变量，它会被聚合成一个`Series`。如果输出是`DataFrame`对象，它们会被合并成一个单独的`DataFrame`。如果自定义函数返回一个`Series`，`GroupBy.apply`方法会尝试推断聚合结果的格式。这种推断基于`Series`的`index`。如果所有输出都具有一致的`index`，`apply`方法将返回一个`DataFrame`。这就是为什么我们在前一个示例的自定义函数中调用`set_index('symbol')`方法，从而导致索引一致的原因。

虽然`apply`方法为`GroupBy`对象提供了一个通用的解决方案，但Pandas针对常见的用例专门优化了几种`groupby-apply`模式[22]。这些功能包括：

- *聚合*。`GroupBy.agg`方法用于对每个组中的每一列应用聚合函数。聚合函数可以将一列缩减为一个标量。例如，

```python
cluster.groupby(cluster['monomer']).apply(lambda x: x.sum(axis=0))
```

可以使用按列的`agg`方法重写为

```python
cluster.groupby(cluster['monomer']).agg(lambda x: x.sum())
```

或者更简洁地写为

```python
cluster.groupby(cluster['monomer']).sum()
```

某些聚合函数，如`max`、`sum`、`mean`和`std`，经过高度优化，并作为`GroupBy`类的方法实现。

- *转换*。`GroupBy.transform`方法可以用一个使用相同`index`的`DataFrame`替换每个组的`DataFrame`。

- *过滤*。`GroupBy.filter`方法可以根据指定的过滤规则排除某些组。

#### 2.3.9 视图与副本

Pandas在其数据对象中采用了内存共享设计，这与NumPy数组中的视图和副本概念密切相关。这一特性引出了一个重要问题：我们如何确定一个Pandas对象是独占其数据还是与他人共享数据？不幸的是，Pandas中的数据共享规则不如NumPy中那样清晰。Pandas对不同的数据对象采用不同的数据共享机制。

`Series`对象的内存管理类似于常规的NumPy数组。当从`Series`对象中选择元素时，只要可能，数据就会在`Series`对象之间共享。换句话说，`Series`对象的一个切片与原始`Series`共享内存。其他索引方法，如位置索引或标签索引，将导致数据被复制到新的`Series`中。

```python
In [54]: an_atom = pd.Series(['symbol': 'O', 'x': 0.5009, 'y': 2.7238, 'z': 0.8464])
        ser = an_atom[3::-1]
        ser[1] = 2.5
        print(an_atom)
Out[54]:
symbol            0
x            0.5009
y               2.5
z            0.8464
dtype: object

In [55]: an_atom = pd.Series({'symbol': 'O', 'x': 0.5009, 'y': 2.7238, 'z': 0.8464})
         ser = an_atom[[3,2,1]]
         ser[1] = 2.5
         print(an_atom)
Out[55]:
symbol            0
x            0.5009
y            2.7238
z            0.8464
dtype: object
```

如果使用`to_numpy()`方法将Series转换为NumPy数组，生成的NumPy数组和原始Series对象共享相同的数据缓冲区。

```python
In [56]: atom_array = an_atom.to_numpy()
         atom_array[1:] = 0.
         print(an_atom)
Out[56]:
symbol            0
x              0.0
y              0.0
z              0.0
dtype: object
```

Pandas DataFrame是Series对象的集合。如果我们从DataFrame中选择一列，我们实际上是在访问相应Series对象的引用。这个引用充当原始DataFrame的视图。对这些Series对象所做的修改将反映在关联的DataFrame中。

```python
In [57]: mole = pd.read_csv('water.csv')
         coord_y = mole.loc[:, 'y']
         mole.loc[mole.symbol=='O', 'x':'z'] = 1.0
         print(coord_y)
Out[57]:
0    1.0000
1    2.4390
2    1.9786
Name: y, dtype: float64
```

这是`DataFrame`中唯一能确保数据共享行为的场景。任何其他操作，例如选择单行、切片多行或多列，或转置`DataFrame`，都可能导致原始表的视图或副本。结果受多种因素影响，包括数据类型、表的结构、对表执行的操作等等。因此，很难保证对`DataFrame`的修改是否会影响其子表的内容。事实上，通常不鼓励在创建Pandas数据对象后对其进行修改。如果必须修改，每当有疑问时，建议显式调用`.copy()`方法来创建数据的独立副本。

NumPy为了更好的内存效率会急切地返回数组视图。与NumPy不同，Pandas在处理数据视图和副本时并不优先考虑性能。即使在输出中可以重用数据，Pandas中的函数和方法（如`set_axis`和`fillna`）也会返回数据对象的新副本。这种设计选择可能导致性能损失，尤其是在处理较大数据集时。为了解决这个问题，许多Pandas函数提供了`inplace=True`关键字参数。当设置此参数时，它指示函数直接修改输入的`DataFrame`，而不是创建新的副本。默认情况下，`inplace`选项始终是禁用的。

### 总结

在本章中，我们介绍了NumPy和Pandas的一些基本使用方法，包括两个库的通用函数、广播、索引和其他特性。我们详细讨论了NumPy数组的数据结构和数组视图的特性。基于这些知识，我们提出了许多关于NumPy和Pandas的使用技巧。然而，这些仅代表了NumPy和Pandas功能的一小部分。这些库是特别重要的工具，因为它们在数据分析工作中被广泛使用。仔细阅读它们的文档总是有益的。

在下一章中，我们将把重点转向数据可视化，这是数据处理和分析的另一个关键方面。

### 参考文献

- [1] NumPy Developers, Numpy documentation - universal functions (ufuncs), https://numpy.org/doc/stable/reference/ufuncs.html#available-ufuncs, 2024.
- [2] Wikipedia Contributors, Page fault, https://en.wikipedia.org/wiki/Page_fault, 2024.
- [3] Wikipedia Contributors, Addressing mode, https://en.wikipedia.org/wiki/Addressing_mode, 2024.
- [4] NumPy Developers, Numpy documentation - the array interface protocol, https://numpy.org/doc/stable/reference/arrays.interface.html#object.__array_interface__, 2024.

### 参考文献

- [5] Wikipedia Contributors, Cpu cache, https://en.wikipedia.org/wiki/CPU_cache, 2024.
- [6] Python Software Foundation, multiprocessing.shared_memory – shared memory for direct access across processes, https://docs.python.org/3/library/multiprocessing.shared_memory.html, 2024.
- [7] Wikipedia Contributors, Indeterminate form, https://en.wikipedia.org/wiki/Indeterminate_form, 2024.
- [8] The mpmath development team, mpmath: a Python library for arbitrary-precision floating-point arithmetic (version 1.3.0), http://mpmath.org/, 2023.
- [9] S. Berg, Nep 41 — first step towards a new datatype system, https://numpy.org/neps/nep-0041-improved-dtype-support.html, 2024.
- [10] L.P. Ramos, Duck typing in python: writing flexible and decoupled code, https://realpython.com/duck-typing-python/, 2024.
- [11] NumPy Developers, Numpy documentation - subclassing ndarray, https://numpy.org/doc/stable/user/basics.subclassing.html, 2024.
- [12] J. VanderPlas, Python Data Science Handbook: Essential Tools for Working with Data, O'Reilly Media, Inc, Sebastopol, CA, 2016.
- [13] L. Ramalho, Fluent Python: Clear, Concise, and Effective Programming, O'Reilly Media, 2015, https://books.google.co.in/books?id=bIZHCgAAQBAJ.
- [14] Pandas Development Team, Pandas user guide - multiindex / advanced indexing, https://pandas.pydata.org/docs/user_guide/advanced.html, 2024.
- [15] S. Hoyer, J. Hamman, xarray: N-D labeled arrays and datasets in Python, Journal of Open Research Software 5 (1) (2017), https://doi.org/10.5334/jors.148.
- [16] Pandas Development Team, Pandas user guide - why does assignment fail when using chained indexing?, https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#why-does-assignment-fail-when-using-chained-indexing, 2024.
- [17] Pandas Development Team, Pandas user guide - expression evaluation via eval(), https://pandas.pydata.org/pandas-docs/stable/user_guide/enhancingperf.html#expression-evaluation-via-eval, 2024.
- [18] D.M. Cooke, F. Alted, et al., Numexpr: fast numerical expression evaluation, https://numexpr.readthedocs.io/en/latest/, 2024.
- [19] Pandas Development Team, Pandas user guide - comparison with sql, https://pandas.pydata.org/pandas-docs/stable/getting_started/comparison/comparison_with_sql.html#compare-with-sql-join, 2024.
- [20] Pandas Development Team, Pandas user guide - reshaping and pivot tables, https://pandas.pydata.org/pandas-docs/stable/user_guide/reshaping.html, 2024.
- [21] Pandas Development Team, Pandas user guide - working with missing data, https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html, 2024.
- [22] Pandas Development Team, Pandas user guide - group by: split-apply-combine, https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html, 2024.

## 第3章 可视化

可视化在数据处理和分析中扮演着至关重要的角色。与公式和理论分析相比，它能提供对问题或想法更直观的理解。

Python 中有大量开源工具可用于创建图形。在科学数据领域，Matplotlib 成为处理 NumPy 数组和 Pandas 数据对象的主要工具。

尽管 Matplotlib 在创建二维图像方面表现出色，但其三维可视化能力相当有限，且性能不佳。那么，对于三维可视化，我们有哪些选择呢？一个选择是 Mayavi 库。它专为科学数据可视化而设计。

可视化量子化学数据带来了独特的挑战。除了使用 Matplotlib 和 Mayavi 等工具进行数据分析外，我们通常还需要使用外部可视化软件来显示分子、晶体、波函数等对象的三维可视化。这些外部可视化软件包无法直接在 Python 中操作。相反，我们必须使用特定的数据格式（如 Molden 和 Cube 文件）与它们交互。如何以编程方式生成这些文件呢？Python 中的 Jinja 模板技术提供了一些思路。

在本章中，我们将讨论如何使用这些 Python 工具来完成数据可视化任务。

### 3.1 Matplotlib

本节采用以下 Matplotlib 导入约定。

```python
import matplotlib.pyplot as plt
```

Matplotlib 绘图的典型工作流程可总结如下：

1.  创建一个 `plt.Figure` 对象和 `plt.Axes` 对象。
2.  调用 `Axes` 对象提供的绘图函数。
3.  根据需要调整坐标轴属性。
4.  显示绘图。

在第一步中，我们可以使用 `plt.figure()` 函数创建一个 `Figure` 实例。在这个 `Figure` 内，有几种方法可用于创建单个或多个绘图。

-   `Figure.subplots()`：此函数创建一组绘图。这些绘图是 `Axes` 对象。
-   `Figure.add_subplot()`：这会在图形内添加一个单独的绘图（即 `Axes` 对象）。
-   `Figure.subfigures()`：这会在图形内创建一组逻辑子图。在每个子图中，仍需在处理实际绘图功能之前创建绘图（`Axes`）。
-   `Figure.add_subfigure()`：这会在图形内添加一个单独的逻辑子图。
-   `plt.subplot()`：创建绘图的快捷方式。此命令本质上等同于 `plt.figure().add_subplot()`。
-   `plt.GridSpec()`：此类引入网格，可将图形划分为任意形状的子图。
-   `Figure.add_axes()`：此函数在图形内插入一个单独的绘图。

这里，我们简要演示如何使用 `Figure.add_subplot` 方法。如果您有兴趣探索其他方法，我们建议查阅 Matplotlib 官方文档或专门的书籍，例如 Jake Vanderplas 所著的 *Python Data Science Handbook: Essential Tools for Working with Data* [1]。函数调用

```python
add_subplot(rows, cols, index)
```

将图形划分为 `rows` × `cols` 个单元格。根据参数 `index`，从左上到右下，将选择其中一个单元格并在那里创建一个 `Axes` 对象。图 3.1 展示了 `add_subplot` 命令的效果。

![](img/74e895dd743e9154cc4757af34beb267_133_0.png)

**图 3.1**
`add_subplot` 的输出。

接下来，我们可以为获得的 `Axes` 对象创建基本绘图。下面演示几个常见的可视化任务。这些任务的结果如图 3.2 所示。

![](img/74e895dd743e9154cc4757af34beb267_134_0.png)

**图 3.2**
各种绘图函数的输出。

```python
fig, ax = plt.subplots()

# Line plots
x = np.arange(10)
y = np.random.rand(10).cumsum()
ax.plot(x, y)

# Scatter plots
ax.scatter(x, y)

# Error bars
yerr = .1 * np.random.rand(len(x))
ax.errorbar(x, y, yerr=yerr)

# Vertical bars
np.random.seed(1)
cat = ('A', 'B', 'C')
weights = np.random.rand(2, 3)
ax.bar(np.arange(.15, .85, .3)    , weights[0], width=.1)
ax.bar(np.arange(.15, .85, .3)+.1, weights[1], width=.1)
ax.set_xticks([.2, .5, .8], labels=cat)

# Horizontal bars
ax.barh(np.arange(.1, .7, .25)    , weights[0], height=.1)
ax.barh(np.arange(.1, .7, .25)+.1, weights[1], height=.1)
ax.set_yticks([.15, .4, .65], labels=cat)

# Histogram
ax.hist(np.random.standard_normal(100), bins=10)

# Pie plots
ax.pie(weights, labels=cat)

# The value of a matrix
xy = np.random.rand(10,10)
ax.imshow(xy)

# Contour
X, Y = np.meshgrid(np.arange(-3.0, 3.0, .05), np.arange(-2.0, 2.0, .05))
r0 = X**2 + (Y+1.)**2
r1 = (X+1.5)**2 + (Y+.5)**2
Z = .32*np.exp(-2*r0) - .65*np.exp(-r1)
ax.contour(X, Y, Z)
```

获得基本绘图后，我们可以通过调整 `Axes` 对象的各种属性来改善视觉外观，包括颜色、线条样式和坐标轴样式等。下面，我们概述一些在绘图中经常调整的属性：

-   *数据标记。* 在 `ax.scatter` 和 `ax.plot` 绘图中，我们可以自定义数据指针标记的可视化效果，包括其形状、大小、颜色和透明度。常见的形状标记包括：
    -   'o' 表示圆形标记，
    -   's' 表示方形标记，
    -   'v' 表示向下三角形标记，
    -   '^' 表示向上三角形标记，
    -   '+' 表示加号标记，
    -   'x' 表示叉号标记。
    标记大小可以通过 `markersize` 关键字参数修改。要指定颜色，可以将单个字母如 'r'、'g'、'b'、'k'（黑色）、'c'（青色）赋值给 `color` 关键字参数。透明度可以使用 `alpha` 关键字参数控制，该参数接受 0 到 1 之间的数字。

## 124 第3章 可视化

• `ax.plot` 方法的*线条样式*。关键字 `linestyle`（或简写为 `ls`）的选项包括：
- 实线 `ls='-'`，
- 虚线 `ls='--'`，
- 点线 `ls=':'`，
- 点划线 `ls='-.'`。
可以通过使用 `marker` 关键字来突出数据点、`color` 关键字来设置颜色以及 `linewidth` 关键字来调整线宽，从而改善线条的外观。除了这些关键字，Matplotlib 还支持一种简写字符串表示法，可以同时指定数据标记、线条样式和线条颜色。例如，简写表示法 `'s--r'` 表示带有方形标记的红色虚线。

• *颜色表示*。除了前面提到的单字母表示法外，颜色也可以通过预定义名称指定，例如 `color='darkgreen'` 和 `color='tab:purple'`。此外，Matplotlib 支持通过十六进制代码 `'#RRGGBB'` 或三元浮点数元组 `(r, g, b)` 来定义 RGB 分量颜色。关于 Matplotlib 颜色方案的详细描述，请参阅 Matplotlib 文档 [2–4]。

• *坐标轴外观*。可以使用 `set_xlim`、`set_ylim`、`set_xticks` 和 `set_yticks` 函数来调整坐标轴。顾名思义，它们分别用于调整坐标轴的范围和坐标轴上刻度的显示。可以使用 `ax.set_xlabel` 和 `ax.set_ylabel` 方法添加坐标轴标签。要启用对数坐标，可以调用：

```
ax.set_xscale('log')
ax.set_yscale('log')
```

• *图例*。如果在任何绘图函数中使用了 `label` 关键字，`ax.legend` 方法可以为这些标签生成图例。`ax.legend` 方法中的 `loc` 关键字可以设置图例的位置。例如，

```
ax.legend(loc='upper left')
```

将图例放置在绘图区域的左上角。其他常见位置包括 `'upper center'`、`'upper right'`、`'center left'`、`'center right'` 等。

• *文本和注释*。`ax.text` 方法可以在绘图中插入说明性文本。命令

```
ax.text(x, y, 'message')
```

将 `'message'` 定位在绘图坐标 `(x, y)` 处。此外，`ax.annotate` 方法提供了一种在文本中插入更多信息元素（如箭头和其他注释符号）的方式。此方法需要指定文本和箭头的位置。例如，以下语句将文本 `'message'` 定位在坐标 `(2, 2)` 处，并绘制一个从 `(2, 2)` 指向 `(1, 3)` 的箭头。

```
ax.annotate('message', xy=(1, 3), xytext=(2, 2),
            arrowprops=dict(arrowstyle='->'))
```

• *文本格式化*。在与文本相关的方法中，例如 `ax.text`、`ax.annotate` 以及前面提到的 `ax.set_xlabel`、`ax.set_xticks` 等，可以使用 `fontfamily`、`fontsize` 和 `rotation` 等参数来调整文本的外观。此外，Matplotlib 支持在文本消息中使用 LaTeX 数学符号。例如，输入 TeX 风格的表示法 `r'$\mu_0$'` 可以显示 $\mu_0$。请注意定义原始 Python 字符串的前缀 `r`。这确保了原始字符串在传递给 Matplotlib 函数时不会转义反斜杠字符。

绘图工作流的最后一步是显示或保存图像。通常，调用 `plt.show()` 方法来显示图像。但是，如果在 Jupyter Notebook 中启用了 `%matplotlib` 魔法命令，则无需显式调用 `plt.show()` 函数。图像会自动显示。

保存图像有两种常用方法。在显示图像的交互式窗口中，您可以单击*保存*按钮并选择格式来保存绘图。要在非交互式环境中保存图像，可以使用 `Figure.savefig` 函数，例如

```
fig.savefig('result.png')
fig.savefig('result.jpg')
fig.savefig('result.svg')
fig.savefig('result.pdf')
```

根据文件名的后缀，Matplotlib 可以自动选择合适的后端来将绘图渲染为所需的图像格式。

为了帮助您快速定位 Matplotlib 绘图的基本配置，我们在图 3.3 中总结了 Matplotlib 的常用功能。

到目前为止，我们已经概述了如何使用 Matplotlib。如果您正在寻求学习 Matplotlib 的全面指南，Jake Vanderplas 所著的 *Python Data Science Handbook: Essential Tools for Working with Data, 2nd Edition* 是一本极好的参考书。该书提供了关于如何使用 Matplotlib 的详细说明和示例。此外，浏览 Matplotlib 官方网站上的画廊是掌握 Matplotlib 的另一种有效方法。

### 3.2 Pandas 可视化

Matplotlib 中的几个绘图函数也支持 Pandas 数据对象的可视化。例如，`ax.plot` 函数可以识别 `Series` 和 `DataFrame`，并自动选择索引和数据进行可视化。然而，更常见的 Pandas 数据可视化方法是 `Series` 和 `DataFrame` 对象的 `.plot()` 方法。这个 Pandas 内置的绘图功能扩展了 Matplotlib API 的功能。具体来说，对于 `DataFrame` 对象，它可以自动选择数据列，并配置图例、刻度标签和其他可视化元素。

Pandas 的 `.plot` 方法支持 Matplotlib 提供的大多数绘图类型，例如 `area`、`barh`、`density`、`hist`、`line`、`scatter`、`bar`、`box`、`hexbin`、`kde` 和 `pie`。这些绘图函数的使用非常简单。只需访问 `DataFrame` 对象的特定绘图函数 `.plot.[function_name]` 即可。例如，通过此 API 实现以下代码，我们生成了图 3.4 所示的绘图。

```
python
fig, axs = plt.subplots(3, 3, figsize=(9, 8))
df = pd.DataFrame(np.random.rand(5,3), columns=['x', 'y', 'z'])
for i, key in enumerate(['line', 'density', 'box', 'area', 'bar', 'barh']):
    getattr(df.plot, key)(ax=axs[i//3,i%3], title=key)

data = np.random.rand(200,3).cumsum(axis=1)
df = pd.DataFrame(data, columns=['x', 'y', 'z'])
df.plot.hist(ax=axs[2,0], title='hist')
df.plot.scatter('x', 'y', ax=axs[2,1], title='scatter')
df.plot.hexbin('x', 'y', 'z', ax=axs[2,2], title='scatter')
```

![](img/74e895dd743e9154cc4757af34beb267_138_0.png)

### 图 3.3
Matplotlib 绘图功能速查表。

![](img/74e895dd743e9154cc4757af34beb267_139_0.png)

### 图 3.4
Pandas 绘图方法。

要自定义 Pandas 绘图，可以为 Pandas `.plot` 方法指定一些关键字参数，包括 `label`、`style`、`xticks`、`yticks`、`xlim`、`ylim`、`title`、`alpha`、`kind`、`figsize` 等。此外，要将输出定向到特定的 `Axes` 对象，可以使用 `ax` 关键字参数。此选项对于进一步增强和自定义 Pandas 绘图非常有用。例如，

```
In [3]: ax = plt.subplot(111)
        df.plot.bar(ax=ax)
        ax.legend(loc='upper left')
```

除了 Pandas 中的内置绘图功能外，还有几个优秀的开源包可用于可视化 Pandas 数据。例如，Seaborn [5] 是一个基于 Matplotlib 的工具，专为 Pandas 数据可视化量身定制。该库专门用于处理 Pandas 数据后处理和创建信息丰富的统计图形。

### 3.3 用于三维绘图的 Mayavi

Matplotlib 提供了三维绘图功能。然而，其三维绘图功能有些有限。在处理大型三维绘图（如蛋白质分子）时，您可能会在 Matplotlib 中遇到明显的速度减慢。为了有效地可视化三维对象，我们应该考虑专门为三维绘图设计的替代工具。

要在 Python 中自定义三维可视化，流行的工具包包括 Mayavi [6]、PyVista [7]、VisPy [8] 和 Scikit-image [9]。在这些工具包中，Mayavi 特别适合于可视化科学数据。它提供了接近 Matplotlib 的 `pylab` 模块的使用体验。如果您已经熟悉 Matplotlib，过渡到 Mayavi 进行三维可视化并不困难。

Mayavi 的安装过程比典型的 Python 包更复杂。Mayavi 依赖于 Python QT 库。根据官方安装说明，可以执行以下命令来安装 Mayavi 和 PyQt5：

```
$ pip install mayavi PyQt5
```

但是，此命令仅安装 QT 库的 Python 包装器。要启用完整的可视化功能，需要单独安装依赖库，包括可视化工具包（VTK）和 GUI（图形用户界面）库 QtCore、QtGui、QtSvg 和 QtWidgets。这些库可以使用操作系统提供的包管理器方便地安装。例如，在 Ubuntu 发行版上，您可以使用以下命令：

```
$ sudo apt install -y libqt5core5a libqt5gui5 libqt5svg5 libqt5widgets5 vtk9
```

如果您运行的是 Conda 环境，则应通过 Conda 包安装 Mayavi、PyQt5 和依赖的 QT 库。

要在 IPython 或 Jupyter Notebooks 中使用 Mayavi，可能需要额外的配置步骤 [10]。在 IPython shell 中，您可以使用 IPython 魔法命令 `%gui qt` 将 GUI 后端更改为 QT。要在 Jupyter Notebook 中使用 Mayavi，可能需要安装最新版本的 `node.js`，以及以下用于 Jupyter Notebook 的 IPython 扩展。

```
$ jupyter-labextension enable widgetsnbextension
$ jupyter-labextension enable ipyevents
```

要验证 Mayavi 的安装，我们可以运行库提供的内置测试：

### 3.5 Mayavi 3D可视化

`mayavi.mlab`可以渲染多种3D图形，包括曲面、等值线、点、线、条形图和矢量场。让我们首先使用`mlab.surf`函数来考察一个简单的曲面可视化。`mlab.surf`函数旨在以地毯图的形式可视化二维数组的值，其中z轴上的每个值对应于二维平面上的一个数据点。下面的脚本说明了数据准备和3D图像绘制的步骤。输出结果如图3.5所示。

```python
from mayavi import mlab
x, y = np.mgrid[-10:10:100j, -10:10:100j]    # (1)
r = np.sqrt(x**2 + y**2)
z = np.sin(r)/r

mlab.clf() # clear the current figure
mlab.surf(x, y, z, warp_scale='auto')
mlab.show()
```

`np.mgrid`函数在Mayavi 3D可视化中经常使用。它可以创建密集的多维网格。例如，第(1)行的语句生成了一个均匀的100 × 100的二维点网格。这些点可以直接应用于Mayavi函数。`np.mgrid`使用索引语法（`[]`）和切片来指定均匀网格。切片`start:stop:step`定义了起点和终点。`step`参数可以是实数，表示点之间的间距；也可以是虚数，表示起点和终点之间的间隔数。对于实数`step`，切片的工作方式类似于`np.arange(start, stop, step)`。对于虚数`step`，它等价于`np.linspace(start, stop, step.imag)`。

使用Mayavi可视化复杂的分子性质也是可行的，例如电子密度分布和静电势表面。让我们考察一个用Pandas `DataFrame`表示的分子，其中'Q'表示每个原子的有效电荷：

```python
mole = pd.DataFrame({
    'symbol': ['O', 'H', 'H'],
    'x': [0.5009, 1.4049, -0.0934],
    'y': [2.7238, 2.4390, 1.9786],
    'z': [0.8464, 0.6938, 0.7321],
    'Q': [-0.64, 0.32, 0.32],
})
```

我们可以从`mlab.points3d`和`mlab.plot3d`函数开始，来绘制分子中的原子和化学键。下面的脚本生成了如图3.6所示的分子视图：

```python
R = (1, 0, 0)
G = (0, 1, 0)
B = (0, 0, 1)
W = (1, 1, 1)
K = (0, 0, 0)

color_map = pd.Series({
    'H': (.8, .8, .8),
    'C': (.6, .6, .6),
    'N': B,
    'O': R,
})

covalent_radius = pd.Series({
    'H': 0.31,
    'C': 0.73,
    'N': 0.71,
    'O': 0.66,
})

def plot_mole(mole):
    geom = mole.loc[:,'x':'z']
    for symbol, xyz in geom.groupby(mole.symbol):
        x, y, z = xyz.to_numpy().T
        mlab.points3d(x, y, z, scale_factor=covalent_radius[symbol],
                      resolution=30, color=color_map[symbol])
    # Bonds between atoms
    geom = mole.loc[:,'x':'z'].to_numpy()
    radii = covalent_radius[mole.symbol].to_numpy()
    dist = np.linalg.norm(geom[:,None] - geom, axis=2)
    conn = dist < radii[:,None] + radii
    for i, j in np.argwhere(conn):
        if i < j:
            xyz = geom[[i,j]]
            mlab.plot3d(xyz[:,0], xyz[:,1], xyz[:,2], tube_radius=0.06)

plot_mole(mole)
```

在这个绘图脚本中，我们使用了以下技术：

- `mlab.points3d`函数用于绘制球体作为原子。该函数可以处理多个点的坐标，并将它们作为一个对象进行渲染。
- 我们使用不同的颜色和半径来区分不同类型的原子。与Matplotlib提供各种预定义颜色方案不同，Mayavi中没有颜色名称别名。颜色由一个三元组指定，每个元素代表RGB颜色通道的比例。
- 我们使用`mlab.plot3d`来绘制原子之间的化学键。为了确定共价键，我们考虑原子之间的距离，并将其与它们相应的共价半径之和进行比较。

让我们继续可视化分子中静电势的等值线。准确评估静电势需要第16章开发的程序。为简单起见，我们采用了一个简化模型来表示三维空间中的静电势。在这个模型中，原子的有效电荷被近似为一个高斯分布，该分布随着与原子中心距离$s$的增加而衰减：

$$\rho(s) = QN(\zeta)e^{-(s/\zeta)^2}.$$

$Q$是有效电荷，$N(\zeta)$是高斯分布$e^{-(s/\zeta)^2}$的归一化因子。参数$\zeta$控制高斯分布的展宽，我们用共价半径来表征它。我们可以通过计算积分来推导高斯分布电荷的静电势$V(r)$：

$$V(r) = \int \frac{\rho(s)}{|\mathbf{s} - \mathbf{r}|} ds^2 \sin(\phi) d\phi d\theta = \frac{Q}{r} \text{erf}(\frac{r}{\zeta}). \quad (3.2)$$

通过对分子中所有原子的贡献求和，我们可以推导出一个Python函数来计算指定网格上的电势。

```python
def eval_potential(mole, grids):
    assert grids.shape[0] == 3 # the x, y, z components
    xyz = mole.loc[:, 'x':'z'].to_numpy()
    r = np.linalg.norm(grids.reshape(3, -1) - xyz[:, :, None], axis=1)
    radii = covalent_radius[mole.symbol].to_numpy()
    v = np.einsum('q, qv->v', mole.Q, erf(r / radii[:, None])) / r
    return v.reshape(grids.shape[1:])
```

然后我们使用`mlab.contour3d`函数来可视化静电势的等值线。该函数需要在空间中使用三维网格对势进行采样。我们将分子放置在一个$4 \times 4 \times 4$盒子的中心，并调用`np.mgrid`函数在该盒子内生成均匀的网格。这种均匀采样方案对于`mlab.contour3d`函数生成平滑的等值线至关重要。网格被传递给`eval_potential`函数以评估势值。确保输出形状与网格形状匹配非常重要。此外，采样网格的坐标和势值都应构建为三维数组。默认情况下，`mlab.contour3d`函数生成五个等值面。要控制绘制哪些面，我们可以向`contour`关键字参数提供一个值列表来选择面。静电势的等值线如图3.7所示。

```python
def view_contour(mole, fn, contours=5, resolution=(80, 80, 80)):
    mlab.figure(1, bgcolor=W, fgcolor=K, size=(500, 500))
    mlab.clf()
    plot_mole(mole)

    xyz = mole.loc[:, 'x':'z'].to_numpy()
    xyz_center = xyz.mean(axis=0)

    # Create mesh in cubic
    box_size = abs(xyz - xyz_center).max() * 2 + 4.
    nx, ny, nz = resolution
    xmin, ymin, zmin = xyz_center - box_size/2
    xmax, ymax, zmax = xyz_center + box_size/2
    grids = np.array(np.mgrid[xmin:xmax:complex(0, nx),
                              ymin:ymax:complex(0, ny),
                              zmin:zmax:complex(0, nz)])
    v = fn(mole, grids)
    mlab.contour3d(grids[0], grids[1], grids[2], v,
                   contours=contours, transparent=True)

    mlab.view(75, 0, 7)
    mlab.show()

view_contour(mole, eval_potential)
view_contour(mole, eval_potential, [-.1, .1])
```

Mayavi支持在给定表面上可视化势值。这个可视化任务可以使用`mlab.mesh`函数来实现。与`mlab.surf`仅限于平面上的二维网格不同，`mlab.mesh`允许我们使用三维空间中的二维网格来表示表面。该网格上的每个点由其x、y和z笛卡尔坐标定义。例如，这里我们创建一个以分子几何中心为中心的球面。球的半径设置为略大于中心到最远原子的距离。

我们使用`np.mgrid`来生成球面极角和方位角的均匀网格。然后将这些网格转换为笛卡尔坐标。这些网格上的势值及其坐标被输入到`mlab.mesh`函数中。

```python
def view_sph_surface(mole, fn, contours=5):
    mlab.figure(1, bgcolor=W, fgcolor=K, size=(500, 500))
    mlab.clf() # Clear figure
    plot_mole(mole)

    xyz = mole.loc[:, 'x':'z'].to_numpy()
    xyz_center = xyz.mean(axis=0)
```

## 创建球面
radii = covalent_radius[mole.symbol].to_numpy()
r = (np.linalg.norm(xyz - xyz_center, axis=1) + radii).max()
phi, theta = np.mgrid[0:np.pi:80j, 0:2*np.pi:80j]
x = r * np.sin(phi) * np.cos(theta)
y = r * np.sin(phi) * np.sin(theta)
z = r * np.cos(phi)
# 笛卡尔坐标系下的表面网格。
grids = np.array([x,y,z]) + xyz_center[:,None,None]

v = fn(mole, grids)
surface = mlab.mesh(grids[0], grids[1], grids[2],
                    scalars=v, transparent=True)

mlab.scalarbar(surface, orientation='vertical', label_fmt='%.2f',
               nb_labels=5)

mlab.view(75, 0, 7)
mlab.show()

view_sph_surface(mole, eval_potential)

![](img/74e895dd743e9154cc4757af34beb267_146_0.png)

**图 3.8**
球面和圆柱面上的静电势强度。

作为另一个例子，我们为圆柱体表面构建一个二维网格。这个二维网格由三部分组成：底板、侧壁和顶板。对于两个板，我们根据径向距离和方位角生成网格。对于侧壁，网格是通过考虑方位角和高度来创建的。网格坐标在下面的代码中展示。

# 134 第 3 章 可视化

```
nx, ny = resolution
r, z = 1.1, 0.7
h, theta = np.mgrid[-z:z:complex(0, nx), 0:2*np.pi:complex(0, ny)]
u, theta = np.mgrid[0:r:complex(0, nx), 0:2*np.pi:complex(0, ny)]
grids = np.concatenate([
    # 顶板
    [u * np.cos(theta), u * np.sin(theta), np.full((nx, ny), -z)],
    # 侧壁
    [r * np.cos(theta), r * np.sin(theta), h],
    # 底板
    [u * np.cos(theta), u * np.sin(theta), np.full((nx, ny), z)],
], axis=1) + xyz_center[:,None,None]
```

球面和圆柱面及其上的势能值显示在图 3.8 中。这些可视化可以提供诸如另一个分子可能从哪个方向接近当前分子等信息。

对于三维空间中的一般曲面，创建二维曲面网格可能是一项困难的任务。在这种情况下，我们可能不得不利用三角网格来定义曲面，然后调用 `mlab.triangular_mesh` 函数来渲染曲面。为三维对象生成合适三角网格的过程超出了本书的范围。我们在此不作详细讨论。

从这些例子中，你可能会注意到 Mayavi 和 matplotlib 之间不同的编码风格。Matplotlib 将绘图过程映射到面向对象的任务，其中使用各种实例来管理绘图中的不同元素。我们可以通过创建和组合这些实例来完成绘图任务。要修改绘图的外观，我们只需访问实例并调整它们的属性。`mlab` 模块并非完全面向对象。它在一个默认的画布上工作，可视化元素被添加到该画布上。可视化选项在全局命名空间中配置。最后，`mlab` 调用底层的可视化引擎来执行渲染。它的用法更具命令式风格，类似于 Matplotlib 库的旧版 `pylab` 接口。

在 Mayavi 文档提供的画廊中，你可能会发现一些使用 `mlab.pipeline` 函数创建可视化元素的例子。Mayavi 中的管道（pipeline）指的是一系列协同工作以产生三维可视化的数据处理和可视化组件 [11]。一个管道通常由以下组件组成：

- *数据源*，加载原始数据，并存储和验证原始数据。
- *数据过滤器*，对原始数据执行平滑、塑形和筛选等操作。
- *模块*，提供特定的可视化模型，如曲面图、体绘制、等值面等。
- *场景*，是可视化被渲染的舞台。

在如图 3.9 所示的交互窗口中，管道组件以层次树结构显示。要修改可视化效果，我们可以检查每个组件的属性，并在交互窗口中调整它们的配置。

![](img/74e895dd743e9154cc4757af34beb267_148_0.png)

**图 3.9**
Mayavi 场景的布局和管道。

`mlab` 的三维绘图函数，如 `mlab.plot3d`、`mlab.surf`、`mlab.mesh` 和 `mlab.contour3d`，是包含了特定可视化任务所有必要中间组件的管道类。当你需要更详细地自定义可视化效果时，`mlab.pipeline` 函数提供了定制或调整管道组件的能力。

### 3.4 量子化学可视化

在化学系统领域，有几种专门的分子可视化工具。给定一个分子结构文件，如 XYZ、PDB（蛋白质数据库）、MOL（分子设计有限公司）或 SDF（结构数据文件），许多工具（如 PyMOL、Avogadro、py3Dmol）都可以方便地用于可视化分子的三维结构。当涉及到量子化学领域时，可视化的焦点转移到了分子内的电子，包括它们的轨道、密度和其他量子化学结果。遗憾的是，没有专门用于三维可视化量子化学结果的 Python 库。一个可行的选择是 Mayavi 库。然而，Mayavi 中的功能相对基础，可能需要大量的配置和编码工作才能达到令人满意的显示效果。

可视化量子化学结果更实用的方法是将它们保存为专门的文件格式，如 Molden 和 Cube。然后，量子化学可视化软件，如 VMD 或 Jmol，可以读取这些文件以生成三维显示。因此，这种方法的关键步骤是生成 Molden 或 Cube 文件。在这种情况下，Jinja 模板技术对于高效生成 Molden 和 Cube 文件非常有用。

#### 3.4.1 Jinja 模板

Jinja 模板过程可以在两个主要步骤中进行：

1. 使用 `jinja2.Template` 函数加载模板。Jinja 提供了各种模板加载器，用于从文件导入模板。作为简单的替代方案，我们可以利用 Python 的 `open` 函数与 `jinja2.Template` 函数一起加载模板文件。
2. 使用关键字参数调用 `.render()` 方法来渲染模板。

```
In [1]: import jinja2
        tpl = jinja2.Template('template_string {{ key }}')
        tpl.render(key=value)
Out[1]:
'template_string value'
```

接下来，让我们研究一下 Jinja 模板的语法 [12]。模板字符串中可以使用多种语法。然而，在我们用于 Molden 和 Cube 格式的用例中，我们只需要基本的语法。

### 表达式

表达式用 `{{ }}` 符号表示。在模板渲染过程中，这些表达式中的变量会被提供给模板的 Python 对象替换。这些表达式可以是基本的 Python 变量，如数字、字符串、列表和字典，也可以是需要在运行时求值的更复杂的表达式。这类复杂表达式的例子包括数学表达式、访问对象的属性、调用函数以及使用单行 if-else 语句。

### 控制语句

控制语句用 `{% %}` 符号表示。Jinja 支持几种常见的控制语句，如 if-else、for 循环、赋值等。if-else 语句可用于处理缺失值。例如，

```
In [2]: jinja2.Template('''\n        {% if key %}{{ key }}{% endif %}
        {% if absent %}{{ absent }}{% endif %}''').render(key='a')
Out[2]:
'a\n'
```

赋值语句，由 `set` 指示，允许我们定义临时变量。这些变量可以在 Jinja 表达式中作为常规变量使用。例如，

```
In [3]: jinja2.Template('''\n        {% set x, y, z = item.split() %}
        {{ z }} {{ y }} {{ x }}''').render(items='a b c')
Out[3]:
'\nc b a'
```

### 空白控制

空白控制与表达式或控制语句集成在一起，例如 `(%-, -%)`、`({-, and -})`。这些模板标签中的减号用于消除由控制语句引入的前导和尾随空白以及空行。例如，

```
In [4]: jinja2.Template('''\n        {% set x, y, z = item.split() %}
        {{- z }} {{ y }} {{ x }}''').render(items='a b c')
Out[4]:
'c b a'
```

#### 3.4.2 Molden 格式

Molden 格式是一种用于存储量子化学信息的标准文件格式。这包括分子几何结构、基组、电子轨道等。Molden 格式的一个常见应用是分子轨道的可视化。通过适当的配置，Molden 格式可用于可视化自定义轨道。

Molden 格式的结构有很好的文档记录，可以参考在线文档 https://www.theochem.ru.nl/molden/molden_format.html。下面，我们将使用 Jinja 模板来演示 Molden 格式的结构。

Molden 格式包含一系列*节*，用方括号表示，如 `[Molden Format]`、`[Atoms]`、`[GTO]` 等。这些节将 Molden 文件组织成不同的部分。

```
molden_tpl = jinja2.Template('''\n[Molden Format]
Comment lines
[Atoms] ({{ unit or 'Ang' }})
{%- for element, atom_number, x, y, z in atoms %}
{{ element }} {{ loop.index }} {{ atom_number }} {{ x }} {{ y }} {{ z }}
{%- endfor %}
```

#### 3.4.3 Cube 格式

Cube 格式起源于 Gaussian 计算化学软件。它已成为存储体积量子化学数据的事实标准。它非常适合在三维网格中详细表示分子轨道、电子密度和势能面。

Cube 格式的结构在 Gaussian 手册中有简要描述。更详细的解释可以在一些在线文档 [15,16] 中找到。尽管是一种基于文本的格式，Cube 格式必须遵循严格的、预定义的数据表示格式。Cube 文件必须包括体积区域的原点、体素信息、分子中的原子以及体积数据的详细信息。对于原子和体素的信息，整数必须格式化为 `5d`，浮点数必须格式化为 `12.6f`。存储体积数据时，数字格式化为 `13.5E`，每行六个数字。

以下 Jinja 模板演示了 Cube 格式的结构。

```python
cube_tpl = jinja2.Template('''\nComment line 1
Comment line 2
{{ '%5d' % len(atoms) }} {{ '%12.6f' % origin[0] }} {{ '%12.6f' % origin[1] }} {{ '%12.6f' % origin[2] }}
{%- set vx = voxel[0] %}
{%- set vy = voxel[1] %}
{%- set vz = voxel[2] %}
{{ '%5d' % n_voxels[0] }} {{ '%12.6f' % vx[0] }} {{ '%12.6f' % vx[1] }} {{ '%12.6f' % vx[2] }}
{{ '%5d' % n_voxels[1] }} {{ '%12.6f' % vy[0] }} {{ '%12.6f' % vy[1] }} {{ '%12.6f' % vy[2] }}
{{ '%5d' % n_voxels[2] }} {{ '%12.6f' % vz[0] }} {{ '%12.6f' % vz[1] }} {{ '%12.6f' % vz[2] }}
{%- set charge = 0 %}
{% for atom_number, x, y, z in atoms -%}
{{ '%5d' % atom_number }} {{ '%12.6f' % charge }} {{ '%12.6f' % x }} {{ '%12.6f' % y }} {{ '%12.6f' % z }}
{% endfor -%}
{% for data in volumetric_data -%}
{{ data }}
{% endfor -%}
''')
```

```python
def render_cube(elements, coordinates, voxel, origin, data):
    atom_numbers = [element_Z_from_sym(ele) for ele in elements]
    x, y, z = coordinates.T
    atoms = list(zip(atom_numbers, x, y, z))
    n_voxels = data.shape
    formatted_data = []
    for ix in range(n_voxels[0]):
        for iy in range(n_voxels[1]):
            for iz in range(0, n_voxels[2], 6):
                # In each line, writes up to 6 floats in the 13.5E format
                formatted_data.append(
                    ' '.join(f'{v:13.5E}' for v in data[ix,iy,iz:iz+6]))
    return cube_tpl.render(
        atoms=atoms, len=len,
        n_voxels=n_voxels, voxel=voxel, origin=origin,
        volumetric_data=formatted_data)
```

要可视化电子性质，可以创建一个网格，计算其在网格上的值，并使用此模板渲染 Cube 文件。

例如，我们可以创建一个 Cube 文件来可视化一个 *p* 型原子轨道。体素网格是一个 0.3 × 0.3 × 0.3 玻尔的立方体体积。在 *x*、*y* 和 *z* 轴上各分配了 60 个体素。为简单起见，我们使用了量子化学程序 PySCF [17,18] 来评估这些网格上 *p* 轨道的值。请注意对分子几何结构应用的单位转换。Cube 文件中的所有距离数据必须以玻尔为单位。²

```python
# NOTE: all units are in Bohr
boundary = [[-9., 9.],
           [-9., 9.],
           [-9., 9.]]
mesh = [60, 60, 60]
mgrids = np.mgrid[[slice(r[0], r[1], m*1j)
                    for r, m in zip(boundary, mesh)]]
grids = mgrids.reshape(3, -1).T
origin = mgrids[:,0,0,0]
voxel = np.array([mgrids[:,1,0,0] - origin,
                   mgrids[:,0,1,0] - origin,
                   mgrids[:,0,0,1] - origin])

# AO values on given grids
basis = 'sto-3g'
mol = pyscf.M(atom=list(mole.to_numpy()), basis=basis, verbose=0)
ao = mol.eval_gto('GTOval', grids)
ao_2pz = ao[:,4].reshape(mesh)

elements = mole.symbol
coordinates = mole.loc[:,'x':'z'].to_numpy() / 0.529177249
with open('demo.cub', 'w') as f:
    f.write(render_cube(elements, coordinates, voxel, origin, ao_2pz))
```

² Gaussian 软件包允许通过将某些参数设置为负值来使用埃作为单位。然而，这很容易导致错误，强烈不建议使用。

# 142 第 3 章 可视化

### 总结

在本章中，我们探讨了用于科学数据可视化的二维和三维可视化技术，包括使用 Matplotlib 进行二维可视化和使用 Mayavi 进行三维可视化。为了可视化量子化学数据，我们转向外部软件，并利用 Molden 和 Cube 文件进行数据交换。我们讨论了使用 Jinja 模板技术生成 Molden 和 Cube 文件。

我们的讨论仅限于数据可视化的技术方面。除了可视化技术之外，更大的挑战在于创建信息丰富的可视化效果，以有效传达数据背后的故事。关于这个主题，Claus O. Wilke 的著作 *Fundamentals of Data Visualization* [19] 是一个极好的资源。

### 参考文献

- [1] J. VanderPlas, Python Data Science Handbook: Essential Tools for Working with Data, O'Reilly Media, Inc., Sebastopol, CA, 2016.
- [2] J. Hunter, D. Dale, E. Firing, M. Droettboom, the Matplotlib development team, Matplotlib examples - list of named colors, https://matplotlib.org/stable/gallery/color/named_colors.html, 2024.

### 参考文献

[3] J. Hunter, D. Dale, E. Firing, M. Droettboom, Matplotlib开发团队, Matplotlib用户指南 - 指定颜色, https://matplotlib.org/stable/users/explain/colors/colors.html, 2024.

[4] J. Hunter, D. Dale, E. Firing, M. Droettboom, Matplotlib开发团队, Matplotlib示例 - 颜色演示, https://matplotlib.org/stable/gallery/color/color_demo.html, 2024.

[5] M.L. Waskom, seaborn: 统计数据可视化, The Journal of Open Source Software 6 (60) (2021) 3021, https://doi.org/10.21105/joss.03021.

[6] P. Ramachandran, G. Varoquaux, Mayavi: 科学数据的3D可视化, Computing in Science & Engineering 13 (2) (2011) 40–51, https://doi.org/10.1109/MCSE.2011.35.

[7] C.B. Sullivan, A. Kaszynski, PyVista: 通过可视化工具包（VTK）的简化接口进行3D绘图和网格分析, The Journal of Open Source Software 4 (37) (2019) 1450, https://doi.org/10.21105/joss.01450.

[8] Vispy开发者, Vispy: Python中的交互式科学可视化, https://vispy.org/, 2024.

[9] S. van der Walt, J.L. Schönberger, J. Nunez-Iglesias, F. Boulogne, J.D. Warner, N. Yager, E. Gouillart, T. Yu, scikit-image贡献者, scikit-image: Python中的图像处理, PeerJ 2 (2014) e453, https://doi.org/10.7717/peerj.453.

[10] Enthought, Mayavi在Jupyter上, https://github.com/enthought/mayavi/blob/master/examples/mayavi/mayavi_jupyter.ipynb, 2024.

[11] Enthought, Mayavi文档 - 填充Mayavi管道的对象, https://docs.enthought.com/mayavi/mayavi/mayavi_objects.html, 2024.

[12] Pallets, Jinja2文档 - 模板设计者文档, https://jinja.palletsprojects.com/en/latest/templates/, 2024.

[13] K.L. Schuchardt, B.T. Didier, T. Elsthen, L. Sun, V. Gurumoorthi, J. Chase, J. Li, T.L. Windus, 基组交换：一个面向计算科学的社区数据库, Journal of Chemical Information and Modeling 47 (3) (2007) 1045–1052, https://doi.org/10.1021/ci600510j, PMID: 17428029.

[14] B.P. Pritchard, D. Altarawy, B. Didier, T.D. Gibson, T.L. Windus, 新基组交换：一个面向分子科学界的开放、最新的资源, Journal of Chemical Information and Modeling 59 (11) (2019) 4814–4820, https://doi.org/10.1021/acs.jcim.9b00725, PMID: 31600445.

[15] P. Bourke, 高斯立方体文件, https://paulbourke.net/dataformats/cube/, 2024.

[16] B. Skinn, 高斯立方体文件格式, https://h5cube-spec.readthedocs.io/en/latest/cubeformat.html, 2024.

[17] PySCF开发者, 使用Python进行量子化学, https://pyscf.org/, 2024.

[18] Q. Sun, X. Zhang, S. Banerjee, P. Bao, M. Barbry, N.S. Blunt, N.A. Bogdanov, G.H. Booth, J. Chen, Z.-H. Cui, J.J. Eriksen, Y. Gao, S. Guo, J. Hermann, M.R. Hermes, K. Koh, P. Koval, S. Lehtola, Z. Li, J. Liu, N. Mardirossian, J.D. McClain, M. Motta, B. Mussard, H.Q. Pham, A. Pulkin, W. Purwanto, P.J. Robinson, E. Ronca, E.R. Sayfutyarova, M. Scheurer, H.F. Schurkus, J.E.T. Smith, C. Sun, S.-N. Sun, S. Upadhyay, L.K. Wagner, X. Wang, A. White, J.D. Whitfield, M.J. Williamson, S. Wouters, J. Yang, J.M. Yu, T. Zhu, T.C. Berkelbach, S. Sharma, A.Y. Sokolov, G.K.-L. Chan, PySCF程序包的最新进展, Journal of Chemical Physics 153 (2) (2020) 024109, https://doi.org/10.1063/5.0006074, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/5.0006074/16722275/024109_1_online.pdf.

[19] C. Wilke, 数据可视化基础, https://clauswilke.com/dataviz/, 2024.

## 第4章 科学计算工具

科学计算是一个广泛的领域，不同领域会使用各种工具。即使使用相同的工具，其应用和侧重点在不同领域也可能大相径庭。我们不打算讨论通用科学计算工具（如SciPy）的基础知识。科学计算工具的基础知识在各种文献中已有充分阐述，例如Robert Johansson所著的《*Numerical Python - Scientific Computing and Data Science Applications with NumPy, SciPy and Matplotlib*》一书。

在本章中，我们将探讨专用于量子化学程序和应用的科学计算工具，涵盖以下主题：

- 线性代数工具。
- 稀疏矩阵工具，因为量子化学中的哈密顿量本质上是大型稀疏矩阵。
- 张量收缩。这是多体方法中最常用的工具，它对量子化学应用的性能有重大影响。
- 傅里叶变换。在处理涉及周期性边界条件的问题时，傅里叶变换是一种必要的计算工具。

计算性能始终是科学计算中的一个关键考量。在评估这些工具时，我们将从性能的多个角度进行考量，包括：

- 影响其效率的因素有哪些？
- 如何正确使用它们以最大化性能？
- 如果有多个选项，应该选择哪一个？

### 4.1 线性代数

当科学计算应用中需要线性代数运算时，可以考虑使用`numpy.linalg`和`scipy.linalg`模块。这两个模块之间有什么区别？我们应该在何时选择其中一个而非另一个？我们将在本节中探讨这些问题。

`numpy.linalg`模块提供基本的线性代数运算，包括线性方程组求解器（`solve`、`lstsq`）、矩阵分解（`qr`、`cholesky`、`eig`、`eigh`、`svd`）、矩阵求逆（`inv`、`pinv`）、矩阵行列式函数（`det`）、矩阵或向量范数（`norm`）、矩阵条件数（`cond`）、方阵的整数次幂（`matrix_power`）等。SciPy的线性代数模块`scipy.linalg`包含了`numpy.linalg`的大部分功能。此外，它还提供了额外的功能和改进的性能优化。

在开发科学计算程序时，`numpy.linalg`可以作为实现基本功能的起点。如果需要更好的性能和高级功能，我们可以将`numpy.linalg`函数替换为`scipy.linalg`中对应的函数。

`scipy.linalg`的增强涉及以下类别：

- *额外的线性方程组求解器。* 与NumPy仅为所有类型的矩阵提供一个通用求解器`np.linalg.solve`不同，`scipy.linalg`允许我们根据矩阵的特性选择不同的求解器，从而提高性能或数值稳定性。例如，`scipy.linalg`提供`cho_solve()`用于使用Cholesky分解求解线性方程，`lu_solve`求解器使用LU分解，`solve_triangular()`专用于三角矩阵，`solve_sylvester()`用于求解方程 $AX + XB = Q$，`solve_banded()`用于非方阵。这些定制的求解器以`solve_`为前缀，易于识别。
- *额外的矩阵分解函数。* 例如，`lu()`用于LU分解，`rq()`用于 $A = RQ$ 分解，`hessenberg()`用于Hessenberg分解，`schur()`用于Schur分解。某些分解函数可以利用矩阵的特殊性质，例如`cholesky_banded()`用于带状矩阵的Cholesky分解，`eig_banded()`用于带状矩阵的特征值分解，`eigh_tridiagonal()`用于实对称三对角矩阵的特征值问题。
- *矩阵的数学函数*，例如`expm()`、`logm()`、`sqrtm()`、`cosm()`、`sinm()`、`tanm()`。
- *特殊矩阵和更多数组构造器*，例如`block_diag()`用于创建分块对角矩阵，`companion()`用于创建伴随矩阵，`dft()`用于创建离散傅里叶变换（DFT）矩阵，定义为 $A_{mn} = \exp(-\frac{2i\pi mn}{N})$。
- *BLAS和LAPACK库的底层接口。* 可以访问和利用BLAS和LAPACK函数，例如`dsyrk()`和`dsyev()`，并使用NumPy数组。这些接口可通过`scipy.linalg.blas`和`scipy.linalg.lapack`模块使用。

在每个类别中，我们只列出了一些代表性的函数。有关每个类别的完整函数列表，请参阅SciPy文档[1]。

对于`numpy.linalg`中可用的函数，SciPy继承了它们的API并引入了额外的参数以提供额外的功能。这些额外的参数主要与内存管理策略有关。例如，出现在大多数函数中的`overwrite_a`选项允许覆盖输入矩阵以减少内存占用。此外，还有一些旨在提升性能的参数。例如，`check_finite` 选项允许跳过对输入矩阵的值验证检查。除了这些常见参数外，下面我们简要总结 SciPy 对 `numpy.linalg` 函数所做的其他专门改进：

- 对于线性方程 $Ax = b$，`scipy.linalg.solve` 函数引入了一个 `assume_a` 选项，用于指定矩阵是对称的、厄米特的还是正定的。根据矩阵类型，将调用不同的 LAPACK 例程。
- SciPy 中的 `qr` 函数提供了一个 `pivoting=True` 选项，以激活带列主元的 QR 分解 [2]。此选项允许库使用数值上更稳定的例程来处理病态矩阵。请注意，`qr` 的默认模式在 SciPy 和 NumPy 之间有所不同。在 SciPy 中，Q 矩阵是一个扩展维度的方阵，而在 NumPy 中，Q 是一个列数缩减的矩阵。
- SciPy 的 `cholesky` 函数默认执行上三角 Cholesky 分解。为了使其与 NumPy 中的行为一致，应指定关键字参数 `lower=False`。
- SciPy 中的 `eigh` 函数可以求解广义特征值问题，包括

$$Av = \lambda Bv,$$
$$ABv = \lambda v, \text{ 或}$$
$$BAv = \lambda v.$$

此外，它还提供了 `subset_by_value` 和 `subset_by_index` 选项，以仅计算选定的特征值子集。
- 对于一般矩阵的特征值问题，SciPy 中的 `eig` 函数可以计算左特征向量和右特征向量，而 NumPy 版本仅计算右特征向量。此外，SciPy 版本支持广义特征值问题 $Av = \lambda Bv$。

### 4.2 稀疏矩阵

稀疏矩阵，即以零元素为主的矩阵，在量子化学程序和许多科学计算应用中很常见。为了减少稀疏矩阵的内存使用，可以只存储非零值及其位置的必要信息。然而，稀疏矩阵的不连续存储使其比稠密矩阵更难处理。

与稀疏矩阵相关的主要挑战是存储格式和操作它们所需的操作。为了应对这些挑战，`scipy.sparse` 模块提供了一套全面的功能来管理稀疏矩阵。关于线性代数算法，`numpy.linalg` 和 `scipy.linalg` 是为稠密矩阵设计的。它们不适用于稀疏矩阵。稀疏矩阵上的线性代数操作可以使用 `scipy.sparse.linalg` 中的函数来执行。

#### 4.2.1 存储格式

SciPy 支持多种存储稀疏矩阵的格式，每种格式都有其适用的场景。像 CSR、CSC 和 BSR 这样的格式针对高效访问矩阵元素和执行矩阵-向量操作进行了优化。其他格式则更适合构建矩阵。

- CSR（压缩稀疏行）格式存储每行非零元素的索引。此格式使用一个 NumPy 数组（可通过 `.data` 属性访问）存储非零元素，另一个数组（与 `.indices` 属性关联）存储索引，第三个数组（通过 `.indptr` 属性）存储索引的行指针。具体来说，第 `i` 行的列索引存储在 `indices[indptr[i]:indptr[i+1]]` 中，它们对应的值存储在 `data[indptr[i]:indptr[i+1]]` 中。此格式便于按行访问元素，并且对于矩阵-向量乘法效率很高。然而，向矩阵中插入新元素效率极低。每次添加新元素时，索引和数据数组都会被重建，通常通过 COO 格式作为中间格式。
- CSC（压缩稀疏列）格式类似于 CSR，但设计用于按列存储。
- BSR（块稀疏行）格式类似于 CSR，但它容纳的是数组块而不是标量变量。此格式对数组块施加了几个约束：BSR 存储中的所有数组块具有相同的块大小。数组的每个维度的大小都应该是块大小的倍数。这些约束限制了 BSR 的适用性。然而，当稀疏矩阵与此格式兼容时，BSR 被认为在算术运算和矩阵-向量乘法方面比其他格式更高效。
- COO（坐标）格式将每个非零元素的行索引、列索引和值分别存储在列表中。此格式不支持使用数组索引语法（例如 `a[i,j]`）直接访问矩阵元素。在 `scipy.sparse` 中，此格式通常用作稀疏存储格式之间转换的中间格式。
- DOK（键字典）格式将非零元素存储在字典中，使用 `(row, column)` 元组作为键。此格式类似于 COO 格式，但它支持访问单个矩阵元素。如果我们需要增量构建稀疏矩阵，此格式是一个合适的选择。
- LIL（列表的列表）格式为每行分别存储数据和列索引。此格式与 CSR 格式密切相关。LIL 和 CSR 格式之间的转换是高效的。LIL 格式支持访问单个元素。当向稀疏矩阵插入新元素时，只需更新相关行的数据和索引列表。
- DIA（对角）格式存储对角线元素及其距主对角线的偏移量。它不支持访问或修改单个元素。此格式不适合表示一般的稀疏矩阵。它主要用于专门的场景，例如存储带状矩阵。

`scipy.sparse` 为每种存储格式提供了专用的类，所有类都继承自 `scipy.sparse.spmatrix` 类。每种格式都可以通过其类进行实例化，使用 `scipy.sparse.(format)_array` 或 `scipy.sparse.(format)_matrix`，其中占位符 `(format)` 可以替换为上述任何格式。例如，要实例化一个 CSR 矩阵，我们可以从稠密矩阵构建它，

```
scipy.sparse.csr_array(np.eye(4))
```

或者从另一个稀疏矩阵构建，

```
scipy.sparse.csr_array(scipy.sparse.eye(4, format='coo'))
```

给定一个数据列表及其行和列索引，我们可以如下创建稀疏矩阵：

```
row_indices = np.arange(4)
col_indices = np.arange(4)
scipy.sparse.csr_array(np.ones(4), (row_indices, col_indices))
```

或者，通过直接指定 CSR 的 `indices` 和 `indptr` 以及数据数组，我们可以直接创建 CSR 稀疏数组：

```
data = np.ones(4)
indices = np.array([0,1,2,3])
indptr = np.array([0,1,2,3,4])
scipy.sparse.csr_array((data, indices, indptr), shape=(4, 4))
```

不同存储格式之间的转换可以通过两种方法完成。一种是使用每个稀疏矩阵类的 `.to(format)()` 方法。另一种是类实例化函数 `(format)_array` 或 `(format)_matrix`，如前所述。例如，下面的代码片段演示了从 COO 格式到其他格式的转换。

```
a_coo = scipy.sparse.coo_array(np.eye(4))
# 转换为稠密的 numpy 数组
a_coo.toarray()
# 转换为 CSC 格式
a_coo.tocsc()
# 转换为 BSR 格式
a_coo.tobsr(blocksize=(2,2))
```

## 表 4.1 两种稀疏矩阵之间转换所需的中间格式

符号“-”表示一种格式可以直接转换为另一种格式，无需中间格式。

| 从 | 到 | CSR | CSC | BSR | COO | DOK | LIL | DIA | ndarray |
|---|---|---|---|---|---|---|---|---|---|
| CSR | | - | - | - | COO | - | COO | - |
| CSC | | - | CSR | - | COO | CSR | COO | - |
| BSR | | - | CSR | - | COO | CSR | COO | COO |
| COO | | - | - | CSR | - | CSR | - | - |
| DOK | | COO | COO | CSR | - | CSR | COO | COO |
| LIL | | - | CSR | CSR | CSR | COO | COO | - |
| DIA | | COO | - | CSR | - | COO | CSR | COO |

一些转换可以直接执行，而另一些可能依赖于中间格式。这是选择稀疏格式时需要考虑的一个重要因素，因为格式转换可能会隐式引入开销。表 4.1 总结了稀疏矩阵格式之间转换所需的中间存储格式。需要中间格式意味着在内存使用和计算工作量方面的额外开销。然而，应该注意的是，直接转换的能力并不一定意味着快速的转换性能。它只是表明没有因生成中间格式而产生的额外开销。某些转换，特别是 CSR、CSC、BSR 和 COO 格式之间的转换，比其他转换快得多。

稀疏矩阵的 API 与 NumPy 数组的 API 类似。这允许我们使用类似的代码来操作稀疏矩阵和 NumPy 数组。NumPy 数组中的 `dtype`、`shape` 和 `ndim` 等属性描述了数组的结构。这些属性也存在于稀疏矩阵中。然而，稀疏矩阵的 `.size` 属性存在一个显著差异。此属性表示非零元素的数量，对应于 `.nnz` 属性，而不是矩阵中元素的总数。这是稠密数组和稀疏矩阵在属性约定上的一个关键区别。

用于操作 NumPy 数组的几个属性和方法也适用于稀疏矩阵，例如 `.T`、`.real`、`.imag`、`.reshape()`、`.diagonal()` 和 `.dot()` 等。它们的用法与在稠密数组中类似。请注意，某些方法可能会隐式执行格式转换，这可能导致额外的计算成本。此外，这可能导致输出以不同的格式提供。例如，在 CSR 矩阵上调用 `reshape` 方法将产生一个 COO 矩阵。如果你需要以 CSR 格式处理矩阵，你可能必须将输出转换回 CSR 矩阵以确保兼容性和性能。

在用于矩阵-向量或矩阵-矩阵运算的 `.dot()` 方法中，CSR、CSC、BSR 和 COO 格式都有高效的实现。其中，CSR 和 BSR 格式的 `dot` 操作比其他两种更高效。

其他格式在执行实际的`dot`操作之前会被转换为CSR格式。这种格式转换有时会影响性能。如果`.dot()`方法需要多次执行，为避免重复的格式转换，建议手动转换一次为CSR格式。

稀疏数组需要一些额外的属性来有效管理其非零元素。这些额外属性的名称和含义可以在每个`{format}_array`类的文档字符串中找到。利用这些属性，我们可以高效地遍历稀疏数组的非零元素。例如，COO数组的非零元素可以通过其`.data`、`.row`和`.col`属性访问：

```
a = scipy.sparse.coo_array(np.eye(3))
for row, col, value in zip(a.row, a.col, a.data):
    print(f'({row}, {col}): {value}')
```

CSR的非零元素可以通过属性`.indptr`、`.indices`和`.data`访问：

```
for row in range(csr_matrix.shape[0]):
    for ptr in range(csr_matrix.indptr[row], csr_matrix.indptr[row+1]):
        col = csr_matrix.indices[ptr]
        value = csr_matrix.data[ptr]
        print(f'({row}, {col}): {value}')
```

对于CSC，可以应用类似的代码：

```
for col in range(csc_matrix.shape[1]):
    for ptr in range(csc_matrix.indptr[col], csc_matrix.indptr[col + 1]):
        row = csc_matrix.indices[ptr]
        value = csc_matrix.data[ptr]
        print(f'({row}, {col}): {value}')
```

LIL的非零元素由属性`.rows`和`.data`管理，可以访问：

```
for row in range(lil_matrix.shape[0]):
    for col, value in zip(lil_matrix.rows[row], lil_matrix.data[row]):
        print(f'({row}, {col}): {value}')
```

对于DOK，遍历非零元素类似于遍历字典：

```
for (row, col), value in dok_matrix.items():
    print(f'({row}, {col}): {value}')
```

#### 4.2.2 稀疏矩阵的线性代数

稀疏矩阵的一个主要用途是对大型矩阵执行线性代数运算，这些运算使用稠密矩阵表示是不切实际或低效的。线性代数模块`scipy.linalg`不适合稀疏矩阵，因为它专为稠密矩阵设计。这里可以使用`scipy.sparse.linalg`模块中的线性代数函数。然而，`scipy.sparse.linalg`提供的功能不如`scipy.linalg`丰富。在`scipy.sparse.linalg`中，我们可以找到基本的线性代数函数，包括：

- 线性方程求解器，例如`spsolve`和`gmres`（广义最小残差）函数。
- 特征值函数，例如用于一般特征值问题的`eigs`和`eigsh`，以及用于奇异值分解（SVD）的`svds`。
- 矩阵分解函数`splu`，用于计算稀疏方阵的LU分解。
- 一些基本的矩阵运算，包括用于矩阵指数运算的`expm`、用于矩阵求逆的`inv`以及用于计算矩阵范数的`norm`。

`scipy.sparse.linalg`函数的基本用法非常直观。我们不会在此详细说明它们的用法，因为SciPy官方文档已经提供了很好的参考[3,4]。

使用`scipy.sparse.linalg`函数时，我们不能像对待稠密矩阵那样完全将它们视为黑箱。理解这些函数使用的算法及其局限性对于解决涉及稀疏矩阵的线性代数问题非常有帮助。

特征值函数`eigsh`采用迭代方法（Arnoldi迭代）来计算特征值。鉴于稀疏矩阵的应用通常涉及大型矩阵，计算完整的特征值谱（如稠密矩阵那样）通常是不切实际且不必要的。迭代方法可以仅针对特征值和特征向量的子集进行计算。为了计算量子系统的基态，我们可以将参数配置为`which='SA'`以获取最低特征值。另一个选择是`lobpcg`函数（局部最优块预条件共轭梯度），它允许我们指定预条件器以加速基态特征值问题的收敛。确定量子系统基态的另一个选择是Davidson对角化算法，我们将在第14章中探讨。

对于线性方程，`scipy.sparse.linalg`提供了多种求解器。这些求解器可分为直接求解器和迭代求解器。例如，`spsolve`函数是直接求解器，而`gmres`是迭代求解器。除了`gmres`，`scipy.sparse.linalg`模块中还有几种迭代求解器，包括仅适用于对称正定矩阵的`cg`（共轭梯度）、`bicg`（双共轭梯度）、`minres`（最小残差）和`qmr`（拟最小残差）。对于非方阵，可以使用`lsqr`求解器在最小二乘意义下迭代求解线性方程。

直接求解器（如`spsolve`）在求解方程$Ax = b$之前必须对稀疏矩阵$A$进行分解。这个分解过程代价相当高。然而，直接求解器可以精确计算解，并保证精度。此外，当$b$数组包含多个向量时，直接求解器可以以非常小的额外计算成本高效地求解多个$b$向量。

另一方面，迭代求解器（如`gmres`）使用矩阵-向量乘积$Ax$来构造Krylov子空间。然后，线性方程被转换并表示在这个子空间中，并在其中求解。当求解一个或少数几个$b$向量时，这种方法特别高效。然而，作为一种迭代方法，它可能会遇到收敛性和精度问题。

稀疏矩阵线性代数函数的一个重要考虑因素是它们的内存消耗。尽管输入矩阵是稀疏的，但线性代数运算的输出不一定保持这种稀疏性。例如，稀疏矩阵的逆通常会产生稠密矩阵（即使`inv`函数的输出以稀疏矩阵格式存储）。因此，`inv`函数破坏了稀疏性，应尽可能避免使用。同样，`splu`分解也会破坏稀疏性，因为LU分解的输出通常是稠密数组。请注意，直接线性方程求解器`spsolve`需要矩阵的LU分解，而LU中间结果会消耗大量内存。因此，`spolve`不适合较大的稀疏矩阵，因为它可能会耗尽可用内存。

#### 4.2.3 线性算子

在某些情况下，以稀疏格式存储矩阵可能是不切实际甚至不可能的。通常，这些矩阵是通过它们与另一个向量的乘积来定义的。量子化学中的全组态相互作用（FCI）问题（如第14章所讨论的）就是一个典型例子。

我们可以利用`scipy.sparse.linalg.LinearOperator`类来表示通过矩阵-向量乘积定义的稀疏矩阵。事实上，`scipy.sparse.linalg`模块中的所有迭代方法都依赖于`LinearOperator`类提供的`matvec`接口，无论底层矩阵是稠密的、稀疏的还是线性算子。

为了演示`LinearOperator`类的用法，让我们考虑一个简单的例子：一维谐振子的哈密顿量：

$$\hat{H} = -\frac{1}{2m} \frac{d^2}{dx^2} + \frac{k}{2}x^2, \quad (4.1)$$

其中$m$表示粒子质量，$k$是力常数。为了求解定态薛定谔方程

$$\hat{H}\psi = E\psi, \quad (4.2)$$

我们在间距为$a$的一维网格上对哈密顿量和波函数进行离散化。动能项可以使用有限差分公式计算（采用开放边界条件）：

$$\frac{d^2}{dx^2}\psi(x_n) \approx \frac{1}{a^2}(\psi(x_{n-1}) - 2\psi(x_n) + \psi(x_{n+1})).$$ (4.3)

利用此公式，可以轻松推导出计算乘积 $H\psi$ 的 `matvec` 函数。随后，我们使用 `LinearOperator` 类来注册该 `matvec` 函数，从而生成一个与 `scipy.sparse.linalg` 函数兼容的对象。接着，可以利用迭代稀疏矩阵特征值求解器来计算量子系统的能量和相应的状态。

```python
def harmonic_oscillator(m, k, ngrids, box_size):
    '''H = 1/2m p^2 + 1/2 k x^2'''
    x = np.linspace(-box_size, box_size, ngrids)
    dx = x[1] - x[0]
    def matvec(psi):
        d2 = psi * -2
        d2[:-1] += psi[1:]
        d2[1:] += psi[:-1]
        return -1/(2*m*dx**2) * d2 + k/2 * x**2 * psi

    return scipy.sparse.linalg.LinearOperator((ngrids, ngrids), matvec=matvec)

if __name__ == '__main__':
    m = 0.5
    k = 0.5
    ngrids = 1000
    box_size = 10.
    A = harmonic_oscillator(m, k, ngrids, box_size)
    e, psi = scipy.sparse.linalg.eigsh(A, which='SM')
    print(e)
```

### 4.3 张量缩并

许多科学计算任务涉及对多个张量乘积的特定索引进行求和。这些任务通常可以转化为张量缩并操作。例如，要计算一组向量的协方差矩阵

$$cov(X_i, X_j) = \frac{1}{n-1}\sum_{k=1}^n (X_{ik} - \bar{X}_i)(X_{jk} - \bar{X}_j),$$ (4.4)

我们可以用 for 循环实现一个程序：

```python
def cov(x):
    m, n = x.shape
    c = np.zeros((m, m))
    for i, xi in enumerate(x):
        for j, xj in enumerate(x):
            c[i,j] = np.dot(xi - xi.mean(), xj - xj.mean()) / (n - 1)
    return c
```

或者，使用张量缩并代码实现相同的功能：

```python
def cov(x):
    m, n = x.shape
    dx = x - x.mean(axis=1)[:,None]
    return np.einsum('ik,jk->ij', dx, dx) / (n - 1)
```

在这个例子中，我们使用了 NumPy 的 `np.einsum` 函数来执行张量缩并。在 `np.einsum` 中，输入操作数和输出张量的索引由字母标记。缩并模式由这些字母组成的字符串描述。在这个描述字符串中，输入和输出由符号 '->' 分隔。出现在输入中但未出现在输出中的重复字母表示对这些索引求和，遵循爱因斯坦求和约定。当有多个输入操作数时，它们的索引由逗号符号分隔。

为什么我们在科学计算问题中更倾向于使用张量缩并？除了代码可读性的优势外，张量缩并提供了卓越的性能，因为它们可以利用专门为张量缩并操作优化的库。协方差矩阵计算就是一个例子。`einsum` 版本比使用 for 循环的版本快一个数量级。

请注意，`np.einsum` 的默认实现并非针对性能进行优化。例如，在执行矩阵乘法时

```python
c = np.einsum('ij,jk->ik', a, b)
```

`np.einsum` 比 `np.dot` 函数慢得多。后者通过利用底层 BLAS 库提供的矩阵乘法例程来实现更快的性能。

通过指定关键字参数 `optimize=True` 可以提高 `np.einsum` 的性能。使用此选项时，`einsum` 利用 `tensordot` 函数，将 `einsum` 模式转换为矩阵乘法。此外，当涉及多个张量时，此选项还能搜索最有效的缩并路径。例如，考虑下面的张量缩并，其中数组 `a` 和数组 `b` 的形状均为 $(n, n)$，数组 `c$ 是一个 $(n, \frac{n}{2})$ 形状的数组。

```python
d = np.einsum('ij,jk,kl->il', a, b, c)
```

`np.einsum` 默认在单个操作中执行三张量缩并，其复杂度为 $O(n^4)$。这无疑是不利的。如果我们把缩并过程分解为

```python
d = np.einsum('ik,kl->il',
             np.einsum('ij,jk->ik', a, b), c)
```

这两步张量缩并将需要 $2n^3 + n^3$ 次浮点运算。如果改变缩并顺序为

```python
d = np.einsum('ij,jl->il', a,
             np.einsum('jk,kl->jl', b, c))
```

总浮点运算次数变为 $n^3 + n^3$。显然，交换后的缩并顺序更高效。当启用 `optimize=True` 选项时，缩并顺序由 `np.einsum_path` 函数优化。`np.einsum_path` 可以分析张量缩并中的浮点运算，并建议最小化浮点运算次数的最优缩并路径。

是否建议在使用 `np.einsum` 时始终启用 `optimize` 选项？
启用 `optimize` 选项通常可以使 `einsum` 更快。然而，在某些情况下，使用 `optimize` 可能没有好处，甚至可能降低性能。关于这个问题，我们可以考虑三个因素：

-   `einsum` 模式是否可以转换为矩阵乘法形式。当 `einsum` 模式可以映射到矩阵乘法时，`optimize` 选项是有益的。只有当任何重复索引恰好出现两次时，这种转换才可能。如果无法转换为矩阵乘法，为 `np.einsum` 设置 `optimize=True` 将只是调用标准的 `np.einsum` 实现，因此性能不会提高。值得注意的是，在这些情况下，简单的 NumPy 广播有时可能比 `np.einsum` 更快。例如：

```python
In [1]: a = np.random.rand(100, 100, 100)
       b = np.random.rand(100, 100, 100)

In [2]: %time c = np.einsum('kij,ijp->ijkp', a, b)
CPU times: user 175 ms, sys: 128 ms, total: 303 ms
Wall time: 302 ms

In [3]: %time c = np.einsum('kij,ijp->ijkp', a, b, optimize=True)
CPU times: user 175 ms, sys: 113 ms, total: 288 ms
Wall time: 287 ms

In [4]: %time c = a.transpose(1,2,0)[...,None] * b[:,None,:,:]
CPU times: user 101 ms, sys: 133 ms, total: 234 ms
Wall time: 233 ms
```

-   问题规模。通常，`np.einsum_path` 可能会引入大约 100 毫秒的开销。当问题规模相对较小时，这个开销就不能再被忽略。另一方面，对于大型张量缩并问题，确定操作是受 CPU 限制还是内存限制至关重要（这些概念的详细内容将在第 9 章探讨）。当张量缩并是内存受限问题时，即使它可以转换为矩阵乘法，不使用 `optimize=True` 的原始 `np.einsum` 也可能实现更好的效率。例如，

```python
In [5]: a = np.random.rand(100, 100)
       b = np.random.rand(100, 100)

In [6]: %time c=np.einsum('ij,kl->ijkl', a, b)
CPU times: user 104 ms, sys: 125 ms, total: 229 ms
Wall time: 228 ms

In [7]: %time c=np.einsum('ij,kl->ijkl', a, b, optimize=True)
CPU times: user 132 ms, sys: 100 ms, total: 232 ms
Wall time: 231 ms
```

-   生成中间结果的开销。为了将 `einsum` 模式映射到矩阵乘法，`tensordot` 会执行一系列张量转置和重塑操作。如第 2 章所述，这些转置-重塑操作可能导致创建 NumPy 数组的副本。当涉及大型张量时，创建张量副本可能会引入显著的开销，这有时会主导计算成本。例如，

```python
In [8]: a = np.random.rand(500, 500, 500)
       b = np.random.rand(500, 3, 500)

In [9]: %time c=np.einsum('jki,ipj->kp', a, b)
CPU times: user 529 ms, sys: 0 ns, total: 529 ms
Wall time: 528 ms

In [10]: %time c=np.einsum('jki,ipj->kp', a, b, optimize=True)
CPU times: user 969 ms, sys: 115 ms, total: 1.08 s
Wall time: 1.08 s
```

### 4.4 离散傅里叶变换

傅里叶变换在科学计算的许多领域都有应用。在量子化学应用中，它被用于计算库仑相互作用、评估积分、求解微分方程以及其他数值过程。在

#### 4.4.1 SciPy FFT

`scipy.fft` 模块提供了多种用于计算离散傅里叶变换（DFT）及其逆变换的 FFT 函数，包括：

- 通用的一维 FFT 及其逆函数 `fft` 和 `ifft`。
- 二维和多维 FFT 函数 `fft2`、`fftn` 及其逆函数 `ifft2`、`ifftn`。
- `rfft` 函数。此函数专为实数输入数据设计，可将计算成本大致减半。`irfft` 函数计算 `rfft` 的逆变换，并返回一个实数数组。
- `fftfreq` 和 `rfftfreq` 函数。这些函数可用于生成 DFT 的采样频率。

例如，给定一个样本数据向量，我们可以执行以下 DFT 和逆 DFT 操作：

```
In [1]: x = np.random.rand(10)
        y = scipy.fft.fft(x)
        x = scipy.fft.ifft(y)
        print(y.shape)
Out[1]:
(10,)
```

```
In [2]: x = np.random.rand(10)
        y = scipy.fft.rfft(x)
        x = scipy.fft.irfft(y)
        print(y.shape)
Out[2]:
(6,)

In [3]: print(scipy.fft.rfftfreq(10))
Out[3]:
[0.  0.1 0.2 0.3 0.4 0.5]
```

请注意，`fft` 函数输出一个复数数组，其形状与输入数组相同。相比之下，`rfft` 函数可以利用正负频率之间的对称性，仅计算正频率部分的 DFT。因此，`rfft` 函数的输出大小实际上只有标准 FFT 的一半。

`scipy.fft` 模块的一个重要特性是能够使用多线程并行执行多个向量的 FFT。通过设置参数 `workers`，我们可以分配多个线程来执行 SciPy FFT 函数。

```
x = np.random.rand(2000, 10)
y = scipy.fft.fft(x, workers=4) # 使用 4 个线程
y = scipy.fft.fft(x, workers=-1) # 使用所有可用的 CPU 核心
```

由于并行化是在向量之间而非 FFT 维度内执行的，因此如果没有足够的向量需要变换，使用多个 worker 并不会带来性能提升。

你可能已经注意到，NumPy 库也在 `numpy.fft` 模块中提供了 FFT 的实现。`scipy.fft` 和 `numpy.fft` 的功能几乎相同。然而，一般来说，`scipy.fft` 模块比 `numpy.fft` 更受青睐，原因如下：

- `scipy.fft` 使用 FFTPACK 库 [8]，该库比 NumPy 内置的 FFT 库优化更全面、效率更高。
- `scipy.fft` 允许我们覆盖输入数据（通过关键字参数 `overwrite_x`），这可以减少内存使用和数据传输开销。相比之下，`numpy.fft` 总是为其输出创建一个新的数组。
- `scipy.fft` 可以利用多核 CPU 的并行能力，而 `numpy.fft` 不提供多线程执行。
- 不仅仅是 `rfft`，`scipy.fft.fft` 函数也能识别实数输入数据，并利用变换中的对称性来提升性能。

除了 NumPy 和 SciPy 提供的 FFT 模块外，其他流行的 FFT 库（如 FFTW 和 Intel FFT）也提供了 Python 接口。

#### 4.4.2 Intel FFT

Intel FFT 是一个针对 X86 硬件的高性能库。它利用向量化和多核并行性来提升 FFT 性能。

Intel FFT 是 Intel 数学核心库（MKL）的一个组件。在 Python 程序中，可以通过 Python 包 `mkl_fft` 访问 Intel FFT 函数。请注意，`mkl_fft` 包只是 MKL 库的一个接口，它不包含 MKL 库本身，必须单独安装。在大多数 X86 平台上，可以使用 `pip` 命令在 Python 环境中安装 Intel MKL 核心库和 FFT 封装器。

```
$ pip install mkl_fft mkl mkl-service
```

Intel FFT 库使用起来非常直接。它不需要像 FFTW（见第 4.4.3 节）那样进行复杂的配置，例如创建或缓存计划。此外，内存对齐不是强制性的，尽管对齐内存可以提升性能。`mkl_fft.interfaces.scipy_fft` 模块遵循 `scipy.fft` 和 `numpy.fft` 的 API。下面的代码示例说明了如何使用兼容接口，从 SciPy 和 NumPy 无缝过渡到 `mkl_fft`。

```
y = scipy.fft.rfft(x, workers=4)
y = mkl_fft.interfaces.scipy_fft.rfft(x, workers=4)

y = numpy.fft.rfft(x)
y = mkl_fft.interfaces.numpy_fft.rfft(x)
```

我们可以将 `mkl_fft` 库用作 `scipy.fft` 的直接替代品。例如，可以将 `mkl_fft` 配置为 `scipy.fft` 的后端。

```
In [4]: with scipy.fft.set_backend(mkl_fft.interfaces.scipy_fft):
            y = scipy.fft.fft(x, workers=8)
```

在此上下文中，当调用 `scipy.fft` 模块的函数时，它们实际上执行的是 `mkl_fft` 库中的 FFT 函数。

#### 4.4.3 PyFFTW

PyFFTW [9] 为 FFTW [10] 项目提供了 Python 绑定。FFTW 以其对 FFT 全面而深入的优化而闻名，使其成为最高效的 FFT 库之一。

为了提升 FFT 性能，FFTW 在库中包含了广泛的优化。它使用最高到 13 的素数基数对 FFT 长度进行因式分解。它还为较大的素数引入了多种 $O(n \log(n))$ 算法。同时考虑了针对硬件和特定数据类型的优化。此外，FFTW 为不同类型的变换（如实数到实数、实数到复数、复数到实数变换等）提供了专门的实现。鉴于算法和优化的多样性，选择最优 FFT 方案非常复杂，FFTW 引入了一个自适应的 *规划器*。规划器在用户硬件上评估各种 FFT 算法的性能，以在执行实际变换之前确定最高效的算法。

PyFFTW 包提供了两个主要接口，以简化在 Python 中使用 FFTW：一个标准接口，兼容 `scipy.fft` 和 `numpy.fft` 的 API；以及一个高级接口，提供额外的配置选项以提升性能。

标准接口与 `mkl_fft` 类似，兼容 SciPy 和 NumPy 的 FFT 模块。PyFFTW 也可以用作 `scipy.fft` 的后端。

```
In [5]: with scipy.fft.set_backend(pyfftw.interfaces.scipy_fft):
            y = scipy.fft.fft(x, workers=8)
```

然而，正如我们将在下一节的性能基准测试中看到的，通过标准接口不太可能获得性能提升。如果你打算在应用程序中使用 PyFFTW，建议使用 PyFFTW 的高级接口，以释放 FFTW 的全部性能潜力。

高级接口为 FFTW 操作提供了更详细的定制，包括：

- *内存对齐*。PyFFTW 在调用底层 FFTW 函数之前确保内存对齐。如果输入数组不符合内存对齐要求（这是一个系统特定的设置），PyFFTW 会分配具有适当对齐的新内存，并将输入数组复制到这个新分配的数组中，从而引入一些开销。为了解决这个问题，建议尽可能为 FFT 数据存储分配具有对齐内存的 NumPy 数组。PyFFTW 提供了 `empty_aligned` 函数来创建具有所需内存对齐的空 NumPy 数组。

```
# 使用对齐内存预分配数组
x = pyfftw.empty_aligned(shape, dtype=np.complex128)
x[:] = np.random.random(shape)
```

或者，你可以使用

```
x = pyfftw.byte_align(x)
```

来确保数组的内存对齐。此语句仅在输入数组中的数据未正确对齐时才创建新数组。

- *配置 FFT 规划器*。PyFFTW 中的默认规划器是 `FFTW_ESTIMATE`，它创建的计划可能不是最优的。最优的 FFTW 运行时计划取决于多种因素，例如问题大小、FFT 长度、数据类型、变换类型、内存对齐和内存访问模式。其他规划器，如 `FFTW_MEASURE` 和 `FFTW_PATIENT` [10,11]，可以引导 FFTW 投入更多精力来识别最快的方法。要配置规划器，我们可以将全局配置更改为：

#### 4.4.4 FFT性能基准测试

到目前为止，我们已经介绍了四种FFT库：`numpy.fft`、`scipy.fft`、PyFFTW和`mkl_fft`。在实际应用中，我们应该使用哪种FFT库？在本节中，我们将通过性能基准测试来探讨这个问题。

对于PyFFTW，基准测试包括其标准接口和高级自定义两种模式。调用标准接口时，FFTW规划器使用的是`FFTW_ESTIMATE`，这是PyFFTW中的默认设置。自定义模式旨在提升FFTW性能，它包含了显式内存对齐和使用`FFTW_MEASURE`规划器。此外，在计时计算之前，每个测试用例都会执行一次以预热规划器缓存。这些配置代表了PyFFTW包在实际应用中最理想的使用场景。

基准测试的一个重点是各种FFT变换类型的效率，包括：使用常规`fft`函数的复数到复数FFT（c2c-fft）、使用`fft`函数处理实数输入数据的实数到复数FFT（r2c-fft）、使用`rfft`的实数到复数FFT（r2c-rfft），以及使用`fft2`的复数到复数二维FFT（c2c-fft2）。

FFT问题规模是影响FFT性能的关键因素。在此，我们考察两种对比鲜明的场景。一种涉及较大的FFT长度，这反映了每个FFT库中$O(n \log(n))$算法的效率。此外，鉴于晶体系统的量子化学计算通常在中等大小的盒子内使用三维FFT网格，每个轴上的FFT长度通常不大。因此，第二组测试用例重点关注FFT长度小于100的场景。该测试主要反映了每个FFT库的内存效率。

科学计算通常使用多核CPU并行执行。多线程并行的效率是另一个需要考虑的因素。因此，我们对每个FFT库在单线程和8线程并行场景下都进行了性能基准测试。多线程基准测试是在小FFT长度的测试上进行的。为了最小化初始化开销的影响，FFT被应用于包含足够多向量（数量从$10^5$到$10^7$不等）的数组。

基准测试在AWS c5a.4xlarge EC2实例上进行。该实例是运行在AWS云上的16核虚拟机，配备主频为3.3 GHz的AMD EPYC CPU和32 GB内存。在这台机器上，我们安装了NumPy v1.24、scipy v1.13、PyFFTW v0.13、`mkl_fft` v1.3（配合MKL 2024.1）。这些库都是通过PyPI提供的预编译wheel包安装的。值得注意的是，PyFFTW v0.13的wheel包不支持SIMD（单指令多数据）向量化。要启用FFTW SIMD级别优化，需要手动编译FFTW和PyFFTW库。然而，可能是由于问题规模和PyFFTW接口的开销，在这些测试中，我们没有观察到手动编译的SIMD-FFTW相对于wheel包封装的FFTW有任何优势。因此，我们已将手动编译的FFTW结果从基准测试结果中排除。

在较大FFT长度端，我们测试了可以分解为小质数基数的FFT长度，以及不能分解的FFT长度。每个FFT库的性能总结在表4.2中。SciPy在多种场景下都是最快的。Intel FFT略慢于`scipy.fft`，但它们的速度通常具有可比性。在涉及大质数的场景中，PyFFTW表现出明显的性能优势。这一优势可归因于其为通用FFT长度提供了广泛的$O(n \log(n))$算法选择。在其他情况下，令人惊讶的是，当FFT长度可被小质数因子整除时，PyFFTW表现出较慢的性能。即使在使用`FFTW_MEASURE`规划器优化并充分预热后，它仍然比`scipy.fft`慢大约两倍。

在小FFT长度的测试中，我们实现了额外的代码来辅助基准测试。

`numpy.fft`缺乏多线程并行能力。为了实现并行执行，我们利用Python的多线程模块在独立的向量上并行执行`numpy.fft`。以下代码示例展示了如何对`numpy.fft.fft`函数进行并行化。其他类型的FFT变换也以类似方式并行化。

```python
import threading

def np_fft(fn, x, nproc=8):
    y = np.empty(x.shape, dtype=np.complex128)
    block = (x.shape[0]+nproc-1) // nproc

    def _fft_priv(i):
        i0, i1 = i * block, (i+1) * block
        y[i0:i1] = np.fft.fft(x[i0:i1])

    threads = []
    for i in range(nproc):
        t = threading.Thread(target=_fft_priv, args=(i,))
        t.start()
        threads.append(t)
    [t.join() for t in threads]
    return y
```

为了确保FFTW的最佳性能，我们实现了以下`fftw_warmup`函数。它们在调用PyFFTW函数之前执行，以初始化FFT计划。

```python
import pyfftw
pyfftw.config.PLANNER_EFFORT = 'FFTW_MEASURE'
pyfftw.interfaces.cache.enable()

def fftw_warmup(x, nproc=8):
    x = pyfftw.byte_align(x)
    fftw_obj = pyfftw.builders.fft(x, threads=nproc)
    fftw_obj()
    return fftw_obj
```

此外，基于DFT方程（4.5）和（4.6），我们使用矩阵乘法实现了朴素的DFT函数。矩阵乘法由NumPy [12]的OpenBLAS后端提供支持。`fft`、`rfft`和`fft2`的朴素DFT实现如下所示。

```python
def naive_fft(x):
    n = x.shape[-1]
    m = np.exp(-2j*np.pi*np.arange(n)[:,None] * np.fft.fftfreq(n))
    return x.dot(m)

def naive_rfft(x):
    assert x.dtype.kind != 'c'
    n = x.shape[-1]
    m = np.exp(-2j*np.pi/n*np.arange(n)[:,None] * np.fft.rfftfreq(n))
    return x.dot(m.T)

def naive_fft2(x):
    n1, n2 = x.shape[-2:]
    m1 = np.exp(-2j*np.pi/n*np.arange(n1)[:,None] * np.fft.fftfreq(n1))
    m2 = np.exp(-2j*np.pi/n*np.arange(n2)[:,None] * np.fft.fftfreq(n2))
    x1 = m1.T.dot(x.reshape(-1,n2).T)
    y = m2.T.dot(x1.reshape(-1,n1).T)
    return y.reshape(n1, n2, -1).transpose(2,0,1)
```

在基准测试中，朴素DFT的计算时间与FFT长度$N$完美地按$N^2$比例缩放。这作为我们衡量其他FFT库所达到性能的基准。性能基准测试结果总结在图4.1和图4.2中。多线程并行化的效率显示在图4.3中。

我们可以观察到，相对于朴素DFT的加速比在这些FFT库之间差异显著。某些FFT长度的性能明显比相邻数据点差。这些FFT长度主要对应于质数。FFT库通常对这些中等大小的质数没有特殊优化。在这些数据点上，FFT库甚至比朴素DFT更慢。

对于非质数的FFT长度，`numpy.fft`和`scipy.fft`都显示出相对于朴素DFT的显著性能提升。值得注意的是，`numpy.fft`在几个测试中优于`scipy.fft`，特别是在r2c-FFT情况下。当启用多线程时，`scipy.fft`在c2c-fft、r2c-rfft和c2c-fft2任务中比`numpy.fft`更快，这得益于其更好的内置并行实现。

`numpy.fft`的性能优势主要归因于与数据类型转换和数据移动相关的开销减少。NumPy FFT代码在执行类型转换和数据复制时比SciPy FFT函数稍微高效一些，这导致其在某些测试中性能优于SciPy。默认情况下，NumPy和Scipy提供的FFT函数不会修改输入数据。这导致这些FFT库中由于额外的数据复制步骤而产生显著的开销。如果启用`overwrite_x`关键字

### 表4.2 大FFT长度下标准一维fft的性能基准测试。性能以毫秒为单位衡量。

| FFT长度 | NumPy | SciPy | PyFFTW标准 | PyFFTW自定义 | Intel FFT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 129591 = 3^2 7^1 11^2 17^1 | 7.4 | 4.6 | 11.7 | 9.5 | 7.6 |
| 156816 = 2^4 3^4 11^2 | 6.5 | 5.6 | 10.3 | 4.8 | 3.9 |
| 199584 = 2^5 3^4 7^1 11^1 | 10.1 | 6.4 | 8.5 | 14.6 | 6.3 |
| 243432 = 2^3 3^3 7^2 23^1 | 14.2 | 8.7 | 14.9 | 19.2 | 6.2 |
| 425799 = 3^2 11^1 17^1 23^1 | 23.6 | 11.2 | 31.2 | 31.6 | 29.5 |
| 494802 = 2^1 3^3 7^2 11^1 17^1 | 29.5 | 18.6 | 85.6 | 31.3 | 14.5 |
| 94763 = 193 · 491 | 22.5 | 15.1 | 13.0 | 11.7 | 17.9 |
| 133141 = 211 · 631 | 30.0 | 23.9 | 15.4 | 16.2 | 30.9 |
| 225851 = 71 · 3181 | 48.3 | 43.6 | 25.7 | 22.7 | 29.5 |
| 359573 = 103 · 3491 | 81.3 | 73.8 | 47.9 | 44.1 | 72.6 |
| 相对于NumPy的平均加速比 | | 0.71 | 1.15 | 0.93 | 0.77 |

## 第166页 第4章 科学计算工具

![](img/74e895dd743e9154cc4757af34beb267_178_0.png)

![](img/74e895dd743e9154cc4757af34beb267_178_1.png)

![](img/74e895dd743e9154cc4757af34beb267_178_2.png)

![](img/74e895dd743e9154cc4757af34beb267_178_3.png)

**图 4.1**
不同变换类型下，各FFT库在单线程时的性能对比。

对于`scipy.fft`函数，其性能可以得到显著提升，超越`numpy.fft`。
有趣的是，NumPy的r2c-fft性能表现突出，在许多测试中比`scipy.fft`快30%或更多。如前所述，`scipy.fft`包含处理r2c-fft的特殊代码，该代码利用了实值FFT的对称性。那么，为什么这种优化反而会导致性能下降呢？
对于小规模的FFT问题，这种对称性对计算成本的影响微乎其微。为了利用这种对称性，`scipy.fft`引入了复杂的数据移动操作。这些数据移动操作的开销接近甚至超过了FFT本身的计算成本。更糟糕的是，SciPy r2c-fft中的数据移动操作并未并行处理，这在多线程计算中进一步放大了开销。作为证据，在图4.3中，我们可以发现SciPy r2c-fft的多线程加速比异常低。
随着FFT长度的增加，SciPy r2c-fft中的特殊优化变得更加有效。在处理较大的FFT时，SciPy在单线程执行中可以优于NumPy，尽管此处的结果并未显示这一点。然而，当启用多线程时，SciPy r2c-fft仍然可能比NumPy中的慢，即使FFT长度接近500。

![](img/74e895dd743e9154cc4757af34beb267_179_0.png)

**图 4.2** 不同变换类型下，各FFT库在八线程时的性能对比。

总体而言，Intel `mkl_fft`库在这些FFT库中性能最佳。它在c2c-fft和r2c-rfft测试中表现尤为突出。在这些FFT类型中，无论是在单线程还是多线程模式下运行，`mkl_fft`都比其他FFT库快约50%。然而，`mkl_fft`在c2c-fft2中表现较弱。在单线程模式下，`mkl_fft`在c2c-fft2上的性能与其他FFT库相当。当启用多线程时，`mkl_fft`明显落后，甚至比朴素的DFT还慢。

PyFFTW在这些测试中表现最差。当使用默认的`FFTW_ESTIMATE`规划器时，其性能落后于朴素的DFT，并且明显慢于`numpy.fft`和`scipy.fft`。只有在采用`FFTW_MEASURE`规划器、显式对齐数据并预热规划器之后，PyFFTW的性能才接近`scipy.fft`。通过这些设置，PyFFTW在单线程c2c-fft2测试中表现出良好的性能。然而，在多线程c2c-fft2测试中，PyFFTW再次落后于其他库。性能问题的一个原因可以归咎于数据移动开销。在调用底层FFTW函数之前，PyFFTW包装器总是执行数据对齐，导致额外的数据移动。对于这些测试中考虑的小规模FFT问题，这种数据移动开销是影响PyFFTW性能的关键因素。

## 第168页 第4章 科学计算工具

![](img/74e895dd743e9154cc4757af34beb267_180_0.png)

**图 4.3**
FFT库的多线程效率。

在多线程并行的背景下，`scipy.fft`和`mkl_fft`都表现出良好的并行效率。在8线程并行下，它们实现了超过50%的效率，在大多数场景下带来超过4倍的加速。此外，令人惊讶的是，使用Python标准`threading`对`numpy.fft`进行并行化也显示出显著的效率。特别是对于r2c-fft，其并行效率超过了任何其他FFT库。在r2c-fft任务中，必须在调用`fft`函数之前将实数数组转换为复数数组。对于`numpy.fft`，这种类型转换是跨多个线程执行的。然而，在其他FFT库中，类型转换步骤并未并行化，这成为并行效率的主要瓶颈。

PyFFTW通常表现出较差的并行效率。无论是否使用高级接口，多线程PyFFTW相比单线程执行仅带来极小的性能提升。在大多数测试中，8线程并行化的加速比甚至不超过2。可以预见，随着更多CPU核心用于并行计算，PyFFTW可能会表现出更差的并行效率。因此，我们可能考虑使用Python内置的`threading`模块，而不是依赖PyFFTW内置的线程并行。

基于此基准测试，我们在表4.3中总结了每个FFT库的优势场景和不利场景。

**表 4.3** 各FFT库的优势场景和不利场景。

| | 优势场景 | 不利场景 |
|---|---|---|
| 朴素DFT | • 小素数FFT长度 | • 所有其他场景 |
| numpy.fft | • 小FFT长度的单线程r2c-fft<br>• 多线程r2c-fft | |
| scipy.fft | • 大FFT长度的单线程r2c-fft<br>• 多线程c2c-fft, c2c-fft2<br>• 可分解FFT长度的c2c-fft | |
| PyFFTW-standard | | • 所有场景 |
| PyFFTW-custom | • 单线程c2c-fft2 | • 所有多线程FFT |
| mkl_fft | • 除多线程c2c-fft2外的所有场景 | • 多线程c2c-fft2 |

#### 4.4.5 如何选择FFT库？

在程序中应用DFT时，我们应该选择哪个FFT库？如果DFT不是主要的成本来源，那么`scipy.fft`和`numpy.fft`都是足够好的选择。然而，如果目标是在需要密集DFT计算的场景中最大化FFT性能，则应评估各种因素以选择最合适的FFT库。

- *FFT的维度。* 对于一维FFT，`mkl_fft`是首选。对于多维FFT，可以考虑`scipy.fft`或PyFFTW。
- *FFT长度。* 对于小FFT长度，`mkl_fft`是一个合适的选择。当FFT长度足够大时，选择取决于FFT长度的特性。如果FFT长度是随机数，可能涉及大素数，PyFFTW可能更高效。否则，`mkl_fft`和`scipy.fft`更适合大多数场景。当处理相对较小的素数（例如小于50）时，可以使用朴素的DFT。对于中等大小的素数，一维FFT可以选择`mkl_fft`，多维FFT可以选择`scipy.fft`。

如果应用程序允许选择数据样本的大小，为了最大化FFT效率，通常建议选择可以分解为2的幂或小素数乘积的大小。然而，在某些量子化学应用中，通常不可避免地使用素数长度的FFT。例如，为了获得更好的数值精度，我们可能需要使用关于原点对称的DFT频率，这可能导致每个轴上有$2n + 1$个数据样本。这些样本通常是素数。

- *并行性。* 如果计算中可以使用多个CPU核心，`scipy.fft`和`mkl_fft`提供了高效且合适的选择。多线程PyFFTW被发现效率低下，不建议在并行计算环境中使用。对于`numpy.fft`，应使用Python标准库`threading`。
- *输入数组的数据类型。* 如果保证输入是特定的数据类型（实数或复数），则可以相应地应用实数输入的`rfft`和复数输入的`fft`。在这种情况下，`mkl_fft`是最高效的库。另一方面，如果输入数据需要从实数到复数的类型转换，`mkl_fft`和`numpy.fft`在类型转换和数据移动方面的开销相对较低，使其成为合适的选择。这里，大长度的FFT是例外。`scipy.fft`可以根据数据类型智能地选择最优的变换函数，在某些情况下，这可以抵消类型转换的开销。
- *输入数据是否可以被覆盖。* 如果可以接受覆盖输入数据，选项`overwrite_x=True`可以显著提升`fft`函数的性能。然而，此选项不适用于`rfft`函数。与数据移动相关的开销如此之大，以至于可能超过`rfft`提供的成本节省。特别是当与多线程并行结合时，允许覆盖输入数据可以有效提高FFT计算的并行效率。`scipy.fft`和`mkl_fft`库都受益于此选项。
- 硬件、操作系统等等。

这些因素并非孤立存在。它们可以相互作用并影响最终的FFT性能。在实际应用中，建议根据您的具体问题设置进行基准测试，以确定最合适的FFT库。

### 总结

在本章中，我们介绍了用于科学计算任务的数值计算工具。要执行线性代数运算，推荐使用`scipy.linalg`模块。它在许多方面通常比`numpy.linalg`模块更先进。要处理稀疏矩阵，`scipy.sparse`提供了多种存储格式和一套全面的线性代数工具。如果数学方程可以表述为张量收缩，`numpy.einsum`函数是增强可读性和计算效率的强大工具。对于离散傅里叶变换，`scipy.fft` 模块通常已足够使用。通过 `mkl_fft` Python 包可访问的 Intel FFT 是一个可行的替代方案，它可能提供增强的计算性能。

除了数值计算，科学应用还经常涉及非数值计算任务。在下一章中，我们将探讨应对非数值计算挑战的技术。

### 参考文献

- [1] SciPy 社区，Scipy api - 线性代数，https://docs.scipy.org/doc/scipy/reference/linalg.html，2024。
- [2] T.F. Chan，秩揭示 QR 分解，《线性代数及其应用》88–89 (1987) 67–82，https://doi.org/10.1016/0024-3795(87)90103-0，https://www.sciencedirect.com/science/article/pii/0024379587901030。
- [3] SciPy 社区，Scipy api - 稀疏线性代数 (scipy.sparse.linalg)，https://docs.scipy.org/doc/scipy/reference/sparse.linalg.html，2024。
- [4] SciPy 社区，Scipy 用户指南 - 使用 arpack 求解稀疏特征值问题，https://docs.scipy.org/doc/scipy/tutorial/arpack.html，2024。
- [5] J.W. Cooley, J.W. Tukey，一种用于复数傅里叶级数机器计算的算法，《计算数学》19 (90) (1965) 297–301，http://www.jstor.org/stable/2003354。
- [6] C.M. Rader，当数据样本数为素数时的离散傅里叶变换，《IEEE 会刊》56 (6) (1968) 1107–1108，https://doi.org/10.1109/PROC.1968.6477。
- [7] L. Bluestein，一种用于计算离散傅里叶变换的线性滤波方法，《IEEE 音频与电声学汇刊》18 (4) (1970) 451–455，https://doi.org/10.1109/TAU.1970.1162132。
- [8] SciPy 开发团队，Scipy api - 传统离散傅里叶变换 (scipy.fftpack)，https://docs.scipy.org/doc/scipy/reference/fftpack.html，2024。
- [9] H. Gomersall，pyfftw：围绕 fftw 的 Python 封装，天体物理源代码库，记录编号 ascl:2109.009（2021年9月）。
- [10] M. Frigo，一种快速傅里叶变换编译器，《SIGPLAN 公告》34 (5) (1999) 169–180，https://doi.org/10.1145/301631.301661。
- [11] FFTW 开发团队，Fftw 文档 - 规划器标志，https://www.fftw.org/fftw3_doc/Planner-Flags.html，2024。
- [12] NumPy 团队，Numpy 包与加速线性代数库，https://numpy.org/install/#numpy-packages--accelerated-linear-algebra-libraries，2024。

## 第五章 元编程与非数值计算

元编程是指使用程序来读取、生成或转换其他程序的技术。从其名称来看，这项技术似乎是一项引人入胜的技术。元编程不仅引人入胜，而且在科学计算应用中也是一种非常实用的技术。

科学计算应用不仅仅包含数值计算。在本章中，我们将介绍三种超越数值计算的编程技术：

- 代码生成，
- 符号计算，
- 自动微分。

在科学应用中，我们可能需要为复杂的数学方程推导并实现程序。这个过程很容易引入错误。为了减少工作量并最大限度地降低编程错误的风险，一种有效的方法是利用符号计算进行公式推导，并辅以代码生成和自动微分来实现计算程序。

### 5.1 代码生成

在 C/C++ 程序中，元编程通常指在编译阶段使用宏或模板编程等技术进行代码生成和自动代码推导。这些技术被认为是高级特性，常常在 C/C++ 程序中引起混淆。

由于宏和模板的复杂性，Python 在其语言规范中没有采用类似的设计。然而，这并不意味着 Python 中无法进行元编程。事实上，作为一种动态编程语言，Python 可以将代码视为数据并在运行时对其进行操作。这使得应用更灵活、更强大的元编程技术成为可能，例如：

- 在运行时修改函数。
- 以编程方式组合函数。
- 动态生成和注册类。

#### 5.1.1 eval 和 exec

Python 内置函数 `eval` 和 `exec` 可以解析和执行来自字符串的代码。此功能允许我们动态组合代码字符串并在运行时激活它们。

`eval` 和 `exec` 的函数签名相似：

```
eval(expr, globals=None, locals=None)
exec(code, globals=None, locals=None)
```

`eval` 的第一个参数是一个代码表达式。它受到某些限制：

- 它必须是单个表达式。不允许赋值语句。
- 允许列表推导式、字典推导式和其他推导式代码。
- 不允许控制结构，如 if 子句或 for 循环。
- 可以使用 Lambda 表达式来定义函数。但是，不能直接使用 `def` 或 `class` 关键字来定义函数或类。

`exec` 的代码字符串可以是任何 Python 原始代码。我们可以将赋值、创建函数和类的代码放入代码字符串中。使用 `exec` 执行代码字符串与直接在执行点插入该代码具有相同的效果。

`eval` 和 `exec` 在 `globals` 和 `locals` 字典提供的上下文中执行代码字符串。默认情况下，这些字典对应于当前的全局和局部命名空间。此功能允许我们控制代码字符串的执行环境。例如，通过自定义局部环境，我们可以使用 `eval` 函数来模拟 Pandas `DataFrame.eval` 方法的功能，如下方的 `simple_eval` 函数所示。

```
In [1]: def simple_eval(df, expr):
            return eval(expr, {}, {**df})

In [2]: mole = pd.read_csv('water.csv')
        simple_eval(mole, '(x + y + z)/3')
Out[2]:
0    1.357033
1    1.512567
2    0.872433
dtype: float64
```

这里，Pandas `DataFrame` 被视为字典，这是我们在第二章中讨论过的一个特性。

`exec` 和 `eval` 的功能相辅相成。通常，它们用于不同的场景。`eval` 函数允许我们在设计程序配置时融入编程能力。配置中的元素可以设计为 Python 表达式。在解析和解码配置时，可以使用 `eval` 来动态评估这些表达式。另一方面，`exec` 经常用于生成函数和类，然后将它们集成到 Python 程序中以扩展功能。

#### 5.1.2 以编程方式组合代码

如第三章第 3.4.1 节所示的 Jinja 模板技术，以及 f-strings，通常用于组合程序代码。组合的函数可以使用 `exec` 或 `eval` 动态注册到 Python 运行时。此外，字符串操作技术可用于为其他编程语言生成程序代码。在第十二章中，我们将展示一个综合示例，该示例利用 Jinja 模板技术生成 C 代码，以高效计算量子化学解析积分。

#### 5.1.3 在运行时操作类和函数

除了基于字符串的代码生成，我们还可以使用 Python 提供的元编程能力来操作 Python 函数或类。在 Python 代码中使用装饰器是此类元编程技术的一个常见例子。装饰器的语法在许多基础 Python 编程书籍中都有解释，例如《流畅的Python：清晰、简洁、高效的编程》[1]，因此我们在此不再讨论。

对于类，Python 额外提供了 `metaclass` 关键字，它允许动态修改类的功能。

```
class Foo(metaclass=Meta):
    ...
```

通过指定 `metaclass` 关键字，在创建 `Foo` 类时会调用类工厂 `Meta`。`Meta` 类可以访问和修改 `Foo` 类的所有属性和方法，无论它们是公共的还是私有的。然而，`metaclass` 的使用相对较少。对元类感兴趣的读者可以参考《流畅的Python：清晰、简洁、高效的编程》一书以获取更多细节。在这里，我们将研究一种使用 `type` 函数动态生成类的替代方法。

`type` 函数在 Python 中的主要功能是确定对象的数据类型。其效果与访问对象的 `__class__` 属性相同：`object.__class__`。`type` 的第二个功能是动态创建类：

```
new_cls = type(cls_name, (bases,), cls_attrs)
```

这里，`cls_name` 是一个表示类名的字符串，类似于在常规类中访问 `cls.__name__`。`bases` 是一个作为父类的类元组，可以在常规类中通过 `cls.__bases__` 找到。`cls_attrs` 是一个字典，记录了类中属性和方法的映射，这在常规类中可以通过 `cls.__dict__` 访问。例如，

```python
dyn_cls = type(
    'DynamicClass',
    (BaseClass, ClassMixin),
    {'a': 42,
     '__repr__': lambda self: f'DynamicClass({self.a})',
     'inc': lambda self, n=1: self.a + n})
```

这条语句等同于使用以下代码创建一个新类：

```python
class DynamicClass(BaseClass, ClassMixin):
    a = 42

    def __repr__(self):
        return f'DynamicClass({self.a})'

    def inc(self, n=1):
        return self.a + n

dyn_cls = DynamicClass
```

`type` 函数在用于动态创建类时，对于以编程方式生成功能相似的类特别有用。量子化学中的平均场模型就是这样一个例子，我们将在第13章中进行演示。当使用Python类来抽象平均场模型时，类之间的差异通常取决于某些属性或方法的细微特征。通过组合属性和方法，可以使用 `type` 函数动态生成特定平均场模型的新类。

#### 5.1.4 Python AST

Python 抽象语法树（AST）是 Python 程序结构的树形表示。这棵树中的每个节点，如函数、语句、赋值、函数调用等，都对应于程序的一个特定语法元素。例如，代码

```python
def double(x):
    return x * 2
```

的 AST 如图 5.1 所示。在该图中，`FunctionDef` 节点表示函数定义，`Return` 节点表示返回语句。你可以在 Python AST 文档 [2] 中找到可用节点类型的完整列表。

![一个简单的 Python AST。](img/74e895dd743e9154cc4757af34beb267_188_0.png)

**图 5.1**
一个简单的 Python AST。

Python 标准模块 `ast` 提供了一套用于检查和修改 Python 程序 AST 的工具。虽然可以直接使用 `ast` 模块中的 `Node` 类来构建 AST，但更常见的方法是修改现有函数的 AST，然后将修改后的 AST 编译回 Python 代码。`ast.parse` 函数可以解析函数的源代码以生成 AST。`ast.unparse` 函数执行与 `ast.parse()` 相反的操作，从 AST 树生成代码字符串。

分析或修改 AST 需要遍历树的操作。一种简单的方法是使用 `ast.walk` 函数，这是一个通用函数，可以遍历给定节点的所有子节点。然而，如果任务涉及 AST 树中的特定节点或元素，推荐的方法是使用 `ast.NodeVisitor` 类来遍历树，使用 `ast.NodeTransformer` 类进行修改。通过为这两个类定义 `visit_X` 方法，自定义函数将在遇到类型为 `X` 的节点时被调用。这里，`X` 代表 AST 中的任何节点类型，如 `Assign`、`Call`、`Expr`、`Constant` 等。让我们通过一个更实际的例子来探索如何使用 `NodeVisitor` 和 `NodeTransformer` 类。

假设我们想开发一个通过移除不可达代码来优化 Python 程序的函数，该任务可以使用以下算法实现：

1.  分析函数的 AST 以识别变量之间的所有依赖关系。我们可以假设依赖关系是通过赋值语句引入的。
2.  依赖映射形成一个依赖树，其中根节点是函数的返回值。可达变量是那些连接到根节点的叶子节点。
3.  识别映射中所有未连接的元素。这些是未使用的变量。
4.  遍历 AST 并移除任何涉及未使用变量的语句。
5.  使用 `ast.unparse` 和 `exec` 函数将生成的 AST 编译成 Python 代码。

首先，我们使用 `ast.NodeVisitor` 类来搜索与赋值语句相关的依赖映射。为此，我们通过添加一个 `visit_Assign` 方法来子类化 `ast.NodeVisitor`，以检查 `Assign` 节点。为了收集每个 `Assign` 节点内的所有变量，我们调用通用的树遍历函数 `ast.walk()` 并筛选 `ast.Name` 节点，因为变量名由 `ast.Name` 节点表示。依赖关系（从一个字符串到多个字符串的映射）存储在一个字典中。

```python
import itertools, inspect, ast, textwrap

class DepdenciesVisitor(ast.NodeVisitor):
    def __init__(self):
        self.deps = {}
        self.returns = []

    def visit_Assign(self, node):
        args = [x.id for x in ast.walk(node.value)
                if isinstance(x, ast.Name)]
        for t in node.targets:
            if isinstance(t, ast.Name):
                if t.id in self.deps:                    # (1)
                    self.deps[t.id].extend(args)
                else:
                    self.deps[t.id] = args

    def visit_Return(self, node):
        self.returns.extend(
            [x.id for x in ast.walk(node.value) if isinstance(x, ast.Name)
        ])
```

需要注意的是，某些变量可能在函数中被多次赋值，从而导致多次生成依赖映射。为了防止新依赖覆盖现有依赖，我们必须验证依赖是否已存在于依赖树中，如第 (1) 行所示。

依赖也可能来自函数调用、原地操作和异常。为了处理这些场景，可以自定义额外的方法，例如用于原地操作的 `visit_AugAssign`，用于管理函数调用的 `visit_Call`（以防子程序修改输入变量），以及用于 try-exception 语句的 `visit_Assert` 和 `visit_Raise`。处理这些情况并不复杂。为简单起见，我们不会详细探讨每种情况。你可以参考 AST 文档或寻求 GPT 等 AI 编码助手的帮助来生成必要的 `visit_` 代码。

在检查整个 AST 后，所有变量的依赖关系都捕获在字典 `DependenciesVisitor.deps` 中。请注意，某些变量可能间接依赖于其他变量。例如，像 `{'b': 'a', 'c': 'b'}` 这样的映射意味着变量 `c` 依赖于变量 `a`。为了解决这个问题，我们可以追踪依赖链以识别所有间接依赖。在此追踪过程中，我们可能会遇到变量之间的循环依赖。为了打破循环依赖，在追踪过程中，我们不断从依赖字典中移除已访问的项。依赖追踪的过程在以下函数 `flatten_deps` 中实现，该函数根据提供的依赖字典识别所有必要的变量。其输出可用于确定不可达变量。该函数利用了动态规划技术，这将在第9章的9.7.3节中解释。

```python
def flatten_deps(keys, deps):
    if not keys or not deps:
        return []
    # Remove keys from deps to avoid potential circular dependency
    sub_deps = {k: v for k, v in deps.items() if k not in keys}
    flattened = [flatten_deps(deps[k], sub_deps)
                for k in keys if k in deps]
    return set(itertools.chain(keys, *flattened))
```

获得不可达变量列表后，我们子类化 `ast.NodeTransformer` 来修改 AST。在这个类中，我们实现了 `visit_Assign` 方法，以消除涉及不可达变量的赋值语句。如果 `visit_` 方法返回 `None`，则相应的节点将从 AST 中移除。

```python
class RemoveUnreachable(ast.NodeTransformer):
    def __init__(self, to_remove):
        self.to_remove = set(to_remove)

    def visit_Assign(self, node):
        if any(isinstance(t, ast.Name) and t.id in self.to_remove
               for t in node.targets):
            return None  # Remove the node
        return node
```

将所有组件组合在一起，我们可以创建以下函数来优化给定的函数。

def remove_unreachable_statements(fn):
    if callable(fn):
        fn = textwrap.dedent(inspect.getsource(fn))
    orig_code = ast.parse(fn)
    visitor = DepdenciesVisitor()
    visitor.visit(orig_code)
    # 搜索从返回语句可达的变量
    referenced = flatten_deps(visitor.returns, visitor.deps)
    unreachable = set(visitor.deps).difference(referenced)

    filtered = RemoveUnreachable(unreachable).visit(orig_code)
    return ast.unparse(filtered)

请注意，`ast.parse` 函数只能解析函数的代码字符串，而非函数对象本身。为了解决这个问题，我们使用 `inspect.getsource` 函数来获取输入函数的源代码。
Python 标准库 `inspect` 是代码生成任务的强大工具。虽然它不能直接修改或生成代码，但 `inspect` 提供了访问函数源代码、签名、参数注解、局部变量以及许多其他细节的工具。
让我们看看 `remove_unreachable_statements` 函数的运行结果

```
In [1]: def fun1(x, y):
            a = x + 2
            b = a * x
            c = y * 9 - b
            d = f(b)
            b = d
            return b * a
    print(remove_unreachable_statements(fun1))
Out[1]:
def fun1(x, y):
    a = x + 2
    b = a * x
    d = f(b)
    b = d
    return b * a

In [2]: def fun2(x, y):
            a = x + 2
            b = a * x
            a, b = a + b, a - b
            c = f(y)
            d = c
            return a
    print(remove_unreachable_statements(fun2))
Out[2]:
def fun2(x, y):
    a = x + 2
    b = a * x
    a, b = a + b, a - b
    return a
```

基于 `remove_unreachable_statements` 函数，我们可以开发一个装饰器来转换函数对象。这涉及在局部命名空间中使用 `exec` 来编译 `remove_unreachable_statements` 的输出。

```
def optimize(fn):
    '''一个装饰器，可以移除函数中不可达的语句
    remove_unreachable_statements'''
    new_fn = remove_unreachable_statements(fn)
    new_code = ast.parse(new_fn)
    # 从 AST 中移除包含装饰器的行
    new_code.body[0].decorator_list = []

    local_ns = {}
    exec(ast.unparse(new_code), None, local_ns)
    return local_ns[fn.__name__]
```

没有直接的方法将 AST 转换回函数对象。使用 `exec` 来编译 AST 输出是一种常见的做法。此操作会生成一个与输入函数同名的新函数，但该函数注册在局部命名空间中。然而，当 AST 代码在装饰器内被调用时，装饰器本身也会被包含在生成的函数中，这可能导致循环依赖。为了避免这种情况，我们在编译新代码之前清除了函数的 `decorator_list`。

### 5.2 符号计算

符号计算常用于推导公式。Python 包 SymPy [3] 为微分、积分、代数运算、求解方程以及处理复杂函数等任务提供了符号数学支持。

符号是符号计算的核心元素。在 SymPy 中，`sympy.Symbol` 类是表示符号变量的基本数据结构。符号变量由字符串名称标记。符号的命名规则遵循 Python 变量名的规则，可以由字母、数字和下划线组成。除了使用 `sympy.Symbol` 类实例化符号变量外，`sympy.symbols` 函数也常用于一次创建多个符号变量。例如，以下语句都是定义符号变量的有效方法：

```
x, y, z = sympy.symbols('x y z')
x, y, z = sympy.symbols('x,y1,z2_')
x, y, z = sympy.symbols('x y,_z1')
x, y, z = sympy.symbols(['x', 'y', 'z'])
x02, x03, x12, x13, var1, var2 = sympy.symbols('x(0:2)(2:4) y z')
```

调用 `sympy.symbols` 时，不同变量的名称用逗号或空格分隔。为了减少输入工作量，`sympy.symbols` 还支持使用范围语法来生成符号列表。在上面的示例中，`x(0:2)(2:4)` 中的切片 `0:2` 和 `2:4` 被分别展开，从而创建了六个变量。

除了 `Symbol` 类，SymPy 程序中的另一个核心数据结构是符号表达式，由 `sympy.Expr` 类提供。符号表达式由符号、数字以及定义在符号上的数学函数组成。

为了表示符号或表达式的集合，`sympy.Matrix` 类用于表示矩阵，而 `sympy.Array` 类可用于多维数组。`sympy.Matrix` 和 `sympy.Array` 类提供的一些方法，如转置、重塑和索引，与 NumPy 数组的某些操作有些相似。然而，它们中的大多数与 NumPy 中的不同。例如，`sympy.Matrix` 不支持用于逐元素操作的 ufuncs。当对两个矩阵调用 `a * b` 时，它执行标准的矩阵乘法。

```
In [1]: a = sympy.Matrix(sympy.symbols('x(:2)(:3)')).reshape(2,3)
       a.T * a
Out[1]:
Matrix([
[  x00**2 + x10**2, x00*x01 + x10*x11, x00*x02 + x10*x12],
[x00*x01 + x10*x11,   x01**2 + x11**2, x01*x02 + x11*x12],
[x00*x02 + x10*x12, x01*x02 + x11*x12,   x02**2 + x12**2]])
```

符号表达式的 `.subs()` 方法可用于替换、求值、转换或简化符号表达式。它通过根据字典中定义的规则替换符号来工作。例如，以下示例演示了如何使用 `.subs()` 方法根据仿射变换来转换多项式表达式。

```
In [2]: x, y, z = sympy.symbols('x y z')
       P = .5 * x**2 + .5 * y**2
       T = sympy.Matrix([[.7, .1, 0., 0.],
                         [0., .9,-.2, .5],
                         [.3, 0., .8, 0.]])
       xprime, yprime, zprime = T * Matrix([x, y, z, 1])

       Ptransformed = P.subs({x: xprime, y: yprime, z: zprime},
                             simultaneous=True)
       print(Ptransformed.expand())
       print(Ptransformed.subs({x: 1.0, y: 2.0, z: 0.5}))
Out[2]:
0.245*x**2 + 0.07*x*y + 0.41*y**2 - 0.18*y*z + 0.45*y + 0.02*z**2 - 0.1*z + 0.125
2.82500000000000
```

当对坐标轴应用仿射变换时，多项式会相应地进行转换。请注意，替换中的一些符号，如 x、y 和 z，也出现在替换目标中。默认的替换过程会按顺序应用替换规则。这会导致早期替换中的符号在后续步骤中被再次替换。为了避免这种情况，我们使用选项 simultaneous=True，它确保所有替换同时进行。

在符号变量和表达式的基础上，SymPy 提供了一套全面的符号数学功能。虽然详细讨论每个功能超出了本书的范围，但我们将概述 SymPy 的主要功能。读者可以查阅 SymPy 文档以获取有关特定功能的更详细信息。

- *简化和展开表达式。* 此功能由通用的 `sympy.simplify` 函数提供。对于多项式，附加功能包括：
  - `sympy.factor`
  - `sympy.expand`
  - `sympy.collect`（它收集表达式中某一项的公共幂次）。
  此外，SymPy 还为三角运算、指数和对数以及某些特殊函数提供简化和展开功能，包括：
  - `trigsimp`
  - `besselsimp`
  - `gammasimp`
  - `hypersimp`
- *表达式的微分。* 微分通常可以使用 `sympy.diff` 函数和 `sympy.Derivative` 类来执行。对于用矩阵表示的符号表达式，SymPy 也可以计算雅可比矩阵。此功能仅适用于 `Matrix` 对象，并由 `Matrix.jacobian` 方法提供。
- *定积分和不定积分。* 积分由 `sympy.Integral` 类或 `sympy.integrate` 函数支持。不定积分通过以下方式计算

```
sympy.integrate(expr, variables)
```

定积分通过以下方式计算：

```
sympy.integrate(expr, (variable, lower_limit, upper_limit))
```

在指定积分限时，SymPy 中的变量 `sympy.oo` 代表 $\infty$。对于多重积分，可以将多个积分限传递给 `sympy.integrate` 函数。SymPy 还提供常见的积分变换。这些功能可以在 `sympy.integrals` 模块中找到，包括：

- fourier_transform
- hankel_transform
- laplace_transform
- mellin_transform

以及它们对应的逆变换：

- inverse_fourier_transform
- inverse_hankel_transform
- inverse_laplace_transform
- inverse_mellin_transform

- *计算表达式或序列的极限。* 这些功能与 `sympy.limit` 和 `sympy.limit_seq` 函数相关。
- *函数在展开点附近的级数展开。* 此功能由 `sympy.series` 函数提供。
- *求解方程。* 通用函数 `sympy.solve` 适用于求解各种方程，包括多项式方程、超越方程和线性方程。SymPy 还为每种类型的方程提供了专用的求解器。`sympy.solveset` 函数旨在求解不等式或方程的有限集或区间。对于线性方程，`sympy.linsolve` 是以矩阵形式求解它们的专用函数。对于非线性方程，可以使用 `sympy.nonlinsolve` 以矩阵形式求解。此外，`sympy.nsolve` 可用于数值求解非线性方程。
- *常微分方程（ODE）。* 要求解 ODE，需将 `sympy.dsolve` 函数与 `sympy.Eq` 和 `sympy.Function` 类结合使用。例如，微分方程

$xf'(x) = \cos(x)$ (5.1)

可以转换为 SymPy 代码

```
f = sympy.Function('f')
eq = sympy.Eq(x*f(x).diff(x), sympy.cos(x))
sympy.dsolve(eq, f(x))
```

要表示函数的微分，`.diff` 方法和 `sympy.Derivative` 类均可使用。

- *偏微分方程（PDE）。* `sympy.pdsolve` 函数可以作为求解 PDE 的起点。然而，求解 PDE 可能不像求解 ODE 那样直接。通常，需要使用 `sympy.solvers.pde` 模块中的函数，例如 `classify_pde`、`pde_separate`、`pde_separate_add`、`pde_separate_mul`，为 PDE 求解过程提供提示。

- *特定数学领域的功能。* SymPy 包含专门为各种数学主题设计的模块，例如范畴论、密码学、微分几何、几何学、全纯函数、李代数、多项式操作和统计学。SymPy 在线文档包含这些领域功能的专门章节。

- 大量的*特殊函数和多项式。* 特殊函数如
  - `sympy.erf`
  - `sympy.hyper`
  - `sympy.bessel`
  - `sympy.gamma`
  - `sympy.functions.special.spherical_harmonics`
  以及许多其他函数可以在 `sympy.functions` 和 `sympy.functions.special` 模块中找到。特殊多项式，如
  - `hermite_poly`
  - `legendre_poly`
  - `chebyshevt_poly`
  由 `sympy.polys` 模块提供。

- *函数绘图。* 函数绘图通过 `sympy.plot` 函数和 `sympy.plotting` 模块实现。`sympy.plot` 函数建立在 Matplotlib 之上。它提供了与使用 Matplotlib 库相当的用户体验。

- *代码生成。* `sympy.printing` 模块提供生成各种类型编程代码的函数，例如 `ccode()`、`fcode()`、`pycode()` 和 `julia_code()`。此外，SymPy 可以使用 `sympy.latex()` 将表达式转换为 LaTeX 方程。

除了数学功能外，我们还可以在 SymPy 中找到用于量子物理的各种符号特性：

- *常规量子系统的解，* 例如
  - 用于谐振子的 `sympy.physics.sho` 和 `sympy.physics.qho_1d` 模块。
  - 用于氢原子的 `sympy.physics.hydrogen` 模块。

- *克莱布希-戈登系数和维格纳系数。* `sympy.physics.wigner` 模块收集了诸如 `clebsch_gordan`、`racah`、`wigner_3j`、`wigner_6j`、`wigner_9j` 和 `wigner_d` 等函数。

- `sympy.physics.quantum.spin` 模块用于*角动量耦合和操作。* 可用的功能包括：
  - 用于旋转矩阵的 `WignerD` 类。
  - 用于 $J^2$ 算符的 `J2` 类。
  - 用于沿 $x$、$y$ 和 $z$ 轴角动量的 `Jx`、`Jy` 和 `Jz` 类。
  - 用于 $J_+$ 和 $J_-$ 算符的 `Jplus` 和 `Jminus` 类。

- `sympy.physics.secondquant` 模块用于*二次量子化。* 常见的二次量子化算符和操作可以在此模块中找到：
  - 用于玻色子和费米子算符的 `BosonicOperator` 和 `FermionicOperator` 类。
  - 用于湮灭和产生算符的 `Annihilator` 和 `Creator` 类。
  - 用于以正规序表示的多体操作的 `NO` 类。
  - 用于推导表达式正规序表示的 `wicks` 函数。

- 通过 `sympy.Quaternion` 类实现的*四元数代数*。

SymPy 包可以处理大多数需要推导符号公式的情景。为了更精确地操作特定领域的符号表达式，有时我们可能希望从头开始开发具有自定义规则的符号程序。例如，在第 15 章中，我们将演示如何为耦合簇理论定制符号程序。

### 5.3 自动微分

自动微分（AD）初看可能显得神奇。然而，AD 背后的原理并不复杂。当将 AD 应用于一个函数时，输入会被包装，使得对输入执行的每个操作都被重载。随着函数的求值，重载的操作会创建一个计算图来跟踪输入如何被转换。然后，微分规则被应用于该图中的每个节点。通过遍历整个图，可以获得函数的导数。这个过程与惰性求值技术密切相关，该技术将在第 9 章第 9.8 节中更详细地描述。

AD 技术是机器学习和神经网络发展的基石。神经网络领域的一些术语已成为 AD 中的常见概念，包括：

- *前向传播。* 此过程按照函数定义的顺序执行操作，从输入到输出。
- *反向传播。* 这是计算函数对其输入的导数的过程。从函数的输出开始，递归地应用链式法则来计算每个中间操作对其输入的导数。
- *前向模式微分。* 此模式定义了输出对输入扰动的响应。
- *反向模式微分。* 此方法用于反向传播。它以相反的顺序遍历计算图，计算每个中间节点的导数。

有几种神经网络工具可用于执行自动微分，包括 PyTorch [4]、JAX [5]、TensorFlow [6] 和 autograd 等。特别是 PyTorch 和 JAX，被广泛用于 AD 应用。

#### 5.3.1 PyTorch

PyTorch 的学习门槛较低，因为它的操作方式与标准的 Python 面向对象编程风格非常相似。让我们考虑一个计算库仑能的简单问题来演示 PyTorch 的 AD 能力。给定一组具有坐标 r 和电荷 Z 的点，库仑能可以计算为

$$E = \sum_{i>j} \frac{Z_i Z_j}{|\mathbf{r}_i - \mathbf{r}_j|}$$

这个函数可以使用 NumPy 广播规则实现。

```
def coulomb_energy(coords: torch.Tensor, z: torch.Tensor):
    zz = z[:,None] * z
    rr = coords[:,None,:] - coords
    d = torch.linalg.norm(rr, axis=2)
    tril = np.tril_indices(len(z), -1)
    return (zz[tril] / d[tril]).sum()
```

为了启用 PyTorch AD，我们将 `np.linalg.norm` 替换为 `torch.linalg.norm`。大多数 NumPy 函数在 PyTorch 中都有等效函数。

PyTorch 提供了几种方法来获取函数对其输入变量的导数。一种方法是使用 `torch.func` 模块提供的类 JAX 函数。例如，`torch.func.grad` 和 `torch.func.hessian` 函数分别可用于计算梯度和海森矩阵。

```
In [1]: coords = torch.rand(2, 3)
        Z = torch.rand(2, 3)
        torch.func.grad(coulomb_energy, argnums=0)(coords, Z)
Out[1]:
tensor([[ 0.1631,  2.6309, -1.6224],
        [-0.1631, -2.6309,  1.6224]], grad_fn=<AddBackward0>)

In [2]: torch.func.hessian(coulomb_energy, argnums=1)(coords, Z)
Out[2]:
tensor([[0.0000, 2.3221],
        [2.3221, 0.0000]], grad_fn=<ViewBackward0>)
```

`argnums` 参数指定要使用 AD 进行微分的参数位置。请注意，AD 的输入变量必须是 `torch.Tensor` 对象。

第二种方法使用反向传播为每个单独的变量生成梯度。在此方法中，创建输入变量时需要指定关键字 `requires_grad=True`。它表示在反向传播期间应计算这些变量的梯度。为了计算梯度，我们首先进行前向传播以计算结果。然后，我们在结果上调用 `.backward()` 方法以执行反向传播。经过这两个步骤后，可以通过输入变量的 `.grad` 属性访问梯度。例如，

## 188 第5章 元编程与非数值计算

```python
In [3]: coords = torch.rand(2, 3, requires_grad=True)
        Z = torch.rand(2, 3, requires_grad=True)
        e = coulomb_energy(coords, Z)
        e.backward()
        print(coords.grad)
        print(Z.grad)
Out[3]:
tensor([[ 0.1631,  2.6309, -1.6224],
        [-0.1631, -2.6309,  1.6224]])
tensor([[0.0000, 2.3221],
        [2.3221, 0.0000]])
```

请注意，`.backward()` 方法会对可微参数产生副作用。反向传播过程执行自动微分（AD）并就地更新输入变量的梯度。当多个函数的输出访问相同的变量时，为每个输出调用 `.backward()` 方法会导致梯度在同一个变量中累积，而不是仅保留最近一次的值。

```python
In [4]: x = torch.tensor(1., requires_grad=True)
        y = x**2
        y.backward()
        print(x.grad)
Out[4]: tensor(2.)

In [5]: y = x * 3
        y.backward()
        print(x.grad)
Out[5]: tensor(5.)
```

为避免梯度累积，我们可以通过将 `.grad` 属性设置为 `None` 或零向量来手动清除梯度。

```python
In [6]: x.grad = None
        y = x * 3
        y.backward()
        print(x.grad)
Out[6]: tensor(3.)
```

如果我们需要自定义某些函数的梯度，可以继承 `torch.autograd.Function` 类来修改导数规则。在子类中，需要提供 `forward` 和 `backward` 方法来定义前向和反向传播。例如，假设我们希望实现库仑能量函数的以下微分：

$$\frac{\partial E}{\partial x_k} = \sum_{j \neq k} \frac{Z_k Z_j (\mathbf{r}_k - \mathbf{r}_j)}{|\mathbf{r}_k - \mathbf{r}_j|^3} \quad (5.3)$$

$$\frac{\partial E}{\partial Z_k} = \sum_{j \neq k} \frac{Z_j}{|\mathbf{r}_k - \mathbf{r}_j|}, \quad (5.4)$$

我们可以如下实现该子类：

```python
class CoulombEnergy(torch.autograd.Function):
    @staticmethod
    def forward(ctx, coords, z):
        zz = z[:,None] * z
        rr = coords[:,None,:] - coords
        d = np.linalg.norm(coords[:,None,:] - coords, axis=2)
        tril = np.tril_indices(len(z), -1)
        res = (zz[tril] / d[tril]).sum()
        # ctx.save_for_backward can cache info in ctx for backward
        # computation. The saved info can be accessed in the
        # .saved_tensors attribute.
        ctx.save_for_backward(coords, z)
        return res

    @staticmethod
    def backward(ctx, grad_output):
        coords, z = ctx.saved_tensors
        zz = z[:,None] * z
        rr = coords[:,None,:] - coords
        d = np.linalg.norm(coords[:,None,:] - coords, axis=2)
        with np.errstate(all='ignore'):
            rinv = 1. / d
            rinv[np.diag_indices(len(z))] = 0.
        r_grad = -np.einsum('i,j,ijx,ij->ix', z, z, rr, rinv**3)
        z_grad = np.einsum('j,ij->i', z, rinv)
        # grad_output represents the factor associated with the current
        # function.
        return grad_output * r_grad, grad_output * z_grad

if __name__ == '__main__':
    coords = torch.rand(2, 3, requires_grad=True)
    Z = torch.rand(2, 3, requires_grad=True)
    e = CoulombEnergy.apply(coords, Z)
    e.backward()
    print(coords.grad)
    print(Z.grad)
```

要使用此子类，我们只需根据 `forward` 方法的函数签名调用 `apply` 方法来执行前向传播。接下来，与处理常规 PyTorch 操作类似，我们调用 `.backward()` 方法并访问前向传播输出的 `.grad` 属性，以获取自定义梯度的结果。

#### 5.3.2 JAX

JAX 库由两个主要组件构成：`jax` 包专注于数值计算和自动微分操作的高级 API，以及 `jaxlib` 包提供用于硬件特定计算加速的底层绑定。这两个组件作为独立的库分发。要启用 JAX 的计算能力，需要同时安装两者。如果目标是探索 JAX 自动微分的功能，为简单起见，可以只安装 CPU 后端。

```bash
$ pip install jax[cpu] jaxlib
```

如果您希望启用 Nvidia 或 AMD GPU 的后端，或在 Google Colab 笔记本中使用 TPU，则应安装相应的 JAX 后端。更多详细信息可在 JAX 文档 [7] 中找到。

JAX 库是按照函数式编程范式设计的。JAX 的自动微分通过使用高阶函数实现。与 PyTorch 相比，新用户可能需要更多努力来熟悉 JAX 程序。

为了符合函数式编程风格，通常建议实现不产生副作用的函数。当从 NumPy 程序过渡到 JAX 函数时，您可能需要更新 NumPy 代码以包含以下实践：

-   避免修改数组中的单个元素。
-   使用常规赋值语句代替就地操作。
-   确保输入变量被视为不可变。

当将 JAX 的自动微分应用于函数时，评估该函数是否与 *JAX 变换* 兼容至关重要。JAX 自动微分系统的基础是前向和反向微分模式之间的转换 [8]。要启用 JAX 的自动微分，函数或操作必须是 JAX 可变换的。Python 中的大多数标准算术操作都是 JAX 可变换的。然而，NumPy 函数不符合此 JAX 可变换特性。鉴于 NumPy 在科学计算中的重要作用，JAX 引入了 `jax.numpy` 模块，

```python
import jax.numpy as jnp
```

作为 NumPy 库在 JAX 自动微分应用中的替代品。当一个函数完全使用 `jnp` 编写时，它被认为是 JAX 可变换的。在大多数情况下，我们可以从 NumPy 程序开始，只需将 `np` 模块替换为 `jnp`。这可能会生成一个 JAX 兼容的程序。

对于库仑能量问题，为确保 JAX 可变换性，我们必须使用 `coulomb_energy` 函数的替代实现，该实现在调用 `norm` 函数之前排除了 `rr` 数组的对角线项：

```python
def coulomb_energy(coords, z):
    zz = z[:,None] * z
    rr = coords[:,None,:] - coords
    # Note zeros are not differentiable for norm.
    # They are discarded before calling norm.
    tril = np.tril_indices(len(z), -1)
    d = jnp.linalg.norm(rr[tril], axis=1)
    return (zz[tril] / d).sum()
```

如果我们重用上一节中 `coulomb_energy` 函数的实现，JAX 将为梯度返回 `nan`。此问题源于 `rr` 矩阵对角线项中的零，这在处理 `jnp.linalg.norm` 函数的梯度时会导致非法值。我们在此不研究 PyTorch 和 JAX 在处理 `norm` 函数方面的差异。读者只需在遇到梯度中的 `nan` 值时意识到 `jnp.linalg.norm` 的问题。

现在，我们可以使用 `jax.grad` 函数来计算梯度。

```python
In [7]: coords = jnp.array(np.random.rand(2, 3))
        Z = jnp.array(np.random.rand(2))
        jax.grad(coulomb_energy, argnums=(0, 1))(coords, Z)
Out[7]:
(Array([[-0.03555296, -0.17780247,  0.02858889],
        [ 0.03555296,  0.17780247, -0.02858889]], dtype=float32), Array
([0.58357096, 0.31454977], dtype=float32))
```

`jax.grad` 函数旨在计算标量值函数的梯度。如果函数输出数组，JAX 提供 `jax.jacobian` 函数来计算雅可比矩阵。

```python
In [8]: jax.jacobian(coulomb_energy, argnums=0)(coords, Z)
Out[8]:
[[-0.03555296 -0.17780247  0.02858889]
 [ 0.03555296  0.17780247 -0.02858889]]
```

此外，JAX 提供了 `jax.jacfwd` 和 `jax.jacrev` 函数来计算雅可比矩阵。这两个函数提供了对雅可比矩阵计算的更精细控制。

## 第5章 元编程与非数值计算

- `jax.jacfwd` 使用前向模式自动微分计算雅可比矩阵。该方法对于输入多、输出少的函数效率较高。
- `jax.jacrev` 采用反向模式自动微分。它更适用于输出多、输入少的函数。

`jax.jacobian` 函数默认调用 `jax.jacrev` 版本。对于高阶导数，可使用 `jax.hessian` 函数计算二阶导数。它本质上是嵌套雅可比操作的包装器，等价于 `jax.jacfwd(jax.jacrev(f))`。

值得一提的是，在许多场景下，无需构建显式的梯度向量（或雅可比矩阵）。通常，我们只需计算雅可比矩阵与某些位移的乘积。例如，在损失函数的梯度下降优化中，目标是评估损失函数在参数空间微小位移下的变化。该过程本质上等同于计算雅可比矩阵与位移向量的乘积。为便于执行这些乘积运算，JAX 提供了 JVP（雅可比-向量积）函数 `jax.jvp` 和 VJP（向量-雅可比积）函数 `jax.vjp`。

给定一个计算 $f(x)$ 值的 Python 函数，`jax.jvp` 可同时计算 $f(x)$ 和乘积 $\partial f(x) \cdot v$，而 `jax.vjp` 则生成 $f(x)$ 和 $v \cdot \partial f(x)$。以 `coulomb_energy` 函数为例，我们可以使用 `jax.jvp` 来模拟电荷变化引起的能量变化。`jax.jvp` 函数的输入包括函数 $f(x)$、计算 $\partial f(x)$ 的主值，以及用于雅可比-向量积的切向量 $v$。*主值*和*切向量*都是与 $f(x)$ 的位置参数对应的元组。例如，以下代码展示了如何调用库仑能量函数的 `jvp` 操作。

```
In [9]: coords = jnp.array(np.random.rand(2, 3))
        Z = jnp.array(np.random.rand(2))
        disp = jnp.array(np.random.rand(2))
        fun = lambda z: coulomb_energy(coords, z)
        primals = (Z,)
        tangents = (disp,)
        e, e_tangents = jax.jvp(fun, primals, tangents)
```

自定义 JAX 导数涉及使用 JAX 函数 `custom_jvp` 或 `custom_vjp` 分别定义前向模式或反向模式的导数规则。JAX 导数自定义采用的编程模型与 PyTorch 中直接实现 `.forward()` 和 `.backward()` 方法不同。在第16章中，我们将以耦合簇方法为例，说明如何为梯度计算自定义 JVP 和 VJP。

### 总结

本章我们回顾了使用 `eval` 和 `exec` 进行代码生成的方法。我们讨论了抽象语法树在分析和修改 Python 代码中的应用。对于符号计算任务，我们简要概述了 SymPy 包的功能。此外，我们还展示了由 PyTorch 和 JAX 驱动的自动微分技术的基础知识。

元编程代码可能难以理解。鉴于其灵活性和运行时修改能力，不当或错误的使用可能导致难以调试的意外错误。虽然学习如何使用元编程是有益的，但不应滥用此技术。

### 参考文献

- [1] L. Ramalho, Fluent Python: Clear, Concise, and Effective Programming, O'Reilly Media, 2015, https://books.google.co.in/books?id=bIZHCgAAQBAJ.
- [2] Python Software Foundation, Python documentation - abstract syntax trees (ast), https://docs.python.org/3/library/ast.html#abstract-grammar, 2024.
- [3] A. Meurer, C.P. Smith, M. Paprocki, O. Čertík, S.B. Kirpichev, M. Rocklin, A. Kumar, S. Ivanov, J.K. Moore, S. Singh, T. Rathnayake, S. Vig, B.E. Granger, R.P. Muller, F. Bonazzi, H. Gupta, S. Vats, F. Johansson, F. Pedregosa, M.J. Curry, A.R. Terrel, Š. Roučka, A. Saboo, I. Fernando, S. Kulal, R. Cimrman, A. Scopatz, Sympy: symbolic computing in python, PeerJ Computer Science 3 (2017) e103, https://doi.org/10.7717/peerj-cs.103.
- [4] J. Ansel, E. Yang, H. He, N. Gimelshein, A. Jain, M. Voznesensky, B. Bao, P. Bell, D. Bernard, E. Burovski, G. Chauhan, A. Chourdia, W. Constable, A. Desmaison, Z. DeVito, E. Ellison, W. Feng, J. Gong, M. Gschwind, B. Hirsh, S. Huang, K. Kalambarkar, L. Kirsch, M. Lazos, M. Lezcano, Y. Liang, J. Liang, Y. Lu, C.K. Luk, B. Maher, Y. Pan, C. Puhrsch, M. Reso, M. Saroufim, M.Y. Siraichi, H. Suk, S. Zhang, M. Suo, P. Tillett, X. Zhao, E. Wang, K. Zhou, R. Zou, X. Wang, A. Mathews, W. Wen, G. Chanan, P. Wu, S. Chintala, Pytorch 2: faster machine learning through dynamic python bytecode transformation and graph compilation, in: Proceedings of the 29th ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 2, ASPLOS '24, Association for Computing Machinery, New York, NY, USA, 2024, pp. 929–947, https://doi.org/10.1145/3620665.3640366.
- [5] J. Bradbury, R. Frostig, P. Hawkins, M.J. Johnson, C. Leary, D. Maclaurin, G. Necula, A. Paszke, J. VanderPlas, S. Wanderman-Milne, Q. Zhang, JAX: composable transformations of Python+NumPy programs, http://github.com/google/jax, 2018.
- [6] M. Abadi, A. Agarwal, P. Barham, E. Brevdo, Z. Chen, C. Citro, G.S. Corrado, A. Davis, J. Dean, M. Devin, S. Ghemawat, I. Goodfellow, A. Harp, G. Irving, M. Isard, Y. Jia, R. Jozefowicz, L. Kaiser, M. Kudlur, J. Levenberg, D. Mané, R. Monga, S. Moore, D. Murray, C. Olah, M. Schuster, J. Shlens, B. Steiner, I. Sutskever, K. Talwar, P. Tucker, V. Vanhoucke, V. Vasudevan, F. Viégas, O. Vinyals, P. Warden, M. Wattenberg, M. Wicke, Y. Yu, X. Zheng, TensorFlow: large-scale machine learning on heterogeneous systems, software available from https://www.tensorflow.org/, 2015.
- [7] The JAX authors, Installing jax, https://jax.readthedocs.io/en/latest/installation.html, 2024.
- [8] The JAX authors, Custom derivative rules for jax-transformable python functions, https://jax.readthedocs.io/en/latest/notebooks/Custom_derivative_rules_for_Python_code.html, 2024.

## 第6章 输入与输出

术语 I/O（输入与输出）通常指计算机核心组件（CPU 和内存）与辅助设备（如存储磁盘和网络）之间的通信。

I/O 在计算程序中涉及广泛的技术挑战。为解决 I/O 性能和数据可用性问题，已投入大量软件工程努力。尽管 I/O 技术可能看似并非量子化学应用的核心，但我们实际上经常遇到与 I/O 操作相关的挑战，例如文件读写、数据交换、数据格式转换等。例如，您可能遇到过以下情况和问题：

- 有一个大型 NumPy 数组需要保存到文件。有哪些可用的存储格式？应如何选择？
- 我使用 pickle 保存 Python 对象。有时此过程会导致 `PicklingError`。此问题的原因可能是什么？
- 我想使用 JSON 格式存储 NumPy 数组，但 JSON 不支持。该怎么办？
- 我将程序的输出重定向到文件。然而，在程序运行时，我无法在文件中看到任何内容。为什么会这样？
- 我的程序崩溃了。我尝试使用它生成的中间文件继续计算。但有时文件已损坏。原因可能是什么？

阅读本章后，您将对这些问题有所了解。除了与文件和数据格式相关的技术问题外，本章还将探讨与网络 I/O 相关的技术。在量子化学程序的背景下，开发并行运行的应用程序时可能涉及网络 I/O。网络 I/O 也是云计算技术的重要基础，这将在第7章讨论。如果网络 I/O 对您来说显得复杂，您可以选择只关注其概念。关于涉及的工具，如果它们在工作中至关重要，AI 编程助手可以成为我们的支持。事实上，我们将在本章广泛利用 AI。我们将演示 AI 工具如何参与网络 I/O 程序的设计和开发。

### 6.1 序列化

数据序列化与I/O密切相关。序列化是将内存中的复杂数据对象转换为流表示的过程。此过程通常在数据保存到文件或通过网络发送之前执行。反序列化是相反的过程，即从格式化的数据流中重建对象。当从文件检索数据或从网络接收数据时，此过程是必要的。

在处理I/O场景时，数据序列化应考虑几个技术方面，包括：

-   二进制格式与人类可读格式之间的选择。人类可读的数据更容易理解，但往往消耗更多存储空间并需要更高的处理开销。
-   跨平台兼容性。当在不同架构的平台或不同版本的软件上反序列化数据时，可能会发生错误。
-   数据是否可序列化。尝试序列化Python中的任意对象可能导致序列化失败。JSON序列化就是一个典型的例子，它有许多序列化限制。
-   序列化能否忠实地表示数据。某些序列化方案可能会改变数据格式或精度，以减小数据大小或简化过程。
-   序列化和反序列化的开销。某些方法（如Pickle）需要额外的CPU资源和内存空间进行序列化和反序列化，这在高性能应用中可能导致不可忽略的开销。

Python中有多种数据序列化方案可用。其中，Pickle无疑是通用Python对象的最佳选择。它与Python语言高度兼容，并支持大多数Python对象。然而，在处理数组或网络I/O时，Pickle可能不是最佳选择。其他序列化方案在这些场景中可以提供更好的性能。它们将在第6.2节和第6.5节中探讨。

Pickle提供了一种二进制序列化解决方案。在某些场景中，数据更适合人类可读的序列化方法。在可用选项中，JSON（JavaScript对象表示法）是最受欢迎的选择。尽管JSON起源于JavaScript，但它是语言无关的，并广泛用于不同编程语言之间的数据交换。YAML是另一种流行的格式，尤其适用于存储配置数据。其他选项包括CSV，它非常适合序列化表格或矩阵，以及XML，它更复杂但提供更多的自定义能力。

当数据以人类可读格式序列化时，其处理开销通常远高于二进制序列化。尽管有高性能的JSON库可用，但它们的功能通常比Python内置的JSON模块更有限。

#### 6.1.1 Pickle

在Python中，Pickle序列化由内置的`pickle`模块提供。`pickle`模块的几个函数经常被使用，包括用于序列化的`pickle.dump`和`pickle.dumps`，以及用于反序列化的`pickle.load`和`pickle.loads`。`pickle.dumps`函数可以将Python对象序列化为`bytes`对象，然后可以使用`pickle.loads`进行反序列化。另一方面，`pickle.dump`和`pickle.load`直接与文件对象一起工作。它们不需要额外的内存来保存序列化的`bytes`对象。

```
In [1]: import pickle
        with open('file.pkl', 'wb') as f:
            pickle.dump(obj, f)
        with open('file.pkl', 'rb') as f:
            obj = pickle.load(f)

In [2]: bytes_stream = pickle.dumps(obj)
        obj = pickle.loads(bytes_stream)
```

Pickle的基本用法通常很简单，如上面的示例所示。接下来，让我们探讨pickle序列化中的潜在问题。

### 什么可以被pickle？

根据官方文档[1]，可以被pickle的对象包括：

-   Python内置常量，如`None`、`True`、`False`；
-   数字、字符串、`bytes`、`bytearray`对象；
-   元组、列表、集合和字典（它们必须只包含可pickle的对象）；
-   内置函数；
-   在模块级别定义的函数和类。

此外，NumPy提供的数组和类数组对象，以及类似NumPy的库（如Pandas、PyTorch、Jax和Cupy）都是可pickle的。另外，如果一个类的所有属性都是可pickle的，那么该类的实例就是可pickle的。在大多数场景中，不需要额外的代码来使这样的对象可pickle。在序列化对象时，`pickle`可以递归地自动处理其属性的pickle。

确保对象在I/O过程中可pickle至关重要，特别是在并行计算的上下文中，所有输入参数和输出都必须被pickle以进行数据交换。在实践中，我们可能会在并行程序中遇到许多*不可pickle*的对象，例如：

-   闭包和`lambda`函数。
-   文件对象，例如`open`函数返回的对象。
-   生成器对象，由生成器表达式[2]或`yield`语句产生。
-   future对象，由`concurrent.futures`模块创建。
-   迭代器对象。
-   ...

如果I/O过程涉及这些不可pickle的对象，我们能做什么？
一种策略是用可pickle的对象替换它们。例如，如果我们想分发一个闭包以进行远程执行，我们可以使用`functools.partial`来生成闭包的替代品。`functools.partial`可以创建一个带有绑定参数的普通函数，使其成为一个可pickle的对象。

```
In [3]: def pow_n(n):
            def partial_pow(m):
                return pow(m, n)
            return partial_pow
        pickle.dumps(pow_n(3))
AttributeError: Can't pickle local object 'pow_n.<locals>.partial_pow'

In [4]: def pow_n(n):
            return functools.partial(pow, exp=n)
        pickle.dumps(pow_n(3))
Out[4]:
b'\x80\x04\x95C\x00\x00\x00\x00\x00\x00\x00\x8...'
```

鉴于闭包和lambda函数在分布式计算中的广泛使用，已经开发了几种第三方序列化方案来支持它们，例如`cloudpickle`[3]和`dill`[4]。与Python内置的`pickle`模块通过引用序列化对象不同，这些库可以通过值序列化函数或类。*按引用序列化*意味着函数和类被视为模块的属性，在加载时必须可用或可导入。相比之下，*按值序列化*在序列化过程中还会编码闭包的主体，因此在序列化效率上有所妥协。

处理不可pickle实例的另一种策略是为类自定义序列化方法[5]。如果由于某些不可pickle的属性导致实例无法被pickle，我们可以实现`__setstate__`和`__getstate__`方法来自定义序列化和反序列化，将它们排除在I/O过程之外。

### 跨平台兼容性

Pickle序列化在不同平台、不同Python版本之间是否兼容？
Pickle是跨平台兼容的。但是，使用不同协议版本创建的pickle文件彼此不兼容。Python在其早期版本中引入了多个版本的Pickle协议。在不同Python版本之间传输pickle文件可能会在旧平台上引起兼容性问题。幸运的是，自Python 3.8以来，默认的pickle协议（可通过`pickle.DEFAULT_PROTOCOL`访问）已标准化为版本4。鉴于Python 3.7已达到其生命周期终点，不同Python版本之间的pickle兼容性通常不是问题。

### 软件版本依赖

尽管Pickle协议在最近的Python版本中已经稳定，但它并没有解决pickle在第三方包内的兼容性问题。来自外部库的对象可能定义了独特的pickle序列化规则。这些规则可能在不同版本之间有所不同，并可能导致兼容性问题。例如，Pandas DataFrame的序列化方法在版本1.1、1.3和2.1中进行了调整。由新版本Pandas pickle的DataFrame对象可能无法在旧版本的Pandas中反序列化。为了解决第三方库的序列化兼容性问题，我们可以坚持使用特定版本的第三方库，或者避免使用pickle进行I/O。在不依赖pickle的情况下，我们可以使用更稳定的格式（如JSON或HDF5）来自定义序列化方法。

### 安全问题

众所周知，Python pickle存在漏洞，因此建议仅反序列化来自可信来源的数据。

#### 6.1.2 JSON

JSON文档非常类似于具有嵌套字典和列表的Python对象。我们不会在此详细说明JSON格式的规范，因为它们很容易在其他地方找到。

Python有一个用于处理JSON文档的内置模块，它提供了序列化函数（包括`json.dump`和`json.dumps`）以及反序列化函数`json.load`和`json.loads`。它们的用法与`pickle`模块中的相应函数类似：

```
In [5]: import json
        with open('file.json', 'w') as f:
            json.dump(obj, f)
        with open('file.json', 'r') as f:
            obj = json.load(f)

In [6]: json.dumps({'a': [2, 3]})
Out[6]:
'{"a": [2, 3]}'

In [7]: json.loads('{"a": [2, 3]}')
Out[7]:
{'a': [2, 3]}
```

JSON不是Python的原生数据格式。因此，将Python对象序列化为JSON格式时存在某些限制。

JSON格式仅支持Python内置类型的一个子集，仅限于`None`、`True`、`False`、数字（整数和实数）、字符串、元组、列表和字典。无法使用JSON格式直接序列化Python函数或类。

## 第200页 第6章 输入与输出

为了在JSON中支持更多种类的Python对象序列化，`json`模块提供了自定义JSON编码器和解码器的API。例如，JSON本身并不直接支持NumPy数组的序列化。为了解决这个问题，我们可以将NumPy数组转换为嵌套列表，并添加一个唯一标签来标识转换后的数组。这个过程可以通过扩展`JSONEncoder`类并自定义`default`方法来实现。在解码JSON文档中的自定义节点时，我们可以识别该标签，然后使用NumPy函数来重建数组。

```python
class NpArrayEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, np.ndarray):
            return {'python/ndarray': obj.tolist()}
        return super().default(obj)

def np_decoder(obj):
    if 'python/ndarray' in obj:
        return np.array(obj['python/ndarray'])
    return obj
```

自定义编码器和解码器可以这样执行：

```
In [6]: arr = np.arange(4.).reshape(2, 2)
        dat_encoded = json.dumps({'a': arr, 'b': [3, 4]},
                                cls=NpArrayEncoder)
        dat_decoded = json.loads(dat_encoded, object_hook=np_decoder)
        print(dat_encoded)
        print(dat_decoded)
Out[6]:
{"a": {"python/ndarray": [[0.0, 1.0], [2.0, 3.0]]}, "b": [3, 4]}
{'a': array([[0., 1.],
       [2., 3.]]), 'b': [3, 4]}
```

在某些情况下，我们只能将Python对象转换为二进制数据（`bytes`或`bytearray`类型）。然而，JSON格式要求使用UTF-8编码。Python的`json`模块无法处理JSON文档中的二进制数据。在这种情况下，我们可以在将二进制数据存储到JSON之前，使用base64编码对其进行转换。Base64编码是一种将数据转换为ASCII字符的方法。为了说明如何在JSON文档中处理二进制数据，我们仍然以NumPy数组为例。在JSON编码器中，我们可以使用`.tobytes()`方法提取NumPy数组的原始内容。然后，使用Python `base64`库中的`b64encode`函数将这些二进制数据编码为base64字符串。在JSON解码阶段，我们首先将base64字符串解码回二进制数据，然后使用NumPy函数重建数组。编码器和解码器的程序如下所示。

```python
from base64 import b64encode, b64decode

class NpArrayEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, np.ndarray):
            return {'python/ndarray': b64encode(obj.tobytes()).decode(),
                    'shape': obj.shape}
        return super().default(obj)

def np_decoder(obj):
    if 'python/ndarray' in obj:
        return np.frombuffer(
            b64decode(obj['python/ndarray'])).reshape(obj['shape'])
    return obj
```

#### 6.1.3 YAML

YAML是一种清晰、直观且富有表现力的数据格式。YAML格式是JSON格式的超集。YAML文档可以完全用JSON格式编写。YAML通过引入缩进来表示数据结构，并允许在文档中添加注释，从而扩展了JSON格式。YAML格式的规范可以在网上找到[6]。

如果在Python对象序列化中，人类可读性是首要考虑因素，那么YAML通常比JSON是更优的数据格式。这种格式特别适用于配置文件。我们在第1章提到的docker-compose文件就是一个典型例子。在第7章中，你将看到更多用于管理云配置的YAML文档示例。

Python标准库不支持读写YAML格式的文档。我们必须安装外部库来操作YAML数据。常见的选择包括`pyyaml`和`ruamel.yaml`库。`pyyaml`和`ruamel.yaml`的用法相似。以`ruamel.yaml`库为例，我们可以使用其`dump()`函数来序列化Python对象，使用`load()`函数进行反序列化。与`json`和`pickle`模块不同，YAML库不提供`dumps()`和`loads()`函数。相反，`dump()`和`load()`用于字符串表示的序列化和反序列化。这与`json`和`pickle`模块中使用的API约定不同。

```
In [8]: from ruamel import yaml
        with open('file.yaml', 'w') as f:
            yaml.dump(obj, f)
        with open('file.yaml', 'r') as f:
            obj = yaml.load(f)
```

```
In [9]: yaml.dump({'a': [2, 3]})
Out[9]:
'a: [2, 3]\n'

In [10]: yaml.load('a: [2, 3]\n')
Out[10]
{'a': [2, 3]}
```

运行此代码示例时，由于使用了`yaml.load()`函数，你会收到一个`UnsafeLoaderWarning`警告。此警告的出现是因为YAML库中的解码器可以在某些节点上执行Python函数。此特性使YAML比JSON对Python对象有更广泛的支持。它允许YAML编码多种数据类型，包括集合、时间戳、复数，甚至NumPy数组。然而，允许YAML解码器执行Python函数会引入安全风险，类似于与pickle反序列化相关的漏洞。我们可以使用`yaml.safe_load()`函数来防止解码器执行Python对象构造函数，尽管这将限制YAML支持的数据类型。尽管如此，在大多数情况下，`yaml.safe_load()`函数应该足以反序列化YAML文档。

YAML如何处理二进制数据？作为一种基于文本的格式，YAML本身不能表示二进制数据。`ruamel.yaml`库中的编码器可以自动检测Python对象中的二进制数据，并使用base64编码器进行转换。在解码YAML文档时，这些base64编码的字符串可以被自动识别并转换回二进制对象。此功能也使得YAML比JSON更方便。

### 6.2 文件I/O

在Python中，基本的文件I/O操作通常由`open()`函数及其返回的文件对象处理。我们将跳过`open()`函数的用法，因为它在Python编程教材中已有广泛记载。

在量子化学应用的背景下，术语I/O通常指在文件中读写大型数组。关于这一点，出现了一个新问题：我们如何有效地在磁盘上存储和管理高维数组，同时确保它们易于高效访问？数组存储方法的选择取决于多种考虑因素：

- 是否需要访问单个元素？
- 文件中的数组内容是否可以修改？
- 数据存储是用于临时使用还是长期存储？
- 是否需要在单个文件中存储多个数组？
- 文件是否会被不同的编程语言访问？

有几种高性能的数据格式可用于存储数组，例如NumPy的`npy`格式、内存映射和HDF5格式存储。每种格式都有其独特的特性和特定的使用场景。表6.1简要比较了这些格式。在本节中，我们将探讨这些数据格式的功能。性能方面的考虑将推迟到第9章。

**表6.1** 用于存储NumPy数组的`npy`、HDF5和memmap格式比较。

| 格式 | 优点 | 缺点 |
| :--- | :--- | :--- |
| `.npy` 文件 | • 使用简单。 | • 访问元素或子数组不方便<sup>a</sup>。<br>• 单个文件中管理多个数据集有限。 |
| HDF5 | • 支持切片子数组和访问元素。<br>• 允许就地编辑文件中的数组。<br>• 单个文件中管理多个数据集。 | • 学习曲线陡峭，需要掌握其数据布局和数据类型。<br>• 需要专业知识才能获得最佳性能。 |
| memmap | • 透明的`ndarray`替代品。<br>• 允许直接访问元素。<br>• 高效的内存使用。<br>• 无序列化开销。 | • 需要额外的元数据（如形状和`dtype`）来重建数组。<br>• 不支持管理多个数据集；每个文件限于一个数组。<br>• 需要操作系统支持。跨平台兼容性差。 |

<sup>a</sup> memmap模式允许有条件地访问`.npy`文件的单个元素或子数组。

#### 6.2.1 `npy` 格式

NumPy提供了一个函数`np.save`，用于将数组序列化为`.npy`格式的文件。可以使用`np.load`函数将`.npy`文件加载到内存中。

```
In [11]: np.save(np.random.rand(2, 2, 3), 'rand.npy')
        a = np.load('rand.npy')
```

如果你想在单个文件中保存多个数组，NumPy提供了`np.savez`函数。此函数将多个数组归档到一个`.npz`文件中。要访问`.npz`归档的内容，仍然可以使用`np.load`函数。`np.load`返回一个`NpzFile`对象，其行为类似于字典。我们可以通过访问`NpzFile`对象的相应键来访问保存在`npz`文件中的特定数组。

```
In [12]: np.savez('multi.npz', arr1=np.random.rand(2, 2, 3),
                arr2=np.eye(4), index=np.arange(5))
        with np.load('rand.npz') as npz_ar:
```

## 第6章 输入与输出

```python
print(npz_ar['arr1'].shape)
print(npz_ar['arr2'].shape)
print(npz_ar['index'].shape)
Out[12]:
(2, 2, 3)
(4, 4)
(5,)
```

请注意，NumPy在处理`.npz`文件时采用了一种**惰性加载**策略。`.npz`文件中的各个数组仅在被引用时才会加载到内存中。换句话说，如果我们只是从`.npz`文件中读取特定数组，则无需担心读取文件中其他数组所带来的CPU或内存开销。

`.npz`格式本质上是多个`.npy`文件的压缩归档。通过解压这个`.npz`文件，我们可以清楚地看到npz格式的结构。NpzFile对象的键对应于文件名。

```
$ unzip multi.npz
Archive:  multi.npz
 extracting: arr1.npy
 extracting: arr2.npy
 extracting: index.npy
```

实际上，如果我们有多个`.npy`文件，可以手动将它们打包成一个文件，模拟`.npz`文件。`np.load`函数能够识别并加载自定义的`.npz`文件。

默认情况下，`np.load`函数会将`.npy`文件中的整个数组加载到内存中。如果我们只需要访问`.npy`数组的部分元素，加载整个数组文件是低效的。为了解决这个问题，`np.load`函数提供了一种`memmap`模式，允许我们将`.npy`文件直接映射到内存（参见第6.2.3节）。然后，我们可以像访问常规NumPy ndarray一样访问这个memmap数组。

```python
In [13]: np.save(np.random.rand(2, 2, 3), 'rand.npy')
        a = np.load('rand.npy', mmap_mode='r')
        print(a[1,0,:2])
Out[13]:
[0.79594989, 0.4396052 ]
```

`np.load`的`memmap`模式有其局限性。它不允许直接修改文件内容。此外，在访问`.npz`文件中的数组时，`memmap`模式不适用。

`.npy`格式是NumPy数组的一种专用序列化格式。它并非为跨不同编程语言的互操作性而设计。然而，NumPy确保`.npy`格式保持跨平台兼容性[7]。`.npy`格式存储了准确重建数组所需的所有必要信息（如形状和数据类型）。`.npy`文件可以在任何操作系统和架构上可靠地加载。

在纯Python程序中，`.npy`格式是数组存储的一个实用选择。它非常易于使用，无需费心考虑底层存储细节。然而，`.npy`格式不支持直接在文件中编辑或重排数组。关于多数组管理，`.npz`格式本质上执行的是简单的文件堆叠，不提供任何管理或组织数组的功能。

#### 6.2.2 HDF5存储

HDF5（层次数据格式）是存储NumPy数组的一个绝佳选择，因为它提供了高效的数据存储，并且可以跨不同平台和编程语言访问。`.npy`存储中缺失的功能，例如访问单个元素、切片数组、压缩数组以及直接在文件中编辑数组，都可以使用HDF5存储轻松实现。

![](img/74e895dd743e9154cc4757af34beb267_216_0.png)

**图6.1**
HDF5文件结构，在HDFView中可视化。

HDF5，顾名思义，使用层次结构组织文件中的数据，类似于基于目录的文件系统（图6.1）。在HDF5文件中，数组的实际数据存储在*数据集*中。*组*包含数据集或其他组，其功能类似于目录。

在Python中访问HDF5文件非常简单，这要归功于`h5py`库。该库将HDF5文件映射为字典风格的对象。可以通过键访问数据集或数据组。数据集中的元素可以像NumPy数组一样进行切片或索引。h5py的基本功能在以下代码示例中进行了说明：

```python
# 存储数组。文件以可写模式打开
with h5py.File('example.h5', 'w') as f:
    dataset = f.create_dataset('data', shape=(8,), maxshape=(None,))
    dataset[:] = np.arange(8.)

    # 让h5py自动设置数据集名称、数据类型和形状
    f['data1'] = np.arange(8.)

# 加载数组
with h5py.File('example.h5', 'r') as f:
    print(f['data'])

# 访问单个元素
with h5py.File('example.h5', 'r') as f:
    print(f['data'][4:8])

# 编辑数据集内容
with h5py.File('example.h5', 'a') as f:
    f['data'][::2] = 0.

# 调整数据集大小
with h5py.File('example.h5', 'a') as f:
    f['data'].resize(12)

# 删除数据集
with h5py.File('example.h5', 'a') as f:
    del f['data']

# 重命名数据集
with h5py.File('example.h5', 'a') as f:
    f.move('data', 'new')
```

由于其数据结构和管理设计，HDF5文件占用的空间通常可能超过其存储的数组总大小。如果HDF5文件中的数据集被频繁删除和插入，这种现象尤为明显。

HDF5的性能在很大程度上受其数据集存储配置的影响。优化HDF5性能需要专业知识，有时甚至需要重新设计数据存储结构。我们将在第9章更详细地探讨HDF5存储的优化。

#### 6.2.3 内存映射

内存映射（memmap）是一种允许文件像在内存中一样被访问的技术。这种技术对于处理无法完全放入内存的大型数据集特别有用。NumPy可以使用memmap作为数组的数据缓冲区。操作memmap数组与操作标准数组几乎相同。它允许仅访问数组中的少量元素，而无需将整个数组加载到内存中。使用NumPy memmap非常简单。要创建一个用于存储NumPy数组的memmap，只需使用以下命令：

```python
arr = np.memmap('filename.mmap', shape=(5,5), dtype='f8', mode='w')
```

写入memmap数组的任何内容都会同步到文件，这消除了额外数据序列化过程的需要。要加载磁盘上已有的memmap数组，可以使用以下命令：

```python
arr = np.memmap('filename.mmap', shape=(5,5), dtype='f8', mode='r+')
```

### 6.3 I/O缓冲

I/O的性能可能受到读写请求频率的影响。I/O设备通常具有高延迟，这意味着小而频繁的I/O请求会显著增加开销。为了最小化这种开销，操作系统通常在执行实际I/O操作之前将数据写入内存缓冲区。只有当缓冲区填满足够数据时，数据才会被写入I/O设备。由于缓冲I/O，数据以块为单位进行管理，而不是单独处理。

虽然I/O缓冲可以有效提高性能，但它可能导致数据丢失。例如，如果我们修改了一个文件但之后忘记关闭它，可能会导致内容不完整，因为一些数据可能仍驻留在缓冲区中。当文件关闭时，缓冲区中的所有数据都会同步到I/O设备，无论缓冲区是否已满。因此，对于任何已打开的文件对象，都应调用`.close()`方法。

Python建议使用`with`上下文来处理文件对象，这确保了文件被正确关闭。为什么建议不要在代码中手动调用`.close()`方法？原因是如果程序因任何错误/异常而崩溃，`.close()`语句可能不会被执行。通过对文件对象使用`with`上下文，即使遇到Python错误异常，文件也可以在程序退出前关闭。

偶尔，程序可能会被用户或系统事件突然终止。即使使用了`with`上下文，退出处理程序也可能不会执行，从而可能导致数据丢失。如果这是一个问题，你可以定期调用`.flush()`代码中文件对象的方法。`flush()` 方法确保数据立即同步到 I/O 设备。例如，在对 HDF5 文件进行任何更改后，我们可以刷新缓冲区以保证文件内数据的完整性。

```
with h5py.File('example.h5', 'r') as f:
    f['data'] = np.arange(8.)
    f.flush()
```

在某些情况下，我们可能希望禁用缓冲 I/O。你可能遇到过这样的情况：当 Python 程序的输出被重定向到日志文件时，输出消息不会立即出现在文件中。这种延迟发生是因为写入文件的消息被缓冲了。为了解决这个问题，可以使用 `-u` 选项强制 Python *无缓冲标准输出重定向*，确保输出立即在日志文件中可见。

```
$ python -u example.py > log
```

### 6.4 内存 I/O

内存 I/O 指的是从内存读取数据和向内存写入数据，就像执行文件 I/O 操作一样。虽然这个概念乍看之下可能不太实用，但它确实有一些实际应用。内存 I/O 可以：

- 模拟文件对象的功能。例如，我们可以将 CSV 格式的字符串转换为类文件对象，供 `pandas.read_csv()` 函数解析，因为该函数只支持文件对象。
- 用作 I/O 缓冲区。内存 I/O 常被用作并行计算中接收数据的缓冲区。
- 提供一种连接字符串（或字节）的方法。当需要连接大量字符串时，使用内存 I/O 进行流式处理可以提高性能，因为它避免了标准字符串操作中重复的内存分配。
- 充当临时文件以减轻 I/O 设备的压力。例如，在云中使用虚拟机时，I/O 会受到各种限制，如带宽和 I/O 操作次数。用内存 I/O 替换部分文件 I/O 操作可以提高 I/O 性能。

内存 I/O 可以使用 Python 标准库 `io` 来实现。通过利用 `io` 模块中的 `BytesIO` 和 `StringIO` 类，我们可以创建功能类似于文件操作的内存 I/O 对象。

```
In [15]: from io import BytesIO, StringIO

In [16]: buf = io.StringIO()
buf.write('hello')
buf.write(' world')
buf.seek(0)
print(buf.read())
Out[16]:
'hello world'

In [17]: buf = io.BytesIO()
buf.write(np.random.rand(10).tobytes())
```

### 6.5 网络 I/O

网络 I/O 指的是进程或计算机节点之间通过网络进行的数据交换。网络 I/O 的主要应用领域是 Web 服务。在 Web 服务的背景下，网络 I/O 主要关注网络可访问性和可用性，即如何通过网络正确地访问远程服务。

乍一看，Web 服务的网络 I/O 似乎与量子化学无关。历史上，量子化学程序是为高性能计算（HPC）环境设计的，其中的网络 I/O 主要由 MPI（消息传递接口）库提供。MPI 是一种为 HPC 网络量身定制的技术，这些网络以低延迟、高带宽和低故障率著称。当使用 MPI 时，我们在 Python 中能做的不多，因为程序在很大程度上依赖 MPI 来处理各种网络通信（更多讨论见第 10 章）。然而，随着云计算资源的快速发展，一些量子化学计算不再需要 HPC 环境，可以在云上执行。在云环境中，不可避免地要利用为 Web 服务网络 I/O 开发的技术。

与 HPC 提供的低延迟网络基础设施相比，云计算的网络更为复杂。利用 Web 服务类型的网络通信需要不同的技能组合。Python 中的几个标准库，如 `socket`、`urllib` 和 `http` 模块，提供了 Web 服务网络交互的基本功能。然而，在实践中，没有必要直接使用这些底层工具。有各种成熟的 Python 包可用，它们为 Web 服务网络编程提供了简化的模型。

网络 I/O 背后的技术包含众多细节和挑战。在我们的讨论中，我们将省略许多技术细节，转而关注概念和应用场景。示例程序大多使用 AI 辅助编码工具自动生成（并进行了少量手动修改）。得益于该技术领域丰富的开源软件，AI 已经被训练得能够很好地完成这些编码任务。

#### 6.5.1 通过 HTTP 进行网络请求

HTTP 是 Web 服务最基本的协议，也是互联网上交换信息最广泛使用的技术。一个 HTTP 请求通常包含以下信息：

- 请求方法：GET、PUT、POST、DELETE 等；
- URI（统一资源标识符）[8]；
- 头部，记录编码、Cookie、用户代理、认证和各种元数据。
- 消息体（通常称为负载）；

来自远程服务器的 HTTP 响应包括：

- 响应状态码（200、300、400、500 等）；
- 头部中的元数据；
- 响应消息。

`requests` 库是处理 HTTP 请求和响应最流行的工具。它可以自动构建 HTTP 请求，然后调用底层库发送网络请求。收到远程 HTTP 服务器的响应后，它可以解析并后处理响应。

使用 `requests` 库时，主要关注点是设置远程服务所需的信息，包括：

- URL；
- 请求方法（例如 GET、POST）；
- URL 参数（出现在 URL 末尾的 ? 标记之后），应放在 `params` 参数中；
- 授权或认证方法。

此外，由于潜在的网络问题和远程服务器问题，为 HTTP 请求配置超时并检查响应状态码非常重要。如果响应是 JSON 文档，`response.json()` 方法可以将 JSON 数据转换为 Python 对象。我们可以收集所有必要的信息并提供给 AI 编码助手来生成程序。

例如，基组交换数据库通过 HTTP 请求提供基组下载。通过阅读其手册 [9]，我们了解到该服务允许我们同时检索多个基组，并以 JSON 格式返回。然后我们使用 GPT-4 生成 HTTP 请求函数，使用以下提示：

```
Create a Python function to query basis sets from bse:
- URL is "https://www.basissetexchange.org/api/basis/"
- Query multiple elements with the parameters: ?elements=1&elements=6&elements=n
- Let the server return basis set in json format.
- Timeout 10s.
- Handle error in response.
- Use the following signature
...
def query_basis_sets(basis_name, elements: List[str]):
    ...
    return {element1: basis_dat1, element2: basis_dat2}
...
```

生成的程序如下所示，其中 `requests` 库已针对此任务正确配置。

```
import requests
from typing import List

def query_basis_sets(basis_name, elements: List[str]):
    # Construct the URL for the API request
    url = f"https://www.basissetexchange.org/api/basis/{basis_name}/format/json/"

    # Prepare the parameters for the request, including multiple elements
    params = {'elements': elements}

    try:
        # Make the request to the BSE API with a timeout of 10 seconds
        response = requests.get(url, params=params, timeout=10)

        # Check if the response was successful (status code 200)
        if response.status_code == 200:
            # Parse the JSON response
            data = response.json()

            # Extract and return the basis set data for the requested elements
            result = {element: data['elements'][element]['electron_shells']
                      for element in elements if str(element) in data['elements']}
            return result
        else:
            # Handle responses with error status codes
            print(f"Error fetching data: {response.status_code}")
            return {}
    except requests.exceptions.RequestException as e:
        # Handle exceptions raised by the requests library
        print(f"An error occurred: {e}")
        return {}
```

#### 6.5.2 REST API

调用远程服务时，另一个关键方面是服务的API和数据格式。在众多API和数据格式设计中，REST（表述性状态转移）API在Web服务接口中被广泛采用。

你可能会想：REST API与量子化学应用开发有何关联？许多数据集通过REST API提供并开放访问。因此，要操作这些数据集，与REST API服务交互就变得不可避免。我们之前演示过的Basis Set Exchange（BSE）服务就是一个采用RESTful设计并以REST格式返回数据的示例。Materials Project [10]是另一个例子，它通过REST API提供了大量分子和材料的计算结果。此外，要访问托管在云上的计算资源，我们通常需要利用REST API。我们将在第7章探讨这个主题。

REST并非一种协议或标准，而是一种设计方法。当一个服务接口被描述为RESTful时，它通常遵循某些约定：

- REST将Web服务概念化为资源，这些资源可以通过URI（统一资源标识符）访问。URI是反映数据结构的层次化路径。例如，在BSE服务中，基组数据可以通过URI `/api/basis/<basis_name>` 访问，每个基组的参考文献可在URI `/api/references/<basis_name>` 获取。
- 资源的操作与HTTP方法相关联：GET用于检索数据，POST用于创建数据，PUT用于更新数据，等等。例如，要从BSE下载基组，使用GET方法。
- HTTP状态码用于指示REST API请求的结果，例如状态200表示请求成功，400表示无效请求或处理失败。
- REST API以结构化文本格式传输数据，通常对请求和响应都使用JSON。
- 除了远程资源的内容外，REST API的响应通常包含状态和辅助信息，以帮助用户分析和管理数据。辅助信息通常包括API版本、数据版本、错误消息、请求时间戳以及后续操作的URL等。

虽然对于设计一个结构良好的REST API还有更多的建议和指南，但这些主题超出了本书的范围。如果你想了解更多关于REST API的信息，可以在线获取更多信息[11]。

#### 6.5.3 基于HTTP的RPC

在HPC（高性能计算）环境中，通常不需要考虑基于HTTP的远程过程调用（RPC）。这种技术更常用于云环境，任务分布在远程计算节点上。RPC用于启动和控制计算任务。

在Python生态系统中，有几种框架可用于设置RPC服务，例如Flask [12]、FastAPI [13]、json-rpc [14]等。这里，我们以Flask框架为例，说明如何开发RPC程序。尽管其他框架提供了不同的设计和API，但基本概念是相似的。

假设我们旨在开发一个提供DFT计算服务的RPC服务。该服务的初始版本可以提供以下功能：

- 一个入口点，用于接受带有DFT计算参数的任务，然后启动一个异步运行的DFT计算任务。
- 一个入口点，用于查询已提交的DFT计算的状态或结果。
- 一个入口点，用于监控排队中、进行中或已完成的任务。

我们可以将这些需求提供给AI编码助手，以生成一个示例RPC服务器，该服务器可以作为定制或优化RPC服务的起点。为了指导AI工具，我们可以在提示中使用伪代码概述我们的需求。伪代码可以详细说明每个RPC函数的输入和输出格式、每个函数的URI等。以下是我们给GPT-4的提示。

```
创建一个用于在线DFT计算的HTTP服务
- 使用flask框架。
- 提供REST API
- 实现以下功能
...

# REST API: POST 在 URI '/dft-energy/'
def create_dft_job(geometry: str, basis_set: str, xc_func: str):
    - 启动一个dft计算，返回任务的ID
    return {'id': ..., 'status': ...}

# REST API: GET 在 URI '/dft-energy/<id>'
def query_dft_result(id):
    - 获取特定任务的结果或状态
    return {'results': ..., 'status': ...}

# REST API: GET 在 URI '/jobs/<status>'
def list_jobs():
    - 列出指定状态的任务，例如待处理、运行中、已完成。
    return {'jobs': [id, id, id], 'status': ...}
...
```

GPT-4生成的代码如下所示。为简洁起见，我们省略了AI生成的一些注释和解释。

```python
from flask import Flask, jsonify, request, abort
from uuid import uuid4
from threading import Thread
import time

app = Flask(__name__)

# 用于演示的模拟数据库
jobs_db = {}

# 任务状态
PENDING = 'pending'
RUNNING = 'running'
FINISHED = 'finished'

def simulate_dft_calculation(job_id, geometry, basis_set, xc_func):
    time.sleep(5)  # 模拟计算时间
    jobs_db[job_id]['status'] = FINISHED
    jobs_db[job_id]['results'] = ...

@app.route('/dft-energy/', methods=['POST'])
def create_dft_job():
    data = request.json
    geometry = data.get('geometry')
    basis_set = data.get('basis_set')
    xc_func = data.get('xc_func')

    if not geometry or not basis_set or not xc_func:
        abort(400)  # 如果缺少任何字段，则请求无效

    job_id = str(uuid4())
    jobs_db[job_id] = {'status': PENDING, 'results': None}

    thread = Thread(target=simulate_dft_calculation,
                    args=(job_id, geometry, basis_set, xc_func))
    thread.start()

    return jsonify({'id': job_id, 'status': PENDING}), 202

@app.route('/dft-energy/<id>', methods=['GET'])
def query_dft_result(id):
    job = jobs_db.get(id)
    if job is None:
        abort(404)  # 如果任务ID不存在，则未找到

    return jsonify({'results': job['results'], 'status': job['status']})

@app.route('/jobs/<status>', methods=['GET'])
def list_jobs(status):
    filtered_jobs = [job_id for job_id, details in jobs_db.items() if
                     details['status'] == status]
    return jsonify({'jobs': filtered_jobs, 'status': status})

if __name__ == '__main__':
    app.run()
```

在生成的代码中，如注释所示，DFT计算部分是模拟的。为了将此服务器转换为可运行的应用程序，我们在此集成了量子化学程序PySCF [15]来执行DFT计算。

```python
def simulate_dft_calculation(job_id, geometry, basis_set, xc_func):
    import pyscf
    mf = pyscf.M(atom=geometry, basis=basis_set).RKS(xc=xc_func).run()
    jobs_db[job_id]['status'] = FINISHED
    jobs_db[job_id]['results'] = mf.e_tot
```

为避免阻塞RPC服务，DFT计算任务是异步执行的。异步执行是RPC服务中的标准方法。如本代码示例所示，RPC服务器在收到请求后，将计算任务分配给一个单独的线程，并立即返回该任务的作业ID。此作业ID可用于未来的作业管理。使用线程进行异步作业执行不是一个可扩展的解决方案。为了支持大规模计算，任务可以卸载到云中的某些服务或资源。关于云计算的进一步讨论见第7章，关于异步计算的更多细节见第10章。

请注意，在此代码示例中创建了一个内存字典来存储计算状态和结果。为避免意外数据丢失的风险，我们可以考虑使用真实的数据库，例如Redis和MongoDB，进行持久化存储。在Python中，可以使用`redis-py`库[16]管理Redis数据库。使用Redis作为存储服务是数据管理的标准化方法，并且可以使用AI工具轻松生成接口代码。

基于这个RPC示例，我们可以确定RPC服务的基本组件和结构：

- 一个HTTP服务器对象（如Flask `app`）和用于监听GET和POST请求的各种URI。

## 216 第6章 输入与输出

-   采用JSON格式进行输入与输出。
-   异步执行计算密集型任务。
-   一个用于跟踪异步任务状态的数据库。

通过运行以下RPC服务器程序命令，我们可以启动一个内置服务器[17]，该服务器可通过 http://127.0.0.1:5000/ 访问。

```
$ python dft_rpc.py
```

然而，此服务器主要用于调试和测试目的。为了使服务可靠地用于远程访问，需要解决部署和网络路由等额外的技术方面[18]。我们将在此跳过这些技术细节。

现在，让我们将注意力转向此RPC服务的缺点。在Python中开发REST-RPC服务有哪些局限性？

-   数据结构的限制。Python对象无法直接映射到JSON数据。如果输入参数和函数输出包含无法序列化为JSON的Python对象，我们需要设计并实现额外的机制将其转换为与JSON表示兼容的格式。
-   错误处理。如果计算遇到任何Python错误，这些错误无法通过HTTP响应引发。有必要设计某些错误处理约定来传达Python错误事件。
-   性能开销。开销的一个来源涉及解析HTTP协议和路由HTTP请求。这些操作有1-10毫秒的固定成本。另一个开销是JSON文档序列化和反序列化的成本。无论其实际数据类型如何，输入和输出都必须转换为或从JSON文本转换。REST服务中的开销可能影响性能，特别是对于需要高效率和低延迟的应用程序。
-   更大的消息大小和更高的带宽消耗。文本格式不如二进制数据紧凑。此外，REST API通过包含字段名、括号和其他辅助文本来进一步增加消息大小。
-   处理二进制编码的挑战。二进制格式数据在量子化学计算中不可避免。例如，我们可能需要访问波函数、密度矩阵和积分，这些通常是尺寸非常大的数组。JSON文档不原生支持二进制数据。将二进制数据传输到JSON文档涉及多个数据转换的中间步骤。

#### 6.5.4 gPRC

gRPC框架以其高性能和低延迟而闻名。它可用于优化RPC系统中的数据传输性能。

gRPC使用Protobuf（Protocol Buffers）[19]来序列化和交换数据。Protobuf是一种跨平台、跨编程语言的数据格式。使用gRPC和Protobuf开发RPC服务存在标准化的流程[20]。以DFT RPC服务为例，该流程通常涉及以下步骤：

1.  在`.proto`文件中定义服务，我们可以指定服务接口和消息结构。

```
$ cat dft_rpc.proto
syntax = "proto3";

service DFTCalculation {
    rpc run_dft(DFTJobRequest) returns (DFTJobResponse) {}
}

message DFTJobRequest {
    string geometry = 1;
    string basis_set = 2;
    string xc_func = 3;
}

message DFTJobResponse {
    string job_id = 1;
}
```

2.  使用`grpcio-tools`包生成一个名为`dft_rpc_pb2.py`的`protobuf`模块，以及一个名为`dft_rpc_pb2_grpc.py`的gRPC包装模块。

```
$ pip install grpcio-tools
$ python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. dft_rpc.proto
```

3.  使用生成的Protobuf模块完成服务器端代码。在服务器端代码中，生成的Protobuf模块用于数据传输。此外，`grpc`模块（由`grpcio`包提供）用于创建和启动服务。

```
from concurrent import futures
import grpc
import dft_rpc_pb2
import dft_rpc_pb2_grpc

class DFTCalculationServicer(object):
    def run_dft(self, request, context):
        import pyscf
        mol = pyscf.M(atom=request.geometry, basis=request.basis_set)
        mf = mol.RKS(xc=request.xc_func).run()
        return dft_rpc_pb2.DFTJobResponse(energy=mf.e_tot)

def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    dft_rpc_pb2_grpc.add_DFTCalculationServicer_to_server(
        DFTCalculationServicer(), server)
    server.add_insecure_port('[::]:50051')
    server.start()

if __name__ == '__main__':
    serve()
```

4.  开发客户端。生成的Protobuf模块也在客户端使用。为简化管理，建议在客户端实现一个与RPC服务器上相应函数同名的函数。

```
import grpc
import dft_rpc_pb2
import dft_rpc_pb2_grpc

def run_dft(geometry, basis_set, xc_func):
    with grpc.insecure_channel('localhost:50051') as channel:
        stub = dft_rpc_pb2_grpc.DFTCalculationStub(channel)
        response = stub.run_dft(dft_rpc_pb2.DFTJobRequest(
            geometry=geometry,
            basis_set=basis_set,
            xc_func=xc_func
        ))
        return response.energy

if __name__ == '__main__':
    e = run_dft('0 0 0 0; H 0.757 0.587 0; H -0.757 0.587 0',
                'sto-3g', 'b3lyp')
    print("DFT job results:", e)
```

#### 6.5.5 Apache arrow

为Python应用程序实现gRPC需要根据Protobuf的特性设计数据格式和相应的接口。如果RPC的输入和输出涉及复杂的数据对象，例如各种NumPy数组或Pandas DataFrame对象，则必须在.proto文件中指定每个对象的表示方式，这可能非常不便。对于Python应用程序，可以使用Apache Arrow库pyarrow [21]作为gRPC框架的替代方案。

Apache Arrow引入了Flight [22]，一个构建在gRPC之上的RPC框架。Flight框架不仅提供了Python风格的用法，还受益于gRPC的数据通信效率。

要使用Flight创建RPC服务，我们需要继承其`FlightServerBase`类。该类提供了一个钩子`do_action`，用于在RPC服务器上传输数据和执行预定义操作。例如，通过重写此钩子方法，我们可以实现一个输出总能量和轨道能量数组的DFT RPC服务。

```
import pickle
import json
import numpy as np
import pyarrow.flight as flight

def run_dft(geometry, basis_set, xc_func):
    import pyscf
    mf = pyscf.M(atom=geometry, basis=basis_set).RKS(xc=xc_func).run()
    return mf.e_tot, mf.mo_energy

class DFTFlightServer(flight.FlightServerBase):
    def do_action(self, context, action):
        if action.type == 'run_dft':
            # Decode inputs from the action body
            params = json.loads(action.body.to_pybytes())

            energy, orbital_energies = run_dft(
                params['geometry'],
                params['basis_set'],
                params['xc_func'])

            yield flight.Result(pickle.dumps(energy))
            yield flight.Result(pickle.dumps(
                (orbital_energies.shape,
                 orbital_energies.dtype)))
            yield flight.Result(orbital_energies.data)
        else:
            raise NotImplementedError

if __name__ == '__main__':
    server = DFTFlightServer('grpc://localhost:50011')
    server.serve()
```

`do_action`方法可以处理所有请求（在此上下文中称为`action`），并根据`action.type`的值（第(1)行）进行分发。请注意，`do_action`方法并非设计为返回一个值。相反，它应该作为生成器或迭代器工作，产出PyArrow `Result`对象，如第(2)行所示。

在Flight框架内，I/O操作使用PyArrow缓冲区处理。PyArrow缓冲区的工作方式类似于Python的内置缓冲区协议（`bytes`和`bytearray`）和memoryview对象[23]。直接广播通用Python对象并不适用。我们必须使用`pickle.dumps`或`json.dumps`等方法将其转换为`bytes`后再进行通信。然而，对于NumPy数组，可以直接访问其memoryview（通过`.data`属性），这绕过了序列化的开销。此外，对于Pandas对象，PyArrow专门提供了`pyarrow.serialize_pandas`和`pyarrow.deserialize_pandas`函数，以实现快速的序列化和反序列化操作。

处理大规模数据时，将序列化数据完全存储在内存中可能导致显著的开销。为了解决这个问题，Flight框架提供了用于分发数据的流式方法[24]，包括用于下载的`do_get`和用于上传的`do_put`。

在客户端，我们使用`FlightClient`类与服务器建立连接。通过调用`do_action()`方法，请求被转发到服务器，触发服务器端的`do_action()`。`do_action()`的响应是一个生成器。我们可以使用Python的`next()`函数迭代访问返回值。与服务器端过程类似，输入和输出都以缓冲区协议表示，这需要手动序列化和反序列化。

```
import pickle
import json
import numpy as np
from pyarrow import flight

def run_dft(geometry, basis_set, xc_func):
    request = json.dumps({
        "geometry": geometry,
        "basis_set": basis_set,
        "xc_func": xc_func
    })

    action = flight.Action('run_dft', request.encode())
    with flight.FlightClient('grpc://localhost:50011') as client:
        result = client.do_action(action)
        energy = pickle.loads(next(result).body)
        shape, dtype = pickle.loads(next(result).body)
        orbital_energies = np.frombuffer(
            next(result).body, dtype).reshape(shape)
        return energy, orbital_energies

if __name__ == '__main__':
```

### 总结

本章涵盖了一系列技术主题，包括数据序列化格式、用于数组数据存储的文件I/O以及网络I/O处理。对于数据序列化，Python内置的`pickle`模块通常是一个合适的选择。然而，对于管理配置文件和网络请求等特定场景，更倾向于使用JSON和YAML等人类可读的格式。在文件I/O方面，可选方案包括HDF5格式、NumPy原生的`npy`格式以及NumPy `memmap`。这些技术各有优势，在所有场景中没有简单的赢家。当涉及网络I/O时，性能要求在很大程度上影响了技术的选择。为求简单，基于JSON的REST API是一个可行的选择。对于要求高性能的场景，可以考虑gRPC及其衍生技术，如PyArrow。

### 参考文献

- [1] Python软件基金会，Python文档 - 可以被pickle和unpickle的内容，https://docs.python.org/3/library/pickle.html#what-can-be-pickled-and-unpickled，2024。
- [2] Python软件基金会，Python文档 - 生成器表达式，https://docs.python.org/3/reference/expressions.html#generator-expressions，2024。
- [3] Cloudpipe开发团队，Cloudpickle，https://github.com/cloudpipe/cloudpickle，2024。
- [4] 不确定性量化基金会，dill：序列化所有Python对象，https://dill.readthedocs.io/en/latest/，2024。
- [5] Python软件基金会，Python文档 - 对类实例进行pickle，https://docs.python.org/3/library/pickle.html#pickling-class-instances，2024。
- [6] YAML语言开发团队，Yaml不是标记语言（yaml）版本1.2，https://yaml.org/spec/1.2.2/，2024。
- [7] NumPy开发者，NumPy文档 - numpy.lib.format，https://numpy.org/doc/stable/reference/generated/numpy.lib.format.html，2024。
- [8] T. Berners-Lee, R. Fielding, L. Masinter，统一资源标识符（uri）：通用语法，https://datatracker.ietf.org/doc/html/rfc3986，2005。
- [9] B. Pritchard，基组交换api文档 - REST API参考，https://molssi-bse.github.io/basis_set_exchange-apidoc/reference.html#，2024。
- [10] A. Jain, S.P. Ong, G. Hautier, W. Chen, W.D. Richards, S. Dacek, S. Cholia, D. Gunter, D. Skinner, G. Ceder, K.A. Persson，评论：材料项目：加速材料创新的材料基因组方法，APL Materials 1 (1) (2013) 011002，https://doi.org/10.1063/1.4812323，https://pubs.aip.org/aip/apm/article-pdf/doi/10.1063/1.4812323/13163869/011002_1_online.pdf。
- [11] L. Gupta，REST API教程，https://restfulapi.net/，2023年12月。
- [12] Pallets，Flask文档，https://flask.palletsprojects.com/en/latest/，2024。
- [13] S. Ramírez，FastAPI，https://github.com/tiangolo/fastapi。
- [14] JSON-RPC工作组，Json-rpc规范，https://www.jsonrpc.org/specification，2024。
- [15] PySCF开发者，使用Python进行量子化学，https://pyscf.org/，2024。
- [16] Redis Inc，redis-py - Redis的Python客户端，https://redis-py.readthedocs.io/en/stable/，2024。
- [17] Pallets，Flask文档 - 开发服务器，https://flask.palletsprojects.com/en/latest/server/，2024。
- [18] Pallets，Flask文档 - 部署到生产环境，https://flask.palletsprojects.com/en/latest/deploying/，2024。
- [19] Google LLC，Protocol buffers文档，https://protobuf.dev/，2024。
- [20] gRPC作者，基础教程 - Python中gRPC的基本教程介绍，https://grpc.io/docs/languages/python/basics/，2024。
- [21] N. Richardson, I. Cook, N. Crane, D. Dunnington, R. François, J. Keane, D. Moldovan-Grünfeld, J. Ooms, J. Wujciak-Jens，Apache Arrow，arrow：与`Apache` `Arrow`集成，https://arrow.apache.org/docs/r/，2024。
- [22] W. McKinney，介绍apache arrow flight：一个用于快速数据传输的框架，https://arrow.apache.org/blog/2019/10/13/introducing-arrow-flight/，2019。
- [23] Apache软件基金会，Apache arrow文档 - 内存和io接口，https://arrow.apache.org/docs/python/memory.html，2024。
- [24] Apache软件基金会，Apache arrow食谱 - arrow flight，https://arrow.apache.org/cookbook/py/flight.html，2022。
- [25] Dask开发团队，Dask：用于动态任务调度的库，http://dask.pydata.org，2016。
- [26] P. Moritz, R. Nishihara, S. Wang, A. Tumanov, R. Liaw, E. Liang, M. Elibol, Z. Yang, W. Paul, M.I. Jordan, I. Stoica，Ray：一个用于新兴AI应用的分布式框架，见：第13届USENIX操作系统设计与实现研讨会（OSDI 18），USENIX协会，加利福尼亚州卡尔斯巴德，2018，第561–577页，https://www.usenix.org/conference/osdi18/presentation/moritz。

# 第7章 使用云

如果我们需要执行大量的量子化学模拟，这些计算应该在哪里进行？有些人首先想到的可能是使用超级计算机或高性能工作站。除了这些选项，云计算是一个值得考虑的有吸引力的替代方案。

尽管量子化学模拟传统上是在超级计算机上执行的，但值得考虑将云资源作为执行大规模化学模拟的可行替代方案。与通常受配额或空闲资源可用性限制的超级计算机不同，云计算通常提供充足的资源。这种丰富性使得云计算在高通量量子化学模拟中特别有吸引力。此外，云提供了广泛的计算工具和硬件资源，这些可能在超级计算机上无法获得。有些人可能会考虑超级计算机的独特性以及云计算不太可能取代它们。虽然这是事实，但云计算的存在和重大影响不容忽视。我们能做的是将其作为额外的计算资源加以利用。

为了有效利用云计算，我们需要开发与超级计算机所需不同的新概念。特别是，云计算应考虑以下几个技术方面：

- 计算、存储和网络资源位于何处？我们如何访问这些资源？
- 如何配置服务并管理其配置？
- 如何设计工作流并编排工作流中的计算资源？
- 如何在云上调度并行作业并扩展它们？

使用云计算通常需要开发专门的程序。在这些程序中，大量精力用于配置云服务并确保其可用性。这些技术和技能与DevOps的工作更密切相关。虽然DevOps技能不会直接影响算法设计或科学程序的实现，但它们可以显著提高我们的生产力。在本章中，我们将探讨与云计算相关的编程技术。我们不会为每个云服务提供分步教程。相反，我们将介绍一般思路，然后利用AI助手完成剩余的工作。

### 7.1 利用云计算

云计算提供了各种技术和功能来利用计算资源。深入探讨云计算技术的细节超出了本书的范围。在本节中，我们将讨论云计算的基本原理。我们将主要使用Python通过云计算API部署计算任务。

请注意，云计算根据您消耗的资源收费。这不仅包括CPU时间，还包括存储、数据传输、数据库和公共IPv4地址，所有这些都是可计费的资源。特别是，数据传输服务如果不仔细管理，可能会导致意外成本。确保资源在使用后被正确终止非常重要。尽管云计算技术已经发展多年，但目前没有任何云提供商提供足够“智能”的解决方案来有效平衡成本和性能。云计算的一项非凡技能是以有效的方式编排云资源以最小化费用。对于任何给定的问题，很可能存在多种策略和资源组合可以产生相同的结果。如果您期望大量使用云资源，那么彻底查阅云文档是值得的。

#### 7.1.1 云与超级计算机的比较

在云上运行模拟任务与在具有PBS或SLURM队列系统的传统超级计算机上执行它们非常不同。超级计算机提供了一个接近使用单个Linux桌面体验的交互式环境。从这个意义上说，云计算不那么直观。不同的用户体验很大程度上归因于云和传统超级计算机之间的架构差异：

- *数据可访问性。* 传统超级计算机通常提供一个大规模、高性能的全局文件系统，可供所有计算节点访问。在不同节点之间共享数据非常直接。在全局文件系统中操作文件类似于访问本地磁盘上的数据。相比之下，云通常不使用全局文件系统的架构。相反，文件存储在云对象存储中，例如AWS S3或Azure Blob。访问存储在这些位置的文件需要使用特定的工具或API。
- *软件栈。* 传统超级计算机通常在同构环境中提供预装软件，在相同的操作系统下运行。在云中，软件安装在虚拟机（VM）或Docker镜像中。运行时环境可以更灵活、隔离，并且每个软件可以不同。对于特定任务，用户只使用包含必要软件的VM或镜像。
- *作业调度。* 超级计算机利用PBS或SLURM等作业调度系统来管理和确定作业优先级。这些系统在可重用的计算节点上启动作业，这些节点的环境几乎与交互会话中使用的环境相同。云计算平台有自己的作业调度系统。

ing mechanisms. Individual jobs are configured separately and executed within isolated VMs in the cloud.

- *并行执行中的连接性。* 超级计算机可以提供低延迟、高性能的网络，从而实现处理器之间的高效通信。通过 MPI（消息传递接口）在不同进程之间交换数据相对简单。这种级别的连接性在云环境中则不那么直接。

#### 7.1.2 设计工作流

通常，我们需要设计一个工作流来利用云计算资源并管理计算任务。工作流本质上是一系列按特定顺序执行的预定义计算任务。我们可能需要开发一系列 Python 程序来连接工作流的各个组件。

在设计工作流时，应考虑云架构的特性，特别是涉及以下问题：

- 如何访问输入数据？例如，大量的输入数据可以存储在云对象存储中，并通过云存储 API 访问。输入参数可以存储在 GitHub 或 GitLab 中，并通过 HTTP 请求或 Git 操作访问。或者，关键的输入数据可以缓存在 Docker 镜像中。此外，数据库也可以作为提供输入数据的一种选择。
- 输出保存在哪里？云对象存储和数据库是保存结果的两种常见选择。也可以通过远程过程调用（RPC）服务将结果发送给接收方。
- 如何连接工作流的不同组件以及如何在它们之间交换消息？可以利用云对象存储和数据库来交换数据。RPC 通常用于连接不同的服务。
- 计算需要哪些资源？根据不同设备的性能和成本，我们可能需要确定合适的资源组合，包括 CPU 核心数、GPU 卡数、内存大小、临时磁盘空间和网络可访问性。
- 使用哪个 Docker 镜像或虚拟机镜像？镜像中应安装哪些软件或工具，以及如何配置它们？

例如，假设我们需要设计一个工作流，使用密度泛函理论（DFT）为分子生成势能面（PES）。这个工作流涉及两种执行器：分子几何结构生成器和执行 DFT 计算的执行器。如图 7.1 所示，两个执行器按以下方式协调：

1. 几何结构生成器读取分子的初始几何结构，并为 PES 生成一个粗粒度的网格。
2. 几何结构生成器将所有几何结构文件上传到对象存储（例如 AWS S3），假设云提供商是 AWS。
3. 几何结构生成器随后调用云 API 启动多个工作进程来执行 DFT 计算。在每个作业中，元数据（例如几何结构文件的 S3 路径）作为输入提供给 DFT 执行器。
4. 每个 DFT 执行器下载一个几何结构文件，然后执行预定义的 DFT 计算。
5. DFT 执行器将结果上传到 S3 存储，然后通过 RPC 向几何结构生成器发送状态信号。
6. 几何结构生成器根据现有结果在 PES 上创建额外的网格，并返回到步骤 2 继续工作流。或者，如果已生成足够的数据点，它可以选择终止工作流。

这个工作流在资源利用方面表现出以下特点：

- 工作流主要由 CPU 密集型任务组成。
- 对存储空间和 I/O 操作的需求较小。
- 如果所选的 DFT 程序支持使用 GPU 设备，则可以分配 GPU 工作进程。

关于软件栈，为了支持此工作流中定义的任务，我们可以创建一个包含所有必要组件的 Docker 镜像：几何结构生成器、DFT 程序、云管理工具包（例如 `awscli`）以及用于 RPC 服务的某些 Python 库。

为了设计一个完整且健壮的工作流，还有其他事项需要考虑，例如 DFT 计算的容错性、认证方案、工作流重启方案等。为云计算开发工作流类似于开发程序的过程。在将其部署到云上之前，可能需要持续的测试和调试。一旦工作流完全运行起来，在云中重复执行类似的任务就非常方便了。

#### 7.1.3 计算资源

虚拟机（VM），例如 AWS EC2 和 Azure VM，是云平台提供的基本计算资源。执行计算任务最简单的方法是在云虚拟机中交互式地执行计算。为了使运行时环境在每个虚拟机上可重现，我们可以通过预安装常用的软件栈来自定义虚拟机镜像 [1]。此外，我们可以利用块存储来持久化配置文件和数据 [2]。通过结合自定义虚拟机镜像和持久化存储，我们可以轻松地启动具有相同环境的虚拟机进行计算。

为了高效地执行一批计算任务，我们需要一种非交互式的方案来管理计算资源和环境。有几个选项可以考虑。一个选项是使用云平台提供的 *批处理服务*，例如 AWS Batch、Azure Batch 或 Google Batch。另一个选项是使用 *容器化解决方案*，如 AWS ECS、Azure ACS 或 Google GKE。尽管这些云平台的 UI（用户界面）不同，但容器化方法的设计和概念是相似的。下面，我们将以 AWS ECS（弹性容器服务）[3] 为例，演示如何部署容器化的计算任务。

如果你刚刚在 AWS 上注册了一个新账户，你可能需要几个准备步骤来配置基本的云计算环境，包括：

- AWS VPC（虚拟私有云）[4]，这是基础架构，你可以在其中分配虚拟网络、虚拟机和私有存储。
- 子网 [5]，它在 VPC 内提供一系列 IP 地址。
- S3（简单存储服务）[6]，一种提供持久数据存储的对象存储服务。
- ECR（弹性容器注册表）[7]，它提供一个用于托管私有 Docker 镜像的仓库。
- 安全组 [8]，充当防火墙，控制虚拟机的入站和出站网络流量。
- AWS 凭证 [9]，提供登录虚拟机所需的密钥和身份验证。
- IAM（身份和访问管理）角色 [10]，管理访问云中各种服务的权限。

在我们接下来的 DFT PES 计算代码示例中，我们将使用 ECS、S3 存储、ECR 和其他相关服务。使用 AWS Web 控制台配置 S3 服务非常简单，如图 7.2 中的截图所示。我们已经创建了一个名为 `python-qc-3vt1` 的 S3 存储桶以供后续使用。请注意，AWS S3 存储桶名称在 *所有 AWS 账户中是全局唯一的*。例如，存储桶名称 `python-qc` 已经被其他用户使用。因此，我们不能使用 `python-qc` 作为我们项目的存储桶名称。为了确保唯一性，我们添加了后缀 `-3vt1`。在你自己的实现中，你需要选择一个不同的名称。AWS IAM 权限系统很复杂。为简单起见，我们创建了一个具有广泛 AWS 服务访问权限的 IAM 策略，如下所示：

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:*",
                "ecs:*",
                "ecr:*",
                "s3:*",
                "lambda:*",
                "sqs:*"
            ],
            "Resource": "*"
        }
    ]
}
```

请注意，此 AWS IAM 配置不安全。在实际应用中，建议仔细配置 IAM 规则，并将访问权限限制在必要的服务和资源。有关更多详细信息，请查阅 AWS 在线文档。

容器化方法需要一个专门为计算任务设计的 Docker 镜像。假设目标是建立第 7.1.2 节中提到的 DFT PES 工作流，可以创建以下 `Dockerfile`：

## 第7章 与云服务协作

为满足需要GPU加速的场景，基础镜像被设置为`nvidia/cuda:12.0.1-runtime`镜像，该镜像提供了CUDA 12运行时环境。对于DFT计算引擎，我们使用量子化学程序PySCF [11]及其GPU加速变体`gpu4pyscf-cuda12x` [12,13]。安装了`awscli`工具包和`boto3`库，用于管理和与AWS服务交互。`start.sh`脚本负责管理计算和数据传输任务。该脚本实现如下：

```bash
#!/bin/bash
# Set the default time limit to 1 hour
TIMEOUT=${2:-3600}
S3PATH=$1
aws s3 copy $S3PATH/job.py ./
timeout $TIMEOUT python job.py > job.log
aws s3 copy job.log $S3PATH/
```

计算任务在Python程序`job.py`中定义，该程序应由几何生成器服务创建。为防止计算无限期运行，我们使用GNU `timeout`工具对计算施加时间限制。计算结果上传到S3存储。然后我们构建此镜像并将其上传到AWS ECR服务：

```bash
$ aws ecr create-repository --repository-name python-qc/dft-gpu
$ docker build -t 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dft-gpu:1.0 .
$ docker push 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dft-gpu:1.0
```

12位数字`987654321000`只是账户ID的占位符。您应将其替换为您的实际账户ID。

要在AWS ECS上部署计算工作流，首先需要定义一个ECS集群。ECS集群包含虚拟机硬件资源、操作系统、网络配置和各种访问权限的规范。使用`awscli`工具包提供的命令，我们可以建立一个在虚拟机（称为FARGATE模式 [14]）上运行的、具有默认设置的基础集群。

```bash
$ aws ecs create-cluster --cluster-name ecs-basic-cluster
```

FARGATE模式集群足以探索AWS ECS的基本功能。但是，此集群不支持GPU加速。要使用GPU，我们需要在创建ECS集群时为EC2 GPU实例启用ASG（自动扩展组）[15]。建议使用AWS Web控制台（图7.3）配置此类ECS集群。有关ECS集群配置的详细说明，请参阅AWS ECS文档 [3,16]。

![](img/74e895dd743e9154cc4757af34beb267_241_0.png)

假设一个名为`python-qc`且支持GPU的ECS集群已正确配置。下一步是在此ECS集群上创建一个*任务定义*。任务定义就像特定计算任务的模板。它指定了计算资源，如CPU、内存和Docker镜像。任务定义可以在AWS Web控制台上配置。

为简化未来工作的配置过程，我们将改为以编程方式生成和管理任务定义。其思路是使用代码生成技术以及AWS Python SDK `boto3`来管理配置。为提高配置的可读性，我们将其存储为YAML格式。boto3库使用起来很复杂，因为它涉及AWS云的大量API细节。得益于AI工具的进步，不再需要与boto3 API文档苦苦纠缠。配置云计算是一项特别适合AI辅助编程的任务。有大量开源示例可用于云API。AI已在这些示例上进行了有效训练。AI的输出相当准确。

在此，我们利用GPT-4生成一个配置示例，然后可以对其进行修改以满足特定需求。不同的AI编码助手可能会生成不同的代码示例。然而，对于当前任务，这些差异应该不大。我们给GPT的提示是：

```
Create a Python script to register an AWS ECS task definition:
- Use GPU instances on ECS
- Use boto3 library
- Follow the template below
...
config = '''
- ECS configuration in YAML.
- Include docker image, the CPU, memory and other necessary requirements in configuration.
'''
py_config = convert YAML config to Python code
ecs_client = boto3.client('ecs')
response = ecs_client.appropriate_ecs_function(**py_config)
...
```

GPT-4的输出如下：

```python
import boto3
import yaml

# Your YAML configuration for the ECS task
config = '''
taskDefinition:
  family: gpu-task-family
  networkMode: "awsvpc"
  containerDefinitions:
    - name: gpu-container
      image: your-docker-image
      cpu: 1024
      memory: 2048
      resourceRequirements:
        - type: GPU
          value: "1"
requiresCompatibilities:
  - EC2
memory: "4GB"
cpu: "1024"
...

# Convert YAML config to Python dictionary
py_config = yaml.safe_load(config)

# Initialize a boto3 client for ECS
ecs_client = boto3.client('ecs')

# Register the ECS task definition
response = ecs_client.register_task_definition(
    **py_config['task_definition'])
```

虽然可以优化提示以生成改进的代码示例，但我们不会在当前上下文中追求这种优化。上面的代码示例已经足够清晰地说明了boto3 ECS客户端`register_task_definition`函数的参数。生成的YAML配置示例也易于理解。基于此代码示例，我们可以调整某些设置并推导出注册任务定义的脚本，如下所示：

```python
config_tpl = '''
task_definition:
  family: dft-demo
  networkMode: "awsvpc"
  containerDefinitions:
    - name: dft-demo-1
      image: 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dft-gpu:1.0
      cpu: 4
      memory: 2048
      resourceRequirements:
        - type: GPU
          value: "1"
  requiresCompatibilities:
    - EC2
  memory: "4GB"
  cpu: "4"
'''
py_config = yaml.safe_load(config)
ecs_client = boto3.client('ecs')
response = ecs_client.register_task_definition(
    **py_config['task_definition'])
print(yaml.dump(response))
```

如果您之前使用FARGATE模式创建了基础ECS集群，可以从任务配置中删除"resourceRequirements"设置。

通过使用类似的方法，我们可以基于上述任务定义定义可运行的任务并将其提交给ECS。可运行的任务需要使用`run_task`函数。在此，我们省略了GPT-4生成的中间代码示例，仅展示修改后的脚本。

```python
import boto3
import jinja2
import yaml

task_config_tpl = jinja2.Template('''
cluster: python-qc
taskDefinition: dft-demo
count: 1
overrides:
  containerOverrides:
  - name: dft-demo-1
{%- if image %}
    image: {{ image }}
{%- endif %}
    command:
    - /app/start.sh
    - s3://python-qc-3vtl/{{ task }}/{{ job_id }}
    - "{{ timeout or 7200 }}"
    environment:
    - name: JOB_ID
      value: "{{ job_id }}"
    - name: OMP_NUM_THREADS
      value: "{{ threads or 1 }}"
{%- if threads %}
    memory: {{ threads * 2 }}GB
{%- else %}
    memory: 2GB
{%- endif %}
networkConfiguration:
  awsvpcConfiguration:
    subnets:
{%- for v in subnets %}
    - {{ v }}
{%- endfor %}
''')
ec2_client = boto3.client('ec2')
resp = ec2_client.describe_subnets()
subnets = [v['SubnetId'] for v in resp['Subnets']]

config = task_config_tpl.render(
    task='dft-demo', job_id='219a3d6c', threads=2, subnets=subnets)
config = yaml.safe_load(config)

ecs_client = boto3.client('ecs')
resp = ecs_client.run_task(**config)
print(yaml.dump(resp))
```

如果任务成功提交，ECS将启动一个带有GPU设备的EC2虚拟机。然后，它根据任务和任务定义中定义的参数，在虚拟机内执行`docker run`命令。例如，本例中的任务实际上等同于以下`docker run`命令：

```bash
$ docker run --runtime=nvidia-container-runtime \
    -e OMP_NUM_THREADS=2 --cpus 2 --memory 8G \
    987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dft-gpu:1.0 \
    /app/start.sh s3://python-qc-3vtl/dft-demo/219a3d6c 7200
```

ECS任务不仅限于单个运行至完成的作业。我们可以使用ECS工作器来运行Dask、Ray或其他作业调度器。这些调度器可以执行各种类型的任务，简化了配置单个ECS任务的复杂过程。我们将在7.2节探讨这种方法。

#### 7.1.4 云服务间的通信

在此PES工作流中，我们可能希望根据PES计算的进度动态调整几何网格。为此，需要在几何生成器程序和DFT计算任务之间建立交互。几何生成器程序可以先生成PES上的粗粒度网格，然后根据已完成的结果细化网格，而不是一次性生成PES上的所有网格。下面的函数`geometry_on_pes`概述了此功能的原型。

```python
def geometry_on_pes(molecule, pes_params, existing_results=None):
    '''Generates molecule geometry for the important grids on PES

    Arguments:
    - molecule: Molecular formula
    - pes_params: Targets to scan, such as bonds, bond angles.
    ...
    # This function should produce molecule configurations
    # based on the results of accomplished calculations.
    # Here is a fake implementation to demonstrate the functionality.
```

## DFT任务执行器的配置

为了便于与RPC服务器通信，可以将服务器地址作为参数或环境变量提供给DFT任务的Docker容器。基于第7.1.3节中开发的ECS任务，我们进行了一些微调以设置DFT任务：

```python
rpc_config_tpl = jinja2.Template('''
cluster: {{ cluster }}
taskDefinition: {{ task }}
count: 1
overrides:
  containerOverrides:
  - name: {{ task }}-1
    command:
    - /app/start.sh
    - {{ job_path }}
    - {{ timeout or 7200 }}
    environment:
    - name: JOB_ID
      value: "{{ job_id }}"
    - name: RPC_SERVER
      value: "{{ rpc_server }}"
    - name: OMP_NUM_THREADS
      value: "{{ threads }}"
    resourceRequirements:
    - type: GPU
      value: "1"
  cpu: {{ threads }} vcpu
  memory: {{ threads * 2 }}GB
launchType:
  EC2
networkConfiguration:
  awsvpcConfiguration:
    subnets:
    {%- for v in subnets %}
    - {{ v }}
    {%- endfor %}
''')
```

DFT执行器的`start.sh`脚本执行以下操作：

1.  从S3存储中检索先前创建的`job.py`程序。
2.  通过调用`job.py`执行DFT计算。
3.  使用`rpc.py`程序将结果发送到RPC服务器。

`start.sh`的一个可能实现如下所示：

```bash
#!/bin/bash
# Set the default time limit to 1 hour
TIMEOUT=${1:-3600}
S3PATH=$1
aws s3 copy $S3PATH/job.py ./
if (timeout $TIMEOUT python job.py > job.log); then
    aws s3 copy job.log $S3PATH/
    python /app/rpc.py finished job.log
else
    python /app/rpc.py failed job.log
fi
```

`rpc.py`程序充当RPC客户端。它调用几何服务的RPC端点`set_result`来传输消息，例如DFT能量或计算状态，回传给几何服务。下面的代码片段展示了`rpc.py`的基本功能：

```python
from xmlrpc.client import ServerProxy
rpc_server = os.getenv('RPC_SERVER')
job_id = os.getenv('JOB_ID')
status = sys.argv[1]
logfile = sys.argv[2]

def parse_log(logfile):
    '''Reads the log file and finds the energy'''
    log = open(logfile, 'r').read()
    ...
    return energy

with ServerProxy(rpc_server) as proxy:
    if status == 'finished':
        proxy.set_result(job_id, parse_log(logfile))
    else:
        proxy.set_result(job_id, status)
```

RPC通信可以通过REST API实现，如第6章所示。然而，为了简单起见，我们在这里使用Python标准库`xmlrpc`来创建RPC客户端。该客户端需要RPC服务器的地址，该地址存储在环境变量`RPC_SERVER`中。此环境变量在之前的ECS任务中已配置。

## RPC服务器的配置

在RPC服务器和DFT执行器容器之间建立网络通信并非易事。一种方法是将一个端点绑定到RPC服务器，使其可被其他Docker容器访问。该端点可以是一个IP地址、一个可解析DNS的地址，或一个将消息转发到托管RPC服务器的机器的代理。在此示例中，几何服务和DFT执行器被配置为在AWSVPC网络模式[17]下运行。在此网络模式下，所有容器都可以通过IP地址直接相互访问。每个容器实例的IP地址可以通过AWS提供的元数据URI[18]获取。

```python
import os, requests

def self_Ip():
    '''IP address of the current container or EC2 instance'''
    metadata_uri = os.getenv('ECS_CONTAINER_METADATA_URI')
    resp = requests.get(f'{metadata_uri}/task').json()
    return resp['Networks'][0]['IPv4Addresses']
```

为了在RPC服务器上准备DFT任务，我们使用以下模板创建Python脚本`job.py`：

```python
rpc_job_tpl = jinja2.Template('''
import pyscf
from gpu4pyscf.dft import RKS
mol = pyscf.M(atom="""{{ geom }}""", basis='def2-tzvp', verbose=4)
mf = RKS(mol, xc='wb97x').density_fit().run()
''')
```

生成的`job.py`脚本被上传到S3存储中由`job_path`指定的位置，以便远程访问。这些任务准备步骤可以集成到`launch_tasks`函数中，如下所示：

```python
import boto3, hashlib, jinja2, json, yaml
from typing import List, Dict
from concurrent.futures import Future

CLUSTER = 'python-qc'
TASK = 'dft-demo'
RPC_PORT = 5005
s3_client = boto3.client('s3')
ecs_client = boto3.client('ecs')

job_pool: Dict[str, Future] = {}

def launch_tasks(geom_grids, results_path, timeout=7200):
    assert results_path.startswith('s3://')
    ip = self_Ip()

    jobs = []
    for geom in geom_grids:
        job_conf = rpc_job_tpl.render(geom=geom).encode()
        job_id = hashlib.md5(job_conf).hexdigest()
        bucket, key = results_path.replace('s3://', '').split('/', 1)
        job_path = f's3://{bucket}/{key}/{job_id}'
        s3_client.put_object(Bucket=bucket,
                             Key=f'{key}/{job_id}/job.py',
                             Body=job_conf)

        task_config = rpc_config_tpl.render(
            cluster=CLUSTER, task=TASK, job_id=job_id, job_path=job_path,
            rpc_server=f'{ip}:{RPC_PORT}', timeout=timeout, threads=2)
        try:
            ecs_client.run_task(**yaml.safe_load(task_config))
        except Exception:
            pass
        else:
            fut = Future()                    # (1)
            fut._timeout = timeout
            job_pool[job_id] = fut
            jobs[job_id] = fut
    return jobs

def set_result(job_id, result):
    fut = job_pool[job_id]
    fut.set_result(result)            # (2)
```

给定一组分子几何结构，`launch_tasks`函数启动ECS任务，并返回与DFT任务对应的`Future`对象集合。这些DFT任务和几何生成器服务异步运行。为了跟踪DFT任务的结果，我们在第(1)行引入了`Future`对象，它代表未完成的DFT任务的结果。当调用`Future.result()`方法时，异步程序将被阻塞，直到`Future.result()`方法返回结果。第(2)行的`Future.set_result`方法可用于设置结果，它通知`Future`对象解除阻塞状态。`set_result`方法暴露给RPC服务，允许它被DFT工作节点上的RPC客户端远程执行。`Future`对象与`set_result`方法的结合是异步编程中的常用技术，我们将在第10章中更详细地探讨。

## 部署RPC服务器

为了防止`launch_tasks`函数被RPC服务阻塞，我们在后台运行RPC服务器。

```python
from contextlib import contextmanager
from threading import Thread
from xmlrpc.server import SimpleXMLRPCServer

@contextmanager
def rpc_service(funcs):
    """Creates an RPC service in background"""
    try:
        rpc_server = SimpleXMLRPCServer(("", RPC_PORT))
        for fn in funcs:
            rpc_server.register_function(fn, fn.__name__)
        rpc_service = Thread(target=rpc_server.serve_forever)
        rpc_service.start()
        yield
    finally:
        # Terminate the RPC service
        SimpleXMLRPCServer.shutdown(rpc_server)
        rpc_service.join()
```

然后我们开发驱动函数`pes_app`来管理RPC服务器和工作流。此函数在`pes_scan.py`文件中定义。根据已完成的DFT任务的结果，驱动程序可以继续生成下一批计算任务，或在必要时终止PES工作流。

```python
def parse_config(config_file):
    assert config_file.startswith('s3://')
    bucket, key = config_file.replace('s3://', '').split('/', 1)
    config = json.loads(s3_client.get_object(Bucket=bucket, Key=key))
    return config

def pes_app(config_file):
    config = parse_config(config_file)
    molecule = config['molecule']
    pes_params = config['params']
    results_path = config_file.rsplit('/', 1)[0]

    with rpc_service([set_result]):
        # Scan geometry until enough data are generated
        results = ()
        geom_grids = geometry_on_pes(molecule, pes_params, results)
        while geom_grids:
            jobs = launch_tasks(geom_grids, results_path)
            for key, fut in jobs.items():
                try:
                    result = fut.result(fut._timeout)
                except TimeoutError:
                    result = 'timeout'
                results[key] = result
            geom_grids = geometry_on_pes(molecule, pes_params, results)
```

return results

if __name__ == '__main__':
    pes_app(sys.argv[1])
```

RPC服务器程序可以作为任务部署在ECS上。

```
rpc_server_config = '''
family: pes-rpc-server
containerDefinitions:
- name: rpc-server
  image: 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dft-gpu:1.0
  networkBindings:
  - containerPort: 5005
    hostPort: 5005
  command:
  - python
  - pes_scan.py
  - config_file
'''
config = yaml.safe_load(rpc_server_config)
ecs_client.register_task_definition(**config)
```

在此配置中，必须配置`networkBindings`以暴露端口5005（即之前指定的`RPC_PORT`），用于RPC通信。

#### 7.1.5 函数即服务

从零开始在云端开发工作流需要一定的编码工作和云平台专业知识。一旦工作流成功配置，我们可能希望增强其可访问性，使其在未来使用或供其他用户使用时更加便捷。在此，开发一个函数即服务是一个可行的选择，它可以简化与云平台相关的复杂部署流程。该服务可以通过HTTP协议使用RESTful API进行访问。只需发送一个指定分子结构和DFT参数的HTTP请求，即可启动PES扫描任务。

PES扫描服务需要多个组件的协调：

- 一个接收HTTP请求的端点。
- 将HTTP请求转发到后端服务器的中间件。
- 一个处理请求并在AWS ECS上启动PES扫描作业的后端服务器。然后，它在HTTP响应中返回执行结果。

在AWS云平台上，我们可以利用各种AWS组件来实现此服务（图7.5）。AWS API Gateway可以提供一个HTTP端点，并充当代理来转发HTTP请求[19]。AWS Lambda可以作为后端来解析请求，并启动我们在7.1.4节中开发的PES扫描工作流。PES扫描作业的结果可以存储在S3存储中。S3存储的路径在HTTP响应中返回。Lambda处理程序和API Gateway触发器的配置如图7.6–7.9所示。

让我们从AWS Lambda开始这个项目。AWS Lambda是一项无服务器计算服务，使我们能够在无需配置或管理服务器的情况下执行代码。它根据传入的请求自动分配计算资源并执行预定义的函数。在此，我们使用图7.6所示的配置创建一个Lambda函数。我们将此Lambda函数命名为`pes-scan`。此名称将自动应用于其他服务的配置。您可以为此函数选择任何其他名称。如果您选择不同的名称，请务必在后续设置中相应地更新所有`pes-scan`实例。

在AWS Lambda控制台（图7.7）中，我们可以在图7.7的框1中部署以下Python函数处理程序[20]。

```python
import json, hashlib, boto3
s3_client = boto3.client('s3')
ec2_client = boto3.client('ec2')
ecs_client = boto3.client('ecs')

def lambda_handler(event, context):
    # event的数据结构可以在
    # https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html 找到
    method = event['httpMethod']
    if method != 'POST':
        return {'statusCode': 400}

    body = json.loads(event['body'])
    job = body['job']
    if job.upper() != 'PES':
        msg = f'Unknown job {job}'
        results = 'N/A'

    config = json.dumps({
        'molecule': body['molecule'],
        'params': body['params']
    }).encode()
    job_id = hashlib.md5(config).hexdigest()

    resp = ec2_client.describe_subnets()
    subnets = [v['SubnetId'] for v in resp['Subnets']]
    bucket, path = 'python-qc', f'pes-faas/{job_id}'
    s3_client.put_object(Bucket=bucket, Key=f'{path}/config.json', Body=config)
    s3path = f's3://{bucket}/{path}/config.json'
    resp = ecs_client.run_task(
        cluster='python-qc',
        taskDefinition='pes-rpc-server',
        count=1,
        launchType='FARGATE',
        networkConfiguration={'awsvpcConfiguration': {'subnets': subnets}},
        overrides={
            'containerOverrides': [{
                'name': 'rpc-server',
                'command': ['python', 'pes_scan.py', s3path]
            }]
        }
    )
    msg = json.dumps(resp)
    results = f's3://{bucket}/pes-faas/{job_id}/results.log'
    return {
        'statusCode': 200,
        'body': {
            'results': results,
            'detail': msg,
        }
    }
```

此处理程序解码HTTP请求并在ECS上启动PES扫描任务。此外，可以在AWS Lambda控制台的图7.7框3中为Lambda函数配置触发器。API Gateway被分配给触发器，如图7.8框1所示。为简单起见，我们将API Gateway的安全机制设置为Open，这允许网关接受所有请求并将其转发到Lambda函数。请注意，此设置不安全。建议配置身份验证方法以增强服务安全性[21]。通过部署API Gateway触发器，会生成一个HTTP端点。可以通过点击图7.9中的框1来访问此端点，该框指示以下URL：

```
https://d8iah6mwib.execute-api.us-east-1.amazonaws.com/default/pes-scan
```

Lambda函数处理程序需要访问多个AWS服务，包括S3、EC2和ECS的读写权限。我们可以在AWS Lambda控制台中配置Lambda函数的权限，如图7.9所示。有关IAM策略的配置方法，请参阅7.1.3节。在为Lambda函数分配必要的权限后，我们就可以通过API Gateway端点提供PES扫描服务了。以下是使用JSON文档调用HTTP API的示例，该文档指定了分子的几何结构和PES参数：

```python
import requests
molecule = '0 0 0 0; H 0.757 0.587 0; H -0.757 0.587 0'
resp = requests.post(
    'https://d8iah6mwib.execute-api.us-east-1.amazonaws.com/default/pes-scan',
    json={'job': 'pes', 'molecule': molecule, 'params': '0,H'}
)
print(resp.json()['detail'])
```

响应将包含一个S3路径，指示结果的存储位置。
以上示例是FaaS最基本的框架，其中我们省略了许多技术细节。在一个全面的FaaS中，还有更多的工程和可用性问题需要考虑，例如授权、身份验证、网络安全、容错、监控和数据持久性等。尽管如此，这个基本框架可以作为一个起点，您可以从中逐步引入更多功能来增强FaaS的可用性。

### 7.2 分布式作业执行器

在高性能计算环境中，使用PBS和SLURM等作业调度器来分配作业执行的计算资源。虽然适用，但它们在云环境中并不常用。在云环境中，计算节点和存储等资源是按需分配的。每次分配新的计算资源时，重新配置传统的HPC管理系统是不方便的。因此，简单轻量级的作业调度工具在云环境中变得更受欢迎。
要并行执行Python程序，Celery、Dask和Ray是三种流行的分布式执行器，非常适合云计算。这些工具中的每一个都有其独特的特点、优势和适用场景：

#### 7.2.1 Celery

Celery [22] 是一个分布式计算工具，它依赖于消息队列将任务分配到多个计算节点。它易于扩展工作进程以处理大量相似任务。Celery 通常用于处理 Web 应用程序中的后台任务。它也能有效支持量子化学数据生成工作负载。

Dask [23] 是一个专注于大规模数据处理的库。它常被用于在多个计算节点上进行分布式数据分析和数值计算任务。其分布式系统是一个纯 Python 应用程序，不需要任何外部组件（如消息队列或数据库）。Dask 是一个灵活的工作负载分发框架。它不限于预定义函数。Python 函数可以在运行时创建并发送给工作进程执行。

Ray [24] 是一个高性能分布式计算框架。它在分布式任务执行方面与 Dask 有某些相似之处。Ray 项目的亮点在于其与云计算环境的原生集成。它提供了便捷的云资源管理和任务调度能力。除了分发工作负载，Ray 还为分布式系统中的内存共享和并行计算提供了全面的解决方案。如果目标是开发一个不仅仅是卸载工作负载的分布式应用程序，Ray 框架是一个极佳的选择。

分布式作业执行器通常由服务器、客户端、工作进程和其他组件组成。每个组件需要不同的部署策略。服务器和工作进程通常部署在云端。客户端可以安装在本地 Python 环境中。

分布式计算通常与并行计算技术密切相关。在本节中，我们将仅关注分布式作业执行器在云计算环境下的能力和部署。并行程序的设计将在第 10 章探讨。

Celery 中的分布式执行基于生产者-消费者并行计算模型。在此设置中，Celery 客户端充当生产者，将新任务推送到队列中。Celery 工作进程随后从该队列中检索并执行任务。要部署 Celery，我们需要设置一个消息代理来管理任务队列。

Celery 支持多种消息代理，例如 RabbitMQ、Redis 和 Amazon SQS（简单队列服务）。每种消息代理在功能上各有专长，包括安全性、性能、优先级处理、容错性和崩溃恢复。这些考虑对于高并发 Web 应用程序至关重要。然而，对于 DFT 数据生成或其他化学模拟计算等任务，这些代理之间的差异很小，通常都足以满足我们的用例。

让我们选择 Redis 作为代理。可以使用以下命令在本地部署：

```
$ docker run -d -p 6379:6379 redis:7.2
```

我们可以相应地安装带有 Redis 扩展的 Celery 库：

```
$ pip install celery[redis]
```

应用 Celery 的第一步是开发一个 Celery 应用程序。Celery 应用程序本质上是一个 Python 模块，可以在本地和由 Celery 工作进程导入。

```
$ cat dft_app.py
import hashlib
import pyscf
from gpu4pyscf.dft import RKS
from celery import Celery

app = Celery('dft-pes', broker='redis://localhost:6379/0',
             backend='redis://localhost:6379/1')

@app.task
def dft_energy(molecule):
    job_id = hashlib.md5(f'{molecule}'.encode()).hexdigest()
    mol = pyscf.M(atom=molecule, basis='def2-tzvp', verbose=4)
    mf = RKS(mol, xc='wb97x').density_fit().run()
    return job_id, mf.e_tot
```

在创建 Celery 应用程序时，通过关键字 `broker` 指定消息代理，如第 (1) 行所示。它仅作为调度作业的任务队列。为了接收来自远程 Celery 工作进程的输出，需要配置一个数据库后端来存储 Celery 应用程序的结果。Celery [25] 中有几种可用的结果后端选项。为简单起见，我们继续使用 Redis 作为结果后端。Redis 使用 URL 中的数字来标识数据库。不同的数字对应不同的数据库。结果被配置为存储在单独的数据库中，如第 (2) 行所示。

在 Celery 应用程序代码中，我们应该使用装饰器 `@app.task` 来注册任何远程函数，这是 Celery 库的要求。在我们的本地环境中，我们可以导入此应用程序并调用远程函数的 `.delay()` 方法来提交任务。

```
In [1]: from dft_app import dft_energy
results = [
    dft_energy.delay('0 0 0 0; H 0.757 0.5 0; H -0.757 0.5 0'),
    dft_energy.delay('0 0 0 0; H 0.757 0.6 0; H -0.757 0.6 0')]
print(results)
print(results[0].status, results[1].status)
```

```
Out[1]:
[<AsyncResult: 41100ef3-2fed-4809-b8e7-a599b161b5a8>, <AsyncResult: 17271cc9-6aba-4bef-a8ce-544a512f8e9a>]
PENDING PENDING
```

Celery 返回一个 `AsyncResult` 对象来表示远程函数的结果。最初，提交的任务状态为 `PENDING`。这是因为我们尚未为此应用程序部署任何工作进程。

在另一个终端中，我们可以通过执行以下命令启动一个 Celery 工作进程：

```
$ celery --app=dft_app worker
```

由 `--app` 参数指定的应用程序必须是一个 Celery 工作进程可以导入的模块。在此本地设置中，工作进程成功加载了 Celery 应用程序，因为命令是在应用程序程序文件所在的同一目录中执行的。在远程部署工作进程时，应正确安装应用程序以确保其可导入。我们在第 1 章讨论的包分发技术可以用于此目的。

Celery 工作进程从消息代理检索任务并将结果发送到后端数据库。我们可以通过 `AsyncResult` 对象访问运行状态、错误消息和结果。

```
In [2]: print(results[0].get())
        print(results[1].status)
Out[2]:
['2bb88ae9b074ca2c190ac9969b4e7397', -76.43283440169702]
SUCCESS
```

此示例说明了 Celery 的基本用法，这对于当前的数据生成任务已经足够。为了高效处理大量任务，我们计划在 AWS 云上部署 Celery 工作进程。我们将使用 AWS ECS 启动 Celery 工作进程，并使用 AWS SQS 作为代理。我们选择 SQS 而不是部署独立的消息队列，因为 SQS 可以从本地机器方便地访问。这消除了 Celery 客户端访问消息队列所需的复杂网络配置。

尽管易于访问，但使用 AWS SQS 面临不同的限制。Celery 不支持 SQS 作为结果存储的后端。一个替代解决方案是使用其他 AWS 数据库服务作为结果后端。为简单起见，我们将只把结果上传到 AWS S3 存储。`dft_app.py` 中的 Celery 对象和任务函数相应地进行了修改：

```
import tempfile
import pyscf
from gpu4pyscf.dft import RKS
from celery import Celery
import boto3

app = Celery('dft-pes', broker='sqs://')
s3 = boto3.client('s3')

@app.task
def dft_energy(molecule, s3_path):
    output = tempfile.mktemp()
    mol = pyscf.M(atom=molecule, basis='def2-tzvp',
                  verbose=4, output=output)
    mf = RKS(mol, xc='wb97x').density_fit().run()
    bucket, key = s3_path.replace('s3://', '').split('/', 1)
    s3.upload_file(output, bucket, key)
```

下一步是为 Celery 工作进程配置 AWS ECS。这类似于我们在第 7.1.3 节讨论的过程。我们需要创建一个 Docker 镜像并将其上传到 AWS ECR。Docker 镜像的 Dockerfile 指定如下：

```
FROM nvidia/cuda:12.0.1-runtime-ubuntu22.04

RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir pyscf gpu4pyscf-cuda12x boto3 celery[sqs]

COPY dft_app.py /app/
WORKDIR /app
CMD ["celery", "-A", "dft_app", "worker", "--loglevel=info"]
```

此 Docker 镜像标记为 python-qc/celery-dft:1.0。

```
$ aws ecr create-repository --repository-name python-qc/celery-dft
$ docker build -t 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/celery-dft:1.0 .
$ docker push 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/celery-dft:1.0
```

然后我们使用新的 Docker 镜像注册一个 ECS 任务定义。

```
config = yaml.safe_load('''
family: celery-gpu-worker
networkMode: awsvpc
containerDefinitions:
- name: celery-worker
  image: 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/celery-dft:1.0
  environment:
```

#### 7.2.1 Celery

```yaml
- name: OMP_NUM_THREADS
  value: "4"
runtimePlatform:
  cpuArchitecture: X86_64
  operatingSystemFamily: LINUX
cpu: 4 vcpu
memory: 8GB
''')
ecs_client = boto3.client('ecs')
resp = ecs_client.register_task_definition(**config)
print(yaml.dump(resp))
```

然后我们创建ECS任务来启动Celery工作进程。

```python
ec2_client = boto3.client('ec2')
resp = ec2_client.describe_subnets()
subnets = [v['SubnetId'] for v in resp['Subnets']]

config = yaml.safe_load('''
cluster: python-qc
taskDefinition: celery-gpu-worker
count: 2
overrides:
  containerOverrides:
  - name: celery-worker
    environment:
    - name: AWS_ACCESS_KEY_ID
      value: xxxxxxxxxxxxxxxx
    - name: AWS_SECRET_ACCESS_KEY
      value: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
    resourceRequirements:
    - type: GPU
      value: "1"
networkConfiguration:
  awsvpcConfiguration:
    subnets: []
'''.format(subnets))

ecs_client = boto3.client('ecs')
resp = ecs_client.run_task(**config)
print(yaml.dump(resp))
```

如果需要更多计算资源，可以修改配置中的`count`字段来调整ECS工作进程的数量。在ECS任务配置中，环境变量`AWS_ACCESS_KEY_ID`和`AWS_SECRET_ACCESS_KEY`被配置为提供*AWS访问凭证*[26]，这是Celery工作进程访问SQS和S3所必需的。至关重要的是，避免将AWS访问凭证直接硬编码到应用程序的源代码或Dockerfile中，因为它们可能会被公开访问。

现在，我们已准备好加载修改后的`dft_app.py`并在AWS云中运行DFT计算任务。

```python
In [3]: from dft_app import dft_energy
results = [
    dft_energy.delay('0 0 0 0; H 0.757 0.5 0; H -0.757 0.5 0'),
    dft_energy.delay('0 0 0 0; H 0.757 0.6 0; H -0.757 0.6 0')]
print(results)

Out[3]:
[<AsyncResult: 32f68705-04f8-483c-83eb-45bf2622ced3>, <AsyncResult: 5833cf35-7fd2-4d7d-9ef2-f9elacd4579a>]
```

请注意，Celery工作进程在完成所有计算任务后不会自动关闭。要终止Celery工作进程，我们可以使用

```bash
aws ecs stop-task
```

命令通过CLI停止相应的ECS任务，或者通过Web控制台删除已分配的资源。不要忘记这个清理步骤，否则您将为ECS计算资源持续付费。可以实现监控任务队列状态并在完成后自动终止Celery工作进程的功能。然而，实现此功能需要协调多个AWS云服务，这超出了Python编程的范围。我们将在本书中不涉及此主题。

如本例所示，使用Celery通常并不复杂。如果我们有大量类似的计算任务需要执行，Celery是批处理的绝佳选择。

让我们简要总结一下在分布式计算中使用Celery的优势和劣势。Celery具有以下优点：

-   高效批量执行大量预定义作业，例如数据生成任务。
-   响应迅速。只要Celery工作进程处于活动状态，它们就可以重复执行任务。新任务仅在从消息代理获取输入变量时产生少量开销。
-   得益于消息队列架构，Celery对工作进程故障具有弹性。如果任何工作进程崩溃，未完成的任务可以被其他工作进程接管并继续执行。

Celery的缺点包括：

-   Celery使用JSON序列化来编码任务参数和结果。因此，通用的Python对象不能用作任务的输入参数。如果我们需要分发通用的Python函数或对象，可以考虑使用其他分布式执行器，例如`dask.distributed`。
-   没有对云部署的原生支持。部署Celery需要一定的专业知识和云架构知识。
-   扩展工作进程不是自动的。
-   Celery没有内置的监控器来方便地跟踪和管理任务状态。该包仅提供一个用于监控任务的CLI工具。要通过GUI管理Celery任务，需要第三方库，例如Flower [27]。

#### 7.2.2 Dask

Dask提供了`dask.distributed`模块，用于在Dask集群上进行分布式计算。Dask集群由一个调度器和若干个工作进程组成，如图7.10所示。要安装Dask分布式执行器所需的组件，我们可以执行

```bash
$ pip install dask distributed bokeh
```

这里，`distributed`包提供了管理Dask集群所需的工具，`bokeh`提供了一个可视化仪表板来监控Dask集群的状态。

![Dask集群的架构。](img/74e895dd743e9154cc4757af34beb267_264_0.png)

**图7.10**
Dask集群的架构。

让我们首先在本地环境中探索`dask.distributed`的功能。我们可以通过运行两个命令来启动一个Dask集群：

```bash
$ dask scheduler
$ dask worker localhost:8786
```

命令`dask-scheduler`初始化Dask集群的调度器。命令`dask-worker`启动工作进程。一旦Dask集群初始化完成，dask-scheduler就充当服务器。然后我们可以创建一个Client来连接到调度器。Dask客户端的`.submit()`方法可用于将计算任务卸载到Dask工作进程。此操作返回一个`Future`对象，它代表分布式任务的待处理结果。这个`Future`对象提供了与Python内置的`concurrent.futures.Future`类类似的功能。此外，Dask客户端提供了一个快捷方法`.gather()`来快速检索计算结果。

```python
import pyscf
from dask.distributed import Client

client = Client('localhost:8786')

def dft_energy(molecule):
    mol = pyscf.M(atom=molecule, basis='def2-tzvp', verbose=4)
    mf = mol.RKS(xc='wb97x').density_fit().run()
    return mf.e_tot

molecules = ['0 0 0 0; H 0.757 0.5 0; H -0.757 0.5 0',
             '0 0 0 0; H 0.757 0.6 0; H -0.757 0.6 0']
results = [client.submit(dft_energy, x) for x in molecules]
print(client.gather(results))
```

默认情况下，启动调度器会自动在同一台机器的8787端口上提供一个`bokeh`仪表板。在本地设置中，可以通过以下地址访问该仪表板：

```
http://localhost:8787/status
```

我们可以使用此仪表板来监控Dask集群的状态。

接下来，让我们研究如何在云中部署Dask集群。部署Dask集群调度器和Dask工作进程可能涉及不同的配置。Dask调度器需要能够被我们本地设备上运行的Client访问，可以通过其公共IP地址或代理。通过公共IP地址进行数据传输会产生费用。为避免通过公共IP地址进行数据传输，工作进程和调度器之间的通信可以通过内部网络进行。

如果我们使用ECS部署Dask调度器，将需要额外的网络配置以确保Dask调度器的可访问性。为简单起见，我们可以启动一个EC2实例来托管Dask调度器。一个EC2实例可以同时拥有公共和私有IP地址。¹ 在EC2实例中安装包括`dask`、`distributed`和`bokeh`在内的必要包后，我们可以像在本地环境中一样启动`dask-scheduler`。

另一方面，对于Dask工作进程，我们仍然可以利用容器化服务。类似于Celery的ECS部署方法，我们可以使用以下`Dockerfile`创建一个Docker镜像`python-qc/dask-dft:1.0`：

¹ 暴露公共IP地址可能带来安全风险。建议配置EC2实例的防火墙（安全组），仅允许来自受信任IP地址的连接。

```dockerfile
FROM nvidia/cuda:12.0.1-runtime-ubuntu22.04
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir gpu4pyscf-cuda12x boto3 dask distributed
```

Dask工作进程的ECS任务定义与Celery工作进程的基本相同，可以在此处重用。

一个ECS工作进程可能会被分配多个IP地址。为确保Dask工作进程连接到私有地址，我们应在启动`dask-worker`命令时指定该地址。此地址可以从AWS Web控制台获取，或通过`boto3`库获取。然后我们覆盖任务定义中的`image`和`command`，从而得到以下用于启动Dask工作进程的ECS任务配置：

```python
ec2_client = boto3.client('ec2')
resp = ec2_client.describe_subnets()
subnets = [v['SubnetId'] for v in resp['Subnets']]
private_ip = ec2_client.describe_instances(
    Filters=[{'Name': 'tag:Name', 'Values': ['dask-server']}]
)['Reservations'][0]['Instances'][0]['PrivateIpAddress']

config = yaml.safe_load('''
cluster: python-qc
taskDefinition: celery-gpu-worker
count: 2
overrides:
  containerOverrides:
  - name: dask-gpu-worker
    image: 987654321000.dkr.ecr.us-east-1.amazonaws.com/python-qc/dask-dft:1.0
    command:
    - dask-worker
    - "{0}:port"
    resourceRequirements:
    - type: GPU
      value: "1"
networkConfiguration:
  awsvpcConfiguration:
    subnets: [1]
'''.format(private_ip, subnets))
ecs_client = boto3.client('ecs')
resp = ecs_client.run_task(**config)
print(yaml.dump(resp))
```

## 第7章 云端实践

与Celery相比，Dask分布式解决方案的一个主要优势在于它支持通用的Python函数和对象（需满足一定的序列化约束，如第6章所述）。然而，在云端部署Dask分布式系统较为复杂。此外，与Celery面临的自动扩展问题类似，在云环境中管理Dask工作节点并对其进行扩缩容也相对不便。

#### 7.2.3 Ray

Ray更准确地说是一个分布式执行框架，而不仅仅是一个分布式任务执行器。它专为构建和运行可扩展的分布式应用而设计。它还提供了可扩展的工具包，用于开发分布式机器学习应用。

当Ray用作分布式任务调度器时，其功能与Dask有一定重叠。它可以将一个通用的Python函数卸载到远程工作节点上执行。Ray的一个关键优势是它原生集成了各种云平台，如AWS、GCP、Azure和阿里云。Ray允许用户管理一个用于分布式计算的集群，而无需具备广泛的云专业知识。

一个Ray集群由一个头节点和若干个工作节点组成，如图7.11所示。与Dask在每个节点上运行一个简单服务不同，Ray采用了更复杂的架构。在每个节点上，Ray运行多个服务，用于通信、作业调度、分布式存储等功能。头节点还额外运行一个自动扩展服务，可以根据工作负载自动扩展工作节点。部署这些复杂的服务不需要手动逐步设置。通过指定一个简洁的集群配置，Ray可以自动在云端配置虚拟集群，包括所有必要的网络连接、消息队列、调度器、存储、自动扩展器以及Ray所需的其他云服务。

![Ray集群的架构。](img/74e895dd743e9154cc4757af34beb267_267_0.png)

图7.11
Ray集群的架构。

Ray包集成了分布式计算功能和集群管理能力。Ray集群的管理可以在本地操作。

以AWS云为例，要在AWS云上部署Ray集群，应安装以下软件包：

```
$ pip install -U ray[default,aws] boto3
```

需要`boto3`库，因为Ray依赖此库来访问AWS API。
要将计算任务卸载到Ray集群，我们需要准备并提交一个Ray作业。一个Ray作业通常由以下组件构成：

- 用于分发的函数。这些函数使用`@ray.remote`装饰器进行注解。该装饰器为它们添加了`.remote()`方法。
- 调用这些函数的`.remote()`方法以生成`Future`对象。
- 为确保完成，使用`ray.get`函数检索`Future`对象的结果。

以下是适用于前述DFT计算任务的Ray作业示例。

```
$ cat dft_job.py
import pyscf
import ray

@ray.remote
def dft_energy(molecule):
    mol = pyscf.M(atom=molecule, basis='def2-tzvp', verbose=4)
    mf = mol.RKS(xc='wb97x').density_fit().run()
    return mf.e_tot

molecules = ['0 0 0 0; H 0.757 0.5 0; H -0.757 0.5 0',
             '0 0 0 0; H 0.757 0.6 0; H -0.757 0.6 0']
futures = [dft_energy.remote(x) for x in molecules]
print(ray.get(futures))
```

要体验Ray作业的基本用法，我们可以先运行以下命令在本地环境中启动一个Ray集群：

```
$ ray start --head
```

根据输出中显示的说明，我们可以使用以下命令提交Ray作业：

```
$ export RAY_ADDRESS='http://127.0.0.1:8265'
$ ray job submit --working-dir . -- python3 dft_job.py
```

双破折号`--`符号是一个分隔符，用于将Ray选项与要远程执行的作业命令分开。`working-dir`是一个本地目录，我们可以将作业脚本和必要的输入数据放在此处。

请注意`--working-dir`路径，这常常是一个混淆点。云环境没有像HPC那样的共享文件系统。我们本地开发的脚本文件（如`dft_job.py`）不会自动在工作节点上可访问。为了解决文件共享问题，命令

```
ray job submit
```

会将`working-dir`复制到工作节点上。作业命令（例如我们示例中的`python3 dft_job.py`）在此目录内执行。因此，我们应*避免在作业命令中使用特定于本地机器的绝对路径*。此外，我们需要限制存储在`working-dir`中的数据量。发送大量数据可能导致Ray作业提交过程中的文件传输错误。

如果我们的作业需要大型库或大量输入数据，如何将它们传输到Ray工作节点？

一种方法是在`working-dir`内创建一个脚本，该脚本安装所需的库并从云对象存储下载必要的数据。此脚本可以在运行主计算任务之前执行。

或者，可以在Ray集群部署期间在工作节点上预安装库或数据。这些数据准备命令可以在集群配置中指定，这将在后续讨论中更清晰。

让我们继续在AWS上设置Ray集群。以下是AWS上Ray集群的示例配置，我们已将其保存在名为`config.yaml`的YAML文件中。

```
cluster_name: dft-ray

provider:
  type: aws
  region: us-east-1
  availability_zone: us-east-1a

available_node_types:
  ray.head.default:
    node_config:
      InstanceType: m5.xlarge
      ImageId: ami-080e1f13689e07408 # Ubuntu 22.04
  ray.worker.default:
    max_workers: 3
    node_config:
      InstanceType: p3.2xlarge # GPU实例
      ImageId: ami-0b54855df82eef3a3 # 带深度学习工具的Ubuntu 22.04

setup_commands:
- sudo apt install -y python3-pip
- pip install ray[default] boto3 pyscf gpu4pyscf-cuda12x
```

此配置指定了几个关键设置：

- 资源在AWS云平台上配置，如`provider`字段所示。
- 配置了自动扩展方案，允许启动一个头节点和最多三个工作节点。
- 配置指定了每个节点的EC2实例类型和操作系统。我们可以在AWS市场中搜索公共操作系统镜像，或使用我们自己创建的自定义镜像。在此示例中，`ImageId: ami-0b54855df82eef3a3`是一个公共深度学习镜像，预装了CUDA 12驱动程序和运行时工具。
- `setup_commands`字段指定了节点启动后要运行的初始化命令。这允许安装新软件包和准备数据。在此阶段安装的软件必须与操作系统镜像提供的CUDA工具包兼容。

Ray集群配置中还有更多自定义选项，例如磁盘大小、自动扩展策略等。有关更多配置选项，您可以参考Ray文档[28]或Ray源代码中可用的集群配置示例。

定义集群配置后，我们可以使用`ray up`命令创建或更新集群。

```
$ ray up -y config.yaml
```

所有计算完成后，可以使用以下命令关闭Ray集群：

```
$ ray down -y config.yaml
```

执行此命令时，Ray会向云平台发送请求，以释放和清理其已分配的资源。但是，此命令不会完全跟踪这些请求的成功情况。为防止潜在的资源浪费和意外账单，建议登录Web控制台并手动验证每个资源的状态。

### 总结

在本章中，我们简要展示了在云端设计和实现量子化学模拟工作流的过程。我们利用容器化的云服务提供计算资源，并利用对象存储服务进行数据交换。在配置云服务时，我们选择通过调用它们的API。这种方法与Python模板技术相结合。虽然我们使用AWS云来演示此过程，但类似的方法也可应用于其他云平台。

基于云计算知识，我们探索了几种分布式作业执行器，包括Celery、Dask和Ray库。我们展示了如何在云上部署它们，以及如何使用它们远程执行计算任务。值得注意的是，Ray与云环境展现出卓越的集成性，使其成为云计算的便捷选择。

在云程序开发过程中，我们利用了AI编码助手，特别是GPT-4模型，为计算任务和配置程序提供原型。然后，我们基于AI生成的原型完善了功能。云计算世界依然复杂。相关工具和技术发展迅速。使用AI辅助开发云程序是适应这种情况的非常有效的方法。

### 参考文献

- [1] Amazon Web Services, Amazon machine images (AMIs), https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html, 2024.
- [2] Amazon Web Services, Amazon EBS volumes, https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes.html, 2024.
- [3] Amazon Web Services, What is Amazon elastic container service?, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html, 2024.
- [4] Amazon Web Services, What is Amazon VPC?, https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html, 2024.
- [5] Amazon Web Services, How Amazon VPC works, https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html, 2024.
- [6] Amazon Web Services, Get started with Amazon S3, https://docs.aws.amazon.com/AmazonS3/latest/userguide/GetStartedWithS3.html, 2024.
- [7] Amazon Web Services, Moving an image through its lifecycle in Amazon ECR, https://docs.aws.amazon.com/AmazonECR/latest/userguide/getting-started-cli.html, 2024.
- [8] Amazon Web Services, Control traffic to your AWS resources using security groups, https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html, 2024.
- [9] Amazon Web Services, Configuration and credential file settings, https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html, 2024.
- [10] Amazon Web Services, IAM roles, https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html, 2024.
- [11] The PySCF Developers, Quantum chemistry with Python, https://pyscf.org/, 2024.
- [12] R. Li, Q. Sun, X. Zhang, G.K.-L. Chan, Introducing GPU-acceleration into the Python-based simulations of chemistry framework, arXiv:2407.09700, https://arxiv.org/abs/2407.09700, 2024.
- [13] X. Wu, Q. Sun, Z. Pu, T. Zheng, W. Ma, W. Yan, X. Yu, Z. Wu, M. Huo, X. Li, W. Ren, S. Gong, Y. Zhang, W. Gao, Enhancing GPU-acceleration in the Python-based simulations of chemistry framework, arXiv:2404.09452, https://arxiv.org/abs/2404.09452, 2024.
- [14] Amazon Web Services, Aws fargate for Amazon ECS, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html, 2024.
- [15] Amazon Web Services, What is Amazon EC2 Auto Scaling?, https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html, 2024.
- [16] Amazon Web Services, Amazon ECS task definitions for GPU workloads, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-gpu.html, 2024.
- [17] Amazon Web Services, Amazon ECS task networking options for the EC2 launch type, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking.html, 2024.
- [18] Amazon Web Services, Amazon ECS task metadata endpoint version 3, https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-metadata-endpoint-v3.html, 2024.
- [19] Amazon Web Services, Tutorial: create a REST API with a Lambda proxy integration, https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-create-api-as-simple-proxy-for-lambda.html, 2024.
- [20] Amazon Web Services, Define Lambda function handler in Python, https://docs.aws.amazon.com/lambda/latest/dg/python-handler.html, 2024.
- [21] Amazon Web Services, Authenticating using an API gateway method, https://docs.aws.amazon.com/transfer/latest/userguide/authentication-api-gateway.html#authentication-custom-ip, 2024.
- [22] A. Solem, contributors, Celery - distributed task queue, https://docs.celeryq.dev/en/stable/, 2024.
- [23] Dask Development Team, Dask: library for dynamic task scheduling, http://dask.pydata.org, 2016.
- [24] P. Moritz, R. Nishihara, S. Wang, A. Tumanov, R. Liaw, E. Liang, M. Elibol, Z. Yang, W. Paul, M.I. Jordan, I. Stoica, Ray: a distributed framework for emerging AI applications, in: 13th USENIX Symposium on Operating Systems Design and Implementation (OSDI 18), USENIX Association, Carlsbad, CA, 2018, pp. 561–577, https://www.usenix.org/conference/osdi18/presentation/moritz.
- [25] A. Solem, contributors, Celery documentation - backends and brokers, https://docs.celeryq.dev/en/stable/getting-started/backends-and-brokers/index.html, 2024.
- [26] Amazon Web Services, Environment variables to configure the AWS CLI, https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html, 2024.
- [27] M. Movsisyan, Flower documentation, https://flower.readthedocs.io/en/latest/, 2024.
- [28] The Ray Team, Ray documentation - cluster yaml configuration options, https://docs.ray.io/en/latest/cluster/vms/references/ray-cluster-configuration.html#cluster-config, 2024.

# 第8章
## 外部语言接口

在Python项目中，存在多种需要集成用不同编程语言编写的代码或库的场景。对于计算密集型任务，某些功能可以用C或C++等编程语言开发以优化性能。在其他情况下，项目可能需要利用用编译语言开发的现有库，这些库用Python重写可能不切实际。因此，我们需要一个接口来执行用外部编程语言开发的函数。

开发此类接口有多种选择。从技术上讲，它们可以分为两类：进程间通信（IPC）和同一内存空间内的函数调用。

在IPC的情况下，Python程序和用外部语言编写的程序可以通过文件、消息传递或共享内存进行通信。然而，IPC接口往往具有相对较高的开销。同一内存空间内的函数调用可以避免与IPC相关的开销和复杂性。这种方法通常通过Python/C API实现，是首选方法。

开发外部语言接口需要考虑几个技术方面。其中一些技术考虑与底层编译编程语言甚至操作系统的特性有关。在阅读本章时，您将找到以下问题的答案：

- Python与其他语言的数据类型有何不同？
- 如何在Python包内编译扩展？此外，如何利用CMake在Python包内编译C/C++库？
- 如何检查和管理Python扩展的外部库的运行时依赖？
- 是否有工具可以自动实现Python与编译语言之间的接口，而不是手动使用Python/C API？
- 如何在不实现Python/C API代码的情况下直接从Python调用C函数？
- 开发Python与Fortran之间接口的方法有哪些？

### 8.1 进程间通信接口

当通过IPC将Python与外部库连接时，本质上需要解决两个问题：

1. 如何执行外部库？
2. 如何在Python和外部库之间交换数据？

大多数传统的量子化学程序可以使用shell命令执行。为了与这些程序交互，Python中的函数`os.system`和`os.popen`提供了执行shell命令的基本功能。然而，一个更强大的选择是内置的`subprocess`模块，它提供了更好的控制和错误处理。特别是，我们建议使用此模块中的`subprocess.check_call`或`subprocess.check_output`函数。这些函数允许执行shell命令，同时捕获和管理过程中可能发生的任何异常。`subprocess`函数可以在shell模式或直接模式（不启动shell）下执行命令。通常建议在直接模式下执行命令。在此模式下，命令应作为分隔的字符串列表提供，如下例所示：

```
try:
    cmd = 'pyldd chap01/pyldd'
    output = subprocess.check_output(cmd.split())
    print(output.decode())
except subprocess.CalledProcessError as e:
    print(e.returncode)
    print(e.cmd)
    print(e.output.decode())
    print(e.stderr)
```

在此IPC接口中，Python和外部库之间的通信通常是基于文件的。这种方法涉及向Python脚本和外部库都可访问的临时文件写入和读取。我们如何管理用于数据交换的临时文件？计算后将临时文件留在磁盘上通常是不可取的。为确保它们在使用后被清理，`tempfile`模块提供了管理临时文件的功能。

如果使用单个临时文件作为外部程序的输入文件，我们可以使用`tempfile.NamedTemporaryFile`类创建该文件。此临时文件在关闭时会自动删除。执行外部程序时，`subprocess.check_call`函数应放置在`NamedTemporaryFile`上下文中，如下例所示：

```
In [1]: with tempfile.NamedTemporaryFile(mode='w', dir='.') as f:
            print(f.name)
            f.write('hello')
            f.flush()
```

subprocess.check_call(['cat', f.name])
print(os.path.exists(f.name))
Out[1]:
/home/ubuntu/tmpzpt80qxt
hello
False

请注意，写入`NamedTemporaryFile`是缓冲的。其内容可能不会立即对外部程序可见。因此，在执行外部shell命令之前，需要调用`flush`方法以确保所有数据都已同步到文件中。

默认情况下，`NamedTemporaryFile`创建的临时文件存储在环境变量`TMPDIR`指定的目录中。要更改这些文件的存储位置，我们可以调整`dir`关键字参数。`NamedTemporaryFile`的默认操作模式是二进制模式，只允许写入`bytes`（或`bytearray`）对象。为了能够写入文本字符串，在本示例中我们将文件操作模式更改为文本模式。

对于涉及多个临时文件的场景，`TemporaryDirectory`类提供了一个便捷的解决方案。该类创建一个临时目录，该目录在退出`with`上下文时会自动删除。

```
In [2]: with tempfile.TemporaryDirectory() as tmpdir:
        input_file = f'{tmpdir}/input.dat'
        print(input_file)
        subprocess.call(..., cwd=tmpdir)
        ...
        print(os.path.exists(input_file))
Out[2]:
/tmp/tmpvczd6f5c/input.dat
False
```

### 8.2 C/C++ 接口

C和C++常用于开发Python扩展。Python拥有原生的C API，允许将C和C++代码集成到Python项目中。这使得Python能够在相同的内存空间中以最小的开销调用C/C++函数。开发扩展时需要考虑的一个重要方面是Python与C/C++之间数据类型的差异。此外，必须正确配置编译设置和构建系统。

#### 8.2.1 数据类型与类型转换

整数和浮点数等基本数据类型可以轻松地在Python和C/C++之间映射。然而，数据结构或类没有直接的映射关系。Python的数据类型限制较少，通常比C/C++中的数据类型更容易操作。C/C++中数据类型施加的约束可能会影响接口的设计，甚至影响算法。跨两种语言管理数据类型可能需要重新设计数据结构，并在接口中添加用于内存管理的额外代码。下面，我们将探讨与Python量子化学程序扩展相关的数据类型。

##### 8.2.1.1 整数

C/C++有多种整数类型，用于表示不同范围的数字。`long long`类型是64位整数。它可以表示范围在$[-2^{63}, 2^{63} - 1]$内的数字。64位整数是NumPy库中使用的最大且默认的整数类型。此外，NumPy还提供了`np.int32`、`np.int16`和`np.int8`，它们分别对应于C中的标准32位`int`、`int16_t`和`int8_t`类型。

对于大整数，Python可以处理任意大的数字。C/C++没有原生的数据类型支持任意大的数字。因此，在将Python整数传递给C函数之前，可能需要进行额外的检查以确保数据范围。

关于Python的`bool`类型，`bool`可以映射到C中的任何整数。NumPy中的`np.bool_`是一个单字节数据类型。它与C++中的`std::boolean`、`Bool_`类型或C中的`int8_t`类型兼容。

##### 8.2.1.2 浮点数

Python的`float`是双精度（64位）浮点类型，与C中的`double`类型完全兼容。它也是NumPy库中的默认浮点类型，称为`np.float64`。NumPy还提供32位和128位浮点类型，分别是`np.float32`和`np.float128`。它们可以映射到C中的单精度类型`float`和四精度类型`__float128`。请注意，C中的`long double`类型保证其精度至少与`double`类型相同或更高。然而，它不一定能满足`float128`的精度要求。`long double`的精度取决于平台。因此，`long double`不应被用来表示128位精度数据。

16位浮点类型（半精度）因其性能和内存效率优势，在机器学习应用中被广泛使用。然而，16位浮点数有两种不兼容的格式：IEEE标准半精度格式和Brain Floating Point格式（bfloat16），如图8.1所示。NumPy中的`np.float16`类型采用IEEE 754标准的半精度浮点数。此外，PyTorch和Tensorflow等机器学习库也支持`bfloat16`类型。

数据类型`std::float16_t`和`std::bfloat16_t`是在相对较新的C++标准中引入的。不幸的是，这些类型在C语言标准中没有明确规定。半精度类型的支持可能在不同C和C++编译器中并不广泛或一致。在GCC [1]和Clang [2]中使用`float16`类型需要额外的编译标志。`bfloat16`类型仅在某些硬件平台上可用。在为Python开发C/C++扩展时使用半精度浮点数必须谨慎，因为它可能涉及平台和编译器相关的问题。

![图 8.1 IEEE浮点数（float16）与Brain浮点数（bfloat16）。](img/74e895dd743e9154cc4757af34beb267_277_0.png)

##### 8.2.1.3 字符串

字符串类型在Python、C和C++中的规范非常不同。Python字符串以Unicode编码，而C字符串表示为以`NUL`字符（\0）结尾的`char`数组。因此，在C或C++函数中直接操作Python字符串是不可行的。只有Python的`bytes`或`bytearray`对象与C中的`char`类型兼容。要在C/C++中操作Python字符串，可以使用`.encode()`和`.decode()`方法在Unicode和`bytes`之间进行转换。

```
a_str = 'py-str'
b_obj = a_str.encode()  # 将字符串转换为bytes
a_str = b_obj.decode()  # 将bytes转换为字符串
```

对于NumPy数组中的字符串，我们可以使用`.astype()`方法将数组中的所有字符串转换为bytes，反之亦然 [3]。

```
str_arr = np.array(['py-str', 'xyz'])
b_arr = str_arr.astype(bytes)  # 将数组中的所有字符串转换为bytes
str_arr = b_arr.astype(str)  # 将所有bytes转换为字符串对象
```

转换`.astype(bytes)`会生成一个由`bytes`对象组成的数组。该数组`b_arr`的步长等于`str_arr`数组中最长字符串的大小。较短的字符串在末尾填充`0`以匹配最长字符串的长度。因此，`b_arr`中的每个元素都具有相同的大小，对应于`b_arr.itemsize`。值得注意的是，数组中的字符串元素没有终止的`NUL`字符。C字符串函数如`strcpy`和`strcmp`不适用于单个元素。在C函数中处理`b_arr`时，我们可以以`b_arr.itemsize`为步长遍历数据以访问每个元素。`b_arr`的`.dtype`属性显示一个符号，例如`|S6`。它表示数组元素是长度为6字节的bytes对象。

Python字符串与C或C++字符串之间的转换可以通过Python/C API或C++的`std::string`构造函数实现：

```c
#include <Python.h>
// 从C字符串创建Python字符串
PyObject* strObject = PyUnicode_FromString("c-str");
Py_DECREF(strObject);
// 获取指向Python字符串数据的指针
char* strData = PyUnicode_AsUTF8(strObject);
// strData是一个以null结尾的char数组，可以从中构造C++字符串
std::string cpp_str(strData);
```

虽然手动转换是可能的，但在构建接口模块时，这既繁琐又容易出错。可以使用Cython和pybind11等工具来自动化这些转换。

##### 8.2.1.4 类与结构体

从C/C++代码的角度来看，Python类的实例本质上是一个`PyObject`。由于`PyObject`复杂的数据结构，它不能直接映射到C/C++代码中的常规结构体或类。我们必须使用Python/C API在C/C++代码中访问属性。

为了简化Python与C之间的数据转换，一种有效的方法是将Python对象序列化为与C/C++中数据结构兼容的某种二进制格式。例如，我们可以使用Python的`struct.pack`函数在将Python类的实例传递给C/C++函数之前对其进行序列化。然后，可以通过简单的类型转换将序列化的二进制数据解释为C结构体或C++类的对象。相反，对于C/C++函数产生的输出，我们可以使用Python的`struct.unpack`函数或`ctypes.Structure`类对数据进行反序列化。

假设在C++中实现了一个`Atom`类，用于保存分子中原子的符号和坐标。

```cpp
class Atom {
    char symbol[2];
    float x;
    float y;
    float z;
};
```

我们可以相应地使用`struct.pack`和`struct.unpack`函数定义一个序列化协议。可以为该协议实现序列化方法`dumps`和反序列化方法`loads`：

from dataclasses import dataclass

PROTOCOL = '2sfff'

@dataclass
class Atom:
    symbol: str
    x: float
    y: float
    z: float

    def dumps(self) -> bytearray:
        '''序列化 Atom 对象'''
        return bytearray(struct.pack(
            PROTOCOL, self.symbol.encode(), self.x, self.y, self.z))

    @classmethod
    def loads(cls, buffer: Union[bytes, bytearray]) -> Atom:
        '''反序列化二进制数据并构造 Atom 对象'''
        symbol, x, y, z = struct.unpack(PROTOCOL, buffer)
        return cls(symbol.decode(), x, y, z)

来自标准 Python 模块 `dataclasses` [4] 的 `dataclass` 装饰器可以自动添加双下划线方法，例如 `__init__` 和 `__repr__`。`classmethod` 是类中方法的一个特殊装饰器，它使一个方法能够操作类本身，而不是类的实例。被 `classmethod` 装饰的方法通常用于创建新实例，作为标准类初始化方法 [5] 的替代方案。

使用 `ctypes.Structure` 是表示 C 结构体数据的另一种方法。例如，我们可以使用 `ctypes.Structure` 实现以下序列化和反序列化方法：

```
class Atom(ctypes.Structure):
    _fields_ = [
        ('symbol', ctypes.c_char*2),
        ('x', ctypes.c_float),
        ('y', ctypes.c_float),
        ('z', ctypes.c_float),
    ]

    def dumps(self) -> bytearray:
        '''序列化 Atom 对象'''
        return bytearray(self)

    @classmethod
    def loads(cls, buffer: Union[bytes, bytearray]) -> Atom:
        '''反序列化二进制数据并构造 Atom 对象'''
        if isinstance(buffer, bytearray):
            return cls.from_buffer(buffer)
        else:
            return cls.from_buffer_copy(buffer)
```

`ctypes.Structure` 的更多细节将在第 8.3.1.4 节中探讨。

另一个替代选项是使用 cffi 库 [6] 来包装数据：

```
from cffi import FFI
ffi = FFI()
ffi.cdef('''
typedef struct {
    char symbol[2];
    float x;
    float y;
    float z;
} Atom;
''')

@dataclass
class Atom:
    symbol: str
    x: float
    y: float
    z: float

    def dumps(self) -> bytearray:
        '''序列化 Atom 对象'''
        c_atom = ffi.new('Atom *')
        c_atom.symbol = self.symbol
        c_atom.x = self.x
        c_atom.y = self.y
        c_atom.z = self.z
        return ffi.buffer(c_atom)

    @classmethod
    def loads(cls, buffer: Union[bytes, bytearray]) -> Atom:
        '''反序列化二进制数据并构造 Atom 对象'''
        c_atom = ffi.cast('Atom *', ffi.from_buffer(buffer))[0]
        return cls(c_atom.symbol.decode(), c_atom.x, c_atom.y, c_atom.z)
```

cffi 的更多细节将在第 8.3.2 节中探讨。

如果目标是操作 C 结构体数据列表，NumPy 结构化数组（参见第 2 章第 2.2.5 节）是打包或解包复杂数据的高效选项。

```
atom_type = np.dtype([
    ('symbol', 'S2'),
    ('x', 'f4'),
    ('y', 'f4'),
    ('z', 'f4')
], align=True)

@dataclass
class Atom:
    symbol: str
    x: float
    y: float
    z: float

    def dumps(self) -> bytearray:
        """序列化 Atom 对象"""
        arr = np.array([(self.symbol, self.x, self.y, self.z)],
                      dtype=atom_type)
        return bytearray(arr.data)

    @classmethod
    def loads(cls, buffer: Union[bytes, bytearray]) -> Atom:
        return cls(*np.frombuffer(buffer, dtype=atom_type))
```

请注意在为结构化数组创建 `dtype` 时设置 `align=True`。此设置确保每个字段在内存地址中的对齐。C 结构体中的填充由 C 编译器自动应用。默认情况下，NumPy 结构化数组不会在字段之间添加填充。当启用 `align` 选项时，结构化数组的 `dtype` 就等同于使用 `ctypes.Structure` 定义的 `dtype`。然后我们可以使用 `ctypes.Structure` 来初始化结构化数组的 `dtype`。

```
class Atom(ctypes.Structure):
    _fields_ = [
        ('symbol', ctypes.c_char*2),
        ('x', ctypes.c_float),
        ('y', ctypes.c_float),
        ('z', ctypes.c_float),
    ]
atom_type = np.dtype(Atom)
```

使用 NumPy 结构化数组，可以方便地初始化或修改结构体的元素。

```
arr = np.empty(shape, dtype=atom_type)
arr['symbol'] = ['C', 'H', 'H', ...]
arr['x'] = coordinates[:,0]
arr['y'] = coordinates[:,1]
arr['z'] = coordinates[:,2]
```

##### 8.2.1.5 数组

多维 NumPy 数组与 C/C++ 中的多维数组有很大不同。在 C/C++ 中，多维数组本质上是嵌套指针。相比之下，NumPy 多维数组是一个连续的数据块，并附带形状和步幅信息。要索引 NumPy 数组中的元素，多维索引会被转换为该数据块内的单个地址。因此，必须向 C/C++ 函数提供 NumPy 数组的形状和步幅信息，以执行此索引转换。

在 C/C++ 函数中，通常假设多维数组中的数据在内存中是连续存储的。然而，正如第 2 章所讨论的，NumPy 数组并不总是保证数据连续性。在 NumPy 中使用数组视图可能导致非连续的内存布局。在将 NumPy 数组数据传递给 C/C++ 函数之前，验证和确保数据连续性至关重要。

为了确保存储连续，可以使用 `np.copy(a, order='C')` 创建一个 C 连续存储的 NumPy 数组副本。然而，对于已经是 C 连续顺序的数组，复制数据会增加不必要的开销。为了规避这种开销，可以使用 `np.asarray` 或 `np.require` 等函数。

```
a = np.asarray(a, order='C')
a = np.require(a, requirements=['C'])
```

这些函数仅在必要时才触发数据复制。

##### 8.2.1.6 函数指针和回调

与 C/C++ 不同，Python 没有像函数指针这样的特殊数据类型用于回调函数。在 Python 中，函数是一等对象，可以像任何其他 Python 对象一样被对待。要从 C/C++ 调用 Python 函数回调，一种方法是使用 Python/C API 来解码和执行回调 Python 对象。或者，可以创建一个指向 C 包装器的函数指针，然后该包装器调用 Python 回调函数。这可以使用 `ctypes.CFUNCTYPE` 函数或 `cffi` 模块提供的 `callback` 包装器来实现。关于 `ctypes` 回调的更多细节将在第 8.3.1 节中讨论。

在 C/C++ 函数中调用回调可能会意外地干扰 Python 对象的生命周期管理，如果回调函数向 C 返回任何 Python 对象的话。在回调中创建的对象一旦程序控制权返回到 C/C++ 程序，就可能被垃圾回收器释放。访问这些 Python 对象的内存块可能导致非法内存操作。

#### 8.2.2 Cython

Cython 是一个用于在 Python 中集成 C 和 C++ 程序的优秀工具。通过将 Python 代码翻译成 C 代码，Cython 可以显著提高代码效率。此外，Cython 可以生成接口以简化从 Python 调用 C 函数的过程。因此，Cython 可以作为连接 Python 与外部 C/C++ 库的一层。许多科学计算库，包括著名的 NumPy、SciPy 和 scikit-learn，都利用 Cython 来优化特定功能并将外部库嵌入 Python。

Cython 支持编译纯 Python 代码。然而，更常见的是直接用 Cython 语言编写程序。Cython 程序文件通常以 `.pyx` 后缀表示。Cython 语言基于 Python 语言。它引入了额外的关键字来帮助 Cython 编译器推断每个变量的数据类型。许多 Cython 语言关键字是带有 `c` 前缀的 Python 关键字，例如 `cdef`、`cimport` 和 `__cinit__`。这些关键字表示 Cython 源代码中的代码块或语句被视为 C 级别的操作。

例如，`scipy.special` 模块有一个名为 `comb` 的函数，用于计算二项式值。该函数调用一个 C 函数，该函数在 SciPy 源代码 `scipy/special/_comb.pyx` 中使用 Cython 语言实现。除了使用 `cdef` 进行少量数据类型声明外，函数 `_comb_int_long` 看起来非常像一个 Python 函数。

```
cdef extern from "limits.h":
    unsigned long ULONG_MAX

...

cdef unsigned long _comb_int_long(unsigned long N, unsigned long k):
    """
    计算整数的 binom(N, k)。
    如果遇到错误/溢出则返回 0。
    """
    cdef unsigned long val, j, M, nterms
    if k > N or N == ULONG_MAX:
        return 0

    M = N + 1
    nterms = min(k, N - k)

    val = 1

    for j in xrange(1, nterms + 1):
```

## 溢出检查
```python
if val > ULONG_MAX // (M - j):
    return 0

val *= M - j
val //= j

return val
```

为了有效地组织Cython代码，我们可以根据源代码的角色或功能将其分布在多个文件中。函数签名以及类和数据类型声明通常放在Cython头文件中，该文件以`.pxd`后缀表示。函数和类的实现则收集在`.pyx`文件中。通过使用`cimport`关键字，我们可以将`.pxd`文件中的声明代码导入到`.pyx`文件中。要包含常规的C/C++头文件，例如`math.h`，可以使用以下语句：

```cython
cdef extern from "..."
```

当编译Cython程序时，只有`.pyx`文件会被编译器处理。与编译C/C++源代码类似，编译器会沿着`-I`选项或`cythonize()`中的`include_path`选项指定的路径，以及`sys.path`中的路径，搜索依赖的`.pxd`文件和C/C++头文件。
将Cython代码编译成Python扩展有两种常用方法。

## `cythonize`编译器

我们可以从命令行执行`cythonize`编译器，例如：

```bash
$ cythonize --inplace scipy/special/_comb.pyx
```

此命令会在源代码所在目录创建一个名为

```
_comb.cpython-310-x86_64-linux-gnu.so
```

的Python可导入共享库。
Cython编译器不会直接生成共享库。实际上，它首先将Python代码翻译成C代码，然后调用C/C++编译器生成共享库。`cythonize`编译器还会为源代码目录中的每个`.pyx`文件生成一个中间C文件。该文件包含生成的C函数以及相应的Python/C API的详细信息，有助于跟踪接口中的性能问题和错误。

## `setuptools`扩展

可以配置`setuptools`扩展来编译Cython代码。例如，编译`_comb.pyx`的最简单`setup.py`如下：

```python
from setuptools import setup
from Cython.Build import cythonize

setup(
    ext_modules=cythonize('scipy/special/_comb.pyx'),
    package_data={'my_pkg': ['scipy/special/_comb.pyx']},
)
```

然后我们可以从命令行构建扩展：

```bash
$ python setup.py build_ext --inplace
```

#### 8.2.3 pybind11

Cython旨在提供类似Python的编码体验。它面向Python程序员，允许他们基于Python代码快速开发Python扩展。从C++方面来看，`pybind11`旨在使用C++模板通过C++编译器生成Python绑定。虽然这两种工具都能够创建Python扩展，但它们采用不同的方法，并适用于不同的用例。Cython适用于优化现有的Python代码。`pybind11`更适合将C++程序的功能暴露给Python。

`pybind11`被许多Python库使用。例如，PyTorch利用`pybind11`创建Python扩展。为了简化`pytorch`扩展的开发工作流程，它提供了一个基于`pybind11`的工具`torch.utils.cpp_extension`。有一个Pytorch教程[7]指导你使用`pybind11`构建PyTorch扩展的过程。

`pybind11`有一个非常直观的抽象来定义Python接口。一个典型的代码示例如下：

```cpp
#include <pybind11/pybind11.h>

double square(double x) {
    return x * x;
}

PYBIND11_MODULE(example_module, m) {
    m.def("square", &square);
}
```

有几种方法可以编译`pybind11`扩展。根据扩展是在Python项目还是C++项目中编译，推荐使用不同的方法。在Python项目中，可以安装`pybind11` Python包（`pip install pybind11`）并在`setup.py`中使用它，例如：

```python
from setuptools import setup
from pybind11.setup_helpers import Pybind11Extension

setup(ext_modules=[
    Pybind11Extension('example_module', ['example.cpp']),
])
```

使用以下命令构建此`setup.py`：

```bash
$ python setup.py build_ext --inplace
```

我们获得Python模块`example_module`，可以直接导入到Python程序中。

```python
In [1]: import example_module
        print(example_module.square(9))
Out[1]: 81.0
```

更多在Python项目中使用`pybind11`库的示例可在其GitHub仓库[8]中找到。

对于C++项目，使用CMake系统编译Python扩展很方便。假设`pybind11`源代码位于C++项目代码库中名为`pybind11`的目录中，以下CMake配置启用了Python扩展的编译：

```cmake
add_subdirectory(pybind11)
pybind11_add_module(example_module example.cpp)
```

#### 8.2.4 将C++代码编译成Python模块

在Python项目中，使用带有`setuptools.Extension`函数的`setup.py`脚本是编译C++扩展的标准方法。如前所述，编译扩展需要执行以下命令：

```bash
$ python setup.py build_ext --inplace
```

例如，我们可以创建一个简单的`setup.py`来处理几个C++文件，如下所示：

```python
from setuptools import setup, Extension

setup(ext_modules=[
    Extension(
        'example.simple_cpp',
        sources=['src/cpp/example_A.cpp', 'src/cpp/example_B.cpp'],
        language='c++',
    )],
)
```

此配置示例指定了三个关键方面：

- 扩展是一个名为`example.simple_cpp`的Python模块。在Linux上，模块文件`simple_cpp.cpython-310-x86_64-linux-gnu.so`在`example`目录中生成。
- 扩展由两个C++文件组成。
- 编译扩展需要C++编译器。

通过向`Extension`配置添加更多设置，例如`extra_compile_args`、`libraries`、`library_dirs`、`include_dirs`和`extra_link_args`，开发者可以构建具有更复杂需求的扩展。让我们看看在以下场景中如何配置C/C++扩展。

### 启用OpenMP

可以通过向`extra_compile_args`和`extra_link_args`添加编译器标志`-fopenmp`来实现：

```python
Extension(
    ...
    extra_compile_args=['-fopenmp'],
    extra_link_args=['-fopenmp'],
)
```

### 使用Intel编译器

启用Intel编译器的一种简单方法是在运行`setup.py`之前设置环境变量`CC=icc`和`CXX=icpc`。`setuptools`包读取环境变量，如`CC`、`CFLAGS`、`LDFLAGS`等，以统一配置编译器和编译选项。请注意，`CXXFLAGS`是一个例外，`setuptools`不支持它。

### 链接到外部库

外部库，如BLAS和LAPACK，通常在量子化学程序中使用。要使用外部库构建扩展，我们需要配置`libraries`和`library_dirs`条目。例如，要在程序中使用Intel MKL（数学内核库），我们需要GCC编译器的以下命令行选项，如Intel MKL链接顾问[9]所建议的：

```
-L${MKLROOT}/lib/intel64 -lmkl_intel_lp64 -lmkl_sequential -lmkl_core
```

这些选项可以转换为配置：

```python
Extension(
    ...
    libraries=['mkl_intel_lp64', 'mkl_sequential', 'mkl_core'],
    library_dirs=[f'{os.getenv("MKLROOT")}/lib/intel64'],
)
```

Linux上的大多数共享库遵循命名约定`lib{name}.so`。在为`Extension`配置`libraries`选项时，我们应只包含共享库的`name`部分。`setuptools`可以为`library_dirs`中列出的每个目录添加`-L`前缀，并为`libraries`中列出的每个名称添加`-l`前缀。但是，一些共享库可能不遵循常规命名模式。例如，在某些Linux发行版上，BLAS库位于`/usr/lib/libblas.so.3`。要链接到这样的库，我们可以写：

```python
libraries=[':libblas.so.3']
```

此设置生成命令行选项`-l:libblas.so.3`，允许链接器定位`/usr/lib/libblas.so.3`，而不是具有标准名称`libblas.so`的那个。

如果Python项目调用C/C++扩展，则需要正确配置动态库的路径，类似于运行标准C/C++应用程序。在Linux上，一种方法是设置`LD_LIBRARY_PATH`环境变量。另一种方法是通过使用链接器选项`-Wl,-rpath`将`rpath`信息直接嵌入到扩展中。此选项可以通过`extra_link_args`参数添加。例如，以下设置可以将Python项目的目录添加到动态库搜索路径：

```python
if platform.system() == "Linux":
    link_args = ['-Wl,-rpath,$ORIGIN']
elif platform.system() == "Darwin":  # MacOS
    link_args = ['-Wl,-rpath,@loader_path']
else:
    link_flags = []

Extension(
    ...
    libraries=['mkl_intel_lp64', 'mkl_sequential', 'mkl_core'],
    library_dirs=[f'{os.getenv("MKLROOT")}/lib/intel64'],
    extra_link_flags=link_flags,
)
```

这里，`$ORIGIN`和`@loader_path`分别指扩展所在的目录，适用于Linux和macOS。

在标准C/C++程序中，我们可能会遇到依赖库的版本和路径问题。Python中的C/C++扩展也可能出现类似的问题。在Linux上，有几个工具可以帮助我们识别Python扩展的运行时问题：

## 使用 MPI 的扩展

要在 C/C++ 扩展中启用 MPI（消息传递接口），我们需要使用 MPI 编译器来编译源代码。设置环境变量 `CC=mpicc` 和 `CXX=mpicxx` 会将 MPI 编译器应用于所有扩展。然而，如果只有一个扩展需要 MPI，我们可以通过自定义 setup 配置的 `build_ext` 组件来限制 MPI 编译器的作用范围。`setup.py` 中的编译工作由 `build_ext` 类的 `build_extension` 方法执行。对于 MPI 扩展，我们可以在调用此方法之前配置编译器。编译完 MPI 扩展后，应恢复编译器设置，因为它们是所有扩展共享的。

```python
from setuptools import setup, Extension
from setuptools.command.build_ext import build_ext

class MPIExtension(Extension):
    pass

class MPIBuild(build_ext):
    def build_extension(self, ext: Extension):
        if not isinstance(ext, MPIExtension):
            return super().build_extension(ext)

        # Back up the existing settings.
        compiler_c = self.compiler.compiler_c
        compiler_cxx = self.compiler.compiler_cxx
        compiler_so = self.compiler.compiler_so
        linker_so = self.compiler.linker_so
        self.compiler.set_executables(
            compiler_c='mpicc', compiler_cxx='mpicxx',
            compiler_so='mpicxx', linker_so='mpicxx')

        build_ext.build_extension(self, ext)

        # Restore old compiler settings
        self.compiler.set_executables(
            compiler_c=compiler_c, compiler_cxx=compiler_cxx,
            compiler_so=compiler_so, linker_so=linker_so)

setup(
    ext_modules=[
        Extension('example.serial_ext', sources=['serial_ext.cpp'],
                  language='c++'),
        MPIExtension('example.mpi_ext', sources=['mpi_ext.cpp'],
                     language='c++'),
    ],
    cmdclass={"build_ext": MPIBuild},
)
```

## 调用 CMake

某些 Python 包（如 PyTorch）使用 CMake 来编译其扩展。在这种情况下，`setup.py` 仅用于触发 `cmake` 命令。其方法是绕过 `build_ext.build_extension` 方法中的编译任务，直接调用 `cmake` 命令。如果需要其他预处理或后处理步骤，也可以集成在此方法中。

```python
from setuptools.command.build_ext import build_ext

class CMakeExtension(Extension):
    pass

class CMakeBuild(build_ext):
    def build_extension(self, ext: Extension):
        if not isinstance(ext, CMakeExtension):
            return super().build_extension(ext)

        # Process cmake configuration
        cmd = ['cmake', f'-B{self.build_temp}']
        self.spawn(cmd)

        # Process building
        cmd = ['cmake', '--build', self.build_temp]
        if hasattr(self, "parallel") and self.parallel:
            cmd += [f"-j{self.parallel}"]
        self.spawn(cmd)

setup(
    ...
    ext_modules=[
        CMakeExtension('my_pkg.ext_via_cmake', sources=[]),
    ],
    cmdclass={"build_ext": CMakeBuild},
    package_data={'my_pkg': ['src/CMakeLists.txt']},
)
```

此外，在 `pyproject.toml` 文件中，我们将 `cmake` 包作为构建时依赖项包含进来。

```toml
[build-system]
requires = ['setuptools', 'wheel', 'cmake']
```

## NumPy 头文件

当 Cython 代码中使用 `cimport numpy` 语句时，代码需要访问 NumPy 头文件。这些头文件的路径可以使用 `numpy.get_include()` 获取。然后，它们以如下方式分配给 `Extension` 对象的 `include_dirs` 参数：

```python
setup(
    ...
    ext_modules=cythonize([
        Extension('example.cython_ext', ['src/example/cython_code.pyx'],
                  include_dirs=[numpy.get_include()]),
    ]),
    ...
)
```

### 8.3 外部函数接口

虽然 Python 提供了 C API 来调用 C 函数，但使用这些 Python/C API 并不方便，因为它需要额外编写一层 C 代码。实际上，Python 可以通过 FFI（外部函数接口）执行 C 函数，而无需编写或编译任何 Python/C API 代码。在 Python 中，`ctypes` 和 `cffi` 是利用 FFI 调用 C 函数的流行解决方案。

#### 8.3.1 Ctypes

`ctypes` 是一个 Python 标准库，用于从 Python 与 C 函数进行接口交互。然而，`ctypes` 的使用受到某些限制：

- 与原生 Python/C API 相比，这种方法在发起函数调用时开销相对较高。
- `ctypes` 不支持原生 C++ 函数。
- `ctypes` 只能加载使用 `-fPIC` 选项编译的共享库。

通常，使用 ctypes 开发 Python/C 接口涉及两个步骤：

1. 使用 `ctypes.CDLL` 函数加载共享库。
2. 声明 C 函数的原型，这涉及为所有输入参数指定 `argtypes` 以及为返回值指定 `restype`。

例如，我们可以使用 ctypes 与 BLAS 函数 `ddot_` 进行接口交互，然后用它来计算两个 NumPy 数组的内积。

```python
import numpy as np
import ctypes

libblas = ctypes.CDLL('libblas.so.3')

c_int_p = ctypes.POINTER(ctypes.c_int)
c_double_p = ctypes.POINTER(ctypes.c_double)
libblas.ddot_.argtypes = [
    c_int_p, c_double_p, c_int_p, c_double_p, c_int_p]
libblas.ddot_.restype = ctypes.c_double

def blas_ddot(x: np.ndarray, y: np.ndarray) -> float:
    assert x.size == y.size
    assert x.dtype == y.dtype == np.float64
    assert x.ndim == y.ndim == 1
    px = x.ctypes.data_as(c_double_p)
    py = y.ctypes.data_as(c_double_p)
    size = ctypes.c_int(x.size)
    incx = ctypes.c_int(x.strides[0] // x.itemsize)
    incy = ctypes.c_int(y.strides[0] // y.itemsize)
    out = libblas.ddot_(size, px, incx, py, incy)
    return out
```

第 (1) 行的函数原型 `libblas.ddot_.argtypes` 是根据 `ddot_` 的签名声明的：

```c
double ddot_(int *n, double *dx, int *incx, double *dy, int *incy);
```

##### 8.3.1.1 函数原型

C 函数原型 `argtypes` 是一个 ctypes 转换器列表，它不仅反映数据类型信息，还定义了如何将每个 Python 输入参数转换为 C 变量。调用 C 函数时，ctypes 会调用转换器的 `from_param` 方法 [12] 来验证输入参数的数据类型并执行必要的转换。ctypes 内置数据类型（如 `ctypes.c_int` 和 `ctypes.c_double`）有自己的 `from_param` 方法。对于我们在自己项目中实现的类，我们可以自定义 `from_param` 以与 ctypes 接口集成。在 `from_param` 方法中，我们可以将必要的属性打包到一个 C 结构体变量中，然后返回其内存地址。这种方法消除了在调用 C 函数时为每个输入参数手动编写转换语句的需要。例如，我们可以为第 8.2.1 节介绍的 `Atom` 类实现 `ctypes` 接口，并在 C 函数原型中使用它。

```python
import struct

@dataclass
class Atom:
    symbol: str
    x: float
    y: float
    z: float

    def dumps(self) -> bytearray:
        """Serializes the Atom object"""
        return bytes(struct.pack(PROTOCOL, self.symbol.encode(),
                                 self.x, self.y, self.z))

    @classmethod
    def loads(cls, buffer: Union[bytes, bytearray]) -> Atom:
        """Deserializes binary data and constructs an Atom object"""
        symbol, x, y, z = struct.unpack(PROTOCOL, buffer)
        return cls(symbol.decode(), x, y, z)

    @classmethod
    def from_param(cls, obj: bytes):                          # (1)
        # Passing the pointer of struct
        return ctypes.cast(obj, ctypes.c_void_p)

    @property
    def _as_parameter_(self):                                 # (2)
        return self.dumps()

...
atom_distance.argtypes = [Atom, Atom]
atom_distance.restype = ctypes.c_float
atom1 = atom2 = Atom('H', 0, 0, 0)
dist = atom_distance(atom1, atom2)
```

第 (1) 行的数据转换方法 `from_param` 仅在声明了 C 函数的函数原型（由 `.argtypes` 定义）时才会被调用。如果未指定函数原型，则将使用每个输入参数的 `_as_parameter_` 属性。

##### 8.3.1.2 NumPy 数组

NumPy 数组与 `ctypes` 能够无缝集成。有多种方法可以将 NumPy 数组（更准确地说，是 NumPy 数组的指针）传递给 C 函数。其中一种方法是访问 NumPy 数组的 `.ctypes` 属性以获取指针。以 BLAS 的 `ddot_` 函数为例，这种方法将 C 函数接口简化为：

```python
import numpy as np
import ctypes

libblas.ddot_.restype = ctypes.c_double

def blas_ddot(x: np.ndarray, y: np.ndarray) -> float:
    assert x.size == y.size
    assert x.dtype == y.dtype == np.float64
    assert x.ndim == y.ndim == 1
    size = ctypes.c_int(x.size)
    incx = ctypes.c_int(x.strides[0] // x.itemsize)
    incy = ctypes.c_int(y.strides[0] // y.itemsize)
    out = libblas.ddot_(size, x.ctypes, incx, y.ctypes, incy)
    return out
```

然而，此接口在传递指针之前，仍需进行多项检查以验证数据类型、数组形状和数据连续性。为了简化此过程，`numpy.ctypeslib` 模块提供了一个优雅的包装器 `ndpointer`，用于自动化检查和数据类型转换。如下方代码片段所示，通过指定 `np.ctypeslib.ndpointer` 并设置 `dtype` 和 `ndim` 等参数，我们可以在 `blas_ddot` 函数中绕过数据类型转换和相关检查。

```python
import numpy as np
import ctypes

c_int_p = ctypes.POINTER(ctypes.c_int)
nparray_p = np.ctypeslib.ndpointer(ctypes.float64, ndim=1)
libblas = ctypes.CDLL('libblas.so.3')
libblas.ddot_.argtypes = [c_int_p, nparray_p, c_int_p, nparray_p, c_int_p]
libblas.ddot_.restype = ctypes.c_double

def blas_ddot(x: np.ndarray, y: np.ndarray) -> float:
    assert x.size == y.size
    size = ctypes.c_int(x.size)
    incx = ctypes.c_int(x.strides[0] // x.itemsize)
    incy = ctypes.c_int(y.strides[0] // y.itemsize)
    out = libblas.ddot_(size, x, incx, y, incy)
    return out
```

##### 8.3.1.3 指针

对于标准的 Python 对象，如整数、浮点数和字符串，无法使用 `ctypes` 函数获取其地址。如果需要一个指针来引用标准 Python 对象的值，则必须创建一个临时的 `ctypes` 对象来存储该 Python 对象的值。然后，可以将指向此临时 `ctypes` 对象的指针传递给 C 函数。以下示例演示了如何获取 `bytes`、NumPy 数组和 `int` 的指针。

```python
import ctypes
liblapack = ctypes.CDLL('liblapack.so')
# work 是通用特征值求解器 dgeev_ 的工作区缓冲区
lwork = 4000
work = np.empty(lwork)
liblapack.dgeev_(
    ctypes.c_char_p(b'N'),
    ctypes.c_char_p(b'V'),
    ...,
    work.ctypes,
    ctypes.byref(ctypes.c_int(lwork)),
    ...)
```

在此示例中，创建了多个临时对象。`ctypes.c_char_p` 函数为 `bytes` 创建一个临时副本，并返回该副本的指针。为了传递整数的指针，我们创建一个值为该整数的 `ctypes.c_int` 对象。然后使用 `ctypes.byref` 获取对 `ctypes.c_int` 对象的引用，该引用可被视为指针。

##### 8.3.1.4 结构体与复数

`ctypes` 通过 `ctypes.Structure` 类为 C `struct` 类型提供了全面的支持。`ctypes.Structure` 的一个典型用例是表示复数。尽管复数在 C99 标准中已定义，但 `ctypes` 并未为复数提供原生数据类型。复数由内存中连续存储的两个浮点数表示。表示复数的数据类型可以定义如下：

```python
import ctypes
class c_complex(ctypes.Structure):
    _fields_ = [
        ('real', ctypes.c_double),
        ('imag', ctypes.c_double),
    ]
```

我们可以使用此自定义数据类型与需要复数作为输入或输出的 C/C++ 函数进行交互。例如，BLAS 函数 `zdotu_` 计算两个复数向量的点积并返回一个复数。

```c
double complex zdotu_(int *n, double complex *zx, int *incx, double complex *zy, int *incy);
```

Python 中 `zdotu_` 的函数包装器可以实现如下：

```python
import numpy as np
import ctypes

libblas = ctypes.CDLL('libblas.so.3')
c_int_p = ctypes.POINTER(ctypes.c_int)
nparray_p = np.ctypeslib.ndpointer(np.complex128, ndim=1)
libblas.zdotu_.argtypes = [c_int_p, nparray_p, c_int_p, nparray_p, c_int_p]
libblas.zdotu_.restype = c_complex

def blas_zdot(x: np.ndarray, y: np.ndarray) -> complex:
    assert x.size == y.size
    size = ctypes.c_int(x.size)
    incx = ctypes.c_int(x.strides[0] // x.itemsize)
    incy = ctypes.c_int(y.strides[0] // y.itemsize)
    out = libblas.zdotu_(size, x, incx, y, incy)
    return complex(out.real, out.imag)
```

##### 8.3.1.5 回调

在某些场景下，我们可能希望在 C/C++ 代码中调用 Python 函数。一个例子是在 C/C++ 函数中使用 `numpy.load` 函数从文件中读取数组。为此，我们可以使用 `ctypes.CFUNCTYPE` 将 Python 函数转换为 C/C++ 可调用的函数指针。在 C 代码中，该函数指针作为输入参数传入。

```c
void callback_example(void (*np_load)(char *filename, double *buf))
{
    char filename = "example.npy";
    double *buf = (double *)malloc(sizeof(double) * 100);
    (*np_load)(&filename[0], buf);
    free(buf);
}
```

在 Python 端，我们如下实现回调函数 `np_load`。

```python
import numpy as np
import ctypes

libcb = ctypes.CDLL(...)

@ctypes.CFUNCTYPE(None, ctypes.c_char_p, ctypes.POINTER(ctypes.c_double))
def np_load(filename: bytes, buf: ctypes.c_void_p):
    arr = np.load(filename.decode())
    out = np.ctypeslib.as_array(buf, dtype=arr.dtype, shape=arr.shape)
    out[:] = arr

libcb.callback_example(
    np_load
)
```

`ctypes.CFUNCTYPE` 装饰器用于为回调函数指针指定类型提示。第一个参数指定返回值的类型，在此示例中为 `None`，表示不期望返回值。后续参数指定回调函数输入的类型。然后，将 Python 回调的函数指针传递给 C 函数 `callback_example`。当在 C 中调用回调时，`CFUNCTYPE` 包装器会自动创建一个 Python 对象，并根据类型提示将 C 变量映射到每个参数。

需要注意的是，在回调中执行的 Python 代码并不支持所有 Python 特性。例如，Python 无法捕获在回调函数内部引发的错误。如果在回调中发生错误，控制流将立即返回给 C 调用者。因此，任何关于错误的信息都将丢失。C 调用者将继续执行并返回给其 Python 调用者，就好像没有发生错误一样。

#### 8.3.2 CFFI

CFFI 包 [6] 是加载外部共享库并将其绑定到标准 Python 代码的另一个选择。与 `ctypes` 类似，`cffi` 也提供了 ABI（应用程序二进制接口）级别的接口来执行 C/C++ 函数。与用 Python 风格编写的 `ctypes` 函数原型不同，`cffi` 包含一个内置的 C 语言解析器，允许以 C 风格声明 C 函数签名。

例如，要使用 `cffi` 执行 BLAS 的 `ddot_` 函数，我们可以将接口代码实现如下：

```python
import numpy as np
from cffi import FFI

ffi = FFI()
ffi.cdef('''
double ddot_(int *n, double *dx, int *incx, double *dy, int *incy);
''')
# 加载外部库，类似于 ctypes.CDLL
libblas = ffi.dlopen('libblas.so.3')

def blas_ddot(x: np.ndarray, y: np.ndarray) -> float:
    assert x.size == y.size
    assert x.dtype == y.dtype == np.float64
    assert x.ndim == y.ndim == 1

    # 获取数组的地址，类似于 x.ctypes.data_as(c_double_p)
    px = ffi.cast('double *', x.ctypes.data)                # (1)
    py = ffi.cast('double *', y.ctypes.data)
    # 分配一个 int，类似于 ctypes.byref(ctypes.c_int(x.size))
    size = ffi.new('int *', x.size)
    incx = ffi.new('int *', x.strides[0] // x.itemsize)
    incy = ffi.new('int *', y.strides[0] // y.itemsize)
    out = libblas.ddot_(size, px, incx, py, incy)
    return out
```

NumPy 库并未像为 `ctypes` 那样为 `cffi` 提供量身定制的包装器。使用 `cffi` 操作 NumPy 数组不如使用 `ctypes` 方便。在调用 C 函数之前，我们需要为 NumPy 数组编写类型转换代码。我们可以使用 `ffi.cast` 方法获取指向 NumPy 数组的指针，如第 (1) 行所示。

还有另一种处理 NumPy 数组指针的方法。我们可以使用 `cffi` 分配内存，然后将其用作 NumPy 数组的数据缓冲区。例如：

```python
float_p = ffi.new('double []', 100)
buf = ffi.buffer(float_p)
arr = np.ndarray(shape=(100,), dtype=np.float64, buffer=buf)
```

`cffi` 指针对象 `float_p` 可以直接被 C 函数使用。`ffi.buffer` 方法将 `cffi` 指针转换为类似字节的对象，这是 `numpy.ndarray` 函数所需的数据缓冲区格式。

`cffi` 库还提供了用于管理指针、C 结构体和回调的 API。这些功能在官方 `cffi` 文档 [13] 中有详细说明。

`cffi` 相对于 `ctypes` 的一个主要优势是其提供 *API 级别 C 函数集成* 的能力。使用 API 级别的接口代码，`cffi` 会生成一个包含 Python/C API 的中间 C 文件，然后可以将其编译为 C 扩展。这种方法在确保最佳性能的同时提供了简单的接口。例如，BLAS 库 `ddot_` 函数的接口可以通过运行以下脚本编译为常规的 C 扩展：

```python
from cffi import FFI
```

#### 8.3.3 内存泄漏

Python 采用基于引用计数的高效对象生命周期管理系统。通常，开发者无需担心 Python 中的内存泄漏问题。¹ 然而，在 Python 代码中暴露 C 指针可能会引入内存泄漏。

在 C/C++ 中，常见的内存泄漏有两种类型：

- *不可达内存*：当内存已分配但未释放时发生。
- *悬垂指针*：当内存已释放，但程序仍持有对该指针的引用时发生。访问悬垂指针可能导致 *段错误* 崩溃。

通常，由于 Python 的垃圾回收机制，不可达内存不是问题。Python 函数可以创建内存缓冲区并自动引用它。当没有对象引用该缓冲区时，它会被垃圾回收器释放。这就是 Python 引用计数系统的工作原理，它保证每个分配的内存缓冲区都被引用。

如果在 Python 程序中创建指针，可能会因悬垂指针而遇到内存泄漏。Python 本身无法跟踪这些指针的内容。因此，即使指针引用了无效的内存地址，Python 也可能无法正确处理指针对象。

在某些情况下，我们可能希望使用 Python 为 C/C++ 扩展管理内存。这涉及在 Python 中分配内存缓冲区，然后将其指针传递给 C/C++ 函数。例如，以下是一些有效的方法来分配内存缓冲区并将其传递给 C 函数。

```python
import numpy as np
import ctypes
from cffi import FFI
ffi = FFI()

# 方法 1：使用 ctypes 数组分配缓冲区。
libc = ctypes.CDLL('')
buf = (ctypes.c_byte * n * 4)()
libc.memset(ctypes.addressof(buf), ctypes.c_int(0), ctypes.c_size_t(200))

# 方法 2：使用 numpy 数组分配缓冲区，然后使用 array.ctypes.data_as 提取其指针
buf = np.empty(n, dtype=np.int32)
libc.memset(buf.ctypes.data_as(ctypes.POINTER(ctypes.c_int)),
            ctypes.c_int(0), ctypes.c_size_t(200))
```

```python
# 方法 3：使用 numpy 数组分配缓冲区，然后使用 ctypes.cast 提取其指针
buf = np.empty(n, dtype=np.int32)
libc.memset(ctypes.cast('double *', buf.ctypes.data), ctypes.c_int(0),
            ctypes.c_size_t(200))

# 方法 4：使用 numpy 数组分配缓冲区，然后使用 ffi.cast 提取其指针
ffi.cdef('void *memset(void *s, int c, size_t n);')
libc = ffi.dlopen(None)
buf = np.empty(n, dtype=np.int32)
libc.memset(ffi.cast('double *', buf.ctypes.data), ctypes.c_int(0),
            ctypes.c_size_t(200))
```

然而，将这些内存缓冲区分配代码移入 Python 函数可能会因悬垂指针而导致内存泄漏。

```python
import numpy as np
import ctypes
from cffi import FFI

def alloc_buffer1(n):
    buf = (ctypes.c_byte * n * 4)()
    return ctypes.addressof(buf)

def alloc_buffer2(n):
    buf = np.empty(n, dtype=np.int32)
    return buf.ctypes.data_as(ctypes.POINTER(ctypes.c_int))

def alloc_buffer3(n):
    buf = np.empty(n, dtype=np.int32)
    return ctypes.cast('double *', buf.ctypes.data)

def alloc_buffer4(n):
    buf = np.empty(n, dtype=np.int32)
    return ffi.cast('double *', buf.ctypes.data)
```

在这些函数中，内存缓冲区在 Python 函数内部分配，并且只返回引用这些内存缓冲区的指针。内存缓冲区及其指针的生命周期不一致。内存缓冲区仅在 Python 函数的作用域内存在，并在函数返回时自动释放。然而，指针可以在函数外部被访问。这些指针是悬垂指针，不应被引用。

如下面的示例所示，调用带有内联缓冲区分配的 C 函数也可能导致内存泄漏。问题源于内存缓冲区和指针生命周期之间的不一致：

```python
ffi.cfunc(ffi.cast('double *', np.empty(100).ctypes.data))
ctypes_lib.cfunc(ctypes.cast(ctypes.c_char_p, np.empty(100).ctypes.data))
```

这里，`np.empty()` 创建一个匿名 NumPy 数组作为缓冲区。此缓冲区对象仅存在于 `ffi.cast` 和 `ctypes.cast` 函数的作用域内。一旦 `cast` 函数完成，缓冲区对象就会被释放，因为它没有被任何对象引用。从 `cast` 函数返回的指针仍然引用该缓冲区，从而导致悬垂指针的情况。

在某些程序中，会分配 NumPy 数组，并在调用 C/C++ 函数期间使用 `.ctypes.data_as()` 方法访问其指针。例如：

```python
ctypes_lib.cfunc(np.empty(100).ctypes.data_as(ctypes.c_void_p))
```

你可能担心这种情况下的内存泄漏风险。值得庆幸的是，这个问题在 NumPy 库中已经得到解决。`.ctypes.data_as()` 提供的指针保持对 NumPy 数组对象的引用。这确保了 NumPy 数组缓冲区的生命周期不短于指针的生命周期。换句话说，只要 `.ctypes.data_as()` 返回的指针在使用中，NumPy 数组缓冲区就会保持可访问。

还有其他情况可能出现悬垂指针。涵盖所有情况并非我们的目标。一般规则是，每当函数返回指针时，我们必须谨慎对待指针的生命周期及其引用的数据缓冲区的生命周期。为避免悬垂指针问题，确保数据缓冲区对象比指针对象存活更长时间至关重要。

¹ Python 中的内存泄漏可能由循环引用引起，这与本文讨论的 C 类型内存泄漏不同。

#### 8.3.4 扩展中的重复函数名

在使用 C/C++ 开发的动态库中，如果相同的函数（或符号）名称存在于多个依赖动态库中，动态链接器将按照 `LD_LIBRARY_PATH` 和 `ld.so.cache` 中定义的库搜索顺序，从依赖库中选择第一个可用的符号。通过此机制，可以使用 `LD_PRELOAD` 环境变量在运行时覆盖符号 [14,15]。当一个 Python 包包含多个 C/C++ 扩展，并且相同的函数名称出现在多个扩展中时，Python 如何管理名称重复？Python 是在所有扩展中只使用一个版本的函数，还是每个扩展使用自己的函数版本？

此问题的一个典型场景是在 C/C++ 扩展中使用 BLAS 库。不同供应商提供各种 BLAS 实现。不同的包可能通过扩展链接到不同的 BLAS 实现。例如，一个扩展可能使用 Intel 多线程 MKL 库构建，而另一个可能使用 OpenBLAS。

在 Linux 系统上，我们可以进行一个小测试来研究此场景下的符号解析问题。首先，我们创建一个名为 `test_blas.c` 的文件，包含以下代码：

```c
void dcopy_(int *, double *, int *, double *, int *);
void test_copy(double *in, double *out, int n)
{
    int inc1 = 1;
    dcopy_(&n, in, &inc1, out, &inc1);
}
```

然后，我们编译此代码并将其链接到 `MKL` 库：

```
$ gcc -g -fPIC -shared -o libtest_ld_mkl.so test_blas.c \
    -L${MKLROOT}/lib/intel64 -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lm
```

我们同样编译此代码并将其链接到 `OpenBLAS`：

```
$ gcc -g -fPIC -shared -o libtest_ld_openblas.so test_blas.c \
    -L/usr/lib/x86_64-linux-gnu -lopenblas
```

接下来，我们编写一个 Python 测试程序 `ffi_load_test.py`，使用 `ctypes` 加载这两个库：

```python
import ctypes
ld_mkl = ctypes.CDLL('libtest_ld_mkl.so')
print(ld_mkl.test_copy)
ld_openblas = ctypes.CDLL('libtest_ld_openblas.so')
print(ld_openblas.test_copy)
```

为了检查运行时的函数/符号解析，我们可以设置环境变量 `LD_DEBUG=bindings`，然后执行程序。

```
$ LD_DEBUG=bindings python ffi_load_test.py
```

`LD_DEBUG` 设置将提示系统显示动态链接器执行的函数绑定详情。有关 `LD_DEBUG` 设置的更多细节，请参阅 `ld.so` 的手册。通过在输出中搜索关键字 `dcopy_`，我们可以找到类似以下的信息：

```
...
    516985:     binding file libtest_ld_mkl.so [0] to /opt/intel/lib/
               intel64/lib/libmkl_intel_lp64.so [0]: normal symbol 'dcopy_'
...
    516985:     binding file libtest_ld_openblas.so [0] to /usr/lib/x86_64-
               linux-gnu/libopenblas.so.0 [0]: normal symbol 'dcopy_'
...
```

这表明两个扩展中的两个 `dcopy_` 函数调用被绑定到了不同的 BLAS 库。

当导入两个库（或存储在不同目录中的相同库）时，默认情况下，动态链接器会为每个库独立解析符号。请注意，此行为受 `dlopenflags` 设置的影响，该设置可通过 `sys.getdlopenflags()` 访问。一些软件包，如 MKL 和 PyTorch，可能会更改此设置并导致符号冲突 [16,17]。每个 Python 扩展都可以有自己的全局符号定义，这些定义将被解析到不同的内存地址。这与运行单个 C/C++ 可执行文件不同。在 C/C++ 可执行文件中，如果多个共享库包含同名函数，则只会使用其中一个，通常是依赖库中首次出现的那个。

在为每个扩展解析函数符号时，动态链接器会读取 ELF 头中的 `NEEDED` 条目（可通过 `readelf -d` 检查）以确定依赖库。为了定位这些库，链接器随后会搜索 ELF 头中指定的 `RUNPATH`（或 `RPATH`）、`LD_LIBRARY_PATH` 和 `ld.so.cache` 中的路径，直到找到匹配项。在上面的例子中，两个扩展在其 `NEEDED` 条目中包含不同的 BLAS 库。动态链接器能够在不同的依赖项中毫无歧义地解析 `dcopy_` 符号。

当系统包含多个版本的库时，链接器可能会选择错误的版本。这个问题在 C/C++ 和 Python 程序中都会遇到。为了解决这个问题，一种策略是显式配置 `-Wl,-rpath` 选项，如第 8.2.4 节所述。另一种方法是使用 `auditwheel` 工具，该工具将库及其版本信息嵌入到 Python 包中。此工具在第 1 章的第 1.3.4 节中进行了探讨。

### 8.4 Fortran 接口

Fortran 是科学应用中流行的语言。许多量子化学程序完全用 Fortran 编写，特别是对于几十年前启动的项目。

有几种方法可以将 Fortran 与 Python 接口。一种方法是使用 FFI（通过 `ctypes` 或 `cffi` 库）从 Python 调用 Fortran 函数，这得益于 Fortran/C 的互操作性。另一种方法涉及使用专门的工具，如 `f2py`。`f2py` 通过自动生成必要的接口 C 代码来简化此过程。

#### 8.4.1 用于 Fortran 的 ctypes

Fortran 使用与 C 语言不同的 ABI 约定。这导致 Fortran 与 Python 之间的接口处理方式与 C 和 Python 之间的不同。下面，我们概述了可能遇到的关键差异。更多信息可以在 Fortran/C 互操作性文档 [18] 和编译器手册 [19] 中找到。

- *Fortran 函数（或子程序）名称。* 编译 Fortran 程序时，编译器会对 Fortran 函数名称进行名称修饰。更具体地说，此过程使 Fortran 函数名称不区分大小写，并通过添加下划线来修改这些名称。例如，GNU 和 Intel Fortran 编译器（`gfortran` 和 `ifort`）将函数名称转换为小写并在其后附加单个下划线 [20]。名称修饰过程因编译器和操作系统而异。在开发 Fortran-Python 接口时，了解编译器和操作系统如何管理此过程至关重要。
- *参数传递方式。* Fortran 通过引用传递所有参数，这意味着在函数内部对参数的任何修改都会反映在该函数外部。这与 C 不同，C 中参数是按值传递的。
- *字符串的处理。* Fortran 和 C 处理字符串的方式不同。C 字符串以 `NUL` 字符终止，而 Fortran 单独维护字符串的长度信息。当字符串传递给 Fortran 函数时，也必须提供它们的长度。传递字符串参数的约定，包括如何处理长度信息，取决于编译器和平台。对于 `gfortran` 和 `ifort`，字符串作为指针传递，其长度信息附加在参数列表的末尾 [21]。

下面是一个基于 `gfortran` 编译器和 Python `ctypes` 模块的 Python-Fortran 接口示例。考虑一个提供多个子程序用于数据复制的 Fortran 程序：

```fortran
subroutine dcopy(len, inArray, outArray)
    integer*4, intent(in) :: len
    real*8, intent(in) :: inArray(*)
    real*8, intent(out) :: outArray(*)
    integer :: i
    do i = 1, len
        outArray(i) = inArray(i)
    end do
end subroutine

subroutine strcopy(inStr, outStr)
    character(*), intent(in) :: inStr
    character(*), intent(out) :: outStr
    print*, inStr
    outStr = inStr
end subroutine
```

假设其文件名为 `fcopy.f90`，我们可以编译此代码以生成共享库 `libfcopy.so`。

```
$ gfortran -fPIC -shared -o libfcopy.so fcopy.f90
```

以下是创建 Python 接口的代码。

```python
import ctypes
import numpy as np

libcopy = ctypes.CDLL('libfcopy.so')
libcopy.dcopy_.argtypes = [          # (1)
    ctypes.POINTER(ctypes.c_int),
    ctypes.c_void_p,
    ctypes.c_void_p,
]
libcopy.strcopy_.argtypes = [        # (2)
    ctypes.c_char_p,
    ctypes.c_char_p,
    ctypes.c_size_t,  # inStr 的长度
    ctypes.c_size_t,  # outStr 的长度
]

def dcopy(a: np.ndarray) -> np.ndarray:
    assert a.dtype == np.float64
    assert a.ndim == 1
    assert a.flags.contiguous
    b = np.empty_like(a)
    size = ctypes.c_int(a.size)
    libcopy.dcopy_(ctypes.byref(size), a.ctypes, b.ctypes)
    return b

def strcopy(a: bytes) -> bytes:
    assert isinstance(a, bytes)
    b = bytes(len(a))
    libcopy.strcopy_(a, b, len(a), len(b))
    return b
```

为了适应 gfortran 使用的名称修饰方案，我们在 Python 中使用函数名 `dcopy_` 和 `strcopy_`。在 `strcopy` 函数中，每个字符串的长度需要附加在参数列表的末尾。长度参数是 `size_t` 类型，并且根据 gfortran 约定 [21]，此变量是按值传递的。

Fortran 还支持通过 `function` 关键字定义子程序，这些子程序旨在返回一个值。向这些子程序传递参数的方法与子程序相同。返回值可以通过 ctypes 中函数的 `restype` 属性访问。例如，下面是一个计算向量欧几里得范数的 Fortran 函数：

#### 8.4.2 f2py 编译器

Python 与 Fortran 之间的 ctypes 接口需要深入理解 Fortran 的 ABI 约定，这可能难以开发和维护。f2py 编译器提供了一种解决方案，它将 Fortran 函数的签名转换为中间 C 代码。这段 C 代码充当 Python 和 Fortran 之间通信的桥梁。f2py 是 NumPy 库 [22] 的一个组件。

例如，要为前面的示例编译 Fortran 扩展，我们可以使用 f2py 扫描 Fortran 源代码并生成一个名为 `fcopy.pyf` 的初步签名文件。

```
$ f2py -m fcopy fcopy.f90 -h fcopy.pyf
```

签名文件的内容如下：

```
$ cat fcopy.pyf
!     -*- f90 -*-
! Note: the context of this file is case sensitive.

python module fcopy ! in
    interface ! in :fcopy
        subroutine dcopy(len_bn,inarray,outarray) ! in :fcopy:fcopy.f90
integer*4, optional,intent(in),check(len(inarray)>=len_bn),
depend(inarray) :: len_bn=len(inarray)
real*8 dimension(len_bn),intent(in) :: inarray
real*8 dimension(len_bn),intent(out),depend(len_bn) :: outarray
end subroutine dcopy
subroutine strcopy(instr,outstr) ! in :fcopy:fcopy.f90
character*(*) intent(in) :: instr
character*(*) intent(out) :: outstr
end subroutine strcopy
end interface
end python module fcopy

! This file was auto-generated with f2py (version:1.21.6).
! See http://cens.ioc.ee/projects/f2py2e/
```

此签名文件旨在生成中间 C 代码。然而，在继续生成代码之前，需要解决此签名中的一个问题。在 `strcopy` 块中，输出参数 `outStr` 的长度未定义。鉴于输入参数 `inStr` 的长度可以在运行时从实际字符串参数中确定，我们可以使用语句 `len=slen(inStr)` 让 `outStr` 的长度与 `inStr` 匹配。完善签名文件后，我们得到一个修订后的签名文件。

```
python module fcopy
interface
subroutine dcopy(len, inArray, outArray)
integer*4,intent(in,hide),depend(inArray) :: len_bn=len(inArray)
real*8,dimension(len_bn),intent(in) :: inArray
real*8,dimension(len_bn),intent(out),depend(len_bn) :: outArray
end subroutine

subroutine strcopy(inStr, outStr)
character(*),intent(in) :: instr
character(len=slen(inStr)),intent(out) :: outstr
end subroutine
end interface
end python module fcopy
```

接下来，我们可以使用 `gfortran` 编译 Fortran 源代码，并使用 `f2py` 编译签名文件：

```
$ gfortran -FPIC -shared -o libcopy.so fcopy.f90
$ f2py -c -m fcopy fcopy.pyf -L. -lcopy
```

输出是一个共享库 `fcopy.cpython-310-x86_64-linux-gnu.so`，可以作为 Python 模块导入。

```
import fcopy
import numpy as np

def dcopy(a: np.ndarray) -> np.ndarray:
    assert a.dtype == np.float64
    assert a.ndim == 1
    assert a.flags.contiguous
    return fcopy.dcopy(a)

def str_copy(a: bytes) -> bytes:
    assert isinstance(a, bytes)
    return fcopy.strcopy(a)
```

最后，让我们讨论如何将 `f2py` 接口集成到 Python 构建系统中。您可能已经注意到 `numpy.distutils` 模块，它提供了 `Extension` 类来在 `setup.py` [23] 中编译 Fortran 代码和 `f2py` 接口。该工具是基于 Python 标准库 `distutils` 开发的，与 `setuptools` 包中的 `Extension` 类不兼容。换句话说，应避免在同一个 `setup.py` 脚本中使用 `numpy.distutils` 和 `setuptools`。如果我们选择使用 `setuptools` 进行打包，如何使用 `setuptools` 编译 Fortran 扩展和 `f2py` 接口？为了解决这个问题，我们可以使用 `f2py` 编译器手动生成中间 C 文件：

```
$ f2py -m fcopy fcopy.pyf
```

此命令生成两个额外的中间文件 `fcopy-f2pywrappers.f` 和 `fcopymodule.c`。然后，我们可以将 `fcopymodule.c` 视为常规 C 代码，并仅使用 `setuptools` 中的 `Extension` 类来编译这个中间 C 文件。

### 8.5 Rust 接口

近年来，Rust 语言因其现代设计和令人印象深刻的特性而日益流行。Rust 的一个突出特点是其性能，可与 C/C++ 相媲美。此外，Rust 的所有权系统强制执行严格的编译时内存安全检查，这有效地消除了 C 和 C++ 等语言中的许多内存泄漏问题。这些特性使得 Rust 成为需要高性能和安全性的科学应用的引人注目的选择。

将 Rust 集成到 Python 项目中有几种方法。Rust 社区提供了 `PyO3` 包，它通过 Python/C API 生成 Python 绑定。由于 Rust 与 C 的互操作性，也可以通过其 FFI 使用 Rust 库。通过利用 `ctypes` 和 `cffi` 等工具，可以在 Python 中动态加载 Rust 库，类似于加载标准 C 库的方式。

要使用 FFI 访问 Rust 扩展，第一步是将 Rust 代码编译为可动态加载的库。以前面的 `dcopy` 扩展为例，我们可以使用以下命令创建一个 Rust 项目 `rust_copy`：

```
$ cargo new --lib rust_copy
```

然后，编辑 `Cargo.toml` 文件以启用动态库的编译。

```
[package]
name = "rcopy"
version = "0.1.0"

[lib]
crate-type = ["cdylib"]
```

函数 `dcopy` 可以在 `src/lib.rs` 中定义。

```
#[no_mangle]
pub extern "C" fn dcopy(len: i32, input: *mut f64, output: *mut f64) {
    let size = len as usize;
    let i_vec = unsafe { std::slice::from_raw_parts(input, size) };
    let o_vec = unsafe { std::slice::from_raw_parts_mut(output, size) };

    for i in 0..size {
        o_vec[i] = i_vec[i];
    }
}
```

为了确保与 C ABI 兼容，指定了 `pub extern "C"` 符号以禁用库中的函数名修饰。此外，Rust 函数的参数必须与 C 内置数据类型兼容。

接下来，我们可以执行命令 `cargo build` 来编译项目，这将在 `target/debug` 目录中生成一个名为 `librcopy.so` 的共享库。该库可以像常规 C 库一样，由 Python 中的 `cffi` 或 `ctypes` 加载。

```
import ctypes

c_double_p = ctypes.POINTER(ctypes.c_double)
nparray_p = np.ctypeslib.ndpointer(ctypes.float64, ndim=1)
librcopy = ctypes.CDLL('target/debug/librcopy.so')
librcopy.dcopy.argtypes = [ctypes.c_int, nparray_p, nparray_p]

def dcopy(a: np.ndarray) -> np.ndarray:
    assert a.dtype == np.float64
    assert a.ndim == 1
    assert a.flags.contiguous
    b = np.empty_like(a)
    librcopy.dcopy(a.size, a, b)
    return b
```

### 总结

在本章中，我们探讨了几种将 Python 与外部编程语言进行接口的方法。对于使用命令行输入的软件，可以使用 Python `subprocess` 模块开发接口。如果外部程序在内存中提供了可访问的函数，则可以使用 Python/C API 或外部函数接口（FFI）开发接口。通过运用这些接口技术，我们演示了如何将用 C、C++、Fortran 和 Rust 编写的程序集成到 Python 中。

Python/C API 是开发可导入模块接口的标准方法。尽管 Python/C API 开销低且可移植性更好，但编写 Python/C API 代码通常复杂且繁琐。对于 C 和 C++ 项目，Cython 和 `pybind11` 等工具可以自动生成接口，从而简化开发 Python/C API 接口的过程。FFI 为集成动态库提供了更简单的开发过程。可以使用 `ctypes` 和 `cffi` 等工具将 Python 与其他语言编写的库连接起来。然而，FFI 通常会产生更多开销，并且其接口不如 Python/C API 方法那样健壮。

在 Python 中集成外部库时，我们可能会遇到一些在纯 Python 程序中不存在的技术挑战。我们需要理解 Python 与其他语言之间数据类型的差异，以避免由数据类型不兼容引起的错误。对外部语言的接口引入了指针，这可能导致 Python 中的内存泄漏。应仔细管理指针和相关内存缓冲区的生命周期，以避免内存泄漏。外部库通常具有运行时依赖性。外部库中的运行时路径和重复符号可以像典型的 C/C++ 程序一样进行管理。

### 参考文献

- [1] GNU Compiler Collection Team, Gcc documentation - half-precision floating point, https://gcc.gnu.org/onlinedocs/gcc/Half-Precision.html, 2024.
- [2] The Clang Team, Clang documentation - half-precision floating point, https://clang.llvm.org/docs/LanguageExtensions.html#half-precision-floating-point, 2024.
- [3] NumPy Developers, Numpy reference - data types, https://numpy.org/doc/stable/reference/arrays.dtypes.html, 2024.

## 第304页 第8章 外部语言接口

[4] E.V. Smith, Pep 557 – 数据类, https://peps.python.org/pep-0557/, 2017年6月.
[5] D. Bader, Python的实例、类和静态方法揭秘, https://realpython.com/instance-class-and-static-methods-demystified, 2024.
[6] A. Rigo, M. Fijalkowski, Cffi 文档, https://cffi.readthedocs.io/en/latest/, 2024.
[7] P. Goldsborough, 自定义 C++ 和 CUDA 扩展, https://pytorch.org/tutorials/advanced/cpp_extension.html, 2024.
[8] W. Jakob, pybind11 — C++11与Python之间的无缝操作, https://pybind11.readthedocs.io/en/stable/index.html, 2024.
[9] Intel Corporation, Intel oneapi 数学核心库链接行顾问, https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html, 2024.
[10] R.E. Bryant, D.R. O’Hallaron, 《计算机系统：程序员的视角》, 第2版, Addison-Wesley出版公司, 美国, 2010.
[11] H. Arora, 面向初学者的Linux nm命令教程, https://www.howtoforge.com/linux-nm-command/, 2024.
[12] Python Software Foundation, Python文档 - ctypes: 指定所需的参数类型, https://docs.python.org/3/library/ctypes.html#specifying-the-required-argument-types-function-prototypes, 2024.
[13] A. Rigo, M. Fijalkowski, Cffi 文档 - 使用 ffi/lib 对象, https://cffi.readthedocs.io/en/latest/using.html, 2024.
[14] M. Kerrisk, ld.so(8) — Linux手册页, https://man7.org/linux/man-pages/man8/ld.so.8.html, 2024.
[15] M. Kerrisk, 《Linux编程接口：Linux和UNIX系统编程手册》, 第1版, No Starch Press, 美国, 2010.
[16] PyTorch developers, Pytorch github issue - 避免使用 rtld_global 加载, https://github.com/pytorch/pytorch/issues/3059, 2024.
[17] NumPy Developers, Numpy github issue - 我们希望如何链接mkl，以及一个缺失符号的问题, https://github.com/numpy/numpy/issues/24824, 2024.
[18] FortranWiki, Fortran wiki - C互操作性, https://fortranwiki.org/fortran/show/C+interoperability, 2024.
[19] GNU Compiler Collection Team, Gfortran 文档 - 命名和参数传递约定, https://gcc.gnu.org/onlinedocs/gfortran/Naming-and-argument-passing-conventions.html, 2024.
[20] GNU Compiler Collection Team, Gfortran 文档 - 命名约定, https://gcc.gnu.org/onlinedocs/gfortran/Naming-conventions.html, 2024.
[21] GNU Compiler Collection Team, Gfortran 文档 - 参数传递约定, https://gcc.gnu.org/onlinedocs/gfortran/Argument-passing-conventions.html, 2024.
[22] P. Peterson, F2py: 一个连接Fortran和Python程序的工具, 《国际计算科学与工程杂志》4 (4) (2009) 296–305, https://www.inderscience.com/info/inarticle.php?artid=29165.
[23] NumPy Developers, F2py 和构建系统 - 通过 numpy.distutils 使用, https://numpy.org/doc/stable/f2py/buildtools/distutils.html, 2024.

## 第9章 程序性能优化

性能是量子化学程序中的一个核心关注点。尽管人们正在付出巨大努力来提高Python实现的效率[1]，但其在量子化学应用中的性能仍然不足。像NumPy和SciPy这样的库显著加速了Python中数值计算的性能，使量子化学应用变得更加可行。然而，与经过良好优化的C/C++程序相比，仍然存在明显的性能差距。

如何让一个Python量子化学程序运行得更快？有人可能会说，用C++重写程序。虽然用C++重写Python代码是一种选择，但无需诉诸C++编程，通过其他各种方法也能实现同样的性能提升。我们如何以最小的成本优化Python程序，最好不用编写C++代码？这是本章的主要关注点。

性能优化涉及各种类型的知识。盲目地用C/C++重写Python代码并不会神奇地提升性能。C/C++主要减少了Python解释器执行的动态分派成本。为了达到最佳性能，除了重写代码之外，还需要额外的努力。在转向C/C++解决方案之前，可以采用以下几种策略来优化Python程序的性能：

- 在Python程序中进行性能优化应采取哪些步骤？
- 可以使用哪些性能分析方案？应如何解释性能分析输出？
- 程序中的瓶颈是什么？如何识别每个瓶颈？优化这些瓶颈需要哪些策略？
- 如果I/O操作是瓶颈，可以采用哪些技术来优化I/O性能？
- 执行一条Python语句的成本是多少？C/C++中相应的成本是多少？用C/C++重写特定Python代码片段可以预期获得多少性能提升？
- 如何从字节码和Python解释器源代码的角度准确估算Python代码的成本？
- 有哪些工具可用于编译Python代码？对于特定项目应选择哪一个？
- Python JIT编译将如何提升性能？在哪些场景下，编译型语言是唯一适用的，而Python JIT编译或其他编译技术不适用？
- 如何利用记忆化和惰性求值等编程技术来优化性能？

### 9.1 性能优化原则

**优化策略**
为了提高程序的执行速度，可以采用多种策略，包括改进算法、优化实现以及利用并行计算技术。
改进算法通常是最有效的方法。通过应用改进的算法，可以在无需额外计算资源的情况下实现显著的速度提升或处理更大规模的问题。
并行计算也能提高程序执行速度并处理更大的系统。然而，并行化会引入额外的复杂性和挑战，例如非确定性行为、故障率增加以及可扩展性限制。
在不改变底层算法的情况下优化代码实现，则介于两者之间。它包含的技术比设计新算法或开发并行性相对更易于管理。此选项侧重于重构代码使其更硬件友好、改进数据结构以实现高效数据访问，以及利用外部工具或库来加速程序。

**优化流程**
通常，Python代码实现的优化可以通过以下步骤进行：

1.  建立一个正确的版本作为参考点，这构成了单元测试的基础，以确保未来重构的正确性。
2.  建立基准测试以验证优化的有效性。
3.  对程序进行性能分析以识别慢的部分。
4.  一次优化一个函数，并定期运行测试以确保正确性。
5.  为每个有效的优化建立版本，可用于未来参考和潜在的回滚。

**成本估算**
理解与各种计算操作相关的计算成本是非常有益的。
了解Python和C/C++语句的成本可以为程序优化提供有价值的见解。这些知识可以帮助我们识别代码中哪些部分可以更高效地执行，并估算如果用C/C++重写代码可能带来的潜在性能提升。更好地理解这些成本，我们可能从一开始就能设计出合适的数据结构和算法。

与操作系统相关的成本是影响性能的另一个重要因素，但常常被忽视。这些开销在Python和C/C++程序中都可能遇到。用C/C++重写Python程序不太可能最小化这种开销。它们很难用传统方法进行优化。

#### 9.1.1 Python与C/C++操作的成本比较

CPU可以以非常高的速度执行计算。CPU的工作频率通常在几GHz范围内。这意味着每个CPU周期所花费的时间非常短，通常约为0.5纳秒甚至更少。大多数计算机设备无法匹配CPU的处理速度。在程序中执行单个操作通常比CPU的运行速度慢。为了相对于CPU性能来衡量速度，我们可以使用CPU周期作为度量单位。

Python执行其指令的速度有多快？表9.1展示了常见Python操作的成本估算（以CPU周期为单位）。作为比较，C/C++中的单个操作通常开销小于10个CPU周期。这些估算未考虑缓存未命中的影响，而这是C/C++代码性能的一个关键因素。一次冷（之前未访问过的）内存访问可能导致超过100个CPU周期的惩罚。这些性能惩罚在Python程序中也可以观察到。

当比较C/C++中的单个操作与Python中的操作时，可以预期多大的性能差异？下面，我们总结并比较了Python操作及其对应的C/C++操作的成本。

### 原子指令

常规的原子Python指令通常消耗50 - 100个CPU周期。以下情况是属于此类别的原子Python操作示例：

-   算术表达式，例如 `a * b`；
-   索引列表或元组中的元素；
-   引用对象的属性；
-   子句 `for i in range(n)` 中的单次迭代步骤。

C/C++中对应的操作通常只消耗几个CPU周期。对于这些操作，原生C/C++程序和Python代码之间的性能差异在10到100倍之间。

请注意，单个Python语句可能是一个涉及多个原子指令执行的复杂操作。例如，Python中的 `import module` 语句就是一个复杂操作。`dis` 库可以告诉我们一个Python语句如何被分解为单个指令。通过累加成本

## 308 第9章 程序性能优化

表9.1 Python操作成本估算。

| 操作 | 代码示例 | 估算成本 / CPU周期 |
| :--- | :--- | :--- |
| 赋值 | `a = ...` | 10 - 20 |
| 引用局部变量 | | 10 - 20 |
| 引用常量 | `200` | 10 - 20 |
| 引用全局变量 | | 100 |
| 引用属性 | `object.a` | 100 |
| 创建元组 | `(3, 5, 7)` | 50 - 100 |
| 创建列表 | `[3, 5, 7]` | 100 |
| 创建字典 | `{3: 5}` | 100 |
| 创建集合 | `{3, 5, 7}` | 100 |
| 创建实例 | `object = cls()` | > 200 |
| 创建NumPy数组 | `a = np.asarray()` | > 1000 |
| 索引列表/元组 | `a[i]` | 50 |
| 索引数组 | `a[i]` | 200 |
| 索引张量 | `h[i,j,k,l]` | 400 |
| 字典查找 | `dct[key]` | 100 |
| 字典插入 | `dct[key] = val` | 100 |
| 单个算术表达式 | `+, *, /, &, ==, abs(), ...` | 50 - 100 |
| 列表追加 | `lst.append(3)` | 100 |
| 列表推导式 | `[... for x in ...]` | 20 - 50 |
| 字典推导式 | `{x: ... for x in ...}` | 100 |
| 解包序列 | `*tup` | 100 |
| 解包字典 | `**dct` | 100 - 200 |
| Range迭代器 | `for _ in range(n)` | 10 - 20 |
| Enumerate | `for i, _ in enumerate(...)` | 100 |
| zip | `for x, y in zip(xs, ys)` | 100 |
| 分支 | `if ... else ...` | 10 - 20 |
| 数据类型转换 | `float(3.2), np.array(lst)` | 100 - 10,000 |
| 调用函数 | `fn(...)` | > 100 |
| 调用方法 | `object.method(...)` | > 100 |
| 显示 | `print()` | > 10,000 |
| eval | | > 10,000 |
| exec | | > 10,000 |

通过分析单个原子指令的成本，我们可以估算复杂Python操作的总体成本。我们将在第9.3节中更详细地探讨`dis`库和Python语句的优化。

## 字典查找

Python中的字典查找比常规原子指令稍慢，估算约为100个CPU周期或更多，具体取决于键的数据类型。字典查找过程涉及两个步骤：哈希和键查找。Python内置数据类型的哈希函数是用C实现的。它们的实现可以在名为`[datatype]object.c`的各种Python源代码文件中找到，函数名为`[datatype]_hash`。

对于标量对象，如整数、浮点数、布尔值和字节的单个元素，哈希过程极其快速，成本估算约为10 - 30个CPU周期。考虑到后续的查找函数和其他Python对象相关操作，字典查找的总体成本仍保持在100个CPU周期左右。对于容器，如元组、集合或字符串，哈希成本与对象内的元素数量成正比。

`unordered_map`是C++中与Python字典等效的数据结构。C++中有各种`unordered_map`和哈希函数的实现[2]。它们在不同任务上的性能可能有所不同。`unordered_map`的效率在很大程度上受到哈希函数性能的影响。对于标准C++数据类型，使用`std::hash`访问`unordered_map`的估算成本接近100个CPU周期，这与Python字典的性能相当。因此，将Python字典转换为C++ `unordered_map`不太可能带来显著的性能提升。

## 引用变量

在Python中引用全局变量需要在全局命名空间中进行字典查找。其成本与使用字符串类型键从字典中检索值相当，大约为100个CPU周期。

与全局变量不同，函数内的局部变量不存储在字典中。相反，它们通过直接索引C数组来访问，这个过程通常只需要大约1个CPU周期。Python解释器执行的后续操作会将成本增加约10个CPU周期。因此，访问局部变量可能比访问全局变量快5 - 10倍。

在C/C++中，引用或赋值局部变量大约需要1个CPU周期。引用类的属性成本略高，需要2 - 3个CPU周期。C/C++在引用局部变量方面比Python快大约10倍。

在C++中索引向量（或C中的数组）的元素，在理想情况下（在向量化代码中）仅消耗1个CPU周期。与Python中的显式迭代相比，这可以带来高达100倍的性能提升。

## NumPy数组中的向量化操作

NumPy中的向量化操作可以像优化良好的C/C++实现一样快。粗略估算成本为每个元素3到5个CPU周期。然而，操作NumPy数组的单个元素效率低下，比操作常规Python列表或元组更慢。

C/C++中的单个算术表达式需要3到5个CPU周期，这比Python中的算术表达式快近10倍。在向量化场景中，成本可以降低到每个单独的算术表达式仅1个CPU周期。如果向量化代码满足SIMD（单指令多数据）模式，CPU可以利用SIMD指令在单个周期内执行多个操作。例如，AVX2指令集可以在一个周期内处理16个浮点运算。这表明在计算密集型Python代码中存在巨大的性能优化潜力。通过适当的优化，可以实现超过1000倍的性能提升。

## 分支

Python中`if ... else ...`分支的成本相对较低，约为10个CPU周期。此估算未考虑评估条件的成本。评估条件需要多条指令，消耗超过100个CPU周期。

C/C++中的分支通常因高延迟而被视为计算成本高昂。某些硬件支持基于分支预测的推测执行。如果预测准确，分支成本可降低到仅1个CPU周期，这种情况在循环控制语句中经常遇到。我们将在后面更详细地讨论分支的延迟。

## 函数调用

Python函数调用过程通常至少需要100个CPU周期。此外，Python解释器在发出调用之前需要引用每个输入参数，每个参数大约需要10 - 20个CPU周期。函数调用涉及将执行帧和环境转移给被调用者的过程。在此过程中，被调用者执行诸如分派输入参数、将其分配到局部变量数组等操作。这些过程是函数调用开销的主要来源，尽管它们都是用C实现的，不涉及Python解释器的任何操作。

如果函数参数包括可变长度参数（`*args`）和关键字参数（`**kwargs`），函数调用过程需要构建元组或字典作为中间变量，额外增加50到100个CPU周期。

C/C++中直接函数调用的成本约为10个CPU周期，比Python快大约10倍。然而，在C/C++中调用*虚方法*比直接函数调用慢得多，需要近100个CPU周期。如果Python类的方法被转换为C/C++类的虚方法，性能收益可能不会很显著。

## 数据类型转换

Python中数据类型转换的成本差异很大。算术表达式内的隐式数据类型转换，例如在表达式`8*2.5`中将整数转换为浮点数（8 → 8.0），开销可以忽略不计。显式数据类型转换，如标量变量的`int(1.25)`或`float(15)`，成本与常规函数调用相当，范围在100到200个CPU周期之间。当类型转换涉及字符串时，如`float('3.75')`或`str(20)`，成本要高得多，可能需要200 - 2000个CPU周期。`numpy.ndarray`与Python之间的转换...列表或元组的转换成本尤其高昂。例如，使用 `np.array(lst)` 将列表转换为数组，不仅会产生创建新 `numpy.ndarray` 的开销，还需要对列表中的每个元素进行显式的数据类型转换。这个转换过程可能需要数千甚至更多的 CPU 周期才能完成。

在 C/C++ 中，字符/字符串与数值之间的数据类型转换同样代价高昂。特别是，使用 C/C++ 中的 `std::cin` 或 `scanf` 执行这些转换可能需要 100 - 1000 个 CPU 周期。也就是说，用 C/C++ 重写文本解析器来处理字符串数据和处理类型转换，可能不会带来显著的性能提升。

## I/O 操作

使用 Python 文件对象的 `.read()` 方法读取数据块受限于磁盘性能。写入数据块通常更快，因为写操作是缓冲的。Python 中的读写操作只是在操作系统高度优化的 `read` 和 `write` 函数上增加了可忽略不计的开销。在这种情况下，使用 C/C++ 代码并不能提供性能优势。

## 运行 shell 命令

在 Python 中执行 shell 命令的开销是相当大的。像 `subprocess.call` 或 `os.system` 这样的函数可能会产生接近 1 毫秒的开销。当同一内存空间中的函数调用适用时，我们应该选择直接函数调用，而不是执行 shell 命令。这项技术在第 8 章中已经探讨过。

总之，用 C/C++ 重写 Python 代码可以根据具体任务提供不同程度的改进。通常，用 C/C++ 重写 Python 代码可以带来 10 到 50 倍的速度提升。

#### 9.1.2 硬件和操作系统开销

与硬件和操作系统相关的开销会影响 Python 程序和重写的 C/C++ 程序的性能。

## 内存分配

通常，内存分配是一项昂贵的操作。内存分配的成本不是一个固定值。分配内存所需的时间取决于多种因素，包括内存分配器库、操作系统、硬件架构、要分配的大小以及运行时系统负载。粗略估计，我们可能会遇到 100 - 10,000 个 CPU 周期的开销。使用 `malloc` 函数分配内存时，其成本不可忽略。在并行程序中，由于 `malloc` 不可扩展，这种代价会变得更加严重。为了解决这个问题，Python 实现了自己的内存分配器 `_PyObject_Malloc`，用于为小于 512 字节的对象分配内存。在使用 C/C++ 优化计算密集型 Python 代码时，可以通过避免频繁的内存分配来提高性能。量子化学程序中的一个例子是积分计算，我们将在第 12 章中讨论。

## 缺页

程序通过小的 *页* 与主存交互，当所需的页不在主存中时，就会发生 *缺页* [3,4]。当缺页发生时，操作系统和硬件必须执行昂贵的工作来初始化该页，这可能消耗数千个 CPU 周期（大约几微秒）。在访问新分配内存中的数据时，缺页是常见的，例如由 `numpy.empty` 函数创建的数据缓冲区。与重用先前分配的缓冲区相比，填充新分配的数据缓冲区需要更多时间。在下面的基准测试中，你可以观察到将数据填充到新分配数组中所涉及的开销。

```
In [1]: buf = np.empty((1000,1000,1000))

In [2]: %time buf[:] = 0.0
CPU times: user 193 ms, sys: 1.73 s, total: 1.93 s
Wall time: 1.95 s

In [3]: %time buf[:] = 0.0
CPU times: user 582 ms, sys: 0 ns, total: 582 ms
Wall time: 581 ms
```

第一次赋值触发了大量缺页，并在执行数据填充操作之前频繁暂停以进行页面初始化。第二次测试主要涉及 CPU 和内存之间的数据传输，反映了内存带宽。这些测试中的成本差异可以归因于缺页的影响。

为了减少缺页的发生，建议尽可能重用内存缓冲区，并在程序中保持最小的内存占用。例如，许多 NumPy 函数提供了 `out` 关键字，它用作存储返回结果的缓冲区。通过利用 `out` 缓冲区，我们可以减少内存占用并提高 NumPy 函数的性能。

## 上下文切换

上下文切换是操作系统用于在多个进程或线程之间共享 CPU 资源的基本机制。它们在操作系统内核空间中隐式发生，用户程序无法直接管理。上下文切换涉及保存正在运行的进程（或线程）的当前状态并恢复另一个状态。上下文切换是一项资源密集型任务。每次切换可能会给计算时间增加 1 - 10 微秒的开销。

在 Python 中，对于由 `threading` 模块创建的线程，上下文切换的开销通常不是问题。这在很大程度上是由于全局解释器锁，它限制了 Python 字节码的并行执行。然而，在使用 `multiprocessing` 模块或 OpenMP 的场景中，请求过多的进程或线程可能导致更频繁的上下文切换和系统内核空间中增加的开销。

#### 9.1.3 延迟和吞吐量

延迟和吞吐量是影响代码性能的两个关键指标：

- 延迟是指计算机完成一项操作所需的时间。
- 吞吐量（或某些设备的带宽）衡量在特定时间段内可以完成的操作数量。

在最简单的情况下，计算机将同步地一个接一个地执行请求。计算机处理请求越快，实现的吞吐量就越高。换句话说，完成一项任务所需的时间（延迟）与吞吐量成反比。

然而，由于各种技术原因，减少延迟通常非常具有挑战性。这可能会限制同步执行模式下的整体吞吐量。一些计算机硬件可以以 *并发模式* 工作，这允许计算机在不等待前一个任务完成的情况下启动新任务。并发模式解耦了延迟和吞吐量，即使执行单个任务的延迟仍然很高，也能实现高吞吐量。

表 9.2 展示了与量子化学程序优化相关的硬件和设备的延迟和吞吐量。我们将在下面进一步分析它们的延迟和吞吐量。

## CPU

CPU 采用流水线 [5] 来实现低延迟。现代 X86 CPU 具有较长的流水线，有 20 - 30 个阶段来完成一个操作。CPU 以高时钟频率运行，以缩短每个阶段的时间周期。如果一个操作（如分支）阻塞了流水线，代价将是显著的。CPU 将不得不刷新并恢复整个流水线，导致 20 - 30 个 CPU 周期的延迟。

| 设备 | 延迟 | 吞吐量 |
| :--- | :--- | :--- |
| CPU 寄存器 | 1 个周期 | 10,000 MIPS/核心 |
| L1 缓存 | 4-5 个周期 | |
| L2 缓存 | 10-20 个周期 | |
| L3 缓存 | 50 个周期 | |
| 内存 | 200-300 个周期 | 10 - 20 GB/s |
| 局域网 | 1 μs | 10 GB/s |
| 固态硬盘 | 0.1 ms | 1 - 10 GB/s |
| 机械硬盘 | 10 ms | 100 MB/s - 1 GB/s |
| 互联网（广域网） | 100 ms | 1 MB/s - 10 MB/s |

另一方面，每个 CPU 核心包含多个执行单元。这一特性允许 CPU 在每个周期执行多条指令，实现并行执行。以每秒百万条指令（MIPS）衡量的吞吐量可以超过 CPU 的运行频率。

## CPU 缓存

从内存中检索数据的延迟是影响 CPU 性能的关键因素。为了缓解这个问题，CPU 芯片配备了各种类型的缓存，例如 L1I（L1 指令）缓存、L1D 缓存（L1 数据）、L2 缓存、TLB（转换后备缓冲区）缓存。

L1 缓存专门针对速度进行了优化，数据索引仅产生 4 到 5 个周期的延迟。然而，代价是 L1 缓存的大小有限。例如，现代 X86 CPU 通常每个核心只有 32 KB 的 L1 缓存。由于设计快速 L1 缓存的复杂性，未来不太可能拥有更大的 L1 缓存。L2 缓存比 L1 缓存慢，延迟为 10 - 20 个周期。L3 缓存促进了不同 CPU 核心之间的数据共享。它的延迟通常介于 L2 缓存和主存之间，大约 50 个 CPU 周期。有关 CPU 缓存延迟的更详细信息，可以参考英特尔文档 *Intel 64 and IA-32 Architectures Optimization Reference Manual* [6]。

没有必要密切监控缓存的吞吐量。L1 和 L2 缓存可以以与 CPU 工作频率相同的速度运行，实现每个周期 1 或 2 次缓存访问的吞吐量。

## 内存

从冷内存中访问数据（发生在缓存未命中时）的延迟为 200 到 300 个 CPU 周期。内存带宽约为每个通道 20 GB/s。在考虑多个通道后，内存访问的总吞吐量可以达到近 100 GB/s。应该注意的是，内存带宽由所有 CPU 核心共享。每个 CPU 核心的平均带宽实际上相当有限。

## 存储

访问硬盘驱动器（HDD）或固态硬盘（SSD）上数据的延迟是性能的关键因素。HDD 的延迟约为 10 毫秒。SSD 表现更好，比 HDD 快大约 100 倍，延迟约为 0.1 毫秒。强烈不建议在 HDD 或 SSD 上操作单个数据，因为这可能导致数百万个 CPU 周期的浪费。对于存储相关操作，以更大的块或批处理方式处理数据更有效且更可取。

## 网络

不同网络设备的性能可能差异很大。有些网络连接可以实现比磁盘访问更快的数据传输速率。高-

#### 9.1.4 优化延迟与吞吐量的策略

同时实现低延迟和高吞吐量虽然非常理想，但极其困难。硬件发展的趋势正从面向延迟转向面向吞吐量。这种转变的发生是因为维持低延迟对能源效率并不友好。大量的集成电路和显著的能耗可能只能带来延迟的边际改善。例如，现代CPU正在集成越来越多的轻量级核心以提供更好的并行性能，而不是专注于提升工作频率。在设计算法或实现新程序时，应牢记这一趋势。

尽管延迟和吞吐量通常紧密耦合，但成本分析中的一个关键考量是确定程序中的特定操作主要受限于延迟还是吞吐量。在优化此类操作时，可能需要优先考虑并优化其中一个因素。一般来说，如果目标是在特定时间内完成尽可能多的操作（例如从磁盘加载一个大型积分张量），优化应侧重于吞吐量。另一方面，如果优先考虑的是完成特定操作所需的时间，则应重点关注最小化延迟。例如，访问远程存储中数据的请求就属于此类。

可以考虑不同的优化策略来改善延迟和吞吐量。对于延迟，常见的策略包括：

- *利用低延迟缓存。* CPU缓存属于此类，它有助于隐藏内存访问的延迟。消息队列和各种内存数据库也常被用来隐藏网络访问的延迟。
- *提高缓存利用率。* 该策略关注缓存的有效性。为了降低缓存未命中率，可能需要重新设计算法和数据结构，以增强数据的时间和空间局部性。
- *异步执行。* 为了隐藏I/O延迟，I/O操作可以在后台执行，与计算任务重叠。更多细节请参阅第10章。
- *预取数据。* 某些硬件能够对近期将要使用的数据进行简单预测并提前读取。当数据的访问模式可预测时，可以在程序中执行软件预取，异步地将数据提前加载到缓存中。更多讨论可在第9.6.3节找到。
- *函数内联和代码展开。* 这些技术可以减少函数调用和分支的开销。内联是指移除不必要的函数调用并用实际的代码块替换它们。展开是指展开循环以减少分支次数。更多细节可在第9.4.1.1节找到。
- *内存映射。* 通常，数据必须从外部设备（如磁盘）传输到内存缓冲区，然后才能被处理器访问。内存映射技术允许处理器直接访问外部设备上的数据，就像访问内存中的数据一样。这消除了复制数据和相关系统调用的开销。当此技术用于从磁盘访问数据时，更多细节可在第6章和第9.6节找到。
- *直接内存访问（DMA）。* 如果使用CPU来管理内存缓冲区，在内存缓冲区和外部设备之间传输数据将消耗宝贵的CPU资源。某些硬件设备（如GPU和网络适配器）支持DMA模式，可以将数据直接写入特定的内存空间，而无需CPU参与。该策略的一个应用是在GPU编程中使用固定内存（更多细节见第11章）。DMA模式可以实现更快的数据传输和减少的通信延迟。通过使用DMA管理数据传输过程，可以释放CPU资源以执行其他任务，从而进一步提高系统的整体效率。

在优化程序吞吐量时，通常采用以下策略：

- *利用高吞吐量缓冲区。* 例如，共享内存可以作为缓冲区，促进不同进程之间的通信。更多细节在第10章第10.9.4节讨论。
- *并行计算。*
- *批量或分块访问数据。* 硬件设备针对批量或块处理数据进行了优化，而不是基于单个元素。例如，现代CPU被设计为以缓存行（通常为64字节长）为单位从内存读取数据。即使只需要缓存行中的几个字节，整个行也会被加载到缓存中。同样，磁盘上的数据被组织成块，通常大小为512字节或1 KB。涉及磁盘读写的操作是逐块执行的。
- *顺序和连续访问数据。* 随机访问速度较慢，因为缓存未命中的可能性更高，并且访问整个缓存行或存储块会带来额外的流量。
- *紧凑的数据表示。* 这指的是根据稀疏性或其他特征压缩数据，以最小化数据量。

#### 9.1.5 计算密集型与I/O密集型

*计算密集型*和*I/O密集型*是描述进程性能是受限于CPU速度还是输入/输出（I/O）操作速度的术语。

- *计算密集型：* 如果一个进程的大部分执行时间用于执行算术计算或其他CPU密集型任务，则被认为是计算密集型的。其性能直接与核心子系统（CPU和内存）的效率相关。
- *I/O密集型：* 如果一个进程花费大量时间等待从存储设备或网络读取或写入数据，则被认为是I/O密集型的。其性能主要受限于I/O子系统（存储和网络）的速度，而不是CPU的处理能力。

在量子化学程序中，积分的计算是计算密集型任务的典型例子，我们将在第12章讨论。耦合簇程序（在第15章介绍）等任务，当中间张量存储在磁盘上或分布在不同的计算机节点上时，可以被认为是I/O密集型的。

确定程序是计算密集型还是I/O密集型可以帮助我们选择合适的优化策略。如果Python程序涉及计算密集型代码，用C/C++重写它们可以提高性能。采用并行执行是加速计算密集型程序的另一种有效策略。对于I/O密集型程序，我们可以考虑异步执行来提高性能。

在计算密集型代码中，有一个特殊情况称为内存密集型，程序的性能受缓存大小和内存带宽的影响很大。在这种情况下，CPU上的计算资源无法以其最大容量运行，因为大量时间花在等待从主内存检索数据上。例如，第14章讨论的FCI（全组态相互作用）程序就属于此类。

##### 9.1.5.1 程序是计算密集型还是内存密集型？

要确定程序是计算密集型还是内存密集型，一个简单的方法是使用性能分析器`perf`测量IPC（每周期指令数）和缓存未命中率。低IPC或高缓存未命中率通常表明程序是内存密集型的。现代X86 CPU在最大负载下能够执行4个或更多IPC。低IPC意味着CPU经常因数据依赖或内存访问延迟而停顿。高缓存未命中率表明CPU经常等待从主内存检索数据。

例如，以下是矩阵转置操作的`perf`输出：

```
np.transpose(a).copy()

 695.31 msec task-clock                 #    0.999 CPUs utilized
           2      context-switches          #    0.003 K/sec
           0      cpu-migrations            #    0.000 K/sec
       6,039      page-faults               #    0.009 M/sec
2,126,239,844      cycles                    #    3.058 GHz
1,097,502,672      instructions              #    0.52  insn per cycle
  152,534,052      branches                  #  219.376 M/sec
    2,655,018      branch-misses             #    1.74% of all branches
```

##### 9.1.5.2 如何加速内存密集型应用？

提高CPU工作频率可以为内存密集型问题带来一些性能提升，但这种提升通常有限。这是因为瓶颈主要存在于CPU与内存之间的数据传输，而非CPU本身的处理速度。增加CPU核心数有时可以提升缓存密集型程序的速度，因为更多的CPU核心意味着可以访问更多的缓存。然而，性能提升的增长速度缓慢，在某些情况下，甚至可能随着核心数的增加而下降。这种下降是由于多核并行性引入的问题，例如竞态条件、内存带宽争用和缓存一致性问题。这些因素会引入额外开销，从而抵消了增加核心数带来的好处。

优化内存密集型程序可能相当复杂。为了在现代硬件上开发高效的程序，硬件架构对数据结构和算法而言不再完全透明。C/C++编译器只能适度利用CPU的指令和缓存特性。因此，通常需要采用缓存感知的算法和数据结构，以最小化慢速内存访问带来的性能损失。

与CPU的处理速度相比，在现代计算机架构中移动数据的开销相当大。在某些情况下，可能需要优先考虑内存和缓存效率，而非操作次数。要编写对硬件友好的程序，全面理解CPU和内存的特性至关重要。读者可以参考《*程序员需要知道的内存知识*》[4]一书，以获取更多关于CPU和内存架构的详细信息。

缓存感知算法的常见考量是内存访问模式，包括：

- 缓存大小，或可缓存的数据量。
- 数据局部性，例如高维数组中的步长。
- 缓存一致性。

##### 9.1.5.3 针对缓存大小进行优化

如前所述，使用朴素实现进行矩阵转置：

`a.T.copy(order='C')`

对于大型矩阵而言并非缓存友好。在对10000 × 10000矩阵的测试中，L1缓存的未命中率约为80%。如此高的缓存未命中率表明CPU必须频繁地从内存中访问数据。

*循环分块*是解决高缓存未命中率的有效技术。循环分块将大型矩阵划分为较小的块，并在每个小块内执行矩阵转置。如果单个块能够放入缓存，那么每个块内的数据很可能在缓存中被找到。这提高了缓存利用率，并降低了内存访问的延迟。

以下分块算法比朴素转置代码快50%。

```python
def transpose(a):
    block_size = 200
    arow, acol = a.shape
    out = np.empty((acol,arow), a.dtype)
    for c0 in range(0, acol, block_size):
        c1 = min(acol, c0 + block_size)
        for r0 in range(0, arow, block_size):
            r1 = min(arow, r0 + block_size)
            out[c0:c1,r0:r1] = a[r0:r1,c0:c1].T
    return out

a = np.ones((10000, 10000))
b = a.T.copy('C') # 479 ms
b = transpose(a) # 311 ms
```

本次测试使用的CPU具有1024 KB的L2数据缓存。为了将输入和输出矩阵都存储在缓存中，每个分块最多可占用512 KB的缓存空间。这相当于64k个`float64`元素，或一个尺寸最大为256 × 256元素的块。因此，小于256 × 256的块大小适用于此问题。

##### 9.1.5.4 优化数据局部性

当CPU从内存中获取数据时，它首先将数据加载到缓存中。缓存行是主内存和缓存之间可以传输的最小数据单元。在X86 CPU架构上，缓存行的大小为64字节。当加载一个缓存行时，它不仅获取请求内存位置的数据，还获取同一缓存行内的周围数据。访问同一缓存行内的相邻数据无需向内存发出新的访问请求。因此，访问连续的内存位置是高效的，因为后续内存访问的数据很可能已经存在于缓存中。

正如我们在第2章中讨论的，高维数组（张量）的形状和遍历张量的循环顺序对程序效率有显著影响。遍历张量时，最好在内层循环中访问连续的内存，以最大化缓存效率。当数组以行优先顺序存储时，建议在最内层循环中迭代最后一个索引。对于列优先数组，则建议在最内层循环中迭代第一个索引。

让我们用矩阵乘法程序来说明步长和循环顺序对程序性能的影响。矩阵乘法的公式为

$$C_{ij} = \sum_{k} A_{ik} B_{jk}.$$
(9.1)

矩阵乘法的朴素实现类似于下面的`matmul_nn_v1`函数。

```python
import numpy as np
from transpose import transpose
import numba
@numba.njit
def matmul_nn_v1(a, b):
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    for i in range(arow):
        for j in range(bcol):
            c_ij = 0
            for k in range(acol):
                c_ij += a[i,k] * b[k,j]          # (1)
            c[i,j] = c_ij
    return c

def matmul_nn_v2(a, b):
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    b_t = transpose(b)                            #(2)
    return matmul_nt(a, b_t)

@numba.njit(cache=True)
def matmul_nt(a, b):
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == bcol
    c = np.zeros((arow, brow))
    for i in range(arow):
        for j in range(brow):
            c_ij = 0
            for k in range(acol):
                c_ij += a[i,k] * b[j,k]
            c[i,j] = c_ij
    return c

@numba.njit
def matmul_nn_v3(a, b):
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    for i in range(arow):
        for k in range(acol):
            a_ik = a[i,k]                    # (3)
            for j in range(bcol):
                c[i,j] += a_ik * b[k,j]
    return c

m = n = k = 5000
a = np.random.rand(m, k)
b = np.random.rand(k, n)

c = matmul_nn_v1(a, b)  # 215 s
c = matmul_nn_v2(a, b)  # 142 s
c = matmul_nn_v3(a, b)  # 77.4 s
```

在`matmul_nn_v1`中，我们在第(1)行使用了一个临时变量`c_ij`来表示矩阵元素`c[i,j]`。这个局部变量减少了在最内层循环中访问矩阵元素`c[i,j]`的开销。在此函数中，矩阵`b`以非连续方式访问，导致内存访问模式效率低下。每次加载`b[k,j]`时，即使实际只需要一个元素，也会传输包含8个元素的整个缓存行。当访问后续元素`b[k+1,j]`时，它可能不在之前为`b[k,j]`加载的缓存行中。除非包含`b[k+1,j-1]`的缓存行仍然可用，否则访问`b[k+1,j]`将导致缓存未命中。缓存未命中以及从主内存传输新的缓存行，会增加计算的延迟。

在 `matmul_nn_v2` 中，我们重新排列矩阵中的元素以确保顺序内存访问。通过在第 (2) 行转置 `b` 矩阵，我们在最内层循环中强制对 `b` 矩阵进行连续访问。最内层循环现在遍历转置后 `b` 矩阵的行，这些行在内存中是连续的，而不是原始 `b` 矩阵的列。这本质上是一种新的矩阵乘法类型 `matmul_nt`，其中 `t` 表示对第二个矩阵进行转置，

$$C_{ij} = \sum_{k} A_{ik} B_{jk}.$$

(9.2)

矩阵乘法的复杂度为 $O(n^3)$，而转置的复杂度为 $O(n^2)$。对于足够大的问题，进行转置引入的计算时间开销可以忽略不计。

通过交换 `k` 和 `j` 的循环顺序，如函数 `matmul_nn_v3` 所示，我们也可以实现对 `b` 元素的顺序访问。在此实现中，第 (3) 行使用了一个临时变量 `a_ik`，以减少在最内层循环中重复访问 `a[i,k]` 的开销。`matmul_nn_v3` 函数在最内层循环中为 `c[i,j]` 和 `b[k,j]` 发出两次内存访问请求，这与 `matmul_nn_v1` 中的次数相同。两次内存访问都遍历 `b` 和 `c` 矩阵的连续索引。`matmul_nn_v3` 实现实现了连续内存访问，而没有引入额外的内存和计算开销。我们可以预期 `matmul_nn_v3` 是三个矩阵乘法版本中最高效的。尽管存在转置矩阵的开销，但 `matmul_nn_v2` 与 `matmul_nn_v1` 相比表现出更好的内存访问效率，因此更高效。

在性能基准测试中，直接调用这三个 Python 函数不会显示出性能差异。这是因为操作 NumPy 数组的单个元素很慢，这给性能基准测试带来了太多噪声。因此，我们使用 Numba JIT（即时）编译器编译这三个实现。对于足够大的矩阵，性能基准测试显示 `matmul_nn_v2` 比 `matmul_nn_v1` 快约 50%。`matmul_nn_v3` 的性能惊人地比 `matmul_nn_v1` 快 3 倍。这种显著的改进主要归功于 JIT 编译器执行的自动向量化。我们将在第 9.4.1 节中进一步探讨 Numba JIT 编译。禁用自动向量化后，`matmul_nn_v3` 和 `matmul_nn_v2` 之间的性能差异小于 3%。这种差异可以归因于 `matmul_nn_v2` 中矩阵转置的开销。

为了进一步提高矩阵乘法程序的缓存效率，还应考虑缓存大小。通过应用循环分块技术，我们在 `matmul_nn_v3`（未禁用自动向量化）的基础上实现了 30% 的加速。

```python
@numba.njit(cache=True)
def matmul_nn_tiling(a, b):
    '''Matrix multiplication a * b with loop tiling'''
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    block_size = 200

    for i0 in range(0, arow, block_size):
        i1 = min(i0 + block_size, arow)
        for j0 in range(0, bcol, block_size):
            j1 = min(j0 + block_size, bcol)
            for k0 in range(0, acol, block_size):
                k1 = min(k0 + block_size, acol)
                for i in range(i0, i1):
                    for k in range(k0, k1):
                        a_ik = a[i,k]
                        for j in range(j0, j1):
                            c[i,j] += a_ik * b[k,j]
    return c
```

##### 9.1.5.5 优化缓存一致性

缓存一致性维护多核系统中多个 CPU 缓存之间的数据一致性。当缓存行中的数据被多个 CPU 核心访问时，一旦缓存行的任何部分被修改，就会触发缓存同步以确保一致性。具体来说，如果一个 CPU 核心修改了缓存行的状态，其他核心必须暂停，等待缓存行在整个系统中同步。这确保了所有核心都能访问到最新版本的数据。维护缓存一致性的过程可能会引入延迟和开销，这可能会抵消多核并行带来的性能提升。

在第 14 章关于 FCI 理论的内容中，我们将遇到一个根据预计算的查找索引表将数据分配到内存缓冲区的程序。相关的代码块（为演示目的进行了简化）如下所示：

```python
from cython.parallel import prange

def build_d(fciwfn, norb, lookup):
    ma, mb = fciwfn.shape
    d = np.zeros((norb,norb,ma,mb))
    for I in prange(mb, nogil=True, schedule='dynamic', chunksize=1):
        for a, i, J, sign in lookup[I]:
            for K in range(ma):
                d[i,a,K,I] += sign * fciwfn[K,J]
    return d
```

## 第 9 章 程序性能优化

当为变量 I 实现多核并行时，d 张量最后一个索引的缓存行在多个 CPU 核心之间共享。如果一个线程更新了 d 张量，可能需要执行缓存同步以确保所有核心对数据具有一致的视图。

如果 d 张量被来自不同 CPU 芯片的多个内存控制器的多个 CPU 核心访问（这种情况称为非统一内存访问，NUMA），缓存同步的开销可能会变得更加显著。这是在具有多个 CPU 插槽的工作站（或集群节点）上运行程序的常见场景。为了提高缓存一致性，我们可以重新排列循环顺序并重写代码如下：

```python
from cython.parallel import prange

def build_d(fciwfn, norb, lookup):
    ma, mb = fciwfn.shape
    d = np.zeros((norb,norb,ma,mb))
    for K in prange(ma, nogil=True, schedule='dynamic', chunksize=1):
        for I in prange(mb):
            for a, i, J, sign in lookup[I]:
                d[i,a,K,I] += sign * fciwfn[K,J]
    return d
```

#### 9.1.6 指令级并行

现代 X86 CPU 可以并行执行各种指令 [8]，例如流水线、超标量执行、乱序执行、推测执行等。在这些指令级并行（ILP）技术中，超标量指令 SIMD（单指令多数据）提供了同时执行多个算术运算的能力。这种并行特性是量子化学程序性能优化的关键因素。

SIMD 可以显著提高 CPU 的算术计算吞吐量。吞吐量由 SIMD 寄存器的宽度和执行单元的数量决定，例如乘法（MUL）单元、加法（ADD）单元和融合乘加（FMA）单元。MUL 和 ADD 单元各提供一个浮点吞吐量，而 FMA 单元可以提供两个（一个用于乘法，一个用于加法）。一个 CPU 核心的 SIMD 指令总吞吐量可以计算为：

$$\text{Throughput} = \frac{\text{reg. width}}{\text{sizeof(data type)}} \times \text{execution units} \times \begin{cases} 2 & \text{FMA} \\ 1 & \text{MUL or ADD} \end{cases} \quad (9.3)$$

表 9.3 显示了 SIMD 指令的一些典型浮点吞吐量。例如，每个 AVX2 寄存器可以处理 256 位数据，对应 4 个双精度值。拥有两个 FMA 单元，CPU 可以同时在两个 AVX2 寄存器中执行 FMA 操作。因此，总体 FLOP（浮点运算）吞吐量等于 4 × 2 × 2 = 16。

不同的 CPU 具有不同的指令集和执行单元规格，导致不同的 SIMD 吞吐量。根据 CPU 微架构，我们可以确定支持的 SIMD 指令集、执行单元的数量。结合 CPU 频率和 CPU 核心数量的信息，我们可以估算理论峰值 FLOP 吞吐量：

SIMD 吞吐量 × CPU 频率 × CPU 核心数。 (9.4)

我们在测试中使用的 CPU 基础频率为 3.3 GHz。在 AVX2 指令级别测量的 CPU 峰值性能为每核心 3.3 × 16 = 52.8 GFLOPs。矩阵乘法的 FLOP 计数为 2N³。因此，我们之前的矩阵乘法实现仅达到了 CPU 能力的 3.3%。即使是使用 SIMD 指令的自动向量化版本，FLOP 效率也仅达到 6.1%。

事实上，由于各种开销，应用程序要达到峰值 FLOP 性能的 50% 以上是非常具有挑战性的。只有少数高度优化的函数和库，例如 OpenBLAS 库提供的 gemm（通用矩阵乘法）函数，能够提供高达峰值性能 90% 的性能。

请注意，盲目使用 SIMD 指令不一定能加速程序。与 SIMD 指令相关联的有一个（不）著名的 CPU 频率陷阱 [9]。当 CPU 执行 AVX-512 指令时，整体 CPU 频率可能会降低，导致其他指令的性能下降。如果程序中的算术计算不够密集，通过 SIMD 获得的加速可能无法抵消频率降低造成的性能损失。这可能导致程序性能下降。在程序中采用 SIMD 指令的决定应基于算术计算的密度。

**表 9.3 SIMD 指令的典型参数和吞吐量。**

| 指令 | AVX-512 | AVX2 | AVX |
| :--- | :--- | :--- | :--- |
| 寄存器宽度 | 512 | 256 | 256 |
| FMA 单元 | 2 | 2 | 0 |
| MUL 单元 | 2 | 2 | 2 |
| ADD 单元 | 2 | 2 | 2 |
| FLOP 吞吐量： | | | |
| float32 | 64 | 32 | 16 |
| float64 | 32 | 16 | 8 |

### 9.2 性能分析

性能分析是程序优化中一项常见的任务。通过分析性能分析结果，我们可以识别程序中的热点。优化工作应首先集中在这些热点上。

我们将使用施密特正交化算法来说明程序性能分析和优化中涉及的技术。给定一组基向量 **u** 对应的重叠矩阵 **S**，

$$S_{mn} = \mathbf{u}_m \cdot \mathbf{u}_n.$$

我们可以确定一个上三角系数矩阵 **C** 来表示正交归一基 **v**

$$\mathbf{v}_i = \sum_m C_{mi} \mathbf{u}_m,$$

$$\sum_{mn} C_{mi} S_{mn} C_{nj} = \delta_{ij}.$$

**C** 矩阵可以通过以下施密特正交化过程获得

$$\tilde{\mathbf{v}}_j = \mathbf{u}_j - \sum_k \mathbf{v}_k \mathbf{v}_k \cdot \mathbf{u}_j,$$

$$\mathbf{v}_j = \frac{\mathbf{v}'_j}{\sqrt{\tilde{\mathbf{v}}_j \cdot \tilde{\mathbf{v}}_j}}.$$

其中

$$\tilde{\mathbf{v}}_j \cdot \tilde{\mathbf{v}}_j = S_{jj} - \sum_k d_{kj}^2,$$

$$d_{kj} = \mathbf{v}_k \cdot \mathbf{u}_j = \sum_m C_{mk} S_{mj}.$$

这些方程被转化为函数 `schmidt_orth`，如下所示：

```python
@profile
def schmidt_orth(s):
    n = s.shape[0]
    cs = np.zeros((n, n))
    for j in range(n):
        fac = s[j,j]
        for k in range(j):
            dot_kj = np.dot(cs[:,k], s[:,j])
            cs[:,j] -= dot_kj * cs[:,k]
            fac -= dot_kj * dot_kj
        if fac <= 0:
            raise RuntimeError(f'schmidt_orth fail. {j=} {fac=}')
        fac = fac**-.5
        cs[j,j] = fac
        for i in range(j):
            cs[i,j] *= fac
    return cs
```

#### 9.2.1 基准测试

基准测试评估程序的整体运行时性能。这些测试需要专门的设计，使其区别于单元测试和功能测试：

- 基准测试旨在突出热点，并最小化无关部分的干扰。
- 测试可以包括各种问题规模，以识别系统扩展时的性能瓶颈和限制。除非问题规模足够大，否则许多缓存效率问题可能无法被准确识别。
- 为避免对特定工作负载产生偏见，基准测试可以包括多种场景，例如最坏情况测试、最佳情况测试以及来自实际应用的一些测试。
- 在收集性能数据之前，允许一段预热期以确保系统稳定。
- 收集结果时需附带系统配置信息，例如硬件规格、Python 版本、依赖库和编译器的版本。

#### 9.2.2 Python 内置性能分析工具

在 Jupyter notebook 中，我们可以使用 `%time` 和 `%timeit` 魔术命令来测量单个 Python 语句的性能。`%time` 魔术命令基于 Python 的 `time` 模块，而 `%timeit` 魔术命令利用 `timeit` 模块。这两个魔术命令可以在 Jupyter notebook 的行模式和单元格模式中使用。

```
In [1]: from schmidt import schmidt_orth

In [2]: s = np.eye(500)

In [3]: %time c = schmidt_orth(s)
CPU times: user 586 ms, sys: 20.1 ms, total: 606 ms
Wall time: 588 ms

In [4]: %timeit c = schmidt_orth(s)
562 ms ± 750 μs per loop (mean ± std. dev. of 7 runs, 1 loop each)
```

```
In [5]: %%time
    for _ in range(10):
        schmidt_orth(s)
CPU times: user 5.6 s, sys: 8.04 ms, total: 5.61 s
Wall time: 5.6 s
```

`%time` 魔术命令的输出显示了标记为 `CPU time` 和 `Wall time` 的计时信息。`CPU time` 表示处理器执行程序所花费的实际时间。它不包括等待 I/O 操作的时间和 CPU 空闲的时间。术语 `CPU time` 指的是处理器执行程序所花费的实际时间。它不包括等待 I/O 操作的时间或 CPU 空闲的时间。另一方面，`Wall time` 表示现实世界中经过的总时间，包括 I/O 操作所花费的时间和任何其他延迟。此外，`CPU time` 的信息包括：

- `sys`：在操作系统内核空间中用于管理系统资源和与硬件交互所花费的时间。
- `user`：执行程序代码所花费的时间，不包括内核空间中的函数。
- `total`：程序消耗的总时间，包括用户空间和内核空间的时间。

`%timeit` 魔术命令的默认输出报告了代码片段在多次执行后的平均挂钟时间。我们可以使用 `%timeit -c` 命令仅测量 CPU 时间。通常，`%timeit` 报告的时间会略少于 `%time` 命令报告的挂钟时间。这种差异是因为多次执行相同的代码可以最小化初始化、缓存未命中和其他因素的影响。

如果 CPU 总时间明显少于挂钟时间，则表明 CPU 未被充分利用。这有几个潜在原因：

- 程序可能正在生成大量 I/O 请求，导致 CPU 等待 I/O 操作完成。
- 系统可能正在处理其他任务，这可能会延迟当前程序的执行。
- 在多进程并行程序中，主进程可能在等待与其他进程同步时被阻塞。
- 如果代码涉及互斥锁（参见第 10 章），执行可能会因等待锁释放而延迟。

CPU 时间也可能超过挂钟时间，这表明程序使用了多线程进行并行计算。理想情况下，总 CPU 时间与挂钟时间的比率应对应于计算中使用的并行线程数。

`sys` 时间是 `CPU` 时间输出中的另一个有用指标。高效的程序应在内核空间中花费尽可能少的时间。高 `sys` 时间表明内核空间中的操作消耗了大量资源。不幸的是，大多数内核空间操作无法并行化，这是程序可扩展性的一个限制。在量子化学程序中，高 `sys` 时间的常见原因包括：

- 繁重的 I/O 操作。
- 频繁的内存分配、释放和页面错误。
- 系统中运行的线程或进程过多，导致上下文切换次数过多。

对于复杂的 Python 程序，我们也想了解其执行效率的细节。Python 内置模块 `cProfile` 是识别消耗最多执行时间的函数的有用工具。在 Jupyter notebook 中，我们可以使用 `%prun` 魔术命令使用 `cProfile` 分析 Python 代码。

```
In [6]: %%prun
       for i in range(5):
           schmidt_orth(s)
       1871263 function calls in 3.181 seconds

       Ordered by: internal time

       ncalls  tottime  percall  cumtime  percall filename:lineno(function)
            5    2.179    0.436    3.180    0.636 schmidt.py:3(schmidt_orth)
       623750    0.729    0.000    0.729    0.000 {built-in method numpy.core._multiarray_umath.implement_array_function}
       623750    0.218    0.000    1.001    0.000 <__array_function__ internals>:177(dot)
       623750    0.053    0.000    0.053    0.000 multiarray.py:740(dot)
            5    0.000    0.000    0.000    0.000 {built-in method numpy.zeros}
            1    0.000    0.000    3.181    3.181 <string>:1(<module>)
            1    0.000    0.000    3.181    3.181 {built-in method builtins.exec}
            1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
```

`cProfile` 的输出按每个函数内花费的执行时间排序，如 `Ordered by: internal time` 行所示。性能统计可以按其他指标排序，例如累计时间或调用次数。根据 `internal time`，大量的计算时间花费在 NumPy 库的 `ufunc` 和 `dot` 函数中。识别最耗时的函数是优化过程中的关键一步。接下来，我们可以将重点转移到需要最多执行时间的函数上。

#### 9.2.3 行级分析器

`cProfile` 工具无法提供函数内部执行效率的详细信息。为了获得函数内部更精确的计时，我们可以使用第三方工具 `line-profiler`。该工具提供了函数的逐行分析功能。

要从命令行使用 `line_profiler`，我们可以在要分析的函数上添加 `@profile` 装饰器。

```
@profile
def schmidt_orth(s):
    ...
```

然后执行以下命令：

```
$ kernprof -lv schmidt_v1.py
```

命令行选项 `-v` 会在程序执行后显示性能统计数据。行级分析器会将分析数据保存在后缀为 `.lprof` 的文件中。要查看现有的性能统计数据，我们可以使用 `line_profiler` 模块来查看 `.lprof` 文件：

```
$ python -m line_profiler schmidt_v1.py.lprof
```

在 Jupyter notebook 中，我们可以加载 `line_profiler` 模块并执行 `%lprun` 魔术命令来分析函数。`%lprun` 的 `-f` 选项用于指定要分析的函数。可以指定多个 `-f` 选项来同时分析多个函数。以 `schmidt_orth` 函数为例，下面说明如何使用行级分析器：

```
In [7]: %load_ext line_profiler

In [8]: %lprun -f schmidt_orth schmidt_orth(s)
Timer unit: 1e-09 s

Total time: 0.812276 s
File: /home/ubuntu/code-examples/schmidt/schmidt_v1.py
Function: schmidt_orth at line 3

Line #      Hits         Time  Per Hit  % Time  Line Contents
==============================================================
     3                                           def schmidt_orth(s):
     4         1       5043.0   5043.0      0.0    n = s.shape[0]
     5         1    263741.0 263741.0      0.0    cs = np.zeros((n, n))
     6       500      81657.0    163.3      0.0    for j in range(n):
     7       500     154634.0    309.3      0.0        fac = s[j,j]
     8    124750   20412051.0    163.6      2.5        for k in range(j):
     9    124750  327342723.0  2624.0  40.3    dot_kj = np.dot(cs[:,k], s[:,j])
    10   124750  362190394.0  2903.3  44.6    cs[:,j] -= dot_kj * cs[:,k]
    11   124750   39026926.0   312.8   4.8     fac -= dot_kj * dot_kj
    12
    13       500     203630.0     407.3   0.0     if fac <= 0:
    14                                         raise RuntimeError(f'schmidt_orth fail. {j=} {fac=}')
    15       500     209276.0     418.6   0.0     fac = fac**-.5
    16       500     163808.0     327.6   0.0     cs[j,j] = fac
    17   124750   17723304.0   142.1   2.2     for i in range(j):
    18   124750   44498893.0   356.7   5.5         cs[i,j] *= fac
    19         1       131.0      131.0   0.0     return cs
```

行级分析器的输出非常直观。它显示了每行代码的总开销、平均开销和相对开销。在这些指标中，平均开销（标记为 `Per Hit`）和相对开销（标记为 `% Time`）尤其具有参考价值。

函数中的少数几行代码往往消耗了大部分执行时间。`% Time` 列帮助我们识别这些关键行。应优先对这些代码块进行优化。如果热点涉及外部函数，我们可以将这些函数加入跟踪列表，然后重新运行行级分析器。

一个缓慢的 Python 语句的开销是否与成本估算相符？这里的 `Per Hit` 时间可以帮助我们进行此分析。`Per Hit` 时间以纳秒为单位，如 `Timer unit: 1e-09 s` 行所示。在此示例中，语句

```
dot_kj = np.dot(cs[:,k], s[:,j])
```

和

```
cs[:,j] -= dot_kj * cs[:,k]
```

共同消耗了总执行时间的 85%。`Per Hit` 时间表明这两个 NumPy 语句的平均执行时间分别为 2600 和 2900 纳秒。考虑到本例中的问题规模为 500，每个元素的开销约为 5.5 纳秒，接近 16 个 CPU 周期。这比 NumPy ufunc 语句的成本估算（3 - 5 个 CPU 周期）要慢得多。以下是造成这种差异的一些可能原因：

-   测试系统可能太小。函数调用和分析的开销掩盖了 `Per Hit` 时间。
-   矩阵是按列访问的，而数组存储是按行优先顺序的。这种访问模式不匹配导致缓存未命中，从而增加了开销。

基于此分析，我们对代码进行了轻微优化，得到了缓存友好的实现：

```
def schmidt_orth(s):
    n = s.shape[0]
    cs = np.zeros((n, n))
    for j in range(n):
        fac = s[j,j]
        for k in range(j):
            dot_kj = np.dot(cs[k], s[j])           # (1)
            cs[j] -= dot_kj * cs[k]                 # (2)
            fac -= dot_kj * dot_kj

        if fac <= 0:
            raise RuntimeError(f'schmidt_orth fail. (j=) (fac=)')
        fac = fac**-.5
        cs[j,j] = fac
        cs[j,:j] *= fac
    return cs.T
```

然后我们使用一个由 2000 × 2000 个元素组成的重叠矩阵来分析此函数。第 (1) 行和第 (2) 行语句的 `Per Hit` 时间为 3000 - 3200 纳秒。每个元素的开销降低到 5 个 CPU 周期，这与 NumPy 函数的成本估算相符。这个开销表明，除非使用超出 NumPy ufunc 的技术，否则没有进一步优化的空间。

在分析其他行的 `Per Hit` 时间时，我们观察到该值明显高于上一节表 9.1 中给出的成本估算。例如，for 循环语句中每一步的开销为 160 纳秒（约 500 个 CPU 周期）。然而，我们已经知道迭代的开销大约是 50-100 个 CPU 周期。这表明行级分析器引入了超过 400 个 CPU 周期的开销。

行级分析器利用 Python 的 `PyEval_SetTrace()` 钩子来跟踪函数内的事件。它为跟踪的函数的每个操作码（opcode）事件增加了开销。操作码是 Python 解释器执行的反汇编操作，我们将在第 9.3 节中讨论。单个 Python 语句可能涉及多个操作码事件。这种开销会显著影响分析的准确性。因此，对于简单的 Python 语句，`% Time` 值可能被高估，而对于 `Per Hit` 值较高的行，该值可能被低估。在使用行级分析器时，应考虑此误差。

#### 9.2.4 采样分析器

行级分析器和 `cProfile` 都利用 Python 的跟踪钩子机制来监控 Python 程序中的事件。这些分析方法具有相当大的开销，可能导致分析结果不准确。相比之下，基于采样的分析器定期收集 Python 程序的运行时信息，而不是监控每次函数调用或指令。这种方法不会干扰 Python 解释器的执行，因此不会影响 Python 程序的性能。它提供了准确的运行时性能统计数据。采样分析器可用于评估 Python 中 C/C++ 扩展的性能。

##### 9.2.4.1 py-spy

采样分析器 `py-spy` [10] 同时支持 Python 代码和 C/C++ 扩展。例如，要分析 `schmidt_orth` 程序，我们使用以下命令。

```
$ py-spy record -o profile.svg python schmidt_v2.py
```

选项 `-o profile.svg` 要求将分析结果保存为火焰图（图 9.1），文件名为 `profile.svg`。

![](img/74e895dd743e9154cc4757af34beb267_341_0.png)

**图 9.1**
`py-spy` 分析结果的火焰图。

分析图便于识别消耗大量时间的函数。例如，对于 `schmidt_orth` 函数，`schmidt_v2.py` 文件中的两行特定代码分别占总计算时间的 38% 和 51%。与 `schmidt_orth` 函数的 92% 开销相比，这两行代码共同占函数执行时间的 95%。这个时间比例高于 `line-profiler` 报告的比例。这种差异很大程度上可归因于 `line-profiler` 工具中 Python 跟踪钩子的开销。

要分析 Python 中的 C/C++ 代码，`py-spy` 分析器必须使用 `--native` 选项执行。与 Python 的输出类似，分析图可以突出显示 C 或 C++ 源代码中的特定行。

`py-spy` 的一个强大功能是其分析正在运行的 Python 程序的能力。我们可以使用以下命令将 `py-spy` 分析器附加到特定进程：

```
$ py-spy record -o profile.svg --pid <PID>
```

收集到足够的数据后，你可以按 `Ctrl-C` 中断分析过程，而不会终止正在运行的进程。

#### 9.2.5 Perf

`perf` 分析器是一个强大的工具，用于分析 C/C++ 代码 [11]。在大多数 Linux 发行版中，可以通过包管理系统轻松安装。我们可以使用 `perf` 来分析 Python 中的 C/C++ 扩展。通常，`perf` 用于识别慢速函数和代码块，以及监控 CPU 利用率统计信息。

识别慢速代码的功能类似于 `py-spy record --native` 提供的功能。以 `schmidt_orth` 函数为例，以下命令分析堆栈并将样本保存到 `perf.data` 文件中。

```
$ perf record python schmidt_v2.py
```

要查看分析结果，我们可以使用 `perf report` 或 `perf annotate` 命令。`perf report` 命令以基于文本的格式显示每个函数的样本计数。它提供了最频繁执行函数的概览。另一方面，`perf annotate` 命令可以将样本计数归因于源代码的特定行。

以下是 `perf report` 的一个示例：

```
# Samples: 42K of event 'cycles'
# Event count (approx.): 37014407361
#
# Overhead  Command  Shared Object
#         Symbol
# ........  .......  ............................................
#
    15.91%  python   libopenblas64_p-r0-15028c96.3.21.so  [.] dot_compute
     7.59%  python   _multiarray_umath.cpython-310-x86_64-linux-gnu.so  [.] DOUBLE_subtract_AVX512F
     6.59%  python   _multiarray_umath.cpython-310-x86_64-linux-gnu.so  [.] DOUBLE_multiply_AVX512F
     6.19%  python   python3.10  [.] _PyEval_EvalFrameDefault
     3.37%  python   _multiarray_umath.cpython-310-x86_64-linux-gnu.so  [.] ufunc_generic_fastcall
     2.08%  python   _multiarray_umath.cpython-310-x86_64-linux-gnu.so  [.] PyArray_NewFromDescr_int
     1.87%  python   _multiarray_umath.cpython-310-x86_64-linux-gnu.so  [.] PyArray_DiscoverDTypeAndShape_Recursive
[...]
```

输出显示，最耗时的函数是 `dot_compute`。此函数由 OpenBLAS 提供，并且已经过彻底优化。通过直接优化 `dot_compute` 几乎不可能提高性能。`dot_compute` 函数由 `np.dot` 函数调用，根据 `line-profiler` 和 `py-spy` 的结果，该函数占总计算成本的近 40%。这意味着大量的资源可能被各种开销因素消耗。减少开销可以成为未来优化的重点。这可以通过即时编译、Cython 编译或编写 C/C++ 扩展等技术来实现。我们将在后续章节中详细讨论这些方法。

![](img/74e895dd743e9154cc4757af34beb267_343_0.png)

**图 9.2**
`perf` 分析结果的火焰图。

`perf` 分析结果也可以使用火焰图进行可视化（见图 9.2）。这需要使用 `-g` 选项记录样本。默认情况下，`perf record` 只记录调用栈上函数的样本。当配置了 `-g` 选项时，`perf record` 还会收集调用链中所有子函数的样本。然后我们可以利用开源工具 FlameGraph [12] 从 `perf.data` 文件生成火焰图。

```
$ perf record -g python schmidt_v2.py
$ git clone https://github.com/brendangregg/FlameGraph
$ perf script | FlameGraph/stackcollapse-perf.pl > out.perf
$ cat out.perf | FlameGraph/flamegraph.pl > perf.svg
```

现在让我们检查 `perf` 提供的 CPU 利用率统计信息。这些统计信息显示了程序如何高效地利用可用的 CPU 资源。通过运行 `perf stat` 命令

```
$ perf stat python schmidt_v2.py
```

我们可以获得以下统计信息：

```
Performance counter stats for 'python schmidt_v2.py':

     11,295.77 msec task-clock                   #    0.998 CPUs utilized
            52      context-switches                 #    0.005 K/sec
             3      cpu-migrations                   #    0.000 K/sec
        22,369      page-faults                      #    0.002 M/sec
 34,860,872,792      cycles                           #    3.086 GHz
 56,693,690,277      instructions                     #    1.63  insn per cycle
 11,688,583,612      branches                         # 1034.776 M/sec
    26,498,322      branch-misses                    #    0.23% of all branches

11.314251488 seconds time elapsed

11.260627000 seconds user
0.036014000 seconds sys
```

通过将统计信息中的每个事件与我们之前介绍的成本估算相结合，我们可以粗略估计各种操作的总体开销。例如，给定单次页面错误的开销为 1000 到 10,000 个周期，22,369 次 `page-faults` 导致的总体惩罚为 2200 万到 2.2 亿个周期。这大约占 `cycles` 行中报告的总周期数的 0.7%。

`perf stat` 命令提供了许多类型事件的统计信息，可以使用 `perf list` 命令列出。除了上述默认配置的统计信息外，我们还可以使用选项 `-d` 和 `-e` 在分析输出中包含额外的指标。例如，通过运行命令

```
$ perf stat -d -d -e instructions,L1-dcache-stores,L1-dcache-store-misses, LLC-stores,LLC-store-misses python schmidt_v2.py
```

我们可以获得输出：

```
Performance counter stats for 'python schmidt_v2.py':

56,793,613,373 instructions
9,362,101,055 L1-dcache-stores
<not supported> L1-dcache-store-misses
600,183 LLC-stores
201,100 LLC-store-misses
16,468,021,779 L1-dcache-loads
4,810,295,651 L1-dcache-load-misses # 29.21% of all L1-dcache accesses
148,302,646 LLC-loads
60,267,214 LLC-load-misses # 40.64% of all LL-cache accesses
<not supported> L1-icache-loads
2,777,017,686 L1-icache-load-misses
16,576,195,387 dTLB-loads
7,306,971 dTLB-load-misses # 0.04% of all dTLB cache accesses
144,804,462 iTLB-loads
137,492 iTLB-load-misses # 0.09% of all iTLB cache accesses

11.486423819 seconds time elapsed

11.433589000 seconds user
0.052007000 seconds sys
```

在这些事件中，我们特别关注四组指标。

- `instructions` 计数（输出中的第一行）。较低的指令数通常表示较低的成本。此外，在与 `instructions` 指标同一行中，我们可以找到 IPC 指标，表示为 `insn per cycle`。该指标反映了 CPU 执行指令的效率。低 IPC 可能是由于过多的分支中断了流水线、高缓存未命中率或 CPU 在等待数据时空闲造成的。
- `branches` 和 `branch misses`。当 CPU 错误预测分支指令的结果时，会发生分支未命中。这种错误预测会暂停 CPU 流水线，导致显著的性能损失。如果分支未命中数或分支未命中率很高，则程序很可能运行效率低下。
- L1 缓存的有效性，包括事件
  - `L1-dcache-loads`,
  - `L1-dcache-load-misses`,
  - `L1-dcache-stores`,
  - `L1-dcache-store-misses`,
  - `L1-icache-load-misses`。
  指标 `L1-dcache-loads` 和 `L1-dcache-stores` 反映了访问数据的总体成本。L1 缓存未命中包括数据缓存未命中和指令缓存未命中。当发生 L1 缓存未命中时，必须从 L2 缓存检索数据，其延迟超过 10 个周期。高缓存未命中率是 CPU 利用率低下的信号。
- L3 缓存的有效性，包括事件
  - `LLC-loads`,
  - `LLC-load-misses`,
  - `LLC-stores`,
  - `LLC-store-misses`。
  术语 `LLC` 代表最后一级缓存。每个 `LLC-loads` 和 `LLC-stores` 表示 L2 缓存未命中，并且从 L3 缓存访问数据的延迟为 50 个周期。另一方面，`LLC-load-misses` 和 `LLC-store-misses` 表示需要从主内存获取数据，导致超过 200 个周期的惩罚。这些惩罚无法被 CPU 流水线或乱序执行隐藏。通过将这些指标与延迟估算进行比较，我们可以确定 CPU 在等待数据上浪费的时间量。

我们之前提到，低 IPC 值通常表示效率低下。但是，这是否意味着高 IPC 值就能保证良好的效率？在数值计算程序中，最常执行的指令包括算术计算、数据访问操作和分支条件。这些指令类型构成了总指令数的大部分。要估算用于数据访问的指令数量，我们可以通过将`L1-dcache-loads`和`L1-dcache-stores`指标相加来近似计算。通过从总指令数中减去数据访问和分支指令的数量，我们可以近似计算用于算术计算的指令数量。在当前示例中，分支和数据访问消耗的指令大约为376亿条。这占总指令数568亿条的66%。因此，我们可以推断算术运算的效率大约为每周期$1.64 \times \frac{1}{3} \approx 0.5$条指令。

在量子化学程序中，算术计算是计算工作量的主要来源。在优化程序时，重点应放在提高*每周期算术运算数*而非IPC上，并减少分支和数据访问指令的数量。

我们可以做些什么来减少非算术指令的开销，更具体地说，是分支和数据访问操作的开销？

为了减少分支开销，我们可以采用函数内联和循环展开等技术。虽然这些方法不会直接提高Python脚本代码的性能，但在应用Python编译技术（如JIT即时编译或Cython）时特别有用。我们将在第9.4节更详细地探讨这些技术。

为了减少数据访问所需的指令，对齐内存然后利用SIMD存储/加载指令是一种有效的方法，因为它允许在单条指令中访问多个数据。然而，这种策略无法直接在Python代码中实现，即使使用JIT或Cython编译也不行。它仅适用于用原生C或C++代码编写的扩展。

### 9.3 Python层面优化

#### 9.3.1 `dis`模块

在执行之前，Python解释器会将Python代码编译成字节码，这是程序的内部表示。然后解释器读取这些字节码，并在基于栈的虚拟机中执行指令。`dis`模块可用于显示反汇编Python源代码的字节码。这使我们能够看到Python解释器在执行程序时遵循的逐步指令。例如，算术表达式`x * 2`被编译成以下字节码指令：

```
In [1]: import dis
In [2]: dis.dis('x * 2')
  2           0 LOAD_FAST                0 (x)
              2 LOAD_CONST               1 (2)
              4 BINARY_MULTIPLY
              6 RETURN_VALUE
```

输出有六列。

- 第一列显示原始代码中的行号。
- 第二列（在此示例中为空）可能包含>>符号。它们标记了其他地方循环和if-else分支的跳转点。
- 第三列是指令的地址。
- 第四列是操作码（opcode）名称。
- 第五列是操作的参数。
- 最后一列包含用于辅助解释字节码的注释。

操作码的实现可以在源代码文件`ceval.c`中找到（从Python 3.12开始，它被移至`generated_cases.c.h`）。我们可以分析源代码以大致了解每条指令的计算开销。例如，`LOAD_FAST`指令的实现如下：

```
TARGET(LOAD_FAST) {
    PyObject *value = GETLOCAL(oparg);
    if (value == NULL) {
        format_exc_check_arg(PyExc_UnboundLocalError,
                             UNBOUNDLOCAL_ERROR_MSG,
                             PyTuple_GetItem(co->co_varnames, oparg));
        goto error;
    }
    Py_INCREF(value);
    PUSH(value);
    FAST_DISPATCH();
}
```

`LOAD_FAST`的核心是`GETLOCAL`宏，它被展开为一个简单的数组索引操作（`fastlocals[i]`）。这个特定操作非常高效，执行只需1个CPU周期。宏`Py_INCREF`和`PUSH`也是简单的语句，每个大约需要1个CPU周期。`FAST_DISPATCH`宏执行Python解释器的基本`读取-求值`循环，引入大约10个CPU周期的开销。因此，`LOAD_FAST`指令的总成本估计为10-20个CPU周期。

我们可以通过在Jupyter notebook中运行一个简单的测试来检查单条指令的成本。例如，要估算算术指令`BINARY_MULTIPLY`的成本，我们执行基准测试：

```
In [1]: %%timeit
        for _ in range(1000000):
            pass
21.1 ms ± 293 μs per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

然后执行实际操作的测试：

```
In [2]: %%timeit
    x = 1.
    for _ in range(1000000):
        pass
        x * 2
48.5 ms ± 235 μs per loop (mean ± std. dev. of 7 runs, 10 loops each)
```

两个测试的差异代表了执行一百万次`x * 2`的成本。总耗时为27.4毫秒，在CPU时钟速度为3.1 GHz的计算机上对应8500万个CPU周期。在排除了消耗30-40个CPU周期的`LOAD_FAST`和`LOAD_CONST`指令的成本后，我们得到了算术指令`BINARY_MULTIPLY`的粗略估计，即40-50个CPU周期。

使用`dis`模块，我们可以获得反汇编的字节码，然后用于估算计算成本。通过采用这种方法分析`ceval.c`中的源代码，我们在第9.1.1节得出了Python指令的成本估算。将字节码分析应用于整个Python程序通常是不切实际的。通常，字节码信息仅用于确保特定代码语句得到有效优化。

#### 9.3.2 性能友好的Python代码

了解Python虚拟机如何执行字节码以及每条Python指令的成本，更容易理解为什么某些编码风格性能更好并被推荐。以下是一些常见场景和推荐的Python代码实践。

#### 使用enumerate进行索引和对象迭代

使用`enumerate`同时生成索引和迭代对象，比迭代`range`然后索引元素更高效、更优雅。

```
# 推荐：
for i, x in enumerate(a_list):
    ...

# 不推荐：
for i in range(len(a_list)):
    x = a_list[i]
    ...
```

基于两种方法的反汇编字节码，很明显`enumerate`函数只需要一条指令`UNPACK_SEQUENCE`来同时获取`i`和`x`，而`range`索引版本需要两次加载操作和一次索引操作。

```
# for i, x in enumerate(a_list):
#     ...
>>  8 FOR_ITER          4 (to 18)
   10 UNPACK_SEQUENCE   2
   12 STORE_NAME        2 (i)
   14 STORE_NAME        3 (x)
   16 JUMP_ABSOLUTE     4 (to 8)

# for i in range(len(a_list)):
#     x = a_list[i]
#     ...
>> 12 FOR_ITER          6 (to 26)
   14 STORE_NAME        3 (i)
   16 LOAD_NAME         2 (a_list)
   18 LOAD_NAME         3 (i)
   20 BINARY_SUBSCR
   22 STORE_NAME        4 (x)
   24 JUMP_ABSOLUTE     6 (to 12)
```

类似地，当迭代多个列表时，推荐的方法是使用`zip`函数，因为它比`range`然后索引的方法涉及更少的操作。

```
# 推荐：
for x, y in zip(list1, list2):
    ...

# 不推荐：
for i in range(len(list1)):
    x = list1[i]
    y = list2[i]
    ...
```

#### 使用生成器而非显式构建列表或元组

如果适用，优先使用生成器表达式而不是创建列表或元组然后迭代它们。生成器表达式按需产生元素，而创建列表或元组需要额外的内存消耗。

```
# 推荐：
sum(func(i) for i in a_list)

# 不推荐：
sum([func(i) for i in a_list])
```

## 第9章 程序性能优化

## 使用列表推导式创建新列表

列表推导式使用专门的指令 `LIST_APPEND` 将元素添加到目标列表中。在迭代过程中，它只涉及一次操作。相比之下，先循环再追加的方法需要在每次迭代中加载目标列表、访问 `.append` 方法并调用它。

```
# 推荐：
result = [x * 2 for x in a_list]

# 不推荐：
result = []
for x in some_list:
    result.append(x * 2)
```

## 使用字典推导式创建字典

与列表推导式类似，字典推导式也受益于专门的指令 `MAP_ADD` 和简化的迭代结构。对于字典初始化，它比其他方法更高效。

```
# 推荐：
result = {k: func(k) for k in a_list}

# 不推荐：
result = dict((k, func(k)) for k in a_list)

# 不推荐：
result = {}
for k in a_list:
    result[k] = func(k)
```

## 合并字典

字典解包操作 (`**`) 利用 `DICT_UPDATE` 指令，按照指定的顺序依次更新字典。此过程不涉及对字典内部元素的 for 循环迭代。这是一种将多个字典合并为一个字典的高效方法。

```
# 推荐：
result = {**dict1, **dict2}

# 不推荐：
result = {}
for key in dict1:
    result[key] = dict1[key]
for key in dict2:
    result[key] = dict2[key]
```

## 交换两个变量

Python 解释器有一个专门的 `ROT_TWO` 指令用于交换变量，适用于这种情况。

```
# 推荐：
x, y = y, x

# 不推荐：
temp = x
x = y
y = temp
```

## 连接字符串

连接两个字符串最有效的方法是使用 `str1 + str2`。然而，当连接多个字符串时，`(string).join` 方法更高效。这是因为使用 `sum` 函数进行连接本质上是将过程转化为一系列 `str1 + str2` 操作。每个这样的操作都涉及创建和销毁临时对象。

```
# 推荐：
combined = ''.join(['s', 't', 'r', 'i', 'n', 'g', 's'])

# 不推荐：
combined = sum(['s', 't', 'r', 'i', 'n', 'g', 's'])
```

## 使用局部变量

创建和访问局部变量的开销通常很低。访问局部变量比引用全局变量快得多。一个频繁引用全局变量的典型情况是在函数调用期间。例如，当在循环中多次调用 `math.cos` 这样的函数时，每次迭代都会访问全局变量 `math` 及其 `cos` 属性。这个引用过程每次迭代大约需要 200 个 CPU 周期。建议将这样的函数赋值给一个局部变量。通过这样做，可以显著减少重复访问全局变量或对象属性的成本。

```
# 高效
def f():
    cos = math.cos
    return [cos(i) for i in range(10000)]

# 低效
def f():
    return [math.cos(i) for i in range(10000)]
```

#### 9.3.3 利用张量操作

Python 在使用 for 循环迭代对数组和列表进行逐元素算术运算时速度较慢。一种优化方法是用 NumPy 向量操作替代逐元素代码。NumPy 中的向量操作可以达到比朴素 for 循环实现快 10 倍或更多的速度。

NumPy 提供了各种高效的向量化函数和张量操作。通过消除 for 循环并利用张量操作，可以达到与 Python 编译技术或 C/C++ 实现相匹配甚至超越的性能。然而，要达到这种性能水平，程序可能需要完全重新设计，以满足向量化和张量操作的要求。

例如，第 9.2 节中的 `schmidt_orth` 函数可以使用矩阵块和矩阵乘法重写。块表示中的重叠矩阵为：

$$\mathbf{S} = \begin{pmatrix} \mathbf{S}_{11} & \mathbf{S}_{12} \\ \mathbf{S}_{21} & \mathbf{S}_{22} \end{pmatrix}.$$ (9.12)

假设 $\mathbf{S}_{11}$ 块可以用系数矩阵 $\mathbf{C}_{11}$ 进行正交化，那么我们可以变换整个重叠矩阵：

$$\begin{pmatrix} \mathbf{C}_{11}^T & \mathbf{0} \\ \mathbf{0} & \mathbf{1} \end{pmatrix} \begin{pmatrix} \mathbf{S}_{11} & \mathbf{S}_{12} \\ \mathbf{S}_{21} & \mathbf{S}_{22} \end{pmatrix} \begin{pmatrix} \mathbf{C}_{11} & \mathbf{0} \\ \mathbf{0} & \mathbf{1} \end{pmatrix} = \begin{pmatrix} \mathbf{1} & \mathbf{C}_{11}^T \mathbf{S}_{12} \\ \mathbf{S}_{12} \mathbf{C}_{11} & \mathbf{S}_{22} \end{pmatrix}.$$ (9.13)

然后我们将 $\mathbf{C}_{11}$ 从剩余的基中投影出去。

$$\begin{pmatrix} \mathbf{1} & \mathbf{0} \\ -(\mathbf{C}_{11}^T \mathbf{S}_{12})^T & \mathbf{1} \end{pmatrix} \begin{pmatrix} \mathbf{1} & \mathbf{C}_{11}^T \mathbf{S}_{12} \\ \mathbf{S}_{12} \mathbf{C}_{11} & \mathbf{S}_{22} \end{pmatrix} \begin{pmatrix} \mathbf{1} & -\mathbf{C}_{11}^T \mathbf{S}_{12} \\ \mathbf{0} & \mathbf{1} \end{pmatrix} = \begin{pmatrix} \mathbf{1} & \mathbf{0} \\ \mathbf{0} & \tilde{\mathbf{S}}_{22} \end{pmatrix}.$$ (9.14)

此变换修改了重叠矩阵块 $\mathbf{S}_{22}$

$$\tilde{\mathbf{S}}_{22} = \mathbf{S}_{22} - \mathbf{S}_{12} \mathbf{C}_{11} \mathbf{C}_{11}^T \mathbf{S}_{12}.$$ (9.15)

通过对 $\tilde{\mathbf{S}}_{22}$ 应用 `schmidt_orth` 函数，我们得到系数矩阵的子块 $\mathbf{C}_{22}$。结合正交化变换的两个步骤，我们得到正交化系数。

$$\mathbf{C} = \begin{pmatrix} \mathbf{C}_{11} & \mathbf{0} \\ \mathbf{0} & \mathbf{1} \end{pmatrix} \begin{pmatrix} \mathbf{1} & -\mathbf{C}_{11}^T \mathbf{S}_{12} \\ \mathbf{0} & \mathbf{1} \end{pmatrix} \begin{pmatrix} \mathbf{1} & \mathbf{0} \\ \mathbf{0} & \mathbf{C}_{22} \end{pmatrix} = \begin{pmatrix} \mathbf{C}_{11} & -\mathbf{C}_{11} \mathbf{C}_{11}^T \mathbf{S}_{12} \mathbf{C}_{22} \\ \mathbf{0} & \mathbf{C}_{22} \end{pmatrix}.$$ (9.16)

这些方程可以转化为

```python
def schmidt_orth_vectorized(s):
    n = s.shape[0]
    m = n // 2
    c_block11 = schmidt_orth(s[:m,:m])
    s_block12 = np.dot(c_block11.T, s[:m,m:])
    c_block12 = -np.dot(c_block11, s_block12)
    s_block22 = s[m:,m:] - np.dot(s_block12.T, s_block12)
    c_block22 = schmidt_orth(s_block22)
    cs = np.zeros((n, n))
    cs[:m,:m] = c_block11
    cs[m:,m:] = c_block22
    cs[:m,m:] = np.dot(c_block12, c_block22)
    return cs
```

这个向量化版本通过利用矩阵乘法函数 `np.dot` 消除了 for 循环。其性能几乎是之前版本 `schmidt_v2.py` 的两倍。**行分析器显示，该函数的瓶颈在于两次调用 `schmidt_orth` 来计算 $\mathbf{C}_{11}$ 和 $\mathbf{C}_{22}$。为了进一步提升性能，我们可以用函数自身的调用替换对 `schmidt_orth` 的两次调用，从而得到如下所示的递归版本：**

```python
def schmidt_orth_recursive(s):
    n = s.shape[0]
    if n < 8:
        return schmidt_orth(s)

    n = s.shape[0]
    m = n // 2
    c_block11 = schmidt_orth_recursive(s[:m,:m])
    s_block12 = np.dot(c_block11.T, s[:m,m:])
    c_block12 = -np.dot(c_block11, s_block12)
    s_block22 = s[m:,m:] - np.dot(s_block12.T, s_block12)
    c_block22 = schmidt_orth_recursive(s_block22)
    cs = np.zeros((n, n))
    cs[:m,:m] = c_block11
    cs[m:,m:] = c_block22
    cs[:m,m:] = np.dot(c_block12, c_block22)
    return cs
```

递归函数比之前的版本 (`schmidt_v2.py`) 快近 60 倍。**根据 `perf stat` 的结果，最显著的改进来自于 L1D 缓存访问和分支指令的减少。这种增强主要归功于 NumPy 库中高效的矩阵乘法函数，它有效地利用了缓存和 SIMD 指令。**

#### 9.3.4 优化张量索引效率

对NumPy数组的单个元素进行索引效率低下，尤其是在处理高维数组时。索引过程涉及将高维索引转换为一维地址。此转换需要多个步骤，包括对每个索引进行边界检查、遍历索引和步长，以及计算索引与步长乘积的总和。

为了提高索引效率，一种策略是通过降低数组的维度来简化地址计算过程。例如，在我们在第9.1.5.4节讨论的矩阵乘法程序中，矩阵元素是通过两个下标访问的。通过引入一个中间向量，矩阵索引被转换为一维数组索引，这可以提升程序性能。

```python
def matmul_nn_v3(a, b):
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    for i in range(arow):
        c_i = c[i]
        for k in range(acol):
            a_ik = a[i,k]
            b_k = b[k]
            for j in range(bcol):
                c[j] += a_ik * b[j]
    return c
```

另一种提高索引效率的方法是使用间接索引。尽管间接索引通常由于缓存利用率差和数据预取无效而不受欢迎，但在某些情况下，对于高维数组，它可能比直接索引方法更高效。例如，在我们将在第12章讨论的积分计算程序中，我们将遇到一个用于计算张量元素的递归程序：

```python
lkl = lk + ll
for lx in range(1, ll+1):
    for ly in range(ll+1-lx):
        for lz in range(ll+1-lx-ly):
            lsum = lx + ly + lz
            for kx in range(lkl+1-lsum):
                for ky in range(lkl+1-lsum-kx):
                    for kz in range(lkl+1-lsum-kx-ky):
                        a[kx,ky,kz,lx,ly,lz] = a[kx+1,ky,kz,lx-1,ly,lz] \
                            + Xcd * a[kx ,ky,kz,lx-1,ly,lz]
```

这个递归程序的计算成本主要由张量索引的成本决定。在这种情况下，间接索引可以比直接索引更高效。具体来说，我们预先计算嵌套迭代中涉及的每个张量元素的地址。然后，我们将张量转换为一维数组，并使用缓存的间接索引遍历该一维数组。

```python
def cache_indexing(lk, ll, a):
    lkl = lk + ll
    for lx in range(1, ll+1):
        for ly in range(ll+1-lx):
            for lz in range(ll+1-lx-ly):
                lsum = lx + ly + lz
                for kx in range(lkl+1-lsum):
                    for ky in range(lkl+1-lsum-kx):
                        for kz in range(lkl+1-lsum-kx-ky):
                            idx0.append((kx  , ky, kz, lx  , ly, lz))
                            idx1.append((kx+1, ky, kz, lx-1, ly, lz))
                            idx2.append((kx  , ky, kz, lx-1, ly, lz))
    idx0 = np.ravel_multi_index(np.array(idx0).T, a.shape)
    idx1 = np.ravel_multi_index(np.array(idx1).T, a.shape)
    idx2 = np.ravel_multi_index(np.array(idx2).T, a.shape)
    return idx0, idx1, idx2

idx0, idx1, idx2 = cache_indexing(lk, ll, a)
assert sub.flags.c_contiguous
a_view = a.ravel()
a_view[idx0] = a_view[idx1] + Xcd * a_view[idx2]
```

### 9.4 编译Python代码

纯Python代码运行缓慢，主要是由于动态类型的开销和运行时逐行解释的开销。编译技术可以解决这些问题并加速Python代码的性能。常见的编译方法包括JIT（即时）编译和AOT（提前）编译。JIT编译是在运行时，在执行特定代码之前，将Python字节码翻译成机器码（二进制代码）的过程。Numba [13]、JAX [14] 和 PyPy 是采用JIT编译的代表性例子。对于AOT编译，流行的工具包括Cython [15]、Pythran [16]、Nuitka [17]、ShedSkin [18] 和 Codon [19]。然而，对于科学应用，PyPy、Nuitka、Shedskin 和 Codon 由于对NumPy功能的支持有限，并不是合适的选择。在本节中，我们将探讨 Numba、JAX、Cython 和 Pythran 中使用的优化技术。

#### 9.4.1 Numba

Numba 是一个专门用于数值计算任务的JIT编译工具。它在加速算术运算和循环方面特别有效。然而，它不太适合大量使用面向对象编程或Python动态特性的代码段。Numba 支持 CPU 和 GPU 架构的JIT编译。我们将在本节重点关注 CPU 方面，并将 GPU 的讨论推迟到第11章。

Numba 的基本用法很简单。只需在我们要优化的函数上添加 `@numba.jit` 装饰器即可。Numba 将在首次运行时编译目标函数，这会带来一些预热开销。

如 Numba 文档 [20] 所述，Numba 使用 `llvmlite` 库 [21] 将 Python 代码转换为 LLVM IR（中间表示）。然后，它使用 LLVM（低级虚拟机）编译器来执行生成的 IR。在此过程中，它不会生成任何 C 或 C++ 代码文件作为中间层。因此，传统的代码检查工具，如 GDB（GNU 调试器）或 perf 注解，不适用。以下 Numba 命令可用于转储 LLVM IR：

```bash
$ numba --annotate --dump-llvm coulomb_2e_0S.py
$ numba --dump-optimized coulomb_2e_0S.py
$ numba coulomb_2e_0S.py --annotate-html coulomb_2e_0S.html
```

原则上，可以分析 LLVM IR 以确定 JIT 编译是否生成了合理的机器码。但是，我们将跳过此分析，因为它需要对 LLVM 有深入的理解，这超出了本书的范围。

Numba JIT 装饰器有几个关键字选项会影响运行时性能 [22]：

- **`nopython` 模式**。当使用 `nopython` 模式装饰器 `@numba.njit` 时，Numba 完全摒弃了 Python 对象的动态特性，并生成具有最高性能的代码。
- **函数内联**。内联可以减少函数调用的开销。Numba JIT 提供了关键字 `inline='always'` 以方便函数内联。`inline` 关键字可以设置为其他值以启用条件内联 [23]。
- **并行执行**。通过使用装饰器 `@numba.njit(parallel=True)` 和 `numba.prange` 迭代器，Numba 可以使用多个线程并行执行迭代器。如下例所示，每个线程累加自己的部分和，然后通过跨线程归约将它们合并。

```python
@numba.njit(parallel=True)
def do_sum_parallel(A):
    n = len(A)
    acc = 0.
    for i in numba.prange(n):
        acc += np.sqrt(A[i])
    return acc
```

- **函数签名。** JIT 优化的一个挑战是预热开销，尤其是在编译复杂函数时。使用选项 `@numba.njit(cache=True)` 来缓存 LLVM IR 可以帮助减少预热开销。此外，指定显式函数签名可以简化类型推断过程，从而提高预热速度。但是，请注意，函数签名和 LLVM IR 缓存都不能提升运行时性能。
- **快速数学运算。** 配置 `fastmath=True` 可以启用精度较低但速度更快的数学运算。启用此选项以使 LLVM 编译器利用 FMA（融合乘加）指令非常重要。

在某些情况下，需要应用 Numba JIT 编译来优化涉及 NumPy 数组对象和函数的代码。以下是优化与 NumPy 相关代码的几种策略：

- NumPy 数组类和许多 NumPy 函数在 Numba 包中被重新实现，以更好地适应 JIT 编译。Numba 可以识别这些 NumPy 函数，并从其内部代码库 [24] 中选择最合适的实现。手动实现 NumPy 函数然后使用 JIT 编译代码通常是不必要的，也不太可能导致性能提升。
- Numba 可以自动将 NumPy ufuncs 和广播代码展开为迭代代码。当处理具有单位步长（即连续内存访问）的数组时，Numba 不仅会展开 ufuncs，还会为 LLVM 编译器开启向量化选项。在这种情况下，可以通过 Numba 的 JIT 编译获得显著的性能提升。然而，在非连续内存访问的情况下，JIT 编译和 NumPy ufuncs 之间的性能差异并不显著。
- 在处理 NumPy 广播代码的循环展开时，LLVM 无法准确检测潜在的数据依赖性或内存重叠。因此，它选择保守的方法，不对广播操作进行 SIMD 向量化。如果我们在程序中手动展开广播代码，LLVM 编译器将看到迭代中变量的更多上下文。这个额外的上下文增加了 LLVM 编译器成功利用 SIMD 向量化的可能性。通常建议手动展开广播代码的循环。
- 数组步长、循环顺序、缓存有效性是需要考虑的重要因素，即使使用 Numba JIT 编译也是如此，正如我们在第 9.1.5 节中讨论的那样。
- 循环展开对于优化 Numba JIT 代码的性能很有用。

##### 9.4.1.1 循环展开

循环展开技术并不能提升纯Python代码的性能。它是优化Numba JIT编译代码的有效方法。循环展开技术可以减少迭代次数，并最小化与循环控制逻辑相关的开销。此外，它还能降低CPU流水线停顿的可能性。

Numba中没有用于循环展开的关键字。相反，必须为特定的循环索引显式写出展开后的语句。循环展开的一个关键考虑因素是确定要展开哪个索引。如果展开一个短循环，迭代可能会频繁落入展开不适用的边缘情况。另一方面，展开最内层的循环可能会使编译器混淆。编译器可能会错误地检测到内存重叠，从而拒绝应用SIMD向量化。通常，更倾向于在外层循环中展开一个长循环。例如，在下面的`matmul_nn_tiling`函数中，我们选择展开一个长度为200的中间循环。展开后的代码运行速度大约是第9.1.5.4节中先前实现的两倍。

```python
@numba.njit(cache=True)
def matmul_nn_tiling_unrolled(a, b):
    '''Matrix multiplication a * b with loop tiling'''
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    block_size = 200

    for i0 in range(0, arow, block_size):
        i1 = min(i0 + block_size, arow)
        for j0 in range(0, bcol, block_size):
            j1 = min(j0 + block_size, bcol)
            for k0 in range(0, acol, block_size):
                k1 = min(k0 + block_size, acol)
                for i in range(i0, i1-3, 4):
                    for k in range(k0, k1):
                        a_ik0 = a[i+0,k]
                        a_ik1 = a[i+1,k]
                        a_ik2 = a[i+2,k]
                        a_ik3 = a[i+3,k]
                        for j in range(j0, j1):
                            b_kj = b[k,j]
                            c[i+0,j] += a_ik0 * b_kj
                            c[i+1,j] += a_ik1 * b_kj
                            c[i+2,j] += a_ik2 * b_kj
                            c[i+3,j] += a_ik3 * b_kj
                for i in range(i+4, i1):
                    for k in range(k0, k1):
                        a_ik = a[i,k]
                        for j in range(j0, j1):
                            c[i,j] += a_ik * b[k,j]
    return c
```

在某些情况下，仅仅展开单个循环可能无法产生令人满意的性能。特别是当循环规模较短时，处理边缘情况的开销可能主导计算。在这种情况下，我们可以激进地展开整个函数，为每个可能的问题规模推导出特定的函数。这种穷举展开方法可以使用第5章讨论的元编程技术以编程方式实现。

以`schmidt_orth`函数为例，我们可以实现以下函数生成器`unroll_schmidt_orth`，根据`schmidt_orth`的原始Python实现自动生成展开后的代码。与原始版本相比，除了迭代索引外，所有计算语句都被转换为字符串表示。给定一个由n表示的问题规模，通过运行字符串混合代码，我们可以获得一个表示为字符串的展开后的Python函数。然后我们使用`exec`函数来编译和注册生成的Python代码。

```python
import jinja2
import numpy as np
from numba.pycc import CC

unroll_tpl = jinja2.Template('''
def schmidt_orth_n({{ n }})(s):
{%- for line in code %}
    {{ line }}
{%- endfor %}
''')

def unroll_schmidt_orth(n):
    code = []
    code.append(f'cs = np.zeros(({n}, {n}))')
    for j in range(n):
        code.append(f'fac = s[{j},{j}]')
        for k in range(j):
            code.append('dot_kj = 0.')
            for i in range(n):
                code.append(f'dot_kj += cs[{k},{i}] * s[{j},{i}]')
            for i in range(n):
                code.append(f'cs[{j},{i}] -= dot_kj * cs[{k},{i}]')
            code.append('fac -= dot_kj * dot_kj')
        code.append('fac = fac**-.5')
        code.append(f'cs[{j},{j}] = fac')
        for i in range(j):
            code.append(f'cs[{j},{i}] *= fac')
        code.append('return cs.T')

    exec(unroll_tpl.render(n=n, code=code))
    return vars()[f'schmidt_orth_n{n}']

cc = CC('schmidt_unrolled')
for i in range(8):
    fn = unroll_schmidt_orth(i)
    print(fn.__name__)
    cc.export(fn.__name__, 'f8[:,:](f8[:,:]')(fn)
cc.compile()
```

函数展开可能导致大量代码，这可能会导致JIT编译的预热时间更长。为了减少预热成本，我们在这里使用AOT编译[25]。AOT编译输出一个可导入的Python模块，对于我们Python 3.10环境，命名为`schmidt_unrolled.cpython-310-x86_64-linux-gnu.so`。然后我们开发一个名为`schmidt_orth_small_size`的函数，专门用于小规模的`schmidt_orth`。当处理小重叠矩阵时，展开后的函数与原始Python函数`schmidt_orth`相比，实现了近150倍的加速。

```python
import numpy as np
import schmidt_unrolled

schmidt_orth_small_size = [
    getattr(schmidt_unrolled, f'schmidt_orth_n{n}') for n in range(8)]

def schmidt_orth_recursive_unrolled(s):
    n = s.shape[0]
    if n < 8:
        return schmidt_orth_small_size[n](s)

    n = s.shape[0]
    m = n // 2
    c_block11 = schmidt_orth_recursive(s[:m,:m])
    s_block12 = np.dot(c_block11.T, s[:m,m:])
    c_block12 = -np.dot(c_block11, s_block12)
    s_block22 = s[m:,m:] - np.dot(s_block12.T, s_block12)
    c_block22 = schmidt_orth_recursive(s_block22)
    cs = np.zeros((n, n))
    cs[:m,:m] = c_block11
    cs[m:,m:] = c_block22
    cs[:m,m:] = np.dot(c_block12, c_block22)
    return cs
```

虽然展开通常可以提高性能，但重要的是要考虑展开（以及函数内联）的收益与对指令缓存性能的潜在影响之间的权衡。使用内联和展开技术显著增加了CPU必须加载和解码的指令数量。这可能会增加缓存的压力，因为解码后的指令存储在L1I缓存中。L1I缓存未命中的惩罚与L1D缓存未命中的惩罚相当，这意味着至少存在访问L2缓存的延迟。因此，L1I缓存未命中的总惩罚可能超过L1D缓存未命中的惩罚。

##### 9.4.1.2 Numba向量化问题

Numba不直接支持汇编代码或SIMD内联函数进行向量化。它依赖底层的LLVM来分析内存布局和向量化模式，以确定程序是否适合SIMD向量化。有时，LLVM可能会错误地识别数据重叠。这导致Numba JIT忽略了实际上可以SIMD向量化的情况，例如第9.1.5.4节中显示的平铺程序`matmul_nn_tiling`。

要检查Numba JIT是否使用了SIMD向量化，我们可以向LLVM编译器添加选项`--debug-only=loop-vectorize`[26]

```python
import llvmlite.binding as llvm
llvm.set_option('', '--debug-only=loop-vectorize')
```

此选项将提供LLVM如何检查向量化的详细信息。例如，下面的输出表明编译器识别了一个向量化候选，但拒绝向量化代码。

```
LV: Can't vectorize due to memory conflicts
```

检查SIMD向量化的另一种方法是检查Numba JIT编译产生的汇编代码。我们可以利用下面的`find_instr`函数来搜索特定的汇编指令或SIMD寄存器。例如，要识别AVX级别的向量化，我们可以搜索`ymm`寄存器。

```python
import numpy as np
from matmul import matmul_nn_tiling

def find_instr(func, keyword, sig=0, limit=5):
    count = 0
    for l in func.inspect_asm(func.signatures[sig]).split('\n'):
        if keyword in l:
            count += 1
            print(l)
            if count >= limit:
                break
    if count == 0:
        print('No instructions found')

matmul_nn_tiling(np.eye(3), np.eye(3))
find_instr(matmul_nn_tiling, 'ymm')
```

向量化经常失败，因为当边界在循环期间动态生成时，数组边界存在不确定性。目前尚不清楚为什么LLVM无法识别数组边界。为了规避LLVM边界检查器的限制，一种方法是简化数组索引，例如在以下示例中使用临时一维数组cp。

```python
@numba.njit(fastmath=True, cache=True)
def matmul_nn_tiling_simd(a, b):
    '''Matrix multiplication a * b with loop tiling'''
    arow, acol = a.shape
    brow, bcol = b.shape
    assert acol == brow
    c = np.zeros((arow, bcol))
    block_size = 200

    for i0 in range(0, arow, block_size):
        i1 = min(i0 + block_size, arow)
        for j0 in range(0, bcol, block_size):
            j1 = min(j0 + block_size, bcol)
            for k0 in range(0, acol, block_size):
                k1 = min(k0 + block_size, acol)
                for i in range(i0, i1):
                    cp = c[i,j0:j1]
                    for k in range(k0, k1):
                        a_ik = a[i,k]
                        bp = b[k,j0:j1]
                        for j in range(j1-j0):
                            cp[j] += a_ik * bp[j]
    return c
```

请注意本示例中的配置 `fastmath=True`。`fastmath` 模式是如何影响 SIMD 向量化的？许多 CPU 支持 FMA（融合乘加）指令。FMA（以及其他算术 SIMD 指令）被认为会影响数值计算的精度。LLVM 仅在启用 `fastmath` 模式时才生成 FMA 指令。这是 LLVM 编译器与 GCC 编译器在处理 FMA 指令时的一个细微差别。

#### 9.4.2 Cython

Cython 是一款优秀的 AOT 工具，它将 Python 代码翻译成中间 C 代码，然后使用 GCC（或 Clang）进行编译。这类工具通常被称为转译器，因为它们只执行源到源的翻译，而不是直接编译成机器码。将 C 代码作为中间层的主要优势在于，它允许我们使用 GDB 和标准 C 程序分析器来检查中间 C 代码。

使用 Cython 编译 Python 代码非常直接，正如我们在第 8 章第 8.2.2 节中所讨论的。然而，Cython 编译的纯 Python 代码只能提供有限的性能提升。

优化 Cython 代码的策略旨在消除任何 Python 对象的痕迹。基于这一理念，我们可以采用多种技术来使 Cython 生成更高效的代码。

- *为每个变量进行类型声明*，包括所有函数参数和返回值。Cython 无法准确推断数据类型。没有精确的数据类型信息，Cython 会将这些变量视为 Python 对象。Cython 的类型声明采用 C 风格的语法，以 `cdef` 前缀表示，例如 `cdef int`、`cdef double` 或 `cdef class`。
- 使用*类型化内存视图*来指定 NumPy 数组的结构，包括数据类型、维度和步幅。例如，在类型声明中

`cdef double[:, ::1] a_view = a`

符号 `double[:, ::1]` 表示该数组是 `double` 类型且是二维的。最后一个索引中的 `::1` 表示该最后一个维度的步幅为单位步幅，表明该内存视图是 C 连续的。Cython 内存视图支持各种步幅模式 [27]。编程中常用的两种布局是 C 连续 `[:, ::1]` 和 Fortran 连续 `[::1, :]`。Cython 能够为这两种特定的步幅模式优化索引效率。
- *为 NumPy ufunc 和广播操作使用显式循环*。与 Numba 不同，Cython 无法自动优化 NumPy ufunc 或广播操作。Cython 将它们视为常规的 Python 语句。为了获得更好的性能，我们必须手动展开 NumPy ufunc 和广播操作的循环。
- *避免任何 Python 语法糖*。Cython 转译器无法处理大多数 Python 语法糖。它通常将它们视为常规的 Python 语句，并生成缓慢且涉及 Python 的代码。例如，Cython 不支持用于迭代可迭代对象的 Python 语法。

```
for x in array:
    ...
```

即使 `x` 和 `array` 的类型都已显式声明，Cython 也无法完全消除 Python 痕迹并为此次迭代生成高效的 C 代码。生成的代码首先从可迭代对象（`array`）中提取一个元素作为中间 Python 对象，然后利用 Python-C API 将中间变量绑定到 `x`。同样，其他循环迭代器如 `enumerate` 和 `zip` 在 Cython 化中也是不受支持的语法糖。最有效的迭代方法是*先范围后索引*的方法，这与优化纯 Python 代码的做法完全相反。

```
for i in range(len(array)):
    x = array[i]
    ...
```

- 使用 *Cython 编译器指令*来禁用 Python 特定的检查 [28]。编译器指令可以在源代码中注释，也可以通过命令行指定。下面，我们概述了源代码中几个对数值计算有益的设置。

```
#cython: boundscheck=False
#cython: wraparound=False
#cython: overflowcheck.fold=False
#cython: cdivision=True
```

- *使用 OpenMP 线程实现并行* [29]。要在 Cython 中激活 OpenMP 并行化，我们需要将 `range` 语句替换为 `cython.parallel.prange` 函数，并在 `.pyx` 文件中包含以下编译器指令

```
#distutils: extra_compile_args=-fopenmp
#distutils: extra_link_args=-fopenmp
```

- 其他优化技术，如在 Numba 优化（第 9.4.1 节）中讨论的，包括但不限于优化数组步幅、调整循环顺序、提高缓存利用率以及实现循环展开。

在 Cython 中使用 OpenMP 并行化时，归约约定可能有些不寻常且容易出错。Cython 在推断归约操作方面不如 Numba 智能。Numba 可以根据变量的作用域自动确定是否需要归约，并避免对 `prange` 上下文内的私有变量应用归约。相比之下，Cython 仅根据就地运算符（`+=`、`-=`、`*=` 等）的存在来推断归约。例如，在下面的代码片段中，即使 `x` 只是 `prange` 上下文内的一个临时变量，Cython 也会错误地在 `prange` 结束时对 `x` 和 `v` 都执行归约。

```
cdef double v = 0
cdef double x
for i in cython.parallel.prange(n, nogil=True):
    x = 0.
    x += a[i] * a[i]
    v += x
```

为了帮助 Cython 准确识别归约操作，我们应该避免在 `prange` 上下文内对局部变量使用就地运算符。上述代码片段应相应地进行修正。

```
cdef double v = 0
cdef double x
for i in cython.parallel.prange(n, nogil=True):
    x = 0.
    x = x + a[i] * a[i]
    v += x
```

通过应用上述所有优化技巧，我们可以为 `schmidt_orth` 问题实现 Cython 代码。

```
#cython: boundscheck=False
#cython: wraparound=False
#cython: overflowcheck.fold=False
#cython: cdivision=True
#cython: language_level=3
#distutils: extra_compile_args=-fopenmp
#distutils: extra_link_args=-fopenmp

import numpy as np
from cython.parallel import prange

def schmidt_orth(double[:, ::1] s):
    cdef int n = s.shape[0]
    _cs = np.zeros((n, n))
    cdef double[:, ::1] cs = _cs
    cdef int i, j, k
    cdef double dot_kj, fac
    cdef double[::1] dot_kj_buf = np.empty(n)

    for j in range(n):
        fac = s[j,j]
        for k in prange(j, schedule='static', nogil=True):
            dot_kj = 0.
            for i in range(n):
                dot_kj = dot_kj + cs[k,i] * s[j,i]
            fac -= dot_kj * dot_kj
            dot_kj_buf[k] = dot_kj

        for i in prange(n, schedule='static', nogil=True):
            for k in range(j):
                cs[j,i] -= dot_kj_buf[k] * cs[k,i]

        if fac <= 0:
            raise RuntimeError(f'schmidt_orth fail. j={j} fac={fac}')
        fac = fac**-.5
        cs[j,j] = fac
        for i in range(j):
            cs[j,i] *= fac
    return _cs.T
```

原始输出：schmidt_v2_cython.c
```
01: #cython: boundscheck=False
02: #cython: wraparound=False
03: #cython: overflowcheck.fold=False
04: #cython: cdivision=True
05: #cython: language_level=3
06: #distutils: extra_compile_args=-fopenmp
07: #distutils: extra_link_args=-fopenmp
08:
09: import numpy as np
10: from cython.parallel import prange
11:
12: def schmidt_orth(double[:, ::1] s):
13:     cdef int n = s.shape[0]
14:     _cs = np.zeros((n, n))
15:     cdef double[:, ::1] cs = _cs
16:     cdef int i, j, k
17:     cdef double dot_kj, fac
18:     cdef double[::1] dot_kj_buf = np.empty(n)
19:
20:     for j in range(n):
21:         fac = s[j,j]
22:         for k in prange(j, schedule='static', nogil=True):
23:             dot_kj = 0.
24:             for i in range(n):
25:                 dot_kj = dot_kj + cs[k,i] * s[j,i]
26:             fac -= dot_kj * dot_kj
27:             dot_kj_buf[k] = dot_kj
28:
29:         for i in prange(n, schedule='static', nogil=True):
30:             for k in range(j):
31:                 cs[j,i] -= dot_kj_buf[k] * cs[k,i]
32:
33:         if fac <= 0:
34:             raise RuntimeError(f'schmidt_orth fail. j={j} fac={fac}')
35:         fac = fac**-.5
36:         cs[j,j] = fac
37:         for i in range(j):
38:             cs[j,i] *= fac
39:     return _cs.T
```

图 9.3
在 HTML 中可视化的 Cython 注解。

我们的 Cython 代码是否合理实现，即所有不必要的 Python 语句都已消除？我们可以使用 Cython 注解来分析代码：

```
$ cython -a schmidt_v2_cython.pyx
```

此命令会在 HTML 文件中生成注解结果，可在网页浏览器中查看（图 9.3）。Cython 注解使用颜色编码来突出显示 Cython 化代码中 Python 代码的存在。更深的黄色（印刷版中为灰色）意味着更多的 Python 痕迹，因此效率较低。目标是尽可能消除或减弱黄色高亮部分。在 `schmidt_orth` 函数的注解中，我们可以观察到对应于 NumPy 数组分配、错误处理、函数签名行和返回语句的黄色行。如果问题规模足够大，这些黄色行对性能的影响并不显著，因为大部分执行时间都花在循环内部。然而，对于小规模问题，这些黄色行引入的开销可能不可忽略。因此，虽然 Cython 是提高慢速 Python 函数性能的有用工具，但它可能不是小规模问题的理想选择。

#### 9.4.3 Pythran

Pythran 是一种 AOT 工具，可将 Python 代码翻译成中间 C++ 代码。中间 C++ 代码可以编译成可导入的 Python 扩展。
Pythran 不需要对 Python 代码进行大量修改。它只需要在 Python 代码中包含函数签名注解，称为 *Pythran 指令*。这些指令有助于 Pythran 推断数据类型并优化函数。例如，`schmidt_orth` 函数的 Pythran 指令是

```
#pythran export schmidt_orth(float64[:,:])
def schmidt_orth(s):
    ...
```

显然，注释行中的 Pythran 指令不会影响原始 Python 代码的执行。在 Pythran 中使用 OpenMP 并行化时，像

```
#pragma omp for schedule(static)
```

这样的 OpenMP 指令可以作为注释行注入到 Python 代码中。这是 Pythran 相对于 Cython 的一个优势，因为它的输入就是标准的 Python 代码。人们不需要像学习一门新语言那样记住特定的细节。
Pythran 不需要指定局部变量的类型细节，也不需要遵循任何特定的 Python 语法糖。它利用 C++ *表达式模板*技术来推断类型、生成循环、优化数组索引并采用 SIMD 向量化。Pythran 使用 C++ 模板内部实现了 NumPy ndarray。在大多数情况下，表达式模板技术能够为 NumPy ufunc 和广播操作生成高效的迭代代码。与 Numba 和 Cython 不同，手动扩展广播操作并不能提高性能。只有在少数情况下存在例外。一个例子是处理数组的花式索引或切片的代码。我们观察到，手动扩展的代码比 C++ 表达式模板生成的代码更高效。

在 Pythran 中可以采用的优化技巧不多。一种方法是更改 C++ 编译器和编译选项。Pythran 的 C++ 编译器和编译选项可以在 ~/.pythranrc 中配置。例如，

```
[compiler]
cflags=-std=c++11 -O3 -march=native -ffast-math
```

更多关于编译选项的讨论可在第 9.5.1 节中找到。

Pythran 仅支持 Python 语法和库的一个子集。支持的模块和函数在其文档 [30] 中有详细说明。编译 Python 文件时，Pythran 需要将所有依赖模块编译成一个扩展。不支持在 Pythran 扩展中导入 Python 模块。如果依赖模块中有任何不支持的函数，编译将失败。因此，Pythran 不适合编译涉及多个 Python 模块的大型项目。

#### 9.4.4 Cython、Pythran 和 Numba 的比较

表 9.4 总结了 Numba、Cython 和 Pythran 的技术方面。下面我们对这三种技术进行详细比较。

### 易用性

使用 Numba 和 Pythran 只需要一行装饰器或指令。此外，这两个工具不会改变原始 Python 代码，使其更容易调试和测试。相比之下，Cython 引入了一种新语言，尽管语法接近 Python。掌握这门新语言存在学习曲线，尤其是在追求最佳性能时。此外，Cython 代码不能直接由 Python 解释器执行。调试 Cython 代码不如使用其他两种工具调试那样直接。

### 对 Python 特性的支持

Numba 和 Cython 支持大多数 Python 语言特性，尽管使用这些特性可能会导致性能下降。Python 模块可以导入到使用 Numba 和 Cython 编译的程序中。然而，Pythran 不支持将其他 Python 模块或函数导入到 Pythran 编译的代码中。这一限制限制了 Pythran 可以有效应用的应用范围。

### 优化提示

Cython 和 Numba 都提供 HTML 代码注解功能。这些注解对于分析编译代码中每个 Python 语句的复杂性和效率非常有用。Cython 的注解更进一步，突出显示了可能未得到最佳优化的代码。在 Pythran 生成的 C++ 代码中，包含注释行以将 C++ 代码映射回原始 Python 语句。然而，Pythran 中广泛使用 C++ 模板使得代码分析更具挑战性。

### 性能分析

这三种编译方法都不适用于传统的 Python 性能分析器，如 cProfile 或 Line profiler。然而，py-spy 性能分析器可以解释嵌入在 Cython 化代码中的行指令。在 py-spy 生成的火焰图中，C 函数调用的成本可以被聚合并归因于 Cython .pyx 文件中的相应行。

### NumPy 特化

Numba 和 Pythran 对 NumPy 功能进行了特化处理。代码中的所有 NumPy 语句，如数组对象和函数调用，都被替换为它们的自定义实现。通过这样做，NumPy 操作的性能得到自动优化，并且调用 NumPy 的开销最小化。在 Cython 中，NumPy 操作要么被视为常规 Python 对象，要么链接到 NumPy 提供的共享库。除非显式扩展 NumPy ufunc 和广播代码，否则 Cython 中 NumPy 操作的性能与纯 Python 中几乎相同。Cython 仅通过内存视图特化数组索引代码，这些内存视图提供了与 C 级别相当的高效元素访问。

### SIMD 向量化

当 SIMD 向量化可行时，Cython 和 Pythran 是赢家，因为它们可以利用先进的 C 和 C++ 编译器的能力。由这两个工具编译的程序更有可能利用 SIMD 向量化。在某些情况下，Pythran 中的 NumPy 实现可能更倾向于利用 SIMD，这使其比 Cython 编译更高效。由于这一特性，Cython 提供了一个选项，可以使用 Pythran 作为后端来优化 NumPy 操作 [31]。SIMD 向量化在 Numba 中不太直接。为了确保正确性，Numba JIT 倾向于不使用 SIMD 向量化。

### 编译成本

如果只需要编译一次或几次，其成本通常不是主要问题。然而，在程序的开发和优化阶段，编译速度可能会产生一定影响。在这三者中，Numba JIT 通常具有最长的编译时间，而 Cython 是最快的。Numba JIT 的缓慢可以归因于其实现于 Python 中的编译器前端。Cython 和 Pythran 中的代码翻译很快，成本可以忽略不计。编译 Cython 生成的 C 代码比编译 Pythran 生成的模板密集型 C++ 代码更快。

### 执行速度

理论上，JIT 编译有可能提供最佳性能的代码。JIT 编译能够访问和收集广泛的运行时信息。这使得编译器能够执行跨函数优化，并针对特定的底层架构进行定制优化。然而，JIT 编译的优势受到优化过程的复杂性、资源限制、编译成本以及各种其他因素的限制。因此，在实际应用中，JIT 编译可能只利用有限范围的信息，从而导致性能妥协。

### 9.5 使用编译语言进行优化

Python JIT 和 AOT 编译器的发展使我们能够实现编译语言的性能，而无需用这些语言编写代码。尽管这些工具功能强大，但仍有一些任务在编译语言中很简单，但在 Python 编译中不方便或不可行。以下是一些典型场景：

### 使用指针索引数组元素

在 C/C++ 中有多种方法可以使用指针来简化高维数组的索引。然而，在 Python 中直接操作指针是不可行的。为了提高 Python 中数组索引的效率，我们必须从高维数组中切片出一个低维数组，获得一个数组视图。

| | Cython | Pythran | Numba |
|---|---|---|---|
| 编译模式 | AOT | AOT | JIT, AOT |
| 中间语言 | C | C++ | LLVM IR |
| 编译速度 | 快 | 中等 | 慢 |
| 执行速度 | 中等 | 快 | 快 |
| NumPy 特化 | 中等 | 是 | 是 |
| OpenMP 并行 | 是 | 是 | 是 |
| GPU 加速 | 否 | 否 | 是 |
| 优化提示 | C 中的注解 | 否 | LLVM IR 中的注解 |
| Python 性能分析 | 有限 | 否 | 否 |
| 破坏原始代码 | 是 | 否 | 否 |
| Python 特性支持 | 全部 | 有限 | 全部 |
| SIMD 向量化 | 是 | 是 | 有限 |
| 易用性 | 否 | 是 | 是 |

其子块。然而，这种方法在管理低维数组时会引入额外开销。

## 内存管理

在编译型语言中，我们可以采用多种内存管理技术来提高内存效率，例如使用更高效的内存分配器，以及为SIMD操作对齐内存地址。这些方法在Python代码中无法直接使用。

## 与编译器的交互

在C和C++中，我们可以使用*函数属性*[32]和*编译器指令*与编译器进行交互，例如用于内存对齐的函数属性：

```
double roots[8] __attribute__((aligned(32)));
```

以及用于执行SIMD指令的编译器指令：

```
#pragma omp simd
```

这些特性在Python编译工具中不可用。

## 特定硬件的指令和操作

在C和C++中，我们可以使用*编译器内建函数*[33]显式调用SIMD指令。这些编译器内建函数也可以在Cython中调用，它们被视为普通的外部C函数。然而，在Python代码中使用JIT编译直接控制SIMD指令并不方便。

在这些情况下优化程序时，使用编译型语言应比Python编译技术更自然的选择。为了将编译型语言集成到Python代码中，我们可以利用`ctypes`或`cffi`包，如第8章所述。

#### 9.5.1 GCC编译器

除了程序代码本身的优化，编译器和编译选项也会影响程序性能。GCC（GNU编译器集合）和LLVM编译器提供了大量的编译标志，其中一些可以显著影响性能优化。这里，我们将以GCC为例，展示对优化Python扩展有益的编译器选项。尽管这些选项的名称在LLVM中可能略有不同，但原理大体相似。

- `-O2`。`-O2`优化级别是Cython和Pythran中的默认设置。该级别在性能、可移植性、代码大小和编译速度之间取得了平衡。事实上，如果你想为通用平台发布程序，`-O2`是推荐的优化级别。
- `-O3`。`-O3`标志在`-O2`级别应用的优化基础上引入了几个额外的优化。额外优化的详细信息可以在文档（`man gcc`）中找到。在量子化学应用中，以下附加选项尤为重要：
  - `-ftree-loop-vectorize`，
  - `-ftree-slp-vectorize`，
  - `-fversion-loops-for-strides`。
- `-ftree-loop-vectorize`和`-ftree-slp-vectorize`。这两个选项有助于在AST（抽象语法树）上检测向量化能力。如果没有检测到指针依赖或内存重叠，编译器将生成SIMD向量化代码。请注意，这些选项仅启用SIMD向量化的检测。它们并不保证生成SIMD操作。仍然需要适当的设计和实现来确保代码是SIMD可向量化的。
- `-fversion-loops-for-strides`。启用此选项后，编译器将为不同的数组步长生成多个版本的代码。这对于优化单位步长情况下的内存访问特别有益。在AOT编译中，例如使用Cython，数组的访问模式可能无法提前确定。因此，允许编译器生成多个代码版本以优化不同的步长模式是有益的。然而，此编译选项对JIT编译没有提供显著帮助。在JIT编译中，通常可以在IR生成期间应用针对步长的专门处理。
- `-march=native`。`-march=native`标志指示GCC编译器专门为当前平台的硬件优化代码。它使编译器能够利用机器上所有支持的指令和特性。对于Cython和Pythran编译，生成更优化机器代码的最简单方法是将`-O3`标志与`-march=native`结合使用。但是，使用此选项生成的机器代码不可移植，可能无法在不同的机器上运行。此选项不应用于公开发布包。
- `-ffast-math`。此选项可提高特定数学函数（如`sqrt`、`log`、`sin`、`cos`等）的性能。在`-ffast-math`模式下，这些函数通过更快但精度较低的算法进行近似。在某些编译器中，只有当启用`-ffast-math`时才会生成SIMD指令，因为SIMD并行化可能会破坏结合律[34]。然而，GCC允许在不检查`-ffast-math`选项的情况下进行SIMD向量化。

我们如何在Python编译中启用这些编译选项？Numba JIT提供了几个环境变量[35]来调整编译设置。Numba中的默认配置已经相当激进，通常不需要自定义编译器选项。编译器选项主要用于使用Cython和Pythran的AOT编译过程。以下是一些配置编译器选项的可用方法：

- 设置环境变量`CFLAGS`和`CXXFLAGS`，适用于Cython和Pythran。
- 在`setup.py`中添加编译标志，适用于Cython和Pythran。

```
from setuptools import setup, Extension
from Cython.Build import cythonize
setup(
    ext_modules=cythonize([
        Extension('schmidt', ['schmidt_v2_cython.pyx'],
            extra_compile_args=['-fopenmp', '-O3', '-march=native'])
    ]),
)
```

```
from setuptools import setup, Extension
from pythran.dist import PythranExtension
setup(
    ext_modules=[
        PythranExtension('schmidt', ['schmidt_v2_pythran.py'],
            extra_compile_args=['-fopenmp', '-O3', '-march=native'])
    ],
)
```

- 添加带有`distutils:`前缀的Cython编译器指令。这些指令在使用`setup.py`或`cythonize`命令构建扩展时会自动应用。

```
#distutils: extra_compile_args=-fopenmp -O3 -march=native
```

- Pythran的配置文件`~/.pythranrc`。它仅影响从命令行执行`pythran`命令。`setup.py`中的`PythranExtension`不会从此配置文件读取设置。

### 9.6 I/O优化

在大多数量子化学应用中，I/O操作主要与文件I/O相关。在HPC集群上运行的某些应用也可能通过MPI并行化进行网络I/O。优化I/O效率涉及提高带宽和降低延迟。可以采用多种策略来优化I/O，包括：

- 改进数据布局和存储格式。这种方法使数据更易于访问和传输，有效降低延迟。
- 压缩数据。这减少了存储大小并提高了数据传输的带宽效率。
- 将计算与I/O操作重叠以隐藏延迟。
- 利用数据缓存来提高带宽和延迟。

#### 9.6.1 存储布局

**HDF5格式**

许多量子化学方法需要将大型数组作为中间数据存储在磁盘上。HDF5提供了一种与NumPy数组兼容的数据存储布局，支持访问数组内的小片段。

HDF5文件中的数组以行优先格式存储。这种格式有利于顺序访问磁盘上的大量数据。但是，当访问高维数组的子数组时，非连续的数据访问可能变得不可避免，这对于磁盘访问来说并非最优。磁盘操作通常在文件页级别进行，文件页大小通常为4 KiB。即使只访问单个数据元素，也必须读取或写入整个文件页（以及可能的多个相邻页）。因此，当读取或写入数组的一小块时，实际涉及的I/O操作可能远超所需的数据量。为了缓解这个问题，可以使用分块存储。分块存储（图9.4）将物理上相邻的数据划分为小块，从而提高访问数据子集的效率。

![HDF5分块存储。](img/74e895dd743e9154cc4757af34beb267_374_0.png)

**图9.4** HDF5分块存储。

在以下测试中，通过使用分块数据集，第二次测试达到了252 MB/s的吞吐量。相比之下，第一次测试未使用分块存储，仅达到14.4 MB/s的吞吐量。

```python
In [1]: import h5py

In [2]: %%time
    with h5py.File('test_plain.h5', 'w') as f:
        d = f.create_dataset('test', (20000,20000), dtype='f8')
        d[:,:600] = 1.
CPU times: user 369 ms, sys: 1.11 s, total: 1.48 s
Wall time: 6.66 s

In [3]: %%time
    with h5py.File('test_chunk.h5', 'w') as f:
```

d = f.create_dataset(
    'test', (20000,20000), dtype='f8', chunks=(200,200))
d[:,:600] = 1.
CPU times: user 321 ms, sys: 56.9 ms, total: 378 ms
Wall time: 380 ms

测试在 AWS EC2 c5d.xlarge 类型实例上进行。该虚拟机配备 16 GB 物理内存和 SSD 本地存储。为了限制可用内存（在这些测试中为 2 GB），我们在运行测试前在单独的进程中分配了一个巨大的数组。为了消除文件系统缓存的影响，我们在每次测试前使用以下命令手动清除了缓存：

```
$ sync; echo 1 > /proc/sys/vm/drop_caches
```

尽管分块存储提高了访问数据子集的效率，但它引入了额外的复杂性和新的开销。在 HDF5 中，一个块被视为原子对象。当访问块中的任何元素时，整个块都需要从磁盘读取。访问跨越块边界的数据可能会导致一些开销。将访问模式与块的形状对齐有助于减少这种开销。例如，在下面的例子中，第一个测试需要读取 200 个块，而第二个测试需要读取 400 个块。这种差异导致了 50% 的性能差异。

```
In [4]: %%time
    with h5py.File('test_chunk.h5', 'r') as f:
        f['test'][200:400]
CPU times: user 13.7 ms, sys: 13.8 ms, total: 27.5 ms
Wall time: 52.2 ms

In [5]: %%time
    with h5py.File('test_chunk.h5', 'r') as f:
        f['test'][610:810]
CPU times: user 14.4 ms, sys: 28.9 ms, total: 43.2 ms
Wall time: 86.6 ms
```

分块存储的第二个特性是数据集的块在磁盘上是随机存储的。因此，对数据集的顺序访问实际上在读写操作中都涉及一些随机性。在下面的例子中，当读取 640 MB 连续数据时，分块存储与简单的行主序存储相比，产生了 50% 的开销。

```
In [6]: %%time
    with h5py.File('test_plain.h5', 'r') as f:
        a = f['test'][5000:9000]
CPU times: user 38 ms, sys: 495 ms, total: 533 ms
Wall time: 1.65 s

In [7]: %%time
    with h5py.File('test_chunk.h5', 'r') as f:
        a = f['test'][5000:9000]
CPU times: user 142 ms, sys: 658 ms, total: 800 ms
Wall time: 2.49 s
```

## 内存映射

当利用内存映射（memmap）进行数组存储时，存储布局对 I/O 效率也有关键影响。Memmap 允许以行主序或列主序格式存储数据。在顺序访问数据时，它可能优于 HDF5。这是由于 memmap 在内存中移动数据时产生的开销较低。然而，memmap 缺乏以块存储数据的能力，导致在访问非连续数据时性能显著下降。为了评估 memmap 相对于 HDF5 格式的 I/O 性能，我们采用了与之前为 HDF5 进行的类似测试。

```
In [10]: %%time
    d = np.memmap('test_plain.mmap',
                  mode='w+', shape=(20000,20000), dtype=float)
    d[:,:600] = 1.
    d.flush()
CPU times: user 84 ms, sys: 992 ms, total: 1.08 s
Wall time: 1.28 s

In [11]: %%time
    d = np.memmap('test_plain.mmap',
                  mode='r+', shape=(20000,20000), dtype=float)
    d[5000:9000] = 0.
    d.flush()
CPU times: user 122 ms, sys: 365 ms, total: 487 ms
Wall time: 6.23 s

In [12]: %%time
    d = np.memmap('test_plain.mmap',
                  mode='r', shape=(20000,20000), dtype=float)
    a = d[5000:9000]
CPU times: user 14.6 ms, sys: 19.4 ms, total: 33.9 ms
Wall time: 33.5 ms

In [13]: %%time
    d = np.memmap('test_plain.mmap',
                  mode='r', shape=(20000,20000), dtype=float)
    a = d[5000:9000].copy()
CPU times: user 103 ms, sys: 378 ms, total: 481 ms
Wall time: 1.81 s
```

请注意 `numpy.memmap` 和 `h5py` 在处理数组切片时的区别。对 memmap 对象进行切片只会生成一个内存视图。实际的 I/O 操作会推迟到数据被显式访问时才执行。这一特性简化了编程，因为它消除了显式调用文件读写命令的需要。操作系统可以自动同步内存和内存映射文件之间的必要数据。然而，这也意味着我们失去了控制 I/O 操作发生时间的灵活性。除非我们复制 memmap 对象的片段，否则我们无法为即将到来的计算任务准确预取所需数据。在某些应用中，这可能会降低整体性能。

例如，让我们考虑以下在两个 memmap 对象上进行矩阵乘法的测试，它需要 42 秒完成。如果两个数组完全在内存中，计算时间将仅为 29 秒。额外的 13 秒是从 `memmap` 文件加载数据的开销。

```
In [14]: %%time
    a = np.memmap('test_a.mmap',
                  mode='r', shape=(40000,10000), dtype=float)
    b = np.memmap('test_b.mmap',
                  mode='r', shape=(40000,10000), dtype=float)
    c = a.T.dot(b)
CPU times: user 3min 47s, sys: 9.34 s, total: 3min 56s
Wall time: 42.2 s
```

通过将矩阵乘法问题重构为一系列 10000 × 10000 的子矩阵乘法，并使用 `iterate_with_prefetch` 函数（如第 9.6.3 节所述）来重叠计算和 I/O，计算时间可以减少到 37 秒。

```
a = np.memmap('test_a.mmap', mode='r', shape=(40000,10000), dtype=float)
b = np.memmap('test_b.mmap', mode='r', shape=(40000,10000), dtype=float)
def loader(task):
    sub_a = a[task*10000:(task+1)*10000].copy()
    sub_b = b[task*10000:(task+1)*10000].copy()
    return sub_a, sub_b

c = np.zeros((10000,10000))
for task, (sub_a, sub_b) in iterate_with_prefetch(range(4), loader):
    c += sub_a.T.dot(sub_b)
# Wall time: 37.1 s
```

## 第 9 章 程序性能优化

表 9.5 HDF5 与 NumPy memmap 的性能比较。

| | HDF5 | NumPy memmap |
|---|---|---|
| 顺序访问 | 性能尚可 | 比 HDF5 略高效 |
| 随机访问 | 使用块配置时有适度损失 | 如果数据大小超过可用内存，损失显著 |
| 频繁访问 | 由于系统调用，开销较高 | 开销较低 |
| 缓存利用 | 依赖于文件系统缓存 | 基于内存页，更易于管理和高效 |
| 同步 | 将数据从内存移动到磁盘有额外成本 | 内存和磁盘之间自动同步，无开销 |

## HDF5 vs memmap

在访问大型数组对象时，哪种技术更可取，HDF5 还是 memmap？表 9.5 概述了几个需要考虑的因素。通常，HDF5 格式可以在各种场景下提供令人满意的性能。然而，在特定情况下，memmap 被证明更优，包括：

- 顺序数据访问。Memmap 受益于系统缓冲区之间更少的数据移动操作。
- 对热（频繁访问）页面的频繁读写操作。一旦热页面映射到内存中，使用 memmap 访问它们只需要内存操作。此外，对 memmap 数组所做的任何修改都会自动同步到文件。这消除了 HDF5 中数据传输的开销，后者涉及将数据从内存移动到磁盘。
- 当系统有足够内存时，memmap 可以高效地利用系统内存来缓存数据。如果 memmap 文件可以完全缓存在内存中，操作它几乎与直接内存访问一样快。

#### 9.6.2 压缩数据

压缩数据是一种广泛使用的优化技术，用于减少 I/O 压力。量子化学数据通常表现出特定的对称性，例如哈密顿矩阵的厄米特性质，以及电子排斥积分中的 8 重置换对称性。此外，量子化学计算中的原始数据通常包含大量接近零的值。为了压缩量子化学数据，我们可以利用对称性来减少数据量，然后利用稀疏性来实现进一步的压缩。

存储压缩数据的一个选项是使用 HDF5 库 [36] 提供的压缩过滤器。此方法需要在创建 HDF5 数据集时配置压缩过滤器的几个额外参数，如下例所示。

#### 9.6.3 重叠计算与I/O

要重叠计算与I/O，我们可以利用非阻塞I/O操作和数据预取技术。
在阻塞式程序中，任务是顺序执行的，一个接一个。程序会暂停并等待I/O操作完成，然后才能继续执行下一个任务。相反，非阻塞I/O允许程序发起一个I/O操作，然后继续执行其他任务，而无需等待该I/O操作完成。程序可以定期检查I/O操作的状态，并在此期间执行其他任务。使用`concurrent.futures`模块中的`ThreadPoolExecutor`类是实现非阻塞I/O的一种便捷方式。`ThreadPoolExecutor`可以在单独的线程中执行I/O任务，并返回一个`future`对象。通过调用`future.result()`方法，程序可以被阻塞，直到后台任务完成。下面的代码示例展示了如何使用`ThreadPoolExecutor`类来重叠计算与I/O操作。

```python
from concurrent.futures import ThreadPoolExecutor

with h5py.File('test_block.h5', 'r+') as f:
    def save_data(task_id, data):
        f[f'test/{task_id}'] = data

    with ThreadPoolExecutor() as worker:
        for task_id in range(100):
            # 生成数据的代码
            data = np.ones((10000,100))
            # 异步保存数据
            future = worker.submit(save_data, task_id)
```

使用非阻塞I/O，我们可以实现数据预取技术来隐藏数据访问的延迟。在实际需要数据之前，我们可以启动一个线程在后台从存储中读取数据。当需要该数据时，我们可以使用`.result()`方法来获取预加载的数据。例如：

```python
with h5py.File('test_plain.h5', 'r') as f:
    block_size = 200
    rows = f['test'].shape[0]

    def loader(row0):
        row1 = min(row0 + block_size, rows)
        return f['test'][row0:row1]

    with ThreadPoolExecutor(max_workers=1) as worker:
        future = worker.submit(loader, task)
        data1 = prefetch(task1)
        do_some_computation()
        data2 = prefetch(task2)
        do_some_computation()
        computing_with_data(data1.result())
        computing_with_data(data2.result())
        ...
```

数据预取技术可以与循环迭代代码结合使用。在每次迭代中，当发出加载数据的指令时，我们可以为下一次迭代发起一个预取操作，并使用`.result()`方法来访问当前步骤的预取数据。为了简化这个过程，我们实现了一个名为`iterate_with_prefetch`的包装器，如下所示。

```python
from concurrent.futures import ThreadPoolExecutor

def iterate_with_prefetch(tasks, loader):
    with ThreadPoolExecutor(max_workers=1) as worker:
        task_to_run = None
        for task in tasks:
            if task_to_run is None:
                future = worker.submit(loader, task)
                task_to_run = task
                continue
            data = future.result()
            future = worker.submit(loader, task)
            yield task_to_run, data
            task_to_run = task

        data = future.result()
        yield task_to_run, data
```

使用`iterate_with_prefetch`，我们可以按以下方式编写数据加载和计算任务。

```python
with h5py.File('test_plain.h5', 'r') as f:
    block_size = 200
    rows = f['test'].shape[0]

    def loader(row0):
        row1 = min(row0 + block_size, rows)
        return f['test'][row0:row1]

    tasks = range(0, rows, block_size)
    for task, data in iterate_with_prefetch(tasks, loader):
        # 处理数据的代码
```

还存在其他实现异步I/O的技术，例如`asyncio`库，它允许计算和I/O操作的并发执行。`asyncio`可以大大简化异步代码的实现，使代码更全面。然而，HDF5不支持`async`函数。我们在此上下文中不会探讨`asyncio`的使用。

### 9.7 预计算与记忆化

避免冗余计算可以最小化计算成本。如果程序中多次执行相同的计算，可以预先计算并存储结果以供后续使用。

实现预计算有几种策略。例如，如果某些代码片段被重复执行，可以调整数据结构和循环顺序，以便只预先计算这些片段一次。如果一个函数只产生有限数量的可能结果，可以预先计算这些结果并制成表格。当调用该函数时，可以通过查表来检索结果。

基于函数的预计算可以以不同的方式执行。当函数首次使用特定输入调用时，其结果可以存储在缓存中。对于后续使用相同输入的调用，结果将从缓存中获取，而不是重新计算。这种方法被称为*记忆化*。

记忆化要求结果完全由输入决定，并且函数不影响其他函数。这使得记忆化的概念与函数式编程紧密相连。在本节中，我们将探讨记忆化、函数式编程及相关技术。

#### 9.7.1 LRU缓存

在Python中实现记忆化非常简单。它只需要一个Python字典来为函数提供缓存和查找功能。这是一个简单的记忆化装饰器示例。

```python
def cache(f):
    cache = {}
    def f_cached(*args):
        if args in cache:
            return cache[args]
        result = f(*args)
        cache[args] = result
        return result
    return f_cached

@cache
def factorial(n):
    if n <= 1:
        return 1
    return factorial(n-1) * n
```

如果我们不加限制地缓存所有值，缓存最终可能会消耗大量内存。为了解决这个问题，我们需要一种策略来决定哪些数据应该保留在缓存中，哪些应该被驱逐。有多种策略可用于管理缓存，例如：

-   FIFO（先进先出）以淘汰最旧的条目；
-   LIFO（后进先出）以淘汰最新的条目；
-   LRU（最近最少使用）以保留最近访问的条目；
-   LFU（最不经常使用）以保留最频繁访问的条目。

由于数据中广泛存在时间局部性，LRU缓存策略非常适用，并在软件和硬件环境的各种应用中被广泛使用。Python在标准库`functools`中提供了`lru_cache`的实现。除了`lru_cache`，`cachetools`库[39]还提供了其他缓存管理策略的实现。

`lru_cache`可以应用于任何Python函数吗？

在Python中使用`lru_cache`时，有几个技术注意事项我们应该了解：

## 376 第9章 程序性能优化

-   所有*输入变量必须是可哈希且可比较的*。这是字典查找的基本要求。
-   *输入变量应是不可变的*。
-   *缓存的输出无法被释放*。请注意，如果一个缓存对象引用了其他对象，那么这些对象在缓存对象被清除之前不会被释放。这不仅影响记忆化的内存使用，也影响操作系统中的某些资源[40]。通常，我们应避免缓存或引用文件描述符或套接字等资源，因为它们在系统中是有限的。
-   *缓存的输出在多次访问时必须表现一致*。并发函数[41]返回的某些对象不适合缓存。这包括`Future`对象、`Thread`对象（由`threading`库提供）或协程对象（由`async`函数返回）等对象。当这些对象被消耗时，例如在`Thread`上调用`.join()`方法，它们的状态会发生改变。多次消耗这些对象可能导致错误或意外结果。同样，输出中的其他对象，如生成器和迭代器，也不应被缓存。尽管`lru_cache`函数并未明确禁止缓存这些结果，但我们应避免使用LRU缓存来优化这些函数。
-   *缓存的输出应该是不可变的*。我们想要记忆化的函数可能返回一个可变对象，例如NumPy数组。Python并不强制缓存对象的不可变性。我们应避免修改记忆化函数返回的对象。

为了安全地应用记忆化，调用方和被缓存的函数都更倾向于使用函数式编程风格。在深入探讨函数式编程之前，让我们先看看如何为记忆化管理函数的输入参数。

函数的输入参数必须是可哈希的。在Python中，大多数不可变数据类型，如数字、字符串和元组，都是可哈希的。我们可以使用内置函数`hash()`来获取这些对象的哈希值。然而，可变对象，包括列表、集合、字典和NumPy数组，是不可哈希的。为了在记忆化中使用这些可变对象，我们应该将它们转换为相应的不可变数据类型。以下是一些典型的转换：

-   将列表转换为元组；
-   将集合更改为`frozenset`；
-   将NumPy数组转换为字节（利用`ndarray.tobytes()`方法）。

在缓存NumPy数组时，我们可能需要解决与浮点数舍入相关的问题。如果浮点数的微小误差是可以接受的，我们可以使用`np.round`函数来消除不重要的小数位。这种方法可能会导致小的负值被舍入为-0.0。为了移除负零，我们可以简单地将舍入后的数组加上0.0。例如，要将数组限制为仅6位小数，我们可以使用以下语句对数组进行哈希：

```
hash((a.round(6) + 0.0).tobytes())
```

Python没有内置的不可变（冻结）字典。为了对以字典格式呈现的输入进行哈希，一个常见的解决方法是将字典转换为键值对的元组。或者，可以使用`collections`模块中的`namedtuple`类。

```
class CustomHash:
    ...
    def __hash__(self):
        return hash((tuple(self.list), frozenset(self.set),
                     self.array.tobytes(), tuple(self.dict.items())))
```

`hash()`函数可以为某些可变对象生成哈希值，例如用户定义的Python类的实例。

```
In [1]: class Empty:
            pass

In [2]: print(hash(Empty()))
Out[2]:
8733822284401
```

Python会自动为用户定义的类实现`__hash__`和`__eq__`方法。默认情况下，`__hash__`方法为不同的实例生成唯一的哈希值，即使它们是从同一个类创建的并包含相同的数据。因此，具有默认`__hash__`实现的用户定义类不适合记忆化技术。即使缓存中已经存在一个相同的实例，此类实例也不会被缓存查找识别。因此，使用此类实例调用记忆化函数将始终触发对底层函数的调用。为了准确识别相同的实例，必须重写`__hash__`和`__eq__`方法以编码关键属性。

另一方面，我们如何为某些对象禁用记忆化？这可以通过设置`__hash__`方法来实现：

```
class NotHashable:
    __hash__ = None
```

这将导致在将实例传递给记忆化函数时出现`unhashable type`错误。

#### 9.7.2 函数式编程

在我们之前的示例中，程序包含多个修改变量和程序状态的语句，例如为数组元素赋值。这些语句必须按照实现的严格顺序执行。这种编程风格被称为*命令式编程*。

与命令式编程相反，程序也可以仅依赖于纯函数的风格来编写。纯函数是一个数学过程，它计算结果*没有任何副作用*（不修改非局部变量或输入参数）。通过正确定义纯函数 $f_1$, $f_2$, ...，整个计算可以被视为一系列嵌套的函数调用：

```
f_n(..., f_2(f_3(f_1(x), f_2(x)), f_4(x)), ...)
```

这种编程风格被称为*函数式编程*（FP）。
FP在程序优化方面有几个优势：

-   记忆化。纯函数对于相同的输入总是产生相同的输出。这种确定性有助于使用记忆化技术。
-   使用闭包进行预计算。闭包可用于存储预计算的状态。通过从外部函数捕获变量，闭包保留了计算的数据。当闭包被调用时，这些状态不需要重新计算。
-   并行性。FP使得将计算任务分解为更小的、独立的单元变得更容易。这些单元可以并行执行，而无需担心执行顺序。
-   不可变数据的向量化。FP鼓励使用不可变数据，这简化了某些优化操作，例如向量化。向量化的一个常见障碍是算术运算的输出是否与另一个操作数的内存地址重叠的不确定性。在保证数据不可变的情况下，应用向量化变得简单直接。
-   惰性求值。FP支持惰性求值，这意味着表达式仅在实际需要其值时才被求值。这种策略可以通过避免不必要的计算来降低计算成本。

如果你有兴趣探索Python中的FP技术，*SICP in Python* [42]这本书可以是一个很好的起点。
完全放弃赋值语句，如纯FP风格所要求的，在Python中可能不太方便。实际上，我们只需要确保赋值不会引入副作用。如果一个赋值语句仅用于创建局部变量，而不修改任何现有对象，则被认为是无副作用的。事实上，这样的赋值可以转换为函数调用，使代码等同于无赋值的FP风格。例如，在下面的代码中，我们不是使用赋值`dx = point1 - point2`，而是可以使用一个辅助函数来绑定局部变量`dx`，从而达到相同的结果。

```
def euclidean_distance(point1: ndarray, point2: ndarray) -> float:
    dx = point1 - point2
    return sum(dx * dx) ** .5

def euclidean_distance_assignment_free(point1, point2):
    def norm(dx):
        return sum(dx * dx) ** .5
    return norm(point1 - point2)
```

现在让我们重新审视之前讨论过的`schmidt_orth`函数。

def schmidt_orth(s):
    n = s.shape[0]           # (1)
    cs = np.eye(n)           # (2)
    for j in range(n):
        fac = s[j,j]         # (3)
        for k in range(j):
            dot_kj = np.dot(cs[k], s[j])   # (4)
            cs[j] -= dot_kj * cs[k]        # (5)
            fac -= dot_kj * dot_kj          # (6)
        cs[j] /= fac**.5                    # (7)
    return cs.T

第 (1) 至 (4) 行的语句创建了不受任何副作用影响的局部变量。第 (5) 和 (7) 行涉及原地操作，由于它们修改了 `cs` 数组，因此引入了副作用。根据局部变量 `fac` 与输入元素 `s[j,j]` 关联的机制，第 (6) 行可能会改变 `s[j,j]` 的值并引入副作用。为了消除第 (5) 至 (7) 行的副作用，我们可以使用常规赋值语句代替原地修改，例如

```
fac = fac - dot_kj * dot_kj
```

尽管赋值语句两侧使用了相同的变量名 `fac`，但左侧的实例现在指向一个新的局部对象，而不是表达式 `fac - dot_kj * dot_kj` 中的那个对象。因此，我们推导出了无副作用的实现。

```
def schmidt_orth_side_effects_free(s):
    n = s.shape[0]
    cs = []
    guess = np.eye(n)
    for j in range(n):
        fac = s[j,j]
        vec = guess[j]
        for k in range(j):
            dot_kj = np.dot(cs[k], s[j])
            vec = vec - dot_kj * cs[k]
            fac = fac - dot_kj * dot_kj
        cs = cs + [vec / fac**.5]
    return np.array(cs).T
```

此实现可以进一步简化为：

```
def schmidt_orth_side_effects_free(s):
    n = s.shape[0]
    cs = []
    guess = np.eye(n)
    for j in range(n):
        dot_kj = [np.dot(cs[k], s[j]) for k in range(j)]  # (1)
        fac = s[j,j] - sum(x * x for x in dot_kj)  # (2)
        vec = guess[j] - sum(dot_kj[k] * cs[k] for k in range(j))  # (3)
        cs = cs + [vec / fac**.5]  # (4)
    return np.array(cs).T
```

在这个版本中，我们可以识别函数内的子任务以及这些任务之间的依赖关系，如图 9.5 所示。值得注意的是，第 (2) 和 (3) 行的任务是独立的，这允许并行执行。通过将 NumPy 库替换为 Dask 或 JAX 库，我们可以促进这些独立任务在多个设备和机器上的并行执行。

![](img/74e895dd743e9154cc4757af34beb267_388_0.png)

**图 9.5**
函数 `schmidt_orth_side_effects_free` 中的任务依赖关系。

#### 9.7.3 动态规划

递归是函数式编程中广泛使用的技术。它允许我们将复杂问题递归地分解为更易于管理的子问题。通过解决这些较小的问题，我们最终可以解决初始问题。为了优化此过程的效率，我们可以使用记忆化来避免不必要的重新计算。递归和记忆化的结合为动态规划（DP）方法奠定了基础。

要开发一个 DP 求解器，我们可以从解决以下问题开始：

- 如何构建问题，特别是输入和输出的定义？
- 问题的边界是什么？
- 给定一个子问题的解，如何通过将问题规模增加一个单位来推导出解？

一旦我们对这些问题有了清晰的答案，我们就可以将这些答案转化为程序代码，让计算机来搜索解决方案。

例如，让我们考虑在完全组态相互作用（FCI）方法中推导 Slater 行列式基的问题。该问题陈述为：给定 $n$ 个轨道和 $m$ 个电子，行列式基由从 $n$ 个轨道中选择 $m$ 个占据轨道的所有可能组合构成。显然，可能的行列式数量等于二项式系数 $\binom{n}{m}$。

- 输入和输出：问题的输入 $(n, m)$ 是轨道数 $n$ 和电子数 $m$。输出是一个行列式列表。每个行列式由一个占据轨道列表表示。
- 边界：边界位于 $(t, 0)$ 和 $(t, t)$。$(t, 0)$ 处的值是一个空列表，而 $(t, t)$ 处的值是一个包含所有 $t$ 个轨道的单个列表。
- 递归：$(n, m)$ 的解可以从子问题 $(n-1, m-1)$ 和 $(n-1, m)$ 推导出来。这是通过将轨道 $n$ 添加到 $(n-1, m-1)$ 结果中的每个行列式，并保留 $(n-1, m)$ 的所有行列式来实现的。

![](img/74e895dd743e9154cc4757af34beb267_389_0.png)

**图 9.6**
生成 FCI 行列式基的动态规划递归。

图 9.6 展示了通过递归过程生成行列式的流程。上述创建 FCI 行列式基的规则被转化为以下 DP 代码。

```python
from typing import List

class Determinant:
    def __init__(self, occupied_orbitals: List):
        self.occupied_orbitals = occupied_orbitals

    def __repr__(self):
        return f'Det[{self.occupied_orbitals}]'

    @classmethod
    def vacuum(cls):
        return cls([])

    @classmethod
    def fully_occupied(cls, n):
        return cls(list(range(n)))

    def add_occupancy(self, orbital_id):
        assert orbital_id not in self.occupied_orbitals
        return Determinant(sorted(self.occupied_orbitals + [orbital_id]))

@lru_cache(1000)
def dets(n, m) -> List[Determinant]:
    assert n >= m
    if m == 0:
        return [Determinant.vacuum()]
    elif n == m:
        return [Determinant.fully_occupied(n)]
    return (dets(n-1, m) +
            [det.add_occupancy(n-1) for det in dets(n-1, m-1)])
```

到目前为止，我们已经展示了使用递归和记忆化的自顶向下 DP 方法。DP 问题也可以使用自底向上（迭代）方法来解决。这种方法从较小的子问题开始，并迭代地构建原始问题的解。在自底向上方法中，中间 DP 状态通常存储在数组中。然后使用嵌套循环遍历数组，系统地生成 DP 状态。自顶向下和自底向上方法的比较如表 9.6 所示。

自顶向下方法仅根据需要计算必要的中间 DP 状态。相比之下，自底向上方法通常需要在得到最终解之前计算几乎所有子问题。这有时会导致额外的、不必要的工作量。然而，自顶向下方法中的递归由于大量的函数调用、调用栈的增大、哈希成本以及缓存表中的查找操作成本而具有较高的开销。在效率方面，现代计算机处理循环和数组索引操作比处理函数调用和字典查找更高效。因此，自底向上方法往往比自顶向下方法更高效。

将递归转换为迭代本质上涉及将自顶向下 DP 代码重写为自底向上 DP 代码。这种转换通常是优化过程中一个困难且容易出错的步骤。在开始编写迭代代码之前，一个必要的步骤是分析递归代码，以便：

表 9.6 自顶向下和自底向上动态编程方法的比较。

| | 自顶向下方法（递归） | 自底向上方法（迭代） |
|---|---|---|
| 执行 | 函数调用自身 | 指令在嵌套循环中重复执行 |
| 上下文管理 | 每次递归调用创建一个新的执行上下文 | 单个执行上下文 |
| 内存使用 | 由于调用栈而较高 | 较低，因为它使用固定数量的内存 |
| 效率 | 如果未优化则效率较低 | 在 CPU 时间和内存空间方面更高效 |

- 识别不同 DP 状态之间的依赖关系。
- 确定嵌套 for 循环的顺序和每次迭代的方向。
- 确定问题规模，这决定了用于存储 DP 状态的数组的维度。

在 FCI 行列式程序的情况下，DP 状态数组有两个维度。数组大小为 (n_orbitals+1, n_electrons+1)，表示与 0, ..., n_orbitals 个轨道和 0, ..., n_electrons 个电子相关的可能状态。状态之间的依赖关系如图 9.7 所示。

![](img/74e895dd743e9154cc4757af34beb267_391_0.png)

**图 9.7**
生成 FCI 行列式基的自底向上迭代。

基于这些分析，我们可以按照以下步骤开发迭代代码：

1. 创建一个 N 维数组，其中 N 表示递归函数中的参数数量。数组中的每个元素代表一个 DP 状态。DP 状态数组的大小由之前的分析确定。
2. 创建 N 级嵌套 for 循环来遍历 DP 状态数组中的所有元素。迭代的方向根据之前的分析确定。

## 第384页 第9章 程序性能优化

3.  将递归函数的代码块复制到嵌套循环中。用DP状态数组的数组索引替换函数调用。用赋值语句替换返回语句，并继续下一次循环迭代。
4.  运行测试以验证迭代代码。如果测试失败，请检查DP状态是否按正确顺序生成。如有必要，调整迭代方向或for循环的顺序。为避免访问未初始化的DP状态，可以用某些无效值初始化DP状态数组。这些值有助于识别依赖的DP状态是否已正确初始化。

现在，我们可以继续将FCI递归程序转换为迭代程序：

```python
dets = np.empty((n_orbitals+1, n_electrons+1), dtype=object)

for m in range(n_electrons+1):
    for n in range(m, n_orbitals+1):
        if m == 0:
            dets[n,m] = [Determinant.vacuum()]
        elif n == m:
            dets[n,m] = [Determinant.fully_occupied(n)]
        else:
            dets[n,m] = dets[n-1,m] + [
                det.add_occupancy(n-1) for det in dets[n-1,m-1]]
```

### 9.8 使用惰性求值进行优化

通常，程序采用急切求值风格编写，即程序必须在继续执行下一条指令之前计算出表达式的结果。在某些情况下，某些计算的结果可能在后续代码中不会被使用，从而导致不必要的计算。这正是惰性求值发挥作用的地方。惰性求值是一种编程策略，它将表达式的求值推迟到其值实际需要时才进行。通过将求值推迟到必要时，惰性求值可以通过避免不必要的计算来提高程序的效率。

在Python语言中，有几种工具提供了惰性求值的基本功能，例如迭代器（`range`、`zip`、`map`、`enumerate`）和生成器。这些工具不会预先生成整个元素序列。它们只在迭代过程中产生所需的元素。

除了这些Python特性外，惰性求值还经常通过使用额外的函数包装器来延迟计算。例如，与其直接构造日志消息，通常会定义一系列日志方法（例如`debug`、`info`、`warning`）来延迟日志消息的构造。采用这种方法是因为将某些对象格式化或转换为字符串可能是一个资源密集型操作。通过在自定义日志方法中延迟消息构造，我们可以绕过一些不必要的格式化操作。

```python
def debug(message, args):
    if LOGLEVEL >= DEBUG:
        print(message.format(args))
```

惰性求值在更复杂的场景中特别有用，例如并发计算、自动微分和计算图优化。为了有效地实现惰性求值，我们可以遵循以下指南：

1.  识别系统中需要惰性求值的语句。
2.  确定这些语句所需的函数调用，并将它们转换为惰性函数。惰性函数返回一个惰性对象，也称为*Promise*。
3.  Promise可以传递给其他惰性函数，形成一个promise链。重要的是要认识到，Promise不能直接在标准（急切）函数中使用。在将promise传递给标准函数之前，必须显式计算其值。
4.  计算一个promise将触发所有后续promise的计算。

让我们以`schmidt_orth`函数为例，看看如何在程序中实现惰性求值。在下面的实现中，我们使用`defer`函数生成一个promise对象，它本质上是一个Python函数。

```python
import numpy as np

def defer(func, *args):
    promise = lambda: func(*[force_eval(x) for x in args])
    return promise

def force_eval(x):
    if callable(x):
        x = x()
    return x

def dot(a, b):
    return defer(np.dot, a, b)

def subtract(a, b):
    return defer(np.subtract, a, b)

def multiply(a, b):
    return defer(np.multiply, a, b)

def divide(a, b):
    return defer(np.divide, a, b)

def power(a, b):
    return defer(np.power, a, b)

def array(a):
    return defer(lambda: np.array([x() for x in a]))

def schmidt_orth_lazy(s):
    n = s.shape[0]
    cs = []
    guess = np.eye(n)
    for j in range(n):
        fac = s[j,j]
        vec = guess[j]
        for k in range(j):
            dot_kj = dot(cs[k], s[j])
            vec = subtract(vec, multiply(dot_kj, cs[k]))
            fac = subtract(fac, multiply(dot_kj, dot_kj))
        cs = cs + [divide(vec, power(fac, .5))]
    return defer(np.transpose, array(cs))

if __name__ == '__main__':
    s = np.eye(3)
    cs = schmidt_orth_lazy(s)
    print(cs())
```

现在，让我们更新实现，以展示惰性求值如何帮助避免不必要的计算。这里，我们将`defer`函数替换为`Promise`类。这种修改增强了惰性对象的面向对象特性，使其在未来开发中更容易扩展。在`Promise`类中，我们加入了一个计数器来监控已执行的操作。

```python
class Promise:
    count = 0

    def __init__(self, func, *args):
        self._func = func
        self._args = args

    def __repr__(self):
        return f'Deferred {self._func}'

    def __call__(self):
        return self.compute()

    def compute(self):
        Promise.count += 1
        args = [force_eval(x) for x in self._args]
        return self._func(*args)

def force_eval(x):
    if isinstance(x, Promise):
        x = x.compute()
    return x

def array(a):
    def build_array(a):
        if isinstance(a, Promise):
            return np.array(a.compute())
        if not isinstance(a, (tuple, list)):
            return np.array(a)
        # 嵌套列表应在完整实现中考虑。
        # 为简单起见，我们只考虑普通列表。
        return np.array([force_eval(x) for x in a])
    return Promise(build_array, a)

def schmidt_orth_lazy(s, idx=slice(None)):
    n = s.shape[0]
    cs = []
    guess = np.eye(n)
    for j in range(n):
        fac = s[j,j]
        vec = guess[j]
        for k in range(j):
            dot_kj = dot(cs[k], s[j])
            vec = subtract(vec, multiply(dot_kj, cs[k]))
            fac = subtract(fac, multiply(dot_kj, dot_kj))
        cs = cs + [divide(vec, power(fac, .5))]
    return Promise(np.transpose, array(cs[idx]))

if __name__ == '__main__':
    s = np.eye(3)
    cs = schmidt_orth_lazy(s)
    cs()
    print(Promise.count) # 113
    Promise.count = 0
    cs = schmidt_orth_lazy(s, idx=-1)
    cs()
    print(Promise.count) # 94
```

在测试中，我们观察到，仅计算最后一个正交基所需的操作更少，为94次，而计算所有正交基后再选择最后一个则总共需要113次。操作次数的差异表明，惰性求值“智能地”避免了15%的不必要计算，即使我们不知道具体跳过了哪些计算。对于这个特定问题，需要注意的是，如果对`Promise.compute`方法使用记忆化技术，两种情况下的操作次数实际上是相同的。为了展示惰性求值的效果，我们没有使用记忆化技术来优化操作次数。

在`Promise`类中，可以实现更多功能，例如并发计算、自动微分、干运行方法、健全性检查、调用图可视化以及用于分配计算的动态调度器等等。这些功能常见于PyTorch、JAX、Dask和Joblib等工具中。这些工具的基础是使用`Promise`对象的惰性求值技术。

作为示例，我们引入`parallel_compute`方法来展示并发计算的能力。

```python
import time
from concurrent.futures import ThreadPoolExecutor, Future
import numpy as np
import networkx as nx

concurrent_executor = ThreadPoolExecutor(max_workers=4)

class Promise:
    _edges = []

    def __init__(self, func, *args):
        self._func = func
        self._args = args
        self._future = None
        Promise._edges.extend(
            # 有向边，表示self依赖于x
            [(x, self) for x in args if isinstance(x, Promise)])

    def __repr__(self):
        return f'Deferred {self._func}'
```

### 9.8 使用惰性求值进行优化

```python
def compute(self):
    return self._func(*[force_eval(x) for x in self._args])

def __call__(self):
    return self.compute()

# 许多功能可以在惰性求值模式下实现，例如自动微分、调用图可视化等

def submit(self):
    def task():
        time.sleep(0.1)
        # 依赖任务将被 force_eval() 函数中的 .result() 方法阻塞。
        return self._func(*[force_eval(x) for x in self._args])
    self._future = concurrent_executor.submit(task)
    return self._future

def result(self):
    if self._future is None:
        return self.compute()
    else:
        return self._future.result()

def parallel_compute(self):
    # 基于有向边构建依赖树。
    tree = nx.DiGraph(Promise._edges)
    Promise._edges.clear()
    # topological_sort 生成一个遍历依赖树的迭代器。
    # 叶子节点首先被求值。
    futures = [task.submit() for task in nx.topological_sort(tree)]
    print(f'{len(futures)} tasks to execute')
    # self 是依赖树中的最后一个任务（根节点）。
    return futures[-1].result()

def force_eval(x):
    if isinstance(x, Promise):
        return x.result()
    return x

if __name__ == '__main__':
    s = np.eye(3)
    cs = schmidt_orth_lazy(s)
    t0 = time.perf_counter()
    print(cs.parallel_compute())
    t1 = time.perf_counter()
    print(t1 - t0)
```

为了说明并发执行的效果，我们在每个计算任务中插入了 `time.sleep(0.1)`。在这种情况下，我们总共有 23 个任务。顺序执行这些任务大约需要 2.3 秒。然而，通过使用惰性求值和 4 个工作线程的并行计算，执行时间减少到仅 0.6 秒。显然，操作是并发执行的。

惰性求值生成一个计算图，它充当任务的依赖树（图 9.8）。`parallel_compute` 方法本质上是一个作业调度器：它遍历计算图，然后启动任务。依赖树表示为一个有向图，其中在 `Promise._edges` 属性中维护有向边。我们使用 `networkx` 提供的 `topological_sort` 函数来遍历有向图的所有节点。这个过程从依赖性最强的节点开始，向根节点移动。

`parallel_compute` 方法利用 `ThreadPoolExecutor`（更多细节见第 10 章）来启动任务。计算结果由一个 `Future` 对象表示。当通过其 `.result()` 方法对 `Future` 对象进行求值时，计算会暂停，直到所有依赖任务完成。除了本例中展示的 `ThreadPoolExecutor`，还可以使用其他执行器来启动实际计算，例如 Celery workers（第 7 章）、ECS workers（第 7 章）或 SLURM 作业运行器等。如果 GPU 或其他专用硬件可用，可以修改作业调度器以将作业分配到这些设备上。这使得异构计算以简单的方式得以实现。

### 总结

本章涵盖了 Python 程序优化的各种技术和方法，包括分析技术、性能分析、Python 代码优化策略、Python 编译技术、I/O 优化、预计算和惰性求值。

在本章中，我们比较了常见 Python 操作及其在 C/C++ 中对应操作的成本估算。成本估算揭示了用 C/C++ 重写 Python 程序可能带来的潜在改进。Python 执行字节码，通常比 C++ 中的相应操作慢约 10 倍。对于算术计算，C++ 程序可能比 Python 算术计算代码快 100 倍。然而，当 Python 程序中的开销来自操作系统的内核空间（例如内存管理）时，C/C++ 程序并没有显著的性能优势。

![由惰性求值为函数 `schmidt_orth_lazy` 生成的任务树。](img/74e895dd743e9154cc4757af34beb267_399_0.png)

**图 9.8**
由惰性求值为函数 `schmidt_orth_lazy` 生成的任务树。

## 392 第 9 章 程序性能优化

某些 Python 编码实践，例如高效迭代、列表和字典推导式以及张量操作的使用，可以提高效率。在考虑编译 Python 代码或用 C/C++ 重写之前，应实施这些优化。优化的下一步是 Python 编译技术，它减少了与 Python 字节码动态解释相关的开销。Python 程序可以使用 Numba、Cython 和 Pythran 等工具进行编译。为了达到最佳效率，这些编译技术也需要某些编码调整。在这一步中，核心原则是消除 Pythonic 代码并减少数据结构和数据类型中的不确定性。此外，为了实现高效的数值计算，需要微调循环结构、数组索引和数组视图，以在 Python 编译中启用 SIMD 向量化。Numba 的 JIT（即时）编译通常为常规 Python 代码提供效率改进，但它在利用 SIMD 向量化方面更为保守。Cython 和 Pythran 更擅长编译利用 SIMD 向量化的数值计算代码。如果优化涉及对内存管理的精确控制、与编译器的交互以及特定于硬件的优化，仍然需要直接为这些操作编写 C/C++ 代码。

识别热点和分析瓶颈是程序优化的主要挑战。本章介绍了几种分析器来识别程序中的热点。常用的 Python 分析器包括 cProfile 和 line-profiler。它们可能会略微降低 Python 程序的执行速度并影响分析的准确性。py-spy 分析器将这些影响降至最低，因为它基于事件样本分析 Python 程序。要分析 Python 程序的 C/C++ 扩展，通常使用 py-spy 和 perf 分析器。

程序瓶颈根据其特性，通常可分为计算密集型、I/O 密集型和内存密集型。我们演示了如何通过分析来识别这些瓶颈。不同类型的瓶颈需要不同的优化策略。为了提高程序的 I/O 性能，优化策略包括重新设计存储布局、减少数据传输以及使用异步计算来重叠计算和 I/O 操作。对于计算密集型和内存密集型应用，优化的重点应放在数据局部性、缓存利用率和缓存一致性上。

预计算和惰性求值也是优化程序的有用方法。虽然它们不能加速单个 Python 语句的执行，但这些技术可以帮助程序消除不必要的计算，从而减少计算负载。

没有技术能神奇地产生最佳性能。在优化程序时，必须识别瓶颈的来源并应用适当的技术来解决特定的性能问题。优化 Python 程序通常需要 C/C++ 编程知识和对操作系统的理解。强烈建议获得 C/C++ 编程和操作系统原理的基本理解。

### 参考文献

- [1] M. Shannon, 加速 CPython 的实施计划, https://github.com/markshannon/faster-cpython/blob/master/plan.md, 2024.
- [2] M. Ankerl, 综合 C++ 哈希表基准测试 2022, https://martin.ankerl.com/2022/08/27/hashmap-bench-01/, 2022年8月.
- [3] R.E. Bryant, D.R. O’Hallaron, 计算机系统：程序员的视角, 第2版, Addison-Wesley Publishing Company, 美国, 2010.
- [4] U. Drepper, 每个程序员都应该了解的内存知识, https://people.freebsd.org/~lstewart/articles/cpumemory.pdf, 2007年11月.
- [5] Wikipedia Contributors, 指令流水线, https://en.wikipedia.org/wiki/Instruction_pipelining, 2024.
- [6] Intel Corporation, Intel 64 和 IA-32 架构软件开发人员手册, https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html, 2024.
- [7] A. Asadchev, E.F. Valeev, 在现代加速器上高性能评估高角动量4中心高斯积分, The Journal of Physical Chemistry A 127 (51) (2023) 10889–10895, https://doi.org/10.1021/acs.jpca.3c04574, PMID: 38090753.
- [8] Wikipedia Contributors, 指令级并行, https://en.wikipedia.org/wiki/Instruction-level_parallelism, 2024.
- [9] T. Downs, 收集关于 Intel AVX-512 转换的信息, https://travisdowns.github.io/blog/2020/01/17/avxfreq1.html, 2020.
- [10] B. Fred, py-spy: Python 程序的采样分析器, https://github.com/benfred/py-spy, 2024.
- [11] B. Gregg, perf 示例, https://www.brendangregg.com/perf.html, 2024.
- [12] B. Gregg, 火焰图, https://www.brendangregg.com/flamegraphs.html, 2024.
- [13] S.K. Lam, A. Pitrou, S. Seibert, Numba: 一个基于 LLVM 的 Python JIT 编译器, in: Proceedings of the Second Workshop on the LLVM Compiler Infrastructure in HPC, LLVM ’15, Association for Computing Machinery, New York, NY, USA, 2015, pp. 1–6, https://doi.org/10.1145/2833157.2833162.
- [14] J. Bradbury, R. Frostig, P. Hawkins, M.J. Johnson, C. Leary, D. Maclaurin, G. Necula, A. Paszke, J. VanderPlas, S. Wanderman-Milne, Q. Zhang, JAX: Python+NumPy 程序的可组合变换, http://github.com/google/jax, 2018.
- [15] S. Behnel, R. Bradshaw, C. Citro, L. Dalcin, D.S. Seljebotn, K. Smith, Cython: 两全其美, Computing in Science & Engineering 13 (2) (2011) 31–39, https://doi.org/10.1109/MCSE.2010.118.
- [16] S. Guelton, P. Brunet, M. Amini, A. Merlini, X. Corbillon, A. Raynaud, Pythran: 实现科学 Python 程序的静态优化, Computational Science and Discovery 8 (1) (2015) 014001, https://doi.org/10.1088/1749-4680/8/1/014001.
- [17] K. Hayen, Nuitka Contributors, Nuitka Python 编译器, https://nuitka.net/, 2024.
- [18] M. Dufour, the Shed Skin contributors, Shed skin 文档, https://shedskin.readthedocs.io/en/latest/documentation.html, 2024.
- [19] A. Shajii, G. Ramirez, H. Smaojlović, J. Ray, B. Berger, S. Amarasinghe, I. Numanagić, Codon: 一个用于高性能 Pythonic 应用和 DSL 的编译器, in: Proceedings of the 32nd ACM SIGPLAN International Conference on Compiler Construction, CC 23, Association for Computing Machinery, New York, NY, USA, 2023, pp. 191–202, https://doi.org/10.1145/3578360.3580275.
- [20] Numba Developers, Numba 架构, https://numba.readthedocs.io/en/stable/developer/architecture.html, 2024.

## 394 第9章 程序性能优化

[21] Continuum Analytics, llvmlite：用于编写JIT编译器的轻量级LLVM-Python绑定，https://llvmlite.readthedocs.io/en/latest/index.html，2024年。
[22] Numba开发者，Numba性能提示，https://numba.pydata.org/numba-doc/dev/user/performance-tips.html，2024年。
[23] Numba开发者，Numba开发者手册 - 关于内联的说明，https://numba.readthedocs.io/en/stable/developer/inlining.html，2024年。
[24] Numba开发者，扩展Numba - 为numpy函数实现@overload，https://numba.readthedocs.io/en/stable/extending/overloading-guide.html#implementing-overload-for-numpy-functions，2024年。
[25] Numba开发者，Numba用户手册 - 提前编译代码，https://numba.readthedocs.io/en/stable/user/pycc.html，2024年。
[26] Numba开发者，Numba常见问题：为什么我的循环没有被向量化？，https://numba.readthedocs.io/en/latest/user/faq.html#why-has-my-loop-not-vectorized，2024年。
[27] S. Behnel, R. Bradshaw, D.S. Seljebotn, G. Ewing, W. Stein, G. Gellner，Cython文档 - 类型化内存视图，https://cython.readthedocs.io/en/latest/src/userguide/memoryviews.html?specifying-more-general-memory-layouts=，2024年。
[28] S. Behnel, R. Bradshaw, D.S. Seljebotn, G. Ewing, W. Stein, G. Gellner等，Cython文档 - 编译器指令，https://cython.readthedocs.io/en/latest/src/userguide/source_files_and_compilation.html#compiler-directives，2024年。
[29] S. Behnel, R. Bradshaw, D.S. Seljebotn, G. Ewing, W. Stein, G. Gellner，Cython文档 - 使用多线程，https://cython.readthedocs.io/en/latest/src/userguide/numpy_tutorial.html#using-multiple-threads，2024年。
[30] P. Brunet, S. Guelton，Pythran文档 - 支持的模块和函数，https://pythran.readthedocs.io/en/latest/SUPPORT.html，2024年。
[31] S. Behnel, R. Bradshaw, D.S. Seljebotn, G. Ewing, W. Stein, G. Gellner等，Cython文档 - pythran作为numpy后端，https://cython.readthedocs.io/en/latest/src/userguide/numpy_pythran.html，2024年。
[32] GNU编译器集合团队，GCC文档 - 声明函数属性，https://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html，2024年。
[33] 英特尔公司，英特尔内部函数指南，https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html，2024年。
[34] S. Byrne，小心fast-math，https://simonbyrne.github.io/notes/fastmath/，2015年。
[35] Numba开发者，Numba参考手册 - 编译选项，https://numba.pydata.org/numba-doc/dev/reference/envvars.html#compilation-options，2024年。
[36] HDF集团，HDF5过滤器插件，https://support.hdfgroup.org/documentation/hdf5/latest/_h5_p_l_u_g.html，2024年。
[37] 欧洲同步辐射装置，hdf5plugin，http://www.silx.org/doc/hdf5plugin/latest/index.html，2024年。
[38] PyTables维护者，Pytables用户指南 - 优化提示，https://www.pytables.org/usersguide/optimization.html，2024年。
[39] T. Kemp，cachetools，https://github.com/tkem/cachetools，2024年。
[40] M. Kerrisk，limits.conf(5) — Linux手册页，https://www.man7.org/linux/man-pages/man5/limits.conf.5.html，2024年。
[41] Python软件基金会，Python标准库 - 并发执行，https://docs.python.org/3/library/concurrency.html，2024年。
[42] J. Denero，Python中的SICP，https://wizardforce1.gitbooks.io/sicp-in-python/content/，2024年。

## 第10章 并行计算

为什么我们需要在Python程序中进行并行计算？答案很直接：为了提高程序性能。虽然可以通过使用更快的硬件、优化的库或更高效的Python解释器来提升性能，但并行执行仍然是一种有吸引力且有效的方法。

然而，并行编程与串行编程有根本性的不同。它带来了一些独特的挑战：

- *正确性*。与串行程序不同，并行程序由于并行计算的非确定性特性，可能产生更多错误或完全不同的结果。可复现性问题在调试并行程序时可能导致重大困难。此外，并行程序中的竞态条件偶尔会导致不正确的结果，这可能不容易被检测到。
- *复杂性*。并行编程引入了新的计算模型和抽象，这反过来又带来了新的技术挑战，如竞态条件、死锁和通信问题。与串行程序相比，并行程序的代码在理解和维护上要复杂得多。
- *效率*。并行程序的效率受到多种因素的影响，包括硬件架构、计算模型、软件和操作系统。在某些情况下，盲目增加并行资源实际上会降低并行程序的效率。硬件、操作系统和其他底层组件对于开发高效的并行程序来说并非透明。

有各种技术和工具可用于在Python程序中实现并行化，包括：

- 指令级并行（SIMD向量化）用于细粒度并行处理。
- OpenMP，提供自动线程并行化。
- `threading`模块用于管理并发线程。
- `multiprocessing`模块用于跨进程的并行。
- 消息传递接口（MPI）用于跨处理器和计算机节点的并行。
- 协程和异步模块，如`asyncio`，用于并发执行。
- 分布式计算框架，如`dask`、`Celery`和`Ray`。
- GPU加速工具，如`pyCUDA`、`cupy`、`pytorch`等。

SIMD向量化、GPU加速和分布式计算分别在第9章、第11章和第7章中介绍。我们将在本章讨论其余的技术主题。本章将解决以下关键问题，这些问题对于掌握任何并行计算技术都至关重要：

- 如何启动多个并发工作者或任务？
- 如何实现工作者的高占用率？
- 如何在工作者或任务之间交换信息？
- 如何管理计算任务的状态和结果？

### 10.1 多线程

线程级并行允许多个线程并发执行并访问相同的内存空间。这使得不同的线程可以通过共享内存空间方便地交换信息。在Python中，可以使用`threading`模块和`concurrent.futures.ThreadPoolExecutor`类来实现线程级并行。

#### 10.1.1 `threading`模块

`threading`模块的核心功能是`threading.Thread`类，它负责创建一个新线程。通过调用`Thread`实例的`.start()`方法，我们可以启动该线程。为了确保同步，我们可以使用`.join()`方法，它将暂停主线程，直到创建的线程完成其执行。

让我们以计算库仑矩阵的并行化为例。这是量子化学中一个常见的计算任务，我们将在第13章中介绍更多理论背景。本质上，这个问题是一个四索引张量`eri`（电子排斥积分的缩写）和一个方阵`dm`（代表密度矩阵）之间的张量收缩。通过使用`einsum`函数，我们可以将库仑矩阵的计算程序简化为以下`get_j`函数。

```python
def get_j(eri, dm):
    return np.einsum('ijkl,ji->kl', eri, dm)
```

在实际应用中，`eri`张量通常太大，无法一次性计算并存储在内存中。相反，其元素通常是动态计算的。为了演示并行计算技术，我们将省略`eri`张量计算的细节，并使用一个占位符`compute_eri`函数来模拟`eri`张量子块的实时计算。以下是`get_j`函数的一个潜在并行实现，它使用多线程来分配`eri`张量第三个索引的工作负载：```python
def compute_eri(k, n):
    # 模拟ERI的计算
    np.random.seed(k)
    return np.random.rand(n,n,n)

output = np.zeros((n,n))
def get_j_task(k, dm):
    output[k] += np.einsum('jil,ij->l', compute_eri(k, n), dm)

threads = [threading.Thread(target=get_j_task, args=(k, dm))
           for k in range(n)]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

`threading` 模块提供了多线程的基础组件。用户需要处理线程管理、数据交换和错误管理。让我们考虑一些关于多线程并行性的技术问题。

## 如何管理线程间的数据共享？

虽然在线程间共享数据并不困难，但在访问共享内容时有两个主要问题：

- *竞态条件*，即多个线程写入同一内存地址。
- *写前读问题*，当一个线程在另一个线程完成写入之前读取了共享变量的不完整值时发生。

为了解决这些问题，`threading` 模块提供了锁、信号量、事件和条件变量等工具。这些工具有助于控制程序流程，并在多线程并行程序中保护共享内容。我们将在第10.2节讨论这些工具。

## 如何监控在子线程上运行的任务？

`threading.Thread` 类本身不足以监控在子线程上执行的任务状态。它不提供管理子线程上运行任务的输出或异常的机制。如果子线程发生错误，主线程无法处理该错误。

## 如何确保线程效率？

有几个因素会影响多线程函数的效率：

- *全局解释器锁（GIL）*。GIL是多线程并行性能的主要限制。Python解释器在执行字节码时获取GIL。它只在某些情况下释放，例如执行I/O操作或调用外部C库时。因此，多线程无法促进字节码的并行处理，甚至在某些情况下可能降低性能。然而，对于进行数值计算的程序，情况则不同。尽管GIL可能影响字节码执行，但多线程通常能带来显著的加速。这是因为许多数值函数，特别是来自NumPy和其他张量库的函数，是用C和C++等编译语言实现的。这些函数可以在没有Python解释器参与的情况下运行，并且在执行期间会释放GIL。
- *线程数量*。多线程的一个限制是上下文切换的开销，这会减少可用于计算的有效CPU资源。当线程数量远超过CPU核心数量时，上下文切换的成本可能会拖慢程序。
- *缓存一致性*。缓存一致性可能成为多线程程序的瓶颈。让我们考虑以下版本的 `get_j_task` 函数：

```python
output = np.zeros((n, n))
def get_j_task(l, dm, output):
    output[:, l] += np.einsum('jik,ij->k', eri[:,:,:,l], dm)
```

在对这个任务进行多线程并行化时，每个线程需要更新全局变量 `output` 矩阵的一列。`output` 矩阵以行优先顺序存储。访问列会破坏顺序内存操作。相邻的内存地址可能被不同的CPU核心访问，导致CPU缓存中的 *伪共享* [1]。这种情况迫使硬件频繁地锁定和同步缓存行，从而显著降低内存访问效率。有关这些技术问题的更多细节，读者可以参考《每个程序员都应该了解的内存》[2]一书。

显然，`threading.Thread` 类有几个缺点。它缺乏一种简洁的方式来监控任务的运行状态、错误和执行结果。此外，它无法管理和重用线程资源。在实践中，`threading.Thread` 类很少单独用于多线程并行化。它主要作为多线程并行化的基础组件。其他基于 `threading` 模块构建的多线程工具可以创建更强大的并行执行框架。一个这样的例子是 `concurrent.futures` 模块提供的 `ThreadPoolExecutor`。它在功能上比 `threading.Thread` 有显著改进，并且经常用于并行计算。

#### 10.1.2 ThreadPoolExecutor

`ThreadPoolExecutor` 类提供了一个 `.submit()` 方法来分派任务，并返回一个表示未完成结果的 `Future` 对象。要获取结果，我们可以使用 `Future` 对象的 `.result()` 方法。重要的是要为每个Future对象显式调用 `.result()` 方法以确保任务执行，即使我们不需要任务的输出。与串行程序中错误总是显示不同，ThreadPoolExecutor不会自动引发子线程的错误。没有错误消息并不一定意味着子线程没有发生错误。

为了说明如何使用ThreadPoolExecutor，让我们再次以get_j函数为例。下面的示例代码对eri张量的第一个索引进行并行化。并行任务产生的部分收缩结果然后由np.sum函数聚合。

```python
def get_j_task(i, dm):
    n = dm.shape[0]
    return np.einsum('jkl,j->kl', compute_eri(i, n), dm[:,i])

with concurrent.futures.ThreadPoolExecutor(max_workers=8) as scheduler:
    fs = [scheduler.submit(get_j_task, i, dm) for i in range(n)]
    output = np.sum([f.result() for f in fs])
```

退出ThreadPoolExecutor的with上下文时，主线程将被阻塞，直到所有工作线程完成任务且调度器关闭。如果我们打算在主线程中异步执行某些代码，同时让ThreadPoolExecutor在后台执行一些操作，那么异步部分必须放在with上下文块内。这确保了异步代码不会被ThreadPoolExecutor.__exit__方法阻塞。

虽然ThreadPoolExecutor比Thread类提供了更多功能，但它是否解决了与threading.Thread相关的所有问题？使用ThreadPoolExecutor相比threading.Thread有什么优势？

- 线程的GIL限制并未被ThreadPoolExecutor解决。
- 更好地管理线程资源。顾名思义，ThreadPoolExecutor通过线程池管理线程。每个线程充当一个可重用的工作线程，这减少了线程创建和上下文切换的开销。默认情况下，最大工作线程数限制为32。
- 通过Future对象增强任务管理。使用Future.result()方法，我们可以检索任务的结果并捕获执行期间发生的任何错误或异常。此外，Future对象允许我们跟踪任务的状态，可以是PENDING、RUNNING、CANCELLED或FINISHED。如果需要，我们可以调用Future.cancel()方法来取消任务。
- 任务调度。ThreadPoolExecutor提供了作为任务调度器的基本功能。它使用先进先出（FIFO）队列管理和执行任务，该队列在单生产者多消费者执行模式下运行。消费者（或工作线程）的数量由初始化执行器时的max_workers参数决定。一旦任务完成，消费者立即处理队列中的下一个任务，直到所有任务完成。通过生产者-消费者模式实现动态负载平衡。这
```

### 10.2 锁与线程同步

在我们之前使用 `ThreadPoolExecutor` 的 `get_j` 示例中，我们创建了大量 `Future` 对象来存储中间矩阵。如果这些中间结果没有被立即消耗，可能会导致大量的内存消耗。为了避免存储中间矩阵，应在它们生成后立即被消耗。然而，当多个线程同时访问同一内存位置时，存在竞态条件的风险。为了解决竞态条件，互斥锁（互斥锁）是保护共享变量最常见的选项，在本例中即 `output` 矩阵。

```python
mutex = threading.Lock()
output = np.zeros((n,n))
def get_j_task(i, dm):
    j_priv = np.einsum('jkl,j->kl', eri[i], dm[:,i])
    with mutex:
        output += j_priv

with concurrent.futures.ThreadPoolExecutor(max_workers=8) as scheduler:
    mapped = scheduler.map(get_j_task, range(n), itertools.repeat(dm, n))
```

我们将 `output` 矩阵的就地更新操作放在 `with mutex` 上下文中。互斥锁的 `with` 语句会在进入临界区之前自动触发 `lock.acquire()` 操作，并在完成时触发 `lock.release()` 操作。互斥锁保证了共享的 `output` 矩阵在任何特定时刻都只被一个线程修改。

#### 10.2.1 互斥锁

互斥锁是保护共享变量免受竞态条件影响的有效解决方案。互斥锁可以处于以下两种状态之一：

- *已持有*，表示一个线程正在访问临界区。当一个线程调用 `lock.acquire()` 时，锁被设置为 *已持有*。此操作会阻塞任何其他尝试获取锁的线程。
- *未持有*，表示临界区当前未被占用。当一个线程调用 `lock.release()` 时，锁被设置为 *未持有*。此操作允许一个等待的线程获取锁并进入临界区。

在多个线程试图进入临界区的场景中，每个线程都调用 `lock.acquire()` 来请求互斥锁的控制权。在任何给定时间，只有一个线程可以持有互斥锁并执行临界区内的代码。

是否所有对共享变量的操作都需要使用互斥锁来防止竞态条件？答案是否定的。并非所有对共享变量的操作都容易受到竞态条件的影响。例如，原子操作，即可以在单一步骤中完成且不可能被中断的操作，不需要互斥锁。在 Python 文档 [3] 中，我们可以找到几个 Python 中的原子操作。它们大多是内置数据类型（如整数、列表和字典）的操作。然而，一些看似原子的操作，如 `i = i + 1`，实际上并非如此。当有疑问时，使用互斥锁总是更安全。

在 C/C++ 程序中，操作互斥锁通常被认为是一项繁重的操作，因为涉及系统调用以及在获取或释放锁时可能需要的线程上下文切换。正如我们在第 9 章中讨论的，上下文切换是操作系统的一个基本特性，开销很高。这种开销有时可能高于 Python 解释器执行数百条字节码指令的成本。这就引出了一个问题：在 Python 中是否有必要尽量减少互斥锁的使用以减少系统调用的开销？

简短的回答是：不必要。实际上，Python 中的 GIL 防止了频繁的线程上下文切换。GIL 会定期释放以允许线程切换，通常是每 5 毫秒一次。即使频繁获取或释放互斥锁，通常也是由同一个线程执行的。此操作仅涉及几条 CPU 指令，并且在大多数情况下不会触发系统调用。其成本通常类似于执行一条或几条常规的 Python 字节码指令。因此，在 Python 中使用互斥锁对整体性能的影响很小。这是 Python 与 C/C++ 程序在使用互斥锁方面的一个显著区别。

#### 10.2.2 事件与条件变量

除了互斥锁，Python 的 `threading` 模块还提供了各种协调和同步线程的机制。这些机制扩展了互斥锁的基本功能，并支持线程之间更复杂的同步模式。

- *信号量*：信号量限制对共享资源的并发访问数量。它允许一定数量的线程同时持有信号量，并阻塞任何额外的线程，直到信号量被释放。
- *屏障*：屏障会阻塞一组线程，直到它们全部到达屏障点。

## 404 第10章 并行计算

+   - *事件*：事件是一种同步原语，允许一个线程通知其他线程某个特定条件已满足。
- *条件变量*：条件变量允许线程在继续执行前等待某个条件被满足。

事件和条件变量是特别有用的技术。让我们探讨一些应用事件和条件变量的典型场景。

*读后同步*是多线程程序中的一个常见场景，其中一个线程需要访问由其他线程产生的某些共享资源。在这种情况下，我们需要阻塞读取线程，直到它从写入线程收到信号，表明所需条件已满足。事件和条件变量可以使线程等待条件被满足，或将条件信号通知给其他等待线程。

使用事件和条件变量的另一个场景涉及数据处理线程和数据预取线程的协调。在这个场景中，计算线程需要等待I/O线程将数据完全读入缓冲区，然后才能对其进行操作。下面的代码片段是这个并行计算场景的原型。

```python
ready_for_read = threading.Event()
ready_for_read.clear()  # 标记初始状态：不安全读取
ready_for_write = threading.Event()
ready_for_write.set()  # 标记初始状态：可以写入

def computation_task(buffer):
    while True:
        ready_for_read.wait()
        # 操作缓冲区中数据的代码
        ...
        ready_for_read.clear()
        # 通知I/O线程缓冲区中的数据已被消耗，
        # 缓冲区可以重用
        ready_for_write.set()
        # 不需要访问缓冲区的其他代码
        ...

def prefetch(buffer):
    while True:
        ready_for_write.wait()
        # 读取数据的代码
        ...
        ready_for_write.clear()
        ready_for_read.set()
```

为了管理这种同步，我们可以使用事件`ready_for_read`来指示数据是否已完全加载到缓冲区中。事件的状态可以使用`ready_for_read.is_set()`函数检查，并使用`ready_for_read.clear()`函数清除。如果事件被清除，`buf_ready.wait()`调用将阻塞调用线程，阻止其继续执行，直到I/O线程调用`ready_for_read.set()`重置事件。此外，I/O线程需要等待缓冲区被释放以供重用。为此，我们利用另一个事件`ready_for_write`来指示数据已被计算线程完全处理，缓冲区可供写入。

这个场景也可以使用条件变量来处理。条件变量提供三个操作来管理和更新其状态：

+   - `.wait()`方法表示线程应“等待直到条件满足”。
- `.notify()`方法在条件满足时唤醒一个被阻塞的线程。
- `.notifyall()`方法在条件满足时唤醒与该条件变量关联的所有被阻塞的线程。

与`Event`对象类似，我们需要条件变量`ready_for_read`和`ready_for_write`来表示缓冲区的状态。除了这两个条件变量外，还需要引入一个标志`buf_empty`来明确指示缓冲区是否为空。程序的原型如下所示。

```python
mutex = threading.Lock()
ready_for_read = threading.Condition(mutex)
ready_for_write = threading.Condition(mutex)
buf_empty = True

def computation_task(buffer):
    global buf_empty
    while True:
        with mutex:
            if buf_empty:
                ready_for_read.wait()
            # 操作缓冲区中数据的代码
            ...
            buf_empty = True
            ready_for_write.notify()
        # 不需要访问缓冲区的其他代码
        ...

def prefetch(buffer):
    global buf_empty
    while True:
        with mutex:
            if not buf_empty:
                ready_for_write.wait()
            # 将数据读入缓冲区的代码
            ...
            buf_empty = False
            ready_for_read.notify()
```

为什么我们需要`buf_empty`标志来明确控制是否调用`ready_for_write.wait()`？如果没有这个标志，程序会遇到什么问题？我们将这些问题留给读者去探索。

在Python实现中，条件变量与一个互斥锁绑定。线程在操作条件变量之前必须获取关联的互斥锁。这可以显式完成，也可以使用条件变量的上下文管理器来完成。当线程执行`ready_for_read.wait()`语句时，关联的互斥锁会被释放，即使该线程仍然被阻塞（由条件变量内的另一个锁阻塞）。这种设置允许其他线程进入临界区并修改共享资源。一旦条件满足，等待线程将在继续执行后续代码之前重新获取互斥锁。

在上面的例子中，事件和条件变量似乎具有相似的功能，并且可以互换使用。这可能会引出一个问题：我们应该在什么时候使用条件变量，在什么时候使用事件？

如果并发程序涉及单个生产者和单个消费者，例如上面例子中的I/O线程和计算线程，我们只需要确保生产者或消费者线程等待来自另一方的信号。在这种场景下，事件和条件变量都足以提供必要的功能。你可以使用你最熟悉的任何一种技术。

然而，当线程之间的依赖关系变得更加复杂时，例如在具有多个消费者或多个生产者的程序中，条件变量通常是更好的选择，因为它提供了对线程更精确的控制。例如，Python标准库`queue`中的`Queue`类就支持多个生产者和多个消费者。`Queue`类的核心功能利用了条件变量，如下所示。

```python
from collections import deque
class Queue:
    def __init__(self, max_size):
        self._queue = deque([])
        self.max_size = max_size
        self.mutex = threading.Lock()
        self.not_full = threading.Condition(self.mutex)
        self.not_empty = threading.Condition(self.mutex)

    def put(self, item):
        with self.mutex:
            while len(self._queue) >= self.max_size:
                self.not_full.wait()

            self._queue.append(item)
            self.not_empty.notify()

    def get(self):
        with self.mutex:
            while len(self._queue) == 0:
                self.not_empty.wait()

            item = self._queue.popleft()
            self.not_full.notify()
            return item
```

一个Queue实例将其任务存储在`_queue`属性中。生产者可以通过`put`方法添加任务，而消费者使用`get`方法检索任务进行处理。条件变量`not_empty`和`not_full`可以阻塞生产者和消费者的线程，以维护`_queue`的大小。

### 10.3 生产者-消费者模型

虽然在并行程序中引入互斥锁可以解决竞态条件，但它不可避免地使程序更加复杂，并增加了死锁的风险。死锁是指两个或多个任务各自等待对方释放资源的情况。如何在不引入互斥锁的情况下规避竞态条件问题？生产者-消费者模型与队列结合使用，为这个问题提供了一个优雅的解决方案。

以第10.2节中的`get_j`函数为例。我们可以在此场景中采用生产者-消费者模型。一些函数可以充当生产者，它们只生成中间结果并将其推送到队列中。一个专用函数充当消费者，它只与队列交互以处理这些中间结果。队列是一个重要的中间缓冲区，它解耦了生产者和消费者，并将生产者彼此隔离。这种设置允许生产者以其全速运行，而不会被互斥锁阻塞。共享资源（在此例中是矩阵`output`）仅由单个消费者访问。这种方法有效地消除了竞态条件和对互斥锁的需求。通过利用我们在上一节中开发的Queue类，我们可以基于生产者-消费者模型创建`get_j`程序。

from concurrent.futures import ThreadPoolExecutor
import numpy as np

def compute_eri(i, n):
    # 模拟计算ERI的函数
    np.random.seed(i)
    return np.random.rand(n,n,n)

def get_j_task(i, dm, q):
    '''生产者'''
    n = dm.shape[0]
    jmat = np.einsum('jkl,j->kl', compute_eri(i,n), dm[:,i])
    q.put(jmat)

def reduce(n, q):
    '''消费者'''
    output = np.zeros((n,n))
    for i in range(n):
        output += q.get()
    return output

n = 200
dm = np.identity(n)
q = Queue(max_size=8)
with ThreadPoolExecutor(max_workers=16) as scheduler:
    fut = scheduler.submit(consumer, n, q)
    for _ in scheduler.map(get_j_task, range(n), [dm]*n, [q]*n):
        pass
print(fut.result().sum())

需要注意的是，本例中的队列对并行化程度施加了限制。最大并行度为8，由队列对象`q`的容量决定，并受`q.get()`和`q.put()`方法的约束。`ThreadPoolExecutor`仅负责启动消费者和生产者。即使在`ThreadPoolExecutor`中分配了16个工作线程，在队列`q`中有可用槽位之前，也无法执行更多的`get_j_task`任务。消费者`reduce`可以在数据可用时立即处理，而不是等待所有数据生成后再开始处理。每次队列`q`中的一个元素被消费，`q.put()`方法就会向队列插入一个新元素。然后`get_j_task`任务完成，释放工作线程以执行下一个任务。

基于生产者-消费者模型，开发更高级的并行化框架变得可行。流水线执行器就是这样一个例子，它能够并发执行一系列有依赖关系的任务。

### 10.4 流水线执行器

让我们考虑一个由一系列独立操作`op0`、`op1`、... `op_last`处理的程序。通过适当连接这些函数，可以形成一个流式处理系统，类似于Unix管道。当一批任务流经该系统（图10.1）时，系统执行一系列中间操作并产生一个结果列表。这个过程本质上与以下表达式相同

```
[op_last(... op2(op1(op0(task)))...) for task in tasks]
```

为了并行化这些任务，可以利用`ThreadPoolExecutor`。然而，如果中间操作很多但任务数量有限，简单的针对任务的`ThreadPoolExecutor`并行化可能无法充分利用并行能力。

![](img/74e895dd743e9154cc4757af34beb267_416_0.png)

我们可以设计一个流水线执行器来并行地流式处理操作和任务。流水线是一系列生产者和消费者的链。流水线中的每个操作都可以作为消费者，从任务队列中获取任务进行执行。这些操作也可以作为生产者，将其输出传递到任务队列中供后续消费者处理。基本上，`pipeline`函数提供以下功能：

```
from concurrent.futures import ThreadPoolExecutor

def pipeline(ops, tasks):
    with ThreadPoolExecutor() as q:
        def proc0():
            return [queue.submit(ops[0], task) for task in tasks]

        def proc1():
            return [queue.submit(ops[1], task.result()) for task in proc0()
        ]

        def proc2():
            return [queue.submit(ops[2], task.result()) for task in proc1()
            ]

            ...

            return [future.result() for future in proc_last()]
```

然而，这个基本版本可能无法高效地并行化任务的流式执行。资源利用率可能较低，并且序列中的任务（例如，op0 -> op1 -> op2 ...）可能无法连续执行。相反，proc?函数通常处于挂起状态，等待前面的proc函数完成，这会导致执行延迟。

让我们检查这个流水线函数内部的过程，找出并行执行被阻塞的原因。proc0函数遍历列表并提交所有任务。此步骤中没有阻塞。它创建一个Future对象列表，然后传递给proc1函数。在proc1中，调用task.result()方法来获取操作ops[0]的实际结果。如果任何Future对象尚未完成，它会阻塞列表推导，从而阻塞proc1函数的return语句。proc2函数依赖于proc1的输出，在proc1完成列表推导之前，它无法开始为操作ops[2]调度任何任务。换句话说，proc2函数只有在ops[0]的所有任务（由proc0创建）完成后才会开始提交任务。即使ops[2]的某些任务的上游依赖已满足，由于proc1中的阻塞，这些任务也无法被提交。类似地，ops列表中的后续操作由于相同的阻塞问题也无法及时执行。

在流水线执行器中，应避免直接调用task.result()，因为它会阻塞流水线。相反，我们可以引入一个闭包来包装task.result()方法，将阻塞操作延迟到其值在运行时被引用时。这种方法有点类似于惰性求值的技术。

```
from concurrent.futures import ThreadPoolExecutor, Future
def _ensure(task):
    if isinstance(task, Future):
        return task.result()
    else:
        return task

def scheduler(queue, fn, tasks):
    def fn_with_future(task):
        return fn(_ensure(task))
    return [queue.submit(fn_with_future, task) for task in tasks]

def pipeline(ops, tasks):
    with ThreadPoolExecutor() as queue:
        def proc0():
            return scheduler(queue, ops[0], tasks)

        def proc1():
            return scheduler(queue, ops[1], proc0())

        def proc2():
            return scheduler(queue, ops[2], proc1())

            ...

            return [future.result() for future in proc_last()]
```

通过这种增强，流式处理可以快速提交所有任务并填充任务队列，如下所示：

```
ops[0](tasks[0]), ops[0](tasks[1]), ops[0](tasks[2]), ...,
    ops[1](ops[0](tasks[0])), ops[1](ops[0](tasks[1])), ...
```

如果并行能力有限，例如只允许同时执行4个任务，那么即使所有上游依赖都已满足，由于资源限制，稍后排队的任务仍将保持挂起状态。因此，下游任务无法及时执行，导致消费上游任务产生的结果出现延迟。上游结果必须在内存中存储更长时间，导致内存使用效率低下和内存管理效率降低。

为了解决这个问题，我们可以为流式执行实现多个队列。通过将不同的消费者分配给不同的队列，我们可以利用每个队列的独立任务调度。一旦任务的上游依赖得到解决，该任务就可以立即由与消费者关联的队列调度执行。以下版本的`pipeline`函数说明了这个想法。

```
def pipeline(ops, tasks):
    with ThreadPoolExecutor() as queue1:
        def proc0():
            return scheduler(queue1, ops[0], tasks)

        with ThreadPoolExecutor() as queue2:
            def proc1():
                return scheduler(queue2, ops[1], proc0())

            with ThreadPoolExecutor() as queue3:
                def proc2():
                    return scheduler(queue3, ops[2], proc1())

                with ThreadPoolExecutor() as ...:
                    ...

                    return [future.result() for future in proc_last()]
```

请注意，本例中的`with`语句是嵌套的。这是使用`ThreadPoolExecutor`的直接结果。当退出`with`上下文的范围时，`ThreadPoolExecutor`会对所有提交的任务强制执行同步操作（相当于调用`.result()`方法）。如果没有嵌套的`with`上下文，应用于`proc0`函数的同步操作将阻塞`proc1`及任何后续函数的执行。

![](img/74e895dd743e9154cc4757af34beb267_419_0.png)

**图 10.2**
使用广度优先搜索遍历任务。

前面展示的调度器优先提交任何可用任务，然后再处理`ops`列表中的下一个操作。如果我们将`ops`中的每个操作视为树中的一个节点，那么前面的调度器以类似于树的*广度优先搜索*遍历的方式运行（图10.2）。因此，我们称其为`bf_scheduler`。或者，任务调度器的遍历方法可以修改为类似于*深度优先搜索*模式（图10.3）。这里，我们可以创建一个`df_scheduler`，它利用生成器的惰性求值特性来改变任务提交顺序。

```
def df_scheduler(queue, fn, tasks, args):
    def fn_with_future(task):
        return fn(_ensure(task), *args)
    for task in tasks:
        yield queue.submit(fn_with_future, task)
```

当`df_scheduler`应用于`pipeline`函数时，下游任务将递归地引用每个`proc`函数创建的生成器的元素

## 412 第10章 并行计算

![img/74e895dd743e9154cc4757af34beb267_420_0.png](img/74e895dd743e9154cc4757af34beb267_420_0.png)

**图 10.3**
使用深度优先搜索遍历任务。

直到它们到达在 `proc0` 函数中定义的根任务。生成器的每个元素仅在被引用时才创建，其余元素不会预先创建。因此，对于 `pipeline` 函数的输入变量 `tasks` 中的每个元素，`ops` 列表中指定的操作将按照依赖链顺序提交到任务队列。

例如，让我们考虑一个场景，其中 `pipeline` 函数仅包含三个函数：`proc0`、`proc1` 和 `proc2`，每个函数都使用 `df_scheduler` 来提交任务。

```python
def pipeline(ops, tasks):
    with ThreadPoolExecutor() as queue1:
        def proc0():
            return df_scheduler(queue1, ops[0], tasks)

        with ThreadPoolExecutor() as queue2:
            def proc1():
                return df_scheduler(queue2, ops[1], proc0())

            with ThreadPoolExecutor() as queue3:
                def proc2():
                    return df_scheduler(queue3, ops[2], proc1())

                return [future.result() for future in proc2()]
```

在 `proc2` 中，访问 `tasks` 生成器的一个元素会触发 `proc1` 中的 `yield` 语句。这个动作反过来又会从 `proc0` 创建的 `tasks` 生成器中提取一个元素。当访问 `proc0` 的生成器时，任务提交命令 `queue.submit(fn_with_future, task)` 会被执行。该命令将一个作业追加到任务队列，并通过生成器将一个 `Future` 对象传递给 `proc1`。随后，`proc1` 接收这个 `Future` 对象并利用它来提交一个任务。由此产生的 `Future` 对象随后被传递给 `proc2`。在处理接收到的 `Future` 对象后，`proc2` 继续处理 `tasks` 生成器的下一个元素，再次触发上述循环。`proc0`、`proc1` 和 `proc2` 将生成新任务并按顺序将它们添加到任务队列中。最终，任务队列可能如下填充：

```
ops[0](tasks[0]), ops[1](Future(ops[0])), ops[2](Future(ops[1])),
    ops[0](tasks[1]), ops[1](Future(ops[0])), ops[2](Future(ops[1])), ...
```

`df_scheduler` 可以主动消化上游任务的结果，解决了 `bf_scheduler` 可能出现的内存使用过多的问题。然而，`df_scheduler` 可能导致某些正在运行的任务陷入非活动状态，因为它们在等待上游任务完成。这些任务占用线程工作线程，但无法充分利用计算资源，从而导致计算能力的浪费。

![img/74e895dd743e9154cc4757af34beb267_421_0.png](img/74e895dd743e9154cc4757af34beb267_421_0.png)

**图 10.4**
使用广度优先和深度优先搜索混合方式遍历任务。

为了在并行效率和内存利用率之间取得平衡，我们可以设计实现不同策略的新调度器。例如，下面介绍的 `df_warmup_scheduler` 采用了一种混合方法（图 10.4）。

```python
def df_warmup_scheduler(queue, fn, tasks, args, max_workers=8):
    '''Launches several tasks at beginning then fills task queue like
    df_scheduler'''
    def fn_with_future(task):
        return fn(_ensure(task), *args)

    future_buf = deque()
    for task in tasks:
        future_buf.append(queue.submit(fn_with_future, task))
        if len(future_buf) > max_workers:
            yield future_buf.popleft()
    while future_buf:
        yield future_buf.popleft()
```

它最初像 `bf_scheduler` 一样提交一部分任务，然后切换到 `df_scheduler` 模式处理剩余任务。该调度器旨在开始时用非阻塞任务快速占用线程执行器中可用的工作线程。随着初始任务的完成，它随后以深度优先调度器的风格逐渐重新填充队列。其基本假设是，通过立即处理初始任务，后续任务所需的上游依赖在它们被调度时很可能已经满足。这种方法旨在最小化任务陷入非活动状态的可能性。由此产生的任务队列可能如下填充：

```
ops[0](tasks[0]), ops[0](tasks[1]), ....
    ops[0](tasks[7]), ops[1](Future(ops[0])), ops[2](Future(ops[1])),
        ops[0](tasks[8]), ops[1](Future(ops[0])), ...
```

基于 `df_warmup_scheduler`，我们可以进一步开发一个 `dynamic_scheduler`，它只启动那些准备好立即执行的任务。后续任务被延迟，仅在上游任务完成后才提交。任务队列不会被初始任务完全填充。为了便于在上游任务完成后启动任务，引入了 `LaunchInFuture` 类。该类提供了一个 `submit` 方法，允许一个任务（表示为 `Future` 对象）在另一个任务完成时作为回调执行。

```python
class LaunchInFuture(Future):
    def __init__(self, queue, fn):
        self.queue = queue
        self.fn = fn
        super().__init__()

    def submit(self, task):                                    # (1)
        future = self.queue.submit(self.fn, task)              # (2)
        future.add_done_callback(self.pass_result)             # (3)

    def pass_result(self, value: Future):                      # (4)
        self.set_result(value.result())

def dynamic_scheduler(queue, fn, tasks, args, max_workers=8):
    """Dynamic scheduler submits tasks only if they are ready to proceed"""
    def fn_with_future(task):
        return fn(_ensure(task), *args)

    future_buf = deque()
    for task in tasks:
        # Block the submission to prevent the task queue being filled with
        # too many operations of the same type
        if len(future_buf) >= max_workers:
            future_buf.popleft().result()
        if not isinstance(task, Future):
            future = queue.submit(fn_with_future, task)
        else:
            future = LaunchInFuture(queue, fn_with_future) # (5)
            task.add_done_callback(future.submit) # (6)
        future_buf.append(future)
        yield future
```

在第 (6) 行，`add_done_callback` 将一个后续操作追加到当前任务。这个后续操作，即第 (1) 行定义的 `future.submit`，将在当前任务完成后被提交。第 (1) 行中的参数 `task` 指的是第 (6) 行中提到的 `task` 对象。为了获取第 (2) 行启动的任务的结果，在第 (3) 行注册了另一个回调，该回调将结果传回第 (5) 行创建的 `future` 实例。在第 (4) 行的回调函数 `pass_result` 中，参数 `value` 实际上是第 (2) 行创建的 `future` 实例。

最后，为了增强 `pipeline` 函数的可读性和可用性，我们改进了 `pipeline` 函数并将其转换为递归风格。重构后的 `pipeline` 函数现在支持包含各种任务调度器的通用流处理计算。

```python
def pipeline(ops, tasks, scheduler=dynamic_scheduler):
    """
    Streams operations and tasks
    """
    queue, fn, args = ops[0]
    if queue is None:
        with ThreadPoolExecutor() as queue:
            return pipeline([(queue, fn, args), *ops[1:]], tasks, scheduler)

    if len(ops) == 1:
        # Call list() to traverse through the entire scheduler generator
        # which will launch all tasks and their upstream tasks.
        return [_ensure(f) for f in list(scheduler(queue, fn, tasks, args))]

    return pipeline(ops[1:], scheduler(queue, fn, tasks, args), scheduler)
```

在第14章，我们将以全组态相互作用（FCI）程序为例，演示如何使用流水线执行器来并行化复杂的计算任务。

### 10.5 异步程序

在同步程序中，任务是一个接一个执行的。程序流程必须等待一个操作完成才能继续下一个操作。通过使用 `Future` 对象来引用任务的结果，程序可以异步执行操作，如前面章节中 `ThreadPoolExecutor` 的示例所示。严格来说，这是一种非阻塞执行技术，与异步编程不同。然而，由于这两个概念经常密切相关，我们将在本书中不加区分。Jan Palach 的著作《Python并行编程》对这些概念进行了更详细的讨论。

#### 10.5.1 异步编程与惰性求值的相似性

异步计算方法与我们在第9章讨论的惰性求值方法密切相关。在惰性求值中，我们显式调用 `defer` 函数来创建一个 `Promise` 对象，该对象表示一个尚未求值的结果。`Promise` 对象的作用类似于 `Future` 对象。通过将 `defer` 函数转换为装饰器，如下所示，我们可以统一惰性求值和异步计算代码的结构。

```python
from pychem_book.chap09.lazy_eval import Promise
executor = concurrent.futures.ThreadPoolExecutor()
lazy_mode = True

def defer(f):
    @functools.wraps(f)
    def deferred_f(args):
        if lazy_mode:
            return Promise(f, args)
        else:
            return executor.submit(f, args)
    return deferred_f
```

值得一提的是，我们在上面的例子中使用了 `ThreadPoolExecutor` 来说明其功能。其他执行器，例如 `dask.distributed` 函数，也可以用于实现异步计算。

我们可以为`get_j`函数使用`defer`装饰器。程序可以根据全局标志`lazy_mode`的配置，在惰性求值模式和异步模式之间无缝切换。

```python
@defer
def compute_eri(i, n):
    ...
    return eri

@defer
def get_j_task(i, dm):
    n = dm.shape[0]
    eri = compute_eri(i, n).result()
    return np.einsum('jkl,j->kl', eri, dm[:,i])

@defer
def get_j(dm):
    n = dm.shape[0]
    output = np.zeros((n,n))
    for i in range(n):
        output += get_j_task(i, dm).result()
    return output

get_j(dm).result()
```

#### 10.5.2 使用协程和asyncio的异步程序

Python中的异步编程通常与利用协程和`asyncio`模块[4]的并发编码相关联。这种方法涉及使用`async`和`await`关键字，以及一个事件循环来管理任务执行。
协程是在函数定义中使用`async`关键字定义的函数。协程使用`await`关键字暂停其执行，并将计算资源让给其他协程。之后，事件循环可以恢复暂停的协程并继续其执行。使用协程的异步编程是执行多个并发任务的一种优雅且有效的解决方案。它具有以下几个优点：

-   任务切换开销低。为了实现并发，协程是主动让出，而不是被昂贵的线程上下文切换挂起和恢复。
-   简单性。异步代码的代码结构与传统的同步代码非常相似。
-   无竞态条件。协程由运行在单个线程中的事件循环调度。在任何时刻，只有一个协程访问资源。

协程技术的一个主要限制是不支持使用多个CPU核心进行并行计算。这一限制使得协程不适合加速计算密集型的量子化学应用。因此，我们不打算深入讨论这项技术。我们将简要演示`get_j`函数的协程版本，作为对线程级异步编程讨论的补充。如果您对这项技术感兴趣，可以在*Python Parallel Programming Cookbook*和*Fluent Python*这两本书中找到更多解释和示例。

从上一节讨论的`defer`装饰的`get_j`程序开始，我们只需要将`defer`装饰器替换为`async`关键字，并将`.result()`调用替换为`await`语句。此修改产生了`get_j`的协程版本，如下所示：

```python
async def compute_eri(i, n):
    ...
    return eri

async def get_j_task(i, dm):
    n = dm.shape[0]
    eri = await compute_eri(i, n)
    await asyncio.sleep(0.5)
    return np.einsum('jkl,j->kl', eri, dm[:,i])

async def get_j(dm):
    n = dm.shape[0]
    output = np.zeros((n,n))
    fs = [asyncio.ensure_future(get_j_task(i, dm)) for i in range(n)]
    for fut in fs:
        output += await fut
    return output

n = 200
dm = np.identity(n)
co = get_j(dm)
output = asyncio.get_event_loop().run_until_complete(co)
print(output.sum())
```

在`get_j_task`函数中，`asyncio.sleep(0.5)`语句会暂时暂停单个任务的执行。尽管存在这种故意的延迟，但没有明显的减速，这证明代码是并发执行的。运行此异步程序时，您可能会注意到只有一个CPU核心在工作。执行时间与在单个线程中运行且没有任何暂停的同步程序相当。

### 10.6 多进程

多进程并行化是Python中并行计算的一种流行策略，因为它克服了线程并行化中GIL的限制。多进程并行化可以通过Python标准库`multiprocessing`实现。

`multiprocessing`模块扮演着与`threading`模块类似的角色。它提供了基于进程的并行化的基本工具。例如，`multiprocessing`模块提供了一个`Process`类用于生成子进程。`multiprocessing.Process`的用法类似于`threading.Thread`类。子进程可以通过`start`方法启动，并使用`join`方法进行同步。

`multiprocessing`模块也遇到了与`threading`模块中类似的任务管理问题。例如，如果子进程中发生错误，父进程无法处理该错误。为了增强多进程并行化的能力，`concurrent.futures`模块还引入了`ProcessPoolExecutor`来管理进程资源和任务。`ProcessPoolExecutor`和`ThreadPoolExecutor`提供类似的API，便于将代码从`ThreadPoolExecutor`适配到`ProcessPoolExecutor`。

鉴于`multiprocessing`和`threading`模块及其各自的池执行器之间的相似性，我们将省略这些多进程并行化工具的基本用法。Python官方文档提供了关于多进程编程的全面指南[5]。本节的重点将是多进程环境中的数据通信。

多进程并行计算的效率在很大程度上受到每个库所采用的进程间通信方法的影响。在`multiprocessing`模块中，默认方法是用于单向通信的匿名`pipe`和用于双向通信的`socket`。在这两种方法中，数据在传输过程中使用`pickle`进行序列化和反序列化。需要注意的是，并非所有Python数据类型都可以在进程之间传输。我们必须确保要传输的数据与`pickle`序列化兼容，如第6章所述。除了`pipe`和`socket`，共享内存和内存映射文件也常用于数据传输。然而，这两种技术支持的数据类型较少。

#### 10.6.1 multiprocessing.Process中的数据通信

让我们首先检查父进程和子进程之间函数参数的传递。当使用`multiprocessing.Process`类创建子进程时，无需通过进程间通信将函数参数从父进程传递到子进程。

操作系统采用写时复制技术来实现从父进程到子进程的数据传输。该技术允许父进程和子进程以只读模式共享内存空间。如果一个进程需要修改共享空间，则会在其私有内存空间中创建相关内存页的私有副本。因此，在创建子进程时，它可以访问父进程拥有的所有数据，包括函数参数，而没有任何开销。

COW有效地解决了向子进程传递函数参数的问题。在函数参数的数据传输方面，`multiprocessing.Process`方法与多线程并行一样高效。此外，COW允许向子进程传递任何参数，包括那些不可序列化的对象。例如，我们可以将迭代器传递给子进程。然而，每个子进程消耗自己的迭代器，互不干扰。这与多线程的情况不同，在多线程中，迭代器的状态在不同线程之间共享。

```python
In [1]: import time
    from multiprocessing import Process
    from threading import Thread
    def f(thread_id, tasks):
        for task in tasks:
            print(thread_id, task)
            time.sleep(.1)

In [2]: iters = enumerate(range(5))
    ps = [Thread(target=f, args=(i, iters)) for i in range(3)]
    [p.start() for p in ps]
    [p.join() for p in ps]
Out[2]:
0 (0, 0)
1 (1, 1)
2 (2, 2)
0 (3, 3)
1 (4, 4)

In [3]: iters = enumerate(range(5))
    ps = [Process(target=f, args=(i, iters)) for i in range(3)]
    [p.start() for p in ps]
    [p.join() for p in ps]
Out[3]:
0 (0, 0)
1 (0, 0)
2 (0, 0)
0 (1, 1)
1 (1, 1)
2 (1, 1)
...
```

#### 10.6.2 ProcessPoolExecutor中的数据通信

父进程如何获取子进程的输出？类似于`threading.Thread`创建的子线程，子进程中的函数输出无法直接返回给父进程。在多线程情况下，子线程中的函数可以修改输入参数，从而将信息传回主线程。尽管通常不推荐这样做，但这种方法确实实现了主线程与子线程之间的数据交换。在多进程环境中，当子进程内的函数修改参数时，由于COW机制，会产生一个本地副本。因此，父进程无法访问子进程对参数所做的修改。

为了实现父进程与子进程之间的数据交换，`multiprocessing`模块提供了`Manager`类。该类模拟了多种Python数据结构，如列表和字典。当子进程进行修改时，`Manager`可以将修改传回父进程，从而实现进程间的数据共享。`Manager`通过套接字或管道处理数据传输，这些机制自动处理服务器-客户端对之间的数据传输。要使用`Manager`数据传输服务，需要正确初始化和终止`Manager`，例如，使用`with`上下文管理器[6]。

```python
from multiprocessing import Process, Manager

def append(lst, elem):
    lst.append(elem)

with Manager() as manager:
    l = manager.list()
    p = Process(target=append, args=(l, 'a'))
    p.start()
    p.join()
    l = list(l) # convert to regular list
assert len(l) == 1
```

`Manager.list`提供了与Python标准列表相当的API。然而，不应简单地将其视为标准列表的直接替代品。当与`multiprocessing.Process`一起使用时，我们需要认识到额外的要求：

- `Manager.list`只能在`Manager`的`with`上下文中访问。要在此作用域之外访问该列表，必须将其转换为标准列表对象，如上例所示。
- `Manager.list`的元素必须是可序列化的。`Manager.list`内部的通信通过匿名`pipe`或`socket`对进行。这两种方法都要求元素是可序列化的。

在量子化学程序中，经常需要在进程间分发大量数据，特别是NumPy数组。在这种情况下，`multithreading.SharedMemory`、`multithreading.Array`和`memmap`文件是可行的数据共享选项。我们可以使用这些工具为NumPy数组创建一个数据缓冲区，然后将其与其他函数参数一起传递给子进程。当子进程修改这些NumPy数组时，修改会直接写入底层的共享内存或相应的内存映射文件。以下示例展示了如何使用这些技术实现共享NumPy数组。

```python
from multiprocessing import Array, Process
from multiprocessing.shared_memory import SharedMemory

def get_j_task(k, dm, output):
    n = dm.shape[0]
    output[k] = np.einsum('ijl,ji->l', compute_eri(k, n), dm)

def get_j(dm, output):
    output[:] = 0.
    ps = [Process(target=get_j_task, args=(k, dm, output))
          for k in range(n)]
    [p.start() for p in ps]
    [p.join() for p in ps]
    return output

if __name__ == '__main__':
    n = 50
    dm = np.identity(n)

    shm = Array(dm.dtype.char, dm.size)
    output = np.ndarray(dtype=dm.dtype, shape=dm.shape,
                        buffer=shm.get_obj())
    print(get_j(dm, output).sum())

    shm = SharedMemory(create=True, size=dm.nbytes)
    shm.unlink()
    output = np.ndarray(dtype=dm.dtype, shape=dm.shape, buffer=shm.buf)
    print(get_j(dm, output).sum())

    output = np.memmap('/dev/shm/output', dtype=dm.dtype, shape=dm.shape,
                       mode='w+')
    print(get_j(dm, output).sum())
```

`ProcessPoolExecutor`抽象了进程间数据传输的技术细节。其API与`ThreadPoolExecutor`中的类似，只需调用`submit`方法即可启动并行任务。`submit`方法返回一个`Future`对象，代表正在执行的任务。结果和任何异常都可以通过`Future.result()`方法获取。

尽管`ProcessPoolExecutor`和`ThreadPoolExecutor`的API相似，但它们与底层`threading`和`multiprocessing`模块的关系是不同的。使用`threading.Thread`的场景可以无缝过渡到`ThreadPoolExecutor`，无需任何修改。然而，`ProcessPoolExecutor`无法完全替代`multiprocessing.Process`，因为COW机制赋予了`multiprocessing.Process`一些独特的功能。

`ProcessPoolExecutor`使用任务队列将数据分发给子进程。`ProcessPoolExecutor`中的任务队列依赖于匿名管道或套接字对来发送和接收数据。所有Python对象在通过任务队列传输时，都会使用`pickle`进行序列化和反序列化。因此，`ProcessPoolExecutor`不适合并行化任意函数。我们需要确保函数、其参数和结果都是可序列化的。

由于pickle序列化的限制，一些`multiprocessing.Process`并行任务无法直接由`ProcessPoolExecutor`执行。与`ProcessPoolExecutor`不兼容的任务可分为三类：

- 完全不兼容的任务。例如，当任务涉及闭包或参数包含生成器对象时，`ProcessPoolExecutor`无法工作。在这种情况下，必须重新设计算法。
- 有替代方案的任务。例如，如果函数参数包含列表、字典、`Lock`或`Queue`，可以用`multiprocessing.Manager`提供的等效物替换。
- 可以由`ProcessPoolExecutor`执行但可能引入潜在错误的任务。例如，依赖于共享内存或`memmap`文件的共享NumPy数组是可序列化的。当共享内存的NumPy数组传递给`ProcessPoolExecutor`工作进程时，NumPy数组的内容会被正确分发，但数据共享的能力会丢失。在子进程中写入这些数组的数据不会反映在父进程的数组中。

在`ProcessPoolExecutor`中为NumPy数组启用共享内存需要额外的编码。由于共享内存NumPy数组的内容可以被所有进程访问，唯一需要传输的信息是文件名、数据类型和数组的形状。这些信息可以使用`ProcessPoolExecutor`提供的默认IPC方法进行广播。例如，通过`SharedMemory`对象实现数据共享可以如下所示：

```python
from multiprocessing.shared_memory import SharedMemory

def get_j_task(k, dm, output_attr):
    filename, dtype, shape = output_attr
    shm = SharedMemory(filename, create=False)
    output = np.ndarray(dtype=dtype, shape=shape, buffer=shm.buf)
    n = dm.shape[0]
    output[k] = np.einsum('ijl,ji->l', compute_eri(k, n), dm)

def get_j(dm):
    n = dm.shape[0]
    shm = SharedMemory(create=True, size=dm.nbytes)
    output = np.ndarray(dtype=dm.dtype, shape=dm.shape, buffer=shm.buf)
    output[:] = 0.
    output_attr = (shm.name, output.dtype, output.shape)
    with ProcessPoolExecutor(max_workers=4) as executor:
        futures = [executor.submit(get_j_task, i, dm, output_attr)
                   for i in range(n)]
        [f.result() for f in futures]
    shm.unlink()
    return output.copy()
```

得益于辅助函数`np.memmap`，使用`memmap`文件的数据共享代码很简单：

```python
def get_j_task(k, dm, output_attr):
    filename, dtype, shape = output_attr
    output = np.memmap(filename, shape=shape, dtype=dtype, mode='r+')
    n = dm.shape[0]
    output[k] = np.einsum('ijl,ji->l', compute_eri(k, n), dm)

def get_j(dm):
    n = dm.shape[0]
    output = np.memmap('/dev/shm/output', dtype=dm.dtype,
                       shape=dm.shape, mode='w+')
    output[:] = 0.
    output_attr = ('/dev/shm/output', output.dtype, output.shape)
    with ProcessPoolExecutor(max_workers=4) as executor:
        futures = [executor.submit(get_j_task, i, dm, output_attr)
                   for i in range(n)]
        [f.result() for f in futures]
    return output
```

请注意，此方法不能应用于使用`multiprocessing.Array`缓冲区的NumPy数组，因为共享的`multiprocessing.Array`对象没有关联的文件名。

在比较`ThreadPoolExecutor`和`multiprocessing.Process`进行并行处理时，`ProcessPoolExecutor`通常会产生更高的初始化开销。如果函数以大型NumPy数组作为参数，采用共享内存技术可以减少开销。然而，即使使用共享内存来传输大型数组，使用`ProcessPoolExecutor`进行数据共享的效率仍然较低。

#### 10.6.3 多进程程序中的锁

在第10.2节中，我们探讨了锁及相关同步原语在线程同步中的应用。由于子线程共享相同的内存空间，线程锁自然适用于`threading.Thread`和`ThreadPoolExecutor`并行。然而，对于多进程并行，情况发生了变化，因为每个进程都操作自己的内存空间。这就引出了一个问题：我们如何使用锁来保护共享资源？

当使用`multiprocessing.Process`生成子进程时，我们仍然可以使用锁和同步原语，类似于它们在线程并行化中的应用。关键区别在于必须使用`multiprocessing`模块提供的同步原语。例如，第10.2节中`get_j`函数的`multiprocessing.Process`变体可以如下实现。

```python
from multiprocessing import Lock, Process
import numpy as np

def compute_eri(i, n):
    # Mimic the function to compute ERIs
    np.random.seed(i)
    return np.random.rand(n,n,n)

def get_j_task(i, dm, output, lock):
    n = dm.shape[0]
    jmat = np.einsum('jkl,j->kl', compute_eri(i, n), dm[:,i])
    with lock:
        output += jmat

def get_j(dm):
    output = np.memmap('/dev/shm/output', dtype=dm.dtype,
                       shape=dm.shape, mode='w+')
    output[:] = 0.
    lock = Lock()
    ps = [Process(target=get_j_task, args=(i, dm, output, lock))
          for i in range(n)]
    [p.start() for p in ps]
    [p.join() for p in ps]
    return output

if __name__ == '__main__':
    n = 50
    dm = np.identity(n)
    print(get_j(dm).sum())
```

`multiprocessing.Lock`对象在共享内存空间中创建，并在每个子进程创建时分发给它。当一个进程获取或释放锁时，它会修改共享内存的状态。这些更改对所有子进程都是可见的。

请注意，`multiprocessing.Lock`对象不能使用pickle进行序列化。在使用`ProcessPoolExecutor`时，它们不能作为参数传递。为了克服这个限制，我们可以使用`Manager`类提供的替代方案。`Manager`类的Lock实例可以在后台在进程之间传递锁状态。我们可以修改上面的例子以使用`ProcessPoolExecutor`：

```python
def get_j_task(i, dm, output_attr):
    filename, dtype, shape = output_attr
    output = np.memmap(filename, shape=shape, dtype=dtype, mode='r+')
    n = dm.shape[0]
    jmat = np.einsum('jkl,j->kl', compute_eri(i, n), dm[:,i])
    with lock:
        output += jmat

def get_j(dm):
    output = np.memmap('/dev/shm/output', dtype=dm.dtype,
                       shape=dm.shape, mode='w+')
    with Manager() as mgr, ProcessPoolExecutor(max_workers=4) as scheduler:
        lock = mgr.Lock()
        output_attr = ('/dev/shm/output', output.dtype, output.shape, lock)
        for _ in scheduler.map(
                get_j_task, range(n), [dm]*n, [output_attr]*n):
            pass
    return output
```

### 10.7 进程间通信

进程间通信（IPC）包含一系列使进程能够交换信息的机制[7]。在Python多进程计算的背景下，通常采用几种IPC机制：

-   管道。管道提供两个进程之间的单向通信通道。Python支持两种类型的管道：
    -   匿名管道，使用`os.pipe`函数创建；
    -   命名管道，使用`os.mkfifo`函数建立。
-   套接字。套接字支持双向通信。管道和套接字构成了多进程模块和ProcessPoolExecutor类中实现的函数和方法通信的基础。Python标准库socket提供了套接字通信的低级接口。然而，在Python并行编程中直接调用socket模块并不常见。各种通信工具都是建立在socket模块之上的。
-   信号。信号主要用于中断正在运行的程序。常见的信号包括SIGTERM（由kill命令发出）和SIGKILL（由kill -9触发）。信号不能用于数据传输。
-   内存映射文件。此技术将文件直接映射到内存，允许像操作内存本身一样操作文件。
-   共享内存。共享内存是内存中可以被多个进程访问的一段区域。在Linux系统上，此内存挂载到/dev/shm目录。
-   消息传递。此技术通常用于分布式工作者之间的通信。此类别包括各种技术，如MPI（消息传递接口）和RPC（远程过程调用）。RPC在第6章中已经讨论过。我们将在第10.9节更详细地探讨MPI。
-   消息队列：此技术实现进程之间的间接通信。Python没有原生接口来访问操作系统提供的消息队列[8]。此功能通常使用第三方消息队列实现，例如RabbitMQ和ZMQ。

不同的IPC机制表现出不同的特性和性能。共享内存和内存映射文件（memmap）比管道和套接字更高效。接下来，我们将评估这些IPC技术在传输NumPy数组方面的性能。这将为我们提供一个具体的概念，了解使用多进程模块和ProcessPoolExecutor类的并行程序中的通信开销。

为了执行这些基准测试，我们首先在下面开发一些辅助函数：

```python
import multiprocessing
from contextlib import contextmanager
def timing(f):
    def timing_f(*args):
        t0 = time.perf_counter()
        f(*args)
        t1 = time.perf_counter()
        return t1 - t0
    return timing_f

def communicate(server, client, channel, args):
    if isinstance(channel, tuple):
        r, w = channel
    else:
        r = w = channel
    proc = multiprocessing.Process(target=client, args=(r, *args))
    proc.start()
    server(w, *args)
    proc.join()

class Guard:
    def __init__(self):
        self.ready_for_write = multiprocessing.Event()
        self.ready_for_write.set()
        self.ready_for_read = multiprocessing.Event()
        self.ready_for_read.clear()

    @contextmanager
    def for_send(self):
        self.ready_for_write.wait()
        yield
        self.ready_for_write.clear()
        self.ready_for_read.set()

    @contextmanager
    def for_recv(self):
        self.ready_for_read.wait()
        yield
        self.ready_for_read.clear()
        self.ready_for_write.set()
```

`timing`函数是一个装饰器，用于测量函数的执行时间。`communicate`函数设置一对进程，充当服务器和客户端，它们使用指定的`channel`进行数据交换。为了消除访问共享内存和memmap时的竞态条件风险，我们在`Guard`类的上下文管理器中使用了第10.2节描述的同步算法。此类确保服务器和客户端以交替方式访问共享资源。

通过匿名管道传输NumPy数组有两种方法。一种方法是发送数据缓冲区以及NumPy数组的形状和数据类型，然后在客户端重建数组。第二种方法使用pickle序列化来编码NumPy数组对象，然后发送并在客户端反序列化。无论选择哪种方法，由于管道缓冲区大小的限制，数据传输都无法在一次传递中完成。因此，客户端需要多次读取数据，然后在缓冲区中连接它们。有几种分配缓冲区的方法。我们可以利用内存I/O技术（由`io.BytesIO`类提供，如第6章所述）来管理缓冲区。`multiprocessing`模块也使用了这种方法。下面的程序说明了传输NumPy数组的第一种方法。

## 430 第10章 并行计算

```python
import io
def pipe_recv(fd, size, count):
    for _ in range(count):
        buf = io.BytesIO()
        remaining = size
        while remaining > 0:
            dat = os.read(fd, remaining)
            buf.write(dat)
            remaining -= len(dat)
        buf = np.ndarray(shape=(size,), dtype='c', buffer=buf.getvalue())

def pipe_send(fd, size, count):
    a = np.ones(size, dtype='c')
    buf = a.data
    for _ in range(count):
        start = 0
        while start < size:
            m = os.write(fd, buf[start:])
            start += m

@timing
def pipe_transfer(size, count):
    r, w = os.pipe()
    communicate(pipe_send, pipe_recv, (r, w), (size, count))
    os.close(r)
    os.close(w)
```

第二种方法在上述实现的基础上增加了数据序列化的代码。该程序模拟了`ProcessPoolExecutor`执行的操作。正如我们将在吞吐量基准测试中发现的那样，序列化引入的开销非常显著，几乎等于数据传输所需的时间。

```python
def pipe_pickle_recv(fd, size, count):
    for _ in range(count):
        buf = io.BytesIO()
        remaining = int.from_bytes(os.read(fd, 8), sys.byteorder)
        while remaining > 0:
            dat = os.read(fd, remaining)
            buf.write(dat)
            remaining -= len(dat)
        pickle.loads(buf.getvalue())

def pipe_pickle_send(fd, size, count):
    a = np.ones(size, dtype='c')
    for _ in range(count):
        buf = pickle.dumps(a)
        os.write(fd, len(buf).to_bytes(8, sys.byteorder))
        start = 0
        while start < size:
            m = os.write(fd, buf[start:])
            start += m

@timing
def pipe_pickle_transfer(size, count):
    r, w = os.pipe()
    communicate(pipe_pickle_send, pipe_pickle_recv, (r, w), (size, count))
    os.close(r)
    os.close(w)
```

与管道的两种选择类似，通过套接字传输NumPy数组也有两种方法。带数据序列化的方法所引入的开销与管道中观察到的相当。因此，我们只实现利用套接字直接传输NumPy数组数据缓冲区的方法。

```python
def socket_recv(sock, size, count):
    for _ in range(count):
        buf = io.BytesIO()
        remaining = size
        while remaining > 0:
            dat = sock.recv(remaining)
            buf.write(dat)
            remaining -= len(dat)
        buf = np.ndarray(shape=(size,), dtype='c', buffer=buf.getvalue())

def socket_send(sock, size, count):
    a = np.ones(size, dtype='c')
    buf = a.data
    for _ in range(count):
        start = 0
        while start < size:
            m = sock.send(buf[start:])
            start += m

@timing
def socket_transfer(size, count):
    r, w = socket.socketpair()
    communicate(socket_send, socket_recv, (r, w), (size, count))
    r.close()
    w.close()
```

当使用共享内存（shm）传输NumPy数组时，最好只传输数组的数据缓冲区，并在客户端重建数组。这可以通过在服务器端将数据复制到共享内存来实现。在客户端，共享内存直接映射到NumPy数组，从而在重建数组时无需再次复制数据。

在下面的程序中，得益于COW技术，我们直接将共享内存对象分发给子进程。请注意，这种机制与`ProcessPoolExecutor`不兼容，因为共享内存对象无法被序列化和分发。

```python
def shm_recv(shm, size, count, guard):
    for _ in range(count):
        with guard.for_recv():
            buf = np.ndarray(shape=(size,), dtype='c', buffer=shm.buf)

def shm_send(shm, size, count, guard):
    data = np.ones(shape=(size,), dtype='c')
    for _ in range(count):
        with guard.for_send():
            buf = np.ndarray(shape=(size,), dtype='c', buffer=shm.buf)
            buf[:] = data

@timing
def shm_transfer(size, count):
    shm = SharedMemory(create=True, size=size)
    communicate(shm_send, shm_recv, shm, (size, count, Guard()))
    shm.unlink()
```

为了防止服务器和客户端同时修改共享内存，程序使用了`Guard`类进行同步。实际上，如果在生成子进程之前数据已经复制到共享内存中，这个同步步骤可能是不必要的。

对于使用`ProcessPoolExecutor`的程序，可以通过文件系统传输共享内存。我们可以分发与共享内存关联的文件名，并在每个进程中重建共享内存对象。随后，共享内存对象可以链接到NumPy数组作为数据缓冲区。以下代码片段实现了此过程。

```python
def shm_file_recv(shm_file, size, count, guard):
    for _ in range(count):
        with guard.for_recv():
            shm = SharedMemory(name=shm_file)
            buf = np.ndarray(shape=(size,), dtype='c', buffer=shm.buf)

def shm_file_send(shm_file, size, count, guard):
    data = np.ones(shape=(size,), dtype='c')
    for _ in range(count):
        with guard.for_send():
            shm = SharedMemory(name=shm_file)
            buf = np.ndarray(shape=(size,), dtype='c', buffer=shm.buf)
            buf[:] = data

@timing
def shm_file_transfer(size, count):
    shm = SharedMemory(create=True, size=size)
    communicate(shm_file_send, shm_file_recv, shm.name,
                (size, count, Guard()))
    shm.unlink()
```

`memmap`技术在传输NumPy数组的上下文中与共享内存方法有许多相似之处。通过使用`np.memmap`函数，我们创建可以直接传递给子进程的NumPy数组。`memmap`数组可以在服务器端和客户端进行操作，无需任何额外操作。

```python
def np_memmap_recv(buf, size, count, guard):
    for _ in range(count):
        with guard.for_recv():
            pass

def np_memmap_send(buf, size, count, guard):
    data = np.ones(shape=(size,), dtype='c')
    for _ in range(count):
        with guard.for_send():
            buf[:] = data

@timing
def np_memmap_transfer(size, count):
    mmap_file = tempfile.mktemp()
    buf = np.memmap(mmap_file, shape=(size,), dtype='c', mode='w+')
    communicate(np_memmap_send, np_memmap_recv, buf,
                (size, count, Guard()))
    os.remove(mmap_file)
```

直接分发`memmap`对象不适用于`ProcessPoolExecutor`。对于`ProcessPoolExecutor`，需要使用文件系统进行数据传输，类似于`shm_file_transfer`测试中实现的方法。我们可以将`memmap`文件的文件名发送给子进程，子进程将使用此文件名重建`memmap`数组。

```python
def memmap_recv(mmap_file, size, count, guard):
    for _ in range(count):
        with guard.for_recv():
            buf = np.memmap(mmap_file, shape=(size,), dtype='c', mode='r+')

def memmap_send(mmap_file, size, count, guard):
    data = np.ones(shape=(size,), dtype='c')
    for _ in range(count):
        with guard.for_send():
            buf = np.memmap(mmap_file, shape=(size,), dtype='c', mode='w+')
            buf[:] = data

@timing
def memmap_transfer(size, count):
    mmap_file = tempfile.mktemp()
    communicate(memmap_send, memmap_recv, mmap_file,
                (size, count, Guard()))
    os.remove(mmap_file)
```

这些测试程序被执行以传输总计1 GB的NumPy数组，单个数组大小范围从100 KB到100 MB。每种IPC技术的性能如表10.1所示。从这些结果中，我们可以识别出几个重要的见解：

表10.1 每种IPC技术传输NumPy数组的吞吐量（GB/s）。

| 数组大小 | 0.1 MB | 1 MB | 10 MB | 100 MB |
| :--- | :--- | :--- | :--- | :--- |
| pipe | 2.92 | 0.96 | 1.03 | 1.02 |
| pipe-pickle | 2.52 | 0.71 | 0.38 | 0.47 |
| socket | 4.64 | 1.53 | 1.83 | 1.21 |
| socket-pickle | 3.04 | 0.95 | 0.78 | 0.53 |
| shm | 2.96 | 8.3 | 9.76 | 5.03 |
| shm-via-file | 0.48 | 1.73 | 2.53 | 2.56 |
| np.memmap | 3.08 | 7.83 | 9.36 | 5.14 |
| memmap-via-file | 0.37 | 0.96 | 1.16 | 1.08 |
| shm w/o lock | 18.2 | 14.2 | 10.9 | 5.03 |
| shm-file w/o lock | 2.03 | 2.98 | 3.17 | 2.64 |

- 数组大小对性能有显著影响。管道和套接字对于较小的数组更高效，而共享内存和memmap对于较大的数组表现出更好的性能。转折点大约在1 MB左右。

## 434 第10章 并行计算

-   共享内存和内存映射文件在处理小数组时性能较差，这主要归因于事件锁的开销。在测试小数组时，这些锁会被频繁获取和释放，引入了不可忽略的成本。然而，如果在子进程开始访问数据之前，数据已被复制到共享内存中，则无需使用锁。这可以显著提升性能，尤其是在传输小数组时，如标记为“shm w/o lock”的行所示。
-   对于管道和套接字，序列化会引入明显的开销，特别是对于大数组。Pickle序列化可能导致内存使用量增加。对于小数组，序列化的开销很小，因为反序列化所需的数据很可能已经存在于CPU的L2缓存中。然而，对于大数组，序列化过程需要额外的内存，这导致内存管理成本增加和缓存未命中的可能性更高。在这种情况下，序列化的成本可能超过数据传输本身。
-   管道和套接字的性能可以认为是相当的，尽管在这些测试中管道比套接字稍慢。它们的性能高度依赖于系统配置。
-   通过文件系统传输数据比直接与子进程共享对象的方法要慢得多。标记为“shm”和“np.memmap”的测试对应于直接共享方法，而标记为“shm-via-file”和“memmap-via-file”的测试则指基于文件系统的方法。直接共享方法表现出相似的性能，比基于文件系统的方法快2-8倍。基于文件系统数据传输的开销可归因于两个主要因素。首先，当子进程接收到共享内存（或内存映射对象）的文件名时，它必须执行昂贵的系统调用`mmap`将文件映射到虚拟内存中。其次，新创建的数据对象可能会遇到严重的内存页面错误和缓存未命中，这进一步减慢了后续操作。“memmap-via-file”测试的性能损失更大，因为它们的内存与磁盘上的文件相关联。

`multiprocessing.Process`在数据传输效率方面表现出优于`ProcessPoolExecutor`的性能，尤其是在向子进程传输大数组时。`ProcessPoolExecutor`的低效可归因于以下原因：

-   与Pickle序列化相关的开销。
-   在传输大量数据时，管道和套接字的性能相对较慢。
-   来自昂贵的`mmap`系统调用的开销，尤其是在为小数组使用共享内存或内存映射文件时。
-   通过文件系统共享大数组时，与冷缓存和内存管理相关的性能损失。

如果在你的程序中使用`multiprocessing.Process`并行化，应仔细考虑数据传输方法的选择。对于大型函数参数，特别是超过10 MB的数组，使用共享内存或内存映射更为高效。相反，对于较小的函数参数，基于管道和Pickle序列化的默认机制比共享内存或内存映射文件更可取，因为其开销更低。

### 10.8 OpenMP

OpenMP是一个广泛使用的并行编程框架，适用于C/C++和Fortran程序。它通过程序中简单的*OpenMP*指令来促进数据并行化。然而，纯Python代码不能直接使用OpenMP指令。Python中的OpenMP并行性依赖于底层的C扩展，这些扩展可以通过第8章和第9章讨论的各种方法来实现。

由于OpenMP并行性仅在编译语言中实现，Python管理OpenMP功能的能力有限。通常，在Python程序中，我们只配置线程数并设置OpenMP并行调度。

配置OpenMP的一种常见方法是通过环境变量。例如，环境变量`OMP_NUM_THREADS`可用于设置OpenMP线程数。`OMP_SCHEDULE`可以调整OpenMP并行执行的调度策略[9]。类似地，环境变量`NUMBA_NUM_THREADS`可用于配置程序中Numba JIT编译部分的并行级别。环境变量`MKL_NUM_THREADS`和`OPENBLAS_NUM_THREADS`通常用于控制BLAS库（用于NumPy和SciPy函数）使用的线程数。

设置OpenMP环境变量等同于为OpenMP并行性指定默认参数。如果需要在运行时动态调整OpenMP参数，我们可以使用`ctypes`直接与OpenMP共享库交互。OpenMP并行性通常由GNU的`libgomp.so`或Intel的`libiomp.so`等库提供。通过调用这些库中的OpenMP API，例如`omp_set_num_threads`，我们可以动态设置线程数。例如，以下`ctypes`代码可以将线程数设置为4，并将调度策略设置为GNU OpenMP库的guided：

```python
import ctypes
omp_sched = {  # refer to the omp_sched_t enum in OpenMP documentation
    'static': 1,
    'dynamic': 2,
    'guided': 3,
    'auto': 4,
}
chunk_size = 8
# The path should be replaced with the actual path on the user's system.
gomp = ctypes.CDLL('path/to/libgomp')
gomp.omp_set_num_threads(4)
gomp.omp_set_schedule(omp_sched['guided'], chunk_size)
```

基于这种方法，`threadpoolctl`库[10]提供了更易于使用的Python API来管理OpenMP线程。然而，`threadpoolctl`不支持配置OpenMP调度。我们可以使用上面提供的代码片段，结合`threadpoolctl`来管理OpenMP并行性。

不同的Python模块可能使用来自不同供应商、版本和文件位置的OpenMP库。使用`ctypes.CDLL`加载OpenMP库时，必须指定正确的文件路径。`threadpoolctl`库提供了一种自动化方法来识别Python中已加载的OpenMP库路径。这些路径可以通过调用`threadpoolctl.threadpool_info()`函数来获取。

### 10.9 MPI

消息传递接口（MPI）是高性能计算（HPC）中用于设计并行程序的基本工具。它针对并行应用中的高效网络通信进行了优化。MPI可以整合硬件和软件以最大化通信性能，特别是对于跨不同节点的进程间通信。由于其对稳定和高性能网络的要求，MPI通常用于HPC超级计算机。当计算资源由云工作者提供时，尽管在技术上可行，但MPI并行性通常不是首选。在这种环境中，像Dask和Ray这样的分布式执行器是更合适的替代方案（进一步讨论见第7章）。

虽然流行的MPI库是用C实现的，但并不需要直接访问MPI库的C/C++ API。Python的`mpi4py`库[11]提供了对MPI的全面接口，使得完全在Python中实现MPI并行性成为可能。

安装`mpi4py`可能有些复杂，因为它不附带预构建的wheel。执行

```bash
pip install mpi4py
```

将从源代码编译该包，这需要预先安装的MPI库和相应的`mpicc`编译器。如果你通过conda使用Python，安装`mpi4py`的一种便捷方法是通过conda-forge频道：

```bash
conda install -c conda-forge mpi4py openmpi
```

此命令安装带有Open MPI后端的`mpi4py`库。

在HPC集群上，通常会遇到多个MPI库、各种编译器和不同版本的Python解释器。如果使用特定的编译器、MPI库和Python版本组合来编译`mpi4py`，你必须使用

#### 10.9.1 MPI4Py 中的命名约定

`mpi4py` 支持多种 MPI 后端，例如 Open MPI 和 MPICH。不同的 MPI 库可能提供略有不同的功能。`mpi4py` 已将最常见的 MPI API（直至 MPI-2 标准）集成到 Python 中。

`mpi4py` 库在导入时会初始化一个默认的 `Communicator` 实例。可以通过以下导入语句访问该实例：

```python
from mpi4py.MPI import COMM_WORLD as comm
```

在下文中，除非另有说明，我们将使用 `comm` 对象来表示默认的 `COMM_WORLD` 通信器。

`mpi4py` 中的 `Communicator` 类与 MPI 标准 API 紧密对应。MPI API 中的前缀 `MPI_` 和 `MPI_Comm_` 在转换为 `mpi4py.MPI` 模块中 `Communicator` 类的方法时通常会被省略。`Communicator` 类的方法可以分为以下几类：

- *点对点通信*方法，例如 `comm.send`、`comm.recv`，用于实现进程间直接的数据交换。
- *集合通信*方法，用于多个进程之间的通信，例如 `comm.gather`、`comm.scatter`、`comm.alltoall`、`comm.allreduce`。
- *进程管理*方法，例如用于同步的 `comm.Barrier`、用于终止的 `comm.Abort`、用于创建新通信器的 `comm.split`。
- *MPI 信息检索方法*，例如 `comm.Get_rank` 和 `comm.Get_size`。`comm` 对象提供了两个属性 `comm.rank` 和 `comm.size` 作为这两个方法的快捷方式。`comm.rank` 是每个 MPI 进程的 ID，范围从 0 到 $n - 1$，其中 $n$ 代表 MPI 程序启动的进程总数，`comm.size` 即为该总数。

我们不会在此详细记录每个 MPI 通信方法，因为全面的文档和解释可以在成熟的 MPI 并行编程参考资料中找到，例如 Rauber 和 Rünger 的著作 *Parallel Programming: for Multi-core and Cluster Systems* [12] 以及 Open MPI 文档。

MPI API 的函数遵循特定的命名约定。例如，以字母 `I` 为前缀的函数名表示非阻塞操作。这类函数会立即将控制权返回给调用者，并在后台执行数据传输。`mpi4py` 在定义其方法名时继承了这些命名约定。此外，它还引入了新的约定来区分对通用 Python 对象和缓冲区对象（如 NumPy 数组和 `bytes` 对象）的处理方式。

- *通用模式*：对于将数据作为通用 Python 对象处理的方法，方法名的首字母为小写。例如 `comm.isend`、`comm.gather`。在此模式下，Python 对象由发送方自动进行 pickle 序列化，由接收方进行 unpickle 反序列化。由于 pickle 和 unpickle 操作，这会带来额外的计算开销和内存占用。
- *缓冲区模式*：对于支持具有连续内存缓冲区的对象的方法，方法名的首字母为大写，例如 `comm.Isend`、`comm.Allreduce`。此模式比通用模式效率高得多，因为它消除了对对象进行 pickle 序列化的开销。

在 mpi4py 中，可以使用两种方法传输 NumPy 数组。一种方法是将 NumPy 数组序列化为 Python 对象，然后使用通用模式进行传输。另一种方法是通过缓冲区模式传输 NumPy 数组的元素，并通过通用模式传输元数据（dtype 和 shape）。在缓冲区模式下，有多种选项可用于指定缓冲区 [13]：

- 要传输单个 NumPy 数组对象，可以直接将数组传递给 MPI 函数。mpi4py 可以自动确定数据类型和缓冲区对象。
- 要显式指定缓冲区对象和数据类型，可以指定一个列表。双元素列表结构 `[data_buffer, data_type]` 和三元素列表结构 `[data_buffer, size, data_type]` 都是有效的格式。
- 对于带有后缀 `v` 的集合通信操作，例如 `comm.Allgatherv`，可以提供一个四元素列表 `[data, count, displ, datatype]`。

以下是一个简单的包装函数示例，旨在使用缓冲区模式在所有节点上广播 NumPy 数组：

```python
rank = comm.Get_rank()

def broadcast(arr):
    if rank == 0:
        # 主节点发送数组形状和数据类型
        comm.bcast((arr.shape, arr.dtype.char))
    else:
        # 其他节点接收形状和数据类型
        shape, dtype = comm.bcast(None)
        # 创建一个空数组来接收数据
        arr = np.empty(shape, dtype=dtype)
    # 广播数组的实际数据
    # MPI 自动发现数据类型
    # 数组数据直接写入缓冲区
    comm.Bcast(arr)
    return arr
```

#### 10.9.2 Python 中的 SPMD MPI 程序

Python 中的 MPI 程序可以使用单程序多数据（SPMD）设计模式来实现。这是在 C/C++ 或 Fortran 编写的 MPI 程序中最常用的方法。在此设计模式下，所有 MPI 进程执行相同的程序。程序利用 `comm.rank` 来区分进程，并为不同的进程执行不同的代码块。

另一方面，多程序多数据（MPMD）设计模式提供了在不同 MPI 进程上运行不同程序的灵活性。Python 的解释型特性使其非常适合这种设计模式。例如，`mpi4py.futures` 模块提供了一个 `MPIPoolExecutor` 类，允许在各个 MPI 进程上执行不同的任务。

在本节中，我们将探讨 SPMD MPI 程序。鉴于所有进程执行相同的函数，我们必须区分每个 MPI 进程的角色，例如发送者或接收者，并为每个进程实现相应的逻辑。例如，`get_j` 函数可以这样实现：

```python
# filename: get_j_mpi.py
from mpi4py.MPI import COMM_WORLD as comm
rank = comm.Get_rank()
size = comm.Get_size()

def compute_eri(i, n):
    # 模拟计算 ERI 张量子块的函数
    return np.random.rand(n,n,n)

def get_j(dm):
    if rank == 0:
        n = dm.shape[0]
        comm.bcast(n)
    else:
        n = comm.bcast(None)
        dm = np.empty((n, n))
    comm.Bcast(dm)

    try:
        output = np.zeros((n, n))
        for i in range(0, n, size):
            output += np.einsum('jkl,j->kl', compute_eri(i, n), dm[:,i])
    except Exception:
        comm.Abort(1) # (1)

    jmat = np.zeros((n, n))
    req = comm.Iallreduce(output, jmat) # 后台通信
    req.wait()
    return output

if rank == 0:
    dm = np.identity(150)
    output = get_j(dm)
else:
    get_j(None)
```

Python 的错误异常系统允许在一处捕获错误，并在另一处延迟处理。然而，在 Python MPI 程序中，及时处理异常尤为重要。如果在关键的 MPI 通信操作之前发生错误，而错误处理被延迟，程序可能会跳过这些 MPI 操作。这很容易导致死锁和 MPI 程序挂起。MPI 守护进程无法终止 MPI 执行，除非某些工作进程退出或崩溃。为了优雅地终止 Python MPI 程序，可能需要为通信操作添加额外的错误检查，并在错误处理代码中手动调用 `comm.Abort`，如第 (1) 行所示。

可以使用以下命令启动此 MPI Python 程序：

```bash
$ mpirun -n 8 --host node1,node2 python get_j_mpi.py
```

此命令指定 8 个 MPI 进程平均分配在两个节点上，这两个节点由主机名 `node1` 和 `node2` 标识。所有 8 个进程将执行相同的 Python 程序 `get_j_mpi.py`。

#### 10.9.3 将 MPI 集成到串行程序中

在许多情况下，我们只需要并行化少数计算密集型函数，这些函数仅占串行程序的一小部分。SPMD 设计要求从程序开始就仔细规划并行算法。这种方法可能会使程序不必要地复杂化，尤其是在涉及共享资源的领域，例如 I/O 操作。

为了简化串行程序中的 MPI 并行计算，`mpi4py` 提供了 `mpi4py.futures.MPIPoolExecutor` 类。该类提供的功能类似于 `ProcessPoolExecutor`。然而，截至 `mpi4py` 版本 3.1，`MPIPoolExecutor` 仅限于节点内 MPI 并行。

通过应用多程序多数据（MPMD）模型，我们可以在串行程序中实现节点间 MPI 并行化。在此方法中（图 10.5），MPI 主进程作为单个进程运行串行程序，而其余 MPI 进程则充当守护进程，待命执行任务。这些任务包括要执行的数据和函数实例。当到达并行会话时，主进程将数据和函数分发给工作进程，进行并行计算。当守护工作进程接收到任务时，它会解码函数并执行计算。因此，MPI程序能够执行主进程发送的任何并行任务，而不仅仅是预定义的SPMD代码。

**图 10.5**
使用MPI多程序多数据（MPMD）执行器并行执行串行程序。

要实现守护工作进程，应考虑以下技术方面：

1.  守护工作进程必须运行一个无限循环，以持续接收主进程发送的任务。
2.  守护工作进程需要一种机制来退出无限循环。这可以通过接收主进程发送的特定终止信号来实现。
3.  任务（包括数据和函数）应进行适当的序列化以进行网络通信。`mpi4py`利用Python内置的`pickle`模块进行对象序列化。然而，某些函数（如闭包）无法被序列化。遇到此类问题时，可以使用`cloudpickle`来序列化复杂对象。
4.  为避免消息意外混合，应在`send`和`recv`函数中使用唯一的通信标签。

下面的代码展示了如何在文件`mpi_worker.py`中实现一个简单的守护工作进程。

```python
from mpi4py.MPI import COMM_WORLD as comm
TAG = 92815
def wait():
    assert comm.rank != 0
    func = None
    while True:
        label, args = comm.recv(tag=TAG)
        match label:
            case 'Terminate': return
            case 'Func': func = args
            case 'Args':
                result = func(*args)
                comm.send(result, dest=0, tag=TAG)

if __name__ == '__main__':
    wait()
```

在主进程中，我们可以实现几个辅助函数来增强功能。例如，我们可以创建一个MPI版本的`map`函数。

```python
import itertools
from mpi4py.MPI import COMM_WORLD as comm

size = comm.Get_size()
workers = range(1, size)
TAG = 92815

if comm.rank == 0:
    import atexit
    from time import sleep

    def wait_all(requests, timeout=None):
        if timeout is None:
            return [req.wait() for req in requests]

        if not all(req.test() for req in requests):
            elapsed, interval = 0, 0.1
            while elapsed < timeout:
                sleep(interval)
                if all(req.test() for req in requests):
                    break
                elapsed += interval
            else:
                print('Response from receivers timeout')
                comm.Abort()
                raise TimeoutError
        return [req.wait() for req in requests]

    def shutdown():
        reqs = [comm.isend(('Terminate', None), i, tag=TAG)
                for i in workers]
        wait_all(reqs, timeout=0.5)

    atexit.register(shutdown)

    def _build_chunks(iterable):  # (2)
        iterable = iter(iterable)
        while True:
            chunk = list(itertools.islice(iterable, size))  # (3)
            if not chunk:
                return
            yield chunk

    def map(func, *iterables):  # (4)
        assert comm.rank == 0
        for i in workers:
            comm.send(('Func', func), dest=i, tag=TAG)
        results = []
        for args_list in _build_chunks(zip(*iterables)):
            reqs = [comm.isend(('Args', args), i, tag=TAG)  # (5)
                    for args, i in zip(args_list[1:], workers)]
            reqs = wait_all(reqs, timeout=0.5)
            results.append(func(*args_list[0]))
            for i in workers[:len(reqs)]:
                results.append(comm.recv(source=i, tag=TAG))
        return results
```

在map函数中，我们可能需要将任务（由第(4)行的`iterables`表示）划分为更小的批次进行处理。第(2)行的生成器`_build_chunks`旨在根据可用的MPI进程数量重新组织任务。这是通过第(3)行的`itertools.islice`函数实现的，该函数在每次生成器被调用时从任务列表中选择前`comm.size`个任务。因此，任务以与MPI进程数量一致的方式进行分配，确保工作负载均衡。

如第(5)行所示，调用非阻塞函数`MPI.isend`来分发任务。由于在MPI数据传输期间会释放Python GIL，此方法允许多个通信操作重叠。非阻塞函数返回一个`MPI.Request`对象。我们可以使用其`.test`方法来检查发送或接收操作是否已完成。确保在进行后续操作之前完成所有非阻塞发送操作非常重要。这种同步是通过`wait_all`函数实现的。作为网络通信的经验法则，应始终应用超时机制。为避免MPI操作中的死锁，如第(1)行所示，`wait_all`会定期检查数据传输状态，直到达到超时时间。

任务使用MPI点对点操作进行分发。此选项对于传输具有大参数的任务效率低下。在这种情况下，我们可以考虑将数据密集型传输移至自定义函数`func`内部。通过这样做，当工作进程执行自定义函数时，可以利用集合通信操作来高效传输大型数据集。

为了优雅地终止工作进程，我们实现了一个`shutdown`函数并将其注册到`atexit`模块。此函数负责在主进程退出时向所有工作进程发送终止请求。虽然MPI驱动程序可以使用`SIGTERM`和`SIGKILL`信号来终止工作进程，但这种方法可能会导致资源释放不当。例如，未刷新或关闭的文件可能会丢失其内容。为防止终止阶段的死锁，我们使用非阻塞方法发送终止请求，然后执行带有超时的`wait_all`操作。

MPI版本的map函数可以集成到串行程序中。以函数`get_j`为例，我们可以如下实现`get_j_mpi_map.py`模块。

```python
import itertools
import numpy as np
import mpi_map

def compute_eri(i, n):
    # Mimic the function to compute ERIs
    np.random.seed(i)
    return np.random.rand(n,n,n)

def get_j_task(i, dm):
    n = dm.shape[0]
    return np.einsum('jkl,j->kl', compute_eri(i, n), dm[:,i])

def get_j(dm):
    n = dm.shape[0]
    output = mpi_map.map(get_j_task, range(n), itertools.repeat(dm, n))
    jmat = sum(output)
    return jmat
```

此模块可以在顺序程序中作为常规Python模块使用。

```python
import numpy as np
import get_j_mpi_map

n = 25
dm = np.identity(n)
out = get_j_mpi_map.get_j(dm)
print(out.shape)
```

执行此Python程序时，我们使用MPMD风格的命令来启动进程。不同的程序使用分隔符“:”分隔，如下所示：

```
$ mpirun -n 1 python run.py : -n 7 python mpi_worker.py
```

在MPMD中，程序在`mpirun`命令中指定的顺序至关重要。为确保MPI `COMM_WORLD`中的rank 0被分配给串行程序，必须首先指定串行程序。

基于MPMD方法，可以实现额外的并行功能，例如日志系统和错误处理机制。如果您有兴趣进一步探索这些概念，Python包`schwimmbad` [14]中提供了这些技术的实际示例。

#### 10.9.4 共享内存

在10.6节研究`multiprocessing`模块时，我们介绍了用于数据传输的共享内存，因为它效率很高。自然地，人们可能会考虑如何在MPI程序中利用共享内存来提高数据传输效率。

需要注意的是，MPI标准中的术语*共享内存*与`multiprocessing`上下文中使用的术语不同。在MPI标准中，共享内存被称为全局内存，这与单边通信模型（也称为远程内存访问（RMA）模型）[15]一致。该模型旨在简化跨节点的内存管理并降低数据访问延迟。`mpi4py`库提供了`Win`类来管理RMA，它充当通信处理器，类似于双边通信API中的`COMM_WORLD`通信器。`Win`类中的`Get`、`Put`和`Accumulate`等方法的使用方式类似于MPI RMA的C API。MPI RMA的使用在各种MPI文献中有记载，例如Rauber和Rünger的著作*Parallel Programming: for Multicore and Cluster Systems* [12]。然而，对此主题的详细讨论超出了我们当前文本的范围。

如果目标是使用共享内存提高同一节点内数据交换的效率，我们可以考虑以下三种场景及其相应的解决方案：

-   通过MPI后端进行优化。某些MPI实现（如Open MPI）会自动优化驻留在同一节点上的进程之间的通信[16]。这些库能够检测是否可以使用共享内存，然后相应地调整数据传输操作。如果打算以这种方式使用共享内存，则无需修改MPI程序。
-   手动管理节点内通信。这种方法类似于MPI进程处理文件操作的策略。在每个节点上，我们可以为每个共享内存对象操作一个共享内存文件。通过调用`comm.Split_type(MPI.COMM_TYPE_SHARED)`函数，进程被重新组织分组，创建节点内通信器。对于每个节点内通信器，可以实现特定代码，使用 Python 的 `mmap` 模块或 `multiprocessing.SharedMemory` 类来手动处理共享内存。

- MPI 与 X 混合方法。这里的 X 代表任何节点内并行化技术，例如 OpenMP、`ThreadPoolExecutor`、`ProcessPoolExecutor`。在这种混合方法中，MPI 专门用于节点间通信，而节点内并行性则由另一种技术管理。这种安排可以更有效地利用节点内的内存资源，因为并行化由最适合节点内场景的方法处理。

### 总结

在本章中，我们简要讨论了并行计算技术。我们展示了如何在并行计算程序中利用多线程、异步编程、多进程、OpenMP 和 MPI 并行性。我们还讨论了并行计算中与数据通信和同步相关的问题。我们的讨论涵盖了线程间和进程间同步、生产者-消费者模型、流水线执行器以及进程间通信中的数据交换方法。

Python 提供了 `threading` 模块和 `ThreadPoolExecutor` 用于多线程并行。`ThreadPoolExecutor` 提供了非常有用的 API，它几乎可以完全替代在多线程并行化中使用 `threading` 模块。为了克服 Python 全局解释器锁（GIL）对多线程效率的影响，可以使用 `multiprocessing` 模块或 `ProcessPoolExecutor` 来实现多进程并行。`ProcessPoolExecutor` 具有与 `ThreadPoolExecutor` 类似的 API，使用方便。然而，它不能像 `ThreadPoolExecutor` 替代 `threading` 模块那样完全替代标准的 `multiprocessing` 库。由于写时复制技术，`multiprocessing` 在数据传输方面更高效、更健壮。当我们需要进一步使用更多节点来并行化 Python 程序时，除了第 7 章介绍的分布式作业执行器外，`mpi4py` 包可以帮助我们利用 MPI 库实现跨节点并行。通过利用 Python 的动态语言特性以及 MPI MPMD（多程序多数据）范式，我们可以将 MPI 集成到串行程序中。这种集成创造了一种新的方法，超越传统的 MPI SPMD（单程序多数据）框架来利用 MPI 并行性。

数据通信是一个复杂的技术挑战。进程间数据传输的常见解决方案包括管道、套接字、共享内存、MPI、RPC（远程过程调用）和消息队列。在传输小型 NumPy 数组时，管道和套接字表现出较低的延迟。然而，对于在同一节点内传输较大的数组，管道和套接字开销很高，而共享内存提供了最佳性能。

跨工作进程的同步是并行计算程序中的另一个挑战。当不同的工作进程需要同时访问相同的资源时，必须考虑潜在的竞态条件或读取前写入错误。Python 提供了几种同步原语，如互斥锁、事件和条件变量来处理这些问题。然而，使用这些同步原语会使程序变得复杂且难以维护。在许多情况下，生产者-消费者模型可以简化并行程序中的数据通信方法，并避免使用同步原语。此外，生产者-消费者模型可以充当任务调度器，帮助平衡并行计算中的计算负载。基于生产者-消费者方法，我们引入了一个流水线执行器来并行执行更复杂的任务。

### 参考文献

- [1] Wikipedia Contributors, False sharing, https://en.wikipedia.org/wiki/False_sharing, 2024.
- [2] U. Drepper, What every programmer should know about memory, https://people.freebsd.org/~lstewart/articles/cpumemory.pdf, Nov. 2007.
- [3] Python Software Foundation, Python frequently asked questions - what kinds of global value mutation are thread-safe?, https://docs.python.org/3/faq/library.html#what-kinds-of-global-value-mutation-are-thread-safe, 2024.
- [4] Python Software Foundation, The Python standard library: asyncio - asynchronous I/O, https://docs.python.org/3/library/asyncio.html, 2024.
- [5] Python Software Foundation, multiprocessing - programming guidelines, https://docs.python.org/3/library/multiprocessing.html#programming-guidelines, 2024.
- [6] Python Software Foundation, multiprocessing - sharing state between processes, https://docs.python.org/3/library/multiprocessing.html#sharing-state-between-processes, 2024.
- [7] Wikipedia Contributors, Inter-process communication, https://en.wikipedia.org/wiki/Inter-process_communication, 2024.
- [8] M. Kerrisk, queue(7) — Linux manual page, https://man7.org/linux/man-pages/man7/queue.7.html, 2024.
- [9] OpenMP Architecture Review Board, OpenMP API specification: environment variables, https://www.openmp.org/spec-html/5.0/openmpch6.html#openmpse50.html, 2020.
- [10] Joblib, threadpoolctl: thread-pool controls, https://github.com/joblib/threadpoolctl, 2024.
- [11] L. Dalcin, Y.-L.L. Fang, mpi4py: status update after 12 years of development, Computing in Science & Engineering 23 (4) (2021) 47–54, https://doi.org/10.1109/MCSE.2021.3083216.
- [12] T. Rauber, G. Rünger, Parallel Programming: for Multicore and Cluster Systems, 1st edition, Springer Publishing Company, Incorporated, 2010.
- [13] L. Dalcin, MPI for Python tutorial, https://mpi4py.readthedocs.io/en/stable/tutorial.html, 2024.
- [14] A.M. Price-Whelan, D. Foreman-Mackey, schwimmbad: a uniform interface to parallel processing pools in Python, The Journal of Open Source Software 2 (17) (2017) 357, https://doi.org/10.21105/joss.00357.
- [15] L. Dalcin, MPI for Python - one-sided communications, https://mpi4py.readthedocs.io/en/stable/overview.html#one-sided-communications, 2024.
- [16] Open MPI Development Team Faq, Tuning the run-time characteristics of MPI shared memory communications, https://www.open-mpi.org/faq/?category=sm, 2024.

# 第 11 章
## GPU 编程

图形处理单元（GPU）配备数千个核心，使其能够并行执行任务。这种架构使 GPU 能够实现低成本、高吞吐量的计算能力。当应用于浮点密集型应用（如线性代数程序）时，GPU 可以显著超越 CPU。使用 GPU 进行数据并行化是增强量子化学应用性能的一个有吸引力的选择。

我们如何在 Python 程序中启用 GPU 加速？如果 GPU 运行时环境配置得当，支持 GPU 的 Python 包（如 PyTorch、CuPy 和 JAX）通常易于使用。然而，要充分利用 GPU 硬件的计算能力，需要对 GPU 架构、运行时、硬件规格和 CUDA 编程模型有更深入的理解。

本章提供了将 GPU 计算集成到 Python 应用程序中的指南，重点关注：

- 如何将基于 NumPy 的程序逐步转换为 GPU 程序？
- 如何在 Python 层面利用特殊的 GPU 特性（如固定内存和异步计算）来加速 GPU 计算？
- 如果遇到 GPU 硬件利用率低或缺少所需功能的情况，如何在 Python 中自定义 GPU 内核并启动内核？

在讨论这些技术流程时，介绍了几个包和技术。

### 11.1 配置 GPU 运行时环境

GPU 硬件的快速发展导致了各种 GPU 编程工具包的出现。这些工具包的不当组合可能会导致兼容性问题。因此，为 Python 应用程序配置 GPU 运行时环境成为一项复杂的任务。

与普通 Python 应用程序不同，仅靠 Conda 包或 Python wheel 不足以管理 GPU 应用程序。在运行 GPU 应用程序时，GPU 硬件规格和运行时配置可能对用户不完全透明。

## 选择 CUDA 版本

通常，推荐使用最新版本的 CUDA，因为它提供了最佳的兼容性并支持更广泛的 Nvidia GPU 产品。然而，在某些情况下，使用较旧版本的 CUDA 可能是必要的。例如，某些库可能尚未发布与最新 CUDA 版本兼容的二进制文件。

安装 CUDA 工具包的过程在 Nvidia 官方文档 [4] 中有详细说明，此处不再重复。在云中运行 GPU 实例时，云服务提供商可能会提供预装了多个 CUDA 版本的 Linux 操作系统。例如，AWS 云提供的深度学习镜像同时包含 CUDA 11 和 CUDA 12，并将 CUDA 12 设置为默认环境。要切换到另一个版本，我们可以修改 `PATH` 和 `LD_LIBRARY_PATH` 环境变量。

```
$ export PATH=/usr/local/cuda-12.0/bin:${PATH}
$ export LD_LIBRARY_PATH=/usr/local/cuda-12.0/lib64:${LD_LIBRARY_PATH}
```

或者，我们可以修改默认 CUDA 安装位置 `/usr/local/cuda` 的符号链接 [5]：

```
$ sudo ln -fs /usr/local/cuda-12.0 /usr/local/cuda
```

## 为 Docker 容器配置运行时环境

Python 应用程序通常在 Docker 容器内执行。然而，仅仅使用默认的 Docker 命令启动支持 CUDA 的镜像并不能正确加载 CUDA 运行时。要在容器内运行 CUDA 应用程序，需要 Nvidia Container Toolkit [6]。安装此工具包后，CUDA 运行时环境将集成到 Docker 配置文件 `/etc/docker/daemon.json` 中，如下例所示：

```
{
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    }
}
```

要使用 CUDA 运行时，我们可以指定 `--runtime` 选项：

```
docker run --runtime=nvidia
```

如果您在云中使用 GPU 实例，Docker 所需的 CUDA 运行时可能已经预装在虚拟机的镜像中。要确认 Docker 的 CUDA 运行时工具包是否已启用，您可以检查以下可执行文件是否存在：

```
$ which nvidia-container-toolkit
```

## 检查计算能力

GPU 应用程序可以设计为针对多个 *计算能力* 类别，从而为每个类别包含可执行指令。然而，这种策略可能会显著增加程序大小。为了减小程序大小，一些 GPU 应用程序仅针对特定 GPU 硬件或必要的计算能力进行编译。在执行预编译的 GPU 应用程序时，必须确保硬件支持所需的计算能力 [2]。可以使用以下命令列出 CUDA 库中支持的 PTX 文件 [7]：

```
$ cuobjdump --all-fatbin /path/to/library.so
```

## 选择合适的软件版本

由于 CUDA 版本和计算能力的多样性，一些 Python GPU 应用程序被打包为多个版本以适应不同的运行时环境。用户应选择最符合其系统规格的版本。例如，本章讨论的库，如 PyTorch [8]、CuPy [9] 和 JAX [10]，都提供多个 CUDA 后端供安装。

### 11.2 架构无关优化

在 Python 科学应用中，当执行大量线性代数运算时，性能可以从 GPU 的计算能力中显著受益。在 CPU 平台上，这些运算通常使用 NumPy 和 SciPy 库开发。为了优化性能，第一步是重写 NumPy 函数或重构所需的代码块，以整合能够利用 GPU 硬件的函数。在此阶段，无需考虑特定的 GPU 架构。一个实用的策略是利用 CuPy、PyTorch 或 JAX 等库，它们可以作为现有 NumPy/SciPy 代码的直接替代品。

为了说明这个过程，让我们回顾第 10 章中介绍的 `get_j` 函数。这个函数可以简单地使用 `einsum` 函数计算。然而，为了演示每个 Python GPU 包的功能以及 GPU 应用程序的优化过程，我们在此示例中特意避免使用 `einsum`。

```
def get_j(eri, dm):
    '''Perform einsum("ijkl,ji->kl", eri, dm)'''
    n = dm.shape[0]
    output = np.zeros((n, n))
    for k in range(n):
        for l in range(n):
            for i in range(n):
                for j in range(n):
                    output[k,l] += eri[i,j,k,l] * dm[j,i]
    return output
```

请注意，对此函数使用 GPU 计算可能不会带来显著的性能提升。在这种情况下，瓶颈是主机与 GPU 设备之间的数据传输，这限制了 GPU 的计算能力。

#### 11.2.1 CuPy

从基于 NumPy 的程序过渡到使用 CuPy 的程序非常简单。CuPy 提供了 NumPy 中的大部分功能。有关 CuPy API 及其对应 NumPy API 的详细比较，可以参考 CuPy 文档 [11,12]。在大多数情况下，我们只需将模块名称从 `numpy` 更改为 `cupy`，例如

```
np.dot -> cupy.dot
np.zeros -> cupy.zeros
np.stack -> cupy.stack
np.transpose -> cupy.transpose
```

CuPy 和 NumPy 之间一个显著的 API 差异 [12] 是归约函数（如 `cupy.count_nonzero`、`cupy.sum`、`cupy.max` 和 `cupy.argmax`）的返回类型。当调用 NumPy 归约函数时，它返回一个标量，而 CuPy 的等效函数返回一个零维数组。当将 CuPy 代码与 NumPy 代码混合使用时，这种差异可能会导致兼容性问题，主要是由于标量和零维数组之间的差异，如第 2 章第 2.2.2 节所述。这不是 CuPy 的缺陷。相反，这是一种有意的设计选择，旨在减少 CPU 和 GPU 之间同步的开销。CPU 和 GPU 可以异步执行计算。当归约结果用作 CPU 上计算的标量时，需要将它们从 GPU 同步到 CPU。这种同步会阻塞 CPU 或 GPU 的执行。通常，这些归约结果用作 GPU 上后续张量运算的中间数据。CuPy 的零维数组不会影响 GPU 上的这些计算。

让我们以 `get_j` 函数为例，说明从 NumPy 转换到 CuPy 的过程。在基于 CuPy 的程序中，我们需要管理数组数据的位置。为确保数据驻留在设备（GPU）内存中，我们可以使用函数 `cupy.asarray()`。类似地，`cupy.asnumpy()` 函数允许将数据传回主机（CPU）内存。除了这些更改外，算法和代码结构与 CPU 版本基本相同。

```
import cupy as cp
def get_j(eri, dm):
    n = dm.shape[0]
    eri = cp.asarray(eri)  # Transfer to memory on GPU
    dm = cp.asarray(dm)
    output = cp.zeros((n, n))
    for k in range(n):
        for l in range(n):
            for i in range(n):
                for j in range(n):
                    output[k,l] += eri[i,j,k,l] * dm[j,i]
    return cp.asnumpy(output)
```

# 第11章 GPU编程

在使用CuPy时，你可能会遇到一些在基于NumPy的程序中不存在的问题：

- *内存管理。* 为了最小化GPU上内存分配和初始化的开销，CuPy使用*内存池*来管理GPU设备上的内存。当一个CuPy数组对象被删除时，CuPy不会立即释放该数组的内存。相反，内存被保留在内存池中以供重用，这有助于CuPy减少内存分配的开销。内存池仅在现有内存池无法容纳新数组时才会扩展。在某些情况下，即使`nvidia-smi`命令显示有足够的空闲GPU内存，你在创建新的CuPy数组对象时也可能遇到`OutOfMemoryError`。为了解决这个问题，你可能需要使用以下方法手动调整内存池的大小[13]

```
cupy.get_default_memory_pool().set_limit()
```

一旦内存池扩展，它不会自动收缩。因此，程序可能占用比实际需要更多的GPU内存。为了解决这个问题，你可以调用

```
cupy.get_default_memory_pool().free_all_blocks()
```

来释放未使用的内存块并减小内存池大小。

- *异步执行。* 除了少数数据传输函数（如`cupy.asarray()`和`cupy.asnumpy()`）外，CuPy库中的大多数函数都是异步执行的。当调用CuPy函数时，它会被添加到一个队列中以在GPU上执行。然后控制流立即返回到Python解释器以处理下一条语句。这种异步执行可能会误导Python分析器。Python分析器通常记录在CPU上执行的每个Python语句的持续时间。它们只捕获CuPy函数将作业提交给GPU设备所需的时间，而不是GPU本身的执行时间。因此，CPU分析器报告的计时数据对于CuPy函数是不可靠的。为了解决这个问题，CuPy开发了一个分析器模块。该模块引入了`cupyx.profiler.benchmark()`和`cupyx.profiler.profile()`方法来测量涉及GPU操作的Python函数或代码段的计时[14]。通常，CuPy中的分析器工具功能有限，不如传统的Python分析工具全面。

#### 11.2.2 PyTorch

PyTorch张量对象和API与NumPy高度相似，允许大多数NumPy函数被其PyTorch对应物无缝替换。然而，与CuPy和NumPy之间的相似性相比，PyTorch API表现出更多差异。以下是使用PyTorch替换NumPy时常见的一些不兼容性问题：

### 11.2 架构无关优化

- PyTorch缺少NumPy中的某些函数，例如`np.array_equal`和`np.append`函数。
- 除非明确配置了`torch.set_default_tensor_type`函数，否则PyTorch中张量对象的默认数据类型是`float32`，而NumPy中的默认数据类型是`float64`。例如，`torch.zeros(5)`、`torch.rand(5)`和`torch.as_tensor([1., 2., 3.])`等函数默认都生成`float32`张量。
- 当有多个索引适用时，NumPy函数使用关键字`axis`来指定要操作张量的哪个索引。PyTorch中对应的关键词参数是`dim`。
- 一些PyTorch函数与其NumPy对应物具有不同的函数签名。例如，`np.unique`和`torch.unique`遵循不同的返回值约定[15]。在程序中直接用`torch.unique`替换`np.unique`可能会导致意外结果。

没有像CuPy那样全面的文档来跟踪PyTorch和NumPy API之间的所有差异。建议在将任何NumPy函数替换为PyTorch等效函数之前，查阅PyTorch文档以确保兼容性。除了这一步之外，将CPU程序转换为其PyTorch版本可以采用与之前用CuPy演示的类似方法来完成。

以`get_j`函数为例。要使用PyTorch，我们首先需要设置默认数据类型。接下来，我们添加主机和设备之间数据传输的语句。将数据传输到GPU内存可以使用`torch.as_tensor`函数完成。在此函数中包含关键字`device='cuda'`非常重要，因为PyTorch默认在主机内存中创建Tensor对象。或者，我们可以使用`torch.from_numpy`函数将NumPy数组转换为Tensor对象，然后调用通用转换方法`to`将数据传输到GPU。

```python
import torch
torch.set_default_tensor_type(torch.float64)
def get_j(eri, dm):
    n = dm.shape[0]
    eri = torch.as_tensor(eri, device='cuda')  # Transfer to GPU
    dm = torch.as_tensor(dm, device='cuda')
    output = torch.zeros((n, n), device='cuda')
    for k in range(n):
        for l in range(n):
            for i in range(n):
                for j in range(n):
                    output[k,l] += eri[i,j,k,l] * dm[j,i]
    return output.to(device='cpu').numpy()
```

与CuPy库类似，为了减少内存分配的开销，PyTorch也会缓存和重用为GPU设备上创建的张量对象分配的内存。但是，该库不会自动释放缓存的内存。你还需要手动释放未使用的内存块[16]。

#### 11.2.3 JAX

JAX库包含一个模块`jax.numpy`，它紧密遵循NumPy API。JAX采用的设计和数据操作方法与NumPy有显著不同。直接将程序从NumPy翻译到JAX可能会导致性能显著下降。使用JAX的高效实现通常需要对原始程序进行大量修改。

JAX在逐元素操作方面速度较慢。首选方法是使用面向向量的编码风格。官方文档*How to Think in JAX*[17]提供了一个指南，帮助我们更好地理解JAX编码风格。前面章节中介绍的`get_j`实现不适用于JAX。我们可以使用NumPy ufuncs和广播规则来执行向量化操作。在消除显式迭代后，我们可以应用JAX JIT编译将计算卸载到GPU设备。

```python
import jax.numpy as jnp
jax.config.update('jax_enable_x64', True)
@jax.jit
def get_j(eri, dm):
    return (eri.transpose(2, 3, 1, 0) * dm).sum(axis=(2, 3))
```

请注意，JAX函数默认使用`float32`数据类型，与PyTorch类似。要使用`float64`精度，我们必须使用以下语句配置库

```
jax.config.update('jax_enable_x64', True)
```

来更改默认数据类型。

### 11.3 架构感知优化

在上一节中，我们只是简单地将NumPy函数替换为GPU加速的等效函数。然而，没有考虑GPU架构的具体特征。某些与GPU架构相关的优化技术可以在不需要访问C++程序中的CUDA API的情况下使用。这些功能可以通过CuPy和PyTorch等库提供的Python API访问。本节将重点介绍CuPy中固定内存和GPU流的使用。虽然PyTorch的API略有不同，但底层原理是相似的。

#### 11.3.1 固定内存

固定内存，也称为页面锁定内存，是一种不能被操作系统分页到磁盘的内存类型。在数据传输中使用固定内存可以提高数据传输性能。

通常，程序中使用的内存是可分页的。但是，GPU无法直接访问可分页主机内存中的数据。当数据从可分页主机内存传输到设备内存时，数据移动分两个阶段进行。首先，数据从可分页内存复制到页面锁定缓冲区，然后从缓冲区传输到设备。CPU参与了这个两步数据传输过程，特别是在可分页内存和页面锁定内存之间移动数据的步骤。如果主机上的数据从一开始就在固定内存中创建，则可以跳过此步骤。这消除了与CPU上内存管理相关的延迟和开销[18]。

CuPy在`cupy.cuda.pinned_memory`模块中提供了几个操作固定内存的函数。为了更无缝地与NumPy集成，CuPy还在`cupyx`包中提供了高级API来创建由固定内存支持的NumPy数组。`cupyx`中一些常用的API包括

- cupyx.empty_pinned
- cupyx.empty_like_pinned
- cupyx.zeros_pinned
- cupyx.zeros_like_pinned

请注意，这些函数的输出是NumPy数组，而不是GPU上的CuPy数组。我们可以使用这些函数在固定内存中创建NumPy数组缓冲区，并使用`out`关键字参数将它们传递给NumPy函数。然后NumPy函数直接将数据写入固定内存。

例如，我们传递给`get_j`函数的`eri`张量可以在固定内存上初始化。

```python
import cupy as cp
import cupyx
pinned_buffer = cupyx.empty_pinned((n,n,n,n))
rng = np.random.default_rng()
eri_cpu = rng.random((n, n, n, n), out=pinned_buffer)

# host to device transfer
eri_gpu = cp.empty_like(eri_cpu)
eri_gpu.set(eri_cpu)
output = get_j(eri_gpu, dm)
```

在这个例子中，我们使用随机数生成器`rng`的`random()`方法来填充`pinned_buffer`。接下来，我们在GPU上创建所需大小的CuPy数组，并使用`.set()`方法将数据从固定内存传输到设备。

## 458 第11章 GPU编程

创建空数组并调用`.set()`方法的这两行代码可能看起来不够简洁，但它们对于利用固定内存至关重要。我们无法通过使用`cupy.asarray(eri_cpu)`之类的函数来简化这个过程，将CuPy数组的创建和数据传输合并为一个步骤。这是因为`cupy.asarray`函数是一个异步操作。在数据传输完成之前，数据可能已经被写入输入数组。为了避免这些异步操作中潜在的竞态条件，*CuPy总是在`cupy.asarray`函数内部创建输入NumPy数组的一个副本*，即使使用了固定内存也是如此。这会引入数据传输的开销。

要将数据从设备传输到固定内存，我们可以创建一个固定缓冲区，并利用CuPy数组对象的`.get()`方法，使用`out`关键字选项来指定数据的目标位置。

```
output_cpu = output.get(out=cupy.empty_pinned((n, n)))
```

固定内存的用途不仅限于优化数据传输。例如，它是异步数据传输和零拷贝技术的前提条件，后者允许GPU直接访问主机内存的地址。然而，使用固定内存也有一定的缺点。固定内存始终驻留在物理内存中，这可能会减少其他应用程序可用的分页内存。此外，固定系统内存是一个资源密集型操作，比常规的系统内存分配成本更高。在传输小型数组时，使用固定内存是没有必要的。

#### 11.3.2 CUDA流

GPU流是一个由GPU执行的操作队列。GPU可以并行执行多个流，从而实现多个操作的并发执行。使用GPU流可以更有效地利用GPU。使用GPU流的一个常见场景是计算和数据传输的重叠，这可以减少总体执行时间。

CUDA使用一个默认流运行，称为NULL流。GPU上的所有处理器都执行在此流中排队的任务。CuPy函数在标准行为下使用NULL流，导致整个GPU执行同一组指令。要管理多个GPU流，可以使用`cupy.cuda.stream`模块。例如，可以创建一个专用流来处理异步数据传输。关于异步数据传输有几个关键点：

- 主机内存必须分配为固定内存，这是异步传输的要求[19]。
- 在调用相应流的`synchronize`方法之前，应避免修改固定内存的内容。
- 通过非默认流传输的数据可能无法立即被默认（NULL）流访问。为确保数据已准备好供默认流处理，请在默认流上访问数据之前，在非默认流上调用`synchronize`方法。

让我们以将巨大的eri张量从主机传输到设备为例。以下代码片段说明了异步数据传输的过程：

```
pinned_buffer = cupyx.empty_pinned((n,n,n,n))
rng = np.random.default_rng()
eri_cpu = rng.random((n, n, n, n), out=pinned_buffer)

sm = cp.cuda.stream.Stream(non_blocking=True)
eri_gpu = cp.empty_like(eri_cpu)
eri_gpu.set(eri_cpu, stream=sm)
...
sm.synchronize()                                # (1)
output = get_j(eri_gpu, dm)
```

这里，创建了一个设置为`non_blocking=True`的新流。这允许该流与默认流异步运行。CuPy函数可以通过将新流分配给`stream`关键字参数来配置使用这个新流。在此示例中，数据传输被放置在新流上，而`get_j`的计算被放置在默认流上。如果两个流并发执行，默认流可能会尝试访问尚未填充所需数据的内存地址，导致写前读错误。为确保缓冲区中的数据已就绪，如第(1)行所示，在继续执行`get_j`函数之前，新流已同步。

或者，我们可以使用`Stream`类提供的上下文管理器来管理流的执行。在`Stream`上下文中，我们不需要为CuPy函数指定stream关键字。除非CuPy函数被显式关联到不同的流对象，否则它们将在新流上执行。

```
with cp.cuda.stream.Stream(non_blocking=True) as sm:
    eri_gpu = cp.empty_like(eri_cpu)
    eri_gpu.set(eri_cpu)
    output = get_j(eri_gpu, dm)
sm.synchronize()
```

在此代码示例中，`get_j`函数在新创建的流的上下文中被调用。`get_j`内的函数与其他两个CuPy操作一样，被加入到新流中。同一流中的函数按顺序执行。

需要注意的是，上下文管理器的作用仅仅是设置默认流。它不会阻塞其他流的执行，也不会在退出上下文管理器时自动同步。为避免新流与默认流之间潜在的竞态条件或冲突，建议在退出上下文管理器后显式发出`synchronize()`命令。

如前所述，大多数CuPy函数是异步运行的，这可能导致GPU程序的计时和性能分析不准确。要获得特定函数的精确计时测量，可以通过调用NULL流上的`.synchronize()`方法（可通过`cupy.cuda.Stream.null.synchronize`访问）来强制同步。这确保了所有先前的异步操作都已完成。

### 11.4 Python中的自定义GPU内核

如果我们需要实现CuPy或任何现有库中不可用的功能，就需要自定义GPU内核。本质上，与自定义内核相关的两个主要考虑因素是：

- 如何设计内核以实现最佳性能？
- 如何将自定义内核嵌入到Python程序中？

要在Python中开发和嵌入自定义内核，有几种选择，包括：Numba [20]、CuPy RawKernel [21]、PyCUDA [22,23]、CUDA-Python [24]和ctypes。每种方法都提供了不同级别的抽象来集成CUDA编程能力。

Numba提供了一种高度Python化的方法，将Python代码转换为GPU内核。它允许用户在不需要深入了解CUDA编程模型或GPU架构的情况下编写GPU程序。

CuPy自定义内核，以及PyCUDA和CUDA-Python，允许用户将原始CUDA源代码集成到Python中，同时抽象掉运行时配置的复杂性。这些工具需要对CUDA C++编程模型有一定的理解。

`ctypes`模块可以与原生CUDA C++项目结合使用。这种组合为GPU功能和性能提供了最大的灵活性和潜力。然而，使用`ctypes`模块需要对GPU编程工具包有更深入的理解，并且需要更多的努力来维护C++后端和Python接口。

在探索自定义CUDA内核之前，我们想强调的是，在许多场景中，应用程序的瓶颈在于主机和设备之间的数据交换，或者GPU板载内存的带宽。开发自定义内核不一定能提高性能。只要性能损失是可以接受的，使用CuPy或PyTorch函数的纯Python实现仍然是一个不错的选择。它们比自定义内核更容易维护。

#### 11.4.1 CUDA代码中的内核

如图11.1所示的GPU并行化模型被组织成一个由网格、块和线程组成的层次结构。网格是块的集合，

## 11.4.1 CUDA内核设计与优化

执行相同的内核代码。在每个块内，一组线程运行相同的指令，每个线程操作不同的数据元素。

![GPU并行化模型：由网格、块和线程组成的层次结构](img/74e895dd743e9154cc4757af34beb267_469_0.png)

**图 11.1**
GPU并行化模型：由网格、块和线程组成的层次结构。

本质上，实现一个GPU内核是将数据并行问题映射到GPU并行模型的任务。这里，我们将简要讨论`get_j`函数的CUDA代码设计和优化。这个CUDA内核稍后将集成到Python代码中。如果您对GPU架构和优化方法的细节感兴趣，官方手册《CUDA C Programming Guide》[25]和教科书，如《CUDA by Example: An Introduction to General-Purpose GPU Programming》[26]是优秀的资源，全面涵盖了GPU编程概念。

我们的初始版本源自第11.2节中介绍的CPU代码。在这个版本中，循环索引`i`和`j`被映射到CUDA线程。高维数组用一维数组表示，其寻址从多维格式转换而来。这是在CUDA内核中处理多维数组的常用技术。确保Python端数组的连续性至关重要。

```c
#include <cuda_runtime.h>
__global__ void _kernel_v1(double *output, double *eri, double *dm, int n)
{
    size_t ij = blockIdx.x * blockDim.x + threadIdx.x;
    size_t nn = n * n;
    if (ij > nn) return;
    size_t i = ij / n;
    size_t j = ij % n;
    size_t kl;
    double dm_ji = dm[j*n+i];
    for (kl = 0; kl < nn; ++kl) {
        atomicAdd(&output[kl], eri[(i*n+j)*nn+kl] * dm_ji);
    }
}
```

这个GPU内核对输出数组的元素执行归约加法操作。由于输出数组在CUDA线程之间共享，直接向数组写入数据可能导致竞态条件。我们使用CUDA原子操作`atomicAdd`来确保无竞态条件的归约。尽管`atomicAdd`在硬件层面进行了优化，但跨CUDA块执行归约仍然是一个代价高昂的操作，通常应该避免。

为了消除跨线程归约，CUDA内核的第二个版本交换了`ij`和`kl`的循环顺序。然后将索引`k`和`l`映射到CUDA线程。通过实施这些更改，归约求和在每个线程内的寄存器中累积。

```c
__global__ void _kernel_v2(double *output, double *eri, double *dm, int n)
{
    size_t kl = blockIdx.x * blockDim.x + threadIdx.x;
    size_t nn = n * n;
    if (kl > nn) return;
    size_t i, j;
    double s = 0.;
    for (i = 0; i < n; ++i) {
        for (j = 0; j < n; ++j) {
            s += eri[(i*n+j)*nn+kl] * dm[j*n+i];
        }
    }
    output[kl] = s;
}
```

在这个实现中，每个线程需要从`dm`数组重复读取元素。忽略GPU处理器中缓存的影响，这导致从全局内存总共进行$n^4$次读取操作。访问全局内存会产生高延迟。因此，在GPU内核中，最好最小化或避免通过全局内存访问数据。

为了优化全局内存访问，可以使用分块和共享内存技术。共享内存是位于CUDA流处理器上的一个小的、低延迟的内存空间。同一块内的线程随后可以从共享内存访问数据，这有效地减少了对全局内存访问的需求。分块技术涉及将数据集分成可以放入共享内存的小块。这些技术可以被视为手动控制GPU缓存行为的一种方式。通过实施这些技术，我们可以开发一个新版本的CUDA内核。

```c
#define BLOCK 16
__global__ void _kernel_v3(double *output, double *eri, double *dm, int n)
{
    int tx = threadIdx.x;
    int ty = threadIdx.y;
    size_t kl = blockIdx.x * blockDim.x*blockDim.y + ty * blockDim.x + tx;
    size_t nn = n * n;
    size_t i, j, i0, j0;
    __shared__ double dm_t[BLOCK][BLOCK];

    double s = 0.;
    for (i0 = 0; i0 < n; i0 += BLOCK) {
        for (j0 = 0; j0 < n; j0 += BLOCK) {
            __syncthreads();
            dm_t[tx][ty] = dm[(j0+ty)*n+i0+tx];
            __syncthreads();
            for (i = 0; i < BLOCK; ++i) {
                for (j = 0; j < BLOCK; ++j) {
                    s += eri[((i0+i)*n+j0+j)*nn+kl] * dm_t[i][j];
                }
            }
        }
    }
    output[kl] = s;
}
```

这个实现是一个简化版本，假设相关张量和数组的维度是块大小（16）的整数倍。对于完整的实现，必须包含检查边界附近未对齐元素的代码。尽管如此，使用共享内存的分块算法核心保持不变。这里，每个块是一个16×16的方阵。分配共享内存缓冲区`dm_t`以容纳此大小。为了建立2D共享内存与CUDA线程之间的映射，在启动此内核时，应将CUDA块配置为包含16×16个线程：

```c
dim3 threads(16, 16);
```

CUDA块中的每个线程负责从全局内存读取一个元素以填充共享内存。在修改共享内存时，保持对其的独占访问至关重要。为此，使用`__syncthreads()`函数来同步块中的所有线程，确保它们到达执行中的同一点。这种同步防止共享内存同时处于写和读模式。

通过采用分块算法，读取`dm`数组所需的全局内存访问减少到$\frac{1}{256}n^4$。因此，GPU内核只需要从全局内存访问$n^4$个`eri`张量元素。与`kernel_v2`相比，这种方法大约将全局内存访问总数减半。

与CPU的算法设计不同，GPU算法更适合*面向吞吐量*的方法。尽管FLOP计数仍然是一个重要的指标，但它通常不是GPU内核性能的主要限制因素。优化工作应集中在数据访问延迟、全局内存访问频率和缓存命中率等因素上。

#### 11.4.2 Numba CUDA JIT

Numba提供了JIT编译选项，可以从Python函数生成GPU内核。这是开发新内核的最简单方法，甚至不需要理解GPU并行模型。例如，`get_j`函数的GPU内核可以使用`numba.cuda.jit`装饰器创建。

```python
from numba import cuda
@cuda.jit(fastmath=True)
def naive_kernel(output, eri, dm):
    n = dm.shape[0]
    for i in range(n):
        for j in range(n):
            for k in range(n):
                for l in range(n):
                    output[k,l] += eri[i,j,k,l] * dm[j,i]

def get_j(eri, dm):
    n = dm.shape[0]
    output = np.empty_like(dm)
    grids = ((n*n+255) // 256,)
    threads = (256,)
    naive_kernel[grids, threads](output, eri, dm)
    return output
```

JIT生成的GPU内核采用以下函数签名[27]：

```python
func[griddim, blockdim, stream, sharedmem](*arguments)
```

内核函数与CUDA C++中使用的内核启动语法相同：

```c
func<<<griddim, blockdim, sharedmem, stream>>>(*arguments)
```

Numba对常规Python代码的JIT隐藏了GPU并行模型的许多细节，这通常会导致次优性能。使用Numba JIT实现改进的性能是可能的，但需要将更多GPU特定的语言和特性融入Python JIT代码中。为了利用高级CUDA特性，Numba通过`numba.cuda`模块[20]提供了全面的CUDA API。例如，原子加法操作可以使用`cuda.atomic.add`函数执行，`cuda.shared.array`函数可用于在共享内存中分配数组。

```python
from numba import cuda
@cuda.jit(fastmath=True)
def _kernel_v1(output, eri, dm):
    n = dm.shape[0]
    ij = cuda.blockIdx.x * cuda.blockDim.x + cuda.threadIdx.x
    if ij > n * n: return
    i, j = divmod(ij, n)
    for k in range(n):
        for l in range(n):
            cuda.atomic.add(output, (k,l), eri[i,j,k,l] * dm[j,i])

def get_j(eri, dm):
    n = dm.shape[0]
    output = np.zeros_like(dm)
    grids = ((n*n+255) // 256,)
    threads = (256,)
    _kernel_v1[grids, threads](output, eri, dm)
    return output

BLOCK = 16

@cuda.jit(fastmath=True)
def kernel_v3(output, eri, dm):
    n = dm.shape[0]
    tx = cuda.threadIdx.x
    ty = cuda.threadIdx.y
    k, l = cuda.grid(2)
    dm_t = cuda.shared.array((BLOCK, BLOCK), dtype='f8')
    s = 0.
    for i0 in range(0, n, BLOCK):
        for j0 in range(0, n, BLOCK):
            cuda.syncthreads()
            dm_t[tx,ty] = dm[j0+ty,i0+tx]
            cuda.syncthreads()
            for i in range(BLOCK):
                for j in range(BLOCK):
                    s += eri[i0+i,j0+j,k,l] * dm_t[i,j]
    output[k,l] = s
```

def get_j_v3(eri, dm):
    n = dm.shape[0]
    assert n % BLOCK == 0
    output = np.empty_like(dm)
    grids = ((n**2+BLOCK**2-1) // BLOCK**2,)
    threads = (BLOCK, BLOCK)
    kernel_v3[grids, threads](output, eri, dm)
    return output

公平地说，与编写原始CUDA内核代码相比，在Python JIT代码中使用Numba CUDA API并没有降低GPU内核开发的复杂性。它只是简化了编译配置和Python接口的实现。从这个角度来看，使用CuPy或PyCUDA等工具实现原始CUDA内核，其复杂程度是相似的。

#### 11.4.3 CuPy自定义内核

CuPy、PyCUDA和CUDA-Python是允许我们在Python程序中嵌入原始CUDA内核的工具。

在这三者中，由Nvidia提供的CUDA-Python使用较少。CUDA-Python提供了一套全面的CUDA API，其命名约定和API结构几乎与CUDA C++ API完全相同。理论上，它可以完成CUDA C++能做的几乎所有事情。然而，CUDA-Python只是将CUDA API函数导出到Python，而没有适应Python的语言约定。使用CUDA-Python时，需要注意数据类型、错误代码以及其他通常与C++编程相关的细节。编译配置也需要对CUDA二进制文件和运行时框架有深入的理解。单独使用CUDA-Python，与在C++中实现所有功能然后通过ctypes或CFFI导出到Python相比，并没有简化开发过程。

CuPy和PyCUDA在CUDA编程和Python集成之间提供了更好的平衡。使用CuPy和PyCUDA，人们可以专注于CUDA内核代码。这些工具会自动处理剩余的任务，包括编译配置和Python接口。它们提供了访问大多数基本CUDA功能的API，尽管不如CUDA-Python那样广泛。这些API在CuPy中位于`cupy.cuda.runtime`模块，在PyCUDA中位于`pycuda.driver`模块。例如，将在11.4.4节中使用的零拷贝内存访问技术，就需要直接调用`cupy.cuda.runtime`模块的API。

让我们以CuPy RawKernel为例，探讨如何将原始CUDA内核集成到Python程序中。尽管PyCUDA的API命名和包结构与CuPy不同，但它们的用法非常相似。基于CuPy示例，使用PyCUDA实现相同的功能并不困难。

使用11.4.1节中开发的原始CUDA内核源代码，我们可以如下初始化一个RawKernel实例：

```python
kernel_v2 = cupy.RawKernel('''
extern "C" __global__
void _kernel_v2(double *output, double *eri, double *dm, long long n)
{
    size_t kl = blockIdx.x * blockDim.x + threadIdx.x;
    size_t nn = n * n;
    if (kl > nn) return;
    size_t i, j;
    double s = 0.;
    for (i = 0; i < n; ++i) {
        for (j = 0; j < n; ++j) {
            s += eri[(i*n+j)*nn+kl] * dm[j*n+i];
        }
    }
    output[kl] = s;
}
''', '_kernel_v2')

def get_j(eri, dm):
    n = dm.shape[0]
    eri = cupy.asarray(eri)
    dm = cupy.asarray(dm)
    output = cupy.empty_like(dm)
    grids = ((n*n+255) // 256,)
    threads = (256,)
    kernel_v2(grids, threads, (output, eri, dm, n))
    return output
```

CuPy生成的内核函数具有以下函数签名：

```
func(griddim, blockdim, args, shared_mem=0, stream=None)
```

如果你打算使用多个流来启动内核，其方法与其他CuPy函数类似。你可以使用上下文管理器为自定义内核设置默认流，或者显式地将一个`Stream`实例传递给内核。

与Numba JIT自动处理参数数据类型不同，我们必须根据Python中的对应类型显式定义参数的数据类型。这一要求在CuPy文档[28]中有解释。例如，整数`n`被指定为`long long`类型，以与Python整数对齐。

你可能对嵌入式原始CUDA内核的编译和运行时性能感到好奇。让我们在这里解答一些常见问题：

*原始CUDA代码何时编译？* 原始CUDA代码的编译是延迟进行的。它发生在`RawKernel`对象第一次被调用时。

每次调用内核都会执行编译吗？不会，内核只编译一次，并在同一次运行中缓存。CuPy还会缓存编译后的PTX汇编代码，以加速未来运行的编译[14]。

在CuPy RawKernel、PyCUDA和Numba中，哪种Python工具表现出最佳的运行时性能？如果使用相同的算法并且实现合理，CuPy RawKernel、PyCUDA和使用CUDA API的Numba的性能是相似的。虽然这些工具提供了不同的接口和语言规范来实现CUDA内核，但最终的GPU内核都是由nvrtc编译器生成的。它们的效率几乎相同。差异主要在于Python接口。接口的性能差异很小。

在某些场景下，利用C/C++专用的CUDA特性可以改善主机代码与GPU内核之间的交互。然而，CuPy和PyCUDA仅限于自定义和启动CUDA内核。它们不支持集成在CPU上执行的C/C++函数。要访问完整的CUDA功能，可以使用ctypes库。

#### 11.4.4 使用ctypes集成CUDA内核

如果你熟悉CUDA C++编程，ctypes模块始终是将GPU内核集成到Python项目中的一个有利选择。GPU应用程序可以独立于Python项目进行开发，并编译为标准的C/C++共享库。如第8章所述，C/C++共享库可以使用ctypes模块或其他接口工具动态加载到Python中。

在这种方法中，C函数包装器充当GPU内核和Python之间的桥梁。例如，我们可以为11.4.1节中开发的内核添加C函数包装器，如下所示：

```c
$ cat get_j.cu
#include <stdio.h>
#include <cuda_runtime.h>
__global__ void _kernel_v1(double *output, double *eri, double *dm, int n)
...

extern "C"
void kernel_v1(double *output, double *eri, double *dm, int n)
{
    int grids = (n*n+255)/256;
    int threads = 256;
    _kernel_v1<<<grids, threads>>>(output, eri, dm, n);
    cudaError_t err = cudaGetLastError();
    if(err != cudaSuccess){
        fprintf(stderr, "CUDA error %s\n", cudaGetErrorString(err));
    }
}

extern "C"
void kernel_v2(double *output, double *eri, double *dm, int n)
...

extern "C"
void kernel_v3(double *output, double *eri, double *dm, int n)
{
    int grids = (n*n+255)/256;
    dim3 threads(16, 16, 1);
    _kernel_v3<<<grids, threads>>>(output, eri, dm, n);
    cudaError_t err = cudaGetLastError();
    if(err != cudaSuccess){
        fprintf(stderr, "CUDA error %s\n", cudaGetErrorString(err));
    }
}
```

使用以下命令编译CUDA代码，将生成共享库`libget_j.so`。

```bash
$ nvcc -g -shared -Xcompiler=-fPIC -arch=sm_60 -o libget_j.so get_j.cu
```

编译标志`-shared`和`-Xcompiler=-fPIC`对于创建可被`ctypes`动态加载的库至关重要。原子操作如`atomicAdd`在旧版本的CUDA计算能力中不受支持。`-arch=sm_60`标志（或更高版本的`sm`）对于启用`_kernel_v1`中的`atomicAdd`函数是必要的。然后我们可以加载编译后的共享库，并使用`ctypes`调用C函数`kernel_v1`，该函数进而启动GPU内核。

`ctypes`接口中剩下的问题是如何将Python对象，特别是GPU内存中数组对象的指针，传递给C函数。基于GPU的张量库CuPy、PyTorch和JAX对GPU内存指针的处理方式不同：

- CuPy数组对象的设备地址可以通过`.data.ptr`属性获取。
- PyTorch张量对象的设备地址可以使用`.data_ptr()`方法访问。
- JAX不支持此功能，也不允许直接修改其内容。JAX中没有可用的GPU指针。

需要注意的是，CuPy和PyTorch提供的设备地址是整数。在传递给底层C函数之前，必须将它们转换为适当的指针类型。例如，在接口函数`get_j`中，CuPy数组的地址转换如下：

## 470 第11章 GPU编程

```python
gpu_ext = ctypes.CDLL('./libget_j.so')
def get_j(eri, dm):
    n = dm.shape[0]
    eri = cp.asarray(eri)
    dm = cp.asarray(dm)
    output = cp.zeros_like(dm)
    gpu_ext.kernel_v1(ctypes.c_void_p(output.data.ptr),
                      ctypes.c_void_p(eri.data.ptr),
                      ctypes.c_void_p(dm.data.ptr), ctypes.c_int(n))
    return output
```

在 `get_j` 函数中，NumPy 数组 `eri` 通过 `cupy.asarray` 函数转换为 CuPy 数组。此转换将数组数据传输到 GPU 内存。随后，GPU 函数 `kernel_v1` 从 GPU 内存中读取数据。这种两步法效率低下，因为它引入了不必要的写入和读取操作。

为了提高数据传输效率，一种方法是在调用 `get_j` 函数之前使用异步数据传输发送 `eri` 数组。实际上，对于此场景，更合适的方法是使用 CUDA 零拷贝技术 [29]，也称为直接内存访问（DMA）技术。零拷贝允许 GPU 线程直接访问主机内存。这消除了将数据存储在 GPU 内存中的需要，从而减少了每个元素一次写入和一次读取操作的开销。然而，零拷贝内存访问的速度受限于 NVLink 或 PCIe 总线的带宽 [30,31]。如果数据需要被多次访问，将数据缓存在 GPU 内存中是更好的选择，因为 GPU 内存可以提供高得多的带宽。

要利用零拷贝技术，主机内存必须被固定（pinned）并映射（mapped）。可以使用 `cupy.cuda.runtime` 模块中的底层 CUDA API 分配这种特殊的主机内存。随后，使用 `cp.cuda.PinnedMemoryPointer` 类将此主机内存转换为 Python 缓冲区对象，该对象可以分配给一个空的 NumPy 数组。以下 Python 代码片段说明了这些步骤：

```python
def empty_mapped(shape, dtype=float, order='C'):
    nbytes = np.prod(shape) * np.dtype(dtype).itemsize
    mem = cp.cuda.PinnedMemoryPointer(
        cp.cuda.PinnedMemory(nbytes, cp.cuda.runtime.hostAllocMapped), 0)
    out = np.ndarray(shape, dtype=dtype, buffer=mem, order=order)
    return out
```

在对应的 C 函数中，需要 CUDA API `cudaHostGetDevicePointer` 将 GPU 上的内存地址绑定到主机上的内存页。绑定后的地址随后可以传递给 GPU 内核，并作为常规的设备地址使用。

```c
extern "C"
void kernel_v2_mapped(double *output, double *eri_cpu, double *dm, int n)
{
    double *eri_gpu;
    cudaError_t err = cudaHostGetDevicePointer(&eri_gpu, eri_cpu, 0);
    if(err != cudaSuccess){
        fprintf(stderr, "CUDA error %s\n", cudaGetErrorString(err));
    }
    kernel_v2(output, eri_gpu, dm, n);
    err = cudaGetLastError();
    if(err != cudaSuccess){
        fprintf(stderr, "CUDA error %s\n", cudaGetErrorString(err));
    }
}
```

最后，在 Python 函数中，我们移除了 CuPy 数组转换代码。固定内存的 NumPy 数组的地址现在直接传递给 CUDA 内核。

```python
def get_j_zero_copy(eri, dm):
    n = dm.shape[0]
    dm = cp.asarray(dm)
    output = cp.zeros_like(dm)
    gpu_ext.kernel_v2_mapped(
        ctypes.c_void_p(output.data.ptr),
        eri.ctypes,
        ctypes.c_void_p(dm.data.ptr), ctypes.c_int(n))
    return output

if __name__ == '__main__':
    n = 160
    rng = np.random.default_rng(seed=1)
    eri = empty_mapped((n, n, n, n))
    rng.random((n, n, n, n), out=eri)
    dm = np.random.rand(n, n)
    output = get_j_zero_copy(eri, dm)
```

为了评估不同计算内核的性能，我们使用 V100 GPU 卡，系统大小设置为 $n = 160$，对 `kernel_v1`、`kernel_v2` 和 `kernel_v3` 及其零拷贝变体进行了基准测试。结果详见表 11.1。`kernel_v2` 优于 `kernel_v1`，因为它确保了 `eri` 张量的合并内存访问 [32,33] 并消除了 `atomicAdd` 的使用。合并内存事务是连续线程同时访问连续内存地址的过程。`kernel_v3` 的性能略优于 `kernel_v2`，因为它使用了共享内存，减少了内存访问的频率。通过零拷贝优化，`kernel_v2` 和 `kernel_v3` 相比其非零拷贝对应版本表现出显著的速度提升。这种增强主要归因于消除了从主机内存到 GPU 的数据传输步骤。

零拷贝显著降低了 `kernel_v1` 的性能。在 `kernel_v1` 实现中，每个线程访问的内存地址在内存中不连续，导致非合并内存访问 [33]。GPU 针对合并内存访问进行了优化。当访问完全存储在 GPU 内存中的数据（如 `eri` 张量）时，非合并内存的影响可能并不那么显著。在零拷贝的情况下，访问非合并内存的开销要高得多，因为数据需要从主机内存传输，这会产生高延迟。在使用零拷贝技术时，确保合并内存访问尤为重要。

## 表 11.1 各种 get_j CUDA 内核的性能。

| | 标准 | 零拷贝 |
|---|---|---|
| kernel_v1 | 1.134 | 5.438 |
| kernel_v2 | 1.088 | 0.480 |
| kernel_v3 | 1.081 | 0.478 |

### 总结

在本章中，我们介绍了在 Python 中进行 GPU 编程以加速计算的技术。CuPy 和 PyTorch 等库提供了与 NumPy 类似的功能，用于管理数组和在 GPU 上加速线性代数运算。要在 Python 程序中启用 GPU 加速，一个直接的方法是将 NumPy 代码替换为 CuPy 或 PyTorch 中相应的函数或类。

如果 CuPy 或 PyTorch 的性能不足，或者这些库中没有所需的功能，可能就需要自定义 GPU 内核并将其集成到 Python 程序中。Numba JIT 编译提供了一种将 Python 函数转换为 GPU 内核的方法。然而，通过这种方法实现对 GPU 特性的精细控制并不直接。为了更精确地控制 GPU 功能，可以开发原始 CUDA 代码，并使用 CuPy 或 PyCUDA 将其集成到 Python 代码中，或者利用 `ctypes` 将 CUDA C++ 项目整合到 Python 程序中。

为了更好地利用 GPU 的计算能力，我们可以利用 GPU 架构的独特特性来提升程序性能。例如，可以使用 CUDA 流在 GPU 上并发执行多个任务。这种能力使得计算和数据传输可以重叠进行。使用页锁定内存可以减少主机与 GPU 之间数据移动的开销。此外，使用零拷贝技术可以进一步最小化这种数据移动开销。在 GPU 内核中正确使用共享内存可以减少全局内存访问的频率。内存访问模式对性能有显著影响，尤其是在通过零拷贝技术访问主机内存时。GPU 计算受益于合并内存访问。在设计数据结构和算法时应考虑这一特性。

### 参考文献

- [1] NVIDIA Corporation, CUDA C programming guide - compute capabilities, https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#compute-capabilities, 2024.
- [2] NVIDIA Corporation, Your GPU compute capability, https://developer.nvidia.com/cuda-gpus#compute, 2024.
- [3] NVIDIA Corporation, CUDA compiler DRIVER nvcc - the CUDA compilation trajectory, https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#the-cuda-compilation-trajectory, 2024.
- [4] NVIDIA Corporation, NVIDIA CUDA installation guide for Linux, https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#installation, 2024.
- [5] Amazon Web Services, Using the deep learning base AMI - configuring CUDA versions, https://docs.aws.amazon.com/dlami/latest/devguide/tutorial-base.html, 2024.
- [6] NVIDIA Corporation, Installing the NVIDIA container toolkit, https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html, 2024.
- [7] NVIDIA Corporation, CUDA binary utilities - cuobjdump, https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html#cuobjdump, 2024.
- [8] PyTorch developers, Get started with PyTorch - start locally, https://pytorch.org/get-started/locally/, 2024.
- [9] CuPy Developers, Installing CuPy, https://docs.cupy.dev/en/stable/install.html#installing-cupy, 2024.
- [10] The JAX Authors, Installing JAX, https://jax.readthedocs.io/en/latest/installation.html#pip-installation-gpu-cuda-installed-via-pip-easier, 2024.
- [11] CuPy Developers, CuPy API reference - comparison table, https://docs.cupy.dev/en/stable/reference/comparison.html, 2024.
- [12] CuPy Developers, CuPy user guide - differences between CuPy and NumPy, https://docs.cupy.dev/en/stable/user_guide/difference.html, 2024.
- [13] CuPy Developers, CuPy user guide - memory management, https://docs.cupy.dev/en/stable/user_guide/memory.html, 2024.
- [14] CuPy Developers, CuPy user guide - performance best practices, https://docs.cupy.dev/en/stable/user_guide/performance.html#benchmarking, 2024.
- [15] NumPy Developers, NumPy 2.0.0 release notes - np.unique return_inverse shape for multi-dimensional inputs, https://numpy.org/devdocs/release/2.0.0-notes.html#np-unique-return-inverse-shape-for-multi-dimensional-inputs, 2024.
- [16] PyTorch Contributors, CUDA semantics - memory management, https://pytorch.org/docs/stable/notes/cuda.html#memory-management, 2024.

## 474 第11章 GPU编程

[17] JAX作者团队，《如何用JAX思考》，https://jax.readthedocs.io/en/latest/notebooks/thinking_in_jax.html，2024年。
[18] NVIDIA公司，《CUDA C++最佳实践指南 - 固定内存》，https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#pinned-memory，2024年。
[19] NVIDIA公司，《CUDA工具包文档 - API同步行为》，https://docs.nvidia.com/cuda/cuda-runtime-api/api-sync-behavior.html#api-sync-behavior，2024年。
[20] Numba开发者，《面向CUDA GPU的Numba》，https://numba.pydata.org/numba-doc/dev/cuda/index.html，2024年。
[21] CuPy开发者，《CuPy用户指南 - 用户自定义内核》，https://docs.cupy.dev/en/stable/user_guide/kernel.html，2024年。
[22] A. Klöckner，《PyCUDA文档》，https://documen.tician.de/pycuda/index.html，2024年。
[23] A. Klöckner, N. Pinto, Y. Lee, B. Catanzaro, P. Ivanov, A. Fasih，《PyCUDA与PyOpenCL：一种基于脚本的GPU运行时代码生成方法》，《并行计算》38(3) (2012) 157–174，https://doi.org/10.1016/j.parco.2011.09.001，https://www.sciencedirect.com/science/article/pii/S0167819111001281。
[24] NVIDIA公司，《CUDA Python手册》，https://nvidia.github.io/cuda-python/，2024年。
[25] NVIDIA公司，《CUDA C++编程指南》，https://docs.nvidia.com/cuda/cuda-c-programming-guide/，2024年。
[26] NVIDIA公司，《CUDA实例详解：通用GPU编程导论》，https://developer.nvidia.com/cuda-example，2024年。
[27] Numba开发者，《Numba CUDA内核API - 调度器对象》，https://numba.pydata.org/numba-doc/dev/cuda-reference/kernel.html#dispatcher-objects，2024年。
[28] CuPy开发者，《CuPy用户指南 - 内核参数》，https://docs.cupy.dev/en/stable/user_guide/kernel.html#kernel-arguments，2024年。
[29] NVIDIA公司，《CUDA C++最佳实践指南 - 零拷贝》，https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#zero-copy，2024年。
[30] A. Li, S.L. Song, J. Chen, J. Li, X. Liu, N.R. Tallent, K.J. Barker，《评估现代GPU互连：PCIe、NVLink、NV-SLI、NVSwitch和GPUDirect》，《IEEE并行与分布式系统汇刊》31(1) (2020) 94–110，https://doi.org/10.1109/TPDS.2019.2928289。
[31] S.W. Min, K. Wu, S. Huang, M. Hidayetoğlu, J. Xiong, E. Ebrahimi, D. Chen, W.-m. Hwu，《面向GPU的数据通信架构下的大规模图卷积网络训练》，《VLDB Endowment会议录》14(11) (2021) 2087–2100，https://doi.org/10.14778/3476249.3476264。
[32] M. Harris，《如何在CUDA C/C++内核中高效访问全局内存》，https://developer.nvidia.com/blog/how-access-global-memory-efficiently-cuda-c-kernels/，2013年。
[33] NVIDIA公司，《CUDA C++编程指南 - 设备内存访问》，https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#device-memory-accesses，2024年。

## 第12章 积分计算

积分计算是量子化学计算中的基本任务。为了高效且精确地计算积分，量子化学程序中使用高斯型轨道作为基函数。过去，人们已经开发了多种算法来计算GTO积分，并特别关注计算效率。

在编译型编程语言中为GTO基组开发高效的解析积分程序具有挑战性。解析积分计算的公式本身就很复杂。此外，文献中提出的许多积分算法都包含了各种优化效率的考虑，这进一步增加了积分程序代码实现的复杂性。仅根据文献中的公式和描述来开发积分程序是困难的。虽然有一些开源积分库可供参考，但这些库通常经过了深度优化。这种优化往往使得理解开源实现变得相当困难。

我们如何利用Python来简化积分程序的开发？如何优化Python积分程序，使其性能接近编译型语言编写的程序？这些问题将是本章的主要关注点。

我们将首先以直接的方式实现最基本的解析积分公式，以建立一个正确的参考版本。随后，我们将逐步引入优化技术来提升积分程序的性能。为此，我们将利用前面章节中开发的技术，包括第9章讨论的代码优化方案和第5章介绍的代码生成方法。在某些优化过程中，我们需要第2章讨论的NumPy数组数据结构和内存视图的知识，以提高内存访问效率。此外，我们还将在本章探讨以下技术问题：

- 哪些积分公式在Python中更容易实现？哪些更高效？
- 在不使用编译型语言的情况下，Python积分程序能达到什么性能？
- Cython和Numba JIT编译在积分程序中的效果如何？可以使用哪些技巧来优化使用这些工具的程序？
- 哪些因素影响积分效率？如何逐步优化这些因素？

## 第12章 积分计算

表12.1 GTO积分方程中使用的符号及其在Python代码中的对应名称。

| | 符号 | 示例方程 | 代码中的变量 |
|---|---|---|---|
| 原子索引 | $A, B, C, D$ | | |
| 电子坐标 | $\mathbf{r}$ | | |
| 核坐标 | $\mathbf{R}_A, \mathbf{R}_B, \mathbf{R}_C, \mathbf{R}_D$<br>$X_A, Y_A, Z_A, \dots$ | (12.16) | |
| 高斯乘积中心 | $\mathbf{R}_P, \mathbf{R}_Q$ | (12.23) | Rp, Rq |
| 相对坐标向量 | $\mathbf{R}_{AB}, \mathbf{R}_{PQ}, \mathbf{R}_{PA}$<br>$X_{AB}, Y_{PQ}, Z_{PA}$ | (12.24), (12.33)<br>(12.19), (12.28) | Rab, Rpq, Rpa<br>Xab, Ypq, Zpa |
| 高斯函数 | $G_{lm}, G_{tuv}, G_i$ | (12.1), (12.8), (12.9) | |
| 高斯指数 | $\alpha_i, \alpha_j, \alpha_k, \alpha_l$ | (12.1), (12.25) | ai, aj, ak, al |
| GTO角动量 | $l, l_i, l_j, \dots$ | (12.1) | l, li, lj |
| 原子轨道 | $\chi_i, \chi_j, \chi_k, \chi_l$ | (12.6), (12.12) | |

### 12.1 高斯型轨道的解析积分计算

高斯型轨道基函数是量子化学程序中最常用的基函数。对于常规量子化学分子体系的哈密顿量，使用GTO的积分可以解析地计算。如果在Python中实现解析积分程序，计算性能是主要挑战。在本节中，我们将演示如何实现积分程序。我们将从数学方程开始，并逐步优化程序，直到其性能接近原生C/C++实现。

#### 12.1.1 GTO基组的数据结构

一个以位置$\mathbf{R}_A$为中心、由高斯指数$\alpha$表征的原始GTO形式为：

$$G_{lm}(\mathbf{r}, \alpha, \mathbf{R}_A) = N(\alpha, l) Y_{lm}(\mathbf{r}_A) e^{-\alpha r_A^2}, \quad (12.1)$$
$$\mathbf{r}_A = \mathbf{r} - \mathbf{R}_A. \quad (12.2)$$

$N(\alpha, l)$表示径向部分$r^l e^{-\alpha r^2}$的归一化因子。这里，$l$被称为GTO函数的角动量。$Y_{lm}(\mathbf{r})$表示实值球谐函数。高斯基函数和积分的其他符号约定，以及本章Python代码中使用的变量，总结在表12.1中。

公式(12.1)中的归一化因子$N(\alpha, l)$可以计算为：

$$N(\alpha, l) = \left( \int_0^\infty (r^l e^{-\alpha r^2})^2 r^2 dr \right)^{-1/2}. \quad (12.3)$$

通过与`scipy.special.gamma`函数比较，

$$\Gamma(z) = \int_0^\infty t^{z-1} e^{-t} dt, \quad (12.4)$$

我们推导出归一化因子的值为

$$N(\alpha, l) = \left( \frac{1}{2(2\alpha)^{l+3/2} \Gamma(l+3/2)} \right)^{-1/2}. \quad (12.5)$$

原始GTO的径向部分可以与收缩系数$C_n$结合，定义收缩GTO基函数：

$$\chi(\mathbf{r}) = \sum_n C_n G_{lm}(\mathbf{r}, \alpha_n, \mathbf{R}_A). \quad (12.6)$$

共享相同径向部分和角动量的收缩GTO形成一个*壳层*。在量子化学软件中，积分引擎通常以GTO壳层作为最小处理单元，而不是壳层内的单个GTO基函数。这种方法是高效的，因为同一壳层内的GTO积分共享许多公共中间量，可以在计算过程中重用。最基本的积分函数应接受一组GTO壳层作为输入参数，并将这些壳层内的所有积分输出到内存缓冲区中。

有了这个背景，我们可以设计`basis`模块，它提供收缩GTO基组的基本数据类型。最小的数据结构`CGTO`可以使用`dataclass` API定义：

```python
@dataclass
class CGTO:
    angular_momentum: int
    exponents: np.ndarray
    coefficients: np.ndarray
    coordinates: np.ndarray
```

为了表示`CGTO`类的基组数据，我们可以采用YAML格式的配置。例如，以下配置表示位于位置$(0., 0., 0.)$的氢原子的`6-31G`基组。

```yaml
- angular_momentum: 0
  exponents:
    - 18.7311370
    - 2.8253937
    - 0.6401217
  coefficients:
    - 0.03349460
    - 0.23472695
    - 0.81375733
```

## 第12章 积分计算

```
coordinates:
- 0.
- 0.
- 0.
- angular_momentum: 0
exponents:
- 0.1612778
coefficients:
- 1.0000000
coordinates:
- 0.
- 0.
- 0.
```

此配置包含两个收缩高斯基函数（GTO）壳层，可用于定义两个CGTO对象。实例化方法可实现如下：

```python
@dataclass
class CGTO:
    ... # 为简洁起见省略代码
    @classmethod
    def from_dict(cls, dic: dict):
        angular_momentum = int(dic['angular_momentum'])
        exponents = np.asarray(dic['exponents'], dtype=float)
        coefficients = np.asarray(dic['coefficients'], dtype=float)
        coordinates = np.asarray(dic['coordinates'], dtype=float)
        assert angular_momentum >= 0
        assert all(exponents > 0)
        assert exponents.ndim == 1
        assert coefficients.ndim == 1
        assert coordinates.shape == (3,)
        return cls(angular_momentum, exponents, coefficients, coordinates)

    @classmethod
    def from_yaml(cls, conf: str) -> List[CGTO]:
        '''从yaml配置创建CGTO对象'''
        conf = yaml.load(conf, Loader=yaml.SafeLoader)
        return [cls.from_dict(x) for x in conf]
```

基组交换数据库[1]（BSE）是获取量子化学基组的标准资源。基于BSE数据库为CGTO类实现`from_bse`方法非常有用。

```python
from functools import lru_cache
import basis_set_exchange as bse
```

```python
@dataclass
class CGTO:
    ... # 为简洁起见省略代码
    @classmethod
    def from_bse(cls, name, element, coordinates) -> List[CGTO]:
        '''从BSE数据库创建CGTO对象'''
        return [cls.from_dict({'coordinates': coordinates, **basis})
                for basis in bse_basis(name, element)]

@lru_cache(1000)
def bse_basis(name: str, element: str) -> List[dict]:
    '''读取并转换BSE GTO基组'''
    data = bse.get_basis(name, elements=[element])           # (1)
    basis = []
    for elem_basis in data['elements'].values():
        for raw_basis in elem_basis['electron_shells']:
            exps = np.array(raw_basis['exponents']).astype(float)
            coefs = np.array(raw_basis['coefficients']).astype(float)
            ls = raw_basis['angular_momentum']
            if len(ls) == len(coefs): # SP基组
                for l, c in zip(ls, coefs):
                    basis.append({
                        'angular_momentum': int(l),
                        'exponents': exps,
                        'coefficients': c,
                    })
            else:
                for c in coefs:
                    basis.append({
                        'angular_momentum': int(ls[0]),
                        'exponents': exps,
                        'coefficients': c,
                    })
    return basis
```

BSE数据库可通过Python包`basis-set-exchange`访问。在`bse_basis`函数中，我们将所有BSE基组数据转换为与`CGTO`类属性一致的数据类型。第(1)行的BSE API `bse.get_basis`返回一个嵌套的Python字典对象，所有数据均以字符串格式存储。然后我们使用`CGTO.from_bse`方法创建一个`CGTO`对象列表，表示原子在特定点处的所有GTO壳层。

对于收缩GTO，公式(12.5)中的归一化因子可计算如下：

```python
def gaussian_int(n, alpha):
    r'''int_0^inf x^n exp(-alpha x^2) dx'''
    assert n >= 0
    n1 = (n + 1) * .5
    return scipy.special.gamma(n1) / (2. * alpha**n1)

def gto_norm(l, expnt):
    '''径向部分归一化'''
    assert l >= 0
    norm = (gaussian_int(l*2+2, 2*expnt)) ** -.5
    # Racah归一化，假设角度部分已归一化为1
    norm *= ((2*l+1)/(4*np.pi))**.5
    return norm

@dataclass
class CGTO:
    ... # 为简洁起见省略代码
    @property
    def norm_coefficients(self): # (1)
        return gto_norm(self.momentum, self.exponents) * self.coefficients
```

如第(1)行的`norm_coefficients`属性所示，归一化因子随后与收缩系数结合，形成一个复合系数来缩放原始GTO积分。

公式(12.1)中的球形GTO可用笛卡尔GTO函数表示：

$$G_{lm}^{\text{sph}}(\mathbf{r}, \alpha, \mathbf{R}_A) = \sum_{tuv} T_{lm,tuv} G_{tuv}^{\text{cart}}(\mathbf{r}, \alpha, \mathbf{R}_A). \quad (12.7)$$

笛卡尔GTO可分解为三个笛卡尔分量的乘积：

$$G_{tuv}(\mathbf{r}, \alpha, \mathbf{R}_A) = x_A^t y_A^u z_A^v e^{-\alpha r_A^2} = G_t(x) G_u(y) G_v(z), \quad (12.8)$$
$$G_t(x) = x_A^t e^{-\alpha x_A^2}. \quad (12.9)$$

这种分解简化了笛卡尔GTO积分的计算，相比球谐函数GTO更为简便。积分通常先在笛卡尔GTO上计算，然后转换为球谐函数GTO。变换系数$T_{lm,tuv}$在各种文献[2,3]中有记载，可以预先计算并缓存。作为线性变换，公式(12.7)在积分计算程序中并非重大挑战。我们将在后续讨论中省略此变换，转而专注于笛卡尔GTO的积分。

公式(12.8)中的索引$t$、$u$、$v$表示笛卡尔GTO函数的角动量$l$：

$$t + u + v = l. \tag{12.10}$$

它们是大于等于零的整数。在每个GTO壳层中，此约束产生$\frac{1}{2}(l+1)(l+2)$个基函数。此计数由`basis`模块中的`n_cart`函数提供。每个壳层中的$\frac{1}{2}(l+1)(l+2)$个笛卡尔GTO按字典序排列。在此顺序中，三个笛卡尔分量（$t$、$u$、$v$）可通过编程方式访问，如下方的`iter_cart_xyz`函数所示：

```python
def n_cart(l):
    return (l+1) * (l+2) // 2

def iter_cart_xyz(l):
    for t in reversed(range(l+1)):
        for u in reversed(range(l+1-t)):
            v = l - t - u
            yield t, u, v
```

例如，$d$型GTO壳层中的6个笛卡尔函数按以下顺序排列：

```python
In [1]: for t, u, v in iter_cart_xyz(2):
            print(f'x^{t}y^{u}z^{v}')
Out[1]:
x^2y^0z^0
x^1y^1z^0
x^1y^0z^1
x^0y^2z^0
x^0y^1z^1
x^0y^0z^2
```

为简化索引GTO在基函数中位置的代码，我们引入了辅助函数`gto_offsets`：

```python
def gto_offsets(gtos):
    '''偏移量是每个GTO壳层中第一个GTO函数在所有GTO基函数中的位置。
    偏移量的最后一个元素是基函数的总数。
    '''
    dims = [n_cart(b.angular_momentum) for b in gtos]
    return np.append(0, np.cumsum(dims))
```

除了用于积分计算的基础类`CGTO`外，我们还引入了`Molecule`类来管理分子的几何结构和基组。`Molecule.assign_basis`方法为指定基组生成分子的所有GTO壳层。

```python
@dataclass
class Molecule:
    elements: List[str]
    coordinates: np.ndarray

    @classmethod
    def from_xyz(cls, xyz: str):
        elements = []
        coordinates = []
        for line in xyz.splitlines():
            line = line.strip()
            if not line or line[0] == '#':
                continue
            elements.append(line.split()[0])
            coordinates.append(line.split()[1:4])
        # 以原子单位表示
        coordinates = np.array(coordinates).astype(float) / 0.52917721
        assert coordinates.shape[1] == 3
        return cls(elements=elements, coordinates=coordinates)

    def assign_basis(self, basis_set: Dict[str, str]) -> List[CGTO]:
        '''为xyz几何结构的分子创建CGTO列表
        ...
        '''
        gtos = []
        for elem, r in zip(self.elements, self.coordinates):
            gtos.extend(CGTO.from_bse(basis_set[elem], elem, r))
        return gtos
```

#### 12.1.2 解析GTO积分的基本类型

量子化学计算需要评估各种类型的积分。以下两种类型尤为重要，因为其他积分可从这些基础类型推导或转换而来。

- 单电子重叠积分

$$\langle \chi_i | \chi_j \rangle = \int \chi_i(\mathbf{r}) \chi_j(\mathbf{r}) d^3\mathbf{r}. \quad (12.11)$$

- 双电子库仑排斥积分（ERI）

$$(\chi_i \chi_j | \chi_k \chi_l) = \int \chi_i(\mathbf{r}_1) \chi_j(\mathbf{r}_1) \frac{1}{r_{12}} \chi_k(\mathbf{r}_2) \chi_l(\mathbf{r}_2) d^3\mathbf{r}_1 d^3\mathbf{r}_2. \quad (12.12)$$

例如，动能算符的积分可以从重叠积分推导得出

$$T_{ij} = -\frac{1}{2} \langle \chi_i | \nabla^2 | \chi_j \rangle = \frac{1}{2} \sum_{t=x,y,z} \langle \nabla_t \chi_i | \nabla_t \chi_j \rangle = T_{ij}^x + T_{ij}^y + T_{ij}^z. \quad (12.13)$$

原始笛卡尔高斯型轨道（GTO）的导数会产生两个原始GTO

$$\frac{\partial}{\partial x} G_{i_x, i_y, i_z}(\mathbf{r}, \alpha) = -2\alpha G_{i_x+1, i_y, i_z}(\mathbf{r}, \alpha) + i_x G_{i_x-1, i_y, i_z}(\mathbf{r}, \alpha). \quad (12.14)$$

因此，公式 (12.13) 中的每一项都导致

$$T_{ij}^x = 2\alpha_i \alpha_j \langle G_{i_x+1, i_y, i_z} | G_{j_x+1, j_y, j_z} \rangle - i_x \alpha_j \langle G_{i_x-1, i_y, i_z} | G_{j_x+1, j_y, j_z} \rangle - j_x \alpha_i \langle G_{i_x+1, i_y, i_z} | G_{j_x-1, j_y, j_z} \rangle + \frac{i_x j_x}{2} \langle G_{i_x-1, i_y, i_z} | G_{j_x-1, j_y, j_z} \rangle. \quad (12.15)$$

另一个例子是核吸引算符的积分，其定义为：

$$V_{\text{Nuc}} = \sum_A \frac{-Z_A}{|\mathbf{r} - \mathbf{R}_A|} \quad (12.16)$$

其中 $Z_A$ 代表原子 $A$ 的核电荷。通过引入两个非常紧凑的 $s$ 型GTO $G_s$，我们可以利用电子排斥积分（ERI）公式 (12.12) 来模拟两个GTO与位于 $\mathbf{R}_A$ 的点单位电荷之间的相互作用。这种方法将核吸引积分转化为

$$V_{\text{Nuc}, ij} = \sum_A -Z_A \langle \chi_i \chi_j | G_s(\mathbf{R}_A) G_s(\mathbf{R}_A) \rangle. \quad (12.17)$$

积分程序的核心是计算重叠积分和电子排斥积分。在接下来的章节中，我们将使用各种解析积分算法来实现积分程序。我们如何在Python中开发和优化高性能的积分程序？我们可以遵循以下步骤：

1.  推导必要的公式，特别是递推关系。
2.  使用动态规划（DP）方法，以递归风格将这些积分公式转化为Python代码。
3.  基于递归DP代码创建测试，以确保可重复性。
4.  将递归DP代码转换为使用嵌套for循环迭代的版本。
5.  使用编译技术优化程序的热点。
6.  针对特定硬件或架构优化程序。

#### 12.1.3 递推关系与动态规划实现

量子化学中的解析积分通常涉及递推关系（RR）的使用。这些公式通过重用先前计算的值，提供了一种计算积分的高效方法。在本节中，我们将重点介绍使用RR公式逐步开发计算重叠积分和ERI的程序。这些RR公式的数学推导超出了本书的范围。关于这些积分公式的详细推导，读者可以参考其他量子化学文献，例如Helgaker的著作《*Molecular Electronic Structure Theory*》[4]，以及Flocke和Lotrich的论文《*Efficient Electronic Integrals and their Generalized Derivatives for Object Oriented Implementations of Electronic Structure Calculations*》[5]。

##### 12.1.3.1 两个原始笛卡尔GTO之间的重叠积分

重叠积分可以分解为三个笛卡尔分量的乘积

$\langle G_{i_x i_y i_z} | G_{j_x j_y j_z} \rangle = S_{i_x j_x} S_{i_y j_y} S_{i_z j_z}.$

单个笛卡尔分量的RR公式为

$S_{i_x, j_x} = X_{AB} S_{i_x, j_x-1} + S_{i_x+1, j_x-1}.$

当 $j_x = 0$ 时，可以使用不同的RR

$S_{i_x, 0} = X_{PA} S_{i_x-1, 0} + \frac{i_x - 1}{2\alpha_{ij}} S_{i_x-2, 0}.$

RR的起点和边界条件为

$S_{00} = \sqrt{\frac{\pi}{\alpha_{ij}}} e^{-\theta_{ij} X_{AB}^2},$

$S_{ij} = 0, \quad \text{if } i < 0 \text{ or } j < 0.$

在这些公式中，$\mathbf{R}_A$ 和 $\mathbf{R}_B$ 分别是bra和ket GTO的中心。*电荷中心坐标* $\mathbf{R}_P$ 计算为

$\mathbf{R}_P = \frac{\alpha_i \mathbf{R}_A + \alpha_j \mathbf{R}_B}{\alpha_{ij}}.$

两个中心之间的分离向量为

$\mathbf{R}_{AB} = \mathbf{R}_A - \mathbf{R}_B.$

项 $X_{AB}$ 和 $X_{PA}$ 分别代表分离向量 $\mathbf{R}_{AB}$ 和 $\mathbf{R}_{PA}$ 的一个笛卡尔方向。参数 $\alpha_{ij}$ 和 $\theta_{ij}$ 计算为

$\alpha_{ij} = \alpha_i + \alpha_j,$

$\theta_{ij} = \frac{\alpha_i \alpha_j}{\alpha_{ij}}. \quad (12.26)$

我们可以使用DP的自顶向下方法，直接将RR公式转换为重叠积分代码。首先，我们创建一个递归函数 `get_S`，它接受两个参数，对应于RR公式 (12.21)。

```
def get_S(i: int, j: int):
    if j == 0:
        return Rpa * get_S(i-1, j) + (i-1)/(2*aij) * get_S(i-2, j)
    return get_S(i+1, j-1) + Rab * get_S(i, j-1)
```

`get_S` 函数同时计算三个笛卡尔分量。接下来，我们将起点和边界条件整合到递归DP函数中。

```
@lru_cache(1000)
def get_S(i: int, j: int):
    if i < 0 or j < 0:
        return 0.
    if i == j == 0:
        return (np.pi/aij)**.5 * np.exp(-theta_ij*Rab**2)
    if j == 0:
        return (i-1)/(2*aij) * get_S(i-2, j) + Rpa * get_S(i-1, j)
    return Rab * get_S(i, j-1) + get_S(i+1, j-1)
```

在递归过程中，某些DP状态可能会被多次访问。为了防止中间状态的重复计算，我们可以使用 `lru_cache` 函数对这些状态进行记忆化。

基于这个DP函数，重叠积分可以根据公式 (12.18) 计算。

```
for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
    for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
        S[i,j] = get_S(ix,jx)[0] * get_S(iy,jy)[1] * get_S(iz,jz)[2]
```

这里，索引 0、1 和 2 代表三个笛卡尔方向。为了遍历bra和ket壳层中的所有笛卡尔GTO，我们利用 `iter_cart_xyz` 函数生成它们的笛卡尔幂次 (ix, iy, iz) 和 (jx, jy, jz)。

结合上述所有组件，我们得到一个计算一对原始笛卡尔GTO之间重叠积分的函数。

```
def primitive_overlap(li: int, lj: int, ai: float, aj: float,
                      Ra: np.ndarray, Rb: np.ndarray) -> np.ndarray:
    aij = ai + aj
    Rab = Ra - Rb
    Rp = (ai * Ra + aj * Rb) / aij
    Rpa = Rp - Ra
    theta_ij = ai * aj / aij

    @lru_cache(1000)
    def get_S(i: int, j: int):
        if i < 0 or j < 0:
            return 0
        if j > 0:
            return get_S(i+1, j-1) + Rab * get_S(i, j-1)
        if i > 1:
            return Rpa * get_S(i-1, j) + (i-1)/(2*aij) * get_S(i-2, j)
        if i == 1:
            return Rpa * get_S(i-1, j)
        return (np.pi/aij)**.5 * np.exp(-theta_ij * Rab**2)

    nfi = n_cart(li)
    nfj = n_cart(lj)
    overlap = np.zeros((nfi, nfj))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            overlap[i,j] = (get_S(ix,jx)[0] * get_S(iy,jy)[1] *
                            get_S(iz,jz)[2])
    return overlap
```

##### 12.1.3.2 使用McMurchie-Davidson算法的ERI

使用McMurchie-Davidson (MD) 算法，四索引ERI张量可以通过张量缩并计算。

$$(\chi_i \chi_j | \chi_k \chi_l) = \frac{2\pi^{5/2}}{\alpha_{ij}\alpha_{kl}\sqrt{\alpha_{ij} + \alpha_{kl}}} \sum_{tuv} E_{tuv}^{ij} \sum_{efg} (-1)^{e+f+g} E_{efg}^{kl} R_{t+e, u+f, v+g}^0$$

计算 $R$ 张量的RR公式如下：

$$R_{tuv}^n = X_{PQ} R_{t-1,u,v}^{n+1} + (t-1) R_{t-2,u,v}^{n+1}$$
$$R_{tuv}^n = Y_{PQ} R_{t,u-1,v}^{n+1} + (u-1) R_{t,u-2,v}^{n+1}$$
$$R_{tuv}^n = Z_{PQ} R_{t,u,v-1}^{n+1} + (v-1) R_{t,u,v-2}^{n+1}$$

起点和边界条件为

$$R_{000}^n = (-2\theta)^n F_n(\theta R_{PQ}^2)$$
$$R_{tuv}^n = 0 \quad \text{if } t < 0 \text{ or } u < 0 \text{ or } v < 0$$

其中 $X_{PQ}$、$Y_{PQ}$ 和 $Z_{PQ}$ 表示向量 $\mathbf{R}_{PQ}$ 的三个笛卡尔分量，该向量是两个电荷中心坐标之间的分离向量

$$\mathbf{R}_{PQ} = \mathbf{R}_P - \mathbf{R}_Q, \quad (12.33)$$
$$\mathbf{R}_P = \frac{\alpha_i \mathbf{R}_A + \alpha_j \mathbf{R}_B}{\alpha_{ij}}, \quad (12.34)$$
$$\mathbf{R}_Q = \frac{\alpha_k \mathbf{R}_C + \alpha_l \mathbf{R}_D}{\alpha_{kl}}. \quad (12.35)$$

公式 (12.31) 中的 $\theta$ 定义为

$$\theta = \frac{\alpha_{ij} \alpha_{kl}}{\alpha_{ij} + \alpha_{kl}}. \quad (12.36)$$

在公式 (12.31) 中，$F_n$ 表示 $n$ 阶 Boys 函数

$$F_n(x) = \int_0^1 t^{2n} e^{-xt^2} dt. \quad (12.37)$$

计算 Boys 函数的程序将在 12.2.2 节中讨论。

类似于用于重叠积分的方法，我们可以创建一个递归动态规划函数 `get_R`，该函数应用 RR 公式和边界条件。这个递归函数接受四个整数作为输入，分别对应于下标 $t$、$u$、$v$ 和 $\hat{R}$ 张量的阶数索引 $n$。

```python
def get_R_tensor(l, theta, Rpq):
    @lru_cache(4000)
    def get_R(n, t, u, v):
        if t < 0 or u < 0 or v < 0:
            return 0.
        elif t > 0:
            return ((t-1) * get_R(n+1, t-2, u, v) +
                    Rpq[0] * get_R(n+1, t-1, u, v))
        elif u > 0:
            return ((u-1) * get_R(n+1, t, u-2, v) +
                    Rpq[1] * get_R(n+1, t, u-1, v))
        elif v > 0:
            return ((v-1) * get_R(n+1, t, u, v-2) +
                    Rpq[2] * get_R(n+1, t, u, v-1))
        # t == u == v == 0:
        return (-2*theta)**n * boys(n, theta*np.array(Rpq).dot(Rpq))

    Rt = np.zeros((l+1, l+1, l+1))
    for t in range(l+1):
        for u in range(l+1):
            for v in range(l+1):
                Rt[t,u,v] = get_R(0, t, u, v)
    return Rt
```

公式 (12.27) 中的 $E$ 张量是三个笛卡尔分量的乘积。

$$E_{tuv}^{ij} = E_t^{i_x j_x} E_u^{i_y j_y} E_v^{i_z j_z}.$$

为了推导每个笛卡尔分量，我们可以使用以下 RR

$$E_t^{ij} = \frac{1}{2\alpha_{ij}t}(iE_{t-1}^{i-1,j} + jE_{t-1}^{i,j-1}),$$
$$E_0^{ij} = X_{PB}E_0^{i,j-1} + E_1^{i,j-1},$$
$$E_0^{ij} = X_{PA}E_0^{i-1,j} + E_1^{i-1,j},$$
$$E_0^{00} = \sqrt{\frac{\pi}{\alpha_{ij}}}e^{-\theta_{ij}X_{AB}^2},$$
$$E_t^{ij} = 0 \quad \text{if } i < 0 \text{ or } j < 0 \text{ or } t < 0 \text{ or } t > l_i + l_j.$$

这些 RR 可以转化为一个递归动态规划函数。

```python
def get_E_cart_components(li, lj, ai, aj, Ra, Rb):
    aij = ai + aj
    Rab = Ra - Rb
    Rp = (ai * Ra + aj * Rb) / aij
    Rpa = Rp - Ra
    Rpb = Rp - Rb
    theta_ij = ai * aj / aij

    @lru_cache(1000)
    def get_E(i, j, t):
        if t < 0 or i < 0 or j < 0 or t > li+lj:
            return 0.
        if t > 0:
            return (i*get_E(i-1,j,t-1) + j*get_E(i,j-1,t-1)) / (2*aij*t)
        if j > 0:  # t = 0
            return Rpb * get_E(i,j-1,0) + get_E(i,j-1,1)
        if i > 0:  # t = 0
            return Rpa * get_E(i-1,j,0) + get_E(i-1,j,1)
        # i == j == t == 0
        return np.exp(-theta_ij * Rab**2)

    E_cart = np.zeros((li+1, lj+1, li+lj+1, 3))
    for i in range(li+1):
        for j in range(lj+1):
            for t in range(li+lj+1):
                E_cart[i,j,t] = get_E(i, j, t)
    return E_cart
```

然后我们使用笛卡尔分量来构建 $E$ 张量 (12.38)

```python
def get_E_tensor(li, lj, ai, aj, Ra, Rb):
    E_cart = get_E_cart_components(li, lj, ai, aj, Ra, Rb)
    Ex = E_cart[:,:,:,0]
    Ey = E_cart[:,:,:,1]
    Ez = E_cart[:,:,:,2]
    ix, iy, iz = np.array(list(iter_cart_xyz(li))).T
    jx, jy, jz = np.array(list(iter_cart_xyz(lj))).T
    return np.einsum('ijx,ijy,ijz->ijxyz', Ex[ix[:,np.newaxis],jx],
                     Ey[iy[:,np.newaxis],jy], Ez[iz[:,np.newaxis],jz])
```

在推导出 $E$ 和 $R$ 张量之后，我们可以使用张量缩并代码构建 ERI 张量 (12.27)：

```python
from itertools import product

def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    aij = ai + aj
    akl = ak + al
    theta = aij * akl / (aij + akl)
    Rp = (ai * Ra + aj * Rb) / aij
    Rq = (ak * Rc + al * Rd) / akl
    Rpq = Rp - Rq
    Rt = get_R_tensor(li+lj+lk+ll, theta, Rpq)
    lijl1 = li + lj + 1
    lkl1 = lk + ll + 1
    Rt2 = np.zeros((lijl1,lijl1,lijl1, lkl1,lkl1,lkl1))
    for e, f, g in product(range(lkl1), range(lkl1), range(lkl1)):
        Rt2[:,:,:,e,f,g] = (-1)**(e+f+g) * Rt[e:e+lijl1,f:f+lijl1,g:g+lijl1]

    Etab = get_E_tensor(li, lj, ai, aj, Ra, Rb)
    Etcd = get_E_tensor(lk, ll, ak, al, Rc, Rd)
    eri = (2*np.pi**2.5/(aij*akl*(aij+akl)**.5) *
           np.einsum('abtuv,tuvefg,cdefg->abcd', Etab, Rt2, Etcd))
    return eri
```

在此示例中，使用了 `itertools.product` 函数来生成嵌套循环结构。

##### 12.1.3.3 使用 Obara-Saika 算法的 ERI

在 Obara-Saika (OS) 算法中，笛卡尔 GTO 的三个笛卡尔分量被显式编码在四中心 ERI 张量中，从而产生一个 12 维张量：

$(\chi_i \chi_j | \chi_k \chi_l) \rightarrow g_{i_x i_y i_z; j_x j_y j_z; k_x k_y k_z; l_x l_y l_z}.$

OS 算法从 Boys 函数开始，并依次进行三步 RR：垂直 RR (VRR)、电子转移 RR (TRR) 和水平 RR (HRR)。通过顺序执行这些步骤，我们获得 12 维张量，然后可以将其转换为四索引 ERI 张量。

第一步是 VRR，它增加第一个中心 $(i_x, i_y, i_z)$ 的角动量。增加幂次 $i_x$ 的方程为

$g_{i_x, i_y, i_z; 000; 000; 000}^n = X_{PA} g_{i_x-1, i_y, i_z; 000; 000; 000}^n - \frac{\theta}{\alpha_{ij}} X_{PQ} g_{i_x-1, i_y, i_z; 000; 000; 000}^{n+1} + \frac{i_x-1}{2\alpha_{ij}} \left( g_{i_x-2, i_y, i_z; 000; 000; 000}^n - \frac{\theta}{\alpha_{ij}} g_{i_x-2, i_y, i_z; 000; 000; 000}^{n+1} \right).$

可以推导出类似的 VRR 方程来增加 $i_y$ 和 $i_z$。VRR 的起点是 Boys 函数

$g_{000; 000; 000; 000}^n = \exp(-\theta_{ij} R_{AB}^2 - \theta_{kl} R_{CD}^2) F_n(\theta R_{PQ}^2).$

这些 VRR 方程可以实现为一个动态规划函数，该函数接受一个输入参数用于公式 (12.45) 中的阶数 $n$，以及三个整数输入表示第一个中心的三个笛卡尔幂次。$g$ 的其余九个下标在 VRR 方程中均为零，因此被省略。

```python
def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    aij = ai + aj
    Rp = (ai * Ra + aj * Rb) / aij
    theta_ij = ai * aj / aij
    Rab = Ra - Rb

    akl = ak + al
    Rq = (ak * Rc + al * Rd) / akl
    theta_kl = ak * al / akl
    Rcd = Rc - Rd

    Rpq = Rp - Rq
    theta = aij * akl / (aij + akl)
    theta_r2 = theta * Rpq.dot(Rpq)
    Kabcd = 2*np.pi**2.5/(aij*akl*(aij+akl)**.5)
    Kabcd *= np.exp(-theta_ij*Rab.dot(Rab) - theta_kl*Rcd.dot(Rcd))
    Xpq, Ypq, Zpq = Rpq
    Xpa, Ypa, Zpa = Rp - Ra

    @lru_cache(10000)
    def vrr(n, ix, iy, iz):
        if iz > 0:
            val = Zpa*vrr(n, ix, iy, iz-1)
            val -= theta/aij*Zpq*vrr(n+1, ix, iy, iz-1)
            if iz > 1:
                val += (iz-1)*.5/aij * (vrr(n, ix, iy, iz-2) -
                                        theta/aij*vrr(n+1, ix, iy, iz-2))
            return val
        if iy > 0:
            val = Ypa*vrr(n, ix, iy-1, iz)
            val -= theta/aij*Ypq*vrr(n+1, ix, iy-1, iz)
            if iy > 1:
                val += (iy-1)*.5/aij * (vrr(n, ix, iy-2, iz) -
                                        theta/aij*vrr(n+1, ix, iy-2, iz))
            return val
        if ix > 0:
            val = Xpa*vrr(n, ix-1, iy, iz)
            val -= theta/aij*Xpq*vrr(n+1, ix-1, iy, iz)
            if ix > 1:
                val += (ix-1)*.5/aij * (vrr(n, ix-2, iy, iz) -
                                        theta/aij*vrr(n+1, ix-2, iy, iz))
            return val
        return Kabcd * boys(n, theta*Rpq.dot(Rpq))
```

在第二步中，我们使用 TRR 将笛卡尔幂次从第一个电子（第一个中心）转移到第二个电子（第三个中心）。$x$ 方向的 TRR 方程为：

$g_{i_x,i_y,i_z;000;k_x,k_y,k_z;000} = \frac{i_x}{2\alpha_{kl}}g_{i_x-1,i_y,i_z;000;k_x-1,k_y,k_z;000} + \frac{k_x-1}{2\alpha_{kl}}g_{i_x,i_y,i_z;000;k_x-2,k_y,k_z;000} - \frac{\alpha_{ij}}{\alpha_{kl}}g_{i_x+1,i_y,i_z;000;k_x-1,k_y,k_z;000} - \frac{\alpha_j X_{AB} + \alpha_l X_{CD}}{\alpha_{kl}}g_{i_x,i_y,i_z;000;k_x-1,k_y,k_z;000}.$

对于 $y$ 和 $z$ 方向存在类似的 TRR 方程。当笛卡尔幂次达到 $k_x = k_y = k_z = 0$ 的边界时，我们到达 TRR 的起点，这对应于公式 (12.45) 中 VRR 公式的结果。TRR 方程的递归动态规划函数为

```python
def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    ... # 为简洁起见省略代码
```

## 第12章 积分计算

```python
Xab, Yab, Zab = Rab
Xcd, Ycd, Zcd = Rcd

@lru_cache(10000)
def trr(ix, iy, iz, kx, ky, kz):
    if kz > 0:
        val = -(aj*Zab+al*Zcd)/akl * trr(ix, iy, iz, kx, ky, kz-1)
        val -= aij/akl * trr(ix, iy, iz+1, kx, ky, kz-1)
        if kz > 1:
            val += (kz-1)*.5/akl * trr(ix, iy, iz, kx, ky, kz-2)
        if iz > 0:
            val += iz*.5/akl * trr(ix, iy, iz-1, kx, ky, kz-1)
        return val
    if ky > 0:
        val = -(aj*Yab+al*Ycd)/akl * trr(ix, iy, iz, kx, ky-1, kz)
        val -= aij/akl * trr(ix, iy+1, iz, kx, ky-1, kz)
        if ky > 1:
            val += (ky-1)*.5/akl * trr(ix, iy, iz, kx, ky-2, kz)
        if iy > 0:
            val += iy*.5/akl * trr(ix, iy-1, iz, kx, ky-1, kz)
        return val
    if kx > 0:
        val = -(aj*Xab+al*Xcd)/akl * trr(ix, iy, iz, kx-1, ky, kz)
        val -= aij/akl * trr(ix+1, iy, iz, kx-1, ky, kz)
        if kx > 1:
            val += (kx-1)*.5/akl * trr(ix, iy, iz, kx-2, ky, kz)
        if ix > 0:
            val += ix*.5/akl * trr(ix-1, iy, iz, kx-1, ky, kz)
        return val
    return vrr(0, ix, iy, iz)
... # 为简洁起见省略代码
```

请注意，当因子 $\frac{\alpha_{ij}}{\alpha_{kl}}$ 较大时，TRR公式 (12.47) 可能会出现数值稳定性问题。该因子会放大某些中间变量，并导致大数相减，从而产生舍入误差。为了缓解数值稳定性问题，可以使用另一种TRR方程：

$$g_{i_x,i_y,i_z;000;k_x,k_y,k_z;000}^n = X_{QC}g_{i_x,i_y,i_z;000;k_x-1,k_y,k_z;000}^n + \frac{\theta X_{PQ}}{\alpha_{kl}}g_{i_x,i_y,i_z;000;k_x-1,k_y,k_z;000}^{n+1} + \frac{k_x-1}{2\alpha_{kl}}\left(g_{i_x,i_y,i_z;000;k_x-2,k_y,k_z;000}^n - \frac{\theta}{\alpha_{kl}}g_{i_x,i_y,i_z;000;k_x-2,k_y,k_z;000}^{n+1}\right) + \frac{i_x}{2(\alpha_{ij}+\alpha_{kl})}g_{i_x-1,i_y,i_z;000;k_x-1,k_y,k_z;000}^{n+1} \tag{12.48}$$

### 12.1 高斯型轨道的解析积分计算

为简单起见，我们将在以下章节中暂时使用公式 (12.47)，因为它不影响我们演示如何实现和优化积分程序。然而，我们将在第12.1.8节实现的最终版本中使用更精确的公式 (12.48)。

除了TRR，我们还可以应用HRR在同一个电子的两个中心之间转移笛卡尔幂次。下面是在 $x$ 方向转移第一个电子幂次的HRR方程

$$g_{i_x,i_y,i_z;j_x,j_y,j_z;k_x,k_y,k_z;l_x,l_y,l_z} = g_{i_x+1,i_y,i_z;j_x-1,j_y,j_z;...} + X_{AB} \cdot g_{i_x,i_y,i_z;j_x-1,j_y,j_z;...} \tag{12.49}$$

还有五个HRR方程用于转移ERI张量中剩余的笛卡尔方向。这六个HRR方程可以转换为一个新的DP函数，如下所示：

```python
@lru_cache(100000)
def hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz, lx, ly, lz):
    if lz > 0:
        return (hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz+1, lx, ly, lz-1) +
                Zcd * hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz  , lx, ly, lz-1))
    if ly > 0:
        return (hrr(ix, iy, iz, jx, jy, jz, kx, ky+1, kz, lx, ly-1, lz) +
                Ycd * hrr(ix, iy, iz, jx, jy, jz, kx, ky  , kz, lx, ly-1, lz))
    if lx > 0:
        return (hrr(ix, iy, iz, jx, jy, jz, kx+1, ky, kz, lx-1, ly, lz) +
                Xcd * hrr(ix, iy, iz, jx, jy, jz, kx  , ky, kz, lx-1, ly, lz))
    if jz > 0:
        return (hrr(ix, iy, iz+1, jx, jy, jz-1, kx, ky, kz, lx, ly, lz) +
                Zab * hrr(ix, iy, iz  , jx, jy, jz-1, kx, ky, kz, lx, ly, lz))
    if jy > 0:
        return (hrr(ix, iy+1, iz, jx, jy-1, jz, kx, ky, kz, lx, ly, lz) +
                Yab * hrr(ix, iy  , iz, jx, jy-1, jz, kx, ky, kz, lx, ly, lz))
    if jx > 0:
        return (hrr(ix+1, iy, iz, jx-1, jy, jz, kx, ky, kz, lx, ly, lz) +
                Xab * hrr(ix  , iy, iz, jx-1, jy, jz, kx, ky, kz, lx, ly, lz))
    return trr(ix, iy, iz, kx, ky, kz)
```

结合前面提到的所有RR函数，我们得到了OS算法的ERI函数：

```python
def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    ... # 为简洁起见省略代码
    @lru_cache(10000)
    def vrr(n, ix, iy, iz):
        ...
    @lru_cache(10000)
    def trr(ix, iy, iz, kx, ky, kz):
        ...
        return vrr(0, ix, iy, iz)

    @lru_cache(100000)
    def hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz, lx, ly, lz):
        ...
        return trr(ix, iy, iz, kx, ky, kz)

    nfi, nfj, nfk, nfl = map(n_cart, (li, lj, lk, ll))
    eri = np.empty((nfi, nfj, nfk, nfl))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            for k, (kx, ky, kz) in enumerate(iter_cart_xyz(lk)):
                for l, (lx, ly, lz) in enumerate(iter_cart_xyz(ll)):
                    eri[i,j,k,l] = hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx,ly,lz)
    return eri
```

##### 12.1.3.4 使用Rys求积算法的ERI

ERI可以使用求积方法计算：

$$(\chi_i \chi_j | \chi_k \chi_l) = \frac{2\pi^{5/2}}{\alpha_{ij}\alpha_{kl}\sqrt{\alpha_{ij}+\alpha_{kl}}} \exp(-\theta_{ij}R_{AB}^2 - \theta_{kl}R_{CD}^2)$$
$$\sum_{n}^{N_{\text{Rys}}} w_n I_{i_x, j_x, k_x, l_x}^x (u_n) I_{i_y, j_y, k_y, l_y}^y (u_n) I_{i_z, j_z, k_z, l_z}^z (u_n). \tag{12.50}$$

这里，$u_n$ 和 $w_n$ 表示从 $N_{\text{Rys}}$ 阶Rys多项式导出的求积根和权重。公式 (12.50) 中求和的范围等于求积根的数量

$$N_{\text{Rys}} = \left\lfloor \frac{l_i + l_j + l_k + l_l}{2} + 1 \right\rfloor. \tag{12.51}$$

计算求积根和权重的程序将在第12.2.2节讨论。

为了计算 $I^x$ 张量，我们可以应用以下RR方程

$$I_{0000}^x = 1. \tag{12.52}$$
$$I_{i,0,k,0}^x = (X_{PA} - \frac{\theta u_n X_{PQ}}{\alpha_{ij}})I_{i-1,0,k,0}^x + \frac{i-1}{2\alpha_{ij}}(1 - \frac{\theta u_n}{\alpha_{ij}})I_{i-2,0,k,0}^x$$
$$+ \frac{ku_n}{2(\alpha_{ij} + \alpha_{kl})} I_{i-1,0,k-1,0}^x \tag{12.53}$$

$$I_{i,0,k,0}^x = (X_{QC} + \frac{\theta u_n X_{PQ}}{\alpha_{kl}}) I_{i,0,k-1,0}^x + \frac{k-1}{2\alpha_{kl}} (1 - \frac{\theta u_n}{\alpha_{kl}}) I_{i,0,k-2,0}^x$$
$$+ \frac{iu_n}{2(\alpha_{ij} + \alpha_{kl})} I_{i-1,0,k-1,0}^x \tag{12.54}$$

$$I_{i,j,k,l}^x = I_{i+1,j-1,k,l}^x + X_{AB} I_{i,j-1,k,l}^x \tag{12.55}$$

$$I_{i,j,k,l}^x = I_{i,j,k+1,l-1}^x + X_{CD} I_{i,j,k,l-1}^x \tag{12.56}$$

张量 $I_y$ 和 $I_z$ 也可以使用类似的RR方程计算。通过将这些方程转换为计算程序，我们得到以下DP函数：

```python
def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    aij = ai + aj
    Rab = Ra - Rb
    Rp = (ai * Ra + aj * Rb) / aij
    theta_ij = ai * aj / aij

    akl = ak + al
    Rcd = Rc - Rd
    Rq = (ak * Rc + al * Rd) / akl
    theta_kl = ak * al / akl

    Rpq = Rp - Rq
    theta = aij * akl / (aij + akl)
    theta_r2 = theta * Rpq.dot(Rpq)
    Kabcd = 2*np.pi**2.5/(aij*akl*(aij+akl)**.5)
    Kabcd *= np.exp(-theta_ij*Rab.dot(Rab) - theta_kl*Rcd.dot(Rcd))
    lij = li + lj
    lkl = lk + ll
    nroots = (lij + lkl + 2) // 2
    rt, wt = rys_roots_weights(nroots, theta_r2)
    wt *= Kabcd
    Rpq = Rpq[:,np.newaxis]
    Rpa = Rp[:,np.newaxis] - Ra[:,np.newaxis]
    Rqc = Rq[:,np.newaxis] - Rc[:,np.newaxis]

    @lru_cache(10000)
    def trr(i, k):
        if i < 0 or k < 0:
            return 0.
        if i == k == 0:
            return np.ones((3, nroots))
        if k == 0:
            return ((Rpa - Rpq*theta/aij*rt) * trr(i-1, k) +
                    (i-1)*.5/aij*(1-theta/aij*rt) * trr(i-2, k))
        if i == 0:
            return ((Rqc + Rpq*theta/akl*rt) * trr(i, k-1) +
                    (k-1)*.5/akl*(1-theta/akl*rt) * trr(i, k-2))
        else:
            val = (Rqc + Rpq*theta/akl*rt) * trr(i, k-1)
            val += (k-1)*.5/akl*(1-theta/akl*rt) * trr(i, k-2)
            val += i*.5/(aij+akl)*rt * trr(i-1, k-1)
            return val

    @lru_cache(10000)
    def hrr(i, j, k, l):
        if j > 0:
            return hrr(i+1,j-1,k,l) + Rab[:,np.newaxis] * hrr(i,j-1,k,l)
        if l > 0:
            return hrr(i,j,k+1,l-1) + Rcd[:,np.newaxis] * hrr(i,j,k,l-1)
        return trr(i, k)

    nfi, nfj, nfk, nfl = map(n_cart, (li, lj, lk, ll))
    eri = np.empty((nfi, nfj, nfk, nfl))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            for k, (kx, ky, kz) in enumerate(iter_cart_xyz(lk)):
                for l, (lx, ly, lz) in enumerate(iter_cart_xyz(ll)):
                    Ix = hrr(ix,jx,kx,lx)[0]
                    Iy = hrr(iy,jy,ky,ly)[1]
                    Iz = hrr(iz,jz,kz,lz)[2]
                    eri[i,j,k,l] = np.einsum('n,n,n,n->', wt, Ix, Iy, Iz)
    return eri
```

##### 12.1.3.5 积分收缩

在推导出计算原始GTO的ERI的程序后，我们现在可以继续计算收缩基组的ERI。给定一个壳四元组 $(i, j, k, l)$，它代表ERI中四个收缩GTO函数的壳，执行积分收缩的最简单函数可以实现如下：

```python
def contracted_ERI(f, bas_i, bas_j, bas_k, bas_l):
    li, lj = bas_i.angular_momentum, bas_j.angular_momentum
    lk, ll = bas_k.angular_momentum, bas_l.angular_momentum
    Ra, Rb = bas_i.coordinates, bas_j.coordinates
    Rc, Rd = bas_k.coordinates, bas_l.coordinates
    norm_ci = bas_i.norm_coefficients
    norm_cj = bas_j.norm_coefficients
```

norm_ck = bas_k.norm_coefficients
norm_cl = bas_l.norm_coefficients
nfi, nfj, nfk, nfl = map(n_cart, (li, lj, lk, ll))
eri = np.zeros((nfi, nfj, nfk, nfl))

for ai, ci in zip(bas_i.exponents, norm_ci):
    for aj, cj in zip(bas_j.exponents, norm_cj):
        for ak, ck in zip(bas_k.exponents, norm_ck):
            for al, cl in zip(bas_l.exponents, norm_cl):
                eri += ci*cj*ck*cl * f(li, lj, lk, ll, ai, aj, ak, al,
                                    Ra, Rb, Rc, Rd)
return eri
```

需要注意的是，这种朴素的积分收缩方案在浮点运算次数方面并非最优。通过采用早期收缩技术，可以减少浮点运算次数，该技术交换了HRR迭代和积分收缩的顺序。

在HRR方程中，例如公式 (12.49)，向量 $\mathbf{R}_{AB}$ 对于壳四重组内的所有原始ERI保持不变。它们可以从 `primitive_ERI` 函数中提取为公共因子。如图 12.1 所示，在收缩GTO基函数的ERI算法中，应用中间步骤（如 `vrr`、`trr`、`hrr` 和 `contraction`）的顺序可以调整。请注意，图 12.1 中使用了符号 $[\chi_i \chi_j | \chi_k \chi_l]$ 和 $(\chi_i \chi_j | \chi_k \chi_l)$ 分别来区分原始GTO和收缩GTO的积分。在量子化学文献中，原始GTO的ERI通常用方括号表示，例如 $[\chi_i \chi_j | \chi_k \chi_l]$，而收缩GTO的ERI用圆括号表示，例如 $(\chi_i \chi_j | \chi_k \chi_l)$。通过考虑角动量和收缩程度的更多细节，ERI计算的路径可以针对浮点运算次数进一步优化。

![](img/74e895dd743e9154cc4757af34beb267_505_0.png)

**图 12.1**
计算收缩ERI的不同路径。

关于最优路径的讨论可以在各种量子化学教科书和文献 [4] 中找到。

以OS算法为例，为了应用早期收缩方案，可以将第 12.1.3.3 节中描述的程序修改如下：

```
def primitive_trr(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    ... # 为简洁起见省略代码
    def vrr(n, ix, iy, iz):
        ...

    def trr(ix, iy, iz, kx, ky, kz):
        ...
        return vrr(0, ix, iy, iz)
    return trr

def contracted_ERI(f_prim, bas_i, bas_j, bas_k, bas_l):
    li, lj = bas_i.angular_momentum, bas_j.angular_momentum
    lk, ll = bas_k.angular_momentum, bas_l.angular_momentum
    ... # 为简洁起见省略代码

    @lru_cache(10000)
    def trr_adapter(ai, aj, ak, al):
        return primitive_trr(li, lj, lk, ll, ai, aj, ak, al,
                            Ra, Rb, Rc, Rd)

    def contracted_trr(ix, iy, iz, kx, ky, kz):
        eri_2c = 0.
        for ai, ci in zip(bas_i.exponents, norm_ci):
            for aj, cj in zip(bas_j.exponents, norm_cj):
                for ak, ck in zip(bas_k.exponents, norm_ck):
                    for al, cl in zip(bas_l.exponents, norm_cl):
                        trr = trr_adapter(ai, aj, ak, al)
                        eri_2c += ci*cj*ck*cl * trr(ix, iy, iz, kx, ky, kz)
        return eri_2c

    def hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz, lx, ly, lz):
        ...
        return contracted_trr(ix, iy, iz, kx, ky, kz)
    ...
```

早期收缩算法的程序结构将收缩代码与RR代码耦合在一起。这种耦合使递归DP函数的优化过程变得复杂。为了保持代码示例的简洁性，本书将省略早期收缩算法的实现。

##### 12.1.3.6 ERI的单元测试

到目前为止，我们已经开发了使用自顶向下DP方法计算重叠积分和ERI的程序。虽然这不是计算积分的有效实现，但采用DP方法的程序严格遵循数学方程。该程序易于开发和维护，可以作为未来调试和优化的参考。在此阶段，建立单元测试至关重要，以确保任何未来的优化都能重现此版本的结果。

这里，我们在与源代码相同的目录中创建了一个名为 `test_eri.py` 的测试文件。这种设置允许我们导入刚刚在目录中开发的模块。如果您已将积分代码开发为一个包（目录中包含 `__init__.py` 文件），则测试代码应通过包路径或使用相对导入（`from . import`）来导入模块。

```
from basis import CGTO, n_cart, gto_offsets
from eri_MD import contracted_ERI
import eri_MD
import eri_OS
import eri_rys

prim_gtos = '''
- angular_momentum: 0
  exponents: [0.75]
  coefficients: [1.0]
  coordinates: [0.3, 0.0, 1.0]
- angular_momentum: 1
  exponents: [0.32]
  coefficients: [1.0]
  coordinates: [0.2, 1.9, 0.0]
- angular_momentum: 2
  exponents: [0.51]
  coefficients: [1.0]
  coordinates: [0.5, 0.0, 0.5]
'''

def new_gtos():
    gtos = (CGTO.from_bse('STO-3G', 'C', np.array([0.1, 0.5, 0.8]))
            + CGTO.from_yaml(prim_gtos))
    return gtos

def get_eri_tensor(f, gtos):
    offsets = gto_offsets(gtos)
    nao = offsets[-1]
    buf = np.empty((nao, nao, nao, nao))
    for i, bas_i in enumerate(gtos):
        i0, i1 = offsets[i], offsets[i+1]
        for j, bas_j in enumerate(gtos):
            j0, j1 = offsets[j], offsets[j+1]
            for k, bas_k in enumerate(gtos):
                k0, k1 = offsets[k], offsets[k+1]
                for l, bas_l in enumerate(gtos):
                    l0, l1 = offsets[l], offsets[l+1]
                    buf[i0:i1,j0:j1,k0:k1,l0:l1] = \
                        contracted_ERI(f, bas_i, bas_j, bas_k, bas_l)
    return buf
```

```
def test_eri_MD():
    gtos = new_gtos()
    V = get_eri_tensor(eri_MD.primitive_ERI, gtos)
    assert abs(abs(V).sum() - 1277.9590013752) < 1e-8
```

```
def test_eri_OS():
    gtos = new_gtos()
    V = get_eri_tensor(eri_OS.primitive_ERI, gtos)
    assert abs(abs(V).sum() - 1277.9590013752) < 1e-8
```

```
def test_eri_rys():
    gtos = new_gtos()
    V = get_eri_tensor(eri_rys.primitive_ERI, gtos)
    assert abs(abs(V).sum() - 1277.9590013752) < 1e-8
```

我们可以执行以下命令来运行单元测试。

```
$ pytest -v test_eri.py
```

我们在此演示的单元测试在优化积分代码时可作为快速回归检查。我们可以频繁地运行这些测试，以确保每次对代码进行的更改都不会改变输出。然而，作为初始测试套件，它们并未涵盖优化过程中可能出现的边界情况或数值稳定性问题。设计有效的测试是一项具有挑战性的任务，需要大量的努力、专业知识和对算法的深入理解。在代码开发过程中可以逐步添加更多测试。

#### 12.1.4 将递归转换为迭代

由于函数调用和 `lru_cache` 查找相关的开销，递归通常比迭代效率低。一种更高效的方法是使用嵌套的for循环迭代来生成中间张量。

在第9章中，我们讨论了将递归代码转换为迭代代码的过程。这个过程涉及分析变量依赖关系、for循环迭代的顺序以及问题规模。为了便于这种分析，我们利用LRU缓存来捕获DP状态之间的依赖关系。如下面的代码片段所示，我们使用有序字典自定义了 `lru_cache` 函数。

```
def lru_cache(f):
    cache = {}
    def f_cached(*args):
        if args in cache:
            return cache[args]
        result = f(*args)
        cache[args] = result
        return result
    f_cached._cache = cache
    return f_cached
```

在运行小型测试系统后，字典的键揭示了DP状态生成的顺序。由此，我们可以推断出迭代顺序。此外，缓存键的数量表示DP问题的上界。
例如，通过将此 `lru_cache` 实现用于重叠函数，我们可以轻松确定DP状态数组所需的形状。显然，DP状态数组的形状由 (li+lj+1, lj+1) 控制。

```
@lru_cache
def get_S(i, j):
    if i < 0 or j < 0:
        return 0.
    if i == j == 0:
        return (np.pi/aij)**.5 * np.exp(-theta_ij*Rab**2)
    if j == 0:
        if i == 1:
            return Rpa * get_S(i-1, j)
        return (i-1)/(2*aij) * get_S(i-2, j) + Rpa * get_S(i-1, j)
    return Rab * get_S(i, j-1) + get_S(i+1, j-1)

get_S(2, 2)
keys = get_S._cache.keys()
print(max(i for i, j in keys)) # 4
print(max(j for i, j in keys)) # 2
print(keys) # dict_keys([(0, 0), (1, 0), (2, 0), (3, 0), (2, 1), (4, 0), (3, 1), (2, 2)])
```

图 12.2 展示了DP状态如何生成的示意图。从该图中，我们可以推断出应该首先迭代 i（在最内层循环中），然后迭代 j。j 的迭代范围从 0 到 lj，而 i 的迭代范围取决于 j 的值。这些迭代可以构建成以下嵌套的for循环配置：

## 504 第12章 积分求值

![img/74e895dd743e9154cc4757af34beb267_510_0.png](img/74e895dd743e9154cc4757af34beb267_510_0.png)

图 12.2
重叠积分中中间动态规划状态的依赖关系。

```python
for j in range(lj+1):
    for i in range(li+lj+1-j):
```

因此，重叠积分可以通过以下迭代代码计算：

```python
def primitive_overlap(li, lj, ai, aj, Ra, Rb):
    ... # 为简洁起见省略代码
    lij = li + lj
    S = np.zeros((lij+1, lj+1, 3))
    for j in range(lj+1):
        for i in range(lij+1-j):
            if j > 0:
                S[i,j] = S[i+1,j-1] + Rab * S[i,j-1]
            elif i > 1:
                S[i,j] = Rpa * S[i-1,j] + (i-1)/(2*aij) * S[i-2,j]
            elif i == 1:
                S[1,0] = Rpa * S[0,0]
            else:
                S[0,0] = (np.pi/aij)**.5 * np.exp(-theta_ij * Rab**2)
    ...
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            overlap[i,j] = S[ix,jx,0] * S[iy,jy,1] * S[iz,jz,2]
    return overlap
```

使用类似的方法，我们可以将递归动态规划代码转换为ERI程序的迭代代码。

##### 12.1.4.1 McMurchie-Davidson算法

在MD算法中，我们需要实现$R$和$E$张量的迭代代码。

$R$张量是一个三维张量。然而，需要一个四索引数组来存储$R$的中间动态规划状态：一个索引$n$表示阶数，三个索引$t$、$u$和$v$表示三个笛卡尔分量。在递归代码中，每当每个笛卡尔索引减少1时，阶数索引$n$就增加1。$n$可以达到的最大值等于三个笛卡尔索引之和。因此，给定$t$、$u$和$v$的上限$l$，动态规划状态数组的大小为$(3l + 1, l + 1, l + 1, l + 1)$。$t$、$u$和$v$之间没有依赖关系。$t$、$u$和$v$的三重嵌套循环可以按任意顺序放置。以下是计算$R$张量的迭代代码：

```python
def get_R_tensor(l, theta, Rpq):
    Rt = np.zeros((l*3+1, l+1, l+1, l+1))
    for t in range(l+1):
        for u in range(l+1):
            for v in range(l+1):
                for n in range(l*3):
                    if t > 1:
                        Rt[n,t,u,v] = (t-1) * Rt[n+1,t-2,u,v]
                        Rt[n,t,u,v] += Rpq[0] * Rt[n+1,t-1,u,v]
                    elif t == 1:
                        Rt[n,1,u,v] = Rpq[0] * Rt[n+1,0,u,v]
                    elif u > 1:
                        Rt[n,t,u,v] = (u-1) * Rt[n+1,t,u-2,v]
                        Rt[n,t,u,v] += Rpq[1] * Rt[n+1,t,u-1,v]
                    elif u == 1:
                        Rt[n,t,1,v] = Rpq[1] * Rt[n+1,t,0,v]
                    elif v > 1:
                        Rt[n,t,u,v] = (v-1) * Rt[n+1,t,u,v-2]
                        Rt[n,t,u,v] += Rpq[2] * Rt[n+1,t,u,v-1]
                    elif v == 1:
                        Rt[n,t,u,1] = Rpq[2] * Rt[n+1,t,u,0]
                    else: # t == u == v == 0
                        Rt[n,0,0,0] = (-2*theta)**n \
                            * boys(n, theta*np.array(Rpq).dot(Rpq))
    return Rt[0]
```

在递归的`get_E_cart_components`函数中，动态规划状态由三个整数索引：辅助索引$t$，以及笛卡尔幂次索引$i$和$j$。$i$和$j$之间没有依赖关系。然而，$i$和$j$都依赖于$t$。$t$的最大值是$i$和$j$最大值之和。然后我们可以推导出计算$E$张量每个笛卡尔分量的迭代代码。

```python
def get_E_cart_components(li, lj, ai, aj, Ra, Rb):
    ... # 为简洁起见省略代码
    lij = li + lj
    E_cart = np.zeros((li+1, lj+1, lij+1, 3))
    for j in range(lj+1):
        for i in range(li+1):
            for t in range(lij+1):
                if t > 0:
                    val = 0
                    if i > 0:
                        val += i*E_cart[i-1,j,t-1] / (2*aij*t)
                    if j > 0:
                        val += j*E_cart[i,j-1,t-1] / (2*aij*t)
                    E_cart[i,j,t] = val
                elif j > 0:
                    E_cart[i,j,0] = Rpb * E_cart[i,j-1,0] + E_cart[i,j-1,1]
                elif i > 0:
                    E_cart[i,j,0] = Rpa * E_cart[i-1,j,0] + E_cart[i-1,j,1]
                else: # i == j == t == 0
                    E_cart[0,0,0] = np.exp(-theta_ij * Rab**2)
    return E_cart
```

##### 12.1.4.2 Obara-Saika算法

在OS算法中，我们需要重写VRR、TRR和HRR张量的递归动态规划函数。

对于VRR张量，动态规划状态数组的大小和变量依赖关系与MD算法中的$R$张量相似。我们可以如下创建VRR张量的迭代代码。

```python
Kabcd = 2*np.pi**2.5/(aij*akl*(aij+akl)**.5)
Kabcd *= np.exp(-theta_ij*Rab.dot(Rab) - theta_kl*Rcd.dot(Rcd))
lij = li + lj
lkl = lk + ll
l4 = lij + lkl
vrr = np.empty((l4*3+1, l4+1,l4+1,l4+1))
for ix in range(l4+1):
    for iy in range(l4+1):
        for iz in range(l4+1):
            for ni in range(l4*3):
                if ix > 0:
                    val = Xpa*vrr[ni, ix-1, iy, iz]
                    val -= theta/aij*Xpq*vrr[ni+1, ix-1, iy, iz]
                    if ix > 1:
                        val += (ix-1)*.5/aij * (vrr[ni, ix-2, iy, iz] - theta/aij*vrr[ni+1, ix-2, iy, iz])
                    vrr[ni,ix,iy,iz] = val
                elif iy > 0:
                    val = Ypa*vrr[ni, ix, iy-1, iz]
                    val -= theta/aij*Ypq*vrr[ni+1, ix, iy-1, iz]
                    if iy > 1:
                        val += (iy-1)*.5/aij * (vrr[ni, ix, iy-2, iz] - theta/aij*vrr[ni+1, ix, iy-2, iz])
                    vrr[ni,ix,iy,iz] = val
                elif iz > 0:
                    val = Zpa*vrr[ni, ix, iy, iz-1]
                    val -= theta/aij*Zpq*vrr[ni+1, ix, iy, iz-1]
                    if iz > 1:
                        val += (iz-1)*.5/aij * (vrr[ni, ix, iy, iz-2] - theta/aij*vrr[ni+1, ix, iy, iz-2])
                    vrr[ni,ix,iy,iz] = val
                else:
                    vrr[ni,0,0,0] = Kabcd * boys(ni, theta*Rpq.dot(Rpq))
```

对于TRR张量，动态规划状态数组的特征是六个索引：三个笛卡尔分量中每个分量有两个索引。在每个笛卡尔分量内的两个索引之间可以找到依赖关系，而不同笛卡尔分量之间不存在依赖关系。这里，我们推导出TRR张量的迭代代码：

```python
from itertools import product
l4 = lij + lkl
Xjl, Yjl, Zjl = -(aj*Rab+al*Rcd)/akl
trr = np.empty((l4+1,l4+1,l4+1, lkl+1,lkl+1,lkl+1))
for kx, ky, kz in product(range(lkl+1), range(lkl+1), range(lkl+1)):  # (1)
    for ix in range(l4+1-kx):                                          # (2)
        for iy in range(l4+1-ky):                                      # (3)
            for iz in range(l4+1-kz):                                  # (4)
                if kx > 0:
                    val = Xjl * trr[ix,iy,iz,kx-1,ky,kz]
                    val -= aij/akl * trr[ix+1,iy,iz,kx-1,ky,kz]
                    if kx > 1:
                        val += (kx-1)*.5/akl * trr[ix,iy,iz,kx-2,ky,kz]
                    if ix > 0:
                        val += ix*.5/akl * trr[ix-1,iy,iz,kx-1,ky,kz]
                    trr[ix,iy,iz,kx,ky,kz] = val
                elif ky > 0:
                    val = Yjl * trr[ix,iy,iz,kx,ky-1,kz]
                    val -= aij/akl * trr[ix,iy+1,iz,kx,ky-1,kz]
                    if ky > 1:
                        val += (ky-1)*.5/akl * trr[ix,iy,iz,kx,ky-2,kz]
                    if iy > 0:
                        val += iy*.5/akl * trr[ix,iy-1,iz,kx,ky-1,kz]
                    trr[ix,iy,iz,kx,ky,kz] = val
                elif kz > 0:
                    val = Zjl * trr[ix,iy,iz,kx,ky,kz-1]
                    val -= aij/akl * trr[ix,iy,iz+1,kx,ky,kz-1]
                    if kz > 1:
                        val += (kz-1)*.5/akl * trr[ix,iy,iz,kx,ky,kz-2]
                    if iz > 0:
                        val += iz*.5/akl * trr[ix,iy,iz-1,kx,ky,kz-1]
                    trr[ix,iy,iz,kx,ky,kz] = val
                else:
                    trr[ix,iy,iz,0,0,0] = vrr[0,ix,iy,iz]
```

在第(1)行，三个笛卡尔分量的循环顺序是灵活的。然而，在每个笛卡尔分量内，第一个索引的循环必须嵌套在第二个索引的循环内。如第(2)至(4)行所示，内层和外层索引的迭代范围是耦合的。

对于HRR张量，依赖关系仅发生在每个电子的索引内。两个电子的HRR迭代可以分别执行，从而得到以下迭代代码：

```python
hrr = np.zeros((lij+1,lij+1,lij+1, lkl+1,lkl+1,lkl+1, ll+1,ll+1,ll+1))
hrr[:,:,:,:,:,:,0,0,0] = trr[:lij+1,:lij+1,:lij+1]
for lx, ly, lz in product(range(ll+1), range(ll+1), range(ll+1)):
    for kx in range(lkl+1-lx):
        for ky in range(lkl+1-ly):
            for kz in range(lkl+1-lz):
                if lx > 0:
                    hrr[:,:,:,kx,ky,kz,lx,ly,lz] = \
                        ( hrr[:,:,:,kx+1,ky,kz,lx-1,ly,lz] +
                          Xcd * hrr[:,:,:,kx  ,ky,kz,lx-1,ly,lz])
                elif ly > 0:
                    hrr[:,:,:,kx,ky,kz,lx,ly,lz] = \
                        ( hrr[:,:,:,kx,ky+1,kz,lx,ly-1,lz] +
                          Ycd * hrr[:,:,:,kx,ky  ,kz,lx,ly-1,lz])
                elif lz > 0:
                    hrr[:,:,:,kx,ky,kz,lx,ly,lz] = \
                        ( hrr[:,:,:,kx,ky,kz+1,lx,ly,lz-1] +
                          Zcd * hrr[:,:,:,kx,ky,kz  ,lx,ly,lz-1])

eri = np.zeros((lij+1, lij+1, lij+1, lj+1, lj+1, lj+1,
                lk+1,  lk+1,  lk+1,  ll+1, ll+1, ll+1))
```

eri[:,:,:,0,0,0] = hrr[:,:,:lk+1,:lk+1,:lk+1]
for jx, jy, jz in product(range(lj+1),range(lj+1),range(lj+1)):
    for ix in range(lij+1-jx):
        for iy in range(lij+1-jy):
            for iz in range(lij+1-jz):
                if jx > 0:
                    eri[ix,iy,iz,jx,jy,jz] = (eri[ix+1,iy,iz,jx-1,jy,jz] +
                                                Xab * eri[ix  ,iy,iz,jx-1,jy,jz])
                elif jy > 0:
                    eri[ix,iy,iz,jx,jy,jz] = (eri[ix,iy+1,iz,jx,jy-1,jz] +
                                                Yab * eri[ix,iy  ,iz,jx,jy-1,jz])
                elif jz > 0:
                    eri[ix,iy,iz,jx,jy,jz] = (eri[ix,iy,iz+1,jx,jy,jz-1] +
                                                Zab * eri[ix,iy,iz  ,jx,jy,jz-1])

##### 12.1.4.3 Rys求积算法

Rys ERI算法涉及为三个笛卡尔分量中的每一个分别构建TRR和HRR张量。其问题规模和变量依赖关系与OS方案中的TRR和HRR张量相似。我们可以推导出Rys ERI算法的迭代代码，如下所示。

```
l4 = lij + lkl
trr = np.zeros((l4+1,lkl+1,3,nroots))
for k in range(lkl+1):
    for i in range(l4+1):
        if i == k == 0:
            trr[0,0] = np.ones((3,nroots))
        elif k == 0:
            trr[i,k] = (Rpa - Rpq*theta/aij*rt) * trr[i-1,k]
            trr[i,k] += (i-1)*.5/aij*(1-theta/aij*rt) * trr[i-2,k]
        elif i == 0:
            trr[i,k] = (Rqc + Rpq*theta/akl*rt) * trr[i,k-1]
            trr[i,k] += (k-1)*.5/akl*(1-theta/akl*rt) * trr[i,k-2]
        else:
            trr[i,k] = (Rqc + Rpq*theta/akl*rt) * trr[i,k-1]
            trr[i,k] += (k-1)*.5/akl*(1-theta/akl*rt) * trr[i,k-2]
            trr[i,k] += i*.5/(aij+akl)*rt * trr[i-1,k-1]

hrr = np.zeros((lij+1, lj+1, lkl+1, ll+1, 3, nroots))
for j in range(lj+1):
    for i in range(lij+1-j):
        for l in range(ll+1):
            for k in range(lkl+1-l):
                if j > 0:
                    hrr[i,j,k,l] = hrr[i+1,j-1,k,l] + Rab*hrr[i,j-1,k,l]
                elif l > 0:
                    hrr[i,j,k,l] = hrr[i,j,k+1,l-1] + Rcd*hrr[i,j,k,l-1]
                else:
                    hrr[i,0,k,0] = trr[i,k]
```

#### 12.1.5 消除分支与调整迭代

通过将递归函数转换为迭代代码，我们消除了函数调用、哈希和缓存查找的开销。然而，生成的迭代代码很可能仍是一个初步实现。在考虑编译优化之前，有几个问题需要解决，包括：

-   最内层循环中的 if-else 分支。此问题会导致额外的计算开销并破坏执行流水线。
-   浪费的中间状态。动态规划状态数组中的一些中间状态是不必要的。为了避免浪费计算资源，可以通过设置适当的迭代范围来省略它们。
-   低效的数组访问模式。动态规划状态数组中的数组访问模式未经过优化，这可能导致缓存未命中和较高的内存访问延迟。

为了消除最内层循环中的 if-else 分支，我们可以重新排列分支和 for 循环迭代的顺序。这涉及将分支移动到外层循环，并为每个条件展开 for 循环代码块。以重叠积分为例，S[0,0] 和 S[1,0] 是可以从循环中提取的特殊情况。其他元素在迭代代码中使用 RR 公式计算。重叠积分函数可以优化如下：

```
def primitive_overlap(li, lj, ai, aj, Ra, Rb):
    ... # 为简洁起见省略代码
    lij = li + lj
    S = np.zeros((lij+1, lj+1, 3))
    S[0,0] = (np.pi/aij)**.5 * np.exp(-theta_ij * Rab**2)
    if lij > 0:
        S[1,0] = Rpa * S[0,0]
        for i in range(1, lij):
            S[i+1,0] = Rpa * S[i,0] + i/(2*aij) * S[i-1,0]
    for j in range(1, lj+1):
        for i in range(lij+1-j):
            S[i,j] = Rab * S[i,j-1] + S[i+1,j-1]
    ...
```

类似的过程可以应用于优化 ERI 迭代代码，此处我们将省略。

### 12.1 高斯型轨道的解析积分计算

接下来，让我们考察 MD 和 OS ERI 算法中不必要的中间状态。

在 MD 方案中，5-索引张量 $E$ 是高度稀疏的。$E_{tuv}^{ij}$ 的下标 $t, u, v$ 与乘积 $\chi_i(\mathbf{r})\chi_j(\mathbf{r})$ 的笛卡尔幂次相关。它们受约束 $t + u + v \leq l_i + l_j$，其中 $l_i$ 和 $l_j$ 是两个 GTO 的角动量。复合索引 $tuv$ 的大小等于

$$\frac{(l_i + l_j + 1)(l_i + l_j + 2)(l_i + l_j + 3)}{6}$$

通过合并 $t, u, v$ 索引，$E$ 张量可以压缩为一个三索引张量。

```
def get_E_tensor(li, lj, ai, aj, Ra, Rb):
    Ex, Ey, Ez = get_E_cart_components(li, lj, ai, aj, Ra, Rb)
    lij = li + lj
    Et = np.empty(((li+1)*(li+2)//2, (lj+1)*(lj+2)//2,
                   (lij+1)*(lij+2)*(lij+3)//6))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            for n, (t, u, v) in enumerate(reduced_cart_iter(lij)):
                Et[i,j,n] = Ex[ix,jx,t] * Ey[iy,jy,u] * Ez[iz,jz,v]
    return Et
```

这里，我们引入了以下生成器，以将笛卡尔幂次的约束纳入嵌套迭代：

```
def reduced_cart_iter(n):
    '''笛卡尔分量的嵌套循环，满足 x+y+z <= n'''
    for x in range(n+1):
        for y in range(n+1-x):
            for z in range(n+1-x-y):
                yield x, y, z
```

当应用收缩方程 (12.27) 与压缩后的 $E$ 张量时，$t, u, v$ 和 $e, f, g$ 的迭代范围减小了。这导致在以下代码中使用了复合索引 $ij$ 和 $kl$。

```
def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    ... # 为简洁起见省略代码
    nf_ij = (lij+1)*(lij+2)*(lij+3)//6
    nf_kl = (lkl+1)*(lkl+2)*(lkl+3)//6
    Rt = get_R_tensor(li+lj+lk+ll, theta, Rpq)
    Rt2 = np.empty((nf_kl, nf_ij))
    for kl, (e, f, g) in enumerate(reduced_cart_iter(lkl)):
        phase = (-1)**(e+f+g)
        for ij, (t, u, v) in enumerate(reduced_cart_iter(lij)):
            Rt2[kl,ij] = phase * Rt[t+e,u+f,v+g]

    Etab = get_E_tensor(li, lj, ai, aj, Ra, Rb)
    Etcd = get_E_tensor(lk, ll, ak, al, Rc, Rd)
    gcd = np.dot(Rt2.T, Etcd.reshape(nfk*nfl,nf_kl).T)
    eri = np.dot(Etab.reshape(nfi*nfj,nf_ij), gcd)
    eri *= 2*np.pi**2.5/(aij*akl*(aij+akl)**.5)
    return eri
```

复合索引的大小小于嵌套的 `tuv` 或 `efg` 索引。因此，张量收缩使用更小的张量执行，从而需要更少的浮点运算。

类似地，在构建 $R$ 张量时，下标 $tuv$ 受约束 $t + u + v \le l$，其中 $l$ 表示壳四重态中四个 GTO 的总角动量，等于 $l_i + l_j + l_k + l_l$。第 12.1.4.1 节中给出的迭代代码可以调整如下：

```
def get_R_tensor(l, theta, Rpq):
    ... # 为简洁起见省略代码
    Rt = np.zeros((l*3+1, l+1, l+1, l+1))
    for t, u, v in reduced_cart_iter(l):
        for n in range(l*3):
            if t > 1:
                Rt[n,t,u,v] = (t-1) * Rt[n+1,t-2,u,v]
                Rt[n,t,u,v] += Rpq[0] * Rt[n+1,t-1,u,v]
            elif t == 1:
                Rt[n,1,u,v] = Rpq[0] * Rt[n+1,0,u,v]
            ...
```

在 `get_R_tensor` 函数中，我们观察到索引 $t - 1$、$u - 1$ 和 $v - 1$ 仅在迭代内执行，并且只有一个与 $n$ 的增量耦合。根据这一观察，我们可以得出结论：$n$ 的最大值为 $l$，受约束 $n + t + u + v \le l$。因此，$R$ 张量的迭代可以细化如下：

```
def get_R_tensor(l, theta, Rpq):
    ...
    Rt = np.zeros((l+1, l+1, l+1, l+1))
    for t, u, v in reduced_cart_iter(l):
        for n in range(l+1-t-u-v):
            if t > 1:
                Rt[n,t,u,v] = (t-1) * Rt[n+1,t-2,u,v]
                Rt[n,t,u,v] += Rpq[0] * Rt[n+1,t-1,u,v]
            elif t == 1:
```

Rt[n,1,u,v] = Rpq[0] * Rt[n+1,0,u,v]
...

优化后的迭代总共生成

$$\frac{(l+1)(l+2)(l+3)(l+4)}{24}$$

个DP状态。相比之下，朴素的for循环迭代生成 $3l(l+1)^3$ 个DP状态。该优化将计算成本降低了约72倍。

在OS算法的VRR实现中，可以观察到类似的排他模式。对于TRR张量 $trr[ix,iy,iz,kx,ky,kz]$，角动量存在多个约束条件

$$i_x + i_y + i_z \le l_{ij}, \quad (12.57)$$
$$k_x + k_y + k_z \le l_{kl}, \quad (12.58)$$
$$i_x + i_y + i_z + k_x + k_y + k_z \le l_{ij} + l_{kl}. \quad (12.59)$$

对于第12.1.4.2节中的代码实现，TRR张量的迭代范围可以细化为

```
l4 = lij + lkl
for kx, ky, kz in reduced_cart_iter(lkl):
    ksum = kx + ky + kz
    for ix, iy, iz in reduced_cart_iter(l4-ksum):
        if kx > 0:
            val = -(aj*Xab+al*Xcd)/akl * trr[ix,iy,iz,kx-1,ky,kz]
            val -= aij/akl * trr[ix+1,iy,iz,kx-1,ky,kz]
            if kx > 1:
                val += (kx-1)*.5/akl * trr[ix,iy,iz,kx-2,ky,kz]
            if ix > 0:
                val += ix*.5/akl * trr[ix-1,iy,iz,kx-1,ky,kz]
            trr[ix,iy,iz,kx,ky,kz] = val
        ...
```

这种迭代范围的优化也可以应用于第12.1.4.2节中的HRR张量实现。

如果积分完全在Python中计算，这些中间张量的索引结构和顺序对性能影响较小。然而，当数组索引通过编译技术（第12.1.6节）进行优化时，其影响可能变得更加显著。在这种情况下，在采用编译优化之前，考虑数组的布局并进行必要的调整是有益的。

在前面展示的积分代码中，张量使用 `np.zeros` 或 `np.empty` 分配，因此按C顺序排列。为了利用这种内存访问模式，通常将最后一个索引的迭代放在最内层循环中更为高效。这可以通过重新排列张量索引或循环顺序来实现。例如，在前面展示的MD收缩代码中，Rt2数组的分配使得索引ij放在最后。这种分配与循环顺序一致。

在函数 `get_R_tensor` 中，R张量的第一个索引在最内层循环中被访问，这可能导致低效的内存访问。改变循环顺序可以使内存访问与R张量的结构对齐。随着索引n的迭代被移到最外层循环，由于n对n+1的依赖性，我们必须反转其迭代方向。

```python
def get_R_tensor(l, theta, Rpq):
    ... # 为简洁起见省略代码
    for n in range(l-1, -1, -1):
        for t, u, v in reduced_cart_iter(l-n):
            if t > 1:
                Rt[n,t,u,v] = (t-1) * Rt[n+1,t-2,u,v]
                Rt[n,t,u,v] += Rpq[0] * Rt[n+1,t-1,u,v]
            elif t == 1:
                Rt[n,1,u,v] = Rpq[0] * Rt[n+1,0,u,v]
            ...
```

这种循环交换优化很容易引入错误。在优化过程中，细化并频繁运行单元测试以确保所有更改的正确性至关重要。

在第12.1.4.2节的HRR实现中，HRR张量的前导维度中的一个子张量在最内层循环中被操作。由于非连续内存访问，访问该子张量内的数据可能效率低下。因此，这些迭代应移到外层循环。

```python
... # 为简洁起见省略代码
hrr = np.zeros((lij+1,lij+1,lij+1, lkl+1,lkl+1,lkl+1, ll+1,ll+1,ll+1))
hrr[:,:,:,:,:,:,0,0,0] = trr[:lij+1,:lij+1,:lij+1]
for ix, iy, iz in product(range(lij+1), range(lij+1), range(lij+1)):
    lx = 0
    ly = 0
    for lz in range(1, ll+1-ly):
        lsum = lx + ly + lz
        for kx, ky, kz in reduced_cart_iter(lkl-lsum):
            hrr[ix,iy,iz,kx,ky,kz,lx,ly,lz] = \
                (     hrr[ix,iy,iz,kx,ky,kz+1,lx,ly,lz-1] +
                Zcd * hrr[ix,iy,iz,kx,ky,kz  ,lx,ly,lz-1])
    for ly in range(1, ll+1-lx):
        for lz in range(ll+1-ly):
            lsum = lx + ly + lz
            for kx, ky, kz in reduced_cart_iter(lkl-lsum):
                hrr[ix,iy,iz,kx,ky,kz,lx,ly,lz] = \
                    (       hrr[ix,iy,iz,kx,ky+1,kz,lx,ly-1,lz] +
                    Ycd * hrr[ix,iy,iz,kx,ky   ,kz,lx,ly-1,lz])
    for lx in range(1, ll+1):
        for ly in range(ll+1-lx):
            for lz in range(ll+1-lx-ly):
                lsum = lx + ly + lz
                for kx, ky, kz in reduced_cart_iter(lkl-lsum):
                    hrr[ix,iy,iz,kx,ky,kz,lx,ly,lz] = \
                        (       hrr[ix,iy,iz,kx+1,ky,kz,lx-1,ly,lz] +
                        Xcd * hrr[ix,iy,iz,kx   ,ky,kz,lx-1,ly,lz]))
```

#### 12.1.6 使用Numba JIT编译进行优化

在这个阶段，我们采用编译技术来增强积分程序的性能。Numba和Cython是两种流行的Python代码编译选择。

让我们从使用Numba进行即时编译开始。将Numba的JIT应用于编译我们之前展示的积分函数可以加速程序，但加速效果可能有限。为了充分利用Numba JIT编译器的潜力，可以对积分代码进行一些调整。

### 扩展NumPy ufuncs

建议将所有NumPy ufuncs和广播代码替换为显式的for循环迭代，特别是对于嵌套循环中的操作。例如，在我们之前展示的重叠积分的迭代代码中，

```
for j in range(lj+1):
    for i in range(lij+1-j):
        S[i,j] = S[i+1,j-1] + Rab * S[i,j-1]
```

算术计算和赋值涉及三个笛卡尔方向上的广播操作。这段广播代码应该使用循环块重写。

```
for j in range(lj+1):
    for i in range(lij+1-j):
        for m in range(3):
            S[i,j,m] = S[i+1,j-1,m] + Rab[m] * S[i,j-1,m]
```

尽管Numba为这些操作提供了自动循环展开，但手动实现的for循环有时更高效。在Numba生成的代码中，每个ufunc或广播语句都会产生额外的开销，用于检索数组结构信息、执行连续性检查和确定循环边界。这些额外步骤的成本通常微不足道。然而，对于小数组块或在循环中重复执行时，其累积开销不可忽视。

### 使用非Python模式的JIT

`@numba.njit` 装饰器可用于在 `non-python` 模式下编译计算密集型函数。在这种JIT模式下，任何涉及Python对象或Python函数的语句都可能产生警告和错误。我们需要相应地调整代码，包括：

- 将Pythonic迭代器（如 `enumerate`、`zip` 和生成器）替换为使用 `range()` 函数的基本迭代。此操作与第9章中建议的纯Python代码优化实践相反。
- 将 `np.einsum` 替换为 `np.dot`。`np.dot` 可以被Numba捕获并编译为BLAS函数。
- 将 `scipy.special` 函数替换为NumPy或 `math` 库中的等效函数[6]。应注意，Numba对某些NumPy模块的支持有限，例如 `np.fft` 或 `np.polynomials`。如果代码使用这些模块中的函数，可能需要变通方法或重新设计算法。

### 循环展开

在Rys求积算法中，三个笛卡尔分量的RR公式是独立的。可以展开三个笛卡尔分量的循环，以略微减少for循环中的分支成本。第12.1.4.3节中的HRR迭代代码可以展开如下：

```
... # 为简洁起见省略代码
I4dx, I4dy, I4dz = hrr = np.zeros((3, lij+1, ljl+1, lkl+1, ll+1, nroots))
Xab, Yab, Zab = Rab
Xcd, Ycd, Zcd = Rcd
for i in range(lij+1):
    for k in range(lkl+1):
        for n in range(nroots):
            I4dx[i,0,k,0,n] = trr[i,k,0,n]
            I4dy[i,0,k,0,n] = trr[i,k,1,n]
            I4dz[i,0,k,0,n] = trr[i,k,2,n]
for i in range(lij+1):
    for l in range(1, ll+1):
        for k in range(lkl+1-l):
            for n in range(nroots):
                I4dx[i,0,k,l,n] = I4dx[i,0,k+1,l-1,n] + Xcd * I4dx[i,0,k,l-1,n]
                I4dy[i,0,k,l,n] = I4dy[i,0,k+1,l-1,n] + Ycd * I4dy[i,0,k,l-1,n]
                I4dz[i,0,k,l,n] = I4dz[i,0,k+1,l-1,n] + Zcd * I4dz[i,0,k,l-1,n]
for j in range(lj):
    for i in range(lij-j):
```

for k in range(lk+1):
    for l in range(ll+1):
        for n in range(nroots):
            I4dx[i,j+1,k,l,n] = I4dx[i+1,j,k,l,n] + Xab * I4dx[i,j,k,l,n]
            I4dy[i,j+1,k,l,n] = I4dy[i+1,j,k,l,n] + Yab * I4dy[i,j,k,l,n]
            I4dz[i,j+1,k,l,n] = I4dz[i+1,j,k,l,n] + Zab * I4dz[i,j,k,l,n]

需要注意的是，循环展开可能会干扰SIMD向量化。然而，在本例中，最内层循环的长度（即Rys多项式根的数量）通常很小（一般小于10）。与for循环中的分支开销相比，SIMD向量化带来的性能提升预计非常有限。

## 优化数组寻址效率

访问高维NumPy数组中的一个元素时，过程涉及多次整数乘法和加法，以将数组下标转换为内存地址。这种转换会带来显著的开销，特别是对于维度很多的数组。例如，第12.1.4.2节中描述的OS方案中的`hrr`张量是一个9维数组。其内存地址计算如下：

```
sum(hrr.shape[i] * hrr.strides[i] for i in range(9))
```

这涉及9次乘法和8次加法。为了减少这种开销，一种方法是使用更低维度的中间张量，例如下面示例中的`sub`张量。

```
... # 为简洁起见省略代码
nfk = n_cart(lk)
nfl = n_cart(ll)
sub = np.empty((lkl+1,lkl+1,lkl+1, ll+1,ll+1,ll+1))
hrr = np.empty((lij+1,lij+1,lij+1, lj+1,lj+1,lj+1, nfk*nfl))
for ix in range(lij+1):
    for iy in range(lij+1-ix):
        for iz in range(lij+1-ix-iy):
            for kx in range(lkl+1):
                for ky in range(lkl+1-kx):
                    for kz in range(lkl+1-kx-ky):
                        sub[kx,ky,kz,0,0,0] = trr[ix,iy,iz,kx,ky,kz]
    lx, ly = 0, 0
    for lz in range(1, ll+1):
        lsum = lx + ly + lz
        for kx in range(lkl+1-lsum):
            for ky in range(lkl+1-lsum-kx):
                for kz in range(lkl+1-lsum-kx-ky):
                    sub[kx,ky,kz,lx,ly,lz] = \
                        (sub[kx,ky,kz+1,lx,ly,lz-1] +
                        Zcd * sub[kx,ky,kz,lx,ly,lz-1])
for ly in range(1, ll+1-lx):
    for lz in range(ll+1-lx-ly):
        ...
kl = 0
for kx in range(lk, -1, -1):
    for ky in range(lk-kx, -1, -1):
        kz = lk - kx - ky
        for lx in range(ll, -1, -1):
            for ly in range(ll-lx, -1, -1):
                lz = ll - lx - ly
                hrr[ix,iy,iz,0,0,0,kl] = sub[kx,ky,kz,lx,ly,lz]
                kl += 1
...
```

## 函数签名中的显式数据类型

与Cython中的数据类型声明不同，提供显式类型信息可以增强JIT编译，但不会提升运行时性能。*非Python*模式下的自动类型推断可以准确确定类型，这些类型与手动创建的函数签名中的类型相同。然而，显式数据类型声明仍然有益，因为它有助于防止因类型不一致而导致的错误。

## 消除Python类

Numba对Python类的支持有限，这意味着涉及Python类的函数无法使用`njit`模式编译。为了处理Python类，我们需要重新设计该类，使其与Numba的实验性功能`numba.experimental.jitclass`兼容。在JIT装饰的类中，每个属性的数据类型都应显式声明。例如，`CGTO`类可以修改如下：

```
@numba.experimental.jitclass([
    ('angular_momentum', numba.int64),
    ('exponents', numba.float64[::1]),
    ('coefficients', numba.float64[::1]),
    ('coordinates', numba.float64[::1]),
    ('norm_coefficients', numba.float64[::1]),
])
class jitCGTO:
    def __init__(self,
                 angular_momentum: int,
                 exponents: np.ndarray,
                 coefficients: np.ndarray,
                 coordinates: np.ndarray):
        self.angular_momentum = angular_momentum
        self.exponents = exponents
        self.coefficients = coefficients
        self.coordinates = coordinates
        norm = gto_norm(angular_momentum, exponents)
        norm_coefficients = norm * coefficients
```

#### 12.1.7 使用Cython编译进行优化

如第9章所述，优化Cython代码的关键策略是用类似C的变量和语句替换缓慢的Python对象和Python风格的语句。这里我们创建一个名为`_tensors.pyx`的.pyx文件，其中包含所有用于编译的函数。

大多数优化技术与Numba编译版本中使用的技术相似。特别是，我们为.pyx代码采用的优化包括：

-   用显式的for循环迭代重写NumPy ufunc和广播代码。
-   用使用`range()`函数的简单迭代替换Python风格的迭代器。
-   展开Rys求积算法中三个笛卡尔分量的循环。
-   为所有变量和函数签名指定数据类型。
-   使用类型化内存视图[7]为任何NumPy数组声明数据类型、形状和连续性。例如，Rys求积算法中的HRR张量和中间张量分配如下：

```
hrr = np.zeros((3, lij+1, ljl+1, lkl+1, ll+1, nroots))
cdef double[:,:,:,:,:,:] I4dx = hrr[0]
cdef double[:,:,:,:,:,:] I4dy = hrr[1]
cdef double[:,:,:,:,:,:] I4dz = hrr[2]
```

与Numba编译相比，这一步是Cython的额外任务。

-   使用Cython编译器指令增强NumPy数组索引的效率：

```
#cython: boundscheck=False
#cython: wraparound=False
#cython: overflowcheck.fold=False
#cython: cdivision=True
```

在此重写过程中，我们可以使用命令

```
cython -a _tensors.pyx
```

来注释.pyx文件并检查Cython化代码是否已正确优化。此处，我们不显式展示Cython化代码。基于第12.1.5节中开发的Python代码和Cython注释，读者应该能够开发出积分程序的Cython版本。

#### 12.1.8 使用元编程技术进行优化

我们开发的ERI代码使用相同的代码路径处理所有类型的GTO。然而，当处理具有低角动量的基组时，这种实现会带来显著的开销。这种开销主要源于嵌套循环内的分支以及管理高维数组所需的操作。为了减少开销，我们可以为某些基函数展开代码，特别是那些具有低角动量的基函数。

代码展开可以通过代码生成技术实现。为了最小化计算开销，我们决定以C语言输出展开后的代码，然后将C代码编译为Python程序的扩展。这里，让我们演示OS ERI方案的展开过程。类似的技术也可以应用于其他算法。

第12.1.3.3节中的递归DP函数`vrr(n, ix, iy, iz)`是第一个需要优化的函数。我们可以应用以下步骤来展开`vrr`计算代码：

1.  替换递归函数中的return语句。
    我们需要设计一个唯一的名称来表示`vrr`函数的返回值。该名称可以根据函数参数动态生成，例如`f'vrr_{n}_{ix}{iy}{iz}'`。
2.  替换函数中的计算语句。
    每个Python计算语句都应封装到一个f-string中。这些语句需要进行一些修改，例如添加数据类型和C风格的语句终止符（`;`）。这些修改应确保计算语句符合C编程语法。
3.  在f-string中将函数调用`vrr(...)`替换为`({vrr(...)})`。
    此修改可以触发代码生成器中对`vrr`函数的递归调用。请注意这些语句中使用的符号`{}`。在这些符号内执行函数调用可确保中间代码的C代码按正确顺序生成。此外，除`({vrr(...)})`调用内的引用外，对`n`、`ix`、`iy`和`iz`的任何其他引用都应由`{}`封装。
4.  对递归函数使用`lru_cache`。
    对`vrr`函数应用`lru_cache`至关重要，因为它可以防止多次生成相同的中间计算代码。

代码生成器为`vrr`生成的输出如下：

```
@lru_cache(10000)
def vrr(n, ix, iy, iz):
    val = f'vrr_{n}_{ix}{iy}{iz}'
    if iz > 0:
        print(f'double {val} = Zpa*({vrr(n,ix,iy,iz-1)}) - theta/aij*({vrr(n+1,ix,iy,iz-1)});')
        if iz > 1:
```

## 12.1 高斯型轨道的解析积分求值

```python
print(f'val += ({iz-1})*.5/aij * (({vrr(n,ix,iy,iz-2)}) - theta/aij*({vrr(n+1,ix,iy,iz-2)}));')
return val

if iy > 0:
    print(f'double {val} = Ypa*({vrr(n,ix,iy-1,iz)}) - theta/aij*({vrr(n+1,ix,iy-1,iz)});')
    if iy > 1:
        print(f'{val} += ({iy-1})*.5/aij * (({vrr(n,ix,iy-2,iz)}) - theta/aij*({vrr(n+1,ix,iy-2,iz)}));')
    return val

if ix > 0:
    print(f'double {val} = Xpa*({vrr(n,ix-1,iy,iz)}) - theta/aij*({vrr(n+1,ix-1,iy,iz)});')
    if ix > 1:
        print(f'{val} += ({ix-1})*.5/aij * (({vrr(n,ix-2,iy,iz)}) - theta/aij*({vrr(n+1,ix-2,iy,iz)}));')
    return val
print(f'double {val} = Kabcd * _boys[{n}];')
return val
```

我们可以应用类似的流程，基于递归函数 `trr` 和 `hrr` 来实现代码生成器：

```python
@lru_cache(10000)
def trr(n, ix, iy, iz, kx, ky, kz):
    val = f'e_trans{n}_{ix}{iy}{iz}_{kx}{ky}{kz}'
    if kz > 0:
        print(f'double {val} = Zqc * ({trr(n,ix,iy,iz,kx,ky,kz-1)}) + Ztheta_akl * ({trr(n+1,ix,iy,iz,kx,ky,kz-1)});')
        if kz > 1:
            print(f'{val} += ({kz-1})*.5/akl * ({trr(n,ix,iy,iz,kx,ky,kz-2)}) - theta_akl*({trr(n+1,ix,iy,iz,kx,ky,kz-2)});')
        if iz > 0:
            print(f'{val} += {iz*.5}/aa * ({trr(n-1,ix,iy,iz-1,kx,ky,kz-1)});')
        return val

    if ky > 0:
        print(f'double {val} = Yqc * ({trr(n,ix,iy,iz,kx,ky-1,kz)}) + Ytheta_akl * ({trr(n+1,ix,iy,iz,kx,ky-1,kz)});')
        if ky > 1:
            print(f'{val} += ({ky-1})*.5/akl * ({trr(n,ix,iy,iz,kx,ky-2,kz)}) - theta_akl*({trr(n+1,ix,iy,iz,kx,ky-2,kz)});')
        if iy > 0:
            print(f'{val} += {iy*.5}/aa * ({trr(n+1,ix,iy-1,iz,kx,ky-1,kz)});')
        return val

    if kx > 0:
        print(f'double {val} = Xqc * ({trr(n,ix,iy,iz,kx-1,ky,kz)}) + \n    Xtheta_akl * ({trr(n+1,ix,iy,iz,kx-1,ky,kz)});')
        if kx > 1:
            print(f'{val} += ({kx-1}*.5)/akl * ({trr(n,ix,iy,iz,kx-2,ky,kz)}) - \n        theta_akl*({trr(n+1,ix,iy,iz,kx-2,ky,kz)});')
        if ix > 0:
            print(f'{val} += {ix*.5}/aa * ({trr(n+1,ix-1,iy,iz,kx-1,ky,kz)});')
        return val
    return vrr(n, ix, iy, iz)

@lru_cache(10000)
def hrr(ix, iy, iz, jx, jy, jz, kx, ky, kz, lx, ly, lz):
    val = f'hrr_{ix}{iy}{iz}_{jx}{jy}{jz}_{kx}{ky}{kz}_{lx}{ly}{lz}'
    if lz > 0:
        print(f'double {val} = ({hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx,ly,lz-1)}) \n        + Zcd * ({hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx,ly,lz-1)});')
        return val
    if ly > 0:
        print(f'double {val} = ({hrr(ix,iy,iz,jx,jy,jz,kx,ky+1,kz,lx,ly-1,lz)}) \n        + Ycd * ({hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx,ly-1,lz)});')
        return val
    if lx > 0:
        print(f'double {val} = ({hrr(ix,iy,iz,jx,jy,jz,kx+1,ky,kz,lx-1,ly,lz)}) \n        + Xcd * ({hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx-1,ly,lz)});')
        return val
    if jz > 0:
        print(f'double {val} = ({hrr(ix,iy,iz+1,jx,jy,jz-1,kx,ky,kz,lx,ly,lz)}) \n        + Zab * ({hrr(ix,iy,iz,jx,jy,jz-1,kx,ky,kz,lx,ly,lz)});')
        return val
    if jy > 0:
        print(f'double {val} = ({hrr(ix,iy+1,iz,jx,jy-1,jz,kx,ky,kz,lx,ly,lz)}) \n        + Yab * ({hrr(ix,iy,iz,jx,jy-1,jz,kx,ky,kz,lx,ly,lz)});')
        return val
    if jx > 0:
        print(f'double {val} = ({hrr(ix+1,iy,iz,jx-1,jy,jz,kx,ky,kz,lx,ly,lz)}) \n        + Xab * ({hrr(ix,iy,iz,jx-1,jy,jz,kx,ky,kz,lx,ly,lz)});')
        return val
    return trr(ix, iy, iz, kx, ky, kz)
```

这三个递归函数构成了展开过程代码生成器的核心。

给定四个表示ERI中四个GTO角动量的整数，可以使用下面描述的 `unrolling` 函数执行展开过程来生成C代码。

```python
c_tpl = jinja2.Template('''
void {{ name }}(double *eri, double ai, double aj, double ak, double al,
        double *Ra, double *Rb, double *Rc, double *Rd,
        void (*boys_fn)(int, double, double [])) {
double aij = ai + aj;
double akl = ak + al;
double theta = aij * akl / (aij + akl);
double Xab = Ra[0] - Rb[0];
double Yab = Ra[1] - Rb[1];
double Zab = Ra[2] - Rb[2];
double Xcd = Rc[0] - Rd[0];
double Ycd = Rc[1] - Rd[1];
double Zcd = Rc[2] - Rd[2];
double theta_rij = ai * aj / aij * (Xab*Xab + Yab*Yab + Zab*Zab);
double theta_rkl = ak * al / akl * (Xcd*Xcd + Ycd*Ycd + Zcd*Zcd);
double fac = 34.986836655249725; // 2*pi**2.5
double Kabcd = fac / (aij*akl*sqrt(aij+akl)) * exp(-theta_rij - theta_rkl);
double Xp = (ai * Ra[0] + aj * Rb[0]) / aij;
double Yp = (ai * Ra[1] + aj * Rb[1]) / aij;
double Zp = (ai * Ra[2] + aj * Rb[2]) / aij;
double Xq = (ak * Rc[0] + al * Rd[0]) / akl;
double Yq = (ak * Rc[1] + al * Rd[1]) / akl;
double Zq = (ak * Rc[2] + al * Rd[2]) / akl;
double Xpq = Xp - Xq;
double Ypq = Yp - Yq;
double Zpq = Zp - Zq;
double Xpa = Xp - Ra[0];
double Ypa = Yp - Ra[1];
double Zpa = Zp - Ra[2];
double theta_r2 = theta * (Xpq*Xpq + Ypq*Ypq + Zpq*Zpq);
double Xab_cd = -(aj*Xab + al*Xcd) / akl;
double Yab_cd = -(aj*Yab + al*Ycd) / akl;
double Zab_cd = -(aj*Zab + al*Zcd) / akl;
double _boys[32];
boys_fn({{ order + 1 }}, theta_r2, _boys);
''')

def unrolling(li, lj, lk, ll):
    print(c_tpl.render(name=f'run_eri_{li}{lj}{lk}{ll}', order=li+lj+lk+ll))
    n = 0
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            for k, (kx, ky, kz) in enumerate(iter_cart_xyz(lk)):
                for l, (lx, ly, lz) in enumerate(iter_cart_xyz(ll)):
                    print(f'eri[{n}] = (hrr(ix,iy,iz,jx,jy,jz,kx,ky,kz,lx,ly,lz));')
                    n += 1
    print('}')

if __name__ == '__main__':
    lmax = 5
    max_roots = 5
    for li in range(lmax):
        for lj in range(lmax):
            for lk in range(lmax):
                for ll in range(lmax):
                    if li + lj + lk + ll > max_roots:
                        continue
                    unrolling(li, lj, lk, ll)
```

请注意，对高角动量的基函数进行展开可能会生成大量的C代码。为了在代码大小和计算效率之间取得平衡，通常只需对低角动量的GTO进行展开即可，例如 $l_i + l_j + l_k + l_l < 6$。

我们可以在C中创建一个驱动函数，根据每个基函数的角动量选择相应的展开C函数。

```python
driver_tpl = jinja2.Template('''
int run_eri_unrolled(double *eri, int li, int lj, int lk, int ll,
                    double ai, double aj, double ak, double al,
                    double *Ra, double *Rb, double *Rc, double *Rd,
                    void (*boys_fn)(int, double, double []))
{
{%- set l1 = lmax + 1 %}
    int ijkl = li*(l1**3) + lj*(l1**2) + lk*(l1) + ll;
    switch (ijkl) {
{%- for li in range(l1) %}
{%- for lj in range(l1) %}
{%- for lk in range(l1) %}
{%- for ll in range(l1) %}
{%- if li + lj + lk + ll <= max_roots %}
{%- set ijkl = li*l1**3 + lj*l1**2 + lk*l1 + ll %}
        case {{ ijkl }}: run_eri_{{ li }}{{ lj }}{{ lk }}{{ ll }}(eri, ai, aj, ak, al, Ra, Rb, Rc, Rd, boys_fn); break;
{%- endif %}
{%- endfor %}
{%- endfor %}
{%- endfor %}
{%- endfor %}
    default: return 1; }
    return 0;
}''')

print(driver_tpl.render(lmax=5, max_roots=5))
```

C函数的最后一个参数是指向Boys函数的函数指针，其定义签名如下：

```c
void (*boys_fn)(int max_order, double x, double output[]);
```

在 `vrr` 函数中，Boys函数被多次调用。为了提高效率，可以一次性计算出给定阶数 `max_order` 以内的所有Boys函数值，并存储在 `output` 缓冲区中。
然而，Boys函数目前是在Python中实现的。如何在C中访问Boys函数？有三种可能的方法值得考虑：

-   将Boys函数的Python实现翻译成C代码，然后将此C函数集成到C扩展中。然而，对于复杂的Python代码，此方案可能不切实际。代码翻译可能需要将所有依赖项从Python转换为C，涉及大量的编程工作。
-   在Python中预计算Boys函数，然后将结果传递给C积分函数。这种方法效率低下，因为某些中间变量可能需要在Python和C中都进行计算。
-   为Python函数创建一个C包装器，并将C包装器的函数指针传递给C积分代码。

在本例中，Boys函数的实现并不十分复杂。将Boys函数翻译成C代码是可行的方法。然而，我们选择使用带有C包装器的函数指针，因为它只需要最少的编码工作。
假设我们希望对代码的其余部分使用Python编译技术，那么如何在Python编译框架内执行这些C函数呢？在Cython中集成C函数很简单，因为Cython支持执行外部C函数。让我们探讨一下如何使用Numba来实现这一点。
如果一个Python函数在 `numba.jit` 模式下编译，可以使用 `ctypes` 库执行外部C函数。但是，`numba.njit` 模式仅支持 `ctypes` 的有限功能。`ctypes.POINTER` 创建的指针对象就是这样一个例子。为了将指针传递给C，作为一种变通方法，我们必须将其转换为`ctypes.c_void_p`，如以下代码示例中的第 (1) 行和第 (2) - (6) 行所示。

```python
from rys_roots import boys

liberi_0S = ctypes.CDLL('liberi_0S.so')
run_eri_unrolled = liberi_0S.run_eri_unrolled
run_eri_unrolled.argtypes = [
    ctypes.c_void_p, # eri                    # (1)
    ctypes.c_int,    # li
    ctypes.c_int,    # lj
    ctypes.c_int,    # lk
    ctypes.c_int,    # ll
    ctypes.c_double, # ai
    ctypes.c_double, # aj
    ctypes.c_double, # ak
    ctypes.c_double, # al
    ctypes.c_void_p, # Ra                     # (2)
    ctypes.c_void_p, # Rb                     # (3)
    ctypes.c_void_p, # Rc                     # (4)
    ctypes.c_void_p, # Rd                     # (5)
    ctypes.c_void_p, # boys_fn                # (6)
]

@numba.cfunc('void(int32, double, numba.types.CPointer(double))',
             nopython=True)
def boys_for_c(m, t, out):
    out_array = numba.carray(out, (m+1,))     # (7)
    out_array[:] = boys(m, t)

boys_fn = boys_for_c.address                  # (8)
```

要访问在 Python 中实现的 Boys 函数，我们可以使用 `numba.cfunc` 装饰器创建一个 C 包装器。函数指针可以通过 C 包装器的 `address` 属性来访问，如第 (8) 行所示。请注意，这个包装后的 Python 函数在运行时由 C 函数调用。因此，Numba JIT 编译器无法准确推断此函数内的数据类型。必须为此函数的所有输入参数显式声明数据类型。此外，对于此函数中使用的数组对象，我们需要指定它们的形状，如第 (7) 行所示。

在对 `primitive_ERI` 函数应用展开优化后，GTO 收缩函数（第 12.1.3.5 节）中的开销变得更加显著。为了减少其开销，我们进一步优化了 `contracted_ERI` 函数，并使用 `numba.njit` 对其进行编译。

### 12.1 高斯型轨道的解析积分计算

```python
from basis import n_cart, gto_offsets
from eri_rys import primitive_ERI

@numba.njit
def contracted_ERI(li, lj, lk, ll, exps_i, exps_j, exps_k, exps_l,
                  coef_i, coef_j, coef_k, coef_l, Ra, Rb, Rc, Rd,
                  out, i0, j0, k0, l0):                                    # (1)
    nfi = n_cart(li)
    nfj = n_cart(lj)
    nfk = n_cart(lk)
    nfl = n_cart(ll)
    if li + lj + lk + ll < 6:                                              # (2)
        buf = np.zeros((nfi, nfj, nfk, nfl))
        _buf = buf.ctypes.data
        _Ra = Ra.ctypes.data
        _Rb = Rb.ctypes.data
        _Rc = Rc.ctypes.data
        _Rd = Rd.ctypes.data
        for ai, ci in zip(exps_i, coef_i):
            for aj, cj in zip(exps_j, coef_j):
                for ak, ck in zip(exps_k, coef_k):
                    for al, cl in zip(exps_l, coef_l):
                        fac = ci * cj * ck * cl
                        err = run_eri_unrolled(
                            _buf, li, lj, lk, ll, ai, aj, ak, al,
                            _Ra, _Rb, _Rc, _Rd, boys_fn)
                        for i in range(nfi):                                # (3)
                            for j in range(nfj):                            # (4)
                                for k in range(nfk):                        # (5)
                                    for l in range(nfl):                    # (6)
                                        out[i0+i,j0+j,k0+k,l0+l] += fac * buf[i,j,k,l]  # (7)
    else:
        for ai, ci in zip(exps_i, coef_i):
            for aj, cj in zip(exps_j, coef_j):
                for ak, ck in zip(exps_k, coef_k):
                    for al, cl in zip(exps_l, coef_l):
                        fac = ci * cj * ck * cl
                        buf = primitive_ERI(
                            li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd)
                        for i in range(nfi):                                # (8)
                            for j in range(nfj):                            # (9)
                                for k in range(nfk):                        # (10)
                                    for l in range(nfl):                    # (11)
                                        out[i0+i,j0+j,k0+k,l0+l] += fac * buf[i,j,k,l]  # (12)
```

JIT 编译极大地减少了第 (3) 行到第 (12) 行代码中嵌套循环的开销以及数据移动的成本。此外，为了最小化内存管理开销，我们将输出 ERI 张量直接传递给 `contracted_ERI` 函数，如第 (1) 行所示。此更改允许计算结果直接写入输出张量。对于满足条件 $l_i + l_j + l_k + l_l < 6$ 的 ERI 计算，执行了代码展开，如第 (2) 行所示。如果此条件不满足，`contracted_ERI` 函数将回退到 Numba 编译的 Rys 算法。

在 `contracted_ERI` 函数之后，我们需要一个程序来为一组 GTO 基函数构建 ERI 张量。该程序将函数调用 `contracted_ERI()` 放置在四个嵌套循环中。

```python
def pack_gto_attrs(gtos):
    '''Pack GTO attributes, making them more efficient to load'''
    offsets = gto_offsets(gtos)
    gto_params = []
    for i, bas_i in enumerate(gtos):
        i0 = offsets[i]
        li = bas_i.angular_momentum
        Ra = bas_i.coordinates
        exps_i = bas_i.exponents
        norm_ci = bas_i.norm_coefficients
        gto_params.append((i0, li, Ra, exps_i, norm_ci))
    return gto_params

def eri_0S_unrolled(gtos):
    offsets = gto_offsets(gtos)
    gto_params = pack_gto_attrs(gtos)
    nao = offsets[-1]
    out = np.zeros((nao, nao, nao, nao))
    for ((i0, li, Ra, exps_i, norm_ci),
         (j0, lj, Rb, exps_j, norm_cj),
         (k0, lk, Rc, exps_k, norm_ck),
         (l0, ll, Rd, exps_l, norm_cl)) \
            in itertools.product(*(gto_params,)*4):
        contracted_ERI(li, lj, lk, ll, exps_i, exps_j, exps_k, exps_l,
                       norm_ci, norm_cj, norm_ck, norm_cl, Ra, Rb, Rc, Rd,
                       out, i0, j0, k0, l0)
    return out
```

我们在此程序中实现的一个特殊优化是 `pack_gto_attrs` 函数。这个辅助函数将 GTO 实例的必要属性打包成一个五元组。从单个元组中解包变量比通过单独的语句访问多个属性更简单、更高效。使用迭代器 `itertools.product` 结合 `pack_gto_attrs` 函数比使用四个嵌套的 `for` 循环稍微高效一些。

#### 12.1.9 性能基准测试

我们现在开始对 ERI 程序进行性能基准测试。在基准测试中，我们使用 Pople 基组 `6-31G(*)` 为苯分子生成一个四维 ERI 张量。该基组总共包含 102 个笛卡尔基函数。测试脚本如下所示。

```python
import time
import numpy as np
from basis import CGTO, Molecule, n_cart, gto_offsets

def build_eri_tensor(f, gtos):
    offsets = gto_offsets(gtos)
    nao = offsets[-1]
    V = np.empty((nao, nao, nao, nao))
    for i, bas_i in enumerate(gtos):
        i0, i1 = offsets[i], offsets[i+1]
        for j, bas_j in enumerate(gtos):
            j0, j1 = offsets[j], offsets[j+1]
            for k, bas_k in enumerate(gtos):
                k0, k1 = offsets[k], offsets[k+1]
                for l, bas_l in enumerate(gtos):
                    l0, l1 = offsets[l], offsets[l+1]
                    V[i0:i1,j0:j1,k0:k1,l0:l1] = contracted_ERI(
                        f, bas_i, bas_j, bas_k, bas_l)
    return V

def timing(f, gtos):
    build_eri_tensor(f, gtos[:1])  # warm up
    t0 = time.perf_counter()
    v = build_eri_tensor(f, gtos)
    t1 = time.perf_counter()
    return t1 - t0

benzene = '''
C        0.0000    1.3990    0.0000
C       -1.2095    0.7442    0.0000
C       -1.2095   -0.7442    0.0000
C        0.0000   -1.3990    0.0000
C        1.2095   -0.7442    0.0000
C        1.2095    0.7442    0.0000
'''
```

## 530 第12章 积分计算

```
H       0.0000    2.4939    0.0000
H      -2.1994    1.3083    0.0000
H      -2.1994   -1.3083    0.0000
H       0.0000   -2.4939    0.0000
H       2.1994   -1.3083    0.0000
H       2.1994    1.3083    0.0000
'''

mol = Molecule.from_xyz(benzene)
gtos = mol.assign_basis({'C': '6-31G*', 'H': '6-31G'})

import eri_OS, eri_MD_numba, eri_MD_cython, ...
for imp in (eri_OS, eri_MD_numba, ...):
    print(f'{imp} timing:', timing(imp.primitive_ERI, gtos))
```

在本例中，性能通过使用 `time.perf_counter` 函数测量的 CPU 时间来衡量。为了获得更精确的实际耗时测量（包括内核空间的时间），可以使用 `time.time` 函数测量挂钟时间。

基准测试中评估了以下代码实现：纯 Python 实现、Numba 编译程序、Cython 编译程序以及循环展开实现。我们排除了前两个 Python 版本（第 12.1.3 节中的递归动态规划代码和第 12.1.4 节中的朴素迭代代码）参与测试，因为它们速度太慢。第 12.1.5 节中具有优化迭代结构的实现代表了基准测试中的纯 Python 方法。作为参考，我们还使用 PySCF 包对积分计算进行了基准测试。

```
pyscf.M(atom=benzene,
         basis={'C': '6-31g*', 'H': '6-31g'}).intor('int2e_cart')
```

请注意，由于基函数归一化方式不同，PySCF 包计算的 ERI 值与本书中演示的 ERI 值存在差异。PySCF 仅对 s 型和 p 型基函数应用 Racah 归一化。如果您希望匹配 PySCF 的输出，可以将第 12.1.1 节中的 `gto_norm` 函数修改为：

```
def gto_norm(l, expnt):
    '''Radial part normalization'''
    norm = (gaussian_int(l*2+2, 2*expnt)) ** -.5
    if l < 2:
        norm *= ((2*l+1)/(4*np.pi))**.5
    return norm
```

基准测试结果汇总于表 12.2 中。编译技术提供了显著的加速，与纯 Python 实现相比，加速比约为 20 倍。循环展开优化进一步提升了性能，实现了约 30 倍的加速。在循环展开的积分代码中，Python 类 `CGTO` 的存在引入了不可忽略的开销。通过用 Numba 的实验性 `jitclass` 替换 `CGTO` 类，在循环展开版本的基础上又获得了 40% 的额外加速。与经过激进优化的 C 语言 PySCF 积分程序相比，简洁的 Python 积分程序慢了 2.5 倍。

对于 Rys 积分和 MD 算法，Numba JIT 编译的代码运行速度显著快于 Cython 生成的 C 代码。Numba 版本比其对应的 Cython 版本快 3-6 倍。这两种算法中使用了多个 NumPy 函数，例如 `np.dot`、`np.reshape`、`np.linalg.inv` 和 `np.roots`。它们会被 Numba 编译器自动替换为更高效的 Numba 替代方案。然而，在 Cython 版本中，这些函数仍然在 Python 模式下执行，导致了较高的开销。

在 OS 方案中，Numba 版本的性能慢于 Cython 编译版本。在这种情况下，除了少数对 `numpy.empty` 函数的调用外，程序中不再有其他 Python 元素。Python 代码执行的开销极小。由于 OS 算法涉及对高维数组的大量操作，主要的计算成本来自于高维数组地址的计算。Numba JIT 编译器生成的索引代码在计算地址时涉及更多操作，因此效率低于 Cython 转译器生成的代码。

### 12.1 高斯型轨道的解析积分计算

表 12.2 ERI 性能基准测试。

| 实现方式 | 章节 | CPU 时间（秒） |
| :--- | :--- | :--- |
| 未编译的 OS | 12.1.5 | 18752 |
| Numba MD | 12.1.6 | 402 |
| Numba OS | 12.1.6 | 1055 |
| Numba Rys | 12.1.6 | 432 |
| Cython MD | 12.1.7 | 1973 |
| Cython OS | 12.1.7 | 845 |
| Cython Rys | 12.1.7 | 1283 |
| Numba Rys，循环展开 OS | 12.1.8 | 33.1 |
| Numba Rys，循环展开 OS，jitclass | 12.1.8 | 22.8 |
| PySCF | | 9.2 |

#### 12.1.10 其他性能因素

从之前的基准测试中，我们观察到 Python 积分程序与 PySCF 中经过激进优化的积分程序之间存在 2.5 倍的性能差异。这种性能差异部分可归因于示例程序中使用的众多 Python 对象，而 PySCF 中的积分代码完全使用 C 语言开发。除了操作 Python 对象的开销外，是否还有其他因素影响积分程序的性能？在不完全用 C 重写的情况下，可以对 Python 代码应用哪些优化？在进行未来的优化之前，我们需要充分理解这些额外因素。

## 积分筛选

积分筛选可以有效减少需要计算的积分数量。一种过滤积分的方法是通过 ERI 上界估计，该估计基于 Schwartz 不等式：

$|(\chi_i \chi_j | \chi_k \chi_l)| \leq \sqrt{|(\chi_i \chi_j | \chi_i \chi_j)| |(\chi_k \chi_l | \chi_k \chi_l)|} \leq Q_{ij} Q_{kl}$。 (12.60)

这里，$Q_{ij}$ 表示 GTO 壳层 $i$ 和 $j$ 中所有积分 $\sqrt{|(\chi_i \chi_j | \chi_i \chi_j)|}$ 的最大值。Schwartz 不等式估计器可以在 `get_eri_tensor` 函数中应用，用于在遍历壳层时过滤 ERI。如果 $Q_{ij} Q_{kl}$ 的值小于预定义的阈值，则可以丢弃壳层四元组 $(i, j, k, l)$ 中的所有 ERI。此外，Schwartz 估计器可以在 `contracted_eri` 函数中用于过滤原始 GTO 壳层四元组。

## 循环顺序

根据 ERI 中四个 GTO 壳层的角动量，可以通过优化 VRR、TRR 和 HRR 迭代中嵌套循环的顺序来最小化计算成本。

在 VRR 迭代中，笛卡尔幂首先在第一个电子上提升到 $l_i + l_j + l_k + l_l$，然后转移到第二个电子，直到第二个电子上的笛卡尔幂达到 $l_k + l_l$。在此过程中，我们当前的实现必须为第一个电子生成所有阶数大于 $l_i + l_j$ 且为第二个电子生成所有阶数小于 $l_k + l_l$ 的中间量。如果 $l_i + l_j < l_k + l_l$，那么先在第二个电子上提升笛卡尔幂，然后将其转移到第一个电子会更高效（图 12.3）。

类似的循环顺序优化可以应用于 TRR 和 HRR 迭代。例如，当 $l_k < l_l$ 时，如果在 TRR 中将笛卡尔幂转移到第四个中心，并在 HRR 中填充第三个中心的笛卡尔幂，程序将需要更少的计算成本。

## 中间量的多项式近似

为了计算中间量，如 Boys 函数以及 Rys 积分的根和权重，代码涉及一些计算密集型函数，包括 `erf`、特征值求解器和线性方程组求解器。这些中间量可以预先计算并制表。然后可以使用多项式或样条拟合技术来近似它们的值。这些技术将在第 12.2.3 节中更详细地讨论。

![](img/74e895dd743e9154cc4757af34beb267_539_0.png)

**图 12.3**
优化 RR 迭代中嵌套循环的顺序。RR 迭代的计算成本与梯形的面积成正比。通过选择最优的迭代方向（垂直或水平，取决于目标坐标），可以有效地最小化成本。

## 提前收缩与收缩路径

如第 12.1.3.5 节所述，积分收缩可以在调用 TRR 或 HRR 之前应用。实现提前收缩方案可以减少收缩 GTO 的 ERI 的浮点运算次数。为了优化收缩路径，可以考虑各种 ERI 收缩方案，例如 Head-Gordon-Pople (HGP) 算法 [8] 和 PRISM 算法 [9]。

## 收缩系数的稀疏性

在前面演示的积分程序中，我们只考虑了分段收缩基组。在量子化学计算中，一般收缩基组也被广泛使用。在这样的基组中，例如 cc-pVDZ，相同的原始 GTO 被多个收缩 GTO 共享。在一般收缩基组中，一些收缩系数严格为零。这种收缩系数的稀疏性可以被利用来降低计算成本。

## 预计算与记忆化

一些原始 GTO 对的中间量在不同的壳层四元组中被重复计算。其中一些中间量，例如 $e^{-\theta_{ij}R_{AB}^2}$ 和 $e^{-\theta_{kl}R_{CD}^2}$，是计算成本高昂的算术函数。为了提高效率，这些中间量可以预先计算并缓存。

## 绕过中间数组

在当前的 Python 实现中，我们创建了多个临时数组来存储中间量。一些中间量的存储可以优化。通过合理组织中间量的结构并直接将数据写入结果数组，我们可能避免不必要的数据移动。

例如，OS算法中的TRR张量（如第12.1.4.2节所述）可以嵌入到HRR张量中。通过合理设计HRR张量的形状，TRR张量可以被视为HRR张量的一个子块。因此，当计算TRR张量时，其结果会自动转移到HRR张量的相应部分：

```
l4 = lij + lkl
hrr = np.zeros((l4+1,l4+1,l4+1, lkl+1,lkl+1,lkl+1, ll+1,ll+1,ll+1))
trr = hrr[:,:,:,:,:,:,0,0,0]
for kx, ky, kz in product(range(lkl+1), range(lkl+1), range(lkl+1)):
    for ix in range(l4+1-kx):
        for iy in range(l4+1-ky):
            for iz in range(l4+1-kz):
                trr[ix,iy,iz,kx,ky,kz] = ...

for lx, ly, lz in product(range(ll+1), range(ll+1), range(ll+1)):
    for kx in range(lkl+1-lx):
        for ky in range(lkl+1-ly):
            for kz in range(lkl+1-lz):
                if lx > 0:
                    hrr[:,:,:,:,kx,ky,kz,lx,ly,lz] = \
                        (       hrr[:,:,:,:,kx+1,ky,kz,lx-1,ly,lz] +
                        Xcd * hrr[:,:,:,:,kx   ,ky,kz,lx-1,ly,lz))
                ...
```

另一个例子是`primitive_ERI`函数返回的原始ERI，它们作为积分收缩程序的中间结果。通过融合积分收缩和原始积分的计算，我们可以消除先在缓冲区生成原始ERI，然后将这些ERI乘以收缩系数，最后将它们加到输出中的需求。这种优化可以为每个积分节省至少$N_p^4$次运算，假设$N_p$表示原始GTO的数量。

上述因素主要通过减少浮点运算次数（FLOP counts）来优化积分程序。除了FLOP counts，在开发高性能积分程序时，还需要考虑计算机体系结构的特性。几个典型因素包括内存访问延迟、缓存命中率和分支预测的有效性。为了优化这些因素，可以采用以下编程技术。

## 循环展开

Rys ERI算法中的内积以及笛卡尔坐标到球坐标的GTO变换可以进行循环展开。此外，由于收缩变换仅限于少数几种模式，基组收缩代码也可以进行循环展开。

如前所述，循环展开对于涉及低角动量GTO的积分非常有效。然而，对于高角动量基函数，完全展开的好处可能有限，甚至可能损害效率。这是因为过度展开会显著增加二进制代码的大小，从而对指令缓存（I-cache）提出更高的要求。由于缓存未命中率增加和指令解码延迟增大，I-cache的压力可能会对性能产生负面影响。

## 指令级并行

SIMD并行化可能适用于积分代码的各个部分，例如积分收缩、HRR迭代和Rys ERI算法中的内积。为了帮助编译器识别可进行SIMD并行化的代码，可以使用`restrict`关键字[10]、编译器指令`#pragma GCC ivdep`[11]以及用于显式向量化的编译器内置函数[12]。为了通过SIMD操作实现高效的数据加载和存储，需要考虑内存对齐。

## 缓存RR迭代的张量地址

在RR迭代中遍历元素可能涉及对高维数组元素的非顺序访问。此过程中的迭代范围通常很短，由于迭代边界的存在，会导致大量的分支。在处理这些短迭代的边界时，分支预测常常失败。此外，索引高维数组会消耗大量CPU资源来计算内存地址。减少这些开销的一种策略是将高维数组转换为一维向量，并缓存RR迭代引用的所有内存地址。通过这样做，访问高维数组中的元素可以简化为几次索引操作。此外，这种转换简化了循环结构，从而减少了循环内分支预测错误的代价。

例如，OS算法中的HRR迭代具有以下循环结构：

```
hrr = np.empty((lkl+1,lkl+1,lkl+1, ll+1,ll+1,ll+1))
hrr[:,:,:,0,0,0] = trr
for lx in range(1, ll+1):
    for ly in range(ll+1-lx):
        for lz in range(ll+1-lx-ly):
            lsum = lx + ly + lz
            for kx, ky, kz in reduced_cart_iter(lkl-lsum):
                hrr[kx,ky,kz,lx,ly,lz] = (hrr[kx+1,ky,kz,lx-1,ly,lz] +
                                          Xcd * hrr[kx  ,ky,kz,lx-1,ly,lz]))
```

此迭代代码可以优化为

```
def hrr_address(lk, ll):
    lkl = lk + ll
    def addr(kx, ky, kz, lx, ly, lz):
        k_idx = (kx * (lk+1) + ky) * (lk+1) + kz
        return ((k_idx * (ll+1) + lx) * (ll+1) + ly) * (ll+1) + lz

    adr0, adr1, adr2 = [], [], []
    for lx in range(1, ll+1):
        for ly in range(ll+1-lx):
            for lz in range(ll+1-lx-ly):
                lsum = lx + ly + lz
                for kx, ky, kz in reduced_cart_iter(lkl-lsum):
                    adr0.append(addr(kx  , ky, kz, lx  , ly, lz))
                    adr1.append(addr(kx+1, ky, kz, lx-1, ly, lz))
                    adr2.append(addr(kx  , ky, kz, lx-1, ly, lz))
    return adr0, adr1, adr2

# 缓存所有可能的角动量组合的地址
lmax = 5
address_cache = {(lk, ll): hrr_address(lk, ll)
                 for lk in range(lmax) for ll in range(lmax)}

def primitive_ERI(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    ...
    hrr = np.empty((lk+1,lk+1,lk+1, ll+1,ll+1,ll+1))
    hrr[:,:,:,0,0,0] = trr
    hrr_view = hrr.ravel()
    adr0, adr1, adr2 = address_cache[lk, ll]
    for i in range(len(adr0)):
        hrr_view[adr0[i]] = hrr_view[adr1[i]] + Xcd * hrr_view[adr2[i]]
    ...
```

## 重用寄存器以减少内存访问开销

即使数据在高速L1缓存中可用，内存访问的延迟也不可忽略。在RR迭代中，可以通过重用存储在寄存器中的数据来减少内存访问开销。例如，重叠积分函数包含以下HRR迭代：

```
for j in range(1, lj+1):
    for i in range(li+j+1-j):
        S[i,j] = Xab * S[i,j-1] + S[i+1,j-1]
```

要计算一个元素S[i,j]，此代码需要两次内存访问来加载S[i,j-1]和S[i+1,j-1]。S[i+1,j-1]可以在相邻迭代中重用，这可以将内存访问次数减少50%。此优化将代码转换为

```
for j in range(1, lj+1):
    s0 = S[0,j-1]
    for i in range(li-j+1-j):
        s1 = S[i+1,j-1]
        S[i,j] = Xab * s0 + s1
        s0 = s1
```

## 自定义内存分配器

为中间数组分配内存的操作对性能也有不可忽视的影响。调用C语言`libc`库提供的`malloc`函数会明显降低性能。分配新内存不仅消耗大量CPU周期，还会导致CPU缓存未命中和页面错误。为了最小化内存分配的开销，可以使用自定义内存分配器。例如，PySCF中的积分代码实际上使用了栈分配器[13]来管理内存。

除了收缩路径优化外，上述所有优化因素都已在用C语言编写的PySCF积分代码中得到应用。它们是与当前Python积分程序相比存在2.5倍性能差异的原因。

在Python版本的积分程序中，实现显式SIMD并行化和自定义内存分配器具有挑战性。这些技术需要与底层系统操作进行交互。尽管如此，其他优化因素可以在Python代码中应用。然而，这些激进的优化将显著增加Python代码的复杂性并降低其可读性。我们将不再深入探讨这些优化的实现细节。

### 12.2 数值积分

数值积分是量子化学程序中计算积分的常用技术。给定积分网格$\mathbf{r}_n$和相关的权重（体积）$w_n$，三维空间中的积分可以计算为：

$$\int f(x)dx = \sum_n f(\mathbf{r}_n)w_n. \quad (12.61)$$

实现数值积分方案很简单。它只需要在积分网格上计算函数值，然后与权重进行点积以获得积分值。积分网格可以是均匀间隔的，也可以通过求积方法采样。

#### 12.2.1 高斯求积

通过选择合适的权重和横坐标，数值积分可以对特定类别的被积函数实现精确计算。这些被积函数通常可以表示为多项式与一个既定权重函数 $W(x)$ 的乘积。

例如，重叠积分可以使用高斯-埃尔米特求积法有效计算。这通过在高斯-埃尔米特求积的根处评估高斯轨道乘积的多项式部分来实现：

$$\int (x_P + X_{PA})^{i_x} (x_P + X_{PB})^{j_x} e^{-\alpha_{ij} x_P^2} dx = \sum_n w_n (x_n + X_{PA})^{i_x} (x_n + X_{PB})^{j_x}.$$
(12.62)

为了与高斯-埃尔米特求积中的权重函数 $e^{-x^2}$ 对齐，权重和横坐标按 $1/\sqrt{\alpha_{ij}}$ 进行缩放，如下方代码片段的第 (1) 和 (2) 行所示。积分计算，按照求积公式，实现如下：

```python
def primitive_overlap(li, lj, ai, aj, Ra, Rb):
    aij = ai + aj
    Rab = Ra - Rb
    Rp = (ai * Ra + aj * Rb) / aij
    Rpa = Rp - Ra
    Rpb = Rp - Rb
    theta_ij = ai * aj / aij
    Kab = np.exp(-theta_ij * Rab**2)

    r, w = roots_hermite((li+lj+2)//2)
    rt = r / aij**.5                          # (1)
    wt = w / aij**.5                          # (2)
    poly_i = (Rpa[:,None,None] + rt)**(np.arange(li+1)[:,None])
    poly_j = (Rpb[:,None,None] + rt)**(np.arange(lj+1)[:,None])
    I2d = np.einsum('x,xin,xjn->xijn', Kab, poly_i, poly_j)
    Ix, Iy, Iz = np.einsum('n,xijn->xij', wt, I2d)

    nfi = n_cart(li)
    nfj = n_cart(lj)
    S = np.zeros((nfi, nfj))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            S[i,j] = Ix[ix,jx] * Iy[iy,jy] * Iz[iz,jz]
    return S
```

#### 12.2.2 生成求积根和权重

`scipy.special` 模块提供了一系列常用的求积方法：

- `roots_legendre` 用于权重函数 1，定义在区间 $[-1, 1]$ 上。
- `roots_hermite` 用于权重函数 $e^{-x^2}$，定义在 $(-\infty, \infty)$ 上。
- `roots_laguerre` 用于权重函数 $e^{-x}$，定义在 $[0, \infty)$ 上。
- `roots_chebyt` 用于权重函数 $\frac{1}{\sqrt{1-x^2}}$，定义在 $[-1, 1]$ 上。
- `roots_chebyu` 用于权重函数 $\sqrt{1-x^2}$，定义在 $[-1, 1]$ 上。

在某些情况下，我们可能需要为新的权重函数计算积分。可以采用一种系统性的方法来为任意给定权重函数的正交多项式构建求积根和权重。为了演示这个过程，我们将以 Rys 求积为例，生成 Rys 多项式的根和权重。

##### 12.2.2.1 Boys 函数

构建积分求积的第一步是计算权重函数的矩

$$\int_a^b x^n W(x)dx.$$

## 第12章 积分求值

该递归的起点是

$$F_n(t) = \sum_{m=n}^{\infty} \frac{(2n-1)!!(2t)^{m-n}e^{-t}}{(2m+1)!!}$$

该级数求和可以在足够大的 $m$ 处截断。向下递归通常比向上递归更精确。然而，当 $t$ 是一个大数时，其性能比向上递归版本慢。在向上递归精度可接受的情况下，通常优先选择向上递归。向上递归精度变得不可接受的转折点，可以事先测试并制表。

近似地，当 $t$ 接近 $n + 1.5$ 时，向上和向下递归的精度相当。因此，我们创建了一个结合两种递归公式版本的程序。

```python
def boys(n, t):
    assert n >= 0
    assert t >= 0
    if t < n + 1.5:
        return downward(n, t)
    else:
        return upward(n, t)

def upward(n, t):
    tt = math.sqrt(t)
    f = math.sqrt(math.pi)/2 / tt * math.erf(tt)
    e = math.exp(-t)
    out = [f]
    for i in range(n):
        f = ((2*i+1) * f - e) / (2*t)
        out.append(f)
    return out

def downward(n, t, prec=1e-15):
    b = n + .5
    e = .5 * math.exp(-t)
    x = e
    f = e
    while x > prec * e:
        b += 1
        x *= t / b
        f += x

    b = n + .5
    f /= b
    out = [f]
    for i in range(n):
        b -= 1
        f = (e + t * f) / b
        out.append(f)
    return out[::-1]
```

##### 12.2.2.2 求解求积根和权重的通用程序

Rys多项式，记为 $p_i(x) = \sum c_{ik}x^k$，相对于权重函数构成正交集：

$\langle p_i, p_j \rangle = \int_0^1 p_i(x)p_j(x)e^{-tx^2}dx = \delta_{ij}$。 (12.70)

这种正交性可以转化为关于系数 $\mathbf{c}$ 的线性代数问题，其中涉及Boys函数：

$\sum_{kl} c_{ik}c_{jl}F_{k+l} = \delta_{ij}$。 (12.71)

为了找到 $N$ 阶Rys多项式的根，我们可以使用 `numpy.roots` 函数来求解系数矩阵 $\mathbf{c}$ 的第 $(N+1)$ 列中的系数。

两个Rys多项式 $p_i$ 和 $p_j$ 之间的积分，可以使用 $N$ 阶Rys多项式的根 $x_n$ 和权重 $w_n$ 来计算：

$\langle p_i, p_j \rangle = \sum_n w_n p_i(x_n)p_j(x_n) = \sum_{nkl} w_n c_{ik}x_n^k c_{jl}x_n^l = \delta_{ij}$。 (12.72)

这个线性方程的解是求积权重 $w_n$，由下式给出：

$w_n = \frac{1}{\sum_{ik}(c_{ik}x_n^k)^2}$。 (12.73)

基于这些方程，我们得到了 `rys_roots_weights` 函数，该函数计算Rys多项式的根和权重，如下所示：

```python
def schmidt_orth(moments, nroots):
    """
    Returns the coefficients of the orthogonal polynomials

    \sum_{kl} c_{i,k} c_{j,l} moments_{k+l} = \delta_{ij}
    """
    s = np.zeros((nroots+1, nroots+1))
    for j in range(nroots+1):
        for i in range(nroots+1):
            s[i,j] = moments[i+j]
    return np.linalg.inv(np.linalg.cholesky(s))

def find_polyroots(cs, nroots):
    return np.roots(cs[::-1])

def rys_roots_weights(nroots, t):
    moments = boys(nroots*2, t)
    cs = schmidt_orth(moments)
    roots = find_polyroots(cs[nroots])

    rtp = roots[:,np.newaxis]**np.arange(nroots+1)
    weights = 1. / (rtp.dot(cs.T)**2).sum(axis=1)
    return roots, weights
```

上面演示的 `rys_roots_weights` 代码实际上是一个通用函数，也可用于计算其他类型权重函数的求积。唯一需要的更改是将Boys函数替换为所需的矩函数。函数的其余部分，即计算正交多项式的系数并确定根和权重，保持不变。

然而，这种实现在求解高阶求积根时可能会遇到严重的数值稳定性问题。数值问题源于高阶项中高度振荡的多项式系数。实际上，当求积阶数超过12时，具有16位有效数字的双精度所提供的精度变得不足。因此，程序可能在正交化过程或求根函数期间失败。即使没有发生错误，计算出的求积根和权重仍可能遇到显著误差。

有一些替代算法可以提高数值精度。粗略的想法是使用众所周知的正交多项式作为基函数来表示目标多项式。辅助多项式可以有效地采样振荡的多项式系数，用温和的系数替换它们，从而减少数值不稳定性。例如，使用拉盖尔多项式或雅可比多项式来表示Rys多项式可以产生更高精度的结果 [5]。

##### 12.2.2.3 使用 `mpmath` 库提高精度

我们可以采用另一种方法来提高Python中的数值精度。通过使用任意精度浮点库 `mpmath`，我们可以计算高精度结果，而无需诉诸替代的求积根计算算法。为确保我们不会意外丢失精度，我们需要对第12.2.2.1节和第12.2.2.2节中实现的代码进行以下调整：

-   在 `boys` 函数中，我们应该将所有 `math` 函数替换为 `mpmath` 提供的等效函数。
-   在 `rys_roots_weights` 函数中，我们需要使用 `mpmath` 库中的相应函数重新实现某些NumPy函数，例如求根函数和施密特正交化。关于求根函数的算法，请参考《数值方法大全》[14] 第9章中的基础理论。此外，我们为NumPy数组使用自定义数据类型，以实现对 `mpf` 数据的向量化操作。这种方法在第2章第2.2.4节中有详细讨论。
-   最后，我们应该使用 `mpmath.mpf` 函数将所有浮点常量替换为多精度数字。例如，将 `0.5` 替换为 `mpmath.mpf('0.5')`。

这些修改的结果显示在以下代码示例中：

```python
import mpmath as mp
mp.mp.dps = 30
mp.mp.pretty = True

def schmidt_orth(moments, nroots):
    r'''
    Returns the coefficients of the orthogonal polynomials

    \sum_{k} c_{i,k} c_{j,l} moments_{k+l} = \delta_{ij}
    '''
    cs = np.full((nroots+1, nroots+1), mp.mpf(0))
    for j in range(nroots+1):
        fac = moments[j+j]
        for k in range(j):
            dot = cs[k,:j+1].dot(moments[j:j+j+1])
            cs[j,:j] -= dot * cs[k,:j]
            fac -= dot * dot

        if fac <= 0:
            raise RuntimeError(f'schmidt_orth fail. (nroots={}) (fac={})')
        fac = fac**mp.mpf('.5')
        cs[j,j] = fac
        cs[j,:j] *= fac
    return cs

def find_polyroots(cs, nroots):
    assert len(cs) == nroots + 1
    if nroots == 1:
        return np.array([-cs[0] / cs[1]])

    A = mp.matrix(nroots)
    for m in range(nroots-1):
        A[m+1,m] = mp.mpf(1)
    for m in range(nroots):
        A[0,m] = -cs[nroots-1-m] / cs[nroots]
    roots = mp.eig(A, left=False, right=False)
    return np.array([x.real for x in roots])

def rys_roots_weights(nroots, t):
    moments = boys(nroots*2, mp.mpf(t))
    cs = schmidt_orth(moments, nroots)
    roots = find_polyroots(cs[nroots], nroots)

    rtp = roots[:,np.newaxis]**np.arange(nroots+1)
    # Solve rtp.T.dot(diag(weights)).dot(rtp) = identity
    weights = 1. / (rtp.dot(cs.T)**2).sum(axis=1)
    return roots, weights
```

#### 12.2.3 近似求积

使用 `mpmath` 库计算求积非常耗时。采用这种方法进行实时求积计算是不切实际的。一个更可行的方法是使用 `mpmath` 库计算精确的根和权重，然后使用多项式来近似求积。在实际应用中，我们可以通过评估近似多项式来高效地计算求积。

首先，让我们考虑 $t$ 趋近于0或 $\infty$ 的特殊情况。在 $t \to 0$ 的区域，Rys求积的权重函数几乎等于1。我们可以使用勒让德求积来近似Rys求积：

$$\int_0^1 f(x)e^{-tx^2} dx \approx \sum w_n^L (1 - t(x_n^L)^2) f((x_n^L)^2)。 \quad (12.74)$$

当 $t$ 足够大时，我们可以将积分近似为：

$$\int_0^1 f(x)e^{-tx^2} dx \approx \int_0^\infty f(x)e^{-tx^2} dx = 1/\sqrt{t} \int_0^\infty f(\frac{x'}{\sqrt{t}})e^{-x'^2} dx'。 \quad (12.75)$$

通过进行变量替换 $x' = \sqrt{t}x$，我们可以将此积分与埃尔米特求积联系起来。当 $t = 50$ 时，$\int_0^1 e^{-tx^2} dx$ 和 $\int_0^\infty e^{-tx^2} dx$ 之间的差异仅为 7.49e-18。因此，我们有以下代码来近似Rys求积：

```python
import scipy.special
def rys_roots_weights(nroots, t):
    if t < 1e-8:
        leg_r, leg_w = scipy.special.roots_legendre(nroots*2)
        roots = leg_r[nroots:]**2
```

weights = leg_w[nroots:] * (1-t*roots)
elif t > 50:
    hermit_r, hermit_w = scipy.special.roots_hermite(nroots*2)
    roots = hermit_r[nroots:]**2 / t
    weights = hermit_w[nroots:] / sqrt(t)
else:
    # 多项式近似
    roots, weights = polynomial_approx(nroots, t)
return roots, weights
```

对于可能的`nroots`值（通常小于15），勒让德求积和埃尔米特求积均已制表。在这两种情况下，通过查阅勒让德和埃尔米特求积表，都可以高效地获得Rys求积的近似值。

在区间(1e-8, 50)内的剩余区域，我们开发了`polynomial_approx`函数来近似Rys求积。近似求积根和权重有多种拟合方法。

## B样条插值

在区间(10⁻⁸, 50)内的剩余区域，我们开发了`polynomial_approx`函数来近似Rys求积。为了近似一个复杂函数的值，一个常见的选择是B样条插值。使用`scipy`库提供的`bsplines`模块，B样条插值的程序非常直接。

```
from scipy.interpolate import make_interp_spline
MAX_RYS_ROOTS = 12
NODES = 2000

def tabulate_bspline():
    xs = np.linspace(0, 50, NODES)
    bs = []
    for nrys in range(1, MAX_RYS_ROOTS+1):
        rws = np.empty((len(xs),2,nrys))
        for i, x in enumerate(xs):
            r, w = rys_roots_weights(nrys, x)
            rws[i,0] = r
            rws[i,1] = w
        bs.append(make_interp_spline(xs, rws.reshape(len(xs),2*nrys)))
    return bs

with open('bspline_tab.pkl', 'wb') as f:
    pickle.dump(tabulate_bspline(), f)
```

在`polynomial_approx`函数中，可以加载缓存的B样条数据进行求值。

```
with open('bspline_tab.pkl', 'rb') as f:
    bspline_tab = pickle.load(f)

def polynomial_approx(nroots, t):
    bs = bspline_tab[nroots-1]
    rws = bs(t)
    return rws.reshape(2, nroots)
```

## 切比雪夫近似

切比雪夫多项式[14]对于近似区间$[-1, 1]$内的光滑函数非常有效。为了确定能产生最精确拟合函数的最优拟合系数，使用以下公式选择最高$N$次多项式的切比雪夫节点：

$$\cos\left(\frac{\pi(k - \frac{1}{2})}{N}\right), \quad k = 1, \ldots, N. \tag{12.76}$$

对于范围$(10^{-8}, 50)$内的Rys求积输入参数，我们可以应用分段拟合，使用以下公式将区间$[a, b]$映射到区间$[-1, 1]$：

$$\frac{x - (b + a)/2}{(b - a)/2}. \tag{12.77}$$

随后，我们应用`np.polynomial.chebyshev.chebfit`函数来计算拟合系数。

```
MAX_RYS_ROOTS = 12
INTERVAL = 3.
DEGREE = 11

def tabulate_chebfit():
    n = DEGREE + 1
    cheb_nodes = np.cos(np.pi / n * (np.arange(n) + .5))

    intervals = [(a, a+INTERVAL) for a in np.arange(0., 50., INTERVAL)]
    n_intervals = len(intervals)
    cs = []
    for nrys in range(1, MAX_RYS_ROOTS+1):
        cs_i = []
        for a, b in intervals:
            # 将(-1, 1)之间的切比雪夫节点映射到区间(a, b)内的采样点
            xs = cheb_nodes*(b-a)/2 + (b+a)/2
            rws = np.empty((n,2,nrys))
            for i, x in enumerate(xs):
                r, w = rys_roots.rys_roots_weights(nrys, x)
                rws[i,0] = r
                rws[i,1] = w
            cs_i.append(
                np.polynomial.chebyshev.chebfit(
                    cheb_nodes, rws.reshape(n,2*nrys), DEGREE))
        cs.append(np.array(cs_i))
    return cs

with open('chebfit_tab.pkl', 'wb') as f:
    pickle.dump(tabulate_chebfit(), f)
```

在`polynomial_approx`函数中，需要根据公式(12.77)给出的区间变换来转换输入变量。然后，我们调用`np.polynomial.chebyshev.chebval`来求值求积根和权重。

```
with open('chebfit_tab.pkl', 'rb') as f:
    chebfit_tab = pickle.load(f)

def polynomial_approx(nroots, t):
    interval_id = int(t // INTERVAL)
    c = chebfit_tab[nroots-1][interval_id]
    a = interval_id * INTERVAL
    b = a + INTERVAL
    x = (t - (a+b)/2) / ((b-a)/2)
    rws = np.polynomial.chebyshev.chebval(x, c)
    return rws.reshape(2,nroots)
```

其他正交多项式也可用于近似光滑函数。例如，要使用勒让德多项式，我们可以在上面提供的代码中进行以下替换：

`np.polynomial.chebyshev.chebfit` -> `np.polynomial.legendre.legfit`
`np.polynomial.chebyshev.chebval` -> `np.polynomial.legendre.legval`

然而，在大多数情况下，切比雪夫多项式是首选，因为它们可以使用Clenshaw递归算法高效计算。Clenshaw递归的实现可以在`np.polynomial.chebyshev.chebval`函数的源代码中找到。我们可以使用Numba编译器来优化Clenshaw递归程序。

```
@numba.njit
def chebval(x, c):
    x2 = 2*x
    c0 = c[-2]
    c1 = c[-1]
    for i in range(3, len(c) + 1):
        tmp = c0
        c0 = c[-i] - c1
        c1 = tmp + c1*x2
    return c0 + c1*x
```

![](img/74e895dd743e9154cc4757af34beb267_554_0.png)

使用不同近似方法的Rys根和权重的误差。第一行显示了B样条拟合的根和权重误差。第二行显示了切比雪夫多项式拟合的误差。

多项式近似与解析求值之间的最大误差如图12.4所示。通常，B样条和切比雪夫多项式方法都能很好地近似Rys根和权重。请注意，拟合参数（B样条方法中的NODES = 2000，切比雪夫方法中的INTERVAL = 3; DEGREE = 11）并未特别优化。

切比雪夫近似产生的误差更小。当$t > 10$时，近似根和权重的误差小于$10^{-15}$。在这个区域，11次切比雪夫多项式已经过完备。较低的阶数可能就足以达到所需的精度。在$t < 10$的区域，误差相对较大，表明可能需要更高的多项式阶数或更小的区间来提高精度。最优拟合参数可以通过额外的数值实验得出。

#### 12.2.4 基于傅里叶变换的数值积分

两电子库仑型相互作用的积分可以在倒易空间中计算，这可以表示为单粒子算符的积分：

$$\int f(\mathbf{r}_1) \frac{1}{r_{12}} g(\mathbf{r}_2) d^3\mathbf{r}_1 d^3\mathbf{r}_2 = \left(\frac{1}{2\pi}\right)^3 \int \frac{4\pi}{k^2} F(\mathbf{k}) G(-\mathbf{k}) d^3\mathbf{k} \quad (12.78)$$

其中$F(\mathbf{k})$和$G(\mathbf{k})$分别表示函数$f(\mathbf{r})$和$g(\mathbf{r})$的傅里叶变换。$\frac{4\pi}{k^2}$是库仑算符的傅里叶变换。一些库仑型两电子算符及其傅里叶变换列于表12.3中。公式(12.78)使得在倒易空间中数值计算库仑型积分成为可能。它可用作验证解析积分程序正确性的参考。

对于倒易空间中的三维积分，我们可以使用球坐标和适当的求积方案来生成积分网格：

$$\int f(\mathbf{r}) d^3\mathbf{r} = \int_0^\infty r^2 dr \int_0^\pi \sin \varphi d\varphi \int_0^{2\pi} d\theta f(r, \theta, \varphi)$$
$$= \int_0^\infty r^2 dr \int_{-1}^1 dt \int_0^{2\pi} d\theta f(r, \theta, \arccos(t)). \quad (12.79)$$

表12.3 两电子相互作用的傅里叶变换。

| 算符 | 傅里叶变换 |
| :--- | :--- |
| $\frac{1}{r_{12}}$ | $\frac{1}{2\pi^2 k^2}$ |
| $\frac{\text{erf}(\omega r_{12})}{r_{12}}$ | $\frac{1}{2\pi^2 k^2} e^{-\frac{k^2}{4\omega^2}}$ |
| $e^{-\gamma r_{12}}$ | $\frac{\gamma}{\pi^2(k^2+\gamma^2)}$ |
| $\frac{e^{-\gamma r_{12}}}{r_{12}}$ | $\frac{1}{2\pi^2(k^2+\gamma^2)}$ |
| $e^{-\eta r_{12}^2}$ | $\frac{1}{8(\pi \eta)^{3/2}} e^{-\frac{k^2}{4\eta}}$ |
| $\frac{e^{-\eta r_{12}^2}}{r_{12}}$ | $\frac{1}{2\pi^2 k \sqrt{\eta}} \text{dawson}(\frac{k}{2\sqrt{\eta}})$ |

## 550 第12章 积分计算

勒让德求积法是生成径向网格的合适选择。可以应用对数变换将其区间[-1, 1]映射到定义域(0, ∞)。角度分量的积分是二维的。角度网格的一个可能选择是球面上的Lebedev网格[15]。这里，我们演示另一种选择，使用勒让德求积法在球面上生成二维网格点。方程(12.79)中t的网格位于区间[-1, 1]，可以直接使用勒让德求积法获得。为了生成θ的网格，可以应用线性映射

θ = πx + π

将勒让德求积法映射到区间(0, 2π)。最终的网格点（记为k_v）和相应的积分权重由以下程序生成：

```python
def pw_3d_grids(n_r, n_theta, n_phi):
    x, w_x = scipy.special.roots_legendre(n_r)
    t, w_t = scipy.special.roots_legendre(n_phi)
    theta, w_theta = scipy.special.roots_legendre(n_theta)
    r = np.log(2/(1-x)) / np.log(2)
    w_r = w_x /np.log(2) / (1-x)
    theta = theta * np.pi + np.pi
    w_theta = w_theta * np.pi
    phi = np.arccos(t)

    kv = np.zeros((w_r.size, w_t.size, w_theta.size, 3))
    kv[:,:,:,0] = einsum('i,j,k->ijk', r, np.sin(phi), np.cos(theta)) # x
    kv[:,:,:,1] = einsum('i,j,k->ijk', r, np.sin(phi), np.sin(theta)) # y
    kv[:,:,:,2] = einsum('i,j->ij', r, np.cos(phi))[:,:,np.newaxis]   # z

    weights = einsum('i,j,k->ijk', r**2 * w_r, w_t, w_theta)
    return kv.reshape(-1,3), weights.ravel()
```

在倒空间中，每个积分网格k对应一个平面波函数。我们可以计算每个网格的轨道乘积的傅里叶变换：

∫ e^{-ik·r} χ_i(r) χ_j(r) d^3r = S_{i_x j_x}(k_x) S_{i_y j_y}(k_y) S_{i_z j_z}(k_z). (12.80)

每个笛卡尔分量的RR公式与我们在12.1.3.1节中介绍的重叠积分类似：

S_{i_x j_x}(k_x) = X_{AB} S_{i_x, j_x-1}(k_x) + S_{i_x+1, j_x-1}(k_x), (12.81)

S_{i_x, 0}(k_x) = (X_{PA} - \frac{ik_x}{2α_{ij}}) S_{i_x-1, j_x}(k_x) + \frac{i_x-1}{2α_{ij}} S_{i_x-2, 0}(k_x), (12.82)

$S_{00}(k_x) = \sqrt{\frac{\pi}{\alpha_{ij}}} e^{-\theta_{ij} X_{AB}^2 - \frac{k_x^2}{4\alpha_{ij}} - ik_x X_P}$

傅里叶变换程序可以如下开发：

```python
from basis import n_cart, iter_cart_xyz

def ft_primitive_overlap(li, lj, ai, aj, Ra, Rb, kv):
    aij = ai + aj
    Rab = Ra - Rb
    Rp = (ai * Ra + aj * Rb) / aij
    Rpa = Rp - Ra - 1j/(2*aij) * kv
    theta_ij = ai * aj / aij

    @lru_cache(1000)
    def get_S(i: int, j: int):
        if i < 0 or j < 0:
            return 0
        if i == j == 0:
            e = -theta_ij*Rab**2 - kv**2/(4*aij) - 1j*kv*Rp
            return (np.pi/aij)**.5 * np.exp(e)
        if j == 0:
            return Rpa * get_S(i-1, j) + (i-1)/(2*aij) * get_S(i-2, j)
        return get_S(i+1, j-1) + Rab * get_S(i, j-1)

    nfi = n_cart(li)
    nfj = n_cart(lj)
    nk = kv.shape[0]
    ft = np.zeros((nfi, nfj, nk))
    for i, (ix, iy, iz) in enumerate(iter_cart_xyz(li)):
        for j, (jx, jy, jz) in enumerate(iter_cart_xyz(lj)):
            ft[i,j] = (get_S(ix,jx)[:,0] * get_S(iy,jy)[:,1] *
                       get_S(iz,jz)[:,2])
    return ft
```

现在，我们可以开发一个数值积分程序来近似ERI。

```python
def primitive_ERI_with_ft(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    kv, weights = pw_3d_grids(30, 20, 20)
    Fij = ft_primitive_overlap(li, lj, ai, aj, Ra, Rb, kv)
    Fkl = ft_primitive_overlap(lk, ll, ak, al, Rc, Rd, -kv)
    coul_ft = .5/np.pi**2 / einsum('gx,gx->g', kv, kv)
    return einsum('g,g,ijg,klg->ijkl', weights, coul_ft, Fij, Fkl)
```

### 12.3 积分变换

量子化学中的积分变换通常指将算符的矩阵表示从原子轨道（AO，由GTO描述）变换到分子轨道（MO）的过程。

使用`np.einsum`函数通常可以正确实现该变换。例如，给定由12.1节中的解析积分程序生成的四索引ERI张量，可以使用以下`einsum`代码执行积分变换：

```python
mo_eri = np.einsum('pqrs,pi,qj,rk,sl->ijkl', eri, mo, mo, mo, mo,
                    optimize=True)
```

`optimize=True`参数是必要的，因为它将五张量缩并分解为四个步骤，每次变换一个索引。这导致计算复杂度按$N^5$缩放，中间状态的内存消耗为$N^4$。变换在内存中执行，通常称为*核内*变换。

当系统中涉及更多AO函数时，内存可能不足以容纳整个ERI张量、存储变换后的积分或保存`einsum`函数生成的任何中间结果。在这种情况下，我们需要使用所谓的*核外*方法执行积分变换，该方法利用磁盘存储来处理任何中间张量。

核外方法的瓶颈是磁盘I/O性能。第9章讨论的I/O优化技术可用于提高I/O效率。此外，在设计核外积分变换算法时，我们可以实施以下优化策略：

-   减少I/O操作传输的数据量。
-   使用内存缓冲区在调用I/O之前存储大量数据，以减少I/O操作次数。
-   确保顺序读写以减少每次I/O操作的开销。
-   异步执行I/O操作，重叠计算和I/O操作。

### 减少I/O操作量

四索引积分变换需要四步张量缩并，涉及三个中间张量。如果所有三个中间张量都存储在磁盘上，则需要读写$N^4$大小的张量三次。其中一些缩并可以组合以减少必要的存储。例如，我们可以应用两步变换算法，该算法只需要存储一个中间张量。第一步，我们变换两个索引，例如$ijkl$中的$ij$，并将生成的中间张量保存到磁盘。第二步，我们读取中间张量，变换剩余的两个索引，然后获得完全变换的积分。

为了减少I/O量，我们还可以利用ERI张量内的对称性。在两步变换算法中，AO基中的ERI张量和部分变换的中间结果都表现出四重置换对称性

$(ij|kl) = (ji|kl) = (ij|lk). \quad (12.84)$

通过结合这种对称性，我们不仅减少了计算量，还将I/O量减少到$\frac{1}{4}N^4$。

### 顺序读写的存储格式

在两步积分变换算法中，由于可用内存的限制，积分计算和张量缩并通常需要分批处理。当执行第一个电子的积分变换时，内存仅足以存储第二个电子的部分AO索引。第二个电子上的整个AO列表需要分成多个批次进行处理。类似地，当执行第二个电子的积分变换时，我们可能需要分批读取第一个电子的索引。

这个过程隐式地在磁盘上引入了张量转置。如果第一步将第一个电子的索引（$ijkl$中的$ij$）连续存储在磁盘上，则索引$kl$在存储中无法保持连续。在第二步中读取部分$ij$索引以及整个$kl$索引集时，无法实现连续数据访问。如果存储设计为在第二步中保持$kl$索引连续，则会中断第一步中$ij$索引的连续存储。因此，我们无法有效利用`np.memmap`来存储ERI张量或中间张量。不连续的读写严重影响`np.memmap`的性能。

带有分块的HDF5格式是此场景更合适的选择。虽然分块不偏向任何特定的数据访问模式，但它缓解了访问少量行或列时的数据不连续性问题。

配置分块大小时，最好将分块与文件系统的块大小对齐。操作系统以块为单位读写数据。理论上，对齐的分块大小将为我们提供最小的I/O操作开销。大多数文件系统使用4096字节（4 KB）的块大小，相当于双精度下的512个元素。分块的最优大小可以选择为512的倍数。

### 内存缓冲区

在积分变换的第一步中，我们需要一个内存缓冲区来临时保存积分。一旦积累了足够的数据，就会调用HDF5数据存储API。这种方法有助于避免重复调用I/O API，从而减少I/O操作的开销。

内存缓冲区是越大越好吗？答案是否定的，尽管通常更倾向于使用相对较大的内存缓冲区。考虑到`einsum`缩并过程可能会生成额外的临时数据，非常大的中间张量可能导致内存管理开销，甚至可能超出可用内存，导致内存不足错误。此外，较大的内存缓冲区会增加页面错误，从而显著影响效率。

## 异步 I/O 操作

通过利用 Python 多线程，可以将 I/O 操作放入单独的线程中，以实现计算和 I/O 操作的重叠。第一步的数据写入可以异步执行。然而，异步写入可能不会显著提升性能，因为操作系统可以自动使用主内存来缓存写入操作，从而隐式地应用异步数据写入。一种更有效的异步 I/O 操作方法是在第二步的读取操作期间预取数据。第 9 章中开发的 `iterate_with_prefetch` 函数可用于实现数据预取。

在考虑了上述关键点之后，我们可以实现积分变换程序。以下代码演示了变换第一个电子原子轨道的第一步：

```python
import tempfile, itertools, h5py, numpy as np
from contextlib import contextmanager
from basis import gto_offsets
from eri_OS_rys import contracted_ERI, pack_gto_attrs

IO_BUF_SIZE = 1e7 # 800 MB

def transform_outcore(gtOS, mo):
    '''Outcore integral transformation for two-electron integrals:
    einsum('pqrs,pi,qj,rk,sl->ijkl', eri, mo, mo, mo, mo)
    '''
    n_shells = len(gtOS)
    offsets = gto_offsets(gtOS)
    gto_params = pack_gto_attrs(gtOS)
    nao, nmo = mo.shape
    ao_idx1, ao_idx2 = np.tril_indices(nao)
    mo_idx1, mo_idx2 = np.tril_indices(nmo)
    nao_pair = len(ao_idx1)
    nmo_pair = len(mo_idx1)

    @contextmanager
    def temp_h5dat():
        with tempfile.TemporaryDirectory(dir='.') as tmpdir:
            with h5py.File(f'{tmpdir}/eri.h5', 'w') as f:
                yield f.create_dataset('eri', (nmo_pair, nao_pair),
                                       dtype='f8', chunks=(320,320)) # (1)

    with temp_h5dat() as dataset:
        p1 = 0
        def save_data(buf):
            nonlocal p1
            dat = np.hstack(buf)
            p0, p1 = p1, p1 + dat.shape[1]
            dataset[:,p0:p1] = dat

        with background(save_data) as write:  # (2)
            buf = []
            for shell_k in range(n_shells):
                k0, lk, Rc, exps_k, norm_ck = gto_params[shell_k]
                k1 = offsets[shell_k+1]
                eri = np.empty((nao, nao, k1-k0, lk))  # (3)
                for ((i0, li, Ra, exps_i, norm_ci),
                     (j0, lj, Rb, exps_j, norm_cj)) \
                        in itertools.product(*(gto_params,)*2):
                    if i0 < j0: # symmetry between ij in (ij|kl)  # (4)
                        continue
                    for l0, ll, Rd, exps_l, norm_cl in gto_params[:shell_k+1]: # (5)
                        contracted_ERI(li, lj, lk, ll, exps_i, exps_j, exps_k, exps_l,
                                      norm_ci, norm_cj, norm_ck, norm_cl,
                                      Ra, Rb, Rc, Rd, eri, i0, j0, 0, l0)
                eri[ao_idx2, ao_idx1] = eri[ao_idx1, ao_idx2]  # (6)
                for k, l0 in enumerate(range(k0, k1)):  # (7)
                    dat = eri[:,:,:,k,l0+1]
                    dat = np.einsum('pqs,pi,qj->ijs', dat, mo, mo, optimize=True)
                    dat = dat[mo_idx1, mo_idx2] # symmetry between ij in (ij|kl)
                    buf.append(dat)
                    if sum(x.size for x in buf) > IO_BUF_SIZE:
                        write(buf)
                        buf = []
            if buf: # sync the remaining data in buf
                write(buf)
```

在第 (1) 行，我们选择块大小为 (320, 320)，这对应于 200 个块，每个块大小为 4 KB。在生成原子轨道基组的电子排斥积分时，启用了四重置换对称性（对于 $(ij|kl)$，$i \ge j$ 且 $k \ge l$）。在第 (4) 行和第 (6) 行，利用了第一个电子原子轨道的置换对称性。在第 (3)、(5) 和 (7) 行，考虑了第二个电子原子轨道的置换对称性。因此，我们只在第 (3) 行分配必要大小的临时数组，并且只在第 (7) 行访问必要的元素。当内存缓冲区达到约 800 MB 时，程序触发数据写入操作并重置内存缓冲区。一个专门用于数据写入操作的线程在第 (2) 行初始化。异步函数实现如下：

## 556 第 12 章 积分计算

```python
@contextmanager
def background(fn):
    with ThreadPoolExecutor(max_workers=1) as ex:
        future = None
        def bg_worker(*args, **kwargs):
            nonlocal future
            # Block the IO operation to avoid using too many memory
            if future is not None:
                future.result()
            future = ex.submit(fn, *args, **kwargs)

        try:
            yield bg_worker
        finally:
            if future is not None:
                future.result()
```

然后我们可以实现第二个电子的积分变换。

```python
from pychem_book.chap09.io_utils import iterate_with_prefetch

def transform_outcore(gtos, mo):
    ...

    with temp_h5dat() as dataset:
        ...

        block_size = 320                                        # (1)
        tasks = range(0, nmo_pair, block_size)
        def loader(i0):
            i1 = min(i0 + block_size, nmo_pair)
            return dataset[i0:i1]

        out = np.empty((nmo_pair, nmo_pair))                    # (2)
        for i0, buf in iterate_with_prefetch(tasks, loader):
            di = buf.shape[0]
            dat = np.empty((di, nao, nao))
            dat[:, ao_idx1, ao_idx2] = buf # fill lower triangular part
            dat[:, ao_idx2, ao_idx1] = buf # fill upper triangular part
            dat = np.einsum('xrs,rk,sl->xkl', dat, mo, mo, optimize=True)
            out[i0:i0+di] = dat[:, mo_idx1, mo_idx2]
        return out
```

最好将 `block_size` 与 HDF5 文件的块配置对齐，如第 (1) 行所示。在第 (2) 行，我们分配了一个 NumPy 数组作为输出容器来存储变换后的积分，以简化操作。或者，输出可以是 `np.memmap`，或者常规的 HDF5 数据集。

### 总结

在本章中，我们探讨了高斯型轨道的解析积分计算算法，包括 McMurchie-Davidson、Obara-Saika 和 Rys 求积方法。此外，我们还介绍了积分求积的评估方法、使用多项式近似来降低 Rys 求积算法的计算开销、使用傅里叶变换近似计算双电子积分的方法，以及在分子轨道基组中计算积分的积分变换程序。

我们展示了积分算法如何从数学公式开始逐步优化。在使用 Python 实现积分程序时，不必一开始就优先考虑程序效率。我们说明了如何使用动态规划技术快速开发出正确的版本。随后，我们利用 LRU 缓存分析递归程序，并将其重写为迭代代码。然后，我们介绍了 Python 编译技术来优化迭代代码。最后，我们采用元编程技术展开程序，以最小化各种开销。通过这一系列的程序优化步骤，Python 积分程序达到了与原生 C/C++ 实现相当的性能。

积分程序是 Python 编译的一个经典例子。在这个例子中，我们展示了 Numba JIT 编译和 Cython 编译在处理复杂数值计算问题时的技术。Python 编译的主要技巧是尽可能移除 Python 风格的元素。此外，对于 Numba JIT 编译，也建议避免使用面向对象的代码。Numba 和 Cython 各有优势。Numba JIT 编译可以自动优化 NumPy 操作和函数，有效减少 Python 函数调用的开销。而 Cython 编译在处理高维数组时效率更高。为了充分利用每种工具的优势，可以将这些编译技术与原生 C/C++ 程序通过 ctypes 集成，以实现最佳效率。

### 参考文献

[1] B.P. Pritchard, D. Altarawy, B. Didier, T.D. Gibson, T.L. Windus, New basis set exchange: an open, up-to-date resource for the molecular sciences community, Journal of Chemical Information and Modeling 59 (11) (2019) 4814–4820, https://doi.org/10.1021/acs.jcim.9b00725, PMID: 31600445.

## 第558章 第12章 积分计算

[2] H.B. Schlegel, M.J. Frisch, 笛卡尔坐标系与纯球谐高斯基组之间的转换，《国际量子化学杂志》54(2) (1995) 83–87, https://doi.org/10.1002/qua.560540202, https://onlinelibrary.wiley.com/doi/pdf/10.1002/qua.560540202, https://onlinelibrary.wiley.com/doi/abs/10.1002/qua.560540202.

[3] R. Flores-Moreno, R.J. Alvarez-Mendez, A. Vela, A.M. Köster, 赝势积分的半数值计算，《计算化学杂志》27(9) (2006) 1009–1019, https://doi.org/10.1002/jcc.20410, https://onlinelibrary.wiley.com/doi/pdf/10.1002/jcc.20410, https://onlinelibrary.wiley.com/doi/abs/10.1002/jcc.20410.

[4] T. Helgaker, P. Jørgensen, J. Olsen, 分子积分计算，John Wiley & Sons, Ltd, 2000, 第9章, 第336–432页, https://doi.org/10.1002/9781119019572.ch9, https://onlinelibrary.wiley.com/doi/pdf/10.1002/9781119019572.ch9, https://onlinelibrary.wiley.com/doi/abs/10.1002/9781119019572.ch9.

[5] N. Flocke, V. Lotrich, 面向对象电子结构计算实现的高效电子积分及其广义导数，《计算化学杂志》29(16) (2008) 2722–2736, https://doi.org/10.1002/jcc.21018, https://onlinelibrary.wiley.com/doi/pdf/10.1002/jcc.21018, https://onlinelibrary.wiley.com/doi/abs/10.1002/jcc.21018.

[6] Numba 开发者, Numba 参考手册 - 支持的 NumPy 特性, https://numba.readthedocs.io/en/stable/reference/numpysupported.html, 2024.

[7] S. Behnel, R. Bradshaw, D.S. Seljebotn, G. Ewing, W. Stein, G. Gellner 等, 面向 NumPy 用户的 Cython - 使用内存视图进行高效索引, https://cython.readthedocs.io/en/latest/src/userguide/numpy_tutorial.html#efficient-indexing-with-memoryviews, 2024.

[8] M. Head-Gordon, J.A. Pople, 一种使用递推关系计算双电子高斯积分及其导数的方法，《化学物理杂志》89(9) (1988) 5777–5786, https://doi.org/10.1063/1.455553, https://pubs.aip.org/aip/jcp/article-pdf/89/9/5777/18972946/5777_1_online.pdf.

[9] P.M. Gill, 高斯基组上的分子积分，收录于：J.R. Sabin, M.C. Zerner (编), 《量子化学进展》，《量子化学进展》第25卷, Academic Press, 1994, 第141–205页, https://doi.org/10.1016/S0065-3276(08)60019-2, https://www.sciencedirect.com/science/article/pii/S0065327608600192.

[10] GNU 编译器集合团队, GCC 文档 - 限制指针别名, https://gcc.gnu.org/onlinedocs/gcc/Restricted-Pointers.html, 2024.

[11] GNU 编译器集合团队, GCC 文档 - 循环特定编译指示, https://gcc.gnu.org/onlinedocs/gcc/Loop-Specific-Pragmas.html, 2024.

[12] 英特尔公司, 英特尔内置函数指南, https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html, 2024.

[13] G. Bill, 内存分配策略, https://www.gingerbill.org/series/memory-allocation-strategies/, 2024.

[14] W.H. Press, S.A. Teukolsky, W.T. Vetterling, B.P. Flannery, 《数值算法大全 第三版：科学计算的艺术》，第三版, Cambridge University Press, USA, 2007.

[15] V.I. Lebedev, D.N. Laikov, 一种131阶代数精度的球面积分公式，《报告·数学》59 (1999) 477–481, https://api.semanticscholar.org/CorpusID:118893131.

## 第13章 平均场方法

平均场计算是量子化学应用的基础。几乎所有量子化学方法都以平均场计算作为初始步骤。本章致力于平均场方法的实现，特别是哈特里-福克（HF）和科恩-沈密度泛函理论（KS-DFT）。

积分计算是平均场计算中最具挑战性且最耗时的任务。平均场程序可以利用第12章描述的积分程序来开发。除了积分计算，实现平均场程序还可能涉及以下问题：

-   在构建库仑矩阵和交换矩阵时，如何有效利用电子排斥积分中的置换对称性？
-   在KS-DFT方法中，如何数值计算交换-关联势的积分？
-   如何实现积分计算代码与库仑矩阵构建代码之间的跨函数优化？
-   鉴于许多平均场方法具有非常相似的结构，如何设计和组织程序以复用不同平均场方法的函数？
-   如何操作初始猜测以加速平均场计算的收敛？

本章不会深入探讨平均场方法的详细理论。HF和KS-DFT的理论基础可以在标准的量子化学教科书中找到。理解这些理论的两个高度推荐的参考文献是：

-   *《现代量子化学：高级电子结构理论导论》*，作者 Attila Szabo 和 Neil S. Ostlund [1]；
-   *《原子与分子的密度泛函理论》*，作者 Robert G. Parr 和 Weitao Yang [2]。

本章建立在前面几章开发的若干技术之上。为了管理众多的平均场变体，我们将参考第1章（Python编程环境）中开发的Python模块化设计原则，以及第5章（元编程与非数值计算）中讨论的元编程技术。为了保存平均场计算的中间数据并便于重启这些计算，我们将利用第6章（输入与输出）中开发的技术。

### 13.1 自洽迭代程序

在平均场方法中，波函数由单个斯莱特行列式表示。通过使用一组单粒子轨道 $\phi_i$，我们可以构建斯莱特行列式并推导出平均场方法的总能量表达式：

$$E_{\text{HF}} = \sum_{i \in \text{occ}} \langle \phi_i | h_{\text{core}} | \phi_i \rangle + E_{\text{coul}} + E_{\text{x}} + E_{\text{nn}} \quad (13.1)$$
$$E_{\text{KS}} = \sum_{i \in \text{occ}} \langle \phi_i | h_{\text{core}} | \phi_i \rangle + E_{\text{coul}} + E_{\text{xc}} + E_{\text{nn}} \quad (13.2)$$

这里，$h_{\text{core}}$ 表示单电子核心哈密顿量：

$$h_{\text{core}} = \sum_i -\frac{1}{2} \nabla_i^2 \sum_{iA} \frac{-Z_A}{|\mathbf{r}_i - \mathbf{R}_A|}. \quad (13.3)$$

$E_{\text{coul}}$、$E_{\text{x}}$ 和 $E_{\text{xc}}$ 分别对应于与双电子相互作用相关的*库仑能*、*精确交换能*和*交换-关联（XC）能*。$E_{\text{nn}}$ 表示核排斥能。

将变分原理应用于总能量，得到轨道的本征值方程：

$$\mathbf{FC} = \mathbf{SCE}, \quad (13.4)$$

其中 $\mathbf{F}$ 是福克矩阵，$\mathbf{S}$ 是重叠矩阵，$\mathbf{C}$ 表示轨道系数，$\mathbf{E}$ 表示轨道能量。福克矩阵由两项组成：

$$\mathbf{F} = \mathbf{h}_{\text{core}} + \mathbf{V}_{\text{eff}}. \quad (13.5)$$

有效势矩阵 $\mathbf{V}_{\text{eff}}$ 源于电子之间的相互作用。该矩阵需要在自洽场迭代过程中不断更新。

通常，$\mathbf{V}_{\text{eff}}$ 可以表示为几个分量的组合：

$$\mathbf{V}_{\text{eff}} = \mathbf{J} - a\mathbf{K} + b\mathbf{V}_{\text{xc}}. \quad (13.6)$$

$\mathbf{J}$ 矩阵源于库仑能 $E_{\text{coul}}$，而 $\mathbf{K}$ 和 $\mathbf{V}_{\text{xc}}$ 分别源自精确交换能 $E_{\text{x}}$ 和交换-关联能 $E_{\text{xc}}$。$\mathbf{V}_{\text{eff}}$ 是区分不同平均场模型（如闭壳层方法的哈特里-福克（HF）和科恩-沈（KS）、开壳层方法以及广义自旋轨道方法）的关键量。例如，在闭壳层HF方法中，$\mathbf{V}_{\text{eff}}$对应于 $a = \frac{1}{2}$ 和 $b = 0$。

$$\mathbf{V}_{\text{eff}} = \mathbf{J} - \frac{1}{2}\mathbf{K} \quad (13.7)$$

其中

$$J_{\mu\nu} = \sum_{\kappa\lambda} (\mu\nu|\kappa\lambda)\gamma_{\lambda\kappa}, \quad (13.8)$$
$$K_{\mu\nu} = \sum_{\kappa\lambda} (\mu\lambda|\kappa\nu)\gamma_{\lambda\kappa}, \quad (13.9)$$

密度矩阵 $\gamma$ 由下式给出

$$\gamma_{\mu\nu} = \sum_{i \in \text{occ}} 2C_{\mu i}C_{\nu i}^*. \quad (13.10)$$

$\mathbf{V}_{\text{eff}}$ 的计算涉及电子排斥积分的解析求值和密度泛函理论（DFT）交换-相关（XC）泛函的数值积分。它们是平均场方法中计算成本的主要来源。我们将在接下来的两节中为这些过程开发计算程序。

平均场波函数本质上是一组正交归一的轨道。为了计算这些平均场轨道，我们需要构建 Fock 矩阵。然而，Fock 矩阵的构建依赖于轨道本身，导致了一个递归关系。为了解决这个问题，我们可以采用不动点迭代法来求解平均场问题。这种迭代方法为平均场计算提供了最直接的算法，称为自洽场（SCF）迭代。SCF 迭代从轨道的初始猜测（或密度矩阵）开始，用于构建 Fock 矩阵。然后我们求解 Fock 矩阵的本征值问题以获得一组新的轨道。这个过程重复进行，直到解收敛到一个稳定点。

利用 `NumPy` 和 `SciPy` 提供的 `einsum` 函数和对角化函数，以及第 12 章开发的积分程序，实现一个简单的限制性 HF 方法的 SCF 迭代并不困难。然而，如果我们旨在开发一个更通用的 SCF 程序以适应各种平均场方法，那么 SCF 程序的设计需要具有足够的灵活性。SCF 过程应分解为几个中间步骤，每个步骤对应一个单独的函数调用。这些函数应作为接口暴露出来，允许不同的平均场模型进行重写，从而便于重用 SCF 程序。这些接口可以组织成一个 SCF 类，包含以下功能：

- 一个构建 $\mathbf{h}_{\text{core}}$ 和重叠矩阵的方法，这些在 SCF 迭代过程中保持不变。
- 一个构建初始猜测的方法，可以是轨道或密度矩阵。
- `get_veff` 方法，用于计算给定平均场波函数的有效势矩阵。
- `get_fock` 方法，用于从 $\mathbf{h}_{\text{core}}$ 矩阵和 $\mathbf{V}_{\text{eff}}$ 矩阵组装 Fock 矩阵。
- 一个本征值求解器，用于生成分子轨道和轨道能量。
- 一个根据轨道和轨道能量构建新波函数的方法。
- `check_convergence` 方法，其中计算额外的量，如密度矩阵、轨道梯度和平均场能量，以评估 SCF 迭代的收敛性。

下面是一个最小化的 SCF 程序实现，它包含了上述考虑。

```python
class SCFWavefunction:
    gtos = None
    orbitals = None
    energies = None
    occupancies = None
    density_matrices = None

def scf_iter(model, wfn: SCFWavefunction = None) -> SCFWavefunction:
    hcore, s = model.get_hcore_s()
    if wfn is not None:
        wfn = model.get_initial_guess()
    converged = False
    while not converged:
        f = model.get_fock(wfn, hcore, s)
        mo_orbitals, mo_energies = model.eigen(f, s, wfn)
        wfn, wfn_old = model.make_wfn(mo_orbitals, mo_energies), wfn
        if model.check_convergence(wfn, wfn_old):
            converged = True
    return wfn
```

一个限制性闭壳层 HF 类可以根据此 SCF 程序中定义的接口来实现：

```python
class RHF:
    def __init__(self, mol, gtos):
        self.mol = mol
        self.gtos = gtos
        self.threshold = 1e-6

    @lru_cache
    def get_hcore_s(self):
        mol = self.mol
        s = overlap_MD.get_matrix(self.gtos, overlap_MD.primitive_overlap)
        t = overlap_MD.get_matrix(self.gtos, overlap_MD.primitive_kinetic)
        v = sum(-z * coulomb_1e_MD.get_matrix(self.gtos, Rc)
                for z, Rc in zip(mol.nuclear_charges, mol.coordinates))
        return t+v, s

    def get_initial_guess(self):
        h, s = self.get_hcore_s()
        return self.make_wfn(*self.eigen(h, s))

    @property
    @lru_cache
    def eri_tensor(self):
        return eri_OS_unrolled(self.gtos)

    @lru_cache(2) # (1)
    def get_jk(self, wfn):
        dm = wfn.density_matrices
        j = einsum('ijkl,lk->ij', self.eri_tensor, dm)
        k = einsum('ijkl,jk->il', self.eri_tensor, dm)
        return j, k

    def get_veff(self, wfn):
        j, k = self.get_jk(wfn)
        return j - k * .5

    def get_fock(self, wfn, hcore, s):
        veff = self.get_veff(wfn)
        return hcore + veff

    def eigen(self, fock, overlap):
        e, c = scipy.linalg.eigh(fock, overlap)
        return c, e

    def make_wfn(self, orbitals, energies):
        return RestrictedCloseShell(self, orbitals, energies)

    def check_convergence(self, wfn, wfn_old):
        t1 = t2 = self.threshold * 1e3
        t3 = self.threshold
        dm = wfn.density_matrices
        dm_old = wfn_old.density_matrices
        return (np.linalg.norm(dm - dm_old) < t1
                and np.linalg.norm(self.orbital_gradients(wfn)) < t2
                and abs(self.total_energy(wfn)
                        - self.total_energy(wfn_old)) < t3)

    def total_energy(self, wfn):
        hcore, s = self.get_hcore_s()
        j, k = self.get_jk(wfn)
        dm = wfn.density_matrices
        e = einsum('ij,ji', hcore, dm)
        e += einsum('ij,ji', j, dm) * .5 - einsum('ij,ji', k, dm) * .25
        e += self.mol.nuclear_repulsion_energy()
        return e

    def orbital_gradients(self, wfn):
        hcore, s = self.get_hcore_s()
        fock = self.get_fock(wfn, hcore, s)
        fock_mo = wfn.orbitals.T.dot(fock).dot(wfn.orbitals)
        occ = wfn.occupancies
        return fock_mo[occ!=0, occ[:,None]==0].ravel() * 2.

class RestrictedCloseShell(SCFWavefunction):
    def __init__(self, mf, orbitals, energies):
        self.gtos = mf.gtos
        self.orbitals = orbitals
        self.energies = energies
        nocc = mf.mol.nelectron // 2
        self.occupancies = np.zeros_like(energies)
        self.occupancies[:nocc] = 2.

    @property
    @lru_cache
    def density_matrices(self):
        c = self.orbitals
        return (c * self.occupancies).dot(c.T)
```

积分函数，包括 `primitive_overlap`、`primitive_kinetic`、`coulomb_1e_MD` 和 `eri_0S_unrolled`，在第 12 章中已开发。这些积分被缓存以避免在 SCF 迭代期间重新计算。一些函数，如 `get_jk` 和 `get_veff`，被类的多个方法调用，例如 `orbital_gradients`、`total_energy` 和 `convergence_check`。在 SCF 迭代中，这些函数很可能对相同的波函数对象被多次求值。为了优化性能，缓存这些函数最近一次调用的结果是有用的，如第 (1) 行所示。为了确保缓存的正确性，`SCFWavefunction` 对象应该是不可变的。这意味着每当我们想要修改波函数对象的属性时，例如轨道占据数，我们应该创建一个新的波函数对象，而不是就地修改属性。

通过重写 RHF 类的特定方法，我们可以推导出各种平均场模型。例如，要实现限制性 Kohn-Sham (RKS) 方法，我们只需要修改 RHF 类的 `get_veff` 和 `total_energy` 方法，而保持所有其他组件不变。这两个方法中交换-相关（XC）能量 `exc` 和 XC 矩阵 `vxc` 的计算将在第 13.3 节中讨论。

```python
class RKS(RHF):
    def get_veff(self, wfn):
        j, k = self.get_jk(wfn)
        vxc = get_vxc(wfn)
        return j - hybrid_factor * k + vxc

    def total_energy(self, wfn):
        hcore, s = self.get_hcore_s()
        j, k = self.get_jk(wfn)
        exc = get_exc(wfn)
        dm = wfn.density_matrices
        return (einsum('ij,ji', hcore, dm) + einsum('ij,ji', j, dm) * .5
                - einsum('ij,ji', k, dm) * .25 * hybrid_factor
                + exc + self.mol.nuclear_repulsion_energy())
```

其他平均场模型可以通过重写基础 SCF 类的特定函数来适应相同的框架。下面，我们将概述一些平均场模型以及每个模型需要重写的函数。具体的实现细节将被省略。

- 非限制性 HF (UHF)：此方法涉及为自旋向上和自旋向下轨道构建两个 $\mathbf{V}_{\text{eff}}$ 矩阵和两个 Fock 矩阵。两组轨道导致 `get_veff`、`total_energy`、`orbital_gradients`、`eigen` 和 `make_wfn` 的修改。
- 限制性开壳层 HF (ROHF)：此方法也需要两个 $\mathbf{V}_{\text{eff}}$ 矩阵，分别对应于自旋向上和自旋向下的密度矩阵。Fock 矩阵的构建方式不同，不仅仅是 $\mathbf{h} + \mathbf{V}_{\text{eff}}$ 的加法。受影响的函数是 `get_veff`、`get_fock`、`total_energy`、`orbital_gradients` 和 `make_wfn`。
- 无自旋约束的广义 HF (GHF)：此方法导致重叠矩阵、$\mathbf{h}$ 矩阵和 $\mathbf{V}_{\text{eff}}$ 矩阵的维度更大。受影响的函数是 `get_hcore_s`、`get_veff` 和 `make_wfn`。
- UKS：作为一种 DFT 方法，UKS 方法需要在 $\mathbf{V}_{\text{eff}}$ 和总能量计算中包含 XC 泛函，类似于 RKS 方法。函数 `get_veff` 和 `total_energy` 应在 UHF 方法的基础上进行重写。
- ROKS：类似于 UKS，ROKS 方法需要在 ROHF 方法的基础上重写 `get_veff` 和 `total_energy` 函数。

## 566 第13章 平均场方法

-   GKS：与UKS类似，GKS方法需要在GHF方法的基础上重写`get_veff`和`total_energy`函数。
-   4分量狄拉克-哈特里-福克（DHF）：这种相对论性方法使用与非相对论方法不同的哈密顿量和基函数。它影响涉及积分计算的函数，包括`get_hcore_s`、`get_veff`和`make_wfn`。
-   狄拉克-科恩-沈（DKS）：这种相对论性DFT方法DKS需要在DHF方法的基础上重写`get_veff`和`total_energy`函数。

在这些HF和KS类的基础上，可以引入额外的处理并推导出更多平均场模型的变体：

-   标量相对论修正：标量相对论修正可以应用于非相对论方法。只需修改`get_hcore_s`函数。
-   自旋-轨道耦合：引入单电子自旋-轨道耦合效应会在GHF和GKS方法的`get_hcore_s`函数中增加一个额外的矩阵。
-   两分量相对论理论[3-6]：这种相对论方法扩展了GHF或GKS方法，需要修改`get_hcore_s`函数。
-   密度拟合（DF）近似[7,8]：DF技术可用于加速电子排斥积分（ERIs）的计算。要实现此近似，需要重写`get_jk`函数。
-   伪谱方法[9]：与DF技术类似，此方法可以加速交换矩阵的计算。因此，需要重写`get_jk`函数。
-   QM/MM方法[10,11]：量子力学（QM）计算在经典分子力学（MM）粒子的静电势下进行。可以重写`get_hcore_s`函数以包含静电势，并可以调整`total_energy`函数以包含来自MM组分的能量贡献。
-   隐式溶剂模型：溶剂效应由依赖于密度矩阵的外部势表示。此势需要在SCF迭代过程中更新。相关函数是`get_veff`和`total_energy`。
-   经典色散修正：这些修正不改变量子哈密顿量。只需调整底层类的`total_energy`函数。
-   点群对称性适配：对称性信息可用于将Fock矩阵块对角化。利用此对称性信息的一个直接方法是重写`eigen`函数。此外，对称性信息可能用于构建波函数和计算积分。在这种情况下，需要重写`make_wfn`和`get_veff`。
-   热展宽方法：展宽方法可以通过修改轨道占据数来改善SCF收敛性。函数`make_wfn`、`total_energy`和`orbital_gradients`与此方法相关。
-   约束DFT：通过使用`get_veff`调整有效势，此方法影响电子密度分布和波函数。
-   Γ点的周期性边界条件（PBC）：由于Γ点的轨道可以是实数，因此Γ点的平均场PBC类可以重用分子平均场类的大部分功能。周期性的使用直接影响`get_hcore_s`和`get_veff`函数中的积分计算。`total_energy`函数也需要修改，因为PBC下的总能量计算与分子中的不同。
-   k点适配PBC：k点PBC方法引入了一个额外的索引来标记轨道和积分的k点对称性。这导致底层变量的数据结构与分子平均场类不同。所有方法都必须重写以适应额外的k点索引。然而，PBC平均场类仍然可以适配到现有的SCF迭代程序中。

这些平均场特性可以组合形成新的平均场模型。这种灵活性使代码结构和平均场方法的层次结构变得复杂。我们将在第13.5节进一步讨论这个问题。

### 13.2 库仑和交换矩阵

在第13.1节中，我们使用了`einsum`函数来计算库仑矩阵**J**和交换矩阵**K**。此功能可以在以下代码片段中抽象：

```python
from eri_0S_rys import get_eri_tensor
eri_tensor = eri_0S_unrolled(gtos)
jmat = einsum('ijkl,ji->kl', eri, dm)
kmat = einsum('ijkl,jk->il', eri, dm)
```

在此过程中，积分张量`eri_tensor`的计算是计算量最大的步骤。这里，我们计算了整个ERI张量，其中包含大量冗余积分。为了提高性能，我们可以利用ERIs的8重置换对称性：

$(ij|kl) = (ji|kl) = (ij|lk) = (ji|lk)$
$= (kl|ij) = (kl|ji) = (lk|ij) = (lk|ji).$ (13.11)

考虑这种对称性，我们只需要计算满足条件$i \ge j, k \ge l$，且复合索引$(ij) \ge (kl)$的唯一积分。

一种结合8重对称性的方法是修改`get_eri_tensor`函数。我们可以计算ERI张量中必要的积分，然后根据置换关系(13.11)填充张量的其余部分。然而，此算法需要大量内存来存储ERI张量，并且在填充整个张量时会产生显著的内存访问开销。

一种改进的方法是仅计算唯一积分，并根据8重对称性用八种类型的缩并来消耗它们。以交换矩阵为例，八种缩并模式是：

```python
einsum('ijkl,jk->il', eri, dm)
einsum('ijkl,ik->jl', eri, dm)
einsum('ijkl,jl->ik', eri, dm)
einsum('ijkl,il->jk', eri, dm)
einsum('ijkl,kj->li', eri, dm)
einsum('ijkl,ki->lj', eri, dm)
einsum('ijkl,lj->ki', eri, dm)
einsum('ijkl,li->kj', eri, dm)
```

请注意，第12章中开发的积分程序将单个GTO壳层作为基本单位。给定四个GTO壳层（一个壳层四元组）的索引，我们可以计算一个小的四索引ERI张量，并立即用八种缩并模式处理它。这种方法更节省内存。
要实现此算法，我们从一个不考虑任何对称性的函数开始。

```python
def dispatch(gto_params, shell_idx):
    '''此函数给出壳层四元组中四个GTO壳层的所有位置'''
    i, j, k, l = shell_idx
    i0, i1 = gto_params[i][:2]
    j0, j1 = gto_params[j][:2]
    k0, k1 = gto_params[k][:2]
    l0, l1 = gto_params[l][:2]
    return i0, i1, j0, j1, k0, k1, l0, l1

def contract_k_s1(kmat, gto_params, dm, shell_idx):
    i0, i1, j0, j1, k0, k1, l0, l1 = dispatch(gto_params, shell_idx)
    sub_eri = get_eri_sub_tensor(gto_params, shell_idx)
    kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    return

def build_k(gtos, dm):
    nao = num_functions(gtos)
    kmat = np.zeros((nao, nao))
    gto_params = pack_gto_attrs(gtos)
    ngtos = len(gtos)
    for i, j, k, l in itertools.product(*[range(ngtos)]*4):
        contract_k_s1(kmat, gto_params, dm, (i,j,k,l))
    return kmat
```

基于此实现，很容易应用四重置换对称性：

$(ij|kl) = (ji|kl) = (ij|lk) = (ji|lk)$, (13.12)

对于满足$i \ge j$和$k \ge l$的GTO函数。然而，当两个GTO壳层的ID相同时，其中的GTO函数不一定满足$i \ge j$或$k \ge l$的条件。为了处理这种特殊情况，应排除某些缩并模式。

```python
def contract_k_s4(kmat, gto_params, dm, shell_idx):
    '''i>=j 且 k>=l'''
    i, j, k, l = shell_idx
    if i < j or k < l:
        return
    i0, i1, j0, j1, k0, k1, l0, l1 = dispatch(gto_params, shell_idx)
    sub_eri = get_eri_sub_tensor(gto_params, shell_idx)
    if i > j and k > l:
        kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
        kmat[j0:j1,l0:l1] += einsum('ijkl,ik->jl', sub_eri, dm[i0:i1,k0:k1])
        kmat[i0:i1,k0:k1] += einsum('ijkl,jl->ik', sub_eri, dm[j0:j1,l0:l1])
        kmat[j0:j1,k0:k1] += einsum('ijkl,il->jk', sub_eri, dm[i0:i1,l0:l1])
    elif i > j: # k == l
        kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
        kmat[j0:j1,l0:l1] += einsum('ijkl,ik->jl', sub_eri, dm[i0:i1,k0:k1])
    elif k > l: # i == j
        kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
        kmat[i0:i1,k0:k1] += einsum('ijkl,jl->ik', sub_eri, dm[j0:j1,l0:l1])
    else: # i == j 且 k == l
        kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    return
```

条件$(ij) \ge (kl)$需要仔细处理，因为应用起来更复杂。当$i > k$时，条件$(ij) > (kl)$自然满足。这导致了8重对称性版本`contract_k_s8`，我们可以在`contract_k_s4`实现的基础上交换$ij$和$kl$。当$i = k$时，对于某些$j$和$l$的值，仍然可以在$ij$和$kl$之间施加对称性。然而，在这种情况下正确管理$ij$和$kl$之间的对称性更具挑战性。在当前实现中，我们忽略它们的对称性并直接调用`contract_k_s4`函数，尽管这种方法可能会略微牺牲性能。

```python
def contract_k_s8(kmat, gto_params, dm, shell_idx):
    '''i>=j, k>=l, ij >= kl'''
    i, j, k, l = shell_idx
    if i < j or k < l or i < k:
        return
```

## 570 第13章 平均场方法

```python
if i == k:
    return contract_k_s4(kmat, gto_params, dm, shell_idx)

i0, i1, j0, j1, k0, k1, l0, l1 = dispatch(gto_params, shell_idx)
sub_eri = get_eri_sub_tensor(gto_params, shell_idx)
if i > j and k > l:
    kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    kmat[j0:j1,l0:l1] += einsum('ijkl,ik->jl', sub_eri, dm[i0:i1,k0:k1])
    kmat[i0:i1,k0:k1] += einsum('ijkl,jl->ik', sub_eri, dm[j0:j1,l0:l1])
    kmat[j0:j1,k0:k1] += einsum('ijkl,il->jk', sub_eri, dm[i0:i1,l0:l1])
    kmat[l0:l1,i0:i1] += einsum('ijkl,kj->li', sub_eri, dm[k0:k1,j0:j1])
    kmat[l0:l1,j0:j1] += einsum('ijkl,ki->lj', sub_eri, dm[k0:k1,i0:i1])
    kmat[k0:k1,i0:i1] += einsum('ijkl,lj->ki', sub_eri, dm[l0:l1,j0:j1])
    kmat[k0:k1,j0:j1] += einsum('ijkl,li->kj', sub_eri, dm[l0:l1,i0:i1])
elif i > j: # k == l
    kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    kmat[j0:j1,l0:l1] += einsum('ijkl,ik->jl', sub_eri, dm[i0:i1,k0:k1])
    kmat[l0:l1,i0:i1] += einsum('ijkl,kj->li', sub_eri, dm[k0:k1,j0:j1])
    kmat[l0:l1,j0:j1] += einsum('ijkl,ki->lj', sub_eri, dm[k0:k1,i0:i1])
elif k > l: # i == j
    kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    kmat[i0:i1,k0:k1] += einsum('ijkl,jl->ik', sub_eri, dm[j0:j1,l0:l1])
    kmat[l0:l1,i0:i1] += einsum('ijkl,kj->li', sub_eri, dm[k0:k1,j0:j1])
    kmat[k0:k1,i0:i1] += einsum('ijkl,lj->ki', sub_eri, dm[l0:l1,j0:j1])
else: # i == j and k == l
    kmat[i0:i1,l0:l1] += einsum('ijkl,jk->il', sub_eri, dm[j0:j1,k0:k1])
    kmat[l0:l1,i0:i1] += einsum('ijkl,kj->li', sub_eri, dm[k0:k1,j0:j1])
return
```

在对利用对称性编码的 J/K 构建器进行基准测试时，我们观察到它的运行速度比简单的 `einsum` 实现要慢。后者会生成完整的 ERI 张量，然后对整个张量应用 `einsum` 缩并。简单的性能分析表明，`contract_k_s8` 中 80% 的计算时间都花在了 `einsum` 函数上。这种开销源于对 `einsum` 函数的频繁调用。对于 $N$ 个 GTO 壳层，`einsum` 会被调用 $N^4$ 次。为了减少 `einsum` 的开销，可以考虑两种策略：

-   *即时编译。*
    通过将 `einsum` 缩并代码展开为嵌套的 for 循环，可以使用 Numba JIT 来编译 for 循环代码。编译后的代码将具有更小的函数调用开销。
    此外，我们可以在同一个循环中融合不同的缩并模式。这允许 `sub_eri` 张量的每个元素只被访问一次但被多次使用，从而最大限度地减少了在单独的 `einsum` 函数中重复访问 `sub_eri` 张量的开销。

-   *将 GTO 壳层合并为块。*
    另一种方法是将几个 GTO 壳层合并成一个块，并利用该块作为 `build_k` 驱动程序中循环的基本单元。这种 GTO 合并方法扩大了 `einsum` 操作中涉及对象的维度，并减少了 `einsum` 调用的次数。随着基本单元尺寸的增大，每个块中需要计算的积分会稍微多一些。这种处理会导致积分计算的总计算成本适度增加。然而，与没有块的版本相比，GTO 合并算法对缓存更友好。这一优势可以抵消积分计算增加的成本。当系统包含超过 1000 个轨道时，密度矩阵和生成的 **J**、**K** 矩阵可能无法完全放入 CPU 缓存中。通过采用合并算法，这些矩阵的单个子块在缩并代码中会被频繁访问，从而增加了缓存命中的可能性。
    GTO 合并算法的另一个优点是它可以很容易地适应分布式计算。通过将 J/K 构建问题分解为具有适当块大小的子系统，可以通过将这些子系统分配到不同的计算节点来实现并行化。这种分布式计算可以使用第 10 章中开发的 MPI 执行器或第 7 章中介绍的作业启动工具来管理。

当前 `build_k` 函数的实现可以很容易地适应 GTO 合并算法，只需进行最小的修改。它只需要在给定的块内处理更多的 GTO 壳层，从而构建更大尺寸的 `sub_eri` 张量。其余的缩并代码无需修改。

在表 13.1 中，我们使用苯分子作为测试案例评估了各种 J/K 构建器的效率。通过将四个 GTO 壳层合并为一个块，GTO 块版本将 `einsum` 调用次数减少到原始次数的 $1/4^4 = 1/256$。因此，`einsum` 部分的计算成本降低了 90% 以上。GTO 合并算法的整体性能比简单的 J/K 缩并代码快五倍。随着系统规模的增大，加速比可能高达八倍。然而，由于存在破坏 8 倍对称性的边界情况，实现理想的八倍加速是不可行的。

## 13.2 库仑矩阵和交换矩阵

表 13.1 J/K 构建器性能。

| 实现方式 | CPU 时间（秒） |
| :--- | :--- |
| 简单缩并（无对称性） | 24.3 |
| 基于 GTO 壳层的 8 倍对称性 | 30.2 |
| 基于块的 8 倍对称性 | 4.87 |

#### 13.2.1 库仑矩阵和交换矩阵的积分筛选

你可能已经注意到，ERI 的值变化很大。在中等大小的分子中，大多数 ERI 的值都非常接近于零，它们对 J/K 矩阵的贡献可以忽略不计。同样，如果密度矩阵元素的值非常小，也可以省略相关 ERI 和张量缩并的计算。根据 ERI 和密度矩阵元素的大小，我们可以引入一个筛选过程，以排除那些对最终结果贡献不显著的计算。

为了估计 ERI 的值，我们可以使用 Schwarz 不等式来找到 ERI 的上界：

$(ij|kl) \leq \sqrt{(ij|ij)}\sqrt{(kl|kl)}$。 (13.13)

$\sqrt{(ij|ij)}$ 使用以下函数计算：

```python
def schwarz_halfcond(gtos):
    '''sqrt((ij|ij)) for all GTOs'''
    gto_params = pack_gto_attrs(gtos)
    nao = num_functions(gtos)
    v = np.zeros((nao, nao))
    for params_i, params_j in itertools.product(gto_params, gto_params):
        i0, i1, li, Ra, exps_i, norm_ci = params_i
        j0, j1, lj, Rb, exps_j, norm_cj = params_j
        out = np.zeros((i1-i0, j1-j0, i1-i0, j1-j0))
        contracted_ERI(li, lj, li, lj, exps_i, exps_j, exps_i, exps_j,
                      norm_ci, norm_cj, norm_ci, norm_cj,
                      Ra, Rb, Ra, Rb, out, 0, 0, 0, 0)
        v[i0:i1,j0:j1] = einsum('ijij->ij', out) ** .5
    return v
```

为了给 `contract_k` 函数添加积分筛选功能，我们可以应用以下 `screen_k` 装饰器。这个筛选函数考虑了 ERI 张量内的 8 倍置换对称性以及平均场密度矩阵的厄米对称性。

```python
def screen_k(contract_k, gtos, dm, threshold=1e-12):
    sc_half = schwarz_halfcond(gtos)
    offsets = gto_offsets(gtos)
    ngtos = len(gtos)
    sc = np.zeros((ngtos, ngtos))
    dc = np.zeros((ngtos, ngtos))
    for i, (i0, i1) in enumerate(itertools.pairwise(offsets)):
        for j, (j0, j1) in enumerate(itertools.pairwise(offsets)):
            sc[i,j] = sc_half[i0:i1,j0:j1].max()
            dc[i,j] = dm[i0:i1,j0:j1].max()

    def screen_contract_k(kmat, gto_params, dm, shell_idx):
        i, j, k, l = shell_idx
        dm_max = max(dc[j,k], dc[i,k], dc[j,l], dc[i,l])
        if threshold > sc[i,j]*sc[k,l] * dm_max:
            return
        return contract_k(kmat, gto_params, dm, shell_idx)
    return screen_contract_k

def build_k_8fold(gtos, dm):
    contract_k = screen_k(contract_k_s8, gtos, dm)
    nao = num_functions(gtos)
    kmat = np.zeros((nao, nao))
    gto_params = pack_gto_attrs(gtos)
    ngtos = len(gtos)
    for i in range(ngtos):
        for j in range(i+1):
            for k in range(i+1):
                for l in range(k+1):
                    contract_k(kmat, gto_params, dm, (i,j,k,l))
    return kmat
```

为了在单个壳层四元组级别上对 ERI 进行更精细的筛选，可以为 `contracted_ERI` 或 `primitive_ERI` 函数开发类似的装饰器。我们将不深入探讨这些装饰器的具体代码细节，因为它们的实现应该是直接的。

J/K 矩阵是密度矩阵的线性函数。这一特性使我们能够在 SCF 迭代过程中增量构建 J/K 矩阵。通过利用前一次迭代的 J/K 矩阵以及密度矩阵相对于前一次迭代的变化，我们可以计算当前步骤的 J/K 矩阵。

```python
kmat = build_k(gtos, dm-dm_prev) + kmat_prev
```

随着 SCF 迭代的进行，密度矩阵的变化会减小。通过采用前面提到的积分筛选技术，随着 SCF 接近收敛，可以省略更多的积分计算。请注意，如果增量构建 J/K 矩阵，误差可能会累积。积分筛选阈值应适当收紧。

#### 13.2.2 J-engine

在 McMurchie-Davidson ERI 算法（第 12 章第 12.1.3.2 节）中，特定 GTO 壳层四元组的单个 ERI 块 `sub_eri` 是通过中间 $R$ 和 $E$ 张量的张量缩并构建的：

```python
sub_eri = einsum('ijp,pq,qkl->ijkl', E, R, E)
```

在此，我们暂时忽略基组收缩的问题。在计算其对 J 矩阵的贡献时，我们可以得到以下的收缩操作：

```
jmat[k0:k1,l0:l1] = einsum(
    'ji,ijp,pq,qkl->kl', dm[j0:j1,i0:i1], E, R, E, optimize=True)
```

优化收缩顺序可以减少积分计算所需的计算量。可以先执行密度矩阵与其中一个 *E* 张量之间的收缩。随后，再进行与 *R* 张量和另一个 *E* 张量的收缩。我们可以将此过程应用于每个 ERI 块，并实现计算 J 矩阵的函数如下：

```
from pychem_book.chap12.analytical_integrals.v5.coulomb_le_MD import (
    get_R_tensor, get_E_tensor)

def build_j(gtos, dm):
    nao = num_functions(gtos)
    jmat = np.zeros((nao, nao))
    gto_params = pack_gto_attrs(gtos)
    ngtos = len(gtos)

    @lru_cache(ngtos*ngtos)
    def contract_Et_dm(i, j):
        i0, i1, li, Ra, exps_i, norm_ci = gto_params[i]
        j0, j1, lj, Rb, exps_j, norm_cj = gto_params[j]
        dm_block = dm[j0:j1,i0:i1]
        Et_dm = []
        for ai, ci in zip(exps_i, norm_ci):
            for aj, cj in zip(exps_j, norm_cj):
                Et = get_E_tensor(li, lj, ai, aj, Ra, Rb)
                Et_dm.append(ci * cj * einsum('ijt,ji->t', Et, dm_block))
        return Et_dm

    for i in range(ngtos):
        for j in range(ngtos):
            Rt_dm = 0.
            for k in range(ngtos):
                for l in range(ngtos):
                    Et_dm = contract_Et_dm(k, l)                    # (1)
                    Rt_dm += contract_dm_R(                        # (2)
                        gto_params, (i,j,k,l), Et_dm)

            i0, i1, li, Ra, exps_i, norm_ci = gto_params[i]
            j0, j1, lj, Rb, exps_j, norm_cj = gto_params[j]
            ij = 0
            jblock = 0.
            for ai, ci in zip(exps_i, norm_ci):
                for aj, cj in zip(exps_j, norm_cj):
                    Et = get_E_tensor(li, lj, ai, aj, Ra, Rb)
                    R_cicj = ci * cj * Rt_dm[ij]
                    jblock += einsum('ijt,t->ij', Et, R_cicj)  # (3)
                    ij += 1
            jmat[i0:i1,j0:j1] = jblock
    return jmat
```

密度矩阵与 $E$ 张量收缩产生的中间结果可以预先计算并缓存，如第 (1) 行所示。在第 (2) 行，`contract_dm_R` 函数应用了中间结果与 $R$ 张量之间的收缩。最后，我们在第 (3) 行使用另一个 $E$ 张量将 $R$-中间结果转换为 $J$ 矩阵。为简单起见，本演示中未利用 8 重置换对称性。可以通过遵循前面章节描述的类似方法来启用 8 重对称性。

MD 算法中的 $R$ 张量仅为原始 GTO 构建。通过修改第 12 章的 MD 积分程序，我们可以将 $R$ 张量程序嵌入到收缩代码中，并推导出函数 `contract_dm_R` 如下：

```
def contract_dm_R(gto_params, shell_idx, Et_dm):
    i, j, k, l = shell_idx
    i0, i1, li, Ra, exps_i, norm_ci = gto_params[i]
    j0, j1, lj, Rb, exps_j, norm_cj = gto_params[j]
    k0, k1, lk, Rc, exps_k, norm_ck = gto_params[k]
    l0, l1, ll, Rd, exps_l, norm_cl = gto_params[l]
    out = []
    for ai in exps_i:
        for aj in exps_j:
            Rt_dm = 0.
            kl = 0
            for ak in exps_k:
                for al in exps_l:
                    Rt = primitive_R_tensor(li, lj, lk, ll, ai, aj, ak, al,
                                           Ra, Rb, Rc, Rd)
                    Rt_dm += einsum('pq,q->p', Rt, Et_dm[kl])
                    kl += 1
            out.append(Rt_dm)
    return np.array(out)

def primitive_R_tensor(li, lj, lk, ll, ai, aj, ak, al, Ra, Rb, Rc, Rd):
    lij = li + lj
    aij = ai + aj
    Rp = (ai * Ra + aj * Rb) / aij
    lkl = lk + ll
    akl = ak + al
    Rq = (ak * Rc + al * Rd) / akl
    Rpq = Rp - Rq
    theta = aij * akl / (aij + akl)
    Rt = get_R_tensor(lij + lkl, theta, Rpq)
    nf_ij = (lij+1)*(lij+2)*(lij+3)//6
    nf_kl = (lkl+1)*(lkl+2)*(lkl+3)//6
    Rt2 = np.empty((nf_ij, nf_kl))
    for ij, (e, f, g) in enumerate(reduced_cart_iter(lij)):
        phase = (-1)**(e+f+g)
        for kl, (t, u, v) in enumerate(reduced_cart_iter(lkl)):
            Rt2[ij,kl] = phase * Rt[t+e,u+f,v+g]
    Rt2 *= 2*np.pi**2.5/(aij*akl*(aij+akl)**.5)
    return Rt2

@lru_cache(20)
def reduced_cart_iter(n):
    '''Nested loops for Cartesian components, subject to x+y+z <= n'''
    return [(x, y, z) for x in range(n+1)
            for y in range(n+1-x) for z in range(n+1-x-y)]
```

与先构建四索引积分张量然后应用 `einsum` 收缩的方法相比，上述三步收缩策略可以减少浮点运算次数和中间结果的内存占用，从而提高 J 矩阵构建的性能。这种用于计算 J 矩阵的优化技术被称为 J-engine 算法 [12]。

### 13.3 交换相关泛函的积分

KS-DFT 方法需要在 `get_veff` 函数中计算交换相关 (XC) 势 $V_{\mathrm{xc}}$。这涉及两个计算任务：计算 XC 泛函 $\epsilon_{\mathrm{xc}}$ 的导数，以及执行数值积分以获得 XC 矩阵 $\mathbf{V}_{\mathrm{xc}}$。

在某些文献中，XC 泛函被定义为每个粒子的 XC 能量，$e_{\mathrm{xc}}[\rho]$，从而得到以下 XC 能量的积分：

$$E_{\mathrm{xc}}[\rho] = \int e_{\mathrm{xc}}[\rho]\rho(r)d^3\mathbf{r}. \qquad (13.14)$$

然而，为简单起见，在本节中，我们将 XC 泛函 $\epsilon_{\mathrm{xc}}[\rho]$ 定义为 $E_{\mathrm{xc}}$ 的被积函数：

$$E_{\mathrm{xc}}[\rho] = \int \epsilon_{\mathrm{xc}}[\rho]d^3\mathbf{r}, \qquad (13.15)$$

其中

$\epsilon_{\mathrm{xc}} = e_{\mathrm{xc}} \rho$. (13.16)

这种约定被流行的 XC 泛函库如 LibXC [13] 和 XCFun [14] 所采用。该积分中的电子密度使用密度矩阵（记为 $\gamma$）和 AO 函数 $\chi(\mathbf{r})$ 计算。例如，自旋向上电子的密度可以表示为

$\rho_{\uparrow} = \sum_{\mu\nu} \gamma_{\nu\mu}^{\uparrow} \chi_{\mu}(\mathbf{r}) \chi_{\nu}^{*}(\mathbf{r})$. (13.17)

对于局域密度近似 (LDA) 泛函 $\epsilon_{\mathrm{xc}}[\rho_{\uparrow}, \rho_{\downarrow}]$，自旋向上轨道的 XC 矩阵可以表示为

$(V_{\mathrm{xc}}^{\uparrow})_{\mu\nu} = \frac{\partial E_{\mathrm{xc}}}{\partial \gamma_{\nu\mu}^{\uparrow}} = \int \chi_{\mu} \chi_{\nu} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow}} d^3\mathbf{r}$. (13.18)

通过使用一组合适的积分网格点 $\mathbf{r}_n$ 和权重 $\omega_n$，我们可以数值计算 LDA 矩阵元。

$(V_{\mathrm{xc}}^{\uparrow})_{\mu\nu} = \sum_n \omega_n \chi_{\mu}(\mathbf{r}_n) \chi_{\nu}(\mathbf{r}_n) \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow}}$. (13.19)

对于广义梯度近似 (GGA) 泛函 $\epsilon_{\mathrm{xc}}[\rho, \sigma]$，它还额外依赖于收缩的密度梯度

$\sigma_{\uparrow\uparrow} = \nabla \rho_{\uparrow} \cdot \nabla \rho_{\uparrow}, \quad \sigma_{\uparrow\downarrow} = \nabla \rho_{\uparrow} \cdot \nabla \rho_{\downarrow}, \quad \sigma_{\downarrow\downarrow} = \nabla \rho_{\downarrow} \cdot \nabla \rho_{\downarrow}$. (13.20)

自旋向上轨道的 XC 矩阵元可以计算为

$(V_{\mathrm{xc}}^{\uparrow})_{\mu\nu} = \int \chi_{\mu} \chi_{\nu} \left( \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow}} + \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\uparrow}} \frac{\partial \sigma_{\uparrow\uparrow}}{\partial \gamma_{\nu\mu}^{\uparrow}} + \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\downarrow}} \frac{\partial \sigma_{\uparrow\downarrow}}{\partial \gamma_{\nu\mu}^{\uparrow}} \right) d^3\mathbf{r}$
$= \int \chi_{\mu} \chi_{\nu} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow}} + \nabla(\chi_{\mu} \chi_{\nu}) \cdot \left( 2 \nabla \rho_{\uparrow} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\uparrow}} + \nabla \rho_{\downarrow} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\downarrow}} \right) d^3\mathbf{r}$. (13.21)

该积分可以转化为数值积分程序：

$(V_{\mathrm{xc}}^{\uparrow})_{\mu\nu} = \sum_n \omega_n (\chi_{\mu}(\mathbf{r}_n) \chi_{\nu}(\mathbf{r}_n) v_{\rho_{\uparrow}} + \nabla(\chi_{\mu}(\mathbf{r}_n) \chi_{\nu}(\mathbf{r}_n)) \cdot v_{\nabla \rho_{\uparrow}})$, (13.22)

其中

$v_{\nabla \rho_{\uparrow}} = 2 \nabla \rho_{\uparrow} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\uparrow}} + \nabla \rho_{\downarrow} \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow\downarrow}}$. (13.23)

对于meta-GGA泛函 $\epsilon_{\mathrm{xc}}[\rho, \sigma, \tau]$，动能密度 $\tau$ 定义为

$$\tau = \frac{1}{2} \sum_{\mu \nu} \nabla \chi_{\mu} \cdot \nabla \chi_{\nu} \gamma_{\nu \mu}^{\uparrow}. \quad (13.24)$$

我们可以对XC矩阵进行数值积分：

$$(V_{\mathrm{xc}}^{\uparrow})_{\mu \nu} = \sum_{n} \omega_{n}\left(\chi_{\mu}\left(\mathbf{r}_{n}\right) \chi_{\nu}\left(\mathbf{r}_{n}\right) \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow}} + \nabla\left(\chi_{\mu}\left(\mathbf{r}_{n}\right) \chi_{\nu}\left(\mathbf{r}_{n}\right)\right) \cdot v_{\nabla \rho_{\uparrow}} + \frac{1}{2} \nabla \chi_{\mu}\left(\mathbf{r}_{n}\right) \cdot \nabla \chi_{\nu}\left(\mathbf{r}_{n}\right) \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \tau_{\uparrow}}\right). \quad (13.25)$$

一些基于平均场的应用，如稳定性分析和含时密度泛函理论，可能需要XC泛函的高阶导数。计算这些高阶XC导数的积分更为复杂。让我们以GGA泛函的二阶导数为例。$f_{\mathrm{xc}}^{\uparrow \uparrow}$ 分量的积分由下式给出：

$$\left(f_{\mathrm{xc}}^{\uparrow \uparrow}\right)_{\mu \nu, \kappa \lambda} = \frac{\partial\left(V_{\mathrm{xc}}\right)_{\mu \nu}}{\partial \gamma_{\kappa \lambda}^{\uparrow}} = \int q d^{3} \mathbf{r}, \quad (13.26)$$

其中被积函数 $q$ 表示为：

$$q = \chi_{\mu} \chi_{\nu} \chi_{\kappa} \chi_{\lambda} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow} \partial \rho_{\uparrow}} + \chi_{\mu} \chi_{\nu} \nabla\left(\chi_{\kappa} \chi_{\lambda}\right) \cdot\left(2 \nabla \rho_{\uparrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow} \partial \sigma_{\uparrow \uparrow}} + \nabla \rho_{\downarrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow} \partial \sigma_{\uparrow \downarrow}}\right) + \chi_{\kappa} \chi_{\lambda} \nabla\left(\chi_{\mu} \chi_{\nu}\right) \cdot\left(2 \nabla \rho_{\uparrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow} \partial \sigma_{\uparrow \uparrow}} + \nabla \rho_{\downarrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \rho_{\uparrow} \partial \sigma_{\uparrow \downarrow}}\right) + 2 \nabla\left(\chi_{\mu} \chi_{\nu}\right) \cdot\left(2 \nabla \rho_{\uparrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow \uparrow} \partial \sigma_{\uparrow \uparrow}} + \nabla \rho_{\downarrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow \uparrow} \partial \sigma_{\uparrow \downarrow}}\right) \nabla\left(\chi_{\kappa} \chi_{\lambda}\right) \cdot \nabla \rho_{\uparrow} + \nabla\left(\chi_{\mu} \chi_{\nu}\right) \cdot\left(2 \nabla \rho_{\uparrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow \uparrow} \partial \sigma_{\uparrow \downarrow}} + \nabla \rho_{\downarrow} \frac{\partial^{2} \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow \downarrow} \partial \sigma_{\uparrow \downarrow}}\right) \nabla\left(\chi_{\kappa} \chi_{\lambda}\right) \cdot \nabla \rho_{\downarrow} + 2 \nabla\left(\chi_{\mu} \chi_{\nu}\right) \cdot \nabla\left(\chi_{\kappa} \chi_{\lambda}\right) \frac{\partial \epsilon_{\mathrm{xc}}}{\partial \sigma_{\uparrow \uparrow}}. \quad (13.27)$$

如果使用此公式计算积分，需要生成各种中间量。这会显著增加数值积分程序的复杂性，使其更容易出错。实际上，通过将此公式转换为张量缩并过程，可以简化XC泛函的数值积分。

## 13.3 交换关联泛函的积分

让我们将密度变量（$\rho$、$\nabla\rho$ 和 $\tau$）视为一般变量 $x$

$x = (\rho_\uparrow, \nabla_x\rho_\uparrow, \nabla_y\rho_\uparrow, \dots, \tau_\uparrow, \rho_\downarrow, \dots)$。

$\epsilon_{xc}$ 对这些变量的偏导数可以写成一个 $n$ 维张量 $v$

$v^i = \frac{\partial \epsilon_{xc}}{\partial x^i}$, (13.28)

$v^{ij} = \frac{\partial^2 \epsilon_{xc}}{\partial x^i \partial x^j}$。 (13.29)

通过使用这些导数张量，XC矩阵的计算可以简化为张量缩并：

$(V_{xc}^\uparrow)_{\mu\nu} = \sum_n \sum_{s \text{ has } \uparrow} \omega_n x_{\mu\nu}^s[\mathbf{r}_n] v^s[\mathbf{r}_n]$。 (13.30)

这里，对 $s$ 的求和仅限于与 $\uparrow$ 自旋相关的变量。类似地，$f_{xc}$ 积分可以通过张量缩并计算

$(f_{xc}^{\uparrow\uparrow})_{\mu\nu, \kappa\lambda} = \sum_n \sum_{s \text{ has } \uparrow} \sum_{t \text{ has } \uparrow} \omega_n x_{\mu\nu}^s[\mathbf{r}_n] v^{st}[\mathbf{r}_n] x_{\kappa\lambda}^t[\mathbf{r}_n]$。 (13.31)

使用成熟的积分网格，如Becke网格 [15] 或均匀网格，我们可以使用XC导数张量和 `einsum` 缩并函数来计算XC矩阵：

```python
def get_vxc(gtos, dm, xc_code, grids, weights):
    ao = eval_gtos(gtos, grids)                          # (1)
    nao, ngrids = ao.shape[1:]
    rho_ij = np.zeros((5, nao, nao, ngrids))
    xctype = xc_family(xc_code)                          # (2)
    xc_tensor = xc_deriv_tensor1(density, xc_code)       # (3)
    match xctype:
        case 'LDA':
            rho_ij[0] = einsum('xig,xjg->ijg', ao[:1], ao[:1])
        case 'GGA':
            rho_ij[0:4] = einsum('xig,jg->xijg', ao[:4], ao[0])
            rho_ij[1:4] += einsum('ig,xjg->xijg', ao[0], ao[1:4])
        case 'MGGA':
            rho_ij[0:4] = einsum('xig,jg->xijg', ao[:4], ao[0])
            rho_ij[1:4] += einsum('ig,xjg->xijg', ao[0], ao[1:4])
            rho_ij[4] = einsum('xig,xjg->ijg', ao[1:4], ao[1:4]) * .5
    density = einsum('xijg,sji->sxg', rho_ij, dm)
    vxc = einsum('g,xijg,axg->aij', weights, rho_ij, xc_tensor)
    return vxc
```

# 580 第13章 平均场方法

第 (1) 行中的 `ao` 张量存储了GTO函数及其导数在网格上的值。第 (2) 行中的 `xc_code` 是XC泛函的缩写，例如 'PBE' 或 'B3LYP'。XC导数张量由第 (3) 行中的 `xc_deriv_tensor1` 函数生成，我们稍后将讨论它。

`ao` 张量在第一维有四个条目，对应于GTO值及其一阶导数的 $x$、$y$ 和 $z$ 分量。鉴于GTO函数的简单形式，计算 `ao` 张量是直接的。例如，笛卡尔GTO的导数可以如下计算：

$\nabla_x G_{ijk}(\mathbf{r}, \alpha, \mathbf{R}_A) = 2\alpha G_i(x)G_j(y)G_k(z) + iG_{i-1}(x)G_j(y)G_k(z)$。 (13.32)

以下是计算GTO值直到其一阶导数的实现，这对于计算XC矩阵已经足够。

```python
def eval_gto(gto, grids):
    l = gto.angular_momentum
    dx, dy, dz = (grids - gto.coordinates).T
    r2 = dx * dx + dy * dy + dz * dz
    ao = np.zeros((4, n_cart(l), ngrids))

    for e, c in zip(gto.exponents, gto.coefficients):
        fac = c * np.exp(-e * r2)
        gtox = dx**np.arange(0, l+2)[:,np.newaxis]
        gtoy = dy**np.arange(0, l+2)[:,np.newaxis]
        gtoz = dz**np.arange(0, l+2)[:,np.newaxis]
        for n, (lx, ly, lz) in enumerate(iter_cart_xyz(l)):
            ao[0,n] += fac * gtox[lx] * gtoy[ly] * gtoz[lz]

            ao[1,n] -= 2 * e * fac * gtox[lx+1] * gtoy[ly] * gtoz[lz]
            if lx > 0:
                ao[1,n] += fac * lx * gtox[lx-1] * gtoy[ly] * gtoz[lz]
            ao[2,n] -= 2 * e * fac * gtox[lx] * gtoy[ly+1] * gtoz[lz]
            if ly > 0:
                ao[2,n] += fac * ly * gtox[lx] * gtoy[ly-1] * gtoz[lz]
            ao[3,n] -= 2 * e * fac * gtox[lx] * gtoy[ly] * gtoz[lz+1]
            if lz > 0:
                ao[3,n] += fac * lz * gtox[lx] * gtoy[ly] * gtoz[lz-1]
    return ao

def eval_gtos(gtos, grids):
    return np.concatenate([eval_gto(gto, grids) for gto in gtos], axis=1)
```

在上述张量缩并方案中，主要挑战是计算XC导数张量 $v^s$ 和 $v^{sT}$。通常，XC库如LibXC 或 XCFun 仅提供关于 $\rho$、$\sigma$ 和 $\tau$ 的偏导数，例如

$$\frac{\partial^2 \epsilon_{\text{xc}}}{\partial \rho_\uparrow \partial \sigma_{\uparrow\downarrow}}, \quad \frac{\partial^2 \epsilon_{\text{xc}}}{\partial \sigma_{\uparrow\uparrow} \partial \sigma_{\uparrow\downarrow}}.$$

此外，由于偏导数的对称性

$$\frac{\partial^2 \epsilon_{\text{xc}}}{\partial x \partial y} = \frac{\partial^2 \epsilon_{\text{xc}}}{\partial y \partial x},$$

以及 $\sigma_{\uparrow\downarrow}$ 与 $\sigma_{\downarrow\uparrow}$ 之间的对称性

$$\frac{\partial \epsilon_{\text{xc}}}{\partial \sigma_{\uparrow\downarrow}} = \frac{\partial \epsilon_{\text{xc}}}{\partial \sigma_{\downarrow\uparrow}},$$

这些库会省略某些导数。为了构建公式 (13.28) 和 (13.29) 中的 XC 导数张量 $v$，我们需要恢复被省略的导数。这涉及两种类型的转换：

- I 型转换恢复二阶偏导数的对称性

$$\left( \frac{\partial^2 \epsilon}{\partial x \partial x}, \frac{\partial^2 \epsilon}{\partial x \partial y}, \frac{\partial^2 \epsilon}{\partial y \partial y} \right) \rightarrow \begin{pmatrix} \frac{\partial^2 \epsilon}{\partial x \partial x} & \frac{\partial^2 \epsilon}{\partial x \partial y} \\ \frac{\partial^2 \epsilon}{\partial x \partial y} & \frac{\partial^2 \epsilon}{\partial y \partial y} \end{pmatrix}. \quad (13.33)$$

```python
def conversion_1(v, axis=0):
    """[u_u, u_d, d_d] -> [[u_u, u_d], [d_u, d_d]]"""
    assert v.shape[axis] == 3
    return v[(slice(None),) * axis + (([0,1],[1,2]),)]
```

- II 型转换处理 $\sigma$ 的不同自旋分量

$$\left( \frac{\partial \epsilon}{\partial \sigma_{\uparrow\uparrow}}, \frac{\partial \epsilon}{\partial \sigma_{\uparrow\downarrow}}, \frac{\partial \epsilon}{\partial \sigma_{\downarrow\downarrow}} \right) \rightarrow \begin{pmatrix} 2\frac{\partial \epsilon}{\partial \sigma_{\uparrow\uparrow}} & \frac{\partial \epsilon}{\partial \sigma_{\uparrow\downarrow}} \\ \frac{\partial \epsilon}{\partial \sigma_{\uparrow\downarrow}} & 2\frac{\partial \epsilon}{\partial \sigma_{\downarrow\downarrow}} \end{pmatrix}. \quad (13.34)$$

```python
def conversion_2(v, axis=0):
    """[uu, ud, dd] -> [[uu*2, ud], [du, dd*2]]"""
    assert v.shape[axis] == 3
    v = v[(slice(None),) * axis + (([0,1],[1,2]),)]
    v[(slice(None),)*axis + (0,0)] *= 2  # (1)
    v[(slice(None),)*axis + (1,1)] *= 2
    return v
```

在这两个转换函数中，NumPy 的花式索引 `[[0,1],[1,2]]` 被用于将一个 3 元素向量重新排列为一个 2 × 2 数组。被转换的索引并不总是前导索引。为了适应这种情况，我们对缺失的索引使用 `slice(None)` 表示法。例如，第 (1) 行中复杂的索引代码 `v[(slice(None),)*axis + (0,0)]` 在 `axis=2` 时等同于数组索引 `v[:,:,0,0]`。

如果我们考虑密度变量 $\rho$、$\nabla\rho$ 和 $\tau$ 的自旋索引，LDA 泛函有 2 个独立变量，GGA 有 2 × 4 个变量，而 meta-GGA 有 2 × 5 个变量。这些变量决定了一阶和二阶 XC 导数张量的形状。对于 LDA，形状分别为 (2, 1) 和 (2, 1, 2, 1)。对于 GGA，形状分别为 (2, 4) 和 (2, 4, 2, 4)。对于 meta-GGA，形状分别为 (2, 5) 和 (2, 5, 2, 5)。

在程序中构建 XC 导数张量时，我们可以利用 I 型转换来恢复 $\rho$ 和 $\tau$ 导数的对称性。对于 $\nabla\rho$ 的导数，则需要 II 型转换将 $\sigma$ 的导数转换为对称形式。下面，我们展示一阶和二阶 XC 导数张量的代码。

```python
def xc_deriv_tensor1(density, xc_code):
    raw_xc = eval_xc(xc_code, density, spin=1, deriv=1)  # (1)
    xctype = xc_family(xc_code)
    ngrids = density.shape[-1]
    if xctype == 'LDA':
        vp = raw_xc['vrho'].reshape(2, 1, ngrids)
    else:
        if xctype == 'GGA':
            vp = np.empty((2, 4, ngrids))
        else:
            vp = np.empty((2, 5, ngrids))
        vp[:,0] = raw_xc['vrho']
        vp[:,1:4] = einsum('abg,bxg->axg',
                           conversion_2(raw_xc['vsigma']), density[:,1:4])
        if xctype == 'MGGA':
            vp[:,4] = raw_xc['vtau']
    return vp

def xc_deriv_tensor2(density, xc_code):
    raw_xc = eval_xc(xc_code, density, spin=1, deriv=2)
    xctype = xc_family(xc_code)
    ngrids = density.shape[-1]
    if xctype == 'LDA':
        vp = conversion_1(raw_xc['v2rho2']).reshape(2,1,2,1, ngrids)
    elif xctype == 'GGA':
        vp = np.empty((2, 4, 2, 4, ngrids))
        vp[:,:,0] = conversion_1(raw_xc['v2rho2'])
        # 首先转换为
        #[[uu_uu, ud_ud, ud_dd],
        # [ud_uu, ud_ud, ud_dd],
        # [dd_uu, dd_ud, dd_dd]]
        qgg = raw_xc['v2sigma2'][[[0, 1, 2],
                                  [1, 3, 4],
                                  [2, 4, 5]]]

        # 扩展为
        #[[[uu_uu*2, ud_ud], [ud_ud, ud_dd*2]],
        # [[ud_uu*2, ud_ud], [ud_ud, ud_dd*2]],
        # [[dd_uu*2, dd_ud], [dd_ud, dd_dd*2]]]
        qgg = conversion_2(qgg, axis=1)
        # 扩展为
        #[[[[uu_uu*2*2, ud_ud*2], [ud_ud*2, dd_dd*2*2]],
        #  [[ud_uu*2 , ud_ud  ], [ud_ud  , dd_dd*2  ]]],
        #  [[ud_uu*2 , ud_ud  ], [ud_ud  , dd_dd*2  ]]],
        #  [[dd_uu*2*2, dd_ud*2], [dd_ud*2, dd_dd*2*2]]]]
        qgg = conversion_2(qgg, axis=0)
        vp[:,:1:4,:1:4] = einsum('abcdg,bxg,dyg->axcyg',
                                qgg, density[:,:1:4], density[:,:1:4])
        qg = conversion_2(raw_xc['vsigma'])
        for i in range(1, 4):
            vp[:,i,:i] += qg
        qrg = conversion_2(raw_xc['v2rhosigma'].reshape(2,3,ngrids), 1)
        qrg = einsum('rabg,bxg->raxg', qrg, density[:,:1:4])
        vp[:,:0,:1:4] = qrg
        vp[:,:1:4,:0] = qrg.transpose(1,2,0,3)
    elif xctype == 'MGGA':
        ...
    return vp
```

第 (1) 行中的辅助函数 `eval_xc` 用于评估 LibXC 库中的 XC 泛函。为简单起见，我们利用 PySCF 包提供的接口来访问 LibXC 的功能。

```python
def eval_xc(density, xc_code, order=0):
    '''返回来自 XC 库的原始导数

    exc: 能量
    vrho: 关于密度的一阶偏导数
    vsigma: 关于 sigma 的一阶偏导数
    vtau: 关于动能密度的一阶偏导数
    v2rho2, v2rhosigma, v2sigma2, v2rhotau, v2sigmatau, v2tau2:
        二阶偏导数
    '''
    # 使用 pyscf libxc 模块来模拟 LibXC 的功能
    from pyscf.dft import libxc
    assert density.ndim == 3
    exc, vxc, fxc, kxc = libxc.eval_xc(density, xc_code, deriv=order)
    xctype = xc_family(xc_code)

    results = {}
    results['exc'] = exc * density[0]
    if order > 0:
        results['vrho'] = vxc[0].T
        if 'GGA' in xctype:
            results['vsigma'] = vxc[1].T
        if 'MGGA' in xctype:
            results['vtau'] = vxc[3].T
    if order > 1:
        results['v2rho2'] = fxc[0].T
        if 'GGA' in xctype:
            results['v2rhosigma'] = fxc[1].T
            results['v2sigma2'] = fxc[2].T
        if 'MGGA' in xctype:
            results['v2rhotau'] = fxc[6].T
            results['v2sigmatau'] = fxc[9].T
            results['v2tau2'] = fxc[4].T
    if order > 2:
        raise NotImplementedError
    return results

def xc_family(xc_code):
    '''返回 XC 泛函的族（LDA, GGA, MGGA）。
    ...
    from pyscf.dft import libxc
    return libxc.xc_type(xc_code)
```

构建更高阶张量的方法类似，尽管更为复杂。遵循此方法，PySCF 包提供了一个通用的转换函数来构建任意阶的导数张量。对详细实现感兴趣的读者可以参考 PySCF 的源代码，我们在此讨论中将不作深入探讨。

### 13.4 DIIS

DIIS（直接迭代子空间反演）外推法最初由 Peter Pulay 开发，用于加速和稳定 Hartree-Fock 自洽场（SCF）计算的收敛。DIIS 外推法通常用于加速定点迭代。DIIS 的基本概念是使用在定点迭代过程中生成的一组试探向量来近似解。迭代。给定一组试验向量 $\mathbf{t}$ 及其相关的误差向量 $\mathbf{e}$，解向量通过试验向量的线性组合来近似，其系数为 $\mathbf{c}$：

$$x = \sum_i c_i \mathbf{t}_i. \tag{13.35}$$

系数通过最小化误差向量的线性组合来确定：

$$L = |\sum_i c_i \mathbf{e}_i|^2 + 2\lambda(\sum_i c_i - 1), \tag{13.36}$$

需满足约束条件 $\sum_i c_i = 1$。拉格朗日函数的平稳条件给出了系数的线性方程：

$$\begin{pmatrix} B_{11} & B_{12} & \cdots & B_{1n} & 1 \\ B_{21} & B_{22} & \cdots & B_{2n} & 1 \\ \vdots & \vdots & \ddots & \vdots & 1 \\ B_{n1} & B_{n2} & \cdots & B_{nn} & 1 \\ 1 & 1 & \cdots & 1 & 0 \end{pmatrix} \begin{pmatrix} c_1 \\ c_2 \\ \vdots \\ c_n \\ \lambda \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ \vdots \\ 0 \\ 1 \end{pmatrix}, \tag{13.37}$$

其中 $B_{ij} = \mathbf{e}_i \cdot \mathbf{e}_j$。

将这些方程转化为Python程序是直接的。给定误差向量和试验向量列表作为输入，下面的 `extrapolate` 函数生成一个解向量。

```python
def extrapolate(errvecs, tvecs):
    space = len(tvecs)
    B = np.zeros((space+1, space+1))
    B[:-1,:-1] = B[:-1,-1] = 1.
    g = np.zeros(space+1)
    g[-1] = 1
    for i, e1 in enumerate(errvecs):
        for j, e2 in enumerate(errvecs):
            if j < i:
                continue
            B[i,j] = B[j,i] = e1.dot(e2)

    c = scipy.linalg.solve(B, g, assume_a='sym')[:-1]
    sol = tvecs[0] * c[0]
    for v, x in zip(tvecs[1:], c[1:]):
        sol += v * x
    return sol
```

在定点迭代过程中，每次迭代的误差向量和试验向量都会被添加到DIIS程序中，以扩展误差向量和试验向量的空间。这些向量被传递给 `extrapolate` 函数以构建新的解，然后用于定点问题的后续迭代。我们如何在不同的函数调用之间记录这些状态呢？在Python中，有三种常见的策略可以实现这一点：

-   使用 `class`。DIIS状态存储为类的属性。可以执行类的特定方法来在SCF迭代程序中更新状态。
-   使用 `higher-order function`（高阶函数）。DIIS状态存储在高阶函数的局部变量中。这个高阶函数可以创建一个 `closure`（闭包），该闭包保留对高阶函数局部变量的访问。SCF迭代求解器可以调用该闭包来访问和更新这些状态。
-   使用 `coroutine`（协程）。DIIS状态保存在协程中。协程是一种特殊类型的函数，可以暂停和恢复。当协程被SCF迭代求解器恢复时，DIIS可以使用之前创建的状态继续外推过程。

在这里，我们将采用基于类的方法来开发DIIS程序。考虑到存在多种DIIS变体，这种选择便于扩展DIIS功能。

```python
from collections import deque
class DIIS:
    def __init__(self, max_space=8):
        self.errvecs = deque(maxlen=max_space)
        self.tvecs = deque(maxlen=max_space)

    def update(self, errvec, tvec):
        self.errvecs.append(_HashableVector(errvec.ravel()))
        self.tvecs.append(_HashableVector(tvec))
        return extrapolate(self.errvecs, self.tvecs)

class _HashableVector:
    def __init__(self, vec):
        self.data = vec

    @lru_cache
    def dot(self, other):
        assert self.data.ndim == other.data.ndim == 1
        return self.data.dot(other.data)

    def __mul__(self, val):
        return self.data * val
```

在量子化学应用中，通常没有必要保留所有的DIIS状态。DIIS程序可以丢弃较旧的状态，并使用最新的 $n$ 个试验向量来近似解。Python内置数据结构 `collections.deque` 在这种情况下是一个很好的选择，因为它提供了限制DIIS空间大小的功能。

你可能已经注意到，每次调用 `extrapolate` 函数时，B矩阵的元素（即两个误差向量的点积）都会被重新计算。如果我们每次只更新一个误差向量，B矩阵中的大多数元素都不会改变。为了避免冗余计算，我们可以缓存点积结果。然而，输入的NumPy数组对象是不可哈希的，这意味着 `dot` 函数无法使用 `lru_cache` 函数进行缓存。为了克服这个限制，我们创建了一个临时类 `_HashableVector` 来包装NumPy数组对象，因为Python允许对常规类的实例进行哈希。在添加新的误差向量和试验向量时，我们可以将它们包装在 `_HashableVector` 类下。请注意，较旧的状态可能会被 `lru_cache` 递归引用，这会破坏 `deque` 对象提供的DIIS空间大小控制。为避免对较旧状态的递归依赖，我们应在调用点积方法时将新创建的向量赋值给参数 `other`。

在 `extrapolate` 函数中，我们实现了显式的for循环来构建B矩阵并执行线性组合 $\sum_i c_i \mathbf{b}_i$。有人可能会问，为什么不使用 `einsum` 来计算这些量呢？原因是DIIS通常应用于涉及大型试验向量（例如第15章中的耦合簇振幅）、误差向量或两者兼有的问题。这些向量可以存储在磁盘上以减少内存占用。如果使用 `einsum`，则需要将所有向量加载到内存中，这可能会超出可用内存。通过使用显式for循环，我们只需要在任何给定时间在内存中保留最多两个向量。

在管理DIIS外推过程中的大型向量时，我们可能会遇到与存储和序列化相关的问题。由于内存容量有限，有必要将DIIS对象的状态（误差向量和试验向量）存储在磁盘上。此外，在某些情况下，我们需要从DIIS状态恢复崩溃的计算。这些场景都涉及DIIS对象的序列化和反序列化。在这里，Python内置的 `pickle` 模块并不理想。这是因为对对象进行pickle处理通常很慢，并且在序列化和反序列化过程中会消耗大量内存。

要存储DIIS状态，可用的选项包括HDF5存储和NumPy memmap对象。使用NumPy memmap的优点是其简单性。只需在 `_HashableVector` 类中将试验向量或误差向量转换为NumPy memmap对象，而无需对DIIS代码本身进行任何修改。然而，如果我们还考虑序列化DIIS对象（包括其所有属性）的需求，HDF5存储成为更合适的选择。它提供了在单个文件中处理各种类型数组的便利。要集成HDF5存储，我们可以如下修改DIIS类和 `_HashableVector` 类。

```python
class DIIS:
    def __init__(self, filename, max_space=8):
        self.filename = filename
        # keys records the active dataset names in HDF5 storage
        self.keys = deque(maxlen=max_space)
        # head points to the next available dataset Id
        self.head = 0

    @property
    def max_space(self):
        return self.keys.maxlen

    def update(self, errvec, tvec):
        with h5py.File(self.filename, mode='a') as f:
            head, self.head = self.head, (self.head + 1) % self.max_space
            self.keys.append(head)
            if f'e{head}' in f:
                # Reuse existing datasets
                f[f'e{head}'][:] = errvec.ravel()
                f[f't{head}'][:] = tvec
            else:
                f[f'e{head}'] = errvec.ravel()
                f[f't{head}'] = tvec
            if 'metadata' in f:
                del f['metadata']
            f['metadata'] = self.dumps()
            f.flush()

            errvecs = [_HashableVector(f[f'e{key}']) for key in self.keys]
            tvecs = [_HashableVector(f[f't{key}']) for key in self.keys]
            return extrapolate(errvecs, tvecs)

    def dumps(self):
        '''Only JSON-serializes a few necessary attributes'''
        return json.dumps({
            'max_space': self.max_space,
            'keys': self.keys,
            'head': self.head})

    @classmethod
    def restore(cls, filename):
        with h5py.File(filename, mode='r') as f:
            attrs = json.loads(f['metadata'][()])
        obj = cls(filename, attrs['max_space'])
        obj.keys = attrs['keys']
        obj.head = attrs['head']
        return obj
```

### 13.5 平均场方法的 Python 类设计

在第 13.1 节中，我们简要描述了 SCF 迭代程序的设计。SCF 程序暴露了一系列接口。通过将这些接口绑定到不同的函数，我们可以为不同的平均场模型执行计算。这种策略消除了为不同平均场方法确定执行哪段代码而需要繁琐嵌套 if-else 条件的需要。

在这种设计中，利用 Python 类来表示一个平均场模型似乎是自然而然的。我们可以通过实现一个具有特定属性和方法的类来定义一个新的平均场模型。组织平均场类有多种设计方法。在接下来的讨论中，我们将探讨四种可能的策略来设计这些类，每种策略都有其优点和缺点。如果你在应用中遇到类似的类设计挑战，可以参考这里讨论的方法进行类管理。

#### 13.5.1 通过类继承创建新的平均场类

这种策略通过类继承和方法重载，从现有的平均场类创建新的平均场类。许多函数在不同平均场模型之间密切相关，可以通过类继承来重用，以最大限度地减少代码重复。例如，RKS DFT 类和 RHF 类之间的主要区别在于 `get_veff` 和 `total_energy` 方法。在 RKS 类中，我们只需重写这两个方法，而其他方法可以从 RHF 类继承。

这种方法具有明显的优势。从*面向对象编程*（OOP）的角度来看，使用类继承是直接且直观的。不同平均场方法之间的层次结构可以无缝地集成到类层次结构中。当实现一个新的平均场类时，只需确定一个合适的父类作为起点，并将相关方法合并到新类中。这个过程不需要复杂的设计。

然而，一次平均场计算可能涉及多个特性的组合。例如，你可能执行一个包含密度拟合近似、点群对称性、相对论修正和溶剂效应的非限制性 KS-DFT 计算。如果我们把每一种可能的组合都视为一个独立的平均场模型，并为每种组合创建单独的类，最终可能会得到数量过多的类。此外，在这些类中，我们可能不得不重复实现非常相似的函数，因为某些特性组合可能没有清晰的继承关系。为了给平均场方法引入一个新特性，我们需要审查并可能扩展现有的所有类以包含这个新特性。这种方法是不可扩展的。

#### 13.5.2 通过访问者模式实现平均场类

前面的类继承方法需要重写接口函数（如 `get_hcore_s`、`get_veff` 和 `total_energy`）的功能。提供这些功能的另一种策略是使用独立的客户端来服务这些接口。当接口函数被调用时，请求被转发给底层的客户端。每个接口都与几个可互换的客户端实例相关联。通过组合不同的接口客户端，SCF 类可以容纳各种平均场方法的功能。在一些 OOP 设计分类中，这种策略被称为*访问者模式*。

例如，假设我们已经实现了一个通用的平均场类以及必要的特性客户端。要实现一个密度拟合的 RKS DFT 方法，只需一个工厂函数，根据特定配置组装密度拟合客户端和其他必要的客户端。

```python
class RHFVeffClient(VeffClient):
    def accept(self, mf):
        j, k = mf.get_jk()
        return j - .5 * k

class KSVeffClient(VeffClient):
    def accept(self, mf):
        ...
        return j + vxc

class DensityFittingClient(JKClient):
    def accept(self, mf, dm):
        ...
        return j, k
...

class MeanField:
    hcore_client: HcoreClient = None
    jk_client: JKClient = None
    veff_client: VeffClient = None
    ...

    def get_hcore_s(self):
        return self.hcore_client.accept(self)

    def get_veff(self):
        return self.veff_client.accept(self)
    ...

def mean_field_factory(**configuration):
    model = MeanField()
    model.set_basic_clients()
    if 'KS' in configuration and configuration['KS']:
        model.set_veff_client(KSVeffClient())
        model.set_total_energy_client(KSEnergyClient())
    if 'DF' in configuration and configuration['DF']:
        model.set_jk_client(DensityFittingClient())
    ...
    return model

# 执行一次密度拟合的 RKS-DFT 计算
df_rks_model = mean_field_factory(KS=True, DF=True)
scf_iter(df_rks_model)
```

这种访问者模式方法有几个优点：

- 它将操作与平均场类解耦，提供了通过客户端组合创建新平均场方法的灵活性。
- 它消除了程序执行流程中的歧义。很容易跟踪客户端的功能并理解它们在平均场计算中的作用。

另一方面，应用这种方法也带来了一些挑战。其中一个挑战是不同客户端之间的协调，因为客户端之间交换信息不像在 OOP 类中那样直接。DIIS 算法与收敛状态之间的协调就是一个例子，其中 DIIS 可能会根据收敛条件进行调整。另一个挑战出现在计算需要将多个特性客户端绑定到同一接口时。例如，用于 QM/MM（量子力学/分子力学）和标量相对论修正的 `hcore_client` 可能会冲突，因为它们都改变了核心哈密顿量。如果在客户端中引入 if-else 链来处理多个平均场特性，客户端类中的代码将变得复杂。

#### 13.5.3 对平均场对象的动态补丁

在访问者模式方法中，引入了客户端属性来定制平均场功能。事实上，Python 允许我们直接覆盖平均场对象的方法，而无需使用客户端属性。通过用一个具有相同签名的函数覆盖平均场对象的方法，我们可以实现与访问者模式方法类似的效果。当方法被调用时，Python 将继续调用被覆盖的函数。

例如，QM/MM 方法可以与各种 HF 或 KS DFT 模型集成。要包含 QM/MM 贡献，可以实现一个函数来覆盖平均场对象的 `get_hcore` 和 `total_energy` 函数。以下代码示例说明了这一点：

```python
def apply_qmmm(mf, MM_charges, MM_coordinates):
    original_hcore_s = mf.get_hcore_s
    original_total_energy = mf.total_energy

    def custom_hcore_s():
        hcore, s = original_hcore_s()
        # 计算 < i | MM-静电势 | j > 的积分
        v_mm = sum(-z * coulomb_1e_MD.get_matrix(self.gtos, Rc)
                   for z, Rc in zip(MM_charges, MM_coordinates))
        return hcore + v_mm, s

    def custom_total_energy():
        e_qm = original_total_energy()
        e_mm = ...     # 1/2 sum_{ij} Qi * Qj / |Ri-Rj|
        return e_qm + e_mm

    mf.get_hcore_s = custom_hcore_s                    # (1)
    mf.total_energy = custom_total_energy              # (2)
```

在这个代码片段中，我们创建了两个函数来模拟对 `mf.get_hcore()` 和 `mf.total_energy()` 的调用。然后我们用这些自定义函数动态地给 `mf` 对象打补丁。

### 13.5 平均场方法的 Python 类设计

第(1)行和第(2)行中的函数。这两个自定义函数需要调用原始函数来计算来自量子力学区域的贡献。重要的是要避免在自定义函数内部调用 `mf.get_hcore_s()` 和 `mf.total_energy()`。这些调用会导致对自身的递归调用，从而产生无限的调用循环。为了防止递归调用，我们引入了两个临时变量 `original_hcore` 和 `original_total_energy`，它们持有对原始方法的引用。在自定义函数内部，我们利用这些变量来调用原始方法。

对于额外的平均场特性，可以类似地应用更多的修补函数。然而，这种方法仅适用于对现有对象进行临时更改。对于常用的平均场方法，建议使用更结构化和显式的方法，如子类化，来扩展功能。虽然动态修补易于应用，但我们应该意识到其缺点：

- 动态修补对象可能会在阅读或调试程序时造成混淆。当使用 Python 调试器或代码编辑器（如 PyCharm、Vscode）分析程序时，应用于对象的动态补丁在运行时之前是不可见的。
- 动态修补方法可能会创建对对象本身的引用，从而导致循环引用。循环引用是 Python 中内存泄漏的主要原因。Python 垃圾回收器无法自动释放参与循环引用的对象所占用的内存。在之前的 QM/MM 示例中，变量 `original_hcore_s` 绑定到 `mf` 对象。当被 `custom_hcore_s` 函数调用时，自定义函数间接引用了 `mf` 对象。将 `custom_hcore_s` 函数赋值给 `mf.get_hcore` 会创建一个循环引用，如图 13.1 所示。由于这些循环引用，`mf` 对象的所有属性都将保留在内存中，直到程序终止才会被释放。

你可能想知道为什么我们只动态修补实例的方法属性。是否可以直接覆盖类的方法呢？从语法上讲，Python 确实允许我们这样做。这本质上是一种称为猴子补丁的技术。例如，如下所示定制 `MeanField` 类将为我们提供一个包含类似 QM/MM 特性的平均场方法：

```python
original_hcore_s = mf.__class__.get_hcore_s
def custom_hcore_s(self):
    hcore = original_hcore_s(self)
    ...
    return hcore + v_mm, s
mf.__class__.get_hcore_s = custom_hcore_s
```

然而，这个补丁不仅永久改变了 `mf.__class__` 所引用类的功能，还影响了所有从该基类派生的类的行为。这可能导致意想不到的后果。

![](img/74e895dd743e9154cc4757af34beb267_600_0.png)

图 13.1
动态修补方法中的循环引用。

#### 13.5.4 动态平均场类

与对对象进行动态修补相比，使用 Python 类来表示平均场方法是一种直观的方法。正如第 13.5.1 节所讨论的，这种策略的主要问题是需要定义大量类来管理各种特性组合。幸运的是，由于 Python 类的动态特性，我们不必预先为每个可能的平均场方法显式实现一个类。相反，我们可以在运行时动态组合不同平均场特性的派生平均场类。

让我们继续使用 QM/MM 示例来说明动态类方法。在这个动态定义的 `QMMM_MeanField` 类中，我们可以使用标准的子类化语法覆盖 `get_hcore` 和 `total_energy` 方法。

```python
def apply_qmmm(mf, MM_charges, MM_coordinates):
    class QMMM_MeanField(mf.__class__):
        def get_hcore_s(self):
            hcore, s = super().get_hcore_s()
            ...
            return hcore + v_mm, s

        def total_energy(self):
            e_qm = super().get_energy()
            ...
            return e_qm + e_mm
    return QMMM_MeanField()
```

假设我们有一个理论模型，它是 QM/MM 方法的一个变体，并且我们希望重用 QM/MM 类中的方法。如果 QM/MM 动态类是在函数内部定义的，那么继承或重用其功能就不方便。为了解决这个问题，我们可以将 QM/MM 类的核心功能分组到模块命名空间中的一个单独类 `QMMM` 中。这个类可以被视为一个 Mixin 类。通过继承 QMMM Mixin，我们可以开发引入额外功能的新 Mixin。在生成动态类的代码中，我们可以通过多重继承创建一个将 QMMM Mixin 与平均场类组合的子类，如以下示例所示。

```python
class QMMM:
    def __init__(self, MM_charges, MM_coordinates):
        self.MM_charges = MM_charges
        self.MM_coordinates = MM_coordinates

    def get_hcore_s(self):
        hcore, s = super().get_hcore_s()  # (1)
        ...
        return hcore + v, s

    def total_energy(self):
        e_qm = super().get_energy()
        ...
        return e_qm + e_mm

def apply_qmmm(mf, MM_charges, MM_coordinates):
    class QMMM_MeanField(QMMM, mf.__class__):  # (2)
        def __init__(self):
            super().__init__(MM_charges, MM_coordinates)  # (3)
            self.__dict__.update(mf.__dict__)
    return QMMM_MeanField()
```

请注意 `super()` 函数在此上下文中的作用。在第(3)行 `QMMM_MeanField` 类中对 `super()` 的调用行为类似于常规子类中的 `super()`。这个 `super()` 调用等同于 `super(QMMM_MeanField, self)`。它从 `QMMM_MeanField` 类开始，在方法解析顺序中搜索第一个包含 `__init__` 方法的类。`QMMM_MeanField` 类的 MRO 类似于

```
(QMMM_MeanField, QMMM, mf.__class__, ...)
```

后面跟着 `mf.__class__` 继承的基类。第(3)行的 `super()` 最终解析为 `QMMM` 类，因为那里定义了 `__init__` 方法。

在 `QMMM` 类的 `get_hcore_s` 方法中，第(1)行的 `super()` 解析为 `super(QMMM, self).get_hcore_s`。这个 `super()` 的起点是 `QMMM` 类，它可能位于 MRO 列表的中间，具体取决于 `QMMM` 类是如何被继承的。多重继承的顺序在此上下文中至关重要。为了确保第(1)行的 `super()` 解析为平均场方法，在创建子类时，Mixin `QMMM` 必须放在平均场类之前，如第(2)行所示。如果 `mf.__class__` 放在 `QMMM` 类之前，`QMMM` 类中的 `super()` 函数可能找不到提供 `get_hcore_s` 方法的合适类候选，从而导致 `AttributeError`。即使此语句没有引发任何错误，解析也可能是不正确的。这是在使用 Mixin 设计动态创建类时的一个关键考虑因素。

动态类的代码可以通过使用通用的类组合函数来增强：

```python
@lru_cache(None)
def composed_class(name, bases):
    return type(name, bases, {})

def compose(features, name):
    bases = tuple(feature.__class__ for feature in features)
    new_cls = composed_class(name, bases)
    new_obj = new_cls.__new__(new_cls)
    for feature in reversed(features):
        new_obj.__dict__.update(feature.__dict__)
    return new_obj

def apply_qmmm(mf, MM_charges, MM_coordinates):
    qmmm = QMMM(MM_charges, MM_charges)
    return compose((qmmm, mf), f'QMMM_{mf.__class__.__name__}')
```

`compose` 函数接受一个对象列表作为模板，并使用 `type` 函数动态创建一个新类。正如第 5 章第 5.1.3 节所讨论的，`type` 函数需要名称、基类和类属性来组合一个新类。新组合的类随后被缓存，以确保为相同的平均场模型只定义一个类。

请注意，组合类中没有显式定义 `__init__` 方法。新组合类的实例只需要从每个 `feature` 对象收集属性。此示例采用了不同的实例创建方法。我们使用 `__new__` 方法创建新组合类的一个空实例 `new_obj`。然后通过调用 `new_obj.__dict__.update()` 将输入对象的属性转移到新实例。

我们如何使用这种方法在平均场计算中集成各种特性？我们可以为不同的特性创建独立的 Mixin 类。每个特性类专注于有限范围的功能。对于不相关的特性，不需要嵌套的 if-else 条件。当构建一个包含多个特性的平均场类时，我们只需组合相应的 Mixin 类。

### 13.6 加速平均场计算

本节我们将探讨三种加速平均场计算的方法：

-   优化ERI求值和J/K矩阵构建的计算效率。这些通常是平均场方法中最耗时的部分。
-   提高SCF迭代的收敛性。有多种策略可以改善SCF迭代的收敛性能，例如使用DIIS、能级移动和二阶SCF方法。
-   改进SCF初始猜测。这有可能减少达到收敛所需的迭代次数。

#### 13.6.1 Cholesky分解与恒等式展开方法

除了优化积分算法外，我们还可以应用Cholesky分解（CD）或恒等式展开（RI）方法来加速ERI计算。这些方法将ERI计算转化为张量收缩问题，通常具有更高的计算效率。

Cholesky分解使我们能够将ERI张量分解为两个三维张量的乘积：

$(ij|kl) = \sum_p T_{pij} T_{pkl}$。 (13.38)

在实践中，RI方法（也称为密度拟合（DF）近似）常被用于分解ERI张量。在此近似中，引入一组辅助基函数（ABF）$\phi_p$来展开张量：

$T_{pij} \approx \sum_q (\mathbf{M}^{-1})_{pq} (q|ij)$， (13.39)

其中$(q|ij)$表示三中心两电子（3c2e）排斥积分，矩阵$\mathbf{M}$是两中心两电子（2c2e）积分张量的Cholesky分解

$(p|q) = \sum_r M_{pr} M_{qr}$。 (13.40)

为了计算2c2e和3c2e积分，我们可以改编第12章中开发的四中心积分程序。这可以通过引入一个虚拟的s型GTO来替换壳四重态中的某些GTO函数来实现。该虚拟s型GTO函数的指数设置为0，并位于壳四重态中某个GTO函数的相同位置。以下是构建3c2e积分张量的示例代码。2c2e积分张量可以类似地构建。

```python
def eval_int3c2e(aux_gtos, gtos):
    ...
    for i, k, l in itertools.product(
            range(len(aux_gtos)), range(len(gtos)), range(len(gtos))):
        i0, i1, k0, k1, l0, l1 = dispatch_offsets(i, k, l)
        li, Ra = aux_gtos[i].angular_momentum, aux_gtos[i].coordinates
        lk, Rc = gtos[k].angular_momentum, gtos[k].coordinates
        ll, Rd = gtos[l].angular_momentum, gtos[l].coordinates
        # A fictitious s-type GTO on the second index
        lj, exps_j, norm_cj, Rb = 0, np.zeros(1), np.ones(1), Ra
        eri[i0:i1,k0:k1,l0:l1] = contracted_ERI(...)[:,0]
```

一旦我们获得了如公式 (13.39) 所示的Cholesky分解ERI（CDERI）张量，我们就可以继续构建J和K矩阵。这些矩阵使用`einsum`函数计算：

```python
jmat = np.einsum('pij,pkl,ji->kl', cderi, cderi, dm, optimize=True)
kmat = np.einsum('pij,pkl,jk->il', cderi, cderi, dm, optimize=True)
```

`einsum`的`optimize=True`选项会优化张量收缩的顺序。如果按照输入中指定的顺序进行收缩，两个`cderi`张量之间的收缩缩放将是$N^5$。通过此优化，张量收缩首先在`cderi`张量和密度矩阵`dm`之间进行，生成一个中间张量。然后该中间张量与另一个`cderi`张量进行收缩。因此，J和K矩阵的计算复杂度分别缩放为$N_{AO}^2 N_{ABF}$和$N_{AO}^3 N_{ABF}$，其中$N_{AO}$表示轨道基函数的数量，$N_{ABF}$表示辅助基函数的数量。

在构建K矩阵时，`optimize=True`选项会引入两个$N^3$大小的中间张量的内存开销。第一个中间张量源于收缩

```python
tmp = einsum('pij,jk->pik', cderi, dm)
```

如果`cderi`和`tmp`张量以C顺序存储，为了满足BLAS库中矩阵乘法的内存连续性要求，后续的收缩`einsum('pik,pkl->il', tmp, cderi)`需要将`tmp`张量的索引从`pik`转置为`ipk`。此转置会导致创建另一个中间张量。

为了最小化内存占用并减少张量转置操作的开销，可以采用另一种张量排列方式。例如，在构建`cderi`张量时，我们可以将辅助函数的索引放在两个AO索引之间。通过利用两个AO基之间的对称性，K矩阵的收缩

```python
einsum('ipj,jk,lpk->il', cderi, dm, cderi)
```

只产生一个中间张量，从而消除了张量转置的需要。

```python
tmp = einsum('ipj,jk->ipk', cderi, dm)
kamt = einsum('ipk,lpk->il', tmp, cderi)
```

然而，这些优化超出了`einsum`中`optimize=True`设置的能力范围。

在平均场方法中，密度矩阵通常由占据分子轨道的乘积计算得出。在计算K矩阵时，我们可以先将`cderi`张量与占据轨道进行收缩。然后使用所得张量来形成K矩阵。例如，对于RHF密度矩阵

```python
mo_occupied = mo[:,:nocc]
dm = einsum('it,jt->ij', mo_occupied, mo_occupied) * 2
```

交换矩阵可以计算为

```python
tmp = einsum('jt,pij->tpi', mo_occupied, cderi)
kmat = einsum('tpi,tpj->ij', tmp, tmp) * 2
```

基于MO的收缩算法可以将计算成本从$N_{AO}^3 N_{ABF}$显著降低到$N_{AO}^2 N_{occ} N_{ABF}$，其中$N_{occ}$表示占据轨道的数量。考虑到轨道基函数的数量通常是占据轨道数量的5到10倍，此优化可以带来5到10倍的速度提升。

平均场方法中的K矩阵是对称的。理论上，这种对称性允许只计算矩阵的下三角或上三角部分。然而，`einsum`和`tensordot`无法直接利用这种对称性。只有NumPy的`dot`函数能够识别这种对称性，并利用BLAS的`*syrk`函数执行两个相同数组的内积或外积。由于`tensordot`函数最终调用NumPy的`dot`函数，如果张量收缩可以表示为两个相同数组的内积或外积，它就可以利用这种对称性。更具体地说，`einsum`中涉及的两个张量操作数必须相同，并且收缩不应需要任何转置来重新排列索引。基于MO的收缩算法中的收缩

```python
np.einsum('tpi,tpj->ij', tmp, tmp, optimize=True)
```

可以满足此要求，前提是张量`tmp`是C连续存储的。这是基于MO的收缩算法的额外计算优势。此外，即使对于一般的正定`dm`矩阵（不是占据轨道的乘积），也可以通过对`dm`进行Cholesky分解来调整K矩阵计算以适应基于MO的收缩算法。尽管这个额外的Cholesky分解步骤增加了计算量，但它有可能提高整体性能。

除非ERI张量表现出显著的稀疏性，否则使用CDERI张量计算J/K矩阵比使用解析四中心积分的构建方法（如第13.2节所述）具有明显优势。然而，CDERI张量的存储和数据访问效率是Cholesky分解方法面临的挑战。CDERI张量的大小随系统大小$N$缩放为$N^3$。随着系统规模的增大，张量的大小迅速增长，很容易超过可行的内存容量。虽然有技术可以将大张量分布到不同的节点上，但带有磁盘存储的集中式方案仍然是最常见的方法。如果CDERI张量存储在磁盘上，加载张量可能成为限制J/K矩阵计算性能的主要瓶颈。在这方面，可以应用第9章第9.6节中的I/O优化技术来优化性能。以下是一些技术考虑。

这种类组合方法带来了其自身的技术挑战，包括：

-   此代码难以阅读、调试和测试。新类仅在执行`compose`函数后才可用。许多类型错误和变量初始化问题只能在运行时发现，使得编辑器或测试难以提前捕获。
-   多重继承的复杂性。与多重继承的缺点类似，此方法中使用多重继承引入了方法解析顺序的模糊性。很难直观地确定程序的执行流程。
-   不同Mixin类的应用顺序。组合类的行为可能因添加特性的顺序而异。例如，考虑我们想要组合两个Mixin的场景：QM/MM类和双分量相对论方法（如X2C [5]）。QM/MM Mixin只是将外部MM势添加到QM分子的`hcore`中。X2C方法涉及一个变换（如Foldy-Wouthuysen [16]变换）来修改哈密顿量。如果先应用X2C方法，然后应用QM/MM Mixin，所得模型会将非相对论的MM静电势添加到X2C相对论哈密顿量中。相反，如果应用顺序从QM/MM Mixin开始，然后是X2C方法，相对论修正也可能应用于MM势。不同的应用顺序导致两个不同的平均场模型。
-   类序列化挑战。对组合类的实例进行pickle是不可行的。这在多处理并行化的背景下构成了挑战。为了解决这个问题，可能需要使用`cloudpickle`或自定义序列化协议，如第6章所讨论的。

## 数据布局

CDERI 张量可能过大而无法完全载入内存。更实际的做法是分批加载和处理 CDERI 张量。分批处理的一个自然选择是将辅助维度划分为更小的段。对辅助维度进行分段具有以下几个优点：

- 在计算 J/K 矩阵时，每个段只需加载一次，从而最大限度地减少所需的 I/O 传输。
- AO 对之间固有地存在置换对称性和稀疏性。我们可以利用这些特性来减小存储大小。

为确保高效的 I/O 访问，CDERI 张量应以 C 顺序格式存储，并且辅助索引应置于前导维度。

## 存储格式

加载 CDERI 张量的一个段涉及从临时文件中顺序读取大量数据。在这种情况下，NumPy 的 `memmap` 是一个合适的选择。计算完成后，CDERI 张量的临时文件可以安全删除。我们可以使用 `tempfile.NamedTemporaryFile` 函数来自动删除临时文件。

## 分块存储

如果我们只考虑从磁盘读取 CDERI 张量的场景，则不需要分块存储，因为无需访问张量的子块。然而，在生成这个三索引张量时，无法同时在内存中处理整个张量。我们需要将 AO 索引划分为块，并为每个块单独生成 CDERI 张量。下面的 `partition_gtos` 函数可以将 GTO 基组划分为若干组，使得每组包含适当数量的 GTO 壳层。

```python
def partition_gtos(gtos, block_size):
    '''Partition GTOs and return the shell offsets of each block
    ...
    def get_block_dims(dims):
        if not dims:
            return []

        s = 0
        for i, d in enumerate(dims):
            s += d
            if s >= block_size:
                break
        sub_blocks = get_block_dims(dims[i+1:])
        sub_blocks.append(i+1)
        return sub_blocks

    dims = [n_cart(b.angular_momentum) for b in gtos]
    block_dims = np.array(get_block_dims(dims))[::-1]
    return np.append(0, np.cumsum(block_dims))
```

由于 `np.memmap` 不支持分块存储，我们必须将不同的块存储在单独的 `mmap` 文件中。加载 CDERI 张量时，我们需要从每个 `mmap` 文件中读取特定的数据块，并将它们拼接起来形成完整的 CDERI 张量。

## 数据压缩

AO 索引之间的置换对称性 $T_{pij} = T_{pji}$ 和 CDERI 张量内部的稀疏性可用于压缩 CDERI 张量。压缩专门应用于 AO 索引 $i$ 和 $j$，而辅助索引 $p$ 保持不压缩。

Schwarz 不等式是识别 AO 对之间稀疏性的有效方法。通过使用我们在第 13.2.1 节中开发的 `schwarz_halfcond` 函数，我们可以生成一个 `mask` 数组来过滤掉可忽略的 AO 对。

```python
mask = np.tril(schwarz_halfcond(gtos) > 1e-15)
idx = np.where(mask)
```

`idx` 数组跟踪 AO 维度内的显著元素。

用于压缩 CDERI 张量的对称性和稀疏性也可以应用于 3c2e 积分。下面的 `eval_compress_int3c2e` 函数压缩的是 3c2e 积分，而不是 CDERI 张量。

```python
def eval_compress_int3c2e(gtos, aux_gtos, gto_pair, mask):
    offsets = gto_offsets(gtos)
    gto0, gto1 = gto_pair
    j3c = []
    for shell0, shell1 in pairwise(gto0, gto1, 10):
        i0, i1 = offsets[shell0], offsets[shell1]
        dat = eval_int3c2e_block(aux_gtos, gtos[shell0:shell1], gtos)
        j3c.append(dat[:,mask[i0:i1]])
    return np.hstack(j3c)
```

为了更好的可读性，我们先计算所有积分，然后再过滤出显著的积分。然而，为了提高效率，应该跳过不显著积分的计算。

为了重建三索引 CDERI 张量，我们可以使用以下函数加载压缩的数据块并将其写入输出张量。

```python
def decompress(cderi_blocks, idx, out):
    naux = cderi_blocks[0].shape[0]
    p0 = p1 = 0
    for d in cderi_blocks:
        p0, p1 = p1, p1 + d.shape[1]
        idx0 = idx[0][p0:p1]
        idx1 = idx[1][p0:p1]
        out[:naux,idx0,idx1] = out[:naux,idx1,idx0] = d
    return out[:naux]
```

## 预取

在处理每个 CDERI 张量段的张量缩并时，我们可以利用第 9 章中的 `iterate_with_prefetch` 函数来预取下一个段，从而实现张量缩并和 I/O 操作的重叠。

## 针对文件系统缓存的优化

在 SCF 迭代过程中，CDERI 张量会被多次遍历。优化遍历方向可以提高文件系统缓存命中率。文件系统通常采用最近最少使用算法来决定缓存哪些数据。如果我们所有场景下都以相同的方向遍历 CDERI 张量，每次遍历都会刷新缓存。如果在每次遍历 CDERI 张量后翻转遍历方向，缓存数据被重用的概率会很高。可以使用一个全局布尔变量在每次遍历 CDERI 时切换遍历方向。

综合考虑所有这些因素，我们可以开发一个专门用于计算和管理 CDERI 张量的类。

```python
class CDERI:
    segment_max_size = 500_000_000 # 4 GB
    forward = True

    def __init__(self, gtos, aux_gtos):
        self.gtos = gtos
        self.aux_gtos = aux_gtos
        self.nao = num_functions(gtos)
        self.naux = num_functions(aux_gtos)
        self.blocksize = 200

        self.mask = np.tril(schwarz_halfcond(gtos) > 1e-15)

        c = scipy.linalg.cholesky(eval_int2c2e(aux_gtos))
        self.datafile = []
        block_size = CDERI.segment_max_size // self.nao
        for gto_pair in itertools.pairwise(
                partition_gtos(gtos, block_size)):
            int3c2e = eval_compress_int3c2e(gtos, aux_gtos, gto_pair, mask)
            # Using NamedTemporaryFile for automatic deletion
            chunk = np.memmap(NamedTemporaryFile(), mode='w+',
                              shape=int3c2e.shape, dtype=float)
            chunk[:] = scipy.linalg.solve_triangular(c, int3c2e,
                                                    lower=True)
            self.datafile.append(chunk)

    def __iter__(self):  # (1)
        blocks = pairwise(0, self.naux, self.blocksize)
        if not CDERI.forward:
            blocks = reversed(list(blocks))
        # Flip the iteration direction to maximize FS cache utilization
        CDERI.forward = not CDERI.forward

        # buf0 and buf1 are reused to reduce memory allocation overhead
        buf0, buf1 = np.zeros((2, self.blocksize, self.nao, self.nao))
        def unpack(block):
            start, end = block
            dat = [d[start:end] for d in self.datafile]
            return decompress(dat, self.mask, buf0)

        for _, data in iterate_with_prefetch(blocks):
            buf0, buf1 = buf1, buf0
            yield data

def pairwise(start, stop, step):
    return itertools.pairwise(np.append(range(start, stop, step), stop))
```

第 (1) 行的 `__iter__` 方法为此 CDERI 类定义了一个迭代器。该迭代器使我们能够使用简洁的张量缩并代码来计算 J/K 矩阵。

```python
cderi = CDERI(gtos, aux_gtos)
nao = num_functions(gtos)
jmat, kmat = np.zeros((nao,nao)), np.zeros((nao,nao))
for sub_cderi in iter(cderi):
    tmp = einsum('jt,pij->tpi', mo_occupied, sub_cderi)
    kmat += einsum('tpi,tpj->ij', tmp, tmp) * 2
    jmat += einsum('pij,ji,pkl->pkl', sub_cderi, dm, sub_cderi)
```

#### 13.6.2 使用 DIIS 改善收敛性

DIIS 利用一组误差向量来稳定解向量。DIIS 有多种变体，例如 Pulay 的 DIIS [17]、ADIIS（增强型 Roothaan-Hall DIIS）[18] 和 EDIIS（能量 DIIS）[19]。误差向量和解向量也有多种可能的选择。误差向量可以是轨道梯度、迭代间 Fock 矩阵的变化、迭代间密度矩阵的变化等。解向量可以包括密度矩阵和 Fock 矩阵。这里，我们采用 Pulay 的原始工作，使用误差项 **FDS – SDF**（对应于轨道梯度）来稳定 Fock 矩阵。在开发这种 DIIS 变体时，必须考虑几个技术方面：

- DIIS 外推可以应用于 SCF 迭代的不同阶段，具体取决于所选的误差向量和解向量。为了稳定 Fock 矩阵，适合在 `get_fock` 函数中加入 DIIS 外推。此外，在创建平均场实例时，我们可以将 DIIS 实例初始化为平均场对象的一个属性。
- 误差向量 **FDS – SDF** 应在正交归一基中表示。正交归一基可以使用重叠矩阵的特征向量或第一次 SCF 迭代的特征向量来构建。如果不使用正交归一基，可能会遇到数值稳定性问题，特别是当轨道基接近线性相关时。
- 随着 SCF 计算接近收敛，误差向量可能趋近于零。这可能导致在求解 DIIS 外推函数中的线性方程组时出现奇异性问题。为了解决这个问题，可以采用多种策略，例如丢弃前几次迭代生成的状态、阻尼对角元素 [20] 或采用不同的误差最小化方案 [21]。

为了实现用于平均场的 CDIIS 类，我们可以继承自第 13.4 节中开发的 DIIS 类。除了现有的属性外，我们还需要将正交归一基作为额外的属性包含进来。这些正交归一基应存储在 DIIS 序列化数据中，并在反序列化时恢复。为了解决 DIIS 外推中求解线性方程组时的病态问题，我们逐步减小 DIIS 空间，直到条件数低于所需的阈值 10^12。

```python
class CDIIS(DIIS):
    def __init__(self, filename, max_space=8):
        super().__init__(filename, max_space)
        self.c = None # The orthonormal basis for error vectors

    def update(self, f, d, s):
        with h5py.File(self.filename, mode='a') as h5f:
            if self.c is None:
                _, self.c = scipy.linalg.eigh(s)
                h5f['c'] = self.c
            errvec = f.dot(d).dot(s)
            errvec = errvec - errvec.T # FDS - SDF
            # Transforms error vector to orthonormal basis
```

## 606 第13章 平均场方法

```python
errvec = self.c.T.dot(errvec).dot(self.c).ravel()

head, self.head = self.head, (self.head + 1) % self.max_space
self.keys.append(head)
if f'e(head)' in h5f:
    # Reuse existing datasets
    h5f[f'e(head)'][:] = errvec
    h5f[f't(head)'][:] = f
else:
    h5f[f'e(head)'] = errvec
    h5f[f't(head)'] = f
if 'metadata' in h5f:
    del h5f['metadata']
h5f['metadata'] = self.dumps()
h5f.flush()

errvecs = [_HashableVector(h5f[f'e(k)']) for k in self.keys]
space = len(self.keys)
B = np.zeros((space+1, space+1))
B[-1,:-1] = B[:-1,-1] = 1.
for i, e1 in enumerate(errvecs):
    for j, e2 in enumerate(errvecs):
        if j < i:
            continue
        B[i,j] = B[j,i] = e1.dot(e2)
while np.linalg.cond(B) > 1e12:
    B = B[1:,1:]
    self.keys.pop(0)

g = np.zeros(len(self.keys)+1)
g[-1] = 1
c = scipy.linalg.solve(B, g, assume_a='sym')[:-1]

sol = np.zeros_like(f)
for key, x in zip(self.keys, c):
    sol += h5f[f't(key)'][()] * x
return sol

@classmethod
def restore(cls, filename):
    with h5py.File(filename, mode='r') as f:
        attrs = json.loads(f['metadata'][()])
        obj = cls(filename)
        obj.keys = deque(attrs['keys'], maxlen=attrs['max_space'])
        obj.head = attrs['head']
        obj.c = f['c'][()]
    return obj
```

#### 13.6.3 改进初始猜测

初始猜测对SCF程序的收敛性和效率有很大影响。一个精心选择的初始猜测可以显著提高收敛速度。在之前的SCF示例代码中，初始猜测是通过求解核心哈密顿量得到的。然而，从这种单电子问题得到的解并不是理想的初始猜测。一个好的初始猜测应该接近我们试图求解的问题的解。

### 原子结果的叠加

我们可以使用由原子密度叠加形成的块对角矩阵来表示SCF初始猜测。这些原子密度可以从使用相同基组的原子计算中获得，也可以从原子计算数据库中获得。例如，ANO-RCC基组就是此类数据库的一个候选，它包含了来自ANO计算的自然轨道。通过指定ANO-RCC基组的基态原子占据数，我们可以近似得到原子密度矩阵 $\gamma_A, \gamma_B, \dots$。随后，我们可以计算目标基组（T）和参考基组（A）之间的重叠矩阵 $S_{TA}$，以变换块对角密度矩阵。

$$S_T^{-1} S_{TA} \begin{pmatrix} \gamma_A & \mathbf{0} & \cdots & \mathbf{0} \\ \mathbf{0} & \gamma_B & \cdots & \mathbf{0} \\ \mathbf{0} & \mathbf{0} & \ddots & \\ \vdots & \vdots & & \ddots \end{pmatrix} S_{AT} S_T^{-1} \quad (13.41)$$

经验模型，如休克尔模型和SAP（原子势叠加）模型[22]，也可以通过使用原子数据的叠加来生成初始猜测。

### 来自相似计算的初始猜测

在势能面扫描或几何优化等任务中，前一步的波函数通常与当前步骤的波函数非常接近。我们可以利用前一步的密度矩阵作为当前步骤的初始猜测。或者，我们可以使用较小的基组进行平均场计算，然后将得到的密度矩阵投影到较大的基组上。

如果前一次计算的分子几何结构与当前计算的几何结构不同，我们是否需要根据几何结构的变化来调整初始猜测？在大多数情况下，这是不必要的。如果基组相同，即使前一次计算的密度矩阵可能不对应于新几何结构中的正确电子数，它仍然是一个好的初始猜测。如果两次计算使用不同的基组，则应在相同的几何结构下执行两个基组之间的投影。然后，得到的密度矩阵可以直接用于新的几何结构。

在某些初始猜测方法中，我们可能只得到密度矩阵而不是轨道。为了使密度矩阵初始猜测适应SCF程序所需的波函数对象，我们可以创建一个伪 `SCFWavefunction` 类，该类仅提供密度矩阵。

```python
class InitialGuess(SCFWavefunction):
    def __init__(self, dm):
        self.density_matrices = dm

    @property
    def orbitals(self):
        raise RuntimeError('Orbitals not available in initial guess')
```

为确保轨道信息不会被意外使用，我们重写了这个伪 `SCFWavefunction` 对象的 `orbitals` 属性。

接下来，让我们考虑重新启动计算的过程，这是与初始猜测处理密切相关的一个重要方面。计算可能会提前终止或未能成功收敛。在这种情况下，我们可以使用这些未完成计算的结果作为初始猜测来继续计算。

要启用此功能，有必要在SCF过程中保存波函数的状态。我们可以在 `make_wfn` 函数中序列化波函数对象并将其保存在检查点文件中。要继续一个终止的计算，我们可以反序列化检查点文件并将其作为初始猜测传递给 `scf_iter` 函数。

使用检查点文件，可以完全恢复一个未完成的计算。由于SCF迭代依赖于DIIS，完全恢复SCF计算还需要恢复DIIS的状态。恢复DIIS对象在第13.4章中已讨论。以RHF方法为例，restore方法可以实现如下：

```python
class RHF:
    def __init__(self, mol, gtos):
        self.mol = mol
        self.gtos = gtos
        self.threshold = 1e-6
        self.chkfile = tempfile.mktemp()
        diisfile = tempfile.mktemp()
        print(f'Checkpoint file is {self.chkfile}.')
        print(f'DIIS is saved in {diisfile}')
        self.diis = CDIIS(diisfile)

    ...

    def make_wfn(self, orbitals, energies):
        wfn = RestrictedCloseShell(self, orbitals, energies)
        with open(self.chkfile, 'wb') as f:
            pickle.dump({
                'wfn': wfn, 'mol': self.mol, 'gtos': self.gtos
            }, f)
        return wfn

    @classmethod
    def restore(cls, chkfile, diisfile=None):
        with open(chkfile, 'rb') as f:
            attrs = pickle.load(f)
        obj = cls(attrs['mol'], attrs['gtos'])
        obj.wfn = attrs['wfn']
        if diisfile is not None:
            obj.diis = CDIIS.restore(diisfile)
        return obj

# A fully restart from a previous calculation.
model = RHF.restore(chkfile='/tmp/tmpw5t7yfgo',
                    diisfile='/tmp/tmpc7_dzxad')
scf_iter(model, model.wfn)
```

### 总结

实现一个基本的自洽场（SCF）程序，例如限制性哈特里-福克程序，是直接了当的。然而，开发一个高效、易于维护且易于扩展的SCF程序涉及各种技术挑战。

一个高效的SCF程序必须采用有效的方法来计算库仑和交换矩阵。我们研究了利用电子排斥积分的八重置换对称性和稀疏性来加速这些计算的算法。通过对电子排斥积分应用Cholesky分解进行因式分解，我们将库仑和交换矩阵的计算转化为一个张量收缩问题。Cholesky分解可以使用密度拟合方法进行近似。我们介绍了密度拟合近似的几个优化技巧，重点是提高存储效率、压缩张量以及优化与张量操作相关的内存使用和计算成本。在密度泛函理论中，SCF程序需要计算交换关联（XC）矩阵。该矩阵是通常通过数值积分进行评估。我们探索了一种简化方法，将数值积分过程转化为张量收缩程序。

除了积分计算的效率外，SCF程序的收敛性也对性能有关键影响。我们讨论了使用DIIS外推来加速收敛、从原子计算构建初始猜测，以及重启失败的SCF计算的策略。

考虑到平均场方法的众多变体彼此之间仅有细微差异，我们探索了四种设计策略来有效地组织平均场模型。这些策略是：简单的类继承、访问者模式、对平均场对象的动态修补，以及使用动态类。

### 参考文献

- [1] A. Szabo, N.S. Ostlund, Modern Quantum Chemistry: Introduction to Advanced Electronic Structure Theory, 1st edition, Dover Publications, Inc., Mineola, 1996.
- [2] R.G. Parr, Y. Weitao, Density-Functional Theory of Atoms and Molecules, Oxford University Press, USA, 1994, http://www.amazon.com/Density-Functional-Molecules-International-Monographs-Chemistry/dp/0195092767/.
- [3] T. Saue, Relativistic Hamiltonians for chemistry: a primer, ChemPhysChem 12 (17) (2011) 3077–3094, https://doi.org/10.1002/cphc.201100682, https://chemistry-europe.onlinelibrary.wiley.com/doi/pdf/10.1002/cphc.201100682, https://chemistry-europe.onlinelibrary.wiley.com/doi/abs/10.1002/cphc.201100682.
- [4] Z. Li, Y. Xiao, W. Liu, On the spin separation of algebraic two-component relativistic Hamiltonians, Journal of Chemical Physics 137 (15) (2012) 154114, https://doi.org/10.1063/1.4758987, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/1.4758987/13274957/154114_1_online.pdf.
- [5] W. Liu, D. Peng, Exact two-component Hamiltonians revisited, Journal of Chemical Physics 131 (3) (2009) 031104, https://doi.org/10.1063/1.3159445, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/1.3159445/15671680/031104_1_online.pdf.
- [6] M. Reiher, Relativistic Douglas–Kroll–Hess theory, WIREs Computational Molecular Science 2 (1) (2012) 139–149, https://doi.org/10.1002/wcms.67, https://wires.onlinelibrary.wiley.com/doi/pdf/10.1002/wcms.67, https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/wcms.67.
- [7] B.I. Dunlap, Robust and variational fitting, Physical Chemistry Chemical Physics 2 (2000) 2113–2116, https://doi.org/10.1039/B000027M.
- [8] F. Weigend, A fully direct RI-HF algorithm: implementation, optimised auxiliary basis sets, demonstration of accuracy and efficiency, Physical Chemistry Chemical Physics 4 (2002) 4285–4291, https://doi.org/10.1039/B204199P.
- [9] F. Neese, F. Wennmohs, A. Hansen, U. Becker, Efficient, approximate and parallel Hartree–Fock and hybrid DFT calculations. A ‘chain-of-spheres’ algorithm for the Hartree–Fock exchange, in: Moving Frontiers in Quantum Chemistry, Chemical Physics 356 (1) (2009) 98–109, https://doi.org/10.1016/j.chemphys.2008.10.036, https://www.sciencedirect.com/science/article/pii/S03010104080005089.
- [10] H. Lin, D.G. Truhlar, QM/MM: what have we learned, where are we, and where do we go from here?, Theoretical Chemistry Accounts 117 (2) (2007) 185–199, https://doi.org/10.1007/s00214-006-0143-z.
- [11] E. Brunk, U. Rothlisberger, Mixed quantum mechanical/molecular mechanical molecular dynamics simulations of biological systems in ground and electronically excited states, https://doi.org/10.1021/cr500628b, https://infoscience.epfl.ch/handle/20.500.14299/113676, 2015.
- [12] C.A. White, M. Head-Gordon, A J matrix engine for density functional theory calculations, Journal of Chemical Physics 104 (7) (1996) 2620–2629, https://doi.org/10.1063/1.470986, https://pubs.aip.org/aip/jcp/article-pdf/104/7/2620/19069983/2620_1_online.pdf.
- [13] S. Lehtola, C. Steigemann, M.J. Oliveira, M.A. Marques, Recent developments in LIBXC — a comprehensive library of functionals for density functional theory, SoftwareX 7 (2018) 1–5, https://doi.org/10.1016/j.softx.2017.11.002, https://www.sciencedirect.com/science/article/pii/S2352711017300602.
- [14] U. Ekström, L. Visscher, R. Bast, A.J. Thorvaldsen, K. Ruud, Arbitrary-order density functional response theory from automatic differentiation, Journal of Chemical Theory and Computation 6 (7) (2010) 1971–1980, https://doi.org/10.1021/ct100117s, http://pubs.acs.org/doi/pdf/10.1021/ct100117s, http://pubs.acs.org/doi/abs/10.1021/ct100117s.
- [15] A.D. Becke, A multicenter numerical integration scheme for polyatomic molecules, Journal of Chemical Physics 88 (4) (1988) 2547–2553, https://doi.org/10.1063/1.454033, https://pubs.aip.org/aip/jcp/article-pdf/88/4/2547/18968948/2547_1_online.pdf.
- [16] A.J. Sillenko, General properties of the Foldy-Wouthuysen transformation and applicability of the corrected original Foldy-Wouthuysen method, Physical Review A 93 (2016) 022108, https://doi.org/10.1103/PhysRevA.93.022108, https://link.aps.org/doi/10.1103/PhysRevA.93.022108.
- [17] P. Pulay, Improved SCF convergence acceleration, Journal of Computational Chemistry 3 (4) (1982) 556–560, https://doi.org/10.1002/jcc.540030413, https://onlinelibrary.wiley.com/doi/pdf/10.1002/jcc.540030413, https://onlinelibrary.wiley.com/doi/abs/10.1002/jcc.540030413.
- [18] X. Hu, W. Yang, Accelerating self-consistent field convergence with the augmented Roothaan–Hall energy function, Journal of Chemical Physics 132 (5) (2010) 054109, https://doi.org/10.1063/1.3304922, http://scitation.aip.org/content/aip/journal/jcp/132/5/10.1063/1.3304922.
- [19] K.N. Kudin, G.E. Scuseria, E. Cancès, A black-box self-consistent field convergence algorithm: one step closer, Journal of Chemical Physics 116 (19) (2002) 8255–8261, https://doi.org/10.1063/1.1470195, http://scitation.aip.org/content/aip/journal/jcp/116/19/10.1063/1.1470195.
- [20] T.P. Hamilton, P. Pulay, Direct inversion in the iterative subspace (DIIS) optimization of open-shell, excited-state, and small multiconfiguration SCF wave functions, Journal of Chemical Physics 84 (10) (1986) 5728–5734, https://doi.org/10.1063/1.449880, https://pubs.aip.org/aip/jcp/article-pdf/84/10/5728/18959418/5728_1_online.pdf.
- [21] H. Sellers, The C2-DIIS convergence acceleration algorithm, International Journal of Quantum Chemistry 45 (1) (1993) 31–41, https://doi.org/10.1002/qua.560450106, https://onlinelibrary.wiley.com/doi/pdf/10.1002/qua.560450106, https://onlinelibrary.wiley.com/doi/abs/10.1002/qua.560450106.
- [22] S. Lehtola, L. Visscher, E. Engel, Efficient implementation of the superposition of atomic potentials initial guess for electronic structure calculations in Gaussian basis sets, Journal of Chemical Physics 152 (14) (2020) 144105, https://doi.org/10.1063/5.0004046, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/5.0004046/13478079/144105_1_online.pdf.

## 第14章
### 后哈特里-福克方法 I：全组态相互作用

尽管哈特里-福克方法解释了分子能量的主要部分，但它不足以研究化学性质和化学反应的特征。化学反应是由电子相关效应驱动的，这是量子化学的核心方面。已经开发了众多后哈特里-福克（后HF）方法来表征电子相关效应。

开发后HF方法的程序涉及各种技术挑战。后HF方法引入了多体波函数，这通常涉及大量参数。操作波函数可能导致密集的浮点运算。计算过程中生成的中间变量通常会消耗大量内存空间，有时还需要大量的磁盘空间进行存储。这导致了CPU核心、内存和磁盘之间的大量数据传输。数据存储结构和内存管理策略会极大地影响后HF方法程序的效率。如何高效利用计算机的浮点计算能力？如何有效地设计数据结构以最小化数据传输开销？这些是后HF方法开发中的关键方面。

组态相互作用（CI）是一种有效的后HF方法，用于描述电子相关效应。在其变体中，全组态相互作用（FCI）是最全面的形式，其中考虑了由给定轨道集生成的所有可能的电子组态（或行列式）。该方法提供了对电子相关最准确的描述。然而，由于波函数参数的大小随系统规模呈指数增长，其计算需求极高。

从编程角度来看，FCI呈现了后HF方法中遇到的许多典型技术挑战。它是展示如何利用各种技术优化程序的典型示例。

- FCI波函数中的参数数量巨大。只有使用稀疏矩阵算法才有可能求解FCI波函数。
- 将哈特里-福克算符应用于FCI波函数需要大量的浮点运算。
- 使用并行计算来加速FCI程序是有益的。并行计算的效率在很大程度上取决于程序的设计和实现。

• FCI方法会产生极其庞大的中间变量，这对内存管理效率构成了挑战。

本章我们将运用第9章讨论的性能分析和代码优化技术。此外，还将演示如何利用第10章开发的流水线执行器，有效地并行化依赖计算任务。

### 14.1 全组态相互作用理论

在组态相互作用（CI）方法中，电子波函数被表示为斯莱特行列式（也称为组态）的线性组合：

$|\Psi\rangle = \sum_I C_I |\Phi_I\rangle$。 (14.1)

斯莱特行列式 $|\Phi\rangle$ 表示电子在特定轨道上的占据情况。展开系数 $\mathbf{C}$ 通过CI能量的变分优化获得，由本征值方程描述：

$\mathbf{HC} = \mathbf{CE}$， (14.2)

其中哈密顿矩阵的元素为

$H_{IJ} = \langle \Phi_I | \hat{H} | \Phi_J \rangle$。 (14.3)

FCI方法要求在波函数展开中包含所有行列式。在非相对论计算中，$\alpha$ 自旋和 $\beta$ 自旋的电子数是守恒的。对于一个具有 $n$ 个空间轨道和 $k_\alpha + k_\beta$ 个电子的系统，FCI波函数包含 $\binom{n}{k_\alpha}\binom{n}{k_\beta}$ 个行列式。每个行列式可以表示为 $\alpha$ 和 $\beta$ 自旋电子组态的乘积：

$|\Phi_I\rangle = |I_\alpha I_\beta\rangle = \hat{I}_\alpha \hat{I}_\beta |\text{vacuum}\rangle$。 (14.4)

$I_\alpha$ 和 $I_\beta$ 分别表示 $\alpha$ 和 $\beta$ 电子的产生算符组态：

$I_\alpha = \hat{a}_{i_{1\alpha}}^\dagger \hat{a}_{i_{2\alpha}}^\dagger \cdots$， (14.5)
$I_\beta = \hat{a}_{i_{1\beta}}^\dagger \hat{a}_{i_{2\beta}}^\dagger \cdots$。 (14.6)

在许多语境中，$I_\alpha$ 和 $I_\beta$ 分别被称为 $\alpha$ 和 $\beta$ 串。

由于行列式数量呈指数增长，FCI方法仅适用于相对较小的系统。考虑一个具有20个空间轨道、包含10个alpha电子和10个beta电子的半满波函数。FCI展开将包含大约 $\binom{20}{10}^2 \approx 340$ 亿个行列式。以双精度存储此波函数大约需要250 GB的空间。这一要求已接近FCI方法的实际应用上限。

尽管如此，FCI程序的实现是展示如何运用Python编程技术处理实际量子化学问题的一个良好范例。FCI程序的开发涉及多项实用技术，例如：

- 如何在不完全构建整个大矩阵的情况下计算其部分本征值。
- 如何通过将问题重构为张量收缩问题来最大化浮点运算。
- 如何优化内存效率和性能。
- 如何利用并行化来加速计算。

### 14.2 串表示法

为了表示行列式的 $\alpha$ 和 $\beta$ 串，我们使用 `String` 类来存储其产生算符的索引。`String` 类类似于第9章第9.7.3节中的 `Determinant` 类。此外，我们在 `String` 类中实现了 `__hash__` 和 `__eq__` 方法。这些方法使得 `String` 对象可以用作字典的键。本章稍后将利用此功能来简化地址计算。

```python
class String:
    def __init__(self, occupied_orbitals: List):
        self.occupied_orbitals = set(occupied_orbitals)

    def __repr__(self):
        return f'Det[{self.occupied_orbitals}]'

    @classmethod
    def vacuum(cls):
        return cls(set())

    @classmethod
    def fully_occupied(cls, n):
        return cls(set(range(n)))

    def add_occupancy(self, orbital_id):
        assert orbital_id not in self.occupied_orbitals
        return String(self.occupied_orbitals.union([orbital_id]))

    def __hash__(self):
        return hash(tuple(self.occupied_orbitals))

    def __eq__(self, other):
        return self.occupied_orbitals == other.occupied_orbitals

    def annihilate(self, orbital_id):
        '''应用湮灭算符。返回符号和一个新串。'''
        if orbital_id not in self.occupied_orbitals:
            return 0, String.vacuum()
        sign = (-1) ** sum(i > orbital_id for i in self.occupied_orbitals)
        return sign, String(self.occupied_orbitals.difference([orbital_id]))

    def create(self, orbital_id):
        '''应用产生算符。返回符号和一个新串。'''
        if orbital_id in self.occupied_orbitals:
            return 0., String.vacuum()
        sign = (-1) ** sum(i > orbital_id for i in self.occupied_orbitals)
        return sign, String(self.occupied_orbitals.union([orbital_id]))
```

当对 `String` 对象应用二次量子化算符时，可能产生正号或负号。在 `String` 表示法中，我们采用算符从低索引轨道向高索引轨道依次应用的约定，例如

$\hat{a}_{4\alpha}^\dagger \hat{a}_{3\alpha}^\dagger \hat{a}_{1\alpha}^\dagger |\text{vacuum}\rangle$。

要确定符号，我们只需统计索引大于目标轨道索引的算符数量。这个计数代表了应用二次量子化算符所需的置换次数，或者等价地说，符号翻转的次数。必要的符号翻转在 `annihilate` 和 `create` 方法中处理。

给定指定的轨道数和占据数，我们可以程序化地生成所有可能的CI串。这就是下面 `make_strings` 函数的功能，它与第9章介绍的 `dets` 函数基本相同。

```python
@lru_cache(200)
def make_strings(norb: int, noccupied: int):
    assert norb >= noccupied
    if norb == 0:
        return [String.vacuum()]
    elif noccupied == 0:
        return [String.vacuum()]
    elif norb == noccupied:
        return [String.fully_occupied(norb)]
    return (make_strings(norb-1, noccupied) +
            [s.add_occupancy(norb-1)
             for s in make_strings(norb-1, noccupied-1)])
```

### 14.3 戴维森对角化

通常，FCI方法只需要计算哈密顿量的最低几个本征态，对应于基态波函数和低激发态。在量子化学中，戴维森对角化算法 [1,2] 用于计算最低本征值和本征向量。

给定一组基向量 $\{v_0, v_1, \dots, v_{n-1}\}$，我们可以将矩阵 $A$ 和本征向量 $x$ 表示如下：

$$Ax = \lambda x, \quad (14.7)$$
$$h_{ij} = v_i^\dagger A v_j, \quad (14.8)$$
$$x = \sum_i c_i v_i. \quad (14.9)$$

本征值问题被简化为一个可以高效求解的更小问题：

$$\mathbf{h} \mathbf{c} = \mathbf{e} \mathbf{c}. \quad (14.10)$$

对于一个近似本征向量 $x$，可以为最低本征值 $e_0$ 构造一个残差：

$$\sigma = Ax - e_0 x = \sum_i (A v_i - e_0 v_i) c_{i0}. \quad (14.11)$$

为了最小化矩阵-向量乘法的计算开销，残差是使用预先计算的乘积 $A v_i$ 构造的。然后，此残差用于生成一个新的基向量：

$$v_n = \frac{\sigma}{\theta - \text{diag}(A)}, \quad (14.12)$$

其中 $\text{diag}(A)$ 表示矩阵 $A$ 的对角元素。

戴维森迭代从一个初始猜测 $v_0$ 开始，并采用上述步骤来精化子空间基向量，直到残差（如公式 (14.11) 所定义）小于所需的收敛阈值。以下是针对实对称矩阵最低本征值的简化实现：

```python
def davidson(A, A_diag, x0=None, tol=1e-5, maxiter=50, space=15):
    def precond(r, e):
        return r / (A_diag - e)
```

## 618 第14章 后哈特里-福克方法 I：完全组态相互作用

```python
# 初始猜测
if x0 is None:
    x0 = 1. / (A_diag - A_diag.argmin() + 1e-2)
x0 = x0 / np.linalg.norm(x0)

vs = []
hv = []
h = np.empty((space, space))

for cycle in range(maxiter):
    vs.append(x0)
    hv.append(A(x0))
    n = len(vs)
    for i in range(n):
        h[i,n-1] = np.dot(vs[i], hv[n-1])
        h[n-1,i] = h[i,n-1].conj()

    e, c = np.linalg.eigh(h[:n,:n])
    e0 = e[0]
    c0 = c[:,0]

    x = np.zeros_like(x0)
    for i, ci in enumerate(c0):
        x += vs[i] * ci
    residual = -e0 * x
    for i, ci in enumerate(c0):
        residual += hv[i] * ci
    norm = np.linalg.norm(residual)
    print(f'davidson [cycle=] [e0=] residual={norm:.5g}')
    if norm < tol:
        break

    if len(vs) >= space:
        # 重新启动计算，使用最后一个x作为初始猜测
        x0, vs, hv = x, [], []
        continue

    x0 = precond(residual, e0)
    # 正交化基组
    for v in vs:
        x0 -= v * np.dot(v, x0)
    norm = np.linalg.norm(x0)
    assert norm < 1e-10, '线性相关的基向量'
    x0 /= norm
else:
    raise RuntimeError('davidson未收敛')

return e0, x
```

在迭代过程中，新的基向量在被添加到子空间之前，必须与现有的基向量进行正交化。如果没有这个正交化步骤，子空间的本征值问题将变成一个广义本征值问题，

$$Hc = Sce.$$ (14.13)

尽管使用非正交基向量的广义本征值问题理论上应给出与原始问题相同的本征值，但实际经验表明，非正交基向量往往会引入更多的误差和数值问题。

请注意参数`space`，它限制了子空间的大小。当子空间大小达到此限制时，本征值求解器会清空子空间并重新开始对角化迭代。这种策略不仅减少了基向量和$A(x)$向量的存储需求，还有助于控制数值误差。

残差向量是两个大数值向量之间的差。在对角化迭代过程中，残差的大小通常会减小。因此，迭代过程会累积显著的数值误差。通过每10到15次迭代重新启动一次，程序可以有效地减少这些数值误差[3]。这种重新启动机制对于在量子化学应用中保持精度至关重要。`scipy.sparse.linalg`模块提供的本征值求解器不具备重新启动功能。这就是为什么在量子化学软件中我们需要使用自定义对角化程序的原因之一。

为了对FCI哈密顿量进行Davidson对角化，我们需要一个函数来计算哈密顿量与CI系数之间的矩阵-向量乘积 $\sigma = \mathbf{H}c$：

```python
def matvec(x):
    return compute_hc(h1, eri, x, norb, nelec_a, nelec_b)
```

参数`h1`是一电子积分矩阵，`eri`是二电子积分张量。其他参数包括轨道数`norb`、$\alpha$串中的算符数（`nelec_a`）和$\beta$串中的算符数（`nelec_b`）。`compute_hc`是FCI方法中计算量最大的部分。它可以使用高效的高维张量收缩算法来计算，这将在第14.4节中讨论。

Davidson算法所需的另一个参数是哈密顿量的对角元素。这些元素可以使用Slater-Condon规则[4]来计算。

$$\langle I_{\alpha} I_{\beta} | H | I_{\alpha} I_{\beta} \rangle = \sum_{i \in \{I_{\alpha}, I_{\beta}\}} h_{ii} + \frac{1}{2} \sum_{ij \in \{I_{\alpha}, I_{\beta}\}} (ii|jj) - \frac{1}{2} \sum_{ij \in I_{\alpha}} (ij|ji) - \frac{1}{2} \sum_{ij \in I_{\beta}} (ij|ji).$$

得益于NumPy的花式索引功能，计算对角元素的程序实现起来非常直接。

```python
def make_hdiag(h1, eri, norb, nelec_a, nelec_b):
    occs_a = make_strings(norb, nelec_a).occupied_orbitals
    occs_b = make_strings(norb, nelec_b).occupied_orbitals
    eri = ao2mo.restore(1, eri, norb)
    diagj = np.einsum('iijj->ij', eri)
    diagk = np.einsum('ijji->ij', eri)
    hdiag = []
    for aocc in occs_a:
        for bocc in occs_b:
            e1 = h1[aocc,aocc].sum() + h1[bocc,bocc].sum()
            e2 = (diagj[aocc][:,aocc].sum() + diagj[aocc][:,bocc].sum() +
                  diagj[bocc][:,aocc].sum() + diagj[bocc][:,bocc].sum() -
                  diagk[aocc][:,aocc].sum() - diagk[bocc][:,bocc].sum())
            hdiag.append(e1 + e2*.5)
    return np.array(hdiag)
```

用于求解基态FCI波函数的`FCI_solve`函数可以实现如下：

```python
def FCI_solve(h1, eri, norb, nelec_a, nelec_b, x0=None):
    # 矩阵-向量乘积
    def matvec(x):
        hc = compute_hc(h1, eri, x, norb, nelec_a, nelec_b)
        return hc.ravel()

    # 对角元素
    h_diag = make_hdiag(h1, eri, norb, nelec_a, nelec_b)

    e, wfn = davidson(matvec, h_diag, x0=x0)
    return e, wfn
```

实际上，Davidson对角化程序通常比上面提供的示例复杂得多。必须考虑额外的技术细节。我们不会在本书中为每个技术方面提供代码示例。下面简要讨论一些关键技术点。

## 初始猜测的对称性

Davidson对角化可能并不总是能给出最低的本征态，特别是在具有自旋对称性或高阶点群对称性的系统中。对角化过程只能为特定的对称子空间产生最低的本征态，该子空间与初始猜测的对称性相关。哈密顿量矩阵通常是一个全对称算符。如果初始猜测被限制在特定的对称子空间中，基组生成代码只能产生限制在该子空间中的基向量。这是Davidson对角化在量子化学应用中最常见的问题之一。

因此，在Davidson迭代求解器中，构建具有所需对称性的适当初始猜测至关重要。如果最低本征态的对称性未知，一个实用的策略是求解问题的多个本征值。这种方法增加了捕获正确对称子空间的可能性，从而增强了Davidson对角化程序在寻找最低本征态方面的有效性。

## 预处理中的奇异性

公式(14.12)中预处理器的分母由矩阵A的对角元素与近似本征值之间的差组成。这个差值可能变得非常小（小于10⁻⁶），这可能导致预处理器中的奇异性或数值误差。

确保预处理器生成的基向量具有适当的缩放非常重要。基向量中的大数值可能会悄无声息地引入数值不稳定性。为了避免数值问题，必须过滤掉预处理器中的奇异（或过大）元素。

## 多个本征态

Davidson对角化可用于计算本征值谱低端的多个本征态。在Davidson迭代期间，使用多个特征向量候选来生成新的基向量。然而，这些特征向量可能不会以相同的速率收敛。常见的情况是，一些本征态已经收敛，而另一些则没有。如果程序继续使用已收敛的特征向量生成基向量，可能会向基空间引入误差，并可能导致求解器中的数值不稳定。在这种情况下，我们需要对已收敛的本征态进行特殊处理，例如：

- 将已收敛的本征态排除在基组生成之外。新生成的基向量可以被构造为与已收敛的本征态正交。通过这样做，生成的基向量将只能改进未收敛的本征态。

## 第14章 后哈特里-福克方法 I：完全组态相互作用

在收敛的本征态上添加惩罚项。当应用矩阵-向量运算 $A(x)$ 时，该方法为已收敛的本征向量 $t$ 引入了一个惩罚项 $s$

$$Ax + \sum_{i} st_i(t_i \cdot x). \quad (14.15)$$

未收敛的本征向量（即当前的低能态）将在后续迭代中逐步改进。

求解多个本征态的过程可能会遇到各种额外问题，例如：

-   本征态的顺序在不同迭代中可能发生变化，这给识别已收敛的本征态带来了挑战。
-   某些态可能在不同迭代中在收敛阈值附近波动，难以确定其收敛状态。
-   较高的本征态不具有变分性质，其收敛性在很大程度上依赖于较低本征态的准确性。

在这些情况下，仅仅改进程序实现可能无法解决所有问题。我们可能需要采用各种策略来有效处理本征值问题。例如，我们可以计算更多的本征态，但只选择其中能量最低的几个。或者，我们可以适当放宽那些难以收敛的本征态的收敛标准。

## 非厄米矩阵

尽管戴维森对角化算法最初是为对称矩阵开发的，但通过少量修改，它也可以适用于对角化非厄米矩阵。然而，对于非厄米矩阵，对角化过程往往收敛得更慢。

非厄米矩阵具有不同的左本征向量和右本征向量。因此，与这些本征向量相关的残差也不同。所以，由左残差和右残差生成的基向量必须被纳入同一个子空间中。换句话说，为左本征态使用一个子空间，而为右本征态使用另一个子空间是不合适的。为左、右本征态使用独立的子空间会导致收敛问题。

此外，对角化非厄米矩阵可能导致复数本征值。在某些情况下，尽管期望的解本征值是实数，但由于基子空间的不完整性，迭代过程中的中间本征值可能会表现出虚部。某些本征向量，如果其本征值显示出相当小的虚部，可以保留在子空间中。

### 14.4 直接组态相互作用算法

无自旋的二次量子化哈密顿量可以表示为 [5]

$$\hat{H} = \sum_{pq} h_{pq} \hat{E}_{pq} + \frac{1}{2} \sum_{pqrs} (pq|rs) (\hat{E}_{pq} \hat{E}_{rs} - \delta_{rq} \hat{E}_{ps}), \quad (14.16)$$

其中

$$\hat{E}_{pq} = \hat{a}_{p\alpha}^\dagger \hat{a}_{q\alpha} + \hat{a}_{p\beta}^\dagger \hat{a}_{q\beta}. \quad (14.17)$$

矩阵元为

$$H_{I_\alpha I_\beta, J_\alpha J_\beta} = \sum_{pq} \tilde{h}_{pq} \langle I_\alpha I_\beta | \hat{E}_{pq} | J_\alpha J_\beta \rangle + \frac{1}{2} \sum_{pqrs} (pq|rs) \langle I_\alpha I_\beta | \hat{E}_{pq} \hat{E}_{rs} | J_\alpha J_\beta \rangle, \quad (14.18)$$

其中 $\tilde{h}$ 是修饰的单电子算符

$$\tilde{h}_{pq} = h_{pq} - \frac{1}{2} \sum_r (pr|rq). \quad (14.19)$$

请注意，这个单电子算符与福克算符无关。对指标 $r$ 的求和涉及所有轨道。

给定粒子数算符

$$\hat{N} = \sum_p \hat{E}_{pp} = \sum_{pq} \hat{E}_{pq} \delta_{pq}, \quad (14.20)$$

我们可以在行列式基中构造一个对角矩阵

$$\sum_{pq} \langle I_\alpha I_\beta | \hat{E}_{pq} \delta_{pq} | J_\alpha J_\beta \rangle = N_{elec} \delta_{I_\alpha J_\alpha} \delta_{I_\beta J_\beta}. \quad (14.21)$$

利用这个对角矩阵，我们将哈密顿量的单电子部分整合到双电子积分中，从而简化哈密顿量矩阵：

$$H_{I_\alpha I_\beta, J_\alpha J_\beta} = \sum_{pqrs} V_{pqrs} \langle I_\alpha I_\beta | \hat{E}_{pq} \hat{E}_{rs} | J_\alpha J_\beta \rangle, \quad (14.22)$$

$$V_{pqrs} = \frac{1}{2} (pq|rs) + \frac{1}{2N_{elec}} (\delta_{rs} \tilde{h}_{pq} + \delta_{pq} \tilde{h}_{rs}). \quad (14.23)$$

通过在 $\hat{E}_{pq}$ 和 $\hat{E}_{rs}$ 之间插入单位算符的分解，哈密顿量矩阵被分解为一个张量缩并

$$H_{I_\alpha I_\beta, J_\alpha J_\beta} = \sum_{pqrs, K_\alpha, K_\beta} E_{pq, I_\alpha I_\beta K_\alpha K_\beta} V_{pqrs} E_{rs, K_\alpha K_\beta J_\alpha J_\beta}. \quad (14.24)$$

$E$ 张量定义为

$$E_{pq,I_{\alpha}J_{\alpha}I_{\beta}J_{\beta}} = \langle I_{\alpha}I_{\beta}|\hat{E}_{pq}|J_{\alpha}J_{\beta}\rangle = E^{\alpha}_{pq,I_{\alpha}J_{\alpha}}\delta_{I_{\beta}J_{\beta}} + E^{\beta}_{pq,I_{\beta}J_{\beta}}\delta_{I_{\alpha}J_{\alpha}}, \quad (14.25)$$

$$E^{\alpha}_{pq,I_{\alpha}J_{\alpha}} = \langle I_{\alpha}|\hat{a}^{\dagger}_{p\alpha}\hat{a}_{q\alpha}|J_{\alpha}\rangle. \quad (14.26)$$

$E$ 张量的元素只有三种可能的值：0、+1 和 -1。我们可以使用二次量子化的代数来确定它们的值，如下方的代码示例所示。

```python
def Etensor_value(create_p: int, annihilate_q: int,
                 strI: String, strJ: String):
    '''The value of <stringI|p^\dagger q|stringJ>'''
    sign1, strK1 = strJ.annihilate(annihilate_q)
    sign2, strK2 = strK1.create(create_p)
    if strK2 == strI:
        return sign1 * sign2
    else:
        return 0

def make_Etensor(norb, nelec):
    strings = make_strings(norb, nelec)
    na = len(strings)
    Et = np.zeros((norb,norb,na,na))
    for p in range(norb):
        for q in range(norb):
            for i, strI in enumerate(strings):
                for j, strJ in enumerate(strings):
                    Et[p,q,i,j] = Etensor_value(p, q, strI, strJ)
    return Et
```

根据公式 (14.4) 中行列式的结构，我们可以将完全组态相互作用波函数系数构造成一个矩阵 $C_{J_{\alpha}J_{\beta}}$。该矩阵的行和列分别对应于 $\alpha$ 和 $\beta$ 串。矩阵-向量乘积 $\mathbf{HC}$ 可以分解为三个张量缩并步骤：

$$D_{rs,K_{\alpha}K_{\beta}} = \sum_{J_{\alpha}} E^{\alpha}_{rs,K_{\alpha}J_{\alpha}}C_{J_{\alpha}K_{\beta}} + \sum_{J_{\beta}} E^{\beta}_{rs,K_{\beta}J_{\beta}}C_{K_{\alpha}J_{\beta}}, \quad (14.27)$$

$$G_{pq,K_{\alpha}K_{\beta}} = \sum_{pqrs} V_{pqrs}D_{rs,K_{\alpha}K_{\beta}}, \quad (14.28)$$

$$(\mathbf{HC})_{I_{\alpha}I_{\beta}} = \sigma_{I_{\alpha}I_{\beta}} = \sum_{pq,K_{\alpha}} E^{\alpha}_{pq,I_{\alpha}K_{\alpha}}G_{pq,K_{\alpha}I_{\beta}} + \sum_{pq,K_{\beta}} E^{\beta}_{pq,I_{\beta}K_{\beta}}G_{pq,I_{\alpha}K_{\beta}}. \quad (14.29)$$

这些张量缩并可以使用 `einsum` 函数快速实现。

```python
def compute_hc(h1, eri, fciwfn, norb, nelec_a, nelec_b):
    Etensor_a = make_Etensor(norb, nelec_a)
    Etensor_b = make_Etensor(norb, nelec_b)

    d = einsum('pqKI,IJ->pqKJ', Etensor_a, fciwfn, optimize=True)
    d += einsum('pqKJ,IJ->pqIK', Etensor_b, fciwfn, optimize=True)

    v = merge_h1_eri(h1, eri, nelec_a + nelec_b)
    g = einsum('pqrs,rsIJ->pqIJ', v, d)

    sigma = einsum('pqKI,pqIJ->KJ', Etensor_a, g, optimize=True)
    sigma += einsum('pqKJ,pqIJ->IK', Etensor_b, g, optimize=True)
    return sigma
```

### 14.5 优化张量缩并

公式 (14.27) 和 (14.29) 涉及计算密集的张量缩并。然而，这些公式中的 $E$ 张量非常稀疏。这种稀疏性可以被利用来降低计算成本。

$E$ 张量的非零元素可以高效地存储在一个查找表中：

-   每个串对应查找表的一个条目。
-   表的每个条目存储若干个四元组 $(p, q, \text{地址}, \text{值})$。给定表条目 $J_{\alpha}$，这个四元组代表轨道索引 $p, q$，串 $I_{\alpha}$ 的地址，以及 $E^{\alpha}_{pq, I_{\alpha} J_{\alpha}}$ 中张量元素的值。

以下代码演示了如何构建查找表：

```python
def make_Elt(norb, nelec):
    '''The lookup table for non-zero elements of E tensor'''
    strings = make_strings(norb, nelec)
    # To setup the map from string to address,
    # __hash__ and __eq__ methods must be created for String object.
    strings_address = {s: i for i, s in enumerate(strings)}
    Elt = []
    for k, strI in enumerate(strings):
        table_k = []
        occs = strI.occupied_orbitals
        uoccs = [p for p in range(norb) if p not in occs]
        for q in occs:
            sign1, strK1 = strI.annihilate(q)
            for p in uoccs:
                sign2, strJ = strK1.create(p)
```

## 626 第14章 后Hartree-Fock方法 I：完全组态相互作用

```python
# 将 a^\dagger_p a_q 作用于 strI 的地址，得到
# 输出字符串 (strJ) 的地址
table_k.append([p, q, strings_address[strJ], sign1*sign2])
for p in occs:
    table_k.append([p, p, k, 1])
Elt.append(table_k)
return Elt
```

为了简化 `String` 对象与其在CI系数矩阵中对应地址之间的转换，我们采用一个字典来索引字符串并计算其地址。

通过使用查找表，我们消除了 $E$ 张量以及与 $E$ 张量相关的所有张量缩并。因此，我们实现了 **HC** 的优化实现：

```python
def compute_hc(h1, eri, fciwfn, norb, nelec_a, nelec_b):
    Elt_a = make_Elt(norb, nelec_a)
    Elt_b = make_Elt(norb, nelec_b)
    na = len(Elt_a)
    nb = len(Elt_b)

    d = np.zeros((norb,norb,na,nb))
    for I, tab in enumerate(Elt_a):
        for a, i, J, sign in tab:
            d[a,i,J] += sign * fciwfn[I]
    for I, tab in enumerate(Elt_b):
        for a, i, J, sign in tab:
            d[a,i,:,J] += sign * fciwfn[:,I]

    v = absorb_h1(h1, eri, nelec_a + nelec_b)
    g = einsum('pqrs,rsIJ->pqIJ', v, d)

    sigma = np.zeros_like(fciwfn)
    for I, tab in enumerate(Elt_a):
        for a, i, J, sign in tab:
            sigma[J] += sign * g[a,i,I]
    for I, tab in enumerate(Elt_b):
        for a, i, J, sign in tab:
            sigma[:,J] += sign * g[a,i,:,I]
    return sigma
```

在此函数中，调用 `make_Elt` 是一个主要的性能瓶颈。`make_Elt` 中最耗时的操作包括确定 $\hat{a}^\dagger_p \hat{a}_q$ 的符号以及对生成字符串进行地址查找。为了提高此函数的效率，我们采用以下优化措施：

- 将 String 对象转换为二进制表示。此优化可以加速字典中的查找速度。
- 缓存每个二次量子化算符的符号。这使得我们可以利用缓存的符号快速计算算符对 $\hat{a}_p^\dagger \hat{a}_q$ 的符号。当 $p > q$ 时，$\hat{a}_p^\dagger$ 和 $\hat{a}_p$ 需要交换的轨道数与缓存中的情况相同。当 $p < q$ 时，由于 $\hat{a}_q$ 的作用移除了一个轨道，这会影响 $\hat{a}_p^\dagger$，因此需要额外的负号。

优化后的 `make_Elt` 函数实现如下：

```python
def as_bin(occupied_orbitals):
    binstr = 0
    for i in occupied_orbitals:
        binstr |= (1 << i)
    return binstr

def make_Elt(norb, nelec):
    '''E张量非零元素的查找表'''
    strings = make_strings(norb, nelec)
    strings_address = {as_bin(s): i for i, s in enumerate(strings)}

    Elt = []
    for k, binI in enumerate(bin_strings):
        table_k = []
        occs = []
        uoccs = []
        sign_cache = []
        sign = 1
        for i in reversed(range(norb)):
            sign_cache.append(sign)
            if (1 << i) & binI:
                occs.append(i)
                sign = -sign
            else:
                uoccs.append(i)
        sign_cache = sign_cache[::-1]
        occs = occs[::-1]
        uoccs = uoccs[::-1]

        for p in occs:
            table_k.append([p, p, k, 1])
        for q, p in product(occs, uoccs):
            binJ = binI ^ (1 << q) ^ (1 << p)
            if p > q:
                sign = sign_cache[p] * sign_cache[q]
            else:
                sign = -sign_cache[p] * sign_cache[q]
            table_k.append([p, q, strings_address[binJ], sign])
        Elt.append(table_k)
    return np.array(Elt, dtype=int)
```

### 14.6 内存效率优化

第14.5节中的 `compute_hc` 函数分配了两个临时的4索引张量 `d` 和 `g`。这些临时变量消耗了大量的内存。例如，在一个具有14个轨道和 $7\alpha + 7\beta$ 个电子的系统中，FCI波函数包含 $\binom{14}{7}^2 = 11778624$ 个 `float64` 系数，占用约100 MB内存。程序运行时观察到的实际内存占用接近40 GB。主要贡献者是 `d` 张量和 `g` 张量，它们的规模均为 $\binom{14}{7}^2 \times 14^2 = 2.31 \times 10^9$。

为了减少内存使用，我们应该分块处理 `d` 张量和 `g` 张量。在此算法中，必须注意 `Elt` 查找表提供的地址，因为它可能超出分块 `d` 张量的边界。例如，在语句

```python
d[a,i,J] += sign * fciwfn[I]
```

中，任意索引 `J` 很可能不在当前 `d` 张量子块内。

由于 $E$ 张量的置换对称性：

$E_{pq,I_\alpha J_\alpha}^\alpha = E_{qp,J_\alpha I_\alpha}^\alpha$, (14.30)

语句

```python
d[a,i,J] += sign * fciwfn[I]
```

和语句

```python
d[i,a,I] += sign * fciwfn[J]
```

将产生相同的中间 `d` 张量。因此，我们可以将 `compute_hc` 函数改为分块实现：

```python
@numba.njit
def _compute_hc(v, fciwfn, norb, Elt, blocksize=60):
    Elt_a, Elt_b = Elt
    na, nb = fciwfn.shape
    sigma = np.zeros_like(fciwfn)

    for Ka0 in range(0, na, blocksize):
        ma = min(na - Ka0, blocksize)
        Ka1 = Ka0 + ma
        for Kb0 in range(0, nb, blocksize):
            mb = min(nb - Kb0, blocksize)
            Kb1 = Kb0 + mb
            d = np.zeros((norb,norb,ma,mb))

            for I, tab in enumerate(Elt_a[Ka0:Ka1]):
                for a, i, J, sign in tab:
                    for K in range(mb):
                        d[i,a,I,K] += sign * fciwfn[J,Kb0+K]
            for I, tab in enumerate(Elt_b[Kb0:Kb1]):
                for a, i, J, sign in tab:
                    for K in range(ma):
                        d[i,a,K,I] += sign * fciwfn[Ka0+K,J]

            g = v.dot(d.reshape(norb**2,-1)).reshape(norb,norb,ma,mb)

            for I, tab in enumerate(Elt_a[Ka0:Ka1]):
                for a, i, J, sign in tab:
                    for K in range(mb):
                        sigma[J,Kb0+K] += sign * g[a,i,I,K]
            for I, tab in enumerate(Elt_b[Kb0:Kb1]):
                for a, i, J, sign in tab:
                    for K in range(ma):
                        sigma[Ka0+K,J] += sign * g[a,i,K,I]
    return sigma

def compute_hc(h1, eri, fciwfn, norb, nelec_a, nelec_b, blocksize=60):
    Elt_a = make_Elt(norb, nelec_a)
    Elt_b = make_Elt(norb, nelec_b)
    v = absorb_h1(h1, eri, nelec_a + nelec_b).reshape(norb**2,-1)
    return _compute_hc(v, fciwfn, norb, (Elt_a, Elt_b), blocksize)
```

对于分块计算算法，这里有一个新问题：我们应该如何选择块大小？不同的块大小各有优势：

- 较大的块大小可以减少Python代码中各种操作的开销，并提高矩阵乘法的效率

```python
g = v.dot(d.reshape(norb**2,-1))
```

- 相对较小的块大小有利于内存管理。访问较小的数组发生缺页错误的可能性较低。
- 在考虑CPU缓存利用率时，可能需要根据缓存大小调整块大小。如果中间变量可以完全加载到CPU缓存中，这将显著提高计算效率。

`compute_hc` 函数中的另一个问题是在循环内部使用 `np.zeros` 函数为 `d` 张量创建缓冲区。此操作内存效率不高，因为它增加了内存分配的开销。此外，新分配的内存很可能指向未映射的虚拟内存，这可能导致更多的缺页错误和更高的缓存未命中概率。

为了解决这个问题，我们可以将内存分配操作移到循环外部，并让 `d` 张量作为缓冲区重用同一块内存。此外，我们可以向 `np.dot` 函数传递一个缓冲区，以重用矩阵乘法输出的内存。在调用 `np.dot` 函数后，我们交换 `d` 张量和 `g` 张量的缓冲区。这允许程序在处理下一个块时使用 `g` 缓冲区。由于 `g` 张量的内存保持热状态，这可以提高处理下一个块时的缓存命中率。

```python
@numba.njit
def _compute_hc(v, fciwfn, norb, Elt, blocksize=60):
    Elt_a, Elt_b = Elt
    na, nb = fciwfn.shape
    sigma = np.zeros_like(fciwfn)
    d_buf = np.empty(norb**2*blocksize**2)
    g_buf = np.empty(norb**2*blocksize**2)

    for Ka0 in range(0, na, blocksize):
        ma = min(na - Ka0, blocksize)
        Ka1 = Ka0 + ma
        for Kb0 in range(0, nb, blocksize):
            mb = min(nb - Kb0, blocksize)
            Kb1 = Kb0 + mb
            d = d_buf[:norb*norb*ma*mb].reshape(norb,norb,ma,mb)
            d[:] = 0.

            ...

            g = g_buf[:norb*norb*ma*mb].reshape(norb*norb,ma*mb)
            g = np.dot(v, d.reshape(norb**2,-1), out=g)
            g = g.reshape(norb,norb,ma,mb)
            d_buf, g_buf = g_buf, d_buf

            ...
```

![](img/74e895dd743e9154cc4757af34beb267_636_0.png)

**图 14.1**
14个轨道和 $7\alpha + 7\beta$ 个电子的FCI `compute_hc` 性能。

我们测试了在14个轨道和 $7\alpha + 7\beta$ 个电子的系统中，使用不同块大小时 `compute_hc` 函数的性能。该测试包括了使用 `np.zeros` 分配器的直接实现与内存访问优化版本（标记为 `np.empty`）之间的比较。结果显示在图14.1中。

该测试清楚地展示了不同块大小对性能的影响。通常，较小的块大小比大的块大小产生更好的性能，这表明内存管理在性能方面比Python解释执行的开销扮演着更重要的角色。对于 `np.empty` 分配器，当块大小约为40时，性能达到最佳。

测试平台的每个CPU核心具有1 MB的L2缓存，所有CPU核心共享一个20 MB的L3缓存。对于这个14轨道系统，为了将 $d$ 张量和 $g$ 张量都容纳在L2缓存中，块大小不应超过18，因为

$$14^2 \times 18^2 \times 2 \times 8 \text{ B} \approx 0.97 \text{ MB}.$$

关于L3缓存，最大块大小可以选择大约80：

$$14^2 \times 80^2 \times 2 \times 8 \text{ B} \approx 19.14 \text{ MB}.$$

然而，将块大小设置为16以适应L2缓存可能会导致性能更差。这是因为在此大小下，问题被分解为46000个块，从而导致Python字节码解释产生显著的开销。

对于较大的块大小，`np.empty` 分配器的性能明显快于 `np.zeros` 版本。当块大小为20时，两种实现之间的差异很小。然而，当块大小增加到40时，内存优化版本的速度几乎是 `np.zeros` 版本的两倍。为什么优化内存管理会导致如此显著的差异？为了理解这一点，让我们使用 `perf` 分析器来检查当块大小设置为40时内存效率优化的效果。

`np.zeros` 版本的性能分析输出如下：

```
$ perf python fci_zeros_allocator.py
...
        8,681,115      page-faults            #    0.245 M/sec
   109,270,271,406    cycles                 #    3.083 GHz
   187,988,136,856    instructions           #    1.72  insn per cycle
    11,589,167,229    branches               #  326.946 M/sec
       97,273,047     branch-misses          #    0.84% of all branches

    35.466817095 seconds time elapsed

    25.798432000 seconds user
     9.648909000 seconds sys
```

优化内存效率后，分析输出如下：

```
$ perf python fci_empty_allocator.py
...
           62,376     page-faults            #    0.003 M/sec
    65,411,436,911    cycles                 #    3.065 GHz
   153,148,554,394    instructions           #    2.34  insn per cycle
     5,683,433,297    branches               #  266.341 M/sec
        69,155,915     branch-misses          #    1.22% of all branches

    21.360130211 seconds time elapsed

    21.199824000 seconds user
     0.139998000 seconds sys
```

两个版本之间最显著的差异是页面错误的数量。在通过 `np.zeros` 急切分配新数组的版本中，有870万次次要页面错误。每次次要页面错误在内核空间中处理大约需要一微秒。因此，超过9秒（`sys` 时间）花费在内核空间来管理内存页面相关操作。此外，两个版本之间的用户时间相差近4.5秒。这种差异主要反映了新分配内存导致的CPU缓存未命中的影响。

我们可以根据系统大小进行快速估算，以确定页面错误的来源。新分配的d张量和g张量的总数为

$$2 \times \left(\binom{14}{7}/40\right)^2 \approx 14792.$$

每个d张量或g张量占用

$$14^2 \times 40^2 \times 8 \text{ B} = 2450 \text{ KB}.$$

对于这种大小的数组，内存分配器使用4 KB的内存页面。计算过程中请求的4 KB页面总数为

$$14792 \times 2450/4 \approx 9 \text{ million}.$$

这个计算结果与870万次次要页面错误精确匹配。

### 14.7 并行计算

`compute_hc` 函数表现出较低的并行效率，如图14.2所示。当使用8个线程时，加速比甚至小于2。不难找出并行效率差的原因。在 `compute_hc` 函数内部，`np.dot` 函数是唯一利用并行化的操作（通过底层的BLAS库），而其余操作并未并行化。串行代码很快成为计算时间的主导因素，抵消了并行化的好处。

为了提高并行效率，一种方法是使用自动线程并行化技术（例如Cython `prange` 函数提供的OpenMP线程或Numba `prange` 函数提供的Numba线程）来并行化串行代码中的for循环迭代。在应用自动线程并行化之前，让我们进一步分析 `compute_hc` 函数，以确定合适的并行化方案。

对于第14.6节中实现的代码，外层循环的并行化具有挑战性，例如循环

```
for Kb0 in range(0, nb, blocksize)

or

for Ka0 in range(0, na, blocksize)
```

这是因为这些循环内部调用的 `np.dot` 函数也可以生成线程，从而导致嵌套线程。嵌套线程可能会过度占用CPU资源，并显著增加上下文切换的开销。

# 634 第14章 后哈特里-福克 I：全组态相互作用

![](img/74e895dd743e9154cc4757af34beb267_639_0.png)

**图 14.2**
各种FCI实现中矩阵-向量乘法的加速比。

为了实现外层循环的线程并行化，一个解决方案是使用不同的线程控制器来分别管理不同的代码块。例如，`np.dot` 函数通常依赖于BLAS库提供的特定线程控制器。某些环境变量，如 `OPENBLAS_NUM_THREADS`、`MKL_NUM_THREADS`，可用于控制BLAS库的线程。对于OpenMP和Numba线程，可以配置环境变量 `OMP_NUM_THREADS` 和 `NUMBA_NUM_THREADS` 来管理线程。请注意，大多数线程控制器默认会利用所有可用的CPU核心进行并行化，除非明确设置了特定的环境变量。为了解决线程管理的挑战，可以使用 `threadpoolctl` 库在代码中显式管理各种线程控制器的线程。

构建 `d` 张量和分发 `g` 张量的自动线程并行化面临不同的挑战。这种困难源于在某些操作中，不同的线程可能访问相同的内存地址。例如，在以下构建 `d` 张量的代码中，并行化索引 `I` 可能导致 `d` 张量的最后一个索引被多个线程访问。

```python
for I, tab in enumerate(Elt_b[Kb0:Kb1]):
    for a, i, J, sign in tab:
        for K in range(ma):
            d[i,a,K,I] += sign * fciwfn[Ka0+K,J]
```

即使没有竞争条件，通过不同的处理器访问连续的内存地址也可能导致不同CPU核心之间的 *伪缓存共享争用*。这会导致高缓存一致性开销，如第9章所述。

为了并行化 `d` 和 `g` 张量的代码，我们可以重构这两个张量以避免低效的内存访问模式。例如，通过交换轨道索引与 `String` 索引（将布局从 `d[i,a,K,I]` 更改为 `d[K,I,i,a]`），我们可以如下构建 `d` 张量：

```
for I, tab in enumerate(Elt_b[Kb0:Kb1]):
    for a, i, J, sign in tab:
        for K in range(ma):
            d[K,I,i,a] += sign * fciwfn[Ka0+K,J]    # (1)
```

这种修改将减少不同线程之间 *内存一致性* 问题的发生。然而，这种更改可能会略微降低CPU缓存的有效性，因为第(1)行中的赋值涉及非连续数据访问。

通过自动线程并行化，可以进一步优化 `compute_hc` 函数的效率。通过使用OpenMP提供的临界区和线程同步等特性，可以解决竞争条件并并行化更多循环。这减少了程序串行执行的部分，从而提高了并行性能。然而，这些特性只能通过OpenMP的C/C++级别API访问。FCI代码必须用C/C++编写，然后使用第8章描述的Python/C接口方法导入Python。这里，我们省略了用C/C++编写的代码的细节。

与自动线程并行化相比，我们可以使用流水线执行器（第10章第10.4节）来实现并行计算。为了将流水线执行器集成到 `compute_hc` 函数中，需要将 `compute_hc` 函数划分为三个不同的操作：`build_d`、`dot_v` 和 `assemble_g`。每个操作对应于公式(14.27)到(14.29)中概述的一个步骤。

```python
@numba.njit(nogil=True)
def build_d(task, fciwfn, norb, Elt):
    Ka0, Ka1, Kb0, Kb1 = task
    ma = Ka1 - Ka0
    mb = Kb1 - Kb0
    Elt_a, Elt_b = Elt
    d = np.zeros((norb, norb, ma, mb))
    for I, tab in enumerate(Elt_a[Ka0:Ka1]):
        for a, i, J, sign in tab:
            for K in range(mb):
                d[i,a,I,K] += sign * fciwfn[J,Kb0+K]
    for I, tab in enumerate(Elt_b[Kb0:Kb1]):
        for a, i, J, sign in tab:
            for K in range(ma):
                d[i,a,K,I] += sign * fciwfn[Ka0+K,J]
```

## 636 第14章 后哈特里-福克方法 I：完全组态相互作用

```python
return d, task # (1)

@numba.njit(nogil=True)
def dot_v(d_task, v):
    d, task = d_task
    norb, ma, mb = d.shape[1:]
    g = v.reshape(norb**2,-1).dot(d.reshape(norb**2,ma*mb))
    return g.reshape(norb,norb,ma,mb), task # (2)

def assemble_g(g_task, norb, Elt, sigma_pool):
    thread_id = threading.get_ident()
    if thread_id in sigma_pool:
        sigma = sigma_pool[thread_id]
    else:
        Elt_a, Elt_b = Elt
        na = len(Elt_a)
        nb = len(Elt_b)
        sigma = np.zeros((na, nb))
        sigma_pool[thread_id] = sigma # (3)
    _assemble_g(g_task, norb, Elt, sigma)

@numba.njit(nogil=True)
def _assemble_g(g_task, norb, Elt, sigma):
    g, task = g_task
    Ka0, Ka1, Kb0, Kb1 = task
    ma = Ka1 - Ka0
    mb = Kb1 - Kb0
    Elt_a, Elt_b = Elt
    for I, tab in enumerate(Elt_a[Ka0:Ka1]):
        for a, i, J, sign in tab:
            for K in range(mb):
                sigma[J,Kb0+K] += sign * g[a,i,I,K]
    for I, tab in enumerate(Elt_b[Kb0:Kb1]):
        for a, i, J, sign in tab:
            for K in range(ma):
                sigma[Ka0+K,J] += sign * g[a,i,K,I]
```

操作 `build_d`、`dot_v` 和 `assemble_g` 需要在流水线中按顺序执行。每个操作的输出作为下一个操作的输入。因此，除了返回每个操作的必要张量作为结果外，我们还输出当前作业的任务ID，如第(1)行和第(2)行所示。此任务ID用于确定在后续操作中处理哪个任务。

函数 `assemble_g` 需要访问输出变量 `sigma`。为避免线程间的竞争条件，为每个线程工作器分配了一个私有的 `sigma` 对象。这些对象被缓存在 `sigma_pool` 字典中，如第(3)行所示。流水线处理完成后，我们可以聚合每个线程的私有 `sigma` 对象以获得最终结果。

为了最小化数据传输的开销，我们在 `pipeline` 函数中使用了 `ThreadPoolExecutor`，这使我们能够在同一内存空间中共享每个操作的输出。然而，Python全局解释器锁（GIL）可能会严重影响线程并行化的效率。为缓解此问题，在Numba JIT编译器中启用了 `nogil=True` 选项，以移除每个编译函数的GIL。

优化后的 `compute_hc` 函数以完全不同的方式实现，如下所示：

```python
def create_tasks(na, nb, blocksize):
    for Ka0 in range(0, na, blocksize):
        Ka1 = min(na, Ka0 + blocksize)
        for Kb0 in range(0, nb, blocksize):
            Kb1 = min(nb, Kb0 + blocksize)
            yield Ka0, Ka1, Kb0, Kb1

def compute_hc(h1, eri, fciwfn, norb, nelec_a, nelec_b, blocksize=40,
              threads=2):
    from threadpoolctl import ThreadpoolController
    Elt_a = make_Elt(norb, nelec_a)
    Elt_b = make_Elt(norb, nelec_b)
    Elt = (Elt_a, Elt_b)
    v = merge_h1_eri(h1, eri, nelec_a + nelec_b).reshape(norb**2,-1)
    na = len(Elt_a)
    nb = len(Elt_b)
    tasks = create_tasks(na, nb, blocksize)

    sigma_pool = {}
    blas_cpus = (threads+1)//2                                          # (1)
    remaining_cores = threads - blas_cores
    with ThreadpoolController().limit(limits=blas_cpus, user_api='blas'):
        with ThreadPoolExecutor(max_workers=remaining_cpus) as q1:      # (2)
            with ThreadPoolExecutor(max_workers=1) as q2:               # (3)
                sigmas = pipeline([
                    (q1, build_d, (fciwfn, norb, Elt)),                 # (4)
                    (q2, dot_v, (v,)),                                  # (5)
                    (q1, assemble_g, (norb, Elt, sigma_pool)),          # (6)
                ], tasks, dynamic_scheduler)
    return sum(sigma_pool.values())
```

执行 `build_d`、`dot_v` 和 `assemble_g` 操作的计算成本各不相同。如何为每个操作合理分配资源，并在各种操作和任务之间实现平衡？经过一些实验和性能分析，我们观察到 `build_d` 和 `assemble_g` 消耗的总时间大致相当于 `dot_v`。因此，我们将一半可用线程分配给 `dot_v`，如第(1)行所示。`dot_v` 中的 `np.dot` 函数可以通过底层BLAS库并行执行。我们利用 `threadpoolctl` 库来限制 `np.dot` 可以使用的线程数。为避免嵌套多线程问题，我们将 `dot_v` 函数限制为仅使用一个线程，如第(3)行所示。`dot_v` 操作在此专用队列 q2 中执行，如第(5)行所示。剩余的线程分配给 `build_d` 和 `assemble_g`，如第(2)行所示。为了更有效地利用资源，`build_d` 和 `assemble_g` 共享同一个队列 q1，如第(4)行和第(6)行所示。

![](img/74e895dd743e9154cc4757af34beb267_643_0.png)

**图 14.3**
各种FCI `compute_hc` 实现的并行效率。

此版本为 `pipeline` 执行器调用了 `dynamic_scheduler`（见第10章）。其他作业调度器如 `df_warmup_scheduler` 也可以与流水线执行器一起使用。这些调度器在不同线程数下的性能如图14.3所示。

`compute_hc` 函数的流水线执行在8个线程时实现了约4倍的加速，对应约50%的并行效率。尽管此加速仍远未达到理想的并行效率，但与第14.6节中的常规实现相比，已显示出显著改进。

这些测试中一个有趣的观察是，随着使用更多线程，`df_warmup_scheduler` 变得比 `dynamic_scheduler` 更快。这是因为在 `dynamic_scheduler` 中，`build_d` 函数自由处理任务，并在任务队列中生成过多的 `d_tensor` 对象。这些 `d_tensor` 对象未被下游消费者 `dot_v` 函数及时消耗。在 `dot_v` 触发后续消费者 `assemble_g` 之前，`build_d` 生成的待处理任务已占用大量内存，影响了内存管理效率。

在 `df_warmup_scheduler` 的情况下，任务生产者在 `build_d` 操作创建几个初始任务后被阻塞。一旦 `dot_v` 函数消耗了 `build_d` 的一个输出，一个新的 `build_d` 任务就可以添加到任务队列中。`dot_v` 任务在为 `assemble_g` 操作生成初始任务后同样被阻塞。`build_d` 生成的任务队列大小被限制在一定数量的待处理任务内。在待处理任务被 `dot_v` 操作消耗之前，不会生成额外任务。此操作本身生成任务，然后被阻塞，直到任务被 `assemble_g` 函数消耗。因此，内存消耗受到限制，内存管理的开销也降至最低。

### 总结

求解完全组态相互作用（FCI）波函数需要使用Davidson对角化算法。Davidson求解器需要哈密顿量与FCI波函数之间的矩阵-向量运算。我们已经展示了如何实现和优化矩阵-向量函数。

矩阵-向量运算是FCI程序中要求最高的任务。此运算可以使用张量收缩来表述。一些张量是稀疏的。这一特性可用于降低张量收缩的计算成本。我们采用了动态规划、LRU缓存和查找表等技术来存储和索引稀疏张量的非零值。

FCI程序不仅计算密集，内存效率也是一个关键因素。为了提高内存效率，矩阵-向量函数中的张量收缩被重构为基于块的算法，从而产生多个较小块的张量操作。此优化减少了内存占用，降低了页面错误，并提高了CPU缓存利用率。

我们讨论的另一个挑战是FCI程序的并行执行。除了BLAS库中张量收缩的并行执行外，我们还可以利用Numba和Cython编译自动为某些for循环实现线程并行化。然而，一些计算问题没有适合自动线程并行化的循环。在这种情况下，可以使用我们在第10章开发的流水线执行器并行计算程序的不同组件。以FCI矩阵-向量运算为例，我们将矩阵-向量函数分解为三个独立的操作。这些操作对内存和CPU有不同的需求。然后我们测试了几种作业

## 640 第14章 后哈特里-福克方法 I：全组态相互作用

调度器与流水线执行器协同工作，以优化负载平衡、CPU利用率和内存占用。

### 参考文献

- [1] E.R. Davidson, 大型实对称矩阵最低几个特征值及相应特征向量的迭代计算，《计算物理杂志》17 (1) (1975) 87–94, https://doi.org/10.1016/0021-9991(75)90065-0, https://www.sciencedirect.com/science/article/pii/0021999175900650.
- [2] Y. Saad, 8. 预处理技术, pp. 193–218, https://epubs.siam.org/doi/pdf/10.1137/1.9781611970739.ch8, https://doi.org/10.1137/1.9781611970739.ch8, https://epubs.siam.org/doi/abs/10.1137/1.9781611970739.ch8.
- [3] Y. Saad, 7. 滤波与重启技术, pp. 163–191, https://epubs.siam.org/doi/pdf/10.1137/1.9781611970739.ch7, https://doi.org/10.1137/1.9781611970739.ch7, https://epubs.siam.org/doi/abs/10.1137/1.9781611970739.ch7.
- [4] A. Szabo, N.S. Ostlund, 《现代量子化学：高级电子结构理论导论》，第一版，Dover Publications, Inc., Mineola, 1996.
- [5] T. Helgaker, P. Jørgensen, J. Olsen, 组态相互作用理论, John Wiley & Sons, Ltd, 2000, 第11章, pp. 523–597, https://onlinelibrary.wiley.com/doi/pdf/10.1002/9781119019572.ch11, https://doi.org/10.1002/9781119019572.ch11, https://onlinelibrary.wiley.com/doi/abs/10.1002/9781119019572.ch11.

## 第15章 后哈特里-福克方法 II：耦合簇

耦合簇理论是一种非常成功的后哈特里-福克方法，用于描述电子关联效应。耦合簇计算的结果常被用作基准，以评估其他理论方法的准确性。尽管耦合簇理论中的方程很复杂，但得益于NumPy库和Python中各种张量收缩工具，开发一个包含单双激发（CCSD）的基本耦合簇程序是相当可行的。

从技术角度来看，耦合簇程序代表了一种典型的后哈特里-福克实现，需要使用各种技术来实现最佳性能。耦合簇程序中使用的技术与第14章讨论的全组态相互作用程序所使用的技术有很大不同。我们将以双激发耦合簇（CCD）程序为例，探讨耦合簇程序中使用的一些独特技术。我们将演示如何使用第10章介绍的互斥锁和条件变量，在异步执行期间保护共享资源。第5章的代码生成技术将被用于开发一个即时（JIT）编译器，该编译器编译CCD代码以实现数据预取功能。此外，我们将开发一种符号编程方法，自动推导耦合簇方程和程序，扩展第5章关于符号计算的讨论。

本章重点介绍适用于耦合簇程序的技术。我们将简要介绍耦合簇理论的基本公式和理论背景，但我们不打算深入探讨其理论框架。有几本优秀的教科书更详细地记录了耦合簇理论。读者可以参考Shavitt和Bartlett的著作《化学与物理中的多体方法，多体微扰理论与耦合簇理论》[1]，以及Crawford和Schaefer的介绍性文章《面向计算化学家的耦合簇理论导论》[2]。

低激发耦合簇方法，如CCSD、CCSD(T)（带微扰三重激发的CCSD）、CC2（二阶线性响应耦合簇）和EOM-CCSD（运动方程CCSD），是量子化学中的标准方法。如果你对这些耦合簇方法的Python实现感兴趣，也可以探索开源量子化学软件包PySCF [3]中的实现。这些方法的Python实现主要涉及使用`einsum`函数，这很容易理解。

### 15.1 耦合簇理论

在耦合簇理论中，波函数使用指数拟设来描述。这种拟设提供了一种系统的方法来描述超越平均场近似的电子关联效应，并逼近全组态相互作用波函数，其表达式为

$$\Psi_{\mathrm{CC}} = e^{\hat{T}} \Psi_0, \qquad (15.1)$$

其中参考态$\Psi_0$通常选择为哈特里-福克行列式。簇算符$\hat{T}$是直到无穷阶的激发算符之和

$$\hat{T} = \hat{T}_1 + \hat{T}_2 + \hat{T}_3 + \cdots. \qquad (15.2)$$

项$\hat{T}_1, \hat{T}_2, \hat{T}_3, \ldots$分别对应于单、双、三重和高阶激发：

$$\hat{T}_1 = \sum_{ai} t_i^a \hat{a}_a^\dagger \hat{a}_i, \qquad (15.3)$$
$$\hat{T}_2 = \sum_{\substack{a>b, i>j}} t_{ij}^{ab} \hat{a}_a^\dagger \hat{a}_b^\dagger \hat{a}_j \hat{a}_i, \qquad (15.4)$$
$$\hat{T}_3 = \sum_{\substack{a>b>c \ i>j>k}} t_{ijk}^{abc} \hat{a}_a^\dagger \hat{a}_b^\dagger \hat{a}_c^\dagger \hat{a}_k \hat{a}_j \hat{a}_i. \qquad (15.5)$$

这里，指标$i, j, k, \ldots$代表占据分子轨道，而$a, b, c, \ldots$代表虚轨道。$\hat{a}^\dagger$和$\hat{a}$分别是与这些轨道相关的产生和湮灭算符。张量$t_i^a, t_{ij}^{ab}, t_{ijk}^{abc}$在耦合簇方法的文献中通常被称为簇*振幅*。

通过对哈密顿量应用簇算符的指数进行相似变换，我们得到有效哈密顿量：

$$\hat{H}_{\mathrm{eff}} = e^{-\hat{T}} \hat{H} e^{\hat{T}}. \qquad (15.6)$$

为了确定耦合簇能量$E_{\mathrm{CC}}$和振幅，将有效哈密顿量投影到参考态$\Psi_0$和激发态投影算符$\mu$上，得到方程：

$$E_{\mathrm{CC}} = \langle \Psi_0 | \hat{H}_{\mathrm{eff}} | \Psi_0 \rangle, \qquad (15.7)$$
$$0 = \langle \mu | \hat{H}_{\mathrm{eff}} | \Psi_0 \rangle. \qquad (15.8)$$

如果我们在CCSD中排除单激发振幅$\hat{T}_1$，就得到了CCD（双激发耦合簇）方法。尽管CCD的计算成本与CCSD相似，但由于缺少$\hat{T}_1$振幅，其精度较低。

因此，CCD方法在实际化学应用中并不广泛使用。然而，从编程角度来看，CCD方法充分说明了耦合簇程序中遇到的技术挑战。为了简单起见并展示计算技术，我们将在下文中重点讨论CCD方法。

### 15.2 CCD程序

CCD和CCSD的方程已在文献[4–6] [1,2]中被广泛讨论。鉴于可用资源丰富，我们将省略推导过程，直接列出相关方程。CCD关联能由下式给出：

$$E_{\text{corr}} = \sum_{i>j, a>b} \langle ij || ab \rangle t_{ij}^{ab}.$$
(15.9)

$\hat{T}_2}$振幅的方程为

$$0 = \langle ab || ij \rangle + \sum_{k>l} (\langle ij || kl \rangle + \sum_{c>d} \langle kl || cd \rangle t_{ij}^{cd}) t_{kl}^{ab} + \sum_{c>d} \langle ab || cd \rangle t_{ij}^{cd}$$
$$+ P(ab) \sum_c (f_{bc} - \sum_{k>l,d} \langle kl || cd \rangle t_{kl}^{bd}) t_{ij}^{ac}$$
$$- P(ij) \sum_k (f_{kj} + \sum_{l,c>d} \langle kl || cd \rangle t_{jl}^{cd}) t_{ik}^{ab}$$
$$- P(ij) P(ab) \sum_{ck} \langle bk || cj \rangle t_{ik}^{ac} + 2 P(ij) P(ab) \sum_{k>l, c>d} \langle kl || cd \rangle t_{ik}^{ac} t_{jl}^{bd}.$$
(15.10)

这里，$\langle pq || rs \rangle$是反对称双电子积分的缩写

$$\langle pq || rs \rangle = \langle pr | qs \rangle - \langle ps | qr \rangle.$$
(15.11)

$f_{pq}$代表福克矩阵

$$f_{pq} = h_{pq} + \sum_i \langle pi || qi \rangle.$$
(15.12)

符号$P(pq)$表示以反对称方式交换两个指标

$$P(pq) f(p, q) = f(p, q) - f(q, p).$$
(15.13)

## 第15章 后哈特里-福克方法 II：耦合簇

$T_2$ 方程是一个非线性方程，可以通过定点迭代求解：

$$(t_{ij}^{ab})_{n+1} = \frac{\sigma((t_{ij}^{ab})_n) + \Delta_{ab}^{ij}(t_{ij}^{ab})_n}{\Delta_{ab}^{ij}}, \quad (15.14)$$

其中，$\sigma(t_{ij}^{ab})$ 表示残差，由方程 (15.10) 的右侧计算得出。分母项由下式给出：

$$\Delta_{ab}^{ij} = f_{ii} + f_{jj} - f_{aa} - f_{bb} + v, \quad (15.15)$$

其中 $v$ 是一个能级移动常数。定点迭代 (15.14) 可能会遇到收敛问题，特别是当占据轨道和虚轨道之间的能隙较小时。一个合适的能级移动项 $v$ 可以稳定迭代过程。定点迭代的收敛性可以使用 DIIS 方法加速。为了稳定 $T_2$ 振幅，DIIS 误差向量的一种选择是两次迭代之间 $T_2$ 振幅的差值。

现在让我们检查 CCD 的 Python 程序。首先，我们定义用于计算 CCD 关联能和根据方程 (15.14) 更新 $T_2$ 振幅的函数。

```python
def get_CCD_corr_energy(H, t2):
    return .25 * einsum('ijab,abij->', H['oovv'], t2)

def update_CCD_amplitudes(H: h5py.Group, t2, level_shift=0):
    nvir, nocc = t2.shape[1:3]
    fock = H['fock']
    foo = fock[:nocc,:nocc]
    fvv = fock[nocc:,nocc:]
    e_o = foo.diagonal()
    e_v = fvv.diagonal() + level_shift

    Fvv = fvv - 0.5*einsum('klcd,bdkl->bc', H['oovv'], t2)
    Foo = foo + 0.5*einsum('klcd,cdjl->kj', H['oovv'], t2)
    Fvv[np.diag_indices(nvir)] -= e_v
    Foo[np.diag_indices(nocc)] -= e_o

    t2out = .25 * np.asarray(H['vvoo'])
    t2out -= einsum('bkcj,acik->abij', H['vovo'], t2)
    t2out += .5 * einsum('bc,acij->abij', Fvv, t2)
    t2out -= .5 * einsum('kj,abik->abij', Foo, t2)
    t2out += .5*einsum('klcd,acik,bdjl->abij', H['oovv'], t2, t2)
    t2out = t2out - t2out.transpose(0,1,3,2)
    t2out = t2out - t2out.transpose(1,0,2,3)
    oooo = 0.5*einsum('klcd,cdij->ijkl', H['oovv'], t2)
    oooo += np.asarray(H['oooo'])
    t2out += 0.5*einsum('ijkl,abkl->abij', oooo, t2)
    t2out += 0.5*einsum('abcd,cdij->abij', H['vvvv'], t2)

    t2out /= e_o + e_o[:,None] - e_v[:,None,None] - e_v[:,None,None,None]
    return t2out
```

CCD 方程涉及大量的指标求和，可以使用张量收缩程序有效地计算。在这里，我们利用 `einsum` 函数来执行这些张量收缩。为了提高示例程序的可读性，我们利用 $T_2$ 振幅的反对称性质，并省略了这些张量中不同指标之间的约束（例如 $i > j$ 和 $a > b$）。这将受约束求和转换为无约束求和，例如：

$$\sum_{i>j, a>b} \langle ij||ab \rangle t_{ij}^{ab} \rightarrow \frac{1}{4} \sum_{ijab} \langle ij||ab \rangle t_{ij}^{ab}.$$

然而，这种修改显著增加了计算工作量。CCD 是一个计算密集型应用，包括几个复杂度为 $N^6$ 的张量收缩。在实际应用中，有必要考虑指标之间的约束以减少所需的浮点运算次数。

CCD 程序涉及五种类型的分子轨道积分，分别表示为 `vvoo`、`oovv`、`vovo`、`oooo` 和 `vvvv`。在这些表示法中，`o` 和 `v` 分别代表 $\langle pq||rs \rangle$ 四个指标中的占据轨道和虚轨道指标。这些积分的计算在以下函数中展示。

```python
import pyscf
def mo_integrals(mol: pyscf.gto.Mole, orbitals, Hfile=None):
    '''MO integrals in physicists notation <pq||rs>'''
    no = mol.nelectron
    nmo = orbitals.shape[1]
    eri = np.zeros([nmo*2]*4)
    eri[::2, ::2, ::2, ::2] = eri[::2, ::2, 1::2, 1::2] = \
    eri[1::2, 1::2, ::2, ::2] = eri[1::2, 1::2, 1::2, 1::2] = \
        pyscf.ao2mo.kernel(mol, orbitals, compact=False).reshape([nmo]*4)
    eri = eri.transpose(0,2,1,3) - eri.transpose(2,0,1,3)

    if Hfile is None:
        Hfile = tempfile.mktemp()
    with h5py.File(Hfile, 'w') as H:
        H['vvoo'] = vvoo = eri[no:,no:,:no,:no]
        H['oovv'] = vvoo.conj().transpose(2,3,0,1)
        H['vovo'] = eri[no:,:no,no:,:no]
        H['oooo'] = eri[:no,:no,:no,:no]
        H['vvvv'] = eri[no:,no:,no:,no:]
        hcore = pyscf.scf.hf.get_hcore(mol)
        hcore = einsum('pq,pi,qj->ij', hcore, orbitals, orbitals)
        hcore_mo = np.zeros([nmo*2]*2)
        hcore_mo[::2,::2] = hcore_mo[1::2,1::2] = hcore
        H['fock'] = hcore_mo + einsum('ipiq->pq', eri[:no,:no,:no,:no])
    return Hfile
```

为了简化分子轨道积分的计算过程，我们采用了 PySCF 包来计算整个分子轨道积分张量，然后提取所需的子块。通过利用原子轨道积分中的置换对称性，以及将 I/O 操作与计算重叠，可以使积分计算程序更加高效。我们已经在第 12 章中介绍了这些技术主题，此处不再重复。

PySCF 中的 `ao2mo` 模块仅生成空间轨道的分子轨道积分，遵循化学符号 $(pr|qs)$。上面展示的 `mo_integrals` 函数将分子轨道积分从 PySCF 约定转换为自旋轨道基组中的物理学家符号：

$(pr|qs) - (qr|ps) \rightarrow (pr||qs) \rightarrow \langle pq||rs\rangle$。

在此转换中，每个空间轨道被映射到两个自旋轨道：

$\psi_1, \psi_2, \cdots \rightarrow \psi_{1\alpha}, \psi_{1\beta}, \psi_{2\alpha}, \psi_{2\beta}, \cdots$。

数组索引 `0::2` 和 `1::2` 分别用于访问积分张量中的 alpha 和 beta 轨道。

最终，我们可以实现定点迭代来求解 $T_2$ 振幅。

```python
import tempfile
import pyscf
from pychem_book.chap13.diis import DIIS

def mp2(H):
    nocc = H['oooo'].shape[0]
    fock = np.asarray(H['fock'])
    e_o = fock.diagonal()[:nocc]
    e_v = fock.diagonal()[nocc:]
    eijab = e_o + e_o[:,None] - e_v[:,None,None] - e_v[:,None,None,None]
    t2 = np.asarray(H['vvoo']) / eijab
    e = get_CCD_corr_energy(H, t2)
    return e, t2

def CCD_solve(mf: pyscf.scf.hf.RHF, conv_tol=1e-6, max_cycle=100):
    """A fixed-point iteration solver for spin-orbital CCD"""
    mol = mf.mol
    orbitals = mf.mo_coeff
    e_hf = mf.e_tot

    with tempfile.TemporaryDirectory() as tmpdir:
        Hfile = mo_integrals(mol, orbitals, f'{tmpdir}/H')
        diis = DIIS(f'{tmpdir}/diis')
        e_ccd = e_hf
        with h5py.File(Hfile, 'r') as H:
            e_corr, t2 = mp2(H) # initial guess
            e_ccd = e_hf + e_corr
            print(f'E(MP2)={e_ccd}')

            for cycle in range(max_cycle):
                t2, t2_prev = update_CCD_amplitudes(H, t2), t2
                e_ccd, e_prev = get_CCD_energy(H, t2) + e_hf, e_ccd
                print(f'{cycle=}, E(CCD)={e_ccd}, dE={e_ccd-e_prev}')
                if abs(t2 - t2_prev).max() < conv_tol:
                    break
                t2 = diis.update(t2 - t2_prev, t2)
        return e_ccd

if __name__ == '__main__':
    mol = pyscf.M(atom='N 0 0 0; N 1.5 0 0', basis='cc-pvdz')
    mf = mol.RHF().run()
    e_ccd = CCD_solve(mf)
```

要使用 CCD 求解器，需要一个平均场波函数作为起点。为简单起见，我们使用 PySCF 包生成平均场对象。通常，CCD 求解器的初始猜测来自 MP2 波函数。这个初始猜测等价于将 CCD $T_2$ 振幅设置为零并执行一次定点迭代。

### 15.3 优化数据传输

`update_CCD_amplitudes` 函数是 CCD 程序中最耗时的部分，主要由于三个瓶颈：

- 1. 张量收缩的复杂度随系统大小的六次方增长。用 $n_v$ 表示虚轨道数，$n_o$ 表示占据轨道数，张量收缩

```python
einsum('abcd,cdij->abij', H['vvvv'], t2)
```

其缩放阶为 $n_v^4 n_o^2$。鉴于在大多数分子CCD计算中 $n_v \gg n_o$，此收缩步骤是计算量最大的。其他六阶收缩的计算量较小，包括三个缩放阶为 $n_o^3 n_v^3$ 的收缩和两个缩放阶为 $n_v^2 n_o^4$ 的收缩。

2. 从磁盘读取分子轨道积分。最大的积分张量 $vvvv$ 需要读取 $8n_v^4$ 字节的数据（假设数据以双精度存储）。
3. 在 `einsum` 函数和其他数据移动操作中转置张量的内存效率。与前两个瓶颈相比，此因素通常不那么显著。

张量收缩中的 $N^6$ 缩放阶可能看起来令人印象深刻。然而，在实践中，计算瓶颈往往源于读取 $vvvv$ 张量的I/O操作。最大的张量收缩需要 $2n_v^4 n_o^2$ 次浮点运算和 $8n_v^4$ 字节的数据传输。因此，计算负载与数据传输的比率（FLOPs/字节）为 $\frac{n_o^2}{4}$。在现代多核处理器上，计算能力可以轻松超过 1 TFLOPs（每秒万亿次浮点运算），而典型的配备SSD存储的Linux文件系统可以提供每秒数GB的数据传输带宽。这大约产生每传输字节500次浮点运算。对于一个有50个占据轨道的系统，I/O和张量收缩所需的时间非常接近（$\frac{50^2}{4} \times \frac{1}{500} = 1.25$）。如果将张量收缩卸载到性能可超过10 TFLOPs的GPU上，I/O时间将是张量收缩时间的10倍。

在计算前预取数据是CCD程序中一种特别有效的性能优化策略。关于数据预取的功能，你可以考虑使用第9章开发的 `iterate_with_prefetch` 函数。然而，此函数在此上下文中并不适用，因为它被设计为在for循环迭代中仅预取一种类型的数据。在当前场景中，代码需要从磁盘预取五种不同类型的数据。

一个有效的策略是提前预取这五种数据类型中的每一种，确保在需要时所有数据都已就绪于内存中。要应用此策略，需要实现以下功能：

- 一个后台守护进程，持续将近期将要使用的数据读入内存缓存。
- 一个数据加载器，从缓存中检索所需的数据。
- 一个监控器，管理缓存大小，防止过度消耗内存。

这种数据预取方案与Python先进先出（FIFO）`Queue` 类的功能有些相似。受 `Queue` 模型的启发，我们可以在解决以下考虑后设计FIFO缓存：

- 缓存应采用哪种数据结构？缓存是一个字典，通过数据的名称而非数据传递给FIFO队列的顺序来索引数据。
- 如何确保数据在被数据加载器访问之前已在缓存中可用？我们可以使用一个条件变量（`not_empty`）来监控缓存的状态。
- 鉴于预取守护进程可能使用大量内存，我们如何阻塞此守护进程以限制缓存大小？我们可以使用另一个条件变量（`not_full`）来暂停预取守护进程，直到缓存中的部分数据被消耗。

前三点引出了如下基本功能：

```python
not_empty = Condition() # 两个线程共享的条件变量
not_full = Condition()
# 线程1中的预取守护进程
def prefetch():
    for key in data_names:
        cache[key] = h5obj[key]
        not_empty.notify()
        while len(cache) >= maxsize:
            not_full.wait()

# 线程2中的数据加载器
def loader(key):
    not_empty.wait()
    data = cache.pop(key)
    not_full.notify()
    return data
```

- 预取守护进程和加载器之间存在潜在的竞态条件，因为两者都需要修改缓存。为了解决这个问题，我们需要一个互斥锁来保护缓存字典。
- 如果预取守护进程和数据加载器中的条件变量同时等待对方的信号，可能会发生死锁场景。必须仔细设计等待机制，以确保两个条件变量的等待方法被互斥地执行。
- 为了优雅地终止预取守护进程，有必要执行清理代码，然后通知守护进程终止。我们可以使用 `contextmanager` 结合 `with` 语句来确保清理代码被正确执行。

以下是包含所有上述技术考虑的示例代码。我们将该函数命名为 `readahead`，以区别于第9章讨论的 `iterate_with_prefetch` 函数。

```python
import threading
from contextlib import contextmanager

# 使用生产者-消费者模型实现readahead函数。
@contextmanager
def readahead(h5obj, tasks, maxsize=3):
    assert maxsize > 0
    cache = {}
    # 此互斥锁由预取函数和加载器共享。
    # 任何修改缓存的操作都必须持有此锁。
    mutex = threading.RLock()                     # (1)
    not_full = threading.Condition(mutex)
    not_empty = threading.Condition(mutex)
    terminate = False

    def prefetch(tasks):
        for task in tasks:
            if terminate:
                break
            # 使用条件变量来阻塞生产者。
            # 以防止缓存存储过多项。
            data = np.asarray(h5obj[task])
            with not_full:
                cache[task] = data
                not_empty.notify()
                while len(cache) >= maxsize:
                    not_full.wait()
    daemon = threading.Thread(target=prefetch, args=(tasks,))
    daemon.start()

    def loader(key):
        with not_empty:
            # 等待直到所需的任务已准备好
            if not cache:
                not_empty.wait()
            data = cache.pop(key)
            not_full.notify()
        return data

    yield loader

    terminate = True
    with not_full:
        # 释放预取中的任何锁，然后预取函数中的
        # terminate条件将被触发
        not_full.notify()
    daemon.join()
```

需要注意的是，第(1)行的互斥锁由两个条件变量 `not_empty` 和 `not_full` 共享。当它们被获取（通过 `with` 上下文）时，`with` 上下文作用域内的任何资源都受同一互斥锁保护。因此，无需引入额外的互斥锁来守护 `cache` 对象。`cache` 字典一次只被一个线程访问，直到调用条件变量的 `wait` 方法。`wait` 方法随后将控制权让给其他线程。当其他线程中的 `notify` 方法执行时，它将唤醒 `wait` 条件并恢复当前线程中的程序流。

`readahead` 函数按照输入参数中提供的数据名称指定的顺序读取和缓存数据。最好按照数据被消耗的顺序来预取数据。为了使预取顺序与 `update_CCD_amplitudes` 函数中的数据访问顺序对齐，我们需要彻底分析和组织数据访问顺序。随后，将适当的名称列表传递给 `readahead` 守护进程。顺序不匹配可能会导致 `readahead` 守护进程中的数据加载器冻结。作为练习，鼓励读者探索可能导致此死锁的原因和条件。

```python
def update_CCD_amplitudes(H: h5py.Group, t2):
    ...
    with readahead(H, [
        'oovv', 'vvoo', 'vovo', 'oooo', 'vvvv',
    ]) as load:
        oovv = load('oovv')
        Fvv = fvv - 0.5*einsum('klcd,bdkl->bc', oovv, t2)
        Foo = foo + 0.5*einsum('klcd,cdjl->kj', oovv, t2)
        Fvv[np.diag_indices(nvir)] -= e_v
        Foo[np.diag_indices(nocc)] -= e_o

        t2out = .25 * load('vvoo')
        t2out -= einsum('bkcj,acik->abij', load('vovo'), t2)
        t2out += .5 * einsum('bc,acij->abij', Fvv, t2)
        t2out -= .5 * einsum('kj,abik->abij', Foo, t2)
        t2out += .5*einsum('klcd,acik,bdjl->abij', oovv, t2, t2)
        t2out = t2out - t2out.transpose(0,1,3,2)
        t2out = t2out - t2out.transpose(1,0,2,3)
        oooo = 0.5*einsum('klcd,cdij->ijkl', oovv, t2) + load('oooo')
        t2out += 0.5*einsum('ijkl,abkl->abij', oooo, t2)
        t2out += 0.5*einsum('abcd,cdij->abij', load('vvvv'), t2)

    t2out /= e_o + e_o[:,None] - e_v[:,None,None] - e_v[:,None,None,None]
    return t2out
```

当前的数据预取方案有一个局限性：预取顺序必须手动管理。这意味着每当访问顺序改变时，`readahead` 函数的任务列表也可能需要更新。这种手动调整不仅繁琐，而且增加了引入错误的风险。为了提升`readahead`函数的可用性，我们可以考虑采用即时编译技术，在运行时动态确定数据预取顺序。

### 15.4 I/O预读的即时编译

即时编译技术初看可能显得复杂。实际上，其原理和实现策略都很直接。本质上，JIT是在运行时根据输入参数的数据类型来优化或动态生成代码路径。此外，这些优化后的代码路径会被缓存以供后续重用。

为了分析或优化代码路径，JIT技术需要访问并修改函数的抽象语法树。这个过程涉及使用第5章探讨过的`inspect`和`ast`模块。对于包含`readahead`函数的CCD程序，我们可以使用AST来搜索`update_CCD_amplitudes`函数内的所有数据访问操作。我们可以创建以下JIT编译器来实现此功能。

```python
import inspect
def readahead_jit(f):
    # modify and cache the function until the first run
    new_f = None

    @functools.wraps(f)
    def f_with_readahead(*args, **kwargs):
        for i, a in enumerate(args):
            if isinstance(a, h5py.Group):
                break
        else:                                          # (1)
            return f(*args, **kwargs)

        nonlocal new_f
        if new_f is None:
            arg_names = list(inspect.signature(f).parameters)
            new_f = _inject_readahead(f, arg_names[i])
        return new_f(*args, **kwargs)
    return f_with_readahead
```

第(1)行的`for-else`语句排除了不需要HDF5 I/O的场景。当函数被调用且输入参数中包含`h5py`对象时，该函数会被转发到`_inject_readahead`函数以分析数据访问模式。

这个JIT编译器可以将`readahead`代码注入到原始函数中。例如，在CCD程序中，`_inject_readahead`函数可以在`update_CCD_amplitudes`的开头添加一个`with`语句，并将`h5py`对象替换为相应的缓存变量。以下代码示例展示了JIT编译器实现的大致效果。

```python
def update_CCD_amplitudes(...):
    with readahead(h5object, [key1, key2, ...]) as _loader:
        ...
        einsum(..., _loader[key1], ...)
        ...
```

为了实现这个效果，我们首先扫描AST以识别I/O操作。例如，考虑I/O操作`H['vvvv']`，它是一个`ast.Subscript`类型的元素。通常，`ast.Subscript`操作包含三种类型的内容之一：切片、常量或可迭代对象（如元组或列表）。在`H['vvvv']`的情况下，下标是一个常量字符串。为了识别这种类型的代码语句，我们可以遍历AST并筛选出名称匹配关键字（例如`H`）且内容为字符串常量的`ast.Subscript`元素。

`ast`模块提供了两种主要的AST遍历方法。一种是使用`ast.walk`函数。然而，通过`ast.walk`遍历AST时，节点的出现顺序可能与源代码中的顺序不同。这里，使用`ast.NodeVisitor`来保持顺序更为合适，因为它以深度优先的方式遍历AST。

```python
def _search_tasks(f, keyword):
    tasks = []
    class IdentifyTask(ast.NodeVisitor):
        def visit_Subscript(self, node):
            if ((isinstance(node.value, ast.Name)
                and node.value.id == keyword
                and isinstance(node.slice, ast.Constant)
                and isinstance(node.slice.value, str)):
                tasks.append(node.slice.value)
            return self.generic_visit(node)
    IdentifyTask().visit(ast.parse(inspect.getsource(f)))
    print('# Readahead_jit finds tasks', tasks)
    return tasks
```

获得I/O操作列表后，我们继续通过`update_CCD_amplitudes`函数的AST注入`readahead`函数。根据`with`语句的AST文档，以下代码块

```python
with f() as var:
    code_block
```

被编译为AST节点：`With(withitem("f()", var), body=code_block)`。我们可以使用此结构为`readahead`函数创建`ast.With`节点。接下来，我们需要遍历整个AST以定位并替换与`h5py`对象相关的I/O操作。此过程需要使用`ast.NodeTransformer`来修改AST。转换后，AST通过`exec`函数转换回可执行的Python代码。以下是这些过程的实现。

```python
def _inject_readahead(f, keyword):
    tasks = _search_tasks(f, keyword)
    loader = f'_{keyword}_loader'
    assert loader not in f.__code__.co_varnames
    tree = ast.parse(inspect.getsource(f))
    fn_node = tree.body[0]
    fn_node.decorator_list = [] # remove the "@readahead" decorator
    fn_node.body = [
        ast.With([
            ast.withitem(
                ast.parse(f'readahead({keyword}, {tasks})',
                          mode='eval').body,
                ast.Name(loader))], # as loader
            fn_node.body)
    ]

    class RewriteGetitem(ast.NodeTransformer):
        def visit_Subscript(self, node):
            if (isinstance(node.value, ast.Name)
                and node.value.id == keyword
                and isinstance(node.slice, ast.Constant)
                and isinstance(node.slice.value, str)):
                node.value.id = loader
            return self.generic_visit(node)

    new_tree = ast.fix_missing_locations(RewriteGetitem().visit(tree))
    print(f'# Modified {f.__name__} function')
    print(ast.unparse(new_tree))
    exec(ast.unparse(new_tree))
    return locals()[f.__name__]
```

如果I/O操作涉及重复的对象怎么办？重复的I/O任务不需要重复预取。我们可以优化`readahead`函数以包含此特性。

```python
@contextmanager
def readahead(h5obj, tasks, maxsize=3):
    assert maxsize > 0
    cache = {}
    mutex = threading.RLock()
    not_full = threading.Condition(mutex)
    new_slot = threading.Condition(mutex)
    terminate = False

    class Data:
        def __init__(self, data):
            self.data = data
            self.refcount = 1

    def prefetch(tasks):
        for task in tasks:
            if terminate:
                break

            with mutex:
                if task in cache:  # (1)
                    cache[task].refcount += 1
                    continue

            data = Data(np.asarray(h5obj[task]))
            with not_full:
                cache[task] = data
                new_slot.notify()
                if len(cache) >= maxsize:
                    not_full.wait()

    daemon = threading.Thread(target=prefetch, args=(tasks,))
    daemon.start()

    class Loader:
        def __getitem__(self, key):
            with new_slot:
                while key not in cache:
                    if len(cache) >= maxsize:
                        raise RuntimeError('Cache size insufficient')
                    new_slot.wait()
                data = cache[key].data
                cache[key].refcount -= 1  # (2)
                if cache[key].refcount <= 0:  # (3)
                    cache.pop(key)
                    not_full.notify()
            return data

    yield Loader()

    terminate = True
    with not_full:
        not_full.notify()
    daemon.join()
```

如果一个任务已经被缓存，我们可以简单地增加现有任务的引用计数，而不是执行新的读取，如第(1)行所示。与之前使用FIFO缓存的版本不同，在此版本中，我们只在`loader`方法中修改引用计数，如第(2)行所示。当任务的引用计数达到零时，它将被从缓存中驱逐，如第(3)行所示。

到目前为止，我们已经实现了一个简单的JIT编译器来改进CCD程序的数据访问机制。要启用JIT编译，我们只需将`readahead_jit`装饰器应用于目标函数`update_CCD_amplitudes`。无需对`update_CCD_amplitudes`的代码实现进行任何修改。

```python
@readahead_jit
def update_CCD_amplitudes(H: Union[Dict, h5py.Group], t2: np.ndarray):
    ...
    Fvv = fvv - 0.5*einsum('klcd,bdkl->bc', H['oovv'], t2)
    Foo = foo + 0.5*einsum('klcd,cdjl->kj', H['oovv'], t2)
    t2out = .25 * H['vooo']
    t2out -= einsum('bkcj,acik->abij', H['vovo'], t2)
    ...
```

### 15.5 耦合簇理论的符号编程

耦合簇理论，特别是其高激发变体，涉及复杂的方程。推导CC方程的系统方法已经成熟，利用了连接图方法[1]。此外，还有可用的程序可以自动化推导CC图[7]。

假设我们缺乏一个成熟的理论框架。我们如何推导CC方程？为了探讨这个问题，我们以CCD为例来演示相关的符号计算和代码生成技术。SymPy提供了`secondquant`模块，也可用于推导耦合簇方程。然而，这里介绍的方法提供了一种更通用的方法。通过遵循概述的开发过程，我们可以创建符号程序来推导SymPy中不可用的代数的方程。

本质上，CC方程的符号程序是一个计算机代数系统，旨在执行二阶量子化的正规排序过程。

量子化算符。通常，开发一个CAS程序涉及以下步骤：

1.  定义问题的基本元素。
2.  实现作用于基本元素的运算规则。
3.  创建一个求值函数，该函数可以递归地化简表达式，直到得出结果。

#### 15.5.1 定义基本符号元素

以下类是CCD符号程序中的基本元素：

-   一个`FieldOperator`类，用于表示二次量子化算符。CCD中的`FieldOperator`涉及占据轨道和虚轨道。因此，我们为`FieldOperator`分配一个标签，该标签可以取值为0（表示占据轨道）、V（表示虚轨道）或*（表示两者）。`Annihilation`和`Creation`算符被定义为`FieldOperator`的子类。
-   一个`Delta`类，用于表示Kronecker delta，它源于两个二次量子化算符的对易关系。
-   一个`Tensor`类，用于表示$\hat{T}$激发算符和哈密顿量中使用的多维系数和积分。

每个类的代码如下所示。

```python
class FieldOperator:
    '''Annihilation or creation operators'''
    def __init__(self, label='*'):
        assert label in 'OV*'
        self.label = label

class Annihilation(FieldOperator):
    def __repr__(self):
        return f'{self.label}'

class Creation(FieldOperator):
    def __repr__(self):
        return f'{self.label}^+'

class Delta:
    '''the Kronecker delta.'''
    def __init__(self, indices: List[FieldOperator]):
        self.indices = indices

    def __repr__(self):
        ops = ' '.join(op.label for op in self.indices)
        return f'Delta({ops})'
```

```python
class Tensor:
    def __init__(self, indices: List[FieldOperator], label=None):
        self.indices = indices
        self.label = label

    def __repr__(self):
        ops = ' '.join(op.label for op in self.indices)
        return f'{self.label or self.__class__.__name__}({ops})'
```

#### 15.5.2 实现计算规则

二次量子化算符遵循以下对易关系：

$$[\hat{a}^\dagger_p, \hat{a}^\dagger_q] = 0$$

```python
output.append(String([], 1, [Delta([fop1, fop2])]))
output.append(String([fop2], -1, remaining=[fop1]))
return output
```

为了便于管理多个二次量子化算符，我们引入了`String`类：

```python
class String:
    ...
    Normal-ordered FieldOperators
    ...
    __slots__ = ['operators', 'factor', 'deltas', 'remaining']  # (1)

    def __init__(self, operators, factor=1, deltas=None, remaining=None):
        self.operators: List[FieldOperator] = operators
        self.factor = factor
        self.deltas = deltas or []
        self.remaining: List[FieldOperator] = remaining or []

    def __repr__(self):
        ops = self.operators + self.deltas + self.remaining
        ops = ' '.join(repr(op) for op in ops)
        return f'(self.__class__.__name__)((ops)) '
```

让我们检查第(1)行中的属性。属性`operators`、`deltas`和`factor`的含义很明确。它们分别表示一组`FieldOperator`、一组由缩并产生的Kronecker delta，以及与整个字符串相关的系数。那么，`remaining`属性的用途是什么？

`remaining`属性用于存储缩并后任何悬空的算符。考虑一个`FieldOperator` $\hat{f}_1$与一个算符序列之间的缩并：

$\hat{f}_1 \hat{f}_2 \hat{f}_3 \dots = C(\hat{f}_1, \hat{f}_2) \hat{f}_3 \dots + \hat{f}_2 \hat{f}_1 \hat{f}_3 \dots$ (15.21)

在将乘积$\hat{f}_1 \hat{f}_2$转换为如公式(15.20)所示的正规序形式后，$\hat{f}_1$与后续算符的缩并可以继续进行。`remaining`属性跟踪那些仍可用于进一步缩并的算符。使用`remaining`属性，我们可以用以下递归函数实现公式(15.21)中描述的正规序过程。

```python
def _contract_fop_string(
        fop: FieldOperator, string: String) -> List[String]:
    operators = string.operators
    remaining = string.remaining
    factor = string.factor
    deltas = string.deltas
    if len(operators) == 0:
        return [String(operators, factor, deltas, [fop]+remaining)]

    # C(x, a1*a2*...) = C(x, a1)*a2*a3*...
    #                   = delta(x,a1)*a2*a3*... + C(remaining, a2*a3*...)
    output = []
    for s in _contract_fop_fop(fop, operators[0]):
        if not s.remaining:
            output.append(String(operators[1:], s.factor * factor,
                                s.deltas + deltas, remaining))
        else:
            substring = String(operators[1:], factor, deltas, remaining)
            for r in _contract_fop_string(s.remaining[0], substring): # (1)
                output.append(String(s.operators + r.operators,
                                    s.factor * r.factor,
                                    r.deltas, r.remaining))
    return output
```

对于`_contract_fop_fop`的输出字符串，如果其`remaining`属性为空，则表示该字符串不包含任何可以进一步缩并的算符。否则，我们递归调用`_contract_fop_string`函数来处理`remaining`属性中`FieldOperator`对象的后续缩并，如第(1)行所示。

在`_contract_fop_string`函数的基础上，我们可以轻松实现一个函数来模拟字符串-字符串的缩并。

> $(\hat{f}_1\hat{f}_2...)(\hat{g}_1\hat{g}_2...) = \cdots + (\hat{g}_1\hat{g}_2...)(\hat{f}_1\hat{f}_2...)$

```python
import itertools
def flatten(lst):
    return list(itertools.chain(*lst))

def _contract_string_string(string1, string2) -> List[String]:
    assert isinstance(string1, String) and not string1.remaining
    assert isinstance(string2, String) and not string2.remaining
    if not string2.operators:
        return [String(string1.operators,
                       string1.factor * string2.factor,
                       string1.deltas + string2.deltas)]

    output = [String(string2.operators,
                     string1.factor * string2.factor,
                     string1.deltas + string2.deltas)]
    for fop in reversed(string1.operators):
        # C(x1*x2*..., a1*a2*...) = C(x1, C(x2, ..., C(xn, a1*a2*...))))
        output = flatten(_contract_fop_string(fop, s) for s in output)
    return output

def contract(string1, string2):
    return [String(s.operators + s.remaining, s.factor, s.deltas)
            for s in _contract_string_string(string1, string2)]
```

到目前为止，我们已经完成了`FieldOperator`和`String`类所需的代数运算。接下来，我们将使用这些基础元素来定义CCD理论中的哈密顿算符和$\hat{T}_2$激发算符。二次量子化的哈密顿量表述如下：

$$H = \sum_{pq} h_{pq} q_p^\dagger \hat{a}_q + \frac{1}{4} \sum_{pqrs} \langle pq || rs \rangle \hat{a}_p^\dagger \hat{a}_q^\dagger \hat{a}_s \hat{a}_r. \quad (15.23)$$

请注意，我们采用了反对称形式的双电子积分张量。采用反对称张量的理由将在后续讨论中变得更加清晰。哈密顿量的符号表示可以使用`String`类和`Tensor`类轻松构建。

类似的方法可用于构建$\hat{T}_2$算符。

$$\hat{T}_2 = \frac{1}{4} \sum_{abij} t_{ij}^{ab} \hat{a}_a^\dagger \hat{a}_b^\dagger \hat{a}_j \hat{a}_i. \quad (15.24)$$

CCD方程中的投影算符$\mu$表示为

$$\langle \Phi_{ij}^{ab} | = \langle \Phi_0 | \hat{a}_i^\dagger \hat{a}_j^\dagger \hat{a}_b \hat{a}_a. \quad (15.25)$$

以下是这些算符的代码实现。

```python
def _make_operator(factor, indices, label=None):
    n = len(indices)
    assert n % 2 == 0
    operators_c = [Creation(x) for x in indices[:n//2].upper()]
    operators_a = [Annihilation(x) for x in indices[n//2:].upper()]
    operators = operators_c + operators_a[::-1]
    tensor = Tensor(operators_c + operators_a, label)
    return tensor, String(operators, factor)

def hamiltonian(n, factor):
    return _make_operator(factor, '**'*n, f'h{n}')

def excitation(n):
    return _make_operator(.25, 'V'*n + '0'*n, f'T{n}')

def deexcitation(n):
```

```python
return _make_operator(.25, '0'*n + 'V'*n, f'T(n)')

def bra_projector(n):
    bra_tensor, bra = _make_operator(.25, '0'*n + 'V'*n)
    return bra_tensor.indices[::-1], bra
```

在这些算符中，我们对张量索引和字符串算符使用了同一组 `FieldOperator` 对象。为了建立 `FieldOperator` 与张量索引之间的对应关系，每个 `FieldOperator` 需要一个唯一的标识符。这些标识符随后被用于识别张量索引。由于 Python 本身会为每个不同的 `FieldOperator` 对象生成一个唯一的 ID，为简便起见，我们直接使用 `FieldOperator` 对象本身作为张量索引的标识符。这种方法意味着每个 `FieldOperator` 对象都是唯一的，不能被克隆，因为任何 `copy()` 方法都会生成一个具有不同 ID 的新 `FieldOperator` 对象。

在推导出哈密顿量和 $\hat{T}_2$ 算符的符号表示后，我们现在可以计算 $\hat{H}_{\text{eff}}$。这个有效哈密顿量可以使用 Baker-Campbell-Hausdorff (BCH) 展开来计算：

> $\hat{H}_{\text{eff}} = e^{-\hat{T}} \hat{H} e^{\hat{T}} = \hat{H} + [\hat{H}, \hat{T}] + \frac{1}{2!}[[\hat{H}, \hat{T}], \hat{T}] + \cdots$ (15.26)

在耦合簇理论的框架下，BCH 展开可以在四阶截断。BCH 展开在以下 Python 代码中模拟：

```python
def apply_BCH(truncation=4):
    hs = [hamiltonian(1, 1), hamiltonian(2, .25)]
    for order in range(truncation+1):
        factor = 1./math.factorial(order)
        for htensor, hstring in hs:
            ht_tensors = [htensor]
            ht_strings = [String(hstring.operators,
                                hstring.factor * factor)]
            for i in range(order):
                amplitudes, t = excitation(2)
                ht_tensors.append(amplitudes)
                ht_strings = flatten(commutate(ht, t) for ht in ht_strings)
            for ht_string in ht_strings:
                yield ht_tensors, ht_string
```

此程序中的 `commutate` 函数计算两个字符串之间的对易子。

```python
def commutate(string1, string2) -> List[String]:
    output = contract(string1, string2)
    n_deltas = len(string1.deltas) + len(string2.deltas)
    return [s for s in output if len(s.deltas) > n_deltas]
```

哈密顿量和 $\hat{T}$ 算符都包含偶数个 `FieldOperator`。使用 `contract` 函数完全交换两个字符串的位置需要偶数次置换，这导致一个总因子为 1.0。这会抵消对易子中的另一项。

$[\hat{f}_1\hat{f}_2\dots, \hat{g}_1\hat{g}_2\dots] = \dots + (\hat{g}_1\hat{g}_2\dots)(\hat{f}_1\hat{f}_2\dots) - (\hat{g}_1\hat{g}_2\dots)(\hat{f}_1\hat{f}_2\dots)$。

因此，我们可以简单地扫描 `contract` 函数的输出，寻找两个输入字符串已完全交换的项，并将其从输出中移除。在这个 `commute` 函数中，我们根据 Kronecker delta 的数量来识别交换后的字符串，因为交换两个字符串不会改变 Kronecker delta 的数量，而任何缩并都会增加这个数量。

#### 15.5.3 符号化计算表达式

我们可以通过将收缩字符串及其相关的 `Tensor` 系数投影到 HF 参考态上来计算其值。这在以下 `on_HF_reference` 函数中实现。

```python
VSYMBOLS = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'
OSYMBOLS = 'ijklmnopqrstuvwxyzIJKLMNOPQRSTUVWXYZ'

def on_HF_reference(string, tensors, output_indices=None) -> List[str]:
    '''<HF|string|HF>'''
    h_ops = []
    for op in string.operators:
        if op.label == '*':
            h_ops.append(op)
            continue
        # T 中的产生或湮灭算符是正规序的。
        # 当作用于 |HF> 或 <HF| 时，它们必须为零。
        return ''

    deltas = string.deltas
    if h_ops:
        # 哈密顿量中剩余的算符
        if (len(h_ops) == 2 and
            isinstance(h_ops[0], Creation) and
            isinstance(h_ops[1], Annihilation)):
            deltas = deltas + [Delta(h_ops)]
        elif len(h_ops) == 4:
            return f'{string.factor*2} * einsum("ijij->", h2_oooo)'
        else:
            return ''

    vsymbols, osymbols = iter(VSYMBOLS), iter(OSYMBOLS)
    symbol_table = {}
    for delta in deltas:
        # (1)
        op1, op2 = delta.indices
        label1, label2 = op1.label, op2.label
        if label1 == 'V' or label2 == 'V':
            symbol_table[op1] = symbol_table[op2] = next(vsymbols)
        else:
            symbol_table[op1] = symbol_table[op2] = next(osymbols)

    if output_indices is None:
        output_script = ''
    else:
        output_script = ''.join(symbol_table[i] for i in output_indices)
    scripts = []
    operands = []
    for tensor in tensors:
        s = ''.join(symbol_table[i] for i in tensor.indices)
        scripts.append(s)
        if tensor.label[0] == 'h':
            operands.append(
                tensor.label + '_' +
                ''.join('v' if x in VSYMBOLS else 'o' for x in s))
        else:
            operands.append(tensor.label)
    subscripts = f'{",".join(scripts)}->{output_script}'
    operands = ', '.join(operands)
    return f'{string.factor} * einsum("{subscripts}", {operands})'
```

此函数的关键点包括：

- 字符串可能包含来自哈密顿量算符的 `Creation('*')` 和 `Annihilation('*')` 算符。这些算符应仅出现在收缩字符串的最右侧位置。当作用于 HF 参考态时，它们会导致对积分中占据轨道索引的求和。如果字符串包含四个带 '*' 标签的 `FieldOperator` 对象，它们必须全部来自哈密顿量的双电子部分。此项对应于 HF 行列式的双电子能量，由下式给出：

$$\frac{1}{2} \sum_{ij} \langle ij || ij \rangle.$$

- 如果字符串中仍有任何 `Annihilation('0')` 或 `Creation('V')` 算符，则字符串的值为零。这是因为将这些算符作用于左矢 $\langle \Psi_0 |$ 上的 HF 参考态会导致零态。

- 代码块中第 (1) 行附近的部分识别了给定 `String` 对象中与 `Delta` 对象相关的张量索引。
- 输出可以以多种格式呈现。为简便起见，我们选择使用 `einsum` 脚本来表示输出。

#### 15.5.4 符号化生成 CCD 方程

对于 `apply_BCH` 输出的每个字符串，我们可以调用 `on_HF_reference` 函数来获得 CCD 能量表达式。为了推导 CCD 振幅的方程，我们首先将这些字符串投影到双激发左矢投影算符上，然后调用 `on_HF_reference`，如下所示的代码所示。

```python
def CCD_energy(truncation=4):
    output = []
    for ht_tensors, ht_string in apply_BCH(truncation):
        output.append(on_HF_reference(ht_string, ht_tensors))
    return [x for x in output if x]

def CCD_equations(truncation=4):
    output_indices, bra = bra_projector(2)
    output = []
    for ht_tensors, ht_string in apply_BCH(truncation):
        for s in contract(bra, ht_string):
            output.append(on_HF_reference(s, ht_tensors, output_indices))
    return [x for x in output if x]

if __name__ == '__main__':
    for x in CCD_energy(2):
        print(f'E += {x}')

    for x in CCD_equations(2):
        print(f'F2 += {x}')
```

输出显示

```
E += 1.0 * einsum("ii->", h1_oo)
E += 0.5 * einsum("ijij->", h2_oooo)
E += 0.0625 * einsum("ijba,baij->", h2_oovv, T2)
E += -0.0625 * einsum("ijba,baji->", h2_oovv, T2)
E += -0.0625 * einsum("ijba,abij->", h2_oovv, T2)
E += 0.0625 * einsum("ijba,abji->", h2_oovv, T2)
F2 += 0.0625 * einsum("baij->abji", h2_vvoo)
F2 += -0.0625 * einsum("baji->abji", h2_vvoo)
F2 += -0.0625 * einsum("abij->abji", h2_vvoo)
... # F2 还有 705 行
```

你可能会注意到，对于高阶截断，符号程序运行缓慢。这主要是由于程序生成了大量中间字符串。事实上，对于这些中间字符串中的大多数，最左侧的算符要么是 `Annihilation('0')`，要么是 `Creation('V')`。无论字符串的剩余部分以及它们后续经历的缩并如何，它们在 HF 参考态上的期望值都为零。我们可以尽早检测这些中间字符串，并将它们从最终表达式中排除。

这种优化可以通过*惰性求值*来实现。没有必要一次性为 `on_HF_reference` 生成所有字符串。相反，字符串中每个 `FieldOperator` 对象的作用可以通过 `on_HF_reference` 函数内的 for 循环逐步触发。一旦满足 `on_HF_reference` 中的零值条件，就可以安全地跳过 `contract` 函数内的后续操作。惰性求值技术可以使用生成器和 `yield` 语句来实现。这项技术将在后续的代码示例中广泛使用。

从输出中观察到的另一点是，它包含的项比 CCD 方程 (15.10) 中指定的项要多得多。额外的项是由于在缩并过程中缺乏置换对称性处理而产生的。接下来，我们将通过考虑 CCD 张量的置换对称性来增强符号程序。

#### 15.5.5 将置换对称性应用于 CCD 张量

我们如何在缩并函数中应用与张量相关的置换对称性？为了纳入置换对称性，我们需要将额外的信息编码到 `String` 对象中。以下是表示 `FieldOperator` 之间对称性的一种方法：

1.  引入一个 `FOpGroup` 类，将通过张量指标的置换对称性相关联的 `FieldOperator` 对象分组。对于同一 `FOpGroup` 内的 `FieldOperator` 对象，由于对称性，它们的指标是相同的。
2.  修改 `String` 类的 `operators` 属性，以同时容纳 `FieldOperator` 对象和 `FOpGroup` 对象。

```python
class FOpGroup(tuple):
    pass

class String:
    """
    Normal-ordered FieldOperators
    """
    __slots__ = ['operators', 'factor', 'deltas', 'remaining']

    def __init__(self, operators, factor=1, deltas=None, remaining=None):
        self.operators: List[Union[FieldOperator, FOpGroup]] = operators
        self.factor = factor
        self.deltas = deltas or []
        self.remaining = remaining or []

    def __repr__(self):
        ops = ' '.join(repr(op) for op in self.operators + self.deltas)
        return f'{self.__class__.__name__}({ops})'
```

在缩并两个字符串时，`FOpGroup` 对象应被视为一个整体，它可以与其他元素（无论是 `FieldOperator` 还是另一个 `FOpGroup`）进行缩并。因此，有四种缩并组合：

-   `_contract_fop_fop` 用于缩并两个 `FieldOperator` 对象；
-   `_contract_fop_fgroup` 用于缩并一个 `FieldOperator` 和一个 `FOpGroup`；
-   `_contract_fgroup_fop` 用于缩并一个 `FOpGroup` 和一个 `FieldOperator`；
-   `_contract_fgroup_fgroup` 用于缩并两个 `FOpGroup` 对象。

我们之前已经讨论过第一种情况。接下来，让我们关注后三种缩并场景。

如果一个 `FieldOperator` 对象与 `FOpGroup` 对象内的算符不对易，`_contract_fop_fgroup` 函数将产生一个由 $m + 1$ 个字符串组成的输出。在这 $m + 1$ 个字符串中，有 $m$ 个是包含 `Delta` 对象的缩并字符串。考虑到 `FOpGroup` 内 $m$ 个算符之间的置换对称性，这 $m$ 个缩并字符串对结果的贡献是相同的。因此，只需考虑输出中的一种情况就足够了，其他 $m - 1$ 个字符串的贡献可以合并并包含在 `factor` 属性中。

```python
def _contract_fop_fgroup(fop: FieldOperator, fgroup: FOpGroup) -> List[
    String]:
    degeneracy = len(fgroup)
    op = fgroup[0]
    if not commutable(fop, op):
        yield _fgroup2str(fgroup[1:], degeneracy, [Delta([fop, op])])
    yield String([fgroup], (-1)**degeneracy, remaining=[fop])

def _fgroup2str(fgroup, factor, deltas, remaining=None):
    if len(fgroup) > 1:
        operators = [FOpGroup(fgroup)]
    else:
        operators = list(fgroup)
    if remaining:
        if len(remaining) > 1:
            remaining = [FOpGroup(remaining)]
        else:
            remaining = list(remaining)
    return String(operators, factor, deltas, remaining)
```

输出字符串中的算符可能包含 `FOpGroup` 的一个子集。这个子集仍然可以形成一个 `FOpGroup` 对象。引入了一个辅助函数 `_fgroup2str` 来处理 `FOpGroup` 的子集，它根据子集构建一个合适的 `String` 对象。

`_contract_fgroup_fop` 函数与 `_contract_fop_fgroup` 类似。它的输出也包含一个 $m$ 重简并的字符串，对应于 `FOpGroup` 中的 $m$ 个算符与一个 `FieldOperator` 对象之间的缩并。

```python
def _contract_fgroup_fop(fgroup: FOpGroup, fop: FieldOperator) -> List[String]:
    degeneracy = len(fgroup)
    op = fgroup[-1]
    if not commutable(fop, op):
        yield _fgroup2str([], degeneracy, [Delta([op, fop])], fgroup[:-1])
    yield String([fop], (-1)**degeneracy, remaining=[fgroup])
```

`_contract_fgroup_fgroup` 函数更为复杂。由于两个 `FOpGroup` 中存在多个 `FieldOperator` 对象，它可能导致各种缩并字符串。然而，我们可以通过直接考虑缩并输出的最终状态来简化实现。得益于 `FOpGroup` 内的置换对称性，缩并的输出最多可以包含 $t$ 个不同的缩并字符串，其中 $t$ 是不超过输入 `FOpGroup` 对象大小的最大整数。这 $t$ 个不同的缩并字符串可以通过 `Delta` 对象的数量来区分，范围从一个 `Delta` 对象到 $t$ 个对象。对于每个缩并字符串，我们可以使用最简单的缩并模式来构建它，然后分配一个适当的乘数来解释简并度。简并度等于形成 `Delta` 对象的不同可能组合的数量。例如，一个包含 $k$ 个 `Delta` 对象的缩并字符串可能涉及从第一个 `FOpGroup` 中选择算符的 $\binom{m}{k}$ 种不同方式，以及从第二个 `FOpGroup` 中选择算符的 $\binom{n}{k}$ 种方式，每种选择有 $k!$ 种组合。这导致简并度为 $k! \binom{m}{k} \binom{n}{k}$。

```python
def _contract_fgroup_fgroup(fgroup1: FOpGroup, fgroup2: FOpGroup) -> List[String]:
    degen1 = len(fgroup1)
    degen2 = len(fgroup2)
    if not commutable(fgroup1[0], fgroup2[0]):
        for k in range(1, min(degen1, degen2)+1):
            deltas = [Delta([x1, x2])
                     for x1, x2 in zip(reversed(fgroup1[:k]), fgroup2[:k])]
            factor = (math.comb(degen1, k) * math.comb(degen2, k)
                     * math.factorial(k) * (-1)**((degen1-k)*degen2))
            yield _fgroup2str(fgroup2[k:], factor, deltas, fgroup1[k:])
    yield String([fgroup2], (-1)**(degen1*degen2), remaining=[fgroup1])
```

在 FieldOperator 和 FOpGroup 的四个缩并函数之上，我们可以实现 `_contract_fop_string` 函数。

```python
def _contract_fop_string(fop: Union[FieldOperator, FOpGroup], string: String) -> List[String]:
    operators = string.operators
    remaining = string.remaining
    factor = string.factor
    deltas = string.deltas
    if len(operators) == 0:
        yield String(operators, factor, deltas, [fop]+remaining)
        return

    op = operators[0]
    match (isinstance(fop, FOpGroup), isinstance(op, FOpGroup)):
        case (True, True): fcontract = _contract_fgroup_fgroup
        case (True, False): fcontract = _contract_fgroup_fop
        case (False, True): fcontract = _contract_fop_fgroup
        case (False, False): fcontract = _contract_fop_fop

    for s in fcontract(fop, op):
        if not s.remaining:
            yield String(s.operators + operators[1:], s.factor * factor,
                        s.deltas + deltas, remaining)
        else:
            substring = String(operators[1:], s.factor * factor,
                              s.deltas + deltas, remaining)
            for r in _contract_fop_string(s.remaining[0], substring):
                yield String(s.operators + r.operators,
                            r.factor, r.deltas, r.remaining)
```

接下来是哈密顿量、$\hat{T}_2$ 激发算符和左矢投影算符的构建，我们也需要利用 FOpGroup 类来纳入关于置换对称性的信息。需要注意的是，CCD 方程中的投影算符 $\mu$ 受反称置换对称性的约束。它也可以用反称形式表示。

$|\Phi_{ij}^{ab}\rangle = |\Phi_{ji}^{ba}\rangle = -|\Phi_{ji}^{ab}\rangle = -|\Phi_{ij}^{ba}\rangle$。 (15.27)

```python
def _make_operator(factor, indices, label=None, symmetric=False):
    n = len(indices)
    assert n % 2 == 0
    operators_c = [Creation(x) for x in indices[:n//2].upper()]
```

## 670 第15章 后哈特里-福克方法 II：耦合簇

```python
operators_a = [Annihilation(x) for x in indices[n//2:].upper()]
if symmetric and n > 2:
    operators = [F0pGroup(operators_c), F0pGroup(operators_a[::-1])]
else:
    operators = operators_c + operators_a[::-1]
tensor = Tensor(operators_c + operators_a, label)
return tensor, String(operators, factor)

def hamiltonian(n, factor):
    return _make_operator(factor, '**'*n, f'h{n}', symmetric=True)

def excitation(n):
    return _make_operator(.25, 'V'*n + 'O'*n, f'T{n}', symmetric=True)

def deexcitation(n):
    return _make_operator(.25, 'O'*n + 'V'*n, f'T{n}', symmetric=True)

def bra_projector(n):
    bra_tensor, bra = _make_operator(.25, 'O'*n + 'V'*n, symmetric=True)
    return bra_tensor.indices[::-1], bra
```

通过运行这个具有对称性感知能力的符号程序，我们可以获得简洁的符号输出。不难验证，哈密顿量和 $\hat{T}_2$ 算符的置换对称性在结果中得到了恰当处理。

```python
E += 1.0 * einsum("ii->", h1_oo)
E += 0.5 * einsum("ijij->", h2_oooo)
E += 0.25 * einsum("jiab,abji->", h2_oovv, t2)
F2 += 0.25 * einsum("abji->baij", h2_vvoo)
F2 += -0.5 * einsum("ac,cbji->abji", h1_vv, t2)
F2 += 0.5 * einsum("ki,abjk->baji", h1_oo, t2)
F2 += -1.0 * einsum("kaic,cbjk->abji", h2_ovov, t2)
F2 += 0.5 * einsum("akkc,cbji->abji", h2_voov, t2)
F2 += 0.125 * einsum("abcd,cdji->baij", h2_vvvv, t2)
F2 += -0.5 * einsum("klli,abjk->baji", h2_oooo, t2)
F2 += 0.125 * einsum("lkji,ablk->baij", h2_oooo, t2)
F2 += 0.5 * einsum("lkcd,dail,cbjk->abji", h2_oovv, t2, t2)
F2 += -0.125 * einsum("lkcd,dalk,cbji->abji", h2_oovv, t2, t2)
F2 += -0.125 * einsum("lkcd,daji,cblk->abji", h2_oovv, t2, t2)
F2 += -0.125 * einsum("lkcd,cdil,abjk->baji", h2_oovv, t2, t2)
F2 += 0.03125 * einsum("lkcd,cdji,ablk->baij", h2_oovv, t2, t2)
F2 += -0.125 * einsum("lkcd,abil,cdjk->baji", h2_oovv, t2, t2)
F2 += 0.03125 * einsum("lkcd,ablk,cdji->baij", h2_oovv, t2, t2)
```

鉴于我们假设了左矢投影算符具有反对称性，这意味着在实际的CCD程序中使用F2张量之前，应先对其进行反对称化处理。

```python
F2 = F2 - F2.transpose(0,1,3,2)
F2 = F2 - F2.transpose(1,0,2,3)
```

此外，我们可以在结果中找到正则序哈密顿量的迹，尽管我们并未使用任何耦合簇图方法来参数化正则序的哈密顿量。通过利用双电子张量的反对称特性，可以在以下代码中识别出福克矩阵：

```python
F2 += -0.5 * einsum("ac,cbji->abij", h1_vv, t2)
F2 += 0.5 * einsum("akkc,cbji->abij", h2_voov, t2)
F2 += 0.5 * einsum("ki,abjk->baji", h1_oo, t2)
F2 += -0.5 * einsum("klli,abjk->baji", h2_oooo, t2)
```

在此输出中，我们仍然观察到重复的张量缩并，这源于不同 $\hat{T}_2$ 算符之间的对称性。通过重新排列t2张量并合并公共项，可以重现CCD方程(15.10)。尽管更为复杂，但不同t2字符串之间的对称性可以采用与处理场算符间对称性类似的方式加以解决。本书不打算进一步讨论这种对称性。

我们可以扩展这个符号程序，以适应其他量子化学方法的形式体系。

- 通过采用自旋迹激发算符来定义哈特里-福克量

$$\hat{H} = \sum_{pq} h_{pq} \hat{E}_q^p + \sum_{pqrs} (pq|rs) \hat{e}_{qs}^{pr}, \quad (15.28)$$

$$\hat{E}_q^p = \hat{a}_{p\alpha}^\dagger \hat{a}_{q\alpha} + \hat{a}_{p\beta}^\dagger \hat{a}_{q\beta}, \quad (15.29)$$

$$\hat{e}_{qs}^{pr} = \hat{E}_q^p \hat{E}_s^r - \delta_{rq} \hat{E}_s^p, \quad (15.30)$$

并添加自旋迹激发算符的对易关系规则

$$[\hat{E}_q^p, \hat{E}_s^r]_+ = \delta_{rq} \hat{E}_s^p - \delta_{ps} \hat{E}_q^r, \quad (15.31)$$

该符号程序可以适配到无自旋耦合簇理论。

- 通过实现一个`on_MCSCF_reference`函数以支持多组态自洽场波函数参考，并相应地完善缩并规则，该符号程序可以扩展到多参考耦合簇理论。

- 哈密顿算符可以递归地作为微扰算符作用于参考态，从而得到多体微扰方法的符号程序。

- 通过更新第15.5.1节中的激发函数，以参数化有效哈密顿量中的 $\hat{T} - \hat{T}^\dagger$

$$\hat{H}_{\text{eff}} = e^{-(\hat{T} - \hat{T}^\dagger)} \hat{H} e^{(\hat{T} - \hat{T}^\dagger)}, \quad (15.32)$$

该符号代码可用于推导幺正耦合簇展开。

### 总结

在本章中，我们探讨了开发和优化耦合簇程序的各种技术。耦合簇程序中的一个挑战是从磁盘读取积分张量所花费的时间，这通常占据了计算时间的大部分。数据预取是减少磁盘读取开销的有效策略。要实现数据预取，必须分析代码中的I/O操作，并在适当位置插入数据加载语句，以促进后台数据读取。我们引入了JIT技术来自动化这一过程。在识别出适合预取的I/O操作后，JIT编译器会创建一个数据加载守护进程，在后台持续读取数据。然后，JIT编译器修改源代码以适应预取的数据。为了限制内存使用，预取的数据被缓存在一个固定大小的字典中。在JIT编译器的开发中，采用了代码生成、异步计算以及互斥锁和条件变量等高级技术。

此外，我们探讨了使用符号程序推导耦合簇方程的方法。我们提供了一个开发符号程序的详细教程。主要步骤包括表示基本元素、实现这些元素的对易子，以及使用哈特里-福克参考态评估输出。符号程序的输出包含许多冗余项。通过考虑耦合簇理论中的置换对称性，这些冗余项可以被合并和简化。我们考虑了每个张量内部的置换对称性，所得结果与图解理论推导的结果一致。

### 参考文献

[1] I. Shavitt, R.J. Bartlett, Many-Body Methods in Chemistry and Physics: MBPT and Coupled-Cluster Theory, Cambridge Molecular Science, Cambridge University Press, 2009.

[2] T.D. Crawford, H.F. Schaefer III, An Introduction to Coupled Cluster Theory for Computational Chemists, John Wiley & Sons, Ltd, 2000, Ch. 2, pp. 33–136, https://onlinelibrary.wiley.com/doi/pdf/10.1002/9780470125915.ch2, https://doi.org/10.1002/9780470125915.ch2, https://onlinelibrary.wiley.com/doi/abs/10.1002/9780470125915.ch2.

[3] The PySCF Developers, Quantum chemistry with python, https://pyscf.org/, 2024.

[4] I. Purvis, D. George, R.J. Bartlett, A full coupled-cluster singles and doubles model: the inclusion of disconnected triples, Journal of Chemical Physics 76 (4) (1982) 1910–1918, https://doi.org/10.1063/1.443164, https://pubs.aip.org/aip/jcp/article-pdf/76/4/1910/18935003/1910_1_online.pdf.

[5] G.E. Scuseria, C.L. Janssen, Henry F. Schaefer III, An efficient reformulation of the closed-shell coupled cluster single and double excitation (CCSD) equations, Journal of Chemical Physics 89 (12) (1988) 7382–7387, https://doi.org/10.1063/1.455269, https://pubs.aip.org/aip/jcp/article-pdf/89/12/7382/18973922/7382_1_online.pdf.

[6] R.J. Bartlett, G.D. Purvis, Many-body perturbation theory, coupled-pair many-electron theory, and the importance of quadruple excitations for the correlation problem, International Journal of Quantum Chemistry 14 (5) (1978) 561–581, https://doi.org/10.1002/qua.560140504, https://onlinelibrary.wiley.com/doi/pdf/10.1002/qua.560140504, https://onlinelibrary.wiley.com/doi/abs/10.1002/qua.560140504.

[7] G. Baumgartner, A. Auer, D. Bernholdt, A. Bibireata, V. Choppella, D. Cociorva, X. Gao, R. Harrison, S. Hirata, S. Krishnamoorthy, S. Krishnan, C. chung Lam, Q. Lu, M. Nooijen, R. Pitzer, J. Ramanujam, P. Sadayappan, A. Sibiryakov, Synthesis of high-performance parallel programs for a class of ab initio quantum chemistry models, Proceedings of the IEEE 93 (2) (2005) 276–292, https://doi.org/10.1109/JPROC.2004.840311.

## 第16章 分子性质

量子化学计算的一个重要方面是预测分子性质。通常，计算分子性质主要有两种方法：基于波函数的某些算符的期望值，以及分子能量的导数。

给定一个算符，例如自旋平方算符或动量算符，该算符的期望值可以分解为算符积分和波函数密度矩阵的计算。

对于分子能量的导数，这一类别包括分子力（核梯度）、电子自旋共振（ESR）和核磁共振（NMR）等性质。分子力，也称为核梯度，是能量对分子中原子坐标的导数。这一性质特别有用，因为它经常用于几何优化和分子动力学模拟。

计算解析核梯度有几种方法。一种方法是利用微扰理论来评估能量导数的解析梯度程序。或者，可以采用自动微分（AD）技术来计算导数。在本章中，我们将使用微扰理论来计算Hartree-Fock（HF）方法的核梯度。随后，我们将使用JAX AD技术来计算CCD（耦合簇双激发）方法的核梯度。

为什么我们结合使用解析梯度程序和AD技术，而不是普遍应用AD？虽然可以从头开发AD并用其计算HF导数，但我们选择混合方法是为了演示如何将AD技术定制并集成到现有的Python项目中。这种AD定制涉及JAX库的几个高级特性，这是对第5章JAX包介绍的扩展。

### 16.1 单粒子算符的分子性质

计算与单电子算符期望值相关的分子性质是直接的。这些性质可以表示为原子轨道（AO）积分和单粒子约化密度矩阵的乘积。例如，偶极矩、实空间电子密度和分子静电势（MEP）等性质都属于这一类。

MEP是研究分子反应性的宝贵工具。让我们用MEP来演示如何根据积分和密度矩阵计算这些性质。特定位置的MEP可以通过张量收缩计算：

$$V_{\text{MEP}}(\mathbf{r}) = \int \frac{\rho(\mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|} d\mathbf{r}' - \sum_A \frac{Z_A}{|\mathbf{r} - \mathbf{R}_A|}$$
$$= \sum_{\mu\nu} V_{\mu\nu}(\mathbf{r})\gamma_{\nu\mu} - \sum_A \frac{Z_A}{|\mathbf{r} - \mathbf{R}_A|}, \quad (16.1)$$

其中

$$V_{\mu\nu}(\mathbf{r}) = \int \frac{\mu^*(\mathbf{r}')\nu(\mathbf{r}')}{|\mathbf{r} - \mathbf{r}'|} d\mathbf{r}'. \quad (16.2)$$

这个积分可以使用第12章引入的单电子库仑积分函数 `coulomb_1e_MD` 来计算。MEP的计算代码可以实现如下。

```python
from pychem_book.chap12.analytical_integrals.v5.basis import Molecule, CGTO
from pychem_book.chap12.analytical_integrals.v5 import coulomb_1e_MD
from pychem_book.chap13.simple_scf import SCFWavefunction

def eval_mep(mol: Molecule, gtos: List[CGTO], wfn: SCFWavefunction, grids):
    dist = np.linalg.norm(grids[:,None,:] - mol.coordinates, axis=2)
    mep = -np.einsum('z,gz->g', np.array(mol.nuclear_charges), 1./dist)

    dm = wfn.density_matrices
    for i, r in enumerate(grids):
        v = coulomb_1e_MD.get_matrix(gtos, r)
        mep[i] += np.einsum('ij,ji->', v, dm)
    return mep
```

使用这个函数，我们可以计算均匀网格上的MEP，然后使用第3章介绍的可视化工具来显示MEP。例如，以下脚本生成一个cube文件，然后可以使用JMol、VMD或其他可视化软件进行可视化。

```python
from pychem_book.chap03.render_cube import render_cube
from pychem_book.chap13.simple_scf import RHF, simple_scf
xyz = '''
N -.75 0 0
N 0.75 0 0'''
mol = Molecule.from_xyz(xyz)
gtos = mol.assign_basis({'N': '6-31g'})
model = RHF(mol, gtos)
wfn = scf_iter(model)
boundary = [[-5., 5.],
            [-5., 5.],
            [-5., 5.]]
mesh = [20, 20, 20]
mgrids = np.mgrid[[slice(r[0], r[1], m*1j) for r, m in zip(boundary, mesh)
                  ]]
grids = mgrids.reshape(3, -1).T
rho = eval_density(mol, gtos, wfn, grids).reshape(mesh)
mep = eval_mep(mol, gtos, wfn, grids).reshape(mesh)

origin = mgrids[:,0,0,0]
voxel = np.array([mgrids[:,1,0,0] - origin,
                  mgrids[:,0,1,0] - origin,
                  mgrids[:,0,0,1] - origin])

with open('mep.cub', 'w') as f:
    render_cube(mol.elements, mol.coordinates, voxel, origin, mep)
```

### 16.2 解析核梯度

#### 16.2.1 Hartree-Fock导数的基本方程

Hartree-Fock方法的核梯度可以使用微扰理论进行解析评估。限制性HF（RHF）能量可以用占据的HF轨道表示：

$$E = \sum_i h_{ii}^{\text{core}} + \frac{1}{2} \sum_{ij} (ii||jj) + E_{\text{nn}},$$

其中HF轨道服从正交归一性约束

$$\mathbf{C}^\dagger \mathbf{S} \mathbf{C} - \mathbf{1} = 0.$$

为了优化HF轨道，我们可以使用拉格朗日量来纳入归一性约束

$$\mathcal{L} = E(\mathbf{C}) - \sum_{ij} e_{ij} (\mathbf{C}^\dagger \mathbf{S} \mathbf{C} - \mathbf{1})_{ij}.$$

分子轨道的驻值条件为

$$\frac{\partial \mathcal{L}}{\partial \mathbf{C}} = 0.$$

这导出了Hartree-Fock-Roothaan方程

$$\mathbf{FC} = \mathbf{SCe}. \quad (16.7)$$

对于*正则HF轨道*，拉格朗日乘子 $e$ 是一个对角矩阵。

在计算能量对核坐标的导数时，我们可以使用拉格朗日量来替换能量 $E$。这导致了以下能量导数方程：

$$\frac{dE(\mathbf{C})}{dX_A} = \frac{d\mathcal{L}}{dX_A} = \frac{\partial\mathcal{L}}{\partial X_A} + \frac{\partial\mathcal{L}}{\partial C} \frac{dC}{dX_A}. \quad (16.8)$$

通过应用驻值条件（16.6）和RHF能量（16.3），能量导数可以计算如下：

$$\frac{dE(\mathbf{C})}{dX_A} = \frac{\partial\mathcal{L}}{\partial X_A} = \sum_i \frac{\partial h_{ii}^{\text{core}}}{\partial X_A} + \frac{1}{2} \sum_{ij} \left( \frac{\partial(ii|jj)}{\partial X_A} - \frac{\partial(ij|ji)}{\partial X_A} \right) + \frac{\partial E_{\text{nn}}}{\partial X_A} - \sum_i e_i (\mathbf{C}^\dagger \frac{\partial\mathbf{S}}{\partial X_A} \mathbf{C})_{ii}. \quad (16.9)$$

然后我们利用密度矩阵 $\mathbf{D}$

$$D_{\nu\mu} = 2 \sum_i^{n/2} C_{\nu i} C_{\mu i}, \quad (16.10)$$

和能量加权密度矩阵 $\mathbf{D}^e$

$$D_{\nu\mu}^e = 2 \sum_i^{n/2} e_i C_{\nu i} C_{\mu i}, \quad (16.11)$$

来重写式（16.9）所示的能量导数表达式：

$$\sum_i \frac{\partial h_{ii}^{\text{core}}}{\partial X_A} = \sum_{\mu\nu} D_{\nu\mu} \frac{\partial h_{\nu\mu}^{\text{core}}}{\partial X_A} \quad (16.12)$$

$$J^{(X_A)} = \sum_{ij} \frac{\partial(ii|jj)}{\partial X_A} = \sum_{\mu\nu\kappa\lambda} D_{\nu\mu} D_{\lambda\kappa} \frac{\partial(\mu\nu|\kappa\lambda)}{\partial X_A} \quad (16.13)$$

$$K^{(X_A)} = \sum_{ij} \frac{\partial(ij|ji)}{\partial X_A} = \sum_{\mu\nu\kappa\lambda} \frac{1}{2} D_{\lambda\mu} D_{\nu\kappa} \frac{\partial(\mu\nu|\kappa\lambda)}{\partial X_A} \quad (16.14)$$

$$\sum_i e_i (\mathbf{C}^\dagger \frac{\partial\mathbf{S}}{\partial X_A} \mathbf{C})_{ii} = \sum_{\mu\nu} D_{\nu\mu}^e \frac{\partial S_{\mu\nu}}{\partial X_A}. \quad (16.15)$$

关于Hartree-Fock方法中核梯度的详细推导，请参考Szabo所著《现代量子化学》一书中的附录C。

#### 16.2.2 积分的导数

积分的导数与基函数对电子坐标的导数相关。考虑一个以原子 $A$ 为中心的笛卡尔高斯函数：

$$\chi_{m_x m_y m_z, A}(\mathbf{r}) = (x - X_A)^{m_x} (y - Y_A)^{m_y} (z - Z_A)^{m_z} e^{-\alpha |\mathbf{r} - \mathbf{R}_A|^2}. \tag{16.16}$$

该基函数对核坐标的导数可以转换为对电子坐标的导数：

$$\frac{\partial}{\partial X_B} \chi_{m_x m_y m_z, A} = \begin{cases} -\frac{\partial}{\partial x} \chi_{m_x m_y m_z, A}, & A = B \\ 0, & A \neq B \end{cases}. \tag{16.17}$$

这些导数可以表示为两个笛卡尔高斯函数的组合（对于 $s$ 型函数除外）：

$$\frac{\partial}{\partial x} \chi_{m_x m_y m_z, A} = l \chi_{m_x-1, m_y m_z} - 2\alpha \chi_{m_x+1, m_y m_z}. \tag{16.18}$$

利用这个方程，我们可以用两个标准积分来计算积分的导数。

使用第12章开发的积分程序来实现积分导数的代码并不困难。为简单起见，本章将不重复积分程序。相反，我们将利用 PySCF 包来计算这些积分导数。

PySCF 包在其 `Mole` 类中提供了一个通用的积分求值器 `.intor()`。通过指定积分函数的名称，`Mole.intor` 可以生成一个表示分子中所有基函数积分的张量。例如，命令 `mol.intor('int1e_ipovlp')` 计算的是在 bra 函数上对电子坐标求导的重叠型积分：

$$\langle \nabla \chi_\mu | \chi_\nu \rangle.$$

这里，符号 `ip` 代表算符 $i\hat{p}$，它等于算符 $\nabla$。PySCF 可以同时处理三个笛卡尔方向的导数，生成一个形状为 $(3, N, N)$ 的数组。除了重叠积分的导数外，表 16.1 列出了核梯度计算所需的其他积分。你可以查阅 PySCF 文档 [1] 以获取支持的积分的完整列表。

请注意，表 16.1 中列出的所有积分都是作为 *对电子坐标的导数* 在 bra 函数上计算的。为了通过变换 (16.17) 计算核坐标的导数，我们必须确定每个基函数关联的原子中心。在 PySCF 中，与同一原子关联的基函数被分组在一起。该包提供了一个方法 `Mole.aoslice_by_atom()` 来确定每个原子的第一个和最后一个基函数的位置。例如，对于重叠积分，坐标变换由下式给出：

$$\frac{\partial S_{\mu\nu}}{\partial X_A} = -\langle \nabla_x \chi_{\mu_A} | \chi_\nu \rangle - \langle \nabla_x \chi_{\nu_A} | \chi_\mu \rangle^* \quad (16.19)$$

相应的 Python 代码是：

```python
def grad_overlap(mol, atom_id):
    s1 = mol.intor('int1e_ipovlp')
    p0, p1 = mol.aoslice_by_atom()[atom_id,2:4]
    s_A = np.zeros((3, nao, nao))
    s_A[:,p0:p1] = -s1[:,p0:p1]
    return s_A + s_A.transpose(0, 2, 1)
```

四指标电子排斥积分的导数计算与重叠积分类似。相关的函数名是 int2e_ip1。该函数提供了四指标张量中第一个指标处基函数的导数。四个指标按照化学家的记号排列。为了对称化积分张量，执行两次转置以将导数分布到其余三个指标上。

```python
eri1 = mol.intor('int2e_ip1')
p0, p1 = mol.aoslice_by_atom()[atom_id,2:4]
eri_A = np.zeros((3, nao, nao, nao, nao))
eri_A[:,p0:p1] = -eri1[:,p0:p1]
eri_A = eri_A + eri_A.transpose(0,2,1,3,4)
eri_A = eri_A + eri_A.transpose(0,3,4,1,2)
```

$h^{\text{core}}$ 算符由动能算符和核吸引算符组成。动能积分的导数与重叠积分的导数类似。对于核吸引算符 $V_{\text{nuc}}$，计算需要同时考虑作用于基函数的导数和算符本身的导数：

$$\frac{\partial V_{\text{nuc}}}{\partial X_A} = \frac{\partial}{\partial X_A} \frac{-Z_A}{|\mathbf{r} - \mathbf{R}_A|} = -\nabla_x \frac{-Z_A}{|\mathbf{r} - \mathbf{R}_A|} \quad (16.20)$$

然后使用分部积分公式将方程 (16.20) 转换为基函数的导数：

$$-\langle\mu|\nabla_x \frac{-Z_A}{|\mathbf{r}-\mathbf{R}_A|}|\nu\rangle = \langle\nabla_x\mu|\frac{-Z_A}{|\mathbf{r}-\mathbf{R}_A|}|\nu\rangle + \langle\mu|\frac{-Z_A}{|\mathbf{r}-\mathbf{R}_A|}|\nabla_x\nu\rangle. \quad (16.21)$$

$h^{\text{core}}$ 积分的程序可以实现为：

```python
def grad_hcore(mol, atom_id):
    # derivatives of T + V on bra
    hcore_partial = mol.intor('int1e_ipkin') + mol.intor('int1e_ipnuc')
    with mol.with_rinv_at_nucleus(atom_id):
        v = mol.intor('int1e_iprinv') * -mol.atom_charge(atom_id)
    p0, p1 = mol.aoslice_by_atom()[atom_id,2:4]
    v[:,p0:p1] -= hcore_partial[:,p0:p1]
    return v + v.transpose(0, 2, 1)
```

#### 16.2.3 RHF 能量的核梯度

在评估方程 (16.9) 中的 HF 核梯度时，我们可以利用积分内的置换对称性来简化计算。例如，项 $K^{(X_A)}$ 可以简化为：

$$K^{(X_A)} = \sum_{\mu\nu\kappa\lambda} \frac{1}{2} D_{\lambda\mu} D_{\nu\kappa} ((\frac{\partial\mu}{\partial X_A}|\kappa\lambda) + (\mu|\frac{\partial\nu}{\partial X_A}|\kappa\lambda) + (\mu\nu|\frac{\partial\kappa}{\partial X_A}|\lambda) + (\mu\nu\kappa|\frac{\partial\lambda}{\partial X_A}))$$
$$= -4 \sum_{\mu\nu\kappa\lambda} \frac{1}{2} D_{\lambda\mu} D_{\nu\kappa} ((\nabla_X\mu_A)|\kappa\lambda). \quad (16.22)$$

类似的变换可以应用于 $J^{(X_A)}$ 项和重叠项。通过将这些简化与我们之前介绍的积分函数相结合，我们可以推导出 RHF 核梯度的程序。

```python
def grad_hf_energy(mol, mo_energy, mo_coeff, nocc):
    mo_o = mo_coeff[:,:nocc]
    dm = einsum('pi,qi->pq', mo_o, mo_o) * 2
    dme = einsum('pi,i,qi->pq', mo_o, mo_energy[:nocc], mo_o) * 2
    eri1 = mol.intor('int2e_ip1')
    j = einsum('xpqrs,sr->xpq', eri1, dm)
    k = einsum('xpqrs,qr->xps', eri1, dm)
    vhf = j - k * .5
    s1 = mol.intor('int1e_ipovlp')

    aoslices = mol.aoslice_by_atom()
    de = np.zeros((mol.natm, 3))
    for k in range(mol.natm):
        p0, p1 = aoslices[k,2:]
        h1 = grad_hcore(mol, k)
        de[k] += np.einsum('xij,ji->x', h1, dm)
        de[k] += np.einsum('xij,ji->x', -vhf[:,p0:p1], dm[:,p0:p1]) * 2
        de[k] -= np.einsum('xij,ji->x', -s1[:,p0:p1], dme[:,p0:p1]) * 2

    coords = mol.atom_coords()
    Z = mol.atom_charges()
    de_nuc = jax.grad(nuclear_repulsion_energy)(coords, Z)    # (1)
    return de + de_nuc

def nuclear_repulsion_energy(coords, z):
    rr = coords[:,None,:] - coords
    zz = z[:,None] * z
    tril = np.tril_indices(len(z), -1)
    d = jnp.linalg.norm(rr[tril], axis=1)
    return (zz[tril] / d).sum()
```

在第 (1) 行，我们利用 JAX 库的自动微分（autodiff）特性来计算核排斥能的梯度。该函数在第5章的第5.3节中已经讨论过。

给定零阶 HF 结果，我们可以利用 `grad_hf_energy` 函数来计算 RHF 能量的核梯度。

```python
import pyscf
mol = pyscf.M(atom='N 0. 0 0; N 1.5 0 0', basis='ccpvdz')
mf = mol.RHF().run()
nocc = mol.nelectron // 2
de = grad_hf_energy(mol, mf.mo_energy, mf.mo_coeff, nocc)
```

结果可以使用有限差分法进行验证。

```python
def finite_diff(mol, i_j, delta=1e-2):
    mol = mol.copy()
    coords = mol.atom_coords()
    coords[i_j] += .5 * delta
    mol.set_geom_(coords, unit='Bohr')
    mf = mol.RHF(verbose=0).run()
    ehf0 = mf.e_tot

    coords[i_j] -= delta
    mol.set_geom_(coords, unit='Bohr')
    mf = mol.RHF(verbose=0).run()
    ehf1 = mf.e_tot
```

表 16.1 核梯度积分的 PySCF 积分名称代码。

| 函数名 | 表达式 |
| :--- | :--- |
| int1e_ipovlp | $\langle \nabla \mu | \nu \rangle$ |
| int1e_ipkin | $\langle \nabla \mu | \frac{1}{2} \nabla^2 | \nu \rangle$ |
| int1e_ipnuc | $\langle \nabla \mu | V_{\text{nuc}} | \nu \rangle$ |
| int1e_iprinv | $\langle \nabla \mu | \frac{1}{|\mathbf{r} - \mathbf{R}|} | \nu \rangle$ |
| int2e_ip1 | $\langle \nabla \mu, \nu | \kappa \lambda \rangle$ |

return (ehf0 - ehf1) / delta

for i in range(mol.natm):
    for j in range(3):
        diff1 = de[i,j] - finite_diff(mol, (i, j))
        diff2 = de[i,j] - finite_diff(mol, (i, j), 0.5e-2)
        print(i, j, diff1, diff2)

#### 16.2.4 使用有限差分法计算核梯度

在量子化学中，用于计算解析核梯度的程序通常很复杂。通过与有限差分法获得的结果进行比较来验证这些程序的正确性至关重要。有限差分梯度应使用两点模板计算，因为该公式仅引入二次误差：

$$f' = \frac{f(x+h) - f(x-h)}{2h} + O(h^2). \quad (16.23)$$

应为两点模板选择合适的步长 $h$。虽然较小的步长有助于最小化高阶项的影响，但过小的步长可能会放大公式 (16.23) 中减法带来的误差，从而导致数值误差增大。

有限差分梯度和解析梯度的结果接近，但存在细微差异。在这种情况下，我们如何确保解析梯度的正确性？

考虑到两点模板公式中的二次误差项，有限差分结果与解析结果之间的差异应随步长呈二次方变化。这种二次变化是解析梯度正确性的可靠指标。如果差异不遵循二次趋势，通常表明存在以下几种可能的问题：

- 解析梯度程序可能不正确。
- 步长可能太小，导致单点计算的精度成为主导因素。这通常发生在单点计算的收敛性或其他阈值设置不够严格时。
- 解析梯度程序中可能缺少某些隐式依赖于分子几何结构的量。
- 某些量可能没有随分子几何结构连续平滑地变化。

如果我们使用数值积分公式计算积分，可能会遇到后两个问题。例如，密度泛函理论中的交换相关泛函是在网格上进行数值评估的。这些网格的坐标和权重都受核坐标的影响。此外，为了减少计算成本，通常会丢弃权重较小的网格，这可能导致其随分子几何结构的变化不连续。这些误差在平衡几何结构附近可能变得显著，尤其是在与这些区域接近零的核梯度相比时。为了确保解析核梯度的高精度，必须明确考虑所有变量的导数，并避免丢弃网格。

#### 16.2.5 一阶分子轨道

这里，我们采用微扰理论的术语，将分子轨道的导数称为一阶轨道。虽然计算核梯度不需要一阶轨道，但它们通常涉及各种二阶性质，例如核海森矩阵和核磁共振（NMR）。如果您对二阶性质的计算感兴趣，可以在量子化学教科书 [2] 中找到更多关于方法的细节。下面，我们将重点介绍一阶轨道的数值程序。

一阶轨道的系数可以从 Hartree-Fock-Roothaan 方程的一阶展开中推导出来：

$$\mathbf{F}^1\mathbf{C}^0 + \mathbf{F}^0\mathbf{C}^1 = \mathbf{S}^1\mathbf{C}^0e^0 + \mathbf{S}^0\mathbf{C}^1e^0 + \mathbf{S}^0\mathbf{C}^0e^1. \quad (16.24)$$

作为求解此方程的标准方法，我们可以将零阶分子轨道（MO）作为基函数来变换方程。这导出了第一阶轨道的虚-占据块方程：

$$F_{ai}^1 + e_a^0 C_{ai}^1 = S_{ai}^1 e_i^0 + C_{ai}^1 e_i^0. \quad (16.25)$$

占据-占据块和虚-虚块可以通过从正交性约束导出的一阶方程来确定：

$$(\mathbf{C}^1)^\dagger + \mathbf{S}^1 + \mathbf{C}^1 = 0 \rightarrow \begin{cases} C_{ij}^1 = -\frac{1}{2} S_{ij}^1 & i, j \in \text{occupied} \\ C_{ab}^1 = -\frac{1}{2} S_{ab}^1 & a, b \in \text{virtual} \end{cases}. \quad (16.26)$$

结合公式 (16.25) 和 (16.26)，我们推导出闭壳层 RHF 模型的耦合微扰 Hartree-Fock (CPHF) 方程：

$$(e_a - e_i)C_{ai}^1 + \sum_{bj} (4(ai|jb)C_{bj}^1 - (ab|ji)C_{bj}^1 - (aj|bi)C_{bj}^1) = -f_{ai}, \quad (16.27)$$

其中

$$f_{ai} = \frac{\partial h_{ai}^{\text{core}}}{\partial X_A} + \sum_j \frac{2\partial(ai|jj)}{\partial X_A} - \frac{\partial(aj|ji)}{\partial X_A} - \frac{\partial S_{ai}}{\partial X_A} e_i^0 - \sum_{jk} (2(ai|jk) - (ak|ji))S_{kj}^1. \quad (16.28)$$

尽管公式 (16.28) 中的四指标积分是在 MO 基组中表示的，但没有必要显式地构建这些 MO 积分。可以采用更高效的方法：

1.  首先，在原子轨道（AO）基组中计算积分；
2.  接下来，在 AO 基组中执行积分张量和密度矩阵之间的张量缩并；
3.  最后，将积分从 AO 基组变换到 MO 基组。

在此过程中，我们可以利用积分和密度矩阵中的置换对称性来进一步降低计算成本。例如，公式 (16.28) 中的项 $\frac{\partial(aj|ji)}{\partial X_A}$ 可以重新表述为：

$$\sum_j \frac{\partial(aj|ji)}{\partial X_A} = \sum_{\mu\lambda} C_{\mu a} C_{\lambda i} \left( \frac{1}{2} \sum_{\nu\kappa} D_{\nu\kappa} \frac{\partial(\mu\nu|\kappa\lambda)}{\partial X_A} \right)$$
$$= \frac{1}{2} \sum_{\mu\lambda} C_{\mu a} C_{\lambda i} (1 + P(\mu, \lambda))$$
$$\cdot \sum_{\nu\kappa} \left( D_{\nu\kappa} ((\nabla_X \mu_A) \nu | \kappa \lambda) + D_{\nu\kappa} ((\nabla_X \nu_A) \mu | \kappa \lambda) \right). \quad (16.29)$$

以类似方式重新表述公式 (16.28) 的其他项后，我们可以继续实现公式 (16.28) 的计算程序。

```python
def _fock_partial_deriv(mol, mo_coeff, nocc):
    nao, nmo = mo_coeff.shape
    mo_o = mo_coeff[:,:nocc]

    eri1 = mol.intor('int2e_ip1')
    eri = mol.intor('int2e')
    dm = einsum('pi,qi->pq', mo_o, mo_o) * 2
    j = einsum('xpqrs,sr->xpq', eri1, dm)
    k = einsum('xpqrs,qr->xps', eri1, dm)
    vhf1 = j - k * .5
    s1 = mol.intor('int1e_ipovlp')

    aoslices = mol.aoslice_by_atom()
    s1_buf = []
    f1_buf = []
    for ia in range(mol.natm):
        sh0, sh1, p0, p1 = aoslices[ia]
        s1ao = np.zeros((3, nao, nao))
        s1ao[:,p0:p1] -= s1[:,p0:p1]
        s1ao[:,:,p0:p1] -= s1[:,p0:p1].transpose(0,2,1)
        s1_buf.append(s1ao)

        j = einsum('xpqrs,qp->xrs', eri1[:,p0:p1], dm[:,p0:p1])
        k = einsum('xpqrs,sp->xrq', eri1[:,p0:p1], dm[:,p0:p1])
        v1 = -(j - k * .5)
        v1[:,p0:p1] -= vhf1[:,p0:p1]
        v1 = v1 + v1.transpose(0,2,1)
        sl_oo = einsum('pi,xpq,qj->xij', mo_o, s1ao, mo_o)
        sl_oo = einsum('pi,xij,qj->xpq', mo_o, sl_oo, mo_o) * 2
        fock1 = grad_hcore(mol, ia) + v1 - get_vhf(eri, sl_oo)
        f1_buf.append(fock1)
    return np.vstack(f1_buf), np.vstack(s1_buf)

def get_vhf(eri, dm):
    j = einsum('pqrs,xqp->xrs', eri, dm)
    k = einsum('pqrs,xqr->xps', eri, dm)
    return j - k * .5
```

CPHF 方程 (16.27) 本质上是一个线性方程

$$(\mathbf{I} + \mathbf{A})x = \mathbf{b}. \quad (16.30)$$

该方程可以使用 Krylov 线性方程求解器求解，这将在第 16.3 节中讨论。为了求解 CPHF 方程，我们实现了一个自定义的矩阵-向量函数，其中包含了公式 (16.27) 中的因子 $(e_a - e_i)$。计算一阶分子轨道的程序如下所示。

```python
from .krylov import solve_krylov

def solve_mo1(mo_energy, mo_coeff, nocc):
    nao, nmo = mo_coeff.shape
    nvir = nmo - nocc
    mo_o = mo_coeff[:,:nocc]
    mo_v = mo_coeff[:,nocc:]
    e_o = mo_energy[:nocc]
    e_v = mo_energy[nocc:]

    eri = mol.intor('int2e')
    def matvec(x):
        x = x.reshape(-1,nvir,nocc)
        dm = einsum('pi,xij,qj->xpq', mo_v, x, mo_o) * 2
        dm = dm + dm.transpose(0, 2, 1)
        vhf = einsum('pi,xpq,qj->xij', mo_v, get_vhf(eri, dm), mo_o)
        vhf /= e_v[:,None] - e_o
        return vhf.ravel()
```

### 16.3 Krylov 子空间线性方程求解器

许多量子化学问题可以表述为涉及方阵 $A$ 和向量 $b$ 的线性方程，

$$x + Ax = b. \tag{16.31}$$

通常，矩阵 $A$ 要么计算成本过高，要么太大而无法完全存储在内存中。在这种情况下，直接构建矩阵 $A$ 然后使用传统的稠密矩阵线性代数技术来求解线性方程是不切实际的。取而代之的是，矩阵 $A$ 由一个计算 $A$ 与 $x$ 乘积的函数来表示。为了找到线性方程 (16.31) 的解，我们必须依赖迭代方法。

一种方法是将问题重新表述为不动点迭代问题：

$$x = b - Ax.$$

不动点迭代可以使用 DIIS 方法加速。或者，可以采用 Krylov 子空间方法来迭代求解该方程 [3,4]。

矩阵 $A$ 和向量 $b$ 的 Krylov 空间 $\{v_0, v_1, ..., v_{n-1}\}$ 通过递归的矩阵-向量乘法生成：

$$v_0 = b,$$
$$v_{i+1} = Av_i.$$

解 $x$ 可以用基向量表示为：

$$x = \sum_i c_i v_i.$$

通过使用基向量 $v$ 来表示 $A$ 和 $b$，我们可以推导出关于系数 $c$ 的线性方程：

$$\sum_i (v_j \cdot v_i + v_j \cdot A \cdot v_i) c_i = v_j \cdot b.$$

这个线性方程可以被高效地求解以确定解 $x$。

从数学上讲，这个方法相当直接。然而，在实际应用中必须考虑几个技术问题：

- 重复应用矩阵-向量乘法的过程可能导致基向量中出现巨大的数值。此外，生成的基向量可能接近线性相关，这会在后续的线性代数计算中引起数值问题。为了解决这个问题，每次生成新向量时，都需要检查现有基向量之间的线性相关性。如果检测到线性相关性，则应停止生成 Krylov 空间。
- 在求解子空间线性方程 (16.36) 之前，并非必须生成所有线性无关的基向量 $v$。通常，一个相对较小的 Krylov 子空间就足以达到所需的精度。为了有效地截断 Krylov 子空间，我们可以在每次生成新基向量时求解子空间方程 (16.36) 并计算残差

$$\sigma = Ax_i - b$$

如果残差的大小低于收敛阈值，则可以停止基向量的生成迭代。

函数 `solve_krylov` 可以实现如下：

```python
def solve_krylov(A, b, tol=1e-5, maxiter=50):
    vs = [b]
    hv = []
    h = np.empty((maxiter, maxiter))
    g = np.empty(maxiter)
    c = []

    for cycle in range(maxiter):
        # Generate new vector in Krylov subspace and orthogonalize it
        v1 = A(vs[-1])
        hv.append(v1 + vs[cycle]) # (I+A)*v
        for v in vs:
            v1 -= v * np.dot(v, v1)
        # Add to subspace if it linearly independent to others
        v_norm = np.linalg.norm(v1)
        if v_norm < 1e-10:
            break
        v1 /= v_norm
        vs.append(v1)

        for i in range(cycle+1):
            h[i,cycle] = np.dot(vs[i], hv[cycle])
            h[cycle,i] = np.dot(vs[cycle], hv[i])
        g[cycle] = np.dot(vs[cycle], b)
        c = np.linalg.solve(h[:cycle+1,:cycle+1], g[:cycle+1])

        residual = -b
        for i, ci in enumerate(c):
            # Reuse hv vectors to reduce the matvec A(x)
            residual += hv[i] * ci
        norm = np.linalg.norm(residual)
        print(f'krylov {cycle=} residual={norm:.5g}')
        if norm < tol:
            break
    else:
        raise RuntimeError('solve_krylov not converged')

    x = np.zeros_like(b)
    for i, ci in enumerate(c):
        x += vs[i] * ci
    return x
```

让我们考虑如何将初始猜测纳入线性方程求解器。给定一个初始猜测 $x_0$，原始线性方程的解可以写为 $x = x_0 + x'$。然后我们可以将线性方程 (16.31) 重写为

$x' + Ax' = b - Ax_0 - x_0.$ (16.38)

通过调整向量 $b$，我们可以对 $x'$ 使用相同的 Krylov 子空间求解器，从而得到函数的修订版本：

```python
def solve_krylov(A, b, x0=None, tol=1e-5, maxiter=50):
    if x0 is not None:
        x = solve_krylov(A, b-A(x0)-x0, tol=tol, maxiter=maxiter)
        return x + x0
    ...
```

Krylov 子空间迭代方法可能会遇到收敛问题。在有限的迭代次数内，生成的 Krylov 空间可能无法充分表示线性方程的解。为了解决收敛问题，一种方法是使用未收敛的结果作为初始猜测，然后重新应用求解器。或者，我们可以使用未收敛的结果作为不动点迭代方程 (16.32) 的初始猜测，并使用 DIIS 来寻找解。

方程 (16.31) 的基本假设是矩阵 $A$ 相对于单位矩阵是“较小”的，本质上是作为单位矩阵的扰动项。然而，这个假设在实践中可能并不总是成立，Krylov 求解器可能并不总是导致收敛的解。为了调整扰动矩阵 $A$ 的强度，我们可以引入一个对角矩阵 $d$ 并将线性方程重写为

$x + (I + d)^{-1}(A - d)x = (I + d)^{-1}b.$ (16.39)

通过选择合适的对角矩阵 $d$，可以加速 Krylov 子空间迭代的收敛。

对于具有挑战性的线性方程，可能需要结合前面提到的技术，以及第 4 章中讨论的其他稀疏矩阵求解器，才能实现收敛。

### 16.4 使用自动微分计算核梯度

计算核梯度的一种新兴方法是自动微分（AD）。通常，在 Python 程序中应用 AD 有两种方法：

- 完全基于 AD 库（如 JAX 或 PyTorch）开发一个包。
- 将 AD 功能集成到具有解析梯度的现有程序中。

第一种方法使得 AD 可以应用于几乎所有参数。然而，它需要编写大量代码来建立基本框架。在实践中，新的研究通常建立在现有的代码库之上，其中许多代码库并非使用 AD 库开发的。为了有效利用 AD，通常需要将硬编码的微分程序集成到 AD 工具包中。混合 AD 方法在量子化学应用中特别有用 [5–8]。

常见的 AD 库如 PyTorch、JAX 和 TensorFlow 都提供了自定义 AD 的功能。我们应该为混合 AD 代码选择哪个工具？

与遵循 Python 面向对象编程风格的 PyTorch 不同，JAX 编程采用函数式编程（FP）方法。如果你不熟悉 FP 编码风格，最初使用 JAX 可能会感到挑战。在这种情况下，FP 教科书 *SICP in Python* [9] 可以成为学习 Python 中 FP 的有用资源。

使用 AD 计算导数有两种模式：*前向模式* 和 *反向模式*。给定一个向量作为输入，前向模式 AD 计算 *雅可比向量积*（JVP），而反向模式 AD 计算 *向量雅可比积*（VJP）。这两种 AD 模式采用不同的策略来定制函数导数。正如我们将看到的，前向模式 AD 往往更直接地用于定制 AD 规则。与反向模式 AD 相比，使用前向模式 AD 实现的函数通常保持更接近原始程序的结构。

PyTorch 仅支持反向模式进行 AD 定制。而 JAX 同时支持前向模式和反向模式 AD。它提供了将导数规则从正向模式自动转换为反向模式的能力。这一特性为开发 JAX AD 程序提供了更灵活的方式。在后续示例中，我们将演示如何使用 JAX 库定制导数规则。

JAX AD 定制中的一项基本任务是将不可 JAX 转换的函数重写为可 JAX 转换的函数。术语 *JAX-transformable* 指的是 JAX 可以操作以生成反向模式微分代码的函数或操作。通常，在 JAX 中实现自定义导数规则的过程可以通过以下步骤进行：

1. 清理和重构程序，确保其遵循 JAX FP 风格。这包括将所有 NumPy 和 SciPy 函数替换为它们的 JAX 等效函数。
2. 识别需要定制的变量和函数。
3. 利用 `custom_jvp` 和 `custom_vjp` API 来实现这些自定义导数规则。
4. 优化反向传播过程。

让我们以第 15 章开发的 CCD 程序为例。CCD 能量的核梯度取决于积分的导数和 Hartree-Fock 能量的梯度。考虑到量子化学积分的复杂性和计算成本，利用现有的积分库来计算积分（及其导数）比使用 JAX 库从头开发积分程序更为实际。尽管 Hartree-Fock 部分的核梯度可以使用 AD 生成，但为了演示 AD 定制的功能，我们利用第16.2.1节中开发的Hartree-Fock解析梯度程序来计算Hartree-Fock部分的梯度。

## 步骤1：根据JAX函数式编程风格重构程序

此步骤涉及以下检查和修改：

-   为每个函数创建明确的输入参数列表和清晰定义的输出。JAX会追踪输入和输出以建立函数的导数规则。例如，第15章第15.2节中CCD程序的主函数`CCD_solve`最初定义为：

```python
def CCD_solve(mf, conv_tol=1e-5, max_cycle=100):
    ...
    return e_ccd, t2
```

为了明确指定计算CCD总能量相对于原子坐标的函数，应在参数列表中包含`coords`变量。因此，`CCD_solve`的函数签名更新为：

```python
def CCD_solve(coords, mf, conv_tol=1e-5, max_cycle=100):
    ...
    return e_ccd
```

第二个参数`mf`以及其余关键字参数可以保留在函数的参数列表中。在执行JAX雅可比计算时，这些参数会被排除。类似地，`mo_integrals`的函数签名也需要重写以反映其对`coords`的依赖：

```python
def mo_integrals(coords, mf: pyscf.scf.hf.RHF):
    ...
    return H
```

-   消除每个函数内的任何副作用。这意味着函数不应修改导数计算所依赖的输入参数或全局变量。理想情况下，为了融入函数式编程风格，最好也移除任何副作用，包括对不可微分输入参数的修改。在当前的CCD程序中，函数已经是*无副作用*的。无需进一步操作。

-   避免任何就地修改。虽然对局部变量的就地修改不被视为函数的副作用，但它们会干扰JAX追踪中间变量状态的能力。在`update_CCD_amplitudes`函数中，有几条语句涉及就地操作。这些应被重写以确保与JAX追踪能力的兼容性。例如，以下语句涉及对局部变量的就地修改：

### 16.4 使用自动微分计算核梯度

```python
Fvv[np.diag_indices(nvir)] -= e_v
t2out += .5 * einsum('ijkl,abkl->abij', oooo, t2)
```

这些应改为：

```python
Fvv = Fvv - jnp.diag(e_v)
t2out = t2out + .5 * einsum('ijkl,abkl->abij', oooo, t2)
```

-   用JAX等效函数替换NumPy和SciPy函数。有必要将所有NumPy和SciPy函数实例替换为它们的JAX对应函数，以确保与JAX自动微分的兼容性。例如，所有`np.einsum`的出现都应替换为`jax.numpy.einsum`。

在纳入这些修改后，我们获得了一个适应JAX函数式编程风格的重构CCD程序。

```python
einsum = jnp.einsum

def update_CCD_amplitudes(H, t2, level_shift=0):
    nvir, nocc = t2.shape[1:3]
    fock = H['fock']
    foo = fock[:nocc,:nocc]
    fvv = fock[nocc:,nocc:]
    e_o = foo.diagonal()
    e_v = fvv.diagonal() + level_shift

    Fvv = fvv - .5 * einsum('klcd,bdkl->bc', H['oovv'], t2)
    Foo = foo + .5 * einsum('klcd,cdjl->kj', H['oovv'], t2)
    Fvv = Fvv - jnp.diag(e_v)
    Foo = Foo - jnp.diag(e_o)

    t2out = .25 * H['vvoo']
    t2out = t2out - einsum('bkcj,acik->abij', H['vovo'], t2)
    t2out = t2out + .5 * einsum('bc,acij->abij', Fvv, t2)
    t2out = t2out - .5 * einsum('kj,abik->abij', Foo, t2)
    t2out = t2out + .5 * einsum('klcd,acik,bdjl->abij', H['oovv'], t2, t2)
    t2out = t2out - t2out.transpose(0,1,3,2)
    t2out = t2out - t2out.transpose(1,0,2,3)
    oooo = .5 * einsum('klcd,cdij->ijkl', H['oovv'], t2)
    oooo = oooo + H['oooo']
    t2out = t2out + .5 * einsum('ijkl,abkl->abij', oooo, t2)
    t2out = t2out + .5 * einsum('abcd,cdij->abij', H['vvvv'], t2)
    eijab = e_o + e_o[:,None] - e_v[:,None,None] - e_v[:,None,None,None]
    t2out = t2out / eijab
    return t2out
```

# 694 第16章 分子性质

```python
def get_CCD_corr_energy(H, t2):
    return .25 * einsum('ijab,abij->', H['oovv'], t2)

def mp2(H):
    nocc = H['oooo'].shape[0]
    e_o = H['fock'].diagonal()[:nocc]
    e_v = H['fock'].diagonal()[nocc:]
    eijab = e_o + e_o[:,None] - e_v[:,None,None] - e_v[:,None,None,None]
    t2 = H['vvoo'] / eijab
    e = get_CCD_corr_energy(H, t2)
    return H['e_hf'] + e, t2

def CCD_solve(coords: np.ndarray, mf: pyscf.scf.hf.RHF):
    H = mo_integrals(coords, mf)
    e_ccd, t2 = mp2(H) # 初始猜测
    print(f'E(MP2)={e_ccd}')
    e_hf = H['e_hf']
    for cycle in range(max_cycle):
        t2, t2_prev = update_CCD_amplitudes(H, t2), t2
        e_ccd, e_prev = get_CCD_corr_energy(H, t2) + e_hf, e_ccd
        print(f'{cycle=}, E(CCD)={e_ccd}, dE={e_ccd-e_prev}')
        if jnp.abs(t2 - t2_prev).max() < conv_tol:
            break
    return e_ccd

def mo_integrals(coords, mf: pyscf.scf.hf.RHF): # (1)
    '''物理学家记号下的分子轨道积分 <pq||rs>'''
    mol = mf.mol
    assert jnp.allclose(mol.atom_coords(), coords)
    orb = mf.mo_coeff
    nmo = orb.shape[1]
    eri = mol.intor('int2e', aosym='s1')
    eri = einsum('pqrs,pi,qj,rk,sl->ijkl', eri, orb, orb, orb, orb)
    i2 = jnp.eye(2) # (2)
    eri = einsum('pqrs,ab,cd->parcqbsd', eri, i2, i2).reshape([nmo*2]*4)
    eri = eri - eri.transpose(1,0,2,3)

    no = mol.nelectron
    H = {}
    H['vvoo'] = vvoo = eri[no:,no:,:no,:no]
    H['oovv'] = vvoo.transpose(2,3,0,1)
    H['vovo'] = eri[no:,:no,no:,:no]
    H['oooo'] = eri[:no,:no,:no,:no]
    H['vvvv'] = eri[no:,no:,no:,no:]

    hcore = mol.intor('int1e_kin') + mol.intor('int1e_nuc')
    hcore = einsum('pq,pi,qj->ij', hcore, orb, orb)
    hcore = einsum('pq,ab->paqb', hcore, i2).reshape([nmo*2]*2)
    H['fock'] = hcore + einsum('ipiq->pq', eri[:no,:no,:no,:])
    H['e_hf'] = mf.e_tot
    return H
```

第(1)行中的参数`coords`并未被`mo_integrals`函数显式使用。你可能会想：我们能否像处理典型Python函数那样移除这个参数？答案是否定的。如果我们移除`coords`参数，JAX将无法检测到`mo_integrals`对`coords`的依赖，并在自动微分过程中错误地排除对`mo_integrals`的微分。`mo_integrals`函数对核坐标存在隐式依赖。由于我们需要`mf`对象来提供积分计算，`coords`必须与存储在`mf`中的分子结构保持一致。

在第15章中展示的`mo_integrals`中，我们使用了切片表示法`::2`和`1::2`来为α和β轨道分配分子轨道积分。这些赋值在第(2)行被使用2×2对角矩阵`i2`的`einsum`操作所取代。如果你希望使用花式索引实现赋值代码，可以利用JAX的`.at`和`.set`方法，如下所示。

```python
output = output.at[::2,::2,::2,::2].set(eri)
```

请注意，此代码创建的是输出数组的新副本，而不是就地更新它。`.at`方法应谨慎使用。建议查阅`.at`方法的JAX文档[10]以获取更多详细信息。

为简单起见，我们从CCD迭代函数中移除了DIIS加速。从数学上讲，这只会减慢CCD程序的性能，但不会影响结果。

DIIS模块是面向对象编程范式的典型例子。它跟踪各种中间状态并隐式地修改它们。理论上，这个面向对象函数也可以用函数式编程风格重写。这可以通过在`CCD_solve`函数中暴露DIIS中间状态，并将它们与其他参数一起传递给DIIS外推函数来实现。通过这样做，DIIS方法的前向和后向传播可以被JAX的自动微分追踪和管理。然而，正如我们将在第16.4.2节中看到的，没有必要重构DIIS实现。现有的DIIS模块可以用于加速JAX可转换的CCD程序，而不会产生任何冲突。

## 步骤2：识别需要自定义的变量和函数

如果一个函数内的所有量都是由JAX可转换的操作产生的，包括简单的算术运算和JAX内置函数，JAX可以自动处理该函数的导数。这使我们能够轻松

### 16.4 使用自动微分计算核梯度

识别哪些函数与 JAX 变换兼容。在 CCD 程序的上下文中，`update_CCD_amplitudes` 和 `get_CCD_corr_energy` 都是此类函数的例子。

如果一个函数依赖于 JAX 包未提供的函数，我们需要进一步分析其依赖关系。如果一个函数递归地依赖于其他可被 JAX 变换的函数，那么它就是可被 JAX 变换的。例如，函数 `mp2` 是一个可被 JAX 变换的函数，因为它唯一的依赖项 `get_CCD_corr_energy` 也是可被 JAX 变换的。相比之下，原始函数 `mo_integrals` 无法被 JAX 变换，因为它使用了 PySCF 包中的几个不可被 JAX 变换的积分计算函数。这里，术语*原始函数*指的是其原始、未变换形式的函数。为了使 `mo_integrals` 可被 JAX 变换，需要为该函数添加自定义导数规则。

如果一个函数（例如 `CCD_solve`）依赖于已添加自定义规则的函数（如 `mo_integrals`），那么假设 `CCD_solve` 函数中的其余语句已经是可被 JAX 变换的，则无需为 `CCD_solve` 添加额外的自定义规则。通过增强 `mo_integrals`，`CCD_solve` 会自动变得可被 JAX 变换。

### 步骤 3：实现前向模式（或反向模式）AD 的自定义规则

正常的计算（通过原始函数）是沿*正向*执行的。JVP 导数规则 [11] 可以通过对原始函数的代码进行小的修改来实现。在计算梯度时，JAX 可以自动将 JVP 规则转换为 VJP 规则，但反之则不行。因此，如果 AD 的性能不是主要关注点，通常更倾向于自定义 JVP 函数。

要自定义 JVP 导数规则，需要使用 `jax.custom_jvp` 函数。对于 CCD 程序中的 `mo_integrals` 函数，JVP 规则可以如下实现：

```python
@partial(jax.custom_jvp, nondiff_argnums=(1,))
def mo_integrals(coords, mf: pyscf.scf.hf.RHF):
    """MO integrals in physicists notation <pq||rs>"""
    mol = mf.mol
    assert jnp.allclose(mol.atom_coords(), coords)
    orb = mf.mo_coeff
    eri = mol.intor('int2e', aosym='s1')
    eri = einsum('pq,pi,qj,rk,sl->ijkl', eri, orb, orb, orb, orb)
    hcore = mol.intor('int1e_kin') + mol.intor('int1e_nuc')
    hcore = einsum('pq,pi,qj->ij', hcore, orb, orb)
    return _mo_integrals_common(mol, hcore, eri, mf.e_tot)

@mo_integrals.defjvp
def mo_integrals_jvp(mf, primals, tangents):
    coords, = primals
    primals_out = mo_integrals(coords, mf)
    mol = mf.mol
    disp, = tangents
    assert disp.shape == (mol.natm, 3)
    nocc = mol.nelectron // 2
    mol = solve_mol(mol, mf.mo_energy, mf.mo_coeff, nocc)
    mol = einsum('ixpq,ix->pq', mol, disp)
    eri = _eri_deriv(mol, mf.mo_coeff, mol, disp)
    hcore = _hcore_deriv(mol, mf.mo_coeff, mol, disp)
    e_hf1 = grad_hf_energy(mol, mf.mo_energy, mf.mo_coeff, nocc)
    e_hf = einsum('ix,ix->', e_hf1, disp)
    return primals_out, _mo_integrals_common(mol, hcore, eri, e_hf)
```

```python
def _mo_integrals_common(mol, hcore, eri, e_hf):
    nmo = hcore.shape[0]
    no = mol.nelectron
    i2 = jnp.eye(2)
    eri = einsum('pqrs,ab,cd->parcqbsd', eri, i2, i2).reshape([nmo*2]*4)
    eri = eri - eri.transpose(1,0,2,3)
    H = {}
    H['vvoo'] = vvoo = eri[no:,no:,:no,:no]
    H['oovv'] = vvoo.transpose(2,3,0,1)
    H['vovo'] = eri[no:,:no,no:,:no]
    H['oooo'] = eri[:no,:no,:no,:no]
    H['vvvv'] = eri[no:,no:,no:,no:]
    hcore = einsum('pq,ab->paqb', hcore, i2).reshape([nmo*2]*2)
    H['fock'] = hcore + einsum('ipiq->pq', eri[:no,:,:no,:])
    H['e_hf'] = e_hf
    return H
```

```python
def _hcore_deriv(mol, mo0, mo1, disp):
    hcore = mol.intor('int1e_kin') + mol.intor('int1e_nuc')
    hcore = einsum('pq,pi,qj->ij', hcore, mo1, mo0)
    hcore = hcore + hcore.T
    for i in range(mol.natm):
        h1 = grad_hcore(mol, i)
        hcore = hcore + einsum('x,xpq,pi,qj->ij', disp[i], h1, mo0, mo0)
    return hcore
```

```python
def _eri_deriv(mol, mo0, mo1, disp):
    eri1 = mol.intor('int2e_ip1', aosym='s1')
    eri1_partial = einsum('xpqrs,qj,rk,sl->xpjkl', eri1, mo0, mo0, mo0)
    eri = mol.intor('int2e', aosym='s1')
    eri = einsum('pqrs,pi,qj,rk,sl->ijkl', eri, mo1, mo0, mo0, mo0)
    aoslices = mol.aoslice_by_atom()[:,2:4]
    for i in range(mol.natm):
        p0, p1 = aoslices[i]
        eri = eri + einsum('x, xpjkl, pi->ijkl',
                           disp[i], -eri1_partial[:,p0:p1], mo0[p0:p1])
    # symmetrize eri
    eri = eri + eri.transpose(1,0,2,3)
    eri = eri + eri.transpose(2,3,0,1)
    return eri
```

`custom_jvp` 函数用于装饰原始函数 `mo_integrals`。其 `.defjvp` 方法（如第 (1) 行所示）添加了一个表示自定义 JVP 规则的函数。在后续讨论中，我们将此装饰后的函数称为 *JVP 增强函数*。增强函数必须遵循特定的输入和输出格式 [12]。

```python
@custom_jvp
def f(x):
    ...

@f.defjvp
def f_jvp(primals, tangents):
    ...
    return primals_out, jvp_product
```

默认情况下，原始函数中的所有参数都被视为可微分的变量。可微分的变量通过输入参数 `primals` 传递给 JVP 增强函数。另一个参数 `tangents` 表示与 `primals` 相关联的切向量。JVP 增强函数的返回值由两个元素组成。第一个元素是原始函数的输出，在代码示例中表示为 `primals_out`。它是使用参数 `primals` 通过原始函数计算得出的。第二个元素 `jvp_product` 表示雅可比矩阵-向量乘积的结果。

原始函数中的某些参数可能不可微分。它们通过 `custom_jvp` 中的 `nondiff_argnums` 参数来标识。在处理不可微分的参数时（例如 `mo_integrals` 函数中的 `mf` 对象），无论这些参数在原始函数中有多少以及定义在何处，这些参数都会被放置在增强函数签名的开头 [13]。`custom_jvp` 函数的代码签名将如下所示：

```python
@partial(custom_jvp, nondiff_argnums=(0,2))
def f(a, x, b):
    ...

@f.defjvp
def f_jvp(a, b, primals, tangents):
    ...
    return primals_out, jvp_product
```

JVP 增强函数 `mo_integrals_jvp` 计算雅可比矩阵与与原始输入变量相关的残差向量的乘积。无需在执行乘积之前完全构建雅可比矩阵。相反，我们可以提前使用残差向量来简化 JVP 规则。例如，通过定义 `_hcore_deriv` 和 `eri_deriv` 函数，我们计算一阶积分与核坐标位移的乘积。结果得到的 `hcore` 和 `eri` 张量与原始函数中的形状相同。因此，原始函数代码的某些部分可以在 JVP 操作中重用，这些部分被整合在 `_mo_integrals_common` 函数中。

在 JVP 增强函数中，应用于切空间的操作必须是*线性变换*。对切向参数的非线性操作，例如 `jnp.sqrt(tangent)` 或 `jnp.sin(tangent)`，即使它们可以被 JAX 变换，也不允许在 JVP 增强函数中使用。这意味着即使在某些场景下使用有限差分法可能很简单，也不能用它来近似雅可比矩阵-向量乘积。要求线性变换的原因将在后面探讨。

在为 `mo_integrals` 定义了 JVP 规则之后，我们可以利用 `jax.grad` 函数来计算 CCD 核梯度，如下所示：

```python
In [1]: mol = pyscf.M(atom='N 0. 0 0; N 3. 0 0', unit='Bohr',
                   basis='cc-pvdz')
        mf = mol.RHF().run()
        grad = jax.grad(CCD_solve, argnums=0)
        print(grad(mol.atom_coords(), mf))
Out[1]:
E(MP2)=Traced<ConcreteArray(-109.13850360728081, dtype=float64)>with<
JVPTrace(level=2/0)> with
primal = Array(-109.13850361, dtype=float64)
tangent = Traced<ShapedArray(float64[])>with<JaxprTrace(level=1/0)> with
pval = (ShapedArray(float64[]), None)
recipe = JaxprEqnRecipe(eqn_id=<object object at 0x7f50e45c4e30>,
in_tracers=(Traced<ShapedArray(...
...
cycle=19, E(CCD)=Traced<ConcreteArray(-109.03387828514111, dtype=float64)>
with<JVPTrace(level=2/0)> with
primal = Array(-109.03387829, dtype=float64)
tangent = Traced<ShapedArray(float64[])>with<JaxprTrace(level=1/0)> with
pval = (ShapedArray(float64[]), None)
recipe = JaxprEqnRecipe(eqn_id=<object object at 0x7f50e407bc40>,
in_tracers=(Traced<ShapedArray(...
primal = Array(-2.76017473e-05, dtype=float64)
```

## 第四步，优化反向传播

如上文输出所示，JAX 为每次迭代创建反向传播*追踪器*，这些追踪器持有额外的状态信息。为确保反向传播有足够的信息，JAX 会跟踪函数正常执行期间生成的状态。为了优化反向传播，我们可以利用隐式微分，这项技术将在第 16.4.2 节中更详细地探讨。

到目前为止，我们已经展示了如何将非 JAX 函数与 JAX AD 功能集成。在实践中，为了增强 JAX AD 代码与其余 Python 代码的交互，当微分涉及类的属性时，可能需要自定义 Python 类。

#### 16.4.1 可微分 Python 类

在我们之前的 CCD-AD 实现中，我们直接将可微变量传递给需要微分的函数。这种方法意味着，如果需要将额外参数包含在微分过程中，我们将不得不持续更新 `CCD_solve` 函数的签名。新参数必须添加到 `CCD_solve` 的参数列表以及它调用的后续函数中。然而，在许多面向对象的 Python 项目中，参数通常通过类来管理。为微分引入显式参数可能与底层 Python 程序的现有 API 不一致。

幸运的是，JAX 提供了可自定义的 *PyTree 节点* 来管理 JAX AD 函数的类属性。此功能允许我们使用类作为主元，在 JAX 函数之间携带各种可微属性，这大大简化了函数签名。

什么是 PyTree？在 JAX 中，PyTree 代表以树状结构组织的数据集合。当一个可微参数由嵌套的 Python 内置数据容器（如列表、元组和字典）组成时，JAX 将其识别为 PyTree。JAX 可以将 PyTree 的叶子*展平*为一个列表以进行内部处理。对于导数的输出，则应用反向操作*反展平*，将叶子重新组装成原始树结构。叶子和 PyTree 定义可以通过 JAX 函数访问

```
jax.tree_util.tree_flatten()
```

PyTree 可以使用以下函数从叶子重建

```
jax.tree_util.tree_unflatten()
```

叶子、树定义以及这两个函数的应用在以下示例中进行了说明，该示例取自 JAX 文档：

```
In [2]: from jax.tree_util import tree_flatten, tree_unflatten
    # value_flat 中的叶子对应于 value_tree 中的 '*' 标记
    value_flat, value_tree = tree_flatten([1., (2., 3.)])
    print(f"{value_flat=}\n{value_tree=}")

    # 使用逐元素数值转换器转换展平的值列表
    transformed_flat = list(map(lambda v: v * 2., value_flat))
    print(f"{transformed_flat=}")

    # 使用原始结构重建结构化输出
    transformed_structured = tree_unflatten(value_tree,
    transformed_flat)
    print(f"{transformed_structured=}")

Out[2]: value_flat=[1.0, 2.0, 3.0]
    value_tree=PyTreeDef([*, (*, *)])
    transformed_flat=[2.0, 4.0, 6.0]
    transformed_structured=[2.0, (4.0, 6.0)]
```

JAX 允许我们通过遵循以下准则将自定义类注册为 PyTree 节点 [14]：

- 必须提供展平和反展平函数，以定义如何将实例的属性转换为（子节点，元数据）对，以及如何执行反向转换以重建实例。`children` 变量代表需要微分的对象，而 `metadata` 用于存储不可微属性或其他必要信息。
- 要将自定义 PyTree 节点添加到 JAX 的内部类型，必须使用 `jax.tree_util.register_pytree_node` 函数以及提供的展平和反展平函数来注册该类。
- 要计算某个属性（例如 `a`）的导数，可以通过 `instance.a` 访问它。这代表 `jax.grad` 或 `jax.jacobian` 的输出。在处理高阶导数（例如 `jax.hessian`）时，可以两次访问该属性，例如 `instance.a.a`。

以 CCD 程序为例，我们希望微分的核坐标由 `mol` 对象提供，它是 `pyscf.gto.mole.Mole` 类的一个实例。此外，`mol` 对象是 `mf` 对象的一个属性，而 `mf` 是 `pyscf.scf.hf.RHF` 类的一个实例。因此，有必要将 `RHF` 和 `Mole` 类都注册为 JAX PyTree 类型。

下面我们介绍 `_RHF_flatten` 函数和 `_tree_unflatten` 函数来注册 `RHF` 类。

```
def _RHF_flatten(mf):
    children = (mf.mol,)
    metadata = (mf, ['mol'])  # (1)
    return children, metadata

def _tree_unflatten(metadata, children):
    obj, keys = metadata
    # 创建原始对象的副本
    out = object.__new__(obj.__class__)
    out.__dict__.update(obj.__dict__)
    for k, a in zip(keys, children):
        setattr(out, k, a)
    return out

jax.tree_util.register_pytree_node(
    pyscf.scf.hf.RHF, _RHF_flatten, _tree_unflatten)
```

在 `_RHF_flatten` 函数中，`mol` 对象被包含在 `children` 元组中，因为它包含可微属性 `coords`。为了在反展平函数中重建 `RHF` 实例，需要指定可微属性的名称以及 `mf` 对象的其余不可微属性。为简单起见，我们将 `mf` 对象放在 `metadata` 变量中，如第 (1) 行所示，以传递所有必要信息。请注意，通过此方法创建的 PyTree 节点在处理高阶导数时可能会遇到类型兼容性问题。我们在此不深入探讨此问题。读者可查阅 JAX PyTree 文档以获取更多细节。

通过应用类似的方法，我们也可以注册 `Mole` 类。由于 `coords` 变量不是 PySCF `Mole` 实例的属性，我们检查其可用性，并在首次引用此属性时切换到 `Mole.atom_coords` 方法以生成默认值。当导数函数返回时，表示核坐标导数的 `coords` 属性变得可访问。此属性在 `_tree_unflatten` 函数内创建。

```
def _Mole_flatten(mol):
    if hasattr(mol, 'coords'):
        coords = mol.coords
    else:
        coords = mol.atom_coords()
    children = (coords,)
    metadata = (mol, ['coords'])
    return children, metadata

jax.tree_util.register_pytree_node(
    pyscf.gto.mole.Mole, _Mole_flatten, _tree_unflatten)
```

由于这两个类已注册为 JAX PyTree 节点，因此不再需要显式地将 `coords` 变量传递给 CCD 程序。我们可以只将 `mf` 对象传递给 CCD 程序，因为它通过 `mol` 对象携带了可微属性 `coords`。`CCD_solve` 和 `mo_integrals` 的函数签名已更新以反映此更改。

```
def CCD_solve(mf: pyscf.scf.hf.RHF, max_cycle=20, conv_tol=1e-5):
    H = mo_integrals(mf)
    ...

@jax.custom_jvp
def mo_integrals(mf: pyscf.scf.hf.RHF):
    ...

@mo_integrals.defjvp
def mo_integrals_jvp(primals, tangents):
    mf, = tangents
    disp = mf.mol.coords
    ...
```

在注册这些 Python 类并应用必要的修改后，这些类可以在 JAX AD 代码和原始 Python 程序中无缝使用。例如，CCD 核梯度的计算可以简化为：

```
mol = pyscf.M(atom='N 0. 0 0; N 3. 0 0', unit='Bohr', basis='cc-pvdz')
mf = mol.RHF().run()
grad = jax.grad(CCD_solve, argnums=0)
dmf = grad(mf)
print(dmf.mol.coords)
```

#### 16.4.2 隐式微分

我们之前开发的 `CCD_solve` 函数使用定点迭代来求解 t2 张量。在此迭代过程中，JAX AD 为每次迭代生成追踪器。每个追踪器负责存储该特定迭代的 t2 的中间状态，导致内存占用显著增大。可以使用隐式微分技术 [15,16] 来优化此 AD 代码。

考虑一个可微变量 $a$（例如核坐标）和某些自由变量 $\mathbf{x}$（例如 CCD 程序中的 t2 张量）的方程

$\mathbf{x} = f(a, \mathbf{x}(a))$。(16.40)

## 706 第16章 分子性质

该方程的解 $\mathbf{x}^*$ 可以通过定点迭代获得，如 `CCD_solve` 函数中所实现。得到的 $\mathbf{x}^*$ 随后用于计算另一个量，例如 CCD 能量。可以使用拉格朗日乘子 $\Lambda$ 构建 CCD 能量的拉格朗日量，以包含约束条件 (16.40)：

$$\mathcal{L}(a, \mathbf{x}, \Lambda) = E(a, \mathbf{x}) - \Lambda \cdot (\mathbf{x} - f(a, \mathbf{x})). \tag{16.41}$$

然后我们可以继续寻找拉格朗日量的最大值或最小值。拉格朗日量的驻点条件导出两个方程：

$$\frac{\partial \mathcal{L}}{\partial \Lambda} = \mathbf{x} - f(a, \mathbf{x}) = 0, \tag{16.42}$$
$$\frac{\partial \mathcal{L}}{\partial \mathbf{x}} = 0. \tag{16.43}$$

第一个方程对应于约束条件 (16.40)。第二个方程定义了 $\Lambda$。经过简化，它可以写成以下形式：

$$\left(\mathbf{I} - \frac{\partial f(a, \mathbf{x})}{\partial \mathbf{x}}\right) \cdot \Lambda = \frac{\partial E(a, \mathbf{x})}{\partial \mathbf{x}}. \tag{16.44}$$

根据公式 (16.41) 定义的拉格朗日量，能量导数可以方便地求值：

$$\frac{dE(a, \mathbf{x})}{da} = \frac{d\mathcal{L}}{da} = \frac{\partial \mathcal{L}}{\partial a} = \frac{\partial E}{\partial a} + \Lambda \cdot \frac{\partial f(a, \mathbf{x})}{\partial a}. \tag{16.45}$$

线性方程 (16.44) 可以使用 Krylov 子空间求解器高效求解。在 CCD 定点迭代的背景下，该线性方程的函数可以实现如下：

```python
from .krylov import solve_krylov
def solve_lambda(H, t2_star, v):
    _, vjp_Ht = jax.vjp(lambda t2: update_CCD_amplitudes(H, t2), t2_star)
    def matvec(x):
        return -np.asarray(vjp_Ht(x.reshape(v.shape))[0]).ravel()
    l = solve_krylov(matvec, np.asarray(v).ravel())
    return l.reshape(v.shape)
```

`jax.vjp` 函数生成操作 `vjp_Ht`，它有助于计算向量 $\Lambda$ 与雅可比矩阵 $\frac{\partial f(a, \mathbf{x})}{\partial \mathbf{x}}$ 之间的乘积。公式 (16.44) 右侧的项 $\frac{\partial E(a, \mathbf{x})}{\partial \mathbf{x}}$，在 CPHF 方程中充当“力”，是使用 JAX AD 推导的：

```python
jax.jacrev(lambda t2: get_CCD_corr_energy(H, t2))(t2_star)
```

`solve_lambda` 函数的输出对应于耦合簇能量泛函理论 [17] 中的去激发算子 $\Lambda$。在耦合簇能量泛函的框架内，$\Lambda$ 的方程是使用复杂的图解法推导的。相比之下，在 JAX AD 方法中，不需要任何复杂的代数推导。只需几条 JAX AD 语句即可获得 Λ 算子！

让我们进一步探讨线性方程 (16.44) 的求解器。除了 Krylov 子空间求解器外，公式 (16.44) 也可以使用其他方法求解，例如 DIIS 加速或 GMRES（广义最小残差法）求解器。对于需要 JAX 执行高阶导数的场景，线性方程求解器也必须是 JAX 可转换的。在这种情况下，`JAX.scipy.linalg.sparse` 模块提供的求解器是合适的选择。

```python
def solve_lambda(H, t2_star, v):
    _, vjp_Ht = jax.vjp(lambda t2: update_CCD_amplitudes(H, t2), t2_star)
    def matvec(x):
        return x - vjp_Ht(x)[0]
    return jax.scipy.sparse.linalg.gmres(matvec, v, tol=1e-5)[0]
```

将 Λ 求解器集成到 CCD 程序中需要对 `CCD_solve` 函数进行一些修改。

```python
def CCD_solve(mf):
    H = mo_integrals(mf)
    t2 = fixed_point(H)
    e = H['e_hf'] + get_CCD_corr_energy(H, t2)
    return e

# 定点迭代
@partial(jax.custom_vjp, nondiff_argnums=(1, 2))
def fixed_point(H, conv_tol=1e-5, max_cycle=100):
    '''用于自旋轨道 CCD 的定点迭代求解器'''
    e_ccd, t2 = mp2(H) # 初始猜测
    print(f'E(MP2)={e_ccd}')
    e_hf = H['e_hf']
    with tempfile.TemporaryDirectory() as tmpdir:
        diis = DIIS(f'{tmpdir}/diis')
        for cycle in range(max_cycle):
            t2, t2_prev = update_CCD_amplitudes(H, t2), t2
            e_ccd, e_prev = get_CCD_corr_energy(H, t2) + e_hf, e_ccd
            print(f'(cycle={cycle}, E(CCD)={e_ccd}, dE={e_ccd-e_prev})')
            if jnp.abs(t2 - t2_prev).max() < conv_tol:
                break
            t2 = diis.update(t2 - t2_prev, t2)
    return t2

def fp_fwd(H, conv_tol=1e-4, max_cycle=100): # (1)
    t2 = fixed_point(H, conv_tol, max_cycle)
    return t2, (H, t2)
```

## 706 第16章 分子性质

```python
def fp_bwd(conv_tol, max_cycle, res, cotangent):  # (2)
    H, t2_star = res
    L = solve_lambda(H, t2_star, cotangent)
    _, vjp_R = jax.vjp(lambda H: update_CCD_amplitudes(H, t2_star), H)
    # vjp_R 计算 L 与 update_t2 的雅可比矩阵的乘积
    return vjp_R(L)

fixed_point.defvjp(fp_fwd, fp_bwd)  # (3)
```

t2 的迭代被收集在一个专门的 `fixed_point` 函数中。随后，CCD 能量计算单独执行，以 `fixed_point` 函数的输出作为输入。`custom_vjp` 用于为 `fixed_point` 函数定义反向模式规则。

在第 (3) 行，调用了 `custom_vjp.defvjp` 方法，并传入两个增强函数：第 (1) 行的 `fp_fwd` 用于前向传播，第 (2) 行的 `fp_bwd` 用于反向传播。前向传播函数 `fp_fwd` 的签名与原始函数相同。在其输出中，`fp_fwd` 需要提供原始结果以及一个残差，该残差将传递给 `fp_bwd` 函数。这种设计约定使得前向和反向传播过程可以共享某些中间结果，从而在一定程度上最小化计算开销。反向函数 `fp_bwd` 至少需要两个输入参数：来自 `fp_fwd` 的残差数据，以及与原始函数输出相关的余切向量。如果原始函数包含不可微参数，如我们的示例所示，无论它们在原始函数签名中的位置如何，这些参数都应作为 `fp_bwd` 的前导参数传递。

在原始函数 `fixed_point` 中，应用了 DIIS 加速。与我们最初的 CCD-AD 程序不同，此版本不需要 DIIS 函数是 JAX 可转换的。DIIS 迭代仅由 JAX 前向传播执行。在反向传播期间，JAX 调用自定义的 `fp_bwd` 函数，从而跳过 DIIS 过程。

请注意 `fp_bwd` 和 `solve_lambda` 中的匿名 `lambda` 函数。它们是针对同一个 `update_CCD_amplitudes` 函数的不同可微变量定义的。在 `solve_lambda` 中，可微变量是 t2，对应于 VJP 操作：

```python
jax.vjp(lambda t2: update_CCD_amplitudes(H, t2), t2_star)
```

在 `fp_bwd` 中，可微变量是 H。VJP 操作通过以下代码实现：

```python
jax.vjp(lambda H: update_CCD_amplitudes(H, t2_star), H)
```

与原始的 CCD-AD 程序相比，本节介绍的隐式微分方法提供了更低的计算成本和更小的内存占用。这些优势可归因于 `CCD_solve` 中的 DIIS 加速，以及反向传播生成的更少的追踪器。在隐式微分方法中，只创建一个部分求值的 `update_CCD_amplitudes` 追踪器，而早期版本的 CCD-AD 程序中每次迭代都会生成多个追踪器。

定点迭代在量子化学程序中被广泛使用。除了耦合簇程序外，我们还可以在自洽场迭代、CPHF 方程和其他领域中找到它们。隐式微分方法是计算所有这些方法中导数的理想工具。这种方法已被 PySCFAD 库 [8] 采用为默认求解器。如果您有兴趣探索更多 JAX AD 在量子化学中的应用，在 PySCFAD 库中，您可以找到本节讨论技术的更多实际示例。

定点迭代是科学计算应用中的基本技术。因此，`jaxopt` 库提供了一个专门用于实现隐式微分的工具。这个工具是 `custom_fixed_point` 函数，可通过模块 `jaxopt.implicit_diff` [16] 访问。因此，没有必要为定点函数实现 `custom_vjp` 规则。我们只需要为 `custom_fixed_point` 装饰器指定更新函数和相应的定点求解器，如下所示：

```python
@custom_fixed_point(
    lambda t2, H, *args, **kwargs: update_CCD_amplitudes(H, t2),
    solve=partial(jaxopt.linear_solve.solve_gmres, tol=1e-5))
def fixed_point(t2, H, conv_tol=1e-5, max_cycle=100):
    '''用于自旋轨道 CCD 的定点迭代求解器'''
    e_ccd, t2 = mp2(H) # 初始猜测
    print(f'E(MP2)={e_ccd}')
    e_hf = H['e_hf']
    with tempfile.TemporaryDirectory() as tmpdir:
        diis = DIIS(f'{tmpdir}/diis')
        for cycle in range(max_cycle):
            t2, t2_prev = update_CCD_amplitudes(H, t2), t2
            e_ccd, e_prev = get_CCD_corr_energy(H, t2) + e_hf, e_ccd
            print(f'cycle={cycle}, E(CCD)={e_ccd}, dE={e_ccd-e_prev}')
            if jnp.abs(t2 - t2_prev).max() < conv_tol:
                break
            t2 = diis.update(t2 - t2_prev, t2)
    return t2
```

#### 16.4.3 高阶导数

JAX 支持对普通 JAX 可转换函数进行高阶导数。这种能力是否也适用于使用自定义导数规则定义的函数？

## 第16章 分子性质

如果JVP或VJP增强函数以及所有后续函数都使用JAX可转换函数定义，JAX AD就能平滑地处理高阶导数。让我们考察CCD程序中`custom_jvp`的情况。类似的方法也适用于`custom_vjp`场景。

在我们最初的CCD-AD程序中，`mo_integrals`的`custom_jvp`实现如下：

```python
@partial(jax.custom_jvp, nondiff_argnums=(1,))
def mo_integrals(coords, mf: pyscf.scf.hf.RHF):
    ...

@mo_integrals.defjvp
def mo_integrals_jvp(mf, primals, tangents):
    coords, = primals
    ...
    primals_out = mo_integrals(coords, mf)
    return primals_out, jvp_product
```

在`mo_integrals_jvp`函数内部，`primals_out`是由JAX可转换函数`mo_integrals`生成的。当在此CCD程序中调用核Hessian矩阵时，JAX AD可以执行而不会引发任何错误。然而，结果必然是错误的，因为我们没有为高阶导数实现任何积分。

为了防止JAX错误地尝试计算高阶导数，一个有效的方法是使用一个非JAX可转换函数来生成`primals_out`。例如，通过将`mo_integrals`的功能隔离到一个单独的函数`_mo_integrals_no_ad`中，该函数不是JAX可转换的，我们将CCD-AD代码的应用限制为仅一阶导数。

```python
def _mo_integrals_no_ad(coords, mf: pyscf.scf.hf.RHF):
    ...

@partial(jax.custom_jvp, nondiff_argnums=(1,))
def mo_integrals(coords, mf: pyscf.scf.hf.RHF):
    return _mo_integrals_no_ad(coords, mf)

@mo_integrals.defjvp
def mo_integrals_jvp(mf, primals, tangents):
    coords, = primals
    ...
    primals_out = mo_integrals_no_ad(coords, mf)
    return primals_out, _mo_integrals_common(mol, hcore, eri, e_hf)
```

在计算高阶导数时，`primals`参数将包含嵌套的追踪器而非常规输入，对应于要计算的导数阶数。将这些参数传递给自定义的JVP原始函数可以启动对JVP增强函数的递归调用，其中primals中的嵌套追踪器级别会降低。在设计用于高阶导数的JVP增强函数时，必须仔细考虑这种递归调用模式。

为了自定义高阶导数，例如在增强函数中集成GTO积分的高阶导数，我们可能需要在JVP增强函数内跟踪当前的导数级别。测试primals参数中追踪器的级别是一种方法。或者，我们可以显式地引入一个计数器来表示导数的级别。例如，在下面提供的JVP增强代码中，根据导数级别应用不同的JVP规则。导数计数器通过不可微参数进行管理。

```python
@partial(jax.custom_jvp, nondiff_argnums=(1,))
def f(x, level): # level=0 表示二阶
    return x

@f.defjvp
def f_jvp(level, primals, tangents):
    x, = primals
    primals_out = f(x, level-1)
    tangent_out = custom_jvp_rules(level, primals, tangents)
    return primals_out, tangent_out

jax.hessian(f)(3.14, 2)
```

#### 16.4.4 JVP与VJP之间的转换

之前我们提到，JAX可以自动将标准的前向模式AD（JVP操作）转换为反向模式AD（VJP操作）。你可能会有疑问：JAX是如何实现从JVP到VJP的这种神奇转换的？简而言之，JAX采用线性化-转置算法来完成JVP-VJP转换[18]。

JVP增强函数定义了雅可比-向量积，作为切线输入的线性变换。JAX使用特定的追踪器来跟踪JVP增强函数的切线输入。通过隔离并部分求值与切线输入无关的代码，JVP规则被转换为一个线性化函数。线性化函数通常更简单、更快。它主要涉及与切线的张量收缩或某些中间量的累加操作。

JAX随后执行转置，这是一个将线性化操作绑定到与VJP操作相关的余切输入的过程。此过程产生一个操作，等效于转置雅可比矩阵与余切输入之间的VJP积。

由于线性化的要求，JVP规则不能使用有限差分法近似。JAX无法将有限差分法转换为线性化操作。实际上，*JAX无法处理对切线输入的任何非线性操作*。它会识别并拒绝任何对切线输入执行非线性操作的尝试，无论这些操作是否是JAX可转换的。

VJP自定义规则直接适用于反向传播，而JVP自定义涉及线性化-转置转换。这就引出了一个有趣的问题：对于反向传播任务，`custom_vjp`是否比`custom_jvp`更高效？

尽管反向模式AD和反向传播共享某些术语，但这并不意味着`jax.custom_vjp`本质上比`jax.custom_jvp`更高效。JAX提供这两个API，允许我们灵活地使用任一方法定义导数规则。当JAX JIT编译器处理微分时，它可以优化整个计算图。因此，这两种导数自定义方法最终可能产生计算复杂度相当的函数。

关于`custom_jvp`和`custom_vjp`的使用，理解以下两点是有益的：

- JAX不支持为同一个原始函数同时定义`custom_jvp`和`custom_vjp`。
- 如果实现了`custom_vjp`，JAX无法自动将VJP规则转换为JVP规则。因此，前向模式AD函数（如`jax.jacfwd`）将无法与`custom_vjp`一起使用。

因此，除了像隐式微分这样的特殊优化方法外，在JAX中自定义导数时，建议专注于JVP规则。

### 总结

在本章中，我们探讨了计算分子性质的各种方法，特别关注了使用JAX自动微分计算核梯度。JAX自动微分的一个独特之处在于其混合模式，它结合了现有程序的解析梯度功能与自动微分能力。我们展示了为耦合簇双激发（CCD）方法计算核梯度开发混合代码的过程。在此核梯度程序中，某些一阶量（如积分和Hartree-Fock轨道）是通过解析方式计算的，而其余部分则通过JAX自动微分推导得出。

开发JAX自动微分程序的挑战在于确保所有相关函数都能被JAX转换。为了在混合代码中实现这一点，我们对现有的CCD程序进行了若干调整。这些调整包括采用函数式编程风格、重写某些代码块以消除副作用，以及用JAX等效函数替换NumPy和SciPy函数。对于不能直接被JAX转换的函数，我们定义了`custom_jvp`接口以使其与JAX转换兼容。此外，对于程序中的用户定义类，我们使用了JAX PyTree节点来扩展JAX可以处理的数据类型。鉴于求解CCD问题涉及一个定点迭代过程，我们利用了隐式微分技术来增强该定点迭代的自动微分。在隐式微分方法中使用了`custom_vjp`接口。然而，除了这种特殊情况外，通常更倾向于自定义JVP接口，因为它更易于开发和维护。

### 参考文献

- [1] The PySCF Developers, Quantum chemistry with Python, https://pyscf.org/, 2024.
- [2] Y. Yamaguchi, H.F. Schaefer III, Analytic Derivative Methods in Molecular Electronic Structure Theory: A New Dimension to Quantum Chemistry and Its Applications to Spectroscopy, John Wiley & Sons, Ltd, 2011, https://doi.org/10.1002/9780470749593.hrs006, https://onlinelibrary.wiley.com/doi/pdf/10.1002/9780470749593.hrs006, https://onlinelibrary.wiley.com/doi/abs/10.1002/9780470749593.hrs006.
- [3] J.A. Pople, R. Krishnan, H.B. Schlegel, J.S. Binkley, Derivative studies in Hartree–Fock and Møller–Plesset theories, in: Proceedings of the International Symposium on Atomic, Molecular, and Solid-State Theory, Collision Phenomena, and Quantum Statistics, and Computational Methods, International Journal of Quantum Chemistry 16 (S13) (1979) 225–241, https://doi.org/10.1002/qua.560160825.
- [4] G.H. Golub, C.F. Van Loan, Matrix Computations, 4th edition, Johns Hopkins University Press, Philadelphia, PA, 2013, https://doi.org/10.1137/1.9781421407944, https://epubs.siam.org/doi/pdf/10.1137/1.9781421407944, https://epubs.siam.org/doi/abs/10.1137/1.9781421407944.
- [5] M.F. Kasim, S. Lehtola, S.M. Vinko, DQC: a Python program package for differentiable quantum chemistry, Journal of Chemical Physics 156 (8) (2022) 084801, https://doi.org/10.1063/5.0076202, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/5.0076202/18277993/084801_1_5.0076202.pdf.
- [6] A.S. Abbott, B.Z. Abbott, J.M. Turney, H.F.I. Schaefer, Arbitrary-order derivatives of quantum chemical methods via automatic differentiation, Journal of Physical Chemistry Letters 12 (12) (2021) 3232–3239, PMID: 33764068, https://doi.org/10.1021/acs.jpclett.1c00607.
- [7] G. Zhou, B. Nebgen, N. Lubbers, W. Malone, A.M.N. Niklasson, S. Tretiak, Graphics processing unit-accelerated semiempirical Born Oppenheimer Molecular Dynamics using PyTorch, Journal of Chemical Theory and Computation 16 (8) (2020) 4951–4962, PMID: 32609513, https://doi.org/10.1021/acs.jctc.0c00243.
- [8] X. Zhang, G.K.-L. Chan, Differentiable quantum chemistry with PySCF for molecules and materials at the mean-field level and beyond, Journal of Chemical Physics 157 (20) (2022) 204801, https://doi.org/10.1063/5.0118200, https://pubs.aip.org/aip/jcp/article-pdf/doi/10.1063/5.0118200/18281172/204801_1_5.0118200.pdf.
- [9] J. Denero, SICP in Python, https://wizardforcel.gitbooks.io/sicp-in-python/content/, 2024.

## 712 第16章 分子性质

[10] JAX 作者，JAX 文档 - jax.numpy.ndarray.at，https://jax.readthedocs.io/en/latest/_autosummary/jax.numpy.ndarray.at.html，2024。

[11] JAX 作者，为 JAX 可转换 Python 函数定义自定义导数规则，https://jax.readthedocs.io/en/latest/notebooks/Custom_derivative_rules_for_Python_code.html，2024。

[12] JAX 作者，使用 jax.custom_jvp 定义前向模式（以及间接地，反向模式）规则，https://jax.readthedocs.io/en/latest/notebooks/Custom_derivative_rules_for_Python_code.html#use-jax-custom-jvp-to-define-forward-mode-and-indirectly-reverse-mode-rules，2024。

[13] JAX 作者，带有非可微参数的 jax.custom_jvp，https://jax.readthedocs.io/en/latest/notebooks/Custom_derivative_rules_for_Python_code.html#jax-custom-jvp-with-nondiff-argnums，2024。

[14] JAX 作者，扩展 PyTrees，https://jax.readthedocs.io/en/latest/pytrees.html#extending-pytrees，2024。

[15] JAX 作者，迭代实现的隐式函数微分，https://jax.readthedocs.io/en/latest/notebooks/Custom_derivative_rules_for_Python_code.html#implicit-function-differentiation-of-iterative-implementations，2024。

[16] JAXopt 作者，JAXopt 文档 - 隐式微分，https://jaxopt.github.io/stable/implicit_diff.html，2024。

[17] P.G. Szalay, M. Nooijen, R.J. Bartlett，单参考耦合簇理论中的替代拟设。III. 不同方法的批判性分析，《化学物理杂志》103 (1) (1995) 281–298，https://doi.org/10.1063/1.469641，https://pubs.aip.org/aip/jcp/article-pdf/103/1/281/19147216/281_1_online.pdf。

[18] A. Radul, A. Paszke, R. Frostig, M.J. Johnson, D. Maclaurin，你只需线性化一次：切线转置为梯度，《ACM 编程语言学报》，7 (POPL)，https://doi.org/10.1145/3571236。