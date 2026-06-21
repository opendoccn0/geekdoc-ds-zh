![](images/cover.jpg)

![Cover: Linear Algebra for Data Science with Python, Chapman & Hall/CRC The Python Series, written by John M. Shea, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business, a Chapman and Hall book.](images/cover.jpg)ii.

# Chapman & Hall/CRC

**The Python Series**

*   **Image Processing and Acquisition using Python, Second Edition**

    *Ravishankar Chityala and Sridevi Pudipeddi*

*   **Python Packages**

    *Tomas Beuzen and Tiffany-Anne Timbers*

*   **Statistics and Data Visualisation with Python**

    Jesús Rogel-Salazar

*   **Introduction to Python for Humanists**

    *William J.B. Mattingly*

*   **Python for Scientific Computation and Artificial Intelligence**

    *Stephen Lynch*

*   **Learning Professional Python Volume 1:** The Basics

    *Usharani Bhimavarapu and Jude D. Hemanth*

*   **Learning Professional Python Volume 2:** Advanced

    *Usharani Bhimavarapu and Jude D. Hemanth*

*   **Learning Advanced Python from Open Source Projects**

    *Rongpeng Li*

*   **Foundations of Data Science with Python** *John Mark Shea*

*   **Data Mining with Python:** Theory, Applications, and Case Studies

    *Di Wu*

*   **A Simple Introduction to Python**

    *Stephen Lynch*

*   **Introduction to Python:** with Applications in Optimization, Image and Video Processing, and Machine Learning

    *David Baez-Lopez and David Alfredo Báez Villegas*

*   **Tidy Finance with Python**

    *Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss*

*   **Introduction to Quantitative Social Science with Python**

    *Weiqi Zhang and Dmitry Zinoviev*

*   **Python Programming for Mathematics**

    *Julien Guillod*

*   **Geocomputation with Python**

    *Michael Dorman, Anita Graser, Jakub Nowosad and Robin Lovelace*

*   **BiteSize Python for Absolute Beginners:** With Practice Labs, Real-World Examples, and Generative AI Assistance

    *Di Wu*

*   **Data Clustering with Python:** From Theory to Implementation

    *Guojun Gan*

*   **Linear Algebra for Data Science with Python**

    *John M. Shea*

For more information about this series, please visit: [https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH](https://www.routledge.com/Chapman--HallCRC-The-Python-Series/book-series/PYTH)

iv. First edition published 2026

by CRC Press

2385 NW Executive Center Drive, Suite 320, Boca Raton, FL 33431

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2026 John M. Shea

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged, please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](https://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC, please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-65916-9 (hbk)

ISBN 978-1-032-66405-7 (pbk)

ISBN: 978-1-032-66408-8 (ebk)

DOI: [10.1201/9781032664088](https://doi.org/10.1201/9781032664088)

Typeset in CMR10

by KnowledgeWorks Global Ltd.

*Publisher's note:* This book has been prepared from camera-ready copy provided by the author.

v. *Dedicated to my parents, Larry and Agnes Shea. Your love and support have shaped who I am and inspire me every day.*vi is blank.

ix.

# Preface

![Scatter plot of points in an ellipse shape that tilts to the upper right, overlaid on grid lines that follow the same tilt to the upper right.](images/ufigfm_1.jpg)

This book is an introduction to linear algebra and its use in data science, including storing and transforming data, solving systems of linear equations, performing data interpolation and regression, and extracting features for dimensionality reduction. This book is targeted toward anyone who wants to learn about linear algebra and its applications, given background knowledge of algebra and basic computer programming. This book fits a unique niche among books on linear algebra:

*   **This book applies a modern, computational approach to work with data**.

    *   Many books on linear algebra are focused on the mathematical details of matrix and vector manipulation and on proofs of related properties. By using computational tools, this book instead focuses on **how** and **why** to apply the techniques of linear algebra in data science, while also developing these techniques from first principles.

*   **This book uses real data sets.**

    *   Many linear algebra books use contrived examples that are small enough to print in a book and work with using a calculator, but this results in data sets that are unrealistic and uninteresting. The computational approach used in this book allows the use of real data sets that are too large for manipulation by hand.

*   **This book shows how to work with some of the most important tools in the Python data-science stack, including:**

    *   NumPy and PyTorch for working with vectors and matrices numerical functions,

    *   Pandas for loading, manipulating, and summarizing data, and

    *   Matplotlib for plotting data.

*   **This book was written alongside the book *Foundations of Data Science with Python*, which covers statistics, probability, and their application to data science using the Python data-science stack.**

    *   x. Techniques like dimensionality reduction combine concepts from probability and statistics, like mean and covariance, with techniques from linear algebra, like eigendecomposition. Dimensionality reduction is covered in each of these texts with minimal coverage of those concepts that are not specific to that particular book.

*   **This book provides a unique set of online, interactive tools to help students learn the material, including:**

    *   self-assessment quizzes,

    *   flashcards to aid in learning terminology,

    *   Python widgets and animated plots.

Interactive elements are available on the book's web site: [la4ds.net](http://la4ds.net), which can also be accessed using the QR code below:

![Q R Code, link to l a 4 d s dot net.](images/ufigfm_2.jpg)1.

# 1Introduction

DOI: [10.1201/9781032664088-1](https://doi.org/10.1201/9781032664088-1)

Welcome to *Linear Algebra for Data Science with Python*! This chapter introduces the book and its place in the field of linear algebra and data science. It then provides a brief introduction to some of the tools that are used throughout the book. By the end of this book, you will learn:

*   the fundamental operations on vectors and matrices,

*   how to use matrices and vectors to understand and solve systems of linear equations,

*   the interpretation of matrix multiplication as a transformation between vector spaces,

*   how a square matrix can have special vectors called *eigenvectors* that preserve their direction when multiplied by that matrix,

*   how to use matrix techniques for exact and approximate data fitting, and

*   how to use alternate basis vectors to extract useful or important features from data.

While this book does show how to perform many vector and matrix operations and manipulations by hand, the emphasis is on the meaning and application of the techniques. Techniques to perform these operations are always shown in Python using common Python data science libraries.

## 1.1 Who is this book for?

Although this book is generally designed for scientists and engineers, it should be accessible to anyone who knows:

*   algebra and trigonometry,

*   some computer programming language (knowing Python is helpful, but not required), and

*   complex numbers (minimal knowledge, in [Chapter 6](#chapter6.xhtml) only).

This book is written by an engineer with degrees in both electrical and computer engineering. This book and its companion, *Foundations of Data Science with Python,* were written to provide the main textbooks for a 4-credit, semester-long course for engineers, taught in the Department of Electrical and Computer Engineering at the University of Florida. These books are intended to be a broad introduction to data science, but they are also designed to replace courses in *Engineering Statistics* and *Computational Linear Algebra*.

## 1.2 2\. Why learn linear algebra from this book?

This book focuses on the most fundamental techniques of linear algebra as they are applied in engineering and the sciences, with a special emphasis on applications to data science. Rather than emphasizing hand manipulation and theory, this book focuses on how to use Python libraries to work with vectors and matrices and how to use these techniques for data science and engineering applications. Using the computer to perform linear algebra not only represents how linear algebra is used in practice but also allows us to work with real data sets that are too large for manipulation by hand to be practical. In addition, the use of computer techniques allows us to better visualize data and the effects of linear algebra techniques.

Interactive flashcards and self-assessment quizzes are provided on the book's website and linked throughout the book to help learners master the material and check their understanding. The entire set of interactive materials can be accessed on the book's website at [la4ds.net](http://la4ds.net).

The interactive materials use spaced repetition to help readers retain knowledge as they progress through the book. Starting with [Section 2.7](#chapter2.xhtml_sec2_7), the interactive chapter reviews also give a random subset of review problems from earlier chapters. Research shows that spaced repetition improves the retention of material.

The online materials also include a list of “take-aways” that help summarize the important points from each chapter.

## 1.3 Brief Introduction to Data Science Terminology

This book focuses on introducing the use of linear algebra techniques for data science. This section reviews some of the basic terminology used when discussing *data*:

A simple definition of data science is:

Data consists of *data points*:

Each data point may contain *variables* and *features*:

In the machine-learning (ML) literature, the term *feature* is often used for both raw and processed data, especially if the data are used as the input for some ML process.

Variables and features may be either *quantitative* or *qualitative*:

Linear algebra is focused on the application of mathematical techniques to quantitative variables.

**Examples of quantitative variables:**

*   height

*   weight

*   yearly income

*   college GPA

*   miles driven commuting to work

*   4\. temperature

*   wind speed

*   population

Readers interested in qualitative variables and statistical tests involving such variables can refer to the book *Foundations of Data Science with Python*, also by John M. Shea.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/1-3](http://la4ds.net/1-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 1 to 3.](images/ufig1_1.jpg)

## 1.4 What topics from linear algebra does this book cover?

This book provides an introduction to some of the most important concepts in linear algebra for data science:

*   [Chapter 2](#chapter2.xhtml) covers vectors and vector operations, with a special emphasis on correlation and projection. Vector correlation provides a measure of how similar two vectors are, and vector projection is used in alternate representations that extract important information from data.

*   [Chapter 3](#chapter3.xhtml) covers the fundamentals of matrices and matrix operations, with emphasis on understanding matrix-vector multiplication as transforming vectors from one vector space to another vector space. The concepts of determinant and eigenvalue-eigenvector pairs are introduced based on this linear transformation viewpoint.

*   [Chapter 4](#chapter4.xhtml) examines the application of matrices to solving systems of linear equations. It explores different cases that arise in systems of linear equations, and multiple approaches are presented to solve such systems of equations.

*   [Chapter 5](#chapter5.xhtml) covers the common problem of finding the best linear or polynomial fit for a set of data. Techniques are given to find exact polynomial fits for small data sets and approximate polynomial fits for larger data sets. An application to multiple linear regression is shown.

*   [Chapter 6](#chapter6.xhtml) introduces the concept of representing data using different bases. Here, a basis is a minimal set of vectors that can be linearly combined to produce every vector in some set. The concepts of universal and set-specific bases are introduced, and an algorithm to find a set-specific basis is given. Three different types of bases are applied to problems in signal processing, digital communications, and dimensionality reduction.

### Self-assessment questions

Interactive self-assessment questions are available at [la4ds.net/1-4](http://la4ds.net/1-4), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 1 to 3.](images/ufig1_2.jpg)

## 1.5 5\. What topics from linear algebra does this book *not* cover?

This book focuses on introducing some of the most fundamental ideas and operations in linear algebra for use in data science. However, the field of linear algebra is broad, and this book does not cover many important topics. A few important omissions include:

*   I do not provide much discussion of vector spaces and especially do not cover the row space or column space of a matrix, nor the associated null spaces.

*   Matrix decompositions, in which a matrix is written as a product of other matrices with special properties, are a very important concept in linear algebra. Gilbert Strang, one of the premier educators on linear algebra, considers there to be seven fundamental matrix decompositions. This book only focuses on one: eigendecomposition, which can only be applied to certain square matrices. I briefly touch on three others that are closely related to the material covered in this book: the LU, QR, and SVD decompositions.

*   I have omitted most discussion of computational issues, such as the complexity and accuracy of matrix operations carried out using a computer.

*   Many data science problems involve sparse matrices, in which the majority of the entries in the matrices are zeros. Because of the importance of sparse matrices in big data problems, there are special ways to efficiently store and operate on sparse matrices.

### Self-assessment questions

Interactive self-assessment questions are available at [la4ds.net/1-5](http://la4ds.net/1-5), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 1 to 5.](images/ufig1_3.jpg)

## 1.6 Extremely Brief Introduction to Jupyter and Python

The purpose of this section is to briefly introduce users to Jupyter and a few core concepts from Python that will be needed to use Python for linear algebra. The content here should be treated as an introduction to explore further and is not meant to be comprehensive. There are a broad variety of tutorials on the web for both of these topics, and links are provided for users who need additional instruction.

If you are already familiar with Jupyter and/or Python 3, feel free to skip ahead. Similarly, if you are using this as a companion to the book *Foundations of Data Science with Python*, you will find most of the material in this section redundant, with the exception of the information on PyTorch.

### 1.6.1 Why Jupyter notebooks?

According to the Project Jupyter web page ([https://jupyter.org](https://jupyter.org)), “The Jupyter Notebook is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations and narrative text. Uses include: data cleaning and transformation, numerical simulation, statistical modeling, data visualization, machine learning, and much more”.

The reasons that Jupyter notebook was chosen for this book include:

*   6\. Jupyter notebooks can integrate text, mathematics, code, and visualization in a single document, which is very helpful when conveying information about data. In fact, this book and *Foundations of Data Science with Python* were written together in a series of over 140 Juypter notebooks.

*   Jupyter notebooks allow for an *evolutionary approach* to code development. Data processing can start as small blocks of code that can then be modified and evolved to create more complex workflows.

*   Jupyter notebooks are commonly used in the data science field.

### 1.6.2 Why Python?

Python is a general-purpose programming language that was originally created by Guido van Rossum and is maintained and developed by the Python Software Foundation. Python was chosen for this book for many reasons:

*   **Python is very easy to learn.** Python has a simple syntax that is very similar to C, which many engineers and scientists will be familiar with. It is also easy to transition to Python from MATLAB scripting, which many engineers will be familiar with.

*   **Python is an interpreted language,** which means that code can be run directly with immediate feedback and without having to go through extra steps of compiling programs.

*   **Python interpreters are freely available and easy to install.** In addition, Python and Jupyter are available on all major operating systems, including Windows, MacOS, and Linux.

*   **Python is popular for data science and machine learning.** Python is widely used for data science and machine learning in both industry and universities.

*   **Python has rich libraries for linear algebra and data science.** Python has many powerful libraries for data science and machine learning. In addition, Python has powerful libraries for a broad array of tasks beyond the field of data science, which makes learning Python have additional benefits.

### 1.6.3 How to Get Started with Jupyter and Python

Python and Jupyter are often packaged together in a *software distribution*, which is a collection of related software packages. The creators of several Python software distributions include additional Python software libraries for scientific computing. This book assumes the use of the Anaconda distribution, which its creators bill as “The world's most trusted open ecosystem for sourcing, building, and deploying data science and AI initiatives” [¹](#chapter1.xhtml_fn1_1).

Anaconda's *Individual Edition* is freely available to download from the Anaconda website at [https://www.anaconda.com/products/individual](https://www.anaconda.com/products/individual). Choose the proper download based on your computer's operating system. You may also have to select a version of Python. This book is based on **Python 3**, and any version of Python that starts with the number 3 and is at least as large as 3.6 should work with the code included in this book. For instance, as of July 2024, the Anaconda distribution included Python version 3.12.7\.

After downloading, install Anaconda however you usually install software (for instance, by double-clicking on the downloaded file). Anaconda will install Python and many useful modules for data science, as well as Jupyter notebook and JupyterLab.

As of July 2024, JupyterLab “is a next-generation web-based user interface for Project Jupyter” (from [https://jupyterlab.readthedocs.io/en/stable/](https://jupyterlab.readthedocs.io/en/stable/)). The Jupyter Notebook application offers a simple interface for working with notebooks and a limited number of other file types. JupyterLab has a more sophisticated interface and can include many different components, such as consoles, terminals, and various editors. The interface for working with notebooks is similar in both, and most users will be able to use them interchangeably.

### 1.6.4 Getting Organized

We are almost ready to start using Jupyter and Python. Before you do that, I recommend you take a minute to think about how you will organize your files. Learning linear algebra for data science requires actually working with vectors, matrices, and data and performing analyses. This will result in you generating a lot of Jupyter notebook files, as well as some data files. I suggest that you create a folder for this linear algebra book (or for the course if you are using this as a course textbook). This folder should be easily accessible from your home directory because that is the location where JupyterLab will open by default if you use the graphical launcher. You may wish to add additional structure underneath that folder. For instance, you may want to create one folder for each chapter or each project. If you create separate folders for the data, I suggest you make them subfolders of the one containing the notebooks that access that data.

An example layout is shown in [Fig. 1.1](#chapter1.xhtml_fig1_1)

![Image of a directory structure showing a directory called “linear algebra” with subdirectories called “chapter 1” and “chapter 2”. Each subdirectory has its own subdirectory called “data”.](images/fig1_1.jpg)

Fig. 1.1: Example directory structure for organizing files for working through the examples and exercises in this book. [Return to text.⏎](#chapter1.xhtml_b1fig1_1)

### 1.6.5 Getting Started in Jupyter

Let's begin exploring JupyterLab using an existing notebook:

1.  1)**Download a Jupyter notebook file**

    We will use the file “jupyter-intro.ipynb”, which is available at the website for *Foundations of Data Science with Python*:

    > [https://www.fdsp.net/notebooks/jupyter-intro.ipynb](https://www.fdsp.net/notebooks/jupyter-intro.ipynb)

    8. If your browser displays the notebook as text, you will need to tell it to save it as a file. You can usually do this by right-clicking or control-clicking in the browser window and choosing to save the page as a file. For instance, in Safari 14, choose the “Save Page As…” menu item. Be sure to name your file with a .ipynb ending.

    *Hint:* If your file was saved to your default Downloads folder, be sure to move it to an appropriate folder in your linear-algebra folder to keep things organized!

2.  2)**Start JupyterLab**

    JupyterLab can be started from the Anaconda-Navigator program that is installed with the Anaconda distribution. Start Anaconda-Navigator, scroll to find JupyterLab, and then click the *Launch* button under JupyterLab. JupyterLab should start up in your browser.

    *Alternative for command-line users:* From the command prompt, you can start JupyterLab by typing jupyter lab (provided the Anaconda bin directory is on the command line search path). Because setting this up is specialized to each operating system and command shell, the details are omitted. However, details of how to set up the path for Anaconda can be found at many sites online.

    Your JupyterLab should open to a view that looks something like the one in [Fig. 1.2](#chapter1.xhtml_fig1_2).

![Image of the JupyterLab interface showing the File Browser and the Launcher.](images/fig1_2.jpg)

Fig. 1.2: The JupyterLab interface. [Return to text.⏎](#chapter1.xhtml_b1fig1_2)

The JupyterLab interface has many different parts:

1.  The **menu bar** is across the very top of the JupyterLab app. I will introduce the use of menus later in this lesson.

2.  The **left sidebar** occupies the left side below the menu bar. It includes several different tabs, which you can switch between by clicking the various icons on the very far left of the left sidebar. In [Fig. 1.2](#chapter1.xhtml_fig1_2), the folder icon () is highlighted, which indicates that the **File Browser** is selected. For this book, we will use the left sidebar only to access the **File Browser** ().

3.  The **main work area** is to the right of the left sidebar. The main work area will usually show whatever document you are working on. However, if you have not opened 9\. any document yet, it will show you different types of notebooks that you can open and other tools that you can access. To start a completely new Jupyter notebook file that can run Python 3 code, you could click on the Python 3 icon under Notebooks. For now, you do not need to do that.

Detailed documentation for JupyterLab is available at

[https://jupyterlab.readthedocs.io/](https://jupyterlab.readthedocs.io/).

**3) Navigate to the downloaded notebook**

Use the **File Browser** (![](images/inline2.jpg)) in the left sidebar of JupyterLab to navigate to the downloaded file.

*   *If the **File Browser** () is not already showing your files, click on the folder icon* () *on the very left-hand side of the window to switch to it.*

Navigation using the file browser should be similar to navigating in most file selection boxes:

*   Single-click on items to select them.

*   Double-click on a folder to navigate into it.

*   Double-click on a file to open it.

*   As you navigate into folders, the current path (relative to your starting path) is shown above the file list. You can navigate back out of a folder by clicking on the parent folder's *name* in the current path.

10\. If you downloaded the file jupyter-intro.ipynb to the chapter1 subdirectory of the data-science directory, which lies in your home directory, then you would:

*   Double-click on the linear-algebra folder.

*   Double-click on the chapter1 folder.

*   Double-click on the file jupyter-intro.ipynb.

The file jupyter-intro.ipynb should open in the main work area.

### 1.6.6 Learn the Basics of JupyterLab

After opening the jupyter-intro.ipynb notebook, take a minute to scroll through the notebook before interacting with it. Note that the notebook includes formatted text, graphics, mathematics, and Python programming code. Although this book focuses on using Python code for linear algebra, I provide information on the other features because they are useful for documenting and explaining your work.

#### Notebook structure

Jupyter notebooks are subdivided into parts called **cells**. Each cell can be used for different purposes; we will use them for either Python code or for Markdown. Markdown is a simple markup language that allows the creation of formatted text with math and graphics. Code cells are subdivided into Input and Output parts. Click on any part of the intro.ipynb notebook to select a cell. The selected cell will be indicated by a color bar along the entire left side of the cell.

#### JupyterLab interface modes

The JupyterLab user interface can be in one of two modes, and these modes affect what you can do with a cell:

*   In **Edit Mode**, the focus is on one cell, which will be outlined in color (blue on my computer with the default theme), and the cursor will contain a blinking cursor indicating where typed text will appear.

*   In **Command Mode**, you cannot edit or enter text into a cell. Instead, you can navigate among cells and use keyboard shortcuts to act on them, including running cells, selecting groups of cells, and copying/cutting/pasting or deleting cells.

There are several ways to switch between modes:

In **Command Mode**, here are two ways to switch to **Edit Mode** and begin editing a cell:

*   Double-click on a cell.

*   Select a cell using the cursor keys and then press $\begin{matrix} \text{Enter} \end{matrix}$.

In **Edit Mode**, here are two ways to switch to **Command Mode**:

*   Press $\begin{matrix} \text{Esc} \end{matrix}$. The current cell is *not evaluated*, but it will be selected in **Command Mode**.

*   If editing a cell that is *not* the last cell in the notebook, press $\begin{matrix} \text{Shift} \end{matrix} + \begin{matrix} \text{Enter} \end{matrix}$ to *evaluate* the current cell and return to **Command Mode**. (If you are in the last cell of the notebook, $\begin{matrix} \text{Shift} \end{matrix} + \begin{matrix} \text{Enter} \end{matrix}$ will evaluate the current cell, create a new cell below it, and remain in **Edit Mode** in the newly created cell.)

11.

#### More on cells

In **Edit Mode**, code or Markdown can be typed into a cell. Remember that each cell has a *cell type* associated with it. The cell type does not limit what can be entered into a cell. The cell type **determines how a cell is evaluated**. When a cell is evaluated, the contents are parsed by either a Markdown renderer (for a Markdown cell) or the Python kernel (for a Code cell). A *kernel* is a process that can run code that has been entered in the notebook. JupyterLab supports different kernels, but we will only use a Python kernel. Cells may be evaluated in many different ways. Here are a few of the typical ways that we will use:

*   Most commonly, we will evaluate the current cell by pressing $\begin{matrix} \text{Shift} \end{matrix} + \begin{matrix} \text{Enter} \end{matrix}$ or $\begin{matrix} \text{Shift} \end{matrix} + \begin{matrix} \text{Return} \end{matrix}$ on the keyboard. This will always evaluate the current cell. If this is the last cell in the notebook, it will also insert a new cell below the current cell, making it easy to continue building the notebook.

*   It is also possible to evaluate a cell using the toolbar at the top of the notebook. Use the triangular “play” button (pointed to by the red arrow in the image in [Fig. 1.3](#chapter1.xhtml_fig1_3)) to execute the currently selected cell or cells.

*   Sometimes we wish to make changes in the middle of an existing notebook. To evaluate the current cell and insert a new cell below it, press $\begin{matrix} \text{Alt} \end{matrix} + \begin{matrix} \text{Enter} \end{matrix}$ on the computer keyboard.

*   Cells can also be run by some of the commands in the Kernel menu in the JupyterLab menu. For example, it is always best to reset the Python kernel and run all the cells in a notebook from top to bottom before sharing a Jupyter notebook with someone else (for example, before submitting an assignment). To do this, click on the Kernel menu and choose the Restart Kernel and Run All Cells… menu item.

![Image of the JupyterLab interface with an arrow pointing to the triangular “play” button.](images/fig1_3.jpg)

Fig. 1.3: Image of Jupyter interface indicating location of “play” button for executing cells. [Return to text.⏎](#chapter1.xhtml_b1fig1_3)

If you enter Markdown into a Code cell or Python into a Markdown cell, the results will not be what you intend. For instance, most Markdown is not valid Python, and so if Markdown is entered into a Code cell, a syntax error will be displayed when the cell is evaluated. Fortunately, you can change the cell type afterward to make it evaluate properly.

Cells start as *Code* cells, but we often want to enter Markdown instead. We also may wish to switch a *Markdown* cell back to a *Code* cell. There are three easy ways to change the cell type:

*   12\. As seen in [Fig. 1.4](#chapter1.xhtml_fig1_4), you can use the drop-down menu at the top of the notebook to set the cell type to *Code, Markdown*, or *Raw*.

*   If you are in command mode, you can use a keyboard shortcut to change the type of a selected cell. The standard keyboard shortcuts are $\begin{matrix} \text{m} \end{matrix}$ for *Markdown* and $\begin{matrix} \text{y} \end{matrix}$ for *Code*.

*   If you are not in command mode, you can still use a keyboard shortcut, but you will need to press $\begin{matrix} \text{Control} \end{matrix} + \begin{matrix} \text{m} \end{matrix}$ first, and then press either $\begin{matrix} \text{m} \end{matrix}$ for *Markdown* or $\begin{matrix} \text{y} \end{matrix}$ for *Code*.

![Image of the JupyterLab interface the cell type drop-down menu open showing “Code”, “Markdown”, and “Raw”. “Markdown” is being pointed at by an arrow and has a check mark next to it.](images/fig1_4.jpg)

Fig. 1.4: Picture of JupyterLab interface showing the cell type drop-down menu. [Return to text.⏎](#chapter1.xhtml_b1fig1_4)

#### Intro to Markdown in Jupyter

This book primarily focuses on explaining linear-algebra techniques and their application to analyzing data using Python libraries. However, it is helpful to not only do the mathematical and data manipulation but also to document your results. Markdown can be used to add text, heading, mathematics, and other graphics.

The example notebook jupyter-intro.ipynb demonstrates the main features of Markdown. Recall that you can double-click on any cell in the notebook to see the Markdown source. The jupyter-intro.ipynb notebook illustrates the features of Markdown listed below. A tutorial on how to create each of these in Markdown is given online at [fdsp.net/1-6](http://fdsp.net/1-6).

1.  Headings are written like # Heading, where more # can be added for subheadings.

2.  Text and paragraphs. Paragraphs are indicated by blank lines.

3.  Emphasis can be added to text using asterisks, with single asterisks indicating **italics** and double asterisks indicating ****bold****.

4.  Bulleted lists can be created by putting items after an asterisk followed by a space: * my list item.

5.  Numbered lists can be created by putting items after a number, a period, and a space: 1. my numbered item.

6.  Links can be created by putting the link text in square brackets, followed by the link URL in parentheses, like [Example link]([http://google.com](http://google.com))

7.  13\. Images are created in a similar way to URLs, except have an exclamation point (!) before the square brackets: ![Image example]my_image.jpg.

8.  Math can be entered using LaTeX notation.

A good reference for Markdown syntax is Markdown Guide: [https://www.markdownguide.org/extended-syntax/](https://www.markdownguide.org/extended-syntax/).

#### Getting Notebooks into and out of JupyterLab

There are several ways to get notebooks into JupyterLab:

*   As previously mentioned, you can use the **File Browser** (![](images/inline2.jpg)) to navigate to the current location of a file. Note that you will be constrained to only navigating to files in the directory in which Jupyter was started or in any subdirectory below that. One disadvantage of this approach is that your work will be saved wherever that file currently resides. For instance, if you have downloaded a notebook from the internet into your Downloads folder, your work on that notebook will remain in the Downloads folder.

*   You can use drag-and-drop to copy any file into a directory that you are currently browsing using JupyterLab's **File Browser** (). To do this:

    *   Open the **File Browser** () in Jupyter and navigate to the directory where you want to work.

    *   In your operating system's file manager (e.g., Windows Explorer or Mac Finder), open the folder containing the file you want to copy.

    *   Position and resize the folder and your web browser's window so you can see both simultaneously.

    *   Click and hold on the Jupyter notebook file that you want to move. Then drag it onto the file list area of the **File Browser** (![](images/inline2.jpg)).

    *   When the Jupyter notebook is over JupyterLab's **File Browser** () panel, the outline of the **File Browser** panel will change to indicate that it is ready for you to drop the file. Release the mouse button or trackpad to copy the file into the selected directory.

    *   **Note that this makes a copy of the file from its original location.**

*   As an alternative to drag-and-drop, you can click on the upload icon (an arrow with a line under it) at the very top of the **File Browser** (![](images/inline2.jpg)) panel. This will bring up a file selector that you can use to copy a file from anywhere on your computer.

You can save your work by choosing Save Notebook in JupyterLab's File menu or by pressing the keyboard sequence listed next to that item in the menu. When you manually save your work in this way, Jupyter actually saves two copies of your work: it updates the .ipynb file that you see in the file list, and it also updates a *hidden* checkpoint file. When you are editing or running your notebook file, Jupyter will also autosave your work periodically – the default is every 120s. When Jupyter autosaves, it only updates the .ipynb file. If Jupyter crashes or you quit it without saving your notebooks, your last autosaved work will be what you see in the .ipynb files. However, you can always revert to the version you purposefully saved by using the Revert Notebook to Checkpoint item in the File menu.

When starting new Jupyter notebooks, their initial name will be “Untitled.ipynb”. You can easily rename your notebook in a couple of ways. First, you can choose the Rename Notebook… option from the file menu. As an alternative, you can right-click on the 14\. notebook in the left-hand **File Browser** (![](images/inline2.jpg)) panel and choose Rename. In both cases, be sure to change only the part of the notebook name that is in front of the .ipynb extension. Jupyter uses that file extension to recognize Jupyter notebook files.

Another common workflow in JupyterLab is to use an existing notebook as a starting point for a new notebook. Again, there are several ways to do this:

*   If you already have the existing notebook open, then you can save it under a new name by choosing Save Notebook As… from Jupyter's File menu and giving the notebook a new name. **Note that after you use this option, the notebook that is open in the main work area will be the notebook with the new name. You will no longer be working on the original notebook.**

*   You can also duplicate a notebook by right-clicking on the notebook's name in the **File Browser** (![](images/inline2.jpg)) panel on the left-hand side and choosing Duplicate. A copy of the notebook will be created with the name of the existing notebook appended with a suffix like -Copy1 before the .ipynb.

#### Jupyter magics

Code cells can also contain special instructions intended for JupyterLab itself, rather than the Python kernel. These are called *magics*, and a brief introduction to Jupyter magics is available at the website for *Foundations of Data Science with Python* at [fdsp.net/1-6](http://fdsp.net/1-6).

### 1.6.7 Getting Started in Python

In this section, I want to introduce a few Python concepts that will be used throughout the following chapters. A more general introduction to Python is available online at 15\. [fdsp.net/1-6](http://fdsp.net/1-6). For users who want to learn more about Python, the following resources are recommended:

*   *A Whirlwind Tour of Python* ([https://jakevdp.github.io/WhirlwindTourOfPython/](https://jakevdp.github.io/WhirlwindTourOfPython/)) by Jake VanderPlas is a free eBook that covers all the major syntax and features of Python.

*   Learn Python for Free ([https://scrimba.com/learn/python](https://scrimba.com/learn/python)) is a free 5-hour online introduction to Python (signup required).

*   The Python documentation includes a Python Tutorial: [https://docs.python.org/3/tutorial/](https://docs.python.org/3/tutorial/).

Python is an interpreted language, which means that when any Code cell in a Jupyter notebook is evaluated, the Python code will be executed. Any output or error messages will appear in a new output portion of the cell that will appear just after the input portion of the cell (that contains the Python code). At the bottom of the jupyter-intro.ipynb notebook, there is an empty cell where you can start entering Python code. If there is not already an empty cell there, click on the last cell and press Alt-Enter.

First, Python variables are dynamically typed, meaning that you do not have to specify what type of data they contain. Python variable names must start with a letter and consists of alpha-numeric characters and underscores (_). You can create a Python variable by assigning to it:

```
 x = 10
```

If we just want to see the value of a variable, we can evaluate a Jupyter cell containing the variable's name:

```
 x
```

```
 10
```

More generally, many Python statements return results, and if the last command in a cell returns results, these will appear in a special *output* part of the cell.

We often want to combine some fixed text and some variable output. To do this, we will use Python's print() command with *f*-strings, which were added to Python in version 3.6\. An *f*-string is a special string that is created by prefixing the first string-delimiter with the letter f. Any part of an *f*-string contained within curly braces {} will be evaluated before the string is used. For instance,

```
 print(f'The square of x is {x**2}')
```

```
 The square of x is 100
```

16.

#### Lists, Tuples, and Zero-based Indexing

We will often be creating Python representations of two types of linear algebra objects, vectors and matrices, that can be stored as indexed sets of numbers. We will often use a Python list object to pass the numbers that make up a vector or matrix to whichever class that we are using to represent that vector or matrix. A list is an ordered, mutable store of information; *mutable* means that the contents of a list can be changed. A Python list is indicated by enclosing the members in square brackets [ ], with items separated by commas. For example, the following code creates a list with four elements and then evaluates that list:

```
 c = [1, 2, 4, 8]
c
```

```
 [1, 2, 4, 8]
```

Elements in a list can be retrieved by passing the element index in square brackets after the variable name. Computer languages can usually be partitioned based on how they index the first element in a variable that has multiple elements. Python uses zero-based indexing, which means that the first element in an object with *n* elements has index 0, and the last element has index *n* − 1. The following code prints the first element (at index 0) and the last element (at index 3):

```
 print(c[0], c[3])
```

```
 1 8
```

Ranges of elements can be selected using [a:b] notation, where a is the first element to be selected and b-1 is the last element to be selected (so that [0:n] selects every element in a length n object. For example, if we use the range selector [1:3]] on c, we get:

```
 print(c[1:3])
```

```
 [2, 4]
```

More details and examples involving indexing are given in [Section 2.1](#chapter2.xhtml_sec2_1).

The Python tuple data type is closely related to the list type. Like lists, tuples are ordered collections of data, and indexing works in the same way. Unlike lists, tuples are *immutable*, which means that their contents cannot be changed after creation. A tuple is indicated in Python by enclosing its members in parentheses (). If there is only one element in a tuple, that element must be followed by a comma to distinguish that the parentheses are used to indicate a tuple rather than to indicate mathematical or logical grouping. In this book, tuples are primarily used for passing collections of parameters to certain functions. Although lists could be used for this purpose, tuples are more common, and so I have chosen to stick with that convention. Here is a tuple version of the list c:17\.

```
 ctup = (1, 2, 4, 8)
ctup
```

```
 (1, 2, 4, 8)
```

The following shows what happens when we use a range of the form [3:], which means from index 3 to the end. Since there are no members beyond index 3, a tuple with only one member is returned:

```
 ctup[3:]
```

```
 (8,)
```

#### Numerical Operations with NumPy

Almost all of our work on linear algebra will utilize the NumPy (usually pronounced “Numb Pie”) module, which contains many numerical functions. To use a module, you must import it into your Python working environment. We will use the standard convention of importing the NumPy module into the np namespace as follows:

```
 import numpy as np
```

To call a function from a namespace, we type the name of the namespace, followed by a period, followed by the name of the thing you are trying to access. For instance, the value of *π* is a constant object named pi in NumPy. Now that we have imported NumPy, we can access that value:

```
 print(np.pi)
```

```
 3.141592653589793
```

NumPy has many typical mathematical functions, which we can call using the np namespace:

```
 np.sin(np.pi / 4)
```

```
 0.7071067811865475
```

The NumPy class that we will use to represent vectors and matrices is the ndarray, or simply NumPy array. We can create a NumPy array from our list c by passing it as the sole argument to the function np.array():

```
 18\. cn = np.array(c)
cn
```

```
 array([1, 2, 4, 8])
```

NumPy arrays also use zero-based indexing, and we can retrieve elements from a NumPy array using the same type of square-bracket notation as for lists:

```
 cn[1:3]
```

```
 array([2, 4])
```

We will use NumPy arrays instead of Python lists because NumPy arrays have operators that work like vector and matrix operators, and NumPy offers many functions for working with matrices.

#### Linear Algebra Operations in PyTorch

PyTorch is an alternative to NumPy for most of the work considered in this book. PyTorch is a popular library for machine learning (ML), and many ML algorithms build on linear algebra techniques. Unlike NumPy, PyTorch is not installed by default in Anaconda. PyTorch can be installed from the QT Console (available from the Anaconda Navigator app) or from a terminal as:

```
 conda install pytorch::pytorch
```

From within JupyterLab, you can install PyTorch by running a code cell with the command above prepended with an exclamation mark:

```
 !conda install pytorch::pytorch
```

The installed library is called torch when importing, and the equivalent to NumPy's ndarray is PyTorch's tensor object. We can create a Python tensor from our list c as follows:

```
 import torch

ct = torch.tensor(c)
ct
```

```
 tensor([1, 2, 4, 8])
```

PyTorch tensor indexing is zero-based and works the same as for NumPy arrays:

```
 ct[1:3]
```

```
 19\. tensor([2, 4])
```

### Choosing Between NumPy Arrays and PyTorch Tensors

Both NumPy arrays and PyTorch tensors can represent vectors and matrices, and they share many similar operations. However, they are often used for different purposes and have different advantages:

*   NumPy arrays are designed for efficient numerical computing and data analysis. The key advantage of NumPy arrays is their simplicity and wide support in the data science ecosystem.

*   PyTorch tensors are specifically designed for machine learning, particularly deep learning. The main advantage of PyTorch tensors is their support of advanced features used in machine learning, such as the ability to run operations on GPUs.

#### Converting Between Arrays and Tensors

*   To convert a NumPy array to a PyTorch tensor: torch.tensor(numpy_array)

*   To convert a PyTorch tensor to a NumPy array: torch_tensor.numpy()

#### Objects and Methods

Python variables are more powerful than variables in many languages because they are actually *objects*. Python is an object-oriented programming language. This book does not generally use an object-oriented approach; however, you will need to know some fundamentals about **objects** and **classes**:

*   *Objects* are special data types that have associated *properties* and *methods* to work on those objects. Properties are values that are associated with an object. Properties of an object are accessed by giving the variable/object name, adding a period, and then specifying the property name. Methods are similar to functions, except they are specialized to the *object* to which they belong. Methods are called by giving the variable/object name, adding a period, specifying the method name, and then adding parentheses, with any arguments provided in parentheses.

*   A *class* is a template for an object that defines an object's properties and methods.

For example, NumPy arrays and vectors have a variety of methods. We can call the sum() method of the NumPy vector cn that we created previously:

```
 20\. cn.sum()
```

```
 15
```

#### Loading and Analyzing Data in Pandas

Because this book focuses on the application of linear algebra to data science, we will have the need to load, display, and perform some basic operations on data sets. Although we can load data files directly into NumPy arrays, I instead show how to load data through Python's Pandas library. Pandas is widely used for storing and manipulating small datasets, and Pandas is used for this in the companion book, *Foundations of Data Science with Python*. We will import the Pandas library into the pd namespace:

```
 import pandas as pd
```

Pandas is for working with tabular data, i.e., data that can be tabulated into rows and columns. We will generally store such data in a Pandas *dataframe*. A dataframe is similar to a spreadsheet or a database table. It is a two-dimensional structure in which each row corresponds to a single data point. Each column stores one variable or feature. Like tables in spreadsheets or databases, the columns can be labeled, and the rows can be indexed by consecutive integers or by the data in one of the columns.

Pandas has a read_csv() function for reading comma-separated values (CSV) files or tab-separated values (TSV) files, it has a read_excel() function for reading Microsoft Excel files, and it has many other functions for reading data from other statistical software, such as SAS and SPSS, along with functions to read many other file types. The following code reads a CSV file and stores its contents as a Pandas Dataframe object called brfss. Then the first five rows are displayed by using the head() method of the Dataframe class.

```
 brfss = pd.read_csv('https://www.fdsp.net/data/brfss21-hw.csv')
brfss.head()
```

|  | HTIN4 | WEIGHT2 |
| --- | --- | --- |
| **0** | 59.0 | 72.0 |
| **1** | 65.0 | 170.0 |
| **2** | 64.0 | 195.0 |
| **3** | 71.0 | 206.0 |
| **4** | 75.0 | 195.0 |

We can select data from a particular column by putting column name in square brackets after the variable name for the dataframe:21. brfss['HTIN4'].head()

|  | HTIN4 |
| --- | --- |
| **0** | 59.0 |
| **1** | 65.0 |
| **2** | 64.0 |
| **3** | 71.0 |
| **4** | 75.0 |

When accessing one column of a Pandas dataframe, the result is a Pandas Series object. A Pandas Series is similar to a Python list, but each item has its own index value, and the Series has many of the same methods as a dataframe. We will introduce additional Pandas methods and functions as we need them later in the book.

### Self-assessment questions

Interactive self-assessment questions are available at [la4ds.net/1-6](http://la4ds.net/1-6), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 1 to 6.](images/ufig1_4.jpg)

## 1.7 Chapter Summary

This chapter introduced the topics that will be covered in this book, as well as JuypterLab and Python, which are two of the main tools used throughout the book. JupyterLab is used to provide a computational notebook environment. These notebooks can combine programming code, text, graphics, and mathematics. We will use these to perform numerical operations, analyze data, and present results. Python is used because it is widely adopted by the data science and machine learning communities, as well as being a general-purpose programming language. Python has well-developed libraries for data science and many other applications, and we introduced a few of the libraries that we will use throughout this book.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/1-7](http://la4ds.net/1-7), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 1 to 7.](images/ufig1_5.jpg)22.

# 2Vectors and Vector Operation

DOI: [10.1201/9781032664088-2](https://doi.org/10.1201/9781032664088-2)

Vectors provide a way to collect and operate on multiple pieces of numerical data. In this chapter, I define vectors and introduce different ways to visualize vector data. Then I introduce the most common vector operations and their properties. The chapter ends with a discussion of vector projection, which introduces concepts of how we can approximate a vector as a scaled version of another vector. This builds the foundation for our work on transforming data in [Chapter 6](#chapter6.xhtml). Throughout, the concepts are demonstrated through examples using Python and the NumPy library.

## 2.1 Introduction to Vectors

Let's begin by providing a simple definition of a *vector*:

Vectors are often used to represent quantities in two-dimensional or three-dimensional Euclidean (regular geometric) space, in which case we can consider vectors to have both magnitude and direction. However, this book takes a much broader view of vectors. Vectors are used throughout science and engineering as a way to store and operate on collections of numerical phenomena. From a data science perspective, we will use vectors to store data points or data features.

We can consider vectors to be a collection of numbers indexed along a single axis. In [Chapter 3](#chapter3.xhtml), we will consider similar mathematical objects (matrices and tensors) for which the collections are indexed across multiple axes. We will call the number of indices the *order*:

23\. Thus, all vectors are of order one. For tensors, the order is also sometimes called the rank (although rank has another meaning that is covered in [Section 4.2](#chapter4.xhtml_sec4_2)) or degree.

To distinguish between vectors and single numerical values, we call the latter *scalars*:

Scalars are considered to be of order zero. As previously mentioned, vectors that represent quantities in Euclidean space can be considered to have both magnitude and direction, whereas a scalar has only a magnitude and sign. We will generally be dealing with scalars and vector components that come from the real line, which we denote by the symbol ℝ.

Vectors are usually represented mathematically as a column of numbers enclosed in large square brackets, like

$$\begin{array}{l} {\mathbf{u} = \begin{bmatrix} 0.75 \\ {- 1} \\ 1.75 \\ 2.5 \end{bmatrix}.} \end{array}$$(2.1)

To save space, we can also write a column vector like **u** = [0.75, −1, 1.75, 2.5]^⊤, where the superscript ^⊤ indicates that the vector should be “transposed” from a row to a column.

```
 import numpy as np

u = np.array([ 0.75, -1, 1.75, 2.5])
u
```

```
 24\. array([ 0.75, -1\.   ,   1.75,   2.5 ])
```

```
 u.ndim
```

```
 1
```

```
 import torch

u2 = torch.tensor(u)
u2
```

```
 tensor([ 0.7500, -1.0000,   1.7500,   2.5000], dtype=torch.float64)
```

```
 u2.ndim
```

```
 1
```

25\. A vector consists of *components* or *elements*:

We will later generalize vectors to allow the components to be variables that represent numbers.

For a vector **u**, we will denote its *i*th component by *u*[*i*]. Here, *i* is called the *index* of the component. Consistent with the use of zero-based indexing in Python, we will take the index of the first element as 0. However, the reader should be aware that in general math applications, the first index is often taken as 1.

```
 u[2]
```

```
 1.75
```

```
 u2[2]
```

```
 tensor(1.7500, dtype=torch.float64)
```

```
 26\. u2[2].item()
```

```
 1.75
```

```
 u[[1,2]]
```

```
 array([-1\.   ,   1.75])
```

```
 u[1:3]
```

```
 array([-1\.   ,   1.75])
```

```
 u[::2]
```

```
 array([0.75, 1.75])
```

27\. It is often helpful to find out how many elements a vector contains:

```
 np.size(u)
```

```
 4
```

```
 u.shape
```

```
 (4,)
```

```
 28\. u2.size()
```

```
 torch.Size([4])
```

```
 u2.shape
```

```
 torch.Size([4])
```

A vector of size *n* is called an *n*-dimensional vector, or simply an *n*-vector. The set of all *n*-vectors whose components can be any real number (i.e., each *x*[*i*] ∈ ℝ) is denoted by ℝ^(*n*).

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-1](http://la4ds.net/2-1), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 1.](images/ufig2_1.jpg)

## 2.2 Visualizing Vectors

Vectors are often visualized as displacements from a point, meaning an indication of movement from some starting point to an ending point. If no starting point is given, then the displacement is measured from the origin.

We are only going to plot 2-vectors in this book. For 2-vectors, the components of the vectors are interpreted as representing *x* and *y* displacements:

$$\begin{array}{l} {\mathbf{a} = \begin{bmatrix} a_{x} \\ a_{y} \end{bmatrix}.} \end{array}$$

One of the most common ways to illustrate 2-vectors is to draw each 2-vector as an arrow from the origin to the coordinates given in the vector. This is a special case of a *quiver plot*:

29\. In some applications, *quiver plot* is used to refer to plots where the vectors' locations are at points in a grid, and the vectors indicate some magnitude and direction associated with that location. For instance, such plots are used to illustrate fluid flows over surfaces. I will use the term *quiver plot* to refer to any plot that illustrates vectors as arrows.

The PlotVec library contains two functions for plotting vectors, plotvec() and plotvecR(). I will include parentheses after the function names to help distinguish them from the library name. Both functions have essentially the same purpose: plot one or more vectors as arrows. By default, the plotvec() function enforces an equal aspect ratio on the vector plot, which means that a unit of length will occupy the same amount of visual space in both the horizontal and vertical directions. This is often useful when trying to illustrate the relation among multiple vectors; however, we do not need to enforce equal aspect ratios for the plots in this section. We could pass the keyword argument square_aspect_ratio=False to plotvec(); however, a more concise alternative is to use the function plotvecR(), which uses a rectangular aspect ratio by default.

Assuming that you have installed the PlotVec library, import the plotvecR() function into your global namespace:

```
 30\. from plotvec import plotvecR
```

```
 a = np.array([2, 3])
plotvecR(a)
```

![Plot of a vector as an arrow on a set of x, y axes. The arrow starts at (0, 0) and ends with the arrow head at (2, 3).](images/ufig2_2.jpg)

Using this type of visualization, the vector has a direction and magnitude, as previously mentioned. The direction can be measured as the angle of the vector measured from the orientation of the positive *x*-axis, and the magnitude can be measured as the length of the vector. When plotted as an arrow, the vector is considered to have a *tail* and *head*:

31\. For our example, the tail is at the origin (0, 0). Thus, the displacement of (2, 3) results in the coordinates of the head of the vector being the same as the displacement: (2, 3). Thus, we draw the vector as an arrow from the tail at (0, 0) to the head at (2, 3), with the tip of the arrow at the head.

```
 b = np.array([1, -2])
plotvecR(a, b)
```

![Plot of two vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2,3). The other arrow is shown in red and starts at (0, 0) and ends with the arrow head at (1, negative 2).](images/ufig2_3.jpg)

**Exercise:** Create another vector **c**, and plot it with **a** and **b**. Vary the coordinates of **c** and see how that changes the figure.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-2](http://la4ds.net/2-2), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 2.](images/ufig2_4.jpg)

## 2.3 Applications

Vectors are used in many different ways. Below are some of the ways that vectors are used, along with an example of each type of use:

### Geometrical features, such as location in space or displacements between locations

Most of the target audience of this book will already be familiar with this use from physics classes. Vectors can be used to represent physical features of dynamical systems, such as position, velocity, and acceleration in two- or three-dimensional Euclidean space.32.

In [Fig. 2.1](#chapter2.xhtml_fig2_1), the vectors shown as arrows with solid lines represent the movement of a robot in a plane during two consecutive periods. The robot starts at the origin, which is the tail of the blue vector. It travels to the head of the blue vector during period 1\. Its starting position in period 2 is the same as the ending position in period 1, so the tail of vector 2 is located at the head of vector 1\. The head of vector 2 is the position of the robot at the end of period 2\. The arrow shown with a dashed line indicates the vector from the robot's initial position to its final position; later we will show that this vector is the sum of the two movement vectors.

![Plot of three vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The second arrow is shown in red and starts at (2, 3) and ends with the arrow head at (3, 1). The third arrow is shown using a green dashed line; it starts from (0, 0) and ends with the arrow head at (3, 1).](images/fig2_1.jpg)

Fig. 2.1: Two solid arrows represent vectors indicating movement of a robot over two consecutive periods. Dashed arrow represents vector pointing to final position of robot. [Return to text.⏎](#chapter2.xhtml_b2fig2_1)

### Multi-dimensional numerical data

We often represent a data set as a table. For instance, each row may represent one data point, and each column may represent one feature. If all of the data features are numeric or encoded as numerical values, then we can use vectors to represent such data in different ways. For instance, each data point can be represented as a vector, or the observed values for a particular feature can be represented as a vector.

```
 import pandas as pd

brfss = pd.read_csv('https://www.fdsp.net/data/brfss21-hw.csv')
brfss.head()
```

|  | **HTIN4** | **WEIGHT2** |
| --- | --- | --- |
| **0** | 59.0 | 72.0 |
| **1** | 65.0 | 170.0 |
| **2** | 64.0 | 195.0 |
| **3** | 71.0 | 206.0 |
| **4** | 75.0 | 195.0 |

```
 from plotvec import plotvec

for i in range(50):
  plotvec(brfss.iloc[i], color_offset=2*i, square_aspect_ratio=False,
          newfig=False)
plt.xlim(0,80)
plt.ylim(0,350)
plt.xlabel('Height (in)')
plt.ylabel('Weight (lbs)');
```

![Plot of 50 vectors as arrows on x, y axes. The x-axis is labeled “Height, in inches” and spans from 0 to 80\. The y-axis is labeled “Weight, in pounds” and spans from 0 to 350\. The arrows start at (0, 0) and all point in the upper-right direction. The arrows have different lengths and angles but generally toward approximately 70, 200.](images/ufig2_5.jpg)

```
 import matplotlib.pyplot as plt
```

```
 plt.scatter(brfss['HTIN4'][::100], brfss['WEIGHT2'][::100], 4, alpha=0.7)
plt.xlabel('Height (in)')
plt.ylabel('Weight (lbs)')
```

![Scatter plot of approximately 4000 points representing weight in pounds as a function of height in inches, forming a roughly elliptical shape that tilts to the upper right (major axis having a positive slope).](images/ufig2_6.jpg)

### Time-series data

Many data sets consists of observations of some phenomena over time, and these are called *time-series data*:

For instance, the daily closing price of a stock over the past year can be represented by a vector. Some other examples of time-series data include weather and climate data.

Is the climate changing? That is a complicated question that is outside of the scope of this book, but we can try to answer it on a small scale. Since I live in Florida, let's consider the research question, “Is the annual temperature changing over time in Miami-Dade County, Florida?”

```
 # Alternate site for accessing data:
# df = pd.read_csv('https://www.fdsp.net/data/miami-weather.csv', skiprows=4)
df=pd.read_csv('https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/'
               + 'county/time-series/FL-086/tavg/ann/5/'
               + '1895-2022.csv?base_prd=true&begbaseyear=1895&endbaseyear=2022',
               skiprows=4)
df.head()
```

|  | **Date** | **Value** | **Anomaly** |
| --- | --- | --- | --- |
| **0** | 189512 | 73.6 | −1.1 |
| **1** | 189612 | 73.9 | −0.8 |
| **2** | 189712 | 74.6 | −0.1 |
| **3** | 189812 | 74.4 | −0.3 |
| **4** | 189912 | 74.7 | −0.0 |

```
 df['Year'] = df['Date'] // 100
df.head()37\. 
```

|  | **Date** | **Value** | **Anomaly** | **Year** |
| --- | --- | --- | --- | --- |
| **0** | 189512 | 73.6 | −1.1 | 1895 |
| **1** | 189612 | 73.9 | −0.8 | 1896 |
| **2** | 189712 | 74.6 | −0.1 | 1897 |
| **3** | 189812 | 74.4 | −0.3 | 1898 |
| **4** | 189912 | 74.7 | −0.0 | 1899 |

```
 plt.scatter(df['Year'], df['Value'], 15)
plt.xlabel('Year')
plt.ylabel('Annual temperature ($^\circ$F)')
```

![Scatter plot of points that show a general increasing trend from left to right. The x-axis is labeled “Year” and goes from 1900 to 2020\. The y-axis is labeled “Annual temperature, in Fahrenheit”.](images/ufig2_7.jpg)

### Distributional data

Vectors may be used to indicate distributions or allocations across categories. For example, an investor's current net worth across different categories (such as stocks, bonds, and real estate) can be represented as a vector. In some cases, we are interested in the proportional allocations, which we can get by dividing the un-normalized distributions by the sum of the 38\. entries in the vector.

```
 dow = pd.read_csv('https://www.fdsp.net/data/dowjones-112624.csv')
dow.head()
```

|  | **Company** | **Symbol** | **Weight** | **Price** |
| --- | --- | --- | --- | --- |
| **0** | UnitedHealth Group Incorporated | UNH | 8.315803 | 606.79 |
| **1** | Goldman Sachs Group Inc. | GS | 8.277370 | 605.50 |
| **2** | Home Depot Inc. | HD | 5.884052 | 429.52 |
| **3** | Microsoft Corp | MSFT | 5.748436 | 427.99 |
| **4** | Caterpillar Inc | CAT | 5.568073 | 407.83 |

```
 weights = dow['Weight'].to_numpy()
np.round(weights, 1)
```

```
 array([8.3, 8.3, 5.9, 5.7, 5.6, 5.5, 4.7, 4.3, 4.2, 4.1, 4\. , 3.6, 3.4,
       3.2, 3.2, 3.1, 2.8, 2.4, 2.2, 2.1, 2.1, 1.9, 1.8, 1.6, 1.4, 1.2,
       1.1, 0.9, 0.8, 0.6])
```

```
 39\. np.sum(weights[:5])
```

```
 33.793734
```

```
 plt.bar(dow[:5]['Symbol'], dow[:5]['Weight'])
plt.xlabel('Stock Symbols')
plt.ylabel('Proportion (%)')
plt.title('Proportion of Dow Jones Industrial Average; Top 5 Stocks');
```

![Bar plot with title “Proportion of Dow Jones Industrial Average; Top 5 Stocks”. The plot has five bars that decrease from left to right. The x-axis is labeled “Stock Symbols” and the y-axis is labeled “Proportion, in percent”. The first two bars are for U N H and G S and are slightly above 8 percent. The next three bars are labeled H D, M S F T, and C A T and are around 5.8 percent.](images/ufig2_8.jpg)40.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-3](http://la4ds.net/2-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 3.](images/ufig2_9.jpg)

## 2.4 Special Vectors

Below are several types of vectors that are common enough to have their own names and notations.

We will denote the zero vector of size *n* by 0[*n*]. For example,

$$\begin{array}{l} {0_{5} = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 0 \\ 0 \end{bmatrix}.} \end{array}$$

We can create a zero vector in NumPy by passing the desired size to np.zeros(). Thus we can create a Numpy representation of 0[5] as

```
 zeros5 = np.zeros(5)
print(zeros5)
```

```
 [0\. 0\. 0\. 0\. 0.]
```

We will denote the ones vector of size *n* by 1[*n*]. We can create a ones vector in NumPy by passing the desired vector size to np.ones():

```
 np.ones(5)
```

```
 array([1., 1., 1., 1., 1.])41\. 
```

For a given size *n*, we denote the standard unit vector with element *i* equal to 1 by **e**[*i*].

For example, the three standard unit vectors of dimension 3 are:

$$\begin{array}{l} {\mathbf{e}_{0} = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix},\mathbf{e}_{1} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix},\text{and}\mathbf{e}_{2} = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}.} \end{array}$$(2.2)

In NumPy, we can create a standard unit vector by creating a zeros vector of the same size and then setting one desired component to 1\. For instance, we can create a NumPy representation of **e**[2] as

```
 e2 = np.zeros(3)
e2[2]=1
print(e2)
```

```
 [0\. 0\. 1.]
```

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-4](http://la4ds.net/2-4), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 4.](images/ufig2_10.jpg)

## 2.5 Vector Operations

One of the main reasons to use vectors is that they enable simple notation for, and implementation of, a variety of mathematical operations for collections of numerical data. In this section, we consider these operations and their visualization.

Let's start by loading the plotvec() function and visualizing two vectors,

$$\begin{array}{ll} \mathbf{a} & {= \lbrack 2,3\rbrack^{\top},\text{and}} \\ \mathbf{b} & {= \lbrack 1, - 2\rbrack^{\top}.} \end{array}$$

```
 import numpy as np
from plotvec import plotvec

a = np.array([2, 3])
b = np.array([1, -2])

42\. plotvec(a, b,
        labels = ['$\mathbf{a} = [ 2,3]^T$',
                     '$\mathbf{b} = [ 1, -2]^T$'],
        legendloc='upper left', square_aspect_ratio=False)
```

![Plot of two vectors as arrows on x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The other arrow is shown in red and starts at (0, 0) and ends with the arrow head at (1, negative 2). There is a legend that gives the math formulas for the two arrows as a equals [2, 3] superscript T and b equals [1, negative 2] superscript T.](images/ufig2_11.jpg)

### 2.5.1 Vector Addition

Vector addition is one of the easiest operations because it is just component-wise addition:

We can visualize the sum of a series of vectors as the displacement achieved from the consecutive (chained) displacement of the vectors, where the head of each vector serves as the tail of the next vector in the series. The plotvecR() function will chain vectors in this way if given the keyword argument chain=True:

```
 plotvecR(a, b, chain=True)
```

![Plot of two vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The other arrow is shown in red and starts at (2, 3) and ends with the arrow head at (3, 1).](images/ufig2_12.jpg)

43\. The plotvecR() function can also plot the vector from the original tail to the final head if we specify the plotsum=True parameter:

```
 plotvecR(a, b, chain=True,   plotsum=True)
```

![Plot of three vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The second arrow is shown in red and starts at (2, 3) and ends with the arrow head at (3, 1). The third arrow is shown using a green dashed line; it starts from (0, 0) and ends with the arrow head at (3, 1).](images/ufig2_13.jpg)

For NumPy vectors, the addition operator + performs vector addition. Let c be the vector sum of a and b. Then:

```
 c = a + b
c
```

```
 array([3, 1])
```

Since vector addition is just scalar addition for each component, and scalar addition is commutative (is unaffected by order), vector addition is also commutative. We can check this for our example vectors:

```
 44\. b + a
```

```
 array([3, 1])
```

Compare the dashed line above, representing the result of “chaining” vectors a and b with the plot of a+b shown in the following figure; I set the limits of the axes to be the same as for the chained vectors:

```
 import matplotlib.pyplot as plt

plotvecR(a + b)
plt.xlim(-1, 4)
plt.ylim(-1, 4)
```

![Plot of a vector on x, y axes. The arrow starts at (0, 0) and ends with the arrow head at (3, 1).](images/ufig2_14.jpg)

Note that if we change the order of the chained vectors, we still get the same vector from the origin to the head of the second vector. The following figure shows the result when we first draw vector b and then chain a onto the head of b:

```
 plotvecR(b, a, newfig=False, chain=True, plotsum=True)
```

![Plot of three vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (1, negative 2). The second arrow is shown in red and starts at (1, negative 2) and ends with the arrow head at (3, 1). The third arrow is shown using a green dashed line; it starts from (0, 0) and ends with the arrow head at (3, 1).](images/ufig2_15.jpg)

45\. We can sometimes use Python lists in place of NumPy vectors. However, the + operator will not do component-wise addition on Python lists:

```
 g = [1, 2]
h = [-3, 4]
print(g + h)
```

```
 [1, 2, -3, 4]
```

(The + operator **concatenates** lists.)

#### 2.5.1.1 Properties of Vector Addition

Because vector addition is component-wise scalar addition, it inherits many of its properties from scalar addition:

*   *Commutative*: **a** + **b** = **b** + **a**

*   *Associative*: (**a** + **b**) + **c** = **a** + (**b** + **c**)

*   *Identity*: The zero vector is the identity for vector addition: **a** + 0 = **a**

### 2.5.2 Sum of Elements of a Vector

In data science, we often want to sum the data contained in a vector. If **u** is a *n*-vector, then mathematically, the sum of the elements of **u** would be written as

$$\begin{array}{l} {\sum\limits_{i = 0}^{n - 1}u_{i}.} \end{array}$$

(Later in this section, we will introduce another approach for finding the sum using a type of vector-vector multiplication.)

In Python, we can get the sum of the elements in **u** using np.sum() or the built-in sum() method of a NumPy vector:46\.

```
 u = np.array( [1, -3, 4, 10] )
np.sum(u)
```

```
 12
```

```
 u.sum()
```

```
 12
```

### 2.5.3 Scalar-Vector Multiplication (Scaling)

In scalar-vector multiplication, a vector is multiplied by a scalar (a number). This is achieved by multiplying every component of the vector by the scalar:

In NumPy, we can multiply a scalar by a vector using the usual * multiplication symbol:

![Plot of two vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The other arrow is shown in red and overlays the first arrow; it is in the exact same direction but has one-half the length of the blue arrow. The red arrow starts at (0, 0) and ends with the arrow head at (1, 1.5).](images/ufig2_16.jpg)

```
 a1 = 0.5 * a
print(f'a = {a},   0.5*a = {a1}')
plotvecR(a, a1, labels=['$\mathbf{a}$', '$0.5 \mathbf{a}$'])
```

```
 a = [2 3],   0.5*a = [1\.   1.5]
```

```
 47\. b1 = 3 * b
print(f'b = {b},   3*b = {b1}')

# I swapped the order so that the vector b will not
# be hidden by the vector 3b
plotvecR(b1, b, labels=['3$\mathbf{b}$', ' $\mathbf{b}$'])
```

```
 b = [ 1 -2],   3*b = [ 3 -6]
```

![Plot of two vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (3, negative 6). The other arrow is shown in red and overlays the first arrow; it is in the exact same direction but has one-third the length of the blue arrow. The red arrow starts at (0, 0) and ends with the arrow head at (1, negative 2).](images/ufig2_17.jpg)

Note that multiplying a vector by a positive scalar yields an output vector that is in the **same direction as the original vector**, but its length has been changed in a way that depends on the value of the scalar. Let's consider the effect of negative scalars:

![Plot of two vectors shown as arrows on a set of x, y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (2, 3). The other arrow is shown in red and points in the opposite direction as the blue arrow and has half the length. The red arrow starts at (0, 0) and ends with the arrow head at (negative 1, negative 1.5).](images/ufig2_18.jpg)

```
 a2 = -0.5 * a
print(f'a = {a},   -0.5*a = {a2}')
plotvecR(a, a2, labels=['$\mathbf{a}$', '$-0.5 \mathbf{a}$'])
```

```
 a = [2 3],   -0.5*a = [-1\.   -1.5]
```

```
 48\. b2 = -3 * b
print(f'b = {b},   -3*b = {b2}')
plotvecR(b, b2, labels=['$\mathbf{b}$', '-3$\mathbf{b}$'] )
```

```
 b = [ 1 -2],   -3*b = [-3   6]
```

![Plot of two vectors shown as arrows on a set of x ,y axes. One arrow is shown in blue and starts at (0, 0) and ends with the arrow head at (1, negative 2). The other arrow is shown in red and points in the opposite direction as the blue arrow and has three times the length. The red arrow starts at (0, 0) and ends with the arrow head at (negative 3, 6).](images/ufig2_19.jpg)

Multiplying by a negative scalar yields a vector that is in the **opposite direction** as the original vector. The length of the new vector is controlled by the scalar's magnitude (i.e., absolute value). For either scalar with magnitude 0.5, the new vector is *shorter* than the original vector. For either scalar with magnitude 3, the new vector is longer than the original vector.

In general, if **u** is a vector and *α* is a scalar, then:

*   if |*α*| < 1, then *α***u** will be shorter than **u**,

*   if |*α*| = 1, then *α***u** will be the same length as **u**, and

*   if |*α*| > 1, then *α***u** will be longer than **u**.

49\. The details of how to show this have to wait until we define the length of a vector later in this section.

In NumPy, scalar-vector multiplication is considered to be *broadcasting*:

In this instance, the scalar is treated as an array with a single element. Under broadcasting, the scalar is repeated to match the size of the vector, and then the two vectors are multiplied component-wise. (This type of multiplication of vectors is called a Hadamard product and is discussed more below.)

Readers interested in learning more about broadcasting can read the NumPy documentation on broadcasting: [https://numpy.org/doc/stable/user/basics.broadcasting.html](https://numpy.org/doc/stable/user/basics.broadcasting.html).

#### Properties of Scalar Multiplication

Since scalar-vector multiplication is component-wise multiplication by a scalar, it inherits the properties below from normal multiplication of real scalars.

If **u** and **v** are vectors of the same size, and *α* is a real scalar, then these properties hold:

*   *Commutative*: *α***u** = **u***α*. It does not matter whether the multiplying scalar is on the right or left of the vector.

*   *Associative*: If *α* and *β* are scalars, then (*α**β*)**u** = *α*(*β***u**). If multiplying by two scalars, we will get the same result if we do the scalar-scalar multiplication first or the scalar-vector multiplication first.

*   *Distributive over scalar addition*: (*α* + *β*)**u** = *α***u** + *β***u** and **u**(*α* + *β*) = **u***α* + **u***β*

*   *Distributive over vector addition*: *α*(**u** + **v**) = *α***u** + *α***v**

### 2.5.4 Vector Subtraction

We can combine vector addition and scalar-vector multiplication to define vector subtraction. We define **b** − **a** as **b** + (−1)**a**, which yields

$$\begin{array}{l} {\mathbf{b} - \mathbf{a} = \sum\limits_{i = 1}^{n - 1}(b_{i} - a_{i}).} \end{array}$$

If we let **c** = **b** − **a**, then we can also write **b** = **a** + **c**, so **c** is the vector that needs to be added to **a** for the result to be **b**. For example, [Fig. 2.2](#chapter2.xhtml_fig2_2) shows the relations for some example vectors **a**, **b**, and **b** − **a**.

![Plot of three vectors shown as arrows on a set of x, y axes. One arrow is labeled “a” and is shown in blue. It starts at (0, 0) and ends with the arrow head at (2, 3). The second arrow is labeled “b” and is shown in green. It starts at (0, 0) and ends with the arrow head at (1, negative 2). The third arrow is labeled “b minus a” and is shown in red; it starts from (2, 3) and ends with the arrow head at (1, negative 2).](images/fig2_2.jpg)

Fig. 2.2: Figure showing the relation among example two-vectors **a** and **b** and the difference vector **b** − **a**. [Return to text.⏎](#chapter2.xhtml_b2fig2_2)

The vector **a** − **b** is the negative of the vector **b** − **a**. Thus both have the same length. The closer that **a** and **b** are to each other, the smaller the length of the difference will be.50.

### 2.5.5 Component-wise Vector Multiplication: The Hadamard Product

Component-wise multiplication of vectors is also known as the Hadamard or Schur product:

Because there are different types of vector multiplication, we need different symbols to distinguish among them. Here we use the symbol ⊙ to indicate component-wise multiplication. (Note that the symbol ∗ that is used for multiplication in many computer languages is not used to indicate multiplication in written mathematics.) When printing from Python, we can use the Unicode character 2299\. Here we define a string odot containing this Unicode character:

```
 odot = '\u2299'
```

Then we can use f-strings to write out a product like **u** ⊙ **y** as

```
 print(f'u {odot} v')
```

```
 u ⊙ v
```

51. Component-wise multiplication is relatively uncommon in mathematics; in fact, there is no standard notation for this operation. However, it is a useful building block for other operations and is easy to implement in NumPy. Somewhat confusingly, even though ∗ is not used to indicate multiplication in written mathematics, the standard Python multiplication operator * performs component-wise multiplication:

```
 g = np.array( [1, 2] )
h = np.array( [-3, 4] )
print(f'g {odot} h = {g * h}')
```

```
 g   h = [-3   8]
```

#### Properties of Hadamard Product

Because the Hadamard product is just a collection of pairwise scalar multiplications across all the elements in two vectors, it takes on properties of scalar multiplication, such as being commutative and distributive across addition:

*   *Commutative*: **a** ⊙ **b** = **b** ⊙ **a**

*   *Associative with scalar multiplication*: (*γ***a**) ⊙ **b** = *γ*(**a** ⊙ **b**)

*   *Distributive across vector addition*: (**a** + **b**) ⊙ **c** = **a** ⊙ **c** + **b** ⊙ **c**

#### Special cases:

```
 c= np.array([5,7,9])
z3 = np.zeros(3, dtype=int)

print(f'c {odot} z3    = {c * z3}')
```

```
 c ⊙ z3   = [0 0 0]
```

```
 ones3 = np.ones(3, dtype=int)

print(f'c {odot} ones3 = {c * ones3}')
```

```
 52\. c ⊙  ones3 = [5 7 9]
```

```
 e2= np.array([0,1,0])

print(
f'c {odot} e2 = {c * e2}')
```

```
 c ⊙  e2 = [0 7 0]
```

```
 print(f'c = {c}')
print(f'c {odot} c = {c * c}')
```

```
 c = [5 7 9]
c ⊙ c = [25 49 81]
```

```
 print(f'c ** 2 = {c ** 2}')
```

```
 c ** 2 = [25 49 81]
```

### 2.5.6 53\. Vector-Vector Multiplication: Dot Product

The most common form of multiplication between vectors is called the *inner product* or *dot product*. The input is two vectors of the same length, and the output is a scalar:

Inner product is a concept that can be applied more broadly than to just vectors and can also be denoted using other notation, such as ⟨**u**, **v**⟩.

We use the ⋅ symbol (a “dot”) for the dot product to distinguish it from component-wise multiplication, which uses ⊙. To print the “dot” sign in Python, we can use the Unicode character 0xB7. Let's create a variable called dot that contains this unicode value:

```
 dot = '\u00B7'
```

The following will print the equivalent of **u** ⋅ **v** in Python:

```
 print(f'u{dot}v')
```

```
 x · y
```

```
 g = np.array( [1, 2] )
h = np.array( [-3, 4] )

gh = g * h

g_dot_h = np.sum(gh)

print(f'g{dot}h   = {g_dot_h}')
```

```
 54\. g · h  = 5
```

We can perform the dot product directly using Python's matrix multiply operator, which uses the @ (read “at”) symbol.

```
 print(f'g{dot}h   = {g @ h}')
```

```
 g · h  = 5
```

### 2.5.7 Properties of Dot Product

Because dot product is just the Hadamard product followed by a summation operation, it inherits all of the properties of the Hadamard product:

*   *Commutative*: **a** ⋅ **b** = **b** ⋅ **a**

*   *Associative with scalar multiplication*: (*γ***a**) ⋅ **b** = *γ*(**a** ⋅ **b**)

*   *Distributive across vector addition*: (**a** + **b**) ⋅ **c** = **a** ⋅ **c** + **b** ⋅ **c**

#### Special examples:

```
 c= np.array([5,7,9])
z3 = np.zeros(3, dtype=int)

print(f'c{dot}z3 = {c @ z3}')
```

```
 c · z3 = 0
```

```
 55\. ones3 = np.ones(3, dtype=int)

print(f'c {dot} ones3 = {c @ ones3}')
print(f'sum(c) = {np.sum(c)}')
```

```
 c · ones3 = 21
sum(c) = 21
```

```
 e2 = np.array([0,1,0])

print( f'c{dot}e2 = {c @ e2}')
```

```
 c · e2 = 7
```

```
 div3 = np.ones(3)/3
print(div3)
```

```
 [0.33333333 0.33333333 0.33333333]
```

```
 print(f'The dot product of c with a vector of (1/3) values is {div3 @ c:.3f}')
print(f'The average of the values in c using np.mean() is {np.mean(c): .3f}')
```

```
 56\. The dot product of c with a vector of (1/3) values is 7.000
The average of the values in c using np.mean() is   7.000
```

```
 print(f'c = {c}')
print(f'c {odot} c = {c * c}')
print(f'c{dot}c = {c @ c}')
```

```
 c = [5 7 9]
c ⊙ c = [25 49 81]
c · c = 155
```

For vectors, the inner product operation is the dot product, and the norm squared of a vector **u** is  ∥ **u**∥² = **u** ⋅ **u**.

### 2.5.8 Length or Magnitude of a Vector

Consider again the vector **a** = [2, 3]^⊤, shown in [Fig. 2.3(a)](#chapter2.xhtml_fig2_3). Then **a** is the hypotenuse of a right triangle with sides 2 and 3, as shown in [Fig. 2.3(b)](#chapter2.xhtml_fig2_3). Let *ℓ*[*a*] denote the length of **a**. By the Pythagorean theorem,

![The concept of vectors in two-dimensional space is illustrated using coordinate axes.](images/fig2_3.jpg) <details id="kfig2_3"><summary>Long Description for Figure 2.3</summary> 

A plot of a vector shown as an arrow on x, y axes. The arrow starts at (0, 0) and ends with the arrow head at (2, 3). A plot of three vectors shown as arrows on x, y axes. A blue arrow starts at (0, 0) and ends with the arrow head at (2, 3). The blue arrow forms the hypotenuse of a right triangle with sides formed by the two other vectors. A red vector starts at (0, 0) and has its arrow head at (2, 0). A green vector starts at (2, 0) and has its arrow head at (2, 3).</details> 

Fig. 2.3: Example vector **a** and its interpretation as the hypotenuse of a right triangle with sides determined by its coordinates. [Return to text.⏎](#chapter2.xhtml_b2fig2_3)

$$\begin{array}{l} {\ell_{a}^{2} = 2^{2} + 3^{2},} \end{array}$$

or

$$\begin{array}{l} {\ell_{a} = \sqrt{2^{2} + 3^{2}}.} \end{array}$$

57\. For any 2-vector **b** = [*b*[0], *b*[1]], the same mathematical approach will give the length *ℓ*[*b*] as

$$\begin{array}{l} {\ell_{b} = \sqrt{b_{0}^{2} + b_{1}^{2}}.} \end{array}$$

The argument inside the square root is simply the norm-squared of **b**, so we can write

$$\begin{array}{l} {\ell_{b} = \sqrt{\parallel \mathbf{b} \parallel^{2}},} \end{array}$$

which we can simplify to

$$\begin{array}{l} {\ell_{b} = \parallel \mathbf{b} \parallel .} \end{array}$$

The length of the vector **b** is the norm of **b**. The norm of any mathematical object that has an associated inner product operation is defined below:

58\. For an *n*-vector **b**, the norm is

$$\begin{array}{ll} \left\| \mathbf{b} \right\| & {= \sqrt{\mathbf{b} \cdot \mathbf{b}}} \\ & {= \sqrt{\sum\limits_{i = 0}^{n - 1}b_{i}^{2}},} \end{array}$$

which is the length of the vector, even if **b** has more than two dimensions.

```
 print(f'|a| = {np.sqrt(a[0]**2 + a[1]**2): .2f}')
```

```
 |a| =   3.61
```

```
 print(f'||a|| = {np.sqrt(a @ a): .2f}')
```

```
 ||a|| =   3.61
```

```
 print(f'||a|| = {np.linalg.norm(a): .2f}')
```

```
 ||a|| =   3.61
```

When using PyTorch tensors to represent vectors, use the torch.linalg.vector_norm() function to find the vector norm. However, this function only works on floating point or complex tensors. If you try to use it on a tensor with integer values it will throw an error:

```
 import torch
a2 = torch.tensor(a)
torch.linalg.vector_norm(a2)
```

```
 59\. ---------------------------------------------------------------------------
RuntimeError                              Traceback (most recent call last)
Cell In[90], line 3
      1 import torch
      2 a2 = torch.tensor(a)
----> 3 torch.linalg.vector_norm(a2)

RuntimeError: linalg.vector_norm: Expected a floating point or complex tensor
as input. Got Long
```

You can easily convert a PyTorch integer tensor to a float tensor by multiplying it by 1.0 to resolve this issue:

```
 torch.linalg.vector_norm(1.0 * a2)
```

```
 tensor(3.6056)
```

```
 a1 = 0.5 * a
plotvec(a, a1, labels=['$\mathbf{a}$', '$0.5 \mathbf{a}$'])
```

![Plot of two vectors on x, y axes. A blue arrow starts at (0, 0) and ends with the arrow head at (2, 3). A red vector is overlaid on top of the blue vector. The red vector has the same direction as the blue vector but is one-half the length. The red vector starts at (0, 0) and ends with its arrow head at (1, 1.5). A legend indicates that the blue vector is a and the red vector is 0.5 a.](images/ufig2_20.jpg)

```
 w = 0.5*a
print(f'||a|| = {np.linalg.norm(a)}')
print(f'||0.5a|| = {np.linalg.norm(w)}')
```

```
 ||a|| = 3.605551275463989
||0.5a|| = 1.8027756377319946
```

#### Normalizing a Vector

Consider what happens if we divide a vector by its norm:

$$\begin{array}{ll} {\parallel \overset{\sim}{\mathbf{a}} \parallel} & {= \left\| \frac{\mathbf{a}}{\parallel \mathbf{a} \parallel} \right\|} \\ & {= \frac{1}{\parallel \mathbf{a} \parallel}\left\| \mathbf{a} \right\|} \\ & {= 1,} \end{array}$$

where the second line follows from the fact that 1/ ∥ **a**∥ is a constant, so we can factor it out of the norm. We say that $\overset{\sim}{\mathbf{a}}$ is a *unit vector*:

### 2.5.9 Distance between Vectors

We define the distance between two *n*-vectors as follows:61\.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-5](http://la4ds.net/2-5), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 5.](images/ufig2_21.jpg)

## 2.6 Vector Correlation and Projection

In this section, I introduce some important math related to representing one vector in terms of another vector. In [Chapter 6](#chapter6.xhtml), we generalize this to the problem of representing a vector given a collection of other vectors.

### 2.6.1 Vector Correlation

In the field of Statistics, Pearson's correlation is a metric that quantifies the extent that two features can be characterized by a linear relationship. It is a bounded metric that takes a maximum absolute value of 1, when either of the features can be calculated as a linear function of the other. When the sign of Pearson's correlation coefficient is positive, the two features “move together”: larger values of one of the features is generally associated with larger values of the other feature. When the sign of Pearson's correlation coefficient is negative, the opposite is true.

We would like to develop a correlation metric for vectors that is similar to Pearson's correlation for data. Ideally, we would like vector correlation to satisfy the following:

*   The vector correlation is 1 when the vectors point in the same direction.

*   The vector correlation is -1 when the vectors point in the opposite direction.

*   The vector correlation is 0 when the vectors are orthogonal in some sense.

To find such a relation, we start with an observation about vectors in ℝ². Consider again the vectors **a**, **b**, and **b** − **a** in [Fig. 2.2](#chapter2.xhtml_fig2_2). To simplify the notation, let **c** = **b** − **a**. Let *θ* denote the angle between **a** and **b**. Then the Law of Cosines provides a relation for solving for  ∥ **c**∥²:

 ∥ **c**∥² =  ∥ **a**∥²+ ∥ **b**∥² − 2 ∥ **a** ∥  ∥ **b** ∥ cos *θ*.(2.3)

We can also use the properties of the norm-squared and dot product to write

$$\begin{array}{ll} {\parallel \mathbf{c} \parallel^{2}} & {= \left( \mathbf{b} - \mathbf{a} \right) \cdot \left( \mathbf{b} - \mathbf{a} \right)} \\ & {= \mathbf{b} \cdot \mathbf{b} - \mathbf{b} \cdot \mathbf{a} - \mathbf{a} \cdot \mathbf{b} + \mathbf{a} \cdot \mathbf{a}} \\ & {= \parallel \mathbf{a} \parallel^{2} + \parallel \mathbf{b} \parallel^{2} - 2\mathbf{a} \cdot \mathbf{b}.} \end{array}$$(2.4)

62\. Comparing (2.3) and (2.4), we see that

**a** ⋅ **b** =  ∥ **a**∥  ∥ **b** ∥ cos *θ*,(2.5)

where *θ* is the angle between **a** and **b**. (The case where *θ* = 0 has to be handled separately, but the result is the same.)

Now note the following properties of cos *θ*:

*   cos *θ* = 1 if *θ* = 0; i.e., if **a** and **b** point in the exact same direction.

*   cos *θ* = −1 if *θ* = *π*; i.e., if **a** and **b** point in the exact opposite direction.

*   cos *θ* = 0 if *θ* = ±*π*/2; i.e., if **a** and **b** are orthogonal (perpendicular).

Rewriting (2.5), we have

$$\cos\theta = \frac{\mathbf{a} \cdot \mathbf{b}}{\parallel \mathbf{a} \parallel \, \parallel \mathbf{b} \parallel}.$$(2.6)

We use this to define a vector correlation metric that holds for any *n*-vectors:

Using (2.6), we can define the angle between two vectors as shown in the following definition.

This formula for the angle holds for *n*-vectors even if *n* > 2.

Note that if the vectors are orthogonal, then *θ* = ±90^∘. But we can see that cos *θ* = 0 occurs if and only if **a** ⋅ **b** = 0. Thus, we define *orthogonal vectors* as:

63\. A special case of orthogonal vectors is if the vectors also have unit norm. Then the vectors are called *orthonormal*:

Vector correlation has properties that are similar to those of Pearson's correlation, but the connection is actually much deeper than that. First, let's write vector correlation in terms of the arithmetic operations on the elements of **a** and **b**:

$$\begin{array}{ll} r & {= \frac{\sum\limits_{i}a_{i}b_{i}}{\sqrt{\sum\limits_{i}a_{i}^{2}}\sqrt{\sum\limits_{j}b_{j}^{2}}}.} \end{array}$$

If we treat **a** and **b** as vectors of data features, the Pearson's correlation coefficient is defined as

$$\begin{array}{ll} \rho_{ab} & {= \frac{\text{Cov}(\mathbf{a},\mathbf{b})}{\sigma_{a}\sigma_{b}}} \\ & {= \frac{\frac{1}{N - 1}\sum\limits_{i}(a_{i} - \overset{―}{\mathbf{a}})(b_{i} - \overset{―}{\mathbf{b}})}{\sqrt{\frac{1}{N - 1}\sum\limits_{i}(a_{i} - \overset{―}{\mathbf{a}})^{2}}\sqrt{\frac{1}{N - 1}\sum\limits_{j}(b_{j} - \overset{―}{\mathbf{b}})^{2}}}.} \end{array}$$

For the special case $\overline{\mathbf{a}} = \overline{\mathbf{b}} = 0$, this simplifies to

$$\begin{array}{ll} \rho_{ab} & {= \frac{\sum\limits_{i}a_{i}b_{i}}{\sqrt{\sum\limits_{i}a_{i}^{2}}\sqrt{\sum\limits_{j}b_{j}^{2}}}.} \end{array}$$

So, **vector correlation** and **Pearson's correlation** have the same exact form if the elements of each vector average to zero. (This will occur if we subtract off the average of the elements of each vector before calculating the vector correlation.)

### 2.6.2 Projecting a Vector Onto Another Vector

Consider the problem of taking a vector **b** and writing it as a linear combination of some known vectors **a**[0], **a**[1], **a**[*m* − 1]. Then one of the first goals might be to determine how much of the vector **b** is in the direction of each representation vector **a**[*i*].

Consider the example vectors **b** and **a**[*i*] shown in [Fig. 2.4](#chapter2.xhtml_fig2_4). If we want to determine how much of **b** is in the direction of **a**[*i*], we can draw a vector along **a**[*i*] and define the error as the length of the line from the head of that vector to the head of **b**. Three such error lines are shown as the red dotted and solid lines in [Fig. 2.5](#chapter2.xhtml_fig2_5). From inspection, the shortest error line is the one that is orthogonal to **a**[*i*], which is shown by the solid line.

![Image of two vectors drawn as arrows. A blue vector labeled a i points up and to the right. A red vector, shown with a dashed line, points up and to the left. The angle between the two vectors is indicated by an arc that is labeled theta.](images/fig2_4.jpg)

Fig. 2.4: Example vector **b** and a representation vector **a**[*i*]. [Return to text.⏎](#chapter2.xhtml_b2fig2_4)

![Image of two vectors drawn as arrows. A blue vector labeled a i points up and to the right. A red vector, shown with a dashed line, points up and to the left. A line perpendicular is drawn from a point on the vector a i to the head of the vector b such that the line is perpendicular to a i. The length from the tail of a i to that point on a i that creates the perpendicular line is indicated and labeled b i. Two non-perpendicular variants are shown in dotted lines that connect from the head of b to other positions on a i.](images/fig2_5.jpg)

Fig. 2.5: Example vector **b** and a representation vector **a**[*i*], along with three error lines. [Return to text.⏎](#chapter2.xhtml_b2fig2_5)

Then it is easiest to determine the length of the vector along the direction of **a**[*i*] that minimizes the error vector if we rotate the vector **a**[*i*] onto the *x*-axis, as shown in [Fig. 2.6](#chapter2.xhtml_fig2_6). 64\. Figure on this page. Then from the right triangle, we see *b*[*i*] =  ∥ **b** ∥ cos *θ*. We call this length the *scalar projection* of **b** onto **a**[*i*]. If |*θ*| > 90^∘, then the scalar projection will be negative. This occurs if **b** needs to be represented in terms of −**a**[*i*].

![Image of the vectors from Figs. 2.4 and 2.5, rotated such that the vector a i is now horizontal. The line from a point on a i to the head of b is then vertical. The length from the tail of a i to that point on a i that creates the perpendicular line is indicated and labeled b i.](images/fig2_6.jpg)

Fig. 2.6: Example vector **b** and a representation vector **a**[*i*], rotated to make it easier to see the length of the vector along **a**[*i*] that minimizes the error to **b**. [Return to text.⏎](#chapter2.xhtml_b2fig2_6)

Compare the formula for *b*[*i*] with **b** ⋅ **a**[*i*] =  ∥ **b**∥  ∥ **a**[*i*] ∥ cos *θ*. Then we can rewrite the formula for *b*[*i*] as

$$b_{i} = \frac{\mathbf{b} \cdot \mathbf{a}_{i}}{\parallel \mathbf{a}_{i} \parallel}.$$

We use this form in our definition of *scalar projection*:

We can rewrite the formula for the scalar projection *b*[*i*] as

$$b_{i} = \mathbf{b} \cdot \left( \frac{\mathbf{a}_{i}}{\parallel \mathbf{a}_{i} \parallel} \right).$$

Let $\overset{\sim}{\mathbf{a}} = \mathbf{a}/\left\| \mathbf{a} \right\|$. Then from [Section 2.5.8](#chapter2.xhtml_sec2_5_8), $\overset{\sim}{\mathbf{a}}$ is a unit vector. Thus, we can also write the scalar projection of **b** onto **a**[*i*] as $\mathbf{b} \cdot {\overset{\sim}{\mathbf{a}}}_{i}.$

The *vector projection* is the vector in the direction of **a**[*i*] that has length equal to the scalar projection $\mathbf{b} \cdot {\overset{\sim}{\mathbf{a}}}_{i}.$ Since ${\overset{\sim}{\mathbf{a}}}_{i}$ is a unit vector in the direction of **a**[*i*], then the vector projection is simply

$$\begin{array}{ll} {\left( \mathbf{b} \cdot {\overset{\sim}{\mathbf{a}}}_{i} \right){\overset{\sim}{\mathbf{a}}}_{i}} & {= \mathbf{b} \cdot \left( \frac{\mathbf{a}_{i}}{\parallel \mathbf{a}_{i} \parallel} \right)\left( \frac{\mathbf{a}_{i}}{\parallel \mathbf{a}_{i} \parallel} \right)} \\ & {= \frac{\mathbf{b} \cdot \mathbf{a}_{i}}{\left\| \mathbf{a}_{i} \right\|^{2}}\mathbf{a}_{i}.} \end{array}$$

```
 65\. import numpy as np
from plotvec import plotvec

a = np.array([5, 2])
b = np.array([3, 4])

plotvec(a, b)
```

![Plot of two vectors shown as arrows on (x, y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (3, 4).](images/ufig2_22.jpg)

```
 from numpy.linalg import norm
print(f'{np.rad2deg(np.arccos(a @ b / norm(a) / norm(b))) :.1f} degrees')
```

```
 31.3 degrees
```

```
 import matplotlib.pyplot as plt

a_t = a / norm(a)
plotvec(a, b, alpha=0.7)
plotvec(at, newfig=False, color_offset=2, width=0.015)

plt.annotate('unit $a$', (a_t[0], a_t[1] - 0.25))
```

![Plot of two vectors shown as arrows on (x, y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (3, 4). The blue vector is overlaid with a short green vector labeled “unit a”.](images/ufig2_23.jpg)

```
 spb = b @ a / norm(a)
spb
```

```
 4.270992778072193
```

```
 vpb = spb * a_t
vpb
```

```
 array([3.96551724, 1.5862069 ])
```

```
 plotvec(a, b, alpha=0.7)
plotvec(vpb, newfig=False, color_offset=2, width=0.02)

plt.annotate('$\operatorname{proj}_\mathbf{a}\mathbf{b}$',
             (vpb[0], vpb[1] - 0.25))67\. 
```

![Plot of two vectors shown as arrows on (x , y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (3, 4). The blue vector is overlaid with a green vector that occupies about three-fourths of the length of a and is labeled projection start expression subscript a end expression b.](images/ufig2_24.jpg)

```
 68\. plotvec(a, b, vpb)
plt.plot([vpb[0], b[0]], [vpb[1], b[1]], color='C4', linestyle='dashed');
```

![Plot of two vectors shown as arrows on (x, y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (3, 4). The blue vector is overlaid with a green vector that occupies about three-fourths of the length of a, and a dashed maroon line extends from the end of the green vector to the head of the red vector. The dashed line is perpendicular to the green and blue vectors.](images/ufig2_25.jpg)

```
 a=np.array([5, 2])
g=np.array([-3, -6])

plotvec(a, g)
```

![Plot of two vectors shown as arrows on (x, y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (negative 3, negative 6).](images/ufig2_26.jpg)

```
 spg = g @ a / norm(a)
spg
```

```
 -5.0137741307804005
```

```
 70\. vpg = spg * a_t
vpg
```

```
 array([-4.65517241, -1.86206897])
```

```
 plotvec(a, g, vpg)
plt.plot([vpg[0], g[0]], [vpg[1], g[1]], color='C4', linestyle='dashed');
```

![Plot of two vectors shown as arrows on (x, y) axes. Both vectors have their tail at (0, 0). A blue vector has its head at (5, 2). A red vector has its head at (negative 3, negative 6). A green vector with tail at (0, 0) points in a direction directly opposite that of the blue vector. The length of the green vector is such that a line drawn from the end of the green vector to the head of the red vector is perpendicular to the green vector. This perpendicular is shown as a maroon, dashed line.](images/ufig2_27.jpg)

Vector correlation is used to solve the larger problem of representing a vector (or set of vectors) in terms of some other given or derived vectors in [Chapter 6](#chapter6.xhtml).

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/2-6](http://la4ds.net/2-6), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 6.](images/ufig2_28.jpg)

## 2.7 Chapter Summary

In this chapter, I introduced vectors and showed how to visualize them using quiver plots. Several applications for vector data were introduced to show the data science perspective, where vectors are not geometric in nature and instead are used to represent ordered collections of variables or features. In such cases, I showed that vectors may also be illustrated 71\. using other types of plots, such as scatter and bar plots. Special vectors were introduced and techniques for creating these vectors in NumPy were given. Then the most common vector operations were introduced and demonstrated using NumPy. Finally, vector correlation, scalar projection, and vector projection were defined. Vector correlation was used to find the representation of a vector in terms of some other given vector, to minimize the norm of the error.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/2-7](http://la4ds.net/2-7), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 2 to 7.](images/ufig2_29.jpg)72.

# 3Matrices and Operations

DOI: [10.1201/9781032664088-3](https://doi.org/10.1201/9781032664088-3)

In [Chapter 2](#chapter2.xhtml), I introduced vectors and their operations. In this chapter, I introduce another important type of mathematical object in linear algebra, *matrices*. If vectors are collections of numbers with a single index (i.e., order 1) that have specific mathematical operations, then matrices are collections of numbers with two indices (order 2) that have their own set of mathematical operations. We will often use matrices to collect multiple vectors and enable simpler and more efficient numerical operations. This chapter focuses on defining matrices, introducing special types of matrices, and defining mathematical operations involving matrices.

## 3.1 Introduction to Matrices and Tensors

In [Chapter 2](#chapter2.xhtml), we used vectors to store collections of variables or features. However, what if we want to operate on multiple data points or multiple features simultaneously? This will require a mathematical object that can store data in more than one dimension. We will use *tensors* or *matrices* for this purpose:

The plural of “matrix” is “matrices”. In this book, we will focus our study on matrices. In many data science applications, the numeric data we encounter can be represented as a matrix.

Like a vector, a matrix has *components* or *elements* that can be referenced by their indices. The mathematical notation for a matrix is a two-dimensional table of its elements, 73. enclosed in large square brackets. I will use bold, capital letters for arrays. For example,

$$\begin{array}{l} {\mathbf{W} = \begin{bmatrix} 0 & 1 & 2 & 3 \\ 0 & 1 & 4 & 9 \\ 0 & 1 & 8 & 27 \end{bmatrix}.} \end{array}$$

We often describe a matrix in terms of the number of rows and columns it has. A matrix with *m* rows and *n* columns is called an *m* × *n* matrix. Throughout this book, in NumPy, and in most mathematical literature, rows are counted or indexed before columns.

### Creating Matrices in NumPy

We can represent a matrix using a Numpy array by calling np.array() with the argument being a list of lists. The outer list contains the rows, and each row is passed as a list containing the components that make up that row. It sounds more confusing than it is in practice!

```
 import numpy as np

W = np.array([[0, 1, 2, 3],
              [0, 1, 4, 9],
              [0, 1, 8, 27]])
print(W)
```

```
 74\. [[ 0   1   2   3]
 [ 0   1   4   9]
 [ 0   1   8 27]]
```

### Matrix and Array Indexing

In mathematical notation, we can refer to an element of a matrix using a lowercase, non-bold form of the array name with a subscript in the form *i,j*, where *i* is the row and *j* is the column. To be consistent with the rest of the text and with NumPy indexing, we use zero-based indexing. For example, *w*[1, 2] = 4. The *i*th column of the matrix **W** is a vector, and we can denote it by **w**[**i*]. Here, the ∗ symbol is in the row index and can be interpreted as a “wildcard”, indicating that we take entries in any row of **W** that are in column *i*. Because matrices are often interpreted as collections of column vectors, the *i*th column is also denoted **w**[*i*], and I use this shorter notation in the rest of the text. The *k*th row of **W** is also a vector, and I denote it by **w**[*i**], indicating entries in row *i* and any column.

```
 print( W[1, 2] )
```

```
 4
```

```
 print( W[2] )
```

```
 [ 0   1   8 27]
```

```
 print( W[:,3] )
```

```
 [ 3   9 27]
```

```
 print( W[1, 1:3] )
```

```
 [1 4]
```

```
 print( W[1:, 2] )
```

```
 [4 8]
```

```
 print( W[2, :3] )
```

```
 [0 1 8]
```

```
 print( W[1:3, 1:3] )
```

```
 [[1 4]
 [1 8]]
```

```
 print( W[[0,1], [3,2]] )
```

```
 [3 4]
```

```
 77\. V = W[:2, -2:]
print(V)
```

```
 [[ 2 -1]
 [-1   9]]
```

```
 V[0,1] = 0
V[1,0] = 0

print(V)
```

```
 [[2 0]
 [0 9]]
```

```
 print(W)
```

```
 [[ 0   1   2   0]
 [ 0   1   0   9]
 [ 0   1   8 27]]
```

```
 Z = W
W[0, 0] = 100
print(Z)
```

```
 [[100    1   2    0]
 [   0   1   0    9]
 [   0   1   8   27]]
```

```
 78\. U = W[:2, :2].copy()
print(U)
```

```
 [[100    1]
 [   0   1]]
```

```
 U[0,0] = 0
print('U=',U)
print()
print('W=', W)
```

```
 U= [[0 1]
 [0 1]]

W= [[100       1       2        0]
 [   0     1       0       9]
 [   0     1       8   27]]
```

For PyTorch tensors, use the clone() method to make a copy.

### 3.1.1 Some Special Types of Matrices

We will often encounter matrices that have the same number of rows and columns; i.e., we have an *m* × *m* matrix. This is called a *square matrix*:

A slice that comes up somewhat frequently is one along the diagonal elements of an *m* × *m* square matrix from element 0,0 to element *m* − 1, *m* − 1. This is called the *main diagonal*:

The NumPy function np.diag() performs two different operations, depending on the form of its argument:

*   79\. When its argument is a two-dimensional array, it returns a vector of the elements on the main diagonal. (More generally, it can be passed another argument to select other diagonals.)

*   When its argument is a vector (i.e., a one-dimensional array), it returns a square two-dimensional array that has the elements of the argument along its main diagonal and that has zero for its other elements. The corresponding matrix is called a *diagonal matrix*:

Let's illustrate this with some examples. First, I give an example matrix U, and np.diag(U) is used to extract the elements on its main diagonal:

```
 U = np.array([[1, 2, 3],
              [2, 3, 4],
              [3, 4, 5]])
print(np.diag(U))
```

```
 [1 3 5]
```

Now let's create a diagonal matrix:

```
 np.diag([7, 9, 11])
```

```
 array([[ 7,   0,   0],
       [ 0,   9,   0],
       [ 0,   0, 11]])
```

When using PyTorch to create a diagonal matrix from a vector of its diagonal elements, we can use the torch.diag() function, but the input must be a PyTorch tensor:

```
 torch.diag( torch.tensor([7, 9, 11]) )
```

```
 tensor([[ 7,   0,   0],
        [ 0,   9,   0],
        [ 0,   0, 11]])
```

80\. Some non-diagonal matrices have nonzero components either only in the main diagonal and above or only in the main diagonal and below. These are called *triangular matrices*, and they come in two varieties:

To illustrate this, let's start with a non-triangular square NumPy array, V:

```
 V = np.array([[ 1.1, 1.2, 1.3],
              [ 2.1, 2.2, 2.3],
              [ 3.1, 3.2, 3.3]])
print(V)
```

```
 [[1.1 1.2 1.3]
 [2.1 2.2 2.3]
 [3.1 3.2 3.3]]
```

81\. We can use the function np.triu() to create an upper triangular matrix with the elements along the main diagonal and above:

```
 print(np.triu(V))
```

```
 [[1.1  1.2  1.3]
 [0\.   2.2  2.3]
 [0\.   0\.   3.3]]
```

We can use the function np.tril() to create a lower triangular matrix with the elements along the main diagonal and below:

```
 print(np.tril(V))
```

```
 [[1.1 0\.   0\. ]
 [2.1 2.2 0\. ]
 [3.1 3.2 3.3]]
```

### 3.1.2 Special Matrices

There are several special matrices that are commonly defined and will simplify our notation later. NumPy offers functions to create versions of these as NumPy arrays. The first of these is the zeros matrix:

We will denote the zero matrix of size *m* × *n* by 0[*m*, *n*]. For example,

$$\begin{array}{l} {0_{2,5} = \begin{bmatrix} 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}.} \end{array}$$

We can create a zeros matrix in NumPy by passing the desired dimensions as a tuple to np.zeros(). Thus, we can create a Numpy representation of 0[2, 5] as follows:

```
 zeros2_5 = np.zeros( (2,5), dtype=int )
print(zeros2_5)
```

```
 [[0 0 0 0 0]
 [0 0 0 0 0]]
```

(Note that in the example above and the following ones, I have set the data type for the matrix elements to int so that the output is easier to parse. However, in most cases, it is best to just use the default, which is float.)

We will denote the ones matrix of dimension *m* × *n* by 1[*m*, *n*]. We can create a ones matrix in NumPy by passing the desired dimensions as a tuple to np.ones(). For example, to create a ones matrix with four rows and three columns:

```
 82\. np.ones( (4,3), dtype=int )
```

```
 array([[1, 1, 1],
       [1, 1, 1],
       [1, 1, 1],
       [1, 1, 1]])
```

Another common matrix that consists only of 0s and 1s is the *identity matrix*:

We could create an identity matrix in NumPy using np.ones() and np.diag(). However, the identity matrix is common enough that NumPy provides the command np.eye() to create one. When passed a single argument, it will create an identity matrix with the number of rows and columns equal to its argument:

```
 I5=np.eye(5, dtype=int)
I5
```

```
 array([[1, 0, 0, 0, 0],
       [0, 1, 0, 0, 0],
       [0, 0, 1, 0, 0],
       [0, 0, 0, 1, 0],
       [0, 0, 0, 0, 1]])
```

In the next section, we introduce operations that involve matrices and scalars, vectors, and other matrices.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-1](http://la4ds.net/3-1), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 3 to 1.](images/ufig3_1.jpg)

## 3.2 Matrix Operations

There are a wide variety of mathematical operations that are defined between two matrices or between a matrix and either a vector or a scalar. In this section, I introduce many of the most important matrix operations. I leave one of the most important and complicated to its own section: general matrix-matrix multiplication is covered in [Section 3.4](#chapter3.xhtml_sec3_4).

### 3.2.1 83\. Matrix Addition and Subtraction

One of the simplest matrix operations to define is addition of two matrices of the same dimensions:

Matrix addition in NumPy uses the usual + operator:

```
 import numpy as np

A = np.array([[1, 2],
               [3, 4]])
B = np.array([[1, -1],
               [1, -1]])
print(A + B)
```

```
 [[2 1]
 [4 3]]
```

Similarly, matrix subtraction is denoted **A** − **B** and defined by elementwise subtraction,

$$\begin{array}{l} {\mathbf{A} - \mathbf{B} = \begin{bmatrix} {a_{0,0} - b_{0,0}} & {a_{0,1} - b_{0,1}} & \ldots & {a_{0,n - 1} - b_{0,n - 1}} \\ {a_{1,0} - b_{1,0}} & {a_{1,1} - b_{1,1}} & \ldots & {a_{1,n - 1} - b_{0,n - 1}} \\ \vdots & \vdots & \ldots & \vdots \\ {a_{m - 1,0} - b_{m - 1,0}} & {a_{m - 1,1} - b_{m - 1,1}} & \ldots & {a_{m - 1,n - 1} - b_{m - 1,n - 1}} \end{bmatrix}.} \end{array}$$

Matrix subtraction with NumPy arrays uses the usual - operator:

```
 print(A - B)
```

```
 [[0 3]
 [2 5]]
```

Matrix addition and subtraction are only formally defined if the dimensions of the two arrays are identical. However, NumPy will allow addition or subtraction between a matrix and an array that matches in one of the corresponding dimensions (i.e., between a *m* × *n* matrix and a *m* × 1 vector or 1 × *n* vector) by repeating the vector to match the dimensions of the array via *broadcasting*.

84.

#### Properties of Matrix Addition

Because matrix addition is component-wise scalar addition, it inherits many of its properties from scalar addition:

*   *Commutative* **A** + **B** = **B** + **A**

*   *Associative*: (**A** + **B**) + **C** = **A** + (**B** + **C**)

*   *Identity*: The additive identity is the zero matrix: **A** + 0 = 0 + **A** = **A**.

#### NumPy/PyTorch Only: Matrix-Scalar Addition and Subtraction

Addition and subtraction between a matrix and a scalar is not usually defined mathematically. However, NumPy will *broadcast* scalar addition or subtraction across all of the elements of a matrix. Thus, if *c* is a scalar, then **A** + *c* is defined as

$$\begin{array}{l} {\mathbf{A} + c = \begin{bmatrix} {a_{0,0} + c} & {a_{0,1} + c} & \ldots & {a_{0,n - 1} + c} \\ {a_{1,0} + c} & {a_{1,1} + c} & \ldots & {a_{1,n - 1} + c} \\ \vdots & \vdots & \ldots & \vdots \\ {a_{m - 1,0} + c} & {a_{m - 1,1} + c} & \ldots & {a_{m - 1,n - 1} + c} \end{bmatrix}.} \end{array}$$

Subtraction is defined similarly. Examples are below:

```
 A = np.array([[1, 2],
                [3, 4]])
print(A + 10)
print()
print(A - 1)
```

```
 [[11 12]
 [13 14]]

[[0 1]
 [2 3]]
```

### 3.2.2 Scalar-Matrix Multiplication

A matrix may be left-multiplied or right-multiplied by a scalar with the same result: each element in the matrix is multiplied by the scalar. We can consider this to be broadcasting the scalar multiplication across the elements of the array. Thus,

$$\begin{array}{l} {c\mathbf{A} = \mathbf{A}c = \begin{bmatrix} {ca_{0,0}} & {ca_{0,1}} & \ldots & {ca_{0,n - 1}} \\ {ca_{1,0}} & {ca_{1,1}} & \ldots & {ca_{1,n - 1}} \\ \vdots & \vdots & \ldots & \vdots \\ {ca_{m - 1,0}} & {ca_{m - 1,1}} & \ldots & {ca_{m - 1,n - 1}} \end{bmatrix}.} \end{array}$$

85.

#### Properties of Scalar Multiplication

Since scalar multiplication is component-wise multiplication by a scalar, it inherits the properties below from normal multiplication of real values.

If **A** is a vector and *c* is a real scalar, then these properties hold:

*   *Commutative*: *c***A** = **A***c*. It does not matter whether the multiplying scalar is on the right or left of the vector.

*   *Associative*: If *b* and *c* are scalars, then (*b**c*)**A** = *b*(*c***A**). If multiplying by two scalars, we will get the same result if we do the scalar-scalar multiplication first or the scalar-matrix multiplication first.

*   *Distributive over scalar addition*: (*b* + *c*)**A** = *b***A** + *c***A** and **A**(*b* + *c*) = **A***b* + **A***c*.

*   *Distributive over matrix addition*: *c*(**A** + **B**) = *c***A** + *c***B**.

### 3.2.3 Dot Product as Matrix Multiplication

We will build up to general matrix multiplication by starting with the dot product of two *n*-vectors. Recall from [Section 2.5.6](#chapter2.xhtml_sec2_5_6) that for *n*-vectors **u** and **v**,

$$\mathbf{u} \cdot \mathbf{v} = \sum\limits_{i = 0}^{n - 1}u_{i}v_{i}.$$

As mentioned in [Section 2.1](#chapter2.xhtml_sec2_1), vectors are usually written as columns of numbers. When we are working only with vectors and scalars, then we can treat the vectors as one-dimensional objects. However, if we want to perform operations involving matrices and vectors, then we will treat the vectors as occupying one dimension of a two-dimensional matrix. The usual convention, which is followed in this book, is that a vector is a single-column matrix. We call such a vector a *column vector*. For instance, the vector **u** can be written as

$$\begin{array}{l} {\mathbf{u} = \begin{bmatrix} u_{0} \\ u_{1} \\ \vdots \\ u_{n - 1} \end{bmatrix}.} \end{array}$$

Note also that the dot product of **u** and **v** can be written in two forms. Until now, we have used the form **u** ⋅ **v**, but the dot product can also be written as **u**^⊤**v**, which looks like this:

$$\begin{array}{l} \begin{array}{l} {\mathbf{u}^{\top}\mathbf{v} = \begin{bmatrix} u_{0} & u_{1} & {\ldots u_{n - 1}} \end{bmatrix}\begin{bmatrix} v_{0} \\ v_{1} \\ \vdots \\ v_{n - 1} \end{bmatrix}} \\ {= u_{0}v_{0} + u_{1}v_{1} + \ldots + u_{n - 1}v_{n - 1},} \end{array} \end{array}$$(3.1)

where the last line comes from the definition of the dot product.

The vector **u**^⊤ is the transposed version of the column vector **u**, which results in **u**^⊤ being a *row vector*. We use (3.1) to define multiplication between a row vector and a column vector. It is the same as the dot product: the elements are multiplied component-wise, and the results are summed. In NumPy the @ operator must be used between the two vectors to perform multiplication. For instance, the code below multiplies the row vector $\mathbf{w} = \begin{bmatrix} 1 & 2 & 4 \end{bmatrix}$ by the column vector $\mathbf{z} = \begin{bmatrix} 2 & {- 2} & 1 \end{bmatrix}^{\top}.$

```
 86\. w = np.array( [[ 1,   2, 4 ]] )
z = np.array( [[ 2, -2, 1 ]] ).T

print(w @ z)
```

```
 [[2]]
```

### 3.2.4 Matrix-Vector Multiplication

A matrix can be used to store a collection of *n*-vectors by storing the vectors as either the rows or columns of the matrix. More generally, given a matrix, we can interpret that matrix as a collection of row or column vectors. In this section, I motivate matrix-vector multiplication by showing how matrix-vector multiplication enables efficient multiplication between a vector and multiple other vectors. Matrix-vector multiplication is usually just indicated by juxtaposing the matrix and vector to be multiplied. For example, in the discussion below, we consider multiplying the matrix **M** by the vector **u**. The product is written **M****u**.

In all multiplication involving matrices, order is important, and this holds when we have the product of a matrix and a vector. Thus, **M****u** ≠ **u****M**, and generally one of these products is not even defined. For the product **M****u**, we say that **u** is left-multiplied by **M**. Matrix-vector multiplication has two different interpretations, each of which will provide useful insights about matrices later. We will refer to these as the *row interpretation* and *column interpretation*.

#### Row Interpretation of Matrix-Vector Multiplication

If we have a *p* × *q* matrix **M** and a *q* × 1 column vector **u**, where the *k*th row of **M** is denoted by **m**[*k**], then

$$\begin{array}{ll} {\mathbf{M}\,\mathbf{u}} & {= \begin{bmatrix} {\mspace{2560mu}\,\mathbf{m}_{0 \ast}\mspace{2560mu}} \\ {\mspace{2560mu}\,\mathbf{m}_{1 \ast}\mspace{2560mu}} \\ \vdots \\ {\mspace{2560mu}\,\mathbf{m}_{\mathbf{p} - 1 \ast}\mspace{2560mu}} \end{bmatrix}\mathbf{u} = \begin{bmatrix} {\mathbf{m}_{0 \ast} \cdot \mathbf{u}} \\ {\mathbf{m}_{1 \ast} \cdot \mathbf{u}} \\ \vdots \\ {\mathbf{m}_{\mathbf{p} - 1 \ast} \cdot \mathbf{u}} \end{bmatrix}.} \end{array}$$

Here, the horizontal lines are shown to help indicate that **m**[**k***] is a row vector.

The *i*th component of the result vector is the dot product of the *i*th row of **M** with the vector **u**. Each element of the output vector is a linear combination of the elements in **u**, and we say that left-multiplication by **M** is a *linear transformation* applied to **u**.

#### Computation of Matrix-Vector Product by Hand

To compute a matrix-vector product by hand, the usual approach is to start at the top of the matrix and iterate down the rows. For each row, we compute the dot product with **u**, which means that we just multiply the elements in the row by the elements in **u** and sum.

Let's illustrate this using a concrete example. Consider the product

$$\begin{array}{l} {\begin{bmatrix} 3 & 4 \\ {- 1} & 2 \\ 2 & 3 \end{bmatrix}\begin{bmatrix} 2 \\ {- 1} \end{bmatrix}.} \end{array}$$

87\. Let the result of product be denoted by **z**. From our previous work, we know the product of a 3 × 2 matrix and 2 × 1 is a 3 × 1 vector. Each row of the input matrix results in one entry in the output vector, and each entry in the output vector depends on only one row in the input matrix.

Starting with the first row of the matrix, we compute the dot product of the row with the column vector as follows: work simultaneously across the row of the matrix and down the column of the vector, computing the products of the corresponding elements, and then sum all those products. The first two elements to be multiplied are shown below:

![An equation showing part of the first step in computing a matrix-vector product. The first row of the matrix is [3, 4], and the vector is [2, negative 1]. The result is shown as a vector [z 0, z 1, z 3]. The 3 in the first row of the matrix is highlighted in blue, the 2 in the multiplied vector is highlighted in red, and the first entry in the output vector, z 0, is highlighted in green. Below the matrix-vector product formula is the equation z 0 equals 3 times 2 plus, ellipses, where the values in that formula have the coloring described before.](images/ufig3_2.jpg)

Then the next two elements are multiplied and added to the first element to get the first element of the output vector:

![An equation showing the first step in computing a matrix-vector product. The first row of the matrix is [3, 4], and the vector is [2, negative 1]. The result is shown as a vector [z 0, z 1, z 3]. The entire first row of the matrix is highlighted in blue, the entire multiplied vector is highlighted in red, and the first entry in the output vector, z 0, is highlighted in green. Below the matrix-vector product formula is the equation z 0 equals 3 times 2 plus 4 times negative 1 equals 2\. The left values in each scalar product are colored blue; the right values in each scalar product are colored red, and z 0 and the resulting value of 2 are colored in green.](images/ufig3_3.jpg)

Proceeding to the second row, we simultaneously proceed across the elements in the row and down the elements in the vector, compute the products, and then sum them:

![An equation showing the second step in computing a matrix-vector product. The second row of the matrix is [negative 1, 2], and the vector is [2, negative 1]. The result is shown as a vector [2, z 1, z 3]. The entire second row of the matrix is highlighted in blue, the entire multiplied vector is highlighted in red, and the second entry in the output vector, z 1, is highlighted in green. Below the matrix-vector product formula is the equation z 1 equals negative 1 times 2 plus 2 times negative 1 equals 2\. The left values in each scalar product are colored blue; the right values in each scalar product are colored red, and z 1 and the resulting value of negative 4 are colored in green.](images/ufig3_4.jpg)

Finally, we conduct the same procedure using the last row of the matrix:

![An equation showing the third step in computing a matrix-vector product. The third row of the matrix is [2, 3], and the vector is [2, negative 1]. The result is shown as a vector [2, negative 4, z 3]. The entire third row of the matrix is highlighted in blue, the entire multiplied vector is highlighted in red, and the third entry in the output vector, z 2, is highlighted in green. Below the matrix-vector product formula is the equation z 2 equals 2 times 2 plus 3 times negative 1 equals 1\. The left values in each scalar product are colored blue; the right values in each scalar product are colored red, and z 2 and the resulting value of 1 are colored in green.](images/ufig3_5.jpg)

The final result follows:

![An equation showing the result of a matrix-vector product. The matrix has rows [3,4], [negative 1, 2] and [2, 3]. It is right-multiplied by the vector [2, 1]. The result is the vector [2, negative 4 ,1].](images/ufig3_6.jpg)

Let's check our work using NumPy. As with vector-vector multiplication, we use the @ sign for matrix-vector multiplication:

```
 88\. M = np.array([[3, 4],
               [-1, 2],
               [2, 3]])
u = np.array([[2],
               [-1]])
print(M @ u)
```

```
 [[ 2]
 [-4]
 [ 1]]
```

Note that I explicitly made the vector u to be a column vector, and the result is also a column vector. If you instead use a one-dimensional form for the vector, NumPy will compute the product in the same way, but the result will be returned as a one-dimensional vector:

```
 u2 = np.array([2, -1])
print(M @ u2)
```

```
 [ 2 -4   1]
```

The procedure described above for calculating the matrix-vector product generalizes to any size matrix and any size vector, provided that the number of columns of the matrix is equal to the number of rows (i.e., the size) of the column vector.

#### Column Interpretation of Matrix-Vector Multiplication

There is another interpretation of matrix-vector multiplication that is useful. Consider the form of the output vector:

$$\begin{array}{l} \begin{bmatrix} {m_{0,0}u_{0} + m_{0,1}u_{1} + \ldots + m_{0,q - 1}u_{q - 1}} \\ {m_{1,0}u_{0} + m_{1,1}u_{1} + \ldots + m_{1,q - 1}u_{q - 1}} \\ \vdots \\ {m_{p - 1,0}u_{0} + m_{p - 1,1}u_{1} + \ldots + m_{p - 1,q - 1}u_{q - 1}} \end{bmatrix} \end{array}$$

Look at the first term in each of the summations. If we collect all those terms into a vector, we have the column vector *u*[0]**m**[0]. If we do that for each of the terms in the summation, we can rewrite the product as

$$\begin{array}{l} {\begin{bmatrix} {u_{0}\underset{|}{\overset{|}{\mathbf{m}_{0}}}} & + & {u_{1}\underset{|}{\overset{|}{\mathbf{m}_{1}}}} & + & \ldots & + & {u_{q - 1}\!\!\!\!\!\underset{|}{\overset{|}{\,\,\,\,\,\,\mathbf{m}_{q - 1}}}} \end{bmatrix}.} \end{array}$$

Thus, the result vector is a **linear combination of the columns** of **M**, where the coefficients are the values in the corresponding positions in the vector **u**.

Let's confirm that we get the same answer for the matrix-vector product **M****u** by implementing this approach in Python. Recall that the *i*th column of the NumPy array M is M[:,i]. Then using the column interpretation of matrix-vector multiplication, the product **M****u** is

```
 89\. u[0]*M[:,0] + u[1]*M[:,1]
```

```
 array([ 2, -4,   1])
```

To find the matrix-vector product **M****u** using the column interpretation by hand, first write the product as a linear combination of the columns of **M**, where the coefficients are the corresponding entries in **u**. For our example, this is the result:

$$\begin{array}{l} {\begin{bmatrix} 3 & 4 \\ {- 1} & 2 \\ 2 & 3 \end{bmatrix}\begin{bmatrix} 2 \\ {- 1} \end{bmatrix} = 2\begin{bmatrix} 3 \\ {- 1} \\ 2 \end{bmatrix} + ( - 1)\begin{bmatrix} 4 \\ 2 \\ 3 \end{bmatrix}.} \end{array}$$

Next, carry out all the scalar-vector multiplications, and finally add the scaled vectors:

$$\begin{array}{ll} & {= \begin{bmatrix} 6 \\ {- 2} \\ 4 \end{bmatrix} + \begin{bmatrix} {- 4} \\ {- 2} \\ {- 3} \end{bmatrix}} \\ & {= \begin{bmatrix} 2 \\ {- 4} \\ 1 \end{bmatrix}.} \end{array}$$

### 3.2.5 Application of Matrix-Vector Multiplication: Feature Extraction

Let's show how matrix multiplication can be used for *feature extraction*:

We will show how to perform feature extraction using the Iris data set, which contains data about flowers from three different Iris species. This is one of the oldest and most famous data sets for classification problems (where the goal is to infer the correct class from a data point's features). This is a relatively simple data set, and we are going to simplify it more for the purposes of this section. The data set is from Robert Fisher's paper “The use of multiple measurements in taxonomic problems”, *Annual Eugenics*, 7, Part II, 179–188 (1936).

The Iris data set can be loaded from a Python library called scikit-learn, which contains many data sets and tools for machine learning. We can load the data set as follows:

```
 from sklearn import datasets

iris = datasets.load_iris()
```

According to the DESCR property of the scikit-learn iris data set object:

```
 90\. This is perhaps the best known database [sic] to be found in the pattern recognition literature. Fisher's paper is a classic in the field and is referenced frequently to this day…. The data set contains 3 classes of 50 instances each, where each class refers to a type of iris plant.
```

(To see the full description, run print(iris[‘DESCR’]) after loading the Iris data set.) The DESCR property also explains the features present in the data set:

```
 print(iris['DESCR'][:500])
```

```
 .. _iris_dataset:

Iris plants dataset
--------------------

**Data Set Characteristics:**

    :Number of Instances: 150 (50 in each of three classes)
    :Number of Attributes: 4 numeric, predictive attributes and the class
    :Attribute Information:
        - sepal length in cm
        - sepal width in cm
        - petal length in cm
        - petal width in cm
        - class:
                   - Iris-Setosa
                   - Iris-Versicolour
                   - Iris-Virginica
```

As the description indicates, each data point contains four features, which are labeled in iris[‘feature_names’]. The data itself is contained in iris[‘data’]:

```
 print(iris['feature_names'])
print(iris['data'][:5])
```

```
 ['sepal length (cm)', 'sepal width (cm)',
 'petal length (cm)', 'petal width (cm)']
[[5.1  3.5  1.4 0.2]
 [4.9  3\.   1.4 0.2]
 [4.7  3.2  1.3 0.2]
 [4.6  3.1  1.5 0.2]
 [5\.   3.6  1.4 0.2]]
```

91\. (An Iris flower consists of similarly colored sepals and petals, but the sepals are longer and have a bulb shape that is wider than the petals, as is indicated by the data.)

Each data point is also associated with its correct classification or classification *target*. The iris[‘target’] member contains the numerical classification target, and iris[‘target_names’] contains the description of each class, which in this case are three different types of Irises:

```
 iris['target'], iris['target_names']
```

```
 (array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1,
        1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2,
        2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2,
        2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]),
 array(['setosa', 'versicolor', 'virginica'], dtype='<U10'))
```

The first 50 elements are of class 0, the next 50 are of class 1, and the final 50 are of class 2\. We will use this fact when plotting the data.

The usual goal when working with this data set is to determine a classification function that maps from the four-dimensional data to the three classes. Here, we simplify the problem to just the first two classes and the first two features:

```
 class01 = np.where(iris['target']<2)[0]

R = iris.data[class01][:,:2]
target2 = iris.target[class01]
```

The reduction to two features (sepal length and sepal width) allows us to plot the data as points using a scatter plot, as shown in [Fig. 3.1](#chapter3.xhtml_fig3_1). The code to generate this figure is online at [la4ds.net/3-2](http://la4ds.net/3-2).

![Scatter plot labeled at the top, “Sepal Measurements for 2 Types of Iris”. The x-axis is labeled “Sepal length, in centimeters,” and the y-axis is labeled “Sepal width, in centimeters”. Blue circles form a cluster toward the top right of the plot, and red crosses form a cluster toward the bottom right of the plot. A legend indicates that blue circles correspond to “setosa” and red crosses correspond to “versicolor”.](images/fig3_1.jpg)

Fig. 3.1: Plot of first two classes and first two features of Iris data set. [Return to text.⏎](#chapter3.xhtml_b3fig3_1)

The plot of the data in [Fig. 3.1](#chapter3.xhtml_fig3_1) shows that these two features are almost sufficient to distinguish between these two classes: data in the lower-right of the plot correspond to Versicolor, whereas data in the upper left correspond to Setosa. In fact, if we rotated the data by 40^∘ counter-clockwise, we could distinguish between the classes using only the first feature. This feature can be created using by projecting each data point onto the vector $\overset{\sim}{\mathbf{x}} = \left\lbrack \cos 40^{\circ},{}{}{- \sin 40^{\circ}} \right\rbrack^{\top}$. I am going to create that as a 2 × 1 column vector in NumPy:

```
 x40cw = np.array([[ 0.76604444],
                  [-0.64278761]])
```

If we let the data point *i* be the **column** vector **d**[*i*], then the **R** matrix has rows that are the *transpose* of these data vectors:

$$\begin{array}{l} {\mathbf{R} = \begin{bmatrix} \mathbf{d}_{0}^{\top} \\ \mathbf{d}_{1}^{\top} \\ \vdots \\ \mathbf{d}_{99}^{\top} \end{bmatrix}.} \end{array}$$

92\. We can choose any row of R with indexing and perform feature extraction by carrying out matrix multiplication between that 1 × 2 row **d**[*i*]^⊤ and the 2 × 1 column vector **x**. For instance, here is row 2 times the feature extraction vector:

```
 R[2] @ x40cw
```

```
 array([1.54348852])
```

The power of matrix multiplication is that it can do all of these row-times-vector multiplications with a single operation. If we multiply the 100 × 2 matrix **R** by the 2 × 1 feature-extraction vector $\overset{\sim}{\mathbf{x}}$, then we get a 100 × 1 column vector:

$$\begin{array}{ll} {\mathbf{R}\,\overset{\sim}{\mathbf{x}}} & {= \begin{bmatrix} {\mspace{2560mu}\,\mathbf{d}_{0}^{\top}\mspace{2560mu}} \\ {\mspace{2560mu}\,\mathbf{d}_{1}^{\top}\mspace{2560mu}} \\ \vdots \\ {\mspace{2560mu}\,\mathbf{d}_{99}^{\top}\mspace{2560mu}} \end{bmatrix}\overset{\sim}{\mathbf{x}} = \begin{bmatrix} {\mathbf{d}_{0}^{\top}\overset{\sim}{\mathbf{x}}} \\ {\mathbf{d}_{1}^{\top}\overset{\sim}{\mathbf{x}}} \\ \vdots \\ {\mathbf{d}_{99}^{\top}\overset{\sim}{\mathbf{x}}} \end{bmatrix}.} \end{array}$$

Here, the horizontal lines are again used to indicate that the **d**[*i*]^⊤ are row vectors. Thus, we can perform the feature extraction with just the single command:

```
 new_feature = R @ x40cw
```

For reference, let's print out the shapes of these three vectors. Here I am showing them in the form that allows matching up with the equation

$$\mathbf{R}\,\overset{\sim}{\mathbf{x}} = \mathbf{f},$$

where **f** is the vector containing the extracted features:

```
 print( f'{R.shape} x {x40cw.shape} = {new_feature.shape}')
```

```
 (100, 2) x (2, 1) = (100, 1)
```

93\. The inner two dimensions have to agree for the dot product to work, and these two dimensions are reduced to a single value for each of the other dimensions. Thus, the dimension of the result is determined by the outer two dimensions, which, in this case, is (100, 1). In fact, this result holds for all multiplication involving matrices. If **A** has dimensions *k* × *ℓ* and **B** has dimensions *ℓ* × *m*, then **A****B** is a matrix with dimensions *k* × *m*.

Now let's visualize the data to make sure that we achieved our goal of feature extraction. The following code plots the values of the new feature and shows each class. I have used a random model to choose the *y*-values in the graph because otherwise too many of the data points are overlapping and hard to see.

```
 import scipy.stats as stats
import matplotlib.pyplot as plt

# use random values for the y data so the
# individual points are easier to see
N = stats.norm(0.6, 0.05)
ypos = N.rvs(100)

plt.figure(figsize=(6,3))

# Plot the remaining points
plt.scatter(new_feature[:50], ypos[:50],
            color='C0', alpha=0.6,
            marker='o', facecolor='none')
plt.scatter(new_feature[50:-1], ypos[50:-1],
            color='C1', alpha=0.8,
            marker='x')

plt.xlabel('Feature');
plt.ylim(0.2,1.2);
plt.yticks([]);
plt.gca().spines['left'].set_visible(False)
```

![A Scatter plot of data above an x-axis, which is labeled “Feature” and has a range from approximately 1 to 3.5\. Blue circles cluster to the left of 2 with a small vertical variation in positions. Red crosses cluster to the right of 2 and are spread out more horizontally than the blue circles, but still have small vertical variation in positions.](images/ufig3_7.jpg)

94\. Let's study this type of matrix-vector multiplication a bit more to build up some additional knowledge about it. Suppose we let **D** be the matrix whose *columns* are the data vectors,

$$\begin{array}{ll} \mathbf{D} & {= \begin{bmatrix} | & | & & | \\ \mathbf{d}_{0} & \mathbf{d}_{1} & \cdots & \mathbf{d}_{99} \\ | & | & & | \end{bmatrix},} \end{array}$$

where I have added the vertical bars to help convey the sense that each of the **d**[*i*] is a column vector. Then the matrix-vector product $\mathbf{D}^{\top}\overset{\sim}{\mathbf{x}}$ looks very similar to the dot product $\mathbf{d}_{i}^{\top}\overset{\sim}{\mathbf{x}}$ and is equal to the vector of dot products of the columns of **D** with the vector $\overset{\sim}{\mathbf{x}}$:

$$\begin{array}{ll} {\mathbf{D}^{\top}\overset{\sim}{\mathbf{x}}} & {= \begin{bmatrix} {\mathbf{d}_{0}^{\top}\overset{\sim}{\mathbf{x}}} \\ {\mathbf{d}_{1}^{\top}\overset{\sim}{\mathbf{x}}} \\ \vdots \\ {\mathbf{d}_{99}^{\top}\overset{\sim}{\mathbf{x}}} \end{bmatrix}.} \end{array}$$

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-2](http://la4ds.net/3-2), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 3 to 2.](images/ufig3_8.jpg)

## 3.3 Matrix-Vector Multiplication as a Linear Transformation

We start by defining a *vector space*:

We say that a vector space is *closed* under scalar multiplication and vector addition. In this book, the multiplication and addition operators will always be the standard operators for real vectors and scalars and will not be explicitly listed when discussing vector spaces. Until [Chapter 6](#chapter6.xhtml), we only consider Euclidean vector spaces:

Consider an *n*-vector **u** and an *m* × *n* matrix **M**. Then **v** = **M****u** is an *m*-vector, where each component of **v** is a linear combination of the components of **u**. Since we can do this for any **u** ∈ ℝ^(*n*) and for each **u**, **M****u** ∈ ℝ^(*m*), we call this a *linear transformation*:95.

One of the most common linear transformations is from a vector space to the same vector space; i.e., if *M* is a *n* × *n* square matrix, then both the input and output vectors belong to ℝ^(*n*). However, the output vector can have a completely different length and point in a completely different direction than the input vector. Moreover, we will see that the effect of multiplying by **M** is different depending on the direction in which the vector **u** is pointing. On the other hand, it doesn't really depend on the length  ∥ **u**∥ because we can write the vector **u** as $\mathbf{u} = \parallel \mathbf{u} \parallel \overset{\sim}{\mathbf{u}}$, where $\overset{\sim}{\mathbf{u}}$ is a unit vector. Then

$$\begin{array}{ll} {\mathbf{M}\,\mathbf{u}} & {= \mathbf{M}\, \parallel \mathbf{u} \parallel \overset{\sim}{\mathbf{u}}} \\ & {= \parallel \mathbf{u} \parallel \left( \mathbf{M}\,\overset{\sim}{\mathbf{u}} \right),} \end{array}$$

so different lengths  ∥ **u**∥ just change the result proportionately. Thus, it is sufficient to understand how **M** affects different vectors by studying its effect on the unit vectors.

Let's visualize this effect in 2-D space for the following matrix:

```
 M = np.array([[0.5, -4],
              [-2,   3]])
```

We will use the function transform_unit_vecs() from the PlotVec library to visualize the effect of this matrix on unit vectors. By default, this function creates 16 unit vectors, evenly spaced around the unit circle, as input vectors. It then left-multiplies each of these vectors by the specified matrix and calculates the 16 output vectors. The input vectors are plotted on the left, and the output vectors are plotted on the right:

```
 from plotvec import transform_unit_vecs
transform_unit_vecs(M)
```

![A figure with two subplots. The plot on the left shows 16 unit vectors evenly spaced around the unit circle. These unit vectors are plotted in different colors. The plot on the right shows the output vectors when the 16 unit vectors are left-multiplied by the previously provided matrix M. The heads of the vectors are on the perimeter of an ellipse.](images/ufig3_9.jpg)

96\. The result is that the original unit vectors experience a combination of rotation, stretching, and flipping (since the order of the colors around the circle is reversed, and that cannot be achieved with just a rotation). Let's investigate this in more detail by considering a couple of examples.

Consider first the unit vector **u**[0] = [1, 0]^⊤, which lies on the *x*-axis. The corresponding output vector is

```
 u0= np.array([1,0])

v0 = M @ u0
v0
```

```
 array([ 0.5, -2\. ])
```

Since the input vector lies on the positive *x*-axis, the angle of rotation is equal to the angle of the output vector from the *x*-axis. This angle can easily be calculated (in degrees) using trigonometry as

```
 np.rad2deg(np.arctan2(v0[1], v0[0]))
```

```
 -75.96375653207353
```

The input and output vectors are shown in [Fig. 3.2](#chapter3.xhtml_fig3_2). Although the input vector's length is 1, the output vector's length is

```
 np.linalg.norm(v0)
```

```
 2.0615528128088303
```

![An image that shows the unit vector [1, 0], directed on the x-axis, labeled u 0, and the output v 0 when that unit-vector is multiplied by the matrix M. The resulting vector, v 0, points down and to the right and is much longer than u 0.](images/fig3_2.jpg)

Fig. 3.2: Transformation of the unit vector **x** = [1, 0]^⊤ by the matrix **M**. [Return to text.⏎](#chapter3.xhtml_b3fig3_2)

If we instead consider the input vector **u**[1] = [0, 1]^⊤, which corresponds to a unit vector on the positive *y*-axis, the output is

```
 u1= np.array([0,1])

v1 = M @ u1
v1
```

```
 array([-4.,   3.])
```

The angle of rotation is the difference between the angle of the output vector from the *x*-axis and the angle (in degrees) of the input vector from the *x*-axis (the latter of which we know is 90^∘):

```
 97\. np.rad2deg(np.arctan2(v1[1], v1[0])) - np.rad2deg(np.arctan2(u1[1], u1[0]))
```

```
 53.13010235415598
```

The input and output vectors in this case are shown in [Fig. 3.3](#chapter3.xhtml_fig3_3). We see that not only are the vectors rotated by different amounts– they are even rotated in different directions! In addition, the amount of scaling is different. Again, the input vector length is 1, while the output vector's length is

```
 np.linalg.norm(v1)
```

```
 5.0
```

![An image that shows the unit vector [0, 1], directed on the y-axis, labeled u 1 and the output v 1 when that unit-vector is multiplied by the matrix M. The resulting vector, v 1, points up and to the left and is much longer than u 1.](images/fig3_3.jpg)

Fig. 3.3: Transformation of the unit vector **y** = [1, 0]^⊤ by the matrix **M**. [Return to text.⏎](#chapter3.xhtml_b3fig3_3)

**Exercise**

Let **w** be a unit vector that is at angle *ϕ* from the positive *x*-axis. Try to modify the angle phi in the following code to:

1.  Find a value of phi such that the output vector and the input vector are at the same angle. Make note of that value of phi and the length of the output vector.

2.  Find a value of phi such that the output vector is in the opposite direction of the input vector (i.e., the angle between the vectors is ±180^∘). Make note of that value of phi and the length of the output vector.98\.

```
 # input vector angle (in degrees)
phi = 90

# create the input vector
phi_rad = np.deg2rad(phi)
w = np.array( [ np.cos(phi_rad), np.sin(phi_rad) ] )

# find output vector
z = M @ w

# find rotation from linear tranform and length of output vector
print('Rotation between input and output:',
         f'{np.rad2deg(np.arctan2(z[1], z[0]))   - np.rad2deg(np.arctan2(w[1], w[0])):
.2f}')
print(f'Length of output vector: {np.linalg.norm(z): .2f}')
```

```
 Rotation between input and output:   53.13
Length of output vector:   5.00
```

You should have been able to find values of phi that satisfy each of these requirements. (In fact, there are two values in (−180^∘, 180^∘] that will satisfy each of these requirements because if phi satisfies the requirement, so does phi ±180^∘). The unit vectors you found are called *eigenvectors* of the matrix **M**. We study eigenvectors in more detail in [Section 3.6](#chapter3.xhtml_sec3_6).

Now consider how a linear transformation affects a region of space. To visualize this, we will represent a set of vectors within a region by points located at the head of those vectors (as we did in [Section 2.3](#chapter2.xhtml_sec2_3)). We will use the function transform_field() from the PlotVec library to show the points before and after the linear transformation (multiplication by M). The transform_field() function generates a field of points in a square region (by default, 99\. the square of side 6 that is centered at the origin). This is shown in the plot on the left. The plot on the right shows how those points are transformed when they are treated as vectors and left-multiplied by **M**.

```
 from plotvec import transform_field
transform_field(M, preserve_axes=False)
```

![A figure with two subplots. The plot on the left shows a square grid of points that span from (negative 3, 3) up to (3, 3). The points are color-coded. The plot on the right shows the output points when the input points (from the left subplot) are treated as vectors and left-multiplied by the matrix M. The output points are in the shape of a parallelogram and span a much larger range of values than the input points.](images/ufig3_10.jpg)

Because points in a given direction are rotated, flipped, and scaled by the same amount, the result is that the points in the square have been stretched out in space (notice the different ranges of the axes) to form a parallelogram.

In 2-D space, a linear transformation will always map the points in a square region into a parallelogram, except for some degenerate cases in which the parallelogram reduces to a line. Because the scaling factors are identical regardless of the distance of the input points from the origin, the ratio of the area of the output parallelogram to the input square is a fixed constant that depends on the matrix **M**. The ratio of these areas is the absolute value of the *determinant* of **M**. The determinant and its computation are discussed more in [Section 3.5](#chapter3.xhtml_sec3_5). In NumPy, the determinant function is part of the linear algebra library and can be called as np.linalg.det():

```
 print(f'{np.abs( np.linalg.det(M) ):.2f}')
```

```
 6.50
```

Since the area of the input rectangle is 6 × 6 = 36, the area of the parallelogram is 36 × 6.5 = 234.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-3](http://la4ds.net/3-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 3 to 3.](images/ufig3_11.jpg)

## 3.4 100\. Matrix Multiplication

Linear transformations are a powerful tool in feature extraction, as we saw with the Iris data set. However, in most applications, we do not wish to project the data onto only one vector, which creates only one feature. We may want to extract multiple features for a high-dimensional data set by projecting it onto many different vectors. We could iterate over the set of vectors and compute the matrix-vector product for each one, but fortunately we do not have to do that. Matrix-matrix multiplication (we will just call this *matrix multiplication*) can be used to perform all of the products in a single operation.

Matrix multiplication can be defined as an extension of matrix-vector multiplication as follows:

To understand the definition of matrix multiplication better, let's see how to compute a matrix product by hand.

### 3.4.1 Computation of Matrix Product by Hand

The algorithm for computing a matrix product by hand is very similar to the algorithm for computing a matrix-vector product. Just as in matrix-vector multiplication, we iterate down the rows. However, in matrix-vector multiplication, we compute one dot product for each row. In matrix multiplication, for each row in the left-hand matrix, we compute dot products with each of the columns in the right-hand matrix. Let's extend our previous example to multiply our 3 × 2 matrix **M** by a 2 × 2 matrix **N**, where

$$\begin{array}{l} {\mathbf{N} = \begin{bmatrix} 2 & 1 \\ {- 1} & {- 2} \end{bmatrix}.} \end{array}$$

The product, which we will denote as **W**, has the outer dimensions of the two matrices, $\boxed{3} \times 2$ by $2 \times \boxed{2}$; thus, **W** is a 3 × 2 matrix. We can write the matrix product as

$$\begin{array}{l} {\begin{bmatrix} 3 & 4 \\ {- 1} & 2 \\ 2 & 3 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ {- 1} & {- 2} \end{bmatrix} = \begin{bmatrix} w_{0,0} & w_{0,1} \\ w_{1,0} & w_{1,1} \\ w_{2,0} & w_{2,1} \end{bmatrix}.} \end{array}$$

As before, we start with the first row (row 0) of the left matrix in the matrix product. We begin by computing the output-matrix element *w*[0, 0] by computing the dot product of row 0 of the left matrix with column 0 of the right matrix. Since column 0 is the same as the vector used in our previous matrix-vector example, the result is the same:101\.

![An equation showing the first step in performing matrix multiplication between the matrix M and the matrix N. The equation shows that the top-left entry of the result matrix, labeled w (0, 0) is equal to the dot product of the top row of the left matrix, M, and the left column of the right matrix, N.](images/ufig3_12.jpg)

To compute the element *w*[0, 1], we compute the dot product of row 0 of the left matrix with column 1 of the right matrix:

![An equation showing the second step in performing matrix multiplication between the matrix M and the matrix N. The equation shows that the top-right entry of the result matrix, labeled w (0, 1) is equal to the dot product of the top row of the left matrix, M, and the right column of the right matrix, N.](images/ufig3_13.jpg)

The components *w*[1, 0] and *w*[2, 0] will be the same as the dot products of rows 1 and 2, respectively, of **M** with the vector **y**, so in each of the following visual representations, we include both those computations as well as the corresponding element *w*[1, 1] or *w*[2, 1]. Starting with row 1 of **M**, we compute the dot products of that row with each of the columns of **U** to get *w*[1, 0] and *w*[1, 1] as shown:

![An equation showing the third step in performing matrix multiplication between the matrix M and the matrix N. The equation shows that the entries in the second row of the result matrix, labeled w (1, 0) and w (1, 1), are equal to the dot products of the second row of the left matrix, M, and each of the corresponding columns of N.](images/ufig3_14.jpg)

Finally, row 2 is used to compute *w*[2, 0] and *w*[2, 1]:

![An equation showing the fourth step in performing matrix multiplication between the matrix M and the matrix N. The equation shows that the entries in the third and last row of the result matrix, labeled w (2, 0) and w (2, 1), are equal to the dot products of the third row of the left matrix, M, and each of the corresponding columns of N.](images/ufig3_15.jpg)

The resulting matrix product values are:

![](images/ufig3_16.jpg)

Matrix multiplication in Python also uses the @ sign, and we can check our work easily using NumPy:

```
 M = np.array([[3, 4],
               [-1, 2],
               [2, 3]])
V = np.array([[2, 1],
               [-1, -2]])
print(M @ V)
```

```
 102\. [[ 2 -5]
 [-4 -5]
 [ 1 -4]]
```

Knowing how to perform matrix multiplication by hand is a useful skill for engineers and scientists and will be helpful to data scientists learning how machine learning algorithms work. However, in most cases, a computer or calculator should be used for computing such products to avoid errors in carrying out the many computations.

### 3.4.2 Properties of Matrix Multiplication

Note from the above discussion that the *i,j*th output element is always the dot product of the *i*th row of the left matrix with the *j*th column of the right matrix. Then consider arbitrary matrices **A** and **B**, where **A** has dimensions *k* × *ℓ* and **B** has dimensions *ℓ* × *m*, the output is the *k* × *m* matrix with the following form:

$$\begin{array}{l} {\begin{bmatrix} {a_{0 \ast} \cdot b_{0}} & {a_{0 \ast} \cdot b_{1}} & \ldots & {a_{0 \ast} \cdot b_{m - 1}} \\ {a_{1 \ast} \cdot b_{0}} & {a_{1 \ast} \cdot b_{1}} & \ldots & {a_{1 \ast} \cdot b_{m - 1}} \\ \vdots & \vdots & & \vdots \\ {a_{k - 1 \ast} \cdot b_{0}} & {a_{k - 1 \ast} \cdot b_{1}} & \ldots & {a_{k - 1 \ast} \cdot b_{m - 1}} \end{bmatrix}.} \end{array}$$

For instance, consider the matrices **M** and **V** in the example above. The matrix product **V****M** is not defined because **V** is $2 \times \boxed{\text{2}}$ and **M** is $\boxed{\text{3}} \times 2$, so the inner dimensions (shown boxed) do not agree. If we try to perform this multiplication in NumPy, it throws an error:

```
 V @ M
```

```
 ---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
Cell In[6], line 1
----> 1 V @ M

ValueError: matmul: Input operand 1 has a mismatch in its core dimension 0,
with gufunc signature (n?,k),(k,m?)->(n?,m?) (size 3 is different from 2)
```

Even if the dimensions allow the order to be swapped, the product **A****B** is generally not equal to **B****A**. For instance, let's append another column to **V** to create a 2 × 3 matrix, **Q**:

```
 103\. new_col = np.array([[-4, 3]]).T
Q = np.hstack( (V, new_col))
print(Q)
```

```
 [[ 2   1 -4]
 [-1 -2   3]]
```

Then not only is **M****Q** ≠ **Q****M**, but the dimensions of the product even differ:

*   The ordered dimensions for **M****Q**, with the outer dimensions boxed, are $\boxed{\text{3}} \times 2$ and $2 \times \boxed{\text{3}}$. The product **M****Q** will have dimension 3 × 3.

*   The ordered dimensions for **Q****M**, with the outer dimensions boxed, are $\boxed{\text{2}} \times 3$ and $3 \times \boxed{\text{2}}$. The product **M****Q** will have dimension 2 × 2.

Let's use NumPy to compute these products:

```
 print("MQ = ")
print(M @ Q)
print()

print("QM = ")
print(Q @ M)
```

```
 MQ =
[[ 2 -5      0]
 [-4 -5 10]
 [ 1 -4      1]]

QM =
[[-3 -2]
 [ 5   1]]
```

#### Multiplication with the Identity Matrix

If we left- or right-multiply any matrix **A** by an appropriately-sized identity matrix, the result is the matrix **A**. Examples are shown below using NumPy:

```
 print('M = ')
print(M, '\n')

print('MI = ')
print( M @ np.eye(2, dtype=int), '\n' )

print("IM = ")
print( np.eye(3, dtype=int) @ M   )
```

```
 104\. M =
[[ 3   4]
 [-1   2]
 [ 2   3]]

MI =
[[ 3   4]
 [-1   2]
 [ 2   3]]

IM =
[[ 3   4]
 [-1   2]
 [ 2   3]]
```

#### Multiplication and Transpose

Recall again the form of the product **A****B**, where **A** has dimensions *k* × *ℓ* and **B** has dimensions *ℓ* × *m*,

$$\begin{array}{l} {\begin{bmatrix} {a_{0 \ast} \cdot b_{0}} & {a_{0 \ast} \cdot b_{1}} & \ldots & {a_{0 \ast} \cdot b_{m - 1}} \\ {a_{1 \ast} \cdot b_{0}} & {a_{1 \ast} \cdot b_{1}} & \ldots & {a_{1 \ast} \cdot b_{m - 1}} \\ \vdots & \vdots & & \vdots \\ {a_{k - 1 \ast} \cdot b_{0}} & {a_{k - 1 \ast} \cdot b_{1}} & \ldots & {a_{k - 1 \ast} \cdot b_{m - 1}} \end{bmatrix}.} \end{array}$$

If we take transposes of **A** and **B**, then the matrix product is not generally defined because **A**^⊤ is *ℓ* × *k* and **B**^⊤ is *m* × *ℓ*. Moreover, the product **A**^⊤**B**^⊤ would now be equivalent to multiplying the *columns* of **A** with the *rows* of **B**, which would be very different than multiplying the rows of **A** with the columns of **B**.

However, consider the product **B**^⊤**A**^⊤. The ordered dimensions agree: *m* × *ℓ* and *ℓ* × *k*, and the dimensions of the product will be *m* × *k*. The rows of **B**^⊤ are the columns of **B**, and the columns of **A**^⊤ are the rows of **A**. Dot product commutes (does not care about order), so each product of a row of **B**^⊤ and a column of **A**^⊤ is one of the components in **A****B**. We can write the product **B**^⊤**A**^⊤ as dot products of the rows of **A** and columns of **B** as

$$\begin{array}{ll} {\mathbf{B}^{\top}\mathbf{A}^{\top}} & {= \begin{bmatrix} {b_{0} \cdot a_{0 \ast}} & {b_{0} \cdot a_{1 \ast}} & \ldots & {b_{0} \cdot a_{k - 1 \ast}} \\ {b_{1} \cdot a_{0 \ast}} & {b_{1} \cdot a_{1 \ast}} & \ldots & {b_{1} \cdot a_{k - 1 \ast}} \\ \vdots & \vdots & & \vdots \\ {b_{m - 1} \cdot a_{0 \ast}} & {b_{m - 1} \cdot a_{1 \ast}} & \ldots & {b_{m - 1} \cdot a_{k - 1 \ast}} \end{bmatrix}} \\ & {= \begin{bmatrix} {a_{0 \ast} \cdot b_{0}} & {a_{1 \ast} \cdot b_{0}} & \ldots & {a_{k - 1 \ast} \cdot b_{0}} \\ {a_{0 \ast} \cdot b_{1}} & {a_{1 \ast} \cdot b_{1}} & \ldots & {a_{k - 1 \ast} \cdot b_{1}} \\ \vdots & \vdots & & \vdots \\ {a_{0 \ast} \cdot b_{m - 1}} & {a_{1 \ast} \cdot b_{m - 1}} & \ldots & {a_{k - 1 \ast} \cdot b_{m - 1}} \end{bmatrix}} \\ & {= \left( \mathbf{A}\mathbf{B} \right)^{\top}.} \end{array}$$

Thus, the transpose of a product of matrices is the product of the transposes of those individual matrices in reverse order.

### 3.4.3 105\. Application of Matrix Multiplication to Rotating Data

Recall the 40^∘ rotation vector we used for feature extraction in [Section 3.2.4](#chapter3.xhtml_sec3_2_4), the vector $\overset{\sim}{\mathbf{x}} = \left\lbrack \cos 40^{\circ},{}{}{- \sin 40^{\circ}} \right\rbrack^{\top}$. We can create a vector at 90^∘ to this vector as $\overset{\sim}{\mathbf{y}} = \left\lbrack \sin 40^{\circ},\cos 40^{\circ} \right\rbrack^{\top}$. If we stack these vectors into the columns of a matrix, then it will be an *orthogonal matrix*:

To check if a matrix is an orthogonal matrix, we just need to confirm that the product of any two columns is equal to 0 and the product of any column with itself is equal to 1\. Note that the rows of **U**^⊤ are the columns of **U**. Thus, we can efficiently find all the products between all pairs of columns using matrix multiplication of the form **U**^⊤**U**. For matrix **U** to be orthogonal, the equivalent conditions for **U**^⊤**U** are:

*   all of the off-diagonal elements of **U**^⊤**U**, which correspond to dot products of two different columns, should be zero, and

*   all of the diagonal elements of **U**^⊤**U**, which correspond to dot products of columns with themselves, should be one.

If **U** is an orthogonal matrix, then **U**^⊤**U** = **I**. Note that **U**^⊤**U** is equal to **U****U**^⊤ because the transpose of **I** is still **I**. So, we can check whether a matrix is an orthogonal matrix by checking whether **U****U**^⊤ = **I**.

Let's check whether the matrix of rotation vectors is an orthogonal matrix:

```
 cos40 = np.cos( np.deg2rad(40) )
sin40 = np.sin( np.deg2rad(40) )

x40cw = np.array([[cos40, -sin40]]).T
y40cw = np.array([[sin40, cos40]]).T

U = np.hstack( (x40cw, y40cw) )
```

Here we used np.hstack() to horizontally stack the column vectors into a matrix. Note that np.hstack()'s argument is a **tuple** containing the vectors or matrices to be horizontally stacked together.

Let's calculate **U**^⊤**U** and **U****U**^⊤ for this matrix:

```
 print(np.round(U.T @ U, 10), '\n')
print(np.round(U @ U.T , 10))
```

```
 [[1\. 0.]
 [0\. 1.]]

[[ 1\. -0.]
 [-0\.   1.]]
```

106\. We see that either check confirms that **U** is an orthogonal matrix. In fact, this is a special type of orthogonal matrix called a rotation matrix. It is easy to see the effect of this rotation matrix as a linear transformation by looking at the output of transform_field(U, preserve_axes=False), which is shown in [Fig. 3.4](#chapter3.xhtml_fig3_4). I have fixed the axis limits to be equal. The output field of points is a rotated version of the input field of points.

![A figure with two subplots. The plot on the left shows a square grid of points that span from (negative 3, 3) up to (3, 3). The points are color-coded. The plot on the right shows the output points when the input points (from the left subplot) are treated as vectors and left-multiplied by the matrix U. The output points are in the shape of a square that has been rotated clockwise by 40 degrees.](images/fig3_4.jpg)

Fig. 3.4: Visualization of linear transformation of points for the matrix **U** created from rotated basis vectors. [Return to text.⏎](#chapter3.xhtml_b3fig3_4)

#### Gram Matrix

In our test for an orthogonal matrix, we found the inner products of all pairs of columns of **U**. We can apply this same calculation to **any** matrix **A** to get the *Gram matrix*:

Let **A** be a *k* × *m* matrix, and let *a*[*i*] denote the *i*th column of **A**. Then the Gram matrix has the following form:

$$\begin{array}{l} {\mathbf{A}^{\top}\mathbf{A} = \begin{bmatrix} {a_{0} \cdot a_{0}} & {a_{0} \cdot a_{1}} & \ldots & {a_{0} \cdot a_{m - 1}} \\ {a_{1} \cdot a_{0}} & {a_{1} \cdot a_{1}} & \ldots & {a_{1} \cdot a_{m - 1}} \\ \vdots & \vdots & & \vdots \\ {a_{m - 1} \cdot a_{0}} & {a_{m - 1} \cdot a_{1}} & \ldots & {a_{m - 1} \cdot a_{m - 1}} \end{bmatrix}.} \end{array}$$

Since dot product is commutative, we see that the *i,j*th element and the *j,i*th element of the Gram matrix are equal. The Gram matrix is a *symmetric matrix*:

Let's compute the Gram matrix for the matrix **M** that we have been using in our examples:

```
 print(M.T @ M)
```

```
 [[14 16]
 [16 29]]
```

We see that the Gram matrix is symmetric, as expected. Note that the Gram matrix of **N** = **M**^⊤ is not the same as the Gram matrix of **M** because it is equivalent to finding the inner products of all of the **rows** of **M**.

```
 N = M.T
print(N.T @ N)
```

```
 [[25   5 18]
 [ 5   5   4]
 [18   4 13]]
```

#### Example Using Real Data: Extracting Multiple Features

Let's see how to use matrix multiplication to extract multiple features simultaneously. For simplicity, I will again use the Iris data but now create two features by projecting the data onto each of the orthogonal vectors $\overset{\sim}{\mathbf{x}}$ and $\overset{\sim}{\mathbf{y}}$ from the example above.

If we want to get both features for the rotated data, we can use matrix-vector multiplication twice, as shown in the code below:

```
 from sklearn import datasets
iris = datasets.load_iris()
class01 = np.where(iris['target']<2)[0]
R = iris.data[class01][:,:2]

new_feature0 = R @ x40cw
new_feature1 = R @ y40cw
```

However, we could instead compute both features simultaneously using matrix multiplication as

```
 new_features = R @ U
print(new_features[:5])
```

```
 108\. [[1.65707001 5.95937235]
 [1.82525493 5.44779261]
 [1.54348852 5.47244398]
 [1.53116283 5.33156077]
 [1.5161868  5.97169803]]
```

If we compare with the outputs of the separate dot products, we see that the results are the same. In general, the matrix multiplication version will be faster because it can take advantage of vectorized computations in the microprocessor and has the additional benefit that the results are stored together in a single NumPy array.

```
 print(new_feature0[:5])
print()
print(new_feature1[:5])
```

```
 [[1.65707001]
 [1.82525493]
 [1.54348852]
 [1.53116283]
 [1.5161868 ]]

[[5.95937235]
 [5.44779261]
 [5.47244398]
 [5.33156077]
 [5.97169803]]
```

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-4](http://la4ds.net/3-4), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 3 to 4.](images/ufig3_17.jpg)

## 3.5 Matrix Determinant and Linear Transformations

In [Section 3.2.4](#chapter3.xhtml_sec3_2_4), we found that an *n* × *n* square matrix can be seen as a linear transformation from ℝ^(*n*) to ℝ^(*n*). I showed by example that such a linear transformation stretches or compresses space, and I claimed that the amount of that stretch is related to a property of square matrices called the *determinant*:

Note that I did not include a formula for the determinant. That is because there is no simple formula for the determinant of general *n* × *n* matrices. In this section, I will only teach you how to find the determinant for 2 × 2 matrices by hand. There is also a simple approach for finding the determinant of 3 × 3 matrices, but in most cases, determinants should be found using computers or calculators. In a later section, I will show you how to find the determinant for any matrix by finding a related matrix that is in upper triangular form.

Finding the determinant for a 2 × 2 matrix is easy: multiply the diagonal elements and subtract the product of the off-diagonal elements, as shown below:

![An equation showing how to calculate the determinant of a two-dimensional matrix by hand. The matrix has values labeled a and b in the first row and values labeled c and d in the second row. The determinant is found by first multiplying the values on the diagonal to get ad. Then the values on the off-diagonal are multiplied and subtracted from the previous result to get a d minus b c.](images/ufig3_18.jpg)

We can use the NumPy function np.linalg.det() or the PyTorch function torch.linalg.det()to calculate the determinant of arrays or tensors, respectively. If we have a SymPy Matrix object, we can call the det() method. I give examples for NumPy and SymPy below.

Below I show several examples of 2 × 2 matrices and show how to calculate the determinant for each. Each determinant is checked using NumPy. Then I use a plot to show how each matrix translates a uniformly spaced set of points in a rectangle of 2-D space to another 2-D space. Finally, I discuss the interpretation of the determinant with respect to how the matrix transforms points in 2-D space.

For each of the matrices, I plot the location of the points shown in [Fig. 3.5](#chapter3.xhtml_fig3_5) after the linear transformation. We again use the plot_field() function from the PlotVec library that takes a square field of points and plots the points after a linear transformation. [Fig. 3.5](#chapter3.xhtml_fig3_5) shows the default field of points at the input, which is the output of plot_field() with the default matrix parameter, which is **I**[2], a 2 × 2 identity matrix. The code to generate all of the plots of fields of points is available online at [la4ds.net/3-5](http://la4ds.net/3-5). Note that the area of the input field of points is [3 − (−3)][(3 − (−3)] = 36.110\. Figure on this page.

![A plot of a grid of points spaced evenly from (negative 3, negative 3) to (3, 3). The points are color coded.](images/fig3_5.jpg)

Fig. 3.5: Field of points uniformly spaced over the region [−3, 3] × [−3, 3]. [Return to text.⏎](#chapter3.xhtml_b3fig3_5)

```
 M1 = np.diag([2,5])
print(M1)
print()
print(f'|M1| = {np.linalg.det(M1): .1f}')
```

```
 [[2 0]
 [0 5]]

|M1| =    10.0
```

```
 M2 = np.diag([0.2, 0.5])
print(f'|M2| = {np.linalg.det(M2):.2f}')
```

```
 |M2| = 0.10
```

```
 M3 = np.diag([0.2, -0.5])
print(f'|M3| = {np.linalg.det(M3):.2f}')
```

```
 |M3| = -0.10
```

```
 114\. U = np.array([[ 0.76604444,   0.64278761],
              [-0.64278761,   0.76604444]])
```

```
 print(f'Determinant of U matrix: {np.linalg.det(U):.1f}')
```

```
 Determinant of U matrix: 1.0
```

This is a general property that we will prove later: **The determinant of an orthogonal matrix is 1.**

```
 115\. M5 = np.array( [[0.5, -4],
                [ -2,   3]] )
np.linalg.det(M5)
print(f'determinant of matrix M5 = {np.linalg.det(M5):.1f}')
```

```
 determinant of matrix M5 = -6.5
```

```
 M6 = np.array([[1, -2],
              [2,   -4]])
print(f'determinant of matrix M6 = {np.linalg.det(M6):.1f}')
```

```
 determinant of matrix M6 = 0.0
```

116\. The other matrices in our examples are nonsingular:

```
 plot_field(M6, preserve_axes=False)
```

![A figure showing a grid of points along a diagonal line that passes through the origin and has a positive slope greater than 1\. The points are colored with colors matching some of those in Fig 3.5.](images/ufig3_22.jpg)

### 3.5.1 Properties of the Determinant

The determinant has many useful properties, but here are a few of the most important ones:

1.  **The determinant of an identity matrix is 1.**

2.  117\. **The determinant of a matrix and the determinant of the transpose of a matrix are the same:** det *M*^⊤ = det *M*.

3.  **The determinant of a matrix product is the product of the determinants:** det (**A****B**) = (det **A**)(det **B**).

4.  **For a triangular matrix, the determinant is the product of the elements on the main diagonal.** This property is useful for finding the determinant without any special formula because we will show how to put any matrix in upper-triangular form in [Section 4.1](#chapter4.xhtml_sec4_1).

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-5](http://la4ds.net/3-5), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 3 to 5.](images/ufig3_23.jpg)

## 3.6 Eigenvalues and Eigenvectors

Consider a square *n* × *n* matrix **M** that can be interpreted as a linear transformation from ℝ^(*n*) → ℝ^(*n*). As shown in [Section 3.3](#chapter3.xhtml_sec3_3), a matrix **M** can transform different vectors in different ways. In particular, we can see from the output of the transform_unit_vecs() command in [Section 3.3](#chapter3.xhtml_sec3_3) that for a two-dimensional space, vectors at different angles are scaled and rotated by different amounts.

For a nonsingular matrix, we can find output-vectors at every angle. Since we can create input vectors at every angle, there may be some input vectors for which the output vectors are at the same angle as the input vectors. If **u** is such a vector, then **M****u** should be in the same direction as **u** but may have a different length. Equivalently, **M****u** should be a scaled version of **u**. Mathematically, such a vector would satisfy **M****u** = *λ***u** for some real constant *λ*. We call such a vector an *eigenvector* of **M**:

Here, *eigen* is the German word for *own*, meaning that for a given matrix, such vectors are special characteristics of that matrix. Any value *λ* that satisfies this equation for some eigenvector **u** is called an *eigenvalue* of **M**:

Suppose that (**u**[*i*], *λ*[*i*]) are an eigenvector-eigenvalue pair of a matrix **M**. Consider a vector *c***u**[*i*], where *c* is a constant. Then

$$\begin{array}{ll} {\mathbf{M}\left( c\mathbf{u}_{i} \right)} & {= c\mathbf{M}\mathbf{u}_{i}} \\ & {= c\lambda_{i}\mathbf{u}_{i}} \\ & {= \lambda_{i}\left( c\mathbf{u}_{i} \right).} \end{array}$$

Thus, *c***u**[*i*] is also an eigenvector of **M** with the same eigenvalue *λ*[*i*]. From a geometric perspective, this makes sense because *c***u**[*i*] is in the same (or exact opposite) direction as **u**[*i*], and so we expect a linear transformation to affect it in the same way. Because of this, when we calculate and report eigenvectors, we typically report the eigenvectors that have unit norm; we will call these the *unit eigenvectors*. But you should keep in mind that any scaled version of a unit eigenvector of a matrix is also an eigenvector of that matrix. If (**u**[*i*], *λ*[*i*]) are a unit eigenvector and eigenvalue pair, then −**u**[*i*] is also a unit eigenvector with eigenvalue *λ*[*i*], and so we only report one of **u**[*i*] and −**u**[*i*] when reporting unit eigenvectors. The choice of which one is reported depends on the implementation for finding the eigenvectors.

NumPy has two commands to find the (unit) eigenvector-eigenvalue pairs of a matrix. Both commands are part of NumPy's linalg module[¹](#chapter3.xhtml_fn3_1). For convenience, we will import this module as la. The most general method works for arbitrary square matrices and can be called as la.eig(). For real symmetric matrices (or more generally complex matrices that are *Hermitian* – i.e., have complex-conjugate symmetry), the la.eigh() function is faster and more accurate. Both la.eig() and la.eigh() return an object that has two components:

1.  The first output is a vector of the eigenvalues. We will use **λ** to denote the vector of eigenvalues and **Λ** to denote a diagonal matrix whose diagonal elements are the eigenvalues. However, in Python, lambda is reserved keyword, and so I will use lam for the eigenvalue vector.

2.  The second output is a matrix with unit eigenvectors in its columns. It is called the *modal (pronounced moh-dull) matrix*, and is usually denoted by **U**.

The outputs are aligned in the sense that the *i*th entry of the eigenvalue vector corresponds to the *i*th column of the modal matrix.

Let's practice using NumPy to find the eigenvalues and eigenvectors of a matrix with an example:

```
 import numpy.linalg as la

M5 = np.array([ [0.5, -4],
               [-2,     3] ])
lam5, U5 = la.eig(M5)
lam5, U5
```

```
 (array([-1.34232922,    4.84232922]),
 array([[-0.90828954,    0.67752031],
        [-0.41834209, -0.73550406]]))
```

```
 out0 = M5 @ U5[:, 0]
out0
```

```
 120\. array([1.21922359, 0.56155281])
```

```
 out1 = M5 @ U5[:, 1]
out1
```

```
 array([ 3.28077641, -3.56155281])
```

```
 out0 / U5[:, 0]
```

```
 array([-1.34232922, -1.34232922])
```

```
 out1 / U5[:, 1]
```

```
 array([4.84232922, 4.84232922])
```

[Fig. 3.11](#chapter3.xhtml_fig3_11) illustrates how the eigenvectors of the matrix **M**[5] relate to how that matrix linearly transform space[²](#chapter3.xhtml_fn3_2). The left subplot shows an input field of points on the rectangle 121\. with *x*-values and *y*-values from -1 to 1\. Overlaid on this subplot are the unit eigenvectors for **M**[5] that we found above. For each eigenvector, the closest point to the origin that is in the general direction of that eigenvector, while being beyond the head of that eigenvector, is marked with an ‘x’. The right subplot shows the field of points after the linear transformation from multiplying by **M**[5]. The output field of points is overlaid by each eigenvector of **M**[5] scaled by its corresponding eigenvalue. For each input point in the left subplot that is marked with ‘x’, the corresponding output point is marked with ‘x’ in the right subplot. It can be seen from the figure that the colors of the points in the directions of the eigenvectors are the same in each plot. The points along the eigenvector with a negative eigenvalue end up in an orientation that is flipped opposite of the origin. The negative eigenvalue indicates that the matrix **M**[5] results in not just rotation and stretching, but also flipping of the points in space. The magnitudes of the eigenvalues show how much the field of points is stretched along the corresponding eigenvectors.

![A figure with two subplots. On the left is a square grid of points spanning from (negative 1, negative 1) in the lower left to (1, 1) in the upper right. The points are color-coded. Drawn over the grid of points are two orthogonal unit vectors, a blue vector pointing toward the lower left and red vector pointing toward the lower right. The plot on the right shows a parallelogram of points with the same coloring as in the left figure. Overlaid are two vectors of different lengths. A short blue vector points in the opposite direction (toward the upper right) of the blue vector in the left figure. A long red vector points in the same direction as the red vector in the left plot. The colors of the points along the blue and red vectors match the colors along the same vectors in the left plot.](images/fig3_11.jpg)

Fig. 3.11: Field of points before and after linear transformation by matrix **M**[5]. Input field is overlaid with unit eigenvectors; output field is overlaid with unit eigenvectors scaled by corresponding eigenvalues. [Return to text.⏎](#chapter3.xhtml_b3fig3_11)

We can solve Equation 3.2 for the eigenvalues and eigenvectors, but to do so requires understanding how to solve systems of linear equations. We introduce the necessary techniques in [Chapter 4](#chapter4.xhtml) and show how to apply them in [Section 6.4](#chapter6.xhtml_sec6_4) to:

*   solve for the eigenvalues and eigenvectors of a matrix,

*   factor certain matrices in terms of their modal matrix and the diagonal matrix of eigenvalues,

*   calculate the determinant from the eigenvalues and determine whether a matrix is singular based on its eigenvalues, and

*   use the eigenvectors to represent data in a way that allows us to identify the most important information conveyed by that data.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/3-6](http://la4ds.net/3-6), which can also be accessed using this QR code:

![First Q R Code, Link to l a 4 d s dot net slash 3 to 6.](images/ufig3_24.jpg)

## 3.7 Chapter Summary

This chapter introduced matrices, special types of matrices, and mathematical operations involving matrices. In particular, I showed that matrix-vector and matrix-matrix multiplication generalize and extend the dot product. I showed how matrix-vector multiplication can be used for feature extraction. I also introduced the concept of matrix multiplication as a linear transformation between vector spaces. I introduced the determinant of a matrix, which quantifies how much a matrix stretches or compresses space when used as a linear transform, and we considered multiple examples to understand these concepts in more detail. Finally, I introduced the concepts of eigenvectors and eigenvalues of a matrix, showed how to find them using NumPy, and showed how to interpret them.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/3-7](http://la4ds.net/3-7), which can also be accessed using this QR code:

![Second Q R Code, Link to l a 4 d s dot net slash 3 to 7.](images/ufig3_25.jpg)122\.

# 4Solving Systems of Linear Equations

DOI: [10.1201/9781032664088-4](https://doi.org/10.1201/9781032664088-4)

Linear equations are often used to represent the relationships among different variables or features. When we have multiple linear equations describing such relationships, the set of equations is called a *system of linear equations*. In this chapter, I show how to use matrix techniques to solve systems of linear equations. I also introduce matrix inverses and their properties.

## 4.1 Working with Systems of Linear Equations Using Matrices and Vectors – Part 1

Matrices are very useful for working with systems of linear equations. They allow us to write such equations concisely and to solve them efficiently. Let's use some examples to motivate our work.

Let's start with this simple equation:

*y* = 4*x* − 2.

This is the equation for the line shown in [Fig. 4.1](#chapter4.xhtml_fig4_1).

![A plot of the linear equation y equals 4 x minus 2, which passes through the y-axis at negative 2 and through the x-axis at one-half.](images/fig4_1.jpg)

Fig. 4.1: The line given by *y* = 4*x* − 2. [Return to text.⏎](#chapter4.xhtml_b4fig4_1)

When we plot a line to represent that equation, what we are really illustrating is the *solution set* for that equation:

The equation of this line is a *linear equation*:

Now suppose that we have two different equations for lines in 2-D space, as shown in the following equations:

$$\begin{array}{ll} y & {= 3 - x} \\ y & {= 4x - 2.} \end{array}$$

124\. The lines representing these equations are shown in [Fig. 4.2](#chapter4.xhtml_fig4_2). As can be seen from the figure, the lines intersect at the point (1, 2). Another way to interpret this is that the point (1, 2) is the only point that satisfies both these equations. When interpreted together like this, we call the two equations a *system of linear equations*:

![A plot of two linear equations. The red line is the linear equation from Fig. 4.1\. The blue line passes through the x-axis at 3 and through the y-axis at 3\. The two equations intersect each other at x equals 1, y equals 2.](images/fig4_2.jpg)

Fig. 4.2: Two linear equations. [Return to text.⏎](#chapter4.xhtml_b4fig4_2)

A system of linear equations can be written concisely using matrices and vectors. To do this, we have to allow vectors (and, more generally, matrices) to contain variables. Let's see how this works by writing each of the linear equations above as the dot product of a coefficient vector and a variable vector. Start by rewriting the equations with the variables on the left-hand side:

$$\begin{array}{ll} {x + y} & {= 3} \\ {- 4x + y} & {= - 2} \end{array}$$

Create a variable vector [*x*, *y*]^(*T*). Then the first equation can be written as

$$\begin{array}{l} {\begin{bmatrix} 1 & 1 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = 3,} \end{array}$$

125\. and the second equation has the same form,

$$\begin{array}{l} {\begin{bmatrix} {- 4} & 1 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = - 2.} \end{array}$$

We have two dot products involving the same right-hand vector, and we can express these concisely using matrix-vector multiplication as

$$\begin{array}{l} {\begin{bmatrix} 1 & 1 \\ {- 4} & 1 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 3 \\ {- 2} \end{bmatrix}.} \end{array}$$

Now consider a general system of *m* equations in *n* variables *x*[0], *x*[1], …, *x*[*n* − 1]:

$$\begin{array}{ll} {a_{0,0}x_{0} + a_{0,1}x_{1} + \ldots + a_{0,n - 1}x_{n - 1}} & {= b_{0}} \\ {a_{1,0}x_{0} + a_{1,1}x_{1} + \ldots + a_{0,n - 1}x_{n - 1}} & {= b_{1}} \\ \vdots & \\ {a_{m - 1,0}x_{0} + a_{m - 1,1}x_{1} + \ldots + a_{m - 1,n - 1}x_{n - 1}} & {= b_{m - 1}.} \end{array}$$

The *i*th equation can be written as a dot product of the form

$$\begin{array}{l} {\begin{bmatrix} a_{i,0} & a_{i,1} & \ldots & a_{i,n - 1} \end{bmatrix}\begin{bmatrix} x_{0} \\ x_{1} \\ \vdots \\ x_{n - 1} \end{bmatrix} = b_{i}.} \end{array}$$

Let **A** be the coefficient matrix

$$\begin{array}{l} {\begin{bmatrix} a_{0,0} & a_{0,1} & \ldots & a_{0,n - 1} \\ a_{1,0} & a_{1,1} & \ldots & a_{0,n - 1} \\ \vdots & & & \\ a_{m - 1,0} & a_{m - 1,1} & \ldots & a_{m - 1,n - 1} \end{bmatrix},} \end{array}$$

and let

$$\begin{array}{l} {\mathbf{x} = \begin{bmatrix} x_{0} \\ x_{1} \\ \vdots \\ x_{n - 1} \end{bmatrix}} \end{array}$$

be a vector of variables. Let

$$\begin{array}{l} {\mathbf{b} = \begin{bmatrix} b_{0} \\ b_{1} \\ \vdots \\ b_{m - 1} \end{bmatrix}.} \end{array}$$

Then we can write this system of linear equations concisely as

**A****x** = **b**.

We will call the vector **b** the *result vector*, but it is also sometimes referred to as simply the *right-hand side*.

### 4.1.1 126\. Types of Solution Sets

Given a system of linear equations represented by **A****x** = **b**, a numerically valued vector **v** is a *solution* to the system of linear equations if the system holds for **x** = **v**; i.e.,

**A****v** = **b**.

Such a solution is not necessarily unique, nor does every system of linear equations necessarily have any solutions. In general, the solution set of a system of linear equations may consist of:

*   one unique solution,

*   many solutions, or

*   no solutions.

Let's build some intuition about these different cases, starting with two-dimensional examples. We have already seen an example of a system of equations with one solution, so in the following examples, we consider systems with many or no solutions:

![A plot of two linear equations that overlap each other completely. The equations are 2 x minus y equals negative 3 and negative 6 x plus 3y equals 9.](images/fig4_3.jpg)

Fig. 4.3: Example of two linear equations that have many solutions. [Return to text.⏎](#chapter4.xhtml_b4fig4_3)

An overdetermined system of equations will often be inconsistent and have no solutions (unless some equations can be written as linear combinations of the other equations – we explore this more in [Section 4.2](#chapter4.xhtml_sec4_2)).

### 4.1.2 131\. Solving Systems of Linear Equations through Row Operations

In the remainder of this section, we will consider systems of *n* linear equations in *n* variables with a single unique solution. We will solve such a system and learn how we can apply matrix techniques to facilitate solving the system. Consider the system of three equations in three variables shown below:

$$\begin{array}{ll} {4x_{0} - 3x_{2}} & {= - 1} \\ {- 2x_{0} + 3x_{1} + x_{2}} & {= - 4} \\ {3x_{1} - 4x_{2}} & {= - 15.} \end{array}$$

This is an example of a *critically determined* system of equations:

Such a system can be solved algebraically by using linear combinations of the equations to eliminate variables. Let's see one example of how this can be done and how this connects with operations to the matrix representation.

Consider first eliminating the variable *x*[0] from the second equation. We can do this by multiplying the first row by 1/2 and adding it to the second equation:

$$\begin{matrix} & {- 2x_{0}} & {+ 3x_{1}} & & {+ x_{2}} & {= - 1} & \\ {+ \frac{1}{2}{\lbrack\operatorname{}}} & {\, 4x_{0}} & & & {\, - 3x_{2}} & {= - 4} & \left. \right\rbrack \\ & \text{gives} & {3x_{1}} & & {- \frac{1}{2}x_{2}} & {= - \frac{9}{2}.} & \end{matrix}$$

Consider the effect of this operation on the system of equations expressed in matrix form, **A****x** = **b**. The original form of the system of equation is

$$\begin{array}{l} {\begin{bmatrix} 4 & 0 & {- 3} \\ {- 2} & 3 & 1 \\ 0 & 3 & {- 4} \end{bmatrix}\begin{bmatrix} x_{0} \\ x_{1} \\ x_{2} \end{bmatrix} = \begin{bmatrix} {- 1} \\ {- 4} \\ {- 15} \end{bmatrix}.} \end{array}$$

Let's define the corresponding coefficients matrix **A** and results vector **b** as variables using NumPy:

```
 # Be sure to include a decimal point after one of the numbers so that we are
# not restricted to integer values when we start manipulating this array
A = np.array([[   4.,   0,   -3],
              [   -2,   3,    1],
              [    0,   3,   -4]])

b= np.array([[-1.],
             [-4 ],
             [-15]])
```

132\. The operation of adding 1/2 of the first equation to the second equation can be implemented by

*   adding 1/2 of row 0 of **A** to row 1 of **A**, and

*   adding 1/2 of row 0 of **b** to row 1 of **b**.

Let A2 and b2 be the modified matrix and vector:

```
 A2 = A.copy()
A2[1] = A2[1] + 0.5* A2[0]

print(A2)
```

```
 [[ 4\.   0\.   -3\. ]
 [ 0\.   3\.   -0.5]
 [ 0\.   3\.   -4\. ]]
```

```
 b2 = b.copy()
b2[1] = b2[1] + (1/2)* b2[0]
print(b2)
```

```
 [[ -1\. ]
 [ -4.5]
 [-15\. ]]
```

Comparing the matrix equation with A2 and b2 to the algebraic equation, we see that they are the same. It is tedious to have to manipulate the rows of **A** and **b** separately. To simplify our work, we can concatenate the columns of these matrices into an *augmented matrix*:

Let the augmented matrix be denoted by (**A**|**b**), which, from the original form of our example system of equations, is

$$\begin{array}{l} {\begin{bmatrix} {\lbrack rrr|r\rbrack 4} & 0 & {- 3} & {- 1} \\ {- 2} & 3 & 1 & {- 4} \\ 0 & 3 & {- 4} & {- 15} \end{bmatrix}.} \end{array}$$

We use a vertical bar to indicate the boundary between the portion of the matrix corresponding to **A** and that corresponding to **b**.

133\. NumPy provides the np.hstack() command to horizontally stack matrices and vectors with the same number of rows. Let's refer to the augmented matrix in Python as Ab. The starting form of Ab is thus

```
 Ab= np.hstack( (A,b) )
print(Ab)
```

```
 [[   4\.   0\.   -3\.   -1.]
 [ -2\.    3\.    1\.   -4.]
 [   0\.   3\.   -4\. -15.]]
```

Then we can perform the equivalent manipulation as above as follows:

```
 Ab[1] = Ab[1] + 1/2*Ab[0]
print(Ab)
```

```
 [[   4\.   0\.   -3\.     -1\. ]
 [   0\.   3\.   -0.5   -4.5]
 [   0\.   3\.   -4\.    -15\. ]]
```

Adding a linear combination of rows to another is one example of a *row operation*.

After this first row, we can eliminate the variable *x*[1] from the third equation by subtracting the second equation from the third equation. Equivalently, we can subtract row 1 of the augmented matrix from row 2:

```
 Ab[2] = Ab[2] - Ab[1]
print(Ab)
```

```
 [[   4\.   0\.   -3\.    -1\. ]
 [   0\.   3\.   -0.5   -4.5]
 [   0\.   0\.   -3.5 -10.5]]
```

134\. The equivalent set of equations is

$$\begin{array}{ll} {4x_{0} - 3x_{2}} & {= - 1} \\ {3x_{1} + ( - 0.5)x_{2}} & {= - 4.5} \\ {- 3.5x_{2}} & {= 10.5.} \end{array}$$

After these manipulations, the augmented matrix shown above is said to be in *row echelon form*:

We can solve the system of equations for our example by iteratively solving the equations from bottom to top, where at each step, we substitute the values of the variables found in the previous step.

We start by solving the last equation for *x*[2], which we can do by dividing the equation by −3.5:

$$\begin{array}{ll} {- 3.5x_{2}} & {= - 10.5} \\ x_{2} & {= \frac{- 10.5}{- 3.5}} \\ & {= 3.} \end{array}$$

135\. We can perform the equivalent operation on the augmented matrix by dividing the last row by −3.5:

```
 Ab[2] = Ab[2] / -3.5
Ab
```

```
 array([[ 4\. ,   0\. , -3\. , -1\. ],
       [ 0\. ,   3\. , -0.5, -4.5],
       [-0\. , -0\. ,   1\. ,   3\. ]])
```

Multiplying (or dividing) a row by a constant is a second type of row operation.

We can use the solution to equation 2 (the last equation) to solve the next-to-last equation in two different ways. In the first approach, we substitute the -3 for *x*[2] in equation 1 to reduce that equation to one unknown:

$$\begin{array}{ll} {3x_{1} + - 0.5x_{2}} & {= - 4.5} \\ {3x_{1} + - 0.5(3)} & {= - 4.5} \\ {3x_{1} +} & {= - 3\text{(by adding 1.5 to each side)}} \\ x_{1} & {= - 1\text{(dividing both sides by 3)}} \end{array}$$

That approach is not simple to apply to our augmented matrix.

The second approach is to add a weighted version of equation 2 to equation 1 to eliminate the variable *x*[2] in equation 1\. If we multiply equation 2 by 0.5 and then add it to equation 1, the *x*[2] coefficient will be eliminated. In algebra, this looks like

$$\begin{matrix} & & {3x_{1} +} & {- 0.5x_{2}} & & {= - 4.5} \\ & {+ 0.5(} & & x_{2} & & \left. = 3{}{}{}{}{}{} \right) \\ \text{gives} & & {3x_{1}} & & & {= - 3.} \end{matrix}$$

If we add 1/2 of row 2 to row 1 of Ab, we get the equivalent result:

```
 Ab[1] = Ab[1] + 0.5*Ab[2]
Ab
```

```
 136\. array([[ 4.,   0.,  -3., -1.],
       [ 0.,   3.,   0., -3.],
       [-0.,  -0.,   1.,  3.]])
```

Then by dividing row 1 by 3, we can get that *x*[1] = −1:

```
 Ab[1] = Ab[1] / 3
Ab
```

```
 array([[ 4.,   0., -3., -1.],
       [ 0.,   1.,   0., -1.],
       [-0., -0.,    1.,   3.]])
```

We can see that the same strategy will work for row 0\. We can eliminate the *x*[2] variable by adding row 2 multiplied by 3:

```
 Ab[0] = Ab[0] + 3*Ab[2]
Ab
```

```
 array([[ 4.,   0.,   0.,   8.],
       [ 0.,   1.,   0., -1.],
       [-0., -0.,    1.,   3.]])
```

Dividing row 0 by 4 yields the solution:

```
 Ab[0] = Ab[0]/4
Ab
```

```
 array([[ 1.,   0.,   0.,   2.],
       [ 0.,   1.,   0.,  -1.],
       [-0., -0.,    1.,   3.]])
```

So *x*[0] = 2.

Note that the portion of Ab that corresponds to the coefficient matrix is an identity matrix. This matrix is said to be in *reduced row echelon form*:

137\. Any matrix may be put into row echelon form through row operations. In addition to the row operations described above, we can also swap the rows representing any pair of equations (called a *row swap*). Thus, we can define row operations as follows:

For an augmented matrix that represents a system of linear equations, row operations do not change the solution set. In addition, the RREF is unique. As in our example, we can perform row operations to find the solution of a system of linear equations (when a unique solution exists).

*Gaussian elimination*, or *Gauss-Jordan elimination* is an algorithm to systematically put a matrix in row-reduced echelon form:

The basic method of Gaussian elimination follows the example above. Readers who wish to learn how to perform Gaussian elimination by hand can find many tutorials online. Instead of performing Gaussian elimination by hand, we will use Python. NumPy does not have a method to find the RREF of a NumPy array. Instead, we can use another useful library called SymPy, which has a Matrix class with an rref() method. We start by importing the Matrix class and making our augmented matrix into a SymPy Matrix object:

```
 from sympy import Matrix

Ab2 = np.hstack( (A,b) )
M = Matrix(Ab2)
```

To get the reduced row-echelon form of the matrix M, we can call M.rref(). By default M.rref() returns the RREF of M and a tuple of pivot columns. For our purpose, we will only use the RREF, so we can pass the keyword argument pivots=False to suppress that output:

```
 138\. M.rref(pivots=False)
```

$$\left\lbrack \begin{array}{llll} 1 & 0 & 0 & 2.0 \\ 0 & 1 & 0 & {- 1.0} \\ 0 & 0 & 1 & 3.0 \end{array} \right\rbrack$$

```
 Ab2 = np.array([
     [ 1, 1, 3],
     [-4, 1, -2]
])
```

```
 M2 = Matrix(Ab2)
M2.rref(pivots=False)
```

```
 [1    0    1]
                       [0    1    2]
```

### 4.1.3 Calculating the Determinant of a Matrix using Row Echelon Form

Recall from [Section 3.5](#chapter3.xhtml_sec3_5) that there is no simple formula for the determinant of a general *n* × *n* matrix. However, one of the useful properties of the determinant is that the determinant of a triangular matrix is the product of the diagonal elements. Let **R**[**A**] be the REF form of **A** 139\. found using only linear combinations of the rows. Then it can be shown that det **A** = det **R**[**A**]. Sometimes we can simplify the mathematics of finding the REF by swapping rows of the matrix. If row swaps are also used in finding the REF and there are a total of *k* row swaps, then det **A** = (−1)^(*k*)det **R**[**A**]. However, if the rows are also scaled, then the determinant will also be affected by these scaling factors. Such scaling is commonly used to make the first non-zero entry be 1 or to make them integer (such as can occur with SymPy's echelon_form() method). I am not going to consider this case because it is largely irrelevant. The only reason to use the REF to find the determinant is if a computational tool is not available, and in this case, you can calculate the determinant before applying any row scaling.

```
 import numpy.linalg as la
la.det(A)
```

```
 -42.00000000000001
```

### 4.1.4 Summary

For the two examples of solving a system of equations through matrix operations, the number of equations was equal to the number of variables (i.e., the system was not overdetermined or underdetermined), and there was a single solution. In the next section, we consider other cases that can occur with systems of linear equations.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/4-1](http://la4ds.net/4-1), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 1.](images/ufig4_1.jpg)

## 4.2 Working with Systems of Linear Equations Using Matrices and Vectors – Part 2

In [Section 4.1](#chapter4.xhtml_sec4_1), we introduced systems of linear equations and showed examples of solving critically determined systems (with *n* equations in *n* variables) for which the system has a unique solution. In this section, we consider some other cases that we may encounter with systems of linear equations.

### 4.2.1 140. Overdetermined Systems of Linear Equations

Recall that an overdetermined system of equations has more equations than unknowns. Consider the following system of equations:

$$\begin{array}{ll} {4x_{0} - 3x_{2}} & {= - 1} \\ {- 2x_{0} + 3x_{1} + x_{2}} & {= - 4} \\ {3x_{1} - 4x_{2}} & {= - 15} \\ {x_{1} + 3x_{2} - 3x_{2}} & {= - 10} \end{array}$$

The first three equations are the same as the three-equation system of equations that we solved via the RREF in the previous section. Now there is an additional equation, for a total of 4 equations in 3 variables. Thus, this is an overdetermined set of equations.

Let's see what the implications of this are, starting with creating the augmented matrix for the matrix equation:

```
 import numpy as np

Ab = np.array([[ 4.,      0,   -3,   -1],
               [ -2,      3,    1,   -4],
               [     0,   3,   -4,  -15],
               [     1,   3,   -3,  -10]])
```

The RREF for this matrix is:

```
 from sympy import Matrix
M = Matrix(Ab)
M.rref(pivots=False)
```

$$\left\lbrack \begin{array}{llll} 1 & 0 & 0 & 2.0 \\ 0 & 1 & 0 & {- 1.0} \\ 0 & 0 & 1 & 3.0 \\ 0 & 0 & 0 & 0 \end{array} \right\rbrack$$

The first three rows of the RREF are exactly the same as when we considered the system consisting of the first three equations. The final row of the RREF is all zeros and corresponds to

$$\begin{array}{ll} {0 \cdot x_{0} + 0 \cdot x_{1} + 0 \cdot x_{2}} & {= 0} \\ 0 & {= 0.} \end{array}$$

This equation is always true and provides no information about the variables. From the first three rows, we get the same solution as when we considered the system of three equations: *x*[0] = 2, *x*[1] = −1, and *x*[2] = 3. So, the fourth equation seemingly had no impact. Let's see why this occurred.

Consider if we add the first three equations together. We get

2*x*[0] + 6*x*[1] − 6*x*[2] = −20.

141\. Compare that with the fourth equation: the fourth equation is equal to 1/2 times the sum of the first three equations. We say that the fourth equation is a *linear combination* of the other three equations.

It will be easier to express the concept of a linear combination in terms of the equivalent rows of the augmented matrix:

Let (**A**|**b**)[*i**] denote the *i*th row of the augmented matrix. Then for this augmented matrix, we have

$$(\mathbf{A}|\mathbf{b})_{3 \ast} = \frac{1}{2}(\mathbf{A}|\mathbf{b})_{0 \ast} + \frac{1}{2}(\mathbf{A}|\mathbf{b})_{1 \ast} + \frac{1}{2}(\mathbf{A}|\mathbf{b})_{2 \ast}.$$

The fact that we are expressing (**A**|**b**)[3*] in terms of the other rows is a choice that arose from the order of equations. It is not unique. We could rewrite the linear combination to express any of the rows in terms of the other three rows. For instance, if we solve for $\frac{1}{2}(\mathbf{A}|\mathbf{b})_{0 \ast}$, we get

$$\begin{array}{ll} {\frac{1}{2}(\mathbf{A}|\mathbf{b})_{0 \ast}} & {= (\mathbf{A}|\mathbf{b})_{3 \ast} - \frac{1}{2}(\mathbf{A}|\mathbf{b})_{1 \ast} - \frac{1}{2}(\mathbf{A}|\mathbf{b})_{2 \ast}} \\ {(\mathbf{A}|\mathbf{b})_{0 \ast}} & {= 2(\mathbf{A}|\mathbf{b})_{3 \ast} - (\mathbf{A}|\mathbf{b})_{1 \ast} - (\mathbf{A}|\mathbf{b})_{2 \ast}.} \end{array}$$

Let's check this expression using Python:

```
 print(f'{"Ab[0] =":>24} {Ab[0]}')
print(f'{"2Ab[3] - Ab[1] -Ab[2] =":>24} {2*Ab[3] - Ab[1] -Ab[2]}')
```

```
 Ab[0] = [ 4\.   0\. -3\. -1.]
2Ab[3] - Ab[1] -Ab[2] = [ 4\.   0\. -3\. -1.]
```

When some row of a matrix can be written as a linear combination of the other rows of the matrix, the rows of the matrix are linearly dependent:

142\. Using the second condition, we can show that for any of the linearly dependent vectors, *any* of the vectors can be written as a linear combination of the other vectors.

A set of vectors that are not linearly dependent are called *linearly independent*:

The maximum number of linearly independent columns of a matrix is always equal to the maximum number of linearly independent rows of a matrix. We call this number the *rank* of the matrix:

The maximum possible rank for a *m* × *n* matrix is min (*m*, *n*). If a matrix has the maximum possible rank, it is said to be *full rank*:

In general, it can be difficult to tell if a set of vectors are linearly independent by inspection. A special case is a set of two nonzero vectors: they are linearly independent unless they are scaled versions of each other. Fortunately, NumPy has functions that can help us determine whether a set of vectors is linearly independent. The first step is to stack the vectors into either the rows or the columns of a matrix. Vectors are usually treated as column vectors and thus stacked in the columns of a matrix.

We can use two different functions or methods to get the rank of a matrix, depending on whether we are using SymPy or only NumPy. If we are using SymPy, then the Matrix object has a rank method. Thus, the rank of the SymPy matrix M is

```
 143\. M.rank()
```

```
 3
```

NumPy and PyTorch have equivalent functions called np.linalg.matrix_rank() and torch.linalg.matrix_rank() that return the rank of a matrix. I use NumPy in the examples below. For convenience of typing, we will import np.linalg as la. Then we can get the rank of the augmented matrix Ab for this example as follows:

```
 import numpy.linalg as la

la.matrix_rank(Ab)
```

```
 3
```

Since the rank is three, but there are four rows and four columns, this matrix is not full rank. We say it is *rank deficient*:

For a square matrix, the determinant is related to a matrix's rank:

Let's check for Ab:

```
 la.det(Ab)
```

```
 0.0
```

144\. The matrix Ab has zero determinant, so it is a singular matrix and does not have full rank.

```
 Ab2 = np.array([
     [1, 1, 3],
     [-4, 1, -2],
     [6, 1, 3]
])
```

Then the RREF is

```
 M2 = Matrix(Ab2)
M2.rref(pivots=False)
```

$$\left\lbrack \begin{array}{lll} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{array} \right\rbrack$$

```
 145\. M2.rank()
```

```
 3
```

```
 la.matrix_rank(Ab2)
```

```
 3
```

```
 print(f'{la.det(Ab2):.2f}')
```

```
 -25.00
```

An overdetermined set of equations could also have an infinite number of solutions if a sufficient number of those equations are linearly dependent. In that case, the rank of the matrix will be smaller than the number of unknowns.

### 4.2.2 Underdetermined Systems of Linear Equations

An underdetermined system of equations has fewer equations than unknowns.

```
 Ab3 = np.array([ [1, 1, 0, 2],
                 [0, 1, 1, 2] ])
la.matrix_rank(Ab3)
```

```
 146\. 2
```

```
 M3 = Matrix(Ab3)
M3.rref(pivots=False)
```

```
 [               ]
    1   0   −1 0
    0   1   1 2
```

### 4.2.3 Critically Determined Systems of Equations

For a critically determined system of equations, the number of equations is equal to the number of unknowns. The rank of the augmented matrix is less than or equal to the number of equations. Even when the system is critically determined, we may still have no solutions, one solution, or an infinite number of solutions.

```
 M4 = Matrix([ [2, -1, -3],
              [2, -1,   0] ])
M4.rank()
```

```
 2
```

```
 147\. M4.rref(pivots=False)
```

$$\left\lbrack \begin{array}{lll} 1 & {- \frac{1}{2}} & 0 \\ 0 & 0 & 1 \end{array} \right\rbrack$$

For the case of critically determined systems of linear equations, it is more common to find the rank of the coefficients matrix **A** instead of the augmented matrix (**A**|**b**). There are several reasons for this.

First, for the system to have a unique solution, *r**a**n**k*(**A**) must be equal to the number of variables. If not, then we can perform row operations on the augmented matrix to get all zeros in the coefficients portion of the augmented matrix in all but *r**a**n**k*(**A**) rows. Then there are two possibilities:

1.  For every row with all zeros coefficients, there is a zero in the results portion of the row. Thus, these rows correspond to the equation 0 = 0, which is always true. Thus, these rows can be ignored; they correspond to rows in the original **A** matrix that can be expressed as linear combinations of other rows. Since we have fewer equations in the RREF than we have unknowns, the system has an infinite number of solutions.

2.  For some row with all zero coefficients, there is a nonzero value in the results portion of that row. Such a row corresponds to an equation of the form 0 = *c*, where *c* ≠ 0, which is always false. In this case, the equations are inconsistent, and there is no solution.

In either case, if *r**a**n**k*(**A**) is smaller than the number of variables, then there is not a unique solution. For a critically determined system, the number of columns of **A** (corresponding to the number of variables) is equal to the number of rows of *A* (corresponding to the number of equations), and **A** is a square matrix. Thus, **A** must be full rank for the system to have a unique solution.

Let's check *r**a**n**k*(**A**) for [Example 4.9](#chapter4.xhtml_exam4_9):

```
 A4 = M4[:2,:2]
A4.rank()
```

```
 1
```

We see that the rank is 1, but we have two variables. Thus, **A** is not full rank, and we do not have a unique solution. By using the rank of **A** instead of the rank of (**A**|**b**), we were able to identify that the system did not have a unique solution without having to find the RREF.

Secondly, for a critically determined system of equations, the **A** matrix will be square, and we can easily check if **A** is full rank (i.e., nonsingular) by checking if its determinant is nonzero.

A third reason for using the rank of the coefficients matrix is that it gives an answer that does not depend on the results vector **b**. In many scenarios, we are interested in finding solutions to a system of linear equations for which the coefficients matrix depends on the 148\. structure of some system and is fixed, but the results vector varies over time. If **A** is of full rank, we can find the solution for **x** regardless of the values in **b**.

```
 M5 = Matrix([ [2, -1, -3],
              [-6, 3,   9] ])
M5.rank()
```

```
 1
```

```
 M5.rref(pivots=False)
```

$$\left\lbrack \begin{array}{lll} 1 & {- \frac{1}{2}} & {- \frac{3}{2}} \\ 0 & 0 & 0 \end{array} \right\rbrack$$

```
 A5 = M5[:2,:2]
A5.rank()
```

```
 1
```

```
 A5.det()
```

```
 0
```

```
 A6 = np.array([ [ 1, 1],
                [-4, 1] ])

print(f'rank: {la.matrix_rank(A6)}')
print(f'determinant: {la.det(A6): .1f}')
```

```
 rank: 2
determinant:   5.0
```

```
 A7 = np. array([ [4, 0, -3],
                 [-2, 3, 1],
                 [0, 3, -4] ])

print(f'rank: {la.matrix_rank(A7)}')
print(f'determinant: {la.det(A7): .1f}')
```

```
 rank: 3
determinant: -42.0
```

### 4.2.4 Summary

In this section, we considered examples of many different types of situations that can occur with overdetermined, underdetermined, and critically determined systems of linear equations. I introduced the concepts of linear combinations of equations and rows/columns of matrices, and I explained how these define the rank of a matrix. Then I showed how the rank of the coefficients matrix or augmented matrix can help us determine whether a system of equations has a unique solution.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/4-2](http://la4ds.net/4-2), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 2.](images/ufig4_2.jpg)

## 4.3 Matrix Inverses and Solving Systems of Linear Equations

Consider again the problem of solving a critically-determined system of linear equations in matrix form,

**A****x** = **b**.

151\. We have previously shown how to solve such a system using the reduced row echelon form (RREF). One problem with solving a system of linear equations using the RREF is that if **b** changes, then we have to find the RREF again. Or do we?

Suppose that **A** is a square matrix with full rank (i.e., is nonsingular). Then the system of equations has a unique solution. The row operations needed to transform **A** into the identity matrix do not depend on the results vector at all. Therefore, all we need to do to solve the system of equations for different **b** is to keep track of how the sequence of row operations affect **b**. Let's do this for the two-dimensional example that has a unique solution, which we previously solved using SymPy to find the RREF of the augmented matrix in [Example 4.5](#chapter4.xhtml_exam4_5). Here, we will find the RREF step-by-step to see what insight it gives to the general problem.

```
 import numpy as np

A = np.array([
  [1, 1],
  [-4, 1]])

b= np.array([
  [3],
  [-2]])

Ab = np.hstack( (A,b) )
```

```
 Ab[1] += 4*Ab[0]
Ab
```

```
 array([[ 1,   1,   3],
       [ 0,   5, 10]])
```

```
 np.array([
  [1, 0],
  [4, 1]]) @ b
```

```
 array([[ 3],
       [10]])
```

```
 Ab[1] = Ab[1] / 5
Ab
```

```
 array([[1, 1, 3],
       [0, 1, 2]])
```

```
 np.array([
    [1, 0],
    [0, 1/5]]) @ \
np.array([
    [1, 0],
    [4, 1]]) @ \
b
```

```
 array([[3.],
       [2.]])
```

```
 Ab[0] -= Ab[1]
Ab
```

```
 array([[1, 0, 1],
       [0, 1, 2]])
```

```
 np.array([
    [1, -1],
    [0, 1]]) @ \
np.array([
    [1, 0],
    [0, 1/5]]) @ \
np.array([
    [1, 0],
    [4, 1]]) @ \
b
```

```
 array([[1.],
       [2.]])
```

```
 np.array([
  [1, -1],
  [0, 1]]) @ \
np.array([
  [1, 0],
  [0, 1/5]]) @ \
np.array([
  [1, 0],
  [4, 1]])
```

```
 154\. array([[ 0.2, -0.2],
       [ 0.8,   0.2]])
```

$$\begin{array}{l} {\begin{bmatrix} {1/5} & {- 1/5} \\ & \\ {4/5} & {1/5} \end{bmatrix}\mathbf{b}.} \end{array}$$

There is an easy way to find the matrix that pre-multiplies **b** during the Gaussian Elimination process. Instead of applying Gaussian Elimination to (**A**|**b**), consider what happens if we perform Gaussian Elimination on (**A**|**I**).

Below, we perform the same three row operations described above, but now we perform them using the (**A**|**I**) matrix. First, add 4 times row 0 to row 1.

```
 AI = np.hstack ( (A, np.eye(2)) )
AI[1] += 4* AI[0]
AI
```

```
 array([[1., 1., 1., 0.],
       [0., 5., 4., 1.]])
```

The submatrix in the rightmost two columns, which was **I**[2] before the row operations, is now the same matrix we found previously for multiplying **b** in the first step.

Now divide row 1 by 5:

```
 AI[1] /= 5
AI
```

```
 array([[1\. , 1\. , 1\. , 0\. ],
       [0\. , 1\. , 0.8, 0.2]])
```

The submatrix in the right two columns is now equal to the product of the two matrices that we found through the first two steps above.

Finally, subtract row 1 from row 0:

```
 AI[0] -= AI[1]
AI
```

```
 array([[ 1\. ,   0\. ,   0.2, -0.2],
       [ 0\. ,   1\. ,   0.8,   0.2]])
```

The submatrix in the right three columns is exactly the matrix we need to multiply **b** to solve this equation.

Let's temporarily call this matrix **C**:

```
 155\. C = AI[:, 2:]
C
```

```
 array([[ 0.2, -0.2],
       [ 0.8,   0.2]])
```

Let's see what happens if we use this matrix to left-multiply **A**:

```
 np.round(C @ A, 10)
```

```
 array([[ 1., -0.],
       [ 0.,   1.]])
```

We get the identity matrix! We created this matrix to implement the effects of the row operations to transform **A** into an identity matrix, so when we apply it to **A**, we get the identity matrix. We call this the *inverse* of **A**:

For a square matrix **A**, the inverse will exist if **A** has full rank. In this case, we say that **A** is invertible:

```
 A2 = np. array([
  [4, 0, -3],
  [-2, 3, 1],
  [0, 3, -4]])

AI2 = np.hstack( (A2, np.eye(3)) )
```

```
 from sympy import Matrix

M2 = Matrix(AI2)
M2r = M2.rref(pivots=False)
```

```
 A2inv = M2r[:,3:]
A2inv
```

$$\left\lbrack \begin{array}{lll} {\text{0}\text{.357142857142857}} & {\text{0}\text{.214285714285714}} & {- \text{0}\text{.214285714285714}} \\ {\text{0}\text{.19047619047619}} & {\text{0}\text{.380952380952381}} & {- \text{0}\text{.0476190476190476}} \\ {\text{0}\text{.142857142857143}} & {\text{0}\text{.285714285714286}} & {- \text{0}\text{.285714285714286}} \end{array} \right\rbrack$$

```
 A2inv @ A2
```

$$\left\lbrack \begin{array}{lll} 1.0 & 0 & 0 \\ 0 & 1.0 & 0 \\ 0 & 0 & 1.0 \end{array} \right\rbrack$$

```
 b2 = np.array([
  [-1],
  [-4],
  [-15]])

A2inv @ b2
```

$$\left\lbrack \begin{array}{l} 2.0 \\ {- 1.0} \\ 3.0 \end{array} \right\rbrack$$

In general, for a critically determined system of equations with matrix **A**, where **A** has full rank, we can solve the system by left-multiplying both sides by **A**^(−1):

$$\begin{array}{ll} {\mathbf{A}\mathbf{x}} & {= \mathbf{b}} \\ {\mathbf{A}^{- 1}\mathbf{A}\mathbf{x}} & {= \mathbf{A}^{- 1}\mathbf{b}} \\ {\mathbf{I}\mathbf{x}} & {= \mathbf{A}^{- 1}\mathbf{b}} \\ \mathbf{x} & {= \mathbf{A}^{- 1}\mathbf{b}.} \end{array}$$

We can find the inverse of a square, full-rank matrix using NumPy's np.linalg.inv() function or PyTorch's torch.linalg.inv() function. Note that PyTorch's method requires a tensor of floats, so multiply an integer tensor by 1.0 if necessary. Here is an example using NumPy:

```
 import numpy.linalg as la

print('A =\n', A)
print('A^(-1) =\n', la.inv(A))

print()
print('A2 = \n', A2)
print('A2^(-1) = \n', la.inv(A2))
```

```
 A =
 [[ 1        1]
 [-4     1]]
A^(-1) =
 [[ 0.2 -0.2]
 [ 0.8        0.2]]

158\. A2 =
 [[ 4        0 -3]
 [-2     3        1]
 [ 0     3 -4]]
A2^(-1) =
 [[ 0.35714286         0.21428571 -0.21428571]
 [ 0.19047619          0.38095238 -0.04761905]
 [ 0.14285714          0.28571429 -0.28571429]]
```

When using a SymPy Matrix, we can use the inv() method to get the inverse. One advantage is that the inverse is often expressed in a nicer form (using fractions instead of reals):

```
 M = Matrix(A)
M.inv()
```

$$\left\lbrack \begin{array}{ll} \frac{1}{5} & {- \frac{1}{5}} \\ \frac{4}{5} & \frac{1}{5} \end{array} \right\rbrack$$

```
 M2 = Matrix(A2)
M2.inv()
```

$$\left\lbrack \begin{array}{lll} \frac{5}{14} & \frac{3}{14} & {- \frac{3}{14}} \\ \frac{4}{21} & \frac{8}{21} & {- \frac{1}{21}} \\ \frac{1}{7} & \frac{2}{7} & {- \frac{2}{7}} \end{array} \right\rbrack$$

### 4.3.1 More on Determinants and Inverses

As previously mentioned, for a square matrix to be full rank, it must be nonsingular. Thus, a simple criterion for a square matrix to be invertible is:

To see one reason this is true, recall that the determinant of a matrix product is the product of the determinants. Suppose that **A** is invertible but the determinant of **A** is zero. Then

$$\begin{array}{ll} {\det\left( \mathbf{A}^{- 1}\mathbf{A} \right)} & {= \det\left( \mathbf{A}^{- 1} \right)\det\left( \mathbf{A} \right)} \\ {\det\left( \mathbf{I} \right)} & {= \det\left( \mathbf{A}^{- 1} \right)(0)} \\ {1 = 0,} & \end{array}$$

159\. where the last step follows from the facts that the determinant of the identity matrix is 1 and the product of zero and anything is zero. Thus, this leads to a contradiction.

The same relation implies that if det **A** ≠ 0, then

$$\det\mathbf{A}^{- 1} = \frac{1}{\det\mathbf{A}}.$$

When using the determinant to check if **A** is invertible, be aware that the results from NumPy may be subject to numerical errors from floating point operations in the computer. For example, consider the following coefficients matrix:

```
 A3 = np.array([
  [4, -4, -1],
  [12, 4, -7],
  [4, 12, -5]])
la.det(A3)
```

```
 -2.8421709430404045e-14
```

The value returned is nonzero, but that is due to computational errors. The matrix is not invertible, as we can see from its RREF:

```
 M3 = Matrix (A3)
M3.rref(pivots=False)
```

$$\left\lbrack \begin{array}{lll} 1 & 0 & {- \frac{1}{2}} \\ 0 & 1 & {- \frac{1}{4}} \\ 0 & 0 & 0 \end{array} \right\rbrack$$

Another advantage of using SymPy's Matrix object is that determinants are calculated using fractions and do not suffer from the same types of computational errors:

```
 M3.det()
```

```
 0
```

### 4.3.2 160\. Special Cases

I recommend you use computational tools to find matrix inverses when required.

For students that are not allowed to use a computer on an exam, many scientific calculators can calculate matrix inverses. However, it is helpful to know how to find the matrix inverse in some special cases:

1.  1.**General Full-rank 2 × 2 Matrices**

    For a 2 × 2 matrix **A** of the form

    $$\begin{array}{l} {\mathbf{A} = \begin{bmatrix} a & b \\ c & d \end{bmatrix},} \end{array}$$

    the inverse is

    $$\begin{array}{l} {\mathbf{A}^{- 1} = \frac{1}{\det A}\begin{bmatrix} d & {- b} \\ {- c} & a \end{bmatrix}.} \end{array}$$

    The relation can be summarized as follows:

    *   swap the entries on the diagonal,

    *   negate the entries off the diagonal, and

    *   divide by the determinant of the original matrix.

2.  2.**Diagonal Matrices**

    A diagonal matrix is invertible if and only if all of the entries on the diagonal are nonzero; otherwise, the determinant is zero. For a diagonal matrix **A** of the form

    $$\begin{array}{l} {\mathbf{A} = \begin{bmatrix} a_{00} & 0 & \ldots & 0 \\ 0 & a_{11} & \ldots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \ldots & a_{n - 1,n - 1} \end{bmatrix},} \end{array}$$

    the inverse is the diagonal matrix of inverses,

    $$\begin{array}{l} {\mathbf{A}^{- 1} = \begin{bmatrix} {1/a_{00}} & 0 & \ldots & 0 \\ 0 & {1/a_{11}} & \ldots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \ldots & {1/a_{n - 1,n - 1}} \end{bmatrix}.} \end{array}$$

3.  3.**Orthogonal Matrices**

    If **U** is an orthogonal matrix, then its columns are orthogonal, which implies that

    **U**^(*T*)**U** = **I**.

    Thus, for an orthogonal matrix, its inverse is equal to its transpose: **U**^(−1) = **U**^(*T*).

### 4.3.3 161\. Properties of Inverse

Three simple properties of matrix inverses are:

1.  **Inverse works on either side:** Recall that matrix multiplication is not generally commutative. Even for square matrices **A** and **B** of the same size, **A****B** is not generally equal to **B****A**. However, if **A** is a square matrix with inverse **A**^(−1), then **A**^(−1)**A** = **A****A**^(−1) = **I**.

2.  **Inverse of matrix transpose:** If **A** is a square matrix with inverse **A**^(−1), then (**A**^(*T*))^(−1) = (**A**^(−1))^(*T*).

3.  **Inverse of a matrix product:** If **A** and **B** are invertible matrices, then (**A****B**)^(−1) = **B**^(−1)**A**^(−1).

### 4.3.4 Summary and Discussion

In this section, I introduced matrix inverses and showed how they can be used to solve systems of linear equations. Finding the matrix inverse using RREF requires on the order of *n*³ operations for an *n* × *n* matrix, but more efficient algorithms can reduce this complexity to less than *n*^(2.4). Using the matrix inverse is a practical method to solve small systems of equations, especially if the solution has to be found for multiple result vectors. In practical systems with large matrices, it is generally recommended to avoid using the matrix inverse for this purpose. The reasons for this are:

1.  Finding the matrix inverse can be more complex than direct methods of solving the equations.

2.  Using the matrix inverse is more likely to result in larger numerical errors than direct methods of solving the equations.

3.  Many practical matrix equations are sparse and can be stored efficiently, but the matrix inverse is not sparse and therefore may require too much storage space. In addition, operations with that matrix will be inefficient because the data cannot be kept in the CPU cache.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/4-3](http://la4ds.net/4-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 3.](images/ufig4_3.jpg)

## 4.4 Application to Eigenvalues and Eigenvectors

We can use the information covered in the previous sections to show how to solve by hand for the eigenvalues and eigenvectors of a matrix. I also show how to decompose a non-singular matrix into a matrix product involving the modal matrix and the matrix with the eigenvalues on its diagonal. We also investigate the relationship between the determinant and the eigenvalues.

### 4.4.1 162\. Solving for Eigenvalues and Eigenvectors

Consider again equation (3.2), which defines an eigenvector-eigenvalue pair, and rewrite it slightly as shown:

$$\begin{array}{ll} {\mathbf{M}\mathbf{v}} & {= \lambda\mathbf{u}} \end{array}$$(4.1)

$$\begin{array}{ll} {\Rightarrow\mathbf{M}\mathbf{u} - \lambda\mathbf{u}} & {= 0} \\ {\Rightarrow\left( \mathbf{M} - \lambda\mathbf{I} \right)\mathbf{u}} & {= 0.} \end{array}$$(4.2)

Recall from the column interpretation of matrix multiplication in [Section 3.2.4](#chapter3.xhtml_sec3_2_4) that a matrix-vector product can be interpreted as a linear combination of the columns of the matrix, where the linear coefficients are the components of the vector. Thus, each eigenvector specifies a linear combination of the columns of **M** − *λ***I** that add to give the zero vector. This implies that the columns are linearly dependent. So **M** − *λ***I** is not full rank and is a singular matrix. Singular matrices have determinant zero, and any eigenvalue *λ* must satisfy

det (**M** − *λ***I**) = 0.

In practice, it is often more convenient to multiply the argument of the determinant by -1, which does not change the solution. This is called the *characteristic equation*:

Although we will generally use NumPy to find the eigenvector-eigenvalue pairs of a matrix, solving for the eigenvalues of a 2 × 2 matrix is relatively easy, as shown in the following example:

```
 163\. a = 1
b = -3.5
c = -6.5

print(f'Eigenvalue 1: {(-b - np.sqrt(b**2 -4*a*c))/(2*a) : .2f}')
```

```
 Eigenvalue 1: -1.34
```

```
 print(f'Eigenvalue 2: {(-b + np.sqrt(b**2 -4*a*c))/(2*a) : .2f}')
```

```
 Eigenvalue 2:   4.84
```

When performing the calculations by hand for 2 × 2 matrices, a much faster approach to finding the eigenvalues is given in [Section 4.4.4](#chapter4.xhtml_sec4_4_4).

Now let's consider the problem of finding the eigenvectors given that we have the eigenvalues. Recall that eigenvalues and eigenvectors come in pairs. Thus, we solve for the *i*th eigenvector, **u**[*i*], by substituting the *i*th eigenvalue, *λ*[*i*] into (4.2) and solving

(**M** − *λ*[*i*]**I**)**u**[*i*] = 0.(4.4)

But we know from our previous work that the matrix **M** − *λ*[*i*]**I** is singular. Let's check for our example:

```
 la.det(M5 - lam0*np.eye(2)),   la.det(M5 - lam1*np.eye(2))
```

```
 164\. (-1.2070945703753258e-15, -9.641907759346243e-16)
```

The equations given by (4.4) for each *i* are always underdetermined. This makes sense because we know that if **u** is an eigenvalue of a matrix **M**, then *c***u** is also an eigenvector of **M** for any *c* ≠ 0. To solve (4.4), we just need to add another constraint on **u**[*i*]. Ideally, we would use  ∥ **u** ∥  = 1 because we usually want to get the unit-norm eigenvectors; however, that is a nonlinear constraint because it can be written in terms of the norm-squared as

$$\sum\limits_{k}(u_{i,k})^{2} = 1.$$

Instead, we can use a linear constraint of our choice on the values of the eigenvector, provided the choice is linearly independent of the other linear equations to be solved. For this example, I suggest to use

$$\sum\limits_{k}u_{i,k} = 1.$$

Mathematically, we can replace the last row of **M** − *λ*[*i*]**I** with a row of ones and replace the last entry in the zero vector on the righthand side of (4.4) with a 1\. Call the solution for this constraint ${\overset{\sim}{\mathbf{u}}}_{i}$. After solving, we can find the unit-norm eigenvector as $\mathbf{u}_{i} = {\overset{\sim}{\mathbf{u}}}_{i}/ \parallel {\overset{\sim}{\mathbf{u}}}_{i} \parallel$. Let's demonstrate this using our example:

```
 N0 = M5 - lam0*np.eye(2)
N0[1] = np.ones(2)
u0t = la.inv(N0) @ np.array( [[0, 1]] ).T
u0t
```

```
 array([[0.68465844],
       [0.31534156]])
```

```
 print(f'lambda 0 = {lam0:.3g}')
M5 @ v0t / v0t
```

```
 lambda 0 = -1.34
```

```
 165\. array([[-1.34232922],
       [-1.34232922]])
```

```
 u0t / la.norm(u0t)
```

```
 array([[0.90828954],
       [0.41834209]])
```

```
 U
```

```
 array([[-0.90828954,   0.67752031],
       [-0.41834209, -0.73550406]])
```

### 4.4.2 Eigendecomposition

Suppose we have an *n* × *n* matrix **M** with *n* known eigenvectors **u**[*i*], *i* = 0, 1, …, *n* − 1. Now consider (4.1) again. Rather than computing the left-hand side for each eigenvector, we can compute the product of **M** with all of the eigenvectors using the matrix product **M****U**, where **U** is the modal matrix. Similarly, we can compute the right-hand side of (4.1) for all of the eigenvectors as **Λ****U**, where **Λ** is the diagonal matrix of eigenvalues:

$$\begin{array}{l} {\mathbf{\Lambda} = \begin{bmatrix} \lambda_{0} & 0 & 0 & \ldots & 0 \\ 0 & \lambda_{1} & 0 & \ldots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & \lambda_{n - 1} \end{bmatrix}.} \end{array}$$

Then the relation becomes

**M****U** = **Λ****U**.(4.5)

166\. Let's check that the two sides are equal for our example matrix:

```
 M5 @ U5
```

```
 array([[ 1.21922359,   3.28077641],
       [ 0.56155281, -3.56155281]])
```

```
 U5 @ np.diag(lam5)
```

```
 array([[ 1.21922359,   3.28077641],
       [ 0.56155281, -3.56155281]])
```

Now suppose that we have a matrix **M** that satisfies (4.5) and that has linearly independent eigenvectors. Then **U** has full rank, and its inverse **U**^(−1) exists. Right-multiplying both sides of the equation above by **U**^(−1) yields a way to express **M** in terms of **U** and **Λ**:

$$\begin{array}{l} {\mathbf{M} = \mathbf{U}\mathbf{\Lambda}\mathbf{U}^{- 1}.} \end{array}$$

This is called the *eigendecomposition* of **M**:

```
 167\. Lam5 = np.diag(lam5)

U5 @ Lam5 @ la.inv(U5)
```

```
 array([[ 0.5, -4\. ],
       [-2\. ,   3\. ]])
```

We will use eigendecomposition in [Section 6.4](#chapter6.xhtml_sec6_4) to find an alternate representation for data that allows us to extract the portions of the data that are “most important” in a certain sense.

### 4.4.3 Relating Eigenvalues to Matrix Determinant

Let **M** be a *n* × *n* matrix that has eigendecomposition

$$\begin{array}{l} {\mathbf{M} = \mathbf{U}\mathbf{\Lambda}\mathbf{U}^{- 1},} \end{array}$$

where **U** has the same dimensions as **M** (i.e., **M** has *n* eigenvectors). One of the properties of the determinant is that the determinant of the product of matrices is the product of the determinants, so

$$\begin{array}{l} {\det\mathbf{M} = \left( \det\mathbf{U} \right)\left( \det\mathbf{\Lambda} \right)\left( \det\mathbf{U}^{- 1} \right).} \end{array}$$

Another property of the determinant is that

$$\begin{array}{l} {\det\mathbf{U}^{- 1} = \frac{1}{\det\mathbf{U}}.} \end{array}$$

Thus, we can write

$$\begin{array}{ll} {\det\mathbf{M}} & {= \left( \det\mathbf{U} \right)\left( \frac{1}{\det\mathbf{U}} \right)\left( \det\mathbf{\Lambda} \right)} \\ & {= \det\mathbf{\Lambda}} \\ & {= \prod\limits_{i = 0}^{n - 1}\lambda_{i},} \end{array}$$

where the last step follows from the fact that the determinant of a diagonal matrix is the product of its diagonal elements.

```
 168\. np.prod(lam), la.det(M5)
```

```
 (-6.499999999999999, -6.499999999999999)
```

So, if a matrix has an eigendecomposition, then its determinant is equal to the product of its eigenvalues. In particular:

*   A matrix is singular if and only if its determinant is zero. Thus, a matrix is singular if and only if it has a zero eigenvalue.

*   A matrix is nonsingular if and only if its determinant is nonzero. Thus, a matrix is nonsingular if and only if all of its eigenvalues are nonzero.

### 4.4.4 Matrix Trace and a Fast Way to Find Eigenvalues of a 2 × 2 Matrix

Although eigenvalues should generally be found using computer techniques, like np.eig(), students are occasionally asked to find them by hand for small matrices. In [Section 4.4.1](#chapter4.xhtml_sec4_4_1), we showed how to find the eigenvalues of a matrix by solving the characteristic equation (4.3). However, for an *m* × *m* matrix, this will mean solving an *m*th degree polynomial. For the case of a 2 × 2 matrix, it is relatively easy to solve the resulting quadratic, but there is an easier way, which I originally learned from Grant Sanderson (the creator of the YouTube channel 3Blue1Brown, [https://www.youtube.com/c/3blue1brown](https://www.youtube.com/c/3blue1brown)). I will introduce the technique in the same way that Grant does in the video “A quick trick for computing eigenvalues — Chapter 15, Essence of linear algebra” ([https://www.youtube.com/watch?v=e50Bj7jn9IQ](https://www.youtube.com/watch?v=e50Bj7jn9IQ)). We start with defining a very simple operation called *matrix trace*:

An interesting property of the matrix trace is that the trace of a matrix is equal to the sum of its eigenvalues. Consider a 2 × 2 matrix **M**, and let the eigenvalues be denoted *λ*[0] and *λ*[1]. Then

*m*[00] + *m*[11] = *λ*[0] + *λ*[1].

It will be convenient to divide both sides by 2, which implies that the average value (mean) of the diagonal elements is equal to the average value (mean) of the eigenvalues. Let *m* denote this value:

$$m = \frac{m_{00} + m_{11}}{2} = \frac{\lambda_{0} + \lambda_{1}}{2}.$$

169\. Recall also that the determinant of a matrix is equal to the product of the eigenvalues, det (*M*) = *λ*[0]*λ*[1], which we call *p*. Then by matching terms in the solution of the characteristic equation, Sanderson shows that for a 2 × 2 matrix, the eigenvalues satisfy

$$\lambda = m \pm \sqrt{m^{2} - p}.$$

The eigenvalues are symmetric around the mean of the diagonal elements of the matrix, and the spread depends on that mean and the determinant of the matrix.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/4-4](http://la4ds.net/4-4), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 4.](images/ufig4_4.jpg)

## 4.5 Approximate Solutions to Inconsistent Systems of Linear Equations

Consider again the three inconsistent linear equations shown in [Fig. 4.7](#chapter4.xhtml_fig4_7). These can be written in the matrix form

$$\begin{array}{l} {\begin{bmatrix} 1 & 1 \\ {- 4} & 1 \\ 6 & 1 \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 3 \\ {- 2} \\ 3 \end{bmatrix}.} \end{array}$$(4.6)

![Three linear equations represented by straight lines: x plus y equals 3, negative 4 x plus y equals negative 2, and 6 x plus y equals 3, are plotted in a graph. Each pair of lines intersects at a different point, but there is no single point where all three lines meet.](images/fig4_7.jpg)

Fig. 4.7: Graph of system of three linear equations with no solution. [Return to text.⏎](#chapter4.xhtml_b4fig4_7)

More generally, consider the problem of finding the solution to a set of equations of the form

**A****x** = **b**,

where **A** is a *tall* matrix:

Similarly, we can define a *wide* matrix:

For a matrix equation **A****x** = **b**:

*   If **A** is tall, then the system of equations is overdetermined and generally has no solution. Since **A** is not square, it does not have an inverse.

*   If **A** is wide, then the system of equations is underdetermined and generally has many solutions. Again, since **A** is not square, it does not have an inverse.

*   If **A** is square, then the system of equations is critically determined. **A** has an inverse if the equations are linearly independent.

To understand how we can find a “good” compromise solution to a tall matrix, let's start by rewriting the matrix equation as follows:

**A****x** − **b** = 0.

If there is no solution to the left-hand side that yields all zeros, we can define the error as **e**(**x**) = **A****x** − **b** and try to find a solution that minimizes the error in some sense. Since the result of **A****x** − **b** can consist of both positive and negative errors, we cannot just add up the values. Instead, we will use our usual approach of minimizing the squared error. Since we have a vector of values, we will use the norm-squared of the error:

∥**e**(**x**)∥² = ∥**A****x** − **b**∥².(4.7)

The solution that minimizes (4.7) is called the least-squares solution.

Recall that **e**(**x**) is a vector, and let *e*[*i*](**x**) denote the *i*th component of the error. Then the total squared error is

$$\left\| \mathbf{e}(\mathbf{x}) \right\|^{2} = \sum\limits_{i = 0}^{n - 1}\left\lbrack e_{i}(\mathbf{x}) \right\rbrack^{2}.$$(4.8)

The value of **x** that minimizes ∥**e**(**x**)∥² can be found by taking the derivatives of this equation with respect to *each* of the variables *x*[*i*] and setting them equal to zero:

$$\begin{array}{l} {\frac{\partial}{\partial x_{i}}\mathbf{e}(\mathbf{x}) = 0,i = 0,1,\ldots,n - 1.} \end{array}$$

In the language of multi-dimensional calculus, we can express this concisely using gradient notation

$$\begin{array}{l} {\nabla\mathbf{e}(\mathbf{x}) = 0.} \end{array}$$

172\. Without going into details of the matrix calculus, the gradient of **e**(**x**) is

∇**e**(**x**) = 2**A**^(*T*)(**A****x** − **b**).

Note the similarity of this form to the derivative of the single-dimensional error, (*a**x* − *b*)²:

$$\frac{d}{dx}(ax - b)^{2} = 2a(ax - b).$$

Setting the gradient equal to zero and distributing, we have

$$\begin{array}{ll} {\mathbf{A}^{T}\mathbf{Ax}} & {- \mathbf{A}^{T}\mathbf{b} = 0} \\ {\Rightarrow\mathbf{A}^{T}\mathbf{Ax}} & {= \mathbf{A}^{T}\mathbf{b}} \end{array}$$

These are called the *normal equations*, and the left side contains the Gram matrix, **A**^(*T*)**A**, which was introduced in [Section 3.4](#chapter3.xhtml_sec3_4). Note that the Gram matrix is a square matrix, and it is invertible if the columns of **A** are linearly independent. If the Gram matrix is invertible, then we can solve for the vector **x** that minimizes the squared error as[¹](#chapter4.xhtml_fn4_1)

$$\hat{\mathbf{x}} = \left( \mathbf{A}^{T}\mathbf{A} \right)^{- 1}\mathbf{A}^{T}\mathbf{b}.$$

This the least-squares (LS) solution.

```
 A = np.array([
     [1,   1],
     [-4, 1],
     [6,   1]
])

b = np.array([3, -2, 3])

xLS = la.inv(A.T @ A) @ A.T @ b
print(xLS)
```

```
 [0.5   0.83333333]
```

The matrix (*A*^(*T*)*A*)^(−1)*A*^(*T*) is called the *pseudoinverse* of **A**:

```
 print( la.inv(A.T @ A) @ A.T)
print( np.round(la.pinv(A), 10) )
```

```
 [[ 0\.           -0.1         0.1       ]
 [ 0.33333333   0.43333333   0.23333333]]
[[ 0\.           -0.1         0.1       ]
 [ 0.33333333   0.43333333   0.23333333]]
```

This process of finding **x** is called *ordinary least squares*:

174\.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/4-5](http://la4ds.net/4-5), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 5.](images/ufig4_5.jpg)

## 4.6 Chapter Summary

This chapter focused on the application of matrix techniques to systems of linear equations. We saw that a system of linear equations can have no solution, one solution, or an infinite number of solutions. I demonstrated how to use matrix techniques to determine when a system of linear equations will have a unique solution and different approaches to solve for the solution(s). Finally, I showed how to find the least-squares solution to a system of over-constrained linear equations. In [Chapter 5](#chapter5.xhtml), I show the application of these techniques to problems in data fitting, including polynomial fitting and linear regression.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/4-6](http://la4ds.net/4-6), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 4 to 6.](images/ufig4_6.jpg)175\.

# 5Exact and Approximate Data Fitting

DOI: [10.1201/9781032664088-5](https://doi.org/10.1201/9781032664088-5)

A common task in data science is finding a polynomial that represents the relation between variables in a dataset. Such representations provide information about how different factors affect each other and can be used to make predictions about scenarios that are different than those that have already been observed. In this chapter, I show how to use the techniques from [Chapter 4](#chapter4.xhtml) to find a polynomial fit to a dataset. Both exact and approximate data-fitting techniques are considered, and an application to linear regression is shown.

## 5.1 Exact Data Fitting with Polynomials

Consider the problem of finding a polynomial that passes through a set of *n* data points, where each data point is a point (*x*[*i*], *y*[*i*]) ∈ ℝ² (the real plane). For example, consider finding a polynomial to fit the four data points shown in [Fig. 5.1](#chapter5.xhtml_fig5_1). If the data points are in the solution set for the polynomial, then we say that the polynomial *fits* the data. For example, [Fig. 5.2](#chapter5.xhtml_fig5_2) shows several different polynomials that fit this data. The process of finding such a polynomial from a set data points is called *polynomial fitting*. When the polynomial fits the data exactly, it is called *polynomial interpolation*.

![Four data points in the real plane for polynomial fitting are presented in a scatter plot. The points are x equals 1 and y equals 3, x equals 2 and y equals negative 1, x equals 3 and y equals 2 and x equals 4 and y equals 1\. The set is non collinear and motivates choosing a polynomial degree to approximate their trend.](images/fig5_1.jpg)

Fig. 5.1: Four data points in the real plane that are to be fit with a polynomial. [Return to text.⏎](#chapter5.xhtml_b5fig5_1)

![Four sets of data points and fitted polynomials are presented in charts.](images/fig5_2.jpg) <details id="kfig5_2"><summary>Long Description for Figure 5.2</summary> 

The top left chart has points at 1, 3; 2, negative 1; 3, 2; and 4, 1 joined by a polynomial that decreases steeply, rises and then falls. The top right chart has points at 1, 3; 2, negative 1; 3, 2; and 4, 1 connected by a polynomial with two peaks and one trough. The bottom left chart has points at 1, 3; 2, 1; 3, 2; and 4, 1 fitted with a polynomial with two crests and two troughs. The bottom right chart has points at 1, 3; 2, negative 1; 3, 2; and 4, 1 connected by a polynomial that falls, rises to a crest, dips and rises again.</details> 

Fig. 5.2: Four data points with different polynomials that fit the data. [Return to text.⏎](#chapter5.xhtml_b5fig5_2)

We will show that if we have a unique set of *x*[*i*], then we can always find a polynomial of degree less than or equal to *n* − 1 that can fit the *n* data points exactly. Let the polynomial be

*p*(*x*) = *c*[0] + *c*[1]*x* + *c*[2]*x*² + …*c*[*n* − 1]*x*^(*n* − 1).

176\. To find a polynomial that fits the data, we want to solve for the coefficients *c*[0], *c*[1], …, *c*[*n* − 1] such that the output of the polynomial for each input *x*[*i*] is the corresponding value *y*[*i*]:

$$\begin{array}{ll} {p(x_{0})} & {= y_{0}} \\ {p(x_{1})} & {= y_{1}} \\ & {\cdots} \\ {p(x_{n - 1})} & {= y_{n - 1}.} \end{array}$$

The *i*th equation looks like

$$\begin{array}{l} {y_{i} = c_{0} + c_{1}y_{i} + c_{2}y_{i}^{2} + \ldots c_{n - 1}y_{i}^{n - 1}.} \end{array}$$(5.1)

At first glance, this may seem to be a set of **nonlinear** equations. But that is not the case, because all of the values for *x*[*i*] and *y*[*i*] are known. Thus, the powers of *x*[*i*] are all **deterministic constants**. For each *i*, (5.1) is a linear equation in the variables *c*[0], *c*[1], …*c*[*n* − 1]. Since we have *n* data points, this results in a system of *n* linear equations that we can put in the form

$$\begin{array}{l} {\mathbf{A}\mathbf{c} = \mathbf{y}.} \end{array}$$

Here, the coefficient matrix **A** is given by

$$\begin{array}{l} \begin{array}{l} {\mathbf{A} = \begin{bmatrix} 1 & x_{0} & x_{0}^{2} & x_{0}^{3} & \cdots & x_{0}^{n - 1} \\ 1 & x_{1} & x_{1}^{2} & x_{1}^{3} & \cdots & x_{0}^{n - 1} \\ \vdots & \vdots & \vdots & \vdots & \ddots & \cdots \\ 1 & x_{n - 1} & x_{n - 1}^{2} & x_{n - 1}^{3} & \cdots & x_{0}^{n - 1} \end{bmatrix}.} \end{array} \end{array}$$

The vector of variables **c** consists of the values of *c*[*i*] that we are trying to find,

$$\begin{array}{l} \begin{array}{l} {\mathbf{c} = \begin{bmatrix} c_{0} \\ c_{1} \\ \vdots \\ {c_{n - 1}.} \end{bmatrix}} \end{array} \end{array}$$

177\. The results vector is

$$\begin{array}{l} \begin{array}{l} {\mathbf{y} = \begin{bmatrix} y_{0} \\ y_{1} \\ \vdots \\ y_{n - 1} \end{bmatrix}.} \end{array} \end{array}$$

Provided that the set of *x*[*i*] points is unique, the matrix **A** will have full rank and thus be invertible. Therefore, we can find the coefficients of the polynomial to fit the data as

**c** = **A**^(−1)**y**.

Let's demonstrate this using the example data from [Fig. 5.1](#chapter5.xhtml_fig5_1):

```
 import numpy as np

x=np.array([[ 1, 2, 3, 4 ]]).T
y=np.array([[ 3, -1, 2, 1 ]]).T
```

```
 A=np.hstack((x**0, x**1, x**2, x**3))
A
```

```
 array([[ 1,   1,   1,   1],
       [ 1,   2,   4,   8],
       [ 1,   3,   9,  27],
       [ 1,   4,  16,  64]])
```

```
 import numpy.linalg as la

print(f'{la.det(A):.1f}')
```

```
 178\. 12.0
```

```
 c = la.inv(A) @ y
print(c.T)
```

```
 [[ 25\.   -34.66666667   14.5   -1.83333333]]
```

```
 import matplotlib.pyplot as plt

fig = plt.figure()
ax = fig.add_subplot(111)

# Plot the data
ax.scatter(x, y);

# Draw the polynomial
xl =np.linspace(-0.2, 4.2, 100)
y3 = 25 - 34.667*xl + 14.5*xl**2 - 1.8333*xl**3

plt.plot(xl, y3, 'C1')

ax.set_xlim(0.5, 4.25);
ax.set_ylim(-3, 6.5);
ax.spines['bottom'].set_position('zero');
```

![A set of 4 data points and a fitted polynomial are presented in a chart. The points are at 1, 3; 2, negative 1; 3, 2; and 4, 1\. The polynomial decreases steeply, reaches a trough below the horizontal axis near 2, rises to a crest near 3, and falls again after 4.](images/ufig5_1.jpg)

```
 A2=A[:, :3]
A2
```

```
 array([[ 1,   1,   1],
       [ 1,   2,   4],
       [ 1,   3,   9],
       [ 1,   4,  16]])
```

```
 la.matrix_rank(A2)
```

```
 3
```

```
 from sympy import Matrix

Ab2 = np.hstack( (A2, y) )
M2 = Matrix(Ab2)
M2.rref(pivots=False)
```

$$\left\lbrack \begin{array}{llll} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right\rbrack$$

The problem we will encounter with real data is that even if the data follows a low-order polynomial trend, noise in the data will require using a polynomial with the same order as the data to find an exact fit. Thus, in [Section 5.2](#chapter5.xhtml_sec5_2), we consider how to find a good polynomial fit to data when the polynomial order does not allow an exact fit.

Before we leave the topic of exact fits, let's also see what happens if the data can be fitted with a lower-order polynomial.

```
 y2 = np.array([[3, 8, 15, 24]]).T
```

![A dataset of 4 points is presented in a chart. The vertical axis ranges from 0 to 25 and the horizontal axis ranges from 1 to 4\. The points are at 1, 3; 2, 8; 3, 15; and 4, 24.](images/fig5_3.jpg)

Fig. 5.3: Second example dataset consisting of four data points in the real plane. [Return to text.⏎](#chapter5.xhtml_b5fig5_3)

```
 np.round(la.inv(A) @ y2, 10).T
```

```
 181\. array([[0., 2., 1., 0.]])
```

```
 plt.scatter(x, y2)
plt.plot(xl, 2*xl + xl**2, 'C1');
```

![A set of 4 data points with a fitted polynomial is presented in a chart. The points are at 1, 3; 2, 8; 3, 15; and 4, 24\. The polynomial passes smoothly through the points, starting near 0 on the vertical axis and curving upwards steeply as the horizontal values increase.](images/ufig5_2.jpg)

### 5.1.1 Summary and Discussion

In this section, I showed how to use linear algebra to find an exact polynomial fit to a sequence of points in the real plane. Given a set of *n* data points with different *x*[*i*], I showed how to find an interpolating polynomial of degree less than or equal to *n* − 1 that fits the data exactly. Since the coefficients matrix **A** created in this process is full rank, the interpolating polynomial is *unique*. Then you may be wondering — the beginning of this section shows many different polynomials interpolating the same four data points. If the interpolating polynomial is unique, how can this be? The answer is that I took some creative liberty. To create these different example polynomials, I first added additional points outside the plotted area. I then fitted the larger datasets with higher-order polynomials. The goal of showing these different plots was to motivate the discussion of polynomial fitting.

In the next section, I show how to find a polynomial to approximately fit a set of data points when the order of the polynomial is smaller than the number of data points.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/5-1](http://la4ds.net/5-1), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 5 to 1.](images/ufig5_3.jpg)

## 5.2 182\. Approximate Data Fitting

In [Section 5.1](#chapter5.xhtml_sec5_1), we showed that we can fit a dataset with *n* points with a polynomial of degree *n* − 1. However, we often want to fit the data with a lower-order polynomial, which can be more useful for describing the relation among the data and for making predictions. To illustrate this, let's compare COVID-19 rates to gross domestic product (GDP) per capita for the 50 US states. I have created a CSV file at [https://www.fdsp.net/data/covid-merged.csv](https://www.fdsp.net/data/covid-merged.csv) that for each state contains:

*   *state*: the state's name,

*   *cases*: the number of COVID-19 cases through April 30, 2020,

*   *population*: the US Census Bureau population estimate published in December 2019,

*   *gdp*: the GDP as of the fourth quarter of 2019 as reported by the US Department of Commerce, and

*   *urban*: the Urban Index, which is the percentage of the state's population that lives in urban areas, as determined by the US Census Bureau, as of 2010.

[Fig. 5.4](#chapter5.xhtml_fig5_4) shows a plot of normalized COVID rates versus GDP for the 50 states. The *x*-axis is the GDP per capita, reported in 1000s of dollars ($K), and the *y*-axis is the COVID rate per 1000 residents.

![Data for 50 states are presented in a scatter plot. The horizontal axis shows gross domestic product per capita in thousand dollars from 40 to 90\. The vertical axis shows the COVID rate per 1000 residents from 0 to 16\. Most points are clustered between 45 and 70 thousand dollars, with COVID rates below 5\. A few points appear higher with COVID rates between 8 and 16, and one outlier appears near 90 thousand dollars with a COVID rate above 16.](images/fig5_4.jpg)

Fig. 5.4: Covid rates for GPD per capita for the 50 states of the USA. [Return to text.⏎](#chapter5.xhtml_b5fig5_4)

It is numerically challenging to find the correct polynomial coefficients for the exact fit using the approach presented in [Section 5.1](#chapter5.xhtml_sec5_1) because of computational errors. To see why such a fit would not be particularly useful even if we could find it, consider the first 10 data points and the corresponding 9th-degree interpolation polynomial, which are shown in [Fig. 5.5](#chapter5.xhtml_fig5_5). This polynomial is not useful because it doesn't provide a meaningful description of the relation among the data and can't be useful to make reasonable predictions – it produces negative and highly nonmonotonic predictions of the normalized COVID-19 rates. Instead, we want to figure out how to find a good **approximate** polynomial fit with a lower-order polynomial.

![A set of 10 points and a fitted ninth order polynomial are presented in a chart. The horizontal axis shows the percentage of urban areas from 40 to 100\. The vertical axis shows the per capita COVID rate from negative 600 to 1000\. The polynomial oscillates sharply, with large peaks and troughs between 55 and 75, then smaller oscillations flattening as it approaches 100\. The points are positioned at intervals along the curve from about 55 to 95.](images/fig5_5.jpg)

Fig. 5.5: First 10 points of COVID rate and GDP data with ninth order polynomial fit. [Return to text.⏎](#chapter5.xhtml_b5fig5_5)

183\. Before considering the general polynomial fitting problem, we start with a common problem encountered in statistics in which the data is fit with a linear equation.

### 5.2.1 Application to Linear Regression

Consider the relation between GDP per capita and COVID rates shown in [Fig. 5.4](#chapter5.xhtml_fig5_4). We often want to understand whether there is a relationship between two variables or features in a dataset, and one of the simplest ways to determine if data are related is to determine the best line of fit and see if the slope is nonzero. This is called *linear regression* and if the line of fit is chosen to minimize the total squared error to the data, this is called *ordinary least squares (OLS)*. We can use the equations for solving for the linear least-squares solution from [Section 4.5](#chapter4.xhtml_sec4_5) to find the OLS solution to the linear regression problem.

In linear regression, we usually classify the variables as either *explanatory variables* or *response variables*. We generally consider only one response variable at a time and classify the regression based on the number of explanatory variables:

Consider first the simple linear regression problem. We wish to find an equation *y* = *m**x* + *b* that best matches the observed data (*y*[*i*], *x*[*i*]), where *m* is the slope of the line and *b* is the *y*-intercept. Let **x** and **y** be vectors of the observed explanatory and response values; note that the order of the data in the vectors matters to the extent that *x*[*i*] and *y*[*i*] must be 184\. a single observed pair of values. Let's let **c**[1] = [*m**b*]^(*T*) be a vector of coefficients, which we wish to solve for. Then the resulting linear equations can be written in matrix form as

$$\begin{array}{l} {\mathbf{y} = \begin{bmatrix} \mathbf{x} & 1 \end{bmatrix}\mathbf{c}_{1},} \end{array}$$

where 1 is a ones-vector of the same length as **x** and **y**.

This is usually an overdetermined set of equations. Let **A**[1] = [**x**1]. Then we will find the least-squares solution to minimize  ∥ **A**[1]**c**[1] − **y**∥. Comparing to Equation 4.7, we see that the OLS solution is **A**[1]^†**y**. Let's demonstrate this with an example.

```
 import pandas as pd
covid = pd.read_csv( 'https://www.fdsp.net/data/covid-merged.csv' )

covid['gdp_norm'] = covid['gdp'] / covid['population'] * 1000;
covid['cases_norm'] = covid['cases'] / covid['population'] * 1000
```

```
 x = covid['gdp_norm']
y =   covid['cases_norm']
A1 = np.vstack( (x ,
                  np.ones_like(x)
                 ) ).T
A1[:5]
```

```
 array([[47.06126732,   1\.   ],
       [74.73866953,   1\.   ],
       [52.07219899,   1\.   ],
       [43.93804236,   1\.   ],
       [81.11414283,   1\.   ]])
```

```
 185\. c1 = la.pinv(A1) @ y
print(c1)
```

```
 [ 0.13790867 -5.8341525 ]
```

```
 m = c1[0]
b = c1[1]
y_fit1 = m*x + b

plt.scatter(x, y)
plt.xlabel("GDP per capita ($K)")
plt.ylabel("Covid rate per 1000 residents");

plt.plot(x, y_fit1, color='C1');
```

![A fitted line is presented in a scatter plot. The horizontal axis shows gross domestic product per capita in thousand dollars from 40 to 95\. The vertical axis shows the COVID rate per 1000 residents from 0 to 16\. Data points are spread across the chart, with most values below 5\. A positive slope passes through the data, indicating an upward trend between gross domestic product per capita and the COVID rate.](images/ufig5_4.jpg)

```
 la.norm(y - y_fit1)**2
```

```
 354.30246867168444
```

186\. Let's see if we can reduce that error rate by using multiple linear regression, where we will use more than one explanatory variable. Let **x**[0], **x**[1], …, **x**[*k* − 1] be vectors, where vector **x**[*i*] is the data for explanatory variable *i*. Then **A**[*k*] will be

$$\begin{array}{l} {\mathbf{A}_{k} = \begin{bmatrix} \mathbf{x}_{0} & \mathbf{x}_{1} & \ldots & 1 \end{bmatrix}.} \end{array}$$

Then the OLS solution to **y** = **A**[*k*]**c** is **c** = **A**[*k*]^†**y**. Let's test this with an example:

```
 A2 = np.vstack( (covid['gdp_norm'],
                 covid['urban'],
                 np.ones_like(covid['urban'])
                ) ).T
A2[:5]
```

```
 array([[47.06126732, 59.04   ,   1\.   ],
       [74.73866953, 66.02   ,   1\.   ],
       [52.07219899, 89.81   ,   1\.   ],
       [43.93804236, 56.16   ,   1\.   ],
       [81.11414283, 94.95   ,   1\.   ]])
```

```
 c2 = la.pinv(A2) @ y
c2
```

```
 array([ 0.10879662,   0.04307567, -7.19829654])
```

```
 187\. ecovid = Acovid @ xcovid - bcovid
la.norm(ecovid)**2
```

```
 340.84175401395896
```

As usual, there is an easy way to implement simple or multiple linear regression using one of the common Python data science libraries, scikit-learn. We will import the LinearRegression() function from the sklearn.linear submodule. LinearRegression returns an object with methods to perform tasks like fitting the model to the data (in this case, performing OLS) and calculating predicted values using the fitted model. When using LinearRegression(), it will already include a constant term, so we only need to pass the first two columns of Ak to the fit() method:

```
 from sklearn.linear_model import LinearRegression

lr = LinearRegression()
lr.fit(Ak[:, :2], y);
```

The coefficients and constant term of the linear fit are given by

```
 lr.coef_, lr.intercept_
```

```
 (array([0.10879662, 0.04307567]), -7.198296541829917)
```

These match the ones we found using NumPy.

### 5.2.2 Finding an Approximate Polynomial Fit to Data

Now consider the problem of trying to find a polynomial *p*(*x*) to fit a sequence of data points (*x*[0], *y*[0]), (*x*[1], *y*[1]), , …, (*x*[*n* − 1], *y*[*n* − 1]). In [Section 5.1](#chapter5.xhtml_sec5_1), we showed how to find an exact fit with a polynomial of degree *n* − 1. However, if we wish to fit the data with a polynomial of degree *m* < *n* − 1, we may need to find an approximate fit. As before, we will use squared error as our measure of “good” and try to minimize the total squared error between the approximation and the data. Thus, if our polynomial fit is *p*(*x*), then we want to choose the coefficients of *p*(*x*) to minimize

$$\sum\limits_{i}\left\lbrack y_{i} - p(x_{i}) \right\rbrack^{2}.$$(5.2)

Let's reformulate this to better reveal the nature of the problem. Let *n* be the number of data points, and let *m* < *n* be the degree of the polynomial that we want to use to 188\. approximate the data. Then the polynomial is of the form *p*(*x*) = *c*[0] + *c*[1]*x*[1] + *c*[2]*x*² + …*c*[*m* − 1]*x*^(*m* − 1). We can calculate all of the polynomial values using the matrix equation

$$\begin{array}{l} {\begin{bmatrix} 1 & x_{0} & x_{0}^{2} & {\ldots x_{0}^{m - 1}} & \\ 1 & x_{1} & x_{1}^{2} & {\ldots x_{1}^{m - 1}} & \\ \ldots & \ldots & \ldots & \ddots & \ldots \\ 1 & x_{n - 1} & x_{n - 1}^{2} & {\ldots x_{n - 1}^{m - 1}} & \end{bmatrix}\begin{bmatrix} c_{0} \\ c_{1} \\ c_{2} \\ \ldots \\ c_{m - 1} \end{bmatrix}.} \end{array}$$

Let **x** = [*x*[0], *x*[1], …, *x*[*n* − 1]]^(*T*). Then we can write the left matrix in this equation concisely as **A**[*m*] = [1**x****x**²…**x**^(*m* − 1)], where we use **x**^(*i*) to denote

$$\begin{array}{l} {\mathbf{x}^{i} = \begin{bmatrix} x_{0}^{i} \\ x_{1}^{i} \\ \vdots \\ x_{n - 1}^{i} \end{bmatrix}.} \end{array}$$

Letting **y** = [*y*[0], *y*[1], …, *y*[*n* − 1]]^(*T*), we can rewrite (5.2) as

 ∥ **A**[*m*]**c** − **y**∥².

Note that **A**[*m*]**c** − **y** is a linear equation, even though *p*(*x*) is a polynomial; this is because it is linear in the **coefficients** of the polynomial. Thus, this is exactly the same type of ordinary least-squares problem that we encountered in [Section 4.5](#chapter4.xhtml_sec4_5). Provided the Gram matrix **A**[*m*]^(*T*)**A**[*m*] is invertible, the solution is **c** = **A**[*m*]^†**y**. (If the Gram matrix is not invertible, the rows of **A**[*m*] are linearly dependent, and the size of the **A**[*m*] matrix can be reduced by dropping a row and hence reducing the order of the polynomial by 1\. This can be repeated until the Gram matrix is invertible.)

Let's apply this to find a low-order polynomial fit to the COVID data shown at the beginning of this section:

$$\begin{array}{l} {\mathbf{A}_{2} = \begin{bmatrix} 1 & x_{0} & x_{0}^{2} \\ 1 & x_{1} & x_{1}^{2} \\ \vdots & \vdots & \vdots \\ 1 & x_{n - 1} & x_{n - 1}^{2} \end{bmatrix}.} \end{array}$$

We begin by creating this matrix as a NumPy array. The function make_power_matrix() below takes as input a vector and a maximum degree. It returns a matrix whose columns are consecutive powers of the input vector, from degree 0 up to the specified degree[¹](#chapter5.xhtml_fn5_1).

```
 189\. def make_power_matrix(xdata, degree):
  """stack the powers of the xdata into columns
        of a matrix to use in finding LS solution

  inputs:
    xdata:     column vector of input data
    degree: maximum degree to raise data to

  output:

    power_matrix: matrix whose columns are the powers of xdata from 0 to degree
  """

  # Convert to ndarray, for instance for Pandas Series
  if type(xdata) != np.ndarray:
    xdata = np.array(xdata)

  # If passed a vector, convert to column array
  if len(xdata.shape) == 1:
    xdata = xdata[:, np.newaxis]

  # Initialize the first column
  power_matrix = np.ones_like(xdata)

  # Then consecutively add the powers
  for i in range(1,degree+1):
    power_matrix = np.hstack( (power_matrix, xdata**i) )

  return power_matrix
```

The first five rows of the A2 matrix are shown below:

```
 A2 = make_power_matrix(covid['gdp_norm'], 2)
print(A2[:5])
```

```
 [[1.00000000e+00 4.70612673e+01 2.21476288e+03]
 [1.00000000e+00 7.47386695e+01 5.58586872e+03]
 [1.00000000e+00 5.20721990e+01 2.71151391e+03]
 [1.00000000e+00 4.39380424e+01 1.93055157e+03]
 [1.00000000e+00 8.11141428e+01 6.57950417e+03]]
```

Let's confirm that the columns of A2 are linearly independent by checking that the determinant of its Gram matrix is nonzero:

```
 la.det(A2.T @ A2)
```

```
 190\. 495814305459.11523
```

Then the LS solution for the coefficients of the quadratic is given by **A**[2]^†**y**, which is calculated as follows:

```
 c2 =la.pinv(A2) @ covid['cases_norm']
print(c2)
```

```
 [ 2.00857605e+01 -6.91061062e-01   6.39882763e-03]
```

The resulting quadratic is approximately *p*(*x*) = 20.1 − 0.691*x* + 0.0064*x*². The resulting fit is shown in [Fig. 5.6](#chapter5.xhtml_fig5_6). Code to generate this plot is available online at [la4ds.net/5-2](http://la4ds.net/5-2). The quadratic fit is nonmonotonic — it decreases and then increases. Several possible explanations for this are:

*   It may be some real phenomenon that causes this in the data.

*   It may be because of randomness of the data.

*   It may because of limitations with such a low-order fit.

![A quadratic fitted curve is presented in a scatter plot. The horizontal axis shows gross domestic product per capita in thousand dollars from 30 to 100\. The vertical axis shows cases per 1000 residents from 0 to 16\. Most points are clustered between 40 and 70 thousand dollars, with case rates below 5\. The quadratic curve dips near 50 thousand dollars and rises steeply after 70 thousand dollars, reaching higher case rates as gross domestic product per capita increases.](images/fig5_6.jpg)

Fig. 5.6: Least-squares quadratic fit to COVID data. [Return to text.⏎](#chapter5.xhtml_b5fig5_6)

The squared error is easily calculated by substituting this solution back into the equation ∥**A**[2]**c** − **y**∥²:

```
 la.norm(A2 @ c2 - covid['cases_norm'])**2
```

```
 295.2365377484128
```

191\. This is the lowest squared error that we have achieved yet. Since the overall trend seems from the graph to be that the normalized COVID rates increase with normalized GDPs, let's see if a higher-order polynomial fits the data better. The following code determines the cubic (third-order) least-squares fit. The resulting curve is shown with the data in [Fig. 5.7](#chapter5.xhtml_fig5_7).

![A cubic fitted curve is presented in a scatter plot.](images/fig5_7.jpg) <details id="kfig5_7"><summary>Long Description for Figure 5.7</summary> 

The horizontal axis shows gross domestic product per capita in thousand dollars from 30 to 100\. The vertical axis shows cases per 1000 residents from negative 5 to 20\. Data points are scattered mainly between 40 and 80 thousand dollars, with case rates below 10\. The cubic curve starts at negative 5, rises gradually, levels near 50 thousand dollars, then climbs steeply after 70 thousand dollars, reaching higher case rates beyond 15.</details> 

Fig. 5.7: Least-squares cubic fit to COVID data. [Return to text.⏎](#chapter5.xhtml_b5fig5_7)

```
 A3 = make_power_matrix(covid['gdp_norm'], 3)
c3 =la.pinv(A3) @ covid['cases_norm']
print(c3)
```

```
 [-6.59326652e+01   3.48324894e+00 -5.92229731e-02   3.34328413e-04]
```

The cubic polynomial shows an interesting trend in that it is basically flat for most values of the percentage of GDP per capita, but then increases when the GDP per capita exceeds $75K. It has the deficiency that it goes negative for small values of the Urban Index. However, those values are outside the range of the data, so this is not necessarily a severe problem. Let's check the error achieved by the cubic polynomial fit:

```
 la.norm(A2 @ c2 - covid['cases_norm'])**2
```

```
 260.6011960010392
```

The error has been reduced again from 295 for the quadratic fit to 260.6 for the cubic fit. The error will always decrease if we increase the order of the polynomial fit, but the resulting polynomial may not be useful as a model for the data, as we have seen before. The graph below shows the error as a function of the degree of the polynomial for degrees up to 18:

```
 192\. errors = []
max_deg=18
for deg in range(1,max_deg):
  Ax = make_power_matrix(covid['gdp_norm'], deg)
  cx =la.pinv(Ax) @ covid['cases_norm']
  ex = la.norm(Ax @ cx - covid['cases_norm'])**2
  errors +=   [ex]

plt.plot(range(1,max_deg), errors);

plt.xlabel('Degree of polynomial fit')
plt.ylabel('Norm squared of error');
```

![The relation between the degree of polynomial fit and the norm squared of error is plotted in a line chart. The horizontal axis ranges from 1 to 17 for the degree of polynomial fit. The vertical axis ranges from 220 to 360 for the norm squared of error. The curve begins near 355 at degree 1, drops steeply to about 240 by degree 4, and then stays nearly flat with small variations between 235 and 240 through degree 17.](images/ufig5_5.jpg)

Beyond this point, numerical errors make the polynomial approximation process break down. But we can see that up through degree 18, there is little gain in using a polynomial fit with degree greater than 4\. This is typical behavior, and this transition from a steep decrease in error to a more gradual one (an “elbow in the curve”) is often used to select the degree of fit.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/5-2](http://la4ds.net/5-2), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 5 to 2.](images/ufig5_6.jpg)

## 5.3 193\. Chapter Summary

This chapter focused on problems of finding polynomials to fit a set of data points. We started with showing how to find a polynomial to exactly fit a set of data points by solving a system of linear equations, provided the degree of the polynomial is sufficiently large. Then we considered a special case where the number of data points is usually much larger than the polynomial degree: linear regression. We showed how to use ordinary least squares to find the solution that minimizes the total squared error from the polynomial to the data. Then we applied the same approach to approximate polynomial fitting/polynomial regression.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/5-3](http://la4ds.net/5-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 5 to 3.](images/ufig5_7.jpg)194\.

# 6Transforming Data

DOI: [10.1201/9781032664088-6](https://doi.org/10.1201/9781032664088-6)

This chapter focuses on techniques to represent data in different ways. I will show how to represent a group of vectors using another set of universal or specific vectors, called a *basis*. We will investigate one important application of this, which is transforming time-domain signals into the frequency domain. I will also discuss techniques to represent a group of vectors by a set of vectors with lower dimensionality. We will investigate applications of this to the reception of communication signals in noise and to dimensionality reduction.

## 6.1 Representing a Vector Using Projections: Spanning Sets and Bases

As shown in [Section 2.6.2](#chapter2.xhtml_sec2_6_2), vector projection allows us to determine how to represent an arbitrary *n*-vector **b** in terms of a reference vector **a**. Then given a sufficient set of reference *n*-vectors **a**[0], **a**[1], …, we should be able to reconstruct the original vector in terms of its vector projections *p**r**o**j*[**a**[0]]**b**, *p**r**o**j*[**a**[1]]**b**, …. Let's use an example to demonstrate some conditions in which this is possible.

In [Section 3.4.3](#chapter3.xhtml_sec3_4_3), we showed how matrix multiplication can be used to rotate a set of data points in two-dimensional space. Let's delve deeper into this idea of representing a vector using a rotated set of axes to build the basic concepts we need for general vector representations. Let's start by formalizing the way we usually represent a vector in two- or three-dimensional Euclidean space. Any vector in these spaces can be written as a sum of scaled versions of unit vectors from the *standard basis*:

It is worth noting two important properties of the vectors in any standard basis. Below, we show the properties for ℝ³ as an example.

1.  195\. They are normal vectors:  ∥ **e**[*x*] ∥  =  ∥ **e**[*x*] ∥  =  ∥ **e**[*z*] ∥  = 1

2.  They are mutually orthogonal, meaning that any pair of vectors is orthogonal. In ℝ³, **e**[*x*] ⋅ **e**[*y*] = 0, **e**[*x*] ⋅ **e**[*z*] = 0, and **e**[*y*] ⋅ **e**[*z*] = 0.

Any set of vectors satisfying these two properties is called an *orthonormal set*:

We can interpret the components of an arbitrary vector as the coefficients of a linear combination of the standard basis vectors. For example, if **w** = [*a*, *b*], then **w** = *a***e**[*x*] + *b***e**[*y*].

```
 196\. import numpy as np
from numpy.linalg import norm

w = np.array([2, 1.5])
ex = np.array([1, 0])
ey = np.array([0, 1])

wpx = w@ex * ex / norm(ex)**2
print(f'Projection of z onto e_x = {wpx}')

wpy = w@ey * ey / norm(ey)**2
print(f'Projection of z onto e_y = {wpy}')
```

```
 Projection of z onto e_x = [2\. 0.]
Projection of z onto e_y = [0\. 1.5]
```

![The vector w equals 2, 1.5 is represented as a linear combination of basis vectors. The horizontal component, 2 times e sub x, is shown along the axis. The vertical component, 1.5 times e sub y is shown upward. The resultant vector w is drawn from the origin to the point 2, 1.5, combining the horizontal and vertical components.](images/fig6_1.jpg)

Fig. 6.1: Representation of **w** = [2, 1.5] as linear combination of standard basis vectors **e**[*x*] and **e**[*y*]. [Return to text.⏎](#chapter6.xhtml_b6fig6_1)

Suppose we create new axes represented by unit vectors **e**[*x*, *θ*] and **e**[*y*, *θ*] that are rotated *θ* degrees from the standard basis.

```
 theta_r = np.deg2rad(60)
ex60 = np.array([   np.cos(theta_r), np.sin(theta_r)])
ey60 = np.array([ -np.sin(theta_r), np.cos(theta_r)])

print(f'x-axis rotated by 60 deg CCW = {ex60}')
print(f'y-axis rotated by 60 deg CCW = {ey60}')
```

```
 x-axis rotated by 60 deg CCW = [0.5          0.8660254]
y-axis rotated by 60 deg CCW = [-0.8660254    0.5         ]
```

```
 197\. norm(ex60), norm(ey60)
```

```
 (1.0, 1.0)
```

```
 np.round(ex60 @ ey60, 10)
```

```
 -0.0
```

Now lets consider what happens if we transform a vector by projecting it onto a rotated set of axes, **e**[*x*, *θ*] and **e**[*y*, *θ*].

```
 wpx = w @ ex60
wpy = w @ ey60

print(f'The scalar projections of w onto the rotated axes: {wpx:.2f}, {wpy:.2f}')
```

```
 The scalar projections of w onto the rotated axes: 2.30, -0.98
```

```
 198\. wx = wpx * xp
wy = wpy * yp
plotvec(xp, yp, width=0.005, colors=['k', 'k'])
plotvec(wx, wy, newfig=False, width=0.02, color_offset=3, alpha=0.7)
plt.xlim([-2, 2])
plt.ylim([-1, 2]);
```

![Three vectors are drawn from the origin. The horizontal axis ranges from negative 2 to 2, and the vertical axis ranges from negative 1 to 2\. One vector extends upward to the right with coordinates close to 1.5, 2\. Another vector extends downward to the right with coordinates about 1, negative 0.5\. The third vector extends upward to the left with coordinates about negative 0.5, 0.5.](images/ufig6_1.jpg)

```
 plotvec(w, width=0.005, colors=['k'])
plotvec(wx + wy, newfig=False, width=0.02, color_offset=3, alpha=0.7)
```

![A single vector is drawn from the origin to the point 2, 1.5\. The horizontal axis ranges from negative 1 to 3, and the vertical axis ranges from negative 1 to 2.5.](images/ufig6_2.jpg)

```
 199\. e = w - (wx + wy)
print(f'The energy in the error vector is {norm(e) : .3f}')
```

```
 The energy in the error vector is 0.000
```

In the results above, we still show **w** and the sum of the vector projections **on the original axes**. To translate **w** to the rotated axes, we create a new vector **w**[*θ*] for which the components are the scalar projections of **w** onto the rotated axes:

```
 w60 = np.array([wpx, wpy])
```

```
 plotvec(w, w60, labels=['$\mathbf{w}$', '$\mathbf{w}_{60}$'])
plt.xlim([-1, 3])
plt.ylim([-1.5, 2])
```

```
 (-1.5, 2.0)
```

![Two vectors are drawn from the origin. The horizontal axis ranges from negative 1 to 3 and the vertical axis ranges from negative 1.5 to 2\. The vector w extends upward to the right to the point 2, 1.5\. The vector w sub 60 extends downward to the right to the point 2, negative 1.](images/ufig6_3.jpg)

```
 theta = np.arccos(w60 @ w / norm(w) / norm(w60))
print(f'theta = {np.rad2deg(theta): .2g}')
```

```
 theta =   60
```

```
 print(f'Length of w = {norm(w) : .2f}')
print(f'Length of w projected onto rotated axes = {norm(w60) : .2f}')
```

```
 Length of w = 2.50
Length of w projected onto rotated axes = 2.50
```

We say that 𝒮 = {**e**[*x*, *θ*], **e**[*y*, *θ*]} is a *spanning set* for ℝ² (or say that 𝒮 *spans* ℝ²):

Note that we cannot remove either of the vectors from 𝒮 and still be able to represent everything in ℝ². For example, we need both rotated axis vectors to represent **w**. We say that 𝒮 is *minimal*:

An equivalent condition for a spanning set to be minimal is that the vectors in the spanning set are linearly independent.

A minimal spanning set is also called a basis:

The plural of basis is *bases* (pronounced “base-ease”).

We can always find a basis that is an orthonormal set, and such a basis is called an orthonormal basis:

There are generally multiple bases for any vector space 𝕍, but they all have the same *cardinality*:202\.

We will only consider the cardinality for finite sets. The cardinality of a basis for a vector space 𝕍 is called its *dimension*:

For **R**^(*n*), one basis is ℬ[*n*] = {**e**[0], **e**[1], …, **e**[*n* − 1]}, where each **e**[*i*] is taken to be the *n*-vector that consists of all zeros except for a 1 in position *i*. Thus, the dimension of **R**^(*n*) is |ℬ[*n*]| = *n*. Even when limiting to real *n*-vectors, there are infinitely many other vector spaces other than ℝ^(*n*). One common way to form such a vector space is to specify a set of vectors 𝒱 and then specify the vector space 𝕍 as the *span* of 𝒱:

I.e., if |𝒱| = *n*, then *s**p**a**n*(𝒱) contains every vector of the form *c*[0]**v**[0] + *c*[1]**v**[1] + … + *c*[*n* − 1]**v**[*n* − 1] for all *v*[*i*] ∈ 𝒱 and all real constants *c*[*i*]. By definition, 𝒱 is a spanning set for *s**p**a**n*(𝒱). If 𝒱 is a set of linearly independent vectors, then 𝒱 is a basis for *s**p**a**n*(𝒱).

![A three dimensional plane defined by x plus y plus z equals 0 is shown as a slanted surface. The axes x, y, z are labeled from about negative 10 to 10\. The surface passes through the origin. The basis vectors given are 1, negative 1, 0 and 1, 0, negative 1.](images/fig6_3.jpg)

Fig. 6.3: The three dimensional vector space with basis {[1, −1, 0]^⊺, [1, 0, −1]^⊺} can be viewed as the plane shown, which corresponds to the solution set of *x* + *y* + *z* = 0. [Return to text.⏎](#chapter6.xhtml_b6fig6_3)

### 6.1.1 Applications of Alternative Bases

Alternative bases are useful for many different purposes in data science and engineering:

1.  Alternative bases can be used to provide an alternative interpretation of data in terms of features such as frequency.

2.  Alternative bases can be used when we want to detect signals embedded in noise by projecting the noisy signal into those dimensions that enhance the signal components and suppress the noise.

3.  204\. Alternative bases can be used when we want to reduce the dimensionality of a set of vectors. Instead of throwing away some particular elements of a vector, we can find a basis that captures the most important features of a set of vectors, resulting in a smaller number of elements in a lossy representation. This can be useful for:

    1.  Plotting high-dimensional data by projecting the data onto a basis that reduces the data to 3 dimensions or fewer.

    2.  Applying two-dimensional statistical techniques (like 2-D regression) to high-dimensional data.

    3.  Reducing the complexity of statistical methods, signal processing techniques, or machine learning algorithms by eliminating redundant or irrelevant information.

    4.  Performing data compression by preserving the most important information and discarding the least important information.

I will demonstrate these in the following sections. In the next section, I show how an alternative basis constructed from complex sinusoids can be used to find the frequency content of time-domain vectors.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/6-1](http://la4ds.net/6-1), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 6 to 1.](images/ufig6_4.jpg)

## 6.2 Universal Bases and the Discrete Fourier Transform

There are two fundamental types of bases for sets of vectors:

1.  *Universal bases* can represent every vector in a Euclidean vector space, ℝ^(*n*). For example, the rotated axis vectors used in the last section can represent every vector in ℝ².

2.  *Set-specific bases* can represent every vector in the span of a specified set but generally cannot represent every real vector of the same size.

In this section, we consider a particular universal basis made out of sinusoids. This type of basis is often applied to time-series data. When time-series data is represented using sinusoidal basis functions, the representation characterizes the frequency content of the signal. This frequency representation is useful in many applications, including:205\.

1.  **Audio:** the frequency representation can be used to analyze or manipulate the frequency content of speech or music signals. For instance, the frequency representation can be used for equalization, pitch shifting, or noise removal.

2.  **Financial data:** the frequency representation can be used to identify patterns in price changes of stocks or commodities.

3.  **Mechanical signals:** time-series data from mechanical systems, such as an engine, turbine, or machine, can be used to identify vibrations.

4.  **Biological data:** time-series data, such as electrical signals from the brain or heart, can be analyzed to detect medical problems.

### 6.2.1 Sinusoidal Basis

Let's begin by generating a set of sinusoidal basis vectors. We can generate such a set as the rows of a special matrix called a Discrete Fourier Transform (DFT) matrix. We will show how to generate a DFT matrix using NumPy and how to interpret it using plots. Readers who want to understand the math behind DFT matrices can refer to the Wikipedia page: [https://en.wikipedia.org/wiki/DFT_matrix](https://en.wikipedia.org/wiki/DFT_matrix).

The DFT matrix for length-64 vectors can be created using NumPy functions[¹](#chapter6.xhtml_fn6_1) as follows:

```
 import numpy as np

dft_len = 64
dft =   np.fft.fft(np.eye(dft_len), norm='ortho')
print(np.round(dft, 4))
```

```
 [[0.125 +0.j     0.125 +0.j        0.125 +0.j   … 0.125 +0.j
  0.125 +0.j     0.125 +0.j    ]
 [0.125 +0.j     0.1244-0.0123j 0.1226-0.0244j … 0.1196+0.0363j
  0.1226+0.0244j 0.1244+0.0123j]
 [0.125 +0.j     0.1226-0.0244j 0.1155-0.0478j … 0.1039+0.0694j
  0.1155+0.0478j 0.1226+0.0244j]
 …
 [0.125 +0.j     0.1196+0.0363j 0.1039+0.0694j … 0.0793-0.0966j
  0.1039-0.0694j 0.1196-0.0363j]
 [0.125 +0.j     0.1226+0.0244j 0.1155+0.0478j … 0.1039-0.0694j
  0.1155-0.0478j 0.1226-0.0244j]
 [0.125 +0.j     0.1244+0.0123j 0.1226+0.0244j … 0.1196-0.0363j
  0.1226-0.0244j 0.1244-0.0123j]]
```

We can interpret the complex entries of a given row of the DFT matrix as follows:

*   The *real* parts are samples of a cosine function at some frequency.

*   The *imaginary* parts are samples of the negative of a sine function at the same frequency.

The frequencies increase with the row number for the first half of the rows, and then decrease during the second half of the rows. Examples of these sinusoids are shown in [Fig. 6.4](#chapter6.xhtml_fig6_4), which includes separate plots of the real and imaginary components of rows 0, 1, and 4 of the FFT matrix[²](#chapter6.xhtml_fn6_2).

![The plots present real and imaginary parts of Fast Fourier transform vectors 0, 1, and 4.](images/fig6_4.jpg) <details id="kfig6_4"><summary>Long Description for Figure 6.4</summary> 

The left plot shows the real part. Row 0 is a flat line at about 0.12\. Row 1 is a cosine curve starting at 0.12, dipping to negative 0.12 near 40, and rising back to 0.12 by 65\. Row 4 is a rapidly oscillating cosine curve between positive 0.12 and negative 0.12\. The right plot shows the imaginary part. Row 0 is a flat line at 0\. Row 1 is a sine curve starting at 0, rising to about 0.12 near 35, and returning near 0 at 65\. Row 4 is a rapidly oscillating sine curve between positive 0.12 and negative 0.12.</details> 

Fig. 6.4: Plots of the real and imaginary components of FFT vectors 0, 1, and 4. [Return to text.⏎](#chapter6.xhtml_b6fig6_4)

207\. Let's confirm that all of the rows have unit norm:

```
 np.linalg.norm(dft, axis=1)
```

```
 array([1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
       1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
       1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.,
       1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1., 1.])
```

The frequencies are such that all of the sinusoids at all of the frequencies are orthogonal, and this results in the complex vectors being orthogonal. For complex vectors **a** and **b**, the inner product is defined as **a** ⋅ **b**^*, where the elements of **b**^* are the complex conjugates of the elements in **b**. Then if we take any two rows, we will get an inner product of zero:

```
 np.round(dft[0]@np.conj(dft[4]), 10), np.round( dft[1]@np.conj(dft[4]), 10)
```

```
 ((-0+0j), 0j)
```

Let's start by analyzing the frequency content of a simple signal before using the DFT to analyze real data.

```
 import scipy.signal
offset=4
t = np.linspace(0, 8*(64+offset)/64*np.pi, 64+offset)[offset:]
sq = scipy.signal.square(t)

plt.plot(sq);
plt.title('Length-64 square wave with 4 cycles');
```

![A periodic waveform is shown with values alternating between 1 and negative 1\. The horizontal axis ranges from 0 to 65\. The vertical axis ranges from negative 1 to 1\. The waveform stays flat at 1, drops sharply to negative 1, remains flat, and then rises sharply back to 1, repeating this pattern four times across the axis range.](images/ufig6_5.jpg)

```
 sq @ dft[0]
```

```
 0j
```

```
 def print_projections(signal, dft_matrix, rows, suppression_threshold = 0):
 ''' print the scalar projection between the signal vector
      and the rows of the dft matrix   '''
 for row in rows:
    proj = sq @ dft[row]
    if abs(proj) > suppression_threshold :
      print(f'scalar projection of row {row}: {proj:.2f}')
```

```
 print_projections(sq, dft, [1, 2])
```

```
 scalar projection of row 1: 0.00-0.00j
scalar projection of row 2: 0.00+0.00j
```

```
 print_projections(sq, dft, [3, 4], suppression_threshold = 0.05)
```

```
 scalar projection of row 4: 5.03+1.00j
```

```
 plt.plot(sq)
plt.plot(2*np.real(dft[4]@sq * dft[4]));
```

![Two periodic waveforms are displayed on the same axes. The horizontal axis ranges from 0 to 65, and the vertical axis ranges from negative 1.5 to 1.5\. One waveform is a square wave alternating between 1 and negative 1 with flat tops and bottoms. The second waveform is a cosine wave oscillating smoothly between 1 and negative 1, aligning closely with the square wave but curving through the transitions.](images/ufig6_6.jpg)

Now let's find what other projections are nonzero for the first half of the DFT functions:

```
 print_projections(sq, dft, range(5, 32), suppression_threshold=0.05)
```

```
 scalar projection of row 12: -1.50-1.00j
scalar projection of row 20: 0.67+1.00j
scalar projection of row 28: -0.20-1.00j
```

Every 8th frequency component has a nonzero frequency component. The code below combines different numbers of projections. The approximation is plotted versus the original square wave after each new vector projection is added:210\.

```
 fig, axs = plt.subplots(1, 3, figsize=(8,4) )

approximation = 2 * np.real(np.conj(dft[4]) @ sq * dft[4])

rows=[4]

for i, row in enumerate([12,20, 28]):
  approximation += 2 * np.real(np.conj(dft[row]) @ sq * dft[row])

  ax = axs[i]
  ax.plot(sq)
  ax.plot(approximation)
  rows += [row]
  ax.set_title(f'Square wave & approximation\nusing rows {rows}')

plt.tight_layout()
```

![Three square waves with Fourier approximations are shown side by side.](images/ufig6_7.jpg) <details id="kufig6_7"><summary>Long Description Unnumbered Figure 1</summary> 

The left plot compares the square wave with its approximation using rows 4 and 12, producing oscillations that roughly follow the square shape. The middle plot shows the square wave with approximation using rows 4, 12, and 20, creating sharper oscillations but still with distortions. The right plot shows the square wave with approximation using rows 4, 12, 20, and 28, which closely follows the square shape with clearer transitions between 1 and negative 1.</details> 

```
 np.round(np.linalg.norm(sq - approximation), 10)
```

```
 0.0
```

The scalar projections can all be found simultaneously using matrix multiplication. Let **v** be an *n*-vector, and let **F**[*n*] be the *n* × *n* DFT matrix. Then we can get the DFT of **v** is

**V** = **F**[*n*]**v**.(6.1)

Note that we use an uppercase **V** for the frequency domain representation, and a lowercase **v** for the time domain signal. Equation 6.1 is called the *analysis equation* of the DFT:211\.

The analysis equation may be written in other forms, depending on the application, but always corresponds to projecting the vector that is to be represented onto each of the basis vectors.

The DFT can be found even more efficiently using the Fast Fourier Transform (FFT) when the length of the vector is a power of 2\. We can get the DFT projections directly using NumPy using the np.fft.fft() function as follows:

```
 np.round(np.fft.fft(sq, norm='ortho'), 5)
```

```
 array([ 0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        5.02734+1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
       -1.49661-1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0.66818+1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
       -0.19891-1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
       -0.19891+1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0.66818-1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
       -1.49661+1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        0\.     +0.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j,
        5.02734-1.j,   0\.   +0.j,   0\.   +0.j,   0\.   +0.j])
```

I will demonstrate how to use this function to analyze the frequency content in a real biological signal in the following example.

```
 212\. import pandas as pd

ecg_df = pd.read_csv('https://fdsp.net/data/ecg.csv', header=None, skiprows=2)
ecg_df.rename(columns={0 : 'ecg'}, inplace=True)
ecg_df.head()
```

```
 ecg
0 -41.920
1 -44.644
2 -47.030
3 -49.050
4 -50.681
```

```
 1 / 512.242
```

```
 0.0019522022793913817
```

```
 ecg_df = ecg_df.assign(time = lambda x: x.index / 512.242)

plt.plot(ecg_df['time'], ecg_df['ecg'])
plt.xlabel('time (s)')
plt.ylabel('ECG signal strength ($\mu V$)');
```

![An electrocardiogram signal is displayed over time. The horizontal axis shows time in seconds from 0 to 30\. The vertical axis shows electrocardiogram signal strength in microvolts from negative 300 to 500\. The waveform has repeated sharp peaks with varying amplitudes. Sections of the signal show higher peaks above 400 microvolts, while other regions show lower peaks closer to 200 microvolts. The pattern repeats throughout the time range with fluctuations in intensity.](images/ufig6_8.jpg)

```
 s_min = 1370
s_max = 2665
plt.plot(ecg_df['time'].iloc[s_min:s_max], ecg_df['ecg'].iloc[s_min:s_max])
plt.xlabel('time (s)')
plt.ylabel('ECG signal strength ($\mu V$)');
```

![An electrocardiogram signal is shown between 2.8 and 5.2 seconds. The horizontal axis represents time in seconds, and the vertical axis represents electrocardiogram signal strength in microvolts from negative 200 to 500\. The waveform displays repeated cycles with sharp upward peaks above 400 microvolts, followed by smaller waves and downward deflections around negative 100 microvolts. Three major peaks occur at approximately 2.5, 3.9, and 4.5 seconds.](images/ufig6_9.jpg)

```
 60/0.8
```

```
 75.0
```

```
 ecg = ecg_df['ecg']
ECG = np.fft.fft(ecg)
```

```
 plt.plot(abs(ECG)**2);
plt.title('Magnitude-squared of DFT of ECG data');
```

![The magnitude squared of the discrete Fourier transform of electrocardiogram data is shown. The horizontal axis ranges from 0 to 16000, and the vertical axis ranges from 0 to 6 times 10 to the power of 10\. The spectrum is nearly flat near zero across the middle region, with two sharp peaks reaching above 5 times 10 to the power of 10 at both ends near 0 and 16000.](images/ufig6_10.jpg)

```
 f = np.fft.fftfreq(len(ecg), 1/512.242)

plt.plot(f[:400], 1/len(ECG) * np.abs(ECG[:400])**2)
plt.title('Power spectral density for ECG signal');
```

![The power spectral density of an electrocardiogram signal is shown. The horizontal axis ranges from 0 to 13, and the vertical axis ranges from 0 to 4 times 10 to the power of 6\. The spectrum contains several peaks, with the largest peak near 1.8 reaching close to 3.8 times 10 to the power of 6\. Additional peaks appear around 3.5 and 4.5 with lower amplitudes, followed by smaller peaks beyond 6\. The density decreases gradually as frequency increases.](images/ufig6_11.jpg)

```
 216\. plt.plot(f[:80], np.abs(ECG[:80])**2)
plt.title('Power spectral density for ECG signal');
```

![The power spectral density of an electrocardiogram signal is shown. The horizontal axis ranges from 0 to 2.8, and the vertical axis ranges from 0 to 6 times 10 to the power of 10\. A sharp dominant peak appears near 1.2, reaching above 5.5 times 10 to the power of 10\. Smaller fluctuations are present below 0.5, and another noticeable peak occurs near 2.4 with an amplitude above 1 times 10 to the power of 10.](images/ufig6_12.jpg)

```
 peak_pos = (ECG[:400]**2).argmax()
peak_pos
```

```
 36
```

```
 f[peak_pos]
```

```
 1.2000203032472179
```

The DFT introduced in this section is one example of a universal basis that is commonly used because it is a powerful and simple technique for transforming a time-domain signal into a frequency-domain representation.

217\.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/6-2](http://la4ds.net/6-2), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 6 to 2.](images/ufig6_13.jpg)

## 6.3 Set-Specific Bases: The Gram-Schmidt Algorithm

In the previous section, we showed one example of universal bases that consist of complex sinusoids: the rows of DFT matrices. The advantage of a universal basis is that it can represent every vector in some vector space ℝ^(*n*). The disadvantage is that the cardinality of a universal basis in ℝ^(*n*) is always *n*.

In this section, we consider finding a set-specific basis and show that such a basis can have a much smaller cardinality than a universal basis. Let's motivate the general approach using an example.

```
 import numpy as np
from numpy.linalg import norm

s0 = np.array([1,    1,   1,   1, -1, -1, -1, -1])
f0= s0 / norm(s0)
print(f0)
```

```
 [ 0.35355339   0.35355339   0.35355339   0.35355339 -0.35355339 -0.35355339
 -0.35355339  -0.35355339]
```

```
 s0 @ f0
```

```
 2.82842712474619
```

```
 s1 = np.array( [ 0,   2,   2,   0,   0, -2, -2,   0] )

s1 @ f0
```

```
 2.82842712474619
```

```
 e1 = a1 - (a1 @ f0) * f0
print(e1)
```

```
 [-1\.   1\.   1\. -1\.   1\. -1\. -1\.   1.]
```

which has norm

```
 219\. norm(e1)
```

```
 2.8284271247461903
```

```
 np.round(e1 @ f0, 10)
```

```
 0.0
```

```
 f1 = e1 / norm(e1)
print(f1)
```

```
 [-0.35355339   0.35355339    0.35355339 -0.35355339   0.35355339 -0.35355339
 -0.35355339   0.35355339]
```

```
 s1 @ f1
```

```
 2.8284271247461907
```

```
 s2 = np.array( [1, -1, -1,   1, -1,   1,   1, -1] )

s2 @ f0
```

```
 0.0
```

```
 print(-(f1 * np.sqrt(8)))
print( s2.astype(float))
```

```
 [ 1\. -1\. -1\.   1\. -1\.   1\.   1\. -1.]
[ 1\. -1\. -1\.   1\. -1\.   1\.   1\. -1.]
```

```
 s3 =np.array( [ 2,   0,   0,   2, -2,   0,   0, -2] )

s3 @ f0
```

```
 2.82842712474619
```

```
 s3 @ f1
```

```
 -2.8284271247461894
```

```
 e3 = s3 - ( (s3 @ f0)*f0 + (s3 @ f1)*f1 )
np.round(e3, 10)
```

```
 221\. array([ 0.,   0.,   0.,   0., -0., -0., -0., -0.])
```

### 6.3.1 Signal Space Representation

Given a signal set 𝒮, every signal in 𝒮 can be expressed as a linear combination of the vectors in our orthonormal basis. If there are *N* basis functions **f**[0], **f**[1], …, **f**[*N* − 1], then we can write

$$\mathbf{s}_{i} = \sum\limits_{k = 0}^{N - 1}s_{ik}\mathbf{f}_{k}.$$

Here, each coefficient of the linear combination is given by the scalar projection of **s**[*i*] onto the basis **f**[*k*], which is *s*[*i**k*] = **s**[*i*] ⋅ **f**[*k*]. Then given a particular basis, each signal can be represented by a vector of the coefficients that multiply the basis function, ${\overset{―}{\mathbf{s}}}_{i} = \left\lbrack s_{i,0},s_{i,1},\ldots,s_{i,N - 1} \right\rbrack$. The vector ${\overset{―}{\mathbf{s}}}_{i}$ is called the *signal-space representation* of **s**[*i*]:

We will use $\overset{―}{\mathcal{S}}$ to denote the set of signal-space representations.

To understand this better, let's apply it to our example 4-ary signal set:

![Four vectors are shown originating from the origin in a two dimensional plane. The horizontal axis is labeled f sub 0, and the vertical axis ranges from negative 3 to 3.The vector s sub 0 extends horizontally to 3, 0\. The vector s sub 1 extends diagonally to 3, 3\. The vector s sub 2 extends vertically downward to 0, negative 3\. The vector s sub 3 extends diagonally downward to 3, negative 3.](images/fig6_5.jpg)

Fig. 6.5: Signal-space representation for set of four vectors from ℝ⁸. [Return to text.⏎](#chapter6.xhtml_b6fig6_5)

### 6.3.2 Properties of Signal-Space Representations

An important feature of signal-space representations is that they preserve the most important aspects of the original signal set. Consider a set of signals 𝒮 and corresponding signal-space representations $\overset{―}{\mathcal{S}}$.

Then the signal-space representations have the following properties:

1.  **Inner-product preserving:**

    $$\text{For all}i,k,{}{}{}\left\langle \mathbf{s}_{i},\mathbf{s}_{k} \right\rangle = \left\langle {\overset{―}{\mathbf{s}}}_{i},{\overset{―}{\mathbf{s}}}_{k} \right\rangle.$$

2.  **Norm preserving:**

    $$\left\| \mathbf{s}_{i} \right\| = \left\| {\overset{―}{\mathbf{s}}}_{i} \right\|.$$

3.  223. **Distance preserving:**

    $$\text{For all}i,k,{}{}{}\left\| \mathbf{s}_{i} - \mathbf{s}_{k} \right\| = \left\| {\overset{―}{\mathbf{s}}}_{i} - {\overset{―}{\mathbf{s}}}_{k} \right\|.$$

Properties 2 and 3 follow directly from Property 1\. These properties ensure that our signal-space representation is meaningful. For instance, in our plot of the vectors using the signal-space representation, the lengths of the vectors are the norms of the original vectors, and we can measure the distance between vectors as the length of a vector connecting the heads of those vectors.

Let's check properties 2 and 3 for our example vectors:

```
 print('Property 2: Norm Preserving\n')
print(' i | Norm of original vector | Norm of signal-space rep')
print('-'*55)

for i in range(4):
  print(f'{i:^3}|{norm(A[i]):^25.1f}|{norm(Areps[i]):^25.1f}')
```

```
 Property 2: Norm Preserving

 i | Norm of original vector | Norm of signal-space rep
-------------------------------------------------------
 0 |           2.8            |          2.8
 1 |           4.0            |          4.0
 2 |           2.8            |          2.8
 3 |           4.0            |          4.0
```

```
 print('Property 3:\n')
print(' i, k | Dist for original vectors | Dist for signal-space reps')
print('-'*62)
for i in range(4):
  for k in range(0,4):
    print(f'{i:>2}, {k:<2}|{norm(A[i] - A[k]):^27.1f}|'
            +f'{norm(Areps[i] - Areps[k]):^27.1f}')
  print()
```

```
 224\. Property 3:

 i, k | Dist for original vectors | Dist for signal-space reps
--------------------------------------------------------------
 0, 0 |            0.0            |            0.0
 0, 1 |            2.8            |            2.8
 0, 2 |            4.0            |            4.0
 0, 3 |            2.8            |            2.8

 1, 0 |            2.8            |            2.8
 1, 1 |            0.0            |            0.0
 1, 2 |            6.3            |            6.3
 1, 3 |            5.7            |            5.7

 2, 0 |            4.0            |            4.0
 2, 1 |            6.3            |            6.3
 2, 2 |            0.0            |            0.0
 2, 3 |            2.8            |            2.8

 3, 0 |            2.8            |            2.8
 3, 1 |            5.7            |            5.7
 3, 2 |            2.8            |            2.8
 3, 3 |            0.0            |            0.0
```

### 6.3.3 Gram-Schmidt Process

The procedure we conducted above for finding an orthonormal basis will work for **any** set of vectors. It is called the Gram-Schmidt Process, and the general algorithm is shown below:

Given indexed vectors **s**[0], **s**[1], …, **s**[*K* − 1].

1.  Let *i* = 0. Let ℱ = () be the ordered collection of basis vectors (initialized to empty).

2.  For *j* = 0, …, |*F*|−1: calculate the scalar projection of **s**[*i*] onto each of the basis vectors: *s*[*i**j*] = **s**[*i*] ⋅ **f**[*j*].

3.  Calculate the error vector **e**[*i*], which is the part of **s**[*i*] that is orthogonal to all the basis vectors up to this point: **e**[**i**] = **s**[*i*] − (*s*[*i*0]**f**[0] + *s*[*i*1]**f**[1] + …).

4.  If  ∥ **e**[*i*] ∥  = 0, then **s**[*i*] can be completely represented in terms of the basis vectors in ℱ. Increment *i* (i.e., *i* = *i* + 1) and go to step 2.

5.  Else normalize the error vector to create a new basis vector, **f**[|ℱ|] = **e**[*i*]/∥**e**[*i*]∥ and go to step 2.

In practice, step 4 needs to be modified to check if ∥**e**[*i*]∥ < *ϵ* because limits of floating-point arithmetic often result in values that should be zero returning some small value instead.

### 6.3.4 Dimensionality and Linear Independence

The dimension of a set of signals is the same as the maximum number of linearly 225\. independent vectors in the set. We previously showed that we can find the maximum number of linearly independent vectors by stacking the vectors into the columns (or rows) of a matrix and using np.linalg.matrix_rank(). Let's check this with our example set of four 8-vectors:

```
 S = np.vstack((s0, s1, s2, s3)).T
S
```

```
 array([[ 1,   0,   1,   2],
       [ 1,   2,  -1,   0],
       [ 1,   2,  -1,   0],
       [ 1,   0,   1,   2],
       [-1,   0,  -1,  -2],
       [-1,  -2,   1,   0],
       [-1,  -2,   1,   0],
       [-1,   0,  -1,  -2]])
```

```
 np.linalg.matrix_rank(S)
```

```
 2
```

If a matrix has full rank, then we can find a basis for the columns of the matrix using the NumPy command np.linalg.qr(), which gives the QR decomposition of the matrix. If the input is a matrix **M**, then the output is **M** = **Q** ⋅ **R**, where **Q** has orthogonal columns that are a basis for **M**.

However, if the matrix is rank deficient, the QR decomposition may not yield the minimum number of orthogonal basis functions. In general, it is better to use the SciPy function scipy.linalg.orth() to find a basis for the columns. The resulting basis vectors are in the columns of the returned matrix.

```
 226\. import scipy.linalg
Q = scipy.linalg.orth(S)
print(Q)
```

```
 [[-0.35355339  -0.35355339]
 [ 0.35355339  -0.35355339]
 [ 0.35355339  -0.35355339]
 [-0.35355339  -0.35355339]
 [ 0.35355339   0.35355339]
 [-0.35355339   0.35355339]
 [-0.35355339   0.35355339]
 [ 0.35355339   0.35355339]]
```

```
 print(np.sqrt(8) * Q.T)
```

```
 [[-1\.  1\.  1\. -1\.   1\.   -1\.  -1\.   1.]
 [-1\. -1\. -1\. -1\.    1\.   1\.   1\.   1.]]
```

```
 print(np.sqrt(8) * f0)
print(np.sqrt(8) * f1)
```

```
 [ 1\.   1\.   1\.  1\.  -1\. -1\. -1\.  -1.]
[-1\.   1\.   1\. -1\.   1\. -1\. -1\.   1.]
```

![Two signal space representations are shown side by side in a line graph.](images/fig6_6.jpg) <details id="kfig6_6"><summary>Long Description for Figure 6.6</summary> 

On the left, the Gram Schmidt basis shows four vectors. The vector s sub 0 extends horizontally to 3, 0\. The vector s sub 1 extends diagonally upward to 3, 3\. The vector s sub 2 extends downward to 0, negative 3\. The vector s sub 3 extends diagonally downward to 3, negative 3\. On the right, the scipy linalg orth basis shows the same four signals arranged differently. The vector s sub 0 extends downward to 0, negative 3\. The vector s sub 1 extends diagonally downward to 3, negative 3\. The vector s sub 2 extends leftward to negative 3, 0\. The vector s sub 3 extends diagonally downward to negative 3, negative 3. Both representations use axes f sub 0 and f sub 1 ranging from negative 4 to 3.</details> 

Fig. 6.6: Two signal-space representations of the four signals from [Example 6.9](#chapter6.xhtml_exam6_9), based on two different bases. [Return to text.⏎](#chapter6.xhtml_b6fig6_6)

![Four quadrature phase shift keying modulation signals are shown in separate plots.](images/fig6_7.jpg) <details id="kfig6_7"><summary>Long Description for Figure 6.7</summary> 

The horizontal axis represents time t from 0 to 1, and the vertical axis represents amplitude from negative 1 to 1\. The top left plot shows s sub 0 of t starting at 0.5, dipping to negative 1 near 0.4, and rising close to 1 at 1\. The top right plot shows s sub 1 of t starting near 0.8, decreasing to negative 1 at 0.6, and rising again towards 1\. The bottom left plot shows s sub 2 of t starting above negative 1, rising to 1 near 0.6, then decreasing. The bottom right plot shows s sub 3 of t starting above negative 1, rising to 1 near 0.4, and falling back towards negative 1 by 1.</details> 

Fig. 6.7: Example of four QPSK digital modulation signals. [Return to text.⏎](#chapter6.xhtml_b6fig6_7)

```
 phases = [np.pi/4, -np.pi/4, 3*np.pi/4, -3*np.pi/4]

signals = np.zeros((10, 4))
t2 = np.linspace(0+1/20, 1+1/20, 10)
for signum in range(4):
  signals[:,signum] = np.cos(2*np.pi*t2 + phases[signum])
```

```
 sig_basis = scipy.linalg.orth(signals)
print(sig_basis)
```

```
 [[ 4.26401433e-01  7.45228750e-16]
 [ 3.26642448e-01 -3.03012985e-01]
 [ 7.40438317e-02 -4.64242827e-01]
 [-2.13200716e-01 -4.08248290e-01]
 [-4.00686280e-01 -1.61229842e-01]
 [-4.00686280e-01   1.61229842e-01]
 [-2.13200716e-01   4.08248290e-01]
 [ 7.40438317e-02   4.64242827e-01]
 229\. [ 3.26642448e-01   3.03012985e-01]
 [ 4.26401433e-01   8.39150995e-16]]
```

![Four quadrature phase shift keying symbol vectors are displayed as discrete points in separate plots.](images/fig6_8.jpg) <details id="kfig6_8"><summary>Long Description for Figure 6.8</summary> 

The horizontal axis represents time t from 0 to 9, and the vertical axis represents amplitude from negative 1 to 1\. The top left plot shows s sub 0 of t with points rising from near 0 to 1 across the interval. The top right plot shows s sub 1 of t with points decreasing from 1 towards negative values before rising again near 9\. The bottom left plot shows s sub 2 of t with points starting near negative 1, rising to 1 around 5, and decreasing again. The bottom right plot shows s sub 3 of t with points starting near negative 1, rising to 1 around 4, and falling back near negative 1 by 9.</details> 

Fig. 6.8: Vectors representing four different QPSK symbols. [Return to text.⏎](#chapter6.xhtml_b6fig6_8)

![Two basis vectors for quadrature phase shift keying signals are shown as discrete points. The left plot shows basis f sub 0 with values ranging between negative 0.4 and 0.4 across 10 time points from 0 to 9\. The right plot shows basis f sub 1 with values ranging between negative 0.5 and 0.5 across the same interval. Both sets of points are distributed in wave like patterns, one forming a cosine like shape and the other forming a sine like shape.](images/fig6_9.jpg)

Fig. 6.9: Basis vectors for QPSK signal vectors. [Return to text.⏎](#chapter6.xhtml_b6fig6_9)

![Four points represent a signal constellation for quadrature phase shift keying. The horizontal and vertical axes both range from negative 2 to 2\. The point s sub 0 is at 1, 2\. The point s sub 1 is at 2, negative 1\. The point s sub 2 is at negative 2, 1\. The point s sub 3 is at negative 1, negative 2.](images/fig6_10.jpg)

Fig. 6.10: Signal constellation for QPSK. [Return to text.⏎](#chapter6.xhtml_b6fig6_10)

```
 import scipy.stats as stats
np.random.seed(7)

N = stats.norm(0, 1)
noise = N.rvs(10)
r = signals[:,2] + noise
plt.scatter(range(10), r)
plt.title('Received samples of signal $s_2(t)$ in presence of thermal noise');
```

![Received samples of the signal s sub 2 of t are shown with the presence of thermal noise. The horizontal axis ranges from 0 to 9 and the vertical axis ranges from negative 1.5 to 1.0\. The data points are scattered, with some near the expected curve around 0.5 to 1.0 and others deviating downward to negative values, including two points near negative 1.5.](images/ufig6_14.jpg)

```
 r0 = r @ sig_basis[:,0]
r1 = r @ sig_basis[:,1]
print(f'The signal space representation of r is [{r0 : .3g},{r1 : .3g})']
```

```
 The signal space representation of r is [-0.831, 0.544]
```

![Four quadrature phase shift keying constellation points are displayed with an additional received signal sample. The axes range from negative 2 to 2\. The point s sub 0 is located at 1, 1.8\. The point s sub 1 is located at 2, negative 1\. The point s sub 2 is located at negative 2, 1\. The point s sub 3 is located at negative 1, negative 2\. A received signal point, marked as r, appears at about negative 1, 0.5.](images/fig6_11.jpg)

Fig. 6.11: QPSK signal constellation (dots) with example noisy received signal's signal-space representation (×). [Return to text.⏎](#chapter6.xhtml_b6fig6_11)

```
 fig, axs = plt.subplots(1, 2, figsize=(8,4) )

axs[0].scatter(range(10), (r0*sig_basis[:,0] + r1*sig_basis[:,1]))
axs[0].set_title('Parts of received signal within the signal space');

axs[1].scatter(range(10), r - (r0*sig_basis[:,0] + r1*sig_basis[:,1]))
232\. axs[1].set_title('Parts of received signal outside of signal space');

plt.tight_layout()
```

![Two plots show parts of a received signal. The left plot represents parts of the signal within the signal space, with values scattered between negative 0.4 and 0.4 on the vertical axis across time points 0 to 9\. The right plot represents parts of the signal outside the signal space, with values spread more widely from about negative 1.5 to 1.0 on the vertical axis across the same time range.](images/ufig6_15.jpg)

In the next section, we look at a simple example of how an alternative basis can be used in classification when we do not have a model for the data.

233\.

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/6-3](http://la4ds.net/6-3), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 6 to 3.](images/ufig6_16.jpg)

## 6.4 Alternative Bases via Eigendecomposition

Consider again the problem of feature extraction, which was originally introduced in [Section 3.2.5](#chapter3.xhtml_sec3_2_5). In that section, we showed how we can use matrix-vector multiplication to rotate a two-dimensional data set to extract a feature that can be used for classifying data as belonging to one of two classes. However, the method introduced there was *ad hoc* (literally, “for this”) – it does not provide a general method to solve other problems, and it is not necessarily optimal in any sense. In this section, we develop a more systematic approach to address this issue by leveraging our knowledge of bases and eigendecomposition.

From our previous work on eigenvalues and eigenvectors, we know that if an *n* × *n* matrix **M** has *n* linearly independent eigenvectors, then the matrix can be written as **M** = **U****Λ****U**^(−1). Then we can also *diagonalize* the matrix **M** as

$$\begin{array}{ll} {\mathbf{U}^{- 1}\mathbf{M}\mathbf{U}} & {= \mathbf{U}^{- 1}\left( \mathbf{U}\mathbf{\Lambda}\mathbf{U}^{- 1} \right)\mathbf{U}} \\ & {= \left( \mathbf{U}^{- 1}\mathbf{U} \right)\mathbf{\Lambda}\left( \mathbf{U}^{- 1}\mathbf{U} \right)} \\ & {= \mathbf{I}\mathbf{\Lambda}\mathbf{I}} \\ & {= \mathbf{\Lambda}.} \end{array}$$

This might be a useful property if it somehow allows us to use the eigenvalues to extract the information down to a simpler form. One issue is that matrices do not even have eigenvalues and eigenvectors unless they are square, which is generally not the case for most data sets. For instance, the Iris data set considered in [Section 3.2.5](#chapter3.xhtml_sec3_2_5) consists of 150 data points, each of which has four features, so we can represent it by a 150 × 4 or 4 × 150 matrix.

Rather than try to decompose the data directly, let's consider a matrix that measures the variation and dependence among the different features of the data and see whether we can use that information to find a new basis for representing the data. The first step in measuring “variation” of the data is to find some point the data is varying around. We will use the average (mean) of each feature as the point around which we measure the variation. If we collect the means into a vector, it is called the *mean vector*:

```
 from sklearn import datasets

iris = datasets.load_iris()
DIris   = iris.data.T

np.mean(DIris, axis=1)
```

```
 array([5.84333333, 3.05733333, 3.758, 1.19933333])
```

Once we have the mean vector, we can calculate the variations of the features away from their means. Let's start with the simplest of these, which is called the variance. It is simply the average squared distance of the data for a feature from the mean for that feature:235\.

Note that the division by *n* − 1 in this definition is different than the usual average of dividing by *n*. Some variance definitions use division by *n*. But dividing by *n* − 1 gives a nice property called unbiasedness, and so we will use division by *n* − 1 in this book.

```
 np.var(DIris, axis=1, ddof=1)
```

```
 array([0.68569351, 0.18997942, 3.11627785, 0.58100626])
```

In [Section 3.2.5](#chapter3.xhtml_sec3_2_5), we introduced the concept of feature extraction. A simpler approach is called *feature selection*:

Feature selection and feature extraction are two approaches used for *dimensionality reduction*:236\.

The variance can give us insight into which features should be preserved if we use feature selection. If the variance of a feature is low, then, in general, that feature can be well approximated by its mean. On the other hand, features with large variance take on much more diverse values. To preserve the greatest amount of information about the data, we should generally preserve those features with high variance if using feature selection.

Variance does not tell the whole story because a data set my have features that have high variance but where the features are highly dependent on each other. For instance, we may be able to use one feature to accurately predict the values of the other features. This motivates using a feature-extraction approach that can extract the most important information from the input features. To do so, we need information not only on the variance of the features but also measures of the dependence among the features. A common statistic that is used for this is a generalization of the variance called *covariance*:

In general, larger covariances (relative to the variances) indicate that the features are more related to each other in the sense that one variable can be well predicted using a linear predictor based on the other variable. If the covariance between two features is zero, we say that those features are *uncorrelated*. For our purposes, if two features are uncorrelated, it means that we cannot use a linear function of one feature to estimate the other feature – that will not give us any additional information about the feature being estimated. Additional interpretation is outside the scope of this book, but readers are referred to *Foundations of Data Science with Python*, also by John M. Shea.

All of the covariances among the features can be calculated efficiently using matrix operations, but for our purposes, we will use np.cov(). No keyword arguments are necessary because the default divisor for this function is already *n* − 1. The results is a *covariance matrix* where entry *i,j* is the covariance between features *i* and *j*. The *i,i*th entry of the 237\. covariance matrix is the variance of feature *i*. Let's test this on the Iris data:

```
 K = np.cov(DIris)
K
```

```
 array([[ 0.68569351, -0.042434,    1.27431544,   0.51627069],
       [-0.042434,   0.18997942,  -0.32965638,  -0.12163937],
       [ 1.27431544, -0.32965638,  3.11627785,   1.2956094 ],
       [ 0.51627069, -0.12163937,   1.2956094,   0.58100626]])
```

We can see some properties generalize to any covariance matrix:

In the following, we consider only a special case of covariance matrices, where the determinant is strictly positive. In this case, an *n* × *n* covariance matrix will have *n* positive eigenvalues, and the modal matrix **U** will be an orthogonal matrix. Recall that for an orthogonal matrix, **U**^(*T*)**U** = **U**, so **U**^(−1) = **U**^(*T*). Thus, a covariance matrix **K** can be factored as **K** = **U****Λ****U**^(*T*). In addition, for data matrix **D** with covariance matrix **K**, it can be shown that the covariance matrix of $\overset{\sim}{\mathbf{D}} = \mathbf{U}^{T}\mathbf{D}$ is

$$\begin{array}{ll} \overset{\sim}{\mathbf{K}} & {= \mathbf{U}^{T}\mathbf{K}\mathbf{U}} \\ & {= \mathbf{U}^{T}\left( \mathbf{U}\mathbf{\Lambda}\mathbf{U}^{T} \right)\mathbf{U}} \\ & {= \mathbf{\Lambda}.} \end{array}$$

Thus, the resulting data become uncorrelated, and the variances of the transformed data are equal to the eigenvalues of **K**. We say that we *decorrelated* the data through this linear transform.

238\. Let's test this using the Iris data:

```
 lam, U = la.eigh(K)
lam
```

```
 array([0.02383509, 0.0782095 , 0.24267075, 4.22824171])
```

```
 Dt = U.T @ DIris

np.round(np.cov(Dt), 3)
```

```
 array([[ 0.024, -0\.    , -0\.    , -0\.    ],
       [-0\.   ,   0.078, -0\.    , -0\.    ],
       [-0\.   , -0\.    ,   0.243,   0\.   ],
       [-0\.   , -0\.    ,   0\.   ,   4.228]])
```

This approach of left-multiplying the data by the transpose of the modal matrix of the covariance matrix can be considered to be a form of the discrete Karhunen-Loève Transform (KLT). In fact, the KLT results in some even more useful properties:

*   The KLT achieves the projection with the largest variance possible for projection onto a unit-norm vector. The resulting variance is the largest eigenvalue of the covariance matrix.

*   If we consider maximizing the remaining variances by projecting onto unit-norm vectors that are orthogonal to the ones previously found, the resulting variances will be the eigenvalues in decreasing order.

*   The above properties result in the minimum possible variance achievable by projection onto a unit-norm vector being achieved by the KLT and equal to the minimum eigenvalue.

239\. These properties are very useful for dimensionality reduction because we can preserve features that have as large a variance as possible over all features that can be created with orthogonal linear projections of the data, and the resulting features will be uncorrelated. Let's apply this concept to visualize the Iris data:

The combined approach of decorrelation and dropping low-variance data is called *principal components analysis (PCA)*:

One problem with directly applying KLT to the data covariance matrix is that it is sensitive to the absolute magnitudes of the features. Features with higher variance are more likely to play an important role in the output features. However, the variances of an input feature can be easily changed just by expressing it in different units (for instance, if the sepal width in the Iris data set were recorded in mm or *μ*m instead of cm, the variance would be much larger). To overcome this, we often *standardize* the data before applying PCA (or other machine-learning algorithms):

We will use the StandardScaler class from scikit-learn's preprocessing class to standardize data. Note that this class is based on the biased covariance estimator, so we will pass the keyword argument ddof=0 when checking the covariance matrix of the output. Let's illustrate the use of this object and test this on the Iris data.

```
 from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
Ds = scaler.fit_transform(DIris.T).T

np.mean(Ds, axis=1), np.cov(Ds, ddof=0)
```

```
 241\. (array([-1.69031455e-15, -1.84297022e-15, -1.69864123e-15, -1.40924309e-15]),
 array([[ 1\.        , -0.11756978,   0.87175378,   0.81794113],
        [-0.11756978,   1\.       , -0.4284401 , -0.36612593],
        [ 0.87175378, -0.4284401 ,   1\.        ,   0.96286543],
        [ 0.81794113, -0.36612593,   0.96286543,   1\.        ]]))
```

We can apply the KLT to the standardized data in the same way that we did when the data is not standardized. However, the usual way to perform PCA on standardized data is using a different transform called the *singular value decomposition (SVD)*:

For standardized data, we can get the same effect as KLT by applying the transformation **U**[*S*]^(*T*)**D** to the data, where **U**[*S*] is the left singular-vector matrix from the SVD.

```
 Ks = np.cov(Ds)
lams, Us = la.eigh(Ks)
lams
```

```
 array([0.02085386, 0.14774182, 0.9201649 , 2.93808505])
```

```
 np.round(np.cov(Us.T @ Ds), 3)
```

```
 array([[ 0.021,  -0\.    ,   0\.   ,   0\.   ],
       [-0\.   ,   0.148 ,   0\.   ,  -0\.   ],
       [ 0\.   ,   0\.    ,   0.92 ,   0\.   ],
       [ 0\.   ,  -0\.    ,   0\.   ,   2.938]])242\. 
```

```
 Usvd, Ssvd, Vsvd = la.svd(Ds)

np.round(np.cov(Usvd.T @ Ds), 3)
```

```
 array([[ 2.938,   0\.   ,  -0\.    ,   0\.   ],
       [ 0\.   ,   0.92 ,   0\.    ,   0\.   ],
       [-0\.   ,   0\.   ,   0.148 ,  -0\.   ],
       [ 0\.   ,   0\.   ,  -0\.    ,   0.021]])243\. 
```

When using NumPy's la.svd(), the singular values are sorted in descending order. This makes it easy to apply PCA by preserving the first features in the data. (For la.eigh(), the eigenvalues are in increasing order, and the eigenvalues for la.eig() are not necessarily ordered.)

As simple as KLT/PCA is, we can also perform it directly using the PCA class from scikit-learn's decomposition module.

```
 from sklearn.decomposition import PCA

pca = PCA()
Ds_pca = pca.fit_transform(Ds.T).T
np.round(np.cov(Ds_pca), 3)
```

```
 array([[ 2.938,   0\.     ,   0\.    ,   0\.   ],
       [ 0\.   ,   0.92   ,  -0\.    ,  -0\.   ],
       [ 0\.   ,   -0\.    ,   0.148 ,  -0\.   ],
       [ 0\.   ,   -0\.    ,  -0\.    ,   0.021]])
```

### Terminology review and self-assessment questions

Interactive flashcards to review the terminology introduced in this section and self-assessment questions are available at [la4ds.net/6-4](http://la4ds.net/6-4), which can also be accessed using this QR code:244 is blank.

![Q R Code, Link to l a 4 d s dot net slash 6 to 4.](images/ufig6_17.jpg)

## 6.5 Chapter Summary

In this chapter, I introduced the concepts of universal and set-specific bases for collections of vectors and showed the power of projecting data onto different bases. First, I showed how to create a sinusoidal basis for *n*-vectors using the DFT matrix, and we applied this to determine the frequency of a person's heartbeat captured from an electrocardiogram (ECG). Next, I showed how to find a set-specific basis using the Gram-Schmidt procedure, and we investigated the application of this to determining the transmitted signal from a noisy received signal in a digital communication system. Finally, I showed how we can transform a data set to make the features uncorrelated and to identify the maximum-variance features that can be created using linear combinations of the input features. This is often used in principal components analysis (PCA), which is a dimensionality reduction technique. Multiple approaches to achieve this were shown using eigendecomposition, singular-value decomposition, and the PCA class from scikit-learn. We applied PCA to visualize the four-dimensional Iris data set by plotting the two features with highest variance after decorrelation.

Access a list of key take-aways for this chapter, along with interactive flashcards and quizzes at [la4ds.net/6-5](http://la4ds.net/6-5), which can also be accessed using this QR code:

![Q R Code, Link to l a 4 d s dot net slash 6 to 5.](images/ufig6_18.jpg)245.

# Index

*   addition
    *   matrices, [83](#chapter3.xhtml_p83)
    *   vectors, [42](#chapter2.xhtml_p42)
*   Anaconda Python distribution, [6](#chapter1.xhtml_p6)
*   analysis equation, [211](#chapter6.xhtml_p211)
*   angle between vectors, [62](#chapter2.xhtml_p62)
*   augmented matrix, [132](#chapter4.xhtml_p132)

*   bar chart, [39](#chapter2.xhtml_p39)
*   bar graph, [39](#chapter2.xhtml_p39)
*   basis (vector space), [201](#chapter6.xhtml_p201)
*   broadcasting
    *   NumPy, [49](#chapter2.xhtml_p49)

*   cardinality (set), [202](#chapter6.xhtml_p202)
*   characteristic equation, [162](#chapter4.xhtml_p162)
*   characteristic polynomial, [162](#chapter4.xhtml_p162)
*   component (vector), [25](#chapter2.xhtml_p25)
*   component-wise multiplication (vectors), [50](#chapter2.xhtml_p50)
*   correlation (vectors), [62](#chapter2.xhtml_p62)
*   cosine similarity, [62](#chapter2.xhtml_p62)
*   covariance (data), [236](#chapter6.xhtml_p236)
*   critically determined (system of equations), [131](#chapter4.xhtml_p131)

*   data, [2](#chapter1.xhtml_p2)
    *   qualitative, [3](#chapter1.xhtml_p3)
    *   quantitative, [3](#chapter1.xhtml_p3)
*   data point, [3](#chapter1.xhtml_p3)
*   data science, [2](#chapter1.xhtml_p2)
*   dataframe, *see* [Pandas](#index.xhtml_ieidx_86) [->dataframe](#index.xhtml_ieidx_22), [20](#chapter1.xhtml_p20)
*   determinant, [109](#chapter3.xhtml_p109)
    *   properties, [116](#chapter3.xhtml_p116)
*   diagonal matrix, [79](#chapter3.xhtml_p79)
*   dimension (vector), [27](#chapter2.xhtml_p27)
*   dimension (vector space), [202](#chapter6.xhtml_p202)
*   dimensionality reduction, [236](#chapter6.xhtml_p236)
*   distance between vectors, [61](#chapter2.xhtml_p61)
*   dot product, [53](#chapter2.xhtml_p53)

*   eigendecomposition, [166](#chapter4.xhtml_p166)
*   eigenvalue, [118](#chapter3.xhtml_p118)
*   eigenvector, [117](#chapter3.xhtml_p117)
*   element (vector), [25](#chapter2.xhtml_p25)
*   Euclidean vector space, [94](#chapter3.xhtml_p94)

*   feature extraction, [89](#chapter3.xhtml_p89)
*   feature selection, [235](#chapter6.xhtml_p235)
*   features, [3](#chapter1.xhtml_p3)
*   full rank (matrix), [142](#chapter4.xhtml_p142)

*   Gauss-Jordan elimination, [137](#chapter4.xhtml_p137)
*   Gaussian elimination, [137](#chapter4.xhtml_p137)
*   Gram matrix, [106](#chapter3.xhtml_p106)
*   Gram-Schmidt process, [224](#chapter6.xhtml_p224)

*   Hadamard product (vectors), [50](#chapter2.xhtml_p50)
*   head (vector), [30](#chapter2.xhtml_p30)

*   identity matrix, [82](#chapter3.xhtml_p82)
*   inconsistent (system of equations), [128](#chapter4.xhtml_p128)
*   inner product (vectors), [53](#chapter2.xhtml_p53)
*   inverse (of a matrix), [155](#chapter4.xhtml_p155)
*   invertible (matrix), [155](#chapter4.xhtml_p155)

*   Jupyter, [5](#chapter1.xhtml_p5)
    *   magics, [14](#chapter1.xhtml_p14)
    *   Markdown, [12](#chapter1.xhtml_p12)
*   JupyterLab, [10](#chapter1.xhtml_p10)
    *   interface modes, [10](#chapter1.xhtml_p10)

*   leading coefficient, *see* [row echelon form](#index.xhtml_ieidx_101), [134](#chapter4.xhtml_p134)
*   linear combination, [141](#chapter4.xhtml_p141)
*   linear equation, [123](#chapter4.xhtml_p123)
*   linear transformation (from **R**^(*n*) to **R**^(*m*)) , [95](#chapter3.xhtml_p95)
*   linearly dependent (vectors), [141](#chapter4.xhtml_p141)
*   linearly independent (vectors), [142](#chapter4.xhtml_p142)
*   lower triangular matrix, [80](#chapter3.xhtml_p80)
*   LU decomposition, [134](#chapter4.xhtml_p134)
*   LU factorization, *see* [LU decomposition](#index.xhtml_ieidx_59), [134](#chapter4.xhtml_p134)

*   main diagonal, [78](#chapter3.xhtml_p78)
*   matrix, [72](#chapter3.xhtml_p72)
    *   determinant, [108](#chapter3.xhtml_p108)
        *   properties, [116](#chapter3.xhtml_p116)
    *   diagonal, [79](#chapter3.xhtml_p79)
    *   diagonalization, [166](#chapter4.xhtml_p166)
    *   eigendcomposition, [166](#chapter4.xhtml_p166)
    *   246\. full rank, [142](#chapter4.xhtml_p142)
    *   Gram matrix, [106](#chapter3.xhtml_p106)
    *   identity matrix, [82](#chapter3.xhtml_p82)
    *   inverse, [155](#chapter4.xhtml_p155)
    *   inverses
        *   properties, [160](#chapter4.xhtml_p160)
        *   special cases, [159](#chapter4.xhtml_p159)
    *   invertible, [155](#chapter4.xhtml_p155)
    *   LU decomposition, [134](#chapter4.xhtml_p134)
    *   multiplication, [100](#chapter3.xhtml_p100)
        *   computation by hand, [100](#chapter3.xhtml_p100)
    *   nonsingular, [116](#chapter3.xhtml_p116)
    *   ones matrix, [81](#chapter3.xhtml_p81)
    *   orthogonal matrix, [105](#chapter3.xhtml_p105)
    *   pseudoinverse, [172](#chapter4.xhtml_p172)
    *   rank, [142](#chapter4.xhtml_p142)
    *   rank deficient, [143](#chapter4.xhtml_p143)
    *   reduced row echelon form (RREF), [136](#chapter4.xhtml_p136)
    *   row echelon form (REF), [134](#chapter4.xhtml_p134)
    *   row operations, [137](#chapter4.xhtml_p137)
    *   singular value decomposition (SVD), [241](#chapter6.xhtml_p241)
    *   square, [78](#chapter3.xhtml_p78)
    *   symmetric, [106](#chapter3.xhtml_p106)
    *   tall, [170](#chapter4.xhtml_p170)
    *   trace, [168](#chapter4.xhtml_p168)
    *   triangular, [80](#chapter3.xhtml_p80)
        *   lower, [80](#chapter3.xhtml_p80)
        *   upper, [80](#chapter3.xhtml_p80)
    *   wide, [170](#chapter4.xhtml_p170)
    *   zeros matrix, [81](#chapter3.xhtml_p81)
*   matrix diagonalization, [166](#chapter4.xhtml_p166)
*   matrix product, [100](#chapter3.xhtml_p100)
    *   computation by hand, [100](#chapter3.xhtml_p100)
*   matrix-vector multiplication, [86](#chapter3.xhtml_p86)
    *   column interpretation, [88](#chapter3.xhtml_p88)
    *   computation by hand, [86](#chapter3.xhtml_p86)
    *   row interpretation, [86](#chapter3.xhtml_p86)
*   mean vector (data), [233](#chapter6.xhtml_p233)
*   minimal (spanning set), [201](#chapter6.xhtml_p201)
*   modal matrix, [119](#chapter3.xhtml_p119)
*   Moore-Penrose pseudoinverse, [173](#chapter4.xhtml_p173)
*   multiple linear regression, [183](#chapter5.xhtml_p183)
*   multiplication
    *   matrix, [100](#chapter3.xhtml_p100)
    *   scalar-vector, [46](#chapter2.xhtml_p46)
    *   vector-vector, [53](#chapter2.xhtml_p53)

*   nonsingular (matrix), [116](#chapter3.xhtml_p116)
*   norm, [57](#chapter2.xhtml_p57)
    *   vector, [57](#chapter2.xhtml_p57)
*   norm squared, [56](#chapter2.xhtml_p56)
    *   vector, [56](#chapter2.xhtml_p56)
*   NumPy, [17](#chapter1.xhtml_p17)

*   ones matrix, [81](#chapter3.xhtml_p81)
*   ones vector, [40](#chapter2.xhtml_p40)
*   order, [22](#chapter2.xhtml_p22)
*   ordinary least squares (OLS), [173](#chapter4.xhtml_p173)
*   orthogonal matrix, [105](#chapter3.xhtml_p105)
*   orthogonal vectors, [62](#chapter2.xhtml_p62)
*   orthonormal basis (for set of vectors), [201](#chapter6.xhtml_p201)
*   orthonormal set (of vectors), [195](#chapter6.xhtml_p195)
*   orthonormal vectors, [63](#chapter2.xhtml_p63)
*   overdetermined (system of equations), [129](#chapter4.xhtml_p129)

*   Pandas, [20](#chapter1.xhtml_p20)
    *   dataframe, [20](#chapter1.xhtml_p20)
*   PCA, *see* [principal components analysis (PCA)](#index.xhtml_ieidx_89), [239](#chapter6.xhtml_p239)
*   power spectral density (of a vector), [214](#chapter6.xhtml_p214)
*   principal components analysis (PCA), [240](#chapter6.xhtml_p240)
*   pseudoinverse, [173](#chapter4.xhtml_p173)
*   Python, [14](#chapter1.xhtml_p14)
*   PyTorch, [18](#chapter1.xhtml_p18)

*   qualitative data, [3](#chapter1.xhtml_p3)
*   quantitative data, [3](#chapter1.xhtml_p3)
*   quiver plot, [28](#chapter2.xhtml_p28)

*   rank (of a matrix), [142](#chapter4.xhtml_p142)
*   rank deficient (matrix), [143](#chapter4.xhtml_p143)
*   reduced row echelon form (RREF), [136](#chapter4.xhtml_p136)
*   result vector, [125](#chapter4.xhtml_p125)
*   right-hand side, [125](#chapter4.xhtml_p125)
*   row echelon form (REF), [134](#chapter4.xhtml_p134)
*   row operations (matrix), [137](#chapter4.xhtml_p137)

*   sample covariance, [236](#chapter6.xhtml_p236)
*   sample mean, [233](#chapter6.xhtml_p233)
*   sample variance, [235](#chapter6.xhtml_p235)
*   scalar, [23](#chapter2.xhtml_p23)
*   scalar projection, [65](#chapter2.xhtml_p65)
*   scatter plot, [34](#chapter2.xhtml_p34)
*   Schur product (vectors), [50](#chapter2.xhtml_p50)
*   signal constellation, [230](#chapter6.xhtml_p230)
*   signal-space representation, [221](#chapter6.xhtml_p221)
*   simple linear regression, [183](#chapter5.xhtml_p183)
*   singular (matrix), [115](#chapter3.xhtml_p115)
*   singular value decomposition (SVD), [241](#chapter6.xhtml_p241)
*   size (vector), [27](#chapter2.xhtml_p27)
*   solution set (equation/system of equations), [122](#chapter4.xhtml_p122)
*   247\. span (set of vectors), [202](#chapter6.xhtml_p202)
*   spanning set
    *   minimal, [201](#chapter6.xhtml_p201)
*   spanning set (vector space), [201](#chapter6.xhtml_p201)
*   square matrix, [78](#chapter3.xhtml_p78)
*   standard basis, [194](#chapter6.xhtml_p194)
*   standard unit vector, [41](#chapter2.xhtml_p41)
*   standardization, [240](#chapter6.xhtml_p240)
*   symmetric matrix, [107](#chapter3.xhtml_p107)
*   system of linear equations, [124](#chapter4.xhtml_p124)
    *   critically determined, [131](#chapter4.xhtml_p131)
    *   overdetermined, [128](#chapter4.xhtml_p128)
    *   solution set, [122](#chapter4.xhtml_p122)
    *   underdetermined, [129](#chapter4.xhtml_p129)

*   tail (vector), [30](#chapter2.xhtml_p30)
*   tall matrix, [170](#chapter4.xhtml_p170)
*   tensor, [72](#chapter3.xhtml_p72)
*   time-series data, [36](#chapter2.xhtml_p36)
*   trace (matrix), [168](#chapter4.xhtml_p168)
*   triangular matrix, [80](#chapter3.xhtml_p80)

*   underdetermined (system of equations), [130](#chapter4.xhtml_p130)
*   unit vector, [60](#chapter2.xhtml_p60)
*   upper triangular matrix, [80](#chapter3.xhtml_p80)

*   variables, [3](#chapter1.xhtml_p3)
*   variance (data), [235](#chapter6.xhtml_p235)
*   vector, [22](#chapter2.xhtml_p22)
    *   component, [25](#chapter2.xhtml_p25)
    *   component-wise multiplication, [50](#chapter2.xhtml_p50)
    *   correlation, [62](#chapter2.xhtml_p62)
    *   cosine similarity, [62](#chapter2.xhtml_p62)
    *   dimension, [27](#chapter2.xhtml_p27)
    *   distance, [60](#chapter2.xhtml_p60)
    *   dot product, [53](#chapter2.xhtml_p53)
    *   element, [25](#chapter2.xhtml_p25)
    *   Hadamard product, [50](#chapter2.xhtml_p50)
    *   head, [30](#chapter2.xhtml_p30)
    *   inner product, [53](#chapter2.xhtml_p53)
    *   norm, [57](#chapter2.xhtml_p57)
    *   ones vector, [40](#chapter2.xhtml_p40)
    *   scalar projection, [65](#chapter2.xhtml_p65)
    *   Schur product, [50](#chapter2.xhtml_p50)
    *   size, [27](#chapter2.xhtml_p27)
    *   tail, [30](#chapter2.xhtml_p30)
    *   unit vector, [60](#chapter2.xhtml_p60)
    *   vector projection, [65](#chapter2.xhtml_p65)
    *   zero vector, [40](#chapter2.xhtml_p40)
*   vector projection, [65](#chapter2.xhtml_p65)
*   vector space, [94](#chapter3.xhtml_p94)
    *   basis, [201](#chapter6.xhtml_p201)
    *   dimension, [202](#chapter6.xhtml_p202)
    *   Euclidean, [94](#chapter3.xhtml_p94)
    *   spanning set, [201](#chapter6.xhtml_p201)
*   vectors
    *   anglebetween, [62](#chapter2.xhtml_p62)
    *   linearly dependent, [141](#chapter4.xhtml_p141)
    *   linearly independent, [142](#chapter4.xhtml_p142)
    *   orthogonal, [62](#chapter2.xhtml_p62)
    *   orthonormal, [63](#chapter2.xhtml_p63)

*   wide matrix, [170](#chapter4.xhtml_p170)

*   zero vector, [40](#chapter2.xhtml_p40)
*   zero-based indexing, [16](#chapter1.xhtml_p16)
*   zeros matrix, [81](#chapter3.xhtml_p81)