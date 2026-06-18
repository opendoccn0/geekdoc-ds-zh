
![](img/cover.jpeg)

1.  标题页

2.  封面

3.  目录

# 前言

## 动机

你在数据科学项目中是否遇到过这些情况？

*   你的 Jupyter Notebook 开始时很简单，但随着项目进展变得一团糟。

*   调试耗时极长，因为代码分散且组织混乱。

*   包安装破坏了你的环境，浪费数小时进行故障排除。

*   代码难以适应新的数据集或需求。

*   代码在不同环境中无法一致运行。

*   变更难以追踪，也难以回滚到之前的工作版本。

*   之前编写的代码难以重用和扩展。

*   关键错误在开发后期才暴露。

*   添加新功能感觉有风险，因为可能导致回归问题。

这些挑战源于探索性数据分析与生产级软件工程实践之间的差距。本书旨在弥合这一差距。

本书涵盖了构建生产就绪数据科学应用所需的广泛主题。以下是你将学到的内容概览：

1.  **代码版本控制：** 探索 Git 等版本控制系统，学习如何将版本控制实践应用于你的代码，使你能够跟踪变更、与他人协作并有效管理代码库。

2.  **依赖管理：** 学习如何使用 `pip` 或 `poetry` 等工具处理 Python 包依赖，确保项目环境的一致性和可复现性。

3.  **Python 模块与包：** 掌握 Python 模块和包的创建、组织和使用，以高效地构建代码结构并促进重用。

4.  **Python 变量、函数与类：** 学习使用变量、函数和类编写清晰、模块化代码的技术，以实现更好的代码组织和重用。

5.  **单元测试：** 学习如何使用 `pytest` 等框架编写有效的单元测试，以便尽早发现错误、提高代码质量并便于未来的代码修改。

6.  **项目配置：** 学习如何将配置参数与代码逻辑分离，以便更轻松地进行自定义和跨不同环境部署。

7.  **日志记录与异常处理：** 学习如何生成有助于调试、故障排除和监控应用程序行为的详细日志消息。

8.  **数据验证：** 探索验证数据类型、范围、格式和一致性的技术，以构建更可靠、更健壮的数据科学管道。

9.  **数据版本控制：** 学习数据版本控制的策略和工具，确保数据科学项目的可复现性和可追溯性。

10. **项目打包：** 探索如何为分发构建项目结构、创建安装文件，并将你的包发布到 PyPI，使他人能够轻松安装和使用你的代码。

11. **构建 CI 流水线：** 学习如何设置持续集成（CI）以自动化代码测试和文档生成，确保代码质量并促进协作开发。

12. **Jupyter Notebook 最佳实践：** 掌握创建结构良好、可复现和可共享的 Jupyter notebook 的技术，包括单元组织、Markdown 使用和版本控制集成。

## 目标读者

本书的主要读者包括：

1.  **数据科学家：** 精通数据分析、机器学习和统计建模，但可能缺乏生产环境所需软件工程实践经验的专业人士。

2.  **数据分析师：** 处理数据并创建分析，但希望提高项目可扩展性和可维护性的人员。

3.  **机器学习工程师：** 希望弥合模型创建与生产环境部署之间差距的专业人士。

4.  **数据科学学生：** 希望学习从学术项目过渡到行业标准实践所需实用技能的高年级学生或应届毕业生。

5.  **科研人员：** 在学术界或研究机构工作，希望使自己的工作更具可复现性并更易于协作的人员。

6.  **数据科学团队负责人：** 负责改进团队工作流程和代码质量的专业人士。

## 前置要求

*   熟悉 Python 基本概念、语法和数据结构。

*   对基本数据科学概念有基础性理解，例如数据处理和模型训练。

*   具备使用命令行界面执行目录导航和运行脚本等任务的基本知识。

*   对 `pandas`、`NumPy` 和 `matplotlib` 等流行数据科学工具的基本熟悉将有所帮助，但不是强制性的。

## 本书特色

1.  **语言简明：** 本书材料以易于理解的方式呈现，使复杂概念更易于学习者掌握。

2.  **视觉辅助：** 每个概念和主题都配有清晰、美观的图表和示例，增强理解并提供视觉辅助以促进记忆。

3.  **实践示例：** 提供的示例与数据科学项目直接相关，为讨论的概念提供实际应用。

## 动手实践示例

本书附带一个全面的 GitHub 仓库，包含所讨论每个概念的实际实现：

[`github.com/khuyentran1401/production-ready-data-science-code`](https://github.com/khuyentran1401/production-ready-data-science-code)

每个目录都包含可运行的示例、示例数据和详细的 README 文件，帮助你立即练习这些概念。

## 关于作者

Khuyen Tran 改变了数据科学家学习和工作的方式。作为 Towards Data Science 的顶级撰稿人，她撰写了超过 180 篇文章，帮助数据专业人士弥合原型设计与生产之间的差距。

作为 CodeCut 的创始人，她在她的通讯中每日发布 Python 技巧，每月阅读量超过 10,000 次，并建立了拥有 110,000 名 LinkedIn 关注者的社区。

此前，她曾担任埃森哲的 MLOps 工程师和高级数据工程师，为全球客户构建企业数据解决方案。

# 版权信息

**生产就绪数据科学：使用 Python 从原型到生产**

版权所有 © 2025 Khuyen Tran

保留所有权利。未经作者事先书面许可，不得以任何形式或任何方式（包括影印、录音或其他电子或机械方法）复制、分发或传播本出版物的任何部分，但版权法允许的简短引述用于评论和某些其他非商业用途的情况除外。

**第一版**

**出版日期：** 2025 年 1 月

**出版方：** CodeCut Technologies LLC

**作者：** Khuyen Tran

**联系方式：** `khuyentran@codecut.ai` 或访问 `codecut.ai`

* * *

**免责声明**

本书中的信息按“原样”基础分发，不作任何担保。虽然在准备本作品时已采取一切预防措施，但作者和出版商均不对因本书所含信息直接或间接导致或据称导致的任何损失或损害对任何个人或实体承担责任。

本书中提供的代码示例和技术仅供教育目的。读者在生产环境中实施这些技术时应谨慎并遵循最佳实践。

**商标**

本书中提及的所有商标均为其各自所有者的财产。

# 1 版本控制

## 1.1 什么是版本控制？



版本控制是一个跟踪文件变更的系统，它使软件开发者能够以安全、有序和高效的方式进行协作。版本控制允许团队高效地管理其代码库，在需要时回退更改，并安全地尝试代码变更。

## 1.2 为什么版本控制至关重要？

版本控制在数据科学项目中尤为重要，原因有以下几个关键点。

### 1.2.1 跟踪变更并轻松回退

版本控制通过跟踪每一次代码变更来提供安全性和效率，允许在问题发生时快速恢复，并维护完整的项目历史记录。

设想一下，在没有版本控制的情况下开发一个用于客户流失预测的机器学习模型。在对你的 `model.py` 文件进行重大更改后，测试显示性能下降。由于没有准确的变更记录，你花费数小时手动尝试撤销修改，过程中还可能引入新的错误。

版本控制通过让你在开发过程中定期提交更改来解决这个问题。当测试显示性能下降时，你可以查看提交历史，识别出有问题的更改，并回退到之前的工作状态，如 图 1.1 所示。

![](img/file0.png)

图 1.1：机器学习模型开发的版本控制工作流

### 1.2.2 高效协作

版本控制通过消除文件冲突、跟踪贡献者更改以及实现有序的项目协调，改变了团队协作方式。

设想一个有多个团队成员的数据分析项目，每个人都在自己的本地机器或共享驱动器上保存工作。合并每个人的工作会导致文件版本冲突和更改被覆盖。你花费数小时手动合并不同的代码版本，试图协调差异并确保没有内容丢失。

版本控制提供了一个共享仓库，每个团队成员可以在自己的分支上工作，而不影响主代码库。更改会附带贡献者信息和时间戳进行跟踪，从而能够安全地合并回主分支，如 图 1.2 所示。

![](img/file1.png)

图 1.2：版本控制中的分支与合并工作流

### 1.2.3 可靠地重现结果

版本控制通过跟踪确切的代码版本并消除对哪些文件生成了特定结果的猜测，提供了可靠的研究重现能力。

设想这个场景：你发布了一个机器学习模型，然后需要在六个月后重现结果。没有版本控制，你会发现多个脚本副本有细微差异，但无法确定哪个版本创建了发布的结果。

版本控制通过让你标记用于发布的确切代码版本来消除这种不确定性。当你需要重现结果时，只需检出标记的版本即可重新创建分析，如 图 1.3 所示。

![](img/file2.png)

图 1.3：使用代码的标记版本重现分析

### 1.2.4 安全地进行实验

版本控制通过为代码变更提供安全网，消除了对实验的恐惧。你无需通过直接修改来冒生产系统的风险，而是可以隔离地测试想法，保持系统稳定性，并从失败的实验中快速恢复。

设想这个场景：你正在处理一个每天处理客户数据的生产数据工作流，并想测试一项优化。没有版本控制，你直接修改生产代码。你的实验失败，破坏了系统并中断了日常数据流，而你则在压力下艰难地尝试回退更改。

有了版本控制，你可以创建一个名为 `feature/new-processing` 的新分支，并在不影响主生产代码的情况下自由尝试你的新想法。在彻底测试你的实验后，你创建一个拉取请求，将你的更改合并到 `main` 分支。

如果你的更改不起作用，你只需丢弃实验分支，而不会影响生产代码，如 图 1.4 所示，让你能够无惧破坏现有系统地进行创新。

![](img/file3.png)

图 1.4：丢弃失败的实验分支

### 1.2.5 安全地备份你的项目

版本控制通过创建自动备份和保存项目历史来保护你的工作。你可以从计算机崩溃、意外删除和其他灾难中恢复，而不会丢失进度。

想象一下，你花了数周时间在一个数据科学项目上，在代码和文件上取得了稳步进展。你的计算机崩溃了，你意识到你没有项目的备份。你失去了所有辛勤的工作，必须从头开始。这变成了一个令人沮丧且耗时的过程，严重拖慢了你的项目进度。

版本控制通过让你为项目创建一个仓库并定期提交更改来解决这个问题。仓库既是项目历史也是备份，确保你的代码安全。如果你的计算机崩溃或你意外删除了文件，你只需从仓库恢复项目即可，如 图 1.5 所示。

![](img/file4.png)

图 1.5：从远程仓库恢复项目

## 1.3 使用 Git 进行版本控制

为了实施有效的版本控制并从中受益，开发者需要一个强大的工具。这就是 [Git](https://git-scm.com/) 的用武之地。Git 是一个免费的开源版本控制工具，它无处不在，并受到全球开发者的信赖。

### 1.3.1 Git 关键概念

在深入使用 Git 之前，让我们先了解一些关键术语：

*   **工作目录**：这是你计算机上用于积极处理项目文件的目录。

*   **本地仓库**：这是你工作目录中一个隐藏的 `.git` 文件夹，包含项目的完整历史记录。当你提交更改时，它们会存储在这里。

*   **远程仓库**：这是托管在服务器（如 GitHub 或 GitLab）上的项目版本。远程仓库允许你备份代码并与他人协作。你可以向仓库推送更改，也可以从仓库拉取更新。

图 1.6 展示了 Git 版本控制的组成部分。

![](img/file5.png)

图 1.6：Git 版本控制的组成部分

让我们探索如何在不同场景中有效地使用 Git。

### 1.3.2 场景 1：开始一个新项目

当开始一个新的数据科学项目时，从一开始就建立版本控制为开发奠定了坚实的基础。此场景涵盖了从在项目目录中初始化 Git 到连接远程仓库以进行备份和协作的完整工作流。

#### 1.3.2.1 概述

此工作流涉及三个主要阶段：

*   创建本地仓库

*   进行你的第一次提交

*   连接到远程仓库以进行备份

#### 1.3.2.2 分步流程

**阶段 1：初始化本地仓库**

1.  在你的工作目录中初始化一个新的 Git 仓库：

    ```
    git init
    ```

**阶段 2：创建第一次提交**

2.  暂存 Git 仓库中的更改或新文件：

    ```
    # 添加所有更改和新文件
    git add .
    ```

3.  查看要提交的更改列表：

    ```
    git status
    ```

    ```
    Changes to be committed:

          new file:   .gitignore
          new file:   .pre-commit-config.yaml
          ...
    ```

4.  将暂存的更改永久保存到本地仓库的历史记录中，并附上提交信息：

    ```
    git commit -m 'init commit'
    ```

**阶段 3：连接到远程仓库**



5.  在 GitHub/GitLab 上创建一个仓库并添加远程连接。如果你使用 GitHub 作为远程仓库，请[在 GitHub 上创建一个新仓库](https://github.com/new)并复制其 URL。然后，使用名称 `origin` 将该 URL 添加到你的本地 Git 仓库：

    ```
    git remote add origin <repository URL>
    ```

6.  推送你的初始提交以建立远程备份：

    ```
    # 推送到 origin 仓库的 main 分支
    git push origin main
    ```

图 1.7 展示了此工作流程。

![](img/file6.png)

图 1.7：初始化 Git 仓库并将项目上传到远程仓库

### 1.3.3 场景二：为现有项目做贡献

当你想为一个现有的数据科学项目（无论是开源库还是你团队的代码库）做贡献时，你需要在不干扰主项目的情况下安全地集成你的更改。此场景涵盖了从 fork 和克隆到通过拉取请求提交贡献的完整工作流程。

#### 1.3.3.1 概述

此工作流程涉及四个主要阶段：

*   获取项目代码的访问权限

*   设置你的本地开发环境

*   进行并测试你的更改

*   提交你的贡献以供审查

#### 1.3.3.2 分步流程

**阶段一：获取项目代码的访问权限**

1.  如果你对主仓库没有写入权限，请在 GitHub 上 fork 该仓库。

2.  使用 `git clone` 在你的机器上创建远程仓库的本地副本。

    ```
    git clone https://github.com/username/project-name.git
    ```

**阶段二：设置你的开发环境**

3.  导航到项目目录：

    ```
    cd project-name
    ```

4.  创建并切换到一个新分支，以便在不影响主代码库的情况下安全地开发你的更改：

    ```
    git checkout -b <branch-name>
    ```

**阶段三：实施你的更改**

5.  在新分支中进行代码修改。

6.  暂存、提交并推送你的更改：

    ```
    git add .
    git commit -m "Descriptive message about your changes"
    git push origin <branch-name>
    ```

**阶段四：提交你的贡献**

7.  在 GitHub 上创建一个拉取请求，以提议合并你的更改。这使得项目维护者能够在将你的贡献集成到主项目之前进行审查。

图 1.8 展示了此流程。

![](img/file7.png)

图 1.8：拉取请求工作流程

### 1.3.4 场景三：保持同步

在团队项目中工作或为活跃的仓库做贡献时，主分支通常会在你开发功能时收到更新。此场景涵盖了如何使你的本地工作与远程更改保持同步，以避免冲突并维护一个最新的代码库。

#### 1.3.4.1 概述

此工作流程涉及两个主要阶段：

*   保护你当前的工作

*   集成远程更新

#### 1.3.4.2 分步流程

**阶段一：保护你当前的工作**

1.  通过暂存和提交你的本地更改来确保你的本地工作已保存。这可以防止丢失你的进度：

    ```
    git add .
    git commit -m 'commit-2'
    ```

**阶段二：集成远程更新**

2.  使用 `git pull` 从远程主分支拉取更改，这会创建一个合并提交，将你的工作与最新的更新结合起来：

    ```
    git pull origin main
    ```

图 1.9 展示了此流程。

![](img/file8.png)

图 1.9：将远程主分支的更改合并到本地 feat-2 分支

## 1.4 版本控制的最佳实践

### 1.4.1 错误恢复与历史管理

你是否曾经推送了一个提交，然后立刻意识到它包含一个 bug？当你需要在共享仓库中撤销更改时，选择正确的恢复方法可以防止干扰团队工作流程并维护项目完整性。

Git 提供了两种主要方法来处理这些情况：

*   **使用 `git revert` 进行安全恢复**：创建新的提交来撤销更改，保留完整的历史记录

*   **使用 `git reset` 重写历史**：将分支指针移动到不同的提交，有效地重写历史

#### 1.4.1.1 当你需要保留历史记录时

在以下情况下使用 `git revert`：

*   提交已推送到共享仓库

*   在重视历史记录保留的团队环境中工作

*   你想维护完整的更改审计跟踪

要撤销特定的提交，首先识别提交哈希：

```
git log
```

```
commit 0b9bee172936b45c3007b6bf6fa387ac51bdeb8c
    commit-2

commit 992601c3fb66bf1a39cec566bb88a832305d705f
    commit-1
```

然后使用 `git revert` 和提交哈希：

```
git revert 992601c3fb66bf1a39cec566bb88a832305d705f
```

图 1.10 展示了 git revert 流程。

#### 1.4.1.2 当你需要移除提交时

在以下情况下使用 `git reset`：

*   提交仅存在于你的本地仓库中

*   你需要从历史记录中完全移除提交

*   在共享之前在私有功能分支上工作

要重置提交，使用 `git log` 识别目标提交哈希，然后选择你的重置类型：

```
##### 软重置：保留更改在暂存区
git reset --soft <commit-hash>

##### 混合重置：保留更改不在暂存区（默认）
git reset <commit-hash>

##### 硬重置：丢弃所有更改
git reset --hard <commit-hash>
```

图 1.11 展示了 git reset 流程。

![](img/file9.png)

图 1.10：Git revert 创建新提交以撤销更改

![](img/file10.png)

图 1.11：Git reset 从历史记录中移除提交

**警告**

警告：与 `git revert` 不同，`git reset` 会重写提交历史。切勿对已推送到共享仓库的提交使用 `git reset`，因为这可能会给其他团队成员带来问题。

### 1.4.2 管理未提交的工作

你是否曾经在深入编码时，突然需要从远程仓库拉取更新，但你的更改尚未准备好提交？正确管理进行中的工作可以防止更改丢失并维护干净的开发工作流程。

Git stash 提供了一种临时存储未提交更改的解决方案：

*   **临时存储**：保存当前更改而不创建提交

*   **干净的工作区**：安全地切换分支或拉取更新

*   **轻松恢复**：准备继续时重新应用暂存的更改

例如，当你有未提交的更改但需要拉取更新时：

```
git status
```

```
On branch feat-2
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   file1.txt
        modified:   file2.txt
```

使用 `git stash` 临时保存你的更改：

```
git stash
```

现在你的工作目录是干净的：

```
git status
```

```
On branch feat-2
nothing to commit, working tree clean
```

你可以安全地拉取更新：

```
git pull origin feat-2
```

拉取后，重新应用你暂存的更改：

```
git stash pop
```

```
On branch feat-2
Changes not staged for commit:
(use "git add <file>..." to update what will be committed)
(use "git restore <file>..." to discard changes in working directory)
        modified:   file1.txt
        modified:   file2.txt
Dropped refs/stash@{0} (1234abcd5678efgh)
```

图 1.12 展示了此流程。

![](img/file11.png)

图 1.12：在拉取操作期间暂存和重新应用更改

### 1.4.3 忽略大型和私有文件

你是否曾经尝试克隆一个仓库，却不得不等待很长时间才能完成巨大的下载？当开发者在其 Git 仓库中包含大型数据集或机密凭证时，会导致仓库臃肿、速度缓慢、不安全且难以共享。



Git 的忽略功能通过让你指定哪些文件应排除在版本控制之外来解决这个问题。这有助于：

*   保持仓库小巧高效

*   保护敏感信息

*   减少对大型二进制文件不必要的版本跟踪

在项目根目录下创建一个 `.gitignore` 文件，以指定 Git 应忽略哪些文件和目录（如 示例 11.2 所示）。

```
##### Ignore large data files
*.csv
*.parquet
*.feather
*.h5

##### Ignore model files
*.pkl
*.joblib
*.pt

##### Ignore sensitive information
.env

##### Ignore Jupyter notebook checkpoints
.ipynb_checkpoints/

##### Ignore virtual environment
venv/
env/

##### Ignore IDE files
.vscode/
```

示例 1.1：`.gitignore`

### 1.4.4 频繁且有逻辑地提交

你是否曾费力理解一个大型提交中到底改了什么？混合了不相关更改的大型提交使得代码审查、理解以及选择性地回退特定修改变得困难。

当提交专注于项目的某个特定方面时，以下操作会变得更容易：

*   跟踪更改及其影响

*   审查代码修改

*   在需要时回退特定更改

*   理解项目的演进过程

*   向其他团队成员传达每次提交的作用

以下是一些带有清晰、描述性消息的小型提交示例：

```
##### Commit 1: Data preprocessing
git commit -m "Add data cleaning and preprocessing steps"

##### Commit 2: Feature engineering
git commit -m "Create new features for customer churn prediction"

##### Commit 3: Model training
git commit -m "Train initial random forest model"

##### Commit 4: Model evaluation
git commit -m "Add detailed model evaluation"

##### Commit 5: Model improvement
git commit -m "Optimize model hyperparameters"
```

### 1.4.5 合并前先获取

你是否曾运行 `git pull`，却发现工作目录中出现了意外的合并冲突或神秘的代码更改？使用 `git pull` 会自动合并远程更改而不进行审查，从而导致意外的冲突和无意的更改。

相反，请使用 `git fetch` 后跟 `git merge`，以便在合并前检查传入的更改。你可以审查新的提交、检查冲突，并决定何时以及如何将更新集成到你的工作中。

以下是获取和合并远程更改的步骤：

1.  从远程仓库获取最新更改，而不修改你的工作目录。

    ```
    git fetch origin
    ```

2.  审查更改：

    ```
    # Check differences between current branch and remote main
    git log ..origin/main
    ```

    ```
    e4f5g6h Update data preprocessing script
    d7e8f9a Add new feature extraction function
    ```

3.  一旦你对更改感到满意，就合并它们：

    ```
    git merge origin/main
    ```

    ```
    Updating a1b2c3d..e4f5g6h
    Fast-forward
    preprocessing.py | 15 ++++++++++++---
    feature_extraction.py | 25 +++++++++++++++++++++++++
    2 files changed, 37 insertions(+), 3 deletions(-)
    ```

图 1.13 展示了此过程。

![](img/file12.png)

图 1.13：获取和合并远程更改

## 1.5 关键要点

版本控制是数据科学家的必备工具，它能实现高效的协作、实验和项目管理。以下是本章的关键要点：

1.  版本控制的核心优势：

    *   跟踪更改，并在需要时回退到之前的版本

    *   与团队成员高效协作

    *   可靠地重现结果

    *   安全地进行实验，而不影响生产代码

    *   安全可靠地备份你的项目

2.  Git 基础知识：

    *   工作目录：你在此处对文件进行更改

    *   本地仓库：存储完整的项目历史

    *   远程仓库：托管代码以供备份和协作

    *   提交：带有描述性消息的更改快照

    *   分支：用于功能开发的隔离环境

3.  必备的 Git 命令：

    *   `git init`：启动一个新仓库

    *   `git add` 和 `git commit`：保存更改

    *   `git push` 和 `git pull`：与远程仓库同步

    *   `git branch` 和 `git checkout`：管理不同版本

    *   `git merge`：合并来自不同分支的更改

    *   `git revert` 和 `git reset`：在需要时撤销更改

4.  最佳实践：

    *   使用 `.gitignore` 排除大型文件和敏感数据

    *   进行小型、专注的提交，并附上清晰的消息

    *   合并前先获取以审查更改

    *   为新的开发创建功能分支

    *   在共享仓库中使用 `git revert`，仅在本地使用 `git reset`

    *   使用 `git stash` 存储进行中的工作

    *   定期与远程仓库同步

遵循这些实践并理解这些概念，你就能有效地管理代码、与他人协作，并维护一个干净、有序的项目历史。

# 2 依赖管理

## 2.1 什么是依赖管理？

### 2.1.1 依赖项

依赖项是项目所依赖的代码库或包。例如，在一个数据科学项目中，你可能会使用以下库：

*   `pandas` 用于数据操作和分析

*   `scikit-learn` 用于机器学习算法

*   `matplotlib` 和 `seaborn` 用于数据可视化

*   `requests` 用于发出 HTTP 请求

*   `pytest` 用于测试代码

外部包提供了你可以在项目中使用的功能，而无需从头开始编写所有内容。

### 2.1.2 依赖管理工具

依赖管理工具是帮助自动化和简化项目依赖管理过程的软件。依赖管理工具处理以下任务：

*   安装包及其依赖项

*   解决包之间的版本冲突

*   为不同项目创建隔离环境

*   生成依赖规范

*   将包更新到最新版本

*   确保在不同机器上环境的可重现性

Python 有多种可用的依赖管理工具，每种工具都有其特定的优缺点：

**pip**：简单但功能有限

*   优点：学习曲线平缓，生态系统成熟

*   缺点：无环境管理，解析速度慢

**Conda**：专注于科学计算

*   优点：内置环境，解析速度快

*   缺点：包管理有限，学习曲线中等

**uv**：现代且快速

*   优点：解析速度最快，包管理全面

*   缺点：生态系统在发展中，学习曲线中等

下一节将介绍适用于依赖管理的最佳实践，无论你选择哪种工具。

## 2.2 依赖管理的最佳实践

为了确保在 Python 数据科学项目中进行高效且有效的依赖管理，遵循一套最佳实践至关重要：

### 2.2.1 使用虚拟环境

数据科学家经常需要同时管理多个项目，每个项目都有独特的包版本要求。全局安装依赖项可能导致不同项目之间的冲突。

例如，一个项目可能需要 `pandas` 1.0 以保持与遗留代码的兼容性，而另一个项目则需要 `pandas` 2.0 以利用新功能。全局安装两个版本可能会导致兼容性问题，因为 Python 一次只能加载一个版本的包，如 图 2.1 所示。

![](img/file13.png)

图 2.1：两个项目之间冲突的包版本要求

为了解决这个问题，你可以为每个项目创建单独的虚拟环境。虚拟环境是一个隔离的 Python 环境。当你激活一个虚拟环境时，你安装的任何包都将仅安装在该环境中，而不是全局安装在你的系统上。



如图 2.2 所示，项目 A 的环境包含 pandas 版本 1，而项目 B 的环境包含 pandas 版本 2，从而避免了项目之间的任何版本冲突。

![](img/file14.png)

图 2.2：使用虚拟环境解决包版本冲突

### 2.2.2 避免为依赖项指定精确版本

在需求文件中指定精确版本或包含所有嵌套依赖项，可能导致设置过于僵化，从而阻碍有益的更新。

例如，在示例 2.1 中将 pandas 固定为 `1.3.3`，会阻止你获取 `1.3.4` 中的错误修复。然而，不受限制的版本在主版本从 `1.3.3` 跳跃到 `2.0.0` 时，存在引入破坏性变更的风险。

```
pandas==1.3.3
matplotlib==3.4.3
scikit-learn==0.24.2
```

示例 2.1：requirements.txt

```
numpy==1.21.2
python-dateutil==2.8.2
pytz==2021.1
six==1.16.0
cycler==0.10.0
kiwisolver==1.3.1
pillow==8.3.2
pyparsing==2.4.7
scipy==1.7.1
joblib==1.0.1
threadpoolctl==2.2.0
...
（可能还有数十个子依赖项）
```

示例 2.2：requirements.txt（续）

为了解决这个问题，可以使用版本范围来自动接收安全更新，同时防止破坏性变更。例如，示例 2.3 中的范围 `pandas>=1.3.3,<1.4.0` 可以让你获得 pandas 1.3.4 的改进，同时避免潜在的 pandas 1.4.0 不兼容性。

```
pandas>=1.3.3,<1.4.0
```

示例 2.3：requirements.txt

### 2.2.3 分离开发和生产依赖项

混合开发和生产依赖项会导致部署臃肿和潜在的冲突。

示例 2.4 将开发工具（`pytest`、`pre-commit`）与生产库（`scikit-learn`、`pandas`）结合在一起，迫使生产环境安装不必要的工具。

```
pytest # 开发
pre-commit # 开发
scikit-learn # 开发和生产
pandas # 开发和生产
```

示例 2.4：requirements.txt

相反，应将依赖项分为两个文件：`requirements.txt` 用于生产，`requirements-dev.txt` 用于开发。根据你的环境安装相应的文件，以便仅高效地部署必要的包。

```
pandas==1.3.3
matplotlib==3.4.3
scikit-learn==0.24.2
```

示例 2.5：requirements.txt

```
-r requirements.txt
pytest==6.2.5
black==21.9b0
flake8==3.9.2
```

示例 2.6：requirements-dev.txt

安装生产依赖项：

```
pip install -r requirements.txt
```

安装开发依赖项：

```
pip install -r requirements-dev.txt
```

## 2.3 使用 uv 管理依赖项

[uv](https://github.com/astral-sh/uv) 是一个用 Rust 编写的现代 Python 包安装器和解析器。虽然有许多库可以管理 Python 依赖项，但 uv 因其卓越的速度和可靠性而脱颖而出。

uv 的 Rust 实现带来了几个关键的性能和可靠性优势：

*   安装包的速度比 pip 快 10-20 倍，使其非常适合大型项目

*   在处理复杂的依赖树时，比其他包管理器使用更少的内存

uv 还可以作为 pip 的直接替代品，通过其优化的 Rust 实现提供更快的包安装和依赖解析。以下是 uv 整合到一个简化界面中的工具概览：

| uv 功能 | 替代的工具 |
| --- | --- |
| 依赖项管理 | pip、pip-tools、Poetry |
| 虚拟环境创建 | virtualenv、venv、Poetry |
| CLI 工具执行 | pipx |
| Python 版本管理 | pyenv |
| 项目管理 | Poetry |

你可以将 uv 安装为独立的可执行文件或 Python 包。请按照[安装指南](https://docs.astral.sh/uv/getting-started/installation/)开始使用。

让我们探索 uv 的功能。

### 2.3.1 轻松初始化项目

uv 通过为你处理所有设置复杂性来简化项目初始化。无需手动创建配置文件和设置项目结构，uv 会生成现代 Python 项目所需的一切。使用 `uv init` 命令创建一个新项目：

```
uv init
```

运行该命令后，将创建以下文件：

*   `.python-version`：项目中使用的 Python 版本。

*   `README.md`：项目的 README。

*   `main.py`：项目的主入口点。

*   `pyproject.toml`：项目元数据和依赖项（如示例 2.7 所示）。

```
[project]
name = "test-uv"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.11"
dependencies = []
```

示例 2.7：pyproject.toml

### 2.3.2 运行 Python 脚本

uv 通过自动为你管理环境来简化脚本执行。无需手动激活虚拟环境，使用 `uv run` 即可使用正确的依赖项执行脚本：

```
uv run main.py
```

### 2.3.3 添加依赖项

uv 通过将包安装与项目配置更新相结合来简化依赖项管理。无需分别安装包和更新需求文件，uv 会自动维护你的 `pyproject.toml` 和锁文件。

要添加新包，请使用 `uv add` 命令：

```
uv add pandas scikit-learn
```

运行此命令会自动更新你的 `pyproject.toml` 文件，添加新的依赖项：

```
[project]
name = "test-uv"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "pandas>=2.2.3",
    "scikit-learn>=1.6.1",
    "seaborn>=0.13.2",
]
```

示例 2.8：pyproject.toml

`add` 命令还会创建一个 `uv.lock` 文件，其中包含所有已安装包及其依赖项的精确版本。

```
[[package]]
name = "pandas"
version = "2.2.3"
```

示例 2.9：uv.lock

```
dependencies = [
    { name = "numpy" },
    { name = "python-dateutil" },
    { name = "pytz" },
    { name = "tzdata" },
]

[[package]]
name = "numpy"
version = "2.2.6"
...

[[package]]
name = "python-dateutil"
version = "2.9.0.post0"
...
```

示例 2.10：uv.lock（续）

### 2.3.4 卸载包

移除包时，uv 也会自动卸载依赖包，从而释放存储空间并最大限度地减少潜在冲突。

让我们通过首先安装 pandas 和 scikit-learn 来测试这一点：

```
uv add pandas scikit-learn
```

依赖树揭示了共享的依赖项：pandas 和 scikit-learn 都依赖于 NumPy。

```
uv tree
```

```
test-uv v0.1.0
├── pandas v2.2.3
│   ├── numpy v2.2.6
│   └── python-dateutil v2.9.0.post0
├── scikit-learn v1.6.1
│   ├── joblib v1.5.1
│   └── scipy v1.15.3
...
```

现在，让我们移除 pandas：

```
uv remove pandas
```

```
Resolved 20 packages in 47ms
Uninstalled 5 packages in 236ms
 - pandas==2.2.3
 - python-dateutil==2.9.0.post0
 - pytz==2025.2
 - six==1.17.0
 - tzdata==2025.2
```

树输出确认 uv 移除了 pandas 及其独占依赖项（`python-dateutil`、`pytz`、`tzdata`），同时保留了 scikit-learn 仍然需要的 NumPy。

```
test-uv v0.1.0
├── scikit-learn v1.6.1
│   ├── joblib v1.5.1
│   ├── numpy v2.2.6
│   ├── scipy v1.15.3
│   │   └── numpy v2.2.6
│   └── threadpoolctl v3.6.0
...
```

运行 `remove` 命令后，`pyproject.toml` 文件将更新以反映更改：

```
...
dependencies = [
    "scikit-learn>=1.6.1",
]
```

示例 2.11：pyproject.toml

### 2.3.5 复现环境

锁文件通过捕获精确的依赖版本，确保在不同机器和团队成员之间实现一致的开发环境。

当团队成员克隆包含 `pyproject.toml` 和 `uv.lock` 文件的项目时，他们可以通过运行以下命令轻松复现你的精确环境：

```
uv sync
```



```
已解析 25 个包，耗时 16ms
已安装 23 个包，耗时 142ms
```

### 2.3.6 为不同用途分离依赖

依赖组提供了一种结构化的方法来管理项目需求，它根据包的用途对其进行分类。`uv` 提供了一种便捷的方式来为不同用途分离依赖，同时在一个地方跟踪所有依赖。

例如，你可以使用以下命令为生产环境添加依赖：

```
uv add numpy pandas
```

运行此命令会将依赖添加到 `pyproject.toml` 文件的 `dependencies` 部分。

```
dependencies = [
    "pandas>=2.2.3",
    "scikit-learn>=1.6.1",
]
```

示例 2.12：`pyproject.toml`

之后，当你需要为开发和测试添加依赖时，可以使用 `--dev` 标志来指定 `dev` 组的依赖：

```
uv add pytest pre-commit --dev
```

这会将开发依赖添加到你的 `pyproject.toml` 文件中：

```
...
dependencies = [
    "pandas>=2.2.3",
    "scikit-learn>=1.6.1",
]
```

示例 2.13：`pyproject.toml`

```
[dependency-groups]
dev = [
    "pre-commit>=4.2.0",
    "pytest>=8.3.5",
]
```

示例 2.14：`pyproject.toml`（续）

要同时安装开发和生产依赖，你可以运行以下命令：

```
uv sync
```

要排除开发依赖，你可以使用 `--no-dev` 标志：

```
uv sync --no-dev
```

### 2.3.7 更新 Python 版本

假设一个项目需要 Python 3.8，但你需要升级到 Python 3.11。传统的 Python 版本升级需要下载安装程序、配置 `PATH` 变量并重新创建虚拟环境。

使用 `uv`，你只需两个命令即可完成整个过程。

```
uv python install 3.11.2
uv python pin 3.11.2
```

### 2.3.8 管理单文件脚本的依赖

有时，你只想运行一个脚本而不全局安装任何东西，比如在探索数据时使用 `matplotlib` 或 `seaborn` 进行快速的一次性任务。

`uv` 使这变得毫不费力，它允许你内联声明依赖，并自动管理一个与脚本本身绑定的隔离环境。

例如，你可以在隔离环境中运行带有 `seaborn` 的 `main.py` 脚本，而无需全局安装任何东西。

```
import seaborn as sns
import matplotlib.pyplot as plt

##### 示例数据
data = sns.load_dataset("penguins").dropna()
```

示例 2.15：`main.py`

```
##### 仅使用 seaborn 绘图
sns.scatterplot(
    data=data, x="flipper_length_mm", y="body_mass_g"
)
plt.title("按物种划分的鳍长与体重关系")
plt.show()
```

示例 2.16：`main.py`（续）

```
uv run --with seaborn main.py
```

### 2.3.9 执行和安装 CLI 工具

像 `ruff`、`black` 和 `isort` 这样的工具通常在项目间全局使用。在基础环境中安装它们可能会导致版本冲突或不必要的混乱。

[`uvx`](https://docs.astral.sh/uv/guides/tools/) 是 `uv` 附带的一个命令行工具，用于在隔离环境中运行 Python CLI 工具。使用 `uvx`，你可以按需在隔离环境中运行 CLI 工具，而无需先安装它们或担心版本冲突。

要运行 `ruff` 而不安装它：

```
uvx ruff check main.py
```

```
All checks passed!
```

### 2.3.10 无缝替换 Pip、pip-tools 和 Virtualenv

如果你正在使用 `pip` 安装包、使用 `pip-tools` 冻结需求，或使用 `virtualenv` 管理环境，你可以在不改变现有工作流的情况下采用 `uv`。

`uv` 使用熟悉的命令，但运行速度更快、更干净。让我们看看如何使用 `uv` 来创建虚拟环境、安装包和运行 CLI 工具。

创建虚拟环境：

```
uv venv
```

激活虚拟环境：

```
##### Unix/macOS
source .venv/bin/activate

##### Windows
.venv\Scripts\activate
```

安装包：

```
uv pip install pandas scikit-learn
```

停用虚拟环境：

```
deactivate
```

## 2.4 关键要点

依赖管理是 Python 开发的一个关键方面，尤其是在数据科学项目中，可复现性和协作至关重要。以下是本章的关键要点：

1.  最佳实践：

    *   使用虚拟环境来隔离依赖。

    *   使用灵活的版本范围声明项目的依赖。

    *   使用依赖组分离开发和生产依赖。

2.  `uv` 的关键特性：

    *   快速的包安装和依赖解析。

    *   智能的依赖清理，仅移除未使用的包。

    *   使用 `uv sync` 轻松复现环境。

    *   支持在隔离环境中运行脚本和 CLI 工具。

    *   可直接替换 `pip` 和 `virtualenv` 等熟悉工具。

这些实践和 `uv` 的功能确保了干净、可复现且高效的 Python 环境。

# 3 Python 模块和包

## 3.1 什么是 Python 模块和包？

### 3.1.1 Python 模块

Python 模块是包含可重用代码元素（如变量、函数和类）的 `.py` 文件。

例如，我们可以创建两个相互关联的模块：

*   `utils` 模块包含配置和 CSV 保存功能（如示例 3.1 所示）。

*   `process_data` 模块导入并使用 `utils` 中的 `save_to_csv` 函数和 `config` 变量（如示例 3.2 所示）。

```
##### 配置字典
config = {'data_path': 'data', 'model_path': 'model'}

##### CSV 保存函数
def save_to_csv(file_name, result):
    result.to_csv(file_name, index=False)
    print(f"数据已保存到 {file_name}")
```

示例 3.1：`utils.py`

```
from utils import save_to_csv, config
import pandas as pd
from pathlib import Path
```

示例 3.2：`process_data.py`

```
##### 创建示例数据
X = pd.DataFrame({'a': [1, 2, 3], 'b': [4, 5, 6]})

##### 使用导入的配置
data_path = config['data_path']
Path(data_path).mkdir(exist_ok=True)

##### 使用导入的函数
save_to_csv(f'{data_path}/mydata.csv', X)
```

示例 3.3：`process_data.py`（续）

### 3.1.2 Python 包

包本质上是包含一个或多个相关代码模块的文件夹。

在以下目录结构中，`src` 是一个包，包含三个不同的模块：`process_data`、`train_model` 和 `utils`。

```
src
├── process_data.py
├── train_model.py
└── utils.py
```

## 3.2 项目组织最佳实践

### 3.2.1 将大文件分解为更小的模块

考虑示例 3.4，它包含多个不同的职责：

*   数据加载

*   预处理

*   模型训练

*   模型评估

```
def load_data(filepath):
    ...

def preprocess_data(df):
    ...

def train_model(X, y):
    ...
```

示例 3.4：`main.py`

```
def evaluate_model(model, X_test, y_test):
    ...

##### 主执行
df = load_data('data.csv')
df = preprocess_data(df)
X, y = df.drop('target', axis=1), df['target']
model, X_test, y_test = train_model(X, y)
accuracy = evaluate_model(model, X_test, y_test)
```

示例 3.5：`main.py`（续）

编写一个包含多个职责的大文件可能会导致几个问题：

*   文件可能变得很长且难以管理。

*   不清楚代码的哪些部分负责哪些功能。

*   添加新功能或修改现有功能变得有风险，因为更改可能会影响代码的其他部分。

相反，最好将大文件分解为更小的模块，以使你的代码更易于阅读和管理。例如，我们可以将示例 3.4 分解为多个模块：

*   `process.py` 处理数据加载和预处理（如示例 3.6 所示）。

*   `train_model.py` 专注于模型训练和评估（如示例 3.7 所示）。



*   `main.py` 负责协调执行流程（参见示例 3.8）。

```
def load_data(filepath):
    ...

def preprocess_data(df):
    ...
```

示例 3.6：process.py

```
def train_model(X, y):
    ...

def evaluate_model(model, X_test, y_test):
    ...
```

示例 3.7：train_model.py

```
from data_processing import load_data, preprocess_data
from model import train_model, evaluate_model

df = load_data('data.csv')
df = preprocess_data(df)
X = df.drop('target', axis=1)
y = df['target']
model, X_test, y_test = train_model(X, y)
accuracy = evaluate_model(model, X_test, y_test)
```

示例 3.8：main.py

随着项目的发展，你可以扩展示例 3.7 至示例 3.9，而无需影响其他模块：

```
def train_model(X, y):
    ...

def evaluate_model(model, X_test, y_test):
    ...

##### Add a new function
def cross_validate(model, X, y, cv=5):
    ...
```

示例 3.9：train_model.py

### 3.2.2 拥有标准化的项目结构

没有标准化的项目结构，数据科学项目很快会变得混乱且难以维护。例如，以下目录结构将所有文件都放在根目录下，没有进行分类，使得定位数据、模型和其他组件变得困难。

```
project_root/
├── data.csv
├── analysis.ipynb
├── model.py
├── utils.py
├── results.txt
├── requirements.txt
└── README.md
```

标准化的项目结构提供了一种更好的方法。它帮助团队成员快速定位项目组件，提高效率和一致性。新开发者也能更容易地熟悉你的代码。

以下目录结构展示了一个组织良好的数据科学项目结构：

```
project_root/
│
├── config/                 # Configuration files
├── data/                   # Data storage
│   ├── processed/          # Processed data
│   └── raw/                # Original data
├── docs/                   # Project documentation
├── models/                 # Trained models and artifacts
├── notebooks/              # Jupyter notebooks
├── src/                    # Source code
│   ├── __init__.py
│   ├── process_data.py
│   ├── train_model.py
│   └── utils.py
├── tests/                  # Test scripts
│   ├── __init__.py
│   ├── test_process_data.py
│   └── test_train_model.py
├── README.md               # Project overview
└── pyproject.toml          # Dependencies
```

让我们来了解一下这个结构中的文件夹：

*   `config/`：包含项目设置、超参数等的配置文件（YAML、JSON）。

*   `data/`：存储项目中使用的所有数据。

*   `docs/`：存放项目文档，可能包括项目概述、方法论、结果以及任何其他相关信息。

*   `models/`：存储训练好的模型和相关制品（例如，序列化的模型文件、模型检查点）。

*   `notebooks/`：包含用于探索性数据分析、原型设计和可视化的 Jupyter 笔记本。

*   `src/`：包含项目的主要源代码。

*   `tests/`：包含测试脚本，以确保代码的可靠性。

## 3.3 导入最佳实践

### 3.3.1 避免导入所有内容

避免使用通配符导入或导入整个模块，因为这可能导致代码混淆和潜在错误。

考虑一个包含自定义 `SimpleImputer` 类的 `processors.py` 模块。`process_data.py` 模块使用了这个自定义的 `SimpleImputer` 和来自 scikit-learn 的 `KNNImputer`，并使用了通配符导入。

```
class SimpleImputer:
    ...
```

示例 3.10：processors.py

```
from processors import *
from sklearn.impute import *

simple_imputer = SimpleImputer() # imported from sklearn.impute
iterative_imputer = KNNImputer()
```

示例 3.11：process_data.py

使用通配符导入可能会带来问题，原因如下：

*   如果不了解每个模块的内容，就无法立即清楚 `SimpleImputer` 和 `KNNImputer` 来自哪个模块。

*   我们的意图是使用 `processors` 模块中的 `SimpleImputer` 类，但 `process_data` 中的 `SimpleImputer` 类却来自 `sklearn.impute`。这是因为当存在命名冲突时，Python 会使用最后导入的定义。

请改用显式导入，仅从每个模块导入必要的类或函数。这通过清晰地显示使用了哪个版本的 `SimpleImputer`，使代码更易于维护和调试：

```
from processors import SimpleImputer
from sklearn.impute import KNNImputer

simple_imputer = SimpleImputer() # imported from processors
iterative_imputer = KNNImputer()
```

示例 3.12：process_data.py

### 3.3.2 使用绝对导入

Python 支持相对导入和绝对导入来访问模块。绝对导入指定从项目根目录开始的完整模块路径，而相对导入使用点号来导航目录层次结构。

避免使用相对导入，因为它们可能导致混淆、潜在错误以及在重构项目时出现问题。

考虑一个具有以下目录结构的数据科学项目：

```
.
└── project/                 # parent directory of src/
    ├── src/                 # parent directory of train_model.py
    │   ├── process_data.py
    │   └── train_model.py   # you are here
    └── utils/
        └── helpers.py
```

在 `train_model.py` 模块中，你可以使用相对导入：

```
from . import process_data # import from src/
from .. import utils       # import from project/
```

示例 3.13：project/src/train_model.py

虽然这最初可以工作，但如果你将 `train_model.py` 移动到一个新的 `models/` 子目录中：

```
project/
├── src/                    # parent directory of models/
│   ├── process_data.py
│   └── models/             # parent directory of train_model.py
│       └── train_model.py  # you are here
└── utils/
    └── helpers.py
```

`train_model.py` 中的相对导入将会中断，因为 `.` 现在指的是 `src/models/` 而不是 `src/`：

```
from . import process_data # import from src/models/

##### ModuleNotFoundError: No module named 'process_data'
```

示例 3.14：project/src/train_model.py

使用绝对导入，重新定位 `train_model.py` 不会导致错误：

```
from project.src import process_data
from project import utils
```

示例 3.15：project/src/train_model.py

### 3.3.3 使用主代码块

主代码块，由 `if __name__ == "__main__":` 表示，可以防止代码在导入时执行，并将可重用函数与特定于脚本的代码分开。

没有主代码块，当你导入模块时，代码会立即执行，导致意外行为。考虑这个例子：

*   没有主代码块的 `process_data.py`（参见示例 3.16）

*   调用 `process_data.py` 中函数的 `main.py`（参见示例 3.17）

```
def process_data(data: list):
    return [num + 1 for num in data]

print(f"Process data from {__name__}")
process_data([1, 2, 3])
```

示例 3.16：process_data.py

```
from process_data import process_data

print(f"Process data from {__name__}")
process_data([1, 2, 3])
```

示例 3.17：main.py

运行 `main.py` 会由于两个模块中的调用而执行 `process_data` 函数两次。执行顺序是：

*   导入 `process_data.py` 会执行模块代码，打印 `Process data from process_data`

*   在 `main.py` 中调用该函数会打印 `Process data from __main__`

```
python main.py
```

```
Process data from process_data
Process data from __main__
```

图 3.1 说明了执行流程。

![](img/file15.png)

图 3.1：没有主代码块时，模块可能在导入期间被意外执行



相反，应为两个模块都添加一个主代码块，如示例 3.18 和示例 3.19 所示。有了主代码块：

*   导入`process_data.py`只会定义函数，而不会执行主代码块中的代码

*   `main.py`会执行其主代码块，调用一次`process_data([1, 2, 3])`并打印`"Process data from __main__"`

```python
def process_data(data: list):
    return [num + 1 for num in data]

if __name__ == "__main__":
    # This code is only called when process_data is run directly
    print(f"Process data from {__name__}")
    process_data([1, 2, 3])
```

示例 3.18：`process_data.py`

```python
from process_data import process_data

if __name__ == "__main__":
    # This code is only called when main is run directly
    print(f"Process data from {__name__}")
    process_data([1, 2, 3])
```

示例 3.19：`main.py`

现在，运行`main.py`会产生以下输出：

```bash
python main.py
```

```
Process data from __main__
```

图 3.2 展示了使用主代码块时改进后的执行流程。

![](img/file16.png)

图 3.2：使用主代码块控制导入模块时的代码执行

### 3.3.4 按逻辑分组导入

标准化导入顺序可以使你的代码更易于阅读和导航。你可以将导入分为三类：标准库、第三方库和本地库。

以下代码展示了这种组织良好的导入结构：

```python
##### Standard library imports
import datetime
import json
import os
import sys

##### Third-party imports
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

##### Local application imports
from utils import helpers
```

### 3.3.5 避免循环导入

当两个或多个模块相互导入时，就会发生循环导入，这会创建一个依赖循环，可能导致程序无法启动或行为异常。

在下面的示例中，`data_loader.py`和`data_processor.py`相互导入，形成了循环导入。这种循环导入可能导致`ImportError`或其他意外行为，使调试变得困难。

```python
from data_processor import process_data

def load_data():
    # Load data from a CSV file
    data = pd.read_csv("dataset.csv")
    return process_data(data)
```

示例 3.20：`data_loader.py`

```python
from data_loader import load_data

def process_data(data):
    # Process the data
    processed = data.dropna()
    return processed

def main():
    data = load_data()
    # Further analysis...
```

示例 3.21：`data_processor.py`

相反，应重构代码以打破循环导入。`main.py`协调`data_loader.py`和`data_processor.py`，从而消除循环依赖。

```python
from data_loader import load_data
from data_processor import process_data

def main():
    raw_data = load_data()
    processed_data = process_data(raw_data)
    # Further analysis...

if __name__ == "__main__":
    main()
```

示例 3.22：`main.py`

```python
import pandas as pd

def load_data():
    # Load data from a CSV file
    return pd.read_csv("dataset.csv")
```

示例 3.23：`data_loader.py`

```python
def process_data(data):
    # Process the data
    return data.dropna()
```

示例 3.24：`data_processor.py`

## 3.4 关键要点

Python 模块和包是有效组织和构建代码的基本工具。以下是本章的关键要点：

1.  理解模块和包：

    *   模块是包含可重用代码（变量、函数、类）的`.py`文件

    *   包是包含相关模块的目录

2.  项目组织最佳实践：

    *   将大文件分解为更小、更专注的模块

    *   使用标准化的项目结构（`src/`、`tests/`、`data/`等）

    *   将相关功能放在同一个模块中

    *   为模块和包使用清晰、描述性的名称

3.  导入最佳实践：

    *   避免通配符导入（`from module import *`）

    *   使用显式导入以防止命名冲突

    *   按逻辑分组导入（标准库、第三方库、本地库）

    *   使用绝对导入而非相对导入

    *   避免模块间的循环依赖

4.  代码执行控制：

    *   使用`if __name__ == "__main__":`来控制脚本执行

    *   将可重用代码与脚本特定代码分开

    *   防止导入时意外执行代码

    *   使模块既可导入又可执行

遵循这些实践，你可以创建组织良好、易于维护的 Python 项目，使其更易于理解、测试和协作。

# 4 Python 变量

## 4.1 什么是变量？

变量用于在程序中存储数据。在 Python 中定义变量，使用赋值运算符`=`，左侧是变量名，右侧是值。

以下是变量可以存储的不同类型值的示例：

```python
##### Numbers
age = 25

##### Strings
name = "Alice"

##### Lists
fruits = ["apple", "banana", "orange"]

##### Dictionaries
student = {"name": "Bob", "age": 20, "grades": [85, 90, 88]}

##### Sets
unique_numbers = {1, 2, 3, 4, 5}

##### Tuples
coordinates = (10, 20)
```

## 4.2 选择合适的 Python 集合

Python 集合是内置的数据结构，允许你在单个变量中存储多个项目。Python 提供了几种集合类型，每种类型都有独特的特性，使其适用于不同的编码场景。理解每种集合类型之间的差异有助于你根据特定需求选择最合适的集合。

### 4.2.1 列表：有序、可变的序列

当你需要以下情况时使用列表：

*   项目的有序序列

*   修改集合（添加、删除或更改项目）

*   按位置访问元素

*   允许重复元素

跟踪时间序列中的数据点序列是列表的一个很好的用例，因为它是有序的、可以修改的，并且允许重复元素。

```python
##### List of daily temperatures
temperatures = [72.5, 73.1, 71.8, 74.2, 73.5]

##### Add a new temperature
temperatures.append(72.9)

##### Access temperature by position
print(f"Temperature on day 3: {temperatures[2]}°F")

##### Modify a temperature
temperatures[0] = 73.0
```

```
Temperature on day 3: 71.8°F
```

### 4.2.2 元组：有序、不可变的序列

当你需要以下情况时使用元组：

*   不能更改的有序序列

*   确保数据完整性

*   将集合用作字典键

*   允许重复元素

存储坐标是元组的一个很好的用例，因为它是有序的、不能更改的，并且可能用作字典键。

```python
##### Tuple of coordinates
point = (10, 20)

##### Can't modify coordinates
try:
    point[0] = 15  # This will raise an error
except TypeError as e:
    print(f"Error: {e}")

##### Can be used as a dictionary key
points = {
    (10, 20): "Point A",
    (30, 40): "Point B",
}
```

```
Error: 'tuple' object does not support item assignment
```

### 4.2.3 集合：无序、可变的唯一元素集合

当你需要以下情况时使用集合：

*   存储唯一元素

*   快速成员测试

*   执行集合操作（并集、交集、差集）

*   从序列中删除重复项

跟踪网站的唯一访客是集合的一个很好的用例，因为它是无序的、可以修改的，并且不允许重复元素。



##### 唯一访客集合
visitors = {"user1", "user2", "user3"}

##### 添加新访客
visitors.add("user4")

##### 检查用户是否访问过
print(f"用户 user1 是否访问过？：{'user1' in visitors}")

##### 从列表中移除重复项
all_visits = ["user1", "user2", "user1", "user3", "user2"]
unique_visitors = set(all_visits)
print(f"唯一访客：{unique_visitors}")

```
用户 user1 是否访问过？：True
唯一访客：{'user2', 'user3', 'user1'}
```

### 4.2.4 字典：键值对

在以下情况下使用字典：

*   需要将值与唯一的键关联起来

*   需要通过键进行快速查找

*   需要将相关数据存储在一起

*   需要统计项目出现的次数

示例：存储用户信息：

```
##### 用户信息字典
user = {
    "name": "John",
    "age": 30,
    "email": "john@example.com"
}

##### 通过键访问信息
print(f"用户名：{user['name']}")

##### 更新信息
user["age"] = 31

##### 添加新信息
user["location"] = "New York"
```

```
用户名：John
```

存储用户信息是字典的一个良好用例，因为数据是无序的、可修改的，并且允许通过键进行查找。

下表总结了每种集合类型的关键特性：

| 集合类型 | 有序 | 可变 | 允许重复 | 键值对 |
| --- | --- | --- | --- | --- |
| 列表 | 是 | 是 | 是 | 否 |
| 元组 | 是 | 否 | 是 | 否 |
| 集合 | 否 | 是 | 否 | 否 |
| 字典 | 否 | 是 | 否（键） | 是 |

## 4.3 Python 变量最佳实践

### 4.3.1 使用描述性变量名

使用描述性变量名，清晰地表明每个变量的用途或内容。描述性名称使你的代码具有自解释性，并减少了对大量注释的需求。

这个来自 Kaggle 笔记本 [*How I made top 0.3% on a Kaggle competition*](https://www.kaggle.com/code/lavanyashukla01/how-i-made-top-0-3-on-a-kaggle-competition) 的例子展示了问题所在：变量 `ls`、`m` 和 `l` 需要大量的代码分析才能理解其含义。

```
def squares(df, ls):
    m = df.shape[1]
    for l in ls:
        df = df.assign(newcol=pd.Series(df[l]*df[l]).values)
        df.columns.values[m] = l + '_sq'
        m += 1
    return df

squared_features = ['LotFrontage_log',  'GrLivArea_log']

df = squares(df, squared_features)
```

为了提高可读性，请使用描述性变量名：

```
def calculate_squared_features(df, feature_list):
    column_count = df.shape[1]
    for feature_name in feature_list:
        squared_feature = df[feature_name]**2
        df = df.assign(newcol=squared_feature)
        df.columns.values[column_count] = feature_name + '_sq'
        column_count += 1
    return df

features_to_square = ['LotFrontage_log', 'GrLivArea_log']

squared_df = calculate_squared_features(df, features_to_square)
```

第 1 行

`ls` 变为 `feature_list`，表示要平方的特征列表。

第 2 行

`m` 变为 `column_count`，表示 DataFrame 中的列数。

第 3 行

`l` 变为 `feature_name`，表示要平方的特征名称。

第 4 行

`df[feature_name]**2` 被赋值给 `squared_feature`，使代码更具可读性。

第 12 行

返回值被赋值给 `squared_df`，表示包含平方特征的 DataFrame 的名称。

**为什么使用 `df` 作为 DataFrame 的名称？**

虽然我们通常鼓励使用描述性变量名，但使用 `df` 被认为是一种良好的实践，因为它是一个被大多数数据科学家认可的既定约定。

如果你需要处理多个 DataFrame，可以添加描述性的前缀或后缀（例如 `raw_df`、`cleaned_df`、`sales_df`）来区分它们。

### 4.3.2 避免使用保留关键字

Python 有一组保留关键字，它们在语言中具有特殊含义，不能用作变量或函数名。这些关键字包括：

*   控制流关键字：`if`、`else`、`elif`、`for`、`while`、`break`、`continue`、`return`

*   定义关键字：`def`、`class`、`lambda`

*   逻辑关键字：`and`、`or`、`not`、`is`、`in`

*   值关键字：`True`、`False`、`None`

*   其他关键字：`import`、`from`、`as`、`try`、`except`、`finally`、`raise`、`with`、`global`、`nonlocal`、`assert`、`del`、`pass`、`yield`

避免使用 Python 的保留关键字作为变量名，以防止语法错误。

在下面的例子中，`class` 是 Python 中的一个保留关键字。将其用作变量名会导致语法错误。

```
import pandas as pd

##### 保留关键字的错误使用
class = pd.read_csv('data/classes.csv')
```

```
SyntaxError: invalid syntax
```

要解决这些问题，请使用不是保留关键字的描述性名称：

```
import pandas as pd

class_df = pd.read_csv('data/classes.csv')
```

### 4.3.3 常量使用大写字母

常量类似于变量，但用于存储程序运行期间不会改变的值。例如，`PI = 3.14159` 代表一个在程序执行期间永远不会改变的数学常量。

对常量使用大写名称，以将其与普通变量区分开来，并提高代码的可维护性。这种命名约定表明这些值在程序执行期间不应改变。

以下示例说明了为什么像 `0.01`、`1000000` 和 `30` 这样的硬编码值会导致维护问题：

*   这些值没有提供关于其用途的上下文。

*   将利率从 `0.01` 修改为 `0.02` 会迫使你手动定位并替换每个实例。这容易出错且耗时。

```
def calculate_loan_payment(principal, years):
    num_payments = years * 12
```

```
 if principal > 1000000:
        return "Loan amount too high"
    if years > 30:
        return "Term too long"
    return (
        principal
        * (0.01 * (1 + 0.01) ** num_payments)
        / ((1 + 0.01) ** num_payments - 1)
    )
```

为了提高可读性和可维护性，请使用有意义的大写名称代替硬编码值：

```
MONTHLY_INTEREST_RATE = 0.01
GROWTH_FACTOR = 1 + MONTHLY_INTEREST_RATE
MAX_LOAN_AMOUNT = 1000000
MAX_LOAN_TERM = 30

def calculate_loan_payment(principal, years):
    num_payments = years * 12
    if principal > MAX_LOAN_AMOUNT:
        return "Loan amount too high"
    if years > MAX_LOAN_TERM:
        return "Term too long"
    return (
        principal
        * (MONTHLY_INTEREST_RATE * GROWTH_FACTOR**num_payments)
        / (GROWTH_FACTOR**num_payments - 1)
    )
```

**可以修改常量吗？**

虽然常量在程序执行期间不应改变，但可以在程序开始运行**之前**对其进行修改。

例如，你可以在程序开始运行之前更改 `MAX_LOAN_AMOUNT` 的值：

```
MAX_LOAN_AMOUNT = 2_000_000 # 从 1_000_000 更改而来
```

### 4.3.4 集合使用复数名词

对集合使用复数名词，以清楚地表明它们包含多个项目。

这个例子展示了单数命名如何使开发人员感到困惑。变量 `city` 包含多个城市，但其名称暗示单个值，导致有缺陷的逻辑 `city == 'New York'`，该逻辑将列表与字符串进行比较。

```
##### 集合使用单数名词的错误用法
city = ['New York', 'London', 'Tokyo', 'Paris', 'Sydney']

if city == 'New York':
    # 如果 city 是一个列表，这将无法按预期工作
    print("Big Apple!")
```

将单数名称替换为复数形式以消除混淆。名称 `cities` 表示多个值，使逻辑 `'New York' in cities` 不言自明。

```
##### 使用复数名词的改进代码
cities = ['New York', 'London', 'Tokyo', 'Paris', 'Sydney']

if 'New York' in cities:
    print("Big Apple!")
```

```
Big Apple!
```

### 4.3.5 为切片索引命名

为切片索引使用描述性名称，使你的代码更具可读性，并消除对特定索引范围代表什么的困惑。

在这个价格分析示例中，切片索引 `4` 和 `4:` 缺乏上下文，使得难以理解它们代表的数据范围。



```
prices = [5, 3, 5, 4, 5, 3, 3.5, 3]

price_diff = sum(prices[:4]) - sum(prices[4:])
print(price_diff)
```

```
2.5
```

为了提高可读性，可以使用 `slice` 函数创建描述性的切片对象来替代数字索引。此示例创建了 `JANUARY` 和 `FEBRUARY` 变量来表示特定的数据范围。

```
prices = [5, 3, 5, 4, 5, 3, 3.5, 3]

##### 创建切片对象以表示特定范围
JANUARY = slice(0, 4)  # 前 4 个元素
FEBRUARY = slice(4, len(prices))  # 剩余元素

price_diff = sum(prices[JANUARY]) - sum(prices[FEBRUARY])
print(f"Price difference between January and February: {price_diff}")
```

```
Price difference between January and February: 2.5
```

### 4.3.6 使用下划线表示临时变量

对未使用的变量使用下划线，以保持代码整洁并表明你忽略了它们。

在下面的示例中，`filename` 是一个未被使用的临时变量。

```
import os

full_path = '/home/user/data/project/data.csv'

##### 将路径拆分为目录和文件名
directory, filename = os.path.split(full_path)

##### 向目录添加一个新文件
new_file_name = 'new_data.csv'
new_file_path = os.path.join(directory, new_file_name)

print(new_file_path)
```

```
/home/user/data/project/new_data.csv
```

为了表明这个值是被有意忽略的，请使用下划线（`_`）代替 `filename`。

```
import os

full_path = '/home/user/data/project/data.csv'

##### 将路径拆分为目录和文件名
directory, _ = os.path.split(full_path)

##### 向目录添加一个新文件
new_file_name = 'new_data.csv'
new_file_path = os.path.join(directory, new_file_name)

print(new_file_path)
```

```
/home/user/data/project/new_data.csv
```

### 4.3.7 使用下划线表示私有变量

使用下划线前缀将变量标记为私有，并防止外部访问。这种 Python 惯例告诉其他开发者该变量仅供内部使用。

这个银行账户示例展示了问题所在：如果没有隐私信号，其他开发者可以直接修改余额，从而产生安全风险。

```
class Bank:
    def __init__(self, account_number, initial_balance):
        self.account_number = account_number
        self.balance = initial_balance

##### 不好：从类外部直接访问余额
bank_account = Bank("123456789", 200)
print(f"Initial balance: {bank_account.balance}")

##### 不好：从类外部直接修改余额
bank_account.balance += 500
print(f"Balance after deposit: {bank_account.balance}")
```

```
Initial balance: 200
Balance after deposit: 700
```

使用下划线前缀（`_`）将余额标记为私有，并通过方法提供访问，而不是直接访问。

```
class Bank:
    def __init__(self, account_number, initial_balance):
        self.account_number = account_number
        self._balance = initial_balance  # 私有变量

    def get_balance(self):
        return self._balance

bank_account = Bank("123456789", 200)
print(f"Initial balance: {bank_account.get_balance()}")
```

```
Initial balance: 200
```

### 4.3.8 避免变量重用

为不同的数据状态使用不同的变量名，以防止混淆。重用变量会导致以下问题：

1.  **丢失历史记录**：你无法轻松查看数据在每个步骤中的样子

2.  **调试困难**：如果出现问题，很难确定是哪个转换导致了问题

3.  **代码可读性**：变量的含义在代码中不断变化，使其更难理解

4.  **意外修改**：你可能会意外使用变量的错误版本

此示例展示了重用 `df` 如何导致关于变量在每个转换步骤中包含什么数据的混淆。

```
import pandas as pd

##### 存在变量重用问题的代码
df = pd.DataFrame({"a": [1, 2, 3], "b": [4, 5, 6]})
df = df.assign(c=lambda x: x["a"] + x["b"])  # 有一个新列
df = df[df["c"] > 5]  # df 现在包含筛选后的行
df = df.drop("b", axis=1)  # df 现在有不同的列

##### df 现在包含什么？不检查每个步骤很难判断
```

为了清晰地展示每个步骤产生的数据，请为每个转换使用不同的变量。

```
import pandas as pd

##### 使用不同变量的改进代码
original_df = pd.DataFrame({"a": [1, 2, 3], "b": [4, 5, 6]})
df_with_sum = original_df.assign(c=lambda x: x["a"] + x["b"])
filtered_df = df_with_sum[df_with_sum["c"] > 5]
final_df = filtered_df.drop("b", axis=1)
```

## 4.4 关键要点

1.  选择正确的集合类型：

    *   对于有序、可变的序列，使用列表

    *   对于不可变序列，使用元组

    *   对于唯一元素和快速成员测试，使用集合

    *   对于键值对，使用字典

2.  最佳实践：

    *   使用能清晰表明其用途的描述性名称

    *   避免使用保留关键字

    *   对常量使用大写字母

    *   对集合使用复数名词

    *   对临时变量使用下划线

    *   为私有变量添加下划线前缀

    *   为不同状态使用不同的变量

# 5 Python 函数

## 5.1 什么是 Python 函数？

函数是执行特定任务的可重用代码块。它们帮助你组织代码，使其更具可读性，并促进代码重用。

要在 Python 中定义函数，请使用 `def` 关键字，后跟函数名和括号。函数体在下方缩进。

这是一个在数据科学中常用的函数示例：

```
def standardize_features(X):
    """Standardize the features in the input data."""
    X_standardized = (X - X.mean()) / X.std()
    return X_standardized
```

## 5.2 为什么 Python 函数至关重要？

### 5.2.1

函数通过将重复性任务转化为单个、可重用的调用来简化开发。可重用的函数减少了编码时间，减少了复制粘贴错误，并集中了逻辑以便于更新。

在下面的示例中，相同的预处理逻辑在训练集和测试集上重复，迫使你在修改预处理步骤时在多个地方更新相同的逻辑。

```
import numpy as np

X_train = np.array([5, 10, 15, 20, 25])
X_test = np.array([8, 12, 18, 22, 28])

X_train_standardized = (X_train - X_train.mean()) / X_train.std()
X_test_standardized = (X_test - X_train.mean()) / X_train.std()
```

为了避免这个问题，将数据预处理逻辑封装在一个函数中，并在你的数据科学项目中重用它：

```
def standardize_features(X):
    return (X - X.mean()) / X.std()

X_train = np.array([5, 10, 15, 20, 25])
X_test = np.array([8, 12, 18, 22, 28])

X_train_standardized = standardize_features(X_train)
X_test_standardized = standardize_features(X_test)
```

### 5.2.2 提高代码可读性

函数通过用描述性函数名替换复杂的内联操作来提高代码可读性。

以下示例演示了可读性问题：复杂的数据处理步骤被冗长的注释所掩盖，使核心逻辑更难理解。

```
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestRegressor

##### 从 CSV 文件加载数据
data = pd.read_csv("data/dataset.csv")

##### 通过填充 0 来处理缺失值
data = data.fillna(0)

##### 对分类变量 'category' 进行编码
data["category"] = data["category"].map(
    {"A": 0, "B": 1, "C": 2}
)

##### 使用 StandardScaler 对数据进行标准化
scaler = StandardScaler()
data["feature1"] = scaler.fit_transform(
    data["feature1"].values.reshape(-1, 1)
)
```

通过将数据处理分解为命名函数，每个步骤都变得自文档化，具有明确的目的，消除了冗长的注释，并使工作流程一目了然。



```
def load_data():
    ...
    return data

def handle_missing_values(data):
    ...
    return data

def encode_categorical_variables(data):
    ...
    return data

def scale_numeric_features(data, features_to_scale):
    ...
    return data

def process_data(data, categorical_columns, numeric_columns):
    data = handle_missing_values(data)
    data = encode_categorical_variables(data)
    data = scale_numeric_features(data, numeric_columns)
    return data
```

### 5.2.3 隐藏实现细节

函数隐藏了实现细节，让你的代码专注于高层逻辑，而非技术细节。

以下代码暴露了数据库实现细节，迫使读者去查看连接字符串和 `INSERT` 语句才能理解函数的目的。

```
import sqlite3

##### Save a new user
username = "john_doe"
email = "john@example.com"

with sqlite3.connect("data/users.db") as conn:
    try:
        cursor = conn.cursor()

        cursor.execute(
            "INSERT INTO users (username, email) VALUES (?, ?)",
            (username, email),
        )
        conn.commit()
        print("User saved successfully")
    except sqlite3.Error:
        print("Failed to save user")
```

使用像 `save_user` 这样的函数来封装数据库操作，让用户无需了解数据库连接的工作原理即可保存数据。

```
import sqlite3

def save_user(username, email):
    with sqlite3.connect("data/users.db") as conn:
        try:
            cursor = conn.cursor()
            cursor.execute(
                "INSERT INTO users (username, email) VALUES (?, ?)",
                (username, email),
            )
            conn.commit()
            print("User saved successfully")
        except sqlite3.Error:
            print("Failed to save user")

##### Users can call this function without understanding database details
save_user("john_doe", "john@example.com")
```

```
User saved successfully
```

## 5.3 Python 函数的最佳实践

### 5.3.1 使用描述性的、基于动词的名称

应用 `snake_case`、描述性的、基于动词的函数名，使其反映函数的目的，以增强代码清晰度并标准化你的代码库。`snake_case` 是一种命名约定，其中空格被下划线替换，所有字母均为小写。

在以下代码中，函数名不一致，且未清晰地表明其操作。

```
def data_clean(df):
    return df.dropna()

def transform(s):
    return np.log(s)

def above_mean(df, column):
    return df[df[column] > df[column].mean()]
```

为了改进这些不清晰的函数名，请使用 `snake_case` 格式的、描述性的、基于动词的函数名，使其反映函数的目的。这种方法使代码更具自解释性，也更易于维护。

```
def remove_missing_values(df):
    return df.dropna()

def apply_log_transformation(s):
    return np.log(s)

def filter_values_above_mean(df, column):
    return df[df[column] > df[column].mean()]
```

### 5.3.2 保持函数专注

使用小型、单一用途的函数，使调试更容易，减少代码重复，增强可重用性，同时简化对代码库的修改。

考虑这个执行多个操作的大型、多用途函数示例，它使得隔离错误和修改单个步骤变得困难。

```
from sklearn.preprocessing import StandardScaler

def process_sales_data(df):
    # Remove missing values
    df = df.dropna()

    # Log transform sales
    df["log_sales"] = np.log1p(df["Sales"])

    # Encode categorical variables
    df = pd.get_dummies(df, columns=["Category", "Region"])

    # Normalize numeric features
    scaler = StandardScaler()
    num_columns = ["Sales", "Quantity"]
    df[num_columns] = scaler.fit_transform(df[num_columns])

    return df
```

为了解决这些问题，将函数分解为更小的、专注的函数：

```
def remove_missing_values(df):
    return df.dropna()

def log_transform_sales(df):
    return df.assign(
        log_sales=lambda x: np.log1p(x["Sales"])
    )

def encode_categorical_variables(df, cat_columns):
    return pd.get_dummies(df, columns=cat_columns)

def normalize_numeric_features(df, num_columns):
    scaler = StandardScaler()
    df = df.copy()
    df[num_columns] = scaler.fit_transform(df[num_columns])
    return df
```

然后使用 `process_sales_data` 中的 `pipe` 方法将这些函数链接起来。每个函数处理一个操作，而主函数协调整个工作流程。

```
def process_sales_data(df):
    return (
        df.pipe(remove_missing_values)
        .pipe(log_transform_sales)
        .pipe(
            encode_categorical_variables,
            cat_columns=["Category", "Region"],
        )
        .pipe(
            normalize_numeric_features,
            num_columns=["Sales", "Quantity"],
        )
    )
```

### 5.3.3 使用类型提示

使用类型提示增强你的 Python 函数，以防止运行时错误，并启用更好的 IDE 支持，如自动补全和错误检测。

在以下示例中，`calculate_average_rating` 函数缺少类型提示，使得参数期望的类型或函数返回的内容不明确：

```
def calculate_average_rating(ratings, product_id):
    product_ratings = [
        r for r in ratings if r["product_id"] == product_id
    ]
    if not product_ratings:
        return None
    total_score = sum(r["score"] for r in product_ratings)
    return total_score / len(product_ratings)
```

通过添加类型提示来改进函数，指定：

*   `ratings` 为一个包含整数值的字典列表

*   `product_id` 为一个整数

*   返回类型为 `float` 或 `None`

```
def calculate_average_rating(
    ratings: list[dict[str, int]], product_id: int
) -> float | None:

   ...
```

### 5.3.4 编写清晰且有用的文档字符串

文档字符串是向你的 Python 代码添加有用文档的简单方法。文档字符串对于记录复杂行为、参数、返回值以及仅从函数签名无法立即看出的示例非常有价值。

考虑这个没有文档字符串的函数。该函数具有描述性名称和类型提示，但关键细节从函数签名中仍不清楚：

*   `text` 参数的预期格式（管道分隔的键值对）

*   返回字典的结构（偶数索引为键，奇数索引为值）

```
def parse_pipe_delimited_text(text: str) -> dict:
    parts = text.split("|")
    if len(parts) % 2 != 0:
        raise ValueError(
            "Input string must have an even number of parts"
        )
    return {parts[i]: parts[i + 1] for i in range(0, len(parts), 2)}
```

添加文档字符串来解释函数的工作原理。文档字符串清晰地描述了函数的目的、参数类型、返回值、潜在异常和用法示例。

```
def parse_pipe_delimited_text(text: str) -> dict:
    """
    Parse a pipe-delimited string into a dictionary.

    Parameters
    ----------
    text: str
        A pipe-delimited string to parse

    Returns
    -------
    dict
        Dictionary with even indices as keys, odd indices as values

    Raises
    ------
    ValueError: If the input string has an odd number of parts

    Examples
    --------
    >>> parse_pipe_delimited_text("name|John|age|30")
    {'name': 'John', 'age': '30'}
    """
    parts = text.split("|")
    if len(parts) % 2 != 0:
        raise ValueError(
            "Input string must have an even number of parts"
        )
    return {parts[i]: parts[i + 1] for i in range(0, len(parts), 2)}
```

**不要过度使用文档字符串**

对于名称清晰且带有类型提示的简单函数，冗长的文档字符串可能是不必要的，甚至会分散注意力。例如，下面的 `square` 函数是一个名称清晰且带有类型提示的简单函数。因此，文档字符串是不必要的。

```
def square(x: float) -> float:
    return x * x
```



文档不能替代编写清晰的代码。首先应专注于编写清晰、自解释的代码，仅在文档字符串能提供额外价值时才添加它们。

### 5.3.5 使用函数参数而非全局变量

使用函数参数传递必要数据，而不是依赖全局变量。全局变量会使你的代码更难阅读，并可能产生意外结果。

考虑以下示例，它依赖于来自 Kaggle 笔记本 [*How I made top 0.3% on a Kaggle competition*](https://www.kaggle.com/code/lavanyashukla01/how-i-made-top-0-3-on-a-kaggle-competition) 的全局变量：

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import KFold, cross_val_score
import numpy as np

X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
train_labels = np.array([2, 4, 5, 4, 5])

kf = KFold(n_splits=5, random_state=42, shuffle=True)

model = LinearRegression()

def cv_rmse(model, X):
    return np.sqrt(
        -cross_val_score(
            model, X, train_labels,
            scoring="neg_mean_squared_error", cv=kf
        )
    )

##### Calculate RMSE scores
scores = cv_rmse(model=model, X=X)
print(f"Mean RMSE: {scores.mean():.3f}")
```

```
Mean RMSE: 1.093
```

像这样使用全局变量可能导致几个问题：

1.  **不可预测的行为**：函数的输出依赖于可以在代码中任何地方修改的外部状态，使得难以预测函数的行为。

    ```python
    # Change the global variable
    kf = KFold(n_splits=2, random_state=42, shuffle=True)

    # The function's output will change
    scores = cv_rmse(model=model, X=X)
    print(f"Mean RMSE: {scores.mean():.3f}")
    ```

    ```
    Mean RMSE: 1.393
    ```

2.  **测试困难**：测试必须首先设置全局状态，并且可能相互干扰。

3.  **可重用性**：该函数难以在不同上下文中重用，因为它与全局变量紧密耦合。

4.  **可维护性问题**：更改全局变量需要仔细检查所有依赖代码，以避免破坏功能。

5.  **可读性差**：使用全局状态的函数无法通过其接口清晰地传达其依赖关系。

    ```python
    def cv_rmse(model, X):
        rmse = np.sqrt(
            -cross_val_score(
                model, X,
                train_labels, # What is this?
                scoring="neg_mean_squared_error",
                cv=kf, # What is this?
            )
        )
    return rmse
    ```

6.  **调试挑战**：当出现错误时，追踪代码的哪一部分修改了全局状态会变得耗时。

为避免这些问题，请改为将全局变量作为参数传递：

```python
def cv_rmse(model, X, train_labels, kf):
    rmse = np.sqrt(
        -cross_val_score(
            model, X, train_labels,
            scoring="neg_mean_squared_error", cv=kf
        )
    )
    return rmse
```

### 5.3.6 避免修改输入参数

直接修改输入参数可能会破坏原始数据，并导致代码其他部分出现意外行为。

考虑以下示例，我们通过用归一化值覆盖指定列来就地修改 DataFrame：

```python
def normalize_data(df: pd.DataFrame, columns: list) -> pd.DataFrame:
    df[columns] = (
        df[columns] - df[columns].mean()
    ) / df[columns].std()
    return df
```

调用 `normalize_data` 会覆盖原始 DataFrame 值，使得原始数据在后续分析步骤中不可用。

```python
data = pd.DataFrame(
    {
        "temperature": [25.5, 27.8, 23.2],
        "humidity": [60.0, 55.5, 62.3],
        "pressure": [1013.2, 1015.7, 1012.8],
    }
)

normalized_data = normalize_data(data, columns=["humidity"])
print(f"Original data:\n{data.head()}")
```

```
Original data:
   temperature  humidity  pressure
0         25.5  0.212019    1013.2
1         27.8 -1.089008    1015.7
2         23.2  0.876989    1012.8
```

相反，使用 `df.copy()` 创建输入数据的副本，并返回新的 DataFrame 以避免修改原始数据：

```python
def normalize_data(df: pd.DataFrame, columns: list) -> pd.DataFrame:
    df = df.copy()
    df[columns] = (
        df[columns] - df[columns].mean()
    ) / df[columns].std()
    return df
```

```python
data = pd.DataFrame(
    {
        "temperature": [25.5, 27.8, 23.2],
        "humidity": [60.0, 55.5, 62.3],
        "pressure": [1013.2, 1015.7, 1012.8],
    }
)
normalized_data = normalize_data(data, columns=["humidity"])
print(f"Original data:\n{data}")
```

```
Original data:
   temperature  humidity  pressure
0         25.5      60.0    1013.2
1         27.8      55.5    1015.7
2         23.2      62.3    1012.8
```

### 5.3.7 避免使用标志作为参数

创建独立的、特定用途的函数，而不是使用布尔标志作为参数。布尔标志会增加复杂性，并且在不检查实现的情况下难以理解函数的功能。

考虑以下使用布尔标志的数据预处理函数示例：

```python
def preprocess_data(
    df: pd.DataFrame,
    fill_missing: bool = False,
    normalize: bool = False,
) -> pd.DataFrame:

    if fill_missing:
        df = df.fillna(df.mean())

    if normalize:
        df = (df - df.mean()) / df.std()

    return df
```

要仅填充缺失值，可以将 `fill_missing` 设置为 `True`，将 `normalize` 设置为 `False`。

```python
df = pd.read_csv("data/sample.csv")
cleaned_df = preprocess_data(df, fill_missing=True, normalize=False)
```

这个函数起初可能看起来很方便，但随着你添加更多功能，这样的函数很快就会变得更难维护。例如，引入一个新的预处理步骤，如删除异常值，就需要添加另一个布尔标志。

```python
def preprocess_data(
    df: pd.DataFrame,
    fill_missing: bool = False,
    normalize: bool = False,
    remove_outliers: bool = False  # New flag
) -> pd.DataFrame:
    if fill_missing:
        df = df.fillna(df.mean())
    if normalize:
        df = (df - df.mean()) / df.std()
    if remove_outliers:  # New condition
        df = df[df.apply(lambda x: abs(x - x.mean()) <= 3 * x.std())]
    return df
```

相反，为每个预处理任务创建单独的函数，并根据需要组合它们。首先将 `preprocess_data` 函数拆分为更小的函数。

```python
import pandas as pd
import numpy as np

def fill_missing_values(df: pd.DataFrame) -> pd.DataFrame:
    return df.fillna(df.mean())

def normalize_data(df: pd.DataFrame) -> pd.DataFrame:
    return (df - df.mean()) / df.std()

def preprocess_data(df: pd.DataFrame, steps: list) -> pd.DataFrame:
    for step in steps:
        df = step(df)
    return df
```

现在，你可以通过将函数作为列表传递给 `preprocess_data` 来创建一个管道。

```python
df = pd.read_csv("data/sample.csv")
cleaning_steps = [normalize_data, fill_missing_values]
cleaned_df = preprocess_data(df, cleaning_steps)
```

### 5.3.8 将公共逻辑提取到工具函数中

创建可重用的工具函数，以消除代码重复，并在需要修改共享逻辑时确保行为一致。

以下函数重复了相同的文本清理步骤：转换为小写、删除特殊字符和修剪空白：

```python
def clean_text_data(df: pd.DataFrame) -> pd.DataFrame:
    df["text"] = df["text"].str.lower()
    df["text"] = df["text"].str.replace(
        "[^a-zA-Z\s]", "", regex=True
    )
    df["text"] = df["text"].str.strip()
    return df

def preprocess_user_input(text: str) -> str:
    text = text.lower()
    text = "".join(
        char for char in text if char.isalnum() or char.isspace()
    )
    text = text.strip()
    return text
```



尽管 `clean_text_data` 处理 DataFrame 而 `preprocess_user_input` 处理字符串，但这两个函数重复了相同的清理逻辑。修改清理方法需要同时更新两个函数，如果遗漏其中一个，可能会导致不一致。

```
df = pd.read_csv("data/comments.csv")
cleaned_df = clean_text_data(df)
user_input = "Hello, World! 123"
cleaned_input = preprocess_user_input(user_input)
```

为了消除代码重复，可以创建一个可复用的 `clean_text` 工具函数，供 `clean_text_data` 和 `preprocess_user_input` 共同使用。

```
def clean_text(text: str) -> str:
    text = text.lower()
    text = "".join(
        char for char in text if char.isalnum() or char.isspace()
    )
    return text.strip()

def clean_text_data(df: pd.DataFrame) -> pd.DataFrame:
    df["text"] = df["text"].apply(clean_text)
    return df

def preprocess_user_input(text: str) -> str:
    return clean_text(text)
```

## 5.4 高级函数工具包

### 5.4.1 Lambda 函数

Python 中的 Lambda 函数是使用 `lambda` 关键字定义的小型匿名函数，允许创建单行函数对象。

当你需要一个简单的函数用于短期任务时，可以使用 `lambda` 函数，特别是在 `map()`、`filter()` 等高阶函数中，或作为其他函数的参数。

以下是一些使用 `lambda` 函数的示例：

1.  使用 `lambda` 与 `map()` 对列表中的数字求平方：

    ```
    numbers = [1, 2, 3, 4, 5]
    squared = list(map(lambda x: x**2, numbers))
    print(squared)
    ```

    ```
    [1, 4, 9, 16, 25]
    ```

2.  使用 `lambda` 与 `filter()` 从列表中获取偶数：

    ```
    numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    even_numbers = list(filter(lambda x: x % 2 == 0, numbers))
    print(even_numbers)
    ```

    ```
    [2, 4, 6, 8, 10]
    ```

3.  使用 `lambda` 根据元组的第二个元素对元组列表进行排序：

    ```
    data = [('Alice', 25), ('Bob', 30), ('Charlie', 22)]
    sorted_data = sorted(data, key=lambda x: x[1])
    print(sorted_data)
    ```

    ```
    [('Charlie', 22), ('Alice', 25), ('Bob', 30)]
    ```

### 5.4.2 偏函数

偏函数是来自 `functools.partial` 的一种技术，它允许你通过固定现有函数的某些参数来创建一个新函数。当你想减少函数调用所需的参数数量时，可以使用偏函数。

例如，如果你经常使用相同的 `cv_rmse` 函数和交叉验证策略，你可以创建一个名为 `cv_rmse_with_data` 的偏函数，固定数据集和交叉验证策略。

```
from functools import partial

##### 创建示例数据
X = np.array([1, 2, 3, 4, 5]).reshape(-1, 1)
train_labels = np.array([2, 4, 5, 4, 5])
kf = KFold(n_splits=5, random_state=42, shuffle=True)

##### 创建一个固定了 X、train_labels 和 kf 的偏函数
cv_rmse_with_data = partial(
    cv_rmse, X=X, train_labels=train_labels, kf=kf
)
```

现在你可以轻松地在不同模型上应用一致的交叉验证，而无需重复相同的参数。

```
##### 使用线性回归调用偏函数
linear_scores = cv_rmse_with_data(model=LinearRegression())

##### 使用岭回归调用偏函数
ridge_scores = cv_rmse_with_data(model=Ridge(alpha=0.5))
```

### 5.4.3 `*args` 和 `**kwargs`

`*args` 和 `**kwargs` 是 Python 中用于向函数传递可变数量参数的特殊语法。

使用 `*args` 向函数传递可变数量的非关键字参数。在下面的示例中，`*transformers` 允许 `transform_pipeline` 接受多个转换函数。

```
import numpy as np
from typing import Callable

def transform_pipeline(
    data: np.ndarray, *transformers: Callable
) -> np.ndarray:
    for transformer in transformers:
        data = transformer(data)
    return data
```

这种灵活的设计允许你添加 `log_transform`、`standardize` 或任意数量的转换函数，而无需更改 `transform_pipeline`。

```
def log_transform(data: np.ndarray) -> np.ndarray:
    return np.log1p(data)

def standardize(data: np.ndarray) -> np.ndarray:
    return (data - data.mean()) / data.std()

raw_data = np.random.rand(100, 5) * 100

transformed_data = transform_pipeline(
    raw_data, log_transform, standardize
)
```

使用 `**kwargs` 向函数传递可变数量的关键字参数。在下面的示例中，`**transformers` 允许 `transform_pipeline` 接受任意数量的命名转换函数。

```
import numpy as np
from typing import Callable

def transform_pipeline(
    data: np.ndarray, **transformers: dict[str, Callable]
) -> np.ndarray:
    for transformer_name, transformer_func in transformers.items():
        if not callable(transformer_func):
            raise ValueError(
                f"{transformer_name} is not callable"
            )

        data = transformer_func(data)
    return data

def log_transform(data: np.ndarray) -> np.ndarray:
    return np.log1p(data)

def standardize(data: np.ndarray) -> np.ndarray:
    return (data - data.mean()) / data.std()
```

这种设计允许你按名称传递转换函数，而无需更改函数签名。

```
raw_data = np.random.rand(100, 5) * 100

transformed_data = transform_pipeline(
    raw_data,
    log_transform=log_transform,
    standardize=standardize,
)
```

**谨慎使用 `*args` 和 `**kwargs`**

虽然 `*args` 和 `**kwargs` 提供了灵活性，但它们也可能使你的代码更难理解和维护：

*   **类型安全**：类型提示变得不那么具体，使得捕获与类型相关的错误更加困难

*   **文档**：记录所有可能的参数及其类型变得更加困难

*   **IDE 支持**：代码补全和文档功能可能无法正常工作

*   **调试**：当参数通过多层传递时，错误可能更难追踪

仅在以下情况下谨慎使用它们：

*   你需要创建传递参数的包装函数

*   你正在构建需要处理可变数量参数的灵活 API

*   你正在实现装饰器或其他元编程功能

对于大多数情况，显式声明的参数更清晰、更安全。

### 5.4.4 数据科学中的 Python 装饰器

装饰器是 Python 中的一种设计模式，它允许你在不修改现有对象结构的情况下为其添加新功能。

当你想在不更改源代码的情况下扩展或修改函数或方法的行为时，可以使用装饰器。例如，你可以创建一个装饰器为函数添加计时功能：

```
import time
from typing import Callable, List, Union
import numpy as np

def timer_decorator(func: Callable) -> Callable:
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(
            f"Function {func.__name__} took "
            f"{end_time - start_time:.2f} seconds to execute."
        )
        return result

    return wrapper
```

要将装饰器应用于函数，只需将装饰器放在函数定义上方。

```
@timer_decorator
def train_model(X: np.ndarray, y: np.ndarray | list[float]) -> None:
    """模拟一个耗时的模型训练过程"""
    time.sleep(2)

if __name__ == "__main__":
    X = np.random.rand(1000, 10)
    y = np.random.rand(1000)
    train_model(X, y)
```

```
Function train_model took 2.01 seconds to execute.
```

在这个例子中，`timer_decorator` 包装了原始函数，添加了计时功能，并打印执行时间。当调用 `train_model` 时，它自动包含了计时功能，而无需修改原始函数的代码。




请注意，当执行此代码时，它会将 `train_model` 函数的名称替换为“wrapper”。它还会将 `train_model` 的文档字符串和注解替换为 `wrapper` 的空属性。

```python
print(f"name: {train_model.__name__}")
print(f"doc: {train_model.__doc__}")
print(f"annotations: {train_model.__annotations__}")
```

```
name: wrapper
doc: None
annotations: {}
```

要在创建装饰器时保留原始函数的基本元数据，请使用 `functools.wraps`：

```python
from functools import wraps

def timer_decorator(func: Callable) -> Callable:
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        print(
            f"Function {func.__name__} took "
            f"{end_time - start_time:.2f} seconds to execute."
        )
        return result

    return wrapper
```

让我们将装饰器应用于一个函数并测试计时功能。

```python
@timer_decorator
def train_model(X: np.ndarray, y: np.ndarray | list[float]) -> None:
    """Simulating a time-consuming model training process"""
    time.sleep(2)

if __name__ == "__main__":
    X = np.random.rand(1000, 10)
    y = np.random.rand(1000)
    train_model(X, y)

    print(f"name: {train_model.__name__}")
    print(f"doc: {train_model.__doc__}")
    print(f"annotations: {train_model.__annotations__}")
```

```
Function train_model took 2.01 seconds to execute.
name: train_model
doc: Simulating a time-consuming model training process
annotations: {'X': <class 'numpy.ndarray'>,
              'y': numpy.ndarray | list[float],
              'return': None}
```

我们可以看到，包装器函数现在承担了被包装函数的身份，例如 `name`、`doc` 和 `annotations`。

## 5.5 关键要点

1.  函数设计：

    *   使用描述性的、基于动词的蛇形命名法名称
    *   保持函数专注于单一任务
    *   使用类型提示以提高代码清晰度并尽早捕获错误
    *   为复杂函数编写清晰的文档字符串
    *   避免直接修改输入参数
    *   使用函数参数而不是全局变量
    *   避免使用布尔标志作为参数

2.  代码组织：

    *   创建可重用的实用函数以避免代码重复
    *   组合函数以构建复杂的管道

3.  高级特性：

    *   使用装饰器在不修改源代码的情况下添加功能
    *   对于简单的单行操作使用 lambda 函数
    *   使用偏函数来创建通用函数的专用版本
    *   谨慎使用 `*args` 和 `**kwargs`，仅在必要时使用

# 6 Python 类

## 6.1 什么是 Python 类？

类是 Python 中创建对象的蓝图。它们封装了定义对象可以存储什么和做什么的数据（属性）和行为（方法）。与函数（对传递给函数的数据执行特定任务）不同，类既包含数据，也包含对该数据执行操作的函数。

例如，一个 `IceCream` 类可能具有像 `flavor` 这样的属性，以及像 `eat()` 这样的方法。从这个类创建的每个冰淇淋对象都将拥有这些属性的自己的值，但共享相同的方法：

```python
class IceCream:
    def __init__(self, flavor: str):
        self.flavor = flavor

    def eat(self):
        print(
            f"Eating the {self.flavor} ice cream"
        )

chocolate = IceCream("chocolate")
vanilla = IceCream("vanilla")

chocolate.eat()
vanilla.eat()
```

```
Eating the chocolate ice cream
Eating the vanilla ice cream
```

## 6.2 Python 类的最佳实践

### 6.2.1 使用描述性的类名

使用具体的类名来清晰地传达代码的目的和功能。遵循以下命名约定：

*   使用帕斯卡命名法（每个单词的首字母大写）
*   使用名词或名词短语
*   描述性但简洁
*   考虑添加描述类型的后缀（例如，`Manager`、`Trainer`、`Processor`）

例如：

*   好的：`DataProcessor`、`FeatureExtractor`、`ModelTrainer`
*   不好的：`process_data`、`extract_features`、`train_model`

### 6.2.2 隐藏实现细节

将辅助方法和内部状态等实现细节作为公共属性暴露出来会造成维护问题。用户可以直接修改这些属性或调用内部方法，从而破坏类的预期行为。

例如，下面的 `Standardizer` 类暴露了像 `mean`、`std` 这样的属性以及像 `calculate_mean()` 这样的辅助方法，而用户不应该直接访问这些属性和方法。

```python
import numpy as np

class Standardizer:
    def __init__(self, data: np.ndarray) -> None:
        self.data = data
        self.mean = 0
        self.std = 1
        self.is_fitted = False

    def calculate_mean(self) -> None:
        self.mean = np.mean(self.data)

    def calculate_std(self) -> None:
        self.std = np.std(self.data)

    def transform(self) -> np.ndarray:
        return (self.data - self.mean) / self.std
```

公共属性和辅助方法会导致几个问题，包括：

*   用户必须知道在调用 `transform()` 之前调用 `calculate_mean()` 和 `calculate_std()`
*   像 `mean` 和 `std` 这样的内部属性可以直接被修改
*   输入 `data` 可能会被意外更改

```python
s = Standardizer(np.array([1, 2, 3]))

##### Users shouldn't need to call these methods
s.calculate_mean()
s.mean = 10
s.calculate_std()

##### Calling transform() will use the wrong mean and std
result = s.transform()
print(f"Unexpected result: {result}")
```

```
Unexpected result: [-11.02270384  -9.79795897  -8.5732141 ]
```

相反，通过在内部属性和方法前添加单下划线（`_data`、`_calculate_mean`）来隐藏实现细节。

```python
class Standardizer:
    def __init__(self, data: np.ndarray) -> None:
        self._data = data

    def _calculate_mean(self) -> None:
        return np.mean(self._data)

    def _calculate_std(self) -> None:
        return np.std(self._data)

    def transform(self) -> np.ndarray:
        mean_ = self._calculate_mean()
        std = self._calculate_std()
        return (self._data - mean_) / std
```

私有属性模式仅暴露必要的 `transform()` 方法，同时保护内部逻辑，从而创建更清晰的 API。

```python
s = Standardizer(np.array([1, 2, 3]))
result = s.transform()  # Only expose what users need
print(f"Expected result: {result}")
```

```
Expected result: [-1.22474487  0\.          1.22474487]
```

### 6.2.3 使用抽象基类实现一致的接口

将继承与抽象基类结合使用，以实现一致、可扩展的接口。继承使子类能够从父类继承属性和方法，而抽象基类（ABC）定义了子类必须实现的必需蓝图。

在下面的示例中，`MissingValueHandler` 和 `DuplicateHandler` 类对类似的数据清理操作使用了不一致的方法名（`fill_nulls` 和 `process_dupes`）。

```python
import pandas as pd

class MissingValueHandler:
    def fill_nulls(self, data: pd.DataFrame) -> pd.DataFrame:
        return data.fillna(data.mean())

class DuplicateHandler:
    def process_dupes(self, data: pd.DataFrame) -> pd.DataFrame:
        return data.drop_duplicates()
```

这种不一致性迫使 `clean_dataset` 函数通过类型检查和 if-else 语句来分别处理每个类。

```python
def clean_dataset(
    data: pd.DataFrame, cleaners: list
) -> pd.DataFrame:
    for cleaner in cleaners:
        if isinstance(cleaner, MissingValueHandler):
            data = cleaner.fill_nulls(data)
        elif isinstance(cleaner, DuplicateHandler):
            data = cleaner.process_dupes(data)
    return data
```

如果添加了一个新的数据清理类，则需要修改 `clean_dataset` 函数以处理它。




```
class OutlierHandler:
    def process_outliers(
        self, data: pd.DataFrame
    ) -> pd.DataFrame:
        mean = data.mean()
        std = data.std()
        z_scores = (data - mean) / std
        return data[z_scores.abs() <= 3]

def clean_dataset(
    data: pd.DataFrame, cleaners: list
) -> pd.DataFrame:
    for cleaner in cleaners:
        if isinstance(cleaner, MissingValueHandler):
            data = cleaner.fill_nulls(data)
        elif isinstance(cleaner, DuplicateHandler):
            data = cleaner.process_dupes(data)
        # 在此处添加新的清洗器类型
        elif isinstance(cleaner, OutlierHandler):
            data = cleaner.process_outliers(data)
    return data
```

为了解决上述接口不一致的问题，可以创建一个 `DataTransformer` 抽象基类，定义 `transform` 方法。像 `MissingValueHandler` 这样的具体类继承自 `DataTransformer` 并实现所需的方法。

```
from abc import ABC, abstractmethod
import pandas as pd
from typing import List

class DataTransformer(ABC):
    @abstractmethod
    def transform(self, data: pd.DataFrame) -> pd.DataFrame:
        """转换输入数据"""
        pass

class MissingValueHandler(DataTransformer):
    def transform(self, data: pd.DataFrame) -> pd.DataFrame:
        return data.fillna(data.mean())

class DuplicateRemover(DataTransformer):
    def transform(self, data: pd.DataFrame) -> pd.DataFrame:
        return data.drop_duplicates()
```

`clean_dataset` 函数通过按顺序应用一系列转换器来处理数据。这种设计消除了类型检查，因为每个转换器都遵循 `DataTransformer` 接口契约。

```
def clean_dataset(
    data: pd.DataFrame, transformers: List[DataTransformer]
) -> pd.DataFrame:
    for transformer in transformers:
        data = transformer.transform(data)
    return data

if __name__ == "__main__":
    df = pd.DataFrame({"values": [1, 2, None, 2]})
    transformers = [MissingValueHandler(), DuplicateRemover()]
    clean_df = clean_dataset(df, transformers)
```

### 6.2.4 优先选择组合而非继承

虽然继承对于建模“是一种”关系和共享通用功能很有用，但继承的类可能很快变得复杂且难以维护，尤其是在涉及多重继承时。

让我们看一个使用继承创建数据处理管道的例子：

```
import pandas as pd
from sklearn.preprocessing import StandardScaler

class MissingValueHandler:
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        print("处理缺失值")
        return df.fillna(0)

class FeatureScaler(MissingValueHandler):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        df = super().process(df)
        print("缩放数值特征")
        scaler = StandardScaler().set_output(transform="pandas")
        return scaler.fit_transform(df)

class NumericDataProcessor(FeatureScaler):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        df = super().process(df)
        print("移除重复项")
        return df.drop_duplicates()
```

使用 `NumericDataProcessor` 会触发一系列 `super().process()` 调用，通过继承层次结构处理数据：

*   `NumericDataProcessor` 继承自 `FeatureScaler`

*   `FeatureScaler` 继承自 `MissingValueHandler`

```
df = pd.DataFrame(
    {
        "feature1": [10.5, np.nan, 10.5],
        "feature2": [100.0, 200.0, 100.0],
    }
)

processor = NumericDataProcessor()
result = processor.process(df)
print("结果：\n", result)
```

```
处理缺失值
缩放数值特征
移除重复项
结果：
    feature1  feature2
0  0.707107 -0.707107
1 -1.414214  1.414214
```

此实现的问题：

*   处理步骤通过继承链被锁定在固定顺序中，无法在不改变类层次结构的情况下重新排序。

*   在处理流程中间添加新步骤需要重构整个继承层次结构。

*   代码变得更难测试，因为每个类都依赖于其父类的实现。

相反，使用组合来创建灵活的数据预处理管道，这些管道可以轻松修改和维护。

为了实现组合模式，我们可以定义一个 `DataPipeline` 类，它接受一个处理步骤列表并按顺序应用它们来转换输入数据。

```
import pandas as pd
from sklearn.preprocessing import StandardScaler
import numpy as np
from typing import List

class DataPipeline:
    def __init__(self, steps: List[callable]):
        self.steps = steps

    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        for step in self.steps:
            df = step(df)
        return df
```

将处理函数定义为管道步骤。每个函数接收并返回一个 DataFrame。

```
def handle_missing_values(df: pd.DataFrame) -> pd.DataFrame:
    print("处理缺失值")
    return df.fillna(0)

def scale_features(df: pd.DataFrame) -> pd.DataFrame:
    print("缩放数值特征")
    scaler = StandardScaler().set_output(transform="pandas")
    return scaler.fit_transform(df)

def remove_duplicates(df: pd.DataFrame) -> pd.DataFrame:
    print("移除重复项")
    return df.drop_duplicates()
```

模块化函数支持灵活的管道组合。为特定需求创建有针对性的管道：缺失值处理、特征缩放或完整预处理工作流。

```
df = pd.DataFrame(
    {
        "feature1": [10.5, np.nan, 10.5],
        "feature2": [100.0, 200.0, 100.0],
    }
)

##### 不包含缩放的管道
pipeline = DataPipeline(
    [handle_missing_values, remove_duplicates]
)
result = pipeline.process(df)
```

```
处理缺失值
移除重复项
```

## 6.3 高级类工具包

### 6.3.1 `__str__` 和 `__repr__` 方法

`__str__` 和 `__repr__` 特殊方法控制 Python 如何将对象显示为字符串。使用 `__str__` 为最终用户创建可读的输出，使用 `__repr__` 为调试创建详细的输出，显示对象的精确状态。

下面的示例展示了如何实现这两个方法，使 `ModelMetrics` 类既能提供可读的用户输出，又能提供精确的调试信息。

```
class ModelMetrics:
    def __init__(self, model_name: str):
        self.model_name = model_name

    def __str__(self) -> str:
        return f"{self.model_name} 性能"

    def __repr__(self) -> str:
        return f"ModelMetrics(model_name='{self.model_name}')"

rf_metrics = ModelMetrics("随机森林")
print(rf_metrics)
print(repr(rf_metrics))
```

```
随机森林 性能
ModelMetrics(model_name='随机森林')
```

当 `rf_metrics` 是 Jupyter notebook 单元格中的最后一行时，它会自动为每个对象调用 `__repr__`，提供对象状态的完整表示。

```
rf_metrics
```

```
ModelMetrics(model_name='随机森林')
```

### 6.3.2 `__eq__` 和 `__add__` 方法

`__eq__` 和 `__add__` 是自定义对象之间相等比较和加法操作的特殊方法。使用 `__eq__` 定义何时认为两个对象相等，使用 `__add__` 定义对象应如何组合。

在 `ExperimentResults` 类中，`__eq__` 基于验证损失和超参数比较实验，而 `__add__` 通过平均指标来组合实验结果。



```
class ExperimentResults:
    def __init__(self, learning_rate, val_loss):
        self.learning_rate = learning_rate
        self.val_loss = val_loss

    def __eq__(self, other):
        """检查实验是否相似"""
        return (
            abs(self.val_loss - other.val_loss) < 0.01
            and abs(self.learning_rate - other.learning_rate)
            < 1e-4
        )

    def __add__(self, other):
        """计算多次实验运行的平均结果"""
        return ExperimentResults(
            (self.learning_rate + other.learning_rate) / 2,
            (self.val_loss + other.val_loss) / 2,
        )
```

尝试使用 `ExperimentResults` 类进行不同的实验：

```
exp1 = ExperimentResults(learning_rate=0.001, val_loss=0.245)
exp2 = ExperimentResults(learning_rate=0.001, val_loss=0.248)

print("Comparisons:")
print(f"exp1 == exp2: {exp1 == exp2}")

##### Average experiments
avg_exp = exp1 + exp2
print(f"\nAverage loss: {avg_exp.val_loss:.3f}")
print(f"LR: {avg_exp.learning_rate}")
```

```
Comparisons:
exp1 == exp2: True

Average loss: 0.246
LR: 0.001
```

### 6.3.3 数据类

数据类会自动为主要存储数据的类生成特殊方法，如 `__init__`、`__repr__` 和 `__eq__`，从而减少样板代码并提高可维护性。

对于简单的数据容器，可以使用数据类。下面的 `ModelMetrics` 数据类演示了自动方法生成和类型强制。

```
from dataclasses import dataclass

@dataclass
class ModelMetrics:
    model_name: str
    accuracy: str

rf_metrics = ModelMetrics("Random Forest", 0.945)
print(rf_metrics)
```

```
ModelMetrics(model_name='Random Forest', accuracy=0.945)
```

数据类使用 `default_factory` 处理可变的默认值。下面的 `Student` 类使用 `default_factory=list`，以确保每个实例都获得自己独立的成绩列表，从而防止共享可变状态的问题。

```
from dataclasses import dataclass, field
from typing import List

@dataclass
class Student:
    name: str
    grades: List[int] = field(default_factory=list)
```

创建两个 `Student` 实例可以证明，`student1.grades.append(90)` 不会影响 `student2.grades`。

```
student1 = Student("John")
student2 = Student("Jane")

##### Appending grade to student1
student1.grades.append(90)
print(student1)

##### doesn't affect the grades of student2
print(student2)
```

```
Student(name='John', grades=[90])
Student(name='Jane', grades=[])
```

### 6.3.4 Pydantic

[Pydantic](https://github.com/pydantic/pydantic) 是一个数据验证库，它使用 Python 类型注解来强制数据类型并验证复杂的数据结构。

在数据科学管道中，当数据质量至关重要时，可以使用 Pydantic 进行数据验证、类型检查并确保数据一致性。

下面的 `DatasetConfig` 类验证 `train_split` 是否在 0 到 1 之间，特征是否为字符串，以及所有必需字段是否都存在。

```
from pydantic import BaseModel, Field, ValidationError
from typing import List

class DatasetConfig(BaseModel):
    dataset_name: str
    features: List[str]
    target_column: str
    train_split: float = Field(gt=0, lt=1)

##### Using the model in a machine learning pipeline
config = DatasetConfig(
    dataset_name="housing_prices",
    features=["sqft", "bedrooms", "location"],
    target_column="price",
    train_split=0.8,
)
```

如果任何验证失败，Pydantic 会抛出清晰的错误信息，有助于在数据科学工作流的早期阶段捕获配置问题。

```
##### This will raise a validation error
try:
    invalid_config = DatasetConfig(
        dataset_name="housing_prices",
        features=["sqft", "bedrooms", "location"],
        target_column="price",
        train_split=1.5,
    )
except ValidationError as e:
    print("ValidationError:", e)
```

```
ValidationError: 1 validation error for DatasetConfig
train_split
  ensure this value is less than 1 [type=less_than,
  input_value=1.5, input_type=float]
```

### 6.3.5 Python 中的类方法

类方法是一个装饰器，它定义了一个在类上操作而非在实例上操作的方法。当你需要替代构造函数或不需要访问特定实例数据的方法时，可以使用类方法。

例如，我们可以在 `Dataset` 类中创建类方法 `from_csv`，以便从 CSV 文件创建一个新实例。

```
import pandas as pd
from typing import List

class Dataset:
    def __init__(
        self, data: pd.DataFrame, name: str, features: List[str]
    ):
        self.data = data
        self.name = name
        self.features = features

    def __str__(self) -> str:
        return (
            f"Dataset '{self.name}' with {len(self.features)} "
            f"features and {len(self.data)} samples"
        )

    @classmethod
    def from_csv(cls, filepath: str) -> "Dataset":
        data = pd.read_csv(filepath)
        name = filepath.split("/")[-1].replace(".csv", "")
        features = list(data.columns)
        return cls(data, name, features)
```

`from_csv` 类方法允许你从 CSV 文件创建 Dataset 实例，而无需指定 `data`、`name` 和 `features` 参数。

```
housing_data = Dataset.from_csv("data/housing.csv")
print(housing_data)
```

```
Dataset 'housing' with 3 features and 3 samples
```

### 6.3.6 静态方法

静态方法定义了独立于类或实例状态的方法。对于逻辑上与类相关但不需要类特定数据的实用函数，可以使用静态方法。

例如，我们可以在 `ModelEvaluator` 类中创建一个静态方法 `is_valid_probability`，以检查预测值是否为有效的概率。

```
import numpy as np

class ModelEvaluator:
    def __init__(self, predictions: np.ndarray, actuals: np.ndarray):
        self.predictions = predictions
        self.actuals = actuals

    @staticmethod
    def is_valid_probability(predictions: np.ndarray) -> bool:
        """Check if predictions are valid probabilities"""
        return all(0 <= p <= 1 for p in predictions)

    def calculate_metrics(self) -> dict:
        """Instance method using static methods"""
        if not self.is_valid_probability(self.predictions):
            raise ValueError("Invalid prediction probabilities")
        squared_errors = (self.predictions - self.actuals) ** 2
        rmse = np.sqrt(np.mean(squared_errors))
        return {"rmse": round(rmse, 3)}
```

你可以通过两种方式调用 `is_valid_probability` 静态方法：

**直接类调用：**

```
##### Using static methods directly without instance
predictions = np.array([0.1, 0.8, 0.3])
actuals = np.array([0, 1, 0])

is_valid_probabilities = ModelEvaluator.is_valid_probability(
    predictions
)
print(f"Valid probabilities: {is_valid_probabilities}")
```

```
Valid probabilities: True
```

**实例方法调用：**

```
self.is_valid_probability(self.predictions)
```

### 6.3.7 属性装饰器

属性装饰器提供了一种自定义类属性的 getter、setter 和 deleter 方法的方式。当你需要为类属性添加验证、计算或控制访问时，可以使用它。

`@property` 装饰器在 `DatasetProfile` 类中创建了一个 `sample_size` 属性，该属性：

*   启用简洁的、类似属性的语法（`profile.sample_size = 2`），同时维护数据完整性

*   在 setter 中添加验证规则，以确保样本大小是有效的整数且在范围内



```
import pandas as pd
from typing import Optional

class DatasetProfile:
    def __init__(self, data: pd.DataFrame):
        self._data = data
        self._sample_size: Optional[int] = None

    @property
    def sample_size(self) -> Optional[int]:
        """Getter for sample size"""
        return self._sample_size

    @sample_size.setter
    def sample_size(self, value: int) -> None:
        """Setter with validation"""
        if not isinstance(value, int):
            raise TypeError("Sample size must be an integer")
        if value <= 0 or value > len(self._data):
            raise ValueError("Invalid sample size")
        self._sample_size = value
```

让我们用一个示例数据集来试用`DatasetProfile`类：

```python
df = pd.DataFrame({"A": [1, 2, None, 4], "B": [5, None, 7, 8]})

profile = DatasetProfile(df)

##### 使用带验证的 setter
try:
    profile.sample_size = 2
    print(f"Sample size set to: {profile.sample_size}")

    # 这将引发错误
    profile.sample_size = -1
except ValueError as e:
    print(f"ValueError: {e}")
```

```
Sample size set to: 2
ValueError: Invalid sample size
```

### 6.3.8 Python 类中的 Slots

`__slots__`属性定义了一组固定的实例属性，并减少了内存使用。当你想要防止动态属性添加并优化内存消耗时，可以应用 slots。

为了演示使用 slots 的好处，让我们创建两个类：

*   不使用 slots 的`StandardFeature`类

*   使用 slots 的`OptimizedFeature`类

```python
from typing import List, Optional
import sys

class StandardFeature:
    def __init__(self, name: str, values: List[float]):
        self.name = name
        self.values = values

class OptimizedFeature:
    __slots__ = ["name", "values"]

    def __init__(self, name: str, values: List[float]):
        self.name = name
        self.values = values
```

下面的`OptimizedFeature`类使用 slots 来阻止意外的属性赋值，从而防止错误并减少内存开销。

```python
values = [1, 2, 3, 4, 5]

##### 标准类（不使用 slots）
std_feature = StandardFeature("age", values)

##### 动态属性创建是允许的
std_feature.new_attr = "allowed"

##### 优化类（使用 slots）
opt_feature = OptimizedFeature("age", values)

##### 动态属性创建是不允许的
try:
    opt_feature.new_attr = "not allowed"
except AttributeError as e:
    print(
        f"AttributeError: Cannot add new attributes to slotted class"
    )
```

```
AttributeError: Cannot add new attributes to slotted class
```

当比较`StandardFeature`和`OptimizedFeature`的内存使用情况时，slots 使每个实例的内存使用减少了 8 字节。

```python
##### 内存比较
print(
    f"Memory without slots: {sys.getsizeof(std_feature)} bytes"
)
print(f"Memory with slots: {sys.getsizeof(opt_feature)} bytes")
```

```
Memory without slots: 56 bytes
Memory with slots: 48 bytes
```

### 6.3.9 Scikit-Learn 兼容类

一个 scikit-learn 兼容类必须实现`fit`和`transform`（或`predict`）方法。当你需要创建在 scikit-learn 生态系统中工作的自定义转换器或估计器时，尤其是在管道中，可以使用这种模式。

`OutlierCapper`类通过以下方式展示了 scikit-learn 兼容性：

*   继承自`BaseEstimator`和`TransformerMixin`

*   实现了管道集成所需的`fit`和`transform`方法

```python
from sklearn.base import BaseEstimator, TransformerMixin
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
import numpy as np
from typing import Optional

class OutlierCapper(BaseEstimator, TransformerMixin):
    def __init__(self, percentile: float = 95):
        self.percentile = percentile
        self.threshold_: Optional[np.ndarray] = None

    def fit(self, X: np.ndarray, y: Optional[np.ndarray] = None):
        self.threshold_ = np.percentile(X, self.percentile, axis=0)
        return self

    def transform(self, X: np.ndarray) -> np.ndarray:
        if self.threshold_ is None:
            raise ValueError("Fit the transformer first")
        return np.minimum(X, self.threshold_)
```

让我们在 scikit-learn 管道中试用`OutlierCapper`类：

```python
X = np.array([[1, 10], [2, 20], [100, 1000]])

pipeline = Pipeline(
    [
        ("capper", OutlierCapper(percentile=75)),
        ("scaler", StandardScaler()),
    ]
)

X_transformed = pipeline.fit_transform(X)
print("Transformed data:\n", X_transformed)
```

```
Transformed data:
 [[-0.72842279 -0.72842279]
 [-0.68557439 -0.68557439]
 [ 1.41399717  1.41399717]]
```

## 6.4 关键要点

1.  类设计原则：

    *   使用描述性的 PascalCase 类名，清晰地传达目的

    *   避免使用重复类名的冗余参数名

    *   使用私有属性（单下划线前缀）隐藏实现细节

    *   保持类专注于单一职责

    *   只向用户暴露必要的方法

2.  数据转换模式：

    *   使用抽象基类为数据转换器定义标准接口

    *   在相关类中实现一致的方法名

    *   使用组合创建灵活的处理管道

3.  继承 vs 组合：

    *   对于“is-a”关系和共享通用功能，使用继承

    *   对于组合独立行为，使用组合

4.  高级类特性：

    *   使用`__str__`实现用户友好的输出，使用`__repr__`实现明确的表示

    *   实现`__eq__`和`__add__`以进行自定义相等和加法操作

    *   对于简单的数据容器，使用 dataclasses

    *   对于运行时类型检查和验证，使用 Pydantic

    *   使用`@classmethod`作为替代构造函数

    *   使用`@staticmethod`作为工具函数

    *   使用`@property`进行受控的属性访问

    *   使用`__slots__`进行内存优化

5.  Scikit-learn 集成：

    *   继承自`BaseEstimator`和`TransformerMixin`以实现兼容性

    *   实现`fit`和`transform`方法

# 7 单元测试

## 7.1 什么是单元测试？

单元测试是一种软件测试方法，其中测试代码的单个组件或单元，以验证它们是否按预期工作。

单元测试的关键方面：

1.  **隔离性**：每个测试都专注于单个代码单元，独立于外部依赖

2.  **自动化**：测试可以自动且重复地运行

3.  **快速执行**：单元测试应该运行得很快，因为它们测试的是小段代码

4.  **可预测的结果**：相同的输入应该总是产生相同的输出

## 7.2 为什么单元测试至关重要？

### 7.2.1 确保你的代码按预期工作

自动化测试可以揭示视觉代码审查无法可靠检测到的错误。考虑一段看起来正确但包含微妙逻辑错误的代码，这些错误只在特定条件下才会显现：

```python
import pandas as pd

df = pd.DataFrame(
    {"num_apples": [1, 2, 3, 0], "num_oranges": [4, 5, 0, 6]}
)

def create_booleans(feature):
    return (feature == 0) * 1

df["has_apples"] = create_booleans(df["num_apples"])
df["has_oranges"] = create_booleans(df["num_oranges"])
df
```

|  | num_apples | num_oranges | has_apples | has_oranges |

| --- | --- | --- | --- | --- |

| 0 | 1 | 4 | 0 | 0 |

| 1 | 2 | 5 | 0 | 0 |

| 2 | 3 | 0 | 0 | 1 |

| 3 | 0 | 6 | 1 | 0 |

乍一看，输出似乎是正确的，`has_apples`和`has_oranges`列中存在 0 和 1。然而，`create_booleans()`函数实际上产生了错误的结果：非零值应该转换为 1，而零值应该保持为 0。

仅通过观察，这个错误可能会被忽视，从而导致潜在的不正确的下游分析或决策。



单元测试通过系统化的自动化测试来验证函数行为。下面的示例测试了 `create_booleans()` 是否能正确地将布尔型 DataFrame 的值转换为 0 和 1 的格式。

```
import pytest
import pandas as pd
from pandas.testing import assert_frame_equal

def create_booleans(feature):
    return (feature == 0) * 1

def test_create_booleans():
    df = pd.DataFrame(
        {"num_apples": [1, 2, 3, 0], "num_oranges": [4, 5, 0, 6]}
    )
    expected_df = pd.DataFrame(
        {"has_apples": [1, 1, 1, 0], "has_oranges": [1, 1, 0, 1]}
    )
    df["has_apples"] = create_booleans(df["num_apples"])
    df["has_oranges"] = create_booleans(df["num_oranges"])
    assert_frame_equal(
        df[["has_apples", "has_oranges"]], expected_df
    )
```

从测试结果中，我们不仅看到测试失败了，还看到了失败的原因。

```
DataFrame.iloc[:, 0] (column name="has_apples") values are different
[index]: [0, 1, 2, 3]
[left]:  [0, 0, 0, 1]
[right]: [1, 1, 1, 0]
```

### 7.2.2 单元测试有助于识别边界情况

单元测试系统地验证了正常使用模式无法揭示的边界情况。

在下面的示例中，`calculate_average` 函数对于大多数常见的输入情况都能正常工作，但在遇到意外数据（如空列表）时会失败。

```
def calculate_average(nums: list) -> float:
    return sum(nums) / len(nums)

print(calculate_average([]))
```

```
 1 # Edge case: List with non-numeric values
----> 2 print(calculate_average([]))

      1 def calculate_average(nums: list) -> float:
----> 2     return sum(nums) / len(nums)

ZeroDivisionError: division by zero
```

`test_calculate_average_empty_list()` 函数揭示了该函数在处理空列表时会失败，从而使你能够添加适当的错误处理。

```
import pytest

def calculate_average(nums: list) -> float:
    return sum(nums) / len(nums)

def test_calculate_average_positive_numbers():
    assert calculate_average([1, 2, 3, 4, 5]) == 3

def test_calculate_average_empty_list():
    assert calculate_average([]) == 0
```

```
.F.                                                         [100%]
============================ FAILURES ============================
_______________ test_calculate_average_empty_list ________________

    def test_calculate_average_empty_list():
>       assert calculate_average([]) == 0
```

### 7.2.3 实现对现有代码的安全替换

单元测试通过验证更改不会破坏现有功能，从而实现安全的代码重构。这种信心使你能够改进代码，而无需担心引入错误。

例如，你可能想将 `/` 运算符替换为 `np.divide()` 以提高性能。首先，创建一个测试来验证 `calculate_ratio()` 在当前实现下是否正常工作。

```
import numpy as np
from pandas.testing import assert_series_equal

def calculate_ratio(
    df: pd.DataFrame, col1: str, col2: str
) -> pd.Series:
    # You want to change from this:
    return df[col1] / df[col2]
    # To this:
    # return np.divide(df[col1], df[col2])

def test_calculate_ratio():
    data = pd.DataFrame({"sales": [100, 200], "cost": [50, 100]})
    expected = pd.Series([2.0, 2.0])
    output = calculate_ratio(data, "sales", "cost")
    assert_series_equal(output, expected)
```

现在，用 `np.divide()` 版本替换 `calculate_ratio()` 并运行测试。如果测试通过，则说明重构保留了原始功能。

```
##### Can safely replace with vectorized version
def calculate_ratio(
    df: pd.DataFrame, col1: str, col2: str
) -> pd.Series:
    return np.divide(df[col1], df[col2])

def test_calculate_ratio():
    data = pd.DataFrame({"sales": [100, 200], "cost": [50, 100]})
    expected = pd.Series([2.0, 2.0])
    output = calculate_ratio(data, "sales", "cost")
    assert_series_equal(output, expected)
```

```
1 passed in 0.03s
```

### 7.2.4 通过测试提供文档

单元测试充当活文档，准确地展示了函数应如何使用。与可能过时的注释不同，测试通过实际的工作示例展示了使用模式和预期行为。

例如，考虑一个计算三维空间中两点之间距离的函数。如果不查看实现，可能无法立即清楚该函数使用的是什么坐标系，或者它是否处理负坐标。

```
import math

def calculate_distance(
    x1: float, y1: float, z1: float, x2: float, y2: float, z2: float
) -> float:
    return math.sqrt(
        (x1 - x2) ** 2 + (y1 - y2) ** 2 + (z1 - z2) ** 2
    )
```

阅读 `calculate_distance()` 的测试用例可以揭示函数行为的关键方面：

1.  它接受六个浮点数参数，分别代表两个三维点的 x、y 和 z 坐标。

2.  它计算两点之间的欧几里得距离，并将结果作为浮点数返回。

3.  它可以处理正数、负数和零坐标值。

4.  它期望输入参数是正确的数据类型（float），如果给定无效输入，将引发 `TypeError`。

```
import pytest

def test_calculate_distance_positive_coordinates():
    assert calculate_distance(1, 2, 3, 4, 5, 6) == pytest.approx(
        5.19, abs=1e-2
    )

def test_calculate_distance_negative_coordinates():
    assert calculate_distance(
        -1, -2, -3, -4, -5, -6
    ) == pytest.approx(5.19, abs=1e-2)

def test_calculate_distance_zero_coordinates():
    assert calculate_distance(0, 0, 0, 0, 0, 0) == 0.0

def test_calculate_distance_invalid_inputs():
    with pytest.raises(TypeError):
        calculate_distance("1", 2, 3, 4, 5, 6)
```

## 7.3 使用 Pytest 进行单元测试

说到 Python 中的测试框架，[pytest](https://docs.pytest.org/) 以其用户友好性脱颖而出。它简化了编写简洁测试的过程，使其成为测试新手开发者的绝佳工具。

要安装 pytest，请执行以下命令：

```
pip install pytest
```

### 7.3.1 入门

让我们考虑一个例子，我们想测试 `extract_sentiment` 函数。在 pytest 中，测试函数应以 `test_` 前缀开头。以下是一个示例实现：

```
from textblob import TextBlob

def extract_sentiment(text: str):
    '''Extract sentiment using textblob.
    Polarity is within range [-1, 1]'''
    text = TextBlob(text)
    return text.sentiment.polarity

def test_extract_sentiment():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment > 0
```

示例 7.1: test_sentiment.py

有了测试函数，我们可以使用以下命令运行测试：

```
pytest test_sentiment.py
```

pytest 会自动检测并运行当前工作目录中所有以 `test` 开头的 Python 文件和以 `test` 为前缀的函数。运行测试后，输出将类似于以下内容：

```
test_sentiment.py .                                        [100%]
======================= 1 passed in 0.68s =======================
```

当测试失败时，pytest 会显示失败的具体测试以及预期值与实际值。

```
def test_extract_sentiment():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment < 0
```

```
========================== FAILURES ===============================
___________________ test_extract_sentiment ________________________

    def test_extract_sentiment():
        text = "I think today will be a great day"
        sentiment = extract_sentiment(text)
>       assert sentiment < 0
E       assert 0.8 < 0
```

### 7.3.2 为同一函数编写多个测试

pytest 允许我们为同一函数创建多个测试，从而实现全面的测试场景。

图 7.1 阐明了这一概念，其中两个独立的测试（测试 1 和测试 2）被用来彻底验证单个函数的行为。



![](img/file17.png)

图 7.1：针对单个函数的多个测试

以下是如何为同一函数编写多个测试的示例：

```python
def test_extract_sentiment_positive():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment > 0

def test_extract_sentiment_negative():
    text = "I do not think this will turn out well"
    sentiment = extract_sentiment(text)
    assert sentiment < 0
```

测试摘要显示，`test_extract_sentiment_negative` 测试失败，而 `test_extract_sentiment_positive` 测试通过。

```
==================== short test summary info ====================
FAILED sentiment.py::test_extract_sentiment_negative - assert 0.0 < 0
================== 1 failed, 1 passed in 0.78s ==================
```

### 7.3.3 参数化：合并测试

当多个测试函数测试相同的功能时，可以使用 `pytest.mark.parametrize()` 将它们合并为一个带参数化的测试函数。

图 7.2 展示了这种方法，其中单个测试函数使用不同的参数（参数 1 和参数 2）来测试同一个函数。

![](img/file18.png)

图 7.2：针对单个函数的参数化测试

让我们探讨两种参数化测试的方法：

*   使用输入样本列表来测试相同的条件

*   使用输入和预期输出的配对来验证特定结果

#### 7.3.3.1 使用样本列表进行参数化

`@pytest.mark.parametrize` 装饰器允许使用相同的逻辑测试多个输入。

在下面的示例中，它会自动为 `testdata` 中的每个字符串执行 `test_extract_sentiment`，验证所有样本的正面情感。

```python
from textblob import TextBlob
import pytest

def extract_sentiment(text: str):
    text = TextBlob(text)
    return text.sentiment.polarity

testdata = [
    "I think today will be a great day",
    "I do not think this will turn out well",
]

@pytest.mark.parametrize("sample", testdata)
def test_extract_sentiment(sample):
    sentiment = extract_sentiment(sample)
    assert sentiment > 0
```

结果显示，正面情感测试通过，但负面情感测试失败：

```
=========================== FAILURES ===========================
sample = 'I do not think this will turn out well'

    @pytest.mark.parametrize('sample', testdata)
    def test_extract_sentiment(sample):
        sentiment = extract_sentiment(sample)
>       assert sentiment > 0
E       assert 0.0 > 0

sentiment.py:19: AssertionError
==================== short test summary info =====================
================== 1 failed, 1 passed in 0.80s ===================
```

#### 7.3.3.2 使用示例和预期输出列表进行参数化

应用 `pytest.mark.parametrize` 和一个元组列表，以针对多个输入-输出组合测试一个函数。

```python
import pytest

def sentence_contain_word(word: str, sentence: str):
    return word in sentence

testdata = [
    ("There is a duck", True), ("There is nothing here", False)
]

@pytest.mark.parametrize("sample, expected_output", testdata)
def test_sentence_contain_word(sample, expected_output):
    word = "duck"
    assert sentence_contain_word(word, sample) == expected_output
```

测试显示两个测试都通过了。

```
test_sentence_contain_word[There is a duck-True] PASSED
test_sentence_contain_word[There is nothing here-False] PASSED
====================== 2 passed in 0.04s ======================
```

### 7.3.4 一次测试一个函数

一次测试一个函数可以提高测试执行速度，从而在开发过程中实现更快的反馈循环。

默认情况下，运行 `pytest test_file.py` 会执行该文件中的所有测试。但是，如果你想测试特定的函数，可以运行 `pytest test_file.py::test_function_name`。

图 7.3 阐述了这个概念，其中运行带有特定测试函数名称的 pytest 命令只会执行该测试，而文件中的其他测试将被跳过。

![](img/file19.png)

图 7.3：选择性运行单个测试

让我们考虑一个名为 `sentiment_two_tests.py` 的文件，其中包含两个测试函数：

```python
from textblob import TextBlob

def extract_sentiment(text: str):
    text = TextBlob(text)
    return text.sentiment.polarity

def test_extract_sentiment_positive():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment > 0

def test_extract_sentiment_negative():
    text = "I do not think this will turn out well"
    sentiment = extract_sentiment(text)
    assert sentiment < 0
```

示例 7.2：`sentiment_two_tests.py`

要仅运行 `test_sentence_contain_word`，请输入：

```bash
pytest sentiment_two_tests.py::test_extract_sentiment_positive
```

```
sentiment_two_tests.py::test_extract_sentiment_positive PASSED

======================== 1 passed in 0.73s ========================
```

### 7.3.5 Fixtures：使用相同数据测试不同函数

pytest fixtures 允许你在多个测试函数中使用相同的数据，确保一致性并减少重复。

图 7.4 阐述了这个概念，其中多个测试函数（测试 1 和测试 2）使用一个公共数据源（数据）来验证单个函数的行为。

![](img/file20.png)

图 7.4：使用 fixtures 重用测试数据

以下示例演示了如何使用 fixture 在多个函数之间共享测试数据。`example_data` fixture：

*   返回句子 “Today I found a duck and I am happy”

*   为两个不同的测试函数提供输入数据

```python
@pytest.fixture
def example_data():
    return 'Today I found a duck and I am happy'

def test_extract_sentiment(example_data):
    sentiment = extract_sentiment(example_data)
    assert sentiment > 0

def test_sentence_contain_word(example_data):
    word = 'duck'
    assert sentence_contain_word(word, example_data) == True
```

```
..                                                            [100%]
2 passed in 0.01s
```

## 7.4 单元测试的最佳实践

### 7.4.1 在单元测试中使用描述性测试名称

使用描述性测试名称，清晰地传达测试的目的和预期行为。

在下面的示例中，像 `test_sentiment_1` 这样的通用名称无法描述正在测试的内容，导致错误消息不明确。

```python
from textblob import TextBlob

def extract_sentiment(text: str):
    """Extract sentiment using textblob.
    Polarity is within range [-1, 1]"""
    text = TextBlob(text)
    return text.sentiment.polarity

def test_sentiment_1():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment > 0

def test_sentiment_2():
    text = "I am very sad today"
    sentiment = extract_sentiment(text)
    assert sentiment < 0

def test_sentiment_3():
    text = "The weather is neither good nor bad"
    sentiment = extract_sentiment(text)
    assert -0.1 < sentiment < 0.1
```

相反，应使用描述性测试名称来清晰地传达测试的目的、预期行为和测试条件。

```python
def test_extract_sentiment_positive():
    text = "I think today will be a great day"
    sentiment = extract_sentiment(text)
    assert sentiment > 0

def test_extract_sentiment_negative():
    text = "I am very sad today"
    sentiment = extract_sentiment(text)
    assert sentiment < 0

def test_extract_sentiment_neutral():
    text = "The weather is neither good nor bad"
    sentiment = extract_sentiment(text)
    assert -0.1 < sentiment < 0.1
```

### 7.4.2 使用逻辑化的测试目录结构

使用清晰的目录结构和命名约定，使你的测试组织有序、易于发现和维护。



以下目录结构展示了一种常见方法，其中 `tests/` 目录下的每个 `test_*.py` 文件都对应 `src/` 目录下的一个 `.py` 文件：

```
project/
│
├── src/
│   ├── __init__.py
│   ├── data_processor.py
│   └── model.py
└── tests/
    ├── __init__.py
    ├── conftest.py           # 共享的 fixtures
    ├── test_data_processor.py
    └── test_model.py
```

`conftest.py` 文件包含可被所有测试使用的共享 fixtures。

```
import pytest
import pandas as pd

@pytest.fixture
def sample_df():
    return pd.DataFrame({"feature": [1, 2, 3], "target": [0, 1, 0]})
```

示例 7.3：`tests/conftest.py`

### 7.4.3 一次只测试一件事

为每个函数行为编写单独的测试，以便：

*   提供清晰的失败消息，准确指出哪个行为失败了

*   确保所有测试用例独立执行

下面的示例展示了一个包含多个断言的测试。当测试失败时，开发者必须手动调查是哪个断言失败了，以及是什么输入导致了失败。

```
def test_sentiment_analysis_multiple_cases():
    # 测试正面情绪
    text1 = "I am very happy today!"
    sentiment1 = extract_sentiment(text1)
    assert sentiment1 == 0

    # 测试负面情绪
    text2 = "I am very sad today"
    sentiment2 = extract_sentiment(text2)
    assert sentiment2 < 0

    # 测试空字符串处理
    text3 = ""
    sentiment3 = extract_sentiment(text3)
    assert sentiment3 == 0
```

```
F                                                             [100%]
============================= FAILURES =============================
______________ test_sentiment_analysis_multiple_cases ______________

    def test_sentiment_analysis_multiple_cases():
        # 测试正面情绪
        text1 = "I am very happy today!"
        sentiment1 = extract_sentiment(text1)
>       assert sentiment1 == 0
E       assert 1.0 == 0
```

相反，应编写专注于验证一个特定行为的测试。每个测试应只包含一个断言，并使用描述性的名称来解释预期结果。

```
def test_positive_text_returns_positive():
    text = "I am very happy today!"
    sentiment = extract_sentiment(text)
    assert sentiment == 0

def test_negative_text_returns_negative():
    text = "I am very sad today"
    sentiment = extract_sentiment(text)
    assert sentiment < 0

def test_empty_text_returns_zero():
    text = ""
    sentiment = extract_sentiment(text)
    assert sentiment == 0
```

通过将测试拆分为三个独立的测试，我们可以立即看到 `test_positive_text_returns_positive` 测试失败了。

```
 def test_positive_text_returns_positive():
        text = "I am very happy today!"
        sentiment = extract_sentiment(text)
>       assert sentiment == 0
E       assert 1.0 == 0
```

### 7.4.4 测试预期和意外情况

测试正常操作和边界情况，以确保你的代码能够稳健地处理所有场景。以下是 `extract_sentiment()` 函数的测试示例。

测试基本功能：

```
class TestBasicSentiment:
    def test_positive_sentiment(self):
        text = "I am happy today"
        sentiment = extract_sentiment(text)
        assert sentiment > 0

    def test_negative_sentiment(self):
        text = "I am sad today"
        sentiment = extract_sentiment(text)
        assert sentiment < 0

    def test_neutral_sentiment(self):
        text = "The sky is blue"
        sentiment = extract_sentiment(text)
        assert -0.1 <= sentiment <= 0.1
```

测试边界条件：

```
class TestBoundaryConditions:
    def test_empty_string(self):
        text = ""
        sentiment = extract_sentiment(text)
        assert sentiment == 0

    def test_single_character(self):
        text = "."
        sentiment = extract_sentiment(text)
        assert isinstance(sentiment, float)

    def test_very_long_text(self):
        text = "I am happy " * 1000
        sentiment = extract_sentiment(text)
        assert isinstance(sentiment, float)
        assert sentiment > 0
```

测试文本格式：

```
class TestTextFormatting:
    def test_multiple_whitespace(self):
        text = "   I   am   happy   "
        sentiment = extract_sentiment(text)
        assert sentiment > 0

    def test_newlines_and_tabs(self):
        text = "I am\nhappy\ttoday"
        sentiment = extract_sentiment(text)
        assert sentiment > 0

    def test_special_characters(self):
        text = "I am happy! 😊 #blessed"
        sentiment = extract_sentiment(text)
        assert sentiment > 0
```

测试无效输入：

```
class TestInvalidInputs:
    @pytest.mark.parametrize(
        "invalid_input", [None, 123, ["text"], {"text": "happy"}]
    )
    def test_invalid_input_types(self, invalid_input):
        with pytest.raises(TypeError):
            extract_sentiment(invalid_input)
```

### 7.4.5 集中管理测试数据准备

将常见的测试数据创建提取到可复用的 fixtures 中，以提高可维护性并减少重复的设置代码。

在下面的示例中，我们在每个测试中重复创建相同的 DataFrame，造成了不必要的代码重复。

```
import pandas as pd

def analyze_sales(df: pd.DataFrame) -> dict:
    return {
        "total": df["amount"].sum(), "avg": df["amount"].mean()
    }

def test_total_sales():
    df = pd.DataFrame(
        {
            "amount": [100, 200, 300],
            "date": ["2023-01-01", "2023-01-02", "2023-01-03"],
        }
    )
    result = analyze_sales(df)
    assert result["total"] == 600

def test_average_sales():
    df = pd.DataFrame(
        {
            "amount": [100, 200, 300],
            "date": ["2023-01-01", "2023-01-02", "2023-01-03"],
        }
    )
    result = analyze_sales(df)
    assert result["avg"] == 200
```

我们可以通过使用 pytest fixture 定义单一的测试数据源来简化数据设置：

```
@pytest.fixture
def sample_df():
    return pd.DataFrame(
        {
            "amount": [100, 200, 300],
            "date": ["2023-01-01", "2023-01-02", "2023-01-03"],
        }
    )

def test_total_sales(sample_df):
    result = analyze_sales(sample_df)
    assert result["total"] == 600

def test_average_sales(sample_df):
    result = analyze_sales(sample_df)
    assert result["avg"] == 200
```

或者，使用 setup 方法一次性设置数据，并在每个测试中重用：

```
class TestSalesAnalysis:
    def setup_method(self):
        self.df = pd.DataFrame(
            {
                "amount": [100, 200, 300],
                "date": ["2023-01-01", "2023-01-02", "2023-01-03"],
            }
        )

    def test_total_sales(self):
        result = analyze_sales(self.df)
        assert result["total"] == 600

    def test_average_sales(self):
        result = analyze_sales(self.df)
        assert result["avg"] == 200
```

通过使用单一的测试数据源，你可以使测试更一致、更易于更新，并且更易于阅读。

### 7.4.6 使用合成测试数据

在测试中生成测试数据，而不是依赖外部文件，以获得更好的可靠性和控制力。这种方法消除了文件依赖问题，并简化了边界情况的测试。

下面的示例展示了一个依赖于 `data.csv` 的测试。当文件更改或丢失时，测试将会失败。

```
def drop_outliers(df: pd.DataFrame, col: str, threshold: float):
    df = df[df[col] < threshold]
    return df

def test_drop_outliers():
    data = pd.read_csv("data/sample.csv") # 可能会更改或丢失
    result = drop_outliers(data, "age", 100)
    assert (result["age"] < 100).all()
```

相反，应创建一个具有特定年龄值的 DataFrame 来测试 `drop_outliers`。这种合成数据提供了可靠、可预测的测试条件。



```
def test_drop_outliers():
    # 使用具有已知值的合成数据
    data = pd.DataFrame({"age": [10, 50, 90, 110, 20]})
    result = drop_outliers(data, "age", 100)
    assert list(result["age"]) == [10, 50, 90, 20]
```

### 7.4.7 在单元测试中使用模拟

模拟外部依赖（如数据库连接）可以创建隔离、可靠的测试。模拟用模拟其行为的假对象替代真实的外部服务，无需进行实际的网络调用或数据库查询。

下面的示例展示了一个依赖真实数据库连接的测试，这会带来几个问题：

*   它需要一个活跃的数据库连接，导致测试运行缓慢

*   由于数据库状态的变化，测试运行的结果可能不一致

*   如果数据库不可用或凭据过期，测试可能会失败

```
import pandas as pd

def get_active_users() -> pd.DataFrame:
    # 直接的数据库依赖
    df = pd.read_sql(
        "SELECT user_id FROM users WHERE status = 'active'",
        "postgresql://user:pass@localhost:5432/prod"
    )
    return df.head(10)

def test_get_active_users():
    # 测试需要实际的数据库
    result = get_active_users()
    assert len(result) <= 10
    assert 'user_id' in result.columns
```

与其使用真实的数据库，不如模拟 `pd.read_sql` 函数以返回受控的测试数据。关键组件包括：

*   `@patch` 指定要模拟的函数（`pandas.read_sql`）

*   模拟对象会自动作为测试函数的参数注入（`mock_read_sql`）

*   `return_value` 控制模拟被调用时返回的内容

*   `assert_called_once()` 验证模拟是否恰好被调用了一次

```
@patch("pandas.read_sql")
def test_get_active_users(mock_read_sql):
    # 步骤 1：设置模拟响应
    mock_df = pd.DataFrame({"user_id": [1, 2, 3]})

    # 告诉模拟被调用时返回什么
    mock_read_sql.return_value = mock_df

    # 步骤 2：调用被测函数
    result = get_active_users()

    # 步骤 3：检查结果
    assert len(result) == 3
    assert list(result.columns) == ["user_id"]

    # 步骤 4：验证模拟是否被正确调用
    mock_read_sql.assert_called_once()
```

你也可以使用 `side_effect` 在模拟的 `pd.read_sql` 函数中模拟数据库连接失败。

```
@patch("pandas.read_sql")
def test_get_active_users_error(mock_read_sql):
    # 使模拟抛出错误
    mock_read_sql.side_effect = ConnectionError("DB Error")

    # 测试错误处理
    try:
        result = get_active_users()
    except ConnectionError as e:
        assert str(e) == "DB Error"
```

### 7.4.8 使用简单的测试示例

使用简单、专注的测试可以使预期结果清晰，并实现更快的测试执行。

下面的测试过于复杂，包含了不必要的数据字段，如 `timestamp`、`category` 和 `metadata`。其详细的断言和复杂的测试数据使其难以理解预期行为。

```
import pandas as pd
import numpy as np

def calculate_metrics(df: pd.DataFrame, col: str) -> dict:
    return {"mean": df[col].mean(), "std": df[col].std()}

def test_calculate_metrics():
    # 包含不必要值的复杂测试数据
    data = pd.DataFrame(
        {
            "value": [
                10.5, 20.3, 15.7, 18.9, 22.1,
                19.5, 17.8, 16.4, 21.2, 23.4,
                12.3, 14.7, 19.8, 22.5, 16.9
            ],
            "timestamp": pd.date_range("2023-01-01", periods=15),
            "category": ["A", "B", "C"] * 5,
            "metadata": [f"info_{i}" for i in range(15)],
        }
    )

    result = calculate_metrics(data, "value")

    # 过于精确的断言
    assert round(result["mean"], 3) == 18.133
    assert round(result["std"], 3) == 3.747
```

相反，应创建简单、专注且意图清晰的测试。以下测试通过使用基本数据和简单的断言消除了不必要的复杂性：

```
def test_calculate_metrics():
    # 使用整数的简单测试数据
    data = pd.DataFrame({"value": [10, 20, 30]})

    result = calculate_metrics(data, "value")

    assert result["mean"] == 20
    assert result["std"] == 10
```

## 7.5 关键要点

1.  单元测试的好处：

    *   验证代码按预期工作

    *   识别边界情况

    *   实现安全的代码重构

    *   作为活文档

    *   提高代码质量和可维护性

2.  Pytest 最佳实践：

    *   使用描述性的测试名称来解释测试的目的

    *   一次测试一个函数以获得更快的反馈

    *   使用夹具在测试之间共享测试数据

    *   使用参数化来测试多种场景

    *   遵循逻辑化的测试目录结构

3.  编写有效的测试：

    *   测试正常情况和边界情况

    *   保持测试简单和专注

    *   使用合成数据或模拟保持测试独立和隔离

# 8 配置管理

## 8.1 什么是配置管理？

配置管理涉及以结构化的方式组织和控制应用程序设置、参数和环境变量。例如，在数据科学项目中，你可能需要管理：

*   数据路径和来源（例如，CSV 文件、数据库、S3 存储桶）

*   模型超参数（例如，学习率、训练轮数、批大小）

*   特征工程设置（例如，要删除的列、缩放参数）

*   训练配置（例如，训练/测试集划分比例、随机种子）

*   特定于环境的设置（例如，开发环境与生产环境的数据库）

## 8.2 为什么配置管理至关重要？

### 8.2.1 更整洁的代码库

将配置与代码分离有助于保持代码库更整洁、更有条理。

以下代码将核心逻辑与硬编码值（如文件路径、测试集大小和随机状态）混合在一起，使得理解核心逻辑变得困难。

```
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.model_selection import GridSearchCV
import joblib

data = pd.read_csv("data/raw/winequality-red.csv")

data = data.drop(columns=["free sulfur dioxide"])

X = data.drop(columns="quality")
y = data["quality"]
```

为了保持代码库专注于逻辑，将配置存储在单独的 YAML 文件中。

```
main.yaml
```

```
data_path:
  raw: data/raw/winequality-red.csv
  intermediate: data/intermediate

model_path: models/model.pkl

columns:
  to_drop:
    - free sulfur dioxide
  target: quality
```

然后，在 Python 脚本中使用 `yaml` 库加载配置。

```
import yaml

##### 加载配置
with open("main.yaml", "r") as f:
    config = yaml.safe_load(f)

data = pd.read_csv(config["data_path"]["raw"])

data = data.drop(columns=config["columns"]["to_drop"])

X = data.drop(columns=config["columns"]["target"])
y = data[config["columns"]["target"]]
```

示例 8.1：`main.py`

### 8.2.2 灵活的实验

配置文件使你能够尝试不同的参数（如超参数），而无需修改核心代码。

你可以为每个实验创建单独的配置文件，并在它们之间切换以测试不同的方法。

实验 1：

```
split:
  test_size: 0.2
  random_state: 42

train:
  model: SVM
  hyperparameters:
    kernel: rbf
    C: 1.0
    gamma: 0.001
```

示例 8.2：`config/svm_experiment.yaml`

实验 2：

```
split:
  test_size: 0.2
  random_state: 42
```

示例 8.3：`config/random_forest_experiment.yaml`

```
train:
  model: RandomForest
  hyperparameters:
    n_estimators: 200
    max_depth: 15
    min_samples_split: 5
```

示例 8.4：`config/random_forest_experiment.yaml`（续）

### 8.2.3 特定于环境的配置

在数据科学项目中，你通常需要为开发、预生产和生产环境提供不同的配置。例如：




*   开发环境：使用本地 CSV 文件和小数据集进行快速迭代
*   预发布环境：使用云存储（例如 S3）和中等规模数据集进行测试
*   生产环境：在云基础设施上运行完整数据集，并执行严格的安全策略

配置文件允许您通过更改单个环境变量，在不同环境之间无缝切换，而无需修改任何代码。这种配置与代码的分离对于维护可靠的部署流程至关重要。

例如，您可以为每个环境创建单独的配置文件。

开发环境：

```
data_source: csv
file_path: data/raw/winequality-red.csv
logging_level: DEBUG
```

示例 8.5：`config/development.yaml`

预发布环境：

```
data_source: s3
bucket: staging-ml-bucket
file_path: datasets/winequality-red.csv
logging_level: INFO
```

示例 8.6：`config/staging.yaml`

生产环境：

```
data_source: s3
bucket: production-ml-bucket
file_path: datasets/winequality-red.csv
logging_level: WARNING
```

示例 8.7：`config/production.yaml`

然后，根据环境变量加载相应的配置文件。

```
import yaml
import os

##### Load environment-specific config
env = os.getenv("ENVIRONMENT", "development")
with open(f"config/{env}.yaml", "r") as file:
    config = yaml.safe_load(file)

print(f"Using {env} environment")
print(f"Data source: {config['data_source']}")
```

示例 8.8：`main.py`

```
Using development environment
Data source: csv
```

## 8.3 使用 Hydra 管理配置

### 8.3.1 Hydra 简介

[Hydra](https://hydra.cc/) 是一个强大的框架，它简化了复杂应用程序的配置和管理。

它通过支持以下功能，帮助您保持代码的整洁、灵活和可扩展性：

*   通过点表示法直观地访问参数
*   从命令行快速覆盖参数，实现快速迭代
*   对配置进行逻辑分组以管理复杂性
*   多次运行执行，以自动化配置组合

让我们深入了解这些功能中的每一个。

### 8.3.2 便捷的参数访问

Hydra 通过使用 `@hydra.main` 装饰器装饰您的主函数，实现了通过点表示法进行便捷的参数访问。

假设所有配置文件都存储在 `conf` 文件夹下，所有 Python 脚本都存储在 `src` 文件夹下。

```
.
├── conf/
│   └── main.yaml
└── src/
    └── process.py
```

配置文件：

```
conf/main.yaml
```

```
process:
cols_to_drop:
- free sulfur dioxide
feature: quality
test_size: 0.2
```

使用 `@hydra.main` 装饰器来告诉 Hydra 在哪里查找和应用配置。`config` 参数是一个 `DictConfig` 对象，它支持点表示法（`config.key`）和字典式访问（`config['key']`）。

```
import hydra
from omegaconf import DictConfig

@hydra.main(
    config_path="../conf", config_name="main", version_base=None
)
def process_data(config: DictConfig):
    # You can use a bracket notation
    print(config["process"]["cols_to_drop"])

    # or use a dot notation
    print(config.process.cols_to_drop)

if __name__ == "__main__":
    process_data()
```

示例 8.9：`src/process.py`

```
['free sulfur dioxide']
['free sulfur dioxide']
```

### 8.3.3 命令行帮助功能

Hydra 的帮助菜单允许您轻松探索脚本的配置选项，而无需查看代码或配置文件。

要访问帮助菜单，只需使用 `--help` 标志运行您的脚本。

```
python src/process.py --help
```

```
process is powered by Hydra.

== Config ==
Override anything in the config (foo.bar=value)

process:
  cols_to_drop:
  - free sulfur dioxide
  feature: quality
  test_size: 0.2
```

### 8.3.4 命令行配置覆盖

命令行配置覆盖允许您在不修改配置文件的情况下测试不同的参数。

例如，在尝试不同的 `test_size` 值时，反复编辑配置文件非常耗时。相反，使用 Hydra 的命令行语法直接覆盖值：

```
python src/process.py process.test_size=0.3
```

### 8.3.5 多次运行

Hydra 的多次运行功能允许使用不同的配置同时执行，无需顺序运行实验。

例如，无需顺序运行 `test_size` 值为 0.2 和 0.3 的实验，而是使用多次运行同时执行它们：

```
python src/process.py --multirun process.test_size=0.2,0.3
```

### 8.3.6 插值

Hydra 的插值功能允许您使用 `${...}` 语法引用配置值。这有助于减少重复并使更新更容易。

以下配置文件在多个路径中重复了 `data/customer_segmentation/v1`。

```
conf/main.yaml
```

```
project:
  name: customer_segmentation
  version: v1

paths:
  base: data/customer_segmentation/v1
  raw: data/customer_segmentation/v1/raw
  processed: data/customer_segmentation/v1/processed
  reports: data/customer_segmentation/v1/reports
```

使用插值，您可以通过以下方式简化文件：

*   将 `base` 设置为引用 `project.name` 和 `project.version`
*   将其他路径设置为引用 `base`

```
conf/main.yaml
```

```
project:
  name: customer_segmentation
  version: v1

paths:
  base: data/${project.name}/${project.version}
  raw: ${paths.base}/raw
  processed: ${paths.base}/processed
  reports: ${paths.base}/reports
```

### 8.3.7 配置文件分组

Hydra 支持将相关配置组织成逻辑组，从而更容易在预处理步骤、模型或训练策略的不同变体之间切换。

以下是设置和使用用于处理选项的配置组的方法：

更新您的项目结构，将不同的处理策略组织在 `process/` 配置组下。

```
.
└── conf/
    ├── main.yaml
    └── process/
        ├── drop_missing.yaml
        └── impute.yaml
```

为每个处理策略创建一个配置文件。

```
conf/process/drop_missing.yaml
```

```
strategy: drop_missing
cols_to_drop: ["id", "timestamp", "customer_id"]
impute_strategy: null
feature: quality
test_size: 0.2
```

```
conf/process/impute.yaml
```

```
strategy: impute
cols_to_drop: []
impute_strategy: mean
feature: quality
test_size: 0.2
```

更新 `main.yaml` 文件以引用 `process` 组。

```
conf/main.yaml
```

```
defaults:
  - process: drop_missing
  - _self_

data:
  raw: data/raw/winequality-red.csv
  intermediate: data/intermediate
```

要在组之间切换，只需使用命令行覆盖。

```
python src/process.py process=impute
```

将相同的分组方法应用于训练策略。更新 `main.yaml` 以引用 `train` 组。

更新后的目录结构：

```
conf/
├── main.yaml
├── process/
│   ├── drop_missing.yaml
│   └── impute.yaml
└── train/
    ├── basic.yaml
    └── advanced.yaml
```

更新后的 `main.yaml` 文件：

```
conf/main.yaml
```

```
defaults:
  - process: drop_missing
  - train: basic
  - _self_
```

使用单个命令混合搭配配置：

```
python src/process.py process=impute train=advanced
```

## 8.4 配置管理的最佳实践

### 8.4.1 使用有意义的 YAML 配置结构

在 YAML 配置文件中使用层次结构，以逻辑方式组织数据科学项目设置，使其更易于维护：

*   开发人员可以快速找到相关部分，而无需扫描整个文件
*   添加新参数非常直接，减少了错误和混乱

以下是一个结构良好的 YAML 配置文件示例：

```
paths:
  data:
    raw: data/raw/winequality-red.csv
    intermediate: data/intermediate
  model: models/model.pkl

preprocessing:
  columns_to_drop:
    - free sulfur dioxide
  target: quality
  split:
    test_size: 0.2
    random_state: 42
```

### 8.4.2 切勿在代码或配置文件中包含敏感数据




切勿在代码或配置文件中包含 API 密钥、密码或访问令牌等敏感数据。这些文件会被版本控制系统跟踪，因此任何拥有仓库访问权限的人都可以查看历史提交并获取敏感数据。

```
api:
  key: sk_live_12345abcdef
  url: https://api.alphavantage.co/query
```

相反，应在配置文件中仅存储非敏感配置，并将敏感数据放在`.env`文件中。

配置文件：

```
main.yaml
```

```
api:
  url: https://api.alphavantage.co/query
```

环境文件：

```
.env
```

```
ALPHA_VANTAGE_KEY=sk_live_12345abcdef
```

将`.env`文件添加到`.gitignore`以防止提交：

```
##### .gitignore
.env
```

要从`.env`文件加载敏感信息，请使用[python-dotenv](https://github.com/theskumar/python-dotenv)库：

```
import os
from dotenv import load_dotenv
import yaml
import pandas as pd

##### Load environment variables
load_dotenv(".env")

##### Get API key from environment
api_key = os.getenv("ALPHA_VANTAGE_KEY")
if not api_key:
    raise ValueError("API key not found in environment variables")
```

## 8.5 关键要点

1.  配置管理的好处：

    *   将配置与代码分离，以提高可维护性

    *   保持代码整洁，专注于核心逻辑

    *   能够灵活地使用不同参数进行实验

2.  Hydra 框架的优势：

    *   通过点表示法提供直观的参数访问

    *   支持从命令行快速覆盖配置

    *   支持相关配置的逻辑分组

    *   允许多次运行执行以测试多种配置

    *   提供插值功能以减少配置重复

3.  最佳实践：

    *   在配置文件中使用层次结构

    *   切勿在代码或配置文件中包含敏感数据

# 9 日志记录与异常处理

## 9.1 什么是日志记录？

如果你熟悉使用`print()`语句来跟踪代码中的情况，那么日志记录就像是`print()`的升级版。

可以将日志记录视为一种更复杂的监控代码执行的方式，尤其当你的数据科学项目超越简单的笔记本时，它非常有用。

## 9.2 为什么应该使用日志记录而不是打印？

随着你的数据科学项目从笔记本发展到生产就绪的管道，`print()`变得越来越难以管理。日志记录提供了结构化的执行跟踪，可以随着代码库的扩展而扩展。

例如，考虑以下数据科学项目，你希望跟踪不同的阶段，如数据加载、预处理、模型训练和错误处理：

```
print("Loaded 1000 rows")
print("Training RandomForest model")
print("Missing values detected")
print("Model training failed")
```

```
Loaded 1000 rows
Training RandomForest model
Missing values detected
Model training failed
```

这在本地运行良好，但在生产环境中：

*   没有记录这些事件发生的时间。

*   无法将该记录保存到文件以供后续检查。

*   没有指示每条消息的严重性，使得难以区分一般信息消息和严重的运行时错误。

与`print`不同，`logging`模块支持日志级别、输出格式化和保存到文件。以下是一个示例：

```
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s | %(levelname)s | "
           "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)

def main():
    logging.debug("Loaded 1000 rows")
    logging.info("Training RandomForest model")
    logging.warning("Missing values detected")
    logging.error("Model training failed")

if __name__ == "__main__":
    main()
```

示例 9.1：`train.py`

```
2025-06-04 13:24:03 | DEBUG | train:main:11 - Loaded 1000 rows
2025-06-04 13:24:03 | INFO | train:main:12 - Training RandomForest model
2025-06-04 13:24:03 | WARNING | train:main:13 - Missing values detected
2025-06-04 13:24:03 | ERROR | train:main:14 - Model training failed
```

在此输出中，我们可以看到以下内容：

*   事件的时间戳（`2025-06-04 13:24:03`）

*   日志级别（`DEBUG`、`INFO`、`WARNING`、`ERROR`）

*   模块和函数名称（`train:main`）

*   行号（`11`、`12`、`13`、`14`）

*   消息（`Loaded 1000 rows`）

你可以通过将日志级别更改为`INFO`来隐藏调试日志，只关注更关键的消息：

```
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | "
           "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
```

示例 9.2：`train.py`

输出仅显示信息、警告和错误日志。调试日志现在被隐藏。

```
2025-06-04 13:24:03 | INFO | train:main:12 - Training RandomForest model
2025-06-04 13:24:03 | WARNING | train:main:13 - Missing values detected
2025-06-04 13:24:03 | ERROR | train:main:14 - Model training failed
```

## 9.3 使用 Loguru 进行 Python 日志记录

虽然日志记录提供了许多好处，但数据科学家通常更喜欢使用打印语句，因为它们简单且设置要求最小。对于小型脚本和一次性任务，配置日志框架的额外开销可能显得不必要。

这就是[Loguru](https://github.com/Delgan/loguru)派上用场的地方。它是一个将日志记录的强大功能与使用打印语句的简便性相结合的库。

要安装 Loguru，请运行以下命令：

```
pip install loguru
```

在接下来的章节中，我们将探讨 Loguru 如何简化日志记录过程。

### 9.3.1 优雅的开箱即用功能

让我们看看 Loguru 在开箱即用功能方面与 logging 的比较。

### 9.3.2 使用 logging

默认情况下，logging 库生成平淡且信息量较少的日志：

```
import logging

logging.basicConfig(level=logging.DEBUG)

def main():
    logging.debug("This is a debug message")
    logging.info("This is an info message")
    logging.warning("This is a warning message")
    logging.error("This is an error message")

if __name__ == "__main__":
    main()
```

```
DEBUG:root:This is a debug message
INFO:root:This is an info message
WARNING:root:This is a warning message
ERROR:root:This is an error message
```

### 9.3.3 使用 Loguru

相比之下，Loguru 默认生成彩色且信息丰富的日志：

```
from loguru import logger

def main():
    logger.debug("This is a debug message")
    logger.info("This is an info message")
    logger.warning("This is a warning message")
    logger.error("This is an error message")

if __name__ == "__main__":
    main()
```

![](img/file21.svg)

### 9.3.4 轻松格式化日志

格式化日志允许你向日志添加有用信息，如时间戳、日志级别、模块名称、函数名称和行号。以下是使用 logging 和 Loguru 的方法：

#### 9.3.4.1 使用 logging

传统的 logging 方法使用`%`格式化，这不直观且难以维护：

```
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | "
           "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
```

#### 9.3.4.2 使用 Loguru

相比之下，Loguru 使用`{}`格式化，这更加易读且易于使用：

```
import sys
from loguru import logger

##### Remove the default handler
logger.remove()

##### Add a stream handler
logger.add(
    sys.stdout,
    format="{time:YYYY-MM-DD HH:mm:ss} | {level} | "
           "{module}:{function}:{line} - {message}",
    level="INFO",
)
```

在上面的代码中：

*   `logger.remove()`清除默认的 Loguru 处理器，以便只有你的自定义配置处于活动状态。

*   `logger.add(sys.stdout, ...)`显式添加一个流处理器，使用你指定的格式和日志级别将日志记录到终端。

其他常用的时间格式化选项：

| 类别 | 标记 | 输出示例 |



| --- | --- | --- |

| 年份 | YYYY | 2025 |

| 月份 | MM | 01 … 12 |

| 日期 | DD | 01 … 31 |

| 星期 | ddd | Mon, Tue, Wed |

| 小时 (24 小时制) | HH | 00 … 23 |

| 小时 (12 小时制) | hh | 01 … 12 |

| 分钟 | mm | 00 … 59 |

| 秒 | ss | 00 … 59 |

| 微秒 | SSSSSS | 000000 … 999999 |

| 上午/下午 | A | AM, PM |

| 时区 | Z | +00:00, -07:00 |

### 9.3.5 将日志保存到文件

将日志保存到文件有助于长期保留重要信息并辅助调试。以下是使用 `logging` 和 Loguru 实现此功能的方法：

#### 9.3.5.1 使用 logging

使用 `logging` 模块将日志同时保存到文件和终端，需要设置独立的处理器：

*   `FileHandler`：将日志消息写入指定文件，以便后续查阅

*   `StreamHandler`：将日志消息发送到控制台（标准输出），允许你在执行过程中实时查看日志

```python
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s | %(levelname)s | "
           "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    handlers=[
        logging.FileHandler(filename="info.log"),
        logging.StreamHandler(),
    ],
)
```

#### 9.3.5.2 使用 Loguru

Loguru 使得同时将日志记录到文件和终端变得非常简单。只需调用 `add()` 方法并指定文件路径、格式和日志级别即可。由于 Loguru 默认会记录到终端，你只需添加文件处理器：

```python
from loguru import logger

logger.add(
    "info.log",
    format="{time:YYYY-MM-DD HH:mm:ss} | {level} | "
           "{module}:{function}:{line} - {message}",
    level="INFO",
)
```

### 9.3.6 日志轮转与保留

如果没有日志轮转，像 ETL 作业或模型训练这样的长时间运行进程可能会生成巨大的日志文件，浪费磁盘空间且难以管理。自动轮转可以保持日志的紧凑性和可读性。

以下是使用 `logging` 和 Loguru 实现此功能的方法：

#### 9.3.6.1 使用 logging

要使用 `logging` 模块自动轮转日志文件，你需要使用 `TimedRotatingFileHandler`，它有以下关键参数：

*   `filename`：日志写入的文件。

*   `when`：创建新日志文件的时间间隔。使用 `'S'` 表示秒，`'M'` 表示分钟，`'H'` 表示小时，`'D'` 表示天，`'W0'` – `'W6'` 表示星期几，或 `'midnight'` 表示每天午夜轮转。

*   `interval`：基于 `when` 中提供的单位，轮转发生的频率。

*   `backupCount`：在删除旧日志文件之前，保留多少个轮转后的日志文件。

这种设置提供了更精细的控制，但比 Loguru 需要更多的手动配置。

```python
import logging
from logging.handlers import TimedRotatingFileHandler

logger = logging.getLogger(__name__)
logger.setLevel(logging.DEBUG)

handler = TimedRotatingFileHandler(
    "debug.log", when="W0", interval=1, backupCount=4
)
handler.setLevel(logging.INFO)
handler.setFormatter(
    logging.Formatter(
        "%(asctime)s | %(levelname)s | "
        "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
        datefmt="%Y-%m-%d %H:%M:%S",
    )
)
logger.addHandler(handler)
```

#### 9.3.6.2 使用 Loguru

使用 Loguru，你可以通过 `add()` 方法中的 `rotation` 和 `retention` 参数，在一行代码中完成日志轮转和保留：

*   `rotation`：何时创建新的日志文件（例如，基于大小或时间）

*   `retention`：保留旧日志文件多长时间

```python
from loguru import logger

logger.add(
    "debug.log", level="INFO",
    rotation="1 week", retention="4 weeks",
)
```

你还可以使用不同的触发器和策略来自定义 Loguru 的日志轮转和保留规则：

```python
logger.add("logs/file_1.log", rotation="500 MB")
logger.add("logs/file_2.log", rotation="12:00")
logger.add("logs/file_3.log", rotation="1 week")

logger.add("logs/file_X.log", retention="10 days")

logger.add("logs/file_Y.log", compression="zip")
```

第 1 行

如果文件超过 500 MB 则自动轮转

第 2 行

每天中午创建一个新的日志文件

第 3 行

每周轮转一次

第 5 行

保留日志 10 天，然后删除旧日志

第 7 行

压缩轮转后的日志以节省空间

### 9.3.7 按内容过滤日志

过滤日志消息可以帮助你只捕获你关心的信息，例如包含特定关键字或值的消息。以下是使用 `logging` 和 Loguru 实现此功能的方法：

#### 9.3.7.1 使用 logging

要使用内置的 `logging` 模块根据自定义内容过滤日志消息，你需要定义并附加一个自定义的 `Filter` 类到日志记录器：

```python
import logging

logging.basicConfig(
    filename="hello.log", level=logging.INFO,
    format="%(asctime)s | %(levelname)s | "
    "%(module)s:%(funcName)s:%(lineno)d - %(message)s",
)
```

示例 9.3: main.py

```python
class CustomFilter(logging.Filter):
    def filter(self, record):
        return "Hello" in record.msg

##### 获取根日志记录器并添加自定义过滤器
logger = logging.getLogger()
logger.addFilter(CustomFilter())

def main():
    logger.info("Hello World")
    logger.info("Bye World")

if __name__ == "__main__":
    main()
```

示例 9.4: main.py (续)

```
2025-07-08 16:01:08,230 | INFO | main:main:22 - Hello World
```

#### 9.3.7.2 使用 Loguru

使用 Loguru，过滤日志消息非常简单：只需将一个 `filter` 函数传递给 `add()` 方法，无需定义单独的过滤器类。

```python
from loguru import logger

logger.remove()
logger.add(
    "hello.log",
    filter=lambda record: "Hello" in record["message"],
)
```

示例 9.5: main.py

```
2025-05-03 15:12:00.180 | INFO     | __main__:main:8 - Hello World
```

### 9.3.8 更好的异常日志记录

当异常发生时，日志记录不仅可以帮助你了解出了什么问题，还能告诉你问题发生的位置和原因。以下是传统日志记录与 Loguru 在捕获异常详细信息方面的比较：

#### 9.3.8.1 使用 logging

要使用内置的 `logging` 模块捕获和记录异常，你通常将代码包装在 try-except 块中，并调用 `logging.exception()` 来捕获回溯信息：

```python
import logging

def divide(a, b):
    return a / b

def main():
    try:
        divide(1, 0)
    except ZeroDivisionError:
        logging.exception("Division by zero")

main()
```

示例 9.6: main.py

这个回溯信息没有显示 `a` 和 `b` 的值，让你不得不猜测是什么输入触发了错误。

```
Traceback (most recent call last):
  File ".../main.py", line 16, in nested
    division(1, c)
  File ".../main.py", line 11, in division
    return a / b
           ~~^~~
ZeroDivisionError: division by zero
```

#### 9.3.8.2 使用 Loguru

Loguru 通过捕获完整的堆栈跟踪和每一层的局部变量状态来改进调试体验。

```python
from loguru import logger

def division(a, b):
    return a / b
```

示例 9.7: main.py

```python
def nested(c):
    try:
        division(1, c)
    except ZeroDivisionError:
        logger.exception("ZeroDivisionError")

if __name__ == "__main__":
    nested(0)
```

示例 9.8: main.py (续)

在回溯信息中，Loguru 显示 `a` 是 1，`b` 是 0，这立即清楚地表明了是什么输入导致了失败。

```
> File ".../main.py", line 14, in <module>
    nested(0)
    └ <function nested at 0x106492520>

  File ".../main.py", line 10, in nested
    division(1, c)
    │           └ 0
    └ <function division at 0x105051800>

  File ".../main.py", line 5, in division
    return a / b
           │   └ 0
           └ 1

ZeroDivisionError: division by zero
```

你也可以通过简单地添加 `@logger.catch` 装饰器，在任何函数中捕获并显示完整的回溯信息。

```python
from loguru import logger

def divide(a, b):
    return a / b

@logger.catch
def main():
    divide(1, 0)

main()
```

示例 9.9: main.py



```
> 文件 ".../main.py"，第 14 行，在 <module> 中
    nested(0)
    └ <function nested at 0x100a5df80>

  文件 ".../main.py"，第 10 行，在 nested 中
    division(1, c)
    │           └ 0
    └ <function division at 0x1003b5b20>

  文件 ".../main.py"，第 5 行，在 division 中
    return a / b
           │   └ 0
           └ 1

ZeroDivisionError: division by zero
```

### 9.3.9 使用颜色的美观日志

#### 9.3.9.1 使用 logging

传统的 `logging` 模块开箱即用时不支持颜色格式化。你需要安装并配置像 `colorlog` 这样的第三方库来手动定义彩色输出格式。

```python
import logging
from colorlog import ColoredFormatter

formatter = ColoredFormatter(
    "%(log_color)s%(asctime)s | %(levelname)s | %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
    log_colors={
        'DEBUG':    'cyan',
        'INFO':     'green',
        'WARNING':  'yellow',
        'ERROR':    'red',
        'CRITICAL': 'bold_red',
    }
)

handler = logging.StreamHandler()
handler.setFormatter(formatter)

logger = logging.getLogger(__name__)
logger.addHandler(handler)
logger.setLevel(logging.DEBUG)

logger.info("Colorized info message")
```

#### 9.3.9.2 使用 Loguru

默认情况下，Loguru 在终端中输出带有彩色格式的日志。你也可以使用 `colorize` 选项和 `{level.color}` 格式化标记来自定义每个日志级别的颜色：

```python
from loguru import logger
import sys

logger.remove()
logger.add(
    sys.stdout,
    colorize=True,
    format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | "
           "<level>{level}</level> | <cyan>{message}</cyan>",
)

if __name__ == "__main__":
    logger.debug("This is a debug message")
    logger.info("This is an info message")
    logger.warning("This is a warning message")
    logger.error("This is an error message")
```

![](img/file22.svg)

以下是你可以用于格式字符串的可用颜色和样式标签的快速参考：

| 颜色 | 缩写 | 样式 | 缩写 |
| --- | --- | --- | --- |
| 黑色 | k | 粗体 | b |
| 蓝色 | e | 暗淡 | d |
| 青色 | c | 普通 | n |
| 绿色 | g | 斜体 | i |
| 品红色 | m | 下划线 | u |
| 红色 | r | 删除线 | s |
| 白色 | w |  |  |
| 黄色 | y |  |  |

你也可以通过嵌套标签在格式字符串中组合颜色和样式。例如：`<red><bold>{message}</bold></red>` 将以粗体红色文本显示消息。

## 9.4 异常处理的最佳实践

### 9.4.1 使用特定的异常

避免使用像 `Exception` 这样的通用异常，因为它们没有指明具体出了什么问题，这会使调试和错误处理变得更加困难。

在下面的示例中，通用异常掩盖了错误是源于文件缺失还是数据为空。

```python
import pandas as pd
import numpy as np

def process_sales_data(filepath: str) -> pd.DataFrame:
    try:
        df = pd.read_csv(filepath)
        total_sales = df['sales'].sum()
        daily_average = df.groupby('date')['sales'].mean()
        return df
    except Exception as e:
        print(f"Error processing data: {e}")

if __name__ == "__main__":
    result = process_sales_data("data/sales_data.csv")
```

```
Error processing data: 'sales'
```

使用特定的异常而不是通用的异常，以获得更清晰的错误信息。下面的代码捕获了特定的异常（`FileNotFoundError`、`EmptyDataError`、`KeyError`）并提供了信息丰富的消息，仅将通用的 `Exception` 处理程序用作后备。

```python
def process_sales_data(filepath: str) -> pd.DataFrame:
    try:
        df = pd.read_csv(filepath)
        total_sales = df["sales"].sum()
        return df
    except FileNotFoundError:
        logging.error(f"File '{filepath}' not found")
    except pd.errors.EmptyDataError:
        logging.error(f"File '{filepath}' is empty")
    except KeyError:
        logging.error(f"Column 'sales' not found")
    except Exception as e:
        logging.error(f"Unexpected error: {e}")

if __name__ == "__main__":
    result = process_sales_data("data/sales_data.csv")
```

```
2025-07-29 15:42:16,410 - ERROR - Column 'sales' not found
```

### 9.4.2 在 try 块之外使用 else

避免在同一个块中混合可能失败的操作和保证能成功的操作。

下面的代码在 `try` 块中混合了可能失败的操作（`sum(nums)`）和保证能成功的操作（除法和打印），这使得识别潜在的 `TypeError` 的来源变得更加困难。

```python
nums = [1, 2, "3"]
try:
    sum_nums = sum(nums)
    mean_nums = sum_nums / len(nums)
    print(f"The mean of the numbers is {mean_nums}.")
except TypeError as e:
    raise TypeError("Items in the list must be numbers") from e
```

```
TypeError
      2 try:
----> 3     sum_nums = sum(nums)
      4     mean_nums = sum_nums / len(nums)

TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

相反，使用 `else` 子句将可能失败的操作与保证能成功的操作分开。这种方法：

*   使识别 `TypeError` 的来源更容易
*   如果求和操作失败，则防止计算平均值
*   创建更清晰、更易于维护的代码结构

```python
nums = [1, 2, "3"]
try:
    sum_nums = sum(nums)
except TypeError as e:
    raise TypeError("Items in the list must be numbers") from e
else:
    mean_nums = sum_nums / len(nums)
    print(f"The mean of the numbers is {mean_nums}.")
```

```
TypeError
      2 try:
----> 3     sum_nums = sum(nums)
      4 except TypeError as e:

TypeError: unsupported operand type(s) for +: 'int' and 'str'
```

## 9.5 关键要点

1.  日志记录 vs print：
    *   日志记录提供带有严重性级别的结构化、带时间戳的输出
    *   日志可以保存到文件并按级别进行过滤
    *   日志记录包含元数据，如模块名、函数和行号

2.  Loguru 的优势：
    *   开箱即用，提供美观、彩色的输出
    *   与传统日志记录相比，语法更简单
    *   更好的异常跟踪，包含变量值
    *   易于配置文件轮转和保留
    *   内置支持过滤和格式化

3.  异常处理最佳实践：
    *   使用特定的异常，而不是捕获所有异常
    *   使用 `else` 子句将容易出错的代码与安全操作分开。

# 10 数据验证

## 10.1 什么是数据验证？

数据验证是确保数据在处理之前符合指定的标准、格式规则和质量标准的过程。数据验证有助于维护数据完整性，并防止下游操作中的错误。

## 10.2 为什么数据验证至关重要？

### 10.2.1 验证数据模式

模式验证在处理开始之前识别数据类型不匹配和缺失字段，确保你的管道接收到格式正确的数据。

考虑这样一种场景：你有一个包含“age”列的数据集，该列预期为整数，但某些值存储为字符串：

```python
import pandas as pd
import numpy as np

##### Create sample data with mixed age types
df = pd.DataFrame(
    {
        "customer_id": [1, 2, 3, 4, 5],
        "age": [25, "30", 35, "40", 45], # Some values are strings
        "transaction_amount": [100.00, 50.00, 75.00, 125.00, 200.00],
    }
)

print(df)
try:
    young_customers = df[df["age"] < 35]
except TypeError as e:
    print("TypeError:", e)
```

```
 customer_id age  transaction_amount
0            1  25               100.0
1            2  30                50.0
2            3  35                75.0
3            4  40               125.0
4            5  45               200.0
TypeError: '<' not supported between instances of 'str' and 'int'
```

通过模式验证，我们可以确认“age”列包含整数。非整数值会将数据标记为无效，需要进行调查（图 10.1）。

![](img/file23.png)

图 10.1：数据模式验证



### 10.2.2 确保一致的数据关系

跨列验证可以捕获计算错误和数据不一致，防止错误的分析和不正确的业务决策。

考虑一个跟踪员工薪资和奖金的数据集，其中存在计算错误：

*   员工`E002`的`total_compensation`显示为 72000

*   正确的值应为 72500（65000 薪资 + 7500 奖金）

| employee_id | salary | bonus | total_compensation |
| --- | --- | --- | --- |
| E001 | 50000 | 5000 | 55000 |
| E002 | 65000 | 7500 | 72000 |
| E003 | 45000 | 4000 | 49000 |

通过模式验证，我们可以检查每位员工的`salary`和`bonus`列之和是否等于`total_compensation`（图 10.2）。不匹配的计算会将数据标记为无效，需要调查。

![](img/file24.png)

图 10.2：数据一致性关系验证

### 10.2.3 检测异常值

在数据中建立基线模式和范围有助于识别可能表明数据质量问题或有趣见解的异常。数据异常值并不总是错误的，但你需要排除这种可能性。

考虑分析具有异常消费模式的客户交易数据。图 10.3 显示了可疑交易（粉色星号），其金额显著高于正常交易（蓝色圆圈）。

![](img/file25.png)

图 10.3：显示正常和可疑交易的交易分布

通过模式验证，我们可以建立规则，将超出 40-160 美元范围的交易金额标记为需要手动调查的异常值（图 10.4）。

![](img/file26.png)

图 10.4：数据分布验证

### 10.2.4 验证数据新鲜度

在数据科学项目中使用过时的数据会导致严重问题：

*   不准确的见解和预测无法反映当前现实

*   基于过时信息的有缺陷的业务决策

*   由于在过时的模式上训练而导致的模型性能不佳

*   分析无关的历史数据浪费时间和资源

数据新鲜度验证通过确保你使用当前、相关的信息来防止这些问题。

考虑这个例子：一个基于 2019 年交易数据构建的推荐系统在购物模式因 COVID-19 等事件而转变时失败。图 10.5 展示了疫情期间在线购物激增（粉色线）如何超过了疫情前的预测（蓝色虚线）。

![](img/file27.png)

图 10.5：COVID-19 期间实际与预测的在线购物趋势

通过模式验证，我们可以建立规则，将 2022 年之前的交易数据标记为过时，需要进一步调查（图 10.6）。

![](img/file28.png)

图 10.6：数据新鲜度验证

### 10.2.5 检测缺失值

缺失值验证可以及早发现数据缺口，确保你的分析和模型使用完整、可靠的数据以获得准确的见解。

考虑某些产品类别或地区销售数据存在缺失值的情况。如图 10.7 所示，缺失值（带有“Missing Data”标签的蓝色条形）在区域分析中造成缺口，可能导致错误的业务决策。

![](img/file29.png)

图 10.7：突出显示缺失值的区域销售数据

通过模式验证，我们可以建立规则，将具有缺失值的销售数据标记为无效，需要进一步调查（图 10.8）。

![](img/file30.png)

图 10.8：数据缺失值验证

### 10.2.6 验证数据唯一性

数据唯一性验证确保你的分析和模型基于干净、非冗余的信息，帮助你得出准确的见解并做出明智的决策。

考虑一个包含 10,000 条记录的客户数据库，其中有 800 条重复条目，只剩下 9,200 个唯一客户。如图 10.9 所示，重复项对指标有显著影响：

*   有重复项：10,000 条总记录中有 1,500 个流失客户 = 15%流失率

*   无重复项：9,200 个唯一客户中有 1,500 个流失客户 = 16.3%流失率

![](img/file31.png)

图 10.9：有无重复项的客户分布比较

通过模式验证，我们可以建立规则，将具有重复项的客户数据标记为无效，需要进一步调查（图 10.10）。

![](img/file32.png)

图 10.10：数据唯一性验证

### 10.2.7 验证数据量

数据量验证确保你有足够的信息来开发可靠的预测模型并做出明智的决策。

考虑基于历史数据预测未来的市场趋势。如图 10.11 所示，小型数据集（粉色点）产生的预测模型（粉色虚线）无法捕捉底层模式（黑色线）。较大数据集（蓝色点）生成的预测（蓝色实线）紧密遵循真实的市场趋势。

![](img/file33.png)

图 10.11：小型和大型数据集的市场趋势预测比较

通过模式验证，我们可以建立规则，将少于 1000 行的历史数据标记为无效，需要进一步调查（图 10.12）。

![](img/file34.png)

图 10.12：数据量验证

## 10.3 使用 Pandera 轻松进行数据验证

既然我们已经讨论了数据验证的重要性，让我们深入了解如何使用 Pandera 有效地验证你的数据。

[Pandera](https://pandera.readthedocs.io/) 是一个开源数据验证库，提供了一种简单且富有表现力的方式来定义数据验证规则。Pandera 支持多种数据格式，包括 CSV、JSON 和 SQL，并且可以轻松集成到你的数据管道中。

要安装 Pandera，请输入：

```
pip install pandera
```

### 10.3.1 基本构建块

要了解 Pandera 的工作原理，让我们从创建一个银行数据集开始：

```python
import pandas as pd

##### Create sample data with mixed age types
df = pd.DataFrame(
    {
        "customer_id": [1, 2, 3, 4, 5],
        "age": [25, 30, 35, 40, 45],
        "transaction_amount": [100.0, 50.0, 75.0, 125.0, 200.0],
    }
)
```

我们希望确保满足以下条件：

*   `customer_id`是整数，大于 1，并且是唯一的。

*   `age`是整数，大于 0 且小于 120。

*   `transaction_amount`是浮点数且大于 0。

为了根据这些条件验证数据，我们需要使用 Pandera 定义一个模式。以下是 Pandera 提供的用于模式定义的三个主要类：

*   `DataFrameSchema`定义了 Pandas DataFrame 的结构和约束。

*   `Column`表示 DataFrame 中的单个列。`Column`用于定义列的属性和约束，例如其数据类型、允许的值以及与其他列的关系。

*   `Check`表示列或 DataFrame 的单个约束或验证规则。

这是一个例子：

```python
import pandera.pandas as pa

##### Define the schema
schema = pa.DataFrameSchema(
    {
        "customer_id": pa.Column(
            int, checks=pa.Check.ge(1), unique=True
        ),
        "age": pa.Column(
            int, checks=pa.Check.between(0, 120)
        ),
        "transaction_amount": pa.Column(
            float, checks=pa.Check.ge(0)
        ),
    }
)
##### Validate the DataFrame
validated_df = schema.validate(df)
print(validated_df)
```

第 9 行

检查`customer_id`是否为整数，大于或等于 1，并且是唯一的。

第 12 行



检查 `age` 是否为整数，且大于 0 小于 120。

第 15 行

检查 `transaction_amount` 是否为浮点数且大于 0。

第 19 行

根据此模式验证 DataFrame `df`。

如果所有验证都通过，`DataFrameSchema` 对象将返回已验证的 DataFrame。

如果任何条件不满足，Pandera 将引发 `SchemaError`。

```
##### 验证失败示例
invalid_df = pd.DataFrame(
    {
        "customer_id": [1, 2, 2, 4, 5],  # 重复的 ID
        "age": [25, 150, -5, 40, 45],  # 无效的年龄
        "transaction_amount": [100.00, 50.00, 75.00, 125.00, 200.00],
    }
)

##### 这将引发 SchemaError
try:
    schema.validate(invalid_df)
except pa.errors.SchemaError as err:
    print('SchemaError:', err)
```

```
SchemaError: series 'customer_id' contains duplicate values:
1    2
2    2
Name: customer_id, dtype: int64
```

### 10.3.2 检查

`Check` 对象接受一个函数作为必需参数，该函数应接收一个 `pa.Series` 输入，并输出一个 `boolean` 或布尔值的 `Series`。要使检查通过，布尔系列中的所有元素都必须评估为 `True`。

以下代码展示了如何创建一个验证偶数的 `Check`：

```
check_is_even = pa.Check(lambda s: s % 2 == 0)

schema = pa.DataFrameSchema(
    {"column1": pa.Column(int, check_is_even)}
)
schema.validate(pd.DataFrame({"column1": [2, 4, 6, 8]}))
```

|  | column1 |

| --- | --- |

| 0 | 2 |

| 1 | 4 |

| 2 | 6 |

| 3 | 8 |

图 10.13 展示了 `Check` 函数如何评估每个值并确定通过/失败状态。

![](img/file35.png)

图 10.13：数据验证检查示例

#### 10.3.2.1 内置检查

Pandera 提供了多种内置检查，使数据检查更加便捷。让我们创建一个包含一些内置检查的模式：

```
from datetime import datetime

customer_schema = pa.DataFrameSchema(
    {
        "customer_id": pa.Column(
            str, checks=pa.Check.str_length(min_value=5)
        ),
        "email": pa.Column(str, checks=pa.Check.str_contains("@")),
        "signup_date": pa.Column(
            datetime, checks=pa.Check.le(datetime.now())
        ),  # 日期不在未来
    }
)
```

使用 `validate` 方法根据模式验证数据：

```
customer = pd.DataFrame(
    {
        "customer_id": ["CUST01", "CUST02", "CUST03"],
        "email": ["john@mail.com", "jane@mail.com", "bob@mail.com"],
        "signup_date": ["2023-01-01", "2023-02-15", "2023-03-30"],
    }
)
customer["signup_date"] = pd.to_datetime(customer["signup_date"])

##### 验证数据
validated_df = customer_schema.validate(customer)
print("验证通过！")
print(validated_df)
```

```
验证通过！
  customer_id          email signup_date
0      CUST01  john@mail.com  2023-01-01
1      CUST02  jane@mail.com  2023-02-15
2      CUST03   bob@mail.com  2023-03-30
```

有关内置检查的完整列表，请参阅 [`Check`](https://pandera.readthedocs.io/en/stable/reference/generated/pandera.api.checks.Check.html#pandera.api.checks.Check) API 参考。

#### 10.3.2.2 列检查分组

列检查支持按不同列进行分组，以便您可以对目标列的子集进行断言。

在以下示例中，`groupby="store"` 参数按门店位置对利润数据进行分组，然后比较 CA 和 NY 门店的平均值。

```
##### 创建示例销售数据
df = pd.DataFrame(
    {
        "store": ["NY", "CA", "NY", "CA"],
        "profit": [200.0, 300.0, 300.0, 400.0],
    }
)

##### 定义使用 groupby 进行宽检查的模式
schema = pa.DataFrameSchema(
    {
        "store": pa.Column(str),
        "profit": pa.Column(
            float,
            # 检查 CA 门店的平均利润是否高于 NY 门店
            pa.Check(
                lambda g: g["CA"].mean() > g["NY"].mean(),
                groupby="store",
            ),
        ),
    }
)

##### 验证 DataFrame
validated_df = schema.validate(df)
print("验证通过！")
```

```
验证通过！
```

图 10.14 说明了此示例。

![](img/file36.png)

图 10.14：数据验证分组验证

#### 10.3.2.3 宽检查

Pandera 还支持使用 `DataFrameSchema` 级别的 `checks` 参数来验证列之间的关系。

在以下示例中，宽检查应用逐行计算来验证整个 DataFrame 的利润公式。

```
##### 创建示例销售数据
df = pd.DataFrame({
    "revenue": [1000.0, 1500.0, 1200.0],
    "expenses": [800.0, 1200.0, 900.0],
    "profit": [200.0, 300.0, 300.0],
})

##### 定义带有宽检查的模式
schema = pa.DataFrameSchema(
    columns={
        "revenue": pa.Column(float),
        "expenses": pa.Column(float),
        "profit": pa.Column(float),
    },
    checks=pa.Check(
        lambda df: df["profit"] == df["revenue"] - df["expenses"]
    ),
)

validated_df = schema.validate(df)
print("验证通过！")
```

```
验证通过！
```

### 10.3.3 验证装饰器

#### 10.3.3.1 检查输入

要在调用函数之前验证函数的输入，请使用 `check_input` 装饰器。让我们为 `calculate_grade` 函数的输入创建一个模式：

```
from pandera import check_input

input_schema = pa.DataFrameSchema(
    {
        "name": pa.Column(str),
        "age": pa.Column(int, pa.Check.between(0, 120)),
        "score": pa.Column(float, pa.Check.between(0, 100)),
    }
)

@check_input(input_schema)
def calculate_grade(data: pd.DataFrame):
    data["grade"] = pd.cut(
        data["score"],
        bins=[0, 70, 80, 90, 100],
        labels=["F", "C", "B", "A"],
        include_lowest=True,
    )
    return data
```

如果输入数据符合模式，函数将返回添加了 `grade` 列的数据：

```
df = pd.DataFrame(
    {
        "name": ["John", "Jane", "Bob"],
        "age": [25, 30, 35],
        "score": [95.5, 88.3, 92.7],
    }
)
result = calculate_grade(df)
print(result)
```

```
 name  age  score grade
0  John   25   95.5     A
1  Jane   30   88.3     B
2   Bob   35   92.7     A
```

如果输入数据不符合模式，将引发错误，阻止函数使用无效数据执行。

```
invalid_df = pd.DataFrame(
    {
        "name": ["John", "Jane", "Bob"],
        "age": [25, 30, 35],
        "score": [95.5, 88.3, 120.0],
    }
)

try:
    result = calculate_grade(invalid_df)
except pa.errors.SchemaError as err:
    print("SchemaError:", err)
```

```
SchemaError: error in check_input decorator of function
'calculate_grade': Column 'score' failed element-wise
validator number 0: in_range(0, 100) failure cases: 120.0
```

#### 10.3.3.2 检查输出

要验证函数的输出，请使用 `check_output` 装饰器。让我们为 `calculate_grade` 函数创建一个输出模式：

```
from pandera import check_output

output_schema = pa.DataFrameSchema(
    {
        "name": pa.Column(str),
        "age": pa.Column(int, pa.Check.between(0, 120)),
        "score": pa.Column(float, pa.Check.between(0, 100)),
        "grade": pa.Column(
            str, pa.Check(lambda x: x.isin(["A", "B", "C", "F"]))
        ),
    }
)

@check_input(input_schema)
@check_output(output_schema)
def calculate_grade(data: pd.DataFrame):
    data["grade"] = pd.cut(
        data["score"],
        bins=[0, 70, 80, 90, 100],
        labels=["F", "C", "B", "A"],
        include_lowest=True,
    )
    return data
```

如果输出数据不符合模式，将引发错误：



```
@check_output(output_schema)
def calculate_grade(data: pd.DataFrame):
    data["grade"] = pd.cut(
        data["score"],
        bins=[0, 70, 80, 90, 100],
        labels=["F", "C", "B", "X"],
        include_lowest=True,
    )
    return data

df = pd.DataFrame(
    {
        "name": ["John", "Jane", "Bob"],
        "age": [25, 30, 35],
        "score": [95.5, 88.3, 92.7],
    }
)

try:
    result = calculate_grade(df)
except pa.errors.SchemaError as err:
    print("SchemaError:", err)
```

```
SchemaError: error in check_output decorator of function
'calculate_grade':
Column 'grade' failed element-wise validator number 0:
<Check <lambda>> failure cases: X, X
```

#### 10.3.3.3 同时检查输入和输出

要同时检查输入和输出，请使用 Pandera 中的 `check_io` 装饰器。让我们为 `calculate_grade` 函数的输入和输出创建一个模式：

```
from pandera import check_io

@check_io(data=input_schema, out=output_schema)
def calculate_grade(data: pd.DataFrame):
    data["grade"] = pd.cut(
        data["score"],
        bins=[0, 70, 80, 90, 100],
        labels=["F", "C", "B", "A"],
        include_lowest=True,
    )
    return data
```

如果输入和输出数据符合模式，函数将返回添加了 `grade` 列的数据：

```
df = pd.DataFrame(
    {
        "name": ["John", "Jane", "Bob"],
        "age": [25, 30, 35],
        "score": [95.5, 88.3, 92.7],
    }
)
result = calculate_grade(df)
print(result)
```

```
 name  age  score grade
0  John   25   95.5     A
1  Jane   30   88.3     B
2   Bob   35   92.7     A
```

如果输入或输出不符合各自的模式，Pandera 将引发错误：

```
invalid_df = pd.DataFrame(
    {
        "name": ["John", "Jane", "Bob"],
        "age": [25, 30, 35],
        "score": [95.5, 88.3, 120],
    }
)

try:
    result = calculate_grade(invalid_df)
except pa.errors.SchemaError as err:
    print("SchemaError:", err)
```

```
SchemaError: Column 'score' failed element-wise validator number 0:
in_range(0, 100) failure cases: 120.0
```

### 10.3.4 列验证的其他参数

#### 10.3.4.1 处理空值

Pandera 默认对空值引发错误。使用 `nullable=True` 允许列中存在缺失值。

在以下示例中，设置 `nullable=True` 允许模式接受 `name` 和 `age` 列中的缺失值。

```
schema = pa.DataFrameSchema(
    {
        "id": pa.Column(int),  # 不允许空值
        "name": pa.Column(str, nullable=True),  # 允许空值
        "age": pa.Column(float, nullable=True),  # 允许空值
    }
)

df = pd.DataFrame(
    {
        "id": [1, 2, 3],
        "name": ["John", None, "Mary"],
        "age": [25.0, 30.0, None],
    }
)

validated_df = schema.validate(df)
print("验证通过！")
```

```
验证通过！
```

#### 10.3.4.2 处理重复值

Pandera 默认允许重复值。使用 `unique=True` 拒绝列中的重复值。

在以下示例中，设置 `unique=True` 会导致当 `id` 列包含重复值时，Pandera 引发 `SchemaError`。

```
##### 定义具有唯一约束的模式
schema = pa.DataFrameSchema(
    {
        "id": pa.Column(int, unique=True),  # 必须唯一
        "name": pa.Column(str),  # 允许重复
    }
)

df = pd.DataFrame(
    {"id": [1, 1, 2], "name": ["John", "Jane", "Mary"]}
)

try:
    validated_df = schema.validate(df)
except pa.errors.SchemaError as e:
    print("SchemaError:", e)
```

```
SchemaError: series 'id' contains duplicate values:
0    1
1    1
Name: id, dtype: int64
```

##### 10.3.4.2.1 必需列

Pandera 默认要求所有模式列都存在。使用 `required=False` 使列成为可选的。

在以下示例中，设置 `required=False` 允许即使缺少 `age` 列，模式也能成功验证。

```
##### 定义具有必需列的模式
schema = pa.DataFrameSchema(
    {
        "id": pa.Column(int),  # 必需列
        "name": pa.Column(str),  # 必需列
        "age": pa.Column(int, required=False),  # 可选列
    }
)

df = pd.DataFrame(
    {"id": [1, 2, 3], "name": ["John", "Jane", "Mary"]}
)

validated_df = schema.validate(df)
print("验证通过！")
```

```
验证通过！
```

#### 10.3.4.3 转换数据类型

Pandera 默认禁用类型转换。使用 `coerce=True` 自动转换列数据类型，如果转换失败则引发错误。

在以下示例中，由于无法将 `id` 列从字符串强制转换为整数，Pandera 引发错误。

```
schema = pa.DataFrameSchema(
    {
        "id": pa.Column(int, coerce=True),
        "price": pa.Column(float, coerce=True),
    }
)

df = pd.DataFrame(
    {
        "id": ["12.34", "2", "3"],  # 将无法强制转换为 int
        "price": ["10.99", "20.50", "15.75"],
    }
)

try:
    validated_df = schema.validate(df)
except pa.errors.SchemaError as e:
    print("SchemaError:", e)
```

```
SchemaError: Error while coercing 'id' to type int64: 
Could not coerce <class 'pandas.core.series.Series'> into type int64:
   index failure_case
0      0        12.34
```

#### 10.3.4.4 匹配模式

要验证具有共享模式的多个列，请设置 `regex=True`，而不是单独定义每个列。

在以下示例中，`regex=True` 将相同的验证规则应用于所有匹配 `score_.*` 模式的列。

```
##### 使用正则表达式匹配列模式定义模式
schema = pa.DataFrameSchema({
    # 匹配任何以 'score_' 开头的列
    'score_.*': pa.Column(float, regex=True, nullable=True),
    # 不使用正则表达式的常规列
    'student_id': pa.Column(int),
    'name': pa.Column(str)
})

df = pd.DataFrame({
    'student_id': [1, 2, 3],
    'name': ['John', 'Mary', 'Bob'],
    'score_math': [85.5, 90.0, None],
    'score_science': [88.0, None, 92.5],
    'score_history': [78.5, 88.5, 95.0],
})

validated_df = schema.validate(df)
print("验证通过！")
```

```
验证通过！
```

### 10.3.5 模式模型

Pandera 还支持使用类似于 Pydantic 模型的语法创建模型。

为了演示如何创建 `DataFrameModel`，让我们考虑以下使用 `DataFrameSchema` 的模式：

```
##### 使用 DataFrameSchema 定义模式
customer_schema = pa.DataFrameSchema(
    {
        "customer_id": pa.Column(
            str,
            checks=pa.Check.str_length(
                min_value=5, max_value=10
            ),
        ),
        "email": pa.Column(
            str, checks=pa.Check.str_contains("@")
        ),
        "signup_date": pa.Column(
            str,
            checks=pa.Check(
                lambda s: pd.to_datetime(s) <= pd.Timestamp.now()
            ),
        ),
    }
)
```

使用三个关键更改将此模式转换为 `DataFrameModel`：

*   应用 `Series[str]` 类型注解代替 `Column(str)`

*   应用 `@pa.check` 装饰器代替 lambda 函数

*   在可重用的类结构中组织验证逻辑

`DataFrameModel` 方法提供 IDE 支持、静态类型检查和显式验证逻辑。

```
from pandera.typing import Series

class CustomerSchema(pa.DataFrameModel):
    customer_id: Series[str] = pa.Field(
        str_length={"min_value": 5, "max_value": 10}
    )
    email: Series[str] = pa.Field(str_contains="@")
    signup_date: Series[str]

    @pa.check("signup_date")
    def check_date_not_in_future(
        cls, signup_date: Series[str]
    ) -> Series[bool]:
        return pd.to_datetime(signup_date) < pd.Timestamp.now()
```

使用 `DataFrameModel` 根据模式验证数据与使用 `DataFrameSchema` 类似：



##### 示例数据
```python
customer_data = pd.DataFrame(
    {
        "customer_id": ["CUST01", "CUST02"],
        "email": ["john@mail.com", "jane@mail.com"],
        "signup_date": ["2023-01-01", "2023-02-15"],
    }
)

##### 验证数据
validated_df = customer_schema.validate(customer_data)
print("验证通过！")
```

```
验证通过！
```

你也可以使用 `DataFrameModel` 配合 `@pa.check_types` 装饰器，根据函数签名中定义的模式来验证函数的输入和输出。

例如，你可以为函数的输入和输出设置模式。

```python
from pandera.typing import Series, DataFrame
import hashlib

class CustomerSchema(pa.DataFrameModel):
    customer_id: Series[str] = pa.Field(
        str_length={"min_value": 5, "max_value": 10}
    )
    email: Series[str] = pa.Field(str_contains="@")

class AnonymizedCustomerSchema(pa.DataFrameModel):
    customer_id: Series[str] = pa.Field(
        str_length={"min_value": 5, "max_value": 10}
    )
    anonymized_email: Series[str] = pa.Field(
        str_length={"min_value": 32, "max_value": 32}
    )
```

或者使用该模式来验证函数的输入和输出。

```python
@pa.check_types
def anonymize_customer_data(
    df: DataFrame[CustomerSchema],
) -> DataFrame[AnonymizedCustomerSchema]:
    """
    返回一个包含哈希化电子邮件的 DataFrame，以保护数据隐私
    """
    df = df.copy()

    # 对电子邮件地址进行哈希处理
    df["anonymized_email"] = df["email"].apply(
        lambda x: hashlib.md5(x.encode()).hexdigest()
    )

    # 删除原始电子邮件列
    df = df.drop("email", axis=1)

    return df
```

### 10.3.6 从 YAML 文件导出和加载

#### 10.3.6.1 导出到 YAML

Pandera 可以将 Python 模式导出为 YAML 格式。这使得与不使用 Python 的团队成员共享验证要求成为可能。

以下示例使用 `to_yaml()` 方法将模式导出为 YAML：

```python
from pathlib import Path

##### 定义模式
schema = pa.DataFrameSchema(
    {
        "customer_id": pa.Column(
            int, checks=pa.Check.ge(1), unique=True
        )
    }
)

##### 获取一个 YAML 对象
yaml_schema = schema.to_yaml()

##### 保存到文件
f = Path("data/schema.yml")
f.touch()
f.write_text(yaml_schema)
```

生成的 `schema.yml` 文件将具有以下结构：

```yaml
##### schema.yml
schema_type: dataframe
version: 0.17.2
columns:
  customer_id:
    title: null
    description: null
    dtype: int64
    nullable: false
    checks:
      ge: 1
    unique: true
    coerce: false
    required: true
    regex: false
checks: null
index: null
```

#### 10.3.6.2 从 YAML 加载

使用 `pa.io.from_yaml(yaml_schema)` 将模式从 YAML 文件加载到你的 Python 代码中。

```python
from pathlib import Path

f = Path("data/schema.yml")

with f.open() as file:
    yaml_schema = file.read()

schema = pa.io.from_yaml(yaml_schema)
```

## 10.4 数据验证的最佳实践

### 10.4.1 在入口点验证数据

在入口点验证数据可以防止计算资源的浪费，并就数据质量问题提供即时反馈。

在以下示例中，数据类型错误在计算过程中才被发现，此时处理已经开始。

```python
def analyze_sales_data(sales_df: pd.DataFrame) -> dict:
    # 问题仅在处理过程中被发现
    revenue = sales_df["price"] * sales_df["quantity"]

    return {
        "total_revenue": revenue.sum(),
        "max_sale": sales_df["quantity"].max(),
    }

if __name__ == "__main__":
    # 包含问题的数据
    data = pd.DataFrame(
        {
            "price": [50, 100, "invalid", 75],
            "quantity": [5, 3, 2, "error"],
        }
    )
    try:
        results = analyze_sales_data(data)
        print(results)
    except Exception as e:
        print(f"分析过程中出错: {e}")
```

```
分析过程中出错: unsupported operand type(s) for +: 'int' and 'str'
```

相反，应在数据进入系统时立即使用模式验证进行验证，在任何处理开始之前。以下是一个示例：

```python
##### 为销售 DataFrame 定义模式
sales_schema = pa.DataFrameSchema(
    {
        "price": pa.Column(float, checks=[pa.Check.ge(0)]),
        "quantity": pa.Column(int, checks=[pa.Check.ge(0)]),
    }
)

@check_input(sales_schema)
def analyze_sales_data(sales_df: pd.DataFrame) -> dict:
    revenue = sales_df["price"] * sales_df["quantity"]

    return {
        "total_revenue": revenue.sum(),
        "max_sale": sales_df["quantity"].max(),
    }
```

使用包含混合数据类型的 DataFrame 运行 `analyze_sales_data` 函数：

```python
data = pd.DataFrame(
    {
        "price": [50, 100, "invalid", 75],
        "quantity": [5, 3, 2, "error"],
    }
)
try:
    results = analyze_sales_data(data)
    print(results)
except pa.errors.SchemaError as e:
    print("SchemaError:", e)
```

验证装饰器会阻止处理并立即报告类型不匹配。

```
SchemaError: error in check_input decorator of function 'analyze_sales_data': 
expected series 'price' to have type float64, got object
```

### 10.4.2 仅验证关键列

避免验证大型数据集中的每一列。将验证重点放在直接影响分析的关键列上，以减少处理开销。

在以下代码中，我们仅为计算中使用的 `amount` 和 `store` 列创建模式：

```python
##### 仅验证计算中使用的列
schema = pa.DataFrameSchema(
    {
        "amount": pa.Column(float, checks=pa.Check.gt(0)),
        "store": pa.Column(
            str, checks=pa.Check.isin(["A", "B"])
        ),
    }
)

@pa.check_input(schema)
def get_amount_by_store(df):
    return df.groupby("store")["amount"].sum()
```

即使 DataFrame 包含额外的列，也只验证 `amount` 和 `store` 列：

```python
df = pd.DataFrame(
    {
        "customer_id": [1, 2, 3],
        "amount": [100.0, 200.0, 300.0],
        "date": ["2023-01-01", "2023-01-02", "2023-01-03"],
        "store": ["A", "B", "A"],
    }
)
amount_by_store = get_amount_by_store(df)
```

## 10.5 关键要点

1.  数据验证的好处：

    *   通过确保数据质量，防止误导性分析和错误结论

    *   防止对下游系统和模型产生连锁负面影响

    *   通过在处理前及早发现问题来节省计算资源

    *   确保数据的新鲜度和相关性，以获得准确的洞察

    *   有助于检测和处理异常值和异常情况

    *   识别可能影响分析的缺失值

2.  Pandera 的特性：

    *   使用 `DataFrameSchema` 或 `DataFrameModel` 定义模式

    *   内置常见验证场景的检查

    *   支持自定义验证函数

    *   基于装饰器的函数输入和输出验证

    *   通过 YAML 导出/导入共享验证规则

3.  最佳实践：

    *   在入口点验证数据，以便及早发现问题

    *   将验证重点放在影响分析的关键列上

# 11 数据版本控制

## 11.1 什么是数据版本控制？

数据版本控制是跟踪和管理数据文件及数据集随时间变化的实践，其方式类似于传统版本控制系统处理代码的方式。数据版本控制有助于在数据科学项目中维护数据沿袭、可重复性和协作性。

## 11.2 为什么数据版本控制至关重要？

### 11.2.1 复现实验

全面的版本控制有助于保持一致性和可重复性，即使你的数据集和代码库随时间演变。

假设你开发了一个机器学习模型，在特定数据集上取得了优异的性能。几个月后，你收到了一个更新版本的数据集，其中包含新的记录和修正。当你在这个新数据集上重新训练模型时，你发现模型的性能与原始版本相比表现不佳。



通过同时跟踪你的数据和模型，你可以轻松回滚到数据和代码的先前版本，如图 11.1 所示。

![](img/file37.png)

图 11.1：具有回滚功能的数据集版本控制

### 11.2.2 版本控制大型数据集

数据版本控制在有效跟踪数据集和模型变更的同时，保持你的 Git 仓库精简。

将大型数据集直接存储在 Git 仓库中会带来几个挑战：

*   存储大型二进制文件会导致 Git 仓库变得臃肿。

*   常见的 Git 操作（克隆、获取、推送）会显著变慢。

*   跟踪变更并理解数据集随时间的演变过程变得困难。

数据版本控制通过将数据集远程存储（Amazon S3、Google Cloud Storage 或本地服务器）并在 Git 中仅维护轻量级引用来解决这些问题。这种分离确保了代码和数据的高效版本控制。

图 11.2 展示了此工作流程。

![](img/file38.png)

图 11.2：使用远程存储的数据集版本控制

### 11.2.3 共享和同步数据集

数据版本控制使团队成员能够自动共享、同步和协作处理数据集。这确保了每个人在整个项目中都使用相同、一致的数据。

团队在手动管理数据集时面临两个关键问题：

*   **版本不一致**：团队成员使用不同的数据集版本，导致分析冲突和结果不可靠。

*   **工作流程低效**：大型数据集传输造成瓶颈，拖慢进度并分散团队协作。

这些问题降低了生产力并阻碍了有效协作，如图 11.3 所示。

![](img/file39.png)

图 11.3：手动共享和同步数据集的问题

数据版本控制通过自动在所有成员间同步数据集，改变了团队协作方式。团队可以高效地共享大型数据集，无需手动文件传输或版本不匹配，如图 11.4 所示。

![](img/file40.png)

图 11.4：使用数据版本控制进行数据集协作

## 11.3 使用 DVC 进行数据版本控制

[DVC](https://dvc.org/)（数据版本控制）是一个专为机器学习项目设计的开源版本控制系统。DVC 帮助跟踪大型文件、数据集和机器学习模型，同时与 Git 协同工作以进行代码版本控制。

主要组件：

*   **跟踪系统**：使用元数据和哈希值管理数据版本

*   **存储后端**：支持多种远程存储选项（S3、GCP 等）

*   **流水线管理**：定义和跟踪数据处理工作流

*   **Git 集成**：与 Git 协同工作，对代码和数据进行版本控制

要安装 DVC，请使用 pip：

```
pip install dvc
```

### 11.3.1 入门

在现有的 Git 仓库中初始化 DVC：

```
dvc init
```

运行 `dvc init` 后，DVC 会设置项目并配置必要的参数以开始跟踪数据。你的目录结构将如下所示：

```
.
├── .dvc/                 # DVC 配置和内部文件
├── .dvcignore            # 类似于 .gitignore，但用于 DVC 操作
├── .git/                 # Git 仓库
└── (你的项目文件)
```

### 11.3.2 跟踪数据

Git 将代码文件直接存储在其仓库中（图 11.5 (a)）。DVC 仅存储元数据，将实际数据文件分开存储（图 11.5 (b)）。

![](img/file41.png)

(a) Git 跟踪

![](img/file42.png)

(b) DVC 跟踪

图 11.5：Git 与 DVC 跟踪方法对比

例如，如果你有一个包含原始文件的 `data/` 目录，你可以使用 `dvc add` 开始跟踪它：

```
dvc add data/
```

这会创建一个 `data.dvc` 元数据文件。DVC 在此文件中存储三个关键信息：

*   `outs`：列出跟踪的输出

*   `md5`：标识数据版本的唯一哈希值

*   `path`：跟踪数据的位置

```
outs:
- md5: 86451bd526f5f95760f0b7a412508746.dir
  path: data
```

示例 11.1：data.dvc

由于此文件是轻量级的，可以轻松提交到 Git：

```
git add data.dvc .gitignore
git commit -m "使用 DVC 跟踪数据集"
```

当你运行 `dvc add data/` 时，DVC 还会将 `data/` 添加到 `.gitignore` 文件中，以防止 Git 跟踪实际的 `data/` 目录。

```
data/
```

示例 11.2：.gitignore

运行 `dvc add data/` 后的目录结构如下：

```
.
├── data/        # 包含你的实际数据集
├── data.dvc     # 由 Git 跟踪的元数据文件
└── .gitignore   # 包含忽略 /data/ 的条目
```

### 11.3.3 远程存储数据

虽然元数据文件是轻量级的，但实际的数据文件可能很大。要将实际数据文件存储在远程位置，你可以使用 DVC 的远程存储功能。

DVC 支持多种存储后端，如 S3、GCS、Azure、SSH 和 Google Drive。在本节中，我们将以 Amazon S3 为例。

#### 11.3.3.1 先决条件

使用 AWS CLI 配置 AWS 凭证：

```
aws configure
```

创建一个 S3 存储桶（或使用现有的）。我们以 `my-dvc-bucket` 为例。

#### 11.3.3.2 配置步骤

要配置远程存储，请运行：

```
dvc remote add -d myremote s3://my-dvc-bucket/path/to/data
```

此命令：

*   创建一个名为 `myremote` 的新远程存储

*   默认将其设置为默认值（`-d` 标志）

*   指向你的 S3 存储桶路径 `s3://my-dvc-bucket/path/to/data`

该命令创建/更新 `.dvc/config`：

```
[core]
    remote = myremote

['remote "myremote"']
    url = s3://my-dvc-bucket/path/to/data
```

示例 11.3：.dvc/config

将配置提交到 Git：

```
git add .dvc/config
git commit -m "为 DVC 配置 S3 远程存储"
```

将你跟踪的数据上传到 S3：

```
dvc push
```

### 11.3.4 检索数据

假设你刚刚加入一个使用 DVC 管理数据集和模型文件的项目。克隆 Git 仓库后，你可能只看到 `.dvc` 文件和流水线定义，而看不到实际的数据内容。

例如：

```
.
└── data/
    └── raw.dvc
```

`.dvc` 文件包含指向远程存储中数据的元数据。要下载并在本地恢复完整的数据集，只需运行：

```
dvc pull
```

此命令从配置的远程存储下载所需文件，并重建完整的目录结构：

```
.
└── data/
    ├── final/
    │   └── segmented.csv
    ├── intermediate/
    │   └── scale_features.csv
    ├── raw/
    │   └── marketing_campaign.csv
    └── raw.dvc
```

### 11.3.5 在版本之间切换

如果没有可靠的工作流程，很容易意外地将错误版本的代码与错误版本的数据配对，导致无法重现或信任的结果。

`dvc checkout` 命令使得在与特定 Git 提交或分支关联的数据和模型版本之间切换变得容易。

为了演示，让我们跟踪并在两个数据集版本之间切换。

假设你有一个包含以下内容的 `data.csv` 文件：

| 特征 | 目标 |

| --- | --- |

| 1 | 0 |

| 2 | 1 |

| 3 | 0 |

从终端使用 DVC 跟踪数据集：

```
dvc add data.csv
git add data.csv.dvc .gitignore
git commit -m "数据版本 1"
```

接下来，对 `data.csv` 文件进行更改：

| 特征 | 目标 |

| --- | --- |

| 10 | 1 |

| 20 | 0 |

| 30 | 1 |

跟踪更新后的数据集：

```
dvc add data.csv
git add data.csv.dvc
git commit -m "数据版本 2"
```

现在切换回版本 1：

```
git checkout HEAD~1
dvc checkout
```

此命令将 `data.csv` 恢复到版本 1，保持数据与相应的代码版本同步。

| 特征 | 目标 |

| --- | --- |

| 1 | 0 |

| 2 | 1 |

| 3 | 0 |

### 11.3.6 构建 DVC 流水线



除了跟踪数据，DVC 还允许你创建可复现的机器学习流水线，将预处理和训练等阶段连接起来。

示例 11.4 中的 `dvc.yaml` 文件定义了一个两阶段流水线（`process_data` 和 `train`），DVC 会执行并跟踪它。每个阶段包含：

*   `stages`：包含所有流水线阶段的顶级部分

*   `process_data`、`train`：映射到流水线步骤的各个阶段名称

*   `cmd`：DVC 为每个阶段执行的命令

*   `deps`：阶段依赖项，包括数据文件、Python 脚本或配置文件

*   `outs`：DVC 自动进行版本控制和管理的阶段输出

```
stages:
  process_data:
    cmd: python src/process_data.py
    deps:
    - data/raw
    - src/process_data.py
    - config
    outs:
    - data/intermediate
  train:
    cmd: python src/segment.py
    deps:
    - data/intermediate
    - src/segment.py
    - config
    outs:
    - data/final
    - model/cluster.pkl
```

示例 11.4：`dvc.yaml`

要执行流水线，请使用 `dvc repro`。DVC 只运行已修改的阶段。这种方法消除了不必要的重新计算，并确保了跨流水线运行的可复现结果。

例如，修改 `src/segment.py` 只会执行受影响的 `train` 阶段。

```
def get_pca_model(data: pd.DataFrame) -> PCA:
    pca = PCA(n_components=4)  # changed from 3 to 4
    pca.fit(data)
    return pca
```

示例 11.5：`src/segment.py`

```
dvc repro
```

```
'data/raw.dvc' didn't change, skipping
Stage 'process_data' didn't change, skipping
Running stage 'train':
> python src/segment.py
```

## 11.4 关键要点

1.  数据版本控制的优势

    *   通过跟踪精确的数据版本和流水线步骤，实现实验的可复现性

    *   为大型数据集提供版本控制，而不会使 Git 仓库臃肿

    *   通过共享的数据版本控制和同步，促进团队协作

2.  DVC 核心功能

    *   跟踪大型数据集，而不会使 Git 仓库臃肿

    *   支持多种远程存储后端（S3、GCS、Azure 等）

    *   创建可复现的机器学习流水线

    *   与 Git 无缝集成以进行版本控制

3.  最佳实践

    *   始终在 Git 仓库中初始化 DVC

    *   对大型数据集使用远程存储

    *   将 `.dvc` 文件提交到 Git，而不是实际数据

# 12 持续集成

## 12.1 什么是持续集成？

持续集成（CI）是一种软件开发实践，团队成员频繁地将他们的代码更改集成到一个共享的仓库中。每次集成都通过运行测试和其他质量检查进行自动验证。通过频繁地将代码更改集成到一个公共仓库，团队可以确保新的更改不会破坏现有功能。

## 12.2 为什么持续集成很重要？

CI 为数据科学项目提供了几个关键好处：

### 12.2.1 早期错误检测

CI 在开发过程中自动捕获错误和问题，防止它们进入生产环境，从而节省了原本用于后期调查和修复问题的大量时间和资源。

考虑机器学习开发中的这个常见场景：

*   你修改了特征工程函数，并将未经测试的更改推送到 GitHub。

*   后来，你发现了错误，但你的团队成员已经拉取了你的更改。

*   这些错误影响了整个团队的工作，降低了机器学习模型的质量。

图 12.1 说明了这种情况。

![](img/file43.png)

图 12.1：推送未经测试代码的后果

通过实施 CI，每当代码发生更改时，测试就会自动运行，从而防止这些影响每个人的项目挫折。图 12.2 说明了 CI 如何改变这种工作流程。

![](img/file44.png)

图 12.2：CI 流水线

### 12.2.2 提高代码质量

CI 流水线通过自动根据既定标准检查贡献来保持高代码质量。

例如，当团队成员提交包含机器学习模型的 PR 时，CI 系统会验证代码是否遵循 PEP 8 标准，并为所有函数包含适当的文档字符串。图 12.3 说明了这个质量门。

![](img/file45.png)

图 12.3：CI 中的代码质量检查

### 12.2.3 文档维护

CI 通过在代码更改时自动更新文档来消除过时的文档。

例如，当数据科学家更新机器学习模型的超参数时，CI 会自动使用新的参数值、性能指标和示例用法重新生成模型文档。这确保了团队成员始终能够访问关于模型的准确、最新的信息。图 12.4 说明了这个过程。

![](img/file46.png)

图 12.4：使用 CI 进行文档维护

## 12.3 使用 GitHub Actions 进行持续集成

### 12.3.1 什么是 GitHub Actions？

[GitHub Actions](https://github.com/features/actions) 是一个强大的工具，允许你自动化你的工作流程和任务。GitHub Actions 是一个持续集成和持续交付（CI/CD）平台，使你能够轻松地构建、测试和部署你的代码。

GitHub Actions 构建在 GitHub 平台之上，并与 GitHub 仓库紧密集成。该工具允许你创建由仓库中的事件触发的工作流程，例如当创建拉取请求、推送到分支或打开新问题时。

GitHub Actions 中有四个主要组件：

*   工作流程

*   事件

*   作业

*   步骤

这些组件之间的关系如图 12.5 所示。

![](img/file47.png)

图 12.5：GitHub Actions 的组件

让我们详细了解一下这些组件。

### 12.3.2 工作流程

在 GitHub Actions 中，*工作流程*是由 GitHub 仓库中的特定*事件*触发的一组自动化规则和操作。

工作流程在仓库的 `.github/workflows` 目录中定义，一个仓库可以有多个工作流程，每个工作流程可以执行不同的任务集。例如，你可以有一个工作流程来运行测试，另一个工作流程来创建文档。

工作流程文件存储在仓库根目录的 `.github/workflows` 目录中。目录结构如下所示：

```
.
└──.github/
    └── workflows/
        ├── create_documentation.yaml
        └── run_tests.yaml
```

### 12.3.3 事件

GitHub Actions 中的*事件*是发生在仓库中的特定活动，可以触发工作流程的执行。`on` 关键字用于在工作流程文件中定义事件触发器。

以下是一些事件示例：

1.  在任何拉取请求活动上触发：

    ```
    on:
      pull_request
    ```

2.  当在 `main` 分支中打开或更新拉取请求时触发。

    ```
    on:
      pull_request:
        branches:
          - main
    ```

3.  在带有路径过滤器的拉取请求上触发：

    ```
    on:
      pull_request:
        branches:
          - main
        paths:
          - src/**
          - tests/**
          - config/**
    ```

通过组合不同的事件类型并使用 `branches` 和 `paths` 等过滤器，你可以根据仓库中的特定活动或更改精确控制工作流程何时应被触发。

### 12.3.4 作业

*作业*是响应 GitHub Actions 工作流程中的事件触发器而执行的一组任务。一个作业：

*   包含按顺序执行的一系列步骤

*   默认情况下可以独立运行，并与其他作业并行运行

*   在具有指定依赖项的自己的虚拟环境中运行



*   可以使用 `needs` 关键字依赖其他作业。

让我们探索并行运行的作业和具有依赖关系的作业的示例。

#### 12.3.4.1 并行运行的作业

并行运行作业通过允许独立任务同时执行来减少整体工作流执行时间。

以下示例定义了两个作业：`evaluate_model` 和 `get_predictions`。每个作业都配置为在最新的 Ubuntu 环境上运行。由于这些作业之间没有指定依赖关系，它们将并行执行。

```
jobs:
  evaluate_model:
    name: Evaluate model
    runs-on: ubuntu-latest
  get_predictions:
    name: Get predictions
    runs-on: ubuntu-latest
```

#### 12.3.4.2 具有依赖关系的作业

作业依赖关系确保任务按正确顺序执行，防止在后续步骤在其所需输入就绪之前运行而导致的失败。

在以下示例中，我们定义了四个作业，它们代表一个典型的机器学习工作流：

*   `data_preprocessing` 处理数据清洗和特征工程

*   `model_training` 使用预处理后的数据训练机器学习模型

*   `evaluate_model` 计算模型性能指标

*   `get_predictions` 在新数据上生成预测

每个作业都有依赖关系来强制执行正确的顺序：

*   `model_training` 需要 `data_preprocessing` 先完成，因为它需要清洗后的数据。

*   `evaluate_model` 和 `get_predictions` 都等待 `model_training` 完成，因为它们需要训练好的模型。

```
jobs:
  data_preprocessing:
    name: Process data
    runs-on: ubuntu-latest
  model_training:
    name: Train model
    runs-on: ubuntu-latest
    needs: data_preprocessing
  evaluate_model:
    name: Evaluate model
    runs-on: ubuntu-latest
    needs: model_training
  get_predictions:
    name: Get predictions
    runs-on: ubuntu-latest
    needs: model_training
```

依赖关系如 图 12.6 所示。

![](img/file48.png)

图 12.6：机器学习工作流中的作业依赖关系

### 12.3.5 步骤

作业中的 *步骤* 按顺序执行，每个步骤的输出由后续步骤使用。

步骤在工作流文件中每个作业的 `steps` 键下定义。以下是一个名为 "Run unit tests" 的作业示例，其中包含多个步骤：

```
jobs:
  run_tests:
    name: Run unit tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        run: git clone https://github.com/example/my-project

      - name: Environment setup
        run: |
          sudo apt-get update
          sudo apt-get install python3.8 -y

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest

      - name: Run tests
        run: pytest tests
```

第 6 行

Checkout：克隆 Git 仓库

第 9 行

Environment setup：在运行器上安装 Python 3.8

第 14 行

Install dependencies：安装项目依赖项和 pytest

第 19 行

Run tests：使用 pytest 执行测试

### 12.3.6 操作

许多步骤，如 checkout 和环境设置，在不同项目中都是常见的。GitHub Actions 提供了称为 *操作* 的可重用组件，而不是为每个项目重写这些步骤。

操作是预打包的、可重用的步骤，可以在工作流之间共享。操作将常见功能封装成标准化单元，可以从 [GitHub's Marketplace](https://github.com/marketplace?type=actions) 导入，使工作流更简单、更易于维护。

以下是使用预定义操作（`actions/checkout@v2` 和 `actions/setup-python@v2`）重写的 `run_tests` 作业的 YAML 文件。

```
jobs:
  run_tests:
    name: Run unit tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2

      - name: Environment setup
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest

      - name: Run tests
        run: pytest tests
```

第 7 行

`actions/checkout@v2`：克隆 Git 仓库

第 10 行

`actions/setup-python@v2`：设置 Python 环境

## 12.4 常见的数据科学工作流

现在我们已经了解了 GitHub Actions 的基础知识，让我们探索一些可以使用 GitHub Actions 自动化的常见数据科学工作流。

### 12.4.1 创建文档

自动生成文档可使项目文档与代码更改保持同步，消除了更新文档的手动工作。

以下是如何设置 GitHub Actions，以便在拉取请求修改 `src` 目录中的文件时创建文档：

```
name: Create documentation
on:
  pull_request:
    paths:
      - src/**

jobs:
  create_documentation:
    name: Create documentation
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        id: checkout
        uses: actions/checkout@v2

      - name: Environment setup
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pdoc3

      - name: Create documentation
        run: pdoc --html src -o docs --force

      - name: Create artifact
        uses: actions/upload-artifact@v2
        with:
          name: documentation
          path: docs
```

第 21 行

安装 [pdoc3](https://pdoc3.github.io/pdoc/) 包，这是一个用于 Python 的 API 文档生成器。

第 26 行

执行 `pdoc` 命令为 `src` 目录生成 HTML 文档。文档输出到 `docs` 目录。

第 29 行

将 `docs` 目录作为名为 "documentation" 的工件上传，使其可供进一步使用或分发。

每当拉取请求中对 `src` 目录中的文件进行更改时，此工作流将被触发。该工作流为 `src` 中的代码生成 HTML 文档，并创建一个包含文档的工件。

图 12.7 说明了该工作流。

![](img/file49.png)

图 12.7：创建文档工作流

### 12.4.2 在数据更改时运行数据管道

GitHub Actions 可以在数据更改时自动触发数据管道，使处理后的输出与源数据保持同步。

以下是如何设置 GitHub Actions，以便在 `data` 目录中的文件发生更改时执行数据管道：

```
name: Data Pipeline Workflow

on:
  push:
    paths:
      - data/**

jobs:
  run_pipeline:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        id: checkout
        uses: actions/checkout@v2

      - name: Environment setup
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install DVC
        run: pip install dvc

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Configure DVC Remote
        run: dvc remote modify my_remote s3://my-bucket/data

      - name: Pull Latest Data
        run: dvc pull

      - name: Execute Data Pipeline
        run: dvc repro
```

第 4 行

当对 `data` 目录中的文件进行更改时触发工作流。

第 25 行

配置 AWS 凭证。凭证从 [仓库的 secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository) 中检索。

第 32 行

配置 DVC 远程存储以使用名为 "my-bucket" 的 S3 存储桶和名为 "data" 的目录。

第 35 行

使用 `dvc pull` 命令从配置的 DVC 远程存储中拉取最新数据。



通过此工作流，每当`data`目录中的文件发生更改时，你的数据管道将自动执行，如图 12.8 所示。

![](img/file50.png)

图 12.8：数据变更工作流

### 12.4.3 生成报告

自动化报告生成确保利益相关者始终能收到最新的分析结果，无需人工干预。

使用以下 YAML 文件来设置此工作流：

```yaml
name: Report Generation Workflow

on:
  push:
    paths:
      - analysis/*.py

jobs:
  generate_report:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        id: checkout
        uses: actions/checkout@v2

      - name: Environment setup
        uses: actions/setup-python@v2
        with:
          python-version: 3.8

      - name: Install Dependencies
        run: pip install -r requirements.txt

      - name: Generate Report
        run: python analysis/generate_report.py

      - name: Upload Report
        uses: actions/upload-artifact@v2
        with:
          name: generated-report
          path: analysis/report.pdf
```

第 6 行在`analysis`目录内的 Python 分析脚本发生更改时触发工作流。

第 25 行执行`generate_report.py`脚本，生成所需的报告或可视化结果。

第 28 行将生成的报告作为名为“generated-report”的制品上传。

生成的报告随后可以作为制品访问，准备与他人共享，如图 12.9 所示。

![](img/file51.png)

图 12.9：生成报告工作流

## 12.5 关键要点

1.  持续集成的好处：

    *   CI 自动化了由 PR 提交触发的测试和文档任务。

    *   有助于在 bug 影响整个团队之前尽早发现它们。

    *   实现更快的开发周期和更好的协作。

    *   通过自动化验证提高对代码质量的信心。

2.  GitHub Actions 组件：

    *   **工作流**：由仓库事件触发的自动化规则。

    *   **事件**：触发工作流的活动（例如，PR 创建、推送）。

    *   **作业**：响应事件而执行的一组任务。

    *   **步骤**：作业内的顺序任务。

    *   **操作**：用于常见任务的可重用组件。

# 13 打包你的项目

## 13.1 什么是打包？

打包是将你的代码组织成结构化格式的过程，使你的项目易于分发和安装。

## 13.2 为什么打包至关重要？

### 13.2.1 易于分发和共享

打包你的项目可以实现轻松的分发和共享，允许其他人通过单个命令安装你的工具，同时自动处理依赖项和版本管理。

考虑这个场景：你开发了有用的数据处理工具，你的同事希望将其用于另一个项目。虽然他们可以直接从你的仓库获取代码，但这种方法有几个缺点：

*   他们需要手动将你的代码集成到他们的项目中，这可能既费力又容易出错。

*   他们需要自己识别并安装所有必需的依赖项。

*   当你用错误修复或改进更新你的工具时，他们需要手动同步他们的副本。

*   不同的同事最终可能拥有你代码的不同版本，导致不一致。

打包通过允许上传到[PyPI](https://pypi.org/)来解决这些问题，其他人可以通过`pip install your-package`安装，并自动接收依赖项和正确的版本，如图 13.1 所示。

![](img/file52.png)

图 13.1：打包你的项目

### 13.2.2 版本控制和依赖项管理

打包提供版本控制功能，通过允许不同项目之间共存多个版本来解决兼容性冲突。

不同的同事可能有不同的需求或限制，这使得你的库的某些版本更适合他们的特定需求。例如：

*   一个同事可能需要一个与他们的遗留系统保持兼容的旧版本。

*   另一个可能想要具有新功能的最新版本。

通过打包你的库，你可以定义版本号、指定依赖项并包含其他关键元数据。这使得不同的用户可以同时使用你的包的不同版本而不会发生冲突，如图 13.2 所示。

![](img/file53.png)

图 13.2：打包你的项目版本控制

## 13.3 使用 uv 进行打包

有几种工具可用于打包 Python 项目，包括 setuptools、Poetry 和 uv。在本章中，我们将重点介绍使用 uv，因为它为依赖项管理和打包提供了一种现代、简化的方法。

正如在依赖项管理中讨论的，uv 是一个快速可靠的工具，用于处理依赖项管理。除了管理依赖项，uv 还包括强大的打包功能，使其成为一个优秀的一体化解决方案。对于已经使用 uv 进行依赖项管理的项目，打包过程可以与你现有的工作流无缝集成。

### 13.3.1 准备项目结构

要为打包准备你的项目，请组织你的代码，使源目录与你的包名匹配，从而实现直接导入和清晰的模块访问。对于名为`pandas_processors`的项目，源目录也必须命名为`pandas_processors`：

```
pandas_processors
├── pandas_processors/
│   ├── __init__.py
│   ├── create.py
│   ├── impute.py
│   └── normalize.py
├── tests/
├── pyproject.toml
├── README.md
└── ...
```

此目录结构允许用户直接使用以下方式导入你的包：

```python
import pandas_processors
```

如果`impute`模块包含一个名为`MeanMedianImputer`的类，用户可以通过以下方式访问它：

```python
from pandas_processors.create import MeanMedianImputer
```

### 13.3.2 添加元数据

在`pyproject.toml`中配置你的项目的打包元数据和构建系统，以定义你的包将如何构建和分发。

首先添加元数据，例如包名、版本、作者、描述和 README 文件。

```toml
[tool.uv]
name = "pandas-processors"
version = "0.1.0"
description = "Utilities for pandas DataFrame processing."
authors = ["khuyentran1401 <khuyentran1476@gmail.com>"]
readme = "README.md"
```

示例 13.1：pyproject.toml

接下来，向`pyproject.toml`文件添加`[build-system]`部分，指定要使用的构建后端。我们将使用[hatchling](https://hatch.pypa.io/latest/build/)，一个现代、快速的 setuptools 替代品，作为我们的构建后端。

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

示例 13.2：pyproject.toml

### 13.3.3 构建包

构建你的包会创建分发文件，这些文件可以上传到 PyPI，并由不同系统和平台上的用户安装。

执行以下命令开始构建过程：

```bash
uv build
```

```
Building source distribution...
Building wheel from source distribution...
Successfully built dist/pandas_processors-0.1.0.tar.gz
Successfully built dist/pandas_processors-0.1.0-py3-none-any.whl
```

运行此命令将生成`dist/`目录，其中包含以下文件：

```
dist/
├──.gitignore
├── pandas_processors-0.1.0.tar.gz
└── pandas_processors-0.1.0-py3-none-any.whl
```

这些文件代表了分发你的 Python 包的两种不同方式：

1.  **源码分发**（`.tar.gz`）：

    *   一个包含你的包源代码的压缩存档。

    *   平台无关，可以在任何系统上安装。

    *   要求用户拥有包含构建工具的 Python 环境。

2.  **Wheel 分发**（`.whl`）：



*   一种预构建的二进制包格式，安装速度比源码分发更快

*   与 Python 3 跨平台兼容（文件名显示为 `py3-none-any`）

*   大多数安装的首选格式

当用户使用 `pip install pandas-processors` 安装你的包时，pip 会根据他们的系统自动选择合适的分发格式。在大多数系统上，pip 会优先选择 wheel 文件以实现更快的安装。

### 13.3.4 发布包

打包的最后一步是将你构建的分发文件上传到 PyPI，这样它们就可以在全球范围内供安装使用。

[PyPI](https://pypi.org/)（Python 包索引）是 Python 包的官方仓库。发布到 PyPI 使你的包：

1.  **公开可用**：任何人都可以使用 pip/uv 安装它

2.  **可被发现**：列在 PyPI 的可搜索索引中

3.  **版本受控**：支持多个版本

4.  **依赖管理**：PyPI 自动处理依赖项

要将包发布到 PyPI，请运行以下命令：

```
uv publish
```

```
Publishing pandas-processors (0.1.0) to PyPI
 - Uploading pandas_processors-0.1.0-py3-none-any.whl 100%
 - Uploading pandas_processors-0.1.0.tar.gz 100%
```

发布后，你的包将在 PyPI 上可访问。你可以使用以下命令安装该包：

```
pip install pandas-processors
```

## 13.4 管理包版本

在维护 Python 包时，正确的版本管理对用户和开发者都至关重要。以下是如何有效管理你的包版本：

### 13.4.1 语义化版本控制

遵循[语义化版本控制](https://semver.org/)（SemVer）规范，它使用三部分版本号：`MAJOR.MINOR.PATCH`：

*   **MAJOR** 版本：在进行不兼容的 API 更改时递增

*   **MINOR** 版本：在以向后兼容的方式添加功能时递增

*   **PATCH** 版本：在进行向后兼容的错误修复时递增

例如：

*   `1.0.0`：初始版本

*   `1.0.1`：错误修复

*   `1.1.0`：新功能

*   `2.0.0`：破坏性更改

### 13.4.2 更新包版本

要更新包版本，请遵循以下步骤：

1.  更新 `pyproject.toml` 文件中的版本：

    ```
    # pyproject.toml
    [tool.uv]
    name = "pandas-processors"
    version = "1.0.1"  # 根据需要递增
    ```

2.  创建一个 Git 标签来标记发布版本：

    ```
    git tag -a v1.0.1 -m "Version 1.0.1"
    git push origin v1.0.1
    ```

3.  构建并发布包：

    ```
    uv build
    uv publish
    ```

### 13.4.3 版本约束

用户可以使用以下命令安装特定版本：

```
##### 安装精确版本
pip install pandas-processors==1.0.1

##### 安装最新的次版本
pip install pandas-processors~=1.0.0

##### 安装最新的主版本
pip install pandas-processors>=1.0.0
```

## 13.5 添加文档页面

为了增强开发者对你包的采用，创建 API 文档并托管它以便于访问。此过程涉及两个主要步骤：

1.  创建 API 文档页面

2.  启用 GitHub Pages 来托管文档

### 13.5.1 创建 API 文档页面

API 文档生成将你的代码注释和文档字符串转换为专业、可浏览的文档，帮助开发者理解你包的功能。

我们将使用 [pdoc3](https://pdoc3.github.io/pdoc3/) 来实现此目的，这是一个 Python 工具，可以自动从你的代码中提取和格式化文档。

首先使用 uv 将 pdoc3 作为开发依赖项安装，因为最终用户不需要它。

```
uv add pdoc3 --dev
```

从你的项目根目录运行以下命令来生成 HTML 文档：

```
pdoc --html pandas_processors -o docs
```

此命令创建一个 `docs` 目录，结构如下：

```
pandas_processors/
└── docs/
    └── pandas_processors/
        ├── create.html
        ├── impute.html
        ├── index.html
        └── normalize.html
```

将 `docs` 目录添加到你的 GitHub 仓库并提交：

```
git add docs
git commit -m "Add API documentation generated by pdoc3"
git push origin main
```

### 13.5.2 启用 GitHub Pages

为了让你的 API 文档可供全球开发者访问，你有几种托管选择。[GitHub Pages](https://pages.github.com/) 是一个流行的选择，它提供免费的网络托管，并与你的仓库无缝集成。

GitHub Pages 可以通过两种方式配置：

*   **分支部署**：直接从仓库分支和文件夹发布

*   **GitHub Actions 工作流**：使用自动化部署以获得更多控制

两种方法都使你的文档可以通过公共 URL 访问，你可以从你的 PyPI 包页面链接到该 URL。

有关详细的设置说明，请参阅 [GitHub 关于设置 GitHub Pages 的文档](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

### 13.5.3 构建并发布更新后的包

通过更新包配置并添加文档链接，然后发布新版本来完成文档设置。

```
[tool.uv]
name = "pandas-processors"
version = "0.1.2"
description = "Utilities for pandas DataFrame processing."
authors = ["khuyentran1401 <khuyentran1476@gmail.com>"]
repository = "https://github.com/khuyentran1401/pandas-processors.git"
readme = "README.md"
documentation = "https://khuyentran1401.github.io/pandas-processors/"
```

示例 13.3：pyproject.toml

构建更新后的包：

```
uv build
```

发布更新后的包：

```
uv publish
```

发布后，文档将出现在你的 PyPI 仓库的“项目链接”部分下。

## 13.6 关键要点

1.  项目组织和结构：

    *   使用嵌套目录结构（`package_name/package_name/`）以实现清晰的导入

    *   包含基本文件，如 `pyproject.toml`、`README.md` 和 `.gitignore`

2.  构建系统和分发：

    *   使用现代工具（如 uv 和 hatchling）来构建包

    *   在 `pyproject.toml` 中配置构建设置

    *   发布到 PyPI 以进行公共分发

3.  版本管理：

    *   遵循语义化版本控制（MAJOR.MINOR.PATCH）

    *   使用 Git 标签来标记发布版本

4.  文档和可见性：

    *   使用 pdoc3 生成 API 文档

    *   在 GitHub Pages 上托管文档

# 14 生产环境中的 Notebook

## 14.1 Notebook 在生产环境中的挑战

虽然 Jupyter Notebook 凭借其交互式代码执行和可视化功能在探索性数据分析和原型设计方面表现出色，但在生产环境中使用时，它们面临着重大挑战。

生产工作流（如数据管道、模型训练和部署）需要健壮、可维护和可重现的代码。让我们探讨一下为什么 Jupyter Notebook 在生产环境中可能存在问题，以及存在哪些替代方案。

### 14.1.1 隐藏状态问题

Jupyter notebook 维护着一个隐藏的执行状态，该状态可能与代码单元格中可见的内容不一致，从而导致不可预测的行为，并使代码难以可靠地重现。

考虑这个场景：你在单元格中赋值 `x = 5`，然后删除该单元格。变量 `x` 从你的可见代码中消失，但仍留在内存中，创建了不可见的依赖关系，这可能会破坏你的 notebook 的可重现性。

```
x = 5
```

示例 14.1：notebook.ipynb

可见代码和执行状态之间的这种不匹配（如图 14.1 和 图 14.2 所示）使得通过从上到下运行单元格来可靠地重现结果变得不可能。

![](img/file54.png)

图 14.1：匹配的隐藏状态

![](img/file55.png)

图 14.2：不匹配的隐藏状态

### 14.1.2 变量重定义问题



当变量被赋予新值并覆盖其先前值时，就会发生变量重定义。虽然在任何 Python 脚本中都可以进行重定义，但在 Jupyter 笔记本中尤其常见，因为单元格可以按任意顺序执行，也可以多次执行。

考虑这个数据分析笔记本，其中`date`列经历了三次转换：

```
##### 初始数据加载
df = pd.read_csv('data.csv')
df['date'] = pd.to_datetime(df['date'])  # datetime 对象
```
示例 14.2：单元格 1

```
##### 转换为仅日期
df['date'] = df['date'].dt.date  # date 对象
```
示例 14.3：单元格 2

```
##### 转换为字符串以进行分类编码
df['date'] = df['date'].astype(str)  # 字符串
```
示例 14.4：单元格 3

这种模式会产生三个关键问题：

*   **状态跟踪混乱**：你无法轻易判断`date`当前是什么格式

*   **调试复杂性**：追踪错误变得困难，因为你需要确定是哪个转换步骤导致了代码问题

*   **依赖关系中断**：如果其他单元格基于执行顺序假设了错误的日期格式，它们将意外失败

### 14.1.3 单元格执行依赖问题

Jupyter 笔记本允许任意的单元格执行顺序，但当单元格依赖于先前的步骤时，这种灵活性就变成了负担。乱序执行单元格可能导致不正确的结果或错误，使得笔记本难以维护，并且在日后重新访问时不可靠。

考虑这个数据预处理管道的例子，其中每个单元格都依赖于前一个单元格的成功完成：

```
##### 加载并清理数据
df = pd.read_csv('data/sales_data.csv')
```
示例 14.5：单元格 1

```
##### 特征工程
df['profit_margin'] = df['revenue'] / df['cost']
df['profit_margin'] = df['profit_margin'].round(2)
```
示例 14.6：单元格 2

```
##### 移除异常值
df = df[df['profit_margin'] < 10]
```
示例 14.7：单元格 3

```
##### 计算统计量
mean_profit = df['profit_margin'].mean()
print(f"平均利润率: {mean_profit:.2f}%")
```
示例 14.8：单元格 4

当按正确顺序执行时，此代码会产生预期结果。然而，以不同顺序执行单元格可能导致计算错误或产生错误。

例如，如果你在单元格 3 之前运行单元格 4，你将得到包含异常值的统计数据。

```
##### 计算统计量
mean_profit = df['profit_margin'].mean()
print(f"平均利润率: {mean_profit:.2f}%")
```
示例 14.9：单元格 4

```
##### 移除异常值
df = df[df['profit_margin'] < 10]
```
示例 14.10：单元格 3

如果你在单元格 2 之前运行单元格 3，你将得到一个`KeyError`，因为`profit_margin`尚未创建。

```
##### 移除异常值
df = df[df['profit_margin'] < 10]
```
示例 14.11：单元格 3

```
KeyError: 'profit_margin'
```

```
##### 特征工程
df['profit_margin'] = df['revenue'] / df['cost']
df['profit_margin'] = df['profit_margin'].round(2)
```
示例 14.12：单元格 2

### 14.1.4 版本控制问题

Jupyter 笔记本使用 JSON 文件格式将代码和输出存储在一起。这种单文件方法使得版本控制具有挑战性，并带来几个问题：

*   **不可读的差异**：当你对笔记本进行更改时，Git 会显示原始 JSON，这使得很难理解代码实际发生了什么变化。

*   **文件体积过大**：当笔记本包含绘图输出、大型数据框和模型训练结果时，文件可能会变得非常大。

*   **合并冲突**：当多人编辑同一个笔记本时，JSON 格式使得解决冲突变得困难。

*   **GitHub 渲染问题**：大型输出文件可能导致 GitHub 无法正确渲染笔记本差异，使得代码审查无法进行。

假设我们有以下笔记本单元格及其输出：

```
data = [1, 2, 3]
```
示例 14.13：单元格 1

```
print(f'Sum: {sum(data)}')
```
示例 14.14：单元格 2

底层的 JSON 结构包含元数据、执行计数和输出，这使得跟踪实际的代码更改变得困难：

```
{
  "cells": [
    {
      "cell_type": "code",
      "execution_count": 1,
      "outputs": [],
      "source": ["data = [1, 2, 3]"]
    },
    {
      "cell_type": "code",
      "execution_count": 2,
      "outputs": [
        {
          "name": "stdout",
          "output_type": "stream",
          "text": ["Sum: 6\n"]
        }
      ],
      "source": ["print(f'Sum: {sum(data)}')"]
    }
  ]
}
```

### 14.1.5 测试问题

在 Jupyter 笔记本中测试代码具有挑战性，因为笔记本缺乏内置的测试功能。你需要外部工具，如[ipytest](https://github.com/chmp/ipytest)。

此示例展示了所需的额外设置，其中单元格 2 使用`%%ipytest -qq`来测试单元格 1 中定义的函数：

```
##### 定义使用全局状态的函数
def calculate_profit_margin(df):
    return (df['profit'].sum() / df['sales'].sum()) * 100
```
示例 14.15：单元格 1

```
##### 测试函数
%%ipytest -qq
def test_profit_margin():
    df = pd.DataFrame({
        'sales': [100, 200, 300, 400, 500],
        'cost': [50, 100, 150, 200, 250]
    })

    df['profit'] = df['sales'] - df['cost']

    margin = calculate_profit_margin(df)
    assert margin == 50.0  # 预期利润率
```
示例 14.16：单元格 2

## 14.2 Jupyter 笔记本的最佳实践

以下是一些使用 Jupyter 笔记本的最佳实践，以避免我们讨论过的问题：

1.  **使用函数或类**：将代码封装在具有清晰输入和输出的函数或类中。这减少了隐藏的状态依赖，使代码更易于理解和维护。

2.  **避免变量重定义**：修改数据时使用新的变量名，而不是在单元格间重新定义变量。例如，使用`filtered_df`而不是重新赋值给`df`。

3.  **清理环境和输出**：定期清除输出并重启内核，尤其是在共享笔记本之前。使用“单元格” > “所有输出” > “清除”和“单元格” > “全部运行”以确保干净的执行。

虽然这些最佳实践有所帮助，但在一个为灵活执行而设计的环境中，它们很难持续保持。手动跟踪干净的环境、清除的输出和变量名会在开发过程中增加额外的工作。

如果有一个现代笔记本能够自动强制执行这些最佳实践，而不是依赖你的记忆呢？

marimo 通过其设计强制实现可重复性，提供了这个解决方案。

## 14.3 使用 marimo 进行可重复的数据科学

[marimo](https://github.com/marimo-team/marimo)是一个下一代 Python 笔记本，它通过将交互性与可重复性相结合，彻底改变了数据科学工作流程。其现代设计和无缝集成使其成为数据科学家的理想选择，他们希望创建探索性分析和生产就绪的应用程序。

### 14.3.1 为什么选择 marimo？

marimo 解决了传统笔记本中常见的三个主要问题：

*   **隐藏状态和乱序执行**：marimo 强制从上到下执行，并具有清晰的单元格依赖关系。

*   **版本控制和差异比较**：marimo 笔记本存储为纯 Python 脚本，使其易于使用 Git 进行版本控制，通过差异比较查看更改，并通过拉取请求与团队成员协作。

*   **可重用性和共享**：你可以将 marimo 笔记本导出为 Web 应用或模块，使你的分析立即具有交互性和可重用性。

### 14.3.2 入门

要安装 marimo，请运行：

```
pip install marimo
```

要启动新笔记本，请运行：

```
marimo edit my_notebook.py
```

你的笔记本会在浏览器中打开，但底层仍然是一个干净的`.py`文件。

### 14.3.3 自动更新依赖单元格

marimo 的一个主要优势是自动依赖跟踪。当你修改一个单元格时，marimo 会自动检测哪些其他单元格依赖于其输出，并按正确的顺序重新执行它们。

例如，当你创建一个包含两个单元格的数据过滤工作流时：

```
##### 定义阈值
threshold = 30
```



### 14.3.4 防止变量重定义

marimo 会阻止你在不同单元格中重定义变量。这消除了因命名冲突导致的错误，并使笔记本逻辑更具可预测性。

例如，当你意外地在单元格间重复使用变量名时，marimo 会立即捕获错误：

```
##### Initial data
data = [1, 2, 3]
```

示例 14.21：单元格 1

```
##### Attempt to redefine data
data = [4, 5, 6]
```

示例 14.22：单元格 2

```
This cell wasn't run because it has errors

This cell redefines variables from other cells.
'data' was also defined by:
• cell-1
```

要修复此错误，请在单元格 2 中使用唯一的变量名：

```
##### Initial data
data = [1, 2, 3]
```

示例 14.23：单元格 1

```
##### New variable with different name
new_data = [4, 5, 6]
```

示例 14.24：单元格 2

或者，使用带下划线前缀的私有变量，该变量仅限于当前单元格：

```
##### Private variable (not shared between cells)
_data = [4, 5, 6]
```

示例 14.25：单元格 2

### 14.3.5 实现清晰的版本控制

由于 marimo 笔记本是纯 Python 文件，它们可以像任何其他源代码一样进行版本控制。

考虑以下交互式笔记本工作流：

```
##### Define data
data = [1, 2, 3]
```

示例 14.26：单元格 1

```
##### Process data
summary = sum(data)
print("Sum:", summary)
```

示例 14.27：单元格 2

```
##### Create new dataset
data_1 = [10, 20, 30]
```

示例 14.28：单元格 3

在幕后，marimo 将其保存为一个干净的 Python 脚本，可与 Git 和代码审查工具无缝协作：

```
import marimo

__generated_with = "0.13.0"
app = marimo.App()

@app.cell
def _():
    data = [1, 2, 3]
    return (data,)

@app.cell
def _(data):
    summary = sum(data)
    print("Sum:", summary)
    return

@app.cell
def _():
    data_1 = [10, 20, 30]
    return

if __name__ == "__main__":
    app.run()
```

示例 14.29：`my_notebook.py`

### 14.3.6 添加轻量级单元测试

因为 marimo 笔记本是 Python 脚本，你可以直接从终端对笔记本文件运行 `pytest`。这使得使用标准 `pytest` 命令进行无缝的 CI 流水线测试成为可能。

```
pytest test_example.py
```

```
test_example.py ....                               [100%]

=================== 4 passed in 0.22s ===================
```

### 14.3.7 导出为多种可重用格式

marimo 笔记本为各种部署场景提供了灵活的导出功能。这些格式支持从探索到生产的完整数据科学生命周期。

每种导出模式都有特定用途：

*   **HTML**：非常适合与利益相关者分享静态可视化和报告。

*   **HTML-WASM**：非常适合在线发布交互式仪表板，无需后端服务器。

*   **IPYNB**：支持与传统 Jupyter 工作流兼容。

*   **Markdown**：非常适合文档、博客或以散文形式进行版本控制的笔记本。

*   **Script**：对于将分析逻辑集成到更大的 Python 项目或生产流水线中非常有用。

```
marimo export html my_notebook.py
marimo export html-wasm my_notebook.py
marimo export ipynb my_notebook.py
marimo export md my_notebook.py
marimo export script my_notebook.py
```

## 14.4 关键要点

1.  传统的 Jupyter Notebook 不适合生产环境，因为：

    *   隐藏状态和乱序执行可能导致不可预测的结果

    *   变量重定义会造成混淆，并使代码更难维护

    *   由于 JSON 格式，版本控制具有挑战性

    *   测试需要外部工具和额外的设置

2.  使用 Jupyter Notebook 的最佳实践：

    *   将代码封装在具有明确输入/输出的函数或类中

    *   避免在单元格间重定义变量

    *   定期清除输出并重启内核

    *   使用描述性变量名来跟踪数据转换

3.  marimo 通过以下方式提供了现代替代方案：

    *   将笔记本存储为纯 Python 脚本以实现更好的版本控制

    *   自动跟踪和更新单元格依赖关系

    *   防止在单元格间重定义变量

    *   支持多种导出格式以适应不同的用例

    *   通过标准 Python 测试工具实现轻松测试
