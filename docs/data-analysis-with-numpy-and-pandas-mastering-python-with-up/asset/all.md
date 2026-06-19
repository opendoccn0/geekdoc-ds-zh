![](image_rsrc1UZ.jpg)

DATA ANALYSIS WITH NUMPY AND PANDAS

Mastering python with updated libraries to perform Analysis on Jupyter Notebook for Data Analyst, IT Enthusiast, Data Scientist, Programmers and College Students of all Levels

By

Aimee Mills

Copyright © 2023

Aimee Mills

All Right Reserved

No part of this book may be reproduced in any form or by any electronic or mechanical means, including information storage and retrieval systems, without written permission from the author, except for the use of brief quotations in a book review.

# TABLE OF CONTENT

[TABLE OF CONTENT](#part0003.xhtml)

[PREFACE](#part0004.xhtml)

[INTRODUCTION](#part0005.xhtml)

[CHAPTER 1](#part0006.xhtml)

[Setting up Anaconda](#part0006.xhtml_a1S3)

[Learning about Jupyter Notebooks](#part0006.xhtml_a1S4)

[Exploring alternatives to Jupyter](#part0006.xhtml_a1S5)

[CHAPTER 2](#part0007.xhtml)

[Spyder](#part0007.xhtml_a1S7)

[Rodeo](#part0007.xhtml_a1S8)

[ptpython](#part0007.xhtml_a1S9)

[Conda's package management system](#part0007.xhtml_a1SA)

[Describe Conda.](#part0007.xhtml_a1SB)

[Environment Conda management](#part0007.xhtml_a1SC)

[Controlling Python](#part0007.xhtml_a1SD)

[package control](#part0007.xhtml_a1SE)

[Setting up MySQL](#part0007.xhtml_a1SF)

[Installing MySQL](#part0007.xhtml_a1SG)

[MySQL connectors](#part0007.xhtml_a1SH)

[Build a database](#part0007.xhtml_a1SJ)

[Summary](#part0007.xhtml_a1SK)

[CHAPTER 3](#part0008.xhtml)

[Examining NumPY](#part0008.xhtml_a1SN)

[Python arrays](#part0008.xhtml_a1SP)

[Unique Numerical Values](#part0008.xhtml_a1SR)

[Establishing NumPy arrays](#part0008.xhtml_a1SS)

[Making an ndarray](#part0008.xhtml_a1ST)

[Summary](#part0008.xhtml_a1SU)

[CHAPTER 4](#part0008.xhtml_a1SV)

[Activities with NumPy Arrays](#part0008.xhtml_a1SW)

[Explicit Selection of the Elements](#part0008.xhtml_a1SX)

[Arrays with colons for Slicing](#part0008.xhtml_a1SY)

[Specialized Indexing](#part0008.xhtml_a1SZ)

[Increasing Arrays](#part0008.xhtml_a1T0)

[Arrays and Algebraic Computations](#part0008.xhtml_a1T1)

[Arithmetic Using Two Arrays of Equal Sizes](#part0008.xhtml_a1T2)

[Broadcasting](#part0008.xhtml_a1T3)

[Algebraic Linear](#part0008.xhtml_a1T4)

[Using Array Techniques and Functions](#part0008.xhtml_a1T5)

[Array Techniques](#part0008.xhtml_a1T6)

[Using ufuncs to vectorize](#part0008.xhtml_a1T7)

[Specific Ufuncs](#part0008.xhtml_a1T8)

[Summary](#part0008.xhtml_a1T9)

[CHAPTER 5](#part0009.xhtml)

[The fun of pandas! Describe pandas.](#part0009.xhtml_a1TB)

[How do pandas behave?](#part0009.xhtml_a1TC)

[Investigating Dataframe Objects and Series](#part0009.xhtml_a1TD)

[Developing series](#part0009.xhtml_a1TE)

[Establishing DataFrames](#part0009.xhtml_a1TF)

[Including Data](#part0009.xhtml_a1TG)

[DataFrames are Saved](#part0009.xhtml_a1TH)

[Data Subsetting for you](#part0009.xhtml_a1TJ)

[Series Subsetting](#part0009.xhtml_a1TK)

[Indexing Techniques](#part0009.xhtml_a1TM)

[DataFrame slicing](#part0009.xhtml_a1TN)

[Summary](#part0009.xhtml_a1TP)

[CHAPTER 6](#part0010.xhtml)

[Using Pandas for Arithmetic, Applying Functions, And Mapping](#part0010.xhtml_a1TS)

[Arithmetic](#part0010.xhtml_a1TT)

[Math using DataFrames](#part0010.xhtml_a1TU)

[DataFrames and Vectorization](#part0010.xhtml_a1TV)

[Using the DataFrame Function](#part0010.xhtml_a1TW)

[Missing Data Handling in A Pandas Dataframe](#part0010.xhtml_a1TX)

[Erasing Data That Isn't Present](#part0010.xhtml_a1TY)

[CHAPTER 6](#part0010.xhtml_a1TZ)

[Completing Information Gaps](#part0010.xhtml_a1U0)

[Summary](#part0010.xhtml_a1U1)

[Planning, Managing, and Indexing](#part0010.xhtml_a1U2)

[Sorting by index](#part0010.xhtml_a1U3)

[Using Values to Order](#part0010.xhtml_a1U4)

[Indexing in a Hierarchy](#part0010.xhtml_a1U5)

[Using A Hierarchical Index to Cut Up A Series](#part0010.xhtml_a1U6)

[Using Pandas to Plot](#part0010.xhtml_a1U7)

[Plotting Techniques](#part0010.xhtml_a1U8)

[Thank you…](#part0010.xhtml_a1U9)

[Keep Learning](#part0010.xhtml_a1UA)

[Other Books You must Read](#part0010.xhtml_a1UB)

[Learning has no limit](#part0010.xhtml_a1UC)

# PREFACE

For data analysis, visualization, and machine learning, data scientists now favor the multi-paradigm programming language Python.

The first thing you'll learn is how to set up the ideal environment for Python data analysis. Here, you'll discover how to set up a database, interact with the Jupyter notebook, and install the appropriate Python installation. You will then go into Python's NumPy library, a potent addition with sophisticated mathematical capabilities. You'll learn how to create NumPy arrays and use a variety of array functions. After that, you will investigate the pandas extension for Python, where you will discover how to subset your data and how to use pandas for data mapping. Additionally, sorting and rating your datasets will teach you how to manage them.

You will learn how to index and group your data by the conclusion of this book so that you may perform complex data analysis and manipulation.

Who is this book for?

This is the book you've been looking for if you're a Python developer and want to start exploring the world of data analysis!

What this book deals with

Installation and administration of Anaconda are covered in Chapter 1: Setting Up a Python Data Analysis Environment. In the chapters that follow, we will make use of the software program anaconda.

The NumPy data types governed by dtype objects, which are how NumPy stores and manages data, are covered in Chapter 2 of the book, Diving into NumPy

The topics of array slicing, arithmetic, using arrays for linear algebra, and using array methods and functions will all be covered in Chapter 3, "Operations on NumPy Arrays," which is required reading for anyone using NumPy.

Pandas are Fun in Chapter 4 What are pandas? describes pandas and examines their functions. We look at DataFrames, Pandas Series, and how to build them.

The previous themes of applying arithmetic functions to a multivariate object and handling missing data in pandas are revisited in Chapter 5, "Arithmetic, Function Application, and Mapping with Pandas."

Sorting and ranking are covered in Chapter 6: Managing, Indexing, and Plotting. We'll look at hierarchical indexing and pandas plotting to understand how to accomplish this with pandas.

# INTRODUCTION

Data Analysis with NumPy and Pandas" is your gateway to unlocking the full potential of these powerful Python libraries. In today's data-driven world, the ability to manipulate and analyze data efficiently is a fundamental skill. Whether you're a data scientist, analyst, or enthusiast, this book is your comprehensive guide to harnessing the capabilities of NumPy and Pandas.

NumPy and Pandas are the backbone of data manipulation and analysis in Python. They empower you to perform tasks such as data cleaning, transformation, aggregation, and visualization with ease. This book takes you on a journey from the basics to advanced techniques, providing hands-on examples and real-world applications that will enhance your data analysis skills.

With a focus on practicality and usability, "Data Analysis with NumPy and Pandas" equips you to work with data effectively, turning raw information into valuable insights. Whether you're starting from scratch or looking to enhance your data analysis toolkit, this book is your essential companion for mastering data analysis with NumPy and Pandas.

## CHAPTER 1

Anaconda

We will go through what Anaconda is and how it functions in this part. We'll explain how to install Anaconda and provide a link to the website of its sponsor, Continuum Analytics, where you can obtain the software. The Python and R programming languages are distributed under the open source Anaconda project.

We'll concentrate on the Python-specific sections of Anaconda in this book. We can utilize these languages with Anaconda to do data analysis tasks including big data processing, predictive analytics, and statistical and scientific computation. In addition to providing a way to deploy models created with Anaconda, Continuum Analytics offers enterprise support for Anaconda, including versions that facilitate team collaboration and improve the performance of their systems. As a result, Anaconda can be found in business contexts, therefore aspiring analysts should be conversant with it. Jupyter, NumPy, pandas, and many other tools used in data analysis are among the packages bundled with Anaconda that are frequently used in this book. This alone might account for its appeal.

The majority of the components you need for data analysis are already included in an Anaconda installation. You can acquire and install new packages using the Conda package management.

### Setting up Anaconda

Anaconda is available for free download from the Continuum Analytics website. The primary download page is accessible via the following link: https://www.anaconda.com/downl oad/. Make sure the installation you select is suitable for your system. Choose the installer that is best for your operating system, of course, but also keep in mind that there are 32-bit and 64-bit versions of Anaconda. For 64-bit computers, the 64-bit version offers the optimum performance.

From Python 2.7 to Python 3.6, which is somewhat backward compatible, the Python community is making a steady transition. Choose the Python 2.7 version of Anaconda if you must use Python 2.7, perhaps due to legacy code or a package that hasn't been updated to operate with Python 3.6\. Otherwise, Python 3.6 will be used.

The website where analysts can obtain Anaconda can be seen in the following screenshot:

![](image_rsrc1V0.jpg)

As you can see, we have the option to select the Anaconda installation that is best for our OS (including Windows, macOS, and Linux), processor, and Python version. Choose between Python 2.7 and Python 3.6 and find the appropriate OS and CPU.

We'll be utilizing Python 3.6 in this case. Installation on Windows and macOS ultimately involves utilizing an install wizard, however it does offer some customizable options based on your preferences. The wizard often selects the best alternatives for your system.

For people who are accustomed to installing Linux, the command line is required, but the process shouldn't be too difficult. In the end, it just involves running a Bash script. This book will use Windows exclusively.

### Learning about Jupyter Notebooks

The main tool we'll use to conduct Python data analysis in this section is called Jupyter Notebooks. We will discuss Markdown, the formatting language used in Jupyter Notebooks, as well as Jupyter Notebooks themselves. There are two different types of blocks in a Jupyter Notebook. There are chunks of Python code that can be executed and there are also blocks of prepared, readable text.

The results of running the Python code blocks by users are immediately added into the page. Unless they are also run, code blocks can be repeated again in any order without necessarily impacting earlier blocks. Since a Jupyter Notebook is built on IPython, it has several extra features, such magic functions.

With Anaconda, Jupyter Notebooks is bundled. Code and plain text can coexist in Jupyter Notebooks. Markdown is a formatting language that may be used to format plain text. Plain text is used throughout. Paragraphs can be inserted as well. Examples of typical Markdown syntax include the ones below:

![](image_rsrc1V1.jpg)

A Jupyter Notebook is displayed in the screenshot below:

![](image_rsrc1V2.jpg)

As you can see, it operates through a web browser, in this case Chrome rather than Firefox. We are in a file browser when we start the Jupyter Notebook. Untitled Folder is a recently formed directory where we are currently. There are options for creating new Notebooks, text files, and folders in Jupyter Notebook. There isn't currently a stored Notebook, as may be seen in the screenshot above. We'll need a Python Notebook, which can be made by choosing it from the New drop-down menu, as seen in the following screenshot:

We start with a code block as soon as the Notebook has launched. This code block can be converted to a Markdown block, and we can now type content.

We can enter a heading, for instance. In addition to bold and italics, we may also insert simple text, as seen in the following screenshot:

![](image_rsrc1V3.jpg)

As you can see, there is a suggestion as to how the rendering will seem at the conclusion, but by selecting the execute cell button, we can really view the rendering. Double-clicking the same cell will allow us to modify this. Back to editing plain text now. Here, we add monotype before clicking Run cell once more, as displayed as follows:

![](image_rsrc1V4.jpg)

A new cell is immediately produced after pressing Enter. Python code can be entered in this cell, which is a Python cell. We could, for instance, make a variable. We repeatedly print "Hello, world!" as seen in the following screenshot:

![](image_rsrc1V5.jpg)

Simply click on the run cell to see what occurs when it is executed. When we pushed Enter, a new cell block was also created. Create a Markdown block for this cell block. Pressing Insert cell below will allow us to add another cell. We're going to write some code in this first cell, and we can enter code in the second cell that depends on the code in the first cell. Take note of what occurs when the code in the second cell is attempted to be executed before the code in the first. A mistake will appear and will look like follows:

![](image_rsrc1V6.jpg)

There is no definition of the complaint, the uncertain trigger. We must run this first cell in order for the second cell to function. The predicted result is then obtained when the second cell is run. Now consider what would happen if we changed the code in this cell to trigger = True rather than trigger = False. The alteration won't be noticed by this second cell. The result is the same if we run this cell one more. Therefore, we must run this cell first in order to make the change; after that, we may run the second cell and obtain the desired result.

![](image_rsrc1V7.jpg)

What has been going on behind the scenes? What's happening is that a kernel, which is essentially a running Python session, is keeping track of all of our variables and everything that has occurred thus far. The option to restart the kernel appears when we click on Kernel; doing so effectively restarts our Python session. We are originally informed that restarting the kernel will result in the loss of all variables.

It doesn't seem like anything has changed once the kernel has been restarted, but if we execute the second cell, an error will be generated since the variable trigger is missing. For this cell to function, the prior cell must be run first. Instead, we need to pick Restart & Run All if we want to not only restart the kernel but also rerun all of the cells. All cell blocks will be executed again following a kernel restart. Although it might not seem like much has changed, we started with the first cell and ran it before moving on to the second and third, as demonstrated below:

Libraries can also be imported. We may, for instance, import a module from Matplotlib. In this scenario, we need to utilize a so-called magic function, which starts with a%, the name of the magic function, and any parameters we need to send to it in order for Matplotlib to function interactively in a Jupyter Notebook. Later, we'll go into more depth about these, but for now, let's run that cell block. plt has now been loaded, and now we may utilize it. For instance, we'll enter the following code in this final cell:

 ![](image_rsrc1V8.jpg)

It is important to note that the cell's output is inserted right into the document. The created plot is readily apparent. When it comes to magic functions, this isn't the only one we have to offer. Check out some additional functions:

The following screenshot illustrates how the magic function, magic, prints information about the magic system:

![](image_rsrc1V9.jpg)

Another useful function is timeit, which we can use to profile code. We first type in timeit and then the code that we wish to profile, shown as follows:

![](image_rsrc1VA.jpg)![](image_rsrc1VB.jpg)

The magic function cd can be used to change the working directory, shown as follows:

![](image_rsrc1VC.jpg)

The magic function pylab is useful if we wish to start both Matplotlib and NumPy in interactive mode, shown as follows:

If we wish to see a list of available magic functions, we can type lsmagic, shown as follows:

 ![](image_rsrc1VD.jpg)

And if we wish for a quick reference sheet, we can use the magic function quickref, shown as follows:

 ![](image_rsrc1VE.jpg)

Now that we're done with this Notebook, let's give it a name. Let's simply call it My Notebook. This is done by clicking on the name of the Notebook at the top of the editor pane. Finally, you can save, and after saving, you can close and halt the Notebook. So this will close the Notebook and halt the Notebook's kernel. That would be the clean way to leave the Notebook. Notice now, in our tree, we can see the directory where the Notebook was saved, and we can see that the Notebook exists in that directory. It is an ipynb document.

### Exploring alternatives to Jupyter

Now we will consider alternatives to Jupyter Notebooks. We will look at:

*   Jupyter QT Console

*   Spyder

*   Rodeo

*   Python interpreter ptpython

The first alternative we will consider is the Jupyter QT Console; this is a Python interpreter with added functionality, aimed specifically for data analysis.

The following screenshot shows the Jupyter QT Console:

 ![](image_rsrc1VF.jpg)

It is very similar to the Jupyter Notebook. In fact, it is effectively the Console version of the Jupyter Notebook. Notice here that we have some interesting syntax. We have In [1], and then let's suppose you were to type in a command, for example:

 ![](image_rsrc1VG.jpg)

We see some output and then we see In [2].

Now let's try something else

1 + 1

![](image_rsrc1VH.jpg)

Right after In [2], we see Out[2]. What does this mean? This is a way to track historical commands and their outputs in a session. To access, say, the command for In [42], we type _i42\. So, in this case, if we want to see the input for command 2, we type in i2\. Notice that it gives us a string, 1 + 1\. In fact, we can run this string.

If we type in eval and then _i2, notice that it gives us the same output as the original command, In [2], did. Now, how about Out[2]? How can we access the actual output? In this case, all we would do is just _ and then the number of the output, say 2\. This should give us 2\. So this gives you a more convenient way to access historical commands and their outputs.

Another advantage of Jupyter Notebooks is that you can see images. For example, let's get Matplotlib running. First we're going to import Matplotlib with the following command:

import matplotlib.pyplot as plt

After we've imported Matplotlib, recall that we need to run a certain magic, the Matplotlib magic:

%matplotlib inline

We need to give it the inline parameter, and now we can create a Matplotlib figure. Notice that the image shows up right below the command. When we type in _8, it shows that a Matplotlib object was created, but it does not actually show the plot itself. As you can see, we can use the Jupyter console in a more advanced way than the typical Python console. For example, let's work with a dataset called Iris; import it using the following line:

from sklearn.datasets import load_iris

This is a very common dataset used in data analysis. It's often used as a way to evaluate training models. We will also use k-means clustering on this:

from sklearn.cluster import KMeans

The load_Iris function isn't actually the Iris dataset; it is a function that we can use to get the Iris dataset. The following command will actually give us access to that dataset:

iris  = load_iris()

Now we will train a k-means clustering scheme on this dataset:

iris_clusters = KMeans(n_clusters = 3, init =  "random").fit(iris.data)  

We can see the documentation right away when we're typing in a function. For example, I know what the end clusters parameter means; it is actually the original doc string from the function. Here, I want the number of clusters to be 3, because I know that there are actually three real clusters in this dataset. Now that a clustering scheme has been trained, we can plot it using the following code:

plt.scatter(iris.data[:, 0], iris.data[:, 1], c = iris_clusters.labels_)  

## CHAPTER 2

### Spyder

Unlike the Jupyter Notebook and the Jupyter QT Console, Spyder Spyder is an IDE. It incorporates IPython, Matplotlib, SciPy, and NumPy. It comes with Anaconda and can be expanded using plugins.

Spyder, an actual IDE made for scientific computing and data analysis, can be seen in the following screenshot:

![](image_rsrc1VJ.jpg)

Spyder Python 3.6

On the right, you can go to File explorer to search for new files to load.

Here, we want to open up iris_kmeans.py. This is a file that contains all the commands that we used before in the Jupyter QT Console. Notice on the right that the editor has a console; that is in fact the IPython console, which you saw as the Jupyter QT Console. We can run this entire file by clicking on the Run tab. It will run in the console, shown as follows:

![](image_rsrc1VK.jpg)

The following screenshot will be the output:

![](image_rsrc1VM.jpg)

That concludes our discussion of Spyder.

### Rodeo

Rodeo is a Python IDE developed by Yhat, and is intended for data analysis applications exclusively. It is intended to emulate the RStudio IDE, which is popular among R users, and it can be downloaded from Rodeo's website. The only advantage of the base Python interpreter is that every Python installation includes it, shown as follows:

![](image_rsrc1VN.jpg)

### ptpython

Ptpython, created by Jonathan Slenders, is a console-based Python REPL that may not be as well known. It is an independent project by him and solely exists on the console. It's available on GitHub. Even though it contains many lightweight features, IPython, syntax highlighting, and autocompletion are all included. With this command, it can be installed:

Pip Install ptpython

Our discussion of Jupyter Notebook alternatives comes to a close now.

### Conda's package management system

Conda and I will now talk about package management. We're going to look at the following subjects in this section:

*   Describe Conda.

*   Conda environment management

*   Conda's Python management

*   Conda's package management system

### Describe Conda.

What then is Conda? The Anaconda package manager is called Conda. Conda enables us to construct and manage many environments, enabling the existence of various Python, R, and related package versions. If you need to develop for many systems using various Python versions and associated packages, this can be quite helpful. You can manage the versions of Python and R with Conda, and it also makes package installation and management easier.

### Environment Conda management

Developers can use and control various Python versions contained in Conda environments. Testing and development on legacy systems may benefit from this. Environments can be duplicated by others by being exported, copied, and saved.

Here are a few typical commands for environment management.

When creating an environment:

env_name conda create --name prog1 prog2 Python=3 prog3 conda create --name env_name  

Conda env list is the command to list environments.

Conda info --envs can be used to check the environment.

Conda create --name new_env --clone old_env is the command to clone the environment.  

Conda remove --name env_name -all can be used to delete environments.

By producing a YAML file, users can share environments with others, who can use it to create a duplicate environment. It is considerably simpler to have Anaconda build a YAML file for you rather than trying to mimic what Anaconda would make by hand.

It is quite simple to build a new environment once you have made such a file or if you have gotten it from another user.

### Controlling Python

You can handle many Python versions using Anaconda, as was previously explained. You can perform a search to find out which Python versions are installable. You may even make environments for Python 2.7 and check to see what version of Python is present in them. The version of Python that is currently in use can also be updated.

### package control

Let's say that we want to install the package selenium, which is used for both web testing and web scraping. We can use the command to install a new package or we can list the packages that are already installed.

We should perform a search to see if the package is already installed on the Conda system. Not all packages that are offered by pip are also offered by Conda. That said, it is actually possible to install a package that is available through pip, albeit ideally, we can use the following command if we want to do so:

install selenium with conda

Unless you have a file that Anaconda can install directly from your system, the package we're interested in, selenium, can be downloaded automatically from the internet.

Use the next to install packages using pip:

install package_name using pip

Of course, there are several ways to delete packages:

selenium removal conda  

establishing a database

We'll now talk about creating a database that you can use. We're going to examine the following subjects in this section:

### Setting up MySQL

Python MySQL connector installation

databases creation, use, and deletion

Python cannot utilize MySQL without the MySQL connection. There are many SQL database implementations available, and while MySQL may not be the most straightforward database management system, it is full-featured, industrial-strength, frequently used in real-world scenarios, and it is also free and open source, making it a great tool for learning on. The free and open source MySQL Community Edition can be downloaded from MySQL's website (see [https://dev.mysql.com/downloads/](https://dev.mysql.com/downloads/)).

### Installing MySQL

If it is possible, I advise you to install MySQL on Linux computers using the package management system that is offered to you. Consider using SUSE's repository system, YUM if you're using a Red Hat-based distribution, APT if you're using a Debian-based distro, or APT. You might have to install MySQL from the source if you don't have a package management system.

Windows users can easily download MySQL from the company's website. Despite the fact that MySQL is available in 32-bit and 64-bit binaries, whichever program you download will probably install the right version for your system.

The website where you may download MySQL for Windows is located here:

![](image_rsrc1VP.jpg)

I recommend that you use the MySQL Installer. Scroll down, and when you're looking for which binary to download, be aware that this first binary says web community. This is going to be an installer that downloads MySQL from the internet as you're doing the installation. Notice that it's much smaller than the other binary. It basically includes everything you need in order to be able to install MySQL. This would be the one I would recommend you download if you're following along.

There are generally available releases; these should be stable. Next to the generally available releases tab are the development releases; I recommend that you do not download these unless you know what you're doing. 

### MySQL connectors

MySQL functions like a driver on your system, and other applications interact with MySQL as if it were a driver. So, you will need to download a MySQL connector in order to be able to use MySQL with Python. This will allow Python to communicate with MySQL. What you will end up

doing is loading in a package, and you will start up a connection with MySQL. The Python connector can be downloaded from MySQL's website (go to https://dev.mysql.com/downloads/connector/).

This web page is universal for any operating system, so you will need to select the appropriate platform, such as Linux, OS X, or Windows. You'll need to select and download the installer best matching the system's architecture, whether you have a 32-bit or 64-bit, and the version of Python. And then you will use the install wizard in order to install it on your system.

Here is the page for downloading and installing the connector:

![](image_rsrc1VR.jpg)

Be aware that we have a choice of platforms here. Even source code and platform-independent versions are available. If you're running a Debian-based system, you might be able to install this using APT. If you're running a Red Hat-based system, you might be able to install this using Ubuntu or YUM. We will need to be aware of the version of Python we're running because there are numerous distinct installers available. It is advised that you utilize the version that is most similar to the one being used in your project. Additionally, you will have to decide between 32-bit and 64-bit. Then you click on download and adhere to the installer's instructions.

Therefore, database administration is a significant topic; to discuss database management in its entirety would take us far beyond the scope of this book. We won't discuss how a decent database is created; instead, you should look at another source, perhaps a different Packt product, which would cover these crucial issues. With regard to SQL, we'll merely go through the fundamental commands you'll need to know. Additionally, since there is no discussion of permissions, we will presume that your database grants complete permission to the one person that is using it at any given time.

### Build a database

The following command, followed by the name of the database, can be used to create a database after installing MySQL in the MySQL command line:

ceate database

If there is no semicolon at the conclusion of a command, MySQL will wait until the command is truly finished.

With this command, you can view every database that is accessible:

show databases

With the following command, we may indicate the database we wish to use:

Use database_name

The command below can be used to delete a database if you so choose:

Drop database database_name

The MySQL command line is shown below:

![](image_rsrc1VS.jpg)

Let's practice managing databases. We can create a database with the following command:

create database mydb

To see all databases, we can use this command:

show databases

There are multiple databases here, some of which are from other projects, but as you can see, the database mydb, which we just created, is shown as follows:

![](image_rsrc1VT.jpg)

If we want to use this database, the command use mydb can be used. MySQL says the database has been changed. What this means is that when I issue commands such as creating tables, reading from tables, or adding new data, all of this will be done with the database mydb.

Let's say we want to delete the database mydb; we can do so with the following command:

drop database mydb

This will delete the database.

### Summary

In this chapter, we were introduced to Anaconda, learned why it is a useful starting point, downloaded it, and installed it. We explored some alternatives to Jupyter, covered managing the Anaconda package, and also learned how to set up a MySQL database. Nevertheless, throughout the rest of the book, we'll presume Anaconda has been installed. In the next chapter, we will talk about using NumPy, a useful package in data analysis. Without this package, data analysis with Python would be all but impossible.

## CHAPTER 3

### Examining NumPY

You should now have everything set up so that you can use Python for data analysis. Let's start by talking about NumPy, a crucial tool for handling data and conducting calculations. Understanding NumPy is essential since Python data analysis would not be possible without it. The usage of the capabilities offered by NumPy is our main goal in this chapter.

The following subjects will be covered in this chapter:

*   Data types in NumPy

*   assembling arrays

*   arrays sliced

*   Mathematics

*   Functions and procedures

We start out by talking about data types, which are fundamentally crucial when working with NumPy arrays. The manner that NumPy stores and manages data is covered in this chapter along with the dtype objects that control the various NumPy data types. We'll also quickly describe and introduce NumPy arrays called ndarray.

### Python arrays

Now let's discuss ndarrays, which are NumPy arrays. These aren't the kinds of arrays you may find in C or C++. The behavior of matrices in MATLAB or R is more comparable to that of mathematical objects like vectors, matrices, or tensors. Despite the fact that they may contain nonmathematical data like strings, their primary purpose is to manage and facilitate operations with data that is primarily numerical in nature. When an array is created, it is given a certain data type, or dtype, and all subsequent data must also be of that type. Axes, which have more than one dimension, are also present.

A vector would be a one-dimensional ndarray, which is a line of data. A square of data, or a two-dimensional ndarray, would be a matrix. Like a tensor, a three-dimensional ndarray would be essential book information. The ndarray can have any number of dimensions, but the majority are one or two dimensional.

dtype are similar to types in the core Python language, but NumPy dtype also resemble the fixed-length data types seen in other programming languages like C, C++, and Fortran. Dtypes do have a hierarchy; typically, a dtype starts with a string descriptor and is then followed by a power of two that specifies its size.

Following is a list of typical dtypes:

![](image_rsrc1VU.jpg)

Let's put some of the concepts we just spoke about into practice. The NumPy library will be loaded first on our agenda. The next step is to generate an array of 1s that are integers.

The array appears as follows:

![](image_rsrc1VV.jpg)

If we look at the dtype, we can see that it is an 8-bit integer (int8). Another option is to make an array of 16-bit floating-point numbers. This array resembles an integer array in appearance. The 1s have a dot at the end, which serves as a kind of hint that the data is floating-point rather than integer.

Let's build an array with unsigned integers in it:

![](image_rsrc1VW.jpg)

Again, these are 1s, and it appears to be a continuation of what we already have, but let's try to alter some of the data. For instance, it's acceptable to modify a value in the array int_ones to -1\. However, if I attempt to convert it to -1 in the unsigned integers, I will get 255 as a result.

Let's build a string-filled array.

![](image_rsrc1VX.jpg)Although a decent guess is typically made, there is no certainty, thus we haven't supplied the dtype parameter here. As an illustration, I want to give the items in this array a new value for Waldo. With this dtype, your strings are limited to four characters in length. Waldo, however, has five characters, thus when we modify the array and its elements, we get Wald rather than Waldo. This is due to the restriction that it can only have the first five characters, which are the following:

![](image_rsrc1VY.jpg)

Waldo functions quite fine in this scenario if I specifically provide the dtype and state that only 16 characters are permitted.

### Unique Numerical Values

NumPy also introduces the unique numerical values nan and inf in addition to dtype objects. These can appear in calculations involving mathematics. (nan) Not A Number. It shows that anything that ought to be numerical isn't actually defined mathematically. For instance, 0/0 produces nan. Nan can also be used to denote missing data; pandas, for instance, do this. In practice, the term "inf" refers to an amount that is arbitrarily huge, or larger than any number that a computer can conceive of. Additionally defined, the term "-inf" stands for arbitrarily tiny. This might happen if a mathematical operation blows up, or expands swiftly and uncontrollably.

Nothing can ever be compared to nan since it is the only thing that can ever be compared to another thing. To locate nan, you must use the NumPy function isnan. While nan is not compatible with the == sign, inf is. Nevertheless, using the function is finite or is inf to discriminate between finite and infinite numbers is preferable. The definition of nan and inf arithmetic includes a warning that it might not always yield the desired results. In order to help prevent problems when nan or inf are present, some specific functions are defined. As an illustration, nan sum computes the sums of iterable objects without including nan. A complete list of these routines is available in the NumPy documentation. Only when I use them will I mention them.

Now let's look at an illustration:

1.  First, an array will be created and populated with the values 1, -1, and 0\. Next, we divide this by 0 to determine the result. As a result, as soon as we do this, it complains because it is evident that we shouldn't divide by 0\. This was a lesson we had in elementary school!

![](image_rsrc1VZ.jpg)

Nevertheless, it generates numbers: 1/0 is inf, -1/0 is -inf, and Not a number, 0/0\. So, how can we recognize unique values?

2.  Let's start by executing a flawed loop:

![](image_rsrc1W0.jpg)We'll report the results of i == np.inf, i == -np.inf, and whether I is equal to nan, i == np.nan as we iterate through each possible value of vec2. We receive a list; the first two blocks of inf and -inf are acceptable, but this nan is not. We expected it to find a nan, but it did not. In order to test it, let's use the is nan function:

![](image_rsrc1W1.jpg)In reality, we were able to find the nan, so this does indeed work.

3.  Let's now distinguish between finite and infinite:

![](image_rsrc1W2.jpg)

Inf is not finite, which is not surprising. Both are not -inf. However, nan is undefined and does not qualify as either finite or infinite. Let's experiment with inf + 1, inf * -1, and nan + 1 to see what occurs. The nan is always here.

The result of raising 2 to the power of a negative infinity is zero. However, if we increase it to infinity, we obtain infinity. Additionally, inf is not equivalent to any particular number:

![](image_rsrc1W3.jpg)

4.  Let's now make an array and put the number 999 inside of it. This array would be raised to itself, or 999 to the power of 999, giving us the value inf.

![](image_rsrc1W4.jpg)

These programs can't manage a number this big. Despite this, we are aware that this number is finite. Although it is finite, the computer may as well treat it as limitless due to its size.

5.  Let's now create an array and designate the first entry as nan. Because nan + anything is nan, the result of adding the components of this array is nan:

![](image_rsrc1W5.jpg)

However, if we employ the nansum function, the nans will be disregarded, and we will obtain the logical result of 4.

### Establishing NumPy arrays

Let's speak about how to generate NumPy arrays now that we have reviewed NumPy data types and given a brief overview of NumPy arrays. We'll use a variety of routines to build NumPy arrays in this section. There are functions for producing what are known as empty ndarrays, ndarrays that are filled with 0s, 1s, or random integers, and ndarrays that are loaded with data. All of these topics will be covered together with the loading and saving of NumPy arrays from disk. Arrays can be made in a number different ways. You can create an array by using the array function, which accepts an iterable object or a list of iterable objects as input.

Lists of lists will be used for this, but they might also be tuples of tuples, lists of tuples, or even other arrays. There are various methods for automatically producing arrays that contain data. We can use functions like ones, zeros, or randn as examples; the latter returns data that has been created at random. These arrays call for passing a tuple that specifies the number of dimensions and length of each dimension, or the shape, of the array. Each generates arrays that are thought of be empty and devoid of interesting data. This is typically useless information made up of the bits that were present in the memory region where the array was initially constructed.

If we don't give the dtype argument, it will either be assumed to be of the floating-point variety. Take note of the table's final line:

![](image_rsrc1W6.jpg)

It is incorrect to believe that assigning an arr1 to a new variable would duplicate it. You actually get a new pointer to the same data instead. You must use the copy method, as we will see, if you want a new array with the identical data that is entirely independent of its parent.

### Making an ndarray

We create an ndarray in the notebook that follows. We're going to start by making a vector of one digits. Take note that the tuple being supplied only has the number 5 as its lone element. Thus, it will consist of a one-dimensional ndarray made up of the following five elements:

![](image_rsrc1W7.jpg)

It received the dtype floating-point 64 automatically:

![](image_rsrc1W8.jpg)

We can first try to convert this to an integer by using the following method, but the outcome will be useless:

![](image_rsrc1W9.jpg)

When converting a dtype, you must use extreme caution.

The right way to do this is to first generate a unique vector made up of five 1s, and then use that vector's elements as the input to a new array. The outcome is as follows:

![](image_rsrc1WA.jpg)

You'll see that vec1 actually has the right data type. Of course, we could have avoided this by initially providing the dtype we desired. We wanted 8-bit integers in this situation. This is what happened:

![](image_rsrc1WB.jpg)Create a cube of 0s now. We're going to construct a three-dimensional array in this case, consisting of slabs, columns, and rows.

Therefore, we're going to convert these into 64-bit floating-point values and have two rows, two columns, and two slabs in that sequence. This is the outcome:

![](image_rsrc1WC.jpg)

The top portion of the outcome will be regarded as one slab, and the bottom portion as the other slab.

Let's now generate a matrix with random data in it. In this instance, the randn function from NumPy's random module will be used to generate a square matrix with three rows and three columns:

![](image_rsrc1WD.jpg)

The number of rows and the number of columns are the first and second numbers we pass, respectively. You might have specified the number of slabs you want, the number of dimensions you want, and the length of each dimension by passing a third number, a fourth, a fifth, and so on.

We will now generate 2 x 2 matrices with the names we have decided upon and 2 x 2 x 2 arrays of numbers. So, the following matrix only contains names:

![](image_rsrc1WE.jpg)

We can see that the dtype is U5, which stands for Unicode strings that are five letters long.

Tuples are another option for building our arrays:

![](image_rsrc1WF.jpg)

Since we have an array with numerous layers in this instance, the array will ultimately be three-dimensional. This array's first slab's first row will be (1, 3, 5) and its second slab's first row will be (2, 4, 6) slab. The first slab is determined by [(1, 3, 5), (2, 4, 6)]. The second slab is determined by [(1, np.nan, 1), (2, 2, 2)]. We end up with a data cube overall:

![](image_rsrc1WG.jpg)

As we discussed before, we must exercise caution when copying the contents of an array.

Think about the following instance:

![](image_rsrc1WH.jpg)

For instance, we might erroneously believe that doing this will make a fresh copy of Mat2 and save it in Mat2_copy. However, keep an eye on what happens if we alter an entry in the alleged clone of this array or an entry in the original parent array. If we replace the element in the first row and the first column in mat2 to liam, the outcome is as follows:

![](image_rsrc1WJ.jpg)

If we examine the copy, we will see that the alteration has also had an impact on the copy:

![](image_rsrc1WK.jpg)

Therefore, we must utilize the copy method if we want an independent copy. The copy method is unaffected by changing the 0,0 element of mat2 next:

![](image_rsrc1WM.jpg)

The parent won't be impacted by modifications we make to the copy.

Following is a list of typical methods for saving ndarray objects:

![](image_rsrc1WN.jpg)

Use the save, savez, or savetxt functions, it is advised. The preceding table contains examples of these functions' typical syntax. If you want a comma-separated file with savetxt, just specify the delimiter option to the comma character. Additionally, savetxt can save a compressed text file if its name ends in.gz, saving you the process of having to compress the text file later. Be mindful that the file you specify will be saved in the working directory unless you write a complete file path.

Let's look at few potential methods for array saving. We should presumably check to see what our working directory is first:

![](image_rsrc1WP.jpg)

In this instance, I am now immediately in the desired working directory.

But if I wanted to, I could use the cd command to change the working directory, and then I would actually have that directory set as my working directory:

![](image_rsrc1WR.jpg)Having said that, let's construct a npy file, which is a type of native NumPy file. Using the save function from, we can store the array in this file format.

NumPy:

![](image_rsrc1WS.jpg)

The result will be a npy file with the name arr1\. In actuality, this file in our working directory is a binary. The load function can be used to load the array that was saved in this file:

![](image_rsrc1WT.jpg)

The identical data in mat1 can also be exported as a CSV file. For instance, we can store it using the next function:

![](image_rsrc1WU.jpg)Using this code, we can view the contents of mat1.csv:

![](image_rsrc1WV.jpg)

Rows are on new lines, and commas are used to divide the columns. Finally, we close this file:

![](image_rsrc1WW.jpg)

It follows that if we can store ndarray, we should be able to load it as well. Here are a few typical methods for loading an ndarray:

![](image_rsrc1WX.jpg)

These operations closely resemble those required to save ndarray. The generated ndarray has to be saved in Python. Keep in mind that an ndarray can be formed even if the array was not created by NumPy if you are loading from a text file. If you save to a CSV, you may use this to generate a NumPy ndarray in applications like Excel or a text editor. Python can then be used to load them. I assume that the data in the file you are loading can be read by an ndarray because it has a square format and only contains data of one type no strings or numbers mixed in.

Although ndarray can handle multitype data, you should instead use a pandas DataFrame, which we shall cover in a subsequent section. Therefore, I can use the loadtxt function to load the contents of the file I just produced, and the outcome will be as follows:

![](image_rsrc1WY.jpg)

### Summary

We began this chapter by introducing the NumPy data types. The key objects of interest in NumPy are called ndarray objects, and we swiftly moved on to discussing them. We spoke about making these arrays using programmer input, other Python objects, files, and even functions. We next discussed how mathematical operations are carried out on ndarray objects, ranging from straightforward arithmetic to comprehensive linear algebra. The use of array methods and functions, slicing ndarray objects, and algebra and linear equations with arrays will all be covered in the following chapter.

## CHAPTER 4

### Activities with NumPy Arrays

Now that we are familiar with how to make NumPy arrays, we can talk about the crucial subject of slicing NumPy arrays so that we can access and work with subsets of array data. This chapter will go through the fundamentals of array slicing, arithmetic, using arrays for linear algebra, and using array methods and functions.

### Explicit Selection of the Elements

The majority of what you need to know about ndarray slicing is already known if you know how to select subsets of Python lists. A new array is returned that contains the elements of the indexing object that match the members of the array being indexed. Remembering that there are multiple dimensions and that the indexing method should be able to manage them is the most crucial component of indexing.

Keep the following in mind while making explicit element selections:

*   A comma should be used to denote the separation of the indexing objects for the various dimensions; the object preceding the first comma shows how the first dimension is indexed. The index for the second dimension follows the first comma, the index for the third dimension follows the second comma, and so on.

### Arrays with colons for Slicing

Colon-based indexing of ndarray objects functions similarly to colon-based indexing of lists. Just keep in mind that there are now several realms. Keep in mind that Python regards the index as extending to either the beginning or the end of the dimension depending on whether the space before or after the colon is left blank. Depending on the number behind the second colon, a second colon can be used to tell Python, for example, to skip every other row or to change the order of the rows.

Here's an illustration. We first install NumPy and make an array.

![](image_rsrc1WZ.jpg)

Take note that the array we produced is three-dimensional. Due to the complexity of this array, let's deal with a two-dimensional 3 x 3 array instead:

![](image_rsrc1X0.jpg)

Here, we applied the copy technique. A new object was returned, but it's a view of the array's contents rather than a fresh copy of it. We must thus utilize the copy method while slicing as well, as we have seen before, if we want to make an independent copy.

If we want to modify the second row and second column's contents to Atilla in this new array, for example, we change this new array as follows:

![](image_rsrc1X1.jpg)

But the original text has not been altered:

![](image_rsrc1X2.jpg)

Therefore, the data in the first array has two separate copies. Let's now examine some other slicing strategies.

List-based indexing is demonstrated here. The first coordinate of each element from the item we want to capture is created into a list, and the second coordinate is then created into a list. Therefore, the values of 1 and 0 correspond to the element that we desire to choose; if this object were three-dimensional, a third list would be required for the third coordinate:

![](image_rsrc1X3.jpg)

Using slicers, we pick items from the upper-left corner:

![](image_rsrc1X4.jpg)

Let's choose some items from the middle column now:

![](image_rsrc1X5.jpg)

Let's choose some components from the center column while maintaining the shape of the matrix and not flattening it:

![](image_rsrc1X6.jpg)

Here, we need a two-dimensional object instead of this one-dimensional one. Instead of having only one row and no columns, it has one column and one row. This makes more sense. Let's choose the final two rows in the center column now.

![](image_rsrc1X7.jpg)

We arrange the rows in reverse:

![](image_rsrc1X8.jpg)

If you look at the original object, you will find that these rules are being applied in the opposite order from how they were initially ordered, which requires choosing columns with odd numbers:

![](image_rsrc1X9.jpg)

We can switch to a more intricate three-dimensional array to observe comparable slicing patterns. Here is an illustration of a 2 x 2 x 2 corner cube:

![](image_rsrc1XA.jpg)

The middle slice is seen here:

![](image_rsrc1XB.jpg)

This middle slice is clearly a two-dimensional array. So, if we want to maintain the dimensionality, another option is to add a new dimension using the new axis object from NumPy:

![](image_rsrc1XC.jpg)

We can also see that this object has three dimensions:

![](image_rsrc1XD.jpg)

Despite the fact that one of its dimensions has a length of 1, this is the case.

### Specialized Indexing

Now let's talk about more sophisticated indexing methods. Using another ndarray, we can index ndarray objects. Both ndarray objects with integer values that match the indices of the ndarray we want to slice and ndarray objects with Boolean values, where the value true indicates that a cell should be included in the slice, can be used to slice an ndarray.

Wayne-less components of arr2 will produce the following:

![](image_rsrc1XE.jpg)

This array was created to perform that indexing, and Wayne is not part of the selection:

![](image_rsrc1XF.jpg)

Except for the area where Wayne was, that is true everywhere.

Utilizing integer arrays to choose the desired elements is a more sophisticated method. In order to implement this slicing, we will now generate two arrays:

![](image_rsrc1XG.jpg)

According to the sequence in which these two arrays are stated, the first 0 in the first array indicates that the first coordinate is zero, and the first 0 in the second array indicates that the second coordinate is zero. Therefore, we have the element [0, 0] in the first row and first column of the final array. The entry from the original array with the values [0, 2] is in the first row and second column. The element that was in the third row and first column of the original array is then present in the second row and first column. You'll see that it was Wayne.

The following element, which represents Joey, was in the third row and third column of the original array.

Check this out with some more intricate arrays. We can view all entries in arr1 that are not Curtis, for instance:

![](image_rsrc1XH.jpg)

The indexing array appears as follows:

![](image_rsrc1XJ.jpg)

Here, the slicing pattern is somewhat more intricate:

![](image_rsrc1XK.jpg)

Idx0, Idx1, and Idx2 explain how to choose the first coordinates, second coordinates, and third coordinates, respectively. In this instance, we are choosing items from each of the original array's fourth components.

In order to show which elements will appear in the new array and what the coordinates from the original array are for those elements in the new array, I have actually created some code.

For instance, the result was a two by two by two three-dimensional matrix. We could use code like this: If we wanted to know what was in the second row, the second column, and the first slab of the sliced object:

![](image_rsrc1XM.jpg)

That made up the original array's elements 2, 0, and 2.

### Increasing Arrays

Using the syntax displayed on the screen, the concatenate function enables joining arrays together along a common axis. For this method to work, the arrays must have identical shapes along the axes that aren't utilized for binding. This joining of arrays yields a completely new ndarray as the end result. For this reason, other methods with a similar purpose exist, such stack. Not all of them will be covered.

Let's say we want to increase the number of rows in arr2\. Use the code below to accomplish this:

![](image_rsrc1XN.jpg)

We design a fresh assortment. The copy procedure is not necessary in this case. This is what happened:

![](image_rsrc1XP.jpg)

By tying a new array to the data (names in the array), we have added a fourth row to this one. Even yet, the array only has two dimensions. See, for instance, the array in the example that follows. As you can see, this is two-dimensional but only has one column, whereas the previous one only has a single row. The outcome of adding this new column is as follows:

![](image_rsrc1XR.jpg)

The use of arrays for mathematical operations will continue.

### Arrays and Algebraic Computations

Let's discuss some of the numerical operations you can perform with arrays now that we have seen how to build and access data with NumPy arrays. In addition to addressing utilizing NumPy arrays for linear algebra, we will explore using them for arithmetic in this part.

### Arithmetic Using Two Arrays of Equal Sizes

Component-wise arithmetic is usually used with NumPy arrays. This implies that an operation like addition is carried out by matching equivalent components in the two matrices when we have two matrices with equal forms. This holds true for all arithmetic operations, including logical operators as well as addition, subtraction, multiplication, and division.

Here's an illustration. First, two random data arrays are created:

![](image_rsrc1XS.jpg)

Although I illustrate these concepts using arithmetic involving two arrays, they can also be used to arrays and scalars, as we can see in the following example where we add 100 to each element in arr1:

![](image_rsrc1XT.jpg)

Next, we multiply each component of arr1 by 2:

![](image_rsrc1XU.jpg)

Next, we multiply each element in arr1 by two.

![](image_rsrc1XV.jpg)

Then we multiply what is in arr1 and arr2:

![](image_rsrc1XW.jpg)

You'll notice that the shapes of arr1 and arr2 are similar. Here, using these two arrays, we conduct an even more difficult calculation:

![](image_rsrc1XX.jpg)

Notice that inf and nan were the results of this calculation.

### Broadcasting

We have used two arrays with the same shape thus far. In actuality, this is not required. While it is true that we cannot always add two arrays of the same shape, there are several circumstances in which we can logically perform an arithmetic operation on arrays of various shapes. Information in a smaller array is in certain ways regarded as though it belonged to a larger array with repeated values but equal forms. Let's look at some examples of this broadcasting tendency.

Remember that the array arr1 contains three rows, three columns, and three slabs? It is 3 x 3 x 3\. We construct an object here, arr3:

![](image_rsrc1XY.jpg)

The form of this object is (1, 1, 3). This object, then, has one row and one column but the same number of slabs as arr1\. This is an instance where broadcasting is appropriate, and the outcome is as follows:

![](image_rsrc1XZ.jpg)

Columns 0 and 2 were set to 0, and the middle column was set to 1\. As a result, the middle column is effectively selected, and the other two columns are set to 0\. This object was successfully duplicated so that it appeared as though I was multiplying arr1 by an object, where the first, third, and second columns are all composed of 0s.

Let's try changing the object's dimensions so that it has one column, one slab, and three rows to see what happens:

![](image_rsrc1Y0.jpg)

The outcome is as follows:

![](image_rsrc1Y1.jpg)

Let's perform another transposition now. We're going to multiply a triangular object whose centre slab is made up entirely of ones. Thus, when I multiply, the following occurs:

![](image_rsrc1Y2.jpg)

### Algebraic Linear

It's important to know that NumPy was created to facilitate linear algebra. A linear algebra vector in a 1D NumPy array, a matrix in a 2D array, and a 3D,

All ndarray to tensors, or in 4D. Therefore, NumPy offers support for arrays when necessary for linear algebra operations like matrix products, transposition, matrix inversion, etc. The linalg module provides support for the majority of NumPy's linear algebra features. A list of frequently used NumPy linear algebra functions is provided below:

![](image_rsrc1Y3.jpg)

Some of these are in the linalg module you need to import, while others are ndarray methods. Transpose has thus been demonstrated up to this point in previous cases. You'll see that we used transpose to swap the rows and columns in this example.

Transposition in arr4 is as follows:

![](image_rsrc1Y4.jpg)

We reversed the axes after I declared that arr4 was actually arr3\. As a result, axis 0 would continue to be axis 0, axis 1 would be axis 2, and axis 2 would remain axis 1 of the previous array.

Let's look at some more instances now. Let's watch a reshaping demonstration. Consequently, the first thing we do is make an array with eight elements:

![](image_rsrc1Y5.jpg)

The elements of this array can be rearranged to fit into another array with a different shape. The new array must now have the same amount of elements as the old array in order to be valid. So, do the following to make a 2 x 4 array:

![](image_rsrc1Y6.jpg)

Like the original array, it has eight elements. Additionally, it produced an array with the remaining components in the second row and the remaining four elements in the first row. With arr6, I could perform a similar manipulation:

![](image_rsrc1Y7.jpg)By looking at this array, you can kind of infer how the logic was implemented.

Let's examine some more sophisticated linear algebra functionality now. Let's load a function called load_iris from the datasets module of the Scikit-Learn package so that we may examine the standard Iris dataset:

![](image_rsrc1Y8.jpg)

Consequently, the following is iris transposed:

![](image_rsrc1Y9.jpg)

Copy this array and do the following:

![](image_rsrc1YA.jpg)

I also want to make a new array with just the final column of the copied instance of Iris, and I make another array with the remaining columns as well as a column of ones.

We're going to build a new array right now that will represent a matrix product. I therefore assert that X squared equals X multiplied and transposed by X, and the resulting array is as follows:

![](image_rsrc1YB.jpg)

It is 4 x 4\. Now let's get the matrix X squared, which is the inverse.

This will be the inverse matrix:

![](image_rsrc1YC.jpg)

I take this inverse and multiply it by the result of transposing matrix X by matrix Y, which is the one-column matrix I previously made. The outcome is as follows:

![](image_rsrc1YD.jpg)

This is actually how we solve for coefficients in a linear model, so it is not some random series of calculations. In the initial matrix, y = iris_cp[:, 3], a variable's value that we want to forecast using the information in X is represented; however, for the time being, I'd just like to show you how some linear algebra works. You now have all the information necessary to construct a function that fits a linear model whenever you come across one.

Finding a matrix's SVD decomposition is another frequent task in data analysis, and the SVD decomposition is offered in the following linear algebra function:

![](image_rsrc1YE.jpg)

Thus, the spectral values are represented by the last line. Spectral values of a matrix are represented in the output by Spectral Value Decomposition (SVD) values. The left singular vectors are as follows:

![](image_rsrc1YF.jpg)

The appropriate singular vectors are these:

![](image_rsrc1YG.jpg)

### Using Array Techniques and Functions

The use of NumPy array methods and functions will now be covered. We will examine common ndarray functions and methods in this section. These capabilities go beyond the idea of Pythonic programming and let you carry out typical activities with a clear, understandable syntax.

### Array Techniques

Finding the mean of a dataset or multiple means of different datasets are only a couple of the typical jobs that are made easier by the methods included in NumPy ndarray functions. We can obtain mathematical and statistical metrics, sort the rows and columns of an array, and much more. There are so many features that can accomplish so many tasks! I won't list each one. The functions required for typical administrative activities, such as interpreting arrays as lists or sorting array contents, are shown in the following:

![](image_rsrc1YH.jpg)

The next section shows typical statistical and mathematical techniques, including calculating the mean or sum of an array's contents:

![](image_rsrc1YJ.jpg)

Additionally, we provide techniques for arrays of Boolean values:

![](image_rsrc1YK.jpg)

Take a look at a few of these in a notebook. Create an array of random values after importing NumPy:

![](image_rsrc1YM.jpg)

Let's examine a few of the adjustments we can make to this array. We can force the array into a list, for example:

![](image_rsrc1YN.jpg)

The array can be "flattened" in the following ways to transform from a 4 × 4 array to a 1D array:

![](image_rsrc1YP.jpg)

The fill method can be used to fill an empty array as well. Here, I construct a blank string-specific array and populate it with the string Carlos:

![](image_rsrc1YR.jpg)

We can add up the items in an array to achieve the following result:

![](image_rsrc1YS.jpg)

They can add along axes as well. Next, we add up the rows:

![](image_rsrc1YT.jpg)

Additionally, we add up the columns in the following:

![](image_rsrc1YU.jpg)

In place of, say, adding up all of the contents of the rows, cumulative sums enable you to do the following:

*   totaling the first row

*   total the first and second rows after that.

*   The first, second, and third rows will follow.

*   The first, second, third, fourth, and so forth rows will follow.

The following can be seen:

![](image_rsrc1YV.jpg)

### Using ufuncs to vectorize

ufuncs are specialized NumPy functions made to deal with arrays; they support vectorization in particular. The members of an array are subjected to a component-wise vectorized function. These are frequently highly optimized functions that are running on a faster language, like C, in the background.

Here are a few typical ufuncs, many of which are mathematical:

![](image_rsrc1YW.jpg)

Let's look at various ufuncs applications. Finding the sign of each element in arr1, that is, whether it is positive, negative, or zero, will be our first task.

![](image_rsrc1YX.jpg)

I then multiply this array by arr1 using this sign. The outcome is the same as if we had taken arr1's absolute value:

![](image_rsrc1YY.jpg)

We now calculate the product's contents square root. The square root is clearly defined because each component is non-negative:
![](image_rsrc1YZ.jpg)

### Specific Ufuncs

We can develop our own ufuncs, as was previously indicated. Utilizing pre-existing ufuncs, vectorized operations, array methods, and other features of Numpy's infrastructure can help us develop ufuncs that, component-wise, give the desired outcomes. Say we decided against doing it for some reason. The vectorize function in NumPy can be used to generate a new vectorized version of an existing Python function if all we want to do is vectorize it such that it applies to an ndarray component-wise. When a function is input into vectorize, the result is a vectorized version of the input function.

If performance is not important to you, vectorize is OK to employ, but the function it produces may not be quick. In reality, the earlier method creating your vectorized function using NumPy's built-in functions and infrastructure creates ufuncs far more quickly.

We'll start by defining a function that only accepts a single scalar value. It truncates, which means that if a number is less than zero, it is replaced by zero:

![](image_rsrc1Z0.jpg)

Let's attempt to apply this function to our matrix arr1 even though it is not vectorized:

![](image_rsrc1Z1.jpg)

Then, we would hope that every bogus amount in this matrix is actually equal to zero. But when we try to use it, it just plain doesn't work:

![](image_rsrc1Z2.jpg)

Making a ufunc that does the identical task as the original function is what we must do. As a result, we can use vectorize to get a vectorized version that functions as intended, but it is not particularly effective:

![](image_rsrc1Z3.jpg)

This is demonstrated by building a considerably faster version that makes use of the infrastructure already present in NumPy, such as indexing based on Boolean values and setting values to zero. The resultant ufunc is as follows:

![](image_rsrc1Z4.jpg)

Let's evaluate how quickly these two functions perform. The vectorized version produced by vectorize is as follows:

![](image_rsrc1Z5.jpg)

The one that is manually constructed comes next:

![](image_rsrc1Z6.jpg)

You'll see that the second function, which was manually constructed, was significantly faster than the first one. It was actually almost ten times slower.

### Summary

In this chapter, we began by deliberately choosing elements from an array. We investigated extending arrays and sophisticated indexing. In addition, some array-based linear algebra and arithmetic were addressed. We talked about using vectorization with ufuncs, as well as array methods and functions. We'll start learning about pandas, another significant package, in the following chapter.

## CHAPTER 5

### The fun of pandas! Describe pandas.

NumPy has been covered in earlier chapters. Let's move on to pandas, a well-designed Python module for data management, manipulation, and storage. This chapter will begin with a discussion of what Pandas is and why people use it. The two most crucial objects offered by pandas, series and DataFrames, will then be covered. Then, we'll talk about subsetting your data. We'll learn the basics of pandas in this chapter, including its appeal.

### How do pandas behave?

The two essential Python objects introduced by pandas are series and DataFrames, with the latter possibly being the most valuable. However, DataFrames in pandas can be seen as collections of series. Data is arranged in a series, which is similar to a list in simple Python or a 1D NumPy array. A series also has a single data type, similar to the NumPy array, but indexing with a series is different. Row and column indices are not easily controlled with NumPy, but each member of a series must have its own index, name, or key, depending on how you want to think about it. The index could be made up of dates, such as trading days for a stock series, or strings, such as cities in a country, with the associated elements of the series denoting some statistical value, such as the city's population.

A DataFrame is a collection of related series that have the same length and index and are bound into a single tabular object. Although this object resembles a NumPy 2D ndarray, it is distinct from one. The data type of each column does not have to be the same. Returning to the cities example, we could have columns for each city's population, state or province of residence, and a final column with Boolean values to indicate whether the city is the capital of either a state or a province. This would be difficult to accomplish with NumPy alone. It is likely that each of these columns has a distinct name, a string that identifies the data it holds; perhaps this can be compared to a variable. With the help of this object, we can manipulate, read, and save our data quickly and effectively.

We'll get a sneak peek at what series and DataFrames can do in the following Notebook:

![](image_rsrc1Z7.jpg)

Both NumPy and pandas will be loaded, and we'll see how to read a CSV file in each of them. Although CSV files can include a variety of data types and can be loaded into NumPy, in order to manage them, you must develop a custom dtype that closely resembles the desired data. In this case, the Iris dataset is contained in the CSV file iris.csv.

In order to load this, we must take into consideration the fact that not all of the data in each row will be of the same kind. In particular, the last column is for species and is a text rather than a numeric field. Thus, we must build a special dtype, which we do in this instance and refer to as the new dtype schema:

![](image_rsrc1Z8.jpg)

This dataset can be added using the NumPy function loadtxt with the dtype argument set to the schema object and the delimiter set to a comma to indicate that it is a CSV file. In fact, we can read this dataset as follows:

![](image_rsrc1Z9.jpg)

Please take note that your working directory must contain this dataset. This is what we would see if we were to examine this dataset:

![](image_rsrc1ZA.jpg)

The actual output has more lines; this output snapshot is merely for illustration. A new entry is made into this one-dimensional NumPy array for each row of the dataset. In fact, this is a NumPy array:

![](image_rsrc1ZB.jpg)

The following command selects the top five rows:

![](image_rsrc1ZC.jpg)

If we just want to work with sepal lengths, which are the initial elements in each row, we can choose the first five rows and declare that:

![](image_rsrc1ZD.jpg)

Additionally, we can choose species and petal length:

![](image_rsrc1ZE.jpg)

However, using pandas to accomplish this is preferable. We'll use the read_csv function in pandas, which will appropriately parse the CSV file automatically:

![](image_rsrc1ZF.jpg)

Look at this dataset and observe how much more readable it is when presented in Jupyter notebooks. In fact, this is a pandas DataFrame.

![](image_rsrc1ZG.jpg)

The head function can be used to view the first five rows:

![](image_rsrc1ZH.jpg)

By expressing it as if it were an attribute of this DataFrame, we can also view the sepal length:

![](image_rsrc1ZJ.jpg)

Actually, what we get is a series. Going back to the first five rows, we can choose a subset of this DataFrame by choosing the columns species and petal_length:

![](image_rsrc1ZK.jpg)

Having said that, NumPy is the foundation on which pandas is based. In reality, the NumPy object that pandas is utilizing to describe its contents is visible:

![](image_rsrc1ZM.jpg)

In fact, we can build a pandas DataFrame using the NumPy object we built earlier:

![](image_rsrc1ZN.jpg)

It's time to take a closer look at DataFrames and Pandas Series.

### Investigating Dataframe Objects and Series

We'll start by examining DataFrame objects and Pandas series. This part will introduce us to pandas series and DataFrames by examining how they are made. Series will be our first topic since they serve as the foundation for DataFrames. Series are objects that resemble one-dimensional arrays and contain just one type of data. You could reasonably infer from this fact alone that they are quite similar to one-dimensional NumPy arrays, but series offer additional features that make them more suited for data management over NumPy arrays. An index, which is metadata identifying the series' contents, can be used to generate them. In order to handle missing data, series use NumPy's NaN to represent the missing data.

### Developing series

Lists, tuples, and other array-like objects can be used to form series. ndarray objects in Python. A series can also be produced from a Python dict. A series can also have an index added to it by creating one and giving either an index or an object with an array-like structure made up of distinct hashable values to the series' create method's index parameter.

An index can be made independently as well. While building an index is similar to generating a series, we demand that each value be distinct. Every series has an index; if none is given, a straightforward numeric sequence beginning with 0 will be used instead. By including a string in the name argument of the series create method, we may give a series a name. We do this so that, if we were to use this series to create a DataFrame, we could automatically give the series a column or row name and be able to know what date the series is describing.

To put it another way, the name offers helpful info, and I would advise setting this argument whenever it is reasonable to do so. Let's look at a practical case. The series and DataFrame objects were imported directly into the namespace, as you can see:

![](image_rsrc1ZP.jpg)

Due to the extensive use of these things, we do this quite regularly. Here, we establish two series, one with the digits 1, 2, 3, and 4, and the other with the letters a, b, and c:

![](image_rsrc1ZR.jpg)

Both of these series have an index that was given to them automatically.

We'll make an index now, and the names of American cities will be the entries:

![](image_rsrc1ZS.jpg)

In order to assign this index to the series we generated, we will first create a new series of numbers named pops. These cities have thousands of residents. This information came from Wikipedia. We also give this series the term Population. This is what happened:

![](image_rsrc1ZT.jpg)

This is the population of Phoenix, which we do know, but you'll see that I added a small extra value to show that I could. A dictionary can be used to build a series as well. In this instance, the values and the keys of the dictionary will correspond to the series' index and values, respectively. So we've added state names here:

![](image_rsrc1ZU.jpg)

Using a dictionary, I also make a series and add the regions of each of these cities to it:

![](image_rsrc1ZV.jpg)

Now I'd like to point out that these series are not all the same length and that they also don't all contain the same keys. The indices in each one differ from one another. Keep in mind that we'll employ these series in the future.

### Establishing DataFrames

Series are fascinating, mainly because pandas DataFrames are constructed using them. A pandas DataFrame can be thought of as a collection of series that are combined to create a tabular object, with the series being the rows and columns. We will be showing some of the several methods we can generate DataFrames. A DataFrame can receive an index. By using the columns option, we can also explicitly specify the column names. The same guidelines apply when choosing column names as when picking index names.

Let's look at a few methods for creating DataFrames. Making DataFrames will be the first thing we do, and we won't be too concerned with their indices. A NumPy array can produce a DataFrame:

![](image_rsrc1ZW.jpg)

Here, we have a numerically-filled three-dimensional NumPy array. By providing this object as the first input to the DataFrame construction function, we can easily generate a DataFrame from it:

![](image_rsrc1ZX.jpg)

We may modify this DataFrame by adding indices and column names as desired:

![](image_rsrc1ZY.jpg)

A collection of tuples is used to build DataFrames:

![](image_rsrc1ZZ.jpg)

A dict can also be used to generate DataFrames:

![](image_rsrc200.jpg)

Let's say we want to generate a DataFrame, but the dict we pass it doesn't contain lists with the same lengths. This will result in a mistake:

![](image_rsrc201.jpg)

The function does not know how to assign missing information, hence an index will need to be supplied to these values. The data in these lists cannot be aligned by it.

However, if we were to pass a dictionary (and the dictionary's values were series with different lengths but an index), it would work without a problem:

![](image_rsrc202.jpg)

Instead, it will do so and replace any gaps in the information with NaN as it is aware of how to align items in the various series.

As you may remember, these series are not all the same length, therefore let's establish a DataFrame that has information about them. Furthermore, they don't all have the same index values, but we can still use them to build a DataFrame:

![](image_rsrc203.jpg)

However, this is not the DataFrame that we need in this instance. It is oriented incorrectly; the rows correspond to what we would consider variables, and the columns to be keys. So, using the approach that we truly want, we can generate the DataFrame using a dictionary:

![](image_rsrc204.jpg)

Alternatively, we could use a NumPy array and the T method to transpose the DataFrame into the correct orientation:

![](image_rsrc205.jpg)

### Including Data

The concat function or append method can be used to add more data to a series or DataFrame that has already been created. The data that will be added to the existing object is contained in an object that we send to the method. We might be able to append new rows or new columns while using a DataFrame. Using a dict, series, or DataFrame, we can concatenate existing columns to create new ones.

Let's see how we can update the series or DataFrame with new data. Let's, for instance, add Seattle and Denver as two more cities to the pops series. This is what happened:

![](image_rsrc206.jpg)

The fact that a new series was returned as opposed to modifying the old series indicates that this was not done in place. And I'm going to create a DataFrame containing the data I want, and then I'm going to add new rows to it:

![](image_rsrc207.jpg)

Additionally, I may create additional DataFrames to add new columns to this one.

I have two DataFrames on a list that I have. I already have df and the new DataFrame with the columns I want to add. Instead of altering the current DataFrames, this will produce a brand-new DataFrame, which we must then assign to a variable:

![](image_rsrc208.jpg)

### DataFrames are Saved

Let's say we have a DataFrame with the name df. The data in the DataFrame can be simply saved. Using the to_pickle method and the filename as the first parameter, we can pickle the DataFrame, which saves it in a Python-friendly manner.

With to_csv, to_json, or to_html, we can save a CSV file, a JSON file, or an HTML table. There are numerous additional formats accessible; for instance, we can store data in Stata, DAT files, HDF5 format, Excel spreadsheets, and even copied to your clipboard.

Later, we'll talk about additional approaches and how to load data in various formats.

In this illustration, I create a CSV file and save the data in the DataFrame:

![](image_rsrc209.jpg)

By this point, you should have a better understanding of what series and DataFrames are. Next, we'll discuss subsetting data in a DataFrame so that you can quickly and easily find the information you require.

### Data Subsetting for you

Let's work with the data that pandas series and DataFrames contain now that we know how to create them. We will examine how to retrieve and work with the data we store in a pandas series or DataFrame in this section. Naturally, this is a significant subject; otherwise, these items would be useless.

The fact that there are numerous methods for subsetting DataFrames should not come as a surprise. We won't go over every quirk here; consult the docs for a thorough explanation. However, we will talk about the most crucial feature that each and every Pandas user should be aware of.

### Series Subsetting

First, let's examine series. There are important lessons that apply there because they are comparable to DataFrames. Square brackets are the simplest way to subset a series, and we can do this just as we would with a list or NumPy array. Although the colon operator is effective in this case, there are other options. Instead of only considering the location of the components in the series, we can choose items based on the series' index and still adhere to many of the same guidelines as if we were choosing elements based on numbers that represented the positions of the members.

The colon operator also functions, mostly as anticipated. Pick every object spanning two indices:

![](image_rsrc20A.jpg)

The colon operator does, however, take the terminus into account, unlike when working with integer locations. When indexing using Booleans, this is a case that is very intriguing. I'll demonstrate how such a use may appear. To obtain data inside a certain range, this can be useful. An array-like object, such as a list, NumPy array, or another series, can be used for indexing if we can get it to produce Booleans. Here is some sample code that illustrates how to index a series:

![](image_rsrc20B.jpg)

As of now, indexing using Booleans and integers operates as expected:

![](image_rsrc20C.jpg)

The only truly intriguing example is when we combine the colon operator with indices; take note in particular of how all betas and deltas are included. This isn't the colon operator's typical behavior, after all. Here is a fascinating illustration:

![](image_rsrc20D.jpg)

We have a series, and the index of the series contains integers, but not in the usual order from 0 to 4\. The sequence is now jumbled. Think about the indexing that we asked for. What will occur? We can assert, on the one hand, that the final command will choose depending on the indices. Since there is nothing in between components 2 and 4, it will choose those two. On the other hand, it might choose the third and fourth members in the series using the integer locations. In other words, if we count from 0, it's positions 2 and 3, as you would anticipate if you treated srs2 as a list. Which conduct will win out? It's not entirely obvious.

### Indexing Techniques

Pandas has techniques that let us explicitly declare the indexing strategy we want to use. As would be the case if we were working with a list, we can also distinguish between indexing based on the values of the series index and indexing based on the positions of the objects in the series. We'll concentrate on the two techniques loc and iloc. If we try to choose key items that don't exist because loc relies on selecting based on the series index, we will encounter an error. Iloc indexes depending on integer position, just like if we were working with a Python list. Therefore, an error would result if we attempted to index with a non-integer in iloc or to choose an element outside of the range of acceptable integers. A hybrid technique called ix functions like loc but switches to iloc mode if input that cannot be processed with respect to the index is passed. I advise sticking with loc or iloc the majority of the time because there is uncertainty on how ix will act.

Let's revisit our illustration. In this situation, it turns out that square brackets index like iloc, that is, they index based on integer position as if srs2 were a list. Using loc would yield the alternate outcome if we wished to index based on the index of srs2\. Once more, take note that both endpoints were utilized in this instance. Contrary to how we usually think about the colon operator, this behavior:

![](image_rsrc20E.jpg)

### DataFrame slicing

After talking about slicing a series, let's explore slicing a dataframe. The good news is that most of the difficult work has already been done when discussing series slicing. Although loc and iloc were first introduced as series methods, they are also DataFrame methods. After all, you should see DataFrames as a collection of series that have been joined together to form columns.

We now need to consider how the lessons we learnt for series apply to a two-dimensional environment. If we use bracket notation, only the columns of the DataFrame will function. To subset rows of the DataFrame, we will require the use of loc and iloc. Actually, these approaches can accommodate two positional defenses. According to the previously discussed rules, the first positional argument defines which rows to select and the second positional argument determines which columns to select. To pick all columns and only apply the selection rules to rows, use the second option. This indicates that in order to choose our columns more carefully, the first argument should be preceded by a colon.

While ix may permit mixing of this behavior, loc and iloc will impose index-based or integer-position-based indexing on both of their parameters. I would advise against doing this. The outcome is too vague for a future reader. I would advise method chaining if you wanted to combine the loc and iloc behaviors. This means that you should use the loc method to choose the rows and iloc to choose the columns before selecting rows based on the index and columns based on integer locations. When you do this, there is no doubt as to how the DataFrame's components are selected.

What happens if you only want to select one column? What transpires is as follows:

![](image_rsrc20F.jpg)

There is a shortcut for achieving this; simply treat the specific column as a DataFrame attribute, an object, and choose it that way by using dot notation. This can be useful:

![](image_rsrc20G.jpg)

Keep in mind that a DataFrame is hidden by NumPy arrays because pandas is based on NumPy.

The next fact should not come as a surprise to you now that you are familiar with NumPy arrays. When a DataFrame's result of slicing is assigned to a variable, the variable hosts a view of the data in the original DataFrame rather than a copy of the data:

![](image_rsrc20H.jpg)

You must employ a DataFrame's copy method if you want to independently copy this data. For series, the same is true.

Now let's consider a case in point. Here, we construct a DataFrame, df, with intriguing column names and indices:

![](image_rsrc20J.jpg)

By considering the first column's name as an attribute of the df, I can quickly obtain a series that represents the data in the first column. Next, we see how loc and iloc behave. Iloc selects the rows and columns as if they were lists, using integer positions, as opposed to loc, which selects the rows and columns based on their indices:

![](image_rsrc20K.jpg)

Here, technique chaining is evident. You'll see that input 10 begins similarly to input 9 from the previous presentation, but I then called loc on the resulting view to further subset the data. The outcome of this technique chaining was kept in df2\. With df2, I also replaced the items in the second column's contents with a fresh set of personalized data:

![](image_rsrc20M.jpg)

Notice that we have to utilize a copy method to create df2; the original data is unaffected. This is because df2 is an independent copy of df. This brings us to a crucial point. Series and DataFrames can have their contents changed; they are not immutable objects. Making updates to content in NumPy arrays functions similarly to this. However, be cautious when making changes across columns as occasionally unforeseen outcomes emerge from the fact that the columns may not be of the same data type:

![](image_rsrc20N.jpg)

Here is an example of assignment:

![](image_rsrc20P.jpg)

I won't go into much detail because this behavior is quite similar to what you've seen in NumPy. Subsetting deserves further explanation, especially when the index is truly a MultiIndex, but that will come later.

### Summary

This chapter covered pandas' functions, introduction, and exploration of its series and DataFrames. Finally, we discussed storing DataFrames. We also looked at adding data to a series and a DataFrame. We shall discuss arithmetic, function applications, and function mapping in the following chapter.

## CHAPTER 6

### Using Pandas for Arithmetic, Applying Functions, And Mapping

With pandas series and DataFrames, we've seen some fundamental jobs performed. Next, let's discuss some more engaging applications. In this chapter, we'll go over some previously covered subjects again, including using pandas to handle missing data and applying arithmetic functions to multivariate objects.

### Arithmetic

Here's an illustration. As soon as possible, we'll launch Pandas and NumPy.

A screenshot of two series, srs1 and srs2, is shown below.

![](image_rsrc20R.jpg)

While srs1 index ranges from 0 to 3, skips through 4, and then jumps to 5, srs1's index ranges from 0 to 4\. Although these two series are essentially the same length, you can't assume that the elements will coincide as you may anticipate. Let's use the following code as an example. What happens when srs1 and srs2 are combined?

![](image_rsrc20S.jpg)

There were two NaNs made. The reason for this was that while elements 0 to 3 could be matched up from both series, elements 4 and 5 had non-equivalent elements for each index in both series. When we multiply, this will also be the case, as demonstrated by the following:

![](image_rsrc20T.jpg)

Alternatively, we might exponentiate as follows:

![](image_rsrc20U.jpg)

Boolean arithmetic, however, is distinct. As would be expected in this situation, comparison is done element by element. As evidenced by the following, it appears that Boolean comparison doesn't give a damn about the index:

![](image_rsrc20V.jpg)![](image_rsrc20W.jpg)

Consider the srs2 square root, as displayed here:

![](image_rsrc20X.jpg)

Although we have extracted the square roots of the series' elements, the series' indices have been retained. We can validate that this is still a series if we take the absolute value of srs1 again, an expected result which is displayed as follows:

![](image_rsrc20Y.jpg)

Applying a custom ufunc now. We're utilizing decorator notation in this case. Let's examine the results of applying this truncation function to srs1 using an array as a vectorized version in the following screenshot:

![](image_rsrc20Z.jpg)

It should be noted that srs1, which was once a pandas series, is now a NumPy ndarray. As a result, the series' index was lost.

Calculate the srs1 mean:

![](image_rsrc210.jpg)

alternatively, a standard deviation, as in:

![](image_rsrc211.jpg)

The ultimate component is as follows:

![](image_rsrc212.jpg)

or the location of the maximal element, as in:

![](image_rsrc213.jpg)

Or the total of the series' constituents when they are ordered successively to form a new series:

![](image_rsrc214.jpg)

Let's now discuss the application and mapping of functions. This resembles the truncation function that we previously defined. I'm creating a temporary function with a lambda expression and applying it to each member of srs1 as shown below:

![](image_rsrc215.jpg)

To do this, we might have created a vectorized function, but notice how applying allowed us to keep the series structure. Let's start a new series, srs3, which is displayed as follows:

![](image_rsrc216.jpg)

See what happens when we map srs3 to a dictionary after creating one. Keep in mind that the srs3 elements and dictionary keys match. As a result, after mapping, I have another series and the values of the dictionary objects that match to the keys that the series map looked up, as seen below:

![](image_rsrc217.jpg)

Like apply, this also functions with functions.

### Math using DataFrames

The math between DataFrames is somewhat similar to that of series or NumPy array computation. The operation between a DataFrame and a scaler is as expected, but the math between a DataFrame and a series needs to be done carefully. It is important to remember that when using a DataFrame, arithmetic first applies to the DataFrame's columns before applying across its rows. Therefore, the single scalar, series elements with indices that correspond to the columns, or the columns in the other related DataFrame will be matched with the columns in the DataFrame. A new column will be created, corresponding to the unmatched elements or columns, and filled with Nan if there are elements of either the series or either DataFrame that cannot find a mate.

### DataFrames and Vectorization

DataFrames can be vectorized as well. When given a DataFrame, many NumPy ufuncs, such as sqrt or square root, will function as intended; in fact, they may still return a DataFrame. However, this cannot be guaranteed, especially if a unique ufunc made using vectorize is being used. In such a case, they could return an ndarray instead. These techniques may function on DataFrames with common data types, but their universal applicability cannot be guaranteed.

### Using the DataFrame Function

It should come as no surprise that DataFrames offer methods for applying functions. You should be familiar with the two methods apply and applymap. apply accepts a function and, by default, applies it to each DataFrame column's associated series. What the function does determines what is produced. Instead of applying to columns (that is, across rows), we can adjust the axis argument of apply so that it applies to rows (that is, across columns). Unlike apply, applymap serves a different function. Applymap evaluates the pass function on each element of the DataFrame separately, whereas apply evaluates the given function on each column and must be ready to take a series.

We might use functions to obtain the desired amounts, but using DataFrames' built-in techniques is frequently more efficient and beneficial.

Let's look at some examples of how to use DataFrames. With a small difficulty, many of the tactics that worked with series will also work with DataFrames. So let's start by making a DataFrame, as shown below:

![](image_rsrc218.jpg)

Here, a DataFrame is subtracted from another DataFrame:

![](image_rsrc219.jpg)

Working with DataFrames can also be useful; for instance, we can take the mean of each column, as illustrated here:

![](image_rsrc21A.jpg)

The standard deviation for each column can also be found, as seen here:

![](image_rsrc21B.jpg)

The numbers in each column could be standardized as another helpful method. The fact that df.mean and df.std return series means that what we are truly doing is subtracting from and then dividing by a series, as seen in the example below:

![](image_rsrc21C.jpg)

Now let's examine some vectorization. The vectorized square root function from NumPy performs as expected on the DataFrame:

![](image_rsrc21D.jpg)

Do you recall the unique ufunctrunk? Although it won't provide us with a DataFrame, it will evaluate and return something that resembles one, as seen in the following example:

![](image_rsrc21E.jpg)

But if this is applied to a DataFrame with mixed data types, it will result in an error:

![](image_rsrc21F.jpg)

Because of this, you must exercise caution. Here, I'll demonstrate a method for avoiding the issue of mixed data types. You'll see that I'm utilizing a technique called select_dtypes that I've never before introduced. This will choose up columns that have a specific dtype. In this instance, I need columns of the dtype numeric.

![](image_rsrc21G.jpg)

The third column, which contains string data, is noticeably left out. As a result, everything works well when I take the square root except for the negative number:

![](image_rsrc21H.jpg)

Let's now see how the function is used. In this section, I'll define a function that calculates the geometric mean. Therefore, I start by defining a geometric mean function:

![](image_rsrc21J.jpg)

This function is applied to each column in the DataFrame:

![](image_rsrc21K.jpg)

The final technique I describe is applymap to explain how this function operates with a new lambda for a truncation function, this time truncating at 3:

![](image_rsrc21M.jpg)

We'll then discuss how to deal with missing data in DataFrames.

### Missing Data Handling in A Pandas Dataframe

We will examine how to deal with missing data in a pandas DataFrame in this section. We have several methods for finding missing data that are applicable to both series and DataFrames. For detection, we might utilize NumPy's isnan function as well as the isnull or notnull methods included with series and DataFrames. NaN detection may be helpful for specialized techniques to addressing missing data.

We'll examine strategies for handling missing information in this Notebook. First, as seen in the following screenshot, we create a DataFrame with missing data:

![](image_rsrc21N.jpg)

Although this is certainly not how missing information is encoded everywhere, in pandas, missing information is represented by NumPy's NaN. For instance, missing data in some surveys is represented with an illogical number value. Say, for example, that the woman has 999 children; this is patently untrue. This is an illustration of the use of a sentinel value to signal the absence of data.

But in this case, we'll only adhere to the pandas tradition of displaying missing data as NaN. We can also produce a series that contains missing data. The following image displays that series:

![](image_rsrc21P.jpg)

Let's examine different techniques for finding missing data. These techniques will either yield identical findings or ones that are wholly incompatible. NumPy's isnan function, for instance, can be used to return a DataFrame that is true when data is NaN or missing and false otherwise.

![](image_rsrc21R.jpg)

The isnull method does a similar task; however, it does so by using the DataFrames method rather than a NumPy function, as demonstrated in the example below:

![](image_rsrc21S.jpg)

Basically the reverse of the isnull function, the notnull function returns false when data is missing and true when it is present, as seen in the example below:

![](image_rsrc21T.jpg)

### Erasing Data That Isn't Present

The dropna for series and DataFrames might be helpful for making a copy of the object that eliminates the rows with blank data. It automatically deletes any missing data from rows, and when applied to a series, it also removes items with NaN values. Set the inplace argument to true if you want this to be completed on the spot.

We can set the how option to all if we simply want to eliminate rows that only have missing data and no other useful information. This method operates along rows by default, but we may change it to operate along columns by setting the access argument to 1.

Here is an illustration of what we just spoke about. Take this DataFrame, df, and remove any rows that have missing data:

![](image_rsrc21U.jpg)

The size of our DataFrame has been drastically reduced; there were only two rows with complete data. Similar work can be done with the series displayed as follows:

![](image_rsrc21V.jpg)

Sometimes, while calculating some measures, missing data is just ignored. When computing specific metrics like mean, sum, standard deviation, and so on, for instance, it is not at all troublesome to simply exclude missing information. Although it is possible to adjust parameters to control this behavior, maybe stated by a parameter like skipna, many pandas methods already do this by default. When we are attempting to fill in blanks with missing data, this strategy might be a suitable intermediate step. For instance, we might attempt to fill in a column of missing data with the mean of the remaining data.

## CHAPTER 6

### Completing Information Gaps

The fillna technique can be used to add missing data to a series or DataFrame. We provide fillna with an object that instructs the method on how to replace this data. The method by default generates a fresh DataFrame or series. A single value, a dict, a series, or a DataFrame can all be provided to fillna. If only one value is specified, it will be used to replace all entries that indicate missing data. For more complex replacement techniques, use a dict. Consider the values of the dict as indicating how to fill in the blanks in each column of the DataFrame, for example. If a series is used to complete a series with missing data, the previous series explains how to complete specific entries in the series with the missing data. Similar principles apply when a DataFrame is used to complete a DataFrame that is lacking information.

If a series is used to complete blank columns in a DataFrame, the series index should match the columns in the DataFrame and it provides values to finish those blank columns.

Let's examine a few methods for completing information gaps. By taking the mean of the remaining dataset, for instance, and using that value to fill in any gaps in that dataset's missing data, we can attempt to fill in the missing information. The following screenshot illustrates a very rudimentary method of filling in blanks with zeros:

![](image_rsrc21W.jpg)

The following method, which fills in missing data with its mean, is marginally preferable:

![](image_rsrc21X.jpg)

But take note that not everything might be the same. Compare the standard deviation of the original dataset to the standard deviation of the new dataset, as shown below, even though the mean of the new dataset with the missing data filled in has the same mean as the original dataset.

![](image_rsrc21Y.jpg)

This characteristic was not preserved as the standard deviation decreased. So, in order to fill in the gaps, we might wish to take a different route.

The same mean and standard deviation as the original data can be generated at random to test this, perhaps. Here, we see an approach that is similar to bootstrapping in statistics, where qualities of an existing dataset are emulated in simulated datasets by resampling from it. We start by creating a fresh dataset, which includes both the index of the missing data and a series that randomly selects values from the original series, as seen below:

![](image_rsrc21Z.jpg)

The missing data from the original series is then filled in using this series:

![](image_rsrc220.jpg)

The series used to fill in the blanks for the missing data corresponds to entries 5 and 7\. Let's now determine the means as follows:

![](image_rsrc221.jpg)

Both the mean and the standard deviation are different, although they are not quite as drastically different from the original means and standard deviation as they were previously, at least not for the standard deviation. This cannot, of course, be ensured with random numbers unless very large sample sizes are used.

Let's examine adding missing data to a DataFrame. Here is an illustration of the DataFrame we previously utilized, where we substitute 0 for missing data:

![](image_rsrc222.jpg)

Naturally, you would believe that the number 0 is problematic, therefore let's consider whether or if the column means could be used to fill in any gaps in the data. The order to achieve this can sound something like this:

![](image_rsrc223.jpg)

But take note of something: since we started using this method to fill in the missing data, all of the standard deviations have decreased from what they were.

![](image_rsrc224.jpg)

The bootstrapping technique that we previously used will be used again. We will use a dictionary or dict to fill in the blanks. Every column in the DataFrame that lacks data will have a series created for it, and these series will be comparable to the ones we previously generated:

![](image_rsrc225.jpg)

The information in this dictionary is then used to complete the gaps:

![](image_rsrc226.jpg)

Take note of how the means and standard deviations relate to one another:

![](image_rsrc227.jpg)

### Summary

This chapter examined vectorization, DataFrame function applications, and arithmetic operations with pandas DataFrames. Additionally, we learnt how to deal with missing data in a pandas DataFrame by erasing or adding missing data. We will examine sorting, ranking, and other typical activities in data analysis projects in the next page.

### Planning, Managing, and Indexing

Let's now have a quick look at pandas methods for sorting data. We'll examine sorting and ranking in this chapter. Sorting involves placing data in different orders, whereas ranking is determining the order that data would be in after being sorted. We'll look at how to do this with pandas. We'll also talk about pandas' hierarchical indexing and charting capabilities.

### Sorting by index

We must consider what exactly we are sorting while discussing the concept of sorting. There are columns, rows, their indices, and the information they hold. First, let's examine index sorting. To arrange the rows in a DataFrame so that the row indices are sequential, we can use the sort_index method. By setting the access option of sort_index to 1, we can additionally sort the columns. By setting the ascending value of the sort_index value to false, we may alter the nature of sorting, which by default is done in ascending order, with later rows having bigger values than earlier rows. This uses descending order to sort. This is not done in place by default; to enable it, change the in place option of sort_index to true.

Although I have focused on sorting for DataFrames, sorting a series accomplishes the same thing. Here's an illustration. We build a DataFrame containing values to sort after importing NumPy and pandas, as shown in the following screenshot:

![](image_rsrc228.jpg)

Let's sort the index, keeping in mind that this is not done immediately:

![](image_rsrc229.jpg)

This time, let's sort the columns in reverse order by setting ascending=False, making the first column CCC and the last column AAA, as shown below:

![](image_rsrc22A.jpg)

### Using Values to Order

Use the sort_values method if you want to order the rows in a DataFrame or the components in a series. You would use sort_values for a series and end the day there. However, you would need to set the by parameter for a DataFrame. You can set the by parameter to a string that specifies the column you wish to sort by or to a list of strings that specify column names. When ties arise, sorting will then be done in accordance with the second column, and so on, starting with the first column in this list.

So let's put some of these sorting methods into practice. The DataFrame values are sorted using the column AAA, as seen in the following screenshot:

![](image_rsrc22B.jpg)

Although not much can be said about the other columns, notice that all the entries in column AAA are now in the correct sequence. But using the following command, we can sort by BBB and break ties by CCC. This is the outcome:

![](image_rsrc22C.jpg)

Ranking shows us how the components would seem if they were organized. To determine the order of the elements in a series or DataFrame, we can use the rank method. Ranking is done by default in descending order; to modify this, set the ascending parameter to false. Up until ties, ranking is clear-cut. You'll need a method to determine the rank in such a situation. The average, min, max, and first approaches are the four ways to handle ties. First uses the order in the series to break ties so that they never arise. Average delivers the average rank, min gives the lowest rank possible, max gives the greatest rank possible. Each column in a DataFrame is ranked separately when the function is run on it, and the output is a DataFrame with ranks. Let's check out this rating in action now. When we request the rank of the entries in df, the actual outcome is as follows:

![](image_rsrc22D.jpg)

You'll notice that the rank is displayed for each element in this DataFrame. Now, take note that there were some knots in this situation, particularly for entries e and g for column CCC. We broke the tie using average, which is the default, but if we'd preferred, we could have changed this to max, as shown below:

![](image_rsrc22E.jpg)

Therefore, both of these receive the fifth spot. We will now discuss hierarchical indexing.

### Indexing in a Hierarchy

Although we have gone a long way, we are not yet finished. We must discuss hierarchical indexing. Hierarchical indices are discussed in this section along with their uses, benefits, and methods of production.

Hierarchical indices: What are they? Although they exist in pandas as MultiIndex class objects and add extra structure to an index, they are still able to be used as a part of a series or DataFrame as an index. In the case of a hierarchical index, rows in a DataFrame or items in a series are viewed as being uniquely recognized by combinations of two or more indices. These indices are arranged in a hierarchy, and choosing one index will pick all components at that level. We can take a more theoretical route and assert that the presence of a MultiIndex enhances the table's dimensionality. It behaves more like a cube, or at least it might, rather than a square on which data is present.

When we need more structure on the index without treating that structure as a new column, a hierarchical index is employed. One method of making a

MultiIndex will make use of the MultiIndex object's initialization method in pandas. When constructing a pandas series or DataFrame, we may also implicitly create a MultiIndex by supplying a list of lists to the index argument, each of which has the same length as the series. Either approach is appropriate, but the first requires that we attach an index object to the series or DataFrame we are constructing, whereas the second creates both the series and the MultiIndex at the same time.

Make some hierarchical indices now. We directly create a MultiIndex using the MultiIndex object after importing pandas and NumPy. Now that this notation might be a little challenging to read, let's make this index and describe what just happened:

![](image_rsrc22F.jpg)

Here, we assign the index's levels, or potential values,

MultiIndex is capable. Thus, we have a and b for the first level, alpha and beta for the second level, and 1 and 2 for the third level. Then, we designate which of these levels is occupied for each row of this MultiIndex. Therefore, each zero in the first list represents the value a, and each one in the second list represents the value b. The second list then contains zeros for alpha and ones for beta. We have zeros for one and ones for two in the third list. After applying midx on the series' index, you are left with this object.

Another technique to establish a MultiIndex is during the actual creation of the desired series. The index parameter in this case has received numerous lists, each of which is a component of a MulitIndex.

The first line of the MultiIndex will correspond to the first level, the second to the second level, and the third to the third level. It's fairly similar to what we did in the prior situation, but we just enter the values that we are interested in rather than explicitly setting the levels and then specifying which of the levels are for each value of the series:

![](image_rsrc22G.jpg)

Take note that these result in the same outcomes.

### Using A Hierarchical Index to Cut Up A Series

Series of the hierarchical index resemble NumPy multidimensional arrays when it comes to slicing. Using the square bracket accessor, for instance, requires us to slice each level of the hierarchical index as if it were a new index for a different dimension of a high-dimensional object. This applies to both series and the loc technique, but not to DataFrames; we'll discuss what to do with them later. When using loc, all of the customary indices-slicing techniques still function, but it's simpler to obtain numerous results for a slicing operation.

So let's examine how the MultiIndex slices a series. Slice the first level first, choosing only those elements where the first level is b; the outcome is as follows:

![](image_rsrc22H.jpg)

The outcome is as follows when we further refine it to b and alpha. It will be the first episode of the series, as seen in the screenshot above:

![](image_rsrc22J.jpg)

If we wish to choose one specific component from this sequence, we must proceed three levels deep, as follows:

![](image_rsrc22K.jpg)

The effect of inserting a colon in the middle to indicate that we don't care whether we have alpha or beta is as follows if we want to choose every element of the series so that the first level is a and the last level is 1:

![](image_rsrc22M.jpg)

We may still use the loc approach for indexing when a DataFrame has a hierarchical index, but it is more difficult than it is for series. After all, because we have a second dimension, columns, we are unable to divide the levels of the index by commas. As a result, we use tuples to supply the objects that specify how to slice one of the dimensions of the DataFrame. The tuple's elements can each be numbers, strings, or lists of the requested elements.

When working with tuples, we can't really use the colon notation; instead, we must rely on slicers. Here, we explore how to mimic some of the slicing notation that slicers frequently employ. To perform the slicing actions, we desire, we can pass these slicers on to the tuple members utilized for slicing. We still need to include a colon in the columns' position in loc if we want to select all of them. Naturally, we may substitute a more precise way of slicing, such a list or a single element, for the slicers. I never discussed what would occur if columns had a hierarchical index, though. Because columns are merely an index on a different axis, the lessons are essentially the same.

Let's now examine how to manage a hierarchical index that is tied to a DataFrame. Making a DataFrame with a hierarchical index comes first. Then, we choose all rows where this index's initial level is b. The outcome, which is not too shocking, is as follows:

![](image_rsrc22N.jpg)

We next repeat the process of b and alpha narrowing, but this time we must utilize a tuple to make sure that alpha is not mistaken for a column that we are interested in, as demonstrated in the following example:

![](image_rsrc22P.jpg)

Then we even more specify, like follows:

![](image_rsrc22R.jpg)

Now let's attempt to repeat part of what we did previously, but keep in mind that we can no longer use the colon notation here; instead, we must use slicers. Therefore, the slicing call we will use here is the same as the one we used in srs.loc['b', 'alpha', 1]. Slice(None) simply indicates to choose all items in the second level, as in:

![](image_rsrc22S.jpg)

If we want to select all columns, we must add a colon to the columns position; otherwise, an error will be raised. Here, we're going to choose from the very beginning up to b, which is practically the same as using:'b'. This is what happened:

![](image_rsrc22T.jpg)

Finally, we choose everything in the first and second levels, but we only want to focus on the third level, as can be seen in the following example:

![](image_rsrc22U.jpg)

Also, since this is a whole distinct operation, you'll notice that we've been passing indexing calls to the columns as well. Next, we'll use charting techniques offered by pandas.

### Using Pandas to Plot

We will go over the charting options offered by DataFrames and Pandas series in this part. You'll learn how to swiftly and simply design a variety of practical plots. Pandas has not yet developed wholly original plotting capabilities. Instead, plots built with pandas objects and pandas methods are merely wrappers for more complicated calls to the Matplotlib plotting library. Although alternative charting systems are vying to supersede it, this is a well-known library in the scientific Python community and one of the original and arguably the most widely used plotting systems.

It was initially modeled after the charting system included with MATLAB, but it has now evolved into its own creature that isn't always the most user-friendly. In this course, we will merely scratch the surface of charting with Matplotlib's extensive features. Even while visualization is an essential component of data analysis, from initial exploration to presenting conclusions, this section is the degree to which we address visualization with Python beyond specific situations. To find out more about visualization, I suggest exploring elsewhere for information. For instance, Packt offers specialized video training on this subject.

Anyway, Matplotlib needs to be installed and accessible in order for us to be able to plot utilizing pandas techniques. I would advise doing the pylab magic if you're working in a Jupyter Notebook, the Jupyter QtConsole, or another IPython-based environment.

### Plotting Techniques

The primary DataFrames, Series, and Pandas objects all include a plotting function called simply plot. It can quickly produce plots like line plots, scatter plots, bar charts, kernel density estimation plots (used to see how the data is shaped), and so on. There are numerous possible plots. By supplying the kind option in plot to a string that specifies the plot we want, we may choose which one we get. This frequently results in a plot with generally wise default parameters. By including more options in the plot method, which are subsequently sent to Matplotlib, we can have more control over the result. As a result, we have control over things like labeling, plot style, x and y boundaries, opacity, and other specifics.

There are more techniques for developing various plots; for instance, a technique called hist is used in television shows to create histograms.

I'm going to give examples of some plots in this Notebook. The first thing I'll do is load pandas, and then I'll use the Matplotlib magic with the inline argument from PyLab so that we can see plots as soon as they are made:

![](image_rsrc22V.jpg)

We now construct a DataFrame containing three random walks, a procedure that is researched and applied in probability theory. The following example demonstrates how to create standard normal random variables and add them cumulatively to construct a random walk:

![](image_rsrc22W.jpg)

Only the top five rows are visible using the head technique. This is a useful method for understanding the dataset's structure. So, how do these plots appear? So let's depict them by making a line plot, as seen below:

![](image_rsrc22X.jpg)

These up-and-down movements are purely arbitrary. Observe how the plot method created a key, a caption, and colored the various lines according to the columns of the DataFrame that we are charting from. Let's have a look at how this series' plot would be represented:

![](image_rsrc22Y.jpg)

Although it's a little less sophisticated, you may still make these storylines using series.

To ensure that the scale of the plot from the series is the same as the size of the plot for the DataFrame, let's define the parameter ylim as follows:

![](image_rsrc22Z.jpg)

Let's now examine a few alternative graphs. Let's examine the histogram of the numbers in this series in the following screenshot:

![](image_rsrc230.jpg)

Finding out the form of a dataset can be done with the use of a histogram. Here, we observe an almost bell-curve-like shape that is generally symmetrical.

The plot method can also be used to generate a histogram, as shown below:

![](image_rsrc231.jpg)

In essence, a kernel density estimator is a smooth histogram. A histogram allows you to define bins and count the number of observations in your collection that fit into each bin. The plot is made using a different method by the kernel density estimator, but the result is a smooth curve, as illustrated in the following example:

![](image_rsrc232.jpg)

Let's examine some further stories. As an illustration, we design box charts for the DataFrame:

![](image_rsrc233.jpg)

We may also make scatter plots; to do this, we must indicate which column represents the x values and which column represents the y values:

![](image_rsrc234.jpg)

There are numerous data points in this. Another strategy is to use a hex-bin plot, which you can conceive of as a 2D histogram. This method counts the observations that fit into particular hexagonal bins on the actual plane, as seen in the example below:

![](image_rsrc235.jpg)

Now that we have determined that this hex plot is not very useful, let's change the grid size to 25:

![](image_rsrc236.jpg)

Now that we have a plot, we can see where the data tends to cluster and it is much more fascinating. Let's calculate each column's standard deviation in the graphic as follows:

![](image_rsrc237.jpg)

Finally, let's put these standard deviations on a bar chart as shown below:

![](image_rsrc238.jpg)

Let's now examine a little more sophisticated tool called a scatter plot matrix, which can be helpful for displaying numerous associations in a dataset:

![](image_rsrc239.jpg)

There are a ton more plots you can make; I strongly encourage you to investigate plotting methods for both Matplotlib and pandas in addition to those for pandas.

### Thank you…

### Keep Learning

### Other Books You must Read

![](image_rsrc23A.jpg)   ![C:\Users\Y\Desktop\Expertnaire\Amazon KDP\COVER IMAGES\HOW TO INSTALL.jpg](image_rsrc23B.jpg)   ![C:\Users\Y\Desktop\Expertnaire\Amazon KDP\COVER IMAGES\interview questions.jpg](image_rsrc23C.jpg)

![C:\Users\Y\Desktop\Expertnaire\Amazon KDP\COVER IMAGES\strecth.jpg](image_rsrc23D.jpg)  ![C:\Users\Y\Desktop\Expertnaire\Amazon KDP\COVER IMAGES\Add a heading.jpg](image_rsrc23E.jpg)  ![C:\Users\Y\Desktop\Expertnaire\Amazon KDP\COVER IMAGES\THE BENEFITS OF USING ARTIFICIAL INTELLIGENCE TRANSCRIPTION FOR BUSINESSES.jpg](image_rsrc23F.jpg)

## Learning has no limit