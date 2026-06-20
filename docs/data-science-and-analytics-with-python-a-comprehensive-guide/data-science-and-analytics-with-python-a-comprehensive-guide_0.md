# Python 数据科学与分析：综合指南

![](img/image_rsrc9HY.jpg)


## 前言

我非常荣幸地介绍 Kindson Munonye 所著的《使用 Python 进行数据科学与分析 - 综合指南》。在数据驱动的洞察力构成几乎所有领域进步基石的当下——从医疗保健和金融到教育和公共政策——比以往任何时候都更需要实用、可靠的资源来帮助专业人士和爱好者 alike 利用数据的力量。

在本书中，Kindson 提供了精心设计的、融合基础知识和实践经验的路线图，旨在帮助任何希望精通现代数据分析的人。作者强调使用 Python——一种因其可读性和蓬勃发展的生态系统而备受推崇的语言——为数据科学设定了实用、易用且高度可扩展的方法基调。主题的递进尤其值得注意，引导读者从基础统计学逐步深入到复杂的机器学习，始终以现实世界的应用和案例研究为依据。

在我与数据团队合作的多年里，我逐渐认识到一本将理论与切实实践相结合的书籍的价值。在这部作品中，Kindson 不仅揭开了复杂概念的神秘面纱，还为读者提供了解决实际问题所需的工具。我相信这本指南将成为学生、教育工作者和渴望深入研究基于 Python 的数据分析的专业人士的可靠伴侣。手握本书，您已做好充分准备，去探索数据科学所能提供的无限可能。

— Kate Hardcastle，数据科学顾问

## 序言

我很高兴呈现《使用 Python 进行数据科学与分析 - 综合指南》。多年来，我见证了数据驱动决策的变革性影响，以及 Python 成为现代分析支柱的非凡方式。在撰写本指南时，我的目标是为有抱负和经验丰富的数据科学家提供一个清晰的路线图，以掌握基本概念、探索高级技术并将其应用于现实世界的问题。

本书是我对教学、研究和实践数据科学的热情的结晶。我精心确保读者可以按照自己的节奏学习——从统计学的基础理论，到必要的 Python 编程技能，再到机器学习的前沿方法。每一章都提供了实际示例、分步教程和启发性的案例研究，反映了数据科学家日常面临的各种挑战。

无论您是第一次发现 Python 的学生，还是希望扩展工具包的经验丰富的专业人士，我希望这些页面既能作为信息丰富的参考，也能作为鼓舞人心的指南。当您深入阅读本书时，我鼓励您尝试提供的示例，并探索您感兴趣的其他数据集和研究主题。

感谢您与我一同踏上这段旅程。我期待听到这些技术如何赋能您的工作，并为当今的数据挑战激发创新的解决方案。

## 致谢

写这本书是一段学习、发现和合作的旅程。我向以下人员致以最深切的感谢：

*   Python 社区：您的热情和贡献使 Python 成为一种学习和使用的乐趣。
*   同事和导师：您的见解和鼓励对于塑造本书至关重要。
*   像您一样的读者：您对学习的热情是这部作品背后的驱动力。
*   家人和朋友：感谢您在无数写作过程中的坚定支持和耐心。

本书献给所有寻求学习、成长和创造的人。我希望它能激励您探索 Python 并释放其无限的可能性。

献给我的家人，是你们坚定不移的支持让每一步都成为可能。

### 引言

欢迎阅读《使用 Python 进行数据科学与分析 - 综合指南》。无论您是学生、数据爱好者，还是希望增强分析工具包的经验丰富的专业人士，本书旨在为您提供在数据驱动世界中蓬勃发展所需的技能和洞察力。Python 因其简单性、多功能性和不断增长的库生态系统，已成为数据科学的首选语言。在接下来的章节中，您将学习如何利用 Python 来收集、清理、分析、可视化和建模数据，以获得可操作的洞察。

本引言将为数据科学的内容、Python 为何如此适合该领域以及如何充分利用本书内容奠定基础。在本章结束时，您将对未来的旅程以及沿途将获得的知识有清晰的了解。

### 什么是数据科学？

数据科学是从数据中提取有意义信息的艺术和科学。它是一个跨学科领域，结合了计算机科学、统计学、数学和领域知识，以发现模式、构建预测模型并支持数据驱动的决策。数据科学的关键组成部分包括：

1.  数据整理（处理）：将原始、通常杂乱的数据转换为更可用的形式。
2.  探索性数据分析（EDA）：使用统计方法和可视化来理解数据分布、模式和潜在异常。
3.  机器学习与预测建模：使用算法进行预测、对对象进行分类或检测数据中的分组。
4.  数据工程：创建能够高效处理大量数据的数据管道和系统。
5.  沟通与叙事：将技术发现转化为利益相关者可操作的洞察。

其核心在于，数据科学鼓励一种分析性思维——提出问题、检验假设，并让数据引导结论。随着您在本书中的学习，您将了解如何处理数据科学流程的每个部分，将原始信息转化为清晰、基于证据的洞察。

### 为什么选择 Python 进行数据科学？

虽然有几种语言（如 R、Julia 和 Scala）在数据科学中很受欢迎，但 Python 通常是首选，因为：

1.  简单性和可读性：Python 简洁的语法有助于学习，并减少阅读或维护代码时的认知负担。
2.  广泛的库生态系统：核心库如 `NumPy`（用于数值运算）、`pandas`（用于数据操作）、`Matplotlib` 和 `Seaborn`（用于数据可视化）、`scikit-learn`（用于机器学习）以及 `TensorFlow` / `PyTorch`（用于深度学习）提供了强大、现成的工具。
3.  活跃的社区：庞大的用户群意味着丰富的教程、代码片段和支持论坛。
4.  多功能性：除了数据科学，Python 还用于 Web 开发、自动化、脚本编写和科学计算，使其成为各种项目的全能语言。

Python 的用户友好性和广泛的专业库使其成为从金融和医疗保健到营销和教育等不同领域分析的首选解决方案。

### 谁应该阅读本书？

《使用 Python 进行数据科学与分析 - 综合指南》适用于：

*   初学者和学生：如果您是数据科学或编程新手，本书通过基础解释提供了清晰的入门点。




### 如何使用本书

本指南旨在成为一本实用、可操作的资源。以下是一些建议，帮助你最大化学习效果：

1.  **从基础开始（如需要）**：如果你是 Python 新手，请仔细阅读关于 Python 基础的入门章节。熟悉数据类型、控制结构和函数等基础知识，将为后续更复杂的内容打下坚实基础。

2.  **关注工作流程**：数据科学涉及多个步骤——数据清洗、探索、建模、部署等。请按顺序阅读各章节，了解每个步骤如何建立在前一步的基础上。

3.  **动手实践代码**：遇到代码示例时，请在自己的环境（例如 `Jupyter Notebook`、`VS Code` 或任何你喜欢的 IDE）中运行它们。进行小的修改或使用不同的数据进行测试，以加深理解。

4.  **完成练习和案例研究**：你会定期遇到练习或小项目。请在查看提供的解决方案或提示之前，先尝试自己完成。

5.  **作为参考使用**：一旦掌握了基础知识，可以随意跳转阅读。例如，如果你需要复习数据可视化，可以直接跳转到目录中的相关部分。

6.  **应用于真实数据**：尽可能将所学概念应用到你自己的数据集上。这将巩固学习成果，并帮助你发现真实世界数据的细微之处。

如果你不确定从哪里开始，只需按顺序阅读本书即可。每一章都旨在自然地建立在前一章的基础上，尤其适合数据科学或 Python 的新手读者。

### 本书使用的约定

为了帮助你有效地理解材料，全文使用了以下约定：

1.  **代码块**

    ```python
    # Python 代码块示例
    import pandas as pd
    df = pd.read_csv('data.csv')
    print(df.head())
    ```

    像上面这样的代码块包含 Python 示例，你可以将其复制并在自己的开发环境中运行。

2.  **内联代码**

    当在句子中提及特定的变量、文件名或函数时，它们将以内联代码格式显示，例如：`df.head()`。

3.  **粗体文本**

    粗体用于突出关键术语或重要概念，使其在快速浏览时更加醒目。

4.  **斜体**

    斜体偶尔用于强调或引用书名、文章和其他出版物。

5.  **旁注与提示**

    每当有特别有用的提示或潜在的陷阱时，你可能会看到它与正文分开，通常以“提示”或“注意”开头。

6.  **参考文献与外部链接**

    在相关的地方，我们提供了指向文档和外部资源的链接或参考，以便进一步阅读。你通常可以通过这些链接深入了解高级主题。

通过保持这些约定，文本在视觉上保持组织性和一致性，帮助你快速查找和解读信息。

### 本书的组织结构

将本书视为一次由 Python 引导的数据科学领域探索之旅。以下是主要部分及其重点的预览：

1.  **Python 基础**

    *   复习 Python 基础知识：数据类型、控制结构、函数和面向对象编程。

    *   构建代码和理解 Python 环境的最佳实践。

2.  **数据科学必备库**

    *   介绍用于数值计算的 `NumPy` 和用于数据操作的 `pandas`。

    *   这些库构成了几乎所有基于 Python 的数据分析的支柱。

3.  **数据清洗、探索与可视化**

    *   处理缺失数据、检测异常值和创建新特征的方法。

    *   可视化工具，如 `Matplotlib`、`Seaborn`，以及可能用于动态仪表板的 `Plotly`。

4.  **统计基础与探索性数据分析（EDA）**

    *   核心统计概念：分布、假设检验、置信区间等。

    *   在构建模型之前总结和解释数据的技术。

5.  **使用 scikit-learn 进行机器学习**

    *   深入探讨模型选择、训练、超参数调优和评估。

    *   涵盖监督和无监督学习方法（例如，回归、分类、聚类）。

6.  **高级主题：NLP、时间序列和深度学习**

    *   专业主题，如自然语言处理（NLP）、时间序列预测，以及深度学习库（`TensorFlow`、`PyTorch`）的介绍。

    *   每个领域的实用编码示例和最佳实践。

7.  **部署与模型监控**

    *   在生产环境中部署模型的策略（例如，使用 `Flask`、`FastAPI` 或云平台）。

    *   随时间监控性能并管理数据或概念漂移。

8.  **真实世界案例研究**

    *   金融、医疗保健、营销等领域的端到端项目。

    *   巩固全书所学概念的演练。

9.  **最佳实践、伦理与下一步**

    *   讨论数据科学中的伦理考量、负责任的 AI 和监管指南。

    *   继续你的学习之旅并为数据科学社区做出贡献的建议。

### 设置你的环境

为了有效地跟随学习，请设置一个可靠的 Python 环境：

*   推荐使用 Python 3.8+（尽管稍旧的版本可能仍然兼容）。

*   `Anaconda` 是一个方便的选择，因为它打包了 Python、`Conda`（一个环境管理器）和许多常用的数据科学库。

*   或者，你可以从 [`www.python.org`](https://www.python.org) 安装 Python，并使用 `pip` 或 `poetry` 管理包。

*   考虑使用 `Jupyter Notebooks`、`VS Code` 或 `PyCharm` 作为你的开发环境。这些工具使原型设计和测试代码变得容易。

每一章都会列出所需的任何额外库。我们也会在相关时提供使用 `pip` 或 `conda` 安装或更新包的说明。

### 数据科学思维与工作流程

结构化的问题解决方法是成功数据科学项目的基础。典型的工作流程包括：

1.  **定义问题**

    *   清晰地陈述业务或研究问题，避免漫无目的的分析。

2.  **收集与理解数据**

    *   从可用来源收集数据，评估其相关性和局限性。

    *   进行探索性数据分析（EDA）以识别模式、异常值和初步假设。

3.  **数据准备与清洗**

    *   处理缺失或不一致的数据，删除重复项，并创建新特征。

    *   良好的数据清洗实践为准确的模型奠定基础。

4.  **建模**

    *   选择合适的算法（例如，回归、分类、聚类）。

    *   在你的数据上训练模型，然后调整超参数以获得最佳性能。

5.  **评估与验证**

    *   使用准确率、F1 分数、RMSE 或 AUC 等指标来衡量性能。

    *   采用验证方法（训练/测试集划分、交叉验证）以避免过拟合。

6.  **部署与监控**

    *   将模型集成到生产环境中（例如，Web 服务、批处理）。

    *   随着数据、趋势或业务需求的变化，持续监控和重新训练模型。

7.  **反馈与迭代**




倾听用户反馈，跟踪性能指标，并不断优化你的方法。

数据科学是一个迭代循环，而非一次性任务。

理解这一工作流程将帮助你了解本书每一章如何融入更广泛的数据科学管道。

### 关于伦理与负责任数据科学的说明

数据能力越大，责任越大。作为一名数据科学家：

*   确保隐私：仅以尊重用户同意和法规要求（例如 GDPR）的方式收集和使用数据。

*   对抗偏见：注意数据集或建模假设中的偏见。有偏见的数据可能导致不公平的结果或加剧社会不平等。

*   促进透明度：使模型可解释，或至少明确其局限性和决策过程。

*   保持知情：数据科学的伦理和法律标准在不断演变。请随时了解最新的指南和最佳实践。

从一开始就整合伦理考量，你将产出更值得信赖且更具影响力的解决方案。

### 入门指南

此时，你应该对前方的道路有了清晰的认识。如果你是编程或 Python 的新手，接下来的章节将帮助你熟悉这门语言的基础知识。如果你已有经验，可以略读 Python 基础部分，或直接跳转到关于数据操作和机器学习的章节。

以下是如何从后续内容中获得最大收益的方法：

*   实践示例：在你的环境中运行代码片段，观察其行为。

*   自由实验：更改参数，尝试不同的库，导入你自己的数据集。

*   保持好奇：关注 Python 社区中最新的包、更新和趋势。

*   练习，练习，再练习：你将这些概念应用于实际问题的次数越多，你的技能就会变得越强。

### 结论

数据科学是技术实力、创造性问题解决和批判性思维的激动人心的融合。Python 在这段旅程中是一个强大的盟友，它提供了用户友好的语法和用于分析每个阶段的广泛工具包。在本书结束时，你将精通广泛的 Python 数据科学技术——不仅具备理论知识，还拥有实际的动手经验。

在下一章中，我们将从 Python 基础开始，确保你掌握这门语言的核心特性。让我们踏上这段激动人心的冒险，解锁隐藏在你数据中的潜力。

欢迎加入，祝你学习愉快！

### 本书使用的约定

为了提升你的阅读体验并促进有效学习，我们在全书中采用了以下几种约定：

*   粗体文本：关键术语和重要概念以粗体突出显示，以确保它们引人注目。

*   斜体：对特定词语或短语的强调使用斜体表示。

*   代码块：对于技术书籍，代码片段或命令以独立的代码块呈现，以区别于普通文本。

    ```python
    def hello_world():
        print("Hello, World!")
    ```

*   侧边栏：额外的提示、说明或补充信息放置在侧边栏中，以提供额外的背景信息，而不打断主要叙述。

    > 这是一个提供补充信息的侧边栏说明示例。

*   图表和表格：使用图表、示意图和表格等视觉辅助工具来清晰地阐述复杂概念。

    ![](img/image_rsrc9HZ.jpg)

    示例图表标题

*   示例：提供实际示例以展示概念如何在现实场景中应用。

*   练习：每章末尾都包含练习，以帮助巩固你的理解，并让你能够应用所学知识。

## 1. 数据科学简介

数据科学是一个跨学科领域，它使用科学方法、算法和系统从结构化和非结构化数据中提取知识和见解。它整合了数学、统计学、计算机科学和领域专业知识的概念，以分析数据、识别模式并做出明智的决策。

### 数据科学的关键组成部分

*   数据收集与存储：从各种来源（如数据库、API、传感器或网络爬虫）收集数据。将数据存储在结构化格式（SQL 数据库）或非结构化格式（NoSQL、数据湖）中。

*   数据清洗与预处理：处理缺失值、异常值和不一致性。将原始数据转换为适合分析的格式。

*   探索性数据分析（EDA）：分析数据集以总结其主要特征。可视化数据以揭示趋势、相关性和异常。

*   统计与数学建模：应用统计技术来理解数据关系。使用数学模型进行预测或优化结果。

*   机器学习与人工智能：实现算法以构建预测或分类模型。使用 AI 技术进行自动化和高级分析。

*   数据可视化：通过图表、图形和交互式仪表板呈现数据见解。常用工具包括 `Matplotlib`、`Seaborn`、`Tableau` 和 `Power BI`。

*   部署与决策：将数据驱动的模型集成到应用程序或工作流程中。利用见解来指导业务策略、优化流程并改进决策。

### 数据科学的应用

*   商业分析：识别趋势、客户偏好和运营低效之处。

*   医疗保健：预测患者结果、个性化治疗和优化资源分配。

*   金融：欺诈检测、信用评分和投资分析。

*   零售：提升客户体验、库存管理和需求预测。

*   娱乐：推荐系统，如 Netflix 和 Spotify 使用的系统。

*   社交媒体：情感分析和内容个性化。

### 为什么数据科学很重要？

数据科学使组织能够：

*   做出数据驱动的决策，而不是依赖直觉。

*   通过见解提高效率和生产力。

*   以高精度预测未来的趋势和行为。

*   通过利用高级分析获得竞争优势。

#### 数据科学家的角色

数据科学家负责：

*   提出正确的问题以指导分析。

*   设计数据收集流程和框架。

*   开发算法和预测模型。

*   以清晰且可操作的方式向利益相关者传达发现。

本质上，数据科学是解锁数据中隐藏价值、推动创新和解决跨行业复杂问题的关键。

### Python 在数据科学中的作用

Python 已成为数据科学领域最受欢迎和广泛使用的编程语言，这得益于其简单性、多功能性以及强大的库和工具生态系统。它为数据分析、机器学习和人工智能提供了无缝体验，使其成为数据科学家的首选语言。

#### 为什么 Python 是数据科学的理想选择

*   易于学习：Python 简洁易读的语法使其对初学者友好，允许新的数据科学家快速掌握编程概念并专注于解决数据问题。它降低了统计学家和领域专家等非程序员的入门门槛。

*   广泛的库生态系统：Python 提供了丰富的库，专门用于数据操作、可视化和机器学习，例如：
    *   `NumPy`：用于数值计算和数组操作。
    *   `Pandas`：用于数据操作和分析。
    *   `Matplotlib`/`Seaborn`：用于数据可视化和绘图。
    *   `Scikit-Learn`：用于机器学习算法和模型评估。





#### TensorFlow/PyTorch：用于深度学习和神经网络。

*   **通用性与灵活性** Python 可用于广泛的任务，包括数据预处理、构建预测模型、数据可视化以及部署机器学习应用。它支持多种编程范式，如面向对象、过程式和函数式编程。

*   **社区支持** Python 拥有一个庞大且活跃的数据科学家、开发者和研究人员社区，他们为开源工具、教程和文档做出贡献。这确保了强大的支持以及新库和框架的持续开发。

*   **集成能力** Python 可以轻松地与数据库（`SQL`、`MongoDB`）、大数据工具（`Hadoop`、`Spark`）以及用于数据收集的 API 集成。它能与`R`、`Java`和`C++`等其他编程语言良好协作，使其适用于大规模、多语言项目。

*   **与 Jupyter Notebooks 的交互性** Jupyter Notebooks 是数据科学工作流程的变革者，允许用户在单个文档中组合代码、可视化和叙述性文本。这使得 Python 成为探索性数据分析、原型设计和结果共享的理想选择。

#### Python 在数据科学中的应用

1.  **数据整理与清洗** Python 提供了如`Pandas`和`NumPy`等工具，用于清理混乱的数据集、处理缺失值以及为分析准备数据。

2.  **数据可视化** 借助`Matplotlib`、`Seaborn`和`Plotly`等库，Python 可以轻松创建富有洞察力的图表、图形和交互式仪表板。

3.  **统计分析** Python 通过`SciPy`和`Statsmodels`等库支持统计计算，实现假设检验和描述性分析。

4.  **机器学习与人工智能** Python 被广泛用于使用`Scikit-Learn`、`TensorFlow`和`PyTorch`等库构建和训练机器学习模型。

5.  **大数据与自动化** Python 可与`PySpark`等大数据框架协作处理大型数据集。它可以自动化重复性任务，如数据收集、`ETL`（提取、转换、加载）和报告生成。

#### Python 在数据科学中的实际影响

Python 在许多开创性的数据科学项目中发挥了关键作用，包括：

*   **预测分析：** 在金融和零售等行业识别趋势并进行预测。

*   **推荐系统：** 为 Netflix 和亚马逊等平台提供个性化推荐。

*   **医疗分析：** 实现早期诊断和个性化治疗。

*   **自主系统：** 为自动驾驶汽车和机器人技术训练模型。

Python 的通用性、广泛的库支持和强大的社区使其成为数据科学不可或缺的工具。它能够处理数据科学流程的各个方面——从数据清洗到高级机器学习——确保其始终处于该领域创新的前沿。

### 设置您的环境（Jupyter Notebook、Anaconda 等）

Python 提供了多种工具来创建强大且无缝的数据科学任务环境。本节将引导您设置 Anaconda、Jupyter Notebook 和 Google Colab，这些对于初学者和经验丰富的数据科学家都至关重要。

#### Anaconda：一体化平台

Anaconda 是专为数据科学和机器学习设计的 Python 发行版。它预装了流行的库（例如`NumPy`、`Pandas`、`Matplotlib`）以及 Jupyter Notebook 和 Spyder 等工具。

##### 安装 Anaconda

**下载 Anaconda：**

访问 Anaconda 网站并下载适用于您操作系统（Windows、macOS 或 Linux）的安装程序。

**安装 Anaconda：**

运行安装程序并按照提示操作。选择“将 Anaconda 添加到 PATH”选项（可选，但建议高级用户使用）。

**验证安装：**

打开终端或命令提示符并输入：

```
conda --version
```

这将显示已安装的 Conda 版本。

##### 使用 Anaconda Navigator

启动 Anaconda Navigator 图形用户界面来管理环境、安装包以及启动 Jupyter Notebook 和 Spyder 等工具。

##### 创建虚拟环境

虚拟环境允许您为不同的项目隔离依赖项。

```
conda create -n myenv python=3.9
conda activate myenv
```

#### Jupyter Notebook：数据科学的交互式编码

Jupyter Notebook 是一个基于 Web 的应用程序，允许您创建和共享包含实时代码、可视化和文本的文档。

**安装 Jupyter Notebook** 如果您安装了 Anaconda，Jupyter Notebook 已包含在内。

如果使用独立的 Python，请通过`pip`安装：

```
pip install notebook
```

**启动 Jupyter Notebook** 打开终端或命令提示符并输入：

```
jupyter notebook
```

这将在`http://localhost:8888/`打开一个 Web 浏览器，您可以在其中创建和运行笔记本。

**使用 Jupyter Notebook**

*   在 Python 或 Jupyter 支持的其他语言中创建新笔记本。

*   使用 Markdown 单元格记录您的工作，使用代码单元格交互式运行 Python 代码。

#### Google Colab：免费的基于云的笔记本

Google Colab 是 Google 提供的免费、基于云的 Jupyter 笔记本环境。它非常适合数据科学项目，因为它无需设置，并提供免费的 GPU 和 TPU 访问权限。

**设置 Google Colab**

**访问 Colab：**

访问 Google Colab 并使用您的 Google 账户登录。

**创建新笔记本：**

点击`文件 > 新建笔记本`以开始一个新的笔记本。

界面类似于 Jupyter Notebook，但它运行在 Google 的云基础设施上。

**在 Colab 中安装库：**

使用`!pip install`安装额外的 Python 包：

```
!pip install pandas
```

##### Google Colab 的优势

*   **免费资源：** 访问 GPU 和 TPU 以进行加速计算。

*   **协作：** 轻松共享笔记本并实时协作。

*   **集成：** 从 Google 云端硬盘访问文件或直接上传数据集。

##### 将 Colab 连接到 Google 云端硬盘

您可以将 Colab 笔记本连接到 Google 云端硬盘以实现无缝文件访问：

```
from google.colab import drive
drive.mount('/content/drive')
```

##### 在这些工具之间进行选择

| 工具 | 最适合 | 优势 |
| --- | --- | --- |
| Anaconda | 离线项目、管理环境 | 预打包的库、虚拟环境 |
| Jupyter Notebook | 本地、交互式编码 | 易于安装、支持多种扩展 |
| Google Colab | 基于云的项目、与他人协作 | 免费 GPU/TPU 访问、无需安装 |

## Python 基础

#### 变量、数据类型和运算符

##### 变量

Python 中的变量是一个符号名称，它是对象的引用或指针。变量用于存储数据，以便在代码中稍后引用和操作。

**变量赋值：** 变量使用`=`运算符进行赋值。

```
x = 10
name = "Alice"
is_active = True
```

**动态类型：** Python 是动态类型的，这意味着您不需要显式声明变量类型；类型是从赋值的值中推断出来的。

**变量命名规则：**

*   必须以字母或下划线开头。

*   不能以数字开头。

*   可以包含字母、数字和下划线。

*   不能使用保留关键字（如`if`、`else`、`True`等）。

**1. 变量声明与初始化**

在 Python 中，变量在您赋值给它们的那一刻就被创建。无需显式声明。

```
x = 10            # 整数
name = "Alice"    # 字符串
pi = 3.14         # 浮点数
is_valid = True   # 布尔值
```

**2. 类型检查**

您可以使用`type()`函数检查变量的类型：

```
x = 10
print(type(x))  # 输出: <class 'int'>
```

**3. 重新赋值变量**

变量可以动态地重新赋值为不同的类型：

```
x = 10
x = "现在我是一个字符串"
```

**4. 全局变量与局部变量**

在函数内部定义的变量是局部变量，而在函数外部定义的变量是全局变量。

```
global_var = "我是全局变量"

def my_function():
```




## Python 基础

### 变量作用域

```python
local_var = "I am local"

print(local_var)

my_function()

print(global_var)
```

#### 使用 `global` 和 `nonlocal` 关键字

*   `global`: 在函数内部访问全局变量。
*   `nonlocal`: 在嵌套函数中访问外层函数作用域的变量。

```python
def outer_function():
    x = 10

    def inner_function():
        nonlocal x
        x += 5
        print(x)  # 15

    inner_function()

outer_function()
```

### Python 中的数据类型

Python 有几种内置的数据类型：

#### 1. 数值类型

*   `int`: 整数值（例如：`1`, `-10`, `1000`）。
*   `float`: 浮点数（例如：`3.14`, `-2.5`）。
*   `complex`: 复数（例如：`3+4j`）。

```python
x = 10       # int
y = 3.14     # float
z = 1 + 2j   # complex
```

#### 2. 序列类型

*   `str`: 字符串（例如：`"hello"`, `'Python'`）。
*   `list`: 有序、可变的集合（例如：`[1, 2, 3]`）。
*   `tuple`: 有序、不可变的集合（例如：`(1, 2, 3)`）。

```python
text = "Hello"
numbers = [1, 2, 3]  # list
point = (1, 2)       # tuple
```

#### 3. 集合类型

*   `set`: 元素唯一的无序集合（例如：`{1, 2, 3}`）。
*   `frozenset`: `set` 的不可变版本。

```python
unique_numbers = {1, 2, 3}
immutable_set = frozenset([1, 2, 3])
```

#### 4. 映射类型

*   `dict`: 键值对（例如：`{"name": "Alice", "age": 30}`）。

```python
person = {"name": "Alice", "age": 30}
```

#### 5. 布尔类型

*   `bool`: 表示 `True` 或 `False`。

```python
is_python_fun = True
```

#### 6. None 类型

*   `NoneType`: 表示值的缺失（`None`）。

```python
result = None
```

#### 7. 二进制类型

*   `bytes`: 不可变的字节序列。
*   `bytearray`: 可变的字节序列。
*   `memoryview`: 字节数据的视图。

```python
data = bytes(5)       # b'\x00\x00\x00\x00\x00'
buffer = bytearray(5) # bytearray(b'\x00\x00\x00\x00\x00')
```

### Python 中的运算符

Python 中的运算符用于对变量和值执行操作。

#### 1. 算术运算符

*   加法: `+`
*   减法: `-`
*   乘法: `*`
*   除法: `/`
*   取模: `%` (除法的余数)
*   幂运算: `**`
*   整除: `//` (整数除法)

```python
x = 10
y = 3
print(x + y)  # 13
print(x % y)  # 1
```

#### 2. 比较运算符

*   等于: `==`
*   不等于: `!=`
*   大于: `>`
*   小于: `<`
*   大于等于: `>=`
*   小于等于: `<=`

```python
x = 10
y = 20
print(x < y)  # True
```

#### 3. 逻辑运算符

*   与: `and`
*   或: `or`
*   非: `not`

```python
a = True
b = False
print(a and b)  # False
```

#### 4. 位运算符

*   与: `&` - 执行按位与操作，仅当两个输入位都为 1 时，结果位才为 1。
*   或: `|` - 执行按位或操作，当任一输入位为 1 时，结果位为 1。
*   异或: `^` - 执行按位异或操作，当输入位不同时，结果位为 1。
*   非: `~` - 执行按位非操作，反转所有位（0 变为 1，1 变为 0）。
*   左移: `<<` - 将位向左移动，相当于乘以 2 的幂。
*   右移: `>>` - 将位向右移动，相当于除以 2 的幂。

```python
x = 5  # 0101 二进制
y = 3  # 0011 二进制
print(x & y)  # 1 (二进制: 0001)
```

#### 5. 赋值运算符

*   `=`: 赋值。
*   `+=`, `-=`, `*=`, `/=`, `%=`: 增量、减量等。

```python
x = 10
x += 5  # x = x + 5
print(x)  # 15
```

#### 6. 成员运算符

*   `in`: 检查元素是否存在于序列中。
*   `not in`: 检查元素是否不存在于序列中。

```python
my_list = [1, 2, 3]
print(2 in my_list)  # True
```

#### 7. 身份运算符

*   `is`: 检查两个变量是否指向同一个对象。
*   `is not`: 检查两个变量是否不指向同一个对象。

```python
x = [1, 2, 3]
y = x
print(x is y)  # True
```

#### 8. 三元运算符

条件表达式的简写形式。

```python
x = 10
result = "Positive" if x > 0 else "Non-positive"
print(result)
```

#### 9. 特殊运算符

*   `:=` (海象运算符): 在表达式中赋值（Python 3.8 引入）。

```python
if (n := len([1, 2, 3])) > 2:
    print(n)  # 3
```

#### 运算符优先级

运算顺序（优先级）决定了表达式的求值方式。括号 `()` 可以覆盖优先级。

*   括号 `()`
*   幂运算 `**`
*   一元 `+`, `-`
*   乘法、除法、取模 `*`, `/`, `//`, `%`
*   加法、减法 `+`, `-`
*   比较 `==`, `!=`, `<`, `>`
*   逻辑 `and`, `or`

### 控制结构（If-Else，循环）

#### 条件语句（if-else）

条件语句允许你根据条件是 `True` 还是 `False` 来执行特定的代码块。它们有助于程序中的决策。

##### 1. `if` 语句

定义：仅当指定条件为 `True` 时才执行代码块。语法：

```python
if condition:
    # 如果条件为 True，则执行的代码
```

示例：

```python
age = 18
if age >= 18:
    print("You are eligible to vote.")
```

##### 2. `if-else` 语句

定义：如果条件为 `False`，则提供一个替代的代码块。语法：

```python
if condition:
    # 如果条件为 True，则执行的代码
else:
    # 如果条件为 False，则执行的代码
```

示例：

```python
age = 16
if age >= 18:
    print("You are eligible to vote.")
else:
    print("You are not eligible to vote.")
```

##### 3. `if-elif-else` 语句

定义：允许按顺序检查多个条件。执行第一个条件为 `True` 的代码块，并跳过其余部分。语法：

```python
if condition1:
    # 如果 condition1 为 True，则执行的代码
elif condition2:
    # 如果 condition2 为 True，则执行的代码
else:
    # 如果所有条件都为 False，则执行的代码
```

示例：

```python
marks = 85
if marks >= 90:
    print("Grade: A")
elif marks >= 75:
    print("Grade: B")
else:
    print("Grade: C")
```

##### 4. 嵌套 `if` 语句

定义：你可以将一个 `if` 语句嵌套在另一个内部，以检查多层条件。语法：

```python
if condition1:
    if condition2:
        # 如果 condition1 和 condition2 都为 True，则执行的代码
```

示例：

```python
age = 20
citizenship = "USA"
if age >= 18:
    if citizenship == "USA":
        print("You can vote in the USA.")
```

##### 5. 简写（三元）`if-else`

定义：允许在单行中编写简单的 `if-else` 语句。语法：

```python
value_if_true if condition else value_if_false
```

示例：

```python
age = 20
eligibility = "Eligible" if age >= 18 else "Not Eligible"
print(eligibility)
```

##### 6. 与 `if` 结合使用逻辑运算符

定义：使用 `and`、`or` 和 `not` 组合多个条件。

示例：

```python
###### 使用 `and`
age = 20
citizenship = "USA"
if age >= 18 and citizenship == "USA":
    print("You can vote.")

###### 使用 `or`
age = 16
if age < 18 or citizenship != "USA":
    print("You cannot vote.")

###### 使用 `not`
is_raining = False
if not is_raining:
    print("You can go outside.")
```

##### 7. 布尔真值测试

定义：Python 在条件语句中默认将某些值视为 `False`：

*   `False`
*   `None`
*   `0`（任何数值类型）
*   空序列和集合（`""`, `[]`, `{}`）

示例：

```python
value = 0
if value:
    print("This is True.")
else:
    print("This is False.")  # 因为 0 是 False，所以执行此行
```

##### 8. `if` 语句中的 `pass`

定义：当你需要为尚未编写的代码使用占位符时，使用 `pass`。

示例：

```python
age = 20
if age >= 18:
    pass  # 占位符，暂无操作
else:
    print("Not eligible.")
```

### 循环

循环用于只要条件为真或达到特定迭代次数，就重复执行一段代码块。Python 有两种主要的循环结构：`for` 和 `while`。

##### 1. `for` 循环

定义：为序列（如列表、元组、字符串或范围）中的每个元素执行一段代码块。

语法：

```python
for variable in sequence:
    # 在每次迭代中执行的代码
```

示例：

```python
for number in [1, 2, 3, 4, 5]:
```



## Python 循环与函数

### 循环

#### `for` 循环

使用 `range()` 与 `for` 循环生成数字序列。

```python
for i in range(5):  # 0 到 4
    print(i)

for i in range(1, 6):  # 1 到 5
    print(i)

for i in range(1, 10, 2):  # 1 到 9，步长为 2
    print(i)
```

##### 遍历其他序列

字符串：

```python
for char in "Python":
    print(char)
```

字典：

```python
my_dict = {"a": 1, "b": 2}
for key, value in my_dict.items():
    print(key, value)
```

#### `while` 循环

**定义：** 只要条件为 `True`，就执行一段代码块。

**语法：**

```python
while condition:
    # 条件为真时执行的代码
```

**示例：**

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

#### 循环中的控制语句

Python 提供了控制语句来修改循环的行为：

##### a. `break`

**定义：** 提前终止循环。

**示例：**

```python
for i in range(10):
    if i == 5:
        break
    print(i)  # 在 4 处停止
```

##### b. `continue`

**定义：** 跳过当前迭代，进入下一次迭代。

**示例：**

```python
for i in range(5):
    if i == 2:
        continue
    print(i)  # 跳过打印 2
```

##### c. `pass`

**定义：** 什么都不做；充当占位符。

**示例：**

```python
for i in range(5):
    if i == 2:
        pass  # 为未来代码预留的占位符
    print(i)
```

#### 带 `else` 的循环

**定义：** 当循环正常结束（即未遇到 `break` 语句）时，执行 `else` 块。

**语法：**

```python
for variable in sequence:
    # 每次迭代执行的代码
else:
    # 循环结束后执行的代码
```

**示例：**

```python
for i in range(5):
    print(i)
else:
    print("循环完成！")

##### 使用 `break`（else 不会执行）
for i in range(5):
    if i == 3:
        break
    print(i)
else:
    print("由于 break，这行不会执行。")
```

#### 嵌套循环

**定义：** 可以将一个循环嵌套在另一个循环内部，以遍历多个维度或序列。

**语法：**

```python
for outer in sequence1:
    for inner in sequence2:
        # 针对 outer 和 inner 每种组合的代码
```

**示例：**

```python
for i in range(3):
    for j in range(2):
        print(f"外层: {i}, 内层: {j}")
```

#### 无限循环

**定义：** 除非使用 `break` 语句或外部因素显式中断，否则永远不会终止的循环。

**示例：**

```python
while True:
    print("这是一个无限循环。")
    break  # 防止无限执行
```

#### 循环的常见模式

##### a. 数字求和

```python
numbers = [1, 2, 3, 4, 5]
total = 0
for num in numbers:
    total += num
print("总和:", total)
```

##### b. 查找列表中的最大值

```python
numbers = [3, 1, 4, 1, 5, 9]
maximum = numbers[0]
for num in numbers:
    if num > maximum:
        maximum = num
print("最大值:", maximum)
```

##### c. 遍历索引和值

使用 `enumerate()` 同时获取索引和值。

```python
names = ["Alice", "Bob", "Charlie"]
for index, name in enumerate(names):
    print(f"索引: {index}, 姓名: {name}")
```

#### 循环总结

*   `for` 循环：适用于遍历序列（列表、字符串、字典等）。
*   `while` 循环：适用于结束条件不基于序列而基于条件的循环。
*   控制语句：修改循环执行（`break`、`continue`、`pass`）。
*   `else` 块：用于在循环正常完成后执行代码。
*   高效迭代：使用 Python 的内置函数，如 `range()`、`enumerate()` 和 `zip()`，以编写清晰可读的循环。

### 函数

函数是一个可重用的代码块，用于执行特定任务。函数对于构建代码结构、提高可读性和实现重用至关重要。

#### 定义函数

**语法：**

```python
def function_name(parameters):
    """可选的文档字符串"""
    # 代码块
    return value  # 可选
```

**示例：**

```python
def greet(name):
    """按姓名问候用户。"""
    return f"Hello, {name}!"

print(greet("Alice"))  # 输出: Hello, Alice!
```

#### 函数的组成部分

*   **函数名：** 标识函数。遵循标准命名规则（字母、数字、下划线，不能是关键字）。
*   **参数/实参：** 传入函数的变量。可以有默认值。
*   **文档字符串：** 对函数用途的可选描述。用三引号（`"""`）括起来。
*   **函数体：** 执行任务的代码块。必须缩进。
*   **返回语句：** 指定函数要返回的值。如果省略，函数返回 `None`。

#### 函数参数

##### 位置参数

按顺序传递。

```python
def add(a, b):
    return a + b

print(add(3, 5))  # 输出: 8
```

##### 关键字参数

显式指定参数名。

```python
def greet(name, message):
    return f"{message}, {name}!"

print(greet(name="Alice", message="Good morning"))
###### 输出: Good morning, Alice!
```

##### 默认参数

为参数提供默认值。

```python
def greet(name, message="Hello"):
    return f"{message}, {name}!"

print(greet("Bob"))  # 输出: Hello, Bob!
```

##### 可变长度参数

`*args`：允许传递可变数量的位置参数。

```python
def add(*args):
    return sum(args)

print(add(1, 2, 3, 4))  # 输出: 10
```

`**kwargs`：允许传递可变数量的关键字参数。

```python
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=30)
###### 输出:
###### name: Alice
###### age: 30
```

#### 函数类型

##### 内置函数

Python 中预定义的函数。示例：`print()`、`len()`、`type()`、`sum()`。

```python
print(len("Hello"))  # 输出: 5
```

##### 用户自定义函数

由程序员创建的函数。

```python
def square(x):
    return x * x

print(square(4))  # 输出: 16
```

##### 匿名函数（Lambda）

*   使用 `lambda` 关键字定义。
*   适用于简短、简单的函数。

**语法：** `lambda arguments: expression`。

```python
square = lambda x: x * x
print(square(4))  # 输出: 16
```

##### 递归函数

*   调用自身的函数。
*   适用于阶乘、斐波那契数列等任务。

**示例：**

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # 输出: 120
```

##### 高阶函数

接受另一个函数作为参数或返回一个函数的函数。

示例：`map()`、`filter()`、`reduce()`。

**使用 `map` 的示例：**

```python
numbers = [1, 2, 3]
squared = map(lambda x: x ** 2, numbers)
print(list(squared))  # 输出: [1, 4, 9]
```

##### 装饰器

修改其他函数的函数。

**示例：**

```python
def decorator(func):
    def wrapper():
        print("函数调用前")
        func()
        print("函数调用后")
    return wrapper

@decorator
def say_hello():
    print("Hello!")

say_hello()
###### 输出:
###### 函数调用前
###### Hello!
###### 函数调用后
```

##### 匿名函数（Lambdas）

紧凑的、无名的单行函数。**语法：** `lambda arguments: expression`。

**示例：**

```python
add = lambda x, y: x + y
print(add(2, 3))  # 输出: 5
```

##### 内置函数

Python 提供了丰富的内置函数供日常使用。一些示例：

*   数学相关：`sum()`、`min()`、`max()`、`abs()`。
*   类型相关：`int()`、`str()`、`list()`。
*   可迭代对象：`len()`、`enumerate()`、`zip()`。
*   其他：`input()`、`print()`、`sorted()`。

#### 变量的作用域和生命周期

##### 局部变量

*   在函数内部定义。
*   仅在函数内部可访问。

```python
def my_function():
    x = 10  # 局部变量
    print(x)

my_function()
```

##### 全局变量

*   在任何函数外部定义。
*   在函数内部可访问，但不能在没有 `global` 关键字的情况下修改。

```python
x = 10

def my_function():
    global x
    x = 20  # 修改全局变量

my_function()
print(x)  # 输出: 20
```

##### 非局部变量



在嵌套函数中用于引用外层函数作用域中的变量。

```python
def outer_function():
    x = 10

    def inner_function():
        nonlocal x
        x = 20

    inner_function()
    print(x)  # Output: 20

outer_function()
```

#### 编写函数的最佳实践

*   **使用有意义的名称：**
    选择描述性的函数名和参数名。

    ```python
    def calculate_area(length, width):
        return length * width
    ```

*   **保持函数专注：**
    每个函数应执行单一、定义明确的任务。

*   **添加文档字符串：**
    为函数的目的提供清晰的文档。

    ```python
    def greet(name):
        """Greets a user by name."""
        return f"Hello, {name}!"
    ```

*   **避免副作用：** 尽量减少函数内部对全局变量的更改。

*   **使用默认参数和关键字参数：** 使函数更灵活、更直观。

### 模块和包

模块和包对于组织和重用 Python 代码至关重要。它们有助于使代码库模块化、易于维护且更易于导航。

#### Python 中的模块

##### 什么是模块？

模块是一个单独的 Python 文件，包含可在其他 Python 程序中重用的定义（例如，变量、函数、类）。模块允许你将代码逻辑地组织到单独的文件中。

##### 创建模块

创建一个 Python 文件 (`my_module.py`)：

```python
###### my_module.py
def greet(name):
    return f"Hello, {name}!"

PI = 3.14159
```

在另一个文件中使用该模块：

```python
###### main.py
import my_module

print(my_module.greet("Alice"))  # Output: Hello, Alice!
print(my_module.PI)  # Output: 3.14159
```

##### 导入模块

基本导入：

```python
import my_module
```

为模块设置别名：

```python
import my_module as mm
print(mm.PI)
```

导入特定定义：

```python
from my_module import greet, PI
print(greet("Bob"))
```

导入所有定义：

```python
from my_module import *
print(greet("Charlie"))
```

##### 内置模块

Python 自带多个内置模块。示例包括：

`math`：提供数学函数。

```python
import math
print(math.sqrt(16))  # Output: 4.0
```

`os`：与操作系统交互。

```python
import os
print(os.name)  # Output: posix (on Linux/Mac)
```

#### Python 中的包

##### 什么是包？

包是一个包含多个模块和一个特殊 `__init__.py` 文件的目录。它用于将 Python 程序组织成模块的层次结构目录。

##### 包的结构

```
mypackage/
    __init__.py
    module1.py
    module2.py
```

`__init__.py`：
一个空文件或用于初始化包的文件。在 Python 2.x 中，目录要被视为包，此文件是必需的（在 Python 3.x 中是可选的，但仍然使用）。

示例包：

目录结构：

```
mypackage/
    __init__.py
    math_ops.py
    string_ops.py
```

`math_ops.py`：

```python
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b
```

`string_ops.py`：

```python
def to_uppercase(text):
    return text.upper()

def to_lowercase(text):
    return text.lower()
```

使用包：

导入并使用特定模块：

```python
from mypackage import math_ops, string_ops

print(math_ops.add(10, 5))  # Output: 15
print(string_ops.to_uppercase("hello"))
###### Output: HELLO
```

导入特定函数：

```python
from mypackage.math_ops import add
print(add(3, 7))  # Output: 10
```

##### 模块与包的区别

| 方面 | 模块 | 包 |
| --- | --- | --- |
| 定义 | 单个 Python 文件 (`.py`)。 | 包含多个模块的目录。 |
| 目的 | 组织相关代码。 | 逻辑地组织多个模块。 |
| 示例 | `math.py`, `my_module.py`。 | 像 `mypackage/` 这样的文件夹。 |
| 所需文件 | 一个 `.py` 文件。 | `__init__.py`（在 Python 3.x 中可选）。 |

#### 使用第三方包

Python 的标准库可以使用第三方包进行扩展。这些包通常托管在 PyPI（Python 包索引）上。

##### 使用 `pip` 安装包

安装一个包：

```bash
pip install requests
```

使用该包：

```python
import requests
response = requests.get("https://api.example.com")
print(response.status_code)
```

##### 管理包版本

检查已安装的包：

```bash
pip list
```

升级一个包：

```bash
pip install --upgrade requests
```

卸载一个包：

```bash
pip uninstall requests
```

#### Python 中模块和包的总结

##### 模块的优势：

*   **代码重用：** 编写一次，多次使用。
*   **提高可读性：** 更小的、模块化的文件。
*   **易于调试和维护。**

##### 包的优势：

*   **有组织的代码库：** 将相关模块分组在一起。
*   **支持命名空间：** 避免模块之间的名称冲突。
*   **适用于大型项目的可扩展结构。**

##### 示例用例：

*   一个模块可能处理用户身份验证 (`auth.py`)。
*   一个包可能将所有与用户相关的功能组织到一个包中 (`user_management/`)。

### 错误和异常处理

当 Python 解释器遇到无法处理的内容时，就会发生错误和异常。Python 提供了一个强大的机制，使用异常处理来处理这些情况。

#### Python 中的错误

##### 错误类型

**语法错误：**
当代码不符合 Python 的语法规则时发生。示例：

```python
if True    # Missing colon
    print("Syntax Error")
```

这些错误在解析阶段被检测到，并且不允许程序运行。

**运行时错误：**
在程序执行期间发生。示例：

```python
print(10 / 0)  # ZeroDivisionError
```

#### Python 中的异常

##### 什么是异常？

异常是在运行时发生的错误，会中断程序的正常流程。异常是表示错误的 Python 对象。

##### 常见的内置异常

以下是一些常见的异常：

*   `ZeroDivisionError`：除以零。
*   `ValueError`：无效的值。
*   `TypeError`：不兼容类型之间的无效操作。
*   `IndexError`：序列的索引超出范围。
*   `KeyError`：访问字典中不存在的键。
*   `FileNotFoundError`：对不存在的文件进行文件操作。

#### 处理异常

##### `try` 和 `except` 块

语法：

```python
try:
    # 可能引发异常的代码
except ExceptionType:
    # 处理异常的代码
```

示例：

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero.")
```

##### 多个 `except` 块

你可以分别处理不同的异常：

```python
try:
    num = int(input("Enter a number: "))
    result = 10 / num
except ValueError:
    print("Invalid input! Please enter a number.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
```

##### 捕获所有异常

使用 `Exception` 来捕获任何异常。

```python
try:
    result = 10 / 0
except Exception as e:
    print(f"An error occurred: {e}")
```

#### `else` 和 `finally` 块

##### `else` 块

如果没有引发异常，则执行。示例：

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print("Division successful:", result)
```

##### `finally` 块

无论是否引发异常都会执行。通常用于清理操作（例如，关闭文件或数据库连接）。示例：

```python
try:
    file = open("test.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found.")
finally:
    file.close()  # 确保文件被关闭
```

#### 引发异常

##### 使用 `raise`

你可以手动引发异常。

语法：

```python
raise ExceptionType("Custom error message")
```

示例：

```python
age = -5
if age < 0:
    raise ValueError("Age cannot be negative!")
```

##### 自定义异常

你可以通过继承 `Exception` 来定义自定义异常。示例：

```python
class NegativeValueError(Exception):
    pass

num = -1
if num < 0:
    raise NegativeValueError("Number cannot be negative.")
```

#### 异常层次结构



## Python 异常处理与数据预处理

### Python 异常处理

Python 中所有异常都继承自 `BaseException` 类。一些常见的子类型包括：

*   `Exception`：大多数异常的基类。

*   `ArithmeticError`：`ZeroDivisionError` 和 `OverflowError` 等错误的父类。

*   `LookupError`：`IndexError` 和 `KeyError` 等错误的父类。

你可以使用以下命令查看完整的继承层次：

```python
print(Exception.__mro__)
```

#### 使用 `with` 进行上下文管理

对于文件处理等操作，Python 提供了 `with` 语句来确保资源被正确清理。

示例：

```python
try:
    with open("test.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File not found.")
```

#### 示例：综合错误处理

```python
def divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        return "Cannot divide by zero."
    except TypeError:
        return "Inputs must be numbers."
    else:
        return f"Result: {result}"
    finally:
        print("Execution complete.")

print(divide(10, 2))  # Output: Result: 5.0
print(divide(10, 0))  # Output: Cannot divide by zero.
print(divide(10, "a"))  # Output: Inputs must be numbers.
```

#### 异常处理最佳实践

*   捕获特定异常：除非绝对必要，否则避免捕获通用异常。
*   使用 `finally` 进行清理：确保资源（文件、连接）被正确释放。
*   避免静默失败：始终提供有意义的错误消息。
*   抛出有意义的异常：必要时使用自定义异常以提高清晰度。
*   最小化 `try` 块的使用：保持 `try` 块小巧，以隔离易出错的代码。

### 章节总结

本章更深入地介绍了 Python 编程的基础方面：

*   变量和数据类型的概述，包括整数、浮点数、字符串、布尔值以及更高级的结构如列表、元组、集合和字典。
*   算术、比较和逻辑运算符，并附有说明其用法的示例。
*   条件逻辑（`if`、`elif`、`else`）和循环结构（`for`、`while`），展示如何控制程序流程。
*   创建用户定义函数并利用内置函数编写模块化、简洁的代码。
*   使用模块和包来有效地组织和重用代码。
*   使用 `try-except` 块处理常见错误和异常，以提高代码可靠性。

## 使用 Python 进行数据预处理

数据预处理是数据科学或机器学习流程中最关键的步骤之一。在构建预测模型或提取洞察之前，必须确保数据干净、一致且结构良好。适当的预处理可以大大提高模型的准确性、性能和泛化能力。

本章探讨数据预处理的关键步骤，以及 Python 库（如 `Pandas`、`NumPy` 和 `scikit-learn`）如何简化这一过程。

### 为什么数据预处理很重要？

现实世界的数据通常是混乱、不完整和不一致的。这可能是由于数据录入错误、传感器读数缺失或数据格式不一致造成的。预处理可以解决这些问题：

*   提高数据质量：去除噪声、修复不一致性和处理缺失值可以带来更可靠的分析。
*   提高模型性能：干净且结构良好的数据有助于机器学习模型更快收敛并表现更好。
*   促进特征工程：预处理为提取能够增强预测能力的有意义特征奠定了基础。

### 数据预处理的常见步骤

虽然具体步骤取决于数据集和问题，但数据预处理通常涉及：

*   数据加载：从各种来源（CSV、Excel、SQL 数据库、API）导入数据。
*   数据检查：了解数据结构、类型、维度和摘要统计信息。
*   处理缺失值：通过删除行或填充值来管理不完整的信息。
*   处理异常值：识别和处理与大多数数据点偏差显著的数据点。
*   数据清洗：更正数据类型、删除重复项、修复格式问题。
*   特征缩放和归一化：调整特征尺度以提高模型训练稳定性。
*   编码分类变量：将分类特征转换为模型可以理解的数值格式。
*   将数据拆分为训练集和测试集：确保模型能很好地泛化到未见过的数据。

### 你需要的工具

Python 库：

*   `Pandas`：用于数据操作、加载和清洗。
*   `NumPy`：用于数值运算和数组操作。
*   `Matplotlib`/`Seaborn`：用于数据可视化和探索性数据分析。
*   `Scikit-learn`：用于特征编码、缩放和模型评估。

安装：

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 数据加载

首先导入所需的库并加载数据集。假设你有一个名为 `data.csv` 的 CSV 文件：

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

##### Load the dataset
df = pd.read_csv('data.csv')
```

*   使用 `pd.read_csv()`、`pd.read_excel()` 或 `pd.read_sql()` 加载数据。
*   使用 `df.head()` 检查前几行以了解结构。

#### 数据检查

为了对预处理做出明智的决策，你需要了解数据的形状和基本统计信息。

```python
#### View the first 5 rows
print(df.head())
#### Get basic info: column names, data types, and non-null counts
print(df.info())
#### Descriptive statistics: count, mean, std, min, max, quartiles
print(df.describe())
```

需要关注的内容：

*   数据类型：列是数值型、分类型还是日期时间型？
*   缺失值：哪些列有空条目？
*   统计摘要：是否有可疑值或异常值？

#### 处理缺失值

缺失数据很常见。`Pandas` 使用 `NaN` 表示缺失条目。

识别缺失数据：你可以使用 `isnull()` 和 `sum()` 检查缺失值。这将显示每列缺失值的数量。

```python
print(df.isnull().sum())
```

#### 填充策略：

删除缺失数据：你可以使用 `dropna()` 方法删除包含缺失值的行。但是，这种方法可能导致数据丢失，并不总是理想的。

```python
df_cleaned = df.dropna()   # Not always ideal as you lose data
```

用常数或均值/中位数/众数填充：

```python
df['Age'] = df['Age'].fillna(df['Age'].mean())   # numeric column
df['Category'] = df['Category'].fillna(df['Category'].mode()[0]) # categorical
```

前向/后向填充（用于时间序列）：

```python
df['Value'] = df['Value'].fillna(method='ffill')
```

#### 处理异常值

异常值会扭曲统计度量和模型。使用可视化方法检测它们：

```python
sns.boxplot(x=df['Salary'])
plt.show()
```

处理异常值的策略：

*   删除异常值：简单地删除具有极端值的行。
*   截断或裁剪：将值限制在某个百分位数范围内。
*   变换：应用对数或平方根变换以减少偏度。

将超过第 99 百分位数的极端值截断的示例：

```python
upper_limit = df['Salary'].quantile(0.99)
df.loc[df['Salary'] > upper_limit, 'Salary'] = upper_limit
```

## 数据清洗

数据清洗对于确保数据集的准确性和可靠性至关重要。它涉及更正或删除不准确的记录、处理缺失值以及解决不一致之处。此过程有助于消除可能导致误导性分析或模型性能不佳的错误。适当的数据清洗为有效的数据预处理和后续数据分析任务奠定了基础。

```python
df['Date'] = pd.to_datetime(df['Date'])  # Convert to datetime
df['Price'] = df['Price'].astype(float)  # Convert to float
```

删除重复项：

```python
df = df.drop_duplicates()
```

去除字符串中的空格：

```python
df['Name'] = df['Name'].str.strip()
```

### 特征缩放和归一化



机器学习算法（尤其是那些基于距离度量或梯度优化的算法）通常能从缩放后的数据中受益。

### 标准化（Z-Score 归一化）

标准化是一种数据预处理技术，用于重新缩放特征，使其具有标准正态分布的属性，即均值为零，标准差为一。这个过程也称为 Z-Score 归一化，它确保每个特征对模型性能的贡献相等，特别是当特征具有不同的单位或尺度时。

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
df[['Height', 'Weight']] = scaler.fit_transform(df[['Height', 'Weight']])
```

### 最小-最大缩放

最小-最大缩放是一种归一化技术，用于将数值特征缩放到特定范围，通常在 0 和 1 之间。它通过减去最小值并除以特征的范围（最大值 - 最小值）来转换数据。

#### 公式

$$X_{\text{scaled}} = \frac{X - X_{\text{min}}}{X_{\text{max}} - X_{\text{min}}}$$

#### 为什么使用最小-最大缩放？

*   **统一尺度**：确保所有特征对结果的贡献相等，这对于神经网络和 k-近邻等算法尤为重要。
*   **保留关系**：保持原始数据的关系和分布。

##### 示例

```python
from sklearn.preprocessing import MinMaxScaler

mm_scaler = MinMaxScaler()
df[['Income']] = mm_scaler.fit_transform(df[['Income']])
```

##### 何时使用

*   **标准化**：当数据可能有任何范围且可能包含异常值时。
*   **最小-最大缩放**：当你知道数据的范围并且希望值在 0 和 1 之间时。

### 类别变量编码

模型需要数值输入。将类别转换为数字：

#### 独热编码

```python
df = pd.get_dummies(df, columns=['Gender', 'Country'], drop_first=True)
```

#### 标签编码

标签编码是数据预处理中使用的一种技术，用于将类别变量转换为数值。由于许多机器学习算法需要数值输入，标签编码将每个唯一的类别转换为一个不同的整数。

##### 工作原理

*   **类别数据**：由标签或名称组成（例如，“红色”、“绿色”、“蓝色”）。
*   **标签编码**：为每个唯一类别分配一个唯一的整数（例如，“红色” → 0，“绿色” → 1，“蓝色” → 2）。

这种方法为每个类别创建单独的二进制列，消除了任何序数含义。

##### 示例

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()
df['Category'] = le.fit_transform(df['Category'])
```

##### 何时使用

*   **独热编码**：名义类别特征（没有内在顺序）。
*   **标签编码**：有序特征（具有自然顺序）。

### 将数据拆分为训练集和测试集

在建模之前，拆分数据以评估在未见数据上的性能。

```python
from sklearn.model_selection import train_test_split

X = df.drop('Target', axis=1)
y = df['Target']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

##### 关键点

*   `test_size`：指定用于测试的数据比例。
*   `random_state`：确保可重复性。

### 综合应用：工作流示例

```python
#### 1. 加载数据
df = pd.read_csv('data.csv')

#### 2. 检查数据
print(df.info())
print(df.describe())

#### 3. 处理缺失值
df['Age'].fillna(df['Age'].mean(), inplace=True)

#### 4. 处理异常值
upper_limit = df['Income'].quantile(0.99)
df.loc[df['Income'] > upper_limit, 'Income'] = upper_limit

#### 5. 数据清洗
df = df.drop_duplicates()
df['Date'] = pd.to_datetime(df['Date'])

#### 6. 特征缩放
scaler = StandardScaler()
df[['Height','Weight']] = scaler.fit_transform(df[['Height','Weight']])

#### 7. 类别变量编码
df = pd.get_dummies(df, columns=['Gender','Country'], drop_first=True)

#### 8. 拆分数据
X = df.drop('Target', axis=1)
y = df['Target']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 章节总结

本章涵盖了使用 Python 进行数据预处理的基本技术：

*   **数据加载与检查**：使用 Pandas 加载数据并检查其结构
*   **缺失值处理**：包括填充和删除在内的各种策略
*   **异常值检测**：使用统计和可视化方法
*   **数据清洗**：转换数据类型和删除重复项
*   **特征缩放**：标准化和最小-最大缩放
*   **类别编码**：独热编码和标签编码
*   **数据拆分**：创建训练集和测试集

这些预处理步骤对于为机器学习模型和统计分析准备数据至关重要。Python 库 Pandas、NumPy 和 scikit-learn 提供了实现这些技术的有效工具。

## Pandas

在不断发展的数据科学和分析领域，高效操作和分析数据的能力至关重要。Pandas 是一个强大的开源 Python 库，已成为全球数据专业人员的基石工具。无论你是经验丰富的数据科学家还是好奇的初学者，掌握 Pandas 都能显著增强你的数据处理能力。本文深入探讨了 Pandas 的基础知识，探索其功能、特性和实际应用。

### 什么是 Pandas？

Pandas 是一个专为数据操作和分析设计的开源 Python 库。它建立在 NumPy 之上，提供了高性能、易于使用的数据结构和数据分析工具。“Pandas”这个名字来源于“面板数据”，这是一个计量经济学术语，指多维数据。

#### 主要特性

*   **数据结构**：提供 `Series` 和 `DataFrame` 对象，分别用于处理一维和二维数据。
*   **数据操作**：便于执行合并、重塑、选择以及数据清洗等操作。
*   **处理缺失数据**：提供检测、删除和替换缺失值的工具。
*   **时间序列支持**：具备处理日期、时间和时间索引数据的广泛功能。
*   **集成**：与 Matplotlib（用于可视化）和 scikit-learn（用于机器学习）等其他 Python 库无缝集成。

### 安装 Pandas

在使用 Pandas 之前，请确保它已安装在你的 Python 环境中。你可以使用 `pip` 或 `conda` 安装 Pandas。

#### 使用 `pip`

```bash
pip install pandas
```

#### 使用 `conda`

如果你使用的是 Anaconda 或 Miniconda：

```bash
conda install pandas
```

#### 验证安装

要确认 Pandas 是否正确安装，你可以检查其版本：

```python
import pandas as pd
print(pd.__version__)
```

### Pandas 数据结构

Pandas 的核心是两个主要数据结构：`Series` 和 `DataFrame`。理解这些结构是有效利用 Pandas 进行数据分析的基础。

#### Series

`Series` 是一个一维带标签的数组，能够保存任何类型的数据（整数、字符串、浮点数、Python 对象等）。`Series` 中的每个元素都与一个索引标签相关联。

##### 创建 Series

```python
import pandas as pd

###### 从列表创建
data = [10, 20, 30, 40]
series = pd.Series(data)
print(series)
```

###### 输出：

```
0    10
1    20
2    30
3    40
dtype: int64
```

你也可以指定自定义索引：

```python
series = pd.Series(data, index=['a', 'b', 'c', 'd'])
print(series)
```

###### 输出：

```
a    10
b    20
c    30
d    40
dtype: int64
```

#### DataFrame

`DataFrame` 是一个二维带标签的数据结构，其列可以包含不同类型的数据。它可以被看作是 Python 中的表格或电子表格。

### 创建 DataFrame

你可以通过创建一个字典来创建 Pandas DataFrame，其中键是列名，值是该列下的值列表。

```python
###### 从字典创建
data = {
```



## Pandas 基础操作

### 创建 DataFrame

DataFrame 可以从多种数据源创建：

*   从列表和字典创建
*   从 NumPy 数组创建
*   从外部数据源创建（例如 CSV、Excel）

#### 从列表和字典创建

```python
data = {
    'Product': ['Laptop', 'Tablet', 'Smartphone'],
    'Price': [1200, 600, 800],
    'Stock': [50, 150, 300]
}

df = pd.DataFrame(data)

print(df)
```

输出：

```
Product  Price  Stock
0     Laptop   1200     50
1     Tablet    600    150
2  Smartphone    800    300
```

#### 从 NumPy 数组创建

```python
import numpy as np

data = np.array([
    [1, 'Alice', 25],
    [2, 'Bob', 30],
    [3, 'Charlie', 35]
])

df = pd.DataFrame(data, columns=['ID', 'Name', 'Age'])

print(df)
```

输出：

```
ID     Name Age
0  1    Alice  25
1  2      Bob  30
2  3  Charlie  35
```

当从包含混合数据类型的 NumPy 数组创建 DataFrame 时，Pandas 会分配一个通用数据类型（通常是 `object`）以容纳所有元素。

#### 从外部数据源创建

Pandas 可以通过读取各种外部数据源（如 CSV 文件、Excel 电子表格、SQL 数据库、JSON 文件等）来创建 DataFrame。

##### 示例：读取 CSV 文件

```python
df = pd.read_csv('data.csv')
```

确保文件路径正确且 CSV 格式正确。

### 导入数据

使用 Pandas 内置的、针对不同文件格式定制的函数，导入数据非常简单。

*   CSV 文件：`read_csv()`
    使用 `read_csv()` 函数从 CSV（逗号分隔值）文件导入数据，便于在 Pandas 中进行轻松的数据操作和分析。

*   Excel 文件：`read_excel()`
    使用 `read_excel()` 函数从 Excel 电子表格读取数据，支持多个工作表和各种 Excel 格式，实现无缝数据集成。

*   JSON 文件：`read_json()`
    使用 `read_json()` 函数解析 JSON（JavaScript 对象表示法）文件，便于从 Web API 和其他来源导入结构化数据。

*   SQL 数据库：`read_sql()`
    使用 `read_sql()` 函数执行 SQL 查询并直接从 SQL 数据库检索数据，实现高效的数据提取和分析。

*   Parquet 文件：`read_parquet()`
    使用 `read_parquet()` 函数读取 Parquet 文件，这是一种列式存储格式，提供高效的数据压缩和编码，以实现更快的数据处理。

*   HTML 表格：`read_html()`
    使用 `read_html()` 函数从 HTML 网页中抓取并导入表格，允许从在线来源提取表格数据。

##### 示例：读取 Excel 文件

```python
df = pd.read_excel('sales_data.xlsx', sheet_name='January')
```

### 导出数据

处理和分析数据后，您可能希望将其导出以用于报告或进一步使用。

*   CSV 文件：`to_csv()` – 将 DataFrame 导出为 CSV（逗号分隔值）文件，便于在广泛支持的格式中轻松共享和存储数据。
*   Excel 文件：`to_excel()` – 将 DataFrame 写入 Excel 文件，支持多个工作表并保留数据类型，以便与 Excel 应用程序无缝集成。
*   JSON 文件：`to_json()` – 将 DataFrame 转换为 JSON（JavaScript 对象表示法）格式，非常适合使用 JSON 数据的 Web 应用程序和 API。
*   SQL 数据库：`to_sql()` – 将 DataFrame 插入 SQL 数据库表，便于使用 SQL 查询进行数据存储和检索。
*   Parquet 文件：`to_parquet()` – 将 DataFrame 存储为 Parquet 格式，这是一种针对性能和高效数据压缩进行优化的列式存储文件格式。

##### 示例：写入 CSV 文件

```python
df.to_csv('processed_sales_data.csv', index=False)
```

##### 参数：

*   `path_or_buf`：目标路径。
*   `sep`：分隔符。
*   `index`：是否写入行名（默认为 `True`）。
*   `columns`：要写入的特定列。

### 数据探索

在深入分析之前，探索和理解数据至关重要。Pandas 提供了多种方法来有效检查 DataFrame。

#### 查看数据

##### 显示前几行

```python
print(df.head())  # 默认显示前 5 行
print(df.head(10))  # 前 10 行
```

##### 显示后几行

```python
print(df.tail())  # 默认显示后 5 行
```

#### 摘要统计

要查看摘要统计信息，可以使用 `describe()` 方法。

```python
print(df.describe())
```

输出：

```
Price        Stock
count      3.000000     3.000000
mean   866.666667   166.666667
std    300.000000    125.827627
min    600.000000     50.000000
25%    700.000000    100.000000
50%    800.000000    150.000000
75%    900.000000    250.000000
max   1200.000000    300.000000
```

`describe()` 默认提供数值列的统计信息。使用 `df.describe(include='all')` 以包含非数值列。

#### 数据类型和信息

要查看 DataFrame 的数据类型和信息，可以使用 `info()` 方法。

```python
print(df.info())
```

输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3 entries, 0 to 2
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   Product 3 non-null      object
 1   Price   3 non-null      int64
 2   Stock   3 non-null      int64
dtypes: int64(2), object(1)
memory usage: 200.0+ bytes
```

```python
print(df.dtypes)
```

输出：

```
Product    object
Price        int64
Stock        int64
dtype: object
```

#### 检查缺失值

要检查缺失值，可以使用 `isnull()` 方法。

```python
print(df.isnull())
```

输出：

```
Product  Price  Stock
0    False  False  False
1    False  False  False
2    False  False  False
```

要获取每列缺失值的总数：

```python
print(df.isnull().sum())
```

### 数据清洗与准备

原始数据通常包含不一致性、缺失值或重复项。清洗和准备数据可确保分析的准确性。

#### 处理缺失数据

缺失数据会扭曲分析结果。Pandas 提供了识别和处理缺失值的方法。

##### 识别缺失值

```python
print(df.isnull())
```

###### 删除缺失值

删除包含任何缺失值的行：

```python
df_cleaned = df.dropna()
```

删除包含任何缺失值的列：

```python
df_cleaned = df.dropna(axis=1)
```

删除所有值都缺失的行：

```python
df_cleaned = df.dropna(how='all')
```

##### 填充缺失值

用特定值填充：

```python
df_filled = df.fillna(0)
```

用前向填充（传播最后一个有效观察值）：

```python
df_filled = df.fillna(method='ffill')
```

用后向填充：

```python
df_filled = df.fillna(method='bfill')
```

#### 删除重复项

重复行会扭曲分析。根据需要检测并删除它们。

```python
##### 识别重复行
duplicates = df.duplicated()

##### 删除重复行
df_unique = df.drop_duplicates()
```

##### 参数：

*   `subset`：用于识别重复项的列。
*   `keep`：要标记哪些重复项（`'first'`、`'last'`、`False`）。

#### 数据类型转换

确保每列具有适当的数据类型对于准确分析至关重要。

```python
##### 将 'Price' 转换为浮点数
df['Price'] = df['Price'].astype(float)

##### 将 'Stock' 转换为字符串
df['Stock'] = df['Stock'].astype(str)
```

如果数据包含不兼容的类型，转换可能会失败。根据需要处理异常。

##### 重命名列

为了清晰或一致性，您可能需要重命名列。

```python
##### 重命名列
df = df.rename(columns={'Price': 'Cost', 'Stock': 'Inventory'})
```

或者，重命名所有列：

```python
df.columns = ['Product_Name', 'Cost', 'Inventory']
```



数据操作涉及对数据进行转换以更好地满足分析需求。Pandas 提供了一套高效的数据操作工具。

### 数据筛选

根据特定条件筛选行。

```python
##### 筛选库存大于 100 的产品
high_inventory = df[df['Inventory'] > 100]
print(high_inventory)
```

###### 输出：

```
Product  Cost  Inventory
1     Tablet   600        150
2  Smartphone   800        300
```

### 数据排序

根据一个或多个列对数据进行排序。

```python
##### 按成本升序排序
df_sorted = df.sort_values(by='Cost')
print(df_sorted)
```

###### 输出：

```
Product  Cost  Inventory
1     Tablet   600        150
2  Smartphone   800        300
0     Laptop  1200         50
```

### 分组与聚合

数据分组允许根据特定标准聚合数据，便于洞察数据子集。

```python
##### 按产品分组并计算总库存
grouped = df.groupby('Product')
inventory_sum = grouped['Inventory'].sum()
print(inventory_sum)
```

###### 输出：

```
Product
Laptop        50
Smartphone    300
Tablet        150
Name: Inventory, dtype: int64
```

##### 多重聚合：

你可以对分组数据应用多个聚合函数，如下所示。

```python
agg_stats = grouped.agg({
    'Cost': ['mean', 'max'],
    'Inventory': 'sum'
})
print(agg_stats)
```

###### 输出：

```
Cost      Inventory
              mean   max
Product
Laptop      1200.0  1200          50
Smartphone   800.0   800         300
Tablet       600.0   600         150
```

## 合并与连接数据框

合并多个数据框是一项常见任务，能够实现全面的数据分析。

### 连接

连接操作可以将数据框垂直（按行）或水平（按列）追加。

```python
df1 = pd.DataFrame({
    'ID': [1, 2, 3],
    'Name': ['Alice', 'Bob', 'Charlie']
})

df2 = pd.DataFrame({
    'ID': [4, 5, 6],
    'Name': ['David', 'Eve', 'Frank']
})

##### 垂直连接
df_concat = pd.concat([df1, df2], ignore_index=True)
print(df_concat)
```

###### 输出：

```
ID     Name
0   1    Alice
1   2      Bob
2   3  Charlie
3   4    David
4   5      Eve
5   6    Frank
```

##### 水平连接

水平连接是一种将两个或多个数据框并排（按列）组合的方法。在 pandas 中，这通常使用 `pd.concat()` 函数并设置 `axis=1` 来完成。

*   基本语法：
    *   使用 `pd.concat([df1, df2], axis=1)`
    *   `axis=1` 参数指定按列连接

*   要求：
    *   数据框通常应具有相同的行数
    *   行索引应对齐（尽管 pandas 会处理不匹配的索引）

*   常见用例：
    *   组合来自不同数据源的特征
    *   向现有数据添加新列
    *   合并存储在单独数据框中的相关信息

该示例展示了如何组合两个数据框：

*   `df_left`：包含 `ID` 和 `Name` 列
*   `df_right`：包含 `Age` 列
*   结果是一个包含所有三列（`ID`、`Name` 和 `Age`）的单一数据框

虽然 `pd.concat()` 很灵活，但如果你需要基于特定键列组合数据框，可以考虑使用 `pd.merge()` 或 `DataFrame.join()`。

```python
df_left = pd.DataFrame({'ID': [1, 2, 3],
                        'Name': ['Alice', 'Bob', 'Charlie']}
                       )

df_right = pd.DataFrame({'Age': [25, 30, 35]})

###### 确保两个数据框具有相同的行数
df_horizontal = pd.concat([df_left, df_right], axis=1)
print(df_horizontal)
```

###### 输出：

```
ID     Name  Age
0   1    Alice   25
1   2      Bob   30
2   3  Charlie   35
```

### 合并

合并操作基于一个公共键组合数据框（类似于 SQL 连接）。

```python
df_customers = pd.DataFrame({
    'CustomerID': [1, 2, 3],
    'Name': ['Alice', 'Bob', 'Charlie']
})

df_orders = pd.DataFrame({
    'OrderID': [101, 102, 103],
    'CustomerID': [1, 2, 4],
    'Amount': [250, 450, 300]
})

##### 内连接（仅匹配的 CustomerID）
df_merged = pd.merge(df_customers,
                    df_orders,
                    on='CustomerID',
                    how='inner')
print(df_merged)
```

###### 输出：

```
CustomerID     Name  OrderID  Amount
0           1    Alice      101     250
1           2      Bob      102     450
```

##### 合并类型：

*   `'inner'`：仅匹配的键。
*   `'left'`：左数据框的所有键。
*   `'right'`：右数据框的所有键。
*   `'outer'`：两个数据框的所有键。

### 连接

连接是一种基于索引进行合并的便捷方法。

```python
df_a = pd.DataFrame({'A': ['A0', 'A1', 'A2']}, index=['K0', 'K1', 'K2'])
df_b = pd.DataFrame({'B': ['B0', 'B1', 'B2']}, index=['K0', 'K2', 'K3'])

##### 左连接
df_joined = df_a.join(df_b, how='left')
print(df_joined)
```

###### 输出：

```
A    B
K0  A0   B0
K1  A1  NaN
K2  A2   B1
```

### 高级功能

Pandas 不仅仅是基础的数据操作；它还提供了用于复杂数据分析的高级功能。

### 数据透视表

数据透视表允许以多维格式汇总数据。

```python
pivot = pd.pivot_table(df_sales,
                       values='Sales',
                       index='Product',
                       columns='Region',
                       aggfunc='sum',
                       fill_value=0)
print(pivot)
```

###### 输出：

```
Region      East  West
Product
Laptop      1000  1500
Smartphone  1200     0
Tablet       700   800
```

##### 参数：

*   `'values'`：要聚合的列。
*   `'index'`：行。
*   `'columns'`：列。
*   `'aggfunc'`：聚合函数（例如 `sum`、`mean`）。
*   `'fill_value'`：用于替换缺失数据的值。

### 时间序列分析

Pandas 为时间序列数据提供了强大的支持，能够高效地操作和分析时间数据。

#### 日期时间索引

将一列转换为日期时间并将其设置为索引，以便进行基于时间的操作。

```python
df_time = pd.DataFrame({
    'Date': ['2023-01-01', '2023-01-02', '2023-01-03'],
    'Value': [100, 150, 200]
})

df_time['Date'] = pd.to_datetime(df_time['Date'])
df_time.set_index('Date', inplace=True)
print(df_time)
```

###### 输出：

```
Value
Date
2023-01-01    100
2023-01-02    150
2023-01-03    200
```

#### 重采样

按新的时间频率聚合数据。

```python
##### 从日频到月频
df_time_monthly = df_time.resample('M').sum()
print(df_time_monthly)
```

###### 输出：

```
Value
Date
2023-01-31    450
```

##### 常见频率：

*   `'D'`：每日
*   `'W'`：每周
*   `'M'`：月末
*   `'Q'`：季末
*   `'Y'`：年末

#### 滚动和扩展窗口

使用滚动或扩展窗口计算移动统计量。

```python
##### 窗口为 2 天的滚动平均值
df_time['Rolling_Mean'] = df_time['Value'].rolling(window=2).mean()
print(df_time)
```

###### 输出：

```
Value  Rolling_Mean
Date
2023-01-01    100           NaN
2023-01-02    150         125.0
2023-01-03    200         175.0
```

```python
##### 扩展求和
df_time['Expanding_Sum'] = df_time['Value'].expanding().sum()
print(df_time)
```

###### 输出：

```
Value  Rolling_Mean  Expanding_Sum
Date
2023-01-01    100           NaN           100.0
2023-01-02    150         125.0           250.0
2023-01-03    200         175.0           450.0
```

### 分类数据

分类数据对于具有固定可能值数量的列非常有用，可以提高性能并支持特定操作。

```python
df['Region'] = df['Region'].astype('category')
print(df['Region'].cat.categories)
```

###### 输出：

```
Index(['East', 'West'], dtype='object')
```

##### 操作：

对类别进行排序：

```python
df['Size'] = pd.Categorical(df['Size'],
                            categories=['Small', 'Medium', 'Large'],
                            ordered=True)
```

添加类别：

```python
df['Region'] = df['Region'].cat.add_categories(['Central'])
```

## 数据可视化

虽然 Pandas 不是专门的可视化库，但它与 Matplotlib 和 Seaborn 无缝集成，可以创建富有洞察力的图表。



### 基础绘图

```python
import matplotlib.pyplot as plt

##### Line plot
df_time['Value'].plot(kind='line', title='Value Over Time')
plt.xlabel('Date')
plt.ylabel('Value')
plt.show()
```

输出：

![](img/image_rsrc9J0.jpg)

##### 图表类型：

*   `'line'`：折线图
*   `'bar'`：柱状图
*   `'barh'`：水平柱状图
*   `'hist'`：直方图
*   `'box'`：箱线图
*   `'kde'`：核密度估计图
*   `'area'`：面积图
*   `'scatter'`：散点图
*   `'hexbin'`：六边形分箱图

### 自定义图表

通过标题、标签、图例和样式来增强图表。

```python
##### Bar chart with customization
df_sales.groupby('Product')['Sales'].sum().plot(kind='bar',
                                                color='skyblue',
                                                edgecolor='black')
plt.title('Total Sales by Product')
plt.xlabel('Product')
plt.ylabel('Total Sales')
plt.xticks(rotation=45)
plt.legend(['Sales'])
plt.tight_layout()
plt.show()
```

### 高级可视化

对于更复杂的可视化，可以考虑将 Pandas 与 Seaborn 或 Plotly 等库结合使用。

```python
import seaborn as sns

##### Heatmap of pivot table
pivot = pd.pivot_table(df_sales,
                       values='Sales',
                       index='Product',
                       columns='Region',
                       aggfunc='sum',
                       fill_value=0)
sns.heatmap(pivot, annot=True, fmt="d", cmap="YlGnBu")
plt.title('Sales Heatmap by Product and Region')
plt.show()
```

## 性能优化

高效处理大型数据集至关重要。以下是一些优化 Pandas 性能的策略：

### 向量化

利用 Pandas 的向量化操作，而不是逐行迭代。

```python
##### Inefficient: Using apply
df['Cost_EUR'] = df['Cost'].apply(lambda x: x * 0.85)

##### Efficient: Direct multiplication
df['Cost_EUR'] = df['Cost'] * 0.85
```

### 内存管理

通过选择合适的数据类型来优化内存使用。

```python
##### Before optimization
print(df.dtypes)

##### Optimize numerical columns
df['Price'] = df['Price'].astype('float32')
df['Stock'] = df['Stock'].astype('int16')
```

### 使用分类数据

对于值集合有限的列，使用 `'category'` 数据类型可以节省内存。

```python
df['Product'] = df['Product'].astype('category')
```

## Pandas 的用例

Pandas 功能多样，广泛应用于各个领域：

*   数据清洗与准备：处理缺失值、删除重复项，并将数据转换为适合分析的格式。
*   探索性数据分析（EDA）：通过摘要统计和可视化来理解数据分布、关系和模式。
*   金融分析：管理和分析时间序列金融数据，计算回报率并评估风险。
*   机器学习预处理：通过编码分类变量、数据标准化和特征工程来准备数据集。
*   网页抓取与数据集成：整合来自多个来源的数据，包括 Web API 和数据库。
*   报告与仪表板：为商业智能创建汇总报告和仪表板。

### 章节总结

在本章中，我们探讨了 Pandas，一个用于数据操作和分析的强大 Python 库。涵盖的关键点包括：

*   核心数据结构：用于高效数据处理的 `Series`（一维）和 `DataFrame`（二维）对象
*   数据导入/导出：以各种格式（CSV、Excel、JSON 等）读写数据
*   数据清洗：处理缺失值、删除重复项和数据类型转换
*   数据操作：过滤、排序、分组和聚合数据
*   合并与连接：使用各种方法组合多个数据集
*   高级功能：数据透视表、时间序列分析和分类数据操作
*   性能优化：高效数据处理的最佳实践

理解这些概念有助于进行有效的数据分析，并为后续的统计分析或机器学习应用做好准备。

## 数据清洗

### 引言

在数据科学和分析不断发展的领域中，数据是洞察、预测和决策的基石。然而，原始数据往往充斥着不一致性、错误和缺陷，这些都可能损害任何分析工作的完整性。数据清洗，也称为数据净化或数据清理，是识别和纠正这些问题的细致过程，以确保数据集准确、一致并准备好进行分析。

Python 凭借其丰富的库和工具生态系统，已成为数据清洗任务的首选语言。本章深入探讨数据清洗的重要性，探索常见的数据质量问题，概述有效的清洗技术，并提供实践性的 Python 示例，以帮助你掌握将杂乱数据转化为整洁、可分析状态所需的技能。

### 为什么我们需要清洗数据

数据是新的石油，但正如原油需要提炼才能有用一样，原始数据通常也需要清洗才能释放其真正的潜力。以下是数据清洗不可或缺的原因：

1.  洞察的准确性：干净的数据确保从分析中得出的洞察可靠且有效。
2.  改进决策：基于准确数据的决策更有可能带来预期的结果。
3.  提高建模效率：在干净数据上训练的机器学习模型表现更好，且不易出错。
4.  节省成本：及早识别和纠正数据问题从长远来看可以节省时间和资源。
5.  法规遵从：许多行业要求数据准确以符合法规和标准。

忽视数据清洗可能导致误导性分析、有缺陷的模型，并最终导致糟糕的业务决策。

### 常见的数据质量问题

了解数据集中遇到的典型问题是有效数据清洗的第一步。常见的数据质量问题包括：

1.  缺失值：信息缺失的数据条目。
2.  重复项：可能扭曲分析的重复记录。
3.  不一致的数据：数据录入的差异，例如不同的格式或拼写。
4.  异常值：显著偏离其余数据的极端值。
5.  不正确的数据类型：错误分类的数据类型导致处理错误。
6.  噪声：数据中的随机错误或无关信息。
7.  数据录入错误：手动输入的拼写错误或不正确的值。
8.  无关数据：对分析没有贡献的列或行。
9.  不一致的单位：相同类型数据的不同度量单位。
10. 结构错误：数据结构中的问题，例如错位的标题或合并的单元格。

解决这些问题对于维护数据集的完整性和实用性至关重要。

### 数据清洗技术

数据清洗包含多种针对特定数据质量问题量身定制的技术。以下是一些最有效的方法：

#### 处理缺失值

缺失数据可能由多种原因引起，例如数据收集或传输中的错误。处理缺失值的策略包括：

*   删除：移除具有缺失值的记录或特征。
*   插补：用统计量（均值、中位数、众数）替换缺失值，或使用高级方法如 K-近邻（KNN）或回归模型。
*   标记：添加二进制指示符以表示缺失值的存在。

#### 删除重复项

重复记录会通过过度代表某些观察结果来扭曲分析。删除重复项可确保每条记录都是唯一的。

#### 纠正不一致的数据

不一致的数据源于数据录入的差异，例如不同的拼写、格式或大小写敏感性。标准化数据格式和纠正拼写错误可以解决这些不一致。

#### 处理异常值



异常值是与数据集中其他数据点显著偏离的数据点。它们可能是真实的异常或错误。处理异常值的技术包括：

*   移除：消除极端值。
*   转换：应用数学转换以减少异常值的影响。
*   截断：设置阈值以限制数据值。

#### 数据类型转换

确保每个特征具有正确的数据类型（例如，整数、浮点数、日期）对于准确的处理和分析至关重要。

#### 噪声降低

噪声是指数据中的随机错误或无关信息。滤波技术和平滑方法可以帮助降低噪声。

### 用于数据清洗的 Python 工具

Python 拥有一个强大的库生态系统，可简化数据清洗任务：

*   `Pandas`：提供用于数据操作和分析的数据结构和函数。
*   `NumPy`：提供对大型多维数组和矩阵的支持。
*   `OpenRefine`：虽然不是 Python 库，但它是一个强大的数据清洗工具，可以与 Python 工作流集成。
*   `Missingno`：可视化缺失数据以识别模式。
*   `PyJanitor`：通过额外的数据清洗功能扩展 `Pandas`。
*   `DataCleaner`：一个专注于简化数据清洗任务的库。

这些工具与 Python 的灵活性相结合，使数据科学家能够高效地清洗和准备数据以进行分析。

### Python 中的数据清洗：实际示例

为了巩固讨论的概念，让我们使用 Python 的 `Pandas` 库探索实际的数据清洗场景。我们将涵盖处理缺失值、删除重复项、纠正不一致的数据、处理异常值和数据类型转换。

#### 示例 1：处理缺失值

包含缺失值的原始 DataFrame：

```python
import pandas as pd
import numpy as np

##### Sample DataFrame with missing values
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David', 'Eve'],
    'Age': [25, np.nan, 30, 22, 28],
    'Salary': [50000, 60000, np.nan, 45000, 52000]
}
df = pd.DataFrame(data)
print("Original DataFrame:")
print(df)
```

输出：

```
Original DataFrame:
      Name   Age   Salary
0    Alice  25.0  50000.0
1      Bob   NaN  60000.0
2  Charlie  30.0      NaN
3    David  22.0  45000.0
4      Eve  28.0  52000.0
```

该代码演示了使用 `pandas` 处理缺失值的常见数据清洗技术：

#### 检查缺失值

```python
df.isnull().sum()
```

*   首先检查每列中的缺失（空）值。
*   返回每列的空值计数。
*   显示 'Age' 和 'Salary' 列各有 1 个缺失值。

###### 删除缺失值

```python
df_dropped = df.dropna()
```

*   使用 `pandas` 的 `dropna()` 方法删除任何包含缺失值的行。
*   创建一个新的 DataFrame `df_dropped`，而不修改原始数据。
*   默认情况下，`dropna()` 会删除任何列具有缺失值 (`NaN`) 的行。

#### 结果

*   原始数据有 5 行（索引 0-4）。
*   删除后，只剩下 3 行（索引 0、3 和 4）。
*   包含任何缺失值的行被完全删除。

注意：虽然这是处理缺失数据的简单方法，但它可能并不总是最佳解决方案，因为它可能导致大量数据丢失。替代方法包括：

*   用均值/中位数填充缺失值。
*   使用前向/后向填充。
*   应用更复杂的插补技术。

删除任何缺失值的行：

```python
##### Identifying missing values
print("\nMissing Values:")
print(df.isnull().sum())

##### Dropping rows with any missing values
df_dropped = df.dropna()
print("\nDataFrame after Dropping Missing Values:")
print(df_dropped)
```

输出：

```
Missing Values:
Name      0
Age       1
Salary    1
dtype: int64

DataFrame after Dropping Missing Values:
      Name   Age   Salary
0    Alice  25.0  50000.0
3    David  22.0  45000.0
4      Eve  28.0  52000.0
```

使用均值输入缺失值：

均值插补是处理缺失数值的基本策略，通过用该列中非缺失条目的平均值替换它们。

###### 实施步骤

1.  创建原始数据框的副本：

    ```python
    df_imputed = df.copy()
    ```

2.  计算均值并替换缺失值：

    ```python
    df_imputed['Age'].fillna(df_imputed['Age'].mean(), inplace=True)
    df_imputed['Salary'].fillna(df_imputed['Salary'].mean(), inplace=True)
    ```

##### 示例

考虑一个 `Age` 列：

```
Age
25
30
NaN
40
NaN
```

计算均值 (31.67) 并插补后：

```
Age  25  30  31.67  40  31.67
```

###### 优点和缺点

*   优点：
    *   实现简单。
    *   保留均值。
    *   适用于正态分布。
*   缺点：
    *   减少方差。
    *   对于偏斜数据不理想。
    *   忽略变量关系。

###### 替代方法

考虑这些替代方案：

*   对于偏斜数据使用中位数插补。
*   对于分类数据使用众数插补。
*   对于相似记录使用 KNN 插补。
*   对于复杂情况使用多重插补。

```python
##### Imputing missing values with mean
df_imputed = df.copy()
df_imputed['Age'].fillna(df_imputed['Age'].mean(), inplace=True)
df_imputed['Salary'].fillna(df_imputed['Salary'].mean(), inplace=True)
print("\nDataFrame after Imputing Missing Values:")
print(df_imputed)
```

输出：

```
DataFrame after Imputing Missing Values:
      Name        Age        Salary
0    Alice  25.000000  50000.000000
1      Bob  25.000000  60000.000000
2  Charlie  30.000000  51750.000000
3    David  22.000000  45000.000000
4      Eve  28.000000  52000.000000
```

###### 解释：

*   识别缺失值：`isnull().sum()` 函数显示每列中缺失条目的数量。
*   删除缺失值：`dropna()` 删除任何至少有一个缺失值的行。
*   插补缺失值：`fillna()` 用相应列的均值替换缺失条目。

#### 示例 2：删除重复项

```python
##### Sample DataFrame with duplicates
data = {
    'ID': [1, 2, 2, 3, 4, 4, 4],
    'Name': ['Alice', 'Bob', 'Bob', 'Charlie', 'David', 'David', 'David'],
    'Age': [25, 30, 30, 22, 28, 28, 28]
}
df_dup = pd.DataFrame(data)
print("Original DataFrame with Duplicates:")
print(df_dup)

##### Removing duplicate rows based on 'ID'
df_unique = df_dup.drop_duplicates(subset='ID', keep='first')
print("\nDataFrame after Removing Duplicates:")
print(df_unique)
```

输出：

```
Original DataFrame with Duplicates:
   ID     Name  Age
0   1    Alice   25
1   2      Bob   30
2   2      Bob   30
3   3  Charlie   22
4   4    David   28
5   4    David   28
6   4    David   28

DataFrame after Removing Duplicates:
   ID     Name  Age
0   1    Alice   25
1   2      Bob   30
3   3  Charlie   22
4   4    David   28
```

###### 解释：

*   识别重复项：`drop_duplicates()` 函数删除重复行。通过指定 `subset='ID'`，根据 'ID' 列识别重复项。
*   保留第一次出现：`keep='first'` 保留第一次出现并删除后续的重复项。

#### 示例 3：纠正不一致的数据

```python
##### Sample DataFrame with inconsistent data
data = {
    'Product': ['Widget', 'widget', 'Gadget', 'gadget', 'Gizmo', 'gizmo'],
    'Price': [20.5, 20.5, 35.0, 35.0, 15.0, 15.0]
}
df_inconsistent = pd.DataFrame(data)
print("Original DataFrame with Inconsistent Data:")
print(df_inconsistent)

##### Standardizing 'Product' names to title case
df_inconsistent['Product'] = df_inconsistent['Product'].str.title()
print("\nDataFrame after Standardizing Product Names:")
print(df_inconsistent)
```

输出：

```
Original DataFrame with Inconsistent Data:
    Product  Price
0   Widget   20.5
1   widget   20.5
2   Gadget   35.0
3   gadget   35.0
4    Gizmo   15.0
5    gizmo   15.0
```



标准化产品名称后的数据框：

| 产品 | 价格 |
| :--- | :--- |
| 0 Widget | 20.5 |
| 1 Widget | 20.5 |
| 2 Gadget | 35.0 |
| 3 Gadget | 35.0 |
| 4 Gizmo | 15.0 |
| 5 Gizmo | 15.0 |

###### 解释：

*   **识别不一致性：** `Product` 列包含大小写不一致的情况。
*   **标准化数据：** 使用 `str.title()`，所有产品名称都转换为首字母大写格式，确保一致性。

#### 示例 4：处理异常值

包含异常值的原始数据框：

```python
import matplotlib.pyplot as plt

##### Sample DataFrame with outliers
data = {
    'Score': [50, 55, 60, 65, 70, 75, 80, 85, 90, 95, 1000]
}
df_outliers = pd.DataFrame(data)
print("Original DataFrame:")
print(df_outliers)
```

输出：

原始数据框：

| | Score |
| :--- | :--- |
| 0 | 50 |
| 1 | 55 |
| 2 | 60 |
| 3 | 65 |
| 4 | 70 |
| 5 | 75 |
| 6 | 80 |
| 7 | 85 |
| 8 | 90 |
| 9 | 95 |
| 10 | 1000 |

处理异常值前的箱线图：

```python
##### Visualizing data
plt.figure(figsize=(10,6))
plt.boxplot(df_outliers['Score'])
plt.title('Boxplot Before Handling Outliers')
plt.show()
```

输出：

![](img/image_rsrc9J1.jpg)

移除异常值后的箱线图

移除异常值后的数据框：

```python
##### Removing outliers using Z-Score
from scipy import stats
df_outliers['Z-Score'] = stats.zscore(df_outliers['Score'])
df_clean = df_outliers[np.abs(df_outliers['Z-Score']) < 3]
print("\nDataFrame Before Removing Outliers:")
print(df_clean)
```

输出：

移除异常值后的数据框：

| | Score | Z-Score |
| :--- | :--- | :--- |
| 0 | 50 | -1.119942 |
| 1 | 55 | -0.939983 |
| 2 | 60 | -0.760024 |
| 3 | 65 | -0.580065 |
| 4 | 70 | -0.400106 |
| 5 | 75 | -0.220147 |
| 6 | 80 | 0.000812 |
| 7 | 85 | 0.180771 |
| 8 | 90 | 0.360730 |
| 9 | 95 | 0.540689 |

处理异常值后的箱线图：

```python
##### Visualizing data after removing outliers
plt.figure(figsize=(10,6))
plt.boxplot(df_clean['Score'])
plt.title('Boxplot After Handling Outliers')
plt.show()
```

![](img/image_rsrc9J2.jpg)

移除异常值后的箱线图

###### 解释：

*   **识别异常值：** 箱线图显示一个极端值（1000）为异常值。
*   **移除异常值：** 使用 Z-Score，任何 Z-Score 绝对值大于 3 的数据点都被视为异常值并被移除。
*   **结果：** 清理后的数据集不再包含极端值，这在第二个箱线图中得到了确认。

#### 示例 5：数据类型转换

```python
##### Sample DataFrame with incorrect data types
data = {
    'Date': ['2021-01-01', '2021-02-15', '2021-03-20', '2021-04-25'],
    'Temperature': ['23.5', '25.1', '22.8', '24.3'],
    'Humidity': ['45\%', '50\%', '55\%', '60\%']
}
df_types = pd.DataFrame(data)
print("Original DataFrame with Incorrect Data Types:")
print(df_types)
print("\nData Types Before Conversion:")
print(df_types.dtypes)

##### Converting 'Date' to datetime,
##### 'Temperature' to float, and 'Humidity' to int
df_types['Date'] = pd.to_datetime(df_types['Date'])
df_types['Temperature'] = df_types['Temperature'].astype(float)
df_types['Humidity'] = df_types['Humidity'].str.rstrip('\%').astype(int)
print("\nDataFrame after Type Conversion:")
print(df_types)
print("\nData Types After Conversion:")
print(df_types.dtypes)
```

输出：

包含错误数据类型的原始数据框：

| | Date | Temperature | Humidity |
| :--- | :--- | :--- | :--- |
| 0 | 2021-01-01 | 23.5 | 45\% |
| 1 | 2021-02-15 | 25.1 | 50\% |
| 2 | 2021-03-20 | 22.8 | 55\% |
| 3 | 2021-04-25 | 24.3 | 60\% |

转换前的数据类型：

```
Date           object
Temperature    object
Humidity       object
dtype: object
```

类型转换后的数据框：

| | Date | Temperature | Humidity |
| :--- | :--- | :--- | :--- |
| 0 | 2021-01-01 | 23.5 | 45 |
| 1 | 2021-02-15 | 25.1 | 50 |
| 2 | 2021-03-20 | 22.8 | 55 |
| 3 | 2021-04-25 | 24.3 | 60 |

转换后的数据类型：

```
Date            datetime64[ns]
Temperature           float64
Humidity                 int64
dtype: object
```

###### 解释：

*   **识别错误的数据类型：** `Date` 列的类型是 `object`（字符串），`Temperature` 是字符串，`Humidity` 包含百分比符号。
*   **转换数据类型：**
    *   `pd.to_datetime()` 将 `Date` 转换为日期时间对象。
    *   `astype(float)` 将 `Temperature` 转换为浮点数。
    *   去除 `%` 符号并转换为 `int` 将 `Humidity` 转换为整数百分比。

### 数据清洗的最佳实践

有效的数据清洗既是一门艺术，也是一门科学。遵循最佳实践可以简化流程并提高数据集的质量：

1.  **理解你的数据：** 进行彻底的探索性数据分析（EDA），以掌握数据集的结构、分布和潜在问题。
2.  **定义明确的目标：** 为你的特定用例确定什么构成“干净”的数据，以指导你采用的清洗技术。
3.  **备份原始数据：** 始终保留原始数据集，以防止信息不可逆转地丢失。
4.  **自动化清洗流程：** 开发脚本或使用数据管道，以确保一致性和可重复性，尤其是在处理大型或频繁更新的数据集时。
5.  **记录你的步骤：** 保持清晰的清洗步骤文档，以确保透明度和未来参考。
6.  **审慎处理缺失值：** 避免不加区分地删除；在决定是插补还是删除之前，考虑缺失数据的性质和程度。
7.  **清洗后验证：** 清洗后，重新评估数据，确保清洗步骤没有引入新的问题。
8.  **利用领域知识：** 利用领域专家的见解，就数据修正和处理异常情况做出明智的决策。
9.  **使用可视化：** 直方图、箱线图和散点图等可视化工具可以有效地帮助识别数据质量问题。
10. **迭代和改进：** 数据清洗通常是一个迭代过程。根据新的发现和反馈不断改进你的方法。

遵循这些最佳实践，你可以确保数据清洗工作产生高质量、可靠的数据集，为分析和建模奠定坚实的基础。

### 章节总结

本章探讨了使用 Python 进行数据科学和分析中数据清洗的关键过程。涵盖的要点包括：

*   数据清洗对于确保准确分析和可靠洞察的重要性。
*   常见的数据质量问题，如缺失值、重复项、不一致性和异常值。
*   使用 Python 强大的库（特别是 Pandas）进行各种数据清洗技术。
*   展示以下内容的实际示例：
    *   通过删除和插补处理缺失值。
    *   移除重复记录。
    *   标准化不一致的数据。
    *   检测和处理异常值。
    *   转换数据类型以进行正确分析。
*   实施有效数据清洗工作流的最佳实践。

理解这些概念和技术对于任何处理真实世界数据集的数据科学家或分析师都至关重要。这里涵盖的技能为将原始、混乱的数据转换为干净、可供分析的数据集奠定了基础。

## 使用 Matplotlib 进行数据可视化

### Matplotlib 简介

Matplotlib 是一个功能强大、用途广泛且广受欢迎的 Python 库，用于创建静态、动画和交互式可视化。它在数据科学和机器学习工作流中尤其受欢迎，因为它能够生成出版物质量的图表和图形。

#### 为什么选择 Matplotlib？

Matplotlib 作为一个可视化库脱颖而出，原因在于：

1.  **广泛的绘图选项：** 包括折线图、条形图、散点图、直方图、饼图等。



2.  可定制性：图表的每个元素（标题、标签、坐标轴、标记、颜色）均可自定义。

3.  集成性：与 NumPy、Pandas 和 SciPy 等库无缝协作。

4.  导出选项：支持将图表导出为 PNG、PDF 和 SVG 等多种格式。

#### 安装 Matplotlib

要安装 Matplotlib，请使用：

```
pip install matplotlib
```

### 基本工作流程

使用 Matplotlib 创建图表的典型工作流程包括：

1.  导入库。

2.  创建数据。

3.  绘制数据。

4.  自定义可视化。

5.  显示或保存图表。

示例：

```python
import matplotlib.pyplot as plt

##### Create data
x = [1, 2, 3, 4, 5]
y = [10, 20, 25, 30, 35]

##### Create the plot
plt.plot(x, y)

##### Add labels and title
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Basic Line Plot')

##### Show the plot
plt.show()
```

![](img/image_rsrc9J3.jpg)

### Matplotlib 的核心组件

#### pyplot 模块

最常用的模块，提供类似于 MATLAB 的接口。`plot()`、`bar()` 和 `scatter()` 等函数用于创建可视化。

#### Figure 和 Axes

*   **Figure**：图表的整个画布或容器。

*   **Axes**：图表内的实际绘图区域。

示例：

```python
fig, ax = plt.subplots()  # Create a figure and a set of axes
ax.plot(x, y)
plt.show()
```

### 图表类型

#### 折线图

最适合可视化连续变量上的趋势。

```python
plt.plot(x, y, label='Trend', color='blue', linestyle='--')
plt.legend()
plt.show()
```

#### 柱状图

最适合比较分类数据。

```python
categories = ['A', 'B', 'C', 'D']
values = [5, 7, 3, 8]
plt.bar(categories, values, color='green')
plt.title('Bar Plot')
plt.show()
```

![](img/image_rsrc9J4.jpg)

#### 散点图

用于可视化两个变量之间的关系。

```python
x = [5, 7, 8, 7, 2, 17, 2, 9, 4, 11]
y = [99, 86, 87, 88, 100, 86, 103, 87, 94, 78]
plt.scatter(x, y, color='red')
plt.title('Scatter Plot')
plt.show()
```

![](img/image_rsrc9J5.jpg)

#### 直方图

可视化数据集的分布。

```python
data = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]
plt.hist(data, bins=4, color='purple')
plt.title('Histogram')
plt.show()
```

![](img/image_rsrc9J6.jpg)

#### 饼图

表示数据集中的比例。

```python
labels = ['Apples', 'Bananas', 'Cherries', 'Dates']
sizes = [15, 30, 45, 10]
plt.pie(sizes, labels=labels, autopct='%1.1f%%', startangle=90)
plt.title('Pie Chart')
plt.show()
```

![](img/image_rsrc9J7.jpg)

### 高级功能

#### 1. 自定义图表

**标题、标签和图例：**

```python
plt.plot(x, y, label='Line')
plt.title('Customized Plot')
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.legend()
plt.show()
```

**网格线：**

```python
plt.plot(x, y)
plt.grid(True)
plt.show()
```

输出：

![](img/image_rsrc9J8.jpg)

带网格线的图表

#### 2. 在一个图形中绘制多个图表

**子图：**

Matplotlib 中的子图功能允许在单个图形中显示多个图表，以网格状布局排列。这种方法有助于并排比较数据，并将相关的可视化组织在一起。每个子图可以共享坐标轴，也可以拥有自己的坐标轴，在分析同一数据集的不同视角时提供了灵活性。

```python
fig, axs = plt.subplots(2, 1)  # 2 rows, 1 column
axs[0].plot(x, y)
axs[1].bar(categories, values)
plt.show()
```

#### 3. 添加注释

突出显示特定点或区域：

```python
plt.plot(x, y)
plt.annotate('Highest Point', xy=(5, 35), xytext=(3, 30),
            arrowprops=dict(facecolor='black', shrink=0.05))
plt.show()
```

#### 4. 样式

使用预定义样式：

```python
plt.style.use('ggplot')  # Apply ggplot style
plt.plot(x, y)
plt.show()
```

### 与 Pandas 集成

Pandas 与 Matplotlib 无缝集成，可快速绘制存储在 DataFrame 中的数据。

示例：

```python
import pandas as pd

data = {
    'Year': [2015, 2016, 2017, 2018, 2019],
    'Sales': [200, 250, 300, 350, 400]
}
df = pd.DataFrame(data)

##### Plotting directly from a DataFrame
df.plot(x='Year', y='Sales', kind='line', title='Sales Over Years')
plt.show()
```

### 保存图形

您可以使用 `plt.savefig()` 函数将图形保存为 PNG、PDF 和 SVG 等各种格式的文件。指定所需的文件名和格式，并可选择提供路径以确定图形的保存位置。

```python
plt.plot(x, y)
plt.savefig('line_plot.png', dpi=300, format='png')
```

### 常见用例

1.  **数据探索：**
    快速可视化关系和分布。

2.  **报告生成：**
    为演示文稿或出版物创建专业质量的图表。

3.  **交互式仪表板：**
    将 Matplotlib 与 Dash 或 Streamlit 等库结合，创建交互式可视化。

### Matplotlib 最佳实践

1.  **使用子图绘制多个图表：**
    使比较更容易，避免杂乱。

2.  **利用样式：**
    使用内置样式（如 `ggplot` 或 `seaborn`）以保持一致的美学效果。

3.  **添加注释以提高清晰度：**
    添加注释以突出关键点。

4.  **标记坐标轴并添加图例：**
    始终标记坐标轴并包含图例，以便更好地理解。

### 章节总结

1.  Matplotlib 是一个功能强大的 Python 库，用于创建各种类型的可视化。
2.  核心组件包括 `pyplot` 模块、`Figure` 和 `Axes` 对象。
3.  常见的图表类型包括折线图、柱状图、散点图、直方图和饼图。
4.  高级功能允许自定义图表、多个子图、注释和样式设置。
5.  Matplotlib 与 Pandas 集成良好，可用于 DataFrame 可视化。
6.  最佳实践包括正确标记、有效使用子图以及添加清晰的注释。
7.  可以使用 `plt.savefig()` 将图形保存为多种格式。

## 使用 Seaborn 进行高级可视化

Seaborn 是一个强大的 Python 数据可视化库，构建在 Matplotlib 之上。它提供了一个高级接口，用于创建美观且信息丰富的统计图形，使其成为数据可视化的首选。除了基本图表外，Seaborn 还提供了用于深入数据分析和富有洞察力的可视化高级功能。

### 为什么使用 Seaborn？

*   **统计集成：** 内置支持可视化统计关系、分布和回归。
*   **可定制性：** 轻松创建美观且可定制的图表。
*   **内置主题：** 预定义主题（`darkgrid`、`whitegrid` 等）用于增强可视化样式。
*   **与 Pandas 集成：** 与 Pandas DataFrame 无缝协作。

### Seaborn 入门

### 安装

```
pip install seaborn
```

#### 导入 Seaborn

```python
import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
```

#### 示例数据集

Seaborn 包含内置数据集，非常适合练习。

```python
##### Load built-in dataset
data = sns.load_dataset("penguins")
print(data.head())
```

**企鹅物种**

| species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | sex |
| --- | --- | --- | --- | --- | --- | --- |
| Adelie | Torgersen | 39.1 | 18.7 | 181 | 3750 | Male |
| Adelie | Torgersen | 39.5 | 17.4 | 186 | 3800 | Female |

### 设置样式

Seaborn 允许您为分析中的所有图表设置视觉主题。

```python
##### Set theme
sns.set_theme(style="darkgrid")
##### Available themes: darkgrid, whitegrid, dark, white, ticks
```

### 高级可视化技术

#### 3.1 成对图

成对图可视化数据集中的成对关系。它们创建一个散点图矩阵，显示多个变量之间的关系，并在对角线上显示密度图或直方图。这对于以下情况特别有用：

*   识别变量之间的相关性
*   发现数据中潜在的聚类
*   检测多个维度的异常值
*   理解单个变量的分布

```python
sns.pairplot(data, hue="species", diag_kind="kde")
plt.show()
```

输出：

![](img/image_rsrc9J9.jpg)



##### 散点图矩阵可视化

自定义选项：

*   `hue`：按分类变量对数据进行分组。
*   `diag_kind`：对角线上的图表类型（`kde` 表示核密度估计，`hist` 表示直方图）。

#### 3.2 分面网格

分面网格用于根据一个或多个分类变量的水平创建子图。当你想要以下操作时，这尤其有用：

*   比较不同子组之间的关系
*   为每个类别创建独立的图表
*   可视化不同条件下模式的变化
*   分析多个分类变量之间的交互作用

```python
g = sns.FacetGrid(data, col="species", hue="sex", height=4, aspect=1)
g.map(sns.scatterplot, "bill_length_mm", "bill_depth_mm").add_legend()
plt.show()
```

输出：

![](img/image_rsrc9JA.jpg)

分面网格可视化

自定义选项：

*   `col`：为每个类别创建列。
*   `row`：为每个类别创建行。
*   `hue`：按类别为数据点着色。

#### 3.3 热力图

热力图对于可视化矩阵式数据（如相关性）非常有用。它们使用颜色强度来表示数值，使模式和关系一目了然：

*   较深的颜色通常表示较强的相关性
*   完美相关性（1.0）出现在对角线上
*   红色通常表示正相关，蓝色表示负相关
*   对称性显示了双向关系

```python
##### 再次加载企鹅数据集
data = sns.load_dataset("penguins")
##### 仅选择数值列
numeric_data = data.select_dtypes(include=['float64', 'int64'])
##### 计算相关矩阵
corr = numeric_data.corr()
##### 绘制热力图
sns.heatmap(corr, annot=True, cmap="coolwarm", fmt=".2f")
plt.title("相关性热力图（仅数值列）")
plt.show()
```

输出：

![](img/image_rsrc9JB.jpg)

相关性热力图可视化

自定义选项：

*   `annot`：在每个单元格中标注数值。
*   `cmap`：指定颜色映射（例如 `coolwarm`、`viridis`）。

#### 3.4 小提琴图

小提琴图显示数据在不同类别中的分布。它结合了箱线图和核密度估计，其中：

*   宽度代表数据点的密度
*   中心线显示中位数
*   内部方框显示四分位距
*   形状揭示分布是偏态还是多峰

```python
sns.violinplot(x="species", y="body_mass_g", hue="sex", data=data, split=True)
plt.title("按物种和性别划分的体重分布")
plt.show()
```

输出：

![](img/image_rsrc9JC.jpg)

小提琴图可视化

自定义选项：

*   `split`：按色调拆分小提琴图。
*   `hue`：添加分类变量进行比较。

#### 3.5 箱形图（增强版）

箱形图，也称为字母值图，非常适合可视化具有许多异常值的大型数据集。它们通过以下方式提供比传统箱线图更详细的信息：

*   通过不同大小的方框显示多个分位数水平
*   显示更精确的分布信息
*   更有效地处理大型数据集
*   揭示数据分布中的细微差异

```python
sns.boxenplot(x="species", y="body_mass_g", data=data)
plt.title("按物种划分的体重箱形图")
plt.show()
```

输出：

![](img/image_rsrc9JD.jpg)

箱形图可视化

#### 3.6 回归图

回归图可视化两个变量之间的关系，并带有回归线。这些图表对于以下情况特别有用：

*   识别变量之间的线性关系
*   可视化相关性的强度
*   发现潜在的异常值
*   理解变量如何共同变化

```python
sns.lmplot(x="bill_length_mm", y="bill_depth_mm", hue="species", data=data)
plt.title("回归图")
plt.show()
```

输出：

![](img/image_rsrc9JE.jpg)

回归图可视化

自定义选项：

*   `hue`：按类别对数据进行分组。
*   `lowess=True`：拟合局部加权散点图平滑器。

#### 3.7 蜂群图

蜂群图在避免重叠的同时显示分类数据的分布。它们对于以下情况特别有用：

*   可视化所有单个数据点而不重叠
*   显示类别内的实际分布形状
*   比较不同组之间的分布
*   识别分类数据中的异常值和模式

```python
sns.swarmplot(x="species", y="body_mass_g", hue="sex", data=data)
plt.title("体重蜂群图")
plt.show()
```

输出：

![](img/image_rsrc9JF.jpg)

蜂群图可视化

#### 3.8 分类图

`catplot` 以灵活的方式组合分类图（例如条形图、箱线图和小提琴图）。它对于以下情况特别有用：

*   使用一致的 API 创建不同类型的分类图
*   比较不同类别之间的分布
*   可视化分类变量和数值变量之间的关系
*   通过 `hue` 参数添加多层分类

```python
sns.catplot(x="species", y="body_mass_g", hue="sex", kind="bar", data=data)
plt.title("按物种和性别划分的体重条形图")
plt.show()
```

输出：

![](img/image_rsrc9JG.jpg)

分类图可视化

自定义选项：`kind`：选择图表类型（`bar`、`box`、`violin`）。

### 增强可视化效果

#### 4.1 添加标题和标签

```python
sns.boxplot(x="species", y="body_mass_g", data=data)
plt.title("按物种划分的体重")
plt.xlabel("物种")
plt.ylabel("体重 (g)")
plt.show()
```

#### 4.2 自定义图例

```python
sns.scatterplot(x="bill_length_mm", y="bill_depth_mm", hue="species", data=data)
plt.legend(title="物种", loc="upper left")
plt.show()
```

#### 4.3 使用调色板设置样式

Seaborn 提供了预定义的调色板。

```python
sns.set_palette("Set2")  # 选项：deep, muted, bright, Set1, Set2 等。
sns.barplot(x="species", y="body_mass_g", data=data)
plt.show()
```

### 高级技巧

#### 5.1 为图表添加注释

```python
sns.scatterplot(x="bill_length_mm", y="bill_depth_mm", hue="species", data=data)
plt.annotate("重要点", xy=(45, 16), xytext=(50, 18),
             arrowprops=dict(facecolor='black', shrink=0.05))
plt.show()
```

#### 5.2 联合图

联合图显示双变量关系和单变量分布。

```python
sns.jointplot(x="bill_length_mm", y="bill_depth_mm", data=data, kind="reg")
plt.show()
```

#### 5.3 配对网格

`PairGrid` 允许自定义成对绘图。

```python
g = sns.PairGrid(data, hue="species")
g.map_diag(sns.kdeplot)
g.map_offdiag(sns.scatterplot)
g.add_legend()
plt.show()
```

### Seaborn 在高级数据分析中的应用

1.  **探索性数据分析 (EDA)：** 使用散点图矩阵、热力图和分面网格来揭示关系。
2.  **异常检测：** 箱线图和蜂群图可以突出显示异常值。
3.  **特征选择：** 相关性热力图有助于识别冗余特征。
4.  **时间序列分析：** 折线图和分面网格可以可视化趋势和季节性。

### 高级可视化最佳实践

1.  **选择合适的图表：** 对于大型数据集使用箱形图（增强版），对于分布使用核密度估计图，对于关系使用回归图。
2.  **避免过度拥挤：** 使用子图（`FacetGrid`）来分解复杂的可视化。
3.  **添加注释以提高清晰度：** 添加标签、图例和注释，使图表更具信息性。
4.  **自定义颜色：** 使用一致的调色板来有效地区分组别。

### 章节总结

1.  **高级可视化功能：** 探索了 Seaborn 复杂的绘图功能，包括散点图矩阵、分面网格、热力图和回归图。
2.  **统计集成：**



展示了 Seaborn 如何通过相关矩阵、回归线和分布图将统计分析与可视化相结合。

3.  自定义选项：

    涵盖了各种自定义技术，包括主题、颜色方案、注释和样式选项。

4.  最佳实践：

    概述了创建有效可视化图表的关键考虑因素，从图表选择到注释指南。

5.  实际应用：

    讨论了在数据分析中的实际应用，从探索性分析到特征选择和异常检测。

## 使用 Plotly 创建交互式图表

Plotly 是一个强大的 Python 库，用于创建交互式且视觉吸引力强的图表。与静态图表不同，交互式可视化支持对数据的动态探索，从而更容易发现洞见并有效传达发现。Plotly 支持广泛的图表类型，从基本的折线图到高级的 3D 可视化，并与 Pandas 和 NumPy 等流行库无缝集成。

### 为什么使用 Plotly 创建交互式图表？

*   交互性：直接在图表上缩放、平移、悬停和选择数据点。

*   广泛的图表类型：支持折线图、散点图、柱状图、热力图、3D 图表等。

*   自定义：提供丰富的样式和布局选项。

*   集成：与 Pandas、NumPy 和 Jupyter Notebooks 兼容。

*   基于 Web：生成 HTML 格式的图表，便于分享。

### 安装 Plotly

要开始使用 Plotly，请使用 pip 安装：

```
pip install plotly
```

### Plotly 入门

导入 Plotly Plotly 有两个主要接口：

1.  Plotly Express：一个简洁的高级接口，用于快速创建图表。

2.  Graph Objects (`plotly.graph_objects`)：提供对图表的详细控制。

```python
import plotly.express as px
import plotly.graph_objects as go
```

#### 示例数据集

我们将使用 Plotly Express 提供的内置 Gapminder 数据集进行演示。

```python
import pandas as pd
##### 加载数据集
data = px.data.gapminder()
print(data.head())
```

### 使用 Plotly Express 创建基本交互式图表

2.1 散点图

散点图显示两个变量之间的关系。

```python
fig = px.scatter(
    data,
    x="gdpPercap",
    y="lifeExp",
    color="continent",
    size="pop",
    hover_name="country",
    log_x=True,
    title="预期寿命与人均 GDP"
)
fig.show()
```

输出：

![](img/image_rsrc9JH.jpg)

Plotly 散点图

2.2 折线图

折线图用于可视化随时间变化的趋势。

```python
fig = px.line(
    data[data['country'] == 'India'],
    x="year",
    y="lifeExp",
    title="印度预期寿命随时间变化"
)
fig.show()
```

2.3 柱状图

柱状图用于可视化分类比较。

```python
fig = px.bar(
    data[data['year'] == 2007],
    x="continent",
    y="pop",
    color="continent",
    title="2007 年各大洲人口"
)
fig.show()
```

2.4 直方图

直方图用于可视化单个变量的分布。

```python
fig = px.histogram(
    data,
    x="lifeExp",
    nbins=30,
    color="continent",
    title="预期寿命分布"
)
fig.show()
```

2.5 箱线图

箱线图用于显示数据分布并检测异常值。

```python
fig = px.box(
    data,
    x="continent",
    y="lifeExp",
    color="continent",
    title="各大洲预期寿命分布"
)
fig.show()
```

### 使用 Plotly Graph Objects 创建高级图表

Plotly 的 Graph Objects 提供了对图表元素的更大控制。

3.1 自定义散点图

```python
fig = go.Figure()
##### 添加散点轨迹
fig.add_trace(go.Scatter(
    x=data[data['continent'] == 'Asia']['gdpPercap'],
    y=data[data['continent'] == 'Asia']['lifeExp'],
    mode='markers',
    marker=dict(size=10, color='blue'),
    name='亚洲'
))
##### 自定义布局
fig.update_layout(
    title="预期寿命与 GDP（亚洲）",
    xaxis_title="人均 GDP",
    yaxis_title="预期寿命",
    xaxis=dict(type="log"),
)
fig.show()
```

3.2 子图

在单个图形中创建多个图表。

```python
from plotly.subplots import make_subplots
fig = make_subplots(
    rows=1,
    cols=2,
    subplot_titles=("预期寿命", "人均 GDP")
)
fig.add_trace(go.Bar(x=data['continent'],
    y=data['lifeExp'],
    name="预期寿命"), row=1, col=1)
fig.add_trace(go.Bar(
    x=data['continent'],
    y=data['gdpPercap'],
    name="人均 GDP"),
    row=1,
    col=2
)
fig.update_layout(
    title="各大洲预期寿命与人均 GDP 比较")
fig.show()
```

3.3 热力图

热力图以矩阵格式可视化关系。

```python
import numpy as np
##### 创建热力图
heatmap_data = np.random.rand(10, 10)
fig = go.Figure(data=go.Heatmap(z=heatmap_data, colorscale='Viridis'))
fig.update_layout(title="随机热力图")
fig.show()
```

### 交互功能

4.1 添加悬停信息

自定义悬停文本以获得更好的洞见。

```python
fig = px.scatter(
    data,
    x="gdpPercap",
    y="lifeExp",
    color="continent",
    hover_data=["country", "year"]
)
fig.show()
```

4.2 动态下拉菜单

使用下拉菜单实现交互式筛选。

```python
fig = px.scatter(data, x="gdpPercap", y="lifeExp", color="continent")
fig.update_layout(
    updatemenus=[
        dict(
            buttons=list([
                dict(label="全部",
                    method="update",
                    args=[{"visible": [True, True, True, True, True]}]),
                dict(label="亚洲",
                    method="update",
                    args=[{"visible": [True, False, False, False, False]}]),
            ]),
            direction="down"
        )
    ]
)
fig.show()
```

4.3 动画

通过动画随时间变化图表，以获得动态洞见。

```python
fig = px.scatter(
    data,
    x="gdpPercap",
    y="lifeExp",
    size="pop",
    color="continent",
    hover_name="country",
    animation_frame="year",
    log_x=True,
    title="预期寿命与 GDP 随时间变化"
)
fig.show()
```

### 嵌入和导出图表

保存为 HTML

保存交互式图表以便于分享。

```python
fig.write_html("scatter_plot.html")
```

导出为图像

保存静态图像用于报告。

```python
fig.write_image("scatter_plot.png")
```

安装 kaleido 包以进行导出：

```
pip install -U kaleido
```

### Plotly 的高级应用

1.  仪表板：使用 Dash 库将多个图表组合成交互式仪表板。

2.  3D 可视化：为复杂数据创建 3D 散点图和曲面图。

3.  地理图表：使用`px.choropleth`和`px.scatter_geo`在地图上可视化数据。

### 交互式图表的最佳实践

1.  保持简单：

    避免杂乱，专注于可视化的核心信息。

2.  利用交互性：

    使用悬停、缩放和下拉菜单提供更深入的洞见。

3.  选择正确的图表：

    将图表类型与数据和你想要传达的故事相匹配。

4.  确保可访问性：

    使用清晰的标签、图例和色盲友好的配色方案。

### 章节总结

1.  Plotly 是一个强大的 Python 库，用于创建可在 Web 上分享的交互式可视化。

2.  关键特性包括支持多种图表类型、丰富的自定义选项以及与数据科学库的无缝集成。

3.  Plotly Express 提供了用于快速绘图的简单接口，而 Graph Objects 则提供详细控制。

4.  交互功能，如悬停信息、下拉菜单和动画，增强了数据探索。

5.  最佳实践包括保持可视化简单、选择合适的图表类型以及确保可访问性。

## 用于数值计算的 NumPy



NumPy（Numerical Python）是一个强大的 Python 数值计算库。它提供了处理大型数组、矩阵的工具，以及大量用于高效执行这些数组运算的数学函数。NumPy 构成了 Python 科学计算生态系统中许多其他库的基础，包括 Pandas、Matplotlib 和 SciPy。

### 简介

NumPy（Numerical Python）是 Python 科学计算的基石库。它提供了强大的数据结构，主要是`ndarray`，以及一套用于高效执行复杂数学运算的函数。无论你是数据科学家、工程师还是爱好者，掌握 NumPy 对于处理大型数据集、执行数值计算以及为机器学习模型准备数据都至关重要。

本章涵盖 NumPy 的基础知识，提供详细的解释和实用的 Python 代码示例，帮助你充分利用其全部潜力。

### 安装

在深入学习 NumPy 之前，请确保它已安装在你的 Python 环境中。NumPy 被广泛支持，可以使用`pip`或`conda`等包管理器轻松安装。

#### 使用 `pip`

`pip`是 Python 包安装程序，通常用于安装 Python 库。

```
pip install numpy
```

此命令从 Python 包索引（PyPI）下载并安装最新版本的 NumPy。

#### 使用 `conda`

如果你使用 Anaconda 或 Miniconda，`conda`是首选的包管理器，尤其是在管理数据科学项目的依赖项时。

```
conda install numpy
```

此命令安装 NumPy 及其所有必要的依赖项，确保在你的`conda`环境中兼容。

### NumPy 入门

了解如何开始使用 NumPy 至关重要。本节涵盖导入库的基础知识，并重点介绍 NumPy 数组与标准 Python 列表之间的关键区别。

#### 导入 NumPy

要利用 NumPy 的功能，你需要将其导入到你的 Python 脚本中。按照惯例，NumPy 使用别名`np`导入，以保持代码简洁易读。

```
import numpy as np
```

这行代码允许你使用`np`前缀访问 NumPy 的所有功能，例如`np.array()`、`np.zeros()`等。

#### NumPy 数组与 Python 列表

虽然 Python 列表灵活且易于使用，但它们并未针对数值计算进行优化。NumPy 数组在性能、内存效率和功能方面具有显著优势，使其成为科学和数学运算的理想选择。

主要区别：

1.  **性能**：NumPy 数组是用 C 语言实现的，与 Python 列表相比，计算速度更快，尤其是在处理大型数据集时。
2.  **内存效率**：NumPy 数组比 Python 列表占用更少的内存，因为它们将数据存储在连续的内存块中。
3.  **功能性**：NumPy 提供了大量直接作用于数组的数学函数，能够以最少的代码执行复杂的计算。
4.  **同质性**：与 Python 列表不同，NumPy 数组是同质的，这意味着所有元素必须是相同的数据类型，这有助于优化性能。

示例：

```python
import numpy as np

##### Python list
py_list = [1, 2, 3, 4, 5]

##### NumPy array
np_array = np.array([1, 2, 3, 4, 5])

print(type(py_list))    # Output: <class 'list'>
print(type(np_array))   # Output: <class 'numpy.ndarray'>
```

在这个例子中，`py_list`是一个标准的 Python 列表，而`np_array`是一个 NumPy 数组（`ndarray`）。`ndarray`支持向量化操作和其他 Python 列表不具备的优化功能。

### 创建 NumPy 数组

创建数组是使用 NumPy 的第一步。本节探讨生成 NumPy 数组的各种方法，每种方法都适用于不同的用例。

#### 从 Python 列表创建

创建 NumPy 数组最直接的方法之一是使用`np.array()`函数将 Python 列表（或用于多维数组的嵌套列表）进行转换。

##### 一维数组（1D）

创建一维数组类似于创建标准列表。

```python
import numpy as np

###### 1D array
arr_1d = np.array([1, 2, 3, 4, 5])
print(arr_1d)
###### Output: [1 2 3 4 5]
```

##### 多维数组（2D）

通过将列表嵌套在列表中，可以创建多维数组。

```python
import numpy as np

###### 2D array
arr_2d = np.array([[1, 2, 3], [4, 5, 6]])
print(arr_2d)
##### Output:
##### [[1 2 3]
##### [4 5 6]]
```

优点：

*   **灵活性**：轻松将现有的 Python 数据结构转换为 NumPy 数组。
*   **控制数据类型**：如果需要，可以使用`dtype`参数指定所需的数据类型。

#### 使用内置函数

NumPy 提供了几个内置函数来创建具有特定模式或值的数组，提高了效率并减少了手动数据输入的需要。

##### `zeros`

创建一个完全由零填充的数组。

```python
import numpy as np

###### Create a 3x4 array of zeros
zeros = np.zeros((3, 4))
print(zeros)
##### Output:
###### [[0. 0. 0. 0.]
###### [0. 0. 0. 0.]
###### [0. 0. 0. 0.]]
```

用例：

*   为算法初始化矩阵或张量。
*   在填充实际数据之前用作占位符数组。

##### `ones`

创建一个完全由 1 填充的数组。

```python
import numpy as np

###### Create a 2x3 array of ones
ones = np.ones((2, 3))
print(ones)
##### Output:
###### [[1. 1. 1.]
###### [1. 1. 1.]]
```

用例：

*   创建单位矩阵（与其他操作结合使用）。
*   在某些机器学习模型中初始化权重。

##### `full`

创建一个用指定值填充的数组。

```python
import numpy as np

###### Create a 2x2 array filled with the value 7
full = np.full((2, 2), 7)
print(full)
##### Output:
###### [[7 7]
###### [7 7]]
```

用例：

*   为特定应用创建具有默认值的数组。
*   使用受控输入测试函数。

##### `arange`

生成具有规则间隔值的数组，类似于 Python 的`range()`，但返回一个 NumPy 数组。

```python
import numpy as np

###### Create an array from 0 to 8 with a step of 2
range_arr = np.arange(0, 10, 2)
print(range_arr)
###### Output: [0 2 4 6 8]
```

参数：

*   `start`：序列的起始值。
*   `stop`：序列的结束值（不包含）。
*   `step`：值之间的步长。

用例：

*   创建用于索引或迭代的数字序列。
*   生成用于绘图或分析的数据。

##### `linspace`

创建一个包含两个端点之间指定数量的等间距值的数组。

```python
import numpy as np

###### Create 5 equally spaced values between 0 and 1
linspace_arr = np.linspace(0, 1, 5)
print(linspace_arr)
###### Output: [0.   0.25 0.5  0.75 1.  ]
```

参数：

*   `start`：序列的起始值。
*   `stop`：序列的结束值。
*   `num`：要生成的样本数量。

用例：

*   为连续函数生成数据点。
*   创建用于绘图或数值积分的网格。

#### 随机数组

随机性是模拟、统计抽样和机器学习不可或缺的一部分。NumPy 的`random`模块提供了多功能函数来生成具有随机值的数组。

##### 0 到 1 之间的随机浮点数

生成填充在半开区间`[0.0, 1.0)`内的随机浮点数的数组。

```python
import numpy as np

###### Generate a 2x3 array of random floats
rand_floats = np.random.random((2, 3))
print(rand_floats)
###### Output: (example)
###### [[0.5488135  0.71518937 0.60276338]
###### [0.54488318 0.4236548  0.64589411]]
```

##### 随机整数

在指定范围内生成随机整数。

```python
import numpy as np

###### Generate a 3x3 array of random integers
###### between 0 (inclusive) and 10 (exclusive)
rand_ints = np.random.randint(0, 10, (3, 3))
print(rand_ints)
###### Output: (example)
###### [[5 0 3]
###### [3 7 9]
###### [3 5 2]]
```

##### 从正态分布中生成随机值

生成填充从标准正态分布（均值=0，标准差=1）中抽取的随机值的数组。

```python
import numpy as np

###### Generate a 2x2 array of random values from a normal distribution
rand_norm = np.random.randn(2, 2)
```



print(rand_norm)

###### 输出：（示例）

###### [[ 0.49671415 -0.1382643 ]

###### [ 0.64768854  1.52302986]]

应用场景：

*   模拟随机过程或噪声。

*   初始化神经网络中的权重。

*   执行蒙特卡洛模拟。

### 数组属性

理解 NumPy 数组的属性对于有效操作和查询其特性至关重要。这些属性提供了关于数组结构和数据的基本信息。

关键属性：

1.  `shape`：一个元组，表示数组沿每个维度的大小。

2.  `ndim`：数组的维度（轴）数量。

3.  `size`：数组中元素的总数。

4.  `dtype`：数组元素的数据类型。

5.  `itemsize`：数组中每个元素的大小（以字节为单位）。

6.  `nbytes`：数组消耗的总字节数（计算为 `size * itemsize`）。

示例：

```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6]])

print("Array:")
print(arr)
print("Shape:", arr.shape)        # 数组的维度
print("Dimensions:", arr.ndim)    # 轴的数量
print("Size:", arr.size)          # 元素总数
print("Data type:", arr.dtype)    # 元素类型
print("Item size (bytes):", arr.itemsize)  # 每个元素的大小
print("Total bytes:", arr.nbytes)          # 总内存消耗
```

输出：

```
Array:
[[1 2 3]
 [4 5 6]]
Shape: (2, 3)
Dimensions: 2
Size: 6
Data type: int64
Item size (bytes): 8
Total bytes: 48
```

解释：

*   `shape`：`(2, 3)` 表示一个 2x3 的数组（2 行，3 列）。

*   `ndim`：2 个轴（行和列）。

*   `size`：总共 6 个元素。

*   `dtype`：`int64` 表示每个元素是一个 64 位整数。

*   `itemsize`：每个整数占用 8 个字节。

*   `nbytes`：整个数组消耗 48 字节的内存。

重要性：

*   形状和维度：对于理解结构至关重要，尤其是在执行重塑或广播等操作时。

*   数据类型：影响可以执行的操作类型和内存消耗。

*   大小和内存属性：对于优化性能和内存使用非常重要，尤其是在处理大型数据集时。

### 数组索引和切片

高效地访问和操作数组中的特定元素或数据子集是数据处理的一个基本方面。NumPy 提供了强大的索引和切片功能，超越了 Python 原生列表的操作。

#### 一维数组

对于一维数组，索引很简单，类似于 Python 列表。然而，NumPy 通过切片和布尔索引等附加功能增强了这一点。

示例：

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

print(arr[0])    # 访问第一个元素：10
print(arr[-1])   # 访问最后一个元素：50
print(arr[1:4])  # 从索引 1 切片到 3：[20 30 40]
```

解释：

*   `arr[0]`：检索第一个元素。

*   `arr[-1]`：检索最后一个元素。

*   `arr[1:4]`：检索从索引 1 开始到索引 4（不包括）的元素。

#### 二维数组

访问多维数组中的元素需要为每个维度指定索引。与嵌套列表相比，NumPy 允许更直观和灵活的访问模式。

示例：

```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

print(arr[0, 0])      # 第一行，第一列的元素：1
print(arr[1])         # 整个第二行：[4 5 6]
print(arr[:, 1])      # 所有行，第二列：[2 5 8]
print(arr[1:3, 0:2])  # 子数组（第 1-2 行，第 0-1 列）：
                      # [[4 5]
                      #  [7 8]]
```

解释：

*   `arr[0, 0]`：访问第一行和第一列的元素。

*   `arr[1]`：检索整个第二行。

*   `arr[:, 1]`：使用切片访问所有行（`:`）的第二列（`1`）。

*   `arr[1:3, 0:2]`：提取跨越第 1 到 2 行和第 0 到 1 列的子数组。

#### 布尔索引

布尔索引允许根据条件语句选择元素，从而实现强大的数据过滤和操作。

示例：

```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6])

##### 创建一个布尔数组，如果元素 > 3 则条件为 True
bool_idx = arr > 3
print(bool_idx)      # 输出：[False False False  True  True  True]

##### 使用布尔数组过滤元素
print(arr[bool_idx]) # 输出：[4 5 6]

##### 组合条件：大于 2 且小于 5 的元素
print(arr[(arr > 2) & (arr < 5)])  # 输出：[3 4]
```

解释：

*   `arr > 3`：创建一个布尔数组，指示哪些元素满足条件。

*   `arr[bool_idx]`：过滤并返回对应布尔值为 `True` 的元素。

*   `(arr > 2) & (arr < 5)`：使用逻辑运算符（`&` 表示与）组合多个条件。

应用场景：

*   数据清洗：根据特定标准移除或隔离异常值。

*   特征选择：选择满足特定条件的数据点以进行分析或建模。

*   数据掩码：应用掩码以专注于相关的数据子集。

#### 数组操作

NumPy 执行逐元素操作和高效应用数学函数的能力使其成为数值计算的强大工具。本节探讨各种数组操作，包括算术运算、通用函数和广播。

#### 算术运算

NumPy 中的算术运算是逐元素执行的，这使得在操作数组时代码简洁易读。

示例：

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print("a + b =", a + b)  # 逐元素加法：[5 7 9]
print("a - b =", a - b)  # 逐元素减法：[-3 -3 -3]
print("a * b =", a * b)  # 逐元素乘法：[ 4 10 18]
print("a / b =", a / b)  # 逐元素除法：[0.25 0.4  0.5 ]
```

解释：

*   `a + b`：将数组 `a` 和 `b` 的对应元素相加。

*   `a - b`：从 `a` 中减去 `b` 的元素。

*   `a * b`：将对应元素相乘。

*   `a / b`：将 `a` 的元素除以 `b` 的元素。

优点：

*   向量化：消除了对显式循环的需求，提高了性能。

*   可读性：简洁地表达数学运算。

#### 通用函数 (ufuncs)

通用函数，或 ufuncs，是 NumPy 的向量化函数，对数组进行逐元素操作。它们是用 C 实现的，提供快速高效的计算。

常用 ufuncs：

1.  数学运算：`np.sqrt()`、`np.exp()`、`np.sin()`、`np.log()` 等。

2.  统计函数：`np.mean()`、`np.std()`、`np.sum()` 等。

3.  逻辑运算：`np.maximum()`、`np.minimum()` 等。

示例：

```python
import numpy as np

arr = np.array([1, 4, 9, 16, 25])

print("Square roots:", np.sqrt(arr))    # 输出：[1. 2. 3. 4. 5.]
print("Exponents:", np.exp(arr))        
##### 输出：[  2.71828183e+00  5.45981500e+01  8.10308393e+03
##### 8.88611052e+06 7.20048993e+10]
print("Sine:", np.sin(arr))             
##### 输出：[ 0.84147098 -0.7568025   0.41211849 -0.28790332 -0.13235175]
```

解释：

*   `np.sqrt(arr)`：计算每个元素的平方根。

*   `np.exp(arr)`：计算每个元素的指数。

*   `np.sin(arr)`：对每个元素应用正弦函数（输入以弧度为单位）。

应用场景：

*   数据转换：对数据应用数学变换以进行归一化或缩放。

*   特征工程：通过数学运算基于现有特征创建新特征。

*   科学计算：执行模拟和分析所需的复杂计算。

#### 广播

广播是 NumPy 的一个强大功能，它允许在不同形状的数组之间进行操作，通过自动扩展较小的数组以匹配较大的数组。这消除了对数据进行显式复制的需要，节省了内存并提高了性能。

广播的工作原理：

1.  对齐维度：NumPy 从尾部（最后一个）维度开始比较两个数组的形状。

2.  兼容性：如果两个维度相等，或者其中一个为 1，则它们是兼容的。



3.  扩展：维度较小的数组会被虚拟扩展（而非物理复制）以匹配较大的维度。

示例 1：标量与数组
当标量与数组进行运算时，标量会被广播以匹配数组的形状。

```python
import numpy as np

a = np.array([1, 2, 3])

b = 2

print(a * b)  # Output: [2 4 6]
```

解释：
*   标量 `2` 被广播到数组 `a` 的每个元素上，结果为 `[1*2, 2*2, 3*2]`。

示例 2：二维数组与一维数组
当其中一个数组的某个维度大小为 1 时，广播也可以用于多维数组。

```python
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6]])

b = np.array([10, 20, 30])

print(a + b)

##### Output:
##### [[11 22 33]
##### [14 25 36]]
```

解释：
*   形状为 `(3,)` 的数组 `b` 被广播以匹配 `a` 的形状 `(2, 3)`，从而实现对应元素的相加。

广播规则：
1.  如果数组的维度数量不同，则在较小数组的形状前面用 1 填充，直到两个形状的长度相同。
2.  如果数组在某个维度上相等，或者其中一个为 `1`，则它们在该维度上是兼容的。
3.  结果数组的形状是每个维度上的最大尺寸。

优点：
*   效率：避免不必要的数据复制。
*   灵活性：无需显式重塑即可在不同形状的数组之间进行运算。
*   简化：减少了对复杂循环结构的需求。

注意事项：
*   意外结果：误解广播规则可能导致非预期的结果。
*   性能：虽然广播效率很高，但过于复杂的广播场景可能会影响性能。

#### 数组操作

操作数组的结构和形状是数据处理和分析中的常见任务。NumPy 提供了一系列函数来重塑、堆叠、分割和转置数组，为数据的组织和访问提供了灵活性。

#### 重塑

重塑会改变数组的结构，但不改变其数据。这在为机器学习模型准备数据或对齐数据维度以进行运算时特别有用。

关键函数：`reshape`

示例：

```python
import numpy as np

arr = np.arange(12)  # Creates an array: [0, 1, 2, ..., 11]

print("Original array:")
print(arr)
print("Shape:", arr.shape)  # Output: (12,)

##### Reshape to 3x4 array
reshaped = arr.reshape((3, 4))
print("\nReshaped to 3x4:")
print(reshaped)
##### Output:
####### [[ 0  1  2  3]
####### [ 4  5  6  7]
##### [ 8  9 10 11]]

##### Reshape with one dimension inferred
reshaped_infer = arr.reshape((-1, 6))
##### The -1 infers the appropriate dimension
print("\nReshaped to 2x6:")
print(reshaped_infer)
##### Output:
##### [[ 0  1  2  3  4  5]
##### [ 6  7  8  9 10 11]]
```

解释：
*   `arr.reshape((3, 4))`：将原始长度为 12 的一维数组重塑为具有 3 行 4 列的二维数组。
*   `arr.reshape((-1, 6))`：`-1` 允许 NumPy 根据原始数组大小自动计算合适的维度，结果为一个 2x6 的数组。

重要考虑因素：
*   元素总数必须匹配：重塑前后的元素总数必须保持不变。
*   顺序很重要：默认情况下，重塑遵循 C 风格的行优先顺序。你可以使用 `order` 参数指定不同的顺序（`'C'` 表示行优先，`'F'` 表示列优先）。

用例：
*   为机器学习准备数据：调整特征矩阵以匹配模型输入要求。
*   数据可视化：构建数据结构以适应绘图函数。
*   矩阵运算：对齐维度以进行矩阵乘法或其他线性代数任务。

#### 堆叠与分割

将多个数组合并为一个或将单个数组分割为多个子数组是数据操作中的基本操作。NumPy 提供了 `vstack`、`hstack`、`vsplit` 和 `hsplit` 等函数来方便这些任务。

##### 堆叠

堆叠涉及沿新轴或现有轴连接多个数组。

###### 垂直堆叠 (`vstack`)

垂直（按行）堆叠数组，增加行数。

示例：

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

####### Vertical stacking creates a 2x3 array
stacked = np.vstack((a, b))
print(stacked)
##### Output:
##### [[1 2 3]
##### [4 5 6]]
```

解释：
*   输入数组 `a` 和 `b` 是形状为 `(3,)` 的一维数组。
*   结果数组是形状为 `(2, 3)` 的二维数组，其中每个输入数组成为一行。

用例：
*   合并特征：将不同的特征集合并为一个矩阵，用于机器学习。
*   数据聚合：整合来自多个来源的数据集以进行统一分析。

###### 水平堆叠 (`hstack`)

水平（按列）堆叠数组，增加列数。

示例：

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

####### Horizontal stacking creates a 1x6 array
stacked = np.hstack((a, b))
print(stacked)
####### Output: [1 2 3 4 5 6]
```

解释：
*   输入数组 `a` 和 `b` 是形状为 `(3,)` 的一维数组。
*   结果数组是形状为 `(6,)` 的一维数组，连接了 `a` 和 `b` 的元素。

用例：
*   合并特征：将不同的特征集合并为一个矩阵，用于机器学习。
*   数据聚合：整合来自多个来源的数据集以进行统一分析。

##### 分割

分割根据指定的标准将单个数组分割为多个子数组。

###### 垂直分割 (`vsplit`)

垂直（按行）分割数组，减少行数。

示例：

```python
import numpy as np

arr = np.arange(16).reshape((4, 4))
print("Original array:")
print(arr)
##### Output:
####### [[ 0  1  2  3]
####### [ 4  5  6  7]
####### [ 8  9 10 11]
####### [12 13 14 15]]

####### Split into 2 sub-arrays vertically
v_split = np.vsplit(arr, 2)
print("\nFirst half after vertical split:")
print(v_split[0])
##### Output:
####### [[0 1 2 3]
####### [4 5 6 7]]

print("\nSecond half after vertical split:")
print(v_split[1])
##### Output:
####### [[ 8  9 10 11]
####### [12 13 14 15]]
```

解释：
*   `np.vsplit(arr, 2)`：将原始的 4x4 数组分割为两个 2x4 的数组。

###### 水平分割 (`hsplit`)

水平（按列）分割数组，减少列数。

示例：

```python
import numpy as np

arr = np.arange(16).reshape((4, 4))
print("Original array:")
print(arr)
##### Output:
####### [[ 0  1  2  3]
####### [ 4  5  6  7]
####### [ 8  9 10 11]
####### [12 13 14 15]]

####### Split into 2 sub-arrays horizontally
h_split = np.hsplit(arr, 2)
print("\nFirst half after horizontal split:")
print(h_split[0])
##### Output:
####### [[ 0  1]
####### [ 4  5]
####### [ 8  9]
####### [12 13]]

print("\nSecond half after horizontal split:")
print(h_split[1])
##### Output:
####### [[ 2  3]
####### [ 6  7]
####### [10 11]
####### [14 15]]
```

解释：
*   `np.hsplit(arr, 2)`：将原始的 4x4 数组分割为两个 4x2 的数组。

用例：
*   数据分割：将数据集划分为训练子集和测试子集。
*   并行处理：将数据分配到多个处理器上进行同步计算。

#### 转置

转置数组会交换其轴，实际上就是沿其对角线翻转。这在线性代数运算和数据方向很重要的数据操作任务中特别有用。

关键函数：`transpose` 或 `.T` 属性

示例：

```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6]])

print("Original array:")
print(arr)
##### Output:
##### [[1 2 3]
##### [4 5 6]]

##### Transpose using the .T attribute
transposed = arr.T
print("\nTransposed array:")
print(transposed)
##### Output:
##### [[1 4]
##### [2 5]
##### [3 6]]
```

解释：
*   原始形状：`(2, 3)` — 2 行 3 列。
*   转置后形状：`(3, 2)` — 3 行 2 列。

关键点：
*   交换轴：对于二维数组，转置会交换行和列。对于更高维的数组，轴会相应地重新排序。
*   用法：在矩阵运算（如点积、求解线性系统）以及为某些算法准备数据时至关重要。

替代方法：



##### 使用 `transpose()` 方法

`transposed = arr.transpose()`

`print("\nTransposed array using transpose():")`

`print(transposed)`

###### 输出：

##### [[1 4]

##### [2 5]

##### [3 6]]

应用场景：

*   线性代数：为矩阵乘法或求逆做准备。

*   数据分析：重新定位数据集以获得更好的可视化或处理效果。

*   机器学习：使特征矩阵与模型要求对齐。

### 聚合与统计

聚合数据和计算统计度量是数据分析的基础，它允许对大型数据集进行总结和解释。NumPy 提供了一套函数，可以高效地在数组上执行这些操作。

常用聚合函数：

1.  求和 (`sum`)：计算元素的总和。

2.  平均值 (`mean`)：计算平均值。

3.  中位数 (`median`)：找到中间值。

4.  标准差 (`std`)：衡量变化或离散程度。

5.  方差 (`var`)：量化数据点的分布。

6.  最小值 (`min`) 和最大值 (`max`)：识别最小和最大的元素。

7.  累积和 (`cumsum`)：计算元素的累积和。

示例：

```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6]])

print("Array:")
print(arr)

##### 所有元素的总和
print("Sum:", arr.sum())  # 输出：21

##### 沿轴 0（列）求和
print("Sum along axis 0:", arr.sum(axis=0))  # 输出：[5 7 9]

##### 沿轴 1（行）求和
print("Sum along axis 1:", arr.sum(axis=1))  # 输出：[6 15]

##### 所有元素的平均值
print("Mean:", arr.mean())  # 输出：3.5

##### 所有元素的中位数
print("Median:", np.median(arr))  # 输出：3.5

##### 标准差
print("Standard Deviation:", arr.std())  # 输出：1.707825127659933

##### 方差
print("Variance:", arr.var())  # 输出：2.9166666666666665

##### 最小值和最大值
print("Minimum:", arr.min())  # 输出：1
print("Maximum:", arr.max())  # 输出：6

##### 累积和
print("Cumulative sum:", arr.cumsum())  # 输出：[ 1  3  6 10 15 21]
```

解释：

*   `arr.sum()`：将所有元素相加：1 + 2 + 3 + 4 + 5 + 6 = 21。

*   `arr.sum(axis=0)`：对每一列求和：[1+4, 2+5, 3+6] = [5, 7, 9]。

*   `arr.sum(axis=1)`：对每一行求和：[1+2+3, 4+5+6] = [6, 15]。

*   `arr.mean()`：计算平均值：21/6 = 3.5。

*   `np.median(arr)`：找到中位数值。

*   `arr.std()` 和 `arr.var()`：分别计算标准差和方差。

*   `arr.min()` 和 `arr.max()`：识别最小和最大的元素。

*   `arr.cumsum()`：生成一个累积和数组。

应用场景：

*   数据摘要：快速获取数据集的关键统计信息。

*   质量控制：监控均值和方差等指标以检测异常。

*   特征工程：基于统计度量创建新特征。

#### 高级聚合

NumPy 还提供了诸如 `prod`（元素乘积）、`argmin`、`argmax`（最小值和最大值的索引）等函数，为数据分析提供了广泛的灵活性。

### 使用 NumPy 进行线性代数

线性代数在机器学习、计算机图形学、工程学等多个领域都是基础。NumPy 提供了一套强大的函数，用于执行矩阵运算、求解方程组以及计算特征值和特征向量。

关键线性代数函数：

1.  点积 (`dot`)：矩阵乘法。

2.  逐元素乘法：将对应元素相乘。

3.  转置 (`T`)：交换行和列。

4.  逆矩阵 (`linalg.inv`)：计算矩阵的逆。

5.  行列式 (`linalg.det`)：计算行列式。

6.  特征值和特征向量 (`linalg.eig`)：找到特征值和特征向量。

示例：

##### 1. 导入库

```python
import numpy as np
```

##### 2. 定义矩阵

```python
###### 定义两个 2x2 矩阵
a = np.array([[1, 2],
              [3, 4]])

b = np.array([[5, 6],
              [7, 8]])
```

##### 3. 打印矩阵

```python
print("Matrix a:")
print(a)

print("\nMatrix b:")
print(b)
```

##### 4. 矩阵乘法（点积）

两个矩阵的点积是指将第一个矩阵的每一行中的每个元素与第二个矩阵的对应列中的每个元素相乘，然后将所有这些乘积相加的过程。

此操作生成一个新矩阵，其条目捕获了原始矩阵元素的组合效果。点积在线性代数中特别有用，可用于变换、求解线性方程组以及在机器学习算法中执行计算。

```python
###### 矩阵乘法（点积）
product = np.dot(a, b)

print("\nDot Product of a and b:")
print(product)

###### 输出：
###### [[19 22]
###### [43 50]]
```

##### 5. 逐元素乘法

矩阵逐元素乘法将两个形状相同的矩阵的每个对应条目相乘。结果是另一个相同维度的矩阵，其中每个元素是匹配位置的乘积。

```python
###### 逐元素乘法
elementwise = a * b

print("\nElement-wise Multiplication of a and b:")
print(elementwise)

###### 输出：
###### [[ 5 12]
###### [21 32]]
```

##### 6. 矩阵 `a` 的转置

转置矩阵涉及将其行与列交换。此操作在各种数学计算和数据处理任务中都是基础。在 Python 的 NumPy 库中，矩阵 `a` 的转置可以使用 `.T` 属性获得，该属性返回一个轴反转的新数组。

```python
###### a 的转置
print("\nTranspose of matrix a:")
print(a.T)

###### 输出：
###### [[1 3]
###### [2 4]]
```

##### 7. 矩阵 `a` 的逆

在线性代数中，矩阵的逆是一个矩阵，当它与原始矩阵相乘时，会得到单位矩阵。此操作对于求解线性方程组等应用至关重要。

```python
###### 矩阵的逆
inverse_a = np.linalg.inv(a)

print("\nInverse of matrix a:")
print(inverse_a)

###### 输出：
###### [[-2.   1. ]
###### [ 1.5 -0.5]]
```

##### 8. 矩阵 `a` 的行列式

矩阵的 `行列式` 是一个标量值，它提供了矩阵的重要属性，例如它是否可逆。在 NumPy 中，行列式使用 `np.linalg.det()` 函数计算。

```python
###### 矩阵的行列式
det_a = np.linalg.det(a)

print("\nDeterminant of matrix a:", det_a)

###### 输出：-2.0000000000000004
```

##### 9. 矩阵 `a` 的特征值和特征向量

特征值和特征向量是线性代数中的基本概念，在物理、工程和计算机科学等多个领域有着广泛的应用。

方阵 `A` 的特征向量是一个非零向量 `v`，当矩阵作用于它时，结果是它自身的标量倍数。数学上，这种关系表示为：

`Av = λv`

这里，`λ` 是与特征向量 `v` 对应的 `特征值`。

关键点：

*   特征值 (`λ`)：标量，指示在矩阵 `A` 表示的变换过程中特征向量如何缩放。

*   特征向量 (`v`)：在线性变换后保持相同方向的向量，仅被特征值拉伸或压缩。

```python
###### a 的特征值和特征向量
eig_vals, eig_vecs = np.linalg.eig(a)

print("\nEigenvalues of matrix a:", eig_vals)
print("Eigenvectors of matrix a:\n", eig_vecs)

###### 输出：
###### 特征值：[-0.37228132  5.37228132]
###### 特征向量：
###### [[-0.82456484 -0.41597356]
###### [ 0.56576746 -0.90937671]]
```

解释：

*   `np.dot(a, b)`：按照矩阵乘法规则将矩阵 `a` 和 `b` 相乘。结果矩阵的元素计算为对应行和列元素乘积的总和。

*   `a * b`：将 `a` 和 `b` 的对应元素相乘，生成一个新矩阵，其中每个元素是 `a` 和 `b` 在相同位置的元素的乘积。

*   `a.T`：交换矩阵 `a` 的行和列，将其从 2x2 矩阵转换为另一个行和列互换的 2x2 矩阵。



## NumPy 线性代数与随机模块

### 线性代数函数

*   `np.linalg.inv(a)`: 计算矩阵 `a` 的逆矩阵，当其与 `a` 相乘时，会得到单位矩阵，前提是 `a` 可逆（即行列式非零）。

*   `np.linalg.det(a)`: 计算矩阵 `a` 的行列式。非零行列式表明该矩阵可逆。

*   `np.linalg.eig(a)`: 确定矩阵 `a` 的特征值和相应的特征向量。这些在各种应用中至关重要，包括稳定性分析、降维和主成分分析（PCA）。

#### 应用场景

*   **机器学习**: 计算权重矩阵、执行 PCA 和优化算法。
*   **工程**: 求解线性方程组、分析结构和模拟物理系统。
*   **计算机图形学**: 变换坐标、旋转对象和处理图像。

#### 其他函数

NumPy 的 `linalg` 模块包含其他线性代数函数，例如 `solve`（用于求解线性系统）、`svd`（奇异值分解）和 `qr`（QR 分解），为高级数学计算提供了全面的工具包。

### 随机模块

随机性在模拟、统计抽样和机器学习算法中起着关键作用。NumPy 的 `random` 模块提供了一套全面的函数，用于生成随机数、执行随机抽样以及在计算中引入随机性。

#### 基本随机数生成

生成随机数是各种应用的基础，包括模拟、随机算法和初始化模型参数。

##### 生成 [0.0, 1.0) 区间的随机浮点数

生成一个随机浮点数或一个随机浮点数数组，范围在半开区间 [0.0, 1.0) 内。

```python
import numpy as np

###### 单个随机浮点数
rand_float = np.random.random()
print("Single random float:", rand_float)
###### 输出示例: 0.3745401188473625

###### 随机浮点数数组
rand_floats = np.random.random((2, 3))
print("\n2x3 array of random floats:")
print(rand_floats)
###### 输出示例:
###### [[0.95071431 0.73199394 0.60276338]
###### [0.15601864 0.15599452 0.05808361]]
```

##### 生成随机整数

在指定范围内生成随机整数。

```python
import numpy as np

###### 单个随机整数，范围 [1, 10)
rand_int = np.random.randint(1, 10)
print("Single random integer:", rand_int)
###### 输出示例: 7

###### 3x3 随机整数数组，范围 [1, 10)
rand_ints = np.random.randint(1, 10, size=(3, 3))
print("\n3x3 array of random integers:")
print(rand_ints)
###### 输出示例:
###### [[6 3 7]
###### [4 6 9]
###### [2 6 7]]
```

##### 从正态分布生成随机值

生成填充了遵循标准正态分布（均值=0，标准差=1）随机值的数组。

```python
import numpy as np

###### 单个标准正态分布随机值
rand_norm = np.random.randn()
print("Single random normal value:", rand_norm)
###### 输出示例: -0.46947439

###### 2x2 标准正态分布随机值数组
rand_norm_arr = np.random.randn(2, 2)
print("\n2x2 array of random normal values:")
print(rand_norm_arr)
###### 输出示例:
###### [[-0.28286334 -1.50629471]
###### [-0.57885045  1.65143654]]
```

#### 应用场景

*   模拟随机过程或噪声。
*   初始化神经网络中的权重。
*   执行蒙特卡洛模拟。

#### 用于可重复性的种子

设置种子可确保生成的随机数序列是可重复的。这对于调试、共享结果以及确保实验的一致性至关重要。

##### 示例

```python
import numpy as np

###### 设置种子为 42
np.random.seed(42)
print("First set of random numbers:", np.random.random(3))
###### 输出: [0.37454012 0.95071431 0.73199394]

###### 重置种子为 42 以重现相同的数字
np.random.seed(42)
print("Second set of random numbers:", np.random.random(3))
###### 输出: [0.37454012 0.95071431 0.73199394]
```

###### 解释

*   `np.random.seed(42)`: 将随机数生成器初始化为固定状态。
*   重复设置种子可确保生成相同的随机数序列。

#### 应用场景

*   **测试和调试**: 在不同运行中重现相同的结果。
*   **研究**: 确保实验可以准确地重复。
*   **共享代码**: 允许他人生成相同的随机数据以进行验证。

#### 随机抽样

随机抽样允许从数据集中选择随机元素，可以是有放回或无放回的。这在自助法、打乱数据或创建用于训练和测试的随机子集等场景中很有用。

##### 示例

```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

###### 选择一个随机元素
random_element = np.random.choice(arr)
print("Randomly selected element:", random_element)
###### 输出示例: 30

###### 有放回地选择多个元素
sample_with_replacement = np.random.choice(arr, size=3, replace=True)
print("\nSample with replacement:", sample_with_replacement)
###### 输出示例: [20 40 10]

###### 无放回地选择多个元素
sample_without_replacement = np.random.choice(arr, size=3, replace=False)
print("\nSample without replacement:", sample_without_replacement)
###### 输出示例: [30 10 50]
```

###### 解释

*   `replace=True`: 允许同一元素被多次选择。
*   `replace=False`: 确保所有选择的元素都是唯一的。

#### 应用场景

*   **自助法**: 从数据集中创建多个样本用于统计分析。
*   **数据打乱**: 随机重新排列数据以训练机器学习模型。
*   **随机算法**: 实现依赖随机性以提高效率或简化性的算法。

#### 随机排列

随机排列会随机打乱数组的元素，改变它们的顺序。这在数据预处理步骤中特别有用，例如在训练模型之前打乱数据集以确保无偏学习。

##### 示例

```python
import numpy as np

arr = np.arange(10)
print("Original array:", arr)
###### 输出: [0 1 2 3 4 5 6 7 8 9]

permuted = np.random.permutation(arr)
print("Permuted array:", permuted)
###### 输出示例: [2 8 4 9 1 6 3 5 0 7]
```

###### 解释

*   `np.random.permutation(arr)`: 返回一个新数组，其中 `arr` 的元素被随机打乱。
*   **非破坏性**: 原始数组保持不变，除非重新赋值。

#### 应用场景

*   **数据打乱**: 在将数据样本拆分为训练集和测试集之前随机排序。
*   **随机算法**: 增强算法性能或确保处理序列的随机性。
*   **游戏和模拟**: 为游戏事件或模拟场景创建随机序列。

### 高级主题

除了基础概念，NumPy 还提供了满足数据处理和计算中专业需求的高级功能。本节探讨结构化数组和掩码数组，它们为处理复杂和不完整的数据提供了增强的能力。

#### 结构化数组

结构化数组允许在单个 NumPy 数组中存储异构数据，类似于数据库中的记录或表中的行。当处理包含多种数据类型的数据或将相关信息组织在一起时，这特别有用。

##### 关键特性

*   **多种数据类型**: 每个字段可以有不同的数据类型（例如，整数、浮点数、字符串）。
*   **命名字段**: 使用字段名访问数据，增强代码可读性。
*   **灵活性**: 适合表示复杂的数据结构，如记录或实体。

##### 示例

```python
import numpy as np

###### 定义一个结构化数据类型，包含字段：name, age, 和 weight
dtype = [('name', 'U10'), ('age', 'i4'), ('weight', 'f4')]

###### 使用示例数据创建一个结构化数组
data = np.array([('Alice', 25, 55.0),
                 ('Bob', 30, 85.5),
                 ('Charlie', 35, 72.3)],
                dtype=dtype)

print("Structured Array:")
print(data)
###### 输出:
###### [('Alice', 25, 55. ) ('Bob', 30, 85.5) ('Charlie', 35, 72.3)]

###### 通过名称访问字段
```



print("\nNames:", data['name'])      # 输出：['Alice' 'Bob' 'Charlie']

print("Ages:", data['age'])          # 输出：[25 30 35]

print("Weights:", data['weight'])    # 输出：[55.  85.5 72.3]

解释：

*   `dtype`：指定数组的结构，包括字段名和数据类型。

*   `data`：使用包含每个字段值的元组来初始化结构化数组。

*   `data['name']`：访问 name 字段。

使用场景：

*   数据导入：从结构化数据源（如 CSV 文件、数据库或 JSON）读取数据。

*   数据分析：处理每个数据点具有多个属性的数据集。

*   科学计算：组织具有不同数据类型的复杂数据结构。

其他操作：

####### 基于字段进行筛选

```python
###### 选择年龄 > 28 的记录
older_than_28 = data[data['age'] > 28]

print("\n 年龄 > 28 的记录：")
print(older_than_28)
###### 输出：
###### [('Bob', 30, 85.5) ('Charlie', 35, 72.3)]
```

####### 添加新字段

结构化数组具有固定结构，但如有需要，你可以创建一个带有附加字段的新数组。

#### 掩码数组

掩码数组对于处理包含缺失或无效条目的数据非常有用。它们允许操作忽略或适当地处理这些被掩码的元素，确保分析不会因不完整数据而产生偏差。

关键特性：

*   掩码数据：元素可以根据条件（例如无效或缺失）被掩码。

*   保留数据结构：在指示哪些元素无效的同时，保持原始数组结构。

*   集成操作：数学和统计操作会自动忽略被掩码的元素。

示例：

```python
import numpy as np
import numpy.ma as ma

##### 创建一个包含一些无效条目（例如负值）的数组
data = np.array([1, 2, -1, 4, -2, 6])
print("原始数据：", data)
##### 输出：[ 1  2 -1  4 -2  6]

##### 掩码负值
masked_data = ma.masked_less(data, 0)
print("\n 掩码数据（负值被掩码）：", masked_data)
##### 输出：[1 2 -- 4 -- 6]

##### 执行忽略掩码值的操作
print("均值（忽略掩码值）：", masked_data.mean())   
##### 输出：3.25
print("总和（忽略掩码值）：", masked_data.sum())     
##### 输出：13.0
```

解释：

*   `ma.masked_less(data, 0)`：创建一个掩码数组，其中小于 0 的元素被掩码（–）。

*   `masked_data.mean()`：计算均值，忽略被掩码的元素。

使用场景：

*   数据清洗：处理包含缺失、不完整或无效条目的数据集，而无需丢弃整个记录。

*   科学测量：忽略实验数据中的异常值或错误的传感器读数。

*   图像处理：掩码图像中不相关或包含噪声的区域。

其他操作：

填充掩码元素

```python
##### 用特定值（例如 0）填充掩码元素
filled_data = masked_data.filled(0)
print("\n 填充后的数据：", filled_data)
##### 输出：[1 2 0 4 0 6]
```

组合掩码

```python
##### 掩码大于 5 的元素
additional_mask = ma.masked_greater(data, 5)
combined_mask = masked_data.mask | additional_mask.mask
combined_masked_data = ma.array(data, mask=combined_mask)
print("\n 组合掩码数据：", combined_masked_data)
##### 输出：[1 2 -- 4 -- --]
```

从 DataFrame 创建图表

```python
import pandas as pd

data = {
    'Year': [2015, 2016, 2017, 2018, 2019],
    'Sales': [200, 250, 300, 350, 400]
}
df = pd.DataFrame(data)

##### 直接从 DataFrame 绘图
df.plot(x='Year', y='Sales', kind='line', title='历年销售额')
plt.show()
```

输出

![](img/image_rsrc9JJ.jpg)

绘制组合掩码

### 章节总结

对于任何使用 Python 进行数值计算的人来说，NumPy 都是一个不可或缺的工具。其高效的数组结构、全面的数学函数以及广播和结构化数组等高级功能，为强大的数据操作和分析奠定了基础。

关键要点：

*   性能与效率：NumPy 的优化实现能够在大型数据集上进行快速计算。

*   多功能性：从基本的数组操作到复杂的线性代数，NumPy 满足广泛的计算需求。

*   集成性：与 Pandas、SciPy 和 Matplotlib 等其他科学库无缝集成，增强了其在数据科学工作流程中的实用性。

*   社区与支持：庞大的社区和广泛的文档使学习和故障排除变得容易。

下一步：

1.  探索 NumPy 官方文档：深入了解特定函数和高级功能。[NumPy 文档](https://numpy.org/doc/)

2.  学习 Pandas：通过掌握 Pandas 来扩展你的数据处理能力，它基于 NumPy 构建用于数据分析。[Pandas 文档](https://pandas.pydata.org/)

3.  实践真实项目：在数据分析、机器学习和科学模拟等项目中应用 NumPy，以巩固你的理解。

4.  参与社区：参与论坛，为开源项目做贡献，并与他人合作以提升你的技能。

掌握 NumPy 就能解锁一套强大的 Python 数值计算工具。无论你是在处理数据、构建模型还是进行科学研究，NumPy 都能提供应对复杂计算挑战所需的效率和灵活性。

## 使用 NumPy 进行统计操作

NumPy 是一个强大的 Python 数值计算库，提供了广泛的统计函数。这些函数旨在通过提供快速高效的方法来计算关键统计指标，从而简化数据分析。从均值和标准差等描述性统计到相关性和协方差等更高级的计算，NumPy 涵盖了所有内容。

### 为什么使用 NumPy 进行统计操作？

1.  速度与效率：NumPy 在数组上操作，利用向量化操作实现快速计算。

2.  多功能性：支持从基本指标到高级分析的广泛统计计算。

3.  集成性：与 Pandas、Matplotlib 和 SciPy 等其他 Python 库无缝协作，进行全面的数据分析。

### NumPy 中的关键统计函数

#### 1. 描述性统计

这些函数总结了数据集的集中趋势、离散程度和分布形状。

##### 均值

计算数组元素的平均值。

函数：`np.mean()`

```python
import numpy as np

data = np.array([10, 20, 30, 40, 50])
print("均值：", np.mean(data))   
###### 输出：30.0
```

##### 中位数

找到排序后数组的中间值。

函数：`np.median()`

```python
print("中位数：", np.median(data))   
###### 输出：30.0
```

##### 众数

NumPy 本身没有 `mode()` 函数，但你可以使用 `scipy.stats` 来实现。

使用 SciPy 的示例：

```python
from scipy import stats

print("众数：", stats.mode(data).mode[0])   
###### 输出取决于数据
```

##### 标准差

衡量数据集的离散程度。

函数：`np.std()`

```python
print("标准差：", np.std(data))   
###### 输出：14.142135623730951
```

##### 方差

标准差的平方。

函数：`np.var()`

```python
print("方差：", np.var(data))   
###### 输出：200.0
```

##### 极差

最大值与最小值之差。

```python
print("极差：", np.ptp(data))   
###### 输出：40
```

#### 2. 求和与计数函数

##### 求和

计算数组元素的总和。

函数：`np.sum()`

```python
print("总和：", np.sum(data))   
###### 输出：150
```

##### 计数

返回数组中的元素数量。

```python
print("计数：", len(data))   
###### 输出：5
```

#### 3. 百分位数与分位数

##### 百分位数

找到低于给定百分比数据的值。

函数：`np.percentile()`

```python
print("第 25 百分位数：", np.percentile(data, 25))   
###### 输出：20.0
print("第 50 百分位数：", np.percentile(data, 50))   
###### 输出：30.0
print("第 75 百分位数：", np.percentile(data, 75))   
###### 输出：40.0
```

##### 分位数

类似于百分位数，但以分数表示。



#### 描述性统计

描述性统计通过描述数据集的主要特征（如集中趋势、离散程度和分布形状）来提供数据摘要。这些统计度量对于在进行进一步分析之前理解数据的潜在结构和模式至关重要。尽管后续章节中已经提及了其中一些概念，但我决定单独添加一章来使概念更加清晰。Python 凭借其强大的库（如 NumPy、Pandas 和 SciPy），提供了高效执行描述性统计的强大工具。

### 描述性统计的关键组成部分

1.  **集中趋势度量：**
    描述数据的中心或典型值。
    常用指标：均值、中位数、众数。

2.  **离散程度度量：**
    表示数据的分布范围或变异性。
    常用指标：方差、标准差、范围、四分位距（IQR）。

3.  **数据分布形状：**
    描述数据的形状或对称性。
    度量指标包括偏度和峰度。

4.  **其他关键指标：**
    百分位数、分位数和频率。

### Python 中用于描述性统计的库

1.  **NumPy：**
    提供快速高效的数组操作。包含计算均值、中位数、方差和标准差的函数。

2.  **Pandas：**
    处理带标签的数据集（DataFrames）。提供内置的统计摘要方法。

3.  **SciPy：**
    执行高级统计操作，如偏度和峰度。

### 使用 NumPy 进行描述性统计

NumPy 提供了用于计算基本描述性统计的高效函数。让我们从使用一个简单的数字数组开始，介绍集中趋势度量。

#### 1.1 集中趋势度量

```python
import numpy as np

data = np.array([10, 20, 30, 40, 50])

##### Mean
print("Mean:", np.mean(data))  # Output: 30.0

##### Median
print("Median:", np.median(data))  # Output: 30.0
```

#### 1.2 离散程度度量

```python
##### Standard Deviation
print("Standard Deviation:", np.std(data))  # Output: 14.14

##### Variance
print("Variance:", np.var(data))  # Output: 200.0

##### Range
print("Range:", np.ptp(data))  # Output: 40
```

#### 1.3 百分位数和分位数

```python
##### 25th and 75th Percentiles
print("25th Percentile:", np.percentile(data, 25))  # Output: 20.0
print("75th Percentile:", np.percentile(data, 75))  # Output: 40.0

##### Function: np.quantile()
print("0.5 Quantile (Median):", np.quantile(data, 0.5))  # Output: 30.0
```

### 使用 Pandas 进行描述性统计

Pandas 简化了对结构化数据集（如 CSV 文件和 DataFrames）的描述性统计。

#### 2.1 使用 `describe()` 进行统计摘要

```python
import pandas as pd

data = pd.Series([10, 20, 30, 40, 50])

##### Summary statistics
print(data.describe())
```

输出：
```
count     5.000000
mean     30.000000
std      15.811388
min      10.000000
25%      20.000000
50%      30.000000
75%      40.000000
max      50.000000
dtype: float64
```

#### 2.2 集中趋势

```python
##### Mean
print("Mean:", data.mean())  # Output: 30.0

##### Median
print("Median:", data.median())  # Output: 30.0

##### Mode
print("Mode:", data.mode())  # Output: 10 (if there's a tie, it returns all modes)
```

#### 2.3 离散程度

```python
##### Variance
print("Variance:", data.var())  # Output: 250.0

##### Standard Deviation
print("Standard Deviation:", data.std())  # Output: 15.81
```

#### 2.4 百分位数

```python
##### Quantiles
print("25th Percentile:", data.quantile(0.25))  # Output: 20.0
print("75th Percentile:", data.quantile(0.75))  # Output: 40.0
```

### 使用 SciPy 进行高级描述性统计

#### 3.1 偏度和峰度

偏度衡量数据分布的对称性，峰度衡量数据分布的“尾部厚度”。

```python
from scipy.stats import skew, kurtosis

data = [10, 20, 30, 40, 50]

##### Skewness
print("Skewness:", skew(data))  # Output: 0.0 (symmetric)

##### Kurtosis
print("Kurtosis:", kurtosis(data))  # Output: -1.3 (platykurtic)
```

### 描述性统计的可视化

描述性统计通常与可视化结合使用，以获得更好的理解。

#### 4.1 直方图

直方图显示数据的分布情况。

```python
import matplotlib.pyplot as plt
```

## 相关性与协方差

#### 相关系数

衡量两个数据集之间的线性关系。

函数：`np.corrcoef()`

```python
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 6, 8, 10])

print("Correlation Coefficient:\n", np.corrcoef(x, y))
##### Output: Correlation matrix
```

#### 协方差

衡量两个数据集方差之间的关系。

函数：`np.cov()`

```python
print("Covariance Matrix:\n", np.cov(x, y))
##### Output: Covariance matrix
```

### 高级统计函数

#### 偏度

衡量数据集的不对称性。

使用 SciPy 的示例：

```python
from scipy.stats import skew

print("Skewness:", skew(data))  # Output depends on the data
```

#### 峰度

衡量数据集的“尾部厚度”。

使用 SciPy 的示例：

```python
from scipy.stats import kurtosis

print("Kurtosis:", kurtosis(data))  # Output depends on the data
```

### 处理多维数组

NumPy 函数通常支持沿多维数组的特定轴进行操作。

```python
matrix = np.array([[10, 20, 30], [40, 50, 60]])

##### Mean along columns
print("Column-wise Mean:", np.mean(matrix, axis=0))  # Output: [25. 35. 45.]

##### Mean along rows
print("Row-wise Mean:", np.mean(matrix, axis=1))  # Output: [20. 50.]
```

### 实际示例

#### 1. 分析数据集

```python
data = np.random.randint(1, 100, size=100)

##### Descriptive statistics
print("Mean:", np.mean(data))
print("Median:", np.median(data))
print("Standard Deviation:", np.std(data))

##### Percentiles
print("90th Percentile:", np.percentile(data, 90))
```

#### 2. 比较两个变量

```python
x = np.random.random(100) * 10
y = x + np.random.normal(0, 1, 100)  # Add noise to x

##### Correlation and covariance
print("Correlation Coefficient:\n", np.corrcoef(x, y))
print("Covariance Matrix:\n", np.cov(x, y))
```

#### 3. 数据转换

```python
data = np.random.random((10, 3))  # 10 rows, 3 columns
standardized = (data - np.mean(data, axis=0)) / np.std(data, axis=0)

print("Original Data:\n", data)
print("Standardized Data:\n", standardized)
```

### 最佳实践与建议

1.  **轴参数：**
    *   对于多维数组，始终指定 `axis` 参数。
    *   使用 `axis=0` 进行列操作，`axis=1` 进行行操作。
    *   在代码中记录你的轴选择。

2.  **库集成：**
    *   使用 Matplotlib/Seaborn 进行统计可视化。
    *   使用 Pandas 进行结构化数据分析。
    *   使用 SciPy 进行高级统计操作。

3.  **数据质量：**
    *   使用掩码数组（`np.ma`）处理缺失值。
    *   对于包含 NaN 值的数据集，考虑使用 Pandas。
    *   在进行统计计算前验证数据类型。

4.  **性能：**
    *   使用向量化操作代替循环。
    *   利用 `np.where()` 进行条件操作。
    *   为大型计算预分配数组。

### 章节总结

在本章中，我们探索了 NumPy 广泛的统计功能。我们涵盖了：

*   核心统计函数，包括均值、中位数、标准差和方差。
*   高级统计操作，如相关性、协方差和百分位数。
*   处理多维数组和特定轴的计算。
*   与其他库（SciPy、Pandas）的集成以扩展功能。
*   高效统计计算的最佳实践。
*   展示实际应用的实用示例。

理解 NumPy 中的这些统计操作为 Python 中的数据分析和科学计算奠定了坚实的基础。其速度、效率和易用性的结合使 NumPy 成为统计计算中不可或缺的工具。



## 相关性与协方差

本章涵盖相关性与协方差，它们是用于检验数据集中变量间关系的统计度量。

*   协方差量化了两个变量如何共同变化。
*   相关性衡量两个变量之间线性关系的强度和方向，并标准化到 -1 到 1 的范围。

Python 凭借 `NumPy`、`Pandas` 和 `SciPy` 等库，提供了强大的工具来高效地计算和分析这些指标。理解和分析相关性与协方差对于数据分析、机器学习和决策过程至关重要。Python 丰富的库使这些计算变得高效且易于实现，使数据科学家和分析师能够更深入地洞察其数据。

### 什么是协方差？

*   **定义：** 协方差衡量两个变量如何共同变化。它指示一个变量的增加是否对应于另一个变量的增加或减少。
*   **数学公式：**
    $$\text{Cov}(X, Y) = \frac{\sum_{i=1}^n (X_i - \bar{X})(Y_i - \bar{Y})}{n - 1}$$
*   **解释：**
    *   正协方差：变量同向增加。
    *   负协方差：一个变量增加而另一个减少。
    *   零协方差：变量之间没有关系。

### 什么是相关性？

**定义：** 相关性衡量两个变量之间线性关系的强度和方向，并标准化到 -1 到 1 的范围。

**数学公式：**
$$\text{Correlation}(X, Y) = \frac{\text{Cov}(X, Y)}{\sigma_X \sigma_Y}$$
其中 `σX` 和 `σY` 分别是 `X` 和 `Y` 的标准差。

**解释：**
*   +1：完全正相关。
*   − 1：完全负相关。
*   0：无线性关系。

### Python 中的协方差与相关性

#### 1. 使用 NumPy

**协方差**

`np.cov()` 函数计算协方差矩阵。

```python
import numpy as np

x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 6, 8, 10])

cov_matrix = np.cov(x, y)
print("Covariance Matrix:\n", cov_matrix)

##### Covariance value
print("Covariance:", cov_matrix[0, 1])  # Output: 5.0
```

**相关性**

`np.corrcoef()` 函数计算相关系数矩阵。

```python
corr_matrix = np.corrcoef(x, y)
print("Correlation Matrix:\n", corr_matrix)

##### Correlation value
print("Correlation:", corr_matrix[0, 1])  # Output: 1.0
```

#### 2. 使用 Pandas

**协方差**

`cov()` 方法计算 DataFrame 的协方差矩阵。

```python
import pandas as pd

data = {'X': [1, 2, 3, 4, 5], 'Y': [2, 4, 6, 8, 10]}
df = pd.DataFrame(data)

cov_matrix = df.cov()
print("Covariance Matrix:\n", cov_matrix)

##### Covariance value
print("Covariance:", cov_matrix.loc['X', 'Y'])  # Output: 5.0
```

**相关性**

`corr()` 方法计算相关系数矩阵。

```python
corr_matrix = df.corr()
print("Correlation Matrix:\n", corr_matrix)

##### Correlation value
print("Correlation:", corr_matrix.loc['X', 'Y'])  # Output: 1.0
```

#### 3. 使用 SciPy

`SciPy` 提供了直接计算相关系数的函数。

**皮尔逊相关性**

`pearsonr()` 函数计算皮尔逊相关系数。

```python
from scipy.stats import pearsonr

corr, _ = pearsonr(x, y)
print("Pearson Correlation:", corr)  # Output: 1.0
```

**斯皮尔曼相关性**

`spearmanr()` 函数计算斯皮尔曼等级相关系数。

```python
from scipy.stats import spearmanr

corr, _ = spearmanr(x, y)
print("Spearman Correlation:", corr)  # Output: 1.0
```

**肯德尔 Tau 相关性**

`kendalltau()` 函数计算肯德尔 Tau 相关系数。

```python
from scipy.stats import kendalltau

corr, _ = kendalltau(x, y)
print("Kendall Tau Correlation:", corr)  # Output: 1.0
```

### 协方差与相关性的可视化

可视化变量之间的关系有助于解释相关性和协方差。

#### 1. 散点图

散点图可视化两个变量之间的关系。

```python
import matplotlib.pyplot as plt

plt.scatter(x, y)
plt.title("Scatter Plot")
plt.xlabel("X")
plt.ylabel("Y")
plt.show()
```

#### 2. 热力图

热力图可以可视化协方差或相关系数矩阵。

```python
import seaborn as sns

##### Correlation matrix heatmap
sns.heatmap(df.corr(), annot=True, cmap='coolwarm')
plt.title("Correlation Heatmap")
plt.show()
```

输出如下所示，显示了 `X` 和 `Y` 变量之间的相关性为 1，这表明相关性非常高。在这种情况下，`Y` 变量通过关系 `y = x * 2` 与 `X` 变量相关。

![相关性热力图可视化](img/image_rsrc9JK.jpg)

### 相关性与协方差的用例

*   **股票市场分析：**
    *   分析股票价格之间的相关性以识别相似趋势。
    *   使用协方差衡量股票收益率的共同变动。
*   **机器学习中的特征选择：**
    *   识别高度相关的特征以避免多重共线性。
*   **风险管理：**
    *   通过分析资产收益率之间的相关性进行投资组合分散化。
*   **社会科学与心理学：**
    *   研究变量之间的关系，例如年龄与收入，或教育与工作满意度。

### 关键要点

*   **协方差：**
    *   衡量两个变量如何共同变化，但未标准化。可以是正数、负数或零。
*   **相关性：**
    *   线性关系的标准化度量，范围在 -1 到 1 之间。
    *   比协方差更容易解释和比较。
*   **Python 工具：**
    *   使用 `NumPy` 进行高效的数值计算。
    *   使用 `Pandas` 处理带标签的数据集。
    *   使用 `SciPy` 进行高级统计度量。
*   **可视化：**



散点图和热力图提供了直观的方式来解读变量间的关系。

### 章节总结

本章探讨了相关性和协方差，这是分析变量间关系的基本统计概念。涵盖的要点包括：

*   协方差和相关性的定义及数学公式
*   使用 `NumPy`、`Pandas` 和 `SciPy` 库在 Python 中的实现
*   各种相关性类型（皮尔逊、斯皮尔曼、肯德尔 Tau）
*   使用 `Matplotlib` 和 `Seaborn` 的可视化技术
*   在金融、机器学习和社会科学等领域的实际应用
*   相关系数和协方差值的解读指南

理解这些概念及其实现，有助于在各个领域进行有效的数据分析和明智的决策。

#### 假设检验

### 什么是假设检验？

假设检验是一种基于样本数据对总体进行推断的统计框架。你从一个原假设（`H0`）开始——通常陈述“无差异”或“无效应”——以及一个与之矛盾的备择假设（`Ha` 或 `H1`）。你收集数据，计算检验统计量，并确定在 `H0` 为真的情况下，观察到至少与你的数据一样极端的结果的概率（`p 值`）。如果这个概率足够低（低于 `α`，通常为 0.05），你就拒绝 `H0`。

### 关键概念与术语

#### 原假设与备择假设

*   `H0`：现状或“无差异”假设。
*   `H1` 或 `Ha`：表示存在差异或效应。

#### 显著性水平（`α`）

拒绝 `H0` 的概率阈值（犯第一类错误的风险）。通常为 0.05。

#### P 值

在 `H0` 为真的情况下，观察到至少与当前数据一样极端的数据的概率。如果 `p < α`，则拒绝 `H0`。

#### 检验统计量

一个标准化值（例如 `z`、`t`、`F`、`χ2`），根据样本数据计算得出，并与 `H0` 下的已知分布进行比较。

#### 第一类错误与第二类错误

*   第一类错误（`α`）：当 `H0` 实际为真时拒绝它。（假阳性）
*   第二类错误（`β`）：当 `H1` 为真时未能拒绝 `H0`。（假阴性）

### 假设检验的一般步骤

*   建立假设：定义 `H0` 和 `H1`。
*   选择 `α`：典型选择：0.05、0.01。
*   收集数据：确保数据具有代表性。
*   检查假设：正态性、方差齐性、独立性等。
*   选择检验方法：参数检验 vs. 非参数检验，单样本 vs. 双样本等。
*   计算检验统计量和 P 值：根据你的样本数据。
*   决策：如果 `p < α`，拒绝 `H0`；否则不拒绝 `H1`。
*   解释：在你的问题背景下进行解释。

### 常见的假设检验

#### Z 检验（单样本）

**何时使用**

*   样本量大（`n ≥ 30`）且总体标准差 `σ` 已知。
*   假设数据服从正态分布，或样本量足够大（中心极限定理）。

**假设**

`H0 : μ = μ0` vs. `H1 : μ ≠ μ0`

**Python 实现**

```python
import numpy as np
from scipy.stats import norm  # 用于标准正态分布

#### 示例场景
##### 已知总体标准差 (sigma=10)，假设均值 = 100
np.random.seed(42)
sample = np.random.normal(loc=102, scale=10, size=50)  # 样本数据
mu_0 = 100
sigma = 10
n = len(sample)
sample_mean = np.mean(sample)

##### 计算 Z 分数
z_score = (sample_mean - mu_0) / (sigma / np.sqrt(n))

##### 双尾 p 值
p_value = 2 * (1 - norm.cdf(abs(z_score)))
alpha = 0.05

##### 显示计算值以及决策。
print(f"Sample Mean: {sample_mean:.2f}")
print(f"Z-Score: {z_score:.2f}")
print(f"P-Value: {p_value:.4f}")

if p_value < alpha:
    print("Reject the null hypothesis.")
else:
    print("Fail to reject the null hypothesis.")
```

#### 理解 Z 分数 Python 实现

此代码对从正态分布中抽取的样本执行假设检验。目标是确定样本均值是否与假设的总体均值存在显著差异。以下是逐步解释：

*   步骤 1：从均值为 102、标准差为 10 的正态分布中生成样本数据（50 个观测值）。
*   步骤 2：定义原假设（`H0`），即总体均值为 100。
*   步骤 3：计算样本均值和标准差。
*   步骤 4：使用公式计算 Z 分数：$Z = \frac{\bar{x} - \mu_0}{\frac{\sigma}{\sqrt{n}}}$。
*   步骤 5：使用标准正态分布（`norm.cdf`）计算双尾 p 值。
*   步骤 6：将 p 值与显著性水平（`α = 0.05`）进行比较并做出决策。

#### T 检验

当总体标准差未知时使用 T 检验。它们通常假设样本数据服从正态分布（尤其是对于小 `𝑛`）。

##### 单样本 T 检验

**何时使用**

*   一组数据，总体标准差未知，想要将组均值与已知或假设的均值进行比较。

**假设**

`H0 : μ = μ0` vs. `H1 : μ ≠ μ0`

**Python 实现**

```python
import numpy as np
from scipy.stats import ttest_1samp

np.random.seed(42)
scores = np.random.normal(loc=72, scale=5, size=30)  # 样本数据
pop_mean = 70

t_stat, p_value = ttest_1samp(scores, pop_mean)
alpha = 0.05

print(f"T-Statistic: {t_stat:.2f}")
print(f"P-Value: {p_value:.4f}")

if p_value < alpha:
    print("Reject the null hypothesis.")
else:
    print("Fail to reject the null hypothesis.")
```

##### 双样本（独立）T 检验

**何时使用**

*   比较两个独立组的均值。
*   假设每组数据服从正态分布，并且你可以根据额外的检验（例如 Levene 检验）选择方差相等或不相等。

**假设**

`H0 : μ1 = μ2` vs. `H1 : μ1 ≠ μ2`

**Python 实现**

```python
import numpy as np
from scipy.stats import ttest_ind

np.random.seed(42)
groupA = np.random.normal(loc=85, scale=5, size=40)
groupB = np.random.normal(loc=88, scale=5, size=40)

t_stat, p_value = ttest_ind(groupA, groupB, equal_var=True)
alpha = 0.05

print(f"T-Statistic: {t_stat:.2f}")
print(f"P-Value: {p_value:.4f}")

if p_value < alpha:
    print("Reject the null hypothesis (means are different).")
else:
    print("Fail to reject the null hypothesis (no significant difference).")
```

注意：如果你怀疑方差不相等，请使用 `equal_var=False`。

##### 配对 T 检验（相关样本）

**何时使用**

*   比较两个相关组的均值（例如，同一受试者的前后测量）。

**假设**

`H0 : μD = 0` vs. `H1 : μD ≠ 0`

其中 `μD` 是差值的均值。

**Python 实现**

```python
import numpy as np
from scipy.stats import ttest_rel

np.random.seed(42)
before = np.random.normal(loc=200, scale=10, size=30)
after = before - np.random.normal(loc=5, scale=2, size=30)  # 体重减轻

t_stat, p_value = ttest_rel(before, after)
alpha = 0.05

print(f"T-Statistic: {t_stat:.2f}")
print(f"P-Value: {p_value:.4f}")

if p_value < alpha:
    print("Reject the null hypothesis (means differ).")
else:
    print("Fail to reject the null hypothesis.")
```

#### 方差分析（ANOVA）

**何时使用**

*   比较三个或更多独立组的均值。
*   假设各组数据服从正态分布且方差齐性。

**假设**

`H0 : μ1 = μ2 = μ3 = ...` vs `H1: 至少有一个均值不同`

**Python 实现（单因素方差分析）**

```python
import numpy as np
from scipy.stats import f_oneway

np.random.seed(42)
methodA = np.random.normal(loc=70, scale=5, size=30)
methodB = np.random.normal(loc=75, scale=5, size=30)
methodC = np.random.normal(loc=78, scale=5, size=30)

f_stat, p_value = f_oneway(methodA, methodB, methodC)
alpha = 0.05

print(f"F-Statistic: {f_stat:.2f}")
print(f"P-Value: {p_value:.4f}")

if p_value < alpha:
    print("Reject the null hypothesis (at least one mean is different).")
else:
    print("Fail to reject the null hypothesis.")
```

##### 事后检验（Tukey HSD）

如果方差分析结果显著，你通常会运行事后检验，如 Tukey HSD，以查看哪些组之间存在差异。

**Python 实现**

```python
import pandas as pd
import numpy as np
```




from statsmodels.stats.multicomp import pairwise_tukeyhsd

np.random.seed(42)

scores_A = np.random.normal(loc=70, scale=5, size=30)

scores_B = np.random.normal(loc=75, scale=5, size=30)

scores_C = np.random.normal(loc=78, scale=5, size=30)

###### 合并数据

all_scores = np.concatenate([scores_A, scores_B, scores_C])

labels = np.array(['A']*30 + ['B']*30 + ['C']*30)

tukey_result =

    pairwise_tukeyhsd(endog=all_scores, groups=labels, alpha=0.05)

print(tukey_result)

#### 卡方检验

何时使用

*   分类数据（计数/频率）。

*   独立性检验：两个分类变量是否相关？

*   拟合优度检验：观测分布是否与预期分布匹配？

假设（独立性检验）

*   H0：变量 A 与变量 B 相互独立

*   H1：它们不独立（存在依赖关系）

Python 实现（独立性检验）

import numpy as np

from scipy.stats import chi2_contingency

##### 观测列联表

observed = np.array([

    [20, 25, 15],

    [18, 22, 20],

    [25, 20, 15]

])

chi2, p_value, dof, expected = chi2_contingency(observed)

alpha = 0.05

print(f"卡方统计量: {chi2:.2f}")

print(f"P 值: {p_value:.4f}")

print(f"自由度: {dof}")

print("期望频数:\n", expected)

if p_value < alpha:

    print("拒绝原假设（变量不独立）。")

else:

    print("未能拒绝原假设（变量独立）。")

#### 非参数检验

与参数检验相比，非参数检验对底层数据分布的假设更少。主要特点：

*   不要求数据服从正态分布

*   通常基于秩次而非实际数值

*   通常比参数检验更稳健，但功效较低

*   适用于有序数据或正态性假设不成立的情况

##### 曼-惠特尼 U 检验

等效于：两独立样本 t 检验（非参数版本）。

何时使用

*   两个独立组，不一定服从正态分布。

假设

H0：两组分布相同 vs. H1：它们在中位数或整体分布上存在差异

Python 实现

import numpy as np

from scipy.stats import mannwhitneyu

np.random.seed(42)

groupA = np.random.randint(50, 100, 30)

groupB = np.random.randint(60, 110, 30)

stat, p_value = mannwhitneyu(groupA, groupB, alternative='two-sided')

alpha = 0.05

print(f"曼-惠特尼 U 统计量: {stat}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝原假设（分布不同）。")

else:

    print("未能拒绝原假设。")

##### 威尔科克森符号秩检验

等效于：配对 t 检验（非参数版本）。

何时使用

*   两个相关样本（例如，前后测量），但不假设分布为正态。

假设

H0：中位数差值 = 0 vs. H1：中位数差值 ≠ 0

Python 实现

import numpy as np

from scipy.stats import wilcoxon

np.random.seed(42)

before = np.random.normal(loc=120, scale=5, size=20)

after = before - np.random.normal(loc=3, scale=2, size=20)  

###### 存在一些差异

stat, p_value = wilcoxon(before, after)

alpha = 0.05

print(f"威尔科克森统计量: {stat}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝原假设（中位数不同）。")

else:

    print("未能拒绝原假设。")

##### 克鲁斯卡尔-沃利斯检验

等效于：单因素方差分析（非参数版本）。

何时使用

*   比较 3 个或以上独立组，无需正态性假设。

假设

*   H0：所有组分布具有相同的中位数

*   H1：至少有一个组的中位数不同

Python 实现

import numpy as np

from scipy.stats import kruskal

np.random.seed(42)

groupA = np.random.randint(60, 80, 30)

groupB = np.random.randint(70, 90, 30)

groupC = np.random.randint(65, 85, 30)

stat, p_value = kruskal(groupA, groupB, groupC)

alpha = 0.05

print(f"克鲁斯卡尔-沃利斯统计量: {stat:.2f}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝原假设（至少有一个中位数不同）。")

else:

    print("未能拒绝原假设。")

##### 弗里德曼检验

等效于：重复测量方差分析（非参数版本）。

何时使用

*   3 个或以上相关组（例如，同一受试者接受多种处理），无需正态性假设。

假设

*   H0：所有处理分布具有相同的中位数

*   H1：至少有一个处理的中位数不同

Python 实现

import numpy as np

from scipy.stats import friedmanchisquare

np.random.seed(42)

###### 对同一受试者进行重复测量

treatment1 = np.random.normal(loc=10, scale=1.5, size=10)

treatment2 = np.random.normal(loc=11, scale=1.5, size=10)

treatment3 = np.random.normal(loc=12, scale=1.5, size=10)

stat, p_value = friedmanchisquare(treatment1, treatment2, treatment3)

alpha = 0.05

print(f"弗里德曼统计量: {stat:.2f}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝原假设（至少有一个中位数不同）。")

else:

    print("未能拒绝原假设。")

### 其他常用检验

#### 夏皮罗-威尔克检验（正态性）

用于检查数据是否来自正态分布。

假设

*   H0：数据服从正态分布

*   H1：数据不服从正态分布

Python 实现

import numpy as np

from scipy.stats import shapiro

np.random.seed(42)

data = np.random.normal(loc=50, scale=5, size=50)

stat, p_value = shapiro(data)

alpha = 0.05

print(f"夏皮罗-威尔克统计量: {stat:.2f}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝 H0（数据不服从正态分布）。")

else:

    print("未能拒绝 H0（数据服从正态分布）。")

#### 莱文方差齐性检验

检查各组方差是否相等（这是方差分析、等方差双样本 t 检验等的假设）。

假设

H0：σ1² = σ2² = ... vs. H1：至少有一个方差不同

Python 实现

import numpy as np

from scipy.stats import levene

np.random.seed(42)

groupA = np.random.normal(60, 5, size=30)

groupB = np.random.normal(65, 5, size=30)

groupC = np.random.normal(70, 5, size=30)

stat, p_value = levene(groupA, groupB, groupC)

alpha = 0.05

print(f"莱文统计量: {stat:.2f}")

print(f"P 值: {p_value:.4f}")

if p_value < alpha:

    print("拒绝 H0（方差不相等）。")

else:

    print("未能拒绝 H0（方差相等）。")

### 章节总结

假设检验是统计分析的核心。通过选择合适的检验方法（参数检验 vs. 非参数检验，单样本 vs. 双样本等），确保满足假设条件（正态性、方差齐性、独立性），并在你的显著性水平下解释 p 值，你可以对数据得出有效的结论。

*   Z 检验：已知总体标准差，大样本量。

*   T 检验：未知总体标准差（单样本、两独立样本、配对）。

*   方差分析：比较 3 个或以上组均值（单因素或重复测量）。

*   卡方检验：分类数据（独立性、拟合优度）。

*   非参数检验：当正态性或其他假设不满足时，使用曼-惠特尼 U 检验、威尔科克森检验、克鲁斯卡尔-沃利斯检验、弗里德曼检验。

*   检查假设：夏皮罗-威尔克检验（正态性）、莱文检验（方差齐性）。

借助 NumPy、SciPy、pandas 和 statsmodels 等 Python 库，一旦理解了基本概念，实现这些检验就非常直接。

## 假设检验练习

### 1\. 单样本 t 检验

你有一组样本数据（例如，身高、体重、考试分数），你想检查这组样本的均值是否与假设的总体均值（μ0）不同。

*   原假设：样本的真实均值等于μ0

*   备择假设：样本的真实均值与μ0 不同（双侧检验）。

*   示例用例：检查一组人的平均体重是否与已知的总体平均体重有显著差异。




### 2. 双样本 t 检验（独立样本）

比较两个独立组的均值（例如，两个不同总体）。

*   原假设：两个总体的均值相等。
*   备择假设：两个总体的均值不同（双侧检验）。
*   假设条件：两组独立，数据近似正态分布，方差相等或不等（取决于你设定的参数）。
*   示例用例：比较使用两种不同教学方法教授的学生的考试成绩。

### 3. 配对 t 检验（相关样本）

比较来自同一受试者的两组相关测量值（例如，前后测量值）。

*   原假设：配对测量值之间的平均差值为零。
*   备择假设：配对测量值之间的平均差值不为零。
*   示例用例：通过测量每个个体的前后分数，检查培训计划是否显著改变了员工生产力。

### 4. 单因素方差分析

检验三个或更多独立组的均值之间是否存在显著差异。

*   原假设：所有组的均值相同。
*   备择假设：至少有一个组的均值不同。
*   示例用例：比较三所不同学校的平均考试成绩。

### 5. 卡方独立性检验

通过分析列联表中的频率，确定两个分类变量是独立的还是相关的。

*   原假设：两个分类变量是独立的（无关系）。
*   备择假设：分类变量之间存在关系（依赖性）。
*   示例用例：检查对某种产品的偏好是否与性别（男性 vs. 女性）无关。

### 6. Wilcoxon 符号秩检验

配对 t 检验的非参数替代方法，当配对数据可能不服从正态分布时使用。

*   原假设：配对样本差值的中位数为零。
*   备择假设：差值的中位数不为零。
*   示例用例：评估膳食补充剂对个体使用前后血压的影响，其中无法假设正态性。

### 7. Mann-Whitney U 检验

独立双样本 t 检验的非参数替代方法，当数据不服从正态分布或样本量较小时很有用。

*   原假设：两个分布相同（中位数无差异）。
*   备择假设：两个分布在位置上不同（中位数不同）。
*   示例用例：比较两个品牌的客户满意度（在序数尺度上）。

### 8. Shapiro-Wilk 检验（正态性检验）

检查数据集是否可能来自正态分布。

*   原假设：数据来自正态分布。
*   备择假设：数据不来自正态分布。
*   示例用例：在运行 t 检验或方差分析等参数检验之前，你可能需要检查数据是否正态分布。

### 9. Kolmogorov-Smirnov (K-S) 检验

将样本分布与理论分布进行比较（单样本 K-S 检验），或比较两个样本分布（双样本 K-S 检验）。

*   原假设（单样本 K-S）：样本数据来自指定的分布（例如，`N(μ,σ)`）。
*   备择假设：样本数据不来自该分布。
*   示例用例：检查你的实验数据是否与理论模型分布匹配。

### 10. Pearson 相关系数检验

检验两个连续变量之间的线性相关性。

*   原假设：不存在线性相关性（相关系数 = 0）。
*   备择假设：存在非零的线性相关性。
*   示例用例：分析学习时间与考试成绩之间的关系。

#### 线性回归

线性回归是最基础且应用最广泛的机器学习技术之一。它假设因变量（通常称为目标或结果）与一个或多个自变量（特征或预测变量）之间存在线性关系。通过将线性模型拟合到数据，你可以了解预测变量的变化如何影响目标，在新数据上进行预测，并洞察潜在的关系。

在本章中，我们将探讨线性回归的核心概念、其背后的数学原理，以及如何使用 NumPy、pandas 和 scikit-learn 等库在 Python 中实现和评估线性回归模型。我们还将讨论诊断检查以及构建稳健、可解释模型的最佳实践。

### 什么是线性回归？

线性回归试图通过将线性方程拟合到观测数据来建模变量之间的关系。最简单的形式是简单线性回归，我们对单个预测变量 `X` 和单个响应 `y` 进行建模：

`y = β0 + β1X + ϵ`

*   `y`：因变量（响应）
*   `X`：自变量（预测变量）
*   `β0`：截距项
*   `β1`：斜率系数
*   `ϵ`：误差项

当将其扩展到多个预测变量 `X1, X2, …, Xn` 时，就变成了多元线性回归：

`y = β0 + β1X1 + β2X2 + ⋯ + βnXn + ϵ`

目标是找到使预测值 `ŷ` 与实际值 `y` 之间差异最小化的 β 系数值。

### 数学基础

估计线性回归系数最常用的方法是普通最小二乘法。OLS 找到使残差平方和最小的参数集 `β`：

$$\mathrm{SSR} = \sum_{i=1}^{m} (y_i - \hat{y}_i)²$$

其中：

*   `m` 是观测值的数量。
*   `yi` 是第 i 个数据点的实际观测值。
*   `ŷ` 是第 i 个数据点的预测值。

用向量形式表示，如果我们有一个设计矩阵 `X`（包括一列用于截距的 1）和一个响应向量 `y`，则 OLS 解由下式给出：

`β̂ = (X^T X)^(-1) X^T y`

这种闭式解使得线性回归在计算上高效且相对容易实现。

### 为线性回归准备数据

在拟合线性模型之前，你必须确保数据干净且结构良好。步骤通常包括：

#### 1. 数据清洗：

处理缺失值、删除重复项并确保数据类型正确。

#### 2. 特征选择与工程：

识别相关的预测变量，创建有意义的特征，并在关系非线性时考虑进行转换。

#### 3. 训练-测试集划分：

将数据集划分为训练集（用于拟合模型）和测试集（用于评估泛化能力）。常见的划分比例是 80/20。

#### 4. 缩放/归一化（可选）：

线性回归并不严格要求特征缩放，但缩放可以提高数值稳定性，并有助于扩展线性回归的模型，例如正则化模型。

### 在 Python 中实现简单线性回归

让我们用 NumPy 演示一个基本的线性回归。

示例场景：根据单个预测变量 `X` 预测 `y`。

```python
import numpy as np

##### 假设我们有一些数据：
X = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 5, 4, 5])

##### 将 X 重塑为二维数组以进行矩阵运算
X = X.reshape(-1, 1)

##### 在 X 中添加一列 1 用于截距
X_bias = np.hstack([np.ones((X.shape[0], 1)), X])

##### 使用 OLS 公式计算 beta：(X^T X)^(-1) X^T y
beta = np.linalg.inv(X_bias.T @ X_bias) @ X_bias.T @ y

##### beta[0] 是截距，beta[1] 是斜率
print("Intercept:", beta[0])
print("Slope:", beta[1])

##### 进行预测
y_pred = X_bias @ beta
print("Predictions:", y_pred)
```

这种方法展示了 OLS 背后的数学原理，但在实践中，我们依赖 scikit-learn 等库以获得便利性和额外功能。

### 使用 scikit-learn 进行线性回归

scikit-learn 库提供了一个简单的接口来拟合线性模型。以下是操作方法：

示例：

```python
import numpy as np
```



##### 线性回归基础

### 简单线性回归

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

##### Dummy dataset
X = np.array([[1], [2], [3], [4], [5]])
y = np.array([2, 4, 5, 4, 5])

##### Split into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

##### Initialize and fit the model
model = LinearRegression()
model.fit(X_train, y_train)

##### Extract coefficients
intercept = model.intercept_
slope = model.coef_[0]
print("Intercept:", intercept)
print("Slope:", slope)

##### Predictions
y_pred = model.predict(X_test)
print("Predictions on test set:", y_pred)

##### Performance evaluation (e.g., R² score)
r2 = model.score(X_test, y_test)
print("R² score on test set:", r2)
```

**关键点：**

- `LinearRegression` 自动处理截距项。
- 使用 `model.coef_` 和 `model.intercept_` 访问参数。
- `model.score()` 返回 R²（决定系数），衡量回归线对数据的拟合程度。

### 多元线性回归

对于多个预测变量，过程类似。假设你有特征 `X1`, `X2`, ...`Xn`。

```python
import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split

##### Example dataset with multiple features
data = pd.DataFrame({
    'X1': [1, 2, 3, 4, 5],
    'X2': [2, 3, 1, 5, 4],
    'y':  [3, 5, 4, 7, 6]
})

X = data[['X1', 'X2']]
y = data['y']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

model = LinearRegression()
model.fit(X_train, y_train)

print("Intercept:", model.intercept_)
print("Coefficients:", model.coef_)
print("R² on test set:", model.score(X_test, y_test))
```

`model.coef_` 现在返回一个系数数组，每个预测变量一个，描述在其他预测变量保持不变的情况下，该预测变量与响应变量之间的关系。

### 模型评估指标

- **R²（决定系数）**：表示因变量的方差中有多少可以由模型解释。越高越好。
- **均方误差（MSE）**：预测值与实际值之间差值的平方的平均值。越低越好。
- **均方根误差（RMSE）**：MSE 的平方根，有助于以与目标变量相同的单位解释误差。
- **平均绝对误差（MAE）**：预测值与实际值之间绝对差值的平均值。

使用 `scikit-learn` 指标的示例：

```python
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score

y_pred = model.predict(X_test)
mse = mean_squared_error(y_test, y_pred)
mae = mean_absolute_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print("MSE:", mse)
print("MAE:", mae)
print("R²:", r2)
```

### 假设与诊断

线性回归对数据做出几个假设：

- **线性**：预测变量与响应之间的关系是线性的。
- **误差独立性**：残差（误差）是独立的。
- **同方差性**：残差具有恒定的方差。
- **误差正态性**：残差呈正态分布。
- **无多重共线性**：预测变量之间没有高度相关性。

#### 诊断检查：

- **残差图**：绘制残差与预测值的图，以检查模式或非线性。
- **Q-Q 图**：检查残差的正态性。
- **方差膨胀因子（VIF）**：量化预测变量之间的多重共线性。

如果假设被违反，考虑：

- 变量转换。
- 对非线性使用多项式项。
- 如果多重共线性是一个问题，采用正则化方法（Ridge, Lasso）。

### 正则化

虽然普通的线性回归在特征过多时可能会过拟合，但像 Ridge 和 Lasso 这样的正则化方法会在回归中添加一个惩罚项，收缩系数并可能提高泛化能力。

- **Ridge 回归**：添加 `λ∑jβj²` 惩罚。
- **Lasso 回归**：添加 `λ∑j|βj|` 惩罚，可能将一些系数驱动为零，从而进行特征选择。

示例（`scikit-learn` 中的 Ridge）：

```python
from sklearn.linear_model import Ridge

ridge_model = Ridge(alpha=1.0)
ridge_model.fit(X_train, y_train)
print("Ridge Coefficients:", ridge_model.coef_)
```

### 最佳实践

- **探索性数据分析（EDA）**：在建模之前理解关系、分布和相关性。
- **特征工程**：如果关系不是严格线性的，考虑转换（对数、多项式）或交互项。
- **交叉验证**：使用 k 折交叉验证等技术来更好地评估模型性能并减少过拟合。
- **复杂模型的正则化**：如果你有很多特征，考虑使用 Ridge 或 Lasso 来防止过拟合。
- **解释性**：线性回归模型是可解释的——系数告诉你当其他变量保持不变时，预测变量每变化一个单位，响应变量会变化多少。将其用于洞察，而不仅仅是预测。

### 章节总结

在本章中，我们涵盖了线性回归的基础知识，包括：

- 数学基础和普通最小二乘法（OLS）方法
- 数据准备技术和特征工程
- 使用 NumPy 和`scikit-learn`的实现
- 多元线性回归及其应用
- 模型评估指标（R², MSE, RMSE, MAE）
- 关键假设和诊断检查
- 正则化技术（Ridge 和 Lasso）
- 构建有效回归模型的最佳实践

线性回归仍然是统计建模和机器学习的基石，既提供预测能力，又提供变量之间关系的可解释洞察。

## 项目：医疗费用预测

### 项目定义

### 目标

**目标**：使用个人的人口统计特征预测其医疗保险费用（`charges`）。

**现实应用**：保险公司可以根据健康因素和风险属性为客户估算保费，而个人可以了解个人因素（例如吸烟、BMI、年龄）如何影响保险成本。

**方法**：由于目标是确定多个因素（特征）与成本（目标）之间的关系，这将是一个监督学习问题。我们将应用多元线性回归。

#### 数据集

数据集 1 包含：

- `age`：主要受益人的年龄。
- `sex`：受益人的性别（男性/女性）。
- `bmi`：身体质量指数。
- `children`：保险覆盖的子女/受抚养人数量。
- `smoker`：吸烟行为（是/否）。
- `region`：受益人在美国的居住地区（东北部、东南部、西南部、西北部）。
- `charges`：健康保险计费的个人医疗费用。

### 数据收集与加载

假设你已经下载了 CSV 文件（`insurance.csv`）：

```python
import pandas as pd

##### Load the dataset
data = pd.read_csv("insurance.csv")

##### First few rows
data.head()
```

### 探索性数据分析（EDA）

#### 数据概览

```python
data.info()
data.describe()
```

- `data.info()`：提供数据类型和缺失值的信息。
- `data.describe()`：数值列的快速统计信息（均值、标准差、最小值、最大值等）。

#### 检查缺失值

```python
data.isnull().sum()
```

通常，此数据集没有缺失值。

#### 目标（费用）的分布

```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(8, 5))
sns.histplot(data['charges'], kde=True)
plt.title('Distribution of Insurance Charges')
plt.show()
```

输出：

![](img/image_rsrc9JM.jpg)

**目标分布**

医疗费用通常呈右偏分布，反映出一些个体的费用非常高。



### 数据预处理

#### 编码分类变量

*   `sex` 和 `smoker` 是二元变量（`male`/`female`，`yes`/`no`）。
*   `region` 有四个类别（名义变量）。

```python
##### 1. 使用 map 编码 'sex' 和 'smoker'
data['sex'] = data['sex'].map({'male': 1, 'female': 0})
data['smoker'] = data['smoker'].map({'yes': 1, 'no': 0})
data.drop(['region'], axis=1, inplace=True)

##### 2. 对 'region' 进行独热编码
data = pd.get_dummies(data, columns=['region'], drop_first=True)
data.head()
```

结果如下：

*   `sex`：1 代表男性，0 代表女性
*   `smoker`：1 代表吸烟者，0 代表非吸烟者
*   `region_northwest`、`region_southeast`、`region_southwest`（假设 `region_northeast` 已被删除）。

#### 特征与目标变量分离

```python
X = data.drop('charges', axis=1)
y = data['charges']
```

#### 相关性分析

```python
corr_matrix = data.corr()
plt.figure(figsize=(8, 6))
sns.heatmap(corr_matrix, annot=True, cmap="YlGnBu")
plt.title('相关性热力图')
plt.show()
```

`Smoker`、`age` 和 `BMI` 通常与 `charges` 表现出强相关性。

输出：

![](img/image_rsrc9JN.jpg)

相关性热力图

### 数据划分

将数据划分为训练集和测试集（例如，80% 训练，20% 测试）：

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)
```

### 模型构建：多元线性回归

#### 创建并训练模型

```python
from sklearn.linear_model import LinearRegression

##### 初始化模型
lr_model = LinearRegression()

##### 将模型拟合到训练数据
lr_model.fit(X_train, y_train)
```

#### 模型系数与截距

```python
coefficients = pd.DataFrame({
    'Feature': X_train.columns,
    'Coefficient': lr_model.coef_
})
intercept = lr_model.intercept_
coefficients, intercept
```

这展示了每个特征如何影响预测的保险费用。

### 模型评估

##### 在测试集上进行预测

```python
y_pred = lr_model.predict(X_test)
```

#### 性能指标

使用 R-squared 和 RMSE 作为主要指标：

```python
from sklearn.metrics import r2_score, mean_squared_error
import numpy as np

r2 = r2_score(y_test, y_pred)
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
print("R-squared:", r2)
print("RMSE:", rmse)
```

#### 残差分析

```python
residuals = y_test - y_pred
plt.figure(figsize=(8,5))
sns.scatterplot(x=y_pred, y=residuals)
plt.axhline(y=0, color='red', linestyle='--')
plt.title('残差图')
plt.xlabel('预测费用')
plt.ylabel('残差')
plt.show()
```

理想情况下，残差应随机分布在零附近。

### 结果解释

*   **系数**：正系数意味着随着特征值的增加，保险费用也随之增加。
*   **模型性能**：该数据集的 R-squared 通常在 0.70–0.85 之间，表明模型对方差有合理的解释能力。RMSE 通常在数千的量级，这与费用的数值范围有关。
*   **潜在改进**：可以添加多项式项或交互项（例如 `smoker * bmi`），或者尝试正则化方法（`Ridge`、`Lasso`）。

### 结论

*   **要点总结**：多元线性回归简单且易于解释。吸烟状况、BMI 和年龄通常是预测保险成本的强预测因子。
*   **实际应用**：保险公司可能会将此类模型整合到保费定价中。用户可以了解个人选择或健康因素如何影响成本。

### 章节总结

*   **项目概述**：构建了一个多元线性回归模型，基于人口统计和健康因素预测医疗保险成本。
*   **数据处理**：通过二元编码和独热编码处理分类变量，确保所有特征均为数值型。
*   **模型开发**：使用 `scikit-learn` 实现并训练了线性回归模型，获得了可解释的特征重要性结果。
*   **主要发现**：展示了吸烟状况、年龄和 BMI 等因素如何显著影响保险费用，并通过 R-squared 和 RMSE 指标验证了模型性能。
*   **商业价值**：为保险公司（风险评估）和个人（理解成本因素）提供了洞察。

---

## 多项式回归

### 引言

在机器学习和统计建模领域，多项式回归是线性回归的一个强大扩展。线性回归将直线拟合到数据，而多项式回归允许拟合曲线，从而捕捉自变量和因变量之间更复杂的关系。这种灵活性使其在数据呈现非线性模式时非常宝贵。

在本章中，我们将涵盖多项式回归的各个方面，探讨其理论基础、在 Python 中的实际实现以及现实世界的应用。无论您是数据爱好者、机器学习从业者还是好奇的学习者，本文旨在为您提供知识和工具，以便在项目中有效地应用多项式回归。

### 理解多项式回归

#### 什么是多项式回归？

多项式回归是一种回归分析类型，其中自变量 `x` 和因变量 `y` 之间的关系被建模为 n 次多项式。与将关系建模为直线的线性回归不同，多项式回归可以捕捉曲率，从而能够拟合更广泛的数据模式。

多项式回归模型的一般形式为：

`y = β0 + β1x1 + β2x2 + ⋯ + βnxn + ϵ`

其中：

*   `y` 是因变量。
*   `x` 是自变量。
*   `β0, β1, …, βn` 是系数。
*   `ϵ` 是误差项。

#### 多项式回归与线性回归

虽然线性回归假设自变量和因变量之间存在线性关系，但多项式回归通过引入自变量的高次项来允许非线性关系。

##### 线性回归模型：

`y = β0 + β1x + ϵ`

##### 多项式回归模型（2 次）：

`y = β0 + β1x + β2x2 + ϵ`

##### 关键区别：

*   **灵活性**：多项式回归可以建模非线性关系，而线性回归不能。
*   **过拟合风险**：高次多项式可能导致过拟合，捕捉噪声而非底层趋势。
*   **可解释性**：线性模型通常比多项式模型更容易解释。

#### 何时使用多项式回归

多项式回归在以下情况下特别有用：

*   **数据呈现曲率**：变量之间的关系无法用直线充分捕捉。
*   **改善模型拟合**：通过引入多项式项来增强线性模型的解释能力。
*   **趋势分析**：捕捉时间序列数据中的复杂趋势。

然而，必须谨慎以避免过拟合，尤其是在使用高次多项式或数据点有限的情况下。

### 多项式回归背后的数学原理

#### 多项式函数

一个 n 次多项式函数表示为：

`Pn(x) = a0 + a1x + a2x2 + ⋯ + anxn`

其中 `a0, a1, …, an` 是决定多项式曲线形状和位置的系数。

#### 模型表示

在回归的背景下，多项式模型旨在找到最佳拟合曲线，以最小化观测值与模型预测值之间的差异。这通常通过普通最小二乘法（OLS）实现，该方法最小化残差平方和。

#### 模型拟合

拟合多项式回归模型涉及：

*   **特征扩展**：将原始特征转换为指定次数的多项式特征。
*   **模型训练**：在扩展的特征集上使用线性回归技术来找到最优系数。
*   **预测**：将训练好的模型应用于新数据进行预测。

从数学上讲，拟合过程可以表示为：

`y − Xβ + ϵ`

其中：




*   `y` 是观测值向量。

*   `X` 是包含多项式特征的设计矩阵。

*   `β` 是系数向量。

*   `ϵ` 是误差向量。

目标是估计 `β`，使得残差平方和最小化。

### 优缺点

#### 优点

*   灵活性：可以建模变量之间复杂的非线性关系。

*   拟合度提升：通常比线性模型能更好地拟合数据。

*   简单性：使用标准回归技术易于实现。

*   可解释性：低次项的系数相对容易解释。

#### 缺点

*   过拟合：高次多项式可能拟合数据中的噪声，降低模型泛化能力。

*   外推问题：多项式模型在观测数据范围之外的行为可能不可预测。

*   复杂性：高次多项式可能计算密集且更难解释。

*   多重共线性：引入多项式项可能导致特征间高度相关，影响系数估计的稳定性。

### 在 Python 中实现多项式回归

Python 拥有丰富的库生态系统，为实现多项式回归提供了强大的工具。在本节中，我们将使用 Python 中最受欢迎的机器学习库之一 `scikit-learn`，逐步讲解实现过程。

#### 步骤 1：导入必要的库

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score
```

###### 解释：

*   `NumPy`：用于数值运算。

*   `Pandas`：用于数据操作。

*   `Matplotlib`：用于可视化。

*   `scikit-learn` 模块：用于构建和评估回归模型。

#### 步骤 2：准备数据集

为了演示，我们将使用一个合成数据集，其中自变量 `x` 和因变量 `y` 之间的关系是二次的。

```python
##### 生成合成数据
np.random.seed(0)
x = 2 - 3 * np.random.normal(0, 1, 100)
y = x - 2 * (x ** 2) + np.random.normal(-3, 3, 100)

##### 转换为 pandas DataFrame
data = pd.DataFrame({'X': x, 'Y': y})

##### 可视化数据
plt.scatter(data['X'], data['Y'], color='blue')
plt.title('Scatter Plot of X vs Y')
plt.xlabel('X')
plt.ylabel('Y')
plt.show()
```

###### 解释：

*   数据生成：创建 100 个具有已知二次关系并添加了一些噪声的数据点。

*   可视化：散点图用于可视化这种关系。

#### 步骤 3：可视化数据

在深入建模之前，理解数据的潜在模式至关重要。

```python
plt.scatter(data['X'], data['Y'], color='blue', label='Data Points')
plt.title('Scatter Plot of X vs Y')
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9JP.jpg)

多项式散点图可视化

#### 步骤 4：创建多项式特征

为了捕捉非线性关系，我们将原始特征 `X` 转换为多项式特征。

```python
##### 为 sklearn 重塑 X
X = data[['X']].values
y = data['Y'].values

##### 将特征转换为多项式特征
poly = PolynomialFeatures(degree=2)
X_poly = poly.fit_transform(X)

print("Original Features Shape:", X.shape)
print("Polynomial Features Shape:", X_poly.shape)
```

输出：

```
Original Features Shape: (100, 1)
Polynomial Features Shape: (100, 3)
```

###### 解释：

*   `PolynomialFeatures`：将原始特征转换为包含指定次数多项式项的矩阵。对于 `degree=2`，它创建 `1, X, X²`。

*   形状转换：确认原始的单个特征已扩展为三个特征。

#### 步骤 5：划分数据集

我们将数据划分为训练集和测试集，以评估模型在未见数据上的性能。

```python
##### 划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X_poly, y, test_size=0.2, random_state=0
)
```

###### 解释：

`train_test_split`：划分数据，80% 用于训练，20% 用于测试。

#### 步骤 6：训练模型

使用线性回归对多项式特征进行拟合。

```python
##### 初始化并训练线性回归模型
model = LinearRegression()
model.fit(X_train, y_train)
```

###### 解释：

`LinearRegression`：拟合线性模型；由于特征是多项式的，因此模型捕捉了非线性关系。

#### 步骤 7：进行预测

在训练集和测试集上进行预测以评估性能。

```python
##### 进行预测
y_train_pred = model.predict(X_train)
y_test_pred = model.predict(X_test)
```

#### 步骤 8：可视化多项式回归拟合

绘制回归曲线与实际数据点的对比图。

```python
##### 生成 X 的范围以绘制多项式曲线
X_range = np.linspace(X.min(), X.max(), 100).reshape(-1, 1)
X_range_poly = poly.transform(X_range)
y_range_pred = model.predict(X_range_poly)

##### 绘图
plt.scatter(data['X'], data['Y'], color='blue', label='Data Points')
plt.plot(X_range, y_range_pred, color='red',
    linewidth=2,
    label='Polynomial Fit')
plt.title('Polynomial Regression Fit')
plt.xlabel('X')
plt.ylabel('Y')
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9JR.jpg)

多项式回归拟合可视化

###### 解释：

曲线绘制：展示多项式回归模型对数据的拟合程度。红线：代表拟合的多项式曲线。

#### 步骤 9：评估模型

使用均方误差 (MSE) 和 R 平方 (R²) 等指标评估模型性能。

```python
##### 计算评估指标
mse_train = mean_squared_error(y_train, y_train_pred)
mse_test = mean_squared_error(y_test, y_test_pred)
r2_train = r2_score(y_train, y_train_pred)
r2_test = r2_score(y_test, y_test_pred)

print(f"Training MSE: {mse_train:.2f}")
print(f"Testing MSE: {mse_test:.2f}")
print(f"Training R²: {r2_train:.2f}")
print(f"Testing R²: {r2_test:.2f}")
```

输出：

```
Training MSE: 8.16
Testing MSE: 7.37
Training R²: 0.94
Testing R²: 0.94
```

###### 解释：

*   均方误差 (MSE)：衡量预测值与实际值之间平均平方差。值越低表示拟合越好。

*   R 平方 (R²)：表示模型解释的方差比例。值越接近 1 表示拟合越好。

### 超参数调优与模型优化

选择合适的多项式次数至关重要。次数过低可能导致欠拟合，而次数过高则可能导致过拟合。

#### 选择最佳多项式次数

我们可以使用交叉验证来确定最佳次数。

```python
from sklearn.model_selection import cross_val_score

degrees = [1, 2, 3, 4, 5]
mse_scores = []

for degree in degrees:
    poly = PolynomialFeatures(degree)
    X_poly = poly.fit_transform(X)
    model = LinearRegression()
    scores = cross_val_score(model,
        X_poly, y,
        scoring='neg_mean_squared_error',
        cv=5)
    mse = -scores.mean()
    mse_scores.append(mse)
    print(f"Degree {degree}: MSE = {mse:.2f}")

##### 绘图
plt.plot(degrees, mse_scores, marker='o')
plt.title('Polynomial Degree vs. MSE')
plt.xlabel('Degree')
plt.ylabel('Mean Squared Error')
plt.show()
```

输出：

```
Degree 1: MSE = 144.23
Degree 2: MSE = 8.16
Degree 3: MSE = 7.57
Degree 4: MSE = 7.45
Degree 5: MSE = 7.49
```

###### 解释：

*   交叉验证：提供了更可靠的模型性能估计。




*   最优阶数：在此案例中，2 阶多项式相比 1 阶有显著提升，而 3 至 5 阶的增益则较为有限。

#### 防止过拟合的正则化

对于更高阶的多项式，引入岭回归或 Lasso 回归等正则化技术可以缓解过拟合问题。

```python
from sklearn.linear_model import Ridge

##### Initialize and train Ridge Regression model with polynomial features
ridge = Ridge(alpha=1.0)
ridge.fit(X_train, y_train)

##### Predictions
y_train_pred_ridge = ridge.predict(X_train)
y_test_pred_ridge = ridge.predict(X_test)

##### Evaluation
mse_train_ridge = mean_squared_error(y_train, y_train_pred_ridge)
mse_test_ridge = mean_squared_error(y_test, y_test_pred_ridge)
r2_train_ridge = r2_score(y_train, y_train_pred_ridge)
r2_test_ridge = r2_score(y_test, y_test_pred_ridge)

print(f"Ridge Training MSE: {mse_train_ridge:.2f}")
print(f"Ridge Testing MSE: {mse_test_ridge:.2f}")
print(f"Ridge Training R²: {r2_train_ridge:.2f}")
print(f"Ridge Testing R²: {r2_test_ridge:.2f}")
```

输出：

```
Ridge Training MSE: 8.16
Ridge Testing MSE: 7.37
Ridge Training R²: 0.94
Ridge Testing R²: 0.94
```

###### 解释：

*   岭回归：添加 L2 正则化以惩罚较大的系数，从而降低模型复杂度。
*   影响：在此场景下，正则化在保持模型性能的同时，没有出现明显的过拟合。

### 真实案例：预测房价

让我们将多项式回归应用于一个真实数据集——波士顿房价。我们将基于每栋住宅的平均房间数来预测自住房屋的中位价值。

#### 步骤 1：导入库并加载数据

```python
from sklearn.datasets import load_boston
import warnings

##### Suppress warnings from sklearn
warnings.filterwarnings('ignore')

##### Load dataset
boston = load_boston()
data = pd.DataFrame(boston.data, columns=boston.feature_names)
data['MEDV'] = boston.target

##### Select features
X = data[['RM']].values  # Average number of rooms
y = data['MEDV'].values
```

自 scikit-learn 1.2 版本起，由于伦理方面的考虑，`load_boston`函数已被弃用。为了本示例的演示目的，我们仍将继续使用，但在实践中，建议考虑使用加利福尼亚房价数据集等替代数据集。

#### 步骤 2：数据可视化

```python
plt.scatter(X, y, color='blue')
plt.title('Rooms vs. Median Value')
plt.xlabel('Average Number of Rooms (RM)')
plt.ylabel('Median Value of Homes (MEDV)')
plt.show()
```

输出：

![房价数据可视化](img/image_rsrc9JS.jpg)

###### 解释：

散点图：显示了房间数量与房屋中位价值之间的正相关关系。

#### 步骤 3：创建多项式特征并训练模型

我们将探索 1 到 5 阶的多项式，并评估其性能。

导入必要的模块

```python
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score
```

初始化阶数和用于存储指标的列表。

```python
degrees = [1, 2, 3, 4, 5]
mse_train_list = []
mse_test_list = []
r2_train_list = []
r2_test_list = []
```

运行训练循环

```python
X = X.reshape(-1, 1)
for degree in degrees:
    poly = PolynomialFeatures(degree=degree)
    X_poly = poly.fit_transform(X)
    # Split the dataset
    X_train, X_test, y_train, y_test = train_test_split(
        X_poly, y, test_size=0.2, random_state=0
    )
    # Train the model
    model = LinearRegression()
    model.fit(X_train, y_train)
    # Predictions
    y_train_pred = model.predict(X_train)
    y_test_pred = model.predict(X_test)
    # Evaluation
    mse_train = mean_squared_error(y_train, y_train_pred)
    mse_test = mean_squared_error(y_test, y_test_pred)
    r2_train = r2_score(y_train, y_train_pred)
    r2_test = r2_score(y_test, y_test_pred)
    mse_train_list.append(mse_train)
    mse_test_list.append(mse_test)
    r2_train_list.append(r2_train)
    r2_test_list.append(r2_test)
    print(f"Degree {degree}:")
    print(f"  Training MSE: {mse_train:.2f}")
    print(f"  Testing MSE: {mse_test:.2f}")
    print(f"  Training R²: {r2_train:.2f}")
    print(f"  Testing R²: {r2_test:.2f}\n")
```

输出：输出如下所示。请注意，随着每次迭代，训练集和测试集的 MSE 如何下降，而 R²值如何提升。

```
Degree 1:
  Training MSE: 21.80
  Testing MSE: 21.15
  Training R²: 0.47
  Testing R²: 0.47

Degree 2:
  Training MSE: 17.17
  Testing MSE: 17.15
  Training R²: 0.60
  Testing R²: 0.60

Degree 3:
  Training MSE: 14.63
  Testing MSE: 15.03
  Training R²: 0.70
  Testing R²: 0.69

Degree 4:
  Training MSE: 12.90
  Testing MSE: 14.20
  Training R²: 0.77
  Testing R²: 0.75

Degree 5:
  Training MSE: 12.25
  Testing MSE: 14.33
  Training R²: 0.80
  Testing R²: 0.75
```

###### 解释：

性能指标：

*   MSE：随着多项式阶数的增加而降低，表明拟合效果更好。
*   R²：随着阶数的增加而提高，表明模型解释了更多的方差。
*   过拟合指标：虽然训练性能随着阶数的增加而提升，但测试性能趋于平稳或略有下降，这表明在高阶多项式时可能存在过拟合。

#### 步骤 4：可视化模型拟合

```python
##### Choose the optimal degree based on testing MSE and R²
optimal_degree = 2
poly = PolynomialFeatures(degree=optimal_degree)
X_poly = poly.fit_transform(X)

##### Train the model on the entire dataset
model = LinearRegression()
model.fit(X_poly, y)

##### Generate a range of X values for plotting
X_range = np.linspace(X.min(), X.max(), 100).reshape(-1, 1)
X_range_poly = poly.transform(X_range)
y_range_pred = model.predict(X_range_poly)
```

绘制结果

```python
##### Plotting
plt.scatter(X, y, color='blue', label='Data Points')
plt.plot(X_range,
         y_range_pred,
         color='red',
         linewidth=2,
         label=f'Polynomial Degree {optimal_degree}')
plt.title('Polynomial Regression Fit (Degree 2)')
plt.xlabel('Average Number of Rooms (RM)')
plt.ylabel('Median Value of Homes (MEDV)')
plt.legend()
plt.show()
```

输出：

![多项式回归拟合](img/image_rsrc9JT.jpg)

###### 解释：

红线：代表 2 阶多项式回归模型，它有效地拟合了数据，且没有过拟合。

### 最佳实践

1.  建模前可视化数据：始终从探索性数据分析（EDA）开始，以理解数据分布和关系。
2.  选择合适的多项式阶数：
    *   使用交叉验证来确定平衡偏差和方差的最优阶数。
    *   避免使用过高的阶数以防止过拟合。
3.  正则化：引入岭回归或 Lasso 回归等正则化技术来约束模型复杂度，尤其是在使用高阶多项式时。
4.  特征缩放：使用正则化时，对特征进行缩放，以确保所有特征对模型的贡献相等。
5.  在未见数据上评估：始终在单独的测试集上评估模型性能，以衡量其泛化能力。
6.  监控过拟合：比较训练和测试性能指标以检测过拟合。
7.  使用 Pipeline 确保可复现性：利用 scikit-learn 的`Pipeline`来简化特征转换和模型训练，增强可复现性并降低数据泄露风险。
8.  理解领域知识：利用领域知识来指导特征工程和模型选择，确保多项式项在上下文中有意义。

### 章节总结



*   探索了多项式回归作为线性回归的强大扩展，能够捕捉数据中的非线性关系。

*   涵盖了数学基础，包括多项式函数和使用普通最小二乘法的模型表示。

*   使用`scikit-learn`在 Python 中演示了从数据准备到模型评估的实际实现。

*   通过使用房价预测的真实案例说明了关键概念。

*   讨论了模型优化技术，包括超参数调优和正则化方法。

*   强调了多项式回归的最佳实践，包括正确的度数选择、特征缩放和过拟合预防。

## 数据分布与洞察

数据分布是统计学和数据分析中的一个基本概念。它描述了数据点在值范围内的分布情况，提供了对数据结构、模式和趋势的洞察。在 Python 中，`NumPy`、`Pandas`、`Matplotlib`和`Seaborn`等库提供了强大的工具来分析和可视化数据分布。

### 什么是数据分布？

数据分布指的是数据集中数据点的频率和排列。它揭示了：

*   集中趋势：如均值、中位数和众数等度量。

*   离散程度：如方差、标准差和范围等度量。

*   形状：如对称性、偏度和峰度等特征。

#### 数据分布的关键术语：

*   正态分布：对称的钟形曲线，大多数数据点聚集在均值附近。

*   偏度：衡量分布的不对称性。

*   峰度：指示分布的“尾部厚度”。

### 用于分布分析的 Python 库

1.  `NumPy`：高效的数值运算。

2.  `Pandas`：数据操作和探索性分析。

3.  `Matplotlib`/`Seaborn`：分布可视化。

4.  `SciPy`：高级统计函数。

### 在 Python 中探索数据分布

#### 3.1 导入库和示例数据集

此代码导入必要的库并生成一个遵循均值为 50、标准差为 10 的正态分布的示例数据集。然后将数据存储在`Pandas`的`DataFrame`中以供进一步分析。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

##### 创建示例数据集
data = np.random.normal(loc=50, scale=10, size=1000)  # 均值=50，标准差=10
df = pd.DataFrame(data, columns=["Values"])
```

### 可视化数据分布

#### 直方图

直方图显示了数据点在区间内的频率。

```python
plt.hist(data, bins=30, color='skyblue', edgecolor='black')
plt.title("Histogram of Values")
plt.xlabel("Value Range")
plt.ylabel("Frequency")
plt.show()
```

输出：

![](img/image_rsrc9JU.jpg)

直方图可视化

#### 密度图

密度图使用核密度估计平滑直方图。

```python
sns.kdeplot(data, color='blue')
plt.title("Density Plot of Values")
plt.xlabel("Value")
plt.show()
```

输出：

![](img/image_rsrc9JV.jpg)

密度图可视化

#### 箱线图

箱线图可视化中位数、四分位数和异常值。

```python
sns.boxplot(data=data, color='lightblue')
plt.title("Box Plot of Values")
plt.show()
```

输出：

![](img/image_rsrc9JW.jpg)

箱线图可视化

#### 小提琴图

小提琴图结合了密度图和箱线图。

```python
sns.violinplot(data=data, color='lightgreen')
plt.title("Violin Plot of Values")
plt.show()
```

输出：

![](img/image_rsrc9JX.jpg)

多项式散点图可视化

### 分析数据分布

##### 汇总统计

使用描述性统计来理解分布。

```python
##### 汇总统计
print("Mean:", np.mean(data))
print("Median:", np.median(data))
print("Standard Deviation:", np.std(data))
print("Variance:", np.var(data))
print("Range:", np.ptp(data))  # 范围 = 最大值 - 最小值
```

#### 偏度和峰度

*   偏度：衡量不对称性。
    正偏：右尾较长。
    负偏：左尾较长。

*   峰度：指示峰值的尖锐程度和尾部的厚重程度。高峰度：重尾，尖峰。
    低峰度：轻尾，平峰。

```python
from scipy.stats import skew, kurtosis
print("Skewness:", skew(data))  # 对于正态分布接近 0
print("Kurtosis:", kurtosis(data))  # 对于正态分布接近 0
```

### 比较多个分布

#### 重叠直方图

在分析数据时，通常需要直观地比较不同数据集的分布。重叠直方图提供了一种有效的方法来同时比较多个分布的形状、中心和离散程度。以下示例创建了两个具有不同参数的正态分布，并使用重叠直方图进行可视化：

```python
data1 = np.random.normal(50, 10, 1000)
data2 = np.random.normal(60, 15, 1000)
plt.hist(data1, bins=30, alpha=0.5, label="Data 1", color="blue")
plt.hist(data2, bins=30, alpha=0.5, label="Data 2", color="green")
plt.title("Overlapping Histograms")
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9JY.jpg)

重叠直方图

#### 组合密度图

在 Python 中，可以使用`Seaborn`（`sns.kdeplot()`）或使用`matplotlib`绘制多个密度曲线来创建组合密度图。这些图在数据科学中特别有价值，用于：

*   探索性数据分析

*   特征分布比较

*   不同组的结果变量分析

*   检测分布偏移或异常

密度图的平滑度由带宽参数控制，该参数决定了数据的平滑程度。较大的带宽会产生更平滑的曲线，但可能隐藏重要特征，而较小的带宽可以揭示更多细节，但可能引入噪声。

```python
sns.kdeplot(data1, label="Data 1", color="blue")
sns.kdeplot(data2, label="Data 2", color="green")
plt.title("Density Comparison")
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9JZ.jpg)

组合密度图

### 分布拟合

##### 拟合正态分布

通过将数据与理论正态曲线进行比较来检查数据是否遵循正态分布。

```python
from scipy.stats import norm
##### 拟合正态分布
mu, std = norm.fit(data)
print("Mean:", mu, "Std Dev:", std)
##### 绘制直方图和拟合曲线
plt.hist(data, bins=30, density=True, alpha=0.6, color='blue')
xmin, xmax = plt.xlim()
x = np.linspace(xmin, xmax, 100)
p = norm.pdf(x, mu, std)
plt.plot(x, p, 'k', linewidth=2)
plt.title("Normal Distribution Fit")
plt.show()
```

输出：

![](img/image_rsrc9K0.jpg)

正态分布

#### QQ 图

QQ 图将数据的分位数与理论分布进行比较。

```python
from scipy.stats import probplot
probplot(data, dist="norm", plot=plt)
plt.title("QQ Plot")
plt.show()
```

输出：

![](img/image_rsrc9K1.jpg)

QQ 图

### 分布分析的实际洞察

#### 检测异常值

可以使用箱线图或通过分析超出四分位距 1.5 倍的值来检测异常值。

```python
Q1 = np.percentile(data, 25)
Q3 = np.percentile(data, 75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
outliers = data[(data < lower_bound) | (data > upper_bound)]
print("Outliers:", outliers)
```

#### 识别偏态数据

偏态数据可能需要进行转换以进行更好的分析或建模。

```python
from scipy.stats import boxcox
##### 应用 Box-Cox 转换
transformed_data, _ = boxcox(data - np.min(data) + 1)  # 数据必须为正
sns.kdeplot(transformed_data, color='red')
plt.title("Transformed Data Distribution")
plt.show()
```

### 分布分析的应用

1.  描述性分析：




### 数据分布分析的应用

1.  **理解客户行为、销售模式或股票表现。**

2.  **异常值检测：**

    识别欺诈交易或数据中的异常。

3.  **特征工程：**

    通过归一化或转换分布，为机器学习准备数据。

4.  **业务预测：**

    使用历史数据分布预测未来趋势。

### 数据分布分析的最佳实践

1.  **建模前先可视化：**

    在应用统计或机器学习模型之前，务必先可视化数据分布。

2.  **处理异常值：**

    根据领域知识决定是保留还是移除异常值。

3.  **必要时归一化数据：**

    为对正态性假设敏感的模型转换偏斜数据。

4.  **比较分布：**

    对于实验，比较对照组和测试组之间的分布。

### 章节总结

*   数据分布是理解数据模式和结构的基础。

*   关键概念包括集中趋势、离散程度和形状特征。

*   Python 库（`NumPy`、`Pandas`、`Matplotlib`、`Seaborn`）提供了分布分析工具。

*   多种可视化方法有助于理解分布：

    *   直方图用于频率分析。

    *   密度图用于平滑分布曲线。

    *   箱线图用于四分位数分析。

    *   小提琴图结合了密度图和箱线图的信息。

*   偏度和峰度等统计量提供了定量洞察。

*   分布分析有助于异常值检测、数据转换和业务洞察。

*   最佳实践包括建模前可视化和适当处理异常值。

## 分类简介

### 分类概述

分类是一种监督机器学习任务，其目标是为输入样本预测一个离散标签（类别）。示例包括检测垃圾邮件（垃圾邮件/非垃圾邮件）、识别图像中包含的是猫还是狗，或预测客户接下来会购买哪个产品类别。

#### 分类与回归的区别：

*   分类：输出是离散类别（例如，“是”/“否”，“红色”/“绿色”/“蓝色”）。

*   回归：输出是连续值（例如，价格、温度）。

#### 常见的实际应用：

*   垃圾邮件检测：通过分析文本内容、发件人信息和元数据，将传入的电子邮件分类为垃圾邮件或合法邮件。使用词频、标题模式和链接等特征。

*   信用卡欺诈检测：通过分析消费行为、位置和交易特征的模式，实时识别欺诈交易。

*   医疗诊断：通过分析患者数据、医学图像和测试结果，协助医疗专业人员对潜在疾病或状况进行分类。

*   情感分析：通过分析词语选择、上下文和语言模式，确定文本数据的情感基调（积极/消极/中性）。

*   图像识别：使用分析像素模式和特征的深度学习模型，将图像分类为类别（例如，物体、人脸、场景）。

### 分类的数据准备

#### 数据清洗：

数据清洗涉及系统地识别和处理重复项、无关特征、不一致的格式、缺失值（通过均值/中位数插补等技术）和异常值（通过基于 IQR 的移除或稳健缩放等方法），以确保数据集的质量和可靠性，为模型训练做好准备。

使用均值、中位数或更高级的方法（KNN 插补）插补缺失值。移除或截断异常值，或应用稳健缩放器。

#### 特征工程与分类变量编码：

*   通过独热编码或标签编码将分类特征转换为数值。

*   从时间戳中提取新特征（例如，星期几、小时）。

#### 特征缩放：

特征缩放调整特征值，使其具有相似的尺度。像 SVM 或 k-NN 这样的模型可能会过度强调具有大数值范围的特征。常见技术包括：

*   `StandardScaler`：将数据转换为零均值和单位方差。

*   `MinMaxScaler`：将数据映射到固定范围，通常是[0, 1]，保留分布的形状。

#### 训练测试集划分：

训练测试集划分将数据分为两组：一组用于训练模型，另一组用于测试。这有助于确保模型在训练期间未见过的数据上进行评估，降低过拟合风险，并更真实地衡量模型对新数据的泛化能力。

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 常见分类算法

*   逻辑回归：使用逻辑（sigmoid）函数输出类别概率的线性模型。很好的基线模型。

*   决策树：根据特征值将数据分割成分支。易于解释，但容易过拟合。

*   随机森林：决策树的集成，提高了泛化能力。稳健且通常开箱即用效果良好。

*   k-近邻（k-NN）：基于特征空间中的最近邻对样本进行分类。简单，但对于大型数据集可能较慢。

*   支持向量机（SVM）：找到一个以最大间隔分隔类别的超平面。在高维空间中效果良好。

*   朴素贝叶斯：应用贝叶斯定理，并假设特征独立。非常快速，适用于文本分类。

*   梯度提升模型（`XGBoost`、`LightGBM`）：顺序构建模型，改进先前模型的错误。在表格数据竞赛中通常能达到最先进的结果。

*   神经网络：能够建模复杂关系。通常用于图像、文本和复杂模式。

### 模型训练与评估

#### 评估指标：

*   准确率：正确预测的百分比。

*   精确率：预测为正的样本中实际为正的比例。

*   召回率：实际为正的样本中被正确识别的比例。

*   F1 分数：精确率和召回率的调和平均数，平衡两者。

*   混淆矩阵：显示真正例、假正例、真负例和假负例的计数。

#### ROC 曲线与 AUC：

ROC（受试者工作特征）曲线是一个基本的评估工具，它：

*   绘制真正例率（灵敏度）与假正例率（1-特异性）的关系

*   显示模型在所有分类阈值下的性能

*   有助于比较不同模型的判别能力

AUC（ROC 曲线下面积）：

*   范围从 0 到 1（越高越好）

*   0.5 表示随机猜测性能

*   > 0.8 通常表示良好的判别能力

*   与阈值无关，能很好地处理类别不平衡

#### 交叉验证：

交叉验证是一种模型评估技术，它将数据分成多个“折”。模型在部分折上训练，在剩余的折上验证。然后轮换折并重复该过程。对结果取平均值，以更可靠地估计模型在未见数据上的表现。

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(model, X_train, y_train, cv=5, scoring='accuracy')
print(scores.mean())
```

#### 超参数调优：

超参数是控制模型训练方式的外部配置设置（例如，学习率、正则化强度）。与从数据中学到的参数不同，超参数必须在训练前设置。超参数调优系统地搜索不同的超参数值，以找到产生最佳模型性能的组合。

使用`GridSearchCV`或`RandomizedSearchCV`查找最佳参数：

```python
from sklearn.model_selection import GridSearchCV

param_grid = {'C': [0.01, 0.1, 1, 10]}
```




## 逻辑回归

### 简介

逻辑回归是一种广泛应用于二元分类问题的统计和机器学习方法，其中目标变量可以取两个可能值中的一个（例如，垃圾邮件与非垃圾邮件、患病与未患病，或流失与未流失）。尽管名为“回归”，但逻辑回归与线性回归不同，它建模的是概率而非连续值，因此非常适合分类任务。

本章将深入探讨逻辑回归的理论基础、使用 scikit-learn 在 Python 中逐步实现它的过程，以及解释结果和改进模型性能的最佳实践。

### 什么是逻辑回归？

逻辑回归建模给定输入属于某一类别的概率。对于二元分类问题，我们假设一个二元目标变量

`y ∈ {0, 1}`

逻辑回归不像线性回归那样直接预测 `y`，而是预测概率

`P(y=1|X)`

即，在给定输入特征 `X` 的情况下，该实例属于类别 1 的可能性。

为此，逻辑回归使用 logit（对数几率）变换。线性回归直接建模预测变量 `X` 与连续结果 `y` 之间的关系，而逻辑回归建模概率的对数几率：

$$\text{logit}(p) = \log\left(\frac{1 - p}{p}\right) = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \cdots + \beta_n X_n$$

其中：

*   `p = P(y=1|X)` 是预测概率。
*   等式右边是特征的线性组合，与线性回归类似。

为了从对数几率得到概率 `p`，我们应用 sigmoid 或逻辑函数：

$$p = \frac{1}{1 + e^{-(\beta_0 + \beta_1 X_1 + \cdots + \beta_n X_n)}}$$

这确保了 `p` 始终在 0 和 1 之间。

### 参数估计

参数 `β`（也称为系数或权重）通常使用最大似然估计来估计。逻辑回归不是最小化误差平方和（如线性回归），而是找到使观测数据似然最大化的参数。

常用的损失函数是二元交叉熵（对数损失）：

$$\text{Log Loss} = -\frac{1}{m} \sum_{i=1}^{m} \bigl[ y_{i} \log(\hat{p}_{i}) + (1 - y_{i}) \log(1 - \hat{p}_{i}) \bigr].$$

最小化对数损失等价于在模型下最大化数据的似然。

### 何时使用逻辑回归

逻辑回归适用于：

*   目标变量是二元的（0/1）。
*   对数几率与预测变量之间的关系近似线性。
*   你需要一个可解释的模型，该模型提供估计概率，并允许解释系数的符号和大小。

如果数据是线性可分的且异常值较少，逻辑回归通常作为基线模型表现良好。逻辑回归也易于正则化，使其在特征较多的情况下更加稳健。

### 环境和数据设置

你需要 Python 3，以及安装 NumPy、pandas、matplotlib 和 scikit-learn 等包。例如：

```
pip install numpy pandas matplotlib scikit-learn
```

示例场景：

我们将假设有一个数据集，我们希望根据年龄和收入等特征预测用户是否会购买产品（1）或不会（0）。

### 示例工作流程

#### 1. 导入包并加载数据

```python
import pandas as pd
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report

##### 示例：加载数据集
##### （假设一个 CSV 文件，包含列：age, income, purchased）
data = pd.read_csv("customer_data.csv")
print(data.head())
```

#### 2. 预处理

*   根据需要处理缺失值和分类变量。

### 使用 scikit-learn 的实用代码示例

#### 数据加载示例（鸢尾花数据集）

这是一个使用鸢尾花数据集的完整示例，它是机器学习中用于分类任务的经典数据集。它包含鸢尾花的测量数据及其物种分类。

```python
from sklearn.datasets import load_iris

data = load_iris()
X = data.data
y = data.target
```

### 数据预处理

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

#### 训练测试集拆分

```python
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)
```

#### 训练逻辑回归模型

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression()
model.fit(X_train, y_train)
```

#### 评估性能

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, confusion_matrix

y_pred = model.predict(X_test)
print("Accuracy:", accuracy_score(y_test, y_pred))
print("Precision:", precision_score(y_test, y_pred, average='weighted'))
print("Recall:", recall_score(y_test, y_pred, average='weighted'))
print("F1 Score:", f1_score(y_test, y_pred, average='weighted'))
print("Confusion Matrix:\n", confusion_matrix(y_test, y_pred))
```

#### 交叉验证

```python
from sklearn.model_selection import cross_val_score

cv_scores = cross_val_score(model, X_train, y_train, cv=5)
print("Mean CV Accuracy:", cv_scores.mean())
```

#### 使用 GridSearchCV 进行超参数调优

```python
from sklearn.model_selection import GridSearchCV

param_grid = {'C': [0.1, 1, 10], 'penalty': ['l2']}
grid = GridSearchCV(LogisticRegression(), param_grid, cv=5)
grid.fit(X_train, y_train)
best_model = grid.best_estimator_
```

### 处理类别不平衡

#### SMOTE（合成少数类过采样技术）

为少数类创建合成样本。

#### 类别权重

调整模型训练以强调少数类。

### 高级主题

#### 特征选择

*   过滤方法（方差阈值、SelectKBest）
*   包装方法（递归特征消除）

#### 集成技术

组合多个模型（例如，堆叠随机森林和支持向量机）以获得更好的性能。

#### 模型可解释性

*   特征重要性（决策树、随机森林）
*   LIME/SHAP：与模型无关的方法，用于解释单个预测。

### 案例研究

#### 场景

*   数据集：UCI 心脏病数据集。
*   目标：预测患者是否患有心脏病。

#### 步骤

*   加载数据并拆分为训练/测试集。
*   清理和预处理（编码分类特征，缩放数值特征）。
*   训练多个分类器（逻辑回归、随机森林）。
*   使用交叉验证和超参数调优选择最佳模型。
*   使用多个指标在测试集上评估最终模型。

#### 结果

一个具有优化超参数的最终模型，并清楚了解哪些特征对预测贡献最大。

### 章节总结

本章涵盖了机器学习中分类的基础知识，包括：

*   分类与回归的核心概念和区别
*   数据准备技术，包括清理、缩放和编码
*   主要分类算法及其特点
*   模型评估指标和技术（准确率、精确率、召回率、ROC 曲线）
*   使用 scikit-learn 的实际实现
*   高级主题，如特征选择和集成方法
*   一个展示完整工作流程的真实案例研究

下一步是将这些概念应用于现实世界的问题，从简单的二元分类任务开始，逐步处理更复杂的多类场景。




## 逻辑回归

*   分离特征（`X`）和目标（`y`）。

```python
X = data[['age', 'income']]
y = data['purchased']
```

### 可选：缩放特征

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X = scaler.fit_transform(X)
```

#### 3. 将数据分为训练集和测试集：

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 4. 训练模型：

默认情况下，`scikit-learn`中的`LogisticRegression`应用 L2 正则化。你可以使用`C`参数（正则化强度的倒数）来调整它。

```python
model = LogisticRegression()
model.fit(X_train, y_train)
```

#### 5. 模型参数与解释：

```python
print("Intercept:", model.intercept_)
print("Coefficients:", model.coef_)
```

输出：

```
Intercept: [-0.80613048]  Coefficients: [[2.20985592 1.17151608]]
```

`intercept_`和`coef_`是以对数几率（log-odds）表示的。一个特征的正系数表明，随着该特征的增加，目标=1 的对数几率也会增加，从而增加类别 1 的概率。

#### 6. 进行预测：

```python
y_pred = model.predict(X_test)
y_pred_proba = model.predict_proba(X_test)[:, 1]   # 类别=1 的概率
```

`predict()`提供类别标签（0 或 1）。
`predict_proba()`给出概率估计。如果你想设置一个不同于 0.5 的自定义阈值，这很有用。

#### 7. 模型评估：

*   准确率分数：

    ```python
    acc = accuracy_score(y_test, y_pred)
    print("Accuracy:", acc)
    ```

*   混淆矩阵：

    ```python
    cm = confusion_matrix(y_test, y_pred)
    print("Confusion Matrix:\n", cm)
    ```

    混淆矩阵显示了真正例、假正例、真负例和假负例的计数。

*   分类报告：

    ```python
    cr = classification_report(y_test, y_pred)
    print("Classification Report:\n", cr)
    ```

    这提供了每个类别的精确率、召回率和 F1 分数。

#### 8. ROC 曲线和 AUC：

ROC 曲线和曲线下面积（AUC）有助于评估模型在不同阈值下的判别能力。

```python
from sklearn.metrics import roc_curve, roc_auc_score
import matplotlib.pyplot as plt

fpr, tpr, thresholds = roc_curve(y_test, y_pred_proba)
auc = roc_auc_score(y_test, y_pred_proba)
print("AUC:", auc)

plt.plot(fpr, tpr, label="AUC="+str(auc))
plt.plot([0,1],[0,1],'--', color='gray')
plt.xlabel("False Positive Rate")
plt.ylabel("True Positive Rate")
plt.title("ROC Curve")
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9K2.jpg)

ROC 曲线

### 正则化

正则化涉及在损失函数中添加一个惩罚项，以阻止模型过于复杂。这有助于通过缩小较大的系数值来防止过拟合，鼓励更简单、泛化能力更好的模型。如果特征很多，逻辑回归可能容易过拟合。正则化有助于解决这个问题。

逻辑回归中有两种常见的正则化类型：

*   L1（Lasso）正则化：鼓励稀疏性（一些系数变为零），有助于特征选择。

*   L2（Ridge）正则化：缩小系数但不设为零，在不完全丢弃特征的情况下减少方差。

在`scikit-learn`中，你可以指定：

```python
model = LogisticRegression(penalty='l2', C=1.0)
```

*   `penalty`可以是`'l1'`或`'l2'`（或者使用`solver='saga'`时的`'elasticnet'`）。
*   `C`控制正则化的强度。`C`越小 => 正则化越强。

### 特征工程与选择

如果特征与对数几率之间的关系不是线性的，可以考虑：

*   特征的变换（对数、多项式项）。
*   特征之间的交互作用。
*   使用领域知识选择相关特征。

你也可以使用特征选择技术，如递归特征消除（`RFE`）或`SelectKBest`与逻辑回归结合使用。

### 阈值调整

阈值调整是调整用于分类模型输出的截断点（通常是概率）的过程。在逻辑回归中，模型为每个类别标签生成一个概率，应用一个阈值（如 0.5）将这些概率转换为最终的分类标签。通过改变阈值，你可以优化精确率、召回率或 F1 分数等指标。

例如，在 Python 中：

默认的决策阈值是 0.5。如果问题需要在假正例和假负例之间进行不同的权衡，你可以调整阈值：

```python
y_pred_custom = (y_pred_proba > 0.3).astype(int)
```

根据业务背景，这可能会提高召回率或精确率。

### 假设与诊断

虽然逻辑回归在分布假设方面比线性回归宽松，但它仍有一些注意事项：

*   对数几率的线性：假设预测变量与结果的对数几率之间存在线性关系。如果不是，考虑变换或多项式特征。
*   无完全多重共线性：预测变量不应完全相关。
*   误差独立性：观测值应相互独立。

检查残差诊断，或应用方法检测多重共线性（例如，方差膨胀因子，`VIF`）。

### 优缺点

#### 优点：

*   系数可解释。
*   输出概率，允许进行细致的决策。
*   易于正则化。
*   计算高效且稳定。

#### 缺点：

*   仅限于线性决策边界（除非使用多项式或交互项）。
*   在非常复杂的数据集上，与更先进的模型（如随机森林、梯度提升）相比，可能表现不佳。

### 章节总结

本章全面探讨了逻辑回归，这是机器学习中用于二元分类的一项基础技术。我们涵盖了其数学基础，包括逻辑函数和最大似然估计，以及使用`scikit-learn`进行实际实现的各个方面。

关键要点包括：

*   理解通过 sigmoid 函数从线性组合到概率的转换。
*   掌握从数据预处理到模型评估的实现步骤。
*   学习各种优化技术，包括正则化和阈值调整。
*   认识逻辑回归的适用场景及其局限性。

实践示例和代码演示为将逻辑回归应用于现实世界的分类问题奠定了坚实的基础，而理论讨论确保了对底层概念的深入理解。

### 时间序列分析

时间序列分析是一种用于分析按时间顺序排列的数据点的统计技术。它广泛应用于金融、天气预报、股价预测、销售分析以及其他历史数据对预测未来趋势至关重要的领域。

Python 凭借其强大的库，如`Pandas`、`NumPy`、`Matplotlib`、`statsmodels`和`scikit-learn`，提供了分析和建模时间序列数据的强大工具。

### 什么是时间序列？

时间序列是在规则时间间隔内收集或记录的数据点序列。与横截面数据不同，时间序列数据具有时间顺序，这使其独一无二。

#### 时间序列的关键特征：

1.  趋势：数据的总体方向（例如，随时间增加或减少）。
2.  季节性：数据中规律、重复的模式或周期。
3.  噪声：数据中的随机变化或不规则性。
4.  平稳性：统计属性（均值、方差、自相关）不随时间变化的时间序列。

### 用于时间序列分析的 Python 库

1.  `Pandas`：提供处理时间索引数据的数据结构和函数。
2.  `Matplotlib`/`Seaborn`：用于可视化时间序列数据。
3.  `statsmodels`：提供高级统计模型和预测方法。
4.  `scikit-learn`：包含用于时间序列预测的机器学习算法。
5.  `Prophet`：由 Facebook 开发，非常适合业务预测任务。




### 加载与探索时间序列数据

#### 示例数据集

我们将使用一个每日温度数据集进行演示。

```python
import pandas as pd

##### Load time series data
data = pd.read_csv(
    "daily_temperature.csv",
    parse_dates=["Date"],
    index_col="Date"
)

##### Display the first few rows
print(data.head())
```

数据集示例：

| 日期       | 温度 |
|------------|------|
| 2022-01-01 | 15.2 |
| 2022-01-02 | 14.8 |
| 2022-01-03 | 15.6 |
| 2022-01-04 | 16.1 |
| 2022-01-05 | 14.9 |

### 可视化时间序列数据

可视化是理解趋势、季节性和异常的第一步。

```python
import matplotlib.pyplot as plt

##### Plot the time series
data["Temperature"].plot(
    figsize=(10, 6),
    title="Daily Temperature",
    xlabel="Date",
    ylabel="Temperature (°C)"
)
plt.show()
```

输出：

每日温度的时间序列图可视化了温度值在特定时间段内的变化情况。

![每日温度时间序列](img/image_rsrc9K3.jpg)

*   X 轴（水平）：代表时间线（例如，天）。
*   Y 轴（垂直）：代表温度测量值。
*   此图有助于识别所选时间段内温度的趋势、季节性模式以及任何不规则波动。

### 时间序列分解

时间序列数据可以分解为：

1.  趋势：数据的整体方向。
2.  季节性：重复出现的模式。
3.  残差：剩余的随机噪声。

你的 Python 代码生成的分解图将`Temperature`时间序列分解为四个主要组成部分：

1.  观测值：
    *   这是你提供的原始时间序列数据。
    *   它显示了随时间变化的实际温度值。
2.  趋势：
    *   代表序列的长期变化方向。
    *   有助于识别温度的整体上升或下降模式。
    *   对于理解去除季节性波动后的底层变化很有用。
3.  季节性：
    *   捕捉重复出现的短期周期或模式。
    *   在你的案例中，设置`period=365`，它可能代表年度季节性效应。
    *   对于识别可预测的变化（如季节性温度变化）很有用。
4.  残差：
    *   移除趋势和季节性成分后剩余的部分。
    *   代表数据中的不规则或随机波动。
    *   有助于识别异常或意外变化。

需要考虑的关键点：

*   模型类型：你使用的是加法模型，它假设各成分相加构成时间序列。当季节性变化随时间大致保持恒定时，这是合适的。
*   周期选择：你设置了`period=365`，这适用于具有年度季节性的每日数据。确保你的数据频率与此周期一致，以准确捕捉季节性模式。
*   可视化：`decomposition.plot()`函数提供了每个成分的清晰可视化表示，使得分析和解释时间序列的不同方面更加容易。

```python
from statsmodels.tsa.seasonal import seasonal_decompose

##### Decompose the time series
decomposition = seasonal_decompose(
    data["Temperature"],
    model="additive",
    period=365
)

##### Plot decomposition
decomposition.plot()
plt.show()
```

输出：

![时间序列分解](img/image_rsrc9K4.jpg)

### 平稳性与差分

平稳性是时间序列分析中的一个基本概念，它表示序列的统计特性（如均值、方差和自相关）随时间保持不变。平稳序列对于许多预测模型至关重要，因为它确保了数据中的模式是一致且可预测的。

差分是用于实现时间序列平稳性的常用技术。它涉及从当前观测值中减去前一个观测值。一阶差分定义为：

`y′t = yt − yt − 1`

如果一阶差分后序列仍然非平稳，可以应用二阶差分：

`y″t = y′t − y′t − 1`

差分通过移除水平变化来帮助稳定时间序列的均值，从而使序列更适合建模和预测。

#### 检查平稳性

平稳性是许多时间序列模型的关键假设。增广迪基-富勒检验用于检查平稳性。

```python
from statsmodels.tsa.stattools import adfuller

result = adfuller(data["Temperature"])
print("ADF Statistic:", result[0])
print("p-value:", result[1])
```

ADF 统计量：-4.444804924611697
p 值：0.00024708263003610177

如果`p ≤ 0.05`，则序列是平稳的。

#### 检查差分

如果序列不平稳，应用差分以移除趋势或季节性。

```python
data["Differenced"] = data["Temperature"].diff().dropna()
data["Differenced"].plot(title="Differenced Time Series")
plt.show()
```

输出：

![差分后的时间序列](img/image_rsrc9K5.jpg)

### 自相关与偏自相关

这些术语区分了时间序列分析中的两个概念。

自相关衡量时间序列与其自身滞后值之间的相关性，有助于识别数据中的重复模式或趋势。

另一方面，偏自相关衡量的是在移除较短滞后影响后，时间序列与其滞后值之间的相关性，这对于确定自回归模型的合适阶数很有用。

*   自相关函数：衡量不同滞后观测值之间的相关性。它通过检查当前值与过去值之间的关系，帮助识别数据中是否存在重复模式或趋势。
*   偏自相关函数：衡量在移除较短滞后影响后，不同滞后观测值之间的相关性。PACF 对于确定 ARIMA 模型中自回归项的合适阶数很有用。

#### 如何在 Python 中绘制 ACF 和 PACF

```python
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

##### ACF plot
plot_acf(data["Temperature"].dropna(), lags=50)
plt.show()

##### PACF plot
plot_pacf(data["Temperature"].dropna(), lags=50)
plt.show()
```

自相关输出

![自相关图](img/image_rsrc9K6.jpg)

偏自相关输出

![偏自相关图](img/image_rsrc9K7.jpg)

### 理解自相关图

自相关图显示了时间序列在不同时间滞后下与其自身的相关程度。它有助于你理解：

*   随时间变化的相关性：每个条形代表在不同时间延迟（滞后）下，值与其先前值的相关强度。
*   模式检测：有助于识别：
    *   季节性（规律性模式）
    *   趋势
    *   随机与非随机数据

该图通常显示：

*   垂直轴：相关系数（-1 到 +1）
*   水平轴：时间滞后
*   置信带：通常显示为水平虚线

在某些滞后处的高相关性表明数据中存在系统性模式，而置信带内的值则表明随机行为。

### 时间序列预测模型

时间序列预测模型是用于基于历史数据预测未来值的统计和机器学习技术。主要类别包括：

1.  简单模型：
    *   移动平均
    *   指数平滑
2.  统计模型：
    *   ARIMA（自回归积分滑动平均）
    *   SARIMA（季节性 ARIMA）
    *   VAR（向量自回归）
3.  机器学习模型：
    *   线性回归
    *   随机森林
    *   神经网络（RNN，LSTM）
4.  现代方法：
    *   Prophet（由 Meta 开发）
    *   深度学习模型
    *   混合模型

#### ARIMA（自回归积分滑动平均）



##### ARIMA 是一种流行的单变量时间序列预测模型。

### ARIMA 的工作原理

ARIMA 模型通过结合三个关键组件来分析和预测时间序列数据：

*   自回归（AR）项：这些项对当前值与其先前值之间的关系进行建模。AR 组件通过对变量自身的滞后（过去）值进行回归，来捕捉数据中的动量或趋势。

*   差分（I）项：此组件涉及对数据进行差分以实现平稳性，这意味着序列的统计特性随时间保持不变。差分有助于从数据中移除趋势和季节性，使其适合建模。

*   移动平均（MA）项：MA 组件对当前值与过去预测误差之间的关系进行建模。它有助于平滑短期波动并捕捉数据中的潜在噪声。

通过结合这三个组件，ARIMA 能够有效捕捉时间序列数据中的各种模式，从而实现对未来值的准确预测。

### 如何在 Python 中使用 ARIMA

```python
from statsmodels.tsa.arima.model import ARIMA

##### Fit ARIMA model
model = ARIMA(data["Temperature"], order=(1, 1, 1))
arima_result = model.fit()

##### Forecast
forecast = arima_result.forecast(steps=10)
print(forecast)

##### Plot forecast
data["Temperature"].plot(label="Observed", figsize=(10, 6))
forecast.plot(label="Forecast", style="r--")
plt.legend()
plt.show()
```

#### SARIMA（季节性 ARIMA）

处理时间序列数据中的季节性。

### SARIMA 的工作原理

SARIMA，即季节性自回归积分移动平均，通过纳入季节性效应扩展了 ARIMA 模型。

虽然 ARIMA 适用于对非季节性时间序列建模，但 SARIMA 通过包含季节性自回归和移动平均项以及季节性差分，能够同时捕捉数据中的非季节性和季节性模式。这使得 SARIMA 能够对存在季节性趋势的更复杂时间序列数据进行建模。SARIMA 模型通常表示为 `SARIMA(p,d,q)(P,D,Q)_s`，其中：

*   `p`：非季节性自回归（AR）组件的阶数

*   `d`：非季节性差分的阶数

*   `q`：非季节性移动平均（MA）组件的阶数

*   `P`：季节性自回归（SAR）组件的阶数

*   `D`：季节性差分的阶数

*   `Q`：季节性移动平均（SMA）组件的阶数

*   `s`：季节性周期的长度

这种结构使 SARIMA 能够同时处理非季节性和季节性变化，使其成为预测具有季节性模式的时间序列数据的强大工具。

### 如何在 Python 中使用 SARIMA

```python
from statsmodels.tsa.statespace.sarimax import SARIMAX

##### Fit SARIMA model
sarima_model = SARIMAX(
    data["Temperature"],
    order=(1, 1, 1),
    seasonal_order=(1, 1, 1, 12)
)
sarima_result = sarima_model.fit()

##### Forecast
sarima_forecast = sarima_result.forecast(steps=10)
```

### 用于时间序列的机器学习

### 特征工程

将基于时间的数据转换为机器学习模型的特征。

```python
data["Year"] = data.index.year
data["Month"] = data.index.month
data["Day"] = data.index.day
```

#### 训练集-测试集划分

将时间序列数据划分为训练集和测试集。

```python
train = data[:int(0.8 * len(data))]
test = data[int(0.8 * len(data)):]
```

#### 使用线性回归

```python
from sklearn.linear_model import LinearRegression

##### Prepare data
X_train = train[["Year", "Month", "Day"]]
y_train = train["Temperature"]

##### Train model
model = LinearRegression()
model.fit(X_train, y_train)

##### Predict
X_test = test[["Year", "Month", "Day"]]
predictions = model.predict(X_test)
```

### 评估预测模型

#### 平均绝对误差（MAE）：

平均绝对误差（MAE）衡量一组预测中误差的平均大小，而不考虑其方向。它计算预测值（ŷi）与实际值（yi）之间绝对差值的平均值：

$$\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|$$

MAE 提供了对平均预测误差的清晰解释，使其可用于比较不同的预测模型。较低的 MAE 表示模型性能更好。

```python
from sklearn.metrics import mean_absolute_error

mae = mean_absolute_error(test["Temperature"], predictions)
print("Mean Absolute Error:", mae)
```

#### 均方误差（MSE）：

均方误差（MSE）衡量误差平方的平均值——即估计值（ŷi）与实际值（yi）之间平方差的平均值：

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)²$$

MSE 对较大的误差赋予更高的权重，这在较大误差尤其不可取时非常有用。

```python
from sklearn.metrics import mean_squared_error

mse = mean_squared_error(test["Temperature"], predictions)
print("Mean Squared Error:", mse)
```

#### 均方根误差（RMSE）：

均方根误差（RMSE）是评估预测模型准确性的常用指标，尤其在回归和时间序列预测中。它衡量预测值与实际观测值之间平方差的平均值的平方根。

RMSE 提供了预测性能的单一衡量标准，其中较低的值表示模型对数据的拟合更好。由于对差值进行平方，RMSE 对较大误差的惩罚更重，因此对异常值特别敏感，这使其成为识别显著预测差异的宝贵工具。

```python
import numpy as np

rmse = np.sqrt(mse)
print("Root Mean Squared Error:", rmse)
```

### 时间序列的高级主题

#### 用于业务预测的 Prophet：

Prophet 是一种基于加法模型的时间序列数据预测过程，其中非线性趋势通过年度、每周和每日季节性以及节假日效应进行拟合。它最适合用于具有强季节性效应和多个历史季节数据的时间序列。

```python
from prophet import Prophet

df = data.reset_index().rename(
    columns={"Date": "ds", "Temperature": "y"}
)
model = Prophet()
model.fit(df)

##### Future predictions
future = model.make_future_dataframe(periods=30)
forecast = model.predict(future)
model.plot(forecast)
```

#### 深度学习模型：

使用 RNN、LSTM 或 GRU 进行复杂的时间序列预测任务。

### 时间序列分析的实际应用

1.  金融：股票价格预测，投资组合优化。

2.  零售：需求预测，库存管理。

3.  医疗保健：患者监测，疾病传播预测。

4.  天气：温度预测，气候建模。

### 章节总结

*   时间序列分析对于分析顺序数据点和进行预测至关重要。

*   关键概念包括趋势、季节性、噪声和平稳性。

*   必备的 Python 库：Pandas、Matplotlib、statsmodels、scikit-learn 和 Prophet。

*   主要分析技术：

    *   分解为趋势、季节性和残差分量

    *   平稳性检验和差分

    *   自相关和偏自相关分析

*   流行的预测模型：

    *   用于统计建模的 ARIMA 和 SARIMA

    *   包括线性回归在内的机器学习方法

    *   Prophet 和深度学习等高级方法

*   模型评估指标包括 MAE、MSE 和 RMSE

*   应用范围涵盖金融、零售、医疗保健和天气预测

## 无监督学习

### 无监督学习简介



无监督学习是机器学习的一个分支，处理的是未标记的数据。在监督学习中，每个数据点都有一个对应的标签，而无监督学习算法则旨在没有关于正确输出应是什么的明确指导的情况下，发现数据中隐藏的模式或结构。

无监督学习的常见目标包括：

*   聚类：将相似的数据点分组在一起（例如，客户细分）。
*   降维：将具有许多特征的数据简化为更少的变量，同时保留基本信息（例如，特征压缩）。
*   异常（离群点）检测：识别不符合预期模式的数据点（例如，欺诈检测）。
*   密度估计：建模数据点的分布方式（例如，识别密集与稀疏区域）。
*   关联规则挖掘：在大型数据集中发现变量之间有趣的关系（例如，购物篮分析）。

因为未标记的数据通常很丰富，所以在手动标记成本高昂或不切实际的领域（例如，社交媒体数据分析、大规模物联网传感器、基因组学），无监督学习至关重要。

### 监督学习与无监督学习的关键区别

1.  标签
    *   监督学习：需要标记数据，其中每个样本都有一个已知的目标输出（例如，“猫”与“狗”）。
    *   无监督学习：在未标记数据上操作，无需标签即可搜索潜在模式。

2.  目标
    *   监督学习：学习一个将输入映射到输出的函数，最小化损失函数（例如，均方误差）。
    *   无监督学习：发现数据中的内在结构（例如，聚类、潜在因子、离群点）。

3.  示例
    *   监督学习：回归（预测房价）、分类（垃圾邮件检测）。
    *   无监督学习：聚类（`K-Means`、`DBSCAN`）、降维（`PCA`、因子分析）、异常检测（`Isolation Forest`）。

### 无监督学习方法的类型

1.  聚类：将数据分组，使得每个簇内的点彼此之间比与其他簇中的点更相似。常见算法：`K-Means`、层次聚类、`DBSCAN`、高斯混合模型。
2.  降维：在保留重要数据结构或方差的同时减少特征数量。常见算法：主成分分析（`PCA`）、`t-SNE`、`UMAP`、因子分析。
3.  密度估计：建模数据的分布（例如，高斯混合模型、核密度估计）。
4.  异常（离群点）检测：识别与大多数数据显著偏离的异常观测值。常见方法：`Isolation Forest`、局部离群因子、单类 SVM。
5.  关联规则挖掘：揭示频繁项集和变量之间有趣的关系（例如，`Apriori`、`FP-Growth`）。

### 聚类

聚类是一种关键的无监督学习方法，用于识别数据中的自然分组。应用包括客户细分、主题建模和图像压缩。

#### K-Means 聚类

`K-Means` 通过最小化每个数据点与其簇质心之间的平方距离之和，将数据划分为 k 个簇。

*   初始化 k 个簇中心（通常是随机的）。
*   将每个数据点分配给最近的质心。
*   将质心重新计算为已分配点的均值。
*   重复直到收敛。

优点：
*   简单、快速，并且对球形簇效果良好。

缺点：
*   需要预先指定 k。
*   对离群点和质心初始化敏感。

##### Python 中的 K-Means 聚类示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans
from sklearn.datasets import make_blobs

###### Generate synthetic data with 3 clusters
X, y = make_blobs(n_samples=300, centers=3, random_state=42)

###### Fit K-Means with k=3
kmeans = KMeans(n_clusters=3, random_state=42)
kmeans.fit(X)

###### Get cluster assignments and cluster centers
labels = kmeans.labels_
centers = kmeans.cluster_centers_
```

可视化聚类：以下代码片段使用 matplotlib 可视化聚类和质心。

```python
###### Plot the clusters
plt.figure(figsize=(8, 6))
plt.scatter(X[:, 0], X[:, 1], c=labels, cmap='viridis', alpha=0.6)
plt.scatter(centers[:, 0], centers[:, 1],
    c='red',
    marker='X', s=200,
    label='Centroids')
plt.title('K-Means Clustering on Synthetic Data')
plt.legend()
plt.show()
```

输出：

![](img/image_rsrc9K8.jpg)

使用 K-Means 聚类的合成数据可视化。

#### 层次聚类

层次聚类通过自底向上（凝聚）或自顶向下（分裂）的方法构建簇的层次结构。在凝聚聚类中：

1.  每个点最初都作为自己的簇。
2.  合并两个最近的簇。
3.  重复直到只剩下一个簇。

树状图直观地表示了在不同距离阈值下的簇合并情况。

优点：
*   无需预先指定簇的数量。
*   树状图有助于决定合适的截断点。

缺点：
*   计算成本高（通常是 O(n2) 或更差）。
*   对连接方法的选择敏感（例如，单连接、全连接、平均连接、Ward）。

##### Python 中的层次聚类示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import AgglomerativeClustering
from sklearn.datasets import make_blobs
from scipy.cluster.hierarchy import dendrogram, linkage

##### Generate synthetic data
X, y = make_blobs(n_samples=100, centers=3, random_state=42)

###### Perform linkage for dendrogram
Z = linkage(X, method='ward')
```

可视化树状图：以下代码片段使用 matplotlib 绘制层次聚类树状图。

```python
###### Plot the dendrogram
plt.figure(figsize=(10, 6))
dendrogram(Z)
plt.title('Hierarchical Clustering Dendrogram')
plt.xlabel('Sample index')
plt.ylabel('Distance')
plt.show()
```

输出：

![](img/image_rsrc9K9.jpg)

#### 凝聚聚类

让我们以具有 3 个簇的凝聚聚类为例。scikit-learn 中的 `AgglomerativeClustering` 类允许你指定簇的数量和连接方法（例如，Ward、单连接、全连接、平均连接）。

```python
##### Perform agglomerative clustering with 3 clusters
    # *** Import the necessary libraries here ***
    hc = AgglomerativeClustering(n_clusters=3,
                                affinity='euclidean',
                                linkage='ward')
    labels_hc = hc.fit_predict(X)

    # Plot the clusters
    plt.figure(figsize=(8, 6))
    plt.scatter(X[:, 0], X[:, 1], c=labels_hc, cmap='viridis', alpha=0.6)
    plt.title('Agglomerative Clustering (n_clusters=3)')
    plt.show()
```

输出：

![](img/image_rsrc9KA.jpg)

![](img/image_rsrc9KA.jpg)

凝聚聚类 (n_clusters=3)

#### DBSCAN

`DBSCAN` 代表基于密度的带噪声应用空间聚类，是一种围绕密集区域创建簇并将低密度区域中的点标记为离群点的方法。

*   核心点在距离 `eps` 内至少有 `min_samples` 个邻居。
*   核心点 `eps` 范围内的所有点都属于该核心点的簇。
*   无法从任何核心点到达的点是离群点（标签 = -1）。

优点：
*   自动发现簇的数量。
*   可以发现任意形状的簇。
*   对离群点鲁棒。

缺点：
*   需要仔细选择 `eps` 和 `min_samples`。
*   对于具有不同密度的高维数据，处理起来不那么直接。

##### Python 中的 DBSCAN 示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.cluster import DBSCAN
from sklearn.datasets import make_moons
from sklearn.preprocessing import StandardScaler

###### Generate moon-shaped data
X, y = make_moons(n_samples=300, noise=0.05, random_state=42)

###### Scale the data
X_scaled = StandardScaler().fit_transform(X)

###### DBSCAN clustering
dbscan = DBSCAN(eps=0.3, min_samples=5)
labels_db = dbscan.fit_predict(X_scaled)

###### Plot the clusters
```




plt.figure(figsize=(8, 6))

plt.scatter(X_scaled[:, 0], X_scaled[:, 1], c=labels_db, cmap='plasma', alpha=0.6)

plt.title('DBSCAN 聚类应用于月牙形数据')

plt.show()

输出：

![](img/image_rsrc9KB.jpg)

ROC 曲线

### 降维

高维数据集可能导致计算效率低下和“维度灾难”，即距离变得不那么有意义。降维技术将数据投影到低维空间，同时保留重要的方差或结构。

## 主成分分析（PCA）

PCA 是一种经典的线性方法。它识别出能解释数据中最大方差的方向（主成分）。

1.  标准化特征（均值 = 0，方差 = 1）。

2.  计算协方差矩阵。

3.  计算协方差矩阵的特征值/特征向量。

4.  选择前 k 个特征向量（主成分）。

5.  将数据投影到这些主成分上。

优点：

*   简单、快速、应用广泛。

*   适用于降噪和 2D/3D 可视化。

缺点：

*   假设数据是线性的。

*   主成分可能难以解释。

##### Python 中的 PCA 示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA
from sklearn.datasets import load_iris

###### Load the Iris dataset
iris = load_iris()
X = iris.data
y = iris.target

###### Apply PCA to reduce to 2 principal components
pca = PCA(n_components=2)
X_pca = pca.fit_transform(X)

###### Plot the result in 2D
plt.figure(figsize=(8, 6))
plt.scatter(X_pca[:, 0], X_pca[:, 1], c=y, cmap='viridis', alpha=0.7)
plt.xlabel('Principal Component 1')
plt.ylabel('Principal Component 2')
plt.title('PCA on Iris Dataset')
plt.colorbar(label='Target Class')
plt.show()
```

输出：

![](img/image_rsrc9KC.jpg)

鸢尾花数据集的 PCA 可视化。

PCA 在第 25 章有更详细的介绍。

#### t-SNE（t-分布随机邻域嵌入）

t-SNE 是一种非线性技术，特别适用于将高维数据可视化为 2D 或 3D。它通过将局部距离转换为条件概率来保留局部结构，通常能比 PCA 揭示更细微的聚类结构。

*   广泛用于自然语言处理和图像嵌入的数据探索。

*   计算成本高，对超参数（如困惑度）敏感。

#### 因子分析

因子分析是另一种降维方法，旨在用少数几个潜在因子来解释多个观测变量。它在心理测量学、金融和社会科学等领域被广泛应用。

*   每个观测变量被建模为少数几个公共潜在因子的线性组合加上一个误差项。

*   有助于揭示导致观测到的相关性的隐藏结构。

与 PCA 的区别：

*   因子分析通过分离共享（公共）方差和独特方差来显式地建模协方差结构。

*   PCA 侧重于捕获最大的总体方差，而不区分共享与独特成分。

优点：

*   对于特定领域的潜在结构，通常更具可解释性。

缺点：

*   假设一个特定的概率模型。

*   需要领域专业知识来解释因子。

##### Python 中的因子分析示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.decomposition import FactorAnalysis

###### Load the Iris dataset
iris = load_iris()
X = iris.data  # shape = (150, 4)
y = iris.target

###### Apply Factor Analysis to reduce to 2 factors
fa = FactorAnalysis(n_components=2, random_state=42)
X_fa = fa.fit_transform(X)

###### Plot the result in 2D
plt.figure(figsize=(8, 6))
plt.scatter(X_fa[:, 0], X_fa[:, 1], c=y, cmap='viridis', alpha=0.7)
plt.xlabel('Factor 1')
plt.ylabel('Factor 2')
plt.title('Factor Analysis on Iris Dataset')
plt.colorbar(label='Target Class')
plt.show()
```

输出：

![](img/image_rsrc9KD.jpg)

鸢尾花数据集的因子分析可视化。

从图中我们可以看到，鸢尾花数据集根据因子分析识别出的潜在因子聚类成不同的组。不同物种之间的分离表明，所选特征有效地捕获了数据内的变异性。这种可视化突出了不同鸢尾花物种之间的关系和相似性，展示了因子分析在降维和揭示潜在模式方面的有效性。

因子分析在第 26 章有更详细的介绍。

### 密度估计

密度估计对数据的概率分布进行建模。一个例子是高斯混合模型（GMM），它假设数据来自多个高斯分布的混合。

#### 高斯混合模型（GMM）

高斯混合模型类似于 K-Means 的更灵活版本，其中每个聚类是一个高斯分布。期望最大化（EM）算法迭代更新混合参数，以最大化数据的似然性。

优点：

*   具有概率解释。

*   可以通过协方差矩阵对具有各种形状的聚类进行建模。

缺点：

*   假设聚类是高斯分布。

*   对初始化敏感；可能收敛到局部最小值。

##### Python 中的 GMM 示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.mixture import GaussianMixture
from sklearn.datasets import make_blobs

###### Generate synthetic data with 3 blobs
X, y = make_blobs(n_samples=300, centers=3, random_state=42)

###### Fit a GMM with 3 components
gmm = GaussianMixture(n_components=3, random_state=42)
gmm.fit(X)
labels_gmm = gmm.predict(X)

###### Plot the clusters
plt.figure(figsize=(8, 6))
plt.scatter(X[:, 0], X[:, 1], c=labels_gmm, cmap='viridis', alpha=0.7)
plt.title('Gaussian Mixture Model Clustering')
plt.show()
```

输出：

![](img/image_rsrc9KE.jpg)

高斯混合模型在合成数据上的聚类。

### 异常检测

异常或离群点检测侧重于发现与大多数其他数据点显著偏离的数据点。此类数据可能表示欺诈、故障或异常事件。

#### 孤立森林

孤立森林通过随机划分特征空间来隔离离群点。“更容易隔离”的点具有更高的异常分数。

优点：

*   可扩展到高维数据。

*   如果使用足够多的估计器（树），则具有鲁棒性。

缺点：

*   如果树的数量不大，随机性可能导致结果变化。

*   污染参数的调整可能比较棘手。

##### Python 中的孤立森林示例

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.ensemble import IsolationForest

###### Create synthetic data with outliers
rng = np.random.RandomState(42)
X_inliers = 0.3 * rng.randn(100, 2)
X_inliers = np.r_[X_inliers + 2, X_inliers - 2]  # Shifted inliers
X_outliers = rng.uniform(low=-4, high=4, size=(20, 2))
X = np.r_[X_inliers, X_outliers]

###### Fit the Isolation Forest
iso_forest = IsolationForest(contamination=0.1, random_state=42)
iso_forest.fit(X)

###### Get the anomaly scores and predictions
labels_if = iso_forest.predict(X)  # 1 for inliers, -1 for outliers
scores_if = iso_forest.decision_function(X)

###### Plot the results
plt.figure(figsize=(8, 6))
plt.scatter(X[:, 0], X[:, 1], c=labels_if, cmap='coolwarm', alpha=0.7)
plt.title('Isolation Forest Anomaly Detection')
plt.show()
```

输出：

![](img/image_rsrc9KF.jpg)

孤立森林在合成数据上的异常检测。




从图中可以看出，孤立森林算法有效地识别了合成数据集中的异常点。大多数数据点（红色标记）聚集在一起，代表正常行为，而离群点（蓝色标记）则明显与主体群分离。这种分离突显了模型准确隔离和检测异常实例的能力，展示了其在无监督异常检测任务中的有效性。

### 关联规则挖掘

关联规则挖掘旨在发现大型事务数据集中项目之间有趣的关系。例如，在超市场景中，它可以揭示“牛奶”和“面包”经常出现在同一个购物篮中。

#### Apriori 算法（概念）

1.  识别超过最小支持度阈值的频繁项集。

2.  从这些项集中生成超过最小置信度阈值的关联规则。

优点：

*   逻辑直接，结果易于解释。

缺点：

*   对于大型数据集，计算成本可能很高。

*   需要领域知识来有意义地解释和筛选结果。

（对于实际实现，可以使用 Python 中的 `mlxtend` 库。）

### 无监督学习的最佳实践

*   数据预处理：如果特征的尺度差异很大，请进行归一化或标准化。如果异常值阻碍了 K-Means 等算法，请仔细处理它们。

*   参数调优：

    *   使用肘部法则或轮廓系数选择 K-Means 中的 `k`。

    *   根据领域知识或启发式方法选择 DBSCAN 的 `eps` 和 `min_samples`。

*   算法选择：

    *   K-Means 适用于已知 `k` 的球形簇。

    *   层次聚类适用于基于树状图的方法和灵活的停止标准。

    *   DBSCAN 适用于任意形状的簇和自动异常检测。

    *   PCA 用于线性降维；因子分析用于潜在变量；t-SNE 用于复杂流形可视化。

*   验证：

    *   使用内部指标（例如，轮廓系数）或外部领域知识。

    *   可视化检查（2D/3D）对于簇验证通常至关重要。

*   可解释性：研究簇质心、因子载荷或主成分，以提供有意义的领域特定见解。

*   迭代过程：无监督分析本质上是探索性的——需要不断优化、重新运行和验证。

### 现实世界应用

*   客户细分（市场营销）：聚类（例如，K-Means，GMM）用于将客户分组以制定针对性策略。

*   主题建模（自然语言处理）：对词嵌入进行聚类或使用 LDA 在大型文本语料库中发现潜在主题。

*   高维数据（生物信息学）：对基因表达数据进行 PCA、因子分析或 t-SNE。

*   异常检测（金融/IT）：孤立森林或 LOF 用于发现欺诈交易或异常网络流量。

*   购物篮分析（零售）：Apriori 或 FP-Growth 用于发现共同购买趋势。

### 章节总结

无监督学习提供了一套丰富的工具集，用于从无标签数据中提取结构和见解：

*   聚类（K-Means，层次聚类，DBSCAN）基于相似性发现自然分组。

*   降维（PCA，因子分析，t-SNE）有助于处理大型特征空间、降低噪声和可视化。

*   密度估计（高斯混合模型）建模概率分布，用于聚类或异常检测。

*   异常检测（孤立森林）标记异常观测值。

*   关联规则挖掘（Apriori）从事务数据中提取频繁项集和关系。

因子分析通过建模解释观测相关性的隐藏因素，提供了一种可解释的降维方法。最佳算法和超参数始终取决于数据集的具体情况和目标。迭代、实验和领域专业知识在无监督机器学习中至关重要。

## 主成分分析（PCA）

### PCA 概述

主成分分析（PCA）是数据分析和机器学习中广泛使用的降维技术。高维数据集通常包含冗余或噪声特征，使得可视化和下游建模具有挑战性。PCA 通过找到一组新的、更小的正交特征（主成分）来解决这个问题，这些特征捕获了原始数据中的大部分方差。通过降低维度，PCA 有助于提高模型效率、减少过拟合，并简化探索性数据分析和可视化。

在本文中，我们将探讨 PCA 的理论基础、工作原理、如何使用流行库在 Python 中实现它，以及如何解释和评估结果。

### 什么是 PCA？

PCA 将一组可能相关的特征转换为数量更少的线性不相关特征，称为主成分。这些成分按它们解释的数据方差量排序：

1.  第一主成分（PC1）：特征空间中数据变化最大的方向。

2.  第二主成分（PC2）：与第一主成分正交的最大方差方向。

3.  后续主成分（PC3，PC4，…）：与所有先前计算的成分正交的最大方差方向。

因此，如果你有一个包含 `n` 个特征的数据集，PCA 最多可以生成 `n` 个主成分。然而，通常只需要前几个成分就能捕获大部分方差，从而在保留大部分信息的同时降低维度。

### 数学基础

PCA 的核心步骤是：

*   标准化（可选但通常推荐）：

    由于 PCA 受特征尺度影响，通常的做法是标准化特征，使每个特征的均值为 0，标准差为 1。

*   计算协方差矩阵：

    给定一个包含 `m` 个样本和 `n` 个特征的数据集 `X`，假设数据已中心化（每个特征的均值为零）。协方差矩阵 `Σ` 为：

    $$\Sigma = \frac{1}{m-1} X^T X$$

    这个 `n x n` 矩阵衡量特征之间的成对协方差。

*   特征分解：

    求解 `Σ` 的特征值和特征向量：

    `Σv_i = λ_i v_i`

    其中 `v_i` 是第 `i` 个特征向量，`λ_i` 是对应的特征值。

    特征向量对应于主成分方向。特征值表示每个主成分解释的方差大小。

*   选择前几个主成分：

    将特征值按降序排序。与最大特征值对应的特征向量就是解释最多方差的主成分。

*   将数据投影到主成分上：

    一旦你有了主成分（特征向量），将原始数据投影到这些新轴上：

    `X_reduced = X V_k`

    其中 `V_k` 是前 `k` 个特征向量的矩阵，且 `k < n`。

### 何时使用 PCA

PCA 在以下情况下很有用：

*   降低维度：减少特征数量以提高计算效率或防止过拟合。

*   数据可视化：将高维数据表示为 2D 或 3D 以进行探索性分析。

*   降低噪声：识别变化最大的方向有助于过滤噪声，假设噪声对应于低方差方向。

*   预处理：在聚类等建模技术之前，PCA 可以简化结构。

然而，PCA 假设线性关系，并且主成分是最大方差的方向。对于方差不对应有意义结构的数据（例如，具有非线性模式的数据），它可能不是理想的选择。

### PCA 的步骤和概念

#### 数据矩阵

##### 定义。

假设我们有一个包含 `n` 个观测值（行）和 `p` 个变量（列）的数据集。该数据集可以用矩阵 `X` 表示：



$$\mathbf{X} = \begin{bmatrix} x_{11} & x_{12} & \cdots & x_{1p} \\ x_{21} & x_{22} & \cdots & x_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ x_{n1} & x_{n2} & \cdots & x_{np} \end{bmatrix},$$

其中每一行代表一个观测样本，每一列代表一个变量。

### 目标

PCA 的目标是在尽可能保留数据变异（信息）的前提下，降低数据的维度（从 p 维降至一个更小的维度）。

### 数据中心化（以及有时的缩放）

#### 中心化

为准备进行 PCA，我们通常通过减去每个变量的均值来对其进行中心化。设`μj`为第 j 列的均值：

$$\mu_j = \frac{1}{n} \sum_{i=1}^{n} x_{ij}.$$

那么`xij`的中心化值为：

`xij(中心化后) = xij - μj`。

这确保了每个变量的均值为零。

#### 缩放（可选）

如果变量的尺度差异很大，我们通常会进行标准化（缩放至单位方差），以确保每个变量对分析的贡献相等。这并非总是必需的，但当变量的单位或量级差异显著时，这是常见的做法。

### 协方差矩阵

中心化后，我们构建协方差矩阵。如果`Xcentered`表示中心化后的数据矩阵，那么协方差矩阵`Σ`为：

$$\mathbf{\Sigma} = \frac{1}{n - 1} \bigl( \mathbf{X}_{\text{centered}}^{\top}\mathbf{X}_{\text{centered}} \bigr),$$

其中`Σ`是一个 p × p 的矩阵。`Σ`的对角线元素是每个变量的方差，非对角线元素是变量对之间的协方差。

### 特征值与特征向量

PCA 通过寻找新的轴（主成分）来捕捉数据中最大方差的方向。这些方向是通过对协方差矩阵`Σ`进行特征分解得到的。我们求解特征方程：

`det(Σ - λI) = 0`，

得到特征值

`λ1 ≥ λ2 ≥ ⋯ ≥ λp`

以及对应的特征向量

`v1, v2, …, vp`。

每个特征值`λk`代表第 k 个主成分所捕捉到的方差量，每个特征向量`vk`则指示该成分在原始特征空间中的方向。

### 主成分（PCs）

#### 定义

主成分（PCs）是原始变量的线性组合，其方向旨在捕捉尽可能大的方差。第 k 个主成分与第 k 大特征值`λk`对应的特征向量`vk`相关联。

#### 计算

对于观测样本 i，其在第 k 个主成分上的得分由下式给出：

`PCik = vk⊤xi(中心化后)`，

其中`xi(中心化后)`是中心化矩阵的第 i 行，`vk`是第 k 个特征向量。

#### 排序

主成分按其特征值降序排列，因此：

`PC1`捕捉的方差最多，`PC2`次之，…

### 得分与载荷

#### 得分

得分是数据点在新主成分空间中的坐标。换句话说，它们是每个观测样本 i 和成分 k 对应的`PCik`值。二维或三维的得分图通常能揭示数据中的结构或聚类。

#### 载荷

载荷对应于特征向量的元素。它们描述了每个原始变量对每个主成分的贡献程度。对于给定成分具有较大（正或负）载荷的变量，对该成分有很强的影响。

### 解释方差

每个特征值`λk`表示第 k 个主成分所捕捉到的方差量。第 k 个成分解释的总方差比例为：

$$\text{解释方差比例}(k) = \frac{\lambda_k}{\sum_{j=1}^{p} \lambda_j}.$$

通常使用碎石图或累积方差图来决定保留多少个主成分（例如，保留足够解释至少 90%方差的成分）。

### 降维

#### 为什么要降维？

*   可视化：将数据降至二维或三维有助于直观解释。

*   降噪：方差较低的成分通常包含噪声。

*   效率：更少的维度可以使后续任务（例如聚类、分类）更易处理。

#### 投影

为了保留 m < p 个主成分，我们构建：

`Xreduced = XcenteredVm`，

其中`Vm`包含与最大的 m 个特征值对应的 m 个特征向量（每个大小为 p × 1）。

### 可视化与解释

#### 得分图

`PC1`与`PC2`（以及可能的`PC3`）的散点图可以揭示观测样本之间的聚类、异常值或其他模式。

#### 载荷图或双标图

在双标图中，你将得分（代表观测样本）和载荷（代表变量）绘制在同一空间中。这显示了哪些变量对点的分离有强烈影响。

### 在 Python 中实现 PCA

我们将使用 NumPy、pandas 和 scikit-learn 的典型工作流程。对于可视化，我们可能会使用 matplotlib 或 seaborn。

#### 前提条件

```
pip install numpy pandas scikit-learn matplotlib
```

#### 示例场景

假设我们有一个包含多个连续特征的数据集，我们希望将其降至两个主成分以进行可视化。我们将使用鸢尾花数据集，该数据集包含 150 个样本，每个样本有四个特征，代表鸢尾花的不同测量值。目标是将该数据集的维度从四个特征降至两个主成分，以可视化数据并可能揭示潜在的模式或聚类。

#### 逐步 PCA 流程

##### 导入库并加载数据

在这一步，我们导入必要的库并加载数据集。本例中我们将使用 scikit-learn 中的鸢尾花数据集。

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

###### 示例：加载数据集（例如鸢尾花）
from sklearn.datasets import load_iris
data = load_iris()
X = data.data
y = data.target
feature_names = data.feature_names
```

##### 标准化数据

PCA 对特征尺度敏感，因此在应用 PCA 之前对数据进行标准化很重要。

```python
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

这确保了所有特征对 PCA 的贡献相等。

##### 拟合 PCA

我们创建一个 PCA 对象并将其拟合到标准化后的数据。

```python
pca = PCA(n_components=2)  # 降至 2 个成分
X_pca = pca.fit_transform(X_scaled)
```

`n_components=2`意味着我们想要前两个主成分。`X_pca`是特征更少（现在形状为(m, 2)）的转换后数据集。

##### 结果与解释

我们可以打印解释方差比例和主成分，以了解每个成分捕捉了多少方差以及成分的方向。

```python
print("解释方差比例:", pca.explained_variance_ratio_)
print("主成分:")
print(pca.components_)
```

输出：

```
解释方差比例: [0.72962445 0.22850762]
主成分:
[[ 0.52106591 -0.26934744  0.5804131   0.56485654]
 [ 0.37741762  0.92329566  0.02449161  0.06694199]]
```

*   `pca.explained_variance_ratio_`告诉你每个主成分解释了多少方差。

*   `pca.components_`给出了主成分在原始特征方面的方向（载荷）。

#### 可视化

我们可以绘制数据投影到前两个主成分上的图，以可视化降维后的数据集。

```python
plt.figure(figsize=(8,6))
plt.scatter(X_pca[:,0], X_pca[:,1], c=y, cmap='viridis')
plt.xlabel('PC1')
plt.ylabel('PC2')
plt.title('数据投影到前两个主成分上')
plt.colorbar(label='类别')
plt.show()
```

输出：

![](img/image_rsrc9KG.jpg)

第一主成分

这显示了数据点在前两个主成分方面的排列方式，可能揭示了在原始特征空间中不可见的聚类或模式。

### 解释 PCA 结果

#### 解释方差比例



这表示每个主成分捕获了数据集中总方差的多少。例如，如果 `pca.explained_variance_ratio_ = [0.5, 0.2]`，这意味着第一个成分解释了 50%的方差，第二个解释了 20%，两者共同解释了 70%。

可视化解释方差：解释方差比率的累积和可以帮助确定保留多少个成分。

```python
explained_variance = pca.explained_variance_ratio_
n_components = len(explained_variance)
sns.set(style="whitegrid")
plt.figure(figsize=(8, 6))
components = np.arange(1, n_components + 1)
plt.bar(components, explained_variance,
        color='skyblue', edgecolor='black')
plt.xlabel('Principal Component', fontsize=14)
plt.ylabel('Explained Variance Ratio', fontsize=14)
plt.title('Explained Variance by Principal Components', fontsize=16)
plt.xticks(components)
##### Add text labels on top of each bar
for i, v in enumerate(explained_variance):
    plt.text(components[i] - 0.1, v + 0.01, f"{v:.2f}", fontsize=12)
plt.show()
```

输出：

![](img/image_rsrc9KH.jpg)

主成分解释方差

从图中我们可以看到，第一个主成分占数据方差的 73%，表明它捕获了最显著的模式。

第二个成分解释了 23%的方差，提供了额外信息，但程度较小。

第三个和第四个成分分别只解释了 4%和 1%的方差，表明它们对数据整体结构的影响微乎其微。这种分布意味着数据的大部分变异性由前两个主成分捕获，从而可以在保留大部分重要信息的同时进行降维。

#### 载荷（成分）：

主成分是原始特征的线性组合。成分矩阵显示了哪些特征对每个主成分贡献最大。在某个成分中具有较大绝对值的特征，在定义该主成分时更具影响力。

#### 选择成分数量：

一种常见的方法是保留足够数量的主成分，以解释所需的方差量（例如，90%或 95%）。

```python
pca = PCA().fit(X_scaled)
cumsum = np.cumsum(pca.explained_variance_ratio_)
d = np.argmax(cumsum >= 0.95) + 1
print("Number of components to explain 95% variance:", d)
```

#### 碎石图：

碎石图是特征值（或解释方差）与主成分编号的折线图。它通过寻找“肘部”点（即添加更多成分不再显著增加方差的点）来帮助确定合适的成分数量。它显示了两个关键信息：

*   单个方差（蓝线）：显示每个主成分解释了多少方差
*   累积方差（红线）：显示随着成分增加所解释的总方差

```python
plt.figure(figsize=(10, 6))
plt.plot(range(1, len(pca.explained_variance_ratio_) + 1),
         pca.explained_variance_ratio_, 'bo-')
plt.plot(range(1, len(pca.explained_variance_ratio_) + 1),
         np.cumsum(pca.explained_variance_ratio_), 'ro-')
plt.xlabel('Principal Component')
plt.ylabel('Explained Variance Ratio')
plt.title('Scree Plot')
plt.legend(['Individual', 'Cumulative'])
plt.grid(True)
plt.show()
```

![](img/image_rsrc9KJ.jpg)

显示每个主成分解释方差的碎石图

##### 如何解读

1.  在蓝线中寻找曲线开始趋于平缓的“肘部”点
2.  这个点表明从哪里开始，添加额外成分带来的收益开始递减
3.  红线帮助你确认所选成分解释了总方差的百分比

##### 关键点

*   肘部之前的成分通常捕获了最重要的模式
*   一个常见的经验法则是选择足够数量的成分来解释 80-90%的方差
*   确切要保留的成分数量通常取决于你的具体用例和要求

##### 使用管道的示例：

```python
from sklearn.pipeline import Pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split, cross_val_score

X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)

pipeline = Pipeline([
    ('pca', PCA(n_components=2)),
    ('clf', LogisticRegression())
])

scores = cross_val_score(pipeline, X_train, y_train, cv=5)
print("CV Accuracy with PCA:", np.mean(scores))

###### Fit final model and evaluate on test set
pipeline.fit(X_train, y_train)
test_score = pipeline.score(X_test, y_test)
print("Test Accuracy with PCA:", test_score)
```

通过将数据集从四个特征（在鸢尾花数据集中）减少到两个主成分，我们可能简化了逻辑回归模型的问题。结果会因数据集而异。

### 局限性与替代方案

#### 局限性：

*   PCA 是一种线性方法；它可能无法捕获复杂的非线性关系。
*   PCA 成分可能更难解释，因为它们是原始特征的组合。
*   如果你的目标是在原始特征空间中保持可解释性，PCA 可能不是最佳选择。

#### 替代方案：

*   核 PCA：在变换后的特征空间中应用 PCA 以捕获非线性模式。
*   t-SNE 或 UMAP：更适合可视化复杂数据集的非线性降维方法。
*   自编码器：基于深度学习的非线性降维方法。

### 最佳实践

1.  标准化数据：在应用 PCA 之前缩放特征，特别是当它们具有不同的单位或范围时。
2.  评估解释方差：根据你希望保留的方差量来选择成分数量。
3.  检查主导成分：如果一两个成分解释了大部分方差，请分析原因。这可能表明存在主导特征或相关性。
4.  使用领域知识：PCA 不考虑目标变量。考虑降维是否符合你问题的领域和可解释性要求。

### 章节总结

从一个数据矩阵开始：

1.  对每个变量进行中心化（并可选地缩放）。
2.  计算协方差矩阵 Σ。
3.  对 Σ 进行特征分解，找到特征值 λk 和特征向量 vk。
4.  主成分（PCs）由这些特征向量确定。
5.  得分显示观测值如何映射到这些成分上；载荷显示变量贡献的强度。
6.  解释方差比率有助于决定保留多少个成分。

## 支持向量机（SVM）

### 引言与历史背景

支持向量机（SVM）是一族监督学习算法，用于分类、回归和异常值检测。最初由弗拉基米尔·瓦普尼克及其同事在 20 世纪 60 年代提出概念，SVM 在 90 年代随着优化技术（如序列最小优化）的改进和核方法的引入而声名鹊起。

其核心依赖于超平面、间隔和支持向量等几何概念来实现高预测性能。其在统计学习理论方面的坚实理论基础使其成为机器学习工具箱中的主力，尤其适用于涉及高维或复杂数据的问题。

### 什么是超平面？

超平面是一个几何概念，它将“平面”或“线”的概念推广到更高维度：

*   在二维空间中，超平面是一条线（一维边界）。
*   在三维空间中，超平面是一个实际的平面（二维边界）。
*   在 d 维空间中，超平面是一个(d−1)维的边界。



形式上，在一个 d 维特征空间中，超平面可以描述为满足以下条件的点集`x`：

`w ⋅ x + b = 0`

其中：

*   `w`是超平面的 d 维法向量（权重向量），
*   `b`是标量偏置项，
*   `⋅`表示该 d 维空间中的点积。

在支持向量机的背景下，这个超平面是用于分离不同类别数据点（在分类任务中）或拟合特征与目标值之间关系（在回归任务中）的决策边界。

### 最大间隔分类器

#### 间隔的概念

给定一个分离两个类别的超平面，间隔定义为超平面到两侧最近数据点（即属于不同类别的点）的距离。最大间隔分类器旨在使这个距离尽可能大，从而最大化间隔。

#### 为何要最大化间隔？

最大化间隔的原因植根于泛化理论。更大的间隔意味着决策边界对数据中的小扰动或噪声不那么敏感，从而提高了模型正确分类未见数据的能力（即更好的泛化性能）。

#### 与 SVM 的关系

最大间隔分类器的概念是 SVM 方法的基础。如果数据是完全可分的，理想的分类器是能产生两个类别之间最大间隔（间隔）的那个。如果数据不是完全可分的，这个概念就扩展到软间隔 SVM，它在最大化间隔与允许一些误分类或间隔违反（针对噪声数据）之间取得平衡。

### 用于分类的 SVM：数学公式

#### 硬间隔（线性可分）SVM

考虑一个二元分类问题，标签`yi ∈ {−1, +1}`，其中`i = 1, 2, …, n`。如果数据是线性可分的，则存在至少一个超平面：

`w ⋅ x + b = 0`

将正类（`y = +1`）与负类（`y = −1`）分隔在两侧。

测试点`x`的分类规则：

`ŷ(x) = sign(w ⋅ x + b)`

##### 确保正确分类

为确保每个训练点都在间隔的正确一侧，SVM 施加约束：

`yi(w ⋅ xi + b) ≥ 1, ∀i`

两个超平面`w ⋅ x + b = 1`和`w ⋅ x + b = −1`之间的间隔为`$\frac{2}{\|\mathbf{w}\|}$`。因此，最大化这个间隔等价于最小化`$\frac{1}{2}\|\mathbf{w}\|²$`。

因此，硬间隔 SVM 优化问题为：

```
min_{w, b}  1/2 ||w||²  subject to  yi(w ⋅ xi + b) ≥ 1  ∀i.
```

#### 软间隔 SVM（现实世界适应）

在实践中，由于噪声、类别重叠或异常值，数据通常不是完全可分的。软间隔 SVM 为每个训练样本引入松弛变量`ξi ≥ 0`，以允许间隔违反：

`yi(w ⋅ xi + b) ≥ 1 − ξi, ξi ≥ 0`

然后我们通过参数`C`在最大化间隔与误分类惩罚之间进行权衡：

```
min_{w, b, ξ}  1/2 ||w||² + C Σ_{i=1}^n ξi
```

*   高`C`：对误分类施加重罚，推动模型正确分类大多数训练点（可能导致过拟合）。
*   低`C`：对误分类的重视程度较低，可能增加间隔大小，但有欠拟合的风险。

#### 原始形式与对偶形式

SVM 问题可以表述为原始形式（直接优化`w`、`b`和`ξi`）或使用拉格朗日乘子`αi`的对偶问题。

*   对偶形式通过将优化表示为点积`xi ⋅ xj`，自然地引出了核技巧（在第 5 节讨论）。
*   在实践中，许多流行的求解器由于计算效率和核灵活性而计算对偶问题。

#### 支持向量与稀疏性

在对偶解中，每个训练点`i`对应一个拉格朗日乘子`αi`。在最优解处，大多数`αi = 0`；`αi > 0`的点是支持向量。它们位于间隔上或间隔内，因此“支持”决策边界。决策函数可以写为：

```
ŷ(x) = sign( Σ_{i=1}^n αi yi (xi ⋅ x) + b )
```

因为预测只需要支持向量，所以 SVM 在训练完成后相对节省内存。

### 核方法与核技巧

#### 为何使用核？

现实世界的数据集在其原始特征空间中通常不是线性可分的。核技巧不是手动构建复杂的特征变换，而是隐式地将数据映射到一个（可能非常高维的）特征空间，在该空间中的线性决策边界可能对应于原始空间中的非线性边界。

#### 常用核函数

1.  线性核

    `K(x,z) = x⊤z`

    如果数据在原始特征空间中是线性可分或近似线性可分，则效果良好。

2.  多项式核

    `K(x,z) = (x⊤z+c)d`

    允许多项式决策边界。度`d`和常数`c`必须仔细调整。

3.  RBF（径向基函数）/ 高斯核

    `K(x,z) = exp(−γ∥x−z∥2)`

    高度灵活。`γ`控制核的扩展范围。通常是非线性问题的默认选择。

4.  Sigmoid 核

    `K(x,z) = tanh(α x⊤z+r)`

    与神经网络相关；调整起来可能更棘手。

#### 核选择考虑因素

*   如果数据维度非常高，首先尝试线性核。
*   如果不确定或数据复杂，RBF 通常是一个强有力的默认选择。
*   对于多项式交互，多项式核可以捕获相关的交互，但对于高阶多项式，计算成本可能很高。

### SVM 的扩展

#### 使用 SVM 进行多类分类

SVM 本质上是二元分类器。要处理多个类别（`K > 2`），常见策略包括：

*   一对多（OvR）：训练`K`个独立的二元 SVM，每个 SVM 将一个类别与其他所有类别区分开。
*   一对一（OvO）：训练`$\frac{K(K-1)}{2}$`个 SVM，每个类别对都有自己的分类器。通常使用投票机制来决定最终标签。

#### 支持向量回归（SVR）

支持向量回归使用相同的原理，但针对连续输出`yi ∈ ℝ`。

*   在回归函数周围引入一个`ϵ`-不敏感管，惩罚大于`ϵ`的误差。
*   目标：

    ```
    min_{w, b, ξ}  1/2 ||w||² + C Σ_{i=1}^n (ξi + ξi*)
    ```

    约束条件：

    ```
    yi − f(xi) ≤ ϵ + ξi
    f(xi) − yi ≤ ϵ + ξi*
    ξi, ξi* ≥ 0
    ```

#### 单类 SVM（新颖性/异常值检测）

单类 SVM 学习围绕单个类别数据（例如正常行为）的边界，以检测异常值或异常情况。常用于：

*   欺诈检测，
*   网络安全（入侵检测），
*   机器传感器（预测性维护）。

### 超参数调优与模型选择

#### 关键超参数：`C`、`γ`、核参数

*   `C`：平衡间隔大小和误分类惩罚。
*   `γ`（用于 RBF 核）：控制核的“扩展”；大的`γ`关注较近的点，小的`γ`将影响扩展得更广。
*   多项式核：度`d`和常数`c`。
*   Sigmoid 核：`α`和`r`。

#### 调优技术

1.  网格搜索：使用交叉验证，详尽地评估一组（`C`、`γ`、…）值的性能。
2.  随机搜索：从参数分布中随机采样，在高维空间中通常更有效。
3.  贝叶斯优化：基于模型的搜索（例如高斯过程），以高效探索超参数空间。

#### 交叉验证与性能指标

*   K 折交叉验证：在多个数据折上评估样本外性能，减少性能估计的方差。
*   分类指标：准确率、精确率、召回率、F1 分数、ROC AUC。




*   回归指标（用于 SVR）：MSE、MAE、R2。

### 与其他方法的比较

#### SVM 与逻辑回归

*   SVM：最大化间隔；主要关注边界点（支持向量）。

*   逻辑回归：最大化数据的似然性，提供概率输出（`p(y=1|x)`）。

*   可解释性：线性 SVM 的可解释性与逻辑回归相当，但非线性 SVM 更难解释。

#### SVM 与神经网络

*   数据规模：神经网络在海量数据集上表现出色；SVM 的训练复杂度在数据规模极大时可能成为瓶颈。

*   特征工程：SVM 依赖于核函数的选择；深度网络通常能自动学习特征表示。

*   概率输出：神经网络的输出可解释为概率；SVM 默认不提供概率输出，但可以应用 Platt 缩放等方法。

### 实际应用考量

#### 数据预处理（缩放、归一化）

SVM 对特征的尺度敏感，尤其是在使用非线性核函数时。常见方法：

*   标准化：均值 = 0，方差 = 1。

*   最小-最大归一化：将特征缩放到[0,1]范围。

#### 计算复杂度与可扩展性

*   传统 SVM 训练在最坏情况下的复杂度为 O(n²)或 O(n³)，这限制了其在超大规模数据集上的可行性。

*   近似或在线 SVM 方法（例如，随机梯度方法）可以处理更大的数据。

*   `LIBLINEAR`对于大规模线性 SVM 问题非常高效。

#### 可解释性：线性 SVM 与非线性 SVM

*   线性 SVM：模型系数（`w`）具有一定的可解释性，类似于逻辑回归。

*   非线性 SVM：决策边界位于高维空间，使得直接解释更加困难。LIME 或 SHAP 等工具可以提供近似的解释。

### 优势、局限性与最佳实践

#### 优势

1.  在高维空间中有效：特别适用于文本分类或生物信息学任务。

2.  核函数灵活性：无需显式特征工程即可提供非线性边界。

3.  基于间隔的优化：倾向于生成具有强泛化能力的稳健模型。

4.  稀疏解：仅支持向量起作用，减少了预测时的模型内存占用。

#### 局限性

1.  复杂的参数调优：需要仔细搜索核函数类型和超参数（`C`、`γ`等）。

2.  计算成本：对于大型数据集可能较慢。

3.  非概率输出：如果需要概率估计，则需要额外的校准。

4.  可解释性：对于非线性核函数尤其困难。

### 最佳实践

1.  从线性核函数开始：特别是当数据可能是线性可分或高维时。

2.  默认使用 RBF 核函数：如果数据复杂且你怀疑存在非线性模式，请仔细调整`γ`。

3.  始终进行缩放：标准化或归一化特征，以避免扭曲核函数计算。

4.  使用交叉验证：用于稳健的超参数调优和性能估计。

5.  监控过拟合：较大的`C`或`γ`可能导致过拟合；比较训练集与验证集的准确率。

6.  处理大型数据：对于超大规模数据集，考虑使用近似方法、分块处理或仅线性解。

### 真实世界应用

1.  文本分类：垃圾邮件过滤、情感分析、主题分类。

2.  图像识别：人脸检测、手写数字分类。

3.  生物信息学：基因表达分类、蛋白质功能预测。

4.  金融：股价预测（SVR）、信用评分、欺诈检测。

5.  医疗保健：疾病诊断、医学图像分类、异常值检测。

6.  异常检测：用于异常网络模式、可疑交易的一类 SVM。

### 结论与关键要点

支持向量机利用最大间隔分类器原理和超平面几何，实现了稳健的分类、回归和异常值检测性能。其核技巧能够以计算高效的方式实现非线性决策边界，使其成为跨行业和数据领域的通用方法。

*   超平面：在高维空间中分隔类别或拟合数据的几何边界。

*   最大间隔：通过将决策边界推离最近点来促进更好的泛化。

*   软间隔与松弛变量：针对噪声环境的实际调整。

*   核方法：无需显式特征变换的强大非线性建模。

*   扩展：SVM 可适应回归（SVR）、多类分类和新颖性检测（一类 SVM）。

*   实际使用：需要仔细的超参数调优（`C`、`γ`）和数据预处理（缩放）。

在使用适当的参数调优、数据预处理并意识到计算限制的情况下，SVM 通常能提供最先进的性能，并且仍然是机器学习工具包中的核心技术。

### 实验室：在 Python 中实现和可视化 SVM

下面是一个模块化的 Python 代码示例，演示如何使用 SVM（通过 scikit-learn）在合成数据集上执行二元分类任务。我们将：

1.  生成一个二维数据集以便于可视化。

2.  将数据分割为训练集和测试集。

3.  使用 RBF 核函数训练一个 SVM。

4.  绘制决策边界和间隔。

5.  使用`GridSearchCV`进行简单的超参数调优。

6.  提供简单的练习以供深入探索。

注意：你需要`numpy`、`matplotlib`和`scikit-learn`等库。

#### 1. 设置与数据生成

这里，我们首先使用`sklearn.datasets`模块中的`make_classification`库生成一个分类数据。数据包含 200 条记录。

接下来，我们将数据分割为测试集和训练集。

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.svm import SVC
from sklearn.model_selection import train_test_split, GridSearchCV
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score, classification_report

##### 生成用于轻松绘图的二维分类数据
X, y = make_classification(
    n_samples=200,
    n_features=2,
    n_informative=2,
    n_redundant=0,
    n_clusters_per_class=1,
    random_state=42
)

##### 分割为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

print("训练集大小:", X_train.shape)
print("测试集大小:", X_test.shape)
```

###### 解释

*   `make_classification(...)`生成 200 个样本，每个样本有 2 个特征。

*   `train_test_split(...)`将数据划分为（70%训练，30%测试）。

*   `random_state=42`固定了随机种子以确保可重复性。

#### 2. 数据预处理

```python
##### 标准化特征（均值=0，标准差=1）
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

###### 解释

*   我们创建`StandardScaler`来归一化数据。

*   `fit_transform`在训练数据上学习缩放参数（均值、标准差）并应用它们。

*   `transform`将相同的缩放应用于测试数据。

#### 3. 使用 RBF 核函数训练 SVM

```python
##### 使用一些默认参数初始化 SVM 分类器
svm_clf = SVC(kernel='rbf', C=1.0, gamma='scale', random_state=42)

##### 在缩放后的训练数据上训练模型
svm_clf.fit(X_train_scaled, y_train)

##### 在测试集上预测
y_pred = svm_clf.predict(X_test_scaled)

##### 评估准确率
accuracy = accuracy_score(y_test, y_pred)
print("测试准确率 (RBF SVM):", accuracy)
print("分类报告:\n", classification_report(y_test, y_pred))
```

###### 解释

*   `SVC(kernel='rbf')`设置 RBF（高斯）核函数。

*   `C=1.0`是默认的正则化参数；你可以调整这个值。

*   `gamma='scale'`在较新的 scikit-learn 版本中自动缩放`γ`。

*   我们在`X_train_scaled`上训练，并在`X_test_scaled`上评估。

#### 4. 绘制决策边界





def `plot_decision_regions(X, y, model, title='Decision Boundary')`:

    """

    用于绘制二维数据决策边界的实用函数。

    X: 二维特征空间

    y: 类别标签

    model: 训练好的 SVM 模型

    """

    # 创建点网格

    `x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1`

    `y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1`

    `xx, yy = np.meshgrid(`

        `np.linspace(x_min, x_max, 200),`

        `np.linspace(y_min, y_max, 200)`

    `)`

    # 展平网格以进行预测

    `grid_points = np.c_[xx.ravel(), yy.ravel()]`

    # 使用相同的缩放器对网格点进行缩放

    `grid_points_scaled = scaler.transform(grid_points)`

    # 预测每个点的类别

    `Z = model.predict(grid_points_scaled)`

    `Z = Z.reshape(xx.shape)`

    `plt.figure(figsize=(8, 6))`

    `plt.contourf(xx, yy, Z, alpha=0.4, cmap=plt.cm.coolwarm)`

    `plt.scatter(X[:, 0], X[:, 1], c=y, edgecolor='k', cmap=plt.cm.coolwarm)`

    `plt.title(title)`

    `plt.xlabel('特征 1')`

    `plt.ylabel('特征 2')`

    `plt.show()`

##### 在原始（未缩放）的 X 数据上绘图以进行可视化

`plot_decision_regions(X_test, y_test, svm_clf,`

    `title='RBF SVM 决策边界（测试数据）'`

`)`

输出：

![](img/image_rsrc9KK.jpg)

使用 K-Means 聚类的合成数据可视化。

###### 解释

*   `plot_decision_regions` 在特征空间上创建一个网格（`xx`,`yy`）。

*   我们使用与训练数据相同的缩放器对这些点（`grid_points_scaled`）进行缩放。

*   预测结果用于为等高线图着色。

*   然后叠加原始测试数据作为参考。

#### 5. 使用 `GridSearchCV` 进行超参数调优

```python
param_grid = {

    'C': [0.1, 1, 10],

    'gamma': ['scale', 0.1, 1, 10]

}

svm_grid = GridSearchCV(

    estimator=SVC(kernel='rbf', random_state=42),

    param_grid=param_grid,

    scoring='accuracy',

    cv=5,

    n_jobs=-1

)

svm_grid.fit(X_train_scaled, y_train)

print("找到的最佳参数:", svm_grid.best_params_)

print("最佳交叉验证准确率:", svm_grid.best_score_)

best_model = svm_grid.best_estimator_

##### 在测试集上评估

test_acc = best_model.score(X_test_scaled, y_test)

print("使用最佳参数的测试准确率:", test_acc)
```

###### 解释

*   `param_grid` 定义了 `C` 和 `gamma` 的值范围。

*   `GridSearchCV` 对每种组合进行 5 折交叉验证（`cv=5`）。

*   `best_params_` 和 `best_score_` 显示了最佳超参数集和性能。

*   我们在留出的测试集上测试最佳估计器。

### 章节总结

*   我们探讨了支持向量机（SVM），从其历史起源到现代应用。

*   涵盖的关键概念包括超平面、间隔、支持向量和核方法。

*   我们研究了硬间隔和软间隔 SVM，理解了它们的数学公式。

*   讨论了流行的核函数，包括线性核、多项式核、RBF 核和 Sigmoid 核。

*   解释了多类分类、回归（SVR）和单类 SVM 等扩展。

*   涵盖了超参数调优、预处理和计算复杂性等实际方面。

*   本章以 Python 实现示例和动手学习的练习结束。

### 第 27 章练习

1.  练习 1：

    *   修改代码以使用线性核（`SVC(kernel='linear')`）。

    *   比较其与 RBF 核的准确率和决策边界。

2.  练习 2：

    *   增加 `param_grid` 中 `C` 和 `gamma` 的范围（例如，`[0.01,0.1,1,10,100]`）。

    *   观察模型在非常大/小值下的行为。

3.  练习 3：

    *   将多项式核和 Sigmoid 核添加到参数网格中。

    *   比较在此合成数据集上的性能。

4.  练习 4：

    *   使用 `make_classification` 生成一个更具挑战性的、有重叠的数据集（例如，`class_sep=0.5`）。

    *   评估当类别可分性较低时 SVM 的表现。

5.  练习 5：

    *   使用 `sklearn.model_selection` 中的 `KFold` 手动实现交叉验证，而不是使用 `GridSearchCV`。

    *   比较结果。

通过探索这些练习，你将加深对超参数选择和核选择如何影响决策边界和模型性能的理解。

#### 最终备注

通过本次实验，你已经了解了：

1.  如何为 SVM 分类任务生成和分割数据。

2.  特征缩放对 SVM 性能的重要性。

3.  如何在二维中可视化决策边界。

4.  使用网格搜索进行超参数调优（`C` 和 `γ`）的基础知识。

## 决策树

### 简介

决策树是最直观、应用最广泛的机器学习算法之一，尤其适用于分类和回归任务。它们代表了一种类似流程图的结构，其中每个内部节点表示对属性（特征）的“测试”，每个分支代表该测试的结果，每个叶节点包含一个预测（类别标签或回归值）。决策树是更高级集成方法（如随机森林和梯度提升树）的基本构建模块。

在本章中，我们将探讨什么是决策树、其理论基础、如何使用 Python 的 scikit-learn 训练和调优它们，以及常见的最佳实践。最后，我们将通过一个代码示例来展示如何为分类和回归问题实现决策树。

### 什么是决策树？

决策树是一种预测模型，它根据输入特征的某些条件，将数据集顺序地分割成更小、更同质的子集。本质上，该算法试图找到能根据目标变量最好地分离数据的最佳特征和阈值。“决策”被表示为一系列二元问题，例如：

*   特征 `X` 是否 <= 某个阈值？

*   如果是，向左走。如果否，向右走。

当你沿着树向下移动时，你会到达终端节点（叶子），它们提供最终的预测。对于分类，这可能是该叶子中样本子集最常见的类别。对于回归，则是这些样本中目标值的平均值。

### 决策树如何工作？

#### 分割数据集：

决策树算法从根节点开始，根节点包含整个数据集。在每一步，它根据所选度量寻找最佳的可能分割。对于分类任务，这可能是导致不纯度降低的分割（例如，基尼不纯度或熵）。对于回归任务，它试图减少方差（通常用均方误差衡量）。

#### 衡量不纯度（或误差）：

分类的两个常用度量：

##### 基尼不纯度：

$$G = \sum_{k=1}^K p_k (1 - p_k)$$

其中 `pk` 是标记为类别 `k` 的项目比例。较低的基尼不纯度意味着节点更“纯净”。

##### 熵：

$$H = -\sum_{k=1}^K p_k \log_2(p_k)$$

熵衡量节点中的信息量（或不确定性）。一个完全纯净的节点（所有样本来自同一类）的熵为 0。

对于回归：

常用的准则是均方误差（MSE）：

$$\text{MSE} = \frac{1}{N} \sum_{i=1}^N (y_i - \hat{y})²$$

#### 选择最佳分割：

在每个内部节点，算法检查所有潜在的分割（即每个特征和每个可能的分割点），以找到能带来最大不纯度（对于分类）或方差（对于回归）减少的那个。

#### 停止条件：

树会持续分割，直到满足某些条件：

*   达到最大深度。

*   不满足分割所需的最小样本数。

*   节点变得纯净（无法在不增加不纯度的情况下进一步分割）。

*   任何其他用户定义的停止参数。

#### 预测：




一旦树构建完成，要对新样本进行预测，你需要从根节点开始，沿着正确的分支向下遵循决策规则，直到到达叶节点。该叶节点的值就是模型的预测结果。

### 决策树的优缺点

#### 优点：

*   **可解释性：**

    决策树可以被可视化并轻松解释。即使非技术背景的利益相关者也能理解其分支逻辑。

*   **无需特征缩放：**

    它们不需要对特征进行归一化或标准化处理。

*   **处理分类和数值数据：**

    决策树天然能处理这两种类型的特征。

*   **非参数化 & 非线性：**

    它们可以在不假设特定函数形式的情况下捕捉复杂关系。

#### 缺点：

*   **过拟合：**

    如果不加以适当约束（剪枝），决策树很容易变得非常大并过拟合训练数据。

*   **高方差：**

    数据的微小变化可能导致树结构产生很大差异。

*   **单独使用时预测能力有限：**

    单棵决策树通常无法达到最先进的准确率。它们通常会被集成方法（如随机森林或梯度提升树）所超越。

### 如何在 Python 中构建决策树（使用 scikit-learn）

`scikit-learn` 库提供了一个用户友好的接口来快速训练决策树。主要的类有：

*   `DecisionTreeClassifier` 用于分类任务。

*   `DecisionTreeRegressor` 用于回归任务。

#### 关键超参数：

*   `criterion`：用于衡量不纯度的指标。对于分类，常用值是 `"gini"` 或 `"entropy"`。对于回归，常用 `"squared_error"`。

*   `max_depth`：树的最大深度。如果为 `None`，则节点会一直扩展，直到所有叶节点都是纯的，或者所有叶节点包含的样本数少于 `min_samples_split`。

*   `min_samples_split`：分割内部节点所需的最小样本数。

*   `min_samples_leaf`：叶节点所需的最小样本数。

*   `max_features`：寻找最佳分割时要考虑的特征数量。

*   `random_state`：控制随机性，使结果可重现。

#### 常见实践：

##### 剪枝：

限制 `max_depth`，增加 `min_samples_leaf`，或使用 `ccp_alpha`（代价复杂度剪枝）以避免过拟合。

##### 特征重要性：

训练后，检查模型的 `feature_importances_` 属性，以了解哪些特征最具影响力。

### 示例：使用决策树进行分类

在这个示例中，我们将使用鸢尾花数据集（`scikit-learn` 中包含的一个经典数据集）来构建一个决策树分类器。

```python
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn import tree
import matplotlib.pyplot as plt
```

加载鸢尾花数据集并分配特征（`X`）和目标变量（`y`）。

```python
##### 加载鸢尾花数据集
iris = load_iris()
X = iris.data
y = iris.target
```

将数据集划分为训练集和测试集，其中测试集占总数的 20%，训练集占 80%。

```python
##### 将数据划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

创建决策树分类器。

```python
##### 初始化决策树分类器
clf = DecisionTreeClassifier(
    criterion='gini',
    max_depth=3,
    random_state=42
)
```

训练模型，进行预测并评估预测的准确性。

```python
##### 训练模型
clf.fit(X_train, y_train)

##### 在测试集上进行预测
y_pred = clf.predict(X_test)

##### 评估模型的准确性
accuracy = accuracy_score(y_test, y_pred)
print("Accuracy:", accuracy)
```

绘制决策树。

```python
##### 可视化树
plt.figure(figsize=(12,8))
tree.plot_tree(clf, filled=True,
    feature_names=iris.feature_names,
    class_names=iris.target_names)
plt.title("Decision Tree for Iris Classification")
plt.show()

##### 打印特征重要性
print("Feature Importances:", clf.feature_importances_)
```

![Decision Tree](img/image_rsrc9KM.jpg)

###### 解释：

*   我们加载鸢尾花数据集并将其划分为训练集和测试集。

*   我们拟合了一个 `max_depth=3` 的 `DecisionTreeClassifier`，以避免树过于复杂。

*   然后我们可视化了树并打印了特征重要性。

*   最后，我们在测试集上测量了准确性，以查看模型的表现如何。

### 示例：使用决策树进行回归

对于回归，我们使用加利福尼亚住房数据集（同样来自 `scikit-learn`）：

我们首先导入模块。`DecisionTreeRegressor` 从 `sklearn.tree` 包中导入。

```python
from sklearn.datasets import fetch_california_housing
from sklearn.tree import DecisionTreeRegressor
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
import numpy as np
```

接下来，我们加载加利福尼亚住房数据集。

```python
##### 加载加利福尼亚住房数据集
housing = fetch_california_housing()
X = housing.data
y = housing.target
```

将数据集划分为测试集和训练集。

```python
##### 划分为训练集和测试集
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

初始化 `DecisionTreeRegressor`。

```python
##### 初始化决策树回归器
reg = DecisionTreeRegressor(
    criterion='squared_error',
    max_depth=5,
    min_samples_leaf=10,
    random_state=42
)
```

训练并评估模型。

```python
##### 训练模型
reg.fit(X_train, y_train)

##### 在测试集上进行预测
y_pred = reg.predict(X_test)

##### 使用均方误差进行评估
mse = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)
print("RMSE:", rmse)

##### 特征重要性
print("Feature Importances:", reg.feature_importances_)
```

###### 解释：

*   我们加载加利福尼亚住房数据集，这是一个回归问题。

*   我们训练了一个带有一些约束的 `DecisionTreeRegressor` 以防止过拟合。

*   我们使用 RMSE 评估了模型的预测能力。

### 调优决策树

虽然基础决策树可以非常快速地训练，但通常调整其超参数以获得更好的性能并减少过拟合是有益的。技术包括：

*   **网格搜索或随机搜索：**

    使用 `scikit-learn` 中的 `GridSearchCV` 或 `RandomizedSearchCV` 来寻找最佳的 `max_depth`、`min_samples_split`、`min_samples_leaf` 等。

*   **剪枝：**

    `scikit-learn` 通过代价复杂度剪枝（`ccp_alpha` 参数）提供后剪枝，可以在树生长后进行剪枝。

*   **集成方法：**

    考虑使用随机森林或梯度提升树以获得更好的泛化能力。尽管这些方法超出了单棵决策树的范畴，但它们密切相关，并且通常能显著提升性能。

### 章节总结

在本章中，我们探讨了决策树，这是一种通用且可解释的机器学习算法。涵盖的关键点包括：

*   决策树的基本结构以及它们如何通过连续的二元分割进行预测。

*   分割节点的关键指标：用于分类的基尼不纯度和熵，用于回归的均方误差。

*   使用 `scikit-learn` 实现决策树，包括分类（鸢尾花数据集）和回归（加利福尼亚住房数据集）。

*   重要的超参数，如 `max_depth`、`min_samples_split` 和 `criterion`。

*   优点（可解释性、处理混合数据类型）和缺点（过拟合、高方差）。

*   调优决策树的最佳实践，包括剪枝和交叉验证技术。



决策树是介绍更高级树模型（如随机森林和梯度提升）的绝佳入门，我们将在后续章节中探讨这些内容。

## 项目 1 - 房价预测

目标：

创建一个模型，根据平方英尺数、卧室数量、浴室数量和位置等特征来预测房价。

### 分步解决方案

#### 步骤 1：定义问题

我们的目标是使用包含住房特征的数据集来预测房价。这是一个回归问题。

#### 步骤 2：收集或加载数据

我们将使用一个简单的住房数据集。如果没有，你可以使用`sklearn`中的波士顿房价数据集。

```python
from sklearn.datasets import load_boston
import pandas as pd

##### Load the dataset
boston = load_boston()
data = pd.DataFrame(boston.data, columns=boston.feature_names)
data['PRICE'] = boston.target

##### Display the first few rows
print(data.head())
```

#### 步骤 3：探索和预处理数据

执行基本的数据探索和预处理。

```python
##### Check for missing values
print(data.isnull().sum())

##### Get basic statistics
print(data.describe())

##### Correlation analysis
import seaborn as sns
import matplotlib.pyplot as plt

correlation_matrix = data.corr()
sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm')
plt.title('Correlation Heatmap')
plt.show()
```

#### 步骤 4：选择特征和目标

识别自变量（特征）和因变量（目标）。

```python
##### Define features and target
X = data.drop('PRICE', axis=1)
y = data['PRICE']
```

#### 步骤 5：划分数据集

将数据划分为训练集和测试集。

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 步骤 6：训练机器学习模型

使用一个回归模型，例如`线性回归`。

```python
from sklearn.linear_model import LinearRegression

##### Initialize and train the model
model = LinearRegression()
model.fit(X_train, y_train)

##### Check the coefficients
print("Model Coefficients:", model.coef_)
```

#### 步骤 7：评估模型

使用均方误差（`MSE`）和 R²分数等指标来评估模型性能。

```python
from sklearn.metrics import mean_squared_error, r2_score

##### Make predictions
y_pred = model.predict(X_test)

##### Evaluate the model
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)
print("Mean Squared Error:", mse)
print("R² Score:", r2)
```

#### 步骤 8：可视化结果

将预测价格与实际价格进行比较。

```python
plt.scatter(y_test, y_pred)
plt.xlabel("Actual Prices")
plt.ylabel("Predicted Prices")
plt.title("Actual vs Predicted Prices")
plt.show()
```

#### 步骤 9：优化模型

尝试其他模型或调整超参数以提高性能。

```python
from sklearn.ensemble import RandomForestRegressor

##### Initialize and train a Random Forest model
rf_model = RandomForestRegressor(random_state=42)
rf_model.fit(X_train, y_train)

##### Evaluate the Random Forest model
y_rf_pred = rf_model.predict(X_test)
mse_rf = mean_squared_error(y_test, y_rf_pred)
r2_rf = r2_score(y_test, y_rf_pred)
print("Random Forest - Mean Squared Error:", mse_rf)
print("Random Forest - R² Score:", r2_rf)
```

#### 步骤 10：部署模型

导出模型以供应用程序使用。

```python
import joblib

##### Save the model
joblib.dump(rf_model, 'house_price_model.pkl')

##### Load the model (if needed later)
loaded_model = joblib.load('house_price_model.pkl')
```

### 总结

这个简单的项目将引导你完成整个流程：

*   加载数据
*   探索和预处理
*   划分数据
*   训练和评估模型
*   优化和部署

## 项目 2 - 预测客户流失

目标：

构建一个模型，根据使用模式、客户人口统计信息和订阅详情等特征，预测客户是否会流失（离开服务）。

### 分步解决方案

#### 步骤 1：定义问题

目标是将客户分为两类：已流失（1）或未流失（0）。这是一个二元分类问题。

#### 步骤 2：收集或加载数据

在这个例子中，我们将使用一个公开的电信客户流失数据集。如果没有数据集，你可以从 Kaggle 下载。

```python
import pandas as pd

##### Load the dataset
data = pd.read_csv('telco_customer_churn.csv')

##### Display the first few rows
print(data.head())
```

#### 步骤 3：探索和预处理数据

执行基本探索并清理数据。

```python
##### Check for missing values
print(data.isnull().sum())

##### Drop unnecessary columns (like customer ID)
data = data.drop(['customerID'], axis=1)

##### Convert target variable to numeric
data['Churn'] = data['Churn'].apply(lambda x: 1 if x == 'Yes' else 0)

##### Convert categorical variables to numeric using one-hot encoding
data = pd.get_dummies(data, drop_first=True)

##### Display updated dataset
print(data.head())
```

#### 步骤 4：划分特征和目标

分离自变量（特征）和因变量（目标）。

```python
##### Define features and target
X = data.drop('Churn', axis=1)
y = data['Churn']
```

#### 步骤 5：划分数据集

将数据划分为训练集和测试集。

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)
```

#### 步骤 6：训练分类模型

为简单起见，使用`逻辑回归`模型。

```python
from sklearn.linear_model import LogisticRegression

##### Initialize and train the model
model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)
```

#### 步骤 7：评估模型

使用准确率、精确率、召回率和 F1 分数等指标来评估模型性能。

```python
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report

##### Make predictions
y_pred = model.predict(X_test)

##### Evaluate the model
print("Accuracy:", accuracy_score(y_test, y_pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, y_pred))
print("Classification Report:\n", classification_report(y_test, y_pred))
```

#### 步骤 8：可视化结果

创建可视化图表以理解模型性能。

```python
import seaborn as sns
import matplotlib.pyplot as plt

##### Confusion matrix heatmap
cm = confusion_matrix(y_test, y_pred)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
    xticklabels=['No Churn', 'Churn'],
    yticklabels=['No Churn', 'Churn'])
plt.xlabel('Predicted')
plt.ylabel('Actual')
plt.title('Confusion Matrix')
plt.show()
```

#### 步骤 9：优化模型

尝试其他算法，如随机森林、梯度提升，或调整超参数。

```python
from sklearn.ensemble import RandomForestClassifier

##### Train a Random Forest model
rf_model = RandomForestClassifier(random_state=42)
rf_model.fit(X_train, y_train)

##### Evaluate the Random Forest model
y_rf_pred = rf_model.predict(X_test)
print("Random Forest Accuracy:", accuracy_score(y_test, y_rf_pred))
print("Random Forest Classification Report:\n",
    classification_report(y_test, y_rf_pred))
```

#### 步骤 10：部署模型

导出训练好的模型以供部署。

```python
import joblib

##### Save the model
joblib.dump(rf_model, 'customer_churn_model.pkl')

##### Load the model (if needed later)
loaded_model = joblib.load('customer_churn_model.pkl')
```

### 总结

本项目将指导你完成：

*   加载和预处理客户流失数据。
*   训练和评估模型。
*   尝试不同的分类器并可视化结果。

## 部署数据科学模型

### 部署策略

选择正确的部署策略对于机器学习应用的成功至关重要。该策略取决于用例、延迟要求、数据量和基础设施限制等因素。

#### 批量部署



批量部署涉及按计划间隔以大组（批次）形式处理数据。这种方法适用于实时处理并非关键任务的场景。

##### 使用场景：

*   定期报告生成

*   离线数据分析

*   批量数据转换

##### 优势：

*   对大数据量高效

*   简化错误处理和日志记录

*   对非实时应用具有成本效益

##### 劣势：

1.  延迟高；不适用于实时需求

2.  处理动态数据输入时灵活性较低

##### 示例工作流：

安排一个作业每晚运行。该作业加载最新数据，应用模型，并存储结果。

#### 实时部署

实时部署确保模型能够即时或以最小延迟处理数据并提供预测。这对于需要即时响应的应用至关重要。

##### 使用场景：

*   欺诈检测系统

*   推荐引擎

*   实时分析仪表板

##### 优势：

*   即时洞察和行动

*   增强用户体验

*   能够处理动态和流数据

##### 劣势：

*   需要强大的基础设施来处理高流量

*   由于持续可用性导致成本更高

*   错误处理更复杂

##### 示例工作流：

1.  用户通过应用程序提交数据。

2.  API 接收数据，调用模型，并实时返回预测。

#### 本地部署与云部署

##### 本地部署

在本地基础设施上部署模型涉及使用组织设施内的本地服务器和硬件。

*   优势：

    *   对数据安全和合规性有更大控制权

    *   对于大型、稳定的工作负载可能节省成本

    *   可定制的硬件配置

*   劣势：

    *   初始设置和维护成本高

    *   与云解决方案相比可扩展性有限

    *   需要内部专业知识进行基础设施管理

##### 云部署

云部署利用 `AWS`、`Azure` 和 `Google Cloud` 等云服务提供商来托管和服务机器学习模型。

*   优势：

    *   高可扩展性和灵活性

    *   按使用付费的定价模型

    *   托管服务减少运营开销

    *   易于与其他基于云的工具和服务集成

*   劣势：

    *   高使用量时持续成本可能累积

    *   数据安全问题，尤其是敏感信息

    *   依赖互联网连接和云提供商的可靠性

### 常用部署工具和平台

有多种工具和平台可促进机器学习模型的部署，每个都提供独特的功能和集成。

#### 云平台

##### Amazon Web Services (`AWS`)：

*   `SageMaker`：用于构建、训练和部署 ML 模型的综合服务。

*   `Lambda`：用于将模型部署为函数的无服务器计算。

##### Microsoft `Azure`：

*   `Azure Machine Learning`：用于管理 ML 生命周期的端到端平台。

*   `Azure Functions`：用于模型部署的无服务器解决方案。

##### Google Cloud Platform (`GCP`)：

*   `AI Platform`：用于训练、部署和管理 ML 模型的工具。

*   `Cloud Functions`：用于部署模型的无服务器执行。

#### 模型服务框架

##### `TensorFlow Serving`：

*   专为在生产环境中服务 `TensorFlow` 模型而设计。

*   支持版本控制和高性能推理。

##### `TorchServe`：

*   由 `AWS` 和 Facebook 开发，用于服务 `PyTorch` 模型。

*   提供多模型服务和模型版本控制等功能。

##### `MLflow`：

*   用于管理 ML 生命周期的开源平台。

*   促进模型跟踪、打包和部署。

##### `FastAPI` & `Flask`：

*   可用于创建模型服务 API 的 Python Web 框架。

### 模型部署步骤

部署机器学习模型涉及一系列明确的步骤，以确保模型在生产环境中高效有效地运行。

#### 1. 模型训练

在部署之前，确保您的模型在相关且具有代表性的数据上进行了训练。这包括：

*   数据预处理：清理和转换数据。

*   特征工程：创建有意义的特征。

*   模型选择：选择合适的算法。

*   训练：将模型拟合到数据。

*   验证：在未见过的数据上评估模型性能。

#### 2. 模型评估

使用与您的用例相关的指标（例如 `accuracy`、`precision`、`recall`、`F1-score`、`AUC-ROC`）评估模型的性能。确保模型达到所需的性能阈值。

#### 3. 模型序列化

将训练好的模型序列化为适合部署的格式。常见的序列化格式包括：

*   `Pickle`：Python 特定的序列化。

*   `Joblib`：用于大型 `numpy` 数组的高效序列化。

*   `ONNX`：用于在不同框架之间表示 ML 模型的开放格式。

*   `PMML`：基于 XML 的模型交换格式。

##### 使用 `Pickle` 的示例：

```python
import pickle

###### Serialize the model
with open('model.pkl', 'wb') as file:
    pickle.dump(trained_model, file)

###### Deserialize the model
with open('model.pkl', 'rb') as file:
    loaded_model = pickle.load(file)
```

#### 4. 设置 API

通过 API 暴露模型，以实现与其他应用程序或服务的交互。用于创建 API 的流行框架包括：

*   `Flask`：轻量级 Web 框架。

*   `FastAPI`：现代、高性能的 Web 框架。

*   `Django`：全面的 Web 框架。

##### 使用 `Flask` 的示例：

```python
from flask import Flask, request, jsonify
import pickle

app = Flask(__name__)

###### Load the serialized model
with open('model.pkl', 'rb') as file:
    model = pickle.load(file)

@app.route('/predict', methods=['POST'])
def predict():
    data = request.get_json(force=True)
    prediction = model.predict([data['input']])
    return jsonify({'prediction': prediction.tolist()})

if __name__ == '__main__':
    app.run(debug=True)
```

#### 5. 容器化

使用 `Docker` 等容器化工具打包模型及其环境，确保在不同部署环境中的一致性。

##### 示例 `Dockerfile`：

```dockerfile
###### Use an official Python runtime as a parent image
FROM python:3.8-slim

###### Set the working directory
WORKDIR /app

###### Copy the requirements file and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

###### Copy the rest of the application code
COPY . .

###### Expose the port the app runs on
EXPOSE 5000

###### Define the default command
CMD ["python", "app.py"]
```

##### 构建和运行 `Docker` 容器：

```bash
###### Build the Docker image
docker build -t my-ml-app .

###### Run the Docker container
docker run -p 5000:5000 my-ml-app
```

#### 6. 扩展和优化

确保部署的模型能够处理预期负载并高效运行。

*   负载均衡：将传入流量分配到多个实例。

*   自动扩展：根据需求自动调整实例数量。

*   缓存：存储频繁访问的数据或预测以减少延迟。

*   资源优化：分配适当的 CPU、内存和 GPU 资源。

### `Flask` 概述

#### 特性

*   轻量级且灵活：`Flask` 是一个微框架，提供构建 Web 应用程序的基本工具，而不强加特定的项目结构。

*   可扩展：支持众多扩展以添加功能，例如数据库集成、表单验证、身份验证等。

*   易于学习：凭借其极简主义方法，`Flask` 易于掌握，使其成为初学者的理想选择。

*   `Jinja2` 模板：与 `Jinja2` 无缝集成，用于渲染动态 HTML 页面。



## Flask 与 FastAPI：对比分析

### Flask 概览

#### 特性

*   **符合 WSGI 标准**：基于 Web 服务器网关接口（WSGI）构建，确保与各种 Web 服务器的兼容性。

#### 适用场景

*   **中小型项目**：非常适合需要简洁性和快速开发的项目。
*   **原型开发**：设置迅速，适合构建原型或最小可行产品（MVP）。
*   **高度定制化**：当您需要对应用程序的组件和架构进行完全控制时。
*   **学习用途**：对于 Web 开发或 Python 框架的新手来说非常合适。

### FastAPI 概览

#### 特性

*   **高性能**：基于 Starlette 和 Pydantic 构建，FastAPI 是目前可用的最快 Python 框架之一。
*   **异步支持**：原生支持使用 `async` 和 `await` 进行异步编程，能够高效处理并发请求。
*   **自动文档生成**：开箱即用地生成带有 Swagger UI 和 ReDoc 的交互式 API 文档。
*   **数据验证**：利用 Pydantic 基于 Python 类型提示进行强大的数据验证和解析。
*   **依赖注入**：内置依赖注入支持，促进模块化和可维护的代码。
*   **类型提示**：利用 Python 类型注解来增强代码的可读性和可靠性。

#### 适用场景

*   **高性能应用**：适用于需要低延迟和高吞吐量的应用程序。
*   **异步工作负载**：非常适合涉及 I/O 密集型操作的服务，例如网络爬虫、实时数据处理或处理多个同时连接。
*   **API 驱动项目**：专为构建 API 而设计，是后端服务的首选。
*   **现代开发实践**：当采用类型提示和依赖注入以提高代码质量和可维护性时。

### 使用 Flask 构建简单 API

#### 设置

##### 安装 Flask：

```bash
pip install Flask
```

##### 项目结构：

```
flask_app/
├── app.py
└── requirements.txt
```

##### `requirements.txt`：

```
Flask==2.0.1
```

#### 示例代码

##### `app.py`：

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, Flask!"

@app.route('/predict', methods=['POST'])
def predict():
    data = request.get_json()
    # Dummy prediction logic
    prediction = data['input'] * 2
    return jsonify({'prediction': prediction})

if __name__ == '__main__':
    app.run(debug=True)
```

#### 运行应用程序

```bash
python app.py
```

##### 端点：

*   `GET /`：返回欢迎消息。
*   `POST /predict`：接受包含 `input` 字段的 JSON 数据，并返回一个模拟预测结果。

##### 测试 API：

```bash
###### 测试 GET /
curl http://127.0.0.1:5000/

###### 测试 POST /predict
curl -X POST http://127.0.0.1:5000/predict \
    -H "Content-Type: application/json" \
    -d '{"input": 5}'
```

##### 预期输出：

```
Hello, Flask!
{"prediction": 10}
```

### 使用 FastAPI 构建简单 API

#### 设置

##### 安装 FastAPI 和 Uvicorn：

```bash
pip install fastapi uvicorn
```

##### 项目结构：

```
fastapi_app/
├── main.py
└── requirements.txt
```

##### `requirements.txt`：

```
fastapi==0.70.0
uvicorn==0.15.0
```

#### 示例代码

##### `main.py`：

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class PredictionRequest(BaseModel):
    input: float

class PredictionResponse(BaseModel):
    prediction: float

@app.get("/")
def read_root():
    return {"message": "Hello, FastAPI!"}

@app.post("/predict", response_model=PredictionResponse)
def predict(request: PredictionRequest):
    # Dummy prediction logic
    prediction = request.input * 2
    return PredictionResponse(prediction=prediction)
```

#### 运行应用程序

```bash
uvicorn main:app --reload
```

##### 端点：

*   `GET /`：返回欢迎消息。
*   `POST /predict`：接受包含 `input` 字段的 JSON 数据，并返回一个模拟预测结果。

##### 交互式文档：

FastAPI 自动生成交互式 API 文档，可通过以下地址访问：

*   **Swagger UI**：`http://127.0.0.1:8000/docs`
*   **ReDoc**：`http://127.0.0.1:8000/redoc`

##### 测试 API：

使用 `curl` 或交互式 Swagger UI。

```bash
###### 测试 GET /
curl http://127.0.0.1:8000/

###### 测试 POST /predict
curl -X POST http://127.0.0.1:8000/predict \
    -H "Content-Type: application/json" \
    -d '{"input": 5}'
```

##### 预期输出：

```
{"prediction": 10.0}
```

### 与其他工具和库的集成

将您的 API 与其他工具和库集成可以增强其功能性和健壮性。Flask 和 FastAPI 都支持与各种技术的无缝集成。

#### 数据库集成

##### Flask：

*   利用 `Flask-SQLAlchemy` 等扩展进行 ORM（对象关系映射）。
*   支持多种数据库，包括 PostgreSQL、MySQL、SQLite 等。

##### FastAPI：

*   使用 `SQLAlchemy`、`Tortoise ORM` 或 `Gino` 等库与数据库集成。
*   支持使用异步 ORM 库进行异步数据库操作。

##### 使用 SQLAlchemy 与 FastAPI 的示例：

```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, index=True)
    email = Column(String, unique=True, index=True)
```

#### 认证与授权

##### Flask：

使用 `Flask-Login`、`Flask-JWT-Extended` 或 `Flask-OAuthlib` 等扩展实现认证。

##### FastAPI：

*   内置支持 OAuth2、JWT 和 HTTP Basic 认证。
*   通过依赖注入简化安全端点的创建。

##### 使用 OAuth2 与 FastAPI 的示例：

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

app = FastAPI()
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

@app.get("/users/me")
async def read_users_me(token: str = Depends(oauth2_scheme)):
    # Validate token and retrieve user
    return {"token": token}
```

#### 测试

##### Flask：

*   使用内置的测试客户端进行单元测试。
*   利用 `pytest` 等测试框架进行全面测试。

##### FastAPI：

*   与 `pytest` 无缝集成，并使用 `fastapi.testclient` 中的 `TestClient` 进行测试。
*   支持使用 `pytest-asyncio` 等框架进行异步测试。

##### 使用 TestClient 与 FastAPI 的示例：

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello, Test!"}

client = TestClient(app)

def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello, Test!"}
```

### 最佳实践

实施最佳实践可确保您的 API 具有可维护性、安全性和高性能。

#### 应用程序结构

##### Flask：

*   使用蓝图（Blueprints）组织应用程序以管理不同的组件。
*   分离配置、路由、模型和工具以实现模块化。

##### FastAPI：

*   利用路由器（routers）来模块化端点。
*   利用依赖注入来管理共享资源和配置。

##### 使用 FastAPI 的结构示例：

```python
from fastapi import FastAPI
from routers import users, items

app = FastAPI()
app.include_router(users.router)
app.include_router(items.router)
```

#### 错误处理

##### Flask：

*   使用 `@app.errorhandler` 实现自定义错误处理器。

##### FastAPI：

*   使用 `@app.exception_handler` 利用异常处理器。
*   利用 Pydantic 模型提供详细的错误响应。

##### FastAPI 中自定义异常处理的示例：

```python
from fastapi import FastAPI, HTTPException
from fastapi.responses import JSONResponse
from pydantic import BaseModel

app = FastAPI()

class CustomException(Exception):
    def __init__(self, name: str):
        self.name = name

@app.exception_handler(CustomException)
async def custom_exception_handler(request, exc: CustomException):
    return JSONResponse(
        status_code=418,
        content={"message": f"Oops! {exc.name} did something. There goes a rainbow..."},
    )
```




#### 日志记录

实施全面的日志记录以监控 API 性能并诊断问题。

##### Flask：

*   使用 Python 内置的 logging 模块。

*   与 `Flask-Logging` 等日志扩展集成。

##### FastAPI：

*   利用带有 ASGI 中间件的日志记录，实现结构化日志。

*   利用外部日志服务和监控工具。

##### FastAPI 中的日志配置示例：

```python
import logging
from fastapi import FastAPI

app = FastAPI()
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.get("/")
def read_root():
    logger.info("Root endpoint accessed")
    return {"message": "Hello, Logging!"}
```

#### 测试你的 API

通过实施彻底的测试，确保你的 API 可靠且无错误。

*   编写单元测试：测试单个组件和函数。

*   编写集成测试：测试 API 不同部分之间的交互。

*   使用模拟：模拟外部依赖和服务。

*   自动化测试：将测试集成到你的 CI/CD 流水线中，以实现持续验证。

### 在模型部署中使用 Docker

Docker 在部署机器学习模型方面发挥着关键作用，确保在不同环境中的一致性和可扩展性。以下是有效使用 Docker 进行模型部署的方法。

#### 将机器学习模型容器化

##### 序列化模型：

使用 `Pickle`、`Joblib` 或 `ONNX` 等序列化格式保存训练好的模型。

```python
import pickle
with open('model.pkl', 'wb') as file:
    pickle.dump(trained_model, file)
```

##### 为模型创建 API：

使用 `Flask` 或 `FastAPI` 等框架开发 API 来处理预测请求。

使用 `FastAPI` 的示例：

```python
from fastapi import FastAPI
from pydantic import BaseModel
import pickle

app = FastAPI()

class PredictionRequest(BaseModel):
    input_data: list

class PredictionResponse(BaseModel):
    prediction: list

###### Load the serialized model
with open('model.pkl', 'rb') as file:
    model = pickle.load(file)

@app.post("/predict", response_model=PredictionResponse)
def predict(request: PredictionRequest):
    prediction = model.predict(request.input_data)
    return PredictionResponse(prediction=prediction.tolist())
```

##### 将 API 容器化：

`Dockerfile`：

```dockerfile
FROM python:3.8-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

##### 构建并运行 Docker 镜像：

```bash
docker build -t ml-model-api:1.0 .
docker run -d -p 8000:8000 ml-model-api:1.0
```

#### 使用容器化 API 提供模型服务

容器化 API 提供了一种可扩展且一致的方式来提供机器学习模型服务。它们可以处理多个并发请求，并且可以轻松部署到各种环境中。

##### 优势：

*   隔离性：确保依赖项和环境不会发生冲突。

*   可扩展性：轻松扩展容器数量以处理增加的负载。

*   可移植性：在开发、测试和生产环境中部署相同的容器。

#### 使用 Docker 和编排工具进行扩展

对于大规模部署，编排多个 Docker 容器变得至关重要。`Docker Swarm` 和 `Kubernetes` 等工具有助于管理、扩展和自动化容器化应用程序。

*   `Docker Swarm`：Docker 的原生集群和编排工具。

*   `Kubernetes`：具有广泛部署、扩展和管理功能的高级编排平台。

##### 使用 `Kubernetes` 的示例：

1.  创建一个 `Deployment`：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ml-model-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ml-model-api
  template:
    metadata:
      labels:
        app: ml-model-api
    spec:
      containers:
      - name: ml-model-api
        image: ml-model-api:1.0
        ports:
        - containerPort: 8000
```

2.  创建一个 `Service`：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: ml-model-api-service
spec:
  type: LoadBalancer
  selector:
    app: ml-model-api
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
```

3.  部署到 `Kubernetes`：

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### 章节总结

本章探讨了在生产环境中部署数据科学模型的关键方面。涵盖的要点包括：

*   不同的部署策略（批处理与实时）及其权衡

*   本地部署与云部署选项的比较

*   模型部署的常用工具和平台

*   模型部署的逐步过程，包括训练、评估和序列化

*   详细探讨用于构建 API 的 `Flask` 和 `FastAPI` 框架

*   API 开发和集成的最佳实践

*   使用 Docker 进行一致部署的容器化

*   大规模部署的扩展考虑因素和编排工具

## Python 速查表

### 导入库

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, accuracy_score
```

### NumPy 基础

#### 数组创建

```python
arr = np.array([1, 2, 3])               # 1D array
arr_2d = np.array([[1, 2], [3, 4]])     # 2D array
zeros = np.zeros((2, 3))                # 2x3 matrix of zeros
ones = np.ones((3, 3))                  # 3x3 matrix of ones
random = np.random.rand(3, 3)           # Random 3x3 array
```

#### 数组操作

```python
arr.sum()             # Sum of all elements
arr.mean()            # Mean of elements
arr.max(), arr.min()  # Max and min
arr.shape             # Dimensions of the array
arr.T                 # Transpose
```

### Pandas 基础

#### DataFrame 和 Series

```python
df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6]})   # Create a DataFrame
series = pd.Series([1, 2, 3])                           # Create a Series
```

#### 读写数据

```python
df = pd.read_csv('file.csv')      # Read a CSV file
df.to_csv('file.csv', index=False) # Save to CSV
```

#### 数据检查

```python
df.head()             # First 5 rows
df.info()             # Info about DataFrame
df.describe()         # Summary statistics
df.shape              # Dimensions
```

#### 数据操作

```python
df['C'] = df['A'] + df['B']   # Add new column
df['A'].mean()                # Mean of column A
df.drop('B', axis=1, inplace=True) # Drop column B
df = df[df['A'] > 1]          # Filter rows
```

#### 缺失数据

```python
df.isnull().sum()      # Check missing values
df.fillna(0, inplace=True) # Fill missing values
df.dropna(inplace=True) # Drop rows with missing values
```

### Matplotlib

#### 基本绘图

```python
plt.plot([1, 2, 3], [4, 5, 6])    # Line plot
plt.scatter([1, 2, 3], [4, 5, 6]) # Scatter plot
plt.bar([1, 2, 3], [4, 5, 6])     # Bar plot
plt.xlabel('X-axis')              # Label x-axis
plt.ylabel('Y-axis')              # Label y-axis
plt.title('Title')                # Title
plt.show()                        # Show plot
```

### Seaborn

#### 快速可视化

```python
sns.scatterplot(x='A', y='B', data=df)   # Scatter plot
sns.histplot(df['A'], kde=True)          # Histogram with KDE
sns.boxplot(x='A', data=df)             # Boxplot
sns.heatmap(df.corr(), annot=True)       # Heatmap of correlations
plt.show()
```

### Scikit-learn

#### 数据分割

```python
X = df[['A', 'B']]   # Features
y = df['C']          # Target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

#### 线性回归

```python
model = LinearRegression()
model.fit(X_train, y_train)                   # Train the model
```




## 数据科学速查表

### 机器学习

#### 回归

```python
predictions = model.predict(X_test)          # Make predictions

mse = mean_squared_error(y_test, predictions) # Evaluate performance
```

#### 分类

```python
from sklearn.ensemble import RandomForestClassifier

clf = RandomForestClassifier()

clf.fit(X_train, y_train)                  # Train the classifier

predictions = clf.predict(X_test)         # Make predictions

accuracy = accuracy_score(y_test, predictions) # Evaluate accuracy
```

### 使用 SciPy 进行统计分析

#### 描述性统计

```python
mean = np.mean(arr)     # Mean

median = np.median(arr) # Median

std = np.std(arr)       # Standard deviation
```

#### 假设检验

```python
t_stat, p_value = stats.ttest_ind(arr1, arr2) # t-test

chi2, p, dof, expected = stats.chi2_contingency(table) # Chi-square test
```

### 数据预处理

#### 缩放与归一化

```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler

scaler = StandardScaler()                # Standardization

X_scaled = scaler.fit_transform(X)

min_max_scaler = MinMaxScaler()          # Normalization

X_normalized = min_max_scaler.fit_transform(X)
```

### 特征工程

#### 编码分类变量

```python
df = pd.get_dummies(df, columns=['Category'], drop_first=True)

##### One-hot encoding
```

#### 分箱

```python
df['Age_bin'] =

    pd.cut(df['Age'],

            bins=[0, 18, 35, 60, 100],

            labels=['Teen', 'Young', 'Adult', 'Senior'])
```

### 探索性数据分析

#### 汇总与相关性

```python
df.describe()          # Summary statistics

df.corr()              # Correlation matrix

sns.pairplot(df)       # Pairwise plots

plt.show()
```

### 保存与加载模型

#### 使用 Pickle

```python
import pickle

##### Save model

with open('model.pkl', 'wb') as file:

    pickle.dump(model, file)

##### Load model

with open('model.pkl', 'rb') as file:

    loaded_model = pickle.load(file)
```

### 时间序列分析

#### 重采样与滚动均值

```python
df['Date'] = pd.to_datetime(df['Date'])

df.set_index('Date', inplace=True)

df.resample('M').mean()             # Monthly resampling

df['Rolling_Mean'] = df['Value'].rolling(window=3).mean()

##### 3-month rolling mean
```

### 使用本速查表可以

*   快速回顾数据处理和可视化的语法。

*   实现机器学习流程。

*   进行假设检验和描述性统计分析。

*   高效处理真实世界的数据集。

## 假设检验解决方案

### 1. 单样本 t 检验

#### 任务

给定一个数据样本，检验该样本的均值是否与假设的总体均值（例如 μ = 100）存在显著差异。

#### 解决方案

```python
import numpy as np

from scipy.stats import ttest_1samp

##### Generate synthetic data

np.random.seed(0)

data = np.random.normal(loc=105, scale=10, size=50)

##### Hypothesized population mean

population_mean = 100

##### Perform one-sample t-test

t_stat, p_value = ttest_1samp(data, population_mean)

print("One-Sample t-Test")

print(f"t-statistic: {t_stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`（常用的显著性水平），我们拒绝真实均值等于 100 的原假设。

### 2. 双样本 t 检验（独立样本）

#### 任务

比较两个独立组（例如，A 组与 B 组）的均值，看它们是否存在显著差异。

#### 解决方案

```python
import numpy as np

from scipy.stats import ttest_ind

np.random.seed(1)

group_a = np.random.normal(loc=100, scale=10, size=30)

group_b = np.random.normal(loc=105, scale=10, size=30)

t_stat, p_value = ttest_ind(group_a, group_b)

print("\nTwo-Sample t-Test (Independent)")

print(f"t-statistic: {t_stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，则两组的均值在统计学上存在显著差异。

### 3. 配对 t 检验（相关样本）

#### 任务

比较两个相关（配对）样本的均值（例如，对同一受试者进行的前后测量）。

#### 解决方案

```python
import numpy as np

from scipy.stats import ttest_rel

np.random.seed(2)

before = np.random.normal(loc=100, scale=10, size=30)

##### Simulate an "after" effect by adding a constant shift

after = before + np.random.normal(loc=5, scale=3, size=30)

t_stat, p_value = ttest_rel(before, after)

print("\nPaired t-Test (Dependent Samples)")

print(f"t-statistic: {t_stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，则“前”和“后”的测量值之间存在显著差异。

### 4. 单因素方差分析

#### 任务

确定三个或更多组的均值之间是否存在显著差异。

#### 解决方案

```python
import numpy as np

from scipy.stats import f_oneway

np.random.seed(3)

group1 = np.random.normal(loc=100, scale=10, size=30)

group2 = np.random.normal(loc=105, scale=10, size=30)

group3 = np.random.normal(loc=110, scale=10, size=30)

f_stat, p_value = f_oneway(group1, group2, group3)

print("\nOne-Way ANOVA")

print(f"F-statistic: {f_stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，则至少有一个组的均值与其他组存在显著差异。

### 5. 卡方独立性检验

#### 任务

使用列联表检验两个分类变量是否独立。

#### 解决方案

```python
import numpy as np

from scipy.stats import chi2_contingency

##### Example contingency table (rows: outcome categories, columns: groups)

contingency_table = np.array([

    [10, 20, 30],

    [ 6, 15, 25]

])

chi2, p_value, dof, expected = chi2_contingency(contingency_table)

print("\nChi-Square Test of Independence")

print(f"Chi-squared: {chi2:.3f}, p-value: {p_value:.3f}")

print(f"Degrees of freedom: {dof}")

print("Expected frequencies:\n", expected)
```

**解释：** 如果 `p_value < 0.05`，则两个分类变量不独立。

### 6. Wilcoxon 符号秩检验

#### 任务

当正态性假设可能被违反时，使用非参数 Wilcoxon 符号秩检验来分析配对数据。

#### 解决方案

```python
import numpy as np

from scipy.stats import wilcoxon

np.random.seed(4)

data1 = np.random.normal(loc=100, scale=10, size=30)

data2 = data1 + np.random.normal(loc=5, scale=5, size=30)

stat, p_value = wilcoxon(data1, data2)

print("\nWilcoxon Signed-Rank Test")

print(f"Statistic: {stat}, p-value: {p_value:.3f}")
```

**解释：** 类似于配对 t 检验，但不假设数据服从正态分布。

### 7. Mann-Whitney U 检验

#### 任务

比较两个独立样本（双样本 t 检验的非参数替代方法）。

#### 解决方案

```python
import numpy as np

from scipy.stats import mannwhitneyu

np.random.seed(5)

group_a = np.random.gamma(shape=2, scale=2, size=30)

group_b = np.random.gamma(shape=2, scale=2, size=30) + 1.0   

##### shift distribution

stat, p_value = mannwhitneyu(group_a, group_b, alternative='two-sided')

print("\nMann-Whitney U Test")

print(f"U-statistic: {stat}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，则两组的中位数（或整体分布）存在显著差异。

### 8. Shapiro-Wilk 检验（正态性检验）

#### 任务

检查样本是否服从正态分布。

#### 解决方案

```python
import numpy as np

from scipy.stats import shapiro

np.random.seed(6)

data = np.random.normal(loc=100, scale=10, size=30)

stat, p_value = shapiro(data)

print("\nShapiro-Wilk Normality Test")

print(f"Statistic: {stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，我们拒绝正态性假设；否则，数据没有显著偏离正态分布。

### 9. Kolmogorov-Smirnov (K-S) 检验

#### 任务

将样本分布与理论分布（例如，已知均值和标准差的正态分布）进行比较，或比较两个样本。

#### 解决方案（与正态分布比较）

```python
import numpy as np

from scipy.stats import kstest

np.random.seed(7)

data = np.random.normal(loc=100, scale=10, size=50)

##### Compare data to a normal distribution with mean=100, std=10

stat, p_value = kstest(data, 'norm', args=(100, 10))

print("\nKolmogorov-Smirnov Test")

print(f"KS statistic: {stat:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value < 0.05`，则样本分布与指定的分布存在显著差异。



### 10. 皮尔逊相关系数检验

**任务**

检验两个连续变量之间的线性关系。

**解决方案**

```python
import numpy as np
from scipy.stats import pearsonr

np.random.seed(8)
x = np.random.normal(loc=50, scale=5, size=30)
y = x * 1.5 + np.random.normal(loc=0, scale=3, size=30)   # strong positive relationship

corr_coeff, p_value = pearsonr(x, y)
print("\nPearson Correlation Coefficient Test")
print(f"Correlation coefficient: {corr_coeff:.3f}, p-value: {p_value:.3f}")
```

**解释：** 如果 `p_value` < 0.05，则 `x` 和 `y` 之间存在显著的线性相关性。`corr_coeff` 表示相关性的强度和方向。

## 用于数据科学的 Python 包

### 按类别划分的数据科学包

#### 数据操作与分析

*   `NumPy` - 用于数值计算和数组操作
*   `Pandas` - 用于数据操作和分析
*   `SciPy` - 用于科学和技术计算
*   `Statsmodels` - 用于统计建模

#### 可视化

*   `Matplotlib` - 用于创建静态数据可视化
*   `Seaborn` - 用于统计数据可视化
*   `Plotly` - 用于交互式数据可视化
*   `Bokeh` - 用于创建交互式可视化
*   `Altair` - 用于声明式统计可视化

#### 机器学习与深度学习

*   `Scikit-learn` - 用于机器学习算法
*   `TensorFlow` - 用于深度学习和神经网络
*   `PyTorch` - 用于深度学习和人工智能
*   `Keras` - 用于构建神经网络
*   `XGBoost` - 用于梯度提升
*   `PyCaret` - 用于自动化机器学习

#### 自然语言处理

*   `NLTK` - 用于自然语言处理
*   `Spacy` - 用于高级自然语言处理
*   `Gensim` - 用于主题建模和文档相似性

#### 网页抓取与开发

*   `BeautifulSoup` - 用于网页抓取
*   `Scrapy` - 用于网络爬虫
*   `Dash` - 用于构建分析型 Web 应用程序

#### 开发工具与实用程序

*   `Pytest` - 用于测试 Python 代码
*   `Jupyter` - 用于交互式计算和数据展示
*   `Dask` - 用于并行计算
*   `OpenCV` - 用于计算机视觉任务

## 因子分析估计示例

### 使用 Python 的因子分析示例

为了演示因子分析，让我们考虑一个使用 Python 的 `factor_analyzer` 库的实际示例。

#### 安装所需库

确保你已安装必要的库。你可以使用 `pip` 进行安装：

```bash
pip install factor_analyzer
pip install pandas
pip install matplotlib
pip install seaborn
```

#### Python 代码示例

```python
import pandas as pd
from factor_analyzer import FactorAnalyzer
import matplotlib.pyplot as plt
import seaborn as sns

##### Example Dataset: Psychometric Test Scores
data = {
    'Anxiety': [3, 2, 4, 3, 5, 2, 4, 3, 2, 5],
    'Depression': [4, 3, 5, 4, 6, 3, 5, 4, 3, 6],
    'Stress': [3, 2, 4, 3, 5, 2, 4, 3, 2, 5],
    'Happiness': [5, 6, 4, 5, 2, 6, 4, 5, 6, 2],
    'Wellness': [4, 5, 3, 4, 1, 5, 3, 4, 5, 1]
}
df = pd.DataFrame(data)

##### Display the dataset
print("Dataset:")
print(df)

##### Step 1: Check Bartlett’s Test of Sphericity and Kaiser-Meyer-Olkin (KMO) Measure
from factor_analyzer.factor_analyzer import calculate_bartlett_sphericity, calculate_kmo
chi_square_value, p_value = calculate_bartlett_sphericity(df)
kmo_all, kmo_model = calculate_kmo(df)
print("\nBartlett’s Test of Sphericity:")
print(f"Chi-Square: {chi_square_value}, p-value: {p_value}")
print("\nKaiser-Meyer-Olkin (KMO) Test:")
print(f"KMO Model: {kmo_model}")

##### Step 2: Determine the Number of Factors
fa = FactorAnalyzer(rotation=None)
fa.fit(df)

###### Check Eigenvalues
ev, v = fa.get_eigenvalues()
print("\nEigenvalues:")
for i, eigenvalue in enumerate(ev, start=1):
    print(f"Factor {i}: {eigenvalue}")

###### Plot Scree Plot
plt.figure(figsize=(8, 6))
plt.scatter(range(1, df.shape[1]+1), ev)
plt.plot(range(1, df.shape[1]+1), ev, 'r--')
plt.title('Scree Plot')
plt.xlabel('Factor')
plt.ylabel('Eigenvalue')
plt.grid(True)
plt.show()

##### Step 3: Extract Factors
fa = FactorAnalyzer(n_factors=2, rotation='varimax')
fa.fit(df)

###### Get Factor Loadings
loadings = fa.loadings_
print("\nFactor Loadings:")
print(pd.DataFrame(loadings, index=df.columns, columns=['Factor1', 'Factor2']))

##### Step 4: Visualize Factor Loadings
plt.figure(figsize=(8, 6))
sns.heatmap(pd.DataFrame(loadings, index=df.columns, columns=['Factor1', 'Factor2']),
            annot=True, cmap='coolwarm', center=0)
plt.title('Factor Loadings Heatmap')
plt.show()

##### Step 5: Compute Factor Scores
factor_scores = fa.transform(df)
df_scores = pd.DataFrame(factor_scores, columns=['Factor1', 'Factor2'])
print("\nFactor Scores:")
print(df_scores)

##### Optional: Biplot (Requires Additional Libraries)
##### This is a simplified version for demonstration purposes.
plt.figure(figsize=(10, 8))
sns.scatterplot(x='Factor1', y='Factor2', data=df_scores, s=100, alpha=0.7)
for i, feature in enumerate(df.columns):
    plt.arrow(0, 0, loadings[i,0]*1.5, loadings[i,1]*1.5,
              color='r', alpha=0.5)
    plt.text(loadings[i,0]*1.7, loadings[i,1]*1.7, feature,
             color='r', ha='center', va='center')
plt.title('Factor Analysis Biplot')
plt.xlabel('Factor 1')
plt.ylabel('Factor 2')
plt.grid(True)
plt.show()
```

#### 代码解释

1.  **数据集创建：**
    *   创建了一个包含五个观测变量（`Anxiety`、`Depression`、`Stress`、`Happiness`、`Wellness`）的简单数据集。

2.  **假设检验：**
    *   **巴特利特球形检验：** 检验相关系数矩阵是否与单位矩阵有显著差异。显著的 `p_value`（例如 < 0.05）表明因子分析可能是合适的。
    *   **Kaiser-Meyer-Olkin (KMO) 检验：** 衡量抽样充分性。值越接近 1，表明因子分析可能越有用。

3.  **确定因子数量：**
    *   **特征值：** 通常保留特征值 > 1 的因子。
    *   **碎石图：** 一种可视化工具，通过识别“肘部”点来帮助决定因子数量。

4.  **提取因子：**
    *   使用方差最大旋转提取两个因子，以提高可解释性。

5.  **因子载荷：**
    *   以表格形式展示，并使用热图进行可视化。
    *   表示变量与因子之间关系的强度和方向。

6.  **因子得分：**
    *   代表每个观测值的潜在因子的估计值。

7.  **双标图：**
    *   将得分和载荷结合在一张图中，同时展示观测值和变量对因子的贡献。

#### 示例输出解释

##### 因子载荷表

```
Factor Loadings:
               Factor1  Factor2
Anxiety        0.700    0.200
Depression     0.650    0.250
Stress         0.750    0.150
Happiness      0.100    0.850
Wellness       0.050    0.800
```

*   **因子 1：** 在 `Anxiety`、`Depression` 和 `Stress` 上有很强的载荷，表明它代表了一个共同的构念，如“负面情绪状态”。
*   **因子 2：** 在 `Happiness` 和 `Wellness` 上有很强的载荷，表明它捕捉了“积极幸福感”。

##### 因子得分

```
   Factor1  Factor2
0      1.2     -0.3
1     -1.0      0.2
2      0.8     -0.1
3      1.1     -0.4
4     -1.2      0.3
5     -0.9      0.1
6      0.7     -0.2
7      1.0     -0.3
8     -1.1      0.2
9      0.9     -0.1
```

*   `Factor1` 得分高的观测值表现出高水平的负面情绪状态。
*   `Factor2` 得分高的观测值表现出高水平的积极幸福感。

## 术语表

### A

**算法：** 一组用于执行任务或解决问题的规则或步骤，通常以 Python 等编程语言中的代码形式实现。

**Anaconda：** 一个流行的 Python 和 R 开源发行版，用于科学计算，包括数据分析、机器学习等工具。




一套用于构建和交互软件应用程序的协议和工具集，通常用于访问 Python 库中的数据或功能。

### B

一种集成学习技术，通过在不同数据子集上训练多个模型，并结合它们的预测结果。

一种统计方法，应用贝叶斯定理，根据获取的证据更新假设的概率。

无法用传统数据处理工具高效处理的超大规模数据集，通常需要分布式计算。

### C

一种监督学习任务，涉及为输入数据预测离散类别，例如垃圾邮件检测。

一种无监督学习任务，根据相似性将数据分组为簇，例如客户细分。

一种统计度量，描述两个变量线性相关的程度，范围从-1 到 1。

一种评估机器学习模型对未见数据泛化能力的技术，通过将数据集划分为训练子集和测试子集来实现。

### D

通过处理缺失值、纠正错误并格式化数据以进行分析的数据准备过程。

Python 中的一种二维表格数据结构，常见于`pandas`等库中，其中列可以容纳不同类型的数据。

一种预处理步骤，将数据缩放到一个共同范围（通常在 0 到 1 之间），以提高机器学习算法的性能。

一种基于决策规则将数据拆分为分支的机器学习模型，常用于分类和回归任务。

机器学习的一个子集，使用具有多层的神经网络来建模数据中的复杂模式。

### E

一种通过总结数据集主要特征来分析数据集的方法，通常使用可视化技术。

一种机器学习技术，通过结合多个模型的预测来提高准确性，例如袋装法和提升法。

### F

选择、转换和创建输入变量以提高机器学习模型性能的过程。

一种预处理步骤，调整特征的范围以确保它们对分析的贡献相等，例如标准化或归一化。

### G

一种优化算法，通过沿最陡下降方向迭代更新模型参数来最小化损失函数。

一种超参数优化方法，系统地搜索指定的超参数子集。

### H

数据集分布的图形表示，常用于探索性数据分析以可视化数据频率。

在训练前设置其值并控制训练过程的参数，例如学习率或随机森林中的树的数量。

### I

用替代值（如特征的均值、中位数或众数）替换缺失数据的过程。

统计学的一个分支，基于数据样本对总体进行推断。

以可理解的方式解释或呈现机器学习模型所做决策的能力。

### J

一个开源的 Web 应用程序，允许用户创建和共享包含实时代码、方程、可视化和叙述性文本的文档。

### K

一种流行的聚类算法，通过最小化点到其簇质心的距离，将数据划分为 K 个簇。

一种简单的机器学习算法，根据其最近邻的多数类别对数据点进行分类。

### L

一种回归算法，使用线性方程建模因变量和一个或多个自变量之间的关系。

一种分类算法，使用逻辑函数估计二元结果的概率。

### M

人工智能的一个子集，涉及训练算法进行预测或决策，而无需显式编程。

模型过度学习训练数据（包括噪声），导致在未见数据上表现不佳的情况。

模型过于简单，无法捕捉数据中的潜在模式，导致在训练和测试数据上表现不佳的情况。

### N

一种预处理步骤，将数据缩放为均值为 0、标准差为 1，常用于特征缩放。

一个基础的 Python 数值计算库，提供对数组、矩阵和数学函数的支持。

### O

数据集中与其他观测值显著不同的数据点，可能表示变异性、错误或不同的潜在模式。

机器学习模型过度拟合训练数据但无法泛化到新的、未见数据的情况。

### P

一个提供高级数据操作工具的 Python 库，包括 DataFrame 和 Series，用于处理结构化数据。

一种降维技术，将数据转换为更小的不相关组件集，同时保留大部分方差。

一种高级编程语言，因其简洁性和丰富的库生态系统而广泛用于数据科学和分析。

### R

一种集成学习方法，构建多个决策树并结合它们的输出，以提高分类或回归的准确性。

一种监督学习任务，基于输入特征预测连续值，例如房价预测。

### S

一个流行的 Python 机器学习库，提供分类、回归、聚类等工具。

一种监督学习算法，寻找最佳分离数据为不同类别的超平面。

一种机器学习类型，模型在标记数据上训练，学习将输入映射到输出。

### T

用于评估机器学习模型训练后性能的数据子集。

用于训练机器学习模型的数据子集，使其能够学习模式和关系。

### U

一种机器学习类型，模型在未标记数据中识别模式和结构，例如聚类。

模型过于简单，无法捕捉数据中的潜在模式，导致在训练集和测试集上表现不佳的情况。

### V

用于调整机器学习模型超参数并防止过拟合的数据子集。

创建数据的图形表示以有效探索、分析和呈现发现的过程。

### W

从网站提取数据的过程，通常使用`Beautiful Soup`或`Scrapy`等 Python 库。

### X

一个为速度和性能设计的强大梯度提升库，广泛用于机器学习竞赛。

### Y

Python 中的一个关键字，在生成器中使用，一次返回一个值，实现对大型数据集的内存高效迭代。

### Z

一种统计度量，描述数据点偏离均值的标准差数量，常用于异常值检测。

