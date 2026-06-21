
![](img/coverER.png)

# Python Polars：权威指南

作者：Jeroen Janssens 与 Thijs Nieuwdorp

版权所有 © 2024 Jeroen Janssens 与 Thijs Nieuwdorp。保留所有权利。

印刷于美国。

由 O’Reilly Media, Inc. 出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：Aaron Black
*   开发编辑：Sarah Grey
*   制作编辑：Jonathon Owen
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Kate Dullea
*   2024 年 11 月：第一版

## 早期发布版本修订历史

*   2023-11-21：首次发布
*   2024-01-30：第二次发布
*   2024-03-29：第三次发布
*   2024-05-23：第四次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098156084`](http://oreilly.com/catalog/errata.csp?isbn=9781098156084)。

O’Reilly 标志是 O’Reilly Media, Inc. 的注册商标。*Python Polars：权威指南*、封面图片及相关商业外观是 O’Reilly Media, Inc. 的商标。

本书所表达的观点为作者个人观点，不代表出版商观点。尽管出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-15608-4

[LSI]

## 第一章 初步上手

### 概述

要探索 Polars 提供的所有精彩功能，首先需要让它运行起来。在本章中，你将设置我们的工作环境。这意味着你将安装 Docker、拉取镜像并启动容器。还会对 Jupyter 的基础知识进行简要说明。你将学习安装 Polars，并在必要时了解如何从源代码编译它。最后，你将了解可以在 Polars 中调整的配置。建议你跟随代码示例一起操作。学习新库时，动手实践所学内容往往比仅仅阅读可能性要有效得多。

### 在 Docker 容器中使用 Polars

世界上的系统配置种类繁多，几乎和系统本身一样多。为确保本书中的命令能按我们预期的方式运行，我们建议你在运行于 Docker 容器中的 Jupyter 服务器上执行它们。Docker 允许你在容器中运行本书中的代码，我们可以精确控制系统配置。这样我们就能确保代码在你的系统上运行方式与在我们系统上一致。

首先，你需要拉取一个 Docker 镜像。镜像可以看作是描述如何构建容器的指令，你将在该容器中运行我们的代码。本书中使用的镜像由 Jupyter 提供，因为你将从笔记本中运行我们的代码。要拉取 Jupyter 镜像，你首先需要 Docker。

前往 [Docker 网站](https://docker.com) 并下载适用于你操作系统的 Docker Desktop。下载完成后，安装并启动它。

现在 Docker 已在后台运行，你可以打开终端（在 Windows 上也称为命令提示符）。在其中运行以下命令来运行镜像。

```
$ docker run -p 8888:8888 jupyter/minimal-notebook
```

此命令将尝试运行镜像 `jupyter/minimal-notebook`。如果系统中没有该镜像，它将从 DockerHub 拉取。之后，Docker 启动容器并将端口 8888 暴露给系统，以便你可以在浏览器中打开在 Docker 中运行的 Jupyter 服务器。请注意，终端输出将包含一个你需要复制的重要链接。要访问将在容器中运行的 Jupyter 服务器，你需要复制将在终端中打印的 URL。它看起来类似于 `http://127.0.0.1:8888/lab?token=...`。点击它，或将其复制粘贴到浏览器窗口中，以连接到容器内的 Jupyter 服务器。这将在你的浏览器中打开 JupyterLab，你可以在其中开始工作。

要完成设置，你需要安装包含本书配套笔记本的公共仓库。这可以通过在 JupyterLab 中打开终端来完成，终端可以通过点击此磁贴启动：

![screenshot terminal jupyter](img/screenshot_terminal_jupyter.png)

#### 图 1-1\. 在 JupyterLab 中启动终端的磁贴

在终端中，你可以运行以下命令来克隆仓库：

```
$ git clone https://github.com/jeroenjanssens/python-polars-the-definitive-guide.git
```

这将把仓库克隆到容器中。

使用本书中代码的最后一步是安装 `requirements.txt` 中定义的依赖项。这可以通过在终端中运行以下命令来完成：

```
$ pip install -r python-polars-the-definitive-guide/requirements.txt
```

这将安装运行笔记本中代码所需的所有包。

现在，你可以通过打开 `python-polars-the-definitive-guide/` 目录中的本章笔记本 `ch02.ipynb` 来开始，该目录可以在屏幕左侧找到。

### JupyterLab 速成课

Jupyter 是一个基于 Web 的交互式开发环境，用于笔记本、代码和数据。要开始，你可以使用顶行的按钮创建一个 Python 3 笔记本。

只要容器未被删除，所有文件都将保存在容器中。完成后，你可以通过导航到启动容器的终端窗口并按 `Ctrl + C`（这是通用的键盘中断快捷键）来退出容器。这将停止 Jupyter 服务器并关闭容器。如果你想再次启动容器，请使用相同的 `docker run` 命令。

要在 Jupyter 笔记本中工作，你需要了解一些基础知识。Jupyter 内容加载在单元格中。这些单元格可以标记为不同的编程语言，也可以标记为 Markdown。在本书中，你将主要使用 Python 代码单元格。要导航和编辑这些单元格，Jupyter 有两种模式：**命令模式**和**编辑模式**。

命令模式是打开笔记本时的默认模式，或者在单元格中按 `Esc` 时激活。激活时，所选单元格具有蓝色边框，且内部没有光标。命令模式用于整体编辑笔记本，或在笔记本中添加、删除或编辑单元格类型。

编辑模式可以通过在选中的单元格上按 `Enter` 来激活。在此模式下，所选单元格会获得绿色边框。编辑模式用于在单元格中编写内容。

#### 键盘快捷键

你应该知道的一些重要快捷键如下所列。表 1-1 列出了可在任何模式下运行的快捷键，表 1-2 列出了可在命令模式下运行的快捷键，表 1-3 列出了可在编辑模式下运行的快捷键。

##### 任何模式

表 1-1\. 无论当前模式如何均可运行的快捷键

| 快捷键 | 效果 |
| --- | --- |
| `Shift + Enter` | 运行所选单元格，并选择下方单元格 |



### 安装 Polars

既然你已经设置好了工作环境，现在需要安装 Polars 来进行一些数据处理工作。关于如何安装 Polars 的最新信息，你始终可以在 [GitHub 页面](https://github.com/pola-rs/polars) 上找到。以下内容基于该页面的说明。

Polars 支持针对不同用例的可选依赖项。在撰写本文时，Polars 支持的可选依赖项如 表 1-4 所示。

表 1-4. Polars 依赖项

| 标签 | 描述 |
| --- | --- |
| `all` | 安装所有可选依赖项（即以下所有项） |
| `pandas` | 安装 Pandas 支持，用于与 Pandas DataFrame/Series 之间转换数据 |
| `numpy` | 安装 numpy 支持，用于与 numpy 数组之间转换数据 |
| `pyarrow` | 使用 PyArrow 读取数据格式 |
| `fsspec` | 支持从远程文件系统读取数据 |
| `connectorx` | 支持从 SQL 数据库读取数据 |
| `xlsx2csv` | 支持从 Excel 文件读取数据 |
| `deltalake` | 支持从 Delta Lake 表读取数据 |
| `timezone` | 时区支持，仅在 Python<3.9 或 Windows 系统上需要 |

这些依赖项可以使用以下方括号表示法与 Polars 一起安装。由于本书将探索 Polars 提供的所有可能性，我们将安装所有可选依赖项。这可以通过在 Jupyter 单元格中运行以下命令来完成：

```
$ pip install 'polars[all]'
```

#### 注意

注意这里的感叹号。它告诉 Jupyter 内核在 bash 会话中运行其后的命令，而不是将其解释为 Python 代码。

另一个可以使用的特殊符号是百分号。百分号是 IPython 内核的一个特殊功能，称为“魔法命令”。魔法命令是内置命令，旨在解决各种常见问题。它们不是 Python 语言的一部分，而是 IPython shell 的功能。魔法命令有两种：1. 行魔法命令：以单个 `%` 开头，其工作方式与 shell 命令非常相似。在这种情况下，我们使用 `%pip` 魔法命令，通过它可以在 IPython shell 运行的虚拟环境中安装包。2. 单元格魔法命令：以双 `%%` 开头。例如 `%%time`，用于计时该单元格中代码的运行时间，以及我们稍后将用于一次性执行多个 bash 命令的 `%%bash`。要查看 IPython shell 提供的所有其他命令，你可以运行 `%lsmagic`。

##### 提示

如果你想安装依赖项的子集，可以按以下方式安装：

```
$ pip install 'polars[pandas,numpy]'
```

如果你只想安装基础包，安装最新版本 Polars 的最佳方式是使用 `pip`：

```
$ pip install polars
```

或者你也可以使用 `conda`，尽管 `pip` 是 Polars 团队推荐的安装方式：

```
$ conda install -c conda-forge polars
```

### 从源码编译 Polars

从源码编译 Polars 有几个优点。虽然对于 Polars 来说这不太可能（因为其发布频繁），但从源码编译可以让你立即访问最新的更改。从源码编译允许你修改源代码，自己重新编译，并利用你自己的自定义功能。（如果这是一个对大家都有用的补充，请务必将其贡献给项目。）如果你在非标准架构上工作，有时甚至需要自己编译代码，因为可能没有预编译版本可用。而且，如果你真的知道自己在做什么，在编译自己的代码时可以调整编译器优化，从而可能为你的用例带来更高效或更快的软件。

从源码编译 Polars 的步骤如下：

1.  按照 [下载页面](https://www.rust-lang.org/tools/install) 上的说明安装 Rust 编译器。

2.  安装 maturin，这是一个零配置的包，用于帮助构建和发布带有 Python 绑定的 Rust crate。

```
$ python -m pip install maturin
```

3.  编译二进制文件。有两种编译二进制文件的方式：

    *   如果你优先考虑运行时性能而非构建时间长度（例如，构建一次包，然后以最大性能运行它）

        ```
        $ cd py-polars
        $ maturin develop --release -- -C target-cpu=native
        ```

    *   如果你优先考虑更快的构建时间而非快速性能（例如，在开发和测试更改的情况下）：

        ```
        $ cd py-polars
        $ maturin develop --release -- -C codegen-units=16 -C lto=thin \
          -C target-cpu=native
        ```

#### 注意

请注意，实现 Python 绑定的 Rust crate 被称为 `py-polars`，以区别于被包装的 Rust crate Polars 本身。然而，Python 包和 Python 模块都命名为 `polars`，因此你可以方便地运行 `pip install polars` 和 `import polars`。

### 边缘情况：超大数据集

如果你要处理超过 42 亿行的超大数据集，你需要以不同的方式安装 Polars。在内部，Polars 使用 32 位整数表示来跟踪数据。如果数据集增长超过此限制，Polars 必须使用 `bigidx` 特性标志进行编译，以便内部表示能够反映这一点。此外，可以使用 `pip install polars-u64-idx` 进行安装。如果你不需要此功能，这可能会导致性能损失。

### 边缘情况：缺乏 AVX 支持的处理器

*高级向量扩展*（AVX）是指对 x86 指令集架构进行的扩展。这些扩展允许在 CPU 级别进行更复杂和高效的计算操作。这组特性首次在 2011 年出货的 Intel 和 AMD CPU 上实现。不幸的是，在此之前的处理器上以及基于 ARM 架构的 Apple Silicon 上，这些特性不可用。如果你使用的是不支持 AVX 的芯片组，你需要安装 `polars-lts-cpu`。这个包也可以在 PyPI 上找到，可以通过 `pip install polars-lts-cpu` 安装。

#### 注意

如果你自己编译这个包，请注意它只能使用 Rust 的 nightly 版本进行编译。稳定版本不允许使用 avx 特性标志构建，并会抛出 E0554 错误。你可以通过运行以下命令下载并设置 nightly 版本为默认版本：

```
$ rustup install nightly
$ rustup default nightly
```

#### 警告

如果你运行其他需要 Rust 稳定版本的项目，此命令可能会干扰它们。要切换回 Rust 的稳定分支，请运行 `rustup default stable`。

### 配置 Polars



Polars 提供了多项配置设置。这些选项允许你启用实验性功能、更改打印表格的格式、设置日志级别以及设置流式处理块大小。在 `polars.Config` 类中，你可以找到以下设置，以及其他一些我们不会涉及的设置。完整的概览可以在 [Polars 在线配置文档](https://pola-rs.github.io/polars/py-polars/html/reference/config.html) 中找到。以下部分摘自该文档。

最重要的设置显示在 表 1-5 中。

表 1-5. 一些值得注意的 Polars 配置设置

| 设置 | 描述 |
| --- | --- |
| `activate_decimals(active: bool)` | `Decimal` 数据类型目前处于实验阶段。你需要手动开启它 |
| `set_fmt_str_lengths(n: int)` | 设置用于显示字符串值的字符数 |
| `set_tbl_cols(n: int)` | 设置显示表格时可见的列数 |
| `set_streaming_chunk_size(size: int)` | 覆盖 `streaming` 引擎中使用的块大小 |
| `set_verbose(active: bool)` | 启用额外的详细/调试日志记录 |

这些配置选项可以使用 `load(cfg: str | Path)` 和 `save(file: str | Path)` 函数进行更改、保存和加载为 JSON 字符串。要查看当前状态，可以调用 `state()`。要将所有设置恢复为默认值，可以调用 `restore_defaults()`。

#### 使用上下文管理器进行临时配置

要使用不同的配置运行特定范围的代码，你可以使用上下文管理器。上下文管理器是 Python 中的一种构造，允许精确地创建和移除资源。定义资源的上下文通过使用 `with` 关键字调用上下文管理器，并缩进应受其影响的代码范围来指示。在 Polars 的情况下，只有上下文管理器范围内的代码会使用给定的配置执行，之后它会恢复到之前的设置。

```python
import polars as pl

with pl.Config() as cfg:
    cfg.set_verbose(True)
    # 你想要查看详细日志的 Polars 操作

##### 范围外的代码不受影响
```

一种更简洁的方法是将选项直接作为参数传递给 `Config()` 构造函数。如果你使用这种方法，可以省略选项的 `set_` 部分。

```python
with pl.Config(verbose=True):
    # 你想要查看详细日志的 Polars 操作
    pass
```

为了展示一些格式配置设置，你将生成你的第一个 DataFrame。DataFrame 是一种二维数据结构，将数据表示为带有行和列的表格。这是 Polars 中使用的主要数据结构之一。在本书的后面部分，我们将更深入地向你介绍所有结构。

在下面的代码中，我们编写了一个简短的函数，能够生成一个长度可设置的随机字符串。然后我们创建一个字典，其键为 "column_1" 到 "column_20"，以及 5 行长度为 50 个字符的随机生成字符串。

```python
import random
import string

def generate_random_string(length: int) -> str:
    return "".join(random.choice(string.ascii_letters) for i in range(length))

data = {}
for i in range(1, 11):
    data[f"column_{i}"] = [generate_random_string(50) for _ in range(5)]

df = pl.DataFrame(data)
```

让我们看看运行代码后这个 DataFrame 的样子：

```python
df
```

```
shape: (5, 10)
┌────────────┬────────────┬────────────┬───┬───────────┬───────────┬───────────┐
│ column_1   │ column_2   │ column_3   │ … │ column_8  │ column_9  │ column_10 │
│ ---        │ ---        │ ---        │   │ ---       │ ---       │ ---       │
│ str        │ str        │ str        │   │ str       │ str       │ str       │
╞════════════╪════════════╪════════════╪═══╪═══════════╪═══════════╪═══════════╡
│ NITxKLUkXv │ vrLgRRjGXL │ ErZIZfRrEq │ … │ beymgYVfd │ bIghJrUqO │ HGdFNGSPa │
│ yOYxtzSnWQ │ QPcPJFsbjj │ jUgWnjTSkj │   │ LsnHFrZmS │ JqRwQUErd │ BmfvCdhzj │
│ …          │ …          │ …          │   │ Vg…       │ Zq…       │ vl…       │
│ MqZmJeOHNK │ ubSBwYOgYk │ HQdUpgsJus │ … │ eCkqtkOlh │ WAXfTTOBr │ vMRyUWIKs │
│ XceAPNdRbO │ fTatOQmkRm │ uscqAuvSfP │   │ sGftkqIII │ PsfVWUnPQ │ NxGcuadnN │
│ …          │ …          │ …          │   │ ox…       │ Fu…       │ Iq…       │
│ HlXQdVFTVL │ ybaZRpdIJh │ VtnYHFRNNA │ … │ LPZvTIIwV │ SkjhgiCfk │ WFNCaqjtg │
│ DbZHFIWPUw │ PzrHJsjSaA │ KCTLizyVyl │   │ UqtjLJOoU │ eDxeEcShL │ aEadCeEDR │
│ …          │ …          │ …          │   │ jW…       │ Rg…       │ Aw…       │
│ dODwyenwQR │ BmfJOHYZkA │ JbXtfyUyNG │ … │ NOtdYhuJy │ dbjtoFjvZ │ yQFKPBjQV │
│ PMqTnmiEzN │ oMfoGlBbBH │ DXbgdKpXjo │   │ yTiStIGcI │ NZlgFFPGW │ vjgyHvJrC │
│ …          │ …          │ …          │   │ jZ…       │ EW…       │ jA…       │
│ IuXzwotCLy │ cZzaPcRNBU │ vTlcINzgBB │ … │ kLtrJblaW │ ZxIcqHlie │ WpcBNWzeo │
│ OyjNrWVpyT │ DfuMHNCJGn │ zoCWOeoaTT │   │ xtcSpyOnC │ MgqgEqCXh │ OXJFltrfa │
│ …          │ …          │ …          │   │ ow…       │ DU…       │ uf…       │
└────────────┴────────────┴────────────┴───┴───────────┴───────────┴───────────┘
```

不幸的是，标准的 DataFrame 输出不适合本书。假设你想让它适合，但仍然想通过缩小显示的文本来查看尽可能多的列。在这种情况下，你可以将显示的列数设置为负一（以打印所有列），并将显示的字符串长度降低到四个。

```python
with pl.Config(tbl_cols=-1, fmt_str_lengths=4):
    print(df)
```

```
shape: (5, 10)
┌─────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┐
│ col │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │ colu… │
│ u…  │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │
│ --- │ str   │ str   │ str   │ str   │ str   │ str   │ str   │ str   │ str   │
│ str │       │       │       │       │       │       │       │       │       │
╞═════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╡
│ NIT │ vrLg… │ ErZI… │ aXoG… │ zQXd… │ BqAF… │ PrRN… │ beym… │ bIgh… │ HGdF… │
│ x…  │       │       │       │       │       │       │       │       │       │
│ MqZ │ ubSB… │ HQdU… │ jvRg… │ zcDr… │ Pees… │ Zqsj… │ eCkq… │ WAXf… │ vMRy… │
│ m…  │       │       │       │       │       │       │       │       │       │
│ HlX │ ybaZ… │ VtnY… │ JFHN… │ EXzX… │ aBdy… │ QkOA… │ LPZv… │ Skjh… │ WFNC… │
│ Q…  │       │       │       │       │       │       │       │       │       │
│ dOD │ BmfJ… │ JbXt… │ rHAq… │ pwJO… │ oRCW… │ OgCG… │ NOtd… │ dbjt… │ yQFK… │
│ w…  │       │       │       │       │       │       │       │       │       │
│ IuX │ cZza… │ vTlc… │ JNjW… │ OEuZ… │ AXWe… │ eQTy… │ kLtr… │ ZxIc… │ WpcB… │
│ z…  │       │       │       │       │       │       │       │       │       │
└─────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
```

紧凑，但显示了所有列。完美。

#### 注意

上下文管理器在底层包含两个关键方法。它们由 `__enter__` 和 `__exit__` 组成，分别在运行指定上下文内的代码之前和之后调用。一个小例子是：

```python
class YourContextManager:
    def __enter__(self):
        print("Entering context")

    def __exit__(self, type , value, traceback):
        print("Exiting context")

with YourContextManager():
    print("Your code")
```

```
Entering context
Your code
Exiting context
```

上下文管理器的一个流行用途是写入或读取文件，可以这样做：

```python
with open("filename.txt", "w") as file:
    file.write("Hello, world!")
```

#### 使用装饰器进行本地配置



如果你想在特定函数调用期间更改配置设置，可以使用 `pl.Config()` 装饰器来装饰该函数。与上下文管理器一样，你可以省略选项中的 `set_` 部分。

```python
@pl.Config(ascii_tables=True)
def write_ascii_frame_to_stdout(df: pl.DataFrame) -> None:
    print(str(df))

@pl.Config(verbose=True)
def function_that_im_debugging(df: pl.DataFrame) -> None:
    # Polars operation you want to see the verbose logging of
    pass
```

### 下载数据集和代码示例

### 总结

在本章中，你学习了如何使用 Docker 和 Jupyter，这两款软件能帮助我们搭建一个工作环境，确保本书中的代码能够运行。你还学习了如何安装 Polars 及其可选依赖项，以及在必要时如何从源代码编译它。最后，你学习了如何调整 Polars 的配置以使其恰到好处。这将使你能够亲自运行 Polars，并开始探索它带来的机遇。在下一章中，你可以通过更深入地了解 Polars 与流行的 DataFrame 库 Spark 和 Pandas 的异同，直接深入其中。

## 第 2 章 数据类型与数据结构

既然你已经对流行的 DataFrame 库与 Polars 之间的差异有了初步了解，现在是时候专注于 Polars 的工作原理了。

数据有各种各样的形状和大小，所有这些都需要存储在内存中才能进行处理。为了容纳你将要处理的所有数据，Polars 实现了 Arrow 内存规范，该规范允许使用一系列数据类型。在本章中，你将了解这些数据类型，我们将详细阐述其中一些不太直观的数据类型。

首先，我们将介绍 Apache Arrow，这是 Polars 用于管理内存数据存储的库。之后，我们将概述可用的不同数据类型。我们将详细阐述一些不太直观的数据类型。最后，我们将介绍 Polars 用于处理所有这些数据类型的数据结构。

### Arrow 数据类型

为了高效地存储数据，Polars 构建在 Apache Arrow 项目之上。

Arrow [自我描述](https://arrow.apache.org/)为“一个用于内存分析的跨语言开发平台”。它定义了一种“与语言无关的列式内存格式，用于扁平和分层数据，组织方式旨在支持在现代硬件（如 CPU 和 GPU）上进行高效的分析操作”。Arrow 开箱即带来了一些优势。

首先，它使用列式格式。列式格式支持顺序访问或扫描的数据邻接性，优化了在连续块中读取大量数据的过程。这样，你就可以以大的、连续的块来存储和读取数据。

除此之外，这种连续的列式布局对向量化友好。它还允许你使用现代的单指令多数据（SIMD）操作，这些操作可以同时对多个数据点执行相同的操作。

为了详细阐述这些优势，我们将引入一个文件柜的比喻：

这在图 2-1 中进行了说明。

![arrow memory buffer](img/arrow-memory-buffer.png)

#### 图 2-1. Arrow 内存缓冲区及其计算优势的示意图

这些优势可以用一个存放销售档案的文件柜来很好地解释。在基于行的格式中，文件柜的每个抽屉都包含关于单次销售的所有必要数据。一个抽屉包含销售对象、销售的商品、销售价格以及销售发生的时间。如果你总是想挖掘出某次销售的所有信息，将所有这些信息捆绑在一起是实用的。

然而，在分析查询中，更常见的是查找销售档案的特定部分，而不是全部。一个例子可能是：你想制作一份包含你前五大客户的报告。这样你就知道应该对哪些客户投入额外精力并加以优待。如果你按照基于行的方式组织文件柜，每个抽屉包含一个客户的档案，那么你将不得不打开每一个抽屉来查看销售总额以及档案属于谁。

当我们按照基于列的方式组织文件柜时，每个抽屉包含所有客户的单一数据类别。这意味着其中一个抽屉将包含所有的销售价格。

顺序读取意味着你可以从抽屉中的第一个文件开始，一直读到下一个，直到到达抽屉末尾。这加快了速度，因为你不必关闭抽屉，去另一个抽屉，打开它，然后寻找相关文件。从价格抽屉中，你可以确定最大客户的档案 ID。为了知道这些客户是谁，你去名字抽屉，浏览文件，直到找到与你刚刚找到的档案 ID 匹配的 5 个名字。这意味着你只需要打开 2 个抽屉，而不是所有抽屉，为你节省了大量的麻烦和时间。

由于这种列式格式，Arrow 提供了 O(1) 或 *常数时间* 的随机访问。这意味着无论数据集变得多大，访问任何单个数据点所需的时间都保持不变。如果我们回到文件柜的类比，这就像我们确切地知道每条信息存储在哪里。不仅是哪个抽屉，还包括抽屉中的确切位置。这意味着你不必在抽屉中搜索，直到找到相关的数据点。对于需要在大型数据集中访问特定数据点的操作来说，这是一个显著的性能优势。

Arrow 支持在许多流行语言中实现。在撰写本文时，这些语言包括：C/GLib、C++、C#、Go、Java、JavaScript、Julia、MATLAB、Python、R、Ruby 和 Rust。不同语言的实现程度可能不同：例如，`Float16` 数据类型并非在所有语言中都已实现。

#### 注意

`Float32` 数据类型是一种 32 位浮点数格式，也称为单精度浮点数。这比 16 位半精度格式更常见，并在范围和精度之间提供了良好的平衡。

这 32 位包含以下信息：

*   第 1 位表示符号位（0 为正，1 为负）

*   第 2-9 位表示分数乘以的指数

*   第 10-32 位表示分数，二进制表示前有一个隐含的前导 1。

计算 `Float32` 值的公式如下：

`(-1)^sign * (1 + fraction) * 2^(exponent - bias)`

`Float32` 的偏置是一个常数值 127。这意味着实际的指数十进制值是通过从指数的二进制表示中减去这个偏置得到的。浮点数使用偏置的原因是为了确保它能够高效地表示非常大和非常小的数字。

例如，考虑以下二进制位表示的浮点数：

`0 10000010 10100000000000000000000`

*   `0` - 表示浮点数为正。

*   `10000010` - 二进制的*指数*，十进制为 130。

*   `10100000000000000000000` - 这是二进制的*分数*部分。它的计算方法是将一个隐含的前导 1（对于规格化数）加到二进制数字上，解释如下：1（隐含的前导 1）加上 `1 * 2^(-1)`（第一位数字，代表 0.5）加上 `0 * 2^(-2)`（第二位数字，由于为 0 而忽略）加上 `1 * 2^(-3)`（第三位数字，代表 0.125）。后续数字为零，对值没有贡献。因此，分数等于 `1 + 0.5 + 0.125 = 1.625`

将这些值代入公式得到：

*   `Float = (-1)⁰ * (1 + 0.5 + 0.125) * 2^((130 - 127))`

*   `Float = 1 * 1.625 * 8`

*   `Float = 13`



许多语言的实现允许你使用一个共享的可变数据集，而无需进行序列化/反序列化。通常，不同语言对数据在内存中比特位的表示方式有不同的实现。这意味着为了在不同语言间匹配数据，你首先需要从一种格式反序列化数据，然后将其序列化为另一种格式。这个转换步骤会耗费时间。Arrow 通过允许所有支持的实现和语言以统一的方式与同一数据集通信来避免这个问题。这种共享可变数据集的方式被称为进程间通信（IPC）。

Polars 的核心是用 Rust 编写的，以利用该语言的性能优势。通过使用 Arrow 的 Rust 实现，Polars 实现了表 2-1 中所示的数据类型。某些数据类型以不同的位大小多次出现。这允许你以更小的内存占用存储适合其范围内的数据。

表 2-1\. Polars 中可用的数据类型

| 分组 | 类型 | 详情 | 范围 |
| --- | --- | --- | --- |
| 基类 | `DataType` | 所有 Polars 数据类型的基类。 |  |
| 数值型 | `Decimal` | 128 位十进制类型，具有可选的精度和非负标度。 | 可以精确表示 38 位有效数字 |
|  | `Float32` | 32 位浮点类型。 | -3.4e+38 到 3.4e+38 |
|  | `Float64` | 64 位浮点类型。 | -1.7e+308 到 1.7e+308 |
|  | `Int8` | 8 位有符号整数类型。 | -128 到 128 |
|  | `Int16` | 16 位有符号整数类型。 | -32,768 到 32,767 |
|  | `Int32` | 32 位有符号整数类型。 | -2,147,483,648 到 2,147,483,647 |
|  | `Int64` | 64 位有符号整数类型。 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
|  | `UInt8` | 8 位无符号整数类型。 | 0 到 255 |
|  | `UInt16` | 16 位无符号整数类型。 | 0 到 65,535 |
|  | `UInt32` | 32 位无符号整数类型。 | 0 到 4,294,967,295 |
|  | `UInt64` | 64 位无符号整数类型。 | 0 到 1.8446744e+19 |
| 时间型 | `Date` | 日历日期类型。使用 Arrow 的 date32 数据类型，自 UNIX 纪元 1970-01-01 以来的天数，表示为 int32。 | -5877641-06-24 到 5879610-09-09 |
|  | `Datetime` | 日历日期和时间类型。使用 int64 编码的精确时间戳，自 UNIX 纪元起。默认单位为微秒。 |  |
|  | `Duration` | 时间持续时间/增量类型。 |  |
|  | `Time` | 一天中的时间类型。 |  |
| 嵌套型 | `Array(*args, **kwargs)` | 固定长度列表类型。 |  |
|  | `List(*args, **kwargs)` | 可变长度列表类型。 |  |
|  | `Struct(*args, **kwargs)` | 结构体类型。 |  |
| 其他 | `Boolean` | 布尔类型，占用 1 位空间。 | True 或 False |
|  | `Binary` | 具有可变长度字节的二进制类型。 |  |
|  | `Categorical` | 字符串集合的分类编码。如果一列包含少量唯一字符串，可以实现更高效的内存使用。 |  |
|  | `Null` | 表示 Null / None 值的类型。 |  |
|  | `Object` | 用于包装任意 Python 对象的类型。 |  |
|  | `String` | UTF-8 编码的可变长度字符串类型。 |  |
|  | `Unknown` | 表示无法静态确定的数据类型值的类型。 |  |

#### 注意

有时在使用 Python 数据创建 DataFrame 时，可能需要添加任意的 Python 数据。一个例子可能是你想在 DataFrame 中存储一个机器学习模型。在这种情况下，会使用`Object`数据类型。这种数据类型允许将任意 Python 对象放入 DataFrame 中。

缺点是，这些数据无法使用常规函数进行处理。不会使用任何优化，因为 Polars 不会使用 Python 来查看数据代表什么。这意味着`Object`列可以被视为 DataFrame 中的乘客，在连接操作中被传递，但不参与优化计算。

通常，当数据可以由另一种数据类型表示时，不鼓励使用`Object`，但它可能有其用例。

#### 注意

在文档中，你可能会发现`Unknown`数据类型。`Unknown`数据类型仅在内部用作占位符，不应在你的代码中使用。

### 嵌套数据类型

你可能已经注意到嵌套数据类型带有参数。这是因为嵌套数据类型是一个特殊的数据类型类别。当一个数据类型可以包含其他数据类型时，它就是嵌套的。参数定义了诸如它可以包含多少个元素以及它包含哪些数据类型等内容。Polars 有三种这样的类型：`Array`、`List`和`Struct`。

`Array`与 Numpy 的`ndarray`非常相似。它是一个由相同数据类型元素组成的集合。除此之外，数组的长度在所有行中必须相同。`Array`接受的参数是数组的宽度和数组中的数据类型。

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
┌───────────────┬───────────────┐
│ array_1       │ array_2       │
│ ---           │ ---           │
│ array[i64, 2] │ array[i64, 3] │
╞═══════════════╪═══════════════╡
│ [1, 3]        │ [1, 7, 3]     │
│ [2, 5]        │ [8, 1, 0]     │
└───────────────┴───────────────┘
```

`List`与`Array`类似，因为它也是由相同数据类型元素组成的集合。然而，与`Array`不同的是，`List`在每一行不必具有相同的长度。请注意，它与 Python 的`list`不同，后者可以包含不同的数据类型。可以通过将数据类型设为`Object`来在列中存储 Python 列表。`List`接受的唯一参数是它包含的数据类型。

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
┌───────────────┬─────────────┐
│ integer_lists │ float_lists │
│ ---           │ ---         │
│ list[i64]     │ list[f64]   │
╞═══════════════╪═════════════╡
│ [1, 2]        │ [1.0, 2.0]  │
│ [3, 4]        │ [3.0, 4.0]  │
└───────────────┴─────────────┘
```

最后，`Struct`是在 Polars 中处理多列的惯用方式。Polars 转换数据的方式是使用表达式。我们将在第 4 章中深入探讨它们，目前你需要知道的是，它们是将输入`Series`映射到输出（也是`Series`类型）的函数：`fn(Series) -> Series`。为了允许表达式使用多列作为输入，可以使用`Struct`数据类型将多列表示为单列。这样，需要多列作为输入的表达式仍然可以满足只接受一个 Series 作为输入的要求。这意味着`Struct`可以包含不同的数据类型，只要它们在行上匹配即可。`Struct`可以使用 Python 字典来构造，如下所示：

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

在 Polars 中，缺失数据始终用`null`表示。这种用于缺失值的`null`适用于*所有数据类型*，包括数值类型。关于缺失值的信息存储在 Arrow 数组的元数据中。

此外，一个值是否缺失存储在其*有效性位图*中，这是一个位，如果值存在则设置为 1，如果缺失则设置为 0。这使你可以使用`null_count()`和`is_null()`等方法廉价地检查一列中有多少个值缺失。

为了演示这一点，我们将创建一个包含一些缺失值的 DataFrame：



### 填充缺失数据

你可以使用 `fill_null()` 方法来填充缺失数据，该方法有多种调用方式：

*   使用单个值
*   使用填充策略
*   使用表达式
*   使用插值法

#### 使用单个值填充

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
┌───────┬─────────────────┐
│ value │ filled_with_lit │
│ ---   │ ---             │
│ i64   │ i64             │
╞═══════╪═════════════════╡
│ null  │ -1              │
│ 2     │ 2               │
│ 3     │ 3               │
│ 4     │ 4               │
│ null  │ -1              │
│ null  │ -1              │
│ 7     │ 7               │
│ 8     │ 8               │
│ 9     │ 9               │
│ null  │ -1              │
└───────┴─────────────────┘
```

#### 使用填充策略

第二种选择是使用填充策略。*填充策略*允许你从以下列表中选择一种插补方法：

*   `None`：不填充缺失值。
*   `forward`：使用前一个非空值填充。
*   `backward`：使用下一个非空值填充。
*   `min`：使用列的最小值填充。
*   `max`：使用列的最大值填充。
*   `mean`：使用列的平均值填充。请注意，此 `mean` 会被转换为列的数据类型，对于整数类型，这意味着小数部分会被截断。
*   `zero`：使用 0 填充。
*   `one`：使用 1 填充。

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
┌───────┬─────────┬──────────┬─────┬─────┬──────┬──────┬─────┐
│ value │ forward │ backward │ min │ max │ mean │ zero │ one │
│ ---   │ ---     │ ---      │ --- │ --- │ ---  │ ---  │ --- │
│ i64   │ i64     │ i64      │ i64 │ i64 │ i64  │ i64  │ i64 │
╞═══════╪═════════╪══════════╪═════╪═════╪══════╪══════╪═════╡
│ null  │ null    │ 2        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ 2     │ 2       │ 2        │ 2   │ 2   │ 2    │ 2    │ 2   │
│ 3     │ 3       │ 3        │ 3   │ 3   │ 3    │ 3    │ 3   │
│ 4     │ 4       │ 4        │ 4   │ 4   │ 4    │ 4    │ 4   │
│ null  │ 4       │ 7        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ null  │ 4       │ 7        │ 2   │ 9   │ 5    │ 0    │ 1   │
│ 7     │ 7       │ 7        │ 7   │ 7   │ 7    │ 7    │ 7   │
│ 8     │ 8       │ 8        │ 8   │ 8   │ 8    │ 8    │ 8   │
│ 9     │ 9       │ 9        │ 9   │ 9   │ 9    │ 9    │ 9   │
│ null  │ 9       │ null     │ 2   │ 9   │ 5    │ 0    │ 1   │
└───────┴─────────┴──────────┴─────┴─────┴──────┴──────┴─────┘
```

#### 使用表达式填充

填充空值的第三种方式是使用表达式，例如 `pl.col("value").mean()`：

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
┌───────┬─────────────────┐
│ value │ expression_mean │
│ ---   │ ---             │
│ i64   │ f64             │
╞═══════╪═════════════════╡
│ null  │ 5.5             │
│ 2     │ 2.0             │
│ 3     │ 3.0             │
│ 4     │ 4.0             │
│ null  │ 5.5             │
│ null  │ 5.5             │
│ 7     │ 7.0             │
│ 8     │ 8.0             │
│ 9     │ 9.0             │
│ null  │ 5.5             │
└───────┴─────────────────┘
```

#### 使用插值法填充

填充空值的第四种也是最后一种方式是使用插值法，例如 `df.interpolate()`：

```python
print(
    df.interpolate()
)
```

```
shape: (10, 1)
┌───────┐
│ value │
│ ---   │
│ f64   │
╞═══════╡
│ null  │
│ 2.0   │
│ 3.0   │
│ 4.0   │
│ 5.0   │
│ 6.0   │
│ 7.0   │
│ 8.0   │
│ 9.0   │
│ null  │
└───────┘
```

> **警告**
>
> `NaN`（意为“非数字”）值在 Polars 中不被视为缺失数据。这些值用于 `Float` 数据类型，以表示运算结果不是数字。
>
> 因此，`NaN` 值在 `null_count()` 或 `fill_null()` 等函数中不被计为 `null` 值。作为替代方案，请使用 `is_nan()` 和 `fill_nan()` 来处理这些值。

### Series、DataFrame 和 LazyFrame

所有这些类型的数据都可以存储在 *Series* 或 *DataFrame* 中。`Series` 是一个由相同数据类型组成的数据列。DataFrame 是一个二维数据结构，它将数据表示为带有行和列的表格。DataFrame 在内部表示为相同长度的 `Series` 的集合。每个 `Series`（因此 DataFrame 中的每一列）在内部都表示为一个 `ChunkedArray`。

`ChunkedArray` 是一个用于存储一系列数据数组的容器类。使用 `ChunkedArray` 而不是包含所有数据的单个数组，可以实现多种优化，包括优化的内存管理。当你向 `ChunkedArray` 添加数据时，数据会被添加到现有对象中。这样 Polars 就不必将数据复制到新对象中，也不必对旧对象进行垃圾回收，从而节省时间。此外，Polars 允许将数据分割成可以单独和并行操作的块，以最大化性能。每个块可以由不同的 CPU 核心处理，从而显著加快计算速度。

> **注意**
>
> 管理这些块优化了 Polars 处理数据的方式。*Rechunking* 是更改 `ChunkedArray` 块大小的过程。在 Polars 中，rechunking 通常指将所有数据放入单个块中。在每个块内，数据在内存中保持连续。在急切模式下，读取数据后会进行 rechunking。这样做是因为假设在急切模式下用户希望对数据进行分析。通常，同一个帧会被查询多次，这使得 rechunking 所花费的额外时间是值得的。当使用惰性求值时，查询优化器会决定何时进行 rechunking。

通常，这是你不需要考虑的事情。只需知道，当在操作中将 `rechunk` 参数设置为 `True` 时，实际上发生了两个操作。在进行基准测试时，需要考虑到这一点。

LazyFrame 是一个惰性求值的 DataFrame。这意味着，DataFrame 是一个包含内存中所有数据的对象，而 LazyFrame 根本不包含任何实际数据。所有应用于它的读取操作和转换在需要之前都不会被求值。在需要最终 DataFrame 之前，它不过是一个包含获取最终结果所需计算步骤的查询图。使用这个图可以利用查询优化器进行多种优化。

我们将在第 5 章深入探讨不同 API 的用法，其中包括 Lazy API。

### 数据类型转换



`Series` 的功能之一是 `cast()`。它能将数据类型从当前类型转换为作为参数提供的类型。假设在解析一个 csv 文件后，其中的所有数据目前都是字符串类型。结合 DataFrame 函数 `.estimated_size()`，我们可以估算一个 DataFrame 占用的内存大小。

```python
string_df = pl.DataFrame({"id": ["10000", "20000", "30000"]})
print(string_df)
print(f"Estimated size: {string_df.estimated_size('b')} bytes")
```

```
shape: (3, 1)
┌───────┐
│ id    │
│ ---   │
│ str   │
╞═══════╡
│ 10000 │
│ 20000 │
│ 30000 │
└───────┘
Estimated size: 15 bytes
```

然而，你知道其中一列只包含数值数据类型，它们可以更高效地存储。更改数据类型看起来会是这样：

```python
int_df = string_df.select(pl.col("id").cast(pl.UInt16))
print(int_df)
print(f"Estimated size: {int_df.estimated_size('b')} bytes")
```

```
shape: (3, 1)
┌───────┐
│ id    │
│ ---   │
│ u16   │
╞═══════╡
│ 10000 │
│ 20000 │
│ 30000 │
└───────┘
Estimated size: 6 bytes
```

这个简单的 `cast` 操作，将数据类型转换为更合适的类型，极大地减少了内存使用量，估计减少了超过 60%！使用最优的数据类型可以带来很多性能优势。

表 表 2-1 显示了相关数据类型的范围。通过选择仍然适用的最小尺寸数据类型，可以优化内存使用。

在上面的例子中，你将 `cast` 函数用作表达式。你也可以在 `DataFrame` 或 `LazyFrame` 上使用它。在这种情况下，你可以使用单个数据类型（所有列都可以映射到该类型）或一个*映射*来一次性转换多个列。这个映射可以是一个 Python 字典，描述哪些列应该被转换为哪种数据类型。键可以是列名或列选择器。以下是使用 `cast()` 函数的方法，首先将所有列转换为一种数据类型：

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
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ u16   │ u16    │
╞═══════╪═══════╪════════╡
│ 10000 │ 1     │ 1      │
│ 20000 │ 2     │ 2      │
│ 30000 │ 3     │ 3      │
└───────┴───────┴────────┘
```

或者使用映射来指定转换特定列：

```python
df.cast({"id": pl.UInt16, "value": pl.Float32, "value2": pl.UInt8})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ f32   │ u8     │
╞═══════╪═══════╪════════╡
│ 10000 │ 1.0   │ 1      │
│ 20000 │ 2.0   │ 2      │
│ 30000 │ 3.0   │ 3      │
└───────┴───────┴────────┘
```

你也可以将特定数据类型转换为其他类型，如下所示：

```python
df.cast({pl.Float64: pl.Float32, pl.String: pl.UInt8})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ i64   │ f32   │ u8     │
╞═══════╪═══════╪════════╡
│ 10000 │ 1.0   │ 1      │
│ 20000 │ 2.0   │ 2      │
│ 30000 │ 3.0   │ 3      │
└───────┴───────┴────────┘
```

最后，你可以使用列选择器来转换列：

```python
import polars.selectors as cs
df.cast({cs.numeric(): pl.UInt16})
```

```
shape: (3, 3)
┌───────┬───────┬────────┐
│ id    │ value │ value2 │
│ ---   │ ---   │ ---    │
│ u16   │ u16   │ str    │
╞═══════╪═══════╪════════╡
│ 10000 │ 1     │ 1      │
│ 20000 │ 2     │ 2      │
│ 30000 │ 3     │ 3      │
└───────┴───────┴────────┘
```

基本的类型转换并不总是能神奇地奏效。在某些情况下，需要使用特殊方法，因为没有额外的知识就无法解析数据。其中一个例子是从 `String` 解析 `DateTime`。在 第 8 章 中，你将了解到允许进行这种更高级转换的方法。

### 结论

在本章中，你学习了以下内容：

*   Polars 底层使用的 Arrow 内存规范。

*   Polars 为数据存储提供的不同数据类型。

*   某些数据类型提供其自身的特殊操作，例如字符串、分类数据和时间相关数据类型。我们将在第 10 章深入探讨这些具体内容。

*   Polars 如何处理缺失数据。

*   Polars 提供的用于处理这些数据的结构：`Series`、`DataFrame` 和 `LazyFrames`。

*   使用 `cast()` 更改数据类型。

这些知识可以用来填充我们的 DataFrame。在下一章中，你将深入了解 Polars 提供的不同 API，以处理这些数据。

## 第 3 章. 即时与延迟 API

在本章中，我们将探讨 Polars 应用程序编程接口（API）的两种不同类型：即时 API 和延迟 API。每种 API 针对特定的用例，并具有独特的性能特征。理解这些 API 对于有效使用 Polars 的数据处理和分析能力至关重要。

即时 API 使用立即执行模型。函数按顺序执行，数据操作实时发生。这种模型非常适合数据探索和迭代任务，在每次操作后提供即时反馈。这种即时性类似于 Pandas 中的用户体验，为熟悉 Pandas 的用户提供了平滑的过渡。

相反，延迟 API 将数据转换的执行推迟到必要时。这种延迟执行允许 Polars 全面优化查询，从而提高性能，尤其是在大规模和性能敏感的场景中。

理解这些 API 的细微差别及其优化策略，对于充分发挥 Polars 在数据分析和操作方面的潜力至关重要。在本章结束时，你将掌握选择适合你需求的 API 并在数据科学项目中有效使用它的知识。

### 即时 API：DataFrame

Polars 中的即时 API 基于立即执行模型运行，其中每个函数都在数据集上按顺序、逐行执行。这种方法对于数据探索和迭代分析特别有效，因为它允许在每一步都与数据进行直接交互。用户在中间结果上执行函数，提供即时反馈和见解，这对于对后续查询做出明智决策非常有价值。这种执行风格与 Pandas 等包提供的体验非常相似，使得对于从 Pandas 工作流过渡或习惯于该工作流的人来说，这是一个熟悉且直观的选择。

在这个例子中，我们将通过一个实际应用来探索 Polars 的即时 API。我们有一个出租车行程数据集，我们的目标是分析数据，找出按每行驶距离收入计算的前三大供应商。让我们逐步分解这个过程，以了解即时 API 如何促进这种分析。请注意，我们使用 `%%time` 单元格魔法来计时并打印代码执行所需的时间。

```python
import polars as pl
```

```python
%%time
trips = pl.read_parquet("data/taxi/yellow_tripdata_*.parquet")  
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
┌──────────┬─────────────────────┐
│ VendorID │ income_per_distance │
│ ---      │ ---                 │
│ i64      │ f64                 │
╞══════════╪═════════════════════╡
│ 1        │ 6.434789            │
│ 6        │ 5.296493            │
│ 5        │ 4.731557            │
└──────────┴─────────────────────┘
```

![1](img/#ch03.html_co_eager_and_lazy_apis_CO1-1)



此函数读取所有匹配 glob 模式的 Parquet 文件。*glob 模式*是一种字符串定义，用于通过匹配模式来指定文件名组。我们将在第 4 章关于读写数据的部分深入探讨这一点。目前，只需知道该数据集由多个文件组成，Polars 会一次性将它们读入 DataFrame。函数 `read_parquet()` 返回一个 DataFrame，该函数使用即时 API 执行。

![2](img/#ch03.html_co_eager_and_lazy_apis_CO1-2)

所有列都按 `VendorID` 进行了求和，因此你可以计算总金额。

![3](img/#ch03.html_co_eager_and_lazy_apis_CO1-3)

根据这些总和，你可以计算每个供应商所有行程的每单位行驶距离的平均收入。

数据排序后，你可以选择前三名，从而回答我们之前的问题：“按每单位行驶距离的收入计算，排名前三的供应商是谁？”

进行此类分析时，通常最好将主要问题分解为更小的部分来处理。这样，你可以在每一步查看数据，这有助于你为后续步骤做出更好的选择。

### 惰性 API：LazyFrame

*惰性 API* 会推迟执行所有选择、过滤和操作，直到实际需要时才执行。这为查询引擎提供了更多关于实际需要哪些数据和转换的信息，并允许进行一系列优化，从而大幅提升性能。我们接下来将讨论这些优化。惰性 API 的最佳用例包括大型复杂数据集以及速度至关重要的性能关键型应用。

接下来，我们将讨论查询规划器应用于惰性查询的一些主要优化。这些优化使得惰性 API 成为这些用例的绝佳选择。

#### LazyFrame 扫描级别优化

第一组优化考虑了扫描级别的数据加载。*扫描级别*是 Polars 从数据源读取数据的执行层。这些优化专注于完全避免读取不会被使用的数据。

*谓词下推*是指通过将列选择尽可能向上游移动来优化查询。这可以防止未使用的列被读入内存。

在这个例子中，我们将探索与刚才用于即时 API 相同的数据集。我们仍然试图找出按每单位行驶距离的收入计算的前三名供应商。不过，这次我们将使用惰性 API：

```
lf = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")  
lf.select(pl.col("trip_distance")).show_graph() 
```

![1](img/#ch03.html_co_eager_and_lazy_apis_CO2-1)

`scan_parquet()` 不会立即从磁盘读取文件。相反，它返回一个 `LazyFrame`，其中只扫描相关的元数据。这些元数据包含诸如模式以及行数和列数等信息。`LazyFrame` 暴露了 Polars 的惰性 API。可用的方法实际上相同，区别在于它只在调用 `.collect()` 时才执行。

![2](img/#ch03.html_co_eager_and_lazy_apis_CO2-2)

这仅选择 `trip_distance` 列，然后使用 `show_graph()` 打印查询计划，以便你可以查看查询引擎中发生了什么。你可以看到在 *π* 背后，首先只有 19 列中的 1 列将被读入内存。

![scan parquet](img/scan-parquet.png)

##### 图 3-1. 扫描出租车数据集并选择单列时生成的查询计划。

*查询计划*需要一些解释：

*   执行的第一步是底部的步骤，因此请从下往上阅读图表。

*   每个方框对应查询计划中的一个阶段。

*   *σ* 代表 SELECTION（选择），表示任何行过滤条件。

*   *π* 代表 PROJECTION（投影），表示选择列的子集。

在图 3-1 中，你可以看到 *π* 包含从 19 个可用列中选择 1 列。在图 3-2 中，你可以看到 *σ* 包含对 `trip_distance` 列的过滤。

接下来是下一个优化，*谓词下推*类似于投影下推，但它专注于过滤行而不是选择列。这有助于避免读取不需要的行。

```
lf.filter(pl.col("trip_distance") > 10).show_graph()
```

![trip distance](img/trip-distance.png)

##### 图 3-2. 过滤 trip_distance 列中的值时生成的查询计划

上面的代码过滤 `trip_distance` 列中大于 10 的值。在图图 3-2 中，你可以看到 *σ* 后面的过滤器。此过滤器将逐行应用。

最后一个是*切片下推*，它仅从扫描级别（数据被读入内存的地方）加载所需的数据切片。与谓词下推类似，它防止读取未使用的行，但不是基于过滤器读取行，而是基于它们是否属于特定数据块来读取行，使用此命令：

```
lf.fetch(n_rows=2)
```

```
shape: (2, 19)
┌──────────┬────────────┬────────────┬───┬────────────┬────────────┬───────────┐
│ VendorID │ tpep_picku │ tpep_dropo │ … │ total_amou │ congestion │ airport_f │
│ ---      │ p_datetime │ ff_datetim │   │ nt         │ _surcharge │ ee        │
│ i64      │ ---        │ …          │   │ ---        │ ---        │ ---       │
│          │ datetime[n │ ---        │   │ f64        │ f64        │ f64       │
│          │ s]         │ datetime[n │   │            │            │           │
│          │            │ s]         │   │            │            │           │
╞══════════╪════════════╪════════════╪═══╪════════════╪════════════╪═══════════╡
│ 1        │ 2022-01-01 │ 2022-01-01 │ … │ 21.95      │ 2.5        │ 0.0       │
│          │ 00:35:40   │ 00:53:29   │   │            │            │           │
│ 1        │ 2022-01-01 │ 2022-01-01 │ … │ 13.3       │ 0.0        │ 0.0       │
│          │ 00:33:43   │ 00:42:07   │   │            │            │           │
└──────────┴────────────┴────────────┴───┴────────────┴────────────┴───────────┘
```

此操作仅在扫描级别获取数据的前两行，并收集该帧，然后作为 DataFrame 返回。

方法 `fetch(10)` 和 `head(10)` 相似但不相同。`fetch(n_rows: int)` 方法将在扫描级别加载前 `n_rows` 行，而 `head(n_rows: int)` 则在最后应用。这意味着当应用 `fetch()` 时，查询计划中的任何聚合结果将与完整运行的结果大相径庭。

另一方面，使用 `head()` 会运行完整的计算，只在最后提取结果。最好使用 `fetch()` 来快速测试查询计划是否能运行，而 `head()` 可用于根据完整数据计算的结果来筛选出前几条结果。

这些下推完全阻止了对实现最终结果非必需的数据执行后续应用的转换。

#### 其他优化

其他优化更侧重于高效计算。为此，我们将创建一个小型 `LazyFrame` 作为运行示例。

```
lazy_df = pl.LazyFrame({
    "foo": [1, 2, 3, 4, 5],
    "bar": [6, 7, 8, 9, 10]
})
```

其中一种优化是*公共子计划消除*。*子计划*或*子树*是查询计划中的一组步骤。当查询计划中的多个子树使用某些操作或文件扫描时，结果会被缓存以便轻松重用。例如：

```
common_subplan = lazy_df.with_columns(pl.col("foo") * 2)

### 在两个独立的表达式中使用公共子计划
expr1 = common_subplan.filter(pl.col("foo") * 2 > 4)
expr2 = common_subplan.filter(pl.col("foo") * 2 < 8)

result = pl.concat([expr1, expr2])

result.show_graph(optimized=False)
result.show_graph()
```

![subplan optimized false](img/subplan-optimized-false.png)

##### 图 3-3. 未优化的查询计划



![子计划优化后为真](img/subplan-optimized-true.png)

##### 图 3-4. 优化后的查询计划

在这里，你通过 `pl.concat()` 方法合并了共享公共子计划的表达式。图 3-3 展示了未优化时的查询。图 3-4 展示了优化后的版本，你可以看到文件只被读取了一次，并且只选择了“foo”列，而在未优化的变体中，文件被读取了两次。之后，应用了不同的过滤器。

#### 注意

在许多情况下，急切 API 实际上在底层调用的是惰性 API，并立即收集结果。这样做的好处是查询规划器仍然可以在查询本身内部进行优化。除此之外，这对维护者来说也更容易，因为急切 API 的方法只是对惰性 API 的薄封装，从而减少了代码重复。

此外，惰性 API 可以在处理数据之前捕获模式错误。查询计划包含了在每一步需要做什么以及结果应该是什么样子的知识。

看下一个例子。你将创建一个包含三个人姓名和年龄的 `LazyFrame`。如果你获取包含 `int` 数据类型的 `age` 列，并将其视为 `str`，你将在任何计算完成之前立即得到一个 `SchemaError`。

```python
ldf = pl.LazyFrame({
    "name": ["Alice", "Bob", "Charlie"],
    "age": [25, 30, 35]
})

erroneous_query = ldf.with_columns(
    pl.col("age").str.slice(1,3).alias("sliced_age")
)

result_df = erroneous_query.collect()
```

```
SchemaError: invalid series dtype: expected `String`, got `i64`
```

这使得查询能够快速失败，并提供一个简短的反馈循环，从而提高编程效率。如果你正在处理大型数据集和长时间运行的查询，你可能需要花费数小时才能遇到这个错误。这种即时反馈可以拯救你的生命！

### 性能差异

我们建议你尝试使用惰性和急切 API 执行相同的查询。这是观察深刻优化效益的好方法。让我们检查一下我们之前在存储为 Parquet 格式的出租车行程记录数据集上运行的急切查询：

```python
%%time
trips = pl.scan_parquet("data/taxi/yellow_tripdata_*.parquet")
sum_per_vendor = trips.group_by("VendorID").sum()
income_per_distance_per_vendor = sum_per_vendor.select(
    "VendorID",
    income_per_distance=pl.col("total_amount") / pl.col("trip_distance")
)
top_three = income_per_distance_per_vendor.sort(
    by="income_per_distance",
    descending=True
).head(3)
top_three.collect()
```

```
CPU times: user 2.01 s, sys: 301 ms, total: 2.31 s
Wall time: 592 ms
shape: (3, 2)
┌──────────┬─────────────────────┐
│ VendorID │ income_per_distance │
│ ---      │ ---                 │
│ i64      │ f64                 │
╞══════════╪═════════════════════╡
│ 1        │ 6.434789            │
│ 6        │ 5.296493            │
│ 5        │ 4.731557            │
└──────────┴─────────────────────┘
```

这返回了相同的 DataFrame，但惰性 API 比急切 API 快大约 10 倍！这就是我们所说的极速。

在 Polars 中，`LazyFrame` 只有在调用 `collect()` 方法时才会被求值并转换为 `DataFrame`。虽然这种惰性求值提供了效率提升，但至关重要的是要注意，后续对 `collect()` 的调用将从头开始重新计算 `LazyFrame`。这意味着相同的计算将被多次运行，而你希望避免这种情况。

我们将创建一个包含两列三行的小型 `LazyFrame`，并假装它是一个具有长计算时间的非常大的数据集。

```python
lf = pl.LazyFrame({"col1": [1,2,3], "col2": [4,5,6]})
### 一些繁重的计算
print(lf.collect())
print(lf.with_columns(pl.col("col1") + 1).collect())  # 重新计算 LazyFrame
```

```
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 1    │ 4    │
│ 2    │ 5    │
│ 3    │ 6    │
└──────┴──────┘
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 2    │ 4    │
│ 3    │ 5    │
│ 4    │ 6    │
└──────┴──────┘
```

### 功能差异

`LazyFrame` 和 `DataFrame` 之间的主要区别在于，在 `LazyFrame` 中，数据在收集之前是不可用的。这意味着某些功能将不可用。我们将在下一节中介绍不同类型的操作，并指出其中的差异。

#### 聚合

所有可以应用于 `DataFrame` 的*聚合*（例如获取列的平均值、最小值和最大值）也可以应用于 `LazyFrame`。这些操作不需要查询规划器预先了解数据，它们将被添加到查询计划中，在数据收集时执行。仅适用于 `DataFrame` 的方法集是*水平聚合*，如 表 3-1 所示。水平聚合是按行跨列应用的操作，例如 `sum_horizontal()`。

表 3-1. DataFrame 与 LazyFrame 的聚合方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.max()` | ✓ | ✓ |
| `.max_horizontal()` | ✓ |  |
| `.mean()` | ✓ | ✓ |
| `.mean_horizontal(…)` | ✓ |  |
| `.median()` | ✓ | ✓ |
| `.min()` | ✓ | ✓ |
| `.min_horizontal()` | ✓ |  |
| `.null_count()` | ✓ | ✓ |
| `.product()` | ✓ |  |
| `.quantile(…)` | ✓ | ✓ |
| `.std(…)` | ✓ | ✓ |
| `.sum()` | ✓ | ✓ |
| `.sum_horizontal(…)` | ✓ |  |
| `.var(…)` | ✓ | ✓ |

#### 属性

在所有可用于 `DataFrame` 的*属性*中，`LazyFrame` 缺少 `shape`、`height` 和 `flags`，如 表 3-2 所示。前两个描述了 `DataFrame` 拥有的列数和行数，这只能在数据可用后才能给出。`flags` 是一个包含指示器的字典，例如列是否已排序，这在内部用于优化。

表 3-2. DataFrame 与 LazyFrame 的属性

| 属性 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.columns` | ✓ | ✓ |
| `.dtypes` | ✓ | ✓ |
| `.flags` | ✓ |  |
| `.height` | ✓ |  |
| `.schema` | ✓ | ✓ |
| `.shape` | ✓ |  |
| `.width` | ✓ | ✓ |

#### 计算

`DataFrame` 具有*计算*方法 `fold()` 和 `hash_rows()`，而 `LazyFrame` 根本没有计算方法。这两种计算都是行级归约。`fold()` 允许你提供一个将两个 Series 归约为一个的函数，而 `hash_rows()` 只是将一行的所有信息哈希为一个 `UInt64` 值。

##### 描述性

`LazyFrame` 唯一的*描述性*方法是 `explain()` 和 `show_graph()`，用于展示查询计划，如 表 3-3 所示。`DataFrame` 有许多方法来展示数据的具体信息，例如 `describe()` 和 `estimated_size()`。

表 3-3. DataFrame 与 LazyFrame 的描述性方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.approx_n_unique()` | ✓ |  |
| `.describe(…)` | ✓ |  |
| `.estimated_size(…)` | ✓ |  |
| `.explain(…)` |  | ✓ |
| `.glimpse()` | ✓ |  |
| `.is_duplicated()` | ✓ |  |
| `.is_empty()` | ✓ |  |
| `.is_unique()` | ✓ |  |
| `.n_chunks()` | ✓ |  |
| `.n_unique(…)` | ✓ |  |
| `.show_graph(…)` |  | ✓ |

#### GroupBy

所有可以应用于 GroupBy 上下文中*组*的方法在两者中都是相同的，只是 `DataFrame` 允许你迭代组，如 表 3-4 所示。

表 3-4. DataFrame 与 LazyFrame 的 GroupBy 方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.__iter__()` | ✓ |  |
| `.agg(…)` | ✓ | ✓ |
| `.all()` | ✓ | ✓ |
| `.apply(…)` | ✓ | ✓ |
| `.count()` | ✓ | ✓ |
| `.first()` | ✓ | ✓ |
| `.head(…)` | ✓ | ✓ |
| `.last()` | ✓ | ✓ |
| `.map_groups(…)` | ✓ | ✓ |
| `.max()` | ✓ | ✓ |
| `.mean()` | ✓ | ✓ |



#### 导出

DataFrame 有多种选项可以将数据导出为不同格式。格式包括 Arrow、Numpy、Pandas、字典、包含结构体的 Series，甚至包含初始化 DataFrame 所需 Python 代码的字符串！由于 LazyFrame 不包含任何数据，因此无法进行导出。

#### 操作与选择

*操作*和*选择*方法是最重要的方法。它们包含了数据操作的核心功能。表 3-5 展示了两种 API 之间的许多差异。

表 3-5. DataFrame 与 LazyFrame 的操作方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.approx_n_unique()` |  | ✓ |
| `.bottom_k(…)` | ✓ | ✓ |
| `.cast(…)` | ✓ | ✓ |
| `.clear(…)` | ✓ | ✓ |
| `.clone()` | ✓ | ✓ |
| `.drop(…)` | ✓ | ✓ |
| `.drop_in_place(…)` | ✓ |  |
| `.drop_nulls(…)` | ✓ | ✓ |
| `.explode(…)` | ✓ | ✓ |
| `.extend(…)` | ✓ |  |
| `.fill_nan(…)` | ✓ | ✓ |
| `.fill_null(…)` | ✓ | ✓ |
| `.filter(…)` | ✓ | ✓ |
| `.find_idx_by_name(…)` | ✓ |  |
| `.first()` |  | ✓ |
| `.gather_every(…)` | ✓ | ✓ |
| `.get_column(…)` | ✓ |  |
| `.get_column_index(…)` | ✓ |  |
| `.get_columns()` | ✓ |  |
| `.group_by(…)` | ✓ | ✓ |
| `.group_by_dynamic(…)` | ✓ | ✓ |
| `.group_by_rolling(…)` | ✓ | ✓ |
| `.head(…)` | ✓ | ✓ |
| `.hstack(…)` | ✓ |  |
| `.insert_at_idx(…)` | ✓ |  |
| `.insert_column(…)` | ✓ |  |
| `.inspect(…)` |  | ✓ |
| `.interpolate()` | ✓ | ✓ |
| `.item(…)` | ✓ |  |
| `.iter_columns()` | ✓ |  |
| `.iter_rows()` | ✓ |  |
| `.iter_slices(…)` | ✓ |  |
| `.join(…)` | ✓ | ✓ |
| `.join_asof(…)` | ✓ | ✓ |
| `.last()` |  | ✓ |
| `.limit(…)` | ✓ | ✓ |
| `.melt(…)` | ✓ | ✓ |
| `.merge_sorted(…)` | ✓ | ✓ |
| `.partition_by()` | ✓ |  |
| `.pipe(…)` | ✓ |  |
| `.pivot(…)` | ✓ |  |
| `.rechunk()` | ✓ |  |
| `.rename(…)` | ✓ | ✓ |
| `.replace(…)` | ✓ |  |
| `.replace_at_idx(…)` | ✓ |  |
| `.replace_column(…)` | ✓ |  |
| `.reverse()` | ✓ | ✓ |
| `.rolling(…)` | ✓ | ✓ |
| `.row()` | ✓ |  |
| `.rows()` | ✓ |  |
| `.rows_by_key(…)` | ✓ |  |
| `.sample(…)` | ✓ |  |
| `.select(…)` | ✓ | ✓ |
| `.select_seq(…)` | ✓ | ✓ |
| `.set_sorted(…)` | ✓ | ✓ |
| `.shift(…)` | ✓ | ✓ |
| `.shift_and_fill(…)` | ✓ | ✓ |
| `.shrink_to_fit(…)` | ✓ |  |
| `.slice(…)` | ✓ | ✓ |
| `.sort(…)` | ✓ | ✓ |
| `.tail(…)` | ✓ | ✓ |
| `.take_every(…)` | ✓ | ✓ |
| `.top_k(…)` | ✓ | ✓ |
| `.to_dummies(…)` | ✓ |  |
| `.to_series(…)` | ✓ |  |
| `.transpose(…)` | ✓ |  |
| `.unique(…)` | ✓ | ✓ |
| `.unnest(…)` | ✓ | ✓ |
| `.unstack(…)` | ✓ |  |
| `.update(…)` | ✓ | ✓ |
| `.upsample(…)` | ✓ |  |
| `.vstack(…)` | ✓ |  |
| `.with_columns(…)` | ✓ | ✓ |
| `.with_columns_seq(…)` | ✓ | ✓ |
| `.with_context(…)` |  | ✓ |
| `.with_row_count(…)` | ✓ | ✓ |

#### 杂项

*杂项*方法是指那些不属于其他任何类别的方法，如表 3-6 所示。

表 3-6. DataFrame 与 LazyFrame 的杂项方法

| 方法 | DataFrame | LazyFrame |
| --- | --- | --- |
| `.cache()` |  | ✓ |
| `.collect(…)` |  | ✓ |
| `.collect_async()` |  | ✓ |
| `.corr(…)` | ✓ |  |
| `.equals(…)` | ✓ |  |
| `.fetch(…)` |  | ✓ |
| `.frame_equal(…)` | ✓ |  |
| `.lazy()` | ✓ | ✓ |
| `.map(…)` |  | ✓ |
| `.map_batches(…)` |  | ✓ |
| `.map_rows(…)` | ✓ |  |
| `.pipe(…)` |  | ✓ |
| `.profile(…)` |  | ✓ |

### 使用 Lazy API 流式模式进行核外计算

Lazy API 提供了一种特殊模式来执行*核外*计算：即通过处理数据*块*来处理那些大到无法放入内存的数据。支持核外计算的惊人之处在于，它将处理数据的障碍从内存大小转移到了硬盘大小，这可能是数量级的差异！你可以通过向 `collect()` 函数传递 `streaming=True` 来触发此模式，将最终结果收集到内存中，或者你可以使用 `.sink_csv(…)`、`.sink_ipc(…)` 或 `.sink_parquet(…)` 将结果写入磁盘。如果你使用 `.collect(streaming=True)`，最终结果必须能放入内存。

在流式模式下，API 以行块的形式读取数据。这个块的大小是根据可用于执行工作的线程数和数据集中的列数来确定的。

你的系统上有多少个线程可用？要找出这个数字，你需要知道你的机器（或你正在工作的容器）默认可用的逻辑 CPU 核心数。运行以下代码可以找到这个数字：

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

#### 注意

理解 Python 环境变量

##### 示例 3-1.

Python 中的环境变量是可以在运行时环境中设置和读取的键值对。它们在几个方面特别有用：

1.  **安全性**：它们提供了一种安全的方式来存储敏感信息，如数据库凭证和 API 密钥，使其远离你的源代码。

2.  **配置**：环境变量允许你在不修改代码的情况下更改 Python 应用程序的行为。例如，你可以设置变量来区分开发和生产环境。

3.  **可移植性**：通过使用环境变量，你可以轻松地将应用程序迁移到不同的环境（本地、预发布、生产），而无需更改代码。

在 Python 中，你可以使用 `os` 模块，特别是 `os.environ` 来访问环境变量。这就像一个字典，你可以使用键来检索值。例如，`os.environ['POLARS_MAX_THREADS']` 会给你 Polars 允许使用的线程数。

要确定块大小，请使用以下公式：

$${\mathtt{t}\mathtt{h}\mathtt{r}\mathtt{e}\mathtt{a}\mathtt{d}}\_{\mathtt{f}\mathtt{a}\mathtt{c}\mathtt{o}\mathtt{r}} = \max\left\{ {\frac{12}{\mathtt{n}\_{\mathtt{t}\mathtt{h}\mathtt{r}\mathtt{e}\mathtt{a}\mathtt{d}\mathtt{s}}},1} \right\}$$$${\mathtt{c}\mathtt{h}\mathtt{u}\mathtt{n}\mathtt{k}}\_{\mathtt{s}\mathtt{i}\mathtt{z}\mathtt{e}} = \max\left\{ {\frac{50000}{\mathtt{n}\_{\mathtt{c}\mathtt{o}\mathtt{l}\mathtt{s}}*{\mathtt{t}\mathtt{h}\mathtt{r}\mathtt{e}\mathtt{a}\mathtt{d}}\_{\mathtt{f}\mathtt{a}\mathtt{c}\mathtt{o}\mathtt{r}}},1000} \right\}$$

让我们分解一下：

如果你有 12 个或更多线程，`thread_factor` 将为 1；如果你有更少的线程，它将大于 1。这意味着可用的线程越多，`thread_factor` 就越小。

![线程因子](img/thread-factor.png)

##### 图 3-5. 线程因子

此代码将块大小设置为最大值 1000，或 `(50000 / n_cols * thread_factor)`。

如果线程因子增加（当可用线程较少时会发生这种情况），块大小也会增加。这意味着如果有更多可用线程，块大小将会缩小。其思想是同时处理更多的数据块，使用更多的内存。

如果数据集中的列更多，块大小也会减小，因为每行包含更多数据（因此使用更多内存）。



不过，可以覆盖流式处理的分块大小。如果 Polars 默认确定的分块大小仍然导致内存问题，这可能是必要的。你可以通过以下配置设置来实现：

```
pl.Config.set_streaming_chunk_size(1000)
```

### 技巧与窍门

在下一节中，我们将介绍一些技巧和窍门。其中大部分在你日常使用 Polars 时会非常实用。这类信息通常不会出现在文档中，但能让你的生活轻松很多。

#### 在 LazyFrame 和 DataFrame 之间转换

![df to lf](img/df-to-lf.png)

##### 图 3-6. 切换到另一种 API 的操作

你可以通过单个命令在两种 API 之间切换，如 图 3-6 所示。

你可以通过在 `DataFrame` 或返回 `DataFrame` 的方法后面添加 `.lazy()`，从即时 API 切换到惰性 API。这不会执行任何计算，而是告诉查询规划器将内存中的数据作为新查询计划的起点。

你可以通过在 `LazyFrame` 或返回 `LazyFrame` 的函数上调用 `.collect()`，从惰性 API 切换到即时 API。这会执行为该 `LazyFrame` 构建的查询计划，触发计算。之后，结果将存储在 RAM 中。如果你使用流式模式，不调用 `.collect()` 而是调用 `.sink_parquet()`，结果将写入磁盘。

#### 连接 DataFrame 和 LazyFrame

在 Polars 中执行连接操作时，涉及的数据结构*必须是相同类型*。具体来说，你不能直接将 `DataFrame` 与 `LazyFrame` 进行连接。例如，如果你有一个包含元数据的小型 `DataFrame`，想要连接到一个存储在 `LazyFrame` 中的大型数据集，你可能需要这样做。

以下代码片段会导致错误：

```
lf = pl.LazyFrame({"id": [1,2,3], "value1": [4,5,6]})
df = pl.DataFrame({"id": [1,2,3], "value2": [7,8,9]})

lf.join(df, on="id")
```

```
TypeError: expected `other` join table to be a LazyFrame, not a 'DataFrame'
```

幸运的是，解决这个问题很简单。你可以通过附加 `.lazy()` 使 `DataFrame` 变为惰性，或者使用 `.collect()` 将 `LazyFrame` 具体化。我们建议坚持使用惰性 API 以获得更好的性能和效率。

以下是通过使 `DataFrame` 变为惰性来成功执行连接的方法：

```
lf = pl.LazyFrame({"id": [1,2,3], "value1": [4,5,6]})
df = pl.DataFrame({"id": [1,2,3], "value2": [7,8,9]})

lf.join(df.lazy(), on="id")
```

```
<LazyFrame [3 cols, {"id": Int64 … "value2": Int64}] at 0x284228A90>
```

在第一个输出中我们得到了 `TypeError`，现在我们得到了一个有效的 `LazyFrame`！

#### 缓存中间阶段

为避免不必要的重复计算，你可以通过在繁重计算后链接 `.collect().lazy()` 将 `LazyFrame` 缓存在内存中。这将评估 `LazyFrame`，将其保留在内存中，并返回一个新的 `LazyFrame`，指向存储在 RAM 中的具体化数据。

以下是如何优化上述示例的方法：

```
lf = pl.LazyFrame({"col1": [1,2,3], "col2": [4,5,6]})
### 一些繁重的计算
lf = lf.collect().lazy()
print(lf.collect())
print(lf.with_columns(pl.col("col1") + 1).collect())  # 利用缓存的 LazyFrame
```

```
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 1    │ 4    │
│ 2    │ 5    │
│ 3    │ 6    │
└──────┴──────┘
shape: (3, 2)
┌──────┬──────┐
│ col1 │ col2 │
│ ---  │ ---  │
│ i64  │ i64  │
╞══════╪══════╡
│ 2    │ 4    │
│ 3    │ 5    │
│ 4    │ 6    │
└──────┴──────┘
```

这种模式在处理资源密集型计算时可能是一个救星，因为它使你能够利用惰性求值的好处，同时减轻其计算上的缺点。

### 结论

在本章中，我们介绍了 Polars 中的即时 API 和惰性 API。除了其他内容，你还学到了：

*   即时 API 及其在 Polars 中表示为 `DataFrame`。

*   惰性 API 及其在 Polars 中表示为 `LazyFrame`。

*   每种 API 的最佳用例。

*   惰性 API 中可能的优化。

*   即时 API 和惰性 API 之间的功能差异。

*   惰性 API 流式模式，它允许你使用超出 RAM 大小的数据集进行核外计算。

*   一些实用技巧，例如如何使用缓存避免多次计算同一个 `LazyFrame`，以及如何连接 `DataFrame` 和 `LazyFrame`。

有了这些知识，你可以确定哪种 API 最适合你的用例。现在是时候学习如何将数据从文件加载到我们在本章讨论的结构中了。下一章是关于从不同文件格式读取和写入数据。

## 第 4 章. 读取和写入数据

既然你已经了解了一些基本概念，如数据类型和不同的 API，你就可以学习处理外部数据源了。这包括从文件和数据库将数据读入 Polars。我们还将介绍如何将结果写入文件和数据库。在本章结束时，你将能够开始处理自己的数据。我们鼓励你尽快开始使用自己的数据，因为这将使学习 Polars 不仅更愉快，而且更有效。

因为外部数据可能来自各种地方，以各种方式呈现，Polars 有超过 30 个与读取数据相关的函数，这些函数接受许多参数。在本章中涵盖每个函数和每个参数将是具有挑战性的，更重要的是，极其枯燥。这就是[官方 API 文档](https://pola-rs.github.io/polars/py-polars/html/reference/)的用途。相反，我们将专注于你最可能遇到的格式和情况。

在本章中，你将学习如何：

*   读取和写入多种格式的数据，包括 CSV、Excel 和 Parquet

*   使用通配符高效处理多个文件

*   正确读取缺失值

*   处理字符编码

*   以即时和惰性方式读取数据

我们使用了几个额外的包：

*   `xlsx2csv` 用于读取 Excel 电子表格

*   `chardet` 用于确定文件的字符编码

*   `connectorx` 用于连接数据库

*   `pyarrow` 用于读取 PyArrow 数据集

第 1 章有关于如何安装这些包的说明。

为了演示处理各种数据格式，本章使用了大量数据集。获取相应文件的说明在第 1 章。我们假设你已将文件放在 *data* 子目录中。

像往常一样，我们从导入 Polars 开始：

```
import polars as pl
```

### 读取 CSV 文件

我们将从逗号分隔值（CSV）开始，这是编程、数据分析和科学研究中最普遍的文件格式。尽管它很普遍，但它并非没有缺陷。当你拿到一个扩展名为 *.csv* 的文件时，你无法知道里面是什么：

*   分隔符是逗号、制表符、分号还是其他东西？

*   字符编码是 UTF-8、ASCII 还是其他东西？

*   有包含列名的表头吗？它有多少行？

*   缺失值是如何表示的？

*   值是否被正确引用？

Polars 可以处理所有这些情况，但可能需要一些试错。

想象一下，我们有一个简单的 CSV 文件，比如 `data/penguins.csv`。在我们立即将此数据加载到 Polars 之前，让我们使用命令行工具 `cat` 查看文件的原始内容（注意输出被截断了）：

```
$ cat data/penguins.csv
```

```
"rowid","species","island","bill_length_mm","bill_depth_mm","flipper_length_mm"…
"1","Adelie","Torgersen",39.1,18.7,181,3750,"male",2007
"2","Adelie","Torgersen",39.5,17.4,186,3800,"female",2007
"3","Adelie","Torgersen",40.3,18,195,3250,"female",2007
"4","Adelie","Torgersen",NA,NA,NA,NA,NA,2007
… 还有 340 行
```



乍一看，这个 CSV 文件确实显得相当直接。第一行是表头，分隔符是逗号，这与 Polars 的默认设置相符。此外，字符编码与 UTF-8 兼容。（稍后会详细讨论这一点。）这让我们有足够的信心将数据集读入 Polars DataFrame：

```python
penguins = pl.read_csv("data/penguins.csv")
penguins
```

```
shape: (344, 9)
┌───────┬───────────┬───────────┬───┬─────────────┬────────┬──────┐
│ rowid │ species   │ island    │ … │ body_mass_g │ sex    │ year │
│ ---   │ ---       │ ---       │   │ ---         │ ---    │ ---  │
│ i64   │ str       │ str       │   │ str         │ str    │ i64  │
╞═══════╪═══════════╪═══════════╪═══╪═════════════╪════════╪══════╡
│ 1     │ Adelie    │ Torgersen │ … │ 3750        │ male   │ 2007 │
│ 2     │ Adelie    │ Torgersen │ … │ 3800        │ female │ 2007 │
│ 3     │ Adelie    │ Torgersen │ … │ 3250        │ female │ 2007 │
│ 4     │ Adelie    │ Torgersen │ … │ NA          │ NA     │ 2007 │
│ 5     │ Adelie    │ Torgersen │ … │ 3450        │ female │ 2007 │
│ …     │ …         │ …         │ … │ …           │ …      │ …    │
│ 340   │ Chinstrap │ Dream     │ … │ 4000        │ male   │ 2009 │
│ 341   │ Chinstrap │ Dream     │ … │ 3400        │ female │ 2009 │
│ 342   │ Chinstrap │ Dream     │ … │ 3775        │ male   │ 2009 │
│ 343   │ Chinstrap │ Dream     │ … │ 4100        │ male   │ 2009 │
│ 344   │ Chinstrap │ Dream     │ … │ 3775        │ female │ 2009 │
└───────┴───────────┴───────────┴───┴─────────────┴────────┴──────┘
```

看起来这个 CSV 文件已被正确读取，但有一个问题：“NA”值未被解释为缺失值。我们将在下一节修复这个问题。

如果你的 CSV 文件有所不同，那么表 4-1 中列出的参数可能会有所帮助。

表 4-1. 函数`pl.read_csv()`的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件或类文件对象的路径。 |
| `has_header` | 指示数据集的第一行是否为表头。 |
| `columns` | 要选择的列。接受列索引列表（从零开始）或列名列表。 |
| `separator` | 用作文件中分隔符的单字节字符。 |
| `skip_rows` | 在跳过一定行数后开始读取。 |
| `null_values` | 要解释为空值的值。 |
| `encoding` | 默认值：`utf8`。`utf8-lossy`表示无效的 UTF-8 值将被替换为`�`字符。当使用`utf8`或`utf8-lossy`以外的编码时，输入首先在内存中用 Python 解码。 |

### 正确解析缺失值

数据集中存在缺失值是相当常见的。不幸的是，对于 CSV 等纯文本格式，没有标准的方式来表示这些值。我们在实践中见过的表示方式包括`NULL`、`Nil`、`None`、`NA`、`N/A`、`NaN`、`999999`和空字符串。

默认情况下，Polars 仅将空字符串解释为缺失值。任何其他表示方式都需要作为字符串（或字符串列表）显式传递给`null_values`参数。那么，让我们来修复`data/penguins.csv`中的这些缺失值：

```python
penguins = pl.read_csv("data/penguins.csv", null_values="NA")
penguins
```

```
shape: (344, 9)
┌───────┬───────────┬───────────┬───┬─────────────┬────────┬──────┐
│ rowid │ species   │ island    │ … │ body_mass_g │ sex    │ year │
│ ---   │ ---       │ ---       │   │ ---         │ ---    │ ---  │
│ i64   │ str       │ str       │   │ i64         │ str    │ i64  │
╞═══════╪═══════════╪═══════════╪═══╪═════════════╪════════╪══════╡
│ 1     │ Adelie    │ Torgersen │ … │ 3750        │ male   │ 2007 │
│ 2     │ Adelie    │ Torgersen │ … │ 3800        │ female │ 2007 │
│ 3     │ Adelie    │ Torgersen │ … │ 3250        │ female │ 2007 │
│ 4     │ Adelie    │ Torgersen │ … │ null        │ null   │ 2007 │
│ 5     │ Adelie    │ Torgersen │ … │ 3450        │ female │ 2007 │
│ …     │ …         │ …         │ … │ …           │ …      │ …    │
│ 340   │ Chinstrap │ Dream     │ … │ 4000        │ male   │ 2009 │
│ 341   │ Chinstrap │ Dream     │ … │ 3400        │ female │ 2009 │
│ 342   │ Chinstrap │ Dream     │ … │ 3775        │ male   │ 2009 │
│ 343   │ Chinstrap │ Dream     │ … │ 4100        │ male   │ 2009 │
│ 344   │ Chinstrap │ Dream     │ … │ 3775        │ female │ 2009 │
└───────┴───────────┴───────────┴───┴─────────────┴────────┴──────┘
```

#### 注意

当 DataFrame 以 ASCII 形式呈现时（例如在本书中），所有字符串都显示为不带引号。这意味着你无法通过视觉检查缺失值是否被正确解释。

当你使用 Jupyter Notebook 时，你会得到 DataFrame 的 HTML 渲染。在这里，缺失值显示为不带引号的“null”，而常规字符串则显示为带引号。

如果你不确定所有缺失值是否都已正确解析，可以使用`null_count()`方法以编程方式计算它们：

```python
(
    penguins
    .null_count()
    .transpose(include_header=True, column_names=["null_count"]) 
)
```

```
shape: (9, 2)
┌───────────────────┬────────────┐
│ column            │ null_count │
│ ---               │ ---        │
│ str               │ u32        │
╞═══════════════════╪════════════╡
│ rowid             │ 0          │
│ species           │ 0          │
│ island            │ 0          │
│ bill_length_mm    │ 2          │
│ bill_depth_mm     │ 2          │
│ flipper_length_mm │ 2          │
│ body_mass_g       │ 2          │
│ sex               │ 11         │
│ year              │ 0          │
└───────────────────┴────────────┘
```

![1](img/#ch04.html_co_reading_and_writing_data_CO1-1)

我们转置输出以更好地概览所有计数。

### 读取非 UTF-8 编码的文件

每个文本文件都有特定的*字符编码*。字符编码是一种为字符集中的每个字符分配唯一代码的系统，使它们能够被计算机表示和处理。

Polars 假设 CSV 文件以 UTF-8 编码，这是一种广泛使用的编码。UTF-8 可以表示 Unicode 标准中的任何字符，该标准包含了来自多种语言（包括现代和历史语言）的大量字符，以及各种符号。

如果你尝试读取一个编码不同于 UTF-8 的 CSV 文件，理想情况下^(1)你会得到一个错误，就像我们在这里用`data/directors.csv`遇到的情况一样：

```python
pl.read_csv("data/directors.csv")
```

```
ComputeError: could not parse `����` as dtype `str` at column 'name' (column num
ber 1)

The current offset in the file is 19 bytes.

You might want to try:
- increasing `infer_schema_length` (e.g. `infer_schema_length=10000`),
- specifying correct dtype with the `dtypes` argument
- setting `ignore_errors` to `True`,
- adding `����` to the `null_values` list.

Original error: ```invalid utf-8 sequence```
```

显然，`data/directors.csv`不是以 UTF-8 编码的。

如果你开始猜测编码，最终可能会使用一个不会让 Polars 报错的编码，但文件中的字节仍然可能被错误地解释。如果你不熟悉该语言，那么很难发现问题所在。

现在，假设有人告诉你，你的文件包含导演的名字，包括一些亚洲名字。你最好的猜测是尝试一种对中文字符常用的编码：

```python
pl.read_csv("data/directors.csv", encoding="EUC-CN")
```

```
shape: (4, 3)
┌───────────┬──────┬──────────┐
│ name      │ born │ country  │
│ ---       │ ---  │ ---      │
│ str       │ i64  │ str      │
╞═══════════╪══════╪══════════╡
│ 考侯      │ 1930 │ 泣塑     │
│ Verhoeven │ 1938 │ オランダ │
│ 弟宏      │ 1942 │ 泣塑     │
│ Tarantino │ 1963 │ 势柜     │
└───────────┴──────┴──────────┘
```



这方法奏效了。但真的吗？当你通过翻译（例如使用你最喜欢的搜索引擎）将第一个国家从中文翻译成英文来验证时，它显示的是“哭泣的塑料”。什么？我们从未听说过这个国家！

与其猜测编码，不如让 `chardet` 包来检测它。下面的函数返回给定文件名的编码。让我们将此函数应用于我们的 CSV 文件：

```python
import chardet

def detect_encoding(filename: str) -> str:
    """Return the most probable character encoding for a file."""
    with open(filename, "rb") as f:
        raw_data = f.read()
        result = chardet.detect(raw_data)
        return result["encoding"]

detect_encoding("data/directors.csv")
```

```
'EUC-JP'
```

所以 `chardet` 检测到了不同的编码——一种常用于日文字符的编码。让我们尝试使用 Polars 的 “EUC-JP” 编码：

```python
pl.read_csv("data/directors.csv", encoding="EUC-JP")
```

```
shape: (4, 3)
┌───────────┬──────┬──────────┐
│ name      │ born │ country  │
│ ---       │ ---  │ ---      │
│ str       │ i64  │ str      │
╞═══════════╪══════╪══════════╡
│ 深作      │ 1930 │ 日本     │
│ Verhoeven │ 1938 │ オランダ │
│ 宮崎      │ 1942 │ 日本     │
│ Tarantino │ 1963 │ 米国     │
└───────────┴──────┴──────────┘
```

现在这是正确的。相信我们，我们检查过了。

结论：你最好不要猜测文件的编码。这不仅适用于 CSV 文件，也适用于所有基于文本的文件，包括 JSON、XML 和 HTML。

### 读取 Excel 电子表格

虽然 CSV 在数据密集型、程序化和分析性场景中很常见，但 Excel 电子表格在商业场景中很常见，这些场景通常涉及手动数据检查、数据录入和基本分析。

它们可以包含复杂的数据、标记、公式和图表。尽管这些功能对商业应用很有用，但它们可能会妨碍将电子表格读入 Polars。理想情况下，电子表格应该只包含矩形形状的数据，就像 CSV 文件一样。

要将 Excel 电子表格读入 DataFrame，Polars 使用 `xlsx2csv` 包。（有关如何安装此包的说明可以在第 1 章中找到。）让我们读取 `data/top-2000-2023.xlsx`，这是一个来自 Top2000 的电子表格，Top2000 是一个荷兰年度广播节目。它包含了 2023 年由该电台听众投票选出的 2,000 首最受欢迎的歌曲。

```python
songs = pl.read_excel("data/top2000-2023.xlsx") 
songs
```

```
shape: (2_001, 4)
| positie | titel                 | artiest        | jaar |
| ---     | ---                   | ---            | ---  |
| i64     | str                   | str            | i64  |
|---------|-----------------------|----------------|------|
| null    | null                  | null           | null |
| 1       | Bohemian Rhapsody     | Queen          | 1975 |
| 2       | Roller Coaster        | Danny Vera     | 2019 |
| 3       | Hotel California      | Eagles         | 1977 |
| 4       | Piano Man             | Billy Joel     | 1974 |
| …       | …                     | …              | …    |
| 1996    | Charlie Brown         | Coldplay       | 2011 |
| 1997    | Beast Of Burden       | Bette Midler   | 1984 |
| 1998    | It Was A Very Good Y… | Frank Sinatra  | 1968 |
| 1999    | Hou Van Mij           | 3JS            | 2008 |
| 2000    | Drivers License       | Olivia Rodrigo | 2021 |
```

![1](img/#ch04.html_co_reading_and_writing_data_CO2-1)

荷兰语列名翻译为位置、标题、艺术家和年份。（有趣的事实：荷兰语是仅次于弗里斯语的英语最亲近的亲属。）

我们的电子表格只有一个缺陷：表头跨越两行。（注意第一行只包含缺失值。）这可以如下修复：

```python
songs_fixed = pl.read_excel(
    "data/top2000-2023.xlsx", read_options={"skip_rows_after_header": 1}
)
songs_fixed
```

```
shape: (2_000, 4)
┌─────────┬───────────────────────┬────────────────┬──────┐
│ positie │ titel                 │ artiest        │ jaar │
│ ---     │ ---                   │ ---            │ ---  │
│ i64     │ str                   │ str            │ i64  │
╞═════════╪═══════════════════════╪════════════════╪══════╡
│ 1       │ Bohemian Rhapsody     │ Queen          │ 1975 │
│ 2       │ Roller Coaster        │ Danny Vera     │ 2019 │
│ 3       │ Hotel California      │ Eagles         │ 1977 │
│ 4       │ Piano Man             │ Billy Joel     │ 1974 │
│ 5       │ Fix You               │ Coldplay       │ 2005 │
│ …       │ …                     │ …              │ …    │
│ 1996    │ Charlie Brown         │ Coldplay       │ 2011 │
│ 1997    │ Beast Of Burden       │ Bette Midler   │ 1984 │
│ 1998    │ It Was A Very Good Y… │ Frank Sinatra  │ 1968 │
│ 1999    │ Hou Van Mij           │ 3JS            │ 2008 │
│ 2000    │ Drivers License       │ Olivia Rodrigo │ 2021 │
└─────────┴───────────────────────┴────────────────┴──────┘
```

我们传递给 `pl.read_excel()` 的额外参数是一个参数字典，这些参数将传递给 `pl.read_csv()`。这是因为，在底层，Excel 电子表格首先被转换为 CSV 文件。表 4-2 列出了一些其他常用参数。

表 4-2. 函数 `pl.read_excel()` 的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件或类文件对象的路径。 |
| `sheet_id` | 要转换的工作表编号（0 表示所有工作表）。如果未指定此参数或 `sheet_name`，则默认为 1。 |
| `sheet_name` | 要转换的工作表名称。不能与 `sheet_id` 同时使用。 |
| `xlsx2csv_options` | 传递给 `xlsx2csv.Xlsx2csv()` 的额外选项。例如：`{"skip_empty_lines": True}` |
| `read_csv_options` | 传递给 `pl.read_csv()` 的额外选项，用于解析由 `xlsx2csv.Xlsx2csv().convert()` 返回的 CSV 文件。 |

Polars 仅支持扩展名为 `*.xlsx` 的 Excel 电子表格。如果你发现 `pl.read_excel()` 不适用于你的电子表格文件，我们建议你尝试 Pandas 函数 `pd.read_excel()`。除了 `*.xlsx`，此函数还支持 `*.xls`、`*.xlsm`、`*.xlsb`、`*.odf`、`*.ods` 和 `*.odt`。本章稍后，在“其他文件格式”中，我们将解释如何将 Pandas DataFrame 转换为 Polars DataFrame。

### 处理多个文件

如果你的数据分布在多个文件中，并且这些文件都具有相同的格式和模式，你可能能够一次性读取它们。

例如，让我们考虑三家公司的每日股票信息：ASML Holding N.V. (ASML)、NVIDIA Corporation (NVDA) 和 Taiwan Semiconductor Manufacturing Company Limited (TSM)。数据被分割成多个 CSV 文件，这样我们每个公司每年有一个文件。文件按照 `data/stock/<symbol>/<year>.csv` 的模式命名。例如：`data/stock/nvda/2010.csv` 和 `data/stock/asml/2022.csv`。

因为这些文件具有相同的格式和模式，我们可以使用 *globbing 模式*。Globbing 模式可以包含特殊字符，例如星号 (`*`)、问号 (`?`) 或方括号 (`[]`)，它们充当通配符。星号匹配字符串中的零个或多个字符，而问号恰好匹配一个字符。例如，模式 `*.csv` 将匹配任何以 `*.csv` 结尾的文件名，而模式 `file?.csv` 将匹配像 `file1.csv` 或 `fileA.csv` 这样的文件，但不匹配 `file12.csv`。要匹配某个集合或范围内的一个字符，你可以使用方括号。例如，`file-[ab].csv` 匹配 `file-a.csv` 和 `file-b.csv`。模式 `file-[0-9].csv` 匹配 `file-0.csv`、`file-1.csv`、`file-2.csv` 直到 `file-9.csv`。

要读取 2010 年至 2019 年的 NVIDIA 股票数据，请使用以下模式：

```python
pl.read_csv("data/stock/nvda/201[0-9].csv")
```

```
shape: (2_516, 8)
┌────────┬────────────┬───────────┬───┬───────────┬───────────┬──────────┐



要读取 `data/stock` 目录下的所有 CSV 文件，可以使用双星号，因为它们位于不同的子目录中：

```python
all_stocks = pl.read_csv("data/stock/*/*.csv")

all_stocks
```

```
shape: (18_476, 8)

┌────────┬────────────┬────────────┬───┬────────────┬────────────┬──────────┐

│ symbol │ date       │ open       │ … │ close      │ adj close  │ volume   │

│ ---    │ ---        │ ---        │   │ ---        │ ---        │ ---      │

│ str    │ str        │ f64        │   │ f64        │ f64        │ i64      │

╞════════╪════════════╪════════════╪═══╪════════════╪════════════╪══════════╡

│ ASML   │ 1999-01-04 │ 11.765625  │ … │ 12.140625  │ 7.5722     │ 1801867  │

│ ASML   │ 1999-01-05 │ 11.859375  │ … │ 13.96875   │ 8.712416   │ 8241600  │

│ ASML   │ 1999-01-06 │ 14.25      │ … │ 16.875     │ 10.525064  │ 16400267 │

│ ASML   │ 1999-01-07 │ 14.742188  │ … │ 16.851563  │ 10.510445  │ 17722133 │

│ ASML   │ 1999-01-08 │ 16.078125  │ … │ 15.796875  │ 9.852628   │ 10696000 │

│ …      │ …          │ …          │ … │ …          │ …          │ …        │

│ TSM    │ 2023-06-26 │ 102.019997 │ … │ 100.110001 │ 100.110001 │ 8560000  │

│ TSM    │ 2023-06-27 │ 101.150002 │ … │ 102.080002 │ 102.080002 │ 9732000  │

│ TSM    │ 2023-06-28 │ 100.5      │ … │ 100.919998 │ 100.919998 │ 8160900  │

│ TSM    │ 2023-06-29 │ 101.339996 │ … │ 100.639999 │ 100.639999 │ 7383900  │

│ TSM    │ 2023-06-30 │ 101.400002 │ … │ 100.919998 │ 100.919998 │ 11701700 │

└────────┴────────────┴────────────┴───┴────────────┴────────────┴──────────┘
```

如果你无法通过通配符模式来表达要读取的文件，那么可以使用手动方法：

1.  构建要读取的文件名列表。

2.  使用相应的 Polars 函数（例如 `pl.read_csv()`）读取这些文件。

3.  使用 `pl.concat()` 函数合并 Polars DataFrame。

下面是一个示例，我们读取所有闰年的 ASML 股票数据：

```python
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

```python
pl.concat(pl.read_csv(f) for f in filenames)
```

```
shape: (1_512, 8)

┌────────┬────────────┬────────────┬───┬────────────┬────────────┬─────────┐

│ symbol │ date       │ open       │ … │ close      │ adj close  │ volume  │

│ ---    │ ---        │ ---        │   │ ---        │ ---        │ ---     │

│ str    │ str        │ f64        │   │ f64        │ f64        │ i64     │

╞════════╪════════════╪════════════╪═══╪════════════╪════════════╪═════════╡

│ ASML   │ 2000-01-03 │ 43.875     │ … │ 43.640625  │ 27.218985  │ 1121600 │

│ ASML   │ 2000-01-04 │ 41.953125  │ … │ 40.734375  │ 25.406338  │ 968800  │

│ ASML   │ 2000-01-05 │ 39.28125   │ … │ 39.609375  │ 24.704666  │ 1458133 │

│ ASML   │ 2000-01-06 │ 36.75      │ … │ 37.171875  │ 23.184378  │ 3517867 │

│ ASML   │ 2000-01-07 │ 36.867188  │ … │ 38.015625  │ 23.710632  │ 1631200 │

│ …      │ …          │ …          │ … │ …          │ …          │ …       │

│ ASML   │ 2020-12-24 │ 478.950012 │ … │ 483.089996 │ 471.932404 │ 271900  │

│ ASML   │ 2020-12-28 │ 487.140015 │ … │ 480.23999  │ 469.148193 │ 449300  │

│ ASML   │ 2020-12-29 │ 489.450012 │ … │ 484.01001  │ 472.831177 │ 377200  │

│ ASML   │ 2020-12-30 │ 488.130005 │ … │ 489.910004 │ 478.594879 │ 381900  │

│ ASML   │ 2020-12-31 │ 490.0      │ … │ 487.720001 │ 476.455444 │ 312700  │

└────────┴────────────┴────────────┴───┴────────────┴────────────┴─────────┘
```

### 读取 Parquet

Parquet 格式是一种列式存储文件格式，针对 Apache Spark、Apache Hive 以及 Polars 等大数据处理框架的使用进行了优化。它提供了高效的压缩和编码方案，从而提升性能并减少存储空间。

与 CSV 和 Excel 等基于行的格式相比，Parquet 在读写大型数据集时效率更高，尤其是在查询特定列时。此外，Parquet 支持复杂的嵌套数据结构，而 CSV 和 Excel 通常是扁平的，这使得 Parquet 成为处理复杂数据集时更通用的选择。

Parquet 文件还包含数据的模式，从而避免了我们在读取 CSV 文件时看到的那类错误。

下面是一个使用纽约市黄色出租车行程数据的示例：

```python
trips = pl.read_parquet("data/taxi/yellow_tripdata_*.parquet")

trips
```

```
shape: (39_656_098, 19)

┌──────────┬──────────────────────┬───┬──────────────────────┬─────────────┐

│ VendorID │ tpep_pickup_datetime │ … │ congestion_surcharge │ airport_fee │

│ ---      │ ---                  │   │ ---                  │ ---         │

│ i64      │ datetime[ns]         │   │ f64                  │ f64         │

╞══════════╪══════════════════════╪═══╪══════════════════════╪═════════════╡

│ 1        │ 2022-01-01 00:35:40  │ … │ 2.5                  │ 0.0         │

│ 1        │ 2022-01-01 00:33:43  │ … │ 0.0                  │ 0.0         │

│ 2        │ 2022-01-01 00:53:21  │ … │ 0.0                  │ 0.0         │

│ 2        │ 2022-01-01 00:25:21  │ … │ 2.5                  │ 0.0         │

│ 2        │ 2022-01-01 00:36:48  │ … │ 2.5                  │ 0.0         │

│ …        │ …                    │ … │ …                    │ …           │

│ 2        │ 2022-12-31 23:46:00  │ … │ null                 │ null        │

│ 2        │ 2022-12-31 23:13:24  │ … │ null                 │ null        │

│ 2        │ 2022-12-31 23:00:49  │ … │ null                 │ null        │

│ 1        │ 2022-12-31 23:02:50  │ … │ null                 │ null        │

│ 2        │ 2022-12-31 23:00:15  │ … │ null                 │ null        │

└──────────┴──────────────────────┴───┴──────────────────────┴─────────────┘
```



```
##### 提示

在我们配置普通的笔记本电脑上，使用 `pl.read_parquet()` 读取近 4000 万行数据仅需约 5 秒。

表 4-3 列出了读取 Parquet 文件时一些常用的参数。

表 4-3. `pl.read_parquet()` 函数的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。如果路径是目录，则会读取该目录中的所有文件。如果安装了 `fsspec`，它将用于打开远程文件。 |
| `columns` | 要选择的列。接受列索引列表（从零开始）或列名列表。 |
| `n_rows` | 读取 `n_rows` 行后停止从 Parquet 文件读取。仅在 `use_pyarrow=False` 时有效。 |
| `use_pyarrow` | 使用 pyarrow 而不是 Rust 原生的 Parquet 读取器。pyarrow 读取器更稳定（默认：`False`）。 |

在我们看来，Parquet 的速度和健壮性使其成为处理 DataFrame 时的最佳文件格式。在本书的后续内容中，你将更频繁地见到它。

### 读取 JSON 和 NDJSON

本节我们将讨论如何读取 JavaScript 对象表示法（JSON）及其变体——换行符分隔的 JSON（NDJSON）。

#### JSON

JSON 是一种易于人类读写、也易于机器解析和生成的文本格式。与 CSV 和 Excel 不同，JSON 可以包含嵌套的数据结构。这种灵活性使其成为 API、NoSQL 数据库和配置文件的热门选择。

让我们使用命令行工具 `cat` 查看 `data/pokedex.json` 的原始内容：

```
$ cat data/pokedex.json
```

```
{
  "pokemon": [{
    "id": 1,
    "num": "001",
    "name": "Bulbasaur",
    "img": "http://www.serebii.net/pokemongo/pokemon/001.png",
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
… 还有 4053 行
```

这个 JSON 文件以花括号开始和结束，意味着整个文件是一个 JSON 对象。正是这些花括号使得 JSON 能够高度嵌套。

该对象有一个键 `pokemon`，其值是一个对象列表。前 33 行也显示了第一个宝可梦对象，即 `Bulbasaur`。这个对象本身又有一些包含其他对象的键。同样，这种灵活性有许多优点，但正如我们接下来将看到的，在使用 Polars 读取时也带来了一些挑战。

那么，让我们看看将这个 JSON 文件读入 Polars DataFrame 时会发生什么：

```
pokedex = pl.read_json("data/pokedex.json")
pokedex
```

```
shape: (1, 1)
┌──────────────────────────────────────────────────────────────────────────────┐
│ pokemon                                                                      │
│ ---                                                                          │
│ list[struct[17]]                                                             │
╞══════════════════════════════════════════════════════════════════════════════╡
│ [{1,"001","Bulbasaur","http://www.serebii.net/pokemongo/pokemon/001.png",["G │
│ rass", "Poison"],"0.71 m","6.9 kg","Bulbasaur Candy","2 km",0.69,69.0,"20:0… │
└──────────────────────────────────────────────────────────────────────────────┘
```

注意到所有内容都被读取为单个值了吗？这是因为 JSON 对象只有一个名为 `pokemon` 的键，其值是一个对象列表。Polars 不会对如何将嵌套结构展平为矩形形状做任何假设。

幸运的是，Polars 提供了两种手动展平数据的方法：`df.explode()` 用于将列表中的每个元素转换为新行，`df.unnest()` 用于将对象的每个键转换为新列。现在，让我们将图鉴数据展平到一定程度：

```
(
    pokedex.explode("pokemon")
    .unnest("pokemon")
    .select("id", "name", "type", "height", "weight")
)
```

```
shape: (151, 5)
┌─────┬────────────┬──────────────────────┬────────┬──────────┐
│ id  │ name       │ type                 │ height │ weight   │
│ --- │ ---        │ ---                  │ ---    │ ---      │
│ i64 │ str        │ list[str]            │ str    │ str      │
╞═════╪════════════╪══════════════════════╪════════╪══════════╡
│ 1   │ Bulbasaur  │ ["Grass", "Poison"]  │ 0.71 m │ 6.9 kg   │
│ 2   │ Ivysaur    │ ["Grass", "Poison"]  │ 0.99 m │ 13.0 kg  │
│ 3   │ Venusaur   │ ["Grass", "Poison"]  │ 2.01 m │ 100.0 kg │
│ 4   │ Charmander │ ["Fire"]             │ 0.61 m │ 8.5 kg   │
│ 5   │ Charmeleon │ ["Fire"]             │ 1.09 m │ 19.0 kg  │
│ …   │ …          │ …                    │ …      │ …        │
│ 147 │ Dratini    │ ["Dragon"]           │ 1.80 m │ 3.3 kg   │
│ 148 │ Dragonair  │ ["Dragon"]           │ 3.99 m │ 16.5 kg  │
│ 149 │ Dragonite  │ ["Dragon", "Flying"] │ 2.21 m │ 210.0 kg │
│ 150 │ Mewtwo     │ ["Psychic"]          │ 2.01 m │ 122.0 kg │
│ 151 │ Mew        │ ["Psychic"]          │ 0.41 m │ 4.0 kg   │
└─────┴────────────┴──────────────────────┴────────┴──────────┘
```

表 4-4 列出了读取 JSON 和 NDJSON 时一些常用的参数，我们接下来将介绍它们。

表 4-4. `pl.read_json()` 和 `pl.read_ndjson()` 函数的常用参数

| 参数 | 描述 |
| --- | --- |
| `source` | 文件路径或类文件对象。 |
| `schema` | DataFrame 的 schema 可以通过多种方式声明：(1) 作为 `{name: type}` 对的字典；如果类型为 None，则会自动推断。(2) 作为列名列表；在这种情况下，类型会自动推断。(3) 作为 `(name, type)` 对的列表；这等同于字典形式。 |
| `schema_overrides` | 支持对一列或多列进行类型指定或覆盖；请注意，从 schema 参数推断出的任何类型都将被覆盖。如果底层数据已有名称，此处给出的名称将覆盖它们。 |

#### NDJSON

NDJSON 是一种方便的格式，用于存储或流式传输结构化数据，以便逐条记录进行处理。它本质上是一组由换行符分隔的 JSON 对象。

NDJSON 数据集中的每一行都是一个有效的 JSON 对象，但整个文件不是一个有效的 JSON 数组，因为换行符不是 JSON 语法的一部分。这种格式的好处在于，它允许你轻松地向数据集添加数据，并且可以高效地逐行读取数据，这在流式处理场景或处理无法一次性全部加载到内存中的大型数据集时特别有用。NDJSON 被应用于从日志文件到 RESTful API 的各种场景。

我们通过监听 Wikimedia API 的流并稍加清理，准备了 `data/wikimedia.ndjson` 文件。以下是该文件的前 5 行：

```
$ cat data/wikimedia.ndjson
```

```
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
{"$schema":"/mediawiki/recentchange/1.0.0","meta":{"uri":"https://en.wikipedia.…
… 还有 95 行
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
 'comment': '/* League champions, runners-up and play-off finalists */',
 'id': 1659529639,
```




'length': {'new': 91166, 'old': 91108},

'meta': {'domain': 'en.wikipedia.org',

          'dt': '2023-07-29T07:51:39Z',

          'id': '0416300b-980c-45bb-b0a2-c9d7a9e2b7eb',

          'offset': 4820784717,

          'partition': 0,

          'request_id': 'ea0541fb-4e72-4fc3-82f0-6c26651b2043',

          'stream': 'mediawiki.recentchange',

          'topic': 'eqiad.mediawiki.recentchange',

          'uri': 'https://en.wikipedia.org/wiki/EFL_Championship'},

'minor': False,

'namespace': 0,

'notify_url': 'https://en.wikipedia.org/w/index.php?diff=1167689309&oldid=1166…',

'parsedcomment': '<span dir="auto"><span class="autocomment"><a '

                  'href="/wiki/EFL_Championship#League_champions,_runners-up_an…'

                  'title="EFL Championship">→\u200eLeague champions, '

                  'runners-up and play-off finalists</a></span></span>',

'revision': {'new': 1167689309, 'old': 1166824248},

'server_name': 'en.wikipedia.org',

'server_script_path': '/w',

'server_url': 'https://en.wikipedia.org',

'timestamp': 1690617099,

'title': 'EFL Championship',

'title_url': 'https://en.wikipedia.org/wiki/EFL_Championship',

'type': 'edit',

'user': '87.12.215.232',

'wiki': 'enwiki'}

```

请注意，这个 JSON 对象是轻微嵌套的。三个键，即 `length`、`meta` 和 `revision`，包含多个键值对。让我们看看 Polars 如何使用 `pl.read_ndjson()` 函数加载这些数据：

```

wikimedia = pl.read_ndjson("data/wikimedia.ndjson")

wikimedia

```

```

shape: (100, 20)

┌─────────────────────┬─────────────────────┬───┬────────┬─────────────────────┐

│ $schema             │ meta                │ … │ wiki   │ parsedcomment       │

│ ---                 │ ---                 │   │ ---    │ ---                 │

│ str                 │ struct[9]           │   │ str    │ str                 │

╞═════════════════════╪═════════════════════╪═══╪════════╪═════════════════════╡

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Nominated for dele… │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Rescuing 1 sources… │

│ …                   │ …                   │ … │ …      │ …                   │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ Ce                  │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │                     │

│ /mediawiki/recentc… │ {"https://en.wikip… │ … │ enwiki │ <span dir="auto"><… │

└─────────────────────┴─────────────────────┴───┴────────┴─────────────────────┘

```

就像处理 Pokedex 数据一样，我们可以使用 `unnest()` 函数将嵌套的列展开，把内部的键转换为新的列。

```

(

    wikimedia.rename({"id": "edit_id"})

    .unnest("meta")

    .select("timestamp", "title", "user", "comment")

)

```

```

shape: (100, 4)

┌────────────┬────────────────────┬────────────────────┬────────────────────┐

│ timestamp  │ title              │ user               │ comment            │

│ ---        │ ---                │ ---                │ ---                │

│ i64        │ str                │ str                │ str                │

╞════════════╪════════════════════╪════════════════════╪════════════════════╡

│ 1690617099 │ EFL Championship   │ 87.12.215.232      │ /* League champio… │

│ 1690617102 │ Lim Sang-choon     │ Preferwiki         │                    │

│ 1690617104 │ Higher             │ Ss112              │ /* Albums */ add   │

│ 1690617104 │ International Pok… │ Piotrus            │ Nominated for del… │

│ 1690617105 │ Abdul Hamid Khan … │ InternetArchiveBo… │ Rescuing 1 source… │

│ …          │ …                  │ …                  │ …                  │

│ 1690617238 │ Havering Resident… │ MRSC               │ /* 2018 election … │

│ 1690617235 │ Olha Kharlan       │ 2603:7000:2101:AA… │ Ce                 │

│ 1690617238 │ Mukim Kota Batu    │ Pangalau           │                    │

│ 1690617239 │ User:IDK1213safas… │ 94.101.29.27       │                    │

│ 1690617234 │ List of bus route… │ Pedroperezhumbert… │ /* Non-TfL bus ro… │

└────────────┴────────────────────┴────────────────────┴────────────────────┘

```

请注意，我们需要将 `id` 列重命名为 `edit_id`，否则 `df.unnest()` 会因列名重复而失败。

### 其他文件格式

Polars 还支持 Arrow IPC（Feather 版本 2）、Apache Avro、Delta Lake 表和 PyArrow 数据集等格式。对于这些格式，请分别使用 `pl.read_ipc()`、`pl.read_avro()`、`pl.read_delta` 和 `pl.scan_pyarrow_dataset()` 函数。

如果你有一个 Polars 不支持的文件格式，那么 Pandas 可能可以帮上忙。Pandas 已经存在超过 13 年，因此它支持更多格式也就不足为奇了。你可以使用 `pl.from_pandas()` 将 Pandas DataFrame 转换为 Polars DataFrame。以下是从 HTML 页面读取表格的示例：

```

import pandas as pd

url = "https://en.wikipedia.org/wiki/List_of_Latin_abbreviations"

pl.from_pandas(pd.read_html(url)[0])

```

```

shape: (62, 4)

┌──────────────┬───────────────────┬────────────────────┬────────────────────┐

│ abbreviation │ Latin             │ translation        │ usage and notes    │

│ ---          │ ---               │ ---                │ ---                │

│ str          │ str               │ str                │ str                │

╞══════════════╪═══════════════════╪════════════════════╪════════════════════╡

│ A.D.         │ anno Domini       │ "in the year of t… │ Used to label or … │

│ A.I.         │ ad interim        │ "temporarily"      │ Used in business … │

│ a.m.         │ ante meridiem     │ "before midday"[1… │ Used on the twelv… │

│ ca./c.       │ circa             │ "around", "about"… │ Used with dates t… │

│ Cap.         │ capitulus         │ "chapter"          │ Used before a cha… │

│ …            │ …                 │ …                  │ …                  │

│ S.O.S.       │ si opus sit       │ "if there is need… │ A prescription in… │

│ sic          │ sic erat scriptum │ "thus it was writ… │ Often used when c… │

│ stat.        │ statim            │ "immediately"      │ Often used in med… │

│ viz.         │ videlicet         │ "namely", "to wit… │ In contradistinct… │

│ vs. v.       │ versus            │ "against"          │ Sometimes is not … │

└──────────────┴───────────────────┴────────────────────┴────────────────────┘




除了 HTML，`Pandas`（而非 `Polars`）还支持读取 Feather、定宽文本文件、HDF5、ORC、SAS、SPSS、Stata、XLS、XML、本地剪贴板以及各种电子表格格式。其中一些格式需要安装额外的包。例如，上面的 HTML 示例就需要 `lxml` 包。更多信息请参阅 [Pandas 用户指南中的 IO 工具部分](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)。

### 查询数据库

`Polars` 提供了一种便捷的方式来与关系型数据库交互，使用的是 `pl.read_database()` 函数。该函数允许你直接执行 SQL 查询，并将结果作为 DataFrame 返回。`Polars` 支持从多种关系型数据库中检索数据，包括 Postgres、MsSQL、MySQL、Oracle、SQLite 和 BigQuery。

`pl.read_database()` 函数需要一个 SQL 查询和一个连接字符串。连接字符串允许你指定数据库的类型、位置，以及（如果需要的话）你的凭据。例如，连接到 Postgres 数据库的连接字符串遵循以下模式：`postgres://username:password@server:port/database`。

数据库通常运行在其他地方（或至少在单独的进程中），并且通常需要凭据。然而，SQLite 数据库只是一个单独的本地文件。因此，为了方便起见，我们将使用 SQLite 数据库来演示 `Polars` 如何查询数据库。对于其他类型的数据库，过程是相同的，只是你需要指定不同的连接字符串，并且可能使用不同的 SQL 方言。

我们使用的是 Sakila 数据库，这是一个最初由 MySQL 开发团队开发的示例数据库，后来由 Bradley Grant [移植到了 SQLite](https://github.com/bradleygrant/sakila-sqlite3)。以下查询选择了 10 个虚构的电影标题，以及每个电影的类别、评级和时长：

```python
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
┌─────────┬──────────────────┬─────────────┬────────┬──────────┐
│ film_id │ title            │ category    │ rating │ length   │
│ ---     │ ---              │ ---         │ ---    │ ---      │
│ i64     │ str              │ str         │ str    │ f64      │
╞═════════╪══════════════════╪═════════════╪════════╪══════════╡
│ 1       │ ACADEMY DINOSAUR │ Documentary │ PG     │ 1.433333 │
│ 2       │ ACE GOLDFINGER   │ Horror      │ G      │ 0.8      │
│ 3       │ ADAPTATION HOLES │ Documentary │ NC-17  │ 0.833333 │
│ 4       │ AFFAIR PREJUDICE │ Horror      │ G      │ 1.95     │
│ 5       │ AFRICAN EGG      │ Family      │ G      │ 2.166667 │
│ 6       │ AGENT TRUMAN     │ Foreign     │ PG     │ 2.816667 │
│ 7       │ AIRPLANE SIERRA  │ Comedy      │ PG-13  │ 1.033333 │
│ 8       │ AIRPORT POLLOCK  │ Horror      │ R      │ 0.9      │
│ 9       │ ALABAMA DEVIL    │ Horror      │ PG-13  │ 1.9      │
│ 10      │ ALADDIN CALENDAR │ Sports      │ NC-17  │ 1.05     │
└─────────┴──────────────────┴─────────────┴────────┴──────────┘
```

如果 SQL 不是你的菜，但你仍然需要从数据库读取数据，你可以使用一个或多个 `SELECT * FROM table` 查询来选择所有内容，然后在 `Polars` 中继续处理。以下三个 SQL 查询和 `Polars` 代码产生的结果与上面单个 SQL 查询的结果相同：

```python
db = "sqlite:::data/sakila.db"
films = pl.read_database_uri("SELECT * FROM film", db)
film_categories = pl.read_database_uri("SELECT * FROM film_category", db)
categories = pl.read_database_uri("SELECT * FROM category", db)
(
    films.join(film_categories, on="film_id", suffix="_fc")
    .join(categories, on="category_id", suffix="_c")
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
┌─────────┬──────────────────┬─────────────┬────────┬──────────┐
│ film_id │ title            │ category    │ rating │ length   │
│ ---     │ ---              │ ---         │ ---    │ ---      │
│ i64     │ str              │ str         │ str    │ f64      │
╞═════════╪══════════════════╪═════════════╪════════╪══════════╡
│ 1       │ ACADEMY DINOSAUR │ Documentary │ PG     │ 1.433333 │
│ 2       │ ACE GOLDFINGER   │ Horror      │ G      │ 0.8      │
│ 3       │ ADAPTATION HOLES │ Documentary │ NC-17  │ 0.833333 │
│ 4       │ AFFAIR PREJUDICE │ Horror      │ G      │ 1.95     │
│ 5       │ AFRICAN EGG      │ Family      │ G      │ 2.166667 │
│ 6       │ AGENT TRUMAN     │ Foreign     │ PG     │ 2.816667 │
│ 7       │ AIRPLANE SIERRA  │ Comedy      │ PG-13  │ 1.033333 │
│ 8       │ AIRPORT POLLOCK  │ Horror      │ R      │ 0.9      │
│ 9       │ ALABAMA DEVIL    │ Horror      │ PG-13  │ 1.9      │
│ 10      │ ALADDIN CALENDAR │ Sports      │ NC-17  │ 1.05     │
└─────────┴──────────────────┴─────────────┴────────┴──────────┘
```

当你采用这种方法时，请考虑将传输多少数据。为了获得更好的性能，通常最好让数据库尽可能多地完成工作，只选择你需要的列。

### 写入数据

`Python Polars` 在将数据写入文件时提供了多种方法。了解每种格式的细微差别有助于你根据特定的数据需求做出明智的决定。

#### CSV 格式

写入时最受欢迎的选择之一是 CSV 格式。CSV 因其普遍的认可度和与大量软件及工具的兼容性而脱颖而出。要将 DataFrame 保存为此格式，你可以使用 `df.write_csv()` 方法：

```python
all_stocks.write_csv("data/all_stocks.csv")
```

表 4-5 列出了一些用于写入 CSV 文件的常用参数。

表 4-5. `df.write_csv()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `file` | 要将 DataFrame 写入的文件路径。如果设置为 `None`（默认值），则输出将作为字符串返回。 |
| `has_header` | 是否包含标题行（默认：`True`）。 |
| `separator` | 用于分隔 CSV 字段的字符（默认：`,`）。 |
| `quote` | 用于引用值的字符（默认：“`）。 |
| `null_value` | 表示缺失值的字符串（默认：空字符串）。 |

由于 CSV 是基于文本的格式，因此人类易于阅读。然而，正如我们所看到的，它确实带来了一些与编码、缺失数据和模式推断相关的挑战。

#### Excel 格式

如果你想以许多业务用户熟悉的格式写入数据，Excel 格式是一个最佳选择。方法 `df.write_excel("filename.xlsx")` 可以实现这一点：

```python
all_stocks.write_excel("data/all_stocks.xlsx")
```




### 第四章 写入数据

表 4-6 列出了一些用于写入 Excel 文件的常用参数。

表 4-6\. `df.write_excel()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `worksheet` | 目标工作表的名称（默认：`Sheet1`）。 |
| `position` | 表格在 Excel 中的位置（例如：“A1”），或一个 `(行,列)` 的整数元组。 |
| `table_style` | 一个命名的 Excel 表格样式，例如 “Table Style Medium 4”，或一个包含以下一个或多个键的 `{"key":value}` 选项字典：“style”、“first_column”、“last_column”、“banded_columns”、“banded_rows”。 |
| `column_widths` | 一个 `{列名:整数}` 的字典或单个整数，用于设置（或在自动调整时覆盖）表格列宽，单位为整数像素。如果给定的是一个整数，则该值将用于所有表格列。 |

Excel 的主要优势在于其支持多工作表工作簿，并且能够直接将样式和公式融入数据中。然而，它是一种二进制格式，这意味着其直接的人类可读性会受到影响。此外，对于非常大的数据集，它并非最佳选择，因为性能可能成为问题。

#### Parquet 格式

如果你的 DataFrame 很大，并且需要高效的读写机制，那么 Parquet 格式是理想的选择。使用 `df.write_parquet("filename.parquet")` 方法，你可以将数据保存为这种列式存储格式：

```python
all_stocks.write_parquet("data/all_stocks.parquet")
```

表 4-7 列出了一些用于写入 Parquet 文件的常用参数。

表 4-7\. `df.write_parquet()` 方法的常用参数

| 参数 | 描述 |
| --- | --- |
| `file` | DataFrame 应写入的文件路径。 |
| `compression` | 选择 `zstd` 以获得良好的压缩性能。选择 `lz4` 以实现快速压缩和解压缩。选择 `snappy` 以在处理较旧的 Parquet 读取器时获得更好的向后兼容性保证。 |
| `compression_level` | 要使用的压缩级别。更高的压缩率意味着磁盘上的文件更小。 |

Parquet 专为效率而设计；它压缩数据以实现最佳存储，并支持复杂的嵌套数据结构。此外，它保留了模式信息，允许进行一致的数据检索。然而，Parquet 不像 CSV 或 Excel 那样被普遍认可，因此你可能需要特定的工具或库来读取数据。

#### 其他注意事项

Polars 还支持写入其他格式，如 Avro 和 JSON。在确定合适的格式时，必须权衡诸如数据的预期用途、与其他软件的兼容性、数据集的大小以及所需数据结构的复杂性等因素。

### 结论

在本章中，我们探讨了 Polars 读写数据的能力。我们详细介绍了如何与各种文件格式（从 CSV 和 Excel 到 Parquet）进行高效交互。结合通配符技术，使你能够有效地处理多个文件。我们讨论了正确读取缺失值的细微差别，以及管理不同字符编码的复杂性。掌握了这些功能，你应该能够轻松地将后续的主题和代码示例应用到你自己的数据中。

^(1) 我们说“理想情况下”，因为这样就能清楚地表明你没有指定正确的编码。

## 第五章 表达式入门

本章的目标是介绍表达式，正是表达式使得 Polars API 如此强大和优雅。本章构成了第二部分剩余章节的基础，我们将更详细地介绍特定的表达式及其使用方法。

### Polars 表达式与正则表达式

Polars 表达式不应与正则表达式混淆。*正则表达式*，或称 *regex*，是用于匹配文本的字符序列。例如，正则表达式 `Ppar?s` 可以匹配 `pandas` 和 `Polars`，但不能匹配 `panda` 或 `polaris`。一些 Polars 方法确实接受正则表达式，例如用于选择列的 `pl.col()` 和用于替换值的 `Expr.str.replace()`。Grant Skinner 的交互式网站 [RegExr](https://regexr.com) 和 Michael FitzGerald 的书籍 *Introducing Regular Expressions* 是学习更多关于正则表达式知识的有用资源。

在 Polars 中，*表达式* 是可重用的构建块，使你能够执行许多数据整理任务，包括选择现有列、创建新列、根据条件过滤行以及计算聚合。简而言之，它们无处不在。

表达式功能非常丰富，我们将其分为三章，如 图 5-1 所示。在第 13 章中，我们将介绍通过所谓的命名空间（在下一节中解释）可访问的各种方法。

![表达式组织结构](img/expressions-organization.png)

#### 图 5-1\. 众多的表达式方法被组织成三章

在本章中，你将学习：

*   什么是表达式

*   表达式可以在哪里使用

*   如何从现有列创建表达式

*   如何从字面值创建表达式

*   如何从范围创建表达式

*   如何重命名表达式

*   为什么表达式是使用 Polars 的推荐方式

之后，在 第 6 章 和 第 7 章 中，你将分别学习如何扩展表达式以及如何组合它们。

### 方法与命名空间

代表 Polars 表达式的 `pl.Expr` 类在撰写本文时拥有大约 350 个方法（！）。超过一百个表达式方法可以通过 *命名空间* 访问：命名空间是处理特定数据类型的方法组。

例如，`Expr.str` 命名空间包含处理字符串的方法，`Expr.dt` 命名空间包含处理时间值的方法，`Expr.cat` 命名空间包含处理分类数据的方法。这些类型及其相关方法将在第 10 章中介绍。在本章中，我们将重点介绍表达式的基础知识和更通用的方法。

### 表达式示例

表达式在应用时才真正大放异彩。这听起来可能显而易见，但表达式本身并不做任何事情。它们是惰性的，就像 LazyFrame 一样。在实践中，表达式通过作为参数传递给某些 DataFrame 或 LazyFrame 方法来应用。

在深入探讨表达式的细节之前，我们将通过一些示例来演示表达式：

*   使用 `df.select()` 方法选择列

*   使用 `df.with_columns()` 方法创建新列

*   使用 `df.filter()` 方法过滤行

*   使用 `df.group_by()` 方法进行聚合

*   使用 `df.sort()` 方法对行进行排序

在浏览这些示例时，请记住最重要的不是方法，而是表达式。每个方法都将在其各自的章节中更详细地介绍。

我们将使用以下关于来自世界各地的 10 种美味水果^(1) 的 DataFrame：

```python
import polars as pl

fruit = pl.read_csv("data/fruit.csv")

fruit
```

```
shape: (10, 5)

┌────────────┬────────┬────────┬──────────┬───────────────┐

│ name       │ weight │ color  │ is_round │ origin        │

│ ---        │ ---    │ ---    │ ---      │ ---           │

│ str        │ i64    │ str    │ bool     │ str           │

╞════════════╪════════╪════════╪══════════╪═══════════════╡

│ Avocado    │ 200    │ green  │ false    │ South America │

│ Banana     │ 120    │ yellow │ false    │ Asia          │

│ Blueberry  │ 1      │ blue   │ false    │ North America │

│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │

│ Cranberry  │ 2      │ red    │ false    │ North America │

│ Elderberry │ 1      │ black  │ false    │ Europe        │

│ Orange     │ 130    │ orange │ true     │ Asia          │
```




我们下面演示的方法同样适用于 `LazyFrame`，但由于我们只处理 10 行数据，使用 `DataFrame` 就足够了。而且由于我们不需要通过 `lf.collect()` 方法来物化结果，这使得示例更加简洁。

### 使用表达式选择列

你可以使用 `df.select()` 方法从 `DataFrame` 中选择一个或多个现有列。表达式中未提及的任何列都会从输出中移除。以下代码片段选择了水果的名称、产地和重量（以千克为单位）：

```python
fruit.select(
    pl.col("name"),
    pl.col("^.*or.*$"),
    pl.col("weight") / 1000,
    "is_round"
)
```

```
shape: (10, 5)
┌────────────┬────────┬───────────────┬────────┬──────────┐
│ name       │ color  │ origin        │ weight │ is_round │
│ ---        │ ---    │ ---           │ ---    │ ---      │
│ str        │ str    │ str           │ f64    │ bool     │
╞════════════╪════════╪═══════════════╪════════╪══════════╡
│ Avocado    │ green  │ South America │ 0.2    │ false    │
│ Banana     │ yellow │ Asia          │ 0.12   │ false    │
│ Blueberry  │ blue   │ North America │ 0.001  │ false    │
│ Cantaloupe │ orange │ Africa        │ 2.5    │ true     │
│ Cranberry  │ red    │ North America │ 0.002  │ false    │
│ Elderberry │ black  │ Europe        │ 0.001  │ false    │
│ Orange     │ orange │ Asia          │ 0.13   │ true     │
│ Papaya     │ orange │ South America │ 1.0    │ false    │
│ Peach      │ orange │ Asia          │ 0.15   │ true     │
│ Watermelon │ green  │ Africa        │ 5.0    │ true     │
└────────────┴────────┴───────────────┴────────┴──────────┘
```

![1](img/#ch05.html_co_beginning_expressions_CO1-1)

函数 `pl.col()` 是启动表达式最常用的方式。其参数是一个引用现有列的字符串——在本例中是 `name`。

![2](img/#ch05.html_co_beginning_expressions_CO1-2)

`pl.col()` 也接受正则表达式作为参数。这个正则表达式匹配了 `color` 和 `origin` 两列，因为它们的名称都包含字符串 "or"。

![3](img/#ch05.html_co_beginning_expressions_CO1-3)

你可以使用已经熟悉的运算符对表达式执行算术运算（加、减、乘、除）。（我们将在第 7 章进一步讨论算术运算。）注意 Polars 如何自动将 `weight` 列从整数（`i64`）转换为浮点数（`f64`），以允许小数重量。

![4](img/#ch05.html_co_beginning_expressions_CO1-4)

`df.select()` 方法也接受字符串来引用现有列。这可能更方便，因为你需要输入的字符更少。然而，由于字符串不是表达式，你无法对其应用任何算术或其他操作。

### 使用表达式创建新列

通过 `df.with_columns()` 方法，你可以基于现有列或从头开始创建一个或多个列。在这个例子中，我们向 `fruit` `DataFrame` 添加了两列：一列指示水果是否是水果（这显然总是 `True`），另一列指示水果是否是浆果（基于其名称）：

```python
fruit.with_columns(
    pl.lit(True).alias("is_fruit"),
    pl.col("name").str.ends_with("berry").alias("is_berry")
)
```

```
shape: (10, 7)
┌────────────┬────────┬────────┬──────────┬─────────────┬──────────┬──────────┐
│ name       │ weight │ color  │ is_round │ origin      │ is_fruit │ is_berry │
│ ---        │ ---    │ ---    │ ---      │ ---         │ ---      │ ---      │
│ str        │ i64    │ str    │ bool     │ str         │ bool     │ bool     │
╞════════════╪════════╪════════╪══════════╪═════════════╪══════════╪══════════╡
│ Avocado    │ 200    │ green  │ false    │ South Amer… │ true     │ false    │
│ Banana     │ 120    │ yellow │ false    │ Asia        │ true     │ false    │
│ Blueberry  │ 1      │ blue   │ false    │ North Amer… │ true     │ true     │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa      │ true     │ false    │
│ Cranberry  │ 2      │ red    │ false    │ North Amer… │ true     │ true     │
│ Elderberry │ 1      │ black  │ false    │ Europe      │ true     │ true     │
│ Orange     │ 130    │ orange │ true     │ Asia        │ true     │ false    │
│ Papaya     │ 1000   │ orange │ false    │ South Amer… │ true     │ false    │
│ Peach      │ 150    │ orange │ true     │ Asia        │ true     │ false    │
│ Watermelon │ 5000   │ green  │ true     │ Africa      │ true     │ false    │
└────────────┴────────┴────────┴──────────┴─────────────┴──────────┴──────────┘
```

![1](img/#ch05.html_co_beginning_expressions_CO2-1)

使用函数 `pl.lit()`，你可以基于字面值（如 `True`）启动表达式。`Expr.alias()` 方法允许你为新列命名并重命名现有列。

![2](img/#ch05.html_co_beginning_expressions_CO2-2)

`Expr.str.ends_with()` 方法是 `str` 命名空间中众多字符串方法之一。如前所述，这些将在第 8 章中介绍。

### 使用表达式过滤行

要基于表达式过滤行，请使用 `df.filter()` 方法。只有表达式求值为 `True` 的行才会被保留。此示例仅保留圆形*且*重量超过 1,000 克的水果：

```python
fruit.filter(
    pl.col("is_round") &
    (pl.col("weight") > 1000)
)
```

```
shape: (2, 5)
┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```

![1](img/#ch05.html_co_beginning_expressions_CO3-1)

这里我们使用逻辑与（`&`）运算符组合了两个表达式。当且仅当两个表达式都为 `True` 时，输出才为 `True`。（我们将在第 7 章讨论逻辑运算符。）

![2](img/#ch05.html_co_beginning_expressions_CO3-2)

可以使用比较运算符（如大于（`>`）运算符）将现有列转换为布尔列。

### 使用表达式进行聚合

*聚合*通常涉及创建行组，然后将每个组汇总为一行。此示例根据 `origin` 列的最后一部分创建组，然后计算每组的水果数量及其平均重量。请注意，它在两个不同的地方使用了表达式：在确定组时，以及在汇总组时：

```python
fruit.group_by(
    pl.col("origin").str.split(" ").list.last()
).agg(
    pl.count(),
    pl.col("weight").mean().alias("average_weight")
)
```

```
shape: (4, 3)
┌─────────┬───────┬────────────────┐
│ origin  │ count │ average_weight │
│ ---     │ ---   │ ---            │
│ str     │ u32   │ f64            │
╞═════════╪═══════╪════════════════╡
│ America │ 4     │ 300.75         │
│ Europe  │ 1     │ 1.0            │
│ Asia    │ 3     │ 133.333333     │
│ Africa  │ 2     │ 3750.0         │
└─────────┴───────┴────────────────┘
```




```
![1](img/#ch05.html_co_beginning_expressions_CO4-1)
```

该表达式的每个唯一值（`origin`列的最后一部分）都会形成一个分组。

```
![2](img/#ch05.html_co_beginning_expressions_CO4-2)
```

由函数`pl.count()`创建的表达式返回分组中的行数。

```
![3](img/#ch05.html_co_beginning_expressions_CO4-3)
```

方法`Expr.mean()`是众多汇总数据的方法之一——它将多个值转换为一个值。

#### Tip

我们不想说得太超前，但我们很兴奋地告诉你，多个表达式是并行执行的——聚合和选择示例都是如此。这是 Polars 如此之快的原因之一。

### 使用表达式对行进行排序

要根据一列或多列重新排列 DataFrame，请使用方法`df.sort()`。这个（可以说是人为设计的）示例根据水果名称的长度对水果进行排序：

```python
fruit.sort(
    pl.col("name").str.len_bytes(),  
    descending=True  
)
```

```
shape: (10, 5)
┌────────────┬────────┬────────┬──────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │
│ ---        │ ---    │ ---    │ ---      │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │
╞════════════╪════════╪════════╪══════════╪═══════════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │
│ Elderberry │ 1      │ black  │ false    │ Europe        │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │
│ Blueberry  │ 1      │ blue   │ false    │ North America │
│ Cranberry  │ 2      │ red    │ false    │ North America │
│ Avocado    │ 200    │ green  │ false    │ South America │
│ Banana     │ 120    │ yellow │ false    │ Asia          │
│ Orange     │ 130    │ orange │ true     │ Asia          │
│ Papaya     │ 1000   │ orange │ false    │ South America │
│ Peach      │ 150    │ orange │ true     │ Asia          │
└────────────┴────────┴────────┴──────────┴───────────────┘
```

```
![1](img/#ch05.html_co_beginning_expressions_CO5-1)
```

你可以根据一个实际上并不存在于`fruits` DataFrame 中的表达式进行排序。（虽然名称存在，但它们的*长度*并不存在。）如果你只想将其用于排序，则无需显式添加新列。

```
![2](img/#ch05.html_co_beginning_expressions_CO5-2)
```

对于升序（默认），删除此参数或将其设置为`False`。

### 表达式到底是什么？

既然你已经看到了一些具体的表达式示例以及它们如何被应用，现在是时候定义表达式到底是什么了。

让我们将这个定义分解为五个部分：

Series

回顾第 2 章，Series 是具有相同数据类型（如`pl.Float64`表示 64 位浮点数或`pl.String`表示字符串）的值数组。你可以将 Series 视为 DataFrame 中的一列，但请记住，Series 可以独立存在，因此并不*总是*DataFrame 的一部分。

操作树

一个表达式可以由以下部分组成：单个操作、线性序列中的多个操作，以及组织成树状结构的多个操作。

图 5-2 显示了三个示例表达式。如果执行这些表达式，它们将分别生成值为 7、12 和 6 的三列。请注意，图 5-2 中的第三个图确实是树状的。

![表达式操作树](img/expressions-tree-of-operations.png)

#### 图 5-2\. 表达式是一个操作树

一般来说，所有表达式都是树状的，但它们不一定有分支或父节点。

描述

表达式只是一个描述；它本身不构造任何 Series，也没有执行自己的方法。表达式只有在作为参数传递给函数（如`pl.select()`）和方法（如`df.group_by()`）时才会被执行。然后会构造一个或多个 Series。

如果你将表达式视为一个食谱，那么操作就是步骤，而函数和方法就是厨师。

构造

你并不总是能看到正在构造的 Series。构造的 Series 是否成为（或成为）DataFrame 的一部分，取决于执行表达式的函数或方法。一个例子是函数`pl.filter()`。构造的 Series 仅用于确定应保留 DataFrame 的哪些行；它不会成为新列。*构造*这个词也应该谨慎对待：如果表达式仅由引用 DataFrame 中现有列的单个操作组成，那么实际上并没有构造 Series。

一个或多个

单个表达式可以描述多个 Series 的构造。例如，函数`pl.all()`引用 DataFrame 中的所有 Series。表达式`pl.all().mul(10).name.suffix("_times_10")`将所有现有 Series 的值乘以 10，并在它们的名称后添加“_times_10”：

```python
(
    pl.DataFrame({"a": [1, 2, 3], "b": [0.4, 0.5, 0.6]})
    .with_columns(pl.all().mul(10).name.suffix("_times_10"))
)
```

```
shape: (3, 4)
┌─────┬─────┬────────────┬────────────┐
│ a   │ b   │ a_times_10 │ b_times_10 │
│ --- │ --- │ ---        │ ---        │
│ i64 │ f64 │ i64        │ f64        │
╞═════╪═════╪════════════╪════════════╡
│ 1   │ 0.4 │ 10         │ 4.0        │
│ 2   │ 0.5 │ 20         │ 5.0        │
│ 3   │ 0.6 │ 30         │ 6.0        │
└─────┴─────┴────────────┴────────────┘
```

使用方法`Expr.meta.has_multiple_outputs()`，你可以检查一个表达式是否描述了多个 Series 的潜在构造：

```python
pl.all().mul(10).name.suffix("_times_10").meta.has_multiple_outputs()
```

```
True
```

是否实际构造多个 Series 取决于它所应用的 DataFrame。如果 DataFrame 最初只有一个 Series，`pl.all()`将只构造一个 Series。

### 表达式的属性

了解表达式的定义是一回事；理解它们在实践中如何工作是另一回事。以下是表达式值得提及的几个属性：

惰性

表达式是惰性的：它们本身什么都不做。也许惰性是它们最重要的属性，因为没有它，它们就不会有我们将要提到的另外五个属性。

函数和数据依赖性

表达式既依赖于执行它们的函数，也依赖于它们所应用的 DataFrame（或 LazyFrame）。函数决定了正在构造的 Series 会发生什么；DataFrame 决定了 Series 的类型和长度。

为了演示，让我们将相同的表达式（`is_orange`）传递给三个不同的函数（方法），并展示它们的输出：

```python
is_orange = (pl.col("color") == "orange").alias("is_orange")
fruit.with_columns(is_orange)
```

```
shape: (10, 6)
┌────────────┬────────┬────────┬──────────┬───────────────┬───────────┐
│ name       │ weight │ color  │ is_round │ origin        │ is_orange │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---       │
│ str        │ i64    │ str    │ bool     │ str           │ bool      │
╞════════════╪════════╪════════╪══════════╪═══════════════╪═══════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ false     │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ false     │
│ Blueberry  │ 1      │ blue   │ false    │ North America │ false     │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │ true      │
│ Cranberry  │ 2      │ red    │ false    │ North America │ false     │
│ Elderberry │ 1      │ black  │ false    │ Europe        │ false     │
│ Orange     │ 130    │ orange │ true     │ Asia          │ true      │
```




### 创建表达式

每个表达式都以第一个操作开始。通常，一个新表达式是通过一个不依赖于其他表达式的函数创建的。一旦你有了一个表达式，就可以继续用多种方法对其进行扩展，并使用内联运算符（在接下来的两章中讨论）将其与其他表达式组合。让我们从现有列开始，看看创建表达式的各种方式。

#### 从现有列创建

创建表达式最常见的方法是引用 DataFrame 中的一个或多个现有列。毕竟，大多数时候你想转换的是已有的数据。这可以通过函数 `pl.col()` 来完成，它接受列名、正则表达式和数据类型。这里有一些例子。

为了演示，我们使用 `df.select()` 方法执行表达式，并通过 `df.columns` 属性获取列名列表。你可以通过传递列名来引用特定列：

```
fruit.select(pl.col("color")).columns
```

```
['color']
```

如果 DataFrame 中没有该特定名称的列，Polars 将抛出错误：

```
fruit.select(pl.col("is_smelly")).columns
```

```
ColumnNotFoundError: is_smelly

Error originated just after this operation:

DF ["name", "weight", "color", "is_round"]; PROJECT */5 COLUMNS; SELECTION: "Non
e"
```

正则表达式对于引用名称具有共同模式的多个列特别有用。为此，正则表达式必须以脱字符 (`^`) 开头，并以美元符号 (`$`) 结尾：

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

你可以引用所有具有特定数据类型的列（例如，字符串类型为 `pl.String`）：

```
fruit.select(pl.col(pl.String)).columns
```

```
['name', 'color', 'origin']
```

你可以给 `pl.col()` 传递多个列名或数据类型：

```
fruit.select(pl.col(pl.Boolean, pl.Int64)).columns
```

```
['weight', 'is_round']
```

或者，如果更方便，你可以将它们作为列表传递：

```
fruit.select(pl.col(["name", "color"])).columns
```

```
['name', 'color']
```

但是，你不能混合列名和数据类型：

```
fruit.select(pl.col([pl.String, "is_round"])).columns
```

```
TypeError: argument 'dtypes': 'str' is not a Polars data type
```

#### 从字面值创建

要基于其他 Python 值创建新表达式，可以使用函数 `pl.lit()`。*Lit* 是 “literal”（字面值）的缩写。接下来的几个示例使用 `pl.select()` 函数执行表达式，该函数从一个新的空 DataFrame 开始：

```
pl.select(pl.lit(42))
```

```
shape: (1, 1)

┌─────────┐
│ literal │
│ ---     │
│ i32     │
╞═════════╡
│ 42      │
└─────────┘
```

注意，列名字面上就是 `literal`。你可以使用 `Expr.alias()` 方法给这个列一个更好的名字：

```
pl.select(pl.lit(42).alias("answer"))
```

```
shape: (1, 1)

┌────────┐
│ answer │
│ ---    │
│ i32    │
╞════════╡
│ 42     │
└────────┘
```

当你使用 `pl.select()` 函数执行这些表达式时，构造的 Series 只有一个值。但是，当你对非空 DataFrame 执行相同的表达式时，Series 的长度将等于行数：

```
fruit.with_columns(pl.lit("Earth").alias("planet"))
```

```
shape: (10, 6)

┌────────────┬────────┬────────┬──────────┬───────────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin        │ planet │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---    │
│ str        │ i64    │ str    │ bool     │ str           │ str    │
╞════════════╪════════╪════════╪══════════╪═══════════════╪════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ Earth  │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ Earth  │
│ Blueberry  │ 1      │ blue   │ false    │ North America │ Earth  │
│ Cantaloupe │ 2500   │ orange │ true     │ Africa        │ Earth  │
│ Cranberry  │ 2      │ red    │ false    │ North America │ Earth  │
│ Elderberry │ 1      │ black  │ false    │ Europe        │ Earth  │
│ Orange     │ 130    │ orange │ true     │ Asia          │ Earth  │
│ Papaya     │ 1000   │ orange │ false    │ South America │ Earth  │
│ Peach      │ 150    │ orange │ true     │ Asia          │ Earth  │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │ Earth  │
└────────────┴────────┴────────┴──────────┴───────────────┴────────┘
```

如你所见，值 `Earth` 被重复，使得 Series `planet` 的长度等于 DataFrame 的行数。只有当你向函数 `pl.lit()` 传递单个值时，值才会自动重复。当你传递多个值，但值的数量少于行数时，你会得到错误：

```
fruit.with_columns(pl.lit(pl.Series([False, True])).alias("row_is_even"))
```

```
ShapeError: unable to add a column of length 2 to a DataFrame of height 10
```

关键要点是，你将使用相同的语法来完成不同的任务。这与表达式的下一个特性相关：可重用性。

#### 可重用

表达式是 Python 对象。在前面的例子中，我们创建了表达式对象 `is_orange`，并通过将其传递给 `fruit` DataFrame 的不同方法来重用它。更进一步，没有什么能阻止我们在完全不同的 DataFrame 上使用相同的表达式：

```
flowers = pl.DataFrame({
    "name": ["Tiger lily", "Blue flag", "African marigold"],
    "latin": ["Lilium columbianum", "Iris versicolor", "Tagetes erecta"],
    "color": ["orange", "purple", "orange"]
})
flowers.filter(is_orange)
```

```
shape: (2, 3)

┌──────────────────┬────────────────────┬────────┐
│ name             │ latin              │ color  │
│ ---              │ ---                │ ---    │
│ str              │ str                │ str    │
╞══════════════════╪════════════════════╪════════╡
│ Tiger lily       │ Lilium columbianum │ orange │
│ African marigold │ Tagetes erecta     │ orange │
└──────────────────┴────────────────────┴────────┘
```

#### 高效

因为表达式是惰性的，你可以在执行之前对其进行优化。Polars 将通过分析表达式中的操作来最小化构造 Series 所需的计算次数。此外，当一个函数被赋予多个表达式时，它们会并行执行。

总而言之，表达式具有许多有利的特性。让我们继续创建表达式。



此外，值列表 `[False, True]` 首先通过 `pl.Series()` 构造函数转换为一个 Series。否则，Polars 会创建一个列表列，其中每一行都包含这两个值：

```python
fruit.with_columns(pl.lit([False, True]).alias("row_is_even"))
```

```
shape: (10, 6)

┌────────────┬────────┬────────┬──────────┬───────────────┬───────────────┐
│ name       │ weight │ color  │ is_round │ origin        │ row_is_even   │
│ ---        │ ---    │ ---    │ ---      │ ---           │ ---           │
│ str        │ i64    │ str    │ bool     │ str           │ list[bool]    │
╞════════════╪════════╪════════╪══════════╪═══════════════╪═══════════════╡
│ Avocado    │ 200    │ green  │ false    │ South America │ [false, true] │
│ Banana     │ 120    │ yellow │ false    │ Asia          │ [false, true] │
│ …          │ …      │ …      │ …        │ …             │ …             │
│ Peach      │ 150    │ orange │ true     │ Asia          │ [false, true] │
│ Watermelon │ 5000   │ green  │ true     │ Africa        │ [false, true] │
└────────────┴────────┴────────┴──────────┴───────────────┴───────────────┘
```

要显式地重复值固定次数，你可以使用函数 `pl.repeat()`。函数 `pl.zeros()` 和 `pl.ones()` 分别是 `pl.repeat(0.0)` 和 `pl.repeat(1.0)` 的别名：

```python
pl.select(
    pl.repeat("Ello", 3).alias("hello"),
    pl.zeros(3),
    pl.ones(3)
)
```

```
shape: (3, 3)

┌───────┬───────┬──────┐
│ hello │ zeros │ ones │
│ ---   │ ---   │ ---  │
│ str   │ f64   │ f64  │
╞═══════╪═══════╪══════╡
│ Ello  │ 0.0   │ 1.0  │
│ Ello  │ 0.0   │ 1.0  │
│ Ello  │ 0.0   │ 1.0  │
└───────┴───────┴──────┘
```

请记住，每个 Series 的长度必须相同；否则你会得到一个错误：

```python
fruit.with_columns(pl.repeat("Earth", 9).alias("planet"))
```

```
ShapeError: unable to add a column of length 9 to a DataFrame of height 10
```

#### 从范围创建

Polars 提供了一些便捷函数，用于创建整数、日期、时间和日期时间的范围。它们列在 表 5-1 中。

表 5-1. 创建范围的函数

| 函数 | 描述 |
| --- | --- |
| `pl.arange(…)` | 一个整数范围（`pl.int_range(…)` 的别名） |
| `pl.date_range(…)` | 一个日期范围 |
| `pl.date_ranges(…)` | 每个元素都是一个日期范围 |
| `pl.datetime_range(…)` | 一个日期时间范围 |
| `pl.datetime_ranges(…)` | 每个元素都是一个日期时间范围 |
| `pl.int_range(…)` | 一个整数范围 |
| `pl.int_ranges(…)` | 每个元素都是一个整数范围 |
| `pl.time_range(…)` | 一个时间范围 |
| `pl.time_ranges(…)` | 每个元素都是一个时间范围 |

以下示例演示了函数 `pl.int_range()`、其别名 `pl.arange()` 和 `pl.int_ranges()`。它还简要介绍了方法 `Expr.list.len()`，该方法计算 `int_range` 列中每个列表的元素数量：

```python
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

┌───────┬──────┬──────────────┬──────────────┐
│ start │ end  │ int_range    │ range_length │
│ ---   │ ---  │ ---          │ ---          │
│ i64   │ f64  │ list[i64]    │ u32          │
╞═══════╪══════╪══════════════╪══════════════╡
│ 0     │ 0.0  │ []           │ 0            │
│ 1     │ 4.0  │ [1, 2, 3]    │ 3            │
│ 2     │ 16.0 │ [2, 3, … 15] │ 14           │
│ 3     │ 36.0 │ [3, 4, … 35] │ 33           │
│ 4     │ 64.0 │ [4, 5, … 63] │ 60           │
└───────┴──────┴──────────────┴──────────────┘
```

请注意，函数 `pl.int_ranges()` 生成一个 Series，其中每个元素都是一个整数列表。函数 `pl.date_ranges`、`pl.datetime_ranges` 和 `pl.time_ranges()` 的工作方式类似，但分别用于日期、日期时间和时间：

```python
from datetime import date
pl.select(
    pl.date_range(date(1985, 10, 21), date(1985, 10, 26)).alias("start"),
    pl.repeat(date(2021, 10, 21), 6).alias("end")
).with_columns(
    pl.datetime_ranges("start", "end", interval="1h").alias("range")
)
```

```
shape: (6, 3)

┌────────────┬────────────┬──────────────────────────────────────────────┐
│ start      │ end        │ range                                        │
│ ---        │ ---        │ ---                                          │
│ date       │ date       │ list[datetime[μs]]                           │
╞════════════╪════════════╪══════════════════════════════════════════════╡
│ 1985-10-21 │ 2021-10-21 │ [1985-10-21 00:00:00, 1985-10-21 01:00:00, … │
│ 1985-10-22 │ 2021-10-21 │ [1985-10-22 00:00:00, 1985-10-22 01:00:00, … │
│ 1985-10-23 │ 2021-10-21 │ [1985-10-23 00:00:00, 1985-10-23 01:00:00, … │
│ 1985-10-24 │ 2021-10-21 │ [1985-10-24 00:00:00, 1985-10-24 01:00:00, … │
│ 1985-10-25 │ 2021-10-21 │ [1985-10-25 00:00:00, 1985-10-25 01:00:00, … │
│ 1985-10-26 │ 2021-10-21 │ [1985-10-26 00:00:00, 1985-10-26 01:00:00, … │
└────────────┴────────────┴──────────────────────────────────────────────┘
```



```
在第 8 章中，我们将更详细地介绍如何处理时间数据（如日期和时间）。

#### 创建表达式的其他函数

有许多函数可用于创建表达式。遗憾的是，我们无法在本章中涵盖所有函数。不过，为了让你了解其可能性，我们将简要提及几个函数、它们的功能以及我们将在何处更详细地介绍它们。

首先，函数`pl.count()`顾名思义，用于计算行数。它最常用于使用`df.group_by()`方法进行聚合时。这将在第 9 章中介绍。

其次，函数`pl.element()`表示列表中的单个元素。它与`Expr.list.eval()`方法结合使用，以对列表中的每个元素应用表达式。我们将在第 8 章中更详细地解释这一点。

最后，如果你想使用 SQL 创建表达式，函数`pl.sql_expr()`会非常方便。

#### 重命名表达式

重命名表达式——这最终决定了将要构建的 Series 的名称——是非常常见的操作。你可能想要重命名表达式的原因有很多，包括：

*   为了更好地表达列的内容

*   为了避免重复的列名

*   为了清理列名

*   为了更改默认的列名

#### 好的命名

拥有好的表达式名称与拥有好的变量名称同样重要。它们会极大地影响代码的质量。我们个人建议使用全小写的列名，并使用下划线分隔单词。

更改表达式名称的最常用方法是`Expr.alias()`。与表达式名称相关的其他方法可在`Expr.name`命名空间中找到（参见表 5-2）。方法`Expr.name.map_fields()`、`Expr.name.prefix_fields()`和`Expr.name.suffix_fields()`只能在表达式的数据类型为`pl.Struct`时使用。

表 5-2. 重命名表达式的方法

| 方法 | 描述 |
| --- | --- |
| `Expr.alias(…)` | 重命名表达式。 |
| `Expr.name.keep()` | 保留表达式的原始根名称。 |
| `Expr.name.map(…)` | 通过将函数映射到根名称上来重命名表达式。 |
| `Expr.name.prefix(…)` | 为表达式的根列名添加前缀。 |
| `Expr.name.suffix(…)` | 为表达式的根列名添加后缀。 |
| `Expr.name.to_lowercase()` | 将根列名转换为小写。 |
| `Expr.name.to_uppercase()` | 将根列名转换为大写。 |
| `Expr.name.map_fields(…)` | 通过将函数映射到字段名称上来重命名结构体的字段。 |
| `Expr.name.prefix_fields(…)` | 为结构体的所有字段名称添加前缀。 |
| `Expr.name.suffix_fields(…)` | 为结构体的所有字段名称添加后缀。 |

为了说明，考虑这个具有一些任意列名的小 DataFrame：

```python
df = pl.DataFrame({"text": "value", "An integer": 5040, "BOOLEAN": True})

df
```

```
shape: (1, 3)

┌───────┬────────────┬─────────┐
│ text  │ An integer │ BOOLEAN │
│ ---   │ ---        │ ---     │
│ str   │ i64        │ bool    │
╞═══════╪════════════╪═════════╡
│ value │ 5040       │ true    │
└───────┴────────────┴─────────┘
```

我们可以使用各种方法来更改这些列名：

```python
df.select(
    pl.col("text").name.to_uppercase(),
    pl.col("An integer").alias("int"),
    pl.col("BOOLEAN").name.to_lowercase(),
)
```

```
shape: (1, 3)

┌───────┬──────┬─────────┐
│ TEXT  │ int  │ boolean │
│ ---   │ ---  │ ---     │
│ str   │ i64  │ bool    │
╞═══════╪══════╪═════════╡
│ value │ 5040 │ true    │
└───────┴──────┴─────────┘
```

#### 链式命名操作

在撰写本文时，Polars 只允许每个表达式进行一次命名操作。因此，以下操作是不允许的：

```python
df.select(
    pl.all()
    .name.to_lowercase()
    .name.map(lambda s: s.replace(" ", "_"))
)
```

```
PanicException: no `rename_alias` expected at this point
```

一个解决方案是将所有操作组合成一个（匿名）函数，然后使用`Expr.name.map()`方法应用它：

```python
df.select(
    pl.all()
    .name.map(lambda s: s.lower().replace(" ", "_"))
)
```

```
shape: (1, 3)

┌───────┬────────────┬─────────┐
│ text  │ an_integer │ boolean │
│ ---   │ ---        │ ---     │
│ str   │ i64        │ bool    │
╞═══════╪════════════╪═════════╡
│ value │ 5040       │ true    │
└───────┴────────────┴─────────┘
```

此限制可能会在未来的 Polars 版本中解除。

#### 表达式是惯用的

你已经知道表达式是惰性的，并且需要执行才能有用。我们理解这可能需要时间来适应，特别是如果你习惯于使用 Pandas 等包的非惰性（即时）工作方式。

所以这里要提醒一下。所有表达式方法和内联操作也适用于 Series。例如，前面使用表达式的过滤行示例可以重写为直接使用 Series：

```python
fruit.filter(
    (fruit["weight"] > 1000) & fruit["is_round"]
)
```

```
shape: (2, 5)

┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```

如果你有使用 Pandas 的经验，那么这种语法看起来会很熟悉，你可能会在使用 Polars 时倾向于这样写。

虽然上面的代码与原始示例产生相同的结果，但它是即时执行的。因此，它不使用 Polars 查询引擎，也不进行任何优化。此外，这两个组件是串行执行的，而不是并行执行。

当你将多个方法应用于 LazyFrame 时，这一点变得更加清晰。这是一个使用表达式的示例：

```python
(
    fruit
    .lazy()
    .filter((pl.col("weight") > 1000) & pl.col("is_round"))
    .with_columns(pl.col("name").str.ends_with("berry").alias("is_berry"))
    .collect()
)
```

```
shape: (2, 6)

┌────────────┬────────┬────────┬──────────┬────────┬──────────┐
│ name       │ weight │ color  │ is_round │ origin │ is_berry │
│ ---        │ ---    │ ---    │ ---      │ ---    │ ---      │
│ str        │ i64    │ str    │ bool     │ str    │ bool     │
╞════════════╪════════╪════════╪══════════╪════════╪══════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │ false    │
│ Watermelon │ 5000   │ green  │ true     │ Africa │ false    │
└────────────┴────────┴────────┴──────────┴────────┴──────────┘
```

现在是一个不使用表达式的示例：

```python
(
    fruit
    .lazy()
    .filter((fruit["weight"] > 1000) & fruit["is_round"])
    .with_columns(fruit["name"].str.ends_with("berry").alias("is_berry"))
    .collect()
)
```

```
ShapeError: unable to add a column of length 10 to a DataFrame of height 2
```



没错：Polars 无法优化执行计划，而且**现在**你还必须小心地按正确顺序应用方法以避免出错。（错误的原因是，`df.filter()` 方法将 DataFrame 缩减为两行，而变量 `fruit` 仍然指向一个包含 10 行的 DataFrame。）

基于这些原因，我们总是鼓励你使用表达式。在 Polars 中，惰性求值是值得的。

### 结论

表达式是 Polars 的核心。在关于表达式的第一章中，我们介绍了它们的基础知识：它们是什么、在哪里使用、如何创建，以及为什么它们如此优雅高效。在下一章中，我们将解释如何通过添加操作来延续表达式。

^(1) 是的，牛油果实际上是一种水果——准确地说，是一种大型的单籽浆果。

## 第六章\. 延续表达式

在上一章中，你学习了如何从头开始*创建*一个表达式。一个裸表达式只能让你走到这一步。在本章中，你将学习如何通过添加额外的操作（或方法）来*延续*一个表达式。

更具体地说，你将学习如何：

*   执行数学变换

*   处理缺失值

*   对值应用平滑处理

*   选择特定值

*   使用统计方法汇总值

### 大量的方法

本章讨论了超过 138 种方法。不可能完整详细地解释和演示每一种方法。有关更多细节和示例，请参阅 [Polars API 参考文档](https://docs.pola.rs/py-polars/html/reference/)。

对于本章中的一些代码片段，我们使用 `math` 和 `numpy` 模块来访问某些常量（如 `math.pi`）以及生成随机值：

```python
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

我们没有将 138 种方法作为一个长列表呈现，而是根据它们使用的输入和输出的形状，将它们组织成五个部分。在这五个部分中，我们在适用的情况下将方法分组到不同的类别中。不属于任何类别的方法被放在“其他”部分。图 6-1 展示了延续表达式的操作类型。

![操作类型](img/operation-types.png)

#### 图 6-1\. 延续表达式的操作类型

### 相关方法，不同章节

虽然我们相信这种组织方式很有用，但它确实导致某些相关的方法出现在不同的章节中。例如，`Expr.unique()` 和 `Expr.is_unique()` 都与唯一值有关，但因为前者可能会减少 Series 的长度而后者不会，所以它们被放在不同的章节中。

以下是四个示例，用以说明我们所说的各种操作类型。

#### 示例 A：逐元素操作

在第一个示例中，我们将使用两个方法来创建两个额外的列：`Expr.sqrt()` 和 `Expr.interpolate()`。这两个方法都是*逐元素*操作（即，它们一次考虑一个元素），并保持 Series 的长度不变。

```python
penguins = (

    pl.read_csv("data/penguins.csv", null_values="NA")

    .select(

        "species",

        "island",

        "sex",

        "year",

        pl.col("body_mass_g").alias("mass") / 1000

    ))

penguins.with_columns(

    pl.col("mass").sqrt().alias("mass_sqrt"),  

    pl.col("mass").interpolate().alias("mass_filled")  

)
```

```
shape: (344, 7)

┌───────────┬───────────┬────────┬──────┬───────┬───────────┬─────────────┐

│ species   │ island    │ sex    │ year │ mass  │ mass_sqrt │ mass_filled │

│ ---       │ ---       │ ---    │ ---  │ ---   │ ---       │ ---         │

│ str       │ str       │ str    │ i64  │ f64   │ f64       │ f64         │

╞═══════════╪═══════════╪════════╪══════╪═══════╪═══════════╪═════════════╡

│ Adelie    │ Torgersen │ male   │ 2007 │ 3.75  │ 1.936492  │ 3.75        │

│ Adelie    │ Torgersen │ female │ 2007 │ 3.8   │ 1.949359  │ 3.8         │

│ Adelie    │ Torgersen │ female │ 2007 │ 3.25  │ 1.802776  │ 3.25        │

│ Adelie    │ Torgersen │ null   │ 2007 │ null  │ null      │ 3.35        │

│ Adelie    │ Torgersen │ female │ 2007 │ 3.45  │ 1.857418  │ 3.45        │

│ …         │ …         │ …      │ …    │ …     │ …         │ …           │

│ Chinstrap │ Dream     │ male   │ 2009 │ 4.0   │ 2.0       │ 4.0         │

│ Chinstrap │ Dream     │ female │ 2009 │ 3.4   │ 1.843909  │ 3.4         │

│ Chinstrap │ Dream     │ male   │ 2009 │ 3.775 │ 1.942936  │ 3.775       │

│ Chinstrap │ Dream     │ male   │ 2009 │ 4.1   │ 2.024846  │ 4.1         │

│ Chinstrap │ Dream     │ female │ 2009 │ 3.775 │ 1.942936  │ 3.775       │

└───────────┴───────────┴────────┴──────┴───────┴───────────┴─────────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO1-1)

`Expr.sqrt()` 方法计算 `mass` 列的平方根。注意空值如何保持为空。

![2](img/#ch06.html_co_continuing_expressions_CO1-2)

最好按物种对缺失值进行插值，这样我们才能得到更准确的结果。

#### 示例 B：汇总为单个值的操作

在第二个示例中，我们应用两个将 Series 汇总为单个值的方法：

```python
penguins.select(

    pl.col("mass").mean(),

    pl.col("island").mode().first()  

)
```

```
shape: (1, 2)

┌──────────┬────────┐

│ mass     │ island │

│ ---      │ ---    │

│ f64      │ str    │

╞══════════╪════════╡

│ 4.201754 │ Biscoe │

└──────────┴────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO2-1)

小心——`Expr.mode()` 方法根据输入可能会产生多个值。这就是为什么我们用 `Expr.first()` 方法来延续表达式，以确保只有一个值。

#### 示例 C：汇总为一个或多个值的操作

在第三个示例中，我们使用 `Expr.unique()` 方法来获取 Series 中的唯一值。这是一种汇总为一个或多个值的操作类型。

```python
penguins.select(

    pl.col("island").unique()

)
```

```
shape: (3, 1)

┌───────────┐

│ island    │

│ ---       │

│ str       │

╞═══════════╡

│ Dream     │

│ Biscoe    │

│ Torgersen │

└───────────┘
```

#### 示例 D：扩展操作

在第四个示例中，我们使用 `Expr.extend_constant()` 方法将一个特定值附加到 Series 的末尾。这种类型的操作使用较少。这个例子可能有点刻意，但它确实说明了如果你添加额外的方法，表达式可以变得多么强大：

```python
penguins.select(

    pl.col("species")

    .unique()  

    .repeat_by(3000)  

    .explode()  

    .extend_constant("Saiyan", n=1)  

)
```

```
shape: (9_001, 1)

┌───────────┐

│ species   │

│ ---       │

│ str       │

╞═══════════╡

│ Chinstrap │

│ Chinstrap │

│ Chinstrap │

│ Chinstrap │

│ Chinstrap │

│ …         │

│ Adelie    │

│ Adelie    │

│ Adelie    │

│ Adelie    │

│ Saiyan    │

└───────────┘
```




获取该 Series 的三个唯一值。

将每个值重复 3,000 次。这将生成一个包含三个长列表的 Series。

使用 `explode` 方法得到一个包含 9,000 个值的长 Series。

在 Series 末尾再添加一个值。结果是一个长度略超过 9,000 的 Series。

通过这四个示例，你应该对我们可以用来延续表达式的操作类型有了概念。

### 逐元素操作

本节介绍的是每次考虑一个元素的操作。每个元素独立计算，它们出现的顺序无关紧要。例如，用于计算每个值平方根的 `Expr.sqrt()` 方法，以及用于对值进行四舍五入的 `Expr.round()` 方法。

在接下来的五个小节中，我们将探讨用于执行数学变换、与三角函数相关、用于四舍五入和分箱、处理缺失值或无穷值以及其他方面的逐元素操作。

#### 执行数学变换的操作

数学变换，例如计算对数或平方根，构成了任何数据相关任务的基础。表 6-1 中列出的方法都执行某种数学变换。两个表达式之间的算术运算（如加法和乘法）将在下一章讨论，因为那主要是关于*组合*表达式。

表 6-1. 用于执行基本数学变换的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.abs()` | 计算绝对值。 |
| `Expr.cbrt()` | 计算元素的立方根。 |
| `Expr.exp()` | 逐元素计算指数。 |
| `Expr.log(…)` | 计算以给定底数的对数。 |
| `Expr.log10()` | 逐元素计算输入数组的以 10 为底的对数。 |
| `Expr.log1p()` | 计算每个元素加一的自然对数。 |
| `Expr.sign()` | 逐元素计算符号指示。 |
| `Expr.sqrt()` | 计算元素的平方根。 |

以下代码片段演示了 `Expr.abs()`、`Expr.exp()`、`Expr.log()`、`Expr.log10()`、`Expr.log1p()`、`Expr.sign()`、`Expr.sqrt()` 方法在各种数值上的用法。`Expr.cbrt()` 方法的用法类似。

```python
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

```
shape: (6, 8)
┌──────────┬──────────┬────────┬────────┬────────┬───────┬──────┬────────┐
│ x        │ abs      │ exp    │ log2   │ log10  │ log1p │ sign │ sqrt   │
│ ---      │ ---      │ ---    │ ---    │ ---    │ ---   │ ---  │ ---    │
│ f64      │ f64      │ f64    │ f64    │ f64    │ f64   │ i64  │ f64    │
╞══════════╪══════════╪════════╪════════╪════════╪═══════╪══════╪════════╡
│ -2.000   │ 2.000    │ 0.135  │ NaN    │ NaN    │ NaN   │ -1   │ NaN    │
│ 0.000    │ 0.000    │ 1.000  │ -inf   │ -inf   │ 0.000 │ 0    │ 0.000  │
│ 0.500    │ 0.500    │ 1.649  │ -1.000 │ -0.301 │ 0.405 │ 1    │ 0.707  │
│ 1.000    │ 1.000    │ 2.718  │ 0.000  │ 0.000  │ 0.693 │ 1    │ 1.000  │
│ 2.718    │ 2.718    │ 15.154 │ 1.443  │ 0.434  │ 1.313 │ 1    │ 1.649  │
│ 1000.000 │ 1000.000 │ inf    │ 9.966  │ 3.000  │ 6.909 │ 1    │ 31.623 │
└──────────┴──────────┴────────┴────────┴────────┴───────┴──────┴────────┘
```

`Expr.log()` 方法是这里唯一需要参数的方法，即对数的底数。

#### 与三角函数相关的操作

三角函数是数学的一个分支，研究三角形中角与边之间的关系。它在数据科学的各个方面都起着至关重要的作用，包括信号处理、空间数据分析和特征工程。表 6-2 列出了 Polars 支持的所有与三角函数相关的方法。

表 6-2. 与三角函数相关的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arccos()` | 逐元素计算反余弦值。 |
| `Expr.arccosh()` | 逐元素计算反双曲余弦值。 |
| `Expr.arcsin()` | 逐元素计算反正弦值。 |
| `Expr.arcsinh()` | 逐元素计算反双曲正弦值。 |
| `Expr.arctan()` | 逐元素计算反正切值。 |
| `Expr.arctanh()` | 逐元素计算反双曲正切值。 |
| `Expr.cos()` | 逐元素计算余弦值。 |
| `Expr.cosh()` | 逐元素计算双曲余弦值。 |
| `Expr.degrees()` | 从弧度转换为角度。 |
| `Expr.radians()` | 从角度转换为弧度。 |
| `Expr.sin()` | 逐元素计算正弦值。 |
| `Expr.sinh()` | 逐元素计算双曲正弦值。 |
| `Expr.tan()` | 逐元素计算正切值。 |
| `Expr.tanh()` | 逐元素计算双曲正切值。 |

在下面的代码片段中，我们将 `Expr.arccos()`、`Expr.cos()`、`Expr.degrees()`、`Expr.radians()` 和 `Expr.sin()` 方法应用于各种数值。其余方法，即 `Expr.arccosh()`、`Expr.arcsin()`、`Expr.arcsinh()`、`Expr.arctan()`、`Expr.arctanh()`、`Expr.cosh()`、`Expr.sinh()`、`Expr.tan()` 和 `Expr.tanh()` 可以类似地使用。这些方法都不需要参数。

```python
(
    pl.DataFrame({"x": [-math.pi, 0, 1, math.pi, 2*math.pi, 90, 180, 360]})
    .with_columns(
        arccos=pl.col("x").arccos(),  
        cos=pl.col("x").cos(),
        degrees=pl.col("x").degrees(),
        radians=pl.col("x").radians(),
        sin=pl.col("x").sin(),
    )
)
```

```
shape: (8, 6)
┌───────────┬──────────┬───────────┬──────────────┬───────────┬─────────────┐
│ x         │ arccos   │ cos       │ degrees      │ radians   │ sin         │
│ ---       │ ---      │ ---       │ ---          │ ---       │ ---         │
│ f64       │ f64      │ f64       │ f64          │ f64       │ f64         │
╞═══════════╪══════════╪═══════════╪══════════════╪═══════════╪═════════════╡
│ -3.141593 │ NaN      │ -1.0      │ -180.0       │ -0.054831 │ -1.2246e-16 │
│ 0.0       │ 1.570796 │ 1.0       │ 0.0          │ 0.0       │ 0.0         │
│ 1.0       │ 0.0      │ 0.540302  │ 57.29578     │ 0.017453  │ 0.841471    │
│ 3.141593  │ NaN      │ -1.0      │ 180.0        │ 0.054831  │ 1.2246e-16  │
│ 6.283185  │ NaN      │ 1.0       │ 360.0        │ 0.109662  │ -2.4493e-16 │
│ 90.0      │ NaN      │ -0.448074 │ 5156.620156  │ 1.570796  │ 0.893997    │
│ 180.0     │ NaN      │ -0.59846  │ 10313.240312 │ 3.141593  │ -0.801153   │
│ 360.0     │ NaN      │ -0.283691 │ 20626.480625 │ 6.283185  │ 0.958916    │
└───────────┴──────────┴───────────┴──────────────┴───────────┴─────────────┘
```





![1](img/#ch06.html_co_continuing_expressions_CO5-1)

在逐元素操作中，当某个操作结果为 `NaN` 时，其他值不会受到影响。

#### 四舍五入与分类操作

有时你的数据包含过多精度或过多不同的值。在这种情况下，将它们四舍五入或划分为离散类别会很有用。表 6-3 列出了 Polars 为此提供的方法^(1)。

表 6-3. 用于四舍五入和分箱的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.ceil()` | 向上取整到最接近的整数值。 |
| `Expr.clip(…)` | 将数组中的值裁剪（限制）到最小和最大边界。 |
| `Expr.cut(…)` | 将连续值切割成离散类别。 |
| `Expr.floor()` | 向下取整到最接近的整数值。 |
| `Expr.qcut(…)` | 根据分位数将连续值切割成离散类别。 |
| `Expr.round(…)` | 按小数位数对底层浮点数据进行四舍五入。 |

下面，我们对一系列数字演示这些方法（以及两次 `Expr.round()`）。

```python
(
    pl.DataFrame({"x": [-6, -0.5, 0, 0.5, math.pi, 9.9, 9.99, 9.999]})
    .with_columns(
        ceil=pl.col("x").ceil(),
        clip=pl.col("x").clip(-1, 1),
        cut=pl.col("x").cut([-1, 1], labels=["bad", "neutral", "good"]),
        floor=pl.col("x").floor(),
        qcut=pl.col("x").qcut([0.5], labels=["below median", "above median"]),
        round2=pl.col("x").round(2),
        round0=pl.col("x").round(0),
    )
)
```

```
shape: (8, 8)
┌──────────┬──────┬──────┬─────────┬───────┬──────────────┬────────┬────────┐
│ x        │ ceil │ clip │ cut     │ floor │ qcut         │ round2 │ round0 │
│ ---      │ ---  │ ---  │ ---     │ ---   │ ---          │ ---    │ ---    │
│ f64      │ f64  │ f64  │ cat     │ f64   │ cat          │ f64    │ f64    │
╞══════════╪══════╪══════╪═════════╪═══════╪══════════════╪════════╪════════╡
│ -6.0     │ -6.0 │ -1.0 │ bad     │ -6.0  │ below median │ -6.0   │ -6.0   │
│ -0.5     │ -0.0 │ -0.5 │ neutral │ -1.0  │ below median │ -0.5   │ -1.0   │
│ 0.0      │ 0.0  │ 0.0  │ neutral │ 0.0   │ below median │ 0.0    │ 0.0    │
│ 0.5      │ 1.0  │ 0.5  │ neutral │ 0.0   │ below median │ 0.5    │ 1.0    │
│ 3.141593 │ 4.0  │ 1.0  │ good    │ 3.0   │ above median │ 3.14   │ 3.0    │
│ 9.9      │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 9.9    │ 10.0   │
│ 9.99     │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 9.99   │ 10.0   │
│ 9.999    │ 10.0 │ 1.0  │ good    │ 9.0   │ above median │ 10.0   │ 10.0   │
└──────────┴──────┴──────┴─────────┴───────┴──────────────┴────────┴────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO6-1)

方法 `Expr.cut()` 和 `Expr.qcut()` 构造一个分类序列。如果你希望它是整数，你可以在表达式中添加，例如 `Expr.cast(pl.Int64)`。

![2](img/#ch06.html_co_continuing_expressions_CO6-2)

即使使用 `Expr.round(0)`（或使用 `Expr.ceil()` 或 `Expr.floor()`）四舍五入到零位小数，类型仍然是浮点数。

#### 处理缺失值或无穷值的操作

当你的数据基于现实世界时，你必然会有一些缺失值。`NaN` 或无穷值通常是某些无效转换的结果。如果你需要处理这些，Polars 提供了一些便捷的方法（参见 表 6-4）。本章后面还有一些以序列方式处理缺失值的方法。

表 6-4. 涉及缺失值或无穷值的逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.fill_nan(…)` | 用填充值填充浮点 NaN 值。 |
| `Expr.fill_null(…)` | 使用指定的值或策略填充空值。 |
| `Expr.is_finite()` | 返回一个布尔序列，指示哪些值是有限的。 |
| `Expr.is_infinite()` | 返回一个布尔序列，指示哪些值是无穷的。 |
| `Expr.is_nan()` | 返回一个布尔序列，指示哪些值是 NaN。 |
| `Expr.is_not_nan()` | 返回一个布尔序列，指示哪些值不是 NaN。 |
| `Expr.is_not_null()` | 返回一个布尔序列，指示哪些值不是 null。 |
| `Expr.is_null()` | 返回一个布尔序列，指示哪些值是 null。 |

下面的代码片段将方法 `Expr.fill_nan()`、`Expr.fill_null()`、`Expr.is_finite()`、`Expr.is_infinite()`、`Expr.is_nan()` 和 `Expr.is_null()` 应用于一些数值，其中一些是无穷的或缺失的。方法 `Expr.is_not_nan()` 和 `Expr.is_not_null()` 分别产生 `Expr.is_nan()` 和 `Expr.is_null()` 的逆结果。

```python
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
┌──────┬──────────┬───────────┬───────────┬─────────────┬────────┬─────────┐
│ x    │ fill_nan │ fill_null │ is_finite │ is_infinite │ is_nan │ is_null │
│ ---  │ ---      │ ---       │ ---       │ ---         │ ---    │ ---     │
│ f64  │ f64      │ f64       │ bool      │ bool        │ bool   │ bool    │
╞══════╪══════════╪═══════════╪═══════════╪═════════════╪════════╪═════════╡
│ 42.0 │ 42.0     │ 42.0      │ true      │ true        │ false  │ false   │
│ NaN  │ 999.0    │ NaN       │ false     │ false       │ true   │ false   │
│ null │ null     │ 0.0       │ null      │ null        │ null   │ true    │
│ inf  │ inf      │ inf       │ false     │ false       │ false  │ false   │
│ -inf │ -inf     │ -inf      │ false     │ false       │ false  │ false   │
└──────┴──────────┴───────────┴───────────┴─────────────┴────────┴─────────┘
```

#### NaN 与 Null

这是一个很好的提醒，`NaN` 和 `null` 不是同一类型。如果你需要在序列中填充这两种类型，你可以在表达式中添加 `Expr.fill_nan()` 和 `Expr.fill_null()`。如果你需要知道一个值是 `NaN` 还是 `null`，你可以将 `Expr.is_nan()` 和 `Expr.is_null()` 与布尔 OR 运算符（`|`）组合使用：

```python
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
┌──────┬───────────┬───────────┐
│ x    │ fill_both │ is_either │
│ ---  │ ---       │ ---       │
│ f64  │ f64       │ bool      │
╞══════╪═══════════╪═══════════╡
│ 42.0 │ 42.0      │ false     │
│ NaN  │ 0.0       │ true      │
│ null │ 0.0       │ true      │
│ inf  │ inf       │ false     │
│ -inf │ -inf      │ false     │
└──────┴───────────┴───────────┘
```

你将在下一章了解更多关于布尔运算符的知识。你是否真的*想要*以相同方式处理 `NaN` 和 `null` 取决于手头的任务。

#### 其他操作

有三个逐元素操作不属于上述任何类别（参见 表 6-5）。

表 6-5. 杂项逐元素操作

| 方法 | 描述 |
| --- | --- |
| `Expr.hash(…)` | 对选择中的元素进行哈希处理。 |
| `Expr.repeat_by(…)` | 按给定表达式中的指定次数重复此序列中的元素。 |
| `Expr.replace(…)` | 根据重映射字典替换列中的值。 |

以下代码片段演示了这三个方法：

```python
(
    pl.DataFrame({"x": ["here", "there", "their", "they're"]})
    .with_columns(
        hash=pl.col("x").hash(seed=1337),
        repeat_by=pl.col("x").repeat_by(3),
        replace=pl.col("x").replace({
            "here": "there",
```





"they're": "they are",

})

)

```

```

shape: (4, 4)

┌─────────┬──────────────────────┬─────────────────────────────────┬──────────┐

│ x       │ hash                 │ repeat_by                       │ replace  │

│ ---     │ ---                  │ ---                             │ ---      │

│ str     │ u64                  │ list[str]                       │ str      │

╞═════════╪══════════════════════╪═════════════════════════════════╪══════════╡

│ here    │ 12695211751326448172 │ ["here", "here", "here"]        │ there    │

│ there   │ 17329794691236705436 │ ["there", "there", "there"]     │ there    │

│ their   │ 2663095961041830581  │ ["their", "their", "their"]     │ their    │

│ they're │ 6743063676290245144  │ "they're", "they're", "they'r… │ they are │

└─────────┴──────────────────────┴─────────────────────────────────┴──────────┘

```

[![1](img/#ch06.html_co_continuing_expressions_CO7-1)

使用 `Expr.hash()` 方法时，不同的计算机或使用不同版本 Polars 的计算机将生成不同的哈希值。更多信息可在 [AHash 网站](https://docs.rs/ahash/latest/ahash/) 上找到。

### 非归约的逐列操作

在接下来的章节中，我们将不再关注逐元素操作，而是关注*逐列操作*。这意味着整个 Series 被转换，其值本身（有时也包括它们的顺序）相互依赖。示例包括用于计算累积和的 `Expr.cum_sum()` 方法，以及用于填充缺失值的 `Expr.forward_fill()` 方法。

在接下来的六个小节中，我们将探讨不改变 Series 长度的操作，这包括累积、填充、移位、计算滚动统计量、排序等操作。

#### 累积操作

累积操作遍历 Series 并维护，例如，总和或最大值。Polars 提供的所有累积方法请参见 表 6-6。

表 6-6\. 累积的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.cum_count(…)` | 获取一个数组，其中包含在每个元素处计算的累积计数。 |
| `Expr.cum_max(…)` | 获取一个数组，其中包含在每个元素处计算的累积最大值。 |
| `Expr.cum_min(…)` | 获取一个数组，其中包含在每个元素处计算的累积最小值。 |
| `Expr.cum_prod(…)` | 获取一个数组，其中包含在每个元素处计算的累积乘积。 |
| `Expr.cum_sum(…)` | 获取一个数组，其中包含在每个元素处计算的累积和。 |
| `Expr.diff(…)` | 计算第 n 阶离散差分。 |
| `Expr.pct_change(…)` | 计算值之间的百分比变化。 |

所有这些方法都接受一个参数 `reverse`，它指示是否应首先反转 Series，即在应用操作之前。下面的代码片段将所有方法应用于各种数值，包括一个缺失值和一个 `NaN`：

```

(

    pl.DataFrame({"x": [0, 1, 2, None, 2, np.NaN, -1, 2]})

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

```

shape: (8, 8)

┌──────┬───────────┬─────────┬─────────┬──────────┬─────────┬──────┬────────────┐

│ x    │ cum_count │ cum_max │ cum_min │ cum_prod │ cum_sum │ diff │ pct_change │

│ ---  │ ---       │ ---     │ ---     │ ---      │ ---     │ ---  │ ---        │

│ f64  │ u32       │ f64     │ f64     │ f64      │ f64     │ f64  │ f64        │

╞══════╪═══════════╪═════════╪═════════╪══════════╪═════════╪══════╪════════════╡

│ 0.0  │ 1         │ 0.0     │ 0.0     │ NaN      │ 0.0     │ null │ null       │

│ 1.0  │ 2         │ 1.0     │ 0.0     │ NaN      │ 1.0     │ 1.0  │ inf        │

│ 2.0  │ 3         │ 2.0     │ 0.0     │ NaN      │ 3.0     │ 1.0  │ 1.0        │

│ null │ 3         │ null    │ null    │ null     │ null    │ null │ 0.0        │

│ 2.0  │ 4         │ 2.0     │ 0.0     │ NaN      │ 5.0     │ null │ 0.0        │

│ NaN  │ 5         │ 2.0     │ 0.0     │ NaN      │ NaN     │ NaN  │ NaN        │

│ -1.0 │ 6         │ 2.0     │ -1.0    │ -2.0     │ NaN     │ NaN  │ NaN        │

│ 2.0  │ 7         │ 2.0     │ -1.0    │ 2.0      │ NaN     │ 3.0  │ -3.0       │

└──────┴───────────┴─────────┴─────────┴──────────┴─────────┴──────┴────────────┘

```

![1](img/#ch06.html_co_continuing_expressions_CO8-1)

`Expr.cum_count()` 方法不计算缺失值。

![2](img/#ch06.html_co_continuing_expressions_CO8-2)

如果我们没有反转此操作，那么整个列将被零填充。

### 传染性 NaN

`NaN` 可能会影响逐列操作的输出。在此示例中：

*   `Expr.cum_count()`、`Expr.cum_max()` 和 `Expr.cum_min()` 的输出完全不受影响。

*   一旦遇到 `NaN`，`Expr.cum_prod()` 和 `Expr.cum_sum()` 的输出就会持续受到影响。

*   `Expr.diff()` 和 `Expr.pct_change()` 的输出仅对每个 `NaN` 影响两个值。

#### 填充和移位操作

表 6-7 列出了用于填充和移位的非归约逐列方法。

表 6-7\. 用于填充和移位的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.backward_fill(…)` | 用下一个要看到的值填充缺失值。 |
| `Expr.forward_fill(…)` | 用最近看到的值填充缺失值。 |
| `Expr.interpolate(…)` | 使用插值填充缺失值。 |
| `Expr.shift(…)` | 将值移动给定的周期。 |

让我们将 `Expr.backward_fill()`、`Expr.forward_fill()`、`Expr.interpolate()`（两次）和 `Expr.shift()`（两次）方法应用于一些值，包括缺失值：

```

(

    pl.DataFrame({"x": [-1, 0, 1, None, None, 3, 4, math.nan, 6]})

    .with_columns(

        backward_fill=pl.col("x").backward_fill(),  

        forward_fill=pl.col("x").forward_fill(limit=1),

        interp1=pl.col("x").interpolate(method="linear"),  

        interp2=pl.col("x").interpolate(method="nearest"),

        shift1=pl.col("x").shift(1),

        shift2=pl.col("x").shift(-2),

    )

)

```

```

shape: (9, 7)

┌──────┬───────────────┬──────────────┬──────────┬─────────┬────────┬────────┐

│ x    │ backward_fill │ forward_fill │ interp1  │ interp2 │ shift1 │ shift2 │

│ ---  │ ---           │ ---          │ ---      │ ---     │ ---    │ ---    │

│ f64  │ f64           │ f64          │ f64      │ f64     │ f64    │ f64    │

╞══════╪═══════════════╪══════════════╪══════════╪═════════╪════════╪════════╡

│ -1.0 │ -1.0          │ -1.0         │ -1.0     │ -1.0    │ null   │ 1.0    │

│ 0.0  │ 0.0           │ 0.0          │ 0.0      │ 0.0     │ -1.0   │ null   │

│ 1.0  │ 1.0           │ 1.0          │ 1.0      │ 1.0     │ 0.0    │ null   │

│ null │ 3.0           │ 1.0          │ 1.666667 │ 1.0     │ 1.0    │ 3.0    │

│ null │ 3.0           │ null         │ 2.333333 │ 3.0     │ null   │ 4.0    │

│ 3.0  │ 3.0           │ 3.0          │ 3.0      │ 3.0     │ null   │ NaN    │

│ 4.0  │ 4.0           │ 4.0          │ 4.0      │ 4.0     │ 3.0    │ 6.0    │

│ NaN  │ NaN           │ NaN          │ NaN      │ NaN     │ 4.0    │ null   │

│ 6.0  │ 6.0           │ 6.0          │ 6.0      │ 6.0     │ NaN    │ null   │

└──────┴───────────────┴──────────────┴──────────┴─────────┴────────┴────────┘




```
![1](img/#ch06.html_co_continuing_expressions_CO9-1)

`NaN`值不会被填充或插值。

![2](img/#ch06.html_co_continuing_expressions_CO9-2)

注意两种插值方法`linear`和`nearest`之间的区别。前者在 Series 中前一个和下一个非缺失值之间进行插值，而后者使用实际最近的非缺失值。

#### 与重复值相关的操作

有四种非归约的 Series 级方法用于处理唯一值和重复值（参见表 6-8）。还有其他方法也涉及此功能，但由于它们会减少 Series 的长度，将在本章后面讨论。

表 6-8\. 返回布尔 Series 的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.is_duplicated()` | 获取一个布尔 Series，指示哪些值是重复的。 |
| `Expr.is_first_distinct()` | 获取一个布尔 Series，指示哪些值是首次出现的唯一值。 |
| `Expr.is_last_distinct()` | 获取一个布尔 Series，指示哪些值是最后出现的唯一值。 |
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

```
shape: (4, 5)
┌─────┬───────────────┬───────────────────┬──────────────────┬───────────┐
│ x   │ is_duplicated │ is_first_distinct │ is_last_distinct │ is_unique │
│ --- │ ---           │ ---               │ ---              │ ---       │
│ str │ bool          │ bool              │ bool             │ bool      │
╞═════╪═══════════════╪═══════════════════╪══════════════════╪═══════════╡
│ A   │ false         │ true              │ true             │ true      │
│ C   │ true          │ true              │ false            │ false     │
│ D   │ false         │ true              │ true             │ true      │
│ C   │ true          │ false             │ true             │ false     │
└─────┴───────────────┴───────────────────┴──────────────────┴───────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO10-1)

请记住，这些方法中的许多也可以应用于其他数据类型。

#### 计算滚动统计量的操作

滚动统计量用于平滑 Series 的值（参见表 6-9）。

表 6-9\. 用于滚动统计量的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.ewm_mean(…)` | 指数加权移动平均。 |
| `Expr.ewm_std(…)` | 指数加权移动标准差。 |
| `Expr.ewm_var(…)` | 指数加权移动方差。 |
| `Expr.rolling_apply(…)` | 应用自定义滚动窗口函数。 |
| `Expr.rolling_map(…)` | 计算自定义滚动窗口函数。 |
| `Expr.rolling_max(…)` | 对数组中的值应用滚动最大值（移动最大值）。 |
| `Expr.rolling_mean(…)` | 对数组中的值应用滚动平均值（移动平均值）。 |
| `Expr.rolling_median(…)` | 计算滚动中位数。 |
| `Expr.rolling_min(…)` | 对数组中的值应用滚动最小值（移动最小值）。 |
| `Expr.rolling_quantile(…)` | 计算滚动分位数。 |
| `Expr.rolling_skew(…)` | 计算滚动偏度。 |
| `Expr.rolling_std(…)` | 计算滚动标准差。 |
| `Expr.rolling_sum(…)` | 对数组中的值应用滚动求和（移动求和）。 |
| `Expr.rolling_var(…)` | 计算滚动方差。 |

以下代码片段将`Expr.ewm_mean()`、`Expr.rolling_mean()`和`Expr.rolling_min()`应用于某些股票数据的`close`列。其余方法的工作方式类似：

```python
stock = (
    pl.read_csv("data/stock/nvda/2023.csv", try_parse_dates=True)
    .select("date", "close")
    .with_columns(
        ewm_mean=pl.col("close").ewm_mean(com=7, ignore_nulls=True),  
        rolling_mean=pl.col("close").rolling_mean(window_size=7),
        rolling_min=pl.col("close").rolling_min(window_size=7),
    )
)
stock
```

```
shape: (124, 5)
┌────────────┬────────────┬────────────┬──────────────┬─────────────┐
│ date       │ close      │ ewm_mean   │ rolling_mean │ rolling_min │
│ ---        │ ---        │ ---        │ ---          │ ---         │
│ date       │ f64        │ f64        │ f64          │ f64         │
╞════════════╪════════════╪════════════╪══════════════╪═════════════╡
│ 2023-01-03 │ 143.149994 │ 143.149994 │ null         │ null        │
│ 2023-01-04 │ 147.490005 │ 145.464667 │ null         │ null        │
│ 2023-01-05 │ 142.649994 │ 144.398755 │ null         │ null        │
│ 2023-01-06 │ 148.589996 │ 145.664782 │ null         │ null        │
│ 2023-01-09 │ 156.279999 │ 148.388917 │ null         │ null        │
│ …          │ …          │ …          │ …            │ …           │
│ 2023-06-26 │ 406.320007 │ 407.54911  │ 425.805716   │ 406.320007  │
│ 2023-06-27 │ 418.76001  │ 408.950473 │ 424.695718   │ 406.320007  │
│ 2023-06-28 │ 411.170013 │ 409.227915 │ 422.445718   │ 406.320007  │
│ 2023-06-29 │ 408.220001 │ 409.101926 │ 418.180006   │ 406.320007  │
│ 2023-06-30 │ 423.019989 │ 410.841684 │ 417.118574   │ 406.320007  │
└────────────┴────────────┴────────────┴──────────────┴─────────────┘
```

由于在表格中很难看出这些方法之间的区别，让我们将其可视化（参见图 6-2）。

```python
from matplotlib.dates import DateFormatter
stock.plot.line(
    x="date",
    y=["close", "ewm_mean", "rolling_mean", "rolling_min"],
    xformatter=DateFormatter("%b %Y")
)
```

![stock rolling](img/stock-rolling.png)

##### 图 6-2\. 应用于股票数据的几种滚动统计量操作

在第 17 章中，你将学习更多关于使用 Polars 创建数据可视化的知识。

#### 排序操作

表 6-10 列出了 Polars 为排序表达式提供的方法。

表 6-10\. 排序的 Series 级操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_sort(…)` | 获取将对此列进行排序的索引值。 |
| `Expr.shuffle(…)` | 随机打乱此表达式的内容。 |
| `Expr.sort(…)` | 对此列进行排序。 |
| `Expr.sort_by(…)` | 根据其他列的顺序对此列进行排序。 |
| `Expr.reverse()` | 反转选择。 |
| `Expr.rank(…)` | 为数据分配排名，适当处理并列情况。 |

### 对表达式排序并不常见

在现实世界的数据集中，一行通常代表一个观测值或事件。因此，你很可能希望对整个行进行排序，以便每个观测值或事件的测量值保持在一起。然而，本节中的方法仅处理单个表达式或列。

让我们将这六个方法应用于几个数字。我们还添加了一个列`y`来演示`Expr.sort_by()`方法。

```python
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
┌──────┬─────┬──────────┬─────────┬──────┬─────────┬─────────┬──────┐
│ x    │ y   │ arg_sort │ shuffle │ sort │ sort_by │ reverse │ rank │
│ ---  │ --- │ ---      │ ---     │ ---  │ ---     │ ---     │ ---  │
│ i64  │ str │ u32      │ i64     │ i64  │ i64     │ i64     │ f64  │
╞══════╪═════╪══════════╪═════════╪══════╪═════════╪═════════╪══════╡
```



#### 其他操作

有一个非归约的逐列操作不属于上述任何类别（参见表 6-11）。

表 6-11\. 另一个逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.rle_id()` | 将值映射到游程 ID。 |

让我们将 `Expr.rle_id()` 应用于一个数值 Series：

```python
(
    pl.DataFrame({"x": [33, 33, 27, 33, 60, 60, 60, 33, 60]})
    .with_columns(
        rle_id=pl.col("x").rle_id(),
    )
)
```

```
shape: (9, 2)
┌─────┬────────┐
│ x   │ rle_id │
│ --- │ ---    │
│ i64 │ u32    │
╞═════╪════════╡
│ 33  │ 0      │
│ 33  │ 0      │
│ 27  │ 1      │
│ 33  │ 2      │
│ 60  │ 3      │
│ 60  │ 3      │
│ 60  │ 3      │
│ 33  │ 4      │
│ 60  │ 5      │
└─────┴────────┘
```

### 归约为单个值的逐列操作

我们继续讨论逐列操作，但在本节中，我们将关注将 Series 中所有值归约为单个值的操作。示例包括用于计算平均值的 `Expr.mean()` 方法和用于计算缺失值数量的 `Expr.null_count()` 方法。

在接下来的四个小节中，我们将探讨使用量词、通过计算统计量、通过计数以及其他方式归约为单个值的操作。

#### 量词操作

使用量词可以将多个布尔值归约为一个值。Polars 通过 `Expr.all()` 和 `Expr.any()` 支持全称量词和存在量词（参见表 6-12）。

表 6-12\. 使用量词归约为单个值的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.all(…)` | 返回列中所有值是否均为 True。 |
| `Expr.any(…)` | 返回列中是否有任何值为 True。 |

这两个方法都接受一个参数 `ignore_nulls`，用于指示是否应忽略缺失值。以下代码片段将 `Expr.all()` 和 `Expr.any()` 应用于三个布尔列 `x`、`y` 和 `z`：

```python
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
┌───────┬───────┬───────┬───────┬───────┬───────┐
│ x_all │ y_all │ z_all │ x_any │ y_any │ z_any │
│ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │
│ bool  │ bool  │ bool  │ bool  │ bool  │ bool  │
╞═══════╪═══════╪═══════╪═══════╪═══════╪═══════╡
│ false │ true  │ false │ true  │ true  │ false │
└───────┴───────┴───────┴───────┴───────┴───────┘
```

#### 计算统计量的操作

Polars 支持多种方法来计算数值 Series 的各种统计量（参见表 6-13）。

表 6-13\. 通过计算统计量归约为单个元素的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.entropy(…)` | 计算熵。 |
| `Expr.kurtosis(…)` | 计算数据集的峰度（Fisher 或 Pearson）。 |
| `Expr.max()` | 获取最大值。 |
| `Expr.mean()` | 获取平均值。 |
| `Expr.median()` | 使用线性插值获取中位数。 |
| `Expr.min()` | 获取最小值。 |
| `Expr.nan_max()` | 获取最大值，但传播/处理遇到的 NaN 值。 |
| `Expr.nan_min()` | 获取最小值，但传播/处理遇到的 NaN 值。 |
| `Expr.product()` | 计算表达式的乘积。 |
| `Expr.quantile(…)` | 获取分位数值。 |
| `Expr.skew(…)` | 计算数据集的样本偏度。 |
| `Expr.std(…)` | 获取标准差。 |
| `Expr.sum()` | 获取总和值。 |
| `Expr.var(…)` | 获取方差。 |

在以下代码片段中，我们将 `Expr.max()`、`Expr.mean()`、`Expr.quantile()`、`Expr.skew()`、`Expr.std()`、`Expr.sum()` 和 `Expr.var()` 方法应用于一百万个值。这些值是从均值为 5、标准差为 3 的正态分布中采样得到的。

```python
samples = rng.normal(loc=5, scale=3, size=1_000_000)
(
    pl.DataFrame({"x": samples})
    .select(
        max=pl.col("x").max(),
        mean=pl.col("x").mean(),
        quantile=pl.col("x").quantile(quantile=0.95),
        skew=pl.col("x").skew(),
        std=pl.col("x").std(),
        sum=pl.col("x").sum(),
        var=pl.col("x").var(),
    )
)
```

```
shape: (1, 7)
┌───────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ max       │ mean     │ quantile │ skew     │ std      │ sum      │ var      │
│ ---       │ ---      │ ---      │ ---      │ ---      │ ---      │ ---      │
│ f64       │ f64      │ f64      │ f64      │ f64      │ f64      │ f64      │
╞═══════════╪══════════╪══════════╪══════════╪══════════╪══════════╪══════════╡
│ 20.752443 │ 4.994978 │ 9.931565 │ 0.003245 │ 2.999926 │ 4.9950e6 │ 8.999558 │
└───────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

其他方法 `Expr.entropy()`、`Expr.kurtosis()`、`Expr.median()`、`Expr.min()`、`Expr.nan_max()`、`Expr.nan_min()` 和 `Expr.product()` 的工作方式类似。

#### 计数操作

Polars 提供了几种用于计数特定内容的方法（参见表 6-14）。

表 6-14\. 通过计数归约为单个元素的逐列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.approx_n_unique()` | 唯一值的近似计数。 |
| `Expr.count()` | 计算此表达式中的值数量。 |
| `Expr.len()` | 计算此表达式中的值数量。 |
| `Expr.n_unique()` | 计算唯一值数量。 |
| `Expr.null_count()` | 计算空值数量。 |

为了演示这些方法，让我们生成 1,729 个介于 0 到 10,000 之间的随机整数，并将其中一个值设为缺失：

```python
samples = pl.Series(rng.integers(low=0, high=10_000, size=1_729))
samples[403] = None  
df_ints = (
    pl.DataFrame({"x": samples})
    .with_row_index()  
)
df_ints.slice(400, 6) 
```

```
shape: (6, 2)
┌───────┬──────┐
│ index │ x    │
│ ---   │ ---  │
│ u32   │ i64  │
╞═══════╪══════╡
│ 400   │ 807  │
│ 401   │ 8634 │
│ 402   │ 2109 │
│ 403   │ null │
│ 404   │ 1740 │
│ 405   │ 3333 │
└───────┴──────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO11-1)

第 403 个元素被设为缺失。

![2](img/#ch06.html_co_continuing_expressions_CO11-3)

DataFrame 方法 `df.with_row_index()` 添加一个行索引作为第一列。

![3](img/#ch06.html_co_continuing_expressions_CO11-4)

我们使用 DataFrame 方法 `df.slice()` 来显示行的子集。

让我们将这五个方法应用于列 `x`：

```python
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
┌─────────────────┬───────┬──────┬──────────┬────────────┐
│ approx_n_unique │ count │ len  │ n_unique │ null_count │
│ ---             │ ---   │ ---  │ ---      │ ---        │
│ u32             │ u32   │ u32  │ u32      │ u32        │
╞═════════════════╪═══════╪══════╪══════════╪════════════╡
│ 1572            │ 1728  │ 1729 │ 1575     │ 1          │
└─────────────────┴───────┴──────┴──────────┴────────────┘
```



#### 其他操作

有八个逐系列操作符可以汇总为一个结果，它们不属于上述任何类别（参见表 6-15）。

表 6-15\. 几个汇总为一个元素的杂项逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_max()` | 获取最大值的索引。 |
| `Expr.arg_min()` | 获取最小值的索引。 |
| `Expr.first()` | 获取第一个值。 |
| `Expr.get(…)` | 通过索引返回单个值。 |
| `Expr.implode()` | 将值聚合为一个列表。 |
| `Expr.last()` | 获取最后一个值。 |
| `Expr.lower_bound()` | 计算下界。 |
| `Expr.upper_bound()` | 计算上界。 |

下面我们对与上一节相同的值应用 `Expr.arg_min()`、`Expr.first()`、`Expr.get()`、`Expr.implode()`、`Expr.last()` 和 `Expr.upper_bound()` 方法。`Expr.arg_max()` 方法与 `Expr.arg_min()` 类似，`Expr.lower_bound()` 与 `Expr.upper_bound()` 类似。

```python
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
┌─────────┬───────┬──────┬───────────────────┬──────┬─────────────────────┐
│ arg_min │ first │ get  │ implode           │ last │ upper_bound         │
│ ---     │ ---   │ ---  │ ---               │ ---  │ ---                 │
│ u32     │ i64   │ i64  │ list[i64]         │ i64  │ i64                 │
╞═════════╪═══════╪══════╪═══════════════════╪══════╪═════════════════════╡
│ 0       │ 0     │ null │ [0, 7245, … 3723] │ 3723 │ 9223372036854775807 │
└─────────┴───────┴──────┴───────────────────┴──────┴─────────────────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO12-1)

结果为 `null`，因为在上一节中，我们将第 403 个元素设为了缺失值。

### 汇总为一个或多个结果的逐系列操作

除了汇总为一个结果的逐系列操作外，还有一些操作会汇总为一个或多个结果。输出系列的实际长度取决于具体值。

在接下来的四个小节中，我们将介绍基于唯一值、通过选择、通过删除缺失值以及其他方式汇总为一个或多个结果的逐系列操作。

#### 与唯一值相关的操作

表 6-16 列出了四个与唯一值相关的方法。

表 6-16\. 几个基于唯一值汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_unique()` | 获取第一个唯一值的索引。 |
| `Expr.unique(…)` | 获取此表达式的唯一值。 |
| `Expr.unique_counts()` | 按出现顺序返回唯一值的计数。 |
| `Expr.value_counts(…)` | 统计唯一值的出现次数。 |

让我们将这四个方法应用于一个字符串系列：

```python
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
┌────────────┬────────┬───────────────┬──────────────┐
│ arg_unique │ unique │ unique_counts │ value_counts │
│ ---        │ ---    │ ---           │ ---          │
│ u32        │ str    │ u32           │ struct[2]    │
╞════════════╪════════╪═══════════════╪══════════════╡
│ 0          │ A      │ 1             │ {"C",2}      │
│ 1          │ C      │ 2             │ {"D",1}      │
│ 2          │ D      │ 1             │ {"A",1}      │
└────────────┴────────┴───────────────┴──────────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO13-1)

保持值的顺序在计算上更为密集。

![2](img/#ch06.html_co_continuing_expressions_CO13-2)

`Expr.value_counts()` 的结果数据类型为 `pl.Struct`；它是 `Expr.unique()` 和 `Expr.unique_counts()` 的组合，但顺序不一定相同。

#### 选择操作

表 6-17 列出了几种根据位置或值选择特定元素的方法。

表 6-17\. 几个通过选择汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.bottom_k(…)` | 返回最小的 k 个元素。 |
| `Expr.head(…)` | 获取前 n 行。 |
| `Expr.limit(…)` | 获取前 n 行（`Expr.head()` 的别名）。 |
| `Expr.sample(…)` | 从该表达式中采样。 |
| `Expr.slice(…)` | 获取该表达式的一个切片。 |
| `Expr.tail(…)` | 获取最后 n 行。 |
| `Expr.gather(…)` | 按索引取值。 |
| `Expr.gather_every(…)` | 取系列中每第 n 个值并作为新系列返回。 |
| `Expr.top_k(…)` | 返回最大的 k 个元素。 |

以下代码片段将 `Expr.bottom_k()`、`Expr.head()`、`Expr.sample()`、`Expr.slice()`、`Expr.gather()`、`Expr.gather_every()` 和 `Expr.top_k()` 方法应用于之前生成的样本。

`Expr.limit()` 方法是 `Expr.head()` 的别名。`Expr.tail()` 方法的工作方式与 `Expr.head()` 类似，只是从末尾开始。

```python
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
┌──────────┬──────┬────────┬───────┬────────┬──────────────┬───────┐
│ bottom_k │ head │ sample │ slice │ gather │ gather_every │ top_k │
│ ---      │ ---  │ ---    │ ---   │ ---    │ ---          │ ---   │
│ i64      │ i64  │ i64    │ i64   │ i64    │ i64          │ i64   │
╞══════════╪══════╪════════╪═══════╪════════╪══════════════╪═══════╡
│ null     │ 0    │ 6871   │ 807   │ 7245   │ 0            │ 9998  │
│ 0        │ 7245 │ 2202   │ 8634  │ 7245   │ 8680         │ 9988  │
│ 1        │ 5227 │ 7328   │ 2109  │ 5227   │ 8483         │ 9988  │
│ 6        │ 2747 │ 1648   │ null  │ 2747   │ 8358         │ 9986  │
│ 7        │ 9816 │ 5761   │ 1740  │ 2657   │ 1805         │ 9985  │
│ 10       │ 2657 │ 9315   │ 3333  │ 5393   │ 3638         │ 9979  │
│ 21       │ 4578 │ 8370   │ 788   │ 8203   │ 5843         │ 9975  │
└──────────┴──────┴────────┴───────┴────────┴──────────────┴───────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO14-1)

请注意，空值排在最前面。

![2](img/#ch06.html_co_continuing_expressions_CO14-2)

必须匹配高度为 7，否则会收到长度不匹配的错误。在此示例中，从长度为 1,729 的系列中每 247 个值取一个，得到 7 个值。

#### 删除缺失值的操作

表 6-18 列出了两种删除缺失值的方法：`Expr.drop_nans()` 和 `Expr.drop_nulls()`。

表 6-18\. 几个通过删除缺失值汇总为一个或多个元素的逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.drop_nans()` | 删除浮点数 NaN 值。 |
| `Expr.drop_nulls()` | 删除所有空值。 |

以下是应用这两种方法的方式：

```python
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
┌───────────┬────────────┐
│ drop_nans │ drop_nulls │
│ ---       │ ---        │
│ f64       │ f64        │
╞═══════════╪════════════╡
│ null      │ 1.0        │
│ 1.0       │ 2.0        │
│ 2.0       │ 3.0        │
│ 3.0       │ NaN        │
└───────────┴────────────┘
```



#### 其他操作

有六个逐系列操作符，它们将结果汇总为一个或多个元素，且不属于上述任何类别（参见表 6-19）。

表 6-19\. 将结果汇总为一个或多个元素的杂项逐系列操作

| 方法 | 描述 |
| --- | --- |
| `Expr.arg_true()` | 返回表达式求值为 True 的索引。 |
| `Expr.flatten()` | 展平列表或字符串列。 |
| `Expr.mode()` | 计算出现次数最多的值。 |
| `Expr.reshape(…)` | 将此表达式重塑为扁平的 Series 或列表 Series。 |
| `Expr.rle()` | 获取相同值连续段的长度。 |
| `Expr.search_sorted(…)` | 查找应插入元素以保持顺序的索引。 |

下面我们对一个未排序的整数 Series 应用 `Expr.arg_true()`、`Expr.mode()`、`Expr.reshape()`、`Expr.rle()` 和 `Expr.search_sorted()` 方法。我们分别演示这些方法，因为它们构造的 Series 长度不同。

首先，`Expr.arg_true()` 方法可以如下应用：

```python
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
┌──────────┐
│ arg_true │
│ ---      │
│ u32      │
╞══════════╡
│ 4        │
│ 5        │
│ 6        │
│ 8        │
└──────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO15-1)

我们首先使用大于运算符 (`>=`) 获取一个布尔 Series。你将在下一章中了解更多关于此运算符和其他比较运算符的信息。

其次，`Expr.mode()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers})
    .select(
        mode=pl.col("x").mode(),
    )
)
```

```
shape: (2, 1)
┌──────┐
│ mode │
│ ---  │
│ i64  │
╞══════╡
│ 60   │
│ 33   │
└──────┘
```

第三，`Expr.reshape()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers})
    .select(
        reshape=pl.col("x").reshape((3, 3)),  
    )
)
```

```
shape: (3, 1)
┌──────────────┐
│ reshape      │
│ ---          │
│ list[i64]    │
╞══════════════╡
│ [33, 33, 27] │
│ [33, 60, 60] │
│ [60, 33, 60] │
└──────────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO16-1)

元素总数需要保持不变。例如，无法将其重塑为 5 行，其中最后一行是一个包含单个元素的 `pl.List`。

第四，`Expr.rle()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers})
    .select(
        rle=pl.col("x").rle(),  
    )
)
```

```
shape: (6, 1)
┌───────────┐
│ rle       │
│ ---       │
│ struct[2] │
╞═══════════╡
│ {2,33}    │
│ {1,27}    │
│ {1,33}    │
│ {3,60}    │
│ {1,33}    │
│ {1,60}    │
└───────────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO17-1)

与本章前面讨论的 `Expr.rle_id()` 进行比较。

最后，`Expr.search_sorted()` 方法可以如下应用：

```python
(
    pl.DataFrame({"x": numbers})
    .select(
        rle=pl.col("x").sort().search_sorted(42),  
    )
)
```

```
shape: (1, 1)
┌─────┐
│ rle │
│ --- │
│ u32 │
╞═════╡
│ 5   │
└─────┘
```

![1](img/#ch06.html_co_continuing_expressions_CO18-1)

`Expr.search_sorted()` 方法在已排序的 Series 上可能最有用。

#### 扩展 Series 的操作

只有两个操作可以扩展 Series 的长度（参见表 6-20）。

表 6-20\. 两个扩展 Series 的操作

| 方法 | 描述 |
| --- | --- |
| `Expr.explode()` | 展开列表表达式。 |
| `Expr.extend_constant(…)` | 用一个常量值扩展 Series。 |

下面，我们使用 `Expr.explode()` 方法将列表 Series 转换为常规的扁平 Series：

```python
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
┌─────────┐
│ explode │
│ ---     │
│ str     │
╞═════════╡
│ a       │
│ b       │
│ c       │
│ d       │
└─────────┘
```

我们在本章开头演示了 `Expr.extend_constant()` 方法。

### 结论

在本章中，你学习了许多通过附加操作来延续表达式的不同方法。这些操作根据它们构造的 Series 的长度进行了组织。在下一章中，你将学习如何组合表达式。

^(1) 从技术上讲，`Expr.qcut()` 方法不是逐元素操作，因为分位数基于整个 Series。在这种情况下，我们认为最好将其与其近亲 `Expr.cut()` 保持接近。

## 第 7 章\. 组合表达式

既然你已经理解了表达式的基础知识，并了解了延续它们的各种方法，现在是时候学习如何组合它们了。

每当你要构造的 Series 基于多个值或列时，就需要组合表达式。这种情况发生的频率可能比你想象的要高：例如，当你想计算两个浮点列之间的比率、基于多个条件过滤行，或者将多个字符串列连接成一个时。

事实上，你在前面的章节中已经多次组合过表达式。让我们看一个来自第 5 章的例子来刷新你的记忆：

```python
fruit = pl.read_csv("data/fruit.csv")
fruit.filter(pl.col("is_round") & (pl.col("weight") > 1000))
```

```
shape: (2, 5)
┌────────────┬────────┬────────┬──────────┬────────┐
│ name       │ weight │ color  │ is_round │ origin │
│ ---        │ ---    │ ---    │ ---      │ ---    │
│ str        │ i64    │ str    │ bool     │ str    │
╞════════════╪════════╪════════╪══════════╪════════╡
│ Cantaloupe │ 2500   │ orange │ true     │ Africa │
│ Watermelon │ 5000   │ green  │ true     │ Africa │
└────────────┴────────┴────────┴──────────┴────────┘
```



这段代码分两步将两个现有列（`is_round` 和 `weight`）和一个值（`1000`）组合成一个表达式。然后，`df.filter()` 方法使用这个表达式来过滤行。

由于括号的组织方式，比较运算符大于（`>`）将 `weight` 列与值 `1000` 组合。当值更大时，它会产生布尔值 `True`。其次，布尔与运算符（`&`）将 `is_round` 列与第一步构建的 Series 组合。只有当两者都为 `True` 时，输出才为 `True`。`df.filter()` 方法将 `True` 解释为“保留此行”。

在 Polars 中组合表达式，这仅仅是冰山一角。在本章中，你将了解内联运算符和方法链之间的区别。你还将学习如何组合表达式：

*   通过算术运算，如加法和乘法
*   通过比较，如大于和等于
*   使用布尔代数，如合取和否定
*   通过位运算，如与和异或
*   使用各种模块级函数

### 内联运算符与方法

在前两章中，你使用了方法链来延续表达式。要组合表达式，你通常可以使用内联运算符而不是方法链。两种方法产生相同的结果，如 图 7-1 所示。

#### 注意

虽然每个内联运算符都有一个对应的 `Expr` 方法，但并非每个用于组合表达式的方法（或函数）都有对应的内联运算符。例如 `Expr.dot()` 方法和 `pl.concat_list()` 函数。

![表达式组合](img/expressions-combining.png)

#### 图 7-1\. 使用内联运算符或方法链组合表达式产生相同的结果

为了在代码中说明这一点，以下代码片段使用两种方法将两列 `i` 和 `j` 相乘：

```python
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
┌─────┬─────┬──────┬────────────┐
│ i   │ j   │ *    │ Expr.mul() │
│ --- │ --- │ ---  │ ---        │
│ f64 │ i64 │ f64  │ f64        │
╞═════╪═════╪══════╪════════════╡
│ 6.0 │ 7   │ 42.0 │ 42.0       │
│ 0.0 │ 1   │ 0.0  │ 0.0        │
│ 2.0 │ 2   │ 4.0  │ 4.0        │
│ 2.5 │ 3   │ 7.5  │ 7.5        │
└─────┴─────┴──────┴────────────┘
```

正如预期的那样，两种方法产生相同的结果。我们认为，内联运算符周围的空格清楚地表明你正在将两个表达式组合成一个新的表达式。因此，我们通常建议你使用相应的内联运算符（如果存在的话）。但是，请注意，使用内联运算符方法时，你需要将新表达式括在括号中，以便继续使用其他方法。

关于表达式的乘法就到这里。现在让我们看看一些其他的算术运算。

### 算术运算

算术是任何数据相关任务的基石。你可以使用表达式和 Python 值进行算术运算。

这里有一个关于水果的例子，将 `weight` 列（一个表达式）除以 `1000`（一个 Python 整数）：

```python
fruit.select(
    pl.col("name"),
    (pl.col("weight") / 1000)
)
```

```
shape: (10, 2)
┌────────────┬────────┐
│ name       │ weight │
│ ---        │ ---    │
│ str        │ f64    │
╞════════════╪════════╡
│ Avocado    │ 0.2    │
│ Banana     │ 0.12   │
│ Blueberry  │ 0.001  │
│ Cantaloupe │ 2.5    │
│ Cranberry  │ 0.002  │
│ Elderberry │ 0.001  │
│ Orange     │ 0.13   │
│ Papaya     │ 1.0    │
│ Peach      │ 0.15   │
│ Watermelon │ 5.0    │
└────────────┴────────┘
```

表 7-1 列出了在 Polars 中执行算术运算的所有内联运算符和方法。

表 7-1\. 用于执行算术运算的内联运算符及其对应的方法

| 内联运算符 | 方法 | 描述 |
| --- | --- | --- |
| `+` | `Expr.add(…)` | 加法 |
| `-` | `Expr.sub(…)` | 减法 |
| `*` | `Expr.mul(…)` | 乘法 |
| `/` | `Expr.truediv(…)` | 除法 |
| `//` | `Expr.floordiv(…)` | 整除 |
| `**` | `Expr.pow(…)` | 幂运算 |
| `%` | `Expr.mod(…)` | 取模 |
| N/A | `Expr.dot(…)` | 点积 |

以下代码片段演示了如何在两个整数列（`i` 和 `j`）上使用这些内联运算符。Polars 在需要时会自动创建浮点列。由于 `Expr.dot()` 方法没有对应的内联运算符，我们使用该方法。

```python
pl.Config(float_precision=2, tbl_cell_numeric_alignment="RIGHT") 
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
        pl.col("i").dot(pl.col("j")).alias("i ⋅ j"), 
    )
)
```

```
shape: (5, 10)
┌─────┬─────┬───────┬───────┬───────┬───────┬────────┬────────┬───────┬───────┐
│   i │   j │ i + j │ i - j │ i * j │ i / j │ i // j │ i ** j │ j % 2 │ i ⋅ j │
│ --- │ --- │   --- │   --- │   --- │   --- │    --- │    --- │   --- │   --- │
│ i64 │ i64 │   i64 │   i64 │   i64 │   f64 │    i64 │    f64 │   i64 │   i64 │
╞═════╪═════╪═══════╪═══════╪═══════╪═══════╪════════╪════════╪═══════╪═══════╡
│   0 │   1 │     1 │    -1 │     0 │  0.00 │      0 │   0.00 │     1 │    12 │
│   2 │   2 │     4 │     0 │     4 │  1.00 │      1 │   4.00 │     0 │    12 │
│   2 │   3 │     5 │    -1 │     6 │  0.67 │      0 │   8.00 │     1 │    12 │
│  -2 │   4 │     2 │    -6 │    -8 │ -0.50 │     -1 │  16.00 │     0 │    12 │
│  -2 │  -5 │    -7 │     3 │    10 │  0.40 │      0 │  -0.03 │     1 │    12 │
└─────┴─────┴───────┴───────┴───────┴───────┴────────┴────────┴───────┴───────┘
```

![1](img/#ch07.html_co_combining_expressions_CO1-1)

我们暂时更改了这两个显示设置，以便将这个宽 DataFrame 放在页面上。

![2](img/#ch07.html_co_combining_expressions_CO1-2)

取模运算符（`%`）接受第二个表达式，就像其他算术运算一样。

![3](img/#ch07.html_co_combining_expressions_CO1-3)

由于点积没有对应的内联运算符，我们在列名中使用点字符（`⋅`）。点积也是这里唯一使用整列而不是元素的操作；这就是为什么最后一列包含相同的值（即 12）五次。

### 比较运算

*这些实验中哪些产生了显著结果？90 年代发行的哪些电影 IMDB 评分为 8.7 或更高？这些电压是否在允许范围内？* 这些都是涉及比较值的数据相关问题。

在 Polars 中比较值与在 Python 中非常相似，只是它们不能链式调用（如下所述）。

```python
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

比较操作总会构建一个布尔序列。这个序列可以作为一列添加到数据框中，但更常用于过滤行，使用 `df.filter()`，或在条件表达式中使用 `pl.when()`。

这是一个使用数据框 `fruit` 的示例，它使用大于或等于运算符 (`>=`) 比较 `weight` 列与值 `1000`。构建的布尔序列用于过滤行。

```python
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
┌────────────┬────────┐
│ name       │ weight │
│ ---        │ ---    │
│ str        │ i64    │
╞════════════╪════════╡
│ Cantaloupe │ 2500   │
│ Papaya     │ 1000   │
│ Watermelon │ 5000   │
└────────────┴────────┘
```

表 7-2 列出了 Polars 中执行比较的所有内联运算符和方法。

表 7-2. 执行比较的内联运算符及其方法

| 内联运算符 | 方法 | 描述 |
| --- | --- | --- |
| `<` | `Expr.lt(…)` | 小于 |
| `<=` | `Expr.le(…)` | 小于或等于 |
| `==` | `Expr.eq(…)` | 等于 |
| `>=` | `Expr.ge(…)` | 大于或等于 |
| `>` | `Expr.gt(…)` | 大于 |
| `!=` | `Expr.ne(…)` | 不等于 |

让我们对两个数值列 `a` 和 `b` 应用几个比较运算符：

```python
(
    pl.DataFrame({
        "a": [-273.15, 0, 42, 100],
        "b": [1.4142, 2.7183, 42, 3.1415]
    })
    .with_columns(
        (pl.col("a") == pl.col("b")).alias("a == b"),
        (pl.col("a") <= pl.col("b")).alias("a <= b"),
        (pl.all() > 0).name.suffix(" > 0"),
        ((pl.col("b") - pl.lit(2).sqrt()).abs() < 1e-3).alias("b ≈ √2"), 
        ((1 < pl.col("b")) & (pl.col("b") < 3)).alias("1 < b < 3")
    )
)
```

```
shape: (4, 8)
┌─────────┬────────┬────────┬────────┬───────┬───────┬────────┬───────────┐
│ a       │ b      │ a == b │ a <= b │ a > 0 │ b > 0 │ b ≈ √2 │ 1 < b < 3 │
│ ---     │ ---    │ ---    │ ---    │ ---   │ ---   │ ---    │ ---       │
│ f64     │ f64    │ bool   │ bool   │ bool  │ bool  │ bool   │ bool      │
╞═════════╪════════╪════════╪════════╪═══════╪═══════╪════════╪═══════════╡
│ -273.15 │ 1.4142 │ false  │ true   │ false │ true  │ true   │ true      │
│ 0.0     │ 2.7183 │ false  │ true   │ false │ true  │ false  │ true      │
│ 42.0    │ 42.0   │ true   │ true   │ true  │ true  │ false  │ false     │
│ 100.0   │ 3.1415 │ false  │ false  │ true  │ true  │ false  │ false     │
└─────────┴────────┴────────┴────────┴───────┴───────┴────────┴───────────┘
```

![1](img/#ch07.html_co_combining_expressions_CO2-1)

这里我们同时使用算术和比较来组合表达式。

以下代码片段演示了不同数据类型之间的更多比较。其中两种是不允许的：字符串与数字比较，以及日期时间与时间比较。

```python
pl.select(
    bool_num=pl.lit(True) > 0,
    time_time=pl.time(23, 58) > pl.time(0, 0),
    datetime_date=pl.datetime(1969, 7, 21, 2, 56) < pl.date(1976, 7, 20),
    str_num=pl.lit("5") < pl.lit(3).cast(pl.String), 
    datetime_time=pl.datetime(1999, 1, 1).dt.time() != pl.time(0, 0), 
).transpose(include_header=True,
            header_name="comparison",
            column_names=["allowed"])
```

```
shape: (5, 2)
┌───────────────┬─────────┐
│ comparison    │ allowed │
│ ---           │ ---     │
│ str           │ bool    │
╞═══════════════╪═════════╡
│ bool_num      │ true    │
│ time_time     │ true    │
│ datetime_date │ true    │
│ str_num       │ false   │
│ datetime_time │ false   │
└───────────────┴─────────┘
```

![1](img/#ch07.html_co_combining_expressions_CO3-1)

你不能比较字符串和数字。一个解决方案是先使用 `Expr.cast(pl.String)` 将数字转换为字符串。

![2](img/#ch07.html_co_combining_expressions_CO3-2)

你也不能比较日期时间和时间。一个解决方案是先使用方法 `Expr.dt.time()` 从日期时间中提取时间分量。

### 布尔代数运算

在上一节中，我们组合了两个比较表达式来检查 `x` 的值是否在两个值之间。让我们再次使用那个例子，但将 `x` 的值设置为 `7`。我们还将两个比较表达式赋值给两个变量 `p` 和 `q`。

```python
x = 7
p = pl.lit(3) < pl.lit(x)  # True
q = pl.lit(x) < pl.lit(5)  # False
pl.select(p & q).item()
```

```
False
```

我们使用布尔运算符 AND (`&`) 组合表达式 `p` 和 `q`，当且仅当 `p` 和 `q` 都为 `True` 时，结果才为 `True`。由于在这种情况下 `q` 为 `False`，因此结果为 `False`。这种布尔运算称为*合取*。

合取是布尔代数的三种基本运算之一：*合取* (`&`)、*析取* (`|`) 和*否定* (`~`)。^(1) 使用这三种基本运算，你可以创建任何*次级*布尔运算。

Polars 提供了一种次级运算：“异或” (`^`)。表 7-3 列出了四种布尔运算及其内联运算符和方法。

表 7-3. 执行布尔运算的内联运算符及其对应方法

| 运算 | 内联运算符 | 方法 | 描述 |
| --- | --- | --- | --- |
| 合取 | `&` | `Expr.and_(…)` | 逻辑与 |
| 析取 | `&#124;` | `Expr.or_(…)` | 逻辑或 |
| 否定 | `~` | `Expr.not_()` | 逻辑非 |
| 异或 | `^` | `Expr.xor(…)` | 逻辑异或 |

### 难看的下划线

在 Python 本身中，`and`、`or` 和 `not` 是保留关键字。这就是为什么 表 7-3 中列出的前三个方法末尾有下划线 (`_`)。它们很难看，但你很可能无论如何都会使用相应的内联运算符 (`&`、`|` 和 `~`)。

合取运算仅在两个表达式都为 `True` 时才产生 `True`。以下代码片段对 `p` 和 `q` 的所有可能组合应用了六种布尔运算（表 7-3 中列出的四种和两种额外运算^(2) 与非和或非）。输出被称为*真值表*。

```python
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
        (~(pl.col("p") & pl.col("q"))).alias("p ↑ q"),  
        ((pl.col("p").or_(pl.col("q"))).not_()).alias("p ↓ q")  
    )
)
```

```
shape: (4, 8)
┌───────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┐
│ p     │ q     │ p & q │ p | q │ ~p    │ p ^ q │ p ↑ q │ p ↓ q │
│ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │ ---   │
│ bool  │ bool  │ bool  │ bool  │ bool  │ bool  │ bool  │ bool  │
╞═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╪═══════╡
│ true  │ true  │ true  │ true  │ false │ false │ false │ false │
│ true  │ false │ false │ true  │ false │ true  │ true  │ false │
│ false │ true  │ false │ true  │ true  │ true  │ true  │ false │
│ false │ false │ false │ false │ true  │ false │ true  │ true  │
└───────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
```



### 位运算

NAND（非与）运算符并非 Polars 的内置功能，但可以通过组合 NOT（`~`）和 AND（`&`）运算符来模拟实现。

NOR（非或）运算符同理。此处我们使用一种替代语法，即使用方法而非内联运算符。

能够通过这些布尔运算组合布尔表达式，使你能够表达表达式之间的复杂关系。在下一节中，我们将把相同的方法和内联运算符应用于整数，而非布尔值。

你也可以将 AND（`&`）、OR（`|`）、XOR（`^`）和 NOT（`~`）运算符应用于整数。在这种情况下，这些运算符执行的是位运算。

以下示例将按位或运算符（`|`）应用于值 `10` 和 `34`，逻辑上得到 `42`：

```python
pl.select(pl.lit(10) | pl.lit(34)).item()
```

```
42
```

在底层，Polars 将 OR 运算符应用于构成数字 `10` 和 `34` 的每一对比特位。当至少一个输入比特位为 `1` 时，输出比特位为 `1`：

```
 00001010 (十进制 10)
OR 00100010 (十进制 34)
=  00101010 (十进制 42)
```

因此 `10 | 34` 的结果是 `42`，因为在 `10` 或 `34` 中，从右数第二、第四和第六位比特位都是 `1`。你可以将这些比特位视为一系列布尔值——逻辑是相同的。

表 7-4 列出了四种位运算及其对应的内联运算符和方法。

**表 7-4. 执行位运算的内联运算符及其方法。**

| 内联运算符 | 方法 | 描述 |
| --- | --- | --- |
| `&` | `Expr.and_(…)` | 按位与 |
| `&#124;` | `Expr.or_(…)` | 按位或 |
| `~` | `Expr.not_(…)` | 按位非 |
| `^` | `Expr.xor(…)` | 按位异或 |

以下代码片段将表 7-4 中列出的位运算应用于几个整数：

```python
bits = (
    pl.DataFrame({
        "x": [1, 1, 0, 0, 7, 10],
        "y": [1, 0, 1, 0, 2, 34]
    }, schema={"x": pl.UInt8, "y": pl.UInt8})  
    .with_columns(
        (pl.col("x") & pl.col("y")).alias("x & y"),
        (pl.col("x") | pl.col("y")).alias("x | y"),
        (~pl.col("x")).alias("~x"),
        (pl.col("x") ^ pl.col("y")).alias("x ^ y"),
    )
)
bits
```

```
shape: (6, 6)
┌─────┬─────┬───────┬───────┬─────┬───────┐
│ x   │ y   │ x & y │ x | y │ ~x  │ x ^ y │
│ --- │ --- │ ---   │ ---   │ --- │ ---   │
│ u8  │ u8  │ u8    │ u8    │ u8  │ u8    │
╞═════╪═════╪═══════╪═══════╪═════╪═══════╡
│ 1   │ 1   │ 1     │ 1     │ 254 │ 0     │
│ 1   │ 0   │ 0     │ 1     │ 254 │ 1     │
│ 0   │ 1   │ 0     │ 1     │ 255 │ 1     │
│ 0   │ 0   │ 0     │ 0     │ 255 │ 0     │
│ 7   │ 2   │ 2     │ 7     │ 248 │ 5     │
│ 10  │ 34  │ 2     │ 42    │ 245 │ 40    │
└─────┴─────┴───────┴───────┴─────┴───────┘
```

我们使用 8 位无符号整数（`pl.UInt8`），以便于在比特级别上推理这些运算。你可以将位运算符应用于任何整数类型。

让我们看看这些整数的二进制字符串表示，以理解每个运算符的工作原理：

```python
bits.select(pl.all().map_elements("{0:08b}".format))
```

```
MapWithoutReturnDtypeWarning: Calling `map_elements` without specifying `return_
dtype` can lead to unpredictable results. Specify `return_dtype` to silence this
 warning.
shape: (6, 6)
┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ x        │ y        │ x & y    │ x | y    │ ~x       │ x ^ y    │
│ ---      │ ---      │ ---      │ ---      │ ---      │ ---      │
│ str      │ str      │ str      │ str      │ str      │ str      │
╞══════════╪══════════╪══════════╪══════════╪══════════╪══════════╡
│ 00000001 │ 00000001 │ 00000001 │ 00000001 │ 11111110 │ 00000000 │
│ 00000001 │ 00000000 │ 00000000 │ 00000001 │ 11111110 │ 00000001 │
│ 00000000 │ 00000001 │ 00000000 │ 00000001 │ 11111111 │ 00000001 │
│ 00000000 │ 00000000 │ 00000000 │ 00000000 │ 11111111 │ 00000000 │
│ 00000111 │ 00000010 │ 00000010 │ 00000111 │ 11111000 │ 00000101 │
│ 00001010 │ 00100010 │ 00000010 │ 00101010 │ 11110101 │ 00101000 │
└──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

### 一和零

当你使用一和零来表示布尔值时，这些运算符的结果与处理布尔值时相同，但 NOT 运算符除外。`True` 的反码是 `False`，而 `1` 的反码是 `254`（而不是 `0`），因为最左边的 7 个比特位之和为 254（128 + 64 + 32 + 16 + 8 + 4 + 2 = 254）。我们建议在表达式或列只能取两个值时使用布尔值。

### 使用函数

表 7-5 列出了所有将现有表达式组合成单个表达式的模块级函数。

**表 7-5. 用于组合表达式的模块级函数**

| 函数 | 描述 |
| --- | --- |
| `pl.all_horizontal(…)` | 沿列方向水平计算按位与。 |
| `pl.any_horizontal(…)` | 沿列方向水平计算按位或。 |
| `pl.arctan2(…)` | 计算双参数反正切（弧度）。 |
| `pl.arctan2d(…)` | 计算双参数反正切（度）。 |
| `pl.arg_sort_by(…)` | 返回将对列进行排序的行索引。 |
| `pl.arg_where(…)` | 返回条件求值为 True 的索引。 |
| `pl.coalesce(…)` | 从左到右折叠列，保留第一个非空值。 |
| `pl.concat_list(…)` | 沿列方向水平连接列，形成单个列表列。 |
| `pl.concat_str(…)` | 沿列方向水平连接列，形成单个字符串列。 |
| `pl.corr(…)` | 计算两列之间的皮尔逊或斯皮尔曼等级相关系数。 |
| `pl.cov(…)` | 计算两列/表达式之间的协方差。 |
| `pl.cum_fold(…)` | 使用左折叠沿列方向水平累积折叠。 |
| `pl.cum_reduce(…)` | 使用左折叠沿列方向水平累积归约。 |
| `pl.cum_sum_horizontal(…)` | 沿列方向水平累积求和所有值。 |
| `pl.fold(…)` | 使用左折叠沿列方向水平/按行累积多个列。 |
| `pl.format(…)` | 将表达式格式化为字符串。 |
| `pl.map_batches(…)` | 对多个列/表达式应用自定义函数映射。 |
| `pl.max_horizontal(…)` | 沿列方向水平获取最大值。 |
| `pl.min_horizontal(…)` | 沿列方向水平获取最小值。 |
| `pl.reduce(…)` | 使用左折叠沿列方向水平/按行累积多个列。 |
| `pl.rolling_corr(…)` | 计算两列/表达式之间的滚动相关系数。 |
| `pl.rolling_cov(…)` | 计算两列/表达式之间的滚动协方差。 |
| `pl.struct(…)` | 将列收集到一个结构体列中。 |
| `pl.sum_horizontal(…)` | 沿列方向水平求和所有值。 |
| `pl.when(…)` | 启动一个 when-then-otherwise 表达式。 |

我们无法详细讨论所有函数，但这里有几个值得注意的例子。

首先是两个将多个表达式的值组合成一个结构体的函数。函数 `pl.concat_list()` 和 `pl.struct()` 分别创建一个列表和一个结构体。

```python
scientists = pl.DataFrame({
    'first_name': ['George', 'Grace', 'John', 'Kurt', 'Ada'],
    'last_name': ['Boole', 'Hopper', 'Tukey', 'Gödel', 'Lovelace'],
    'country': ['England', 'United States', 'United States',
    'Austria-Hungary', 'England']
})
scientists
```

```
shape: (5, 3)
┌────────────┬───────────┬─────────────────┐
│ first_name │ last_name │ country         │
│ ---        │ ---       │ ---             │
│ str        │ str       │ str             │
╞════════════╪═══════════╪═════════════════╡
│ George     │ Boole     │ England         │
```



#### 水平函数

`pl.concat_list()` 和 `pl.struct()` 函数可以将多个列组合成一个列表或结构体。

```
scientists.select(
    pl.concat_list(pl.col("^*_name$")).alias("concat_list"),
    pl.struct(pl.all()).alias("struct")
)
```

```
shape: (5, 2)
┌─────────────────────┬────────────────────────────────────┐
│ concat_list         │ struct                             │
│ ---                 │ ---                                │
│ list[str]           │ struct[3]                          │
╞═════════════════════╪════════════════════════════════════╡
│ ["George", "Boole"] │ {"George","Boole","England"}       │
│ ["Grace", "Hopper"] │ {"Grace","Hopper","United States"} │
│ ["John", "Tukey"]   │ {"John","Tukey","United States"}   │
│ ["Kurt", "Gödel"]   │ {"Kurt","Gödel","Austria-Hungary"} │
│ ["Ada", "Lovelace"] │ {"Ada","Lovelace","England"}       │
└─────────────────────┴────────────────────────────────────┘
```

其次，`pl.concat_str()` 和 `pl.format()` 函数基于多个表达式创建一个字符串。后者在字符串组合方式上提供了更大的灵活性。以下是一个示例：

```
scientists.select(
    pl.concat_str(pl.all(), separator=" ").alias("concat_str"),
    pl.format("{}, {} from {}",
    "last_name", "first_name", "country").alias("format")
    )
```

```
shape: (5, 2)
┌────────────────────────────┬──────────────────────────────────┐
│ concat_str                 │ format                           │
│ ---                        │ ---                              │
│ str                        │ str                              │
╞════════════════════════════╪══════════════════════════════════╡
│ George Boole England       │ Boole, George from England       │
│ Grace Hopper United States │ Hopper, Grace from United States │
│ John Tukey United States   │ Tukey, John from United States   │
│ Kurt Gödel Austria-Hungary │ Gödel, Kurt from Austria-Hungary │
│ Ada Lovelace England       │ Lovelace, Ada from England       │
└────────────────────────────┴──────────────────────────────────┘
```

`pl.all_horizontal()` 和 `pl.any_horizontal()` 函数类似于在多个列上使用 AND (`&`) 和 OR (`|`) 运算符。当您有许多列需要组合，而不想将它们全部写出来时，这尤其有用。例如：

```
prefs = pl.DataFrame({
    "id": [1, 7, 42, 101, 999],
    "has_pet": [True, False, True, False, True],
    "likes_travel": [False, False, False, False, True],
    "likes_movies": [True, False, True, False, True],
    "likes_books": [False, False, True, True, True]
}).with_columns(
    pl.all_horizontal(pl.exclude("id")).alias("all"),
    pl.any_horizontal(pl.exclude("id")).alias("any"),
)
prefs
```

```
shape: (5, 7)
┌─────┬─────────┬──────────────┬──────────────┬─────────────┬───────┬───────┐
│ id  │ has_pet │ likes_travel │ likes_movies │ likes_books │ all   │ any   │
│ --- │ ---     │ ---          │ ---          │ ---         │ ---   │ ---   │
│ i64 │ bool    │ bool         │ bool         │ bool        │ bool  │ bool  │
╞═════╪═════════╪══════════════╪══════════════╪═════════════╪═══════╪═══════╡
│ 1   │ true    │ false        │ true         │ false       │ false │ true  │
│ 7   │ false   │ false        │ false        │ false       │ false │ false │
│ 42  │ true    │ false        │ true         │ true        │ false │ true  │
│ 101 │ false   │ false        │ false        │ true        │ false │ true  │
│ 999 │ true    │ true         │ true         │ true        │ true  │ true  │
└─────┴─────────┴──────────────┴──────────────┴─────────────┴───────┴───────┘
```

相关的函数 `pl.sum_horizontal()`、`pl.max_horizontal()` 和 `pl.min_horizontal()` 分别计算跨列的总和、最大值和最小值。它们适用于布尔列和数值列：

```
prefs.select(
    pl.sum_horizontal(pl.all()).alias("sum"),
    pl.max_horizontal(pl.all()).alias("max"),
    pl.min_horizontal(pl.all()).alias("min"),
)
```

```
shape: (5, 3)
┌──────┬─────┬─────┐
│ sum  │ max │ min │
│ ---  │ --- │ --- │
│ i64  │ i64 │ i64 │
╞══════╪═════╪═════╡
│ 4    │ 1   │ 0   │
│ 7    │ 7   │ 0   │
│ 46   │ 42  │ 0   │
│ 103  │ 101 │ 0   │
│ 1005 │ 999 │ 1   │
└──────┴─────┴─────┘
```

`pl.when()` 函数创建一个条件表达式。可以将其视为一个向量化的 `if` 语句。（我们将在第 8 章中介绍这一点。）以下是一个示例：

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

```
shape: (5, 2)
┌─────┬──────────────────┐
│ id  │ likes_what       │
│ --- │ ---              │
│ i64 │ str              │
╞═════╪══════════════════╡
│ 1   │ Likes something  │
│ 7   │ Likes nothing    │
│ 42  │ Likes something  │
│ 101 │ Likes something  │
│ 999 │ Likes everything │
└─────┴──────────────────┘
```



关于其他函数，请参阅在线文档。

### 结论

至此，第三部分《表达式》的第三章也是最后一章就结束了。你现在可以开始、继续并组合表达式了。

^(1) 因为取反（`~`）操作作用于单个表达式，所以它不属于组合表达式，但我们仍然在此讨论它。这在逻辑上是合理的。

^(2) NAND 代表 NOT AND（与非）。NOR 代表 NOT OR（或非）。

^(3) 位运算可能有点小众，但毕竟这是《权威指南》。

^(4) 请参阅道格拉斯·亚当斯的《银河系漫游指南》以获得全面的解释。

## 第 8 章 处理特殊数据类型

在第 2 章中，我们介绍了 Polars 支持的基本数据类型以及它们如何用于在 DataFrame 中存储信息。然而，某些数据类型值得特别关注。其中一些类型有可以执行的特殊操作，另一些则针对特定用例进行了优化。在 Polars 中，这些特殊数据类型在表达式中有自己的命名空间，这意味着你可以通过 `Expr` 命名空间访问它们的方法和属性。

Polars 中的特殊数据类型包括 `String`（字符串）、`Categorical`（分类）和 `Enum`（枚举）；时间数据类型 `Date`（日期）、`DateTime`（日期时间）、`Time`（时间）和 `Duration`（时长）；以及嵌套数据类型 `Array`（数组）、`List`（列表）和 `Struct`（结构体）。本章将深入探讨这些特殊数据类型及其操作。

### 字符串

*字符串*是一种用于表示文本的数据类型，由字符、数字或符号序列组成。字符串的挑战之一在于其长度可变。例如，整数是固定长度的：你可以通过将整数的大小加到当前内存地址来计算下一个整数的内存地址。字符串则不然。字符串的长度无法预先知道，因此无法仅从数据缓冲区预测下一个字符串的内存地址。这意味着字符串必须以不同于整数的方式存储：连续地存储在数据缓冲区中。*连续内存*是一个长内存块，其中所有值都连续存储。

视图布局存储了字符串值的几个属性：

*   字节 0 到 3 存储字符串的长度。

*   字节 4 到 7 存储字符串前 4 个字节的副本。这允许进行“快速路径”或优化，因为这 4 个字节通常包含进行快速比较所需的信息。

*   字节 8 到 11 存储字符串所在数据缓冲区的索引。

*   字节 12 到 15 存储*偏移量*：字符串在该数据缓冲区中的起始位置。

有了所有这些信息，你无需在内存中搜索即可从数据缓冲区检索字符串！

Polars 对于长度小于 12 字节的字符串还有另一种优化。在这种情况下，字符串直接存储在视图布局本身中，而不是存储在数据缓冲区中。这称为*内联*。当字符串长度最多为 12 字节时，它可以存储在长度字段之后的 12 个字节中。这避免了 Polars 分配内存和在数据缓冲区中搜索的开销，这两者都是代价高昂的操作。

图 8-1 说明了这种存储方式的工作原理。Aerosmith 符合内联条件，因此不在数据缓冲区中。“Toots and the Maytals”存储在数据缓冲区中，起始于“The Velvet UnderGround”之后的第 22 个位置（第一个位置为 0）。

![字符串视图布局](img/string-view-layout.png)

#### 图 8-1. 短字符串和长字符串在内存中的存储方式

#### 方法

现在你已经了解了字符串在物理内存中的存储方式，让我们来看看它们有哪些可用操作。

##### 转换

表 8-1 中的方法允许你在字符串与不同数据类型或格式之间进行转换。

表 8-1. String 数据类型的转换方法

| 函数或方法 | 描述 |
| --- | --- |
| `pl.Expr.str.decode(…)` | 使用提供的编码解码值。 |
| `pl.Expr.str.encode(…)` | 使用提供的编码对值进行编码。 |
| `pl.Expr.str.json_decode(…)` | 将字符串值解析为 JSON。 |
| `pl.Expr.str.json_extract(…)` | 将字符串值解析为 JSON。 |
| `pl.Expr.str.json_path_match(…)` | 使用提供的 JSONPath 表达式提取 JSON 字符串的第一个匹配项。 |
| `pl.Expr.str.strptime(…)` | 将 `String` 列转换为 `Date`/`Datetime`/`Time` 列。 |
| `pl.Expr.str.to_date(…)` | 将 `String` 列转换为 `Date` 列。 |
| `pl.Expr.str.to_datetime(…)` | 将 `String` 列转换为 `Datetime` 列。 |
| `pl.Expr.str.to_decimal(…)` | 将 `String` 列转换为 `Decimal` 列。 |
| `pl.Expr.str.to_integer(…)` | 将 `String` 列转换为带有基数 radix^(a) 的 `Int64` 列。 |
| `pl.Expr.str.to_time(…)` | 将 `String` 列转换为 `Time` 列。 |
| `pl.Expr.str.parse_int(…)` | 从字符串中解析带有基数的整数。 |
| ^(a) *基数*指的是数字系统的基数，指定了它使用多少个数字。在将字符串转换为整数的上下文中，基数决定了如何解释字符串中的符号。不知道基数，转换可能会产生歧义。例如，“101”根据它是十进制（101）、二进制（5）还是十六进制（272）可能代表不同的值。默认基数是十进制（10）。 |

##### 描述性和查询方法

表 8-2 中的方法可以返回列中字符串值的属性，或者允许你查询特定模式。

表 8-2. String 数据类型的描述性方法

| 函数或方法 | 描述 |
| --- | --- |
| `pl.Expr.str.contains(…)` | 检查 `Series` 中的字符串是否包含与正则表达式匹配的子串。 |
| `pl.Expr.str.find(…)` | 返回 `Series` 字符串中与模式匹配的第一个子串的索引。 |
| `pl.Expr.str.len_bytes()` | 返回每个字符串的长度（以字节为单位）。 |
| `pl.Expr.str.len_chars()` | 返回每个字符串的长度（以字符数为单位）。 |
| `pl.Expr.str.lengths()` | 返回每个字符串中的字节数。 |
| `pl.Expr.str.n_chars()` | 返回每个字符串的长度（以字符数为单位）。 |
| `pl.Expr.str.starts_with(…)` | 检查字符串值是否以某个子串开头。 |

##### 操作

表 8-3 中的方法允许你操作列中的字符串值。

表 8-3. String 数据类型的操作方法

| 函数或方法 | 描述 |
| --- | --- |
| `pl.Expr.str.concat(…)` | 将列中的字符串值垂直连接成单个字符串值。 |
| `pl.Expr.str.contains_any(…)` | 使用 `aho-corasick` 算法查找匹配项。 |
| `pl.Expr.str.count_match(…)` | 计算所有连续的非重叠正则表达式匹配。 |
| `pl.Expr.str.count_matches(…)` | 计算所有连续的非重叠正则表达式匹配。 |
| `pl.Expr.str.ends_with(…)` | 检查字符串值是否以某个子串结尾。 |
| `pl.Expr.str.explode()` | 返回一个列，其中每个字符串字符占单独一行。 |
| `pl.Expr.str.extract(…)` | 从提供的模式中提取目标捕获组。 |
| `pl.Expr.str.extract_all(…)` | 提取给定正则表达式模式的所有匹配项。 |
| `pl.Expr.str.extract_groups(…)` | 提取给定正则表达式模式的所有捕获组。 |
| `pl.Expr.str.ljust(…)` | 返回在长度为 `length` 的字符串中左对齐的字符串。 |
| `pl.Expr.str.lstrip(…)` | 移除前导字符。 |
| `pl.Expr.str.pad_end(…)` | 在字符串末尾填充，直到达到给定的 `length`。 |
| `pl.Expr.str.pad_start(…)` | 在字符串开头填充，直到达到给定的 `length`。 |
| `pl.Expr.str.replace(…)` | 将第一个匹配的正则表达式/字面子串替换为新的字符串值。 |
| `pl.Expr.str.replace_all(…)` | 将所有匹配的正则表达式/字面子串替换为新的字符串值。 |
| `pl.Expr.str.replace_many(…)` | 使用 `aho-corasick` 算法替换多个匹配项。 |
| `pl.Expr.str.reverse()` | 返回反转顺序的字符串值。 |
| `pl.Expr.str.rjust(…)` | 返回在长度为 length 的字符串中右对齐的字符串。 |
| `pl.Expr.str.rstrip(…)` | 移除尾随字符。 |
| `pl.Expr.str.slice(…)` | 创建字符串系列字符串值的子切片。 |
| `pl.Expr.str.split(…)` | 按子串分割字符串。 |
| `pl.Expr.str.split_exact(…)` | 使用 n 次分割按子串分割字符串。 |
| `pl.Expr.str.splitn(…)` | 按子串分割字符串，限制最多返回 n 个项目。 |
| `pl.Expr.str.strip_chars(…)` | 移除前导和尾随字符。 |
| `pl.Expr.str.strip_chars_start(…)` | 移除前导字符。 |
| `pl.Expr.str.strip_chars_end(…)` | 移除尾随字符。 |
| `pl.Expr.str.strip_prefix(…)` | 移除前缀。 |
| `pl.Expr.str.strip_suffix(…)` | 移除后缀。 |
| `pl.Expr.str.to_lowercase()` | 将字符串修改为其小写等效形式。 |
| `pl.Expr.str.to_titlecase()` | 将字符串修改为其首字母大写等效形式。 |
| `pl.Expr.str.to_uppercase()` | 将字符串修改为其大写等效形式。 |
| `pl.Expr.str.zfill(…)` | 在字符串开头填充零，直到达到给定长度。 |

#### 示例

让我们深入一些示例。首先，你将创建一个包含一些示例数据的 DataFrame：

```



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

┌────────────────────────────┐

│ raw_text                   │

│ ---                        │

│ str                        │

╞════════════════════════════╡

│   Data Science is amazing  │

│ Data_analysis > Data entry │

│  Python&Polars; Fast       │

└────────────────────────────┘

```

这个示例 DataFrame 展示了 Polars 中一些可用的字符串操作。首先，清理字符串：

```

df = df.with_columns(

    pl.col("raw_text")

    .str.strip_chars()  

    .str.to_lowercase()  

    .str.replace_all("_", " ")  

    .alias("processed_text")  

)

print(df)

```

```

shape: (3, 2)

┌────────────────────────────┬────────────────────────────┐

│ raw_text                   │ processed_text             │

│ ---                        │ ---                        │

│ str                        │ str                        │

╞════════════════════════════╪════════════════════════════╡

│   Data Science is amazing  │ data science is amazing    │

│ Data_analysis > Data entry │ data analysis > data entry │

│  Python&Polars; Fast       │ python&polars; fast        │

└────────────────────────────┴────────────────────────────┘

```

![1](img/#ch08.html_co_working_with_special_data_types_CO1-1)

`strip_chars()` 方法会移除字符串开头和结尾的字符。由于你没有指定要移除哪些字符，它默认会移除空白字符。

![2](img/#ch08.html_co_working_with_special_data_types_CO1-2)

将所有内容转换为小写可以使数据处理更容易，因为这样就不区分大小写了。

![3](img/#ch08.html_co_working_with_special_data_types_CO1-3)

在处理文件名或 URL 时，你可能希望将所有下划线替换为空格。

![4](img/#ch08.html_co_working_with_special_data_types_CO1-4)

创建一个包含处理后文本的新列，并为其命名。

现在你有了干净的数据可以处理，让我们开始操作和选择它。

一个常见的操作是切片和分割字符串：

```

print(

    df.with_columns(

        pl.col("processed_text")

        .str.slice(0, 5)  

        .alias("first_5_chars"),

        pl.col("processed_text")

        .str.split(" ")  

        .list.get(0)  

        .alias("first_word"),

        pl.col("processed_text")

        .str.split(" ")

        .list.get(1)  

        .alias("second_word"),

    )

)

```

```

shape: (3, 5)

┌────────────────┬───────────────┬───────────────┬───────────────┬─────────────┐

│ raw_text       │ processed_tex │ first_5_chars │ first_word    │ second_word │

│ ---            │ t             │ ---           │ ---           │ ---         │

│ str            │ ---           │ str           │ str           │ str         │

│                │ str           │               │               │             │

╞════════════════╪═══════════════╪═══════════════╪═══════════════╪═════════════╡

│ Data Science   │ data science  │ data          │ data          │ science     │

│ is am…         │ is amaz…      │               │               │             │

│ Data_analysis  │ data analysis │ data          │ data          │ analysis    │

│ > Data…        │ > data…       │               │               │             │

│ Python&Polars; │ python&polars │ pytho         │ python&polars │ fast        │

│ Fast           │ ; fast        │               │ ;             │             │

└────────────────┴───────────────┴───────────────┴───────────────┴─────────────┘

```

![1](img/#ch08.html_co_working_with_special_data_types_CO2-1)

从 `processed_text` 列的字符串值中，你切片了前 5 个字符，并将它们保存在 `first_5_chars` 列中。

![2](img/#ch08.html_co_working_with_special_data_types_CO2-2)

你按空格分割了 `processed_text` 列中的字符串值。这会创建一个字符串列表，其长度等于字符串中的空格数加 1。

![3](img/#ch08.html_co_working_with_special_data_types_CO2-3)

你从该字符串列表中获取第一个元素，它将是第一个单词。

![4](img/#ch08.html_co_working_with_special_data_types_CO2-4)

你从该字符串列表中获取第二个元素。

你也可以查询字符串以获取一些信息，如下所示：

```

print(

    df.with_columns(

        pl.col("processed_text")

        .str.len_chars()  

        .alias("amount_of_chars"),

        pl.col("processed_text")

        .str.len_bytes()  

        .alias("amount_of_bytes"),

        pl.col("processed_text")

        .str.count_matches("a")  

        .alias("count_a"),

    )

)

```

```

shape: (3, 5)

┌─────────────────┬────────────────┬────────────────┬────────────────┬─────────┐

│ raw_text        │ processed_text │ amount_of_char │ amount_of_byte │ count_a │

│ ---             │ ---            │ s              │ s              │ ---     │

│ str             │ str            │ ---            │ ---            │ u32     │

│                 │                │ u32            │ u32            │         │

╞═════════════════╪════════════════╪════════════════╪════════════════╪═════════╡

│ Data Science is │ data science   │ 23             │ 23             │ 4       │

│ amazing         │ is amazing     │                │                │         │

│ Data_analysis > │ data analysis  │ 26             │ 26             │ 6       │

│ Data entry      │ > data entry   │                │                │         │

│ Python&Polars;  │ python&polars; │ 19             │ 19             │ 2       │

│ Fast            │ fast           │                │                │         │

└─────────────────┴────────────────┴────────────────┴────────────────┴─────────┘

```

![1](img/#ch08.html_co_working_with_special_data_types_CO3-1)

计算字符串中的字符数量。

![2](img/#ch08.html_co_working_with_special_data_types_CO3-2)

计算字符串在内存中占用的字节数。

![3](img/#ch08.html_co_working_with_special_data_types_CO3-3)

统计字母“a”在字符串中出现的次数。

##### 提示

了解 `len_bytes()` 比 `len_chars()` 性能更好是很有用的。`len_bytes()` 的时间复杂度是 *O(1)*，而 `len_chars()` 的时间复杂度是 *O(n)*。

这里，O(1) 和 O(n) 是计算机科学中用于描述算法最坏情况时间复杂度的表示法。O(1) 意味着执行算法所需的时间是恒定的，与输入大小无关。O(n) 意味着执行算法所需的时间与输入大小成线性比例。方法的时间复杂度不同，因为字节数可以从视图布局中检索，而字符数必须通过遍历数据缓冲区中的字符串来计算。

在上面的示例中，`len_chars()` 和 `len_bytes()` 的结果是相同的，因为你处理的是 ASCII 文本。当处理非 ASCII 文本时，字节长度将与字符长度不同，因此你可能需要改用 `len_chars()`。

Polars 也支持正则表达式操作。*正则表达式*（regex）是“regular expression”的缩写，是一种定义搜索模式的字符序列。主要用于字符串搜索和操作，正则表达式允许你根据特定模式识别、匹配甚至修改文本，从而高效地处理复杂的文本任务。下面的示例代码只是查找字符串中的所有标签。

```

df = pl.DataFrame({

    "post": ["Loving #python and #polars!", "A boomer post without a hashtag"]

})

hashtag_regex = r"#(\w+)"  

df.with_columns(




`pl.col("post").str.extract_all(hashtag_regex).alias("hashtags")`

```
shape: (2, 2)
┌─────────────────────────────────┬────────────────────────┐
│ post                            │ hashtags               │
│ ---                             │ ---                    │
│ str                             │ list[str]              │
╞═════════════════════════════════╪════════════════════════╡
│ Loving #python and #polars!     │ ["#python", "#polars"] │
│ A boomer post without a hashtag │ []                     │
└─────────────────────────────────┴────────────────────────┘
```

![1](img/#ch08.html_co_working_with_special_data_types_CO4-1)

你定义了一个正则表达式模式，用于匹配一个井号后跟一个单词。这里的 `\w` 匹配任何单词字符。*单词字符*指的是 a-z、A-Z、0-9 以及下划线（_）。`+` 表示前面的字符可以出现一次或多次，从而捕获整个单词而不仅仅是第一个字符。

![2](img/#ch08.html_co_working_with_special_data_types_CO4-2)

你从 `post` 列中提取所有匹配该正则表达式模式的内容，并将它们保存在 `hashtags` 列中。

### 分类数据类型

`Categorical` 数据类型能高效地编码字符串值列。使用 `String` 数据类型时，即使值相同，所有值也会在物理内存中单独存储。而 `Categorical` 类型使用字符串缓存。

*字符串缓存*是一个后台字典，它存储该列中所有唯一字符串值及其对应的 `UInt32` 表示。它不存储列中所有值的字符串，而是使用更小的 `int` 表示以实现高效存储。这个 `int` 被称为*物理表示*，而字符串则被称为*词法表示*。

如果一列数据包含大量字符串值但唯一字符串值很少，这可以实现更高效的存储和更快的操作（因为字符串比较开销很大）。分类数据存储分为两部分：一个字典和索引。

让我们来探索 `Categorical` 数据类型及其方法。首先，你将创建一个包含 `Categorical` 列的 DataFrame。此外，你还将创建一个包含其物理表示的列。

```python
df1 = pl.DataFrame(
    {"categorical_column": ["value1", "value2", "value3"]},
    schema={"categorical_column": pl.Categorical},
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
┌────────────────────┬───────────────────────┐
│ categorical_column │ categorical_column_p… │
│ ---                │ ---                   │
│ cat                │ u32                   │
╞════════════════════╪═══════════════════════╡
│ value1             │ 0                     │
│ value2             │ 1                     │
│ value3             │ 2                     │
└────────────────────┴───────────────────────┘
```

#### 方法

`Categorical` 数据类型有以下两个方法：

表 8-4\. 分类数据类型的方法

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.cat.get_categories()` | 获取此数据类型中存储的类别。 |
| `Expr.cat.set_ordering(…)` | 确定此分类系列应如何排序。 |

#### 示例

列中字符串的顺序决定了 `Categorical` 和字典的外观。即使另一个 DataFrame 的列包含相同的唯一字符串，如果顺序不同，`Categorical` 也会不同。这是因为字典的顺序，从而其物理表示（`int`）也不同：

```python
df2 = pl.DataFrame(
    {"categorical_column": ["value4", "value3", "value2"]},
    schema={"categorical_column": pl.Categorical},
)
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
┌────────────────────┬───────────────────────┐
│ categorical_column │ categorical_column_p… │
│ ---                │ ---                   │
│ cat                │ u32                   │
╞════════════════════╪═══════════════════════╡
│ value4             │ 0                     │
│ value3             │ 1                     │
│ value2             │ 2                     │
└────────────────────┴───────────────────────┘
```

因此，尝试合并两个不同的分类数据会导致 `CategoricalRemappingWarning`：

```python
df1.join(df2, on="categorical_column")
```

```
CategoricalRemappingWarning: Local categoricals have different encodings, expens
ive re-encoding is done to perform this merge operation. Consider using a String
Cache or an Enum type if the categories are known in advance
shape: (2, 1)
┌────────────────────┐
│ categorical_column │
│ ---                │
│ cat                │
╞════════════════════╡
│ value3             │
│ value2             │
└────────────────────┘
```

要合并两个分类数据，你需要通过在相同的字符串缓存下创建它们来使它们的字符串缓存匹配。你可以使用全局字符串缓存来实现这一点。*全局字符串缓存*是一个在所有分类数据之间共享的字符串缓存。这样，所有分类数据都使用同一个字符串缓存，从而防止任何不匹配。全局字符串缓存默认是关闭的，因为对所有分类数据使用相同的字符串缓存会带来性能损失。如果字符串缓存是一个全局对象，那么在访问时需要加锁，导致线程相互等待，从而增加加载时间。

下面的示例展示了如何使用 `StringCache` 上下文管理器在相同的字符串缓存下创建分类数据：

```python
with pl.StringCache():
    df1 = pl.DataFrame(
        {
            "categorical_column": ["value3", "value2", "value1"],
            "other": ["a", "b", "c"],
        },
        schema={"categorical_column": pl.Categorical, "other": pl.String},
    )
    df2 = pl.DataFrame(
        {
            "categorical_column": ["value2", "value3", "value4"],
            "other": ["d", "e", "f"],
        },
        schema={"categorical_column": pl.Categorical, "other": pl.String},
    )
### 即使在全局字符串缓存的作用域之外，你现在也可以连接
### 包含分类列的两个数据框
df1.join(df2, on="categorical_column")
```

```
shape: (2, 3)
┌────────────────────┬───────┬─────────────┐
│ categorical_column │ other │ other_right │
│ ---                │ ---   │ ---         │
│ cat                │ str   │ str         │
╞════════════════════╪═══════╪═════════════╡
│ value2             │ b     │ d           │
│ value3             │ a     │ e           │
└────────────────────┴───────┴─────────────┘
```

你也可以使用以下方式启用全局字符串缓存：

```python
pl.enable_string_cache()
```

但请注意，这意味着全局字符串缓存将*始终*被使用，与使用上下文管理器相比，这可能是一个次优的解决方案。

要检索 `Categorical` 列包含的唯一类别，请进入 Categorical 命名空间，并调用 `.get_categories()`。

```python
df2.select(pl.col("categorical_column").cat.get_categories())
```

```
shape: (3, 1)
┌────────────────────┐
│ categorical_column │
│ ---                │
│ str                │
╞════════════════════╡
│ value2             │
│ value3             │
│ value4             │
└────────────────────┘
```




### Categorical 排序与 Enum 数据类型

#### Categorical 排序

`Categorical` 列在 `sort()` 中的排序方式是最后一个相关属性。有两种选项：

*   **Physical（默认）**：使用物理（`int`）表示进行排序。
*   **Lexical**：使用字符串值进行排序。

你可以在创建 `Categorical` 数据类型时设置这些选项。也可以通过将 `Categorical` 转换为另一种变体来切换排序方式。

首先，准备一个数据框：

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

```
shape: (3, 2)
┌─────────────────────┬──────────────────────┐
│ categorical_lexical │ categorical_physical │
│ ---                 │ ---                  │
│ cat                 │ u32                  │
╞═════════════════════╪══════════════════════╡
│ value2              │ 1                    │
│ value3              │ 0                    │
│ value4              │ 3                    │
└─────────────────────┴──────────────────────┘
```

下面，`Categorical` 列基于物理表示进行排序，这可以从 `categorical_physical` 列中看出：

```python
print(
    sorting_comparison_df
    .with_columns(
        pl.col("categorical_lexical")
        .cast(pl.Categorical("physical"))  # 默认选项
    )
    .sort(by="categorical_lexical")
)
```

```
shape: (3, 2)
┌─────────────────────┬──────────────────────┐
│ categorical_lexical │ categorical_physical │
│ ---                 │ ---                  │
│ cat                 │ u32                  │
╞═════════════════════╪══════════════════════╡
│ value3              │ 0                    │
│ value2              │ 1                    │
│ value4              │ 3                    │
└─────────────────────┴──────────────────────┘
```

这里是基于词法表示进行排序，这可以从 `categorical_column` 列中看出：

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

```
shape: (3, 2)
┌─────────────────────┬──────────────────────┐
│ categorical_lexical │ categorical_physical │
│ ---                 │ ---                  │
│ cat                 │ u32                  │
╞═════════════════════╪══════════════════════╡
│ value2              │ 1                    │
│ value3              │ 0                    │
│ value4              │ 3                    │
└─────────────────────┴──────────────────────┘
```

#### Enum

如果你提前知道一列的类别，可以使用 `Enum` 数据类型。此数据类型目前在底层使用 `Categorical` 数据类型，但未来可能会有自己的实现。

```python
enum_dtype = pl.Enum(["Polar", "Panda", "Brown"])
enum_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"], dtype=enum_dtype
)
cat_series = pl.Series(
    ["Polar", "Panda", "Brown", "Brown", "Polar"], dtype=pl.Categorical
)
```



枚举（Enums）是 Polars 中的一种新数据类型，在撰写本文时，它还没有自己的命名空间。

### 时间数据

*时间*数据类型是用于处理基于时间信息的专用格式，例如时间点和时间间隔。这些类型允许进行比较、算术运算以及其他特定于时间的操作。

Polars 使用多种数据类型来存储时间数据，如 表 8-5 所示。

表 8-5\. 时间数据类型

| 数据类型 | 描述 | 示例 | 存储 |
| --- | --- | --- | --- |
| `Date` | 表示不包含一天中时间的日历日期。 | 生日 | `int32`，表示自 UNIX 纪元（1970-01-01）以来的天数。 |
| `Datetime` | 表示日历日期以及该日期的一天中的时间。 | 日志中的时间戳 | `int64`，自 Unix 纪元以来，可以具有不同的单位，如纳秒（ns）、微秒（us）、毫秒（ms）。 |
| `Duration` | 表示时间间隔，即两个时间点之间的差值。它类似于 Python 中的 `timedelta`。 | 两个事件之间经过的时间 | `int64`，在减去 Date/Datetime 时创建。 |
| `Time` | 仅关注一天中的时间。 | 每日任务的调度。 | `int64`，表示自午夜以来的纳秒数。 |

#### 方法

`Temporal` 数据命名空间提供了多种用于转换、描述和操作数据的方法。

##### 转换

以下方法允许你将时间数据与其他数据类型或格式进行相互转换。

表 8-6\. 与其他数据类型相互转换的方法。

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.dt.cast_time_unit(…)` | 将底层数据转换为另一个时间单位。 |
| `Expr.dt.strftime(…)` | 使用给定的格式将 `Date`/`Time`/`Datetime` 列转换为 `String` 列。 |
| `Expr.dt.to_string(…)` | 使用给定的格式将 `Date`/`Time`/`Datetime` 列转换为 `String` 列。 |

##### 描述性

以下方法可以返回时间数据的属性。

表 8-7\. 描述时间数据的方法。

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.dt.base_utc_offset()` | 相对于 UTC 的基本偏移量。 |
| `Expr.dt.date()` | 从日期（时间）中提取日期。 |
| `Expr.dt.datetime()` | 返回 `Datetime`。 |
| `Expr.dt.day()` | 从底层的 `Date` 表示中提取日。 |
| `Expr.dt.days()` | 从 `Duration` 类型中提取总天数。 |
| `Expr.dt.dst_offset()` | 当前生效的额外偏移量（通常由于夏令时）。 |
| `Expr.dt.epoch(…)` | 获取自 Unix 纪元以来经过的时间，以给定的时间单位表示。 |
| `Expr.dt.hour()` | 从底层的 `DateTime` 表示中提取小时。 |
| `Expr.dt.hours()` | 从 `Duration` 类型中提取总小时数。 |
| `Expr.dt.is_leap_year()` | 确定底层日期的年份是否为闰年。 |
| `Expr.dt.iso_year()` | 从底层的 `Date` 表示中提取 ISO 年份。 |
| `Expr.dt.microsecond()` | 从底层的 `DateTime` 表示中提取微秒。 |
| `Expr.dt.microseconds()` | 从 `Duration` 类型中提取总微秒数。 |
| `Expr.dt.millisecond()` | 从底层的 `DateTime` 表示中提取毫秒。 |
| `Expr.dt.milliseconds()` | 从 `Duration` 类型中提取总毫秒数。 |
| `Expr.dt.minute()` | 从底层的 `DateTime` 表示中提取分钟。 |
| `Expr.dt.minutes()` | 从 `Duration` 类型中提取总分钟数。 |
| `Expr.dt.month()` | 从底层的 `Date` 表示中提取月份。 |
| `Expr.dt.nanosecond()` | 从底层的 `DateTime` 表示中提取纳秒。 |
| `Expr.dt.nanoseconds()` | 从 `Duration` 类型中提取总纳秒数。 |
| `Expr.dt.ordinal_day()` | 从底层的 `Date` 表示中提取一年中的第几天。 |
| `Expr.dt.quarter()` | 从底层的 `Date` 表示中提取季度。 |
| `Expr.dt.second(…)` | 从底层的 `DateTime` 表示中提取秒。 |
| `Expr.dt.seconds()` | 从 `Duration` 类型中提取总秒数。 |
| `Expr.dt.time()` | 提取时间。 |
| `Expr.dt.timestamp(…)` | 返回以给定时间单位表示的时间戳。 |
| `Expr.dt.total_days()` | 从 `Duration` 类型中提取总天数。 |
| `Expr.dt.total_hours()` | 从 `Duration` 类型中提取总小时数。 |
| `Expr.dt.total_microseconds()` | 从 `Duration` 类型中提取总微秒数。 |
| `Expr.dt.total_milliseconds()` | 从 `Duration` 类型中提取总毫秒数。 |
| `Expr.dt.total_minutes()` | 从 `Duration` 类型中提取总分钟数。 |
| `Expr.dt.total_nanoseconds()` | 从 `Duration` 类型中提取总纳秒数。 |
| `Expr.dt.total_seconds()` | 从 `Duration` 类型中提取总秒数。 |
| `Expr.dt.year()` | 从底层的 `Date` 表示中提取年份。 |

##### 操作

以下方法允许你操作时间数据。

表 8-8\. 操作时间数据的方法。

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.dt.replace_time_zone(…)` | 替换 `Datetime` 类型表达式的时区。 |
| `Expr.dt.combine(…)` | 从现有的 `Date`/`Datetime` 表达式和 `Time` 创建一个朴素的 `Datetime`。 |
| `Expr.dt.month_start()` | 向后滚动到当月的第一天。 |
| `Expr.dt.month_end()` | 向前滚动到当月的最后一天。 |
| `Expr.dt.offset_by(…)` | 使用相对时间偏移量偏移此日期。 |
| `Expr.dt.round(…)` | 将 `Date`/`DateTime` 范围划分为多个桶。 |
| `Expr.dt.truncate(…)` | 将 `Date`/`DateTime` 范围划分为多个桶。 |
| `Expr.dt.week()` | 从底层的 `Date` 表示中提取周数。 |
| `Expr.dt.weekday()` | 从底层的 `Date` 表示中提取星期几。 |
| `Expr.dt.with_time_unit(…)` | 设置 `DateTime` 或 `Duration` 类型表达式的时间单位。 |
| `Expr.dt.convert_time_zone(…)` | 将 `DateTime` 类型表达式转换为给定的时区。 |

#### 示例

时间序列领域非常广阔，我们无法涵盖全部内容。但是，我们可以涵盖时间序列分析中一些更常见的操作，并说明它们在 Polars 中是如何处理的。在接下来的示例中，你将主要处理日期，但我们即将展示的方法也应该适用于其他时间数据类型。

##### 从 CSV 加载

要开始使用 Polars 中的时间数据，你首先需要加载它。你可以从 CSV 文件加载时间数据。使用 `read_csv` 方法并将 `try_parse_dates` 参数设置为 `True`：

```python
pl.read_csv("data/all_stocks.csv", try_parse_dates=True)
```

```
shape: (18_476, 8)

┌────────┬────────────┬────────────┬───┬────────────┬────────────┬──────────┐

│ symbol │ date       │ open       │ … │ close      │ adj close  │ volume   │

│ ---    │ ---        │ ---        │   │ ---        │ ---        │ ---      │

│ str    │ date       │ f64        │   │ f64        │ f64        │ i64      │

╞════════╪════════════╪════════════╪═══╪════════════╪════════════╪══════════╡

│ ASML   │ 1999-01-04 │ 11.765625  │ … │ 12.140625  │ 7.535689   │ 1801867  │

│ ASML   │ 1999-01-05 │ 11.859375  │ … │ 13.96875   │ 8.670406   │ 8241600  │

│ ASML   │ 1999-01-06 │ 14.25      │ … │ 16.875     │ 10.474315  │ 16400267 │

│ ASML   │ 1999-01-07 │ 14.742188  │ … │ 16.851563  │ 10.459769  │ 17722133 │

│ ASML   │ 1999-01-08 │ 16.078125  │ … │ 15.796875  │ 9.805122   │ 10696000 │

│ …      │ …          │ …          │ … │ …          │ …          │ …        │

│ TSM    │ 2023-06-26 │ 102.019997 │ … │ 100.110001 │ 99.125954  │ 8560000  │

│ TSM    │ 2023-06-27 │ 101.150002 │ … │ 102.080002 │ 101.076591 │ 9732000  │

│ TSM    │ 2023-06-28 │ 100.5      │ … │ 100.919998 │ 99.927986  │ 8160900  │

│ TSM    │ 2023-06-29 │ 101.339996 │ … │ 100.639999 │ 99.650742  │ 7383900  │

│ TSM    │ 2023-06-30 │ 101.400002 │ … │ 100.919998 │ 99.927986  │ 11701700 │

└────────┴────────────┴────────────┴───┴────────────┴────────────┴──────────┘
```



在此，你可以通过列头中的数据类型看到，`date` 列已被正确读取。

##### 与字符串的相互转换

或者，要从字符串解析日期，你可以执行以下操作：

```python
df = pl.DataFrame({
    "date_str": ["2023-12-31", "2024-02-29"]
})

df = df.with_columns(
    pl.col("date_str").str.strptime(pl.Date, "%Y-%m-%d").alias("date")
)

print(df)
```

```
shape: (2, 2)
┌────────────┬────────────┐
│ date_str   │ date       │
│ ---        │ ---        │
│ str        │ date       │
╞════════════╪════════════╡
│ 2023-12-31 │ 2023-12-31 │
│ 2024-02-29 │ 2024-02-29 │
└────────────┴────────────┘
```

如果你想将日期以特定格式写入字符串，可以执行以下操作：

```python
df = df.with_columns(
    pl.col("date").dt.to_string("%d-%m-%Y").alias("formatted_date")
)

print(df)
```

```
shape: (2, 3)
┌────────────┬────────────┬────────────────┐
│ date_str   │ date       │ formatted_date │
│ ---        │ ---        │ ---            │
│ str        │ date       │ str            │
╞════════════╪════════════╪════════════════╡
│ 2023-12-31 │ 2023-12-31 │ 31-12-2023     │
│ 2024-02-29 │ 2024-02-29 │ 29-02-2024     │
└────────────┴────────────┴────────────────┘
```

这里，你提供给 `to_string()` 方法的格式是 `%d-%m-%Y`，这意味着日、月、年之间用连字符分隔。格式化的选项定义在 [chrono strftime 文档](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) 中，Polars 使用的就是这个。

##### 生成范围

除了从其他来源加载数据，也可以直接在 Polars 中生成日期范围和日期时间范围：

```python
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
┌────────────┐
│ date       │
│ ---        │
│ date       │
╞════════════╡
│ 2023-12-31 │
│ 2024-01-07 │
│ 2024-01-14 │
└────────────┘
```

![1](img/#ch08.html_co_working_with_special_data_types_CO5-1)

对于 `start` 和 `end` 参数，你可以使用 Python 标准库中的 `datetime.date` 类型。

![2](img/#ch08.html_co_working_with_special_data_types_CO5-2)

`interval` 参数可以设置为一个表示间隔的字符串：例如，“1w”表示一周，“1d”表示一天，“1h”表示一小时，依此类推。

![3](img/#ch08.html_co_working_with_special_data_types_CO5-3)

将 `eager` 参数设置为 `True` 以将范围作为 Series 对象返回，或设置为 `False` 以返回一个 Expression。由于我们这里是在 DataFrame 构造函数中使用，不能使用 Expression，因为这会导致 `TypeError: passing Expr objects to the DataFrame constructor is not supported`。

##### 时区

处理时间数据最令人头疼的事情之一就是时区。夏令时尤其麻烦。因此，在时间序列分析中经常使用协调世界时（UTC），因为它是一个通用的固定时区。从那里，你可以转换到任何你想要的时区。

在下一个示例中，我们有一个 UTC 格式的数据集，我们想将其转换为阿姆斯特丹的时区：中欧时间（CEST）。

```python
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
┌──────────────────────────┬─────────────────────────┬──────────────────────────┐
│ utc_mixed_offset_data    │ parsed_data             │ converted_data           │
│ ---                      │ ---                     │ ---                      │
│ str                      │ datetime[μs, UTC]       │ datetime[μs,             │
│                          │                         │ Europe/Amsterdam]        │
╞══════════════════════════╪═════════════════════════╪══════════════════════════╡
│ 2021-03-27T00:00:00+0100 │ 2021-03-26 23:00:00 UTC │ 2021-03-27 00:00:00 CET  │
│ 2021-03-28T00:00:00+0100 │ 2021-03-27 23:00:00 UTC │ 2021-03-28 00:00:00 CET  │
│ 2021-03-29T00:00:00+0200 │ 2021-03-28 22:00:00 UTC │ 2021-03-29 00:00:00 CEST │
│ 2021-03-30T00:00:00+0200 │ 2021-03-29 22:00:00 UTC │ 2021-03-30 00:00:00 CEST │
└──────────────────────────┴─────────────────────────┴──────────────────────────┘
```




### 列表

在单列中存储数据点集合有三种方式：使用 `Array`、`List` 或 `Struct`。

`List` 类型可以包含长度不同但数据类型相同的值列表。

#### `pl.List != list`

Polars 的 `List` 只能存储*相同数据类型*的值，这与 Python 的 `list` 不同，后者可以包含*不同数据类型*的值。在 Polars 中，可以通过使用 `Object` 类型来存储 Python 列表以达到相同效果，但不推荐这样做，因为内容将是序列化 Python 数据的二进制对象。这意味着没有特殊的列表操作，无法应用通常适用于 Polars 数据类型的优化，并且在其上执行的所有函数都必须在 Python 中完成，这比在 Rust 中运行要慢。

`List` 类型在内存中实现为 Arrow 的*可变大小列表布局*。与 `String` 类型类似，它有一个连续的数据缓冲区和一个指向数据缓冲区中值内存位置的偏移缓冲区。

#### 方法

表 8-9. `List` 类型的方法

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.list.all()` | 评估列表中的所有布尔值是否为真。 |
| `Expr.list.any()` | 评估列表中的任何布尔值是否为真。 |
| `Expr.list.drop_nulls()` | 删除列表中的所有空值。 |
| `Expr.list.arg_max()` | 检索每个子列表中最大值的索引。 |
| `Expr.list.arg_min()` | 检索每个子列表中最小值的索引。 |
| `Expr.list.concat(…)` | 以线性时间连接 `Series` 中的数组。 |
| `Expr.list.contains(…)` | 检查子列表是否包含给定项。 |
| `Expr.list.count_match(…)` | 计算元素产生的值出现的次数。 |
| `Expr.list.count_matches(…)` | 计算元素产生的值出现的次数。 |
| `Expr.list.diff(…)` | 计算每个子列表中移位项之间的第一个离散差分。 |
| `Expr.list.eval(…)` | 对列表的元素运行任何 Polars 表达式。 |
| `Expr.list.explode()` | 返回一个列，其中每个列表元素占单独一行。 |
| `Expr.list.first()` | 获取子列表的第一个值。 |
| `Expr.list.gather(…)` | 通过多个索引获取子列表。 |
| `Expr.list.get(…)` | 通过索引获取子列表中的值。 |
| `Expr.list.head(…)` | 切片每个子列表的前 n 个值。 |
| `Expr.list.join(…)` | 连接子列表中的所有字符串项，并在它们之间放置分隔符。 |
| `Expr.list.last()` | 获取子列表的最后一个值。 |
| `Expr.list.len()` | 返回每个列表中的元素数量。 |
| `Expr.list.lengths()` | 返回每个列表中的元素数量。 |
| `Expr.list.max()` | 计算数组中列表的最大值。 |
| `Expr.list.mean()` | 计算数组中列表的平均值。 |
| `Expr.list.min()` | 计算数组中列表的最小值。 |
| `Expr.list.reverse()` | 反转列表中的数组。 |
| `Expr.list.sample(…)` | 从此列表中采样。 |
| `Expr.list.set_difference(…)` | 计算此列表中的元素与其他元素之间的集合差集。 |
| `Expr.list.set_intersection(…)` | 计算此列表中的元素与其他元素之间的集合交集。 |
| `Expr.list.set_symmetric_difference(…)` | 计算此列表中的元素与其他元素之间的集合对称差集。 |
| `Expr.list.set_union(…)` | 计算此列表中的元素与其他元素之间的集合并集。 |
| `Expr.list.shift(…)` | 按给定索引数移动列表值。 |
| `Expr.list.slice(…)` | 切片每个子列表。 |
| `Expr.list.sort(…)` | 对此列中的列表进行排序。 |
| `Expr.list.sum()` | 对数组中的所有列表求和。 |
| `Expr.list.tail(…)` | 切片每个子列表的最后 n 个值。 |
| `Expr.list.take(…)` | 通过多个索引获取子列表。 |
| `Expr.list.to_array(…)` | 将 `List` 列转换为具有相同内部数据类型的 `Array` 列。 |
| `Expr.list.to_struct(…)` | 将 `List` 类型的 `Series` 转换为 `Struct` 类型的 `Series`。 |
| `Expr.list.unique(…)` | 获取列表中的唯一/不重复值。 |

#### 示例

让我们向您展示一些可以与 `List` 类型一起使用的方法。

您可以使用 `all` 和 `any` 方法来评估列表中的所有或任何布尔值是否为真：

```python
bool_df = pl.DataFrame({
    "values": [[True, True], [False, False, True], [False]]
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
┌──────────────────────┬────────────┬────────────┐
│ values               │ all values │ any values │
│ ---                  │ ---        │ ---        │
│ list[bool]           │ bool       │ bool       │
╞══════════════════════╪════════════╪════════════╡
│ [true, true]         │ true       │ true       │
│ [false, false, true] │ false      │ true       │
│ [false]              │ false      │ false      │
└──────────────────────┴────────────┴────────────┘
```

一个与 `any()` 和 `all()` 结合使用非常强大的方法是 `eval` 方法。此方法允许您对列表的元素运行任何 Polars 表达式。在下面的示例中，我们将使用 `eval` 方法将列表元素乘以 10：

```python
df = pl.DataFrame({
    "values": [[10, 20], [30, 40, 50], [60]]
})

print(
    df
    .with_columns(
        pl.col("values")
        .list.eval(
            pl.element() > 40,
            parallel=True,
        )
        .alias("values > 40")
    )
    .with_columns(
        pl.col("values > 40")
        .list.all()
        .alias("all values > 40")
    )
)
```

```
shape: (3, 3)
┌──────────────┬──────────────────────┬─────────────────┐
│ values       │ values > 40          │ all values > 40 │
│ ---          │ ---                  │ ---             │
│ list[i64]    │ list[bool]           │ bool            │
╞══════════════╪══════════════════════╪═════════════════╡
│ [10, 20]     │ [false, false]       │ false           │
│ [30, 40, 50] │ [false, false, true] │ false           │
│ [60]         │ [true]               │ true            │
└──────────────┴──────────────────────┴─────────────────┘
```





### 数组

`Array`类型可以容纳固定长度的数组，其中的值具有相同的数据类型。它类似于 Numpy 的`ndarray`类型。`Array`类型在内存中由 Arrow 的 Fixed Size List Layout 实现。对于这种类型，数据缓冲区也是连续的，就像`List`一样，但由于长度是恒定的，因此不需要偏移缓冲区。这使得该类型在内存使用和性能上更高效，因为加载相关数据所需的查找次数更少。

#### 方法

`Array`类型有多种用于转换、描述和操作数据的方法。

表 8-10\. `Array`类型的方法

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.arr.max()` | 计算子数组的最大值。 |
| `Expr.arr.min()` | 计算子数组的最小值。 |
| `Expr.arr.median()` | 计算子数组值的中位数。 |
| `Expr.arr.sum()` | 计算子数组的和值。 |
| `Expr.arr.std(…)` | 计算子数组值的标准差。 |
| `Expr.arr.to_list()` | 将`Array`列转换为具有相同内部数据类型的`List`列。 |
| `Expr.arr.unique(…)` | 获取数组中的唯一/不同值。 |
| `Expr.arr.var(…)` | 计算子数组值的方差。 |
| `Expr.arr.all()` | 评估每个子数组的所有布尔值是否为真。 |
| `Expr.arr.any()` | 评估每个子数组是否有任何布尔值为真。 |
| `Expr.arr.sort(…)` | 对此列中的数组进行排序。 |
| `Expr.arr.reverse()` | 反转此列中的数组。 |
| `Expr.arr.arg_min()` | 检索每个子数组中最小值的索引。 |
| `Expr.arr.arg_max()` | 检索每个子数组中最大值的索引。 |
| `Expr.arr.get(…)` | 通过索引获取子数组中的值。 |
| `Expr.arr.first()` | 获取子数组的第一个值。 |
| `Expr.arr.last()` | 获取子数组的最后一个值。 |
| `Expr.arr.join(…)` | 连接子数组中的所有字符串项，并在它们之间放置分隔符。 |
| `Expr.arr.explode()` | 返回一个列，其中每个数组元素占一行。 |
| `Expr.arr.contains(…)` | 检查子数组是否包含给定项。 |
| `Expr.arr.count_matches(…)` | 计算`element`产生的值出现的次数。 |
| `Expr.arr.to_struct(…)` | 将`Array`类型的`Series`转换为`Struct`类型的`Series`。 |
| `Expr.arr.shift(…)` | 按给定的索引数移动数组值。 |

#### 示例

为了展示`Array`类型，创建一个包含`Array`列的 DataFrame。在以下示例中，你将创建一个包含`Array`列的 DataFrame，该列包含表示不同地点温度的整数数组：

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
┌───────────┬────────────────┐
│ location  │ temperatures   │
│ ---       │ ---            │
│ str       │ array[i64, 7]  │
╞═══════════╪════════════════╡
│ Paris     │ [23, 27, … 22] │
│ Amsterdam │ [17, 19, … 21] │
│ Barcelona │ [30, 32, … 31] │
└───────────┴────────────────┘
```

`Array`类型可用的一些方法是`median`、`max`和`arg_max`。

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
┌───────────┬────────────────┬────────┬─────┬─────────────────┐
│ location  │ temperatures   │ median │ max │ warmest_weekday │
│ ---       │ ---            │ ---    │ --- │ ---             │
│ str       │ array[i64, 7]  │ f64    │ i64 │ u32             │
╞═══════════╪════════════════╪════════╪═════╪═════════════════╡
│ Paris     │ [23, 27, … 22] │ 23.0   │ 27  │ 1               │
│ Amsterdam │ [17, 19, … 21] │ 19.0   │ 22  │ 3               │
│ Barcelona │ [30, 32, … 31] │ 31.0   │ 34  │ 4               │
└───────────┴────────────────┴────────┴─────┴─────────────────┘
```

在生成的 DataFrame 中，你可以看到`median`列包含每个地点的温度中位数，`max`列包含每个地点的最高温度，`warmest_weekday`列包含每个地点最温暖工作日的索引。

### 结构体

*结构体*是一种嵌套类型，用于在单个列中存储多个列。在行级别上，这可以看作是一个字典。键是列名，称为*字段*，值是该行字段的值。结构数据类型是在 Polars 中处理多列的惯用方式。Polars 基于表达式运行，根据定义，表达式只能接受一列作为输入并输出一列（`Fn(Series) -> Series`）。

通过将多列封装在一个结构中，你仍然可以进行多列操作，同时保持表达式范式不变。将多列转换为结构不会复制数据，而是允许新的结构类型指向内存中现有的数据缓冲区，确保高效的内存使用。

#### 方法

`Struct`类型具有以下方法：

表 8-11\. 结构类型的方法

| 函数或方法 | 描述 |
| --- | --- |
| `Expr.struct.field(…)` | 将结构字段作为新的 Series 检索。 |
| `Expr.struct.json_encode()` | 将此结构转换为包含 json 值的字符串列。 |
| `Expr.struct.rename_fields(…)` | 重命名结构的字段。 |

#### 示例

要使用结构，你必须先创建它们。有许多方法可以返回结构，或者你可以通过使用字典构造 DataFrame 来创建它们：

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
┌───────────────┐
│ struct_column │
│ ---           │
│ struct[2]     │
╞═══════════════╡
│ {1,2}         │
│ {3,4}         │
│ {5,6}         │
└───────────────┘
```

你可以使用`field`方法从结构中检索值：

```python
df.select(pl.col("struct_column").struct.field("a"))
```

```
shape: (3, 1)
┌─────┐
│ a   │
│ --- │
│ i64 │
╞═════╡
│ 1   │
│ 3   │
│ 5   │
└─────┘
```

要返回多列，你可以使用`unnest`方法。请注意，`unnest`方法不是结构命名空间的一部分，应在 DataFrame/LazyFrame/Series 级别调用。

```python
df.unnest("struct_column")
```

```
shape: (3, 2)
┌─────┬─────┐
│ a   │ b   │
│ --- │ --- │
│ i64 │ i64 │
╞═════╪═════╡
│ 1   │ 2   │
│ 3   │ 4   │
│ 5   │ 6   │
└─────┴─────┘
```





`df = df.unnest("struct_column")`

`print(df)`

```
shape: (3, 2)
┌─────┬─────┐
│ a   │ b   │
│ --- │ --- │
│ i64 │ i64 │
╞═════╪═════╡
│ 1   │ 2   │
│ 3   │ 4   │
│ 5   │ 6   │
└─────┴─────┘
```

如果你想做相反的操作，即合并多个列，可以将它们转换为结构体：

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
┌─────┬─────┬───────────────┐
│ a   │ b   │ struct_column │
│ --- │ --- │ ---           │
│ i64 │ i64 │ struct[2]     │
╞═════╪═════╪═══════════════╡
│ 1   │ 2   │ {1,2}         │
│ 3   │ 4   │ {3,4}         │
│ 5   │ 6   │ {5,6}         │
└─────┴─────┴───────────────┘
```

一个返回结构体的常用函数是 `value_counts()`。此函数用于统计一列中唯一值的出现次数。由于一个表达式只能返回一个 Series，`value_counts()` 会返回一个包含两个字段的 `Struct` 列：被计数的原始列名和 `count`。

首先，创建一个包含结构体列的 DataFrame：

```python
df = pl.DataFrame({
    "fruit": ["cherry", "apple", "banana", "banana", "apple", "banana"],
})
print(df)
```

```
shape: (6, 1)
┌────────┐
│ fruit  │
│ ---    │
│ str    │
╞════════╡
│ cherry │
│ apple  │
│ banana │
│ banana │
│ apple  │
│ banana │
└────────┘
```

你可以使用 `value_counts()` 来统计 `fruit` 列中每个唯一元素的出现次数：

```python
print(
    df
    .select(
        pl.col("fruit")
        .value_counts(sort=True)
    )
)
```

```
shape: (3, 1)
┌──────────────┐
│ fruit        │
│ ---          │
│ struct[2]    │
╞══════════════╡
│ {"banana",3} │
│ {"apple",2}  │
│ {"cherry",1} │
└──────────────┘
```

在生成的 DataFrame 中，你可以看到 `value_counts` 方法在调用时设置了 `sort` 参数为 `True`。这意味着值会按其计数降序排列。

然后，你可以将这些结构体展开为独立的列：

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
┌────────┬───────┐
│ fruit  │ count │
│ ---    │ ---   │
│ str    │ u32   │
╞════════╪═══════╡
│ banana │ 3     │
│ apple  │ 2     │
│ cherry │ 1     │
└────────┴───────┘
```

在生成的 DataFrame 中，你可以看到 `value_counts` 方法的结果已被展开为独立的列。

### 结论

本章涵盖了 Polars 中具有自己命名空间的特殊数据类型以及如何使用它们。你学习了：

*   字符串，重点关注使用优化的内存布局来处理可变长度
*   分类和枚举在处理重复字符串数据时的内存高效方式
*   时间数据类型 `Date`、`DateTime`、`Time` 和 `Duration` 如何解决处理基于时间信息的挑战。
*   嵌套数据类型如 `List`、`Array` 和 `Struct` 如何允许你在单个列中存储数据点集合

有了这些数据类型，你可以使用 Polars 提供的丰富方法来处理各种各样的数据。在下一章中，你将学习如何汇总和聚合数据。

## 第 9 章. 汇总与聚合

在大多数分析中，你最终会希望汇总或聚合数据以回答问题或获得洞察。除了提供整个数据集洞察的基本聚合（如 `sum`、`mean`、`min` 和 `max`）外，Polars 还提供了多个函数来分析数据的子集。这些函数是 `group_by` 上下文的一部分，该上下文允许你根据一个或多个列或表达式对数据进行分组，然后对每个组分别应用特定的计算或转换。这是分析大型数据集并获得有价值见解的强大方式。

本章将教你 `group_by` 上下文及其可用方法，并向你展示如何使用它们来分析数据。它还将深入探讨如何使用 `group_by_dynamic`、`rolling` 和 `over` 基于时间值对数据进行分组。此外，我们将展示一些可用于提高性能的优化方法。

### 分组上下文

将 Polars 中的“分组”操作想象成类似于在大型派对上要求宾客根据他们的共同点（如出生月份）分成小组。每个组（或“分组”类别）代表一个月份，所有在该月份出生的宾客都加入该组。一旦所有人都分组完毕，你就可以做诸如统计每个组中有多少宾客、找出每个组中谁最高，或计算每个组宾客的平均身高等事情。这类似于 Polars 中“分组”的工作方式：它根据一个或多个列或表达式对数据进行分组，然后允许你对每个组分别应用特定的计算或转换。你可以使用 Polars 的 `group_by` 函数将数据组织成这些组。

对数据进行分组后，你可以使用聚合函数来汇总每个组内的数据并获得有价值的见解。例如，你可以通过按客户 ID 分组来计算每个客户类别的平均购买金额。同样，你可以通过按位置分组来找出每个位置的传感器读数总数。`group_by` 函数是分析大型数据集的利器。它允许你：

*   根据特定属性组织和分类数据。
*   应用聚合函数从每个组中提取有意义的见解。
*   通过关注特定方面来更深入地理解你的数据。

表 9-1. 分组上下文中可用的方法

| 方法 | 描述 |
| --- | --- |
| `pl.GroupBy.__iter__()` | 允许迭代分组操作的组。 |
| `pl.GroupBy.agg(…)` | 为分组操作的每个组计算聚合。 |
| `pl.GroupBy.all()` | 将组聚合为 Series。 |
| `pl.GroupBy.apply(…)` | 对组应用自定义/用户定义函数（UDF），作为子 DataFrame。 |
| `pl.GroupBy.first()` | 聚合组中的第一个值。 |
| `pl.GroupBy.head(…)` | 获取每个组的前 n 行。 |
| `pl.GroupBy.last()` | 聚合组中的最后一个值。 |
| `pl.GroupBy.len()` | 返回每个组的行数。 |
| `pl.GroupBy.map_groups(…)` | 对组应用自定义/用户定义函数（UDF），作为子 DataFrame。 |
| `pl.GroupBy.max()` | 将组缩减为最大值。 |
| `pl.GroupBy.mean()` | 将组缩减为平均值。 |
| `pl.GroupBy.median()` | 返回每个组的中位数。 |
| `pl.GroupBy.min()` | 将组缩减为最小值。 |
| `pl.GroupBy.n_unique()` | 统计每个组的唯一值数量。 |
| `pl.GroupBy.quantile(…)` | 计算每个组的分位数。 |
| `pl.GroupBy.sum()` | 将组缩减为总和。 |
| `pl.GroupBy.tail(…)` | 获取每个组的最后 n 行。 |

为了展示 `group_by` 函数，让我们首先加载一个来自荷兰的 2023 年 Top2000 热门歌曲列表数据集。该数据集包含 2023 年由荷兰人评选出的有史以来最受欢迎的 2000 首歌曲的信息，包括它们在 Top2000 中的排名、艺术家、歌曲标题和发行年份。

```python
import polars as pl

top2000 = pl.read_excel(
    "data/top2000-2023.xlsx",
    read_options={"skip_rows": 1},
    engine="calamine"
).set_sorted("positie")
```




### `set_sorted` 启用快速路径算法

此处我们使用 `set_sorted` 来告知 Polars `"positie"` 列已排序。这是我们已知但 Polars 不知道的信息。通过告知 Polars 这一点，它可以利用一些仅在知道数据已排序时才可能的快速路径优化。*快速路径优化*是一种通过利用关于数据的某些特殊知识来使程序运行更快的方法。

你可以通过将分组转换为列表来展示 `group_by` 聚合函数所应用的值，这可以通过运行以下代码实现：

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
┌──────┬─────────────────────────────────────────────────────┐
│ jaar │ songs                                               │
│ ---  │ ---                                                 │
│ i64  │ list[str]                                           │
╞══════╪═════════════════════════════════════════════════════╡
│ 2022 │ ["Son Mieux - Multicolor", "Bankzitters - Je Blik … │
│ 2021 │ ["Goldband - Noodgeval", "Bankzitters - Stapelgek"… │
│ 2020 │ ["DI-RECT - Soldier On", "Miss Montreal - Door De … │
│ 2019 │ ["Danny Vera - Roller Coaster", "Floor Jansen & He… │
│ 2018 │ ["Lady Gaga & Bradley Cooper - Shallow", "White Li… │
│ …    │ …                                                   │
│ 1960 │ ["Etta James - At Last", "Shadows - Apache"]        │
│ 1959 │ "Jacques Brel - Ne Me Quitte Pas", "Elvis Presley… │
│ 1958 │ ["Chuck Berry - Johnny B. Goode", "Ella Fitzgerald… │
│ 1957 │ ["Johnny Cash - I Walk The Line", "Elvis Presley -… │
│ 1956 │ ["Elvis Presley - Love Me Tender", "Elvis Presley … │
└──────┴─────────────────────────────────────────────────────┘
```

[![1](img/#ch09.html_co_summarizing_and_aggregating_CO1-1)

`.agg()` 允许你列出想要应用于分组数据的聚合操作。在介绍完标准的 `group_by` 聚合后，我们将回到这一点。

![2](img/#ch09.html_co_summarizing_and_aggregating_CO1-2)

你通过连接艺术家字符串、分隔破折号和标题来创建歌曲标题列表。

### 描述性统计

在以下示例中，你将使用 `head()` 方法获取最近 3 个发行年份中每年的前 3 首歌曲。

```python
(
    top2000
    .group_by("jaar", maintain_order=True)  
    .head(3)  
    .sort("jaar", descending=True)
    .head(9)  
)
```

```
shape: (9, 4)
┌──────┬─────────┬───────────────────────┬─────────────────────┐
│ jaar │ positie │ titel                 │ artiest             │
│ ---  │ ---     │ ---                   │ ---                 │
│ i64  │ i64     │ str                   │ str                 │
╞══════╪═════════╪═══════════════════════╪═════════════════════╡
│ 2022 │ 179     │ Multicolor            │ Son Mieux           │
│ 2022 │ 370     │ Je Blik Richting Mij  │ Bankzitters         │
│ 2022 │ 395     │ L'enfer               │ Stromae             │
│ 2021 │ 55      │ Noodgeval             │ Goldband            │
│ 2021 │ 149     │ Stapelgek             │ Bankzitters         │
│ 2021 │ 210     │ Dat Heb Jij Gedaan    │ Meau                │
│ 2020 │ 19      │ Soldier On            │ DI-RECT             │
│ 2020 │ 38      │ Door De Wind          │ Miss Montreal       │
│ 2020 │ 77      │ Impossible (Orchestr… │ Nothing But Thieves │
└──────┴─────────┴───────────────────────┴─────────────────────┘
```

![1](img/#ch09.html_co_summarizing_and_aggregating_CO2-1)

Top2000 数据集按位置排序，由于你正在使用此排序顺序，你希望保持它。通过将 `maintain_order` 参数设置为 `True`，你可以确保保留该顺序。当设置为 `False`（其默认值）时，由于分组的并行处理，此顺序可能会丢失。

![2](img/#ch09.html_co_summarizing_and_aggregating_CO2-2)

你想获取每个发行年份的前 3 首歌曲，因此使用 `head` 方法。此 `head(3)` 方法应用于 `group_by` 上下文，这意味着它将返回每个分组的前 3 首歌曲。

![3](img/#ch09.html_co_summarizing_and_aggregating_CO2-3)

你再次使用 `head(9)` 方法，但这次是为了获取最近 3 个发行年份中每年的前 3 首歌曲。

同样，你可以使用 `tail()` 方法获取最近 3 个发行年份中每年的最低 3 个位置。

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
┌──────┬─────────┬─────────────────┬───────────────────────┐
│ jaar │ positie │ titel           │ artiest               │
│ ---  │ ---     │ ---             │ ---                   │
│ i64  │ i64     │ str             │ str                   │
╞══════╪═════════╪═════════════════╪═══════════════════════╡
│ 2022 │ 1391    │ De Diepte       │ S10                   │
│ 2022 │ 1688    │ Zeit            │ Rammstein             │
│ 2022 │ 1716    │ THE LONELIEST   │ Måneskin              │
│ 2021 │ 1865    │ Bon Gepakt      │ Donnie & Rene Froger  │
│ 2021 │ 1978    │ Hold On         │ Armin van Buuren ft.… │
│ 2021 │ 2000    │ Drivers License │ Olivia Rodrigo        │
│ 2020 │ 1824    │ Smoorverliefd   │ Snelle                │
│ 2020 │ 1879    │ The Business    │ Tiësto                │
│ 2020 │ 1902    │ Levitating      │ Dua Lipa ft. DaBaby   │
└──────┴─────────┴─────────────────┴───────────────────────┘
```

### `head` 和 `tail` 的别名

`first()` 方法与 `head(1)` 方法相同，但它更明确且更易于阅读。`last()` 方法也与 `tail(1)` 方法相同。

现在假设你想根据 Top2000 中的歌曲数量了解前 10 名艺术家。你可以通过按艺术家对数据进行分组，然后使用 `len()` 方法获取分组的长度来实现这一点。

```python
(
    top2000
    .group_by("artiest")
    .len()
    .sort("len", descending=True)
    .head(10)
)
```

```
shape: (10, 2)
┌────────────────────┬─────┐
│ artiest            │ len │
│ ---                │ --- │
│ str                │ u32 │
╞════════════════════╪═════╡
│ Queen              │ 34  │
│ The Beatles        │ 31  │
│ ABBA               │ 25  │
│ The Rolling Stones │ 22  │
│ Bruce Springsteen  │ 22  │
│ Michael Jackson    │ 20  │
│ Fleetwood Mac      │ 20  │
│ Coldplay           │ 20  │
│ David Bowie        │ 18  │
│ U2                 │ 18  │
└────────────────────┴─────┘
```

看起来荷兰人真的很喜欢 Queen、The Beatles 和 ABBA！

接下来的方法最好用不同的数据集来解释。这个数据集包含销售数据，使我们能够展示各种分析。

```python
df = pl.read_csv("data/sales_data.csv")
df.columns
```

```
['Date',
 'Age_Group',
 'Country',
 'Product_Category',
 'Sub_Category',
 'Product',
 'Order_Quantity',
 'Unit_Cost',
 'Unit_Price',
 'Profit',
 'Cost',
 'Revenue']
```

让我们通过演示 `min` 和 `max` 方法来开始。假设你想知道最昂贵的类别和子类别。你可以通过按产品类别和子类别对数据进行分组，然后使用 `max()` 方法获取最大单位价格来实现这一点。

```python
(
    df
    .select("Product_Category", "Sub_Category", "Unit_Price")  
    .group_by("Product_Category", "Sub_Category")  
    .max()
    .sort("Unit_Price", descending=True)  
    .head(10)
)
```

```
shape: (10, 3)
┌──────────────────┬─────────────────┬────────────┐
│ Product_Category │ Sub_Category    │ Unit_Price │
```



### 进阶用法

到目前为止，我们讨论的所有方法都非常适合简单的聚合操作。然而，有时你可能需要进行更复杂的聚合、同时执行多个聚合，甚至应用自定义的聚合函数。这时，功能强大的 `agg` 方法就派上用场了。

`agg` 方法允许你：

*   将每组的列元素聚合到一个列表中。

*   控制结果列的名称。

*   使用表达式同时对多个列应用多个聚合函数。

*   应用你自己的自定义聚合函数。

让我们逐一介绍这些功能。

首先，`agg` 允许你将每组的列元素聚合到一个列表中。这是通过向 `agg` 方法传递一个列选择器来实现的。让我们看看如何按国家聚合利润和收入：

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
┌────────────────┬─────────────────────┬──────────────────────┐
│ Country        │ Profit              │ Revenue              │
│ ---            │ ---                 │ ---                  │
│ str            │ list[i64]           │ list[i64]            │
╞════════════════╪═════════════════════╪══════════════════════╡
│ Canada         │ [590, 590, … 630]   │ [950, 950, … 1014]   │
│ Germany        │ [160, 53, … 746]    │ [295, 98, … 1250]    │
│ United Kingdom │ [1053, 1053, … 112] │ [1728, 1728, … 184]  │
│ Australia      │ [1366, 1188, … 655] │ [2401, 2088, … 1183] │
│ United States  │ [524, 407, … 542]   │ [929, 722, … 878]    │
│ France         │ [427, 427, … 655]   │ [787, 787, … 1207]   │
└────────────────┴─────────────────────┴──────────────────────┘
```

像这样收集结果是聚合过程的第一步，通常接下来会对这些值应用一个函数。

使用 `agg` 方法的第二个功能是为结果列命名。这可以通过在聚合表达式上使用 `alias` 方法或使用 `name` 命名空间来实现。关于 `name` 命名空间的更多信息，你可以参考第 5 章中的表 5-2。

```python
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit").alias("All Profits Per Transactions"),
        pl.col("Revenue").name.prefix("All "),
    )
)
```

```
shape: (6, 3)
┌────────────────┬───────────────────────┬──────────────────────┐
│ Country        │ All Profits Per Tran… │ All Revenue          │
│ ---            │ ---                   │ ---                  │
│ str            │ list[i64]             │ list[i64]            │
╞════════════════╪═══════════════════════╪══════════════════════╡
│ United States  │ [524, 407, … 542]     │ [929, 722, … 878]    │
```



#### 多重聚合

`agg` 方法允许你同时应用多个聚合函数，包括对多个列进行聚合。你可以通过向 `agg` 方法传递一个表达式列表来实现这一点。

```python
(
    df
    .select("Country", "Profit", "Revenue")
    .group_by("Country")
    .agg(
        pl.col("Profit").sum().alias("Total Profit"),
        pl.col("Profit").mean().alias("Average Profit per Transaction"),
        pl.col("Revenue").sum().alias("Total Revenue"),
        pl.col("Revenue").mean().alias("Average Revenue per Transaction"),
    )
)
```

```
shape: (6, 5)
┌───────────────┬──────────────┬───────────────┬───────────────┬───────────────┐
│ Country       │ Total Profit │ Average       │ Total Revenue │ Average       │
│ ---           │ ---          │ Profit per T… │ ---           │ Revenue per … │
│ str           │ i64          │ ---           │ i64           │ ---           │
│               │              │ f64           │               │ f64           │
╞═══════════════╪══════════════╪═══════════════╪═══════════════╪═══════════════╡
│ Germany       │ 3359995      │ 302.756803    │ 8978596       │ 809.028293    │
│ Canada        │ 3717296      │ 262.187615    │ 7935738       │ 559.721964    │
│ United States │ 11073644     │ 282.447687    │ 27975547      │ 713.552696    │
│ United        │ 4413853      │ 324.071439    │ 10646196      │ 781.659031    │
│ Kingdom       │              │               │               │               │
│ Australia     │ 6776030      │ 283.089489    │ 21302059      │ 889.959016    │
│ France        │ 2880282      │ 261.891435    │ 8432872       │ 766.764139    │
└───────────────┴──────────────┴───────────────┴───────────────┴───────────────┘
```

或者，你可以将列选择器与这些表达式结合使用，在单个表达式中同时对多个列应用聚合函数。

```python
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
┌────────────────┬──────────────┬───────────────┬────────────┬────────────┐
│ Country        │ Total Profit │ Total Revenue │ Average    │ Average    │
│ ---            │ ---          │ ---           │ Profit     │ Revenue    │
│ str            │ i64          │ i64           │ ---        │ ---        │
│                │              │               │ f64        │ f64        │
╞════════════════╪══════════════╪═══════════════╪════════════╪════════════╡
│ Australia      │ 6776030      │ 21302059      │ 283.089489 │ 889.959016 │
│ France         │ 2880282      │ 8432872       │ 261.891435 │ 766.764139 │
│ United Kingdom │ 4413853      │ 10646196      │ 324.071439 │ 781.659031 │
│ Germany        │ 3359995      │ 8978596       │ 302.756803 │ 809.028293 │
│ Canada         │ 3717296      │ 7935738       │ 262.187615 │ 559.721964 │
│ United States  │ 11073644     │ 27975547      │ 282.447687 │ 713.552696 │
└────────────────┴──────────────┴───────────────┴────────────┴────────────┘
```

#### 条件聚合

由于你使用的是表达式，因此甚至可以处理条件。条件返回一个布尔掩码，`sum` 方法将对 `true` 值求和。*布尔掩码*是一个类似数组的布尔值结构，用于根据特定条件过滤行或列。

例如，我们可以通过运行下面的示例来查找按国家分组的高利润交易数量。为了显示表达式的布尔掩码是什么样子，你可以仅使用该表达式进行聚合。这会创建一个布尔值列表。由于这是一个由 0 和 1 值组成的列表，你可以对它们求和以获得 `true` 值的数量！

```python
(
    df
    .select("Country", "Profit")
    .group_by("Country")
    .agg(
        (pl.col("Profit") > 1000)
        .alias("Profit > 1000"),
        (pl.col("Profit") > 1000)
        .sum()
        .alias("Number of Transactions with Profit > 1000"),
    )
)
```

```
shape: (6, 3)
┌────────────────┬───────────────────────┬───────────────────────┐
│ Country        │ Profit > 1000         │ Number of Transactio… │
│ ---            │ ---                   │ ---                   │
│ str            │ list[bool]            │ u32                   │
╞════════════════╪═══════════════════════╪═══════════════════════╡
│ Canada         │ [false, false, … fal… │ 868                   │
│ Australia      │ [true, true, … false… │ 1233                  │
│ United States  │ [false, false, … fal… │ 2623                  │
│ Germany        │ [false, false, … fal… │ 659                   │
│ United Kingdom │ [true, true, … false… │ 788                   │
│ France         │ [false, false, … fal… │ 482                   │
└────────────────┴───────────────────────┴───────────────────────┘
```

#### 在聚合中使用 Python 函数

由于你可以在 `agg` 函数中使用表达式，因此你也可以放入返回表达式的 Python 函数。虽然通常你应该只在绝对必要时才组合 Polars 和 Python，但这是一个例外。这是因为 Python 函数在 Polars 运行之前运行，并返回一个 Polars 表达式，然后 Polars 在 Rust 中运行该表达式。

```python
def custom_agg(column: str) -> pl.Expr:
    return (column > 1000).alias("Profit > 1000"), (column > 1000).sum().alias("Number of Transactions with Profit > 1000")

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
┌────────────────┬───────────────────────┬───────────────────────┐
│ Country        │ Profit > 1000         │ Number of Transactio… │
│ ---            │ ---                   │ ---                   │
│ str            │ list[bool]            │ u32                   │
╞════════════════╪═══════════════════════╪═══════════════════════╡
│ Germany        │ [false, false, … fal… │ 659                   │
│ United Kingdom │ [true, true, … false… │ 788                   │
│ France         │ [false, false, … fal… │ 482                   │
│ United States  │ [false, false, … fal… │ 2623                  │
│ Canada         │ [false, false, … fal… │ 868                   │
│ Australia      │ [true, true, … false… │ 1233                  │
└────────────────┴───────────────────────┴───────────────────────┘
```

允许像这样插入表达式显示了 `agg` 方法的多功能性。但是，如果你想将 Python 函数应用于数据，该怎么办？

### 用户定义函数

Polars 有一套广泛的表达式，允许你执行各种操作。但是，有时你需要执行一个未被可用表达式涵盖的操作，或者由外部包执行的操作。为了给你这个选项，Polars 允许使用*用户定义函数*（UDF）。允许你执行此操作的 Polars 函数有：

* `map_elements`：将 Python 函数应用于列的每个元素。
* `map_batches`：将 Python 函数应用于 Series 或 Series 序列。
* `map_groups`：将 Python 函数应用于 GroupBy 上下文中的每个组。

让我们深入了解如何使用这些函数将自定义 Python 函数应用于数据。

`map_elements` 函数允许你将 Python 函数应用于列中的每个元素，以防你不需要了解列中其他元素的任何信息。

此示例是对包含评论的 DataFrame 文本进行情感分析：

```python
from textblob import TextBlob
```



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
shape: (4, 2)
┌────────────────────────────────┬─────────────────┐
│ reviews                        │ sentiment_score │
│ ---                            │ ---             │
│ str                            │ f64             │
╞════════════════════════════════╪═════════════════╡
│ This product is great!         │ 1.0             │
│ Terrible service.              │ -1.0            │
│ Okay, but not what I expected. │ 0.2             │
│ Excellent! I love it.          │ 0.75            │
└────────────────────────────────┴─────────────────┘
```

在此示例中，我们使用 `map_elements` 函数将 `analyze_sentiment` 函数应用于 "reviews" 列中的每个元素。结果值的范围从 -1.0（非常负面）到 1.0（非常正面），其中 0.0 表示中性。

### 关于低效映射的警告

当你在 Polars 中使用 Python 函数时，重要的是要明白它不会像原生 Polars 函数那样快。Polars 通常在 Rust 中运行其操作。然而，当它必须应用自定义 Python 函数时，会发生几件事：

*   函数执行的是较慢的 Python 字节码，而不是更快的 Rust 字节码。

*   Python 函数受到*全局解释器锁*（GIL）的限制，这意味着它无法并行运行。这在 `group_by` 操作中对速度尤其不利，因为聚合函数通常为每个组并行调用。

将 Python lambda 或自定义函数映射到 Polars 数据应被视为最后的手段。当 Polars 抛出 `PolarsInefficientMapWarning` 时，这表明可能有其他方法可以使用原生 Polars 表达式。只有在你查阅了 Polars 文档并发现没有原生表达式或表达式组合能实现你想要的功能时，才应考虑使用 Python 函数。

在以下示例中，你将通过将一个简单函数映射到一列来看到 `PolarsInefficientMapWarning`。

```python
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
Expr.map_elements is significantly slower than the native expressions API.
Only use if you absolutely CANNOT implement your logic otherwise.
Replace this expression...
  - pl.col("x").map_elements(add_one)
with this one instead:
  + pl.col("x") + 1
shape: (4, 2)
┌─────┬───────┐
│ x   │ x + 1 │
│ --- │ ---   │
│ i64 │ i64   │
╞═════╪═══════╡
│ 1   │ 2     │
│ 2   │ 3     │
│ 3   │ 4     │
│ 4   │ 5     │
└─────┴───────┘
```

这些建议通常是寻找更高效方法来实现你的逻辑的良好起点！

### `@lru_cache`

Python `functools` 模块中的 `@lru_cache` 装饰器是优化计算密集型函数的便捷工具。通过缓存函数调用的结果，它可以显著减少执行时间，尤其是在函数被相同参数重复调用时。这在你将函数映射到包含重复值的 DataFrame 列的场景中特别有用。`@lru_cache` 存储你的函数调用的结果。当使用相同参数再次调用该函数时，它会从缓存中检索结果，而不是重新计算。

你可以为 `@lru_cache` 装饰器提供一个 `maxsize` 参数，它决定了缓存的结果数量。默认情况下，这设置为 `128` 个缓存条目，但你可以根据数据大小将其设置得更高以防止缓存未命中。`@lru_cache` 在缓存满时会丢弃最近最少使用的条目。如果你想以高内存使用为代价存储所有结果，可以将 `maxsize` 设置为 `None`。当不再需要缓存时，你可以使用 `cache_clear()` 方法清除缓存。让我们将此应用于你之前使用余弦相似度函数所做的 `map_elements`：

```python
from functools import lru_cache

df = pl.DataFrame({
    "x": [1,1,3,3]
})

@lru_cache(maxsize=None)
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
shape: (4, 2)
┌─────┬───────┐
│ x   │ x + 1 │
│ --- │ ---   │
│ i64 │ i64   │
╞═════╪═══════╡
│ 1   │ 2     │
│ 1   │ 2     │
│ 3   │ 4     │
│ 3   │ 4     │
└─────┴───────┘
```

`map_batches` 函数允许你将 Python 函数应用于 Series 或 Series 序列。当你需要了解列中其他元素的信息，或者需要同时将函数应用于多列时，这很有用。`map_batches` 具有以下参数：

*function*

应用于 Series 的函数。

*return_dtype*

函数返回的 Series 的数据类型。

*is_elementwise*

函数是否是逐元素的。如果是，它可以在流式引擎中运行，但可能会返回不正确的 group_by 结果。

*agg_list*

在 group-by 上下文中，在应用函数之前将表达式的值聚合为列表。该函数将仅在组列表上调用一次，而不是每个组调用一次。

在以下示例中，我们将通过将 softmax 归一化函数应用于 "feature1" 和 "feature2" 列来演示 `map_batches` 函数。softmax 归一化函数将数字列表转换为总和为 100% 的概率。

```python
import polars.selectors as cs
import numpy as np
from scipy.special import softmax

df = pl.DataFrame({
    "feature1": [0.3, 0.2, 0.4, 0.1, 0.2, 0.3, 0.5],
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
┌───────┬──────────┬────────────┐
│ label │ feature1 │ feature2   │
│ ---   │ ---      │ ---        │
│ i64   │ f64      │ f64        │
╞═══════╪══════════╪════════════╡
│ 1     │ 0.143782 │ 3.1181e-17 │
│ 0     │ 0.130099 │ 2.0474e-9  │
│ 1     │ 0.158904 │ 0.993307   │
│ 0     │ 0.117719 │ 0.006693   │
│ 1     │ 0.130099 │ 3.9488e-31 │
│ 0     │ 0.143782 │ 8.6979e-27 │
│ 0     │ 0.175616 │ 1.2909e-24 │
└───────┴──────────┴────────────┘
```

最后，`map_groups` 函数允许你将 Python 函数应用于 GroupBy 上下文中的每个组。

假设你有一个包含不同地点测量温度的 DataFrame，其中美国地点的温度是华氏度，欧洲地点的温度是摄氏度。如果只有温度变化与你的分析相关，你可以缩放每个组内的特征以使它们具有可比性：

```python
from sklearn.preprocessing import StandardScaler

def scale_temperature(group):
    scaler = StandardScaler()
    scaled_values = scaler.fit_transform(group[['temperature']].to_numpy())
    return group.with_columns(pl.Series(values=scaled_values.flatten(), name="scaled_feature"))

df = pl.DataFrame({
    "group": ["USA", "USA", "USA", "USA", "NL", "NL", "NL"],
    "temperature": [32, 50, 70, 65, 0, 10, 15]
})

result = df.group_by("group").map_groups(scale_temperature)

result
```

```
shape: (7, 3)
┌───────┬─────────────┬────────────────┐
│ group │ temperature │ scaled_feature │
│ ---   │ ---         │ ---            │
│ str   │ i64         │ f64            │
```



最后，如果你需要对`GroupBy`上下文中的各个分组进行细粒度控制，也可以遍历它们。当你需要对每个分组应用不同的自定义函数，或者想要单独检查各个分组时，这会很有用。遍历分组会返回一个元组，其中包含分组标识符（如果只有一个分组，则为单个标识符）以及该分组的`DataFrame`。

```python
df = pl.DataFrame({
    "group": ["USA", "USA", "USA", "USA", "NL", "NL", "NL"],
    "temperature": [32, 50, 70, 65, 0, 10, 15]
})

for group in df.group_by(["group"]):
    print(group)
```

```
(('NL',), shape: (3, 2)
┌───────┬─────────────┐
│ group │ temperature │
│ ---   │ ---         │
│ str   │ i64         │
╞═══════╪═════════════╡
│ NL    │ 0           │
│ NL    │ 10          │
│ NL    │ 15          │
└───────┴─────────────┘)
(('USA',), shape: (4, 2)
┌───────┬─────────────┐
│ group │ temperature │
│ ---   │ ---         │
│ str   │ i64         │
╞═══════╪═════════════╡
│ USA   │ 32          │
│ USA   │ 50          │
│ USA   │ 70          │
│ USA   │ 65          │
└───────┴─────────────┘)
```

总而言之，Polars 提供了通过 `map_elements`、`map_batches` 和 `map_groups` 将自定义 Python 函数应用于数据的功能。虽然这些用户定义函数允许进行广泛的自定义，但重要的是要考虑与原生 Polars 表达式相比的性能损耗。如果你仍然需要使用 Python 函数，但输入通常是相同的，`@lru_cache` 装饰器可以帮助优化重复计算。通过理解和利用这些工具，你可以根据特定需求定制数据转换，同时保持最佳性能。

### 使用 `reduce` 和 `fold` 进行行级聚合

Polars 开箱即提供了许多标准的水平聚合功能。这些表达式在 表 7-5 中展示。在 Polars API 中构建更复杂水平聚合的两种方法是 `reduce` 和 `fold` 方法。这些方法同时对整个列进行操作，通常以向量化的方式进行，从而保持高性能。

`reduce` 和 `fold` 的工作原理如下：首先，它们创建一个名为*累加器*的新列。这个累加器是一个带有初始值的新列，聚合操作将应用于其上。另一个输入是被聚合的表达式产生的值。累加器会通过一个函数进行更新，该函数接收累加器和该值作为输入。

`reduce` 和 `fold` 都接受以下参数：

`function`

应用于累加器和被折叠值的函数。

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
        acc=pl.lit(0),  
        function=lambda acc, x: acc + x,  
        exprs=pl.col("*")  
    ).alias("sum")
)
```

```
shape: (1, 4)
┌──────┬──────┬──────┬─────┐
│ col1 │ col2 │ col3 │ sum │
│ ---  │ ---  │ ---  │ --- │
│ i64  │ i64  │ i64  │ i64 │
╞══════╪══════╪══════╪═════╡
│ 2    │ 3    │ 4    │ 9   │
└──────┴──────┴──────┴─────┘
```

![1](img/#ch09.html_co_summarizing_and_aggregating_CO4-1)

因为你是在对列的值求和，所以你将累加器的初始值设置为 0。使用 `reduce` 方法会将累加器设置为列中的第一个值。

![2](img/#ch09.html_co_summarizing_and_aggregating_CO4-2)

这是一个简单的求和函数。累加器列中的值会与你正在聚合的下一列中的值相加。

![3](img/#ch09.html_co_summarizing_and_aggregating_CO4-3)

由于 `pl.col("*")` 作为通配符代表任何列，你是在对 `DataFrame` 中的所有列进行聚合，而没有以任何方式改变它们。

执行过程如下所示：

![fold example](img/fold-example.jpg)

#### 图 9-1\. fold 函数的执行过程。

```python
df = pl.DataFrame({
    "col1": [2],
    "col2": [3],
    "col3": [4]
})

df.with_columns(
    pl.fold(
        acc=pl.lit(0),  
        function=lambda acc, x: acc + x,  
        exprs=pl.col("*")  
    ).alias("sum")
)
```

```
shape: (1, 4)
┌──────┬──────┬──────┬─────┐
│ col1 │ col2 │ col3 │ sum │
│ ---  │ ---  │ ---  │ --- │
│ i64  │ i64  │ i64  │ i64 │
╞══════╪══════╪══════╪═════╡
│ 2    │ 3    │ 4    │ 9   │
└──────┴──────┴──────┴─────┘
```

`fold` 的一个可能用例是当你想对每列进行加权求和时。例如，你有一个包含不同产品销售数据的 `DataFrame`，你想计算销售额的加权总和：

```python
df = pl.DataFrame({
    "product_A": [10, 20, 30],
    "product_B": [20, 30, 40],
    "product_C": [30, 40, 50]
})

weights = {  
    "product_A": 0.5,
    "product_B": 1.5,
    "product_C": 2.0
}

weighted_exprs = [  
    (pl.col(product) * weight).alias(product)
    for product, weight in weights.items()
]

df_with_weighted_sum = df.with_columns(
    pl.fold(  
        acc=pl.lit(0),  
        function=lambda acc, x: acc + x,  
        exprs=weighted_exprs  
    ).alias("weighted_sum")
)

df_with_weighted_sum
```

```
shape: (3, 4)
┌───────────┬───────────┬───────────┬──────────────┐
│ product_A │ product_B │ product_C │ weighted_sum │
│ ---       │ ---       │ ---       │ ---          │
│ i64       │ i64       │ i64       │ f64          │
╞═══════════╪═══════════╪═══════════╪══════════════╡
│ 10        │ 20        │ 30        │ 95.0         │
│ 20        │ 30        │ 40        │ 135.0        │
│ 30        │ 40        │ 50        │ 175.0        │
└───────────┴───────────┴───────────┴──────────────┘
```




### 选择上下文中的 `over()` 表达式

有时，你不想将数据聚合到分组中，而是想为数据框添加信息。这就是 `over()` 的用武之地。`over()` 函数允许你在 `select` 上下文中对分组执行聚合操作！此外，它还能将结果映射回原始 DataFrame，保持其原始维度。当你需要单行的上下文，并希望用分组信息来丰富它时，这非常实用。`over()` 函数具有以下参数：

`expr` 和 `*more_exprs`

要分组的列。接受表达式和字符串，字符串将被解析为列名。

`mapping_strategy`

*   `group_to_rows`（默认）：将结果映射回其来源的行。结果的大小与原始 DataFrame 相同。

*   `join`：将结果聚合到一个列表中，然后连接回原始 DataFrame。

*   `explode`：为结果列表中的每个元素创建一个新行。这会改变 DataFrame 的大小。

让我们回到本章开头的 Top2000 数据集。如果你想为数据框添加信息，而不是为分析聚合结果，可以使用 `over()` 函数。例如，让我们尝试计算一首歌曲在其发行年份的排名。

```python
(
    top2000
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
┌──────┬───────────────────────┬───────────────────────┬─────────┬───────────┐
│ jaar │ artiest               │ titel                 │ positie │ year_rank │
│ ---  │ ---                   │ ---                   │ ---     │ ---       │
│ i64  │ str                   │ str                   │ i64     │ f64       │
╞══════╪═══════════════════════╪═══════════════════════╪═════════╪═══════════╡
│ 2013 │ Stromae               │ Papaoutai             │ 318     │ 6.0       │
│ 1969 │ John Denver           │ Leaving On A Jet Pla… │ 607     │ 16.0      │
│ 1971 │ Led Zeppelin          │ Immigrant Song        │ 590     │ 19.0      │
│ 2009 │ Anouk                 │ For Bitter Or Worse   │ 1453    │ 23.0      │
│ 2015 │ Snollebollekes        │ Links Rechts          │ 1076    │ 14.0      │
│ 1984 │ Alphaville            │ Forever Young         │ 302     │ 11.0      │
│ 1977 │ ABBA                  │ Take A Chance On Me   │ 636     │ 23.0      │
│ 1975 │ Rod Stewart           │ Sailing               │ 918     │ 20.0      │
│ 1986 │ Metallica             │ Master Of Puppets     │ 29      │ 1.0       │
│ 2005 │ Alderliefste & Ramse… │ Laat Me/Vivre         │ 463     │ 5.0       │
└──────┴───────────────────────┴───────────────────────┴─────────┴───────────┘
```




由此我们可以看到，Stromae 的《Papaoutai》在 Top2000 投票者评选的 2013 年最佳歌曲中排名第 6，但在总排名中位列第 318 位。

### 使用 `group_by_dynamic` 进行动态分组

处理时间序列数据时，基于时间窗口创建分组可能非常实用。这正是 `group_by_dynamic` 函数的用武之地。`group_by_dynamic` 计算一个固定大小和宽度的时间窗口，并将 DataFrame 中的行分配到该窗口中。这与普通的分组操作不同，因为根据窗口大小和时间列的不同，一行数据可能出现在多个时间窗口中。这对于计算年度或季度销售数据等场景非常有用，你希望将数据划分为特定的时间段。这些窗口可以通过以下参数来定义：

`every`

窗口开始的间隔。

`period`

时间窗口的长度。如果未指定，则与 `every` 匹配，从而产生相邻、不重叠的分组。但是，如果你想创建重叠的窗口，可以将 `period` 设置为大于 `every` 的值。

`offset`

用于移动窗口的起始点。例如，如果你想让时间窗口从每天上午 9 点开始以与营业时间对齐，可以设置 `every=1d` 和 `offset=9h`。

`start_by`

设置确定第一个窗口起始点的策略，允许你将起始点与最早的数据点对齐、与特定星期几对齐，或者通过调整到最早的时间戳，然后根据你指定的 `every` 间隔应用偏移量。

`every`、`period` 和 `offset` 参数可以使用以下字符串指定：

表 9-2\. 时间间隔字符串及其含义

| 时间间隔字符串 | 描述 |
| --- | --- |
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

这些字符串也可以组合使用。例如：`"1y6m1w5d"` 表示 1 年、6 个月、1 周和 5 天。通过这些设置，你可以创建规则的时间窗口并将数据分组到其中。你可以创建三种类型的窗口配置，如 图 9-2 所示。

![窗口配置](img/window-configurations.jpg)

#### 图 9-2\. 不同类型的窗口。

此外，`closed` 参数决定了恰好等于下限或上限的值是被包含还是被排除。提供的选项如 表 9-3 所示。

表 9-3\. 闭区间选项

| 参数 | 描述 | 区间 | 包含 `a` | 包含 `b` |
| `left` | 下限包含，上限排除。 | [a, b) | ✓ | ✗ |
| `right` | 下限排除，上限包含。 | (a, b] | ✗ | ✓ |
| `both` | 下限和上限都包含。 | [a, b] | ✓ | ✓ |
| `none` | 下限和上限都排除。 | (a, b) | ✗ | ✗ |

### 告诉 Polars 你的数据已排序以提升性能

如果你的索引列已经按升序排序，你可以将 `check_sorted` 设置为 `False` 以加快分组过程。否则，Polars 将检查索引是否已排序，这在 GroupBy 上下文中是一个代价高昂的操作，因为它无法使用 DataFrame 中通常可用的排序标志。

### 使用 `rolling` 进行滚动聚合

`group_by_dynamic` 创建固定大小和宽度的时间窗口，而 `rolling` 则创建围绕 DataFrame 本身值量身定制的窗口。当你想计算滚动聚合（如移动平均值或累计总和）时，这非常有用。`rolling` 函数具有以下参数：

`index_column`

包含将用作窗口锚点的值的列。

`period`

窗口的大小。

`offset`

将窗口向后或向前移动。

`closed`

定义如何处理边界值。其工作原理与前面在 `group_by_dynamic` 中解释的完全相同。

`group_by`

在应用滚动聚合之前，按指定的列对数据进行分组。

对于包含时间戳的数据集，滚动操作将为每个时间戳创建一个向后延伸指定 `period` 的窗口。如果设置了 `offset`，它会将整个窗口向前或向后移动，从而提供一种调整分析焦点的方法。这在 图 9-3 中进行了说明。

![时间窗口示例](img/time-window-example.jpg)

#### 图 9-3\. 使用 `rolling` 方法如何确定时间窗口。

`group_by` 参数允许你在数据组内执行滚动聚合。

假设你正在分析来自一家连锁零售店的数据集。你拥有来自多个地点的销售数据，并希望了解每家商店过去 7 天的滚动平均销售额。这将帮助我们识别趋势，例如哪些商店持续表现良好，哪些商店可能正在经历销售下滑或波动。

让我们创建一个包含简单销售数字的小型 DataFrame。该 DataFrame 将包含两家仅在工作日营业的商店为期两周的销售数据。你将计算每家商店过去一周销售额的滚动总和：

```python
from datetime import date

dates = pl.date_range(  
    start=date(2024, 4, 1),
    end=date(2024, 4, 14),
    interval='1d',
    eager=True,  
)
dates  = dates.filter(dates.dt.weekday() < 6)  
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

![1](img/#ch09.html_co_summarizing_and_aggregating_CO6-1)

创建从 4 月 1 日到 4 月 14 日的日期范围。

![2](img/#ch09.html_co_summarizing_and_aggregating_CO6-2)

将 `eager` 参数设置为 `True` 以立即创建日期范围。

![3](img/#ch09.html_co_summarizing_and_aggregating_CO6-3)

过滤掉周末。

![4](img/#ch09.html_co_summarizing_and_aggregating_CO6-4)

重复两周的日期并进行排序。

![5](img/#ch09.html_co_summarizing_and_aggregating_CO6-5)

指明日期和商店列已排序。

现在你有了一个很好的数据集，可以计算每家商店过去 7 天销售额的滚动总和。

```python
result = (
    df.rolling(  
        index_column="date",
        period="7d",
        group_by="store",
        check_sorted=False,  
    ).agg(  
        pl.sum("sales").alias("sum_of_last_7_days_sales")
    )
)
final_df = df.join(result, on=["date", "store"])  
final_df
```

```
shape: (20, 4)
┌────────────┬─────────┬───────┬───────────────────────┐
│ date       │ store   │ sales │ sum_of_last_7_days_s… │
│ ---        │ ---     │ ---   │ ---                   │
│ date       │ str     │ i64   │ i64                   │
╞════════════╪═════════╪═══════╪═══════════════════════╡
│ 2024-04-01 │ Store A │ 200   │ 200                   │
│ 2024-04-02 │ Store A │ 220   │ 420                   │
│ 2024-04-03 │ Store A │ 250   │ 670                   │
│ 2024-04-04 │ Store A │ 270   │ 940                   │
│ 2024-04-05 │ Store A │ 280   │ 1220                  │
│ 2024-04-08 │ Store A │ 210   │ 1230                  │
│ 2024-04-09 │ Store A │ 220   │ 1230                  │
│ 2024-04-10 │ Store A │ 240   │ 1220                  │
│ 2024-04-11 │ Store A │ 250   │ 1200                  │
│ 2024-04-12 │ Store A │ 260   │ 1180                  │
│ 2024-04-01 │ Store B │ 150   │ 150                   │
│ 2024-04-02 │ Store B │ 160   │ 310                   │
│ 2024-04-03 │ Store B │ 180   │ 490                   │
```



│ 2024-04-04 │ B 店 │ 190   │ 680                   │
│ 2024-04-05 │ B 店 │ 210   │ 890                   │
│ 2024-04-08 │ B 店 │ 170   │ 910                   │
│ 2024-04-09 │ B 店 │ 180   │ 930                   │
│ 2024-04-10 │ B 店 │ 190   │ 940                   │
│ 2024-04-11 │ B 店 │ 200   │ 950                   │
│ 2024-04-12 │ B 店 │ 210   │ 950                   │
└────────────┴─────────┴───────┴───────────────────────┘

![1](img/#ch09.html_co_summarizing_and_aggregating_CO7-1)

`rolling` 函数创建一个窗口，该窗口包含当前行以及当前行之前 7 天内的行。

![2](img/#ch09.html_co_summarizing_and_aggregating_CO7-2)

将 `check_sorted` 参数设置为 `False` 以加快处理速度，因为你知道数据已经排序。

![3](img/#ch09.html_co_summarizing_and_aggregating_CO7-3)

使用 `rolling` 函数计算所创建时间窗口的总和。

![4](img/#ch09.html_co_summarizing_and_aggregating_CO7-4)

将滚动结果连接回原始 DataFrame。

这里你可以看到每个商店过去 7 天的滚动总和。前 7 天的滚动总和仅包含数据集中可用的天数，因为窗口中没有更多天数可以包含。这种滚动聚合允许你查看每个商店的销售随时间的变化情况。

### 结论

在本章中，你学习了如何对数据执行聚合操作。你学习了：

*   `group_by` 上下文中可用的基本聚合，例如 `sum`、`mean`、`quantile` 和 `median`。

*   `agg` 方法中可用的高级聚合，它允许你将列元素聚合为每个组的列表、控制结果列名、同时应用多个聚合函数以及应用你自己的自定义聚合函数。

*   用户定义函数（或 UDF），它允许你使用 `map_elements`、`map_batches` 和 `map_groups` 将你自己的自定义 Python 函数应用于你的数据。

*   使用 `group_by_dynamic` 函数基于时间窗口创建组。

*   使用 `rolling` 函数围绕 DataFrame 中的值创建滚动聚合。

*   在 `select` 上下文中使用 `over()` 表达式对组执行聚合。

*   你可以应用于 Python 函数以加快处理速度的一些优化，例如 `set_sorted` 和 `@lru_cache`。

在下一章中，你将了解如何使用连接和联合操作组合多个 DataFrame。

## 关于作者

Jeroen Janssens 是阿姆斯特丹 Xomnia 的高级机器学习工程师，他每天使用 Polars。他喜欢处理数据、实现机器学习模型，以及使用 Python、R、JavaScript 和 Bash 构建解决方案。之前，他经营着 Data Science Workshops，这是一家培训和辅导公司。Jeroen 是《Data Science at the Command Line》（O'Reilly，2021）的作者。他曾在 Jheronimus 数据科学学院担任助理教授，并在纽约市的多家初创公司担任数据科学家。Jeroen 拥有蒂尔堡大学机器学习博士学位和马斯特里赫特大学人工智能硕士学位。他与妻子和两个孩子住在荷兰鹿特丹。

Thijs Nieuwdorp 是阿姆斯特丹 Xomnia 的首席数据科学家。他对人机交互的兴趣使他选择了拉德堡德大学的人工智能教育，之后他直接进入了数据科学领域。在 Xomnia，他见证了 Polars 的诞生，当时 Ritchie Vink 在那里工作时开始开发它，此后他一直在自己的项目中使用它。他喜欢解决复杂的数据问题、优化现有解决方案，并通过将它们实施到业务流程中来充分利用它们。工作之余，Thijs 喜欢通过徒步旅行和旅行来探索我们的世界，并通过书籍、游戏和电影来探索其他世界。他与伴侣住在阿姆斯特丹。
