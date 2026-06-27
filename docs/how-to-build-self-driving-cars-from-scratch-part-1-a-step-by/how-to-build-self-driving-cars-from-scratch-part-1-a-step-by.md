# 从零开始构建自动驾驶汽车，第一部分：使用 Python 创建自动驾驶汽车的分步指南




## 第一部分




![](img/718d20ce84fac7438341e05f2ef2e553_1_0.png)




# 0. 引言

这是我关于如何从零开始构建自动驾驶汽车的三部分培训指南的第一部分。本指南附带一个包含模拟、Python脚本、图形及其他有用资源的代码库。在这个分步指南中，我将教你如何制作一个应用程序，你可以用它来创建一个模拟，让汽车学习如何在赛道上自主驾驶。以下是本指南内容的分解。

**汽车部分** 在这一部分，你将学习如何绘制汽车并用键盘控制它。你将使用一个名为 (https://pyglet.org/) 的Python多媒体库。这是你在本指南中将使用的唯一库。这是一个用于Python的跨平台窗口和多媒体库。它是一个功能强大且易于使用的Python库，用于在Windows、macOS和Linux上构建游戏和其他视觉丰富的应用程序。

**神经网络与遗传算法部分** 你将学习如何创建AI，将神经网络和遗传算法结合起来。你将学习如何为汽车添加传感器并获取其输出。为了防止未经训练的网络导致汽车碰撞，将使用遗传算法来训练汽车。这将帮助汽车在简单的赛道上行驶。

**挑战部分** 你将为系统添加一些挑战。赛道变得更加复杂，并将通过存储和检索汽车“大脑”来利用先前赛道的训练成果。

在本次培训结束时，你将能够创建自动驾驶汽车，这些汽车能够通过理解如何根据前方所见进行转向、加速和制动，在未知的赛道上行驶。由于自动驾驶汽车需要某种“大脑”，你知道我们需要一些AI（人工智能）。AI有多种形式，但在本指南中，你将使用一个神经网络，其权重由遗传算法调整。

[就业机会](https://www.turing.com/jobs)通常来自工作样本和具体技能，而非大学学位。因此，你需要足够好地学习实践方面。本指南不仅将帮助你学好并构建一个令人印象深刻的项目集，还将为你提供持续的帮助和支持。

有了这本书和我全天候（24/7）的专属帮助与支持团队，你无需担心任何事情。我帮助过许多Python开发者提升他们的自动化开发技能，开启成功的职业生涯，并获得[远程工作](https://vanhack.com/jobs)。我注意到，即使是最有抱负的初学者也可能遇到问题，例如无法决定从哪里开始。有时他们会在过程中完全迷失，因此需要进一步的帮助。

在第3章中，我解释了如何下载我的代码库，其中包含本指南中使用的所有Python脚本（代码）和模拟的更新。虽然我清楚地解释了本指南中使用的所有代码，但如果你需要进一步帮助，只需使用我在本指南末尾提供的支持链接。

事实是，每个人在学习和构建自动化开发的旅程中，都会在某个时刻需要帮助。我可以在后续的培训中为你提供更多挑战及其解决方案。

## 0.1. 入门

它是如何工作的？首先，培训中不会使用任何AI库。这意味着我们将从零开始构建一切。为此，以下条件将帮助你拥有Python或其他编程语言的初学者经验。

1.  你具备基本的数学技能。
2.  你对人工智能有浓厚的兴趣。
3.  你的计算机上至少安装了Python 3.12。

如果你的Python技能或数学技能有点生疏，别担心。即使只有基本的Python知识，你也应该能够跟上课程并学到很多东西。那么，要开始，请转到第3章下载本次培训所需的代码和其他资源。

## 0.2. 目标受众

将从本次培训中受益最多的学生是

1.  希望使用基本Python技能来编程自动驾驶汽车的开发者。
2.  希望通过从头构建来理解神经网络和遗传算法的开发者。

课程中没有练习。这是一个附带模拟和Python脚本的教程，这些资源在我的代码库中可供合法购买本书的学生使用。然而，我强烈建议你跟着我一起输入代码。在本指南的某些部分，会引用你应该查看的正确模拟，以检查你的进度。

## 0.3. 如何使用本指南

我建议在我们学习材料时跟着我一起编码。或者，你也可以在尝试自己编写代码之前，先彻底复习每一章的每个部分。一旦你确信自己理解了某个部分，就尝试自己编写代码。之后，将你的作品与我的进行比较。你可以通过找到并打开该部分提到的相关文件（如canvas.py、car.py和training.py）来完成此操作。使用Visual Studio或你选择的任何IDE打开这些文件，并评估你的代码与提供的示例相比如何。

## 0.4. 关于作者

我叫Bolakale Aremu，是一名软件工程师和培训师。我教初学者如何创建他们的第一个程序，并帮助专业人士更好地理解Python。我曾在许多公司工作过，包括飞利浦和微软。在我多年的经验中，我总是将软件工程与在职培训结合起来，现在你也将从中受益。

那么，你准备好深入了解神经网络和遗传算法了吗？如果是，我祝你好运！

## 0.5. 所需工具

首先，你必须下载并安装[Python 3.12.2](https://www.python.org/downloads/)或更高版本 (https://www.python.org/downloads/)。我强烈建议你同时安装[Visual Studio编辑器](https://code.visualstudio.com/download) (https://code.visualstudio.com/download)。或者，你现在就可以安装[Pycharm IDE](https://www.jetbrains.com/pycharm/download/) (https://www.jetbrains.com/pycharm/download/)来开始。你将在这里编写你的代码。

它们非常容易安装，并且预装了许多开发者工具。YouTube上有大量关于如何安装和使用最新版本Visual Studio和Pycharm的视频。一旦你安装了其中一个IDE，你就可以开始了！

# 1. 神经网络与遗传算法

每个AI系统都由一个或多个组件构成。对于本课程，我需要做出两个重要决定。本课程中的汽车将配备5个传感器，用于观察前方和周围环境。第一个问题是：我们如何将传感器输出转换为汽车控制指令（图1.1）？

![](img/718d20ce84fac7438341e05f2ef2e553_13_0.png)

图1：我们如何将传感器输出转换为汽车控制指令

其次，我们用什么来让汽车变得更智能？

让我们从第一个问题开始。如果图1.2左侧的黄色圆圈是汽车传感器，右侧的紫色圆圈是汽车控制指令（如加速和转向），那么我们需要某种反射系统，使得当传感器被触发时，相应的汽车控制指令就会被激活。

![](img/718d20ce84fac7438341e05f2ef2e553_14_0.png)

图1.2：传感器输出与汽车控制指令

例如，如果传感器2被触发，汽车应该朝某个方向转向。为了实现这一点，输入和输出需要连接起来。实际上，每个输入都会连接到每个输出。这些连接被称为

![](img/718d20ce84fac7438341e05f2ef2e553_14_1.png)

图1.3：这些连接被称为权重

那么，计算输出需要做什么呢？例如，要计算输出0（顶部的紫色圆圈），每个输入都会乘以连接到该输出的权重。所有这些值的总和用于激活输出0。这个过程被称为前馈。你将在后面的章节中看到具体的工作原理。

如果所有权重都具有相同的值，这个网络中就不会发生任何有趣的事情。但一旦权重具有不同的值，某些输入就会以不同的方式影响某些输出。每辆车都将拥有自己的神经网络。图1.4。

![](img/718d20ce84fac7438341e05f2ef2e553_16_0.png)

图1.4：每辆车都获得自己的神经网络

因此，当模拟开始时，所有网络权重都将被完全随机化。这将使所有汽车对其传感器输入做出不同的响应。有些会绕圈行驶，有些根本不会动，也许其中一辆车会纯靠运气开到终点。谁知道呢？这听起来像个笑话，但事实并非如此。这是你需要了解的关于AI的第一件事。AI系统不是魔法，但它们也不像纯数学算法那样可预测。

你将学到的大部分内容是纯粹的数学，但由于使用了大量的随机性，每次启动模拟时，事物的行为都会有所不同。所以，如果你的汽车与我的汽车表现略有不同，别担心，这完全正常。所以，请在稍后用AI训练你的汽车时记住这句话：

> 够好就是足够好。
> 没有完美。

说到训练，那是如何工作的？只有当所有汽车都关闭引擎后，学习才能开始！这与人类的学习方式不同。图1.5。

![](img/718d20ce84fac7438341e05f2ef2e553_17_0.png)

图1.5：在赛道上训练汽车

人类在活着的时候学习。撞一次头，下次你就会更注意。对于汽车，情况会有所不同。只有当所有汽车都关闭引擎后，学习才能开始。当前一代的汽车将不会从中受益。在一个未经训练的网络中，汽车会随机响应输入。我们唯一能控制的是网络中的权重。那么，什么时候是调整这些权重的时候呢？

嗯，模拟将由称为“轮次”的迭代组成。每一轮，若干辆汽车将行驶直到它们关闭引擎。当所有引擎都关闭后，系统将进入第二轮。这个过程会重复，但你已经知道这幅图中缺少了什么：学习！

![](img/718d20ce84fac7438341e05f2ef2e553_18_0.png)

图1.6：轮次

在每一轮之间，遗传算法会选取最成功的汽车，并从这批汽车中创建新的汽车。这个过程被称为进化，将在后面的章节中详细解释。你现在需要知道的是以下内容。每一轮之后，网络会被排序。最好的网络出现在列表顶部。所有汽车网络的权重将被序列化为扁平列表。每个列表被称为一个染色体。图1.7。

![](img/718d20ce84fac7438341e05f2ef2e553_19_0.png)

图1.7：新网络是如何创建的

最好的染色体将被用作父代来创建后代。后代将是父代染色体的混合体。从后代中，将创建新的网络。它们将作为下一轮汽车的大脑。这个过程会重复，直到达到目标。

但目标是什么？嗯，由于人工智能没有唯一的结果，目标也不是固定的。我们让汽车训练，直到我们在键盘上按下退出键。那么，让我们达成一个协议。如果至少有四辆汽车到达终点，我们就说训练达到了目标。

![](img/718d20ce84fac7438341e05f2ef2e553_20_0.png)

图1.8：一次达到目标的训练：4辆汽车到达终点

你稍后会明白为什么四辆汽车就足以让系统进入我们可以定义的最终目标。最终目标是让四辆汽车自主驾驶图1.9所示的赛道。

![](img/718d20ce84fac7438341e05f2ef2e553_20_1.png)

图1.9：用于测试驾驶的赛道

这条赛道不会在训练中使用。这回答了你可能有的另一个问题。

系统是学习赛道地理，还是学习如何应对道路？

这个问题的答案是，系统将学习如何应对道路。原因是这样的。如果系统学习了一条赛道的地理，它将无法将该知识用于不同的赛道。但当汽车学会如何应对道路上的弯道时，即使它们以前从未见过，也能驾驶任何赛道。但在我们能够训练汽车之前，我们需要汽车。

在下一章，你将从建造一个停车场并在上面驾驶一辆汽车开始。

# 2. 汽车力学

## 2.1. 停车场

自动驾驶汽车有四个主要部分需要我们创建。首先，汽车需要控制指令来加速和转向。自动驾驶汽车需要感知环境。为此，它使用传感器来判断自己是否在道路上。传感器需要通过神经网络连接到控制指令，而网络需要通过使用遗传算法来学习。这在图2.1中有所说明。

![](img/718d20ce84fac7438341e05f2ef2e553_23_0.png)

图2.1：自动驾驶汽车的四个主要部分：控制指令、传感器、神经网络和遗传算法

在本章中，我们将创建汽车并让它在停车场上行驶。第一个版本将使用键盘来控制汽车。正如你已经知道的，本课程不会使用任何AI库，但我们需要一些库来创建窗口和绘制图形。为此，我选择了Pyglet。

Pyglet是Python的跨平台窗口和多媒体库。它是一个功能强大且易于使用的Python库。开发者使用它在macOS、Windows和Linux上构建游戏和其他视觉丰富的应用程序。Pyglet支持窗口、鼠标和键盘、操纵杆、控制器、显示图像和视频，以及播放声音和音乐。

要安装Pyglet，请在macOS上打开终端，或在Windows操作系统上打开命令提示符（cmd）。这里有一个YouTube视频链接，教你如何安装Pyglet：我将使用pip来安装它。所以，我在Visual Studio（VS）底部打开终端，并输入以下代码：

```
pip install pyglet
```

![](img/718d20ce84fac7438341e05f2ef2e553_24_0.png)

现在Pyglet已经安装好了，我们将开始编写代码。我建议你跟着我一起写。你可以将你的代码完全放在与我相同的行中。或者，从你在第3章下载的压缩文件夹中找到一个名为`car`的文件夹。从这个文件夹中，在你的Visual Studio（或你使用的任何IDE）中打开以下模块：`car.py`和`parking_lot.py`。在跟随本指南的同时研究这些代码。

现在，我们将从构建一个窗口、设置渲染器并绘制一辆汽车开始。我们首先要做的就是创建一个用于绘制的画布。因此，我们在VS中创建一个新文件并为其命名。

Pyglet应用程序的基础是窗口类。我导入它（第1行）并从中派生出画布子类（第10行）。

```python
from pyglet.window import Window
class Canvas(Window):
```

我添加一个类初始化器，并从父类调用init（第10、13和14行）。

```python
class Canvas(Window):
    def __init__(self):
        super().__init__()
```

我创建一个属性，允许我停止模拟，并设置窗口尺寸（第15、16和17行）。

```python
self.is_simulating = True
self.width = 960
self.height = 540
```

我创建一个方法来启动模拟（第23行）。

```python
def simulate_generation(self):
```

Pyglet有一个内置的渲染循环，但我不会使用它，因为那会使画布类成为应用程序的控制器。相反，我希望模拟从其他地方控制。一旦你开始将神经网络添加到系统中，你就会看到这种方法的好处。因此，我使用一个无限循环进行模拟，该循环将在一轮训练结束或按下Escape键时终止。

我还测量时间（第26行）：

```python
last_time = time.perf_counter()
```

并导入time（第6行）。

```python
import time
```

我创建游戏循环（第27行）。

```python
while self.is_simulating:
```

现在，我为自定义渲染循环创建一些样板代码（第28到33行）。

```python
elapsed_time = time.perf_counter() - last_time
if elapsed_time > self.frame_duration:
    last_time = time.perf_counter()
    self.dispatch_events()
    self.update(elapsed_time)
    self.draw()
```

如果你曾经使用过游戏引擎，你会认出这段代码。它将计算自上一帧以来经过了多少时间。如果时间超过帧持续时间，它就会调用更新和绘制。如果你以前没有见过这样的代码，别担心，你很快就会明白它的作用。

我将帧时间定义为一个类变量（第11行）。

```python
frame_duration = 1 / 60
```

这将每秒更新和绘制60次。

现在，我创建update方法并传递（第35和36行），以及draw方法（第38、39和42行）。

```python
def update(self, delta_time):
    pass

def draw(self):
    self.clear()
    self.flip()
```

最后，我监听escape键以终止模拟（第44到47行）。

```python
def on_key_press(self, symbol, modifiers):
    if symbol == key.ESCAPE:
        self.is_simulating = False
        print("Simulation aborted.")
```

在第2行，我导入key。

```python
from pyglet.window import key
```

这应该就能奏效了。

现在，我将创建一个名为training.py的主脚本并启动模拟（第1、3和5行）。

```python
from canvas import Canvas
canvas = Canvas()
canvas.simulate_generation()
```

当我执行代码时，应该会出现一个窗口。现在，我将通过在VS底部的终端上运行training模块来测试代码，如下所示：

```bash
python training.py
```

![](img/718d20ce84fac7438341e05f2ef2e553_29_0.png)

图A 用于绘制汽车的背景

成功了！现在，我通过按escape键关闭窗口。此时，我们现在有了一个可用于绘制的窗口。但有一个小警告。该应用程序使用一个从第27行开始的无限循环：

```python
while self.is_simulating:
```

因此，在测试应用程序后，务必使用escape键关闭它，以节省电力并防止计算机过热！

现在我们可以在这个背景上绘制一辆汽车。首先，在你的项目中创建一个名为images的文件夹。打开你在第3章下载的文件夹。在这里，你将找到训练所需的所有资源。

你此刻需要的资源在这个文件夹中：打开这个文件夹并将这些图像下载到项目中的image文件夹：图2.4显示了它在Visual Studio中的样子。

![](img/718d20ce84fac7438341e05f2ef2e553_30_0.png)

我将从显示背景开始。在training.py模块的第4行，我组合图像路径。

```python
track_image_path = os.path.join("images", "parkinglot.png")
```

我将图像路径解析到画布（第6行）。

```python
canvas = Canvas(track_image_path)
```

画布类在第13行接收路径（尚未完成）。

```python
def __init__(self, track_image_path):
```

Pyglet使用批处理来优化渲染过程。我创建的第一个批处理是用于背景的（参见第18行）。

```python
self.background_batch = Batch()
```

在课程中，我不断向批处理中添加元素。第一个是绘制背景的精灵（第20行）。

```python
self.track_image_sprite = Sprite(image.load(track_image_path),
                                 batch=self.background_batch)
```

注意精灵被添加到背景批处理中：

```python
batch=self.background_batch
```

现在，我导入image、batch和sprite（第3、4和5行）。

```python
from pyglet import image
from pyglet.graphics import Batch
from pyglet.sprite import Sprite
```

现在我绘制批处理（第40行）。

```python
self.background_batch.draw()
```

现在，我通过在VS底部的终端上运行training模块来测试应用程序：

```bash
python training.py
```

![](img/718d20ce84fac7438341e05f2ef2e553_32_0.png)

图A 停车场被添加到我们的背景中

成功了！一个停车场被绘制出来，现在我可以在上面放置汽车了。本课程将使用五辆随机绘制的汽车。现在，我将在屏幕上放置一辆。我在training.py模块中创建汽车图像的路径并将其传递给canvas（第4、5和6行）。

```python
track_image_path = os.path.join("images", "parkinglot.png")
car_image_paths = [os.path.join("images", f"car{i}.png") for i in range(5)]
canvas = Canvas(track_image_path, car_image_paths)
```

接下来，我在canvas.py模块中接收它们（第13行），

```python
def __init__(self, track_image_path, car_image_paths):
```

并从中创建图像（第21行）

```python
self.car_images = [image.load(c) for c in car_image_paths]
```

但我还不会为它们创建精灵。我将创建一个新模块来处理所有汽车功能：

在car.py的第1行，我导入sprite。在第3到4行，我创建了汽车类，它接收一个图像和一个批处理来创建一个汽车精灵。汽车图像是50x50像素，所以我像第5和6行所示那样将旋转点设置为图像中心。然后在第7和8行，我创建精灵。

```python
from pyglet.sprite import Sprite
class Car:
    def __init__(self, image, batch):
        image.anchor_x = 25
        image.anchor_y = 25
        self.body = Sprite(image, batch=batch)
        self.body.x, self.body.y = 480, 260
```

Pyglet的坐标系将零点放在窗口的左下角。这辆车将显示在屏幕中心。我现在就可以测试这个了。每一轮模拟都会在屏幕上放置新的汽车。但首先，我为汽车创建一个批处理（canvas.py模块的第19行）。

```python
self.cars_batch = Batch()
```

我创建一个汽车列表并添加一辆车（第24和25行）：

```python
self.car_sprites = []
self.car_sprites.append(Car(random.choice(self.car_images), self.cars_batch))
```

我导入random和car（第7和8行）：

```python
import random
from car import Car
```

我绘制汽车徽章（第41行）。

```python
self.cars_batch.draw()
```

现在，让我们通过运行这个来测试一切

```bash
python training.py
```

![](img/718d20ce84fac7438341e05f2ef2e553_35_0.png)

图A 汽车被添加到屏幕上

非常好！我们的车在这里。注意，即使只有一辆车，画布也有一个汽车列表：

```python
self.car_sprites = []
```

这将使在屏幕上放置多辆汽车变得容易。当我们开始训练系统时。在下一节中，你将使用光标键控制汽车。

## 2.2. 键盘控制

要用键盘控制汽车，我必须向画布添加一个键盘处理器，以检查是否有键被按住。一旦汽车开始自主驾驶，执行此操作的代码将被删除。我将用此命令标记这些行：#ToDO

从Visual Studio或你正在使用的任何其他IDE中，打开一个名为你从第3章下载的压缩文件夹的文件夹。此文件夹包含模块training.py和images文件夹。在遵循本指南时，请研究这些模块中的代码。

现在，我向canvas.py添加一个键盘处理器（第22和23行）：

```python
self.keyboard = key.KeyStateHandler() # TODO: remove keyboard control
self.push_handlers(self.keyboard) # TODO: remove keyboard control
```

现在，让我们在car.py类中创建一个update方法（第16行）。

```python
def update(self, delta_time, keyboard): # TODO: remove keyboard control
```

我可以使用键盘处理器来加速汽车。我们将使用的神经网络的输出范围在-1和1之间。对于这个测试情况，我将其设置为0（第19行）。

```python
acceleration = 0.0
```

## 2.3. 越野 - 赛道二值矩阵

当汽车驶离道路时，需要关闭引擎。为此，我将使用以下规则：道路呈灰色，其红、绿、蓝RGB值均为75。参见图2.13。

![](img/718d20ce84fac7438341e05f2ef2e553_47_0.png)

图 道路颜色的RGB值

当汽车中心下方的像素呈现此灰色时，即认为汽车在道路上。因此我需要分析赛道图像。为此我将使用Pyglet的原始图像数据，参见图2.14。

### 像素访问

要访问图像的原始像素数据：

```
rawimage = pic.get_image_data()
```

（如果图像刚加载，此操作会非常快；但若图像已是纹理，则会发生相对耗时的读回操作）。像素可作为字符串访问：

```
format = 'RGBA'
pitch = rawimage.width * len(format)
pixels = rawimage.get_data(format, pitch)
```

"format"字符串由表示各颜色分量字节顺序的字符组成。例如，若rawimage.format为'RGBA'，则包含四个颜色分量：红、绿、蓝、透明度，按此顺序排列。其他常见格式字符串包括'RGB'、'LA'（亮度、透明度）和'I'（强度）。

图像的"pitch"指一行中的字节数（此值可能大于构成图像宽度所需的字节数，常见于字对齐情况）。若"pitch"为负值，则图像行从上到下排列；否则从下到上排列。

使用*ImageData.format*和*ImageData.pitch*中给定的格式和pitch检索数据可避免

图 Pyglet原始图像数据：https://pyglet.readthedocs.io/en/latest/modules/image/index.html#pixel-access

我将分析赛道图像并创建一个由0和1组成的矩阵（图2.15）。1表示汽车在道路上，0表示汽车驶离道路。我称此矩阵为二值地图矩阵，汽车可查询其坐标。

但当按住上箭头键时，我将其设为1.0（第21-22行）。

```
if keyboard[key.UP]:
    acceleration = 1.0
```

我导入key模块（第2行）。

```
from pyglet.window import key
```

我们汽车的规则是：任何大于0的值都会使速度增加0.1（第28-29行）。

```
if acceleration > 0:
    self.speed += 0.1
```

但我们还没有速度属性。我来添加它（第13行）。

```
self.speed = 0.0
```

我将速度添加到汽车位置（第39行 - 未完成）。

```
self.body.x += self.speed
```

我在canvas.py的update函数中为所有汽车调用update函数（第38-39行）。

```
for car_sprite in self.car_sprites:
    car_sprite.update(delta_time, self.keyboard)
```

这看起来可行。我将通过在终端输入以下命令进行测试：

```
python training.py
```

![](img/718d20ce84fac7438341e05f2ef2e553_38_0.png)

图 按下上箭头键时汽车向右移动

要移动汽车，别忘了按键盘上的上箭头键。这很棒，但即使我不按住上箭头键，汽车仍会持续移动。

注意

我将添加一些摩擦力来减慢汽车速度（第18行）。

```
self.speed -= 0.05
```

但这会导致负速度。我用以下代码防止这种情况：

```
if self.speed < 0:
    self.speed = 0.0
```

我将在终端再次测试：

```
python training.py
```

注意

非常好！现在汽车可以加速，不加速时也能减速。但转向呢？我将使用左箭头和右箭头键实现。我将默认转向位置设为0（第20行）。

```
steer_position = 0.0
```

使用左箭头键时，设为-1（第23-24行）。

```
if keyboard[key.LEFT]:
    steer_position = -1.0
```

使用右箭头键时，设为1（第25-26行）。

```
elif keyboard[key.RIGHT]:
    steer_position = 1.0
```

然后我将转向位置应用于汽车旋转（第14行）。

```
self.rotation = 0.0
```

旋转从0度角开始。我从旋转角度中减去负的转向位置，得到正值。角度将逆时针旋转，正如你在数学课上学到的那样（第37行 - 未完成）。

```
self.rotation -= steer_position * self.speed
```

我乘以速度是因为行驶更快的汽车旋转也更快——嗯，至少在某个点之前是这样。我将在课程后面再讨论这一点。还有一件事要做，就是将旋转应用于汽车精灵（第38行）。

```
self.body.rotation = -self.rotation
```

注意我必须取反旋转角度，因为Pyglet对正值使用顺时针旋转。让我通过再次运行training.py展示效果：

```
python training.py
```

注意

哎呀！你看到发生了什么吗？汽车绕其中心旋转，但汽车位置没有遵循旋转方向。要让汽车朝其指向的方向移动，可按图2.8所示方法实现。

![](img/718d20ce84fac7438341e05f2ef2e553_41_0.png)

图 如何让汽车朝其指向的方向移动

首先需要角度，即旋转角度。获得角度后，可用力来更新x和y坐标。这个力就是汽车速度。计算过程是怎样的？让我在代码中展示。

x将通过乘以旋转角度的余弦值更新，y通过乘以正弦值更新（第39-40行 - 尚未完成）：

```
self.body.x += self.speed * math.cos(math.radians(self.rotation))
self.body.y += self.speed * math.sin(math.radians(self.rotation))
```

注意正弦和余弦函数期望弧度制角度，因此我在第39-40行进行转换。我导入math模块并执行代码（第3行）。

```
import math
```

现在我在终端运行training.py：

```
python training.py
```

注意

成功了！但注意汽车速度没有限制。我将限制为6.0，并创建一个最大速度的类变量（第6行）。

```
max_speed = 6.0
```

我限制速度（第31-32行）。

```
if self.speed > self.max_speed:
    self.speed = self.max_speed
```

现在我在终端运行training.py：

```
python training.py
```

注意

这很有效。看起来很棒，但我可以改进动画效果。你可能注意到update方法接收了delta_time参数（第16行），但并未使用。

```
def update(self, delta_time, keyboard):
```

那么delta_time有什么用呢？动画由帧组成。如果这些帧以固定间隔出现，就会被感知为电影。问题是计算机同时在做其他事情，这意味着帧可能不会以固定间隔显示。这会导致动画卡顿，看起来很不舒服。

![](img/718d20ce84fac7438341e05f2ef2e553_43_0.png)

图 动画由帧组成。如果这些帧以固定间隔出现，就会被感知为电影

图2.10显示一辆汽车。如果它以恒定速度移动，我们的眼睛会期望它出现在红色方框的位置。

![](img/718d20ce84fac7438341e05f2ef2e553_44_0.png)

图 当汽车以恒定速度移动时，我们的眼睛期望它出现在红色方框的位置

但由于延迟，它可能出现在蓝色方框的位置。

![](img/718d20ce84fac7438341e05f2ef2e553_44_1.png)

图 由于延迟，汽车可能出现在蓝色方框的位置

幸运的是，这个问题有简单的解决方案。我们知道自上一帧以来经过的确切时间，因为我们已经计算过了（参见canvas.py模块第30行）。

```
elapsed_time = time.perf_counter() - last_time
```

经过的时间称为Delta time，会传递给所有update函数。让我展示如何使用它来获得平滑动画。Delta time应约为1/60秒，我将其乘以60得到约1的值（car.py模块第17行）。

```
render_speed = delta_time * 60
```

我在将转向位置应用于旋转时使用渲染速度（更新car.py模块第37行，在末尾添加* render_speed）。

```
self.rotation -= steer_position * self.speed * render_speed
```

更新汽车位置时（更新第39-40行，为x和y位置都添加* render_speed）。

```
self.body.x += self.speed * render_speed * math.cos(math.radians(self.rotation))
self.body.y += self.speed * render_speed * math.sin(math.radians(self.rotation))
```

现在我测试代码。运行python

注意

这很有效。现在动画在我的电脑上非常流畅。使用Delta time的另一个优势是，无论计算机速度如何，汽车在不同系统上看起来都以相同速度行驶。汽车动画已完成，但如你所见，汽车可以驶离赛道并离开屏幕。

![](img/718d20ce84fac7438341e05f2ef2e553_46_0.png)

图 汽车驶离道路

开始时我问自己：当汽车驶离道路时会发生什么？它们应该能够倒车重试吗？我选择在汽车驶离道路时关闭引擎。但什么是"驶离道路"？在下一节中，你将学习如何判断汽车是否在道路上。

### 使用0和1矩阵对赛道图像进行图形分析

此时，关于赛道唯一已知的信息就是文件名。

Training.py（第4至6行）：

```python
track_image_path = os.path.join("images", "parkinglot.png")
car_image_paths = [os.path.join("images", f"car{i}.png") for i in range(5)]
canvas = Canvas(track_image_path, car_image_paths)
```

从Visual Studio或你正在使用的任何其他IDE中，打开你在第3章下载的压缩文件夹中命名的文件夹。该文件夹包含模块training.py和images文件夹。在遵循本指南时，请研究这些模块中的代码。

现在，我将创建一个新类来保存所有赛道信息，如赛道文件名及其二进制矩阵。因此，我创建模块racetrack.py，其中包含Track类（第5行）。

```python
class Track:
```

初始化器将加载赛道（第6和7行），

```python
def __init__(self):
    self.track_image = image.load(os.path.join("images", "parkinglot.png"))
```

并获取像素作为RGBA字节组（第8和9行）。

```python
pitch = self.track_image.width * len("RGBA")
pixels = self.track_image.get_data("RGBA", pitch)
```

我需要导入image和os。我还需要导入itertools以能够以4字节为一组进行迭代（第1至3行）。itertools随Python 3.12.2预装，因此你无需担心。

```python
from pyglet import image
import os
import itertools
```

现在我可以将RGBA像素转换为扁平的二进制列表，并从中创建一个二维矩阵（第10和11行）。

```python
map = [1 if b == (75, 75, 75, 255) else 0 for b in itertools.batched(pixels, 4)]
self.map_matrix = [map[n:n + self.track_image.width] for n in range(0,
    self.track_image.width * self.track_image.height, self.track_image.width)]
```

映射矩阵以二进制格式表示赛道。该矩阵高540行。我将打印矩阵中间的一行（第12行——在你下载的最终代码中未显示）。

```python
print(self.map_matrix[270])
```

好的，是时候使用这个类了。首先，training.py脚本需要创建一个Track实例。我导入Track（training.py第3行）。

```python
from racetrack import Track
```

我不再传递图像路径，而是将Track实例传递给Canvas（training.py第6行）。

```python
canvas = Canvas(Track(), car_image_paths)
```

Canvas.py现在接收一个Track（canvas.py第13行）。

```python
def __init__(self, track, car_image_paths):
```

赛道图像精灵现在可以直接使用Track实例中的图像（canvas.py第21行）。

```python
self.track_image_sprite = Sprite(track.track_image,
    batch=self.background_batch)
```

让我们看看一切是否仍然像以前一样工作。

运行python training.py。

一切仍然正常。查看图2.16中的终端。赛道矩阵（1和0）包含了汽车需要知道其是否在道路上的信息。

图2.16：显示赛道矩阵的终端

现在，在racetrack.py模块中，我创建一个辅助函数来查询矩阵（第13至15行）。

```python
def is_road(self, x, y):
    if x < 0 or x > 960 or y < 0 or y > 540:  # x和y超出边界总是返回False
        return False
```

如果x和y在边界内，如果坐标代表道路，我返回true（第16行）。

```python
    return self.map_matrix[int(y)][int(x)] == 1
```

好的。Track类现在可以提供道路信息，我们可以用它来关闭汽车引擎。car.py类需要知道引擎是否正在运行（第15行）。

```python
self.is_running = True
```

我还会在汽车更新方法中检查is_running属性（第21至35行）。

```python
if self.is_running:
    acceleration = 0.0
    steer_position = 0.0
    if keyboard[key.UP]:
        acceleration = 1.0
    if keyboard[key.LEFT]:
        steer_position = -1.0
    elif keyboard[key.RIGHT]:
        steer_position = 1.0
    if acceleration > 0:
        self.speed += 0.1
        if self.speed > self.max_speed:
            self.speed = self.max_speed
```

当引擎关闭时，我将降低汽车速度（第38和39行）。

```python
else:  # 引擎关闭
    self.speed -= 0.05 * self.speed
```

注意我将摩擦力乘以汽车速度。这将使汽车快速减速。转向位置变量现在只在引擎运行时创建（第23行），但它用于旋转计算。因此，我将行`self.rotation -= steer_position * self.speed * render_speed`移动到上面的if块（第37行）。

汽车类获得一个关闭引擎的方法（第48和49行）。

```python
def shut_off(self):
    self.is_running = False
```

我现在可以检查汽车是否在道路上以关闭引擎。Track被传递给canvas.py，我将其存储在对象中（第15行），

```python
self.track = track
```

并在canvas更新方法中使用它（第41至43行）。

```python
if car_sprite.is_running:
    if not self.track.is_road(car_sprite.body.x, car_sprite.body.y):
        car_sprite.shut_off()
```

这应该能解决问题。让我们测试一下。在终端运行`python training.py`。

是的！非常好。汽车现在在驶离道路时会关闭引擎。很酷的是，二进制映射矩阵也可以在本课程后面供汽车传感器使用。随着代码开始变得有点复杂，这可能是提醒你下载第3章完成代码的好时机。例如，你现在处于第2章的第3节。如果你想将你的代码与我的完成代码进行比较，请打开相应的文件夹。如果你想从某个章节开始时使用我输入的完全相同的代码，你可以用它来覆盖你的代码并从那里开始工作。

现在，如果你想在使用键盘的同时再玩一会儿汽车，现在是个好时机，因为在下一节中，我将用神经网络的第一个版本替换手动控制。

## 2.4. 轮次

一旦系统开始训练，它需要不止一辆汽车。由于我无法用键盘控制多辆汽车，我将用一个非常初级的神经网络版本替换手动控制。

从Visual Studio或你正在使用的任何其他IDE中，打开你在第3章下载的压缩文件夹中命名的文件夹。该文件夹包含模块training.py和images文件夹。在遵循本指南时，请研究这些模块中的代码。

首先，我创建模块network.py，因为它在上一章中不存在。AI的第一个版本不会很聪明，说得委婉一点。

首先，我导入random。FirstNetwork有一个方法，返回一个包含加速度值和随机转向位置的元组。（第1至5行）。

```python
import random

class FirstNetwork:
    def feed_forward(self):
        return 1.0, random.random() - 0.5
```

你已经可以看出这个网络将无法成功驾驶赛道，但它是测试屏幕上多辆汽车的一个良好开端。

现在，我将用网络替换键盘输入。在training.py中，我导入network（第3行）。

```python
from network import FirstNetwork
```

每辆汽车将获得自己的网络。我创建三个网络并将它们传递给模拟函数（第9至11行）。

```python
population_count = 3
networks = [FirstNetwork() for _ in range(population_count)]
canvas.simulate_generation(networks)
```

模拟函数现在接收一个网络列表（canvas.py第24行）。

```python
def simulate_generation(self, networks):
```

对于列表中的每个网络，我创建一辆汽车（第26行）。

```python
    for network in networks:
```

我将网络传递给汽车。

```python
        self.car_sprites.append(Car(network, random.choice(self.car_images),
            self.cars_batch))
```

汽车接收网络（car.py第7行）。

```python
def __init__(self, network, image, batch):
```

并存储它（第8行）。

```python
    self.network = network
```

我做的第一件事是从类中删除所有键盘控制。

为此，我删除第17行的keyboard。所以，不是

```python
def update(self, delta_time, keyboard):
```

我现在有

```python
def update(self, delta_time):
```

我还删除这一行：

```python
from pyglet.window import key
```

并删除这些行：

```python
if keyboard[key.UP]:
```

acceleration = 1.0
    if keyboard[key.LEFT]:
        steer_position = -1.0
    elif keyboard[key.RIGHT]:
        steer_position = 1.0

只要汽车在运行，我就从网络中获取加速度和转向位置。因此，我在第21行添加了：

```
acceleration, steer_position = self.network.feed_forward()
```

在测试之前，我还移除了所有键盘控制，因此删除了以下几行：

```
self.keyboard = key.KeyStateHandler()  # TODO: remove keyboard control
self.push_handlers(self.keyboard)  # TODO: remove keyboard control
```

我也从这一行中删除了self.keyboard：

```
car_sprite.update(delta_time, self.keyboard)  # TODO: remove keyboard control
```

现在我在第39行有了这个：

```
car_sprite.update(delta_time)  # TODO: remove keyboard control
```

这是一次重大的重构。让我们看看它是否有效。

运行python

观察

是的！非常好。三辆车以随机的转向位置移动，当它们驶出道路时，汽车引擎会关闭。

我接下来需要做的是创建模拟轮次的概念。当所有引擎都关闭时，模拟轮次将结束。

我希望在所有引擎都关闭时停止模拟轮次。

我统计汽车总数，并将引擎仍在运行的汽车数量设置为总数（第28和29行）：

```
self.population_total = len(self.car_sprites)
self.population_alive = self.population_total
```

并在while循环中使用它（第31行）。

```
while self.is_simulating and self.population_alive > 0:
```

在update方法中，我创建了一个正在运行的汽车列表并统计它们（第46和47行）。

```
running_cars = [c for c in self.car_sprites if c.is_running]
self.population_alive = len(running_cars)
```

这应该会在所有引擎关闭时结束模拟。

运行python

观察

是的。这很有效。当所有汽车引擎都关闭时，模拟轮次结束，应用程序自动关闭。这几乎完成了本章内容。你现在能够绘制和动画化汽车了。

但在开始本书的第二部分和第三部分关于神经网络和遗传算法的内容之前，我将在下一节提供一些模拟信息。

## 2.5. 抬头显示

此时，我想查看一些模拟信息，为此，我将创建一个抬头显示，也称为HUD。

每轮模拟都会实例化一个HUD。图2.17。

![图2.17：HUD（抬头显示）](img/718d20ce84fac7438341e05f2ef2e553_62_0.png)

这意味着我传递了轮次编号，该编号在下一轮之前不需要更新。

从Visual Studio或你正在使用的任何其他IDE中，打开一个以你在第3章下载的压缩文件夹命名的文件夹。该文件夹包含模块training.py和images文件夹。在遵循本指南时，请研究这些模块中的代码。

现在，我创建一个hud.py模块。在这个模块中，我导入Label到Pyglet，并创建Hud类（第1和3行）。

```
from pyglet.text import Label

class Hud:
```

初始化器接受模拟轮次编号和绘图批次。我还创建了HUD元素（第4到7行）。

```
def __init__(self, simulation_round, batch):
    self.round_label = Label(f"Round: {simulation_round}", x=20, y=520, color=(0, 0, 0, 255), batch=batch)
    self.population_label = Label(x=120, y=520, color=(0, 0, 0, 255), batch=batch)
    self.speed_label = Label(x=280, y=520, color=(0, 0, 0, 255), batch=batch)
```

该类获得一个更新种群和速度的方法（第9到11行）。

```
def update(self, alive, population, speed):
    self.population_label.text = f"{alive}/{population}"
    self.speed_label.text = f"Speed: {speed}"
```

在training.py脚本中，我创建了一个模拟轮次变量，并将其传递给simulate函数（第12和13行）。

```
simulation_round = 1
canvas.simulate_generation(networks, simulation_round)
```

现在，我在canvas.py中导入Hud（第9行）。

```
from hud import Hud
```

我为hud创建一个批次（第22行）。

```
self.overlay_batch = Batch()
```

我在training.py脚本中将模拟轮次传递给canvas.py第26行的模拟函数，并在那里接收它。

```
def simulate_generation(self, networks, simulation_round):
```

我在第27行创建hud实例时使用它。

```
self.hud = Hud(simulation_round, self.overlay_batch)
```

最后，我绘制批次，这应该会将hud添加到系统中（第58行）。

```
self.overlay_batch.draw()
```

在使用其update方法之前，我将测试它是否有效。

运行python

观察

它有效。模拟也显示了带有模拟轮次编号的hud。参见图2.18。

![图2.18：显示模拟轮次编号的HUD](img/718d20ce84fac7438341e05f2ef2e553_65_0.png)

让我更新种群和速度。显然，我只能显示一辆车的速度，所以我显示第一辆引擎仍在运行的汽车的速度。只要还有引擎在运行的汽车，hud就会更新（第51和52行）。

```
if self.population_alive > 0:
    self.hud.update(self.population_alive, self.population_total,
                    running_cars[0].speed)
```

注意第52行中的索引0。这里显示的是第一辆存活汽车的速度。

运行python

观察

这很有效。现在，系统已准备好添加神经网络。为此，需要一个挑战。

在本指南的第二部分，你将学习如何让汽车在图2.19所示的赛道上练习。

![图2.19：供我们汽车练习的赛道。](img/718d20ce84fac7438341e05f2ef2e553_66_0.png)

# 3. 如何下载模拟、Python脚本、图形和其他资源

## 3.1. 下载链接

这是你可以用来下载本指南中提到的所有模拟、Python代码、图形和其他资源的链接。这些资源将为本次培训提供更好的理解和实践。

https://drive.google.com/drive/folders/1t817kPmLPpoipnrVrLnKGHm_AZ2sTuc4?usp=sharing

或者，你可以使用这个短BIT.LY链接下载资源。

https://bit.ly/43DuwoK

## 3.2. 如何获得进一步帮助和支持

如果你需要进一步的帮助或支持，或者如果你想与我分享你的结果，请不要犹豫，使用下面的支持电子邮件地址发送你的请求。我会在12小时或更短时间内回复你。我保证。

## 3.3. 第二部分概述

在即将推出的本指南第二部分中，你将深入神经网络和遗传算法的复杂世界。通过这些强大的工具，你将引导汽车进行练习，并教会它们在各种赛道上自主驾驶的复杂艺术。

具体来说，你将在第二部分学习以下内容：

- 1. 首先，我们将为每条赛道添加一个覆盖文件，使其更有趣一些。
- 2. 神经网络：每辆汽车都有自己的神经网络，还是共享一个网络？
- 3. 汽车：我们将为汽车添加传感器。每个传感器将像雷达一样工作，测量到道路边缘的距离。
- 4. 赛道检查点定义在Json文件中。
- 5. 第二条赛道：汽车将学习在第二条赛道上移动。
- 6. 遗传算法：这是你一直等待的章节。在本章中，你将教汽车如何在赛道上驾驶。
- 7. 适应度：你将学习如何计算汽车的适应度函数。
- 8. 神经网络与遗传算法分离：你将学习如何在神经网络和遗传算法之间创建接口。你将了解进化。
- 9. 你将学习如何实现遗传算法的第一步：选择。
- 10. 你将了解交叉算子。
- 11. 你将学习网络如何收敛到局部最小值，以及遗传算法如何使用变异来摆脱它。
- 12. 调整系统：你将学习当汽车卡住且网络不再改进时如何调整系统。

所以，敬请期待并密切关注！本书的第二部分即将上市。你可以联系我了解详情，或持续关注亚马逊和其他零售渠道的发布公告。不要错过深入探索从零开始构建自动驾驶汽车的世界！

祝好，
Bolakale Aremu
AB Publisher LLC
ABPublisherLLC@gmail.com