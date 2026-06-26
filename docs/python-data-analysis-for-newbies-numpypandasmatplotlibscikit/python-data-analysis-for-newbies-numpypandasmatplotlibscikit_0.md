# Python 数据分析初学者指南：Numpy／pandas／matplotlib／scikit-learn／keras

## 1. 引言

感谢您选择本书。本书是一本使用 Python 编程进行数据分析的入门指南。本书面向以下读者：

1.  对机器学习和深度学习感兴趣。
2.  对使用 Python 编程感兴趣。
3.  对数据分析感兴趣。
4.  对使用`Numpy`/`Pandas`/`Matplotlib`/`ScikitLearn`感兴趣。
5.  不想费心搭建机器学习环境。
6.  不想为学习投入大量金钱。
7.  对新冠疫情和未来感到模糊的担忧。

我的许多朋友和熟人都曾雄心勃勃地开始数据分析，却满足于花费一整天时间搭建环境，然后在完成`MNIST`（手写数字图像数据集）和鸢尾花分类教程后，又忙于日常工作，将其搁置一段时间。

本书使用 Google 提供的免费 Python 执行环境来运行书中经过测试的源代码，让您能够通过编程实践来学习，无需花费时间搭建自己的环境。

本书专注于让初学者能够开始认真进行 Python 数据分析所需的最基本知识。我们的目标是，读完本书后，读者能够达成以下五个目标：

1.  能够使用深度学习库（`keras`）和机器学习库（`scikit-learn`），从任意数据构建和训练深度学习模型及机器学习模型，以进行训练和预测。
2.  能够使用`Pandas`代替 Excel 进行大规模数据处理。
3.  能够使用`Numpy`操作多维数组。
4.  能够使用`Matplotlib`自由绘制图表。
5.  能够对新冠病毒的传播进行简单的数据分析。

随着新冠病毒在全球蔓延，以及在这个前途未卜的时代里各种各样的报道，你们中的许多人可能不知道该相信什么，也不知道该如何应对。

但有一点是肯定的，根据个人如何利用远程办公创造的新空闲时间，个人的技能组合将出现显著差异，我们正进入一个赢家和输家分明的时代，这将在公司和劳动力市场中造成巨大的价值差异。

我相信，至关重要的是我们不要继续在焦虑状态下抱着模糊的恐惧，而是要通过数据分析，将每一个焦虑转化为一个可解决的问题，逐一解决，以便每个人都能选择自己的行动方针。

## 2. 免责声明

本文档所含信息仅供参考。因此，使用本书始终由读者自行承担风险并自行判断。使用本书中描述的 Google Colaboratory，需在读者审阅 Google 的服务条款和隐私政策后，自行承担风险。




## 3. 商标与注册商标

本手册中出现的所有产品名称通常为各自公司的注册商标或商标。™、® 等标识可能在文本中省略。

## 4. 反馈

尽管在编写本书时已尽最大努力，但您仍可能发现错误、不准确之处、误导性或令人困惑的语言，或简单的排版错误和疏漏。在此类情况下，我们将非常感谢您向以下地址提供反馈，以便我们改进未来版本。也欢迎对未来修订提出建议。联系方式如下。

Joshua K. Cage
joshua.k.cage@gmail.com

## 5. Jupyter Notebook

Jupyter Notebook 允许您运行本书中描述的代码，现已在 Google Colaboratory 上提供。您可以通过以下链接访问它，因此在阅读本书时请参考它（推荐使用 Chrome）。

[`drive.google.com/file/d/1G7_YFCGMqV2bfTmR82pSwqLkSxMfhTDh/view?usp=sharing`](https://drive.google.com/file/d/1G7_YFCGMqV2bfTmR82pSwqLkSxMfhTDh/view?usp=sharing)

## 6. GPU 环境 —— Google Colaboratory

多年前，为数据分析编写 Python 程序需要设置 UNIX 环境并编译各个库，这非常耗时。然而，如今 Continuum Analytics 提供了 Anaconda，这是一个用于科学计算的 Python 虚拟环境，可以使用安装程序和一组库轻松安装。如果您想在本地 PC（如 Windows 或 Mac）上设置 Python 环境，可以使用 Anaconda 轻松创建一个独立的 Python 环境。

然而，Anaconda 确实有其问题。您需要拥有自己的“本地 PC”。很少有新手用户家中拥有足够规格的 PC 来运行实际的机器学习或深度学习模拟。这会浪费大量时间。本书建议使用 Google Colaboratory (Colab) 环境中的 GPU。

Colab 使用一种名为 Jupyter Notebook 的工具（Anaconda 中也包含），通过 Web 浏览器在云端运行 Python（而且它是免费的！）。Colab 标准配备了 Pandas/Numpy/Matplotlib/Keras，这些库在本书中都会用到。这是一项很棒的服务，只要您有互联网连接，即使在没有电源的 PC 或平板电脑上，也可以随时随地进行机器学习项目。零风险入门，零成本设置，既然您已经拿起了这本书，您就可以在 Colab 中运行您的 Python 程序，并且您会惊讶于编写代码是多么容易，以及在 GPU 上运行深度学习 Python 程序是多么快速。

如果您没有 GMAIL 帐户，您需要通过点击[此处的链接](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp)创建一个。以下说明假设您已经拥有一个 gmail 帐户。

### 如何设置 Colab

(1) 当您访问 GMAIL 时，在屏幕右上角您会看到一个由九个方块组成的便当菜单，点击它，然后点击“云端硬盘”图标。

![](img/Image00002.jpg)

(2) 按下云端硬盘底部的“+ 新建”按钮，从菜单中选择“更多 >”，然后如果存在“Google Colaboratory”，则点击它，否则选择“关联更多应用”。

![](img/Image00003.jpg)
![](img/Image00004.jpg)
![](img/Image00005.jpg)

(3) 当显示“G Suite Marketplace”时，点击放大镜标志，在搜索应用的文本框中输入“Colaboratory”。请点击标志右下角的“+”按钮，然后在出现的屏幕上点击“安装”按钮。

请点击标志右下角显示的屏幕上的“安装”按钮。

![](img/Image00006.jpg)
![](img/Image00007.jpg)

(4) 系统可能会要求您重新登录，请继续。当出现“Google Colaboratory 现已连接到 Google 云端硬盘”的屏幕时，勾选“将 Google Colaboratory 设为默认应用程序”复选框，然后点击“确定”按钮。当看到“您已安装 Colaboratory”的模态窗口时，您就可以使用 Colab 了。现在，当您将带有 Colab 扩展名（`.ipynb` 文件）的文件上传到 Google 云端硬盘时，它应该默认在 Colab 中打开。

(5) 关闭模态窗口，再次点击“新建 +”按钮，然后选择“其他 >”应用。现在您可以选择“Google Colaboratory”。

![](img/Image00005.jpg)

(6) 当您选择 Google Colaboratory 时，将打开以下屏幕，但默认情况下，Colab 处于使用 CPU 的模式，这意味着运行深度学习需要更长时间。因此，转到“运行时”菜单，点击“更改运行时类型”，在“硬件加速器”部分选择“GPU”，然后点击保存按钮。

这里也可以使用 TPU，但要发挥其性能有点困难，而且对于大多数应用程序，GPU 和 GPU 之间的执行速度没有太大差异，因此本手册将使用“GPU”。

![](img/Image00008.jpg)
![](img/Image00009.jpg)

(7) 为确保 GPU 可用，请将以下代码复制到单元格中并运行它。您可以通过点击单元格左侧的播放按钮来执行它，也可以使用快捷键“Shift + Enter”。如果在执行结果中看到 `device_type: "GPU"`，则表示 GPU 已被识别。

```python
from tensorflow.python.client import device_lib
device_lib.list_local_devices()
```

输出：

```
[name: "/device:CPU:0"
device_type: "CPU"
memory_limit: 268435456
locality {}
incarnation: 8604083664829407890, name: "/device:XLA_CPU:0"
device_type: "XLA_CPU"
memory_limit: 17179869184
locality {}
incarnation: 18180926124650645506
physical_device_desc: "device: XLA_CPU device", name: "/device:XLA_GPU:0"
device_type: "XLA_GPU"
memory_limit: 17179869184
locality {}
incarnation: 18355618728471253196
physical_device_desc: "device: XLA_GPU device", name: "/device:GPU:0"
device_type: "GPU"
memory_limit: 11146783616
locality {
bus_id: 1
links {}
}
incarnation: 18112086373768308297
physical_device_desc: "device: 0, name: Tesla K80, pci bus id: 0000:00:04.0, compute capability: 3.7"]
```

## 7. 最小 MNIST 深度学习

那么，让我们继续使用 GPU 对数字图像进行字符识别的深度学习，以感受 GPU 的速度。输入以下代码来训练一个对 0 到 9 的 60,000 个数字进行分类的分类器，并构建一个模型，该模型查看图像并预测上面写的是 0-9 中的哪个数字。

i. 首先，运行下面的代码来导入深度学习库（`tensorflow`）

```python
### Import the required library
from __future__ import absolute_import, division, print_function, unicode_literals

### Import TensorFlow
import tensorflow as tf
```

ii. 加载 MNIST 数字图像数据。

```python
### Load MNIST data
(x_train, y_train), (x_test, y_test) = tf.keras.datasets.mnist.load_data()
```

iii. 让我们使用 numpy 和 matplotlib 来检查我们拥有什么样的数据。检查 MNIST 数据类型。

```python
print(type(x_train))
```

输出：

```
<class 'numpy.ndarray'>
```

MNIST 数据集是 `numpy.ndarray` 类型，它具有“shape”属性，因此通过打印形状，我们可以看到该数据结构存储了多少条记录。

```python
print(x_train.shape)
print(x_test.shape)

print(y_train.shape)

print(y_test.shape)
```

输出：

```
(60000, 28, 28)
(10000, 28, 28)
(60000,)
(10000,)
```




如上所示，`x_train.shape` 和 `x_test.shape` 分别包含 60,000 个 28 x 28 像素的训练数据集和 10,000 个 28 x 28 像素的测试数据集。我们还可以从 `y_train.shape` 和 `y_test.shape` 看到，训练数据有 60,000 个正确答案标签，测试数据有 10,000 个。

你也可以使用 `matplotlib` 绘图库从 `numpy.ndarray`（多维数组对象）中绘制图像。作为测试，让我们显示一个训练数据集的 28 x 28 像素图像。

```python
import matplotlib.pyplot as plt
plt.imshow(x_train[0])
```

输出：
![](img/Image00010.jpg)

这是一张图像，但我想你能认出它是数字 5。我还会展示与这张图像配对的正确答案标签。

```python
print(y_train[0])
```

输出：
```
5
```

我们看到了 5，这是我们通过图像识别出来的。然后我们将以同样的方式查看测试数据集。

```python
plt.imshow(x_test[0])
```

输出：
![](img/Image00011.jpg)

```python
y_test[0]
```

输出：
```
7
```

我们将使用 60,000 个训练数据集以及我们刚刚用来查看的配对正确答案标签 `x_train` 和 `y_train` 来训练一个深度学习模型，看看我们是否能从这个测试数据集中的图像 7 预测出数字 7。我们从以下代码开始，构建一个具有三个中间层的全连接神经网络。

```python
### 构建深度学习模型
model = tf.keras.models.Sequential([
    tf.keras.layers.InputLayer(input_shape=(784,)),
    tf.keras.layers.Dense(256, activation='relu'),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(128, activation='relu'),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(256, activation='relu'),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(10, activation='softmax')
])

### 编译并概览模型
model.compile(
    optimizer='adam',
    loss='categorical_crossentropy',
    metrics=['accuracy']
)

print(model.summary())
```

构建好的模型概览可以在以下代码中可视化。

```python
print(model.summary())
```

输出：
```
Model: "sequential_5"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
dense_14 (Dense)             (None, 256)               200960    
_________________________________________________________________
dropout_8 (Dropout)          (None, 256)               0         
_________________________________________________________________
dense_15 (Dense)             (None, 128)               32896     
_________________________________________________________________
dropout_9 (Dropout)          (None, 128)               0         
_________________________________________________________________
dense_16 (Dense)             (None, 256)               33024     
_________________________________________________________________
dropout_10 (Dropout)         (None, 256)               0         
_________________________________________________________________
dense_17 (Dense)             (None, 10)                2570      
=================================================================
Total params: 269,450
Trainable params: 269,450
Non-trainable params: 0
_________________________________________________________________
```

你可以看到，我们已经构建了一个拥有 269,450 个参数的模型。这是一个在 CPU 上训练所需时间合理的模型大小。

我们在训练之前对数据进行预处理。由于来自 (28, 28) 的二维数据无法直接输入到全连接神经网络，我们必须将数据重塑为来自 (784,) 的一维数据。此外，颜色信息（RGB）被归一化到 0 到 1 之间。

```python
### MNIST 数据预处理（将 28 x 28 像素展平为 784 以供输入）
x_train = x_train.reshape(60000, 784)
x_test = x_test.reshape(10000, 784)

### 转换为 float32 类型，以避免除以自身时出现真除错误
x_train = x_train.astype('float32')
x_test = x_test.astype('float32')

### 将数据归一化到 0 到 1 之间的 float32 类型
x_train /= 255
x_test /= 255

### 转换为分类数据（1 => [0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]）
y_train = tf.keras.utils.to_categorical(y_train, 10)
y_test = tf.keras.utils.to_categorical(y_test, 10)
```

我们将使用以下代码训练模型，`epochs` 是我们必须训练一个训练数据的次数，但目前我们将训练 20 次。

```python
model.fit(x_train, y_train, epochs=20)
```

输出：
```
Epoch 1/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.1362 - accuracy: 0.9586
Epoch 2/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.1105 - accuracy: 0.9673
Epoch 3/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0916 - accuracy: 0.9719
Epoch 4/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0784 - accuracy: 0.9767
Epoch 5/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0702 - accuracy: 0.9788
Epoch 6/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0647 - accuracy: 0.9805
Epoch 7/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0600 - accuracy: 0.9822
Epoch 8/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0579 - accuracy: 0.9830
Epoch 9/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0519 - accuracy: 0.9839
Epoch 10/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0489 - accuracy: 0.9852
Epoch 11/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0477 - accuracy: 0.9855
Epoch 12/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0436 - accuracy: 0.9865
Epoch 13/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0429 - accuracy: 0.9870
Epoch 14/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0417 - accuracy: 0.9880
Epoch 15/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0416 - accuracy: 0.9871
Epoch 16/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0377 - accuracy: 0.9887
Epoch 17/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0383 - accuracy: 0.9890
Epoch 18/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0363 - accuracy: 0.9888
Epoch 19/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0346 - accuracy: 0.9900
Epoch 20/20
1875/1875 [==============================] - 7s 4ms/step - loss: 0.0354 - accuracy: 0.9895
```



学习时间可能取决于访问速度和网络速度，但大约需要 3 分钟。得益于谷歌的 GPU，我们得以在极短时间内完成学习，而如果使用不具备此能力的本地电脑，则可能需要一整天。

准确率是一个百分比，表示我们答对的次数，范围从 0.0 到 1.0。1.0 意味着 100 次中答对了 100 次，而 0.9895 则表示在训练数据中，大约 100 次中答对了 99 次。你可以看到，正确率随着每个训练周期（epoch）的增加而提高，从第一个周期结束时的约 95%上升到第 20 次训练时的近 99%。顺便提一下，损失（loss）是神经网络输出与训练数据给出的正确答案之间的误差，用于评估神经网络的学习过程。在本章中，我们将使用直观易懂的正确率百分比来解释。在需要严格精度测量的研发等场景中，有时会使用混淆矩阵和 F 值来评估准确率。在最短 MNIST 深度学习章节中，我们只会介绍该方法的名称。

在我们刚才描述的训练中，你是在 60,000 个训练数据集上进行训练，并在这 60,000 个训练数据集上进行预测。这是机器学习和深度学习初学者的第一个绊脚石，但即使你对用于训练的数据进行预测，你也不知道对尚未见过的其他数据的正确率（即泛化性能）会是多少。

如果我们查看以下代码来评估模型在测试数据上的表现，会看到正确率是 0.9816。我们可以看到，在训练数据中的预测接近 99%，但当我们在测试数据上进行预测时，预测率下降了约 1%。在 MNIST 数据中，训练和测试数据集中的图像特征差异并不大，因此训练数据集和测试数据集的预测正确性。虽然数据集中的正确率百分比没有显示出很大差异，但在进行真实数据学习和预测的数据科学领域，训练数据和测试数据表现出完全不同性能的情况并不少见。

```
model.evaluate(x_test, y_test, verbose= 2 )
```

输出：

```
313/313 - 1s - loss: 0.0954 - accuracy: 0.9816[0.09539060294628143, 0.9815999865531921]
```

因此，我们将 60,000 个数据集拆分为 42,000 个训练数据和 18,000 个验证数据，仅使用 42,000 个数据进行训练，然后查看它是否能对模型未知的 18,000 个数据进行验证。我们称之为“留出法”（holdout）。在实现中，只需传递参数 `validation_split: 0.3`，即可将训练数据集的 30%，即 18,000 个数据用于验证，80%，即 42,000 个数据用于训练。

```
model.fit(x_train, y_train, epochs= 20 , validation_split= 0.3 )
```

输出：

```
Epoch 1/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0249 - accuracy: 0.9931 - val_loss: 0.0107 - val_accuracy: 0.9970Epoch 2/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0256 - accuracy: 0.9937 - val_loss: 0.0102 - val_accuracy: 0.9973Epoch 3/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0251 - accuracy: 0.9935 - val_loss: 0.0083 - val_accuracy: 0.9979Epoch 4/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0274 - accuracy: 0.9929 - val_loss: 0.0145 - val_accuracy: 0.9953Epoch 5/201313/1313 [==============================] - 7s 5ms/step - loss: 0.0227 - accuracy: 0.9933 - val_loss: 0.0099 - val_accuracy: 0.9969Epoch 6/201313/1313 [==============================] - 7s 5ms/step - loss: 0.0243 - accuracy: 0.9938 - val_loss: 0.0170 - val_accuracy: 0.9952Epoch 7/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0244 - accuracy: 0.9939 - val_loss: 0.0166 - val_accuracy: 0.9951Epoch 8/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0230 - accuracy: 0.9936 - val_loss: 0.0173 - val_accuracy: 0.9946Epoch 9/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0208 - accuracy: 0.9945 - val_loss: 0.0215 - val_accuracy: 0.9938Epoch 10/201313/1313 [==============================] - 8s 6ms/step - loss: 0.0215 - accuracy: 0.9942 - val_loss: 0.0177 - val_accuracy: 0.9953Epoch 11/201313/1313 [==============================] - 8s 6ms/step - loss: 0.0204 - accuracy: 0.9946 - val_loss: 0.0209 - val_accuracy: 0.9945Epoch 12/201313/1313 [==============================] - 8s 6ms/step - loss: 0.0237 - accuracy: 0.9943 - val_loss: 0.0251 - val_accuracy: 0.9932Epoch 13/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0207 - accuracy: 0.9949 - val_loss: 0.0262 - val_accuracy: 0.9935Epoch 14/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0241 - accuracy: 0.9938 - val_loss: 0.0234 - val_accuracy: 0.9937Epoch 15/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0201 - accuracy: 0.9948 - val_loss: 0.0255 - val_accuracy: 0.9937Epoch 16/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0223 - accuracy: 0.9945 - val_loss: 0.0271 - val_accuracy: 0.9929Epoch 17/201313/1313 [==============================] - 7s 5ms/step - loss: 0.0213 - accuracy: 0.9949 - val_loss: 0.0343 - val_accuracy: 0.9919Epoch 18/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0198 - accuracy: 0.9950 - val_loss: 0.0299 - val_accuracy: 0.9927Epoch 19/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0215 - accuracy: 0.9947 - val_loss: 0.0308 - val_accuracy: 0.9929Epoch 20/201313/1313 [==============================] - 7s 6ms/step - loss: 0.0235 - accuracy: 0.9946 - val_loss: 0.0397 - val_accuracy: 0.9906<tensorflow.python.keras.callbacks.History at 0x7f92e5fa1780>
```

我们在输出中增加了两个指标：`val_loss` 和 `val_accuracy`，它们是在 18,000 个训练数据上评估的值。我们看到，经过 20 次训练后，`val_accuracy` 也超过了 99%。

现在，让我们看看在使用 42,000 个训练数据训练的模型上，对训练数据集以外的数据（测试数据）进行预测时，我们的预测正确率如何。

```
model.evaluate(x_test, y_test, verbose= 2 )
```

输出：

```
313/313 - 1s - loss: 0.1341 - accuracy: 0.9811
```

当我们把 60,000 个训练数据拆分为 42,000 个训练数据和 18,000 个验证数据，然后用训练数据进行训练，并对另外 10,000 个测试数据进行评估时，正确率是 0.9811，也就是说，我们预测手写数字 100 次，有 98 次是正确的。你可以看到，我们已经构建了一个能够做到这一点的模型。

我们可以看到，正确率与我们刚才描述的用训练数据集进行训练和预测时相比，并没有太大差异（实际上略低）。

我们对此原因做了以下假设：
1) 训练数据集不足。→ 在 42,000 个训练数据的训练数据集中，是否无法捕捉到用于测试的 10,000 个训练数据集的特征（即训练数据缺乏多样性）？
2) 训练周期不足 → `validation_split` 将训练模型的数据量从 60,000 减少到 42,000，因此训练可能在正确率达到峰值之前就已完成？

我将从训练数据和测试数据中各随机显示 10 个样本来验证（1）是否成立。之前我在预处理中将 mnist 数据转换成了扁平格式，所以我现在重新加载它。

```python
import matplotlib.pyplot as plt
(xo_train, yo_train), (xo_test, yo_test) = tf.keras.datasets.mnist.load_data()

def plot_random10 (mnist_data, title):
    """ Get 10 randomly from mnist data and draw
    """
```




### 深度学习环境与图像识别

```python
fig = plt.figure(figsize=(28, 28), dpi=100)
fig.suptitle(title, fontsize=18, x=0, y=0.92)
for index, x in enumerate(mnist_data[np.random.choice(np.arange(0, len(mnist_data)), 10, replace=False)], 1):
    ax = fig.add_subplot(28, 28, index)
    plt.imshow(x)
plot_random10(xo_train, 'Train Set')
plot_random10(xo_test, 'Test Set')
```

输出：
![](img/Image00012.jpg)![](img/Image00013.jpg)

通过检查，我发现测试数据（Test Set）包含一些比训练数据（Train Set）更难辨认的字符。例如，测试集从右数第三个数据非常模糊，我无法确定它是 2 还是 3。

然后，为了验证假设 2），我将使用训练 100 个周期的结果进行预测。为节省篇幅，我们只展示第 100 次训练的结果。

```python
model.fit(x_train, y_train, epochs=100, validation_split=0.3)
```

输出：

```
1313/1313 [==============================] - 4s 3ms/step - loss: 0.0205 - accuracy: 0.9951 - val_loss: 0.1809 - val_accuracy: 0.9784
```

经过 100 次训练后，训练数据集的正确率为 0.9951，而验证数据集的验证准确率为 0.9784。看起来数据集对训练数据过拟合了（注：过拟合于训练数据，失去了泛化性能）。这些结果表明，假设（1）似乎更有道理。

现在，我们想解决下一个任务：使用训练好的模型进行预测。通过以下代码，我们可以使用测试数据进行图像识别。

```python
prediction = model.predict(x_test)
```

如果我们检查以下代码中的预测结果，结果是一个包含 10 个元素的数组，其中的实数范围从 0 到 1。数组中数值最大的索引就是预测的数字。（数组索引从 0 开始，但你不需要加 1，因为 MNIST 数字也是从 0 到 9 进行预测的。）

```python
print(prediction[0])
```

输出：

```
[1.4635492e-20 4.3042563e-11 7.6560958e-10 1.0590934e-11 5.7983397e-165.9631535e-21 2.1780077e-25 1.0000000e+00 3.7560503e-15 3.0590461e-11]
```

这种形式有点令人困惑，所以我们可以使用 numpy 的`argmax`函数直接返回最大值的数组下标。

```python
import numpy as np
print(np.argmax(prediction[0]))
```

输出：

```
7
```

你可以通过输出正确答案标签来判断这个预测是否正确。

```python
print(np.argmax(y_test[0]))
```

输出：

```
7
```

到目前为止，我们已经构建了一个 GPU 深度学习环境，甚至使用了深度学习库`tensorflow`来执行图像识别。我认为我们可能已经拥有了类似书籍中最快的 GPU 环境深度学习体验。然而，你们中的一些人可能能够运行代码，但不知道自己在做什么，但别担心，亚马逊在 Kindle 出版和新冠时代在线购物方面给了我们很大帮助，他们有一句公司格言叫“逆向工作法”，他们首先制作发布给客户的新闻稿。考虑到这一点，我们在本书中采用了“先习惯起来”的策略，快速浏览了几个你学习本书后将能够完成的示例。在下一章，我将开始解释 Python 的基础知识，并在此基础上深入 Python 数据分析的核心。

## 8. Python

在上一章中，我们从深度学习开始，这可能让你们中的一些人有点困惑，但别担心，我们将在本章重新开始，“从零开始”。首先，让我们讨论基本的 Python 语法。

### Hello Pythonic World!

Python 编程设计简洁，即使对于初学者来说也非常容易阅读和理解。如果你是一位使用过其他编程语言的读者，你会惊讶于用 Python 编写的相同代码是多么简洁和小巧。

首先，我想谈谈这个 Python 哲学。运行以下代码。

```python
import this
```

输出：

```
The Zen of Python, by Tim Peters
Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!
```

这是对 Python 设计哲学的描述。

首先，尝试以下代码来“热身”：“Hello Pythonic World!

```python
print("Hello Pythonic World!")
```

输出：

```
Hello Pythonic World!
```

然后运行以下程序：使用 Python 列表（`list`）显示 Python 哲学的英日翻译对照。我选择日语翻译是因为 pythonic 列表的第一个元素是关于“禅”哲学的。“禅”来自日本，“禅”基本上是寻找你是谁的真理。禅是禅宗的简称，大乘佛教的一个分支，或者是梵语单词 ध्यान (dhyāna, dhyana) 的音译，Zenna。

```python
pythonic_english_list = [
    "The Zen of Python, by Tim Peters",
    "Beautiful is better than ugly.",
    "Explicit is better than implicit.",
    "Simple is better than complex.",
    "Complex is better than complicated.",
    "Flat is better than nested.",
    "Sparse is better than dense.",
    "Readability counts.",
    "Special cases aren't special enough to break the rules.",
    "Although practicality beats purity.",
    "Errors should never pass silently.",
    "Unless explicitly silenced.",
    "In the face of ambiguity, refuse the temptation to guess.",
    "There should be one-- and preferably only one --obvious way to do it.",
    "Although that way may not be obvious at first unless you're Dutch.",
    "Now is better than never.",
    "Although never is often better than *right* now.",
    "If the implementation is hard to explain, it's a bad idea.",
    "If the implementation is easy to explain, it may be a good idea.",
    "Namespaces are one honking great idea -- let's do more of those!"
]

pythonic_japanese_list = [
    "Python 哲学　ティム・ピーターズ",
    "「綺麗さ」は「汚さ」よりも良い。",
    "「明示的」は「暗示的」よりも良い。",
    "「シンプル」は「複雑」よりも良い。",
    "「込み入っている」よりは「複雑」な方がマシ。",
    "「ネスト構造」より「フラットな構造」の方が良い。",
    "「密」より「疎」の方が良い。",
    "「読みやすさ」が重要。",
    "特殊なケースはルールを破るほど特別ではない。",
    "実用性は純粋さに勝る。",
    "エラーは静かに通過してはいけない。",
    "明示的に静かにしていない限りは。",
    "曖昧なコードがあった時、推測して突き進む誘惑に負けないで。",
    "１つだけ、できれば１つだけ明らかに良い方法があるはずだ。",
    "その方法はオランダ人でない限り最初はわからないかもしれない。",
    "今が一番良い。",
    "しかし「今」は、「たった今」には負ける。",
    "その実装を説明するのが難しければ、それは悪いアイデアだ。",
    "その実装を説明するのが簡単であれば、それは良いアイデアかもしれない。",
    "ネームスペース（名前空間）はとても素晴らしいアイデアなので、もっと使うべきだ。"
]

for english, japanese in zip(pythonic_english_list, pythonic_japanese_list):
    print(f'英語：{english}／日本語：{japanese}')
```

输出：




### Python 列表与哲学

| 英语：The Zen of Python, by Tim Peters／日语：Python 哲学　ティム・ピーターズ英语：Beautiful is better than ugly.／日语：「綺麗さ」は「汚さ」よりも良い。英语：Explicit is better than implicit.／日语：「明示的」は「暗示的」よりも良い。英语：Simple is better than complex.／日语：「シンプル」は「複雑」よりも良い。英语：Complex is better than complicated.／日语：「込み入っている」よりは「複雑」な方がマシ。英语：Flat is better than nested.／日语：「ネスト構造」より「フラットな構造」の方が良い。英语：Sparse is better than dense.／日语：「密」より「疎」の方が良い。英语：Readability counts.／日语：「読みやすさ」が重要。英语：Special cases aren't special enough to break the rules.／日语：特殊なケースはルールを破るほど特別ではない。英语：Although practicality beats purity.／日语：実用性は純粋さに勝る。英语：Errors should never pass silently.／日语：エラーは静かに通過してはいけない。英语：Unless explicitly silenced.／日语：明示的に静かにしていない限りは。英语：In the face of ambiguity, refuse the temptation to guess.／日语：曖昧なコードがあった時、推測して突き進む誘惑に負けないで。英语：There should be one-- and preferably only one --obvious way to do it.／日语：１つだけ、できれば１つだけ明らかに良い方法があるはずだ。英语：Although that way may not be obvious at first unless you're Dutch.／日语：その方法はオランダ人でない限り最初はわからないかもしれない。英语：Now is better than never.／日语：今が一番良い。英语：Although never is often better than *right* now.／日语：しかし「今」は、「たった今」には負ける。英语：If the implementation is hard to explain, it's a bad idea.／日语：その実装を説明するのが難しければ、それは悪いアイデアだ。英语：If the implementation is easy to explain, it may be a good idea.／日语：その実装を説明するのが簡単であれば、それは良いアイデアかもしれない。英语：Namespaces are one honking great idea -- let's do more of those!／日语：ネームスペース（名前空間）はとても素晴らしいアイデアなので、もっと使うべきだ。 |

#### Python 列表基础

Python 列表通过将元素括在方括号 `[]` 中来表示。所有列表元素通常都是相同类型（上述所有代码都是字符串类型）。

`for` 语句是一个重复语句。Python 使用 `for variables in list:` 语法，允许你将列表中的元素存储到变量列表中，然后从第一个开始逐个检索。这被称为“for 循环”。此外，在 Python 中，缩进表示一个代码块。上面的 `print` 语句在 `for` 语句下缩进了两个空格，因此我们可以检索存储在 `for` 块中变量里的元素。

#### 格式化字符串

`print(f'English:{english}/Japanese:{japanese}')` 的语法在 Python 3.6 及以上版本中可用，`f` 后的单引号可以是双引号（`'''` 或 `""`）。你可以在花括号中直接写入变量名，将其解释并显示为字符串：`f"{variable}"`。还有其他方法，如字符串类型的 `format` 方法和 `%`，但作者推荐使用 `f""` 表示法，因为它更快且更直观。

#### 迭代器类型

`for` 语句中的 `List:` 部分可以是任何迭代器类型（具有 `__iter__` 方法的对象），因此它可以是字典类型、元组类型，甚至是像上面那样可以按顺序展开多个列表的 `zip` 方法。让我们检查一下 `zip` 是否有 `__iter__` 方法，以确保。

```python
print(zip.__iter__)
```

输出：

```
<slot wrapper '__iter__' of 'zip' objects>
```

#### 列表的灵活性

我之前提到过，通常所有列表元素都是相同类型，但由于 Python 是一种动态分配内存且类型宽松的语言，也可以在一个列表中放入不同类型的元素——整数、字符串、浮点数、字典、元组等——如下所示。

```python
diversity_list = [ 1 , 'One' , 1.0 , { '1' : 'One' }, { 'One' }]
for element in diversity_list:
    print(element)
```

输出：

```
1One1.0{'1': 'One'}{'One'}
```

除了 Python，大多数编程语言都无法实现如此灵活的列表，对吧？让我们在以下代码中也显示类型。

```python
diversity_list = [ 1 , 'One' , 1.0 , { '1' : 'One' }, { 'One' }]
for element in diversity_list:
    print(type(element))
```

输出：

```
<class 'int'><class 'str'><class 'float'><class 'dict'><class 'set'>
```

#### 函数示例

接下来，让我们编写并执行一个函数，该函数在输入时返回 Python 哲学字符串，并判断它是日语还是英语。

```python
def get_pythonic_language (texts):
    """ Return which language a pythonic sentence is written in.

    @Args:
        texts(str):input text
    @Returns:
        language(str):language of the input text
    """
    pythonic_english_list = [
        "The Zen of Python, by Tim Peters" ,
        "Beautiful is better than ugly." ,
        "Explicit is better than implicit." ,
        "Simple is better than complex." ,
        "Complex is better than complicated." ,
        "Flat is better than nested." ,
        "Sparse is better than dense." ,
        "Readability counts." ,
        "Special cases aren't special enough to break the rules." ,
        "Although practicality beats purity." ,
        "Errors should never pass silently." ,
        "Unless explicitly silenced." ,
        "In the face of ambiguity, refuse the temptation to guess." ,
        "There should be one-- and preferably only one --obvious way to do it." ,
        "Although that way may not be obvious at first unless you're Dutch." ,
        "Now is better than never." ,
        "Although never is often better than *right* now." ,
        "If the implementation is hard to explain, it's a bad idea." ,
        "If the implementation is easy to explain, it may be a good idea." ,
        "Namespaces are one honking great idea -- let's do more of those!"
    ]
    pythonic_japanese_list = [
        "Python 哲学　ティム・ピーターズ" ,
        "「綺麗さ」は「汚さ」よりも良い。" ,
        "「明示的」は「暗示的」よりも良い。" ,
        "「シンプル」は「複雑」よりも良い。" ,
        "「込み入っている」よりは「複雑」な方がマシ。" ,
        "「ネスト構造」より「フラットな構造」の方が良い。" ,
        "「密」より「疎」の方が良い。" ,
        "「読みやすさ」が重要。" ,
        "特殊なケースはルールを破るほど特別ではない。" ,
        "実用性は純粋さに勝る。" ,
        "エラーは静かに通過してはいけない。" ,
        "明示的に静かにしていない限りは。" ,
        "曖昧なコードがあった時、推測して突き進む誘惑に負けないで。" ,
        "１つだけ、できれば１つだけ明らかに良い方法があるはずだ。" ,
        "その方法はオランダ人でない限り最初はわからないかもしれない。" ,
        "今が一番良い。" ,
        "しかし「今」は、「たった今」には負ける。" ,
        "その実装を説明するのが難しければ、それは悪いアイデアだ。" ,
        "その実装を説明するのが簡単であれば、それは良いアイデアかもしれない。" ,
        "ネームスペース（名前空間）はとても素晴らしいアイデアなので、もっと使うべきだ。"
    ]
    language = ""
    if texts in pythonic_english_list:
        language = "english"
    elif texts in pythonic_japanese_list:
        language = "japanese"
    else :
        language = "not pythonic"
    return language

print(get_pythonic_language( "Now is better than never." ))
```

输出：

```
'english'
```



这里，我们使用了`def`语句和`if`语句的语法。`def`语句也非常简单，写作`def function_name(argument):`，然后在下一个缩进的代码块中，我们写`return return_value`来接收一些输入参数并返回处理结果。如果不包含`return`语句，函数将返回特殊值`None`作为执行函数的结果。

`if`语句后面跟着一个条件表达式，如果满足条件表达式，则执行其下方缩进的代码块。如果条件表达式不匹配`if`语句，但匹配`elif`语句的条件表达式，则执行`elif`语句下方缩进的代码块。如果两个条件都不满足，则执行`else`语句下方缩进的代码块。

用三个双引号括起来的部分应该用于编写称为文档字符串的多行注释，而`#`应该用于编写单行注释。它在源代码运行时会被忽略，但应该填写以提高源代码的可读性。Python 编码规范 PEP8 也在 PEP257 中规定了如何编写良好的文档字符串。对于文档字符串，你可以使用 Google 风格，而 Numpy 风格是最常见的风格，但本书将使用作者主观认为易于编写的 Google 风格进行描述。

到目前为止，我们已经介绍了定义函数和执行控制语句的基本且最小语法，并触及了 Python 哲学。在下一章中，我们将开始讨论 Pandas，这是一个对于分析真实输入数据非常有用的库。

## 9. Pandas

### Pandas 的意义

Pandas 是一个使用真实数据进行数据分析的强大工具，虽然它与 EXCEL、电子表格和 RDB 相似，但使用 Pandas 的好处仍然很大！

`pandas`库之所以在 EXCEL 中脱颖而出，是因为它能够以超高速处理大量数据，尤其是在处理 100MB 的文本数据时，EXCEL 会冻结和崩溃。它也可以在文件中流畅运行，并且支持读取 EXCEL 格式的数据。

众所周知，Python 的`for`语句速度较慢，但 Pandas 内部使用`Numpy`，而`Numpy`是用 C 语言编写的，因此它的运行速度与 C 语言一样快。

### DataFrame 类型

在将数据提交给 pandas 之前，我们首先需要将数据准备为字典类型和列表推导式。字典类型是一种 Key 和 Value 配对的数据类型。在下面的例子中，我们定义了`'Year'`和`'Index'`键及其对应的列表类型值。在上一章中，我们使用字符字面量逐一定义了列表类型，但这次我们使用“列表推导式”表示法。列表推导式的语法是`[variable for variable in iterator_type]`。你现在可以返回一个由迭代器类型生成的整数列表，按顺序存储。

你可以使用`range`函数生成指定范围内的整数序列。传递单个参数会生成一个从 0 开始递增 1 的整数列表（列表的大小由指定的参数数量生成）。如果传递两个参数，你可以指定列表的起始和结束位置加一。例如，你可以写`[i for i in range(1, 3)]`来生成`[1, 2]`。记住这一点以及在获取列表的指定范围时编写`list[start:end+1]`是个好主意。

在`'Year'`中，我们可以定义一个包含从 2010 年到 2030 年递增 1 的元素的列表，在`'Index'`中，我们可以定义一个字典类型变量`year_index`，它允许从 0 到 20 的列表。

```python
import pandas as pd
year_index = {
    'Year': [y for y in range(2010, 2031)],
    'Index': [i for i in range(21)],
}
print(year_index)
```

输出：

```
{'Year': [2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026, 2027, 2028, 2029, 2030], 'Index': [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]}
```

pandas 中最常用的类型是`DataFrame`类型，其次是`Series`类型，根据工作需要，还有`Panel`类型，但后者使用不多。本书将只解释`DataFrame`类型。

首先，让我们将之前定义的字典类型`year_index`转换为 Pandas 的数据框类型，并存储在一个变量中。

```python
df = pd.DataFrame(year_index)
```

我将使用一个方便的数据框类型方法，像在 EXCEL 中一样轻松地查看数据内容。通过使用`DataFrame.head()`，我们可以看到数据的前五条记录。

```python
print(df.head())
```

输出：

```
   Year  Index
0  2010      0
1  2011      1
2  2012      2
3  2013      3
4  2014      4
```

我能够像这样轻松地以表格形式显示前五条记录。正如你可能已经注意到的，在 Google Colaboratory 和 Jupyter Notebook 中运行的类型，`print`函数可以显示变量而无需编写它们。我们过去显式编写它们的原因是为了让它们可以在不同的执行环境（例如 REPL）中运行。如果给`head`一个参数，你可以从开头显示到指定的参数。

```python
df.head(10)
```

输出：

![](img/Image00014.jpg)

你可以使用`DataFrame.sample`方法，用指定的参数数量随机获取并显示记录。当你的数据从开头到中间或结尾的趋势完全不同时，这很有用。

```python
df.sample(5)
```

输出：

![](img/Image00015.jpg)

接下来，我们将尝试 Pandas 的可视化功能，但可视化索引没有意思，所以我们将使用一个名为`random`的模块为`Year`的每个元素生成一个随机数，并将其存储在一个`DataFrame`类型变量`df1`中。

```python
import random
years_random1 = {
    'Year': [y for y in range(2010, 2031)],
    'Random': [random.random() for y in range(21)],
}
df1 = pd.DataFrame(years_random1)
```

### 仅用 Pandas 进行可视化

Pandas 内部也使用了`matplotlib`。因此，`DataFrame`类型有一个名为`plot`的方法，可以轻松地可视化存储在其中的数据。例如，如果你想显示一个以`Year`为 x 轴、`Random`为 y 轴的`df1`散点图，以下代码对于简单图形（如指定 x 轴刻度标签的`xticks`）就足够了。

```python
df1.plot(x=df1.columns[0], y=df1.columns[1], kind='scatter', xticks=[year for year in range(2010, 2031, 5)])
```

输出：

![](img/Image00016.jpg)

### 使用特定键进行表连接

接下来，我们将看看表连接。EXCEL 的`VLOOKUP`和`XLOOKUP`也很有用，但当数据量变大时，它可能会立即冻结。使用 Pandas，你可以使用特定的列作为键快速地将表连接在一起。

首先，我们将有不同的 DataFrame 来组合。

```python
years_random2 = {
    'Year': [y for y in range(2011, 2032)],
    'Random': [random.random() for y in range(21)],
}
df2 = pd.DataFrame(years_random2)
```

首先，我认为最常见的使用方法是使用一列作为键，只提取两个表中都存在的记录，但你可以这样做。在下面，我们使用`Year`作为键，只提取两个表中都存在的记录。最初，`df1`和`df2`都有 21 条记录，但合并后，记录数现在是 20。

```python
pd.merge(df1, df2, on='Year', how='inner')
```

输出：

![](img/Image00017.jpg)

然后可以如下进行外连接，使用一列作为键，提取两个表中存在的所有记录。在下面，我们使用`Year`作为键，提取任一表中存在的所有记录。请注意，仅存在于一个表中的记录在另一个表中是`NaN`，表中有 22 条记录。

```python
pd.merge(df1, df2, on='Year', how='outer')
```

输出：

![](img/Image00018.jpg)



### Pandas 数据合并与文件操作

#### 左外连接与右外连接

接下来，我们使用左外连接合并 `df1` 和 `df2`。请注意，在左外连接中，我们始终保留 `df1` 中已有的年份。

```python
pd.merge(df1, df2, on='Year', how='left')
```

输出：

![](img/Image00019.jpg)

现在我们来看右外连接，它始终保留 `df2` 中存在的记录。

```python
pd.merge(df1, df2, on='Year', how='right')
```

输出：

![](img/Image00020.jpg)

#### CSV 文件输入/输出（Colab 兼容版本）

在分析真实数据时，你经常需要读写 CSV 文件，而 `pandas` 使得这项工作变得非常简单。以至于人们经常仅为了导入 CSV 文件而使用 `Pandas`，因为它非常直观。

让我们将刚刚定义的 `df1` 使用 `Pandas.to_csv` 方法导出为 CSV 文件。Google Colab 还有一个方便的功能来挂载 Google Drive。在这种情况下，让我们看看一种更方便的方法，将 CSV 输出到一个每次会话都会被丢弃的区域。以下代码将输出一个名为 `sample.csv` 的文件到临时区域。

```python
df1.to_csv('sample.csv', index=None)
```

点击 Colab 屏幕左侧的文件夹图标，如果输出成功，你将看到一个 `sample.csv` 文件。

![](img/Image00021.jpg)
![](img/Image00022.jpg)

你也可以使用右键菜单下载输出文件。

![](img/Image00023.jpg)

接下来，使用 `Pandas.read_csv` 方法读取 CSV 文件，如下所示。通过指定编码，我们也可以读取 Windows CP932 编码的文件。由于我们刚刚在 Colab 的 Python 环境中执行了 `to_csv`，输出是 UTF-8 格式，我们不需要指定编码。但如果我们想读取 Windows CSV 文件，需要设置 `encoding='cp932'`。请注意，`df_r.head()` 也会显示前 5 行，以确保数据被正确加载。

```python
df1_r = pd.read_csv('sample.csv', encoding='utf8')
df1_r.head()
```

输出：

![](img/Image00024.jpg)

#### 获取单元格或单元格范围

让我们像在 EXCEL 中一样，进一步了解 `pandas` 的基本操作。如果你想在 `pandas` 中获取特定单元格，可以使用 `DataFrame.at` 或 `DataFrame.iat`。（行号从零开始。）它们之间的区别在于第二个参数可以是列名或列索引。

```python
df1_r.at[3, 'Year']
```

输出：

```
2013
```

```python
df1_r.iat[3, 0]
```

输出：

```
2013
```

然后，如果你想获取一个单元格范围的值，就像在 EXCEL 中一样，可以使用 `DataFrame.loc` 或 `iloc`。与 `at` 和 `iat` 的区别类似，`loc` 和 `iloc` 的区别也在于指定列名还是列索引。此外，你应该注意 `loc` 的行索引与 Python 列表的切片不同，它是一个包含端点的范围，如下所示。

```python
df1_r.loc[0:2, 'Year':'Random']
```

输出：

![](img/Image00025.jpg)

```python
df1_r.iloc[0:3, 0:2]
```

输出：

![](img/Image00026.jpg)

#### 按条件检索单元格值

另一种方便地处理 `DataFrame` 类型的方法是使用简单的 `df[条件表达式]` 来仅检索匹配 `pandas DataFrame` 类型条件的记录。例如，在 `df1_r` 中，要仅检索 2020 年及以后的记录，可以使用以下语法。有两种写法，但意思完全相同。两种编码方式如下所示。

```python
df1_r[df1_r.Year >= 2020]
df1_r[df1_r['Year'] >= 2020]
```

输出：

![](img/Image00027.jpg)

#### 通过 Pandas 看新冠疫情对股价的影响

在 Pandas 的最后，我们想展示一个使用 `pandas-datareader` 库的实用示例，你可以使用以下命令安装它。顺便说一下，请在 Jupyter Notebook 中安装，如果以“!”开头，你可以直接在 Jupyter Notebook 运行的环境中执行命令（Windows 的命令提示符或 UNIX 的终端）。这被称为“魔法命令”，非常有用。

```python
!pip install pandas-datareader
```

`pandas-datareader` 可以轻松访问网络上的各种来源并检索 `pandas.DataFrame` 类型的数据。支持以下数据源：
- [Tiingo](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-tiingo)
- [IEX](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-iex)
- [Alpha Vantage](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-alphavantage)
- [Enigma](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-enigma)
- [Quandl](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-quandl)
- [St.Louis FED (FRED)](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-fred)
- [Kenneth French’s data library](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-ff)
- [World Bank](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-wb)
- [OECD](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-oecd)
- [Eurostat](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-eurostat)
- [Thrift Savings Plan](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-tsp)
- [Nasdaq Trader symbol definitions](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-nasdaq-symbols)
- [Stooq](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-stooq)
- [MOEX](https://pandas-datareader.readthedocs.io/en/latest/remote_data.html#remote-data-moex)

YAHOO Finance API 自 2020 年 4 月起可用，但由于 API 变更可能会变得不可用，请参考官方文档。下面是 2000 年 1 月 1 日至 2020 年 4 月 1 日道琼斯工业平均指数收盘价的可视化。它还显示了最后 100 条数据记录。

```python
import datetime
import pandas_datareader.data as web
import matplotlib.pyplot as plt
from matplotlib import style

style.use('ggplot')

start = datetime.datetime(2000, 1, 1)
end = datetime.datetime(2020, 4, 1)

df = web.DataReader("dia", "yahoo", start, end).dropna()
print(df.tail(100))
df['Adj Close'].plot()
plt.show()
```

输出：

```
High          Low  ...      Volume   Adj Close
Date                                         ...              
2019-11-07  278.049988  276.559998  ...   3023800.0  273.987885
2019-11-08  277.239990  276.049988  ...   1512000.0  274.007690
2019-11-11  277.410004  275.390015  ...   1729000.0  274.096680
2019-11-12  277.989990  276.640015  ...   1694000.0  274.225220
2019-11-13  278.399994  276.170013  ...   2595600.0  274.976837
...                ...         ...  ...         ...         ...
2020-03-26  225.869995  214.009995  ...  16071900.0  225.070007
2020-03-27  223.259995  214.570007  ...  10545600.0  216.350006
2020-03-30  223.720001  215.100006  ...   7691800.0  223.100006
2020-03-31  224.750000  218.440002  ...   8426600.0  219.229996
2020-04-01  214.779999  207.770004  ...   8570300.0  209.380005

[100 rows x 6 columns]
```

![](img/Image00028.jpg)



### Numpy 的意义

Numpy 是一个非常重要的库，其他数据分析库（例如 `Pandas`/`Matplotlib`/`SciPy`）都基于它构建，这也是 Python 成为如此重要语言的主要原因之一。Numpy 允许对多维数组进行超快速的数据操作。

Numpy 使用一种名为 `ndarray` 的数据存储格式，与前述的 Python 列表不同，`ndarray` 只能存储相同类型的数据，但它在内存（RAM）中连续分配数据。通过将数据存储在连续的内存区域，数据可以在 CPU 寄存器中被高效读取。

另一个主要优势是 Numpy 与 `BLAS` 和 `LAPACK` 等线性代数库链接，这些库在编译时对 CPU 执行向量化操作，因此您可以在不知不觉中享受并行高速操作的好处。

为了使用 `numpy`，您需要通过 `import numpy as np` 来导入它。截至 2020 年 4 月，Colab 似乎链接到了 `openblas`，我们将在下面检查哪些 CPU 向量化库被链接并编译到 Numpy 中。

```python
import numpy as np
np.__config__.show()
```

输出：

```
blas_mkl_info:NOT AVAILABLE
blis_info:NOT AVAILABLE
openblas_info:
libraries = ['openblas', 'openblas']
library_dirs = ['/usr/local/lib']
language = c
define_macros = [('HAVE_CBLAS', None)]
blas_opt_info:
libraries = ['openblas', 'openblas']
library_dirs = ['/usr/local/lib']
language = c
define_macros = [('HAVE_CBLAS', None)]
lapack_mkl_info:NOT AVAILABLE
openblas_lapack_info:
libraries = ['openblas', 'openblas']
library_dirs = ['/usr/local/lib']
language = c
define_macros = [('HAVE_CBLAS', None)]
lapack_opt_info:
libraries = ['openblas', 'openblas']
library_dirs = ['/usr/local/lib']
language = c
define_macros = [('HAVE_CBLAS', None)]
```

现在让我们看看 Python 列表类型以及 Numpy 的 `ndarray` 如何使用 `id` 方法存储在内存中，这类似于使用 `id` 方法获取已分配内存区域的地址。Google Colaboratory 的 Python 是用 C 语言编写的（CPython）。因此，`id` 方法获得的值是一个整数值，该值被转换为 C 编程中 `PyObject` 的无符号长指针，这是一个具有类似地址含义的数字。

在下面的代码中，我们使用之前学到的列表推导式生成一个包含 10 个随机数作为元素的列表 `list1`，将该列表转换为 `ndarray` 类型并存储在 `np_arr` 中。

```python
import random
list1 = [random.random() for i in range(10)]

np_arr = np.array(list1)
```

然后，以下代码按索引顺序检索 `np_arr` 的索引、ID 和元素值，并显示它们。

```python
for i, elm in enumerate(np_arr):
    print(i, id(np_arr[i]), elm)
```

输出：

```
0 140481734505192 0.4730826510610239
1 140481734505144 0.4876796906696862
2 140481734505192 0.9450564589749871
3 140481734505144 0.5117794392437419
4 140481734505192 0.6818941064583345
5 140481734505144 0.5795670075426068
6 140481734505192 0.5898959343675029
7 140481734505144 0.3676702180493469
8 140481734505192 0.6135324589079839
9 140481734505144 0.4815177423281644
```

我看到 `ndarray` 类型的 `np_arr` 的内存中，索引 0 和偶数索引的值相同，奇数索引的值也相同。这是因为它们存储在连续分配的空间上。

```python
for i, elm in enumerate(list1):
    print(i, id(list1[i]), elm)
```

输出：

```
0 140481734504784 0.4730826510610239
1 140481734504904 0.4876796906696862
2 140481734504832 0.9450564589749871
3 140481734505216 0.5117794392437419
4 140481734504808 0.6818941064583345
5 140481734505168 0.5795670075426068
6 140481734505240 0.5898959343675029
7 140481734505264 0.3676702180493469
8 140481734505288 0.6135324589079839
9 140481734505312 0.4815177423281644
```

另一方面，列表类型 `list1` 的内存地址都不同，我们可以看到它是不连续存储的。由于 Python 列表类型是动态类型的，直观地看，像这样在远距离地址存储它们需要时间来检索。

### Numpy 数组生成函数

Numpy 提供了多种多维数组生成功能。请记住，这对于生成具有特定形状和初始值的多维数组在机器学习和图像处理中非常有用。

`Numpy.zeros` 可以生成一个给定形状的所有元素为零的数组。例如，以下代码将生成一个 3 行 3 列、所有元素为 0 的数组。

```python
import numpy as np
z = np.zeros((3, 3))

print(z)
```

输出：

```
[[0. 0. 0.]
 [0. 0. 0.]
 [0. 0. 0.]]
```

让我们显示由 `Numpy.zeros` 生成的数组的摘要，您可以看到它是一个 `ndarray`，形状为 3 x 3 的数组。此外，每个元素是一个 8 字节的 `itemsize`，类型为 `float64`。我们可以通过 `size` 获取元素数量，通过 `ndim` 获取维度数。维度数就是轴数。一个常见的错误是假设因为每行有三列，所以维度是三维的。正确的解释是，数组是嵌套的（即包含在 `[]` 中），最外层的嵌套是轴 0，然后是外层嵌套是轴 1，依此类推，这是二维的。

```python
def print_labeled_val(label, val):
    print(f"{label}:{val}")

def print_ndr_basic_info(z):
    print_labeled_val('type', type(z))
    print_labeled_val('shape', z.shape)
    print_labeled_val('itemsize', z.itemsize)
    print_labeled_val('size', z.size)
    print_labeled_val('dtype', z.dtype)
    print_labeled_val('ndim', z.ndim)

print_ndr_basic_info(z)
```

输出：

```
type:<class 'numpy.ndarray'>
shape:(3, 3)
itemsize:8
size:9
dtype:float64
ndim:2
```

由于解释维度数很重要，我们将使用另一个示例进一步说明：`Numpy.arange` 允许您创建一个一维数组，其起始元素和结束元素为 +1，而 `Numpy.reshape` 允许您转换形状，因此以下代码可以定义一个 2 x 3 x 4 的 3 维数组。在这种情况下，最外层的括号意味着轴 0，因此我们可以看到轴 0 上有两个元素。第二层最外层括号内也有三个元素，第三层最外层括号（即最内层括号）内有四个元素。由于从外到内有三对括号，因此更容易记住 `ndim=3`，代表从外到内的轴 0、1 和 2。

```python
z = np.arange(0, 24).reshape(2, 3, 4)
z
```

输出：

```
array([[[ 0,  1,  2,  3],
        [ 4,  5,  6,  7],
        [ 8,  9, 10, 11]],
       [[12, 13, 14, 15],
        [16, 17, 18, 19],
        [20, 21, 22, 23]]])
```

我之前提到的 `Numpy.zeros` 默认生成 `float64` 类型。如果您不使用高精度科学计算，那么在许多情况下 `float32` 类型可能就足够了。以下示例展示了如何生成 `float32` 类型的 `Numpy.zeros`。以下示例展示了如何生成 `Numpy.zeros`，这需要一半的内存大小。

```python
z = np.zeros(10, dtype='float32')
print(z.dtype)
print(z.itemsize)
```

输出：

```
float32
4
```

然后生成一个所有元素初始化为 1 的数组，如下所示。

```python
z = np.ones(10, dtype='float32')
z
```

输出：

```
array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1.], dtype=float32)
```

为了加快数组生成速度，下面还展示了一种生成指定形状的多维数组而不初始化为 0 或 1 的方法。

```python
z = np.empty(10, dtype='float32')
z
```

输出：

```
array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.], dtype=float32)
```



### Numpy.linspace 示例

以下是一个使用 `Numpy.linspace` 的示例，它允许你从指定的起始元素生成一个 `ndarray`，该数组包含指定数量的结束元素，并被均匀地划分为指定数量的元素。在下面的示例中，我们生成了一个包含 5 个元素的 `ndarray`，这些元素从 2 到 10，以 2 为增量进行划分。

```python
z = np.linspace( 2 , 10 , 5 )
z
```

输出：

```
array([ 2.,  4.,  6.,  8., 10.])
```

### Jupyter Notebook 小技巧

在 Jupyter Notebook 中有一个小技巧，你可以在对象后添加一个“?”标记。运行该单元格时，你会看到关于如何使用它的文档字符串。如果你忘记了如何使用它，这比访问官方帮助页面更快，因此你可以更高效地完成验证过程。例如，让我们显示 `np.linspace` 的帮助信息。

```python
np.linspace?
```

输出：

```
Signature: np.linspace(start, stop, num=50, endpoint=True, retstep=False, dtype=None, axis=0)
Docstring:
Return evenly spaced numbers over a specified interval.

Return `num` evenly spaced samples, calculated over the
interval [`start`, `stop`].

The endpoint of the interval can optionally be excluded.
... versionchanged:: 1.16.0
    Non-scalar `start` and `stop` are now supported.

Parameters
----------
start : array_like
    The starting value of the sequence.
stop : array_like
    The end value of the sequence, unless `endpoint` is set to False.
    In that case, the sequence consists of all but the last of ``num + 1``
    evenly spaced samples, so that `stop` is excluded.  Note that the step
    size changes when `endpoint` is False.
num : int, optional
    Number of samples to generate. Default is 50\. Must be non-negative.
endpoint : bool, optional
    If True, `stop` is the last sample. Otherwise, it is not included.
    Default is True.
retstep : bool, optional
    If True, return (`samples`, `step`), where `step` is the spacing
    between samples.
dtype : dtype, optional
    The type of the output array.  If `dtype` is not given, infer the data
    type from the other input arguments.
... versionadded:: 1.9.0
axis : int, optional
    The axis in the result to store the samples.  Relevant only if start
    or stop are array-like.  By default (0), the samples will be along a
    new axis inserted at the beginning. Use -1 to get an axis at the end.
... versionadded:: 1.16.0

Returns
-------
samples : ndarray
    There are `num` equally spaced samples in the closed interval
    ``[start, stop]`` or the half-open interval ``[start, stop)``
    (depending on whether `endpoint` is True or False).
step : float, optional
    Only returned if `retstep` is True
    Size of spacing between samples.

See Also
--------
arange : Similar to `linspace`, but uses a step size (instead of the
         number of samples).
geomspace : Similar to `linspace`, but with numbers spaced evenly on a log
            scale (a geometric progression).
logspace : Similar to `geomspace`, but with the end points specified as
           logarithms.

Examples
--------
>>> np.linspace(2.0, 3.0, num=5)
array([2.  , 2.25, 2.5 , 2.75, 3.  ])
>>> np.linspace(2.0, 3.0, num=5, endpoint=False)
array([2\. ,  2.2,  2.4,  2.6,  2.8])
>>> np.linspace(2.0, 3.0, num=5, retstep=True)
(array([2.  ,  2.25,  2.5 ,  2.75,  3.  ]), 0.25)

Graphical illustration:

>>> import matplotlib.pyplot as plt
>>> N = 8
>>> y = np.zeros(N)
>>> x1 = np.linspace(0, 10, N, endpoint=True)
>>> x2 = np.linspace(0, 10, N, endpoint=False)
>>> plt.plot(x1, y, 'o')
[<matplotlib.lines.Line2D object at 0x...>]
>>> plt.plot(x2, y + 0.5, 'o')
[<matplotlib.lines.Line2D object at 0x...>]
>>> plt.ylim([-0.5, 1])
(-0.5, 1)
>>> plt.show()

File:      /usr/local/lib/python3.6/dist-packages/numpy/core/function_base.py
Type:      function
```

由 `Numpy.linspace` 方法生成的 `ndarray` 也是 `float64` 类型，并且与 `zeros` 和 `ones` 不同，你无法指定 `ndarray` 的初始类型。因此，记住如何稍后更改为 `float32` 类型非常重要。

```python
print(z.dtype)
z = z.astype( 'float32' )

print(z.dtype)
```

输出：

```
float64
float32
```

通常情况下，你希望使用随机数在指定范围内生成指定数量的整数。如果你想重现结果（即，你希望在重新运行时生成相同的值 = 可重现性），你可以按如下方式固定种子：`seed` 参数可以是任何整数类型，但请注意，你需要每次给出相同的数字以确保可重现性。在这个例子中，我们生成了 6 个 `ndarray`，其中的数字范围是 0-9。

```python
np.random.seed( 0 )
z1 = np.random.randint( 10 , size= 6 )

z1
```

输出：

```
array([5, 0, 3, 3, 7, 9])
```

这是一个将 Python 列表类型转换为 `ndarray` 的示例，使用 `Numpy.array` 方法可以非常轻松地完成。

```python
b_list = [[ 9 , 8 , 7 ],
          [ 1 , 2 , 3 ],
          [ 4 , 5 , 6 ]]
z = np.array(b_list)

z
```

输出：

```
array([[9, 8, 7],
       [1, 2, 3],
       [4, 5, 6]])
```

生成的 `ndarray` 被发现是一个 3 x 3 的二维数组，每个元素的类型为 `int64`。

```python
print_ndr_basic_info(z)
```

输出：

```
type:<class 'numpy.ndarray'>
shape:(3, 3)
itemsize:8
size:9
dtype:int64
ndim:2
```

### Numpy.ndarray 的索引/切片

检索 `ndarray` 的元素与 Python 列表类型类似，因此我们将保持简单。首先，考虑从我们之前看到的 `ndarray` 类型的 `z` 元素中获取第一行代码的代码，这些元素排列如下。

```
array([[9, 8, 7],
       [1, 2, 3],
       [4, 5, 6]])
```

`ndarray` 索引也从 0 开始，因此我们有以下内容

```python
z[ 0 ]
```

输出：

```
array([9, 8, 7])
```

接下来，这是获取第一行第一列元素的代码：请注意，Python 的二维列表使用 `l[0][0]`，但 `Numpy.ndarray` 使用逗号分隔的行和列列表。

```python
z[ 0 , 0 ]
```

输出：

```
9
```

切片可以像 Python 列表一样使用，只是二维数组需要逗号分隔的行和列范围。

```python
z[ 0 : 2 , 0 : 2 ]
```

输出：

```
array([[9, 8],
       [1, 2]])
```

要获取最后一行和最后一列，请编写以下内容

```python
z[ -1 , -1 ]
```

输出：

```
6
```

### Numpy 中的图像处理 CIFAR10

在 Numpy 章节的最后，让我们以一个实际例子来处理 Numpy 中的图像，我想使用一个名为 CIFAR10 的 RGB 彩色图像。

1.  ILSVRC（国际图像识别竞赛）2012 年获胜者 AlexNet 的
2.  由 Alex Krizhevsky 维护。
3.  RGB 彩色图像
4.  10 个类别的标签：飞机、汽车、鸟、猫、猫、鹿、狗、青蛙、马、船和卡车
5.  60,000 张图像（50,000 张训练图像和 10,000 张测试图像）
6.  图像大小为 32 像素 x 32 像素
7.  可从 keras（Tensorflow 的包装库）加载

首先，让我们使用 `keras` 加载 `cifar10` 数据。加载的数据集都是 `ndarray` 类型，我们可以看到有 50,000 个训练数据和 10,000 个测试数据，每个数据都是 32x32 像素的 RGB 数据。我们可以看到正确的标签中有一个 `int64` 类型的值。

```python
from keras.datasets import cifar10
(x_train, y_train), (x_test, y_test) = cifar10.load_data()

print_ndr_basic_info(x_train)

print_ndr_basic_info(x_test)

print_ndr_basic_info(y_train)

print_ndr_basic_info(y_test)
```

输出：

```
<class 'numpy.ndarray'>
(50000, 32, 32, 3)
1153600000
uint8
4
<class 'numpy.ndarray'>
(10000, 32, 32, 3)
130720000
uint8
4
<class 'numpy.ndarray'>
(50000, 1)
150000
uint8
2
<class 'numpy.ndarray'>
(10000, 1)
810000
int64
2
```

由于数据是图像数据，可以使用 `matplotlib`（我们将在下一节讨论的库）通过以下代码轻松显示。尝试显示测试数据中第 10,000 条记录的图像。现在显示的是“马”。

```python
from matplotlib import pyplot as plt
plt.imshow(x_test[ 9999 ])
```

输出：

```
![](img/Image00029.jpg)
```

`Numpy.ndarray` 中的切片可以像列表一样完成。因此，以相反顺序输出轴 0（即行）是通过 `z[::-1]` 完成的。例如，对一个 3 x 3 的二维数组执行此操作将导致以下结果

```python
z = np.array([[ 1 , 2 , 3 ],
              [ 4 , 5 , 6 ],
              [ 7 , 8 , 9 ]])
z[:: -1 ]
```

输出：

```
array([[7, 8, 9],
       [4, 5, 6],
       [1, 2, 3]])
```

如果你查看刚刚显示的马的图像处理结果，你会看到图像中有一匹倒立的马。这很直观且易于理解。

```python
plt.imshow(x_test[ 9999 ][:: -1 ])
```

输出：



### NumPy 数组操作与图像处理

#### 数组切片与反转

然后，按以下方式反转输出轴 1（即列）：

```python
z = np.array([[ 1 , 2 , 3 ],[ 4 , 5 , 6 ],[ 7 , 8 , 9 ]])
z[:, :: -1 ]
```

输出：

```
array([[3, 2, 1],[6, 5, 4] ,[9, 8, 7]])
```

如果你将此结果与之前马的图像进行对比处理，你会看到一匹前后颠倒的马。同样，结果非常容易理解。

```python
plt.imshow(x_test[ 9999 ][:, :: -1 ])
```

输出：

![](img/Image00031.jpg)

#### 图像区域裁剪

裁剪马头图像的代码如下所示。通过对行和列（更准确地说，轴 0 和轴 1）同时进行切片，我们可以轻松实现裁剪图像区域一部分的过程。

```python
plt.imshow(x_test[ 9999 ][ 5 : 25 , 20 : 30 ])
```

输出：

![](img/Image00032.jpg)

#### 数组压缩（降采样）

接下来，我想看看压缩：就像 Python 列表类型的切片一样，Numpy 允许你通过指定间隔（每隔多少个）来生成一个数组。例如，以下示例通过跳过原始数组的行和列来创建一个新数组。形状从 5 x 5 减少到 3 x 3。

```python
z = np.array([[ 1 , 2 , 3 , 4 , 5 ],[ 6 , 7 , 8 , 9 , 10 ],[ 11 , 12 , 13 , 14 , 15 ],[ 16 , 17 , 18 , 19 , 20 ],[ 21 , 22 , 23 , 24 , 25 ]])
print(z)
print(z.shape)
print(z[:: 2 , :: 2 ])
print(z[:: 2 , :: 2 ].shape)
```

输出：

```
[[ 1  2  3  4  5]
 [ 6  7  8  9 10]
 [11 12 13 14 15]
 [16 17 18 19 20]
 [21 22 23 24 25]]
(5, 5)
[[ 1  3  5]
 [11 13 15]
 [21 23 25]]
(3, 3)
```

将这种隔一取一的切片应用于图像，可以压缩图像（并减半信息量）。（信息量也减半了——如果你检查 x 轴和 y 轴的刻度，它肯定是 16 x 16 像素。）

```python
plt.imshow(x_test[ 9999 ][:: 2 , :: 2 ])
```

输出：

![](img/Image00033.jpg)

#### 聚合函数

以下是使用所有 numpy 基本聚合函数输出的马图像 `ndarray`。

```python
photo = x_test[ 9999 ]
def print_labeled_val (label, val):
    print( f"{label}:{val}" )

print_labeled_val( "Sum" , np.sum(photo))
print_labeled_val( "product of each element of arrays" ,np.prod(photo))
print_labeled_val( "mean" , np.mean(photo))
print_labeled_val( "standard deviation" , np.std(photo))
print_labeled_val( "variance" , np.var(photo))
print_labeled_val( "minimum value" , np.min(photo))
print_labeled_val( "maximum value" ,np.max(photo))
print_labeled_val( "the minimum element's index" , np.argmin(photo))
print_labeled_val( "the maximum element's index" , np.argmax(photo))
```

输出：

```
Sum:331662
product of each element of arrays:0
mean:107.962890625
standard deviation:46.36682798593862
variance:2149.8827374776206
minimum value:25
maximum value:252
the minimum element's index:1745
the maximum element's index:38
```

#### 条件表达式与布尔索引

通过编写 `ndarray[conditional expression]`，可以将表达式应用于数组的所有元素，并创建一个包含原始数组布尔值元素的新数组。

```python
z = np.array([ 1 , 2 , 3 , 4 , 5 ])
z <= 3
```

输出：

```
array([ True,  True, False, False, False])
```

使用此机制，可以仅提取满足条件的元素，如下所示：

```python
z[z<= 3 ]
```

输出：

```
array([1, 2, 3])
```

在图像处理中使用 `ndarray` 条件表达式机制，可以过滤 RGB 颜色以获得说明性的外观，如下例所示：

```python
### RGBの各値が100を超えていたら255に変換, 100 以下は0に変換する。
photo = x_test[ 9999 ]
photo_masked = np.where(photo > 100 , 255 , 0 )
plt.imshow(photo_masked)
```

输出：

![](img/Image00034.jpg)

#### 广播（Broadcast）

现在让我们看看 Numpy 中最重要的特性之一：广播。广播是一种在元素不足时自动扩展行和列的特性。一个明显的例子是 `ndarray` 和标量的四则运算。可以对 `ndarray` 的所有元素执行计算，如下所示。

```python
a = np.array([ 1 , 2 , 3 , 4 , 5 ])
print(a + 2 )
print(a - 2 )
print(a * 2 )
print(a / 2 )
```

输出：

```
[3 4 5 6 7]
[-1  0  1  2  3]
[ 2  4  6  8 10]
[0.5 1.  1.5 2.  2.5]
```

广播也可用于计算不同形状的多维数组，如下所示。在以下 `a_array` 和 `b_array` 的二次运算中，你可以看到 `b_array` 被自动扩展并计算为 `np.array([[10,10,10,10],[20,20,20]])`。

```python
a_array = np.array([[ 1 , 3 , 5 ],[ 7 , 9 , 11 ]])
b_array = np.array([[ 10 ],[ 20 ]])
print(a_array.shape)
print(b_array.shape)
```

输出：

```
(2, 3)
(2, 1)
```

```python
print(a_array + b_array)
print(a_array - b_array)
print(a_array / b_array)
print(a_array * b_array)
```

输出：

```
[[11 13 15]
 [27 29 31]]
[[ -9  -7  -5]
 [-13 -11  -9]]
[[0.1  0.3  0.5 ]
 [0.35 0.45 0.55]]
[[ 10  30  50]
 [140 180 220]]
```

#### 内积计算

使用 Numpy 经常进行的计算之一是内积计算。内积由以下方程表示，展开后只是依次将 `w` 向量和 `x` 向量的元素相乘并求和，所以计算起来并不难，但它对于计算模糊距离（如确定图像和词语之间的相似性）非常有用。

![](img/Image00035.jpg)

Numpy 的内积源代码有三种写法，如下所示，无论使用哪种方法结果都相同，但如果你在 Python 3.6 或更高版本中运行，我推荐使用 `@`，因为它最易读且最容易编写。（截至 2020 年 9 月 9 日，Colab 的 Python 版本为 3.6.9。）

```python
w = np.array([ 1 , 2 , 3 ])
x = np.array([ 4 , 5 , 6 ]).T
print(np.dot(w,x))
print(w.dot(x))
print(w@x)
```

输出：

```
32
32
32
```

顺便说一下，你可以使用魔术命令获取正在运行的 Jupyter Notebook Python 环境的版本：

```python
!python --version
```

输出：

```
Python 3.6.9
```

#### 转置（T）

在前面的内积计算中，`T` 代表转置，即替换行和列。在计算内积时，对象的形状非常重要：我们可以计算 `L x N` 和 `N x M` 矩阵的内积，但不能计算 `N x L` 和 `N x M` 矩阵的内积。在前面的例子中，由于计算是在两个一维 `ndarray` 之间进行的，因此乘积被自动计算为形状为 `1 x 3` 的 `w` 和 `3 x 1` 的 `x` 的乘积，而没有使用 `T` 方法。

如果你将此转置矩阵应用于前面提到的马图像，输出中的行和列将交换，如下所示，这应该有助于你了解预期的结果。

```python
plt.imshow(photo[:,:, 0 ].T)
```

输出：

![](img/Image00036.jpg)



# Matplotlib

Matplotlib 是 Python 中最受欢迎的数据可视化工具之一。虽然 Pandas 内部也使用 Matplotlib 进行简单的绘图和显示，但这只是 Matplotlib 功能的一小部分。Matplotlib 包含许多模块，但本书无法全部涵盖，因此如果需要，请查阅官方网站（[`matplotlib.org/py-modindex.html`](https://matplotlib.org/py-modindex.html)）。

### 图例、标题、X 轴和 Y 轴标签

首先，让我们看看最常用的 `pyplot` 模块，通常以 `import matplotlib.pyplot as plt` 的形式导入，并以缩写形式 `plt` 使用。运行以下代码来绘制两条数据线，其 x 轴是索引（0 到 3 之间的整数），y 轴分别为 `[10, 100, 50, 80]` 和 `[100, 70, 30, 30]`。你可以通过传递 `label` 关键字参数并调用 `legend` 方法来显示图例。x 轴标签和 y 轴标签可以分别在 `plt.xlabel` 和 `plt.ylabel` 方法中指定。整个图表标题可以处理换行符，因此你不需要使用 `plt.subplot` 来显示两行标题。

```python
import matplotlib.pyplot as plt
x = [0, 1, 2, 3]
y = [10, 100, 50, 80]
x2 = [0, 1, 2, 3]
y2 = [100, 70, 30, 30]
plt.plot(x, y, label='First Line')
plt.plot(x2, y2, label='Second Line')
plt.xlabel('Plot Number')
plt.ylabel('Sample Value')
plt.title('Sample Data\n 0 - 100')
plt.legend()
plt.show()
```

输出：

![Image00037.jpg](img/Image00037.jpg)

### 条形图

现在让我们将数据显示为条形图。可以使用 `pyplot.bar` 方法来显示条形图。

```python
import matplotlib.pyplot as plt
x = [0, 1, 2, 3]
y = [10, 100, 50, 80]
x2 = [0, 1, 2, 3]
y2 = [100, 70, 30, 30]
plt.bar(x, y, label='First Line')
plt.bar(x2, y2, label='Second Line')
plt.xlabel('Plot Number')
plt.ylabel('Sample Value')
plt.title('Sample Data\n 0 - 100')
plt.legend()
plt.show()
```

输出：

![Image00038.jpg](img/Image00038.jpg)

### 系列颜色指定

你可以使用 `color` 作为 `bar` 方法的参数，以任何你喜欢的颜色显示，或者使用十六进制代码指定 RGB。

```python
import matplotlib.pyplot as plt
import random
x = [i for i in range(2, 11, 2)]
y = [i for i in range(10, 1, -2)]
x2 = [i for i in range(1, 10, 2)]
y2 = [random.randint(0, 10) for i in range(11, 1, -2)]
plt.bar(x, y, label='Bars1', color='blue')
plt.bar(x2, y2, label='Bars2', color='cyan')
plt.xlabel('x')
plt.ylabel('y')
plt.title('')
plt.legend()
plt.show()
```

输出：

![Image00039.jpg](img/Image00039.jpg)

### 直方图

接下来，让我们看看直方图（频率分布图），可以使用 `plt.hist` 方法轻松绘制。第一个参数是数据，第二个是区间（要聚合的频率范围）。在下面的示例中，范围是通过列表推导式从 0 到 110 除以 10 来指定的。`rwidth` 指定每个条形区间的宽度，但我将其设置为 0.8 以便于查看（防止条形粘在一起）。

```python
import matplotlib.pyplot as plt
population_ages = [2, 7, 75, 55, 55, 46, 60, 65, 68, 59, 45, 48, 58, 55, 8, 10, 100, 95, 40, 39, 34, 28, 2, 29, 34, 3, 46, 50, 20, 30, 80, 60, 68, 58, 23, 12, 102, 79, 80, 39, 20, 21, 20, 18, 19]
bins = [i for i in range(0, 120, 10)]
plt.hist(population_ages, bins, histtype='bar', rwidth=0.8)
plt.xlabel('x')
plt.ylabel('y')
plt.title('Ages')
plt.legend()
plt.show()
```

输出：

![Image00040.jpg](img/Image00040.jpg)

### 散点图

散点图在你想查看两个或多个变量之间的相关性时非常有用。可以使用 `plt.scatter` 来绘制散点图。有许多其他标记允许你分别用 `"*"`、`"x"` 和 `"o"` 指定星号、叉号和圆圈。请参考官方网站（[`matplotlib.org/3.2.1/api/markers_api.html`](https://matplotlib.org/3.2.1/api/markers_api.html)）。如果你想增加标记的大小，请用 `s` 指定。以下示例显示了一个带有大黑色星号的散点图。

```python
x = [1, 2, 3, 4, 5, 6, 7]
y = [3, 2, 4, 9, 5, 10, 11]
plt.scatter(x, y, label='skitscat', color='black', marker='*', s=100)
plt.xlabel('x')
plt.ylabel('y')
plt.title('Scatter Plot Sample')
plt.legend()
plt.show()
```

输出：

![Image00041.jpg](img/Image00041.jpg)

### 堆叠图

堆叠图用于显示条形图中每个条形的数据百分比。显示堆叠图的图例需要一些技巧，请参考以下代码。在新冠肺炎时代，当我们成为全国性的隐居人口时，调节我们的生活节奏非常重要，因此让我们使用 `plt.stackplot` 来可视化一周中我们睡觉、吃饭、工作和玩耍的时间百分比。

```python
import matplotlib.pyplot as plt
days = [1, 2, 3, 4, 5, 6, 7]
sleeping = [4, 5, 5, 1, 3, 9, 10]
eating = [2, 3, 4, 5, 2, 2, 3]
working = [7, 8, 7, 9, 10, 2, 2]
playing = [11, 8, 8, 9, 9, 11, 9]
plt.plot([], [], color='c', label='sleeping')
plt.plot([], [], color='orange', label='Eating')
plt.plot([], [], color='k', label='Working')
plt.plot([], [], color='pink', label='Playing')
plt.stackplot(days, sleeping, eating, working, playing, colors=['c', 'orange', 'k', 'pink'])
plt.xlabel('Days')
plt.ylabel('Hours')
plt.title('Life under COVID-19')
plt.legend()
plt.show()
```

输出：

![Image00042.jpg](img/Image00042.jpg)

### 饼图

我认为显示百分比的一种有用方法是饼图，我将刚刚提到的活动时间相关百分比用饼图表示如下。`startangle` 用于将饼图倾斜到开始时的角度，`shadow` 用于在图表上创建阴影。我还在 `explode` 中突出了第三个元素（=playing），使其稍微突出；在 `autopct` 中，我将其显示为百分比。

```python
import matplotlib.pyplot as plt
days = [1, 2, 3, 4, 5, 6, 7]
sleeping = [4, 5, 5, 1, 3, 9, 10]
eating = [2, 3, 4, 5, 2, 2, 3]
working = [7, 8, 7, 9, 10, 2, 2]
playing = [11, 8, 8, 9, 9, 11, 9]
slices = [10, 3, 2, 9]
activities = ['sleeping', 'eating', 'working', 'playing']
colors = ['cyan', 'purple', 'red', 'yellow']
plt.pie(slices, labels=activities, colors=colors, startangle=90, shadow=True, explode=(0, 0, 0.1, 0), autopct="%1.1f%%")
plt.xlabel('Days')
plt.ylabel('Hours')
plt.title('Life under COVID-19')
plt.legend()
plt.show()
```

输出：

![Image00043.jpg](img/Image00043.jpg)



### 3D 图

世界上有许多现象无法仅从二维角度进行判断。例如，仅凭日本国内感染新型冠状病毒的人数，无法判断其感染风险。评估感染风险时，还应纳入其他变量，如 PCR 检测数量、死亡率，以及定性评估。

同样，在深度学习的监督学习中，目标是找到使损失（正确答案与模型输出之间的误差）最小化的权重，但在一个维度上可能微不足道的值，在另一个维度上可能会收敛（陷入）到一个鞍点，该点在另一个维度上是最大值。

将维度可视化对于捕捉事物的本质非常重要，因此我将解释如何使用 `mpl_toolkits.mplot3D` 中的 `Axes3D` 在三维空间中进行可视化。请尽快尝试运行以下代码。

```python
### 3D Plot
import numpy as np
from matplotlib import cm
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

def plot_3d_func(X, Y, Z):
    """Three-dimensional plot of a function Z with inputs of two variables X and Y

    Args:
        X: ndarray
        Y: ndarray
        Z: ndarray
    """
    fig = plt.figure(figsize=(10, 10))
    ax = fig.add_subplot(1, 1, 1, projection="3d")
    ax.set_xlabel("x", size=16)
    ax.set_ylabel("y", size=16)
    ax.set_zlabel("z", size=16)
    ax.plot_surface(X, Y, Z, cmap=cm.coolwarm)
    # ax.plot_surface(X, Y, Z, cmap=cm.summer)
    ax.contour(X, Y, Z, colors="blue", offset=-1)
    # ax.scatter(X, Y, Z)
    plt.show()

def func_z1(X, Y):
    return X**2 + Y**2

### Generates 256 elements equally spaced from -10 to 10
x = np.linspace(-10, 10, 256)
y = np.linspace(-10, 10, 256)

### Grid Generation
X, Y = np.meshgrid(x, y)

### Calling func_z1
Z = func_z1(X, Y)

### 3D Plot
plot_3d_func(X, Y, Z)
```

输出：

![3D Plot Output](img/Image00044.jpg)

你现在可能看到一个等高线图，其底部有碗状的等高线，如上图所示。这是一个可视化以下内容的图表：

![Function Visualization](img/Image00045.jpg)

你可以通过 `Axes3D.plot_surface` 和 `Axes3D.contour` 绘制三维曲面。你可以通过 `cmap` 参数指定颜色映射，这是 `plot_surface` 的一个参数。被注释掉的 `cm.summer` 也有漂亮的颜色，请尝试一下。此外，如果你使用 `Axes3D.scatter` 代替 `contour`，你可以绘制三维散点图。在这个例子中，我们绘制了一个函数，但三维散点图也经常用于绘制真实数据。

`Numpy.meshgrid` 是一种生成网格的方法。你可以将网格视为 x 轴和 y 轴定义域中所有元素组合的网格。用语言解释很困难，所以让我们运行以下源代码。

```python
x_sample = np.array([1, 2, 3])
y_sample = np.array([1, 2, 3])

X_sample, Y_sample = np.meshgrid(x_sample, y_sample)

print(X_sample)
print(Y_sample)
```

输出：

```
[[1 2 3]
 [1 2 3]
 [1 2 3]]
[[1 1 1]
 [2 2 2]
 [3 3 3]]
```

上面，我们轻松地获得了 x 从 1 到 3、y 从 1 到 3 的所有整数组合的网格点。这对于可视化以 x 和 y 为参数的函数的输出非常有用。在之前的 3D 图中，我们在 x 轴和 y 轴上分别生成了 256 个元素，这些元素在-10 到 10 之间等距分布，并将所有组合作为网格序列生成。

然后，让我们显示另一个函数，![Function 2](img/Image00046.jpg)。如果你在 `plot_3d_func` 中注释掉 `cmap='summer'` 这一行并运行代码，输出如下。

```python
def func_z2(X, Y):
    return X**3 + Y**2

Z = func_z2(X, Y)
plot_3d_func(X, Y, Z)
```

输出：

![3D Plot of Function 2](img/Image00047.jpg)

然后，让我们显示函数 ![Function 3](img/Image00048.jpg) 的图形。同样，我将 `cmap` 设置为 `coolwarm`。

```python
def func_z3(X, Y):
    return X**2 + Y**3

Z = func_z3(X, Y)
plot_3d_func(X, Y, Z)
```

输出：

![3D Plot of Function 3](img/Image00049.jpg)

请参考官方 `mplot3d` 教程 - Matplotlib 2.0.2 文档，以了解更多关于三维可视化技术的知识，因为你在官方 `mplot3d` 教程中可以学到更多样的方法。

我希望在本章结束时，你能对 Matplotlib 强大的可视化能力有所了解，并且能够绘制任何类型的图表。本书中未涵盖一些功能，因此如果需要，请查看官方教程 (https://matplotlib.org/tutorials/introductory/pyplot.html)。

## 12. Scikit-Learn

Scikit-Learn 提供了多种机器学习算法，你可以轻松尝试。如果你是初学者，在使用 Scikit-Learn 时可能会遇到三个主要难点。

1.  真实数据的预处理
2.  算法的选择
3.  超参数的选择

既然你已经能够在上一章中使用 Numpy/Pandas/Matplotlib 自由地转换和可视化数据的形状和维度，我希望你能够解决 1) 预处理任务。通过运行本章中的示例并尝试它们，我希望你能看到，只需少量代码，你就可以轻松构建机器学习模型并解决预测任务。

2) 关于算法选择，Scikit-Learn 的官方网站有一个非常有用的图表，称为“选择正确的估计器 - scikit-learn 0.22.2 文档”，可以在这里找到，请参考。主要观点是，通过依次回答问题，例如有多少数据可用，以及它是应用非连续标签的分类问题还是预测连续数字的回归问题，可以决定使用哪种算法。

3) 关于超参数的选择（在每个算法中作为执行参数传递的参数、训练轮数等），即使对于以机器学习为生的专业人士来说也很困难，但有一些广为人知的方法，如随机搜索、贝叶斯优化、网格搜索等，因此如果你对这些方法感兴趣，请搜索这些关键词以找到要点。只要所使用的算法没有太大的错误，通过观察损失和准确率等评估指标并运行模拟，就有可能达到一定程度的实际精度，因此本书不会详细介绍。

在本章中，你将首先学习如何使用 Scikit-learn 捆绑的 SVM/RandomForest/XGBoost 软件对你的样本数据进行分类。最后，你将在真实数据上训练你的机器学习模型，以执行分类（标记）和回归（猜测）。

### SVM：支持向量机

SVM 是一种由高级数学理论支持的分类方法，在 2012 年的 ILSVRC 之前，图像识别经常被称为 SVM，SVM 背后的基本思想非常清晰：通过找到最大化数据与分类之间距离的边界平面（或二维数据情况下的边界线）。为此，SVM 采取的方法是将高维数据映射并在高维空间中进行线性分类，这种映射称为核函数，映射称为核技巧。

仅通过解释不容易理解，所以让我们看看样本数据和工作代码。

首先，让我们使用 matplotlib 将要分类的数据绘制在散点图上。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import style
style.use("ggplot")
from sklearn import svm

x = [1, 3, 8, 1.3, 7, 6]
y = [5, 8, 3.4, 2.5, 0.1, 10]

plt.scatter(x, y)
plt.show()
```

输出：

![Scatter Plot of Data](img/Image00050.jpg)

由于我们无法将列表格式输入到 Scikit-Learn 模型中，因此我们将将其转换为 `Numpy.ndarray` 格式，这是一个二维数组。此外，由于 SVM 是监督分类，我们需要准备一些教师标签。教师标签对应于分类标签，其中 0 是标签 1，1 是标签 2。

```python
X = np.array([
    [1, 5],
```




#### SVM 分类器

#### 训练模型

以下代码定义了 SVM 分类器。核函数使用线性映射。

```python
clf = svm.SVC(kernel='linear')
```

以下代码将实际为你执行机器学习（训练）。

```python
clf.fit(X, t)
```

输出：

```
SVC(C=1.0, break_ties=False, cache_size=200, class_weight=None, coef0=0.0, decision_function_shape='ovr', degree=3, gamma='scale', kernel='linear', max_iter=-1, probability=False, random_state=None, shrinking=True, tol=0.001, verbose=False)
```

#### 预测任务

现在我们已经训练好了模型，我们将立即尝试解决预测任务。给定一个新点 `(0.38, 0.8)`，我们想尝试预测它的标签。从人类的角度来看，它看起来会被标记为 0（即与 `(1, 5)` 相同的标签），但我在用 SVM 预测时能够如预期那样进行分类。

```python
print(clf.predict(np.array([[0.38, 0.8]])))
```

输出：

```
[0]
```

#### 可视化决策边界

让我们看看以下代码，以可视化训练好的 SVM 用于决策的边界。

```python
w = clf.coef_[0]
a = -w[0] / w[1]

print(f"weight:{a}")

xx = np.linspace(0, 12)
yy = a * xx - clf.intercept_[0] / w[1]

h0 = plt.plot(xx, yy, '-', label="border line(hyperplane)")
plt.scatter(X[:, 0], X[:, 1], c=y)
plt.legend()
plt.show()
```

输出：

```
weight:-9.899998505029213
```

![Image00051.jpg](img/Image00051.jpg)

#### 评估准确率

让我们看看另外四个未知数，运行预测任务，并计算正确答案的百分比（准确率）。准确率计算为预测与真实结果一致的所有事件的百分比。

```python
X_test = np.array([[0.38, 0.8], [6, 8], [7, 7], [8, 4], [2, 2]])
y_test = np.array([0, 1, 1, 1, 0])

prediction = clf.predict(X_test)

print(f"Accuracy:{100 * len(y_test[y_test == prediction])/len(X_test)}%")
```

输出：

```
Accuracy:100.0%
```

在本研究中创建的 SVM 模型中，对于无需调整的样本数据，预测是 100% 正确的。我认为这证实了核函数对于线性可分（线性可分）的样本数据可能足够准确。

### RandomForest

接下来，让我们使用一种称为 RandomForest 的分类技术创建一个模型，该技术应用决策树（DecisionTree），然后使用我们刚刚使用的训练数据进行训练和测试。

```python
#### Training by RandomForest
from sklearn.ensemble import RandomForestClassifier as classifier

random_forest = classifier(random_state=0)
random_forest.fit(X, t)

#### Inference by RandomForest
X_test = np.array([[0.38, 0.8], [6, 8], [7, 7], [8, 4], [2, 2]])
y_test = np.array([0, 1, 1, 1, 0])

prediction = random_forest.predict(X_test)

print(f"Accuracy:{100 * len(y_test[y_test == prediction])/len(y_test)}%")
```

输出：

```
Accuracy:100.0%
```

即使在 RandomForest 模型中，对于无需调整的样本数据，正确答案的百分比也是 100%。监督学习方法最终可以抽象为从输入数据输出连续或不连续模式的任务。因此，决策树的基本思想是，如果我们依次检查输入数据中的哪些特征取什么值，然后创建像编程中的 if 语句那样的分支条件（分支路径），我们最终可以将条件细化缩小到单个输出，这可以用于预测任务。RandomForest 随机选择这些特征来创建多个决策树，然后根据这些决策树的预测结果通过多数投票决定模型的最终输出。以这种方式使用多个模型进行学习称为集成学习。此外，像 RandomForest 这样，使用整体数据的部分数据并行训练多个模型的方法称为 bagging。

### XGBOOST（分类）

另一方面，迭代提取部分数据并顺序训练的方法称为 boosting。在 boosting 方法中，首先创建一个模型并进行训练，然后调整参数以优先考虑对错误识别数据的正确答案，然后根据前一个模型中错误数据的权重对错误数据进行加权并继续训练，最后作为单个模型生成输出。这种 boosting 应用于一种称为 XgBoost 的方法，该方法经常出现在国际数据分析竞赛 Kaggle 的榜首。由于 boosting 是顺序的，与 RandomForest 等可以并行学习的 bagging 相比，学习时间往往更准确，但需要更多的计算时间。然而，XgBoost 对于典型的线性可分问题并不以非常准确而闻名，对于以下情况只有 40% 的正确率。

```python
#### Training with the XgBoost Model
import xgboost as xgb

xgb_model = xgb.XGBClassifier(random_state=0)
xgb_model.fit(X, t)

#### Inference by XgBoost Model
X_test = np.array([[0.38, 0.8], [6, 8], [7, 7], [8, 4], [2, 2]])
y_test = np.array([0, 1, 1, 1, 0])

prediction = xgb_model.predict(X_test)

print(f"Accuracy:{100 * len(y_test[y_test == prediction])/len(y_test)}%")
```

输出：

```
Accuracy:40.0%
```

### XGBOOST（回归）

到目前为止，我们使用 SVM/RandomForest/XgBoost 使用样本数据执行了分类任务（预测不连续标签）。接下来，让我们使用 XgBoostRegressor 在机器学习中运行回归问题（预测连续值）。

样本训练数据是为 10 个人准备的，包含以下身高和体重数据。正确答案标签是 BMI。如果我们能仅从数据中推导出 BMI 函数，我们就训练了一个使用机器学习从身高和体重预测 BMI 的模型。

```python
X = np.array([
    [160, 45],
    [180, 70],
    [190, 65],
    [155, 48],
    [168, 65],
    [140, 25],
    [95, 15],
    [70, 8],
    [200, 100],
    [178, 66]
])

def get_bmi(hw):
    """ Calculate BMI
    @Args
        hw(np.array([[height, width],...])): weight and height ndarray(ndim=2)
    @Returns
        bmi_arr(np.ndarray): BMI ndarray(ndim=1)
    """
    return hw[:, 1] / ((hw[:, 0] / 100) * (hw[:, 0] / 100))

t = get_bmi(X)
```

以下代码训练 XgBoostRegressor（用于回归任务的 XgBoost 模型）。此外，我们准备了四个人的身高和体重的测试数据，并执行了预测任务。我们能预测这四个人的 BMI 吗？

```python
xgbr_model = xgb.XGBRegressor(random_state=0)
xgbr_model.fit(X, t)

X_test = np.array([
    [169, 65],
    [158, 45],
    [150, 45],
    [175, 65],
])

y_test = get_bmi(X_test)

prediction = xgbr_model.predict(X_test)
```

#### 可视化结果

让我们使用 matplotlib 可视化正确和预测的结果。尽管只有 10 个训练数据，但可以看出正确答案和预测结果非常接近。

```python
import matplotlib.pyplot as plt
plt.title('BMI')
plt.plot(y_test, label="Answer")
plt.plot(prediction, label="Prediction")
plt.legend()
plt.show()
```

输出：

![Image00052.jpg](img/Image00052.jpg)

#### 评估回归任务

在回归任务的评估中，使用误差（预测数据与正确数据之间的差异），误差越小，预测越准确。误差有多种类型，但通常使用均方误差（MSE）或均方根误差（RMSE）。

![Image00053.jpg](img/Image00053.jpg)

Scikit-Learn 也有一个方便的方法来计算这些值，让我们使用它。

```python
from sklearn.metrics import mean_squared_error
mse = mean_squared_error(y_test, prediction)
print(f"Root Mean Square:{np.sqrt(mse)}")
```

输出：

```
Root Mean Square:1.2304201718698495
```




尽管我们只提供了 10 个数据，并且没有对超参数进行任何调优，但我们可以看到误差相对较小。

## 13. Keras

`Keras` 是由 Google 的 Francois Chollet 开发的高级神经网络库，他将其开发为 `TensorFlow` 的封装器。这是一种直观的构建神经网络的方式，即使对于深度学习初学者也是如此。

### LeNet

`AlexNet` 能够在 2012 年图像识别竞赛（ILSVRC2012）中占据主导地位，它是一种卷积神经网络，而这种卷积神经网络是基于 Yann Lecun 教授开发的 `LeNet`。在 `Keras` 中实现 `LeNet` 相对容易，我们希望您能体验到在本文开头的 MNIST 深度学习方法中使用简单神经网络无法达到的准确度。

首先，我们导入必要的库。

```python
import os
import keras

from keras.models import Sequential
from keras.layers.convolutional import Conv2D
from keras.layers.convolutional import MaxPooling2D
from keras.layers.core import Activation
from keras.layers.core import Flatten, Dropout
from keras.layers.core import Dense
from keras.datasets import mnist
from keras.optimizers import Adam
from keras.callbacks import TensorBoard
```

定义 `LeNet` 模型的函数。

```python
def lenet(input_shape, num_classes):
    model = Sequential()

    # 使用 20 个 5 x 5 的滤波器进行卷积，并通过激活函数 Relu 将值传播到下一层
    # 当 padding="same"时，特征图的大小与输入相同，为 28 x 28，因此输出为 28 x 28 x 20。
    model.add(Conv2D(20, kernel_size=5, padding="same", input_shape=input_shape, activation="relu"))

    # 执行最大池化，将特征图压缩为 14 x 14 x 20，处理方法是每 2 x 2 区域寻找最大值。
    model.add(MaxPooling2D(pool_size=(2, 2)))

    # 一种可以应用于 CNN 的通用技术是，随着网络加深，增加卷积层的滤波器数量。
    model.add(Conv2D(50, kernel_size=5, padding="same", activation="relu"))

    # 输出：7 x 7 x 50
    model.add(MaxPooling2D(pool_size=(2, 2)))

    # 将输出转换为向量。
    model.add(Flatten())
    model.add(Dense(500, activation="relu"))

    # 用于分类 num_classes。
    model.add(Dense(num_classes))
    model.add(Activation("softmax"))

    return model
```

加载 MNIST 数据。如果预处理方法能集中在一个地方会很有用，因此我们将其分类如下。

```python
class MNISTDataset():
    def __init__(self):
        self.image_shape = (28, 28, 1)
        self.num_classes = 10

    def get_batch(self):
        (x_train, y_train), (x_test, y_test) = mnist.load_data()
        x_train, x_test = [self.preprocess(d) for d in [x_train, x_test]]
        y_train, y_test = [self.preprocess(d, label_data=True) for d in [y_train, y_test]]
        return x_train, y_train, x_test, y_test

    def preprocess(self, data, label_data=False):
        if label_data:
            data = keras.utils.to_categorical(data, self.num_classes)
        else:
            data = data.astype("float32")
            data /= 255
            shape = (data.shape[0],) + self.image_shape
            data = data.reshape(shape)
        return data
```

每次为评估函数等指定参数并不容易，因此我们定义一个通过给定模型进行训练的类。

```python
class Trainer():
    def __init__(self, model, loss, optimizer):
        self._target = model
        self._target.compile(loss=loss, optimizer=optimizer, metrics=["accuracy"])

    def train(self, x_train, y_train, batch_size, epochs, validation_split):
        self._target.fit(
            x_train, y_train,
            batch_size=batch_size,
            epochs=epochs,
            validation_split=validation_split
        )
```

加载 MNIST 数据。虽然在预处理中进行了归一化和形状转换，但需要注意的是，输入到卷积神经网络的是 28 x 28 像素的图像，它直接输入而没有展平，因此其形状与本文开头 MNIST 深度学习方法中简单神经网络的输入不同。

```python
dataset = MNISTDataset()
x_train, y_train, x_test, y_test = dataset.get_batch()

print(x_train.shape)
print(y_train.shape)
print(x_test.shape)
print(y_test.shape)
```

输出：

```
(60000, 28, 28, 1)
(60000, 10)
(10000, 28, 28, 1)
(10000, 10)
```

通过如下实例化创建模型：`summary()` 显示模型的摘要。由于参数数量相对较多（1,256,080），建议使用 Colab 的 GPU 模式，因为在 CPU 上训练模型会花费很长时间。

```python
model = lenet(dataset.image_shape, dataset.num_classes)
model.summary()
```

输出：

```
Model: "sequential_5"
_________________________________________________________________
Layer (type)                 Output Shape              Param #   
=================================================================
conv2d_9 (Conv2D)            (None, 28, 28, 20)        520       
_________________________________________________________________
max_pooling2d_9 (MaxPooling2 (None, 14, 14, 20)        0         
_________________________________________________________________
conv2d_10 (Conv2D)           (None, 14, 14, 50)        25050     
_________________________________________________________________
max_pooling2d_10 (MaxPooling (None, 7, 7, 50)          0         
_________________________________________________________________
flatten_5 (Flatten)          (None, 2450)              0         
_________________________________________________________________
dense_9 (Dense)              (None, 500)               1225500   
_________________________________________________________________
dense_10 (Dense)             (None, 10)                5010      
_________________________________________________________________
activation_5 (Activation)    (None, 10)                0         
=================================================================
Total params: 1,256,080
Trainable params: 1,256,080
Non-trainable params: 0
_________________________________________________________________
```

通过 `Trainer` 类执行训练。使用 `Adam()` 调整学习率。

```python
trainer = Trainer(model, loss="categorical_crossentropy", optimizer=Adam())
trainer.train(x_train, y_train, batch_size=128, epochs=20, validation_split=0.2)
```

输出：




### 模型训练与评估

在 48000 个样本上训练，在 12000 个样本上验证。

```
Epoch 1/20
48000/48000 [==============================] - 6s 118us/step - loss: 0.0087 - accuracy: 0.9969 - val_loss: 0.0415 - val_accuracy: 0.9904
Epoch 2/20
48000/48000 [==============================] - 5s 111us/step - loss: 0.0067 - accuracy: 0.9978 - val_loss: 0.0339 - val_accuracy: 0.9923
Epoch 3/20
48000/48000 [==============================] - 5s 110us/step - loss: 0.0052 - accuracy: 0.9984 - val_loss: 0.0400 - val_accuracy: 0.9908
Epoch 4/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0044 - accuracy: 0.9984 - val_loss: 0.0538 - val_accuracy: 0.9889
Epoch 5/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0043 - accuracy: 0.9986 - val_loss: 0.0519 - val_accuracy: 0.9911
Epoch 6/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0047 - accuracy: 0.9985 - val_loss: 0.0539 - val_accuracy: 0.9896
Epoch 7/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0037 - accuracy: 0.9989 - val_loss: 0.0573 - val_accuracy: 0.9906
Epoch 8/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0032 - accuracy: 0.9990 - val_loss: 0.0474 - val_accuracy: 0.9920
Epoch 9/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0044 - accuracy: 0.9987 - val_loss: 0.0448 - val_accuracy: 0.9908
Epoch 10/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0034 - accuracy: 0.9989 - val_loss: 0.0664 - val_accuracy: 0.9887
Epoch 11/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0036 - accuracy: 0.9988 - val_loss: 0.0467 - val_accuracy: 0.9920
Epoch 12/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0025 - accuracy: 0.9994 - val_loss: 0.0508 - val_accuracy: 0.9904
Epoch 13/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0017 - accuracy: 0.9994 - val_loss: 0.0515 - val_accuracy: 0.9912
Epoch 14/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0028 - accuracy: 0.9990 - val_loss: 0.0639 - val_accuracy: 0.9898
Epoch 15/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0031 - accuracy: 0.9991 - val_loss: 0.0553 - val_accuracy: 0.9917
Epoch 16/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0024 - accuracy: 0.9994 - val_loss: 0.0482 - val_accuracy: 0.9918
Epoch 17/20
48000/48000 [==============================] - 5s 110us/step - loss: 5.0420e-04 - accuracy: 0.9998 - val_loss: 0.0547 - val_accuracy: 0.9919
Epoch 18/20
48000/48000 [==============================] - 5s 110us/step - loss: 1.6923e-04 - accuracy: 0.9999 - val_loss: 0.0563 - val_accuracy: 0.9915
Epoch 19/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0059 - accuracy: 0.9981 - val_loss: 0.0553 - val_accuracy: 0.9904
Epoch 20/20
48000/48000 [==============================] - 5s 109us/step - loss: 0.0022 - accuracy: 0.9994 - val_loss: 0.0607 - val_accuracy: 0.9904
```

我们将对创建的模型执行数字识别预测任务，并查看损失和正确率。在本文开头介绍的最短 MNIST 章节中引入的具有平坦输入的神经网络中，测试数据的正确率约为 97-98%，而 LeNet 能够将测试数据的正确率提高到 99.1%。他们能够将准确率提高到即使包含在内，也能在 100 张卡片中只错一张或错一张的程度。这一壮举被认为与卷积网络的结构受到人类视觉皮层启发的事实有关。

```python
score = model.evaluate(x_test, y_test, verbose=0)
y_pred = model.predict(x_test)

print(f"Loss:{score[0]}, Accuracy:{score[1]}")
```

输出：

```
Loss:0.04733146464541562, Accuracy:0.9912999868392944
```

### VGG

牛津大学的 VGG 在 ILSVRC2014 中获得第二名，他们使用了一个名为 ImageNet 的超过一百万张图像的数据集的预训练模型。在本章中，为了开发更实用的人工智能应用程序，我们将使用此模型来识别任意图像，并运行源代码来预测图像中描绘的内容。首先，我们将要识别的图像上传到 Colab 的临时区域。点击 Colab 左上角菜单中的文件夹图标，然后点击上传按钮，上传任何你想要的图像文件。如果将它们放在如图所示的最父文件夹中，则可以通过指定当前目录的相对路径来引用它们。作者上传了一张在日本某个动物园拍摄的山羊图片。

![](img/Image00054.jpg)

首先，让我们使用`matplotlib`确保图像已上传并由 Colab 处理。

```python
import matplotlib.pyplot as plt
### 请从左侧文件夹标记上传任何文件，然后指定它。
image_path = "goat.png"

image = Image.load_img(image_path, target_size=(188, 280))

plt.imshow(image)

plt.show()
```

输出：

![](img/Image00055.jpg)

然后，我们导入加载 VGG 预训练模型所需的库。

```python
from keras.applications.vgg16 import VGG16
from keras.applications.vgg16 import preprocess_input, decode_predictions

import keras.preprocessing.image as Image

import numpy as np
```

以下简单代码可用于加载在 ImageNet 上预训练的`VGG16`模型。

```python
model = VGG16(weights="imagenet", include_top=True)
```

接下来，让我们尝试图像识别。`ImageNet`是一个包含超过一百万张 224 x 224 像素图像的数据集，因此我们调整原始图像的大小，训练它们，并运行预测任务。因此，我们使用`decode_predictions`将其转换为标签。

```python
image_path = "goat.png"
image = Image.load_img(image_path, target_size=(224, 224))

x = Image.img_to_array(image)

x = np.expand_dims(x, axis=0)

x = preprocess_input(x)

result = model.predict(x)

result = decode_predictions(result, top=10)[0]

for res in result:

    print(f"Label:{res[1]}, Probability:{round(100 * res[2], 1)}%")
```

输出：

```
Label:ram, Probability:36.3%
Label:ox, Probability:17.8%
Label:borzoi, Probability:17.5%
Label:oxcart, Probability:7.1%
Label:Ibizan_hound, Probability:4.8%
Label:worm_fence, Probability:2.9%
Label:wallaby, Probability:2.8%
Label:llama, Probability:1.6%
Label:hog, Probability:1.0%
Label:kelpie, Probability:0.6%
```

第一名是公羊。这可能是正确的，但前 10 名中没有山羊（goats），因为 ImageNet 的训练数据中没有很多日本山羊。众所周知，日本数据和 ImageNet 数据是不同的，所以乌冬面和刀削面被判断为意大利面。为了处理日本图像数据，有必要重新训练预训练模型中靠近输出层的一部分，称为微调。本书不涵盖微调，但如果你感兴趣，Qiita 上有一篇文章探讨了通过将所有耦合层连接到`VGG16`并使用 GPU 微调`VGG16`来创建人脸识别 AI。

由于`ImageNet`本身是一个以美国为中心的数据集，我认为如果它看起来像美国，就应该被识别，所以我得到了一张汉堡包的图片并让它识别。

```python
image_path = "hamburger2.png"
### 请从左侧文件夹标记上传任何文件，然后指定它。
image = Image.load_img(image_path, target_size=(224, 224))

plt.imshow(image)

plt.show()
```

输出：

![](img/Image00056.jpg)

```python
x = Image.img_to_array(image)
x = np.expand_dims(x, axis=0)

x = preprocess_input(x)

result = model.predict(x)

result = decode_predictions(result, top=10)[0]

for res in result:

    print(f"Label:{res[1]}, Probability:{round(100 * res[2], 1)}%")
```

输出：




| 标签:芝士汉堡, 概率:100.0%标签:百吉饼, 概率:0.0%标签:牛油果酱, 概率:0.0%标签:热狗, 概率:0.0%标签:肉糕, 概率:0.0%标签:肉馅饼, 概率:0.0%标签:墨西哥卷饼, 概率:0.0%标签:盘子, 概率:0.0%标签:西兰花, 概率:0.0%标签:蘑菇, 概率:0.0% |

然后，令我惊讶的是，他们以 100%的置信度回答说，这是 100%的芝士汉堡，包括汉堡的类型，而且他们 100%正确。毕竟，看来我们应该把 ImageNet 当作一双美国的眼睛。

关于新型冠状病毒（covid-19）的数据链接

公众可以获得各种数据，包括各地区新型冠状病毒检测数量和病例系列数据，以及新型冠状病毒感染人数数据，并且正在举办各种竞赛，因此我为每个最著名的国内和国际竞赛都提供了一个链接。

如果你是数据科学家、机器学习工程师或其他专业人士，运用你的数据分析技能分享分析结果，可能会挽救生命。而如果你是初学者，如果你在运行源代码的同时仔细阅读了这本书，你将足够熟练地创建预测模型并在竞赛中提交结果。

Kaggle 上也已经可以使用`Numpy`/`Pandas`/`Matplotlib`创建 EDA（许多探索性数据分析结果的笔记本），因此你不必参加竞赛也可以参考它们，这非常有帮助。希望你能尝试一下！

Kaggle（英文）
[`www.kaggle.com/covid19`](https://www.kaggle.com/covid19)

SIGNATE（英文/日文）
[`signate.jp/competitions/260`](https://signate.jp/competitions/260)
