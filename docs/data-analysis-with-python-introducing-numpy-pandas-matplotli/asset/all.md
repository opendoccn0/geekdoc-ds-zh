![](images/cover.jpg)

![image](images/cover.jpg)

# Data
Analysis with
Python

![](images/line.jpg)

# *Introducing NumPy, Pandas, Matplotlib, and
Essential Elements of Python Programming*

![](images/line.jpg)

# Rituraj Dixit

![](images/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

Copyright © 2023 BPB Online

*All rights reserved.* No part of this book may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, without the prior written permission of the publisher, except in the case of brief quotations embedded in critical articles or reviews.

Every effort has been made in the preparation of this book to ensure the accuracy of the information presented. However, the information contained in this book is sold without warranty, either express or implied. Neither the author, nor BPB Online or its dealers and distributors, will be held liable for any damages caused or alleged to have been caused directly or indirectly by this book.

BPB Online has endeavored to provide trademark information about all of the companies and products mentioned in this book by the appropriate use of capitals. However, BPB Online cannot guarantee the accuracy of this information.

**Group Product Manager:** Marianne Conor

**Publishing Product Manager:** Eva Brawn

**Senior Editor:** Connell

**Content Development Editor:** Melissa Monroe

**Technical Editor:** Anne Stokes

**Copy Editor:** Joe Austin

**Language Support Editor:** Justin Baldwin

**Project Coordinator:** Tyler Horan

**Proofreader:** Khloe Styles

**Indexer:** V. Krishnamurthy

**Production Designer:** Malcolm D'Souza

**Marketing Coordinator:** Kristen Kramer

**First published:** 2023

Published by BPB Online

WeWork, 119 Marylebone Road

London NW1 5PU

**UK | UAE | INDIA | SINGAPORE**

ISBN 978-93-55510-655

**[www.bpbonline.com](http://www.bpbonline.com)**

# Dedicated to

*My beloved Parents:*

***Mrs. Indra Dixit***

***Mr. Sudesh Kumar Dixit***

*&*

*My fiancée **Sachi** and my **sisters***

# About the Author

**Rituraj Dixit** is a seasoned software engineer who has been actively involved with developing solutions and architecting in the ETL, DWH, Big Data, Data on Cloud, and Data Science space for over a decade. He has worked with global clients and successfully delivered projects involving cutting-edge technologies such as Big Data, Data Science, Machine Learning, AI, and others.

He is passionate about sharing his experience and knowledge and has trained newcomers and professionals across the globe. Currently, he is Associated as a Technical Lead with Cognizant Technology Solutions, Singapore.

# About the Reviewer

**Vikash Chandra** is a data scientist and software developer having industry experience in executing and implementing projects in the area of predictive analytics and machine learning across domains. Experienced in handling and tweeting large volumes of structured and unstructured data. He enjoys teaching Python and Data Science, leveraging Python's power & awesomeness in projects at scale.

**Specialties:** Predictive modeling, Forecasting, Machine learning, Artificial Intelligence, Deep Learning, Data mining, Business Analytics, Text Mining, NLP, Statistics, SAS, R, Python, TensorFlow.

# Acknowledgement

I want to thank a few people for their ongoing support during the writing of this book. First and foremost, I'd like to thank my parents for constantly encouraging me to write the book — I could never have finished it without their support.

I am grateful to the course and the companies which supported me throughout the learning process. Thank you for all the direct or indirect support provided.

A special thanks go out to Team at BPB Publications for being so accommodating in providing the time I needed to finish the book and for letting me publish it.

# Preface

Data is the fuel in the current information age. Data analysis is quickly becoming a popular topic due to the rapid growth and collection of data. To comprehend data insights and uncover hidden patterns, we require a data analyst who can collect, understand, and analyze data that helps make data-driven decisions.

This book is the first step in learning data analysis for students. This book lays the groundwork for an absolute beginner in the field of Python Data Analysis. Because Python is the language of choice for data analysts and data scientists, this book covers the essential Python tools for data analysis. For each topic, there are various hands-on examples in this book. This book's content covers the fundamentals of core Python programming, as well as Python's widely used data analysis libraries such as Pandas and NumPy, and the data visualization library matplotlib. It also includes the fundamental concepts and process flow of Data Analysis, as well as a real-time use case to give you an idea of how to solve real-time Data analysis problems.

This book is divided into **12 chapters**. They will cover Python basics, Data Analysis, and Python Libraries for Data Analysis. Following are the details of the chapter's content.

**[Chapter 1](#c01.xhtml)** covers the introduction to Python; in this chapter, we will get information about the history of Python and its evaluation. Also, learn Python's various features and versions 1\. x, 2\. x, and 3\. x. We discussed the real-time use cases of Python.

**[Chapter 2](#c02.xhtml)** covers the installation of Python and other Data Analysis Libraries in order to set up a Data Analysis environment.

**[Chapter 3](#c03.xhtml)** starts with the Python programming building blocks such as Variable in Python, Operators, Number, String, Boolean data types, Lists, Tuples, Sets, and Dictionaries. All the programing concepts have been explained with hands-on examples.

**[Chapter 4](#c04.xhtml)** will explore another essential programming construct, how to write conditional statements in Python. In this chapter, we will learn how to write the conditional instructions in Python using if…else, elif, and nested if. All the programing concepts have been explained with hands-on examples.

**[Chapter 5](#c05.xhtml)** covers the concepts of loops in Python. This chapter has a good explanation with appropriate hands-on examples for the while loop, for loop, and nested loops.

**[Chapter 6](#c06.xhtml)** will have content about the functions and modules in Python. It explained how to write the functions in Python and how to use them. Also, this chapter has information about the Python modules and other essential concepts of functional programming like lambda function, map(), reduce(), and filter() functions.

**[Chapter 7](#c07.xhtml)** will cover how to work with file I/O in Python. How to read and write on the external files with various modes and to save the data on file. All concepts have been explained with hands-on examples.

**[Chapter 8](#c08.xhtml)** covers the Introduction to Data Analysis fundamental concepts. This chapter discusses the data analysis concepts, why we need that, and the steps involved in performing a data analysis task. This chapter covers all the basic foundations we need to understand the real-time data analysis problem and the steps to solve the data analysis problem.

**[Chapter 9](#c09.xhtml)** covers the introduction to Pandas Library, a famous and vastly used Data Analysis Library. This chapter has a detailed explanation of features and methods provided by this Library with rich hands-on examples.

**[Chapter 10](#c10.xhtml)** covers the introduction to NumPy Library, a famous and vastly used Numerical Data Analysis Library. This chapter has a detailed explanation of features and methods provided by this Library with rich hands-on examples.

**[Chapter 11](#c11.xhtml)** covers the introduction to Matplotlib Library, a famous and vastly used Data Visualization Library. Data Visualization is a significant part of the Data Analysis process; it is always important to present the Data Analysis results or summaries with an appropriate visual graph or plot. This chapter has a detailed explanation of features and methods provided by this Library with rich hands-on examples of various types of graph plots.

**[Chapter 12](#c12.xhtml)** includes a data analysis use case with a given data set. This chapter has explained one data analysis problem statement and performed an end-to-end data analysis task with a step-by-step explanation to answer the questions mentioned in the problem statement so that learners can clearly understand how to analyze data in real-time.

# Coloured Images

Please follow the link to download the
***Coloured Images*** of the book:

# [https://rebrand.ly/1xbft5b](https://rebrand.ly/1xbft5b)

We have code bundles from our rich catalogue of books and videos available at **[https://github.com/bpbpublications](https://github.com/bpbpublications)**. Check them out!

# Errata

We take immense pride in our work at BPB Publications and follow best practices to ensure the accuracy of our content to provide with an indulging reading experience to our subscribers. Our readers are our mirrors, and we use their inputs to reflect and improve upon human errors, if any, that may have occurred during the publishing processes involved. To let us maintain the quality and help us reach out to any readers who might be having difficulties due to any unforeseen errors, please write to us at :

**[errata@bpbonline.com](mailto:errata@bpbonline.com)**

Your support, suggestions and feedbacks are highly appreciated by the BPB Publications’ Family.

Did you know that BPB offers eBook versions of every book published, with PDF and ePub files available? You can upgrade to the eBook version at **[www.bpbonline.com](http://www.bpbonline.com)** and as a print book customer, you are entitled to a discount on the eBook copy. Get in touch with us at: **[business@bpbonline.com](mailto:business@bpbonline.com)** for more details.

At **[www.bpbonline.com](http://www.bpbonline.com)**, you can also read a collection of free technical articles, sign up for a range of free newsletters, and receive exclusive discounts and offers on BPB books and eBooks.

# Piracy

If you come across any illegal copies of our works in any form on the internet, we would be grateful if you would provide us with the location address or website name. Please contact us at [**business@bpbonline.com**](mailto:business@bpbonline.com) with a link to the material.

# If you are interested in becoming an author

If there is a topic that you have expertise in, and you are interested in either writing or contributing to a book, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/) We have worked with thousands of developers and tech professionals, just like you, to help them share their insights with the global tech community. You can make a general application, apply for a specific hot topic that we are recruiting an author for, or submit your own idea.

# Reviews

Please leave a review. Once you have read and used this book, why not leave a review on the site that you purchased it from? Potential readers can then see and use your unbiased opinion to make purchase decisions. We at BPB can understand what you think about our products, and our authors can see your feedback on their book. Thank you!

For more information about BPB, please visit [**www.bpbonline.com**.](http://www.bpbonline.com/)

# [CHAPTER 1](#toc.xhtml_c01)

# [Introducing Python](#toc.xhtml_c01)

These days Python is getting more attention among developers, especially from data scientists, data analysts, and AI/ML practitioners. In this chapter, we will discuss the history, evaluation, and features of Python, due to which it is one of the most popular programming languages today.

According to the latest **TIOBE Programming Community Index** (**[https://www.tiobe.com/tiobe-index/](https://www.tiobe.com/tiobe-index/)**), Python is ranked first among the most popular programming languages of 2022.

# [Structure](#toc.xhtml_s1a)

In this chapter, we will discuss the following topics:

*   A brief history of Python
*   Different versions of Python
*   Features of Python
*   Use cases of Python

# [Objectives](#toc.xhtml_s2a)

After studying this chapter, you should be able to:

*   get information about the creator of Python
*   get information about the evaluation of Python
*   discuss the feature and use cases of Python

# [A brief history of Python](#toc.xhtml_s3a)

Python is a general-purpose and high-level programming language; it supports the programming’s procedural, object-oriented, and functional paradigms.

Python was conceived by *Guido van Rossum* in the late 1980s at **Centrum Wiskunde & Informatica** (**CWI**) in Nederland as a successor of the ABC language. Python was initially released in 1991.

Python was named after the BBC TV show *Monty Python’s Flying Circus,* as Guido liked this show very much.

# [Versions of Python](#toc.xhtml_s4a)

Python version 1.0 was released in 1994; in 2000, it introduced Python 2.0, and Python 3.0 (also called “Python 3000” or “Py3K”) was released in 2008\. Most of the projects in the industry now use Python 3.x. For this book, we are using Python 3.8:

| **Python Version** | **Release Date** |
| **0.9** | 2/20/1991 |
| **1** | 1/26/1994 |
| **1.1** | 10/11/1994 |
| **1.2** | 4/13/1995 |
| **1.3** | 10/13/1995 |
| **1.4** | 10/25/1996 |
| **1.5** | 1/3/1998 |
| **1.6** | 9/5/2000 |
| **2** | 10/16/2000 |
| **2.1** | 4/15/2001 |
| **2.2** | 12/21/2001 |
| **2.3** | 6/29/2003 |
| **2.4** | 11/30/2004 |
| **2.5** | 9/19/2006 |
| **2.6** | 10/1/2008 |
| **2.7** | 7/3/2010 |
| **3** | 12/3/2008 |
| **3.1** | 6/27/2009 |
| **3.2** | 2/20/2011 |
| **3.3** | 9/29/2012 |
| **3.4** | 3/16/2014 |
| **3.5** | 9/13/2015 |
| **3.6** | 12/23/2016 |
| **3.7** | 6/27/2018 |
| **3.8** | 10/14/2019 |
| **3.9** | 10/5/2020 |
| **3.10** | 10/4/2021 |

**Table 1.1:** Different versions of Python (Source: [https://en.wikipedia.org](https://en.wikipedia.org))

**Note: Official support for Python 2 ended in Jan 2020.**

# [Features of Python](#toc.xhtml_s5a)

Here, we will see the various properties/features of Python, which make Python more popular among all other programming languages.

# [General purpose](#toc.xhtml_s6a)

A programming language, which can develop the various applications of domains, not restrict within the specific use of the area, is known as the general-purpose programming language. Python is a general-purpose programming language as we can develop web applications, desktop applications, scientific applications, data analytics, AI/ML applications, and many more applications of various domains.

# [Interpreted](#toc.xhtml_s7a)

Python is an interpreted programming language, which means it executes the code line by line.

# [High level](#toc.xhtml_s8a)

Python is a high-level programming language like C, C++, and Java. A high-level programming language is more readable and easier to understand for humans as it abstracts to machine languages, which is close to the machine, less human-readable.

# [Multiparadigm](#toc.xhtml_s9a)

Python programming language supports multiple programming paradigms; this made Python more powerful and flexible in developing the solution for complex problems. Python supports procedural programming, but it has object-oriented programming, functional programming, and aspect-oriented programming features.

# [Open source](#toc.xhtml_s10a)

Python is open source and has excellent developer community support. It has a rich list of standard libraries developed by the Python community, which supports rapid development.

# [Portable](#toc.xhtml_s11a)

Python is a portable programming language; Portable means we can execute the same code on multiple platforms without making any code changes. If we write any code in the mac machine and want to run it on the Windows computer, we can execute it without making any code change.

# [Extensible](#toc.xhtml_s12a)

Python provides the interface to extend the Python code with other programming languages like C, C++, and so on. In Python, various libraries and modules are built using C and C++.

# [Embeddable/Integrated](#toc.xhtml_s13a)

Unlike the extensible, embeddable means, we can call Python code from other programming languages, which means we can easily integrate Python with other programming languages.

# [Interactive](#toc.xhtml_s14a)

Interactive Python Shell mode provides the **Read, Eval Print, and Loop** (**REPL**) feature, which gives instant interactive feedback to the user. It is one of the features that offers Python more popularity among data analysts and data scientists.

The steps in the REPL process are as follows:

*   **Read**: takes user input.
*   **Eval**: evaluates the input.
*   **Print**: exposes the output to the user.
*   **Loop**: repeat.

Due to this REPL feature, prototyping in Python is easier than other programming languages like C, C++, and Java.

# [Dynamically typed](#toc.xhtml_s15a)

Python is a dynamically typed programming language, unlike C, C++, and Java. Programming languages for which type checking occurred at run-time are known as dynamically typed.

**Garbage collected**: Python automatically takes care of the allocation and deallocation of memory. The programmer doesn’t need to allocate or deallocate memory in Python as it does in C and C++.

# [Python use cases](#toc.xhtml_s16a)

Python is one of the fastest evolving and most popular programming languages today. Python is used from automation of day-to-day manual works to AI implementations. In this section of the chapter, we discuss how Python is used to solve our business problems and the applications of Python.

# [Automation](#toc.xhtml_s17a)

For automation, Python is widely used to write automation scripts, utilities, and tools. For example, in automation testing, various Python frameworks are used by the developers.

# [Web scraping](#toc.xhtml_s18a)

Collecting a large amount of data or information from the web pages is a tedious and manual task, but Python has various efficient libraries like Beautiful Soup, Scrapy, and so on, for web scraping

# [Healthcare](#toc.xhtml_s19a)

Advanced Machine Learning solutions are used in medical diagnostics systems and disease prognosis predictions. Developed system is capable of disease diagnosis by analyzing MRI and CT scan images.

# [Finance and banking](#toc.xhtml_s20a)

Finance and banking fields are widely using Python in analyzing and visualizing finance datasets. Applications for risk management and fraud detection is developed using Python and then used by many Banking organizations.

**Weather forecasting**: We can forecast or predict the weather conditions by analyzing the weather sensor data and applying machine learning.

# [Data analytics](#toc.xhtml_s21a)

Data analytics is one of the most famous use cases of Python, and we have many powerful tools and libraries in Python for data analysis and data interpretation, using the various visualizations methods. *Pandas*, *NumPy*, *Matplotlib*, seaborn many more libraries are available for data analytics and data visualization. We can analyze the multi nature of data using Python and can explore new insights. We will focus on this use case in this book.

# [AI/ML](#toc.xhtml_s22a)

Artificial Intelligence and Machine Learning give more popularity to Python; Python is one of the best suited programming languages for AI and ML. There are many libraries like *SciPy*, *Scikit*-*learn*, *PyTorch*, *TensorFlow*, *Keras*, and so on, available in Python for AI and ML.

# [Conclusion](#toc.xhtml_s23a)

In this chapter, we have learned that Python is an open-source, high-level, interpreted programming language, which supports the programming’s procedural, object-oriented, and functional paradigms. It is used to develop various applications (Scripting, Web application, desktop GUI applications, Command Line utilities, and tools). We get information on how the Python programming language gets developed and evolved over years and years.

After completing this chapter, you can clearly understand the programming language’s nature and where we can use this.

In the next chapter, we will learn how to set up and configure Python and its developmental environment to learn Python and data analysis.

# [Questions](#toc.xhtml_s24a)

1.  What is Python, and why is it so popular?
2.  Who has developed the Python programming language?
3.  Does Python support Object Oriented programming?
4.  List some use cases where we can use Python programming
5.  What are the different ways to run the Python program?
6.  What are the features of Python programming?

# [Points to remember](#toc.xhtml_s25a)

*   Guido van Rossum developed Python, and in 1991 it was released publicly.
*   Python is a high level, interpreted, dynamically typed programming language.
*   Python is a multiparadigm programming language.
*   Due to interactive REPEL, future prototyping is easy with Python.
*   Python is easy to learn but takes time to master.

# [CHAPTER 2](#toc.xhtml_c02)

# [Environment Setup for Development](#toc.xhtml_c02)

This chapter will demonstrate step by step how to install the Anaconda package manager and Jupyter Notebook for Python development on Windows machine for a data science project.

Like any other programming language, we need the Python software for installation; also, we need to install many other libraries specific to the task. For data analysis and data science, the project Anaconda is quite popular, as it is easy to install and use.

Anaconda is a robust package manager that has many pre-installed open-source essential packages (*Pandas*, *NumPy*, *Matplotlib*, and so on). We will use Python Version 3.8 and Jupyter Notebook throughout this book.

# [Structure](#toc.xhtml_s26a)

In this chapter, we will discuss the following topics:

*   Environment setup for Python development
*   Installing Anaconda
*   Setting up Jupyter IPython Notebook
*   Testing the environment

# [Objectives](#toc.xhtml_s27a)

After studying this chapter, you should be able to:

*   Set up Python development environment on the local machine
*   Work with Jupyter Notebook
*   Execute Python code to test the installation

# [Downloading and installing the Anaconda package](#toc.xhtml_s28a)

Here, we have the Anaconda installation steps on the Microsoft Windows 10 machine.

**Step 1**: Go to the **[https://www.anaconda.com/distribution/#download-section](https://www.anaconda.com/distribution/#download-section)**, you will get the screen as shown below, and click on the **`Download`** button.

![](images/Figure-2.1.jpg)

**Figure 2.1:** Anaconda download page

**Step 2:** Once you click on the download page, it will start downloading the installation exe file (**Anaconda3-2021.05-Windows-x86_64.exe**).

![](images/Figure-2.2.jpg)

**Figure 2.2:** Anaconda downloading in progress

In the screenshot above, you can see the download start for the Anaconda exe.

**Step 3:** Once the download is completed, right-click on the installation file (**Anaconda3-2021.05-Windows-x86_64.exe**) and select **`Run as Administrator`**.

![](images/Figure-2.3.jpg)

**Figure 2.3:** Running the exe to install the Anaconda

**Step 4:** Click on the **`Next`** button, as shown in following screenshot:

![](images/Figure-2.4.jpg)

**Figure 2.4:** Anaconda installation – Welcome screen

**Step 5:** Click on the **`I Agree`** button after reading the **`License Agreement`**.

![](images/Figure-2.5.jpg)

**Figure 2.5:** Anaconda installation – License Agreement screen

**Step 6:** Click on the **`Next`** button after choosing the **`Just me`**/**`All users`** radio button, as shown below. In this case, it is **`All Users`**.

![](images/Figure-2.6.jpg)

**Figure 2.6:** Anaconda installation – Installation type screen

**Step 7:** Now, specify the installation folder path and click on the **`Next`** button.

![](images/Figure-2.7.jpg)

**Figure 2.7:** Anaconda installation – choose installation location screen

**Step 8:** Now, check both the checkboxes and click on the **`Install`** button.

![](images/Figure-2.8.jpg)

**Figure 2.8:** Anaconda installation – advanced options screen

**Step 9:** After clicking the **`Install`** button, it will start installing. You will get the following screens; wait until installation is complete:

![](images/Figure-2.9.jpg)

**Figure 2.9:** Anaconda installation – installation in progress screen

![](images/Figure-2.10.jpg)

**Figure 2.10:** Anaconda installation – installation in progress with detailed information screen

**Step 10:** Once it is complete, click on the **`Next`** button.

![](images/Figure-2.11.jpg)

**Figure 2.11:** Anaconda installation – installation complete screen

![](images/Figure-2.12.jpg)

**Figure 2.12:** Anaconda installation – Anaconda setup screen

**Step 11:** Click on the **`Finish`** button on the new screen. Now, Anaconda is installed successfully.

![](images/Figure-2.13.jpg)

**Figure 2.13:** Anaconda installation – Installation finish screen

Once you click on the **`Finish`** button, it will open up a web page on the browser for more information related to the Anaconda product, which you can ignore. At this stage, we have completed our Anaconda installation. Now, time to test our installation and understand the Python and anaconda development environment.

# [Testing the installation](#toc.xhtml_s29a)

After completing the Anaconda installation, we will check our setup of Python and Jupyter Notebook; are they successfully installed or not? To verify our installation, you need to perform the following steps:

# [Testing Python in interactive shell](#toc.xhtml_s30a)

**Step 1:** Press ***Windows* + *R* to open the Run box** and hit enter after typing **`cmd`** inside the prompt.

![](images/Figure-2.14.jpg)

**Figure 2.14:** Opening the cmd window

**Step 2**: To check if Python is installed or not, type **`Python –version`** in command prompt and hit *Enter*. If you get output like the following screenshot, it means Python got installed successfully:

![](images/Figure-2.15.jpg)

**Figure 2.15:** Checking the installed Python version

**Step 3:** Now, type Python and hit *Enter* to initialize the Interactive Python Shell. You will get output like the following screenshot:

![](images/Figure-2.16.jpg)

**Figure 2.16:** Opening the Python interactive shell

**Step 4**: Now type **`print(“Data Analysis with Python”)`** and enter to execute this print instruction. If the installation was successful, you would get output like the following screenshot:

![](images/Figure-2.17.jpg)

**Figure 2.17:** Testing the print function with Python interactive shell

**Step 4: T**o get out from the Interactive Python Shell, type **`quit()`** and hit *Enter*.

![](images/Figure-2.18.jpg)

**Figure 2.18:** Closing the Python Interactive shell

Now, we have seen how to run the Python code using the Python interactive shell. Let’s see how we can use Jupiter Notebook to run the Python code.

# [Running and testing Jupyter Notebook](#toc.xhtml_s31a)

Jupyter Notebook is a popular platform for writing and executing Python code among data scientists and data analysts.

This section of the chapter will demonstrate how to run the Jupyter Notebook and how to execute the Python code.

**Step 1**: First, let’s create a working directory (simple windows folder) by typing the following command on cmd:

**`mkdir Data_Analysis_with_python`**

![](images/Figure-2.19.jpg)

**Figure 2.19:** Creating the project directory

**Step 2:** Then, change the directory.

![](images/Figure-2.20.jpg)

**Figure 2.20:** Change the current directory to a specified directory

**Step 3: Now**, **type** Jupyter Notebook in cmd and hit *Enter*.

![](images/Figure-2.21.jpg)

**Figure 2.21:** Running the command to launch the Jupyter Notebook

It will start the local server, and you will get a Jupyter Notebook web page as shown below.

![](images/Figure-2.22.jpg)

**Figure 2.22:** Starting up the Jupyter notebook local server

You will have a Jupyter Notebook webpage like the following screenshot:

![](images/Figure-2.23.jpg)

**Figure 2.23:** Jupyter Notebook home page

**Step 2:** Change the click on the new drop-down button on the upper right side and select **`Python3`**.

![](images/Figure-2.24.jpg)

**Figure 2.24:** Selecting the Python3 and opening the new notebook Page

**Step 3:** You will get a page like the following screenshot, where each row is called a cell. We can add and remove the cell by using the option mentioned in the **`File`** menu.

![](images/Figure-2.25.jpg)

**Figure 2.25:** New Jupyter notebook page

**Step 4:** Now, we will write and execute the python print instruction. First, write the Python code given below into the cell, and to execute it press ***Shift*+*Enter*** (**or** use the menu option); it will run the code, and you will get the following:

`print(“Welcome to Data Analysis with Python Course”)`

![](images/Figure-2.26.jpg)

**Figure 2.26:** Testing the print function in Notebook

If all steps, as mentioned earlier, have been completed successfully by you, it means you have successfully installed the Anaconda package for Python development.

# [Conclusion](#toc.xhtml_s32a)

In this chapter, we installed and tested the Anaconda-Python development environment. There are many IDEs available for Python Development in the marketplace. It is totally up to the developer to choose the IDEs; it depends on the developer’s convenience and choice. In general, most data scientists and analysts use Jupyter Notebook for their initial development.

In the next chapter, we will learn the basics of Python programming with hands-on coding examples.

# [Questions](#toc.xhtml_s33a)

1.  What is Anaconda?
2.  List some pre-installed Packages/Libraries in Anaconda.
3.  How to check the installed Python version?
4.  How to open Python interactive shell?
5.  What is Jupyter Notebook, and how can it be launched through cmd?

# [CHAPTER 3](#toc.xhtml_c03)

# [Operators and Built-in Data Types](#toc.xhtml_c03)

In the last chapter, we demonstrated how to install and run Anaconda and Jupyter notebook to develop and execute a Python program. In this chapter, we are going to learn about operators and built-in data types in Python. Operators and data types are necessary elements of any programming language. Data types are essential to store and retrieve the values in a program.

# [Structure](#toc.xhtml_s34a)

In this chapter, we will discuss the following topics:

*   Variables in Python
*   Operators in Python
*   Built-in data types in Python
*   Lists
*   Tuples
*   Sets
*   Dictionaries

# [Objectives](#toc.xhtml_s35a)

After studying this chapter, you will be able to:

*   Define a variable in Python
*   Use appropriate data types in the Python program
*   Work with a list, a tuple, sets, and a dictionary in Python

# [Variables in Python?](#toc.xhtml_s36a)

A variable is the name of a reserved memory location that holds some value.

For example: Let’s take a = 10\. Here, ‘a’ is the variable name, the equal sign (=) is an assignment operator, and 10 is the value or literal. So, by using an assignment operator (=) in Python, we can reserve memory for value without explicitly declaring it.

# [Rules for defining a variable name in Python](#toc.xhtml_s37a)

*   A variable name must begin with a letter or underscore (_); it cannot start with a number.
*   It can contain only (A-Z, a-z, 0-9, and _ ).
*   In Python, variable names are case-sensitive.

# [Operators in Python](#toc.xhtml_s38a)

To perform operations, we need operators, which are the function of the operation, and operands are the input to that operation. For example, 10+6 = 16; here, in this expression, 10 and 6 are the operands, and + is the operator.

Various types of operators in Python are depicted with their implementation in Python as follows.

# [Arithmetic operators](#toc.xhtml_s39a)

Arithmetic operators are required to perform arithmetic operations like addition, subtraction, multiplication, division, and so on. The following table is the list of arithmetic operators in Python:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| addition | + | Add the two operands | a+b |
| subtraction | - | Subtract the right operands from the left operand | a-b |
| multiplication | * | Multiply the two operands | a*b |
| division or float division | / | Left operand divide by the right operand and gives the float value as a result | a/b |
| floor division | // | Left operand divide by the right operand and gives the floor value of division as a result | a//b |
| exponent | ** | Raised the left operand to the power of right | a**b (3**2 means 3 to the power of 2) |
| modules | % | Gives the remainder of the division of the left operand by the right operand | a%b |

**Table 3.1:** Arithmetic operators in Python

The following are some codes where we used arithmetic operators on the variables a and b:

# [Coding example(s)](#toc.xhtml_s40a)

`a = 10`

`b = 8`

**`# Addition (+)`**

`addition =  a + b`

`print(‘addition       =>  a + b  =’,addition)`

**`# Subtraction (-)`**

`Subtraction =  a - b`

`print(‘Subtraction    =>  a - b  =’,Subtraction)`

**`# Multiplication (*)`**

`multiplication =  a * b`

`print(‘Multiplication =>  a * b  =’,multiplication)`

**`# Division or float division (/)`**

`division_float =  a / b`

`print(‘division_float =>  a / b  =’,division_float)`

**`# Floor Division (//)`**

`division_floor =  a // b`

`print(‘division_floor =>  a // b =’,division_floor)`

**`# Modulus (%)`**

`modulus =  a % b`

`print(‘modulus        =>  a % b  =’,modulus)`

**`# exponent (**)`**

`exponent = a**2`

`print(‘exponent       =>  a**2   =’,exponent)`

**Output:**

**`addition       =>  a + b  = 18`**

**`Subtraction    =>  a - b  = 2`**

**`Multiplication =>  a * b  = 80`**

**`division_float =>  a / b  = 1.25`**

**`division_floor =>  a // b = 1`**

**`modulus        =>  a % b  = 2`**

**`exponent       =>  a**2   = 100`**

# [Relational operators](#toc.xhtml_s41a)

Relational operators are used for checking the relation between operand and to compare the values. According to the condition, these operators return ‘True’ or ‘False’ as a result. Please go through the relational operators in Python listed as follows:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| equal to | == | compare if the value of the left operand is equal to the value of the right operand | a==b |
| not equal to | != | compare if the value of the left operand is not equal to the value of the right operand | a!=b |
| less than | < | compare if the value of the left operand is less than the value of the right operand | a<b |
| greater than | > | compare if the value of the left operand is greater than the value of the right operand | a>b |
| less than or equal to | <= | compare the value of the left operand is less than or equal to the value of the right operand | a<=b |
| greater than or equal to | >= | compare the value of the left operand is greater than or equal to the value of the right operand | a>=b |

**Table 3.2:** Relational operators in Python

The following codes depict the use of relational operators on the variables a and b:

**Coding example(s)**

`a = 10`

`b = 8`

`# equal to relation (==)`

`print(“equal to relation => (a==b) is”, a==b)`

`# not equal to relation (!=)`

`print(“not equal to relation => (a!=b) is”, a!=b)`

`# less than relation (<)`

`print(“less than relation => (a < b) is”, a < b)`

`# greater than relation (>)`

`print(“greater than relation => (a > b) is”, a > b)`

`# less than or equal to relation (<=)`

`print(“less than relation => (a <= b) is”, a <= b)`

`# greater than or equal to relation (>=)`

`print(“greater than relation => (a >= b) is”, a >= b)`

**Output**

**`equal to relation => (a==b) is False`**

**`not equal to relation => (a!=b) is True`**

**`less than relation => (a < b) is False`**

**`greater than relation => (a > b) is True`**

**`less than relation => (a <= b) is False`**

**`greater than relation => (a >= b) is True`**

# [Assignment operator](#toc.xhtml_s42a)

For assigning the value to a variable, we use assignment operators. The following is a list of assignment operators in Python:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| Assign | = | Assign the value of the right operand to the left operand | a=b |
| Addition and Assign | += | Add the value of the right operand to the left and assign the result to the left operand | a+=10 (a = a+10) |
| Subtract and Assign | -= | Subtract the value of right operand to the left and assign the result to the left operand | a-=10 (a = a-20) |
| Multiply and Assign | *= | Multiply the value of right operand to the left and assign the result to the left operand | a*=10 (a = a*5) |
| Divide and Assign | /= | Divide the value of right operand to the left and assign the result to left operand | a/=2 (a = a/2) |
| Floor Divide and Assign | //= | Floor divide the value of the right operand to the left and assign the result to the left operand | a//=9 (a = a//9) |
| Modulus and Assign | %= | Perform the modulus by the value of the right operand on the left and assign the result to the left operand | a%=3 (a = a%3) |
| Exponent and Assign | **= | Perform the exponent of operands and assign the result to the left operand | a**=2 (a = a**2) |

**Table 3.3:** Assignment Operators in Python

Let us show how assignment operators work on variables a and b:

**Coding example(s)**

**`# Assign (=) --Assign  value to left variable`**

**`a = 15`**

**`print(“Assign(a=15) => “,a)`**

**`b =  8`**

**`print(“Assign(b=8) =>”,b)`**

**`# Addition and Assign (+=) --`**

**`a+=10`**

**`print (“Addition and Assign(a +=10) =>”,a)`**

**`# Subtract  and Assign (-=)`**

**`a-=10`**

**`print(“Subtract  and Assign (a -=10) =>”,a)`**

**`# Multiply  and Assign (*=)`**

**`a*=10`**

**`print(“Multiply  and Assign (a*=10) =>”,a)`**

**`# Divide  and Assign (/=)`**

**`a/=10`**

**`print(“Divide  and Assign(a/=10) =>”,a)`**

**`# Floor-Divide and Assign (//=)`**

**`b//=3`**

**`print(“Floor-Divide and Assign(a//=4) =>”,b)`**

**`# Modulus and Assign (%=)`**

**`b%=3`**

**`print(“Modulus and Assign(b%=3) =>”,b)`**

**`# exponent and Assign (**=)`**

**`b**=3`**

**`print(“exponent and Assign(b**=2) =>”,b)`**

**Output**

**`Assign(a=15) =>  15`**

**`Assign(b=8) => 8`**

**`Addition and Assign(a +=10) => 25`**

**`Subtract  and Assign (a -=10) => 15`**

**`Multiply  and Assign (a*=10) => 150`**

**`Divide  and Assign(a/=10) => 15.0`**

**`Floor-Divide and Assign(a//=4) => 2`**

**`Modulus and Assign(b%=3) => 2`**

**`exponent and Assign(b**=2) => 8`**

# [Logical operators](#toc.xhtml_s43a)

These operators are used to combine conditional expressions in Python.

The following table has the complete information on logical operators in Python.

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| Logical AND | and | It gives ‘True’ as a result if both operands are ‘True’ and ‘False’ otherwise. | a and b |
| Logical OR | or | It gives ‘True’ as a result if any one of operands is ‘True’ and ‘False’ otherwise. | a or b |
| Logical NOT | not | It gives ‘True’ as a result if an operand is ‘False’ and ‘True’ if an operand is ‘True’. | not a |

**Table 3.4:** Logical Operators in Python

In the following example, we see how logical operators work:

**Coding Example(s)**

`a= False`

`b= True`

`# Logical AND operator (and)`

`print(“ Logical AND => a and b is “, a and b)`

`# Logical OR operator (or)`

`print(“ Logical OR => a or b is “, a or b)`

`# Logical NOT operator (not)`

`print(“ Logical  NOT => not b is “, not b)`

**Output**

**`Logical AND => a and b is  False`**

**`Logical OR => a or b is  True`**

**`Logical  NOT => not b is  False`**

# [Bitwise operators](#toc.xhtml_s44a)

Bitwise operators are used to perform bit-by-bit operations on integers in Python. First, they convert the Python integer value of operands into binary; then, they execute the mentioned Bitwise operation after getting the binary result. They translate the final value back into an integer, and return that integer value as a result.

Various Bitwise operators in Python have been depicted as follows:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| Bitwise AND | & | performs bit by bit AND operation on the bits of binary value left and right operands | a & b |
| Bitwise OR | &#124; | perform bit by bit OR operation on the bits of binary value left and right operands | a &#124; b |
| Bitwise NOT | ~ | one’s complement in Python means it gives – (binary value of operand +1) in decimal | ~a means –(binary value of a+1) |
| Bitwise XOR | ^ | perform bit by bit XOR operation on the bits of binary value left and right operands | a ^ b |
| Bitwise right shift | >> | left operand shifted towards the right by the bits mentioned in the right operand | a>>1 |
| Bitwise left shift | << | left operand shifted towards left by the bits mentioned in right operand | a<<1 |

**Table 3.5:** Bitwise Operators in Python

Now, we will see how the bitwise operators can be applied on variables a and b:

**Coding Example(s)**

**`a = 10  # 1010`**

**`b = 8   #1000`**

**`#Bitwise AND (&)`**

**`print(“Bitwise AND (&) => a & b ->”,a & b)`**

**`#Bitwise OR (|)`**

**`print(“Bitwise OR (|) => a | b ->”,a | b)`**

**`#Bitwise NOT (~)`**

**`print(“Bitwise NOT (~) =>  ~ b ->”, ~ b)  # -(1000+1) = -(1001) = -(9)`**

**`#Bitwise XOR (^)`**

**`print(“Bitwise XOR (^) => a ^ b ->”,a ^ b)`**

**`#Bitwise right shift (>>)`**

**`print(“Bitwise right shift by one bit (>>) => a >> b ->”,a >> 1)`**

**`#Bitwise left shift (<<)`**

**`print(“Bitwise left shift by one bit (<<) => a << b ->”,a << 1)`**

**Output**

**`Bitwise AND (&) => a & b -> 8`**

**`Bitwise OR (|) => a | b -> 10`**

**`Bitwise NOT (~) =>  ~ b -> -9`**

**`Bitwise XOR (^) => a ^ b -> 2`**

**`Bitwise right shift by one bit (>>) => a >> b -> 5`**

**`Bitwise left shift by one bit (<<) => a << b -> 20`**

# [Membership operators](#toc.xhtml_s45a)

These operators are used to check the membership with a sequence in Python (list, string, tuple, and so on). Please check the following table of membership operators in Python:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| In | in | This operator will check if an element is present in a sequence. | ‘Data’ in “Data Analysis with Python” |
| Not in | not in | This operator will check if an element is not present in a sequence. | ‘data’ not in “Data Analysis with Python” |

**Table 3.6:** Membership operators in Python

The following are the coding examples to demonstrate the membership operators.

**Coding example(s)**

**`fruits = [‘apple’, ‘orange’, ‘banana’]`**

**`astring = “Data Analysis with Python”`**

**`# in`**

**`print (“orange in fruits =>”,’orange’ in fruits)`**

**`print(“Data in astring =>”,’Data’ in astring)`**

**`# not in`**

**`print (“mango not in fruits =>”,’mango’ not in fruits)`**

**`print(“spark not in astring =>”,’spark’ not in astring)`**

**Output**

**`orange in fruits => True`**

**`Data in astring => True`**

**`mango not in fruits => True`**

**`spark not in astring => True`**

# [Identity operators](#toc.xhtml_s46a)

Identity operators are used for checking the identity of the two objects. If they are equal, i.e., they are identical, then they will share the exact memory locations, otherwise not. The following is a list of identity operators in Python:

| **Operator name** | **Operator symbol** | **Description** | **Example** |
| Is | Is | This operator will check if an element is present in a sequence. | A is B |
| Is not | is not | This operator will check if an element is not present in a sequence. | A is not B |

**Table 3.7:** Identity operators in Python

The following are the coding examples to demonstrate the identity opreateres:

**Example (Python Code)**

`‘apple’ is ‘mango’`

**Output**

**`False`**

**Example (Python Code)**

`‘apple’ is not ‘mango’`

**Output**

**`True`**

# [Built-in data types in Python](#toc.xhtml_s47a)

In this section of the chapter, we will discuss the built-in data types in Python. Important built-in data types are listed as follows:

# [Numeric type](#toc.xhtml_s48a)

Working with numbers, we need numeric data types. In Python, numbers are immutable. In Python 3.x, we have three numeric data types.

*   **Int or Integer**: Integers are positive or negative whole numbers; that means, they have no decimal point.

    **Example (Python code)**

    `# example of int data type`

    `a = 10 # positive Integer value`

    `a1 = -10 # Negative Integer value`

    `#printing the value`

    `print (“a = “,a)`

    `print (“a1 = “,a1)`

    `# check the type of variable a`

    `print(“Type of variable a is :”, type(a))`

    `print(“Type of variable a1 is :”, type(a1))`

    **Output**

    **`a =  10`**

    **`a1 =  -10`**

    **`Type of variable a is : <class ‘int’>`**

    **`Type of variable a1 is : <class ‘int’>`**

*   **Float**: These are floating numeric type values or real values; unlike the integers, the float has a decimal point.

    **Coding example(s)**

    `# example for float data type`

    `b = 10.5 # positive float value`

    `b1 = -10.5 # Negative float value`

    `#printing the value`

    `print (“b = “,b)`

    `print (“b1 = “,b1)`

    `# check the type of variable a`

    `print(“Type of variable b is :”, type(b))`

    `print(“Type of variable b1 is :”, type(b1))`

    **Output**

    **`b =  10.5`**

    **`b1 =  -10.5`**

    **`Type of variable b is : <class ‘float’>`**

    **`Type of variable b1 is : <class ‘float’>`**

*   **Complex**

    Complex numbers can be expressed in the form a + bi, here, a is the real part and b is the imaginary part [a and b are the whole numbers but i is the imaginary number (square root of -1)].

    **Coding example(s)**

    `# example for complex data type`

    `c = 10+5j`

    `d = 5j`

    `e = 10-5j`

    `f = -5j`

    `#printing the value of a`

    `print (“c = “,c)`

    `# check the type of variable a`

    `print(“Type of variable c is :”, type(c))`

    `print(“Type of variable d is :”, type(d))`

    `print(“Type of variable d is :”, type(e))`

    `print(“Type of variable d is :”, type(f))`

    **Output**

    **`c =  (10+5j)`**

    **`Type of variable c is : <class ‘complex’>`**

    **`Type of variable d is : <class ‘complex’>`**

    **`Type of variable d is : <class ‘complex’>`**

    **`Type of variable d is : <class ‘complex’>`**

# [Type conversion or type casting](#toc.xhtml_s49a)

In Python, we can convert the types from int to float or float to int or int to complex using **`int ()`**, **`float ()`**, and **`complex ()`** methods. We can check the type for any variable using the **`type()`** method. Also, we can cast an int or float to String using **`str ()`** or any numeric string to Int or float using **`int()`** and **`float()`** method.

**Coding example(s)**

`# from int to float`

`a=10 # Integer type`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a = float(a)`

`print(“After casting to float from int value and type : {} and {} “.format(a,type(a)))`

`# from float to int`

`a=10.5 # Integer type`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a = int(a)`

`print(“cAfter casting to int from float value and type : {} and {} “.format(a,type(a)))`

`# from int to Complex`

`a=10 # Integer type`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a = complex(a) # this will be the complex number with zero imaginary part`

`print(“After casting to complex type from int value and type : {} and {} “.format(a,type(a)))`

`# let’s take two integers a=10 and b =5  now let try to convert them into complex number`

`a = 11`

`b = 8`

`z= complex(a,b) # this will give non zero imaginary complex number`

`print(“\nAfter casting to complex type from int value and type : {} and {} “.format(z,type(z)))`

`# str to int`

`a= “10”  # string`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a= int(a)    # use int() to cast string into int`

`print(“After casting to int from string value and type : {} and {} “.format(a,type(a)))   # printing the type of a`

`# str to float`

`a= “10.5”  # string type`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a= float(a)    # use float() to cast string into float`

`print(“After casting to float from string value and type : {} and {} “.format(a,type(a)))  # printing the type of a`

`# int  to string`

`a= 10`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a = str(a)  #  casting a integer value into string`

`print(“After casting to string from int value and type : {} and {} “.format(a,type(a)))`

`# float to string`

`a= 11.8`

`print(“\noriginal value and type : {} and {} “.format(a,type(a)))`

`a = str(a)  #  casting a integer value into string`

`print(“After casting to string from float value and type : {} and {} “.format(a,type(a)))`

**Output**

**`original value and type : 10 and <class ‘int’>`**

**`After casting to float from int value and type : 10.0 and <class ‘float’>`**

**`original value and type : 10.5 and <class ‘float’>`**

**`After casting to int from float value and type : 10 and <class ‘int’>`**

**`original value and type : 10 and <class ‘int’>`**

**`After casting to complex type from int value and type : (10+0j) and <class ‘complex’>`**

**`After casting to complex type from int value and type : (11+8j) and <class ‘complex’>`**

**`original value and type : 10 and <class ‘str’>`**

**`After casting to int from string value and type : 10 and <class ‘int’>`**

**`original value and type : 10.5 and <class ‘str’>`**

**`After casting to float from string value and type : 10.5 and <class ‘float’>`**

**`original value and type : 10 and <class ‘int’>`**

**`After casting to string from int value and type : 10 and <class ‘str’>`**

**`original value and type : 11.8 and <class ‘float’>`**

**`After casting to string from float value and type : 11.8 and <class ‘str’>`**

# [String](#toc.xhtml_s50a)

Strings are a sequence of characters enclosed with single, double, or triple single quotes or triple double quotes. Single and double quotes are used to write a single line string, but triple quotes are used to write a multiline string.

**Coding example(s)**

**`str1 = ‘This is a string enclosed with single quotes’`**

**`str2 = “This is a string enclosed with double quotes”`**

**`str3 = ‘’’  `**

**`Line one`**

**`Line two`**

**`Line Three’’’ # multiline string`**

**`print (str1)`**

**`print (str2)`**

**`print (str3)`**

**Output**

**`This is a string enclosed with single quotes`**

**`This is a string enclosed with double quotes`**

**`Line one`**

**`Line two`**

**`Line Three`**

# [Accessing string components](#toc.xhtml_s51a)

A string in Python is a sequence type, so it supports indexing. In Python, indexing starts from 0\. For example, **`language = “Python”;`** language [0] => P (this way, we can assess the first element of String). Similarly, language [1] => y, language [2] => t, and so on. Python also supports negative indexes, meaning -1, -2, and so on.; -1 index means the last element of a string, -2 means the second last character of a string, and so on. For example, language [-1] will give ‘n’ from a string.

**Coding example(s)**

**`language = “Python”`**

**`print(“language[0] => “, language[0])`**

**`print(“\nlanguage[-1] => “, language[-1])   # negative index start from -1 (last element of string)`**

**Output**

**`language[0] =>  P`**

**`language[1] =>  y`**

# [String concatenation](#toc.xhtml_s52a)

In Python, to concatenate the two strings, we use + operator. *String1 + String2*, gives a new concatenated string for string1 and string2.

**Coding example(s)**

**`# Concatenating two strings`**

**`str1 = “Hello”`**

**`str2 = “Python”`**

**`str3 = str1+str2 # Concatenating two string using + operator`**

**`print(“Concatenated string is :”,str3)`**

**Output**

**`Concatenated string is: HelloPython`**

# [String operations and built-in methods](#toc.xhtml_s53a)

We have rich built-in methods in Python to perform various operations with strings. The basis syntax is - **`str.String_method()`**. Some of the most important string methods are given as follows:

*   **`upper()`**: It returns a string with upper-case.
*   **lower()**: It returns a string with lower-case.
*   **capitalize()**: It returns a string by making the first letter capital.
*   **split()**: It splits a string based on a separator and returns a list. The default separator is white space.
*   **strip ()**: It removes the leading and trailing characters from a string. In the default case, it will remove leading and trailing white space from a string.
*   **rstrip()**: It removes the specified characters from the right side of a string. In the default case, it will remove white space from the right side of a string.
*   **lstrip()**: It removes the specified characters from the left side of a string. In the default case, it will remove white space from the left side of a string.
*   **len()**: It gives the length of a string.
*   **replace()**: It replaces the substring in a string.
*   **find()**: It finds the first occurrence of a specified substring in a string.
*   **`startswith()`**: This method will check and return ‘True’ if a string starts with a specified substring.
*   **endswith()**: This method will check and return ‘True’ if a string ends with a specified substring.
*   **`isdigit()`**: This method will check and return ‘True’ if all string characters are digits.
*   **`isdecimal()`**: This method will check and return ‘True’ if all string characters are decimals.
*   **`isalpha()`**: This method will check and return ‘True’ if all characters in a string are alphabets.
*   **`islower()`**: This method will check and return ‘True’ if the string is lower-case.
*   **`isupper()`**: This method will check and return ‘True’ if the string is in upper-case.
*   **`isalnum()`**: This method will check and return ‘True’ if all string characters are alphanumeric.

The following examples show the application of a few string methods:

**Coding example(s)**

**`# Converting all lower-case letters to upper-case`**

**`book_title = “Data Analysis with Python”`**

**`book_title_with_upper_case = book_title.upper() # upper() method will convert all lower-case letters to upper-case`**

**`print(book_title_with_upper_case)`**

**Output**

**`DATA ANALYSIS WITH PYTHON`**

# [List](#toc.xhtml_s54a)

A list is an ordered collection of elements. Lists are mutable, it means that we can update the list item at the index level. Though, a list is also a kind of sequence, so it supports indexing. To create the list, we need to put elements inside the square brackets ([]) by separating them with a comma. For example, **`a = []`**, represents an empty list and **`num_list = [1,2,3,4,5]`**. Here, **`num_list`** is a list of numbers from 1 to 5.

**Coding example(s)**

`# creating a list in Python`

`number_list = [1,2,3,4,5]`

`fruits = [‘apple’,’orange’,’mango’]`

`print(number_list)`

`print(fruits)`

**Output**

**`[1, 2, 3, 4, 5]`**

**`[‘apple’, ‘orange’, ‘mango’]`**

# Working with list

In this section, we will demonstrate the essential list of operations using the built-in functions and methods of Python list.

# Accessing the list items

The list supports the indexing (starting from 0), so, to access the elements of a Python list, we will use the index of that element. The Python list also supports negative indexing (starting from -1, the last element of the Python list).

**Coding Example(s)**

**`list_demo = [1,2,3,4,’Five’,6]`**

**`# first element of list @ index => [0]`**

**`print(“1st element of list =”,list_demo[0] )`**

**`print(“1st element of list =”,list_demo[1] )`**

**`# last element of list @ index => [-1], negative index`**

**`print(“1st element of list =”,list_demo[-1] )`**

**Output**

**`1st element of list = 1`**

**`1st element of list = 2`**

**`1st element of list = 6`**

# Adding element(s) in list

To add value or element into the Python list, we have **`append(value)`** and **`insert(index, value)`** functions; **`append ()`** will add the value at the end of the Python list, but **`insert()`** will add value at the specified index of list.

**Coding example(s)**

**`# append()`**

**`# append() will add a new element in the specified list after last #index of initial list`**

**`list_demo = [1,2,3,4,’Five’,6]`**

**`print(“Initial list :”,list_demo)`**

**`# used append() method to add a new item into the list`**

**`list_demo.append(“new_element”)  `**

**`print(“updated list by appending new element :”,list_demo)`**

**`# insert()`**

**`# insert(index,value) will add the value or new item into the list # at specified index number.`**

**`list_demo = [1,2,3,4,’Five’,6]`**

**`print(“Initial list :”,list_demo)`**

**`list_demo.insert(4,5)`**

**`print(“updated list by appending new element :”,list_demo)`**

**Output**

**`Initial list : [1, 2, 3, 4, ‘Five’, 6]`**

**`updated list by appending new element : [1, 2, 3, 4, ‘Five’, 6, ‘new element’]`**

**`Initial list : [1, 2, 3, 4, ‘Five’, 6]`**

**`updated list by appending new element : [1, 2, 3, 4, 5, ‘Five’, 6]`**

# Concatenation and repetition

To concatenate two Python lists, we can use the “+” operator or **`extend(sequence )`** function.

**Coding example(s)**

**`# using + operator`**

**`even = [2,4,6,8,10]`**

**`odd = [1,3,5,7]`**

**`numbers = even+odd`**

**`print(numbers)`**

**`# extend(sequence)`**

**`odd.extend(even)`**

**`print(odd)`**

**Output**

**`[2, 4, 6, 8, 10, 1, 3, 5, 7]`**

**`[1, 3, 5, 7, 9, 2, 4, 6, 8, 10]`**

# Updating the Python list

Using indexing, we can update the specified indexed value in a list.

**Coding example(s)**

**`numbers = [1,2,3,4,5,6]`**

**`numbers[1] = 22 # updating the value at index 1`**

**`print(numbers)`**

**Output**

**`[1, 22, 3, 4, 5, 6]`**

# Removing an item from Python list

Python lists have functions **`remove()`** and **`pop()`** to remove an element from the list.

**`remove(value)`**: It takes a value or list object as an argument and removes that item from the list.

**`pop(index)`**: It takes index as an argument, removes, and returns the value at the given index. If we pass no index as an argument, it will remove and return the value from the last index of the list.

**Coding example(s)**

**`numbers = [1,2,3,4,5,6]`**

**`numbers.remove(6)`**

**`print(numbers)`**

**`# pop(index)`**

**`removed_value = numbers.pop(1)`**

**`print(“\nremoved_value =”,removed_value)`**

**`print(numbers)`**

**Output**

**`[1, 2, 3, 4, 5]`**

**`removed_value = 2`**

**`[1, 3, 4, 5]`**

# Checking for membership of an element

By using the ‘in’ operator, we can check if any value is present in the list or not. If the value exists in the list, it will return ‘True’.

**Coding example(s)**

**`fruits  = [“Mango”,”Apple”,”Orange”]`**

**`print(“Checking if mango in list :”,”Mango” in fruits)`**

**`print(“Checking if Kiwi in list :”,”Kiwi” in fruits)`**

**Output**

**`Checking if mango in list : True`**

**`Checking if Kiwi in list : False`**

# Sorting the list items

Using the **`sort()`** method, we can sort list items.

**Coding example(s)**

**`numbers = [11,45,2,1,40,20]`**

**`print(“initial list :”,numbers)`**

**`numbers.sort() # sort(), used to sort a list`**

**`print(“sorted list :”,numbers)`**

**`# By passing reverse = True we can sort a list in descending order, # by default it will sort list in ascending order.`**

**`numbers.sort(reverse = True)`**

**`print(“sorted list in descending:”,numbers)`**

**Output**

**`initial list : [11, 45, 2, 1, 40, 20]`**

**`sorted list : [1, 2, 11, 20, 40, 45]`**

**`sorted list in descending: [45, 40, 20, 11, 2, 1]`**

# Length of a list and count of an element in the list

To get the length of any list (size of the list), we can use the **`len()`** function. And to get the count of how many occurrences of the specified item or element, we can use the **`count()`** function.

**Coding example(s)**

**`numbers = [11,45,2,1,20,2,1,2]`**

**`list_length = len(numbers)`**

**`print(list_length)`**

**`list_count = numbers.count(1)`**

**`print(list_count)`**

**Output**

**`8`**

**`2`**

# List slicing

List slicing is a handy way to get the subset of a list or a slice of a list, and it is based on indexing.

Syntax: **`list[start:stop:step]`**

**`start`**: Slice object will start from this index.

**`stop`**: Slice object will stop at this index, which means the value at this index will not be included in a returned slice of the list.

**`step`**: Slicing step determines the increment from one index to another index. The default is 1.

Here is an example:

**Coding example(s)**

**`mylist = [“P”,”Y”,”T”,”H”,”O”,”N”]`**

**`# mylist[1:5] => gives a list slice from 1`^(`st`)`  index till 5th index`**

**`print(mylist[1:5])`**

**`# if stop is not mentioned then it will give till the end of the # list`**

**`print(mylist[1:])`**

**`# if start is not mentioned then it will give till the end of                       # list`**

**`print(mylist[:3])`**

**`# if neither start nor stop indexes mentioned then it returns    # complete list as list slice`**

**`print(mylist[:])`**

**`# supports negative indexes as well`**

**`print(mylist[-3:-1])`**

**`# list slice with step=2`**

**`print(mylist[1:6:2])`**

**Output**

**`[‘Y’, ‘T’, ‘H’, ‘O’]`**

**`[‘Y’, ‘T’, ‘H’, ‘O’, ‘N’]`**

**`[‘P’, ‘Y’, ‘T’]`**

**`[‘P’, ‘Y’, ‘T’, ‘H’, ‘O’, ‘N’]`**

**`[‘H’, ‘O’]`**

**`[‘Y’, ‘H’, ‘N’]`**

**Note: We can also do slicing with Python Strings and Python Tuples.**

# Converting string and tuple into the list

Using the **`list(seq)`**, we can convert sequence (string, tuple) into list type.

**Coding example(s)**

**`astring = “PYTHON”`**

**`atuple = (“p”,”Y”,”T”,”H”,”o”,”N”)`**

**`print(“type of astring = {} is :{}”.format(astring,type(astring)))`**

**`print(“type of atuple= {} is :{}”.format(atuple,type(atuple)))`**

**`print(“Converting astring into a list :”,list(astring))`**

**`print(“Converting atuple into a list :”,list(atuple))`**

**Output**

**`type of astring = PYTHON is :<class ‘str’>`**

**`type of atuple= (‘p’, ‘Y’, ‘T’, ‘H’, ‘o’, ‘N’) is :<class ‘tuple’>`**

**`Converting astring into a list : [‘P’, ‘Y’, ‘T’, ‘H’, ‘O’, ‘N’]`**

**`Converting atuple into a list : [‘p’, ‘Y’, ‘T’, ‘H’, ‘o’, ‘N’`**

# [Tuples](#toc.xhtml_s55a)

A tuple is also an ordered collection of elements like a list, but tuples are immutable, i.e., we cannot change or modify the value of the elements in the tuple.

**Coding example(s)**

**`# creating a list in Python`**

**`number_list = [1,2,3,4,5]`**

**`fruits = [‘apple’,’orange’,’mango’]`**

**`print(number_list)`**

**`print(fruits)`**

**Output**

**`[1, 2, 3, 4, 5]`**

**`[‘apple’, ‘orange’, ‘mango’]`**

# Working with list

In this section, we will demonstrate the essential Tuple operations by using the built-in functions and methods of Python tuple.

# Accessing the Tuple items

Tuples also support indexing (starting from 0 in the positive index and -1 in the case of a negative index). We need to pass the index in square bracket ([]) to access the value of tuple (tuple[index]).

**Coding example(s)**

**`tuple_demo = (1,2,3,4,’Five’,6)`**

**`# first element of tuple @ index => [0]`**

**`print(“1st element of tuple =”,tuple_demo[0] )`**

**`print(“1st element of tuple =”,tuple_demo[1] )`**

**`# last element of tuple @ index => [-1], negative index`**

**`print(“last  element of tuple =”,tuple_demo[-1] )`**

**Output**

**`1st element of tuple = 1`**

**`1st element of tuple = 2`**

**`last  element of tuple = 6`**

# Adding element(s) in tuple

As tuples are immutable, we cannot add or modify the existing tuple. But in another way, we can use the concatenation operator “+” and concatenate the new tuple with a single element in the existing one and create a new tuple reference.

**Coding example(s)**

**`t1 = (1,2,3) 3 # initial Tuple t1`**

**`print(“tuple t1 =”,t1)`**

**`# created new tuple t1 by adding (4,), tuple with single element in # initial tuple t1`**

**`t1 = t1 + (4,)`**

**`print(“tuple t1 =”,t1)`**

**Output**

**`tuple t1 = (1, 2, 3)`**

**`tuple t1 = (1, 2, 3, 4)`**

# Concatenation and repetition

To concatenate two Python tuples, we can use “+”. We use the “*” operator with the int value (number of repeats) for repetition.

**Coding example(s)**

`# Concatenation`

`t1 = (1,2,3)`

`t2 = (‘one’,’two’,’three’)`

`t3 = t1 +t2`

`print(t3)`

`#Repetition`

`t1 = (1,2,3) * 2`

`print(t1)`

**Output**

**`(1, 2, 3, ‘one’, ‘two’, ‘three’)`**

**`(1, 2, 3, 1, 2, 3)`**

# Checking for membership of an element

By using the **`in`** operator, we can check if any value is present in the tuple or not. If the value exists in the tuple, it will return ‘True’.

**Coding example(s)**

**`fruits  = [“Mango”,”Apple”,”Orange”]`**

**`print(“Checking if mango in list :”,”Mango” in fruits)`**

**`print(“Checking if Kiwi in list :”,”Kiwi” in fruits)`**

**Output**

**`Checking if mango is in list: True`**

**`Checking if Kiwi is in list: False`**

# Tuple slicing

We can slice a tuple in a similar way to the list.

Syntax: **`Tuple[start:stop:step]`**

**`start`**: Slice object will start from this index.

**`stop`**: Slice object will stop at this index, which means the value at this index will not be included in a returned slice of the list.

**`step`**: Slicing step determines the increment from one index to another index. The default is 1.

Let’s see the following example:

**Coding example(s)**

**`mytuple = [“P”,”Y”,”T”,”H”,”O”,”N”]`**

**`# mytuple[1:5] => gives a tuple slice from 1st  index till 5th     # index`**

**`print(mytuple[1:5])`**

**`# if stop is not mentioned then it will give till the end of the # tuple`**

**`print(mytuple[1:])`**

**`# if start is not mentioned then it will give till the end of                       # tuple`**

**`print(mytuple[:3])`**

**`# if neither start nor stop indexes mentioned, then it returns    # complete tuple as tuple slice`**

**`print(mytuple[:])`**

**`# supports negative indexes as well`**

**`print(mytuple[-3:-1])`**

**`# tuple slice with step=2`**

**`print(mytuple[1:6:2])`**

**Output**

**`[‘Y’, ‘T’, ‘H’, ‘O’]`**

**`[‘Y’, ‘T’, ‘H’, ‘O’, ‘N’]`**

**`[‘P’, ‘Y’, ‘T’]`**

**`[‘P’, ‘Y’, ‘T’, ‘H’, ‘O’, ‘N’]`**

**`[‘H’, ‘O’]`**

**`[‘Y’, ‘H’, ‘N’]`**

# Converting string and list into the tuple

Using the tuple (seq), we can convert sequence (string or list) into tuple type.

**Coding example(s)**

**`astring = “PYTHON”`**

**`alist = [“p”,”Y”,”T”,”H”,”o”,”N”]`**

**`print(“type of astring = {} is :{}”.format(astring,type(astring)))`**

**`print(“type of alist= {} is :{}”.format(alist,type(alist)))`**

**`print(“Converting astring into a tuple :”,tuple(astring))`**

**`print(“Converting alist into a tuple :”,tuple(alist))`**

**Output**

**`type of astring = PYTHON is :<class ‘str’>`**

**`type of alist= [‘p’, ‘Y’, ‘T’, ‘H’, ‘o’, ‘N’] is :<class ‘list’>`**

**`Converting astring into a tuple : (‘P’, ‘Y’, ‘T’, ‘H’, ‘O’, ‘N’)`**

**`Converting alist into a tuple : (‘p’, ‘Y’, ‘T’, ‘H’, ‘o’, ‘N’)`**

**Note: Tuples are immutable, so adding/deleting or updating at the index level is not allowed. This means we cannot add, delete, or update elements in the existing tuple reference.**

# [Sets](#toc.xhtml_s56a)

Sets are unordered and un-indexed collections of unique elements. In Python, sets are represented by the curly braces {}; for example, **`set_a = {1,2,3,4,5}`**, here **`set_a`** is a set of numbers from 1 to 5.

**Coding example(s)**

**`# creating a Set in Python`**

**`set_a = {2,3,4,5,6,}`**

**`print(“set_a = {} type=>{}”.format(A,type(A)))`**

**Output**

**`set_a = {2, 3, 4, 5, 6, 7} type=><class ‘set’>`**

# Working with set

This section will demonstrate the essential set operations using the built-in Python set functions and methods.

# Accessing the set items

As Python sets are unindexed, wecannot access the set by using an index like string, list, or tuple. We can iterate the set elements one by one through a loop.

**Coding example(s)**

**`set_a  = {1,2,3}`**

**`for element in set_a:`**

**`print(element)`**

**Output**

**`1`**

**`2`**

**`3`**

# Adding element(s) in set

To add element(s) in set **`add()`** function can be used.

**Coding example(s)**

**`# add(value)`**

**`set_a = {2,3,4,5,6,}`**

**`print(“initial set set_a = “,set_a)`**

**`set_a.add(7)`**

**`print(“After adding 7 in initial set”,set_a)`**

**Output**

**`initial set set_a =  {2, 3, 4, 5, 6}`**

**`After adding 7 in initial set {2, 3, 4, 5, 6, 7}`**

**`{1, 2, 3}`**

**`{1, 2, 3, 4}`**

**`{1, 2, 3, 4, 5}`**

**`{1, 2, 3, 4, 5, ‘7’, ‘6’, ‘5’}`**

# Removing an item from Python set

Python sets have functions **`remove()`**, **`discard()`** and **`pop()`** to remove an element from the list.

*   **`remove(value)`**: It takes a value or list object as an argument, removes that item from the list, and gives an error if the specified value is not in the set.
*   **`discard(value)`**: It works like **`remove()`**, but it will not give an error in case value is not found in the set, instead of that, it returns ‘None’.
*   **`pop()`**: With set, pop works without an index. It removes and returns the random value from the set.

Here are the codes where the preceding functions are applied:

**Coding example(s)**

**`#remove()`**

**`set_a = {1,2,3,4}`**

**`print(set_a)`**

**`set_a.remove(3)`**

**`print(set_a)`**

**`# gives error in case value is not present in set`**

**`print(set_a.remove(8))`**

**`#discard()`**

**`set_a = {1,2,3,4}`**

**`print(set_a)`**

**`set_a.discard(3)`**

**`print(set_a)`**

**`# Return None if specified value is not in set`**

**`print(set_a.discard(8))`**

**`# pop()`**

**`set_a = {2,3,4}`**

**`print(set_a.pop())`**

**Output**

**`{1, 2, 3, 4}`**

**`{1, 2, 4}`**

**`---------------------------------------------------------------------------`**

**`KeyError Traceback (most recent call last)`**

**`<ipython-input-195-248aa3cbeebd> in <module>`**

**`6`**

**`7 # gives error in case value is not present in set`**

**`----> 8 print(set_a.remove(8))`**

**`9`**

**`10 #discard()`**

**`KeyError: 8`**

**`{1, 2, 3, 4}`**

**`{1, 2, 4}`**

**`None`**

**`2`**

# Checking for membership of an element

By using the **`in`** operator, we can check if any value is present in the set or not. If the value exists in the set, it will return ‘True’.

**Coding example(s)**

**`fruits  = {“Mango”,”Apple”,”Orange}`**

**`print(“Checking if mango in list :”,”Mango” in fruits)`**

**`print(“Checking if Kiwi in list :”,”Kiwi” in fruits)`**

**Output**

**`Checking if mango in list : True`**

**`Checking if Kiwi in list : False`**

# Set operations

Python set supports mathematic set operations like set union, set intersection, set difference, set symmetric-difference, and so on. Some of the essential set operations are demonstrated as follows:

*   **`Union()`**: It returns a set of unique elements from both sets.
*   **`intersection()`**: It returns a set of unique common elements from both sets.
*   **`difference()`**: It returns a set of elements that are not present in another one.
*   **`symmetric_difference()`**: It returns a set of elements that are not common in two specified sets.
*   **`issubset()`**: It returns ‘True’ if another set is a subset.
*   **`issuperset()`**: It returns ‘True’ if another set is a superset.
*   **`isdisjoint()`**: It returns ‘True’ if there is no intersection between two sets.

Some examples are shown here using these operations:

**Coding example(s)**

**`set_a = {1,2,3,4}`**

**`set_b = {3,4,5}`**

**`set_c = {1,2}`**

**`set_d = {10,11,12}`**

**`### Union()`**

**`a_union_b = set_a.union(set_b)`**

**`print(“\nUnion() => a_union_b :”,a_union_b)`**

**`### intersection()`**

**`a_intersect_b = set_a.intersection(set_b)`**

**`print(“\nintersection() => a_intersect_b :”,a_intersect_b)`**

**`### difference()`**

**`a_diff_b = set_a.difference(set_b)`**

**`print(“\ndifference() => a_diff_b :”,a_diff_b)`**

**`b_diff_a = set_b.difference(set_a)`**

**`print(“difference() => b_diff_a :”,b_diff_a)`**

**`### symmetric_difference()`**

**`a_symm_diff_b = set_a.symmetric_difference(set_b)`**

**`print(“\nsymmetric_difference() => a_diff_b :”,a_symm_diff_b)`**

**`### issubset()`**

**`print(“\nissubset() => is set b subset of set a :”,set_b.issubset(set_a))`**

**`print(“issubset() => is set c subset of set a :”,set_c.issubset(set_a))`**

**`### issuperset()`**

**`print(“\nissuperset() => is set a superset of set b :”,set_a.issuperset(set_b))`**

**`print(“issuperset() => is set a superset of set c :”,set_a.issuperset(set_c))`**

**`### isdisjoint()`**

**`# True if there is no intersection between specified two sets`**

**`print(“\nisdisjoint() => is set a and d are disjoint :”,set_a.isdisjoint(set_d))`**

**Output**

**`Union() => a_union_b : {1, 2, 3, 4, 5}`**

**`intersection() => a_intersect_b : {3, 4}`**

**`difference() => a_diff_b : {1, 2}`**

**`difference() => b_diff_a : {5}`**

**`symmetric_difference() => a_diff_b : {1, 2, 5}`**

**`issubset() => is set b subset of set a : False`**

**`issubset() => is set c subset of set a : True`**

**`issuperset() => is set a superset of set b : False`**

**`issuperset() => is set a superset of set c : True`**

**`isdisjoint() => is set a and d are disjoint : True`**

# Converting string, tuple, and list into the set

Using the Tuple (seq), we can convert sequence (String, Tuple) into list type.

**Coding example(s)**

**`astring = “Hello”`**

**`atuple = (“H”,”e”,”l”,”l”,”o”)`**

**`alist = [“H”,”e”,”l”,”l”,”o”]`**

**`print(“type of astring = {} is :{}”.format(astring,type(astring)))`**

**`print(“type of atuple= {} is :{}”.format(atuple,type(atuple)))`**

**`print(“type of alist= {} is :{}”.format(alist,type(alist)))`**

**`print(“\nConverting astring into a list :”,set(astring))`**

**`print(“Converting atuple into a list :”,set(atuple))`**

**`print(“Converting atuple into a list :”,set(alist))`**

**Output**

**`type of astring = Hello is :<class ‘str’>`**

**`type of atuple= (‘H’, ‘e’, ‘l’, ‘l’, ‘o’) is :<class ‘tuple’>`**

**`type of alist= [‘H’, ‘e’, ‘l’, ‘l’, ‘o’] is :<class ‘list’>`**

**`Converting astring into a list : {‘o’, ‘l’, ‘e’, ‘H’}`**

**`Converting atuple into a list : {‘o’, ‘l’, ‘e’, ‘H’}`**

**`Converting atuple into a list : {‘o’, ‘l’, ‘e’, ‘H’}`**

# [Dictionaries](#toc.xhtml_s57a)

Python dictionaries are the un-ordered collection key, value pairs.

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**, here **`my_dict`** is the dictionary with 3 key, value pairs.

**Coding example(s)**

**`# creating a Dictionary in Python`**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(dict_demo)`**

**Output**

**`{1: ‘one’, 2: ‘two’, 3: ‘Three’}`**

# Working with dictionaries

In this section, we will demonstrate the essential dictionary operations.

# Accessing the dictionaries items

In the Python dictionary, we can access the value by specifying the key inside the square bracket([]) or pass the key as an argument in the **`get()`** method to obtain the value of a specified key.

If the specified key is not available in a dictionary, it will raise an error, but it will return ‘None’ with **`get()`** methods.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`# dict[key] => return the vaue for specified key`**

**`print(“Value for Key 2 is “,dict_demo[2])`**

**`traffic_light = {“Red”:”Stop”,”Yellow”:” Ready to GO”,”Green”: “ Good to GO”}`**

**`print(traffic_light[“Yellow”])`**

**`# using get()`**

**`print(my_dict.get(2))`**

**Output**

**`Value for Key 2 is  50%`**

**`Ready to GO`**

**`two`**

# Adding element(s) in the dictionary

Using the key and passing the value, we can add a new key, value pair, in the dictionary. If a key is already present, then it will update the value for that key.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(“Initial :”,dict_demo)`**

**`dict_demo[4]=”25%”`**

**`print(“After adding an element  :”,dict_demo)`**

**Output**

**`Initial : {1: ‘60%’, 2: ‘50%’, 3: ‘30%’}`**

**`After adding an element  : {1: ‘60%’, 2: ‘50%’, 3: ‘30%’, 4: ‘25%’}`**

# Removing an item from Python dictionary

We can delete the specified key’s value from the dictionary by mentioning the key in the square bracket with the del keyword (**`del dict[key]`**). Another way is to use the **`popitem()`** method, but it will remove and return a random key, value pair, from a dictionary.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(“Initial :”,dict_demo)`**

**`del dict_demo[3]`**

**`print(“Update dictionary after deleting element :”,dict_demo)`**

**`# popitem(Key) Random`**

**`print(dict_demo.popitem())`**

**Output**

**`Initial : {1: ‘60%’, 2: ‘50%’, 3: ‘30%’}`**

**`Update dictionary after deleting element : {1: ‘60%’, 2: ‘50%’}`**

**`(2, ‘50%’)`**

# Checking for membership of an element

By using the **`in`** operator, we can check if any value is present in the dictionary or not. If the value exists in the dictionary, it will return ‘True’.

**Coding example(s)**

`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`

`print(“Key 2 is in my_dict :”,1 in dict_demo)`

`print(“Key 8 is in my_dict :”,8 in dict_demo)`

**Output**

**`Key 2 is in dict_demo : True`**

**`Key 8 is in dict_demo : False`**

# Getting the list of all keys of a dictionary

Method **`dict.keys()`** returns the list of all keys of a dictionary.

**Coding Example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(dict_demo.keys())`**

**Output**

**`dict_keys([1, 2, 3])`**

# Getting the list of all values of a dictionary

Method **`dict.values()`** returns the list of all values of a dictionary.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(dict_demo.values())`**

**Output**

**`dict_values([‘60%’, ‘50%’, ‘30%’])`**

# Getting the list of key, value pair tuples

Method **`dict.items()`** returns the list of all keys or value tuples of a dictionary.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`print(dict_demo.items())`**

**Output**

**`dict_items([(1, ‘60%’), (2, ‘50%’), (3, ‘30%’)])`**

# Iterating a dictionary

By using for loop, we can iterate a dictionary.

**Coding example(s)**

**`dict_demo = {1:”60%”,2:”50%”,3:”30%”}`**

**`for k,v in dict_demo.items():`**

**`print(“Value for Key {} is {}”.format(k,v))`**

**Output**

**`Value for Key 1 is 60%`**

**`Value for Key 2 is 50%`**

**`Value for Key 3 is 30%`**

# Converting key, value iterable into dictionary

By passing the key or value iterable as an argument into function **`dict()`**, we can convert key or value iterable into a dictionary.

**Coding example(s)**

**`my_tuple = [(1,”60%”),(2,”50%”),(3,”30%”)]`**

**`dict_demo = dict(my_tuple)`**

**`print(dict_demo)`**

**Output**

**`{1: ‘60%’, 2: ‘50%’, 3: ‘30%’}`**

# [Conclusion](#toc.xhtml_s58a)

In this chapter, we demonstrated various operators and data types in Python with hands-on examples. We know how to work with built-in data types like strings, numbers, lists, sets, and dictionaries in Python. Also, have a bright idea of what immutable and mutable data types are in Python.

In the next chapter, we will use these data types and operators with some other Python programming constructs.

# [Questions](#toc.xhtml_s59a)

1.  Summarize the list of the built-in data types in Python.
2.  What do you mean by immutable and mutable data types?
3.  What is the difference between the tuple and the list data type in Python?
4.  What is a dictionary in Python?
5.  How to print the list of all keys of a dictionary?
6.  How to print the list of all values of a dictionary?
7.  Can we access the set using an index?

# [CHAPTER 4](#toc.xhtml_c04)

# [Conditional Expressions in Python](#toc.xhtml_c04)

In the last chapter, we have learned about Python operators and built-in data types and seen various hands-on examples in Python. In this chapter, we will explore another essential programming construct: how to write the conditional statements in Python? After completing this chapter, you can write a program that can execute or take predefined actions based on the outcome of a specified condition or expression.

# [Structure](#toc.xhtml_s60a)

In this chapter, we will discuss the following topics:

*   Indentation in Python
*   How to write conditional statements in Python
*   ‘If’ condition statement
*   ‘If-else’ condition statement
*   ‘elif’ condition statement
*   ‘Nested if’ conditional statement
*   ‘AND/OR’ with ‘if’ statements

# [Objectives](#toc.xhtml_s61a)

After completing this chapter, you should be able to:

*   Understand and write the Python code using the correct indentation
*   Write conditional expressions in Python

# [Indentation in Python](#toc.xhtml_s62a)

To define a block of code, many programming languages like C, C++, and Java use curly braces {}. But Python uses Indentation to determine a code block (in general, it means the body of a function, loop, and so on). We used four spaces or a tab for Indentation, but spaces are preferred to tabs.

Code block starts with indentation followed by statement and end with first unintended line. A Python error can be caused by wrongly used indentation.

# [Conditional expressions in Python](#toc.xhtml_s63a)

Writing code for a conditional expression means we need to write a code that can take the decision (means can execute or process some specified action) against a given condition (or outcome of a conditional expression).

The following are the conditional statements in Python:

# [‘If’ statement](#toc.xhtml_s64a)

‘If’ is a conditional statement, which contains a condition or logical expression and executes the action if the condition or expression’s result gets evaluated to ‘True’.

**Syntax:**

**`if condition/expression:`**

**`action/decision statement(s)`**

**Coding example(s):**

**Example 1**: Let us see the following example for a simple ‘if’ statement:

![](images/Figure-4.1.jpg)

**Figure 4.1:** ‘If’ statement with a passed case

In the preceding example, in line 2, the string value “**`Red`**” has been assigned to the variables **`traffic_light`**, and in line 4, it checks if the variable has string value **`Red`** or not. If it is true, it will display the next **`print()`** statement; otherwise, it will not display anything in output.

**Example 2:**

Let’s see the following example to see what happens if the condition fails:

![](images/Figure-4.2.jpg)

**Figure 4.2:** ‘If’ statement with a failed case

Let’s discuss this example: at line 1, we can see that the variable **`traffic_light`** has been assigned the string value **`Green`**. Now, at line 4, if variable traffic light has the value **`Red`**, it will be returned as ‘False’, so it will not go to execute the **`print()`** function. That is why in the output, it will print nothing.

# [If…else statement](#toc.xhtml_s65a)

Now, it will be clear how the ‘if’ statement works. Still, the question remains, how to handle if any statements fail. This means, we have some situation where if some condition is passed, then do task1 otherwise do task2\. In Python, we can achieve such a requirement using the ‘if…else’ statement.

In this, the ‘if…else’ statement, we have an else statement combined with the ‘if’ statement. The ‘else’ block contains the statement(s), which will be executed if the conditional expression is evaluated as ‘False’.

**Syntax:**

**`if condition/expression:`**

**`action/decision statement(s)`**

**`else:`**

**`action/decision statement(s)`**

**Coding Example(s):**

**Example 1**: Let us see the following simple ‘if…else’ example:

![](images/Figure-4.3.jpg)

**Figure 4.3:** ‘If…else’ with the failed case

Now, we need to check if this variable ‘a’ is greater than 101\. If yes, then it’ll print the message: **`a is greater than 101`**; otherwise, it’ll print the message: **`a is not greater than 101`**. So, to achieve this, we have used the ‘if…else’ statement in the code. Here, in line 2 variable a is assigned with the value 101\. At line 4, it will check the condition if variable a is greater than 101, though 101 is not greater than the value assigned to variable a (a=101).

The condition will be evaluated and returned as False; then the program control will skip line 5, fall under the ‘else’ part, and will execute the **`print()`** function at line 7.

**Example 1**: The following is an example when the ‘else’ part will not execute as paired if the condition is evaluated as ‘True’.

![](images/Figure-4.4.jpg)

**Figure 4.4:** ‘If…else’ with the passed case

Let’s understand the example: at line 1, variable a has been assigned the value 103\. When it got evaluated at line 4 for the condition of greater than 101, it returned ‘true’. The program control fell under the ‘if’ block of the program and executed the **`print()`** function mentioned in line 5.

# [Nested if (if..elif or if…if statements)](#toc.xhtml_s66a)

‘Nested if’ statement means one or more than ‘if’ or ‘elif’ or ‘else’ conditional statements inside an ‘if’ statement. In case we have multiple conditions and actions, we use this ‘nested if’.

**Syntax:**

**`if condition1/expression1:`**

**`action/decision statement(s)`**

**`if condition2/xpresssion2:`**

**`action/decision statement(s)`**

**`else:`**

**`action/decision statement(s)`**

**`elif condition3/expression3:`**

**`action/decision statement(s)`**

**`else:`**

**`action/decision statement(s)`**

We will understand the implementation of this with an example given in the following:

**Example**:

We have to give the grade to the students based on the number of the attempts they have taken and the percentage of marks obtained by the student, so the rules are as follows:

*   If any student obtained 90% marks in their first attempt, then the grade awarded to a student will be A.
*   Students who obtain 90% marks, but have taken two attempts will be awarded grade B.
*   If any student is neither in the first or the second criteria, the grade will be C.

Let’s see the following coding snippet, which has implemented the preceding requirement.

![](images/Figure-4.5.jpg)

**Figure 4.5:** ‘Nested if’ case#1

In this coding snippet, we have two variables **`obtained_marks_percentage`** and **`number_of_attempt`**, and we have assigned value 90 as **`obtained_marks_percentage`** and 1 to **`number_of_attempt`**; now, we can see it has returned grade A as output, which is correct. Here, we can see how we use ‘nested if’ statements to fulfill this requirement.

If we change the value of variable **`number_of_attempt`** to 2, this will come under the second rule and it should be assigned grade B. Same has been evaluated by the following coding example:

![](images/Figure-4.6.jpg)

**Figure 4.6:** Nested if case#2

Similar to the preceding example, the following code demonstrates the third rule of grade-awarding logic:

![](images/Figure-4.7.jpg)

**Figure 4.7:** ‘Nested if’ case#3

By going through the preceding coding examples, we have an excellent idea of using ‘nested if’ statements in Python.

# [AND/OR condition with IF statements](#toc.xhtml_s67a)

Sometimes, we have such a need to check two or more conditions simultaneously to execute some actions. For example, we have C1 and C2, and we have a task T1, now we have a case:

*   In the first case, we need to perform task T1 if and only if both conditions C1 and C2 are fulfilled.
*   The second case is that we have to perform task T1 if at least one condition of either C1 or C2 is fulfilled.

Let’s understand the same with an example; suppose XYZ e-commerce site has offered a discount of 20%, if the user has spent Rs. 5000/- and held a Gold membership.

The following is the code snippet to demonstrate the preceding example:

![](images/Figure-4.8.jpg)

**Figure 4.8:** ‘If’ statement with ‘and’ condition

In the preceding code snippet, we have to check two conditions: first, the billed amount should be equal to or greater than 5k, and second, the membership type should be Gold; the only offered discount will be 20%. So, in such a case, we can use the AND logic if the same statement has been implemented at line 6 or above.

Now, to understand how to use OR with the if statement, let’s consider that XYZ has another offer of a 20% discount. Still, the condition is like this – either the billed amount should be greater or equal to 10K, or the customer should be a Platinum member. So here, we can use the ‘if’ statement with OR logic. In the following snippet, the code demonstrates the same situation:

![](images/Figure-4.9.jpg)

**Figure 4.9:** ‘If’ statement with ‘or’ condition

In this example, we have two conditioned in If statement with OR, so if any one of them is true, it will be treated das Pass and execute the **`print()`** function, in above the first condition (billed amount >= 10000) got fulfilled, so it offered 20% discount.

# [Conclusion](#toc.xhtml_s68a)

In this chapter of this book, we have learned how to write conditional expressions or decision statements in Python using ‘if’, ‘if…else’, and ‘nested if’ constructs. In programming, we use these constructs very often.

In the next chapter, we will see how to write loops in Python to execute a block of code multiple times (not infinite); and the benefits of the loop construct.

# [Questions](#toc.xhtml_s69a)

1.  Give an example of an ‘if’ statement.
2.  What is the ‘if…else’ statement in Python? Give an example.
3.  What do you mean by ‘nested if’ statements in Python? Explain with the help of an example.
4.  Write a program in Python to check if the given number is even or odd.

# [CHAPTER 5](#toc.xhtml_c05)

# [Loops in Python](#toc.xhtml_c05)

In the last Chapter, we demonstrated how to write conditional expressions in Python. Now, in this chapter of the book, we will learn how to write loops in Python.

Loops are essential constructs of programming languages. Loops provide an excellent approach for executing a code block multiple times without writing the same code multiple times.

# [Structure](#toc.xhtml_s70a)

In this chapter, we will discuss the following topics:

*   Loop construct in Python
*   ‘For’ loop
*   ‘While’ loop
*   ‘Nested’ loop
*   ‘Else’ statement with loop
*   Loop control statements
    *   break
    *   continue
    *   pass

# [Objectives](#toc.xhtml_s71a)

After studying this chapter, you should be able to:

*   Understand and implement loop constructs in Python.
*   Use ‘for’, ‘while’, and ‘nested’ loop programming constructs in Python.
*   Work with loops control statements—break, continue, pass, and exit.

# [Loop construct in Python](#toc.xhtml_s72a)

When we must execute a block of code repeatedly fixed multiple times, we can use the Loop construct to avoid repeating the same code multiple times. For example, to print the title of this book, *Data Analysis with Python* ten times, one approach is to; use the print function ten times, but it is not an efficient way for this problem. So, instead of printing the print function ten times, we can use a looping construct here.

# [Types of loops in Python](#toc.xhtml_s73a)

The following are the types of loops in Python:

1.  **‘While’ loop in Python**

    In a ‘while’ loop, the first/expression is evaluated, and then it executes the loop’s body until the condition is True.

    **Syntax:**

    `while expression or test condition:`

    `body of loop (statement(s))`

    **Example 1**: The following snippet demonstrates a simple while loop to print the numbers from 1 to 5:

    ![](images/Figure-5.1.jpg)

    **Figure 5.1:** while loop example

    In the preceding example, we have four parts—the first one is the starting point of the loop (i.e., line#1 i=1), the second loop condition indicates how long we must repeat the loop for, the third part shows which action needs to be performed at each iteration of the loop, i.e., in the preceding example it is printing the value of variable i, and the fourth part is increasing/decreasing value of the loop variables, in the preceding example, we are increasing the value of i with 1 step forward. Thus, this while loop is executed and the number from 1 to 5 is printed.

    **Example 1**: Let us see another example. In the following example, we need to tag even or odd for the numbers from 1 to 10:

    ![](images/Figure-5.2.jpg)

    **Figure 5.2:** The ‘while’ loop, tagging whether the number is even or odd

    In this example, we have initialized variable **`num`** with value one, and then put the while loop condition to repeat the loop till **`num <=10`**. In the action part, we have the logic to check whether the number is even or odd. So this way, we have printed the number 1 to 10 with a tag of even or odd.

2.  **‘For’ loop in Python**

    Generally, the use of ‘for’ loop in Python is iterating over the sequences (List, Tuple, Set, Strings, and range ()). Like other programming languages, ‘for’ loop in Python is not as typical as it is in those. It will execute and the loop body (Python statement(s)) for each element of the Python sequence.

    **Syntax:**

    `for loop_var in Python_sequence:`

    `body of loop (Python statement(s))`

    Let’s see the following example that demonstrates the ‘for’ loop:

    ![](images/Figure-5.3.jpg)

    **Figure 5.3:** An example of ‘for’ loop

    Let’s understand the preceding example. In this code, we have given a list of numbers from 1 to 10, now, we need to print all the numbers from this list with a tag, even or not. In line 6, we have used ‘for’ loop and ‘traversed’ over the list one by one using the **`in`** keyword. After that, we apply the action block to check whether the number present in the list is even or odd. So, this loop will be repeated until it traverses over all the elements of the list.

3.  **‘Nested’ loop in Python**

    Writing a loop within another loop is known as a nested loop. The following are examples of the nested loop. We can write a ‘while’ loop inside another ‘while’ loop, ‘for’ loop inside another ‘for’ loop, ‘while’ loop inside another ‘for’ loop, or vice versa.

    It is recommended not to use more than 2-3 levels of the loop as that would be more difficult to read and to maintain the code.

    **‘Nested while’ loop**

    The ‘while’ loop executes a block of code repeatedly until the condition is TRUE, the following is the example for the same:

    ![](images/Figure-5.4.jpg)

    **Figure 5.4:** Nested while loop example

    The preceding coding snippet has demonstrated the ‘nested while’ loop here. We printed the table of 2 using the ‘nested while’ loop.

    **‘Nested for’ loop**

    The ‘for’ loop needs some iterable (a sequence object like Lists, tuples, dictionaries, sets, etc.). This way, it can help to iterate over the sequence and apply the compatible function over the elements of iterable. In the following example, we are adding each element of **`numlist_1`** to **`numlist_2,`** and printing the result.

    ![](images/Figure-5.5.jpg)

    **Figure 5.5:** Nested for loop example

    This coding snippet demonstrates the ‘nested for’ loop. The example above for a loop at line 10 is the inner ‘for’ loop of the ‘for’ loop mentioned at line 8.

# [Else clause with loops](#toc.xhtml_s74a)

In Python, we can use the else statement with loops. The else block will be executed once the loop is typically complete without a break.

![](images/Figure-5.6.jpg)

**Figure 5.6:** An example of the ‘else’ clause with the ‘while’ loop

In this example, the kiwi is not in the fruits’ basket and the loop completes typically, so this ‘else’ got executed. If we search for grapes and that can be found in the basket, it will break the loop and the else block will not be executed, see the following example:

![](images/Figure-5.7.jpg)

**Figure 5.7:** else clause with for loop example

In this example, this time loop is not completed typically (not exhausted completely; it breaks before completing), so, this time, the ‘else’ part is not executed. This way, it is clear that if we use ‘else with’ loop, that block will be executed only if the loop is exhausted completely.

# [Loop control statements](#toc.xhtml_s75a)

Loop control statements provide the facility to control the flow of a loop. For example, to terminate the loop or to skip the loop execution, and so on. Python has the following loop control statements:

1.  **break**

    It is used to break or terminate the loop. It will end the loop’s execution and pass the execution control to the following statement in the program:

    ![](images/Figure-5.8.jpg)

    **Figure 5.8:** Using ‘break’ with the loop

    In this coding snippet, when the value for the fruit variable is updated with Apple, it immediately breaks the loop.

2.  **continue**

    It is used to skip the current iteration. It ignores the loop’s current iteration, gives the execution control to the very first line of loop construct, and continues from the next iteration of the loop.

    ![](images/Figure-5.9.jpg)

    **Figure 5.9:** Using ‘continue’ with the loop

    In this coding snippet, when the value for the fruit variable was updated with Apple, it skipped the current state (not printed Apple), and continued with the next one (Orange).

3.  **pass**

    In Python, the pass statement does nothing, while it is a valid logical statement. Whenever you need to write some logical statements but you want nothing to execute, use pass. Generally, the pass is used in some functions in the body, which we want to write in the future. Pass is not like a comment, as the interpreter ignores the comments while it is not incase of the **pass** keyword it means do nothing.

    ![](images/Figure-5.10.jpg)

    **Figure 5.10:** Pass keyword

    The coding snippet shows that when the value for the **`fruit`** variable is updated with Apple, it activates the pass and does nothing; otherwise, it falls under ‘else’ block and executes the **`print()`** function.

**Note: The pass can also be used in ‘if…else’ constructs in the function’s body.**

# [Conclusion](#toc.xhtml_s76a)

In this chapter, we learnt how to work with loops in Python. We also got familiar with the different types of loops (for and while) with the loop control statements—break, continue, and pass.

In the next chapter, we will demonstrate how to write and work with functions in Python, an essential construct of any programming language.

# [Questions](#toc.xhtml_s77a)

1.  What is the benefit of loops in programming?
2.  What is the difference between ‘for’ and ‘while’ loops?
3.  What is range() function?
4.  When should we use ‘else’ clause with a loop?
5.  What is pass, break, and continue statements in Python?

# [CHAPTER 6](#toc.xhtml_c06)

# [Functions and Modules in Python](#toc.xhtml_c06)

In the last chapter, we learned about loop and control statements in Python, which helps if we want to execute the same code multiple times.

Now, in this chapter, we will learn an essential construct of Python that is *function*. The function helps to write readable and reusable code. Writing task-specific function code is easy to maintain and is reusable. For example, suppose we need to write the same functionality multiple times instead of writing the same code block numerous times. In that case, it is better to write a function for that and call it whenever needed.

As we move forward with this chapter, we will learn essential concepts and ways to use the function in Python.

# [Structure](#toc.xhtml_s78a)

In this chapter, we will discuss the following topics:

*   Defining a function
*   Using a function
*   Passing the arguments in function
*   Lambda function
*   Map, filter, and reduce in Python
*   Module in Python

# [Objectives](#toc.xhtml_s79a)

After studying this chapter, you should be able to:

*   Understand and implement Python functions.
*   Understand various types of arguments.
*   Understand what lambda function is and its use.
*   Understand the use of functions **`map()`**, **`filter(),`** and **`reduce()`**.
*   Understand the module in Python and its use.

# [Defining a function](#toc.xhtml_s80a)

In general, a function is a block of code with statements written to perform a specific task. Functions make the code reusable and modular, making the code easy to read, manage, and maintain. The function will execute when they get a function call.

**Syntax:**

**`def yourFunctionName(input_parameter(s)):`**

**`“””function doc string”””`**

**`statement(s)`**

**`return returning_expression`**

The following is the coding snippet to demonstrate the defining and calling function.

![](images/Figure-6.1.jpg)

**Figure 6.1:** myPythonFunction()

Here, in this example, we have defined a Python function **`myPythonFunction()`** with the help of keyword **`def`**, and line 2 and 3 is the function body (in this part, we are supposed to write our action or the logic we want to perform when this function is going to be called. In line 7, we have called this function using its name with open and closed parentheses, meaning **`myPythonFunction()`**. So, when program control comes at this line, it will invoke the function and immediately trigger the function action/task mentioned in the function body.

# [Parameter(s) and argument(s) in a function](#toc.xhtml_s81a)

In a function, parameter(s) is a variable mentioned inside the parentheses while defining a function but argument(s) is the value passed while making a function call to invoke the function.

# [Types of arguments](#toc.xhtml_s82a)

In Python, we have the following types of arguments:

1.  **Positional arguments (required)**: Positional arguments or required arguments must follow the positional order; also, the number of arguments must be the same as per the definition of the function. The following is the coding snippet to demonstrate how to use positional argument:

    ![](images/Figure-6.2.jpg)

    **Figure 6.2:** Positional arguments

    In this example, argument 10 and 30 are the positional arguments, meaning they will assign the parameters to position, i.e., in this example, 10 will be assigned to a, and 20 will be assigned to b. If we change the positions, meaning, if we call the function like **`divisionOfTwoNumbers(30,10)`**, then we will get different output so that it will be 30/10 =3.0\. Another observation at line 3 is that we can see a **`return`** keyword, this is a keyword used to return the outcome of the function.

    **Note: It is necessary to pass all arguments for all positional parameters defined in the function. For example, if we call function divisionOfTwoNumbers(10) will cause an error.**

2.  **Keyword arguments**: The keyword argument is a way to pass the information into a function as *key=value pairs;* where the parameter name defined in the function’s definition is a Key. Unlike the positional arguments with keyword arguments, it is not necessary to follow the orders to their definition. Given below is the coding snippet to demonstrate the same concept:

    ![](images/Figure-6.3.jpg)

    **Figure 6.3:** Keyword arguments

    Here in this example, we can see that we used keywords a and b with their values, while calling the function, so we don’t need to bother about their positions.

3.  **Default arguments**: Default arguments assume a predefined default value when the argument is not given while calling a function. We can overwrite the default argument by providing the value at the time of calling the function.

    ![](images/Figure-6.4.jpg)

    **Figure 6.4:** Keyword arguments

    In this example, we have used 10 as a default value for parameter b, so in this case, if we do not pass any argument for b, it will take 10 as a default value. But if we give any argument, it will overwrite the default value.

4.  **Variable-length/Arbitrary arguments**: Sometimes, we don’t know the number of arguments passed into the Python function. Python has a variable-length argument passing option to handle such a situation. In the positional variable-length argument, we define a function with asterisk (*) before the parameter name. We define a function with two asterisks (**) before the parameter name for the keyword variable-length argument.

    **Syntax:**

    **`# Positional variable-length function`**

    **`def yourFunctionName(*args):`**

    **`“””function doc string”””`**

    **`statement(s)`**

    **`return returning_expression`**

    **`# Key-Word variable-length`**

    **`def yourFunctionName(**kwargs):`**

    **`“””function doc string”””`**

    **`statement(s)`**

    **`return returning_expression`**

    *   **Positional variable-length arguments**

        Given below is the coding snippet to demonstrate the positional variable-length argument:

        ![](images/Figure-6.5.jpg)

        **Figure 6.5:** Positional variable length arguments

        In this example, we have defined **`*args`** as a parameter in the function. We will pass 1,11,111,1111 as multiple arguments, we can even pass more, and at last it will calculate the sum of them as defined in the function’s body.

    *   **Key-word variable-length arguments**

        Given below is the coding snippet to demonstrate the positional key-word variable-length argument:

        ![](images/Figure-6.6.jpg)

        **Figure 6.6:** Key-word variable length arguments

        In this example, we have used **`**kwargs`** as a parameter for the function and passed the multiple key-value pairs as arguments at the function’s call time.

# [Lambda function/anonyms function in Python](#toc.xhtml_s83a)

In Python, lambda functions or anonymous functions do not have a formal function definition. We can write a lambda function using the **`lambda`** keyword.

**Syntax:**

**`lambda input_parameters: function_expression`**

Let us see the following example for the lambda function:

![](images/Figure-6.7.jpg)

**Figure 6.7:** Lambda function

In this example, we used a lambda function to add two numbers.

# [The map(), filter(), and reduce() functions in Python](#toc.xhtml_s84a)

In Python, mostly, we use the lambda function with **`map()`**, **`reduce()`**, and **`filter()`** functions to manipulate the elements of iterables (list, tuple, and so on) by using some specific function.

1.  **`map()`**

    This **`map()`** function will execute the specific function using each iterable element.

    **Syntax:**

    **`map(some_function,iterables)`**

    ![](images/Figure-6.8.jpg)

    **Figure 6.8:** map()

    We print the squad values for the list elements using the **`map()`** function in this example.

2.  **`filter()`**

    This function applies some Python function on all elements of an iterable and gives a filtered list of values, for which specified function returns ‘True’.

    **Syntax:**

    **`filter(some_function,iterables)`**

    ![](images/Figure-6.9.jpg)

    **Figure 6.9:** filter ()

    We filter out the odd numbers from the list and print only even numbers in this example.

3.  **`reduce()`**

    This function is a folding function; that means it takes a sequence or iterable and applies the specified position on a sequential pair of sequence values in a rolling fashion and gives a cumulative computed value as a result. For example, suppose we want the total sum from a list of numbers.

    To use the **`reduce()`** function, we need to import the **`functools`** module as this function is for the **`functools`** module. We will see the Python module and learn how to use them in detail, in the upcoming topic. To use any function from a Python module, first, we need to import that and only then can we use that.

    **Syntax:**

    **`# to use reduce() function we need import functools module`**

    **`import functools`**

    **`reduce ( some_function, iterables[, initial])`**

    ![](images/Figure-6.10.jpg)

    **Figure 6.10:** reduce()

    Here in this example, first, we import the **`functools`** module as **`reduce()`** function belong to this module. We get the total sum of the series using **`reduce()`** function.

**Note:**

1.  **We can do all the stuff done by these functions (map, reduce, and filter) using Python loops, which is not recommended to handle such cases.**
2.  **We have used the lambda function with the map, reduce, and filter functions in the example above, but we can also pass a formally defined function name instead of the lambda function.**

# [Python modules](#toc.xhtml_s85a)

Python modules are the Python code files with the **`.py`** extension, which contains Python code blocks and statements.

Modulus helps to logically organize Python code-specific modules, which also increases the code readability.

Python has various built-in modules like the system module, OS module, RE, and so on. In the previous topic, while we’re doing an example of the **`reduce()`** function, we have used the **`functools`** module to access and use the **`reduce()`** function.

Not only can we use the built-in function, but we can also create and use our custom Python modules. In the next part of this chapter, we will see how to create and use custom Python modules.

# [How to create and use Python modules](#toc.xhtml_s86a)

In this section of the chapter, we will see how to create and use Python modules.

# [Creating a Python module](#toc.xhtml_s87a)

The simplest way to create a custom module in Python is to create a file with Python code and put it with **`.py`** extension; for example, to create a module with the name **`mypythonmodule`**, you need to create a **`mypythonmodule.py`** and write the required Python code inside this file.

Given below is the **`mypythonmodule.py`** custom Python module with **`trafficLightAction()`** and **`vehicleSpeedCheck()`** functions. We have created our first Python module. Next, we need to use this module in our current code.

**`mypythonmodule.py`**

![](images/Figure-6.11.jpg)

**Figure 6.11:** Custom python module python script

**Using a Python module**: Using the import statement, we can import the other modules in the current Python code, and then use functions from the imported module. There are various ways to write the import statements; the following are some of them:

**Import statement**: We need to use the import statement to import any other module in the current Python code. The following are the variations in writing import statements. We can choose any of them according to requirements.

1.  **`Import module_name`**: This will import the complete Python module with all its functions.

    ![](images/Figure-6.12.jpg)

    **Figure 6.12:** import module

    In this example, we used the keyword import to import the custom module **`mypythonmodule`**.

2.  **`import module1[, module2, module3…]`**: This way, we can import more than one modulus in one statement.

    ![](images/Figure-6.13.jpg)

    **Figure 6.13:** Import multiple modules

    We imported two Python built-in modules in this example and used their functions.

3.  **`import module_name as some_alias`**: In the first example, everywhere we use the imported module function, we have to give the complete name of the module rather than the function name (**`mypythonmodule.` `vehicleSpeedCheck()`**). If we need to change some directory structure of the modules, then we need to go and change it everywhere in code, which is not a good practice, so to solve this problem, we can create an alias while importing a module and then we can use that alias as the module name.

    ![](images/Figure-6.14.jpg)

    **Figure 6.14:** Import module with alias

    In this example, we have an import module with the alias **`mypymod`**. This is another way to import modules. Alias name makes it easy to read.

**From… import and from… import * statements**: Using the ‘from….import’ statement, we can import specific objects from the module, and ‘from…import *’ will import all objects from the imported module.

In the following example, we have imported **`trafficLightAction`** and **`vehicleSpeedCheck`** functions from our custom module.

![](images/Figure-6.15.jpg)

**Figure 6.15:** An example of from…import …

This is the most recommended way to import the modules and their functions; we are not supposed to import all functions from a module that causes unnecessary memory consumption.

**Note: While importing the objects from other modules, importing only the required attributes is always recommended. Never use import all kinds of statements. This will cause more memory consumption.**

# [Conclusion](#toc.xhtml_s88a)

In this chapter, we have seen how to write a function in Python and the various ways to call and pass the arguments to a function. Also, get familiar with a Python module and how to use them, a custom module, and built-in modules.

In the next chapter, we will demonstrate how to read and write a file in Python.

# [Questions](#toc.xhtml_s89a)

1.  Why do we need functions in Python?
2.  What is a lambda function? Write a lambda function for adding two numbers.
3.  What is the difference between parameter and argument?
4.  What is the use of map (), reduce (), and filter () functions? Explain with a suitable example.
5.  What is the Python module?
6.  How can we import and use the other module’s function in another program? Explain with a suitable example using the Python code.

# [CHAPTER 7](#toc.xhtml_c07)

# [Working with Files I/O in Python](#toc.xhtml_c07)

In the last chapter, we learned about Python functions and modules that help write the Python code in a more reusable and modular way. In day-to-day work, it is a widespread need to read the information from text files and write the data into those files to store them for future purposes or further downstream processing. Python has provided various methods and functions to work with file handling. So, in this chapter we will cover how to read, write, and manipulate files in Python.

# [Structure](#toc.xhtml_s90a)

In this chapter, we will discuss the following topics:

*   Opening a file and its various modes
*   Reading the file’s content using multiple functions
*   Important I/O functions of a file in Python
*   Writing the content into a file

# [Objectives](#toc.xhtml_s91a)

After studying this chapter, you should be able to:

*   Understand how to open a file
*   Understand the various file opening modes
*   Know the important I/O functions of a file
*   Write the content into a file

# [Opening a file in Python](#toc.xhtml_s92a)

To open a file with Python, we will have an **`open()`** function, which we will use to open a file.

**Syntax**:

**`fle_object = open(<file_path>,<file_mode>)`**

Here, **`<file_path>`** is the file name which we want to open (**`python_wiki.txt`**) if the file is present in the current directory of Python code, else, we need to give a full path starting from the root folder.

And **`<file_mode>`** is the mode in which the file has been opened, like **`r`** for reading, **`w`** for write, **`a`** for append, and so on. Given below is a list of various file modes:

| **File Mode** | **Description** |
| R | Read-only mode opens a file for reading. |
| W | Write-only mode opens a file for writing the content. The existing file will be overwritten, but it will create a new file if it does not exist on a specified path. |
| X | EXCLUSIVE mode opens a file for exclusive creation. If the file already exists, the operation fails. |
| A | Append mode opens a file for appending at the end of the file. It also creates a new file if it does not exist. |
| T | Text mode opens in text mode. |
| B | Binary mode opens in a binary way. |
| + | Update mode opens a file for both reading and writing. |

**Table 7.1:** Various file modes

The following is a coding snippet to demonstrate how to open a file using the Python method:

![](images/Figure-7.1.jpg)

**Figure 7.1:** Open file

Let’s understand the given coding snippet. Here, in this piece of code at line 4, we have defined a variable named **`input_file_path`**, which contains the full path of the file. In this example, only the filename (**`python_wiki.txt)`** is given, so the programme will try to check in the current directory for this file. In case your file is not in the current directory, you can give an absolute path for this. In line 7, we used the **`open()`** function by passing the file path with the mode of working (**`r`** for reading mode only) and created an object assigned to the variable **`file_object`**. In line 13, we used the invoked closed method (**`file_object.closed`**), so if the file connection is open, it will return ‘False’ else ‘True’. In our case, we can see that the output for this is False, which means that the file connection is active and ready to use. At line 16, we are printing in the mode of file operation using the model method, and we can see it returned **`r`**, which is correct as we have opened this connection with **`r`** mode.

# [Closing a file in Python](#toc.xhtml_s93a)

After completing the work with the file object, we are supposed to close the file-object connection to release the resources. You will not get any error if you don’t close the file connection, but that is not recommended. To close the file connection, we have the **`close()`** method.

As it is always recommended to close the file connection after use, the following example demonstrates how to close active file connections:

![](images/Figure-7.2.jpg)

**Figure 7.2:** Closing the file

In this example, we can see that at line 3 we used the **`close()`** function to close the file connection. And now, if we check the connection status for the file, we should see that it is closed, as shown in line 7, which returned ‘True’, indicating that the file is closed.

There is another way to open a Python file using the “with” clause, where it will automatically close the file connection once after its use. So, you do need to explicitly close the file connection. The snippet given below shows how to open a file using the “with” clause.

![](images/Figure-7.3.jpg)

**Figure 7.3:** Closing the file

In this example, we used another approach to open a file, which has a ‘with’ clause, so in this approach, you don’t need to bother about closing the file explicitly. If you are using this method to open a file, close the file connection automatically and destroy the file object once you are done with the file operation programme. We can confirm the same by seeing the output for this coding snippet. At line 8, you can see that, we have printed the file object connection status, and we are getting ‘True’ for closed, so it is confirmed that with this approach closing the connection is automatically taken care of.

So, we always recommend using this approach.

# [Reading the content of a file in Python](#toc.xhtml_s94a)

In Python, to read the file, we need to open a file that will give the file object and then use the appropriate method to **`read()`**, **readline()**, or **`readlines()`** according to our needs.

Given below is a text file that we will use to demonstrate other concepts:

![](images/Figure-7.4.jpg)

**Figure 7.4:** python_wiki.txt

Let’s see the following functions that are used to read data from a text file:

*   **read():** it reads the data character-wise. If we pass the argument (number of characters to read) to this function, it will read a specified number of characters from the file. But in default, it will read all the characters from the file. The following snippet is the code that demonstrates reading the file’s data using the **`read()`** function.

    ![](images/Figure-7.5.jpg)

    **Figure 7.5:** read() function

    In this example, we have used the **`read()`** function to read the data from an input file. We have given 50 as argument value in reading () function, which means it will read only 50 characters from the starting of the file pointer. We can see the same in the output which has printed the data.

*   **`readline()`**: This method will read the current line from the file. The following is a snippet of a code that demonstrates reading the file’s data using the **`readline()`** function:

    ![](images/Figure-7.6.jpg)

    **Figure 7.6:** read() function

    In this example, we have used the function **`readline()`** to read the data from the file. As we have discussed, the **`readline()`** function reads the first line from the file pointer, and we can see the output of the same with **`print(data)`**.

*   **`readlines()`**: It gives a list of all the lines from a file. The following is a snippet of a code that demonstrates reading the data from the file using the **`readlines()`** function.

    ![](images/Figure-7.7.jpg)

    **Figure 7.7:** readlines() function

    This example shows that it used the **`readlines()`** function to read the data, which reads, streams, and returns the list of lines.

# [Writing the content into a file in Python](#toc.xhtml_s95a)

Python has a **`write()`** function; we can write the content into a file using this function. First, we need to create a file object using **`open()`** with the correct mode (**`w`**, **`a`**, and so on.); after that, we can pass the content string on the writing function to write the data into the file. In the following example, we will first write some content to a file and then read the same file to verify if the data has been correctly written into the file.

The following is the snippet of a code that demonstrates writing the data onto the file:

![](images/Figure-7.8.jpg)

**Figure 7.8:** write() function

We used the open function with mode **`w`** (write mode) and the **`write()`** to write the information onto the file.

Following is the file that the previous example has produced:

![](images/Figure-7.9.jpg)

**Figure 7.9:** Output file with written data

Following is the coding snippet to read the previously written file:

![](images/Figure-7.10.jpg)

**Figure 7.10:** To read the output file

In this example, we read the file **`output_file.txt`** using the **`read()`** function.

# [Conclusion](#toc.xhtml_s96a)

In this chapter, we learned how to work with file I/O in Python, the various ways to read the file, like **`open()`** and with clauses, and we also learned how to write information onto an external file. We have also become familiar with the various modes of opening a file.

Now, we have enough Python programming knowledge to learn data analysis using Python tools.

In the next chapter, we will learn the various data analysis concepts and their tools.

# [Questions](#toc.xhtml_s97a)

1.  Write the pseudo code to read the file (emp.txt) in Python.
2.  Write the pseudo code to write the “Data Analysis using Python” string to file “DataFile.txt”.
3.  What are the different modes to open a file?
4.  What is the benefit of using ‘with’ open clause when we need to open the file?
5.  Explain the functionality of read(), readline(), and readlines() methods.

# [CHAPTER 8](#toc.xhtml_c08)

# [Introducing Data Analysis](#toc.xhtml_c08)

In the previous chapter, we learned how to work with file I/O with Python. We have gone through various hands-on examples of reading and writing files using Python. So far, we have learned most of the essential building blocks of core Python programming, which is the elementary prerequisite in learning data analysis using Python.

The current age is the age of data, and data is increasing rapidly day by day. For any data-driven business, it is essential to get good insights into its data to make improved decisions. So, it is necessary for anyone who wants to learn data analysis to understand fundamental concepts and methods.

This chapter will build up an understanding of the basic concepts of data analysis, which will help you understand what data analysis is and the basic steps that need to be followed to get it done correctly.

# [Structure](#toc.xhtml_s98a)

In this chapter, we will discuss the following topics:

*   What is data analysis?
*   Data analysis versus data analytics
*   Why do we need data analysis?
*   Types of data analysis
*   Process flow of data analysis
*   Types of data
*   Tools for data analysis in Python

# [Objectives](#toc.xhtml_s99a)

After studying this chapter, you should be able to understand the following:

*   Definition of data analysis and why it is essential in business
*   What is the process flow of data analysis and its fundamental concepts?
*   Different types of data and the various tools needed to perform data analysis work

# [What is data analysis](#toc.xhtml_s100a)

Different data scientists and data analysts have different views on data analysis definition. But, in general, we can say that *Data analysis is the process of discovering useful information from the raw data to empower data-driven business decisions*.

As per Wikipedia – *Data analysis is a process of inspecting, cleansing, transforming, and modeling data with the goal of discovering useful information, informing conclusions, and supporting decision-making*.

Link to Wikipedia: **[https://en.wikipedia.org/wiki/Data_analysis](https://en.wikipedia.org/wiki/Data_analysis)**

If we look at the implementation or working view of data analysis, it is a process of some sequential steps; by applying those, we will discover the insights from the raw data.

# [Data analysis versus data analytics](#toc.xhtml_s101a)

Data analysis and analytics are often used interchangeably in the current world, so are they identical? The answer is no, and they have different meanings. The dictionary meaning of both terms are as follows:

**Data analysis**: It is a detailed examination of the elements or structure of something.

**Data analytics**: It is a systematic computational analysis of data or statistics.

Data analysis is a subpart of data analytics, and it is a process of collecting, transforming, and examining the data to uncover profound insights of the data. We analyze the past data to understand the contributing factors or reasons behind some activities that have already occurred. In contrast, data analytics uses the outcome of data analysis and goes to the next level of analysis. It uses compressive computational models to analyze data at the next level, predicting future possibilities.

In simple words, data analysis gives insight into what happened or the current trend; however, data analytics provides insight into what may happen in the future.

# [Why data analysis?](#toc.xhtml_s102a)

Now we clearly understand the definition of data analysis and how data analysis differs from data analytics. However, one question remains: Why do we need data analysis?

If we see in our lives, we often do data analysis knowingly or unknowingly to make day-to-day decisions. For example, to purchase any product from the e-commerce site, often, we see the previous customer’s ratings and feedback on that product. Then, after analyzing product rating, feedback, and other factors, we buy a new product.

In the previous example, we review and analyze the available data related to our interest and then decide that this is nothing but a simple data analysis.

Similarly, data analysis helps organizations make better decisions and make their business more profitable.

So, we can say that data analysis is the backbone of any data-driven business decision.

# [Types of data analysis](#toc.xhtml_s103a)

In general, there are four types of data analysis. The following are the details and examples for those various types of data analysis:

# [Descriptive data analysis](#toc.xhtml_s104a)

Descriptive analysis is one of the most common and primary forms of data analysis. Descriptive data analysis is helpful to find the “*what is/has happening/happened?*” in business. Usually, we take the help of descriptive data analysis to track the **Key Performance Indicators** (**KPIs**), sales profit/loss, and so on. Example: publishing weekly sales report.

# [Diagnostic data analysis – (Why something happened in the past?)](#toc.xhtml_s105a)

Diagnostic data analysis helps find out the “*Why did something happen*?” Once we get the report of what happened from descriptive analysis, diagnostic data analysis helps us understand which factors caused something to happen. It has more complexities than descriptive analysis.

**Example**: analyzing the reasons/factors for fewer sales in the previous year.

# [Predictive data analysis – (What can happen in the future?)](#toc.xhtml_s106a)

Predictive data analysis is used to forecast or predict what can likely happen by analyzing the historical data, which helps us understand “*what will probably happen in the future*?“ For example, by analyzing the past years of sales reports, it is possible to predict the coming year’s sales, but this task does not come easily. It is needed in advanced data analysis and **Machine Learning** (**ML**).

**Example**: predicting the unemployment ratio for upcoming years.

# [Prescriptive data analysis – (What actions should I take?)](#toc.xhtml_s107a)

Predictive analysis is not always sufficient to make improved business decisions; instead, we need corrective actions to improve decisions. For that, prescriptive data analysis comes into the picture. Prescriptive data analysis uses the outcomes of all the data analysis. It will help find the “*what action should be taken?*” to counter a problem or predicted problem. So, it prescribes the action(s) as a solution to counter the specific situation. It needs advanced machine learning and real-time artificial intelligence.

**Example**: Dynamic pricing of taxi fares depends on demand, weather, and social conditions.

# [Process flow of data analysis](#toc.xhtml_s108a)

Now, you are clear about data analysis and its types. Next, let’s see the various steps we need to follow in data analysis. The following are the different steps in the data analysis process:

![](images/Figure-8.1.jpg)

**Figure 8.1:** Data Analysis Process flow

# [Requirements: gathering and planning](#toc.xhtml_s109a)

In the requirement gathering step, we understand the problem statement and set the goals for the data analysis task. Here, we try to get answers to the following questions:

Why do we need data analysis? What is the business domain of the problem statement? What type of data analysis should we apply? What data do we need to deal with? What are the possible challenges/gaps with data? And how to overcome those?

So, this phase is for understanding/brainstorming the problem statement and its domain and then creating/planning the roadmap for the data analysis process.

# [Data collection](#toc.xhtml_s110a)

In this step, we will collect data from different sources (From the web, some transactional systems, data from users in flat files or data from sensors or machines, and so on). In data collection, only collecting the data is not enough, but the timing of data (at which time and how frequent) is also essential. So, always consider this point while going for the data collection step.

# [Data cleaning](#toc.xhtml_s111a)

The data collected at the data collection step is raw; it may have some corrupt, irrelevant, or dirty data. For example, it may have white spaces, quotes, inconsistencies, corrupted records, or some part/records of that collected data that are irrelevant to our problem.

So, here, we will detect and remove the corrupted, inaccurate, and irrelevant data from the collected raw data set and build a cleaner subset from that.

# [Data preparation](#toc.xhtml_s112a)

Here, at this data preparation step, we manipulate the data and add the required derived variable (columns/fields) to make it ready for accurate and consistent data analysis. For example, suppose we have a user’s contact number with the country code (like +91-1234567890); now, if we split this into two columns, **`contact_number`** (124567890) and **`country`** (India), here, the country is a derived column.

# [Data analysis](#toc.xhtml_s113a)

We will analyze previously prepared data by following the finalized approach and plan, which we decided at the requirements gathering and planning step. Here, we do data analysis with the help of a data analysis framework, tools, and utilities like Excel, R, SAS, Python, Hadoop, Spark, and so on.

# [Data interpretation and result summarization](#toc.xhtml_s114a)

This is where we will interpret the results from the data analysis step and build the conclusion by summarizing the findings.

# [Data visualization](#toc.xhtml_s115a)

Data visualization is the final step. Here, we will represent our findings and conclusion graphically with the help of an appropriate visual plot, like Bar Charts, Histograms, Pie charts, and so on.

Also, we must communicate the data analysis insights in Reports/Dashboards with the higher management for their review and information.

# [Type of data](#toc.xhtml_s116a)

It is essential to understand the different data types for data analysis. Based on the organizing structure of data, we can categorize the data into three classes as follows:

# [Structured data](#toc.xhtml_s117a)

Structured data have a fixed, predefined, and consistent structure. This type of data is most effective for analysis. For example, relational data is organized in rows and columns.

# [Semi-structured data](#toc.xhtml_s118a)

Semi-structure has a partially defined structure. Though it does not have entire relational data, it is manageable to understand the data structure and process. For example, CSV data, JSON data, XML data, and so on.

# [Unstructured data](#toc.xhtml_s119a)

Unstructured data means there is no predefined structure of the data. This is a bit complex to process and store, and we need some advanced capacity, tools, and methods to analyze and process such data. For example, pdf, image, text log, audio/video data, and so on.

# [Tools for data analysis in Python](#toc.xhtml_s120a)

Python has many libraries for data analysis, data visualization, and data modeling like IPython, Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn, NLTK, Keras, TensorFlow, and so on. All are not in scope for this book, but some are common and used by the data science and data analytics community.

# [IPython](#toc.xhtml_s121a)

IPython is a web-based interactive shell notebook for several programming languages but is mainly used with Python to write, test, and execute the Python programme to analyze and visualize the data.

# [Pandas](#toc.xhtml_s122a)

Pandas is a trendy data analysis and data exploration library that provides a structured representation of data. It helps to do data manipulation, cleansing, aggregation, merging, and so on effortlessly.

# [NumPy](#toc.xhtml_s123a)

NumPy is a fundamental library for doing array and vector-based mathematical operations.

# [Matplotlib](#toc.xhtml_s124a)

Matplotlib library is a vastly used data visualization library. It helps us represent the data in various visual graphs, such as line plots, bar charts, histograms, etc.

# [Conclusion](#toc.xhtml_s125a)

In this chapter, we have developed our understanding of the data analysis concepts. We have learned what data analysis is and how essential it is to make data-driven decisions. We have seen different data analytics types and the different steps in the data analysis process.

Also, we learned about the three types of data and got some ideas on different data analysis tools.

The following chapters will explore the data analysis library Pandas with good hands-on examples. Pandas is a prosperous Library in terms of methods and features for doing data analysis, so it is essential to learn if we want to do data analysis using Python.

# [Questions](#toc.xhtml_s126a)

1.  What is data analysis, and why is it important?
2.  What are the different types of data analysis?
3.  List some Python libraries that help in the data analysis task.
4.  What are the different types of data based on their organizing structures?
5.  What are the different steps in the data analysis process?

# [CHAPTER 9](#toc.xhtml_c09)

# [Introducing Pandas](#toc.xhtml_c09)

In the previous chapter, we have learned about the fundamentals of data analysis, like what is data analysis, its types, and the different steps to perform a data analysis task. Also, we got a brief introduction to the data analysis tools/utilities in Python. Having a good understanding of all these concepts is very important and helpful to perform any data analysis task.

This chapter will explore a wildly used data analysis library, pandas, in-depth. It makes data analysis in Python easy and has a rich collection of features and functions.

# [Structure](#toc.xhtml_s127a)

In this chapter, we will discuss the following topics:

*   What is pandas?
*   Why use pandas?
*   Pandas data structure
*   Creating pandas’ data frame using Python collections
*   Importing the data from external files into pandas’ data frame
    *   Importing the data from a CSV file
    *   Importing the data from an Excel file
    *   Importing the data from JSON file
*   Exploring the data of a DataFrame
*   Selecting and filtering the data from DataFrame
*   Data cleaning in pandas DataFrame
    *   Handling duplicate data
    *   Handling missing values in data
*   Grouping and aggregation
*   Sorting and ranking
*   Adding/appending row/column in DataFrame
*   Deleting/dropping the row/column from DataFrame
*   Concatenating the dataframes
*   Merging/Joining the dataframes
*   Writing the dataframes content to external files
    *   Writing the CSV file
    *   Writing the Excel file
    *   Writing the JSON file

# [Objectives](#toc.xhtml_s128a)

After studying this chapter, you should be able to:

*   Understand about pandas.
*   Work with pandas’ data structures.
*   Create DataFrame from Python collections.
*   Load data from different external files (CSV, EXCEL, and JSON).
*   Explore, select, and filter the data using pandas’ essential functions.
*   Understand how to handle duplicate data and missing values in DataFrame.
*   Group, aggregate, sort and rank the data.
*   Append and drop the row or column into/from DataFrame.
*   Concatenate, merge, and join the dataframes.
*   Write the dataframes content to external files (CSV, EXCEL, and JSON).

# [Defining pandas library](#toc.xhtml_s129a)

Pandas is an open-source data analysis library for Python.

According to pandas’ official document: **pandas** is an open-source, BSD-licensed library providing high-performance, easy-to-use data structures and data analysis tools for the **Python** programming language.

# [Why do we need pandas library?](#toc.xhtml_s130a)

Why do we need pandas, and how does data analysis make life easy? Let’s solve a straightforward problem with and without pandas to understand this.

Suppose we have been given an input file with employee details like **`emp_name`**, **`emp_salary`**, **`emp_department`**, and so on. Now, we need to find the sum of employees’ salaries for each department (or sum of salaries department wise).

Following are the solutions to solve this problem with two approaches:

1.  The first approach uses core Python programming to solve it without using the pandas library.
2.  In a second approach, we used the pandas library to solve the problem.

If we observe the following solutions, it is self-explanatory that approach one has approximately four times more lines of code than approach two, and approach two will take less time to compute the following solution.

So, now it is well observed that pandas is quite helpful, easy, and fast to perform the data analysis work, compared to core Python programming.

![](images/Figure-9.1.jpg)

**Figure 9.1:** Solution - Without using the pandas library

![](images/Figure-9.2.jpg)

**Figure 9.2:** Output of the Solution - Without using the pandas library

Now, let’s see the solution with the pandas library:

![](images/Figure-9.3.jpg)

**Figure 9.3:** Solution using the pandas library

![](images/Figure-9.4.jpg)

**Figure 9.4:** Output of the solution using pandas library

# [Pandas data structure](#toc.xhtml_s131a)

We will start with a brief, non-comprehensive overview of the data structures in pandas. Given below are the important data structures in pandas:

1.  **Series**

    Pandas series is a one-dimensional array with index labels, more in technical term, these labels are also referred to as axis index. So, in other words, the pandas series is the collection of objects in one dimension with an axis index.

    *   **Creating the pandas series**

        We have the function **`pandas.Series(data,index=index)`** and it can create a pandas series. In the following example, we have created a pandas series from the Python list.

        ![](images/Figure-9.5.jpg)

        **Figure 9.5:** Pandas series

2.  **DataFrame**

    Pandas DataFrame is the data structure with two-dimensional labels, one is axis index (row label), and the second is axis column (column label). We can think of it as a table in SQL where data is organized in rows and columns. DataFrame is the most commonly used data structure of pandas. In the next part of this chapter, we will explore various features and functions of pandas DataFrame.

    *   **Creating pandas DataFrame**

        In pandas library, we have the function **`Pandas.DataFrame(data,index=index,columns=[column(s)])`**, which can be used to create a pandas DataFrame. We have created pandas DataFrame from the Python list and Python dictionary in the following examples:

        If you see in the first example, where we have created DataFrame using Python list, we have passed ‘number’ as a column name (**`Pandas.DataFrame(num_list, columns = [‘number’])`**) but we have not given the indexes as an argument in the function. So pandas automatically assigned the index labels [0,1,2,3,4] to the DataFrame and now we know that if we haven’t passed index labels or column labels, pandas will automatically create them.

        **Coding example(s)**

        Creating the pandas DataFrame from Python list:

        ![](images/Figure-9.6.jpg)

        **Figure 9.6:** Creating the pandas DataFrame from the Python list

        Creating the pandas DataFrame from Python dictionary :

        ![](images/Figure-9.7.jpg)

        **Figure 9.7:** Creating the pandas DataFrame from python Dictionary

# [Loading data from external files into DataFrame](#toc.xhtml_s132a)

Pandas library has various functions to read and load the data from different files into the DataFrame. The following are examples of loading the data from commonly used file formats like CSV, EXCEL, and JSON:

*   **Loading the data from CSV into DataFrame:**

    CSV is the abbreviation of **Comma Separated Values**, so typically, the CSV file contains the common separated values. Given below is the snapshot of a CSV file with a header:

    ![](images/Figure-9.8.jpg)

    **Figure 9.8:** CSV file

    We have the **`read_csv()`** function in the pandas library to create the DataFrame by reading the data from a CSV file. There could be various scenarios working with CSV files; some of them are the following:

    *   CSV file which contains header information
    *   CSV file which doesn’t have header information
    *   Instead of a common separator, there will be some other character separator like the pipe (“|”)

    We will see the hands-on examples for all the above cases.

*   **Loading data from CSV file with a header into a DataFrame**

    The **`read_csv()`** function automatically picked up the first line as header and assigned the column names in DataFrame accordingly. Following is the snapshot of a CSV with a header. Now, we will load data from this file into a DataFrame.

    **Input CSV file snap-shot:**

    ![](images/Figure-9.9.jpg)

    **Figure 9.9:** Input CSV file

    The code snippet is to import/load the CSV file and display the first five rows from DataFrame.

    ![](images/Figure-9.10.jpg)

    **Figure 9.10:** Importing CSV file and creating pandas the frame

*   **Loading data from CSV file without header into a DataFrame:**

    If the CSV file doesn’t have a header, we have to pass header or column details as an argument during calling the **`read_csv()`** function to load the data from CSV to a data frame. The function will be like – **`Pandas.read_csv(<Input_CSV_file_Path>,names = [col1,col2…coln])`**. If neither file has a header nor applies the values to the names keyword, then by default, pandas will assign the first row’s value(s) as a column name(s) to the DataFrame.

    Given below is the snapshot of a CSV file without a header. Now, we will load data from this file into a DataFrame.

    **Input CSV File without header snapshot**

    ![](images/Figure-9.11.jpg)

    **Figure 9.11:** Input CSV file without header

    Given below is the code snippet to import/load the CSV file above and display the first five rows from DataFrame:

    ![](images/Figure-9.12.jpg)

    **Figure 9.12:** Import the CSV file (without header) and create a data frame with a custom head

*   **Loading data from pipe (“|”) separated file into a DataFrame**

    If a flat-file contains data, separated by some other character except comma (“,”), then to load that file into a DataFrame, need to explicitly specify the separator as an argument while calling the **`read_csv()`** function.

    Following is the snippet of a pipe-separated file, now we will load data from this file into a DataFrame:

    **Input file snippet**

    ![](images/Figure-9.13.jpg)

    **Figure 9.13:** Pipe delimited input file

    The code snippet is to import/load the data from the pipe separated file above into a DataFrame and display the first five records.

    ![](images/Figure-9.14.jpg)

    **Figure 9.14:** Importing pipe-delimited input file and creating pandas dataframe

    The following is the output of this code:

    ![](images/Figure-9.15.jpg)

    **Figure 9.15:** Output from example

*   **Loading the data from excel file into DataFrame**

    To load data from a Microsoft Excel file into a DataFrame, we have the **`read_excel()`** function. It will be – **`pd.read_excel(<excel_file_path>,sheet_name=<excel_sheet_name>)`**

    Given below is the code snippet to load data from Excel into a DataFrame and display the first five rows:

    ![](images/Figure-9.16.jpg)

    **Figure 9.16:** Importing excel data into the pandas dataframe

*   **Loading the data from JSON file into DataFrame:**

    A JSON file format is the commonly used file format across the system and platforms. It organizes the data in key-value pairs and the order’s list. The following is the snippet of a JSON file:

    ![](images/Figure-9.17.jpg)

    **Figure 9.17:** Input JSON file’s example

    We have the **`read_json( )`** function in the pandas library to load the JSON file data into a DataFrame.

    Let’s see the following code snippet in which we are loading the data from a data frame and displaying its first five rows:

    ![](images/Figure-9.18.jpg)

    **Figure 9.18:** Importing the JSON file into the pandas dataframe

# [Exploring the data of a DataFrame](#toc.xhtml_s133a)

So far, we have a good idea of the pandas DataFrame and how we can create them. Now, we will learn some essential functions to explore the data of a DataFrame.

The following are some important functions/methods of the pandas library:

*   **DataFrame.shape**

    The **`shape`** will return a tuple containing the number of rows and columns of the DataFrame. The following is the code snippet to demonstrate this:

    ![](images/Figure-9.19.jpg)

    **Figure 9.19:** dataframes shape method

*   **DataFrame.head(n)**

    The **`head(n)`** function returns a DataFrame containing the first n rows from the Input DataFrame. The following is the code snippet to demonstrate this function:

    ![](images/Figure-9.20.jpg)

    **Figure 9.20:** head() function

*   **DataFrame.tail(n)**

    The **`tail(n)`** function returns a DataFrame containing the last **`n`** rows of the input DataFrame. The following is the code snippet to demonstrate this function:

    ![](images/Figure-9.21.jpg)

    **Figure 9.21:** tail() function

*   **DataFrame.info()**

    The **`info()`** function prints the data frame information like index, columns, not null values, and so on. The following is the code snippet to demonstrate this function:

    ![](images/Figure-9.22.jpg)

    **Figure 9.22:** info() function

*   **DataFrame.describe()**

    The **`describe()`** function generates the descriptive statistics. By default, it returns the statistics for the numeric column, but it explicitly applies this to some other type like string column; it will generate the respective statistics. Given below is the code snippet to demonstrate this function:

    ![](images/Figure-9.23.jpg)

    **Figure 9.23:** Describe() function

    The following is the code snippet to **`describe()`** the non-numeric column:

    ![](images/Figure-9.24.jpg)

    **Figure 9.24:** describe() function -non numeric

*   **DataFrame.dtypes:**

    The **`dtypes()`** function returns the data types in DataFrame. The following is the code snippet to demonstrate this function:

    ![](images/Figure-9.25.jpg)

    **Figure 9.25:** The dtypes() function

*   **DataFrame.columns**

    The **`columns`** method returns the column labels of the DataFrame. The following is the code snippet to demonstrate this function:

    ![](images/Figure-9.26.jpg)

    **Figure 9.26:** The columns method

# [Selecting data from DataFrame](#toc.xhtml_s134a)

There are various ways to select and filter the data from the pandas DataFrame. Some of them (like **`DataFrame.head(n)`**, **`DataFrame.tail(n)`**, and so on) we have already discussed in the last part of this chapter. We can use the following methods to select and filter the data as per our needs:

*   **Selecting the data for the subset of columns**

    To select the subset of columns out of all, we can use a function like - **`<dataframe name>[ [col1,col2…]]`**. This will return a DataFrame with selected columns. The following is an example where we will select the name and city from **`emp_df`** and will display the first five rows from the returned DataFrame.

    **Coding example(s)**

    ![](images/Figure-9.27.jpg)

    **Figure 9.27:** Selecting the specific column’s values from dataframe

*   **Selecting the data using simple conditions**

    It is like selecting some data from a table in SQL with the ‘where’ clause. Similarly, in pandas’ also, we can select the data from the pandas DataFrame with some condition. For example, from an employee data frame (**`emp_df`**), we want to get all the records of the city Sanzeno (meaning, city = Sanzeno). The following is an example for selecting the data with the condition:

    **Coding example(s)**

    ![](images/Figure-9.28.jpg)

    **Figure 9.28:** Selecting data from the data frame using simple condition -example#1

    Let’s take another example to explore it more. For example, let’s assume that now we need to select all the employee names from the data frame **`emp_df`** with a salary of less than $6000\. The following is a code snippet where we’re doing the same:

    **Coding example(s)**

    ![](images/Figure-9.29.jpg)

    **Figure 9.29:** Selecting data from the data frame using simple condition – example#2

*   **Selecting the data with multiple conditions**

    Sometimes, just selecting the data on simple conditions is not enough to fill our requirements. In real-world problems, we have to select data by applying multiple conditions. We will see such cases in the following:

    **CASE 1 : Condition 1 AND Condition 2 :**

    We often have to select data by applying two or more conditions simultaneously. For example, suppose we need to select all such records from **`emp_df`** where:

    **Condition 1**: Salary is less than or equal to $10000.

    **Condition 2**: City is Sanzeno.

    So, in case of AND condition, we can select only those records that qualify for both the conditions. The following is an example to demonstrate this case:

    **Coding example(s)**

    ![](images/Figure-9.30.jpg)

    **Figure 9.30:** CASE #1 : Condition1 AND Condition2

    **CASE 2: Condition 1 OR Condition 2**

    Let’s assume that we need to fetch out such records from the **`emp_df`**, where:

    **Condition 1**: Salary is less than or equal to $5000.

    **Condition 2**: City is Sanzeno.

    So, in this case, we can select records that either qualify condition 1 or condition 2. Such arrangement of the condition is OR, meaning if any one of the conditions is True or gets passed, we will pick up that record. The following is an example to demonstrate the case #2 (OR)

    ![](images/Figure-9.31.jpg)

    **Figure 9.31:** CASE# 2: Condition1 OR Condition2

# [Data cleaning in pandas DataFrame](#toc.xhtml_s135a)

It is essential for unbiased, accurate, and consistent results to have data free from the impurities like duplicate values/records, missing values, irrelevant data points, and so on. So, to solve the data problem, either we can manipulate and fix these impurities or remove such bad data records. In pandas, we have various functions/methods for the data cleaning task. Some of their essential methods/functions are the following:

*   **Handling duplicate data**

    Duplicates in the data is a prevalent problem; it takes more space to save the identical records and can lead to inaccuracy in resultant insights. So, it is better if we should remove such duplicate records from our data. But before removing them, it is essential to identify the duplicate records first, and to understand the different ways to consider any record duplicate.

*   **If the complete record is duplicate**

    Duplicate record means if more than one record has the same values for all columns. In the following snippet, **`employee_id = 149`** has duplicate records:

    ![](images/Figure-9.32.jpg)

    **Figure 9.32:** If the complete record is duplicate

*   **A subset of columns has duplicate values**: Here, we will consider a record as duplicate if one or a subset of DataFrame columns (we can say those columns as key columns) instead of all columns have duplicate values. In the following example, **`employee_id =111`** has more than one column with the same values, but all columns don’t.

    ![](images/Figure-9.33.jpg)

    **Figure 9.33:** One or more columns have duplicate values

    The following are examples of identifying and dropping duplicate records from a DataFrame.

    **Getting the number of duplicate records present in data.**

    In *Example 1*, we will apply the **`duplicated()`** function on a complete data frame, which means it is considered a record duplicate if two or more than two records have the same values for all columns, while in *Example 2,* we are using **`duplicated()`** by passing the subset of dataframes columns, so it will consider any record duplicate if they have identical values for the subset of the key column(s).

    ![](images/Figure-9.34.jpg)

    **Figure 9.34:** Duplicate rows count

    **Displaying the duplicate records**

    The following example shows the records from DataFrame that have duplicate values for column **`employee_id`**.

    ![](images/Figure-9.35.jpg)

    **Figure 9.35:** Printing the duplicate records from dataframe

    **Dropping/deleting the duplicate records**

    To get rid of the duplicate records, we can drop them from our DataFrame. We can do it with the help of the **`drop_duplicates()`** function. If we did not pass any list of subset columns to this, it would drop only these records from the data frame, which have duplicity in the value s for all columns, but if we pass the essential columns list, it will drop records that show duplicity in values for specified columns only. In the following example, we will drop all duplicate row(s) from the data frame; duplicate values for **`employee_id`** columns:

    ![](images/Figure-9.36.jpg)

    **Figure 9.36:** Dropping the duplicate rows

*   **Handling missing values in data**

    Handling the missing values is a very crucial and essential task. The most straightforward approach is removing the records from the DataFrame that have missing values. But it will not help since in all cases we can lose some important facts from our data. So, another way is to impute the values for the missing data, and there is no single or fixed method to find such values. It depends on several factors like what type of problem it is, its domain, and the business need, or how it will impact our outcomes. In pandas, we have a good list of functions/methods to handle missing data in DataFrame.

*   **Dropping the rows which have missing data**

    In pandas, we have the **`dropna()`** function to drop the rows with the missing values. We can use this function with various options like:

    *   If all columns have missing values (**`dropna(how=’all’)`**)…
    *   If any column has missing values (dropna(how=’any’)…
    *   If subset of columns or specified columns have missing value (**`drop_na(subset=[col1,col2…]`**)…

    The following are the examples for the same:

    **Example**: Use of **dropna(how=’all’)**

    ![](images/Figure-9.37.jpg)

    **Figure 9.37:** Dropping the rows using dropna(how=’all’)

    **Example**: Use of **`dropna(how=’any’)`**

    ![](images/Figure-9.38.jpg)

    **Figure 9.38:** Dropping the rows using dropna(how=’any’)

    **Example**: Use of **`dropna(subset)`**

    ![](images/Figure-9.39.jpg)

    **Figure 9.39:** Dropping the rows using dropna(subset)

*   **Filling the missing values**

    As discussed already, it is not always helpful to delete the records from DataFrame with the missing values. In many cases, we need to infer some values which we can fill or impute in place of missing data. So, to fill the missing values, we can use the **`fillna()`** or **`replace()`** function. These can be used with various options depending on our needs. The following is the code snippet to create a DataFrame **`df`** from a Python dictionary with missing values.

    ![](images/Figure-9.40.jpg)

    **Figure 9.40:** Creating sample dataframe using dict

In the above DataFrame, all **Not a Number** (**NaN**) means missing values. In pandas, NaN is the missing value (means zero, blank, or space, and NA will not be considered as missing values by pandas).

Let’s see how we can use **`fillna()`** and **`replace()`** functions to fill/replace the values in DataFrame.

**`DataFrame.fillna()`:**

We can use this function as follows:

*   **`DataFrame.fillna(<value_to_be filled>)`**

    Whatever we pass in the **`fillna()`** function will replace all NaN by default. See the following example where all NaN values were filled with the **`MissingValue`**.

    ![](images/Figure-9.41.jpg)

    **Figure 9.41:** Using fillna() to fill missing values

    Here, we can see the coding snippet, where we’re using the **`fillna()`** function to fill the NaN values in DataFrame. Line 5 is a custom display function, which will display the Input data frame, and line 6 will show the dataframe **`df_fillna`** after applying the **`fillna()`** function. The following is the output screenshot:

    ![](images/Figure-9.42.jpg)

    **Figure 9.42:** Output for fillna() functions demo

*   **`DataFrame.fillna(method = ‘ffill’)`**

    If we use the forward fill method option with **`fillna()`**, all NaN values will be filled with the previous value of that column. The following example demonstrates this:

    ![](images/Figure-9.43.jpg)

    **Figure 9.43:** Output for fillna(method=’ffill’)

*   **`DataFrame.fillna(method = ‘bfill’)`**

    If we use the ‘backward fill’ option with **`fillna()`**, all NaN values will be filled from the next value of its column. The following example demonstrates this:

    ![](images/Figure-9.44.jpg)

    **Figure 9.44:** Output for fillna(method=’bfill’)

*   **`fillna()`** with **`mean()`**, **`median()`**,**`mode()`**

    We can fill the missing values with more appropriate ones using the **`fillna()`** function’s statistical function. For example, suppose we found some missing values in the salary column. In that case, filling with some constant value is not good; rather, filing that with average of all salaries or median of all salaries will be more appropriate. See the following examples where we will handle the missing values with **`mean()`**, **`median()`** and **`mode()`** functions:

    The following example demonstrates how to use the **`fillna()`** function with **`mean()`** of specific columns value.

    ![](images/Figure-9.45.jpg)

    **Figure 9.45:** Output for fillna() with means()

    The following example demonstrates how to use the **`fillna()`** function with **`median()`** of specific columns value:

    ![](images/Figure-9.46.jpg)

    **Figure 9.46:** Output for fillna() with median()

    The following example demonstrates how to use the **`fillna()`** function with **`mode()`** of specific columns value.

    ![](images/Figure-9.47.jpg)

    **Figure 9.47:** Output for fillna() with mode()

    **`DataFrame.replace()`**

    If you observed the previous examples for **`fillna()`** function, it deals with only the NaN values (as pandas consider NaN as missing value ); it does not replace values like ‘NA,’ 0, blank/space, but these values can also be considered as missing in real-time problem cases. For example, we have a city column, but it has blank/space for some cell or 0 in the salary column, which is also supposed to be considered missing values. So, if we can replace these values with some other values using **`replace()`** function, we need to pass **`old_value`** and **`new_value`** in this function to get **`new_value`** by replacing the **`old_value`**. Following are the examples which demonstrates how to implement this **`replace()`** function with various options.

    The following example demonstrates the uses of **`replace()`** function with all columns:

    ![](images/Figure-9.48.jpg)

    **Figure 9.48:** replace() function – for all columns

    The following example demonstrates uses of **`replace()`** function with specific columns:

    ![](images/Figure-9.49.jpg)

    **Figure 9.49:** The replace() function -with specific column at a time

# [Grouping and aggregation](#toc.xhtml_s136a)

Whenever we need to get the summary out from data, grouping and aggregation functions can be used. For grouping, pandas has **`groupby()`** function and for aggregation, it has various functions like **`min()`**, **`max()`**,**`count()`**, **`sun()`**, and so on. According to our requirements, we can choose the most appropriate function and use them.

# [Grouping](#toc.xhtml_s137a)

Let’s understand how to use the **`groupby()`** function. In the following example, at:

**Step#1**: At this step, we need to import the **`emp_agg.csv`** file into **`emp_df`** dataframe

**Step#2**: At this step, **`groupby()`** function gets called with the ‘Department’ as argument and prints the grouped object, which will create a grouped object for the column Department where all distinct values of this column will represent the group keys.

**Step#3**: At this step, we will print all group keys from the grouped object.

![](images/Figure-9.50.jpg)

**Figure 9.50:** Use of groupby() function and display groups

So, if you want to do grouping on one or more than one column(s), you can use the function **`groupby()`** as – **`DataFrame.groupby([col1,col2…con])`**

# [Aggregation](#toc.xhtml_s138a)

Let us discuss how to use the aggregate function with the **`group ()`** function. The syntax will look like **`DataFrame.groupby([col1,col2…]).<aggregate_function>()`**. We can apply the aggregate function to the grouped data to get the aggregation result. For example, suppose we need to display the salaries for each department. In that case, we first need to do grouping of the data on the column department, then apply aggregate function **`sum()`** on **`Salary`** column. The following is an example of this:

![](images/Figure-9.51.jpg)

**Figure 9.51:** Use of groupby() with aggregate function sum()

There is another way to write the aggregation statements; we can use **`agg({agg_function1(),agg_function2()…})`** instead of directly calling the aggregation function on top of grouped data. As you see in the following example, we have solved the same query using **`agg()`** function. We can call aggregate functions by passing the dictionary inside the **`agg()`** function.

![](images/Figure-9.52.jpg)

**Figure 9.52:** The use of groupby() with multiple aggregate functions using agg()

# [Sorting and ranking](#toc.xhtml_s139a)

We often have such requirements that we have to arrange the data in some order or rank in our data. For example, get the salaries in ascending order or give the rank to the students based on their obtained marks. So, to do such activities, pandas have provided sorting and ranking functions. We will discuss them with examples.

*   **Sorting**

    Pandas has provided **`sort_index()`** and **`sort_value()`** functions to sort the data. Function **`sort_index()`** will sort the data based on the dataframes index values, while **`sort_values()`** will sort the data based on the column values. The function will sort the data. By default, these functions will sort the data in ascending order.

    In the following example, we have sorted the data using the **`sort_index()`** function. If we see in the input dataframe, the index has values 1,4,2,3, but after using the **`sort_index()`**, it sorts the dataframe, and in the output dataframe, we have 1,2,3,4.

    ![](images/Figure-9.53.jpg)

    **Figure 9.53:** Use of sort_index()

    The functions **`sort_values()`** will sort the data in the column values; in the following example, we have sorted the input data frame’s data based on **`emp_id`** column’s values in the ascending order.

    ![](images/Figure-9.54.jpg)

    **Figure 9.54:** Use of sort_values()

    If you see in the preceding examples, all sorting is done in ascending order by default. But to get the sorted data in descending order, we must pass the **`ascending=False`** as an argument with the ascending order sorting functions. In the following example, we have sorted the data based on **`emp_id`** in the descending order, meaning higher to lower order.

    ![](images/Figure-9.55.jpg)

    **Figure 9.55:** Use of sort_values() with descending order

*   **Ranking**

    For ranking, we have the **`rank()`** function. This function assigns the ranks to the values of a column starting from 1\. The **`rank()`** function also has options to order the data in ascending and descending order. The following are the examples for this:

    ![](images/Figure-9.56.jpg)

    **Figure 9.56:** Use of rank() function

    In this example, if you see it, it assigns the rank based on the ascending order of the values, which means lower to higher.

    Let’s see how we can assign the rank from higher to lower; the following is the example for this, where we pass **`ascending =False`** in rank function, assigning the ranks from higher to lower.

    ![](images/Figure-9.57.jpg)

    **Figure 9.57:** Use of rank() function in descending order

# [Adding row into DataFrame](#toc.xhtml_s140a)

Using the **`append()`** function, we can add a new row in the existing data frame.

We can pass a new row as dictionary, panda in this function: series and **`Pandas.DataFrame`**. Let’s consider that the following DataFrame is the existing data frame, and we are supposed to add a new row in this data frame.

**Input DataFrame** :

![](images/Figure-9.58.jpg)

**Figure 9.58:** Creating a sample dataframe using dict

The following is an example of adding a new row of type Dict into the above DataFrame df.

![](images/Figure-9.59.jpg)

**Figure 9.59:** Adding new row in existing dataframe

The following is an example. We will add a new row of type pandas series into the above DataFrame **`df`**.

![](images/Figure-9.60.jpg)

**Figure 9.60:** Adding new row in existing dataframe with type pandas series

The following is the example of adding a new row of type pandas DataFrame into the existing DataFrame **`df`**.

![](images/Figure-9.61.jpg)

**Figure 9.61:** Adding a new row in the existing dataframe with type pandas dataframe

# [Adding column into DataFrame](#toc.xhtml_s141a)

We can add a new column in the existing data frame using the following ways:

*   **Adding New Column with one constant value**

    We can follow the following method if we need to add a new column into the pandas DataFrame by assigning the fixed constant value for all records.

    ![](images/Figure-9.62.jpg)

    **Figure 9.62:** Adding a new column in the existing dataframe with a default value

    In the preceding example, we added a new column named **`constant_value_col`** by assigning the constant string value (**`New_value`**) to that column.

*   **Adding a column with a list of values**

    Sometimes, we need to add a new column into the dataframe with predefined different values (list of values). So, in such cases, we can follow the following method.

    ![](images/Figure-9.63.jpg)

    **Figure 9.63:** adding new column in existing dataframe with a list of values

    In the preceding example, we added a new column named **`new_col`** by assigning the list values [1,2,3,4].

*   **Adding column by applying the transformation logic**

    This is a prevalent scenario in data analysis when we need to add a new column into the exiting data frame by applying some transformation function to populate its values. For example, suppose we have a dataframe with employee salary detail. Now, we need to add a new column **`updated_salary`** by increasing the salary of all employees by ten percentage. We can perform this using the **`apply()`** function.

    The **`apply()`** function allows us to write our custom Python function and use that on the dataframe or any one of its columns.

    The following is the coding example for this. In this example, first, we have created the dataframe **`df`** and written a Python function **`sal_with_10_percent_hike()`**, which will return the new salary by increasing the 10 % in the old one. After that, we used **`apply()`** function by passing the Python custom function and assigned the values to a new column named **`updated_salary`**.

    ![](images/Figure-9.64.jpg)

    **Figure 9.64:** Adding new column and using transformation function to assign its values.

    The following screenshot shows the output from this coding example:

    ![](images/Figure-9.65.jpg)

    **Figure 9.65:** Output of the executed code

    We can use the lambda function here also, instead of the regular Python function. See the following example to achieve the same using the lambda function.

    ![](images/Figure-9.66.jpg)

    **Figure 9.66:** :Output of the executed code.

    The following is the output from this example:

    ![](images/Figure-9.67.jpg)

    **Figure 9.67:** Output from the example

    Here, it is recommended to use the lambda function as much as possible whenever you need to apply the custom function on the data frame to fulfill your requirement.

# [Dropping the row/column from DataFrame](#toc.xhtml_s142a)

Pandas have provided the **`drop()`** function to drop the row or column from the DataFrame. We need to pass index label and axis information (axis= 0 for row and axis=1 for the column) in this **`drop()`** function to drop a row or column. Let’s understand this from the coding examples given below.

In the following example, we are dropping the row with index=2.

![](images/Figure-9.68.jpg)

**Figure 9.68:** Use of drop() function – to drop row from the data frame

The following is the output from this example:

![](images/Figure-9.69.jpg)

**Figure 9.69:** Output from the example.

Now, let’s see how to drop a column from DataFrame. In the following coding snippet, we drop the column **`sal`** from the DataFrame. So, we need to pass **`column_name`** and **`axis=1`** in **`drop()`** function. But here, you can see another option. We have used that is in **`place=True`**, which means it will first drop the column and update the existing data frame with a new result (see the previous example of dropping the row from DataFrame where we haven’t used this function). So, we capture the output in a new DataFrame named **`new_df`**.

![](images/Figure-9.70.jpg)

**Figure 9.70:** drop() function – to drop a column from dataframe.

Following is the output from this example:

![](images/Figure-9.71.jpg)

**Figure 9.71:** Output from the example.

# [Concatenating the dataframes](#toc.xhtml_s143a)

We have **`concat()`** and **`append()`** functions to concat the pandas DataFrame of series objects.

To use `concat()`, we must pass the list of dataframe objects and the axis information. By default, it considered axis=0\. If we haven’t given any axis, it will try to append the next DataFrame at the bottom of the previous. We will explore these functions by doing some hands-on examples.

The following is the code snippet where we create the three dataframes **`df1`**, **`df2`**, and **`df3`**, which we will use to understand the concatenation examples:

![](images/Figure-9.72.jpg)

**Figure 9.72:** sample data frames

Now, see the following examples where we concatenate the **`df1`** and **`df2`** using the default options of function **`concate()`**.

![](images/Figure-9.73.jpg)

**Figure 9.73:** Use of concat() function with default options

In this example, we have concatenated **`df1`** and **`df2`** and get a new dataframe, but if you observe the result, we can see that the index values have been preserved from both dataframes. Suppose we want the indexes in the result as [0,1,2,….N-1], then, in that case, we can use the **`ignore_index=True`** option with this function. The following is an example to demonstrate the same:

![](images/Figure-9.74.jpg)

**Figure 9.74:** use of concat() function with ignore_index=True

Now, let’s see one more example of how to use the option **`axis=1`**. In the following example, we concatenate **`df1`** and **`df3`** with option **`axis=1`**.

![](images/Figure-9.75.jpg)

**Figure 9.75:** Use of concat() function with axis=1

We can also concatenate two dataframes using the **`append()`** function. Let’s see how we can do it.

![](images/Figure-9.76.jpg)

**Figure 9.76:** Use of append() function

Here, in this example, we concatenate **`df1`** and **`df2`** with the **`append()`**function, which gives the same result as the **`concat()`** function in the previous example.

# [Merging/joining the dataframes](#toc.xhtml_s144a)

Pandas provided a fully featured facility to merge and join the different data frames, which have features almost like an SQL join.

We will discuss both **`merge ()`** and **`join ()`** functions with their primary and essential options going forward.

The following are the dataframes **`emp_df`** and **`dept_df`** that we will use to demonstrate our examples:

![](images/Figure-9.77.jpg)

**Figure 9.77:** Sample dataframes

# [The merge() function](#toc.xhtml_s145a)

Pandas merge function takes two dataframes as input and returned merged DataFrame as output. Let’s understand the syntax of the **`merge()`** function and some of its essential parameters.

**Syntax**: **`pandas.merge(left, right, how=’inner’, on=None, left_on=None, right_on=None)`**

The following are the details about its parameters:

**`left`**: Left DataFrame object

**`right`**: Right DataFrame object

**`how`** : How we want to merge dataframes [‘inner’, ‘left’, ‘right’, ‘outer’]; default is inner

**`on`** : Column or index lable to join in must be present in both the dataframes

**`left_on`** : Column or index lable to join in from left DataFrame

**`right_on`** : Column or index lable to join in from right DataFrame

The following are the examples of using the **`merge()`** function with various options:

*   **If both dataframes have the same column name key to merge on**:

    Let’s take the first case when both dataframes have a key column with the same name. For example, suppose we want to join the dataframes mentioned above **`emp_df`** and **`dept_df`**, where **`emp_df`** have columns **`emp_id`** and **`city`** other side **`dept_df`** have columns **`emp_id`** and **`dept`**. Now, we can see that our joining key column is present in both the dataframes with the same name. In this case, we can pass the column name as value to parameter ‘on’ (**`on=’emp_id’`**).

    The following are the examples with different types of joins with the same name key column:

    **Example #1 (how =’ inner ‘)**:

    Performing the merge with **`how=inner`** option can think like inner join operation in SQL. This will return the DataFrame with the records from both dataframes, with the matching key. See the following examples where we get records for **`emp_id`** 101,105, and 108 as these employee ids are present in both dataframes.

    ![](images/Figure-9.78.jpg)

    **Figure 9.78:** Use of merge() function

    **Example #2 (how=’left’)**:

    Performing the merge with the **`how=left`** option, we can think of it as a left join operation in SQL. This will return a DataFrame with all records from the left (**`emp_df`**) DataFrame and matching key records from the right (**`dept_df`**) dataframe. In the following example, we can observe that:

*   Output dataframe (**`merged_df_left`**) have all records from left (**`emp_df`**) DataFrame and only matching records for key from right (**`dept_df`**) DataFrame. Record for **`emp_id=100`** has been discorded in output as there is no matching **`emp_id`** present in left (**`emp_df`**) dataframe.
*   If there is no matching key record present in right(**`dept_df`**) dataframe, then all columns for right (**`dept_df`**) dataframe will be assigned with value NaN in returned and merged dataframe. Record for **`emp_id=111`** has **`dept=NaN`** in output as it does not have matching **`emp_id`** in right(**`dept_df`**) dataframe.

    ![](images/Figure-9.79.jpg)

    **Figure 9.79:** Use of merge() function with how=left

    **Example #3 (how=right) :**

    Performing the merge with the **`how=right`** option, we can think of it as the correct join operation in SQL. This will return the dataframe with all records from the right dataframe(**`dept_df`**) and matching key records from the left dataframe(**`emp_df_df`**). In the following example, we can observe that:

*   Output dataframe (**`merged_df_right`**) has all records from the right (**`dept_df`**) DataFrame and only matching records for the key from the left (**`emp_df`**) DataFrame. The record for **`emp_id=111`** has been discorded in output as there is no matching **`emp_id`** present in the right (**`dept_df`**) DataFrame.
*   If there is no matching key record present in the left(**`emp_df`**) dataframe, then all columns for left(**`emp_df`**) dataframe will be assigned with the value NaN in the returned and merged DataFrame. Record for **`emp_id=100`** has **`dept=NaN`** in output as it does not have matching **`emp_id`** in **`left(emp_df)`** DataFrame.

    ![](images/Figure-9.80.jpg)

    **Figure 9.80:** The use of merge() function with how=right

    **Example #4 (how=’outer ‘) :**

    Performing the merge with the **`how=’outer’`** option, we can think of it as an outer join operation in SQL. This will return a DataFrame with all the records from both dataframes. In the following example, we can observe that:

*   Output DataFrame (**`merged_df_right`**) has all the records from both DataFrame.
*   If there is no matching key record present in the **`left(emp_df)`** DataFrame, all columns for the **`left(emp_df)`** dataframe will be assigned with the value NaN, which is the returned and merged dataframe. We can see this case for **`emp_id=100`**.
*   If there is no matching key record present in the **`right(dept_df)`** DataFrame, all the columns for the right (**`dept_df`**) DataFrame will be assigned with the value NaN, which is the returned and merged DataFrame. We can see this case for **`emp_id=111`**.

    ![](images/Figure-9.81.jpg)

    **Figure 9.81:** Use of merge() function with how=outer

*   **If both the dataframes have different column names as key to merge on :**

    So, for the examples we have seen above, for the **`merge()`** function has the same key column name present in both the dataframes, what if we have different name’s key columns? We can pass key columns information using **`left_on`** and **`right_on`** parameters in such a case.

    For example, we have two dataframes, **`emp_df`** and **`dept_df`**; both dataframes have employee ides, but the key column name in **`emp_df`** is **`emp_id`**, and **`dept_df`** is **`id`**. As we keep **`emp_df`** as left DataFrame and **`dept_df`** as the right DataFrame, the values for parameter **`lef_on`** and **`eight_on`** will be **`left_on=’emp_id’`** **`right_on=’id’`**.

    In the following example, we have explained the merging of **`emp_df`** and **`dep_df`** using **`left_on`** and **`right_on`** with parameter **`how =’inner’`**.

    ![](images/Figure-9.82.jpg)

    **Figure 9.82:** Use of merge() function with how=inner

    Now, the output is:

    ![](images/Figure-9.83.jpg)

    **Figure 9.83:** Output from merge() function with how=inner

    Similarly, we can go for left, right, and outer merge also.

# [The join() function](#toc.xhtml_s146a)

The **`join()`** function is used to join the columns from another DataFrame. It is somehow like the **`merge()`** function, but the **`join()`** function joined the data on the dataframes indexes.

Let’s understand the important parameters for this function.

**Syntax**: **`DataFrame.join(other, on=None, how=’left’, lsuffix=’’, rsuffix=’’)`**

The following are the details about its parameters:

**`other`**: Left DataFrame object

**`how`**: How to join data frames? [‘inner’, ‘left’, ‘right’, ‘outer’,] Default is left.

**`on`**: Column or index lable to join on, must be present in both DataFrame.

**`lsuffix`**: Add a suffix to the left DataFrames overlapping columns.

**`rsufficx`**: Add a suffix to the right data frame’s overlapping columns.

Let’s understand the **`join()`** function more by doing some examples.

The following code snippet is for creating the two dataframes **`emp_df`** with index: [1,2,3,4] and **`dept_df`** with indexes :[0,1,5,4].

![](images/Figure-9.84.jpg)

**Figure 9.84:** Sample dataframes

We can use a **`join()`** function in two ways, the first is joined on indexes values, and the second is by making a key column as the index.

*   **Use the join() on the index**

    In the following example, we join the **`emp_df`** with **`dep_df`** using **`how= inner`**, **`lsuffix=’_left’`** and **`rsuffi=’_right’`**.

    Also, we can observe that in the result DataFrame (**`joined_df`**).

    *   As we are using **`how=’inner’`** so, in output, we have only records that have common indexes (key index values present in both).
    *   You can see in the output that the overlapping columns from both DataFrame have **`suffi =x`** values which we have passed, which means **`emp_id`** has **`emp_id_left`** and **`emp_id_right`**.![](images/Figure-9.85.jpg)

    **Figure 9.85:** Inner join() function

    With **`join()`** function also we can pass all other values like the **`merge()`** function for parameter “how” as per our need. As we have seen in the **`merge()`** function examples, this will have the same behavior.

*   **Use the join() function on the key column by making that as index**

    Now, let us assume that instead of indexes, we have a common column in both dataframes, and we want to join the DataFrame on that column. In this case, we first have to make the column index in both dataframes then apply the **`join()`** function. For example, in our sample dataframes **`emp-df`** and **`dept_df`**, both have the **`emp_id`** column; now, we want to join both the DataFrame using **`how=inner`**.

    So, first, we have to make those columns the index in both dataframes; we can use function **`DataFrame.set_index(<col_name>)`** for this. After that, we will use the **`join()`** function.

    **Setting the column emp_id as index:**

    ![](images/Figure-9.86.jpg)

    **Figure 9.86:** Setting column emp_id as index

    **Joining the dataframes:**

    ![](images/Figure-9.87.jpg)

    **Figure 9.87:** join() when the key column is an index

    In the example above, we can see no overlapping column present in dataframes, so we haven’t used lsuffix and rsuffix parameters this time.

# [Writing the DataFrame to external files](#toc.xhtml_s147a)

So far, we have learned various functions/methods in pandas which we use in data analysis by going through many examples. Let’s see how to export/write the output dataframes results to the external file like CSV, Excel, and so on.

Pandas support various file formats to write the data frames onto CSV, Excel, JSON, Parquet, ORC, and so on. The following are the examples to show how to work with some of them file formats.

We will use the following DataFrame as input for the next set of examples, writing the dataframes to external files:

![](images/Figure-9.88.jpg)

**Figure 9.88:** Sample dataframe

The following are the examples to demonstrate how to use pandas’ different functions to write the dataframes on various file formats:

*   **Writing the CSV file**

    To write the DataFrame to the CSV file, pandas has provided the **`to_csv()`** function. Let’s see some examples to understand this function better.

    **Example#1**: **`DataFrame.to_csv(<file_path>)`**

    In the following examples, we pass the output file path into the **`to_csv()`** function. By default, it will write the comma-separated file with indexes on the specified file path (complete path with filename).

    ![](images/Figure-9.89.jpg)

    **Figure 9.89:** writing the dataframe content into a CSV file.

    The following is the CSV file content that we have written on this:

    ![](images/Figure-9.90.jpg)

    **Figure 9.90:** CSV file’s snippet

    **Example#1**: **`DataFrame.to_csv(<file_path>,index=False)`**

    In the last example, if you see, you will find that in the first column, the index column is generated by the pandas automatically. If you don’t want the index column’s data on the output file, you can use the parameter **`index =False`** in the **`to_csv()`** function. The following is an example of this:

    ![](images/Figure-9.91.jpg)

    **Figure 9.91:** Write the dataframe content into a CSV file without an index

    The following is the snippet of the CSV file without having an index column:

    ![](images/Figure-9.92.jpg)

    **Figure 9.92:** Written CSV without index column

    **Example#1**: **`DataFrame.to_csv(<file_path>,index=False,sep=<char>)`**

    Instead of the comma, we can write the file’s output on a flat-file with some other characters. For example, pipe (“|”). In the following example, we used parameter sep and given that value as “|” to write the dataframes output on file with pipe separator.

    ![](images/Figure-9.93.jpg)

    **Figure 9.93:** Writing the dataframe content into a text file with the pipe as a delimiter

    The following is the snippet of the flat(**`.txt`**) file with the pipe separator:

    ![](images/Figure-9.94.jpg)

    **Figure 9.94:** Written data into a file with pipe delimiter

*   **Writing the Excel file**

    Pandas is provided **`to_excel()`** function to write the content of DataFrame on excel file. See the following example:

    ![](images/Figure-9.95.jpg)

    **Figure 9.95:** Writing the dataframes content into an excel file

    The following is the snippet of the output excel file that we have generated from the code above by writing the content of the DataFrame.

    ![](images/Figure-9.96.jpg)

    **Figure 9.96:** Excel file with data frame’s content which we have written in the example

*   **Writing the JSON file**

    Pandas is provided **`to_json()`** function to write the content of dataframe on the JSON file. See the following example:

    ![](images/Figure-9.97.jpg)

    **Figure 9.97:** writing the dataframes content into a JSON file

    The following is the snippet of the output JSON file that we have generated from the code above by writing the content of the dataframe:

    ![](images/Figure-9.98.jpg)

    **Figure 9.98:** JSON has written the dataframes content.

# [Conclusion](#toc.xhtml_s148a)

In this chapter, we have learned about the various features and functions of the pandas library. We have got the understanding and a good hands-on practice on what pandas is. We also understand how helpful it is in data analysis activities like creating the DataFrame, importing the data into DataFrame, cleaning and preprocessing, analyzing, summarizing the results, and exporting those onto the external files for reporting.

In the next chapter, we will learn another important Python library, Numpy. Numpy is quite helpful in the case of numerical data analysis.

# [Questions](#toc.xhtml_s149a)

1.  What is pandas, and why is it so popular?
2.  What is the difference between the pandas series and pandas dataframe?
3.  How will you create a pandas dataframe using python list and dictionary?
4.  What are the different ways to sort the data for pandas dataframe?
5.  What are the important aggregate function pandas? Explain with examples.

# [CHAPTER 10](#toc.xhtml_c10)

# [Introduction to NumPy](#toc.xhtml_c10)

In the last chapter, we learned about pandas, the famous data analysis library. We have learned the various functions and features of this library.

Pandas is quite good at handling and analyzing labeled and relational data, but it is not optimized enough in the case of numeric or scientific data analysis. So, when we need to deal with numeric data analysis, the NumPy library comes into the picture.

NumPy library is specially used for numerical data analysis and scientific computation. It is pretty famous among the data scientists community. It is much more memory efficient than pandas. Also, it has a rich collection of functions to analyze numeric data like numeric series data, multidimensional numeric arrays like matrix, and so on. So, in this chapter, we are going to learn how to use NumPy for numeric data analysis.

# [Structure](#toc.xhtml_s150a)

In this chapter, we will discuss the following topics:

*   What is NumPy?
*   NumPy array object
*   Creating the NumPy array
*   Creating NumPy arrays using the Python list and tuple
*   Creating the array using numeric range series
*   Indexing and slicing in NumPy array
*   Data types in NumPy
    *   Getting the datatype and memory storage information of the NumPy Array
    *   Creating the NumPy array with defined datatype
    *   Structured datatype or record type
*   NumPy array shape manipulation
*   Inserting and deleting array element(s)
*   Joining and splitting NumPy arrays
*   Statistical functions in NumPy
*   Numeric operations in NumPy
*   Sorting in NumPy
*   Writing data into files
*   Reading data from files

# [Objectives](#toc.xhtml_s151a)

After studying this chapter, you should be able to:

*   Know what NumPy is, and why we need it for numeric data analysis.
*   Create the 1-D and n-D arrays.
*   Do array manipulation and data analysis using various in-built functions and methods.
*   Understand various functions to import that data from file to an array.
*   Write or export the n-D array’s data into an external file.

# [What is NumPy?](#toc.xhtml_s152a)

NumPy (Numerical Python) is a vastly used Python library for scientific computation; it is memory efficient and fast. It has N-dimensional array objects and a rich collection of routines to process and analyze them. NumPy is suitable for numeric and scientific data analysis. The following are some important areas where we can use NumPy:

*   Mathematical/logical functions on numeric series and multidimensional numeric arrays
*   Statical operations on numeric series
*   Performing the function of linear algebra

# [NumPy array object](#toc.xhtml_s153a)

In NumPy, a multidimensional homogeneous array is a fundamental object. NumPy array can contain only the same types of elements (like an array of integers), unlike the Python list. In the NumPy array, the dimension of array is referred to as axes. For example, a 1-D array ([1,2,3]) would behave like one axis with three elements. More precisely, we can say that it has a length of 3\. For 2-D arrays [[1.0,2.0,3.0],[4.0,6.0,7.0]], it would be two axes: the first axis (axis=0) has a length of 2, and the second axis (axis=1) has a length of 3.

# [Creating the NumPy array](#toc.xhtml_s154a)

In NumPy, we can create the N-D array using the **`array()`** function; We can create a NumPy array by passing any regular Python list or tuple in the array () function. The following is an example of the same:

![](images/Figure-10.1.jpg)

**Figure 10.1:** Creating the 1-D NumPy array

In this example, we have used a regular Python list to create the one dimensional array (**`array1_1D`**), and second, we have used a standard Python tuple and made a 1-D NumPy array (**`array2_1D`**).

We can also explicitly pass the datatypes of the array using the **`dtype`** option of the **`array ()`** function. Let’s see the following example:

![](images/Figure-10.2.jpg)

**Figure 10.2:** Creating the 1-D NumPy array

So, if we want to datatype **`int`** or **`float`**, and so on, that can be passed instead of complex datatype. Later in the chapter, we will see the various types of data types in NumPy.

From this example, we can make another observation that the array() function transforms the sequences ( [1,2,3,4,5] and (2,3,4,5)) into 1-D Array. So, if we need to create a 2-D Array, then we have to pass sequences of sequences, and if we need a 3-D Array, then sequences of sequences, and so on. Let’s see the following example of 2-D array creation using the **`array()`** function:

![](images/Figure-10.3.jpg)

**Figure 10.3:** Creating the 2-D NumPy array

We passed the two tuples list in this coding snippet, and the array function transformed it into a 2-D array. Here, the length of the first axis is two and the second, three.

In NumPy, we can create special arrays, such as an array of zeros, ones, and an empty array, and so on.

The following are the examples for some special arrays:

*   **Array with zeros**

    NumPy has the **`zeros()`** function to create an n-D array. See the following example:

    ![](images/Figure-10.4.jpg)

    **Figure 10.4:** Creating the array with zeros

    In this example, we have created an array of zeroes by passing the shape (2,3) in the **`np.`** `The`**`Zeros ()`** function, as we can see, created a two-dimensional array with three elements.

*   **Array with ones**

    Numpy has the **`ones()`** function to create an n-D array. See the

    following example:

    ![](images/Figure-10.5.jpg)

    **Figure 10.5:** Creating the array with ones

    In this example, we have created an array of zeroes by passing the shape (2,3) in the **`np.ones()`** function. As we can see in this example’s output, it created a two-dimensional array with three elements.

*   **Empty array**

    Numpy has the **`empty()`** function to create an n-D array, this **`empty()`** **`function()`** is not like the **`zeros()`** function. The **`Zeros()`** function always returns the array with zeros of the chosen datatype, while **`empty()`** may or may not.

    ![](images/Figure-10.6.jpg)

    **Figure 10.6:** Creating the empty array

    This example shows that it returns a 3,3 array with random values.

# [Creating NumPy arrays using the Python list and tuple](#toc.xhtml_s155a)

We can create the NumPy array using the existing Python list or tuple, using the function as **`array()`**. The following are the example for the same:

![](images/Figure-10.7.jpg)

**Figure 10.7:** Creating the NumPy array from python List

In this example, we have passed list **`t1`** to **`assarry()`** function with **`dtype=’int16’`** and it has returned the respective 1-D array, and in others we passed the 2-D list to create a 2-D array.

We can create the NumPy array using the Python tuple as well, and we can pass any tuple to the **`assarry()`** function like we passed the list in the last example. Let’s see the following example to understand this:

![](images/Figure-10.8.jpg)

**Figure 10.8:** Creating the NumPy array from Python tuple

In this example, the first part creates the 1-D array using a tuple, and the second creates the 2-D array.

# [Creating the array using numeric range series](#toc.xhtml_s156a)

We have the option to create an array from a numeric range; NumPy has the function **`arange(star, stop, step)`**. With the help of this function, we can create an array as well.

Let’s see the following example:

![](images/Figure-10.9.jpg)

**Figure 10.9:** Creating the NumPy array using arange()

In this example, we have used the **`arange()`** function, where we have passed 1,10 and 2 as arguments. The first argument is the starting point (1) of the number series, and second (10) is the ending point of this series, but it is not included in returned numeric series, and third is Step (2), which jumps the given number of steps from the previous to next pint, in our example. So, as we have passed 1,10 and 2, it returned an array starting from 1 till 9 with a 2-step gap from the previous to the next, meaning 1,3,5,7,9.

# [Indexing and slicing in NumPy array](#toc.xhtml_s157a)

To access the content of an **`ndarray`** object, we have a mechanism of indexing and slicing.

For **`ndarray`** object, indexing and slicing work similar to the Python list, which we have already seen in the previous chapters.

NumPy **`ndarray`** object is also a zero-based index, which means the first element of the **`ndarray`** object assigned 0 indexes. It also supports the negative index like -1, which means the last element of the array.

**Syntax**: **`array[start: end];`** the start indexed value is included in a returned slice of the array, but the end is excluded.

The following is an example to explain this concept better:

![](images/Figure-10.10.jpg)

**Figure 10.10:** 1-D Array Slicing

In this example at line#3, we have created a 1-D array- [10 12 14 16 18] using the **`arange()`** function. Let us see the following cases that we have used in the example:

For the [:], the full array will be returned in this case.

For the [0:2], the slice of the array starting from index 0 and till index 1, means [10 12], will be returned.

For the [:3], the elements from array staring from index 0 till 2 will be returned, slice is [10 12 14].

For the [3:], in this case, we have mentioned stop here so that it will take max value of this, which means the sliced array starting from 0 till the end [16 18] will be returned.

For the [-3:-1], here, we have given negative index so it will start -3 index, means, the third element from last to -1 first element, but it will be excluded so index -3,-2 values as sliced array [14 16] will be returned.

# Multi-dimensional slicing

For a multidimensional array, the syntax will be like a 1-D array, but we have separately defined the slices for each dimension. For example, in 2-D array, we have two dimensions (rows and columns), so we have to define the slices for the row and column both, the syntax will be like array [**`dim1_slice,cdim2_slice`**], or it can also represent it as array [**`row_slice,column_slice`**], similar in the case of n dimensions.

It would be like array [**`dim_1_slice : dim_1_slice: dim1_slice…dim_n_slie`**], where the start index value is included in the returned slice of the slice array, but the end is excluded.

The following is the example of slicing on 2 dimensional array; though the basic concept will be like the last example, the dimension scope will increase:

![](images/Figure-10.11.jpg)

**Figure 10.11:** 2-D array slicing

In this example, we have a 2-dimensional array b; let’s see the various examples referred to in the given coding snippet.

**Example#1**: b[0], this means we have just defined the slice for rows only, so the 0th index for row 1, thus we have array [0 1 2 3 4 5] as output.

**Example#2**: b[0:2], here also, it defines the row slice 0:2, meaning starting from row index 0 till 1 ( excluding the index 2) so the returned array will be [[0 1 2 3 4 5 ] [6 7 8 9 10 11]].

**Example#3**: b[0:2, 0:2], for this example, we have to define slices for both the dimensions, meaning row and column, so in this case, it will be the returned element from row starting from index 0 till 1 (as index 2nd is excluding ). It will pick row 1 and row 2 from the 2D array and from the column class, it will return the sliced array starting from index 0 to till 1 (excluding index 2) meaning column 1 and column 2 values from a 2-D array. So, the output will be [[0 1] [6 7]].

**Example#4**: b[2:,4:] in this example, we can see for both dimensions we have not defined the end index, so it means it will return all the elements from start till end for both rows and columns. The input array b has 4 rows (index 0,1,2,3) and 6 columns (index 0,1,2,3,4,5), so the returned sliced 2D array will be like [[index 2,3] [index 4,5]] so the final output will be [[16 17][0 0]].

# [Data types in NumPy](#toc.xhtml_s158a)

NumPy supports a bigger number of numeric types than Python does. *[Table 10.1](#c10.xhtml_tab10_1)* is the list of basic data types in NumPy.

| **Data type** | **Character code** | **Description** |
| int | i | signed integer : int8,int16,int32,int64 or int1,int2,int4,int8 (here int8 means 8-bit integer, int16 means 16bit integer and so on) |
| uint | u | unsigned integer : unit8,uint16,uint32 and unit64 |
| float | f | floating-point : float16, float32, float64 |
| bool | ? | boolean: True or False, stored as byte |
| complex | c | complex number : complex64, complex128(real and imaginary components) |
| string | S |  |
| Unicode string | U |  |
| datetime | m |  |
| timedelta | M |  |

**Table 10.1:** Basic data types in NumPy

In NumPy array, all the elements have the same data type, which means, if there is any n-D array, ‘a’ is a type of int8 (8-bit integer), then each element of this array will be able to store an 8-bit integer value.

*   **Getting the datatype and memory storage information of NumPy array**

    In NumPy, we have **`numpy.dtype`** class with the help for this, we can get the information about the data type of the array, and by using the **`itemsize`** attribute of this class, we can get the info about one element of the array.

    The following is the coding snippet demonstrating the same:

    ![](images/Figure-10.12.jpg)

    **Figure 10.12:** Example of dtype and itemsize

    In this example, first, we have created an array **`a`**, and then used the **`a.dtype`** to get the information about the data type of array **`a`**, which is **`int32,`** means the array type is a 32-bit integer. After line #8, in this line, we printed the memory size in bytes for one element of this array, which we got as 16 bytes. In line #10, we calculated the total memory size consumed by this array a. Last, we used the direct option **`ndarray.nbytes`** to get the total memory size consumed by the array **`a`**.

*   **Creating the NumPy array with defined datatype**

    If we want to create an array with a defined datatype, we must pass the datatype argument with a valid NumPy type value in the **`np`**. Array () function while creating the NumPy array.

    The following coding snippet are examples to create the NumPy array with **`int`** type.

    ![](images/Figure-10.13.jpg)

    **Figure 10.13:** Datatype -int examples(s)

    Let’s understand the examples mentioned in this coding snippet.

    **Example#1**: We created an array with an integer type by passing the **`dtype=int`**; this will create the array with an integer type with default storage; in this case, it is a 32-bit integer.

    **Example#2**: If we want some defined storage size of array elements, we can pass the valid datatype with storage values like int8, int 16, and so on. So, in this example, we create an array with a 16-bit integer.

    **Example#3**: In this example, we used the character code with storage value (bytes) means **`dtype=i2`**, which is the same as int16, so this is another way to achieve the same.

    In a similar way, we can create arrays as per need. The following are the examples to create an array with float datatype:

    ![](images/Figure-10.14.jpg)

    **Figure 10.14:** Datatype -float examples(s)

    The following is the coding snippet to demonstrate the array creation with boolean type:

    ![](images/Figure-10.15.jpg)

    **Figure 10.15:** Datatype -boolean examples(s)

    The following is the coding snippet to demonstrate the array creation with String and Unicode string types.

    ![](images/Figure-10.16.jpg)

    **Figure 10.16:** Datatype -String(s)

    In this coding snippet, we can observe that we have just passed the type only. Still, in output, we can see some numbers also along with S and U. This is the length of string which will be assigned automatically according to the longest element of the array, which means if we put some string size with S and U while creating an array, it will truncate the data which have more characters that defined.

*   **Structured DataType or record type**

    The structure data type is like Struct in C, or we can think of it like a row in SQL. This means it has a collection for fields that may or may not have the same data type, unlike the typically NumPy Array. We can create structured datatype using the function **`NumPy.dtype()`**. There are several ways to define the structured data type. One of them is passing the list of tuples with (**`field_name`**, **`data_type`**).

    **Syntax**: **`struct_type = numpy.dtype([(filed1,filed1_type),(filed2,filed2_type)…(filedn,filedn_type)])`**

    Here, the field type will be the valid Numpy data types like int8,int16, float, and so on.

    The following is an example where we have created a structured data type of employee:

    ![](images/Figure-10.17.jpg)

    **Figure 10.17:** Datatype -Structure example

    In this example, we have first created the structured data type employed, which has three fields **`names`**, **`dept`**, and **`sal`** associated with datatypes S10 (String with size ten chars), S10, i4 (32-bit integer), respectively. Line #5 has a statement to create an array with **`datatype=employee`**. We can see line #6 print the **`dtype`**, which we have defined already.

    Similarly, if we can do the same in the case of a multidimensional array, we have to pass the third argument shape along with the field name and type.

# [NumPy array shape manipulation](#toc.xhtml_s159a)

We often have to deal with resizing or reshaping the shape of the NumPy array. The following is a list of essential functions we need for daily data analysis work:

| **Function/method** | **Description** |
| **`reshape()`** | a returned new array with a specified shape without modifying data |
| **`flat()`** | flattens the array then returns the element of a specified index |
| **`flatten()`** | returns the one-dimentional copy of input array |
| **`ravel()`** | returns the one-dimentional view of input array |
| **`transpose()`** | transposes the axes |
| **`resize()`** | same as `reshape(),` but resize modifies the input array on which this has been applied, or modifies the referred array |

**Table 10.2:** Essential functions for data analysis

See the following coding examples to understand these functions better:

![](images/Figure-10.18.jpg)

**Figure 10.18:** Array manipulation functions

We have shown all the examples for the previously discussed functions; the following is the output after executing these examples:

![](images/Figure-10.19.jpg)

**Figure 10.19:** Array manipulation functions -output

This snippet has the output for all the examples which we have executed.

# [Inserting and deleting array element(s)](#toc.xhtml_s160a)

This is a common need when adding an element(s) into the array or deleting the element(s) from the existing array; the following are the functions to achieve the same:

*   **`numpy.append()`**

    This function returns a new array by appending the values at the last of the input array. Dimensions of the values we want to append must match the input array; otherwise, it will give an error.

    **Syntax** : **`numpy.append(existing_array,values,axis)`**

    ![](images/Figure-10.20.jpg)

    **Figure 10.20:** numpy.append()

    In this coding snippet, we have a 1-D array **`num_array`**, and we append the value 10 at the end of input array **`num_array,`** and create a new array **`num_num_array`**. In the following example, let’s see how we work with 2-D arrays or array with multidimensions:

    ![](images/Figure-10.21.jpg)

    **Figure 10.21:** Example of numpy.append() with axis argument

    In this example, we have an existing array, a 2-D array. Now, at line#5, we have created an array a1 by appending the values [7,8,9], but at this time, no argument value has been passed in the **`append()`** function, so, in this case, it will return a flattened input array with appended value(s), The same we can see in output as well.

    Now, let’s see at line#8 and 9, array a2 and a3 is created with axis=0 and axis=1 with append the function respectively. For axis=0, we can see that array ‘a’ has append values at row level or axis =0 (we can see that there is one more row [7 8 9 ] added) and in array a3, we can see values [[0],[1]] appended in the last of axis =1 or columns of the array.

*   **`numpy.insert()`**

    This function is used to insert the values in the existing array at the specified index.

    See the following coding snippet where value [10] has been inserted at index 1 of the existing array nym-array.

    **Syntax**: **`numpy.insert(existing_array,index,value(s))`**

    ![](images/Figure-10.22.jpg)

    **Figure 10.22:** numpy.insert()

*   **`numpy.delete()`**

    This function will return an array by deleting the value(s) from the specified index of the existing **`g`** array.

    **Syntax**: **`numpy.delete(existing_array,index)`**

    Let us see the following example where the value of index 1 has been deleted from the existing array **`num_array`** and created a new array **`new_num_array`**.

    ![](images/Figure-10.23.jpg)

    **Figure 10.23:** numpy.delete()

# [Joining and splitting NumPy arrays](#toc.xhtml_s161a)

To join two arrays or split the array, we have various functions like **`concate()`**, **`hstack()`**, **`vstack()`**, **`vslpit()`**, and many more; we will understand them with the help of the following examples:

*   **`numpy.concatenate()`**

    This function is used to concate two or more arrays into one array along an axis. If we haven’t passed any argument in **`NumPy.concatenate()`**, it considers axis=0 by default and does concatenation along **`axis=0`**. But if we want to concatenate two or more arrays other than **`axis=0`**, we need to pass the specified axis value an argument of this function. For example, in the following coding snipped in example#2, we have concatenated **`array_1`** and **`array_2`** along **`axis=1`** or column level concatenation in case of a 2-D array. But we can see that we haven’t passed any axis argument in example#1, in that case, it concatenated the input arrays **`array_1`** and **`array_2`** along with **`axis =0,`** `which is default value for parameter axis`. Please note that we want to concatenate input arrays in simple shape; otherwise, it will make an error.

    **Syntax**: **`numpy.concatenate((array1, array1, … arrayn), axis)`**

    ![](images/Figure-10.24.jpg)

    **Figure 10.24:** numpy.concatenate()

*   **`numpy.hstack()`**

    This function is similar to the **`numpy.concate()`** with **`axis=1`**. In the following example, we have used function **`hstack()`** to concatenate two arrays horizontally.

    ![](images/Figure-10.25.jpg)

    **Figure 10.25:** numpy.hstack()

*   **`numpy.vstack()`**

    This function is similar to the **`numpy.concate()`** with **`axis=0`**. In the following example, we have used function **`vstacke()`** to concatenate two arrays vertically or column-wise:

    ![](images/Figure-10.26.jpg)

    **Figure 10.26:** numpy.vstack()

*   **`numpy.split()`**

    As per the name, this function splits the array into multiple sub-arrays along the defined axes. The following is a coding snipped to understand the implementation of this function. In the case of a multidimensional array, we can also opt to pass the axis along which we want to split. Also, please note that when we request the split, the number for splits must be a divisor of the total number of elements in the array; otherwise, it will throw an error.

    ![](images/Figure-10.27.jpg)

    **Figure 10.27:** Example of a numpy.split()

    We split the array into 4 sub-arrays using this example’s **`split()`** function.

*   **`numpy.hsplit()`**

    This function is used to split the input array horizontally. For example, in the case of a 2-D array, it will split the array column-wise. This function is equivalent to **`split()`** with **`axis=1`**.

    ![](images/Figure-10.28.jpg)

    **Figure 10.28:** numpy.hsplit()

    In this example, we used the function **`hsplit()`**: it splits the input array **`array_input`** in two arrays horizontally into **`array_1`** and **`arry_2`**.

*   **`numpy.vsplit()`**

    This function is used to split the input array vertically. For example, in the case of a 2-D array, it will split the array column-wise. This functions is equivalent to **`split()`** with **`axis=0`**.

    ![](images/Figure-10.29.jpg)

    **Figure 10.29:** numpy.vsplit()

    Here in this example, **`vsplit()`** function split **`array_input`** in two arrays (**`array_1`** and **`array_2`**).

# [Statistical functions in NumPy](#toc.xhtml_s162a)

To understand the data and its nature, we often take the help of some statistical information methods like mean, median, and so on. So, here in Numpy also we have such functions to get the statistical information of the data. The following are some important functions and their uses.

*   **`NumPy.amin()`** and**`NumPy.amax()`**

    These functions **`NumPy.amin()`** and **`NumPy.amaz()`** give the minimum and maximum from the elements of the given array along the axis. If we haven’t passed any axis information to this function, it will flatten the array and give a minimum or maximum value from the filter array, respectively.

    **Syntax:**

    *   numy.amin(input_array) / numpy.amax(input_array)
    *   numy.amin(input_array,axis) / numpy.amax(input_array, axis)

    The following are the examples of **`amin()`** and **`amax()`** functions:

    ![](images/Figure-10.30.jpg)

    **Figure 10.30:** Examples of amin() and amax() functions

*   **`numpy.mean()`**

    This function gives the mean value of the given array. The following is the coding snippet in which we have passed the array an into the **`mean()`** function and got the mean value 26.33:

    ![](images/Figure-10.31.jpg)

    **Figure 10.31:** Example of mean() function

*   **`numpy.average()`**

    This function returns the weighted average, if we pass the weights array along with the input array. But if we do not give the weights as arguments, this will be like a **`mean()`** function.

    ![](images/Figure-10.32.jpg)

    **Figure 10.32:** Example of a mean() function

    In this example, we have an array **`input_arr`** as input array and we pass this array as an argument in the **`average()`** function without giving the weights. It returns 26.33 as the average value of the array, the same as the **`mean()`** in the last example. At line#9, we have defined another array, **`wt_arry`** array with weights, and at line #10, we calculate the weighted average by passing the weights ( **`np.` `average(input_arr,weights=wt_arr)`**), and this time we got a value of 24.45 which is a weighted average.

*   **`NumPy.median()`**

    This function returns the median value of the given array. The following is a coding snippet to demonstrate the use of the function **`numpy.median()`**:

    ![](images/Figure-10.33.jpg)

    **Figure 10.33:** Example of median() function

*   **`numpy.std()`**

    This function returns the standard deviation of the given array. The following is a coding snippet to demonstrate the use of the function **`numpy.std()`**:

    ![](images/Figure-10.34.jpg)

    **Figure 10.34:** std() function

*   **`numpy.var()`**

    This function returns the variance of the given array. The following is a coding snippet to demonstrate the use of the function **`numpy.var()`**:

    ![](images/Figure-10.35.jpg)

    **Figure 10.35:** Example of var() function

*   **`numpy.percentile()`**

    This function returns the nth percentile of the given array along the specified axis. In case no axis is given, it will provide the scalar value, else it will return the array of nth percentile values along the axis.

    **Syntax**: **`numpy.percentile(input_array,q,axis)`**:

    Here, **`input_arry`** is the array for which we need the nth percentile value, q is the percentile value, and axis is the axis along which we want to calculate the percentile value.

    The following coding snippet demonstrates the function **`numpy.percentile()`**:

    ![](images/Figure-10.36.jpg)

    **Figure 10.36:** Example of percentile() function

# [Numeric operations in NumPy](#toc.xhtml_s163a)

NumPy also has various numeric functions to process the mentioned operations like addition, subtraction, division, and so on. The following are some essential numeric options in NumPy:

*   **Add, subtract, multiply, and divide:**

    We have functions in NumPy to add, subtract, multiply, and divide. All these functions perform element-wise operations on input NumPy arrays. Let’s see the following examples:

    ![](images/Figure-10.37.jpg)

    **Figure 10.37:** Example of addition, subtraction, multiplication, and division with NumPy arrays

    For these coding examples, the following is the output snippet:

    ![](images/Figure-10.38.jpg)

    **Figure 10.38:** The output

*   **`numpy.power()`**

    This function returns the first array elements raised to powers from the second array or scalar value, element-wise.

    ![](images/Figure-10.39.jpg)

    **Figure 10.39:** power() function

    In this example, we can see each element of the input array rise to the power of two.

*   **`numpy.mod()`**

    This function returns the remainder of the division between two arrays corresponding to the elements of both the arrays. In the following example, we can see that if we pass **`arr1`** and **`arr2`** as the arguments of the function **`NumPy.mod()`**,it returns element-wise the reminders:

    ![](images/Figure-10.40.jpg)

    **Figure 10.40:** mod() function

*   **`numpy.reciprocal()`**

    This function returns the mathematical reciprocal of the input array. In the case of an integer type array, it will return 0 if the array element is greater than 1; the following coding snippet demonstrates examples to understand this function:

    ![](images/Figure-10.41.jpg)

    **Figure 10.41:** reciprocal() function

    In Example#2, we can see the type of input array is **`int`**, so it returns 0 for the array elements greater than 1.

# [Sorting in NumPy](#toc.xhtml_s164a)

Sorting means keeping the data in some order, and it is a common need while you are doing data analysis. NumPy has **`numpy.sort()`** function to sort the data. This function takes the input array and returns the sorted array.

**Syntax**: **`numpy.sort(input_array, axis=- 1, kind=None, order=None)`**, where

**`input_array`** : is input array that needs to be sorted .

**axis** : this parameter specified the axis along with input array that needs to be sorted. If axis= None, the array is flattened before sorting. The default is -1, which sorts along the last axis.

**`kind`**: this parameter is optional sorting algorithm (‘quicksort,’ ‘mergesort’, ‘heapsort’, ‘stable’) .The default is ‘quicksort’.

**`order`**: this parameter used to sort the input array in order to the specified field name

The following is a coding snippet where various examples have been demonstrated:

![](images/Figure-10.42.jpg)

**Figure 10.42:** Examples of sort()

Let’s understand these examples one by one:

**Example#1**: In example#1, we have sorted the array using function **`sort()`** without mentioning any information about an axis. In this case, it took default value for axis, i.e., row wise.

**Example#2**: In example 2, we have mentioned **`axis=None`**, which means no axis, so in this case, it will return the flat sorted array. The same we can see in the output.

**Example#3**: Example#3 has the **`sort()`** function with argument **`axis=0,`** which means it is the first axis to sort the array along the **`axis=0`**, i.e., column-wise. We can see in the output that the sorted array has values in columns.

Now, let’s discuss the parameter order. This is optional, but if you have an array with field names to sort array to some field, this option can be useful. Let’s see the following example to understand it better:

![](images/Figure-10.43.jpg)

**Figure 10.43:** Example of sort() with order field name

In this example, we must first create a struct type(**`emp_dt`**), which has fields **`emp_name`** and **`dept_no`**. create an array **`arr_input`** at Line #7 with **`dtype=emp_dt`**. After that, at line#12, we created another array **`out_arr`**, which is the copy of the input array in sorted order by field name **`emp_name`**. So, we sort the input array **`arr_input`** order by the **`emp_namefield`**. Similarly, we can sort this array into other fields also.

# [Writing data into files](#toc.xhtml_s165a)

NumPy has **`numpy.save()`** and **`numpy.svetxt()`** functions to store the data into the files. The following are more details and coding examples for the same functions:

*   **`numpy.save()`**

    This function stores the **`ndarry`** object to file with **`npy`** (NumPy internal file format) extension. This function stores the data and stores the metadata related to that array, for example, shape and all.

    The following example shows how to use **`numpy.save()`** function to store the **`ndarray`** on a file:

    ![](images/Figure-10.44.jpg)

    **Figure 10.44:** The save() function

*   **`numpy.savetxt()`**

    This function stores the **`ndarry`** data to a plain text file (e.g., CSV, txt, etc.) with a user-specified delimiter and header.

    The following examples show how to use **`numpy.savetxt()`** function to store the ndarray on a file:

    ![](images/Figure-10.45.jpg)

    **Figure 10.45:** The savetxt() function

    In this example, we first created an array **`arr_input`** with struct datatype **`emp_dt`**. After that, we have used **`np.savetxt(“data/emp_dt.csv”, arr_input, fmt = ‘%s’, delimiter=’,’, header=’emp_name, dept_no’)`** where “**`data/emp_dt.csv`**” is output file name with the folder path

    **`fmt`**: is the format in which we want the same file for string %S, and for int, it would be %d.

    **`arr_input`**: is the NumPy Array array which we want to save on file.

    **delimiter = ‘,’** : means want to save the file with comma delimiter also we can give other character as delimiter according to need .

    **header=’emp_name, dept_no’**: want to header in the file, if not, we will not pass any value for this parameter it will save array data on file without any header. So this way, we can save the file using **`savetxt()`** function.

    **Example #2** first created an array names ad **`num_array`**, then stored the **`num_array`** data on file using the **`savetxt()`** function. Similar to example #1.

# [Reading data from files](#toc.xhtml_s166a)

We can read the file data into an ndarray using **`numpy.load()`** or **`numpy.loadtxt()`** function. The following are more about these functions and their uses:

*   **`numpy.load()`**

    This function loads the ndarry object with the npy (numpy file format) extension.

    ![](images/Figure-10.46.jpg)

    **Figure 10.46:** load() function

    In this example, we have loaded file **`emp_dt.npy`** into the array **`array_read1`**.

*   **`numpy.loadtxt()`**

    This function loads the data into an ndarray object from delimited plain text files like CSV, txt, and so on.

    The following examples demonstrate how to use function **`loadtxt()`**:

    ![](images/Figure-10.47.jpg)

    **Figure 10.47:** loadtxt() function

In this coding snippet, we have two examples. Let us understand them one by one.

**Example#1**: In this example, we are trying to load struct type data from a comma-delimited CSV file. So, first at line #2 we defined the struct datatype **`emp_dt`** and at line #4 we loaded data into array **`array_read2`** using **`np.loadtxt(“data/emp_dt.csv”, delimiter=’,’, skiprows=1, dtype= emp_dt)`** ; where –

**“data/emp_dt.csv”**: is the file path with directory location, which we need to load into an n array.

**delimiter=’,’**: is the field delimiter.

**skiprows=1**: will skip the first row while loading the data from the file into an array.

**dtype= emp_dt** : data type, as in this example it is struct data type so giving **`emp_dt`**.

In the output for this example, we can see that now **`array_read2`** has loaded the correct data from the file and displayed it in output.

**Example#2**, here as the data file has built in types, in this case, it is int, so we don’t need to define any struct type unlike example#1\. Also, if you observe, we haven’t passed skiprows parameter while loading the data using the **`savetxt()`** function as there is no herder in the input file. In this way, we can load data from files.

# [Conclusion](#toc.xhtml_s167a)

In this chapter, we have learned about the various features and functions of the NumPy library. We understand and have a good hands-on practice of NumPy, how to use that,and various other useful functions and methods that we need to do numerical analysis.

In the next chapter, we will teach another important Python library, matplotlib. Matplotlib is also a popular library for data visualization.

# [Questions](#toc.xhtml_s168a)

1.  What is NumPy, and why is it so popular?
2.  What is array slicing?
3.  What are the different ways to create the NumPy array?
4.  How can we sort the ndarray data?
5.  What are the essential statistical and arithmetic functions in NumPy? Explain with examples.

# [CHAPTER 11](#toc.xhtml_c11)

# [Introduction to Matplotlib](#toc.xhtml_c11)

In the last chapter, we learned about the NumPy library, a famous numerical data analysis library. We learned various functions and features of this library.

The data analysis process is not enough to conclude the results or summarize the data’s insights. Since we have to present the data analysis results effectively and we need some graphs or charts to represent the analyzed results, hence, data visualization came into the picture.

Data visualization is an essential part of data analysis; in this chapter, we will learn the basics of data visualization with the help of Matplotlib library, a widely used Python library for data visualization.

# [Structure](#toc.xhtml_s169a)

In this chapter, we will discuss the following topics:

*   What is data visualization?
*   What is Matplotlib?
*   Getting started with Matplotlib
*   Simple line plot using Matplotlib
*   Object-oriented API in Matplotlib
*   The subplot() function in Matplotlib
*   Customizing the plot
    *   Adding a title
    *   Adding axis labels
    *   Adding text in plot
    *   Adding markers
    *   Adding the line style, line color, and line width
    *   Adding gridlines
    *   Setting the axis limits
    *   Adding the ticks and ticklables
*   Some basic types of plots in Matplotlib
    *   Bar graph
    *   Histograms
    *   Scatter plots
    *   Pie charts
*   Exporting the plot into a file
    *   Export the plot into a pdf file
    *   Export the plot into a jpeg file

# [Objectives](#toc.xhtml_s170a)

After studying this chapter, you should be able to answer:

*   What is Matplotlib, and why do we need data visualization?
*   How to plot data using matplotlib’s various methods and options?
*   How to customize the plots as per need?
*   How to export the plot into a pdf and jpeg file?

# [What is data visualization](#toc.xhtml_s171a)

Data visualization is the representation of data graphically, using visual charts, visual graphics, and so on. Data visualization aims to represent data in visuals to understand the story behind the data in an interactive manner. In other words, we can say data visualization is a way of telling the story of facts that we gathered or concluded from the data analysis process.

Various tools are available specifically for data visualization, like Tableau and Power BI. Python also has effective and useful libraries like Matplotlib, Seaborn, Ploty, Bokeh, and so on.

# [What is Matplotlib?](#toc.xhtml_s172a)

Matplotlib is a vastly used and powerful Python library which is used to represent information visually with the help of visual charts and graphs. It has various graphs to represent the data according to the need and specification.

We will cover the basics of Matplotlib in the upcoming part of this chapter.

# [Getting started with Matplotlib](#toc.xhtml_s173a)

If you use the Anaconda platform for Python, then Matplotlib is preinstalled. Otherwise, you need to install this using a repository manager like pip using the following command:

![](images/Figure-11.1.jpg)

**Figure 11.1:** pip install matplotlib

*   Once you install the matplotlib, we have to import this. Then, we can use the underlying functions and methods for the plots. Let’s see how we can import the matplotlib and print that version.

    ![](images/Figure-11.2.jpg)

    **Figure 11.2:** Checking the version

# [Simple line plot using Matplotlib](#toc.xhtml_s174a)

In Matplotlib, we have a submodule plot. So, with the help of this module we can plot our graph/chart. Let’s see the following example to create a simple line graph:

![](images/Figure-11.3.jpg)

**Figure 11.3:** Simple line plot

Let’s understand this example; here, first, we have imported the **`pyplot`** module of Matplotlib from.

In line#1, we have imported the **`pyplot`** submodule of Matpotlib with alias name **`plt.`**

In line#3 and #4, we have created two lists x and y with numbers that can be considered coordinates of the x-axis and y-axis on a two-dimensional graph.

In line#5, now we invoked the **`plot()`** function, which will take x and y coordinate values and plot the values on the graph. As we are using the Jupyter Notebook, we don’t need to call the **`show()`** function here. But if there are more than one plot in one cell, we need to call **`show()`** after each plot to display all; otherwise in a notebook, it will display the very last plot. Now in the graph, we can see it draw a line graph.

# [Object-oriented API in matplotlib](#toc.xhtml_s175a)

We have seen the example of plotting a simple plot using the Matplotlib. **`pyplot`** module, which is a functional method and uses a state-based interface. But Matplotlib has another interface, which is the object-oriented interface. In this case, we use the instance or object of **`matplotlib.axis.Axis`** class on the instance or object of the **`matplotlib.figure.Figure`** class. Let’s take a quick look at what figures and axis mean in Matplotlib.

The Matplotlib figure is the top-level container to draw all the plot elements, the figure can contain one or more axis, and axis is the added area on the figure used to plot the data, or we can say that axis is the individual plot on the figure.

Let’s see the following example: use an object-oriented interface to plot the simple line we plotted using the previous pyplot interface.

![](images/Figure-11.4.jpg)

**Figure 11.4:** Simple line plot with figure and axis

Let’s understand this Object-Oriented Interface example. In line #2, we have created an instance object fig of the figure.

In line#3, we added axis object with values 0.1,0.1,1,1, corresponding values for the axis or subplots left, bottom, width, and height. In lines #5 and #6, we have given the x-axis and y-axis values list.

In line#7, we called up the method **`plot()`** on axis ax passing the x and y-axis values, which plotted the corresponding plot in axis ax.

In line#8, we called the function **`show()`** to display the plot.

# [The subplot() function in matplotlib](#toc.xhtml_s176a)

Suppose we need to plot multiple plots in one figure in matplotlib, then we can use the **`subplot()`** function. This function takes a number of rows and a number of columns as arguments to generate the subplot.

The following is the coding example to understand the function **`subplot()`**:

# [Example#1 (1 by 2 subplot)](#toc.xhtml_s177a)

![](images/Figure-11.5.jpg)

**Figure 11.5:** The subplot() function -Example#1

In this coding snippet, at line#2, we have invoked the function **`subplot()`**, with the arguments nrows=1 and ncols=2, meaning we want one row and two columns subplots grid. This will return the figure and array of axis.

We can access the subplots using indexes like axis[0], meaning the first subplot, and axis[1], meaning the 2nd subplot. It follows the simple array indexing concept to access the subplot object. Line#7 and #8 are instructed to pass the data to the plot on the subplots.

# [Example#2 (2 by 2 subplot)](#toc.xhtml_s178a)

Let’s see the following code snippet, where we create a 2 by 2 subplot, meaning 4 subplots.

![](images/Figure-11.6.jpg)

**Figure 11.6:** The subplot() function -Example#2

In this example, we have created a two by two subplots grid on the figure. Also, we can see in line #9, and subsequent others, how we have used the indexing concept to access the specific subplot object.

# [Customizing the plot](#toc.xhtml_s179a)

We have a basic idea of creating a plot and subplots in Matplotlib. Let’s learn more about customizing the plots, like setting titles, axis names, and other essential elements to create the plots according to your need. The following are some important settings to customize the plot.

*   **Adding a title**

    To add the title of a subplot, we have the function **`matplotlib.set_title()`**; this function takes the title text and location of the tile as arguments.

    In the following coding snippet, we can see that in line#8, we used the function **`set_titile ()`** with the “Simple line plot” and loc=’center’ as arguments passed to this:

    ![](images/Figure-11.7.jpg)

    **Figure 11.7:** Adding Title to plot

*   **Adding axis labels**

    We have **`matplotlib.set_xlable()`** and **`matplotlib.set_ylable()`** functions to set the axis lables. Let us see the following example to understand it better.

    In the following coding snippet, at lines #11 and #12, we passed the “X-Axis” as the label of the x-axis and “Y-Axis” as the label for the y-axis.

    ![](images/Figure-11.8.jpg)

    **Figure 11.8:** Adding axis labels

*   **Adding text in plot**

    Sometimes, we have to add some text to the plot, so we have the function **`matlotlib.` `text(<x-axis position>, <y-axis position> <text>).`** This function needs three arguments x-axis position, y-axis position, and the text which we want to put on the plot; see the following example to understand it better.

    In the following example, we added the text “Simple Line” at position (3,4), which means x-axis=3 and y-axis=4.

    ![](images/Figure-11.9.jpg)

    **Figure 11.9:** Adding text to plot

*   **Adding markers**

    We can use the **`plot()`** function with the keyword argument marker to specify the (x,y) points on the plot with the specified symbol. In line#18, we set the plot with a circle using ax.plot(x,y, marker=’o’), We can also use markers like marker=’s’, marker=’v’, and others mentioned in the following table:

    ![](images/Figure-11.10.jpg)

    **Figure 11.10:** Adding markers

    | **Marker values** | **Description** |
    | marker=’o’ | Circle |
    | marker=’*’ | Star |
    | marker=’.’ | Point |
    | marker=’,’ | Pixel |
    | marker=’x’ | X |
    | marker=’X’ | Filled X |
    | marker=’+’ | Plus |
    | marker=’P’ | Filled Plus |
    | marker=’s’ | Square |
    | marker=’D’ | Diamond |
    | marker=’d’ | Thin Diamond |
    | marker=’p’ | Pentagon |
    | marker=’H’ | Hexagon |
    | marker=’h’ | Hexagon |
    | marker=’v’ | Downside triangle |
    | marker=’^’ | Upside triangle |
    | marker=’<’ | Left side triangle |
    | ‘>’ | Triangle right |
    | ‘1’ | Tri down |
    | ‘2’ | Tri up |
    | ‘3’ | Tri left |
    | ‘4’ | Tri right |
    | ‘&#124;’ | Vline |
    | ‘_’ | Hline |

*   **Adding the line style, line color, and line width**

    To customize the plot’s line style, we can pass the argument linestyle in the **`plot()`** function with the valid value like ‘:’ for dotted line, ‘--’ for the dashed line, and so on. Similarly, we can use the argument color and linewidth to set the color and width of the plotline.

    In the following example, we can see that in line #18, we have used argument linestyle=”--” to set the plotline as a dashed line, color =’red’ to set the line color Red, and linewidth=’3’ to set the width of line 3 pt:

    ![](images/Figure-11.11.jpg)

    **Figure 11.11:** Line style, color, and width

    We can also use ‘-‘ solid, ‘:’ doted,’-.’ dash-dot as linestyle values.

*   **Adding gridlines**

    We can add the grid lines on the plot using the **`grid()`** function. Let’s see the following example#1 where we have used the **`ax.` `grid()`** function at line #21 and added the x and y axis grid lines on the plot.

    We can also add the grid line specific to the axis; we can see that in example#2 and example#3, where we have added grid lines corresponding to the x and y-axis, respectively.

**Example#1: grid()**

![](images/Figure-11.12.jpg)

**Figure 11.12:** The grid() -example#1

**Example#2: grid(axis=’x’)**

In the following example, we have used an **`ax.` `grid(axis=’x’)`** function to draw the gridline concerning the x-axis:

![](images/Figure-11.13.jpg)

**Figure 11.13:** The grid() -example#2

**Example#3: grid(axis=’y’)**

In the following example, we have used an **`ax.grid(axis=’y’)`** function to draw the gridline concerning the y-axis:

![](images/Figure-11.14.jpg)

**Figure 11.14:** The grid() -example#3

*   **Setting the axis limits**

    Though, Matplotlib automatically puts the minimum and maximum values which have been displayed among the axis (like x-axis or y-axis), it also provides the function like **`set_xlim()`** and **`set_ylim()`** functions to set the limit of the axis values.

    ![](images/Figure-11.15.jpg)

    **Figure 11.15:** Setting axis limits

*   **Adding the ticks and ticklables**

    Matplotlib provided the functions **`set_xticks()`**, **`set_xticklables()`**, **`set_ytickes()`** and **`set_yticklables()`** to set the ticks and tick lables along the x and y axis. Let’s see the following example to understand this better:

    **Example#1 set_xticks() and set_xticklables()**

    In this example, we can see in the following coding snippet that in lines #15 and line #16, we set the ticks and tick labels for the x-axis:

    ![](images/Figure-11.16.jpg)

    **Figure 11.16:** Adding Ticks and Ticklables -Example#1

    **Example#2 set_yticks() and set_yticklables()**

    In this example, we can see in the following coding snippet that in lines #15 and line #16, we set the ticks and tick labels for the y-axis:

    ![](images/Figure-11.17.jpg)

    **Figure 11.17:** Adding ticks and ticklables -Example#1

# [Some basic types of plots in matplotlib](#toc.xhtml_s180a)

Matplotlib has various functions to plot multiple plots representing the data for specific purposes: bar graphs, histograms, and so on. Some of them we will discuss below:

*   **Bar graph**

    A bar graph has been used to plot the categorical data. Matplotlib has the function **`bar()`** to plot the bar graph.

    ![](images/Figure-11.18.jpg)

    **Figure 11.18:** Bar graph

*   **Histograms**

    Histograms are good for showing the frequency distributions of numerical data. Matplotlib has the function **`hist()`** to plot the histogram. In the following coding snippet, we have plotted a histogram to see the range of employee salaries distributed among employees:

    ![](images/Figure-11.19.jpg)

    **Figure 11.19:** Histograms

*   **Scatter plots**

    A scatter plot is used to compare the variables and also to compare how much one variable is affected by another. Matplotlib has the function **`scatter()`** to plot the scatter graph.

    The following example is a scattered plot with scaled dots to see the profits among products:

    ![](images/Figure-11.20.jpg)

    **Figure 11.20:** Scatter plot

*   **Pie charts**

    Pie charts are suitable to represent the contribution of data. Matplotlib has the function **`pie()`** to plot the pie chart. In the following example, we planned a pie chart of the student numbers and enrollment in the different courses:

    ![](images/Figure-11.21.jpg)

    **Figure 11.21:** Pie Chart

# [Export the plot into a file](#toc.xhtml_s181a)

We can export the plot into a pdf file and a jpeg image file. Matplotlib has functions for both methods. Let’s see the following examples:

*   **Export the plot into a jpeg file**

    We can save the plot into a pdf file and a jpeg image file. Matplotlib has the function **`savefig()`**. In line #11, we save the fig (plotted pie chart ) as a jpeg file in the following example:

    ![](images/Figure-11.22.jpg)

    **Figure 11.22:** Export to jpeg

    The following is the jpeg image of the plot that we have saved:

    ![](images/Figure-11.23.jpg)

    **Figure 11.23:** Exported plot into jpeg

*   **Export the plot into a pdf file**

    Exporting the plot to a pdf file cannot be done directly; we will use the **`savefig()`** function, but to accomplish this, we need to take the help of the pdf pages module from **`matplotlib.backend.backendpdf`**. Let’s understand the following example. In the following example, we have imported Pdf pages in line#2, then created the mypdf as an object using **`Pdfpages()`** in line #12 with the file name as an argument. After that, we executed the **`savefig()`** function by passing object **fig** as the argument value.

    ![](images/Figure-11.24.jpg)

    **Figure 11.24:** Export to pdf

    The following is the snippet of the pdf for the plot we have exported to the pdf file:

    ![](images/Figure-11.25.jpg)

    **Figure 11.25:** Exported plot in pdf

    So, by using these approaches that we discussed earlier, we can export or save our plot into the files for future use.

# [Conclusion](#toc.xhtml_s182a)

In this chapter, we have learned about the various features and functions of the Matplotlib library. We understand and have good hands-on practice on Matplotlib, how to use that, and various other useful functions and methods that we need for data visualization.

We have covered all the essential basics of data analysis concepts, tools, and necessary Python libraries, which we need for data analysis. In the next chapter, we will connect all the pictures and solve a full-length data analysis task using our gathered knowledge.

# [Questions](#toc.xhtml_s183a)

1.  What is Matplotlib, and why is it so popular?
2.  What is the figure and axis in matplotlib?
3.  Is object-oriented API available for plotting the data in matplotlib?
4.  How can we plot a bar graph, histogram, scatter plot, and pie chart in matplotlib?
5.  How to export the plot into a pdf and jpeg file?

# [CHAPTER 12](#toc.xhtml_c12)

# [Connecting Dots – Step-by-step Data Analysis and Hands-on Use Case](#toc.xhtml_c12)

We have covered the basic building block of Python programming language, the basics of data analysis, and some important Python libraries like Pandas, NumPy, and Matplotlib. So, to perform any basic data analysis task now, we are ready with all the necessary prerequisites.

In this chapter, we will discuss an end-to-end data analysis problem and perform an end–to–end data analysis task where we can utilize our past knowledge, which we have learned in previous chapters.

# [Structure](#toc.xhtml_s184a)

In this chapter, we will discuss the following topics:

*   Understanding the data set
*   Understanding the problem statement
*   Importing the dataset into DataFrame
*   Exploring, selecting, cleaning, and preparing the data
*   Performing the data analysis and plotting the summary

# [Objectives](#toc.xhtml_s185a)

After studying this chapter, you should be able to:

*   Understanding how to solve real-time data analysis problems
*   Reading and analyzing the data from an external file
*   Finding answers by analyzing the data and plotting the results

# [Understanding the Dataset](#toc.xhtml_s186a)

Our dataset will be taken from the World Bank (**[https://data.worldbank.org/](https://data.worldbank.org/)**). Youth Global Unemployment Rate information: unemployment is a significant indicator. This data set contains 267 countries’ youth unemployment information from 1991 to 2021.

This dataset has the following columns:

**`‘Country Name’, ‘Country Code’, ‘1991’, ‘1992’, ‘1993’, ‘1994’, ‘1995’,`**

**`‘1996’, ‘1997’, ‘1998’, ‘1999’, ‘2000’, ‘2001’, ‘2002’, ‘2003’, ‘2004’,`**

**`‘2005’, ‘2006’, ‘2007’, ‘2008’, ‘2009’, ‘2010’, ‘2011’, ‘2012’, ‘2013’,`**

**`‘2014’, ‘2015’, ‘2016’, ‘2017’, ‘2018’, ‘2019’, ‘2020’, ‘2021`**

**`Country Name`** column contains the name of the country, the **`Country Code`** has the three character country code, and the rest of the columns with year (like 1991,1992….2021) contain the unemployment rate for that particular year.

# [Problem statement](#toc.xhtml_s187a)

We need to analyze the youth global unemployment dataset for the last five years, from 2017 to 2021, to get the answers for the following points and plot the results:

*   List all the countries where youth unemployment is greater than or equal to 25% in 2021.
*   List all countries where youth unemployment is less than or equal to 1% in 2021.
*   Top 10 countries that have an average high rate of youth unemployment from 2017 to 2021
*   Top 10 countries that have an average low rate of youth unemployment from 2017 to 2021
*   Top 10 countries that have a high COVID impact (for years 2019 and 2020)
*   Top 10 countries that have a less COVID impact (for years 2019 and 2020)

# [Step by step example to perform the data analysis on a given dataset](#toc.xhtml_s188a)

Now, we have an idea about our dataset, and we also know about the problem statement and the points we need to analyze and get the information about those from the given dataset. The following is the step-by-step process for this:

1.  Importing the dataset into DataFrame:

    The very first task is to import the required libraries. In this case, we need Pandas and Matplotlib, so you can see in the following coding snippet that we imported these libraries:

    ![](images/Figure-12.1.jpg)

    **Figure 12.1:** Importing Data

    Also, in line #3, we imported the dataset CSV into the pandas DataFrame.

2.  Exploring, selecting, cleaning, and preparing the data:
    1.  See the columns:

        We can use the **`data.columns`** to get all columns from the dataframe data.

        ![](images/Figure-12.2.jpg)

        **Figure 12.2:** Display the columns

    2.  Display the top 5 rows from the DataFrame data:

        In the following coding snippet, we used **`data.head()`** to display the top five rows of the DataFrame data:

        ![](images/Figure-12.3.jpg)

        **Figure 12.3:** head()

    3.  Display the last five rows from the data frame data:

        In the following coding snippet, we used **`data.tail()`** to display the bottom five rows of the data frame data:

        ![](images/Figure-12.4.jpg)

        **Figure 12.4:** tail()

    4.  Display the shape of the DataFrame (rows and columns):

        In the following coding snippet, we used **`data.shape()`** to display the shape of the DataFrame data; it has 266 rows and 33 columns.

        ![](images/Figure-12.5.jpg)

        **Figure 12.5:** Display the shape

    5.  Selecting the subset of data from the given dataset:

        As mentioned in the problem statement, we need to do our data analysis for the given points from 2017 to 2021\. So, it is better if we select only that subset of data. In the following coding snippet, we did the same:

        As you see in the following coding snippet, we used the iloc function and passed the range of rows and subset of columns to slice the specific data from the DataFrame and created a new DataFrame **`data_5yr`**.

        **`Data.iloc[:,[0,1,28,29,30,32,32]]`**, here 0,1,28,29,30,31,32 are the corresponding column index for the columns: Country Name, Country Code, 2017, 2018, 2019, 2020 and 2021 of the DataFrame.

        ![](images/Figure-12.6.jpg)

        **Figure 12.6:** Slicing the data

        We can see the columns of the new DataFrame (**`data_5yr`**) by using **`data_5yr.columns`**.

        ![](images/Figure-12.7.jpg)

        **Figure 12.7:** Display the columns

    6.  Check for null values.

        We used the **`isnull()`** function to check the null values present in the data frame. In the following example, we can see that some columns have null values:

        ![](images/Figure-12.8.jpg)

        **Figure 12.8:** Checking for the nulls count

    7.  Dropping the rows with null values.

        The following coding snippet contains the code to drop the rows that have null values in columns 2017, 2018, 2019,2020, and 2021; if any country does not have unemployment information, then it’s better to drop that row. We did the same in the following coding snippet:

        ![](images/Figure-12.9.jpg)

        **Figure 12.9:** Dropping null values

        We can see no null present after dropping the null rows from the DataFrame.

    8.  Check for the duplicates:

        In the following coding snippet, I have checked for duplicates and found that there is no duplicate data present:

        ![](images/Figure-12.10.jpg)

        **Figure 12.10:** Checking for the duplicates

    9.  Checking the datatypes of the columns:

        In the following coding snippet, we printed the data types for all columns in the DataFrame:

        ![](images/Figure-12.11.jpg)

        **Figure 12.11:** Display the data types of columns

    10.  Sorting the DataFrame:

        In the following coding snippet, we sorted the data frame on the column **Country Name**:

        ![](images/Figure-12.12.jpg)

        **Figure 12.12:** Sorting the data frame

    11.  Setting the index :

        We set the **Country Code** column as an index in the following coding snippet:

        ![](images/Figure-12.13.jpg)

        **Figure 12.13:** Set the columns as an index

    12.  Adding two new columns, **`5yrs_avg`** and **`covid_Yr_diff`** :

        To analyze some points, we need the latest five years (from 2017 to 2021) of average unemployment information. So for that, we have to calculate the average values using from 2017 to 2021 information and we need to store them in some columns in an existing data frame. In our case, we are using the column name **`5yrs_avg`**.

        In the following coding, the snippet has the code for the same; in line #1, we took the subset of columns (2017, 2018, 2019, 2020, and 2021) and calculated the average row-wise (axis =1), then stored that in column **`5yrs_avg`**, in data frame **`data_5r`**.

        In line #2, we displayed the same data frame with a new column **`5yrs_avg`**.

        ![](images/Figure-12.14.jpg)

        **Figure 12.14:** Adding column 5yrs_avg

        Similarly, we need another column with the difference between 2019 and 2020 information to be used on the impact of the COVID situation on unemployment. Here, we have the assumption to ignore all other factors for a change in unemployment except COVID. The following is the coding snippet where we calculated a new column **`covid_Yr_diff`** in the existing DataFrame:

        ![](images/Figure-12.15.jpg)

        **Figure 12.15:** Adding column covid_Yr_diff

    13.  Plotting the **`5yer_avg`** unemployment data:

        The following is the coding snippet and the plotted bar graph for the **`5yer_avg`** unemployment rate corresponding to all countries (x-axis: countries, y-axis: unemployment rate):

        ![](images/Figure-12.16.jpg)

        **Figure 12.16:** The 5yer_avg unemployment data plot

So, we have prepared a complete data frame for the following analysis task:

1.  Performing the data analysis and plotting the summary of them:

    So, we have prepared a complete data frame ready for the subsequent analysis task.

    1.  List all countries where youth unemployment is greater than or equal to 25% in 2021\.

        In the following coding, we have tried to select all records with an unemployment rate of more than or equal to 25%: so we got three countries under this condition:

        ![](images/Figure-12.17.jpg)

        **Figure 12.17:** Unemployment >=25

2.  List all countries where youth unemployment is less than or equal to 1% in 2021\.

    In the following coding, we have tried to select all records with an unemployment rate less than or equal to 1 %: so we got three countries under this condition:

    ![](images/Figure-12.18.jpg)

    **Figure 12.18:** unemployment <=1

3.  Top 10 countries that have an average high rate of youth unemployment from 2017 to 2021\.

    In the following coding snippet in line #1, we have the first sort of the data for column **`5yr_avg`** in descending order, which means the highest value at the top. We sliced the top ten rows from this, and this way, we got the top 10 countries with a high average youth unemployment rate from 2017 to 2021.

    ![](images/Figure-12.19.jpg)

    **Figure 12.19:** Top 10 countries that have an avg. high unemployment from 2017 to 2021

    In the following coding snippet, the plot of the top 10 countries with a high average youth unemployment rate from 2017 to 2021 is shown:

    ![](images/Figure-12.20.jpg)

    **Figure 12.20:** Plot for the top 10 countries that have an avg high unemployment from 2017 to 2021

4.  Top 10 countries that have an average low rate of youth unemployment from 2017 to 2021\.
    *   In the following coding snippet in line #1, we have the first sort of the data for column **`5yr_avg`** in ascending order, which means the lowest value at the op. Then, we sliced the top ten rows from this, and this way, we have got the information about top ten countries that have an average low rate of youth unemployment from 2017 to 2021\.

        ![](images/Figure-12.21.jpg)

        **Figure 12.21:** Top 10 countries that have an Avg low unemployment from 2017 to 2021

        In the following coding snippet, the plot of the top 10 countries with a low average youth unemployment rate from 2017 to 2021 is shown:

        ![](images/Figure-12.22.jpg)

        **Figure 12.22:** Plot for the Top 10 countries that have an Avg low unemployment from 2017 to 2021

5.  Top 10 countries that have a high covid impact on the unemployment rate (for the immediate year 2019 and the covid year 2020).

    In the following coding snippet in line #1, we have the first sort of the data for the column **`covid_Yr_diff`** (this column calculated as 2020 - 2019 values) in descending order, which means the highest value at the top. We sliced the top ten rows from this, and this way, we got the top 10 that have a high COVID impact (for the immediate year 2019 and the COVID year 2020)**.**

    ![](images/Figure-12.23.jpg)

    **Figure 12.23:** Top 10 countries that have a high COVID impact on unemployment

    The following is the coding snippet of the plot of the top ten countries with a high COVID impact (for the immediate year 2019 and the COVID year 2020):

    ![](images/Figure-12.24.jpg)

    **Figure 12.24:** Plot for Top 10 countries that have a high COVID impact on unemployment

6.  Top 10 countries that have a less COVID impact (for the immediate year 2019 and the COVID year 2020).

    In the following coding snippet in line #1, we have the first sort of the data for column **`covid_Yr_diff`** (this column is calculated as 2020 - 2019 for values) in ascending order, which means the highest value is at the top. We sliced the top ten rows from this, and this way, we got the top 10 that have a less COVID impact (for the immediate year 2019 and the COVID year 2020)**.**

    ![](images/Figure-12.25.jpg)

    **Figure 12.25:** Top 10 countries that have a less COVID impact on unemployment

    The following is the coding snippet to plot the top ten countries with less COVID impact (for the immediate year 2019 and the COVID year 2020):

    ![](images/Figure-12.26.jpg)

    **Figure 12.26:** Plot for top 10 countries that have a less COVID impact on unemployment

# [Conclusion](#toc.xhtml_s189a)

In this chapter, we have solved a complete data analysis problem step by step. We perform various tasks importing the data into the DataFrame, exploring and understanding the nature of data, and cleaning and preparing the data according to the problem so that it can be used to answer the question by analyzing the data.

We completed a full hands-on example in this chapter. Also, we have plotted our results which we have got after doing data analysis.

If you have completed till here, you will now understand the Python basic blocks, data analysis, and some famous data analysis libraries. You will also have a good idea of solving real-time data analysis problems.

# [Index](#toc.xhtml_ind)

A

aggregate function [142](#c09.xhtml_page142)

Anaconda

downloading [10](#c02.xhtml_page10)

installation, testing [17](#c02.xhtml_page17)

installing [10](#c02.xhtml_page10)-[16](#c02.xhtml_page16)

AND/OR condition

with if statements [69](#c04.xhtml_page69), [70](#c04.xhtml_page70)

anonymous functions [88](#c06.xhtml_page88)

append() function [146](#c09.xhtml_page146)

arguments

keyword arguments [86](#c06.xhtml_page86)

key-word variable-length arguments [88](#c06.xhtml_page88)

positional arguments [85](#c06.xhtml_page85), [86](#c06.xhtml_page86)

positional variable-length arguments [87](#c06.xhtml_page87)

variable-length/arbitrary arguments [86](#c06.xhtml_page86)

arithmetic operators [24](#c03.xhtml_page24)

coding example [25](#c03.xhtml_page25)

array() function [173](#c10.xhtml_page173)

assignment operators [28](#c03.xhtml_page28)

coding examples [29](#c03.xhtml_page29)

B

bar graph [228](#c11.xhtml_page228)

bitwise operators

coding examples [31](#c03.xhtml_page31)

Bitwise operators [31](#c03.xhtml_page31)

built-in data types [34](#c03.xhtml_page34)

dictionaries [57](#c03.xhtml_page57)

list [41](#c03.xhtml_page41)

numeric [34](#c03.xhtml_page34)

sets [52](#c03.xhtml_page52)

string [38](#c03.xhtml_page38)

tuples [48](#c03.xhtml_page48)

C

Centrum Wiskunde & Informatica (CWI) [2](#c01.xhtml_page2)

close() function [98](#c07.xhtml_page98)

concat() function [154](#c09.xhtml_page154)

conditional statements

AND/OR condition, with if statements [69](#c04.xhtml_page69), [70](#c04.xhtml_page70)

if…else statement [65](#c04.xhtml_page65), [66](#c04.xhtml_page66)

if statement [64](#c04.xhtml_page64), [65](#c04.xhtml_page65)

nested if statement [67](#c04.xhtml_page67)-[69](#c04.xhtml_page69)

D

data analysis [106](#c08.xhtml_page106)

data types [111](#c08.xhtml_page111)

descriptive data analysis [107](#c08.xhtml_page107)

diagnostic data analysis [108](#c08.xhtml_page108)

importance [107](#c08.xhtml_page107)

predictive data analysis [108](#c08.xhtml_page108)

prescriptive data analysis [108](#c08.xhtml_page108)

tools, using [111](#c08.xhtml_page111)

use case [237](#c12.xhtml_page237)-[250](#c12.xhtml_page250)

versus, data analytics [106](#c08.xhtml_page106), [107](#c08.xhtml_page107)

data analysis process flow [108](#c08.xhtml_page108)

data analysis [110](#c08.xhtml_page110)

data cleaning [110](#c08.xhtml_page110)

data collection [109](#c08.xhtml_page109)

data interpretation and result summarization [110](#c08.xhtml_page110)

data preparation [110](#c08.xhtml_page110)

data visualization [110](#c08.xhtml_page110)

requirements, gathering and planning [109](#c08.xhtml_page109)

DataFrame. *See* pandas DataFrame

DataFrame.columns [127](#c09.xhtml_page127)

DataFrame.describe() [126](#c09.xhtml_page126)

DataFrame.dtypes [127](#c09.xhtml_page127)

DataFrame.head(n) [125](#c09.xhtml_page125)

DataFrame.info() [126](#c09.xhtml_page126)

DataFrame.replace() [140](#c09.xhtml_page140)

DataFrame.shape [124](#c09.xhtml_page124)

DataFrame.tail(n) [125](#c09.xhtml_page125)

data structures, in Pandas

DataFrame [117](#c09.xhtml_page117)

pandas series [117](#c09.xhtml_page117)

data types, for data analysis

semi-structured data [111](#c08.xhtml_page111)

structured data [111](#c08.xhtml_page111)

unstructured data [111](#c08.xhtml_page111)

data types, in NumPy [181](#c10.xhtml_page181), [182](#c10.xhtml_page182)

examples [185](#c10.xhtml_page185)

float data type [184](#c10.xhtml_page184)

int examples [183](#c10.xhtml_page183)

structure data type [185](#c10.xhtml_page185), [186](#c10.xhtml_page186)

data visualization [210](#c11.xhtml_page210), [211](#c11.xhtml_page211)

default arguments [86](#c06.xhtml_page86)

descriptive data analysis [107](#c08.xhtml_page107)

diagnostic data analysis [108](#c08.xhtml_page108)

dictionaries [57](#c03.xhtml_page57)

element membership, checking [59](#c03.xhtml_page59)

elements, adding [58](#c03.xhtml_page58)

item, removing [59](#c03.xhtml_page59)

items, accessing [58](#c03.xhtml_page58)

iterating [60](#c03.xhtml_page60)

key or value iterable, converting into [61](#c03.xhtml_page61)

list of keys, obtaining [60](#c03.xhtml_page60)

list of tuples, obtaining [60](#c03.xhtml_page60)

list of values, obtaining [60](#c03.xhtml_page60)

working with [58](#c03.xhtml_page58)

drop_duplicates() function [133](#c09.xhtml_page133)

drop() function [152](#c09.xhtml_page152)

dropna() function [134](#c09.xhtml_page134)

dropna(subset) [135](#c09.xhtml_page135)

duplicated() function [132](#c09.xhtml_page132)

E

else statement

using, with loops [78](#c05.xhtml_page78), [79](#c05.xhtml_page79)

F

file

closing [97](#c07.xhtml_page97), [98](#c07.xhtml_page98)

content, reading [99](#c07.xhtml_page99)-[101](#c07.xhtml_page101)

content, writing [101](#c07.xhtml_page101), [102](#c07.xhtml_page102)

opening [96](#c07.xhtml_page96), [97](#c07.xhtml_page97)

fillna() function [136](#c09.xhtml_page136)

filter() function

using [89](#c06.xhtml_page89)

for loop [76](#c05.xhtml_page76)

function

arguments [85](#c06.xhtml_page85)

definition [84](#c06.xhtml_page84), [85](#c06.xhtml_page85)

parameters [85](#c06.xhtml_page85)

G

groupby() function [141](#c09.xhtml_page141)

H

histograms [228](#c11.xhtml_page228)

I

identity operators [33](#c03.xhtml_page33)

code examples [33](#c03.xhtml_page33)

if…else statement [65](#c04.xhtml_page65), [66](#c04.xhtml_page66)

if statement [64](#c04.xhtml_page64), [65](#c04.xhtml_page65)

indentation [64](#c04.xhtml_page64)

IPython [111](#c08.xhtml_page111)

J

join() function [162](#c09.xhtml_page162)-[165](#c09.xhtml_page165)

Jupyter Notebook

running [18](#c02.xhtml_page18)-[20](#c02.xhtml_page20)

testing [21](#c02.xhtml_page21)

K

Key Performance Indicators (KPIs) [107](#c08.xhtml_page107)

keyword argument [86](#c06.xhtml_page86)

key-word variable-length arguments [88](#c06.xhtml_page88)

L

lambda function

using, with filter() [89](#c06.xhtml_page89)

using, with map() [89](#c06.xhtml_page89)

using, with reduce() [90](#c06.xhtml_page90)

writing [88](#c06.xhtml_page88)

list [41](#c03.xhtml_page41)

concatenation [43](#c03.xhtml_page43)

element count [46](#c03.xhtml_page46)

element membership, checking [45](#c03.xhtml_page45)

elements, adding [42](#c03.xhtml_page42)

item, removing [44](#c03.xhtml_page44)

items, accessing [42](#c03.xhtml_page42)

items, sorting [45](#c03.xhtml_page45)

length [46](#c03.xhtml_page46)

repetition [43](#c03.xhtml_page43)

slicing [46](#c03.xhtml_page46)

string, converting into [47](#c03.xhtml_page47)

tuple, converting into [47](#c03.xhtml_page47)

updating [44](#c03.xhtml_page44)

working with [42](#c03.xhtml_page42)

logical operators [30](#c03.xhtml_page30)

coding examples [30](#c03.xhtml_page30)

loop control statements [79](#c05.xhtml_page79)

break [79](#c05.xhtml_page79)

continue [80](#c05.xhtml_page80)

pass [80](#c05.xhtml_page80)

loops

else statement, using with [78](#c05.xhtml_page78), [79](#c05.xhtml_page79)

for loop [76](#c05.xhtml_page76)

nested loop [77](#c05.xhtml_page77)

while loop [74](#c05.xhtml_page74), [75](#c05.xhtml_page75)

M

map() function

using [89](#c06.xhtml_page89)

Matplotlib [112](#c08.xhtml_page112), [211](#c11.xhtml_page211)

object-oriented API [213](#c11.xhtml_page213), [214](#c11.xhtml_page214)

plot, customizing [216](#c11.xhtml_page216)-[227](#c11.xhtml_page227)

simple line plot [212](#c11.xhtml_page212)

subplot() function [214](#c11.xhtml_page214)

working with [211](#c11.xhtml_page211)

membership operators [32](#c03.xhtml_page32)

coding examples [33](#c03.xhtml_page33)

merge() function [157](#c09.xhtml_page157)-[161](#c09.xhtml_page161)

N

nested if statement [67](#c04.xhtml_page67)-[69](#c04.xhtml_page69)

nested loop [77](#c05.xhtml_page77)

for loop [77](#c05.xhtml_page77), [78](#c05.xhtml_page78)

while loop [77](#c05.xhtml_page77)

numeric data types [34](#c03.xhtml_page34)

casting [36](#c03.xhtml_page36)

complex [35](#c03.xhtml_page35)

conversion [36](#c03.xhtml_page36)

float [35](#c03.xhtml_page35)

integers [34](#c03.xhtml_page34)

numeric operations, in NumPy [199](#c10.xhtml_page199)

numpy.mod() [201](#c10.xhtml_page201)

numpy.power() [200](#c10.xhtml_page200)

numpy.reciprocal() [201](#c10.xhtml_page201), [202](#c10.xhtml_page202)

Numpy

numeric operations [199](#c10.xhtml_page199)-[202](#c10.xhtml_page202)

statistical functions [195](#c10.xhtml_page195)-[198](#c10.xhtml_page198)

NumPy [112](#c08.xhtml_page112), [171](#c10.xhtml_page171), [172](#c10.xhtml_page172)

data, reading from files [206](#c10.xhtml_page206), [207](#c10.xhtml_page207)

data types [181](#c10.xhtml_page181)

data, writing into files [204](#c10.xhtml_page204)-[206](#c10.xhtml_page206)

sorting [202](#c10.xhtml_page202)-[204](#c10.xhtml_page204)

numpy.append() [188](#c10.xhtml_page188)

NumPy array [173](#c10.xhtml_page173)

creating [173](#c10.xhtml_page173)-[176](#c10.xhtml_page176)

creating, from numeric range series [177](#c10.xhtml_page177), [178](#c10.xhtml_page178)

creating, with list and tuple [176](#c10.xhtml_page176), [177](#c10.xhtml_page177)

elements, deleting [188](#c10.xhtml_page188)-[190](#c10.xhtml_page190)

elements, inserting [188](#c10.xhtml_page188)-[190](#c10.xhtml_page190)

indexing [178](#c10.xhtml_page178)-[180](#c10.xhtml_page180)

joining [191](#c10.xhtml_page191)-[195](#c10.xhtml_page195)

reshaping [186](#c10.xhtml_page186)-[188](#c10.xhtml_page188)

slicing [178](#c10.xhtml_page178)-[180](#c10.xhtml_page180)

splitting [191](#c10.xhtml_page191)-[194](#c10.xhtml_page194)

numpy.concatenate() [191](#c10.xhtml_page191)

numpy.hsplit() [194](#c10.xhtml_page194)

numpy.hstack() [192](#c10.xhtml_page192)

numpy.insert() [190](#c10.xhtml_page190)

numpy.load() [206](#c10.xhtml_page206)

numpy.loadtxt() [206](#c10.xhtml_page206), [207](#c10.xhtml_page207)

numpy.save() [204](#c10.xhtml_page204)

numpy.savetxt() [205](#c10.xhtml_page205)

numpy.sort() function [202](#c10.xhtml_page202)

numpy.split() [194](#c10.xhtml_page194)

numpy.vstack() [193](#c10.xhtml_page193)

O

object-oriented interface, in Matplotlib [213](#c11.xhtml_page213), [214](#c11.xhtml_page214)

open() function [96](#c07.xhtml_page96)

operators [24](#c03.xhtml_page24)

arithmetic operators [24](#c03.xhtml_page24), [25](#c03.xhtml_page25)

assignment operators [28](#c03.xhtml_page28), [29](#c03.xhtml_page29)

Bitwise operators [31](#c03.xhtml_page31)

identity operators [33](#c03.xhtml_page33)

logical operators [30](#c03.xhtml_page30)

membership operators [32](#c03.xhtml_page32), [33](#c03.xhtml_page33)

relational operators [26](#c03.xhtml_page26), [27](#c03.xhtml_page27)

P

Pandas [111](#c08.xhtml_page111), [115](#c09.xhtml_page115)

data structure [117](#c09.xhtml_page117)

pandas DataFrame

aggregation [142](#c09.xhtml_page142), [143](#c09.xhtml_page143)

column, adding [148](#c09.xhtml_page148)-[151](#c09.xhtml_page151)

concatenating [154](#c09.xhtml_page154)-[156](#c09.xhtml_page156)

creating [117](#c09.xhtml_page117)-[119](#c09.xhtml_page119)

data cleaning [131](#c09.xhtml_page131)-[140](#c09.xhtml_page140)

data, exploring [124](#c09.xhtml_page124)-[127](#c09.xhtml_page127)

data, loading from CSV [119](#c09.xhtml_page119)-[121](#c09.xhtml_page121)

data, loading from Excel file [123](#c09.xhtml_page123)

data, loading from external files [119](#c09.xhtml_page119)

data, loading from JSON file [123](#c09.xhtml_page123), [124](#c09.xhtml_page124)

data, loading from pipe-delimited input file [122](#c09.xhtml_page122)

data, selecting from [128](#c09.xhtml_page128), [129](#c09.xhtml_page129)

data, selecting with multiple conditions [130](#c09.xhtml_page130)

grouping [141](#c09.xhtml_page141), [142](#c09.xhtml_page142)

merging/joining [157](#c09.xhtml_page157)

ranking [145](#c09.xhtml_page145), [146](#c09.xhtml_page146)

row, adding [146](#c09.xhtml_page146)-[148](#c09.xhtml_page148)

row/column, dropping [152](#c09.xhtml_page152), [153](#c09.xhtml_page153)

sorting [143](#c09.xhtml_page143)-[145](#c09.xhtml_page145)

writing, to external files [165](#c09.xhtml_page165)-[168](#c09.xhtml_page168)

pandas library

defining [115](#c09.xhtml_page115)

need for [115](#c09.xhtml_page115), [116](#c09.xhtml_page116)

pandas series [117](#c09.xhtml_page117)

creating [117](#c09.xhtml_page117)

pie chart [230](#c11.xhtml_page230)

plot

bar graph [228](#c11.xhtml_page228)

customizing [216](#c11.xhtml_page216)-[227](#c11.xhtml_page227)

exporting, into file [231](#c11.xhtml_page231)-[233](#c11.xhtml_page233)

histograms [228](#c11.xhtml_page228), [229](#c11.xhtml_page229)

pie charts [230](#c11.xhtml_page230)

scatter plot [229](#c11.xhtml_page229), [230](#c11.xhtml_page230)

types [227](#c11.xhtml_page227)

positional arguments [85](#c06.xhtml_page85)

positional variable-length argument [87](#c06.xhtml_page87)

predictive data analysis [108](#c08.xhtml_page108)

prescriptive data analysis [108](#c08.xhtml_page108)

Python

conditional statements [64](#c04.xhtml_page64)

features [3](#c01.xhtml_page3)-[5](#c01.xhtml_page5)

file, working with [96](#c07.xhtml_page96)

history [2](#c01.xhtml_page2)

indentation [64](#c04.xhtml_page64)

loop construct [74](#c05.xhtml_page74)

testing, in interactive shell [17](#c02.xhtml_page17), [18](#c02.xhtml_page18)

use cases [5](#c01.xhtml_page5)

versions [2](#c01.xhtml_page2)

Python modules [91](#c06.xhtml_page91)

creating [91](#c06.xhtml_page91)

using [92](#c06.xhtml_page92)-[94](#c06.xhtml_page94)

R

rank() function [145](#c09.xhtml_page145)

read() function [99](#c07.xhtml_page99), [100](#c07.xhtml_page100)

readline() function [100](#c07.xhtml_page100)

readlines() function [101](#c07.xhtml_page101)

reduce() function

using [90](#c06.xhtml_page90)

relational operators [26](#c03.xhtml_page26)

coding examples [27](#c03.xhtml_page27)

replace() function [136](#c09.xhtml_page136)

S

scatter plot [229](#c11.xhtml_page229)

sets [52](#c03.xhtml_page52)

element membership, checking [54](#c03.xhtml_page54)

elements, adding [52](#c03.xhtml_page52)

items, accessing [52](#c03.xhtml_page52)

items, removing [53](#c03.xhtml_page53)

list, converting into [57](#c03.xhtml_page57)

operations [55](#c03.xhtml_page55)

string, converting into [57](#c03.xhtml_page57)

tuple, converting into [57](#c03.xhtml_page57)

working with [52](#c03.xhtml_page52)

simple line plot

creating [212](#c11.xhtml_page212)

sort_index() function [143](#c09.xhtml_page143)

sorting, in NumPy [202](#c10.xhtml_page202)

examples [203](#c10.xhtml_page203), [204](#c10.xhtml_page204)

sort_value() function [143](#c09.xhtml_page143)

statistical functions, in NumPy

numPy.amaz() [195](#c10.xhtml_page195)

numPy.amin() [195](#c10.xhtml_page195)

numpy.average() [197](#c10.xhtml_page197)

numpy.mean() [196](#c10.xhtml_page196)

numPy.median() [197](#c10.xhtml_page197)

numpy.percentile() [198](#c10.xhtml_page198), [199](#c10.xhtml_page199)

numpy.std() [198](#c10.xhtml_page198)

numpy.var() [198](#c10.xhtml_page198)

string [38](#c03.xhtml_page38)

built-in methods [40](#c03.xhtml_page40), [41](#c03.xhtml_page41)

components [39](#c03.xhtml_page39)

concatenation [40](#c03.xhtml_page40)

operations [40](#c03.xhtml_page40)

subplot() function [214](#c11.xhtml_page214)

example [214](#c11.xhtml_page214), [215](#c11.xhtml_page215)

T

tools, for data analysis

IPython [111](#c08.xhtml_page111)

Matplotlib [112](#c08.xhtml_page112)

NumPy [112](#c08.xhtml_page112)

Pandas [111](#c08.xhtml_page111)

tuple [48](#c03.xhtml_page48)

concatenation [49](#c03.xhtml_page49)

element membership, checking [50](#c03.xhtml_page50)

elements, adding [49](#c03.xhtml_page49)

items, accessing [48](#c03.xhtml_page48)

list, converting into [51](#c03.xhtml_page51)

repetition [49](#c03.xhtml_page49)

slicing [50](#c03.xhtml_page50)

string, converting into [51](#c03.xhtml_page51)

working with [48](#c03.xhtml_page48)

U

use case

data analysis, on dataset [237](#c12.xhtml_page237)-[250](#c12.xhtml_page250)

dataset [236](#c12.xhtml_page236)

problem statement [236](#c12.xhtml_page236)

use cases, Python

Artificial Intelligence and Machine Learning [6](#c01.xhtml_page6)

automation [5](#c01.xhtml_page5)

data analytics [6](#c01.xhtml_page6)

finance and banking [6](#c01.xhtml_page6)

healthcare [5](#c01.xhtml_page5)

web scraping [5](#c01.xhtml_page5)

V

variable-length/arbitrary arguments [86](#c06.xhtml_page86)

variables [24](#c03.xhtml_page24)

defining rules [24](#c03.xhtml_page24)

W

while loop [74](#c05.xhtml_page74)

example [75](#c05.xhtml_page75)

write() function [101](#c07.xhtml_page101)