![](images/cover.jpg)

![Cover: Python for Mathematics, Chapman & Hall/CRC The Python Series, written by Vincent Knight, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business, a Chapman and Hall book.](images/cover.jpg)

# Chapman & Hall/CRC The Python Series

Python has been ranked as the most popular programming language, and it is widely used in education and industry. This book series will offer a wide range of books on Python for students and professionals. Titles in the series will help users learn the language at an introductory and advanced level, and explore its many applications in data science, AI, and machine learning. Series titles can also be supplemented with Jupyter notebooks.

**Python Packages**

*Tomas Beuzen and Tiffany-Anne Timbers*

**Statistics and Data Visualisation with Python**

*Jesús Rogel-Salazar*

**Introduction to Python for Humanists**

*William J.B. Mattingly*

**Python for Scientific Computation and Artificial Intelligence**

*Stephen Lynch*

**Learning Professional Python Volume 1: The Basics**

*Usharani Bhimavarapu and Jude D. Hemanth*

**Learning Professional Python Volume 2: Advanced**

*Usharani Bhimavarapu and Jude D. Hemanth*

**Learning Advanced Python from Open Source Projects**

*Rongpeng Li*

**Foundations of Data Science with Python**

*John Mark Shea*

**Data Mining with Python: Theory, Applications, and Case Studies**

*Di Wu*

**A Simple Introduction to Python**

*Stephen Lynch*

**Introduction to Python: with Applications in Optimization, Image and Video Processing, and Machine Learning**

*David Baez-Lopez and David Alfredo Báez Villegas*

**Tidy Finance with Python**

*Christoph Frey, Christoph Scheuch, Stefan Voigt, and Patrick Weiss*

**Introduction to Quantitative Social Science with Python**

*Weiqi Zhang and Dmitry Zinoviev*

**Python Programming for Mathematics**

*Julien Guillod*

**Geocomputation with Python**

*Michael Dorman, Anita Graser, Jakub Nowosad, and Robin Lovelace*

**Python for Mathematics**

*Vincent Knight*

**BiteSize Python for Absolute Beginners: With Practice Labs, Real-World Examples, and Generative AI Assistance**

*Di Wu*

For more information about this series please visit: [https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH](https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH)

Front cover image: Mendin\Shutterstock

First edition published 2025

by CRC Press

2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2025 Vincent Knight

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](https://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-58817-9 (hbk)

ISBN: 978-1-032-58218-4 (pbk)

ISBN: 978-1-003-45186-0 (ebk)

DOI: [10.1201/9781003451860](https://doi.org/10.1201/9781003451860)

Typeset in Latin Modern font

by KnowledgeWorks Global Ltd.

Publisher's note: This book has been prepared from camera-ready copy provided by the authors.

*To Daniele, may someone who reads this book learn a fraction of what I have learnt from you. I am grateful for our friendship.*

# Preface

Welcome to this book.

This is not a book for learning to program to do mathematics. There are many excellent books that do this [[1](#refbib0_1.xhtml_refbib1), [6](#refbib0_1.xhtml_refbib6), [10](#refbib0_1.xhtml_refbib10)]. This is a book for people who would like to learn how to use programming tools to assist with when doing Mathematics.

Mathematics is often thought of as solving problems. In secondary school this can be sets of quadratic equations that need to be solved or probabilities of specific hands of cards that need to be calculated.

As one progresses further into mathematics, the subject becomes less about solving problems through mechanical calculation and more about using our mathematical knowledge and insight to choose **which problems to solve**.

This is what this book attempts to address. It aims to be a user guide for how the Python programming language can be used to reduce mechanical calculation which leaves more space to do real mathematics.

Whilst no book should ever try to stop a mathematician from picking up a pen and pencil and thinking about a problem, this one does aim to show how modern mathematicians can replace, some of, the use of their pen with openly available Python tools. For example, in [Chapter 3](#chapter3.xhtml), how to solve an equation by essentially just writing it down is covered. In [Chapter 7](#chapter7.xhtml) probabilities of specific events are simulated.

In the second part of this book, a more traditional approach of programming with Python is used to show how to build tools. Not only does this cover commonly taught programming techniques but also goes into principles of software development used in industry. For example, [Chapter 16](#chapter16.xhtml) covers a modern way of writing documentation for software and [Chapter 17](#chapter17.xhtml) covers how to write code that tests software.

This book is for you, whether you are a seasoned professional mathematician who would like to know some of the best practices for using Python or perhaps more typically, if you are a first year university student with an understanding of the mathematical topics covered. I hope you enjoy it.

# I__________________Overview

# Chapter 1Introduction

DOI: [10.1201/9781003451860-1](https://doi.org/10.1201/9781003451860-1)

## 1.1 Who is this book for?

This book aims to introduce readers to programming **for** mathematics.

It is assumed that readers are used to solving secondary school mathematics problems of the form:

Given the function *f* : ℝ → ℝ defined by *f*(*x*) = *x*² − 3*x* + 1, obtain the global minima of the function.

To solve this, you need to apply **mathematical knowledge**:

1.  Differentiate *f*(*x*) to get $\frac{df}{dx}$;

2.  Equate $\frac{df}{dx} = 0$;

3.  Use the second derivative test on the solution to the previous equation.

For each of those three steps you will usually make use of our **mathematical techniques**:

1.  Differentiate *f*(*x*):

    $$\begin{array}{l} \begin{array}{l} {\frac{df}{dx} = 2x - 3} \end{array} \end{array}$$

2.  Equate $\frac{df}{dx} = 0$:

    $$\begin{array}{l} \begin{array}{l} {2x - 3 = 0\Rightarrow x = 3/2} \end{array} \end{array}$$

3.  Use the second derivative test on the solution:

    $$\begin{array}{l} \begin{array}{l} {\frac{d^{2}f}{dx^{2}} = 2 > 0\text{~for all values of~}x} \end{array} \end{array}$$

    Thus *x* = 3/2 is the global minima of the function.

As you progress as a mathematician, **mathematical knowledge** is more prominent than **mathematical technique**: often knowing what to do is the real problem as opposed to having the technical ability to do it.

This is what this book will cover: **programming** allows you to instruct a computer to carry out mathematical techniques.

For example, you will learn how to solve the above problem by instructing a computer which **mathematical technique** to carry out.

**This book covers how to give the correct instructions to a computer.**

The following is an example; do not worry too much about the specific code used for now:

**Differentiate *f*(*x*) to get $\frac{df}{dx}$**

$$\begin{array}{l} {2x - 3} \end{array}$$

**Equate** $\frac{df}{dx} = 0$

$$\begin{array}{l} \left\{ \frac{3}{2} \right\} \end{array}$$

**Use the second derivative test on the solution**

$$\begin{array}{l} 2 \end{array}$$

[Figure 1.1](#chapter1.xhtml_fig1_1) shows a summary.

![A flow diagram showing a common mathematical problem leading to the mathematical knowledge needed to solve it followed by the mathematical techniques used.](images/fig1_1.jpg)

[Figure 1.1](#chapter1.xhtml_b1fig1_1) Knowledge versus technique in this book.

### 1.1.1 How is this book different from similar books?

A traditional structure of this book would probably be to re-order the chapters as follows:

1.  [Chapter 2](#chapter2.xhtml)

2.  Chapter on variables (seen in [Chapter 11](#chapter11.xhtml))

3.  Chapter on conditionals (seen in [Chapter 11](#chapter11.xhtml))

4.  Chapter on loops (seen in [Chapter 11](#chapter11.xhtml))

5.  Chapter on functions (seen in [Chapter 12](#chapter12.xhtml))

6.  Chapters on data structures (seen in [Chapter 12](#chapter12.xhtml))

7.  [Chapter 13](#chapter13.xhtml)

8.  Chapter on Sympy (with an overview of the topics in [Chapters 3](#chapter3.xhtml)–[5](#chapter5.xhtml) and [10](#chapter10.xhtml))

9.  [Chapter 6](#chapter6.xhtml)

10.  [Chapter 7](#chapter7.xhtml)

11.  [Chapter 8](#chapter8.xhtml)

12.  [Chapter 9](#chapter9.xhtml)

13.  [Chapter 14](#chapter14.xhtml)

14.  [Chapter 15](#chapter15.xhtml)

15.  [Chapter 16](#chapter16.xhtml)

16.  [Chapter 17](#chapter17.xhtml)

The choice to *flip* this structure and start with real use cases (and not code recipes) is deliberate. The tools covered in [Chapters 3](#chapter3.xhtml)–[10](#chapter10.xhtml) can be used with little to no programming knowledge and need only an understanding of the mathematics. Following this, the topics covered in [Chapters 11](#chapter11.xhtml)–[13](#chapter13.xhtml) let the reader expand on the knowledge and learn basics of programming. The topics and techniques covered in [Chapters 14](#chapter14.xhtml)–[17](#chapter17.xhtml) show how modern research software is designed.

## 1.2 What is in this book?

Most programming texts introduce readers to the building blocks of programming and build up to using more sophisticated tools for a specific purpose.

This is akin to teaching someone how to forge metal so as to make a nail and then slowly work up to using more sophisticated tools such as power tools to build a house.

This book will do things in a different way: you will start with using and understanding tools that are helpful to mathematicians. In the later part of the book, you will cover the building blocks and you will be able to build your own sophisticated tools.

### 1.2.1 How is this book organised?

The book is in two parts:

1.  Tools for mathematics and

2.  Building tools.

The first part of the book will not make use of any novel mathematics. Instead you will consider a number of mathematics topics that are often covered in secondary school.

*   Algebraic manipulation

*   Calculus (differentiation and integration)

*   Combinatorics (permutations and combinations)

*   Probability

*   Linear algebra

*   Sequences

*   Statistics

*   Differential equations

The questions you will tackle aim to be familiar in their presentation and description. **What will be different** is that no **by hand** calculations will be done. You will instead carry them all out using a programming language.

In the second part of the book, you will be encouraged to build your own tools for tackling problems of your choice.

Each chapter will have four parts:

*   A tutorial: you will be walked through solving a problem. You will be specifically told what to do and what to expect.

*   A how to section: this will be a shorter more succinct section that will detail how to carry out specific things.

*   A further information section: this will be a section with references to further resources as well as background information about specific things in the chapter and answers to common questions.

*   An exercise section: this will be a number of exercises that you can work on.

There are a number of different Python libraries, programming techniques and frameworks covered in this book:

*   Diátaxis ([Chapter 16](#chapter16.xhtml))

*   Recursion ([Chapter 8](#chapter8.xhtml));

*   itertools ([Chapter 6](#chapter6.xhtml))

*   random ([Chapters 7](#chapter7.xhtml))

*   statistics ([Chapters 9](#chapter9.xhtml))

*   sympy ([Chapters 3](#chapter3.xhtml)–[5](#chapter5.xhtml), [10](#chapter10.xhtml));

### 1.2.2 How to use this book?

Readers are welcome to use this book in any way they find useful; however, it is designed with the following suggestions in mind:

*   Start by following along with the tutorial. Carrying out the steps and observing the outcomes. It is not expected that a reader gains a deep understanding of a given topic when working through the tutorial. The goal here is to achieve some level of familiarity.

*   After the tutorial, work through the how to section. It is through this section that a deeper understanding is to be gained by making connections to steps taken in the tutorial. **After working through the how to section it is hoped that the reader would understand all steps taken in the tutorial**.

*   The exercise section is an opportunity for the reader to practice the topics in the how to section.

*   After working through those three sections, it is possible that some readers have further questions or would like to find more information about a given topic. This is covered in the further information section.

### 1.2.3 How is code displayed in this book?

In this book, you will see code displayed in a number of different formats. The most common is the following:

```
 4
```

This is shown as input to the programming tool “Jupyter” which is described at length in [Chapter 2](#chapter2.xhtml). As well as the input, it will also display the output (as above).

You will see typical usage instructions for particular code commands:

You will see how to write a particular language called “markdown” (covered in [Chapters 2](#chapter2.xhtml) and [16](#chapter16.xhtml)):

In [Chapters 14](#chapter14.xhtml)–[17](#chapter17.xhtml) you will also see Python code saved to Python files:

You will also see commands written for a command line tool. This is how you will start “Jupyter” in [Chapter 2](#chapter2.xhtml) but will be introduced more formally in [Chapter 14](#chapter14.xhtml).

Note that when some lines of code are long, they might include a carriage return symbol (↪):

The carriage return symbol should be ignored as it is only present in the book due to the physical constraint of the page width. The code should still be written as a single line.

## 1.3 What is **not** this book?

With thanks to the progressive understanding of the publisher, there is an online version of this book. As such, there are two specific things that are not in this book but are available in the online version:

1.  Solutions to the exercises;

2.  A collection of further information chapters; this covers specific tools like numpy for numerical mathematics as well as a more detailed description of working with Jupyter kernels.

As well as those two things, writing fixes, more exercises and new further information chapters will continue to be added to the online version.

# II__________________Tools for Mathematics

# Chapter 2Using Notebooks

DOI: [10.1201/9781003451860-2](https://doi.org/10.1201/9781003451860-2)

## 2.1 Introduction

At the advent of Calculus two mathematicians are credited with its formalisation/invention:

*   Isaac Newton

*   Gottfried Leibniz

One of the differences between the approaches taken by Newton and Leibniz is their notation. Newton denoted the derivative of a function *f* as:

$$\begin{array}{l} {Df} \end{array}$$

Leibniz denoted the derivative with the now more commonly used notation:

$$\begin{array}{l} \frac{df}{dx} \end{array}$$

The mathematics itself is unchanged: what changes is the language/notation used to communicate it. Similarly when giving instructions through code to a computer there are a number of notations, more commonly called languages available. This book will be using a language called **Python**. Python was originally designed as a teaching language but it is now popular both in academia and in industry.

## 2.2 Tutorial

This tutorial will take the reader through an example of using Jupyter notebooks. Jupyter is the interface to the Python programming language used in the first part of this book.

### 2.2.1 Installation

1.  Navigate to [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual).

2.  Identify and download the version of Python 3 for your operating system (Windows, MacOS, Linux).

3.  Run the installer. I recommend using the default choices during the installation process.

### 2.2.2 Starting a Jupyter notebook server

Open a command line tool:

1.  On **MacOS** search for terminal. See [Figure 2.1](#chapter2.xhtml_fig2_1).

2.  On **Windows** search for Anaconda Prompt (it should be available to you after installing Anaconda). See [Figure 2.2](#chapter2.xhtml_fig2_2).

![A screenshot showing the terminal application on Mac OS.](images/fig2_1.jpg)

[Figure 2.1](#chapter2.xhtml_b2fig2_1) Starting the notebook server on MacOS.

![A screenshot showing the Anaconda Prompt application on Windows.](images/fig2_2.jpg)

[Figure 2.2](#chapter2.xhtml_b2fig2_2) Starting the notebook server on Windows.

In the command line tool type (without the $):

Press Enter on your keyboard.

This will open a new page in your browser. The url bar at the top should have something that looks like: [http://localhost:8888/tree](http://localhost:8888/tree). This is the general interface to the Jupyter server. It shows the general file structure on your computer as shown in [Figure 2.3](#chapter2.xhtml_fig2_3).

![A screenshot of the jupyter notebook interface showing a collection of files and the ‘New’ button](images/fig2_3.jpg)

[Figure 2.3](#chapter2.xhtml_b2fig2_3) The Jupyter notebook interface.

### 2.2.3 Creating a new notebook

In the top right, click on the New button ([Figure 2.4](#chapter2.xhtml_fig2_4)) and click on Notebook. This will be followed by a prompt to choose the programming language to use, this is referred to as the kernel: select Python 3\. Change the name of the notebook by clicking on “Untitled” and changing the name. You will call it “introduction” as shown in [Figure 2.5](#chapter2.xhtml_fig2_5).

![A screenshot showing that Jupyter notebook interface. The "New" button has been clicked showing the list of options which include "Notebook/Python 3".](images/fig2_4.jpg)

[Figure 2.4](#chapter2.xhtml_b2fig2_4) Creating a new notebook.

![A screenshot showing the "Rename Notebook" interface. The word "Untitled" is highlighted.](images/fig2_5.jpg)

[Figure 2.5](#chapter2.xhtml_b2fig2_5) Changing the notebook name.

### 2.2.4 Organising your files

Open your file browser:

1.  File Explorer on **Windows** (see [Figure 2.7](#chapter2.xhtml_fig2_7))

2.  Finder on **MacOS** (see [Figure 2.6](#chapter2.xhtml_fig2_6))

    ![This screenshot shows the finder window with a file structure.](images/fig2_6.jpg)

    [Figure 2.6](#chapter2.xhtml_b2fig2_6) Creating a new directory on MacOS.

    ![This screenshot shows the file explorer with a file structure.](images/fig2_7.jpg)

    [Figure 2.7](#chapter2.xhtml_b2fig2_7) Creating a new directory on Windows.

Navigate to where your notebook is (this might not be immediately evident): you should see a introduction.ipynb file. Find a location on your computer where you want to keep the files for this book, using your file browser:

1.  Create a new directory called pfm (short for “Python for Mathematics”);

2.  Inside that directory create a new directory called nbs (short for “Notebooks”);

3.  Move the introduction.ipynb file to this nbs directory.

### 2.2.5 Writing some basic Python code

Go back to the Jupyter notebook server (in your browser). Use the interface to navigate to the pfm directory and inside that the nbs directory and open the introduction.ipynb notebook.

![A screenshot showing the Jupyter notebook interface. A directory tree is boxed in blue showing: "Desktop/cfm/nbs" and also contains an "introduction.ipynb" file.](images/fig2_8.jpg)

Figure 2.8 Opening a notebook.

In the first available “cell” write the following calculation:

When you have done that click on the Run button shown in [Figure 2.9](#chapter2.xhtml_fig2_9). You can also use Shift + Enter as a keyboard shortcut.

$$\begin{array}{l} 2 \end{array}$$

![A screenshot showing the Jupyter notebook interface. The "Run" button has been circled in blue.](images/fig2_9.jpg)

[Figure 2.9](#chapter2.xhtml_b2fig2_9) Running code.

[Figure 2.9](#chapter2.xhtml_fig2_9) shows two different things:

1.  The input: which is the instruction to Python to use the mathematical technique of addition to compute 2 + 2.

2.  The output: showing the output that Python has returned as a result of the instruction.

### 2.2.6 Writing markdown

One of the reasons for using Jupyter notebooks is that it allows a user to include both code and communication using something called markdown. Create a new cell and change the cell type to Markdown. Now write the following in there:

When you run that it should look like [Figure 2.10](#chapter2.xhtml_fig2_10).

![A screenshot of the Jupyter interface. This shows rendered markdown describing some mathematics. It includes rendered mathematical formula.](images/fig2_10.jpg)

[Figure 2.10](#chapter2.xhtml_b2fig2_10) Rendering markdown.

### 2.2.7 Saving your notebook to a different format

Click on File and Download As which brings up a number of formats that Jupyter notebooks can be exported to. Some of these might need other tools installed on your computer but a portable option is HTML. Click on HTML (.html). Now use your file browser and open the downloaded file. This will open in your browser a static version of the file you have been working on. This is a helpful way to share your work with someone who might not have Jupyter (or even Python).

## 2.3 How to

### 2.3.1 Install Anaconda

1.  Navigate to [https://www.anaconda.com/download/success](https://www.anaconda.com/download/success)

2.  Download the distribution of anaconda for your Operating System

3.  Run the installer

### 2.3.2 Start a Jupyter notebook server

1.  Open a command line tool (Anaconda prompt) on Windows, terminal on OS X);

2.  Type jupyter notebook and press Enter

### 2.3.3 Create a new notebook

1.  Navigate to the location you want using the Jupyter interface;

2.  Click on the new button in the top right;

3.  Rename the notebook (change Untitled in the top left to a name of your choice).

### 2.3.4 Find/open a notebook

Using a file browser you can navigate the directories and files on your computer. Jupyter notebooks appear as generic files with the .ipynb extension.

You cannot double click on these to open them, you need to navigate to them through the Jupyter interface.

### 2.3.5 Run Python code

In a Jupyter notebook cell write an instruction, for example:

and click on the Run button or use Shift + Enter as a keyboard shortcut.

### 2.3.6 Carry out basic arithmetic operations

The Python code for the following arithmetic operations are:

1.  Addition, 2 + 2: 2 + 2;

2.  Subtraction, 3 − 1: 3 - 1;

3.  Multiplication, 3 × 5: 3 * 5;

4.  Division, 20/5: 20 / 5;

5.  Exponentiation, 2⁴: 2 ** 4;

6.  Integer remainder, 5  *m**o**d*  2: 5 % 2;

7.  Combining operations, $\frac{2^{3} + 1}{4}$: (2 ** 3 + 1) / 4;

**Note** that instructions to a computer (through the code you write) need to be specific. For example, the ∧ symbol in Python does not mean exponentiation. If you were to type 2 ∧ 4, you would get an error. In later chapters you will see what the specific instructions are to carry out more complex operations.

### 2.3.7 Write markdown

To write markdown click on a cell and change the type to Markdown, you can do this by clicking on Cell, Cell Type or by using the scroll wheel in the menu bar. Markdown is a lightweight mark up language that allows you to write and include various types of formatting which include:

1.  Headings;

2.  Bold and italics;

3.  Ordered and unordered lists;

4.  Code (which will only be displayed but not run);

5.  Hyperlinks

A more detailed guide for writing markdown is given in [Section 16.2.2](#chapter16.xhtml_sec16_2_2).

### 2.3.8 Write basic LaTeX

Jupyter notebooks allow for markdown cells to not only include markdown but also include mathematics using another mark up language called LaTeX. Here is a brief overview of the syntax for arithmetic operations:

*   $a+b$ gives: *a* + *b*:

*   $a-b$ gives: *a* − *b*

*   $-a$ gives: −*a*

*   $ab$ gives *ab*

*   $a∖ cdot b$ gives *a* ⋅ *b*

*   $a∖ times b$ gives *a* × *b*

*   $a/b$ gives *a*/*b*

*   $∖ frac{a}{b}$ gives $\frac{a}{b}$

*   $a ∧ b$ gives *a^b*

The $<expression>$ delimiters create what is called an “inline” mathematics environment. You can change these to $$ <expression> $$ to give “displayed mathematics”.

You can write a matrix:

```
 \begin{pmatrix}
  a&b\\
  c&d\\
  e&f\\
\end{pmatrix}
```

gives:

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} a & b \\ c & d \\ e & f \end{pmatrix} \end{array} \end{array}$$

You can write integrals:

```
 $$
     \int_{0}ˆ{\infty}x dx
$$
```

gives:

$$\begin{array}{l} \begin{array}{l} {\int_{0}^{\infty}xdx} \end{array} \end{array}$$

You can write summations:

```
 $$
     \sum_{0}ˆ{n}i
$$
```

gives:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{0}^{n}i} \end{array} \end{array}$$

### 2.3.9 Save the output in a different format

Click on File, then Download as and choose the format you want to use. HTML is a portable option that can be viewed on most devices, note however that you cannot run the cells: what you are downloading is a static version of your notebook.

## 2.4 Exercises

1.  Create a new notebook rename it “exercises”. Navigate to it using your file browser to make sure you can find it.

2.  Write and run some Python code to carry out the following calculations.

    1.  3 + 8

    2.  3/7

    3.  456/21

    4.  $\frac{4^{3} + 2}{2 \times 5} - 5^{\frac{1}{2}}$

3.  Write a markdown cell with the following and view the rendered version:

    ```
     # Euler's equation

    $$
    e ˆ {i\pi} = -1
    $$
    ```

4.  Render the following expressions by writing markdown.

    1.  $\frac{4^{3} + 2}{2 \times 5}$

    2.  $- 5^{\frac{1}{2}}$

    3.  $\frac{df}{dx}$

    4.  ∫[5]^(12)*x*²*d**x*

    5.  $\begin{pmatrix} 4 & 12 & 3 \\ 2 & x & i \end{pmatrix}$

5.  Save your notebook to HTML and open and view it.

6.  Download the notebook available at 10.5281/zenodo.7118738 and check that you are able to open it.

## 2.5 Further information

### 2.5.1 Why use anaconda?

Python is a free and open source piece of software. One of the main reasons for its popularity is that there are a number of separate tools that work well with it, these are called libraries. Sometimes installing these libraries can require an understanding of some potential pitfalls. In scientific circles the Anaconda distribution was developed to give a single download of not only Python but a lot of commonly used libraries.

### 2.5.2 Why use Jupyter?

There are variety of ways to write and run Python:

1.  Using an interactive notebook environment like Jupyter;

2.  Using an integrated development environment and/or editor.

The second part of this book will use an editor. One strength of Jupyter is that it allows you to include communication (writing through markdown) with your code. This allows you to use code and describe what you are using it for. Another advantage is that it allows you to immediately have your output next to your input. There are some limitations to Jupyter as an editor which is why you will explore using a powerful editor in the second part of the course. In general:

1.  Jupyter is a fantastic way to interactively use and communicate code;

2.  Integrated development environments and/or editors are the correct tool to write software.

In this book you will learn to use either approach in the appropriate manner for the right task. For the first part, code will be used interactively and so you will use Jupyter notebooks.

### 2.5.3 Why can I not double click on a Jupyter notebook file?

When you double click on a file and your computer opens it in an application because a default is set for the particular file extension. For example, double clicking on main.docx will automatically open up the document using a word processor (like Microsoft word). This is because the file has the extension .docx and your operating system has set that anything with that extension will be opened in that particular application. You could also open the application and navigate to the file and open it directly.

With Jupyter notebooks no default is set by the operating system as the application that opens it is in fact a local web server in your browser. As such you do not have a choice and need to open it in the Jupyter interface.

### 2.5.4 Where can I find keyboard shortcuts for using Jupyter

In a notebook if you go to the menu bar and click on Help followed by Keyboard Shortcuts you will find a number of helpful keyboard shortcuts.

For example, when on a cell pressing Esc followed by m will turn the cell into a markdown cell.

### 2.5.5 What is markdown?

As described at [https://www.markdownguide.org/getting-started/](https://www.markdownguide.org/getting-started/):

> “Markdown is a lightweight markup language that you can use to add formatting elements to plain text documents. Created by John Gruber in 2004, Markdown is now one of the world's most popular markup languages.”

### 2.5.6 What is LaTeX?

As described at [https://www.latex-project.org/about/](https://www.latex-project.org/about/):

> “LaTeX;, which is pronounced ‘Lah-tech’ or ‘Lay-tech’ (to rhyme with ‘blech’ or ‘Bertolt Brecht’), is a document preparation system for high-quality typesetting. It is most often used for medium-to-large technical or scientific documents but it can be used for almost any form of publishing.”
> 
> “LaTeX is not a word processor! Instead, LaTeX encourages authors not to worry too much about the appearance of their documents but to concentrate on getting the right content.”

### 2.5.7 Can I use \( and \) instead of $ for LaTeX?

You will see in some places that \ (, \ ) or \ [, \ ] can be used as delimiters for LaTeX when used outside of Jupyter notebooks. This is in fact recommended for a number of reasons, one of which is given at [https://vknight.org/tex/](https://vknight.org/tex/):

> “Note that using \ ( and \ ) is preferred over $. One of the reasons is that it is easier for humans (and machines) to find the start and end of some mathematics.”

### 2.5.8 What is a markup language?

LaTeX and markdown are both examples of what is called a **markup language**. Another common example of a markup language is html (the way web pages are written). A markup language is a system that allows us to write content alongside annotations to specify how the content is to appear. This description of markdown from [https://www.markdownguide.org/getting-started/](https://www.markdownguide.org/getting-started/) applies to any markup language:

> “Using Markdown is different than using a WYSIWYG editor. In an application like Microsoft Word, you click buttons to format words and phrases, and the changes are visible immediately. Markdown isn't like that. When you create a Markdown-formatted file, you add Markdown syntax to the text to indicate which words and phrases should look different.”

In general whilst it might take a little while to learn all the intricacies of a markup language it allows for more portability and precision. Markup languages differ in complexity:

*   LaTeX is incredibly sophisticated and has a huge range of capabilities.

*   Markdown is designed to be basic with a few specific annotations to remember.

# Chapter 3Algebra

DOI: [10.1201/9781003451860-3](https://doi.org/10.1201/9781003451860-3)

## 3.1 Introduction

A typical secondary school curriculum includes Algebra which is described in the A-level syllabus as:

> “Algebra: this is an essential tool which supports and expresses mathematical reasoning and provides a means to generalise across a number of contexts.”

In practice this often means:

*   Manipulating numeric expressions;

*   Manipulating symbolic expressions;

*   Solving equations.

You can use a computer to carry out some of these techniques.

## 3.2 Tutorial

To demonstrate the ways in which a computer can assist with Algebra, in this tutorial you will solve the following two problems:

1.  Rationalise the denominator of $\frac{1}{\sqrt{2} + 1}$

2.  Consider the: *f*(*x*) = 2*x*² + *x* + 1:

    1.  Calculate the discriminant of the equation 2*x*² + *x* + 1 = 0. What does this tell you about the solutions to the equation? What does this tell you about the graph of *f*(*x*) ?

    2.  By completing the square, show that the minimum point of *f*(*x*) is $\left( - \frac{1}{4},\frac{7}{8} \right)$

To do this, a specific collection of tools available in Python will be used. Often specific sets of tools are separated into things called **libraries**. Start by telling Python that you want to use the specific library for **symbolic mathematics**:

This will allow you to solve the first part of the question. Create a variable expression and **assign** it a value of $\frac{1}{\sqrt{2} + 1}$.

$$\begin{array}{l} \frac{1}{1 + \sqrt{2}} \end{array}$$

$$\begin{array}{l} 0.41421356237309503 \end{array}$$

The sympy library has a diverse set of tools available, one of which is to algorithmically attempt to simplify an expression. Here is how to do that:

$$\begin{array}{l} {- 1 + \sqrt{2}} \end{array}$$

This implies that:

$$\begin{array}{l} \begin{array}{l} {\frac{1}{\sqrt{2} + 1} = - 1 + \sqrt{2}} \end{array} \end{array}$$

Multiplying both sides by $\sqrt{2} + 1$ gives:

$$\begin{array}{l} {1 = \frac{1}{\sqrt{2} + 1} \times \left( \sqrt{2} + 1 \right) = \left( - 1 + \sqrt{2} \right) \times \left( \sqrt{2} + 1 \right)} \end{array}$$

The sympy.simplify command did not give much insight into what happened but you can confirm the above manipulation by expanding $\left( - 1 + \sqrt{2} \right) \times \left( \sqrt{2} + 1 \right)$. Here is how to do that:

$$\begin{array}{l} 1 \end{array}$$

The sympy library allows you to carry out basic expression manipulation. Now consider the second part of the question:

1.  Consider the: *f*(*x*) = 2*x*² + *x* + 1:

2.  Calculate the of the equation 2*x*² + *x* + 1 = 0. What does this tell you about the solutions to the equation? What does this tell you about the graph of *f*(*x*) ?

3.  By completing the square, show that the minimum point of *f*(*x*) is $\left( - \frac{1}{4},\frac{7}{8} \right)$

Start by reassigning the value of the variable expression to be the expression: 2*x*² + *x* + 1.

$$\begin{array}{l} {2x^{2} + x + 1} \end{array}$$

The first line communicates to the code that x is going to be a symbolic variable.

You can immediately use this to compute the:

$$\begin{array}{l} {- 7} \end{array}$$

Now, complement this with mathematical knowledge: if a quadratic has a negative discriminant, then it does not have any roots and all the values are of the same sign as the coefficient of *x*². Which in this case is 2 > 0. Confirm this by directly creating the equation. Do this by creating a variable equation and assigning it the equation which has a lhs and a rhs:

$$\begin{array}{l} {2x^{2} + x + 1 = 0} \end{array}$$

Now ask sympy to solve it:

$$\begin{array}{l} \left\{ - \frac{1}{4} - \frac{\sqrt{7}i}{4}, - \frac{1}{4} + \frac{\sqrt{7}i}{4} \right\} \end{array}$$

Indeed the only solutions are imaginary numbers: this confirms that the graph of *f*(*x*) is a convex parabola that is above the *y* = 0 line. Now complete the square so that you can write:

$$\begin{array}{l} \begin{array}{l} {f(x) = a(x - b)^{2} + c} \end{array} \end{array}$$

for some values of *a,b,c*. Create variables that have those 3 constants as value but also create a variable completed_square and assign it the general expression:

$$\begin{array}{l} {a( - b + x)^{2} + c} \end{array}$$

Expand this:

$$\begin{array}{l} {ab^{2} - 2abx + ax^{2} + c} \end{array}$$

Use sympy to solve the various equations that arise from comparing the coefficients of:

$$\begin{array}{l} \begin{array}{l} {f(x) = 2x^{2} + x + 1} \end{array} \end{array}$$

with the completed square. First, you see that the coefficient of *x*² gives you an equation:

$$\begin{array}{l} \begin{array}{l} {a = 2} \end{array} \end{array}$$

For completeness write the code that solves this trivial equation:

$$\begin{array}{l} \begin{array}{l} \left\{ 2 \right\} \end{array} \end{array}$$

Now substitute this value of *a* into the completed square and update the variable with the new value:

$$\begin{array}{l} \begin{array}{l} {c + 2( - b + x)^{2}} \end{array} \end{array}$$

Now look at the expression with the two remaining constants:

$$\begin{array}{l} \begin{array}{l} {2b^{2} - 4bx + c + 2x^{2}} \end{array} \end{array}$$

Comparing the coefficients of *x* gives:

$$\begin{array}{l} \begin{array}{l} {- 4b = 1} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{1}{4} \right\} \end{array} \end{array}$$

Substitute this value of *b* back into our expression. Make a point to tell sympy to treat 1/4 symbolically and to not calculate the numeric value:

$$\begin{array}{l} \begin{array}{l} {c + 2\left( x + \frac{1}{4} \right)^{2}} \end{array} \end{array}$$

Expand this to see the expression with the one remaining constant gives:

$$\begin{array}{l} \begin{array}{l} {c + 2x^{2} + x + \frac{1}{8}} \end{array} \end{array}$$

This gives a final equation for the constant term:

$$\begin{array}{l} \begin{array}{l} {c + 1/8 = 1} \end{array} \end{array}$$

Now use sympy to find the value of *c*:

$$\begin{array}{l} \begin{array}{l} \left\{ \frac{7}{8} \right\} \end{array} \end{array}$$

As before substitute in and update the value of completed_square:

$$\begin{array}{l} \begin{array}{l} {2\left( x + \frac{1}{4} \right)^{2} + \frac{7}{8}} \end{array} \end{array}$$

Using this shows that the there are indeed no values of *x* which give negative values of *f*(*x*) as *f*(*x*) is a square added to a constant. The minimum is when *x* = −1/4 which gives: *f*(−1/4) = 7/8:

$$\begin{array}{l} \begin{array}{l} \frac{7}{8} \end{array} \end{array}$$

## 3.3 How to

### 3.3.1 Create a symbolic numeric value

To create a symbolic numerical value use sympy.S.

For example:

$$\begin{array}{l} \begin{array}{l} 3 \end{array} \end{array}$$

If you combine a symbolic value with a non-symbolic value, it will automatically give a symbolic value:

$$\begin{array}{l} \begin{array}{l} \frac{1}{3} \end{array} \end{array}$$

### 3.3.2 Get the numerical value of a symbolic expression

You can get the numerical value of a symbolic value using float or int:

*   float will give the numeric approximation in {*R*}

*   int will give the integer value

For example, to create a symbolic numeric variable with value *f**r**a**c*15:

$$\begin{array}{l} \begin{array}{l} \frac{1}{5} \end{array} \end{array}$$

To get the numerical value:

```
 0.2
```

To get the integer part:

```
 0
```

### 3.3.3 Factor an expression

Use the sympy.factor tool to factor expressions.

For example:

$$\begin{array}{l} \begin{array}{l} {(x - 3)(x + 3)} \end{array} \end{array}$$

### 3.3.4 Expand an expression

Use the sympy.expand tool to expand expressions.

For example:

$$\begin{array}{l} \begin{array}{l} {x^{2} - 9} \end{array} \end{array}$$

### 3.3.5 Simplify an expression

Use the sympy.simplify tool to simplify an expression.

For example:

$$\begin{array}{l} \begin{array}{l} {x^{2} - 9} \end{array} \end{array}$$

### 3.3.6 Solve an equation

Use the sympy.solveset tool to solve an equation. It takes two values as inputs. The first is either:

*   An expression for which a root is to be found

*   An equation

The second is the variable you want to solve for.

Here is how you can use sympy to obtain the roots of the general:

$$\begin{array}{l} \begin{array}{l} {ax^{2} + bx + c} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{b}{2a} - \frac{\sqrt{- 4ac + b^{2}}}{2a}, - \frac{b}{2a} + \frac{\sqrt{- 4ac + b^{2}}}{2a} \right\} \end{array} \end{array}$$

Here is to solve the same equation but not for *x* but for *b*:

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{ax^{2} + c}{x} \right\} \end{array} \end{array}$$

It is however clearer to specifically write the equation to solve:

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{b}{2a} - \frac{\sqrt{- 4ac + b^{2}}}{2a}, - \frac{b}{2a} + \frac{\sqrt{- 4ac + b^{2}}}{2a} \right\} \end{array} \end{array}$$

### 3.3.7 Substitute a value into an expression

Given a sympy expression it is possible to substitute values into it using the .subs() tool.

It is possible to pass multiple variables at a time. For example, to substitute the values for *a,b,c* into the:

$$\begin{array}{l} \begin{array}{l} {x^{2} + \frac{7x}{8}} \end{array} \end{array}$$

## 3.4 Exercises

**If you are not sure how to do something, have a look at the “How To” section**.

1.  Simplify the following expressions.

    1.  $\frac{3}{\sqrt{3}}$

    2.  $\frac{2^{78}}{2^{12}2^{- 32}}$

    3.  8⁰

    4.  *a*⁴*b*^(−2) + *a*³*b*² + *a*⁴*b*⁰

2.  Solve the following equations.

    1.  *x* + 3 = −1

    2.  3*x*² − 2*x* = 5

    3.  *x*(*x* − 1)(*x* + 3) = 0

    4.  4*x*³ + 7*x* − 24 = 1

3.  Consider the equation: $x^{2} + 4 - y = \frac{1}{y}$.

    1.  Find the solution to this equation for *x*.

    2.  Obtain the specific solution when *y* = 5. Do this in two ways: substitute the value into your equation and substitute the value into your solution.

4.  Consider: *f*(*x*) = 4*x*² + 16*x* + 25

    1.  Calculate the discriminant of the equation 4*x*² + 16*x* + 25 = 0. What does this tell you about the solutions to the equation? What does this tell you about the graph of *f*(*x*) ?

    2.  By completing the square, show that the minimum point of *f*(*x*) is (−2, 9)

5.  Consider: *f*(*x*) = −3*x*² + 24*x* − 97

    1.  Calculate the discriminant of the equation −3*x*² + 24*x* − 97 = 0. What does this tell you about the solutions to the equation? What does this tell you about the graph of *f*(*x*) ?

    2.  By completing the square, show that the maximum point of *f*(*x*) is (4, −49).

6.  Consider the function *f*(*x*) = *x*² + *a**x* + *b*.

    1.  Given that *f*(0) = 0 and *f*(3) = 0 obtain the values of *a* and *b*.

    2.  By completing the square, confirm that graph of *f*(*x*) has a line of symmetry at $x = \frac{3}{2}$.

## 3.5 Further information

### 3.5.1 Why is some code in separate libraries?

When you run the import sympy command you are telling Python that you want to use a specific set of tools. You will see other examples of this throughout this book. One of the advantages of having code in libraries is that it is more efficient for Python to only use what is needed. There are two types of Python libraries:

*   Those that are parts of the so-called “standard library”: these are parts of Python itself.

*   Those that are completely separate: sympy is one such example of this.

This separation allows for the development of tools to be independent of each other. The developers of sympy do not need to coordinate with the developers of Python to make new releases of the software.

### 3.5.2 Why do I need to use sympy?

sympy is the library for symbolic mathematics. There are other python libraries for carrying out mathematics in Python. For example, compute the value of the following expression:

$$\begin{array}{l} \begin{array}{l} {(\sqrt{2} + 2)^{2} - 2} \end{array} \end{array}$$

You could compute this using the math library (for the square root tool):

$$\begin{array}{l} 9.65685424949238 \end{array}$$

You could also make use of the fact that you do not need a square root tool at all:

$$\begin{array}{l} \begin{array}{l} {(\sqrt{2} + 2)^{2} - 2 = (2^{1/2} + 2)^{2} - 2} \end{array} \end{array}$$

$$\begin{array}{l} 9.65685424949238 \end{array}$$

You see that in both those instances, you have a numeric value for the expression that seems to be precise up to 14 decimal places.

However, that is **not** the exact value of that expression. The exact value of the expression needs to be computed symbolically:

$$\begin{array}{l} \begin{array}{l} {4 + 4\sqrt{2}} \end{array} \end{array}$$

This is one example of why sympy is an effective tool for mathematicians. The other one seen in this chapter is being able to compute expressions with no numerical value at all:

$$\begin{array}{l} \begin{array}{l} {(a - b)(a + b)} \end{array} \end{array}$$

### 3.5.3 Why do I sometimes see from sympy import *?

There a number of resources available from which you can learn to use sympy. In some instances you will not see import sympy but instead you will see from sympy import *.

**This it not a good way to do it.**

What this does is taking all the tools inside of sympy and putting it at the same level of all the other tools available to you. The problem with doing this is that it no longer makes your code clear. An example of this are trigonometric functions. These exist in a number of libraries:

$$\begin{array}{l} \begin{array}{l} 1 \end{array} \end{array}$$

```
 1.0
```

One of these tools allows you to carry out exact computations:

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

```
 0.7071067811865476
```

If you chose to import all the functionality using from sympy import *, then you cannot tell immediately which function you are using (except from its output):

```
 0.7071067811865476
```

In that case the second import has overwritten the first.

### 3.5.4 How to extract a solution from the output of sympy.solveset?

In some cases you might want to directly access the items in a solution set. For example, consider the equation (*x* − 1)(*x* − 2).

$$\begin{array}{l} \begin{array}{l} \left\{ 1,2 \right\} \end{array} \end{array}$$

The set_of_solutions has value the **set** of solutions of the equation. If you wanted to access them directly, you can use the following:

$$\begin{array}{l} {(1,2)} \end{array}$$

This creates a **finite** ordered tuple of the solutions. You can use concepts that are covered in [Chapter 6](#chapter6.xhtml) and access them directly. Because there are two roots you can use the following to create two new variables:

Substitute these values directly into the expression:

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

Note that this is not always possible to get a finite ordered tuple of the solutions, for example, there are some equations where the set of solutions is an infinite set:

$$\begin{array}{l} \begin{array}{l} {\left\{ 10n\pi + \frac{5\pi}{2}\;{} \middle| {}\; n \in \mathbb{Z} \right\} \cup \left\{ 10n\pi + \frac{15\pi}{2}\;{} \middle| {}\; n \in \mathbb{Z} \right\}} \end{array} \end{array}$$

### 3.5.5 Why do I sometimes see import sympy as sym?

In some resources you will see that instead of import sympy people use: import sympy as sym. This is called **aliasing**. This is common and takes advantage of the fact that Python can import a library and give it an alias/nickname at the same time:

So with sympy you can use:

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

There is nothing stopping you using whatever alias you want:

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{2}}{2} \end{array} \end{array}$$

# Chapter 4Calculus

DOI: [10.1201/9781003451860-4](https://doi.org/10.1201/9781003451860-4)

The A-level syllabus describes Calculus as:

> “Calculus: this is a fundamental element which describes change in dynamic situations and underlines the links between functions and graphs.”

In practice this often means:

*   taking of functions;

*   functions;

*   functions.

Here you will see how to instruct a computer to carry out these techniques.

## 4.1 Tutorial

You will solve the following problem using a computer to assist with the technical aspects:

Consider the function $f(x) = \frac{24x(a - 4x) + 2(a - 8x)(b - 4x)}{(b - 4x)^{4}}$

1.  Given that $\frac{df}{dx}|_{x = 0} = 0$, $\frac{d^{2}f}{dx^{2}}|_{x = 0} = - 1$ and that *b* > 0 find the values of *a* and *b*.

2.  For the specific values of *a* and *b*, find

    1.  $\lim\limits_{x \rightarrow 0}f(x)$;

    2.  $\lim\limits_{x \rightarrow \infty}f(x)$;

    3.  ∫*f*(*x*)*d**x*;

    4.  ∫[5]^(20)*f*(*x*)*d**x*.

Sympy is once again the library you will use for this. You will start by creating a variable expression that has the value of the expression of *f*(*x*):

$$\begin{array}{l} \begin{array}{l} \frac{24x(a - 4x) + (2a - 16x)(b - 4x)}{(b - 4x)^{4}} \end{array} \end{array}$$

You will use sympy.diff to calculate the derivative. This tool takes two inputs:

*   the first is the expression you are differentiating. Essentially this is the numerator of $\frac{df}{dx}$.

*   the second is the variable you are differentiating with respect to. This is the denominator of $\frac{df}{dx}$.

You have imported import sympy as sym so you are going to write sym.diff:

$$\begin{array}{l} \begin{array}{l} {\frac{16a - 16b - 64x}{(b - 4x)^{4}} + \frac{16 \cdot \left( 24x(a - 4x) + (2a - 16x)(b - 4x) \right)}{(b - 4x)^{5}}} \end{array} \end{array}$$

Factorise that to make it slightly clearer:

$$\begin{array}{l} \begin{array}{l} \frac{16\left( - 3ab - 12ax + b^{2} + 16bx + 16x^{2} \right)}{( - b + 4x)^{5}} \end{array} \end{array}$$

You will now create the first equation, which is obtained by substituting *x* = 0 into the value of the derivative and equating that to 0:

$$\begin{array}{l} \begin{array}{l} {\frac{32a}{b^{4}} + \frac{16a - 16b}{b^{4}} = 0} \end{array} \end{array}$$

Factor that equation:

$$\begin{array}{l} \begin{array}{l} {\frac{16 \cdot (3a - b)}{b^{4}} = 0} \end{array} \end{array}$$

Now you are going to create the second equation, substituting *x* = 0 into the value of the second derivative. Calculate the second derivative by passing a third (optional) input to sym.diff:

$$\begin{array}{l} \begin{array}{l} \frac{64\left( - 1 - \frac{8( - a + b + 4x)}{b - 4x} + \frac{10 \cdot \left( 12x(a - 4x) + (a - 8x)(b - 4x) \right)}{(b - 4x)^{2}} \right)}{(b - 4x)^{4}} \end{array} \end{array}$$

Equate this expression to −1:

$$\begin{array}{l} \begin{array}{l} {\frac{64 \cdot \left( \frac{10a}{b} - 1 - \frac{8( - a + b)}{b} \right)}{b^{4}} = - 1} \end{array} \end{array}$$

Now solve the first equation to obtain a value for *a*:

$$\begin{array}{l} \begin{array}{l} \left\{ \frac{b}{3} \right\} \end{array} \end{array}$$

Now to substitute that value for *a* and solve the second equation for *b*:

$$\begin{array}{l} \begin{array}{l} {- \frac{192}{b^{4}} = - 1} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \left\{ - 2\sqrt{2} \cdot \sqrt[4]{3},2\sqrt{2} \cdot \sqrt[4]{3}, - 2\sqrt{2} \cdot \sqrt[4]{3}i,2\sqrt{2} \cdot \sqrt[4]{3}i \right\} \end{array} \end{array}$$

Recalling the question you know that *b* > 0, thus $b = 2\sqrt{2}\sqrt[4]{3}$ and $a = \frac{2\sqrt{2}\sqrt[4]{3}}{3}$. You will substitute these values back and finish the question:

$$\begin{array}{l} \begin{array}{l} \frac{24x\left( - 4x + \frac{2\sqrt{2} \cdot \sqrt[4]{3}}{3} \right) + \left( - 16x + \frac{4\sqrt{2} \cdot \sqrt[4]{3}}{3} \right)\left( - 4x + 2\sqrt{2} \cdot \sqrt[4]{3} \right)}{\left( - 4x + 2\sqrt{2} \cdot \sqrt[4]{3} \right)^{4}} \end{array} \end{array}$$

You are using the sym.root command for the generic *n*th root. You can confirm this:

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {- 1} \end{array} \end{array}$$

Now you will calculate the using sym.limit, this takes three inputs:

*   The expression you are taking the limit of.

*   The variable that is changing.

*   The value that the variable is tending towards.

$$\begin{array}{l} \begin{array}{l} \frac{\sqrt{3}}{36} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} 0 \end{array} \end{array}$$

Now you are going to calculate the **indefinite** integral using sympy.integrate. This tool takes two inputs as:

*   the first is the expression you're integrating. This is the *f* in ∫[*a*]^(*b*)*f**d**x*.

*   the second is the remaining information needed to calculate the integral: *x*.

$$\begin{array}{l} \begin{array}{l} \frac{x\left( 6x - \sqrt{2} \cdot \sqrt[4]{3} \right)}{12 \cdot \left( 4x^{3} - 6\sqrt{2} \cdot \sqrt[4]{3}x^{2} + 6\sqrt{3}x - \sqrt{2} \cdot 3^{\frac{3}{4}} \right)} \end{array} \end{array}$$

If you want to calculate a **definite** integral, then instead of passing the single variable you pass a tuple which contains the variables as the bounds of integration:

$$\begin{array}{l} \begin{array}{l} {- \frac{5\left( - 5000\sqrt{2} \cdot \sqrt[4]{3} - 1200\sqrt{3} + 75\sqrt{2} \cdot 3^{\frac{3}{4}} + 119997 \right)}{2\left( - 32000 - 120\sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 2400\sqrt{2} \cdot \sqrt[4]{3} \right)\left( - 500 - 30\sqrt{3} + \sqrt{2} \cdot 3^{\frac{3}{4}} + 150\sqrt{2} \cdot \sqrt[4]{3} \right)}} \end{array} \end{array}$$

## 4.2 How to

### 4.2.1 Calculate the derivative of an expression.

You can calculate the derivative of an expression using sympy.diff which takes, an expression, a variable and a degree.

The default value of degree is 1\. For example, to compute $\frac{d(4x^{3} + 2x + 1}{dx}$:

$$\begin{array}{l} \begin{array}{l} {12x^{2} + 2} \end{array} \end{array}$$

To compute the second derivative: $\frac{d^{2}(4x^{3} + 2x + 1)}{dx^{2}}$

$$\begin{array}{l} \begin{array}{l} {24x} \end{array} \end{array}$$

### 4.2.2 Calculate the indefinite integral of an expression.

You can calculate the indefinite integral of an expression using sympy.integrate, which takes an expression and a variable.

For example, to compute ∫4*x*³ + 2*x* + 1*d**x*:

$$\begin{array}{l} \begin{array}{l} {x^{4} + x^{2} + x} \end{array} \end{array}$$

### 4.2.3 Calculate the definite integral of an expression.

You can calculate the definite integral of an expression using sympy.integrate. The first argument is an expression but instead of passing a variable as the second argument you pass a tuple with the variable as well as the upper and lower bounds of integration.

For example, to compute ∫[0]⁴4*x*³ + 2*x* + 1*d**x*:

$$\begin{array}{l} \begin{array}{l} 276 \end{array} \end{array}$$

### 4.2.4 Use ∞

In sympy you can access ∞ using sym.oo:

For example:

$$\begin{array}{l} \begin{array}{l} \infty \end{array} \end{array}$$

### 4.2.5 Calculate limits of an expression

You can calculate using sympy.limit. The first argument is the expression, then the variable and finally the expression the variable tends to.

For example, to compute $\lim\limits_{h \rightarrow 0}\frac{4x^{3} + 2x + 1 - 4(x - h)^{3} - 2(x - h) - 1}{h}$:

$$\begin{array}{l} \begin{array}{l} {12x^{2} + 2} \end{array} \end{array}$$

## 4.3 Exercises

1.  For each of the following functions calculate $\frac{df}{dx}$, $\frac{d^{2}f}{dx^{2}}$ and ∫*f*(*x*)*d**x*.

    1.  *f*(*x*) = *x*

    2.  $f(x) = x^{\frac{1}{3}}$

    3.  *f*(*x*) = 2*x*(*x* − 3)(sin (*x*) − 5)

    4.  $f(x) = 3x^{3} + 6\sqrt{x} + 3$

2.  Consider the function *f*(*x*) = 2*x* + 1. By differentiating **from first principles** show that *f*^′(*x*) = 2.

3.  Consider the second derivative *f*^(′′)(*x*) = 6*x* + 4 of some cubic function *f*(*x*).

    1.  Find *f*^′(*x*)

    2.  You are given that *f*(0) = 10 and *f*(1) = 13, find *f*(*x*).

    3.  Find all the stationary points of *f*(*x*) and determine their nature.

4.  Consider the function $f(x) = \frac{2}{3}x^{3} + bx^{2} + 2x + 3$, where *b* is some undetermined coefficient.

    1.  Find *f*^′(*x*) and *f*^(′′)(*x*).

    2.  You are given that *f*(*x*) has a stationary point at *x* = 2. Use this information to find *b*.

    3.  Find the coordinates of the other stationary point.

    4.  Determine the nature of all stationary points.

5.  Consider the functions *f*(*x*) = −*x*² + 4*x* + 4 and *g*(*x*) = 3*x*² − 2*x* − 2.

    1.  Create a variable turning_points which has value the turning points of *f*(*x*).

    2.  Create variable intersection_points which has value of the points where *f*(*x*) and *g*(*x*) intersect.

    3.  Using your answers to part b. calculate the area of the region between *f* and *g*. Assign this value to a variable area_betyouen.

## 4.4 Further information

### 4.4.1 How can you plot a function

It is possible to plot a function using sympy using the sympy.plot function:

So for example, here is a plot of *f*(*x*) = *x*² + 3*x* + 1:

![A plot of a cubic function with the x axis going from −10 to 10.](images/ufig4_1.jpg)

It is possible to specify the *x* and combine it with other plots:

![A plot of a cubic function with the x axis going from −5 to 5.](images/ufig4_2.jpg)

**This plotting solution is good if you want to take a look at a function quickly but it is not recommended.** The main python library for plotting is called matplotlib and is covered in a chapter of the online version of the book.

# Chapter 5Matrices

DOI: [10.1201/9781003451860-5](https://doi.org/10.1201/9781003451860-5)

Matrices form the building block of an area of mathematics referred to as Linear Algebra. The dictionary definition of a matrix is:

> “A group of numbers or other symbols arranged in a rectangle that can be used together as a single unit to solve particular mathematical problems.”

The particular mathematical problems referred to usually correspond to solving large systems of linear equations. However, they have become an area of interest in their own right and manipulating matrices usually corresponds to:

*   calculating the determinant of a matrix

*   calculating the inverse of a matrix

Here you will see how to instruct a computer to carry out these techniques. In this chapter you will cover:

*   Creating matrices.

*   Manipulating matrices.

*   Solving a system of linear equations using matrices.

## 5.1 Tutorial

You will solve the following problem using a computer to assist with the technical aspects:

The matrix *A* is given by $A = \begin{pmatrix} a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & 2 \end{pmatrix}$.

1.  Find the determinant of *A*

2.  Hence find the values of *a* for which *A* is singular.

3.  For the following values of *a*, when possible obtain *A*^(−1) and confirm the result by computing *A**A*^(−1):

    1.  *a* = 0;

    2.  *a* = 1;

    3.  *a* = 2;

    4.  *a* = 3.

sympy is once again the library you will use for this. You will start by defining the matrix *A*:

You can now create a variable and assign it the value of the determinant of *A*:

$$\begin{array}{l} \begin{array}{l} {2a^{2} - 2a} \end{array} \end{array}$$

A matrix is singular if it has 0\. You can find the values of *a* for which this occurs:

$$\begin{array}{l} \begin{array}{l} \left\{ 0,1 \right\} \end{array} \end{array}$$

Thus, it is not possible to find the inverse of *A* for *a* ∈ {0, 1}. However for *a* = 2:

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{3}{4} & {- \frac{1}{4}} & {- \frac{1}{4}} \\ {- \frac{1}{4}} & \frac{3}{4} & {- \frac{1}{4}} \\ {- \frac{1}{4}} & {- \frac{1}{4}} & \frac{3}{4} \end{bmatrix} \end{array} \end{array}$$

To carry out matrix multiplication you use the @ symbol:

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \end{array} \end{array}$$

and for *a* = 3:

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{5}{12} & {- \frac{1}{12}} & {- \frac{1}{6}} \\ {- \frac{1}{12}} & \frac{5}{12} & {- \frac{1}{6}} \\ {- \frac{1}{6}} & {- \frac{1}{6}} & \frac{2}{3} \end{bmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \end{array} \end{array}$$

## 5.2 How to

### 5.2.1 Create a matrix

You create a matrix using the sympy.Matrix tool. Combine this with nested square brackets [] so that every row is also inside square brackets.

For example, the following creates the matrix:

$$\begin{array}{l} \begin{array}{l} {B = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 2 & 3 & 4 \\ 5 & 6 & 7 & 8 \\ 9 & 10 & 11 & 12 \end{bmatrix} \end{array} \end{array}$$

### 5.2.2 Calculate the determinant of a matrix

To calculate the determinant of a matrix, use the .det tool.

For example, the determinant of the following matrix:

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} 1 & 5 \\ 5 & 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {- 24} \end{array} \end{array}$$

### 5.2.3 Calculate the inverse of a matrix

To calculate the inverse of a matrix, use the .inv tool.

For example, to calculate the inverse of:

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} {1/2} & 1 \\ 5 & 0 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 0 & \frac{1}{5} \\ 1 & {- \frac{1}{10}} \end{bmatrix} \end{array} \end{array}$$

### 5.2.4 Multiply matrices by a scalar

To multiple a matrix by a scalar use the * operator. For example, to multiply the following matrix by 6:

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{6}{5} & 6 \\ 6 & 6 \end{bmatrix} \end{array} \end{array}$$

### 5.2.5 Add matrices together

To add matrices use the + operator. For example to compute:

$$\begin{array}{l} \begin{array}{l} {\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} + \begin{pmatrix} {4/5} & 0 \\ 0 & 0 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \end{array} \end{array}$$

### 5.2.6 Multiply matrices together

To multiply matrices together you use the @ operator. For example, to compute:

$$\begin{array}{l} \begin{array}{l} {\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} {4/5} & 0 \\ 0 & 0 \end{pmatrix}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix} \end{array} \end{array}$$

### 5.2.7 Create a vector

A vector is essentially a matrix with a single row or column. For example, to create the vector:

$$\begin{array}{l} \begin{array}{l} \begin{pmatrix} 3 \\ 2 \\ 1 \end{pmatrix} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} 3 \\ 2 \\ 1 \end{bmatrix} \end{array} \end{array}$$

### 5.2.8 Solve a linear system

To solve a given linear system that can be represented in matrix form, create the corresponding matrix and vector and the matrix. For example, to solve the following equations:

$$\begin{array}{l} \begin{array}{l} \begin{array}{l} {x + 2y = 3} \\ {3x + y + 2z = 4} \\ {- y + z = 1} \end{array} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} {- \frac{5}{3}} \\ \frac{7}{3} \\ \frac{10}{3} \end{bmatrix} \end{array} \end{array}$$

## 5.3 Exercises

1.  Obtain the determinant and the inverse of the following matrices:

    1.  $A = \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$

    2.  $B = \begin{pmatrix} {1/5} & 1 & 5 \\ 3 & 1 & 6 \\ 1 & 2 & 1 \end{pmatrix}$

    3.  $C = \begin{pmatrix} {1/5} & 5 & 5 \\ 3 & 1 & 7 \\ a & b & c \end{pmatrix}$

2.  Compute the following:

    1.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$

    2.  $\pi\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

    3.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix} + \pi\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

    4.  $500\begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} {1/\pi} & {2\pi} \\ {3/\pi} & 1 \end{pmatrix}$

3.  The matrix *A* is given by $A = \begin{pmatrix} a & 4 & 2 \\ 1 & a & 0 \\ 1 & 2 & 1 \end{pmatrix}$.

    1.  Find the determinant of *A*

    2.  Hence find the values of *a* for which *A* is singular.

    3.  State, giving a brief reason in each case, whether the simultaneous equations

        $$\begin{array}{l} \begin{array}{l} \begin{array}{l} {ax + 4y + 2z = 3a} \\ {x + ay = 1} \\ {x + 2y + z = 3} \end{array} \end{array} \end{array}$$

        have any solutions when:

        1.  i.*a* = 3

        2.  ii.*a* = 2

4.  The matrix *D* is given by $D = \begin{pmatrix} a & 2 & 0 \\ 3 & 1 & 2 \\ 0 & {- 1} & 1 \end{pmatrix}$ where *a* ≠ 2.

    1.  Find *D*^(−1).

    2.  Hence or otherwise, solve the equations:

        $$\begin{array}{l} \begin{array}{l} \begin{array}{l} {ax + 2y = 3} \\ {3x + y + 2z = 4} \\ {- y + z = 1} \end{array} \end{array} \end{array}$$

## 5.4 Further information

### 5.4.1 Why does this book not discuss commenting of code?

In Python it is possible to write statements that are ignored using the # symbol. This creates something called a “comment”. For example:

Comments like these often do not add to the readability of the code. In fact they can make the code less readable or at worse confusing [[4](#refbib0_1.xhtml_refbib4)].

In this section of the book there is in fact no need for comments like this as you are mainly using tools that are well-documented. Furthermore when using Jupyter notebooks you can add far more to the readability of the code by adding prose alongside our code instead of using small brief inline comments.

This does not mean that readability of code is not important.

In [Chapter 12](#chapter12.xhtml), you will start to write functions and emphasis will be given there on readability and documenting (as opposed to commenting) the code written. A specific discussion about using a tool called a **docstring** as opposed to a comment will be covered.

In [Chapters 15](#chapter15.xhtml) and [17](#chapter17.xhtml), there is more information on how to ensure code is readable and understandable.

### 5.4.2 Why use @ for matrix multiplication and not *?

With sympy it is in fact possible to use the * operator for matrix multiplication:

$$\begin{array}{l} \begin{array}{l} \begin{bmatrix} \frac{4}{25} & 0 \\ \frac{4}{5} & 0 \end{bmatrix} \end{array} \end{array}$$

However, there are other libraries that can be used for linear algebra and in those libraries the * does not do matrix multiplication, it does element-wise multiplication instead. So for clarity it is preferred to use @ throughout.

### 5.4.3 Is Numpy a library that can be used for linear algebra?

numpy is one of the most popular and important libraries in the Python ecosystem. It is in fact the best library to use when doing linear algebra as it is computationally efficient, **however**, it cannot handle symbolic variables which is why you are seeing how to use Sympy here. An introduction to numpy is covered in a chapter of the online version of the book.

# Chapter 6Combinatorics

DOI: [10.1201/9781003451860-6](https://doi.org/10.1201/9781003451860-6)

Combinatorics is the mathematical area interested in specific finite sets. In a lot of instances this comes down to counting things and is often first encountered by mathematicians through combinations and permutations. Computers are useful when doing this as they can be used to generate the finite sets considered. You can essentially count things “by hand” (using a computer) to confirm theoretic results.

## 6.1 Tutorial

You will solve the following problem using a computer to illustrate how a computer can be used to solve combinatorial problems:

The digits 1, 2, 3, 4, and 5 are arranged in random order, to form a five-digit number.

1.  How many different five-digit numbers can be formed?

2.  How many different five-digit numbers are:

    1.  Odd

    2.  Less than 23000

Firstly you are going to get the 5 digits. Python has a tool for this called range which directly gives the integers from a given bound to another:

```
 range(1, 6)
```

At present that is only the instructions for generating the integers from 1 to 5 (the 6 is a strict upper bound). You can transform this to a tuple, using the tuple tool:

```
 (1, 2, 3, 4, 5)
```

The question is asking for all the permutations of size 5 of that set. The main tool for this is a library specifically designed to iterate over objects in different ways: itertools.

```
 <itertools.permutations at 0x103a548b0>
```

That is again only the set of instructions, to view the actual permutations you will transform this into a tuple. You will overwrite the value of permutations to not be the instructions but the actual tuple of all the permutations:

```
 ((1,   2,   3,   4,   5),
 (1,   2,   3,   5,   4),
 (1,   2,   4,   3,   5),
 (1,   2,   4,   5,   3),
 ...
 (5,   4, 2, 3, 1),
 (5,   4, 3, 1, 2),
 (5,   4, 3, 2, 1))
```

Now to answer the question you need to find out how many tuples are in that tuple. You do this using the Python len tool which returns the length of something:

```
 120
```

You can confirm this to be correct as you know that there are 5! ways of arranging those numbers. The math library has a factorial tool:

```
 120
```

In order to find out how many 5 digit numbers are odd you are going to compute the following sum:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{\pi \in \Pi}\pi_{5}\quad{mod}\,\, 2} \end{array} \end{array}$$

Where Π is the set of permutations and *π*[5] denotes the 5th (and last) element of the permutation. So for example, if the first element of Π was (1, 2, 3, 4, 5) then *π*[5] = 5 and 5 mod 2 = 1. To do this, you use the sum tool in python coupled with the expressions for and in. You also access the 5th element of a given permutation using [4] (the first element is indexed by 0, so the 5th is indexed by 4):

```
 72
```

You can again check this theoretically, there are three valid choices for the last digit of a given tuple to be odd: 1, 3 and 5\. For each of those, there are then four choices for the remaining digits:

```
 72
```

To compute the number of digits that are less than or equal to 23000 you compute a similar sum except you use the < = operator and also convert the tuple of digits to a number in base 10:

$$\begin{array}{l} \begin{array}{l} {(\pi_{1},\pi_{2},\pi_{3},\pi_{4},\pi_{5}) \rightarrow \pi_{1}10^{4} + \pi_{2}10^{3} + \pi_{3}10^{2} + \pi_{4}10 + \pi_{5}} \end{array} \end{array}$$

Thus you are going to compute the following sum:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{\pi \in \Pi\text{~if~}\pi_{1}10^{4} + \pi_{2}10^{3} + \pi_{3}10^{2} + \pi_{4}10 + \pi_{5} \leq 23000}1} \end{array} \end{array}$$

```
 30
```

You can again confirm this theoretically, for a given tuple to be less than 23000 that is only possible if the first digit is 1 or 2:

*   If it is 1, then any of the other 4! permutations of the other digits is valid;

*   If it is 2, then the second digit must be 1 and any of the other 3! permutations of the other digits is valid.

```
 30
```

## 6.2 How to

### 6.2.1 Create a tuple

To create a tuple which is an ordered collection of objects that cannot be changed, use the () brackets.

For example:

```
 ('Bread', 'Biscuits', 'Coffee')
```

### 6.2.2 How to access particular elements in a tuple

If you need to you can access elements of a collection using [] brackets. The first element has index 0:

For example:

```
 'Biscuits'
```

### 6.2.3 Create boolean variables

A boolean variable has one of two values: True or False.

To create a boolean variable here are some of the things you can use:

*   Equality: value == other_value

*   Inequality value != other_value

*   Strictly less than value < other_value

*   Less than or equal value < = other_value

*   Inclusion value in iterable

This a subset of the operators available. For example:

```
 False
```

```
 True
```

```
 True
```

```
 False
```

```
 True
```

```
 False
```

It is also possible to combine booleans to create new booleans:

*   And: first_boolean and second_boolean

*   Or: first_boolean or second_boolean

*   No: not boolean

```
 True
```

```
 False
```

```
 True
```

```
 False
```

```
 False
```

```
 True
```

### 6.2.4 Create an iterable with a given number of items

The range tool gives a given number of integers.

For example:

```
 (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
```

range(N) gives the integers from 0 until *N* − 1 (inclusive).

It is also possible to pass two values as inputs so that you have a different lower bound:

```
 (4, 5, 6, 7, 8, 9)
```

It is also possible to pass a third value as a step size:

```
 (4, 7)
```

### 6.2.5 Create permutations of a given set of elements

The python itertools library has a permutations tool that will generate all permutations of a given set.

```
 (('Bread', 'Biscuits', 'Coffee'),
 ('Bread', 'Coffee', 'Biscuits'),
 ('Biscuits', 'Bread', 'Coffee'),
 ('Biscuits', 'Coffee', 'Bread'),
 ('Coffee', 'Bread', 'Biscuits'),
 ('Coffee', 'Biscuits', 'Bread'))
```

It is possible to limit the size to only be permutations of size r:

```
 (('Bread', 'Biscuits'),
 ('Bread', 'Coffee'),
 ('Biscuits', 'Bread'),
 ('Biscuits', 'Coffee'),
 ('Coffee', 'Bread'),
 ('Coffee', 'Biscuits'))
```

### 6.2.6 Create combinations of a given set of elements

The python itertools library has a combinations tool that will generate all combinations of size r of a given set:

For example:

```
 (('Bread', 'Biscuits'), ('Bread', 'Coffee'), ('Biscuits', 'Coffee'))
```

A combination does not care about order so by default the combinations generated are sorted.

### 6.2.7 Summing items in an iterable

You can compute the sum of items in an iterable using the sum tool:

```
 6
```

You can also directly use the sum without specifically creating the iterable. This corresponds to the following mathematical notation:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{s \in S}f(s)} \end{array} \end{array}$$

and is done using the following:

Here is an example of calculating the following sum:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{n = 0}^{10}n^{2}} \end{array} \end{array}$$

```
 385
```

You can compute conditional sums by only summing over elements that meet a given condition using the following:

Here is an example of calculating the following sum:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{\substack{n = 0 \\ \text{~if~}n\text{~odd}}}^{10}n^{2}} \end{array} \end{array}$$

```
 165
```

### 6.2.8 Directly compute *n*!

The math library has a factorial tool.

```
 120
```

### 6.2.9 Directly compute $\left( \frac{n}{i} \right)$

The scipy.special library has a comb tool.

For example:

```
 3.0
```

### 6.2.10 Directly compute ^(*n*)*P*[*i*]

The scipy.special library has a perm tool.

For example:

```
 6.0
```

## 6.3 Exercises

1.  Obtain the following tuples using the range command:

    1.  (0, 1, 2, 3, 4, 5)

    2.  (2, 3, 4, 5)

    3.  (2, 4, 6, 8)

    4.  −1, 2, 5, 8

2.  By **both** generating and directly computing obtain the **number of** the following:

    1.  All permutations of (0, 1, 2, 3, 4, 5).

    2.  All permutations of (*A*, *B*, *C*).

    3.  Permutations of size 3 of (0, 1, 2, 3, 4, 5).

    4.  Permutations of size 2 of (0, 1, 2, 3, 4, 5, 6).

    5.  Combinations of size 3 of (0, 1, 2, 3, 4, 5).

    6.  Combinations of size 2 of (0, 1, 2, 3, 4, 5).

    7.  Combinations of size 5 of (0, 1, 2, 3, 4, 5).

3.  A class consists of 3 students from Ashville and 4 from Bewton. A committee of 5 students is chosen at random from the class.

    1.  Find the number of committees that include 2 students from Ashville and 3 from Bewton are chosen.

    2.  In fact, 2 students from Ashville and 3 from Bewton are chosen. In order to watch a video, all 5 committee members sit in a row. In how many different orders can they sit if no 2 students from Bewton sit next to each other.

4.  Three letters are selected at random from the 8 letters of the word COMPUTER, without regard to order.

    1.  Find the number of possible selections of 3 letters.

    2.  Find the number of selections of 3 letters with the letter P.

    3.  Find the number of selections of 3 letters where the 3 letters form the word TOP.

## 6.4 Further information

### 6.4.1 Are there other ways to access elements in tuples?

You have seen in this chapter how to access a single element in a tuple. There are various ways of indexing tuples:

1.  Indexing (seen in [Section 6.2.2](#chapter6.xhtml_sec6_2_2)).

2.  Negative indexing (see [Section 12.2.13](#chapter12.xhtml_sec12_2_13))

3.  Slicing (see [Section 12.2.14](#chapter12.xhtml_sec12_2_14))

### 6.4.2 Why do range, itertools.permutations, and itertools.combinations not directly give the elements?

When you run either of the three range, itertools.permutations or itertools.combinations tools, this is an example of creating a **generator**. This allows the creation of the instructions to build something without building it.

In practice this means that you can create large sets without needing to generate them until required.

### 6.4.3 How does the summation notation ∑ correspond to the code?

The sum command corresponds to the mathematical ∑ notation. Here are a few examples showing the sum command, the ∑ notation but also the prose describing:

*   **The sum of the square of the integers from 1 to 100 (inclusive)**:

    $$\begin{array}{l} {\sum\limits_{i = 1}^{100}i^{2}} \end{array}$$

    Given by:

    ```
     338350
    ```

*   **The sum of the square of the integers from 1 to 100 (inclusive) if they are prime**:

    $$\begin{array}{l} {\sum\limits_{\substack{i = 1 \\ \text{if~}i\text{~is prime}}}^{100}i^{2}} \end{array}$$

    Given by:

    ```
     65796
    ```

*   **The sum of the square of the elements in the collection *S* if they are prime**:

    $$\begin{array}{l} {\sum\limits_{\substack{i \in S \\ \text{if~}i\text{~is prime}}}i^{2}} \end{array}$$

    Given by:

    ```
     42
    ```

# Chapter 7Probability

DOI: [10.1201/9781003451860-7](https://doi.org/10.1201/9781003451860-7)

Probability is the study of random events. Computers are particularly helpful here as they can be used to carry out a number of experiments to confirm and/or explore theoretic results.

In practice studying probability will often involve measuring:

*   expected chances of an event occurring and

*   the conditional chances of an event occurring given another event occurring.

Here you will see how to instruct a computer to sample such events.

## 7.1 Tutorial

You will solve the following problem using a computer to estimate the expected probabilities:

An experiment consists of selecting a token from a bag and spinning a coin. The bag contains 5 red tokens and 7 blue tokens. A token is selected at random from the bag, its colour is noted and then the token is returned to the bag.

When a red token is selected, a biased coin with probability $\frac{2}{3}$ of landing heads is spun.

When a blue token is selected a fair coin is spun.

1.  What is the probability of picking a red token?

2.  What is the probability of obtaining Heads?

3.  If a heads is obtained, what is the probability of having selected a red token.

You will use the random library from the Python standard library to do this. First start off by building a Python **tuple** to represent the bag with the tokens. Assign this to a variable bag:

```
 ('Red',
 'Red',
 'Red',
 'Red',
 'Red',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue')
```

Instead of writing every copy of colour you can create a Python **list** which allows you to carry out some basic algebra on the items:

*   Create a list with 5 “Red”s.

*   Create a list with 7 “Blue”s.

*   Combine both lists:

```
 ['Red',
 'Red',
 'Red',
 'Red',
 'Red',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue',
 'Blue']
```

Now to sample from that use the random library which has a choice command:

```
 'Blue'
```

If you run this many times, you will not always get the same outcome:

The bag variable is unchanged:

In order to answer the first question (what is the probability of picking a red token) repeat this many times: Do this by defining a Python function (which is akin to a mathematical function) that makes repeating code possible:

You can then call this function, passing bag to it as the container from which to pick:

```
 'Blue'
```

```
 'Red'
```

In order to measure the probability of picking a red token repeat this not once or twice but tens of thousands of times. You will do this using something called a “list comprehension” which is akin to the mathematical notation commonly used to create sets:

$$\begin{array}{l} \begin{array}{l} {S_{1} = \{ f(x)\text{~for~}x\text{~in~}S_{2}\}} \end{array} \end{array}$$

You can confirm that you have the correct number of samples:

```
 10000
```

Using this you can now use == (double =) to check how many of those samples are Red:

```
 0.4071
```

You have sampled a probability of around. 41\. The theoretic value is $\frac{5}{5 + 7}$:

```
 0.4166666666666667
```

To answer the second question (What is the probability of obtaining Heads?). You need to make use of another Python tool: an if statement. This will let you write a function that does precisely what is described in the problem:

*   Choose a token;

*   Set the probability of flipping a given coin; and

*   Select that coin.

Using this you can sample according to the problem description:

```
 ('Red', 'Heads')
```

```
 ('Red', 'Tails')
```

You can now find out the probability of selecting heads by carrying out a large number of repetitions and checking which ones have a coin that is heads:

```
 0.576
```

You can compute this theoretically as well, the expected probability is:

$$\begin{array}{l} \begin{array}{l} \frac{41}{72} \end{array} \end{array}$$

```
 0.5694444444444444
```

You can also use the samples to calculate the conditional probability that a token was read if the coin is heads. This is done again using the list comprehension notation but including an if statement which emulates the mathematical notation:

$$\begin{array}{l} \begin{array}{l} {S_{3} = \{ x \in S_{1}|{\text{~if some property of~}x\text{~holds}}\}} \end{array} \end{array}$$

```
 0.49236111111111114
```

This is given theoretically by:

$$\begin{array}{l} \begin{array}{l} {P(\text{Red}|\text{Heads}) = \frac{P(\text{Heads}|\text{Red})P(\text{Red})}{P(\text{Heads})}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} \frac{20}{41} \end{array} \end{array}$$

```
 0.4878048780487805
```

## 7.2 How to

### 7.2.1 Create a list

To create a list which is an ordered collection of objects that **can** be changed use the [] brackets.

For example:

```
 ['Bread', 'Biscuits', 'Coffee']
```

You can insert an element to the end of a list by appending to it:

```
 ['Bread', 'Biscuits', 'Coffee', 'Tea']
```

You can also combine lists together:

As for tuples you can also access elements using their indices:

### 7.2.2 Define a function

Define a function using the def keyword (short for define):

For example, define *f* : ℝ → ℝ given by *f*(*x*) = *x*³ using the following:

It is important to include the docstring as this allows us to make sure our code is clear. You can access that docstring using help:

```
 Help on function x_cubed in module __main__:
x_cubed(x)
    A function to return x ˆ 3
```

### 7.2.3 Call a function

Once a function is defined call it using the ():

For example:

```
 8
```

```
 125
```

$$\begin{array}{l} \begin{array}{l} x^{3} \end{array} \end{array}$$

### 7.2.4 Run code based on a condition

To run code depending on whether or not a particular condition is met use an if statement.

```
 if condition:
    INDENTED BLOCK OF CODE TO RUN IF CONDITION IS TRUE
else:
    OTHER INDENTED BLOCK OF CODE TO RUN IF CONDITION IS NOT TRUE
```

These if statements are most useful when combined with functions. For example, you can define the following function:

$$\begin{array}{l} \begin{array}{l} {f(x) = \left\{ \begin{matrix} x^{3} & {\text{~if~}x < 0} \\ x^{2} & \text{~otherwise} \end{matrix} \right.} \end{array} \end{array}$$

```
 0
```

```
 -1
```

```
 9
```

Here is another example of a function that returns the price of a given item, if the item is not specific in the function then the price is 0:

```
 3.5
```

```
 3
```

```
 0
```

### 7.2.5 Create a list using a list comprehension

You can create a new list from an old list using a **list comprehension**.

This corresponds to building a set from another set in the usual mathematical notation:

$$\begin{array}{l} \begin{array}{l} {S_{2} = \{ f(x)\text{~for x in~}S_{1}\}} \end{array} \end{array}$$

If *f*(*x*) = *x* − 5 and *S*[1] = {2, 5, 10}, then you would have:

$$\begin{array}{l} \begin{array}{l} {S_{2} = \{ - 3,0,5\}} \end{array} \end{array}$$

In Python this is done as follows:

```
 [-3, 0, 5]
```

You can combine this with functions to write succinct efficient code.

For example, you can compute the price of a basket of goods using the following:

```
 [0.5, 0.5, 3.5, 2]
```

### 7.2.6 Summing items in a list

You can compute the sum of items in a list using the sum tool:

```
 6
```

You can also directly use sum without specifically creating the list. This corresponds to the following mathematical notation:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{s \in S}f(s)} \end{array} \end{array}$$

and is done using the following:

This gives the same result as:

but it is more efficient. Here is an example of getting the total price of a basket of goods:

```
 6.5
```

### 7.2.7 Sample from an iterable

To randomly sample from any collection of items use the random library and the choice tool.

```
 'Toothpaste'
```

### 7.2.8 Sample a random number

To sample a random number between 0 and 1 use the random library and the random tool.

For example:

```
 0.7558634290782174
```

### 7.2.9 Reproduce random events

The random numbers processes generated by the Python random module are what are called pseudo random which means that it is possible to get a computer to reproduce them by **seeding** the random process.

```
 0.8444218515250481
```

```
 0.7579544029403025
```

```
 0.8444218515250481
```

## 7.3 Exercises

1.  For each of the following, write a function, and repeatedly use it to simulate the probability of an event occurring with the following chances:

    1.  $\frac{2}{7}$

    2.  $\frac{1}{10}$

    3.  $\frac{1}{100}$

    4.  1

2.  Write a function, and repeatedly use it to simulate the probability of selecting a red token from each of the following configurations:

    1.  A bag with 4 red tokens and 4 green tokens.

    2.  A bag with 4 red tokens, 4 green tokens and 10 yellow tokens.

    3.  A bag with 0 red tokens, 4 green tokens and 10 yellow tokens.

3.  An experiment consists of selecting a token from a bag and spinning a coin. The bag contains 3 red tokens and 4 blue tokens. A token is selected at random from the bag, its colour is noted and then the token is returned to the bag.

    When a red token is selected, a biased coin with probability $\frac{4}{5}$ of landing heads is spun.

    When a blue token is selected, a biased coin with probability $\frac{2}{5}$ of landing heads is spun.

    1.  Approximate the probability of picking a red token?

    2.  Approximate the probability of obtaining Heads?

    3.  If a heads is obtained, approximate the probability of having selected a red token.

4.  On a randomly chose day, the probability of an individual travelling to school by car, bicycle or on foot is 1/2, 1/6 and 1/3, respectively. The probability of being late when using these methods of travel is 1/5, 2/5 and 1/10, respectively.

    1.  Approximate the probability that an individual travels by foot and is late.

    2.  Approximate the probability that an individual is not late.

    3.  Given that an individual is late, approximate the probability that they did not travel on foot.

## 7.4 Further information

### 7.4.1 What is the difference between a Python list and a Python tuple?

Two of the most used Python iterables are lists and tuples. In practice they have a number of similarities, they are both ordered collections of objects that can be used in list comprehensions as well as in other ways.

*   Tuples are **immutable**

*   Lists are **mutable**

This means that once created tuples cannot be changed and lists can.

As a general rule of thumb: if you do not need to modify your iterable then use a tuple as they are more computationally efficient.

### 7.4.2 Why does the sum of booleans count the Trues?

In the tutorial and elsewhere you created a list of booleans and then took the sum. Here are some of the steps:

```
 [True, True, False]
```

When you take the sum of that list you get a numeric value:

```
 2
```

This has in fact counted the True values as 1 and the False values as 0.

```
 1
```

```
 0
```

### 7.4.3 What is the difference between print and return?

In functions you use the return statement. This does two things:

1.  Assigns a value to the function run;

2.  Ends the function.

The print statement **only** displays the output.

As an example create the following set:

$$\begin{array}{l} \begin{array}{l} {S = \{ f(x)\text{~for~}x \in \{ 0,\pi/4,\pi/2,3\pi/4\}\}} \end{array} \end{array}$$

where *f*(*x*) = cos²(*x*).

The correct way to do this is:

```
 [1, 1/2, 0, 1/2]
```

If you replaced the return statement in the function definition with a print you obtain:

```
 1
1/2
0
1/2
```

The function has been run and it displays the output.

**However**, if you look at what S is, you see that the function has not returned anything:

```
 [None, None, None, None]
```

### 7.4.4 How does Python sample randomness?

When using the Python random module, you are in fact generating a pseudo random process. True randomness is actually not common.

Pseudo randomness is an important area of mathematics as strong algorithms that create unpredictable sequences of numbers are vital to cryptographic security.

The specific algorithm used in Python for randomness is called the Mersenne twister algorithm and is state of the art.

### 7.4.5 What is the difference between a docstring and a comment

In Python it is possible to write statements that are ignored using the # symbol. This creates something called a “comment”. For example:

A docstring however is something that is “attached” to a function and can be accessed by Python. If you rewrite the function to sample the experiment of the tutorial without a docstring but using comments you will have:

Now if you try to access the help for the function you will not get it:

```
 Help on function sample_experiment in module __main__:
sample_experiment(bag)
```

Furthermore, if you look at the code with comments you will see that because of the choice of variable names the comments are in fact redundant.

In software engineering it is generally accepted that comments indicate that your code is not clear and so it is preferable to write clear documentation explaining why something is done through docstrings.

# Chapter 8Sequences

DOI: [10.1201/9781003451860-8](https://doi.org/10.1201/9781003451860-8)

The formal definition of sequences is a collection of ordered objects with potential repetitions. The study of these sequences leads to many interesting results. Here you will concentrate on using recursive definitions to generate the values in a sequence.

## 8.1 Tutorial

You will solve the following problem using a computer a programming technique called **recursion**.

A sequence *a*[1], *a*[2], *a*[3], … is defined by:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = k,} \\ {a_{n + 1} = 2a_{n}7,n \geq 1,} \end{array} \right. \end{array} \end{array}$$

where *k* is a constant.

1.  Write down an expression for *a*[2] in terms of *k*.

2.  Show that *a*[3] = 4*k* − 21

3.  Given that $\sum\limits_{r = 1}^{4}a_{r} = 43$ find the value of *k*.

You will use Python to define a function that reproduces the mathematical definition of *a[k]*:

You can use this to compute *a*[3] for *k* = 4:

```
 -5
```

You can use this to compute *a*[5] for *k* = 1:

```
 -89
```

Finally it is also possible to pass a symbolic value to k_value. This allows you to answer the first question:

$$\begin{array}{l} \begin{array}{l} {2k - 7} \end{array} \end{array}$$

Likewise for *a*[3]:

$$\begin{array}{l} \begin{array}{l} {4k - 21} \end{array} \end{array}$$

For the last question start by computing the sum:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{r = 1}^{4}a_{r}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {15k - 77} \end{array} \end{array}$$

This allows you to create the given equation and solve it:

$$\begin{array}{l} \begin{array}{l} \left\{ 8 \right\} \end{array} \end{array}$$

## 8.2 How to

### 8.2.1 Define a function using recursion

It is possible to define a recursive expression using a recursive function in Python. This requires two things:

*   A recursive rule: something that relates the current term to another one;

*   A base case: a particular term that does not need the recursive rule to be calculated.

Consider the following mathematical expression:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = 1,} \\ {a_{n} = 2a_{n - 1},n > 1,} \end{array} \right. \end{array} \end{array}$$

*   The recursive rule is: *a*[*n*] = 2*a*[*n* − 1];

*   The base case is: *a*[1] = 1.

In Python this can be written as:

Here you can get the first seven terms:

```
 [1, 2, 4, 8, 16, 32, 64]
```

## 8.3 Exercises

1.  Using recursion, obtain the first ten terms of the following sequences:

    1.  $\left\{ \begin{array}{l} {a_{1} = 1,} \\ {a_{n} = 3a_{n - 1},n > 1} \end{array} \right.$

    2.  $\left\{ \begin{array}{l} {b_{1} = 3,} \\ {b_{n} = 6b_{n - 1},n > 1} \end{array} \right.$

    3.  $\left\{ \begin{array}{l} {c_{1} = 3,} \\ {c_{n} = 6c_{n - 1} + 3,n > 1} \end{array} \right.$

    4.  $\left\{ \begin{array}{l} {d_{0} = 3,} \\ {d_{n} = \sqrt{d_{n - 1}} + 3,n > 0} \end{array} \right.$

2.  Using recursion, obtain the first five terms of the sequence:

    $$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{0} = 0,} \\ {a_{1} = 1,} \\ {a_{n} = a_{n - 1} + a_{n - 2},n \geq 2} \end{array} \right. \end{array} \end{array}$$

3.  A 40-year building programme for new houses began in Oldtown in the year 1951 (Year 1) and finished in 1990 (Year 40).

    The number of houses built each year form an arithmetic sequence with first term *a* and common difference *d*.

    Given that 2400 new houses were built in 1960 and 600 new houses were built in 1990, find:

    1.  The value of *d*.

    2.  The value of *a*.

    3.  The total number of houses built in Oldtown over 40 years.

4.  A sequence is given by:

    $$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {x_{1} = 1} \\ {x_{n + 1} = x_{n}(p + x_{n}),n > 1} \end{array} \right. \end{array} \end{array}$$

    for *p* ≠ 0.

    1.  Find *x*[2] in terms of *p*.

    2.  Show that *x*[3] = 1 + 3*p* + 2*p*².

    3.  Given that *x*[3] = 1, find the value of *p*

## 8.4 Further information

### 8.4.1 What are the differences between recursion and iteration?

When giving instructions to a computer it is possible to use recursion to directly implement a common mathematical definition. For example consider the following sequence:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = 1} \\ {a_{n + 1} = 3a_{n},n > 1} \end{array} \right. \end{array} \end{array}$$

You can define this in Python as follows:

The first six terms:

```
 [1, 3, 9, 27, 81, 243]
```

In this case this corresponds to powers of 3, and indeed you can prove that: *a*[*n*] = 3^(*n* − 1). The proof is not given here but one approach to doing it would be to use induction which is closely related to recursive functions.

You can write a different python function that uses this formula. This is called **iteration**:

```
 [1, 3, 9, 27, 81, 243]
```

You can in fact use a Jupyter command to time the run time of a command. It is clear that recursion is slower.

```
 19.2 μs ± 246 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)
```

```
 5.63 s ± 44.7 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)
```

In practice:

*   Using recursion is powerful as it can be used to directly implement recursive definitions.

*   Using iteration is more computationally efficient but it is not always straightforward to obtain an iterative formula.

### 8.4.2 What is caching?

One of the reasons that recursion is computationally inefficient is that it always has to recalculate previously calculated values.

For example:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{1} = 1} \\ {a_{n + 1} = 3a_{n},n > 1} \end{array} \right. \end{array} \end{array}$$

One way to address this is by using caching, where a function stores the result of a computation so that if it is called again with the same input, it can quickly retrieve the stored value instead of recalculating it. Python has a caching tool available in the functools library:

Timing both these approaches confirms a substantial increase in time for the cached version.

```
 20.5 s ± 381 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)
```

```
 934 ns ± 38.1 ns per loop (mean ± std. dev. of 7 runs, 1,000,000 loops each)
```

# Chapter 9Statistics

DOI: [10.1201/9781003451860-9](https://doi.org/10.1201/9781003451860-9)

Statistics is described as:

> “Statistics is the discipline that concerns the collection, organization, analysis, interpretation, and presentation of data.”

In practice this often means doing some form of analysis of data. This includes processes like taking a mean of a collection of numerical values and checking if particular relationship exists within the data.

## 9.1 Tutorial

You will solve the following problem using a computer to do some of the more tedious calculations.

Anna is investigating the relationship between exercise and resting heart rate. She takes a random sample of 19 people in her year group and records for each person

*   their resting heart rate, *h* beats per minute.

*   the number of minutes, *m*, spent exercising each week.

[Table 9.1](#chapter9.xhtml_tbl9_1) shows the data.

[Table 9.1](#chapter9.xhtml_b9tbl9_1) Data Showing Collected Samples of Heart Rate (*h*) and Weekly Minutes of Exercise (*m*)

| *h* | *m* |
| --- | --- |
| 76.0 | 5 |
| 72.0 | 5 |
| 71.0 | 21 |
| 74.0 | 30 |
| 71.0 | 42 |
| 69.0 | 20 |
| 68.0 | 20 |
| 68.0 | 35 |
| 66 | 80.0 |
| 64 | 120.0 |
| 65 | 140.0 |
| 63 | 180.0 |
| 63 | 205.0 |
| 62 | 225.0 |
| 65 | 237.0 |
| 63 | 280.0 |
| 65 | 300.0 |
| 64 | 356.0 |
| 64 | 360.0 |

You can see a scatter plot in [Figure 9.1](#chapter9.xhtml_fig9_1).

1.  For all collected values of *h* and *m* obtain:

    *   The mean

    *   The median

    *   The quartiles

    *   The standard deviation

    *   The variation

    *   The maximum

    *   The minimum

2.  Obtain the Pearson Coefficient of correlation for the variables *h* and *m*.

3.  Obtain the line of best fit for variables *x* and *y* as defined by:

    $$\begin{array}{l} \begin{array}{l} {x = \ln(m)\qquad y = \ln(h)} \end{array} \end{array}$$

4.  Using the above obtain a relationship between *m* and *h* of the form:

    $$\begin{array}{l} \begin{array}{l} {h = cm^{k}} \end{array} \end{array}$$

![This shows a scatter plot of points of heart rate against exercises minutes.](images/fig9_1.jpg)

[Figure 9.1](#chapter9.xhtml_b9fig9_1) A scatter plot of the data collected by Anna.

Start by inputting all the data:

The main tool you are going to use for this problem is statistics.

To calculate the mean:

```
 67.0
```

```
 140.05263157894737
```

To calculate the median:

```
 65.0
```

```
 120
```

To calculate the quartiles, use statistics.quantiles and specify that you want to separate the data into *n* = 4 quarters.

```
 [64.0, 65.0, 71.0]
```

```
 [21.0, 120.0, 237.0]
```

Note that this calculation confirms the median which corresponds to the 50% quartile. To calculate the sample standard deviation:

```
 4.123105625617661
```

```
 124.46662813970593
```

To calculate the sample variance:

```
 17.0
```

```
 15491.941520467837
```

To compute the maximum:

```
 76.0
```

```
 360
```

To compute the minimum:

```
 62.0
```

```
 5
```

To compute the Pearson Coefficient of correlation use statistics.correlation:

```
 -0.7686142969026402
```

This negative value indicates a negative correlation between *h* and *m*, indicating that the more you exercise the lower your heart rate is likely to be. To calculate the line of best fit for the transformed variables you need to first create them. You will do this using a list comprehension. As you are doing everything numerically, you will use math.log which by default computes the natural logarithm.

Now to compute the line of best fit use statistics.linear_regression:

The slope is:

```
 -0.03854770754231997
```

The intercept is:

```
 4.368415819445762
```

Recall the transformation of the variables:

$$\begin{array}{l} \begin{array}{l} {x = \ln(m)\qquad y = \ln(h)} \end{array} \end{array}$$

You now have the relationship:

$$\begin{array}{l} \begin{array}{l} {y = ax + b} \end{array} \end{array}$$

Where *a* corresponds to the slope and *b* corresponds to the intercept.

The question asks for a relationship between *m* and *h* of the form:

$$\begin{array}{l} \begin{array}{l} {h = cm^{k}} \end{array} \end{array}$$

You can use sympy to manipulate the expressions:

A general expression for *x* and *y* can be expressed in terms of *m* and *h*:

$$\begin{array}{l} \begin{array}{l} {\log(h) = a\log(m) + b} \end{array} \end{array}$$

Taking the exponential of both sides gives the required relationship:

$$\begin{array}{l} \begin{array}{l} h \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {e^{b}e^{a\log{(m)}}} \end{array} \end{array}$$

Which can be rewritten as:

$$\begin{array}{l} \begin{array}{l} {e^{b}m^{a}} \end{array} \end{array}$$

Substituting the values for the slope and intercept into these expressions gives the required relationship:

$$\begin{array}{l} \begin{array}{l} \frac{78.9185114479915}{m^{0.03854770754232}} \end{array} \end{array}$$

[Figure 9.2](#chapter9.xhtml_fig9_2) is a plot that shows this relationship.

![This shows a scatter plot of points of heart rate against exercises minutes with a fitted curve that decreases as exercise minutes increases.](images/fig9_2.jpg)

[Figure 9.2](#chapter9.xhtml_b9fig9_2) A scatter plot of the data collected by Anne with the fitted relationship.

## 9.2 How to

### 9.2.1 Calculate measures of spread and tendency

#### 9.2.1.1 Calculate a mean

You can calculate the mean of a set of data using statistics.mean which takes an iterable.

For example, to calculate the mean of (1, 5, 10, 12, 13, 20):

```
 10.166666666666666
```

#### 9.2.1.2 Calculate a median

You can calculate the median of a set of data using statistics.median which takes an iterable.

For example, to calculate the median of (1, 5, 10, 12, 13, 20):

```
 11.0
```

#### 9.2.1.3 Calculate the population standard deviation

You can calculate the population standard deviation of a set of data using statistics.pstdev which takes an iterable.

For example, to calculate the population standard deviation of (1, 5, 10, 12, 13, 20):

```
 6.039223643997813
```

#### 9.2.1.4 Calculate the sample standard deviation

You can calculate the sample standard deviation of a set of data using statistics.stdev which takes an iterable.

For example, to calculate the sample standard deviation of (1, 5, 10, 12, 13, 20):

```
 6.6156380392723015
```

#### 9.2.1.5 Calculate the population variance

You can calculate the population variance of a set of data using statistics.pvariance which takes an iterable.

For example, to calculate the population variance of (1, 5, 10, 12, 13, 20):

```
 36.47222222222222
```

#### 9.2.1.6 Calculate the sample variance

You can calculate the sample variance of a set of data using statistics.variance which takes an iterable.

For example, to calculate the sample variance of (1, 5, 10, 12, 13, 20):

```
 43.766666666666666
```

#### 9.2.1.7 Calculate the maximum

You can calculate the maximum of a set of data using max which takes an iterable:

For example, to calculate the maximum of (1, 5, 10, 12, 13, 20):

```
 20
```

#### 9.2.1.8 Calculate the minimum

You can calculate the minimum of a set of data use min which takes an iterable:

For example, to calculate the minimum of (1, 5, 10, 12, 13, 20):

```
 1
```

#### 9.2.1.9 Calculate quantiles

To calculate cut points dividing data into *n* intervals of equal probability you can use statistics.quantiles which takes an iterable and a number of intervals.

For example, to calculate the cut points that divide (1, 5, 10, 12, 13, 20) into four intervals of equal probability (in this case the quantiles are called quartiles):

```
 [4.0, 11.0, 14.75]
```

### 9.2.2 Calculate the sample covariance

To calculate the sample covariance of two data sets you can use statistics.covariance which takes two iterables.

For example, to calculate the sample covariance of *x* = (1, 5, 10, 12, 13, 20) and *y* = (3, −3, 6, −2, 1, 2):

```
 1.1666666666666674
```

### 9.2.3 Calculate the Pearson correlation coefficient

To calculate the correlation coefficient of two data sets you can use statistics.correlation which takes two iterables.

For example, to calculate the correlation coefficient of *x* = (1, 5, 10, 12, 13, 20) and *y* = (3, −3, 6, −2, 1, 2):

```
 0.05325222181462787
```

### 9.2.4 Fit a line of best fit

To carry out linear regression to fit a line of best fit between two data sets you can use statistics.linear_regression which takes two iterables and returns a tuple with the slope and the intercept of the line.

For example, to calculate the correlation coefficient of *x* = (1, 5, 10, 12, 13, 20) and *y* = (−3, −14, −31, −6, −40, −70):

```
 LinearRegression(slope=-3.2338156892612333, intercept=5.543792840822537)
```

![This shows a curve fitted to a set of points.](images/fig9_3.jpg)

Figure 9.3 A line of best fit.

### 9.2.5 Create an instance of the normal distribution

A normal distribution with mean *μ* and standard deviation *σ* can be created using statistics.NormalDist:

For example, to create the normal distribution with *μ* = 3 and *σ* = .5:

```
 NormalDist(mu=3.0, sigma=0.5)
```

### 9.2.6 Use the cumulative distribution function of a normal distribution

For an instance of a normal distribution with mean *μ* and *σ*, the cumulative distribution function which gives *F*(*x*) = *P*(*X* < *x*) (the probability that the normally distributed random variable is less than *X*) can be accessed using statistics.NormaDist.cdf.

For example, to find the probability that *X* < 2 for a normally distributed random variable with *μ* = 3 and *σ* = .5:

```
 0.02275013194817921
```

### 9.2.7 Use the inverse cumulative distribution function of a normal distribution

For an instance of a normal distribution with mean *μ* and *σ*, the inverse cumulative distribution function which for a given *p* gives *x* such that *p* = *P*(*X* < *x*) can be accessed using statistics.NormaDist.inv_cdf.

For example, to find the value of *X* for which a normally distributed random variable with *μ* = 3 and *σ* = .5 will be less than with probability. 7.

```
 3.2622002563540202
```

## 9.3 Exercises

1.  For each of the following sets of data:

    1.  Data set 1:

    2.  Data set 2:

    3.  Data set 3:

    4.  Data set 4:

        Calculate:

        *   The mean,

        *   The median,

        *   The max,

        *   The min,

        *   The population standard deviation,

        *   The sample standard deviation,

        *   The population variance,

        *   The sample variance,

        *   The quartiles (the set of *n* = 4 quantiles), and

        *   The deciles (the set of *n* = 10 quantiles).

2.  Calculate the sample covariance and the correlation coefficient for the following pairs of data sets from question 1:

    1.  data_set_1 and data_set_4

    2.  data_set_3 and data_set_4

    3.  data_set_2 and data_set_3

    4.  data_set_1 and data_set_2

3.  For each of the data sets from question 1 obtain the covariance and correlation coefficient for the data set with itself.

4.  Obtain a for the pairs of data sets from question 2.

5.  Given a collection of 250 individuals whose height is normally distributed with mean 165 and standard deviation 5\. What is the expected number of individuals with height between 150 and 160?

6.  Consider a class test where the scores are normally distributed with mean 65 and standard deviation 5.

    1.  What is the probability of failing the class test (a score less than 40)?

    2.  What proportion of the class gets a first class mark (a score above 70)?

    3.  What is the mark that only 10% of the class would expect to get more than?

## 9.4 Further information

### 9.4.1 What is the difference between the sample and the population variance and standard deviation?

For a given set of *N* values *x*[1], *x*[2], …, *x*[*N*] with mean $\overline{x}$ the sample standard deviation is given by:

$$\begin{array}{l} \begin{array}{l} {\sigma = \sqrt{\frac{\sum\limits_{i = 1}^{N}{(x_{i} - \overline{x})^{2}}}{N - 1}}} \end{array} \end{array}$$

The sample variance is given by:

$$\begin{array}{l} \begin{array}{l} \sigma^{2} \end{array} \end{array}$$

The population standard deviation is given by:

$$\begin{array}{l} \begin{array}{l} {\sigma = \sqrt{\frac{\sum\limits_{i = 1}^{N}{(x_{i} - \overline{x})^{2}}}{N}}} \end{array} \end{array}$$

The population variance is given by:

$$\begin{array}{l} \begin{array}{l} \sigma^{2} \end{array} \end{array}$$

The population standard deviation and/or variance should be used when the data set in question is for the entire population.

The sample standard deviation and/or variance should be used when the data set in question is a sample of the entire population. The modification in the calculation is to counteract a potential bias.

### 9.4.2 How to plot a line of best fit?

The main library for plotting is called matplotlib. Below is some code to plot the data and regression line for two collections of data. [Figure 9.4](#chapter9.xhtml_fig9_4) gives the output.

![This shows a scatter plot and a fitted line.](images/fig9_4.jpg)

[Figure 9.4](#chapter9.xhtml_b9fig9_4) Example of plotting a fitted line.

### 9.4.3 What other statistics tools exist in Python?

The statsmodels library allows for a wider breadth of statistical analysis. The scikit-learn library is arguably one of the most popular python libraries. It is technically a library for machine learning and not statistics.

### 9.4.4 What is the difference between machine learning and statistics?

In a lot of cases the difference here is more question of vocabulary than actual tangible differences.

For example, the scikit-learn library has a tool for linear regression as does the statsmodels and the statistics library.

In practice statistics is often more descriptive, for example, using linear regression to understand the relationship between two variables. Whereas machine learning is more predictive, for example using liner regression to predict one variable value from another.

A lot of modern applied mathematics uses tools such as neural networks which are considered to be from the field of machine learning.

# Chapter 10Differential Equations

DOI: [10.1201/9781003451860-10](https://doi.org/10.1201/9781003451860-10)

A differential equation is an equation that relates one or more quantities and their derivatives. These can often be used to model real-world systems.

## 10.1 Tutorial

You will solve the following problem using a computer to do some of the more tedious calculations.

A container has volume *V* of liquid which is poured in at a rate proportional to *e*^(−*t*) (where *t* is some measurement of time). Initially the container is empty and after *t* = 3 time units the volume of liquid is 15.

1.  Show that $V(t) = \frac{- 15e^{3}}{1 - e^{3}}(1 - e^{- t})$.

2.  Obtain the limit $\lim\limits_{t \rightarrow \infty}V(t)$.

You first need to create the differential equation described in the question:

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dt}V(t) = ke^{- t}} \end{array} \end{array}$$

In order to solve the differential equation write:

$$\begin{array}{l} \begin{array}{l} {V(t) = C_{1} - ke^{- t}} \end{array} \end{array}$$

Note that the question gives an initial condition: “initially the container is empty” which corresponds to *V*(0) = 0. You can pass this to the call to solve the differential equation:

$$\begin{array}{l} \begin{array}{l} {V(t) = k - ke^{- t}} \end{array} \end{array}$$

You also know that *V*(3) = 15 which corresponds to the following equation:

$$\begin{array}{l} \begin{array}{l} {- \frac{k}{e^{3}} + k = 15} \end{array} \end{array}$$

You can solve this equation to find a value for *k*:

$$\begin{array}{l} \begin{array}{l} \left\{ - \frac{15e^{3}}{1 - e^{3}} \right\} \end{array} \end{array}$$

which is the required value.

You can use the complete expression for *V*(*t*) to take the limit:

$$\begin{array}{l} \begin{array}{l} {- \frac{15e^{3}}{1 - e^{3}}} \end{array} \end{array}$$

This is approximately:

```
 15.78593544736884
```

## 10.2 How to

### 10.2.1 Create a symbolic function

To create a symbolic function use sympy.Function.

For example:

```
 y
```

You can pass symbolic variables to this symbolic function:

$$\begin{array}{l} \begin{array}{l} {y(x)} \end{array} \end{array}$$

Now, you can create the derivative of a symbolic function:

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dx}y(x)} \end{array} \end{array}$$

### 10.2.2 Create a differential equation

To create a differential equation use sympy.Eq.

Where lhs and rhs are expressions in *y*, $\frac{dy}{dx}$ and *x*.

For example, to create the differential equation: $\frac{dy}{dx} = \cos(x)y$ write:

$$\begin{array}{l} \begin{array}{l} {\frac{d}{dx}y(x) = y(x)\cos(x)} \end{array} \end{array}$$

### 10.2.3 Obtain the general solution of a differential equation

To obtain the generation solution to a differential equation use: sympy.dsolve.

For example, to solve the differential equation: $\frac{dy}{dx} = \cos(x)y$ write:

$$\begin{array}{l} \begin{array}{l} {y(x) = C_{1}e^{\sin{(x)}}} \end{array} \end{array}$$

### 10.2.4 Obtain the particular solution of a differential equation

To obtain the particular solution to a differential equation use: sympy.dsolve and pass the initial conditions: ics.

For example, to solve the differential equation: $\frac{dy}{dx} = \cos(x)y$ with the condition *y*(5) = *π* write:

$$\begin{array}{l} \begin{array}{l} {y(x) = \pi e^{- \sin{(5)}}e^{\sin{(x)}}} \end{array} \end{array}$$

## 10.3 Exercises

1.  Create the following differential equations:

    1.  $\frac{dy}{dx} = \cos(x)$

    2.  $\frac{dy}{dx} = 1 - y$

    3.  $\frac{dy}{dx} = \frac{x\, - \, 50}{10}$

    4.  $\frac{dy}{dx} = y^{2}\ln(x)$

    5.  $\frac{dy}{dx} = (1 + y)^{2}$

2.  Obtain the general solution for the equations in question 1.

3.  Obtain the particular solution for the equations in question 1 with the following particular conditions:

    1.  *y*(0) = *π*

    2.  *y*(2) = 3

    3.  *y*(50) = 1

    4.  *y*(*e*) = 1

    5.  *y*(−1) = 3

4.  The rate of increase of a population (*p*) is equal to 1% of the size of the population.

    1.  Define the differential equation that models this situation.

    2.  Given that *p*(0) = 5000 find the population after 5 time units.

5.  The rate of change of the temperature of a hot drink is proportional to the difference between the temperature of the drink (*T*) and the room temperature (*T[R]*).

    1.  Define the differential equation that models this situation.

    2.  Solve the differentia equation.

    3.  Given that *T*(0) = 100 and the room temperature is $*T*[*R*] = 20 $ obtain the particular solution.

    4.  Use the particular solution to identify how on it will take for the drink to be ready for consumption (a temperature of 80) given that after 3 time units *T*(3) = 90.

## 10.4 Further information

### 10.4.1 How to solve a system of differential equations?

Given a system of differential equations like the following:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{matrix} {\frac{dx}{dt} =} & {x - y} \\ {\frac{dy}{dt} =} & {x + y} \\ {y(0) =} & 250 \\ {y(1) =} & 300 \end{matrix} \right. \end{array} \end{array}$$

You can solve it using sym.dsolve but instead of passing a single differential equation, pass an iterable of multiple equations:

$$\begin{array}{l} \begin{array}{l} {x(t) = - \frac{50\beta\left( 5e^{\sqrt{\alpha\beta}} - 6 \right)e^{\sqrt{\alpha\beta}}e^{- t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left( e^{2\sqrt{\alpha\beta}} - 1 \right)} + \frac{50\beta\left( 6e^{\sqrt{\alpha\beta}} - 5 \right)e^{t\sqrt{\alpha\beta}}}{\sqrt{\alpha\beta}\left( e^{2\sqrt{\alpha\beta}} - 1 \right)}} \end{array} \end{array}$$

$$\begin{array}{l} \begin{array}{l} {y(t) = \frac{50 \cdot \left( 5e^{\sqrt{\alpha\beta}} - 6 \right)e^{\sqrt{\alpha\beta}}e^{- t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1} + \frac{50 \cdot \left( 6e^{\sqrt{\alpha\beta}} - 5 \right)e^{t\sqrt{\alpha\beta}}}{e^{2\sqrt{\alpha\beta}} - 1}} \end{array} \end{array}$$

### 10.4.2 How to solve differential equations numerically?

Some differential equations do not have a closed form solution in terms of elementary functions. For example, the Airy or Stocks equation:

$$\begin{array}{l} \begin{array}{l} {\frac{d^{2}y}{dx^{2}} = xy} \end{array} \end{array}$$

Attempting to solve this with Sympy gives:

$$\begin{array}{l} \begin{array}{l} {y(x) = C_{1}Ai(x) + C_{2}Bi(x)} \end{array} \end{array}$$

which is a linear combination of *A[i]* and *B[i]* which are special functions called the Airy functions of the first and second kind.

Using scipy.integrate it is possible to solve this differential equation numerically.

First, define a new variable $u = \frac{dy}{dx}$ so that the second-order differential equation can be expressed as a system of single-order differential equations:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{matrix} {\frac{du}{dx} =} & {xy} \\ {\frac{dy}{dx} =} & u \end{matrix} \right. \end{array} \end{array}$$

Now define a python function that returns the right hand side of that system of equations:

You can pass this to scipy.integrate.odeint which is a tool that carries out numerical integration of differential equations. Note, that it is incapable of dealing with symbolic variables, thus an initial numeric value of (*u*, *y*) is required.

This returns an array of values of states corresponding to (*u*, *y*).

```
 array([[ 0.1       ,   -0.5       ],
       [ 0.09989617,   -0.49795991],
       [ 0.09958578,   -0.49592403],
       [ 0.09907053,   -0.49389658],
       ...
       [-0.09525243,   -0.46835567],
       [-0.10414704,   -0.47038996],
       [-0.11327831,   -0.47260818],
       [-0.12265169,   -0.47501521],
       [-0.13227299,   -0.47761605]])
```

[Figure 10.1](#chapter10.xhtml_fig10_1) shows a plot of the above with a comparison to the exact expected values (obtained using the of the first and second kind).

![A plot showing a good match between the numeric approximation and the closed form expression of the solutions to the Stokes differential equations](images/fig10_1.jpg)

[Figure 10.1](#chapter10.xhtml_b10fig10_1) Numerical and exact solution to the Stokes differential equation.

# III__________________Building Tools

# Chapter 11Variables, Conditionals and Loops

DOI: [10.1201/9781003451860-11](https://doi.org/10.1201/9781003451860-11)

In the previous chapters you have explored a number of tools that allow you to use mathematical knowledge more efficiently. In this part of the book you will start to gain the knowledge necessary to build such tools.

## 11.1 Tutorial

You will here use a computer to gain some evidence to help tackle the following problem.

Consider the following polynomial:

$$\begin{array}{l} \begin{array}{l} {p(n) = n^{2} + n + 41} \end{array} \end{array}$$

1.  Verify that *p*(*n*) is for *n* ∈ ℤ up until *n* = 20.

2.  What is the smallest value of *n* for which *p*(*n*) is no longer prime?

You will start by defining a function for *p*(*n*):

You will use sympy to check if a number is prime.

```
 True
```

```
 False
```

Now to answer the first question you will use a list comprehension to create a list of boolean variables that confirm if *p*(*n*) is prime.

```
 [True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True,
 True]
```

You can use the all tool to check if all the boolean values are true:

```
 True
```

In that case you can essentially repeat the previous exercise using:

```
 True
```

The main difference between the two approaches is that you can include multiple lines of indented code to be repeated for every value of n in range(21).

To answer the second question you will repeat the code until the value of *p*(*n*) is no longer prime.

```
 40
```

Indeed for *n* = 40 you have:

```
 1681
```

and

```
 False
```

sympy can also factor the number:

```
 {41: 2}
```

Indeed:

```
 1681
```

## 11.2 How to

### 11.2.1 Define an integer variable

To define an integer variable use the = operator which is the assignment operator. Create the name of the variable, then the assignment operator followed by the integer value.

For example:

```
 2020
```

### 11.2.2 Define a float variable

To define a float variable use the = operator which is the assignment operator. Create the name of the variable, then the assignment operator followed by the real value.

For example:

```
 2.54
```

### 11.2.3 Define a string variable

To define a string variable use the = operator which is the assignment operator. Create the name of the variable, then the assignment operator followed by the string which is a combination of characters between quotation marks.

For example:

```
 'roseau'
```

### 11.2.4 Define a boolean variable

A boolean variable is one of two things: True or False. To define a boolean variable you use the = assignment operator. Create the name of the variable then the assignment operator followed by the boolean variable (either True or False).

For example:

### 11.2.5 Check the type of a variable

You can get the type of a variable using the type tool.

Where object is any variable.

For example:

```
 int
```

```
 float
```

```
 str
```

If a numeric variable is given with any decimal part (including 0), then it is considered to be a float.

### 11.2.6 Manipulate numeric variables

Numeric values can be combined to create new numeric variables.

1.  Addition, 2 + 2: 2 + 2;

2.  Subtraction, 3 − 1: 3 - 1;

3.  Multiplication, 3 × 5: 3 * 5;

4.  Division, 20/5: 20 / 5;

5.  Exponentiation, 2⁴: 2 ** 4;

6.  Integer remainder, 5  *m**o**d*  2: 5 % 2; and

7.  Combining operations, $\frac{2^{3} + 1}{4}$: (2 ** 3 + 1) / 4;

For example:

```
 66.92913385826772
```

This is similar to what what is shown in [Section 2.3.6](#chapter2.xhtml_sec2_3_6).

Some languages, including Python have a shortcut to manipulate a variable “in place”. The following takes the variable money and replaces it by 3 times money:

This is equivalent to:

### 11.2.7 Include variables in strings

Variables can be used in strings using **string formatting**. There are numerous ways this can be done in Python but the current best practice is to use f-strings.

For example, the following creates a string that uses a random number:

```
 'Here is a random number: 0.8444218515250481'
```

### 11.2.8 Combine collections of boolean variables

Given an iterable of booleans it is possible to check if any or all of them are True using any or all:

For example:

```
 False
```

```
 True
```

### 11.2.9 Run code **if** a condition holds

An important part of giving instructions to a computer is to specify when to do different things. This is done using what is called an if statement. Following an if, a boolean variable is expected, if that boolean is True then the indented code that follows is run. Otherwise it is not.

For example, the following code selects a random integer between 0 and 100 and then returns a different string depending on what the number was.

```
 'The random number (49) is odd.'
```

### 11.2.10 Repeat code **for** a given set of variables

Given an iterable, it is possible to repeat some code for every item in the iterable. This is done using what is called a for loop. Following the for a placeholder variable is given, then followed by the in keyword and the iterable. After that the indented code that will be repeated for every value of the iterable.

For example, the following will print a message for every given value in the iterable:

```
 The  variable  Dog has type <class 'str'>
The  variable  3 has type <class 'int'>
The  variable  2 has type <class 'int'>
The  variable  -1.0 has type <class 'float'>
```

### 11.2.11 Repeat code **while** a given condition holds

To repeat code while a condition holds a while loop should be used. Similarly to the if statement, following a while, a boolean variable is expected, if that boolean is True, then the indented code that follows is repeated. After it is run, the boolean is checked once more. When the boolean is False the indented code is skipped.

Here is some code that repeatedly selects a random integer until that number is even.

```
 2
```

### 11.2.12 Iterate over pairs of items from two iterables

To create a new iterable of pairs of items from two separate iterables use zip:

For example:

```
 [('Carrots', 4),
 ('Potatoes', 2),
 ('Strawberries', 6),
 ('Juice', 3),
 ('Ice cream', 10)]
```

### 11.2.13 Iterate over and index items from an iterable

To iterate over items from an iterable and keep track of their index use enumerate:

For example:

```
 [(0,   'Carrots'),
 (1,   'Potatoes'),
 (2,   'Strawberries'),
 (3,   'Juice'),
 (4,   'Ice cream')]
```

## 11.3 Exercises

1.  Using a for loop print the types of the variables in each of the following iterables:

    1.  iterable = (1, 2, 3, 4)

    2.  iterable = (1, 2.0, 3, 4.0)

    3.  iterable = (1, “dog”, 0, 3, 4.0)

2.  Consider the following polynomial:

    $$\begin{array}{l} \begin{array}{l} {3n^{3} - 183n^{2} + 3318n - 18757} \end{array} \end{array}$$

    1.  Use the sympy.isprime function to find the lowest positive integer value of *n* for which the absolute value of that polynomial is not prime?

    2.  How many **unique** primes up until the first non-value are there? (Hint: the set tool might prove useful here.)

3.  Check the following identity for each value of *n* ∈ {0, 10, 100, 2000}:

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}i = \frac{n(n + 1)}{2}} \end{array} \end{array}$$

4.  Check the following identity for all positive integer values of *n* less than 5000:

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}i^{2} = \frac{n(n + 1)(2n + 1)}{6}} \end{array} \end{array}$$

5.  Repeat the experiment of selecting a random integer between 0 and 10 until it is even 1000 times. What is the average number of times taken to select an even number?

## 11.4 Further information

### 11.4.1 Why can I not only use a while loop?

The for loop allows you to iterate over any selection of objects. Some languages do not have a generic for loop. In some cases it is only possible to iterate over a set of integers (similar to the for i in range(n) pattern) or to only use a while loop.

Because of this, it is often the case that you will see code that uses while loops instead of for loops. For example:

```
 Winter
Spring
Summer
Autumn
```

The above code is equivalent to:

```
 Winter
Spring
Summer
Autumn
```

While it is possible to use a while loop instead of a for loop there are no advantages to doing that and in fact only disadvantages:

*   Using the while loop requires iterating over the iterable twice: the first time when counting the length of it using len and the second time during the while statement itself.

*   There is more potential for error in the code: it would not be unlikely to have an off by one error in the boolean condition.

*   It is less readable.

The following is a good guideline:

*   Use a for loop when you know what you are iterating over.

*   Use a while loop when only know a specific condition under which you should iterate.

### 11.4.2 Why should I not check if a boolean is equal to True or False

It is possible to create a boolean by comparing another boolean to True or False for example:

```
 False
```

Thus when using if or while statements you might sometimes see things like the following:

```
 2
```

or:

```
 2
```

However, this is not best practice. A better approach is to use is instead of ==:

```
 2
```

This is due to the fact that when using == variables that are not booleans will be converted to booleans and this might not be the expected behaviour.

For example:

```
 True
```

however:

```
 False
```

# Chapter 12Functions and Data Structures

DOI: [10.1201/9781003451860-12](https://doi.org/10.1201/9781003451860-12)

In the previous chapters you have explored a number of tools that allow you to use your mathematical knowledge more efficiently. In this chapter you continue to gain the knowledge necessary to build these tools covering the following topics:

## 12.1 Tutorial

Similarly to [Chapter 11](#chapter11.xhtml), you will use a computer to gain numerical evidence for a problem.

Consider the following sequence:

$$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{0} = 0,} \\ {a_{1} = 1,} \\ {a_{n} = a_{n - 1} + a_{n - 2},n \geq 2} \end{array} \right. \end{array} \end{array}$$

Verify that the following identity holds for *n* ≤ 500:

$$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}a_{i} = a_{n + 2} - 1} \end{array} \end{array}$$

You will start by defining a function for *a*(*n*):

You will print the first ten numbers to ensure everything is working correctly:

```
 0
1
1
2
3
5
8
13
21
34
```

Now write a function that returns a boolean: True if the equation holds for a given value of *n*, False otherwise.

Generate checks for *n* ≤ 500:

```
 [True,
 True,
 True,
 ...
 True,
 True,
 True]
```

Confirm that all the booleans in checks are True:

```
 True
```

## 12.2 How to

Two important data structures have already been seen in previous chapters:

*   Tuples: [Section 6.2.1](#chapter6.xhtml_sec6_2_1).

*   Lists: [Section 7.2.1](#chapter7.xhtml_sec7_2_1).

### 12.2.1 Define a function

See [Section 7.2.2](#chapter7.xhtml_sec7_2_2).

### 12.2.2 Write a docstring

A docstring is an attribute of a function that describes what it is. This can describe what it does, how it does it and/or why it does it. Here is how to write a docstring for a function that takes variables and returns a value.

For example, here is how to write a function that returns *x*³ for a given *x*:

### 12.2.3 Create a tuple

See [Section 6.2.1](#chapter6.xhtml_sec6_2_1).

### 12.2.4 Create a list

See [Section 7.2.1](#chapter7.xhtml_sec7_2_1).

### 12.2.5 Create a list using a list comprehension

See [Section 7.2.5](#chapter7.xhtml_sec7_2_5).

### 12.2.6 Combine lists

Given two lists it is possible to combine them to create a new list using the + operator:

Here is an example of creating a single list from two separate lists:

```
 [1, 2, 3, 5, 6, 100]
```

### 12.2.7 Append an element to a list

Appending an element to a list is done using the append method.

Here is an example where you append a new string to a list of strings:

```
 ['Vince', 'Zoe', 'Julien', 'Kaitlynn', 'Riggins']
```

### 12.2.8 Remove an element from a list

To remove a given element from a list use the remove method.

Here is an example removing a number from a list of numbers:

```
 [1, 94, 202, 5]
```

### 12.2.9 Sort a list

To sort a list use the sort method.

Here is an example:

```
 ['Julien', 'Kaitlynn', 'Vince', 'Zoe']
```

To sort a list in reverse order use the sort method with the reverse=True parameter.

```
 ['Zoe', 'Vince', 'Kaitlynn', 'Julien']
```

### 12.2.10 Create a sorted list from an iterable

To create a sorted list from an iterable use the sorted function.

Here is an example:

```
 [1, 6, 10, 20, 50, 50, 105]
```

### 12.2.11 Access an element of an iterable

See [Section 6.2.2](#chapter6.xhtml_sec6_2_2).

### 12.2.12 Find the index of an element in an iterable

To identify the position of an element in an iterable use the index method.

Here is an example:

```
 2
```

### 12.2.13 Access an element of an iterable using negative indexing

It is possible to access an element of an iterable by counting from the end of the iterable using negative indexing.

Here is an example showing how to access the penultimate element in a tuple:

```
 'Juice'
```

### 12.2.14 Slice an iterable

To create a new iterable from an iterable use [] and specify a start (inclusive) and end (exclusive) pair of indices.

For example:

```
 ('Strawberries', 'Juice', 'Ice cream')
```

### 12.2.15 Find the number of elements in an iterable

To count the number of elements in an iterable use len:

For example:

```
 5
```

### 12.2.16 Create a set

A set is a collection of distinct objects. This can be created in Python using the set command on any iterable. If there are non-distinct objects in the iterable, then this is an efficient way to remove duplicates.

Here is an example of creating a set:

```
 {1, 2, 3, 4, 10}
```

### 12.2.17 Do set operations

Set operations between two sets can be done using Python:

*   *S*[1] ∪ *S*[2]: set_1 | set_2

*   *S*[1] ∩ *S*[2]: set_1 & set_2

*   *S*[1] ∖ *S*[2]: set_1 - set_2

*   *S*[1] ⊆ *S*[2] (checking if *S*[1] is a subset of *S*[2]): set_1 < = set_2

Here are some examples of carrying out the above:

```
 {1, 2, 3, 4, 5, 6, 7, 8, 9}
```

```
 {4, 5}
```

```
 {1, 2, 3}
```

```
 False
```

### 12.2.18 Create hash tables

Lists and tuples allow us to immediately recover a value given its position. Hash tables allow us to create arbitrary key value pairs so that given any key you can immediately recover the value. This is called a dictionary in Python and is created using {} which takes a collection of key: value pairs.

For example, the following dictionary maps pet names to their ages:

```
 {'Riggins': 4, 'Chick': 7, 'Duck': 7}
```

To recover a value pass the key to the dictionary using [].

For example:

```
 4
```

### 12.2.19 Access element in a hash table

As described in [Section 12.2.18](#chapter12.xhtml_sec12_2_18) to access the value of a key in a hash table, use [].

It is also possible to use the get method. The get method can also be passed the value of a default variable to return when the key is not in the hash table:

For example:

```
 -1
```

### 12.2.20 Iterate over keys in a hash table

To iterate over the keys in a hash table, use the keys() method:

For example:

```
 dict_keys(['Riggins', 'Chick', 'Duck'])
```

### 12.2.21 Iterate over values in a hash table

To iterate over the values in a hash table, use the values() method:

For example:

### 12.2.22 Iterate over pairs of keys and value in a hash table

To iterate over pairs of keys and values in a hash table, use the items() method:

For example:

```
 dict_items([('Riggins', 4), ('Chick', 7), ('Duck', 7)])
```

## 12.3 Exercises

1.  Write a function that generates (*n*!).

2.  Write a function that generates the *n*th triangular numbers defined by:

    $$\begin{array}{l} \begin{array}{l} {T_{n} = \frac{n(n + 1)}{2}} \end{array} \end{array}$$

3.  Verify the following that the following identify holds for positive integer values *n* ≤ 500:

    $$\begin{array}{l} \begin{array}{l} {\sum\limits_{i = 0}^{n}T_{i} = \frac{n(n + 1)(n + 2)}{6}} \end{array} \end{array}$$

4.  Consider the **Monty Hall problem** [[11](#refbib0_1.xhtml_refbib11)]:

    > “Suppose you're on a game show, and you're given the choice of three doors: Behind one door is a car; behind the others, goats. You pick a door, say No. 1, and the host, who knows what's behind the doors, opens another door, say No. 3, which has a goat. He then says to you, ‘Do you want to pick door No. 2?’
    > 
    > Is it to your advantage to switch your choice?”

    1.  Write a function that simulates the play of the game when you “stick” with the initial choice. You might find random.shuffle and poping a list helpful.

    2.  Write a function that simulates the play of the game when you “change” your choice. You might find removing from a list helpful.

    3.  Repeat the play of the game using both those functions and compare the probability of winning.

## 12.4 Further information

### 12.4.1 What formats can be used to write a docstring?

The format used to write a docstring described in [Section 12.2.2](#chapter12.xhtml_sec12_2_2). is the one specified by the Numpy project.

Amongst other things you can see how to specify further functionality:

*   How to indicate if a parameter is optional.

*   How to specify what types of errors might be raised by a function.

*   How to specify when a function is a generator.

There are 2 other common specifications:

*   Google's Python Style Guide.

*   The Sphinx Python Style Guide.

### 12.4.2 Are there tools available to assist with writing docstrings?

The darglint library can be used to check if docstrings match a given format.

### 12.4.3 Apart from removing duplicates and set operations what are the advantages of using set?

One valuable uses of set is to efficiently identify if an element is in a given iterable or not:

```
 474 μs ± 2.51 s per loop (mean ± std. dev. of 7 runs, 1,000 loops each)
```

```
 15.2 ns ± 0.121 ns per loop (mean ± std. dev. of 7 runs, 100,000,000 loops each)
```

# Chapter 13Object-Oriented Programming

DOI: [10.1201/9781003451860-13](https://doi.org/10.1201/9781003451860-13)

In the first part of this book you covered a number of tools that allow you to carry out mathematical techniques. One example of this is the sympy.Symbol object that creates a symbolic variable. In this chapter you will see how to define similar mathematical objects.

## 13.1 Tutorial

You will write some code to create and manipulate expressions. With sympy this is not necessary as all functionality required is available within sympy; however, this will be a good exercise in understanding how to build such functionality.

Consider the following quadratics:

$$\begin{array}{l} \begin{array}{l} {f(x) = 5x^{2} + 2x - 7} \\ {g(x) = - 4x^{2} - 3x + 12} \\ {h(x) = f(x) + g(x)} \end{array} \end{array}$$

Without using sympy, obtain the roots for all the quadratics.

Start by defining an object to represent a quadratic. This is called a class.

Now use this class to solve the specified problem. First create instances of the class that correspond to *f* and *g*. This is using the _ _ init_ _ function in the background.

You can now take a look at both of these instances. This is using the _ _ repr_ _ function in the background:

```
 Quadratic expression: 5 x ˆ 2 + 2 x + -7
```

```
 Quadratic expression: -4 x ˆ 2 + -3 x + 12
```

Now you are going to create *h*(*x*) = *f*(*x*) + *g*(*x*). This is using the _ _ add_ _ function in the background:

```
 Quadratic expression: 1 x ˆ 2 + -1 x + 5
```

You can now iterate over the quadratics and find the roots. This is using the get_roots function in the background:

```
 [(-1.4, 1.0), (1.3971808598447282, -2.1471808598447284), ()]
```

Note that *f* and *g* have real valued roots but *h* does not. You can check the value of the discriminant of *h*:

```
 -19
```

You are going to create a new class from QuadraticExpression replacing the get_roots function with a new one that can handle imaginary roots and update the _ _ add_ _ function to return an instance of the new class.

Now define the quadratics once again but using this new class:

```
 Quadratic expression: 5 x ˆ 2 + 2 x + -7
```

```
 Quadratic expression: -4 x ˆ 2 + -3 x + 12
```

You can now get all the roots for the quadratics:

```
 [((-1.4, 0), (1.0, 0)),
 ((1.3971808598447282, 0), (-2.1471808598447284, 0)),
 ((-0.5, 2.179449471770337), (-0.5, -2.179449471770337))]
```

## 13.2 How to

### 13.2.1 Define a class

Define a class using the class keyword:

For example to create a class for a country:

### 13.2.2 Create an instance of the class

Once a class is defined call it using ():

For example:

```
 <__main__.Country at 0x7f22a8f76e00>
```

```
 <__main__.Country at 0x7f22a8f76e30>
```

The at < _ _main_ _Country at 0x7f22a8f76e30 > is a pointer to the location of the instance in memory. If you re-run the code that location will change.

### 13.2.3 Create an attribute

Attributes are variables that belong to instances of classes. They can be created and accessed using .name_of_variable.

For example, the following creates the attributes name and amount_of_magic:

You can access them:

```
 'Narnia'
```

```
 500
```

You can manipulate them in place:

```
 600
```

### 13.2.4 Create and call a method

Methods are functions that belong to classes. Define a function using the def keyword (short for define). The first variable of a method is always the specific instance that will call the method (it is passed implicitly).

For example, let us create a class for a country that has the ability to “spend” magic:

Now use it:

```
 400
```

### 13.2.5 How to create and call magic methods

Some methods can be called in certain situations:

*   When creating an instance.

*   When wanting to display an instance.

These are referred to as dunder methods as they are all in between two underscores: _ _.

The method that is called when an instance is created is called _ _ init_ _ (for initialised).

For example:

Now instead of creating an instance and then creating the attributes you can do those two things at the same time, by passing the variables to the class itself (which in turn passes them to the _ _ init_ _ method):

```
 'Narnia'
```

```
 500
```

The method that returns a representation of an instance is _ _ repr_ _. For example:

```
 Narnia with 500 magic.
```

There are numerous other magic methods, such as the _ _ add_ _ one used in the tutorial of this chapter.

### 13.2.6 Use inheritance

Inheritance is a tool that allows you to create one class based on another. This is done by passing the Old class to the New class.

For example, create a class of MuggleCountry that overwrites the _ _ init_ _ method but keeps the _ _ rep_ _ method of the Country class written in [Section 13.2.5](#chapter13.xhtml_sec13_2_5):

This has replaced the _ _ init_ _ method but the _ _ repr_ _ method is the same:

```
 Wales with 0 magic.
```

## 13.3 Exercises

1.  Use the class created in [Section 13.1](#chapter13.xhtml_sec13_1) to find the roots of the following quadratics:

    1.  *f*(*x*) = −4*x*² + *x* + 6

    2.  *g*(*x*) = 3*x*² − 6

    3.  *h*(*x*) = *f*(*x*) + *g*(*x*)

2.  Write a class for a and use it to find the roots of the following expressions:

    1.  *f*(*x*) = 2*x* + 6

    2.  *g*(*x*) = 3*x* − 6

    3.  *h*(*x*) = *f*(*x*) + *g*(*x*)

3.  If rain drops were to fall randomly on a square of side length 2*r*, the probability of the drops landing in an inscribed circle of radius *r* would be given by:

    $$\begin{array}{l} \begin{array}{l} {P = \frac{\text{Area of circle}}{\text{Area of square~}} = \frac{\pi r^{2}}{4r^{2}} = \frac{\pi}{4}} \end{array} \end{array}$$

    Thus, if you can approximate *P*, then you can approximate *π* as 4*P*. In this question you will write code to approximate *P* using the random library.

    First create the following class:

    Note that the above uses the following equation for a circle centred at (0, 0) of radius *r*:

    $$\begin{array}{l} \begin{array}{l} {x^{2} + y^{2} \leq r^{2}} \end{array} \end{array}$$

    To approximate *P* create *N* = 1000 instances of Drops and count the number of those that are in the circle. Use this to approximate *π*.

4.  In a similar fashion to question 3, approximate the integral ∫[0]¹1 − *x*² *d**x*. Recall that the integral corresponds to the area under a curve.

## 13.4 Further information

### 13.4.1 How to pronounce the double underscore?

The double underscore used in magic methods like _ _ init_ _ or _ _ repr_ _ is pronounced “dunder”.

### 13.4.2 What is the self variable for?

In methods the first variable is used to refer to the instance of a given class. It is conventional to use self.

As an example consider this class:

If you now create two dogs:

Both have no toys:

```
 []
```

```
 []
```

Now when you want to give riggins a toy you need to specify which of those two empty lists to update:

```
 ['ball']
```

However, auraya still has no toys:

```
 []
```

When running riggins.give_toy("ball"), internally the give_toy method is taking self to be riggins and so the line self.toys.append(toy) in fact is running as riggins.toys.append(toy).

The variable name self is a convention and not a functional requirement. If you modify it (for example by using inheritance as explained in [Section 13.2.6](#chapter13.xhtml_sec13_2_6)):

Then you get the same outcome:

```
 []
```

```
 ['ball']
```

Indeed the line the_dog_in_question.toys.append(toy) is run as riggins.toys.append(toy).

You should however use self as it is convention and helps with readability of your code.

### 13.4.3 Why use CamelCase for classes but snake_case for functions?

This is specified by the Python convention which is called PEP8 [[12](#refbib0_1.xhtml_refbib12)].

These conventions are important as it helps with readability of code.

### 13.4.4 What is the difference between a method and a function?

A method is a function defined on a class and always takes a first parameter which is the specific instance from which the method is called.

# Chapter 14Using a Command Line and an Editor

DOI: [10.1201/9781003451860-14](https://doi.org/10.1201/9781003451860-14)

In the first part of this book you used Jupyter notebooks as an interface to Python. This has a number of advantages, the strongest of which is the ability to include both code and prose in the same document. From this part of the book onwards you will explore another approach to using Python which is to use a code editor and a command line tool as a direct interface to your operating system.

## 14.1 Tutorial

You will here consider a problem you have already solved in [Chapter 3](#chapter3.xhtml) but use a different interface to do so than Jupyter. The code itself will be the same. The way you run it will differ.

Rationalise the denominator of $\frac{1}{\sqrt{2} + 1}$

Open a command line tool:

1.  On **Windows** search for Anaconda Prompt (it should be available to you after installing Anaconda). See [Chapter 2](#chapter2.xhtml).

2.  On **OS X** search for terminal. See [Chapter 2](#chapter2.xhtml).

Whether or not you are using the Windows or MacOS operating system changes the commands you need to type. First, list the directory you are currently in:

On Windows:

On MacOS:

This is similar to using your file explorer to view the contents in a given directory. Similarly to the way you double click on a directory in the file explorer you can navigate to a directory in the command line.

To do this you use the same command on both operating systems cd.

You will do this to navigate to your pfm directoy. For example if, as in [Chapter 3](#chapter3.xhtml), the pfm directory was put on the Desktop directory, you would run the following:

You will now create a new directory:

Inside this directory you will run the same command as before to see the contents:

On Windows:

On MacOS:

If you have followed the steps described in [Chapter 2](#chapter2.xhtml), you will see something similar to [Figure 14.1](#chapter14.xhtml_fig14_1) or [Figure 14.2](#chapter14.xhtml_fig14_2).

![A screenshot showing the Anaconda Prompt with the output of the dir command after using the mkdir command to create a directory.](images/fig14_1.jpg)

[Figure 14.1](#chapter14.xhtml_b14fig14_1) The output of dir on Windows.

![A screenshot showing the terminal with the output of the ls command after using the mkdir command to create a directory.](images/fig14_2.jpg)

[Figure 14.2](#chapter14.xhtml_b14fig14_2) The output of ls on MacOS.

Before continuing with this directory you are going to install a powerful code editor.

1.  Navigate to [https://code.visualstudio.com](https://code.visualstudio.com).

2.  Download the installer making sure it is the correct one for your operating system (Windows, MacOS or Linux).

3.  Run the installer.

This code editor will offer you a different way to write Python code.

Open VS code and create a new file.

In it write the following (which corresponds to the solution of our problem):

This is shown in [Figure 14.3](#chapter14.xhtml_fig14_3).

![A screenshot showing the VS code editor with a basic python script in it.](images/fig14_3.jpg)

[Figure 14.3](#chapter14.xhtml_b14fig14_3) The code in VS code.

Now save this as algebra.py inside the scripts directory created earlier as shown in [Figure 14.4](#chapter14.xhtml_fig14_4).

![A screenshot showing the file tree on a computer with a prompt to save the current file in VS code.](images/fig14_4.jpg)

[Figure 14.4](#chapter14.xhtml_b14fig14_4) Saving file in VScode.

VScode now recognises the Python language and adds syntax colouring. It also suggests a plugin specific for the Python language as shown in [Figure 14.5](#chapter14.xhtml_fig14_5). There is more information about plugins in [Section 14.2.6](#chapter14.xhtml_sec14_2_6).

![A screenshot showing the algebra.py file in VS code with syntax coloring of the code. It also shows a suggestion in the lower right corner of the screen for a VS code plugin for python files.](images/fig14_5.jpg)

[Figure 14.5](#chapter14.xhtml_b14fig14_5) Syntax colouring and plugin suggestion.

All you have done so far is write the code. You now need to tell Python to run it. To do this you will use the command line and run the same command on both operating systems:

Now confirm that the algebra.py file is in that directory:

On Windows:

On MacOS:

Now run the python code in that script:

The output of this is shown in [Figure 14.6](#chapter14.xhtml_fig14_6)

![A screenshot of the terminal window in MacOS. This shows the command `python algebra.py` being run followed by the output of the script.](images/fig14_6.jpg)

[Figure 14.6](#chapter14.xhtml_b14fig14_6) Output of running script.

## 14.2 How to

### 14.2.1 Navigate directories using the command line

In the command line the cd command (short for “change directory”) can be used to enter a given directory.

For example, to change directory into a directory called pfm:

To go back to the previous directory use ..:

### 14.2.2 Create a new directory using the command line

In the command line the mkdir command (short for “make directory“) can be used to create a new directory.

For example, to create a director called scripts:

### 14.2.3 See the contents of a directory in the command line

In the command line you can see the contents of the current directory:

*   On Windows using dir

*   On OS X using ls

### 14.2.4 Run Python code in a file

To run code in a file type python followed by the name of the file in the command line.

For example, to run code in a file called main.py:

### 14.2.5 Run Python code without using a file or Jupyter

At the command line if you type python without passing a filename this will create a prompt in which you can directly write Python code.

When doing this, you see a prompt appear with > > >, you can directly type python code in there and press enter:

```
 >>> 2 + 2
4
```

This interface to Python is quite limited and should only be used for quick access to Python as a way to run simple commands.

### 14.2.6 Install VScode plugins

VScode is a powerful editor with a number of plugins for different languages and functionalities.

To install a particular plugin in the menu bar, click on Code > Preferences > Extensions.

From there you can search for a specific plugin and install it by clicking on the install button.

## 14.3 Exercises

1.  Use the REPL (read-eval-print-loop) to carry out the following calculations:

    1.  3 + 8

    2.  3/7

    3.  456/21

    4.  $\frac{4^{3} + 2}{2 \times 5} - 5^{\frac{1}{2}}$

2.  Install the Python plugin for VScode.

3.  Use the command line and a python script written in VScode to solve the following problems:

    1.  Find the solutions to the following equation: *x*² − 3*x* + 2 = 1.

    2.  Differentiate the following function: *f*(*x*) = cos (*x*)/4

    3.  Find the determinant of $A = \begin{pmatrix} {1/5} & 1 \\ 1 & 1 \end{pmatrix}$.

    4.  Count the number of ways of picking 2 letters from “ABCD” where order does not matter.

    5.  Simulate the probability of picking a red token from a bag with 3 red tokens, 5 blue tokens and a yellow token.

    6.  Obtain the first five terms of the sequence defined by:

        $$\begin{array}{l} \begin{array}{l} \left\{ \begin{array}{l} {a_{0} = 0,} \\ {a_{1} = 2,} \\ {a_{n} = 3a_{n - 1} + a_{n - 2},n \geq 2} \end{array} \right. \end{array} \end{array}$$

4.  Install the Markdown all in one plugin for markdown in VScode and then:

    1.  Create a new file main.md.

    2.  Write some basic markdown in it.

    3.  Use the plugin to preview the rendered markdown.

## 14.4 Further information

### 14.4.1 Why do you need to use the print function with an editor?

When using a Jupyter notebook, the last line of a cell corresponds to the output of the cell and is automatically displayed. When running code written in an editor directly through the Python interpreter there is nowhere for code to be output to. Thus, you need to specifically tell it to display the code which is what the print statement does.

### 14.4.2 Can you use a Python plugin to run my code from inside my editor?

When using the Python plugin, buttons become available that let you run code without using the command line. Before using those buttons it is good to become comfortable using a command line tool to fully understand what the underlying process is. Furthermore, at times when debugging sometimes the user interface might be at fault.

### 14.4.3 Can I open a Jupyter notebook inside VScode?

When using the Python plugin it is actually possible to use Jupyter notebooks from within VScode. The notebooks will not look exactly the same but have the same functionality as shown in [Figure 14.7](#chapter14.xhtml_fig14_7).

![A screenshot of a jupyter notebook open inside of the VS Code editor.](images/fig14_7.jpg)

[Figure 14.7](#chapter14.xhtml_b14fig14_7) A notebook in VScode.

### 14.4.4 What is the difference between an Integrated Development Environment and an editor?

An **I**ntegrated **D**evelopment **E**nvironment or IDE is another type of tool used to write code. A popular one for Python is PyCharm. Generally IDEs are powerful tools designed for one specific language whereas editors are supposedly lightweight and designed to be flexible to be used with many languages.

Experiment with IDEs and/or editors to find what you prefer but throughout this book VSCode.

### 14.4.5 Can I use \ ( and \ ) instead of $ for LaTeX?

When using Jupyter notebooks (see [Section 2.5.7](#chapter2.xhtml_sec2_5_7)) or the markdown preview feature in VScode, the single $ and $$ must be used as delimiters for mathematics.

# Chapter 15Modularisation

DOI: [10.1201/9781003451860-15](https://doi.org/10.1201/9781003451860-15)

This is the first of three chapters that aim to move from writing code that works to writing software. In this particular chapter you will consider how to write your code in a structured way.

In this chapter you will cover:

*   Importing code from python files.

*   Fragmenting code into modular components.

## 15.1 Tutorial

You will here consider a specific problem of a general type. You will not concentrate too much on the writing of the code itself. Instead this chapter concentrates on how you can write the code as software that will do more than just solve the specific problem. It will be able to be used for further problems of the same type.

Consider a chain model of the Board Game “Snakes and Ladders”:

1.  What is the shortest number of turns that are possible to win?

2.  What is the average number of turns?

To solve this problem you will make use of the Python library numpy to carry out efficient numerical calculations.

The problem you are considering is in fact an application of a mathematical object from probability called a Chain which not be covered here; however the relevant ideas are that the probability of being in the 100th square after *k* turns can be written down as:

$$\begin{array}{l} \begin{array}{l} {(\pi P^{k})_{100}} \end{array} \end{array}$$

where

$$\begin{array}{l} \begin{array}{l} {\pi = (\underset{100}{\underbrace{1,0,\ldots,0}})} \end{array} \end{array}$$

and *P* ∈ ℝ^(100 × 100); *P*[*i**j*] represents the probability of being in the *i*th square and going to the *j*[*t*]*h* square after rolling the dice.

There are snakes and ladders between the squares as given in [Table 15.1](#chapter15.xhtml_tbl15_1).

[Table 15.1](#chapter15.xhtml_b15tbl15_1) Snake and Ladders

| Snake or Ladder |   From |   To |
| --- | --- | --- |
| Ladder | 3 | 19 |
| Ladder | 15 | 37 |
| Ladder | 22 | 42 |
| Ladder | 25 | 64 |
| Ladder | 41 | 73 |
| Ladder | 53 | 74 |
| Ladder | 63 | 86 |
| Ladder | 76 | 91 |
| Ladder | 84 | 98 |
| Snake | 11 | 7 |
| Snake | 18 | 13 |
| Snake | 28 | 12 |
| Snake | 36 | 34 |
| Snake | 77 | 16 |
| Snake | 47 | 26 |
| Snake | 83 | 39 |
| Snake | 92 | 75 |
| Snake | 99 | 70 |

The matrix *P* will look like:

$$\begin{array}{l} {P = \begin{pmatrix} 0 & {1/6} & {1/6} & 0 & {1/6} & {1/6} & {1/6} & 0 & 0 & \ldots & 0 \\ 0 & 0 & {1/6} & 0 & {1/6} & {1/6} & {1/6} & {1/6} & 0 & \ldots & 0 \\ \vdots & 0 & 0 & 0 & \ddots & \ddots & \ddots & \ddots & \ddots & \ddots & \vdots \\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & \ldots & 0 & 0 & 1 \end{pmatrix}} \end{array}$$

Note that because of the ladder on square 3: *P*[14] = 0 and *P*[1, 20] = 1/6. The first row/column of *P* corresponds to the state of not being on the board.

A csv file containing this matrix *P* can be found at [https://zenodo.org/record/4236275](https://zenodo.org/record/4236275).

To be able to answer the first question you will write a function to compute *π**P*^(*k*) for arbitrary *π*, *k* and *P*:

For the second question you are going make use of a theoretic result which is that if *P* is of the form:

$$\begin{array}{l} \begin{array}{l} {P = \begin{pmatrix} Q & R \\ 0 & I \end{pmatrix}} \end{array} \end{array}$$

In this case the **fundamental matrix** is defined by:

$$\begin{array}{l} \begin{array}{l} {N = (I - Q)^{- 1}} \end{array} \end{array}$$

The fundamental matrix of an absorbing chain has a number of potential applications. One of which is to calculate the expected number of steps for the chain to be absorbed given by:

$$\begin{array}{l} \begin{array}{l} {t = N1} \end{array} \end{array}$$

where 1 is a column of 1s.

To be able to code this you write a function to compute *t* but this requires “extracting” *Q* from *P*:

You are in fact going to modularise that function. It does three things:

*   Extracts the matrix *Q* from *P*;

*   Computes *N*;

*   Computes *t*.

All of those tasks could be useful in their own right so you are going to break up that function into three separate functions:

This now allows you to redefine compute_t in a simpler way:

You are going to put these three functions (and the necessary import numpy as np statement) in an absorption.py file as can be seen in [Figure 15.1](#chapter15.xhtml_fig15_1).

![A screenshot showing the absorption.py file in vscode.](images/fig15_1.jpg)

[Figure 15.1](#chapter15.xhtml_b15fig15_1) The three modularised function in a python file.

You will now use everything you have done so far:

*   Download, and extract the data available at [https://zenodo.org/record/4236275](https://zenodo.org/record/4236275). Put the main.csv file in the snakes_and_ladders directory.

*   Open a Jupyter notebook in the snakes_and_ladders directory and call it main.ipynb.

This should look like the following:

```
 snakes_and_ladders/
|__ absorption.py
|__ main.csv
|__ main.ipynb
```

You can now use all of the code you have written in the notebook, first you can import the functions in absorption.py like any other python library:

You will also import numpy and use it to read the data file:

Now to compute the shortest number of turns:

It is possible to arrive at the last square in six turns.

Now to compute the average length of the game:

```
 43.49196169497175
```

## 15.2 How to

### 15.2.1 Import code from Python files

Given a <file.py> file in a directory any other python process in the same directory can import that file as it would a normal library.

At this stage it is possible to uses any python object (a function, a class, a variable) by referring to the <file.py> as a library:

### 15.2.2 Break up code into modular components

The aim of Modularising code is to identify specific components of the code that can be isolated from the rest. In practice this means writing multiple functions that use the correct inputs and outputs in sequence for an overall goal.

Often this allows you to write a more comprehensive docstring that explains specific parts of the implemented process. As an example, consider the problem of wanting to pay a shared bill after applying a tip, the following function will do this:

You can check that this works:

```
 20.0
```

An improvement of the above would be:

Then to use the above you would be able to explicitly write out each step which ensures that there is clarity in what is being done:

```
 20.0
```

## 15.3 Exercises

1.  Use the code written in [Section 15.1](#chapter15.xhtml_sec15_1) to obtain the average time until absorption from the first state of the chain with the following transition matrices:

    1.  $P = \begin{pmatrix} {1/2} & {1/2} \\ 0 & 1 \end{pmatrix}$

    2.  $P = \begin{pmatrix} {1/2} & {1/4} & {1/4} \\ {1/3} & {1/3} & {1/3} \\ 0 & 0 & 1 \end{pmatrix}$

    3.  $P = \begin{pmatrix} 1 & 0 \\ {1/2} & {1/2} \end{pmatrix}$

    4.  $P = \begin{pmatrix} {1/2} & {1/4} & {1/4} \\ {1/3} & {1/3} & {1/3} \\ {1/5} & 0 & {4/5} \end{pmatrix}$

2.  Modularise the following code by creating a function flip_coin that takes a probability_of_selecting_heads variable.

3.  Modularise the following code by writing two further functions:

    *   get_potential_divisors: A function to return the integers between 2 and $\sqrt{N}$ for a given *N*.

    *   is_divisor: A function to check if *n*|*N* (“*n* divides *N*”) for given *n,N*.

    Confirm your work by comparing to the results of using sympy.isprime.

4.  Write a stats.py file with two functions to implement the calculations of mean and population variance.

    Note that the mean is defined by:

    $$\begin{array}{l} \begin{array}{l} {\overline{x}\frac{\sum\limits_{i = 1}^{N}x_{i}}{N}} \end{array} \end{array}$$

    The population variance is defined by:

    $$\begin{array}{l} \begin{array}{l} {\sigma^{2} = \frac{\sum\limits_{i = 1}^{N}(x_{i} - \overline{x})^{2}}{N}} \end{array} \end{array}$$

    Use your functions to compute the mean and population variance of the following collections of numbers:

    1.  *S*[1] = (1, 2, 3, 4, 4, 4, 4, 4)

    2.  *S*[1] = (1)

    3.  *S*[1] = (1, 1, 1, 2, 3, 4, 4, 4, 4, 4)

    Compare your results to the results of using the statistics.mean and statistics.pvariance.

## 15.4 Further information

### 15.4.1 Why modularise?

Best practice when writing code is breaking up of code into modular parts. Here is a guiding principle described in [[3](#refbib0_1.xhtml_refbib3)]:

> “Code should be obvious. When someone needs to make a change, they should be able to find the code to be changed easily and make the change quickly without introducing any errors.”

While this guiding principle is ambiguous and all concepts related to clean code writing and refactoring are not things that can be covered in this book, one specific principle is the one referred to in [[4](#refbib0_1.xhtml_refbib4)]:

> “Functions should do one thing. They should do it well. They should do it only.”

In some texts on code architecture you will see arbitrary rules about how many lines of code should be in a given function. Having a function with 10 or more lines of code might indicate that it can be modularised. **However**, it is not recommended to follow such rules strictly. Sometimes they might add more complexity than they remove. Make your code clear and ensure your functions do one thing well and one thing only.

### 15.4.2 Why do I get an import error?

The most probable explanation for this is that you are importing a file that is not in the same directory or that you have not imported the file with the correct name.

As an example, if your code is in a library directory but that your notebook is in a **different** directory then you will get an error as shown below:

```
 ---------------------------------------------------------------------------
ModuleNotFoundError                       Traceback (most recent call last)
Cell In[1], line 1
----> 1 import library
ModuleNotFoundError: No module named 'library'
```

Similarly if you perhaps incorrectly saved your library.py file with a typo in the name such as: librery.py then you would get the same error.

### 15.4.3 How do I make my file importable from other directories?

This falls under the subject matter of “packaging”. This is not covered in this book.

# Chapter 16Documentation

DOI: [10.1201/9781003451860-16](https://doi.org/10.1201/9781003451860-16)

This is the second of three chapters that aims to move from writing code that works to writing software. In this particular chapter you will consider how to write documentation for your code.

## 16.1 Tutorial

In this tutorial you will write documentation for the code you wrote in [Section 15.1](#chapter15.xhtml_sec15_1).

You start by creating a new file in VScode called README.md.

Start by writing the title of your library and a quick single sentence description.

### 16.1.1 Writing a tutorial

You will then write your first section which is a **tutorial**.

This **tutorial** section allows newcomers to your code to see how it is intended to be used.

### 16.1.2 Writing the how-to guides

In the next section you will write a series of **how to** guides, this is targeted at someone who has perhaps worked through the tutorial already and wants to directly know how to do a specific task.

Directly underneath what you have written so far write:

This **how to** section is an efficient collection of instructions to be able to carry out specific tasks made possible by the software.

### 16.1.3 Writing the explanations section

In the next section you will write the **explanations** which aims to give more in depth understanding not necessarily directly related to the code.

This **explanations** section gives background reading as to how the code works.

### 16.1.4 Writing the reference section

In the next section you will write the **reference** which aims to be a concise collection of reference material.

[Figure 16.1](#chapter16.xhtml_fig16_1) shows the start of the markdown file in VScode alongside the preview. Note that the Markdown all in one plugin ensures that the mathematics is rendered, see [Section 14.2.6](#chapter14.xhtml_sec14_2_6) for information on installing plugins.

![A screenshot showing the documentation file for the absorption library in VS code.](images/fig16_1.jpg)

[Figure 16.1](#chapter16.xhtml_b16fig16_1) The README.md file in VScode with the rendered preview (using the Markdown all in one plugin).

## 16.2 How to

### 16.2.1 Write documentation

Follow the Diátaxis framework [[9](#refbib0_1.xhtml_refbib9)] for documentation.

This involves separating your documentation into four different sections based on separate aims for readers.

*   Tutorial: for learning.

*   How to guides: to achieve a specific goal.

*   Explanation: to understand.

*   Reference: to find information.

#### 16.2.1.1 Write a tutorial

A tutorial should include step by step instructions with expected behaviours. This should not focus on any deeper explanation.

An analogy of this is teaching a young toddler to build a toy train track. They do not need to know the physics related to how the train will go through the track. They need only to see how to lay the track pieces.

#### 16.2.1.2 How to write a how to guide

A how to guide should provide a quick and to the point description of how to solve a specific problem.

An analogy of this would be a recipe. The recipe will not necessarily explain how to chop an onion and/or why you are chopping an onion. It will tell you how to chop an onion as a step of cooking a particular meal.

#### 16.2.1.3 How to write an explanation section

The explanation section should provide a deeper understanding of the concepts under the code.

An analogy of this again related to a recipe would be a book on the chemistry of taste and why a chopped onion adds a specific type of flavour to a meal.

#### 16.2.1.4 How to write a reference section

The reference section should provide an overview of the specific tools, commands and indeed place for background reading as well.

### 16.2.2 Write markdown

#### 16.2.2.1 How to include section headers in markdown

To include a section header in markdown use #. The number of # corresponds to the level of the section header.

For example:

#### 16.2.2.2 Include code in markdown

To include code in markdown use three ‘ marks followed by the name of the language:

For example:

It is also possible to include code in markdown using an indented block:

For example:

#### 16.2.2.3 How to include a hyperlink in markdown

To include a hyperlink in markdown use []() language:

For example:

#### 16.2.2.4 How to include an image in markdown

To include an image in markdown use ![]():

For example:

## 16.3 Exercises

Write documentation for the statistics.py file written in the exercises of [Chapter 15](#chapter15.xhtml).

## 16.4 Further information

### 16.4.1 What is documentation?

Documentation can have many different interpretations. A good definition is given in [[5](#refbib0_1.xhtml_refbib5)].

> “The process of transferring valuable knowledge to other people now and also to people in the future.”

There are two types of documentation:

*   **Internal documentation** which includes things like docstrings and a good choice of variable names.

*   **External documentation** which includes things like the README.md and other separate documentation.

For a software project to be well documented, it needs **both** internal and external documentation.

In [[5](#refbib0_1.xhtml_refbib5)] there are four properties of documentation:

*   Reliable: it needs to be accurate.

*   Low effort: it should require minimal effort to update when changes are made to the code base.

*   Collaborative: it should be a tool from which collaboration can occur.

*   Insightful: it should give information not only to be able to use the code but also to understand specific reasons why certain decisions have been made as to its design.

### 16.4.2 What is the purpose of the four separate sections in documentation?

As discussed in [[9](#refbib0_1.xhtml_refbib9)]:

> “Tutorials are lessons that take the reader by the hand through a series of steps to complete a project of some kind. They are what your project needs in order to show a beginner that they can achieve something with it.”
> 
> “How-to guides take the reader through the steps required to solve a real-world problem”’
> 
> “Reference guides are technical descriptions of the machinery and how to operate it.”
> 
> “Explanation, or discussions, clarify and illuminate a particular topic. They broaden the documentation's coverage of a topic.”

It is natural when describing a project for the boundaries between these four topics to become fuzzy. Thus, having them explicitly in four separate sections ensures the reader is able to specifically find what they need.

### 16.4.3 What alternatives are there to writing documentation in the README.md file?

A single README.md file is a good way to start documenting code. However, as a project grows it could be beneficial to use some other tools. One such example of this is to use sphinx. This uses a different markup language called **restructured text** and helps build more complex documents but also interfaces to the code itself if necessary. For example, it is possible to include the code docstrings directly in the documentation (a good way of adding to the reference section).

# Chapter 17Testing

DOI: [10.1201/9781003451860-17](https://doi.org/10.1201/9781003451860-17)

This is the third and last chapter that shows how to move from writing code that works to writing software. In this particular chapter you will consider how to write automated tests for your software.

## 17.1 Tutorial

In this tutorial you will write code to ensure the correctness of the software you have written in the tutorials of [Chapters 15](#chapter15.xhtml) and [16](#chapter16.xhtml).

The software for absorption.py is in fact across two separate files:

*   absorption.py: the source code. You will check this using **unit tests**

*   README.md: the documentation. You will check this using **doctests**.

### 17.1.1 Writing tests for code

Recalling the code written in absorption.py in [Section 15.1](#chapter15.xhtml_sec15_1), there are four functions that need to be tested:

*   get_long_run_state

*   extract_Q

*   compute_N

*   compute_t

In the directory that contains absorption.py create a new Python file called: test_absorption.py.

Write the following functions to test each of the functions in absorption.py:

To run those tests, run the script at the command line:

When running the tests if everything has been done correctly, there will be no output: the 2 functions have been called and the assertions have **passed**. See [Figure 17.1](#chapter17.xhtml_fig17_1).

![A screenshot of a terminal window in Mac OS. This shows the command `python test_absorption.py` being run with no output.](images/fig17_1.jpg)

[Figure 17.1](#chapter17.xhtml_b17fig17_1) Running the tests with no errors.

For each of the 4 functions in absorption.py, you can now add further tests and ensure they are also called at the end. The full test_absorption.py file should look like:

**You can experiment by changing some of the code or the tests and see the way the tests fail.** See [Figure 17.2](#chapter17.xhtml_fig17_2) where the following specific error has been introduced into absorption.py: P.diagonal() == 1 is incorrect and should be P.diagonal() != 1.

![A screenshot of a terminal window in Mac OS. This shows the command `python test_absorption.py` being run with a SyntaxError being reported.](images/fig17_2.jpg)

[Figure 17.2](#chapter17.xhtml_b17fig17_2) Running the tests with an error in the source code.

As and when you add more features to absorption.py you will also add tests.

Software is compromised of both code and documentation. So far you have tested your code, now you will test your documentation.

### 17.1.2 Testing documentation

To be able to check the Python code written in the documentation (see [Chapter 16](#chapter16.xhtml)) is correct, you need to write the code using a specific format:

*   >>> to denote python code

*   ... to denote secondary lines of multi-line python code.

*   Nothing to denote the expected output.

As an example, in [Section 16.1](#chapter16.xhtml_sec16_1), you have written:

You will modify the above to be:

To test the documentation gives the results that are written, run the following at the command line:

When testing the documentation, if there are no errors there will be no output as shown in [Figure 17.3](#chapter17.xhtml_fig17_3).

![A screenshot of a terminal window in mac os. this shows the command ‘python -m doctest https://linkprotect.cudasvc.com/url?a=https%3a%2f%2freadme.md&c=E,1,sG8RDqe2CimtkAjN3p8I4w2nHuvklXvZO13wCCPF8Ct_TiAbaRqQEIoGKwKZVYzEIoEfwupnB4gGLmUlh-8sSc4lU_TueklgDPiOoaTznH_mqRQPaUXk&typo=1’ being run with no output.](images/fig17_3.jpg)

[Figure 17.3](#chapter17.xhtml_b17fig17_3) Running the doctests with no errors.

Similarly to testing the code, if an error is included in the documentation, an error will be displayed when running the doctests. This is shown in [Figure 17.4](#chapter17.xhtml_fig17_4) where the final output has been changed to include an error: -1 is written instead of 0.94709386.

![A screenshot of a terminal window in Mac OS. This shows the command `python -m doctest README.md` being run with a test failure being reported.](images/fig17_4.jpg)

[Figure 17.4](#chapter17.xhtml_b17fig17_4) Running the doctests with an error.

Here is the fully modified tutorial of the documentation:

### 17.1.3 Documenting the tests

Finally it is important to document how to run the tests. The **reference** section is an appropriate place to put this. Add the following to the README.md file:

## 17.2 How to

### 17.2.1 Write an assert statement

An assert statement is followed by 2 values: a boolean and an optional string that gets returned if the boolean is False.

For example, given a function that adds one to a variable:

You can assert the expected behaviour:

Note that if you change the function to include an error, for example, here adding 2 and not 1, and run the same assert you get an error as well as the specified string.

```
 ---------------------------------------------------------------------------
AssertionError                            Traceback (most recent call last)
Cell In[3], line 8
      2     """
      3     Returns a + 1
      4     """
      5     return a + 2
----> 8 assert add_one(5) == 6, "The function gave the wrong answer."
AssertionError: The function gave the wrong answer.
```

### 17.2.2 Write assert statements for code that acts randomly

When making an assertion about code that behaves in a random manner, use seeding as described in [Section 7.2.9](#chapter7.xhtml_sec7_2_9).

For example:

To test this, include a number of seeded assertions:

You can also check behaviour over a number of repetitions:

You can also confirm that the count of a given value is as expected:

### 17.2.3 Write a test file

To write tests, assertion statements should be put into a file separate from the code in functions.

For example, if the dice.py file contained:

Then a separate test_dice.py file with the following would be written:

To run the tests you would then type the following at the command line:

### 17.2.4 Format doctests

When writing code in documentation if you write it using a specific format, then python can be used to confirm that the code and its output is correct.

*   >>> is marks the start of a python statement.

*   ... is used if the statement is multiple lines.

*   The expected output is written after the python statements.

For example, if you were documenting the following code written in a dice.py file:

You would write:

### 17.2.5 Run doctests

Given a file with doctests, to run them type the following at the command line:

For example:

## 17.3 Exercises

Write tests for the statistics.py file written in the exercises of [Chapters 15](#chapter15.xhtml) and [16](#chapter16.xhtml).

Run the tests.

## 17.4 Further information

### 17.4.1 Why are tests written as functions?

In [Section 17.1](#chapter17.xhtml_sec17_1) you wrote all the tests using assert statements inside of functions. **Technically** this is not necessary as you could write a single script with all the assert statements one after the other.

This is not recommended: by using functions you directly have a place to document the test (in the docstring) and the tests themselves are modularised. Furthermore, this is actually how to write the tests when using a more efficient way of running tests as described in [Section 17.4.2](#chapter17.xhtml_sec17_4_2).

### 17.4.2 Is there a more efficient way to run tests?

Writing tests as a script and directly running them has one immediate problem: once the first assert statement fails, the rest of them are not run.

There is a Python library for running tests called pytest [[7](#refbib0_1.xhtml_refbib7)].

### 17.4.3 What should be tested?

The short answer to this is that all software should be tested and that software is compromised of documentation and code.

Note that it is often not sufficient to test a function in a single way. For example, consider a function that does two different things depending on the parity of some input:

In this case you would need to write at least three tests that check the three behaviours. In practice there might be some functionality that is not tested but this should be made clear and explicit. Documentation explaining the lack of tests should be written.

### 17.4.4 Why do you need doctests?

The purpose of doctests is to ensure that the code written in documentation is correct.

It is important to not use doctests to test the functionality of the code: this risks making the documentation unclear.

### 17.4.5 What is test driven development?

Test driven development is the development process of writing the test before you write the code. While this might seem counter-intuitive, it is in fact an efficient approach to writing robust code.

In practice the process is as follows:

1.  Write a test for some new functionality.

2.  Run the tests to confirm that it fails (as the functionality is not yet written).

3.  Write the functionality.

4.  Run the test.

5.  Modify the test and/or the functionality

Steps 4 and 5 might be repeated many times.

A good overview of test driven development is given in [[8](#refbib0_1.xhtml_refbib8)].

### 17.4.6 How are modularisation, documentation and testing related?

In [Chapters 15](#chapter15.xhtml), [16](#chapter16.xhtml), and [17](#chapter17.xhtml), three concepts that move from writing code that works to writing software that is reliable have been discussed:

*   Modularisation.

*   Documentation.

*   Testing.

In reality **all three** of these concepts are closely related and fundamental to good software. [Figure 17.5](#chapter17.xhtml_fig17_5) shows this.

![A diagram showing the relationship between modularity, documentation and testing. The modularity leads to increased accuracy of the documentation and makes testing possible as well as more meaningful. The documentation leads to being able to identify components of modularity and clarifies purpose and indicates expected outcomes of testing. Testing confirms documentation and checks modules together and individually.](images/fig17_5.jpg)

[Figure 17.5](#chapter17.xhtml_b17fig17_5) The relationship between modularisation, documentation and testing.

# IV__________________About This Book

# Chapter 18How This Book Is Written

DOI: [10.1201/9781003451860-18](https://doi.org/10.1201/9781003451860-18)

This chapter include some specific information about the book itself.

This book is written using Jupyterbook [[2](#refbib0_1.xhtml_refbib2)].

The source files are written in the mys which is a plain text format for Jupyter notebooks.

This ensures:

*   That the notebooks are version controlled effectively.

*   The output of the code is an actual computation.

The computations carried out in this book were carried out with python version 3.10.14.

The library versions used are:

*   jupyter version 1.0.0.

*   matching version 1.4.3.

*   matplotlib version 3.9.0.

*   numpy version 1.26.4.

*   scipy version 1.13.0.

*   sympy version 1.12.

# Bibliography

1.  [[1]](#preface1.xhtml_brefbib1) José Carlos Bautista. Mathematics and Python Programming. [Lulu.com](http://Lulu.com), 2014.
2.  [[2]](#chapter18.xhtml_b18refbib2) Executable Books Community. Jupyter book, February 2021.
3.  [[3]](#chapter15.xhtml_b15refbib3) Martin Fowler. Refactoring: improving the design of existing code. Addison-Wesley Professional, 2018.
4.  [[4]](#chapter5.xhtml_b5refbib4) Robert C Martin. Clean code: a handbook of agile software craftsmanship. Pearson Education, 2009.
5.  [[5]](#chapter16.xhtml_b16refbib5) Cyrille Martraire. Living documentation: continuous knowledge sharing by design. Addison-Wesley, Boston, 2019.
6.  [[6]](#preface1.xhtml_brefbib6) Sam Morley. Applying Math with Python: Over 70 practical recipes for solving real-world computational math problems. Packt Publishing Ltd, 2022.
7.  [[7]](#chapter17.xhtml_b17refbib7) Bruno Oliveira. pytest Quick Start Guide: Write better Python code with simple and maintainable tests. Packt Publishing Ltd, 2018.
8.  [[8]](#chapter17.xhtml_b17refbib8) Harry Percival. Test-driven development with Python: obey the testing goat: using Django, Selenium, and JavaScript. “O‘Reilly Media, Inc.”, 2014.
9.  [[9]](#chapter16.xhtml_b16refbib9) Daniele Procida. Diátaxis documentation framework.
10.  [[10]](#preface1.xhtml_brefbib10) Amit Saha. Doing Math with Python: Use Programming to Explore Algebra, Statistics, Calculus, and More! No Starch Press, 2015.
11.  [[11]](#chapter12.xhtml_b12refbib11) Steve Selvin. Monty hall problem. American Statistician, 29(3):134–134, 1975.
12.  [[12]](#chapter13.xhtml_b13refbib12) Guido van Rossum, Barry Warsaw, and Nick Coghlan. Style guide for Python code. PEP 8, 2001.

# Index

*   Airy functions, [140](#chapter10.xhtml_p140), [141](#chapter10.xhtml_p141)

*   Bayes' theorem, [87](#chapter7.xhtml_p87)
*   bivariate, [110](#chapter9.xhtml_p110), [118](#chapter9.xhtml_p118)

*   central tendency, [110](#chapter9.xhtml_p110), [118](#chapter9.xhtml_p118)
*   completing the square, [27](#chapter3.xhtml_p27), [29](#chapter3.xhtml_p29)

*   determinant, [56](#chapter5.xhtml_p56), [57](#chapter5.xhtml_p57), [59](#chapter5.xhtml_p59), [60](#chapter5.xhtml_p60), [63](#chapter5.xhtml_p63)
*   Diataxis, [214](#chapter16.xhtml_p214)
*   differentiating, [45](#chapter4.xhtml_p45), [46](#chapter4.xhtml_p46), [53](#chapter4.xhtml_p53)
*   discriminant, [29](#chapter3.xhtml_p29), [178](#chapter13.xhtml_p178)

*   Fibonacci, [105](#chapter8.xhtml_p105)

*   integrating, [45](#chapter4.xhtml_p45), [49](#chapter4.xhtml_p49)
*   inverse, [56](#chapter5.xhtml_p56), [57](#chapter5.xhtml_p57), [60](#chapter5.xhtml_p60), [62](#chapter5.xhtml_p62), [63](#chapter5.xhtml_p63)

*   limits, [45](#chapter4.xhtml_p45), [49](#chapter4.xhtml_p49), [52](#chapter4.xhtml_p52), [54](#chapter4.xhtml_p54)
*   line of best fit, [110](#chapter9.xhtml_p110), [117](#chapter9.xhtml_p117), [118](#chapter9.xhtml_p118), [129](#chapter9.xhtml_p129)
*   linear expression, [187](#chapter13.xhtml_p187)

*   Markov, [201](#chapter15.xhtml_p201), [203](#chapter15.xhtml_p203), [210](#chapter15.xhtml_p210)

*   natural logarithm, [116](#chapter9.xhtml_p116)
*   Normal distribution, [110](#chapter9.xhtml_p110)

*   prime, [145](#chapter11.xhtml_p145)–[147](#chapter11.xhtml_p145), [157](#chapter11.xhtml_p157)

*   quadratic, [27](#chapter3.xhtml_p27), [29](#chapter3.xhtml_p29), [37](#chapter3.xhtml_p37)–[39](#chapter3.xhtml_p37), [176](#chapter13.xhtml_p176)

*   random numbers, [80](#chapter7.xhtml_p80)
*   random sample, [80](#chapter7.xhtml_p80), [110](#chapter9.xhtml_p110)
*   recursion, [102](#chapter8.xhtml_p102)

*   spread, [110](#chapter9.xhtml_p110), [118](#chapter9.xhtml_p118)
*   Stokes equation, [139](#chapter10.xhtml_p139)