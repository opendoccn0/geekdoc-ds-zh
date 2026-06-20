 
 ![](img/image_rsrc49Z.jpg)

# 面向数据科学家的 PyTorch：使用 Python 进行机器学习与深度学习

Barry Luiz

版权所有 © 2025 Barry Luiz

保留所有权利。

未经版权所有者事先书面许可，不得以任何形式或任何方式复制、存储于检索系统中或传播本书的任何部分，包括电子、机械、影印、录音或其他方式。

## 目录

引言

第一部分：PyTorch 基础

第 1 章：PyTorch 入门

1.1 环境配置：Anaconda、PyTorch 安装（CPU/GPU）

1.2 数据科学核心 Python 库：NumPy、Pandas、Matplotlib/Seaborn（快速回顾）

1.3 张量入门：创建、数据类型与基本操作

1.4 将张量移至 GPU：CUDA 及其优势

第 2 章：张量操作与数据处理

2.1 张量的索引、切片与重塑：精确控制

2.2 张量运算与广播：数学语言

2.3 PyTorch 线性代数运算：驱动模型

2.4 使用张量进行数据加载与预处理：为训练做准备

2.5 保存与加载张量：持久化是关键

第 3 章：自动微分与反向传播

3.1 理解 Autograd：计算图

3.2 使用 torch.autograd 计算梯度

3.3 控制梯度流：requires_grad、torch.no_grad()、detach()

3.4 从零实现梯度下降

第 4 章：构建基础神经网络

4.1 使用 torch.nn.Module 定义神经网络

4.2 常见层：线性层、激活函数（ReLU、Sigmoid 等）

4.3 损失函数：MSE、交叉熵

4.4 优化器：SGD、Adam、RMSprop

4.5 训练循环：前向传播、反向传播、优化

4.6 评估指标：准确率、精确率、召回率、F1 分数

第二部分：深度学习模型

第 5 章：用于图像分析的卷积神经网络（CNN）

5.1 卷积层：滤波器、步幅、填充

5.2 池化层：最大池化、平均池化

5.3 构建 CNN 架构：LeNet、现代 CNN

5.4 图像数据加载与预处理

5.5 使用预训练 CNN 进行迁移学习（ResNet、EfficientNet）

5.6 实际应用：图像分类

第 6 章：用于序列分析的循环神经网络（RNN）

6.1 循环层：RNN、LSTM、GRU

6.2 序列数据预处理：分词、填充

6.3 为序列任务构建 RNN 架构

6.4 实际应用：情感分析

第 7 章：基于 Transformer 的自然语言处理（NLP）

7.1 Transformer 与注意力机制入门

7.2 使用预训练语言模型（BERT、RoBERTa、GPT）

7.3 针对 NLP 任务微调 Transformer：文本分类、命名实体识别

7.4 实际应用：问答系统

第 8 章：生成对抗网络（GAN）

8.1 GAN 架构：生成器与判别器

8.2 训练 GAN：挑战与技巧

8.3 不同的 GAN 架构：DCGAN、条件 GAN

8.4 实际应用：图像生成与增强

第三部分：高级技术与部署

第 9 章：自定义层与高级架构

9.1 在 PyTorch 中创建自定义层

9.2 实现复杂模型架构：详细解析注意力机制

9.3 优化内存使用

第 10 章：调试、性能分析与模型监控

10.1 使用 PyTorch 调试工具

10.2 模型性能分析：识别瓶颈

10.3 记录与监控训练进度（TensorBoard）

第 11 章：模型部署

11.1 保存与加载 PyTorch 模型

11.2 将 PyTorch 模型转换为 ONNX

11.3 使用 TorchServe 和 FastAPI 部署模型

11.4 云部署选项（AWS、Azure、GCP - 概述）

第 12 章：PyTorch 生态系统

12.1 PyTorch Lightning 入门：简化训练

12.2 其他有用的 PyTorch 库：TorchVision、TorchAudio、TorchText、PyTorch Geometric

12.3 跟进 PyTorch 最新发展

附录

# 引言

欢迎！无论你是希望扩展工具箱的资深数据科学家，还是渴望深入深度学习领域的求知专业人士，你都选对了书。这不仅仅是一本技术手册；而是一本实用指南，旨在为你提供技能和知识，以利用 PyTorch 的力量应对真实世界的数据科学挑战。

## 为什么选择 PyTorch 进行数据科学？优势与应用场景

让我们开门见山：为什么选择 PyTorch？在庞大的机器学习框架版图——`TensorFlow`、`scikit-learn`、`Keras` 等——中，是什么让 PyTorch 成为数据科学家的正确选择？

多年来，我曾使用其中的许多框架工作，我可以告诉你，PyTorch 有着独特的吸引力，尤其是对于那些有扎实 Python 背景的人。这归结为几个关键优势：

- **Python 风格且直观**：PyTorch 用起来就像 Python。它的 API 设计得简洁、直观且易于学习。你无需与复杂的抽象概念搏斗；你编写的是自然且可读的代码。当你需要快速迭代模型并确切理解正在发生的事情时，这是一个巨大的优势。可以把它想象成流利地说话，而不是在一门外语中磕磕绊绊。

- **动态计算图**：这是一个**颠覆性的**特性。与静态图框架（如 `TensorFlow` 1.x）不同，PyTorch 使用动态图。这意味着计算图是在代码执行时**实时构建**的。这使得调试变得容易得多。你可以逐步执行代码、检查张量，并确切理解数据如何在模型中流动。想象一下建造一座房子，并且能够在添加每块砖时实时看到蓝图的变化——这就是动态图的力量。

- **灵活性与可定制性**：PyTorch 赋予你对模型**前所未有的控制**。你可以轻松定义自定义层、损失函数和优化算法。这对于解决复杂的、研究驱动的问题至关重要，因为现成的解决方案根本行不通。作为数据科学家，你经常需要处理独特的数据和业务需求。PyTorch 使你能够针对这些特定需求定制模型。


 
 *   **强大的社区与活跃的开发**：PyTorch 拥有一个充满活力且乐于助人的社区。网上有大量教程、示例和资源可供使用。此外，Meta（前身为 Facebook）的 PyTorch 团队不断添加新功能和改进。这确保了 PyTorch 在未来数年内始终处于框架的前沿。

*   **与 Python 数据科学栈的出色集成**：PyTorch 能与 NumPy、Pandas 和 scikit-learn 等其他流行的 Python 库很好地配合。这使得将 PyTorch 集成到你现有的数据科学工作流中变得十分容易。可以将其视为完美的队友，能够补充你现有的技能和工具。

## 使用场景：PyTorch 的闪光点

那么，PyTorch 在数据科学领域的哪些方面表现出色呢？以下是几个关键领域：

*   **计算机视觉**：图像分类、目标检测、图像分割、风格迁移——PyTorch 是所有视觉相关任务的强大工具。

*   **自然语言处理（NLP）**：情感分析、文本分类、机器翻译、问答系统——PyTorch 提供了构建最先进 NLP 模型的工具。随着 Transformer 模型的兴起，PyTorch 已成为许多 NLP 研究人员和从业者的首选框架。

*   **时间序列分析**：预测、异常检测、序列分类——PyTorch 的 RNN 和 Transformer 能力使其非常适合处理时间序列数据。

*   **生成式建模**：使用 GAN、VAE 和其他生成模型创建新的图像、文本或音频。

*   **强化学习**：构建能够在复杂环境中学习做出决策的智能体。

*   **研究与实验**：PyTorch 的灵活性使其成为探索新想法和推动机器学习边界发展的理想选择。

**个人见解**：我还记得自己第一次从 TensorFlow 转向 PyTorch 的时候。最初的学习曲线有些陡峭，但一旦理解了动态图的概念，一切都豁然开朗。调试变得显著更容易，我感觉对模型有了更强的掌控力。那是一种解放性的体验，让我能够专注于核心问题，而不是与框架本身作斗争。

## 本书概览：结构、目标受众和先决条件

### 本书适合谁？

本书专为希望掌握 PyTorch 进行机器学习和深度学习的数据科学家而设计。你需要具备：

*   **基本的 Python 编程技能**：熟悉 Python 语法、数据结构和控制流。

*   **一定的统计学和线性代数知识**：理解概率、分布、矩阵和向量等概念会有所帮助。如果你不是数学高手也不用担心；我们会在需要时涵盖必要的知识。

*   **熟悉基本的机器学习概念**：了解监督学习和非监督学习的基础知识、模型评估，以及线性回归和逻辑回归等常见算法会很有帮助。

*   **学习和实验的热情！** 最重要的先决条件是愿意撸起袖子、编写代码并动手尝试。

### 你将学到什么？

本书的结构将引导你从 PyTorch 的基础知识走向构建和部署复杂的深度学习模型。以下是我们将要涵盖的内容路线图：

*   **第一部分：PyTorch 基础**：我们将从基础开始：搭建环境、理解 PyTorch 张量、自动微分，以及构建简单的神经网络。

*   **第二部分：深度学习模型**：我们将深入核心深度学习架构：用于图像数据的 CNN、用于序列数据的 RNN 和 Transformer，以及用于生成式建模的 GAN。

*   **第三部分：高级技术与部署**：我们将探索自定义层、调试和性能分析技术、模型部署策略，以及更广泛的 PyTorch 生态系统。

每一章都将包含：

*   **清晰的解释**：我们将把复杂的概念拆解为易于理解的术语。

*   **代码示例**：你将通过实践来学习，有大量可以运行和修改的代码示例。

*   **实践练习**：我们将提供练习来帮助你巩固理解。

*   **实际应用**：我们将展示 PyTorch 如何用于解决现实世界的问题。

### 你需要准备：

*   一台安装了 Python 3.9（或更高版本）的计算机。

*   代码编辑器或 IDE（VS Code、PyCharm、Jupyter Notebook 等）。

*   愿意实验和学习的态度。

让我们开始吧！

在下一章中，我们将深入搭建 PyTorch 环境，并探索 PyTorch 的基本构建模块：张量。准备好踏上 PyTorch 深度学习世界的精彩旅程吧！

# 第一部分：PyTorch 基础

## 第 1 章：PyTorch 入门

欢迎来到你 PyTorch 之旅的真正第一步！在本章中，我们将搭建你的开发环境，并熟悉贯穿本书使用的基本构建模块。可以将其视为在启动大项目之前准备工作间并熟悉必备工具。

### 1.1 搭建环境：Anaconda、PyTorch 安装（CPU/GPU）

正确搭建环境是任何成功数据科学项目中默默无闻的英雄。一个干净、管理良好的环境将为你省去无数后续的麻烦，防止包冲突并确保可复现性。让我们来看看如何使用 Anaconda 搭建理想的 PyTorch 环境。

#### Anaconda：你的包和环境管理器

Anaconda 是 Python 数据科学的强大工具，提供了管理包以及（至关重要地）创建隔离环境的简化方式。可以将其视为项目专属的容器——所有你需要的依赖都被单独保存，从而避免不同项目之间的冲突。我见过项目因包冲突而脱轨，而 Anaconda 就是你抵御这种情况的盾牌。

首先，从其网站下载 Anaconda（[`www.anaconda.com/products/distribution`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.anaconda.com%2Fproducts%2Fdistribution)）。安装过程很简单；只需按照屏幕上的指示操作即可。务必在安装过程中将 Anaconda 添加到系统的 `PATH` 中，以便从命令行访问。

#### 创建专用的虚拟环境

安装好 Anaconda 后，我们将为 PyTorch 项目创建一个专用的虚拟环境。这将隔离我们的 PyTorch 安装及其依赖项。打开你的 Anaconda Prompt（Windows）或终端（macOS/Linux）并运行：

```
conda create --name pytorch_env python=3.9 # 或你偏好的 Python 版本
```

此命令创建一个名为 `pytorch_env` 的环境，使用 Python 3.9。为什么选择 3.9？它在兼容性方面通常是一个甜蜜点，但如果你想使用与你计划使用的库兼容的更高版本，也完全可以。

接下来，激活你的环境：

```
conda activate pytorch_env
```

你的提示符现在应该显示 `(pytorch_env)`，确认环境已激活。从现在开始，我们安装的任何包都将隔离在此环境内。

#### 安装 PyTorch：CPU 还是 GPU 加速？

现在进入重头戏：安装 PyTorch 本身。在这里，你需要选择是利用 GPU 的算力还是坚持使用 CPU。**重要提示**：GPU 加速的 PyTorch 可以显著加快训练速度，尤其是对于复杂的模型。但这需要 NVIDIA GPU 并安装正确的 CUDA 工具包。

让我们从更简单的 CPU 版本开始：

```
conda install pytorch torchvision torchaudio cpuonly -c pytorch
```

这一条命令即可安装 PyTorch、TorchVision（用于计算机视觉任务）和 TorchAudio（用于音频处理）。`-c pytorch` 标志指定了 PyTorch 频道，确保你获得官方的 PyTorch 发行版。


 
如果你使用的是 NVIDIA GPU，这个过程会稍微复杂一些。你需要确保 CUDA（NVIDIA 的并行计算平台）已正确安装，并且与 PyTorch 兼容。这是**至关重要**的一步！前往 PyTorch 官网的安装矩阵页面（[`pytorch.org/get-started/locally/`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fpytorch.org%2Fget-started%2Flocally%2F)），找到适合你 CUDA 版本的精确命令。

以下是一个示例（将 `cu117` 替换为你的 CUDA 版本）：

```
conda install pytorch torchvision torchaudio cudatoolkit=11.7 -c pytorch
```

个人见解：我再怎么强调 CUDA 兼容性的重要性也不为过。当我刚开始使用 GPU 运行 PyTorch 时，我曾花费数小时排查 CUDA 问题。务必**再三确认**你的 CUDA 版本，更新 NVIDIA 驱动程序，并仔细遵循 PyTorch 官网的说明。在这里花几分钟做好准备，可以为你节省数小时的挫败感。

#### 验证安装

要确认一切运行正常，请在激活的 `pytorch_env` 环境中运行以下 Python 代码：

```python
import torch

print("PyTorch version:", torch.__version__)

if torch.cuda.is_available():
    print("CUDA is available!")
    print("GPU Device Name:", torch.cuda.get_device_name(0))
else:
    print("CUDA is NOT available. Using CPU.")
```

如果一切顺利，你将看到 PyTorch 版本号以及 CUDA 是否可用的确认信息。如果 CUDA 不可用，而你原本期望它可用，请重新检查 CUDA 安装和驱动程序设置。

#### 专家点评：Anaconda 的替代方案

虽然 Anaconda 是我推荐给初学者的方案，但也有其他选择。`venv` 是 Python 内置的虚拟环境管理器，是一个更轻量级的选项。然而，Anaconda 的包管理能力使其成为具有复杂依赖关系的数据科学项目的更优选择。`pipenv` 和 `poetry` 等工具也提供了管理依赖的替代方式，但 Anaconda 的广泛使用和易用性使其成为入门的稳妥选择。

#### 总结

配置环境可能看起来繁琐，但这是一项**回报丰厚**的投资。一个配置正确的环境是成功进行 PyTorch 项目的基石。慢慢来，仔细遵循这些步骤，你将为迎接未来激动人心的挑战做好充分准备。现在，让我们继续探索数据科学的核心 Python 库。

### 1.2 数据科学核心 Python 库：NumPy、Pandas、Matplotlib/Seaborn（快速回顾）

PyTorch 并非孤立存在。作为数据科学家，你已经掌握了一套强大的 Python 库。将 NumPy、Pandas、Matplotlib 和 Seaborn 视为你的核心工具，而 PyTorch 则是你正在添加到武器库中的专用高性能引擎。本节是一个快速回顾，重点介绍这些库如何与 PyTorch 集成。

#### NumPy：数值计算的支柱

NumPy 是 Python 数值计算的基石。它的 `ndarray`（n 维数组）针对数值运算进行了优化，并为包括 PyTorch 在内的许多其他库奠定了基础。NumPy 与 PyTorch 之间的紧密集成是一大优势——你可以轻松地在 NumPy 数组和 PyTorch 张量之间转换，而无需复制数据（在大多数情况下）。

以下是 NumPy 强大功能的提醒：

```python
import numpy as np

# Create a NumPy array
arr = np.array([1, 2, 3, 4, 5])
print("NumPy Array:", arr)

# Perform element-wise multiplication
arr_multiplied = arr * 2
print("Multiplied Array:", arr_multiplied)

# Reshape the array
reshaped_arr = arr.reshape((5, 1))  # Reshape to a 5x1 column vector
print("Reshaped Array:\n", reshaped_arr)
```

其美妙之处在于 NumPy 的速度和效率。当你处理大型数据集时，NumPy 是数值运算的首选。我们很快将看到如何在 NumPy 数组和 PyTorch 张量之间无缝移动数据，让你能够**两全其美**。

#### Pandas：驯服表格数据

Pandas 提供了 `DataFrame`，这是一种灵活且直观的数据结构，用于处理表格数据（如电子表格或 CSV 文件）。Pandas 擅长数据清洗、转换和分析。它通常是任何数据科学工作流的**第一步**。

```python
import pandas as pd

# Create a Pandas DataFrame
data = {'Name': ['Alice', 'Bob', 'Charlie'],
        'Age': [25, 30, 28],
        'City': ['New York', 'London', 'Paris']}
df = pd.DataFrame(data)
print("Pandas DataFrame:\n", df)

# Access a column
print("\nAges:", df['Age'])

# Filter rows
filtered_df = df[df['Age'] > 27]
print("\nFiltered DataFrame (Age > 27):\n", filtered_df)
```

当你需要加载、清洗和操作结构化数据时，Pandas 大放异彩。然后，你可以将 Pandas `DataFrame` 转换为 NumPy 数组（使用 `.to_numpy()`），再转换为 PyTorch 张量用于模型训练。

#### Matplotlib 和 Seaborn：可视化洞察

数据科学不仅仅是关于数字；它关乎理解和传达洞察。Matplotlib 和 Seaborn 提供了强大的工具，用于创建帮助你探索数据并有效展示发现的视觉化图表。

Matplotlib 是基础库，提供对图表每个方面的精细控制。Seaborn 构建在 Matplotlib 之上，提供更高级的接口，具有更美观的默认设置和统计绘图功能。

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Sample data
x = [1, 2, 3, 4, 5]
y = [2, 4, 1, 3, 5]

# Create a scatter plot
plt.scatter(x, y)
plt.xlabel("X-axis")
plt.ylabel("Y-axis")
plt.title("Scatter Plot Example")
plt.show()

# Create a histogram using Seaborn
sns.histplot(data=df, x='Age', kde=True)  # KDE adds a kernel density estimate
plt.title("Age Distribution")
plt.show()
```

可视化对于理解数据、识别模式以及向他人传达发现**至关重要**。熟悉 Matplotlib 和 Seaborn——它们是你数据科学工具箱中*不可或缺的工具*。

#### 专家点评：选择合适的工具

何时使用 NumPy 而非 Pandas？对于数组的纯数值运算，NumPy 是**明确的赢家**，因为它具有速度和效率优势。当你需要处理结构化数据、处理缺失值或执行更复杂的数据转换时，Pandas 就派上用场了。

对于可视化，Matplotlib 给你最大的控制权，而 Seaborn 为常见的统计图表提供了更简洁、更美观的体验。我通常从 Seaborn 开始进行探索性数据分析，然后在需要为演示或出版物精细调整图表时切换到 Matplotlib。

#### 与 PyTorch 集成

真正的魔力在于将这些库与 PyTorch 结合使用。你可以使用 Pandas 加载数据，使用 NumPy 预处理数据，然后将其转换为 PyTorch 张量用于模型训练。我们将在后续章节中详细探讨这些集成。

个人见解：我曾经低估可视化的重要性。但我发现，一个精心制作的图表往往能揭示隐藏在原始数据中的洞察。投入时间掌握这些可视化库——这是一项**回报丰厚**的投资。

#### 关键要点

NumPy、Pandas、Matplotlib 和 Seaborn 是 Python 数据科学生态系统的**基石**。有效使用它们对于任何数据科学家都至关重要，尤其是那些使用 PyTorch 的人。在后续章节中，我们将看到如何将这些库与 PyTorch 无缝集成，以构建和训练强大的机器学习模型。

### 1.3 张量入门：创建、数据类型和基本操作

欢迎来到 PyTorch 的核心：张量！如果说 NumPy 数组是数值计算的支柱，那么 PyTorch 张量就是驱动深度学习的引擎。理解张量是**绝对基础**的。将它们视为具有超能力的多维数组——能够在 GPU 上运行，并与自动微分无缝集成（我们将在后面介绍）。


 
 # 张量：不仅仅是数组

从根本上说，张量是多维数组。标量（单个数字）是 0 维张量，向量（数字列表）是 1 维张量，矩阵是 2 维张量，依此类推。维度的数量称为张量的**秩**。张量的**形状**描述了每个维度上的大小。

张量的真正威力在于它们能够被追踪以进行梯度计算（这对训练神经网络至关重要），以及它们与 GPU 的无缝集成以实现加速计算。

#### 创建张量：多种起点

PyTorch 提供了多种创建张量的方法，根据你的起点提供灵活性：

##### 从列表创建

创建张量最直接的方式是从 Python 列表：

```
import torch

tensor_from_list = torch.tensor([1, 2, 3, 4, 5])

print("Tensor from List:", tensor_from_list)

print("Data Type:", tensor_from_list.dtype)

print("Shape:", tensor_from_list.shape)
```

##### 从 NumPy 数组创建

如前所述，NumPy 和 PyTorch 之间的集成非常出色。从 NumPy 数组创建张量轻而易举：

```
import numpy Laraib Javed

numpy_array = np.array([6, 7, 8, 9, 10])

tensor_from_numpy = torch.tensor(numpy_array)

print("Tensor from NumPy:", tensor_from_numpy)
```

**重要提示：** 默认情况下，`torch.tensor()`会从 NumPy 数组复制数据。如果你想共享底层内存（避免不必要的复制），请使用`torch.as_tensor()`。这在处理大型数据集时可以提高性能，但要注意——修改张量也会修改原始 NumPy 数组，反之亦然。

##### 专用创建函数

PyTorch 提供了便捷的函数来创建具有特定值的张量：

```
zeros_tensor = torch.zeros((2, 3))  # 2 行 3 列，填充零

print("Zeros Tensor:\n", zeros_tensor)

ones_tensor = torch.ones((3, 2))    # 3 行 2 列，填充一

print("Ones Tensor:\n", ones_tensor)

random_tensor = torch.rand((2, 2))    # 2x2 张量，值为 0 到 1 之间的随机数

print("Random Tensor:\n", random_tensor)

arange_tensor = torch.arange(0, 10, 2) # 张量，值从 0 到 10（不包括 10），步长为 2

print("Arange Tensor:", arange_tensor)
```

#### 数据类型：精度很重要

张量可以容纳各种数据类型，影响其精度和内存使用。最常见的数据类型有：

- `torch.float32`（或`torch.float`）：32 位浮点数（默认）。
- `torch.float64`（或`torch.double`）：64 位浮点数（更高精度）。
- `torch.int32`（或`torch.int`）：32 位整数。
- `torch.int64`（或`torch.long`）：64 位整数。
- `torch.bool`：布尔值（`True`/`False`）。

选择合适的数据类型对准确性和效率都很重要。`float32`通常是一个很好的折中，但对于需要高精度的任务，你可能需要`float64`。

你可以在创建张量时指定数据类型：

```
float_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float32)

print("Float Tensor:", float_tensor.dtype)

int_tensor = torch.tensor([1, 2, 3], dtype=torch.int64)

print("Int Tensor:", int_tensor.dtype)
```

你也可以使用`.to()`或`.type()`更改现有张量的数据类型：

```
int_tensor = int_tensor.float() # 转换为 float32

print(int_tensor.dtype)

int_tensor = int_tensor.type(torch.int64) # 转换为 int64

print(int_tensor.dtype)
```

#### 基本操作：释放张量威力

张量支持广泛的操作，从基本算术到复杂的矩阵操作。以下是一些示例：

```
a = torch.tensor([1, 2, 3])

b = torch.tensor([4, 5, 6])

# 加法

c = a + b

print("Addition:", c)

# 减法

d = b - a

print("Subtraction:", d)

# 逐元素乘法

e = a * b

print("Element-wise Multiplication:", e)

# 标量乘法

f = a * 3

print("Scalar Multiplication:", f)

# 矩阵乘法

matrix1 = torch.tensor([[1, 2], [3, 4]])

matrix2 = torch.tensor([[5, 6], [7, 8]])

matrix_product = torch.matmul(matrix1, matrix2)

print("Matrix Multiplication:\n", matrix_product)
```

这些只是几个例子；PyTorch 提供了庞大的张量操作库，涵盖从重塑和转置到高级线性代数的所有内容。

**个人见解：** 我记得最初对 PyTorch 中数量庞大的张量操作感到困惑。但我很快认识到，理解基础知识并查阅文档是关键。不要害怕尝试和实验！你越是玩转张量，就会越得心应手。

**专家点评：张量视图 vs. 副本**

要注意创建张量视图的操作与创建副本的操作之间的区别。视图与原始张量共享相同的底层数据，因此修改视图也会修改原始张量。切片和重塑等操作通常会创建视图。另一方面，副本会创建具有自己数据的新张量。理解这一区别对于避免意外行为和优化内存使用至关重要。始终查阅 PyTorch 文档以了解某个操作是创建视图还是副本。

#### 总结

张量是 PyTorch 的基本构建块。通过理解如何创建它们、选择合适的数据类型以及执行基本操作，你已经为掌握 PyTorch 进行数据科学奠定了良好基础。在下一节中，我们将了解如何将这些张量移动到 GPU 以释放它们的全部潜力。

#### 将张量移至 GPU：CUDA 及其优势

好了，你已经创建了张量，了解了它们的数据类型，并执行了一些基本操作。现在到了真正释放 PyTorch 潜力的时刻：将这些张量移动到 GPU！将你的 GPU 视为一种专用加速器，专为深度学习核心的矩阵运算而设计。将计算卸载到 GPU 可以带来显著的速度提升，尤其是在训练复杂模型时。

##### CUDA：GPU 加速的关键

要利用你的 NVIDIA GPU，你需要 CUDA（统一计算设备架构），NVIDIA 的并行计算平台和编程模型。CUDA 允许 PyTorch 利用 GPU 强大的并行处理能力。没有 CUDA，PyTorch 只能使用 CPU，而对于大多数深度学习任务来说，CPU 要慢得多。

##### 检查 CUDA 可用性

在开始移动张量之前，让我们确认 CUDA 是否可用。使用以下代码：

```
import torch

if torch.cuda.is_available():

    device = torch.device('cuda')          # 使用 GPU

    print("CUDA is available!  Training on GPU...")

    print("GPU Device Name:", torch.cuda.get_device_name(0))  # 获取 GPU 名称

else:

    device = torch.device('cpu')           # 使用 CPU

    print("CUDA is NOT available.  Training on CPU...")
```

这段代码检查 CUDA 是否可用，如果是，则创建一个代表 GPU 的`torch.device`对象。如果 CUDA 不可用，则创建一个代表 CPU 的`torch.device`对象。我们将使用这个设备对象来移动我们的张量。

##### 将张量移至 GPU

将张量移动到 GPU 出奇地简单。只需使用`.to()`方法：

```
# 在 CPU 上创建张量

my_tensor = torch.tensor([1.0, 2.0, 3.0])

print("Tensor Device (Before):", my_tensor.device)

# 将张量移至 GPU（如果可用）

my_tensor = my_tensor.to(device)

print("Tensor Device (After):", my_tensor.device)

print("Tensor Data Type:", my_tensor.dtype)
```

`my_tensor.device`属性现在将显示`cuda:0`（或类似内容），表明张量存储在你的 GPU 上。如果 CUDA 不可用，它将保持为`cpu`。

**重要提示：** 在对张量执行操作时，操作中涉及的所有张量必须在同一设备上（要么都在 CPU 上，要么都在 GPU 上）。尝试将 CPU 张量与 GPU 张量相加会导致错误。

##### GPU 加速为何重要


 
CPU 与 GPU 训练之间的性能差异可能非常显著。考虑在一个类似 CIFAR-10 的数据集上训练一个中等规模的卷积神经网络。在 CPU 上，每个训练轮次（对整个数据集的一次完整遍历）可能需要数分钟，甚至数小时。而在现代 GPU 上，同样的轮次可能只需几秒钟。这种加速让你能够更快地实验、尝试不同的架构，最终构建出更好的模型。

#### 专家点评：内存管理

虽然 GPU 提供了巨大的速度优势，但它们的内存也是有限的。如果你要处理非常大的数据集或复杂的模型，可能会耗尽 GPU 内存。在这种情况下，你需要优化代码以减少内存消耗。技术包括：

* 减小批次大小：使用较小的批次进行训练需要更少的 GPU 内存。
* 使用混合精度训练：使用 `float16`（半精度）可以显著减少内存使用量。PyTorch 支持自动混合精度（AMP）来简化这一过程。
* 卸载模型参数：将模型的部分移动到 CPU 上，当它们不活跃使用时，可以释放 GPU 内存。

**个人见解：** 我曾经花了数天时间试图在内存不足的 GPU 上训练一个大型语言模型。最终我意识到需要减小批次大小并实现混合精度训练。这些努力得到了回报——我成功训练了模型，尽管对代码做了一些调整。这次经历让我明白了理解 GPU 内存限制的重要性。

#### 实用示例：移动数据和模型

需要移动到 GPU 的不仅仅是张量；你的模型本身也需要驻留在 GPU 上以实现高效训练。下面是一个完整的示例：

```python
import torch
import torch.nn as nn

# Define a simple model
class SimpleModel(nn.Module):
    def __init__(self):
        super(SimpleModel, self).__init__()
        self.linear = nn.Linear(10, 5)  # Input size 10, output size 5

    def forward(self, x):
        return self.linear(x)

# Check CUDA availability
if torch.cuda.is_available():
    device = torch.device('cuda')
    print("CUDA is available! Training on GPU...")
else:
    device = torch.device('cpu')
    print("CUDA is NOT available. Training on CPU...")

# Instantiate the model
model = SimpleModel()

# Move the model to the GPU
model.to(device)

# Create some sample input data
input_data = torch.randn(1, 10)  # Batch size 1, input size 10

# Move the input data to the GPU
input_data = input_data.to(device)

# Perform a forward pass
output = model(input_data)
print("Output:", output)
print("Output Device:", output.device)
```

这段代码演示了如何将模型和输入数据都移动到 GPU 上。输出张量也将驻留在 GPU 上。

## 结论

将张量和模型移动到 GPU 是释放 PyTorch 全部潜力的关键一步。通过理解 CUDA 以及如何使用 `.to()` 方法，你可以显著加速训练过程，并构建更复杂、更强大的模型。只是要记得明智地管理你的 GPU 内存！在下一章中，我们将更深入地探讨张量运算和自动微分。

# 第二章：张量运算与数据操作

欢迎回来！既然你已经能够熟练地创建张量并将它们移动到 GPU 上，现在是时候学习如何有效地运用它们了。把这一章看作扩展你的工具箱：你将学习如何选择特定元素、改变它们的形状、执行数学运算，以及为模型训练准备数据。掌握这些技能对于任何使用 PyTorch 的数据科学家来说都至关重要。

## 2.1 张量的索引、切片和重塑：精确控制

想象你是一位雕塑家，正在处理一块黏土。在创作你的杰作之前，你需要能够精确控制材料的形状和形态。在 PyTorch 中，张量就是你的黏土，而索引、切片和重塑就是你用来塑造它们的工具。掌握这些技术能让你获得精细的控制力，以操作数据并为模型做好准备。让我们来探索如何运用这些强大的工具。

### 索引：精确定位单个元素

索引允许你访问张量中的单个元素，就像访问 Python 列表或 NumPy 数组中的元素一样。本质上，你是在使用坐标来精确定位你想要检索或修改的值的确切位置。

考虑这个例子：

```python
import torch

# Create a 1D tensor
tensor_1d = torch.tensor([10, 20, 30, 40, 50])
print("Original 1D Tensor:", tensor_1d)

# Access the first element (index 0)
first_element = tensor_1d[0]
print("First Element:", first_element)

# Access the last element (index -1)
last_element = tensor_1d[-1]
print("Last Element:", last_element)
```

注意这熟悉的语法。PyTorch 中的索引与 Python 列表和 NumPy 数组中的索引方式相同。你可以使用正索引从张量的开头访问元素，或使用负索引从末尾访问元素。

现在，让我们来看一个二维张量：

```python
# Create a 2D tensor
tensor_2d = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("Original 2D Tensor:\n", tensor_2d)

# Access the element at row 1, column 2
element = tensor_2d[1, 2]
print("Element at (1, 2):", element)
```

在二维张量（矩阵）中，你需要使用两个索引：行索引和列索引。第一个索引指定行，第二个索引指定列。记住，两个维度的索引都是从 0 开始的。

### 切片：轻松提取子张量

切片将索引更进一步，允许你基于索引范围提取整个子张量（原始张量的部分）。这对于选择特定的特征或数据子集来说非常宝贵。

下面是切片的工作方式：

```python
# Create a 1D tensor
tensor_1d = torch.tensor([10, 20, 30, 40, 50, 60, 70])
print("Original 1D Tensor:", tensor_1d)

# Slice from index 2 to 5 (exclusive)
sliced_tensor = tensor_1d[2:5]
print("Sliced Tensor (2:5):", sliced_tensor)

# Slice from the beginning to index 3 (exclusive)
sliced_tensor = tensor_1d[:3]
print("Sliced Tensor (:3):", sliced_tensor)

# Slice from index 4 to the end
sliced_tensor = tensor_1d[4:]
print("Sliced Tensor (4:):", sliced_tensor)

# Slice with a step of 2
sliced_tensor = tensor_1d[::2]
print("Sliced Tensor (::2):", sliced_tensor) # Every other element
```

语法 `[start:end:step]` 定义了切片。`start` 是起始索引（包含），`end` 是结束索引（不包含），`step` 是元素之间的增量。你可以省略 `start` 或 `end` 来从开头切片或切片到末尾。

让我们将切片应用于二维张量：

```python
# Create a 2D tensor
tensor_2d = torch.tensor([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]])
print("Original 2D Tensor:\n", tensor_2d)

# Slice rows 0 and 1, and columns 1 and 2
sliced_tensor = tensor_2d[0:2, 1:3]
print("Sliced Tensor (2D):\n", sliced_tensor)
```

对二维张量进行切片需要为行和列两个维度都指定切片。

**重要提示：切片创建视图**

需要记住的一个关键点是，切片创建的是原始张量的视图，而不是副本。这意味着如果你修改了切片，也会同时修改原始张量。如果你不注意，这可能会成为 subtle bugs 的来源。

例如：

```python
tensor = torch.arange(10)
sliced = tensor[2:5]

print("Original Tensor:", tensor)
print("Sliced Tensor:", sliced)

sliced[0] = 100  # Modify the first element of the slice

print("Original Tensor (after slice modification):", tensor)
print("Sliced Tensor (after slice modification):", sliced)
```

看到修改 `sliced[0]` 如何也改变了原始张量中的值了吗？如果你想创建切片的副本，请使用 `.clone()` 方法：

```python
tensor = torch.arange(10)
sliced = tensor[2:5].clone() # Create a copy!
sliced[0] = 100 # Change only the slice

print("Original Tensor (after slice modification):", tensor)
```


 
 ```python
print("Sliced Tensor (after slice modification):", sliced)
```

现在，修改 `sliced[0]` 不会影响原始张量。

### 重塑：转换张量维度

重塑允许你改变张量的形状，而不改变其底层数据。这对于为神经网络中的不同层准备数据至关重要，因为这些层通常需要特定的输入形状。

让我们来看一些重塑的示例：

```python
# 创建一个张量
tensor = torch.arange(12)  # 包含从 0 到 11 的值的张量
print("Original Tensor:", tensor)
print("Original Shape:", tensor.shape)

# 重塑为 3x4 矩阵
reshaped_tensor = tensor.reshape((3, 4))
print("Reshaped Tensor (3x4):\n", reshaped_tensor)
print("Reshaped Shape:", reshaped_tensor.shape)
```

`.reshape()` 方法接受一个指定新形状的元组。重塑后张量中的元素总数必须保持不变。

一个实用的技巧是在新形状中使用 `-1` 作为其中一个维度。这告诉 PyTorch 根据其他维度和元素总数自动推断该维度的大小：

```python
reshaped_tensor = tensor.reshape((-1, 2))  # 推断行数，已知有 2 列
print("Reshaped Tensor (-1,2):\n", reshaped_tensor)
```

PyTorch 会计算出为了保持原始元素数量（12），行数应该是 6。

你也可以使用 `.flatten()` 方法将张量展平（转换为 1D 张量）：

```python
flattened_tensor = tensor.flatten()
print("Flattened Tensor:", flattened_tensor)
print("Flattened Shape:", flattened_tensor.shape)
```

#### 专家点评：连续内存与 `.contiguous()`

当你执行某些操作如 `transpose()` 或复杂的切片时，结果张量可能不会存储在连续的内存中。这可能导致某些操作的性能问题。如果你遇到此类问题，请对张量调用 `.contiguous()` 以确保数据存储在连续内存中。

**个人见解：** 我记得曾经花了数小时调试代码中的性能瓶颈，最终发现问题竟是由于非连续张量导致的。调用 `.contiguous()` 立即解决了问题。在处理复杂的张量操作时，检查连续性是一个好习惯。

#### 总结

索引、切片和重塑是任何 PyTorch 用户的基本技能。它们让你能够精确控制张量的形状和内容，为广泛的机器学习任务做好准备。记住切片的细微差别（视图与副本）以及可能需要 `.contiguous()` 的情况。有了这些工具，你已经准备好应对未来的数据操作挑战。

## 2.2 张量运算与广播：数学的语言

除了基本操作之外，当你开始执行数学运算时，张量才真正焕发生机。将张量视为"加强版"的数字——能够进行加、减、乘等运算，而且具备使深度学习成为可能的速度和效率。本节深入探讨张量运算和迷人的广播概念，它允许你在不同形状的张量上执行操作。

### 基本运算：基础

PyTorch 为张量提供了一套完整的算术运算，与你已经熟悉的数学运算相对应。这些运算是逐元素进行的，意味着张量的对应元素被组合以产生结果。

让我们从一些示例开始：

```python
import torch

a = torch.tensor([1, 2, 3])
b = torch.tensor([4, 5, 6])

# 加法
c = a + b
print("Addition:", c)

# 减法
d = b - a
print("Subtraction:", d)

# 逐元素乘法
e = a * b
print("Element-wise Multiplication:", e)

# 逐元素除法
f = b / a
print("Element-wise Division:", f)

# 幂运算
g = a ** 2
print("Exponentiation:", g)
```

这些运算很直观，结果正是你对基本算术的预期。然而，这些操作的一个关键要求是参与运算的张量必须具有兼容的形状。最简单的情况下，它们应该具有相同的形状。

### 当形状不同时会发生什么？进入广播！

这就是广播的用武之地。广播是一种强大的机制，允许 PyTorch 在一定条件下对不同形状的张量执行算术运算。它消除了手动重塑张量以使其兼容的需要。

广播的核心思想是 PyTorch 自动"扩展"较小的张量以匹配较大张量的形状，而无需实际复制数据。这种扩展是虚拟进行的，节省内存并提高性能。

让我们用一些示例来说明广播：

* **广播标量：**

```python
a = torch.tensor([1, 2, 3])    # 形状 (3,)
scalar = 2

# 将标量广播到张量
c = a + scalar
print("Broadcasting a Scalar:", c)
```

在这种情况下，标量 `2` 被广播以匹配张量 `a` 的形状。就好像 PyTorch 创建了一个虚拟张量 `[2, 2, 2]` 并将其加到 `a` 上。

* **广播 1D 张量：**

```python
d = torch.tensor([[1, 2, 3], [4, 5, 6]])  # 形状 (2, 3)
b = torch.tensor([10, 20, 30])             # 形状 (3,)

# 将 1D 张量广播到 2D 张量
e = d + b
print("Broadcasting a 1D Tensor:\n", e)
```

这里，1D 张量 `b` 被广播以匹配 2D 张量 `d` 的形状。PyTorch 有效地沿第一个维度复制 `b`，创建一个虚拟张量 `[[10, 20, 30], [10, 20, 30]]` 并将其加到 `d` 上。

### 广播的规则

虽然广播很方便，但理解其规则至关重要：

1. 每个张量必须至少有一个维度。
2. 当从尾部维度开始遍历张量维度时，维度大小必须相等、其中一个为 1，或者其中一个张量没有该维度（例如，标量）。

让我们分解一下。从右到左对齐张量形状。对于每个维度，大小必须相等、其中一个必须为 1，或者其中一个张量没有该维度。

例如：

* `(2, 3) + (3,)` 是兼容的，因为尾部维度都是 3，且第一个张量在第一维度的大小为 2，这是允许的，因为第二个张量没有第一维度。
* `(2, 3) + (2, 1)` 是兼容的，因为第一维度大小相等（2），且第二个张量的尾部维度为 1。
* `(2, 3) + (1, 3)` 是兼容的，因为尾部维度大小相等（3），且第一个张量的第一维度为 1。

如果这些规则未满足，PyTorch 将报错。

#### 专家点评：广播与内存效率

广播不仅方便，而且内存高效。由于扩展是虚拟进行的，PyTorch 实际上不会在内存中创建更大的张量。这在处理大型数据集时至关重要。然而，请注意，虽然广播节省内存，但计算仍然按照张量具有相同形状的方式进行。因此，广播的性能优势主要来自避免内存分配，而非减少操作数量。

**个人见解：** 我最初觉得广播规则有些令人困惑，但我意识到可视化扩展过程帮助我理解了它们。画出张量并想象 PyTorch 如何虚拟复制较小的张量以匹配较大张量的形状。这种视觉表示可以使广播规则清晰得多。

#### 常见的广播用例

广播在深度学习中被广泛使用，特别是在：

* 向卷积层中的每个特征图添加偏置项。
* 从数据集中的每个数据点减去均值。
* 通过除以标准差来归一化数据。

这些只是几个示例；广播是一种多功能工具，可以简化许多常见的数据操作任务。


 
总结

张量运算和广播机制是在 PyTorch 中进行数学运算的基础。掌握这些技术后，你可以高效地操作数据，为深度学习中的复杂计算做好准备。记住广播的规则，并可视化扩展过程以避免错误。有了这些工具，你就能够充分应对构建和训练神经网络过程中的数学挑战。

## 2.3 PyTorch 线性代数运算：为模型提供动力

如果说张量是深度学习的数字，那么线性代数就是它的语法。许多机器学习算法，尤其是神经网络，都建立在基本的线性代数运算之上。从矩阵乘法到特征值分解，这些运算是使模型能够学习复杂模式并做出准确预测的基石。本节将深入探讨 PyTorch 提供的基本线性代数工具，展示它们如何在幕后为模型提供动力。

### 矩阵乘法：神经网络的核心

矩阵乘法可能是深度学习中最基本的线性代数运算。它是线性层（也称为全连接层）中执行的核心运算，用于将数据从一种表示转换为另一种表示。理解矩阵乘法对于理解神经网络如何学习至关重要。

以下是在 PyTorch 中进行矩阵乘法的方法：

```
import torch

# Create two matrices
matrix1 = torch.tensor([[1, 2], [3, 4]])  # Shape (2, 2)
matrix2 = torch.tensor([[5, 6], [7, 8]])  # Shape (2, 2)

# Perform matrix multiplication using torch.matmul()
matrix_product = torch.matmul(matrix1, matrix2)
print("Matrix Multiplication:\n", matrix_product)

# You can also use the @ operator (syntactic sugar)
matrix_product_alt = matrix1 @ matrix2
print("Matrix Multiplication (using @):\n", matrix_product_alt)
```

`torch.matmul()`（或 `@` 运算符，它是 `torch.matmul()` 的语法糖）执行矩阵乘法。矩阵的维度必须兼容：第一个矩阵的列数必须等于第二个矩阵的行数。结果矩阵将具有第一个矩阵的行数和第二个矩阵的列数。

为什么矩阵乘法如此重要？考虑神经网络中的一个简单线性层：

```
output = input @ weights + bias
```

这里，`input` 是表示输入数据的矩阵，`weights` 是可学习参数的矩阵（层的权重），`bias` 是可学习参数的向量（层的偏置）。矩阵乘法将输入数据与权重结合，产生新的表示，然后通过偏置进行偏移。这个简单的运算构成了更复杂神经网络架构的基础。

### 转置：翻转维度

矩阵的转置是通过交换其行和列来获得的。这个运算用于各种线性代数计算中，包括计算矩阵的逆和执行奇异值分解。

以下是在 PyTorch 中转置张量的方法：

```
# Create a matrix
matrix = torch.tensor([[1, 2, 3], [4, 5, 6]]) # Shape (2, 3)

# Transpose the matrix
transposed_matrix = matrix.T  # Or torch.transpose(matrix, 0, 1)
print("Original Matrix:\n", matrix)
print("Transposed Matrix:\n", transposed_matrix)
```

`.T` 属性（或 `torch.transpose()`）返回矩阵的转置。注意行如何变成列，反之亦然。

#### 专家点评：维度兼容性的重要性

PyTorch 中常见的错误来源之一是维度不兼容。许多线性代数运算要求张量具有特定的维度。例如，矩阵乘法要求第一个矩阵的列数与第二个矩阵的行数匹配。在执行线性代数运算之前，务必仔细检查张量的维度。使用 `tensor.shape` 来检查张量的形状，确保它们兼容。看似微小的维度不匹配可能导致令人困惑的错误。

#### 其他基本运算（简要概述）

PyTorch 提供了广泛的其他线性代数运算，包括：

*   **行列式**：一个标量值，提供关于方阵性质的信息。
*   **逆矩阵**：一个矩阵，与原矩阵相乘后得到单位矩阵。
*   **特征值分解**：将矩阵分解为其特征值和特征向量，揭示关于矩阵结构的重要信息。
*   **奇异值分解（SVD）**：将矩阵分解为奇异值和奇异向量，用于各种应用，包括降维和推荐系统。

虽然这里不会深入探讨每种运算的细节，但重要的是要知道 PyTorch 提供了这些工具用于高级线性代数计算。`torch.linalg` 子模块包含更全面的选项。

#### 个人见解

当我刚开始使用 PyTorch 时，我低估了理解线性代数的重要性。但我很快意识到，扎实掌握这些概念对于构建和理解复杂的机器学习模型至关重要。不要害怕复习你的线性代数基础知识！

#### 关于行列式和逆矩阵的简要说明

计算行列式和逆矩阵要求矩阵是方阵（行数和列数相同）。为了教学目的，我们展示如何计算 2x2 矩阵的情况。更大的矩阵行列式和逆矩阵计算更为复杂，通常使用 `torch.linalg` 处理，它还支持这些运算的 GPU 加速。

为了教学目的，我们来回顾一下 2x2 情况下行列式和逆矩阵的计算。

```
# Determinant (for 2x2 matrix)
matrix1 = torch.tensor([[1, 2], [3, 4]])
determinant = matrix1[0,0] * matrix1[1,1] - matrix1[0,1] * matrix1[1,0]
print("Determinant:", determinant)

# Inverse (for 2x2 matrix)
inverse_matrix = torch.tensor([[matrix1[1,1], -matrix1[0,1]],[-matrix1[1,0], matrix1[0,0]]]) / determinant
print("Inverse Matrix\n", inverse_matrix)
```

请记住，这些计算是说明性的。对于实际应用，使用 `torch.linalg` 模块获得更健壮和通用的解决方案，尤其是在矩阵规模增大时。

#### 总结

线性代数是深度学习所使用的语言。通过在 PyTorch 中掌握这些运算，你获得了构建、理解和操纵正在改变世界的模型的能力。从矩阵乘法到特征值分解，这些工具是现代机器学习建立的基础。所以，拥抱线性代数的力量，释放 PyTorch 的全部潜力！

## 2.4 使用张量进行数据加载和预处理：为训练做准备

你可能拥有世界上最复杂的神经网络架构，但如果你的数据准备不当，你的模型将难以学到任何有意义的东西。数据加载和预处理是任何机器学习项目中经常被忽视但绝对关键的第一步。把它想象成准备美食佳肴的食材：即使是最优秀的厨师也无法用不新鲜或准备不当的食材创造出杰作。本节将探讨如何加载数据，将其转换为张量格式，并进行预处理以确保最佳的模型性能。

### Dataset 类：你的数据源接口

PyTorch 提供了 `Dataset` 类作为加载数据的基础。`Dataset` 对象封装了你的数据源（例如，CSV 文件、图像目录），并提供了一种访问单个数据点的方式。

要创建自定义数据集，你需要继承 `Dataset` 类并实现两个方法：

*   `__len__`：返回数据集中数据点的总数。


 
 `__getitem__`：返回给定索引处的数据点。

下面是一个示例：

```python
import torch

from torch.utils.data import Dataset

# Create a custom dataset
class MyDataset(Dataset):
    def __init__(self, data, labels):
        # Ensure the data is a tensor, if not, convert it to one
        self.data = torch.tensor(data, dtype=torch.float32)
        self.labels = torch.tensor(labels, dtype=torch.long)

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.labels[idx]
```

`__init__`方法初始化数据集。在这个示例中，我们假设`data`和`labels`是 NumPy 数组或类似结构的列表。我们将它们转换为 PyTorch 张量，并将其存储为`MyDataset`对象的属性。这一部分至关重要：尽早将数据转换为张量可以简化后续流程。`torch.float32`是数值数据的一个良好默认值，`torch.long`通常用于标签。

`__len__`方法简单地返回数据集中的数据点数量。

`__getitem__`方法返回给定索引处的数据点。在这个示例中，它返回一个包含数据和标签的元组。

### DataLoader 类：批处理与打乱

`DataLoader`类提供了一种便捷的方式，以批量的形式遍历数据集、打乱数据并进行并行加载。它以`Dataset`对象作为输入，并提供数据批次的流。

以下是如何使用`DataLoader`：

```python
from torch.utils.data import DataLoader

# Sample data (replace with your actual data)
data = [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]]
labels = [0, 1, 0, 1] # Example labels for classification

# Create a dataset
dataset = MyDataset(data, labels)

# Create a dataloader (for batching and shuffling)
dataloader = DataLoader(dataset, batch_size=2, shuffle=True) #Shuffle is useful to start with but not needed for test/validation

# Iterate over the dataloader
for batch in dataloader:
    inputs, labels = batch
    print("Input Batch:\n", inputs)
    print("Label Batch:", labels)
```

`batch_size`参数指定每个批次中的数据点数量。`shuffle`参数指定是否在每个 epoch 开始时打乱数据。在训练期间打乱数据通常是个好主意，可以防止模型学习到数据的顺序。

#### 专家点评：自定义数据加载

虽然`Dataset`和`DataLoader`类提供了数据加载的通用框架，但你通常需要根据具体需求对它们进行自定义。例如，你可能需要从特定文件格式加载数据、执行复杂的数据转换，或处理缺失值。PyTorch 为自定义数据加载流程提供了极大的灵活性。不要犹豫，去创建高度专门化的`Dataset`类，以适应你数据的独特特征。

#### 数据预处理：为最佳性能转换数据

数据预处理涉及转换数据，使其更适合训练。常见的预处理技术包括：

*   **归一化（Normalization）**：将数据缩放到特定范围（例如`[0, 1]`或`[-1, 1]`）。
*   **标准化（Standardization）**：将数据缩放为均值为零、方差为一。
*   **数据增强（Data Augmentation）**：通过对现有数据应用随机变换来创建新的数据点（例如，旋转、裁剪或翻转图像）。

这些技术可以提高模型性能、减少训练时间并防止过拟合。

### TorchVision Transforms：图像预处理的强大工具

如果你正在处理图像数据，`torchvision.transforms`模块提供了一种便捷的方式来执行常见的图像预处理任务。

下面是一个示例：

```python
import torchvision.transforms as transforms

# Define a transform
transform = transforms.Compose([
    transforms.Resize((224, 224)),         # Resize images to  rim 224x224
    transforms.ToTensor(),                 # Convert images to tensors
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))  # Normalize the pixel values
])
```

`transforms.Compose`类允许你将多个变换串联在一起。在这个示例中，我们首先将图像大小调整为`224x224`像素，然后将其转换为张量，最后将像素值归一化为均值为零、方差为一。

要将变换应用到数据集，你可以将其作为参数传递给`Dataset`构造函数：

```python
from torchvision.datasets import ImageFolder

# Load the data with the specified transformation
dataset = ImageFolder(root='path/to/your/images', transform=transform)
```

**个人见解**：我曾经花了数周时间用未归一化的数据训练模型。模型表现不佳，且收敛时间很长。在对数据进行归一化后，模型的性能大幅提升，训练时间也显著缩短。这次经历让我深刻认识到数据预处理的重要性。

#### 总结

数据加载和预处理是任何机器学习项目中至关重要的步骤。通过掌握`Dataset`和`DataLoader`类，并理解常见的预处理技术，你可以确保数据为训练做好充分准备。记住要根据具体需求自定义数据加载流程，并尝试不同的预处理技术以优化模型性能。有了精心准备的数据，你就可以构建和训练强大的模型了。

## 2.5 保存和加载张量：持久化是关键

想象一下，你花了数小时甚至数天训练一个复杂的神经网络。你精心调整了超参数，处理了数据，最终取得了出色的性能。现在，想象一下因为你忘记保存模型而失去了所有辛勤工作！保存和加载张量（包括模型参数）不仅是一种良好的实践；它是任何机器学习工作流中绝对必不可少的一部分。它允许你持久化进度、从检查点恢复训练、将模型部署到生产环境，并与他人分享你的工作。可以将其视为备份你珍贵的创作，确保它们安全无虞，并在需要时随时可用。

### `torch.save()`函数：保存你的张量

PyTorch 提供了`torch.save()`函数，用于将张量（和其他 Python 对象）保存到磁盘。该函数将对象序列化并写入文件。

以下是如何使用`torch.save()`：

```python
import torch

# Create a tensor
my_tensor = torch.tensor([1, 2, 3, 4, 5])

# Save the tensor to a file
torch.save(my_tensor, 'my_tensor.pt')  # Or 'my_tensor.pth'
```

`torch.save()`的第一个参数是要保存的对象（在本例中是一个张量），第二个参数是要保存到的文件路径。文件扩展名`.pt`（或`.pth`）通常用于 PyTorch 文件，但你可以选择任何你喜欢的扩展名。

你也可以保存更复杂的对象，例如包含多个张量的字典：

```python
# Create a dictionary of tensors
my_dict = {'tensor1': torch.tensor([1, 2, 3]), 'tensor2': torch.tensor([4, 5, 6])}

# Save the dictionary to a file
torch.save(my_dict, 'my_tensors.pt')
```

### `torch.load()`函数：检索你的张量

要从文件中加载张量（或其他对象），请使用`torch.load()`函数：

```python
# Load the tensor from the file
loaded_tensor = torch.load('my_tensor.pt')
print("Loaded Tensor:", loaded_tensor)

# Load the dictionary from the file
loaded_dict = torch.load('my_tensors.pt')
print("Loaded Dictionary:", loaded_dict)
```

`torch.load()`函数从文件中读取序列化的对象，并将其反序列化为 Python 对象。

### 保存和加载模型参数：检查点保存进度

保存和加载张量最常见的用例之一是保存和加载神经网络的参数。这允许你在训练期间检查点保存进度、从特定点恢复训练，并将训练好的模型部署到生产环境。

要保存模型的参数，请使用`model.state_dict()`方法：

```python
import torch
import torch.nn as nn
```


 
 # 定义一个简单的模型

```python
class SimpleModel(nn.Module):

    def __init__(self):
        super(SimpleModel, self).__init__()
        self.linear = nn.Linear(10, 5)

    def forward(self, x):
        return self.linear(x)
```

#### 实例化模型

```python
model = SimpleModel()
```

#### 保存模型的状态字典

```python
torch.save(model.state_dict(), 'my_model.pth')
```

`model.state_dict()`方法返回一个包含模型所有可学习参数的字典。要加载参数，请使用`model.load_state_dict()`方法：

#### 创建模型的新实例

```python
new_model = SimpleModel()
```

#### 加载模型的状态字典

```python
new_model.load_state_dict(torch.load('my_modelazor.pth'))
```

#### 将模型设置为评估模式

```python
new_model.eval()  # 推理时非常重要！
```

**重要提示**：加载模型参数时，需要先创建模型的新实例，然后再加载参数。此外，加载参数后记得调用`model.eval()`将模型设置为评估模式。这一点很重要，因为某些层（例如，dropout 层、批归一化层）在训练和评估期间的行为不同。

#### 专家点评：安全注意事项

从不可信来源加载数据时，请注意潜在的安全风险。对不可信来源的对象进行反序列化可能会执行任意代码。为了降低这种风险，请使用`map_location`参数传递给`torch.load()`，将数据加载到安全的环境中：

```python
# 将张量加载到 CPU 上，无论它是在哪个设备上保存的
loaded_tensor = torch.load('my_tensor.pt', map_location=torch.device('cpu'))
```

**个人见解**：我曾经遇到过这样的情况，需要将一个在高性能 GPU 上训练的模型加载到仅支持 CPU 的机器上。我忘记了使用`map_location`参数，结果加载过程失败了。使用`map_location`立即解决了这个问题。这次经历让我认识到，在保存和加载张量时，注意设备兼容性的重要性。

#### 关于保存整个模型的说明

虽然你可以使用`torch.save(model, 'my_model.pt')`保存整个模型对象，但通常建议只保存模型的状态字典。保存整个模型对象可能可移植性较差，并且如果模型类在未来发生变化，可能会引入兼容性问题。保存状态字典提供了更健壮、更灵活的方法。

#### 总结

保存和加载张量是任何 PyTorch 用户必备的技能。通过掌握`torch.save()`和`torch.load()`函数，并了解如何保存和加载模型参数，你可以确保你的辛勤工作得以保留，并且你的模型可以随时部署和共享。请记住注意安全事项，并只保存模型的状态字典以获得最大的可移植性。掌握了这些技术，你就能够很好地管理 PyTorch 作品的持久化。

# 第 3 章：自动微分和反向传播

欢迎来到幕后的魔法世界！虽然构建和操作张量至关重要，但 PyTorch 的真正威力在于其自动计算梯度和执行反向传播的能力。这些机制使神经网络能够从数据中学习，调整其参数以提高性能。将自动微分视为驱动学习过程的引擎，将反向传播视为引导引擎朝着正确方向前进的算法。本章将揭开这些概念的神秘面纱，并向你展示如何驾驭它们的力量。

## 3.1 理解 Autograd：计算图

你即将窥探幕后，看看 PyTorch 真正运转的核心！虽然处理张量至关重要，但深度学习的魔力源于 PyTorch 自动计算梯度的能力——这是优化神经网络的关键。这一切的核心是计算图，这个概念听起来可能令人生畏，但 surprisingly elegant and powerful。把它想象成 meticulously recorded history of every tensor operation，让 PyTorch 能够追溯其步骤并计算训练模型所需的导数。

### 什么是计算图？

计算图是一个有向无环图（DAG），表示对张量执行的一系列操作。让我们分解一下：

- **有向**：图中的边有方向，表示数据流和依赖关系。
- **无环**：图中没有环；你不能从一个节点出发，沿着边返回到同一个节点。这对于高效的梯度计算至关重要。
- **图**：它是节点和边的集合，表示张量和对它们执行的操作。

图中的每个节点代表一个张量。每条边代表将一个或多个张量转换为另一个张量的操作。图展示了张量之间的关系以及创建它们的操作。

### 构建图：`requires_grad=True`

计算图不会为每个张量操作自动构建。它只为涉及具有`requires_grad=True`属性的张量的操作构建。这告诉 PyTorch："嘿，我稍后需要计算关于这个张量的梯度，所以请跟踪它是如何被转换的。"

考虑这个例子：

```python
import torch

# 创建需要计算梯度的张量
x = torch.tensor(2.0, requires_grad=True)

# 执行一些操作
y = x + 2
z = y * y

print(x)
print(y)
print(z)
```

当你用`requires_grad=True`创建`x`时，PyTorch 开始构建计算图。操作`y = x + 2`和`z = y * y`作为节点添加到图中，边将它们与涉及的张量连接起来。如果`x`上没有`requires_grad=True`，这一切都不会发生！

### 可视化图（概念上）

虽然你无法直接在 PyTorch 中看到计算图（没有专门工具的情况下），但在概念上可视化它是有帮助的。想象它像这样：

```
x (requires_grad=True)
|
+  (operation: + 2)
|
y
|
*  (operation: * y)
|
z
```

每个箭头代表一个操作，节点代表涉及的张量。这个图捕捉了张量和操作之间的依赖关系。

### 图如何启用 Autograd

计算图的威力在于其启用自动微分（autograd）的能力。Autograd 是自动计算函数导数（梯度）的过程。PyTorch 使用计算图和微积分中的链式法则来执行 autograd。

当你在一个张量上调用`.backward()`时，PyTorch 从该张量开始反向遍历计算图。在每个节点，它应用链式法则计算输出关于输入的导数。然后这些导数存储在具有`requires_grad=True`的张量的`.grad`属性中。

### 计算梯度：`.backward()`

要计算我们例子中的梯度，我们在最终张量`z`上调用`.backward()`：

```python
import torch

# 创建需要计算梯度的张量
x = torch.tensor(2.0, requires_grad=True)

# 执行一些操作
y = x + 2
z = y * y

# 计算梯度
z.backward()

# 访问 x 的梯度
print("Gradient of x:", x.grad)  # Output: Gradient of x: 8.0
```

调用`z.backward()`触发 autograd 过程。PyTorch 从`z`开始，通过计算图反向工作，计算`z`关于`y`的导数和`y`关于`x`的导数。最后，它将`x`的梯度存储在`x.grad`中。

#### 专家点评：原地操作与计算图


 
在 PyTorch 中使用就地操作（直接修改张量而非创建新张量的操作）时务必非常小心。就地操作会破坏计算图，导致梯度计算不正确。如果你尝试对需要梯度计算的张量使用就地操作，PyTorch 通常会发出警告。在处理 `requires_grad=True` 的张量时，应尽可能避免就地操作。实际上，以**下划线**结尾的操作通常是就地操作，因此要避免使用这些操作。

个人见解：我曾因就地操作和计算图的问题吃过苦头。当时我在调试一个神经网络，花了好几个小时试图找出梯度不正确的原因。结果发现，我使用了一个就地操作来修改张量，这破坏了计算图。改用非就地操作后，问题立即得到了解决。

#### 总结：图的力量

计算图是 PyTorch 自动微分能力的**核心**。通过理解图是如何构建的以及 autograd 如何工作，你可以利用 PyTorch 的强大功能来训练复杂的神经网络。记住，要在需要优化的张量上设置 `requires_grad=True`，避免就地操作，并使用 `.backward()` 来计算梯度。有了这些工具，你已经踏上了掌握 PyTorch 深度学习的道路。

## 3.2 使用 `torch.autograd` 计算梯度

既然你已经对计算图有了扎实的理解，让我们深入探讨使其运转起来的机制：`torch.autograd`。这个模块是 PyTorch 自动微分系统的**核心**，提供了高效准确计算梯度的工具。你可以将 `torch.autograd` 视为驱动自动梯度计算的引擎，让你能够训练复杂的神经网络，而无需手动推导和实现反向传播算法。让我们看看它是如何工作的。

### `.backward()` 方法：释放力量

在 PyTorch 中计算梯度的主要方式是对张量调用 `.backward()` 方法。该方法触发反向传播过程，以逆序遍历计算图，并计算所有 `requires_grad=True` 的张量的梯度。

下面是一个简单的例子：

```
import torch

# 创建一个需要梯度计算的张量
x = torch.tensor(2.0, requires_grad=True)

# 执行一些操作
y = x + 2
z = y * y

# 计算梯度
z.backward()

# 访问 x 的梯度
print("Gradient of x:", x.grad)  # Output: Gradient of x: 8.0
```

在这个例子中，我们创建了一个 `requires_grad=True` 的张量 `x`，执行一些操作得到 `y` 和 `z`，然后调用 `z.backward()`。这告诉 PyTorch 计算 `z` 关于 `x` 的梯度（即 `dz/dx`）。然后梯度被存储在 `x` 的 `.grad` 属性中。

### 理解 `.grad` 属性

`.grad` 属性是一个张量，用于存储该张量相对于某个标量值的梯度。它只在你调用 `.backward()` 后才会被填充。它包含该张量值相对于你调用 `.backward()` 的那个张量的导数。如果该张量没有设置 `requires_grad=True`，或者 `.backward()` 尚未被调用，`.grad` 属性将为 `None`。

### 多元素张量的梯度：`gradient` 参数

当你对多元素张量调用 `.backward()` 时，你需要提供一个 `gradient` 参数，用于指定输出相对于该张量 continuous 元素的梯度。这是因为 PyTorch 默认计算每个元素的梯度之和。

例如：

```
import torch

# 创建一个需要梯度计算的张量
x = torch.tensor([1.0, 2.0, 3.0], requires_grad=True)

# 执行一些操作
y = x * x

# 计算梯度（需要提供梯度张量）
y.backward(torch.ones_like(y)) # 传递梯度以缩放每个值

# 访问 x 的梯度
print("Gradient of x:", x.grad)  # Output: Gradient of x: tensor([2., 4., 6.])
```

在这个例子中，`y` 是一个多元素张量。当我们调用 `y.backward()` 时，我们提供了 `torch.ones_like(y)` 作为梯度参数。这告诉 PyTorch 计算 `y` 的每个元素相对于 `x` 的梯度，然后将梯度相加。在这个例子中，`x` 的梯度是 `[2.0, 4.0, 6.0]`，即 `x*x` 在 `x` 的每个值处的导数。

为什么要用 `torch.ones_like(y)`？因为默认情况下，PyTorch 计算的是梯度的总和。如果你想计算 `y` 的每个元素的单独梯度，你需要提供一个梯度张量，将每个梯度缩放 1 倍。如果你提供的是，例如，`y.backward(torch.tensor([0.1, 0.2, 0.3]))`，那会在求和之前将每个单独的值按该量缩放。

#### 专家点评：梯度累积

默认情况下，张量的 `.grad` 属性会在多次调用 `.backward()` 时累积梯度。这对于使用大批量训练很有用，你可以在多个较小的批次上累积梯度，然后再更新模型参数。然而，重要的是在每次更新步骤之前将梯度清零，以防止它们错误地累积。你可以使用 `.zero_()` 方法来实现：

```
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x + 2
z = y * y

# 第一次反向传播
z.backward()
print("Gradient of x (first pass):", x.grad)

# 第二次反向传播
z.backward()
print("Gradient of x (second pass):", x.grad)

# 清零梯度
x.grad.zero_()
print("Gradient of x (after zeroing):", x.grad)
```

在计算新梯度之前，务必调用 `.zero_()` 清零梯度！

#### 控制梯度计算：`grad_fn`

作为计算图一部分的每个张量都有一个 `.grad_fn` 属性，指向创建该张量的函数。这个函数在反向传播过程中用于计算梯度。

你可以访问 `.grad_fn` 属性来检查创建该张量的操作：

```
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x + 2
z = y * y

print("Gradient Function of y:", y.grad_fn)
print("Gradient Function of z:", z.grad_fn)
```

`.grad_fn` 属性提供了关于计算图的宝贵信息，有助于调试。

个人见解：当我第一次学习 autograd 时，我对何时在 `.backward()` 中使用梯度参数感到困惑。后来我意识到，只有当你对多元素张量调用 `.backward()` 并且想要计算每个元素的单独梯度时才需要它。一旦理解了这个，一切都变得清晰多了。

#### 总结：Autograd 引擎

`torch.autograd` 是驱动 PyTorch 中自动梯度计算的引擎。通过理解如何使用 `.backward()` 方法、如何解释 `.grad` 属性以及如何控制梯度计算，你可以利用 autograd 的强大功能来高效有效地训练复杂的神经网络。记住，在每次更新步骤之前清零梯度，并在对多元素张量调用 `.backward()` 时注意梯度参数。有了这些工具，你已经充分准备好应对深度学习中的基于梯度的优化挑战。

## 3.3 控制梯度流：`requires_grad`、`torch.no_grad()`、`detach()`

你已经学会了如何使用 `torch.autograd` 计算梯度，但有时，你需要更精细地控制哪些张量参与梯度计算过程。可以将这些工具视为你的梯度控制面板，让你能够选择性地启用或禁用模型或数据特定部分的梯度跟踪。这种控制水平对于冻结层、微调预训练模型以及实现高级训练技术等任务至关重要。让我们来探索如何运用这些强大的工具。

### `requires_grad`：守门人


 
 `requires_grad` 属性是决定 PyTorch 是否跟踪张量上的操作并将其纳入计算图的基本开关。默认情况下，`requires_grad` 为 `False`。将其设置为 `True` 会告诉 PyTorch 开始跟踪该张量上的操作，并计算相对于它的梯度。

以下是关于如何使用 `requires_grad` 的提醒：

```python
import torch

# 创建一个需要梯度计算的张量
x = torch.tensor(2.0, requires_grad=True)

# 创建一个不需要梯度计算的张量
y = torch.tensor(3.0, requires_grad=False)

print("x requires_grad:", x.requires_grad)  # 输出: True
print("y requires_grad:", y.requires_grad)  # 输出: False

# 执行一些操作
z = x + y  # 只有 x 被跟踪，y 不需要梯度，因此被排除在外
print("z requires_grad:", z.requires_grad) #True - 涉及需要梯度的张量的操作，其结果也需要梯度！
```

对于在训练过程中想要优化的张量（例如，模型参数），将 `requires_grad=True` 设置至关重要。代表输入数据或预训练模型参数且不希望更新的张量应设置 `requires_grad=False`。

### `torch.no_grad()`：暂时关闭引擎

`torch.no_grad()` 上下文管理器提供了一种暂时禁用代码块中梯度计算的方法。这在你想要对张量执行操作而不跟踪其梯度时非常有用，例如在验证或推理期间。

以下是使用 `torch.no_grad()` 的方法：

```python
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x + 2

with torch.no_grad(): #在此块内梯度跟踪被禁用
    z = y * y  # 此操作不会跟踪梯度

# 计算梯度
try:
    z.backward()  #这会抛出错误，因为 z 不再跟踪梯度
except Exception as e:
    print(f"Error: {e}")

print("z requires_grad (after no_grad):", z.requires_grad) #打印 "False"（从 with torch.no_grad 继承）
```

在 `with torch.no_grad():` 块内，梯度跟踪被禁用。这意味着操作 `z = y * y` 不会被纳入计算图，因此你无法计算 `x` 相对于 `z` 的梯度。主要好处是减少内存使用，以及降低 CPU 使用率。

### `detach()`：断开连接

`.detach()` 方法创建一个与原始张量共享相同数据的新张量，但与计算图分离。这意味着新张量不需要梯度计算，并且在其上执行的任何操作都不会影响原始张量的梯度。

以下是使用 `.detach()` 的方法：

```python
import torch

x = torch.tensor(2.0, requires_grad=True)
y = x + 2

z = y.detach() * y.detach()  # 在相乘之前将 y 从计算图中分离

# 计算梯度
try:
    z.backward() # 失败，因为无法从不需要梯度的对象进行反向传播
except Exception as e:
    print(f"Error: {e}")
```

在此示例中，`y.detach()` 创建一个与 `y` 共享相同数据的新张量，但与计算图分离。这意味着操作 `z = y.detach() * y.detach()` 不会影响 `x` 的梯度。

#### 专家评论：何时使用每种工具

- `requires_grad`：用于全局启用或禁用张量的梯度跟踪。对于想要优化的张量设置为 `True`，对于不需要的张量设置为 `False`。
- `torch.no_grad()`：用于暂时禁用代码块的梯度跟踪。这对于验证、推理或任何其他不需要计算梯度的操作非常有用。
- `detach()`：用于创建独立于计算图的新张量。这在你想要防止对一个张量的操作影响另一个张量的梯度时，用于断开张量之间的连接非常有用。

**个人见解：** 我曾经花了数小时调试代码中的内存泄漏，最终意识到我在不必要地跟踪那些不需要优化的张量的梯度。在验证期间使用 `torch.no_grad()` 立即解决了问题。这次经历教会了我仔细控制梯度流以优化内存使用的重要性。

#### 实际用例：冻结层和微调

控制梯度流最常见的用例之一是在训练期间冻结神经网络某些层的参数。这通常在微调预训练模型时进行。

以下是冻结某层参数的方法：

```python
import torch
import torch.nn as nn

# 定义模型
class MyModel(nn.Module):
    def __init__(self):
        super(MyModel, self).__init__()
        self.linear1 = nn.Linear(10, 5)
        self.linear2 = nn.Linear(5, 2)

    def forward(self, x):
        x = self.linear1(x)
        x = self.linear2(x)
        return x

#### 实例化模型
model = MyModel()

# 冻结第一个线性层的参数
for param in model.linear1.parameters():
    param.requires_grad = False

# 验证参数是否已冻结
for name, param in model.named_parameters():
    print(f"{name}: requires_grad = {param.requires_grad}")
```

在此示例中，我们遍历第一个线性层的参数，并将每个参数的 `requires_grad=False`。这可以防止这些参数在训练期间被更新。

#### 总结：掌握梯度控制

`requires_grad`、`torch.no_grad()` 和 `detach()` 是强大的工具，可让你精确控制 PyTorch 中的梯度流。通过了解如何有效使用这些工具，你可以优化内存使用、防止不必要的梯度计算，并实现高级训练技术。记住，使用 `requires_grad` 全局启用或禁用梯度跟踪，`torch.no_grad()` 暂时禁用代码块的梯度跟踪，`detach()` 创建独立于计算图的新张量。有了这些工具，你就具备了应对训练深度学习模型复杂性的能力。

## 3.4 从零实现梯度下降

你已经探索了自动微分的机制，并学会了如何控制梯度流。现在，让我们通过动手实践来巩固你的理解：从零实现梯度下降！把这看作是在了解了所有零件之后建造自己的引擎——一种会加深你对神经网络如何学习直觉的 rewarding 体验。虽然 PyTorch 提供了复杂的优化器，但理解梯度下降在底层如何工作是无价的。

### 什么是梯度下降？

梯度下降是一种迭代优化算法，用于寻找函数的最小值。在机器学习的背景下，我们使用梯度下降来找到最小化损失函数的模型参数。损失函数衡量模型的表现；损失越低，模型越好。

该算法通过反复更新模型参数，沿着损失函数负梯度的方向进行。梯度指向最陡上升的方向，因此我们向相反方向移动以找到最小值。

### 算法概览：

1. **初始化**：从模型参数的某些初始值开始。
2. **计算损失**：使用当前参数值计算损失函数。
3. **计算梯度**：计算损失函数相对于每个参数的梯度。
4. **更新参数**：通过减去梯度的一部分（学习率）来更新参数。
5. **重复**：重复步骤 2-4，直到损失函数收敛到最小值或达到最大迭代次数。

### 在 PyTorch 中实现梯度下降

让我们实现梯度下降，将一个简单的线性模型拟合到一些样本数据：

```python
import torch

# 创建一些样本数据
X = torch.tensor([[1.0], [2.0], [3.0]], requires_grad=False) # 特征
```


 
 ```python
y = torch.tensor([[2.0], [4.0], [6.0]], requires_grad=False) # 目标值
```

## 使用 `requires_grad=True` 初始化权重和偏置（关键！）

```python
w = torch.tensor([[0.0]], requires_grad=True) # 权重

b = torch.tensor([[0.0]], requires_grad=True) # 偏置
```

## 定义学习率（调整此参数以获得最佳性能）

```python
learning_rate = 0.01
```

## 定义迭代次数（执行的步数）

```python
num_iterations = 100
```

## 执行梯度下降

```python
for i in range(num_iterations):

    # 1. 前向传播：计算预测值

    y_pred = X @ w + b # 线性模型，y = Xw + b

    # 2. 计算损失（均方误差）

    loss = torch.mean((y_pred - y)**2) # MSE

    # 3. 计算梯度（使用 PyTorch 自动求导）

    loss.backward() # 计算 d(loss)/dw 和 d(loss)/db

    # 4. 更新权重和偏置（在 torch.no_grad() 内！）

    with torch.no_grad(): # 更新期间禁用梯度计算

        w -= learning_rate * w.grad # 更新规则 w = w - learning_rate * d(loss)/dw

        b -= learning_rate * b.grad # 更新规则 b = b - learning_rate * d(loss)/db

    # 5. 清零梯度（对下一次迭代很重要！）

    w.grad.zero_() # 将 w 的梯度设为零

    b.grad.zero_() # 将 b 的梯度设为零

    # 每 10 次迭代打印一次损失

    if (i+1) % 10 == 0:

        print(f'Iteration {i+1}: Loss = {loss.item():.4f}')

# 打印最终的权重和偏置

print(f'Final weights: {w.item():.4f}')

print(f'Final bias: {b.item():.4f}')
```

让我们来拆解这段代码：

- **数据与初始化**：我们创建样本数据 `X` 和 `y`，并使用 `requires_grad=True` 初始化权重 `w` 和偏置 `b`。这一点至关重要，因为我们希望 PyTorch 跟踪损失函数相对于这些参数的梯度。

- **学习率**：`learning_rate` 控制梯度下降过程中每一步的步长。选择合适的学习率对于收敛至关重要。学习率过小可能导致收敛缓慢，而学习率过大可能导致算法越过最小值。

- **前向传播**：我们使用 `w` 和 `b` 的当前值计算预测值 `y_pred`。

- **损失计算**：我们计算预测值 `y_pred` 与真实值 `y` 之间的均方误差（MSE）。

- **梯度计算**：我们调用 `loss.backward()` 来计算损失函数相对于 `w` 和 `b` 的梯度。

- **参数更新**：我们使用梯度下降更新规则更新 `w` 和 `b` 的值。重要提示：我们在 `torch.no_grad()` 块内执行此更新，因为我们不想跟踪更新操作本身。

- **清零梯度**：更新参数后，我们调用 `w.grad.zero_()` 和 `b.grad.zero_()` 将梯度清零。这一点至关重要，因为 PyTorch 会在多次 `backward()` 调用中累积梯度。如果我们不清零梯度，它们将从之前的迭代中累积，导致参数更新不正确。

- **输出**：最后，训练后的参数（权重和偏置）应该能够根据样本数据估计出正确的线性关系。

#### 专家点评：选择合适的学习率

选择合适的学习率对于成功训练至关重要。以下是一些建议：

- 从较小的学习率开始：常见的起点是 `0.01` 或 `0.001`。

- 监控损失函数：如果损失函数下降缓慢，尝试增大学习率。如果损失函数振荡或上升，尝试减小学习率。

- 使用学习率调度：学习率调度在训练过程中调整学习率。常见的调度包括随时间降低学习率或使用循环学习率。

- 使用自适应优化算法：`Adam` 和 `RMSprop` 等算法会自动为每个参数调整学习率，使它们对初始学习率的选择不太敏感。

**个人见解**：我第一次尝试实现梯度下降时，忘记清零梯度了。模型的性能非常糟糕，我怎么也想不通原因。经过数小时的调试，我意识到梯度在迭代之间不断累积，导致更新不稳定。清零梯度立即解决了这个问题。

#### 总结

从零实现梯度下降是理解神经网络如何学习的宝贵练习。通过理解梯度下降的各个步骤以及如何在 PyTorch 中实现它们，你对深度学习的内部工作原理有了更深入的理解。虽然你在训练真实世界模型时通常会使用 PyTorch 的内置优化器，但这个练习为你理解这些优化器的工作原理以及如何调试它们奠定了坚实的基础。

# 第 4 章：构建基础神经网络

你已经掌握了张量、自动求导和梯度下降的基础知识。现在，是时候将这些构建模块组装起来，创建你的第一个神经网络了！将本章视为你的模型构建工坊，在这里你将学习如何定义网络架构、选择合适的层和激活函数、选择损失函数和优化器，以及使用结构化的训练循环来训练你的模型。准备好让你的 PyTorch 技能活起来吧！

## 4.1 使用 `torch.nn.Module` 定义神经网络

你已经学习了 PyTorch 的基本构建模块——张量、自动求导和梯度下降。现在是时候将这些元素组合起来，构建真正了不起的东西：神经网络！在 PyTorch 中，`torch.nn.Module` 类是网络定义的基石。它提供了一种结构化且直观的方式来组织网络的层，并定义数据在网络中的流动。将 `nn.Module` 视为建筑师的蓝图，让你能够轻松设计和构建复杂的模型。

### 为什么选择 `nn.Module`？结构与组织

`nn.Module` 提供了几个关键优势：

- **组织性**：它鼓励模块化和组织化的网络设计方法。你可以创建可复用的构建模块（模块），并将它们组合成更大的网络。

- **参数管理**：它自动跟踪网络中的可学习参数（权重和偏置）。这使得在训练期间访问和优化这些参数变得容易。

- **设备管理**：它简化了将网络及其参数移动到 GPU 以加快计算的过程。

- **前向传播定义**：它要求你显式定义 forward 方法，该方法指定数据如何通过网络流动。

### 创建你的第一个神经网络：分步指南

要使用 `nn.Module` 定义神经网络，请按照以下步骤操作：

1. **创建类**：定义一个继承自 `nn.Module` 的类。这将是你的自定义网络类。

2. **初始化层**：在 `__init__` 方法中，定义网络的层。使用 `nn.Module` 的子类（例如 `nn.Linear`、`nn.Conv2d`、`nn.ReLU`）来创建各个层。将 `super().__init__()` 方法作为第一行调用以正确初始化父类，这一点至关重要。

3. **定义前向传播**：实现 `forward` 方法，该方法接收输入张量 `x` 并按所需顺序将其通过网络的各层。`forward` 方法定义了数据从输入到网络输出的流动。

以下是一个简单的示例：

```python
import torch

import torch.nn as nn

# 定义一个简单的神经网络

class SimpleNN(nn.Module):

    def __init__(self, input_size, hidden_size, output_size):

        super().__init__()  # 初始化父类

        self.linear1 = nn.Linear(input_size, hidden_size)  # 第一个线性层

        self.relu = nn.ReLU()                           # ReLU 激活函数

        self.linear2 = nn.Linear(hidden_size, output_size)  # 第二个线性层

    def forward(self, x):

        x = self.linear1(x)  # 将输入通过第一个线性层

        x = self.relu(x)       # 应用 ReLU 激活函数
```


 
 ```python
x = self.linear2(x)  # 通过第二个线性层
return x             # 返回输出
```

#### 实例化模型

```python
input_size = 10  # 输入特征的数量
hidden_size = 5  # 隐藏层中的神经元数量
output_size = 2  # 输出类别的数量

model = SimpleNN(input_size, hidden_size, output_size) # 创建 SimpleNN 类的一个实例

print(model) # 打印输出以展示你创建的内容
```

让我们来剖析这段代码：

- `class SimpleNN(nn.Module):`：我们定义了一个继承自 `nn.Module` 的类 `SimpleNN`。这就是告诉 PyTorch 这个类代表一个神经网络的方式。

- `def __init__(self, input_size, hidden_size, output_size):`：`__init__` 方法是类的构造函数。当你创建类的实例时（例如，`model = SimpleNN(...)`），它会被调用。在这个方法中，我们定义网络的层。参数命名具有描述性，`input_size` 描述输入数据的预期大小，`output_size` 指定结果输出中可能的值/节点数量。

- `super().__init__()`：这一行至关重要。它调用父类（`nn.Module`）的构造函数，以确保网络被正确初始化。始终在你的 `__init__` 方法中包含这一行。

- `self.linear1 = nn.Linear(input_size, hidden_size)`：这创建了一个线性层，也称为全连接层或密集层。它接收 `input_size` 个输入特征，并将它们转换为 `hidden_size` 个输出特征。

- `self.relu = nn.ReLU()`：这创建了一个 ReLU（修正线性单元）激活函数。激活函数为网络引入非线性，使其能够学习复杂的模式。

- `self.linear2 = nn.Linear(hidden_size, output_size)`：这创建了另一个线性层，接收 `hidden_size` 个输入特征，并将它们转换为 `output_size` 个输出特征。

- `def forward(self, x):`：`forward` 方法定义了数据如何在网络中流动。它接收输入张量 `x`，并按期望的顺序将其传递通过网络中的各层。在这个例子中，我们首先将输入通过第一个线性层，然后应用 ReLU 激活函数，最后将其通过第二个线性层。第二个线性层的输出就是网络的输出。

#### 专家点评：模块化设计与可重用性

`nn.Module` 类鼓励模块化设计。你可以为特定任务创建自定义模块（例如，卷积块、循环单元），并在整个网络中重用它们。这使你的代码更有条理、更易于理解，也更容易维护。用可重用的模块构建模型就像用乐高积木搭建一样——更有结构且更灵活。

#### 访问模型参数

PyTorch 提供了多种方式来访问网络的可学习参数（权重和偏置）。最常见的方式是使用 `parameters()` 方法：

```python
#### 访问模型参数
for param in model.parameters():
    print(param.shape, param.requires_grad)
```

`parameters()` 方法返回一个遍历网络中所有可学习参数的迭代器。你可以使用这个迭代器在训练期间访问参数及其梯度。这对于检查你的模型特别有用。

**个人见解：** 我最初觉得 `nn.Module` 类有些令人困惑，但一旦我理解了 `forward` 方法的重要性以及它如何定义数据在网络中的流动，一切就都豁然开朗了。模块化设计和自动参数管理使得构建和训练复杂模型变得更加容易。

#### 总结：你的架构师工具包

`torch.nn.Module` 类是你在 PyTorch 中构建神经网络的架构师工具包。通过理解如何定义网络架构、初始化层以及定义前向传播，你已经具备了创建复杂模型并应对各种深度学习任务的能力。

## 4.2 常见层：线性层、激活函数（ReLU、Sigmoid 等）

你已经学会了如何使用 `nn.Module` 定义神经网络的结构。现在，让我们用执行实际计算的基本组件来填充这个结构：层和激活函数。可以把这些看作你工具箱中的单个工具——每个都为特定任务而设计，当有效组合时，能够创建强大的模型。让我们来探索一些构成深度学习基石的最基本层和激活函数。

### `nn.Linear`：连接的基础

`nn.Linear` 层，也称为全连接层或密集层，是许多神经网络的基石。它对输入数据进行线性变换，将其映射到一个新的表示空间。从数学上讲，这个操作是：

```
output = input @ weight + bias
```

其中 `input` 是输入张量，`weight` 是可学习权重的矩阵，`bias` 是可学习偏置的向量，`@` 表示矩阵乘法。

以下是如何使用 `nn.Linear`：

```python
import torch
import torch.nn as nn

# 创建一个线性层
input_size = 10 # 输入特征的数量
output_size = 5 # 输出特征的数量
linear_layer = nn.Linear(input_size, output_size)

# 创建一个示例输入
input_tensor = torch.randn(1, input_size) # 批次大小为 1

# 将输入通过线性层
output_tensor = linear_layer(input_tensor)

print("Input Size:", input_tensor.shape)
print("Output Size:", output_tensor.shape)
print("Weights Shape:", linear_layer.weight.shape) # nn.Linear 对象的权重
print("Biases Shape:", linear_layer.bias.shape) # nn.Linear 对象的偏置
```

`nn.Linear` 层接受两个参数：`in_features`（输入特征的数量）和 `out_features`（输出特征的数量）。它会自动创建并初始化 `weight` 和 `bias` 参数，这些参数在训练期间是可学习的。

你可以将 `nn.Linear` 层看作将数据从一个坐标系转换到另一个坐标系。权重和偏置定义了变换，使层能够学习输入和输出之间的复杂关系。

### 激活函数：引入非线性

虽然线性变换很有用，但它们不足以学习数据中的复杂模式。为了引入非线性，我们使用激活函数。激活函数对层的输出应用非线性变换，使网络能够学习更复杂的关系。没有它们，深度网络将只是多个线性层的线性组合，因此与单个线性层没有什么不同！

让我们来探索一些最常见的激活函数：

- `nn.ReLU`：修正线性单元（ReLU）是深度学习中最流行的激活函数之一。它简单地将所有负值设为零：

```
output = max(0, input)
```

ReLU 计算效率高，有助于缓解梯度消失问题（这可能发生在其他激活函数中）。

```python
relu = nn.ReLU() # 实例化 ReLU
input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0]) # 输入向量
output_tensor = relu(input_tensor) # 运行激活函数
print("ReLU Output:", output_tensor)
```

- `nn.Sigmoid`：sigmoid 函数将输入压缩到 0 到 1 的范围内：

```
output = 1 / (1 + exp(-input))
```

它在历史上很重要，现在主要用于二元分类模型的最后一层。

```python
sigmoid = nn.Sigmoid()
input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0])
output_tensor = sigmoid(input_tensor)
print("Sigmoid Output:", output_tensor)
```

- `nn.Tanh`：双曲正切函数将输入压缩到 -1 到 1 的范围内：

```
output = tanh(input)
```

与 sigmoid 函数类似，但以 0 为中心，tanh 曾经很流行，但现在通常被 ReLU 或其变体所取代。

```python
tanh = nn.Tanh()
input_tensor = torch.tensor([-1.0, 0.0, 1.0, 2.0])
output_tensor = tanh(input_tensor)
print("Tanh Output:", output_tensor)
```

#### 专家点评：选择合适的激活函数


 
 激活函数的选择取决于具体任务和数据特性。`ReLU`及其变体（例如`LeakyReLU`、`ELU`）通常是许多任务的不错起点。`Sigmoid`通常用于二分类模型的最后一层，以产生 0 到 1 之间的概率。`Tanh`在某些情况下可能有用，但`ReLU`及其变体通常更受青睐。最佳方法通常是尝试不同的激活函数，看看哪一个对你的特定任务表现最好。

#### 结合层与激活函数

在大多数神经网络中，线性层和激活函数是组合使用的。线性层的输出通常会通过一个激活函数来引入非线性。这使得网络能够学习数据中更复杂的模式。

以下是如何将线性层和`ReLU`激活函数结合的示例：

```python
import torch
import torch.nn as nn

# Create a linear layer
linear_layer = nn.Linear(10, 5)

# Create a ReLU activation function
relu = nn.ReLU()

# Create a sample input
input_tensor = torch.randn(1, 10)

# Pass the input through the linear layer and the ReLU activation
output_tensor = relu(linear_layer(input_tensor)) #Linear operation and then RelU

print("Output Size:", output_tensor.shape)
```

**个人见解：** 当我最初学习神经网络时，我并没有完全认识到激活函数的重要性。我以为线性层就足够了。然而，我很快意识到激活函数对于学习复杂模式至关重要。没有激活函数，神经网络将仅限于学习线性关系。

#### 总结：你的层工具包

`nn.Linear`层和各种激活函数是在 PyTorch 中创建神经网络的基本构建块。通过理解这些层的工作原理以及如何有效地组合它们，你可以设计和构建能够学习数据中复杂模式的强大模型。尝试不同的层和激活函数，为你的特定任务找到最佳组合。

## 4.3 损失函数：MSE、交叉熵

你已经构建了神经网络的结构，并用层和激活函数填充了它。现在是时候引入损失函数的概念了，它也被称为代价函数或目标函数。将损失函数视为评估模型表现的裁判。它量化了模型预测与真实值之间的差异，提供一个单一数字来总结模型的整体表现。训练的目标是最小化这个损失函数，引导模型做出更准确的预测。选择合适的损失函数对于成功训练至关重要。让我们来探索两种最常见的损失函数：均方误差（`MSE`）和交叉熵。

### 均方误差（MSE）：用于回归任务

均方误差（`MSE`）是回归任务中常用的损失函数。回归任务涉及预测连续值（例如，预测房价、预测明天的温度）。`MSE`计算预测值与真实值之间平均平方差：

`MSE = (1/n) * Σ(y_pred - y_true)²`

其中`n`是数据点的数量，`y_pred`是预测值，`y_true`是真实值。平方使所有值为正，并将惩罚集中在较大的误差上。

以下是在 PyTorch 中使用`nn.MSELoss`的方法：

```python
import torch
import torch.nn as nn

# Create a MSE loss function
mse_loss = nn.MSELoss()

# Create some sample data
y_pred = torch.tensor([[1.5], [2.0], [3.5]]) # Model prediction
y_true = torch.tensor([[1.0], [2.5], [3.0]]) # Ground truth.

# Calculate the MSE loss
loss = mse_loss(y_pred, y_true)

print("MSE Loss:", loss)
```

`nn.MSELoss()`函数计算预测值`y_pred`与真实值`y_true`之间的`MSE`损失。注意`y_pred`和`y_true`都必须是张量，且具有相同的大小。

当你希望最小化预测值与真实值之间的平均平方差时，`MSE`是一个不错的选择。它对异常值（大误差）敏感，因此在数据中适当处理异常值很重要。

### 交叉熵损失：用于分类任务

交叉熵损失是分类任务中常用的损失函数。分类任务涉及预测类别或类别（例如，将图像分类为猫或狗，将文本分类为垃圾邮件或非垃圾邮件）。交叉熵损失衡量两个概率分布之间的差异：预测概率分布和真实概率分布。

交叉熵损失有几种变体。最常见的是用于多类分类，即有两个以上可能的输出类别。

以下是在 PyTorch 中使用`nn.CrossEntropyLoss`的方法：

```python
import torch
import torch.nn as nn

# Create a CrossEntropy loss function
cross_entropy = nn.CrossEntropyLoss() # no Softmax is required for this function

# Create some sample data
y_pred = torch.tensor([[0.8, 0.2], [0.1, 0.9], [0.6, 0.4]]) # Model prediction (probability distribution)
y_true = torch.tensor([0, 1, 0]) # Ground truth (class index)

# Calculate the cross entropy loss
loss = cross_entropy(y_pred, y_true) # no Softmax is required for this function

print("Cross Entropy Loss:", loss)
```

`nn.CrossEntropyLoss()`函数计算预测概率分布`y_pred`与真实类别标签`y_true`之间的交叉熵损失。重要事项需要记住：

* 对于交叉熵，输入是模型中每个可能类别的类别概率。在最后一层的输出上运行此函数很有用，这样结果可以映射到有效类别。
* 模型预测（`y_pred`）必须是形状为`(batch_size, num_classes)`的张量，其中`batch_size`是批次中的数据点数量，`num_classes`是类别数量。
* 真实标签（`y_true`）必须是形状为`(batch_size)`的张量，其中每个元素是正确类别的索引（从 0 开始）。

`CrossEntropyLoss`函数将`Softmax`函数与交叉熵损失计算结合在一起。因此，对于这个特定的损失函数，模型的最后一层不需要`Softmax`函数。

#### 专家评论：理解损失景观

将损失函数想象成一幅景观，模型参数是这幅景观上的坐标。训练的目标是找到这幅景观中的最低点，这对应于最小化损失的参数值。损失景观的形状取决于损失函数的选择、模型架构和数据。有些损失景观平滑且易于导航，而另一些则崎岖不平且有许多局部最小值。选择合适的损失函数有助于创建更平滑的损失景观，使模型更容易学习。此外，不同的损失函数具有不同的"敏感度"，意味着它们对某些类型的错误惩罚比其他错误更多。

#### 其他常见损失函数

虽然`MSE`和交叉熵非常常见，但还有其他有用的损失函数：

* **二元交叉熵（`BCE`）**：用于二分类问题。类似于`CrossEntropyLoss`但用于 2 个结果。它需要在最后一层使用`Sigmoid`或类似函数，以便输出属于正确类别的概率。
* **L1 损失（平均绝对误差）**：衡量预测值与真实值之间的平均绝对差。对异常值的敏感度低于`MSE`。


 
个人感悟：我曾经花了大量时间试图使用`MSE`损失来训练一个分类模型。模型表现很差，我始终找不到原因。在切换到`Cross-Entropy`损失后，模型性能大幅提升。这次经历让我认识到为当前任务选择合适的损失函数的重要性。我意识到错误在于试图在分类问题上使用回归损失（`MSE`），而切换到正确的损失函数才让我的模型得以突破。

#### 总结：你的性能评估器

损失函数是引导你的模型走向更优性能的指南针。通过理解不同损失函数的工作原理以及如何为你的任务选择合适的一个，你可以确保模型有效学习并达到最优结果。

## 4.4 优化器：SGD、Adam、RMSprop

你已经定义好了神经网络，选择了损失函数，准备开始训练。但是，你实际上如何更新网络的参数以最小化损失呢？这就是优化器发挥作用的地方。把优化器想象成在损失地形中引导你模型的导航员，精心调整参数以找到最低点（最小损失）。选择合适的优化器可以显著影响训练过程，影响收敛速度、稳定性和整体性能。让我们来探索三种最流行的优化器：随机梯度下降（`SGD`）、Adam 和 RMSprop。

### 随机梯度下降（SGD）：经典方法

随机梯度下降（`SGD`）是优化算法中的老祖宗。它是一种简单而强大的技术，沿着损失函数负梯度的方向更新模型参数。

`SGD`的更新规则为：

```
parameter = parameter - learning_rate * gradient
```

其中`parameter`是模型参数（例如，权重或偏置），`learning_rate`控制更新步长的大小，`gradient`是损失函数相对于该参数的梯度。

以下是在 PyTorch 中使用`torch.optim.SGD`的方法：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# Create a simple linear model
model = nn.Linear(10, 2) # SimpleNN

# Define the optimizer
optimizer = optim.SGD(model.parameters(), lr=0.01) # Stochastic Gradient Descent

#Example training
num_epochs = 10 # Number of training loops to complete

# sample training data
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. Forward Pass
    outputs = model(X) # run the model
    loss = criterion(outputs, y) # calculate loss

    # 2. Backwards pass, optimize
    optimizer.zero_grad() # Reset gradient
    loss.backward() # calculate gradients
    optimizer.step() #Step with your new gradients (adjusts network weights)

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

`optim.SGD`的第一个参数是模型参数的可迭代对象（`model.parameters()`），它告诉优化器要更新哪些参数。`lr`参数指定学习率。`SGD`的另一个关键超参数是`momentum`。动量平滑更新步骤，有助于加速收敛并克服局部最小值：

### Adam：自适应学习率

Adam（自适应矩估计）是一种流行的优化算法，它根据梯度的一阶矩和二阶矩估计为每个参数自适应调整学习率。这使得 Adam 在许多情况下比`SGD`收敛更快、性能更好。

以下是在 PyTorch 中使用`torch.optim.Adam`的方法：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# Create a simple linear model
model = nn.Linear(10, 2) # SimpleNN

# Define the optimizer
optimizer = optim.Adam(model.parameters(), lr=0.001) # Adaptive learning rate

#Example training
num_epochs = 10 # Number of training loops to complete

# sample training data
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. Forward Pass
    outputs = model(X) # run the model
    loss = criterion(outputs, y) # calculate loss

    # 2. Backwards pass, optimize
    optimizer.zero_grad() # Reset gradient
    loss.backward() # calculate gradients
    optimizer.step() #Step with your new gradients (adjusts network weights)

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

Adam 通常比`SGD`需要更少的调参，这使其成为许多任务的不错选择。Adam 的主要超参数是学习率（`lr`）、beta 值（`betas`）和 epsilon（`eps`）。

### RMSprop：另一种自适应方法

RMSprop（均方根传播）是另一种自适应优化算法，它根据近期梯度的大小为每个参数自适应调整学习率。它与 Adam 类似，但使用了稍有不同的更新规则。

以下是在 PyTorch 中使用`torch.optim.RMSprop`的方法：

```python
import torch
import torch.optim as optim
import torch.nn as nn

# Create a simple linear model
model = nn.Linear(10, 2) # SimpleNN

# Define the optimizer
optimizer = optim.RMSprop(model.parameters(), lr=0.001) # Adaptive learning rate

#Example training
num_epochs = 10 # Number of training loops to complete

# sample training data
X = torch.randn(100,10)
y = torch.randint(0, 2, (100,))

criterion = nn.CrossEntropyLoss()

for epoch in range(num_epochs):
    # 1. Forward Pass
    outputs = model(X) # run the model
    loss = criterion(outputs, y) # calculate loss

    # 2. Backwards pass, optimize
    optimizer.zero_grad() # Reset gradient
    loss.backward() # calculate gradients
    optimizer.step() #Step with your new gradients (adjusts network weights)

    if (epoch + 1) % 2 == 0:
        print (f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')
```

RMSprop 常常是 Adam 的一个不错的替代选择。RMSprop 的主要超参数是学习率（`lr`）、`momentum`和`alpha`。

#### 专家点评：选择合适的优化器

那么，你应该选择哪个优化器呢？答案取决于具体任务和数据特征。

- `SGD`：对于简单任务或当你对损失地形有较好理解时是一个好选择。它需要仔细调整学习率和`momentum`。
- Adam：对于许多任务来说，通常是一个好的起点。它通常比`SGD`需要更少的调参，并且收敛更快。
- RMSprop：Adam 的一个好的替代选择。在 Adam 表现不佳的情况下，它可能表现良好。

在实践中，尝试不同的优化器并看看哪个对你的特定任务表现最好，通常是个好主意。始终绘制你的训练和验证曲线，并检查特定优化器是否导致训练不稳定。

个人感悟：我以前总是默认使用 Adam，而不太加思考。然而，我意识到如果你仔细调整学习率和`momentum`，`SGD`有时可以超越 Adam。现在，我总是尝试不同的优化器并比较它们的性能。

#### 学习率调度：精细调整你的导航

许多高级技术在训练过程中调整学习率以提高性能和收敛效果。这些被称为学习率调度。PyTorch 提供了丰富的选项，例如：

- `torch.optim.lr_scheduler.StepLR`：每隔几个 epoch 衰减学习率。
- `torch.optim.lr_scheduler.CosineAnnealingLR`：以余弦函数的形式变化学习率。
- `torch.optim.lr_scheduler.ReduceLROnPlateau`：当指标停止改善时降低学习率。

#### 总结


 
优化器是引导模型朝着损失函数最小值方向前进的导航者。通过理解`SGD`、`Adam`和`RMSprop`的工作原理，以及如何为任务选择合适的优化器，你可以显著改善训练过程并取得更好的结果。尝试不同的优化器和学习率调度策略，以找到针对特定问题的最佳组合。

## 4.5 训练循环：前向传播、反向传播、优化

你已经设计好了神经网络，选择了损失函数，并选定了优化器。现在是时候将所有内容整合起来，开启训练之旅了！训练循环是学习过程的核心，它迭代地将数据输入模型、计算损失、调整参数，并不断提升模型做出准确预测的能力。把它想象成深度学习交响乐中的节奏组，是推动学习过程前进的恒定节拍。让我们分解训练循环的关键步骤，并看看如何在 PyTorch 中实现它。

### 训练循环的基本步骤

训练循环通常包含以下步骤：

1. **前向传播**：将输入数据输入模型并获得预测结果。这是模型处理输入并生成输出的环节。

2. **计算损失**：将模型的预测结果与真实值进行比较并计算损失。这衡量了模型的表现如何。

3. **反向传播（反向传播算法）**：计算损失函数相对于模型参数的梯度。这确定了每个参数对误差的贡献程度。

4. **优化**：使用优化器和梯度更新模型参数。这朝着最小化损失的方向调整参数。

### 在 PyTorch 中实现训练循环

以下代码示例演示了如何在 PyTorch 中实现训练循环：

```
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data import DataLoader, TensorDataset

# 1. 定义模型（与前面章节相同）
class SimpleNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super().__init__()
        self.linear1 = nn.Linear(input_size, hidden_size)
        self.relu = nn.ReLU()
        self.linear2 = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x = self.linear1(x)
        x = self.relu(x)
        x = self.linear2(x)
        return x

# 2. 实例化模型
input_size = 10
hidden_size = 5
output_size = 2
model = SimpleNN(input_size, hidden_size, output_size)

# 3. 定义损失函数
criterion = nn.CrossEntropyLoss()  # 适用于多分类任务

# 4. 定义优化器
optimizer = optim.Adam(model.parameters(), lr=0.01)

# 5. 创建一些示例数据（请替换为你的实际数据加载器）
X = torch.randn(100, input_size)
y = torch.randint(0, output_size, (100,)) # 标签必须是整数

# 6. 创建 DataLoader（对批处理很重要）
dataset = TensorDataset(X, y)
dataloader = DataLoader(dataset, batch_size=32, shuffle=True)

# 7. 训练循环
num_epochs = 100 # 定义 epoch 数量
for epoch in range(num_epochs):
    # 遍历数据批次
    for inputs, labels in dataloader:
        # a. 前向传播：计算输出
        outputs = model(inputs) # 将输入通过网络传递
        loss = criterion(outputs, labels) # 计算损失

        # b. 反向传播和优化
        optimizer.zero_grad() # 重置上一步的所有梯度
        loss.backward() # 为所有节点计算梯度
        optimizer.step() # 应用梯度并调整所有权重

    # 每 10 个 epoch 打印一次损失（可选）
    if (epoch+1) % 10 == 0:
        print(f'Epoch [{epoch+1}/{num_epochs}], Loss: {loss.item():.4f}')

print('Finished Training')
```

让我们逐步分解这段代码：

- **模型定义**：定义一个`SimpleNN`类（与前面的示例相同），继承自`nn.Module`，以设置神经网络的类型。

- **损失函数**：`criterion = nn.CrossEntropyLoss()`选择将在训练过程中使用的损失函数。

- **优化器**：`optimizer = optim.Adam(model.parameters(), lr=0.01)`设置将要应用的优化类型及其相关超参数（如学习率）。

- **数据加载**：这由`DataLoader`处理。这里使用`TensorDataset`是为了简洁。在实际场景中，你可能会使用自定义数据集和数据加载管道来处理图像、文本或其他数据类型。

- **Epoch 数量**：`num_epochs`告诉训练循环将完成多少次数据遍历。

- **训练循环**：`for epoch in range(num_epochs):`启动循环，完成训练模型所需的所有相关步骤。

    - **批次迭代**：这段代码利用数据加载器来遍历批次而非单个训练条目，以提高效率。它使用`for inputs, labels in dataloader:`遍历训练数据的批次。

    - **前向传播**：这一步`outputs = model(inputs)`将训练数据输入神经网络。然后`loss = criterion(outputs, labels)`计算模型与真实值之间的偏差。

    - **反向传播、优化**：`optimizer.zero_grad()`至关重要，用于重置每一步的梯度以避免累积。运行`loss.backward()`来启动反向传播，并计算模型中每个相关权重的梯度。然后`optimizer.step()`基于计算出的梯度更新所有待训练的模型权重。

#### 重要注意事项

- **梯度清零**：在每次迭代中计算梯度之前，调用`optimizer.zero_grad()`至关重要。PyTorch 会在多次调用`backward()`时累积梯度，因此你需要在计算当前批次的梯度之前将其清零。

- **批处理**：使用数据批次进行训练通常比使用单个数据点更高效。批处理允许你并行处理多个数据点，这可以显著加快训练速度。批次大小通常通过实验来调整。

- **打乱数据**：在每个 epoch 开始时打乱数据有助于防止模型学习到数据的顺序。

- **Epoch**：一个 epoch 代表对整个训练数据集的完整遍历。你通常会训练多个 epoch 以让模型学习数据中的模式。要完成的 epoch 数量也经常通过实验来调整。

#### 专家点评：验证与过拟合

我们在示例中尚未明确展示的训练循环的一个关键方面是验证。你应该始终将数据划分为训练集和验证集，并在训练期间评估模型在验证集上的表现。这使你能够监控模型的泛化能力并检测过拟合。

过拟合发生在模型对训练数据学习得过于充分，开始记忆数据中的噪声时。这可能导致在新数据上表现不佳。为了防止过拟合，你可以使用以下技术：

- **早停**：当验证集上的性能开始下降时停止训练。

- **正则化**：向损失函数添加惩罚项以抑制复杂模型。

- **Dropout**：在训练期间随机丢弃神经元，以防止模型过度依赖任何特定神经元。

**个人见解**：我曾经在训练一个模型时，没有监控验证损失就训练了太长时间。模型在训练数据上表现很好，但在测试数据上表现很差。我意识到模型已经过拟合了。在实现早停后，模型的性能显著提升。拥有可靠、具有代表性的验证数据的重要性怎么强调都不为过。

#### 需要警惕的常见错误

- **忘记`optimizer.zero_grad()`**：这是一个常见的错误，可能导致梯度计算不正确。


 
 *   使用错误的损失函数：为任务选择不合适的损失函数会阻碍学习过程。
*   过拟合：未能监控验证损失并防止过拟合，会导致泛化性能不佳。

#### 总结

训练循环是深度学习过程的核心，是推动学习过程向前发展的关键节拍。通过掌握训练循环的各个步骤，并理解如何在 PyTorch 中实现它们，你就能够充分准备来训练自己的神经网络，并应对广泛的深度学习任务。记住要监控验证损失、防止过拟合，并仔细调试你的训练循环，以获得最佳结果。

## 4.6 评估指标：准确率、精确率、召回率、F1 分数

你已经训练好了模型，但怎么知道它好不好呢？就像木匠用卷尺和水平仪来评估工作质量一样，你需要评估指标来量化机器学习模型的性能。把这些指标看作是你的成绩单，让你清楚地了解模型对未知数据的泛化能力。本节重点介绍分类任务中的四个基本评估指标：准确率、精确率、召回率和 F1 分数。理解这些指标及其细微差别，对于做出关于模型选择、超参数调优和部署的明智决策至关重要。

### 为什么要使用多个指标？全局视角的重要性

仅靠准确率可能会产生误导，尤其是在处理不平衡数据集时（某一类的样本数量明显多于其他类）。想象一个总是预测多数类的模型——它可能获得很高的准确率，但在实际中完全没用。因此，考虑多个指标以获得模型性能更全面的视角是很重要的。

### 定义基本要素：真正例、假正例、真负例、假负例

在深入讨论指标本身之前，让我们先定义一些关键术语：

*   真正例（`TP`）：模型正确预测为正类。
*   假正例（`FP`）：模型错误预测为正类（也称为第一类错误）。
*   真负例（`TN`）：模型正确预测为负类。
*   假负例（`FN`）：模型错误预测为负类（也称为第二类错误）。

### 准确率：整体概况

准确率衡量模型预测的整体正确性。计算公式为：

```
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```

准确率告诉你模型正确分类的数据点所占的百分比。

### 精确率：关注正类预测

精确率衡量模型正类预测的准确性。计算公式为：

```
Precision = TP / (TP + FP)
```

精确率告诉你，在所有预测为正类的数据点中，模型正确预测为正类的百分比。高精确率表明模型善于避免假正例。

### 召回率：关注识别所有正类

召回率（也称为敏感度或真正例率）衡量模型识别所有正类案例的能力。计算公式为：

```
Recall = TP / (TP + FN)
```

召回率告诉你，在所有实际为正类的数据点中，模型正确预测为正类的百分比。高召回率表明模型善于避免假负例。

### F1 分数：调和平均数

F1 分数是精确率和召回率的调和平均数。它提供了一个同时平衡精确率和召回率的单一分数。计算公式为：

```
F1-Score = 2 * (Precision * Recall) / (Precision + Recall)
```

F1 分数在你希望找到精确率和召回率之间的平衡时非常有用。对于不平衡数据集尤其有帮助。

### 在 PyTorch 中实现这些指标

以下是在 PyTorch 中计算这些指标的方法：

```python
import torch

# 示例预测值和标签
y_pred = torch.tensor([1, 0, 1, 1, 0, 0]) #模型预测（1 为正类，0 为负类）
y_true = torch.tensor([1, 0, 0, 1, 1, 0]) #真实标签

# 计算准确率
accuracy = torch.mean((y_pred == y_true).float())
print(f"Accuracy: {accuracy.item():.4f}")

# 计算混淆矩阵值以用于计算精确率、召回率和 F1 分数
tp = torch.sum((y_pred == 1) & (y_true == 1)).float()
fp = torch.sum((y_pred == 1) & (y_true == 0)).float()
fn = torch.sum((y_pred == 0) & (y_true == 1)).float()

# 添加一个小的 epsilon 值以避免除以零
epsilon = 1e-8

# 计算精确率、召回率和 F1 分数
precision = tp / (tp + fp + epsilon)
recall = tp / (tp + fn + epsilon)
f1 = 2 * (precision * recall) / (precision + recall + epsilon)

print(f"Precision: {precision.item():.4f}")
print(f"Recall: {recall.item():.4f}")
print(f"F1-Score: {f1.item():.4f}")
```

这段代码根据预测标签 `y_pred` 和真实标签 `y_true` 计算准确率、精确率、召回率和 F1 分数。`epsilon` 值被添加到分母中以避免除以零错误。这在处理真正例值较小的数据集时可以提高稳定性。

#### 专家点评：为你的任务选择合适的指标

优先选择哪些评估指标，很大程度上取决于你问题的具体情况。问问自己：

*   数据集是平衡的还是不平衡的？如果不平衡，仅靠准确率是不够的。
*   假正例和假负例的代价是什么？在某些应用中，一种错误类型比另一种的代价要高得多。

下表总结了何时优先使用每个指标：

| 指标 | 优先使用场景 |
| 准确率 | 平衡数据集，假正例和假负例的代价相等。 |
| 精确率 | 最小化假正例至关重要（例如，垃圾邮件检测）。 |
| 召回率 | 最小化假负例至关重要（例如，严重疾病的医学诊断）。 |
| F1 分数 | 平衡精确率和召回率很重要（例如，许多一般分类任务）。 |

个人见解：我曾经参与过一个欺诈检测模型项目，其中假负例（未能检测到欺诈交易）的代价远高于假正例（将合法交易标记为欺诈）。在这种情况下，我优先保证召回率而非精确率，以确保我们尽可能多地捕获欺诈交易，即使这意味着也会将一些合法交易标记为欺诈。

#### 超越基础：其他评估指标

虽然准确率、精确率、召回率和 F1 分数是必不可少的，但还有其他一些你可能觉得有用的评估指标：

*   ROC 曲线下面积（`AUC-ROC`）：衡量模型在不同分类阈值下区分正类和负类的能力。
*   精确率-召回率曲线下面积（`AUC-PR`）：衡量模型在不同精确率-召回率权衡下的性能。
*   对数损失（交叉熵损失）：衡量正确标签的平均负对数似然。

#### 总结

评估指标是你的成绩单，为你提供模型性能的宝贵洞察。通过理解如何计算和解释这些指标，你可以做出关于模型选择、超参数调优和部署的明智决策。记住要考虑任务的具体特征，并选择最能反映你目标的指标。

# 第二部分：深度学习模型

---

# 第 5 章：用于图像分析的卷积神经网络（CNN）


 
你已经构建了基础的神经网络。现在，是时候探索图像分析的强大引擎了：**卷积神经网络（CNNs）**！你可以将 CNN 视为专门设计用于从图像中提取有意义特征的网络，使它们能够以极高的准确性执行图像分类、目标检测和图像分割等任务。本章将揭开 CNN 的神秘面纱，解释卷积层的工作原理、池化层如何帮助降低维度、如何构建 CNN 架构、如何加载和预处理图像数据，以及如何利用迁移学习达到最先进的性能。准备好解锁计算机视觉的世界吧！

## 5.1 卷积层：滤波器、步幅、填充

卷积神经网络（CNNs）的魔力始于卷积层。将这个层视为特征提取器，它仔细地扫描图像以识别边缘、角点和纹理等模式。与传统的将每个像素视为独立输入的神经网络不同，卷积层利用像素之间的空间关系，使它们能够学习图像的分层表示。这个过程的核心有三个关键概念：滤波器、步幅和填充。让我们详细探讨每一个，看看它们如何协同工作来驱动 CNN。

### 滤波器（核）：特征检测器

从本质上讲，卷积层将一个滤波器（也称为核）应用于输入图像。滤波器是一个由可学习权重组成的小矩阵。当滤波器在图像上滑动时，它与相应的输入像素执行点积运算，在输出特征图中产生一个单独的值。这个过程有效地从图像中提取局部特征。与图像大小相比，滤波器很小（通常为 3x3 或 5x5），这是 CNN 效率的关键因素。通过学习一组滤波器，网络可以学习检测图像中不同位置的不同类型特征。

可以这样理解：想象你有一个特殊的模板，它能突出显示某些模式。当你将这个模板在图画上移动时，它会强调那些模式，创建原始图像的一个新的简化版本。这本质上就是卷积滤波器的作用。"模板"（即滤波器）中每个元素的值就是神经网络训练过程中被调整和优化的部分。

滤波器的大小是一个你可以控制的超参数。较大的滤波器将捕获更大尺度的特征，而较小的滤波器将捕获更细粒度的细节。

### 步幅：控制移动

步幅决定了滤波器在图像上每次移动多少像素。步幅为 1 意味着滤波器每次移动一个像素，创建一个密集的特征图。较大的步幅会跳过像素，导致更小的特征图和减少的计算量。可以这样理解：如果你在读书，你可以逐字阅读（步幅为 1）或每隔一个字阅读（步幅为 2）——这控制了你关注的"分辨率"有多精细。

### 填充：处理边缘

当滤波器在图像上移动时，它会遇到边缘。如果没有特殊处理，输出特征图将比输入图像小，而且靠近边缘的像素对特征提取过程的贡献会更少。填充通过在图像边界周围添加额外的"虚拟"像素层来解决这个问题。这使边界上的像素有机会处于操作的中心。

常见的填充类型包括：

*   **Valid 填充（无填充）**：不添加额外像素。输出特征图将比输入图像小。

*   **Same 填充**：添加足够的填充以确保输出特征图具有与输入图像相同的空间维度（当步幅为 1 时）。

### 综合起来：代码示例

让我们看看如何在 PyTorch 中创建卷积层，并探索滤波器、步幅和填充的效果：

```python
import torch
import torch.nn as nn

# Define the convolutional layer parameters
in_channels = 3    # Number of input channels (e.g., 3 for RGB)
out_channels = 16   # Number of output channels (number of filters)
kernel_size = 3    # Size of the filter (3x3)
stride = 1       # Stride of the convolution
padding = 1       # Padding around the border

# Create the convolutional layer
conv_layer = nn.Conv2d(in_channels, out_channels, kernel_size, stride, padding)

# Create a sample input image
batch_size = 1
height = 32
width = 32
input_image = torch.randn(batch_size, in_channels, height, width)

# Pass the input image through the convolutional layer
output_feature_map = conv_layer(input_image)

# Print the shapes
print("Input Image Shape:", input_image.shape) # Check input shape
print("Output Feature Map Shape:", output_feature_map.shape) #Check output to better understand NN.
print("Weight Shape:", conv_layer.weight.shape) #Weights Shape
print("Bias Shape:", conv_layer.bias.shape) # Bias Shape
```

在这段代码中，我们使用 `nn.Conv2d` 创建了一个卷积层。参数指定了输入和输出通道数、核大小、步幅和填充。然后我们创建一个随机输入图像，并将其通过卷积层以获得输出特征图。

#### 专家评论：感受野

感受野是理解卷积层的关键概念。它指的是输出特征图中特定神经元"看到"的输入图像区域。感受野的大小取决于核大小、步幅和卷积层的数量。

较大的感受野使神经元能够捕获更多的全局上下文，而较小的感受野则聚焦于局部细节。通过堆叠多个具有递增感受野的卷积层，CNN 可以学习图像的分层表示，同时捕获局部和全局特征。

**个人见解**：当我刚开始使用 CNN 时，我没有完全理解感受野的重要性。我以为简单地增加更多层总是会提高性能。然而，我意识到感受野的大小在决定网络能够学习什么类型的特征方面起着关键作用。理解感受野帮助我设计了更有效的 CNN 架构。此外，理解滤波器/步幅/填充可以在你以后不可避免地需要为某些复杂任务理解如何构建层时节省大量时间！

#### 将不同配置置于上下文中

最相关的配置将取决于你的输入数据、输出目标和性能。尝试所有选项并检查训练/测试/验证数据，以确保获得正确的结果和适当的设置。你还可以在不同的测试阶段检查不同的结果，看看是否有一些区域会导致某些特定设置出现问题。

#### 总结：掌握卷积层

卷积层是现代计算机视觉的基础。通过理解滤波器、步幅和填充的作用，你获得了设计能够从图像中有效提取有意义特征的 CNN 架构的能力。尝试不同的配置，探索感受野的概念，并在你的图像分析项目中释放卷积层的全部潜力。

## 5.2 池化层：最大池化、平均池化

你已经了解了卷积层如何从图像中提取特征。现在，是时候探索池化层如何帮助精炼这些特征、降低计算复杂度并增强 CNN 的鲁棒性了。将池化层视为特征摘要器，从卷积层产生的特征图中提炼最重要的信息。这些层对图像进行下采样，以确保神经网络能够处理各种差异。让我们看看它们是如何工作的，以及为什么它们在图像分析中至关重要。

### 池化的目的：降维和不变性


 
池化层主要有两个用途：

1. **降维**：池化操作可以减小特征图的空间维度（高度和宽度）。这减少了网络中的参数数量，有助于防止过拟合，并降低训练的计算成本。

2. **平移不变性**：池化使网络对输入图像中的微小平移或偏移更加鲁棒。通过对局部区域进行特征汇总，网络对这些特征的精确位置变得不那么敏感。

池化层主要有两种类型：最大池化和平均池化。

### 最大池化：选择最强信号

最大池化从输入特征图的每个局部区域中选择最大值。这有效地丢弃了不太重要的特征，并聚焦于最显著的特征。它有助于降低图像维度，同时消除图像变换（图像平移、旋转）的影响

以下是在 PyTorch 中使用 `nn.MaxPool2d` 的方法：

```python
import torch
import torch.nn as nn

# Define the max pooling layer parameters
kernel_size = 2 # window size (2x2)
stride = 2  # Stride of the pooling operation

# Create the max pooling layer
max_pool = nn.MaxPool2d(kernel_size, stride)

# Create a sample input feature map
batch_size = 1
in_channels = 16
height = 32
width = 32
input_feature_map = torch.randn(batch_size, in_channels, height, width)

# Pass the input feature map through the max pooling layer
output_feature_map = max_pool(input_feature_map)

# Print the shapes
print("Input Feature Map Shape:", input_feature_map.shape)
print("Output Feature Map Shape:", output_feature_map.shape) #Dimensionality was transformed.
```

在这段代码中，我们创建了一个 `kernel_size` 为 `2`、`stride` 为 `2` 的最大池化层。`kernel_size` 指定了池化窗口的大小，`stride` 指定了池化操作的步幅。最大池化层从输入特征图的每个 2x2 区域中选择最大值，将空间维度减少为原来的一半。

### 平均池化：汇总区域信息

平均池化计算输入特征图每个局部区域的平均值。与最大池化相比，这提供了更平滑的特征汇总。

以下是在 PyTorch 中使用 `nn.AvgPool2d` 的方法：

```python
import torch
import torch.nn as nn

# Define the average pooling layer parameters
kernel_size = 2  # Size of the pooling window
stride = 2  # Stride of the pooling operation

# Create the average pooling layer
avg_pool = nn.AvgPool2d(kernel_size, stride)

# Create a sample input feature map
batch_size = 1
in_channels = 16
height = 32
width = 32
input_feature_map = torch.randn(batch_size, in_channels, height, width)

# Pass the input feature map through the average pooling layer
output_feature_map = avg_pool(input_feature_map)

# Print the shapes
print("Input Feature Map Shape:", input_feature_map.shape)
print("Output Feature Map Shape:", output_feature_map.shape) #Dimensionality was transformed.
```

设置与 `nn.MaxPool2d` 非常相似，只是将池化类型更改了。

#### 专家点评：最大池化 vs. 平均池化

应该使用哪种池化层？这取决于具体的任务和数据特征。

- **最大池化**：通常更受青睐，因为它在实践中往往表现更好。它选择最显著的特征，并且对噪声更加鲁棒。
- **平均池化**：当你想要保留特征图中更多的整体信息时，平均池化会很有用。在希望减少异常值影响的情况下，它也能发挥作用。

最大池化是最常见的选择，但尝试两种方法并比较它们的性能总是一个好主意。

#### 步幅的重要性

池化操作的 `stride` 控制下采样的程度。较大的 `stride` 会导致更激进的下采样，这可以产生更小的模型和更快的训练速度，但也可能导致重要信息的丢失。

一个常见的选择是使用等于 `kernel_size` 的 `stride`。这确保了输入特征图的每个区域只被池化一次。

#### 自适应池化：输出尺寸的灵活性

PyTorch 还提供了自适应池化层，允许你指定池化操作的输出尺寸，而无需考虑输入尺寸。这在需要确保特征图具有特定尺寸，以便输入到全连接层时非常有用。

常见的自适应池化层包括：

- `nn.AdaptiveMaxPool2d`：执行最大池化以达到期望的输出尺寸。
- `nn.AdaptiveAvgPool2d`：执行平均池化以达到期望的输出尺寸。

**个人见解**：当我刚开始使用 CNN 时，我并没有完全认识到池化层的重要性。我以为它们只是降低计算成本的一种方式。然而，我意识到池化层在使网络对输入图像的变化更加鲁棒方面也扮演着关键角色。理解这一点帮助我设计了更有效的 CNN 架构。此外，它们可以充当"缩小"功能，在整体方案中使较小的差异变得不那么相关。

#### 总结：精炼特征

池化层是现代 CNN 的重要组成部分。通过理解最大池化和平均池化的工作原理，你可以设计出能够有效降低维度、提高平移不变性，并从图像中提取鲁棒特征的架构。

## 5.3 构建 CNN 架构：LeNet、现代 CNN

你已经掌握了构成 CNN 的各个层。现在，让我们退一步，学习如何将这些层组装成能够处理真实世界图像分析任务的完整架构。本节将探讨两个关键类别：LeNet，作为一个重要的基础网络，以及更现代的 CNN。研究这些架构将阐明指导 CNN 构建的设计原则，并为你构建自己的自定义网络做好准备。

### LeNet-5：历史性的里程碑

LeNet-5 由 Yann LeCun 等人于 1998 年开发，是一个基础的 CNN 架构，彻底改变了手写数字识别领域。尽管结构简单，LeNet-5 体现了 CNN 的核心原则，并为理解更复杂的架构提供了宝贵的起点。可以把它比作莱特兄弟的第一架飞机——简单，但它证明了飞行是可能的。LeNet 的成功展示了 CNN 在图像处理方面的强大能力。

LeNet-5 由以下层组成：

1. **卷积层 1**：使用一组可学习的滤波器从输入图像中提取特征。
2. **ReLU 激活 1**：引入非线性。
3. **最大池化层 1**：减小特征图的空间维度。
4. **卷积层 2**：从上一层的输出中提取更复杂的特征。
5. **ReLU 激活 2**：引入非线性。
6. **最大池化层 2**：减小特征图的空间维度。
7. **全连接层 1**：将展平后的特征图映射到 120 个神经元。
8. **ReLU 激活 3**：引入非线性。
9. **全连接层 2**：将上一层的输出映射到 84 个神经元。
10. **ReLU 激活 4**：引入非线性。
11. **输出层**：将上一层的输出映射到类别数量（例如，数字识别为 10 类）。

以下是 PyTorch 实现：

```python
import torch
import torch.nn as nn

# Define the LeNet-5 architecture
class LeNet5(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()
        self.conv1 = nn.Conv2d(1, 6, kernel_size=5, padding=2)  # Input: 1 channel, Output: 6 channels
        self.relu1 = nn.ReLU()
        self.pool1 = nn.MaxPool2d(kernel_size=2, stride=2)
        self.conv2 = nn.Conv2d(6, 16, kernel stride=2)
        self.relu2 = nn.ReLU()
        self.pool2 = nn.MaxPool2d(kernel_size=2, stride=2)
        self.fc1 = nn.Linear(16 * 5 * 5, 120)
        self.relu3 = nn.ReLU()
```


 
 ```python
self.fc2 = nn.Linear(120, 84)

self.relu4 = nn.ReLU()

self.fc3 = nn.Linear(84, num_classes)

def forward(self, x):

    x = self.pool1(self.relu1(self.conv1(x)))  # Conv -> ReLU -> Pool

    x = self.pool2(self.relu2(self.conv2(x)))  # Conv -> ReLU -> Pool

    x = x.view(-1, 16 * 5 * 5) # Flatten

    x = self.relu3(self.fc1(x)) # FC -> ReLU

    x = self.relu4(self.fc2(x)) # FC -> ReLU

    x = self.fc3(x)  # FC

    return x
```

# 实例化 LeNet-5 模型

`model = LeNet5()`

`print(model)`  # 显示模型结构，以便更好地理解模型的外观。

这段代码使用 `nn.Module` 定义了 LeNet-5 架构。`forward` 方法指定了数据在网络中的流动方式。每层参数的数量可以通过解析方法计算，以便更好地理解该架构。

### 现代 CNN 架构：更深更广

自 LeNet-5 以来，众多更复杂的 CNN 架构被开发出来，不断推动图像分析性能的边界。这些现代架构通常采用更深的网络（更多层）和更宽的网络（每层更多滤波器），并利用创新技术来改进训练和泛化能力。

一些值得注意的例子包括：

*   **AlexNet**（2012）：最早在 ImageNet 上取得突破性性能的深度 CNN 之一，普及了 ReLU 激活函数和 dropout 正则化的使用。

*   **VGGNet**（2014）：探索了网络深度的影响，证明增加层数可以带来性能提升。

*   **GoogLeNet**（InceptionNet，2014）：引入了 Inception 模块的概念，使网络能够学习多尺度的特征。

*   **ResNet**（2015）：通过引入残差连接彻底改变了深度学习，使网络能够学习更深的架构而不受梯度消失问题的困扰。

*   **EfficientNet**（2019）：引入了一种系统的 CNN 缩放方法，在深度、宽度和分辨率方面进行扩展，以更少的参数实现了最先进的性能。

这些架构都可以在 `torchvision.models` 中找到。

```python
import torch

import torchvision.models as models

import torch.nn as nn

# 加载预训练的 ResNet-18 模型

resnet18 = models.resnet18(pretrained=True)

# 修改最后一层以适应新任务

num_classes = 10

resnet18.fc = nn.Linear(resnet18.fc.in_features, num_classes)

print(resnet18) # 查看网络结构。

# 加载预训练的 EfficientNet-B0 模型

efficientnet_b0 = models.efficientnet_b0(pretrained=True) # Efficientnet

# 修改最后一层以适应新任务

efficientnet_b0.classifier[1] = nn.Linear(efficientnet_b0.classifier[1].in_features, num_classes)

print(efficientnet_b0) # 查看网络结构。
```

请注意，不同的架构可能需要进行不同的修改才能访问最终节点。

#### 专家评论：CNN 架构设计原则

虽然设计 CNN 架构没有放之四海而皆准的答案，但以下几条指导原则可能会有所帮助：

1.  **从简单开始**：先使用相对简单的架构，然后根据需要逐步增加复杂度。这有助于避免过拟合，并使训练过程更易于管理。

2.  **利用预训练模型**：使用预训练模型进行迁移学习通常可以显著提升性能，尤其是在数据有限的情况下。

3.  **使用合适的层类型**：为特定任务选择正确的层类型。卷积层非常适合图像分析，而循环层更适合序列数据。

4.  **关注感受野**：确保感受野足够大，以捕捉输入数据中的相关特征。

5.  **对模型进行正则化**：使用 dropout、批量归一化和权重衰减等技术来防止过拟合。

**个人见解**：我曾经花费大量时间试图从头设计复杂的 CNN 架构，结果却发现预训练的 ResNet 模型只需少量微调就能表现得更好。这次经历让我认识到利用现有知识的价值，不要试图重新发明轮子。

#### 总结：构建你的视觉模型

理解 CNN 架构设计背后的原理，使你能够为各种图像分析任务创建有效的模型。从 LeNet-5 的简洁到现代架构的复杂，关键在于不断实验、迭代，并从结果中学习。

## 5.4 图像数据加载与预处理

你已经设计好了 CNN 架构，准备用图像数据集来训练它。但在将图像输入网络之前，你需要从磁盘加载图像并将其预处理成网络可以理解的格式。把这个过程想象成准备神经网络食谱的食材——高质量、适当准备的食材是做出美味（高性能）模型的关键。本节将深入探讨如何高效加载图像数据并执行必要的预处理步骤，以优化训练过程。

### 正确处理数据的重要性

小心的数据加载和预处理至关重要，原因如下：

*   **效率**：直接从磁盘加载数据可能很慢。高效的数据加载技术可以最小化瓶颈。

*   **兼容性**：图像有各种格式（JPEG、PNG 等）和尺寸。预处理确保它们处于网络可以处理的一致格式。

*   **归一化**：归一化像素值（将其缩放到特定范围）可以提高训练稳定性和收敛速度。

*   **数据增强**：增强数据（通过对现有图像应用随机变换来创建新图像）可以增加训练集的规模和多样性，有助于防止过拟合。

### 必备工具：`torchvision.datasets` 和 `torchvision.transforms`

PyTorch 提供了两个强大的模块来处理图像数据：

*   `torchvision.datasets`：包含常见图像数据集（如 ImageNet、CIFAR-10、MNIST）的预构建数据集。它还提供了 `ImageFolder` 类，允许你从目录结构中加载图像。

*   `torchvision.transforms`：包含一组可用于预处理数据的图像变换。这些变换包括调整大小、裁剪、归一化和数据增强技术。

### 使用 `ImageFolder` 加载图像数据

当图像数据按目录结构组织，且每个子目录代表一个类别时，`ImageFolder` 类特别有用。该类会根据子目录名称自动分配标签。

以下是使用 `ImageFolder` 的方法：

```python
import torch

import torchvision.datasets as datasets

import torchvision.transforms as transforms

from torch.utils.data import DataLoader

# 定义数据目录

data_dir = "path/to/your/image/data" # 替换为实际的数据目录

# 加载数据集

dataset = datasets.ImageFolder(data_dir) # 自动读取子文件夹作为标签数据。

# 打印数据集信息以了解导入情况

print("Number of classes:", len(dataset.classes)) # 模型输出的特征数量，用于训练

print("Sample image shape:", dataset[0][0].shape) # 要重塑到的数据大小，
```

**重要提示**：子文件夹就是分类名称，可以通过 `dataset.classes` 调用。正确组织数据以匹配你计划训练的内容，这取决于你！

### 使用 `torchvision.transforms` 定义数据变换

`torchvision.transforms` 模块提供了广泛的图像变换，可用于预处理数据。这些变换可以使用 `transforms.Compose` 类串联在一起。

以下是定义一组数据变换的示例：

```python
import torch

import torchvision.transforms as transforms

# 定义数据变换

transform = transforms.Compose([ # 将所有其他数据组合成一个简单的命令。

    transforms.Resize((224, 224)),        # 将图像调整为 224x224。
```


 
 ```markdown
`transforms.ToTensor()`,                 # 将图像转换为张量。

`transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))` # 归一化。

])

我们来详细解析这些变换：

*   `transforms.Resize((224, 224))`：将图像大小调整为 224x224 像素。这确保所有图像具有相同的尺寸，这是大多数 CNN 架构所要求的。

*   `transforms.ToTensor()`：将图像转换为 PyTorch 张量。

*   `transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))`：将像素值归一化为零均值和单位方差。这可以提高训练稳定性和收敛速度。它接受 2 个元组——每个通道的平均值（RGB 共 3 个值）和每个通道的标准差（同样是 RGB 共 3 个值）。这些值通常应该根据你的训练数据预先确定，但也可以通过实验获得。一个通用的良好起点通常是 `.Normalize((0.0, 0.0, 0.0), (1.0, 1.0, 1.0))`

你还可以在 `torchvision.transforms` 中使用许多其他变换，例如：

*   `transforms.CenterCrop`：将图像裁剪为特定大小，以中心为基准。

*   `transforms.RandomCrop`：将图像的随机部分裁剪为特定大小。

*   `transforms.RandomHorizontalFlip`：以 0.5 的概率水平翻转图像。

*   `transforms.RandomRotation`：按随机角度旋转图像。

以下是应用这些函数的方法：

```
import torch

import torchvision.datasets as datasets

import torchvision.transforms as transforms

from torch.utils.data import DataLoader

# 定义数据目录

data_dir = "path/to/your/image/data"

# 定义数据变换

transform = transforms.Compose([

transforms.Resize((224, 224)), #变换为数据大小

transforms.ToTensor(), #变换为张量对象

transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5)), # 归一化数据

])

# 加载数据集

dataset = datasets.ImageFolder(data_dir, transform=transform) # 加载图像数据

# 打印数据集以验证加载成功

print(dataset)
```

这将变换应用于 `TensorDataset` 或 `ImageFolder` 类中作为 data 参数的数据集。

### 使用 `torch.utils.data.DataLoader` 创建数据加载器

`DataLoader` 类提供了一种高效的方式，可以按批次迭代数据集、打乱数据并并行加载。这显著加快了训练过程。

以下是使用 `DataLoader` 的方法：

```
import torch

import torchvision.datasets as datasets

import torchvision.transforms as transforms

from torch.utils.data import DataLoader

# 定义数据目录

data_dir = "path/to/your/image/data" # 数据目录。

# 定义数据变换

transform = transforms.Compose([ # 变换步骤

transforms.Resize((224, 224)),

transforms.ToTensor(),

transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5)) # 归一化参数

])

# 加载数据集

dataset = datasets.ImageFolder(data_dir, transform=transform)

# 创建数据加载器

batch_size = 32  # 每个批次中的图像数量，根据内存调整

dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=True) #使用 Dataloader 将数据加载到内存中，并进行打乱

# 迭代数据加载器

for images, labels in dataloader: # 一次迭代一个批次的数据

print("Image batch shape:", images.shape) # 你的神经网络将训练的数据

print("Label batch shape:", labels.shape) # 神经网络应该训练的目标

break # 仅检查第一个批次！测试完成后删除以遍历所有数据。
```

#### 专家点评：数据增强——扩展你的训练集

数据增强是一种强大的技术，用于增加训练集的规模和多样性。通过对现有图像应用随机变换，你可以创建与原始图像略有不同的新图像。这有助于防止过拟合，并提高模型的泛化能力。

常见的数据增强技术包括：

*   **随机旋转**：按随机角度旋转图像。

*   **随机水平翻转**：以 0.5 的概率水平翻转图像。

*   **随机垂直翻转**：以 0.5 的概率垂直翻转图像。

*   **随机裁剪**：裁剪图像的随机部分。

*   **颜色抖动**：随机调整图像的亮度、对比度、饱和度和色调。

你可以使用 `torchvision.transforms` 轻松地将数据增强技术添加到你的数据变换中。

**个人见解**：我曾经在一个小型图像数据集上训练模型，性能很差。添加数据增强技术后，模型的性能显著提升。我意识到数据增强是一种强大的方法，即使在你数据有限的情况下，也能增加训练集的规模和多样性。

#### 何时使用数据增强？

几乎在所有情况下。很难想象数据增强会损害性能的具体场景，但你需要考虑合适的变换。在区分手写数字 6 和 9 时进行水平翻转就是一个糟糕的选择，因为这实际上会破坏你的数据。

#### 总结

数据加载和预处理是训练成功 CNN 的关键步骤。通过使用 `torchvision.datasets`、`torchvision.transforms` 和 `Dataloader`，你可以高效地加载数据、为训练做好准备，并提升模型性能。

## 5.5 使用预训练 CNN 进行迁移学习（ResNet、EfficientNet）

你已经探索了 CNN 的构建模块，并学会了如何加载和预处理图像数据。现在是时候用迁移学习来加速你的模型开发了！把迁移学习想象成站在巨人的肩膀上。与其从头训练 CNN，这既计算昂贵又需要大量数据集，你可以利用预训练模型（在 ImageNet 等大规模数据集上训练）获得的知识，并将其适配到你的特定任务。这可以显著减少训练时间、提高性能，并让你用有限的数据解决复杂问题。让我们深入了解如何在 PyTorch 中使用 ResNet 和 EfficientNet 等预训练 CNN 进行迁移学习。

### 预训练模型的力量：利用现有知识

预训练模型已经从大型数据集中学习了通用特征，例如边缘、纹理和形状。这些特征通常可以迁移到其他图像分析任务。通过使用预训练模型，你基本上可以跳过特征学习的初始阶段，专注于针对特定任务微调模型。

迁移学习在以下情况特别有用：

*   你的训练数据有限。

*   你想快速训练模型。

*   你的任务与预训练模型训练的任务相似。

### ResNet 和 EfficientNet：两个强大的选择

ResNet 和 EfficientNet 是两种流行的 CNN 架构，常用于迁移学习。

*   **ResNet（残差网络）**：引入了残差连接，使网络能够学习非常深的架构，而不会遭受梯度消失问题。ResNet 模型有多种深度可供选择（例如，`ResNet-18`、`ResNet-50`、`ResNet-101`）。它们以在广泛任务上的稳健性能而闻名。

*   **EfficientNet**：引入了一种系统性的方法来缩放 CNN 的深度、宽度和分辨率，以更少的参数实现了最先进的性能。EfficientNet 模型有多种尺寸可供选择（例如，`EfficientNet-B0`、`EfficientNet-B1`、`EfficientNet-B7`）。

### 使用 PyTorch 进行迁移学习的步骤

以下是使用预训练 CNN 在 PyTorch 中进行迁移学习的分步指南：

1.  **加载预训练模型**：使用 `torchvision.models` 加载预训练的 ResNet 或 EfficientNet 模型。设置 `pretrained=True` 参数以下载预训练权重。
```


 
 2. 冻结层（可选）：冻结模型中较早层的参数，防止它们在训练过程中被更新。这有助于保留从大型数据集中学到的通用特征，并可以加快训练速度。

3. 修改分类器层：将最终的全连接层（即分类器层）替换为一个新的层，使其具有适合您特定任务的输出类别数量。

4. 训练模型：在您的数据上训练模型，更新分类器层的参数（以及可选地，如果您解冻了它们，一些较早层的参数）。

以下是一个代码示例，演示如何使用预训练的 ResNet-18 模型进行迁移学习：

```
import torch

import torchvision.models as models

import torch.nn as nn

import torch.optim as optim

import torchvision.transforms as transforms

import torchvision.datasets as datasets

from torch.utils.data import DataLoader

# Define data directory (replace with your directory)

data_dir = "path/to/your/image/data"

# Define data transforms (use appropriate values for ResNet)

transform = transforms.Compose([

transforms.Resize((224, 224)),

transforms.ToTensor(),

transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225]) # ResNet18 norms

])

# Load the dataset (must be correctly prepared in folders)

dataset = datasets.ImageFolder(data_dir, transform=transform)

# Create data loaders

batch_size = 32

dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=True)

# Load pre-trained ResNet18

model = models.resnet18(pretrained=True) # Pre-trained ResNet

# Freeze all the parameters by setting requires_grad = False

for param in model.parameters():

param.requires_grad = False

# Modify the last layer for the new task

num_classes = len(dataset.classes) # Get the label amount.

model.fc = nn.Linear(model.fc.in_features, num_classes)

# Check if GPU is available and if so, use it.

device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")

model = model.to(device)

# Define criterion and parameters of only the final Linear Layer.

criterion = nn.CrossEntropyLoss()

optimizer = optim.Adam(model.fc.parameters(), lr=0.001) # Only the Linear FC parameters get touched by the training

# Train the model

num_epochs = 10

for epoch in range(num_epochs):

for i, (images, labels) in enumerate(dataloader):

# Move data to the correct device

images = images.to(device) # Images will go to gpu if available

labels = labels.to(device) # labels will also.

# Forward pass

outputs = model(images) # Load Images

loss = criterion(outputs, labels) # Loss based on the label/image relation

# Backward and optimize

optimizer.zero_grad() # Reset

loss.backward() # backpropagate

optimizer.step() # Take a step on the gradient

if (i+1) % 10 == 0:

print (f'Epoch [{epoch+1}/{num_epochs}], Step [{i+1}/{len(dataloader)}], Loss: {loss.item():.4f}')

print('Finished Training')
```

请记住根据您使用的特定神经网络修改最后一个节点（例如，EfficientNet 使用 `.classifier[1] = nn.Linear(efficientnet_b0.classifier[1].in_features, num_classes)`）。

#### 专家评论：微调策略

微调预训练模型有不同的策略：

* **特征提取**：冻结除分类器层之外的所有层。当您拥有小型数据集并希望防止过拟合时，这是一个不错的策略。

* **微调**：解冻一些较早的层，并与分类器层一起训练它们。这可以提高性能，但需要更多的数据，并且更容易过拟合。您可以选择性地解冻不同的层组。

* **完全微调**：解冻所有层并训练整个模型。这是计算成本最高的，但如果您有足够的数据，可以实现最佳性能。

选择哪种策略取决于您的数据集大小，以及您的任务与预训练模型所训练任务之间的相似程度。

**个人见解**：当我刚开始使用迁移学习时，我总是冻结除分类器层之外的所有层。然而，我后来意识到，微调一些较早的层有时可以提高性能，尤其是当我的任务与预训练模型所训练的任务显著不同时。

#### 总结：一个强大的工具

使用预训练 CNN 进行迁移学习是一种强大的技术，可以加速模型开发并实现最先进的性能。通过了解如何加载、修改和微调 ResNet 和 EfficientNet 等预训练模型，您可以解锁无限可能，并在有限的数据和计算资源下处理各种图像分析任务。

## 5.6 实际应用：图像分类

您已经探索了卷积神经网络的各个组成部分——卷积层、池化层、数据加载、预处理和迁移学习。现在，是时候将所有这些部分组装起来，构建一个完整的图像分类系统了。本节将指导您使用 PyTorch 构建一个功能完整的图像分类器，从加载数据到训练和评估模型。它将以实际方式演示所有先前的组件如何构建以取得成功。

### 任务：图像分类

我们的目标是构建一个能够准确将图像分类到不同类别的模型。在此示例中，我们假设您有一个按子文件夹组织的数据集，其中每个子文件夹代表一个类别（例如，"猫"、"狗"、"鸟"）。这些数据使用 `ImageFolder` 函数加载，以获取带有相应正确标签的图像。您的目标是让模型学习如何将图像分配到正确的类别。

### 构建图像分类器的步骤

以下是构建图像分类器的路线图：

1. **数据准备**：将图像数据组织成适合 `ImageFolder` 的目录结构。

2. **数据加载和预处理**：加载数据并应用适当的变换（调整大小、归一化、数据增强）。

3. **模型定义**：选择一个预训练的 CNN 架构（例如，ResNet-18、EfficientNet-B0）并修改分类器层以适应您的特定任务。

4. **训练循环**：实现训练循环，包括前向传播、损失计算、反向传播和优化步骤。

5. **评估**：使用适当的评估指标（准确率、精确率、召回率、F1 分数）在验证数据集上评估模型的性能。

### 综合起来：代码

以下是构建和训练图像分类器的完整代码：

```
import torch

import torch.nn as nn

import torch.optim as optim

import torchvision.transforms as transforms

import torchvision.datasets as datasets

from torch.utils.data import DataLoader

import torchvision.models as models

# 1. Data Preparation: (Assuming your data is in a structure for ImageFolder)

# data/

#   dog/

#     image1.jpg

#     image2.jpg

#   cat/

#     image3.jpg

#     image4.jpg

# 2. Data Loading and Preprocessing

data_dir = "path/to/your/image/data"  # Replace with the correct path to your image data

transform = transforms.Compose([  # List of Transforms

transforms.Resize((224, 224)),  # Resizing for uniformity

transforms.ToTensor(),  # Transform to Torch

transforms.Normalize(mean=[0.485, 0.456, 0.406], std=[0.229, 0.224, 0.225])  # Use ImageNet stats

])

dataset = datasets.ImageFolder(data_dir, transform=transform) # Load using predefined ImageFolder and transforms

# 3. Define and run the model

batch_size = 32  # Select appropriate batch size

dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=True) #Iterate with batch

# 4. Model Definition (Transfer Learning with ResNet18)

model = models.resnet18(pretrained=True)  # Load NN using built in model class

# Freeze the other layers other than the fully connected layer

for param in model.parameters():
```


 
 `param.requires_grad = False` # 将所有层设置为 False，以防止计算。

## 修改 resnet 的全连接层，以匹配我们拥有的标签数量。

`num_classes = len(dataset.classes)`  # 训练时有多少个不同的类别标签

`model.fc = nn.Linear(model.fc.in_features, num_classes)`  # 这段代码修改了最后一层

## 5. 选择计算设备（选择 GPU 或 CPU）

`device = torch.device("cuda:0" if torch.cuda.is_available() else "cpu")`

`model = model.to(device)` # 将我们的网络/模型放到相应的处理位置。

## 定义损失函数、损失算法和相关超参数

`criterion = nn.CrossEntropyLoss()`

`optimizer = optim.Adam(model.fc.parameters(), lr=0.001)`  # 仅训练最后的线性（fc）层

## 6. 训练神经网络

`num_epochs = 10` # 设置 epoch 数量，通常越多效果越好

```python
for epoch in range(num_epochs):
    for i, (images, labels) in enumerate(dataloader):
```

## 7. 将数据加载到正确的设备上

```python
images = images.to(device)
labels = labels.to(device)
```

## 8. 执行训练步骤

```python
outputs = model(images) # 将图像输入神经网络
loss = criterion(outputs, labels) # 将真实结果与模型结果进行比较
```

## 9. 反向传播并下降梯度/更新权重

```python
optimizer.zero_grad()
loss.backward()
optimizer.step()
```

## 10. 跟踪进度

```python
if (i+1) % 10 == 0: # 每 X 个批次打印一次进度
    print (f'Epoch [{epoch+1}/{num_epochs}], Step [{i+1}/{len(dataloader)}], Loss: {loss.item():.4f}')
```

`print('Finished Training')`

#### 代码解释与分解

这一大部分已编号，以帮助你浏览这个复杂的主题：

1. **数据准备**：你需要将数据整理成正确格式的子文件夹。

2. **加载与转换**：`ImageFolder` 按照预定义的层次结构加载所有数据，`transform` 将这些数据转换为神经网络可以处理的张量对象。

3. **配置批次大小**：批次大小取决于图像的大小、问题的复杂度和内存大小。对于许多项目，32 是一个非常可靠的起点。

4. **配置神经网络**：这里使用我们之前的 resnet 代码块，构建一个高效的迁移学习架构。

5. **移动到正确的设备**：这让你在 CPU（较慢）或 GPU（较快）上运行代码。

6. **遍历训练数据**：运行一定数量的 `num_epochs` 和 `batch_size`，以完成训练。

7. **将数据移动到正确的设备**：在运行计算之前，我们需要让 `images` 和 `labels` 转移到 GPU（如果可用）

8. **执行训练步骤**：`outputs` 变量代表神经网络的预测。`loss` 决定模型的错误程度。

9. **反向传播与下降**：三行代码 `optimizer.zero_grad()`、`loss.backward()`、`optimizer.step()` 构成了模型优化效率的核心。

10. **跟踪进度**：设置这个的好地方是在每个步骤结束时。`if (i+1) % 10 == 0:` 告诉我们只每 10 步打印一次结果（否则很难阅读所有日志）。

#### 专家评论：评估模型与避免过拟合

这段代码提供了良好的进展。现在我们需要问：这就是构建好模型所需的全部吗？还有什么问题存在？

一个很大的问题仍然存在——防止我们的神经网络对训练数据过拟合。解决方案是制作验证数据——这有助于检查性能，同时防止模型过度强调训练数据中的细微差别（它会反复接触到这些数据）。

以下是代码中的样子：

```python
import torch
import torch.nn as nn
import torch.optim as optim
import torchvision.transforms as transforms
import torchvision.datasets as datasets
from torch.utils.data import DataLoader, random_split
import torchvision.models as models

# ...（上面的代码放在这里——数据加载、模型定义等）

# 数据划分：在大多数情况下，我们应该将数据分开用于测试和验证。
val_size = int(0.2 * len(dataset))  # 设置划分的比例
train_size = len(dataset) - val_size
train_dataset, val_dataset = random_split(dataset, [train_size, val_size]) # 随机划分

# 新增：从我们的训练数据集加载的训练数据加载器
train_dataloader = DataLoader(train_dataset, batch_size=batch_size, shuffle=True)

# 新增：验证数据加载器
val_dataloader = DataLoader(val_dataset, batch_size=batch_size) # 我们不想打乱训练数据，因为这样做没有好处。

# 损失和优化器（这假设你已经运行了所有之前的设置步骤！）
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.fc.parameters(), lr=0.001) # 后半部分只训练那些部分的权重。

# 跟踪结果并保存最佳结果
best_val_loss = float('inf') # 设置为尽可能高，因为模型只能变得更好。
num_epochs = 10

for epoch in range(num_epochs):
    # 设置好在训练后测试循环！
    model.train()  # 确保结果正在被加载
    for i, (images, labels) in enumerate(train_dataloader): # 创建训练循环
        # 将神经网络和数据放到正确的设备上
        images = images.to(device)
        labels = labels.to(device)
        
        # 前向传播
        outputs = model(images)
        loss = criterion(outputs, labels)
        
        # 反向传播和优化
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        
        if (i+1) % 10 == 0:
            print (f'Epoch [{epoch+1}/{num_epochs}], Step [{i+1}/{len(train_dataloader)}], Loss: {loss.item():.4f}')
    
    # 为了结果目的，我们只想每个 epoch 测试一次神经网络。
    model.eval() # 将神经网络设置为测试模式
    val_loss = 0.0
    
    # 遍历未用于训练的数据，看看我们得到什么结果。
    with torch.no_grad():
        for images, labels in val_dataloader:
            # 移动到正确的设备：
            images = images.to(device)
            labels = labels.to(device)
            
            outputs = model(images)
            loss = criterion(outputs, labels)
            val_loss += loss.item()
    
    # 取平均值
    val_loss /= len(val_dataloader)
    print(f'Epoch [{epoch+1}/{num_epochs}], Validation Loss: {val_loss:.4f}')
    
    # 只保存最佳结果，并在改进时覆盖。
    if val_loss < best_val_loss:
        print(f"Saving the updated model")
        best_val_loss = val_loss
        torch.save(model.state_dict(), 'best_model.pth')

print('Finished Training')
```

这次重构有几个关键变化：

1. 数据被分成两个关键部分：训练和验证（20%），使用 `torch` 中的 `random_split`。数据必须已经存在。此外，数据已经加载——划分并不意味着你在每个 epoch 保存/加载数据。

2. 内部训练循环被改为在 `train_dataloader` 上工作，这是一个使用训练数据集的新数据加载器。

3. 添加了一个部分来测试和跟踪数据，使用 `model.eval()`。使用这个，模型也会遍历 `val_dataloader`（它不训练的数据）。由于我们不想保留梯度，这被放在 `torch.no_grad()` 中，以提高性能并减少数据需求。

这不是一个完美的结果，因为我们还没有实现所有重要的方面，比如检查点、测试算法。然而，它应该是通往更好训练的坚实垫脚石！

**个人见解**：我从事的第一个图像分类项目，我对结果印象深刻！然而，我后来意识到，这表明它对于要处理的神经网络来说太简单了。使用更多数据和更复杂的算法会有所帮助。

#### 总结

你现在已经使用 PyTorch 构建了一个完整的图像分类系统，从加载数据到训练和评估你的模型。你已经学会了如何使用预训练的 CNN 进行迁移学习，如何定义自己的自定义模型，如何编写训练循环，以及如何评估

# 第 6 章：用于序列分析的循环神经网络（RNNs）


 
你已经用 CNN 征服了图像分析的世界。现在，准备解锁一个新的维度：序列分析！将序列视为有顺序的数据——文本、时间序列、音频信号、DNA 序列。循环神经网络（RNN）专门设计用于处理这类数据，捕捉时间上的依赖关系和模式。本章将向你介绍 RNN 的核心概念、它们的局限性、更先进的 LSTM 和 GRU 架构、序列数据的预处理技术，以及如何构建基于 RNN 的模型来应对各种序列任务。

## 6.1 循环层：RNN、LSTM、GRU

你已经初步接触了神经网络的世界。现在，准备拥抱一种新的范式：能够理解数据序列的模型。循环神经网络（RNN）及其更复杂的变体 LSTM 和 GRU，专门设计用于处理序列数据，如文本、时间序列和音频。可以将它们理解为具有记忆——它们逐点处理数据，保留来自先前数据点的信息，以指导当前数据点的处理。这种"记忆"使它们能够学习随时间变化的依赖关系和模式，使其成为语言建模、机器翻译和语音识别等任务的理想选择。

### 循环的本质：记住过去

RNN 的关键创新在于隐藏状态的概念。在每个时间步，RNN 接收一个输入和先前的隐藏状态。然后，它将这两部分信息结合起来，产生一个新的隐藏状态和一个输出。隐藏状态充当记忆，存储关于序列中过去元素的信息。通过将这个隐藏状态从一个时间步传递到下一个时间步，RNN 可以捕捉随时间变化的依赖关系和模式。

### 基本 RNN：有局限性的基础

最简单的循环层是基本 RNN。其工作原理如下：

1. 输入：在每个时间步`t`，RNN 接收输入`x_t`和先前的隐藏状态`h_(t-1)`。

2. 隐藏状态更新：RNN 使用以下方程更新隐藏状态：

```
h_t = tanh(W_ih @ x_t + b_ih + W_hh @ h_(t-1) + b_hh)
```

其中`W_ih`是输入的权重矩阵，`b_ih`是输入的偏置向量，`W_hh`是隐藏状态的权重矩阵，`b_hh`是隐藏状态的偏置向量，`tanh`是双曲正切激活函数。

- `x_t`是时间`t`的输入数据向量（对于时间序列，这将是其大小（以特征数计））
- `h_(t-1)`是时间序列前一步的隐藏状态向量（因此，`h_0`是输入）
- `W_ih`是一个矩阵，其行数等于`h_t`的大小，列数等于输入大小
- `b_ih`是输入的偏置，其维度将是`h_t`中的特征数

3. 输出：RNN 使用以下方程产生输出`o_t`：

```
o_t = W_ho @ h_t + b_ho
```

其中`W_ho`是输出的权重矩阵，`b_ho`是输出的偏置向量。

以下是在 PyTorch 中使用`nn.RNN`的方法：

```python
import torch
import torch.nn as nn

# Define the RNN parameters
input_size = 10 # Number of input features
hidden_size = 20 # Number of hidden units
num_layers = 1  # Number of recurrent layers
batch_first = True  # Input and output tensors are provided as (batch, seq, feature)

# Create an RNN layer
rnn = nn.RNN(input_size, hidden_size, num_layers, batch_first=batch_first)

# Create a sample input sequence
batch_size = 32
seq_len = 5
input_sequence = torch.randn(batch_size, seq_len, input_size)

# Pass the input sequence through the RNN layer
output, hidden = rnn(input_sequence)

# Print the shapes
print("Input Sequence Shape:", input_sequence.shape) # (batch_size, seq_len, input_size)
print("Output Shape:", output.shape)        # (batch_size, seq_len, hidden_size)
print("Hidden State Shape:", hidden.shape)  # (num_layers, batch_size, hidden_size)
```

`nn.RNN`类接受以下参数：

- `input_size`：输入特征的数量。
- `hidden_size`：隐藏单元的数量。
- `num_layers`：循环层的数量。
- `batch_first`：张量是否具有`(batch_size, sequence length, dimensions)`这样的值

虽然简单 RNN 在概念上很清晰，但由于梯度消失问题，它们难以处理长距离依赖关系。当梯度通过时间反向传播时，它们可能变得越来越小，使得网络难以学习较长序列上的依赖关系。

### LSTM（长短期记忆）：克服梯度消失

LSTM 架构通过引入细胞状态和一组控制信息流入和流出细胞状态的门来解决梯度消失问题。细胞状态充当长期记忆，使网络能够在较长时间内存储信息。

LSTM 中的门包括：

- 遗忘门：决定从细胞状态中丢弃哪些信息。
- 输入门：决定哪些新信息存储到细胞状态中。
- 输出门：决定从细胞状态中输出哪些信息。

以下是在 PyTorch 中使用`nn.LSTM`的方法：

```python
import torch
import torch.nn as nn

# Define the LSTM parameters
input_size = 10
hidden_size = 20
num_layers = 1
batch_first = True # (batch_size, sequence length, number features)

# Create an LSTM layer
lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=batch_first)

# Create a sample input sequence
batch_size = 32
seq_len = 5
input_sequence = torch.randn(batch_size, seq_len, input_size)

# Pass the input sequence through the LSTM layer
output, (hidden, cell) = lstm(input_sequence)

# Print the shapes
print("Input Sequence Shape:", input_sequence.shape) # (batch_size, seq_len, input_size)
print("Output Shape:", output.shape)        # (batch_size, seq_len, hidden_size)
print("Hidden State Shape:", hidden.shape)  # (num_layers, batch_size, hidden_size)
print("Cell State Shape:", cell.shape)   # (num_layers, batch_size, hidden_size)
```

注意，`nn.LSTM`层的输出包括输出序列以及最终时间步的隐藏状态和细胞状态。隐藏状态和细胞状态可用于初始化 LSTM 以处理后续序列，或用于初始化另一层。

### GRU（门控循环单元）：简化的 LSTM

GRU 是 LSTM 的简化版本，它将隐藏状态和细胞状态合并为单个状态，并仅使用两个门：更新门和重置门。GRU 在性能和计算效率之间提供了良好的平衡，通常是序列任务的良好选择。

以下是在 PyTorch 中使用`nn.GRU`的方法：

```python
import torch
import torch.nn as nn

# Define the GRU parameters
input_size = 10
hidden_size = 20
num_layers = 1
batch_first = True

# Create a GRU layer
gru = nn.GRU(input_size, hidden_size, num_layers, batch_first=batch_first)

# Create a sample input sequence
batch_size = 32
seq_len = 5
input_sequence = torch.randn(batch_size, seq_len, input_size)

# Pass the input sequence through the GRU layer
output, hidden = gru(input_sequence)

# Print the shapes
print("Input Sequence Shape:", input_sequence.shape) # (batch_size, seq_len, input_size)
print("Output Shape:", output.shape)        # (batch_size, seq_len, hidden_size)
print("Hidden State Shape:", hidden.shape)  # (num_layers, batch_size, hidden_size)
```

GRU 的参数比 LSTM 少，使其训练速度更快，且不易过拟合。

#### 专家点评：选择合适的循环层

那么，应该使用哪种循环层：RNN、LSTM 还是 GRU？

- 简单 RNN：由于梯度消失问题，在实践中很少使用。仅在现代神经网络中的简单数据场景下考虑。
- LSTM：许多序列任务的可靠选择。它能有效捕捉长距离依赖关系，但参数比 GRU 多。


 
 *   **GRU**：通常是**LSTM**的一个良好替代方案。它的参数更少，训练起来也更容易。同样适用于较小的任务或时间步较少的时间序列数据。

在实践中，最佳方法通常是同时尝试**LSTM**和**GRU**，看看哪一种对你的特定任务表现最好。

**个人见解**：我过去总是默认使用**LSTM**，因为我认为它们比**GRU**更强大。然而，我意识到**GRU**有时可以胜过**LSTM**，尤其是在数据有限或希望快速训练模型时。**GRU**通常也更具性能优势。记得进行基准测试来确认！

#### 总结：你的记忆工具

**RNN**、**LSTM**和**GRU**是处理序列数据的强大工具。通过理解这些层的工作原理以及如何有效使用它们，你可以应对广泛的序列任务，从语言建模到时间序列分析。记住要为你的任务选择合适的循环层，并仔细调整超参数以实现最佳性能。

## 6.2 序列数据预处理：分词、填充

你已经探索了循环神经网络的架构。现在，是时候解决一个关键步骤了：如何准备你的序列数据，使其与**RNN**模型兼容。可以把它想象成将原始食材转化为你的模型可以轻松消化的形式。两个关键步骤是分词和填充。没有这些步骤，无论你的**RNN**架构多么优雅，都无法处理你的数据。

### 原始序列数据的挑战：从文本到数字

**RNN**与大多数神经网络一样，处理的是数值数据。原始序列数据，如文本，通常由字符或单词组成。我们需要一种方法将这种原始数据转换为网络可以处理的数值表示。

这就是分词和词汇化的作用。它让我们将句子，比如`'hello world'`，转换为对应于`vocab['hello']`和`vocab['world']`的值，然后可以用于模型。如果我们遇到不认识的词，可以将它们全部映射到`vocab['<UNK>']`值。

### 分词：拆分序列

分词是将序列拆分为单个单元（称为词元）的过程。词元可以是字符、单词或子词，具体取决于分词方案。分词的选择也会影响内存需求和需要训练的参数数量。

以下是一些常见的分词方案：

*   **字符级分词**：将每个字符视为一个词元。这实现起来简单，但可能导致非常长的序列。它适用于中文和日文等语言，其中汉字构成了小而意义密集的文本块。

*   **词级分词**：将每个单词视为一个词元。这比字符级分词更常见，但可能导致非常大的词汇量。这可能是英语等具有简单字符集的语言的好方法。

*   **子词分词**：将单词拆分为更小的子词单元，如前缀、后缀或常见词片段。这平衡了字符级和词级分词的优势，在现代**NLP**模型中被广泛使用。在这些分词方案中，多个不同的标签被分配给较小的文本片段以表达意义，而不是分配一个大的、包罗万象的标签。

### 综合应用：代码

以下步骤通常是串联在一起的。

1.  加载原始数据：将文本处理为模型可用格式的所有步骤都从这里开始。

2.  对数据进行分词：下面的示例是一个通用用例。

3.  加载并创建词汇表：分词器对象必须从文本源提供，大小必须从适当的地方设置。

```python
from torchtext.data import get_tokenizer

from torchtext.vocab import build_vocab_from_iterator

from torchtext.utils import download_from_url, extract_archive

import torch

# 1\. Read in Data

url_base = 'https://raw.githubusercontent.com/mhjabreel/CharCnn_Keras/master/data/ag_news_csv/'

train_urls = [url_base + 'train.csv', url_base + 'test.csv']

# load data function to pull a row from the source dataset to make this simple

def load_data(train_test = "train"):

if train_test == "test":

row = 1

else:

row = 0

data_csv, test_csv = train_urls

if train_test == "test":

csv_path = test_csv

else:

csv_path = data_csv

with open(csv_path, encoding="utf8") as f:

data = f.readlines()

split = []

for single_split in data[1:]: # To skip column headers

split.append(single_split.split(','))

label_list = []

desc_list = []

for line in split:

label = line[0].replace('"', '') # To scrub for " chars

desc = line[2].replace('"', '') # To scrub for " chars

label_list.append(int(label))

desc_list.append(desc)

return desc_list, label_list

# 2\. Tokenize

tokenizer = get_tokenizer("basic_english") # Built-in tokenizer for eng

data, labels = load_data()

tokens_it = map(tokenizer, data)

# 3\. Build Vocabulary

vocab = build_vocab_from_iterator(tokens_it, min_freq = 2, specials = ["<UNK>"])

vocab.set_default_index(vocab["<UNK>"])

# Print values and labels for our understanding.

print(vocab['the'])

print(labels[0])

def data_process(raw_text_iter, raw_label_iter):

data = []

labels = []

for (raw_text, raw_label) in zip(raw_text_iter, raw_label_iter): #Combine them

text_data = torch.tensor([vocab[token] for token in tokenizer(raw_text)]) # Turn tokens to indicies of vector

labels.append(raw_label - 1)

data.append(text_data)

return data, labels

train_data, train_labels = data_process(data, labels) #Process train to make it trainable.
```

### 填充：确保一致的序列长度

**RNN**通常处理固定长度的序列。然而，在现实世界的数据中，序列可能具有可变长度。为了处理这种情况，我们需要将序列填充到一致的长度。

填充涉及在序列的开头或末尾添加特殊的"填充"词元，直到它们都具有相同的长度。填充词元通常是一个不属于词汇表的特殊词元。

以下是在 PyTorch 中使用`torch.nn.utils.rnn.pad_sequence`的方法：

```python
import torch

import torch.nn as nn

from torch.nn.utils.rnn import pad_sequence

# Sample text tensor, as we need 2 items

def generate_batch(batch):

label = torch.tensor([entry[1] for entry in batch])

text = [entry[0] for entry in batch]

padding_value = 0  # Pad with a value that represents "no word"

padded_text = nn.utils.rnn.pad_sequence(text, batch_first=True, padding_value=padding_value)

return padded_text, label

#Check Dataloader values

from torch.utils.data import DataLoader

train_dataset = list(zip(train_data, train_labels))

batch_size = 64

train_iter = DataLoader(train_dataset, batch_size=batch_size,

shuffle=False, collate_fn=generate_batch)

# Test the NN is working, print some values.

for text, label in train_iter:

print('Shape of text: {}'.format(text.shape))

print('Shape of label: {}'.format(label.shape))

break
```

#### 为什么需要这些额外步骤？整理函数

虽然许多问题可以具有相同大小和格式的数据，但并非所有数据场景都如此。在这种情况下，我们使用`collate_fn`来获取所有已经加载和预处理的不同数据项，并将其格式化，以便张量可以正确训练。

`batch_first=True`决定批次在张量结构中是否优先。如果内存是个问题，请将其改为`False`。此外，填充最好使用空值——在本例中为`"0"`——以免干扰**NN**的计算。

#### 专家点评：选择合适的填充策略

有几种常见的填充策略：

*   **前置填充**：在序列的开头添加填充词元。

*   **后置填充**：在序列的末尾添加填充词元。


 
 填充策略的选择取决于具体任务和数据特征。后填充（post-padding）通常更适用于语言建模任务，而前填充（pre-padding）有时用于时间序列任务。还需注意潜在的性能影响，尤其是在使用基于 Transformer 的架构时，因为它们会处理序列中的每一个 token，包括填充 token。在这些情况下，应使用掩码来指示模型忽略填充 token。

**个人见解：** 我记得曾需要根据 token 的最大长度来填充文本。然而，许多文本超出了这一参数，导致了意外的问题。值得考虑的还有截断文本，以及哪些 token 最适合被裁掉。在我的案例中，我发现砍掉较大的、无关的词汇远比简单地截断文本末尾要有用得多。

#### 收尾：准备舞台

分词和填充是为 RNN 训练准备序列数据的关键步骤。通过理解如何使用这些技术，你可以确保数据格式正确，并使 RNN 能够有效地从序列信息中学习。记住要为你的数据选择合适的分词方案，并考虑填充策略对模型性能的潜在影响。

## 6.3 为序列任务构建 RNN 架构

你已经掌握了各个循环层，并知道如何预处理序列数据。现在，是时候将这些构建模块组装成针对特定任务的完整 RNN 架构了。将本节视为你的模型设计工作室，在这里你将学习如何为不同的序列问题调整 RNN。本节探讨了序列分类和序列生成等任务的常见架构，为应对广泛的基于序列的挑战提供了实践基础。

### 理解序列任务的全貌

序列任务有多种形式，需要不同的架构方法。在逐一深入了解之前，了解这些方法会很有帮助。以下是一些常见的类别，以及每种对应的适当 RNN 方法：

1. **序列分类（Sequence Classification）：** 为整个序列分配单一标签（例如，情感分析、垃圾邮件检测）。最简单的解决方案就是简单的前向传播。

2. **序列生成（Sequence Generation）：** 基于输入提示或上下文生成新序列（例如，机器翻译、文本摘要、图像描述）。Seq2Seq 架构通常用于这些任务。

3. **多对多（Many-to-Many）：** 当你有一个输入序列和一个输出序列，且两者都需要在所有层级上进行跟踪时。

每个任务需要不同的架构方法，有些解决方案可能会有所不同。以下是每种任务的具体形式。

### 序列分类：编码与分类

对于序列分类，目标是为整个输入序列分配单一标签。这一任务在各种场景中广泛使用，因为序列通常会映射到一个具体的答案。以下是一些可能的模型：

#### 简单模型

```python
import torch
import torch.nn as nn

class RNNModel(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim, num_class):
        super(RNNModel, self).__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.rnn = nn.RNN(embed_dim, hidden_dim, batch_first=True)
        self.fc = nn.Linear(hidden_dim, num_class)

    def forward(self, text):
        embedded = self.embedding(text)
        output, hidden = self.rnn(embedded)
        # output (batch, seq_len, hidden_size)
        # hidden (batch, hidden_size)
        return self.fc(output[:, -1, :])
```

以下是一些关键要点。

1. `embedding`：使用词汇表基于输入数据生成向量。

2. `RNN`：我们指定使用基本 RNN 来逐步处理数据。

3. `FC`：一个全连接的前馈网络，接收 RNN 的输出结果并进行分类。

要训练这个模型，我们像之前的代码一样进行迭代和运行：

```python
def train(dataloader, model, optimizer, criterion, device):
    model.train()
    total_acc, total_count = 0, 0
    log_interval = 500
    for idx, (text, label) in enumerate(dataloader):
        optimizer.zero_grad()
        text, label = text.to(device), label.to(device)
        output = model(text)
        loss = criterion(output, label)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 0.1)
        optimizer.step()
        total_acc += (output.argmax(1) == label).sum().item()
        total_count += label.size(0)
        if idx % log_interval == 0 and idx > 0:
            print(f'| epoch {epoch:3d} | {idx:5d}/{len(dataloader):5d} batches '
                  f'| accuracy {total_acc/total_count:8.3f}')
```

#### 双向模型

另一个有趣的实现是在定义 RNN 的行中添加 `bidirectional=True`。

```python
self.lstm = nn.LSTM(embed_dim, hidden_dim, batch_first=True, bidirectional=True)
```

为了处理它，将这一行

```python
return self.fc(output[:, -1, :])
```

改为类似这样的代码：

```python
def forward(self, text):
    embedded = self.embedding(text)
    output, (hidden, cell) = self.lstm(embedded)
    # Concat
    hidden = torch.cat((hidden[-2,:,:], hidden[-1,:,:]), dim = 1)
    return self.fc(hidden)
```

**专家点评：选择合适的嵌入维度**

嵌入维度（代码示例中的 `embed_dim`）决定了词汇表中每个 token 的向量表示的大小。较大的嵌入维度允许模型捕捉更细粒度的语义信息，但也会增加模型中的参数数量。有几种创建和处理嵌入的方法值得考虑。以下是一些：

* **Token/数据限制：** 如果你的数据高度专业化，那么你需要为每个条目准备非常专门的 token。数据越通用，使用神经网络执行通用函数就越容易。

* **迁移嵌入：** 预先存在的嵌入集合（如预定义词汇表）已经训练过以关联输入和输出。这是一个有效的起点，但如果实现不当，可能会影响性能。

### 序列生成：编码与解码

对于序列生成，目标是基于输入提示或上下文生成新序列。这一任务常用于机器翻译、文本摘要和图像描述。这是一种比之前展示的单层前馈神经网络更复杂的架构。

序列生成最常见的架构之一是序列到序列（`seq2seq`）模型。

* **编码器（Encoder）：** 将输入序列编码为固定长度的向量表示，通常称为上下文向量。这编码了一种表示，所有下游值都将据此了解和理解相关信息。

* **解码器（Decoder）：** 将上下文向量解码为输出序列，一次一个 token。在每个时间步，解码器接收前一个隐藏状态和前一个输出 token，并产生新的隐藏状态和下一个输出 token。

其他可以使用这种架构的模型是 Transformer。自它们被开发为可高效并行运行以来，其受欢迎程度不断增长。

**个人见解：** 我最初觉得序列到序列模型因其复杂性而令人生畏。然而，我意识到它们本质上只是两个 RNN（一个编码器和一个解码器）的组合，共同协作将一个序列转换为另一个序列。

#### 收尾：为手头的任务而设计

通过理解不同的 RNN 架构及其应用，你可以设计能够有效应对广泛序列任务的模型。记住，在选择架构时要仔细考虑数据的特征和任务的具体需求。通过实践和实验，你将熟练掌握为各种实际应用构建强大序列模型的技能。

## 6.4 实际应用：情感分析


 
你已经探索了 RNN 的世界，并学习了如何构建不同的架构。现在是时候通过一个经典的序列任务来实践你的知识了：**情感分析**！你可以把情感分析理解为教会计算机理解人类情感。它涉及将文本分类为表达积极、消极或中性的情感。这对公司和组织来说很有价值，可以帮助他们根据消费者和客户的反馈来改进。这是 RNN 的一个常见且重要的应用，由于其帮助个人和企业的潜力而具有巨大价值。本节将指导你使用 PyTorch 构建一个情感分析模型，从数据加载和预处理到模型训练和评估。

### 理解情感分析任务

情感分析是一项具有挑战性的任务，因为它需要理解人类语言的细微差别，包括讽刺、反讽和文化背景。RNN 非常适合这项任务，因为它们可以捕捉句子中单词之间的序列依赖关系，并学习识别与不同情感相关的模式。

### 使用 RNN 进行情感分析的基本步骤

1. 数据加载与预处理：加载数据集并应用适当的预处理技术，包括分词和填充。

2. 词汇表创建：创建一个词汇表，将每个词元映射到唯一的整数索引。

3. 模型定义：定义 RNN 架构。除此之外，你还可以使用线性网络来帮助处理输出并连接结果。

4. 训练循环：实现训练循环，包括前向传播、损失计算、反向传播和优化步骤。

5. 评估：使用适当的评估指标在验证数据集上评估模型的性能。

在这些代码中，这些步骤一起执行，以提供一个展示关键实现的实现：

```python
import torch

import torch.nn as nn

from torch.utils.data import Dataset, DataLoader

from torchtext.data import get_tokenizer

from torchtext.vocab import build_vocab_from_iterator

# 1\. Define the dataset

# Dataset and DataLoader (as defined previously) go here, for the sake of brevity.

# This portion also requires the `load_data` function

class TextClassificationDataset(Dataset):

    def __init__(self, data, labels, vocab, tokenizer):
        self.data = data
        self.labels = labels
        self.vocab = vocab
        self.tokenizer = tokenizer

    def __len__(self):
        return len(self.labels)

    def __getitem__(self, idx):
        text = self.data[idx]
        label = self.labels[idx]
        text_data = torch.tensor([self.vocab[token] for token in self.tokenizer(text)])
        return text_data, label

# 2\. Define the tokenizer, vocab, and processing functions

# load data function to pull a row from the source dataset to make this simple

def load_data(train_test = "train"):
    if train_test == "test":
        row = 1
    else:
        row = 0
    data_csv, test_csv = train_urls
    if train_test == "test":
        csv_path = test_csv
    else:
        csv_path = data_csv
    with open(csv_path, encoding="utf8") as f:
        data = f.readlines()
    split = []
    for single_split in data[1:]: # To skip column headers
        split.append(single_split.split(','))
    label_list = []
    desc_list = []
    for line in split:
        label = line[0].replace('"', '') # To scrub for " chars
        desc = line[2].replace('"', '') # To scrub for " chars
        label_list.append(int(label))
        desc_list.append(desc)
    return desc_list, label_list

# 2\. Tokenize

tokenizer = get_tokenizer("basic_english") # Built-in tokenizer for eng

data, labels = load_data()

tokens_it = map(tokenizer, data)

# 3\. Build Vocabulary

vocab = build_vocab_from_iterator(tokens_it, min_freq = 2, specials = ["<UNK>"])

vocab.set_default_index(vocab["<UNK>"])

# Print values and labels for our understanding.

print(vocab['the'])

print(labels[0])

def data_process(raw_text_iter, raw_label_iter):
    data = []
    labels = []
    for (raw_text, raw_label) in zip(raw_text_iter, raw_label_iter): #Combine them
        text_data = torch.tensor([vocab[token] for token in tokenizer(raw_text)]) # Turn tokens to indicies of vector
        labels.append(raw_label - 1)
        data.append(text_data)
    return data, labels

train_data, train_labels = data_process(data, labels) #Process train to make it trainable.

def generate_batch(batch):
    label = torch.tensor([entry[1] for entry in batch])
    text = [entry[0] for entry in batch]
    padding_value = 0  # Pad with a value that represents "no word"
    padded_text = nn.utils.rnn.pad_sequence(text, batch_first=True, padding_value=padding_value)
    return padded_text, label

#Check Dataloader values

from torch.utils.data import DataLoader

train_dataset = list(zip(train_data, train_labels))

batch_size = 64

train_iter = DataLoader(train_dataset, batch_size=batch_size,
                        shuffle=False, collate_fn=generate_batch)

# Test the NN is working, print some values.

for text, label in train_iter:
    print('Shape of text: {}'.format(text.shape))
    print('Shape of label: {}'.format(label.shape))
    break

# 2\. Define the tokenizer, vocab, and processing functions

# (Tokenizer and vocab from the preprocessing part)

# 3\. Define the model

class RNNModel(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim, num_class):
        super(RNNModel, self).__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.rnn = nn.RNN(embed_dim, hidden_dim, batch_first=True)
        self.fc = nn.Linear(hidden_dim, num_class)

    def forward(self, text):
        embedded = self.embedding(text)
        output, hidden = self.rnn(embedded)
        # output (batch, seq_len, hidden_size)
        # hidden (batch, hidden_size)
        return self.fc(output[:, -1, :])

# 4\. Instantiate the model, loss function, and optimizer

vocab_size = len(vocab)

embed_dim = 64

hidden_dim = 32

num_class = 4

model = RNNModel(vocab_size, embed_dim, hidden_dim, num_class)

criterion = nn.CrossEntropyLoss()

optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

# 5\. Define the training loop

def train(dataloader, model, optimizer, criterion, device):
    model.train()
    total_acc, total_count = 0, 0
    log_interval = 500
    for idx, (text, label) in enumerate(dataloader):
        optimizer.zero_grad()
        text, label = text.to(device), label.to(device)
        output = model(text)
        loss = criterion(output, label)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 0.1)
        optimizer.step()
        total_acc += (output.argmax(1) == label).sum().item()
        total_count += label.size(0)
        if idx % log_interval == 0 and idx > 0:
            print(f'| epoch {epoch:3d} | {idx:5d}/{len(dataloader):5d} batches '
                  f'| accuracy {total_acc/total_count:8.3f}')

def evaluate(dataloader, model, criterion, device):
    model.eval()
    total_acc, total_count = 0, 0
    with torch.no_grad():
        for idx, (text, label) in enumerate(dataloader):
            text, label = text.to(device), label.to(device)
            predicted_label = model(text)
            loss = criterion(predicted_label, label)
            total_acc += (predicted_label.argmax(1) == label).sum().item()
            total_count += label.size(0)
    return total_acc/total_count

# 6\. Train the model

if torch.cuda.is_available():
    device = torch.device("cuda")
else:
    device = torch.device("cpu")

model = model.to(device)

optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

criterion = nn.CrossEntropyLoss().to(device)

epochs = 10

for epoch in range(1, epochs + 1):
    epoch_start_time = time.time()
    train(train_iter, model, optimizer, criterion, device) # Added device
    accu_val = evaluate(train_iter, model, criterion, device) # Added device
    print('-' * 59)
    print(f'| epoch {epoch:3d} | time: {(time.time() - epoch_start_time):5.2f}s '
          f'| valid accuracy {accu_val:8.3f} ')
    print('-' * 59)
```

- `Dataset` 创建：我们使用之前的方法来创建和应用这个数据集。请务必查看 dataloader 代码中的 `collate_fn`！

- 分词和词汇化：对于这个例子，词汇表大小可以调整，以处理大多数相关的词元。


 
 *   RNN 模型设置：使用了一个名为 `RNNModel` 的示例类。

*   训练实现：实现了训练流程，采用标准实践来设置和迁移相关数据以确保成功。

#### 专家点评：预训练词嵌入的强大威力

模型定义中的 `nn.Embedding` 层为词汇表中的每个词元学习一个向量表示（嵌入）。虽然这种方法有效，但模型在运行过程中也需要训练并学习最佳关联。

为了提升该模型的性能并加速训练过程，可以利用预训练词嵌入，例如 Word2Vec、GloVe 或 FastText。这些预训练嵌入基于海量文本数据训练而成，能够捕捉丰富的词语语义信息。还需注意，使用这类嵌入可能会产生许可限制！

使用预训练词嵌入的步骤如下：

1.  下载预训练嵌入。
2.  使用预训练嵌入创建嵌入矩阵。
3.  使用预训练嵌入矩阵初始化 `nn.Embedding` 层。
4.  可选择冻结嵌入层，防止预训练嵌入在训练过程中被更新。

**个人见解：** 在早期的 NLP 项目中，手动加载这些嵌入参数需要大量繁琐的工作。如今，这种做法已更为普遍。我仍然会偶尔亲自操作，因为理解这一步骤中的数据转换，有助于更深入地理解模型在训练过程中的运作方式。

#### 总结

综合所学知识，你已经构建了一个从文本数据中处理情感的神经网络！如果成功完成了搭建，这绝非易事。运用这些新技能，你已经为设计自己的模型奠定了基础。

# 第 7 章：基于 Transformer 的自然语言处理（NLP）

你已经探索了 RNN 在处理序列数据方面的强大能力。现在，准备进入基于 Transformer 的 NLP 新时代吧！将 Transformer 视为语言处理方式的范式转变。与按顺序处理文本的 RNN 不同，Transformer 并行处理整个序列，使其能够捕捉长距离依赖关系，并在广泛的 NLP 任务上达到最先进的性能。本章将向你介绍革命性的 Transformer 架构、注意力机制的魔力、如何使用 BERT、RoBERTa 和 GPT 等预训练语言模型，以及如何针对特定 NLP 任务微调这些模型。准备好解锁 NLP 的全新威力吧！

## 7.1 Transformer 与注意力机制简介

准备好开启一段令人脑洞大开的旅程，深入了解重新定义自然语言处理的架构：Transformer。RNN 为序列处理带来了记忆能力，而 Transformer 则引入了一种全新的方法：并行处理与注意力机制的强大威力。将注意力想象成一束聚光灯，让模型在预测时聚焦于输入中最相关的部分。本节将揭开 Transformer 架构和注意力机制的神秘面纱，为理解这些模型如何在广泛的 NLP 任务上取得最先进成果奠定基础。

### 超越顺序处理：Transformer 的并行威力

传统 RNN 一步一步地处理序列，这可能效率低下，并且难以捕捉长距离依赖关系。相比之下，Transformer 并行处理整个输入序列，使其能够捕捉序列中任意距离词语之间的关系。

这种并行处理是通过自注意力机制实现的。

### 自注意力的聚光灯

自注意力机制允许模型在处理每个词时关注输入序列的不同部分。对于输入序列中的每个词，自注意力机制计算一组注意力权重，指示模型应该对序列中其他每个词给予多少关注。然后，这些注意力权重用于计算词嵌入的加权和，产生每个词的上下文感知表示。

为了更好地理解自注意力机制，我们需要定义一些关键术语：

*   **查询（Query, Q）：** 正在处理的当前词的表示。
*   **键（Key, K）：** 输入序列中每个词的表示。
*   **值（Value, V）：** 输入序列中每个词的表示，用于计算上下文感知表示。

注意力权重的计算步骤如下：

1.  **计算注意力分数：** 注意力分数通过查询向量与每个键向量的点积计算得到：

    ```
    attention_scores = Q @ K.T
    ```

2.  **缩放注意力分数：** 对注意力分数进行缩放，防止其过大导致训练不稳定：

    ```
    scaled_attention_scores = attention_scores / sqrt(d_k)
    ```

    其中 `d_k` 是键向量的维度。

3.  **应用 Softmax：** 将缩放后的注意力分数通过 softmax 函数得到注意力权重：

    ```
    attention_weights = softmax(scaled_attention_scores)
    ```

4.  **计算上下文向量：** 使用注意力权重作为权重，对值向量进行加权求和得到上下文向量：

    ```
    context_vector = attention_weights @ V
    ```

上下文向量表示在序列中其他词上下文中的输入词。它捕捉了当前词与序列中其他词之间的关系。然后，该向量被传递到前馈网络，为每个位置生成输出。这个前馈网络在每个位置分别且相同地应用。它还依赖位置编码来处理序列数据。

### 可视化注意力：看见模型的关注点

注意力机制最吸引人的方面之一是其可解释 widely 性。通过可视化注意力权重，你可以深入了解模型在处理序列时聚焦于何处。这有助于理解模型如何做出预测，并为调试和改进模型提供宝贵信息。

#### 专家点评：从注意力到自注意力

Transformer 的关键创新在于从传统注意力机制（关注外部上下文）转向自注意力，即模型关注自身的输入序列。这使得模型能够学习序列内词与词之间的关系，而无需依赖外部信息。自注意力层可以组合使用或多次使用以提升性能。

### 位置编码

与 RNN 不同，Transformer 是无状态的。因此，为了赋予其顺序概念，存在位置编码。它使序列中的时间步在 Transformer 模型的每一层中都明确可用。一种常见的方法使用 `sin` 和 `cos`：

*   `PE(pos,2i) = sin(pos/(10000^(2i/d_model)))`
*   `PE(pos,2i+1) = cos(pos/(10000^(2i/d_model)))`

然后，这些值直接加到编码/嵌入上进行训练。

### 多头注意力：捕捉多样化关系

为了捕捉更广泛的词间关系，Transformer 架构使用多头注意力。这涉及并行使用多个注意力头，每个头拥有自己的查询、键和值向量。每个注意力头学习关注输入序列的不同方面，使模型能够捕捉更全面的数据表示。

**个人见解：** 我最初对注意力机制背后的数学感到畏惧，但后来意识到核心概念其实相当直观。模型只是在学习预测时聚焦于输入中最相关的部分，正如人类处理信息时所做的那样。

#### 总结：NLP 的范式转变


 
Transformer 架构和注意力机制彻底改变了 NLP 领域。通过并行处理序列并选择性地关注输入中最相关的部分，Transformer 在广泛的任务上取得了最先进的成果。这标志着从传统 RNN 技术的重大转变，而 RNN 此前长期占据主导地位。

## 7.2 使用预训练语言模型（BERT、RoBERTa、GPT）

你已经掌握了 Transformer 和注意力机制的基础知识。现在，是时候通过预训练语言模型（PLM）释放它们的全部潜力了。可以把 PLM 想象成拥有复杂语言的作弊码。从头训练最先进的语言模型需要大量的数据和计算资源。预训练模型提供了一条捷径，为各种 NLP 任务提供了强大的起点。本节将指导你使用一些最具影响力的 PLM——BERT、RoBERTa 和 GPT——并演示如何利用 Hugging Face `transformers` 库来运用它们。

### 预训练语言模型的兴起：从海量数据中学习

预训练语言模型使用自监督学习技术在庞大的文本数据集（例如，维基百科、书籍、网页）上进行训练。这意味着模型被训练来预测输入数据本身的部分内容，而无需标注数据。例如，模型可能被训练来预测句子中缺失的单词（掩码语言建模）或预测文档中的下一个句子（下一句预测）。在此过程中，神经网络至少在某种程度上学习了所研究语言的结构和模式。

预训练的好处是巨大的：

* **减少训练时间：** 微调预训练模型通常比从头训练模型需要显著更少的训练时间。
* **提升性能：** 预训练模型通常比从头训练的模型表现更好，尤其是在数据有限的情况下。
* **泛化能力：** 预训练模型已经学习了语言的通用特征，使其对输入数据的变化更加鲁棒。

### NLP 的三大巨头：BERT、RoBERTa 和 GPT

以下是三种最具影响力的 PLM 的详细介绍：

* **BERT（Bidirectional Encoder Representations from Transformers，基于 Transformer 的双向编码器表示）：** BERT 使用双向 Transformer 编码器来学习单词的上下文表示。这意味着它在生成每个单词的表示时会同时考虑该单词的左侧和右侧上下文。BERT 特别适合需要理解单词在上下文中含义的任务，如问答和情感分析。它具体学习到什么，取决于它为数据集加载了哪些预训练权重。
* **RoBERTa（A Robustly Optimized BERT Pretraining Approach，稳健优化的 BERT 预训练方法）：** RoBERTa 是 BERT 的增强版本，使用更大的数据集和更稳健的训练程序。RoBERTa 通常通过在这些先前结果的基础上构建而表现更好。
* **GPT（Generative Pre-trained Transformer，生成式预训练 Transformer）：** GPT 使用 Transformer 解码器来生成文本。它特别适合文本生成、翻译和摘要等任务。

### Hugging Face Transformers：通往 PLM 的大门

Hugging Face 的 `transformers` 库简化了在 PyTorch 中加载和使用预训练语言模型的过程。它提供了访问广泛 PLM 的统一 API，使实验不同模型和找到最适合你任务的模型变得容易。它实现了即插即用，同时提供了足够的控制。建议同时安装 `accelerate`，以便更多方式使用该代码。

#### 安装：

```
pip install transformers accelerate
```

#### 加载预训练模型和分词器：

```python
from transformers import AutoTokenizer, AutoModel

# Choose a model name (explore the Hugging Face Model Hub: https://huggingface.co/models)
model_name = "bert-base-uncased"  # Or "roberta-base", "gpt2", etc.

# Load the tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Load the model
model = AutoModel.from_pretrained(model_name)

print(model) # Print model code to inspect.
```

这段代码加载了预训练的 BERT 模型（`"bert-base-uncased"`）及其对应的分词器。分词器用于将文本转换为模型可以理解的数字标记。

`AutoTokenizer` 和 `AutoModel` 类自动检测模型类型并加载相应的类。

#### 专家点评：为你的任务选择合适的模型

选择合适的预训练语言模型对于在任务上取得最佳性能至关重要。考虑以下因素：

* **任务类型：** BERT 和 RoBERTa 通常非常适合需要理解单词上下文的任务，如问答、情感分析和文本分类。GPT 更适合涉及文本生成的任务。
* **模型大小：** 较大的模型通常表现更好，但需要更多的计算资源。如果资源有限，考虑使用较小的模型，如 `"bert-base-uncased"` 或 `"distilbert-base-uncased"`。
* **数据集大小：** 如果你有非常大的数据集，微调较大的模型可能会获得更好的性能。如果数据集较小，通常最好从小模型开始，以避免过拟合。
* **实验：** 先按照之前的方式设置模型。之后，测试所有合适的模型并选择最匹配的一个。

### 从文本中提取特征：

要使用 extract features from text:

要使用预训练模型，你首先需要对输入文本进行分词，并将其转换为模型可以理解的数字表示。然后，你可以将分词后的文本传递给模型以获得隐藏状态，这些隐藏状态代表文本中单词的上下文嵌入。然后，网络返回代表嵌入的向量。它们的设计使得向量的数学运算可以表示数据集中的单词。学习它们的最佳方法是进行实验。

```python
from transformers import AutoTokenizer, AutoModel
import torch

# Use the same models and tokens from before
model_name = "bert-base-uncased"  # Or "roberta-base", "gpt2", etc.

tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModel.from_pretrained(model_name)

# Define the input text
text = "This is a sample sentence to encode."

# Tokenize the text
inputs = tokenizer(text, return_tensors="pt") #, padding=True, truncation=True, max_length=128)

# Get the hidden states from the model
with torch.no_grad(): # Set this to be torch.no_grad, else it will train the models without being called upon
    outputs = model(**inputs) # put data from before for tokenization
    hidden_states = outputs.last_hidden_state

# Print the shape of the hidden states
print("Hidden States Shape:", hidden_states.shape)
```

这段代码使用预训练分词器对输入文本进行分词，然后将分词后的文本传递给预训练模型。然后，该输出被用于 `hidden_states`

#### 最先进技术的力量：

凭借这项技能，你本质上已经构建了一个即插即用的 API，让你可以使用最前沿的自然语言处理技术。这些模型会随着时间的推移变得越来越好，这意味着你将更容易获得更加惊人的成果——而且它可以完美融入你的项目中。

#### 总结

BERT、RoBERTa 和 GPT 等预训练语言模型彻底改变了 NLP 领域，为广泛的任务提供了强大的起点。通过了解如何使用 `transformers` 库加载和使用这些模型，你可以利用从海量数据中获得的知识，以最小的努力取得最先进的成果。确保为你的具体用例选择最佳模型。

## 7.3 针对 NLP 任务微调 Transformer：文本分类、命名实体识别


 
你已经学会了如何加载和利用预训练的 Transformers。现在，是时候通过针对特定 NLP 任务进行微调，将它们提升到新的水平了。可以把微调理解为将一辆高性能跑车针对特定赛道进行定制——你在利用其核心动力的同时，进行调整以优化其在特定挑战中的表现。本节将指导你针对两项重要的 NLP 任务进行 Transformers 微调：文本分类和命名实体识别（NER）。

### 微调的力量：适配特定数据集

虽然预训练语言模型掌握了通用的语言知识，但微调能够让你将这些知识适配到特定的任务和数据集上。这可以显著提升性能，并减少训练所需的数据量。微调能够实现专业化性能，而这通常是通用应用无法达到的。

### 两项关键 NLP 任务

- **文本分类**：为文本文档分配类别或标签（例如，情感分析、主题分类、垃圾邮件检测）。之前简单的 RNN 也能做到——而现在你有了更强大的工具来完成这项任务。

- **命名实体识别（NER）**：识别并分类文本中的命名实体，如人物、组织、地点和日期。NER 可用于从非结构化文本中提取结构化信息。

让我们分别来考察它们：

### 文本分类实现

```
from transformers import AutoTokenizer, AutoModelForSequenceClassification
from torch.optim import AdamW
from torch.utils.data import DataLoader
import torch
import torch.nn as nn

# Replace with data from text files
class CustomDataset(torch.utils.data.Dataset): # Build this for your actual implementation.
    def __init__(self, encodings, labels):
        self.encodings = encodings
        self.labels = labels

    def __getitem__(self, idx): # Pull one result with an id
        item = {key: torch.tensor(val[idx]) for key, val in self.encodings.items()}
        item['labels'] = torch.tensor(self.labels[idx])
        return item

    def __len__(self):
        return len(self.labels)

# 0. Pre setup
model_name = 'bert-base-uncased' # Choose your poison
tokenizer = AutoTokenizer.from_pretrained(model_name) # Set the token
model = AutoModelForSequenceClassification.from_pretrained(model_name, num_labels=2) # Set the model

# Create the Data set for training.
# Add code to load text data here. Use real numbers or encode with "encode" if you can. This data may not exist.
train_texts = ["Sample 1 This was amazing", "Sample 2 This was horrific", "Sample 3 Good work!", "Sample 4 This was awful"]
train_labels = [1, 0, 1, 0] # Sample NN to set positive/negative.
test_texts = ["Test 1 was really good", "Test 2 was trash"]
test_labels = [1, 0]

# 1. Set up the token and sizes
train_encodings = tokenizer(train_texts, truncation=True, padding=True) # This was training to a model.
test_encodings = tokenizer(test_texts, truncation=True, padding=True)

# Load Data Set.
train_dataset = CustomDataset(train_encodings, train_labels) # For actual implementation, see before for Dataloaders
test_dataset = CustomDataset(test_encodings, test_labels)

# 2. Settings
# This has to match what the code is expecting!
batch_size = 8
train_loader = DataLoader(train_dataset, batch_size=batch_size, shuffle=True)
test_loader = DataLoader(test_dataset, batch_size=batch_size)

# 3. Select Compute Devices (select GPU or CPU)
if torch.cuda.is_available(): # Set the device to the GPU that we are using!
    device = torch.device("cuda")
else:
    device = torch.device("cpu")
model.to(device)

# 4. Train the NN
optimizer = AdamW(model.parameters(), lr=5e-5) # Some settings and how to handle it.
num_epochs = 3 # Test. Should increase for more.
model.train() # NN
for epoch in range(num_epochs):
    for batch in train_loader: # All the train iterations and what we are doing.
        optimizer.zero_grad() # Set to a non-trained NN
        input_ids = batch['input_ids'].to(device)
        attention_mask = batch['attention_mask'].to(device)
        labels = batch['labels'].to(device)
        outputs = model(input_ids, attention_mask=attention_mask, labels=labels)
        loss = outputs.loss
        loss.backward() # Apply back propagation.
        optimizer.step()
print("Finished Training")

# Test results (make it more robust for production)
model.eval()
for batch in test_loader:
    with torch.no_grad():
        input_ids = batch['input_ids'].to(device)
        attention_mask = batch['attention_mask'].to(device)
        labels = batch['labels'].to(device)
        outputs = model(input_ids, attention_mask=attention_mask)
        predictions = torch.argmax(outputs.logits, dim=-1)
        # Add to this and make a more robust checker.
        print('Test results = ', predictions)
```

### NER: 命名实体识别实现

```
from transformers import AutoTokenizer, AutoModelForTokenClassification
from torch.optim import AdamW
from torch.utils.data import DataLoader
import torch
import torch.nn as nn

# Code will take a text file, the goal is to load that text file and turn that into correct text file, and work for that text file.

# Step 1. Modify the dataset
class NERDataset(torch.utils.data.Dataset):
    def __init__(self, encodings, labels):
        self.encodings = encodings # This is for text entry, as was shown previously, such as input_ids and attention mask
        self.labels = labels #This is for the locations of words.

    def __getitem__(self, idx):
        item = {key: torch.tensor(val[idx]) for key, val in self.encodings.items()} # The list has to have multiple entries to do this.
        item['labels'] = torch.tensor(self.labels[idx])
        return item

    def __len__(self):
        return len(self.labels)

# Step 2. Define the text to follow
# Replace with the data in the proper format to make work.
text = [
    "I visited London with John to meet with Jeff.",
    "Jeff is going to check out where London actually is."
]

labels = [
    [
        0, #I
        0, #visited
        1, #London
        0, #with
        1, #John
        0, #to
        0, #meet
        0, #with
        1 #Jeff
    ],
    [
        1, #Jeff
        0, #is
        0, #going
        0, #to
        0, #check
        0, #out
        0, #where
        1, #London
        0, #actually
        0 #is
    ]
]

# 3. Set model parameters.
model_name = "bert-base-uncased"  # You can try other, bigger models, such as roberta-base
tokenizer = AutoTokenizer.from_pretrained(model_name) # Add tokenizer based on the selected model.

# Use different labels based on if you will set the other labels up. This is just binary/not binary.
model = AutoModelForTokenClassification.from_pretrained(model_name, num_labels=2)

encodings = tokenizer(text, is_split_into_words=False, return_offsets_mapping=False, truncation=True, padding=True)

# This is to ensure you set back and forth conversions based on the parameters that you set.
unique_tags = set(tag for doc in labels for tag in doc)
tag2id = {tag: id for id, tag in enumerate(unique_tags)} # what are these tags
id2tag = {id: tag for tag, id in tag2id.items()}

# Make the tag file more useful to the actual tokenizer.
def encode_tags(tags, encodings):
    labels = [[tag2id[tag] for tag in doc] for doc, tag in zip(tags, encodings.encodings)]
    encoded_labels = []
    for doc_labels, doc_offset in zip(labels, encodings.offset_mapping):
        # create an empty array of -100
        arr = np.ones(len(doc_offset), dtype=int) * -100 # what is the right number to mark it as ignored?
        # set labels whose first offset position is 0 and the second is not 0
        arr[(np.array(doc_offset)[:,0] == 0) & (np.array(doc_offset)[:,1] != 0)] = doc_labels
        encoded_labels.append(arr.tolist())
    return encoded_labels

# What are all the tag details and information.
encoded_labels = encode_tags(labels, encodings)

# Finally make it into a tag
dataset = NERDataset(encodings, encoded_labels)

# Load this for training
loader = DataLoader(dataset, batch_size=4, shuffle=True) # Only small batch, test env.

# Enable GPU training, if there is one
device = torch.device('cuda') if torch.cuda.is_available() else torch.device('cpu')

#Set as the same type,
model.to(device) # Load Model
```


 
 `model.train()` # 将模型设置为训练模式

`optim = AdamW(model.parameters(), lr=5e-5)` # 设置参数

## 4. 运行模型

### 加载神经网络模型

`num_epochs = 3` # 加载什么神经网络

### 执行模型

```python
for epoch in range(num_epochs):
    #Iterate
    for batch in loader:
        optim.zero_grad() #Clear
        input_ids = batch['input_ids'].to(device) #Load again
        attention_mask = batch['attention_mask'].to(device)
        labels = batch['labels'].to(device)
        #Print
        outputs = model(input_ids, attention_mask=attention_mask, labels=labels) #Load
        loss = outputs[0]
        loss.backward() #Load
        #Optimize and perform
        optim.step() #Optimize
```

### 检查批次中的结果和数值！（为生产环境增强健壮性）

`model.eval()`

### 加载结果

``` Python
for batch in loader:
    with torch.no_grad():
        input_ids = batch['input_ids'].to(device) #Load again
        attention_mask = batch['attention_mask'].to(device) #Set labels and data for this type, so it will all go as is.
        outputs = model(input_ids, attention_mask=attention_mask) #Run for analysis.
        predictions = torch.argmax(outputs.logits, dim=-1) #Output the results.
        print("The Prediction is: ", [id2tag[t.item()] for t in predictions[0]])
```

这是一个更复杂且冗长的代码实现。第一步的主要工作是创建词元及其类型。之后，数据被加载以进行处理。需要注意的几点是：

1. 加载预处理文本的设置更为复杂，因为文本必须以一种复杂的方式与其标签对齐。
2. 设置层如何映射到所有相关数据的代码使其变得更长！

#### 专家点评：评估微调模型的性能

准确评估微调模型至关重要，以确保它能很好地泛化到新数据。与之前一样，我们建议设置验证以避免偏差。我们还建议尽可能使评估代码准确且描述性强。

一些最佳实践包括：

1. 检查并确保类别数量足够高。这可能会影响结果。
2. 如果数据是基于时间的（数据在特定顺序和时间集合中很重要）——你还需要确保正确分割数据，以反映包含更新信息的结果。

**个人见解：** 微调预训练模型感觉本身就是一个完整的主题！

#### 总结

你做到了——一段关于 CNN 能做什么的深入而扎实的旅程！总有更多东西可以学习——但请继续推进。

## 7.4 实际应用：问答系统

你已经针对文本分类和命名实体识别（NER）微调了 Transformer。现在，准备好应对最令人兴奋和最具挑战性的 NLP 任务之一：问答系统！将问答（QA）视为让计算机阅读并理解文档，然后回答关于其内容的问题，就像你读完一本书的章节后所做的那样。本节将带你使用预训练 Transformer 构建问答系统，重点介绍关键步骤并提供实现最佳性能的见解。

### 目标：从上下文中提取答案

问答的目标是在给定上下文（例如，一段文本、一个文档）中找到问题的答案。模型接收问题和上下文作为输入，必须识别上下文中回答该问题的文本跨度。成功问答的关键在于深入理解和应用这些信息。

### 利用预训练 Transformer 进行问答

预训练 Transformer，特别是那些以问答为目标训练的模型，非常适合这项任务，因为它们已经学会了表示词与句子之间的关系，并对文本含义进行推理。使用预训练模型还能降低设置问答系统的难度和计算步骤。

### 使用 Transformer 进行问答的关键步骤

1. **加载预训练模型：** 加载专门为问答设计的预训练 Transformer 模型。`transformers` 库中的 `AutoModelForQuestionAnswering` 类使这变得简单。
2. **对输入进行分词：** 使用预训练分词器对问题和上下文进行分词。确保格外注意你希望包含多少处理！
3. **将输入传递给模型：** 将分词后的问题和上下文传递给模型。
4. **识别答案跨度：** 模型将为上下文中的每个词元输出两个分数：起始分数和结束分数。这些分数表示该词元是答案跨度起点或终点的可能性。
5. **提取答案：** 选择具有最高起始和结束分数的词元作为答案跨度。这些词元还应与源文本在位置上密切相关。

### 整合所有内容：代码

```python
from transformers import AutoTokenizer, AutoModelForQuestionAnswering
import torch

# Load the pre-trained BERT model for question answering
model_name = "bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForQuestionAnswering.from_pretrained(model_name) # The AutoModelForQuestionAnswering can also be customized or changed.

# Set the relevant text, as well as what question to ask it
context = "Today I went to the store for shopping. I brought a red apple for 50 cents and a can of soda for 2 dollars. " # Give it the context.
question = "How much was the apple?" # Then, the question that you have

# tokenize both to make it work.
inputs = tokenizer.encode_plus(question, context, add_special_tokens=True, return_tensors="pt")
input_ids = inputs["input_ids"].tolist()[0]

# The part that does the answering is here:
outputs = model(**inputs)
answer_start = torch.argmax(outputs.start_logits) #What word seems to be where the answer starts?
answer_end = torch.argmax(outputs.end_logits) + 1 #What word seems to be where the answer starts?

answer = tokenizer.convert_tokens_to_string(tokenizer.convert_ids_to_tokens(input_ids[answer_start:answer_end])) # Convert those tokens and create the output

print(f"Question: {question}")
print(f"Answer: {answer}")
```

这段代码通过以下方式执行问答：

1. 从 Hugging Face 加载神经网络的适当参数和模型
2. 设置文本以及问题——使用实际输入。
3. 使用预定义分词器对两者进行分词
4. 将所有内容整合到模型中，并指定问题和答案将是什么。然后我们从中提取以找到那些起始和结束词元。
5. 最后，打印出我们所拥有的值！

#### 专家点评：处理长上下文

一些 Transformer 模型的局限性在于其最大输入序列长度。如果上下文太长，你需要截断它或使用滑动窗口等技术将其分块处理。这可能会影响模型的准确性，特别是当问题的答案位于截断上下文的开头或结尾附近时。另一件需要注意的事情是分词器处理数据时的行为。重要的是不要假设，而要验证其输出。

**个人见解：** 当我第一次实现问答系统时，我在处理长上下文方面遇到了困难。我意识到模型在需要跨多个段落进行推理的问题上表现不佳。通过尝试不同的截断和滑动窗口策略，我能够提高模型在这些问题上的性能。

#### 处理问答结果的最佳实践

由于没有梯度，神经网络只是输出答案，因此你需要对响应进行一些额外的检查。测试以下内容很重要：

- 问答系统是否提取了结果？
- 结果是否实际对应？
- 模型是否有多个需要解析的相关答案？
- 模型的置信度是否与实际情况匹配？

#### 总结


 
问答是 Transformer 的一个具有挑战性但令人兴奋的应用。通过理解如何加载和使用用于问答的预训练模型，你可以构建能够自动回答各种主题问题的系统。记得处理长上下文，尝试不同的微调策略，并利用注意力机制的可解释性来深入了解模型如何处理数据。

# 第 8 章：生成对抗网络（GANs）

准备好进入创造力的领域吧！将生成对抗网络（GANs）想象成一对神经网络，它们陷入了一场引人入胜的猫鼠游戏。一个网络，即生成器，试图创建逼真的假数据；而另一个，即判别器，则试图区分假数据和真实数据。通过这种对抗过程，两个网络都会随着时间的推移不断改进，最终使生成器能够创建出极其逼真的合成数据。本章将向你介绍 GAN 架构、训练 GAN 的挑战、不同的 GAN 变体，以及如何使用 GAN 进行图像生成和增强。让我们深入生成建模的世界吧！

## 8.1 GAN 架构：生成器与判别器

准备好探索生成对抗网络（GANs）的迷人世界，在这里两个神经网络不断博弈，以创建和识别逼真的数据。该架构的核心是两个关键组件：生成器和判别器。将它们视为两股对立的力量，每一方都推动另一方改进。生成器是制造赝品以欺骗判别器的"艺术家"，而判别器是识别赝品的"检测器"。随着模型的训练，两个神经网络都会提升自己的能力。理解这些组件及其交互方式是理解 GAN 工作原理的关键。

### 生成器：造假大师

生成器的任务是创建与真实数据无法区分的合成数据。它以随机噪声作为输入，并将其转换为假数据样本。生成器的目标是学习真实数据的底层分布，以便生成看起来逼真的新样本。

#### 从噪声到现实

生成器的输入通常是从简单分布（如高斯分布）中采样的随机向量。这个随机向量通常被称为潜向量或噪声向量，它为生成器提供了创造多样化输出的随机性来源。

#### 映射过程

生成器通常由一系列层组成，如全连接层或卷积层，这些层将潜向量转换为假数据样本。生成器的架构取决于正在生成的数据类型。例如，在生成图像时，通常使用卷积层来捕捉像素之间的空间关系。

以下是构建生成器的模板：

```python
import torch
import torch.nn as nn
import numpy as np

# This is just a template, feel free to test and make changes.
class Generator(nn.Module):
    def __init__(self, latent_dim, img_shape): # Set params for all nodes used and implemented.
        super().__init__()
        self.img_shape = img_shape # set dimensions for the image and how to encode it.

    def block(in_feat, out_feat, normalize=True):
        layers = [nn.Linear(in_feat, out_feat)] # Set NN
        if normalize:
            layers.append(nn.BatchNorm1d(out_feat, 0.8)) # Batch Norm (not to overfit or lean too much in 1 result only)
        layers.append(nn.LeakyReLU(0.2, inplace=True)) # Set LeakyRelu
        return layers

    self.model = nn.Sequential( # Here we have the actual logic of how to implement.
        *block(latent_dim, 128, normalize=False), # Normalize the data set.
        *block(128, 256), # Block the data sets to reduce dimensionality.
        *block(256, 512),
        *block(512, 1024),
        nn.Linear(1024, int(np.prod(img_shape))), # What comes out needs to match input for later steps
        nn.Tanh() # Tanh to the resulting data set to make it fit.
    )

    def forward(self, z): # What to do
        img = self.model(z) # Process the set Z
        img = img.view(img.size(0), *self.img_shape) # Set as an image to see.
        return img
```

### 判别器：艺术评论家

判别器的任务是区分来自训练数据集的真实数据和生成器生成的假数据。它接收一个数据样本作为输入，并输出一个概率，指示该样本是真实的还是假的。判别器的目标是学会识别真实数据和假数据之间的细微差别。

#### 从数据到判断

判别器的输入是一个数据样本，可以是来自训练数据集的真实数据样本，也可以是生成器生成的假数据样本。为此，目标是将图像输入。之后，判别结果有什么——一个 sigmoid！如果是 1，意味着这是一个假数据集。否则如果是 0，那么它就是真实的。

#### 决策过程

判别器通常由一系列层组成，如全连接层或卷积层，这些层从输入数据样本中提取特征。判别器的架构取决于正在分析的数据类型。例如，对于图像数据，通常使用卷积层来输出像素之间的空间关系。

前面的架构如下所示：

```python
class Discriminator(nn.Module):
    def __init__(self, img_shape): # set image shapes
        super().__init__()
        self.model = nn.Sequential(
            nn.Linear(int(np.prod(img_shape)), 512), # Setup
            nn.LeakyReLU(0.2, inplace=True), # Setup Layer 2 (LRelu to add a nonlinearity to the model)
            nn.Linear(512, 256),  #Setup 3 -Linear to map the data from 512 units to 256.
            nn.LeakyReLU(0.2, inplace=True),  # LeakyReLU
            nn.Linear(256, 1), # Linearly map from 256 units to a single value, probably whether it is or is not
            nn.Sigmoid() #Sigmoid activation to constrain outputs
        )

    def forward(self, img):
        img_flat = img.view(img.size(0), -1) # flatten the data
        validity = self.model(img_flat)  # Run
        return validity
```

### 对抗之舞：零和博弈

生成器和判别器在零和博弈中同时训练。这通常被称为对抗性的，因为它以相互竞争的目标来奖励双方。

- 生成器试图通过生成与真实数据无法区分的假数据来欺骗判别器。生成器的训练目标是最小化判别器区分真实数据和假数据的能力。
- 判别器试图正确分类真实数据和假数据。判别器的训练目标是最大化其区分真实数据和假数据的能力。

正是这种对抗过程驱动生成器创建越来越逼真的数据样本。随着判别器越来越擅长识别假数据，生成器被迫创造出更具说服力的赝品。

#### 专家点评：平衡训练艺术

成功训练 GAN 需要仔细平衡生成器和判别器的训练。如果判别器变得太强太快，生成器将难以学习，可能会崩溃为生成有限的输出集合（模式崩溃）。另一方面，如果生成器变得太强太快，判别器将无法提供有意义的反馈，训练过程将变得不稳定。目前没有太多好的技术来应对这些问题，因此从简单开始并进行实验是很有帮助的。

#### 个人见解

在本章中，所有单独的动态部分都需要检查——这确实强调了为什么隔离和测试是如此有用！这一步也不例外。设定一个简单的目标，检查工作，然后继续前进。

#### 总结：生成建模的基础


 
生成器和判别器是生成对抗网络（Generative Adversarial Networks）的基本组成部分。通过理解这两个网络如何协同工作，你可以释放 GAN 的强大能力，生成逼真的数据、执行图像到图像的转换等等。然而，要让所有部分正确运行需要付出大量努力。

## 8.2 训练 GAN：挑战与技术

你已经构建好了生成器和判别器，准备创造令人惊叹的合成数据。然而，训练 GAN 并非总是一帆风顺。生成器与判别器之间的对抗动态可能导致各种挑战，需要仔细关注和巧妙的技巧。本节将探讨 GAN 训练中的常见挑战，并为你提供实用的策略来克服它们，确保你的 GAN 学会生成高质量且多样化的输出。

### 险恶的 terrain：常见的 GAN 训练挑战

GAN 训练 notoriously 不稳定，而且很难做到正确。以下是你将遇到的一些最常见挑战：

*   **模式崩溃（Mode Collapse）**：当生成器学会只生成有限的一组输出时，就会发生这种情况，无法捕捉数据分布的完整多样性。生成器实际上找到了几个能欺骗判别器的"甜蜜点"，但它从未学会生成更广泛的真实样本。

*   **梯度消失（Vanishing Gradients）**：判别器变得过于擅长区分真实数据和虚假数据，导致生成器的梯度消失。这阻止了生成器的学习，因为它从判别器那里收不到有用的反馈。生成器制造的伪造品被检测器正确识别，但它不知道该如何制造更好的伪造品。

*   **不收敛（Non-Convergence）**：训练过程剧烈振荡，无法达到稳定的解决方案。生成器和判别器不断互相追逐，但两者都从未找到好的策略。神经网络不是在"学习"，而是两个神经网络只是在学习随机猜测。

### 生存指南：稳定 GAN 训练的技术

成功训练 GAN 需要结合仔细的架构设计、超参数调优和稳定化技术。以下是一些最有效的策略，用于应对上述挑战：

*   **谨慎的初始化**：神经网络的设置方式确实很重要。需要考虑的事项之一是适当地设置权重。

*   **损失函数调优**：不同的损失函数具有不同的敏感性，可以帮助平滑从开始到结束的过渡。一个具体的例子是使用 Wasserstein 损失和 Hinge 损失。

*   **批归一化（Batch Normalization）**：批归一化可以稳定训练过程并改善收敛。它涉及将每层的激活归一化为零均值和单位方差。这有助于防止激活变得过大或过小，从而导致梯度消失。

*   **Dropout**：Dropout 可以通过在训练期间随机丢弃神经元来帮助防止过拟合。这迫使网络学习更鲁棒的特征，这些特征不依赖于任何特定的神经元。

*   **添加噪声**：向判别器的输入添加噪声可以使其对过拟合更加鲁棒，并有助于防止生成器记住训练数据。

*   **学习率调度**：在训练期间调整生成器和判别器的学习率。许多框架使用某种学习率调度器。例如，随着时间的推移降低学习率可以帮助训练过程收敛。学习率可以开始时较高，然后逐渐减小，或者以不同的方式调度。

*   **梯度裁剪（Gradient Clipping）**：裁剪梯度可以防止它们变得过大，从而导致训练不稳定。通过将数值缩放到某个阈值以下，可以防止单个值破坏其余的平衡。

*   **监控生成器和判别器损失**：在训练期间仔细监控生成器和判别器的损失。这可以帮助你识别模式崩溃和梯度消失等问题。这些指标有助于证明神经网络是否按预期工作，或者以某种不可预测的方式出错。

*   **尝试不同的架构**：你可以尝试改变神经网络的参数以提高数据处理能力。查看问题类型和可以使用的常见解决方案。

以下是一个示例代码：

```
import torch.nn as nn
import torch.optim as optim

# Loss function - Binary cross-entropy function and how well the NNs are doing,
adversarial_loss = torch.nn.BCELoss()

# Set B1 to low and adjust the speed.
b1 = 0.5
b2 = 0.999
lr = 0.0002

# Initialize generator and discriminator (assuming these exist from your setup earlier!)
generator = Generator(latent_dim, img_shape) # From 8.1 source.
discriminator = Discriminator(img_shape)

# Optimizer
optimizer_G = torch.optim.Adam(generator.parameters(), lr=lr, betas=(b1, b2)) # Generator
optimizer_D = torch.optim.Adam(discriminator.parameters(), lr=lr, betas=(b1, b2)) # Discriminator.
```

#### 专家点评：评估你的架构以获取潜在成功

通常，使用适当的指标来评估你的架构是很有用的，因为所有这些改变——添加 `BatchNorm`、不同的损失函数或新的优化方法——都可以帮助神经网络达到更高的潜力。此外，确保所有计算都是正确的，否则它们可能导致神经网络实际上朝着错误的方向获得结果。对于其中一些测试，尝试只取一个数字，而不是整个数据集，并手动运行所有内容，以确保数字与过程很好地跟踪。

#### 个人见解

在我的许多实现中，我遇到过这样的情况：运行之后，经过数小时仍然得到垃圾结果——确保程序的输入和输出能够有效扩展是很重要的！

#### 总结

训练 GAN 可能具有挑战性，但回报绝对值得付出努力。通过理解常见挑战并运用本节描述的技术，你可以 navigate GAN 训练的险恶 terrain，并创建能够生成逼真数据的强大生成模型。

## 8.3 不同的 GAN 架构：DCGAN、条件 GAN

你已经探索了基本的 GAN 架构以及训练它们的挑战。现在，是时候深入研究一些为解决这些挑战并实现新功能而开发的有影响力的变体了。本节重点介绍两种关键的 GAN 架构：`DCGAN`（深度卷积 GAN）和条件 GAN（`cGAN`），向你展示这些适应性修改如何带来更稳定的训练、更高质量的生成样本，以及对生成过程更大的控制。这些都是重要的变体，因为它们各自赋予了更多的能力。

### DCGAN：用卷积之力稳定 GAN 训练

`DCGAN`（深度卷积 GAN）是一种针对生成器和判别器模型实现的具体架构指南，旨在促进稳定可靠的训练。它效果很好，但此后许多人开发了替代方法，现在同样有效甚至更好。它主要建议：

*   在判别器和生成器中，用步长卷积或分数步长卷积替换任何池化层。

*   在生成器和判别器中都使用批归一化。

*   对于更深的架构，移除全连接的隐藏层。

*   在生成器中使用 `ReLU` 激活函数用于所有层，除了输出层使用 `Tanh`。

*   在判别器的所有层中使用 `LeakyReLU` 激活函数。

### 从基础到最佳实践：DCGAN 教给我们什么

`DCGAN` 不仅仅是一种特定的架构；它是一套最佳实践，影响了许多后续 GAN 架构的设计。通过遵循这些指南，你可以显著改善 GAN 训练的稳定性和性能。


 
以下是基本设置：

#### 生成器类

生成器类（用于 GAN）使用`LeakyRelu`来传递更多负值，并使用`TanH`返回 1 到-1 之间的值。另外需要注意，由于需要随机输入噪声，你必须指定这些输入维度以便正确传递它们。`BatchNorm1d`用作正则化，以帮助整体训练过程。

#### 判别器类

判别器类（用于 GAN）将结果展平，然后对每个给定图像给出最终判断结果。

### 条件 GAN（cGAN）：引导生成过程

虽然基本 GAN 随机生成数据样本，但条件 GAN（cGAN）允许你通过调节生成器和判别器上的标签或其他辅助信息来控制生成的数据类型。可以将其视为给 GAN 一组指令或约束来引导生成过程。这使你能够生成具有特定特征或属性的数据。

#### 从随机到控制：引导生成器

要对 GAN 进行条件化，你只需将标签或辅助信息作为输入提供给生成器和判别器。生成器学习生成与给定标签匹配的数据，而判别器学习区分真实和虚假数据，同时考虑标签信息。

以下代码片段有助于演示这一过程：

```
import torch
import torch.nn as nn

# 8.1
class Generator(nn.Module):
    def __init__(self, latent_dim, img_shape, num_classes):
        super().__init__()
        self.img_shape = img_shape
        self.latent_dim = latent_dim
        self.hidden_dim = 128
        self.num_classes = num_classes
        self.label_embedding = nn.Embedding(num_classes, num_classes)
        self.model = nn.Sequential(
            nn.Linear(latent_dim+num_classes, 128), # Also from labels to what will come
            nn.LeakyReLU(0.2), # This is also a variant of RelU
            nn.Linear(128, 256), # From more hiddensize to img_size
            nn.BatchNorm1d(256),
            nn.LeakyReLU(0.2),
            nn.Linear(256, 512), # Image size to results
            nn.BatchNorm1d(512),
            nn.LeakyReLU(0.2),
            nn.Linear(512, int(torch.prod(torch.tensor(img_shape)))), # int(torch.prod(img_shape))
            nn.Tanh()
        )

    def forward(self, noise, labels): # What to do with NN
        # Multiplex and concatenate to prepare data
        gen_input = torch.cat((self.label_embedding(labels), noise), -1)
        # Load it into code
        img = self.model(gen_input)
        # Make what we send also what we read.
        img = img.reshape(noise.shape[0], *self.img_shape)
        return img

#What about what makes something NOT real?
class Discriminator(nn.Module):
    def __init__(self, img_shape, num_classes):
        super().__init__()
        self.label_embedding = nn.Embedding(num_classes, num_classes)
        self.num_classes = num_classes
        self.model = nn.Sequential(
            nn.Linear(int(torch.prod(torch.tensor(img_shape)))+num_classes, 512), # int(torch.prod(img_shape))
            nn.LeakyReLU(0.2),
            nn.Linear(512, 256),
            nn.LeakyReLU(0.2),
            nn.Linear(256, 1), # Just 1 value, what happens
            nn.Sigmoid() # Use the sigmoid for the NN results.
        )

    def forward(self, img, labels):
        # What to do with the code
        d_input = torch.cat((img.reshape(img.shape[0], -1), self.label_embedding(labels)), -1)
        validity = self.model(d_input)
        return validity
```

#### 专家点评：了解如何组合它们以适应需求

#### 标签嵌入

该方法代码中的许多修改都依赖于设置标签是什么。这部分可能有些困难，但我会尝试通过文档使代码更清晰，并展示我建议进行修改的位置。

```
self.label_embedding = nn.Embedding(num_classes, num_classes)
```

这一部分将数字转换为嵌入值，这些值将在多个点被神经网络使用。一个同样作用于该输入的线性神经网络将有助于理解和学习。

来自训练数据：

```
noise = torch.randn(batch_size, latent_dim).to(device) # Create the noise data and send to compute device
labels = torch.randint(0, num_classes, (batch_size,)).to(device) # Create and assign the labels, but also send to the compute device
# Generate data and the parameters of this, then determine how that applies to images and how that applies to the NN itself.
fake_imgs = generator(noise, labels)
# From the Generator and the data that was already made.
validity = discriminator(fake_imgs, labels)
```

这些对模型和迭代参数的修改都至关重要。在实现这些代码部分时，始终要采取小步前进的方式，以确认结果和预期是否一致！

**个人见解：** 条件 GAN 帮助我变得非常有创意！我能够构建一个系统，通过添加标签来创建特定文本条目的图像，这让我对这些模型更加兴奋。结果可能并不完美，但总体方法可以非常容易地应用于多个数据集。

#### 总结

你已经探索了两种有影响力的 GAN 架构——DCGAN 和条件 GAN——并了解了它们如何用于提高训练稳定性、生成高质量数据以及控制生成过程。通过理解这些架构背后的原理，你可以设计出针对特定需求定制的 GAN，并取得令人印象深刻的结果。

## 8.4 实际应用：图像生成与增强

你已经探索了 GAN 的架构和训练技术。现在，让我们通过构建一个图像生成和增强系统来将这些知识付诸实践！可以将其视为将你的 GAN 从理论构造转变为用于创建新的有用图像数据的切实工具。本节将指导你使用 DCGAN 生成合成图像和增强现有数据集，展示如何增强你的图像分析项目。

### 目标：合成数据和增强数据集

GAN 在图像生成和增强方面有几个强大的应用：

*   **图像生成：** 创建类似于真实世界图像的新图像。这对于生成艺术、创建合成训练数据或探索不同的设计变体非常有用。
*   **数据增强：** 通过生成与现有图像相似的新图像来增加训练数据集的规模和多样性。这有助于提高图像分类模型的性能并防止过拟合。

需要设置之前的函数以获得最佳效果。

之前的实现——有几个重要方面需要考虑。

*   你在该设置中定义了潜在维度应该是什么。这必须有一个有效的基础，否则设置线性层的代码将无法连接。我们使用的代码将假设图像到图像的线性层。
*   下一个考虑因素是图像形状。一个好的起点是灰度图像集。

```
# A general set up to define those variables might be:
# Model to be set
latent_dim = 100 # How to translate from 1 to another.
channels = 1 # Setting greyscale only, so set to 1
img_size = 64 # Image number to use for this type of NN
img_shape = (channels, img_size, img_size)
# As part of those things.
#What is the data set up to the point after processing?
train_dataloader =   # The trainDataLoader goes here
#Use CUDA, if available
cuda = True
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
generator = Generator(latent_dim, img_shape) # Take random numbers and make fake images.
discriminator = Discriminator(img_shape) # Take real and fake images, and decide what is real and what isn't real
generator.to(device) #Load those parameters in and make the function
discriminator.to(device) #Check
# Optimizers, as used in example!
bce_loss = nn.BCELoss() #Use BCE Loss to help the process
# Load what parameters to adjust and make the speed
g_optimizer = torch.optim.Adam(generator.parameters(), lr=0.0002, betas=(0.5, 0.999)) # Generator
d_optimizer = torch.optim.Adam(discriminator.parameters(), lr=0.0002, betas=(0.5, 0.999)) # Discriminator.
```


 
在设置代码中，关于如何使用数据和参数的大部分定义已经完成。

### 训练神经网络

与之前一样，在训练 GAN 时，我们通常希望确保遵循所展示的最佳实践。按如下方式设置：

按照演示设置模型。

```python
n_epochs = 20

sample_interval = 200

dataloader =   # 在此处填入你的训练数据加载器

image_store_path = './images' # 设置所有生成图像将保存的路径

for epoch in range(n_epochs): # 循环次数

    for i, (imgs, _) in enumerate(dataloader): # 获取所有数据

        # 将图像加载到正确的计算设备，并从图像中获取实际大小。

        real_imgs = imgs.to(device)

        b_size = real_imgs.shape[0] # 获取实际批次大小，基于其工作方式。

        # 什么是真实的

        real_label = torch.ones(b_size, 1).to(device) # 真实标签也必须位于正确的计算设备上。

        fake_label = torch.zeros(b_size, 1).to(device) # 假标签同样

        # 训练判别器（判断哪些结果是真实的）

        d_optimizer.zero_grad() # 清零

        output_real = discriminator(real_imgs) # 基于图像输出的结果

        d_loss_real = bce_loss(output_real, real_label) # 设置训练损失

        d_x = output_real.mean().item() # 从所有层中获取一个数值作为答案，针对单个样本

        # 对假图像进行同样的训练。

        noise = torch.randn(b_size, latent_dim).to(device) # 批次大小来自数据集，latent_dim 来自我们指定的值

        fake_imgs = generator(noise) # 创建输出矩阵。

        output_fake = discriminator(fake_imgs) # 看看判别器如何看待，通过进行变换。

        d_loss_fake = bce_loss(output_fake, fake_label) # 测量。

        d_g_z1 = output_fake.mean().item() # 同时，保存结果。

        d_loss = d_loss_real + d_loss_fake # 添加损失并全部设置好。

        d_loss.backward() # 设置所有反向传播。

        d_optimizer.step() # 向下移动梯度。

        # 训练生成器（尝试欺骗神经网络）

        g_optimizer.zero_grad() # 从之前的状态清零，

        noise = torch.randn(b_size, latent_dim).to(device)

        fake_imgs = generator(noise)

        output_fake = discriminator(fake_imgs)

        g_loss = bce_loss(output_fake, real_label) # 目标是伪造为真实

        # 同时更新生成器的权重

        g_loss.backward() # 作为设置新内容的一部分。

        g_optimizer.step() # 这次运行它。

        # 按计划打印图像

        batches_done = epoch * len(dataloader) + i

        if batches_done % sample_interval == 0:

            save_image(fake_imgs.data[:25], f"{image_store_path}/{batches_done}.png", nrow=5, normalize=True) # 将图像存入存储
```

### 整合所有内容：完整代码示例

对于完整实现，加载并设置 8.1 中的步骤，然后应用 8.2 将所有内容整合在一起。

```python
import argparse

import os

import numpy as np

import math

import torchvision.transforms as transforms

from torchvision.utils import save_image

from torch.utils.data import DataLoader

from torchvision import datasets

from torch.autograd import Variable

import torch.nn as nn

import torch.nn.functional as F

import torch

parser = argparse.ArgumentParser() # 添加并解析所有代码。

parser.add_argument("--n_epochs", type=int, default=200, help="训练轮数")

parser.add_argument("--batch_size", type=int, default=64, help="批次大小")

parser.add_argument("--lr", type=float, default=0.0002, help="adam: 学习率")

parser.add_argument("--b1", type=float, default=0.5, help="adam: 一阶动量梯度的衰减")

parser.add_argument("--b2", type=float, default=0.999, help="adam: 二阶动量梯度的衰减")

parser.add.argument("--n_cpu", type=int, default=8, help="批次生成期间使用的 CPU 线程数")

parser.add_argument("--latent_dim", type=int, default=100, help="潜在空间的维度")

parser.add_argument("--img_size", type=int, default=64, help="每个图像维度的大小")

parser.add_argument("--channels", type=int, default=1, help="图像通道数")

parser.add_argument("--sample_interval", type=int, default=400, help="图像采样间隔")

opt = parser.parse_args() # 解析

image_store_path = './images' # 设置所有生成图像将保存的路径

# 检查是否存在，如果不存在则创建

if not os.path.exists(image_store_path):

    os.makedirs(image_store_path)

# 使用什么。

cuda = True

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

def weights_init_normal(m):

    classname = m.__class__.__name__ # 获取类名

    if classname.find("Conv") != -1A: # 卷积

        torch.nn.init.normal_(m.weight.data, 0.0, 0.02) # 初始化 1 和 0。

    elif classname.find("BatchNorm") != -1:

        torch.nn.init.normal_(m.weight.data, 1.0, 0.02) # 同样，批归一化

        torch.nn.init.constant_(m.bias.data, 0.0) # 设置偏置为 0

class Generator(nn.Module):

    def __init__(self, latent_dim, img_shape):

        super().__init__()

        self.img_shape = img_shape

        self.latent_dim = latent_dim

        self.model = nn.Sequential(

            nn.Linear(latent_dim, 128),

            nn.LeakyReLU(0.2),

            nn.Linear(128, 256),

            nn.BatchNorm1d(256, 0.8),

            nn.LeakyReLU(0.2),

            nn.Linear(256, 512),

            nn.BatchNorm1d(512, 0.8),

            nn.LeakyReLU(0.2),

            nn.Linear(512, 1024),

            nn.BatchNorm1d(1024, 0.8),

            nn.LeakyReLU(0.2),

            nn.Linear(1024, int(np.prod(img_shape))),

            nn.Tanh()

        )

    def forward(self, z):

        img = self.model(z)

        img = img.view(img.size(0), *self.img_shape)

        return img

class Discriminator(nn.Module):

    def __init__(self, img_shape): # 设置图像形状

        super().__init__()

        self.model = nn.Sequential(

            nn.Linear(int(np.prod(img_shape)), 512), # 设置

            nn.LeakyReLU(0.2, inplace=True), # 设置第 2 层（LRelu 为模型添加非线性）

            nn.Linear(512, 256),  # 设置 3 - 线性层将数据从 512 个单元映射到 256 个。

            nn.LeakyReLU(0.2, inplace=True),  # 泄漏 ReLU

            nn.Linear(256, 1), # 从 256 个单元线性映射到单个值，可能是或不是

            nn.Sigmoid() # Sigmoid 激活以约束输出

        )

    def forward(self, img):

        img_flat = img.view(img.size(0), -1) # 展平数据

        validity = self.model(img_flat)  # 运行

        return validity

# 损失函数 - 二元交叉熵函数以及神经网络的表现如何，

adversarial_loss = torch.nn.BCELoss()

# 初始化生成器和判别器（假设这些已从你之前的设置中存在！）

generator = Generator(latent_dim=opt.latent_dim, img_shape=(opt.channels, opt.img_size, opt.img_size)) # 获取随机数并生成假图像。

discriminator = Discriminator(img_shape=(opt.channels, opt.img_size, opt.img_size)) # 获取真实和假图像，并判断什么是真实的，什么不是真实的

# 优化器

optimizer_G = torch.optim.Adam(generator.parameters(), lr=opt.lr, betas=(opt.b1, opt.b2)) # 生成器

optimizer_D = torch.optim.Adam(discriminator.parameters(), lr=opt.lr, betas=(opt.b1, opt.b2)) # 判别器。

generator.to(device) # 加载这些参数并创建函数

discriminator.to(device) # 检查

# 从数据加载器采样

dataloader = torch.utils.data.DataLoader(

    datasets.MNIST(

        "../../data",

        train=True,

        download=True,

        transform=transforms.Compose(

            [transforms.Resize(opt.img_size), transforms.ToTensor(), transforms.Normalize([0.5], [0.5])]

        ),

    ),

    batch_size=opt.batch_size,

    shuffle=True,

)

# 实际的

def sample_image(n_row, batches_done):

    """保存生成数字的网格"""

    # 采样噪声

    z = torch.randn(n_row ** 2, opt.latent_dim).to(device) # 生成数据并移动。

    gen_imgs = generator(z) # 应用生成器。

    save_image(gen_imgs.data, f"{image_store_path}/{batches_done}.png", nrow=n_row, normalize=True) # 应用图像数据并使其显示。

# ----------

#   训练

# ----------

for epoch in range(opt.n_epochs): # 循环次数

    for i, (imgs, _) in enumerate(dataloader): # 获取所有数据

        # 它们的维度是什么？

        b_size = imgs.shape[0]

        # 对抗性真实标签

        valid = Variable(torch.Tensor(b_size, 1).fill_(1.0), requires_grad=False).to(device)
```


 
 ```python
fake = Variable(torch.Tensor(b_size, 1).fill_(0.0), requires_grad=False).to(device)
```

# 配置输入，以及将要使用的参数

`real_imgs = Variable(imgs.type(torch.FloatTensor)).to(device)` # 我们可以从所有数据中生成什么

# 训练判别器

`optimizer_D.zero_grad()` # 重置为零

`output_real = discriminator(real_imgs)` # 所有单独的神经网络节点生成的结果

`d_loss_real = adversarial_loss(output_real, valid)` # 将其与有效值进行比较，始终设置为 1

`d_x = output_real.mean().item()` # 获取均值作为近似分数

# 生成一批图像

`z = Variable(torch.randn(b_size, opt.latent_dim)).to(device)` # 作为样本集添加的噪声矩阵

`gen_imgs = generator(z)` # 取随机数并生成假图像

`output_fake = discriminator(gen_imgs)` # 看看判别器表现如何

`d_loss_fake = adversarial_loss(output_fake, fake)`

`d_g_z1 = output_fake.mean().item()`

`d_loss = d_loss_real + d_loss_fake` # 将损失加到每个数值上

`d_loss.backward()` # 反向传播

`optimizer_D.step()` # 执行优化步骤

# 训练生成器

`optimizer_G.zero_grad()` # 再次重置为空白

# 生成一批图像

`z = Variable(torch.randn(b_size, opt.latent_dim)).to(device)` # 设置神经网络，进行猜测——所有值应为 0

`gen_imgs = generator(z)` # 通过神经网络运行以进行测试

`output_fake = discriminator(gen_imgs)` # 看看判别器对你生成的图像表现如何

`g_loss = adversarial_loss(output_fake, valid)` # 这些都应该看起来真实

`d_g_z2 = output_fake.mean().item()` # 显示以帮助理解

# 计算

`g_loss.backward()`

`optimizer_G.step()`

`batches_done = epoch * len(dataloader) + i`

`if batches_done % opt.sample_interval == 0:`

`sample_image(n_row=10, batches_done=batches_done)` # 采样并显示相关信息

```python
print(
    "[Epoch %d/%d] [Batch %d/%d] [D loss: %f] [G loss: %f] [D(x): %f] [D(G(z)): %f / %f]"
    % (epoch, opt.n_epochs, i, len(dataloader), d_loss.item(), g_loss.item(), d_x, d_g_z1, d_g_z2)
) # 展示我们运行过程中的指标和信息
```

记得根据需要修改文件路径！

### 数据增强：提升你的训练数据

现在，你可以使用训练好的生成器来增强现有的图像数据集。生成一组假图像并将它们添加到你的训练集中。这有助于提升图像分类模型的性能，尤其是在数据有限的情况下。

#### 专家点评：评估 GAN 性能

评估生成图像的质量和多样性是一项具有挑战性的任务。传统指标如 Inception Score（`IS`）和 Fréchet Inception Distance（`FID`）是常用的方法，但它们也有局限性。对生成图像进行视觉检查仍然是评估过程中必不可少的一部分。检查是否存在奇怪的异常、异常模式或其他可能影响结果的因素。如果你的目标是为神经网络训练生成数据，请确认它未来对你的模型有何影响。如果你试图为人们生成数据，请确保它们看起来真实可信！

**个人见解：** 最棒的是，你可以向非技术人员展示和演示你的工作。创造这类生成数据的能力会让人们回味无穷！

#### 总结

图像生成和增强是 GAN 令人兴奋的应用。通过了解如何训练和使用 GAN 来完成这些任务，你可以创建新的有用的图像数据，并提升图像分析模型的性能。

# 第三部分：高级技术与部署

## 第 9 章：自定义层与高级架构

你已经掌握了使用 PyTorch 内置层构建神经网络的基础知识。现在是时候释放你的创造力，构建更专业、更强大的模型了！把这一章看作是你模型构建工作站的升级，在这里你将学习如何制作自定义层、实现复杂架构以及优化内存使用。这将使你能够针对特定问题定制模型，并突破可能的边界。

### 9.1 在 PyTorch 中创建自定义层

你已经掌握了使用 PyTorch 预定义层构建神经网络的艺术。现在是时候提升到新的灵活性和控制水平了：创建你自己的自定义层。把自定义层看作是你独特的工具，精心打造以解决标准库无法解决的特定问题。本节将指导你在 PyTorch 中设计和实现自定义层的过程，使你能够构建满足特定需求的模型。

#### 何时创建自定义层

自定义层在以下情况最有用：

* 你需要实现 PyTorch 内置层中不可用的新颖数学运算。
* 你想创建针对特定数据类型或任务量身定制的专用层。
* 你想将复杂的操作序列封装到单个可复用的模块中。

不要立即考虑自定义你的代码。确保所有现有选项都无法按预期工作！只有到那时，你才能创建一个自定义函数来完成工作。

#### 关键步骤：继承`nn.Module`

在 PyTorch 中创建自定义层涉及三个关键步骤：

1. **继承`nn.Module`：** 你的自定义层类必须继承自`torch.nn.Module`基类。这为所有 PyTorch 层提供了基础结构和功能。
2. **在`__init__`中定义参数：** 在`__init__`方法中，你定义层的可学习参数。这些参数通常是`torch.nn.Parameter`对象，由 PyTorch 的自动求导系统自动跟踪。
3. **在`forward`中实现前向传播：** `forward`方法定义层如何转换输入数据。这是你实现层核心数学运算的地方。

让我们从一个简单的例子开始：

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CustomLinearLayer(nn.Module):
    def __init__(self, in_features, out_features):
        super(CustomLinearLayer, self).__init__()
        self.weight = nn.Parameter(torch.randn(out_features, in_features)) # 权重矩阵的样子
        self.bias = nn.Parameter(torch.randn(out_features)) # 与权重匹配的偏置函数

    def forward(self, x):
        return F.linear(x, self.weight, self.bias)  # 线性调用期间发生的事情

# 示例用法
input_size = 10 # 只是随意设定
output_size = 5 # 你也想传递的值
custom_linear = CustomLinearLayer(input_size, output_size) # 通过类运行以实现
print(custom_linear) # 检查数值
```

让我们来分解一下：

* `super(CustomLinearLayer, self).__init__()`：这一行至关重要！它调用父类（`nn.Module`）的构造函数来正确初始化基类。
* `self.weight = nn.Parameter(torch.randn(out_features, in_features))`：这将权重矩阵定义为`torch.nn.Parameter`对象。`torch.randn`函数用正态分布的随机值初始化权重矩阵。
* `self.bias = nn.Parameter(torch.randn(out_features))`：这将偏置向量定义为`torch.nn.Parameter`对象。
* `return F.linear(x, self.weight, self.bias)`：这是前向传播的核心。它使用权重矩阵`self.weight`和偏置向量`self.bias`对输入数据`x`执行线性变换。`torch.nn.functional.linear`函数提供了执行此操作的便捷方式。

#### 为什么使用`nn.Parameter`？跟踪可学习张量


 
 `nn.Parameter` 类至关重要，因为它告诉 PyTorch 将张量视为模块的可学习参数。这意味着 PyTorch 会在反向传播期间自动跟踪该张量的梯度，并在优化期间更新其值。如果你只是定义一个张量而不将其包装在 `nn.Parameter` 中，它就不会被视为可学习参数，其值也不会在训练期间更新。最主要的原因是这些属性会被放入 `.parameters()` 中以供自动求导，这是实现可训练的关键。

#### 专家点评：超越简单操作——为反向传播而设计

在设计自定义层时，重要的是要考虑梯度在反向传播期间如何流动。确保你的前向传播是可微的，并且梯度可以高效计算。请记住，如果你使用的是 torch 函数，它们知道如何计算梯度——否则，可能需要手动实现。

此外，测试你的代码。你可以手动指定输入并查看输出，以确保数据被正确处理——例如第一节中的相同代码片段。

个人见解：我通过艰难的方式学到了 `nn.Parameter` 的重要性。我花了数小时调试一个模型，结果意识到我忘记将一个张量包装在 `nn.Parameter` 中。结果，模型完全没有学习任何东西，因为梯度没有正确传播。

#### 总结：定制你的模型

在 PyTorch 中创建自定义层使你能够扩展框架的功能，并构建针对特定需求量身定制的模型。通过了解如何子类化 `nn.Module`、定义参数和实现前向传播，你可以释放创造力，构建强大而专业的神经网络。

### 9.2 实现复杂的模型架构：详细讲解注意力机制

你已经创建了自定义层来扩展 PyTorch 的功能。现在，是时候攻克一个赋能许多最先进模型的关键组件了：注意力机制。将注意力视为给你的神经网络添加了一个聚光灯，使其能够在进行预测时有选择地关注输入数据中最相关的部分。注意力不仅仅是一个酷炫的技巧，它实际上实现了一种全新规模的神经网络架构！它使模型能够取得突破性进展并解决复杂问题，尤其是在自然语言处理（NLP）和计算机视觉领域。本节将指导你实现各种注意力机制，帮助你构建更强大且可解释的模型。

#### 为什么需要注意力？超越序列限制

传统的循环神经网络（RNN）一步一步地处理序列数据，依赖隐藏状态来捕获长距离依赖关系。然而，这种顺序处理可能效率低下，并且难以关注到序列中距离较远的相关信息。注意力机制通过允许模型在进行预测时直接访问输入序列的任何部分，解决了这些局限性。

#### 剖析注意力机制：查询、键和值

注意力背后的核心思想是根据每个值与查询的相关性，计算值的加权和。这种相关性通过将查询与一组键进行比较来确定。

让我们更精确地定义这些术语：

- **查询（Query, Q）**：当前元素的表示，我们希望为其计算上下文（例如，句子中的一个词）。
- **键（Keys, K）**：输入序列中所有元素的表示（例如，句子中的所有词）。
- **值（Values, V）**：输入序列中所有元素的表示，将用于计算上下文感知表示。这些值通常与键相同，但也可以不同。

注意力机制的工作原理如下：

1. **计算注意力分数**：通过将查询与每个键进行比较来计算注意力分数。这通常使用点积或更复杂的函数来完成。

```
attention_scores = Q @ K.T
```

2. **缩放注意力分数**：将注意力分数缩小，以防止它们变得过大，这可能导致训练不稳定。通常通过将注意力分数除以键的维度的平方根来实现。

```
scaled_attention_scores = attention_scores / sqrt(d_k)
```

3. **应用 Softmax**：将缩放后的注意力分数通过 softmax 函数，以获得注意力权重。注意力权重代表每个值的重要性。

```
attention_weights = softmax(scaled_attention_scores)
```

4. **计算上下文向量**：通过使用注意力权重作为权重，对值进行加权求和，计算上下文向量。

```
context_vector = attention_weights @ V
```

上下文向量代表当前元素的上下文感知表示，考虑了序列中所有其他元素的信息。

#### 多头注意力：捕获多样化的关系

为了捕获元素之间更广泛的关系，许多注意力机制使用多头注意力。这涉及使用多组查询、键和值向量，每组都有自己的注意力机制。然后将多个注意力头的输出拼接并投影，以产生最终的上下文向量。

#### 在 PyTorch 中实现多头注意力

以下是实现：

```python
import torch

from torch import nn

class MultiHeadAttention(nn.Module):

    def __init__(self, embed_size, heads):
        super(MultiHeadAttention, self).__init__()
        self.embed_size = embed_size  # Also known as d_model
        self.heads = heads
        self.head_dim = embed_size // heads  # integer size (check)
        assert (
            self.head_dim * heads == embed_size
        ), "Embed size needs to be divisible by heads"  # Assert that there is not an err
        # Check is there or not.

        self.values = nn.Linear(self.head_dim, self.head_dim, bias=False)
        self.keys = nn.Linear(self.head_dim, self.head_dim, bias=False)
        self.queries = nn.Linear(self.head_dim, self.head_dim, bias=False)

        self.fc_out = nn.Linear(heads * self.head_dim, embed_size)  # FCNN

    def forward(self, values, keys, query, mask):
        # Get number of training examples
        N = query.shape[0]
        value_len, key_len, query_len = values.shape[1], keys.shape[1], query.shape[1]

        # Split embedding into self.heads pieces
        values = values.reshape(N, value_len, self.heads, self.head_dim)
        keys = keys.reshape(N, key_len, self.heads, self.head_dim)
        queries = query.reshape(N, query_len, self.heads, self.head_dim)

        # Linear Layers.
        values = self.values(values)  # (N, value_len, heads, head_dim)
        keys = self.keys(keys)  # (N, key_len, heads, head_dim)
        queries = self.queries(queries)  # (N, query_len, heads, heads_dim)

        # scaled dot-product attention
        # Q * K for all values.
        energy = torch.einsum("nqhd,nkhd->nhqk", [queries, keys])  # (N, heads, query_len, key_len)

        # What has the energy to change the most? How can we make it more stable?
        if mask is not None:
            energy = energy.masked_fill(mask == 0, float("-1e20"))  # What would the output be

        # Normalize energy values across the key dimensions.
        attention = torch.softmax(energy / (self.embed_size ** (1 / 2)), dim=3)

        # attention[batch, heads, query pos, where to focus]
        # what should we focus on from the data?
        x = torch.einsum("nhql,nlhd->nqhd", [attention, values]).reshape(  # Look up.
            N, query_len, self.heads * self.head_dim
        )

        # Linear to get back through FC network
        x = self.fc_out(x)

        return x
```

#### 专家点评：理解查询、键和值的变换


 
查询、键和值向量通常通过对输入嵌入应用线性变换来获得。这使得模型能够为不同目的学习输入数据的不同表示。最佳效果还来自于理解数据需要处于什么维度。例如，它是批次优先还是长度优先？数据是一次性需要处理的代码，还是一系列可能需要前后查看的数字？

个人见解：数学起初看起来可能很难，但通过一些实验，它是可以理解的。最重要的部分是进行实验。

总结：构建复杂模型

这些不同的技术旨在帮助你理解可以提供的所有信息，以及如何利用这些信息构建出色的神经网络。使用所提供的内容以及你所知道的知识来创造更多。

### 9.3 优化内存使用

你已经掌握了构建自定义层和复杂架构的艺术。现在，是时候面对深度学习中的一个关键挑战了：内存使用。随着模型规模和复杂度的增长，训练它们可能需要大量的 GPU 内存。内存不足会中断你的训练过程，并限制你可以实验的模型大小。本节为你提供在 PyTorch 中优化内存使用的实用技术，使你能够训练更大的模型，并推动研究的边界。

#### 理解内存瓶颈

深度学习中的主要瓶颈通常是 GPU 内存。在训练期间，GPU 需要存储：

* **模型参数**：网络中所有层的权重和偏置。更大的模型有更多的参数，需要更多的内存。
* **激活值**：前向传播期间每一层的输出。这些在反向传播期间计算梯度时是必需的。
* **梯度**：损失函数相对于每个参数的梯度。这些在优化期间用于更新参数。
* **优化器状态**：优化器存储的信息（例如，动量、方差）用于更新参数。
* **输入数据**：当前作为流程一部分的所有数据。

#### 关键内存优化技术

* **减少批次大小**：减少批次大小以降低每次迭代中处理的数据量。

  原因：通过调整这个值，你可以在有限的系统中容纳更多内容。你必须确保能够以迭代形式获取数据，而不是以单个块的形式。

* **垃圾回收**：显式删除张量并释放其内存。

  原因：这会释放之前使用的内存，并帮助增加你可以容纳到内存中的内容量。使用 `del <tensor_name>`，后跟 `gc.collect()` 和 `torch.cuda.empty_cache()`。这种模式确保内存被释放并可供将来使用。

* **使用混合精度训练**：帮助减少训练模型所需的内存量。

  原因：混合精度结合使用单精度（`FP32`）和半精度（`FP16`）浮点数，在可以支持它的内存上运行操作。如果 CPU/GPU 无法配置，请跳过此步骤。

以下是它在实践中的实现方式：

```
# Scaling for FP16

scaler = torch.cuda.amp.GradScaler()

for step, (source, target) in enumerate(train_dataloader):

    with torch.cuda.amp.autocast():

        output = model(source) # Perform a forward feed to the NN and get output

        loss = loss_fn(output, target) # Get divergence value

    # Scale the loss. Backward pass, use scaled gradients

    scaler.scale(loss).backward() # Back propagate, use the values in memory.

    scaler.step(optimizer) #Step for optimizer

    scaler.update() # Check to perform all relevant changes and adjustments.

    optimizer.zero_grad() # Reset again.
```

* **梯度累积**：通过在更新参数之前在多个较小的批次上累积梯度，你可以模拟更大的批次大小。这使你可以使用更大的有效批次大小，而不会增加内存使用量。

* **卸载模型参数**：此代码并不总是得到良好支持，可能需要大量的工程工作。

  原因：你需要一个能够处理它的 API。PyTorch 确实有很好的工具来帮助减少这一点，但许多较旧或自定义的模型将需要重构。

* **将 requires_grad 设置为 False**：如果这些值对那些层很重要，这并不总是一个选项，尽管这对于早期步骤可能是有好处的。

  原因：如果它不需要成为结果的一部分，或者是迁移学习的一部分。

* **使用梯度检查点**：在大型复杂算法上运行反向和正向操作时，所有节点都会被存储，使其占用内存。为了解决这个问题，尝试存储一些，并重新计算其余的。使用 `torch.utils.checkpoint` 来帮助解决。

  原因：这是一种有用的模式，在可能有更多参数的地方执行，并且比将值设置为 False 更有效。

#### 专家评论：内存分析——了解你的内存去向

在应用任何内存优化技术之前，了解你的内存被用在哪里是至关重要的。`torch.cuda.memory_summary()` 等内存分析工具和其他内存分析库可以帮助你识别消耗最多内存的层和操作。这使你能够将优化工作集中在影响最大的区域。

这些工具还允许检查从你的代码中释放了什么——确保没有一些 lingering 变量意外地在占用相同的内存。它还可能有助于更好地理解哪些函数被复制以节省资源，以及这对性能有更多好处还是坏处。

个人见解：我曾经花了几天时间试图优化一个大模型的内存使用，结果意识到瓶颈不在模型本身，而在数据加载管道中。通过优化数据加载，我能够显著减少内存使用并成功训练模型。那都是在 NVMe SSD 变得普及之前的事了！

#### 总结：一项核心技能

优化内存使用是任何深度学习从业者的一项基本技能。通过了解内存消耗的来源并应用本节描述的技术，你可以训练更大的模型，实验更复杂的架构，并推动可能的边界。记得分析你的内存使用以识别瓶颈，并测试不同的优化技术，以找到适合你特定问题的最佳解决方案。

## 第 10 章：调试、分析和监控模型

你已经构建了神经网络并准备训练它。然而，通往高性能模型的道路并不总是平坦的。错误、性能瓶颈和意外行为可能会出现，要求你成为一名熟练的调试员、分析员和监控员。将本章视为为你配备工具和技巧，使你成为深度学习侦探，能够诊断和解决模型开发生命周期中出现的问题。这些工具可能会令人困惑，因此通过突出所有这些项目，这一切都会变得容易得多！

### 10.1 在 PyTorch 中使用调试工具

即使是经验丰富的机器学习从业者也会遇到代码中的错误。成为成功的深度学习工程师的关键不是完全避免错误，而是掌握高效查找和修复错误的工具和技巧。将调试工具视为你的诊断仪器，帮助你 pinpoint 错误的来源并恢复模型的健康。本节将为你配备 PyTorch 中可用的各种调试工具，并演示如何有效使用它们。

#### 调试的艺术：探究的心态

调试不仅仅是运行代码和修复错误；它是关于培养探究的心态。这包括：

* **理解错误信息**：仔细阅读并理解错误信息。它通常提供有关问题来源的宝贵线索。


 
 *   提出假设：根据错误信息和你对代码的理解，提出关于什么可能导致错误的假设。
*   验证你的假设：使用调试工具来验证你的假设，并缩小问题来源的范围。
*   系统化的方法：一次只改变一件事！这也会加深你对那些问题作用的理解。

#### PyTorch 中的基本调试工具

*   打印语句：最基础但往往最有效的调试工具是简单的 `print()` 语句。策略性地使用 `print` 语句来检查代码执行过程中张量、变量和其他对象的值。

```
import torch

x = torch.randn(10)

print("Shape of x:", x.shape)

print("Value of x:", x)

y = x + 2

print("Shape of y:", y.shape)

print("Value of y:", y)
```

`Print` 语句对于检查张量的形状和数据类型特别有用，这些是 PyTorch 代码中常见的错误来源。通过遵循最佳实践和标准的开发模式，许多常见问题都能轻松解决，无需担忧。如果你不知道某段代码的输入和输出，那就是最好的打印位置。

*   自动梯度异常检测：PyTorch 的自动梯度引擎可以检测梯度计算过程中的异常。这有助于识别 NaN 或无限梯度等问题。设置此项可以使其成为任何训练过程的一部分。

```
import torch

torch.autograd.set_detect_anomaly(True) # 出现异常时会抛出

a = torch.randn(10, requires_grad=True) # 开始一个随机值

b = a + 2 # 加 2

c = b.mean() # 获取 b 的均值

c.backward() # 计算梯度，将会生成异常。你也可以在设置之前设置 `export CUDA_LAUNCH_BLOCKING=1` 以便更好地调试。
```

当启用自动梯度异常检测时，PyTorch 如果在梯度计算过程中检测到任何异常，将会抛出错误。这可以帮助你识别问题的来源。加载内存检查器也非常有用，因为这将有助于检查是否存在溢出/异常的内存问题。

*   使用调试器（`pdb`、`ipdb`）：更高级的调试技巧是使用调试器，例如 `pdb`（Python 调试器）或 `ipdb`（IPython 调试器）。这些调试器允许你逐行执行代码、检查变量并设置断点。你可以通过网上搜索来了解如何最佳使用它！
    *   你可以直接将其放入代码中！尝试在想要检查结果或值的地方，或在开头运行 `import pdb; pdb.set_trace()`，以便更容易操作。
    *   IPython 也有内置支持——测试并让它运行起来！你可能会喜欢改进后的功能。
*   `TorchSnooper` — 可以帮助你显示所使用的步骤列表，以及每个步骤的维度。

#### 专家评论：可复现 Bug 的重要性

调试问题最有效的方法是创建一个可复现的示例来演示该 bug。这使你能够隔离问题，并在不影响代码其余部分的情况下测试不同的解决方案。一个可复现的示例应该是：

*   **最小化**：仅包含复现 bug 所必需的代码。
*   **自包含**：不依赖于示例中未包含的任何外部数据或依赖项。
*   **易于运行**：易于执行并复现 bug。

**个人见解**：我记得曾经需要调试一个复杂数据的问题。结果是经过了一整个提取特定值的过程，将其隔离到仅那个特定值。

#### 常见错误类型及处理方法

*   **形状错误**：当张量的形状对于给定操作不兼容时发生。使用 `print(tensor.shape)` 检查张量的形状，确保它们兼容。
*   **类型错误**：当使用不正确的张量数据类型时发生。记住检查你的类型的 `.dtype`，并遵循建议放置正确的数据类型！根据需要使用 `.float()`、`.long()`。
*   **CUDA 错误**：在使用 CUDA 时发生，可能表明你的 GPU、CUDA 安装或代码未正确传输存在问题。确保你的设置从一开始就是正确的。设置到设备并尝试让它工作！
*   **内存不足错误**：作为常见警告——尽你所能采取步骤！

#### 总结：你的调试工具库

有了这些工具的知识和使用，你就拥有了核心工具和能力来解决许多神经网络 bug！

### 10.2 分析模型性能：识别瓶颈

你已经构建了一个模型并成功调试了所有错误。现在是时候确保你的模型尽可能高效地运行了。性能分析是测量代码不同部分的执行时间和内存使用量的过程，以识别拖慢训练或推理的瓶颈。将性能分析视为一次性能审计，揭示你可以优化代码以实现最大速度和效率的领域。本节将指导你使用 PyTorch 的性能分析工具来识别和解决模型中的性能瓶颈。

#### 为什么性能分析很重要：速度与效率

性能分析至关重要，原因如下：

*   **更快的训练**：识别并消除瓶颈可以显著减少训练时间，让你能够更快地实验和迭代模型。
*   **高效的推理**：优化推理性能对于在现实世界应用中部署模型至关重要，确保低延迟和响应性。
*   **资源优化**：性能分析可以帮助你识别使用过多内存或计算资源的区域，让你能够优化代码并降低成本。

#### PyTorch 中的关键性能分析工具

*   `torch.autograd.profiler`：一个 PyTorch 工具，通过在给定上下文中追踪算子执行来帮助分析模型性能。你可以加载它并打印出所发生情况的摘要。

以下是使用实际代码的流程：

```
import torch

import torch.profiler

with torch.profiler.profile(

activities=[torch.profiler.ProfilerActivity.CPU,

torch.profiler.ProfilerActivity.CUDA], # 设置记录选项。

record_shapes=True,  # 记录张量维度信息

profile_memory=True,  # 同时跟踪内存使用情况。

on_trace_ready=torch.profiler.tensorboard_trace_handler(logdir) # 设置将结果放置到哪个文件夹以查看

) as prof: # 将要使用的名称

with torch.no_grad(): # 它应该测试什么？这意味着，你应该在外面加载它。

output = model(input)

print(prof.key_averages().table(sort_by="cpu_time_total", row_limit=10))
```

有一些关键且有用的部分需要理解：

*   `ProfilerActivity.CPU` 和 `ProfilerActivity.CUDA` 告诉它必须使用哪些来源来记录数据。
*   `torch.profiler.tensorboard_trace_handler` 完成后要做什么——例如，打印、保存到文件夹或类似操作。
*   要打印结果，你必须获取变量名并再次将所有数据放入 `prof` 中，因为它尚未保存。

与之前一样：运行 `tensorboard --logdir=runs` 来查看相关文件。

这也可以用来查找存在内存泄漏或异常内存使用的区域，以减少这些问题。

#### CUDA API 统计性能分析器

如果你想更深入地了解是什么拖慢了系统，或者可能需要从头实现某些东西，请尝试查看 `torch.profiler.record_function(name)`。这些将提供更简洁的 CUDA 实现检查。

以下是作为你应该尝试的一部分需要检查的一些事项：

*   检查每个步骤花费多长时间，并确保所有步骤都经过优化。
*   确保没有一个步骤花费太长时间。这是非常高级的视图。
*   检查哪些数据流向 CPU  versus GPU，以实现最高效的计算。

#### 专家评论：解读性能分析结果


 
 性能分析结果起初可能会让人不知所措，但通过一些练习，你可以学会识别关键的优化领域。

* **CPU 与 GPU 时间**：比较不同操作的 CPU 时间和 GPU 时间。在 CPU 上花费大量时间的操作可能是瓶颈。
* **内存使用**：识别消耗内存最多的层和操作。
* **内核执行时间**：查看哪些 CUDA 内核执行时间最长。

例如，如果你确定加载数据往往是拖慢进程的主要原因，你也可以考虑采用更高级的做法（如使用预加载的 NVMe 驱动器）来在内存中运行数据。

**个人见解**：我曾经使用性能分析来识别一个自定义数据加载函数造成了瓶颈。对其进行重构，改用更高效的方案，甚至比优化神经网络本身更有价值！

#### 总结

性能分析是任何深度学习工程师的必备技能。通过掌握 PyTorch 的性能分析工具，你可以识别并解决模型中的性能瓶颈，确保它们高效地训练和运行。请注意，每个项目都会不同，需要不同的努力和投入。

### 10.3 记录和监控训练进度（TensorBoard）

你已经构建并调试好了模型，准备开始训练。但你怎么知道训练是否顺利？如何跟踪模型的性能、识别潜在问题，并就超参数调优和架构设计做出明智的决策？答案是记录和监控训练进度。将记录和监控视为设置模型的控制面板，让你实时了解其行为，并引导它走向成功。TensorBoard 是实现这一点的流行工具。有了这些指标，你现在就有了一件能够提供新数据和洞察的仪器！

#### 为什么记录和监控至关重要：看见不可见之物

记录和监控至关重要，原因有以下几点：

* **跟踪性能**：监控关键指标，如损失、准确率、精确率、召回率和 F1 分数，以评估模型在训练集和验证集上的表现。
* **识别问题**：及早发现过拟合、欠拟合、梯度消失和梯度爆炸等问题。
* **调优超参数**：通过观察不同设置如何影响模型性能，来指导你的超参数调优过程。
* **比较模型**：比较不同模型架构和训练策略的性能。
* **沟通结果**：可视化你的训练进度，并与他人分享结果。

#### TensorBoard：你的可视化仪表板

TensorBoard 是一个强大的可视化工具，随 TensorFlow 一起提供，但也可以与 PyTorch 配合使用。它允许你实时记录和可视化训练进度，提供关于模型行为的大量信息。

TensorBoard 的关键特性：

* **标量图**：可视化损失、准确率和学习率等标量值随时间的变化。
* **直方图**：可视化权重、偏置和梯度的分布。
* **图像**：可视化模型生成的图像，如 GAN 中的生成图像或自编码器中的重建图像。
* **计算图**：可视化模型架构和数据流。

#### 使用 PyTorch 设置 TensorBoard

在 PyTorch 中使用 TensorBoard 涉及三个关键步骤：

1. **安装 TensorBoard**：
```
pip install tensorboard
```

2. **在训练循环中设置 Writer**

   首先你需要声明 Writer。你也可以让它接受参数，以便更好地组织。
```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter() # 全部设置。
```

3. **设置记录位置！** 在损失定义之后、其他所有设置之前加载它。它还应该在训练批次中设置：
```python
for i, data in enumerate(trainloader, 0): # 检查当前损失。
    # 获取输入；data 是一个 [inputs, labels] 列表
    inputs, labels = data[0].to(device), data[1].to(device)
    optimizer.zero_grad() # 清除梯度。
    # 在训练循环中，调用 zero_grad() 后添加这些行
    running_loss = 0.0
    correct = 0
    total = 0
    outputs = net(inputs)
    loss = criterion(outputs, labels)
    loss.backward() # 反向传播
```

4. **运行**：像代码一样设置它。第 2 步的路径必须与下面的数据相同——否则，它将无法工作

   要运行它：你必须有一个 `runs` 文件夹，并使用你想要记录的文件夹，你必须在项目中拥有该文件夹。
```
tensorboard --logdir=runs
```

此命令启动 TensorBoard 服务器，并在你的 Web 浏览器中打开 TensorBoard 界面。然后你可以使用 TensorBoard 界面来可视化你的训练进度。如果你看不到任何内容或它卡住了，这是首先要解决的问题！另一个潜在问题是确保有一个测试函数来显示神经网络进度，因为需要指标才能显示结果。

```python
class_correct = list(0. for i in range(10)) # 对于每个值。
class_total = list(0. for i in range(10)) # 设置为 0

with torch.no_grad(): # 为模型执行此操作，使其不训练！
    for i, data in enumerate(testloader, 0):  # 枚举过程
        inputs, labels = data[0].to(device), data[1].to(device)  # 运行到同一函数
        outputs = net(inputs) # 通过相同方式获取网络输出。
        _, predicted = torch.max(outputs, 1) # 获取数据。
        c = (predicted == labels).squeeze() # 检查一切如何工作。
        for i in range(4):
            label = labels[i]
            class_correct[label] += c[i].item()
            class_total[label] += 1

for i in range(10):
    print(f'Accuracy of {i:5d} : {100 * class_correct[i] / class_total[i]:5.2f} %')
    writer.add_scalar('Accuracy-Per-Number', 100 * class_correct[i] / class_total[i],100+i) # 添加以显示它！

print('Finished Test')
writer.close()
```

#### 专家评论：超越基本指标

TensorBoard 不仅仅用于损失和准确率等基本指标。你可以用它来可视化关于模型的广泛信息，包括：

* 每层中权重和偏置的分布。
* 损失函数相对于每个参数的梯度。
* 模型生成的图像（例如，GAN 或自编码器中的图像）。
* 模型的架构。

尝试不同的可视化方式，找出对你的特定任务和模型最有启发性的洞察。

**个人见解**：当我刚开始使用 TensorBoard 时，我主要用它来跟踪损失和准确率。然而，我很快意识到它也是理解模型内部工作原理的强大工具。通过可视化权重和梯度的分布，我获得了关于模型如何学习的宝贵洞察，并能够识别和修复否则不会注意到的问题。

#### 总结

使用 TensorBoard 记录和监控训练进度是任何深度学习从业者的基本实践。通过可视化模型的性能和内部状态，你可以获得宝贵的洞察、识别潜在问题，并引导你的训练过程走向成功。

## 第 11 章：模型部署

你已经构建了一个出色的 PyTorch 模型，仔细地训练和验证它，并渴望让它投入工作。现在呢？这就是模型部署的用武之地，将你的模型从研究项目转变为能够在现实世界中提供预测的功能应用。将本章视为机器学习管道最后阶段的指南，在这里你将学习如何保存和加载模型、将它们转换为可移植格式、使用 TorchServe 和 FastAPI 等框架进行部署，以及探索云部署选项。准备好与世界分享你的创作吧！

### 11.1 保存和加载 PyTorch 模型


 
你已经训练好了一个强大的 PyTorch 模型，花费了数小时调整参数，并取得了令人印象深刻的结果。你最不希望看到的就是所有这些辛勤工作付诸东流！本节专门介绍保存和加载 PyTorch 模型的基本实践，确保你能够保存进度、复用模型进行推理，并与他人分享。可以将其视为创建你杰作的备份，并确切知道如何恢复它。

#### 为什么持久化很重要：检查点和部署

保存和加载模型至关重要，原因如下：

*   **检查点**：在训练期间定期保存模型的进度。这使你可以在训练中断或想要尝试不同超参数时，从特定点恢复训练。

*   **推理**：加载训练好的模型，对新数据进行预测。这是任何部署场景的核心。

*   **分享**：与其他研究人员或开发者分享你训练好的模型。

#### 推荐方法：保存状态字典

PyTorch 强烈建议只保存和加载模型的状态字典，而不是保存整个模型对象。状态字典是一个 Python 字典，包含模型的可学习参数（即层的权重和偏置）。

以下是保存状态字典更受青睐的原因：

*   **可移植性**：对模型架构或 PyTorch 版本的变化更具鲁棒性。

*   **安全性**：避免保存整个 Python 类结构，这可能带来安全风险。

*   **可读性**：提供了一种查看各种参数的简便方法。

*   **效率**：下载速度更快。

*   **简洁性**：总体上使代码更简洁、更安全。

##### 保存状态字典

要保存模型的状态字典，使用 `torch.save()` 函数：

```python
import torch
import torch.nn as nn

# 1.  设置模型，使用一些相同的代码和结构。
class TheModelClass(nn.Module):
    def __init__(self, n_feature, n_hidden, n_output):
        super(TheModelClass, self).__init__()
        self.hidden = torch.nn.Linear(n ONNX 模型可以在不同的硬件平台上运行，例如 CPU、GPU 和移动设备。这使你可以将模型部署到最具成本效益或能效最高的硬件上。

*   **优化**：ONNX Runtime 提供了优化 ONNX 模型推理的工具，可以提高性能并减少内存使用。这在资源紧张时可能非常关键。

*   **部署兼容性**：ONNX，由于可以添加的内容，非常有用。

### 转换过程：使用 `torch.onnx.export`

PyTorch 提供了 `torch.onnx.export()` 函数来将 PyTorch 模型转换为 ONNX 格式。该函数接受以下参数：

*   `model`：要导出的 PyTorch 模型。

*   `args`：样本输入张量的元组或列表。这用于追踪模型并确定数据流。


 
 *   `f`: 保存 ONNX 模型的文件路径。

*   `verbose`: 设置为 `True` 以打印有关导出过程的详细信息。

*   `opset_version`: 要使用的 ONNX opset 版本。它代表一个发布版本号，以及它能多好地转换操作。最好使用最新的兼容 opset。

为此，你需要准备好你的模型，并创建一组假数据，这些数据将映射到代码中，就像之前那样。

以下是代码：

```
import torch

import torch.onnx

import torch.nn as nn

import torch.nn.functional as F

# 示例模型（要传递给下面的函数？）——每次都要重新检查以确保其适当。

class TheModelClass(nn.Module):

def __init__(self, n_feature, n_hidden, n_output):

super(TheModelClass, self).__init__()

self.hidden = torch.nn.Linear(n_feature, n_hidden)

self.predict = torch.nn.Linear(n_hidden, n_output)

def forward(self, x):

x = F.relu(self.hidden(x))

x = self.predict(x)

return x

# 我们神经网络的 N 个特征（输入）

N, n_feature, n_hidden, n_output, batch_size, learning_rate = 100, 10, 11, 2, 32, 0.01

model = TheModelClass(n_feature, n_hidden, n_output)

# 最好确认每一步都正确——形状会是什么？

testInput = torch.randn(batch_size, n_feature)

# 导出模型

torch.onnx.export(model,                         # 正在运行的模型

testInput,                   # 示例输入（或多个输入的元组）

"simpleModel.onnx",          # 保存模型的位置（可以是文件或类文件对象）

export_params=True,          # 将训练好的参数权重存储在 ONNX 文件内

opset_version=10,           # 要使用的 ONNX 版本

do_constant_folding=True,   # 是否执行常量折叠以进行优化

input_names = ['testInput'],   # 模型的输入名称

output_names = ['output'], # 模型的输出名称

dynamic_axes={'testInput' : {0 : 'batch_size'},     # 可变长度轴

'output' : {0 : 'batch_size'}})
```

一切就绪，现在你已经了解了。

#### 专家评论：动态轴——处理可变序列长度

将 RNN 导出到 ONNX 时的一个关键挑战是处理可变序列长度。默认情况下，ONNX 要求输入张量具有固定形状。然而，RNN 可以处理不同长度的序列。

要处理可变序列长度，可以使用 `dynamic_axes` 参数传递给 `torch.onnx.export`。该参数允许你指定输入张量的哪些轴具有可变长度。这也适用于其他不涉及神经网络处理序列的可变输入数量的情况！

```
dynamic_axes={'testInput' : {0 : 'batch_size'},

'output' : {0 : 'batch_size'}}
```

#### Opset 验证

请记住，对于任何设定的版本，请确保它在两端都能工作，否则你将不得不重新实现该代码！还要确认它具有该级别的实用性，否则只会报错。

**个人见解：** 在使用 ONNX 时，我经常会遇到关于参数名称的错误——在其中设置 `key:value` 通常更容易，这样你就能确定该值。

#### 总结：随时随地部署你的模型

将 PyTorch 模型转换为 ONNX 格式开启了无限的部署可能性。通过创建模型的可移植表示，你可以在各种框架和不同的硬件平台上运行它，优化性能并降低成本。

### 11.3 使用 TorchServe 和 FastAPI 部署模型

你已经训练好了模型，将其转换为 ONNX，并准备让它向世界开放。现在你需要选择一个服务框架，以提供一种健壮且可扩展的方式来在生产环境中部署你的模型。本节重点介绍两个流行的选项：TorchServe（PyTorch 原生的服务框架）和 FastAPI（现代的 Python Web 框架），为你提供工具以选择最适合你需求的方法。虽然 TorchServe 由 PyTorch 组织构建，但 FastAPI 给你更多的自由，并且由于社区知识可能更容易实现。

#### 服务框架目标

当我们尝试部署训练好的模型时，我们希望：

1.  能够运行神经网络
2.  能够增加或减少它们
3.  能够顺利运行，没有问题或故障
4.  相对可扩展——这就是云计算可以发挥作用的地方。

让我们回顾两个可以提供帮助的框架。

#### TorchServe：使用 PyTorch 的生产工具服务模型

TorchServe 是一个对所有人都灵活且易于使用的工具。它的设立只有一个重点——允许轻松快速地提供数据，这对所有人都有很多优势。它还得到了 PyTorch 的认可，这是一个加分项。

1.  安装 -

```
pip install torchserve torch-model refinement
```

2.  使用 Model Archiver——这是为了准备能够适当运行所有部分的代码。你可以在本节中查看所有部分。

```
torch-model-archiver --model-name bert_classifier --version 1.0 --model-file model.py --serialized-file model.pt --handler handler.py --extra-files config.json
```

3.  使用以下命令实现归档中的功能

```
torchserve --start --model-store ./model_store --models bert_classifier=bert_classifier.mar --ncs
```

什么代码可能在这里有帮助？这很可能取决于你的实现，但一个快速检查清单是最好的：

*   检查 `model.py` 以进行设置。信号之后会发生什么？
*   检查并查看它是否必须与你使用的数据匹配——使用旧的训练数据来帮助它加载和启动。

对于某些代码，有一些参数会导致你卡在 100。解决方案是么去掉 `ncs`，要么添加 `--preload-model`

4.  使用 CURL 运行测试

它必须遵循 JSON 和适当的参数。所以请参考那些函数会做什么。

```
curl -v -X POST http://127.0.0.1:8080/predictions/bert_classifier -H "Content-Type: application/json" -d '{"text": "This is great"}'
```

#### FastAPI：一个现代、快速（高性能）的 Web 框架，用于构建 API

FastAPI 易于设置，易于实现你想要的功能，并且工作起来很轻松。如果出错，你可以获得更好的反馈，因为它在该领域更为常见。

##### 我们要做的关键参数：

1.  设置你是什么以及在哪里——哪个模型需要为哪个输入加载？

```python
from fastapi import FastAPI

import onnxruntime

import numpy as np

from transformers import AutoTokenizer

app = FastAPI()

# 预加载模型，加载项目需要更长的时间。请随意运行这些。

model_path = "model.onnx"

tokenizer_name = "bert-base-uncased"

tokenizer = AutoTokenizer.from_pretrained(tokenizer_name) # 设置预期内容。

onnx_session = onnxruntime.InferenceSession(model_path) # 使用文件运行会话。
```

这与之前一样，设置了相关值和名称。确保模型文件和 Tokenizer 的功能是准确的——并且已设置！所需的内容会导致错误，所以最好熟悉那部分。

2.  创建实际调用

```python
@app.post("/predict/") # 现在，为了使其易于按预期访问，请使用它

async def predict(text: str): # 获取调用的来源。

# 对输入文本进行分词

input_ids = tokenizer.encode(text, add_special_tokens=True, return_tensors="np") # 添加 Token

# 使其易于操作的内容。

ort_inputs = {'input_ids': input_ids}

ort_outs = onnx_session.run(None, ort_inputs) # 什么会进入会话？

# 结果处理步骤

prediction = ort_outs[0].argmax()

return {"prediction": int(prediction)}
```

这里运行了很多代码——它必须对所有这些内容进行分词，拥有处理所需的一切，然后才是函数本身！这有很多复杂的部分，但将展示关键点。

*   它需要哪些参数，你需要适当映射！
*   确保你返回所有需要的信息
*   理解你所看到的内容与实际使用的代码和模型的关系。

`uvicorn main:app --reload` 启动所有这些。

#### 专家评论：选择正确的部署策略


 
在`TorchServe`和`FastAPI`（或其他部署框架）之间的选择取决于您的具体需求和优先级。

1. 对于专注于 PyTorch 的系统，它基本能满足需求。这也可能是最困难的，因为使用`TorchServe`的用户不多，这意味着指导资源有限。

2. `FastAPI`使您能够轻松地从网络和神经网络中获取所需的所有信息

此外，如果外部函数更多，这也会导致更多的测试。

一如既往：使用适合您目标项目的工具。这是关键所在。

个人见解：困难在于，能够展示的功能和用途有限！所以请尝试所有方法，看看哪些有效。如果一切顺利，结果应该会很好！

#### 总结

您现在已经学会了如何使用`TorchServe`和`FastAPI`部署 PyTorch 模型。通过了解每个框架的优缺点，您可以选择最适合您特定需求的部署策略，让您的模型为世界所用！

### 11.4 云部署选项（AWS、Azure、GCP - 概述）

您已经学会了如何打包和提供模型。现在需要考虑的是模型在生产环境中运行的基础设施。对于大多数实际应用，您会希望利用云平台的可扩展性、可靠性和成本效益。将本节视为您的云环境指南，提供三大领先供应商可用选项的广泛概述：亚马逊网络服务（AWS）、微软 Azure 和谷歌云平台（GCP）。虽然本节不会为每个平台提供详细的逐步**说明**（那可能填满一整本书！），但它将为您探索这些选项并选择最适合您需求的平台奠定坚实基础。

#### 云的优势：可扩展性、可靠性和成本

在云中部署模型有几个引人注目的优势：

* **可扩展性**：云平台允许您根据需求轻松扩展或缩减基础设施，确保您的模型能够处理不同的流量负载。

* **可靠性**：云提供商提供强大的基础设施，内置冗余和故障转移机制，确保模型的高可用性。

* **成本效益**：云平台提供按需付费的定价模式，这可能比维护自己的本地基础设施更具成本效益。

* **托管服务**：云提供商提供托管服务，简化模型部署和管理，如自动扩展、监控和安全。

这些都是成功的关键，因为您不想亲自处理所有事务，而是希望仅在需要时扩展模型。

#### 云平台概览

以下是选项总结，分为 3 个层级：

1. **轻松集成** - 无需对当前代码做任何额外操作，即插即用

2. **自定义模型构建** - 需要比直接-switch 直接导出多一些代码。

3. **需要框架** - 需要您完全集成并适配代码，但回报是拥有控制权。

建议从最简单的开始，例如从"最轻松集成"开始，然后逐步深入。对于少数平台，只需几行代码即可完成部署！但不能以牺牲易理解性或易用性为代价，也不能选择限制工作方式的方案！

来看一下。

* **GCP（谷歌云平台）**：GCP 以数据分析和机器学习方面的优势著称，提供一系列用于部署 PyTorch 模型的服务。关键是 Vertex AI！ - 谷歌尽可能推广这一工具。

##### 在谷歌上训练：

```
!gcloud auth login
```

- 然后运行笔记本

##### 在谷歌云上设置。

否则，这需要实施一些步骤 - 这也是它比某些平台使用率低的原因。

* **AWS（亚马逊网络服务）**：AWS 提供全面的云计算服务，包括多种部署机器学习模型的选项。这也强制集成到 Sagemaker，而且有很多部分执行不同的专业功能。

```python
estimator.deploy(initial_instance_count=1,
    instance_type='ml.m5.large',
    endpoint_name=sagemaker_endpoint_name,
    wait=True) # 等待进程完成。
```

然后您就可以使用该端点了！

这对您的目的来说可能非常简单，或者过于僵化。

* **Azure（微软 Azure）**：Azure 提供一系列云服务，您可以用它构建管道。它的流程也完全可扩展！这是 Azure 成为现今模样的主要原因之一。

运行时，命令相对简单：

```
az ml online-endpoint invoke --name <endpoint_name> --input-data ./sample-request.json --deployment-name <deployment_name>
```

需要做的还包括加载和设置许多部分，以实现您想要创建的功能。此外，还有很多需要指定的东西，比如网络！这是更多安全性的来源，因为所有这些努力都提高了代码和 API 的安全性。然而，这也是需要采用复杂代码和框架的地方，因为它要求所有代码完全适配其中！这需要大量工作。

#### 专家评论：无服务器选项 - AWS Lambda 和 Azure Functions

对于不需要专用服务器的简单模型部署，请考虑使用无服务器函数，如`AWS Lambda`和`Azure Functions`。这些服务允许您按需运行模型推理代码，无需管理任何服务器。对于许多用例来说，这可能是一个经济高效且可扩展的解决方案。问题也可能在于它是否真的能工作，因为可能不行。

个人见解：随着时间的推移，这些平台中的许多会变得非常熟悉。这是一个需要一些研究的领域！然而，凭借技能，可以实现更多。

#### 总结：将您的模型推向新高度

在云中部署模型提供了无限可能，从增强的可扩展性和可靠性到简化的管理和成本优化。通过了解 AWS、Azure 和 GCP 提供的选项，您可以选择与特定需求一致的平台，构建稳健且可扩展的部署管道。

## 第 12 章：PyTorch 生态系统

您已经掌握了 PyTorch 的核心概念，并学会了如何构建、训练和部署自己的模型。现在，是时候 zoom out 并探索更广泛的 PyTorch 生态系统了 - 这是一个丰富的库、工具和资源集合，可以为您的深度学习工作流提供强大动力。将本章视为扩展 PyTorch 宇宙的导游，向您介绍有价值的资源，这些资源可以简化您的工作、提高您的生产力，并让您保持创新前沿。

### 12.1 PyTorch Lightning 简介：简化训练

您已经掌握了核心 PyTorch 工作流，从定义模型到编写训练循环。但随着项目复杂度的增加，管理训练相关的样板代码可能会成为重大负担。这就是`PyTorch Lightning`的用武之地 - 一个围绕 PyTorch 的轻量级包装器，帮助您组织代码并自动化许多常见任务。将`PyTorch Lightning`视为一位经验丰富的项目经理，引导您编写更简洁、更高效、更可复现的训练代码。

#### 为什么选择 Lightning？驯服训练循环

`PyTorch Lightning`解决了深度学习训练中的几个关键挑战：

* **减少样板代码**：Lightning 自动化设置训练循环、管理优化器、将数据移至 GPU 以及处理分布式训练等任务。这减少了您需要编写的代码量，使代码更易读。

* **强制执行最佳实践**：Lightning 鼓励您以结构良好的方式组织代码，将模型定义与训练逻辑分离。这改善了代码组织和可维护性。


 
 *   可复现性：Lightning 通过为代码提供清晰一致的结构，并自动化许多常见的变异来源，使创建可复现的实验变得更加容易。

#### 对你的好处：专注于科学，而非工程

通过抽象掉许多低层次的训练细节，Lightning 让你能够专注于工作的核心科学方面：设计模型、探索不同的架构，以及尝试不同的超参数。

#### 关键组件：LightningModule 和 Trainer

PyTorch Lightning 引入了两个关键组件：

*   `LightningModule`：`torch.nn.Module` 的子类，封装了你的模型定义和训练逻辑。你在 `__init__` 方法中定义模型的层，在 `forward` 方法中定义前向传播，在 `training_step` 方法中定义训练循环。你用 `configure_optimizers` 定义你选择的优化器。

*   `Trainer`：自动化训练过程。你只需将一个 `LightningModule` 和一个 `DataLoader` 传递给 `Trainer`，它就会处理其余的一切。

#### 实际示例：使用 Lightning 训练模型

以下是一个代码示例，演示了如何使用 PyTorch Lightning 定义模型并进行训练：

```
import torch

import torch.nn as nn

import torch.nn.functional as F

import torch.optim as optim

import pytorch_lightning as pl

from torch.utils.data import DataLoader, TensorDataset

# 1\. Define the model as a LightningModule

class SimpleModel(pl.LightningModule): # Call lighting class!

    def __init__(self, input_size, hidden_size, output_size, learning_rate=0.001): # Init parameters

        super().__init__() # Call the base function.

        self.linear1 = nn.Linear(input_size, hidden_size) # All the parameters!

        self.relu = nn.ReLU() # What function to use.

        self.linear2 = nn.Linear(hidden_size, output_size) # More function!

        self.learning_rate = learning_rate

    def forward(self, x):

        x = self.linear1(x) # Basic code.

        x = self.relu(x)

        x = self.linear2(x)

        return x

    def configure_optimizers(self): # Important! What Optimizer to use with what info.

        return optim.Adam(self.parameters(), lr=self.learning_rate)

    def training_step(self, batch, batch_idx): # Training Data goes here.

        x, y = batch # Split for what goes where.

        y_hat = self(x) # Output comes from here

        loss = F.cross_entropy(y_hat, y) # set the loss from the parameters

        self.log('train_loss', loss)  # for tensorboard

        if (batch_idx +1)%50==0:

            print("Loss=",loss.item())

        return loss # what to do

# 2\. Data set.

# 3.  Run the NN!

input_size = 10

hidden_size = 5

output_size = 2 # Set those details for the NN side.

model = SimpleModel(input_size, hidden_size, output_size, learning_rate = 0.01)

# Use random Data, same as before!

X = torch.randn(100, input_size)

y = torch.randint(0, output_size, (100,))

# Train loop code

train_dataset = torch.utils.data.TensorDataset(X, y)

train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)

# Initialize the trainer, this runs it all for you.

trainer = pl.Trainer(max_epochs=5, accelerator='gpu' if torch.cuda.is_available() else 'cpu') # Let the training be known

# Train

trainer.fit(model, train_loader) # Now. Train!
```

让我们剖析代码，看看每段代码的作用！

1.  设置 `LightningModule()` 来处理训练。然后，指定其输入。你应该像之前一样获取模型参数。然后，应该指定使用什么优化器。这是核心，与任何其他示例一样。

2.  然后可以将其传递给 `Trainer`——也可以跟踪哪个神经网络做什么。但是，请记住——有很多隐藏层，你不能简单地检查并查看这些指标。随着经验增加，你会知道所有这些可能出现在哪里。

就是这样。这就是训练所需的全部！有很多步骤和代码，比如 zero grad 和计算设备的设置，都已经被设置好了！

#### 专家评论：Lightning 与定制化

Lightning 的一大优点是它高度可定制。如果你需要覆盖训练循环的默认行为或添加自定义功能，你可以通过覆盖 `LightningModule` 类中的适当方法来实现。

此外，如果你在使用中遇到困难，可以随时参考原始的 torch 方法作为基础，并根据需要进行调整。

#### 个人见解：当所有步骤串联在一起时，才是力量所在。但要达到这一点，需要了解和理解每一步正在发生什么。看到许多这些基本函数被优先选择或使用，这并不罕见！

#### 总结：通往成功的精简之路

PyTorch Lightning 提供了一种精简且有组织的深度学习训练方法。通过抽象掉许多样板代码并鼓励最佳实践，Lightning 让你能够专注于工作的核心科学方面，并更快速、更有效地构建模型。

### 12.2 其他有用的 PyTorch 库：TorchVision、TorchAudio、TorchText、PyTorch Geometric

你已经探索了 PyTorch 的核心功能，为自己配备了构建和训练各种模型的工具。现在，是时候扩展你的视野，发现 PyTorch 丰富的库生态系统了，这些库为特定领域提供了专门的工具和功能。将这些库视为扩展包，为你的 PyTorch 工具库增添新能力，让你能够应对更广泛的问题。

本节将向你介绍四个关键的 PyTorch 库：TorchVision、TorchAudio、TorchText 和 PyTorch Geometric，每个库都旨在简化和加速你在深度学习特定领域的工作。

#### TorchVision：助力计算机视觉

TorchVision 是 PyTorch 中计算机视觉任务的首选库。它提供了：

*   预训练模型：广泛的预训练 CNN 架构，如 ResNet、AlexNet、VGGNet 和 EfficientNet，可用于迁移学习或特征提取。

*   数据集：便捷地访问流行的图像数据集，如 MNIST、CIFAR-10 和 ImageNet。

*   图像变换：一套全面的图像变换，如调整大小、裁剪、归一化和数据增强技术。

凭借我们到目前为止构建的代码，你现在可以简单地插入预训练架构，用单个函数对图像进行分类。

常用方法：

*   `torchvision.transforms` 这是用于变换的代码

*   `torchvision.datasets` 这是用于加载正确的、已存在的训练模型。

以下是一个示例：

```
import torch

import torchvision.models as models

import torchvision.transforms as transforms

from PIL import Image

# Load a pre-trained ResNet-18 model

resnet18 = models.resnet18(pretrained=True)

# Set to eval mode.

resnet18.eval()

# Define the transformation process

transform = transforms.Compose([

    transforms.Resize(256),

    transforms.CenterCrop(224),

    transforms.ToTensor(),

    transforms.Normalize(

        mean=[0.485, 0.456, 0.406], #Pre-Trained numbers

        std=[0.229, 0.224, 0.225] #Pre-Trained numbers

    ),

])

# Import images and test them to see

img = Image.open("./imagePath.jpg")  # set your path

img_t = transform(img)

batch_t = torch.unsqueeze(img_t, 0)

# Make it output.

resnet18.eval()

out = resnet18(batch_t) # get that output for it.

# Get the files and output!

with open('imagenet1000_clsidx_to_labels.txt') as f:  #What to map based on image labels

    data = f.readlines() # Get the data

    labels = [i.split(",")[1] for i in data] #Split apart

# Print the image and those files!

print('It loads the image.')

print(len(labels))

print('The Results from data are! = ', labels[torch.max(out,1)[1][0]].strip()) # Clean up for a file.
```

#### TorchAudio：面向声音的深度学习

TorchAudio 帮助执行涉及语音处理的多种任务。神经网络处理语音的应用总体上已经减少了不同设备中所需的处理量。

```
import torch

import torchaudio

# 1\. Load audio
```


 
 `filepath = 'audio.wav'` # 指定文件夹所在位置。

`waveform, sample_rate = torchaudio.load(filepath)`  # 加载音频、采样率等信息。

## 2. 重采样（如需要）—— 需要遵循特定的维度！

`new_sample_rate = 16000` # 使用的采样率

`resampler = torchaudio.transforms.Resample(sample_rate, new_sample_rate)` # 设置所有相关设备使用的参数，并确保一切合理！

`waveform = resampler(waveform)`

## 3. 特征提取

`mel_spectrogram_transform = torchaudio.transforms.MelSpectrogram(sample_rate=new_sample_rate, n_fft=400, hop_length=160)` # 频谱图

`mel_spectrogram = mel_spectrogram_transform(waveform)` # 使用上述参数生成频谱图。

#### TorchText：街头巷尾都在谈论

文本数据的处理带来了独特的问题。所有单词都需要从头到尾进行处理——每个句子的长度都可能不同！这些独特的问题也需要花费时间来解决，然而，通过多个步骤，可以生成强大的结果。

```
from torchtext.datasets import AG_NEWS

from torch.utils.data import DataLoader

train_iter = AG_NEWS(split='train')  # 训练集

test_iter = AG_NEWS(split='test')   # 测试集
```

一切都来自于加载和设置迭代器，并采取适当的步骤。

#### PyTorch Geometric

图通常需要大量定制的神经网络结构才能工作。这就是 PyTorch Geometric 的作用所在！此外，在这些数据样本中，你会得到节点和关系——关系就是连接和线条，将所有节点连接起来——因此称为"图"。

#### 专家点评：了解数据的复杂性

在决定使用什么工具之前，重要的是了解数据将如何响应！某些数据在各种预处理步骤下表现更好，如下所示！

**个人见解：** 对我来说，理解数据及其来源非常重要。

#### 总结：大有可为

广阔的世界在等待着你！将所学的一切应用到列表的其余部分——并勇往直前。

### 12.3 紧跟 PyTorch 的发展动态

你已经探索了 PyTorch 生态系统的核心概念和基本库。但深度学习的世界在不断发展，新的技术、架构和最佳实践正在迅速涌现。本节将介绍如何最好地跟上新动态，始终站在神经网络技术的最前沿。不过，并非所有内容都是完美或有用的。

#### 不断变化的格局：拥抱持续学习

紧跟 PyTorch 的发展动态不仅仅是被动地阅读文章或关注社交媒体账号。它需要对持续学习的承诺，以及与 PyTorch 社区的积极互动。通过主动寻找新信息并尝试新技术，你可以保持领先地位，并利用该领域的最新进展。

#### 保持了解的有价值资源：

- PyTorch 官方网站：PyTorch 网站（[`pytorch.org/`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fpytorch.org%2F)）是获取 PyTorch 官方信息的主要来源。

- PyTorch 博客：PyTorch 博客（[`pytorch.org/blog/`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fpytorch.org%2Fblog%2F)）包含关于新功能、研究和应用的文章。这通常有专家和开发者本人的高级总结，以及代码示例。

- PyTorch 社区论坛：PyTorch 论坛（[`discuss.pytorch.org/`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fdiscuss.pytorch.org%2F)）是提问、分享知识以及与其他用户交流的宝贵资源。它也有社区成员——这意味着如果你卡住了，他们可能也遇到过同样的问题。

- 在社交媒体上关注 PyTorch：在 Twitter 上关注 PyTorch（[`twitter.com/PyTorch`](https://www.google.com/url?sa=E&q=https%3A%2F%2Ftwitter.com%2FPyTorch)）是了解最新新闻和公告、研究和社区活动的绝佳方式。你还可以找到链接和新项目来关注，并找到与其他开发者联系的机会！

- HuggingFace 博客提供了对最近更新的大量内容进行了很好的、高层次的、易读的回顾。它没有那么技术性，所以如果你需要理解算法背后的理论以及想要整合的一些代码，这会很有用。

#### 专家点评：批判性眼光

这个领域发展迅速——所以不要假设所有推荐、研究或工具都会持续有效。

**个人见解：** 我经常对发布了多少东西感到不知所措！然而，我记得绝大多数并不有用——所以专注于一个工具会节省我很多时间，而不是学习所有工具并在上面浪费时间！

#### 总结

本书到此结束！你现在 hopefully 已经拥有了到达终点线所需的所有工具和知识，并继续推动和进行更多实验！

# 附录

本附录提供了对本书读者可能有帮助的补充信息。它包括对数学基础的简要回顾、常见数据科学数据集和资源列表，以及常见 PyTorch 错误的故障排除指南。

## A. 数学基础（线性代数、微积分、概率——简要回顾）

扎实的数学基础对机器学习取得成功很有帮助。这里不是任何一门课程的完整教学，但以下是一些提示。

### 线性代数

对于理解矩阵运算、向量空间和线性变换至关重要。关键概念包括：

- 向量和矩阵：它们是什么以及如何操作它们。

- 矩阵乘法：作为核心组成部分，要熟悉掌握。

- 特征值和特征向量：最难理解的概念，所以你总是可以实验一下！

### 微积分

对于理解神经网络如何通过梯度下降进行学习至关重要。关键概念包括：

- 导数：变化率，理解和使用它们。

- 链式法则：会非常困难，所以最好回头再来学习这个。

### 概率

使理解分布、似然和贝叶斯推断等概念成为可能。关键概念包括：

- 分布

- 贝叶斯逻辑

## A.1 练习题目

练习这些将提高理解。

1. `[1, 2, 3]` 和 `[4, 5, 6]` 的点积是什么？

2. 用代码写下 `ReLU` 函数。

3. 这段特定代码中使用了哪些函数？

这些答案必须是什么将有助于定义你对整体数学概念的理解！

## B. 常见数据科学数据集和资源

拥有数据是最重要的功能之一。数据量越大，你能做的就越多！同样重要的是注意它们的使用法律条款。所有规则都不同！

- Kaggle 数据集（[`www.kaggle.com/datasets`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.kaggle.com%2Fdatasets)）：获取各种重要数据的绝佳来源

- UCI 机器学习仓库（[`archive.ics.uci.edu/`](https://www.google.com/url?sa=E&q=http%3A%2F%2Farchive.ics.uci.edu%2F)）：用于分类、回归和其他机器学习任务的数据集集合。

- TensorFlow 数据集（[`www.tensorflow.org/datasets`](https://www.google.com/url?sa=E&q=https%3A%2F%2Fwww.tensorflow.org%2Fdatasets)）：可快速使用。

## B.1 数据集组织

数据通常可以以某些方式组织以更好地使用。两件事包括组织到子文件夹中（如图像和数据标注中所使用的），以及为你试图找到的内容制作单独的数据集。

## C. 常见 PyTorch 错误故障排除

调试是任何深度学习从业者必备的技能。以下是一些常见的 PyTorch 错误及其解决方法：


 
 *   形状错误：张量和矩阵未对齐——检查所有参数和文档。也有许多函数可以提供帮助。

*   设备错误：在某些情况下，某些东西可能无法移动到你认为的计算设备上！测试代码，周围有很多帮助。

*   CUDA 内存错误：内存问题随时都在发生！将其作为审查所有代码的事项即可。

*   梯度问题：如果梯度停止变化，这可能是一个需要考虑的问题。

在所有这些情况下，都要采取小步骤。如果步骤太大，将会过于困难。

## C.1 帮助解决问题的具体代码示例

以下是人们经常遇到瓶颈的一些地方，以及一些可能有帮助的工具。

*   如何从训练数据中提取结果？

因此，来自训练循环的模型和所有相关权重如下：

`model.parameters()` 显示权重，然后可以对其使用 `.weight`、`.bias` 等，并进行检查和打印输出。

请记住，有时 `print` 就是不起作用。如果是这种情况，针对这个问题可能存在什么代码！

## 结论

希望你能将所有这些好好利用——祝一路顺利！
