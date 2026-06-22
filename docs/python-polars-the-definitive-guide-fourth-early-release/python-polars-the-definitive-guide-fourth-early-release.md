

# Python Polars：权威指南

使用快速且富有表现力的 DataFrame API 进行数据转换、分析和可视化

Jeroen Janssens
& Thijs Nieuwdorp
前言作者：Ritchie Vink

**极速数据分析**

通过早期发布电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

Jeroen Janssens 和 Thijs Nieuwdorp

北京 • 波士顿 • 法纳姆 • 塞瓦斯托波尔 • 东京

作者：Jeroen Janssens 和 Thijs Nieuwdorp

版权所有 © 2024 Jeroen Janssens 和 Thijs Nieuwdorp。保留所有权利。

印刷于美国。

由 O’Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数书籍也提供在线版本（[http://oreilly.com](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 *corporate@oreilly.com*。

- 组稿编辑：Aaron Black
- 开发编辑：Sarah Grey
- 生产编辑：Jonathon Owen
- 内页设计师：David Futato
- 封面设计师：Karen Montgomery
- 插画师：Kate Dullea

- 2024年11月：第一版

## 早期发布修订历史

- 2023-11-21：首次发布
- 2024-01-30：第二次发布
- 2024-03-29：第三次发布
- 2024-05-23：第四次发布

发布详情请参见 [http://oreilly.com/catalog/errata.csp?isbn=9781098156084](http://oreilly.com/catalog/errata.csp?isbn=9781098156084)。

O’Reilly 标志是 O’Reilly Media, Inc. 的注册商标。*Python Polars：权威指南*、封面图片及相关商业外观是 O’Reilly Media, Inc. 的商标。

本书中表达的观点为作者观点，不代表出版商观点。虽然出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-15608-4

[LSI]

## 第1章 初步上手

**致早期发布读者的说明**

通过早期发布电子书，您可以在书籍的最早期形式——作者撰写时的原始未编辑内容——中获取书籍，从而在这些书籍正式发布之前很久就能利用这些技术。

这将是最终书籍的第2章。请注意，GitHub 仓库将在稍后激活。

如果您对我们如何改进本书内容和/或示例有任何意见，或者您注意到本章中有缺失内容，请通过 [sgrey@oreilly.com](mailto:sgrey@oreilly.com) 联系编辑。

### 概述

要探索 Polars 提供的所有令人兴奋的功能，您首先需要让它运行起来。在本章中，您将设置我们的工作环境。这意味着您将安装 Docker、拉取镜像并启动容器。将对 Jupyter 的基础知识进行快速解释。您还将安装 Polars，并在必要时学习如何从源代码编译它。最后，您将了解可以在 Polars 中调整的配置。建议您跟随代码示例一起操作。当您动手实践所学内容时，学习新库的效果往往比仅仅阅读可能性要好得多。

### 在 Docker 容器中使用 Polars

世界上大约有多少种不同的系统配置，就有多少种系统。为确保本书中的命令能按我们预期的方式运行，我们建议您在运行于 Docker 容器中的 Jupyter 服务器上运行它们。Docker 允许您在容器中运行本书中的代码，在该容器中我们可以精确控制系统配置。这样，我们就能确保代码在您的系统上运行的方式与在我们系统上运行的方式相同。

首先，您需要拉取一个 Docker 镜像。镜像可以看作是描述如何构建您将运行我们代码的容器的指令。本书中您将使用的镜像由 Jupyter 提供，因为您将从笔记本中运行我们的代码。要拉取 Jupyter 镜像，您首先需要 Docker。

访问 [Docker 网站](https://www.docker.com/) 并为您的操作系统下载 Docker Desktop。下载完成后，安装并启动它。

现在 Docker 在后台运行，您可以打开终端（在 Windows 上也称为命令提示符）。在其中，您可以运行以下命令来运行镜像。

```
$ docker run -p 8888:8888 jupyter/minimal-notebook
```

此命令将尝试运行镜像 `jupyter/minimal-notebook`。如果系统上没有该镜像，它将从 DockerHub 拉取。之后，docker 启动容器并将端口 8888 暴露给系统，以便您可以在浏览器中打开在 docker 中运行的 Jupyter 服务。请注意，终端输出将包含一个您需要复制的重要链接。要访问将在容器中运行的 Jupyter 服务器，您需要复制将在终端中打印的 URL。它看起来会像 `http://127.0.0.1:8888/lab?token=...`。点击它，或将其复制粘贴到浏览器窗口中以连接到容器内的 Jupyter 服务器。这将在您的浏览器中打开 JupyterLab，您可以在其中开始工作。

要完成设置，您需要安装包含本书配套笔记本的公共仓库。这可以通过在 JupyterLab 中打开终端来完成，终端可以通过点击此图块启动：

![](img/6f4cb062d269016fd43a971713922181_8_0.png)

图 1-1. 在 JupyterLab 中启动终端的图块

在终端中，您可以运行以下命令来克隆仓库：

```
$ git clone https://github.com/jeroenjanssens/pyt
```

这将把仓库克隆到容器中。

使用本书中代码的最后一步是安装 `requirements.txt` 中定义的依赖项。这可以通过在终端中运行以下命令来完成：

```
$ pip install -r python-polars-the-definitive-guide/requirements.txt
```

这将安装运行笔记本中代码所需的所有包。

现在，您可以通过在屏幕左侧找到的 `python-polars-the-definitive-guide/` 目录中打开本章的笔记本 `ch02.ipynb` 来开始。

### JupyterLab 速成课程

Jupyter 是一个基于 Web 的交互式开发环境，用于笔记本、代码和数据。要开始，您可以使用顶行的按钮创建一个 Python 3 笔记本。

只要容器未被删除，所有文件都将保存在容器中。完成后，您可以通过导航到启动容器的终端窗口并按 `Ctrl + C`（这是通用的键盘中断快捷键）来退出容器。这将停止 Jupyter 服务器并关闭容器。如果您想再次启动容器，请使用相同的 `docker run` 命令。

要在 Jupyter 笔记本中工作，您需要了解一些基础知识。Jupyter 内容加载在单元格中。这些单元格可以标记为不同的编程语言，也可以标记为 Markdown。在本书中，您将主要使用 Python 代码单元格。为了导航和编辑这些单元格，Jupyter 知道两种模式：**命令模式**和**编辑模式**。

命令模式是打开笔记本时的默认模式，或者在单元格中按 `Esc` 时激活。当它处于活动状态时，所选单元格具有蓝色边框，内部没有光标。命令模式用于编辑整个笔记本，或在笔记本中添加、删除或编辑单元格类型。

编辑模式可以通过在选中的单元格上按 `Enter` 来激活。在此模式下，所选单元格会获得绿色边框。编辑模式用于在单元格中书写。

#### 键盘快捷键

您应该知道的一些重要快捷键如下所列。表 1-1 列出了可在任何模式下运行的快捷键，表 1-2 列出了可在命令模式下运行的快捷键，表 1-3 列出了可在编辑模式下运行的快捷键。

##### 任意模式

表 1-1. 无论当前处于何种模式均可运行的快捷键

| 快捷键 | 效果 |
| :--- | :--- |
| Shift + Enter | 运行选中的单元格，并选中下方单元格 |
| Ctrl + Enter | 运行选中的单元格，不移动选区 |
| Alt + Enter | 运行选中的单元格，并在下方插入新单元格 |
| Ctrl + S | 保存笔记本 |

##### 命令模式

表 1-2. 在命令模式下可运行的快捷键

| 快捷键 | 操作 |
| :--- | :--- |
| Enter | 切换到编辑模式 |
| Up / K | 选中上方单元格 |
| Down / J | 选中下方单元格 |
| A | 在当前单元格上方插入新单元格 |
| B | 在当前单元格下方插入新单元格 |
| D, D（按两次键） | 删除选中的单元格 |
| Z | 撤销单元格删除 |
| M | 将单元格类型更改为 Markdown |
| Y | 将单元格类型更改为 Code |

##### 编辑模式

表 1-3. 在编辑模式下可运行的快捷键

| 快捷键 | 操作 |
|---|---|
| Esc | 切换到命令模式 |
| Ctrl + Shift + - | 在光标处分割当前单元格 |

请将这些快捷键牢记于心，不久你就能在任何 Jupyter 笔记本中操作自如。

### 安装 Polars

既然你已经设置好了工作环境，现在需要安装 Polars 来进行一些工作。关于如何安装 Polars 的最新信息，始终可以在 [GitHub 页面](https://github.com/pola-rs/polars) 上找到。以下部分基于这些说明。

Polars 通过可选依赖项来支持不同的用例。在撰写本文时，Polars 支持的可选依赖项如 [表 1-4](#table-1-4) 所示。

表 1-4. Polars 依赖项

| 标签 | 描述 |
|---|---|
| `all` | 安装所有可选依赖项（以下所有） |
| `pandas` | 安装 Pandas 以支持与 Pandas DataFrames/Series 之间的数据转换 |
| `numpy` | 安装 numpy 以支持与 numpy 数组之间的数据转换 |
| `pyarrow` | 使用 PyArrow 读取数据格式 |
| `fsspec` | 支持从远程文件系统读取 |
| `connectorx` | 支持从 SQL 数据库读取 |
| `xlsx2csv` | 支持从 Excel 文件读取 |
| `deltalake` | 支持从 Delta Lake 表读取 |
| `timezone` | 时区支持，仅在 Python<3.9 或 Windows 系统上需要 |

这些依赖项可以使用以下括号表示法与 Polars 一起安装。由于本书将探索 Polars 提供的所有可能性，我们将安装所有可选依赖项。这可以通过在 Jupyter 单元格中运行以下命令来完成：

```
$ pip install 'polars[all]'
```

> **注意**
注意感叹号。这告诉 Jupyter 内核在 bash 会话中运行其后的命令，而不是将其解释为 Python。

另一个可以使用的特殊符号是百分号。百分号是 IPython 内核的一个特殊功能，称为“魔法命令”。魔法命令是内置命令，旨在解决各种常见问题。它们不是 Python 语言的一部分，而是 IPython shell 的功能。魔法命令有两种：1. 行魔法命令：这些命令以单个 `%` 开头，其工作方式与 shell 命令非常相似。在这种情况下，我们使用 `%pip` 魔法命令，通过它可以在 IPython shell 运行的虚拟环境中安装包。2. 单元格魔法命令：这些命令以双 `%%` 开头。例如 `%%time`，用于计时该单元格中代码的运行时间，以及 `%%bash`，我们稍后将使用它来一次性执行多个 bash 命令。要查看 IPython shell 提供的所有其他命令，可以运行 `%lsmmagic`。

> **提示**
如果你想安装依赖项的子集，可以按以下方式安装：

```
$ pip install 'polars[pandas,numpy]'
```

如果你只想安装基础包，安装最新版本 Polars 的最佳方式是使用 `pip`：

```
$ pip install polars
```

或者你可以使用 `conda`，尽管 `pip` 是 Polars 团队推荐的安装方式：

```
$ conda install -c conda-forge polars
```

### 从源码编译 Polars

从源码编译 Polars 有几个优点。虽然在 Polars 的情况下这不太可能，因为其发布频繁，但从源码编译可以立即访问最新的更改。从源码编译允许你对源代码进行更改，自己重新编译，并利用你自己的自定义功能。（如果这对大家都是有用的补充，请务必将其贡献给项目。）如果你在非标准架构上工作，有时甚至需要自己编译代码，因为可能没有预编译版本可用。如果你真的知道自己在做什么，在编译自己的代码时可以调整编译器优化，从而可能为你的用例带来更高效或更快的软件。

从源码编译 Polars 的步骤如下：

1. 按照 [下载页面](https://www.rust-lang.org/tools/install) 上的说明安装 Rust 编译器。
2. 安装 maturin，这是一个零配置的包，有助于构建和发布带有 Python 绑定的 Rust crate。

```
$ python -m pip install maturin
```

3. 编译二进制文件。有两种编译二进制文件的方式：
   - 如果你优先考虑运行时性能而非构建时间长度（例如，构建一次包，然后以最大性能运行它）

```
$ cd py-polars
$ maturin develop --release -- -C target-c
```

   - 如果你优先考虑更快的构建时间而非快速性能（例如，在开发和测试更改的情况下）：

```
$ cd py-polars
$ maturin develop --release -- -C codegen-units=1 -C target-cpu=native
```

> **注意**
请注意，实现 Python 绑定的 Rust crate 被称为 `py-polars`，以区别于被包装的 Rust crate Polars 本身。然而，Python 包和 Python 模块都命名为 `polars`，因此你可以方便地运行 `pip install polars` 和 `import polars`。

### 边缘情况：非常大的数据集

如果你将处理超过 42 亿行的非常大的数据集，你需要以不同的方式安装 Polars。在内部，Polars 使用 32 位整数表示来跟踪数据。如果数据集增长超过此限制，Polars 必须使用 `bigidx` 特性标志进行编译，以便内部表示能够反映这一点。此外，可以使用 `pip install polars-u64-idx` 进行安装。如果你不需要它，这可能会导致性能损失。

### 边缘情况：缺乏 AVX 支持的处理器

*高级向量扩展*（AVX）是指对 x86 指令集架构进行的扩展。这些扩展允许在 CPU 级别进行更复杂和高效的计算操作。这组特性首先在 2011 年出货的 Intel 和 AMD 的 CPU 上实现。不幸的是，在此之前的处理器上不可用，在基于 ARM 架构的 Apple Silicon 上也不可用。如果你使用的是不支持 AVX 的芯片组，你需要安装 `polars-lts-cpu`。这个包也可以在 PyPI 上找到，可以通过 `pip install polars-lts-cpu` 安装。

> **注意**
如果你自己编译这个包，请注意这只能使用 Rust 的 nightly 版本进行编译。稳定版本不允许使用 avx 特性标志进行构建，并会抛出 E0554 错误。你可以通过运行以下命令下载并设置 nightly 版本为默认版本：

```
$ rustup install nightly
$ rustup default nightly
```

> **警告**
如果你运行其他需要 Rust 稳定版本的项目，此命令可能会干扰它们。要切换回 Rust 的稳定分支，请运行 `rustup default stable`。

### 配置 Polars

Polars 提供了许多配置设置。这些选项允许你启用 alpha 功能、更改打印表格的格式、设置日志级别以及设置流式处理块大小。在 `polars.Config` 类中，你可以找到以下设置，以及一些我们不会涵盖的其他设置。完整的概述可以在 [在线 Polars 配置文档](https://docs.pola.rs/) 中找到。以下部分摘自该文档。

最重要的设置如 [表 1-5](#table-1-5) 所示。

#### 表 1-5. 部分重要的 Polars 配置设置

| 设置 | 描述 |
| :--- | :--- |
| `activate_decimals(active: bool)` | `Decimal` 数据类型目前处于 alpha 阶段。你必须手动启用它 |
| `set_fmt_str_lengths(n: int)` | 设置用于显示字符串值的字符数 |
| `set_tbl_cols(n: int)` | 设置显示表格时可见的列数 |
| `set_streaming_chunk_size(size: int)` | 覆盖流式引擎中使用的块大小 |
| `set_verbose(active: bool)` | 启用额外的详细/调试日志记录 |

这些配置选项可以使用 `load(cfg: str | Path)` 和 `save(file: str | Path)` 函数进行更改、保存和加载为 JSON 字符串。要查看当前状态，可以调用 `state()`。要将所有设置恢复为默认值，可以调用 `restore_defaults()`。

#### 使用上下文管理器进行临时配置

要使用不同的配置运行特定范围的代码，你可以使用上下文管理器。上下文管理器是 Python 中的一种构造，允许精确地创建和移除资源。通过使用 `with` 关键字调用上下文管理器并缩进应受其影响的代码范围，来指示定义资源的上下文。在 Polars 的情况下，只有上下文管理器范围内的代码会使用给定的配置执行，之后它会恢复到之前的设置。

```python
import polars as pl

with pl.Config() as cfg:
    cfg.set_verbose(True)
    # 你想要查看详细输出的 Polars 操作

# 范围外的代码不受影响
```

一种更简洁的方法是将选项直接作为参数传递给 `Config()` 构造函数。如果你使用这种方法，可以省略选项的 `set_` 部分。

```python
with pl.Config(verbose=True):
    # 你想要查看详细输出的 Polars 操作
    pass
```

为了展示一些格式配置设置，你将生成你的第一个 DataFrame。DataFrame 是一种二维数据结构，将数据表示为带有行和列的表格。这是 Polars 中使用的主要数据结构之一。在本书后面，我们将更深入地向你介绍所有结构。

在下面的代码中，我们编写了一个简短的函数，能够生成一个长度可设置的随机字符串。然后我们创建一个字典，其键为 "column_1" 到 "column_20"，值为 5 行长度为 50 个字符的随机生成字符串。

```python
import random
import string

def generate_random_string(length: int) -> str:
    return "".join(random.choice(string.ascii_letters) for _ in range(length))

data = {}
for i in range(1, 11):
    data[f"column_{i}"] = [generate_random_string(50) for _ in range(5)]
```

```python
df = pl.DataFrame(data)
```

让我们看看运行代码后这个 DataFrame 的样子：

```python
df
```

```
shape: (5, 10)

| column_1 | column_2 | column_3 | ... | column_10 |
| --- | --- | --- | --- | --- |
| str | str | str | ... | str |
| NITxKLUkXv | vrLgRRjGXL | ErZIZfRrEq | ... | beyr |
| yOYxtzSnWQ | QPcPJFsbjj | jUgWnjTSkj | ... | LsnH |
| ... | ... | ... | ... | Vg... |
| MqZmJeOHNK | ubSBwYOgYk | HQdUpgsJus | ... | eCko |
| XceAPNdRbO | fTatOQmkRm | uscqAuvSfP | ... | sGft |
| ... | ... | ... | ... | ox... |
| HlXQdVFTVL | ybaZRpdIJh | VtnYHFRNNA | ... | LPZv |
| DbZHFIWPuw | PzrHJsjSaA | KCTLizyVyl | ... | Uqtz |
| ... | ... | ... | ... | jW... |
| dODwyenwQR | BmfJOHYZkA | JbXtfyUyNG | ... | NOtc |
| PMqTnmiEzN | oMfoGlBbBH | DXbgdKpXjo | ... | yTis |
| ... | ... | ... | ... | jZ... |
| IuXzwotCLy | cZzaPcRNBU | vTlcINzgBB | ... | kLtu |
| OyjNrWVpyT | DfuMHNCJGn | zoCWOeoaTT | ... | xtcS |
| ... | ... | ... | ... | ow... |
```

不幸的是，标准的 DataFrame 输出无法完全放入本书中。假设你想让它适应页面，但仍然希望通过缩小显示的文本来尽可能多地查看列。在这种情况下，你可以将显示的列数设置为负一（以打印所有列），并将显示的字符串长度降低到四个字符。

```python
with pl.Config(tbl_cols=-1, fmt_str_lengths=4):
    print(df)
```

```
shape: (5, 10)

| col u... --- str | colu... --- str | colu... --- str | colu... --- str | colu... --- str | colu... --- str | c... --- s |
| --- | --- | --- | --- | --- | --- | --- |
| NIT x... | vrLg... | ErZI... | aXoG... | zQXd... | BqAF... | l |
| MqZ m... | ubSB... | HQdU... | jvRg... | zcDr... | Pees... | 2 |
| HlX Q... | ybaZ... | VtnY... | JFHN... | EXzX... | aBdy... | ( |
| dOD | BmfJ... | JbXt... | rHAq... | pwJO... | oRCW... | ( |
| W... | cZza... | vTlc... | JNjW... | OEuZ... | AXWe... |
| IuX | | | | | |
| z... | | | | | |
```

紧凑，但显示了所有列。完美。

注意

上下文管理器在底层包含两个关键方法。它们由 `__enter__` 和 `__exit__` 组成，分别在运行指定上下文内的代码之前和之后调用。一个小例子如下：

```python
class YourContextManager:
    def __enter__(self):
        print("Entering context")

    def __exit__(self, type, value, traceback):
        print("Exiting context")

with YourContextManager():
    print("Your code")
```

```
Entering context
Your code
Exiting context
```

上下文管理器的一个流行用途是写入或读取文件，可以这样完成：

```python
with open("filename.txt", "w") as file:
    file.write("Hello, world!")
```

#### 使用装饰器进行本地配置

如果你想在特定函数调用期间更改配置设置，可以用 `pl.Config()` 装饰器装饰该函数。就像在上下文管理器中一样，你可以省略选项的 `set_` 部分。

```python
@pl.Config(ascii_tables=True)
def write_ascii_frame_to_stdout(df: pl.DataFrame):
    print(str(df))

@pl.Config(verbose=True)
def function_that_im_debugging(df: pl.DataFrame):
    # 你想要查看详细输出的 Polars 操作
    pass
```

### 下载数据集和代码示例

### 结论

在本章中，你学习了如何使用 Docker 和 Jupyter，这两款软件允许我们设置一个工作环境，以保证本书中的代码能够运行。你还学习了如何安装 Polars 和可选依赖项，以及如何在必要时从源代码编译它。最后，你学习了如何调整 Polars 的配置以使其恰到好处。这将使你能够自己运行 Polars 并开始探索它带来的机会。在下一章中，你可以通过更仔细地研究 Polars 与流行的 DataFrame 库 Spark 和 Pandas 的异同，直接深入其中。

## 第 2 章。数据类型和数据结构

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 5 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中缺少材料，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

既然你已经对流行的 DataFrame 库和 Polars 之间的差异有了初步了解，现在是时候专注于 Polars 的工作原理了。

数据有多种形状和大小，所有这些都需要存储在内存中才能进行处理。为了容纳你将要处理的所有数据，Polars 实现了 Arrow 内存规范，该规范允许使用一系列数据类型。在本章中，你将了解这些数据类型，我们将详细阐述一些不那么直接的数据类型。

首先，我们将介绍 Apache Arrow，这是 Polars 用于管理内存数据存储的库。之后，我们将介绍可用的不同数据类型。我们将详细阐述一些不那么直接的数据类型。最后，我们将介绍 Polars 用于处理所有这些数据类型的结构。

### Arrow 数据类型

为了高效地存储数据，Polars 构建在 Apache Arrow 项目之上。

Arrow [自我描述](https://arrow.apache.org/)为“用于内存分析的跨语言开发平台”。它定义了一种“与语言无关的列式内存格式，用于扁平和分层数据，组织用于在现代硬件（如 CPU 和 GPU）上进行高效分析操作”。Arrow 开箱即带来了一些优势。

首先，它使用列式格式。列式格式支持顺序访问或扫描的数据邻接性，优化了在连续块中读取大量数据的过程。这样，你可以存储数据并以大的、连续的块读取它。

除此之外，这种连续的列式布局对向量化操作非常友好。它还允许你使用现代的单指令多数据（SIMD）操作，这些操作可以同时对多个数据点执行相同的操作。

为了详细阐述这些优势，我们将引入一个文件柜的比喻：

这一点在[图 2-1](#figure-2-1)中得到了说明。

![](img/6f4cb062d269016fd43a971713922181_32_0.png)

使用一个存放销售档案的文件柜可以很好地解释这些优势。在基于行的格式中，文件柜的每个抽屉都包含关于单次销售的所有数据。一个抽屉包含销售对象、销售的商品、销售价格以及销售发生的时间。如果你总是想挖掘某次销售的所有信息，将所有这些信息捆绑在一起是实用的。

然而，在分析查询中，更常见的是查找销售档案的特定部分，而不是全部。一个例子可能是：你想制作一份包含你前五大客户的报告。这样你就知道应该对哪些客户投入额外精力并加以关照。如果你按照基于行的方式组织文件柜，每个抽屉包含一个客户的档案，那么你将不得不打开每一个抽屉来查看销售总额以及档案属于谁。

当我们按照基于列的方式组织文件柜时，每个抽屉包含所有客户的单一数据类别。这意味着其中一个抽屉将包含所有的销售价格。

顺序读取意味着你可以从抽屉中的第一个文件开始，一直读到下一个，直到到达抽屉末尾。这加快了速度，因为你不必关闭抽屉，去另一个抽屉，打开它，然后寻找相关文件。从价格抽屉中，你可以确定最大客户的档案ID。为了知道这些客户是谁，你去名字抽屉，浏览文件，直到找到与你刚刚找到的档案ID匹配的5个名字。这意味着你只需要打开2个抽屉，而不是所有抽屉，为你节省了大量的麻烦和时间。

由于这种列式格式，Arrow提供了O(1)，即*常数时间*的随机访问。这意味着无论数据集变得多大，访问任何单个数据点所需的时间都保持不变。如果我们回到文件柜的类比，这就像我们确切地知道每条信息存储在哪里。不仅是哪个抽屉，还包括抽屉中的确切位置。这意味着你不必在抽屉中搜索，直到找到相关的数据点。对于需要在大型数据集中访问特定数据点的操作来说，这是一个显著的性能优势。

Arrow支持多种流行语言的实现。在撰写本文时，这些语言包括：C/GLib、C++、C#、Go、Java、JavaScript、Julia、MATLAB、Python、R、Ruby和Rust。不同语言的实现程度可能不同：例如，`Float16`数据类型并非在所有语言中都实现了。

#### 注意

Float32数据类型是一种32位浮点数格式，也称为单精度浮点数。这比16位半精度格式更常见，并在范围和精度之间提供了良好的平衡。

这32位包含以下信息：

- 第1位表示符号位（0为正，1为负）
- 第2-9位表示分数乘以的指数
- 第10-32位表示分数，二进制表示前有一个隐含的前导1。

计算Float32值的公式如下：

$(-1)^{sign} * (1 + fraction) * 2^{(exponent - bias)}$

Float32的偏置是一个常数值127。这意味着实际的指数值（十进制形式）是通过从指数的二进制表示中减去这个偏置得到的。浮点数使用偏置的原因是为了确保它能够有效地表示非常大和非常小的数字。

例如，考虑以下二进制位的浮点数：

0 10000010 10100000000000000000000

- 0 - 表示浮点数为正。
- 10000010 - 二进制指数，十进制为130。
- 10100000000000000000000 - 这是二进制分数部分。它的计算方法是将一个隐含的前导1（对于规格化数）加到二进制数字上，解释如下：1（隐含的前导1）加上1*2^-1（第一位数字，代表0.5）加上0*2⁻²（第二位数字，由于为0而忽略）加上1*2⁻³（第三位数字，代表0.125）。后续数字为零，对值没有贡献。因此，分数等于1 + 0.5 + 0.125 = 1.625

将这些值代入公式得到：

- Float = (-1)⁰*(1 + 0.5 + 0.125)*2^(130-127)
- Float = 1 * 1.625 * 8
- Float = 13

许多语言的实现允许你使用共享的可变数据集，而无需序列化/反序列化。通常，不同语言对内存中数据的位表示方式有不同的实现。这意味着为了跨语言匹配数据，你首先必须从一种格式反序列化数据，然后将其序列化为另一种格式。这个转换步骤需要时间。Arrow通过允许所有支持的实现和语言以统一的方式与同一数据集通信来防止这种情况。这种共享可变数据集的方式称为进程间通信（IPC）。

Polars的核心是用Rust编写的，以利用该语言的性能。使用Arrow Rust实现，Polars实现了表2-1所示的数据类型。一些数据类型以不同的位大小多次出现。这允许你使用更小的内存占用空间来存储适合范围内的数据。

#### 表 2-1. Polars中可用的数据类型

| 组 | 类型 | 详情 | 范围 |
| :--- | :--- | :--- | :--- |
| 基类 | `DataType` | 所有Polars数据类型的基类。 | |
| 数值 | `Decimal` | 十进制128位类型，具有可选精度和非负刻度。 | 可以精确表示有效数字 |
| | `Float32` | 32位浮点类型。 | -3.4e+38 到 3.4e+38 |
| | `Float64` | 64位浮点类型。 | -1.7e+308 到 1.7e+308 |
| | `Int8` | 8位有符号整数类型。 | -128 到 128 |
| | `Int16` | 16位有符号整数类型。 | -32,768 到 32,767 |
| | `Int32` | 32位有符号整数类型。 | -2,147,483,648 到 2,147,483,647 |
| | `Int64` | 64位有符号整数类型。 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| | `UInt8` | 8位无符号整数类型。 | 0 到 255 |
| | `UInt16` | 16位无符号整数类型。 | 0 到 65,535 |
| | `UInt32` | 32位无符号整数类型。 | 0 到 4,294,967,295 |
| | `UInt64` | 64位无符号整数类型。 | 0 到 1.8446744e+19 |
| 时间 | `Date` | 日历日期类型。使用Arrow date32数据类型，自UNIX纪元1970-01-01以来的天数，作为int32。 | -5877641-06-24 到 5879610-09-09 |
| | `Datetime` | 日历日期和时间类型。自UNIX纪元以来的精确时间戳，用int64编码。默认单位为微秒。 | |
| | `Duration` | 时间持续时间/增量类型。 | |
| | `Time` | 一天中的时间类型。 | |
| 嵌套 | `Array(*args, **kwargs)` | 固定长度列表类型。 | |
| | `List(*args, **kwargs)` | 可变长度列表类型。 | |
| | `Struct(*args, **kwargs)` | 结构体类型。 | |
| 其他 | `Boolean` | 布尔类型，占用1位空间。 | True 或 False |
| | `Binary` | 具有可变长度字节的二进制类型。 | |
| | `Categorical` | 字符串集合的分类编码。如果一列包含少量唯一字符串，可以实现更高效的内存使用。 | |
| | `Null` | 表示Null / None值的类型。 | |
| | `Object` | 用于包装任意Python对象的类型。 | |
| | `String` | 可变长度的UTF-8编码字符串类型。 | |

| 分组 | 类型 | 详情 | 范围 |
| :--- | :--- | :--- | :--- |
| | 未知 | 表示无法静态确定的数据类型的类型。 | |

注意
有时在使用 Python 数据创建 DataFrame 时，可能需要添加任意的 Python 数据。一个例子可能是，在 DataFrame 中你想存储一个机器学习模型。在这种情况下，会使用 `Object` 数据类型。这种数据类型允许将任意的 Python 对象放入 DataFrame 中。

缺点是，这种数据无法使用常规函数进行处理。不会使用任何优化，因为 Polars 不会使用 Python 来查看数据代表什么。这意味着 `Object` 列可以被视为 DataFrame 中的乘客，在连接时被传递，但不参与优化计算。

通常，当数据可以用另一种数据类型表示时，不鼓励使用 `Object`，但它可能有其用例。

> **注意**
在文档中，你可能会发现 `Unknown` 数据类型。`Unknown` 数据类型仅在内部用作占位符，不应在你的代码中使用。

### 嵌套数据类型

你可能已经注意到嵌套数据类型有参数。这是因为嵌套数据类型是一类特殊的数据类型。当一个数据类型可以包含其他数据类型时，它就是嵌套的。参数定义了诸如它可以包含多少个元素以及它包含哪些数据类型之类的事情。Polars 有三种这样的类型：*Array*、*List* 和 *Struct*。

`Array` 与 Numpy 的 `ndarray` 非常相似。它是一个由相同数据类型元素组成的集合。除此之外，数组的长度在所有行上必须相同。`Array` 接受的参数是数组的宽度和数组中的数据类型。

```python
import polars as pl

array_df = pl.DataFrame(
    [
        pl.Series("array_1", [[1, 3], [2, 5]]),
        pl.Series("array_2", [[1, 7, 3], [8, 1, 0]]),
    ],
    schema={
        "array_1": pl.Array(width=2, inner=pl.Int64),
        "array_2": pl.Array(width=3, inner=pl.Int64)
    }
)
array_df
```

```
shape: (2, 2)

| array_1 | array_2 |
| --- | --- |
| array[i64, 2] | array[i64, 3] |
| [1, 3] | [1, 7, 3] |
| [2, 5] | [8, 1, 0] |
```

`List` 与 `Array` 类似，因为它也是由相同数据类型元素组成的集合。然而，与 `Array` 不同的是，`List` 不必在每一行上都具有相同的长度。请注意，它不同于可以包含不同数据类型的 Python `list`。可以通过将数据类型设为 `Object` 来在列中存储 Python 列表。`List` 接受的唯一参数是它包含的数据类型。

```python
list_df = pl.DataFrame(
    {
        "integer_lists": [[1, 2], [3, 4]],
        "float_lists": [[1.0, 2.0], [3.0, 4.0]],
    }
)
list_df
```

```
shape: (2, 2)

| integer_lists | float_lists |
| --- | --- |
| list[i64] | list[f64] |
| [1, 2] | [1.0, 2.0] |
| [3, 4] | [3.0, 4.0] |
```

最后，`Struct` 是在 Polars 中处理多列的惯用方式。Polars 转换数据的方式是使用表达式。我们将在[第 4 章](#)中深入探讨它们，目前你需要知道的是，它们是将输入 `Series` 映射到输出（也是 `Series` 类型）的函数：`fn(Series) -> Series`。为了允许表达式使用多列作为输入，可以使用 `Struct` 数据类型将列的集合表示为单列。

这样，需要多列作为输入的表达式仍然可以满足只接受一个 Series 作为输入的要求。这意味着 `Struct` 可以包含不同的数据类型，只要它们在行上匹配即可。可以使用 Python 字典来构造 *Struct*，如下所示：

```python
rating_series = pl.Series(
    "ratings",
    [
        {"Movie": "Cars", "Theatre": "NE", "Avg_Rating": 4.5},
        {"Movie": "Toy Story", "Theatre": "ME", "Avg_Rating": 4.9},
    ],
)
rating_series
```

```
shape: (2,)
Series: 'ratings' [struct[3]]
[
	{"Cars","NE",4.5}
	{"Toy Story","ME",4.9}
]
```

### 缺失值

在 Polars 中，缺失数据始终用 `null` 表示。这种表示缺失值的 `null` 适用于*所有数据类型*，包括数值类型。有关缺失值的信息存储在 Arrow 数组的元数据中。

此外，一个值是否缺失存储在其*有效性位图*中，如果值存在则该位设置为 1，如果缺失则设置为 0。这使你可以使用 `null_count()` 和 `is_null()` 等方法廉价地检查列中有多少个值缺失。

为了演示这一点，我们将创建一个包含一些缺失值的 DataFrame：

```python
df = pl.DataFrame(
    {
        "value": [None, 2, 3, 4, None, None, 7, 8, 9, 10]
    },
)
print(df)
```

```
shape: (10, 1)
┌──────────┐
│ value    │
│ ---      │
│ i64      │
╞══════════╡
│ null     │
│ 2        │
│ 3        │
│ 4        │
│ null     │
│ null     │
│ 7        │
│ 8        │
│ 9        │
│ 10       │
└──────────┘
```

| i64 |
|---|
| null |
| 2 |
| 3 |
| 4 |
| null |
| null |
| 7 |
| 8 |
| 9 |
| null |

你可以使用 `fill_null()` 方法填充缺失数据，该方法可以通过多种方式调用：

- 使用单个值
- 使用填充策略
- 使用表达式
- 使用插值

以下示例展示了如何使用单个值 `pl.lit(...)` 进行填充：

```python
print(
    df
    .with_columns(
        pl.col("value")
        .fill_null(-1)
        .alias("filled_with_lit")
    )
)
```

```
shape: (10, 2)
| value   | filled_with_lit |
| ---     | ---             |
| i64     | i64             |
| null    | -1              |
| 2       | 2               |
| 3       | 3               |
| 4       | 4               |
| null    | -1              |
| null    | -1              |
| 7       | 7               |
| 8       | 8               |
| 9       | 9               |
| null    | -1              |
```

第二个选项是使用填充策略。*填充策略*允许你从以下列表中选择一种插补方法：

- `None`：不填充缺失值。
- `forward`：用前一个非空值填充。
- `backward`：用下一个非空值填充。
- `min`：用列的最小值填充。
- `max`：用列的最大值填充。
- `mean`：用列的平均值填充。请注意，这个 `mean` 会被转换为列的数据类型，对于整数来说，这意味着小数部分会被截断。
- `zero`：用 0 填充。
- `one`：用 1 填充。

在下面的示例中，你将看到所有这些策略并列展示：

```python
print(
    df
    .with_columns(
        pl.col("value")
        .fill_null(strategy="forward")
        .alias("forward"),
        pl.col("value")
        .fill_null(strategy="backward")
        .alias("backward"),
        pl.col("value")
        .fill_null(strategy="min")
        .alias("min"),
        pl.col("value")
        .fill_null(strategy="max")
        .alias("max"),
        pl.col("value")
        .fill_null(strategy="mean")
        .alias("mean"),
        pl.col("value")
        .fill_null(strategy="zero")
        .alias("zero"),
        pl.col("value")
        .fill_null(strategy="one")
        .alias("one"),
    )
)
```

```
shape: (10, 8)

| value | forward | backward | min | max | mean |
| --- | --- | --- | --- | --- | --- |
| i64 | i64 | i64 | i64 | i64 | i64 |
| null | null | 2 | 2 | 9 | 5 |
| 2 | 2 | 2 | 2 | 2 | 2 |
| 3 | 3 | 3 | 3 | 3 | 3 |
| 4 | 4 | 4 | 4 | 4 | 4 |
| null | 4 | 7 | 2 | 9 | 5 |
| null | 4 | 7 | 2 | 9 | 5 |
| 7 | 7 | 7 | 7 | 7 | 7 |
| 8 | 8 | 8 | 8 | 8 | 8 |
| 9 | 9 | 9 | 9 | 9 | 9 |
| null | 9 | null | 2 | 9 | 5 |
```

填充空值的第三种方式是使用表达式，如 `pl.col("value").mean()`：

```python
print(
    df
    .with_columns(
        pl.col("value")
        .fill_null(pl.col("value").mean())
        .alias("expression_mean")
    )
)
```

```
shape: (10, 2)

| value | expression_mean |
|---|---|
| i64 | f64 |
| null | 5.5 |
| 2 | 2.0 |
| 3 | 3.0 |
| 4 | 4.0 |
```

### Series、DataFrame 与 LazyFrame

所有这些类型的数据都可以存储在 *Series* 或 *DataFrame* 中。`Series` 是一个包含相同数据类型数据的单列。DataFrame 是一个二维数据结构，它将数据表示为带有行和列的表格。DataFrame 在内部表示为一系列相同长度的 `Series`。每个 `Series`（因此 DataFrame 中的每一列）在内部都表示为一个 `ChunkedArray`。

`ChunkedArray` 是一个用于存储一系列数据数组的容器类。使用 ChunkedArray 而不是包含所有数据的单个数组，可以实现多项优化，包括优化的内存管理。当你向 ChunkedArray 添加数据时，数据会被添加到现有对象中。这样 Polars 就不必将数据复制到新对象中，也不必对旧对象进行垃圾回收，从而节省时间。此外，Polars 允许将数据分割成可以单独并行操作的块，以最大化性能。每个块可以由不同的 CPU 核心处理，从而显著加快计算速度。

**注意**

管理这些块优化了 Polars 处理数据的方式。*重新分块* 是指更改 ChunkedArray 块大小的过程。在 Polars 中，重新分块通常指将所有数据放入单个块中。在每个块内，数据在内存中保持连续。在即时模式下，读取数据后会进行重新分块。这样做是因为假设在即时模式下，用户希望对数据进行分析。通常，同一个数据框会被查询多次，这使得重新分块所花费的额外时间是值得的。当使用惰性求值时，查询优化器会决定何时进行重新分块。

通常，这是你不需要考虑的事情。只需知道，在操作中将 `rechunk` 参数设置为 `True` 时，实际上会发生两个操作。在进行基准测试时，这一点需要考虑。

LazyFrame 是一个惰性求值的 DataFrame。这意味着，DataFrame 是一个包含所有内存中数据的对象，而 LazyFrame 根本不包含任何实际数据。所有应用于它的读取操作和转换操作在需要之前都不会被求值。在需要结果 DataFrame 之前，它只不过是一个包含获取最终结果所需计算步骤的查询图。使用这个图可以通过查询优化器提供多种优化机会。

我们将在第 5 章深入探讨不同 API 的使用，其中包括 Lazy API。

### 数据类型转换

`Series` 的功能之一是 `cast()`。这会将数据类型从当前类型更改为作为参数提供的类型。假设解析 csv 文件后，其中的所有数据目前都是字符串。结合 DataFrame 函数 `.estimated_size()`，我们可以估算 DataFrame 占用的内存大小。

```python
string_df = pl.DataFrame({"id": ["10000", "20000", "30000"]})
print(string_df)
print(f"Estimated size: {string_df.estimated_size('mb'):.2f} MB")
```

```
shape: (3, 1)

| id    |
| ---   |
| str   |
|-------|
| 10000 |
| 20000 |
| 30000 |

Estimated size: 15 bytes
```

然而，你知道其中一列只包含数字数据类型，这些类型可以更高效地存储。更改数据类型看起来像这样：

```python
int_df = string_df.select(pl.col("id").cast(pl.U16))
print(int_df)
print(f"Estimated size: {int_df.estimated_size('kb'):.2f} kb")
```

```
shape: (3, 1)

| id   |
| ---  |
| u16  |
|------|
| 10000|
| 20000|
| 30000|

Estimated size: 6 bytes
```

这个简单的 `cast` 到更合适的数据类型，将使用的内存大幅减少了估计超过 60%！使用最优的数据类型可以提供很多性能优势。

表 [表 2-1](Table 2-1) 显示了相关数据类型的范围。通过选择仍然适用的最小尺寸数据类型，可以优化内存使用。

在上面的示例中，你将 cast 函数用作表达式。你也可以在 DataFrame 或 LazyFrame 上使用它。在这种情况下，你可以使用单个数据类型（所有列都可以映射到该类型）或 *映射* 来一次性转换多个列。这个映射可以是一个 Python 字典，描述哪些列应该转换为哪种数据类型。键可以是列名或列选择器。以下是使用 `cast()` 函数的方法，首先将所有内容转换为一种数据类型：

```python
df = pl.DataFrame(
    {
        "id": [10000, 20000, 30000],
        "value": [1.0, 2.0, 3.0],
        "value2": ["1", "2", "3"],
    }
)
df.cast(pl.UInt16)
```

```
shape: (3, 3)
+------+-------+--------+
| id   | value | value2 |
| ---  | ---   | ---    |
| u16  | u16   | u16    |
+------+-------+--------+
| 10000 | 1 | 1 |
| 20000 | 2 | 2 |
| 30000 | 3 | 3 |
```

或者使用映射来专门转换列：

```python
df.cast({"id": pl.UInt16, "value": pl.Float32, "value2": pl.UInt8})
```

```
shape: (3, 3)

| id | value | value2 |
| --- | --- | --- |
| u16 | f32 | u8 |
| 10000 | 1.0 | 1 |
| 20000 | 2.0 | 2 |
| 30000 | 3.0 | 3 |
```

你也可以将特定数据类型转换为其他类型，如下所示：

```python
df.cast({pl.Float64: pl.Float32, pl.String: pl.UInt8})
```

```
shape: (3, 3)

| id | value | value2 |
| --- | --- | --- |
| i64 | f32 | u8 |
| 10000 | 1.0 | 1 |
| 20000 | 2.0 | 2 |
| 30000 | 3.0 | 3 |
```

最后，你可以使用列选择器来转换列：

```python
import polars.selectors as cs
df.cast({cs.numeric(): pl.UInt16})
```

```
shape: (3, 3)

| id | value | value2 |
| --- | --- | --- |
| u16 | u16 | str |
| 10000 | 1 | 1 |
| 20000 | 2 | 2 |
| 30000 | 3 | 3 |
```

基本的转换并不总是能神奇地奏效。在某些情况下，需要使用特殊方法，因为没有额外的知识就无法解析数据。其中一个例子是从 `String` 解析 `DateTime`。在 [第 8 章](#) 中，你将了解到允许进行这种更高级转换的方法。

### 总结

在本章中，你学习了以下内容：

- Polars 底层使用的 Arrow 内存规范。
- Polars 提供用于数据存储的不同数据类型。
- 一些数据类型提供其自身的特殊操作，例如字符串、分类数据和时间相关数据类型。我们将在第 10 章深入探讨这些细节。
- Polars 如何处理缺失数据。
- Polars 提供用于处理这些数据的结构：Series、DataFrame 和 LazyFrame。
- 使用 `cast()` 更改数据类型

这些知识可以用来填充我们的 DataFrame。在下一章中，你将深入了解 Polars 提供的不同 API，以处理这些数据。

## 第 3 章. 即时 API 与惰性 API

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 6 章。请注意，GitHub 仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的内容，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

在本章中，我们将探讨两种不同类型的 Polars 应用程序编程接口（API）：即时 API 和惰性 API。每种 API 针对特定的用例，并具有独特的性能特征。理解这些 API 对于有效使用 Polars 的数据处理和分析能力至关重要。

即时 API 使用立即执行模型。函数按顺序执行，数据操作实时发生。这种模型非常适合数据探索和迭代任务，提供每次操作后立即获得反馈。这种即时性与 Pandas 中的用户体验相似，为熟悉 Pandas 的用户提供了平滑的过渡。

相反，惰性 API 将数据转换的执行推迟到必要时才进行。这种延迟执行使 Polars 能够全面优化查询，从而提高性能，尤其是在大规模和性能敏感的场景中。

理解这些 API 及其优化策略的细微差别，对于充分发挥 Polars 在数据分析和操作方面的潜力至关重要。在本章结束时，你将掌握相关知识，能够根据需求选择合适的 API，并在数据科学项目中有效地使用它。

### 即时 API：DataFrame

Polars 中的即时 API 采用即时执行模型，其中每个函数都按顺序、逐行在数据集上执行。这种方法对于数据探索和迭代分析特别有效，因为它允许在每一步都与数据进行直接交互。用户在中间结果上执行函数，提供即时反馈和见解，这对于对后续查询做出明智决策非常有价值。这种执行风格与 Pandas 等包提供的体验非常相似，使其成为从 Pandas 工作流过渡或习惯于该工作流的用户的熟悉且直观的选择。

在这个例子中，我们将通过一个实际应用来探索 Polars 的即时 API。我们有一个出租车行程数据集，我们的目标是分析数据，找出按每行驶距离收入计算的前三大供应商。让我们逐步分解这个过程，了解即时 API 如何促进这种分析。请注意，我们使用 `%%time` 单元格魔法来计时并打印代码执行所需的时间。

```python
import polars as pl
```

```python
%%time
trips = pl.read_parquet("data/taxi/yellow_tripdata")
sum_per_vendor = trips.group_by("VendorID").sum()

income_per_distance_per_vendor = sum_per_vendor.select(
    "VendorID",
    income_per_distance=pl.col("total_amount") / pl.col("trip_distance")
)

top_three = (
    income_per_distance_per_vendor.sort(
        by="income_per_distance",
        descending=True
    )
    .head(3)
)
top_three
```

```
CPU times: user 9.45 s, sys: 8.7 s, total: 18.1 s
Wall time: 8.52 s
shape: (3, 2)

| VendorID | income_per_distance |
| --- | --- |
| i64 | f64 |
| 1 | 6.434789 |
| 6 | 5.296493 |
| 5 | 4.731557 |
```

这会读取所有匹配 glob 模式的 Parquet 文件。*glob 模式* 是一种字符串定义，用于通过匹配模式来指定文件名组。我们将在关于读写数据的 [第 4 章](Chapter 4) 中深入探讨这一点。目前，只需知道数据集由多个文件组成，Polars 会一次性将它们读入 DataFrame。函数 `read_parquet()` 返回一个 DataFrame，该 DataFrame 使用即时 API 执行。

2.  所有列都按 VendorID 进行了求和，因此你可以使用总金额进行计算。
3.  从这些总和中，你可以计算每个供应商所有行程的每行驶距离平均收入。

数据排序后，你可以选择前三个，回答我们之前的问题：“按每行驶距离收入计算，前三大供应商是谁？”

进行此类分析时，通常最好将主要问题分解为更小的部分来处理。这样，你可以在每一步看到数据，这有助于你为下一步做出更好的选择。

### 惰性 API：LazyFrame

*惰性 API* 将所有选择、过滤和操作的执行推迟到实际需要的那一刻。这为查询引擎提供了更多关于实际需要哪些数据和转换的信息，并允许进行一系列优化，从而大幅提高性能。我们接下来将讨论这些优化。惰性 API 的最佳用例包括大型复杂数据集和性能关键型应用，其中速度至关重要。

接下来，我们将讨论查询规划器应用于惰性查询的一些最大优化。这些优化使得惰性 API 成为这些用例的绝佳选择。

### LazyFrame 扫描级别优化

第一组优化考虑了扫描级别的数据加载。*扫描级别* 是 Polars 从其源读取数据的执行层。这些优化侧重于完全避免读取不会被使用的数据。

*谓词下推* 意味着通过将列选择尽可能向上游移动来优化查询。这可以防止未使用的列被读入内存。

在这个例子中，我们将探索与刚才用于即时 API 相同的数据集。我们仍然试图找出按每行驶距离收入计算的前三大供应商。然而，这次我们将使用惰性 API：

```python
lf = pl.scan_parquet("data/taxi/yellow_tripdata_2020-01.parquet")
lf.select(pl.col("trip_distance")).show_graph()
```

- `scan_parquet()` 不会立即从磁盘读取文件。相反，它返回一个 LazyFrame，其中只扫描了相关的元数据。此元数据包含诸如模式以及行数和列数等信息。LazyFrame 暴露了 Polars 的惰性 API。可用的方法实际上相同，区别在于它只在调用 `.collect()` 时才执行。
- 这仅选择 `trip_distance` 列，然后使用 `show_graph()` 打印查询计划，以便你可以查看查询引擎中发生了什么。你可以看到，在 π 符号后面，首先只有 19 列中的 1 列将被读入内存。

![](img/6f4cb062d269016fd43a971713922181_70_0.png)

*图 3-1. 扫描出租车数据集并选择单列时生成的查询计划。*

*查询计划* 需要一些解释：

- 执行的第一步是底部的步骤，因此请从下往上阅读图表。
- 每个方框对应查询计划中的一个阶段。
- σ 代表 SELECTION（选择），表示任何行过滤条件。
- π 代表 PROJECTION（投影），表示选择列的子集。

在 [图 3-1](Figure 3-1) 中，你可以看到 π 包含从 19 个可用列中选择 1 列。在 [图 3-2](Figure 3-2) 中，你可以看到 σ 包含对 `trip_distance` 列的过滤。

接下来是下一个优化，*谓词下推* 类似于投影下推，但它侧重于过滤行而不是选择列。这有助于避免读取不需要的行。

```python
lf.filter(pl.col("trip_distance") > 10).show_graph()
```

![](img/6f4cb062d269016fd43a971713922181_71_0.png)

上面的代码过滤 `trip_distance` 列，选择值大于 10 的行。在图 [图 3-2](Figure 3-2) 中，你可以看到 σ 后面的过滤器。此过滤器将逐行应用。

最后一个是 *切片下推*，它仅从扫描级别（数据被读入内存的地方）加载所需的数据切片。与谓词下推类似，它防止读取未使用的行，但它不是基于过滤器读取行，而是基于行是否属于特定数据块来读取行，使用此命令：

```python
lf.fetch(n_rows=2)
```

```
shape: (2, 19)

| VendorID | tpep_pickup_datetime | tpep_dropoff_datetime | ... | total_amount |
| --- | --- | --- | --- | --- |
| i64 | datetime[ns] | datetime[ns] | ... | f64 |
| 1 | 2022-01-01 00:35:40 | 2022-01-01 00:53:29 | ... | 21.95 |
| 1 | 2022-01-01 00:33:43 | 2022-01-01 00:42:07 | ... | 13.3 |
```

此操作仅在扫描级别获取数据的前两行，并收集该帧，然后作为 DataFrame 返回。

方法 `fetch(10)` 和 `head(10)` 相似但不相同。`fetch(n_rows: int)` 方法将在扫描级别加载前 `n_rows` 行，而 `head(n_rows: int)` 则在最后应用。这意味着应用 `fetch()` 时，查询计划中的任何聚合结果将与完整运行的结果大相径庭。

另一方面，使用 `head()` 会运行完整的计算，只在最后挑选出结果。最好使用 `fetch()` 来快速测试查询计划是否能运行，而 `head()` 可用于过滤出使用完整数据计算出的前几个结果。

这些下推完全阻止了在不需要的数据上执行后续应用的转换。

### 其他优化

其他优化更侧重于高效计算。为此，我们将创建一个小型 LazyFrame 作为运行示例。

```python
lazy_df = pl.LazyFrame({
    "foo": [1, 2, 3, 4, 5],
    "bar": [6, 7, 8, 9, 10]
})
```

其中一种优化是 *公共子计划消除*。*子计划* 或 *子树* 是查询计划中的一组步骤。当某些操作...

### 性能差异

我们建议您尝试使用惰性（lazy）和急切（eager）API 执行相同的查询。这是了解其深度优化优势的好方法。让我们来检查一下之前在存储为 Parquet 格式的出租车行程记录数据集上运行的急切查询：

```python
%%time
trips = pl.scan_parquet("data/taxi/yellow_tripdat
sum_per_vendor = trips.group_by("VendorID").sum(
income_per_distance_per_vendor = sum_per_vendor.s
    "VendorID",
    income_per_distance=pl.col("total_amount") /
)
top_three = income_per_distance_per_vendor.sort(
by="income_per_distance",
descending=True
).head(3)
top_three.collect()
```

```
CPU times: user 2.01 s, sys: 301 ms, total: 2.31
Wall time: 592 ms
shape: (3, 2)

| VendorID | income_per_distance |
| --- | --- |
| i64 | f64 |
| 1 | 6.434789 |
| 6 | 5.296493 |
| 5 | 4.731557 |
```

这返回了相同的 DataFrame，但惰性 API 的执行速度比急切 API 快约 10 倍！这就是我们所说的*极速*。

在 Polars 中，LazyFrame 仅在调用 `collect()` 方法时才会被求值并转换为 DataFrame。虽然这种惰性求值提供了效率提升，但必须注意，后续对 `collect()` 的调用将从头开始重新计算 LazyFrame。这意味着相同的计算将被多次运行，而您需要避免这种情况。

我们将创建一个包含两列三行的小型 LazyFrame，并模拟它是一个计算时间很长的大型数据集。

```python
lf = pl.LazyFrame({"col1": [1,2,3], "col2": [4,5,6]})
# Some heavy computation
print(lf.collect())
print(lf.with_columns(pl.col("col1") + 1).collect())
```

```
shape: (3, 2)
+------+------+
| col1 | col2 |
| ---  | ---  |
| i64  | i64  |
+======+======+
| 1    | 4    |
| 2    | 5    |
| 3    | 6    |
+------+------+

shape: (3, 2)
+------+------+
| col1 | col2 |
| ---  | ---  |
| i64  | i64  |
+======+======+
| 2    | 4    |
| 3    | 5    |
| 4    | 6    |
+------+------+
```

### 功能差异

LazyFrame 和 DataFrame 之间的主要区别在于，在 LazyFrame 中，数据在收集（collect）之前是不可用的。这意味着某些功能将不可用。我们将在下一节中介绍不同类型的操作并指出差异。

### 聚合

所有可以应用于 DataFrame 的*聚合*操作（例如获取列的平均值、最小值和最大值）也可以应用于 LazyFrame。这些操作不需要查询规划器预先了解数据，它们将被添加到查询计划中，在数据收集时执行。仅 DataFrame 可用的方法集是*水平聚合*，如表 3-1 所示。水平聚合是按行跨列应用的操作，例如 `sum_horizontal()`。

表 3-1. DataFrame 与 LazyFrame 的聚合方法

| 方法 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.max()` | ✓ | ✓ |
| `.max_horizontal()` | ✓ | |
| `.mean()` | ✓ | ✓ |
| `.mean_horizontal(...)` | ✓ | |
| `.median()` | ✓ | ✓ |
| `.min()` | ✓ | ✓ |
| `.min_horizontal()` | ✓ | |
| `.null_count()` | ✓ | ✓ |
| `.product()` | ✓ | |
| `.quantile(...)` | ✓ | ✓ |
| `.std(...)` | ✓ | ✓ |
| `.sum()` | ✓ | ✓ |
| `.sum_horizontal(...)` | ✓ | |
| `.var(...)` | ✓ | ✓ |

### 属性

在 DataFrame 可用的所有*属性*中，LazyFrame 缺少 `shape`、`height` 和 `flags`，如表 3-2 所示。前两个描述了 DataFrame 的列数和行数，这只能在数据可用后才能给出。`flags` 是一个包含指示器的字典，例如列是否已排序，这在内部用于优化。

表 3-2. DataFrame 与 LazyFrame 的属性

| 属性 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.columns` | ✓ | ✓ |
| `.dtypes` | ✓ | ✓ |
| `.flags` | ✓ | |
| `.height` | ✓ | |
| `.schema` | ✓ | ✓ |
| `.shape` | ✓ | |
| `.width` | ✓ | ✓ |

### 计算

DataFrame 拥有*计算*方法 `fold()` 和 `hash_rows()`，而 LazyFrame 完全没有计算方法。这两种计算都是行级归约。`fold()` 允许您提供一个将两个 Series 归约为一个的函数，而 `hash_rows()` 只是将一行的所有信息哈希为一个 `UInt64` 值。

##### 描述性

LazyFrame 唯一的*描述性*方法是 `explain()` 和 `show_graph()`，用于展示查询计划，如表 3-3 所示。DataFrame 有许多方法来展示数据的具体信息，例如 `describe()` 和 `estimated_size()`。

表 3-3. DataFrame 与 LazyFrame 的描述性方法

| 方法 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.approx_n_unique()` | ✓ | |
| `.describe(...)` | ✓ | |
| `.estimated_size(...)` | ✓ | |
| `.explain(...)` | | ✓ |
| `.glimpse()` | ✓ | |
| `.is_duplicated()` | ✓ | |
| `.is_empty()` | ✓ | |
| `.is_unique()` | ✓ | |
| `.n_chunks()` | ✓ | |
| `.n_unique(...)` | ✓ | |
| `.show_graph(...)` | | ✓ |

### GroupBy

您可以应用于 GroupBy 上下文中*分组*的所有方法在两者中都是相同的，不同之处在于 DataFrame 允许您迭代分组，如表 3-4 所示。

表 3-4. DataFrame 与 LazyFrame 的 GroupBy 方法

| 方法 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.__iter__()` | ✓ | |
| `.agg(...)` | ✓ | ✓ |
| `.all()` | ✓ | ✓ |
| `.apply(...)` | ✓ | ✓ |
| `.count()` | ✓ | ✓ |
| `.first()` | ✓ | ✓ |
| `.head(...)` | ✓ | ✓ |
| `.last()` | ✓ | ✓ |
| `.map_groups(...)` | ✓ | ✓ |
| `.max()` | ✓ | ✓ |
| `.mean()` | ✓ | ✓ |
| `.median()` | ✓ | ✓ |
| `.min()` | ✓ | ✓ |
| `.n_unique()` | ✓ | ✓ |

### 导出

DataFrame 有多种选项可以将数据导出为不同格式。格式包括 Arrow、Numpy、Pandas、字典、包含结构体的 Series，甚至包含初始化 DataFrame 所需 Python 代码的字符串！由于 LazyFrame 没有任何数据，因此无法进行导出。

### 操作与选择

*操作*和*选择*方法是最重要的。它们包含了数据操作的核心功能。表 3-5 展示了两种 API 之间的诸多差异。

表 3-5. DataFrame 与 LazyFrame 的操作方法对比

| 方法 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.approx_n_unique()` | | ✓ |
| `.bottom_k(...)` | ✓ | ✓ |
| `.cast(...)` | ✓ | ✓ |
| `.clear(...)` | ✓ | ✓ |
| `.clone()` | ✓ | ✓ |
| `.drop(...)` | ✓ | ✓ |
| `.drop_in_place(...)` | ✓ | |
| `.drop_nulls(...)` | ✓ | ✓ |
| `.explode(...)` | ✓ | ✓ |
| `.extend(...)` | ✓ | |
| `.fill_nan(...)` | ✓ | ✓ |
| `.fill_null(...)` | ✓ | ✓ |
| `.filter(...)` | ✓ | ✓ |
| `.find_idx_by_name(...)` | ✓ | |
| `.first()` | | ✓ |
| `.gather_every(...)` | ✓ | ✓ |
| `.get_column(...)` | ✓ | |
| `.get_column_index(...)` | ✓ | |
| `.get_columns()` | ✓ | |
| `.group_by(...)` | ✓ | ✓ |
| `.group_by_dynamic(...)` | ✓ | ✓ |
| `.group_by_rolling(...)` | ✓ | ✓ |
| `.head(...)` | ✓ | ✓ |
| `.hstack(...)` | ✓ | |
| `.insert_at_idx(...)` | ✓ | |
| `.insert_column(...)` | ✓ | |
| `.inspect(...)` | | ✓ |
| `.interpolate()` | ✓ | ✓ |
| `.item(...)` | ✓ | |
| `.iter_columns()` | ✓ | |
| `.iter_rows()` | ✓ | |
| `.iter_slices(...)` | ✓ | |
| `.join(...)` | ✓ | ✓ |
| `.join_asof(...)` | ✓ | ✓ |
| `.last()` | | ✓ |
| `.limit(...)` | ✓ | ✓ |
| `.melt(...)` | ✓ | ✓ |
| `.merge_sorted(...)` | ✓ | ✓ |
| `.partition_by()` | ✓ | |
| `.pipe(...)` | ✓ | |
| `.pivot(...)` | ✓ | |
| `.rechunk()` | ✓ | |
| `.rename(...)` | ✓ | ✓ |
| `.replace(...)` | ✓ | |
| `.replace_at_idx(...)` | ✓ | |
| `.replace_column(...)` | ✓ | |
| `.reverse()` | ✓ | ✓ |
| `.rolling(...)` | ✓ | ✓ |
| `.row()` | ✓ | |
| `.rows()` | ✓ | |
| `.rows_by_key(...)` | ✓ | |
| `.sample(...)` | ✓ | |
| `.select(...)` | ✓ | ✓ |
| `.select_seq(...)` | ✓ | ✓ |
| `.set_sorted(...)` | ✓ | ✓ |
| `.shift(...)` | ✓ | ✓ |
| `.shift_and_fill(...)` | ✓ | ✓ |
| `.shrink_to_fit(...)` | ✓ | |
| `.slice(...)` | ✓ | ✓ |
| `.sort(...)` | ✓ | ✓ |
| `.tail(...)` | ✓ | ✓ |
| `.take_every(...)` | ✓ | ✓ |
| `.top_k(...)` | ✓ | ✓ |
| `.to_dummies(...)` | ✓ | |
| `.to_series(...)` | ✓ | |
| `.transpose(...)` | ✓ | |
| `.unique(...)` | ✓ | ✓ |
| `.unnest(...)` | ✓ | ✓ |
| `.unstack(...)` | ✓ | |
| `.update(...)` | ✓ | ✓ |
| `.upsample(...)` | ✓ | |
| `.vstack(...)` | ✓ | |
| `.with_columns(...)` | ✓ | ✓ |
| `.with_columns_seq(...)` | ✓ | ✓ |
| `.with_context(...)` | | ✓ |
| `.with_row_count(...)` | ✓ | ✓ |

### 杂项

*杂项*方法是指那些不属于其他任何类别的方法，如表 3-6 所示。

表 3-6. DataFrame 与 LazyFrame 的杂项方法对比

| 方法 | DataFrame | LazyFrame |
| :--- | :---: | :---: |
| `.cache()` | | ✓ |
| `.collect(...)` | | ✓ |
| `.collect_async()` | | ✓ |
| `.corr(...)` | ✓ | |
| `.equals(...)` | ✓ | |
| `.fetch(...)` | | ✓ |
| `.frame_equal(...)` | ✓ | |
| `.lazy()` | ✓ | ✓ |
| `.map(...)` | | ✓ |
| `.map_batches(...)` | | ✓ |
| `.map_rows(...)` | ✓ | |
| `.pipe(...)` | | ✓ |
| `.profile(...)` | | ✓ |

### 使用 Lazy API 流式模式进行核外计算

Lazy API 提供了一种特殊的模式来进行*核外*计算：即通过处理数据*块*来处理那些大到无法放入内存的数据。支持核外计算的惊人之处在于，它将处理数据的障碍从内存大小转移到了硬盘大小，这可能是数量级的差异！你可以通过向 `collect()` 函数传递 `streaming=True` 来触发此模式，将最终结果收集到内存中，或者你可以使用 `.sink_csv(...)`、`.sink_ipc(...)` 或 `.sink_parquet(...)` 将结果写入磁盘。如果你使用 `.collect(streaming=True)`，最终结果必须能放入内存。

在流式模式下，API 以行块的形式读取数据。这个块的大小是根据可用于执行工作的线程数和数据集中的列数来确定的。

你的系统上有多少个线程可用？要找出这个数字，你需要知道你的机器（或你正在使用的容器）默认可用的逻辑 CPU 核心数。通过运行以下代码，你可以找到这个数字：

```
pl.thread_pool_size()
```

```
12
```

虽然这个数字通常开箱即用，但可以通过环境变量来增加或减少线程数。如果同时运行其他 CPU 密集型任务，并且系统需要一些空间来防止其他进程超时，这可能会很有用。你必须在导入 Polars 之前设置此环境变量，使用以下代码。例如：

```
import os
os.environ["POLARS_MAX_THREADS"] = "2"
import polars as pl
```

> **注意**
> 理解 Python 环境变量

#### 示例 3-1.

Python 中的环境变量是可以在运行时环境中设置和读取的键值对。它们在几个方面特别有用：

1.  **安全性**：它们提供了一种安全的方式来存储敏感信息，如数据库凭证和 API 密钥，使其远离你的源代码。
2.  **配置**：环境变量允许你在不更改代码的情况下改变 Python 应用程序的行为。例如，你可以设置变量来区分开发和生产环境。
3.  **可移植性**：通过使用环境变量，你可以轻松地将应用程序迁移到不同的环境（本地、预发布、生产），而无需更改代码。

在 Python 中，你可以使用 `os` 模块，特别是 `os.environ` 来访问环境变量。这就像一个字典，你可以使用键来检索值。例如，`os.environ['POLARS_MAX_THREADS']` 会给你 Polars 允许使用的线程数。

要确定块大小，请使用以下公式：

```
thread_factor = max { 12 / n_threads, 1 }
chunk_size = max { 50000 / (n_cols * thread_factor), 1000 }
```

让我们分解一下：

如果你有 12 个或更多线程，`thread_factor` 将为 1；如果你有更少的线程，它将大于 1。这意味着 `thread_factor` 随着可用线程数的增加而减小。

![](img/6f4cb062d269016fd43a971713922181_98_0.png)

图 3-5. 线程因子

此代码将块大小设置为最大值 1000，或 `(50000 / n_cols * thread_factor)`。

如果线程因子增加（当可用线程较少时会发生这种情况），块大小也会增加。这意味着如果有更多可用线程，块大小将会缩小。其思想是同时处理更多的数据块，使用更多的内存。

如果数据集中的列更多，块大小也会减小，因为每行包含更多数据（因此使用更多内存）。

但是，可以覆盖流式块大小。如果 Polars 默认确定的块大小仍然导致内存问题，这可能是必要的。你可以使用以下配置设置来完成此操作：

```
pl.Config.set_streaming_chunk_size(1000)
```

### 技巧与窍门

在下一节中，我们将介绍一些技巧和窍门。其中大多数在你日常使用 Polars 时会非常实用。这通常是那种你在文档中找不到，但能让你的生活轻松很多的信息。

### 从 LazyFrame 到 DataFrame 以及反向转换

### Versa

![](img/6f4cb062d269016fd43a971713922181_100_0.png)

图 3-6. 切换到另一个 API 的操作

你可以通过单个命令在两种 API 之间切换，如[图 3-6](#figure-3-6)所示。

你可以通过在 DataFrame 或返回 DataFrame 的方法后面添加 `.lazy()`，从即时 API 切换到惰性 API。这不会触发任何计算，但会告诉查询规划器将内存中的数据作为新查询计划的起点。

你可以通过在 LazyFrame 或返回 LazyFrame 的函数上调用 `.collect()`，从惰性 API 切换到即时 API。这会执行为该 LazyFrame 构建的查询计划，触发计算。之后，结果将存储在 RAM 中。如果你使用流式模式，不调用 `.collect()` 而是调用 `.sink_parquet()`，结果将写入磁盘。

### 连接 DataFrame 和 LazyFrame

在 Polars 中执行连接操作时，涉及的数据结构*必须是相同类型*。具体来说，你不能直接将 DataFrame 与 LazyFrame 进行连接。例如，如果你有一个包含元数据的小 DataFrame，想要连接到一个存储在 LazyFrame 中的大数据集，你可能会想这样做。

以下代码片段会导致错误：

```
lf = pl.LazyFrame({"id": [1,2,3], "value1": [4,5,6]})
df = pl.DataFrame({"id": [1,2,3], "value2": [7,8,9]})

lf.join(df, on="id")
```

```
TypeError: expected `other` join table to be a LazyFrame
```

幸运的是，解决这个问题很简单。你可以通过附加 `.lazy()` 使 DataFrame 变为惰性，或者使用 `.collect()` 将 LazyFrame 物化。我们建议坚持使用惰性 API 以获得更好的性能和效率。

以下是通过使 DataFrame 变为惰性来成功执行连接的方法：

```
lf = pl.LazyFrame({"id": [1,2,3], "value1": [4,5,6]})
df = pl.DataFrame({"id": [1,2,3], "value2": [7,8,9]})

lf.join(df.lazy(), on="id")
```

```
<LazyFrame [3 cols, {"id": Int64 ... "value2": Int64}]>
```

在第一个输出中我们得到了 `TypeError`，而现在我们得到了一个有效的 LazyFrame！

### 缓存中间阶段

为避免不必要的重复计算，你可以通过在繁重计算后链接 `.collect().lazy()` 将 LazyFrame 缓存在内存中。这将评估 LazyFrame，将其保留在内存中，并返回一个新的 LazyFrame，指向存储在 RAM 中的物化数据。

以下是如何优化上述示例的方法：

```
lf = pl.LazyFrame({"col1": [1,2,3], "col2": [4,5,6]})
# 一些繁重的计算
lf = lf.collect().lazy()
print(lf.collect())
print(lf.with_columns(pl.col("col1") + 1).collect())
```

```
shape: (3, 2)

| col1 | col2 |
| --- | --- |
| i64 | i64 |
| 1 | 4 |
| 2 | 5 |
| 3 | 6 |

shape: (3, 2)

| col1 | col2 |
| --- | --- |
| i64 | i64 |
| 2 | 4 |
| 3 | 5 |
| 4 | 6 |
```

在处理资源密集型计算时，这种模式可以成为救星，因为它使你能够利用惰性求值的优势，同时减轻其计算上的缺点。

### 结论

在本章中，我们介绍了 Polars 中的即时 API 和惰性 API。除此之外，你还学到了：

- 即时 API 及其在 Polars 中以 DataFrame 形式表示。
- 惰性 API 及其在 Polars 中以 LazyFrame 形式表示。
- 每种 API 的最佳用例。
- 惰性 API 中可能的优化。
- 即时 API 和惰性 API 之间的功能差异。
- 惰性 API 流式模式，它允许你使用超出 RAM 大小的数据集进行核外计算。
- 一些实用技巧，例如如何使用缓存避免多次计算同一个 LazyFrame，以及如何连接 DataFrame 和 LazyFrame。

有了这些知识，你就可以确定哪种 API 最适合你的用例。现在是时候学习如何将数据从文件加载到我们在本章讨论的结构中了。下一章是关于从不同文件格式读取和写入数据。

## 第 4 章. 读取和写入数据

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 7 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的内容，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

既然你已经看到了一些基本概念，如数据类型和不同的 API，你就可以学习如何处理外部数据源了。这包括从文件和数据库读取数据到 Polars 中。我们还将介绍如何将结果写入文件和数据库。在本章结束时，你将能够开始处理自己的数据。我们鼓励你尽快开始使用自己的数据，因为这将使学习 Polars 不仅更愉快，而且更有效。

因为外部数据可能来自各种地方和各种方式，Polars 有超过 30 个与读取数据相关的函数，这些函数接受许多参数。在本章中涵盖每个函数和每个参数将是具有挑战性的，更重要的是，极其枯燥。这就是[官方 API 文档](https://docs.pola.rs/)的用途。相反，我们将专注于你最可能遇到的格式和情况。

在本章中，你将学习如何：

- 读取和写入多种格式的数据，包括 CSV、Excel 和 Parquet
- 使用通配符高效处理多个文件
- 正确读取缺失值
- 处理字符编码
- 以即时和惰性方式读取数据

我们使用了几个额外的包：

- `xlsx2csv` 用于读取 Excel 电子表格
- `chardet` 用于确定文件的字符编码
- `connectorx` 用于连接数据库
- `pyarrow` 用于读取 PyArrow 数据集

[第 1 章](https://example.com/chapter1)提供了如何安装这些包的说明。

为了演示如何处理各种数据格式，本章使用了大量数据集。获取相应文件的说明在[第 1 章](Chapter 1)中。我们假设你已将文件放在 *data* 子目录中。

像往常一样，我们从导入 Polars 开始：

```
python
import polars as pl
```

### 读取 CSV 文件

我们将从逗号分隔值（CSV）开始，这是在编程、数据分析和科学研究中最普遍的文件格式。尽管它很普遍，但它并非没有缺陷。当你拿到一个扩展名为 *.csv* 的文件时，你无法知道里面是什么：

- 分隔符是逗号、制表符、分号还是其他东西？
- 字符编码是 UTF-8、ASCII 还是其他？
- 是否有包含列名的表头？它有多少行？
- 缺失值如何表示？
- 值是否被正确引用？

Polars 可以处理所有这些情况，但可能需要一些试错。

想象一下，我们有一个简单的 CSV 文件，例如 *data/penguins.csv*。在我们立即将此数据加载到 Polars 之前，让我们使用命令行工具 `cat` 查看文件的原始内容（注意输出被截断了）：

```
$ cat data/penguins.csv
```

```
"rowid","species","island","bill_length_mm","bill_depth_mm","flipper_length_mm","body_mass_g","sex","year"
"1","Adelie","Torgersen",39.1,18.7,181,3750,"male",2007
"2","Adelie","Torgersen",39.5,17.4,186,3800,"female",2007
"3","Adelie","Torgersen",40.3,18,195,3250,"female",2007
"4","Adelie","Torgersen",NA,NA,NA,NA,NA,2007
... 还有 340 行
```

乍一看，这个 CSV 文件似乎确实很简单。第一行是表头，分隔符是逗号，这与 Polars 的默认设置相符。此外，字符编码与 UTF-8 兼容。（稍后会详细介绍。）这让我们有足够的信心将数据集读入 Polars DataFrame：

```
penguins = pl.read_csv("data/penguins.csv")
penguins
```

形状：(344, 9)

| 行ID | 物种 | 岛屿 | ... | 体重_克 |
| --- | --- | --- | --- | --- |
| i64 | str | str | ... | str |
| 1 | 阿德利企鹅 | 托格森岛 | ... | 3750 |
| 2 | 阿德利企鹅 | 托格森岛 | ... | 3800 |
| 3 | 阿德利企鹅 | 托格森岛 | ... | 3250 |
| 4 | 阿德利企鹅 | 托格森岛 | ... | NA |
| 5 | 阿德利企鹅 | 托格森岛 | ... | 3450 |
| ... | ... | ... | ... | ... |
| 340 | 帽带企鹅 | 梦幻岛 | ... | 4000 |
| 341 | 帽带企鹅 | 梦幻岛 | ... | 3400 |
| 342 | 帽带企鹅 | 梦幻岛 | ... | 3775 |
| 343 | 帽带企鹅 | 梦幻岛 | ... | 4100 |
| 344 | 帽带企鹅 | 梦幻岛 | ... | 3775 |

看起来这个CSV文件已被正确读取，但有一个问题：“NA”值未被识别为缺失值。我们将在下一节修复这个问题。

如果你的CSV文件有所不同，那么[表4-1](Table 4-1)中列出的参数或许能帮到你。

表4-1. 函数 `pl.read_csv()` 的常用参数

| 参数 | 描述 |
| :--- | :--- |
| `source` | 文件路径或类文件对象。 |
| `has_header` | 指示数据集的第一行是否为表头。 |
| `columns` | 要选择的列。接受列索引列表（从零开始）或列名列表。 |
| `separator` | 用作文件中分隔符的单字节字符。 |
| `skip_rows` | 从特定行数之后开始读取。 |
| `null_values` | 要解释为空值的值。 |
| `encoding` | 默认值：`utf8`。`utf8-lossy` 表示无效的 UTF-8 值将被替换为 � 字符。当使用 `utf8` 或 `utf8-lossy` 以外的编码时，输入首先在内存中使用 Python 进行解码。 |

#### 正确解析缺失值

数据集中存在缺失值是很常见的。不幸的是，对于像 CSV 这样的纯文本格式，没有标准的方式来表示这些值。我们在实践中见过的表示方式包括 NULL、Nil、None、NA、N/A、NaN、999999 和空字符串。

默认情况下，Polars 只将空字符串解释为缺失值。任何其他表示方式都需要作为字符串（或字符串列表）显式传递给 `null_values` 参数。那么，让我们来修复 *data/penguins.csv* 中的缺失值：

```
penguins = pl.read_csv("data/penguins.csv", null_values=["NA", "NaN", "null"])
penguins
```

```
形状：(344, 9)
| 行ID   | 物种   | 岛屿   | ... | 体重_克   |
| ---     | ---       | ---      | --- | ---           |
| i64     | str       | str      | ... | i64           |
| 1       | 阿德利企鹅    | 托格森岛| ... | 3750          |
| 2       | 阿德利企鹅    | 托格森岛| ... | 3800          |
| 3       | 阿德利企鹅    | 托格森岛| ... | 3250          |
| 4       | 阿德利企鹅    | 托格森岛| ... | null          |
| 5       | 阿德利企鹅    | 托格森岛| ... | 3450          |
| ...     | ...       | ...      | ... | ...           |
| 340     | 帽带企鹅 | 梦幻岛    | ... | 4000          |
| 341     | 帽带企鹅 | 梦幻岛    | ... | 3400          |
| 342     | 帽带企鹅 | 梦幻岛    | ... | 3775          |
| 343     | 帽带企鹅 | 梦幻岛    | ... | 4100          |
| 344     | 帽带企鹅 | 梦幻岛    | ... | 3775          |
```

**注意**

当 DataFrame 以 ASCII 形式呈现时（例如本书中），所有字符串都显示时不带引号。这意味着你无法通过视觉检查缺失值是否被正确解释。

当你使用 Jupyter Notebook 时，你会得到 DataFrame 的 HTML 渲染。在这里，缺失值显示为不带引号的 "null"，而常规字符串则显示时带引号。

如果你不确定所有缺失值是否都已正确解析，可以使用 `null_count()` 方法以编程方式计算它们：

```
(
    penguins
    .null_count()
)
```

```
.transpose(include_header=True, column_names=
```

```
形状：(9, 2)

| 列名 | 空值计数 |
| --- | --- |
| str | u32 |
| 行ID | 0 |
| 物种 | 0 |
| 岛屿 | 0 |
| 喙长_毫米 | 2 |
| 喙深_毫米 | 2 |
| 鳍长_毫米 | 2 |
| 体重_克 | 2 |
| 性别 | 11 |
| 年份 | 0 |
```

我们转置输出以更好地概览所有计数。

#### 读取非 UTF-8 编码的文件

每个文本文件都有特定的*字符编码*。字符编码是一种为字符集中的每个字符分配唯一代码的系统，使它们能够被计算机表示和处理。

Polars 假设 CSV 文件以 UTF-8 编码，这是一种广泛使用的编码。UTF-8 可以表示 Unicode 标准中的任何字符，该标准包含了来自多种语言（包括现代和历史语言）的大量字符以及各种符号。

如果你尝试读取一个编码不是 UTF-8 的 CSV 文件，理想情况下你会得到一个错误，就像我们在这里使用 *data/directors.csv* 时遇到的情况一样：

```
pl.read_csv("data/directors.csv")
```

```
ComputeError: could not parse `????` as dtype `str` (column 1)

The current offset in the file is 19 bytes.

You might want to try:
- increasing `infer_schema_length` (e.g. `infer_schema_length=10000`)
- specifying correct dtype with the `dtypes` argu
- setting `ignore_errors` to `True`,
- adding `????` to the `null_values` list.

Original error: invalid utf-8 sequence
```

显然 *data/directors.csv* 不是 UTF-8 编码的。

如果你开始猜测编码，你可能会找到一个不会让 Polars 报错的编码，但文件中的字节仍然可能被错误地解释。如果你不熟悉该语言，那么很难发现问题所在。

现在，假设有人告诉你，你的文件包含导演的名字，包括一些亚洲名字。你最好的猜测是尝试一种常用于中文字符的编码：

```
pl.read_csv("data/directors.csv", encoding="EUC-C
```

```
形状：(4, 3)

| 姓名 | 出生年份 | 国家 |
| --- | --- | --- |
| str | i64 | str |
| --- | --- | --- |
| 考侯 | 1930 | 汶塑 |
| Verhoeven | 1938 | オランダ |
| 弟宏 | 1942 | 泣塑 |
| Tarantino | 1963 | 势柜 |
```

这成功了。但真的成功了吗？当你通过翻译（例如，使用你最喜欢的搜索引擎）将第一个国家从中文翻译成英文时，它显示的是 "Weeping plastic"。什么？我们从未听说过这样的国家！

与其猜测编码，不如让 `chardet` 包来检测它。下面的函数返回给定文件名的编码。让我们将此函数应用于我们的 CSV 文件：

```
import chardet

def detect_encoding(filename: str) -> str:
    """Return the most probable character encoding"""
    with open(filename, "rb") as f:
        raw_data = f.read()
        result = chardet.detect(raw_data)
        return result["encoding"]

detect_encoding("data/directors.csv")
```

```
'EUC-JP'
```

所以 `chardet` 检测到了不同的编码——一种常用于日文字符的编码。让我们尝试在 Polars 中使用 "EUC-JP" 编码：

```
pl.read_csv("data/directors.csv", encoding="EUC-JP")
```

```
形状：(4, 3)

| 姓名 | 出生年份 | 国家 |
| --- | --- | --- |
| str | i64 | str |
| --- | --- | --- |
| 深作 | 1930 | 日本 |
| Verhoeven | 1938 | オランダ |
| 宮崎 | 1942 | 日本 |
| Tarantino | 1963 | 米国 |
```

现在这是正确的了。相信我们，我们检查过了。

结论：你最好不要猜测文件的编码。这不仅适用于 CSV 文件，也适用于所有基于文本的文件，包括 JSON、XML 和 HTML。

### 读取 Excel 电子表格

虽然 CSV 在数据密集型、程序化和分析场景中很常见，但 Excel 电子表格在商业场景中很常见，这些场景通常涉及手动数据检查、数据录入和基本分析。

它们可以包含复杂的数据、标记、公式和图表。尽管这些功能对商业应用很有用，但它们可能会妨碍将电子表格读入 Polars。理想情况下，电子表格应该只包含矩形形状的数据，就像 CSV 文件一样。

要将 Excel 电子表格读入 DataFrame，Polars 使用 `xlsx2csv` 包。（有关如何安装此包的说明可以在[第1章](https://example.com)中找到。）让我们读取 `data/top-2000-2023.xlsx`，这是一个来自 Top2000 的电子表格，Top2000 是一个荷兰年度广播节目。它包含了2023年由该电台听众投票选出的2000首最受欢迎的歌曲。

```
songs = pl.read_excel("data/top2000-2023.xlsx")
songs
```

```
形状：(2_001, 4)
| 排名 | 标题 | 艺术家
```

### 处理多个文件

如果你的数据分散在多个文件中，并且这些文件都具有相同的格式和模式，你或许可以一次性读取它们。

例如，我们考虑三家公司的每日股票信息：阿斯麦控股公司（ASML）、英伟达公司（NVDA）和台湾积体电路制造股份有限公司（TSM）。数据被分割成多个CSV文件，每家公司每年一个文件。文件按照 `data/stock/<symbol>/<year>.csv` 的模式命名。例如：*data/stock/nvda/2010.csv* 和 *data/stock/asml/2022.csv*。

由于这些文件具有相同的格式和模式，我们可以使用*通配符模式*。通配符模式可以包含特殊字符，例如星号（ * ）、问号（ ? ）或方括号（ [ ] ），它们充当通配符。星号匹配字符串中的零个或多个字符，而问号恰好匹配一个字符。例如，模式 `*.csv` 将匹配任何以 .csv 结尾的文件名，而模式 `file?.csv` 将匹配像 *file1.csv* 或 *file-A.csv* 这样的文件，但不匹配 file12.csv。要匹配某个集合或范围内的一个字符，你可以使用方括号。例如，file-[ab].csv 匹配 file-a.csv 和 file-b.csv。模式 file-[0-9].csv 匹配 file-0.csv、file-1.csv、file-2.csv 直到 file-9.csv。

要读取英伟达公司2010年至2019年的股票数据，请使用以下模式：

```
pl.read_csv("data/stock/nvda/201[0-9].csv")
```

```
shape: (2_516, 8)

| symbol | date | open | ... | close |
| --- | --- | --- | --- | --- |
| str | str | f64 | | f64 |
| NVDA | 2010-01-04 | 4.6275 | ... | 4.6225 |
| NVDA | 2010-01-05 | 4.605 | ... | 4.69 |
| NVDA | 2010-01-06 | 4.6875 | ... | 4.72 |
| NVDA | 2010-01-07 | 4.695 | ... | 4.6275 |
| NVDA | 2010-01-08 | 4.59 | ... | 4.6375 |
| ... | ... | ... | ... | ... |
| NVDA | 2019-12-24 | 59.549999 | ... | 59.654999 |
| NVDA | 2019-12-26 | 59.689999 | ... | 59.797502 |
| NVDA | 2019-12-27 | 59.950001 | ... | 59.217499 |
| NVDA | 2019-12-30 | 58.997501 | ... | 58.080002 |
| NVDA | 2019-12-31 | 57.724998 | ... | 58.82500 |
```

要读取 *data/stock* 目录中的所有CSV文件，请使用两个星号，因为它们位于不同的子目录中：

```
all_stocks = pl.read_csv("data/stock/*/*.csv")
all_stocks
```

```
shape: (18_476, 8)

| symbol | date | open | ... | close |
| --- | --- | --- | --- | --- |
| str | str | f64 | ... | f64 |
| ASML | 1999-01-04 | 11.765625 | ... | 12.14062 |
| ASML | 1999-01-05 | 11.859375 | ... | 13.96875 |
| ASML | 1999-01-06 | 14.25 | ... | 16.875 |
| ASML | 1999-01-07 | 14.742188 | ... | 16.85156 |
| ASML | 1999-01-08 | 16.078125 | ... | 15.79687 |
| ... | ... | ... | ... | ... |
| TSM | 2023-06-26 | 102.019997 | ... | 100.1100 |
| TSM | 2023-06-27 | 101.150002 | ... | 102.0800 |
| TSM | 2023-06-28 | 100.5 | ... | 100.9199 |
| TSM | 2023-06-29 | 101.339996 | ... | 100.6399 |
| TSM | 2023-06-30 | 101.400002 | ... | 100.9199 |
```

如果你无法通过通配符模式表达你想读取的文件，那么你可以使用手动方法：

- 1. 构建要读取的文件名列表。
- 2. 使用适当的 Polars 函数（例如 `pl.read_csv()`）读取这些文件。
- 3. 使用 `pl.concat()` 函数合并 Polars DataFrame。

这是一个读取所有闰年阿斯麦股票数据的示例：

```
import calendar

filenames = [
    f"data/stock/asml/{year}.csv"
    for year in range(1999, 2024)
    if calendar.isleap(year)
]

filenames
```

```
['data/stock/asml/2000.csv',
 'data/stock/asml/2004.csv',
 'data/stock/asml/2008.csv',
 'data/stock/asml/2012.csv',
 'data/stock/asml/2016.csv',
 'data/stock/asml/2020.csv']
```

```
pl.concat(pl.read_csv(f) for f in filenames)
```

```
shape: (1_512, 8)

| symbol | date | open | ... | close |
| --- | --- | --- | --- | --- |
| str | str | f64 | | f64 |
| ASML | 2000-01-03 | 43.875 | ... | 43.64062 |
| ASML | 2000-01-04 | 41.953125 | ... | 40.73437 |
| ASML | 2000-01-05 | 39.28125 | ... | 39.60937 |
| ASML | 2000-01-06 | 36.75 | ... | 37.17187 |
| ASML | 2000-01-07 | 36.867188 | ... | 38.01562 |
| ... | ... | ... | ... | ... |
| ASML | 2020-12-24 | 478.950012 | ... | 483.0899 |
| ASML | 2020-12-28 | 487.140015 | ... | 480.2399 |
| ASML | 2020-12-29 | 489.450012 | ... | 484.0100 |
| ASML | 2020-12-30 | 488.130005 | ... | 489.9100 |
| ASML | 2020-12-31 | 490.0 | ... | 487.7200 |
```

### 读取 Parquet 文件

Parquet 格式是一种列式存储文件格式，针对在 Apache Spark、Apache Hive 以及 Polars 等大数据处理框架中的使用进行了优化。它提供了高效的压缩和编码方案，提高了性能并减少了存储空间。

与 CSV 和 Excel 等基于行的格式相比，Parquet 在读取和写入大型数据集时效率更高，尤其是在查询特定列时。此外，Parquet 支持复杂的嵌套数据结构，而 CSV 和 Excel 通常是扁平的，这使得 Parquet 成为处理复杂数据集的更通用选择。

Parquet 文件还包含数据的模式，从而避免了我们在读取 CSV 文件时看到的那类错误。

这是一个使用纽约市黄色出租车行程数据的示例：

```
trips = pl.read_parquet("data/taxi/yellow_tripdata")
trips
```

### 读取 JSON 和 NDJSON

本节我们将讨论如何读取 JavaScript 对象表示法（JSON）及其近亲——换行符分隔的 JSON（NDJSON）。

#### JSON

JSON 是一种易于人类读写、也易于机器解析和生成的文本格式。与 CSV 和 Excel 不同，JSON 可以包含嵌套的数据结构。这种灵活性使其成为 API、NoSQL 数据库和配置文件的热门选择。

让我们使用命令行工具 `cat` 查看 *data/pokedex.json* 的原始内容：

```
$ cat data/pokedex.json
```

```
{
    "pokemon": [{
        "id": 1,
        "num": "001",
        "name": "Bulbasaur",
        "img": "http://www.serebii.net/pokemongo/poke...",
        "type": [
            "Grass",
            "Poison"
        ],
        "height": "0.71 m",
        "weight": "6.9 kg",
        "candy": "Bulbasaur Candy",
        "candy_count": 25,
        "egg": "2 km",
        "spawn_chance": 0.69,
        "avg_spawns": 69,
        "spawn_time": "20:00",
        "multipliers": [1.58],
        "weaknesses": [
            "Fire",
            "Ice",
            "Flying",
            "Psychic"
        ],
        "next_evolution": [{
            "num": "002",
            "name": "Ivysaur"
        }, {
            "num": "003",
            "name": "Venusaur"
        }]
    }, {
    ... 还有 4053 行
```

这个 JSON 文件以一个花括号开始和结束，意味着整个文件是一个 JSON 对象。正是这些花括号使得 JSON 能够高度嵌套。

该对象有一个键 `pokemon`，其值是一个对象列表。前 33 行也显示了第一个宝可梦对象，即 `Bulbasaur`。这个对象本身又包含一些键，这些键的值是其他对象。同样，这种灵活性有很多优点，但正如我们接下来将看到的，在使用 Polars 读取它时也会带来一些挑战。

那么，让我们看看将这个 JSON 文件读入 Polars DataFrame 时会发生什么：

```
pokedex = pl.read_json("data/pokedex.json")
pokedex
```

```
shape: (1, 1)
| pokemon
| ---
| list[struct[17]]
| [{1,"001","Bulbasaur","http://www.serebii.net/p...","Grass", "Poison"],"0.71 m","6.9 kg","Bulbasaur (Grass/Poison)"}]
```

注意到所有内容都被读取为一个单一的值了吗？这是因为 JSON 对象只有一个名为 `pokemon` 的键，其值是一个对象列表。Polars 不会对如何将嵌套结构展平为矩形形状做任何假设。

幸运的是，Polars 提供了两种手动展平数据的方法：`df.explode()` 用于将列表中的每个元素转换为新行，`df.unnest()` 用于将对象的每个键转换为新列。现在，让我们将宝可梦图鉴数据展平到一定程度：

```
(
    pokedex.explode("pokemon")
    .unnest("pokemon")
    .select("id", "name", "type", "height", "weight")
)
```

```
shape: (151, 5)
| id   | name       | type              | height | weight |
| ---  | ---        | ---               | ---    | ---    |
| i64  | str        | list[str]         | str    | str    |
| 1    | Bulbasaur  | ["Grass", "Poison"] | 0.71   | 6.9    |
| 2    | Ivysaur    | ["Grass", "Poison"] | 0.99   | 13.0   |
| 3    | Venusaur   | ["Grass", "Poison"] | 2.01   | 100.0  |
| 4    | Charmander | ["Fire"]          | 0.61   | 8.5    |
| 5    | Charmeleon | ["Fire"]          | 1.09   | 19.0   |
| ...  | ...        | ...               | ...    | ...    |
| 147  | Dratini    | ["Dragon"]        | 1.80   | 3.3    |
| 148  | Dragonair  | ["Dragon"]        | 3.99   | 16.5   |
| 149  | Dragonite  | ["Dragon", "Flying"] | 2.21   | 210.0  |
| 150  | Mewtwo     | ["Psychic"]       | 2.01   | 122.0  |
| 151  | Mew        | ["Psychic"]       | 0.41   | 4.0    |
```

表 4-4 列出了一些用于读取 JSON 和 NDJSON 的常用参数，我们接下来将介绍它们。

##### 表 4-4. 函数 `pl.read_json()` 和 `pl.read_ndjson()` 的常用参数

| 参数 | 描述 |
| :--- | :--- |
| `source` | 文件路径或类文件对象。 |
| `schema` | DataFrame 的模式可以通过多种方式声明：(1) 作为 `{name: type}` 对的字典；如果类型为 None，则会自动推断。(2) 作为列名列表；在这种情况下，类型会自动推断。(3) 作为 `(name, type)` 对的列表；这等同于字典形式。 |
| `schema_overrides` | 支持对一个或多个列进行类型指定或覆盖；请注意，从 schema 参数推断出的任何类型都将被覆盖。底层数据，此处给出的名称将覆盖它们。 |

#### NDJSON

NDJSON 是一种方便的格式，用于存储或流式传输结构化数据，以便一次处理一条记录。它本质上是一个 JSON 对象的集合，由换行符分隔。

NDJSON 数据集中的每一行都是一个有效的 JSON 对象，但整个文件不是一个有效的 JSON 数组，因为换行符不是 JSON 语法的一部分。这种格式很有用，因为它允许你轻松地向数据集添加数据，并且可以逐行高效地读取数据，这在流式处理场景或处理无法一次性全部加载到内存中的大型数据集时特别有用。NDJSON 被用于从日志文件到 RESTful API 的各种场景。

我们通过监听 Wikimedia API 的流并稍加清理，准备了 *data/wikimedia.ndjson* 文件。以下是该文件的前 5 行：

```
$ cat data/wikimedia.ndjson
```

```
{"$schema":"/mediawiki/recentchange/1.0.0","meta"
{"$schema":"/mediawiki/recentchange/1.0.0","meta"
{"$schema":"/mediawiki/recentchange/1.0.0","meta"
{"$schema":"/mediawiki/recentchange/1.0.0","meta"
{"$schema":"/mediawiki/recentchange/1.0.0","meta"
... 还有 95 行
```

同样，每一行都是一个单独的 JSON 对象。让我们仔细看看第一个：

```
from json import loads
from pprint import pprint

with open("data/wikimedia.ndjson") as f:
    pprint(loads(f.readline()))
```

```
{'$schema': '/mediawiki/recentchange/1.0.0',
 'bot': False,
 'comment': '/* League champions, runners-up and',
 'id': 1659529639,
 'length': {'new': 91166, 'old': 91108},
 'meta': {'domain': 'en.wikipedia.org',
          'dt': '2023-07-29T07:51:39Z',
          'id': '0416300b-980c-45bb-b0a2-c9d7a9e',
          'offset': 4820784717,
          'partition': 0,
          'request_id': 'ea0541fb-4e72-4fc3-82f0-',
          'stream': 'mediawiki.recentchange',
          'topic': 'eqiad.mediawiki.recentchange',
          'uri': 'https://en.wikipedia.org/wiki/'},
 'minor': False,
 'namespace': 0,
 'notify_url': 'https://en.wikipedia.org/w/index',
 'parsedcomment': '<span dir="auto"><span class="',
                  'href="/wiki/EFL_Championship#',
                  'title="EFL Championship">\u2(',
                  'runners-up and play-off final:',
 'revision': {'new': 1167689309, 'old': 11668242',
 'server_name': 'en.wikipedia.org',
 'server_script_path': '/w',
 'server_url': 'https://en.wikipedia.org',
```

'timestamp': 1690617099,
'title': 'EFL Championship',
'title_url': 'https://en.wikipedia.org/wiki/EFL_',
'type': 'edit',
'user': '87.12.215.232',
'wiki': 'enwiki'}

请注意，这个 JSON 对象是轻微嵌套的。三个键，即 `length`、`meta` 和 `revision`，包含多个键值对。让我们看看 Polars 如何使用 `pl.read_ndjson()` 函数加载这些数据：

```
wikimedia = pl.read_ndjson("data/wikimedia.ndjson")
wikimedia
```

```
shape: (100, 20)
| $schema          | meta             | ... |
| ---              | ---              | --- |
| str              | struct[9]        | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
| /mediawiki/recentc... | {"https://en.wikip... | ... |
```

就像处理 Pokedex 数据一样，我们可以使用 `unnest()` 函数将列展开，把键转换为新的列。

```
(
    wikimedia.rename({"id": "edit_id"})
    .unnest("meta")
    .select("timestamp", "title", "user", "comment")
)
```

shape: (100, 4)

| timestamp | title | user |
| --- | --- | --- |
| i64 | str | str |
| --- | --- | --- |
| 1690617099 | EFL Championship | 87.12.215.232 |
| 1690617102 | Lim Sang-choon | Preferwiki |
| 1690617104 | Higher | Ss112 |
| 1690617104 | International Pok... | Piotrus |
| 1690617105 | Abdul Hamid Khan ... | InternetArch: |
| ... | ... | ... |
| 1690617238 | Havering Resident... | MRSC |
| 1690617235 | Olha Kharlan | 2603:7000:210 |
| 1690617238 | Mukim Kota Batu | Pangalau |
| 1690617239 | User:IDK1213safas... | 94.101.29.27 |
| 1690617234 | List of bus route... | Pedroperezhur |

请注意，我们需要将 `id` 列重命名为 `edit_id`，否则 `df.unnest()` 会因列名重复而失败。

### 其他文件格式

Polars 还支持 Arrow IPC（Feather 版本 2）、Apache Avro、Delta Lake 表和 PyArrow 数据集等格式。对于这些格式，请分别使用 `pl.read_ipc()`、`pl.read_avro()`、`pl.read_delta` 和 `pl.scan_pyarrow_dataset()` 函数。

如果你有一个 Polars 不支持的文件，那么 Pandas 或许能帮上忙。Pandas 已经存在超过 13 年，因此它支持更多格式也就不足为奇了。你可以使用 `pl.from_pandas()` 将 Pandas DataFrame 转换为 Polars DataFrame。以下是从 HTML 页面读取表格的示例：

```
import pandas as pd

url = "https://en.wikipedia.org/wiki/List_of_Lat"
pl.from_pandas(pd.read_html(url)[0])
```

```
shape: (62, 4)

| abbreviation | Latin | translation |
| --- | --- | --- |
| str | str | str |
| A.D. | anno Domini | "in the year" |
| A.I. | ad interim | "temporarily" |
| a.m. | ante meridiem | "before mid" |
| ca./c. | circa | "around", "a" |
| Cap. | capitulus | "chapter" |
| ... | ... | ... |
| S.O.S. | si opus sit | "if there is" |
| sic | sic erat scriptum | "thus it was" |
| stat. | statim | "immediately" |
| viz. | videlicet | "namely", "t" |
| vs. v. | versus | "against" |
```

除了 HTML，Pandas（而非 Polars）还支持读取 Feather、定宽文本文件、HDF5、ORC、SAS、SPSS、Stata、XLS、XML、本地剪贴板以及各种电子表格格式。其中一些格式需要安装额外的包。例如，上面的 HTML 示例需要 `lxml` 包。更多信息请参阅 [Pandas 用户指南中的 IO 工具部分](https://pandas.pydata.org/docs/user_guide/io.html)。

### 查询数据库

Polars 提供了一种便捷的方式来与关系型数据库交互，使用 `pl.read_database()` 函数。此函数允许你直接执行 SQL 查询并将结果作为 DataFrame 检索。Polars 支持从多种关系型数据库检索数据，包括 Postgres、MsSQL、MySQL、Oracle、SQLite 和 BigQuery。

`pl.read_database()` 函数需要一个 SQL 查询和一个连接字符串。连接字符串允许你指定数据库的类型、位置，以及（如果需要）你的凭据。例如，连接到 Postgres 数据库的连接字符串遵循以下模式：

```
postgres://username:password@server:port/database
```

数据库通常运行在其他地方（或至少在单独的进程中），并且通常需要凭据。然而，SQLite 数据库只是一个单独的本地文件。因此，为了方便起见，我们将使用 SQLite 数据库来演示 Polars 如何查询数据库。对于其他类型的数据库，过程是相同的，只是你需要指定不同的连接字符串，并且可能使用不同的 SQL 方言。

我们使用 Sakila 数据库，这是一个最初由 MySQL 开发团队开发的示例数据库，后来由 Bradley Grant [移植到 SQLite](https://www.sqlitetutorial.net/sqlite-sample-database/)。以下查询选择了 10 个虚构的电影标题，以及每个电影的类别、评级和长度：

```
pl.read_database_uri(
    query="""
    SELECT
        f.film_id,
        f.title,
        c.name AS category,
        f.rating,
        f.length / 60.0 AS length
    FROM
        film AS f,
        film_category AS fc,
        category AS c
    WHERE
        fc.film_id = f.film_id
        AND fc.category_id = c.category_id
    LIMIT 10
    """,
    uri="sqlite:::data/sakila.db",
)
```

```
shape: (10, 5)

| film_id | title | category | rat |
| --- | --- | --- | --- |
| i64 | str | str | str |
| 1 | ACADEMY DINOSAUR | Documentary | PG |
| 2 | ACE GOLDFINGER | Horror | G |
| 3 | ADAPTATION HOLES | Documentary | NC- |
| 4 | AFFAIR PREJUDICE | Horror | G |
| 5 | AFRICAN EGG | Family | G |
| 6 | AGENT TRUMAN | Foreign | PG |
| 7 | AIRPLANE SIERRA | Comedy | PG- |
| 8 | AIRPORT POLLOCK | Horror | R |
| 9 | ALABAMA DEVIL | Horror | PG- |
| 10 | ALADDIN CALENDAR | Sports | NC- |
```

如果 SQL 不是你的强项，但你仍然需要从数据库读取数据，你可以使用一个或多个 `SELECT * FROM table` 查询来选择所有内容，然后在 Polars 中继续处理。以下三个 SQL 查询和 Polars 代码产生的结果与上面的单个 SQL 查询相同：

```
db = "sqlite:::data/sakila.db"
films = pl.read_database_uri("SELECT * FROM film")
film_categories = pl.read_database_uri("SELECT *")
categories = pl.read_database_uri("SELECT * FROM")

(
    films.join(film_categories, on="film_id", su
        .join(categories, on="category_id", suffix="_"
        .select(
            "film_id",
            "title",
            pl.col("name").alias("category"),
            "rating",
            pl.col("length") / 60,
        )
        .limit(10)
)
```

```
shape: (10, 5)
| film_id | title          | category | rat:
| ---     | ---            | ---      | ---
| i64     | str            | str      | str
| 1 | ACADEMY DINOSAUR | Documentary | PG |
| 2 | ACE GOLDFINGER | Horror | G |
| 3 | ADAPTATION HOLES | Documentary | NC-17 |
| 4 | AFFAIR PREJUDICE | Horror | G |
| 5 | AFRICAN EGG | Family | G |
| 6 | AGENT TRUMAN | Foreign | PG |
| 7 | AIRPLANE SIERRA | Comedy | PG-13 |
| 8 | AIRPORT POLLOCK | Horror | R |
| 9 | ALABAMA DEVIL | Horror | PG-13 |
| 10 | ALADDIN CALENDAR | Sports | NC-17 |
```

当你采用这种方法时，请考虑将传输多少数据。为了获得更好的性能，通常最好让数据库尽可能多地完成工作，只选择你需要的列。

### 写入数据

Python Polars 在将数据写入文件时提供了多种方法。了解每种格式的细微差别有助于你根据特定的数据需求做出明智的决定。

#### CSV 格式

写入数据时，最常用的选择之一是 CSV 格式。CSV 因其通用性以及与大量软件和工具的兼容性而脱颖而出。要将 DataFrame 保存为此格式，可以使用 `df.write_csv()` 方法：

```
all_stocks.write_csv("data/all_stocks.csv")
```

表 4-5 列出了一些写入 CSV 文件时常用的参数。

表 4-5. `df.write_csv()` 方法的常用参数

| 参数 | 描述 |
| :--- | :--- |
| `file` | 写入 DataFrame 的文件路径。如果设置为 `None`（默认值），则输出将作为字符串返回。 |
| `has_header` | 是否包含表头（默认：`True`）。 |
| `separator` | 用于分隔 CSV 字段的字符（默认：`,`）。 |
| `quote` | 用于引用值的字符（默认：`"`）。 |
| `null_value` | 表示缺失值的字符串（默认：空字符串）。 |

由于 CSV 是基于文本的格式，因此人类易于阅读。然而，正如我们所见，它确实存在一些与编码、缺失数据和模式推断相关的挑战。

#### Excel 格式

如果您希望以许多业务用户熟悉的格式写入数据，Excel 格式是一个最佳选择。`df.write_excel("filename.xlsx")` 方法可以实现这一点：

```
all_stocks.write_excel("data/all_stocks.xlsx")
```

表 4-6 列出了一些写入 Excel 文件时常用的参数。

表 4-6. `df.write_excel()` 方法的常用参数

| 参数 | 描述 |
| :--- | :--- |
| `worksheet` | 目标工作表的名称（默认：`Sheet1`）。 |
| `position` | Excel 表示法中的表格位置（例如：“A1”） |

Excel 的主要优势在于其支持多工作表工作簿，并且能够直接将样式和公式融入数据中。然而，它是一种二进制格式，这意味着直接的人类可读性会受到影响。此外，对于非常大的数据集，它并不是最佳选择，因为性能可能成为问题。

#### Parquet 格式

如果您的 DataFrame 很大，并且需要高效的读写机制，Parquet 格式是理想的选择。使用 `df.write_parquet("filename.parquet")` 方法，您可以将数据保存为这种列式存储格式：

```
all_stocks.write_parquet("data/all_stocks.parquet")
```

表 4-7 列出了一些写入 Parquet 文件时常用的参数。

表 4-7. `df.write_parquet()` 方法的常用参数

| 参数 | 描述 |
| :--- | :--- |
| `file` | DataFrame 应写入的文件路径。 |
| `compression` | 选择 `zstd` 以获得良好的压缩性能。选择 `lz4` 以实现快速压缩和解压缩。选择 `snappy` 以在处理较旧的 Parquet 读取器时提供更好的向后兼容性保证。 |
| `compression_level` | 使用的压缩级别。压缩率越高，磁盘上的文件越小。 |

Parquet 旨在提高效率；它压缩数据以实现最佳存储，并支持复杂的嵌套数据结构。此外，它保留了模式信息，允许一致的数据检索。然而，Parquet 不像 CSV 或 Excel 那样被普遍认可，因此您可能需要特定的工具或库来读取数据。

### 其他注意事项

Polars 还支持写入其他格式，如 Avro 和 JSON。在确定合适的格式时，必须权衡数据预期用途、与其他软件的兼容性、数据集大小以及所需数据结构的复杂性等因素。

### 结论

在本章中，我们探讨了 Polars 读写数据的能力。我们详细介绍了如何与各种文件格式（从 CSV 和 Excel 到 Parquet）进行高效交互。结合通配符技术，使您能够有效处理多个文件。我们讨论了正确读取缺失值的细微差别以及管理不同字符编码的复杂性。掌握了这些功能，您应该能够轻松地将后续的主题和代码示例应用于您自己的数据。

我们说“理想情况下”，是因为这样就能清楚地表明您没有指定正确的编码。

# 第 5 章. 开始使用表达式

致早期发布读者的说明

通过早期发布电子书，您可以在书籍的最早阶段获取内容——即作者在写作过程中的原始未编辑内容——因此您可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 8 章。请注意，GitHub 仓库稍后将开放。

如果您对如何改进本书的内容和/或示例有意见，或者您在本章中发现缺失的内容，请通过 [sgrey@oreilly.com](mailto:sgrey@oreilly.com) 联系编辑。

本章的目标是介绍表达式，正是表达式使得 Polars API 如此强大和优雅。本章构成了第二部分剩余章节的基础，我们将更详细地介绍特定表达式及其使用方法。

## POLARS 表达式与正则表达式

Polars 表达式不应与正则表达式混淆。*正则表达式*，或 *regex*，是用于匹配文本的字符序列。例如，正则表达式 `[Pp](ol|and)ar?s` 同时匹配 `pandas` 和 `Polars`，但不匹配 `panda` 或 `polaris`。一些 Polars 方法确实接受正则表达式，例如用于选择列的 `pl.col()` 和用于替换值的 `Expr.str.replace()`。Grant Skinner 的交互式网站 [RegExr](https://regexr.com/) 和 Michael FitzGerald 的书籍 *Introducing Regular Expressions* 是学习更多关于正则表达式知识的有用资源。

在 Polars 中，*表达式*是可重用的构建块，使您能够执行许多数据整理任务，包括选择现有列、创建新列、根据条件过滤行以及计算聚合。简而言之，它们无处不在。

表达式功能如此丰富，我们将其分为三章，如图 5-1 所示。在第 13 章中，我们介绍了通过所谓的命名空间（在下一节中解释）可访问的各种方法。

![](img/6f4cb062d269016fd43a971713922181_155_0.png)

图 5-1. 众多的表达式方法被组织成三章

在本章中，您将学习：

- 什么是表达式
- 表达式可以在哪里使用
- 如何从现有列创建表达式
- 如何从字面值创建表达式
- 如何从范围创建表达式
- 如何重命名表达式
- 为什么表达式是使用 Polars 的推荐方式

之后，在第 6 章和第 7 章中，您将分别学习如何扩展表达式以及如何组合它们。

## 方法和命名空间

代表 Polars 表达式的 `pl.Expr` 类在撰写本文时拥有大约 350 个方法（！）。超过一百个表达式方法可以通过*命名空间*访问：每个命名空间都处理特定数据类型的方法组。

例如，`Expr.str` 命名空间包含处理字符串的方法，`Expr.dt` 命名空间包含处理时间值的方法，`Expr.cat` 命名空间包含处理分类数据的方法。这些类型及其相关方法将在第 10 章中介绍。在本章中，我们将重点介绍表达式的基础知识和更通用的方法。

## 表达式示例

表达式在应用时才真正发挥作用。这听起来可能显而易见，但表达式本身并不做任何事情。它们是惰性的，就像 LazyFrames 一样。在实践中，表达式通过作为参数传递给某些 DataFrame 或 LazyFrame 方法来应用。

在深入探讨表达式的细节之前，我们将通过一些示例来演示表达式：

- 使用 `df.select()` 方法选择列
- 使用 `df.with_columns()` 方法创建新列
- 使用 `df.filter()` 方法过滤行
- 使用 `df.group_by()` 方法进行聚合
- 使用 `df.sort()` 方法对行进行排序

当您浏览这些示例时，请记住最重要的不是方法，而是表达式。每个方法将在其各自的章节中更详细地介绍。

我们将使用以下关于来自世界各地的 10 种美味水果¹ 的 DataFrame：

import polars as pl

fruit = pl.read_csv("data/fruit.csv")
fruit

shape: (10, 5)

| name | weight | color | is_round | origin |
| --- | --- | --- | --- | --- |
| str | i64 | str | bool | str |
| Avocado | 200 | green | false | South America |
| Banana | 120 | yellow | false | Asia |
| Blueberry | 1 | blue | false | North America |
| Cantaloupe | 2500 | orange | true | Africa |
| Cranberry | 2 | red | false | North America |
| Elderberry | 1 | black | false | Europe |
| Orange | 130 | orange | true | Asia |
| Papaya | 1000 | orange | false | South America |
| Peach | 150 | orange | true | Asia |
| Watermelon | 5000 | green | true | Africa |

我们下面演示的方法同样适用于 LazyFrame，但由于我们只处理 10 行数据，使用 DataFrame 就足够了。而且，由于我们不需要通过 `lf.collect()` 方法来物化结果，这使得示例更加简洁。

### 使用表达式选择列

你可以使用 `df.select()` 方法从 DataFrame 中选择一个或多个现有列。表达式中未提及的任何列都会从输出中移除。以下代码片段选择了水果的名称、产地和重量（以千克为单位）：

```
fruit.select(
    pl.col("name"), ❶
    pl.col("^.*or.*$"), ❷
    pl.col("weight") / 1000, ❸
    "is_round" ❹
)
```

```
shape: (10, 5)

| name       | color  | origin       | weight |
| ---        | ---    | ---          | ---    |
| str        | str    | str          | f64    |
|------------|--------|--------------|--------|
| Avocado    | green  | South America| 0.2    |
| Banana     | yellow | Asia         | 0.12   |
| Blueberry  | blue   | North America| 0.001  |
| Cantaloupe | orange | Africa       | 2.5    |
| Cranberry  | red    | North America| 0.002  |
| Elderberry | black  | Europe       | 0.001  |
| Orange     | orange | Asia         | 0.13   |
| Papaya     | orange | South America| 1.0    |
| Peach      | orange | Asia         | 0.15   |
| Watermelon | green  | Africa       | 5.0    |
```

1.  函数 `pl.col()` 是启动表达式最常用的方式。其参数是一个引用现有列的字符串——在本例中是 `name`。
2.  `pl.col()` 也接受正则表达式作为参数。这个正则表达式匹配了 `color` 和 `origin` 两列，因为它们的名称都包含字符串“or”。
3.  你可以使用已经熟悉的运算符对表达式执行算术运算（加、减、乘、除）。（我们将在[第 7 章](https://example.com)进一步讨论算术运算。）注意 Polars 如何自动将 `weight` 列从整数（`i64`）转换为浮点数（`f64`），以允许小数重量。
4.  `df.select()` 方法也接受字符串来引用现有列。这可能更方便，因为你需要输入的字符更少。然而，由于字符串不是表达式，你无法对其应用任何算术或其他操作。

### 使用表达式创建新列

通过 `df.with_columns()` 方法，你可以基于现有列或从头开始创建一个或多个新列。在这个例子中，我们向 `fruit` DataFrame 添加了两列：一列指示水果是否是水果（这显然总是 `True`），另一列根据名称指示水果是否是浆果：

```
fruit.with_columns(
    pl.lit(True).alias("is_fruit"),
    pl.col("name").str.ends_with("berry").alias("is_berry")
)
```

```
shape: (10, 7)

| name       | weight | color  | is_round | origin   | is_fruit | is_berry |
| ---        | ---    | ---    | ---      | ---      | ---      | ---      |
| str        | i64    | str    | bool     | str      | bool     | bool     |
| Avocado    | 200    | green  | false    | South Am | true     | false    |
| Banana     | 120    | yellow | false    | Asia     | true     | false    |
| Blueberry  | 1      | blue   | false    | North Am | true     | true     |
| Cantaloupe | 2500   | orange | true     | Africa   | true     | false    |
| Cranberry  | 2      | red    | false    | North Am | true     | true     |
| Elderberry | 1      | black  | false    | Europe   | true     | true     |
| Orange     | 130    | orange | true     | Asia     | true     | false    |
| Papaya     | 1000   | orange | false    | South Am | true     | false    |
| Peach      | 150    | orange | true     | Asia     | true     | false    |
| Watermelon | 5000   | green  | true     | Africa   | true     | false    |
```

1.  使用函数 `pl.lit()`，你可以基于一个字面值（如 `True`）启动一个表达式。`Expr.alias()` 方法允许你为新列命名以及重命名现有列。
2.  `Expr.str.ends_with()` 方法是 `str` 命名空间中众多字符串方法之一。如前所述，这些将在[第 8 章](Chapter 8)中介绍。

### 使用表达式筛选行

要基于表达式筛选行，请使用 `df.filter()` 方法。只有表达式求值为 `True` 的行才会被保留。此示例仅保留圆形*且*重量超过 1000 克的水果：

```
fruit.filter(
    pl.col("is_round") & ❶
    (pl.col("weight") > 1000)
)
```

```
shape: (2, 5)

| name | weight | color | is_round | origin |
| --- | --- | --- | --- | --- |
| str | i64 | str | bool | str |
| Cantaloupe | 2500 | orange | true | Africa |
| Watermelon | 5000 | green | true | Africa |
```

❶ 这里我们使用逻辑与（ & ）运算符组合了两个表达式。当且仅当两个表达式都为 `True` 时，输出才为 `True`。（我们在[第 7 章](https://example.com/chapter7)讨论逻辑运算符。）

❷ 现有列可以使用比较运算符（如大于（ > ）运算符）转换为布尔列。

### 使用表达式进行聚合

*聚合*通常涉及创建行分组，然后将每个组汇总为一行。此示例根据 `origin` 列的最后一部分创建分组，然后计算每组的水果数量及其平均重量。请注意，它在两个不同的地方使用了表达式：在确定分组时，以及在汇总分组时：

```
fruit.group_by(
    pl.col("origin").str.split(" ").list.last()
).agg(
    pl.count(), ②
    pl.col("weight").mean().alias("average_weight")
)
```

```
shape: (4, 3)

| origin | count | average_weight |
| --- | --- | --- |
| str | u32 | f64 |
| America | 4 | 300.75 |
| Europe | 1 | 1.0 |
| Asia | 3 | 133.333333 |
| Africa | 2 | 3750.0 |
```

① 此表达式（`origin` 列的最后一部分）的每个唯一值都会产生一个分组。

② 函数 `pl.count()` 创建的表达式返回组中的行数。

③ `Expr.mean()` 方法是众多汇总数据的方法之一——将多个值转换为一个值。

> 提示
我们不想过于超前，但我们非常兴奋地告诉您，多个表达式是并行执行的——聚合和选择示例都是如此。这是 Polars 如此之快的原因之一。

### 使用表达式对行排序

要基于一个或多个列重新排列 DataFrame，请使用 `df.sort()` 方法。这个（可以说是人为设计的）示例根据水果名称的长度对水果进行排序：

```
fruit.sort(
    pl.col("name").str.len_bytes(),  ❶
    descending=True  ❷
)
```

```
shape: (10, 5)

| name | weight | color | is_round | origin |
| --- | --- | --- | --- | --- |
| str | i64 | str | bool | str |
| Cantaloupe | 2500 | orange | true | Africa |
| Elderberry | 1 | black | false | Europe |
| Watermelon | 5000 | green | true | Africa |
| Blueberry | 1 | blue | false | North America |
| Cranberry | 2 | red | false | North America |
| Avocado | 200 | green | false | South America |
| Banana | 120 | yellow | false | Asia |
| Orange | 130 | orange | true | Asia |
| Papaya | 1000 | orange | false | South America |
| Peach | 150 | orange | true | Asia |
```

1.  你可以基于一个实际上并不存在于 `fruits` DataFrame 中的表达式进行排序。（虽然名称存在，但它们的*长度*不存在。）如果你只想将其用于排序，则无需显式添加新列。

2.  对于升序（默认），请移除此参数或将其设置为 `False`。

## 表达式究竟是什么？

既然你已经看到了一些表达式的具体示例及其应用方式，现在是时候定义表达式究竟是什么了。

> **表达式定义**

表达式是一个操作树，用于描述如何构造一个或多个 Series。

让我们将这个定义分解为五个部分：

*Series*

回顾[第2章](#)，Series 是一个具有相同数据类型（例如 `pl.Float64` 表示64位浮点数，或 `pl.String` 表示字符串）的值数组。你可以将 Series 视为 DataFrame 中的一列，但请记住，Series 可以独立存在，因此*并非总是* DataFrame 的一部分。

*操作树*

表达式可以由以下部分组成：单个操作、线性序列中的多个操作，以及组织成树状结构的多个操作。

图 5-2 展示了三个示例表达式。如果执行这些表达式，它们将分别生成值为 7、12 和 6 的三列。请注意，图 5-2 中的第三个图确实是树状的。

![](img/6f4cb062d269016fd43a971713922181_168_0.png)

一般来说，所有表达式都是树状的，但它们不一定有分支或父节点。

### 描述

表达式仅仅是一个描述；它本身不构造任何 Series，也没有执行自己的方法。表达式只有在作为参数传递给函数（如 `pl.select()`）和方法（如 `df.group_by()`）时才会被执行。然后，一个或多个 Series 被构造出来。

如果你把表达式想象成一个食谱，那么操作就是步骤，而函数和方法就是厨师。

### 构造

你并不总是能看到正在构造的 Series。构造的 Series 是否成为（或成为） DataFrame 的一部分，取决于执行表达式的函数或方法。一个反例是 `pl.filter()` 函数。构造的 Series 仅用于确定 DataFrame 的哪些行应被保留；它不会成为新列。*构造*这个词也应该谨慎理解：如果表达式仅由一个引用 DataFrame 中现有列的单个操作组成，那么实际上并没有构造任何 Series。

### 一个或多个

单个表达式可以描述多个 Series 的构造。例如，函数 `pl.all()` 引用 DataFrame 中的所有 Series。表达式 `pl.all().mul(10).name.suffix("_times_10")` 将所有现有 Series 的值乘以 10，并在它们的名称后添加“_times_10”：

```
(
    pl.DataFrame({"a": [1, 2, 3], "b": [0.4, 0.5, 0.6]})
    .with_columns(pl.all().mul(10).name.suffix("_times_10"))
)
```

```
shape: (3, 4)

| a    | b    | a_times_10 | b_times_10 |
| ---  | ---  | ---        | ---        |
| i64  | f64  | i64        | f64        |
| 1    | 0.4  | 10         | 4.0        |
| 2    | 0.5  | 20         | 5.0        |
| 3    | 0.6  | 30         | 6.0        |
```

通过方法 `Expr.meta.has_multiple_outputs()`，你可以检查一个表达式是否描述了多个 Series 的潜在构造：

```
pl.all().mul(10).name.suffix("_times_10").meta.has_multiple_outputs()
```

```
True
```

是否实际构造多个 Series 取决于它所应用的 DataFrame。如果 DataFrame 最初只有一个 Series，`pl.all()` 将只构造一个 Series。

### 表达式的属性

知道表达式的定义是一回事；理解它们在实践中如何工作是另一回事。以下是表达式几个值得一提的属性：

*惰性*

表达式是惰性的：它们本身什么都不做。也许惰性是它们最重要的属性，因为没有它，它们就不会拥有我们即将提到的其他五个属性。

*依赖于函数和数据*

表达式既依赖于执行它们的函数，也依赖于它们所应用的 DataFrame（或 LazyFrame）。函数决定了正在构造的 Series 会发生什么；DataFrame 决定了 Series 的类型和长度。

为了演示，让我们将相同的表达式（`is_orange`）传递给三个不同的函数（方法），并展示它们的输出：

```
is_orange = (pl.col("color") == "orange").alias("is_orange")
fruit.with_columns(is_orange)
```

shape: (10, 6)

| name | weight | color | is_round |
| --- | --- | --- | --- |
| str | i64 | str | bool |
| Avocado | 200 | green | false |
| Banana | 120 | yellow | false |
| Blueberry | 1 | blue | false |
| Cantaloupe | 2500 | orange | true |
| Cranberry | 2 | red | false |
| Elderberry | 1 | black | false |
| Orange | 130 | orange | true |
| Papaya | 1000 | orange | false |
| Peach | 150 | orange | true |
| Watermelon | 5000 | green | true |

```
fruit.filter(is_orange)
```

shape: (4, 5)

| name | weight | color | is_round |
| --- | --- | --- | --- |
| str | i64 | str | bool |
| Cantaloupe | 2500 | orange | true |
| Orange | 130 | orange | true |
| Papaya | 1000 | orange | false |
| Peach | 150 | orange | true |

```
fruit.group_by(is_orange).len()
```

shape: (2, 2)

| is_orange | len |
| --- | --- |
| bool | u32 |
| false | 6 |
| true | 4 |

关键要点是，你将使用相同的语法来完成不同的任务。这与表达式的下一个属性相关：可重用性。

### 可重用

表达式是 Python 对象。在前面的例子中，我们创建了表达式对象 `is_orange`，并通过将其传递给 `fruit` DataFrame 的不同方法来重用它。更进一步，没有什么能阻止我们在一个完全不同的 DataFrame 上使用相同的表达式：

```
flowers = pl.DataFrame({
    "name": ["Tiger lily", "Blue flag", "African violet"],
    "latin": ["Lilium columbianum", "Iris versicolor", "Saintpaulia ionantha"],
    "color": ["orange", "purple", "orange"]
})

flowers.filter(is_orange)
```

```
shape: (2, 3)

| name          | latin                    | color  |
| ---           | ---                      | ---    |
| str           | str                      | str    |
|---------------|--------------------------|--------|
| Tiger lily    | Lilium columbianum       | orange |
| African violet| Saintpaulia ionantha     | orange |
```

*高效*

因为表达式是惰性的，你可以在执行之前对它们进行优化。Polars 将通过分析表达式中的操作来最小化构造 Series 所需的计算次数。此外，当一个函数被赋予多个表达式时，它们会并行执行。

总而言之，表达式具有许多有利的属性。让我们继续创建表达式。

## 创建表达式

每个表达式都从第一个操作开始。一般来说，新的表达式是使用不依赖于另一个表达式的函数创建的。一旦你有了一个表达式，你可以继续用许多方法构建它，并使用内联运算符（在接下来的两章中讨论）将其与其他表达式组合。让我们看看创建表达式的各种方式，从现有列开始。

### 从现有列

创建表达式最常见的方式是引用 DataFrame 中的一个或多个现有列。毕竟，大多数时候你想转换你已有的数据。这可以通过函数 `pl.col()` 来完成，它接受列名、正则表达式和数据类型。这里有一些例子。

为了演示，我们使用 `df.select()` 方法执行表达式，并通过 `df.columns` 属性获取列名列表。你可以通过传递列名来引用特定列：

```
fruit.select(pl.col("color")).columns
```

```
['color']
```

如果 DataFrame 没有该特定名称的列，Polars 将抛出错误：

```
fruit.select(pl.col("is_smelly")).columns
```

```
ColumnNotFoundError: is_smelly
```

```
Error originated just after this operation:
DF ["name", "weight", "color", "is_round"]; PROJE
```

正则表达式对于引用名称具有共同模式的多个列特别有用。为此，正则表达式必须以脱字符（ ^ ）开头，并以美元符号（ $ ）结尾：

```
fruit.select(pl.col("^.*or.*$")).columns
```

```
['color', 'origin']
```

使用 `pl.col("*")` 或便捷的别名 `pl.all()`，你可以引用所有列：

```
fruit.select(pl.all()).columns
```

```
['name', 'weight', 'color', 'is_round', 'origin']
```

你可以引用所有具有特定数据类型（例如，`pl.String` 表示字符串）的列：

fruit.select(pl.col(pl.String)).columns

```
['name', 'color', 'origin']
```

你可以为 `pl.col()` 提供多个列名或数据类型：

```
fruit.select(pl.col(pl.Boolean, pl.Int64)).columns
```

```
['weight', 'is_round']
```

或者，如果更方便的话，你可以将它们作为列表传递：

```
fruit.select(pl.col(["name", "color"])).columns
```

```
['name', 'color']
```

但是，你不能混合使用列名和数据类型：

```
fruit.select(pl.col([pl.String, "is_round"])).columns
```

```
TypeError: argument 'dtypes': 'str' is not a Polars data type
```

### 引用数值数据类型

要引用所有包含数字的列，你可以使用常量 `pl.NUMERIC_DTYPES`，它包含了所有数值数据类型：

```
pl.NUMERIC_DTYPES
```

```
frozenset({Decimal,
           Float32,
           Float64,
           Int16,
           Int32,
           Int64,
           Int8,
           UInt16,
           UInt32,
           UInt64,
           UInt8})
```

你可以直接在 `pl.col()` 中使用这个常量：

```
(
    fruit
    .with_columns((pl.col("weight") / 1000).alias("weight_kg"))
    .select(pl.col(pl.NUMERIC_DTYPES))
)
```

```
.head()
)
```

```
shape: (5, 2)
| weight   | weight_kg |
| ---      | ---       |
| i64      | f64       |
|----------|-----------|
| 200      | 0.2       |
| 120      | 0.12      |
| 1        | 0.001     |
| 2500     | 2.5       |
| 2        | 0.002     |
```

### 从字面值创建

要基于其他 Python 值创建新的表达式，你可以使用函数 `pl.lit()`。*Lit* 是 "literal"（字面值）的缩写。接下来的几个示例使用 `pl.select()` 函数执行表达式，该函数从一个新的、空的 DataFrame 开始：

```
pl.select(pl.lit(42))
```

```
shape: (1, 1)

| literal |
| --- |
| i32 |
| 42 |
```

注意，列名就是字面值 `literal`。你可以使用 `Expr.alias()` 方法为这个列起一个更好的名字：

```
pl.select(pl.lit(42).alias("answer"))
```

```
shape: (1, 1)

| answer |
| --- |
| i32 |
| 42 |
```

当你使用 `pl.select()` 函数执行这些表达式时，构造的 Series 只有一个值。

然而，当你对一个非空的 DataFrame 执行相同的表达式时，Series 的长度将等于行数：

```
fruit.with_columns(pl.lit("Earth").alias("planet"))
```

```
shape: (10, 6)
+------------+--------+--------+----------+----------+
| name       | weight | color  | is_round | origin   |
| ---        | ---    | ---    | ---      | ---      |
| str        | i64    | str    | bool     | str      |
+============+========+========+==========+==========+
| Avocado    | 200    | green  | false    | South    |
| Banana     | 120    | yellow | false    | Asia     |
| Blueberry  | 1      | blue   | false    | North    |
| Cantaloupe | 2500   | orange | true     | Africa   |
| Cranberry  | 2      | red    | false    | North    |
| Elderberry | 1      | black  | false    | Europe   |
| Orange     | 130    | orange | true     | Asia     |
| Papaya     | 1000   | orange | false    | South    |
| Peach      | 150    | orange | true     | Asia     |
| Watermelon | 5000   | green  | true     | Africa   |
+------------+--------+--------+----------+----------+
```

如你所见，值 `Earth` 被重复，使得 Series `planet` 的长度等于 DataFrame 的行数。

只有当你向 `pl.lit()` 函数传递单个值时，值才会自动重复。当你传递多个值，但值的数量少于行数时，你会得到一个错误：

```
fruit.with_columns(pl.lit(pl.Series([False, True]))
```

```
ShapeError: unable to add a column of length 2 to
```

此外，值列表 `[False, True]` 首先使用 `pl.Series()` 构造函数转换为 Series。否则，Polars 将创建一个列表列，其中每一行都包含这两个值：

```
fruit.with_columns(pl.lit([False, True]).alias("
```

shape: (10, 6)

| name | weight | color | is_round | origin |
| --- | --- | --- | --- | --- |
| str | i64 | str | bool | str |
| Avocado | 200 | green | false | South |
| Banana | 120 | yellow | false | Asia |
| ... | ... | ... | ... | ... |
| Peach | 150 | orange | true | Asia |
| Watermelon | 5000 | green | true | Africa |

要显式地重复值固定次数，你可以使用函数 `pl.repeat()`。函数 `pl.zeros()` 和 `pl.ones()` 分别是 `pl.repeat(0.0)` 和 `pl.repeat(1.0)` 的别名：

```
pl.select(
    pl.repeat("Ello", 3).alias("hello"),
    pl.zeros(3),
    pl.ones(3)
)
```

```
shape: (3, 3)

| hello | zeros | ones |
| --- | --- | --- |
| str | f64 | f64 |
| Ello | 0.0 | 1.0 |
| Ello | 0.0 | 1.0 |
| Ello | 0.0 | 1.0 |
```

请记住，每个 Series 的长度必须相同；否则你会得到一个错误：

```
fruit.with_columns(pl.repeat("Earth", 9).alias("
```

```
ShapeError: unable to add a column of length 9 to
```

### 从范围创建

Polars 提供了一些便捷函数，用于创建整数、日期、时间和日期时间的范围。它们列在 [表 5-1](Table 5-1) 中。

表 5-1. 创建范围的函数

| 函数 | 描述 |
| :--- | :--- |
| `pl.arange(...)` | 整数范围（`pl.int_range(...)` 的别名） |
| `pl.date_range(...)` | 日期范围 |
| `pl.date_ranges(...)` | 每个元素都是一个日期范围 |
| `pl.datetime_range(...)` | 日期时间范围 |
| `pl.datetime_ranges(...)` | 每个元素都是一个日期时间范围 |
| `pl.int_range(...)` | 整数范围 |
| `pl.int_ranges(...)` | 每个元素都是一个整数范围 |
| `pl.time_range(...)` | 时间范围 |
| `pl.time_ranges(...)` | 每个元素都是一个时间范围 |

以下示例演示了函数 `pl.int_range()`、其别名 `pl.arange()` 和 `pl.int_ranges()`。它还包括了 `Expr.list.len()` 方法的简要介绍，该方法计算 int_range 列中每个列表的元素数量：

```
pl.select(
    pl.int_range(0, 5).alias("start"),
    pl.arange(0, 10, 2).pow(2).alias("end")
).with_columns(
    pl.int_ranges("start", "end").alias("int_range")
).with_columns(
    pl.col("int_range").list.len().alias("range_length")
)
```

```
shape: (5, 4)

| start | end  | int_range          | range_length |
| ---   | ---  | ---                | ---          |
| i64   | f64  | list[i64]          | u32          |
| 0     | 0.0  | []                 | 0            |
| 1     | 4.0  | [1, 2, 3]          | 3            |
| 2     | 16.0 | [2, 3, ... 15]     | 14           |
| 3     | 36.0 | [3, 4, ... 35]     | 33           |
| 4     | 64.0 | [4, 5, ... 63]     | 60           |
```

请注意，函数 `pl.int_ranges()` 生成一个 Series，其中每个元素都是一个整数列表。函数 `pl.date_ranges`、`pl.datetime_ranges` 和 `pl.time_ranges()` 的工作方式类似，但分别用于日期、日期时间和时间：

```
from datetime import date

pl.select(
    pl.date_range(date(1985, 10, 21), date(1985,
    pl.repeat(date(2021, 10, 21), 6).alias("end"
).with_columns(
    pl.datetime_ranges("start", "end", interval='
)
```

```
shape: (6, 3)
```

| start | end | range |
| --- | --- | --- |
| date | date | list[datetime[μs]] |
| 1985-10-21 | 2021-10-21 | [1985-10-21 00:00:00, |
| 1985-10-22 | 2021-10-21 | [1985-10-22 00:00:00, |
| 1985-10-23 | 2021-10-21 | [1985-10-23 00:00:00, |
| 1985-10-24 | 2021-10-21 | [1985-10-24 00:00:00, |
| 1985-10-25 | 2021-10-21 | [1985-10-25 00:00:00, |
| 1985-10-26 | 2021-10-21 | [1985-10-26 00:00:00 |

在 [第 8 章](Chapter 8) 中，我们将更详细地介绍处理时间数据（如日期和时间）。

### 其他创建表达式的函数

有许多函数可以创建表达式。遗憾的是，我们无法在本章中涵盖所有函数。但是，为了让你了解可能性，我们将简要提及几个函数、它们的功能以及我们将在哪里更详细地介绍它们。

首先，函数 `pl.count()` 顾名思义，用于计算行数。它最常在使用 `df.group_by()` 方法进行聚合时使用。这将在 [第 9 章](Chapter 9) 中介绍。

其次，函数 `pl.element()` 表示列表中的单个元素。它与 `Expr.list.eval()` 方法结合使用，以对列表中的每个元素应用表达式。我们将在 [第 8 章](Chapter 8) 中更详细地解释这一点。

最后，如果你想使用 SQL 创建表达式，函数 `pl.sql_expr()` 会很方便。

### 重命名表达式

重命名表达式——这最终决定了将要构建的Series的名称——是非常常见的操作。你可能出于多种原因想要重命名一个表达式，包括：

- 为了更好地表达列的含义
- 为了避免重复的列名
- 为了清理列名
- 为了更改默认的列名

**好的命名**
拥有好的表达式名称与拥有好的变量名称同样重要。它们会极大地影响代码的质量。我们个人建议使用全小写的列名，并用下划线分隔单词。

更改表达式名称最常用的方法是 `Expr.alias()`。其他与表达式名称相关的方法可在 `Expr.name` 命名空间中找到（参见 [表 5-2](#)）。方法 `Expr.name.map_fields()`、`Expr.name.prefix_fields()` 和 `Expr.name.suffix_fields()` 仅在表达式的数据类型为 `pl.Struct` 时可用。

表 5-2. 重命名表达式的方法

| 方法 | 描述 |
| :--- | :--- |
| `Expr.alias(...)` | 重命名表达式。 |
| `Expr.name.keep()` | 保留表达式的原始根名称。 |
| `Expr.name.map(...)` | 通过将函数映射到根名称上来重命名表达式。 |
| `Expr.name.prefix(...)` | 为表达式的根列名添加前缀。 |
| `Expr.name.suffix(...)` | 为表达式的根列名添加后缀。 |
| `Expr.name.to_lowercase()` | 将根列名转换为小写。 |
| `Expr.name.to_uppercase()` | 将根列名转换为大写。 |
| `Expr.name.map_fields(...)` | 通过将函数映射到字段名称上来重命名结构体的字段。 |
| `Expr.name.prefix_fields(...)` | 为结构体的所有字段名称添加前缀。 |
| `Expr.name.suffix_fields(...)` | 为结构体的所有字段名称添加后缀。 |

为了说明，考虑这个具有一些任意列名的小DataFrame：

```
df = pl.DataFrame({"text": "value", "An integer": 5040, "BOOLEAN": True})
df
```

```
shape: (1, 3)
+-------+-------------+---------+
| text  | An integer  | BOOLEAN |
| ---   | ---         | ---     |
| str   | i64         | bool    |
+-------+-------------+---------+
| value | 5040        | true    |
+-------+-------------+---------+
```

我们可以使用各种方法来更改这些列名：

```
df.select(
    pl.col("text").name.to_uppercase(),
    pl.col("An integer").alias("int"),
    pl.col("BOOLEAN").name.to_lowercase(),
)
```

```
shape: (1, 3)

| TEXT | int | boolean |
| --- | --- | --- |
| str | i64 | bool |
| value | 5040 | true |
```

### 链式命名操作

在撰写本文时，Polars仅允许每个表达式进行一次命名操作。因此，以下代码是不允许的：

```
df.select(
    pl.all()
    .name.to_lowercase()
    .name.map(lambda s: s.replace(" ", "_"))
)
```

```
PanicException: no `rename_alias` expected at this point
```

一个解决方案是将所有操作组合成一个（匿名）函数，然后使用 `Expr.name.map()` 方法应用它：

```
df.select(
    pl.all()
    .name.map(lambda s: s.lower().replace(" ", "_"))
)
```

```
shape: (1, 3)
| text   | an_integer | boolean |
| ---    | ---        | ---     |
| str    | i64        | bool    |
| value  | 5040       | true    |
```

此限制可能会在未来的Polars版本中解除。

### 表达式是惯用的

你已经知道表达式是惰性的，并且需要执行才能有用。我们理解这可能需要时间来适应，特别是如果你习惯于使用Pandas等包的非惰性（即时）工作方式。

所以这里要提醒一下。所有表达式方法和内联操作也适用于Series。例如，前面使用表达式的过滤行示例，可以重写为直接使用Series：

```
fruit.filter(
    (fruit["weight"] > 1000) & fruit["is_round"]
)
```

```
shape: (2, 5)
| name   | weight | color | is_round | orig |
| ---    | ---    | ---   | ---      | ---  |
| str    | i64    | str   | bool     | str  |
| Cantaloupe | 2500 | orange | true | Africa |
| Watermelon | 5000 | green | true | Africa |
```

如果你有使用Pandas的经验，那么这种语法看起来会很熟悉，并且在使用Polars时你可能会倾向于这样写。

虽然上面的代码产生了与原始示例相同的结果，但它是即时执行的。因此，它不使用Polars查询引擎，也不进行任何优化。此外，这两个组件是串行执行的，而不是并行执行。

当你将多个方法应用于LazyFrame时，这一点变得更加清晰。这是一个使用表达式的例子：

```
(
    fruit
    .lazy()
    .filter((pl.col("weight") > 1000) & pl.col("is_round"))
    .with_columns(pl.col("name").str.ends_with("l").alias("ends_with_l"))
    .collect()
)
```

```
shape: (2, 6)
| name       | weight | color | is_round | origin | ends_with_l |
| ---        | ---    | ---   | ---      | ---    | ---         |
| Cantaloupe | 2500   | orange| true     | Africa | true        |
| Watermelon | 5000   | green | true     | Africa | false       |
```

现在是一个不使用表达式的例子：

```
(
    fruit
    .lazy()
    .filter((fruit["weight"] > 1000) & fruit["is_round"])
    .with_columns(fruit["name"].str.ends_with("l").alias("ends_with_l"))
    .collect()
)
```

```
ShapeError: unable to add a column of length 10 to a DataFrame of length 2
```

没错：Polars无法优化执行计划，而且**现在**你还必须小心地按正确的顺序应用方法以避免错误。（错误的原因是 `df.filter()` 方法将DataFrame缩减为两行，而变量 `fruit` 仍然引用一个具有10行的DataFrame。）

出于这些原因，我们始终鼓励你使用表达式。在Polars中，惰性是有回报的。

### 结论

表达式是Polars的核心。在关于表达式的第一章中，我们介绍了它们的基础知识：它们是什么、在哪里使用、如何创建以及为什么它们如此优雅和高效。在下一章中，我们将解释如何通过添加操作来继续表达式。

是的，牛油果实际上是一种水果——准确地说，是一种大型单籽浆果。

# 第6章. 继续表达式

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早形式中获取内容——作者在写作时的原始未编辑内容——因此你可以在这些标题正式发布之前很久就利用这些技术。

这将是最终书籍的第9章。请注意，GitHub仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你发现本章中有缺失的内容，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

在上一章中，你学习了如何从头开始*创建*一个表达式。一个裸表达式只能让你走到这一步。在本章中，你将学习如何通过添加额外的操作（或方法）来*继续*一个表达式。

更具体地说，你将学习如何：

- 执行数学变换
- 处理缺失值
- 对值应用平滑处理
- 选择特定值
- 使用统计方法汇总值

## 大量的方法

本章讨论了超过138种方法。不可能完整详细地解释和演示每一种方法。有关更多详细信息和示例，请参阅 [Polars API 参考](https://docs.pola.rs/)。

对于本章中的一些代码片段，我们使用 `math` 和 `numpy` 模块来访问某些常量（如 `math.pi`）以及生成随机值：

```
import math
import numpy as np

print(f"{math.pi=}")
rng = np.random.default_rng(1729)
print(f"{rng.random()=}")
```

```
math.pi=3.141592653589793
rng.random()=0.03074202960516803
```

### 操作类型

与其将138种方法作为一个长列表呈现，我们根据它们使用的输入和输出的形状将其组织成五个部分。在这五个部分中，我们在适用的情况下将方法分组到不同的类别中。不属于任何类别的方法被放置在“其他”中。图6-1展示了用于延续表达式的操作类型。

![](img/6f4cb062d269016fd43a971713922181_202_0.png)

### 相关方法，不同部分

虽然我们相信这种组织方式是有用的，但它确实导致某些相关的方法出现在不同的部分。例如，`Expr.unique()`和`Expr.is_unique()`都与唯一值有关，但因为前者可能会减少Series的长度而后者不会，所以它们被放在不同的部分。

以下是四个示例，用以说明我们所说的各种操作类型。

### 示例A：逐元素操作

在第一个示例中，我们将使用两种方法来创建两个额外的列：`Expr.sqrt()`和`Expr.interpolate()`。这两种方法都是*逐元素*操作（即，它们一次考虑一个元素），并保持Series的长度不变。

```
penguins = (
    pl.read_csv("data/penguins.csv", null_values=
    .select(
        "species",
        "island",
        "sex",
        "year",
        pl.col("body_mass_g").alias("mass") / 100
    ))
```

```
penguins.with_columns(
    pl.col("mass").sqrt().alias("mass_sqrt"),
    pl.col("mass").interpolate().alias("mass_filled")
)
```

shape: (344, 7)

| species | island | sex | year | mass |
| --- | --- | --- | --- | --- |
| str | str | str | i64 | f64 |
| Adelie | Torgersen | male | 2007 | 3.75 |
| Adelie | Torgersen | female | 2007 | 3.8 |
| Adelie | Torgersen | female | 2007 | 3.25 |
| Adelie | Torgersen | null | 2007 | null |
| Adelie | Torgersen | female | 2007 | 3.45 |
| ... | ... | ... | ... | ... |
| Chinstrap | Dream | male | 2009 | 4.0 |
| Chinstrap | Dream | female | 2009 | 3.4 |
| Chinstrap | Dream | male | 2009 | 3.775 |
| Chinstrap | Dream | male | 2009 | 4.1 |
| Chinstrap | Dream | female | 2009 | 3.775 |

`Expr.sqrt()`方法计算`mass`列的平方根。注意空值如何保持为空。

+   2. 最好按物种插值缺失值，这样我们可以得到更准确的结果。

### 示例B：汇总为单个值的操作

在第二个示例中，我们应用两种将Series汇总为单个值的方法：

```
penguins.select(
    pl.col("mass").mean(),
    pl.col("island").mode().first() ❶
)
```

```
shape: (1, 2)
┌────────────┬────────────┐
│ mass       │ island     │
│ ---        │ ---        │
│ f64        │ str        │
├────────────┼────────────┤
│ 4.201754   │ Biscoe     │
└────────────┴────────────┘
```

❶ 注意——方法`Expr.mode()`根据输入可能会产生多个值。这就是为什么我们用`Expr.first()`方法继续表达式，以确保只有一个值。

### 示例C：汇总为一个或多个值的操作

在第三个示例中，我们使用`Expr.unique()`方法获取Series中的唯一值。这是一种汇总为一个或多个值的操作类型。

```
penguins.select(
    pl.col("island").unique()
)
```

```
shape: (3, 1)

| island   |
| ---      |
| str      |
| Dream    |
| Biscoe   |
| Torgersen|
```

### 示例D：扩展操作

在第四个示例中，我们使用`Expr.extend_constant()`方法将一个特定值附加到Series的末尾。这种操作类型使用较少。这个例子可能有点刻意，但它确实说明了如果你添加额外的方法，表达式可以变得多么强大：

```
penguins.select(
    pl.col("species")
    .unique() ❶
    .repeat_by(3000) ❷
    .explode() ❸
    .extend_constant("Saiyan", n=1) ❹
)
```

```
shape: (9_001, 1)
| species   |
| ---       |
| str       |
|-----------|
| Chinstrap |
| Chinstrap |
| Chinstrap |
| Chinstrap |
```

```
Chinstrap
...
Adelie
Adelie
Adelie
Adelie
Saiyan
```

+   1. 获取Series的三个唯一值。
2. 将每个值重复3,000次。这会产生一个包含三个长列表的Series。
3. 使用explode方法得到一个包含9,000个值的长Series。
4. 在Series末尾添加一个值。结果是一个长度略超过9,000的Series。

通过这四个示例，你应该对我们可用于延续表达式的操作类型有了概念。

## 逐元素操作

本节讨论一次考虑一个元素的操作。每个元素都是独立计算的，它们出现的顺序无关紧要。示例包括计算每个值平方根的`Expr.sqrt()`方法和舍入值的`Expr.round()`方法。

在接下来的五个小节中，我们将探讨用于执行数学变换、与三角函数相关、用于舍入和分箱、涉及缺失或无穷值以及其他方面的逐元素操作。

### 执行数学变换的操作

数学变换，如计算对数或平方根，构成了任何数据相关任务的基础。[表6-1](Table 6-1)中列出的方法都执行某种数学变换。两个表达式之间的算术运算（如加法和乘法）将在下一章讨论，因为那主要是关于*组合*表达式。

表6-1. 用于执行基本数学变换的逐元素操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.abs()` | 计算绝对值。 |
| `Expr.cbrt()` | 计算元素的立方根。 |
| `Expr.exp()` | 逐元素计算指数。 |
| `Expr.log(...)` | 计算给定底数的对数。 |
| `Expr.log10()` | 逐元素计算输入数组的以10为底的对数。 |
| `Expr.log1p()` | 计算每个元素加一的自然对数。 |
| `Expr.sign()` | 逐元素计算符号指示。 |
| `Expr.sqrt()` | 计算元素的平方根。 |

方法`Expr.abs()`、`Expr.exp()`、`Expr.log()`、`Expr.log10()`、`Expr.log1p()`、`Expr.sign()`、`Expr.sqrt()`在以下代码片段中针对各种数值进行了演示。方法`Expr.cbrt()`的用法类似。

```
(
    pl.DataFrame({"x": [-2, 0, 0.5, 1, math.e, 1000]})
    .with_columns(
        abs=pl.col("x").abs(),
        exp=pl.col("x").exp(),
        log2=pl.col("x").log(2),
        log10=pl.col("x").log10(),
        log1p=pl.col("x").log1p(),
        sign=pl.col("x").sign(),
        sqrt=pl.col("x").sqrt(),
    )
)
```

shape: (6, 8)

| x | abs | exp | log2 | log10 |
|---|---|---|---|---|
| f64 | f64 | f64 | f64 | f64 |
| -2.000 | 2.000 | 0.135 | NaN | NaN |
| 0.000 | 0.000 | 1.000 | -inf | -inf |
| 0.500 | 0.500 | 1.649 | -1.000 | -0.301 |
| 1.000 | 1.000 | 2.718 | 0.000 | 0.000 |
| 2.718 | 2.718 | 15.154 | 1.443 | 0.434 |
| 1000.000 | 1000.000 | inf | 9.966 | 3.000 |

+   1. 方法`Expr.log()`是这里唯一需要参数的方法，即对数的底数。

### 与三角函数相关的操作

三角函数是数学的一个分支，研究三角形中角与边之间的关系。它在数据科学的各个方面都起着至关重要的作用，包括信号处理、空间数据分析和特征工程。[表6-2](Table 6-2)列出了Polars支持的所有与三角函数相关的方法。

表6-2. 与三角函数相关的逐元素操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.arccos()` | 逐元素计算反余弦值。 |
| `Expr.arccosh()` | 逐元素计算反双曲余弦值。 |
| `Expr.arcsin()` | 逐元素计算反正弦值。 |
| `Expr.arcsinh()` | 逐元素计算反双曲正弦值。 |
| `Expr.arctan()` | 逐元素计算反正切值。 |
| `Expr.arctanh()` | 逐元素计算反双曲正切值。 |
| `Expr.cos()` | 逐元素计算余弦值。 |
| `Expr.cosh()` | 逐元素计算双曲余弦值。 |

| 方法 | 描述 |
| :--- | :--- |
| `Expr.degrees()` | 将弧度转换为角度。 |
| `Expr.radians()` | 将角度转换为弧度。 |
| `Expr.sin()` | 计算逐元素的正弦值。 |
| `Expr.sinh()` | 计算逐元素的双曲正弦值。 |
| `Expr.tan()` | 计算逐元素的正切值。 |
| `Expr.tanh()` | 计算逐元素的双曲正切值。 |

在下面的代码片段中，我们将方法 `Expr.arccos()`、`Expr.cos()`、`Expr.degrees()`、`Expr.radians()` 和 `Expr.sin()` 应用于一系列数值。其余方法，即 `Expr.arccosh()`、`Expr.arcsin()`、`Expr.arcsinh()`、`Expr.arctan()`、`Expr.arctanh()`、`Expr.cosh()`、`Expr.sinh()`、`Expr.tan()` 和 `Expr.tanh()` 可以类似地使用。这些方法都不需要参数。

```
(
    pl.DataFrame({"x": [-math.pi, 0, 1, math.pi,
    .with_columns(
        arccos=pl.col("x").arccos(),
        cos=pl.col("x").cos(),
        degrees=pl.col("x").degrees(),
        radians=pl.col("x").radians(),
        sin=pl.col("x").sin(),
    )
)
```

shape: (8, 6)

| x | arccos | cos | degrees |
|---|---|---|---|
| f64 | f64 | f64 | f64 |
| -3.141593 | NaN | -1.0 | -180.0 |
| 0.0 | 1.570796 | 1.0 | 0.0 |
| 1.0 | 0.0 | 0.540302 | 57.29578 |
| 3.141593 | NaN | -1.0 | 180.0 |
| 6.283185 | NaN | 1.0 | 360.0 |
| 90.0 | NaN | -0.448074 | 5156.620156 |
| 180.0 | NaN | -0.59846 | 10313.240312 |
| 360.0 | NaN | -0.283691 | 20626.480625 |

+   1. 对于逐元素操作，当某个操作结果为 `NaN` 时，其他值不受影响。

### 四舍五入和分类操作

有时你的数据包含过多的精度或过多的不同值。在这些情况下，将它们四舍五入或切割成离散类别会很有用。[表 6-3](Table 6-3) 列出了 Polars 为此提供的方法<sup>1</sup>。

表 6-3. 用于四舍五入和分箱的逐元素操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.ceil()` | 向上舍入到最接近的整数值。 |
| `Expr.clip(...)` | 将数组中的值裁剪（限制）到最小和最大边界。 |
| `Expr.cut(...)` | 将连续值切割成离散类别。 |
| `Expr.floor()` | 向下舍入到最接近的整数值。 |
| `Expr.qcut(...)` | 根据分位数将连续值切割成离散类别。 |
| `Expr.round(...)` | 按小数位数对底层浮点数据进行四舍五入。 |

下面，我们演示了这些方法（以及两次 `Expr.round()`）在一系列数字上的应用。

```
(
    pl.DataFrame({"x": [-6, -0.5, 0, 0.5, math.pi]})
    .with_columns(
        ceil=pl.col("x").ceil(),
        clip=pl.col("x").clip(-1, 1),
        cut=pl.col("x").cut([-1, 1], labels=["bad", "neutral", "good"]),
        floor=pl.col("x").floor(),
        qcut=pl.col("x").qcut([0.5], labels=["below", "above"]),
        round2=pl.col("x").round(2),
        round0=pl.col("x").round(0),
    )
)
```

shape: (8, 8)

| x | ceil | clip | cut | floor | qcut |
|---|---|---|---|---|---|
| f64 | f64 | f64 | cat | f64 | cat |
| -6.0 | -6.0 | -1.0 | bad | -6.0 | below |
| -0.5 | -0.0 | -0.5 | neutral | -1.0 | below |
| 0.0 | 0.0 | 0.0 | neutral | 0.0 | below |
| 0.5 | 1.0 | 0.5 | neutral | 0.0 | below |
| 3.141593 | 4.0 | 1.0 | good | 3.0 | above |
| 9.9 | 10.0 | 1.0 | good | 9.0 | above |
| 9.99 | 10.0 | 1.0 | good | 9.0 | above |
| 9.999 | 10.0 | 1.0 | good | 9.0 | above |

¹ 方法 `Expr.cut()` 和 `Expr.qcut()` 构造一个分类序列。如果你希望它是整数，你可以在表达式中添加，例如 `Expr.cast(pl.Int64)`。

+   2. 即使使用 `Expr.round(0)`（或使用 `Expr.ceil()` 或 `Expr.floor()`）四舍五入到零位小数，类型仍然是浮点数。

### 处理缺失值或无穷值的操作

当你的数据基于现实世界时，你必然会有一些缺失值。`NaN` 或无穷值通常是某些无效转换的结果。如果你需要处理这些，Polars 提供了一些便捷的方法（参见 [表 6-4](#)）。本章后面还有一些以序列方式处理缺失值的方法。

表 6-4. 关于缺失值或无穷值的逐元素操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.fill_nan(...)` | 用填充值填充浮点数 NaN 值。 |
| `Expr.fill_null(...)` | 使用指定的值或策略填充空值。 |
| `Expr.is_finite()` | 返回一个布尔序列，指示哪些值是有限的。 |
| `Expr.is_infinite()` | 返回一个布尔序列，指示哪些值是无穷的。 |
| `Expr.is_nan()` | 返回一个布尔序列，指示哪些值是 NaN。 |
| `Expr.is_not_nan()` | 返回一个布尔序列，指示哪些值不是 NaN。 |
| `Expr.is_not_null()` | 返回一个布尔序列，指示哪些值不是 null。 |
| `Expr.is_null()` | 返回一个布尔序列，指示哪些值是 null。 |

下面的代码片段将方法 `Expr.fill_nan()`、`Expr.fill_null()`、`Expr.is_finite()`、`Expr.is_infinite()`、`Expr.is_nan()` 和 `Expr.is_null()` 应用于一些数值，其中一些是无穷的或缺失的。方法 `Expr.is_not_nan()` 和 `Expr.is_not_null()` 分别产生 `Expr.is_nan()` 和 `Expr.is_null()` 的逆结果。

```
x = [42, math.nan, None, math.inf, -math.inf]
(
    pl.DataFrame({"x": x})
    .with_columns(
        fill_nan=pl.col("x").fill_nan(999),
        fill_null=pl.col("x").fill_null(0),
        is_finite=pl.col("x").is_finite(),
        is_infinite=pl.col("x").is_finite(),
        is_nan=pl.col("x").is_nan(),
        is_null=pl.col("x").is_null(),
    )
)
```

```
shape: (5, 7)
| x       | fill_nan | fill_null | is_finite | is_infinite | is_nan | is_null |
| ---     | ---      | ---       | ---       | ---         | ---    | ---     |
| f64     | f64      | f64       | bool      | bool        | bool   | bool    |
| 42.0    | 42.0     | 42.0      | true      | true        | false  | false   |
| NaN     | 999.0    | NaN       | false     | false       | true   | false   |
| null    | null     | 0.0       | null      | null        | null   | true    |
| inf     | inf      | inf       | false     | false       | false  | false   |
| -inf    | -inf     | -inf      | false     | false       | false  | false   |
```

### NAN 与 NULL

这是一个很好的提醒，`NaN` 和 `null` 不是同一类型。如果你需要在序列中填充这两种类型，你可以在表达式中添加 `Expr.fill_nan()` 和 `Expr.fill_null()`。如果你需要知道一个值是 `NaN` 还是 `null`，你可以将 `Expr.is_nan()` 和 `Expr.is_null()` 与布尔 OR 运算符（`|`）组合使用：

```
(
    pl.DataFrame({"x": x})
    .with_columns(
        fill_both=pl.col("x").fill_nan(0).fill_null(0),
        is_either=(
            pl.col("x").is_nan() | pl.col("x").is_null()
        ),
    )
)
```

```
shape: (5, 3)
| x       | fill_both | is_either |
| ---     | ---       | ---       |
| f64     | f64       | bool      |
| 42.0    | 42.0      | false     |
| NaN     | 0.0       | true      |
| null    | 0.0       | true      |
| inf     | inf       | false     |
| -inf    | -inf      | false     |
```

你将在下一章了解更多关于布尔运算符的知识。你是否真的*想要*以相同的方式处理 `NaN` 和 `null` 取决于手头的任务。

### 其他操作

有三个逐元素操作符不属于上述任何类别（参见 [表 6-5](#)）。

表 6-5. 杂项逐元素操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.hash(...)` | 对选择中的元素进行哈希处理。 |
| `Expr.repeat_by(...)` | 按给定表达式中的指定次数重复此序列中的元素。 |
| `Expr.replace(...)` | 根据重映射字典替换列中的值。 |

以下代码片段演示了这三个方法：

```
(
    pl.DataFrame({"x": ["here", "there", "their"]})
    .with_columns(
        hash=pl.col("x").hash(seed=1337),
        repeat_by=pl.col("x").repeat_by(3),
    )
)
```

## 非归约的逐列操作

在接下来的章节中，我们将不再关注逐元素操作，而是关注*逐列操作*。这意味着整个 Series 作为一个整体被转换，其值本身（有时也包括它们的顺序）相互依赖。例如，用于计算累积和的 `Expr.cum_sum()` 方法和用于填充缺失值的 `Expr.forward_fill()` 方法。

在接下来的六个小节中，我们将探讨不改变 Series 长度的操作，包括累积、填充、移位、计算滚动统计量、排序等操作。

### 累积操作

累积操作会遍历一个 Series，并维护，例如，总和或最大值。所有 Polars 提供的累积方法请参见表 6-6。

表 6-6. 累积的逐列操作

| 方法 | 描述 |
|---|---|
| `Expr.cum_count(...)` | 获取一个数组，其中包含在每个元素处计算的累积计数。 |
| `Expr.cum_max(...)` | 获取一个数组，其中包含在每个元素处计算的累积最大值。 |
| `Expr.cum_min(...)` | 获取一个数组，其中包含在每个元素处计算的累积最小值。 |
| `Expr.cum_prod(...)` | 获取一个数组，其中包含在每个元素处计算的累积乘积。 |
| `Expr.cum_sum(...)` | 获取一个数组，其中包含在每个元素处计算的累积和。 |
| `Expr.diff(...)` | 计算第 n 阶离散差分。 |
| `Expr.pct_change(...)` | 计算值之间的百分比变化。 |

所有这些方法都接受一个参数 `reverse`，它指示是否应首先反转 Series，即在应用操作之前。下面的代码片段将所有方法应用于各种数值，包括一个缺失值和一个 `NaN`：

```python
(
    pl.DataFrame({"x": [0, 1, 2, None, 2, np.NaN, -1]})
    .with_columns(
        cum_count=pl.col("x").cum_count(),
        cum_max=pl.col("x").cum_max(),
        cum_min=pl.col("x").cum_min(),
        cum_prod=pl.col("x").cum_prod(reverse=True),
        cum_sum=pl.col("x").cum_sum(),
        diff=pl.col("x").diff(),
        pct_change=pl.col("x").pct_change(),
    )
)
```

shape: (8, 8)

| x | cum_count | cum_max | cum_min | cum_prod |
|---|---|---|---|---|
| f64 | u32 | f64 | f64 | f64 |
| 0.0 | 1 | 0.0 | 0.0 | NaN |
| 1.0 | 2 | 1.0 | 0.0 | NaN |
| 2.0 | 3 | 2.0 | 0.0 | NaN |
| null | 3 | null | null | null |
| 2.0 | 4 | 2.0 | 0.0 | NaN |
| NaN | 5 | 2.0 | 0.0 | NaN |
| -1.0 | 6 | 2.0 | -1.0 | -2.0 |
| 2.0 | 7 | 2.0 | -1.0 | 2.0 |

1. `Expr.cum_count()` 方法不计算缺失值。
2. 如果我们没有反转此操作，那么整个列将被零填充。

### 传染性 NaN

NaN 可能会影响逐列操作的输出。在此示例中：

- `Expr.cum_count()`、`Expr.cum_max()` 和 `Expr.cum_min()` 的输出完全不受影响。
- 一旦遇到 NaN，`Expr.cum_prod()` 和 `Expr.cum_sum()` 的输出就会持续受到影响。
- `Expr.diff()` 和 `Expr.pct_change()` 的输出仅对每个 NaN 影响两个值。

### 填充和移位操作

表 6-7 列出了用于填充和移位的非归约逐列方法。

表 6-7. 用于填充和移位的逐列操作

| 方法 | 描述 |
|---|---|
| `Expr.backward_fill(...)` | 用下一个要看到的值填充缺失值。 |
| `Expr.forward_fill(...)` | 用最近看到的值填充缺失值。 |
| `Expr.interpolate(...)` | 使用插值填充缺失值。 |
| `Expr.shift(...)` | 将值移动给定的周期。 |

让我们将 `Expr.backward_fill()`、`Expr.forward_fill()`、`Expr.interpolate()`（两次）和 `Expr.shift()`（两次）方法应用于一些值，包括缺失值：

```python
(
    pl.DataFrame({"x": [-1, 0, 1, None, None, 3, 4, np.NaN, 6]})
    .with_columns(
        backward_fill=pl.col("x").backward_fill(),
        forward_fill=pl.col("x").forward_fill(),
        interp1=pl.col("x").interpolate(method="linear"),
        interp2=pl.col("x").interpolate(method="nearest"),
        shift1=pl.col("x").shift(1),
        shift2=pl.col("x").shift(-2),
    )
)
```

shape: (9, 7)

| x | backward_fill | forward_fill | interp1 | interp2 | shift1 | shift2 |
|---|---|---|---|---|---|---|
| f64 | f64 | f64 | f64 | f64 | f64 | f64 |
| -1.0 | -1.0 | -1.0 | -1.0 | -1.0 | null | 1.0 |
| 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | -1.0 | null |
| 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 0.0 | null |
| null | 3.0 | 1.0 | 1.666667 | 1.0 | 1.0 | 3.0 |
| null | 3.0 | null | 2.333333 | 3.0 | null | 4.0 |
| 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | null | np.NaN |
| 4.0 | 4.0 | 4.0 | 4.0 | 4.0 | 3.0 | 6.0 |
| NaN | NaN | NaN | NaN | NaN | 4.0 | null |
| 6.0 | 6.0 | 6.0 | 6.0 | 6.0 | NaN | null |

1. NaN 不会被填充或插值。
2. 注意两种插值方法 `linear` 和 `nearest` 之间的区别。前者在 Series 中前一个和下一个非缺失值之间进行插值，而后者使用实际最近的非缺失值。

### 与重复值相关的操作

有四个非归约逐列方法涉及唯一值和重复值（见表 6-8）。还有其他方法也涉及此内容，但由于它们会减少 Series 的长度，因此将在本章后面讨论。

表 6-8. 返回布尔 Series 的逐列操作

| 方法 | 描述 |
|---|---|
| `Expr.is_duplicated()` | 获取一个布尔 Series，指示哪些值是重复的。 |
| `Expr.is_first_distinct()` | 获取一个布尔 Series，指示哪些值是第一个唯一值。 |
| `Expr.is_last_distinct()` | 获取一个布尔 Series，指示哪些值是最后一个唯一值。 |
| `Expr.is_unique()` | 获取一个布尔 Series，指示哪些值是唯一的。 |

下面，我们将这四个方法应用于几个字符串：

```python
(
    pl.DataFrame({"x": ["A", "C", "D", "C"]})
    .with_columns(
        is_duplicated=pl.col("x").is_duplicated(),
        is_first_distinct=pl.col("x").is_first_distinct(),
        is_last_distinct=pl.col("x").is_last_distinct(),
        is_unique=pl.col("x").is_unique(),
    )
)
```

shape: (4, 5)

| x | is_duplicated | is_first_distinct | is_last_distinct | is_unique |
|---|---|---|---|---|
| str | bool | bool | bool | bool |
| A | false | true | true | true |
| C | true | true | false | false |
| D | false | true | true | true |
| C | true | false | true | false |

请记住，这些方法中的许多也可以应用于其他数据类型。

### 计算滚动统计量的操作

滚动统计量用于平滑 Series 的值（见表 6-9）。

表 6-9. 用于滚动统计量的逐列操作

| 方法 | 描述 |
|---|---|
| `Expr.ewm_mean(...)` | 指数加权移动平均。 |
| `Expr.ewm_std(...)` | 指数加权移动标准差。 |
| `Expr.ewm_var(...)` | 指数加权移动方差。 |
| `Expr.rolling_apply(...)` | 应用自定义滚动窗口函数。 |
| `Expr.rolling_map(...)` | 计算自定义滚动窗口函数。 |
| `Expr.rolling_max(...)` | 对此数组中的值应用滚动最大值（移动最大值）。 |
| `Expr.rolling_mean(...)` | 对此数组中的值应用滚动平均值（移动平均值）。 |
| `Expr.rolling_median(...)` | 计算滚动中位数。 |
| `Expr.rolling_min(...)` | 对此数组中的值应用滚动最小值（移动最小值）。 |

### 排序操作

表 6-10. 按系列排序的操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.arg_sort(...)` | 获取将对该列进行排序的索引值。 |
| `Expr.shuffle(...)` | 打乱此表达式的内容。 |
| `Expr.sort(...)` | 对此列进行排序。 |
| `Expr.sort_by(...)` | 根据其他列的顺序对此列进行排序。 |
| `Expr.reverse()` | 反转选择。 |
| `Expr.rank(...)` | 为数据分配排名，并适当处理并列情况。 |

对表达式进行排序并不常见

在真实世界的数据集中，一行通常代表一个观测值或事件。因此，你很可能希望对整个行进行排序，以便每个观测值或事件的测量值保持在一起。然而，本节中的方法仅处理单个表达式或列。

让我们在几个数字上应用这六种方法。我们还添加了一列 `y` 来演示 `Expr.sort_by()` 方法。

```
(
    pl.DataFrame({
        "x": [1, 3, None, 3, 7],
        "y": ["D", "I", "S", "C", "O"],
    })
    .with_columns(
        arg_sort=pl.col("x").arg_sort(),
        shuffle=pl.col("x").shuffle(seed=7),
        sort=pl.col("x").sort(nulls_last=True),
        sort_by=pl.col("x").sort_by("y"),
        reverse=pl.col("x").reverse(),
        rank=pl.col("x").rank(),
    )
)
```

```
shape: (5, 8)
| x    | y    | arg_sort | shuffle | sort | sort_b |
| ---  | ---  | ---      | ---     | ---  | ---    |
| i64  | str  | u32      | i64     | i64  | i64    |
| 1    | D    | 2        | 1       | 1    | 3      |
| 3    | I    | 0        | null    | 3    | 1      |
| null | S    | 1        | 3       | 3    | 3      |
| 3    | C    | 3        | 7       | 7    | 7      |
| 7    | O    | 4        | 3       | null | null   |
```

### 其他操作

有一个非归约的系列操作符不属于上述任何类别（见表 6-11）。

表 6-11. 另一个系列操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.rle_id()` | 将值映射到游程 ID。 |

让我们将 `Expr.rle_id()` 应用于一个数值系列：

```
(
    pl.DataFrame({"x": [33, 33, 27, 33, 60, 60, 60, 80, 80]})
    .with_columns(
        rle_id=pl.col("x").rle_id(),
    )
)
```

```
shape: (9, 2)
| x       | rle_id |
| ---     | ---    |
| i64     | u32    |
| 33      | 1      |
| 33      | 1      |
| 27      | 2      |
| 33      | 3      |
| 60      | 4      |
| 60      | 4      |
| 60      | 4      |
| 80      | 5      |
| 80      | 5      |
```

## 归约为单个值的系列操作

我们继续讨论系列操作，但在本节中，我们将研究将系列中的所有值归约为单个值的操作。示例包括用于计算平均值的 `Expr.mean()` 方法和用于计算缺失值数量的 `Expr.null_count()` 方法。

在接下来的四个小节中，我们将探讨使用量词、通过计算统计量、通过计数以及其他方式归约为单个值的操作。

### 重复值

如果你使用一个归约为单个值的操作，并且保留任何原始列，计算出的值会被重复。例如，这里系列的平均值被重复了四次：

```
(
    pl.DataFrame({"x": [1, 3, 3, 7]})
    .with_columns(
        mean=pl.col("x").mean(),
    )
)
```

```
shape: (4, 2)

| x    | mean |
| ---  | ---  |
| i64  | f64  |
| 1    | 3.5  |
| 3    | 3.5  |
| 3    | 3.5  |
| 7    | 3.5  |
```

因为归约操作最常用于聚合上下文中，所以这实际上不是一个问题。例如，当你计算每组的平均值时：

```
(
    pl.DataFrame({
        "cluster": ["a", "a", "b", "b"],
        "x": [1, 3, 3, 7]
    })
    .group_by("cluster")
    .agg(
        mean=pl.col("x").mean(),
    )
)
```

```
shape: (2, 2)

| cluster | mean |
| --- | --- |
| str | f64 |
| b | 5.0 |
| a | 2.0 |
```

在本章的剩余部分，我们将使用 `df.select()` 方法来排除原始列，从而避免重复值。

### 量词操作

使用量词允许你将多个布尔值归约为一个。Polars 通过 `Expr.all()` 和 `Expr.any()` 支持全称量词和存在量词（见表 6-12）。

表 6-12. 使用量词归约为单个值的系列操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.all(...)` | 返回列中的所有值是否均为 True。 |
| `Expr.any(...)` | 返回列中的任何值是否为 True。 |

这两个方法都接受一个参数 `ignore_nulls`，用于指示是否应忽略缺失值。以下代码片段将 `Expr.all()` 和 `Expr.any()` 应用于三个布尔列 `x`、`y` 和 `z`：

```
(
    pl.DataFrame({
        "x": [True, False, False],
        "y": [True, True, True],
        "z": [False, False, False],
    })
    .select(
        pl.all().all().name.suffix("_all"),
        pl.all().any().name.suffix("_any"),
    )
)
```

```
shape: (1, 6)

| x_all | y_all | z_all | x_any | y_any | z_any |
| --- | --- | --- | --- | --- | --- |
| bool | bool | bool | bool | bool | bool |
| false | true | false | true | true | false |
```

### 计算统计量的操作

Polars 支持多种方法来计算数值系列的各种统计量（见表 6-13）。

表 6-13. 通过计算统计量归约为单个元素的系列操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.entropy(...)` | 计算熵。 |
| `Expr.kurtosis(...)` | 计算数据集的峰度（Fisher 或 Pearson）。 |
| `Expr.max()` | 获取最大值。 |
| `Expr.mean()` | 获取平均值。 |
| `Expr.median()` | 使用线性插值获取中位数。 |
| `Expr.min()` | 获取最小值。 |
| `Expr.nan_max()` | 获取最大值，但传播/污染遇到的 NaN 值。 |
| `Expr.nan_min()` | 获取最小值，但传播/污染遇到的 NaN 值。 |
| `Expr.product()` | 计算表达式的乘积。 |
| `Expr.quantile(...)` | 获取分位数值。 |

### 计数操作

Polars 提供了多种方法用于统计特定内容（参见表 6-14）。

表 6-14. 通过计数汇总为单个元素的 Series 级操作

| 方法 | 描述 |
| :--- | :--- |
| `Expr.approx_n_unique()` | 近似统计唯一值数量。 |
| `Expr.count()` | 统计此表达式中的值数量。 |
| `Expr.len()` | 统计此表达式中的值数量。 |
| `Expr.n_unique()` | 统计唯一值数量。 |
| `Expr.null_count()` | 统计空值数量。 |

为了演示这些方法，我们生成 1,729 个介于 0 到 10,000 之间的随机整数，并将其中一个值设为缺失：

```
samples = pl.Series(rng.integers(low=0, high=10_000, size=1729))
samples[403] = None ❶
df_ints = (
    pl.DataFrame({"x": samples})
    .with_row_index() ❷
)
df_ints.slice(400, 6) ❸
```

```
shape: (6, 2)

| index | x |
| --- | --- |
| u32 | i64 |
| --- | --- |
| 400 | 807 |
| 401 | 8634 |
| 402 | 2109 |
| 403 | null |
| 404 | 1740 |
| 405 | 3333 |
```

❶ 第 403 个元素被设为缺失。
❷ DataFrame 方法 `df.with_row_index()` 添加一个行索引作为第一列。
❸ 我们使用 DataFrame 方法 `df.slice()` 来显示行的子集。

让我们将这五种方法应用于列 `x`：

```
df_ints.select(
    approx_n_unique=pl.col("x").approx_n_unique(),
    count=pl.col("x").count(),
    len=pl.col("x").len(),
    n_unique=pl.col("x").n_unique(),
    null_count=pl.col("x").null_count(),
)
```

```
shape: (1, 5)

| approx_n_unique | count | len | n_unique | null_count |
| --- | --- | --- | --- | --- |
| u32 | u32 | u32 | u32 | u32 |
| 1572 | 1728 | 1729 | 1575 | 1 |
```

### 其他操作

有八种 Series 级操作符可以汇总为单个值，但不属于上述任何类别（参见表 6-15）。

表 6-15. 几种汇总为单个元素的杂项 Series 级操作

| 方法 | 描述 |
|---|---|
| `Expr.arg_max()` | 获取最大值的索引。 |
| `Expr.arg_min()` | 获取最小值的索引。 |
| `Expr.first()` | 获取第一个值。 |
| `Expr.get(...)` | 通过索引返回单个值。 |
| `Expr.implode()` | 将值聚合到一个列表中。 |
| `Expr.last()` | 获取最后一个值。 |
| `Expr.lower_bound()` | 计算下界。 |
| `Expr.upper_bound()` | 计算上界。 |

下面我们对与上一节相同的值应用方法 `Expr.arg_min()`、`Expr.first()`、`Expr.get()`、`Expr.implode()`、`Expr.last()` 和 `Expr.upper_bound()`。方法 `Expr.arg_max()` 与 `Expr.arg_min()` 类似，`Expr.lower_bound()` 与 `Expr.upper_bound()` 类似。

```
df_ints.select(
    arg_min=pl.col("x").arg_min(),
    first=pl.col("x").first(),
    get=pl.col("x").get(403),
    implode=pl.col("x").implode(),
    last=pl.col("x").last(),
    upper_bound=pl.col("x").upper_bound(),
)
```

```
shape: (1, 6)

| arg_min | first | get | implode | last | upper_bound |
| --- | --- | --- | --- | --- | --- |
| u32 | i64 | i64 | list[i64] | i64 | i64 |
| 0 | 0 | null | [0, 7245, ... 3723] | 3723 | 9999 |
```

❶ 结果为 `null`，因为在上一节中，我们将第 403 个元素设为缺失。

## 汇总为一个或多个值的 Series 级操作

除了汇总为单个值的 Series 级操作外，还有一些操作会汇总为一个或多个值。输出 Series 的实际长度取决于具体值。

在接下来的四个小节中，我们将介绍基于唯一值、通过选择、通过丢弃缺失值以及其他方式汇总为一个或多个值的 Series 级操作。

### 与唯一值相关的操作

表 6-16 列出了四种与唯一值相关的方法。

表 6-16. 几种基于唯一值汇总为一个或多个元素的 Series 级操作

| 方法 | 描述 |
|---|---|
| `Expr.arg_unique()` | 获取第一个唯一值的索引。 |
| `Expr.unique(...)` | 获取此表达式的唯一值。 |
| `Expr.unique_counts()` | 按出现顺序返回唯一值的计数。 |
| `Expr.value_counts(...)` | 统计唯一值的出现次数。 |

让我们将这四种方法应用于一个字符串 Series：

```
(
    pl.DataFrame({"x": ["A", "C", "D", "C"]})
    .select(
        arg_unique=pl.col("x").arg_unique(),
        unique=pl.col("x").unique(maintain_order=True),
        unique_counts=pl.col("x").unique_counts(),
        value_counts=pl.col("x").value_counts(),
    )
)
```

```
shape: (3, 4)
| arg_unique   | unique   | unique_counts   | value_counts   |
| ---          | ---      | ---             | ---            |
| u32          | str      | u32             | struct[2]      |
| 0            | A        | 1               | {"C",2}        |
| 1            | C        | 2               | {"D",1}        |
| 2            | D        | 1               | {"A",1}        |
```

❶ 保持值的顺序在计算上更为密集。
❷ `Expr.value_counts()` 的结果数据类型为 `pl.Struct`；它是 `Expr.unique()` 和 `Expr.unique_counts()` 的组合，但顺序不一定相同。

### 选择操作

表 6-17 列出了几种根据位置或值选择特定元素的方法。

表 6-17. 几种通过选择汇总为一个或多个元素的 Series 级操作

| 方法 | 描述 |
|---|---|
| `Expr.bottom_k(...)` | 返回最小的 k 个元素。 |
| `Expr.head(...)` | 获取前 n 行。 |
| `Expr.limit(...)` | 获取前 n 行（Expr.head() 的别名）。 |
| `Expr.sample(...)` | 从该表达式中采样。 |
| `Expr.slice(...)` | 获取该表达式的切片。 |
| `Expr.tail(...)` | 获取最后 n 行。 |
| `Expr.gather(...)` | 按索引取值。 |
| `Expr.gather_every(...)` | 取 Series 中每第 n 个值并作为新 Series 返回。 |
| `Expr.top_k(...)` | 返回最大的 k 个元素。 |

以下代码片段将方法 `Expr.bottom_k()`、`Expr.head()`、`Expr.sample()`、`Expr.slice()`、`Expr.gather()`、`Expr.gather_every()` 和 `Expr.top_k()` 应用于之前生成的样本。

方法 `Expr.limit()` 是 `Expr.head()` 的别名。方法 `Expr.tail()` 的工作方式与 `Expr.head()` 类似，只是从末尾开始。

```
df_ints.select(
    bottom_k=pl.col("x").bottom_k(7),
    head=pl.col("x").head(7),
    sample=pl.col("x").sample(7),
    slice=pl.col("x").slice(400, 7),
    gather=pl.col("x").gather([1, 1, 2, 3, 5, 8, 13]),
    gather_every=pl.col("x").gather_every(247),
    top_k=pl.col("x").top_k(7),
)
```

```
shape: (7, 7)
| bottom_k   | head   | sample   | slice   | gather   | gather_every   | top_k   |
| ---        | ---    | ---      | ---     | ---      | ---            | ---     |
| i64        | i64    | i64      | i64     | i64      | i64            | i64     |
| null       | 0      | 6871     | 807     | 7245     | 0              | 9999    |
```

| | | | | | |
|---|---|---|---|---|---|
| 0 | 7245 | 2202 | 8634 | 7245 | 868 |
| 1 | 5227 | 7328 | 2109 | 5227 | 848 |
| 6 | 2747 | 1648 | null | 2747 | 835 |
| 7 | 9816 | 5761 | 1740 | 2657 | 180 |
| 10 | 2657 | 9315 | 3333 | 5393 | 363 |
| 21 | 4578 | 8370 | 788 | 8203 | 584 |

1.  注意，空值排在最前面。
2.  必须匹配高度为7，否则会得到一个长度不匹配的错误。在此示例中，从一个长度为1,729的Series中每隔247个值取一个，会得到7个值。

### 丢弃缺失值的操作

表6-18列出了两种丢弃缺失值的方法：`Expr.drop_nans()` 和 `Expr.drop_nulls()`。

表6-18. 通过丢弃缺失值来汇总到一个或多个元素的几种Series级操作

| 方法 | 描述 |
|---|---|
| `Expr.drop_nans()` | 丢弃浮点数NaN值。 |
| `Expr.drop_nulls()` | 丢弃所有空值。 |

以下是如何应用这两种方法：

```
x = [None, 1, 2, 3, np.NaN]
(
    pl.DataFrame({"x": x})
    .select(
        drop_nans=pl.col("x").drop_nans(),
        drop_nulls=pl.col("x").drop_nulls()
    )
)
```

```
shape: (4, 2)

| drop_nans | drop_nulls |
| --- | --- |
| f64 | f64 |
| null | 1.0 |
| 1.0 | 2.0 |
| 2.0 | 3.0 |
| 3.0 | NaN |
```

### 其他操作

有六种Series级运算符可以汇总到一个或多个元素，它们不属于上述任何类别（参见[表6-19](#)）。

表6-19. 汇总到一个或多个元素的杂项Series级操作

| 方法 | 描述 |
|---|---|
| `Expr.arg_true()` | 返回表达式求值为True的索引。 |
| `Expr.flatten()` | 展平列表或字符串列。 |
| `Expr.mode()` | 计算出现次数最多的值。 |
| `Expr.reshape(...)` | 将此Expr重塑为扁平Series或列表Series。 |
| `Expr.rle()` | 获取相同值连续段的长度。 |
| `Expr.search_sorted(...)` | 查找应插入元素以保持顺序的索引。 |

下面我们对一个未排序的整数Series应用方法 `Expr.arg_true()`、`Expr.mode()`、`Expr.reshape()`、`Expr.rle()` 和 `Expr.search_sorted()`。我们分别演示这些方法，因为它们构造的Series长度不同。

首先，方法 `Expr.arg_true()` 可以如下应用：

```
numbers = [33, 33, 27, 33, 60, 60, 60, 33, 60]
(
    pl.DataFrame({"x": numbers})
    .select(
        arg_true=(pl.col("x") >= 60).arg_true(),
    )
)
```

```
shape: (4, 1)
| arg_true   |
| ---        |
| u32        |
| ---        |
| 4          |
| 5          |
| 6          |
| 8          |
```

我们首先使用大于运算符（ >= ）来获取一个布尔Series。你将在下一章中了解更多关于此运算符和其他比较运算符的知识。

其次，方法 `Expr.mode()` 可以如下应用：

```
(
    pl.DataFrame({"x": numbers})
    .select(
        mode=pl.col("x").mode(),
    )
)
```

```
shape: (2, 1)
| mode   |
| ---    |
| i64    |
| 60     |
| 33     |
```

第三，方法 `Expr.reshape()` 可以如下应用：

```
(
    pl.DataFrame({"x": numbers})
    .select(
        reshape=pl.col("x").reshape((3, 3)),
    )
)
```

```
shape: (3, 1)

| reshape       |
| ---           |
| list[i64]     |
| ---           |
| [33, 33, 27]  |
| [33, 60, 60]  |
| [60, 33, 60]  |
```

元素总数需要保持不变。例如，无法将其重塑为5行，其中最后一行是一个包含一个元素的 `pl.List`。

第四，方法 `Expr.rle()` 可以如下应用：

```
(
    pl.DataFrame({"x": numbers})
    .select(
        rle=pl.col("x").rle(),
    )
)
```

```
shape: (6, 1)
| rle       
| ---       
| struct[2] 
|-----------
| {2,33}    
| {1,27}    
| {1,33}    
| {3,60}    
| {1,33}    
| {1,60}    
```

与本章前面讨论的 `Expr.rle_id()` 进行比较。

最后，方法 `Expr.search_sorted()` 可以如下应用：

```
(
    pl.DataFrame({"x": numbers})
    .select(
        rle=pl.col("x").sort().search_sorted(42)
    )
)
```

```
shape: (1, 1)
| rle   |
| ---   |
| u32   |
| 5     |
```

方法 `Expr.search_sorted()` 可能对已排序的Series最有用。

## 扩展Series长度的操作

只有两种操作可以扩展Series的长度（参见[表6-20](Table 6-20)）。

表6-20. 两种扩展Series长度的操作

| 方法 | 描述 |
|---|---|
| `Expr.explode()` | 展开列表表达式。 |
| `Expr.extend_constant(...)` | 用一个常量值扩展Series。 |

下面，我们使用方法 `Expr.explode()` 将一个列表Series转换为常规的扁平Series：

```
(
    pl.DataFrame({
        "x": [["a", "b"], ["c", "d"]],
    })
    .select(
        explode=pl.col("x").explode()
    )
)
```

```
shape: (4, 1)
| explode
| ---
| str
```

![](img/6f4cb062d269016fd43a971713922181_269_0.png)

我们在本章开头演示了方法 `Expr.extend_constant()`。

### 结论

在本章中，你学习了许多不同的方法来通过附加操作继续表达式。这些操作是根据它们构建的Series的长度来组织的。在下一章中，你将学习如何组合表达式。

从技术上讲，方法 `Expr.qcut()` 不是逐元素操作，因为分位数是基于整个Series的。在这种情况下，我们认为最好将其与其近亲 `Expr.cut()` 放在一起。

# 第7章. 组合表达式

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早形式中获取内容——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第10章。请注意，GitHub仓库将在稍后激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中缺少材料，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

既然你已经理解了表达式的基础知识，并了解了各种继续它们的方法，现在是时候学习如何组合它们了。

每当你要构建的Series基于多个值或列时，就需要组合表达式。这种情况发生的频率可能比你想象的要高：例如，当你想计算两个浮点列之间的比率、基于多个条件过滤行，或者将多个字符串列连接成一个时。

事实上，你在前面的章节中已经多次组合过表达式。让我们看一个来自[第5章](Chapter 5)的例子来刷新你的记忆：

```
python
fruit = pl.read_csv("data/fruit.csv")
fruit.filter(pl.col("is_round") & (pl.col("weight") > 1000))
```

shape: (2, 5)

| name | weight | color | is_round | origin |
| --- | --- | --- | --- | --- |
| str | i64 | str | bool | str |
| Cantaloupe | 2500 | orange | true | Africa |
| Watermelon | 5000 | green | true | Africa |

这段代码分两步将两个现有列（`is_round` 和 `weight`）和一个值（`1000`）组合成一个表达式。然后 `df.filter()` 方法使用此表达式来过滤行。

由于括号的组织方式，比较运算符大于（`>`）将 `weight` 列和值1000组合起来。当值较大时，它产生布尔值 `True`。其次，布尔AND运算符（`&`）将 `is_round` 列和第一步构建的Series组合起来。只有当两者都为 `True` 时，输出才为 `True`。`df.filter()` 方法将 `True` 解释为“保留此行”。

这仅仅是Polars中组合表达式的冰山一角。在本章中，你将了解内联运算符和方法链之间的区别。你还将学习如何组合表达式：

- 通过算术运算，如加法和乘法
- 通过比较，如大于和等于
- 使用布尔代数，如合取和否定
- 通过位运算，如AND和XOR
- 使用各种模块级函数

## 内联运算符与方法

在前两章中，你使用方法链来继续表达式。要组合表达式，你通常可以使用内联运算符而不是方法链。两种方法产生相同的结果，如[图7-1](Figure 7-1)所示。

**注意**

虽然每个内联运算符都有一个对应的 `Expr` 方法，但并非每个用于组合表达式的方法（或函数）都有对应的内联运算符。例如 `Expr.dot()` 方法和 `pl.concat_list()` 函数。

为了在代码中说明这一点，以下代码片段使用两种方式对两列 `i` 和 `j` 进行乘法运算：

```
(
    pl.DataFrame({
        "i": [6, 0, 2, 2.5],
        "j": [7, 1, 2, 3]
    })
    .with_columns(
        (pl.col("i") * pl.col("j")).alias("*"),
        pl.col("i").mul(pl.col("j")).alias("Expr.mul()")
    )
)
```

```
shape: (4, 4)

| i | j | * | Expr.mul() |
|---|---|---|---|
| f64 | i64 | f64 | f64 |
| 6.0 | 7 | 42.0 | 42.0 |
| 0.0 | 1 | 0.0 | 0.0 |
| 2.0 | 2 | 4.0 | 4.0 |
| 2.5 | 3 | 7.5 | 7.5 |
```

正如预期的那样，两种方式产生了相同的结果。我们认为，内联运算符周围的空格清楚地表明你正在将两个表达式组合成一个新的表达式。因此，我们通常建议你使用对应的内联运算符（如果存在的话）。但请注意，使用内联运算符时，你需要将新表达式用括号括起来，以便继续调用其他方法。

关于表达式乘法就讲到这里。现在让我们看看其他一些算术运算。

### 算术运算

算术运算是任何数据相关任务的基石。你可以使用表达式和 Python 值进行算术运算。

这里有一个关于水果的例子，它将 `weight` 列（一个表达式）除以 `1000`（一个 Python 整数）：

```
fruit.select(
    pl.col("name"),
    (pl.col("weight") / 1000)
)
```

```
shape: (10, 2)
| name         | weight |
| ---          | ---    |
| str          | f64    |
|--------------|--------|
| Avocado      | 0.2    |
| Banana       | 0.12   |
| Blueberry    | 0.001  |
| Cantaloupe   | 2.5    |
| Cranberry    | 0.002  |
| Elderberry   | 0.001  |
| Orange       | 0.13   |
| Papaya       | 1.0    |
| Peach        | 0.15   |
| Watermelon   | 5.0    |
```

表 7-1 列出了 Polars 中用于执行算术运算的所有内联运算符和方法。

表 7-1. 用于执行算术运算的内联运算符及其对应方法

| 内联运算符 | 方法 | 描述 |
|---|---|---|
| + | Expr.add(...) | 加法 |
| - | Expr.sub(...) | 减法 |
| * | Expr.mul(...) | 乘法 |
| / | Expr.truediv(...) | 除法 |
| // | Expr.floordiv(...) | 整除 |
| ** | Expr.pow(...) | 幂运算 |
| % | Expr.mod(...) | 取模 |
| N/A | Expr.dot(...) | 点积 |

以下代码片段演示了如何在两个整数列（`i` 和 `j`）上使用这些内联运算符。Polars 会在需要时自动创建浮点列。由于 `Expr.dot()` 方法没有对应的内联运算符，我们使用该方法。

```
pl.Config(float_precision=2, tbl_cell_numeric_alignment="right")
(
    pl.DataFrame({
        "i": [0, 2, 2, -2, -2],
        "j": [1, 2, 3, 4, -5]
    })
    .with_columns(
        (pl.col("i") + pl.col("j")).alias("i + j"),
        (pl.col("i") - pl.col("j")).alias("i - j"),
        (pl.col("i") * pl.col("j")).alias("i * j"),
        (pl.col("i") / pl.col("j")).alias("i / j"),
        (pl.col("i") // pl.col("j")).alias("i // j"),
        (pl.col("i") ** pl.col("j")).alias("i ** j"),
        (pl.col("j") % 2).alias("j % 2"),
        pl.col("i").dot(pl.col("j")).alias("i · j"),
    )
)
```

```
shape: (5, 10)

| i | j | i + j | i - j | i * j | i / j | i // j | i ** j | j % 2 | i · j |
|---|---|---|---|---|---|---|---|---|---|
|i64|i64|i64|i64|i64|f64|i64|i64|i64|i64|
|0|1|1|-1|0|0.00|0|1|1|0|
|2|2|4|0|4|1.00|2|4|0|4|
|2|3|5|-1|6|0.67|0|8|1|6|
|-2|4|2|-6|-8|-0.50|-1|16|0|-8|
|-2|-5|-7|3|10|0.40|0|32|1|10|
```

1. 我们临时更改了这两个显示设置，以便将这个宽 DataFrame 放在页面上。
2. 取模运算符（%）接受第二个表达式，就像其他算术运算一样。
3. 由于点积没有对应的内联运算符，我们在列名中使用了一个点字符（·）。点积也是这里唯一使用整列而不是元素进行的操作；这就是为什么最后一列包含相同的值（即 12）五次。

### 比较运算

*这些实验中哪些产生了显著结果？90 年代发行的哪些电影 IMDB 评分在 8.7 或更高？这些电压是否在允许范围内？* 这些都是涉及比较值的数据相关问题。

在 Polars 中比较值与在 Python 中非常相似，只是它们不能链式调用（如下所述）。

```
pl.select(pl.lit("a") > pl.lit("b"))
```

```
shape: (1, 1)
┌─────────┐
│ literal │
│ ---     │
│ bool    │
╞═════════╡
│ false   │
└─────────┘
```

你很可能会比较两个数值列（例如 `pl.Int8` 和 `pl.Float64`）。你也可以比较字符串和时间数据类型（包括 `pl.Date`、`pl.DateTime`、`pl.Duration` 和 `pl.Time`）。

比较总是构造一个布尔 Series。这个 Series 可以作为列添加到 DataFrame 中，但更常用于过滤行，使用 `df.filter()`，或在条件表达式中使用 `pl.when()`。

这是一个使用 DataFrame `fruit` 的例子，它使用大于或等于运算符（`>=`）将 `weight` 列与值 `1000` 进行比较。构造的布尔 Series 用于过滤行。

```
(
    fruit.select(
        pl.col("name"),
        pl.col("weight"),
    )
    .filter(pl.col("weight") >= 1000)
)
```

```
shape: (3, 2)
| name       | weight |
| ---        | ---    |
| str        | i64    |
|------------|--------|
| Cantaloupe | 2500   |
| Papaya     | 1000   |
| Watermelon | 5000   |
```

表 7-2 列出了 Polars 中用于执行比较的所有内联运算符和方法。

表 7-2. 用于执行比较的内联运算符及其方法

| 内联运算符 | 方法 | 描述 |
|---|---|---|
| < | Expr.lt(...) | 小于 |
| <= | Expr.le(...) | 小于或等于 |
| == | Expr.eq(...) | 等于 |
| >= | Expr.ge(...) | 大于或等于 |
| > | Expr.gt(...) | 大于 |
| != | Expr.ne(...) | 不等于 |

#### 链式比较

在 Python 本身中，你可以链式使用表 7-2 中列出的内联运算符。考虑以下示例，它使用两次小于运算符（<）来测试 x 的值是否在 3 和 5 之间：

```
x = 4
3 < x < 5
```

```
True
```

然而，在 Polars 中，如果你这样做会得到一个错误：

```
pl.select(pl.lit(3) < pl.lit(x) < pl.lit(5))
```

```
TypeError: the truth value of an Expr is ambiguous

You probably got here by using a Python standard
instead of the native expressions API.
Here are some things you might want to try:
- instead of `pl.col('a') and pl.col('b')`, use `pl.col('a') & pl.col('b')`
- instead of `pl.col('a') in [y, z]`, use `pl.col('a').is_in([y, z])`
- instead of `max(pl.col('a'), pl.col('b'))`, use `pl.max(pl.col('a'), pl.col('b'))`
```

一个解决方案是执行两个单独的比较，然后使用 AND（&）运算符将它们组合起来：

```
pl.select((pl.lit(3) < pl.lit(x)) & (pl.lit(x) < pl.lit(5)))
```

```
True
```

你将在下一节中了解更多关于 AND（&）运算符的知识，届时我们将讨论使用布尔代数组合表达式。另一个解决方案，在这个特定情况下，是使用 `Expr.is_between()` 方法：

```
pl.select(pl.lit(x).is_between(3, 5)).item()
```

```
True
```

让我们对两个数值列 `a` 和 `b` 应用几个比较运算符：

```
(
    pl.DataFrame({
        "a": [-273.15, 0, 42, 100],
        "b": [1.4142, 2.7183, 42, 3.1415]
    })
    .with_columns(
        (pl.col("a") == pl.col("b")).alias("a == b"),
        (pl.col("a") <= pl.col("b")).alias("a <= b"),
        (pl.all() > 0).name.suffix(" > 0"),
        ((pl.col("b") - pl.lit(2).sqrt()).abs() < 1).alias("|b - sqrt(2)| < 1"),
        ((1 < pl.col("b")) & (pl.col("b") < 3)).alias("1 < b < 3")
    )
)
```

```
shape: (4, 8)
| a        | b      | a == b | a <= b | a > 0  | b > 0  | |b - sqrt(2)| < 1 | 1 < b < 3 |
| ---      | ---    | ---    | ---    | ---    | ---    | ---              | ---         |
| f64      | f64    | bool   | bool   | bool   | bool   | bool             | bool        |
| -273.15  | 1.4142 | false  | true   | false  | true   | true             | true        |
| 0.0      | 2.7183 | false  | true   | false  | true   | false            | true        |
| 42.0     | 42.0   | true   | true   | true   | true   | false            | false       |
| 100.0    | 3.1415 | false  | false  | true   | true   | false            | true        |
```

ℹ️ 这里我们同时使用了算术和比较来组合表达式。

以下代码片段演示了更多不同数据类型之间的比较。其中两种是不允许的：字符串包含数字和带时间的日期时间。

```
pl.select(
    bool_num=pl.lit(True) > 0,
    time_time=pl.time(23, 58) > pl.time(0, 0),
    datetime_date=pl.datetime(1969, 7, 21, 2, 56),
    str_num=pl.lit("5") < pl.lit(3).cast(pl.String),
    datetime_time=pl.datetime(1999, 1, 1).dt.time()
).transpose(include_header=True,
            header_name="comparison",
            column_names=["allowed"])
```

```
shape: (5, 2)

| comparison | allowed |
| --- | --- |
| str | bool |
| bool_num | true |
| time_time | true |
| datetime_date | true |
| str_num | false |
| datetime_time | false |
```

你不能比较字符串和数字。一个解决方案是先使用 `Expr.cast(pl.String)` 将数字转换为字符串。

2. 你也不能比较日期时间和时间。一个解决方案是先使用 `Expr.dt.time()` 方法从日期时间中提取时间部分。

### 布尔代数运算

在上一节中，我们组合了两个比较表达式来检查 `x` 的值是否在两个值之间。让我们再次使用那个例子，但将 `x` 的值设置为 `7`。我们还将两个比较表达式赋值给两个变量 `p` 和 `q`。

```
x = 7
p = pl.lit(3) < pl.lit(x)  # True
q = pl.lit(x) < pl.lit(5)  # False
pl.select(p & q).item()
```

```
False
```

我们使用布尔运算符 AND (`&`) 组合表达式 `p` 和 `q`，当且仅当 `p` 和 `q` 都为 True 时，结果才为 `True`。由于本例中 `q` 为 False，因此结果为 False。这种布尔运算称为*合取*。

合取是布尔代数的三种基本运算之一：*合取* (`&`)、*析取* (`|`) 和*否定* (`~`)。¹ 通过这三种基本运算，你可以创建任何*二级*布尔运算。

Polars 提供了一种二级运算：“异或” (`^`)。表 7-3 列出了四种布尔运算及其内联运算符和方法。

表 7-3. 执行布尔运算的内联运算符及其对应方法

| 运算 | 内联运算符 | 方法 | 描述 |
| :--- | :--- | :--- | :--- |
| 合取 | & | `Expr.and_(...)` | 逻辑与 |
| 析取 | \| | `Expr.or_(...)` | 逻辑或 |
| 否定 | ~ | `Expr.not_()` | 逻辑非 |
| 异或 | ^ | `Expr.xor(...)` | 逻辑异或 |

### 丑陋的下划线

在 Python 本身中，`and`、`or` 和 `not` 是保留关键字。这就是为什么表 7-3 中列出的前三个方法末尾有下划线 (`_`)。它们很丑陋，但你很可能无论如何都会使用相应的内联运算符 (`&`、`|` 和 `~`)。

合取运算仅在两个表达式都为 `True` 时才产生 `True`。以下代码片段对 `p` 和 `q` 的所有可能组合应用了六种布尔运算（表 7-3 中列出的四种和两种额外的运算² NAND 和 NOR）。输出被称为*真值表*。

```
(
    pl.DataFrame({
        "p": [True, True, False, False],
        "q": [True, False, True, False]
    })
    .with_columns(
        (pl.col("p") & pl.col("q")).alias("p & q"),
        (pl.col("p") | pl.col("q")).alias("p | q"),
        (~pl.col("p")).alias("~p"),
        (pl.col("p") ^ pl.col("q")).alias("p ^ q"),
        (~(pl.col("p") & pl.col("q"))).alias("p NAND q"),
        ((pl.col("p").or_(pl.col("q"))).not_()).alias("p NOR q")
    )
)
```

```
shape: (4, 8)
| p     | q     | p & q | p | q | ~p    | p ^ q |
| ---   | ---   | ---   | --- | --- | ---   | ---   |
| bool  | bool  | bool  | bool| bool| bool  | bool  |
| true  | true  | true  | true| false| false |
| true  | false | false | true| false| true  |
| false | true  | false | true| true | true  |
| false | false | false | false| true | false |
```

1. NAND（非与）运算符不是 Polars 的一部分，但可以通过组合 NOT (`~`) 和 AND (`&`) 运算符来模拟。
2. NOR（非或）运算符也是如此。这里我们使用了一种替代语法，使用方法而不是内联运算符。

能够通过这些布尔运算组合布尔表达式，使你能够表达表达式之间的复杂关系。在下一节中，我们将把相同的方法和内联运算应用于整数而不是布尔值。

### 位运算

你也可以将 AND (`&`)、OR (`|`)、XOR (`^`) 和 NOT (`~`) 运算符应用于整数。在这种情况下，这些运算符执行位运算。³

这是一个将位或运算符 (`|`) 应用于值 10 和 34 的示例，逻辑上⁴ 得到 42：

```
pl.select(pl.lit(10) | pl.lit(34)).item()
```

```
42
```

在底层，Polars 将 OR 运算符应用于构成数字 10 和 34 的每一对位。当至少一个输入位为 1 时，输出位为 1：

```
00001010 (十进制 10)
OR 00100010 (十进制 34)
= 00101010 (十进制 42)
```

所以 `10 | 34` 是 42，因为在 10 或 34 中，从右数第二、第四和第六位都是 1。你可以将这些位视为一系列布尔值——逻辑是相同的。

表 7-4 列出了四种位运算及其内联运算符和方法。

表 7-4. 执行位运算的内联运算符及其方法。

| 内联运算符 | 方法 | 描述 |
| :--- | :--- | :--- |
| & | `Expr.and_(...)` | 按位与 |
| \| | `Expr.or_(...)` | 按位或 |
| ~ | `Expr.not_(...)` | 按位非 |
| ^ | `Expr.xor(...)` | 按位异或 |

以下代码片段将表 7-4 中列出的位运算应用于几个整数：

```
bits = (
    pl.DataFrame({
        "x": [1, 1, 0, 0, 7, 10],
        "y": [1, 0, 1, 0, 2, 34]
    }, schema={"x": pl.UInt8, "y": pl.UInt8})
    .with_columns(
        (pl.col("x") & pl.col("y")).alias("x & y"),
        (pl.col("x") | pl.col("y")).alias("x | y"),
        (~pl.col("x")).alias("~x"),
        (pl.col("x") ^ pl.col("y")).alias("x ^ y")
    )
)
```

```
bits
```

```
shape: (6, 6)

| x | y | x & y | x | y | ~x | x ^ y |
| --- | --- | --- | --- | --- | --- |
| u8 | u8 | u8 | u8 | u8 | u8 |
| 1 | 1 | 1 | 1 | 254 | 0 |
| 1 | 0 | 0 | 1 | 254 | 1 |
| 0 | 1 | 0 | 1 | 255 | 1 |
| 0 | 0 | 0 | 0 | 255 | 0 |
| 7 | 2 | 2 | 7 | 248 | 5 |
| 10 | 34 | 2 | 42 | 245 | 40 |
```

我们使用 8 位无符号整数 (`pl.UInt8`)，以便于在位级别上推理运算。你可以将位运算符应用于任何整数类型。

让我们看看这些整数的二进制字符串表示，以了解每个运算符的工作原理：

```
bits.select(pl.all().map_elements("{0:08b}".format))
```

```
MapWithoutReturnDtypeWarning: Calling `map_elements` without specifying `return_dtype` can lead to unpredictable results. Specify `return_dtype` to silence this warning.
shape: (6, 6)
```

| x | y | x & y | x | y | ~x |
|---|---|---|---|---|---|
| str | str | str | str | str |
| 00000001 | 00000001 | 00000001 | 00000001 | 11111110 |
| 00000001 | 00000000 | 00000000 | 00000001 | 11111110 |
| 00000000 | 00000001 | 00000000 | 00000001 | 11111111 |
| 00000000 | 00000000 | 00000000 | 00000000 | 11111111 |
| 00000111 | 00000010 | 00000010 | 00000111 | 11111000 |
| 00001010 | 00100010 | 00000010 | 00101010 | 11110101 |

### 一和零

当你使用一和零来表示布尔值时，这些运算符的结果与它们是布尔值时相同，除了 NOT 运算符。`True` 的反是 `False`，而 `1` 的反是 `254`（而不是 `0`），因为最左边的 7 位加起来是 254（128 + 64 + 32 + 16 + 8 + 4 + 2 = 254）。我们建议在表达式或列只能取两个值时使用布尔值。

### 使用函数

表 7-5 列出了所有将现有表达式组合成单个表达式的模块级函数。

表 7-5. 组合表达式的模块级函数

| 函数 | 描述 |
| :--- | :--- |
| `pl.all_horizontal(...)` | 水平计算各列的按位与。 |
| `pl.any_horizontal(...)` | 水平计算各列的按位或。 |
| `pl.arctan2(...)` | 计算双参数反正切（弧度）。 |
| `pl.arctan2d(...)` | 计算双参数反正切（度）。 |
| `pl.arg_sort_by(...)` | 返回将对列进行排序的行索引。 |
| `pl.arg_where(...)` | 返回条件求值为 True 的索引。 |
| `pl.coalesce(...)` | 从左到右折叠列，保留第一个非空值。 |
| `pl.concat_list(...)` | 水平连接列到单个列表列。 |
| `pl.concat_str(...)` | 水平连接列到单个字符串列。 |

### 函数 | 描述
--- | ---
`pl.corr(...)` | 计算两列之间的皮尔逊或斯皮尔曼等级相关系数。
`pl.cov(...)` | 计算两列/表达式之间的协方差。
`pl.cum_fold(...)` | 使用左折叠方式，跨列进行水平累积折叠。
`pl.cum_reduce(...)` | 使用左折叠方式，跨列进行水平累积归约。
`pl.cum_sum_horizontal(...)` | 跨列水平累积求和所有值。
`pl.fold(...)` | 使用左折叠方式，跨多列水平/按行累积。
`pl.format(...)` | 将表达式格式化为字符串。
`pl.map_batches(...)` | 对多列/表达式应用自定义函数映射。
`pl.max_horizontal(...)` | 获取跨列水平方向的最大值。
`pl.min_horizontal(...)` | 获取跨列水平方向的最小值。
`pl.reduce(...)` | 使用左折叠方式，跨多列水平/按行累积。
`pl.rolling_corr(...)` | 计算两列/表达式之间的滚动相关系数。
`pl.rolling_cov(...)` | 计算两列/表达式之间的滚动协方差。
`pl.struct(...)` | 将列收集到一个结构体列中。
`pl.sum_horizontal(...)` | 跨列水平求和所有值。
`pl.when(...)` | 启动一个 when-then-otherwise 表达式。

我们无法详细讨论所有函数，但这里有几个值得注意的例子。

首先是两个将多个表达式的值组合成一个结构体的函数。函数 `pl.concat_list()` 和 `pl.struct()` 分别创建一个列表和一个结构体。

```
scientists = pl.DataFrame({
    'first_name': ['George', 'Grace', 'John', 'Kurt', 'Ada'],
    'last_name': ['Boole', 'Hopper', 'Tukey', 'Gödel', 'Lovelace'],
    'country': ['England', 'United States', 'United States', 'Austria-Hungary', 'England']
})
scientists
```

shape: (5, 3)

| first_name | last_name | country |
| --- | --- | --- |
| str | str | str |
| George | Boole | England |
| Grace | Hopper | United States |
| John | Tukey | United States |
| Kurt | Gödel | Austria-Hungary |
| Ada | Lovelace | England |

```
scientists.select(
    pl.concat_list(pl.col("^*_name$")).alias("concat_list"),
    pl.struct(pl.all()).alias("struct")
)
```

shape: (5, 2)

| concat_list | struct |
| --- | --- |
| list[str] | struct[3] |
| ["George", "Boole"] | {"George","Boole","England"} |
| ["Grace", "Hopper"] | {"Grace","Hopper","United States"} |
| ["John", "Tukey"] | {"John","Tukey","United States"} |
| ["Kurt", "Gödel"] | {"Kurt","Gödel","Austria-Hungary"} |
| ["Ada", "Lovelace"] | {"Ada","Lovelace","England"} |

其次，函数 `pl.concat_str()` 和 `pl.format()` 基于多个表达式创建一个字符串。后者在字符串组合方式上提供了更大的灵活性。以下是一个示例：

```
scientists.select(
    pl.concat_str(pl.all(), separator=" ").alias("full_name"),
    pl.format("{}, {} from {}",
    "last_name", "first_name", "country").alias("description")
)
```

shape: (5, 2)

| concat_str | format |
| --- | --- |
| str | str |
| George Boole England | Boole, George from England |
| Grace Hopper United States | Hopper, Grace from United States |
| John Tukey United States | Tukey, John from United States |
| Kurt Gödel Austria-Hungary | Gödel, Kurt from Austria-Hungary |
| Ada Lovelace England | Lovelace, Ada from England |

函数 `pl.all_horizontal()` 和 `pl.any_horizontal()` 类似于对多列使用 AND ( & ) 和 OR ( | ) 运算符。当需要组合很多列而不想全部列出时，这尤其有用。例如：

```
prefs = pl.DataFrame({
    "id": [1, 7, 42, 101, 999],
    "has_pet": [True, False, True, False, True],
    "likes_travel": [False, False, False, False, True],
    "likes_movies": [True, False, True, False, True],
    "likes_books": [False, False, True, True, True]
}).with_columns(
    pl.all_horizontal(pl.exclude("id")).alias("all_horizontal"),
    pl.any_horizontal(pl.exclude("id")).alias("any_horizontal")
)
prefs
```

shape: (5, 7)

| id | has_pet | likes_travel | likes_movies | likes_books | all_horizontal | any_horizontal |
| --- | --- | --- | --- | --- | --- | --- |
| i64 | bool | bool | bool | bool | bool | bool |
| 1 | true | false | true | false | false | true |
| 7 | false | false | false | false | false | false |
| 42 | true | false | true | true | false | true |
| 101 | false | false | false | true | false | true |
| 999 | true | true | true | true | true | true |

相关的函数 `pl.sum_horizontal()`、`pl.max_horizontal()` 和 `pl.min_horizontal()` 分别计算跨列的总和、最大值和最小值。它们适用于布尔列和数值列：

```
prefs.select(
    pl.sum_horizontal(pl.all()).alias("sum"),
    pl.max_horizontal(pl.all()).alias("max"),
    pl.min_horizontal(pl.all()).alias("min"),
)
```

shape: (5, 3)

| sum | max | min |
| --- | --- | --- |
| i64 | i64 | i64 |
| 4 | 1 | 0 |
| 7 | 7 | 0 |
| 46 | 42 | 0 |
| 103 | 101 | 0 |
| 1005 | 999 | 1 |

函数 `pl.when()` 创建一个条件表达式。可以将其视为一个向量化的 `if` 语句。（我们将在第 8 章介绍这个。）以下是一个示例：

```
prefs.select(
    pl.col("id"),
    pl.when(pl.all_horizontal(pl.col("^likes_.*$")))
    .then(pl.lit("Likes everything"))
    .when(pl.any_horizontal(pl.col("^likes_.*$")))
    .then(pl.lit("Likes something"))
    .otherwise(pl.lit("Likes nothing"))
    .alias("likes_what")
)
```

shape: (5, 2)

| id | likes_what |
| --- | --- |
| i64 | str |
| 1 | Likes something |
| 7 | Likes nothing |
| 42 | Likes something |
| 101 | Likes something |
| 999 | Likes everything |

关于其他函数，请参阅在线文档。

### 结论

第三部分《表达式》的第三章也是最后一章到此结束。你现在可以开始、继续和组合表达式了。

因为取反（ ~ ）作用于单个表达式，它并不组合表达式，但我们仍然在这里讨论它。这很合乎逻辑。

NAND 代表 NOT AND。NOR 代表 NOT OR。

位运算可能有点小众，但这毕竟是《权威指南》。

请参阅道格拉斯·亚当斯的《银河系漫游指南》以获得全面的解释。

## 第 8 章 处理特殊数据类型

致早期发布读者的说明

通过早期发布电子书，您可以在书籍的最早期形式中获取内容——即作者在写作过程中的原始未编辑内容——因此您可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 13 章。请注意，GitHub 仓库稍后将激活。

如果您对我们如何改进本书的内容和/或示例有意见，或者您在本章中发现缺失的材料，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

在第 2 章中，我们介绍了 Polars 支持的基本数据类型以及它们如何用于在 DataFrame 中存储信息。然而，某些数据类型值得特别关注。有些数据类型可以执行特殊操作，有些则针对特定用例进行了优化。在 Polars 中，这些特殊数据类型在表达式中有自己的命名空间，这意味着您可以通过 `Expr` 命名空间访问它们的方法和属性。

Polars 中的特殊数据类型包括 `String`、`Categorical` 和 `Enum`；时间数据类型 `Date`、`DateTime`、`Time` 和 `Duration`；以及嵌套数据类型 `Array`、`List` 和 `Struct`。本章将深入探讨这些特殊数据类型及其操作。

### 字符串

*字符串* 是一种用于表示文本的数据类型，由字符、数字或符号的序列组成。字符串的挑战之一是其可变长度。例如，整数是固定长度的：您可以通过将整数的大小加到当前内存地址来计算下一个整数的内存地址。字符串则不然。字符串的长度无法预先知道，因此无法纯粹从数据缓冲区预测下一个字符串的内存地址。这意味着字符串必须以不同于整数的方式存储：连续地存储在数据缓冲区中。*连续内存* 是一个长内存块，其中所有值都连续存储。

视图布局存储了字符串值的几个属性：

- 字节 0 到 3 存储字符串的长度。
- 字节 4 到 7 存储字符串前 4 个字节的副本。这允许“快速路径”或优化，因为这 4 个字节通常决定了字符串的身份或允许快速比较。通常包含进行快速比较所需的信息。

-   字节 8 到 11 存储字符串所在数据缓冲区的索引。
-   字节 12 到 15 存储*偏移量*：字符串在该数据缓冲区中的起始位置。

有了所有这些信息，你就可以直接从数据缓冲区中检索字符串，而无需在内存中进行寻址！

Polars 对长度小于 12 字节的字符串还有另一种优化。在这种情况下，字符串直接存储在视图布局本身中，而不是存储在数据缓冲区中。这被称为*内联*。当字符串长度最多为 12 字节时，它可以存储在长度字段之后的 12 个字节中。这避免了 Polars 必须分配内存并在数据缓冲区中寻址，这两者都是代价高昂的操作。

[图 8-1](Figure 8-1) 展示了这种存储方式的工作原理。Aerosmith 符合内联条件，因此不在数据缓冲区中。“Toots and the Maytals”存储在数据缓冲区中，起始位置在“The Velvet UnderGround”之后的第 22 个位置（第一个位置为 0）。

![](img/6f4cb062d269016fd43a971713922181_308_0.png)

图 8-1. 短字符串和长字符串在内存中的存储方式

#### 方法

既然你已经了解了字符串在物理内存中的存储方式，让我们来看看它们有哪些可用的操作。

##### 转换

[表 8-1](Table 8-1) 中的方法允许你在字符串与不同的数据类型或格式之间进行转换。

表 8-1. 字符串数据类型的转换方法

| 函数或方法 | 描述 |
|---|---|
| `pl.Expr.str.decode(...)` | 使用提供的编码解码一个值。 |
| `pl.Expr.str.encode(...)` | 使用提供的编码编码一个值。 |
| `pl.Expr.str.json_decode(...)` | 将字符串值解析为 JSON。 |
| `pl.Expr.str.json_extract(...)` | 将字符串值解析为 JSON。 |
| `pl.Expr.str.json_path_match(...)` | 使用提供的 JSONPath 表达式提取 JSON 字符串的第一个匹配项。 |
| `pl.Expr.str.strptime(...)` | 将字符串列转换为日期/日期时间/时间列。 |
| `pl.Expr.str.to_date(...)` | 将字符串列转换为日期列。 |
| `pl.Expr.str.to_datetime(...)` | 将字符串列转换为日期时间列。 |
| `pl.Expr.str.to_decimal(...)` | 将 `String` 列转换为 `Decimal` 列。 |
| `pl.Expr.str.to_integer(...)` | 将 `String` 列转换为以基数 <sup>a</sup> 表示的 `Int64` 列。 |
| `pl.Expr.str.to_time(...)` | 将 `String` 列转换为 `Time` 列。 |
| `pl.Expr.str.parse_int(...)` | 从字符串中解析具有基数的整数。 |

<sup>a</sup> *基数*指的是一个数字系统的基数，它指定了该系统使用多少个数字。在将字符串转换为整数的上下文中，基数决定了如何解释字符串中的符号。如果不知道基数，转换可能会产生歧义。例如，“101”根据它是十进制（101）、二进制（5）还是十六进制（272）可以代表不同的值。默认基数是十进制（10）。

#### 描述性和查询方法

[表 8-2](Table 8-2) 中的方法可以返回列中字符串值的属性，或者允许你查询特定的模式。

表 8-2. 字符串数据类型的描述性方法

| 函数或方法 | 描述 |
|---|---|
| `pl.Expr.str.contains(...)` | 检查 `Series` 中的字符串是否包含与正则表达式匹配的子串。 |
| `pl.Expr.str.find(...)` | 返回 `Series` 字符串中与模式匹配的第一个子串的索引。 |
| `pl.Expr.str.len_bytes()` | 返回每个字符串的长度（以字节为单位）。 |
| `pl.Expr.str.len_chars()` | 返回每个字符串的长度（以字符为单位）。 |
| `pl.Expr.str.lengths()` | 返回每个字符串中的字节数。 |
| `pl.Expr.str.n_chars()` | 返回每个字符串的长度（以字符为单位）。 |
| `pl.Expr.str.starts_with(...)` | 检查字符串值是否以某个子串开头。 |

#### 操作

[表 8-3](Table 8-3) 中的方法允许你操作列中的字符串值。

表 8-3. 字符串数据类型的操作方法

| 函数或方法 | 描述 |
|---|---|
| `pl.Expr.str.concat(...)` | 将列中的字符串值垂直连接成单个字符串值。 |
| `pl.Expr.str.contains_any(...)` | 使用 `aho-corasick` 算法查找匹配项。 |
| `pl.Expr.str.count_match(...)` | 计算所有连续的、不重叠的正则表达式匹配。 |
| `pl.Expr.str.count_matches(...)` | 计算所有连续的、不重叠的正则表达式匹配。 |
| `pl.Expr.str.ends_with(...)` | 检查字符串值是否以某个子串结尾。 |
| `pl.Expr.str.explode()` | 返回一个列，其中每个字符串字符占单独一行。 |
| `pl.Expr.str.extract(...)` | 从提供的模式中提取目标捕获组。 |
| `pl.Expr.str.extract_all(...)` | 提取给定正则表达式模式的所有匹配项。 |
| `pl.Expr.str.extract_groups(...)` | 提取给定正则表达式模式的所有捕获组。 |
| `pl.Expr.str.ljust(...)` | 返回在长度为 `length` 的字符串中左对齐的字符串。 |
| `pl.Expr.str.lstrip(...)` | 移除前导字符。 |
| `pl.Expr.str.pad_end(...)` | 在字符串末尾填充，直到达到给定的 `length`。 |
| `pl.Expr.str.pad_start(...)` | 在字符串开头填充，直到达到给定的 `length`。 |
| `pl.Expr.str.replace(...)` | 将第一个匹配的正则表达式/字面子串替换为新的字符串值。 |
| `pl.Expr.str.replace_all(...)` | 将所有匹配的正则表达式/字面子串替换为新的字符串值。 |
| `pl.Expr.str.replace_many(...)` | 使用 `aho-corasick` 算法替换多个匹配项。 |
| `pl.Expr.str.reverse(...)` | 返回顺序反转的字符串值。 |
| `pl.Expr.str.rjust(...)` | 返回在长度为 `length` 的字符串中右对齐的字符串。 |
| `pl.Expr.str.rstrip(...)` | 移除尾随字符。 |
| `pl.Expr.str.slice(...)` | 创建字符串系列字符串值的子切片。 |
| `pl.Expr.str.split(...)` | 按子串分割字符串。 |
| `pl.Expr.str.split_exact(...)` | 使用 n 次分割按子串分割字符串。 |
| `pl.Expr.str.splitn(...)` | 按子串分割字符串，限制最多返回 n 个项目。 |
| `pl.Expr.str.strip_chars(...)` | 移除前导和尾随字符。 |
| `pl.Expr.str.strip_chars_start(...)` | 移除前导字符。 |
| `pl.Expr.str.strip_chars_end(...)` | 移除尾随字符。 |
| `pl.Expr.str.strip_prefix(...)` | 移除前缀。 |
| `pl.Expr.str.strip_suffix(...)` | 移除后缀。 |
| `pl.Expr.str.to_lowercase()` | 将字符串修改为其小写等效形式。 |
| `pl.Expr.str.to_titlecase()` | 将字符串修改为其首字母大写等效形式。 |
| `pl.Expr.str.to_uppercase()` | 将字符串修改为其大写等效形式。 |
| `pl.Expr.str.zfill(...)` | 在字符串开头填充零，直到达到给定长度。 |

#### 示例

让我们深入一些示例。首先，你将创建一个包含一些示例数据的 DataFrame：

```python
import polars as pl

df = pl.DataFrame({
    "raw_text": [
        "  Data Science is amazing ",
        "Data_analysis > Data entry",
        " Python&Polars; Fast",
    ]
})
print(df)
```

```
shape: (3, 1)

| raw_text                  |
| ---                       |
| str                       |
| ------------------------- |
| Data Science is amazing   |
| Data_analysis > Data entry|
| Python&Polars; Fast       |
```

这个示例 DataFrame 展示了 Polars 中一些可用的字符串操作。首先清理字符串：

```python
df = df.with_columns(
    pl.col("raw_text")
    .str.strip_chars() ❶
    .str.to_lowercase() ❷
    .str.replace_all("_", " ") ❸
    .alias("processed_text") ❹
)
print(df)
```

```
shape: (3, 2)

| raw_text | processed_text |
| --- | --- |
| str | str |
| Data Science is amazing | data science is amazing |
| Data_analysis > Data entry | data analysis > data entry |
| Python&Polars; Fast | python&polars; fast |
```

- ❶ `strip_chars()` 方法移除字符串的前导和尾随字符。由于你没有提供要移除的任何字符，它默认为空白字符。
- ❷ 将所有内容转换为小写可以使数据处理更容易，因为这样就不区分大小写了。

### 分类数据类型

`Categorical` 数据类型能高效地编码字符串值列。使用 `String` 数据类型时，即使值相同，所有值也会在物理内存中单独存储。而 `Categorical` 类型则使用字符串缓存。

*字符串缓存*是一个后台字典，它存储该列中所有唯一字符串值及其对应的 `UInt32` 表示。它不存储列中所有值的字符串，而是使用更小的 `int` 表示来实现高效存储。这个 `int` 被称为*物理表示*，而字符串则被称为*词法表示*。

如果一列数据包含大量字符串值但唯一字符串值很少，这就能实现更高效的存储和更快的操作（因为字符串比较开销很大）。分类数据存储分为两部分：字典和索引。

让我们来探索 `Categorical` 数据类型及其方法。首先，你将创建一个包含 `Categorical` 列的 DataFrame。

此外，你还将创建一个包含其物理表示的列。

```python
df1 = pl.DataFrame(
    {"categorical_column": ["value1", "value2", "value3"]},
    schema={"categorical_column": pl.Categorical}
)

print(
    df1.with_columns(
        pl.col("categorical_column")
        .to_physical()
        .alias("categorical_column_physical")
    )
)
```

```
shape: (3, 2)
| categorical_column   | categorical_column_physical   |
| ---                  | ---                           |
| cat                  | u32                           |
| value1               | 0                             |
| value2               | 1                             |
| value3               | 2                             |
```

#### 方法

`Categorical` 数据类型具有以下两个方法：

表 8-4. 分类数据类型的方法

| 函数或方法 | 描述 |
|---|---|
| `Expr.cat.get_categories()` | 获取此数据类型中存储的类别。 |
| `Expr.cat.set_ordering(...)` | 确定此分类序列应如何排序。 |

#### 示例

列中字符串的顺序决定了 `Categorical` 和字典的外观。即使另一个 DataFrame 的列包含相同的唯一字符串，如果顺序不同，`Categorical` 也会不同。这是因为字典的顺序，从而其物理表示（`int`）也不同：

```python
df2 = pl.DataFrame(
    {"categorical_column": ["value4", "value3", "value2", "value1"]},
    schema={"categorical_column": pl.Categorical}
)
```

```python
print(
    df2.with_columns(
        pl.col("categorical_column")
        .to_physical()
        .alias("categorical_column_physical")
    )
)
```

```
shape: (3, 2)

| categorical_column | categorical_column_p... |
| --- | --- |
| cat | u32 |
| value4 | 0 |
| value3 | 1 |
| value2 | 2 |
```

因此，尝试合并两个不同的分类数据会导致 `CategoricalRemappingWarning`：

```python
df1.join(df2, on="categorical_column")
```

```
CategoricalRemappingWarning: Local categoricals have re-encoding is done to perform this merge operation. Use a global string cache or an Enum type if the categories are known.
shape: (2, 1)

| categorical_column |
| --- |
| cat |
| value3 |
| value2 |
```

要合并两个分类数据，你需要通过在相同的字符串缓存下创建它们来使它们的字符串缓存匹配。你可以使用全局字符串缓存来实现这一点。*全局字符串缓存*是一个在所有分类数据之间共享的字符串缓存。这样，所有分类数据都使用同一个字符串缓存，从而防止任何不匹配。全局字符串缓存默认是关闭的，因为对所有分类数据使用相同的字符串缓存会带来性能损失。如果字符串缓存是一个全局对象，那么在访问时需要加锁，导致线程相互等待，从而导致更长的加载时间。

下面的示例展示了如何使用 `StringCache` 上下文管理器在相同的字符串缓存下创建分类数据：

在处理文件名或 URL 时，你可能希望将所有下划线替换为空格。
创建一个包含处理后文本的新列，并为其命名。

现在你有了干净的数据可以处理，让我们开始操作和选择它。

一个常见的操作是切片和分割字符串：

```python
print(
    df.with_columns(
        pl.col("processed_text")
        .str.slice(0, 5) ❶
        .alias("first_5_chars"),
        pl.col("processed_text")
        .str.split(" ") ❷
        .list.get(0) ❸
        .alias("first_word"),
        pl.col("processed_text")
        .str.split(" ")
        .list.get(1) ❹
        .alias("second_word"),
    )
)
```

```
shape: (3, 5)

| raw_text | processed_text | first_5_chars |
| --- | --- | --- |
| str | str | str |
| Data Science is am... | data science is amaz... | data |
| Data_analysis > Data... | data analysis > data... | data |
| Python&Polars; Fast | python&polars ; fast | pytho |
```

- 从 `processed_text` 列的字符串值中，你切片前 5 个字符并将其保存在 `first_5_chars` 列中。
- 你按空格分割 `processed_text` 列中的字符串值。这会创建一个字符串列表，其长度为字符串中空格数量 + 1。
- 你从该字符串列表中获取第一个元素，即第一个单词。
- 你从该字符串列表中获取第二个元素。

你也可以查询字符串以获取一些信息，如下所示：

```python
print(
    df.with_columns(
        pl.col("processed_text")
        .str.len_chars() ❶
        .alias("amount_of_chars"),
        pl.col("processed_text")
        .str.len_bytes() ❷
        .alias("amount_of_bytes"),
        pl.col("processed_text")
        .str.count_matches("a") ❸
        .alias("count_a"),
    )
)
```

```
shape: (3, 5)
| raw_text             | processed_text       | amount_of_chars |
| ---                  | ---                  | ---             |
| str                  | str                  | u32             |
| Data Science is      | data science         | 23              |
| amazing              | is amazing           |                 |
| Data_analysis >      | data analysis        | 26              |
| Data entry           | > data entry         |                 |
| Python&Polars;       | python&polars;       | 19              |
| Fast                 | fast                 |                 |
```

- 计算字符串中的字符数量。
- 计算字符串在内存中占用的字节数。
- 计算字母“a”在字符串中出现的次数。

**提示**
了解 `len_bytes()` 的性能远高于 `len_chars()` 是很有用的。`len_bytes()` 的时间复杂度为 *O(1)*，而 `len_chars()` 的时间复杂度为 *O(n)*。

这里，*O(1)* 和 *O(n)* 是计算机科学中用于描述算法最坏情况时间复杂度的符号。*O(1)* 意味着执行算法所需的时间是恒定的，与输入大小无关。*O(n)* 意味着执行算法所需的时间与输入大小成线性比例。方法的时间复杂度不同，因为字节数可以从视图布局中检索，而字符数必须通过遍历数据缓冲区中的字符串来计算。

在上面的示例中，`len_chars()` 和 `len_bytes()` 的结果相同，因为你处理的是 ASCII 文本。处理非 ASCII 文本时，字节长度将与字符长度不同，因此你可能需要改用 `len_chars()`。

Polars 也支持正则表达式操作。*正则表达式*（regex）是“regular expression”的缩写，是一种定义搜索模式的字符序列。主要用于字符串搜索和操作，正则表达式允许你根据特定模式识别、匹配甚至修改文本，高效地处理复杂的文本任务。下面的示例代码只是查找字符串中的所有标签。

```python
df = pl.DataFrame({
    "post": ["Loving #python and #polars!", "A boomer post without a hashtag"]
})

hashtag_regex = r"#(\w+)" ❶

df.with_columns(
    pl.col("post").str.extract_all(hashtag_regex).alias("hashtags")
)
```

```
shape: (2, 2)

| post | hashtags |
| --- | --- |
| str | list[str] |
| Loving #python and #polars! | ["#python", "#polars"] |
| A boomer post without a hashtag | [] |
```

❶ 你定义了一个匹配标签后跟一个单词的正则表达式模式。这里 `\w` 匹配任何单词字符。*单词字符*是 a-z、A-Z、0-9 的字符，包括 _（下划线）。`+` 表示前一个字符可以出现一次或多次，从而捕获整个单词而不仅仅是第一个字符。

- 你从 `post` 列中提取正则表达式模式的所有匹配项，并将它们保存在 `hashtags` 列中。

使用 `pl.StringCache()` 上下文管理器：
```python
with pl.StringCache():
    df1 = pl.DataFrame(
        {
            "categorical_column": ["value3", "value4"],
            "other": ["a", "b", "c"],
        },
        schema={"categorical_column": pl.Categorical()}
    )
    df2 = pl.DataFrame(
        {
            "categorical_column": ["value2", "value3"],
            "other": ["d", "e", "f"],
        },
        schema={"categorical_column": pl.Categorical()}
    )
```

# 即使在全局字符串缓存的作用域之外，你也可以连接
# 包含 `Categorical` 列的两个数据框。
```python
df1.join(df2, on="categorical_column")
```

shape: (2, 3)

| categorical_column | other | other_right |
| --- | --- | --- |
| cat | str | str |
| value2 | b | d |
| value3 | a | e |

你也可以使用以下方式启用全局字符串缓存：
```python
pl.enable_string_cache()
```

但请注意，这意味着全局字符串缓存将*始终*被使用，与使用上下文管理器相比，这可能是一个次优的解决方案。

要检索 `Categorical` 列包含的唯一类别，请进入 Categorical 命名空间并调用 `.get_categories()`。
```python
df2.select(pl.col("categorical_column").cat.get_categories())
```

shape: (3, 1)

| categorical_column |
| --- |
| str |
| value2 |
| value3 |

最后一个相关属性是列在 `sort()` 中的排序方式。有两个选项：
- 物理排序（默认）：使用物理（`int`）表示进行排序。
- 字典排序：使用字符串值进行排序。

你可以在创建 Categorical 数据类型时设置这些选项。可以通过将 Categorical 转换为另一种变体来切换。

首先，准备其中一个数据框：
```python
sorting_comparison_df = (
    df2
    .select(
        pl.col("categorical_column")
        .alias("categorical_lexical")
    )
    .with_columns(
        pl.col("categorical_lexical")
        .to_physical()
        .alias("categorical_physical")
    )
)
print(sorting_comparison_df)
```

shape: (3, 2)

| categorical_lexical | categorical_physical |
| --- | --- |
| cat | u32 |
| value2 | 1 |
| value3 | 0 |
| value4 | 3 |

下面，`Categorical` 列按物理表示排序，这可以在 `categorical_physical` 列中看到：
```python
print(
    sorting_comparison_df
    .with_columns(
        pl.col("categorical_lexical")
        .cast(pl.Categorical("physical"))  # The
    )
    .sort(by="categorical_lexical")
)
```

shape: (3, 2)

| categorical_lexical | categorical_physical |
| --- | --- |
| cat | u32 |
| value3 | 0 |
| value2 | 1 |
| value4 | 3 |

这里按字典表示排序，这可以在 `categorical_column` 列中看到：
```python
print(
    sorting_comparison_df
    .with_columns(
        pl.col("categorical_lexical")
        .cast(pl.Categorical("lexical"))
    )
    .sort(by="categorical_lexical")
)
```

shape: (3, 2)

| categorical_lexical | categorical_physical |
| --- | --- |
| cat | u32 |
| value2 | 1 |
| value3 | 0 |
| value4 | 3 |

### 枚举

如果你提前知道列的类别，可以使用 `Enum` 数据类型。此数据类型目前在底层使用 Categorical 数据类型，但未来可能会有自己的实现。
```python
enum_dtype = pl.Enum(["Polar", "Panda", "Brown"])
enum_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"]
)

cat_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"]
)
```

枚举是 Polars 中的一种新数据类型，在撰写本文时还没有自己的命名空间。

### 时间数据

*时间*数据类型是用于处理基于时间的信息的专用格式，例如时间点和时间间隔。这些类型允许进行比较、算术运算和其他特定于时间的操作。

Polars 使用多种数据类型来存储时间数据，如表 8-5 所示。

表 8-5. 时间数据类型

| 数据类型 | 描述 | 示例 | 存储 |
| :--- | :--- | :--- | :--- |
| Date | 表示没有一天中时间的日历日期。 | 生日 | `int32`，表示自 UNIX 纪元（1970-01-01）以来的天数。 |
| Datetime | 表示日历日期以及该日期的一天中的时间。 | 日志中的时间戳 | `int64`，自 Unix 纪元以来，可以具有不同的单位，如 ns、us、ms。 |
| Duration | 表示时间间隔，即两个时间点之间的差值。它类似于 Python 中的 `timedelta`。 | 两个事件之间经过的时间 | `int64`，在减去 Date/Datetime 时创建。 |
| `Time` | 仅关注一天中的时间。 | 每日任务的调度。 | `int64`，表示自午夜以来的纳秒数。 |

#### 方法

`Temporal` 数据命名空间有多种用于转换、描述和操作数据的方法。

##### 转换

以下方法允许你将时间数据与其他数据类型或格式相互转换。

表 8-6. 与其他数据类型相互转换的方法。

| 函数或方法 | 描述 |
|---|---|
| `Expr.dt.cast_time_unit(...)` | 将底层数据转换为另一个时间单位。 |
| `Expr.dt.strftime(...)` | 使用给定格式将 Date/Time/Datetime 列转换为 String 列。 |
| `Expr.dt.to_string(...)` | 使用给定格式将 Date/Time/Datetime 列转换为 String 列。 |

##### 描述性

以下方法可以返回时间数据的属性。

表 8-7. 描述时间数据的方法。

| 函数或方法 | 描述 |
|---|---|
| `Expr.dt.base_utc_offset()` | 与 UTC 的基本偏移量。 |
| `Expr.dt.date()` | 从日期（时间）中提取日期。 |
| `Expr.dt.datetime()` | 返回 Datetime。 |
| `Expr.dt.day()` | 从底层 Date 表示中提取日。 |
| `Expr.dt.days()` | 从 Duration 类型中提取总天数。 |
| `Expr.dt.dst_offset()` | 当前生效的额外偏移量（通常由于夏令时）。 |
| `Expr.dt.epoch(...)` | 获取自 Unix 纪元以来经过的时间，以给定的时间单位表示。 |
| `Expr.dt.hour()` | 从底层 DateTime 表示中提取小时。 |
| `Expr.dt.hours()` | 从 Duration 类型中提取总小时数。 |
| `Expr.dt.is_leap_year()` | 确定底层日期的年份是否为闰年。 |
| `Expr.dt.iso_year()` | 从底层 Date 表示中提取 ISO 年份。 |
| `Expr.dt.microsecond()` | 从底层 DateTime 表示中提取微秒。 |
| `Expr.dt.microseconds()` | 从 Duration 类型中提取总微秒数。 |
| `Expr.dt.millisecond()` | 从底层 DateTime 表示中提取毫秒。 |
| `Expr.dt.milliseconds()` | 从 Duration 类型中提取总毫秒数。 |
| `Expr.dt.minute()` | 从底层 DateTime 表示中提取分钟。 |
| `Expr.dt.minutes()` | 从 Duration 类型中提取总分钟数。 |
| `Expr.dt.month()` | 从底层 Date 表示中提取月份。 |
| `Expr.dt.nanosecond()` | 从底层 DateTime 表示中提取纳秒。 |
| `Expr.dt.nanoseconds()` | 从 Duration 类型中提取总纳秒数。 |
| `Expr.dt.ordinal_day()` | 从底层 Date 表示中提取一年中的第几天。 |
| `Expr.dt.quarter()` | 从底层 Date 表示中提取季度。 |
| `Expr.dt.second(...)` | 从底层 DateTime 表示中提取秒。 |
| `Expr.dt.seconds()` | 从 Duration 类型中提取总秒数。 |
| `Expr.dt.time()` | 提取时间。 |
| `Expr.dt.timestamp(...)` | 返回以给定时间单位表示的时间戳。 |
| `Expr.dt.total_days()` | 从 `Duration` 类型中提取总天数。 |
| `Expr.dt.total_hours()` | 从 `Duration` 类型中提取总小时数。 |
| `Expr.dt.total_microseconds()` | 从 `Duration` 类型中提取总微秒数。 |
| `Expr.dt.total_milliseconds()` | 从 `Duration` 类型中提取总毫秒数。 |
| `Expr.dt.total_minutes()` | 从 `Duration` 类型中提取总分钟数。 |
| `Expr.dt.total_nanoseconds()` | 从 `Duration` 类型中提取总纳秒数。 |
| `Expr.dt.total_seconds()` | 从 `Duration` 类型中提取总秒数。 |
| `Expr.dt.year()` | 从底层 `Date` 表示中提取年份。 |

#### 操作

以下方法允许您操作时间数据。

表 8-8. 操作时间数据的方法。

| 函数或方法 | 描述 |
|---|---|
| `Expr.dt.replace_time_zone(...)` | 替换 `Datetime` 类型表达式的时区。 |
| `Expr.dt.combine(...)` | 从现有的 `Date`/`Datetime` 表达式和一个 `Time` 创建一个朴素的 `Datetime`。 |
| `Expr.dt.month_start()` | 向后滚动到当月的第一天。 |
| `Expr.dt.month_end()` | 向前滚动到当月的最后一天。 |
| `Expr.dt.offset_by(...)` | 按相对时间偏移量偏移此日期。 |
| `Expr.dt.round(...)` | 将 `Date`/`DateTime` 范围划分为多个区间。 |
| `Expr.dt.truncate(...)` | 将 `Date`/`DateTime` 范围划分为多个区间。 |
| `Expr.dt.week()` | 从底层的 `Date` 表示中提取周数。 |
| `Expr.dt.weekday()` | 从底层的 `Date` 表示中提取星期几。 |
| `Expr.dt.with_time_unit(...)` | 设置 `DateTime` 或 `Duration` 类型表达式的时间单位。 |
| `Expr.dt.convert_time_zone(...)` | 将 `DateTime` 类型表达式转换为给定的时区。 |

#### 示例

时间序列领域博大精深，我们无法涵盖全部。但是，我们可以介绍一些时间序列分析中更常用的操作，并说明它们在 Polars 中是如何处理的。在接下来的示例中，你将主要处理日期，但我们即将展示的方法也应该适用于其他时间数据类型。

#### 从 CSV 加载

要在 Polars 中开始处理时间数据，首先需要加载它。你可以从 CSV 文件加载时间数据。使用 `read_csv` 方法并将 `try_parse_dates` 参数设置为 `True`：

```
pl.read_csv("data/all_stocks.csv", try_parse_dates=True)
```

```
shape: (18_476, 8)

| symbol | date | open | ... | close |
| --- | --- | --- | --- | --- |
| str | date | f64 | ... | f64 |
| --- | --- | --- | --- | --- |
| ASML | 1999-01-04 | 11.765625 | ... | 12.140625 |
| ASML | 1999-01-05 | 11.859375 | ... | 13.96875 |
| ASML | 1999-01-06 | 14.25 | ... | 16.875 |
| ASML | 1999-01-07 | 14.742188 | ... | 16.85156 |
| ASML | 1999-01-08 | 16.078125 | ... | 15.796875 |
| ... | ... | ... | ... | ... |
| TSM | 2023-06-26 | 102.019997 | ... | 100.110001 |
| TSM | 2023-06-27 | 101.150002 | ... | 102.080002 |
| TSM | 2023-06-28 | 100.5 | ... | 100.919998 |
| TSM | 2023-06-29 | 101.339996 | ... | 100.639999 |
| TSM | 2023-06-30 | 101.400002 | ... | 100.919998 |
```

在这里，你可以通过列标题中的数据类型看到 `date` 列已以正确的格式读取。

#### 与字符串相互转换

或者，要从字符串解析日期，你可以这样做：

```
df = pl.DataFrame({
    "date_str": ["2023-12-31", "2024-02-29"]
})

df = df.with_columns(
    pl.col("date_str").str.strptime(pl.Date, "%Y-%m-%d")
)
print(df)
```

```
shape: (2, 2)
+------------+------------+
| date_str   | date       |
| ---        | ---        |
| str        | date       |
+============+============+
| 2023-12-31 | 2023-12-31 |
| 2024-02-29 | 2024-02-29 |
+------------+------------+
```

如果你想将日期以特定格式写入字符串，你可以这样做：

```
df = df.with_columns(
    pl.col("date").dt.to_string("%d-%m-%Y").alias("formatted_date")
)

print(df)
```

```
shape: (2, 3)
| date_str   | date       | formatted_date |
| ---        | ---        | ---            |
| str        | date       | str            |
|------------|------------|----------------|
| 2023-12-31 | 2023-12-31 | 31-12-2023     |
| 2024-02-29 | 2024-02-29 | 29-02-2024     |
```

在这里，你提供给 `to_string()` 方法的格式是 `%d-%m-%Y`，这意味着日、月、年之间用连字符分隔。格式化选项在 [chrono strftime 文档](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) 中定义，Polars 使用的就是这个库。

#### 生成范围

除了从其他来源加载数据，也可以在 Polars 中直接生成日期范围和日期时间范围：

```
from datetime import date
df = pl.DataFrame(
    {
        "date": pl.date_range(
            start=date(2023,12,31),
            end=date(2024,1,15),
            interval="1w",
            eager=True,
        ),
    }
)
print(df)
```

```
shape: (3, 1)

| date       |
| ---        |
| date       |
|------------|
| 2023-12-31 |
| 2024-01-07 |
| 2024-01-14 |
```

对于 `start` 和 `end` 参数，你可以使用 Python 标准库中的 `datetime.date` 类型。

-   2. `interval` 参数可以设置为一个表示间隔的字符串：例如，“1w”表示一周，“1d”表示一天，“1h”表示一小时，依此类推。

-   3. 将 `eager` 参数设置为 `True` 以将范围作为 Series 对象返回，或设置为 `False` 以返回一个 Expression。由于我们这里使用的是 DataFrame 构造函数，我们不能使用 Expression，因为这会导致 `TypeError: passing Expr objects to the DataFrame constructor is not supported.`。

#### 时区

处理时间数据最令人不快的事情之一就是时区。尤其是夏令时，可能真的很麻烦。因此，协调世界时（UTC）经常在时间序列分析中使用，因为它是一个通用的固定时区。从那里，你可以转换到任何你想要的时区。

在下一个示例中，我们有一个 UTC 格式的数据集，我们想将其转换为阿姆斯特丹的时区：中欧时间（CEST）。

```
df = pl.DataFrame(
    {
        "utc_mixed_offset_data": [
            "2021-03-27T00:00:00+0100",
            "2021-03-28T00:00:00+0100",
            "2021-03-29T00:00:00+0200",
            "2021-03-30T00:00:00+0200",
        ]
    }
)
df = (
    df.with_columns(
        pl.col("utc_mixed_offset_data")
        .str.to_datetime("%Y-%m-%dT%H:%M:%S%z")
        .alias("parsed_data")
    ).with_columns(
        pl.col("parsed_data")
        .dt.convert_time_zone("Europe/Amsterdam")
        .alias("converted_data")
    )
)
print(df)
```

```
shape: (4, 3)
| utc_mixed_offset_data   | parsed_data              |
| ---                     | ---                      |
| str                     | datetime[μs, UTC]        |
| 2021-03-27T00:00:00+0100 | 2021-03-26 23:00:00 |
| 2021-03-28T00:00:00+0100 | 2021-03-27 23:00:00 |
| 2021-03-29T00:00:00+0200 | 2021-03-28 22:00:00 |
| 2021-03-30T00:00:00+0200 | 2021-03-29 22:00:00 |
```

-   1. 我们创建一个 DataFrame，其中包含一个从字符串解析的、具有混合偏移量的日期列。
-   2. 我们使用 `str.to_datetime()` 方法将字符串解析为日期时间。格式字符串中的 `%z` 用于解析时区偏移量。
-   3. 我们使用 `dt.convert_time_zone()` 方法将解析后的日期时间转换为阿姆斯特丹时区。

在生成的 DataFrame 中，你可以看到日期已转换为阿姆斯特丹时区。偏移量已根据中欧时间（CET）和中欧夏令时间（CEST）进行了解析。

在[第 9 章](Chapter 9)中，我们将向你展示如何使用窗口函数、动态分组操作等来汇总和聚合时间数据！

### 列表

有三种方法可以将数据点集合存储在单个列中：使用 `Array`、`List` 或 `Struct`。

`List` 类型可以包含长度可变、值为相同数据类型的列表。

```
PL.LIST != LIST
```

Polars 的 `List` 只存储*相同数据类型*的值，这与 Python 的 `list` 不同，后者可以包含*不同数据类型*的值。在 Polars 中，可以通过使用 `Object` 类型来存储 Python 列表以达到相同的效果，但不建议这样做，因为内容将是序列化 Python 数据的二进制对象。这意味着没有特殊的列表操作，没有通常适用于 Polars 数据类型的优化空间，并且在其上执行的所有函数都必须在 Python 中完成，这比在 Rust 中运行要慢。

列表类型在内存中实现为 Arrow 的*可变大小列表布局*。类似于字符串类型，它有一个连续的数据缓冲区和一个偏移缓冲区，指向数据缓冲区中值的内存位置。

#### 方法

表 8-9. List 类型的方法

| 函数或方法 | 描述 |
|---|---|
| `Expr.list.all()` | 评估列表中的所有布尔值是否均为真。 |
| `Expr.list.any()` | 评估列表中的任意布尔值是否为真。 |
| `Expr.list.drop_nulls()` | 删除列表中的所有空值。 |
| `Expr.list.arg_max()` | 检索每个子列表中最大值的索引。 |
| `Expr.list.arg_min()` | 检索每个子列表中最小值的索引。 |
| `Expr.list.concat(...)` | 以线性时间连接 Series 中的数组。 |
| `Expr.list.contains(...)` | 检查子列表是否包含给定项。 |
| `Expr.list.count_match(...)` | 计算元素产生的值出现的次数。 |
| `Expr.list.count_matches(...)` | 计算元素产生的值出现的次数。 |
| `Expr.list.diff(...)` | 计算每个子列表中移位项之间的第一个离散差值。 |
| `Expr.list.eval(...)` | 对列表的元素运行任何 Polars 表达式。 |
| `Expr.list.explode()` | 返回一个新列，其中每个列表元素占单独一行。 |
| `Expr.list.first()` | 获取子列表的第一个值。 |
| `Expr.list.gather(...)` | 通过多个索引获取子列表。 |
| `Expr.list.get(...)` | 通过索引获取子列表中的值。 |
| `Expr.list.head(...)` | 切片每个子列表的前 n 个值。 |
| `Expr.list.join(...)` | 连接子列表中的所有字符串项，并在它们之间放置分隔符。 |
| `Expr.list.last()` | 获取子列表的最后一个值。 |
| `Expr.list.len()` | 返回每个列表中的元素数量。 |
| `Expr.list.lengths()` | 返回每个列表中的元素数量。 |
| `Expr.list.max()` | 计算数组中列表的最大值。 |
| `Expr.list.mean()` | 计算数组中列表的平均值。 |
| `Expr.list.min()` | 计算数组中列表的最小值。 |
| `Expr.list.reverse()` | 反转列表中的数组。 |
| `Expr.list.sample(...)` | 从该列表中采样。 |
| `Expr.list.set_difference(...)` | 计算此列表中的元素与其他列表中的元素之间的集合差集。 |
| `Expr.list.set_intersection(...)` | 计算此列表中的元素与其他列表中的元素之间的集合交集。 |
| `Expr.list.set_symmetric_difference(...)` | 计算此列表中的元素与其他列表中的元素之间的集合对称差集。 |
| `Expr.list.set_union(...)` | 计算此列表中的元素与其他列表中的元素之间的集合并集。 |
| `Expr.list.shift(...)` | 按给定的索引数量移动列表值。 |
| `Expr.list.slice(...)` | 切片每个子列表。 |
| `Expr.list.sort(...)` | 对此列中的列表进行排序。 |
| `Expr.list.sum()` | 对数组中的所有列表求和。 |
| `Expr.list.tail(...)` | 切片每个子列表的最后 n 个值。 |
| `Expr.list.take(...)` | 通过多个索引获取子列表。 |
| `Expr.list.to_array(...)` | 将 `List` 列转换为具有相同内部数据类型的 `Array` 列。 |
| `Expr.list.to_struct(...)` | 将 `List` 类型的 `Series` 转换为 `Struct` 类型的 `Series`。 |
| `Expr.list.unique(...)` | 获取列表中的唯一/不重复值。 |

#### 示例

让我们向您展示一些可以与 `List` 类型一起使用的方法。

您可以使用 `all` 和 `any` 方法来评估列表中的所有或任意布尔值是否为真：

```
bool_df = pl.DataFrame({
    "values": [[True, True], [False, False, True]]
})
print(
    bool_df
    .with_columns(
        pl.col("values")
        .list.all()
        .alias("all values"),
        pl.col("values")
        .list.any()
        .alias("any values")
    )
)
```

```
shape: (3, 3)
| values             | all values | any values |
| ---                | ---        | ---        |
| list[bool]         | bool       | bool       |
| [true, true]       | true       | true       |
| [false, false, true] | false    | true       |
| [false]            | false      | false      |
```

一个与 `any()` 和 `all()` 结合使用非常强大的方法是 `eval` 方法。此方法允许您对列表的元素运行任何 Polars 表达式。在下面的示例中，我们将使用 `eval` 方法将列表元素乘以 10：

```
df = pl.DataFrame({
    "values": [[10, 20], [30, 40, 50], [60]]
})
print(
    df
    .with_columns(
        pl.col("values")
        .list.eval(
            pl.element() > 40, ❶
            parallel=True, ❷
        )
        .alias("values > 40")
    )
    .with_columns( ❸
        pl.col("values > 40")
        .list.all() ❹
        .alias("all values > 40")
    )
)
```

```
shape: (3, 3)
| values       | values > 40   | all values > 40 |
| ---          | ---           | ---             |
| list[i64]    | list[bool]    | bool            |
| [10, 20]     | [false, false]| false           |
| [30, 40, 50] | [false, false, true] | false |
| [60] | [true] | true |
```

1. `element()` 方法用于访问列表的元素。
2. 由于 `parallel` 参数设置为 `True`，`eval()` 方法将并行运行表达式。此功能默认关闭，但如果运行的表达式允许并行处理，则可以显著加快计算速度。
3. 为了确保在 `with_columns()` 内进行并行处理，对新创建列的任何进一步修改都需要单独的后续 `with_columns()` 调用。
4. `all()` 方法用于评估列表中的所有布尔值是否均为真。

您可以使用 `explode` 方法将列表解包为单独的行：

```
df.explode("values")
```

```
shape: (6, 1)
| values |
```

![](img/6f4cb062d269016fd43a971713922181_363_0.png)

### Array

`Array` 类型可以保存具有相同数据类型值的固定长度数组。它类似于 Numpy 的 `ndarray` 类型。`Array` 类型在内存中由 Arrow 的固定大小列表布局实现。对于此类型，数据缓冲区也是连续的，就像 `List` 一样，但不需要偏移缓冲区，因为长度是恒定的。这使得该类型在内存使用和性能上更高效，因为加载相关数据所需的查找次数更少。

#### 方法

`Array` 类型具有多种用于转换、描述和操作数据的方法。

表 8-10. Array 类型的方法

| 函数或方法 | 描述 |
|---|---|
| `Expr.arr.max()` | 计算子数组的最大值。 |
| `Expr.arr.min()` | 计算子数组的最小值。 |
| `Expr.arr.median()` | 计算子数组值的中位数。 |
| `Expr.arr.sum()` | 计算子数组的和值。 |
| `Expr.arr.std(...)` | 计算子数组值的标准差。 |
| `Expr.arr.to_list()` | 将 `Array` 列转换为具有相同内部数据类型的 `List` 列。 |
| `Expr.arr.unique(...)` | 获取数组中的唯一/不重复值。 |
| `Expr.arr.var(...)` | 计算子数组值的方差。 |
| `Expr.arr.all()` | 评估每个子数组的所有布尔值是否均为真。 |
| `Expr.arr.any()` | 评估每个子数组的任意布尔值是否为真。 |
| `Expr.arr.sort(...)` | 对此列中的数组进行排序。 |
| `Expr.arr.reverse()` | 反转此列中的数组。 |
| `Expr.arr.arg_min()` | 检索每个子数组中最小值的索引。 |
| `Expr.arr.arg_max()` | 检索每个子数组中最大值的索引。 |
| `Expr.arr.get(...)` | 通过索引获取子数组中的值。 |
| `Expr.arr.first()` | 获取子数组的第一个值。 |
| `Expr.arr.last()` | 获取子数组的最后一个值。 |
| `Expr.arr.join(...)` | 连接子数组中的所有字符串项，并在它们之间放置分隔符。 |

#### 数组

| 函数或方法 | 描述 |
|---|---|
| `Expr.arr.explode()` | 返回一个新列，其中每个数组元素都单独占一行。 |
| `Expr.arr.contains(...)` | 检查子数组是否包含给定项。 |
| `Expr.arr.count_matches(...)` | 计算元素产生的值出现的次数。 |
| `Expr.arr.to_struct(...)` | 将类型为 `Array` 的 `Series` 转换为类型为 `Struct` 的 `Series`。 |
| `Expr.arr.shift(...)` | 将数组值按给定的索引数进行移位。 |

#### 示例

为了展示 `Array` 类型，我们创建一个包含 `Array` 列的 DataFrame。在下面的示例中，你将创建一个包含 `Array` 列的 DataFrame，该列包含表示不同地点温度的整数数组：

```python
df = pl.DataFrame([
    pl.Series(
        "location",
        ["Paris", "Amsterdam", "Barcelona"],
        dtype=pl.String
    ),
    pl.Series(
        "temperatures",
        [
            [23, 27, 21, 22, 24, 23, 22],
            [17, 19, 15, 22, 18, 20, 21],
            [30, 32, 28, 29, 34, 33, 31]
        ],
        dtype=pl.Array(pl.Int64, width=7),
    ),
])
print(df)
```

```
shape: (3, 2)

| location | temperatures |
| --- | --- |
| str | array[i64, 7] |
| Paris | [23, 27, ... 22] |
| Amsterdam | [17, 19, ... 21] |
| Barcelona | [30, 32, ... 31] |
```

`Array` 类型可用的一些方法包括 `median`、`max` 和 `arg_max`。

```python
print(
    df
    .with_columns(
        pl.col("temperatures")
        .arr.median()
        .alias("median"),
        pl.col("temperatures")
        .arr.max()
        .alias("max"),
        pl.col("temperatures")
        .arr.arg_max()
        .alias("warmest_weekday")
    )
)
```

```
shape: (3, 5)

| location | temperatures | median | max | warmest_weekday |
| --- | --- | --- | --- | --- |
| str | array[i64, 7] | f64 | i64 | u32 |
| Paris | [23, 27, ... 22] | 23.0 | 27 | 1 |
| Amsterdam | [17, 19, ... 21] | 19.0 | 22 | 3 |
| Barcelona | [30, 32, ... 31] | 31.0 | 34 | 4 |
```

在生成的 DataFrame 中，你可以看到 `median` 列包含每个地点的温度中位数，`max` 列包含每个地点的最高温度，而 `warmest_weekday` 列包含每个地点最暖和工作日的索引。

### 结构体

*结构体*是一种嵌套类型，用于在单个列中存储多个列。在行级别上，这可以看作是一个字典。键是列名，称为*字段*，值是该行对应字段的值。结构体数据类型是在 Polars 中处理多列的惯用方式。Polars 基于表达式运行，根据定义，一个表达式只能接受一列作为输入并输出一列（`Fn(Series) -> Series`）。

通过将多个列封装在一个结构体中，你仍然可以进行多列操作，同时保持表达式范式不变。将多个列转换为结构体不会复制数据，而是允许新的结构体类型指向内存中现有的数据缓冲区，从而确保高效的内存使用。

#### 方法

`Struct` 类型具有以下方法：

表 8-11. 结构体类型的方法

| 函数或方法 | 描述 |
|---|---|
| `Expr.struct.field(...)` | 将结构体字段作为新的 Series 检索。 |
| `Expr.struct.json_encode()` | 将此结构体转换为包含 JSON 值的字符串列。 |
| `Expr.struct.rename_fields(...)` | 重命名结构体的字段。 |

#### 示例

要使用结构体，你必须先创建它们。有许多方法可以返回结构体，或者你可以通过使用字典构造 DataFrame 来创建它们：

```python
df = pl.DataFrame({
    "struct_column": [
        {"a": 1, "b": 2},
        {"a": 3, "b": 4},
        {"a": 5, "b": 6},
    ]
})
print(df)
```

```
shape: (3, 1)

| struct_column |
| --- |
| struct[2] |
| {1,2} |
| {3,4} |
| {5,6} |
```

你可以使用 `field` 方法从结构体中检索值：

```python
df.select(pl.col("struct_column").struct.field("a"))
```

```
shape: (3, 1)

| a |
| --- |
| i64 |
| 1 |
| 3 |
| 5 |
```

要返回多列，你可以使用 `unnest` 方法。请注意，`unnest` 方法不属于结构体命名空间，应在 DataFrame/LazyFrame/Series 级别调用。

```python
df = df.unnest("struct_column")
print(df)
```

```
shape: (3, 2)
┌─────┬─────┐
│ a   │ b   │
│ --- │ --- │
│ i64 │ i64 │
├─────┼─────┤
│ 1   │ 2   │
│ 3   │ 4   │
│ 5   │ 6   │
└─────┴─────┘
```

如果你想做相反的操作，即合并多列，可以将它们转换为结构体：

```python
df.select(
    "a",
    "b",
    pl.struct(
        pl.col("a"),
        pl.col("b")
    ).alias("struct_column"),
)
```

```
shape: (3, 3)

| a   | b   | struct_column |
| --- | --- | ------------- |
| i64 | i64 | struct[2]     |
| --- | --- | ------------- |
| 1   | 2   | {1,2}         |
| 3   | 4   | {3,4}         |
| 5   | 6   | {5,6}         |
```

返回结构体的常用函数之一是 `value_counts()`。此函数用于计算列中唯一值的出现次数。由于一个表达式只能返回一个 Series，`value_counts()` 返回一个包含两个字段的 `Struct` 列：被计数的原始列名和 `count`。

首先，创建一个包含结构体列的 DataFrame：

```python
df = pl.DataFrame({
    "fruit": ["cherry", "apple", "banana", "banana", "apple", "banana"]
})
print(df)
```

```
shape: (6, 1)
┌──────────┐
│ fruit    │
│ ---      │
│ str      │
╞══════════╡
│ cherry   │
│ apple    │
│ banana   │
│ banana   │
│ apple    │
│ banana   │
└──────────┘
```

你可以使用 `value_counts()` 计算 `fruit` 列中每个唯一元素的出现次数：

```python
print(
    df.select(
        pl.col("fruit")
        .value_counts(sort=True)
    )
)
```

```
shape: (3, 1)
| fruit       |
| ---         |
| struct[2]   |
|-------------|
| {"banana",3}|
| {"apple",2} |
| {"cherry",1}|
```

在生成的 DataFrame 中，你可以看到 `value_counts` 方法被调用时 `sort` 参数设置为 `True`。这意味着值按其计数降序排列。

然后你可以将这些结构体展开为单独的列：

```python
print(
    df.select(
        pl.col("fruit")
        .value_counts(sort=True)
    )
    .unnest("fruit")
)
```

```
shape: (3, 2)
┌─────────┬───────┐
│ fruit   ┆ count │
│ ---     ┆ ---   │
│ str     ┆ u32   │
╞═════════╪═══════╡
│ banana  ┆ 3     │
│ apple   ┆ 2     │
│ cherry  ┆ 1     │
└─────────┴───────┘
```

在生成的 DataFrame 中，你可以看到 `value_counts` 方法已被展开为单独的列。

### 结论

本章涵盖了 Polars 中具有自己命名空间的特殊数据类型以及如何使用它们。你了解了：

- 字符串，重点是使用优化的内存布局来优化可变长度
- 分类和枚举处理重复字符串数据的内存高效方式
- 时间数据类型 `Date`、`DateTime`、`Time` 和 `Duration` 如何解决处理基于时间信息的挑战。
- 像 `List`、`Array` 和 `Struct` 这样的嵌套数据类型如何允许你在单个列中存储数据点集合

有了这些数据类型，你可以使用 Polars 提供的丰富方法来处理各种各样的数据。在下一章中，你将学习如何汇总和聚合数据。

## 第 9 章. 汇总和聚合

致早期发布读者的说明

通过早期发布电子书，你可以在书籍的最早期形式中获取它们——即作者在写作过程中的原始未编辑内容——因此你可以在这些书籍正式发布之前很久就利用这些技术。

这将是最终书籍的第 14 章。请注意，GitHub 仓库稍后将激活。

如果你对我们如何改进本书的内容和/或示例有意见，或者你注意到本章中有缺失的内容，请联系编辑 [sgrey@oreilly.com](mailto:sgrey@oreilly.com)。

在大多数分析中，你最终会希望汇总或聚合数据以回答问题或获得见解。除了提供整个数据集见解的基本聚合（如 `sum`、`mean`、`min` 和 `max`）之外，Polars 还提供了几个函数来分析数据的子集。这些函数是 `group_by` 上下文的一部分，该上下文允许你根据一列或多列或一个表达式对数据进行分组，然后应用特定的计算。

### 按上下文分组

将 Polars 中的“分组”操作想象成在大型派对上，要求宾客根据某个共同点（如出生月份）分成小组。每个小组（或“分组”类别）代表一个月份，所有在该月份出生的宾客都加入该小组。一旦所有人都分好组，你就可以进行诸如统计每个小组的宾客人数、找出每个小组中最高的人，或计算每个小组宾客的平均身高等操作。这与 Polars 中“分组”的工作方式类似：它按一列或多列，或一个表达式对数据进行分组，然后允许你对每个组分别应用特定的计算或转换。你可以使用 Polars 的 `group_by` 函数将数据组织成这些组。

对数据进行分组后，你可以使用聚合函数来汇总每个组内的数据，并获得有价值的见解。例如，你可以通过按客户 ID 分组来计算每个客户类别的平均购买金额。同样，你可以通过按位置分组来找出每个位置的传感器读数总数。`group_by` 函数是分析大型数据集的利器。它允许你：

-   根据特定属性组织和分类数据。
-   应用聚合函数从每个组中提取有意义的见解。
-   通过关注特定方面，更深入地理解你的数据。

表 9-1 列出了你可以开箱即用的分析数据的方法。

表 9-1. 分组上下文中可用的方法

| 方法 | 描述 |
|---|---|
| `pl.GroupBy.__iter__()` | 允许迭代分组操作的各个组。 |
| `pl.GroupBy.agg(...)` | 为分组操作的每个组计算聚合。 |
| `pl.GroupBy.all()` | 将各组聚合成 Series。 |
| `pl.GroupBy.apply(...)` | 对各组应用自定义/用户定义函数 (UDF)，作为子 DataFrame。 |
| `pl.GroupBy.first()` | 聚合组中的第一个值。 |
| `pl.GroupBy.head(...)` | 获取每个组的前 n 行。 |
| `pl.GroupBy.last()` | 聚合组中的最后一个值。 |
| `pl.GroupBy.len()` | 返回每个组的行数。 |
| `pl.GroupBy.map_groups(...)` | 对各组应用自定义/用户定义函数 (UDF)，作为子 DataFrame。 |
| `pl.GroupBy.max()` | 将各组缩减为最大值。 |
| `pl.GroupBy.mean()` | 将各组缩减为平均值。 |
| `pl.GroupBy.median()` | 返回每个组的中位数。 |
| `pl.GroupBy.min()` | 将各组缩减为最小值。 |
| `pl.GroupBy.n_unique()` | 计算每个组的唯一值数量。 |
| `pl.GroupBy.quantile(...)` | 计算每个组的分位数。 |
| `pl.GroupBy.sum()` | 将各组缩减为总和。 |
| `pl.GroupBy.tail(...)` | 获取每个组的最后 n 行。 |

为了展示 `group_by` 函数，让我们首先加载一个来自荷兰的 2023 年 Top2000 热门歌曲列表数据集。该数据集包含荷兰人在 2023 年选出的有史以来最热门的 2000 首歌曲的信息，包括它们在 Top2000 中的排名、艺术家、歌曲标题和发行年份。

```python
import polars as pl

top2000 = pl.read_excel(
    "data/top2000-2023.xlsx",
    read_options={"skip_rows": 1},
    engine="calamine"
).set_sorted("positie")
```

**启用快速路径算法的 SET_SORTED**

这里我们使用 `set_sorted` 来告诉 Polars `"positie"` 列是已排序的。这是我们已知但 Polars 不知道的信息。通过告知 Polars 这一点，它可以利用一些仅在知道数据已排序时才可能的快速路径优化。*快速路径优化*是一种通过利用关于数据的某些特殊知识来使程序运行更快的方法。

你可以通过将分组转换为列表来显示应用了 group_by 聚合函数的值，你可以通过运行以下代码来实现：

```python
(
    top2000
    .group_by("jaar")
    .agg(
        (
            pl.concat_str(
                pl.col("artiest"),
                pl.lit(" - "),
                pl.col("titel")
            )
        ).alias("songs"),
    )
    .sort("jaar", descending=True)
)
```

```
shape: (67, 2)
| jaar   | songs                          
| ---    | ---                            
| i64    | list[str]                      
| 2022   | ["Son Mieux - Multicolor", "Bankzitters 
| 2021   | ["Goldband - Noodgeval", "Bankzitters -
```

| 年份 | 歌曲 |
|---|---|
| 2020 | ["DI-RECT - Soldier On", "Miss Montreal... |
| 2019 | ["Danny Vera - Roller Coaster", "Floor G... |
| 2018 | ["Lady Gaga & Bradley Cooper - Shallow",... |
| ... | ... |
| 1960 | ["Etta James - At Last", "Shadows - Apac... |
| 1959 | ["Jacques Brel - Ne Me Quitte Pas", "Elv... |
| 1958 | ["Chuck Berry - Johnny B. Goode", "Ella... |
| 1957 | ["Johnny Cash - I Walk The Line", "Elvis... |
| 1956 | ["Elvis Presley - Love Me Tender", "Elv... |

1.  `.agg()` 允许你列出要应用于分组数据的聚合。我们将在介绍完标准的 group_by 聚合后再回到这一点。
2.  你通过连接艺术家字符串、分隔破折号和歌曲标题来创建歌曲标题列表。

### 描述性统计

在下面的示例中，你将使用 `head()` 方法获取最近 3 个发行年份中每年的前 3 首歌曲。

```python
(
    top2000
    .group_by("jaar", maintain_order=True) ❶
    .head(3) ②
    .sort("jaar", descending=True)
    .head(9) ③
)
```

```
shape: (9, 4)

| jaar | positie | titel | artiest |
| --- | --- | --- | --- |
| i64 | i64 | str | str |
| 2022 | 179 | Multicolor | Son Mieux |
| 2022 | 370 | Je Blik Richting Mij | Bankzitters |
| 2022 | 395 | L'enfer | Stromae |
| 2021 | 55 | Noodgeval | Goldband |
| 2021 | 149 | Stapelgek | Bankzitters |
| 2021 | 210 | Dat Heb Jij Gedaan | Meau |
| 2020 | 19 | Soldier On | DI-RECT |
| 2020 | 38 | Door De Wind | Miss Montreal |
| 2020 | 77 | Impossible (Orchestral) | Nothing But Thieves |
```

❶ Top2000 数据集是按排名排序的，由于你正在使用此排序顺序，你希望保持它。通过将 `maintain_order` 参数设置为 `True`，你可以确保保留该顺序。当设置为 `False`（其默认值）时，由于组的并行处理，此顺序可能会丢失。

2.  你想获取每个发行年份的前 3 首歌曲，因此使用 `head` 方法。这个 `head(3)` 方法应用于 `group_by` 上下文，这意味着它将返回每个组的前 3 首歌曲。

3.  你再次使用 `head(9)` 方法，但这次是为了获取最近 3 个发行年份中每年的前 3 首歌曲。

同样，你可以使用 `tail()` 方法获取最近 3 个发行年份中每年的最后 3 个排名。

```python
(
    top2000
    .group_by("jaar", maintain_order=True)
    .tail(3)
    .sort("jaar", descending=True)
    .head(9)
)
```

```
shape: (9, 4)
```

| jaar | positie | titel | artiest |
| --- | --- | --- | --- |
| i64 | i64 | str | str |
| 2022 | 1391 | De Diepte | S10 |
| 2022 | 1688 | Zeit | Rammstein |
| 2022 | 1716 | THE LONELIEST | Måneskin |
| 2021 | 1865 | Bon Gepakt | Donnie & René |
| 2021 | 1978 | Hold On | Armin van Buuren |
| 2021 | 2000 | Drivers License | Olivia Rodrigo |
| 2020 | 1824 | Smoorverliefd | Snelle |
| 2020 | 1879 | The Business | Tiësto |
| 2020 | 1902 | Levitating | Dua Lipa ft. |

### `HEAD` 和 `TAIL` 的别名

`first()` 方法与 `head(1)` 方法相同，但它更明确且更易于阅读。`last()` 方法也与 `tail(1)` 方法相同。

现在假设你想根据 Top2000 中的歌曲数量了解前 10 名艺术家。你可以通过按艺术家对数据进行分组，然后使用 `len()` 方法获取组的长度来实现这一点。

### 进阶用法

到目前为止，我们讨论的所有方法都非常适合进行简单的聚合操作。然而，有时你可能需要进行更复杂的聚合，同时执行多个聚合操作，甚至应用自定义的聚合函数。这正是多功能 `agg` 方法的用武之地。

`agg` 方法允许你：

-   将每组的列元素聚合为一个列表。
-   控制结果列的名称。
-   使用表达式同时对多个列应用多个聚合函数。
-   应用你自己的自定义聚合函数。

让我们逐一介绍这些功能。

首先，`agg` 允许你将每组的列元素聚合为一个列表。这可以通过向 `agg` 方法传递一个列选择器来实现。让我们看看如何按国家聚合利润和收入：

```python
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit"),
        pl.col("Revenue"),
    )
)
```

```
shape: (6, 3)

| Country        | Profit                  | Revenue                 |
| ---            | ---                     | ---                     |
| str            | list[i64]               | list[i64]               |
| Canada         | [590, 590, ... 630]     | [950, 950, ... 950]     |
| Germany        | [160, 53, ... 746]      | [295, 98, ... 1200]     |
| United Kingdom | [1053, 1053, ... 112]   | [1728, 1728, ... 180]   |
| Australia      | [1366, 1188, ... 655]   | [2401, 2080, ... 1145]  |
| United States  | [524, 407, ... 542]     | [929, 720, ... 956]     |
| France         | [427, 427, ... 655]     | [787, 787, ... 1145]    |
```

像这样收集结果是聚合过程的第一步，通常接下来会对这些值应用一个函数。

使用 `agg` 方法的第二个功能是为结果列命名。这可以通过在聚合表达式上使用 `alias` 方法或使用 `name` 命名空间来实现。关于 `name` 命名空间的更多信息，你可以参考[第 5 章](Chapter 5)中的[表 5-2](Table 5-2)。

```python
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit").alias("All Profits Per Transaction"),
        pl.col("Revenue").name.prefix("All "),
    )
)
```

```
shape: (6, 3)

| Country          | All Profits Per Transaction | All Revenue |
| ---              | ---                         | ---         |
| str              | list[i64]                   | list[i64]   |
| United States    | [524, 407, ... 542]         | [929, ...]  |
| Germany          | [160, 53, ... 746]          | [295, ...]  |
| Canada           | [590, 590, ... 630]         | [950, ...]  |
| United Kingdom   | [1053, 1053, ... 112]       | [1728, ...] |
| France           | [427, 427, ... 655]         | [787, ...]  |
| Australia        | [1366, 1188, ... 655]       | [2401, ...] |
```

第三，`agg` 允许你同时应用多个聚合函数，包括对多个列进行操作。你可以通过向 `agg` 方法传递一个表达式列表来实现这一点。

```python
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit").sum().alias("Total Profit"),
        pl.col("Profit").mean().alias("Average Profit per Transaction"),
        pl.col("Revenue").sum().alias("Total Revenue"),
        pl.col("Revenue").mean().alias("Average Revenue per Transaction")
    )
)
```

```
shape: (6, 5)
| Country       | Total Profit | Average Profit per T... |
| ---           | ---          | ---                     |
| str           | i64          | f64                     |
|---------------|--------------|-------------------------|
| Germany       | 3359995      | 302.756803              |
| Canada        | 3717296      | 262.187615              |
| United States | 11073644     | 282.447687              |
| United        | 4413853      | 324.071439              |
```

| 王国 | | |
| --- | --- | --- |
| 澳大利亚 | 6776030 | 283.089489 |
| 法国 | 2880282 | 261.891435 |

或者，你可以将列选择器与这些表达式结合使用，在单个表达式中同时对多个列应用聚合函数。

```
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.all().sum().name.prefix("Total "),
        pl.all().mean().name.prefix("Average "),
    )
)
```

```
shape: (6, 5)
| Country   | Total Profit | Total Revenue |
| ---       | ---          | ---           |
| str       | i64          | i64           |
```

| | | |
|---|---|---|
| 澳大利亚 | 6776030 | 21302059 |
| 法国 | 2880282 | 8432872 |
| 英国 | 4413853 | 10646196 |
| 德国 | 3359995 | 8978596 |
| 加拿大 | 3717296 | 7935738 |
| 美国 | 11073644 | 27975547 |

由于你使用的是表达式，甚至可以处理条件。条件返回一个布尔掩码，而 `sum` 方法将对 `true` 值求和。*布尔掩码*是一个类似数组的布尔值结构，用于根据特定条件过滤行或列。

例如，我们可以通过运行下面的示例，找出按国家分组的高利润交易数量。为了展示该表达式的布尔掩码是什么样子，你只能使用该表达式进行聚合。这会创建一个布尔值列表。由于这是一个由 0 和 1 值组成的列表，你可以对它们求和以获得 `true` 值的数量！

```
(
    df
    .select("Country", "Profit")
    .group_by("Country")
    .agg(
        (pl.col("Profit") > 1000)
        .alias("Profit > 1000"),
        (pl.col("Profit") > 1000)
        .sum()
        .alias("Number of Transactions with Profit > 1000")
    )
)
```

```
shape: (6, 3)

| Country       | Profit > 1000          | Number |
| ---           | ---                    | ---    |
| str           | list[bool]             | u32    |
|---------------|------------------------|--------|
| 加拿大        | [false, false, ... fal... | 868    |
| 澳大利亚     | [true, true, ... false... | 1233   |
| 美国          | [false, false, ... fal... | 2623   |
| 德国          | [false, false, ... fal... | 659    |
| 英国          | [true, true, ... false... | 788    |
| 法国          | [false, false, ... fal... | 482    |
```

由于你可以在 `agg` 函数中使用表达式，你也可以放入返回表达式的 Python 函数。虽然通常只应在绝对必要时才组合 Polars 和 Python，但这是一个例外。这是因为 Python 函数在 Polars 之前运行，并返回一个 Polars 表达式，然后 Polars 在 Rust 中运行该表达式。

```
def custom_agg(column: str) -> pl.Expr:
    return (column > 1000).alias("Profit > 1000")
(
    df
    .select("Country", "Profit")
    .group_by("Country")
    .agg(
        custom_agg(pl.col("Profit"))
    )
)
```

```
shape: (6, 3)

| Country        | Profit > 1000          | Number |
| ---            | ---                    | ---    |
| str            | list[bool]             | u32    |
| 德国           | [false, false, ... fal... | 659    |
| 英国           | [true, true, ... false... | 788    |
| 法国           | [false, false, ... fal... | 482    |
| 美国           | [false, false, ... fal... | 2623   |
| 加拿大         | [false, false, ... fal... | 868    |
| 澳大利亚      | [true, true, ... false... | 1233   |
```

允许像这样插入表达式展示了 `agg` 方法的多功能性。但是，如果你想将 Python 函数应用于你的数据，该怎么办？

### 用户定义函数

Polars 拥有一套丰富的表达式，允许你执行各种操作。然而，有时你需要执行的操作未被现有表达式涵盖，或者由外部包执行。为了给你这个选项，Polars 允许使用*用户定义函数*（UDF）。允许你这样做的 Polars 函数有：

- *map_elements*
    将 Python 函数应用于列的每个元素。

- *map_batches*
    将 Python 函数应用于一个 Series，或一系列 Series。

- *map_groups*
    将 Python 函数应用于 GroupBy 上下文中的每个组。

让我们深入了解如何使用这些函数将你自己的自定义 Python 函数应用于你的数据。

`map_elements` 函数允许你将 Python 函数应用于列中的每个元素，前提是你不需要了解列中其他元素的任何信息。

此示例是对包含评论的 DataFrame 文本进行情感分析：

```
from textblob import TextBlob

def analyze_sentiment(review):
    return TextBlob(review).sentiment.polarity

df = pl.DataFrame({
    "reviews": [
        "This product is great!",
        "Terrible service.",
        "Okay, but not what I expected.",
        "Excellent! I love it."
    ]
})

df = df.with_columns(
    pl.col("reviews")
    .map_elements(
        analyze_sentiment,
        return_dtype=pl.Float64
    )
    .alias("sentiment_score")
)
df
```

```
shape: (4, 2)

| reviews | sentiment_score |
| --- | --- |
| str | f64 |
| This product is great! | 1.0 |
| Terrible service. | -1.0 |
| Okay, but not what I expected. | 0.2 |
| Excellent! I love it. | 0.75 |
```

在这个例子中，我们使用 `map_elements` 函数将 `analyze_sentiment` 函数应用于 "reviews" 列中的每个元素。结果值范围从 -1.0（非常负面）到 1.0（非常正面），0.0 为中性。

### 关于低效映射的警告

当你在 Polars 中使用 Python 函数时，重要的是要知道它不会像原生 Polars 函数那样快。Polars 通常在 Rust 中运行其操作。但是，当它必须应用自定义 Python 函数时，会发生一些情况：

- 函数执行的是较慢的 Python 字节码，而不是更快的 Rust 字节码。
- Python 函数受到*全局解释器锁*（GIL）的限制，这意味着它不能并行运行。这在 `group_by` 操作中尤其不利于速度，因为聚合函数通常为每个组并行调用。

将 Python lambda 或自定义函数映射到 Polars 数据应被视为最后的手段。当 Polars 抛出 `PolarsInefficientMapWarning` 时，这表明可能有其他方法可以使用原生 Polars 表达式。只有在你查阅了 Polars 文档并发现没有原生表达式或表达式组合能实现你想要的功能时，才应考虑使用 Python 函数。

在下面的示例中，你将通过将一个简单函数映射到列来看到 `PolarsInefficientMapWarning`。

```
df = pl.DataFrame({
    "x": [1,2,3,4]
})

def add_one(x):
    return x + 1

df.with_columns(
    pl.col('x')
    .map_elements(
        add_one,
        return_dtype=pl.Int64,
    )
    .alias("x + 1")
)
```

```
PolarsInefficientMapWarning:
Expr.map_elements is significantly slower than the native e
Only use if you absolutely CANNOT implement your logic othe
Replace this expression...
  - pl.col("x").map_elements(add_one)
with this one instead:
  + pl.col("x") + 1
shape: (4, 2)
| x   | x + 1 |
| --- | ---   |
| i64 | i64   |
| 1   | 2     |
| 2   | 3     |
| 3   | 4     |
| 4   | 5     |
```

这些建议通常是找到更有效方法来实现你的逻辑的良好起点！

### @LRU_CACHE

Python `functools` 模块中的 `@lru_cache` 装饰器是优化计算密集型函数的便捷工具。通过缓存函数调用的结果，它可以显著减少执行时间，尤其是在函数以相同参数重复调用时。这在你将函数映射到包含重复值的 DataFrame 列的场景中特别有用。`@lru_cache` 存储你的函数调用的结果。当使用相同参数再次调用该函数时，它会从缓存中检索结果，而不是重新计算。

你可以为 `@lru_cache` 装饰器提供一个 `maxsize` 参数，它决定了缓存的结果数量。默认情况下设置为 128 个缓存条目，但你可以根据数据大小将其设置得更高以防止缓存未命中。`@lru_cache` 在缓存满时会丢弃最近最少使用的条目。如果你想以高内存使用为代价存储所有结果，可以将 `maxsize` 设置为 `None`。当不再需要缓存时，你可以使用 `cache_clear()` 方法清除缓存。让我们将此应用于你之前使用余弦相似度函数所做的 `map_elements`：

```
from functools import lru_cache

df = pl.DataFrame({
    "x": [1,1,3,3]
})

@lru_cache(maxsize=None)
def add_one(x):
    return x + 1
```

df.with_columns(
    pl.col('x')
    .map_elements(
        add_one,
        return_dtype=pl.Int64,
    )
    .alias("x + 1")
)

```
shape: (4, 2)

| x   | x + 1 |
| --- | ----- |
| i64 | i64   |
| --- | ----- |
| 1   | 2     |
| 1   | 2     |
| 3   | 4     |
| 3   | 4     |
```

`map_batches` 函数允许你将一个 Python 函数应用于一个 Series 或 Series 序列。当你需要了解列中其他元素的信息，或者需要同时对多个列应用函数时，这非常有用。

`map_batches` 具有以下参数：

*function*

要应用于 Series 的函数。

*return_dtype*

函数返回的 Series 的数据类型。

*is_elementwise*

函数是否是逐元素的。如果是，它可以在流式引擎中运行，但可能会返回不正确的 group_by 结果。

*agg_list*

在 group-by 上下文中，在应用函数之前，将表达式的值聚合到一个列表中。函数将只在组列表上调用一次，而不是每个组调用一次。

在下面的示例中，我们将通过向 "feature1" 和 "feature2" 列应用 softmax 归一化函数来演示 `map_batches` 函数。softmax 归一化函数将数字列表转换为总和为 100% 的概率。

```python
import polars.selectors as cs
import numpy as np
from scipy.special import softmax

df = pl.DataFrame({
    "feature1": [0.3, 0.2, 0.4, 0.1, 0.2, 0.3, 0],
    "feature2": [32, 50, 70, 65, 0, 10, 15],
    "label": [1, 0, 1, 0, 1, 0, 0]
})

result = df.select(
    "label",
    cs.starts_with("feature").map_batches(
        lambda x: softmax(x.to_numpy()),
    )
)
result
```

```
shape: (7, 3)

| label | feature1 | feature2 |
| --- | --- | --- |
| i64 | f64 | f64 |
| 1 | 0.143782 | 3.1181e-17 |
| 0 | 0.130099 | 2.0474e-9 |
| 1 | 0.158904 | 0.993307 |
| 0 | 0.117719 | 0.006693 |
| 1 | 0.130099 | 3.9488e-31 |
| 0 | 0.143782 | 8.6979e-27 |
| 0 | 0.175616 | 1.2909e-24 |
```

最后，`map_groups` 函数允许你将一个 Python 函数应用于 GroupBy 上下文中的每个组。

假设你有一个包含不同地点测量温度的 DataFrame，其中美国地点的温度是华氏度，欧洲地点的温度是摄氏度。如果只有温度变化与你的分析相关，你可以缩放每个组内的特征以使它们具有可比性：

```python
from sklearn.preprocessing import StandardScaler

def scale_temperature(group):
    scaler = StandardScaler()
    scaled_values = scaler.fit_transform(group[["temperature"]])
    return group.with_columns(pl.Series(values=scaled_values))

df = pl.DataFrame({
    "group": ["USA", "USA", "USA", "USA", "NL", "NL", "NL"],
    "temperature": [32, 50, 70, 65, 0, 10, 15]
})

result = df.group_by("group").map_groups(scale_temperature)
result
```

```
shape: (7, 3)
┌───────┬─────────────┐
│ group ┆ temperature │
│ ---   ┆ f64         │
╞═══════╪═════════════╡
│ USA   ┆ -1.183216   │
│ USA   ┆ -0.224422   │
│ USA   ┆  0.971896   │
│ USA   ┆  0.435707   │
│ NL    ┆ -1.224745   │
│ NL    ┆  0.0        │
│ NL    ┆  1.224745   │
└───────┴─────────────┘
```

| group | temperature | scaled_feature |
| --- | --- | --- |
| str | i64 | f64 |
| USA | 32 | -1.502872 |
| USA | 50 | -0.287066 |
| USA | 70 | 1.063831 |
| USA | 65 | 0.726107 |
| NL | 0 | -1.336306 |
| NL | 10 | 0.267261 |
| NL | 15 | 1.069045 |

最后，如果你需要对 GroupBy 上下文中的各个组进行细粒度控制，你也可以遍历它们。当你需要对每个组应用不同的自定义函数，或者想要单独检查组时，这会很有用。遍历组会返回一个元组，其中包含组标识符（如果只有一个标识符，则为单个标识符）和该组的 DataFrame。

```python
df = pl.DataFrame({
    "group": ["USA", "USA", "USA", "USA", "NL"],
    "temperature": [32, 50, 70, 65, 0, 10, 15]
})

for group in df.group_by(["group"]):
    print(group)
```

```
(( 'NL', ), shape: (3, 2)

| group | temperature |
| --- | --- |
| str | i64 |
| NL | 0 |
| NL | 10 |
| NL | 15 |
)

(( 'USA', ), shape: (4, 2)

| group | temperature |
| --- | --- |
| str | i64 |
| USA | 32 |
| USA | 50 |
| USA | 70 |
| USA | 65 |
)
```

总之，Polars 提供了通过 `map_elements`、`map_batches` 和 `map_groups` 将自定义 Python 函数应用于数据的功能。虽然这些用户定义函数允许进行广泛的自定义，但与原生 Polars 表达式相比，考虑性能损失很重要。如果你仍然需要使用 Python 函数，但输入通常是相同的，`@lru_cache` 装饰器可以帮助优化重复计算。通过理解和利用这些工具，你可以根据特定需求定制数据转换，同时保持最佳性能。

### 使用 `reduce` 和 `fold` 进行行级聚合

Polars 开箱即提供了许多标准的水平聚合。这些表达式在 [表 7-5](Table 7-5) 中展示。允许你在 Polars API 中构建更复杂水平聚合的两种方法是 `reduce` 和 `fold` 方法。这些方法同时对整个列进行操作，通常以向量化的方式进行，从而保持高性能。

以下是 `reduce` 和 `fold` 的工作原理：首先，它们创建一个名为 *accumulator* 的新列。这个累加器是一个具有初始值的新列，聚合将应用于该列。另一个输入是被聚合的表达式的结果值。累加器会通过一个函数的结果进行更新，该函数接收累加器和该值作为输入。

`reduce` 和 `fold` 都接受以下参数：

`function`

要应用于累加器和被折叠值的函数。

`exprs`

要聚合的表达式。

此外，虽然 `reduce` 使用它遇到的第一个值作为累加器，但 `fold` 方法允许你通过以下参数为累加器设置初始值：

`acc`

累加器的初始值。

让我们看一个简单的例子来理解 `fold` 是如何工作的。

```python
df = pl.DataFrame({
    "col1": [2],
    "col2": [3],
    "col3": [4]
})

df.with_columns(
    pl.fold(
        acc=pl.lit(0), ❶
        function=lambda acc, x: acc + x, ❷
        exprs=pl.col("*") ❸
    ).alias("sum")
)
```

```
shape: (1, 4)

| col1 | col2 | col3 | sum |
| --- | --- | --- | --- |
| i64 | i64 | i64 | i64 |
| 2 | 3 | 4 | 9 |
```

❶ 因为你正在对列的值求和，所以你将累加器的初始值设置为 0。使用 `reduce` 方法会将累加器设置为列中的第一个值。

❷ 这是一个简单的求和函数。累加器列中的值会加上你正在聚合的下一列中的值。

3. 由于 `pl.col("*"` 作为代表任何列的通配符，你正在聚合 DataFrame 中的所有列，而无需以任何方式更改它们。

执行过程如下所示：

![](img/6f4cb062d269016fd43a971713922181_420_0.png)

图 9-1. fold 函数的执行方式。

```python
df = pl.DataFrame({
    "col1": [2],
    "col2": [3],
    "col3": [4]
})

df.with_columns(
    pl.fold(
        acc=pl.lit(0), ①
        function=lambda acc, x: acc + x, ②
        exprs=pl.col("*") ③
    ).alias("sum")
)
```

```
shape: (1, 4)

| col1 | col2 | col3 | sum |
| --- | --- | --- | --- |
| i64 | i64 | i64 | i64 |
| 2 | 3 | 4 | 9 |
```

`fold` 的一个可能用例是当你想按列进行加权求和时。例如，你有一个包含不同产品销售数据的 DataFrame，你想计算销售额的加权总和：

```python
df = pl.DataFrame({
    "product_A": [10, 20, 30],
    "product_B": [20, 30, 40],
    "product_C": [30, 40, 50]
})

weights = { ①
    "product_A": 0.5,
    "product_B": 1.5,
    "product_C": 2.0
}

weighted_exprs = [ ②
    (pl.col(product) * weight).alias(product)
    for product, weight in weights.items()
]

df_with_weighted_sum = df.with_columns(
    pl.fold( ③
        acc=pl.lit(0), ④
        function=lambda acc, x: acc + x, ⑤
        exprs=weighted_exprs ⑥
    ).alias("weighted_sum")
)

df_with_weighted_sum
```

形状：(3, 4)

| product_A | product_B | product_C | weighted_su |
| --- | --- | --- | --- |
| i64 | i64 | i64 | f64 |
| 10 | 20 | 30 | 95.0 |
| 20 | 30 | 40 | 135.0 |
| 30 | 40 | 50 | 175.0 |

1.  为每个产品定义权重。
2.  创建一个 Polars 表达式，将每列乘以其对应的权重。
3.  应用 fold 函数来计算加权和。
4.  将累加器的初始值设为 0。
5.  再次使用求和函数。
6.  将加权表达式应用于 fold 函数。

### 选择中的 `over()` 表达式

### 上下文

有时，你不想将数据聚合到组中，而是想向数据框添加信息。这就是 `over()` 的用武之地。`over()` 函数允许你在 `select` 上下文中对组执行聚合！此外，它还允许你将结果映射回原始 DataFrame，保持其原始维度。当你需要单行的上下文，并希望用组的信息来丰富它时，这非常实用。`over()` 函数具有以下参数：

`expr` 和 `*more_exprs`

要分组的列。接受表达式和字符串，字符串将被解析为列名。

`mapping_strategy`

- `group_to_rows`（默认）：将结果映射回它们来源的行。结果的大小与原始 DataFrame 相同。
- `join`：将结果聚合到一个列表中，然后连接回原始 DataFrame。
- `explode`：为结果列表中的每个元素创建一个新行。这会改变 DataFrame 的大小。

让我们回到本章开头的 Top2000 数据集。如果你想向数据框添加信息，而不是为分析聚合结果，你可以使用 `over()` 函数。例如，让我们尝试计算一首歌曲在其发行年份的排名。

```python
(top2000
    .select(
        "jaar",
        "artiest",
        "titel",
        "positie",
        pl.col("positie")
        .rank()
        .over("jaar")
        .alias("year_rank")
    )
    .sample(10, seed=42)
)
```

```
shape: (10, 5)
+------+-----------+---------------------+--------+----------+
| jaar | artiest   | titel               | positie| year_rank|
| ---  | ---       | ---                 | ---    | ---      |
| i64  | str       | str                 | i64    | i64      |
+------+-----------+---------------------+--------+----------+
```

| 年份 | 艺术家 | 歌曲 |
|---|---|---|
| 2013 | Stromae | Papaoutai |
| 1969 | John Denver | Leaving On A Jet |
| 1971 | Led Zeppelin | Immigrant Song |
| 2009 | Anouk | For Bitter Or Wo |
| 2015 | Snollebollekes | Links Rechts |
| 1984 | Alphaville | Forever Young |
| 1977 | ABBA | Take A Chance Or |
| 1975 | Rod Stewart | Sailing |
| 1986 | Metallica | Master Of Puppet |
| 2005 | Alderliefste & Ramse... | Laat Me/Vivre |

在这里我们可以看到，Stromae 的 "Papaoutai" 在 2013 年被 Top2000 投票者评为第 6 佳歌曲，而其总排名是第 318 位。

### 使用 `group_by_dynamic` 进行动态分组

当你处理时间数据时，基于时间窗口创建分组可能很实用。这就是 `group_by_dynamic` 函数的用武之地。*group_by_dynamic* 计算一个固定大小和宽度的时间窗口，并将 DataFrame 中的行分配到该窗口。这与普通的 group-by 不同，因为行可能出现在多个时间窗口中，具体取决于窗口大小和时间列。这对于计算年度或季度销售数据非常有用，你希望将数据划分为特定的时间段。这些窗口可以通过以下参数定义：

**`every`**

窗口开始的间隔。

**`period`**

时间窗口的长度。如果未指定，则与 `every` 匹配，从而产生相邻、不重叠的组。但是，如果你想创建重叠的窗口，可以将 `period` 设置为大于 `every` 的值。

**`offset`**

用于移动窗口的开始。例如，如果你想每天从上午 9 点开始时间窗口以与营业时间对齐，可以设置 `every=1d` 和 `offset=9h`。

**`start_by`**

设置确定第一个窗口开始的策略，允许你将开始与最早的数据点对齐、与特定星期几对齐，或者通过调整到最早的时间戳，然后根据你指定的 `every` 间隔应用偏移量。

`every`、`period` 和 `offset` 参数可以使用以下字符串指定：

表 9-2. 时间字符串及其含义

| 时间字符串 | 描述 |
|---|---|
| 1ns | 1 纳秒 |
| 1us | 1 微秒 |
| 1ms | 1 毫秒 |
| 1s | 1 秒 |
| 1m | 1 分钟 |
| 1h | 1 小时 |
| 1d | 1 个日历日 |
| 1w | 1 个日历周 |
| 1mo | 1 个日历月 |
| 1q | 1 个日历季度 |
| 1y | 1 个日历年 |
| 1i | 1 个索引计数 |

这些也可以组合使用。例如："1y6m1w5d" 表示 1 年、6 个月、1 周和 5 天。使用这些设置，你可以创建规则的时间窗口并将数据分组到其中。你可以创建三种类型的窗口配置，如 [图 9-2](#) 所示。

![](img/6f4cb062d269016fd43a971713922181_430_0.png)

图 9-2. 不同类型的窗口。

此外，`closed` 参数决定是否包含或排除恰好等于下限或上限的值。提供的选项如 [表 9-3](Table 9-3) 所示。

表 9-3. 闭区间选项

| 参数 | 描述 | 区间 | 包含 a | 包含 b |
| :--- | :--- | :--- | :--- | :--- |
| `left` | 下限包含，上限不包含。 | [a, b) | ✓ | ✗ |
| `right` | 下限不包含，上限包含。 | (a, b] | ✗ | ✓ |
| `both` | 下限和上限都包含。 | [a, b] | ✓ | ✓ |
| `none` | 下限和上限都不包含。 | (a, b) | ✗ | ✗ |

### 告诉 POLARS 你的数据已排序以获得性能提升

如果你的索引列已经按升序排序，你可以将 `check_sorted` 设置为 `False` 以加快分组过程。否则，Polars 将检查索引是否已排序，这在 GroupBy 上下文中是一个代价高昂的操作，因为它无法使用 DataFrame 中通常可用的排序标志。

### 使用 `rolling` 进行滚动聚合

`group_by_dynamic` 创建固定大小和宽度的时间窗口，而 `rolling` 创建围绕 DataFrame 本身值量身定制的窗口。当你想计算滚动聚合（如移动平均值或累计总和）时，这非常有用。`rolling` 函数具有以下参数：

- `index_column`：包含将用作窗口锚点的值的列。
- `period`：窗口的大小。
- `offset`：将窗口向后或向前移动。
- `closed`：定义如何处理边界值。其工作原理与前面在 `group_by_dynamic` 中解释的完全相同。
- `group_by`：在应用滚动聚合之前，按指定列对数据进行分组。

对于带有时间戳的数据集，滚动操作将为每个时间戳创建一个向后延伸指定 `period` 的窗口。如果设置了 `offset`，它会将整个窗口向前或向后移动，提供了一种调整分析焦点的方法。这在 [图 9-3](Figure 9-3) 中进行了说明。

![](img/6f4cb062d269016fd43a971713922181_435_0.png)

图 9-3. 使用 `rolling` 方法如何确定时间窗口。

`group_by` 参数允许你在数据组内执行滚动聚合。

假设你正在分析来自一家连锁零售商店的数据集。你有来自多个地点的销售数据，并希望了解每家商店 7 天期间的滚动平均销售额。这将帮助我们识别趋势，例如哪些商店持续表现良好，哪些商店可能正在经历销售下滑或波动。

让我们创建一个包含简单销售数字的小 DataFrame。该 DataFrame 将包含 2 家商店 2 周的销售数据，这些商店仅在工作日开放。你将计算每家商店上周销售额的滚动总和：

```python
from datetime import date

dates = pl.date_range(
    start=date(2024, 4, 1),
    end=date(2024, 4, 14),
    interval='1d',
    eager=True,
)
dates = dates.filter(dates.dt.weekday() < 6)
dates_repeated = pl.concat([dates, dates]).sort()

df = pl.DataFrame({
    "date": dates_repeated,
    "store": ["Store A", "Store B"] * dates.len(),
    "sales": [
        200, 150, 220, 160, 250, 180, 270, 190, 280, 210,
        210, 170, 220, 180, 240, 190, 250, 200, 260, 210,
    ]
}).set_sorted("date", "store")
```

1. 创建从4月1日到4月14日的日期范围。
2. 将 `eager` 参数设置为 `True` 以立即创建日期范围。
3. 过滤掉周末。
4. 为两周重复日期并进行排序。
5. 指明日期和商店列已排序。

现在你有了一个很好的数据集，可以计算每家商店过去7天销售额的滚动总和。

```python
result = (
    df.rolling(
        index_column="date",
        period="7d",
        group_by="store",
        check_sorted=False,
    ).agg(
        pl.sum("sales").alias("sum_of_last_7_days")
    )
)

final_df = df.join(result, on=["date", "store"])

final_df
```

shape: (20, 4)

| date | store | sales | sum_of_last_7_days |
| --- | --- | --- | --- |
| 2024-04-01 | Store A | 200 | 200 |
| 2024-04-02 | Store A | 220 | 420 |
| 2024-04-03 | Store A | 250 | 670 |
| 2024-04-04 | Store A | 270 | 940 |
| 2024-04-05 | Store A | 280 | 1220 |
| 2024-04-08 | Store A | 210 | 1230 |
| 2024-04-09 | Store A | 220 | 1230 |
| 2024-04-10 | Store A | 240 | 1220 |
| 2024-04-11 | Store A | 250 | 1200 |
| 2024-04-12 | Store A | 260 | 1180 |
| 2024-04-01 | Store B | 150 | 150 |
| 2024-04-02 | Store B | 160 | 310 |
| 2024-04-03 | Store B | 180 | 490 |
| 2024-04-04 | Store B | 190 | 680 |
| 2024-04-05 | Store B | 210 | 890 |
| 2024-04-08 | Store B | 170 | 910 |
| 2024-04-09 | Store B | 180 | 930 |
| 2024-04-10 | Store B | 190 | 940 |
| 2024-04-11 | Store B | 200 | 950 |
| 2024-04-12 | Store B | 210 | 950 |

`rolling` 函数创建的窗口包含当前行以及当前行之前7天内的行。
2. 将 `check_sorted` 参数设置为 `False` 以加快处理速度，因为你知道数据已经排序。
3. 使用 `rolling` 函数计算创建的时间窗口的总和。
4. 将滚动结果连接回原始 DataFrame。

在这里，你可以看到每家商店过去7天的滚动总和已计算出来。前7天的滚动总和仅包含数据集中其之前可用的天数，因为窗口中没有更多天数可以包含。这种滚动聚合使你能够看到每家商店的销售额随时间的发展情况。

### 结论

在本章中，你学习了如何对数据执行聚合操作。你了解了：

- `group_by` 上下文中可用的基本聚合，例如 `sum`、`mean`、`quantile` 和 `median`。
- `agg` 方法中可用的高级聚合，它允许你将列元素按组聚合到列表中、控制结果列名、同时应用多个聚合函数，以及应用你自己的自定义聚合函数。
- 用户定义函数（或 UDF），它允许你使用 `map_elements`、`map_batches` 和 `map_groups` 将你自己的自定义 Python 函数应用于数据。
- 使用 `group_by_dynamic` 函数基于时间窗口创建分组。
- 使用 `rolling` 函数围绕 DataFrame 中的值创建滚动聚合。
- 在 `select` 上下文中使用 `over()` 表达式对组执行聚合。
- 你可以应用于 Python 函数以加速过程的一些优化，例如 `set_sorted` 和 `@lru_cache`。

在下一章中，你将了解如何使用连接和联合操作组合多个 DataFrame。

### 关于作者

Jeroen Janssens 是阿姆斯特丹 Xomnia 的高级机器学习工程师，他每天都在使用 Polars。他喜欢处理数据、实现机器学习模型，以及使用 Python、R、JavaScript 和 Bash 构建解决方案。此前，他经营着 Data Science Workshops，一家培训和辅导公司。Jeroen 是《Data Science at the Command Line》（O’Reilly，2021）一书的作者。他曾是 Jheronimus 数据科学学院的助理教授，也是纽约市多家初创公司的数据科学家。Jeroen 拥有蒂尔堡大学机器学习博士学位和马斯特里赫特大学人工智能硕士学位。他与妻子和两个孩子住在荷兰鹿特丹。

Thijs Nieuwdorp 是阿姆斯特丹 Xomnia 的首席数据科学家。他对人机交互的兴趣引导他在拉德堡德大学接受了人工智能教育，之后他直接投身于数据科学领域。在 Xomnia，他见证了 Polars 的诞生，因为 Ritchie Vink 在那里工作时开始开发它，此后他一直在自己的项目中使用它。他喜欢解决复杂的数据问题、优化现有解决方案，并通过将它们实施到业务流程中来好好利用它们。工作之余，Thijs 喜欢通过徒步和旅行探索我们的世界，通过书籍、游戏和电影探索其他世界。他与伴侣住在阿姆斯特丹。