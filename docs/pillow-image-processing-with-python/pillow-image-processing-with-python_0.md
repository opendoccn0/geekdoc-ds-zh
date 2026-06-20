
![](img/title_page.jpg)

![Pillow：使用 Python 进行图像处理](img/title_page.jpg)

# Pillow：使用 Python 进行图像处理

#### Michael Driscoll

本书可在 [`leanpub.com/pillow`](http://leanpub.com/pillow) 购买

本版本发布于 2021-03-18

![出版商标志](img/leanpub-logo.png)

*   *   *   *   *

这是一本 [Leanpub](http://leanpub.com) 图书。Leanpub 通过精益出版流程赋能作者和出版商。[精益出版](http://leanpub.com/manifesto) 是指使用轻量级工具和多次迭代来发布进行中的电子书，以获取读者反馈，不断调整直到你拥有正确的书籍，并在完成后建立影响力。

*   *   *   *   *

© 2020 - 2021 Michael Driscoll

## 目录

## 指南

1.  开始阅读

### 关于技术审阅者

#### Ethan Furman

Ethan 主要靠自学成为程序员，他在世纪之交发现了 Python，但近十年后才得以深入探索。当他最终开始时，他爱上了其简洁的语法、无需样板代码以及用代码轻松表达想法的便利。在编写了一个 dbf 库以帮助将公司代码迁移到 Python 之后，他撰写了 PEP 409，为 PEP 435 编写了 Enum 实现，并撰写了 PEP 461。在 PEP 435 之后，他被邀请成为核心开发者，他欣然接受了。

他感谢他的母亲，让他热爱语言、故事和文字。

#### Alessia Marcolini

Alessia 是埃因霍温理工大学的 EIT Digital 数据科学学生。她是 HK3lab 的初级数据科学家，致力于机器学习/深度学习框架，以整合多种医学成像模式和不同的临床数据，从而为人类和兽医健康获得更精确的预后/诊断生物标志物。

自 2017 年以来，她一直是意大利 Python 社区的志愿者，协助组织 PyCon Italy（意大利国家 Python 会议，每年接待 700 多名国际代表）。2018 年，她还加入了 EuroSciPy（欧洲 Python 科学会议）的组织委员会。

不写代码时，她喜欢跳舞、喝红茶和优质杜松子酒。

### 致谢

写书需要投入大量时间。幸运的是，我从一开始就得到了几位非常有帮助的人的支持。Ethan Furman 再次作为技术审阅者和编辑加入了本书。Alessia Marcolini 也作为技术审阅者提供了帮助，并给了我很多反馈。非常感谢！

Mike Barnett（PySimpleGUI 的创建者）鼓励我写一本关于 Pillow 的书，并在本书的 GUI 示例反馈方面提供了帮助。Steve Barnes 也帮助发现了一些小错误或提出了很好的建议，使各章节变得更好。

我还要感谢我的 Beta 读者：

*   Jase Lindgren，早期的 Beta 读者，帮助我发现了一些拼写错误并提供了很好的反馈。

*   Ruud van der Ham 也对 PySimpleGUI 和 Pillow 提供了一些很好的评论。

*   Roy Neilsen 审阅了本书的许多章节

感谢你们所有人的帮助！

Alex Clark，Pillow 分支的创建者，也一直给予鼓励。感谢所有曾经和现在是 Pillow 核心开发者的人。你们太棒了！

以及任何我可能遗漏的人，还有你，也谢谢你！

感谢你阅读本书！

*   Mike

### 引言

Python 编程语言有数千个可以从 Python 包索引安装的包，你可以用它们来增强你的代码。在 Python 中处理图像有很多流行的包，例如 `scikit-image`、`OpenCV` 和 `NumPy`。然而，对于本书，你将学习如何使用 `Pillow` 包，它是 `Python Imaging Library` 的友好分支。

Python Imaging Library 为你的 Python 安装添加了图像处理功能。Pillow 是 Python Imaging Library 的 Python 3 版本。根据 Pillow 的文档，它为你提供了“广泛的文件格式支持、高效的内部表示和相当强大的图像处理能力。”

在本书结束时，你将能够完成以下所有任务：

*   打开图像

*   提取直方图数据

*   提取图像元数据

*   应用图像变换

*   添加滤镜

*   裁剪图像

*   增强图像

*   组合图像

*   基本绘图

*   以及更多！

Pillow 是一个强大的库，你可以用于通用图像处理。如果你需要进行逐像素操作，需要检查或更改像素，你会发现 Pillow 相对较慢。对于这种用例，你可能需要考虑使用像 `NumPy` 这样的库。

你还将使用 PySimpleGUI 工具包，结合 Pillow 构建小型应用程序。本书中的 PySimpleGUI 部分完全是可选的，但有助于演示你将要学习的概念。如果你想，可以完全跳过它们。

#### 本书适合谁？

本书面向中级开发者。理想的读者应该已经了解 Python 语言，并理解如何安装第三方包。

#### 关于作者

Mike Driscoll 使用 Python 编程已有十多年。当 Mike 不为工作编程时，他在他的[博客](https://www.blog.pythonlibrary.org/)上撰写关于 Python 的文章，并为 Real Python 做贡献。他曾与 Packt Publishing 和 No Starch Press 合作担任技术审阅者。Mike 还写过几本书。

你可以在他的[博客](https://www.blog.pythonlibrary.org/books/)上查看 Mike 所有书籍的完整列表。

#### 约定

本书没有太多特殊约定。你需要了解的主要约定是代码块将如下所示：

```
1 import PIL
2 
3 # do something fun!
```

当在句子中引用代码时，你会看到它以 `monospace` 显示。

图像将用章节和图像编号标记，以便于参考。

除此之外，没有其他约定！

#### 要求

本书是为 `Python 3` 编写的。示例可能在 Python 2 中有效，但未在 Python 2 中测试。

你需要安装 `Pillow` 才能使用本书中的示例。可以使用 `pip` 安装 Pillow：

```
1 python3 -m pip install --upgrade pip
2 python3 -m pip install --upgrade Pillow
```

Linux 用户也可以使用他们的 Linux 包管理器安装 `python-imaging` 来安装 Pillow，如果他们更喜欢这种方式。

如果你想从源代码安装 Pillow，你应该参考[文档](https://pillow.readthedocs.io/en/stable/installation.html)获取最新说明。

如果你想使用本书中的 `PySimpleGUI` 示例，那么你也需要使用以下命令安装它：

```
1 python3 -m pip install PySimpleGUI
```

注意：PySimpleGUI 使用 LGPLv3 许可证，这要求你保持库的开源。如果你计划使用 PySimpleGUI，请确保你理解 LGPLv3 在商业使用方面的限制。

PySimpleGUI 默认使用 Tkinter。你可以通过更改 `import` 来使用 wxPython 或 PyQt 的 PySimpleGUI。对于本书，你将使用默认的 PySimpleGUI。

在 Ubuntu 上，你可能需要安装 `python3-tk`，因为 PySimpleGUI 依赖于 Tkinter，而 Tkinter 并不总是包含在系统 Python 安装中。

#### 本书源代码

本书的源代码可以在 Github 上找到：

*   [`github.com/driscollis/image_processing_with_python`](https://github.com/driscollis/image_processing_with_python)

#### 读者反馈

我欢迎对我作品的反馈。如果你想让我知道你对本书的看法，可以将评论发送到以下地址：

*   comments@pythonlibrary.org

#### 勘误



我尽力避免在写作中出现错误，但偶尔仍会发生。如果您在本书中发现任何错误，请随时通过以下电子邮件告知我：

*   errata@pythonlibrary.org

#### 封面艺术

封面艺术由 WolfOrDeer Collony 创作。

现在，让我们开始吧！

## 第 1 章 - Pillow 基础

Pillow 的主要模块名为 `Image`。该模块用于将照片加载到 Python 可以使用的对象中。它提供了几个工厂函数，可用于从文件加载图像和创建新图像。

在所有的 Pillow 代码中，你都会用到 `Image` 模块。它包含许多可用于基本图像处理的实用函数。

在本章中，你将学习以下主题：

*   打开图像

*   保存图像

*   保存时更改压缩

*   读取方法

*   创建缩略图

*   创建图像查看器

让我们从学习如何打开图像开始吧！

### 打开图像

Pillow 允许你打开多种不同的图像文件类型。以下是 Pillow 支持的一些常见格式：

*   BMP

*   GIF

*   ICO

*   JPEG

*   PNG

*   TIFF

你可以通过在终端中运行以下命令来查看你的 Pillow 安装支持哪些格式：

```
python3 -m PIL
```

这将输出你的操作系统上 Pillow 支持的所有图像格式。

最大图像尺寸受文件格式限制，但在撰写本文时通常约为 2 GB。对于 ICO 文件类型，最大尺寸为 256x256。

你可以用三行代码打开并向用户显示图像。要了解如何实现这一壮举，请打开一个 Python 编辑器，创建一个名为 `open_image.py` 的新文件，然后添加以下代码：

```
# open_image.py

from PIL import Image

image = Image.open("flowers.jpg")
image.show("flowers")
```

第一行代码是作为注释的 Python 文件名。然后你导入了 `Image` 模块。接下来，你调用 `open()` 函数，该函数接受一个文件路径。`open()` 函数还可以接受一个 `mode` 参数（必须设置为 "r"）和一个 `formats` 参数，后者是一个用于尝试加载图像的文件格式的 `list` 或 `tuple`。

**注意：你可以通过在 [GitHub](https://github.com/driscollis/image_processing_with_python) 上下载源代码来获取本章中使用的图像。**

大多数情况下，你只需使用文件路径，让 Pillow 智能检测并加载正确的图像类型即可。

最后一行代码使用了 `image` 对象的 `show()` 方法。此方法主要用于调试。它会将图像以 PNG 格式保存到临时文件中。然后，它会尝试使用平台的原生图像查看器来显示 PNG 文件类型的图像。

运行此代码时，你将看到类似以下的内容：

![](img/images----chp1----01_open_image.png)

图 1-1：使用 Pillow 显示图像

`show()` 函数接受一个 `title` 参数，可用于设置图像窗口的标题。请注意，这仅适用于支持设置标题的查看器。

你可以通过使用 Python 的 `dir()` 方法来内省 `image` 对象，从而了解你可以用它做什么。在你的终端（或 Windows 上的 cmd.exe）中加载一个 Python 解释器，并运行以下命令：

```
>>> from PIL import Image
>>> image = Image.open("flowers.jpg")
>>> dir(image)
['_Image__transformer', '__array_interface__', '__class__', '__copy__', 
'__delattr__', '__dict__', '__dir__', '__doc__', '__enter__', '__eq__', 
'__exit__', '__format__', '__ge__', '__getattribute__', '__getstate__', 
'__gt__', '__hash__', '__init__', '__init_subclass__', '__le__', '__lt__',
 '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', 
'__repr__', '__setattr__', '__setstate__', '__sizeof__', '__str__', 
'__subclasshook__', '__weakref__', '_close_exclusive_fp_after_loading', 
'_copy', '_crop', '_dump', '_ensure_mutable', '_exclusive_fp', '_exif', 
'_expand', '_get_safe_box', '_getexif', '_getmp', '_min_frame', '_new', 
'_open', '_repr_png_', '_seek_check', '_size', 'alpha_composite', 'app', 
'applist', 'bits', 'category', 'close', 'convert', 'copy', 'crop', 
'custom_mimetype', 'decoderconfig', 'decodermaxblock', 'draft', 
'effect_spread', 'entropy', 'filename', 'filter', 'format', 
'format_description', 'fp', 'frombytes', 'get_format_mimetype', 'getbands', 
'getbbox', 'getchannel', 'getcolors', 'getdata', 'getexif', 'getextrema', 
'getim', 'getpalette', 'getpixel', 'getprojection', 'height', 'histogram', 
'huffman_ac', 'huffman_dc', 'icclist', 'im', 'info', 'layer', 'layers', 
'load', 'load_djpeg', 'load_end', 'load_prepare', 'load_read', 'mode', 
'palette', 'paste', 'point', 'putalpha', 'putdata', 'putpalette', 
'putpixel', 'pyaccess', 'quantization', 'quantize', 'readonly', 'reduce', 
'remap_palette', 'resize', 'rotate', 'save', 'seek', 'show', 'size', 
'split', 'tell', 'thumbnail', 'tile', 'tobitmap', 'tobytes', 'toqimage',
'toqpixmap', 'transform', 'transpose', 'verify', 'width']
```

在本书的后续部分，你将学习许多这些图像方法和属性。以单个或双个下划线开头的项目在 Python 中被视为私有。在大多数情况下，你不会自己使用它们。

你可以使用 Pillow 通过其中一些属性来了解更多关于 `image` 对象的信息：

```
>>> from PIL import Image
>>> image = Image.open("flowers.jpg")
>>> image.size
(2048, 1365)
>>> width, height = image.size
>>> width
2048
>>> height
1365
>>> image.filename
'flowers.jpg'
>>> image.format
'JPEG'
>>> image.format_description
'JPEG (ISO 10918)'
```

使用 Pillow，你可以将图像的 `size` 作为整数元组获取。在此示例中，你将它们保存为 `width` 和 `height`。你还可以从 `image` 对象获取 `filename`，以及图像的格式和描述。

让我们继续学习如何保存图像！

### 保存图像

使用 Pillow 保存图像非常简单。如果你回到上一节，你会看到在你打印出的属性和方法列表中有一个 `save()` 方法。

要了解其工作原理，你可以将之前的花卉照片从 JPG 转换为 PNG。继续创建一个名为 `save_image.py` 的新文件，并添加以下代码：

```
# save_image.py

import pathlib

from PIL import Image


def image_converter(input_file_path, output_file_path):
    image = Image.open(input_file_path)
    image.save(output_file_path)
    original_suffix = pathlib.Path(input_file_path).suffix
    new_suffix = pathlib.Path(output_file_path).suffix
    print(f"Converting {input_file_path} from {original_suffix} " 
          f"to {new_suffix}")

if __name__ == "__main__":
    image_converter("flowers.jpg", "flowers.png")
```

这里你使用了 Python 内置的 `pathlib` 模块，从传递给 `image_converter()` 函数的图像文件名中获取图像后缀。在函数内部，你使用 Pillow 打开 `input_file_path`。然后使用 `output_file_path` 名称保存它。

`save()` 函数还允许你传入一个特定的 `format` 参数。如果未使用该参数，Pillow 将使用图像的后缀来以编程方式确定将其保存为何种图像格式。不过你很少会使用该参数，这就是为什么在此示例中没有展示它的原因。




运行此代码后，你应该会找到一个带有 PNG 扩展名的新图像文件。当从 JPG 转换为 PNG 时，你可能会看到生成的图像文件大小增长相当多。当我使用提供的图像文件运行此示例时，它作为 JPG 开始时为 266 KB，但生成的 PNG 重量为 2.6 MB，大约大了 10 倍！

发生这种情况的原因是 JPG 是一种压缩格式，而 PNG 是一种无损格式，尽管 PNG 确实支持无损压缩。PNG 文件必须保存所有像素，包括 JPG 正在压缩的像素。这意味着当你将 JPG 转换为 PNG 时，你正在尝试恢复那些缺失的像素。

### 在保存期间更改压缩

Pillow 支持使用不同的质量设置保存文件。这有助于减小文件大小。以下照片为 7.7 MB：

![](img/images----chp1----blue_flowers.png)

图 1-2：蓝色花朵

你可以通过将质量设置为低于 100% 来减小文件大小。如果你告诉 Pillow 在保存时尝试优化，也会有所帮助。

要了解其工作原理，请创建一个名为 `save_image_with_compression.py` 的新文件，并添加以下代码：

```
# save_image_with_compression.py

import pathlib

from PIL import Image


def image_quality(input_file_path, output_file_path, quality):
    image = Image.open(input_file_path)
    image.save(output_file_path, quality=quality, optimize=True)

if __name__ == "__main__":
    image_quality("blue_flowers.jpg",
                  "blue_flowers_compressed.jpg",
                  quality=95)
```

在这里，你告诉 Pillow 使用 `95` 的质量并设置 `optimize` 为 `True` 来保存花朵照片。如果你运行此代码，结果将是 4 MB 大小。尝试调整质量值，看看在不影响照片视觉质量的情况下，你能将文件压缩到多小。

如果你想压缩 PNG 文件，可以在保存时传递 `compress_level` 参数。它支持 0-9，其中 0 表示不压缩，9 表示最佳压缩。

还有另一种方法可以减小高分辨率照片的文件大小。你将在下一节中学习如何操作！

### 在保存期间更改 DPI

上一节中的蓝色花朵的 DPI 为 240。DPI 是每英寸点数的缩写。大多数你想要发布在网站上的照片应该是 72 dpi，以便它们可以快速加载。

你可以在 Pillow 中保存文件时更改照片的 DPI。创建一个名为 `save_image_with_new_dpi.py` 的新文件，并将此代码添加到其中：

```
# save_image_with_new_dpi.py

import pathlib

from PIL import Image


def image_converter(input_file_path, output_file_path, dpi):
    image = Image.open(input_file_path)
    image.save(output_file_path, dpi=dpi)

if __name__ == "__main__":
    image_converter("blue_flowers.jpg", "blue_flowers_dpi.jpg",
                    dpi=(72, 72))
```

当你想更改照片的 DPI 时，DPI 设置是一个元组。在这种情况下，你正在将花朵照片从 240 DPI 更改为 72 DPI。运行此代码后，新文件将为 1.2 MB。

你可以结合使用 `dpi` 和 `quality` 参数来真正改变文件大小。另一种改变文件大小的方法是调整照片本身的大小。你将在**第 5 章**中了解这一点。

现在让我们更多地了解 Pillow 的读取模式！

### 读取方法

Pillow 支持以其他几种方式读取图像数据。在本节中，你将学习如何使用以下三种方法读取图像：

*   使用上下文管理器

*   从内存中读取图像数据

*   从 tar 归档文件中读取图像

让我们开始吧！

#### 使用上下文管理器

Pillow 的 `open()` 方法可以用作上下文管理器。这意味着它与 Python 的 `with` 语句一起工作。要查看实际操作，请创建一个名为 `open_image_context.py` 的新文件，并将以下内容添加到其中：

```
# open_image_context.py

from PIL import Image

with Image.open("flowers.jpg") as image:
    image.show("flowers")
```

此代码的工作方式与之前的代码非常相似，不同之处在于一旦你离开 `with` 语句块，`image` 对象就会自动清理。

现在让我们了解如何从内存中读取图像。

#### 从内存中读取图像数据

Pillow 可以读取你已加载到内存中的图像。Pillow 文档将此称为读取二进制数据。你可以使用 Python 的 `io` 模块来实现这一点。继续创建一个名为 `open_image_from_memory.py` 的文件，并输入此代码：

```
# open_image_from_memory.py

import io
import urllib.request

from PIL import Image

# Use a real URL to an image here:
url = "http://my_url/photo.jpg"
f = urllib.request.urlopen(url)
data = f.read()

with Image.open(io.BytesIO(data)) as image:
    image.show("Downloaded Image")
```

在此代码中，你从互联网下载图像。你需要找到一个真实的 URL 来使用。例如，你可以使用这个：

```
https://www.blog.pythonlibrary.org/wp-content/uploads/2020/02/py101_thumb.jpg
```

为了实现下载功能，你使用了 Python 的 `urllib` 模块。它返回一个类似文件的对象，允许你将图像读入内存。然后你可以使用 `io.BytesIO` 将其转换为 `Image.open()` 能够理解的内容。如果一切正常，它将下载图像并显示给你！

现在你准备好学习如何从 tar 文件中读取图像了。

#### 从 tar 归档文件中读取图像

Pillow 包含一个 `TarIO` 模块，你可以使用它从 tar 文件加载图像。它接受两个参数：

*   tar 文件路径

*   tar 文件中图像文件的名称

要了解其工作原理，你应该创建一个名为 `open_image_from_tar.py` 的文件，并将此代码放入其中：

```
# open_image_from_tar.py

from PIL import Image, TarIO

fobj = TarIO.TarIO("flowers.tar", "flowers.jpg")
image = Image.open(fobj)
image.show()
```

在这里，你需要使用 Pillow 的 `TarIO()` 类将图像文件加载到内存中。如上所述，你需要传入 tar 文件的路径，后跟你希望提取的图像文件。这将把文件解压到内存中，并允许你使用 `Image.open()` 打开它，该方法接受一个类似文件的对象或文件路径。

现在，在你结束本章之前，让我们做一些实际的事情。在下一节中，你将学习如何使用 Pillow 创建缩略图！

### 创建缩略图

处理照片时的一个常见任务是生成缩略图。所有现代文件浏览器，如 **Windows 资源管理器** 或 Mac 的 **Finder**，都可以自动向你显示图像的缩略图。

考虑到这一点，为什么你想自己创建缩略图呢？如果你正在创建桌面图形用户界面或 Web 应用程序，你几乎肯定需要缩略图。它们比全尺寸图像小得多，这意味着它们在你的应用程序中加载速度会快得多。

在实际应用程序中，你的程序会在向用户显示缩略图之前创建并可能缓存它们以备下次使用。Pillow 使创建缩略图变得容易。

要了解其工作原理，请创建一个名为 `thumbnail_maker.py` 的文件，并输入此代码：

```
# thumbnail_maker.py

from PIL import Image


def create_thumbnail(input_file_path, thumbnail_path, thumbnail_size):
    with Image.open(input_file_path) as image:
        image.thumbnail(thumbnail_size)
        image.save(thumbnail_path, format="JPEG")


if __name__ == "__main__":
    create_thumbnail("flowers.jpg", "flowers.thumbnail", (128, 128))
```

在此代码中，你有 `create_thumbnail()`，它接受以下三个参数：

*   `input_file_path` - 你想要从中创建缩略图的文件路径

*   `thumbnail_path` - 你正在创建的缩略图的文件路径




*   `thumbnail_size` - 一个表示缩略图尺寸的整数元组。

Pillow 的 `thumbnail()` 方法会按照你指定的尺寸调整照片大小，同时保持图像的宽高比——这可以防止缩略图变形。

请注意，在这个示例中，你在调用 `save()` 时使用了非传统的文件扩展名——这就是为什么你需要告诉 Pillow 文件类型应该是 `JPEG`。如果你没有提供这个信息，Pillow 会抛出异常，因为 `thumbnail` 不是有效的图像文件类型。

创建完缩略图后，请检查文件大小并与原始文件大小进行比较。你会很快发现缩略图要小得多，这正是它们在网站和桌面图形用户界面中作为预览如此有用的原因。

说到图形用户界面，你可以在下一节中学习如何将 Pillow 与之结合使用。

### 创建图像查看器

Pillow 允许你使用其 `show()` 方法查看照片。这会打开你操作系统的默认图像查看器。虽然这很方便，但你可以用 Python 编写自己的图像查看器。这使你能够使用自己的代码查看图像。你还可以为应用程序添加新功能，以便在自己的代码中应用 Pillow 提供的其他图像处理能力。实际上，你将创建一系列应用程序，模拟常规照片编辑器的部分功能，但完全用 Python 编写。

在这个示例中，你将使用 `PySimpleGUI` 来制作你的图像查看器。在开始之前，你应该对图形用户界面有所了解。第一个需要理解的概念是 `Elements`（元素）。元素可以是按钮、文本控件或应用程序中可交互的屏幕项目。即使是应用程序中的文本也表示为元素。其他图形用户界面工具包使用 `widgets`（小部件）一词来代替元素。

另一个需要理解的主要概念是 `events`（事件）。当用户按下按钮、敲击键盘、移动鼠标或以其他方式与你的应用程序交互时，就会发生事件。PySimpleGUI 会将这些事件返回给你，你可以对它们做出反应或忽略它们。

标准图形用户界面工具包使用 `event loop`（事件循环）来监控这些事件，并在事件发生时运行相应的代码。使用 PySimpleGUI 时，如果需要，你必须编写自己的事件循环——对于显示表单并获取用户反馈的简单脚本，一次就足够了，因此不需要循环。

现在你了解了图形用户界面工作原理的基础知识，你可以通过创建一个名为 `image_viewer.py` 的文件并添加以下代码来开始创建自己的图像查看器：

```python
# image_viewer.py

import io
import os
import PySimpleGUI as sg
from PIL import Image


file_types = [("JPEG (*.jpg)", "*.jpg"),
              ("All files (*.*)", "*.*")]

def main():
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILE-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image"),
        ],
    ]

    window = sg.Window("Image Viewer", layout)

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "Load Image":
            filename = values["-FILE-"]
            if os.path.exists(filename):
                image = Image.open(values["-FILE-"])
                image.thumbnail((400, 400))
                bio = io.BytesIO()
                image.save(bio, format="PNG")
                window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))

    window.close()


if __name__ == "__main__":
    main()
```

这是一段相当多的代码。让我们将其分解成几个较小的部分：

```python
# image_viewer.py

import io
import os
import PySimpleGUI as sg
from PIL import Image


file_types = [("JPEG (*.jpg)", "*.jpg"),
              ("All files (*.*)", "*.*")]
```

这是你的初始设置代码。你导入了 `PySimpleGUI` 和 PIL 中需要的模块，并将 `file_types` 设置为表单中 `Browse` 按钮的文件选择选项，该按钮默认为 JPEG。

现在你准备好了解 `main()` 函数了：

```python
def main():
    elements = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), enable_events=True, key="-FILE-"),
            sg.FileBrowse(file_types=file_types),
        ],
    ]

    window = sg.Window("Image Viewer", elements)
```

这是你的 `main()` 函数。这 11 行代码定义了你的元素如何布局。PySimpleGUI 使用 Python 列表来布局用户界面。在这种情况下，你告诉它你想在 `Window` 的顶部创建一个 `Image` 小部件。然后你想在它下面添加三个更多的小部件。这三个小部件在表单中从左到右水平排列。它们水平排列的原因是因为它们在一个嵌套列表中。

这三个小部件如下：

*   `Text` - 一个标签元素

*   `Input` - 一个文本输入元素

*   `FileBrowse` - 一个打开文件浏览器对话框的按钮

要为元素启用事件，你需要将 `enable_events` 参数设置为 `True`——这将在元素发生变化时提交一个事件。你禁用 Input 元素使其只读并防止输入——每次按键都会是一个单独的事件，而你的循环没有为此做好准备。任何你以后需要访问的元素也应该被赋予一个名称，即 `key` 参数。这些名称必须是唯一的。

最后要介绍的代码是这些行：

```python
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "Load Image":
            filename = values["-FILE-"]
            if os.path.exists(filename):
                image = Image.open(values["-FILE-"])
                image.thumbnail((400, 400))
                bio = io.BytesIO()
                image.save(bio, format="PNG")
                window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))

    window.close()


if __name__ == "__main__":
    main()
```

这就是你在 PySimpleGUI 中创建事件循环的方式。你从 `window` 对象 `read()` 事件和值。你检查 `Exit` 事件，该事件在你关闭应用程序时发生。你还检查 `file` 事件。这是你之前为 `Input` 元素定义的 `key` 名称。当该元素发生事件时，它将使用该元素的 `key` 或名称添加到 `window` 中。

这是程序的核心部分。当 `file` 事件触发时，你将通过使用 `values` 字典上的键进行查找来获取所选图像。现在你有了图像的路径！你可以使用 Pillow 打开该图像，然后使用 `thumbnail()` 调整其大小。要显示图像，你需要使用 `io.BytesIO` 将文件转换为字节流，这允许你在内存中保存图像。然后你从内存文件中提取字节数据，并将其传递给 `window.update()` 方法末尾的 `sg.Image` 对象。

最后，你通过调用 `Image` 小部件上的 `update()` 并传入 `PhotoImage` 对象来显示图像。你可以通过使用 `window` 对象中包含的 `image` 键来实现这一点。

当你运行这段代码时，你会得到类似这样的结果：

![](img/images----chp1----image_viewer_sg.png)

图 1-3：未加载图像的图像查看器

这是图像查看器在未加载图像时的样子。如果你加载一张图像，它会看起来像这样：



![](img/images----chp1----image_viewer_sg2.png)

图 1-4：加载了图像的图像查看器

看起来不错吧？试试在你的电脑上打开一张照片吧！

### 总结

Pillow 的 `Image` 模块可用于许多不同的图像处理任务。本章仅仅触及了使用 Pillow 可以完成的众多功能的皮毛。

你学习了以下内容：

*   打开图像

*   保存图像

*   在保存时更改压缩方式

*   读取方法

*   创建缩略图

*   创建图像查看器

这些主题让你对如何开始使用 Pillow 并创建一个小型 GUI 应用程序有了基本的了解。在下一章中，你将学习如何使用 Pillow 处理颜色。

## 第 2 章 - 颜色

Pillow 还允许你处理图像中的颜色。例如，你可以提取图像中所有颜色的列表，或者你可以逐像素或整体地更改图像的颜色。

在本章中，你将学习以下主题：

*   理解颜色

*   使用 Pillow 获取 RGB 值

*   从图像中获取颜色

*   更改像素颜色

*   转换为黑白

*   创建四色照片

*   创建深褐色照片

*   创建图像转换器 GUI

让我们从学习计算机中颜色的工作原理开始吧！

### 理解颜色

使用计算机表示颜色有几种不同的方式。其中一种最流行的方式称为 *RGBA*。这些字母指定了图像中特定像素的红色、绿色、蓝色和 Alpha（透明度）的含量。每个值都是一个整数，范围从 0（无颜色）到 255（最大颜色），因为它们是使用 8 位无符号整数表示的。

像素是屏幕上的一个点。一个 1080p 的屏幕由 1,920 像素 x 1,080 像素或 2,073,600 个独立像素组成。如你所见，大多数计算机显示器的屏幕上都有数百万个像素。RGB 值告诉你的计算机应该显示什么色调的颜色。

Pillow 也支持 RGBA。RGBA 中的 alpha 值告诉计算机像素应该有多透明。这种透明度允许你“看穿”图像看到背景。要向 Pillow 传递 RGBA 颜色，你必须传入一个包含四个整数值的元组。例如，`绿色` 由 `(0, 255, 0, 255)` 表示。

以下是一些使用 RGBA 值的常见颜色：

*   红色 - (255, 0, 0, 255)

*   绿色 - (0, 255, 0, 255)

*   蓝色 - (0, 0, 255, 255)

*   白色 - (255, 255, 255, 255)

*   黑色 - (0, 0, 0, 255)

*   灰色 - (128, 128, 128, 255)

*   黄色 - (255, 255, 0, 255)

如果 RGBA 元组中的 alpha 值为零，那么像素将是不可见的。此时红色、绿色和蓝色的值是什么都无关紧要，因为你将无法看到它们。

RGB 被用于在计算机中表示颜色，因为屏幕会发光。当你使用光时，三原色是红色、绿色和蓝色。这被称为 *加色模型*。另一种流行的色彩模型是 CMYK，即青色（蓝色）、品红色（红色）、黄色和黑色。这种模型被打印机用来创建你在纸张上看到的颜色。

现在你对颜色的表示方式有了基本的了解，让我们来看看如何使用 Pillow 应用这些知识！

### 使用 Pillow 获取 RGB 值

Pillow 为你提供了获取颜色所需的工具，而无需记忆 RGB 值。你可以使用 `ImageColor.getcolor()` 通过更易于人类理解的名称来获取 RGB 值。此函数接受两个参数：

*   `color` - 颜色的名称，作为字符串

*   `mode` - 使用哪种颜色模式，例如 RGBA

`ImageColor` 可以理解 140 种标准的 HTML 颜色名称。颜色名称不区分大小写，这意味着 “red” 和 “Red” 都会返回相同的颜色。你可以使用十六进制颜色说明符从 `ImageColor` 模块获取 RGB 值。Pillow 还支持色相-饱和度-亮度 (HSL) 和色相-饱和度-值 (HSV) 函数。

色相-饱和度-亮度 (HSL) 和色相-饱和度-值 (HSV) 是 RGB 模型的替代表示。它们旨在更接近地模拟人类视觉感知颜色的方式。

有关这些替代颜色名称如何工作的更多信息，请参阅 `ImageColor` 的 [文档](https://pillow.readthedocs.io/en/stable/reference/ImageColor.html)。

要查看这一切是如何工作的，请打开一个 Python 终端并尝试运行以下代码：

```
>>> from PIL import ImageColor
>>> ImageColor.getcolor('#ff0000', 'RGBA')
(255, 0, 0, 255)
>>> ImageColor.getcolor('red', 'RGBA')
(255, 0, 0, 255)
>>> ImageColor.getrgb("hsv(0, 100%, 100%)")
(255, 0, 0)
```

每个示例都展示了如何获取“红色”的 RGB 值。请注意，当你使用 HSV 值时，Pillow 返回的 RGB 值不包含 alpha 通道。HSV 与 RGBA 不完全兼容，因为 HSV 没有 alpha 值。Pillow 使用 `getrgb()` 将其转换为 RGB。

你可以通过访问 `ImageColor` 模块的 `colormap` 属性来获取 Pillow 支持的所有命名颜色的完整列表：

```
>>> ImageColor.colormap
{'aliceblue': '#f0f8ff', 'antiquewhite': '#faebd7', 'aqua': '#00ffff', 
'aquamarine': '#7fffd4', 'azure': '#f0ffff', 'beige': '#f5f5dc', 
'bisque': '#ffe4c4', 'black': '#000000', 'blanchedalmond': '#ffebcd', 
...}  # 为简洁起见已截断
```

当你访问 `colormap` 时，它将返回一个包含 140 多种颜色的 Python 字典。字典的键是 HTML 颜色名称，而值是相应颜色的十六进制表示。上面的输出已被缩写。这些颜色都是 RGB 格式，而不是 RGBA。在你的机器上尝试一下，看看有哪些颜色名称可用。

你可以在循环中使用 `colormap` 来获取每种颜色的 RGBA 值。要查看其工作原理，请创建一个名为 `color_test.py` 的文件并添加以下代码：

```python
# color_test.py

from PIL import ImageColor


def get_rgb_value(color_name):
    return ImageColor.getcolor(color_name, "RGBA")


if __name__ == "__main__":
    for color in ImageColor.colormap:
        print(f"{color} = {get_rgb_value(color)}")
```

这里你创建了 `get_rgb_value()` 函数，它接受一个颜色名称。然后它使用你指定的 `color_name` 返回 `ImageColor.getcolor()`。为了使这更有趣，你在末尾添加了一个 `for` 循环，该循环遍历 `colormap` 中的所有名称并打印它们。

以下是此代码生成的前三行输出：

```
aliceblue = (240, 248, 255, 255)
antiquewhite = (250, 235, 215, 255)
aqua = (0, 255, 255, 255)
```

现在让我们来了解如何从图像中获取颜色！

### 从图像中获取颜色

Pillow 允许你使用 `Image` 模块的 `getcolors()` 函数获取图像中所有颜色的列表。此功能的一个用例是检查图像中是否存在特定颜色，或者检查某种颜色是否不存在。

在编写一些代码之前，你需要找到一张图像。你可以使用这张包含在本书代码 [GitHub](https://github.com/driscollis/image_processing_with_python) 仓库中的厚嘴鸻鸟图片：

![](img/images----chp2----cape_thick_knee.png)

图 2-1：厚嘴鸻

继续创建一个名为 `image_colors.py` 的新文件并输入以下代码：

```python
# image_colors.py

from PIL import Image


def get_image_colors(image_path):
    with Image.open(image_path) as image:
        colors = image.getcolors()

    return colors


if __name__ == "__main__":
    print(get_image_colors("cape_thick_knee.jpg"))
```

当你运行此代码时，你将看到类似以下的输出：



```
1 [(28, (255, 255, 255)), (31, (253, 253, 253)), (89, (251, 251, 251)), 
2 (262, (249, 249, 249)), (551, (247, 247, 247)), (511, (245, 245, 245)), 
3 (583, (243, 243, 243)), (865, (241, 241, 241)), (1135, (239, 239, 239)), 
4 ...]
```

此输出表明，Pillow 找到了 28 个颜色为 (255, 255, 255) 的像素，31 个颜色为 (253, 253, 253) 的像素，依此类推（此处已截断）。`getcolors()` 函数有一个 `maxcolors` 参数，默认值为 256 种颜色。如果你使用的图像恰好包含超过 256 种颜色，`getcolors()` 将返回 `None`。

如果你的照片出现这种情况，你需要将 `maxcolors` 的值调高。尝试使用上面的代码加载这张蝴蝶图片：

![](img/images----chp2----butterfly.png)

图 2-2：蝴蝶

如果你重新运行代码，它将返回 `None` 而不是颜色列表。你需要通过实验来确定 `maxcolor` 的值需要设为多少，才能让它为你返回一些颜色。

现在，让我们应用所学的关于获取颜色的知识，并学习如何更改像素的颜色！

### 更改像素颜色

学习如何更改像素的第一步是确定你想更改哪些像素。当然，这需要你有一张图像。为了简化操作，你可以使用 Pillow 在内存中创建一个空白图像，并为其添加一些颜色。

处理图像时，你需要记住图像的像素是通过 x 和 y 坐标来寻址的。这些坐标分别指定了像素在图像中的水平和垂直位置。起始点被称为*原点*，定义为 (0, 0)，即图像的左上角。你将在**第 5 章**中学习像素和坐标。

你可以通过创建一个名为 `create_image.py` 的新文件开始，然后添加以下内容：

```python
# create_image.py

from PIL import Image
from PIL import ImageColor


def create_image(path, size):
    image = Image.new("RGBA", size)

    red = ImageColor.getcolor("red", "RGBA")
    green = ImageColor.getcolor("green", "RGBA")
    color = red

    count = 0
    for y in range(size[1]):
        for x in range(size[0]):
            if count == 5:
                # swap colors
                color = red if red != color else green
                count = 0
            image.putpixel((x, y), color)
            count += 1

    image.save(path)


if __name__ == "__main__":
    create_image("lines.png", (150, 150))
```

前几行是你的导入语句。由于你需要更改像素的颜色，你需要 `ImageColor` 来获取你想要的 RGB 颜色值。接下来，你创建一个循环来遍历代码中的所有像素。像素最初是透明的，所以你将使用 `putpixel()` 方法将它们更改为红色或绿色。

`putpixel()` 方法接受特定的像素位置和你希望它成为的颜色作为参数。在这段代码中，你一次更改 5 个像素的颜色，然后交换颜色。这将在你的图像上创建多条垂直的颜色线。

运行此代码后，你将得到一张如下所示的图像：

![](img/images----chp2----color_lines.png)

图 2-2：彩色线条

你可以修改这段代码，使其在图像中查找特定颜色并将其替换为其他颜色。然而，由于现在许多照片都是以非常高的分辨率拍摄的，这段代码会非常慢。Pillow 并非为快速的逐像素编辑而设计。如果你想尝试在高分辨率图像上执行此操作，你应该改用 **NumPy**。

现在，让我们继续了解如何将彩色图像转换为黑白图像！

### 转换为黑白

在过去，所有照片都是黑白拍摄的。现在你可以用手机拍摄全彩的高分辨率照片。然而，制作黑白照片可能很有趣。它可以让一张有些无聊的照片变得更有趣。

Pillow 在其 `Image` 模块中包含一个 `convert()` 方法，你可以用它将照片转换为灰度图以及黑白图。你将使用以下帝王蝶照片：

![](img/images----chp2----monarch.png)

图 2-3：彩色帝王蝶

现在你有了一张图像，准备好编写一些代码了！创建一个文件并将其命名为 `create_grayscale.py`。然后输入以下代码：

```python
# create_grayscale.py

from PIL import Image


def grayscale(input_image_path, output_image_path):
    color_image = Image.open(input_image_path)
    gray_scale = color_image.convert("L")
    gray_scale.save(output_image_path)


if __name__ == "__main__":
    grayscale("monarch_caterpillar.jpg", "gray_caterpillar.jpg")
```

这里有一个 `grayscale()` 函数，它接受一个输入文件路径和一个输出文件路径。它打开文件，然后使用 `convert()` 方法将图像转换为灰度图。convert 方法的签名如下所示：

```python
def convert(self, mode=None, matrix=None, dither=None,  palette=WEB, colors=256):
```

`mode` 参数可以是以下之一：

*   `L` - 使用 ITU-R 601-2 亮度变换将颜色转换为灰度

*   `1` - 使用 Floyd-Steinberg 抖动来近似原始图像的亮度级别

*   `P` - 调色板模式

*   `RGB` - 转换为 RGB

*   `CYMK` - 转换为 CYMK

在此示例中，你使用 `L` 模式转换图像，这意味着你正在将图像转换为灰度图。

你可以选择对 `L` 模式应用抖动。术语**抖动**用于描述向图像中故意添加噪声。抖动最常见的应用之一是在将彩色图像转换为黑白图像时。抖动会改变图像中黑点的密度。你很快就会看到抖动如何影响图像。

现在，继续运行代码。输出图像将如下所示：

![](img/images----chp2----monarch_gray.png)

图 2-4：灰度帝王蝶

看起来相当不错！你的图像清晰锐利，你可以很好地看到毛虫身上的黑色部分。

让我们尝试进行另一种转换！创建一个新的 Python 文件并将其命名为 `create_bw.py`。然后输入以下代码：

```python
# create_bw.py

from PIL import Image


def black_and_white(input_image_path, output_image_path):
    color_image = Image.open(input_image_path)
    gray_scale = color_image.convert("1")
    gray_scale.save(output_image_path)


if __name__ == "__main__":
    black_and_white("monarch_caterpillar.jpg", "bw_caterpillar.jpg")
```

这段代码与前一个示例几乎相同。然而，在此示例中，你使用的是模式 `1`（一），而不是 `L`。此代码的输出显示照片中有更多的白色噪点：

![](img/images----chp2----monarch_bw_no_dithering.png)

图 2-5：黑白（无抖动）帝王蝶

这不如上一次的输出那么好，对吧？让我们看看是否可以通过对照片应用一些抖动来使其变得更好！创建一个名为 `create_bw_dithering.py` 的文件并输入以下代码：

```python
# create_bw_dithering.py

from PIL import Image


def black_and_white(input_image_path, output_image_path):
    color_image = Image.open(input_image_path)
    gray_scale = color_image.convert("1", dither=0)
    gray_scale.save(output_image_path)


if __name__ == "__main__":
    black_and_white("monarch_caterpillar.jpg", "dither_caterpillar.jpg")
```

在此示例中，你应用了 `dither` 值为 0。运行此代码后，你将得到以下输出：

![](img/images----chp2----monarch_dithering.png)

图 2-6：带抖动的黑白帝王蝶

现在你的图像看起来曝光过度了。它让人想起 20 世纪初的老照片。



在下一节中，你将学习如何使用调色板来修改照片中的颜色！

### 创建四色照片

你可以在转换过程中通过修改调色板来改变照片的颜色深度。如果你回顾一下 `convert()` 方法的签名，你会看到默认的颜色深度是 256。

你可以使用 `P` 模式来改变颜色深度并应用调色板。为了了解其工作原理，创建一个名为 `create_4_color.py` 的新 Python 文件，并添加以下代码：

```python
# create_4_color.py

from PIL import Image


def four_color(input_image_path, output_image_path):
    color_image = Image.open(input_image_path)
    gray_scale = color_image.convert("P", palette=Image.ADAPTIVE, colors=4)
    gray_scale.save(output_image_path)


if __name__ == "__main__":
    four_color("monarch_caterpillar.jpg", "four_color_caterpillar.png")
```

此示例将转换模式设置为 `P`，调色板设置为 `Image.ADAPTIVE`，颜色深度设置为 `4`。运行你的代码，你将看到以下图像作为输出：

![](img/images----chp2----four_color_monarch.png)

图 2-7：颜色深度为 4 的帝王蝶

你的照片现在带有一种绿色的色调。坦白说，它看起来有点奇怪。但你的代码展示了当你改变调色板时会发生什么。

让我们尝试用调色板做一些更传统的事情，使用棕褐色调来转换你的图像。

### 创建棕褐色照片

许多人喜欢为他们的照片应用棕褐色滤镜或调色板。你也可以用 Pillow 来做到这一点！你将使用 `Image` 模块的 `putpalette()` 方法。此方法将调色板附加到图像对象。根据 Pillow 的文档，*图像必须是 "P"、"PA"、"L" 或 "LA" 图像，并且调色板序列必须包含 768 个整数值，其中每组三个值代表对应像素索引的红色、绿色和蓝色值。除了整数序列，你也可以使用 8 位字符串。*

为了了解其工作原理，你需要一个新的 Python 脚本。这次你将其命名为 `create_sepia.py`。然后将以下代码添加到你的脚本中：

```python
# create_sepia.py

from PIL import Image


def make_sepia_palette(color):
    palette = []
    r, g, b = color
    for i in range(255):
        new_red = r * i // 255
        new_green = g * i // 255
        new_blue = b * i // 255
        palette.extend((new_red, new_green, new_blue))

    return palette


def create_sepia(input_image_path, output_image_path):
    whitish = (255, 240, 192)
    sepia = make_sepia_palette(whitish)

    color_image = Image.open(input_image_path)

    # convert our image to gray scale
    gray = color_image.convert("L")

    # add the sepia toning
    gray.putpalette(sepia)

    # convert to RGB for easier saving
    sepia_image = gray.convert("RGB")

    sepia_image.save(output_image_path)


if __name__ == "__main__":
    create_sepia("monarch_caterpillar.jpg", "sepia_caterpillar.jpg")
```

`create_sepia()` 中的第一步是创建一个灰白色。你需要这个灰白色来创建新的棕褐色。你将这个灰白色传递给 `make_sepia_palette()`，它将从颜色中提取红色、绿色和蓝色分量，然后对 0-255 的整个颜色范围进行一些着色处理。

这将创建一个整数列表，你可以用它作为调色板来为你的照片着色。你不能在这里使用 `append()`，否则你会得到一个元组列表，这将导致异常。接下来，你打开输入图像并将其转换为灰度。一旦你有了图像的灰度版本，你就可以使用 Pillow 的 `putpalette()` 方法将你的棕褐色调色板应用到图像上。

最后一步是将灰度图像转换回 RGB，以便你可以保存图像。当你运行代码时，你将得到这个漂亮的棕褐色帝王蝶版本：

![](img/images----chp2----sepia_monarch.png)

图 2-8：棕褐色帝王蝶

此时，你知道如何以几种不同的方式使用调色板。但是，如果能够实时查看你的更改效果，而不是总是需要打开新图像，那不是很好吗？你将在下一节中了解如何做到这一点！

### 创建图像转换器图形用户界面

拥有图形用户界面的好处之一是，你可以加载一张图像，并快速连续地应用你在本章中创建的每种图像转换。你将能够几乎实时地看到它们产生的效果。不仅如此，你还可以在不编辑原始代码的情况下更换图像！

完成代码并运行后，你将得到一个类似这样的图形用户界面：

![](img/images----chp2----image_converter.png)

图 2-9：图像转换器

你可以通过创建一个名为 `image_converter.py` 的新文件并添加以下代码来开始：

```python
# image_converter.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from create_bw import black_and_white
from create_grayscale import grayscale
from create_sepia import create_sepia as sepia
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Black and White": black_and_white,
    "Grayscale": grayscale,
    "Sepia": sepia,
    }


def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILENAME-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image")
        ],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True
                ),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Image Converter", layout, size=(450, 500))

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-"]:
            selected_effect = values["-EFFECTS-"]
            image_file = values["-FILENAME-"]
            if image_file:
                effectsselected_effect
                image = Image.open(tmp_file)
                image.thumbnail((400, 400))
                bio = io.BytesIO()
                image.save(bio, format="PNG")
                window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))
        if event == "Save" and values["-FILENAME-"]:
            save_filename = sg.popup_get_file(
                "File", file_types=file_types, save_as=True, no_window=True
            )
            if save_filename == values["-FILENAME-"]:
                sg.popup_error(
                    "You are not allowed to overwrite the original image!")
            else:
                if save_filename:
                    shutil.copy(tmp_file, save_filename)
                    sg.popup(f"Saved: {save_filename}")

    window.close()


if __name__ == "__main__":
    main()
```

由于这段代码相当长，你将逐段查看。你可以从查看导入开始：

```python
# image_converter.py

import PySimpleGUI as sg
import shutil
import tempfile

from create_bw import black_and_white
from create_grayscale import grayscale
from create_sepia import create_sepia as sepia
from PIL import Image, ImageTk
```



在这段代码中，你将使用 `shutil`，它对于复制和移动文件及文件夹非常有用。你还会使用 `tempfile` 来创建一个临时图像文件。

接下来的三行导入了你在本章前面创建的三个函数：

*   `black_and_white()` - 用于创建黑白图像（会产生很多伪影）
*   `grayscale()` - 用于创建灰度图像
*   `sepia()` - 用于创建棕褐色调图像（注意它是如何重命名实际函数的）

知道如何编写可重用的代码非常棒。这意味着你仍然可以将这些 Python 模块作为独立脚本使用，但它们也可以被你的图形用户界面导入。

最后一行从 Pillow 本身导入了你需要的两个项目。

现在你准备好查看接下来的几行代码了：

```
 1 file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
 2 
 3 tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name
 4 
 5 effects = {
 6     "Normal": shutil.copy,
 7     "Black and White": black_and_white,
 8     "Grayscale": grayscale,
 9     "Sepia": sepia,
10     }
```

这里你设置了一些变量，供你的图形用户界面稍后使用。第一个是你的应用程序可以打开的文件类型列表。然后你创建了一个临时图像文件，当你应用效果时，会将图像临时保存在这里。最后，你创建了一个字典，其中包含你将使用的所有效果，并将这些效果映射到相应的函数。

现在你准备好查看如何布局你的图形用户界面了：

```
 1 def main():
 2     effect_names = list(effects.keys())
 3     layout = [
 4         [sg.Image(key="-IMAGE-", size=(400,400))],
 5         [
 6             sg.Text("Image File"),
 7             sg.Input(size=(25, 1), key="-FILENAME-"),
 8             sg.FileBrowse(file_types=file_types),
 9             sg.Button("Load Image")
10         ],
11         [
12             sg.Text("Effect"),
13             sg.Combo(
14                 effect_names, default_value="Normal", key="-EFFECTS-",
15                 enable_events=True, readonly=True
16                 ),
17         ],
18         [sg.Button("Save")],
19     ]
20 
21     window = sg.Window("Image Converter", layout, size=(450, 500))
```

这段代码完全是关于向你的应用程序添加元素。你还创建了一个 `effect_names` 列表。PySimpleGUI 使用一个 Python 列表的列表来布局你的元素。这将创建你的整个用户界面。嵌套的元素列表会创建一组水平排列的元素。

这个用户界面与你在上一章创建的用户界面的主要区别在于，你现在有一种方法来应用效果并保存你的更改。你将效果列表加载到 `Combo` 小部件中，并将默认选择设置为“Normal”。

以下是最后几行代码：

```
 1     while True:
 2         event, values = window.read()
 3         if event == "Exit" or event == sg.WIN_CLOSED:
 4             break
 5         if event in ["Load Image", "-EFFECTS-"]:
 6             selected_effect = values["-EFFECTS-"]
 7             image_file = values["-FILENAME-"]
 8             if image_file:
 9                 effectsselected_effect
10                 image = Image.open(tmp_file)
11                 image.thumbnail((400, 400))
12                 bio = io.BytesIO()
13                 image.save(bio, format="PNG")
14                 window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))
15         if event == "Save" and values["-FILENAME-"]:
16             save_filename = sg.popup_get_file(
17                 "File", file_types=file_types, save_as=True, no_window=True
18             )
19             if save_filename == values["-FILENAME-"]:
20                 sg.popup_error(
21                     "You are not allowed to overwrite the original image!")
22             else:
23                 if save_filename:
24                     shutil.copy(tmp_file, save_filename)
25                     sg.popup(f"Saved: {save_filename}")
26 
27     window.close()
```

这是你的事件循环。如果用户关闭窗口，那么事件循环将结束，应用程序退出。如果用户选择加载一个文件或从组合框中选择一个事件，那么你将应用一个效果。在通过该节中提到的 Pillow 命令应用效果后，你调用 `window["-IMAGE-"].update()` 来更新图像，以便用户可以看到效果。

如果用户按下“Save”按钮，最后一个条件语句将执行。它会询问用户将文件保存到哪里。然后它将使用 `shutil` 将你创建的临时文件复制到新位置。最后，它会通知用户图像已保存。

现在你完成了，你有了一个不错的小应用程序，可以用来应用你在本章中创建的效果！

### 总结

颜色在你的照片中很重要。它们可以使你的图像看起来郁郁葱葱、充满活力。你可以使用 Pillow 来访问照片中的颜色并对其进行操作。

在本章中，你学习了以下主题：

*   理解颜色
*   使用 Pillow 获取 RGBA 值
*   从图像中获取颜色
*   更改像素颜色
*   转换为黑白
*   创建四色照片
*   创建棕褐色调照片
*   创建图像转换器图形用户界面

现在你对在 Pillow 中处理颜色有了基本的了解。尝试用你的图像实践一些这些示例，看看你能创造出什么！

## 第三章 - 获取图像元数据

JPG 文件类型的数字照片包含一种称为**可交换图像文件格式**或简称 **Exif** 的元数据。你可以使用 `PIL.ExifTags` 模块来访问这些标签。

你可以通过查看其[文档](https://pillow.readthedocs.io/en/stable/reference/ExifTags.html)来了解更多关于此模块的信息。

Pillow 还通过其 `PIL.TiffTags` 模块提供了对标准标签图像文件格式（TIFF）元数据标签编号、名称和类型信息的访问。该模块的[文档](https://pillow.readthedocs.io/en/stable/reference/TiffTags.html)是了解更多信息的最佳途径。

不幸的是，这两个页面都不是非常详细。理解它们如何工作的最好方法是开始使用它们。在本章中，你将在以下部分学习如何做到这一点：

*   获取 Exif 标签数据
*   获取 GPS Exif 数据
*   获取 TIFF 标签数据
*   创建一个 Exif 图形用户界面

让我们从学习如何使用 Pillow 加载 Exif 数据开始吧！

### 获取 Exif 标签数据

**可交换图像文件格式**包含关于你照片的大量数据。它包括你拍摄图像时相机的设置，例如 ISO、光圈、焦距、亮度值等等。一些相机还在其 Exif 标签中包含地理坐标。

你将使用作者拍摄的一张当地桥梁的照片，因为它包含良好的 Exif 数据：

![](img/images----chp3----bridge.png)

图 3-1：爱荷华州的桥梁

Pillow 可用于从上面的桥梁照片中检索 Exif 元数据。要了解这是如何工作的，请创建一个名为 `exif_getter.py` 的文件，并将以下代码添加到其中：

```
 1 # exif_getter.py
 2 
 3 from PIL import Image
 4 from PIL.ExifTags import TAGS
 5 
 6 
 7 def get_exif(image_file_path):
 8     exif_table = {}
 9     image = Image.open(image_file_path)
10     info = image.getexif()
11     for tag, value in info.items():
12         decoded = TAGS.get(tag, tag)
13         exif_table[decoded] = value
14     return exif_table
15 
16 
17 if __name__ == "__main__":
18     exif = get_exif("bridge.JPG")
19     print(exif)
```



在这个示例中，你创建了 `get_exif()` 函数，它接收你想要提取 Exif 标签的图片路径。然后你创建了一个 `exif_table`，这是一个 Python 字典。接下来，你使用 Pillow 打开图片，并用 `getexif()` 提取 Exif 信息。之后，你遍历提取到的项目，并使用 Pillow 的 `TAGS`，这是一个硬编码的 Python 字典，将十六进制值映射为人类可读的名称。

一旦你解码了 Exif 数据并填充了 `exif_table` 字典，你就返回这些数据。当你使用桥梁图片运行这段代码时，你会得到大量输出。

以下是返回数据的一个示例：

```
 1 {'ExifVersion': b'0230', 
 2 'ComponentsConfiguration': b'\x01\x02\x03\x00', 
 3 'CompressedBitsPerPixel': 3.0, 
 4 'DateTimeOriginal': '2020:06:12 10:01:59', 
 5 'DateTimeDigitized': '2020:06:12 10:01:59', 
 6 'BrightnessValue': 10.56015625, 
 7 'ExposureBiasValue': 0.3, 
 8 'MaxApertureValue': 4.3359375, 
 9 'MeteringMode': 5, 
10 'LightSource': 0, 
11 'Flash': 16, 
12 'FocalLength': 38.0,
13 'SceneCaptureType': 0,
14 'ExifImageHeight': 1080, 
15 'Make': 'SONY',
16 'Model': 'ILCE-6300', 
17 'Orientation': 1}
```

返回的部分数据并非人类可读。上面提到的 `ComponentsConfiguration` 是最简短的例子之一。但还有其他几个。`ComponentsConfiguration` 属性表示图像中的颜色平面，从第 1 个平面开始，一直到第 4 个平面。并非所有图像的数据量都相同。这取决于你的相机以及它能记录多少数据。

如果你自己编辑过图像，可能无意中删除了 Exif 数据。虽然裁剪或增强照片很好，但如果你想保留 Exif 数据，就需要记住这一点。你可以利用它来帮助你将来拍摄照片，因为它包含了拍摄时所有的相机设置。

现在让我们来了解如何从你的图像中获取全球定位系统（GPS）Exif 信息！

### 获取 GPS Exif 数据

拍照手机能够在你拍照时为照片添加位置数据标签。大多数手机默认关闭此功能，但你可以根据需要开启。一些较新的相机内置了自己的全球定位系统（GPS），提供了这种能力。数码单反（DSLR）相机通常有某种附件可以连接到相机上，使其也能记录 GPS。或者你可以在电脑上自己添加 GPS 标签！

无论 GPS 信息最终如何进入你的照片，你都可以使用 Pillow 来获取它。在这个示例中，你将使用这张在爱荷华州格兰杰市杰斯特公园拍摄的图片：

![](img/images----chp3----jester.png)

图 3-2：杰斯特公园

既然你有了要使用的照片，就需要编写一些代码！打开你的编辑器，创建一个名为 `gps_exif_getter.py` 的新文件。然后添加以下内容：

```
 1 # gps_exif_getter.py
 2 
 3 from PIL import Image
 4 from PIL.ExifTags import TAGS, GPSTAGS
 5 
 6 
 7 def get_exif(image_file_path):
 8     exif_table = {}
 9     image = Image.open(image_file_path)
10     info = image.getexif()
11     for tag, value in info.items():
12         decoded = TAGS.get(tag, tag)
13         exif_table[decoded] = value
14 
15     gps_info = {}
16     for key in exif_table['GPSInfo']:
17         decode = GPSTAGS.get(key,key)
18         gps_info[decode] = exif_table['GPSInfo'][key]
19 
20     if gps_info:
21         return gps_info
22     else:
23         return "No GPS data found!"
24 
25 
26 if __name__ == "__main__":
27     exif = get_exif("jester.jpg")
28     print(exif)
```

这里第一个新增项是，除了 `TAGS`，你还需要导入 `GPSTAGS`。接下来你需要做的是在解码常规 Exif 标签后添加第二个循环（第 16-18 行）。在第二个循环之前，你创建了一个新的 `gps_info` 字典。然后你遍历 `exif_table['GPSInfo']` 字典中的键，并以与解码常规 Exif 标签相同的方式解码 GPS 标签。

当你运行这段代码时，你应该会得到以下输出：

```
1 {'GPSLatitudeRef': 'N',
2  'GPSLatitude': (41.0, 47.0, 2.17),
3  'GPSLongitudeRef': 'W',
4  'GPSLongitude': (93.0, 46.0, 42.09)}
```

你可以使用这些信息在地图上查找图像的位置。如果你愿意，甚至可以编写一些用于谷歌地图的代码，以编程方式加载你拍摄照片地点的地图。

现在让我们继续学习如何使用 Pillow 获取 TIFF 标签！

### 获取 TIFF 标签数据

TIFF 格式也有其元数据。Pillow 在其 `TiffTags` 模块中为 TIFF 图像提供了类似的字典。如果你需要一张 TIFF 图像，可以使用这张，它是作者另一本关于 **ReportLab** 的书的封面：

![](img/images----chp3----reportlab.png)

图 3-3：“ReportLab: PDF Processing with Python” 封面艺术

你可以通过创建一个名为 `tiff_metadata.py` 的新文件并添加以下代码，来创建自己的 TIFF 元数据提取工具：

```
 1 # tiff_metadata.py
 2 
 3 from PIL import Image
 4 from PIL.TiffTags import TAGS
 5 
 6 
 7 def get_metadata(image_file_path):
 8     image = Image.open(image_file_path)
 9     metadata = {}
10     for tag in image.tag.items():
11         metadata[TAGS.get(tag[0])] = tag[1]
12     return metadata
13 
14 
15 if __name__ == "__main__":
16     metadata = get_metadata("reportlab_cover.tiff")
17     print(metadata)
```

这里你从 `PIL.TiffTags` 子模块导入了 `TAGS` 字典。然后在 `get_metadata()` 中，你通过遍历 `tag.items()` 的内容来访问图像中的标签元素。为了使信息更易读，你使用了导入的 `TAGS` 字典。

以下是运行此代码时将获得的输出示例：

```
 1 {'ImageWidth': (400,),
 2  'ImageLength': (562,),
 3  'BitsPerSample': (8, 8, 8),
 4  'Compression': (1,),
 5  'PhotometricInterpretation': (2,),
 6  'FillOrder': (1,),
 7  'StripOffsets': (82, 130882, 261682, 392482, 523282, 654082),
 8  'Orientation': (1,),
 9  'SampleFormat': (1, 1, 1),
10  'SamplesPerPixel': (3,),
11  'RowsPerStrip': (109,),
12  'StripByteCounts': (130800, 130800, 130800, 130800, 130800, 20400),
13  'XResolution': ((300, 1),),
14  'YResolution': ((300, 1),),
15  'PlanarConfiguration': (1,),
16  'ResolutionUnit': (2,),
17  'ExifIFD': (8,),
18  'Software': ('Pixelmator 3.9',),
19  'DateTime': ('2020:10:27 12:10:37',),
20 }
```

你可以看到上面的值条目都是元组。这是因为标签数据返回的方式。如果你想挑战一下，可以尝试在你的元数据提取工具版本中稍微清理一下这些数据。

让我们继续学习如何添加桌面用户界面来查看你的 Exif 信息！

### 创建 Exif 图形用户界面

通过命令行或脚本查看 Exif 数据很好，但对用户来说可能难以阅读。你可以通过添加图形用户界面来使其更简单。

你的查看器工具最终看起来会像这样：

![](img/images----chp3----exif_viewer.png)

图 3-4：Exif 查看器

这个查看器的代码大约有 80 行左右。你可以创建一个名为 `exif_viewer.py` 的文件。然后添加以下代码：



# exif_viewer.py

```python
import PySimpleGUI as sg

from pathlib import Path
from PIL import Image
from PIL.ExifTags import TAGS

file_types = [
        ("(JPEG (*.jpg)", "*.jpg"),
        ("All files (*.*)", "*.*"),
        ]

fields = {
        "File name": "File name",
        "File size": "File size",
        "Model": "Camera Model",
        "ExifImageWidth": "Width",
        "ExifImageHeight": "Height",
        "DateTime": "Creation Date",
        "static_line": "*",
        "MaxApertureValue": "Aperture",
        "ExposureTime": "Exposure",
        "FNumber": "F-Stop",
        "Flash": "Flash",
        "FocalLength": "Focal Length",
        "ISOSpeedRatings": "ISO",
        "ShutterSpeedValue": "Shutter Speed",
        }
```

这是一段相当大的代码块！试图一次性解释所有内容会让人困惑，因此为了简化，我们将逐段讲解代码。

以下是代码的前几行：

```python
# exif_viewer.py

import PySimpleGUI as sg

from pathlib import Path
from PIL import Image
from PIL.ExifTags import TAGS

file_types = [
        ("(JPEG (*.jpg)", "*.jpg"),
        ("All files (*.*)", "*.*"),
        ]

fields = {
        "File name": "File name",
        "File size": "File size",
        "Model": "Camera Model",
        "ExifImageWidth": "Width",
        "ExifImageHeight": "Height",
        "DateTime": "Creation Date",
        "static_line": "*",
        "MaxApertureValue": "Aperture",
        "ExposureTime": "Exposure",
        "FNumber": "F-Stop",
        "Flash": "Flash",
        "FocalLength": "Focal Length",
        "ISOSpeedRatings": "ISO",
        "ShutterSpeedValue": "Shutter Speed",
        }
```

这段代码的前半部分是你使应用程序运行所需的导入。接下来，你创建了一个 `file_types` 变量。这将在你稍后创建的文件对话框中使用，以允许用户选择要加载的图像。

然后你创建了一个 Python 字典，其中包含所有你想要显示的 Exif 字段。这个字典将 Exif 名称映射到一个更易读的名称。

现在你准备好学习 `get_exif_data()` 函数了：

```python
def get_exif_data(path):
    """
    Extracts the Exif information from the provided photo
    """
    exif_data = {}
    try:
        image = Image.open(path)
        info = image._getexif()
    except OSError:
        info = {}

    if info is None:
        info = {}

    for tag, value in info.items():
        decoded = TAGS.get(tag, tag)
        exif_data[decoded] = value

    return exif_data
```

这个函数接收图像路径并尝试从中提取 Exif 数据。如果失败，它会将 `info` 设置为空字典。如果 `image._getexif()` 返回 `None`，那么你也会将 `info` 设置为空字典。如果 `info` 有内容，那么你会遍历它，解码 Exif 数据，并在返回之前填充你的 `exif_data` 字典。

接下来你可以继续学习 `main()` 函数：

```python
def main():
    layout = [[
            sg.FileBrowse(
                "Load image data", file_types=file_types, key="-LOAD-",
                enable_events=True,
                )
            ]]
    for field in fields:
        layout += [[
                sg.Text(fields[field], size=(10, 1)),
                sg.Text("", size=(25, 1), key=field),
                ]]
    window = sg.Window("Image information", layout)
```

在这里，你创建了创建用户界面所需的所有元素。你遍历了程序开头定义的 `fields` 字典，并添加了几个文本控件，这些控件将显示你从图像中提取的 Exif 数据。

`PySimpleGUI` 使这变得轻而易举，因为你可以将新元素连接到你的 `elements` 列表。

一旦全部完成，你就将 `elements` 添加到你的 `Window` 中。

接下来是最后一部分：

```python
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "-LOAD-":
            image_path = Path(values["-LOAD-"])
            exif_data = get_exif_data(image_path.absolute())
            for field in fields:
                if field == "File name":
                    window[field].update(image_path.name)
                elif field == "File size":
                    window[field].update(image_path.stat().st_size)
                else:
                    window[field].update(exif_data.get(field, "No data"))


if __name__ == "__main__":
    main()
```

这里是你事件循环。当用户按下“Load image data”按钮时，事件被设置为“load”。在这里，你将选定的图像路径加载到 Python 的 `pathlib` 中。这允许你使用 `Path` 对象的函数和属性来提取文件名、绝对路径和文件大小。

你使用字典的 `get()` 方法来获取字段。如果字段不在字典中，那么你将为该字段显示“No data”。

如果你想尝试一个小挑战，可以尝试向这个 GUI 添加一个 `sg.Image()` 元素，这样你就可以在查看元数据的同时查看照片！

### 总结

图像元数据很重要。你可以用它来学习如何拍摄更好的照片。如果你的相机支持地理标记，你可以使用这些数据来程序化地确定照片的拍摄地点。

在本章中，你学习了以下内容：

*   获取 Exif 标签数据

*   获取 TIFF 标签数据

*   创建一个 Exif GUI

你可以使用本章的信息来构建有趣的应用程序。例如，你可以在你的 GUI 中添加一个地图，显示照片的拍摄地点。它还可以提供拍摄照片所用相机的链接。你可以使用元数据，通过 Exif 数据将你的照片库分类到不同的类别中。

发挥你的想象力，尝试一下吧！

## 第 4 章 - 滤镜



滤镜是可应用于照片的效果。Instagram 让许多滤镜变得非常流行。滤镜是一种**图像变换**，或简称**图像转换**。图像转换是一种以图像作为输入并输出修改后图像的函数。滤镜可用于改变图像的颜色、锐化或模糊图像等等。你可以将它们视为对图像的增强。

你在第 2 章中看到过一些手动滤镜的示例，当时你将彩色图像转换为灰度或棕褐色图像。然而，Pillow 包含几个内置滤镜，你可以通过 `ImageFilter` 子模块使用它们。

在撰写本文时，`ImageFilter` 支持以下预定义的图像增强/滤镜：

*   `BLUR`

*   `CONTOUR`

*   `DETAIL`

*   `EDGE_ENHANCE`

*   `EDGE_ENHANCE_MORE`

*   `EMBOSS`

*   `FIND_EDGES`

*   `SHARPEN`

*   `SMOOTH`

*   `SMOOTH_MORE`

本章将教你如何使用这些增强效果。你还将了解 `RankFilters` 和 `MultibandFilters`。将会有截图演示应用滤镜后图像的变化，以便你能直观地看到差异。

当谈到在 Pillow 中使用滤镜时，你会发现所有预定义滤镜的代码结构都是相同的。主要需要注意的是代码如何改变你提供的照片。

说了这么多，让我们开始学习如何模糊你的照片吧！

### `BLUR` 滤镜

大多数摄影师更喜欢他们的照片非常清晰锐利。然而，有时你可能想添加一些模糊来减少照片中的噪点。对于需要这样做的你，`BLUR` 滤镜就是为你准备的！

你需要创建一个名为 `blur_image.py` 的新文件，然后添加以下代码来查看如何模糊你的照片：

```python
# blur_image.py

from PIL import Image
from PIL import ImageFilter


def blur(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.BLUR)
    filtered_image.save(output_image)

if __name__ == "__main__":
    blur("butterfly.jpg", "butterfly_blurred.jpg")
```

在这段代码中，你导入了 Pillow 模块 `ImageFilter`，它包含了本章（以及更多）你将使用的所有滤镜。要使用此滤镜，你需要打开一个图像，然后调用 `image` 对象的 `filter()` 方法。此方法接受一个 `ImageFilter` 类。对于此示例，你使用 `ImageFilter.BLUR`。

你将使用此图像来测试你的代码：

![](img/images----chp4----butterfly.png)

图 4-1：一张蝴蝶图像

现在运行你的代码，你将得到以下输出：

![](img/images----chp4----blurry_butterfly.png)

图 4-2：应用 `BLUR` 滤镜的蝴蝶

你可能需要使用机器上的图像查看器打开这些文件，以便真正很好地比较这些图像。

现在让我们继续学习 `CONTOUR` 滤镜！

### `CONTOUR` 滤镜

Pillow 的 `CONTOUR` 滤镜允许你找到图像中的轮廓。这种效果实现了一种边缘检测。要查看它的工作原理，创建一个名为 `contour_image.py` 的文件。你可以从上一节复制代码，并将滤镜行更改为使用新的滤镜：

```python
# contour_image.py

from PIL import Image
from PIL import ImageFilter


def contour(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.CONTOUR)
    filtered_image.save(output_image)

if __name__ == "__main__":
    contour("flowers_dallas.jpg", "flowers_contour.jpg")
```

对于这段代码，你将使用这张来自德克萨斯州达拉斯植物园的花朵照片：

![](img/images----chp4----flowers.png)

图 4-3：来自德克萨斯州达拉斯的花朵

当你运行这段代码时，你将得到以下图像作为输出：

![](img/images----chp4----flowers_contour.png)

图 4-4：应用 `CONTOUR` 滤镜的花朵

在这里你可以看到 `CONTOUR` 类抓住了图像的“轮廓”。它有点像制作了图像的铅笔画。现在你准备好学习如何为照片添加细节了！

### `DETAIL` 滤镜

Pillow 的 `DETAIL` 滤镜用于使照片中的细节更加明显。它有点像锐化照片。这是一种相当微妙的增强，你可能会也可能不会注意到太多，这取决于你使用它的图像。

继续创建一个名为 `detail_image.py` 的新文件，并添加以下代码：

```python
# detail_image.py

from PIL import Image
from PIL import ImageFilter


def detail(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.DETAIL)
    filtered_image.save(output_image)

if __name__ == "__main__":
    detail("butterfly.jpg", "detailed_butterfly.jpg")
```

你将使用之前的蝴蝶图像配合 `DETAIL` 滤镜。这是应用滤镜之前的蝴蝶：

![](img/images----chp4----butterfly.png)

图 4-5：一张蝴蝶图像

运行代码后，新图像将如下所示：

![](img/images----chp4----detailed_butterfly.png)

图 4-6：应用 `DETAIL` 滤镜的蝴蝶

`DETAIL` 滤镜有点难以辨别。你可能需要打开前后的照片并排比较，才能真正看到差异。

现在让我们学习边缘增强！

### `EDGE_ENHANCE` 滤镜

Pillow 的 `ImageFilter` 模块中包含两个边缘增强滤镜：

*   `EDGE_ENHANCE`

*   `EDGE_ENHANCE_MORE`

应用这些滤镜会使照片中的边缘更加突出。同样，你需要创建一个新文件。这次，你将其命名为 `edge_enhance_image.py`，并按如下方式更新代码：

```python
# edge_enhance_image.py

from PIL import Image
from PIL import ImageFilter


def edge_enhance(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.EDGE_ENHANCE)
    filtered_image.save(output_image)

if __name__ == "__main__":
    edge_enhance("cactus.jpg", "cactus_edge.jpg")
```

对于这个示例，你将使用这张仙人掌的照片：

![](img/images----chp4----cactus.png)

图 4-7：仙人掌

当你运行这段代码时，你可以看到在对图像应用 `EDGE_ENHANCE` 滤镜后，仙人掌的刺变得更加突出：

![](img/images----chp4----cactus_edge.png)

图 4-8：应用 `EDGE_ENHANCE` 滤镜的仙人掌

现在回到代码，将 `EDGE_ENHANCE` 替换为 `EDGE_ENHANCE_MORE`。然后重新运行代码。当你这样做时，你将得到这张图像：

![](img/images----chp4----cactus_edge_more.png)

图 4-9：应用 `EDGE_ENHANCE_MORE` 滤镜的仙人掌

使用 `EDGE_ENHANCE_MORE` 时要小心。它可能会使图像看起来有颗粒感，就像这个示例中一样。你必须仔细尝试每种滤镜，看看哪种最适合你。

现在你准备好看看 `EMBOSS` 滤镜是如何工作的了！

### `EMBOSS` 滤镜

浮雕是一个花哨的术语，指在设计上进行冲压、雕刻或塑造。`EMBOSS` 滤镜接收一张图像，并使图像看起来像是经过浮雕处理。结果看起来有点像你的照片浸入了金属中。

像往常一样，看看结果更容易理解。所以继续创建一个名为 `emboss_image.py` 的文件，并添加这段代码：

```python
# emboss_image.py

from PIL import Image
from PIL import ImageFilter


def emboss(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.EMBOSS)
    filtered_image.save(output_image)


if __name__ == "__main__":
    emboss("hummingbird.jpg", "hummingbird_emboss.jpg")
```

对于这个示例，你将使用这张有趣的蜂鸟照片：

![](img/images----chp4----hummingbird.png)

图 4-10：蜂鸟



当你运行上面的代码时，它会对蜂鸟图像进行“浮雕”处理，使图像看起来像这样：

![](img/images----chp4----hummingbird_emboss.png)

图 4-11：应用浮雕滤镜的蜂鸟

这看起来挺酷的！你可能不会一直使用这个效果，但它确实很有趣。浮雕效果会移除照片中的大部分细节和颜色。

现在你准备好学习如何检测图像的边缘了！

### `FIND_EDGES` 滤镜

Pillow 在 `ImageFilter` 模块中内置了一个基本的**边缘检测**滤镜，你可以通过 `FIND_EDGES` 来使用它。但边缘检测到底是什么呢？边缘检测是多种不同的数学方法的总称，用于识别图像中亮度急剧变化的点。这些点被表示为一组称为*边缘*的曲线段。

不过，本书并不深入探讨边缘检测背后的数学原理。此外，Pillow 本身也并非处理这类任务的最佳工具。如果你想进行不同类型的边缘检测，应该使用专门用于机器学习的库。你可以查看 **OpenCV** 或 **scikit-image** 以获取更精确或更复杂的方法。

然而，既然 Pillow 包含了 `FIND_EDGES` 滤镜，你仍然可以看看它的效果。创建一个名为 `find_edges_image.py` 的新文件，并添加以下代码：

```
# find_edges_image.py

from PIL import Image
from PIL import ImageFilter


def find_edges(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.FIND_EDGES)
    filtered_image.save(output_image)


if __name__ == "__main__":
    find_edges("buffalo.jpg", "buffalo_edges.jpg")
```

这段代码像之前一样接收几个路径参数，但这次它使用了 `FIND_EDGES` 滤镜。对于这段代码，你将使用这张水牛的照片：

![](img/images----chp4----buffalo.png)

图 4-12：水牛

当你运行这段代码时，它会将上面的水牛图像转换成下面这张新的水牛图像：

![](img/images----chp4----buffalo_edges.png)

图 4-13：应用 `FIND_EDGES` 滤镜的水牛

这看起来几乎像线稿。你仍然能认出这是一头水牛，但使用这个滤镜后，很多细节都被移除了。在你自己的照片上试试看，看看能创造出什么效果！

现在让我们继续学习如何锐化图像。

### `SHARPEN` 滤镜

摄影师几乎总是试图拍摄清晰的照片。但有时被拍摄的物体会移动，或者摄影师会移动。当这种情况发生时，照片往往会轻微（甚至严重）失焦。纠正轻微失焦照片的一种方法是应用锐化滤镜。

Pillow 提供了这样一个名为 `SHARPEN` 的滤镜。创建一个名为 `sharpen_image.py` 的新文件，并添加以下代码：

```
# sharpen_image.py

from PIL import Image
from PIL import ImageFilter


def sharpen(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.SHARPEN)
    filtered_image.save(output_image)

if __name__ == "__main__":
    sharpen("grasshopper.jpg", "grasshopper_sharpened.jpg")
```

对于这段代码，你接收一张照片并对其应用 `SHARPEN` 滤镜。你可以使用这张有趣的小蚱蜢照片来进行这个练习：

![](img/images----chp4----grasshopper.png)

图 4-14：蚱蜢

当你运行上面的代码时，结果将如下所示：

![](img/images----chp4----grasshopper_sharpened.png)

图 4-15：应用 `SHARPEN` 滤镜的蚱蜢

这个版本的蚱蜢被锐化了。你可以特别看到蚱蜢本身细节的增强。不过，你可能需要将两张图片并排打开才能真正看到区别。

现在让我们来了解如何在 Pillow 中使用平滑滤镜！

### `SMOOTH` 滤镜

平滑滤镜用于减少照片中的噪点。你会在光线不足的情况下拍摄的照片中看到噪点。大多数相机在低光环境下拍摄效果不佳。为了弥补这一点，你可以提高 ISO 感光度。这会增强相机捕捉光线的能力。

大多数相机的 ISO 范围是 200 到 1600。当 ISO 超过 1600 时，你会开始看到一些颗粒感。有时你会更早注意到颗粒感。这完全取决于你所使用相机的质量。

Pillow 有两个可以用来进行平滑处理的滤镜：

*   `SMOOTH`

*   `SMOOTH_MORE`

要了解如何使用这些滤镜，请创建一个名为 `smooth_image.py` 的新文件，内容如下：

```
# smooth_image.py

from PIL import Image
from PIL import ImageFilter


def smooth(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.SMOOTH)
    filtered_image.save(output_image)


if __name__ == "__main__":
    smooth("spider.jpg", "spider_smooth.jpg")
```

你可以在一张有噪点的照片或一张普通照片上运行这段代码，看看会发生什么变化。在这个例子中，你将使用这张本地蜘蛛的照片：

![](img/images----chp4----spider.png)

图 4-16：蜘蛛

它噪点并不特别明显，但能让你大致了解这个滤镜的作用。运行上面的代码，你将得到以下图像：

![](img/images----chp4----spider_smooth.png)

图 4-17：应用 `SMOOTH` 滤镜的蜘蛛

这两者之间的差异很难看出来。但你可能会注意到图像看起来稍微“平坦”了一些。尝试更新代码以使用 `SMOOTH_MORE` 滤镜。当你这样做时，你会看到：

![](img/images----chp4----spider_smooth_more.png)

图 4-18：应用 `SMOOTH_MORE` 滤镜的蜘蛛

同样，差异充其量也是微妙的。你会使用平滑来帮助去除照片中的噪点。这个滤镜并非适用于所有人，但当你需要时，它是一个有用的工具。

现在让我们继续学习 `RankFilter`！

### `RankFilter` 滤镜

Pillow 支持其他类型的滤镜。一个例子是 `RankFilter`。如果你查看 `RankFilter` 的文档字符串，你会看到以下定义：

```
class RankFilter(Filter):
    """
    Create a rank filter.  The rank filter sorts all pixels in
    a window of the given size, and returns the ``rank``'th value.

    :param size: The kernel size, in pixels.
    :param rank: What pixel value to pick.  Use 0 for a min filter,
                 ``size * size / 2`` for a median filter, ``size * size - 1``
                 for a max filter, etc.
    """
```

**内核**，或称卷积矩阵，是一种用于模糊、锐化、浮雕、边缘检测等的图像掩码类型。术语**卷积**指的是将图像中的每个元素与其邻域相加，同时由内核加权的过程。Pillow 支持 3x3 或 5x5 的内核以及浮点内核。如果你有兴趣了解更多关于这个主题的内容，请参阅以下链接：

*   维基百科：[内核（图像处理）](https://en.wikipedia.org/wiki/Kernel_(image_processing))

*   Pillow [关于 ImageFilter 的文档](https://pillow.readthedocs.io/en/3.3.x/reference/ImageFilter.html)（请参阅 Kernel 部分）

Pillow 支持三种类型的 `RankFilter`。它们如下：

*   `MinFilter`

*   `MedianFilter`

*   `MaxFilter`

使用这些滤镜与你在前面章节中尝试过的滤镜略有不同。要了解它们的不同之处，请创建一个名为 `minfilter_image.py` 的新文件，并添加以下代码：

```
# minfilter_image.py

from PIL import Image
from PIL import ImageFilter


def minfilter(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.MinFilter(size=3))
    filtered_image.save(output_image)


if __name__ == "__main__":
    minfilter("giraffe.jpg", "giraffe_minfilter.jpg")
```



在这段代码中，你使用了`MinFilter()`，其内核`size`为 3，这是默认值。请注意，你可以根据需要调整内核的大小。

你将使用这张长颈鹿的图片进行此代码演示：

![](img/images----chp4----giraffe.png)

图 4-19：长颈鹿

当你在长颈鹿照片上运行此代码时，最终输出将是：

![](img/images----chp4----giraffe_minfilter.png)

图 4-20：应用 MinFilter 滤镜的长颈鹿

`MinFilter`会使图像略微变暗。尝试将代码改为使用`MaxFilter`，然后重新运行代码。

![](img/images----chp4----giraffe_maxfilter.png)

图 4-21：应用 MaxFilter 滤镜的长颈鹿

现在长颈鹿变亮了。你可以自己尝试`MedianFilter`，看看使用它会发生什么！

下一个主题将介绍`MultiBand`滤镜。

### MultiBand 滤镜

`MultiBand`滤镜是`Filter`类的副本。如果你查看`MultibandFilter`类的源代码，你会在`ImageFilter.py`模块的第 25-30 行看到以下内容：

```
1 class Filter:
2     pass
3 
4 
5 class MultibandFilter(Filter):
6     pass
```

在本书撰写时，Pillow 包含了四种`MultiBand`滤镜。它们如下：

*   `BoxBlur`

*   `GaussianBlur`

*   `Color3DLUT`

*   `UnsharpMask`

你将在这张霸王龙的照片上使用每一种滤镜：

![](img/images----chp4----trex.png)

图 4-22：霸王龙

让我们从学习`BoxBlur`滤镜开始吧！

### BoxBlur 滤镜

`BoxBlur`也被称为**盒状线性滤镜**。应用时，它会获取图像中的每个像素，并根据其相邻像素的值进行平均。你可以使用盒状模糊来近似高斯模糊。如果你想了解更多，可以在维基百科上阅读关于此滤镜的更多信息：

*   维基百科：[盒状模糊](https://en.wikipedia.org/wiki/Box_blur)

以下是 Pillow 的`BoxBlur`类的代码：

```
 1 class BoxBlur(MultibandFilter):
2     """Blurs the image by setting each pixel to the average value of the pixels
3     in a square box extending radius pixels in each direction.
4     Supports float radius of arbitrary size. Uses an optimized implementation
5     which runs in linear time relative to the size of the image
6     for any radius value.
7 
8     :param radius: Size of the box in one direction. Radius 0 does not blur,
9                    returns an identical image. Radius 1 takes 1 pixel
10                    in each direction, i.e. 9 pixels in total.
11     """
12 
13     name = "BoxBlur"
14 
15     def __init__(self, radius):
16         self.radius = radius
17 
18     def filter(self, image):
19         return image.box_blur(self.radius)
```

这告诉你，你需要传入一个`radius`来使用此滤镜。`BoxBlur()`类的`filter()`方法不应与`Image`类的`filter()`方法混淆。这些方法彼此不同。

你可以尝试应用`BoxBlur`滤镜，方法是创建一个名为`boxblur_image.py`的新文件并添加以下代码：

```
 1 # boxblur_image.py
2 
3 from PIL import Image
4 from PIL import ImageFilter
5 
6 
7 def boxblur(input_image, output_image):
8     image = Image.open(input_image)
9     filtered_image = image.filter(ImageFilter.BoxBlur(radius=2))
10     filtered_image.save(output_image)
11 
12 
13 if __name__ == "__main__":
14     boxblur("trex.jpg", "trex_boxblur.jpg")
```

这里你使用了`BoxBlur()`滤镜，`radius`为 2。当你运行此代码时，最终输出将是：

![](img/images----chp4----trex_boxblur.png)

图 4-23：应用 BoxBlur 滤镜的霸王龙

现在它是一张非常模糊的照片。你应该尝试使用不同的半径值重新运行代码，看看此滤镜的行为。

现在让我们继续介绍高斯模糊滤镜！

### GaussianBlur 滤镜

**高斯模糊**用于减少图像噪声和降低图像细节。结果看起来就像你透过半透明的屏幕观看图像。一些计算机视觉算法也使用高斯平滑来预处理图像。一个用例是从图像中过滤高频和噪声，以便更容易检测边缘或模式。关于这个主题，维基百科上有更多信息：

*   维基百科：[高斯模糊](https://en.wikipedia.org/wiki/Gaussian_blur)

Pillow 对高斯模糊的实现简洁而优雅。以下是其完整代码：

```
 1 class GaussianBlur(MultibandFilter):
2     """Gaussian blur filter.
3 
4     :param radius: Blur radius.
5     """
6 
7     name = "GaussianBlur"
8 
9     def __init__(self, radius=2):
10         self.radius = radius
11 
12     def filter(self, image):
13         return image.gaussian_blur(self.radius)
```

这个类也有一个`filter()`方法，`Image`模块将间接使用它，就像之前的`MultibandFilter`一样。你可以利用这些知识来编写使用此模糊滤镜的代码。创建一个名为`gaussian_blur_image.py`的新文件并输入以下代码：

```
 1 # gaussian_blur_image.py
2 
3 from PIL import Image
4 from PIL import ImageFilter
5 
6 
7 def gaussian_blur(input_image, output_image):
8     image = Image.open(input_image)
9     filtered_image = image.filter(ImageFilter.GaussianBlur)
10     filtered_image.save(output_image)
11 
12 
13 if __name__ == "__main__":
14     gaussian_blur("trex.jpg", "trex_gauss.jpg")
```

`GaussianBlur()`可以接受一个半径值，其默认值为 2。这意味着如果你不想传入半径值，可以不传。当你对之前的恐龙图像运行此代码时，最终结果将是：

![](img/images----chp4----trex_gauss.png)

图 4-24：应用 GaussianBlur 滤镜的霸王龙

是的，这是另一只模糊的霸王龙。虽然它看起来不怎么样，但请记住，高斯模糊并不一定是供人观看的。它更常被计算机视觉应用程序使用。

现在让我们继续介绍`Color3DLUT`滤镜！

### Color3DLUT 滤镜

`Color3DLUT`更常被称为**3D 查找表**。你使用这种类型的滤镜将一个颜色空间映射到另一个颜色空间。**颜色空间**是颜色的特定组织方式。示例包括 sRGB、Adobe RGB 和 NCS 系统。如果你想深入了解这个领域，以下链接将帮助你入门：

*   维基百科：[3D 查找表](https://en.wikipedia.org/wiki/3D_lookup_table)

*   维基百科：[颜色空间](https://en.wikipedia.org/wiki/Color_space)

Pillow 对 3D 查找表的实现比 Pillow 支持的任何其他滤镜都要复杂得多。为简洁起见，下面仅包含`Color3DLUT()`类中`__init__()`方法的定义：

```
 1 class Color3DLUT(MultibandFilter):
2     """Three-dimensional color lookup table.
3 
4     Transforms 3-channel pixels using the values of the channels as coordinates
5     in the 3D lookup table and interpolating the nearest elements.
6 
7     This method allows you to apply almost any color transformation
8     in constant time by using pre-calculated decimated tables.
9     """
10 
11     def __init__(self, size, table, channels=3, target_mode=None, **kwargs):
```

这不是你会在图像上使用的滤镜。此过程用作中间过程。一个很好的例子是在电影行业中，他们在数字中间片过程中使用查找表。你可以在这里阅读更多相关信息：

*   维基百科：[数字中间片](https://en.wikipedia.org/wiki/Digital_intermediate)

Pillow 包含一个测试套件，这是了解如何使用`Color3DLUT()`的最佳场所之一。如果你想尝试一下，可以创建一个名为`color_lut_image.py`的新文件并添加以下代码：



# color_lut_image.py

```python
from PIL import Image
from PIL import ImageFilter


def color_lut(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.Color3DLUT(2, [0, 1, 2] * 8))
    filtered_image.save(output_image)


if __name__ == "__main__":
    color_lut("trex.jpg", "trex_lut.jpg")
```

你在这里将查找表的大小设置为 2。然后你创建了一个扁平的查找表，它是一个通道的 Python 列表。这组参数取自 Pillow 自身的测试。

当你运行这段代码时，最终会得到：

![](img/images----chp4----trex_lut.png)

图 4-25：应用了 `Color3DLUT` 滤镜的霸王龙

大多数人根本不会使用这个滤镜，因为它对他们没什么用。

让我们继续今天的最后一个滤镜；`UnsharpMask` 滤镜！

### UnsharpMask 滤镜

最后一个滤镜是 `UnsharpMask`。有趣的是，非锐化掩蔽（USM）是一种锐化技术，它使用图像的模糊（或“不锐利”）版本作为图像的掩模。通过将模糊图像与原始图像结合，最终得到更清晰的图像。你可以在这里阅读更多关于这项技术的信息：

*   维基百科：[数字非锐化掩蔽](https://en.wikipedia.org/wiki/Unsharp_masking#Digital_unsharp_masking)

Pillow 对非锐化掩蔽的实现如下：

```python
class UnsharpMask(MultibandFilter):
    """Unsharp mask filter.

    See Wikipedia's entry on `digital unsharp masking`_ for an explanation of
    the parameters.

    :param radius: Blur Radius
    :param percent: Unsharp strength, in percent
    :param threshold: Threshold controls the minimum brightness change that
      will be sharpened

    .. _digital unsharp masking: https://en.wikipedia.org/wiki/Unsharp_masking#Digit\
al_unsharp_masking

    """  # noqa: E500

    name = "UnsharpMask"

    def __init__(self, radius=2, percent=150, threshold=3):
        self.radius = radius
        self.percent = percent
        self.threshold = threshold

    def filter(self, image):
        return image.unsharp_mask(self.radius, self.percent, self.threshold)
```

你可以看到 `UnsharpMask()` 接受三个参数：

*   `radius`

*   `percent`

*   `threshold`

它们被很好地默认设置为 2、150 和 3。你可以通过创建一个名为 `unsharp_mask_image.py` 的新文件并添加以下代码来在你的图像上尝试 `UnsharpMask()`：

```python
# unsharp_mask_image.py

from PIL import Image
from PIL import ImageFilter


def unsharp_mask(input_image, output_image):
    image = Image.open(input_image)
    filtered_image = image.filter(ImageFilter.UnsharpMask)
    filtered_image.save(output_image)


if __name__ == "__main__":
    unsharp_mask("trex.jpg", "trex_unsharp.jpg")
```

当你运行这段代码时，它应该会使图像更清晰。为了更容易看清效果，这里是恐龙的原始图像：

![](img/images----chp4----trex.png)

图 4-26：未应用滤镜的霸王龙

这是应用了滤镜后的恐龙：

![](img/images----chp4----trex_unsharp.png)

图 4-27：应用了 `UnsharpMask` 滤镜的霸王龙

应用滤镜后，霸王龙清晰多了。相当不错，对吧？

现在让我们运用你关于滤镜的知识，用你的代码创建一个可以应用它们的图形用户界面（GUI）。

### 在 GUI 中使用滤镜

拥有已编写好的代码示例最棒的一点是，你可以拿来重用。你在本章学到的滤镜可以很容易地在你**第 2 章**编写的 GUI 中使用。

你应该去获取那段代码（它在 `image_converter.py` 中），并将其复制粘贴到一个名为 `image_filter_gui.py` 的新文件中。接下来，修改导入语句，使其如下所示：

```python
# image_filter_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from blur_image import blur
from contour_image import contour
from detail_image import detail
from edge_enhance_image import edge_enhance
from emboss_image import emboss
from find_edges_image import find_edges
from PIL import Image
```

注意，你不再导入**第 2 章**中使用的转换模块。相反，你导入了本章创建的一些新模块。现在你需要更改 `effects` 字典：

```python
effects = {
    "Normal": shutil.copy,
    "Blur": blur,
    "Contour": contour,
    "Detail": detail,
    "Edge Enhance": edge_enhance,
    "Emboss": emboss,
    "Find Edges": find_edges,
}
```

现在你的 `effects` 字典与导入匹配了。此时你将进行一些重构，以改进你最初编写的代码。这在软件开发中是正常的。你会发现，当你再次接触代码时，总是在改进它。或者，如果你能在不引入错误的情况下做到这一点，你就会这样做。

在这个例子中，你将把效果应用移到它自己的函数中：

```python
def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file = values["-FILENAME-"]
    if os.path.exists(image_file):
        effectsselected_effect
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue())
```

这段代码原本在你的 `main()` 函数的事件循环部分。通过将这些代码行移到它们自己的函数中，你简化了 `main()` 函数。这有时被称为“关注点分离”。通常建议一个函数应该只有一个职责。因此，从长远来看，这将使 `main()` 函数更好。

你将进行的另一个重构是将图像保存代码也移到它自己的函数中：

```python
def save_image(values):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True
        )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
            "You are not allowed to overwrite the original image!"
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

这段代码也与你在第 2 章看到的相同，只不过现在它在自己的函数中了。

需要更新的最后一部分是 `main()` 函数的事件循环部分：

```python
    window = sg.Window("Image Filter App", layout, size=(450, 500))

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-"]:
            apply_effect(values, window)
        if event == "Save" and values["-FILENAME-"]:
            save_image(values)
    
    window.close()
```

现在你的条件语句整洁多了，甚至更容易阅读！重构代码是一项你将在整个职业生涯中发展并持续改进的技能。

为完整起见，这里是包含所有更改的完整代码：



```
# image_filter_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from blur_image import blur
from contour_image import contour
from detail_image import detail
from edge_enhance_image import edge_enhance
from emboss_image import emboss
from find_edges_image import find_edges
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Blur": blur,
    "Contour": contour,
    "Detail": detail,
    "Edge Enhance": edge_enhance,
    "Emboss": emboss,
    "Find Edges": find_edges,
}

def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file = values["-FILENAME-"]
    if os.path.exists(image_file):
        effectsselected_effect
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))

def save_image(values):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True
        )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
            "You are not allowed to overwrite the original image!"
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")

def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILENAME-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image")
        ],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True
                ),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Image Filter App", layout, size=(450, 500))

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-"]:
            apply_effect(values, window)
        if event == "Save" and values["-FILENAME-"]:
            save_image(values)

    window.close()

if __name__ == "__main__":
    main()
```

现在你应该能够应用所有导入的滤镜了。当你运行这段代码并加载一张图片时，你会看到类似这样的界面：

![](img/images----chp4----image_filter_app.png)

图 4-28：图像滤镜应用

看起来很不错吧？用你自己的照片试试看效果如何。如果你想挑战一下，可以尝试将本章的其他滤镜也添加到图形界面中，这样你就能应用它们了。

### 总结

Pillow 包含许多内置滤镜。你学习了如何使用 `ImageFilter` 模块以及如何使用以下每种滤镜：

*   `BLUR`

*   `CONTOUR`

*   `DETAIL`

*   `EDGE_ENHANCE`

*   `EDGE_ENHANCE_MORE`

*   `EMBOSS`

*   `FIND_EDGES`

*   `SHARPEN`

*   `SMOOTH`

*   `SMOOTH_MORE`

接着你学习了如何使用基于 `RankFilter` 和 `MultibandFilter` 的更高级滤镜。这些滤镜让你能在 Pillow 中对图像进行更多操作。最后，你使用 `PySimpleGUI` 创建了一个简单的图形用户界面，让你能以用户友好的方式将滤镜应用于图像。

现在你可以运用这些知识来处理你的照片了！

## 第五章 - 裁剪、旋转与调整图像大小

处理照片时，你可能会发现需要进行一些基本调整。例如，你可能拍了一张照片，如果稍微放大一点效果会更好。或者你拍了一张照片，发现它的方向不对。如果你创建网站或想将照片发送给某人，你可能需要将照片调整为更小的尺寸，以便发送或上传更快。

所有这些任务都可以通过 Pillow 以编程方式完成！在本章中，你将学习以下主题：

*   图像中的坐标如何工作

*   裁剪图像

*   旋转图像

*   镜像图像

*   调整图像大小

*   缩放图像

*   创建图像旋转器图形界面

首先，你将在第一节学习 Pillow 的坐标系统！

### 图像中的坐标如何工作

处理图像时，你需要记住图像的像素是使用 x 和 y 坐标来寻址的。它们分别指定像素在图像中的水平和垂直位置。

*原点*是一个特殊术语，描述 (0,0) 的位置。在图像中，它指的是左上角。第一个零是 x 坐标。它从零开始，随着数值增加，你从左向右移动。第二个零紧随其后，代表 y 坐标。随着这个数值增加，你从上向下移动。

另一种理解方式是：增加 x 坐标会将像素向右移动，而增加 y 坐标会将像素向下移动。

你会发现 Pillow 的许多函数和方法都接受一个 Python 元组，称为 *box tuple*（边界框元组）。这种元组包含四个整数坐标，表示图像中的一个矩形区域。这些坐标是矩形的起始 x/y 坐标和结束 x/y 坐标。Pillow 会计算连接它们所需的线条。

例如，你可能有以下元组：`(0, 0, 50, 50)`。

这将创建一个从原点（左上角）开始，到向右 50 像素、向下 50 像素结束的矩形。有时将元组视为命名参数的元组更容易理解：`(Left, Top, Right, Bottom)`。`Right` 值必须大于 `Left`，`Bottom` 必须大于 `Top`，这样才能创建一个矩形。

否则，你最终会得到一条水平或垂直线。当你在后续章节中更频繁地使用 *box tuple* 时，这一切都会变得清晰。

### 裁剪图像

裁剪图像是一门艺术。你想聚焦什么？如果你有一张三个人的照片，你可能想把其中一个人裁剪出来。另一个很好的例子是，你拍了一张某个物体的照片，但这个物体不是照片的焦点。你可以通过适当裁剪照片使其成为焦点。

让我们以这张螳螂的照片为例：

![](img/images----chp5----praying_mantis.png)

图 5-1：螳螂

如果当时能更靠近这只甲虫拍摄，照片效果可能会更好。你可以通过裁剪来模拟放大。Pillow 通过向 `crop()` 方法传递一个边界框元组来支持此功能。你可以通过创建一个名为 `crop_image.py` 的新文件并输入以下代码来了解其工作原理：

```
# crop_image.py

from PIL import Image

def crop_image(image_path, coords, output_image_path):
    image = Image.open(image_path)
    cropped_image = image.crop(coords)
    cropped_image.save(output_image_path)

if __name__ == "__main__":
    crop_image("green_mantis.jpeg", 
               (302, 101, 910, 574), 
               "cropped_mantis.jpg")
```

你的 `crop_image()` 函数接受 3 个参数：

*   `image_path` – 你想要裁剪的文件的路径

*   `coords` – 一个边界框元组，包含裁剪图像的起始和结束坐标

*   `saved_location` – 保存裁剪后文件的路径



你打开图像，然后使用坐标元组调用 `crop()` 方法进行裁剪。你需要尝试几次才能确定起始和结束坐标，以便为图像获得良好的裁剪效果。当你使用昆虫图像运行此代码时，将得到如下结果：

![](img/images----chp5----praying_mantis_cropped.png)

图 5-2：裁剪后的螳螂

现在这只甲虫正在拍摄特写。你也能更清楚地看到昆虫的细节了。

接下来要学习的主题是如何使用 Pillow 旋转图像！

### 旋转图像

相机不会在意你是正着拿、倒着拿，甚至是侧着拿。通过改变图像方向，你可以拍出一些非常有趣的照片。当然，有时你可能会以一种不合理的方向拍照。

当这种情况发生时，你需要旋转照片！Pillow 内置了此功能！你将在代码中使用这张图片：

![](img/images----chp5----dragonfly.png)

图 5-3：蜻蜓

要了解旋转的工作原理，请创建一个名为 `rotate_image.py` 的新文件，并输入以下内容：

```python
# rotate_image.py

from PIL import Image


def rotate(image_path, degrees_to_rotate, output_image_path):
    image_obj = Image.open(image_path)
    rotated_image = image_obj.rotate(degrees_to_rotate)
    rotated_image.save(output_image_path)


if __name__ == "__main__":
    image = "dragonfly.jpg"
    rotate(image, 90, "dragonfly_rotated.jpg")
```

在此示例中，你告诉 Pillow 将图像向左旋转 90 度。`rotate()` 方法最多可以接受另外四个参数：

*   `resample` - 要使用的重采样滤波器。默认为 `PIL.Image.NEAREST`。注意：更改像素尺寸称为重采样。它可能会降低图像质量。

*   `expand` - 如果为 true，则扩展输出图像，使其足够大以容纳整个旋转后的图像。如果为 false 或省略，则使输出图像与输入图像大小相同。请注意，expand 标志假定围绕中心旋转且没有平移。

*   `center` - 旋转中心

*   `translate` - 旋转后平移元组

*   `fillcolor` - 旋转图像外部区域的颜色

你可以尝试这些选项，看看它们如何影响图像的旋转。当你运行上面的代码时，最终会得到一张看起来像这样的蜻蜓照片：

![](img/images----chp5----dragonfly_rotated.png)

图 5-4：旋转后的蜻蜓

Pillow 使旋转图像变得快速。你可以使用 Pillow 编写批处理程序，根据图像 EXIF 元数据中找到的方向为你旋转图像。

让我们继续讨论与之密切相关的主题——镜像图像！

### 镜像图像

你可以使用 Pillow 的 `transpose()` 方法来镜像图像。在此示例中，你将使用这张棕色螳螂的照片：

![](img/images----chp5----brown_mantis.png)

图 5-5：棕色螳螂

现在你有了一张可用的图像，请创建一个名为 `mirror_image.py` 的新文件，并添加以下代码：

```python
# mirror_image.py

from PIL import Image


def mirror(image_path, output_image_path):
    image = Image.open(image_path)
    mirror_image = image.transpose(Image.FLIP_LEFT_RIGHT)
    mirror_image.save(output_image_path)


if __name__ == "__main__":
    image = "mantis.jpg"
    mirror(image, "mantis_mirrored.jpg")
```

此代码与前面的示例类似。这段代码的核心是你使用了图像对象的 `transpose()` 方法，该方法接受以下常量之一：

*   `PIL.Image.FLIP_LEFT_RIGHT`

*   `PIL.Image.FLIP_TOP_BOTTOM`

*   `PIL.Image.TRANSPOSE`

你也可以在此处使用 Pillow 的 `ROTATE` 常量之一，但你专注于 `transpose()` 方法的镜像方面。尝试将上述其他常量之一交换到上面的代码中，看看会发生什么。

如果你按原样运行代码，最终会得到以下图像：

![](img/images----chp5----brown_mantis_mirrored.png)

图 5-6：镜像后的棕色螳螂

现在让我们了解如何使用 Pillow 调整图像大小！

### 调整图像大小

调整照片大小的原因有很多。你可能想这样做，以便更容易地通过电子邮件发送图像。你可能调整图像大小，以便在网站上加载更快。许多人也会为演示文稿调整图像大小！

有些人需要调整大量照片的大小。一些现实世界的例子包括大型拍摄后的处理；为机器学习准备照片；以及为印刷品进行照片后处理。

Pillow 包也可用于调整图像大小。要了解其工作原理，请创建一个名为 `resize_image.py` 的新文件，并添加以下代码：

```python
# resize_image.py

from PIL import Image


def resize(input_image_path, output_image_path, size):
    image = Image.open(input_image_path)
    width, height = image.size
    print(f"The original image size is {width} wide x {height} high")

    resized_image = image.resize(size)
    width, height = resized_image.size
    print(f"The resized image size is {width} wide x {height} high")
    resized_image.save(output_image_path)


if __name__ == "__main__":
    resize(
        input_image_path="pilot_knob.jpg",
        output_image_path="pilot_knob_small.jpg",
        size=(800, 400),
        )
```

此代码使用 `Image.open()` 方法加载传入的图像路径。然后，它提取图像的当前大小并打印出来。接下来，你的代码将调用 `resize()` 并使用你传入的 `size` 元组来调整照片大小。

Pillow 的 `resize()` 方法接受一些其他参数，你可以通过查看 `resize()` 的定义来了解：

```python
def resize(self, size, resample=BICUBIC, box=None, reducing_gap=None):
```

根据该方法的文档字符串，以下是这些参数的解释：

*   `size`：请求的像素大小，为一个 2 元组。

*   `resample`：可选的重采样滤波器。

*   `box`：可选的 4 元组浮点数，提供要缩放的源图像区域。

*   `reducing_gap`：通过分两步调整图像大小来应用优化。首先，使用 `PIL.Image.Image.reduce` 将图像按整数倍缩小。其次，使用常规重采样调整大小。最后一步的大小变化不小于 `reducing_gap` 倍。

在此示例中，你将使用这张来自爱荷华州 Pilot Knob 州立公园的照片：

![](img/images----chp5----pilot_knob.png)

图 5-7：Pilot Knob

这是一个美丽的公园。如果你有一天去爱荷华州，你应该去看看。它主要是林地，但有几个不错的观景点。总之，当你在上面的图像上运行代码时，最终会得到以下图像作为输出：

![](img/images----chp5----pilot_knob_resized.png)

图 5-8：调整大小后的 Pilot Knob

`resize()` 方法的问题在于它不保持图像的纵横比。这意味着你最终会拉伸图像，就像你在上面的示例中所做的那样。幸运的是，你将在下一节中学习如何使用 Pillow 来缩放图像！

#### 缩放图像

Pillow 提供了另一种可用于调整图像大小的方法。此方法还将为你保持照片的纵横比。该方法名为 `thumbnail()`。以下是 Pillow 的定义：

```python
def thumbnail(self, size, resample=BICUBIC, reducing_gap=2.0):
    """
    Make this image into a thumbnail.  This method modifies the
    image to contain a thumbnail version of itself, no larger than
    given size.  This method calculates an appropriate thumbnail
    size to preserve the aspect of the image, calls the
    :py:meth:`~PIL.Image.Image.draft` method to configure the file reader
    (where applicable), and finally resizes the image.
    """
```



`size` 参数是一个包含两个元素的元组，与 `resize()` 接受的参数类似。`resample` 参数也相同。这里没有 `box` 参数，但有一个 `reducing_gap` 参数，其默认值为 `2.0` 而非 `None`。

现在，创建一个名为 `scale_image.py` 的新文件，你将用它来学习如何使用 Pillow 缩放图像。以下是应放入其中的代码：

```python
# scale_image.py

import sys
from PIL import Image


def scale(input_image_path,
          output_image_path,
          width=None,
          height=None):
    image = Image.open(input_image_path)
    w, h = image.size
    print(f"The image size is {w} wide x {h} high")

    if width and height:
        max_size = (width, height)
    elif width:
        max_size = (width, h)
    elif height:
        max_size = (w, height)
    else:
        # No width or height specified
        sys.exit("Width or height required!")

    image.thumbnail(max_size, Image.ANTIALIAS)
    image.save(output_image_path)

    scaled_image = Image.open(output_image_path)
    width, height = scaled_image.size
    print(f"The scaled image size is {width} wide x {height} high")


if __name__ == "__main__":
    scale(
        input_image_path="pilot_knob.jpg",
        output_image_path="pilot_knob_scaled.jpg",
        width=800,
        )
```

这段代码允许你指定输入和输出图像的路径。同时，你可以指定希望将图像缩放至的宽度或高度。如果既未指定宽度也未指定高度，脚本将使用 `sys.exit(...)` 并附带错误消息退出。

你使用条件语句来构建 `max_size` 元组。这是你将传递给 `thumbnail()` 的元组。你使用传入的 `width` 或 `height`（或两者）以及图像的实际宽度（`w`）和高度（`h`）来构建 `max_size` 元组。一旦构建好元组，你就用它调用 `thumbnail()`，并传入 `Image.ANTIALIAS` 标志，该标志将应用高质量的下采样滤镜，从而获得更好的图像效果。

尝试运行此代码，然后检查它创建的新文件。图像现在将按比例缩放。你可以尝试使用不同的 `width` 或 `height` 值运行此代码，看看它如何改变图像的大小。

现在，让我们探索如何围绕你学到的一些项目创建一个图形用户界面（GUI）！

### 创建图像旋转器 GUI

在本节中，你将创建一个 GUI，允许你使用本章中的一些代码来旋转和镜像图像。你可以获取在第 4 章编写的 GUI（`image_filter_gui.py`），并将代码复制到一个名为 `image_rotator_gui.py` 的新文件中。

当你完成代码修改后，GUI 将如下所示：

![](img/images----chp5----image_rotator_gui.png)

图 5-9：图像旋转器 GUI

以下是你将使用的完整代码。在代码片段之后，你将了解所做的更改：

```python
# image_rotator_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from mirror_image import mirror
from rotate_image import rotate
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"),
              ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Rotate 90": None,
    "Rotate 180": None,
    "Rotate 270": None,
    "Mirror": mirror,
    }

def apply_rotate(image_file, effect):
    if effect == "Rotate 90":
        rotate(image_file, 90, tmp_file)
    elif effect == "Rotate 180":
        rotate(image_file, 180, tmp_file)
    elif effect == "Rotate 270":
        rotate(image_file, 270, tmp_file)


def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file = values["-FILENAME-"]
    if os.path.exists(image_file):
        if "Rotate" in selected_effect:
            apply_rotate(image_file, selected_effect)
        else:
            effectsselected_effect
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400, 400))


def save_image(image_filename):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == image_filename:
        sg.popup_error(
            "You are not allowed to overwrite the original image!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")


def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILENAME-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image")
        ],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True,
                ),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Image Rotator App", layout, size=(450, 500))

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-"]:
            apply_effect(values, window)
        image_filename = values["-FILENAME-"]
        if event == "Save" and image_filename:
            save_image(image_filename)

    window.close()


if __name__ == "__main__":
    main()
```

你首先需要编辑此应用程序中的导入部分：

```python
# image_rotator_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from mirror_image import mirror
from rotate_image import rotate
from PIL import Image
```

在这里，你移除了上一章中滤镜的导入，转而使用 `mirror_image` 和 `rotate_image` 模块。你不需要修改 `file_types` 或 `tmp_file` 变量。

但是，你需要将 `effects` 字典更新为如下所示：

```python
effects = {
    "Normal": shutil.copy,
    "Rotate 90": None,
    "Rotate 180": None,
    "Rotate 270": None,
    "Mirror": mirror,
    }
```

这里使用了你导入的 `mirror()` 函数。它还将旋转项映射到值 `None`。

接下来，你需要编写一个名为 `apply_rotate()` 的新函数，如下所示：

```python
def apply_rotate(image_file, effect):
    if effect == "Rotate 90":
        rotate(image_file, 90, tmp_file)
    elif effect == "Rotate 180":
        rotate(image_file, 180, tmp_file)
    elif effect == "Rotate 270":
        rotate(image_file, 270, tmp_file)
```

你通过传入要修改的图像文件和要应用于图像的效果来使用此函数。

你需要添加的另一个更改是在 `apply_effect()` 函数中，以便你可以调用 `apply_rotate()`：



```
## 第 6 章 - 使用 ImageEnhance 增强图像

Pillow 包含`ImageEnhance`模块，其中包含一些可用于增强图像的类。所有包含的类都通过`enhance()`方法实现了一个通用接口。这使得学习如何使用`ImageEnhance`变得更加容易。

你可以在[文档](https://pillow.readthedocs.io/en/3.0.x/reference/ImageEnhance.html)中阅读更多关于这些类的信息。

在本章中，你将学习如何执行以下操作：

*   调整色彩平衡
*   调整图像对比度
*   调整图像亮度
*   调整图像锐度

你可以使用`ImageEnhance`完成所有这些调整。让我们从学习如何改变图像的色彩平衡开始吧！

### 调整色彩平衡

Pillow 允许你修改图像的色彩平衡。你可以在大多数电视机和电脑显示器上做类似的事情。你使用一个浮点数，Pillow 称之为`factor`，然后用它来改变色彩平衡。如果你使用`0.0`的因子，图像将变成黑白。`1.0`的因子会返回原始图像的副本。

低于`1.0`的因子将导致图像中的颜色减少。高于`1.0`的因子将增强颜色。如果你将因子增加得太多，颜色会变得过于鲜艳。因子实际上没有限制，但在大多数情况下，你不会希望超过 3 或 4。

在这个例子中，你将使用这张金草甲虫的图片：

![](img/images----chp6----goldenrod_beetle.png)

图 6-1：金草甲虫

请创建一个新文件并将其命名为`enhance_color.py`，然后在你的 Python 编辑器中输入以下代码：

```python
# enhance_color.py

from PIL import Image
from PIL import ImageEnhance


def enhance_color(image_path, enhance_factor, output_path):
    image = Image.open(image_path)
    enhancer = ImageEnhance.Color(image)
    new_image = enhancer.enhance(enhance_factor)
    new_image.save(output_path)


if __name__ == "__main__":
    enhance_color("goldenrod_soldier_beetle.jpg", 0.0,
                  "beetle_color_enhanced.jpg")
```

当你运行这段代码时，你会创建一个`ImageEnhance.Color()`的实例。然后你使用传入的因子量调用其`enhance()`方法。在这个例子中，你使用`0.0`，这将把图像转换为黑白。

结果如下：

![](img/images----chp6----goldenrod_beetle_enhanced.png)

图 6-2：增强因子为 0.0 的金草甲虫

这种转换与你在**第 2 章**中从一种模式转换到另一种模式时所做的有些不同。你应该尝试使用`Image`模块中的`convert()`函数转换这张图像，看看有什么不同。你在那一章中做的是转换为 1 位像素（即黑白），而在这里，你使用的是混合技术。

现在回到你的代码，将因子从`0.0`改为`0.5`。然后重新运行代码。现在你的图像将看起来像这样：

![](img/images----chp6----goldenrod_beetle_enhanced_half.png)

图 6-3：增强因子为 0.5 的金草甲虫

看到图像现在变得多么褪色了吗？它不再是黑白的，但也没有原始图像那样鲜艳的色彩。

现在尝试将因子改为`2.5`。这应该会使色彩平衡有点失调。当你这次运行代码时，你将得到以下图像：

![](img/images----chp6----goldenrod_beetle_enhanced_two.png)

图 6-4：增强因子为 2.5 的金草甲虫

甲虫现在主要是橙色而不是黄色。照片中的其他颜色也发生了很大变化。这是原始图像与增强图像的并排对比，以便你更容易看到差异：

![](img/images----chp6----beetle_side_x_side.png)

图 6-5：金草甲虫并排对比

你应该尝试使用不同的因子量来处理这张图像或你自己的图像。使用这种方法，你真的可以改变照片的外观。

现在让我们来了解如何改变图像的对比度！

### 调整图像对比度

对比度定义为图像中暗部和亮部之间的差异。高对比度图像将具有明亮的高光和深邃的阴影。颜色通常很鲜明，并能展现纹理。另一方面，低对比度图像相比之下会显得暗淡或平淡。颜色也会变得柔和。

在 Pillow 中，你需要创建一个`ImageEnhance.Contrast()`的实例，然后用它来对图像应用增强因子。如果你像在前面的例子中那样应用`0.0`的增强因子，你将得到一个纯灰色的图像。`1.0`的因子将返回原始图像的副本，所有增强器都是如此。

为了看看它是如何工作的，你将使用一些实际上会改变图像外观的其他增强因子。在这个例子中，你将使用这张麦迪逊县桥梁的照片：

![](img/images----chp6----bridge.png)

图 6-6：麦迪逊县桥梁

现在创建一个名为`enhance_contrast.py`的文件，并添加以下代码：

```python
# enhance_contrast.py

from PIL import Image
from PIL import ImageEnhance


def enhance_contrast(image_path, enhance_factor, output_path):
    image = Image.open(image_path)
    enhancer = ImageEnhance.Contrast(image)
    new_image = enhancer.enhance(enhance_factor)
    new_image.save(output_path)


if __name__ == "__main__":
    enhance_contrast("madison_county_bridge.jpg", 2.5,
                     "madison_county_bridge_enhanced.jpg")
```

这段代码与上一节的代码几乎相同。你将函数名从`enhance_color()`改为`enhance_contrast()`。这里你也使用了`Contrast()`类，而不是之前的`Color()`类。

当你对桥梁照片运行这个示例时，你将得到以下结果：

![](img/images----chp6----bridge_enhanced.png)

图 6-7：增强因子为 2.5 的麦迪逊县桥梁
```



这看起来与原图大不相同。颜色更鲜艳，对比度也大幅提升。你应该尝试用不同的增强因子运行这段代码。通过这个便捷工具，你很快就能学会如何降低或增强照片的对比度。

现在让我们来了解如何调整图像的亮度！

### 调整图像亮度

图像亮度是衡量图像捕获后强度或明暗程度的一种方式。Pillow 的 `ImageEnhance` 模块允许你使用 `Brightness()` 类来修改图像的亮度。如果你使用 `0.0` 的增强因子，Pillow 将返回一张纯黑色的图像。当你使用 `1.0` 的增强因子时，你将得到原始图像的副本。

在这个示例中，你将使用一张来自俄勒冈州的银瀑照片：

![](img/images----chp6----silver_falls.png)

图 6-8：俄勒冈州的银瀑

要了解如何使用 Python 调整照片的亮度，请打开你的代码编辑器并创建一个名为 `enhance_brightness.py` 的新文件。现在将以下代码添加到文件中：

```python
# enhance_brightness.py

from PIL import Image
from PIL import ImageEnhance


def enhance_brightness(image_path, enhance_factor, output_path):
    image = Image.open(image_path)
    enhancer = ImageEnhance.Brightness(image)
    new_image = enhancer.enhance(enhance_factor)
    new_image.save(output_path)


if __name__ == "__main__":
    enhance_brightness("silver_falls.jpg", 1.5,
                       "silver_falls_enhanced.jpg")
```

在这段代码中，你使用 `Brightness()` 类创建了一个 `enhancer` 对象。在这个示例中，你使用了 `1.5` 的因子。当你运行这段代码时，你会看到图像的亮度显著提高了：

![](img/images----chp6----silver_falls_enhanced.png)

图 6-9：增强因子为 1.5 的俄勒冈州银瀑

如果你像上一节那样使用 `2.5` 的增强因子，图像将会过曝。这张图的亮度增加得有些过度，但仍然基本可以接受。你应该在这张照片或你自己的照片上尝试几个不同的值。

现在让我们了解如何使用 Pillow 的 `ImageEnhance` 模块调整照片的锐度！

### 调整图像锐度

你在**第 4 章**中学习了使用 Pillow 的滤镜来锐化图像。你可能还记得，摄影师会尝试拍摄对焦清晰或锐利的照片。当他们未能做到这一点时，图像就会模糊。有时你可以通过使用锐化技术让模糊的图像看起来更好。你也可以锐化一张已经对焦清晰的图像，使其看起来更佳。你应该在你的照片上尝试这两种方法，因为根据图像需要锐化的部分不同，其中一种方法可能效果更好。

如果你应用 `0.0` 的增强因子，你的图像将会变得模糊。如果你使用 `1.0`，你将得到原始图像的副本。`2.0` 的增强因子将产生一张锐化后的图像。

你将使用这张来自明尼苏达州北部的蜂鸟照片：

![](img/images----chp6----hummingbird.png)

图 6-10：蜂鸟

要了解如何使用锐度增强因子，请创建一个名为 `enhance_sharpness.py` 的新文件并添加以下代码：

```python
# enhance_sharpness.py

from PIL import Image
from PIL import ImageEnhance


def enhance_sharpness(image_path, enhance_factor, output_path):
    image = Image.open(image_path)
    enhancer = ImageEnhance.Sharpness(image)
    new_image = enhancer.enhance(enhance_factor)
    new_image.save(output_path)


if __name__ == "__main__":
    enhance_sharpness("hummingbird.jpg", 2.5,
                      "hummingbird_sharpened.jpg")
```

在这个示例中，你使用 `Sharpness()` 类来创建你的 `enhancer` 对象。然后你使用 `2.5` 的增强因子对蜂鸟图像应用锐化。你的作品结果如下所示：

![](img/images----chp6----hummingbird_sharpened.png)

图 6-11：增强因子为 2.5 锐化后的蜂鸟

再次强调，当涉及到锐化图像时，效果非常细微。你必须将两张图像并排放置才能真正看到差异。你可以尝试使用 `0.0` 的增强因子使其模糊，然后你可能会看到发生了什么。你应该在几张不同的图像上尝试这个，看看会发生什么！

### 使用 GUI 增强照片

在将结果保存到新文件之前，尝试不同的增强因子并查看它们的效果会很不错。你可以通过 GUI 来实现这一点。你将使用与前几章相同的基本代码。这段代码确实会将图像保存到一个临时位置，但 GUI 允许你在应用更改后将文件保存到你想要的位置。

这是 GUI 完成时的截图：

![](img/images----chp6----image_enhancer_gui.png)

图 6-12：图像增强器 GUI

你可以获取你在上一章创建的 GUI 代码，并修改它以与你的新增强器代码一起使用。继续创建一个名为 `image_enhancer_gui.py` 的新文件，并将该代码复制粘贴到其中。

现在让我们来讲解你需要更改的部分。第一步是更改你的导入：

```python
# image_enhancer_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from enhance_brightness import enhance_brightness
from enhance_color import enhance_color
from enhance_contrast import enhance_contrast
from enhance_sharpness import enhance_sharpness
from PIL import Image
```

你将用你的图像增强模块替换上一章的模块导入。

下一步是修改你的 `effects` 字典：

```python
effects = {
    "Normal": shutil.copy,
    "Brightness": enhance_brightness,
    "Color": enhance_color,
    "Contrast": enhance_contrast,
    "Sharpness": enhance_sharpness
    }
```

在这里，你更新字典以使用你在本章前面创建的新增强函数。

为了使你的代码更具模块化，你将效果的应用移动到一个名为 `apply_effect()` 的新函数中：

```python
def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file = values["-FILENAME-"]
    factor = values["-FACTOR-"]
    if image_file:
        if selected_effect == "Normal":
            effectsselected_effect
        else:
            effectsselected_effect

        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400, 400))
```

在这里，你传入了 `PySimpleGUI` 在其事件循环中使用的 `values` 和 `window` 字典。你提取当前选定的效果、加载的图像文件和当前的增强因子。然后你应用效果。这与你在前几章所做的类似，只是这次代码被封装在它自己的函数中。

你将进行的另一个重构是创建一个 `save_image()` 函数：

```python
def save_image(image_filename):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == image_filename:
        sg.popup_error(
            "You are not allowed to overwrite the original image!"
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

这将图像保存代码移动到它自己的函数中。除此之外，它与你上次看到的代码相同。



需要更改的最后一项在你的 `main()` 函数中。以下是第一部分：

```python
def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400, 400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILENAME-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image")
        ],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True,
                ),
            sg.Slider(range=(0, 5), default_value=2, resolution=0.1,
                      orientation="h", enable_events=True, key="-FACTOR-"),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Image Enhancer", layout, size=(500, 550))
```

`main()` 函数的这部分设置了你的用户界面。这里唯一的区别是你添加了一个新的 `Slider` 元素，你将用它来设置增强因子。

最后要查看的代码是你修改后的事件处理器：

```python
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-", "-FACTOR-"]:
            apply_effect(values, window)
        image_filename = values["-FILENAME-"]
        if event == "Save" and image_filename:
            save_image(image_filename)

    window.close()

if __name__ == "__main__":
    main()
```

事件处理器已经完全重构。它现在要么调用 `apply_effect()`，要么调用 `save_image()`，要么退出事件循环。

至此，你已经完成了所有的更改。以下是完整代码：

```python
# image_enhancer_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from enhance_brightness import enhance_brightness
from enhance_color import enhance_color
from enhance_contrast import enhance_contrast
from enhance_sharpness import enhance_sharpness
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Brightness": enhance_brightness,
    "Color": enhance_color,
    "Contrast": enhance_contrast,
    "Sharpness": enhance_sharpness
    }

def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file = values["-FILENAME-"]
    factor = values["-FACTOR-"]
    if os.path.exists(image_file):
        if selected_effect == "Normal":
            effectsselected_effect
        else:
            effectsselected_effect

        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400, 400))


def save_image(image_filename):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == image_filename:
        sg.popup_error(
            "You are not allowed to overwrite the original image!"
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")


def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400, 400))],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILENAME-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image")
        ],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True,
                ),
            sg.Slider(range=(0, 5), default_value=2, resolution=0.1,
                      orientation="h", enable_events=True, key="-FACTOR-"),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Image Enhancer", layout, size=(500, 550))

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-EFFECTS-", "-FACTOR-"]:
            apply_effect(values, window)
        image_filename = values["-FILENAME-"]
        if event == "Save" and image_filename:
            save_image(image_filename)

    window.close()


if __name__ == "__main__":
    main()
```

现在就试试这个应用程序吧。你会发现它运行良好，尽管在处理增强效果时会有轻微的延迟。你将在后面的章节中学习如何使用线程来解决这个问题。不过现在，你可以使用这个应用程序来尝试不同的增强因子。请注意，增强因子是累积的。因此，如果你更改了增强因子和选择，它将应用于当前显示的图像。

如果你想将其应用于原始图像，你需要在更改组合框选择之前选择“Normal”。

### 总结

Pillow 在其 `ImageEnhance` 模块中提供了一些不错的基础图像增强工具。你学习了如何使用该模块来完成以下操作：

*   调整色彩平衡

*   调整图像对比度

*   调整图像亮度

*   调整图像锐度

你可以运用本章学到的知识，创建自己的照片增强工具。尝试使用 `ImageEnhance` 中的类，看看你能否改善一些照片！

## 第 7 章 - 图像合成

有时你会想要将两张图像组合在一起。例如，你可能想将前后照片放在一起进行比较。或者你可能想用你公司的徽标给图像添加水印。这有时被称为将两张图像**合成**在一起。

Pillow 包提供了几种不同的方式来组合图像。你将在以下部分学习如何使用 `Image` 模块的 `paste()`、`blend()` 和 `composite()` 方法：

*   粘贴图像

*   平铺图像

*   连接图像

*   给图像添加水印

*   混合图像

*   合成图像

*   创建水印图形用户界面

这些部分将教你如何有效地使用 Pillow 来组合图像。让我们从学习如何使用多功能的 `paste()` 方法开始吧！

### 粘贴图像

Pillow 包提供了名为 `copy()` 和 `paste()` 的方法。这些方法用于复制和粘贴 `Image` 对象。它们不使用你计算机的剪贴板。这意味着，如果你调用 Pillow 的 `copy()` 方法，你无法将其粘贴到另一个程序（如 Microsoft Word）中，因为 Pillow 不会将对象复制到你计算机的剪贴板中。

`copy()` 方法用于当你希望将内容粘贴到图像中但仍保留原始图像时。`paste()` 方法会将另一张图像粘贴到调用 `paste()` 的 `Image` 对象中。`paste()` 方法接受三个参数：

*   `im` - `Image` 对象

*   `box` - 一个 2 元组，表示左上角坐标；或一个 4 元组，定义左、上、右、下像素坐标；或 `None`。

*   `mask` - 如果提供了遮罩，`paste()` 将仅更新遮罩指示的区域。

现在你已经准备好学习如何使用 `paste()` 了。在这个例子中，你将重用上一章的这张蜂鸟照片：

![](img/images----chp7----hummingbird.png)

图 7-1：蜂鸟



打开你的代码编辑器，创建一个名为 `image_paste.py` 的新文件，并将以下代码添加到其中：

```python
# image_paste.py

from PIL import Image


def paste_demo(image_path, output_path, crop_coords):
    image = Image.open(image_path)
    cropped_image = image.crop(crop_coords)
    image.paste(cropped_image, (0, 0))
    image.save(output_path)


if __name__ == "__main__":
    coords = (125, 712, 642, 963)
    paste_demo("hummingbird.jpg", "hummingbird_pasted.jpg", coords)
```

在这段代码中，你接收一个 `image_path`、一个 `output_path` 和一个名为 `coords` 的框元组。最后一个参数告诉 Pillow 要裁剪图像的哪个部分，在本例中就是蜂鸟本身。一旦你打开图像并裁剪出其中一部分，你就使用 `paste()` 方法将裁剪的部分粘贴回原始图像的 `(0, 0)` 位置，即左上角。请注意，`crop()` 方法返回的是裁剪后的新图像，而 `paste` 只影响内存中的图像，不影响磁盘上的图像——这就是为什么你必须显式地保存图像。

当你运行这段代码时，你会得到如下结果：

![](img/images----chp7----hummingbird_paste.png)

图 7-2：带有粘贴副本的蜂鸟图像

这是一个巧妙的技巧，但你可以用 `paste()` 做更多事情。让我们看看如何用它来创建一个平铺图像！

### 平铺图像

你可以使用 `Image` 模块的 `paste()` 方法来创建图像的“平铺”版本。平铺是指你取一张图像并将其在图像上重复多次。在这个例子中，你将继续使用上一节中的蜂鸟图像。

要了解这是如何工作的，创建一个名为 `image_tiling.py` 的新文件，并添加以下代码：

```python
# image_tiling.py

from PIL import Image


def image_tiling(image_path, output_path, crop_coords):
    image = Image.open(image_path)
    width, height = image.size
    new_image = Image.new('RGB', (width, height))

    cropped_image = image.crop(crop_coords)
    cropped_width, cropped_height = cropped_image.size

    for left_pos in range(0, width, cropped_width):
        for top_pos in range(0, height, cropped_height):
            new_image.paste(cropped_image, (left_pos, top_pos))
    new_image.save(output_path)


if __name__ == "__main__":
    coords = (125, 712, 642, 963)
    image_tiling("hummingbird.jpg", "hummingbird_tiled.jpg", coords)
```

在这里，你像上一个例子一样裁剪图像。但你也使用 `size` 属性获取了原始图像的尺寸。然后你使用嵌套循环遍历图像的宽度和高度。在循环时，你使用裁剪后图像的尺寸信息来从左到右、从上到下移动，以防止平铺重叠。这段代码应该做的是将裁剪后的图像作为平铺块复制并粘贴到原始图像的整个区域，然后以不同的名称保存，这样你就不会覆盖原始图像。

当你运行这段代码时，你会得到这张图像作为结果：

![](img/images----chp7----hummingbird_tiled.png)

图 7-3：蜂鸟平铺图像

现在你有了一张平铺的蜂鸟图像！稍加练习，你就可以利用这些知识创建自己的平铺图像。让我们继续学习一个类似的主题：拼接图像！

#### 拼接图像

Pillow 还允许你将两张图像组合或拼接成一张。你可以通过垂直或水平拼接来实现。如果两张图像大小相同，效果最好。当它们大小不同时，你需要执行以下操作之一：

*   裁剪一张图像以匹配

*   调整图像大小以匹配

*   通过添加边距来弥补差异

拼接两张图像最简单的方法是它们大小相同。在这个例子中，你将使用两张在俄勒冈州银瀑布拍摄的不同图像。

你将通过创建一个名为 `concatenating_images.py` 的新文件并添加以下代码来了解拼接的工作原理：

```python
# concatenating_images.py

from PIL import Image


def concatenate_vertically(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    height = image_one.height + image_two.height
    new_image = Image.new("RGB", (image_one.width, height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (0, image_one.height))

    new_image.save(output_image_path)


def concatenate_horizontally(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    width = image_one.width + image_two.width
    new_image = Image.new("RGB", (width, image_one.height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (image_one.width, 0))

    new_image.save(output_image_path)


if __name__ == "__main__":
    concatenate_horizontally("silver_falls.jpg",
                             "silver_falls2.jpg",
                             "silver_h_combined.jpg")
```

在这个例子中，你创建了两个函数：

*   `concatenate_vertically()` - 用于从上到下拼接两张图像

*   `concatenate_horizontally()` - 用于从左到右拼接两张图像

这两个函数中的代码非常相似，但值得单独讲解，因为差异比较微妙。以下是你将要学习的第一个函数：

```python
# concatenating_images.py

from PIL import Image


def concatenate_vertically(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    height = image_one.height + image_two.height
    new_image = Image.new("RGB", (image_one.width, height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (0, image_one.height))

    new_image.save(output_image_path)
```

在这里，你打开两张图像。因为你是垂直堆叠图像，所以需要计算总高度。然后你可以使用 `Image` 模块的 `new()` 函数创建一个具有该组合高度但宽度不变的新图像。接下来，你将两张图像粘贴到新的图像对象上。第一张粘贴在位置 `0, 0`。第二张粘贴在 0 位置，但基于第一张图像的高度进行偏移。

当你使用提供的图像运行此函数时，你会得到一张这样的图像：

![](img/images----chp7----falls_v.png)

图 7-4：银瀑布垂直拼接

这是一张漂亮的高瀑布图像！现在你可以将注意力转向另一个函数：

```python
def concatenate_horizontally(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    width = image_one.width + image_two.width
    new_image = Image.new("RGB", (width, image_one.height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (image_one.width, 0))

    new_image.save(output_image_path)
```

这个函数的工作方式与第一个函数非常相似。这里最大的区别是，你不是计算总高度，而是计算总宽度。由于图像大小相同，高度应该是一致的。

然后当你粘贴两张图像时，你需要确保粘贴的第二张图像从第一张图像结束的地方开始。你通过使用第一张图像的宽度作为位置元组中的第一个项目来实现这一点。当你运行这段代码时，你将得到以下输出：



![](img/images----chp7----falls_h.png)

图 7-5：银色瀑布水平拼接

可以通过添加快速检查来改进这些函数，以验证图像是否具有相同的尺寸。如果尺寸不同，函数可以引发异常或提前返回。

现在你可能想知道如何拼接尺寸不同的图像。你可以使用蜂鸟照片和其中一张瀑布照片作为示例，因为这两张照片尺寸不同。请创建一个名为 `concatenating_mismatched_images.py` 的新文件，并添加以下代码，看看如何实现：

```python
# concatenating_mismatched_images.py

from PIL import Image


def concatenate_vertically(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    height = image_one.height + image_two.height
    width = min(image_one.width, image_two.width)
    new_image = Image.new("RGB", (width, height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (0, image_one.height))

    new_image.save(output_image_path)


def concatenate_horizontally(
        first_image_path, second_image_path, output_image_path,
    ):
    image_one = Image.open(first_image_path)
    image_two = Image.open(second_image_path)
    width = image_one.width + image_two.width
    height = min(image_one.height, image_two.height)
    new_image = Image.new("RGB", (width, height))

    new_image.paste(image_one, (0, 0))
    new_image.paste(image_two, (image_one.width, 0))

    new_image.save(output_image_path)


if __name__ == "__main__":
    concatenate_horizontally(
            "hummingbird.jpg", "silver_falls2.jpg", "h_combined.jpg",
            )
    concatenate_vertically(
            "hummingbird.jpg", "silver_falls2.jpg", "v_combined.jpg",
            )
```

在这段代码中，你在每个函数中添加了一行新代码，选择宽度或高度的最小值。然后在创建新图像时使用它。这样做的效果是有效地裁剪较大的图像以适应较小的图像，然后根据你运行的函数对齐到顶部或左边缘。

以下是运行水平拼接代码的结果：

![](img/images----chp7----hummingbird_falls.png)

图 7-6：蜂鸟与银色瀑布水平拼接

你可以看到瀑布被裁剪以适应蜂鸟照片。尝试运行垂直拼接代码，看看你最终会得到什么！

现在让我们了解如何使用 Pillow 为照片添加水印！

### 为图像添加水印

水印是对你知识产权的所有权标记。你通常会在照片和视频上看到水印。这是一种对用户干扰不大的数字版权管理（DRM）类型。Pillow 提供了几种不同的方式来为图像添加水印。你可以在图像上绘制文本，也可以使用 `paste()` 方法。你将在**第 8 章**学习如何绘制文本。这里你将专注于 `paste()` 方法。

你将使用以下标志为蜂鸟图像添加水印：

![](img/images----chp7----logo.png)

图 7-7：Mouse Vs Python 标志

现在你有了要使用的标志，请创建一个新文件并将其命名为 `watermark.py`。然后添加以下代码：

```python
# watermark.py

from PIL import Image


def watermark(
        input_image_path, output_image_path,
        watermark_image_path, position,
    ):
    base_image = Image.open(input_image_path)
    watermark_image = Image.open(watermark_image_path)
    # add watermark to your image
    base_image.paste(watermark_image, position)
    base_image.save(output_image_path)


if __name__ == "__main__":
    watermark("hummingbird.jpg", "hummingbird_watermarked.jpg",
              "logo.png", position=(0, 0))
```

这段代码有一个 `watermark()` 函数，它接受以下参数：

*   `input_image_path` - 你想要添加水印的文件

*   `output_image_path` - 应用水印后保存的文件

*   `watermark_image_path` - 水印图像文件路径

*   `position` - 放置水印的位置

你这里的代码与之前使用的其他 `paste()` 代码非常相似。但这次，你不是创建一个新图像。你打开输入图像文件，然后将水印图像文件粘贴到其中。然后将图像保存到新位置。

结果如下所示：

![](img/images----chp7----watermark.png)

图 7-8：带水印的蜂鸟

哎呀！这看起来不对！粘贴的图像没有考虑透明度。所以你得到的不只是水印，还有水印及其背景。幸运的是，Pillow 支持蒙版的概念。蒙版是一种控制你粘贴图像透明度的方法。

创建一个名为 `watermark_transparent.py` 的新文件，并将你的代码复制到其中。然后按如下方式更新代码：

```python
# watermark_transparent.py

from PIL import Image


def watermark_with_transparency(
        input_image_path, output_image_path, 
        watermark_image_path, position,
    ):
    base_image = Image.open(input_image_path)
    watermark = Image.open(watermark_image_path)
    width, height = base_image.size
    transparent = Image.new("RGB", (width, height), (0, 0, 0, 0))
    transparent.paste(base_image, (0, 0))
    transparent.paste(watermark, position, mask=watermark)
    transparent.save(output_image_path)


if __name__ == "__main__":
    watermark_with_transparency(
        "hummingbird.jpg", "hummingbird_watermarked2.jpg", "logo.png",
        position=(0, 0),
        )
```

这里的关键更新是你提取了要添加水印的图像的尺寸。然后使用该信息创建一个相同尺寸的新图像。接下来，将输入图像粘贴到其上。然后将水印图像粘贴上去，并将 `mask` 参数也设置为水印图像对象。最后，将结果保存到磁盘。

水印图像需要采用支持透明度的文件格式，例如 **PNG**。如果你不使用这种格式，可能会收到 Pillow 的错误。

当你运行此版本的代码时，你的输出图像将如下所示：

![](img/images----chp7----watermark_transparency.png)

图 7-9：使用透明度的带水印蜂鸟

这样好多了！水印的背景已被遮罩，水印已正确应用。现在让我们了解 Pillow 的 `composite()` 是如何工作的！

### 合成图像

根据 Pillow 的定义，合成图像是“使用透明度蒙版混合图像”。你可以查看下面 `composite()` 的文档字符串：

```python
def composite(image1, image2, mask):
    """
    Create composite image by blending images using a transparency mask.

    :param image1: The first image.
    :param image2: The second image.  Must have the same mode and
       size as the first image.
    :param mask: A mask image.  This image can have mode
       "1", "L", or "RGBA", and must have the same size as the
       other two images.
    """
    image = image2.copy()
    image.paste(image1, None, mask)
    return image
```

这听起来可能很熟悉。你不是在水印部分刚刚做过这个吗？如果你看上面的代码，你可以看到 `composite()` 几乎与你在水印部分所做的完全相同，但有一个重要区别：`composite()` 要求图像具有相同的模式和尺寸，并且你还必须使用蒙版。如果你想了解 Pillow 支持的模式，请参阅 [Pillow 手册](https://pillow.readthedocs.io/en/stable/handbook/concepts.html#modes)。



换句话说，使用`paste()`比使用`composite()`更灵活。为了正确理解其工作原理，你需要几张图片。你将重用上一章中 Pilot Knob 的照片：

![](img/images----chp7----pilot_knob.png)

图 7-10：Pilot Knob

你还将使用另一章中的这张蚱蜢照片：

![](img/images----chp7----grasshopper.png)

图 7-11：蚱蜢

现在，你应该创建一个名为`composite_images.py`的文件，并输入以下内容：

```python
# composite_images.py

from PIL import Image


def composite_image(input_image_path, input_image_path_2, output_path):
    image1 = Image.open(input_image_path)
    image2 = Image.open(input_image_path_2).resize(image1.size)
    mask = Image.new("L", image1.size, 120)
    composited_images = Image.composite(image1, image2, mask)
    composited_images.save(output_path)


if __name__ == "__main__":
    composite_image("pilot_knob.jpg", "grasshopper.jpg", "composited.jpg")
```

为了确保两张图片尺寸完全相同，你使用`resize()`方法将第二张图片调整为与第一张相同的大小。接下来，你创建一个蒙版。你可以像在水印部分那样使用第二张图片作为蒙版，但这里更侧重于将两张照片混合在一起，而不是添加水印。因此，你可以创建一个`L`模式的新图像，即 8 位像素。你将颜色设置为 120。

最后，你创建合成图像。运行此代码后，你将得到以下结果：

![](img/images----chp7----composited.png)

图 7-12：合成图像

你可以将颜色设置为 0-255 之间的任意值。尝试在代码中使用不同的值，然后重新运行，看看它如何改变合成结果。

现在，是时候继续学习将图像混合在一起的艺术了。

### 混合图像

Pillow 支持将两张照片混合在一起。根据`blend()`的文档字符串，这意味着：

```python
def blend(im1, im2, alpha):
    """
    Creates a new image by interpolating between two input images, using
    a constant alpha.::

        out = image1 * (1.0 - alpha) + image2 * alpha

    :param im1: The first image.
    :param im2: The second image.  Must have the same mode and size as
       the first image.
    :param alpha: The interpolation alpha factor.  If alpha is 0.0, a
       copy of the first image is returned. If alpha is 1.0, a copy of
       the second image is returned. There are no restrictions on the
       alpha value. If necessary, the result is clipped to fit into
       the allowed output range.
    :returns: An :py:class:`~PIL.Image.Image` object.
    """
```

这里有几个关键点。首先，`blend()`方法一次处理两张图像。其次，这两张图像必须具有相同的模式和大小。

混合图像的第一步是找到两张大小相同的图像。在这个例子中，你将使用的第一张图像是天空的照片：

![](img/images----chp7----skyline.png)

图 7-13：天际线

第二张图像将是这个骨螺壳：

![](img/images----chp7----shell.png)

图 7-14：骨螺壳

下一步是编写一些代码。创建一个名为`blend_images.py`的新文件，并添加以下代码：

```python
# blend_images.py

from PIL import Image


def blend(input_image_path, input_image_path_2, output_path, alpha):
    image1 = Image.open(input_image_path).convert("RGBA")
    image2 = Image.open(input_image_path_2).convert("RGBA")
    if image1.size != image2.size:
        print("ERROR: Images are not the same size!")
        return
    blended_image = Image.blend(image1, image2, alpha)
    blended_image.save(output_path)

if __name__ == "__main__":
    blend("skyline.png", "shell.png", "blended.png", alpha=0.2)
```

首先需要注意的是，你正在检查以验证两张图像的尺寸是否相同。这可以改进，以同时检查模式是否相同。然后，你使用图像和要应用的 alpha 值调用`blend()`。

运行此代码后，你的输出图像将如下所示：

![](img/images----chp7----blended.png)

图 7-15：以 0.2 的 Alpha 值混合两张图像

尝试将 alpha 值更改为`0.4`并重新运行代码。如果你这样做，你会看到贝壳变得不那么透明：

![](img/images----chp7----blended2.png)

图 7-16：以 0.4 的 Alpha 值混合两张图像

这非常棒！继续尝试一些其他的 alpha 值，看看它们如何影响这个例子，或者用你自己的一些图像试试这段代码！现在，让我们看看如何创建一个图形用户界面，让你的用户能够为他们的图像添加水印！

### 创建水印 GUI

如果你能将水印精确地放置在图像上你想要的位置，那不是很好吗？在本节中，你将创建一个图形用户界面，让你指定水印的位置。你将通过输入水印应放置的 X 和 Y 位置来实现。然后，你可以将水印应用到图像上，并查看它在图像上的位置。

完成后，你的 GUI 将如下所示：

![](img/images----chp7----watermark_gui.png)

图 7-17：水印 GUI

首先，你需要创建一个名为`watermark_gui.py`的文件。接下来，你必须添加以下代码：




# watermark_gui.py

```python
import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from PIL import Image
from watermark_transparent import watermark_with_transparency

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name
```

这是一大段代码！为了帮助你理清它，我们将分小块来讲解这段代码。

以下是开头的几行：

```python
import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from PIL import Image, ImageTk
from watermark_transparent import watermark_with_transparency

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name
```

这里你导入了所需的各种模块。请确保你导入的是 `watermark_transparent` 模块，而不是 `watermark` 模块。你希望你的 Logo 能以透明方式粘贴。否则，正如你在水印部分所看到的，你的 Logo 周围会出现一个黑色方框。

下一行将被 `FileBrowse` 元素使用，该元素用于打开文件对话框，以便用户选择文件。你将文件类型默认设置为 JPG，但也允许用户根据需要切换到“所有文件”。你可以更新它，使其只能加载 Pillow 支持的图像类型，但为了简洁起见，本示例仅显示这两个选项。

最后，你创建了一个 `tmp_file`，用于在应用水印后保存中间图像。

你首先需要查看的函数是 `convert_image()`：

```python
def convert_image(image_path):
    image = Image.open(image_path)
    image.thumbnail((400, 400))
    bio = io.BytesIO()
    image.save(bio, format="PNG")
    return bio.getvalue()
```

这个函数接收一个图像路径。它将图像大小调整为最大 400 x 400 像素，同时保持图像的宽高比。最后一行将 Pillow 的 `Image` 对象转换为 PySimpleGUI 可以显示的内容。

接下来，你将学习如何在 `create_row()` 中创建一行元素：

```python
def create_row(label, key, file_types, save=False):
    if save:
        return [
            sg.Text(label),
            sg.Input(size=(25, 1), key=key),
            sg.FileSaveAs(file_types=file_types),
            ]
    else:
        return [
            sg.Text(label),
            sg.Input(size=(25, 1), key=key),
            sg.FileBrowse(file_types=file_types),
            ]
```

这里你创建了一个包含三个 PySimpleGUI 元素的 Python 列表。它们构成了一行。如果你回到本节开头查看你正在制作的 GUI 截图，你会看到你需要三行非常相似的元素。它们都有一个标签（`sg.Text`）、一个文本输入框（`sg.Input`）和一个浏览按钮（`sg.FileBrowse`）。你的 `create_row()` 函数就是用来创建这些行的！

最后一行有一个“另存为”按钮。如果你将 `save` 设置为 `True`，这个函数也会为你处理这个。

现在是时候了解如何在你的 GUI 中应用水印了：

```python
def apply_watermark(original_image, values, position, window):
    watermark_with_transparency(
            original_image, tmp_file, values["-WATERMARK-"], position,
            )
    photo_img = convert_image(tmp_file)
    window["-IMAGE-"].update(data=photo_img, size=(400,400))
```




这就是你调用从本章前面编写的水印代码中导入的 `watermark_with_transparency()` 函数的地方。`values` 参数是一个字典，包含了你需要传递给水印代码的文件路径。`window` 参数是一个字典，包含了你 GUI 中的所有元素。你在这里使用它来更新 `Image` 元素，以便在应用水印后可以看到效果。

接下来要讲解的函数是 `check_for_errors()`：

```python
def check_for_errors(values):
    if not values["-FILENAME-"]:
        sg.Popup("Error", "Image file not loaded!")
        return True
    if not values["-WATERMARK-"]:
        sg.Popup("Error", "Watermark file not loaded!")
        return True
    if not values["-WATERMARK-X-"] or not values["-WATERMARK-Y-"]:
        sg.Popup("Error", "Watermark position not set completely")
        return True
    return False
```

这个函数的目的是检查一些错误条件，并在发生这些条件之一时向用户显示错误。此函数验证你 GUI 中的所有元素是否都包含数据，因为它们都是成功应用水印所必需的。如果其中任何一项为空，它将向用户显示一条消息。

你需要查看的下一个函数是 `save()` 函数：

```python
def save_image(values):
    save_filename = sg.popup_get_file(
            "File", file_types=file_types, save_as=True, no_window=True,
            )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
                "You are not allowed to overwrite the original image!",
                )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

这个函数让你询问用户将水印图像保存到何处。它还防止用户尝试覆盖原始图像。

最后一个要学习的函数是你的 `main()` 函数：

```python
def main():
    original_image = None
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        create_row("Image File:", "-FILENAME-", file_types),
        create_row("Watermark File:", "-WATERMARK-",
                   [("PNG (*.png)", "*.png")]),
        [sg.Button("Load Image")],
        [
            sg.Text("Watermark Position"),
            sg.Text("X:"),
            sg.Input("0", size=(5, 1), enable_events=True,
                     key="-WATERMARK-X-"),
            sg.Text("Y:"),
            sg.Input("0", size=(5, 1), enable_events=True,
                     key="-WATERMARK-Y-"),
        ],
        [
            sg.Button("Apply Watermark", enable_events=True),
            sg.Button("Save Image", enable_events=True),
        ],
        ]

    window = sg.Window("Watermark GUI", layout, size=(450, 500))
```

这是你程序的核心部分。上面的代码是 `main()` 函数的前半部分。这段代码创建了你的用户界面。它添加了 `Image()` 控件，用于向用户显示图像。它还使用 `create_row()` 函数创建了三行小部件。它还添加了第四行，用于定位水印。在用户界面的底部，你添加了一个“应用水印”按钮。

最后，你将所有元素添加到 `Window()` 中，它将布局你的用户界面并将其显示给用户。

最后一段代码是事件循环：

```python
    while True:
        event, values = window.read()

        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        
        watermark_x = values["-WATERMARK-X-"]
        watermark_y = values["-WATERMARK-Y-"]

        if event == "Load Image":
            filename = values["-FILENAME-"]
            if os.path.exists(filename):
                photo_img = convert_image(filename)
                window["-IMAGE-"].update(data=photo_img, size=(400,400))
                original_image = filename
                shutil.copy(original_image, tmp_file)
        if event in ["-WATERMARK-X-", "-WATERMARK-Y-"]:
            # filter watermark position to integers
            if watermark_x and watermark_y:
                if not watermark_x[-1].isdigit():
                    window["-WATERMARK-X-"].update(watermark_x[:-1])
                if not watermark_y[-1].isdigit():
                    window["-WATERMARK-Y-"].update(watermark_y[:-1])
        if event == "Apply Watermark":
            if check_for_errors(values):
                continue
            position = (int(watermark_x), int(watermark_y))
            apply_watermark(original_image, values, position, window)
        if event == "Save Image" and values["-FILENAME-"]:
            save_image(values)

    window.close()


if __name__ == "__main__":
    main()
```

这里你运行一个无限循环来检查用户事件。如果用户点击一个按钮，你将检查点击了哪个按钮并相应地采取行动。如果用户打开你想要应用水印的图像，那么你的事件将等于“file”，你将运行 `convert_image()` 函数将图像转换为 PySimpleGUI 可以显示的内容。

如果事件是“watermark-x”或“watermark-y”，那么你将运行一个过滤器以确保用户只输入整数。

接下来你检查事件是否等于“apply”。如果是，那么你检查错误。如果没有错误，那么你将水印应用于图像并更新显示，以便用户可以看到水印应用的位置。

最后一个条件语句用于保存水印，仅在用户按下“保存”按钮且已加载图像时触发。

现在你有了一个功能齐全的应用程序，可以用来为图像添加水印！

### 总结

在本章中，你学习了如何以几种不同的方式组合照片。具体来说，你学习了以下主题：

*   粘贴图像

*   平铺图像

*   拼接图像

*   为图像添加水印

*   混合图像

*   合成图像

*   创建水印 GUI

学习如何有效地使用 `paste()`、`blend()` 和 `composite()` 可以让你创建非常有趣的图像组合。你应该尝试在你自己的照片上使用本章学到的知识，看看你能创作出什么。你也可以尝试创建一个 GUI，让你混合或合成几张图像，而不仅仅是为图像添加水印。

## 第 8 章 - 绘制形状

Pillow 提供了一个名为 `ImageDraw` 的绘图模块，你可以用它在 `Image` 对象上创建简单的二维图形。根据 Pillow 的文档，“你可以使用此模块创建新图像、注释或修饰现有图像，以及为网络使用动态生成图形。”

如果你需要比 Pillow 包含的更高级的绘图功能，你可以获取一个名为 `aggdraw` 的单独包。

在本章中，你将专注于 Pillow 自带的功能。具体来说，你将学习以下内容：

*   常用参数

*   绘制线条

*   绘制弧线

*   绘制弦

*   绘制椭圆

*   绘制扇形

*   绘制多边形

*   绘制矩形

*   创建绘图 GUI

使用 Pillow 绘图时，它使用与你之前使用 Pillow 其他部分相同的坐标系。例如，左上角仍然是 (0,0)。如果你在图像边界之外绘制，这些像素将被丢弃。



如果你想指定颜色，可以使用一系列数字或元组，就像使用 `PIL.Image.new()` 时一样。对于 "1"、"L" 和 "I" 模式的图像，使用整数。对于 "RGB" 模式的图像，使用包含整数值的三元组。你也可以使用 Pillow 支持的颜色名称，这些在第 2 章中已经介绍过。

### 通用参数

当你开始使用各种绘图方法时，你会发现它们共享许多通用参数。与其在每个章节都解释相同的参数，不如让我们提前了解它们！

#### xy

大多数绘图方法都有一个 `xy` 参数，用于设置绘制图形的矩形区域。这可以通过以下两种方式定义：

*   ((左上角 x, 左上角 y), (右下角 x, 右下角 y)) 或简写为 ((x1, y1), (x2, y2))

*   一个包含 (x1, y1, x2, y2) 的边界框元组

当绘制直线、多边形或点时，可以通过以下任一方式指定多个坐标：

*   `(x1, y1, x2, y2, x3, y3...)`

*   `((x1, y1), (x2, y2), (x3, y3)...)`

`line()` 方法将绘制一条直线，连接每个点。`polygon()` 将绘制一个多边形，其中每个点都被连接起来。最后，`point()` 将在每个点处绘制一个 1 像素的点。

#### fill

参数 `fill` 用于设置填充形状的颜色。设置 `fill` 的方式取决于图像的模式：

*   `RGB`：使用 (R, G, B) 或颜色名称设置每个颜色值（0-255）

*   `L`（灰度）：设置一个整数值（0-255）

默认值为 `None`，即不填充。

#### outline

`outline` 设置绘图的边框颜色。其规范与用于 `fill` 的规范相同。

默认值为 `None`，表示没有边框。

现在你已经了解了通用参数，可以继续学习如何开始绘图了！

### 绘制直线

你将学习的第一种绘图类型是如何在 Pillow 中绘制直线。所有形状都是由直线组成的。在 Pillow 中，直线是通过告诉 Pillow 起点和终点坐标来绘制的。或者，你可以传入一系列 XY 坐标，Pillow 将绘制连接这些点的直线。

以下是 `line()` 方法的定义：

```
def line(self, xy, fill=None, width=0, joint=None):
    """Draw a line, or a connected sequence of line segments."""
```

你可以看到它接受几个不同的参数。你在上一节已经了解了其中一些参数的含义。`width` 参数用于控制线条的宽度。

在学习如何使用 `joint` 之前，你应该先学习如何在不使用它的情况下绘制直线。但首先，你需要一张图像来绘制。你将使用这张麦迪逊县桥梁的图片：

![](img/images----chp8----bridge.png)

图 8-1：麦迪逊县桥梁

现在，打开你的 Python 编辑器，创建一个名为 `draw_line.py` 的新文件，并添加以下代码：

```
# draw_line.py

import random
from PIL import Image, ImageDraw


def line(image_path, output_path):
    image = Image.open(image_path)
    draw = ImageDraw.Draw(image)
    colors = ["red", "green", "blue", "yellow", "purple", "orange"]

    for i in range(0, 100, 20):
        draw.line((i, 0) + image.size, width=5, 
                  fill=random.choice(colors))

    image.save(output_path)

if __name__ == "__main__":
    line("madison_county_bridge_2.jpg", "lines.jpg")
```

这里你用 Pillow 打开图像，然后将 `Image` 对象传递给 `ImageDraw.Draw()`，它返回一个 `ImageDraw` 对象。现在你可以在图像上绘制直线了。在这个例子中，你使用一个 `for` 循环在图像上绘制五条直线。第一条线在第一次循环中从 (0,0) 开始。然后 X 位置在每次迭代中变化。终点是图像的尺寸，即右下角。

你使用 `random` 模块从颜色列表中随机选择一种颜色。当你运行这段代码时，输出将类似于：

![](img/images----chp8----lines.png)

图 8-2：带有直线的麦迪逊县桥梁

**注意：你可能会在绘图周围看到一些伪影。你可以尝试通过保存为不同的图像格式（如 PNG）来解决这个问题。**

现在你可以尝试创建一系列点并以这种方式绘制直线。创建一个名为 `draw_jointed_line.py` 的新文件，并将以下代码放入文件中：

```
# draw_jointed_line.py

from PIL import Image, ImageDraw


def line(output_path):
    image = Image.new("RGB", (400, 400), "red")
    points = [(100, 100), (150, 200), (200, 50), (400, 400)]
    draw = ImageDraw.Draw(image)
    draw.line(points, width=15, fill="green", joint="curve")
    image.save(output_path)

if __name__ == "__main__":
    line("jointed_lines.jpg")
```

这次你使用 Pillow 创建一个图像，而不是在你自己的图像上绘制。然后你创建一个点列表。为了使线条连接看起来更美观，你可以将 `joint` 参数设置为 "curve"。如果你查看 `line()` 方法的源代码，你会发现除了 `None` 之外，"curve" 是唯一有效的值。这在未来版本的 Pillow 中可能会改变。

当你运行这段代码时，你的图像将如下所示：

![](img/images----chp8----jointed_lines.png)

图 8-3：连接线

现在尝试从代码中移除 `joint` 参数并重新运行示例。你的输出现在将如下所示：

![](img/images----chp8----lines_without_curves.png)

图 8-4：未设置 Joint 的直线

通过将 `joint` 设置为 "curve"，输出将稍微更赏心悦目。

现在你准备好学习如何用 Pillow 绘制弧线了！

### 绘制弧线

弧线是一条曲线。你也可以用 Pillow 绘制弧线。以下是 `arc()` 方法的规范：

```
def arc(self, xy, start, end, fill=None, width=1):
    """Draw an arc."""
```

提醒一下，`xy` 描述了弧线将被绘制在其中的边界框，弧线本身将是恰好适合该框的圆/椭圆的一部分。`start` 参数定义起始角度（以度为单位），从圆心开始，`0` 表示水平向右，`180` 表示水平向左。`end` 参数（也以度为单位）告诉 Pillow 结束角度是多少。另外两个参数是已经介绍过的。

为了了解如何绘制弧线，创建一个名为 `draw_arc.py` 的新文件，并添加以下代码：

```
# draw_arc.py

from PIL import Image, ImageDraw


def arc(output_path):
    image = Image.new("RGB", (400, 400), "white")
    draw = ImageDraw.Draw(image)
    draw.arc((25, 50, 175, 200), start=30, end=250, fill="green")

    draw.arc((100, 150, 275, 300), start=20, end=100, width=5, 
             fill="yellow")

    image.save(output_path)

if __name__ == "__main__":
    arc("arc.jpg")
```

在这段代码中，你创建了一个白色背景的新图像。然后你创建了你的 `Draw` 对象。接下来，你创建了两个不同的弧线。第一个弧线将用绿色填充。第二个弧线将用黄色填充，但其线宽为 5。当你绘制弧线时，`fill` 指的是弧线的线条颜色。你并不是在填充弧线本身。

当你运行这段代码时，你的输出图像将如下所示：

![](img/images----chp8----arc.png)

图 8-5：绘制弧线

尝试更改一些参数并重新运行代码，看看如何自己更改弧线。

现在让我们继续学习如何绘制弦！

### 绘制弦

Pillow 也支持弦的概念。弦与弧线相同，只是端点用一条直线连接。

以下是 `chord()` 方法的定义：

```
def chord(self, xy, start, end, fill=None, outline=None, width=1):
    """Draw a chord."""
```



这里的唯一区别在于，你还可以添加一个`outline`（轮廓）颜色。这个颜色的指定方式与指定`fill`（填充）颜色的方式相同。

创建一个新文件，命名为`draw_chord.py`。然后添加以下代码，这样你就能看到如何自己绘制弦了：

```
# draw_chord.py

from PIL import Image, ImageDraw


def chord(output_path):
    image = Image.new("RGB", (400, 400), "green")
    draw = ImageDraw.Draw(image)
    draw.chord((25, 50, 175, 200), start=30, end=250, fill="red")

    draw.chord((100, 150, 275, 300), start=20, end=100, width=5,
                fill="yellow", outline="blue")

    image.save(output_path)

if __name__ == "__main__":
    chord("chord.jpg")
```

这个示例将在绿色图像上绘制两个弦。第一个弦填充为红色。第二个弦填充为黄色，但轮廓为蓝色。蓝色轮廓的宽度为 5。

当你运行这段代码时，你将创建以下图像：

![](img/images----chp8----chord.png)

图 8-6：绘制弦

看起来相当不错。继续尝试这个示例吧。稍加练习，你很快就能掌握使用 Pillow 绘制弦的技巧。

现在让我们继续学习绘制椭圆！

### 绘制椭圆

在 Pillow 中，椭圆或卵形是通过给定一个边界框（`xy`）来绘制的。你在前面的章节中已经多次见过这个参数。

以下是`ellipse()`方法的定义：

```
def ellipse(self, xy, fill=None, outline=None, width=1):
    """Draw an ellipse."""
```

`ellipse()`方法允许你用颜色填充它，添加彩色边框（`outline`），并更改该边框的`width`（宽度）。

要了解如何创建`ellipse()`，请创建一个名为`draw_ellipse.py`的新文件，并添加以下代码：

```
# draw_ellipse.py

from PIL import Image, ImageDraw


def ellipse(output_path):
    image = Image.new("RGB", (400, 400), "white")
    draw = ImageDraw.Draw(image)
    draw.ellipse((25, 50, 175, 200), fill="red")

    draw.ellipse((100, 150, 275, 300), outline="black", width=5,
                 fill="yellow")

    image.save(output_path)

if __name__ == "__main__":
    ellipse("ellipse.jpg")
```

在这段代码中，你通过`new()`方法创建了一个漂亮的白色图像。然后你在上面绘制了一个红色椭圆。最后，你绘制了第二个椭圆，它填充为黄色，轮廓为黑色，轮廓宽度设置为 5。

当你运行这段代码时，它创建的图像将如下所示：

![](img/images----chp8----ellipse.png)

图 8-7：绘制椭圆

你可以使用`ellipse()`创建卵形和圆形。试一试，看看你能用它做什么。

现在让我们了解如何创建扇形！

### 绘制扇形

扇形与`arc()`（弧）相同，但它还会在端点和边界框中心之间绘制直线。

以下是`pieslice()`方法的定义：

```
def pieslice(self, xy, start, end, fill=None, outline=None, width=1):
    """Draw a pieslice."""
```

你已经在其他绘图中使用过所有这些参数。回顾一下，`fill`为`pieslice()`的内部添加颜色，而`outline`为图形添加彩色边框。

要开始练习这个形状，请创建一个名为`draw_pieslice.py`的新文件，并将以下代码添加到文件中：

```
# draw_pieslice.py

from PIL import Image, ImageDraw


def pieslice(output_path):
    image = Image.new("RGB", (400, 400), "grey")
    draw = ImageDraw.Draw(image)
    draw.pieslice((25, 50, 175, 200), start=30, end=250, fill="green")

    draw.pieslice((100, 150, 275, 300), start=20, end=100, width=5, 
                  outline="yellow")

    image.save(output_path)

if __name__ == "__main__":
    pieslice("pieslice.jpg")
```

在这段代码中，你生成了一个灰色图像用于绘制。然后你创建了两个扇形。第一个`pieslice()`填充为绿色。第二个没有填充，但它有一个黄色的`outline`（轮廓）。请注意，每个`pieslice()`都有不同的起始和结束角度。

当你运行这段代码时，你将得到以下图像：

![](img/images----chp8----pieslice.png)

图 8-8：绘制扇形

稍加努力，你就可以使用 Pillow 创建饼图了！你应该稍微修改一下你的代码，改变一些值。你将很快学会如何制作一些漂亮的扇形。

现在让我们了解如何使用 Pillow 绘制多边形！

### 绘制多边形

多边形是一种具有多个点（顶点）和相同数量的线段或边的几何形状。正方形、三角形和六边形都是多边形的类型。Pillow 允许你创建自己的多边形。Pillow 的文档这样定义多边形：*多边形轮廓由给定坐标之间的直线，以及最后一个坐标和第一个坐标之间的直线组成*。

以下是`polygon()`方法的代码定义：

```
def polygon(self, xy, fill=None, outline=None):
    """Draw a polygon."""
```

现在所有这些参数对你来说应该都很熟悉了。继续创建一个新的 Python 文件，命名为`draw_polygon.py`。然后添加以下代码：

```
# draw_polygon.py

from PIL import Image, ImageDraw


def polygon(output_path):
    image = Image.new("RGB", (400, 400), "grey")
    draw = ImageDraw.Draw(image)
    draw.polygon(((100, 100), (200, 50), (125, 25)), fill="green")

    draw.polygon(((175, 100), (225, 50), (200, 25)),
                  outline="yellow")

    image.save(output_path)

if __name__ == "__main__":
    polygon("polygons.jpg")
```

这段代码将创建一个灰色图像，就像上一节的最后一个示例一样。然后它将创建一个填充为绿色的多边形。接着它将创建第二个多边形，用黄色勾勒轮廓而不填充。

在这两个绘图中，你都提供了三个点。这将创建两个三角形。

当你运行这段代码时，你将得到以下输出：

![](img/images----chp8----polygons.png)

图 8-9：绘制多边形

尝试通过向上面代码中的一个或多个多边形添加额外的点来修改代码。稍加练习，你就能使用 Pillow 快速创建复杂的多边形。

### 绘制矩形

`rectangle()`方法允许你使用 Pillow 绘制矩形或正方形。以下是`rectangle()`的定义：

```
def rectangle(self, xy, fill=None, outline=None, width=1):
    """Draw a rectangle."""
```

你可以传入两个元组来定义绘制矩形的起始和结束坐标。或者你可以将四个坐标作为一个框元组（4 项元组）提供。然后你可以添加`outline`（轮廓），用颜色`fill`（填充）它，并更改轮廓的`width`（宽度）。

创建一个新文件，命名为`draw_rectangle.py`。然后添加以下代码，这样你就可以开始绘制矩形了：

```
# draw_rectangle.py

from PIL import Image, ImageDraw


def rectangle(output_path):
    image = Image.new("RGB", (400, 400), "blue")
    draw = ImageDraw.Draw(image)
    draw.rectangle((200, 100, 300, 200), fill="red")
    draw.rectangle((50, 50, 150, 150), fill="green", outline="yellow",
                   width=3)
    image.save(output_path)

if __name__ == "__main__":
    rectangle("rectangle.jpg")
```

这段代码将创建一个 400x400 像素的蓝色图像。然后它将绘制两个矩形。第一个矩形将填充为红色。第二个将填充为绿色，轮廓为黄色。

当你运行这段代码时，你将得到以下图像作为输出：

![](img/images----chp8----rectangle.png)

图 8-10：绘制矩形

这些矩形是不是很可爱？你可以修改矩形的点来创建更细或更宽的矩形。你也可以修改添加到矩形的轮廓宽度。



现在让我们继续，创建一个应用你所学新技能的用户界面！

### 创建绘图 GUI

这个用户界面的目的是向你展示如何创建一个封装了多种图形的 GUI。它并没有封装你在这里学到的所有图形。实际上，这个 GUI 仅支持以下图形：

*   椭圆

*   矩形

之所以如此，是因为这两种图形接受相同的参数。你可以自己挑战一下，将其他图形添加到 GUI 中！

当你的 GUI 完成时，它将看起来像这样：

![](img/images----chp8----drawing_gui.png)

图 8-11：绘图 GUI

现在打开你的 Python 编辑器，创建一个名为 `drawing_gui.py` 的新文件。然后将以下代码添加到你的新文件中：

```python
# drawing_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from PIL import Image, ImageColor, ImageDraw

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name


def get_value(key, values):
    value = values[key]
    if value.isdigit():
        return int(value)
    return 0


def apply_drawing(values, window):
    image_file = values["-FILENAME-"]
    shape = values["-SHAPES-"]
    begin_x = get_value("-BEGIN_X-", values)
    begin_y = get_value("-BEGIN_Y-", values)
    end_x = get_value("-END_X-", values)
    end_y = get_value("-END_Y-", values)
    width = get_value("-WIDTH-", values)
    fill_color = values["-FILL_COLOR-"]
    outline_color = values["-OUTLINE_COLOR-"]

    if os.path.exists(image_file):
        shutil.copy(image_file, tmp_file)
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        draw = ImageDraw.Draw(image)
        if shape == "Ellipse":
            draw.ellipse(
                (begin_x, begin_y, end_x, end_y),
                fill=fill_color,
                width=width,
                outline=outline_color,
                )
        elif shape == "Rectangle":
            draw.rectangle(
                (begin_x, begin_y, end_x, end_y),
                fill=fill_color,
                width=width,
                outline=outline_color,
                )
        image.save(tmp_file)

        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))


def create_coords_elements(label, begin_x, begin_y, key1, key2):
    return [
        sg.Text(label),
        sg.Input(begin_x, size=(5, 1), key=key1, enable_events=True),
        sg.Input(begin_y, size=(5, 1), key=key2, enable_events=True),
        ]


def save_image(values):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
            "You are not allowed to overwrite the original image!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")


def main():
    colors = list(ImageColor.colormap.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(
                size=(25, 1), key="-FILENAME-",
                ),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image"),
        ],
        [
            sg.Text("Shapes"),
            sg.Combo(
                ["Ellipse", "Rectangle"],
                default_value="Ellipse",
                key="-SHAPES-",
                enable_events=True,
                readonly=True,
                ),
        ],
        [
            *create_coords_elements(
                "Begin Coords", "10", "10", "-BEGIN_X-", "-BEGIN_Y-",
                ),
            *create_coords_elements(
                "End Coords", "100", "100", "-END_X-", "-END_Y-",
                ),
        ],
        [
            sg.Text("Fill"),
            sg.Combo(
                colors,
                default_value=colors[0],
                key="-FILL_COLOR-",
                enable_events=True,
                readonly=True,
                ),
            sg.Text("Outline"),
            sg.Combo(
                colors,
                default_value=colors[0],
                key="-OUTLINE_COLOR-",
                enable_events=True,
                readonly=True,
                ),
            sg.Text("Width"),
            sg.Input("3", size=(5, 1), key="-WIDTH-", enable_events=True),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Drawing GUI", layout, size=(450, 575))

    events = [
        "Load Image",
        "-BEGIN_X-",
        "-BEGIN_Y-",
        "-END_X-",
        "-END_Y-",
        "-FILL_COLOR-",
        "-OUTLINE_COLOR-",
        "-WIDTH-",
        "-SHAPES-",
    ]
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in events:
            apply_drawing(values, window)
        if event == "Save" and values["-FILENAME-"]:
            save_image(values)
    window.close()


if __name__ == "__main__":
    main()
```

这是一大段代码！为了更容易理解，你将分小块来讲解这段代码。

第一块是文件顶部的代码：

```python
# drawing_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from PIL import Image, ImageColor, ImageDraw

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name
```

这几行代码定义了你需要的包和模块的导入。它还设置了两个变量：

*   `file_types` - 你将用它来浏览和保存图像

*   `tmp_file` - 一个为保存你的中间图像文件而创建的临时文件

现在你可以看看你的第一个函数：

```python
def get_value(key, values):
    value = values[key]
    if value.isdigit():
        return int(value)
    return 0
```

这个函数用于将字符串转换为整数。如果你输入字母字符或特殊字符，它会导致这段代码抛出错误。你可以随意在这里捕获这类情况，或者实现一个过滤器来防止用户输入整数以外的内容。

如果用户清空了元素的内容，你强制它返回零。这允许用户界面继续运行。你可以在这里添加的另一个改进是考虑图像边界。你可以设置成用户不能输入负数或大于图像尺寸的数字。

下一个函数是核心部分：



## 第 9 章 - 绘制文本

除了形状，Pillow 还支持在图像上绘制文本。Pillow 使用其专有的字体文件格式来存储位图字体，限制为 256 个字符。Pillow 也支持 TrueType 和 OpenType 字体，以及 FreeType 库支持的其他字体格式。

在本章中，你将学习以下内容：

### 创建绘图图形用户界面

此代码用于创建你想在图像上绘制的两个形状。它获取创建椭圆或矩形所需的所有设置。你可以更改的设置包括：

*   图像文件名

*   形状组合框

*   起始坐标（`-BEGIN_X-`，`-BEGIN_Y-`）

*   结束坐标（`-END_X-`，`-END_Y-`）

*   轮廓线宽度

*   要使用的填充颜色（使用颜色名称）

*   轮廓颜色（使用颜色名称）

如果用户已经打开了一张图像，那么你的代码将使用默认设置自动绘制一个形状。当你编辑这些设置中的任何一个时，此函数将被调用，图像将更新。

**注意：** 绘图操作应用于图像的缩略图版本，而不是图像的副本。这样做是为了在图形用户界面中保持图像可见。许多照片的分辨率高于典型显示器所能显示的分辨率。

```python
def apply_drawing(values, window):
    image_file = values["-FILENAME-"]
    shape = values["-SHAPES-"]
    begin_x = get_value("-BEGIN_X-", values)
    begin_y = get_value("-BEGIN_Y-", values)
    end_x = get_value("-END_X-", values)
    end_y = get_value("-END_Y-", values)
    width = get_value("-WIDTH-", values)
    fill_color = values["-FILL_COLOR-"]
    outline_color = values["-OUTLINE_COLOR-"]

    if image_file and os.path.exists(image_file):
        shutil.copy(image_file, tmp_file)
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        draw = ImageDraw.Draw(image)
        if shape == "Ellipse":
            draw.ellipse(
                (begin_x, begin_y, end_x, end_y),
                fill=fill_color,
                width=width,
                outline=outline_color,
                )
        elif shape == "Rectangle":
            draw.rectangle(
                (begin_x, begin_y, end_x, end_y),
                fill=fill_color,
                width=width,
                outline=outline_color,
                )
        image.save(tmp_file)

        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))
```

接下来要查看的函数是 `create_coords_elements()`：

```python
def create_coords_elements(label, begin_x, begin_y, key1, key2):
    return [
        sg.Text(label),
        sg.Input(begin_x, size=(5, 1), key=key1, enable_events=True),
        sg.Input(begin_y, size=(5, 1), key=key2, enable_events=True),
    ]
```

此函数返回一个包含三个元素的 Python 列表。一个标签（`sg.Text`）和两个文本框（`sg.Input`）。因为这些元素在一个列表中，它们将作为水平行添加到你的用户界面中。

现在你准备好继续看 `save_image()` 函数了：

```python
def save_image(values):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
            "You are not allowed to overwrite the original image!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

此函数取自你之前编写的一个用户界面。它询问用户将文件保存到何处。此函数还防止用户尝试覆盖原始图像。

最后一个函数是你的 `main()` 函数：

```python
def main():
    colors = list(ImageColor.colormap.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        [
            sg.Text("Image File"),
            sg.Input(
                size=(25, 1), key="-FILENAME-",
                ),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image"),
        ],
        [
            sg.Text("Shapes"),
            sg.Combo(
                ["Ellipse", "Rectangle"],
                default_value="Ellipse",
                key="-SHAPES-",
                enable_events=True,
                readonly=True,
                ),
        ],
        [
            *create_coords_elements(
                "Begin Coords", "10", "10", "-BEGIN_X-", "-BEGIN_Y-",
                ),
            *create_coords_elements(
                "End Coords", "100", "100", "-END_X-", "-END_Y-",
                ),
        ],
        [
            sg.Text("Fill"),
            sg.Combo(
                colors,
                default_value=colors[0],
                key="-FILL_COLOR-",
                enable_events=True,
                readonly=True,
                ),
            sg.Text("Outline"),
            sg.Combo(
                colors,
                default_value=colors[0],
                key="-OUTLINE_COLOR-",
                enable_events=True,
                readonly=True,
                ),
            sg.Text("Width"),
            sg.Input("3", size=(5, 1), key="-WIDTH-", enable_events=True),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("Drawing GUI", layout, size=(450, 575))
```

这是你编写过的最复杂的用户界面之一。它在行中添加了许多元素。你还可以看到你使用了一种特殊的语法从列表中提取项目：

*   `*create_coords_elements()`

当你调用 `create_coords_elements()` 时，它返回一个列表。但你希望起始坐标和结束坐标在同一行。因此你从列表中提取元素。

这个小代码示例说明了正在发生的事情：

```python
>>> def get_elements():
...     return ["element_one", "element_two"]
...
>>> [*get_elements()]
['element_one', 'element_two']
```

如果你不使用星号，你最终会得到一个嵌套列表，而不是一个包含三个元素的列表。

以下是 `main()` 函数的最后几行代码：

```python
    events = [
        "Load Image",
        "-BEGIN_X-",
        "-BEGIN_Y-",
        "-END_X-",
        "-END_Y-",
        "-FILL_COLOR-",
        "-OUTLINE_COLOR-",
        "-WIDTH-",
        "-SHAPES-",
    ]
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in events:
            apply_drawing(values, window)
        if event == "Save" and values["-FILENAME-"]:
            save_image(values)
    window.close()

if __name__ == "__main__":
    main()
```

第一行定义了你用来知道何时更新绘图的事件。最后一个条件语句将图像保存到用户选择的位置。试试你的新图形用户界面。然后你可以开始计划如何改进它！

### 总结

你可以使用 Pillow 为图像添加形状。这对于为图像添加轮廓、突出显示图像的一个或多个部分等非常有帮助。

在本章中，你学习了以下主题：

*   常用参数

*   绘制线条

*   绘制弧线

*   绘制弦

*   绘制椭圆

*   绘制扇形

*   绘制多边形

*   绘制矩形

*   创建绘图图形用户界面

你可以使用 Pillow 提供的形状做很多事情。你应该拿这些示例并修改它们，用你自己的照片进行测试。试一试，看看你能创作出什么！




#### 绘制文本

*   加载 TrueType 字体
*   更改文本颜色
*   绘制多行文本
*   对齐文本
*   更改文本不透明度
*   了解文本锚点
*   创建文本绘制 GUI

虽然本章并未完全涵盖使用 Pillow 绘制文本的所有内容，但当你读完本章后，你将对文本绘制的工作原理有很好的理解，并能够独立绘制文本。

让我们从学习如何绘制文本开始吧。

#### 绘制文本

使用 Pillow 绘制文本与绘制形状类似。然而，绘制文本的复杂性在于需要能够处理字体、间距、对齐等。你可以通过查看 `text()` 函数的签名来了解绘制文本的复杂性：

```
def text(xy, text, fill=None, font=None, anchor=None, spacing=4, align='left', direction=None, 
         features=None, language=None, stroke_width=0, stroke_fill=None, embedded_color=False)
```

这个函数比你可以用 Pillow 绘制的任何形状都要接受更多的参数！让我们依次介绍这些参数：

*   `xy` - 文本的锚点坐标（即开始绘制文本的位置）。
*   `text` - 你希望绘制的文本字符串。
*   `fill` - 文本的颜色（可以是元组、整数（0-255）或支持的颜色名称之一）。
*   `font` - 一个 `ImageFont` 实例。
*   `anchor` - 文本锚点对齐方式。确定锚点相对于文本的位置。默认对齐方式是左上角。
*   `spacing` - 如果文本传递给 `multiline_text()`，此参数控制行之间的像素数。
*   `align` - 如果文本包含多行，确定这些行的相对对齐方式——可以是 `"left"`、`"center"` 或 `"right"`。使用 `anchor` 参数指定相对于 `xy` 的对齐方式。
*   `direction` - 文本的方向。可以是 `"rtl"`（从右到左）、`"ltr"`（从左到右）或 `"ttb"`（从上到下）。需要 libraqm。
*   `features` - 文本布局期间要使用的 OpenType 字体特性列表。需要 libraqm。
*   `language` - 文本的语言。不同的语言可能使用不同的字形形状或连字。此参数告诉字体文本使用哪种语言，并在可用时应用适当的替换。它应该是一个 BCP 47 语言代码。需要 libraqm。
*   `stroke_width` - 文本描边的宽度。
*   `stroke_fill` - 文本描边的颜色。如果你不设置此参数，它默认为 `fill` 参数的值。
*   `embedded_color` - 是否使用字体嵌入的颜色字形（COLR 或 CBDT）。

除非你的工作需要处理外语或深奥的字体特性，否则你可能不会经常使用这些参数中的大多数。

在学习新事物时，从一个好的示例开始总是好的。打开你的 Python 编辑器，创建一个名为 `draw_text.py` 的新文件。然后添加以下代码：

```
# draw_text.py

from PIL import Image, ImageDraw, ImageFont


def text(output_path):
    image = Image.new("RGB", (200, 200), "green")
    draw = ImageDraw.Draw(image)
    draw.text((10, 10), "Hello from")
    draw.text((10, 25), "Pillow",)
    image.save(output_path)

if __name__ == "__main__":
    text("text.jpg")
```

这里你使用 Pillow 的 `Image.new()` 方法创建了一个小图像。它有一个漂亮的绿色背景。然后你创建一个绘图对象。接下来，你告诉 Pillow 在哪里绘制文本。在这个例子中，你绘制了两行文本。

当你运行这段代码时，你将得到以下图像：

![](img/images----chp9----text.png)

图 9-1：Pillow 的默认字体

看起来相当不错。通常，当你在图像上绘制文本时，你会指定一个字体。如果你手头没有字体，你可以不指定 `font` 参数（如上所述）以获得 Pillow 的默认字体，或者你可以显式使用 Pillow 的默认字体。

这是一个更新了前面示例以显式使用 Pillow 默认字体的例子：

```
# draw_text_default_font.py

from PIL import Image, ImageDraw, ImageFont


def text(output_path):
    image = Image.new("RGB", (200, 200), "green")
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    draw.text((10, 10), "Hello from", font=font)
    draw.text((10, 25), "Pillow", font=font)
    image.save(output_path)

if __name__ == "__main__":
    text("text.jpg")
```

在这个版本的代码中，你使用 `ImageFont.load_default()` 加载 Pillow 的默认字体。然后你将字体应用于文本，通过 `font` 参数传递它。

这段代码的输出将与第一个示例相同。

现在让我们探索如何在 Pillow 中使用 TrueType 字体！

#### 加载 TrueType 字体

Pillow 支持加载 TrueType 和 OpenType 字体。所以如果你有一个喜欢的字体或公司指定的字体，Pillow 可能可以加载它。有许多开源的 TrueType 字体可以下载。一个流行的选择是 **Gidole**，你可以在 [GitHub](https://github.com/larsenwork/Gidole) 上获取它。

Pillow 包在其测试文件夹中也附带了几个字体。你也可以在 [GitHub](https://github.com/python-pillow/Pillow) 上下载 Pillow 的源代码。

本书在 GitHub 上的[代码仓库](https://github.com/driscollis/image_processing_with_python)包含了 Gidole 字体以及来自 Pillow 测试文件夹的一些字体，你可以将它们用于本章的示例。

要查看如何加载 TrueType 字体，请创建一个新文件并将其命名为 `draw_truetype.py`。然后输入以下内容：

```
# draw_truetype.py

from PIL import Image, ImageDraw, ImageFont


def text(input_image_path, output_path):
    image = Image.open(input_image_path)
    draw = ImageDraw.Draw(image)
    y = 10
    for font_size in range(12, 75, 10):
        font = ImageFont.truetype("Gidole-Regular.ttf", size=font_size)
        draw.text((10, y), f"Chihuly Exhibit ({font_size=}", font=font)
        y += 35
    image.save(output_path)

if __name__ == "__main__":
    text("chihuly_exhibit.jpg", "truetype.jpg")
```

在这个示例中，你使用 **Gidole** 字体并加载了一张在德克萨斯州达拉斯植物园拍摄的图片：

![](img/images----chp9----chihuly.png)

图 9-2：达拉斯植物园的 Chihuly 展览

然后你循环遍历几种不同的字体大小，并在图像的不同位置写出一个字符串。当你运行这段代码时，你将创建一个看起来像这样的图像：

![](img/images----chp9----chihuly_font_sizes.png)

图 9-3：不同的字体大小

这段代码演示了如何使用 TrueType 字体更改字体大小。现在你准备好学习如何在不同的 TrueType 字体之间切换了。

**注意：你可能会注意到在绘制文本时字符周围有一些伪影。这可以通过将图像保存为 PNG 而不是 JPG 来减少。你也可以通过更改字体来缓解它。**

创建另一个新文件，将其命名为 `draw_multiple_truetype.py`。然后将以下代码放入其中：

```
# draw_multiple_truetype.py

import glob
from PIL import Image, ImageDraw, ImageFont


def truetype(input_image_path, output_path):
    image = Image.open(input_image_path)
    draw = ImageDraw.Draw(image)
    y = 10
    ttf_files = glob.glob("*.ttf")
    for ttf_file in ttf_files:
        font = ImageFont.truetype(ttf_file, size=44)
        draw.text((10, y), f"{ttf_file} (font_size=44)", font=font)
        y += 55
    image.save(output_path)

if __name__ == "__main__":
    truetype("chihuly_exhibit.jpg", "truetype_fonts.jpg")
```

这里你使用 Python 的 `glob` 模块搜索扩展名为 `.ttf` 的文件。然后你循环遍历这些文件，并使用 `glob` 找到的每种字体在图像上写出字体名称。




当你运行这段代码时，你的新图像将如下所示：

![](img/images----chp9----chihuly_fonts.png)

图 9-4：使用不同字体绘制文本

这演示了如何在单个代码示例中使用多种格式书写文本。你始终需要提供要加载的 TrueType 或 OpenType 字体文件的相对或绝对路径。如果未提供有效路径，将引发 `FileNotFoundError` 异常。

现在让我们继续学习如何更改文本颜色！

#### 更改文本颜色

Pillow 允许你通过使用 `fill` 参数来更改文本颜色。你可以使用 RGB 元组、整数或支持的颜色名称来设置此颜色。

请创建一个新文件并将其命名为 `text_colors.py`。然后输入以下代码：

```
# text_colors.py

from PIL import Image, ImageDraw, ImageFont


def text_color(output_path):
    image = Image.new("RGB", (200, 200), "white")
    draw = ImageDraw.Draw(image)
    colors = ["green", "blue", "red", "yellow", "purple"]
    font = ImageFont.truetype("Gidole-Regular.ttf", size=12)
    y = 10
    for color in colors:
        draw.text((10, y), f"Hello from Pillow", font=font, fill=color)
        y += 35
    image.save(output_path)

if __name__ == "__main__":
    text_color("colored_text.jpg")
```

在此示例中，你创建了一个新的白色图像。然后你创建了一个颜色列表。接下来，你遍历列表中的每种颜色，并使用 `fill` 参数将颜色应用于你的字符串。

当你运行这段代码时，你将得到这个漂亮的输出：

![](img/images----chp9----colored_text.png)

图 9-5：使用不同颜色绘制文本

此输出演示了如何更改文本颜色。

现在让我们学习如何一次绘制多行文本！

#### 绘制多行文本

Pillow 也支持一次绘制多行文本。在本节中，你将学习两种绘制多行文本的不同方法。第一种是使用 Python 的换行符：`\n`。

要了解其工作原理，请创建一个文件并将其命名为 `draw_multiline_text.py`。然后添加以下代码：

```
# draw_multiline_text.py

from PIL import Image, ImageDraw, ImageFont


def text(input_image_path, output_path):
    image = Image.open(input_image_path)
    draw = ImageDraw.Draw(image)
    font = ImageFont.truetype("Gidole-Regular.ttf", size=42)
    text = "Chihuly Exhibit\nDallas, Texas"
    draw.text((10, 25), text, font=font)
    image.save(output_path)

if __name__ == "__main__":
    text("chihuly_exhibit.jpg", "multiline_text.jpg")
```

对于此示例，你创建了一个在中间插入换行符的字符串。当你运行此示例时，你的结果应如下所示：

![](img/images----chp9----multiline.png)

图 9-6：绘制多行文本

Pillow 也有一个用于绘制多行文本的内置方法。将你在上面示例中编写的代码复制并粘贴到一个新文件中。保存你的新文件并将其命名为 `draw_multiline_text_2.py`。

现在修改代码以使用 `multiline_text()` 函数：

```
# draw_multiline_text_2.py

from PIL import Image, ImageDraw, ImageFont


def text(input_image_path, output_path):
    image = Image.open(input_image_path)
    draw = ImageDraw.Draw(image)
    font = ImageFont.truetype("Gidole-Regular.ttf", size=42)
    text = """
    Chihuly Exhibit
    Dallas, Texas"""
    draw.multiline_text((10, 25), text, font=font)
    image.save(output_path)

if __name__ == "__main__":
    text("chihuly_exhibit.jpg", "multiline_text_2.jpg")
```

在此示例中，你使用 Python 的三引号创建了一个多行字符串。然后通过调用 `multiline_text()` 将该字符串绘制到图像上。

当你运行这段代码时，你的图像会略有不同：

![](img/images----chp9----multiline2.png)

图 9-7：使用 `multiline_text()` 绘制多行文本

文本的位置比前一个示例更靠下和靠右。原因是你使用了 Python 的三引号来创建字符串。它保留了你给它的换行和缩进。如果你将此字符串放入前一个示例中，它应该看起来相同——`multiline_text()` 不会影响结果，除非你使用 `multiline_text()` 特有的参数，如 `spacing` 和 `align`。

现在让我们学习如何在绘制文本时对其进行对齐。

#### 对齐文本

Pillow 允许你对齐文本。但是，对齐是相对于锚点的，并且仅适用于多行文本。在本节中，你还将了解一种不使用 `align` 参数来对齐文本的替代方法。

首先，让我们开始使用 `align`。创建一个新文件并将其命名为 `text_alignment.py`。然后添加以下代码：

```
# text_alignment.py

from PIL import Image, ImageDraw, ImageFont


def alignment(output_path):
    image = Image.new("RGB", (200, 200), "white")
    draw = ImageDraw.Draw(image)
    alignments = ["left", "center", "right"]
    y = 10
    font = ImageFont.truetype("Gidole-Regular.ttf", size=12)
    for alignment in alignments:
        draw.text((10, y), f"Hello from\nPillow", font=font,
                align=alignment, fill="black")
        y += 35
    image.save(output_path)

if __name__ == "__main__":
    alignment("aligned_text.jpg")
```

这里你创建了一个小的白色图像。然后你创建了一个包含所有有效对齐选项的列表：“left”、“center”和“right”。接下来，你遍历这些对齐值并将它们应用于同一个多行字符串。

运行此代码后，你将得到以下结果：

![](img/images----chp9----aligned_text.png)

图 9-8：对齐文本示例

查看输出，你可以大致了解对齐在 Pillow 中的工作方式。这是否适用于你的用例，由你决定。你可能需要调整开始绘制的位置，除了设置 `align` 参数之外，才能获得你想要的效果。

要跳过使用 `align` 参数，你可以使用 Pillow 获取字符串的大小——使用 Drawing 对象的 `textsize()` 方法或字体对象的 `getsize()` 方法——然后进行一些简单的数学运算以找到合适的起始坐标。

要了解其工作原理，你可以创建一个名为 `center_text.py` 的新文件，并将此代码放入其中：

```
# center_text.py

from PIL import Image, ImageDraw, ImageFont


def center(output_path):
    width, height = (400, 400)
    image = Image.new("RGB", (width, height), "grey")
    draw = ImageDraw.Draw(image)
    font = ImageFont.truetype("Gidole-Regular.ttf", size=12)
    text = "Pillow Rocks!"
    font_width, font_height = font.getsize(text)

    new_width = (width - font_width) / 2
    new_height = (height - font_height) / 2
    draw.text((new_width, new_height), text, font=font, fill="black")
    image.save(output_path)

if __name__ == "__main__":
    center("centered_text.jpg")
```

手动对齐时，你必须跟踪图像的大小以及字符串的大小。在此示例中，你使用了字体的 `getsize()` 方法，该方法会自动考虑字体的宽度和高度。

然后你取图像的宽度和高度，减去字符串的宽度和高度，然后除以二。这应该能让你获得在图像中心书写文本所需的坐标。

当你运行这段代码时，你可以看到文本是居中的！

![](img/images----chp9----centered_text.png)

图 9-9：居中文本

现在让我们了解如何更改文本的不透明度！

#### 更改文本不透明度



Pillow 同样支持更改文本的不透明度。这意味着你可以让文本变得透明、不透明，或介于两者之间的任何状态。此功能仅适用于具有 alpha 通道的图像。

在本例中，你将使用这张花朵图片：

![](img/images----chp9----flowers.png)

图 9-10：粉色花朵

现在，创建一个新文件并将其命名为 `text_opacity.py`。然后将以下代码添加到你的新文件中：

```
# text_opacity.py

from PIL import Image, ImageDraw, ImageFont


def change_opacity(input_path, output_path):
    base_image = Image.open(input_path).convert("RGBA")

    txt_img = Image.new("RGBA", base_image.size, (255,255,255,0))
    font = ImageFont.truetype("Gidole-Regular.ttf", 40)
    draw = ImageDraw.Draw(txt_img)

    # draw text at half opacity
    draw.text((10,10), "Pillow", font=font, fill=(255,255,255,128))

    # draw text at full opacity
    draw.text((10,60), "Rocks!", font=font, fill=(255,255,255,255))

    composite = Image.alpha_composite(base_image, txt_img)
    composite.save(output_path)

if __name__ == "__main__":
    change_opacity("flowers_dallas.png", "flowers_opacity.png")
```

在这个例子中，你打开花朵图片并将其转换为 RGBA 模式。然后，你创建一个与花朵图片大小相同的新图像。接下来，你加载 Gidole 字体，并使用刚刚创建的自定义图像创建一个绘图上下文对象。

现在到了有趣的部分！你绘制一个字符串，并将 alpha 值设置为 128，这大约相当于一半的不透明度。然后你在下一行绘制第二个字符串，并告诉 Pillow 使用完全不透明。请注意，在这两种情况下，你使用的都是 RGBA 值，而不是像之前的代码示例中那样使用颜色名称。这让你在设置 alpha 值时拥有更大的灵活性。

最后一步是调用 `alpha_composite()`，将 `txt_img` 合成到 `base_image` 上。

当你运行这段代码时，你的输出将如下所示：

![](img/images----chp9----flowers_text.png)

图 9-11：文本不透明度示例

这演示了如何使用 Pillow 更改文本的不透明度。你应该尝试为你的 `txt_img` 设置几个不同的值，看看它如何改变文本的不透明度。

现在让我们来了解什么是文本锚点，以及它们如何影响文本放置。

#### 了解文本锚点

你可以使用 `anchor` 参数来确定文本相对于你给定的 `xy` 坐标的对齐方式。默认值是左上角，即 `la` 锚点。根据文档，`la` 表示左上对齐文本。锚点中的第一个字母指定其**水平**对齐方式，而第二个字母指定其**垂直**对齐方式。在接下来的两个小节中，你将了解每个锚点名称的含义。

##### 水平锚点对齐

有四种水平锚点。以下是关于水平锚点文档的改编内容：

**水平文本的首选水平锚点**

*   `l`（左） - 锚点位于文本的左侧。这是第一个字形的原点。

*   `m`（中） - 锚点在水平方向上与文本居中。

*   `r`（右） - 锚点位于文本的右侧。这是最后一个字形的前进原点。

**垂直文本的首选水平锚点**

*   `s`（基线） - 锚点位于文本的基线上。这是推荐的对齐方式，因为它不会因给定文本的具体字形而改变。

##### 垂直锚点对齐

有六种垂直锚点。以下是关于垂直锚点文档的改编内容：

**水平文本的首选垂直锚点**

*   `a`（升部线 / 顶部） - 锚点位于第一行文本的升部线上。

*   `m`（中） - 锚点在垂直方向上与文本居中。这是第一条升部线和最后一条降部线的中点。

*   `s`（基线） - 锚点位于第一行文本的基线上，只有降部会延伸到锚点下方。

*   `d`（降部线 / 底部） - 锚点位于最后一行文本的降部线上。

**垂直文本的首选垂直锚点**

*   `t`（顶部） — 锚点位于文本的顶部。这是第一个字形的原点。

*   `m`（中） - 锚点在垂直方向上与文本居中。

*   `b`（底部） - 锚点位于文本的底部。这是最后一个字形的前进原点。

##### 锚点示例

如果只是谈论锚点，很难直观地理解它们。创建一些示例来看看会发生什么会很有帮助。Pillow 在其关于锚点的[文档](https://pillow.readthedocs.io/en/stable/handbook/text-anchors.html)中提供了一个示例以及一些非常有用的图片。

你可以采用他们的示例并稍作调整，使其更有用。要了解如何操作，你需要创建一个新文件并将其命名为 `create_anchor.py`。然后将此代码添加到其中：

```
# create_anchor.py

from PIL import Image, ImageDraw, ImageFont


def anchor(xy=(100, 100), anchor="la"):
    font = ImageFont.truetype("Gidole-Regular.ttf", 32)
    image = Image.new("RGB", (200, 200), "white")
    draw = ImageDraw.Draw(image)
    draw.line(((0, 100), (200, 100)), "gray")
    draw.line(((100, 0), (100, 200)), "gray")
    draw.text((100, 100), "Python", fill="black", anchor=anchor, font=font)
    image.save(f"anchor_{anchor}.jpg")

if __name__ == "__main__":
    anchor(anchor)
```

你可以直接运行此代码。默认锚点是 "la"，但你在这里明确指定了它。你还绘制了一个十字准线来标记 `xy` 位置。如果你使用其他设置运行它，你可以看到锚点是如何影响它的。

以下是使用六种不同锚点进行六次不同运行的截图：

![](img/images----chp9----anchors.png)

图 9-12：锚点示例

你可以尝试使用此处未显示的其他一些锚点来运行此代码。你还可以调整位置元组，并使用不同的锚点再次运行它。如果你愿意，你甚至可以创建一个循环来遍历所有锚点并创建一组示例。

现在你已准备好创建一个 GUI，让你能够应用本章中学到的一些知识！

#### 创建文本绘制 GUI

在本节中，你将创建一个用户界面，允许用户在他们选择的图像上绘制文本。你还将允许他们修改文本的以下方面：

*   字体类型

*   字体颜色

*   字体大小

*   文本位置

当你的 GUI 完成时，它将如下所示：

![](img/images----chp9----text_gui.png)

图 9-13：文本 GUI

现在是时候让你来编写这个 GUI 了。打开你的 Python 编辑器并创建一个新文件。然后将其命名为 `text_gui.py` 并输入以下代码：




# text_gui.py

```python
import glob
import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from PIL import Image
from PIL import ImageColor
from PIL import ImageDraw
from PIL import ImageFont
from PIL import ImageTk

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name
```

这是代码的导入部分。你导入了所有必要的模块和包，以使代码能够工作。最后还设置了一些变量。`file_types` 定义了用户界面可以加载的文件类型。`tmp_file` 是一个临时文件，用于在用户准备好将文件保存到他们想要的位置之前，保存图像更改。

代码中的第一个函数叫做 `get_value()`。以下是它的代码：

```python
def get_value(key, values):
    value = values[key]
    if value.isdigit():
        return int(value)
    return 0
```

这个函数来自你在上一章创建的绘图形状 GUI。它的作用是将字符串转换为整数，并在用户清空需要值的控件时返回零。

现在你可以继续学习 `apply_text()`：

```python
def apply_text(values, window):
    global ttf_files
    image_file = values["-FILENAME-"]
    font_name = values["-TTF-"]
    font_size = get_value("-FONT_SIZE-", values)
    color = values["-COLORS-"]
    x, y = get_value("-TEXT-X-", values), get_value("-TEXT-Y-", values)
    text = values["-TEXT-"]

    if image_file and os.path.exists(image_file):
        shutil.copy(image_file, tmp_file)
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))

        if text:
            draw = ImageDraw.Draw(image)
            if font_name == "Default Font":
                font = None
            else:
                font = ImageFont.truetype(ttf_files[font_name], size=font_size)
            draw.text((x, y), text=text, font=font, fill=color)
            image.save(tmp_file)

        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))
```

这里是魔法发生的地方。每当用户打开新图像、更改字体、更改字体大小、更改字体颜色、更改文本本身或修改文本位置时，此代码都会运行。如果用户没有输入任何文本，但选择了图像，则只有图像会更改。如果用户输入了文本，那么其他更改也会被更新。




**注意：当图像被保存时，它会保存为缩略图版本。因此，你将保存的是一个较小版本的图像，但上面带有文本。**

接下来要查看的函数是 `create_row()`：

```python
def create_row(label, key, file_types):
    return [
        sg.Text(label),
        sg.Input(size=(25, 1), key=key),
        sg.FileBrowse(file_types=file_types),
        ]
```

你之前已经见过这个函数。它用于创建三个元素：

*   一个标签（`sg.Text`）

*   一个文本框（`sg.Input`）

*   一个文件浏览按钮（`sg.FileBrowse`）

这些元素以 Python 列表的形式返回。这将在你的用户界面中创建一个水平排列的元素行。

接下来要学习的函数是 `get_ttf_files()`：

```python
def get_ttf_files(directory=None):
    if directory is not None:
        ttf_files = glob.glob(directory + "/*.ttf")
    else:
        ttf_files = glob.glob("*.ttf")
    if not ttf_files:
        return {"Default Font": None}
    ttf_dict = {}
    for ttf in ttf_files:
        ttf_dict[os.path.basename(ttf)] = ttf
    return ttf_dict
```

这段代码使用 Python 的 `glob` 模块来查找 GUI 文件所在目录中的所有 TrueType 字体文件，或者搜索你传入的 `directory`。如果 GUI 没有找到任何 TTF 文件，它将加载 Pillow 的默认字体。

无论发生什么，你的代码都会返回一个 Python 字典，将字体名称映射到字体文件的绝对路径。如果你的代码没有找到任何 TTF 文件，它会将 "Default Font" 映射到 `None`，以向你的代码表明没有找到字体，因此你将使用 Pillow 的默认字体。

下一个函数定义了如何保存你编辑后的图像：

```python
def save_image(values):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == values["-FILENAME-"]:
        sg.popup_error(
            "You are not allowed to overwrite the original image!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

你在前面章节的 GUI 中创建了这段代码。它可以在这里直接重用，无需任何更改。它通过一个弹出对话框询问用户新图像的名称。然后它会检查以确保用户不会覆盖他们的原始图像。如果用户试图这样做，你会通过显示错误消息来阻止这种情况发生。

否则，你通过将临时文件复制到用户选择的新位置来保存文件。

现在你准备好学习 `update_ttf_values()` 函数了：

```python
def update_ttf_values(window):
    directory = sg.popup_get_folder("Get TTF Directory")
    if directory is not None:
        ttf_files = get_ttf_files(directory)
        new_values = list(ttf_files.keys())
        window["-TTF-"].update(values=new_values, value=new_values[0])
```

这个函数从你的用户界面中的 **File** 菜单调用。当它被调用时，它会显示一个对话框，询问用户他们的 TTF 文件位于何处。如果用户按下 **Cancel**，则不会返回目录。但如果用户确实选择了一个目录并接受了对话框，那么你将调用 `get_ttf_files()`，它将搜索该文件夹中的任何 TTF 文件。然后它将更新你的 TTF 组合框的内容，以便你可以选择一个 TTF 字体应用于你的文本。

你需要回顾的最后一个函数是 `main()`：

```python
def main():
    colors = list(ImageColor.colormap.keys())
    ttf_files = get_ttf_files()
    ttf_filenames = list(ttf_files.keys())

    menu_items = [["File", ["Open Font Directory"]]]

    elements = [
        [sg.Menu(menu_items)],
        [sg.Image(key="-IMAGE-", size=(400,400))],
        create_row("Image File:", "-FILENAME-", file_types),
        [sg.Button("Load Image")],
        [sg.Text("Text:"), sg.Input(key="-TEXT-", enable_events=True)],
        [
            sg.Text("Text Position"),
            sg.Text("X:"),
            sg.Input("10", size=(5, 1), enable_events=True,
                     key="-TEXT-X-"),
            sg.Text("Y:"),
            sg.Input("10", size=(5, 1), enable_events=True,
                     key="-TEXT-Y-"),
        ],
        [
            sg.Combo(colors, default_value=colors[0], key='-COLORS-',
                     enable_events=True, readonly=True),
            sg.Combo(ttf_filenames, default_value=ttf_filenames[0],
                     key='-TTF-', enable_events=True, readonly=True),
            sg.Text("Font Size:"),
            sg.Input("12", size=(5, 1), key="-FONT_SIZE-", enable_events=True),

        ],
        [sg.Button("Save Image")],
    ]

    window = sg.Window("Draw Text GUI", elements, size=(500, 600))
```

这个函数的前三行创建了一个 `colors` 的 Python 列表和一个 `ttf_filenames` 列表。接下来，你创建一个嵌套列表，代表你的用户界面的菜单。然后你创建一个 `elements` 列表，用于布局所有用于创建用户界面的元素。一旦你有了这个，你就可以将它传递给你的 `sg.Window`，它将布局你的元素并将其显示给用户。

最后一段代码是你的用户界面的事件处理器：

```python
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in ["Load Image", "-COLORS-", "-TTF-", "-FONT_SIZE-",
                     "-TEXT-X-", "-TEXT-Y-", "-TEXT-"]:
            apply_text(values, window)
        if event == "Save Image" and values["-FILENAME-"]:
            save_image(values)
        if event == "Open Font Directory":
            update_ttf_values(window)

    window.close()

if __name__ == "__main__":
    main()
```

这里你检查用户是否关闭了窗口。如果他们关闭了，那么你就退出循环并结束程序。

下一个条件语句检查除了“保存”和菜单事件之外的所有其他事件。如果任何其他启用了事件的元素被触发，那么你将运行 `apply_text()`。这会根据你更改的设置来更新图像。

下一个条件在你完成编辑后保存图像。它将调用 `save_image()`，该函数会询问用户他们想将图像保存到哪里。

最后一个条件用于你的 **File** 菜单事件。如果用户选择“Open Font Directory”选项，它最终会调用 `update_ttf_values()`，这让你可以选择一个新的 TTF 文件夹进行搜索。

### 总结

至此，你已经很好地理解了如何使用 Pillow 绘制文本。你学会了如何完成以下所有操作：

*   绘制文本

*   加载 TrueType 字体

*   更改文本颜色

*   绘制多行文本

*   对齐文本

*   更改文本不透明度

*   了解文本锚点

*   创建文本绘制 GUI

你现在可以运用所学知识并进行实践。在你创建的用户界面中，有很多可以改进的地方，例如处理无效位置或其他错误条件。你也可以探索加载 OpenType 字体而不是 TrueType 字体。本章中有许多示例可以作为创建新应用程序的起点！

## 第 10 章 - 通道操作

Pillow 提供了一个名为 `ImageChops` 的特殊模块。该模块包含几个算术图像操作，被称为**通道操作**或“chops”。根据 Pillow 的文档，该模块可用于多种目的，包括特效、图像合成、算法绘画等。




`ImageChops`模块中的所有函数都返回一个`Image`对象。在撰写本文时，这些方法仅针对 8 位图像（即“L”或“RGB”）实现。这些函数对一张或两张图像应用不同的混合模式。你可以在[维基百科](https://en.wikipedia.org/wiki/Blend_modes)上阅读更多关于混合模式的内容。

有关`ImageChops`的更多详细信息，请参阅[文档](https://pillow.readthedocs.io/en/stable/reference/ImageChops.html)。

如果你对额外的预制操作感兴趣，可以查看`ImageOps`模块，该模块将在下一章中介绍。请注意，`ImageOps`中的操作可能是其他类型的操作，而不是额外的通道操作。

在本章中，你将学习以下内容：

*   ImageChop 别名

*   图像相加

*   使用`ImageChops.darker()`

*   使用`ImageChops.lighter()`

*   查找图像差异

*   图像反转

*   在图像上使用柔光

*   在图像上使用强光

*   图像叠加

*   创建混合 GUI

`ImageChops`中的一些函数运行起来会相对较慢，因为它们进行逐像素比较。所以请记住这一点，特别是在处理高分辨率图像并恰好使用其中一个函数时。这里不会涵盖`ImageChops`中的所有混合模式。

你将要介绍的第一个主题是`ImageChop`别名。让我们开始吧！

### ImageChop 别名

`ImageChop`模块包含 Pillow 的`Image`模块中其他函数的几个别名。以下是列表：

*   `ImageChops.blend()`是`Image.blend()`的别名

*   `ImageChops.composite()`是`Image.composite()`的别名

*   `ImageChops.duplicate()`是`Image.copy()`的别名

这些函数的工作方式与其`Image`对应函数相同，因为它们是相同的代码，只是名称不同。你已经在前面的章节中学习了这些函数，因此这里不再介绍。

你将从`ImageChops`学习的第一个函数是它的`add()`函数！

### 图像相加

`add()`函数的文档非常稀疏。你只有函数的文档字符串可以参考。这里复制如下：

```
1 def add(image1, image2, scale=1.0, offset=0):
2     """
3     Adds two images, dividing the result by scale and adding the offset. If omitted,\
4  scale defaults to 1.0, and offset to 0.0.
5 
6     out = ((image1 + image2) / scale + offset)
7     """
```

所以这似乎表明它打开两个图像并将两个图像对象相加。然后将这些图像除以`scale`量，然后加上一个`offset`。但这是什么意思呢？

维基百科有一个[答案](https://en.wikipedia.org/wiki/Blend_modes#Addition)。

它说你正在将一个图层的像素值添加到另一个图层上。但它没有提到`scale`和`offset`。

这意味着找到这个问题答案的最佳方法是尝试一些代码！但首先，你需要一些图像。你将重用 Murex shell 照片：

![](img/images----chp10----shell.png)

图 10-1：Murex Shell

你还将使用这张天际线照片：

![](img/images----chp10----skyline.png)

图 10-2：天际线

这里不要求使用相同大小的图像。但为了演示目的，最好让它们大小相同。

现在你准备好编码了。打开你的 Python 编辑器并创建一个名为`add_images.py`的新文件。然后添加以下代码：

```
 1 # add_images.py
 2 
 3 from PIL import Image, ImageChops
 4 
 5 def add_images(image_path_one, image_path_two, output_path,
 6                scale=1.0, offset=0):
 7     image_one = Image.open(image_path_one)
 8     image_two = Image.open(image_path_two)
 9     image_three = ImageChops.add(
10             image_one, image_two, scale=scale, offset=offset,
11             )
12     image_three.save(output_path)
13 
14 
15 if __name__ == "__main__":
16     add_images("shell.png", "skyline.png", "added_images.jpg")
```

此代码接收要相加的两个图像的路径以及保存结果的路径。你还可以修改`scale`和`offset`。目前，只需使用默认值。

运行此代码后，你将得到以下图像：

![](img/images----chp10----added_images.png)

图 10-3：天际线和 Shell 相加

使用`ImageChops.add()`的结果似乎是一种复合类型。如果你增加`scale`量，图像通常会变得更暗，第一张图像会稍微更透明。如果你增加`offset`，整个图像会变得更亮。

下一个要发现的函数是`ImageChops.darker()`！

### 使用`ImageChops.darker()`

`ImageChops.darker()`函数只接受两个参数。这是两个`Image`对象。然后它将逐像素比较这两个图像，并返回一个包含较暗值的新图像。

以下是函数定义：

```
1 def darker(image1, image2):
2     """
3     Compares the two images, pixel by pixel, and returns a new image containing
4     the darker values.
5 
6     out = min(image1, image2)
7     """
```

除非你在一些图像上尝试过，否则很难在脑海中想象这个函数的作用。你也将使用上一节中使用的两张图像作为此示例。

创建一个新文件并将其命名为`darken_image.py`。然后输入此代码：

```
 1 # darken_image.py
 2 
 3 from PIL import Image, ImageChops
 4 
 5 def darken(image_path_one, image_path_two, output_path):
 6     image_one = Image.open(image_path_one)
 7     image_two = Image.open(image_path_two)
 8     image_three = ImageChops.darker(image_one, image_two)
 9     image_three.save(output_path)
10 
11 
12 if __name__ == "__main__":
13     darken("shell.png", "skyline.png", "darker_image.jpg")
```

这个函数非常直接。你使用`Image.open()`打开两个图像。然后将这两个`Image`对象传递给`ImageChops.darker()`。然后它将较暗的值作为新的图像对象返回，然后你保存它。

运行此代码后，你将得到以下输出：

![](img/images----chp10----darker.png)

图 10-4：使用 ImageChops.darker()

对于你在这里使用的图像，`darken()`函数使背景变黑，并使 shell 成为图像的中心。

现在你可以了解如何使用与`darker()`相反的函数了！

### 使用`ImageChops.lighter()`

`lighter()`函数将逐像素比较两个图像对象，并返回一个包含两个图像中较亮值的新图像对象，执行与`darker()`函数相反的操作。

以下是函数的定义：

```
1 def lighter(image1, image2):
2     """
3     Compares the two images, pixel by pixel, and returns a new image containing
4     the lighter values.
5 
6     out = max(image1, image2)
7     """
```

此函数可以与`darken()`函数以相同的方式使用。你可以从上一节中获取代码并将其复制粘贴到新文件中。然后将其命名为`lighten_image.py`。

现在你需要进行一些小的编辑来尝试`lighten()`函数：

```
 1 # lighten_image.py
 2 
 3 from PIL import Image, ImageChops
 4 
 5 def lighten(image_path_one, image_path_two, output_path):
 6     image_one = Image.open(image_path_one)
 7     image_two = Image.open(image_path_two)
 8     image_three = ImageChops.lighter(image_one, image_two)
 9     image_three.save(output_path)
10 
11 
12 if __name__ == "__main__":
13     lighten("shell.png", "skyline.png", "lighter_image.jpg")
```

在这里，你将自定义函数重命名为`lighten()`。然后将`ImageChops.darker()`更改为`ImageChops.lighter()`。就是这样！

运行代码，你将得到以下图像：

![](img/images----chp10----lighter.png)

图 10-5：使用 ImageChops.lighter()




这次背景仍然在图像中，看起来很像混合图像的效果。不过，在这里你无法控制图像的透明度。

现在让我们学习如何比较两张图像以找出它们之间的差异。

### 查找图像中的差异

有时你可能想要或需要知道图像是否发生了变化。例如，你可能需要编写一个测试，检查你的应用程序是否每次以相同的方式绘制某些内容。一种检查方法是获取一个已知良好的输出，并验证在添加新功能或重构代码时，应用程序的输出是否没有改变。

一种方法是使用 Pillow 的 `ImageChops.difference` 函数。

你不能使用之前使用的图像，因为它们完全不同，使得这种比较毫无意义。相反，你将使用这张蝴蝶的图片：

![](img/images----chp10----butterfly.png)

图 10-6：蝴蝶

为了使比较更有趣一些，你可以使用这张叠加了标志的蝴蝶图片：

![](img/images----chp10----butterfly_watermark.png)

图 10-7：带水印的蝴蝶

这些图像位于本书的 GitHub 仓库中。

以下是 `difference()` 函数的代码定义：

```
def difference(image1, image2):
    """
    Returns the absolute value of the pixel-by-pixel difference between the two
    images.

    out = abs(image1 - image2)
    """
```

如你所见，它接收两张图像，然后将一张减去另一张。接着，它尝试对结果应用绝对值。实际情况比这更复杂一些，但这就是文档字符串描述的大致思路。你可以在 [Wikipedia](https://en.wikipedia.org/wiki/Blend_modes#Difference) 上阅读更多相关信息。

现在创建一个名为 `diff_image.py` 的新文件，并添加以下代码：

```
# diff_image.py

from PIL import Image, ImageChops

def diff(image_path_one, image_path_two, output_path):
    image_one = Image.open(image_path_one)
    image_two = Image.open(image_path_two)
    image_three = ImageChops.difference(image_one, image_two)
    image_three.save(output_path)


if __name__ == "__main__":
    diff("yellow_butterfly.jpg", "watermarked_butterfly.jpg",
         "diff_image.jpg")
```

在这里，你传入了蝴蝶图像以及带水印的蝴蝶图像。你还告诉你的函数 `diff()` 将输出保存到哪里。

当你运行这段代码时，你将得到以下输出：

![](img/images----chp10----diff.png)

图 10-8：应用 `ImageChops.difference()` 后的图像

结果图像中的黑色部分代表两张图像之间相同的像素。水印只存在于其中一张图像中，因此它在输出中被高亮显示。如果图像只有几个像素不同，可能很难看出差异在哪里。在这种情况下，你可能需要编写一些额外的代码使其更明显。

现在让我们继续学习如何使用 `ImageChops` 反转图像！

### 反转图像

反转图像的概念可能有几种含义。一种可能的含义是翻转图像。然而，在本章中，你使用的是 `ImageChops`，这意味着你正在进行通道操作。在这种情况下，它意味着你正在反转颜色或创建图像的负片。

以下是 `invert()` 函数的定义：

```
def invert(image):
    """
    Invert an image (channel).

    out = MAX - image
    """
```

它接收一个图像对象，并通过一些操作来反转图像。

在这个例子中，你将重用这张可爱的蝴蝶图片：

![](img/images----chp10----butterfly.png)

图 10-9：蝴蝶

创建一个新文件并命名为 `invert_image.py`。然后将以下代码添加到你的文件中：

```
# invert_image.py

from PIL import Image, ImageChops

def invert(image_path, output_path):
    image = Image.open(image_path)
    inverted_image = ImageChops.invert(image)
    inverted_image.save(output_path)


if __name__ == "__main__":
    invert("yellow_butterfly.jpg", "inverted.jpg")
```

你的代码比本章前面的示例简单一些。这是因为你只处理一张图像，而不是两张。

当你运行代码时，你将得到这个结果：

![](img/images----chp10----inverted.png)

图 10-10：蝴蝶

`ImageChop.invert()` 函数不提供任何对反转过程的控制。但它确实为你提供了一种创建图像负片版本的简便方法。

现在让我们学习如何使用 `ImageChops.soft_light()`！

### 在图像上使用柔光

`ImageChops.soft_light()` 函数的文档非常简略。它基本上就是你在函数定义中看到的内容。

以下是它的定义，以便你了解它的功能：

```
def soft_light(image1, image2):
    """
    Superimposes two images on top of each other using the Soft Light algorithm
    """
```

嗯，这信息量不大。不过，[Wikipedia](https://en.wikipedia.org/wiki/Blend_modes#Soft_Light) 上有一篇关于其含义的不错的文章。

首先，“柔光”是一种混合技术。它与**叠加**最密切相关。根据上面的链接，有几种不同的柔光算法。很难说 Pillow 使用的是哪一种。但似乎无论你使用哪一种，它都提供伽马校正。伽马是一种用于编码和解码图像中亮度的操作。

如果你想深入研究细节，该 URL 中提到了一些数学算法。

要了解如何自己应用柔光算法，请创建一个新文件并命名为 `apply_soft_light.py`。然后将以下代码添加到你的新文件中：

```
# apply_soft_light.py

from PIL import Image, ImageChops

def soft_light(image_path_one, image_path_two, output_path):
    image_one = Image.open(image_path_one)
    image_two = Image.open(image_path_two)
    image_three = ImageChops.soft_light(image_one, image_two)
    image_three.save(output_path)


if __name__ == "__main__":
    soft_light("shell.png", "skyline.png", "soft_light.jpg")
```

这段代码接收两个图像路径和一个输出路径。然后你创建两个 `Image` 对象并将它们传递给 `ImageChops.soft_light()`。最后，你保存结果。

你正在对图像应用混合滤镜。以下是结果：

![](img/images----chp10----soft_light.png)

图 10-11：应用柔光

这看起来不错。你应该尝试用几对不同的图像来测试，看看你会得到什么。

现在你准备好学习“强光”了。

### 在图像上使用强光

强光算法是**正片叠底**和**滤色**的组合。正片叠底是一种混合模式，它将顶层每个像素的 RGB 通道数字与底层对应像素的值相乘。另一方面，滤色是一种混合模式，它获取两个图层，将它们反转，相乘，然后再次反转。你可以在 [Wikipedia](https://en.wikipedia.org/wiki/Blend_modes#Multiply_and_Screen) 上阅读更多相关信息。

Pillow 的定义完全没有描述这一点：

```
def hard_light(image1, image2):
    """
    Superimposes two images on top of each other using the Hard Light algorithm
    """
```

你从中只能得到的信息是，它听起来像是一种混合技术。所以再次强调，最好编写一些代码来看看它是如何工作的。

对于这个例子，创建一个名为 `apply_hard_light.py` 的文件，并填入以下内容：



# apply_hard_light.py

```python
from PIL import Image, ImageChops

def hard_light(image_path_one, image_path_two, output_path):
    image_one = Image.open(image_path_one)
    image_two = Image.open(image_path_two)
    image_three = ImageChops.hard_light(image_one, image_two)
    image_three.save(output_path)

if __name__ == "__main__":
    hard_light("shell.png", "skyline.png", "hard_light.jpg")
```

这段代码的工作方式与你在上一节创建的函数相同。唯一的区别在于输出结果。

结果如下：

![](img/images----chp10----hard_light.png)

图 10-12：应用强光效果

看起来有所不同。正如所有混合技术或滤镜一样，美在观者眼中。如果你喜欢它，那么你可能想用其他图像尝试一下。

现在让我们去了解如何使用叠加！

### 叠加图像

柔光算法产生的效果与叠加非常相似。Pillow 的定义是，它使用“叠加”算法将两张图像叠加在一起。

你可以在这里看到代码定义：

```python
def overlay(image1, image2):
    """
    Superimposes two images on top of each other using the Overlay algorithm
    """
```

`叠加`是`正片叠底`和`滤色`的组合，尽管它与“强光”算法的组合方式略有不同。即使是[维基百科](https://en.wikipedia.org/wiki/Blend_modes#Overlay)也没有解释其中的区别。

即使它解释了，那也不意味着 Pillow 一定会遵循维基百科的说法。所以，要找出这种混合模式的作用，创建一个新文件并将其命名为 `apply_overlay.py`。然后输入以下代码：

```python
# apply_overlay.py

from PIL import Image, ImageChops

def overlay(image_path_one, image_path_two, output_path):
    image_one = Image.open(image_path_one)
    image_two = Image.open(image_path_two)
    image_three = ImageChops.overlay(image_one, image_two)
    image_three.save(output_path)

if __name__ == "__main__":
    overlay("shell.png", "skyline.png", "overlay.jpg")
```

当你运行这段代码时，它会将两张图像叠加，你会得到一张新图像。你的新图像将如下所示：

![](img/images----chp10----overlay.png)

图 10-13：叠加图像

如果你将此输出与你编写的“柔光”代码的输出进行比较，你会看到它们非常相似。叠加效果稍微亮一些，但两者的背景几乎相同。

与所有这些不同的混合模式一样，最好使用不同的图像进行尝试，看看哪种能提供你想要的效果类型。

为了使这更容易，在下一节中，你将创建一个简单的 GUI，让你尝试这些混合技术。

### 创建混合 GUI

混合图像很有趣，但很难想象输出会是什么样子。所以在本节中，你将运用本章所学的知识，为你创建的模块包裹一个图形用户界面（GUI）。这将让你能够实时尝试不同的图像并混合它们，从而看到输出的样子。

完成后，你的用户界面将如下所示：

![](img/images----chp10----imagechops_gui.png)

图 10-14：ImageChops GUI

现在再次打开你的 Python 编辑器，创建一个名为 `imagechops_gui.py` 的新文件。然后输入以下代码：

```python
# imagechops_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from add_images import add_images
from apply_hard_light import hard_light
from apply_overlay import overlay
from apply_soft_light import soft_light
from darken_image import darken
from diff_image import diff
from invert_image import invert
from lighten_image import lighten
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Addition": add_images,
    "Darken": darken,
    "Lighten": lighten,
    "Difference": diff,
    "Negative": invert,
    "Hard Light": hard_light,
    "Soft Light": soft_light,
    "Overlay": overlay,
    }

def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file_one = values["-FILENAME_ONE-"]
    image_file_two = values["-FILENAME_TWO-"]
    if os.path.exists(image_file_one):
        shutil.copy(image_file_one, tmp_file)
        if selected_effect in ["Normal", "Negative"]:
            effectsselected_effect
        elif os.path.exists(image_file_two):
            effectsselected_effect
        elif selected_effect not in ["Normal", "Negative"]:
            sg.popup(
                "You need both images selected to apply this effect!",
                )
            return

        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))

def create_row(label, key, file_types):
    return [
        sg.Text(label),
        sg.Input(size=(25, 1), key=key),
        sg.FileBrowse(file_types=file_types),
        ]

def save_image(*filenames):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename in filenames:
        sg.popup_error(
            "You are not allowed to overwrite the original images!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")

def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        create_row("Image File 1:", "-FILENAME_ONE-", file_types),
        [sg.Button("Load Image")],
        create_row("Image File 2:", "-FILENAME_TWO-", file_types),
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True,
                ),
        ],
        [sg.Button("Save")],
        ]

    window = sg.Window("ImageChops GUI", layout, size=(450, 600))

    events = ["Load Image", "-FILENAME_TWO-", "-EFFECTS-"]
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in events:
            apply_effect(values, window)
        filename_one = values["-FILENAME_ONE-"]
        filename_two = values["-FILENAME_TWO-"]
        if event == "Save" and filename_one:
            save_image(filename_one, filename_two)

    window.close()

if __name__ == "__main__":
    main()
```

这里有很多行代码。你将分小块、易于理解的部分来逐一讲解这段代码。

这是第一部分：



# imagechops_gui.py

```python
import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from add_images import add_images
from apply_hard_light import hard_light
from apply_overlay import overlay
from apply_soft_light import soft_light
from darken_image import darken
from diff_image import diff
from invert_image import invert
from lighten_image import lighten
from PIL import Image, ImageTk

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]

tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Addition": add_images,
    "Darken": darken,
    "Lighten": lighten,
    "Difference": diff,
    "Negative": invert,
    "Hard Light": hard_light,
    "Soft Light": soft_light,
    "Overlay": overlay,
    }
```

这段代码展示了你将需要的所有导入。导入很多，因为你在本章中创建了许多模块。

还有三个你创建的变量：

*   `file_types` - 要加载或保存的文件类型

*   `tmp_file` - 用于保存中间图像的临时文件

*   `effects` - 一个包含要应用于图像的通道操作函数的字典

现在你已准备好继续编写 `apply_effect()` 函数：

```python
def apply_effect(values, window):
    selected_effect = values["-EFFECTS-"]
    image_file_one = values["-FILENAME_ONE-"]
    image_file_two = values["-FILENAME_TWO-"]
    if os.path.exists(image_file_one):
        shutil.copy(image_file_one, tmp_file)
        if selected_effect in ["Normal", "Negative"]:
            effectsselected_effect
        elif os.path.exists(image_file_two):
            effectsselected_effect
        elif selected_effect not in ["Normal", "Negative"]:
            sg.popup(
                "You need both images selected to apply this effect!",
                )
            return

        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        window["-IMAGE-"].update(data=bio.getvalue(), size=(400,400))
```

如果你一直从头到尾阅读本书，这个函数应该看起来很熟悉。这里你提取了当前选定的效果以及要使用的两个图像路径。此外，你还做了一些额外的检查。

首先，你检查效果是否为“Negative”（反相）。在这种情况下，你只能将选定的两个图像文件之一传递给函数。对于这段代码，你选择了第一个文件作为要反相的文件。

下一个 `elif` 语句检查 `image_file_two` 文件是否存在。如果存在，则调用指定的通道操作效果。

最后一个 `elif` 语句仅在第二个图像文件不存在且用户选择了“Normal”或“Negative”以外的效果时运行。这些是仅使用第一个图像就能运行的唯一效果。如果他们尝试仅用一张图像运行混合效果，将无法工作。因此，你向用户显示警告并阻止他们这样做。

接下来要查看的函数是 `create_row()`：

```python
def create_row(label, key, file_types):
    return [
        sg.Text(label),
        sg.Input(size=(25, 1), key=key),
        sg.FileBrowse(file_types=file_types),
        ]
```

这里你创建了三个元素，它们构成了用户界面中的一个水平行。这些元素包括一个标签（`sg.Text`）、一个文本输入框（`sg.Input`）和一个文件浏览按钮（`sg.FileBrowse`）。

现在你可以将注意力转向 `save_image()` 函数：

```python
def save_image(*original_filenames):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename in original_filenames:
        sg.popup_error(
            "You are not allowed to overwrite the original image!",
            )
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")
```

此函数弹出一个对话框，询问用户将新文件保存到何处。如果用户尝试覆盖两个原始文件之一，你会显示一个弹出消息，告诉他们不允许这样做。

否则，你将新文件复制到他们选择的位置。

最后一个要了解的函数是 `main()`：

```python
def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        create_row("Image File 1:", "-FILENAME_ONE-", file_types),
        [sg.Button("Load Image")],
        create_row("Image File 2:", "-FILENAME_TWO-", file_types),
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names, default_value="Normal", key="-EFFECTS-",
                enable_events=True, readonly=True
                ),
        ],
        [sg.Button("Save")],
        ]

    window = sg.Window("ImageChops GUI", layout, size=(450, 600))
```

`main()` 的前半部分定义了你的用户界面。`effect_names` 是一个 Python 列表，来自你在代码开头创建的 `effects` 字典。然后你创建了构成用户界面的各种元素。

完成后，你将该 `elements` 列表传递给 `sg.Window`，它将布局你的界面。

以下是 `main()` 的其余部分：

```python
    events = ["Load Image", "-FILENAME_TWO-", "-EFFECTS-"]
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event in events:
            apply_effect(values, window)
        filename_one = values["-FILENAME_ONE-"]
        filename_two = values["-FILENAME_TWO-"]
        if event == "Save" and filename_one:
            save_image(filename_one, filename_two)

    window.close()


if __name__ == "__main__":
    main()
```

这是你的图形用户界面的事件处理器。如果用户关闭窗口，它将退出事件循环并关闭图形用户界面。如果用户更改了任一图像或选择了不同的混合效果，那么你将调用 `apply_effect()` 并相应地更新显示。

最后一个条件语句检查用户是否按下了“保存”按钮，并且第一个文件名文本控件中是否有值。如果这两个条件都为真，那么你调用 `save_image()`。

### 总结

你在本章中学到了很多。`ImageChops` 模块有很多好东西。你可以用这个模块做很多事情！

你在本章中涵盖了这些主题：

*   ImageChop 别名

*   添加图像

*   使用 `ImageChops.darker()`

*   使用 `ImageChops.lighter()`

*   查找图像差异

*   反相图像

*   在图像上使用柔光

*   在图像上使用强光

*   叠加图像

*   创建混合图形用户界面

这是很多信息，但你甚至没有涵盖 `ImageChops` 的所有功能。你应该查看文档以了解其他部分。它们的工作方式与这里已经涵盖的函数非常相似。

一个好的挑战是围绕这些其他函数创建一些代码，并将它们添加到你的用户界面中。你也可以更新用户界面，如果两张图像都存在，则反相它们。或者添加一个按钮来交换两个文件选择，并查看这是否会影响通道操作效果。

## 第 11 章 - ImageOps 模块

Pillow 的 `ImageOps` 模块充满了“现成的”图像处理操作，你可以将它们应用于你的图像。文档说这个模块有些实验性，大多数函数只适用于“L”和“RGB”模式。



如果您需要更多信息，请查阅完整的[文档](https://pillow.readthedocs.io/en/stable/reference/ImageOps.html)。

在本章中，您将学习以下内容：

*   应用自动对比度
*   为照片着色
*   为图像添加填充
*   添加边框
*   移除边框
*   缩放图像
*   直方图均衡化
*   调整图像尺寸与裁剪
*   翻转图像
*   镜像图像
*   反转图像
*   色调分离图像
*   曝光过度图像
*   使用 Exif 方向信息转置图像
*   创建 ImageOps 图形用户界面

需要涵盖的主题很多。请做好准备，这可能需要一些时间！

您将学习的第一个主题是应用自动对比度。

### 应用自动对比度

`autocontrast()`函数的目的是最大化或规范化图像的对比度。它通过获取图像的直方图，并移除最亮和最暗像素的`cutoff`百分比来实现这一点。然后，它重新映射图像，使最暗的像素变为黑色（0），最亮的像素变为白色（255）。

以下是官方函数定义：

```
def autocontrast(image, cutoff=0, ignore=None, mask=None):
    """
    Maximize (normalize) image contrast. This function calculates a
    histogram of the input image (or mask region), removes ``cutoff`` percent of the
    lightest and darkest pixels from the histogram, and remaps the image
    so that the darkest pixel becomes black (0), and the lightest
    becomes white (255).

    :param image: The image to process.
    :param cutoff: The percent to cut off from the histogram on the low and
                   high ends. Either a tuple of (low, high), or a single
                   number for both.
    :param ignore: The background pixel value (use None for no background).
    :param mask: Histogram used in contrast operation is computed using pixels
                 within the mask. If no mask is given the entire image is used
                 for histogram computation.
    :return: An image.
    """
```

您可以看到，除了为直方图添加`cutoff`之外，您还可以告诉`autocontrast()`忽略指定的背景像素值并提供一个`mask`。要了解如何使用`autocontrast()`，您需要一张图像。

您可以使用这张可以在本书的[GitHub 代码仓库](https://github.com/driscollis/image_processing_with_python)中找到的可爱小鸭照片：

![](img/images----chp11----ducklings.png)

图 11-1：小鸭

现在，启动您的 Python 编辑器，创建一个名为`apply_autocontrast.py`的新文件。然后输入以下代码：

```
# apply_autocontrast.py

from PIL import Image, ImageOps


def autocontrast(image_path, output_path, cutoff=0, ignore=None):
    image = Image.open(image_path)
    converted_image = ImageOps.autocontrast(image, cutoff, ignore)
    converted_image.save(output_path)


if __name__ == "__main__":
    autocontrast("ducklings.jpg", "autocontrast.jpg", cutoff=0.5)
```

您全新的代码允许您更改传递给`autocontrast()`的`cutoff`和`ignore`值。在此示例中，您将`cutoff`设置为`0.5`。

运行此代码后，您将得到以下输出：

![](img/images----chp11----autocontrast.png)

图 11-2：应用自动对比度后的小鸭

尝试一下，看看效果如何。尝试将参数设置为不同的值，看看输出是否会如您所预期的那样变化。

让我们继续学习如何为照片着色！

### 为照片着色

Pillow 提供了一个用于为灰度图像着色的函数。然而，这个着色函数不使用神经网络或其他类型的机器学习。相反，它接受一个“黑色”和“白色”颜色，并尝试根据您设置的黑白颜色为灰度图像着色。您还可以添加一个“中间”颜色来帮助微调着色效果。

以下是官方的`colorize()`定义：

```
def colorize(image, black, white, mid=None, blackpoint=0, whitepoint=255, midpoint=127):
    """
    Colorize grayscale image.
    This function calculates a color wedge which maps all black pixels in
    the source image to the first color and all white pixels to the
    second color. If ``mid`` is specified, it uses three-color mapping.
    The ``black`` and ``white`` arguments should be RGB tuples or color names;
    optionally you can use three-color mapping by also specifying ``mid``.
    Mapping positions for any of the colors can be specified
    (e.g. ``blackpoint``), where these parameters are the integer
    value corresponding to where the corresponding color should be mapped.
    These parameters must have logical order, such that
    ``blackpoint <= midpoint <= whitepoint`` (if ``mid`` is specified).

    :param image: The image to colorize.
    :param black: The color to use for black input pixels.
    :param white: The color to use for white input pixels.
    :param mid: The color to use for midtone input pixels.
    :param blackpoint: an int value [0, 255] for the black mapping.
    :param whitepoint: an int value [0, 255] for the white mapping.
    :param midpoint: an int value [0, 255] for the midtone mapping.
    :return: An image.
    """
```

`colorize()`函数还有其他几个参数，可用于帮助调整着色效果。如果您的照片很简单，只包含一两种颜色，这个函数可能就足够好了。

但是，如果您的照片有多种颜色，您应该考虑使用 OpenCV、Keras 或其他解决方案。

回到第 2 章，您将一张帝王蝶幼虫的图像转换为灰度图：

![](img/images----chp11----monarch_gray.png)

图 11-3：灰度帝王蝶幼虫

您可以使用此图像来尝试`colorize()`函数。首先，创建一个新文件并将其命名为`apply_colorize.py`。然后输入以下代码：

```
# apply_colorize.py

from PIL import Image, ImageOps


def colorize(image_path, output_path, black, white):
    image = Image.open(image_path)
    converted_image = ImageOps.colorize(image, black, white)
    converted_image.save(output_path)


if __name__ == "__main__":
    colorize("gray_caterpillar.jpg", "color_caterpillar.jpg",
             black="green", white="white")
```

这是尝试为照片着色。运行此代码后，您将得到以下结果：

![](img/images----chp11----color_caterpillar.png)

图 11-4：着色后的帝王蝶幼虫

这添加了一个漂亮的绿色叠加层，但并没有真正为照片着色。原因是 Pillow 没有使用训练好的模型，因此需要您不断调整，直到获得想要的效果。

现在，您已准备好学习如何为图像添加填充。

### 为图像添加填充

`ImageOps.pad()`函数用于创建图像的调整尺寸和填充版本。它将扩展以填充传递给它的所需宽高比和尺寸。其作用是，如果新图像无法适应新尺寸，它将添加边框。

以下是函数定义，以便您查看`pad()`接受的所有参数：



#### 图像处理：填充、边框与缩放

#### 填充图像

`pad()` 函数的默认参数设置是合理的。请注意，`color` 参数默认为 `None`，这对应于黑色。如果你想使用其他颜色，可以传递一个颜色元组、整数或支持的颜色名称。

在本节中，你将使用这张图片：

![](img/images----chp11----flowers.png)

图 11-5：花朵

现在，请创建一个新文件，命名为 `apply_padding.py`，然后输入以下代码：

```python
# apply_padding.py

from PIL import Image, ImageOps


def pad(image_path, output_path, size):
    image = Image.open(image_path)
    converted_image = ImageOps.pad(image, size=size, color="red")
    converted_image.save(output_path)


if __name__ == "__main__":
    pad("flowers.jpg", "flowers_padded.jpg", size=(1200, 600))
```

在这个示例中，你将默认的背景颜色更改为“红色”，并将文件尺寸设置为 1200 x 600 像素。`pad()` 函数会调整图像大小以适应这些尺寸，同时保持图像的宽高比。

运行此代码后，你将得到以下结果：

![](img/images----chp11----flowers_padded.png)

图 11-6：填充后的花朵

效果不错！你应该用你自己的几张照片试试这段代码。

现在，是时候学习一个密切相关的函数 `expand()` 了。

#### 添加边框

`expand()` 函数的命名相当不恰当。它的明确目的是为图像添加边框。令人惊讶的是，它没有被命名为类似 `add_border()` 的名字。

以下是该函数的定义：

```python
def expand(image, border=0, fill=0):
    """
    Add border to the image

    :param image: The image to expand.
    :param border: Border width, in pixels.
    :param fill: Pixel fill value (a color value).  Default is 0 (black).
    :return: An image.
    """
```

`expand()` 函数接受一个 `image` 对象、`border` 宽度（以像素为单位）以及边框的颜色（`fill`）。然后，它返回一个添加了新边框的新图像对象。

你可以通过创建一个新文件并将其命名为 `apply_expand.py` 来了解其工作原理。然后添加以下代码：

```python
# apply_expand.py

from PIL import Image, ImageOps


def expand(image_path, output_path, border, fill):
    image = Image.open(image_path)
    converted_image = ImageOps.expand(image, border, fill)
    converted_image.save(output_path)


if __name__ == "__main__":
    expand("flowers.jpg", "flower_border.jpg", border=100, fill="yellow")
```

在这里，你传入了 100 像素的边框宽度，并告诉 Pillow 你希望边框是黄色的。

运行此代码后，你将得到以下图像：

![](img/images----chp11----border.png)

图 11-7：带边框的花朵

你可以使用 Pillow 中包含的任何预定义颜色名称。或者，你也可以传入一个 RGB 元组，以更精细地控制边框颜色。试试看，看看你的图像配上漂亮的新边框效果如何！

现在，让我们了解如何使用 `ImageOps` 移除边框！

#### 移除边框

Pillow 的 `ImageOps` 模块也支持移除边框。你可以使用 `crop()` 方法来实现。

以下是其定义：

```python
def crop(image, border=0):
    """
    Remove border from image.  The same amount of pixels are removed
    from all four sides.  This function works on all image modes.

    .. seealso:: :py:meth:`~PIL.Image.Image.crop`

    :param image: The image to crop.
    :param border: The number of pixels to remove.
    :return: An image.
    """
```

这个函数比 `expand()` 函数简单一些。`crop()` 函数接受两个参数：`image` 对象和 `border`。`border` 是你想要从所有边移除的像素数。

你可以使用上一个示例中创建的图像 `flower_border.jpg` 来测试这个功能。

创建一个新文件，命名为 `apply_crop.py`，然后输入以下代码：

```python
# apply_crop.py

from PIL import Image, ImageOps

def crop(image_path, output_path, border):
    image = Image.open(image_path)
    converted_image = ImageOps.crop(image, border)
    converted_image.save(output_path)


if __name__ == "__main__":
    crop("flower_border.jpg", "flower_no_border.jpg", border=100)
```

这段代码将接收你带有黄色边框的花朵照片，并移除边框。照片现在应该看起来像原始的花朵照片。你也可以使用此方法裁剪掉规则的像素。它不在乎那里是否有边框。

现在，你已经准备好学习如何缩放图像了。

#### 缩放图像

`ImageOps` 模块提供了一个 `scale()` 函数。缩放是在保持宽高比（即不拉伸照片）的同时放大或缩小图像的过程。

以下是 Pillow 对 `scale()` 的定义：

```python
def scale(image, factor, resample=Image.BICUBIC):
    """
    Returns a rescaled image by a specific factor given in parameter.
    A factor greater than 1 expands the image, between 0 and 1 contracts the
    image.

    :param image: The image to rescale.
    :param factor: The expansion factor, as a float.
    :param resample: What resampling method to use. Default is
                     :py:attr:`PIL.Image.BICUBIC`. See :ref:`concept-filters`.
    :returns: An :py:class:`~PIL.Image.Image` object.
    """
```

如果你将 `factor` 设置为 0 到 1 之间的值，图像将被缩小。例如，如果你选择 **0.2**，它会将图像缩小到 20%（即缩小 80%）。如果你将 `factor` 设置为大于 1 的值，它会将图像放大。例如，如果你将值设置为 **1.5**，Pillow 将获取图像的宽度和高度，并将图像放大 1.5 倍（即增大 50%）。

Pillow 允许你将 `resample` 参数设置为 `Image.BICUBIC` 以外的值。图像重采样是指算法改变图像中像素数量的过程。Pillow 支持以下重采样类型：`PIL.Image.NEAREST`、`PIL.Image.BILINEAR`、`PIL.Image.BICUBIC` 和 `PIL.Image.ANTIALIAS`。

**请注意，如果你放大图像，结果可能比原始图像更模糊，因为你实际上是在向图像中添加原本不存在的新像素。**

要了解其工作原理，请创建一个名为 `apply_scale.py` 的新文件，然后输入以下代码：

```python
# apply_scale.py

from PIL import Image, ImageOps


def scale(image_path, output_path, factor):
    image = Image.open(image_path)
    converted_image = ImageOps.scale(image, factor)
    converted_image.save(output_path)


if __name__ == "__main__":
    scale("flowers.jpg", "flower_scaled.jpg", factor=0.6)
```



在本例中，你将把 `factor` 设置为 `0.6`，这将使图像尺寸缩小 40%。缩小后的图像看起来与原图相同，但其尺寸会大大减小。文件大小也会有所不同。

现在你可以继续学习如何使用直方图来均衡化照片了！

### 均衡化直方图

Pillow 的 `ImageOps` 模块中有一个有趣的函数，名为 `equalize()`。该函数接受一个图像和一个可选的 `mask` 参数。它将使用图像的直方图来均衡化图像。这意味着它将利用直方图在输出图像中创建灰度值的均匀分布。

以下是该函数的定义，以便你了解如何调用它：

```
def equalize(image, mask=None):
    """
    Equalize the image histogram. This function applies a non-linear
    mapping to the input image, to create a uniform
    distribution of grayscale values in the output image.

    :param image: The image to equalize.
    :param mask: An optional mask.  If given, only the pixels selected by
                 the mask are included in the analysis.
    :return: An image.
    """
```

在本例中，你将重用之前的花朵图像。这里再次提供以供参考：

![](img/images----chp11----flowers.png)

图 11-8：花朵

现在创建一个新文件，命名为 `apply_equalize.py`。然后添加以下代码：

```
# apply_equalize.py

from PIL import Image, ImageOps


def equalize(image_path, output_path):
    image = Image.open(image_path)
    converted_image = ImageOps.equalize(image)
    converted_image.save(output_path)


if __name__ == "__main__":
    equalize("flowers.jpg", "flowers_equalized.jpg")
```

这段代码将接收你的图像，提取图像的直方图，然后用它来均衡化照片。说起来容易，但想象起来有点难。

不过，如果你运行这段代码，你会看到结果如下所示：

![](img/images----chp11----equalized.png)

图 11-9：应用均衡化后的花朵

图像比之前更苍白，不那么鲜艳。但也不算差。你应该在其他一些照片上尝试这段代码，以感受它的效果。

现在你准备好学习如何一步到位地调整照片大小和裁剪了！

### 调整图像大小与裁剪

`fit()` 函数有点像是 `crop()` 和 `scale()` 的结合。它将使用你传入的 `size` 来调整传入的 `image` 对象的大小。你可以使用 `bleed` 来控制边框移除。`centering` 参数告诉 Pillow 图像的中心在哪里。如果你改变图像的“中心”，裁剪方式也会不同。

以下是该函数的签名：

```
def fit(image, size, method=Image.BICUBIC, bleed=0.0, centering=(0.5, 0.5)):
    """
    Returns a sized and cropped version of the image, cropped to the
    requested aspect ratio and size.

    This function was contributed by Kevin Cazabon.

    :param image: The image to size and crop.
    :param size: The requested output size in pixels, given as a
                 (width, height) tuple.
    :param method: What resampling method to use. Default is
                   :py:attr:`PIL.Image.BICUBIC`. See :ref:`concept-filters`.
    :param bleed: Remove a border around the outside of the image from all
                  four edges. The value is a decimal percentage (use 0.01 for
                  one percent). The default value is 0 (no border).
                  Cannot be greater than or equal to 0.5.
    :param centering: Control the cropping position.  Use (0.5, 0.5) for
                      center cropping (e.g. if cropping the width, take 50% off
                      of the left side, and therefore 50% off the right side).
                      (0.0, 0.0) will crop from the top left corner (i.e. if
                      cropping the width, take all of the crop off of the right
                      side, and if cropping the height, take all of it off the
                      bottom).  (1.0, 0.0) will crop from the bottom left
                      corner, etc. (i.e. if cropping the width, take all of the
                      crop off the left side, and if cropping the height take
                      none from the top, and therefore all off the bottom).
    :return: An image.
    """
```

这个文档字符串写得很好，解释了每个参数的用途。在本例中，你将再次使用花朵照片。

要了解其工作原理，请创建一个名为 `apply_fit.py` 的文件，并将以下代码添加到新文件中：

```
# apply_fit.py

from PIL import Image, ImageOps


def fit(image_path, output_path, size, centering=(0.5, 0.5)):
    image = Image.open(image_path)
    converted_image = ImageOps.fit(image, size, centering=centering)
    converted_image.save(output_path)


if __name__ == "__main__":
    fit("flowers.jpg", "flowers_fitted.jpg", size=(400, 400))
```

这段代码将允许你设置输出图像的大小以及改变图像的中心。你将 `size` 参数设置为 400x400 像素。你将 `centering` 保持其默认值以进行居中裁剪。

当你运行这段代码时，你的新图像将如下所示：

![](img/images----chp11----fitted.png)

图 11-10：应用 `fit()` 后的花朵

你的代码裁剪掉了图像的左右两侧。现在回去将 `centering` 设置为 `(1.0, 0.0)`。

现在当你运行代码时，`fit()` 将从左下角开始裁剪，你的结果将如下所示：

![](img/images----chp11----fitted_center.png)

图 11-11：应用 `fit()` 和 `centering=(1.0, 0.0)` 后的花朵

你应该尝试一些其他的 `centering` 设置，以便更好地理解它们的工作原理。

下一个要学习的主题是如何使用 `ImageOps` 翻转图像！

### 翻转图像

Pillow 的 `ImageOps` 模块提供了一个 `flip()` 函数，可以将图像从上到下垂直翻转。在第 5 章中，你学习了如何使用 `transpose()` 来翻转图像。这里的思路相同，只是代码稍微少一点。

该函数的定义很直接：

```
def flip(image):
    """
    Flip the image vertically (top to bottom).

    :param image: The image to flip.
    :return: An image.
    """
```

如果你碰巧倒立着拍了一张照片，可能会用到这样的函数。或者，更可能的情况是，如果你把相机倒过来拍照了。当然，有些人为了艺术目的喜欢翻转图像。

在本例中，你将重用本章开头使用的小鸭子照片：

![](img/images----chp11----ducklings.png)

图 11-12：小鸭子

现在要翻转这些鸭子，你需要创建一个新文件，命名为 `apply_flip.py`。然后在新文件中输入以下代码：

```
# apply_flip.py

from PIL import Image, ImageOps


def flip(image_path, output_path):
    image = Image.open(image_path)
    converted_image = ImageOps.flip(image)
    converted_image.save(output_path)


if __name__ == "__main__":
    flip("ducklings.jpg", "ducklings_flipped.jpg")
```

这段代码简单地接收输入 `image_path` 和新翻转图像的 `output_path`。

当你运行这段代码时，你的鸭子将被翻转：

![](img/images----chp11----flipped.png)

图 11-13：翻转后的小鸭子

拿出一些你最喜欢的照片，给它们一个新的方向。也许它会让一张平淡的照片看起来更有吸引力。至少，这是一个话题的开始！

下一个函数与 `flip()` 类似，不同的是它会镜像图像而不是翻转它。

### 镜像图像



`ImageOps`模块还包含一个`mirror()`函数。这等同于在`image`对象上调用`transpose(Image.FLIP_LEFT_RIGHT)`，该方法在第 5 章中已经介绍过。

以下是官方定义签名：

```
def mirror(image):
    """
    Flip image horizontally (left to right).

    :param image: The image to mirror.
    :return: An image.
    """
```

此函数的工作方式与`flip()`函数非常相似，不同之处在于它水平翻转图像，而不是垂直翻转。你可以使用上一节编写的代码，创建一个名为`apply_mirror.py`的新文件，并将代码粘贴进去。

然后修改代码，使其调用`mirror()`函数：

```
# apply_mirror.py

from PIL import Image, ImageOps


def mirror(image_path, output_path):
    image = Image.open(image_path)
    converted_image = ImageOps.mirror(image)
    converted_image.save(output_path)


if __name__ == "__main__":
    mirror("ducklings.jpg", "ducklings_mirrored.jpg")
```

你还需要将函数名更改为`mirror()`，以与`ImageOps`中的函数保持一致，并保持所有命名统一。

运行此代码时，你会看到鸭子现在被镜像了，而不是翻转了：

![](img/images----chp11----mirrored.png)

图 11-14：镜像的小鸭子

这个输出正是你对镜像图像效果的预期。你可以自己尝试一下，看看效果如何。

现在，你将在下一节学习如何反转图像。

### 反转图像

你可能还记得，在第 10 章中，你学习了如何使用`ImageChops.invert()`反转图像。`ImageOps`模块也有一个`invert()`方法。两种方法都使用传入的图像对象生成负片图像。

以下是`invert()`函数的定义：

```
def invert(image):
    """
    Invert (negate) the image.

    :param image: The image to invert.
    :return: An image.
    """
```

如果你打开`invert()`函数的实际代码，并将其与`ImageChops.invert()`函数进行比较，你会发现它们的工作方式非常不同。它们并非彼此的简单别名。`ImageChops`反转通道，而`ImageOps`使用查找表来执行反转。

要了解如何使用此函数，请创建一个名为`apply_invert.py`的新文件，并添加以下代码：

```
# apply_invert.py

from PIL import Image, ImageOps


def invert(image_path, output_path):
    image = Image.open(image_path)
    converted_image = ImageOps.invert(image)
    converted_image.save(output_path)


if __name__ == "__main__":
    invert("ducklings.jpg", "ducklings_inverted.jpg")
```

这次你将创建小鸭子照片的负片图像。

运行此代码后，你将得到以下结果：

![](img/images----chp11----inverted.png)

图 11-15：反转的小鸭子

你应该尝试使用`ImageChops.invert()`函数处理小鸭子的照片，看看输出是否有任何不同。

现在让我们继续学习色调分离图像的含义。

### 色调分离图像

你可以使用 Pillow 对图像进行色调分离。这是颜色缩减的一个专业术语。你需要传入要进行色调分离的图像，以及希望每个颜色通道保留的位数。维基百科将色调分离定义为“将连续的色调渐变转换为几个色调较少的区域，从一个色调到另一个色调发生突变”。

你可以在[维基百科](https://en.wikipedia.org/wiki/Posterization)上阅读更多关于此过程的信息。

色调分离最初用于制作海报，因此得名。

以下是 Pillow 的`posterize()`定义：

```
def posterize(image, bits):
    """
    Reduce the number of bits for each color channel.

    :param image: The image to posterize.
    :param bits: The number of bits to keep for each channel (1-8).
    :return: An image.
    """
```

在这个例子中，你将使用这张新的水母图片：

![](img/images----chp11----jellyfish.png)

图 11-16：水母

请创建一个名为`apply_posterize.py`的新文件。然后添加以下新代码：

```
# apply_posterize.py

from PIL import Image, ImageOps


def posterize(image_path, output_path, bits):
    image = Image.open(image_path)
    converted_image = ImageOps.posterize(image, bits=bits)
    converted_image.save(output_path)


if __name__ == "__main__":
    posterize("jellyfish.jpg", "jelly_posterize.jpg", bits=2)
```

在这里，你传入水母的照片以及希望代码创建输出图像的位置。然后你告诉 Pillow 你只想每个通道保留两位。

运行此代码后，你的输出将如下所示：

![](img/images----chp11----posterize.png)

图 11-17：应用色调分离的水母

这看起来很酷。你甚至可以用它制作一张海报！去尝试几张你的照片，看看你能做出什么效果。

现在是时候学习如何对图像进行曝光过度处理了。

### 曝光过度图像

曝光过度是另一个摄影专业术语。它用于描述色调反转的效果，你有时会在曝光过度的照片中看到这种效果。这在包含太阳或其他明亮光源的照片中尤为明显。当它们曝光过度时，太阳会从白色变成黑色或灰色。

你可以在[维基百科](https://en.wikipedia.org/wiki/Solarization_(photography))上阅读更多关于曝光过度的一般概念。

Pillow 的`solarize()`函数允许你指定一个 0-255 的`threshold`（阈值）。任何高于阈值的像素都将被反转。默认值为 128。

以下是函数签名：

```
def solarize(image, threshold=128):
    """
    Invert all pixel values above a threshold.

    :param image: The image to solarize.
    :param threshold: All pixels above this greyscale level are inverted.
    :return: An image.
    """
```

你将重新使用水母照片来演示曝光过度效果，尽管它并没有曝光过度。首先，创建一个新文件并将其命名为`apply_solarize.py`。

现在将此代码添加到文件中：

```
# apply_solarize.py

from PIL import Image, ImageOps


def solarize(image_path, output_path, threshold=128):
    image = Image.open(image_path)
    converted_image = ImageOps.solarize(image, threshold=threshold)
    converted_image.save(output_path)


if __name__ == "__main__":
    solarize("jellyfish.jpg", "jelly_solarize.jpg")
```

在这个例子中，你将`threshold`设置为 128，这是默认值。

运行此代码后，输出将如下所示：

![](img/images----chp11----solarize.png)

图 11-18：应用曝光过度效果的水母

返回去更改阈值，然后重新运行代码。通过尝试不同的阈值和不同的照片，你将发现如何创造出非常不同的效果。

现在你准备好学习`exif_transpose()`函数了！

### 使用 Exif 方向信息转置图像

你将从`ImageOps`模块学习的最后一个函数叫做`exif_transpose()`。这是一个非常有趣的函数。它接收一个图像，并使用图像的 Exif 数据查找图像的方向。

如果方向为一（或更小），则返回图像的副本。方向为一意味着图像是相机在直立方向拍摄的。如果方向是其他类型，`exif_transpose()`将查看是否有处理该方向的方法。如果有匹配的方法，`exif_transpose()`将转置（或旋转）图像，使其现在处于正确的方向。

你可以在下面看到`exif_transpose()`的完整代码：



```
# exif_transpose() 函数

```python
def exif_transpose(image):
    """
    If an image has an EXIF Orientation tag, return a new image that is
    transposed accordingly. Otherwise, return a copy of the image.

    :param image: The image to transpose.
    :return: An image.
    """
    exif = image.getexif()
    orientation = exif.get(0x0112)
    method = {
        2: Image.FLIP_LEFT_RIGHT,
        3: Image.ROTATE_180,
        4: Image.FLIP_TOP_BOTTOM,
        5: Image.TRANSPOSE,
        6: Image.ROTATE_270,
        7: Image.TRANSVERSE,
        8: Image.ROTATE_90,
        }.get(orientation)
    if method is not None:
        transposed_image = image.transpose(method)
        del exif[0x0112]
        transposed_image.info["exif"] = exif.tobytes()
        return transposed_image
    return image.copy()
```

在 `exif_transpose()` 将图像转置到正确方向后，它会修改返回的新图像版本中的方向 Exif 标签。

你将使用这张特意将相机倒置拍摄的雪人照片：

![](img/images----chp11----snowman.png)

图 11-19：纸雪人

你可能会想，如果相机本身是倒置的，为什么这个雪人没有倒过来。大多数相机会记录其倒置的方向，但在显示图像时，会将其正向显示。大多数计算机上的图像查看应用程序也是如此。

要查看此函数的实际效果，请创建一个名为 `apply_exif_transpose.py` 的新文件，并将以下代码添加到其中：

```python
# apply_exif_transpose.py

from PIL import Image, ImageOps


def exif_transpose(image_path, output_path):
    image = Image.open(image_path)

    exif = image.getexif()
    orientation = exif.get(0x0112)
    print(f"Orientation = {orientation}")

    converted_image = ImageOps.exif_transpose(image)
    converted_image.save(output_path)


if __name__ == "__main__":
    exif_transpose("snowman.jpg", "snowman_exif_transposed.jpg")
```

这段代码从实际的 `ImageOps.exif_transpose()` 函数中借用了几行代码来获取输入图像的方向。它将方向打印到标准输出，以便你知道图像是否会被转置。在这种情况下，输出应提到方向是 **8**，这意味着它是倒置的。

结果将显示正向的图像。你可以用你的相机进行实验，拍摄不同的物体，看看它是否会自动将它们转为正向。大多数动物和人的照片都会自动转为正向。在你的一些照片上试试这段代码，看看会发生什么！

现在是时候了解如何将其中一些函数包装在图形用户界面（GUI）中了。

### 创建 ImageOps GUI

`ImageOps` 模块内置了许多很棒的函数。你可以编写一个图形用户界面来包装所有这些函数，但为了简单起见，你只会包装那些接收图像并返回图像的函数。

完成后，你的 GUI 将如下所示：

![](img/images----chp11----imageops_gui.png)

图 11-20：ImageOps GUI

如果此示例中未包含你最喜欢的功能，你随时可以返回并重新设计 GUI 以添加它。

首先，你需要创建一个新文件并将其命名为 `imageops_gui.py`。然后将以下代码添加到其中：

```python
# imageops_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from apply_autocontrast import autocontrast
from apply_equalize import equalize
from apply_flip import flip
from apply_invert import invert
from apply_mirror import mirror
from apply_solarize import solarize
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Autocontrast": autocontrast,
    "Equalize": equalize,
    "Flip": flip,
    "Mirror": mirror,
    "Negative": invert,
    "Solarize": solarize,
    }


def apply_effect(image_file_one, effect, image_obj):
    if os.path.exists(image_file_one):
        effectseffect
        image = Image.open(tmp_file)
        image.thumbnail((400, 400))
        bio = io.BytesIO()
        image.save(bio, format="PNG")
        image_obj.update(data=bio.getvalue(), size=(400,400))


def create_row(label, key, file_types):
    return [
        sg.Text(label),
        sg.Input(size=(25, 1), key=key),
        sg.FileBrowse(file_types=file_types),
        ]


def save_image(filename_one):
    save_filename = sg.popup_get_file(
        "File", file_types=file_types, save_as=True, no_window=True,
        )
    if save_filename == filename_one:
        sg.popup_error("You are not allowed to overwrite the original image!")
    else:
        if save_filename:
            shutil.copy(tmp_file, save_filename)
            sg.popup(f"Saved: {save_filename}")


def main():
    effect_names = list(effects.keys())
    layout = [
        [sg.Image(key="-IMAGE-", size=(400,400))],
        create_row("Image File 1:", "-FILENAME_ONE-", file_types),
        [sg.Button("Load Image")],
        [
            sg.Text("Effect"),
            sg.Combo(
                effect_names,
                default_value="Normal",
                key="-EFFECTS-",
                enable_events=True,
                readonly=True,
                ),
        ],
        [sg.Button("Save")],
    ]

    window = sg.Window("ImageOps GUI", layout, size=(450, 550))
    image = window["-IMAGE-"]

    events = ("Load Image", "-EFFECTS-")
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break

        filename_one = values["-FILENAME_ONE-"]
        effect = values["-EFFECTS-"]

        if event in events:
            apply_effect(filename_one, effect, image)
        if event == "Save" and filename_one:
            save_image(filename_one)

    window.close()


if __name__ == "__main__":
    main()
```

这是一段相当大的代码。你将分部分讲解它，以便更容易理解。

首先需要理解的是导入和模块级变量：

```python
# imageops_gui.py

import io
import os
import PySimpleGUI as sg
import shutil
import tempfile

from apply_autocontrast import autocontrast
from apply_equalize import equalize
from apply_flip import flip
from apply_invert import invert
from apply_mirror import mirror
from apply_solarize import solarize
from PIL import Image

file_types = [("JPEG (*.jpg)", "*.jpg"), ("All files (*.*)", "*.*")]
tmp_file = tempfile.NamedTemporaryFile(suffix=".jpg").name

effects = {
    "Normal": shutil.copy,
    "Autocontrast": autocontrast,
    "Equalize": equalize,
    "Fit": fit,
    "Flip": flip,
    "Mirror": mirror,
    "Negative": invert,
    "Posterize": posterize,
    "Solarize": solarize,
    }
```

这部分展示了使你的 GUI 成为可能的所有必需导入。你还创建了三个变量：

*   `file_types` - 打开或保存时可以选择的文件类型

*   `tmp_file` - 保存中间图像文件的位置

*   `effects` - 可应用于所选图像的效果字典

你将学习的第一个函数定义了如何将效果应用于你的图像：
```



```
1 def apply_effect(image_file_one, effect, image_obj):
2     if os.path.exists(image_file_one):
3         effectseffect
4         image = Image.open(tmp_file)
5         image.thumbnail((400, 400))
6         bio = io.BytesIO()
7         image.save(bio, format="PNG")
8         image_obj.update(data=bio.getvalue(), size=(400,400))
```

如果你阅读了前面几章，上面的代码可能看起来很熟悉。毕竟，它是那些章节中同一函数的变体。这里，你检查是否已选择源图像。接下来，你通过调用字典中映射的函数之一来应用效果。最后，你更新显示的图像，以便用户可以看到效果如何改变了图像。现在显示的图像是复制后的文件。

下一个函数名为 `create_row()`：

```
1 def create_row(label, key, file_types):
2     return [
3         sg.Text(label),
4         sg.Input(size=(25, 1), key=key),
4         sg.FileBrowse(file_types=file_types),
6         ]
```

这是从你在上一章创建的 `imagechops_gui.py` 文件中直接复制的。它创建了一个将水平显示的元素列表。该列表包含一个标签（`sg.Text`）、一个文本框（`sg.Input`）和一个文件浏览（`sg.FileBrowse`）按钮。

现在你可以将注意力转向 `save_image()`：

```
 1 def save_image(filename_one):
 2     save_filename = sg.popup_get_file(
 3         "File", file_types=file_types, save_as=True, no_window=True,
 4         )
 5     if save_filename == filename_one:
 6         sg.popup_error("You are not allowed to overwrite the original image!")
 7     else:
 8         if save_filename:
 9             shutil.copy(tmp_file, save_filename)
10             sg.popup(f"Saved: {save_filename}")
```

`save_image()` 函数会将你的新图像保存到新位置。它询问用户将新图像保存在哪里，并防止用户覆盖原始图像。

最后一个要了解的函数是 `main()`。以下是该函数的前半部分：

```
 1 def main():
 2     effect_names = list(effects.keys())
 3     layout = [
 4         [sg.Image(key="-IMAGE-", size=(400,400))],
 5         create_row("Image File 1:", "-FILENAME_ONE-", file_types),
 6         [sg.Button("Load Image")],
 7         [
 8             sg.Text("Effect"),
 9             sg.Combo(
10                 effect_names,
11                 default_value="Normal",
12                 key="-EFFECTS-",
13                 enable_events=True,
14                 readonly=True,
15                 ),
16         ],
17         [sg.Button("Save")],
18     ]
19 
20     window = sg.Window("ImageOps GUI", layout, size=(450, 550))
```

这段代码定义了你的用户界面。它创建了所有显示的元素。最后一行创建了 `Window` 并为你布局了界面。

代码的最后一部分包含你的事件循环和几个变量：

```
 1     image = window["-IMAGE-"]
 2 
 3     events = ("Load Image", "-EFFECTS-")
 4     while True:
 5         event, values = window.read()
 6         if event == "Exit" or event == sg.WIN_CLOSED:
 7             break
 8 
 9         filename_one = values["-FILENAME_ONE-"]
10         effect = values["-EFFECTS-"]
11 
12         if event in events:
13             apply_effect(filename_one, effect, image)
14         if event == "Save" and filename_one:
15             save_image(filename_one)
16 
17     window.close()
18 
19 
20 if __name__ == "__main__":
21     main()
```

在这里，你获取图像元素并将其分配给一个变量。你还创建了一个 `events` 元组。然后你将检查当前事件是否包含在该元组中。如果是，那么你就调用 `apply_effect()`。这里处理的另外两个事件是“Exit”事件（关闭你的应用程序）和“Save”事件（将调用 `save_image()` 来保存你的新图像）。

试试你的用户界面，看看你能创作出什么新东西。然后开始修改用户界面，使其能够做更多事情！

### 总结

`ImageOps` 模块内置了大量功能。你可以用它完成许多不同的任务，而且这些函数几乎都很直接。该模块的文档非常简洁，但实际函数上的文档字符串清晰且切中要害。

在本章中，你涵盖了以下内容：

*   应用自动对比度

*   为照片着色

*   填充图像

*   添加边框

*   移除边框

*   缩放图像

*   均衡直方图

*   调整图像大小和裁剪

*   翻转图像

*   镜像图像

*   反转图像

*   色调分离图像

*   曝光过度图像

*   使用 Exif 方向转置图像

*   创建 ImageOps GUI

去试试 `ImageOps` 模块吧。你会发现它非常有用且易于使用。你制作的用于封装其功能的 GUI 只会增强你使用该模块的能力！

## 第 12 章 - Pillow 与 GUI 工具包的集成

Pillow 包是许多其他包的依赖项。你可以使用 Pillow 来帮助在许多 Python GUI 工具包中显示图像。在本节中，你将学习一些最流行的 Python GUI 工具包如何使用 Pillow。

你将涵盖 Pillow 与以下 GUI 工具包的集成（或缺乏集成）：

*   Kivy

*   PySimpleGUI

*   PyQt

*   Tkinter

*   wxPython

你将在本章的代码示例中使用以下图像：

![](img/images----chp12----flowers.png)

图 12-1：粉色花朵

你将了解的第一个 GUI 工具包是 Kivy！

### Kivy

Kivy 是少数允许进行 Android 和 iOS 开发的 Python GUI 工具包之一。它也可以在 Linux、Mac 和 Windows 上运行。Kivy 在任何平台上都不使用原生小部件。相反，Kivy 应用程序绘制自己的小部件，因此无论它在哪个系统上运行，它看起来总是相同的。

Kivy 不随 Python 一起提供。你可以在这里了解更多关于 Kivy 的信息以及如何安装它：[here](https://kivy.org/)。

Kivy 没有内置 Pillow 集成。Pillow 也不支持 Kivy。要在 Kivy 中显示图像，你需要使用它的一个小部件，例如这个：

*   `kivy.uix.image.Image`

Kivy 的 `Image` 小部件开箱即支持许多不同的图像类型。除非 Pillow 支持 Kivy 不支持的东西，否则你不需要 Pillow。

虽然你不能使用 Pillow 模块将 `PIL.Image` 对象转换为 Kivy 可读的内容，但有一个变通方法可以使用。这个变通方法是 Python 的 `io` 模块。

首先，启动你的 Python 编辑器并创建一个名为 `kivy_pillow_demo.py` 的新文件。然后输入以下代码：

```
 1 # kivy_pillow_demo.py
 2 
 3 from io import BytesIO
 4 from kivy.app import App
 5 from kivy.core.image import Image as CoreImage
 6 from kivy.uix.image import Image
 7 from PIL import Image as PilImage
 8 
 9 class MyApp(App):
10 
11     def build(self):
12         image = Image(source="")
13         pil_image = PilImage.open("pink_flower.jpg")
14 
15         # Save PIL image to memory
16         img_data = BytesIO()
17         pil_image.save(img_data, format='png')
18         img_data.seek(0)
19 
20         # Update Kivy Image
21         image.texture = CoreImage(img_data, ext="png").texture
22         image.reload()
23 
24         return image
25 
26 # run the App
27 MyApp().run()
```

在这里，你从 Kivy 导入了一些不同的项目。你还从 `PIL` 导入了 `Image`，但将其重命名为 `PilImage`，因为 Kivy 有自己的 `Image` 类。下一步是子类化 Kivy 的 `App()` 类。在这里，你需要重写 `build()`。这将用一个小部件树初始化你的应用程序。



在`build()`函数内部，你创建一个空的 Kivy `Image`对象，然后创建一个 Pillow `Image`对象。为了让 PIL 对象与 Kivy 协同工作，你需要将其保存到一个`BytesIO`对象中。这会导致图像被保存到内存中。你将格式设置为 PNG。然后，你将该数据读入一个新的`BytesIO`对象。倒数第二步是将该图像传递给`CoreImage()`类。

这允许你将原始的 Kivy `Image`纹理设置为`CoreImage`纹理。是的，这个过程非常迂回和奇怪。现在，通过调用`reload()`来完成该函数，这将用你的 PIL 图像刷新图像。

当你运行这段代码时，你会得到一个看起来类似这样的应用程序：

![](img/images----chp12----kivy.png)

图 12-2：Kivy 图像查看器

看起来不错！

如果你知道 Kivy 的`Image`类足以处理你想要加载的图像类型，你可以摆脱上面代码中的所有复杂性。

这是一个不使用 Python 的`io`模块或 Pillow 的新版本代码：

```
# kivy_image.py

from kivy.app import App
from kivy.uix.image import Image

class ImageViewer(App):

    def build(self):
        return Image(source="pink_flower.jpg")

# run the App
ImageViewer().run()
```

这简短得多，应用程序将以前面相同的方式显示。

现在你准备好学习 Pillow 与`PySimpleGUI`的集成了。

### PySimpleGUI

你在整本书中一直在使用`PySimpleGUI`。`PySimpleGUI`的默认版本封装了 Tkinter GUI 工具包。考虑到这一点，你可以使用 Pillow 的一个特殊模块将 Pillow `Images`转换为`PySimpleGUI`可以理解的东西。这个特殊模块叫做`ImageTk`。

**注意：Tkinter 仅支持 GIF 和 PGM/PPM 图像格式。如果你想显示其他图像格式，你可能需要使用 Pillow 或替代库。**

`ImageTk`模块是为了支持 Tkinter 的`BitmapImage`和`PhotoImage`对象而创建的。你可以在[Pillow 文档](https://pillow.readthedocs.io/en/stable/reference/ImageTk.html)中阅读更多关于它的信息。

要在`PySimpleGUI`中使用`ImageTk`，创建一个新文件并将其命名为`psg_pillow_demo.py`。然后添加以下代码：

```
# psg_pillow_demo.py

import PySimpleGUI as sg
from PIL import Image, ImageTk

file_types = [("JPEG (*.jpg)", "*.jpg"),
              ("All files (*.*)", "*.*")]


def main():
    elements = [
        [sg.Image(key="image")],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), enable_events=True, key="file"),
            sg.FileBrowse(file_types=file_types),
        ],
    ]

    window = sg.Window("Image Viewer", elements)

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "file":
            image = Image.open(values["file"])
            image.thumbnail((400, 400))
            photo_img = ImageTk.PhotoImage(image)
            window["image"].update(data=photo_img)

    window.close()


if __name__ == "__main__":
    main()
```

这个示例是你在**第 1 章**中编写的`image_viewer.py`程序的一个修改版本。

你应该关注的关键代码块在这里：

```
image = Image.open(values["file"])
image.thumbnail((400, 400))
photo_img = ImageTk.PhotoImage(image)
window["image"].update(data=photo_img)
```

你使用`ImageTk.PhotoImage()`将 PIL `image`对象转换为`PySimpleGUI`可以在其`sg.Image()`元素中显示的内容。

当你运行这段代码时，你的 GUI 将如下所示：

![](img/images----chp12----psg.png)

图 12-3：PySimpleGUI 图像查看器

现在来看一下`image_viewer.py`原始代码的简化版本：

```
# image_viewer.py

import io
import os
import PySimpleGUI as sg
from PIL import Image


file_types = [("JPEG (*.jpg)", "*.jpg"),
              ("All files (*.*)", "*.*")]

def main():
    layout = [
        [sg.Image(key="-IMAGE-")],
        [
            sg.Text("Image File"),
            sg.Input(size=(25, 1), key="-FILE-"),
            sg.FileBrowse(file_types=file_types),
            sg.Button("Load Image"),
        ],
    ]

    window = sg.Window("Image Viewer", layout)

    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "Load Image":
            filename = values["-FILE-"]
            if os.path.exists(filename):
                image = Image.open(values["-FILE-"])
                image.thumbnail((400, 400))
                bio = io.BytesIO()
                image.save(bio, format="PNG")
                window["-IMAGE-"].update(data=bio.getvalue())

    window.close()


if __name__ == "__main__":
    main()
```

在这种情况下，你使用 Python 的`io`模块将 PIL `image`对象转换为`sg.Image`可以理解的内容。

这是此示例的关键代码块：

```
image = Image.open(values["-FILE-"])
image.thumbnail((400, 400))
bio = io.BytesIO()
image.save(bio, format="PNG")
window["-IMAGE-"].update(data=bio.getvalue())
```

这段代码使用`BytesIO()`将`image`对象保存到内存中。然后你从内存中读取数据并将其传递给你的`Image`对象以在屏幕上更新它。这样做的主要好处是你不再依赖`ImageTk`，这允许你在`PySimpleGUIWx`和`PySimpleGUIQt`中使用相同的代码。

现在让我们继续学习 Pillow 是否支持 PyQt！

### PyQt

Qt 是一个用 C++编写的跨平台 GUI 框架。它有两个 Python 绑定：`PyQt5`和 Qt for Python (`PySide6`)。`PyQt5`由 Riverbank Computing 创建。Qt for Python 是 Qt 的官方 Python 绑定。你可以通过更改导入哪一个来几乎完全互换地使用这两个框架。

PyQt 和 Qt for Python 框架支持大多数主要图像格式。要获取完整列表，你可以访问 Qt 的[文档](https://doc.qt.io/qt-5/qtimageformats-index.html)。

这两个框架都可以使用 pip 安装。以下是安装`PyQt5`的方法：

```
python -m pip install PyQt5
```

在本节中，你将专注于`PyQt5`。

现在的问题是，如果你想使用 Pillow 在基于 Qt 的 GUI 中编辑或增强照片，该怎么办？你将如何在 PyQt 中显示 Pillow 图像对象？Pillow 内置了使用`ImageQt`模块将 Pillow 图像转换为 PyQt 可以理解的内容的支持。

要了解如何将 Pillow 与 PyQt 一起使用，请创建一个新文件并将其命名为`pyqt_pillow_demo.py`。然后在文件中输入以下代码：

```
# pyqt_pillow_demo.py

import sys

from PIL import Image, ImageQt
from PyQt5.QtWidgets import QWidget, QLabel
from PyQt5.QtWidgets import QVBoxLayout, QApplication


class ImageViewer(QWidget):

    def __init__(self):
        QWidget.__init__(self)
        self.setWindowTitle("PyQt Image Viewer")

        # Open up image in Pillow
        image = Image.open("pink_flower.jpg")
        pixmap = ImageQt.toqpixmap(image)

        self.image_label = QLabel('')
        self.image_label.setPixmap(pixmap)

        self.main_layout = QVBoxLayout()
        self.main_layout.addWidget(self.image_label)
        self.setLayout(self.main_layout)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    viewer = ImageViewer()
    viewer.show()
    app.exec_()
```



这里你从 `PIL` 导入了 `Image` 和 `ImageQt`。然后你从 PyQt5 导入了几个项目。`PyQt5` 包需要你拥有某种主窗口。你在这里通过继承 `QWidget` 来实现这个目的。接着，你使用 Pillow 打开了花朵图像。

接下来，你将 `Image` 对象转换为 PyQt 可以显示的 `QPixmap` 对象。为了向用户显示图像，你使用了 `QLabel` 小部件，并将其 pixmap 设置为你创建的 pixmap 对象。然后你将标签添加到一个布局对象（`QVBoxLayout`）中。

布局对象被 PyQt5 用于控制应用程序中多个小部件的布局方式。它们也有助于调整应用程序的大小，尽管在这种情况下，你不需要这个功能。

最后几行代码创建了一个 `QApplication` 对象，实例化了你的 `ImageViewer()` 类，然后向用户显示查看器。最后一行启动了事件循环，以便你的新用户界面可以接受鼠标和键盘事件。

当你运行这段代码时，你的 PyQt GUI 将如下所示：

![](img/images----chp12----pyqt_image_viewer.png)

图 12-4：PyQt 图像查看器

如果你只需要在 PyQt 中显示图像，你可以稍微简化代码，使其看起来像这样：

```
 1 # pyqt_image_viewer.py
 2 
 3 import sys
 4 
 5 from PyQt5.QtGui import QPixmap
 6 from PyQt5.QtWidgets import QWidget, QLabel
 7 from PyQt5.QtWidgets import QVBoxLayout, QApplication
 8 
 9 
10 class ImageViewer(QWidget):
11 
12     def __init__(self):
13         QWidget.__init__(self)
14         self.setWindowTitle("PyQt Image Viewer")
15 
16         self.image_label = QLabel()
17         self.image_label.setPixmap(QPixmap('./pink_flower.jpg'))
18 
19         self.main_layout = QVBoxLayout()
20         self.main_layout.addWidget(self.image_label)
21         self.setLayout(self.main_layout)
22 
23 
24 if __name__ == "__main__":
25     app = QApplication(sys.argv)
26     viewer = ImageViewer()
27     viewer.show()
28     app.exec_()
```

这里你移除了与 Pillow 相关的导入，并添加了对 `QPixmap` 的新导入。它接受图像文件的路径，并将其转换为标签可以显示的内容。其余代码保持不变。

如果你还没有尝试过 PyQt，你应该试试。它是目前功能最全面的工具包之一。

现在让我们看看 Pillow 是否支持 Tkinter GUI 工具包！

### Tkinter

Tkinter 在 Windows 上随 Python 一起提供。它有时也随 Mac 和 Linux 上的 Python 一起提供，但你可能需要单独安装它。Tkinter 基于一种名为 TCL 的语言。开箱即用时，它只支持显示 GIF 和 PGM/PPM 图像类型。如果你想在 Tkinter 中查看其他图像类型，你需要使用 Pillow。

Pillow 包含 `ImageTk` 模块，该模块将 Pillow `Image` 对象转换为 Tkinter 可以向用户显示的内容。

你可以通过创建一个名为 `tk_pillow_demo.py` 的新文件并输入以下代码来了解其工作原理：

```
 1 # tk_pillow_demo.py
 2 
 3 from tkinter import Tk, Canvas, NW
 4 from PIL import Image, ImageTk
 5 
 6 
 7 def main():
 8     root = Tk()
 9     root.title("Tkinter Image Viewer")
10     pil_img = Image.open("pink_flower.jpg")
11     width, height = pil_img.size
12     canvas = Canvas(root, width=width, height=height)
13     canvas.pack()
14     img = ImageTk.PhotoImage(pil_img)
15     canvas.create_image(20, 20, anchor=NW, image=img)
16     root.mainloop()
17 
18 if __name__ == "__main__":
19     main()
```

Tkinter 不像 PyQt 和 wxPython 那样依赖类。如果你想，可以使用它们，但你也可以以非常函数式的方式编写代码。在这种情况下，你创建了一个 `main()` 函数，该函数创建了一个 `root` 对象。这是基于 `Tk()` 的，它是容纳你在 Tkinter 中使用的所有其他小部件的“窗口”。

接下来，你在 Pillow 中打开一个图像并获取其大小。然后你使用该大小创建一个 Tkinter `Canvas` 对象，你可以用它来显示图像。`Canvas` 对象的父对象是 `root`，这意味着 `Canvas` 小部件被放置在根窗口内。你调用 `pack()` 将 `Canvas` 放入几何管理器（也称为布局）中。

下一步是使用 `ImageTk.PhotoImage()` 将 Pillow `Image` 转换为 Tkinter 友好的对象。然后你可以使用 `create_image()` 方法将该新对象添加到你的 `Canvas` 中。图像相对于你作为前两个参数传递的 (x, y) 坐标进行定位。`anchor` 告诉 Tkinter 如何相对于其上下文定位图像，其中 `NW` 表示左上角位置。

`main()` 函数的最后一行代码启动了 Tkinter 的事件循环并向用户显示 GUI。

当你运行代码时，你的 GUI 将如下所示：

![](img/images----chp12----tkinter_image_viewer.png)

图 12-5：Tkinter 图像查看器

这看起来与你在本章中看到的其他示例非常相似。

现在让我们继续了解 Pillow 是否支持 wxPython！

### wxPython

wxPython GUI 工具包的 `wx.Image` 小部件开箱即用地支持大多数标准图像格式。然而，wxPython 将 Pillow 作为依赖项包含在内，因为 `wx.lib.agw` 在其一些自定义小部件中使用了 Pillow。

Pillow **没有**内置支持将 Pillow 图像转换为 wxPython 原生格式。但是，你可以通过将 `Image` 对象转换为字节来解决这个问题。

要了解其工作原理，请创建一个名为 `wx_pillow_demo.py` 的新文件并添加以下代码：

```
 1 # wx_pillow_demo.py
 2 
 3 import wx
 4 from PIL import Image
 5 
 6 
 7 class ImagePanel(wx.Panel):
 8     def __init__(self, parent, image_size):
 9         super().__init__(parent)
10 
11         pil_img = Image.open("pink_flower.jpg")
12         width, height = pil_img.size
13         bitmap = wx.BitmapFromBuffer(width, height, pil_img.tobytes())
14 
15         self.image_ctrl = wx.StaticBitmap(self, bitmap=wx.Bitmap(bitmap))
16 
17         main_sizer = wx.BoxSizer(wx.VERTICAL)
18         main_sizer.Add(self.image_ctrl, 0, wx.ALL, 5)
19 
20         self.SetSizer(main_sizer)
21         main_sizer.Fit(parent)
22         self.Layout()
23 
24 
25 class MainFrame(wx.Frame):
26     def __init__(self):
27         super().__init__(None, title="wxPython Image Viewer")
28         panel = ImagePanel(self, image_size=(240, 240))
29         self.Show()
30 
31 
32 if __name__ == "__main__":
33     app = wx.App(redirect=False)
34     frame = MainFrame()
35     app.MainLoop()
```

wxPython 工具包使用类来处理其小部件。在这种情况下，你继承了 `wx.Panel`，这是一个用于容纳其他小部件的小部件。在该类中，你像往常一样使用 Pillow 打开花朵图像。然后你提取图像的宽度和高度，并将图像本身转换为字节。你将这些值传递给 `wx.BitmapFromBuffer`，它将内存中的 Pillow 图像转换为 wxPython 能理解的对象。

接下来，你创建一个 `wx.StaticBitmap()` 对象，该对象接受你创建的位图。这个小部件被放入一个 `wx.BoxSizer` 中，这是一个几何管理器/布局，用于管理其包含的小部件的布局和大小调整。

面板子类的最后几行将为该类设置一个 sizer，将 sizer 适配到父小部件，并调用 `Layout()`，这会重绘图像。

第二个子类用于 `wx.Frame`，这是容纳面板的类窗口对象。你必须调用 `Show()` 才能使框架对用户可见。

最后几行代码实例化了 `wx.App()` 对象，这是管理事件以及你创建的框架子类所必需的。

当你运行这段代码时，你的 GUI 将如下所示：

![](img/images----chp12----wxpython_image_viewer.png)

图 12-6：wxPython 图像查看器

wxPython 内置了许多小部件，并包含一个出色的演示包。如果有机会，请查看一下。

### 总结



Pillow 通过 `ImageTk` 和 `ImageQt` 模块分别内置了与 Tkinter 和 PyQt 的集成。你也可以稍加努力，将 Pillow 图像加载到其他 GUI 工具包中。

在本章中，你学习了如何将 Pillow 与以下工具包集成：

*   Kivy

*   PySimpleGUI

*   PyQt

*   Tkinter

*   wxPython

所有这些工具包都有其用武之地。其中某一个可能最“适合你的思维”。尝试几个不同的工具包，看看哪个对你来说最有意义，这总是一个好主意。同时，也要注意每个工具包的许可限制或无限制情况。根据你计划用应用程序做什么，这一点可能非常重要。

## 第 13 章 - Pillow 的替代方案

你可以安装许多不同的包来增强 Python。但通用的图像处理包并不多。Pillow 是唯一一个如此全面且功能齐全的通用图像处理包。

然而，还有其他包可以用来进行图像处理。在本章中，你将了解以下每个包的一些信息：

*   NumPy

*   OpenCV

*   Wand (ImageMagick)

这个列表中的前三个库经常被数据科学家用于机器学习和相关活动。Wand 是唯一一个更通用的包，尽管它并不具备与 Pillow 完全相同的功能。

你将首先从了解 `NumPy` 开始！

### NumPy

NumPy 是一个用于 Python 的科学计算库。它非常强大，并被许多其他科学 Python 包使用或与之配合使用。Pillow 与 NumPy 集成良好，因此你可以使用 NumPy 来加速一些 Pillow 处理速度较慢的逐像素操作。

你可以使用 conda 或 pip 来安装 NumPy。以下是使用 pip 安装的方法：

```
python3 -m pip install numpy
```

有关 NumPy 的更多信息，你可以访问他们的[网站](https://numpy.org/)。在导入 NumPy 时，惯例是这样导入：

```
import numpy as np
```

既然你已经安装了 NumPy，让我们来看看如何将 NumPy 与 Pillow 一起使用。

#### 拼接图像

与其说 NumPy 是 Pillow 的替代品，不如说它是增强 Pillow 功能的一种方式。你可以使用 NumPy 来完成一些 Pillow 原生就能做的事情。在本节的示例中，你将使用这张作者的照片：

![](img/images----chp13----author.png)

图 13-1：Mike Driscoll

为了感受如何将 NumPy 与 Pillow 一起使用，你将创建一个新的 Python 程序，将几张图像拼接在一起。打开你的 Python 编辑器，创建一个名为 `concatenating.py` 的新文件。然后输入以下代码：

```python
# concatenating.py

import numpy as np
from PIL import Image


def concatenate(input_image_path, output_path):
    image = np.array(Image.open(input_image_path))

    red = image.copy()
    red[:, :, (1, 2)] = 0

    green = image.copy()
    green[:, :, (0, 2)] = 0

    blue = image.copy()
    blue[:, :, (0, 1)] = 0

    rgb = np.concatenate((red, green, blue), axis=1)
    output = Image.fromarray(rgb)
    output.save(output_path)

if __name__ == "__main__":
    concatenate("author.jpg", "stacked.jpg")
```

这段代码将使用 Pillow 打开图像。然而，它不是将图像保存为 `Image` 对象，而是将该对象传递给 Numpy 的 `array()`。然后你创建数组的三个副本，并使用一些矩阵数学运算将其他颜色通道归零。例如，对于 `red`，你将绿色和蓝色通道归零，只保留红色通道。

当你这样做时，它将创建原始图像的三个色调版本。你现在将拥有照片的红色、绿色和蓝色版本。然后你使用 NumPy 将这三张图像拼接成一张。

要保存这个新图像，你使用 Pillow 的 `Image.fromarray()` 方法将 NumPy 数组转换回 Pillow `Image` 对象。

运行此代码后，你将看到以下结果：

![](img/images----chp13----concat.png)

图 13-2：拼接 RGB 演示

这是一个很棒的效果！

NumPy 可以做其他 Pillow 不容易做到的事情，比如二值化或去噪。当你将 NumPy 与其他科学 Python 包（如 SciPy 或 Pandas）结合使用时，你可以做更多的事情。

现在让我们继续看看 OpenCV。

### OpenCV

OpenCV 是一个用 C++ 编写的计算机视觉包。有一个名为 `opencv-python` 的 Python 绑定，你可以使用 pip 安装它。计算机视觉是机器学习的一种类型，你“教”计算机如何理解图像或视频。你使用图像集来训练计算机。这个过程比本书将要介绍的要复杂得多。

如果你想了解计算机视觉，请参阅以下资源：

*   [OpenCV 网站](https://opencv.org/)

*   [维基百科](https://en.wikipedia.org/wiki/Computer_vision)

*   [PyImageSearch](https://www.pyimagesearch.com/)

OpenCV 的 Python 包不包含在 Python 中。不过你可以使用 pip 安装它：

```
python3 -m pip install opencv-python
```

如果你在安装此包时遇到任何问题，你应该访问 OpenCV 网站或 PyImageSearch，因为它们都涵盖了 OpenCV 的安装以及你可能遇到的常见问题。

#### 使用 OpenCV 进行人脸检测

现在是时候看看一个使用 OpenCV 和 Python 的示例了。你将使用 OpenCV 来查找本章前面使用的照片中的人脸。

创建一个名为 `face_finder.py` 的新文件，并输入以下代码：

```python
# face_finder.py

import cv2
import os


def find_faces(image_path):
    image = cv2.imread(image_path)

    # Make a copy to prevent us from modifying the original
    color_img = image.copy()

    filename = os.path.basename(image_path)

    # OpenCV works best with gray images
    gray_img = cv2.cvtColor(color_img, cv2.COLOR_BGR2GRAY)

    # Use OpenCV's built-in Haar classifier
    haar_classifier = cv2.CascadeClassifier("haarcascade_frontalface_alt.xml")

    faces = haar_classifier.detectMultiScale(
            gray_img, scaleFactor=1.1, minNeighbors=5,
            )
    print("Number of faces found: {faces}".format(faces=len(faces)))

    for (x, y, width, height) in faces:
        cv2.rectangle(
                color_img,
                (x, y), (x + width, y + height),
                (0, 255, 0), 2,
                )

    # Show the faces found
    cv2.imshow(filename, color_img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()


if __name__ == "__main__":
    find_faces("author.jpg")
```

首先要注意的是导入。OpenCV 的绑定在 Python 中被称为 `cv2`。然后你创建一个函数 `find_faces()`，它接受一个图像文件的路径。你使用 OpenCV 的 `imread()` 函数读取图像文件，然后创建一个副本以防止意外修改原始图像。

接下来，你将图像转换为灰度图。你会发现计算机视觉几乎总是使用灰度图比使用彩色图效果更好，或者至少对于 OpenCV 来说是这样。

下一步是使用 OpenCV 的 XML 文件加载 Haar 分类器。这个 XML 文件包含在本书的 [GitHub 仓库](https://github.com/driscollis/image_processing_with_python)中。你也可以在你的 Python 安装目录的 `site-packages/cv2/data` 文件夹中找到它们。

Haar 的工作原理是查看一系列正样本和负样本图像。基本上，有人标记了一堆照片中的特征是相关还是不相关，然后将其通过机器学习算法或神经网络进行处理。Haar 查看边缘、线条和四矩形特征。OpenCV 网站上有很好的解释。



现在你可以尝试使用分类器对象的 `detectMultiScale()` 方法在图像中查找人脸。如果找到人脸，你将打印出找到的人脸数量。

分类器对象返回一个元组迭代器。每个元组包含找到的人脸的 x/y 坐标以及人脸的宽度和高度。你使用这些信息，通过 OpenCV 的 `rectangle` 方法在找到的人脸周围绘制一个矩形。

以下是运行此代码的结果：

![](img/images----chp13----face_finder.png)

图 13-3：使用 OpenCV 查找人脸

OpenCV 还有一个用于在照片中查找眼睛的 Haar 级联眼睛 XML 文件。如果你经常摄影，你可能知道在拍摄人像时，你会尝试聚焦于眼睛。有些相机甚至具有眼睛自动对焦功能。

你可以使用这个额外的 XML 文件来细化 OpenCV 的搜索，使其只在照片中查找眼睛而不是人脸。获取你已有的代码，并创建一个名为 `eye_finder.py` 的新文件。然后将以下代码放入其中：

```python
# eye_finder.py

import cv2
import os


def find_eyes(image_path):
    image = cv2.imread(image_path)

    # Make a copy to prevent us from modifying the original
    color_img = image.copy()

    filename = os.path.basename(image_path)

    # OpenCV works best with gray images
    gray_img = cv2.cvtColor(color_img, cv2.COLOR_BGR2GRAY)

    # Use OpenCV's built-in Haar classifier
    haar_classifier = cv2.CascadeClassifier("haarcascade_frontalface_alt.xml")
    eye_cascade = cv2.CascadeClassifier("haarcascade_eye.xml")

    faces = haar_classifier.detectMultiScale(
            gray_img, scaleFactor=1.1, minNeighbors=5,
            )
    print("Number of faces found: {faces}".format(faces=len(faces)))

    for (x, y, width, height) in faces:
        cv2.rectangle(
                color_img,
                (x, y), (x + width, y + height),
                (0, 255, 0), 2,
                )
        roi_gray = gray_img[y : y + height, x : x + width]
        roi_color = color_img[y : y + height, x : x + width]
        eyes = eye_cascade.detectMultiScale(roi_gray)
        for (ex, ey, ew, eh) in eyes:
            cv2.rectangle(
                    roi_color,
                    (ex, ey), (ex + ew, ey + eh),
                    (0, 255, 0), 2,
                    )

    # Show the faces / eyes found
    cv2.imshow(filename, color_img)
    cv2.waitKey(0)
    cv2.destroyAllWindows()


if __name__ == "__main__":
    find_eyes("author.jpg")
```

这里你添加了第二个级联分类器对象。这次，你使用 OpenCV 内置的 `haarcascade_eye.xml` 文件。另一个改变是在你遍历找到的人脸的循环中。这里你尝试查找眼睛，并在它们周围绘制矩形的同时遍历它们。

当你运行此代码时，你的输出将如下所示：

![](img/images----chp13----eye_finder.png)

图 13-4：使用 OpenCV 查找眼睛

你可以使用 OpenCV 做比查找面部特征更多的事情。你可以用它来识别性别或年龄、计算图像中的对象数量等等。查看 PyImageSearch 网站以获取各种不同的示例。

现在让我们学习使用 Wand！

### Wand（ImageMagick 绑定）

**ImageMagick** 是一个开源工具，你可以用它来创建、编辑、合成或转换数字图像。它支持超过 200 种图像格式。根据其网站，ImageMagick 可以调整图像大小、翻转、镜像、旋转、扭曲、剪切和变换图像，调整图像颜色，应用各种特殊效果，或绘制文本、线条、多边形、椭圆和贝塞尔曲线。

有关 ImageMagick 的更多信息，你应该访问他们的[网站](https://imagemagick.org/index.php)。

**Wand** 是 ImageMagick 的 Python 封装。Wand 与 Pillow 有许多相似的功能，是最接近可以称为 Pillow 替代品的东西。Wand 可以通过 pip 轻松安装：

```
python3 -m pip install wand
```

你也必须安装 ImageMagick。根据你使用的操作系统，你可能还需要设置环境变量。如果你在安装或配置时遇到任何问题，请参阅 Wand 的[文档](https://docs.wand-py.org)。

Wand 可以完成许多不同的图像处理任务。在接下来的几节中，你将看到它有多强大。你将从学习 Wand 的图像效果开始！

#### 使用 Wand 应用图像效果

Wand 内置了几种不同的图像效果。以下是完整列表：

*   模糊

*   去斑点

*   边缘

*   浮雕

*   桑原

*   阴影

*   锐化

*   扩散

其中一些效果在 Pillow 中存在，而有些则不存在。例如，Pillow 没有去斑点或桑原效果。

为了了解如何使用这些效果，你将使用前一章中的这张小鸭子照片：

![](img/images----chp13----ducklings.png)

图 13-5：小鸭子

你将尝试使用 Wand 的 `edge()` 方法。创建一个新的 Python 文件并将其命名为 `wand_edger.py`。然后输入以下代码：

```python
# wand_edger.py

from wand.image import Image


def edge(input_image_path, output_path):
    with Image(filename=input_image_path) as img:
        img.transform_colorspace("gray")
        img.edge(radius=3)
        img.save(filename=output_path)

if __name__ == "__main__":
    edge("ducklings.jpg", "edged.jpg")
```

这里第一个新项目是导入：`from wand.image import Image`。`Image` 类是你在 Wand 中处理照片的主要方法。接下来，你创建一个 `edge()` 函数并打开小鸭子的照片。然后你将图像转换为灰度图。然后你应用 `edge()`，它接受一个 `radius` 参数。半径是一个类似光圈的设置。

当你运行此代码时，输出将如下所示：

![](img/images----chp13----wand_edge.png)

图 13-6：应用边缘效果的小鸭子

你应该尝试不同的 `radius` 值。它会改变结果。

现在让我们看看 Wand 提供的特殊效果。

#### 特殊效果

Wand 支持许多其他效果，他们称之为“特殊效果”。以下是当前支持的效果列表：

*   添加噪声

*   蓝色偏移

*   炭笔

*   颜色矩阵

*   着色

*   特效

*   内爆

*   宝丽来

*   棕褐色调

*   素描

*   曝光过度

*   立体图

*   漩涡

*   着色

*   暗角

*   波浪

*   小波去噪

其中一些效果很有趣或很有趣。文档中有所有这些示例的前后对比照片。

在本节中，你将尝试使用**暗角**效果，使用作者的照片。创建一个名为 `wand_vignette.py` 的新文件，并将以下代码添加到其中：

```python
# wand_vignette.py

from wand.image import Image


def vignette(input_image_path, output_path):
    with Image(filename=input_image_path) as img:
        img.vignette(x=10, y=10)
        img.save(filename=output_path)


if __name__ == "__main__":
    vignette("author.jpg", "vignette.jpg")
```

在这个例子中，你调用 `vignette()`。它接受几个不同的参数，但你只提供了 `x` 和 `y`。这些参数控制添加暗角效果时围绕图像的边缘量。

当你运行此代码时，你将得到以下输出：

![](img/images----chp13----vignette.png)

图 13-7：应用暗角效果的作者照片

这看起来不错。这是一种让你的照片看起来独特而优雅的有趣方式。用你的一些照片试试吧！

现在你准备好学习如何使用 Wand 进行裁剪了。

#### 使用 Wand 裁剪

使用 Wand 裁剪与 Pillow 裁剪类似。你可以传入四个坐标（左、上、右、下）或（左、上、宽度和高度）。你将使用小鸭子的照片，并找出如何将照片裁剪到只剩下鸟。



创建一个新文件并将其命名为 `wand_crop.py`。然后添加以下代码：

```python
# wand_crop.py

from wand.image import Image


def crop(input_image_path, output_path, left, top, width, height):
    with Image(filename=input_image_path) as img:
        img.crop(left, top, width=width, height=height)
        img.save(filename=output_path)


if __name__ == "__main__":
    crop("ducklings.jpg", "cropped.jpg", 100, 800, 800, 800)
```

在这个示例中，你需要提供 `left`、`top`、`width` 和 `height` 参数。当你运行这段代码时，照片将被裁剪成如下所示的样子：

![](img/images----chp13----cropped.png)

图 13-8：裁剪后的鸭子

你可以尝试不同的值，看看它们如何影响裁剪效果。

Wand 的功能远不止本节演示的这些。它能完成与 Pillow 相同的大部分功能，甚至更多。Pillow 相对于 Wand 的主要优势在于，Pillow 是用 Python 编写的，不需要像 Wand 那样依赖外部二进制文件（即 ImageMagick）。

### 总结

Pillow 并不是你唯一可以用于图像处理的 Python 包。但它是功能最全面的包之一。在本章中，你了解了三种替代方案：

*   NumPy

*   OpenCV

*   Wand (ImageMagick)

除了这些包之外，还有 scikit-image、mahotas、SciPy 等等。这些其他包大多专注于科学图像处理、机器学习或计算机视觉应用。

NumPy 是增强 Pillow 使用效果的好方法。你可以将它与 Pillow 一起使用，使 Pillow 运行得更快。Pillow 也与 OpenCV 包兼容，因此你也可以在那里使用它。

你应该去了解一下这些其他包。它们将来可能对你有用。

## 第 14 章 - 批处理

批处理是一个用于描述处理多个项目的术语。在本书的上下文中，批处理指的是串行或并行地处理多张照片。你将学习如何使用 Pillow 将一个过程应用于一系列图像。

具体来说，你将学习以下内容：

*   创建批处理命令行应用程序

*   使用线程运行批处理应用程序

*   模块化你的代码

*   创建批处理图形用户界面

你将首先学习如何让你的应用程序通过命令行工作！

### 创建批处理命令行应用程序

Python 提供了一个名为 `argparse` 的内置库，你可以用它来创建命令行应用程序。你也可以使用 `curses` 库添加交互式文本用户界面（TUI），但这要复杂得多。如果你有冒险精神，可以去看看。

对于这个应用程序，`argparse` 就足够了。你的目标是创建一个可以调整图像大小的应用程序。你需要能够向程序传递以下信息：

*   输入图像文件夹

*   输出文件夹

*   新的宽度、高度或两者

*   是否搜索子文件夹

首先，打开你的 Python 编辑器并创建一个名为 `image_resizer.py` 的新文件。然后输入以下代码：

```python
# image_resizer_cli.py

import argparse
import glob
import os
import time

from PIL import Image


def get_image_paths(search_path, recursive):
    if "/" != search_path[-1]:
        search_path += "/"
    if recursive:
        search_path += "**/"
    search_path += "*.png"
    image_paths = glob.glob(search_path, recursive=recursive)
    return image_paths


def resize_images(image_paths, width, height, output_dir):
    start = time.time()
    if width is None:
        width = height
    if height is None:
        height = width

    if not os.path.exists(output_dir):
        try:
            os.makedirs(output_dir)
        except OSError:
            print(f"Error creating {output_dir}")
            return

    images_converted = 0
    for image_path in image_paths:
        pil_image = Image.open(image_path)
        im_w, im_h = pil_image.size
        image_name = os.path.basename(image_path)
        output = os.path.join(output_dir, image_name)
        if height < im_h or width < im_w:
            # convert image and inform user
            pil_image.thumbnail((width, height), Image.ANTIALIAS)
            print(f"{image_path} converted to {output}")
            images_converted += 1
        else:
            # do not convert image, and inform user
            print(f"{image_path} size is smaller than new size. Skipping file.")
        # save (converted) image to destination directory
        pil_image.save(output)
    end = time.time()
    print(f"Converted {images_converted} image(s) in {end-start} seconds.")
    print(f"Output folder is: {output_dir}")


def validate_directory(path):
    if not os.path.isdir(path):
        print(f"{path} is not a directory")
        return False
    return True


def main():
    parser = argparse.ArgumentParser("Image Resizer")
    parser.add_argument("-i", "--infolder", help="Input folder",
                        required=True, dest="input_dir")
    parser.add_argument("-r", "--recursive",
                        help="Search sub-folders recursively",
                        dest="recursive", default=False,
                        action="store_true")
    parser.add_argument("--height",
                        help="The new height the image should be",
                        dest="height", type=int)
    parser.add_argument("--width",
                        help="The new width the image should be",
                        dest="width", type=int)
    parser.add_argument("-o", "--out", help="Output folder",
                        required=True, dest="output_dir")
    args = parser.parse_args()

    if args.width is None and args.height is None:
        print("You need to specify width or height or both")
        return

    input_dir = args.input_dir
    output_dir = args.output_dir

    if input_dir == output_dir:
        print("The output folder cannot be the same as the input")
        return
    else:
        if validate_directory(input_dir):
            image_paths = get_image_paths(input_dir, args.recursive)
            resize_images(image_paths, args.width, args.height,
                          output_dir)


if __name__ == "__main__":
    main()
```

这看起来有点复杂！为了帮助你更容易理解代码，我们将逐段讲解。

首先是导入部分：

```python
# image_resizer_cli.py

import argparse
import glob
import os
import time

from PIL import Image
```

这些是你创建图像大小调整程序所需的各种模块。你将使用 `argparse` 来解析通过命令行传递的参数。`glob` 模块非常适合在文件夹中搜索特定类型的文件。`os` 模块将用于验证路径是否存在。

`time` 模块用于计时你的程序，看看它运行得有多快。最后，你将使用 Pillow 来调整图像大小。

现在你准备好学习如何在路径中搜索图像文件了：

```python
def get_image_paths(search_path, recursive):
    if "/" != search_path[-1]:
        search_path += "/"
    if recursive:
        search_path += "**/"
    search_path += "*.png"
    image_paths = glob.glob(search_path, recursive=recursive)
    return image_paths
```

这个函数接受两个参数：`path` 和 `recursive`。`path` 是你想要在其中搜索图像的输入文件夹。`recursive` 参数告诉 Python 的 `glob` 模块如何处理 `/**/` 目录——`False` 表示*仅返回子文件夹中匹配的文件*，而 `True` 则会包含 `**` 目录本身中匹配的文件。尝试直接使用 `glob` 进行练习，以更好地理解它的工作原理。



如果 `glob` 没有找到任何图像，它将返回一个空列表。否则，它将返回一个字符串列表，其中的字符串是它找到的图像的完整路径。

请注意，此代码仅查找 PNG 文件。你将在本章后面的 GUI 版本代码中修复此问题。

下一个函数用于调整你找到的图像大小：

```python
def resize_images(image_paths, width, height, output_dir):
    start = time.time()
    if width is None:
        width = height
    if height is None:
        height = width

    if not os.path.exists(output_dir):
        try:
            os.makedirs(output_dir)
        except OSError:
            print(f"Error creating {output_dir}")
            return

    images_converted = 0
    for image_path in image_paths:
        pil_image = Image.open(image_path)
        im_w, im_h = pil_image.size
        image_name = os.path.basename(image_path)
        output = os.path.join(output_dir, image_name)
        if height < im_h or width < im_w:
            # convert image and inform user
            pil_image.thumbnail((width, height), Image.ANTIALIAS)
            print(f"{image_path} converted to {output}")
            images_converted += 1
        else:
            # do not convert image, and inform user
            print(f"{image_path} size is smaller than new size. Skipping file.")
        # save (converted) image to destination directory
        pil_image.save(output)
    end = time.time()
    print(f"Converted {images_converted} image(s) in {end-start} seconds.")
    print(f"Output folder is: {output_dir}")
```

`resize_images()` 函数承担了应用程序的大部分繁重工作。首先，你获取当前的时间戳（以秒为单位）。接下来，你检查用户是否只指定了 `width` 或只指定了 `height`，然后将它们设置为相等。你还会测试 `output_dir` 是否存在，如果不存在则打印一条消息。

`for` 循环是你遍历 `glob` 找到的图像的地方。如果你指定的高度或宽度小于实际的高度或宽度，你将使用 Pillow 的 `thumbnail()` 方法调整图像大小。然后，你使用原始文件名将调整大小后的图像保存到 `output` 文件夹。

如果指定的高度或宽度大于实际图像的高度或宽度，你将跳过调整大小。这样做的原因是放大照片通常会得到低质量的图像。无论如何，图像随后都会保存到输出文件夹。

你的代码还会跟踪转换了多少张图像。在函数结束时，你再次获取时间（以秒为单位），然后打印出转换过程运行了多长时间以及文件保存在哪里。

这里有一个潜在的错误。因为所有图像都输出到单个文件夹，如果你使用了递归选项，那么某些照片可能具有相同的名称。它们在调整大小时可能会相互覆盖。你可以自己接受挑战来修复这个问题。

下一个函数是一个验证器：

```python
def validate_directory(path):
    if not os.path.isdir(path):
        print(f"{path} is not a directory")
        return False
    return True
```

此函数将验证传入的路径是否是一个目录。它返回 `True` 或 `False`。从技术上讲，你可以将其简化为以下形式：

```python
def valid te_directory(path):
    return os.path.isdir(path)
```

然而，这不会打印出有用的消息。你可能希望将来为此函数添加一些其他验证，这可能会使其变得更加复杂。

现在你准备好编写 `main()` 函数了：

```python
def main():
    parser = argparse.ArgumentParser("Image Resizer")
    parser.add_argument("-i", "--infolder", help="Input folder",
                        required=True, dest="input_dir")
    parser.add_argument("-r", "--recursive",
                        help="Search sub-folders recursively",
                        dest="recursive", default=False,
                        action="store_true")
    parser.add_argument("--height",
                        help="The new height the image should be",
                        dest="height", type=int)
    parser.add_argument("--width",
                        help="The new width the image should be",
                        dest="width", type=int)
    parser.add_argument("-o", "--out", help="Output folder",
                        required=True, dest="output_dir")
    args = parser.parse_args()

    if args.width is None and args.height is None:
        print("You need to specify width or height or both")
        return

    input_dir = args.input_dir
    output_dir = args.output_dir

    if input_dir == output_dir:
        print("The output folder cannot be the same as the input")
        return
    else:
        if validate_directory(input_dir):
            image_paths = get_image_paths(input_dir, args.recursive)
            resize_images(image_paths, args.width, args.height,
                          output_dir)


if __name__ == "__main__":
    main()
```

在这里，你创建了一个 `ArgumentParser()` 对象。然后你添加了你的应用程序将支持的参数。你添加了一个条件语句来验证是否设置了宽度或高度。如果没有，你将向用户显示一条消息并退出。

假设提供了所有必需的内容，你将验证用户是否试图覆盖输入文件夹。如果没有，那么你将在输入文件夹中搜索 PNG 文件，然后调整它们的大小。

Python 的 `argparse` 会自动添加一个 `-h` 选项。因此，当你运行程序时，你可以获得一些关于其工作原理的有用信息：

```
$ python3 image_resizer_cli.py -h
usage: Image Resizer [-h] -i INPUT_DIR [-r] [--height HEIGHT] [--width WIDTH]
                     -o OUTPUT_DIR

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_DIR, --infolder INPUT_DIR
                        Input folder
  -r, --recursive       Search sub-folders recursively
  --height HEIGHT       The new height the image should be
  --width WIDTH         The new width the image should be
  -o OUTPUT_DIR, --out OUTPUT_DIR
                        Output folder
```

以下是如何运行该应用程序的示例：

```
python3 image_resizer_cli.py --infolder /path/to/images --out /path/to/output --width 400
```

此应用程序在一个包含 156 张 PNG 图像的文件夹上进行了测试。它能够在 **22.5** 秒内调整其中 155 张图像的大小。其中一张图像太小，因此未进行调整。

虽然在 22.5 秒内调整超过 150 张图像的大小很棒，但你可以做得更好。你将在下一节中了解如何做到这一点！

### 使用线程运行批处理应用程序

Python 线程非常适合 I/O 密集型任务，例如读写文件。这使得它们非常适合批处理图像文件。在本节中，你将使用 `concurrent.futures` 创建一个线程池来一次处理多个图像。

**注意：线程池是一种设计模式，它维护多个线程，这些线程等待任务被添加到它们中。**

`concurrent.futures` 库是一个方便的内置库，它封装了 Python 的 `threading` 和 `multiprocessing` 模块，因此你可以几乎互换地使用这两者。

首先，你将使用上一节的代码并对其进行修改以使用线程。打开一个新文件并将其命名为 `image_resizer_cli_threads.py`。

然后输入以下代码：



# image_resizer_cli_threads.py

```python
import argparse
import glob
import os
import time

from concurrent.futures import ThreadPoolExecutor
from concurrent.futures import as_completed
from PIL import Image


def get_image_paths(search_path, recursive):
    if "/" != search_path[-1]:
        search_path += "/"
    if recursive:
        search_path += "**/"
    search_path += "*.png"
    image_paths = glob.glob(search_path, recursive=recursive)
    return image_paths


def resize_image(image_path, width, height, output_dir):
    pil_image = Image.open(image_path)
    im_w, im_h = pil_image.size
    image_name = os.path.basename(image_path)
    output = os.path.join(output_dir, image_name)
    if height < im_h or width < im_w:
        pil_image.thumbnail((width, height), Image.ANTIALIAS)
        pil_image.save(output)
        return f"{image_path} converted to {output}"
    else:
        pil_image.save(output)
        return f"{image_path} copied to {output}."


def resize_images(image_paths, width, height, output_dir):
    start = time.time()
    if width is None:
        width = height
    if height is None:
        height = width

    if not os.path.exists(output_dir):
        try:
            os.makedirs(output_dir)
        except OSError:
            print(f"Error creating {output_dir}")
            return

    images_converted = 0
    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = [
                executor.submit(
                    resize_image, image_path, width, height, output_dir,
                    )
                for image_path in image_paths
                ]
        for future in as_completed(futures):
            result = future.result()
            if "converted" in result:
                images_converted += 1
            print(future.result())

    end = time.time()
    print(f"Converted {images_converted} image(s) in {end-start} seconds.")
    print(f"Output folder is: {output_dir}")


def validate_directory(path):
    if not os.path.isdir(path):
        print(f"{path} is not a directory")
        return False
    return True


def main():
    parser = argparse.ArgumentParser("Image Resizer")
    parser.add_argument("-i", "--infolder", help="Input folder",
                        required=True, dest="input_dir")
    parser.add_argument("-r", "--recursive",
                        help="Search sub-folders recursively",
                        dest="recursive", default=False,
                        action="store_true")
    parser.add_argument("--height",
                        help="The new height the image should be",
                        dest="height", type=int)
    parser.add_argument("--width",
                        help="The new width the image should be",
                        dest="width", type=int)
    parser.add_argument("-o", "--out", help="Output folder",
                        required=True, dest="output_dir")
    args = parser.parse_args()

    if args.width is None and args.height is None:
        print("You need to specify width or height or both")
        return

    input_dir = args.input_dir
    output_dir = args.output_dir

    if input_dir == output_dir:
        print("The output folder cannot be the same as the input")
        return
    else:
        if validate_directory(input_dir):
            image_paths = get_image_paths(input_dir, args.recursive)
            resize_images(image_paths, args.width, args.height,
                          output_dir)


if __name__ == "__main__":
    main()
```

这段代码只比之前的示例长了 13 行。

让我们来看看发生了哪些变化：

```python
from concurrent.futures import ThreadPoolExecutor
from concurrent.futures import as_completed
```

第一个变化是文件顶部导入部分新增了这些导入。它们提供了创建线程池所需的组件。

下一个变化是这个新函数：

```python
def resize_image(image_path, width, height, output_dir):
    pil_image = Image.open(image_path)
    im_w, im_h = pil_image.size
    image_name = os.path.basename(image_path)
    output = os.path.join(output_dir, image_name)
    if height < im_h or width < im_w:
        pil_image.thumbnail((width, height), Image.ANTIALIAS)
        pil_image.save(output)
        return f"{image_path} converted to {output}"
    else:
        pil_image.save(output)
        return f"{image_path} copied to {output}."
```

`resize_image()` 函数从 `resize_images()` 函数中分离出来了。你将在每个线程中使用 `resize_image()`。它接收要调整大小的图像路径、其宽度和高度，以及要保存到的输出目录。它返回的字符串将由线程池管理器打印。

唯一另一个变化是 `resize_images()` 函数本身：

```python
def resize_images(image_paths, width, height, output_dir):
    start = time.time()
    if width is None:
        width = height
    if height is None:
        height = width

    if not os.path.exists(output_dir):
        try:
            os.makedirs(output_dir)
        except OSError:
            print(f"Error creating {output_dir}")
            return

    images_converted = 0
    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = [
                executor.submit(
                    resize_image, image_path, width, height, output_dir,
                    )
                for image_path in image_paths
                ]
        for future in as_completed(futures):
            result = future.result()
            if "converted" in result:
                images_converted += 1
            print(result)

    end = time.time()
    print(f"Converted {images_converted} image(s) in {end-start} seconds.")
    print(f"Output folder is: {output_dir}")
```

这段代码的前半部分与之前相同。所以你将只关注发生变化的行：

```python
    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = [
                executor.submit(
                    resize_image, image_path, width, height, output_dir,
                    )
                for image_path in image_paths
                ]
        for future in as_completed(futures):
            result = future.result()
            if "converted" in result:
                images_converted += 1
            print(result)
```

这里你创建了一个 `ThreadPoolExecutor()` 对象，并告诉它管理五个线程。然后你使用列表推导式将所有图像作为作业提交给执行器，也就是线程池管理器。这些通常被称为 **futures**。

执行器将同时运行最多 5 个线程。当它们完成时，它将打印出线程调用的 `result()`。

当这段代码针对与非线程代码相同的文件夹运行时，它能够在 6.25 秒内调整 155 个文件的大小！大多数计算机可以同时运行超过五个线程，所以你可以随意修改代码来改变池大小，看看这如何影响你的运行时间。

这个过程的下一步是让你的代码模块化。

### 模块化你的代码



你可能想知道为什么要将代码模块化？这样做的一个最佳理由是它允许你重用代码。例如，如果你将所有的线程处理和图像缩放代码提取出来放入一个单独的模块，那么这个模块就可以被图形用户界面（GUI）使用。换句话说，你的大部分“工作”代码可以同时被命令行界面（CLI）和图形用户界面（GUI）版本的程序所使用。

将具有前端和后端的代码进行拆分的一种最流行方式被称为**模型-视图-控制器**模式。模型通常指数据库或其他状态保存机制，而在这个应用中你并不需要或没有这些。视图指的是 CLI 或 GUI 界面。控制器则是执行所有实际工作的代码，在本例中就是调整图像大小。

为了了解其工作原理，创建一个名为`controller.py`的文件，并添加以下内容：

```python
# controller.py

import glob
import os
import time

from concurrent.futures import ThreadPoolExecutor
from concurrent.futures import as_completed
from PIL import Image


def get_image_paths(search_path, recursive, file_format="png"):
    if "/" != search_path[-1]:
        search_path += "/"
    if recursive:
        search_path += "**/"
    search_path += f"*.{file_format}"
    image_paths = glob.glob(search_path, recursive=recursive)
    return image_paths


def resize_image(image_path, width, height, output_dir):
    pil_image = Image.open(image_path)
    im_w, im_h = pil_image.size
    image_name = os.path.basename(image_path)
    output = os.path.join(output_dir, image_name)
    if height < im_h or width < im_w:
        pil_image.thumbnail((width, height), Image.ANTIALIAS)
        pil_image.save(output)
        return f"{image_path} converted to {output}"
    else:
        pil_image.save(output)
        return f"{image_path} copied to {output}."


def resize_images(image_paths, width, height, output_dir):
    start = time.time()
    if width is None:
        width = height
    if height is None:
        height = width

    if not os.path.exists(output_dir):
        try:
            os.makedirs(output_dir)
        except OSError:
            print(f"Error creating {output_dir}")
            return

    images_converted = 0
    with ThreadPoolExecutor(max_workers=5) as executor:
        futures = [
                executor.submit(
                    resize_image, image_path, width, height, output_dir,
                    )
                for image_path in image_paths
                ]
        for future in as_completed(futures):
            result = future.result()
            if "converted" in result:
                images_converted += 1
            print(future.result())

    end = time.time()
    print(f"Converted {images_converted} image(s) in {end-start} seconds.")
    print(f"Output folder is: {output_dir}")


def validate_directory(path):
    if not os.path.isdir(path):
        print(f"{path} is not a directory")
        return False
    return True
```

你已经熟悉所有这些函数了。它们都来自你之前制作的 CLI 程序的多线程版本。`get_image_paths()`函数有一个小改动，现在它允许你传入想要搜索的`file_format`。除此之外，所有代码都是一样的。

为了了解如何在你的 CLI 应用程序中使用这段代码，创建一个名为`image_resizer_cli_modular.py`的新文件，并添加以下代码：

```python
# image_resizer_cli_modular.py

import argparse
import controller


def main():
    parser = argparse.ArgumentParser("Image Resizer")
    parser.add_argument("-i", "--infolder", help="Input folder",
                        required=True, dest="input_dir")
    parser.add_argument("-r", "--recursive",
                        help="Search sub-folders recursively",
                        dest="recursive", default=False,
                        action="store_true")
    parser.add_argument("--height",
                        help="The new height the image should be",
                        dest="height", type=int)
    parser.add_argument("--width",
                        help="The new width the image should be",
                        dest="width", type=int)
    parser.add_argument("-o", "--out", help="Output folder",
                        required=True, dest="output_dir")
    args = parser.parse_args()

    if args.width is None and args.height is None:
        print("You need to specify width or height or both")
        return

    input_dir = args.input_dir
    output_dir = args.output_dir

    if input_dir == output_dir:
        print("The output folder cannot be the same as the input")
        return
    else:
        if controller.validate_directory(input_dir):
            image_paths = controller.get_image_paths(input_dir, args.recursive)
            controller.resize_images(
                image_paths, args.width, args.height, output_dir,
                )


if __name__ == "__main__":
    main()
```

这里导入了`argparse`和你创建的`controller`模块。就是这样！现在你只有一个`main()`函数，只需要在末尾做几处小改动：

```python
if controller.validate_directory(input_dir):
    image_paths = controller.get_image_paths(input_dir, args.recursive)
    controller.resize_images(
        image_paths, args.width, args.height, output_dir,
        )
```

这里你调用的函数和之前一样，只是在函数名前加上了`controller.`前缀。这不是很棒吗？现在你有了一种重用大约一半代码的方法。

现在你已经准备好尝试在 GUI 中使用控制器了！

### 添加图形用户界面

创建一个图形用户界面（GUI）使得选择输入和输出目录变得容易得多。使用 GUI 来选择输入和输出路径时，你不必太担心打字错误。

当你完成 GUI 的创建后，它将看起来像这样：

![图像缩放器 GUI](img/images----chp14----resizer_gui.png)

图 14-1：图像缩放器 GUI

现在是时候开始编码了。打开你的编辑器，创建一个名为`image_resizer_gui.py`的新文件。然后输入以下代码：



# image_resizer_gui.py

```python
import controller
import PySimpleGUI as sg
```

这段代码中只有两个导入。第一个是你的 `controller`，它包含了所有的图像缩放逻辑。第二个是 `PySimpleGUI`，这是你用于构建用户界面的 GUI 工具包。

首先要看的函数是 `create_row()`：

```python
def create_row(label, key):
    return [
        sg.Text(label),
        sg.Input(size=(25, 1), key=key, readonly=True),
        sg.FolderBrowse(),
    ]
```

你之前已经见过这个函数了。它用于在用户界面中水平创建三个元素。它会添加一个标签（`sg.Text`）、一个只读文本框（`sg.Input`）和一个浏览按钮（`sg.FolderBrowse`），让用户可以选择要打开的文件夹。

你应用程序中的下一个函数名为 `resize()`：

```python
def resize(values):
    input_folder = values["-INPUT_FOLDER-"]
    output_folder = values["-OUTPUT_FOLDER-"]
    width = values['-WIDTH-'] if values['-WIDTH-'] else None
    height = values['-HEIGHT-'] if values['-HEIGHT-'] else None

    verified = verify(input_folder, output_folder, width, height)
    if not verified:
        return
    if width is not None:
        width = int(width)
    if height is not None:
        height = int(height)

    image_paths = controller.get_image_paths(
        input_folder,
        values["-RECURSIVE-"],
        values["-FORMAT-"])
    if len(image_paths) < 1:
        sg.popup("No images found")
        return
    controller.resize_images(image_paths, width, height, output_folder)
```

这个函数从 GUI 中提取数据，并传递给 `controller`。它通过调用你的 `verify()` 函数来验证缩放图像所需的所有条件是否都已满足。如果宽度和高度不为 `None`，它还会将它们转换为整数。

你像之前一样获取图像列表，不同之处在于，在 GUI 中你让用户选择要搜索的文件类型（JPG 或 PNG）。如果对输入文件夹的搜索没有返回结果，你会向用户显示一条消息。

否则，你就调用 `controller.resize_images()`。

现在你准备好了解 `verify()` 函数了：

```python
def verify(input_folder, output_folder, width, height):
    if not width and not height:
        sg.popup("Width or height has to be set")
        return False
    if not input_folder:
        sg.popup("Input folder not set")
        return False
    if not output_folder:
        sg.popup("Output folder not set")
        return False
    if input_folder == output_folder:
        sg.popup("input folder cannot be the same as output")
        return False
    return True
```

`verify()` 函数用于验证用户是否提供了宽度或高度，以及输入和输出文件夹。它还验证用户没有将输入和输出路径设置为相同的位置。如果 `verify()` 通过了所有检查，它返回 `True`。否则，它将返回 `False`。

`verify()` 函数是从上面的 `resize()` 函数中调用的。

最后一个函数是你的 `main()` 函数：

```python
def main():
    layout = [
        create_row("Input Image Folder:", "-INPUT_FOLDER-"),
        [sg.Checkbox("Recursive Search", key="-RECURSIVE-",
                     enable_events=True),
         sg.Text("Format:"),
         sg.Combo(values=["jpg", "png"], default_value="png",
                  readonly=True, key="-FORMAT-", enable_events=True)],
        create_row("Output Image Folder", "-OUTPUT_FOLDER-"),
        [
            sg.Text("Width"),
            sg.Input(key="-WIDTH-", enable_events=True, size=(10, 5)),
            sg.Text("Height"),
            sg.Input(key="-HEIGHT-", enable_events=True, size=(10, 5))
        ],
        [sg.Output(size=(80, 3))],
        [sg.Button("Resize")],
    ]

    window = sg.Window("Image Resizer", layout, size=(450, 250))
```

这个 GUI 的用户界面并不太复杂。这段代码创建了构成整个界面所需的所有元素。请注意，它还在两个地方调用了 `create_row()` 来添加输入和输出文件夹的元素。

`sg.Output` 元素会将标准输出和标准错误重定向到该元素。这让你可以使用 Python 的 `print()` 函数来告诉用户正在发生什么，因为它会被重定向到输出元素。

一旦你的布局完成，你就将它传递给 `sg.Window`，它会排列你显示中的元素，并让你设置应用程序的标题。

最后几行代码是你的事件处理逻辑：

```python
    while True:
        event, values = window.read()
        if event == "Exit" or event == sg.WIN_CLOSED:
            break
        if event == "-WIDTH-" and values["-WIDTH-"]:
            if not values["-WIDTH-"][-1].isdigit():
                window["-WIDTH-"].update(values["-WIDTH-"][:-1])
        elif event == "-HEIGHT-" and values["-HEIGHT-"]:
            if not values["-HEIGHT-"][-1].isdigit():
                window["-HEIGHT-"].update(values["-HEIGHT-"][:-1])
        elif event == "Resize":
            resize(values)

    window.close()


if __name__ == "__main__":
    main()
```



在这里，你检查事件并相应地做出响应。你关心以下事件：

*   `"-WIDTH-"`

*   `"-HEIGHT-"`

*   `"Resize"`

与宽度和高度相关的事件用于防止用户在这些字段中输入非整数的内容。"Resize" 事件会触发你的代码尝试调整图像大小。它将调用 `resize()` 函数，该函数会验证用户是否已输入开始调整大小过程所需的所有信息。

至此，你已经拥有了一个完整的程序。试一试，看看效果如何。然后，你可以开始思考所有可以添加的新功能。例如，如果能选择应用一些效果而不是调整大小，那不是更有趣吗？

### 总结

使用 Python 创建应用程序很有趣。你可以用很少的代码完成很多事情。`Pillow` 包提供了各种不同的功能，可以应用于你的图像。

在本章中，你学习了以下内容：

*   创建批处理命令行应用程序

*   使用线程运行批处理应用程序

*   模块化你的代码

*   创建批处理图形用户界面

你可以将本章学到的概念应用到本书中你学到的任何其他功能上。你可以添加水印、添加滤镜、提取 Exif 数据，等等等等。

唯一的限制是你的想象力！

## 后记

`Pillow` 是一个很棒的包。你可以用它做很多事情，而且许多其他 Python 包都依赖于 `Pillow`。我个人在撰写本书的过程中，对 `Pillow` 的功能有了很多了解。我希望你学到了很多，并能够在你的应用程序中有效地使用 `Pillow`。

在撰写本书的过程中，我得到了很多帮助。`Pillow` 团队非常友善地回答了我所有的问题。`PySimpleGUI` 团队在解决我遇到的图形用户界面示例问题方面也提供了帮助。Python 开发者社区一直是我所参与过的最友好、最乐于助人的社区之一。

我的两位技术审阅者帮助我完善了这本书，并推动我做到最好。

感谢你阅读这本书。

迈克
