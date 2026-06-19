![](images/cover.jpg)

![Cover: An Introduction to R and Python For Data Analysis: A Side-By-Side Approach, written by Taylor R. Brown, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business, a Chapman and Hall book.](images/cover.jpg)

Designed cover image: © Taylor R. Brown

MATLAB® is a trademark of The MathWorks, Inc. and is used with permission. The MathWorks does not warrant the accuracy of the text or exercises in this book. This book's use or discussion of MATLAB® software or related products does not constitute endorsement or sponsorship by The MathWorks of a particular pedagogical approach or particular use of the MATLAB® software.

First edition published 2023

by CRC Press

6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2023 Taylor R. Brown

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot as- sume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including pho- tocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](https://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*:Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-20325-6 (hbk)

ISBN: 978-1-032-20338-6 (pbk)

ISBN: 978-1-003-26324-1 (ebk)

DOI: [10.1201/9781003263241](https://doi.org/10.1201/9781003263241)

Typeset in Latin Modern font

by KnowledgeWorks Global Ltd.

*Publisher's note:*This book has been prepared from camera-ready copy provided by the authors.

Access the companion website:[https://github.com/tbrown122387/r_and_python_book/tree/master/data](https://github.com/tbrown122387/r_and_python_book/tree/master/data)

To Clare

# List of Figures

1.  [1.1 RStudio](#chapter1.xhtml_fig1_1).

2.  [1.2 Anaconda navigator](#chapter1.xhtml_fig1_2).

3.  [1.3 Spyder](#chapter1.xhtml_fig1_3).

4.  [3.1 An indicator function](#chapter3.xhtml_fig3_1).

5.  [3.2 The marginal density of Y](#chapter3.xhtml_fig3_2).

6.  [10.1 The environment window in RStudio](#chapter10.xhtml_fig10_1).

7.  [11.1 Visualizing our three functions](#chapter11.xhtml_fig11_1).

8.  [13.1 A simple histogram](#chapter13.xhtml_fig13_1).

9.  [13.2 Some scatterplots](#chapter13.xhtml_fig13_2).

10.  [13.3 A second scatterplot](#chapter13.xhtml_fig13_3).

11.  [13.4 Adding some color](#chapter13.xhtml_fig13_4).

12.  [13.5 Changing scales](#chapter13.xhtml_fig13_5).

13.  [13.6 Changing the fill](#chapter13.xhtml_fig13_6).

14.  [13.7 Changing the fill again](#chapter13.xhtml_fig13_7).

15.  [13.8 Another simple histogram](#chapter13.xhtml_fig13_8).

16.  [13.9 Side-by-side line plots in matplotlib](#chapter13.xhtml_fig13_9).

17.  [14.1 A scatterplot matrix](#chapter14.xhtml_fig14_1).

18.  [14.2 Plotting an empirical cumulative distribution function](#chapter14.xhtml_fig14_2).

19.  [15.1 Our spline function](#chapter15.xhtml_fig15_1).

20.  [15.2 Monte Carlo approximations versus exact evaluations](#chapter15.xhtml_fig15_2).

21.  [15.3 Monte Carlo: With and without common random numbers](#chapter15.xhtml_fig15_3).

# Welcome

## Teaching a Course With This Textbook

You will notice that some of the exercise questions are unusually specific. For example, they will ask the student to assign the answer in a certain form to a variable with a very specific name. This is because they are written with automatic grading in mind.

All of the exercises in this text have been very generously “battle tested” by the Fall 2021 STAT 5430 class at the University of Virginia.

## License(s)

The textbook is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License. The code used to generate the text is licensed under a Creative Commons Zero v1.0 Universal license.

# Preface

## About this book

This book is written to be used in a computing class that teaches both R and Python to graduate students in a statistics or data science department. This book is written for students that do not necessarily possess any previous familiarity with writing code.

*   If you are using them for analyzing data, R and Python do a lot of the same things in pretty similar ways, so it does not always make sense to either a.) teach one language after the other, or b.) choose one over the other. The side-by-side approach helps to teach/learn more, save time, and reinforce shared concepts and key differences.

*   This text does not describe statistical modeling techniques in detail, but many exercises will ask students to implement them. These exercises will not assume mathematical familiarity. The objective is to test programming ability, and an added benefit is that the work might be useful later in their careers.

*   This book is written for aspiring data scientists, not necessarily aspiring software developers. Why do I draw the distinction? When discussing different types, for example, I do not discuss data structures in any depth. Rather, I discuss examples of applications where different types would be most useful.

*   Generally speaking, chapters should be read in order, but occasionally skipping ahead can be beneficial. Later chapters are more may assume some familiarity with previous chapters. Also, within a chapter's section, sometimes a discussion for a particular topic in Python, say, might follow a discussion about the same topic in R. In this case, the later section will often assume that the previous section has been read first.

## Conventions

Sometimes R and Python code look very similar, or even identical. This is why I usually separate R and Python code into separate sections. However, sometimes I do not, so whenever it is necessary to prevent confusion, I will remind you what language is being used in comments (more about comments in [1.2](#chapter1.xhtml_sec1_2)).

![](images/comp_1.jpg)![](images/comp_2.jpg)

## Installing the Required Software

To get started, you must install both R and Python. The installation process depends on what kind of machine you have (e.g. what type of operating system your machine is running, is your processor 32 or 64 bit, etc.).

Below, I suggest running R with RStudio, and Python with Anaconda, and I provide some helpful links. I suggest downloading these two bundles separately; however, I should note that the recommendation below is not the only installation method. For example: - one can run R and Python without downloading RStudio or Anaconda, - one can install RStudio with Anaconda, - one can run Python from within Rstudio, - one can run Python from within Rstudio that is managed by Anaconda, etc., and - options and procedures are very likely to change over time.

Instructors can prefer alternative strategies, if they wish. If they do, they should verify that Python's version is > =3.6, and R's is > =4.0.0. If so, all the code in this book should run.

### Installing R (and RStudio)

It is recommended that you install R and *RStudio Desktop. RStudio Desktop* is a graphical user interface with many tools that making writing R easier and more fun.

Install R from the Comprehensive R Archive Network (CRAN). You can access instructions for your specific machine by clicking here.[¹](#preface2.xhtml_fn0_1)

You can get RStudio Desktop directly from the company's website[²](#preface2.xhtml_fn0_2).

### Installing Python by Installing Anaconda

It is recommended that you install *Anaconda*, which is a package manager, environment manager, and Python distribution with many third party open source packages. It provides a graphical user interface for us, too, just as RStudio does. You can access instructions for your specific machine and OS by clicking here[³](#preface2.xhtml_fn0_3).

# Part IIntroducing the Basics

# 1Introduction

DOI: [10.1201/9781003263241-1](https://doi.org/10.1201/9781003263241-1)

Now that you have both R and Python installed, we can get started by taking a tour of our two different **integrated development environments** (IDEs), RStudio and Spyder.

In addition, I will also discuss a few topics superficially, so that we can get our feet wet:

*   printing,

*   creating variables, and

*   calling functions.

## 1.1 Hello World in R

Go ahead and open up RStudio. It should look something like this:

I changed my “Editor Theme” from the default to “Cobalt” because it's easier on my eyes. If you are opening RStudio for the first time, you probably see a lot more white. You can play around with the theme, if you wish, after going to Tools - > Global Options - > Appearance.

The **console**, which is located by default on the lower left panel, is the place where all of your code gets run. For short one-liners, you can type the code directly into the console. Try typing the following code in there. Here we are making use of the print() function.

![](images/comp01_1.jpg)

During the semester, we will write more complicated code. Complicated code is usually written incrementally and stored in a text file called a **script**. Click File - > New File - > R Script to create a new script. It should appear at the top left of the RStudio window (see [Figure 1.1](#chapter1.xhtml_fig1_1)). After that, copy and paste the following code into your script window:

![](images/comp01_2.jpg)![A screenshot of the R Studio window with four panels.](images/fig1_1.jpg) <details id="kfig1_1"><summary>Long Description for Figure 1.1</summary> 

The bottom left panel of the R Window has four tabs; Console, Terminal, R Markdown, and Jobs. The Console tab is selected, into which the commands need to be entered. The top left panel shows a plain text editor and has the tabs Source on Save on the left, and Run and Source on the right. Above this are the toolbar, File, Edit, Code, View, Plots, Session, Build, Debug, Profile, Tools, and Help. The top right panel has four tabs; Environment, History, Connections, Tutorial, and Presentation. The environment tab is selected and is empty. The package from the drop down menu, Global environment, is selected. The bottom right panel shows four tabs; Files, Plots, Packages, Help, and Viewer. The Help tab is selected and the screen displays information about adding text to a plot, usage, and arguments.</details> 

[Figure 1.1:](#chapter1.xhtml_b1fig1_1) RStudio.

This script will run five print statements and then create a variable called myName. The print statements are of no use to the computer and will not affect how the program runs. They just display messages to the human running the code.

The variable created on the last line is more important because it is used by the computer, and so it can affect how the program runs. The operator < - is the **assignment operator[¹](#chapter1.xhtml_fn1_1)**. It takes the character constant "Taylor", which is on the right, and stores it under the name myName. If we added lines to this program, we could refer to the variable myName in subsequent calculations.

Save this file wherever you want on your hard drive. Call it awesomeScript.R. Personally, I saved it to my desktop.

After we have a saved script, we can run it by sending all the lines of code over to the console. One way to do that is by clicking the Source button at the top right of the script window (see [Figure 1.1](#chapter1.xhtml_fig1_1)). Another way is that we can use R's source() function[²](#chapter1.xhtml_fn1_2). We can run the following code in the console:

![](images/comp01_3.jpg)

The first line changes the working directory[³](#chapter1.xhtml_fn1_3) to Desktop/. The **working directory** is the first place your program looks for files. You, dear reader, should change this line by replacing Desktop/ to whichever folder you chose to save awesomeScript.R in. If you would like to find out what your working directory is currently set to, you can use getwd().

The second line calls source(). This function finds the script file and executes all the commands found in that file sequentially.

## 1.2 Hello World in Python

First, start by opening *Anaconda Navigator* (see [Figure 1.2](#chapter1.xhtml_fig1_2)). It should look something like this:

![A screenshot of the home page of the Anaconda navigator with many applications offered.](images/fig1_2.jpg) <details id="kfig1_2"><summary>Long Description for Figure 1.2</summary> 

The top left of the window shows the logo of the Anaconda Navigator. The left pane displays options of Home, Environments, Learning, and Community. Home is selected and the main page displays many applications that may be launched and installed. The top of the page has a dropdown menu from which the desired packages can be selected for specific applications. The applications that need to be launched are shown in the top row, each with a brief introduction, as follows: Datalore, I B M Watson Studio Cloud, Jupyter Lab, Jupyter Notebook, and I p Q t console. The applications that need to be installed are shown in the bottom row, each with a brief introduction, as follows: Spyder, Glueviz, Orange 3, PyCharm Professional, and RStudio.</details> 

[Figure 1.2:](#chapter1.xhtml_b1fig1_2) Anaconda navigator.

Recall that we will exclusively assume the use of *Spyder* (see [Figure 1.3](#chapter1.xhtml_fig1_3)) in this textbook. Open that up now. It should look something like this:

![A screenshot of the Spyder window with three panels in Python 3.8 version.](images/fig1_3.jpg) <details id="kfig1_3"><summary>Long Description for Figure 1.3</summary> 

The Spyder window has three panels. The entire left panel is the script window above which there are menu bar for File, Edit, Search, Source, Run, Debug, Consoles, Projects, Tools, View, and Help. The bottom right shows the Console window and the buttons displayed are History and I Python Console. The top right of the window shows Usage dialog box. The tabs are Source, Console in dropdown box, and Object. The buttons at the bottom are Variable explorer, Help, Code Analysis, Plots, and Files.</details> 

[Figure 1.3:](#chapter1.xhtml_b1fig1_3) Spyder.

It looks a lot like RStudio, right? The script window is still on the left hand side, but it takes up the whole height of the window this time. However, you will notice that the console window has moved. It's over on the bottom right now.

Again, you might notice a lot more white when you open this for the first time. Just like last time, I changed my color scheme. You can change yours by going to Tools - > Preferences and then exploring the options available under the Appearances tab.

Try typing the following line of code into the console:

![](images/comp01_4.jpg)

Already we have many similarities between our two languages. Both R and Python have a print() function, and they both use the same symbol to start a comment: #. Finally, they both define character/string constants with quotation marks. In both languages, you can use either single or double quotes.

We will also show below that both languages share the same three ways to run scripts. Nice!

Let's try writing our first Python script. R scripts end in .r or .R, while Python scripts end in .py. Call this file awesomeScript.py.

![](images/comp01_5.jpg)

Notice that the assignment operator is different in Python. It's an =[⁴](#chapter1.xhtml_fn1_4).

Just like RStudio, Spyder has a button that runs the entire script from start to finish. It's the green triangle button (see [Figure 1.3](#chapter1.xhtml_fig1_3)).

You can also write code to run awesomeScript.py. There are a few ways to do this, but here's the easiest.

![](images/comp01_6.jpg)

This is also pretty similar to the R code from before. os.chdir() sets our working directory to the Desktop. Then runfile() runs all of the lines in our program, sequentially, from start to finish[⁵](#chapter1.xhtml_fn1_5).

The first line is new, though. We did not mention anything like this in R, yet. We will talk more about importing modules in [section 10.4](#chapter10.xhtml_sec10_4). Suffice it to say that we imported the os module to make the chdir() function available to us.

## 1.3 Getting Help

### 1.3.1 Reading Documentation

Programming is not about memorization. Nobody can memorize, for example, every function and all of its arguments. So what do programmers do when they get stuck? The primary way is to find and read the documentation.

Getting help in R is easy. If you want to know more about a function, type into the console the name of the function with a leading question mark. For example, ?print or ?setwd. You can also use help() and help.search() to find out more about functions (e.g. help(print)). Sometimes you will need to put quotation marks around the name of the function (e.g. ?":").

This will not open a separate web browser window, which is very convenient. If you are using RStudio, you have some extra benefits. Everything will look very pretty, and you can search through the text by typing phrases into the search bar in the “Help” window.

In Python, the question mark comes *after* the name of the function[⁶](#chapter1.xhtml_fn1_6) (e.g. print?), and you can use help(print) just as in R.

In Spyder, if you want the documentation to appear in the Help window (it looks prettier), then you can type the name of the function, and then Ctrl-i (Cmd-i on a mac keyboard).

### 1.3.2 Understanding File Paths

File paths look different on different operating systems. Mac and Linux machines tend to have forward slashes (i.e. /), while Windows machines tend to use backslashes (i.e. \).

Depending on what kind of operating system is running your code, you will need to change the file paths. It is important for everyone writing R and Python code to understand how things work on both types of machines—just because you're writing code on a Windows machine doesn't mean that it won't be run on a Mac, or vice versa.

The directory repeatedly mentioned in the code above was /home/taylor/Desktop. This is a directory on my machine, which is running Ubuntu Linux. The leading forward slash is the *root directory*. Inside that is the directory home/, and inside that is taylor/, and inside that is Desktop/. If you are running MacOS, these file paths will look very similar. The folder home/ will most likely be replaced with Users/.

On Windows, things are a bit different. For one, a full path starts with a drive (e.g. C:). Second, there are backslashes (not forward slashes) to separate directory names (e.g. C:∖*U**s**e**r**s* ∖ *t**a**y**l**o**r*∖ Desktop).

Unfortunately, backslashes are a special character in both R and Python (read [Section 3.9](#chapter3.xhtml_sec3_9) to find out more about this). Whenever you type a \, it will change the meaning of whatever comes after it. In other words, \ is known as an **escape character**.

The recommended way of handling this is to just use forward slashes instead. For example, if you are running Windows, C:/Users/taylor/Desktop/myScript.R will work in R, and C:/Users/taylor/Desktop/myScript.py will work in Python.

You may also use “raw string constants” (e.g. r'C:∖*U**s**e**r**s* ∖ *t**a**y**l**o**r* ∖ *m**y*_ file.txt'). “Raw” means that \ will be treated as a literal character instead of an escape character. Alternatively, you can “escape” the backslashes by replacing each single backslash with a double backslash. Please read [Section 3.9](#chapter3.xhtml_sec3_9) for more details about these choices.

# 2Basic Types

DOI: [10.1201/9781003263241-2](https://doi.org/10.1201/9781003263241-2)

In every programming language, data is stored in different ways. Writing a program that manipulates data requires understanding all of the choices. That is why we must be concerned with the different **types** of data in our R and Python programs. Different types are suitable for different purposes.

There are similarities between Python's and R's type systems. However, there are may differences as well. Be prepared for these differences. There are many more of them in this chapter than there were in the previous chapter!

If you're ever unsure what type a variable has, use type() (in Python) or typeof() (in R) to query it.

Storing an individual piece of information is simple in both languages. However, while Python has scalar types, R does not draw as strong of a distinction between scalar and compound types.

## 2.1 Basic Types in Python

In Python, the simplest types we frequently use are str (short for string), int (short for integer), float (short for floating point) and bool (short for Boolean). This list is not exhaustive, but these are a good collection to start thinking about. For a complete list of built-in types in Python, click here[¹](#chapter2.xhtml_fn2_1).

![](images/comp02_1.jpg)

Strings are useful for processing text data such as names of people/places/things and messages such as texts, tweets and emails [(Beazley and Jones, 2014)](#refbib.xhtml_refbib11). If you are dealing with numbers, you need floating points if you have a number that might have a fractional part after its decimal; otherwise, you'll need an integer. Booleans are useful for situations where you need to record whether something is true or false. They are also important to understand for control-flow in section 11.

In the next section we will discuss the Numpy library. This library has a broader collection[²](#chapter2.xhtml_fn2_2) of basic types that allows for finer control over any script you write.

### 2.1.1 Type Conversions in Python

We will often have to convert between types in a Python program. This is called **type conversion**, and it can be either implicitly or explicitly done.

For example, consider two types to store individual numbers: ints versus floats. floats and ints are ideal for storing numbers with and without a fractional part, respectively. ints are often implicitly converted to floats, so that arithmetic operations work.

![](images/comp02_2.jpg)

You might be disappointed if you always count on this behavior, though. For example, try the following piece of code on your machine. You will receive the following error: TypeError: unsupported operand type(s) for +: ‘float’ and ‘str’.

![](images/comp02_3.jpg)

Explicit conversions occur when we as programmers explicitly ask Python to perform a conversion. We will do this with the functions such as int(), str(), float(), and bool().

![](images/comp02_4.jpg)

## 2.2 Basic Types in R

In R, the names of basic types are only slightly different. They are logical (instead of bool), integer (instead of int), double or numeric (instead of float)[³](#chapter2.xhtml_fn2_3), character (instead of str), complex (for calculations involving imaginary numbers), and raw (useful for working with bytes).

![](images/comp02_5.jpg)

In this case, R automatically upgraded 1 to a double. If you wanted to force it to be an integer, you can add a capital “L” to the end of the number.

![](images/comp02_6.jpg)

### 2.2.1 Type Conversions in R

You can explicitly and implicitly convert types in R just as you did in Python. Implicit conversion looks like this.

![](images/comp02_7.jpg)

Explicit conversion can be achieved with functions such as as.integer, as.logical, as.double, etc.

![](images/comp02_8.jpg)

### 2.2.2 R's Simplification

The basic types of R are a little different than the basic types of Python. On the one hand, Python has basic types for individual elements, and it uses separate types as containers for storing many elements. On the other hand, R uses the same type to store a single element as it does to store many elements. Strictly speaking, R does not have a scalar type.

Technically, all of the examples we just did in R are using length one **vectors**—logical integer double, character, complex, and raw are the possible **modes** of a vector. vectors will be discussed further section 3.

Think about which option you prefer. What are the benefits of using separate types for scalars and collections? What are the benefits of using the same type?

## 2.3 Exercises

### 2.3.1 R Questions

1.  Which R base type is ideal for each piece of data? Assign your answers to a charactervector of length four called questionOne.

    1.  An individual's IP address

    2.  whether or not an individual attended a study

    3.  the number of seeds found in a plant

    4.  the amount of time it takes for a car to race around a track

2.  Floating points are weird. What gets printed is not the same as what is stored! In R, you can control how many digits get printed by using the options function.

    1.  Assign a to 2/3

    2.  printa, and copy/paste what you see into the variable aPrint. Make sure it is a character.

    3.  Take a look at the documentation for options. Assign the value of options()$digits to numDigitsStart

    4.  Change the number of digits to 22

    5.  Again, print, a and copy/paste what you see into the variable aPrintv2. Make sure it is a character.

    6.  Assign the output of options()$digits to numDigitsEnd

3.  Floating points are weird. What gets stored might not be what you want. “The only numbers that can be represented exactly in R's numeric type are integers and fractions whose denominator is a power of 2.”[⁴](#chapter2.xhtml_fn2_4) As a consequence, you should never test strict equality (i.e. using ==) between two floating points.

    1.  Assign the squre root of 2 to mySqrt

    2.  Print the square of this variable

    3.  Test (using ==) that this variable is equal to 2. Assign the result of this test to isTwoRecoverable

    4.  Test for near equality (using all.equal) that this variable is “equal” to 2. Assign the result of this test to closeEnough. Make sure to read the documentation for this function because the return type can be tricky!

### 2.3.2 Python Questions

1.  Which Python type is ideal for each piece of data? Assign your answers to a list of strings called question_one.

    1.  An individual's IP address

    2.  whether or not an individual attended a study

    3.  the number of seeds found in a plant

    4.  the amount of time it takes for a car to race around a track

2.  Floating points are weird. What gets printed is not the same as what is stored! In Python, you need to edit a class's _ _ str_ _ method if you want to control how many digits get printed for a user-defined type/class, but we won't do that. Instead, we'll use str.format()[⁵](#chapter2.xhtml_fn2_5) to return a string directly (instead of copy/paste-ing it).

    1.  Assign a to 2/3

    2.  printa, and copy/paste what you see into the variable a_print

    3.  Create a str that displays 22 digits of 2/3\. Call it a_printv2

    4.  print the above string

3.  Floating points are weird. What gets stored might not be what you want. The Python documentation has an excellent discussion of how storage behavior can be surprising. Click here[⁶](#chapter2.xhtml_fn2_6) to read it.

    1.  Assign the squre root of 2 to my_sqrt

    2.  print the square of this variable

    3.  Test (using ==) that this variable is equal to 2. Assign the result of this test to is_two_recoverable

    4.  Test for near equality (using np.isclose) that this variable is “equal” to 2. Assign the result of this test to close_enough.

# 3R Vectors versus Numpy arrays and Pandas' Series

DOI: [10.1201/9781003263241-3](https://doi.org/10.1201/9781003263241-3)

This section is for describing the data types that let us store collections of elements that all **share the same type**. Data is very commonly stored in this fashion, so this section is quite important. Once we have one of these collection objects in a program, we will be interested in learning how to extract and modify different elements in the collection, as well as how to use the entire collection in an efficient calculation.

## 3.1 Overview of R

In the previous section, I mentioned that R does not have scalar types—it just has **vectors[¹](#chapter3.xhtml_fn3_1)**. So, whether you want to store one number (or logical, or character, or …), or many numbers, you will need a vector.

How do we create one of these? There are many ways. One common way is to read in elements from an external data set. Another way is to generate vectors from code.

![](images/comp03_1.jpg)

c() is short for “combine”. seq() and rep() are short for “sequence” and “replicate”, respectively. rnorm() samples normal (or Gaussian) random variables. There is plenty more to learn about these functions, so I encourage you to take a look at their documentation.

## 3.2 Overview of Python

If you want to store many elements of the same type (and size) in Python, you will probably need a Numpy array. Numpy is a highly-regarded third party library [(Harris et al., 2020)](#refbib.xhtml_refbib27) for Python. Its array objects store elements of the same type, just as R's vectors do.

There are five ways to create numpy arrays (source[²](#chapter3.xhtml_fn3_2)). Here are some examples that complement the examples from above.

![](images/comp03_2.jpg)

Another option for storing a homogeneous collection of elements in Python is a Series object[³](#chapter3.xhtml_fn3_3) from the Pandas library. The benefit of these is that they play nicely with Pandas' data frames (more information about Pandas' data frames can be found in [Section 8.2](#chapter8.xhtml_sec8_2)), and that they have more flexibility with accessing elements by name (see here[⁴](#chapter3.xhtml_fn3_4) for more information).

![](images/comp03_3.jpg)

## 3.3 Vectorization in R

An operation in R is **vectorized** if it applies to all of the elements of a vector at once. An operator that is not vectorized can only be applied to individual elements. In that case, the programmer would need to write more code to instruct the function to be applied to all of the elements of a vector. You should prefer writing vectorized code because it is usually easier to read. Moreover, many of these vectorized functions are written in compiled code, so they can often be much faster.

Arithmetic (e.g. +, -, *, /, $\hat{}$, %%, %/%, etc.) and logical (e.g. !, |, &, >, > =, <, < =, ==, etc.) operators are commonly applied to one or two vectors. Arithmetic is usually performed *element-by-element*. Numeric vectors are converted to logical vectors if they need to be. Be careful of operator precedence if you seek to minimize your use of parentheses.

Note that there are an extraordinary amount of named functions (e.g. sum(), length(), cumsum(), etc.) that operate on entire vectors, as well. Here are some examples:

![](images/comp03_4.jpg)

In the last example, there is **recycling** happening. (2*pi/3) is taking three length-one vectors and producing another length-one vector. The resulting length-one vector is multiplied by a length four vector 1:4. The single element in the length one vector gets *recycled* so that its value is multiplied by every element of 1:4. This makes sense most of the time, but sometimes recycling can be tricky. Notice that the following code does not produce an error—just a warning: longer object length is not a multiple of shorter object length. Try running it on your machine to confirm this.

![](images/comp03_5.jpg)

## 3.4 Vectorization in Python

The Python's Numpy library makes extensive use of vectorization as well. Vectorization in Numpy is accomplished with **universal functions[⁵](#chapter3.xhtml_fn3_5)**, or “ufuncs” for short. Some ufuncs can be invoked using the same syntax as in R (e.g. +). You can also refer to function by its name (e.g. np.sum() instead of +). Mixing and matching is allowed, too.

Ufuncs are called *unary* if they take in one array, and *binary* if they take in two. At the moment, there are fewer than 100 available[⁶](#chapter3.xhtml_fn3_6), all performing either mathematical operations, boolean-emitting comparisons, or bit-twiddling operations. For an exhaustive list of Numpy's universal functions, click here.[⁷](#chapter3.xhtml_fn3_7) Here are some code examples:

![](images/comp03_6.jpg)

Instead of calling it “recycling”, Numpy calls reusing elements of a shorter array in a binary operation **broadcasting[⁸](#chapter3.xhtml_fn3_8)**. It's the same idea as in R, but in general, Python is stricter and disallows more scenarios. For example, try running the following code on your machine. You should receive an error: ValueError: operands could not be broadcast together with shapes (2,) (3,).

![](images/comp03_7.jpg)

If you are working with string arrays, Numpy has a np.char module with many useful functions[⁹](#chapter3.xhtml_fn3_9).

![](images/comp03_8.jpg)

Then there are the Series objects from Pandas. Ufuncs continue to work in the same way on Series objects, and they respect common index values[^(10)](#chapter3.xhtml_fn3_10).

![](images/comp03_9.jpg)

If you feel more comfortable, and you want to coerce these Series objects to Numpy arrays before working with them, you can do that. For example, the following works.

![](images/comp03_10.jpg)

In addition, Series objects possess many extra attributes and methods[^(11)](#chapter3.xhtml_fn3_11).

![](images/comp03_11.jpg)

Series objects that have text data[^(12)](#chapter3.xhtml_fn3_12) are a little bit different. For one, you have to access the .str attribute of the Series before calling any vectorized methods[^(13)](#chapter3.xhtml_fn3_13). Here are some examples.

![](images/comp03_12.jpg)![](images/comp03_13.jpg)![](images/comp03_14.jpg)![](images/comp03_15.jpg)![](images/comp03_16.jpg)![](images/comp03_17.jpg)

String operations can be a big game changer, and we discuss text processing strategies in more detail in [Section 3.9](#chapter3.xhtml_sec3_9).

## 3.5 Indexing Vectors in R

It is very common to want to extract or modify a subset of elements in a vector. There are a few ways to do this. All of the ways I discuss will involve the square bracket operator (i.e. []). Feel free to retrieve the documentation by typing ?[.

![](images/comp03_18.jpg)

To access the first element, we use the index 1. To access the second, we use 2, and so on. Also, the - sign tells R to remove elements. Both of these functionalities are *very different* from Python, as we will see shortly.

We can use names to access elements elements, too, but only if the elements are named.

![](images/comp03_19.jpg)

## 3.6 Indexing Numpy arrays

Indexing Numpy arrays[^(14)](#chapter3.xhtml_fn3_14) is very similar to indexing vectors in R. You use the square brackets, and you can do it with logical arrays or index arrays. There are some important differences, though.

For one, indexing is 0-based in Python. The 0th element is the first element of an array. Another key difference is that the - isn't used to remove elements like it is in R, but rather to count backwards. Third, using one or two : inside square brackets is more flexible in Python. This is syntactic sugar for using the slice() function, which is similar to R's seq() function.

![](images/comp03_20.jpg)

## 3.7 Indexing Pandas' Series

At a minimum, there is little that is new that you *need* to learn to go from Numpy arrays to Pandas' Series objects. They still have the [] operator, and many methods are shared across these two types[^(15)](#chapter3.xhtml_fn3_15). The following is almost equivalent to the code above, and the only apparent difference is that the results are printed a little differently.

![](images/comp03_21.jpg)![](images/comp03_21_1.jpg)

However, Pandas' Series have .loc and .iloc methods[^(16)](#chapter3.xhtml_fn3_16). We won't talk much about these two methods now, but they will become very important when we start to discuss Pandas' data frames in [Section 8.2](#chapter8.xhtml_sec8_2).

![](images/comp03_22.jpg)

## 3.8 Some Gotchas

### 3.8.1 Shallow versus Deep Copies

In R, assignment usually produces a **deep copy.** In the code below, we create b from a. If we modify b, these changes don't affect a. This takes up more memory, but our program is easier to follow as we don't have to keep track of connections between objects.

![](images/comp03_23.jpg)

With Numpy arrays in Python, “shallow copies” can be created by simple assignment, or by explicitly constructing a **view[^(17)](#chapter3.xhtml_fn3_17)**. In the code below, a, b, c, and d all share the same data. If you modify one, you change all the others. This can make the program more confusing, but on the other hand, it can also improve computational efficiency.

![](images/comp03_24.jpg)

It's the same story with Pandas' Series objects. You're usually making a “shallow” copy.

![](images/comp03_25.jpg)

If you want a “deep copy” in Python, you usually want a function or method called copy(). Use np.copy or np.ndarray.copy[^(18)](#chapter3.xhtml_fn3_18) when you have a Numpy array.

![](images/comp03_26.jpg)

Use pandas.Series.copy[^(19)](#chapter3.xhtml_fn3_19) with Pandas' Series objects. Make sure not to set the deep argument to False. Otherwise you'll get a shallow copy.

![](images/comp03_27.jpg)

### 3.8.2 How R and Python Handle Missing Values

R has NULL, NaN, and NA. Python has None and np.nan. If your eyes are glazing over already and you're thinking “they all look like the same”—they are not.

R's NULL and Python's None are similar. Both represent “nothingness.” This is *not* the same as 0, or an empty string, or FALSE/False. This is commonly used to detect if a user fails to pass in an argument to a function, or if a function fails to “return” (more information on functions can be found in Section 6) anything meaningful.

In R, for example, if a function fails to return anything, then it actually returns a NULL. A NULL object has its own type.[^(20)](#chapter3.xhtml_fn3_20)

![](images/comp03_28.jpg)

In Python, we have the following.

![](images/comp03_29.jpg)

“NaN” stands for “not a number.” NaN is an object of type double in R, and np.nan is of type float in Python. It can come in handy when you (deliberately or accidentally) perform undefined calculations such as 0/0 or ∞/ − ∞.

![](images/comp03_30.jpg)![](images/comp03_31.jpg)

“NA” is short for “not available.” Missing data is a fact of life in data science. Observations are often missing in data sets, introduced after joining/merging data sets together (more on this in [Section 12.3](#chapter12.xhtml_sec12_3)), or arise from calculations involving underflow and overflow. There are many techniques designed to estimate quantities in the presence of missing data. When you code them up, you'll need to make sure you deal with NAs properly.

![](images/comp03_32.jpg)

Unfortunately, Python's support of an NA-like object is more limited. There is no NA object in base Python. And often NaNs will appear in place of an NA. There are a few useful tools, though. The Numpy library offers “masked arrays”[^(21)](#chapter3.xhtml_fn3_21), for instance.

Also, as of version 1.0.0, the pandas library[^(22)](#chapter3.xhtml_fn3_22) has an experimental pd.NA object. However, they warn[^(23)](#chapter3.xhtml_fn3_23) that “the behaviour of pd.NA can still change without warning.”

![](images/comp03_33.jpg)

## 3.9 An Introduction to Regular Expressions

We have already talked a little about how to work with text data in this book. Regarding Python, [Section 3.4](#chapter3.xhtml_sec3_4) mentioned that Pandas Series objects have a .str accessor attribute[^(24)](#chapter3.xhtml_fn3_24) that has plenty of special methods that will work on string data. The same tools can be used whether or not these Series objects are contained in a Pandas DataFrame.

Regarding R, charactervectors were first mentioned in [Section 3.1](#chapter3.xhtml_sec3_1). There are many functions that operate on these, too, regardless of whether they are held in a data.frame. The functions might be a little harder to find because they aren't methods, so pressing < Tab > and using your GUI's autocomplete feature doesn't reveal them as easily.

Suppose you're interested in replacing lowercase letters with uppercase ones, removing certain characters from text, or counting the number of times a certain expression appears. Up until now, as long as you can find a function or method that performs the task, you were doing just fine. If you need to do something with text data, there's probably a function for it.

Notice what all of these tasks have in common—they all require the ability to find patterns. When your patterns are easy to describe (e.g. find all lowercase “a”s), then all is well. What can make matters more complicated, however, is when the patterns are more difficult to describe (e.g. find all valid email addresses). That is why this section is primarily concerned with discussing **regular expressions,** which are a tool that help you describe the patterns in text [(Wickham and Grolemund, 2017)](#refbib.xhtml_refbib51) [(López, 2014)](#refbib.xhtml_refbib37).

### 3.9.1 Literal Characters versus Metacharacters

Every character in a regular expression is interpreted in one of two ways. Either it is interpreted as a

1.  literal character, or as a

2.  metacharacter.

If it is a literal character, then the character is the *literal* pattern. For example, in the regular expression “e”, the character “e” has a literal interpretation. If you seek to capitalize all instances of “e” in the following phrase, you can do it pretty easily. As long as you know which function performs find-and-replace, you're good. The pattern is trivial to specify.

On the other hand, if I asked you to remove $s from price or salary data, you might have a little more difficulty. This is because $ is a *metacharacter* in regular expressions, and so it has a special meaning.[^(25)](#chapter3.xhtml_fn3_25) In the examples below, if $ is interpreted as a regular expression, the pattern will not be found at all, despite the prevalence of *literal* dollar signs.

There are a few functions in R that perform find-and-replace, but in this case, I use gsub(). In Pandas, I can use .str.replace()[^(26)](#chapter3.xhtml_fn3_26), to do this. Here are the examples that find patterns that are described by literal characters.

![](images/comp03_34.jpg)![](images/comp03_35.jpg)

On the other hand, here are a few examples that remove dollar signs. We generally have two options to recognize symbols that happen to be metacharacters.

1.  We can *escape* the dollar sign. That means you need to put a backslash (i.e. \) before the dollar sign. The backslash is a metacharacter looks at the character coming after it, and it either removes the special meaning from a metacharacter, or adds special meaning to a literal character.

2.  Alternatively, we can tell the function to ignore regular expressions. gsub() can take fixed=TRUE, and .str.replace() can take regex=False.

![](images/comp03_36.jpg)![](images/comp03_37.jpg)

### 3.9.2 The Trouble with Backslashes: Escape Sequences

You might have noticed above and gotten confused—sometimes in Python and in R, we need *two* backslashes instead of *one*. This is because backslashes have another purpose that can complicate our using them to escape metacharacters. They also help us write untypeable characters, also known as **escape sequences**. We need to be able to do this even if we aren't using regular expressions.

For instance, consider the way we type the “newline” character. Even though it is understood by the computer as one character, it takes us two keystrokes to write it with our keyboard. \ is one character, and n is another, but together they are one!

![](images/comp03_38.jpg)![](images/comp03_39.jpg)

strs in Python and charactervectors in R will look for these combinations by default. When we specify regular expressions with strings, the backslashes will be used first for this purpose. Their regular expression purpose is a second priority.

The reason we used \ \ $ in the above example is to escape the second backslash. \ $ is not a special character, but Python and R will handle it differently. Python will not recognize it, and it won't complain that it didn't. On the other hand, R will throw an error that it can't recognize it.

![](images/comp03_40.jpg)![](images/comp03_41.jpg)

There is another way to deal with this issue—**raw strings!** Raw strings make life easier because they do not interpret backslashes as the beginning of escape sequences. You can make them in R and Python by putting an “r” in front of the quotation marks. However, it is slightly more complicated in R because you need a delimiter pair inside the quotation marks—for more information type ?Quotes in your R console.

![](images/comp03_42.jpg)![](images/comp03_43.jpg)

### 3.9.3 More Examples of Using Regular Expressions

Regular expressions that match many different types of characters are often very useful—these are called **character classes.** For example, . represents any character except a newline, \ d represents any digit, and \ s represents any whitespace character. You can sometimes capitalize the letters in the regular expression to get the opposite pattern.

![](images/comp03_44.jpg)![](images/comp03_45.jpg)

Many character classes feature an opening and closing square brackets. For instance, [1-5] matches any digit between 1 and 5 (inclusive), [aeiouy] matches any lowercase vowel, and [$\backslash\hat{}\backslash$ -] matches either $\hat{}$ or - (we had to escape these two metacharacters because we are only interested in the literal pattern).

![](images/comp03_46.jpg)

Concatenating two patterns, one after another, forms a more specific pattern to be matched.

![](images/comp03_47.jpg)

If you would like one pattern or another to appear, you can use the **alternation operator** |.

![](images/comp03_48.jpg)

In addition to concatenation, alternation, and grouping, there are more general ways to *quantify* how many times the desired pattern will appear. ? means zero or one time, * means zero or more, + will mean one or more, and there are a variety of ways to be even more specific with curly braces (e.g. {3,17} means anywhere from three to seventeen times).

![](images/comp03_49.jpg)![](images/comp03_50.jpg)

Notice in the double “o” example, the word with three matched. To describe that not being desirable requires the ability to *look ahead* of the match, to the next character, and evaluate that. You can look ahead, or behind, and make assertions about what patterns are required or disallowed.

| Lookaround Regex | Meaning |
| --- | --- |
| l(?=pattern) | Positive looking ahead for pattern |
| l(?!pattern) | Negative looking ahead for pattern |
| l(?< =pattern) | Positive looking behind for pattern |
| l(?< !pattern) | Negative looking behind for pattern |

After oo we specify (?!o) to disallow a third, trailing o.

![](images/comp03_51.jpg)

However, this does not successfully remove "hellooo" because it will match on the *last* two “o”s of the word. To prevent this, we can prepend a (?< !o), which disallows a leading “o”, as well. In R, we also have to specify perl=TRUE to use Perl-compatible regular expressions.

![](images/comp03_52.jpg)

We also mention *anchoring.* If you only want to find a pattern at the beginning of text, use $\hat{}$. If you only want to find a pattern at the end of text, use $. Below we use .str.extract()[^(27)](#chapter3.xhtml_fn3_27), whose documentation makes reference to *capture groups.* Capture groups are just regular expressions grouped inside parentheses (e.g. (this)).

![](images/comp03_53.jpg)

## 3.10 Exercises

### 3.10.1 R Questions

1.  Let's flip some coins! Generate a thousand flips of a fair coin. Use rbinom, and let heads be coded as 1 and tails coded as 0.

    1.  Assign the thousand raw coin flips to a variable flips. Make sure the elements are integers, and make sure you flip a “fair” coin (*p* = .5).

    2.  Create a length 1000logicalvector called isHeads. Whenever you get a heads, make sure the corresponding element is TRUE and FALSE otherwise.

    3.  Create a variable called numHeads by tallying up the number of heads.

    4.  Calculate the percent of time that the number changes in flips. Assign your number to acceptanceRate. Try to write only one line of code to do this.

2.  Compute the elements of the tenth order Taylor approximation to exp (3) and store them in taylorElems. Do not sum them. Use only one expression, and do not use any loop. The approximation is,

    $$\begin{array}{r} {1 + 3 + 3^{2}/2! + 3^{3}/3! + \cdots 3^{10}/10!} \end{array}$$

    You want to store each of those eleven numbers separately in a numericvector.

3.  Do the following.

    1.  Create a vector called nums that contains all consecutive integers from −100 to 100.

    2.  Create a logicalvector that has the same length as the above, and contains TRUE whenever an element of the above is even, and FALSE otherwise. Call it myLogicals.

    3.  Assign the total number of TRUEs to totalEven.

    4.  Create a vector called evens of all even numbers from the above vector.

    5.  Create a vector called reverse that holds the reversed elements of nums.

4.  Let's say we wanted to calculate the following sum $\sum\limits_{i = 1}^{N}x_{i}$. If *N* is large, or most of the *x*[*i*]s are large, then we might bump up against the largest allowable number. This is the problem of *overflow*. The biggest integer and biggest floating point can be recovered by typing .Machine$integer.max and .Machine$double.xmax, respectively.

    1.  Assign sumThese to exp(rep(1000,10)). Are they finite? Can you sum them? If everything is all good, assign TRUE to allGood.

    2.  Theoretically, is the logarithm of the sum less than .Machine$double.xmax? Assign TRUE or FALSE to noOverflowIssue.

    3.  Assign the *naive* log-sum of these to naiveLogSum. Is the naive log sum finite?

    4.  Compute betterSum, one that doesn't overflow, using the *log-sum-exp* trick:

    $$\begin{array}{r} {\log\left( {\sum\limits_{i = 1}^{10}x_{i}} \right) = \log\left( {{\sum\limits_{i = 1}^{10}{\exp}}\lbrack\log(x_{i}) - m\rbrack} \right) + m} \end{array}$$

    *m* is usually chosen to be max[*i*]log *x*[*i*]. This is the same formula as above, which is nice. You can use the same code to combat both overflow and underflow. e) If you're writing code, and you have a bunch of very large numbers, is it better to store those numbers, or store the logarithm of those numbers? Assign your answer to whichBetter. Use either the phrase "logs" or "nologs".

5.  Say you have a vector of prices of some financial asset:

    ![](images/comp03_54.jpg)
    1.  Use the natural logarithm and convert this vector into a vector of *log returns*. Call the variable logReturns. If *p*[*t*] is the price at time *t*, the log return ending at time *t* is

        $$\begin{array}{r} {r_{t} = \log\left( \frac{p_{t}}{p_{t - 1}} \right) = \log p_{t} - \log p_{t - 1}} \end{array}$$(3.1)

    2.  Do the same for *arithmetic returns*. These are regular percent changes if you scale by 100\. Call the variable arithReturns. The mathematical formula you need is

        $$\begin{array}{r} {a_{t} = \left( \frac{p_{t} - p_{t - 1}}{p_{t - 1}} \right) \times 100} \end{array}$$(3.2)

6.  Consider the **mixture density** *f*(*y*) = ∫*f*(*y* ∣ *x*)*f*(*x*)*d**x* where

    $$\begin{array}{r} {\left. Y\mid X = x \right.\sim\text{Normal}(0,x^{2})} \end{array}$$(3.3)

    and

    $$\begin{array}{r} {\left. X \right.\sim\text{half-Cauchy}(0,1).} \end{array}$$(3.4)

    This distribution is a special case of a prior distribution that is used in Bayesian statistics [(Carvalho et al., 2009)](#refbib.xhtml_refbib14). Note that the second parameter of the Normal distribution is its variance, not its standard deviation.

    Suppose further that you are interested in calculating the probability that one of these random variables ends up being too far from the median:

    $$\begin{array}{r} \left. {\mathbb{P}}\lbrack \middle| Y \middle| > 1\rbrack = {\int_{y:|y| > 1}f}(y)dy = {\int_{y:|y| > 1}{\int_{- \infty}^{\infty}f}}(y\mid x)f(x)dxdy. \right. \end{array}$$(3.5)

    The following steps will demonstrate how you can use the **Monte-Carlo** [(Robert and Casella, 2005)](#refbib.xhtml_refbib43) method to approximate this probability.

    1.  Simulate *X*[1], …, *X*[5000] from a half-Cauchy(0, 1) and call these samples xSamps. Hint: you can simulate from a *t* distribution with one degree of freedom to sample from a Cauchy. Once you have regular Cauchy samples, take the absolute value of each one.

    2.  Simulate *Y*[1] ∣ *X*[1], …, *Y*[5000] ∣ *X*[5000] and call the samples ySamps.

    3.  Calculate the approximate probability using ySamps and call it approxProbDev1.

    4.  Why is simply “ignoring” xSamps (i.e. not using it in the averaging part of the computation), the samples you condition on, “equivalent” to “integrating out *x*”? Store a string response as a length 1 character vector called integratingOutResp.

    5.  Calculate another **Rao-Blackwellized** Monte Carlo estimate of ℙ[|*Y*| > 1] from xSamps. Call it approxProbDev2. Hint: ℙ[|*Y*| > 1] = 𝔼[ℙ(|*Y*| > 1 ∣ *X*)]. Calculate ℙ(|*Y*| > 1 ∣ *X* = *x*) with pencil and paper, notice it is a function in *x*, apply that function to each of xSamps, and average all of it together.

    6.  Are you able to calculate an exact solution to ℙ[|*Y*| > 1]?

7.  Store the ordered uppercase letters of the alphabet in a length 26 charactervector called myUpcaseLetters. Do not hardcode this. Use a function, along with the variable letters.

    1.  Create a new vector called withReplacements that's the same as the previous vector, but replace all vowels with "---". Again, do not hardcode this. Find a function that searches for patterns and performs a replacement whenever that pattern is found.

    2.  Create a length 26 logical vector that is TRUE whenever an element of letters is a consonant, and FALSE everywhere else. Call it consonant.

### 3.10.2 Python Questions

1.  Let's flip some coins (again)! Generate a thousand flips of a fair coin. Use np.random.binomial, and let heads be coded as 1 and tails coded as 0.

    1.  Assign the thousand raw coin flips to a variable flips. Make sure the elements are integers, and make sure you flip a “fair” coin (*p* = .5).

    2.  Create a length 1000list of bools called is_heads. Whenever you get a heads, make sure the corresponding element is True and False otherwise.

    3.  Create a variable called num_heads by tallying up the number of heads.

    4.  Calculate the percent of time that the number changes in flips. Assign your number to acceptance_rate. Try to write only one line of code to do this.

2.  Create a Numpy array containing the numbers 1/2, 1/4, 1/8, …, 1/1024 Make sure to call it my_array.

3.  Do the following:

    1.  Create a np.array called nums that contains one hundred equally-spaced numbers starting from −100 and going to 100 (inclusive).

    2.  Create a boolnp.array that has the same length as the above, and contains TRUE whenever an element of the above is less than ten units away from 0, and FALSE otherwise. Call it my_logicals.

    3.  Assign the total number of Trues to total_close.

    4.  Create a np.array called evens of all even numbers from the above np.array (even numbers are necessarily integers).

    5.  Create a np.array called reverse that holds the reversed elements of nums.

4.  Let's say we wanted to calculate the following sum $\sum\limits_{i = 1}^{N}x_{i}$. We run into problems when this sum is close to 0, too. This is the problem of *underflow*. The smallest positive floating point can be recovered by typing np.nextafter(np.float64(0),np.float64(1)).

    1.  Assign sum_these to the length ten array (*e*^(−1000), …, *e*^(−1000)). Use np.exp(np.repeat(-1000,10)). Are the elements nonzero? Can you sum them? Is the sum correct? If everything is all good, assign True to all_good.

    2.  Theoretically, for which range of positive numbers is the logarithm of the number farther from 0 than the number itself? Assign the lower bound to lower_bound, and the upper bound to upper_bound. Hint: lower_bound is 0 because we're only looking at positive numbers, and because the logarithm is −∞.

    3.  Assign the *naive* log-sum of sum_these to naive_log_sum. Is the naive log sum finite on your computer? Should it be?

    4.  Compute better_sum, one that doesn't underflow, using the *log-sum-exp* trick. This one should be bounded away from −∞.

        $$\begin{array}{r} {\log\left( {\sum\limits_{i = 1}^{10}x_{i}} \right) = \log\left( {{\sum\limits_{i = 1}^{10}{\exp}}\lbrack\log(x_{i}) - m\rbrack} \right) + m =} \end{array}$$

    *m* is usually chosen to be max[*i*]log *x*[*i*] e) If you're writing code, and you have a bunch of very small positive numbers (e.g. probabilities, densities, etc.), is it better to store those small numbers, or store the logarithm of those numbers? Assign your answer to which_better. Use either the phrase "logs" or "nologs".

5.  Use pd.read_csv to correctly read in "2013-10_Citi_Bike_trip_data_20K.csv" as a data frame called my_df. Make sure to read autograding_tips.html.

    1.  Extract the "starttime" column into a separate Series called s_times.

    2.  Extract date strings of those elements into a Series called date_strings.

    3.  Extract time strings of those elements into a Series called time_strings.

6.  We will make use of the **Monte Carlo** method below. It is a technique to approximate expectations and probabilities. If *n* is a large number, and *X*[1], …, *X*[*n*] is a random sample drawn from the distribution of interest, then

    $$\begin{array}{r} {{\mathbb{P}}(X > 6) \approx \frac{1}{n}{\sum\limits_{i = 1}^{n}\mathbf{1}}(X_{i} > 6).} \end{array}$$(3.6)

    If you haven't seen an **indicator function** before (see [Figure 3.1](#chapter3.xhtml_fig3_1)), it is defined as

    $$\begin{array}{l} {\mathbf{1}(X_{i} > 6) = \left\{ \begin{array}{ll} 1 & {X_{i} > 6} \\ 0 & {X_{i} \leq 6} \end{array}~ \right..} \end{array}$$(3.7)

    ![A graph of an indicator function. The horizontal axis represents X, with values ranging from 2 to 10\. The vertical axis represents 1 times x greater than 6, with values ranging from 0 to 1\. The y value begins at 0.0, runs horizontally to the right from x equals 1 to x equals 6, then rises vertically to the y value of 1.0, and again runs horizontally to the right for x greater than 6.](images/fig3_1.jpg)

    [Figure 3.1:](#chapter3.xhtml_b3fig3_1) An indicator function.

    If you wanted to visualize it, **1**(*x* > 6) looks like this.

    So, the sum in this expression is just a count of the number of elements that are greater than 6.

    1.  Evaluate exactly the probability that a normal random variable with mean 5 and standard deviation 6 is greater than 6\. Assign it to the variable exact_exceedance_prob in Python.

    2.  Simulate 1*e*3 times from a standard normal distribution (mean 0 and variance 1). Call the samples stand_norm_samps.

    3.  Calculate a Monte Carlo estimate of ℙ(*X* > 6) from these samples. Call it approx_exceedance_prob1.

    4.  Simulate 1*e*3 times from a normal distribution with mean 5 and standard deviation 6\. Call the samples norm_samps. Don't use the old samples in any way.

    5.  Calculate a Monte Carlo estimate of ℙ(*X* > 6) from these new norm_samps. Call it approx_exceedance_prob2.

7.  Alternatively, we can approximate expectations using the same technique as above. If 𝔼[*g*(*X*)] exists, *n* is a large number, and *W*[1], …, *W*[*n*] is a random sample drawn from the distribution of interest, then

    $$\begin{array}{r} {\mathbb{E}\lbrack g(W)\rbrack \approx \frac{1}{n}{\sum\limits_{i = 1}^{n}g}(W_{i}).} \end{array}$$(3.8)

    Here's a new distribution. It is a **mixture distribution**, specifically a **finite mixture of normal distributions. Its marginal density is plotted in [Figure 3.2](#chapter3.xhtml_fig3_2)**. *f*(*y*) = *f*(*y* ∣ *X* = 1)*P*(*X* = 1) + *f*(*y* ∣ *X* = 0)*P*(*X* = 0) where

    $$\begin{array}{r} {\left. Y\mid X = 0 \right.\sim\text{Normal}(0,2)} \\ {\left. Y\mid X = 1 \right.\sim\text{Normal}(10,2)} \end{array}$$(3.9)

    ![A bimodal distribution curve illustrates the marginal density of Y.](images/fig3_2.jpg) <details id="kfig3_2"><summary>Long Description for Figure 3.2</summary> 

    The horizontal axis represents x, with values ranging from negative 20 to 20 in increments of 10 units. The vertical axis represents f of y, with values ranging from 0.0 to 0.14\. The bimodal distribution curve begins at 0.0, runs horizontally for x less than negative 5, has a first peak of 0.14 units at x equals 0, a low point of 0.00 at x equals 5, again reaches a peak of 0.14 at x equals 10, and ends at 0.0 for x greater than 13.</details> 

    [Figure 3.2:](#chapter3.xhtml_b3fig3_2) The marginal density of Y.

    and

    $$\begin{array}{r} {\left. X \right.\sim\text{Bernoulli}(.5).} \end{array}$$(3.10)

    Both *f*(*y* ∣ *X* = 0) and *f*(*y* ∣ *X* = 1) are bell-curved, and *f*(*y*) looks like this

    1.  Evaluate exactly 𝔼[*Y*] = 𝔼[𝔼(*Y* ∣ *X*)]. Assign it to the variable exact_mean in Python.

    2.  Simulate 1*e*3 times from the Bernoulli distribution. Call the samples bernoulli_flips

    3.  Simulate *Y*[1] ∣ *X*[1], …, *Y*[1000] ∣ *X*[1000] and call the samples cond_norm_samps.

    4.  Calculate a Monte Carlo estimate of 𝔼[*Y*] from cond_norm_samps. Call it approx_ave_1. Why is simply “ignoring” bernoulli_flips, the samples you condition on, “equivalent” to “integrating them out?”

    5.  Calculate a **Rao-Blackwellized** Monte Carlo estimate of 𝔼[*Y*] from bernoulli_flips. Call it approx_ave_2. Hint: 𝔼[*Y*] = 𝔼[𝔼(*Y* ∣ *X*)]. Calculate 𝔼(*Y* ∣ *X*[*i*]) exactly, and evaluate that function on each *X*[*i*] sample, and then average them together. Rao-Blackwellization is a variance-reduction technique that allows you come up with lower-variance estimates given a fixed computational budget.

# 4Numpy ndarrays versus R's Matrix and array Types

DOI: [10.1201/9781003263241-4](https://doi.org/10.1201/9781003263241-4)

Sometimes you want a collection of elements that are *all the same type*, but you want to store them in a two- or three-dimensional structure. For instance, say you need to use matrix multiplication for some linear regression software you're writing, or that you need to use tensors for a computer vision project you're working on.

## 4.1 Numpy ndarrays in Python

In Python, you could still use arrays for these kinds of tasks. You will be pleased to learn that the Numpy arrays we discussed earlier are a special case of Numpy's N-dimensional arrays[¹](#chapter4.xhtml_fn4_1). Each array will come with an enormous amount of methods[²](#chapter4.xhtml_fn4_2) and attributes[³](#chapter4.xhtml_fn4_3) (more on object-oriented program in [Chapter 14](#chapter14.xhtml)) attached to it. A few are demonstrated below.

![](images/comp04_1.jpg)

Matrix and elementwise multiplication is often useful, too.

![](images/comp04_2.jpg)

I should mention that there is also a matrix type in Numpy; however, this is not described in this text because it is preferable to work with Numpy arrays [(Albon, 2018)](#refbib.xhtml_refbib9).

## 4.2 The Matrix and array Classes in R

In Python, adding a dimension to your “container” is simple. You keep using Numpy arrays, and you just change the .shape attribute (perhaps with a call to .reshape() or something similar). In R, there is a stronger distinction between 1-,2-, and 3-dimensional containers. Each has its own class. 2-dimensional containers that store objects of the same type are of the matrix class. Containers with 3 or more dimensions are of the array class[⁴](#chapter4.xhtml_fn4_4). In this section, I will provide a quick introduction to using these two classes. For more information, see [Chapter 3](#chapter3.xhtml) of [(Matloff, 2011)](#refbib.xhtml_refbib39).

I usually create matrix objects with the matrix() function or the as.matrix() function. matrix() is to be preferred in my opinion. The first argument is explicitly a vector of all the flattened data that you want in your matrix. On the other hand, as.matrix() is more flexible; it takes in a variety of R objects (e.g. data.frames), and tries to figure out what to do with them on a case-by-case basis. In other words, as.matrix() is a *generic function*. More information about generic functions is provided in [Section 14.2.2](#chapter14.xhtml_sec14_2_2).

Some other things to remember with matrix(): byrow= is FALSE by default, and you will also need to specify either ncol= and/or nrow= if you want anything that isn't a 1-column matrix.

![](images/comp04_3.jpg)

array() is used to create array objects. This type is used less than the matrix type, but this doesn't mean you should avoid learning about it. This is mostly a reflection of what kind of data sets people prefer to work with, and the fact that matrix algebra is generally better understood than tensor algebra. You won't be able to avoid 3-d data sets (3-dimensions, not a 3-column matrix) forever, though, particularly if you're working in an area such as neuroimaging or computer vision.

![](images/comp04_4.jpg)

You can matrix-multiply matrix objects together with the %*% operator. If you're working on this, then the transpose operator (i.e. t()) comes in handy, too. You can still use element-wise (Hadamard) multiplication. This is defined with the more familiar multiplication operator *.

![](images/comp04_5.jpg)

Sometimes you need to access or modify individual elements of a matrix object. You can use the familiar [ and [< - operators to do this. Here is a setting example. You don't need to worry about coercion to different types here.

![](images/comp04_6.jpg)

Here are some extraction examples. Notice that, if it can, [ will coerce a matrix to vector. If you wish to avoid this, you can specify drop=FALSE.

![](images/comp04_7.jpg)

There are other functions that operate on one or more matrix objects in more interesting ways, but much of this will be covered in future sections. For instance, we will describe how apply() works with matrixs in Section 15, and we will discuss combining matrix objects in different ways in Section 12.

## 4.3 Exercises

### 4.3.1 R Questions

1.  Consider the following data set. Let *N* = 20 be the number of rows. For *i* = 1, …, *N*, define **x**[*i*] ∈ ℝ⁴ as the data in row *i*.

    ![](images/comp04_8.jpg)

    For the following problems, make sure to only use the transpose function t(), matrix multiplication (i.e. %*%), and scalar multiplication/division. You may use other functions in interactive mode to check your work, but please do not use them in your submission.

    1.  Calculate the sample mean $\overline{\mathbf{x}} = \frac{1}{N}{\sum\limits_{i = 1}^{N}\mathbf{x}_{i}}$. Check your work with colMeans(), **but don't use that function in your submitted code.** Assign it to the variable xbar. Make sure it is a 4 × 1 matrix object.

    2.  Calculate the 4 × 4 sample covariance of the following data. Call the variable mySampCov, and make sure it is also a matrix object. **You can check your work with cov(), but don't use it in your submitted code.** A formula for the sample covariance is

        $$\begin{array}{r} {\frac{1}{N - 1}{\sum\limits_{i = 1}^{N}{(\mathbf{x}_{i} - \overline{\mathbf{x}})}}{(\mathbf{x}_{i} - \overline{\mathbf{x}})}^{\intercal}} \end{array}$$(4.1)

2.  Create a matrix called P that has 100 rows, 100 columns, all of its elements nonnegative, 1/10 on every diagonal element, and all rows summing to one. This matrix is called **stochastic** and it describes how a Markov chain moves randomly through time.

3.  Create a matrix called X that has one thousand rows, four columns, has every element set to either 0 or 1, has its first column set to all 1s, has the second column set to 1 in the second 250 elements and 0 elsewhere, has the third column set to 1 in the third 250 spots and 0 elsewhere, and has the fourth column set to 1 in the last 250 spots and 0 elsewhere. In other words, it looks something like

    $$\begin{array}{l} \left\lbrack \begin{array}{llll} \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{1}_{250} & \mathbf{0}_{250} \\ \mathbf{1}_{250} & \mathbf{0}_{250} & \mathbf{0}_{250} & \mathbf{1}_{250} \end{array} \right\rbrack \end{array}$$(4.2)

    where **1**[250] and **0**[250] are length 250 column vectors with all of their elements set to 1 or 0, respectively.

    1.  Compute the **projection (or hat) matrix** **H** :  = **X**(**X**^⊺**X**)^(−1)**X**^⊺. Make it a matrix and call it H.

    2.  An **exchangeable** covariance matrix for a random vector is a covariance matrix that has all the same variances, and all the same covariances. In other words, it has two unique elements: the diagonal elements should be the same, and the off-diagonals should be the same. In R, generate ten 100 × 100 **exchangeable** covariance matrices, each with 2 as the variance, and have the possible covariances take values in the collection 0,.01,.02,…,.09\. Store these ten covariance matrices in a three-dimensional array. The first index should be each matrix's row index, the second should be the column index of each matrix, and the third index should be the “layer” or “slice” indicating which of the 10 matrices you have. Name this array myCovMats

    3.  In R, generate one hundred 10 × 10 **exchangeable** covariance matrices, each with 2 as the variance, and have the possible covariances take values in the collection 0,0.0009090909,…,0.0890909091,.09\. Store these 100 covariance matrices in a three-dimensional array. The first index should be each matrix's row index, the second should be the column index of each matrix, and the third index should be the “layer” or “slice” indicating which of the 100 matrices you have. Name this array myCovMats2

### 4.3.2 Python Questions

1.  Let **X** be an *n* × 1 random vector. It has a multivariate normal distribution with mean vector **m** and positive definite covariance matrix **C** if its probability density function can be written as

    $$\begin{array}{r} {f(\mathbf{x};\mathbf{m},\mathbf{C}) = {(2\pi)}^{- n/2}\text{det}\left( \mathbf{C} \right)^{- 1/2}\exp\left\lbrack {- \frac{1}{2}{(\mathbf{x} - \mathbf{m})}^{\intercal}\mathbf{C}^{- 1}(\mathbf{x} - \mathbf{m})} \right\rbrack} \end{array}$$(4.3)

    Evaluating this density should be done with care. There is no one function that is optimal for all situations. Here are a couple quick things to consider.

    *   Inverting very large matrices with either np.linalg.solve[⁵](#chapter4.xhtml_fn4_5) or np.linalg.inv[⁶](#chapter4.xhtml_fn4_6) becomes very slow if the covariance matrix is high-dimensional. If you have special assumptions about the structure of the covariance matrix, use it! Also, it's a good idea to be aware of what happens when you try to invert noninvertible matrices. For instance, can you rely on errors to be thrown, or will it return a bogus answer?

    *   Recall from the last lab that exponentiating numbers close to −∞ risks numerical underflow. It's better to prefer evaluating log densities (base *e*, the natural logarithm). There are also special functions that evaluate log determinants[⁷](#chapter4.xhtml_fn4_7) that are less likely to underflow/overflow, too!

    Complete the following problems. **Do not use pre-made functions such as scipy.stats.norm[⁸](#chapter4.xhtml_fn4_8) and scipy.stats.multivariate_normal[⁹](#chapter4.xhtml_fn4_9) in your submission, but you may use them to check your work. Use only “standard” functions and Numpy n-dimensional arrays.** Use the following definitions for **x** and **m**:

    ![](images/comp04_9.jpg)
    1.  Let $\mathbf{C} = \begin{bmatrix} 10 & 0 & 0 \\ 0 & 10 & 0 \\ 0 & 0 & 10 \end{bmatrix}$. Evaluate and assign the log density to a float-like called log_dens1. Can you do this without defining a numpy array for **C**?

    2.  Let $\mathbf{C} = \begin{bmatrix} 10 & 0 & 0 \\ 0 & 11 & 0 \\ 0 & 0 & 12 \end{bmatrix}$. Evaluate and assign the log density to a float-like called log_dens2. Can you do this without defining a numpy array for **C**?

    3.  Let $\mathbf{C} = \begin{bmatrix} 10 & {- .9} & {- .9} \\ {- .9} & 11 & {- .9} \\ {- .9} & {- .9} & 12 \end{bmatrix}$. Evaluate and assign the log density to a float-like called log_dens3. Can you do this without defining a numpy array for **C**?

2.  Consider this wine data set[^(10)](#chapter4.xhtml_fn4_10) from [(Cortez et al., 2009)](#refbib.xhtml_refbib16) hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). Read it in with the following code. Note that you might need to use os.chdir() first.

    ![](images/comp04_10.jpg)
    1.  Create the **design matrix** (denoted mathematically by **X**) by removing the "quality" column, and subtracting the column mean from each element. Call the variable X, and make sure that it is a Numpy ndarray, not a Pandas DataFrame.

    2.  Compute the **spectral decomposition** of **X**^⊺**X**. In other words, find “special” matrices[^(11)](#chapter4.xhtml_fn4_11) **V** and **Λ** such that **X**^⊺**X** = **V****Λ****V**^⊺. Note that the *eigenvectors* are stored as columns in a matrix $\mathbf{V}: = \begin{bmatrix} \mathbf{V}_{1} & \cdots & \mathbf{V}_{11} \end{bmatrix}$, and the scalar *eigenvalues* are stored as diagonal elements **Λ** = diag(*λ*[1], …, *λ*[11]). Store the eigenvectors in an ndarray called eig_vecs, and store the eigenvalues in a Numpy array called eig_vals. Hint: use np.linalg.eig()[^(12)](#chapter4.xhtml_fn4_12). Also, if you're rusty with your linear algebra, don't worry too much about refreshing your memory about what eigenvectors and eigenvalues are.

    3.  Compute the **singular value decomposition** of **X**. In other words, find “special”[^(13)](#chapter4.xhtml_fn4_13) matrices **U**, **Σ**, and **V** such that **X** = **U****Σ****V**^⊺. Use np.linalg.svd[^(14)](#chapter4.xhtml_fn4_14), and don't worry too much about the mathematical details. These two decompositions are related. If you do it correctly, the two **V** matrices should be the same, and the elements of **Σ** should be the square roots of the elements of **Λ**. Store the eigenvectors as columns in an ndarray called eig_vecs_v2, and store the singular values (diagonal elements of **Σ**) in a Numpy array called sing_vals.

    4.  Compute the **first principal component** vector, and call it first_pc_v1. The mathematical formula is **X****U**[1] where **U**[1] is the eigenvector associated with the largest eigenvalue *λ*[1]. This can be thought of as, in a sense, the most informative predictor that you can create by averaging together all other predictors.

# 5R's lists versus Python's lists and dicts

DOI: [10.1201/9781003263241-5](https://doi.org/10.1201/9781003263241-5)

When you need to store elements in a container, but you can't guarantee that these elements all have the same type, or you can't guarantee that they all have the same size, then you need a list in R. In Python, you might need a list or dict (short for dictionary) [(Lutz, 2013)](#refbib.xhtml_refbib38).

## 5.1 lists in R

lists are one of the most flexible data types in R. You can access individual elements in many different ways, each element can be of different size, and each element can be of a different type.

![](images/comp05_1.jpg)

If you want to extract an element, you need to decide between using single square brackets or double square brackets. The former returns a list, while the second returns the type of the individual element.

You can also name the elements of a list. This can lead to more readable code. To see why, examine the example below that makes use of spme data about cars (sas, 2021). The lm() function estimates a linear regression model. It returns a list with plenty of components.

![](images/comp05_2.jpg)

## 5.2 lists in Python

Python lists[¹](#chapter5.xhtml_fn5_1) are very flexible, too. There are fewer choices for accessing and modifying elements of lists in Python—you'll most likely end up using the square bracket operator. Elements can be different sizes and types, just like they were with R's lists.

Unlike in R, however, you cannot name elements of lists. If you want a container that allows you to access elements by name, look into Python dictionaries[²](#chapter5.xhtml_fn5_2) (see [Section 5.3](#chapter5.xhtml_sec5_3)) or Pandas' Series objects (see [Section 3.2](#chapter3.xhtml_sec3_2)).

From the example below, you can see that we've been introduced to lists already. We have been constructing Numpy arrays from them.

![](images/comp05_3.jpg)

Python lists have methods attached to them[³](#chapter5.xhtml_fn5_3), which can come in handy.

![](images/comp05_4.jpg)

Creating lists can be done as above, with the square bracket operators. They can also be created with the list() function, and by creating a *list comprehension*. List comprehensions are discussed more in [Section 11.2](#chapter11.xhtml_sec11_2).

![](images/comp05_5.jpg)

The code above makes reference to a type that is not extensively discussed in this text: tuples[⁴](#chapter5.xhtml_fn5_4).

## 5.3 Dictionaries in Python

**Dictionaries[⁵](#chapter5.xhtml_fn5_5)** in Python provide a container of key-value pairs. The keys are *unique*, and they must be *immutable*. strings are the most common key type, but ints can be used as well.

Here is an example of creating a dict with curly braces (i.e. {}). This dict stores the current price of a few popular cryptocurrencies. Accessing an individual element's value using its key is done with the square bracket operator (i.e. []), and deleting elements is done with the del keyword.

![](images/comp05_6.jpg)

You can also create dicts using **dictionary comprehensions**. Just like list comprehensions, these are discussed more in [Section 11.2](#chapter11.xhtml_sec11_2).

![](images/comp05_7.jpg)

Personally, I don't use dictionaries as much as lists. If I have a dictionary, I usually convert it to a Pandas data frame (more information on those in [Section 8.2](#chapter8.xhtml_sec8_2)).

![](images/comp05_8.jpg)

## 5.4 Exercises

### 5.4.1 R Questions

1.  Consider the data sets "adult.data", "car.data", "hungarian.data", "iris.data", "long-beach-va.data" and "switzerland.data" [(Janosi et al., 1988)](#refbib.xhtml_refbib30), [(Fisher, 1988)](#refbib.xhtml_refbib20), (mis, 1996) and (mis, 1997) hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). Read all of these in and store them all as a list of data.frames. Call the list listDfs.

2.  Here are two lists in R:

    ![](images/comp05_9.jpg)
    1.  Make a new list that is these two lists above “squished together.” It has to be length 4, and each element is one of the elements of l1 and l2. Call this list l3. Make sure to delete all the “tags” or “names” of these four elements.

    2.  Extract the third element of l3 as a length one list and assign it to the name l4.

    3.  Extract the third element of l3 as a vector and assign it to the name v1.

### 5.4.2 Python Questions

1.  Read in car.data with pd.read_csv(), and use a DataFrame method to convert that to a dict. Store your answer as car_dict.

2.  Here are two dicts in Python:

    ![](images/comp05_10.jpg)
    1.  Make a new list that is these two dicts above “squished together” (why can't it be another dict?) It has to be length 4, and each value is one of the values of *d*1 and *d*2\. Call this list my_list.

    2.  Use a list comprehension to create a list called special_list of all numbers starting from zero, up to (and including) one million, but don't include numbers that are divisible by any prime number less than seven.

    3.  Assign the average of all elements in the above list to the variable special_ave.

# 6Functions

DOI: [10.1201/9781003263241-6](https://doi.org/10.1201/9781003263241-6)

This text has already covered how to *use* functions that come to us pre-made. At least we have discussed how to use them in a one-off way—just write the name of the function, write some parentheses after that name, and then plug in any requisite arguments by writing them in a comma-separated way between those two parentheses. This is how it works in both R and Python.

In this section we take a look at how to *define* our own functions. This will not only help us to understand pre-made functions, but it will also be useful if we need some extra functionality that isn't already provided to us.

Writing our own functions is also useful for “packaging up” computations. The utility of this will become apparent very soon. Consider the task of estimating a regression model. If you have a function that performs all of the required calculations, then

*   you can estimate models without having to think about lower-level details or write any code yourself, and

*   you can re-use this function every time you fit any model on any data set for any project.

## 6.1 Defining R Functions

To create a function in R, we need another function called function(). We give the output of function() a name in the same way we give names to any other variable in R, by using the assignment operator < -. Here's an example of a toy function called addOne(). Here myInput is a placeholder that refers to whatever the user of the function ends up plugging in.

![](images/comp06_1.jpg)

Below the definition, the function is called with an input of 41. When this happens, the following sequence of events occurs

*   The value 41 is assigned to myInput

*   myOutput is given the value 42

*   myOutput, which is 42, is returned from the function

*   the temporary variables myInput and myOutput are destroyed.

We get the desired answer, and all the unnecessary intermediate variables are cleaned up and thrown away after they are no longer needed.

## 6.2 Defining Python Functions

To create a function in Python, we use the def statement (instead of the function() function in R). The desired name of the function comes next. After that, the formal parameters come, comma-separated inside parentheses, just like in R.

Defining a function in Python is a little more concise. There is no assignment operator like there is in R, there are no curly braces, and return isn't a function like it is in R, so there is no need to use parentheses after it. There is one syntactic addition, though—we need a colon (:) at the end of the first line of the definition.

Here is an example of a toy function called add_one().

![](images/comp06_2.jpg)

Below the definition, the function is called with an input of 41. When this happens, the following sequence of events occurs

*   The value 41 is assigned to my_input

*   my_output is given the value 42

*   my_output, which is 42, is returned from the function

*   the temporary variables my_input and my_output are destroyed.

We get the desired answer, and all the unnecessary intermediate variables are cleaned up and thrown away after they are no longer needed.

## 6.3 More Details on R's User-Defined Functions

Technically, in R, functions are defined as three things bundled together[¹](#chapter6.xhtml_fn6_1):

1.  a **formal argument list** (also known as *formals*),

2.  a **body**, and

3.  a **parent environment**.

The *formal argument list* is exactly what it sounds like. It is the list of arguments a function takes. You can access a function's formal argument list using the formals() function. Note that it is not the *actual* arguments a user will plug in—that isn't knowable at the time the function is created in the first place.

Here is another function that takes a parameter called whichNumber that comes with a **default argument** of 1. If the caller of the function does not specify what she wants to add to myInput, addNumber() will use 1 as the default. This default value shows up in the output of formals(addNumber).

![](images/comp06_3.jpg)

The function's *body* is also exactly what it sounds like. It is the work that a function performs. You can access a function's body using the body() function.

![](images/comp06_4.jpg)

Every function you create also has a *parent environment[²](#chapter6.xhtml_fn6_2)*. You can get/set this using the environment() function. Environments help a function know which variables it is allowed to use and how to use them. The parent environment of a function is where the function was *created*, and it contains variables outside of the body that the function can also use. The rules of which variables a function can use are called *scoping*. When you create functions in R, you are primarily using **lexical scoping**. This is discussed in more detail in [Section 6.5](#chapter6.xhtml_sec6_5).

## 6.4 More Details on Python's User-Defined Functions

Roughly, Python functions have the same things R functions have. They have a **formal parameter list**, a body, and there are namespaces[³](#chapter6.xhtml_fn6_3) created that help organize which variables the function can access, as well as which pieces of code can call this new function. A namespace is just a “mapping from names to objects.”

These three concepts are analogous to those in R. The names are just a bit different sometimes, and it isn't organized in the same way. To access these bits of information, you need to access the *special attributes* of a function. User-defined functions in Python have a lot of pieces of information attached to them. If you'd like to see all of them, you can visit this page of documentation[⁴](#chapter6.xhtml_fn6_4).

So, for instance, let's try to find the *formal parameter list* of a user-defined function below. This is, again, the collection of inputs a function takes. Just like in R, this is not the *actual* arguments a user will plug in—that isn't knowable at the time the function is created.[⁵](#chapter6.xhtml_fn6_5) Here we have another function called add_number() that takes a parameter which_number that is accompanied by a default argument of 1.

![](images/comp06_5.jpg)

The _ _ code_ _ attribute has much more to offer. To see a list of names of all its contents, you can use dir(add_number._ _code_ _).

## 6.5 Function Scope in R

R uses **lexical scoping**. This means, in R,

1.  functions can use *local* variables that are defined inside themselves,

2.  functions can use *global* variables defined in the environment where the function itself was *defined* in, and

3.  functions *cannot* necessarily use *global* variables defined in the environment where the function was *called* in, and

4.  functions will prefer *local* variables to *global* variables if there is a name clash.

The first characteristic is obvious. The second and third are import to distinguish between. Consider the following code below. sillyFunction() can access a because sillyFunction() and a are defined in the same place.

![](images/comp06_6.jpg)

On the other hand, the following example will not work because a and anotherSillyFunc() are not defined in the same place. Calling the function is not the same as defining a function.

![](images/comp06_7.jpg)

Finally, here is a demonstration of a function preferring one a over another. When sillyFunction() attempts to access a, it first looks in its own body, and so the innermost one gets used. On the other hand, print(a) shows 3, the global variable.

![](images/comp06_8.jpg)

The same concept applies if you create functions within functions. The inner function innerFunc() looks “inside-out” for variables, but only in the place it was defined.

Below we call outerFunc(), which then calls innerFunc(). innerFunc() can refer to the variable b, because it lies in the same environment in which innerFunc() was created. Interestingly, innerFunc() can also refer to the variable a, because that variable was captured by outerFunc(), which provides access to innerFunc().

![](images/comp06_9.jpg)

Here's another interesting example. If we ask outerFunc() to return the function innerFunc() (not the return object of innerFunct()…functions are objects, too!), then we might be surprised to see that innerFunc() can still successfully refer to b, even though it doesn't exist inside the *calling environment.* But don't be surprised! What matters is what was available when the function was *created*.

![](images/comp06_10.jpg)

We use this property all the time when we create functions that return other functions. This is discussed in more detail in [Chapter 15](#chapter15.xhtml). In the above example, outerFuncV2(), the function that returned another function, is called a *function factory*.

## 6.6 Function Scope in Python

Python uses **lexical scoping** just like R. This means, in Python,

1.  functions can use *local* variables that are defined inside themselves,

2.  functions have an order of preference for which variable to prefer in the case of a name clash, and

3.  functions can sometimes use variables defined outside itself, but that ability depends on where the function and variable were *defined*, not where the function was *called*.

Regarding characteristics (2) and (3), there is a famous acronym that describes the rules Python follows when finding and choosing variables: **LEGB**.

*   L: Local,

*   E: Enclosing,

*   G: Global, and

*   B: Built-in.

A Python function will search for a variable in these namespaces in this order.[⁶](#chapter6.xhtml_fn6_6)

“*Local*” refers to variables that are defined inside of the function's block. The function below uses the local a over the global one.

![](images/comp06_11.jpg)

“*Enclosing*” refers to variables that were defined in the enclosing namespace, but not the global namespace. These variables are sometimes called **free variables.** In the example below, there is no local a variable for inner_func(), but there is a global one, and one in the enclosing namespace. inner_func() chooses the one in the enclosing namespace. Moreover, inner_func() has its own copy of a to use, even after a was initially destroyed upon the completion of the call to outer_func().

![](images/comp06_12.jpg)

“*Global*” scope contains variables defined in the module-level namespace. If the code in the below example was the entirety of your script, then a would be a global variable.

![](images/comp06_13.jpg)

Just like in R, Python functions **cannot** necessarily find variables where the function was *called*. For example, here is some code that mimics the above R example. Both a and b are accessible from within inner_func(). That is due to LEGB.

However, if we start using outer_func() inside another function, *calling* it in another function, when it was *defined* somewhere else, well then it doesn't have access to variables in the call site. You might be surprised at how the following code functions. Does this print the right string: "this is the a I want to use now!" No!

![](images/comp06_14.jpg)![](images/comp06_15.jpg)

If you feel like you understand lexical scoping, great! You should be ready to take on [Chapter 15](#chapter15.xhtml), then. If not, keep playing around with examples. Without understanding the scoping rules R and Python share, writing your own functions will persistently feel more difficult than it really is.

## 6.7 Modifying a Function's Arguments

Can/should we modify a function's argument? The flexibility to do this sounds empowering; however, not doing it is recommended because it makes programs easier to reason about.

### 6.7.1 Passing by Value in R

In R, it is *difficult* for a function to modify one of its argument.[⁸](#chapter6.xhtml_fn6_8) Consider the following code.

![](images/comp06_16.jpg)

The function f has an argument called arg. When f(a) is performed, changes are made to a *copy* of a. When a function constructs a copy of all input variables inside its body, this is called **pass-by-value** semantics. This copy is a temporary intermediate value that only serves as a starting point for the function to produce a return value of 2.

arg could have been called a, and the same behavior will take place. However, giving these two things different names is helpful to remind you and others that R copies its arguments.

It is still possible to modify a, but I don't recommend doing this either. I will discuss this more in [subsection 6.7](#chapter6.xhtml_sec6_7).

### 6.7.2 Passing by Assignment in Python

The story is more complicated in Python. Python functions have **pass-by-assignment** semantics. This is something that is very unique to Python. What this means is that your ability to modify the arguments of a function depends on

*   what the type of the argument is, and

*   what you're trying to do to it.

We will go throw some examples first, and then explain why this works the way it does. Here is some code that is analogous to the example above.

![](images/comp06_17.jpg)

In this case, a is not modified. That is because a is an int. ints are **immutable** in Python, which means that their value[⁹](#chapter6.xhtml_fn6_9) cannot be changed after they are created, either inside or outside of the function's scope. However, consider the case when a is a list, which is a **mutable** type. A mutable type is one that can have its value changed after its created.

![](images/comp06_18.jpg)

In this case a *is* modified. Changing the value of the argument *inside* the function effects changes to that variable outside of the function.

Ready to be confused? Here is a tricky third example. What happens if we take in a list, but try to do something else with it.

![](images/comp06_19.jpg)

That time a did not permanently change in the global scope. Why does this happen? I thought lists were mutable!

The reason behind all of this doesn't even have anything to do with functions, per se. Rather, it has to do with how Python manages, objects, values, and types[^(10)](#chapter6.xhtml_fn6_10). It also has to do with what happens during assignment[^(11)](#chapter6.xhtml_fn6_11).

Let's revisit the above code, but bring everything out of a function. Python is pass-by-assignment, so all we have to do is understand how assignment works. Starting with the immutable int example, we have the following.

![](images/comp06_20.jpg)

In the first line, the *name* a is bound to the *object* 1. In the second line, the name arg is bound to the *object* that is referred to by the *name* a. After the second line finishes, arg and a are two names for the same object (a fact that you can confirm by inserting arg is a immediately after this line).

In the third line, arg is bound to 2. The variable arg can be changed, but only by re-binding it with a separate object. Re-binding arg does not change the value referred to by a because a still refers to 1, an object separate from 2. There is no reason to re-bind a because it wasn't mentioned at all in the third line.

If we go back to the first function example, it's basically the same idea. The only difference, however, is that arg is in its own scope. Let's look at a simplified version of our second code chunk that uses a mutable list.

![](images/comp06_21.jpg)

In this example, when we run arg = a, the name arg is bound to the same object that is bound to a. This much is the same. The only difference here, though, is that because lists are mutable, changing the first element of arg is done “in place”, and all variables can access the mutated object.

Why did the third example produce unexpected results? The difference is in the line arg = [2]. This rebinds the name arg to a different variable. lists are still mutable, but this has nothing to do with re-binding—re-binding a name works no matter what type of object you're binding it to. In this case we are re-binding arg to a completely different list.

## 6.8 Accessing and Modifying Captured Variables

In the last section, we were talking about variables that were passed in as function arguments. Here we are talking about variables that are **captured**. They are not passed in as variables, but they are still used inside a function. In general, even though it is possible to access and modify non-local captured variables in both languages, it is not a good idea.

### 6.8.1 Accessing Captured Variables in R

As Hadley Wickham writes in his book[^(12)](#chapter6.xhtml_fn6_12), “[l]exical scoping determines where, but not when to look for values.” R has **dynamic lookup**, meaning code inside a function will only try to access a referred-to variable when the function is *running*, not when it is defined.

Consider the R code below. The dataReadyForModeling() function is created in the global environment, and the global environment contains a Boolean variable called dataAreClean.

![](images/comp06_22.jpg)

Now imagine sharing some code with a collaborator. Imagine, further, that your collaborator is the subject-matter expert, and knows little about R programming. Suppose that he changes dataAreClean, a global variable in the script, after he is done. Shouldn't this induce a relatively trivial change to the overall program?

Let's explore this hypothetical further. Consider what could happen if any of the following (very typical) conditions are true:

*   you or your collaborators aren't sure what dataReadyForModeling() will return because you don't understand dynamic lookup, or

*   it's difficult to visually keep track of all assignments to dataAreClean (e.g. your script is quite long or it changes often), or

*   you are not running code sequentially (e.g. you are repeatedly testing chunks at a time instead of clearing out your memory and source()ing from scratch, over and over again).

In each of these situations, understanding of the program would be compromised. However, if you follow the above principle of never referring to non-local variables in function code, all members of the group could do their own work separately, minimizing the dependence on one another.

Another reason violating this could be troublesome is if you define a function that refers to a nonexistent variable. *Defining* the function will never throw an error because R will assume that variable is defined in the global environment. *Calling* the function might throw an error, unless you accidentally defined the variable, or if you forgot to delete a variable whose name you no longer want to use. Defining myFunc() with the code below will not throw an error, even if you think it should!

![](images/comp06_23.jpg)

### 6.8.2 Accessing Captured Variables in Python

It is the same exact situation in Python. Consider everything_is_safe(), a function that is analogous to dataReadyForModeling().

![](images/comp06_24.jpg)

We can also define my_func(), which is analogous to myFunc(). Defining this function doesn't throw an error either.

![](images/comp06_25.jpg)

So stay away from referring to variables outside the body of your function!

### 6.8.3 Modifying Captured Variables in R

Now what if we want to be extra bad, and in addition to *accessing* global variables, we *modify* them, too?

![](images/comp06_26.jpg)

In the program above, makeATwo() copies a into arg. It then assigns 2 to that copy. **Then it takes that 2 and writes it to the global a variable in the parent environment.** It does this using R's super assignment operator < < -. Regardless of the inputs passed in to this function, it will always assign exactly 2 to a, no matter what.

This is problematic because you are pre-occupying your mind with one function: makeATwo(). Whenever you write code that depends on a (or on things that depend on a, or on things that depended on things that depend on a, or …), you'll have to repeatedly interrupt your train of thought to *try* and remember if what you're doing is going to be okay with the current and future makeATwo() call sites.

### 6.8.4 Modifying Captured Variables in Python

There is something in Python that is similar to R's super assignment operator (< < -). It is the global keyword. This keyword will let you modify global variables from inside a function.

![](images/comp06_27.jpg)

## 6.9 Exercises

### 6.9.1 R Questions

1.  Suppose you have a matrix **X** ∈ ℝ^(*n* × *p*) and a column vector **y** ∈ ℝ^(*n*). To estimate the linear regression model

    $$\begin{array}{r} {\mathbf{y} = \mathbf{X\beta} + \epsilon,} \end{array}$$(6.1)

    where **β** ∈ ℝ^(*p*) is a column vector of errors, you can use calculus instead of numerical optimization. The formula for the least squares estimate of **β** is

    $$\begin{array}{r} {\hat{\mathbf{\beta}} = {(\mathbf{X}^{\intercal}\mathbf{X})}^{- 1}\mathbf{X}^{\intercal}\mathbf{y}.} \end{array}$$(6.2)

    Once this *p*-dimensional vector is found, you can also obtain the *predicted (or fitted) values*

    $$\begin{array}{r} {\hat{\mathbf{y}}: = \mathbf{X}\hat{\mathbf{\beta}},} \end{array}$$(6.3)

    and the *residuals (or errors)*

    $$\begin{array}{r} {\mathbf{y} - \hat{\mathbf{y}}} \end{array}$$(6.4)

    Write a function called getLinModEstimates() that takes in two arguments in the following order:

    *   the vector of response data **y**

    *   the matrix of predictors **X**.

    Have it return a named list with three outputs inside:

    *   the coefficient estimates as a vector,

    *   a vector of fitted values, and

    *   a vector of residuals.

    The three elements of the returned list should have the names coefficients, fitVals, and residuals.

2.  Write a function called monteCarlo that

    *   takes as an input a function sim(n) that simulates n scalar variables,

    *   takes as an input a function that evaluates *f*(*x*) on each random variable sample and that ideally takes in all of the random variables as a vector, and

    *   returns a function that takes one integer-valued argument (num_sims) and outputs a length one vector.

    Assume sim(n) only has one argument: n, which is the number of simulations desired. sim(n)'s output should be a length nvector.

    The output of this returned function should be a Monte Carlo estimate of the expectation: $\mathbb{E}\lbrack f(X)\rbrack \approx \frac{1}{n}{\sum\limits_{i = 1}^{n}f}(X^{i})$.

3.  Write a function called myDFT() that computes the **Discrete Fourier Transform** of a vector and returns another vector. Feel free to check your work against spec.pgram(), fft(), or astsa::mvspec(), but do not include calls to those functions in your submission. Also, you should be aware that different functions transform and scale the answer differently, so be sure to read the documentation of any function you use to test against.

    Given data *x*[1], *x*[2], …, *x*[*n*], $i = \sqrt{- 1}$, and the **Fourier/fundamental frequencies** *ω*[*j*] = *j*/*n* for *j* = 0, 1, …, *n* − 1, we define the discrete Fourier transform (DFT) as:

    $$\begin{array}{r} {d(\omega_{j}) = n^{- 1/2}{\sum\limits_{t = 1}^{n}x_{t}}e^{- 2\pi i\omega_{j}t}} \end{array}$$(6.5)

### 6.9.2 Python Questions

1.  Estimating statistical models often involves some form of optimization, and often times, optimization is performed numerically. One of the most famous optimization algorithms is **Newton's method**.

    Suppose you have a function *f*(*x*) that takes a scalar-valued input and returns a scalar as well. Also, suppose you have the function's derivative *f*^′(*x*), its second derivative *f*^″(*x*), and a starting point guess for what the minimizing input of *f*(*x*) is: *x*[0].

    The algorithm repeatedly applies the following recursion:

    $$\begin{array}{r} {x_{n + 1} = x_{n} - \frac{f'(x_{n})}{f^{''}(x_{n})}.} \end{array}$$(6.6)

    Under appropriate regularity conditions for *f*, after many iterations of the above recursion, when *ñ* is very large, *x*[*ñ*] will be nearly the same as *x*[*ñ* − 1], and *x*[*ñ*] is pretty close to argmin[*x*]*f*(*x*). In other words, *x*[*ñ*] is the minimizer of *f*, and a root of *f*^′.

    1.  Write a function called f that takes a floatx and returns (*x* − 42)² − 33.

    2.  Write a function called f_prime that takes a float and returns the derivative of the above.

    3.  Write a function called f_dub_prime that takes a float and returns an evaluation of the second derivative of *f*.

    4.  Theoretically, what is the minimizer of *f*? Assign your answer to the variable best_x.

    5.  Write a function called minimize() that takes three arguments, and performs **ten iterations** of Newton's algorithm, after which it returns *x*[10]. Don't be afraid of copy/pasting ten or so lines of code. We haven't learned loops yet, so that's fine. The ordered arguments are:

        *   the function that evaluates the derivative of the function you're interested in,

        *   the function that evaluates the second derivative of your objective function,

        *   an initial guess of the minimizer.

    6.  Test your function by plugging in the above functions, and use a starting point of 10\. Assign the output to a variable called x_ten.

2.  Write a function called smw_inverse(A,U,C,V) that returns the inverse of a matrix using the **Sherman-Morrison-Woodbury formula** [(Guttman, 1946)](#refbib.xhtml_refbib25). Have it take the arguments *A, U, C*, and *V* in that order and as Numpy ndarrays. Assume that A is a diagonal matrix.

    $$\begin{array}{r} {{(A + UCV)}^{- 1} = A^{- 1} - A^{- 1}U{(C^{- 1} + VA^{- 1}U)}^{- 1}VA^{- 1}} \end{array}$$(6.7)

    Despite being difficult to remember, this formula can be quite handy for speeding up matrix inversions when *A* and *C* are easier to invert (e.g. if *A* is diagonal and *C* is a scalar). The formula often shows up a lot in applications where you multiply matrices together (there are many such examples).

    To check your work, pick certain inputs, and make sure your formula corresponds with the naive, left-hand-side approach.

# 7Categorical Data

DOI: [10.1201/9781003263241-7](https://doi.org/10.1201/9781003263241-7)

While statisticians may describe data as being either categorical or numerical, this classification is different than classifying data by its *type* in a program. So, strictly speaking, if you have categorical data, you are not obligated to use any particular type to represent it in your script.

However, there are types that are specifically designed to be used with categorical data, and so they are especially advantageous to use if you end up with the opportunity. We describe a few of them here in this chapter.

## 7.1 factors in R

Categorical data in R is often stored in a factor[¹](#chapter7.xhtml_fn7_1) variable. factors are more special than vectors of integers because

*   they have a levels attribute, which is comprised of all the possible values that each response could be;

*   they may or may not be *ordered*, which will also control how they are used in mathematical functions;

*   they might have a contrasts attribute, which will control how they are used in statistical modeling functions.

Here is a first example. Say we asked three people what their favorite season was. The data might look something like this.

![](images/comp07_1.jpg)

factors always have levels, which is the collection of all possible unique values each observation can take.

factors can be ordered or unordered. Ordered factors are for *ordinal* data. Ordinal data is a particular type of categorical data that recognizes the categories have a natural order (e.g. low/ medium/high and not red/green/blue).

As another example, say we asked ten people how much they liked statistical computing, and they could only respond “love it”, “it's okay” or “hate it”. The data might look something like this.

![](images/comp07_2.jpg)

Last, factors may or may not have a contrast attribute. You can get or set this with the contrasts() function. This will influence some of the functions you use on your data that estimate statistical models.

I will not discuss specifics of contrasts in this text, but the overall motivation is important. In short, the primary reason for using factors is that they are designed to allow control over *how* you model categorical data. To be more specific, changing attributes of a factor could control the paremeterization of a model you're estimating. If you're using a particular function for modeling with categorical data, you need to know how it treats factors. On the other hand, if you're writing a function that performs modeling of categorical data, you should know how to treat factors.

Here are two examples that you might come across in your studies.

1.  Consider using factors as inputs to a function that performs linear regression. With linear regression models, if you have categorical inputs, there are many choices for how to write down a model. In each model, the collection of parameters will mean different things. In R, you might pick the model by creating the factor in a specific way.

2.  Suppose you are interested in estimating a classification model. In this case, the *dependent* variable is categorical, not the independent variable. With these types of models, choosing whether or not your factor is ordered is critical. These options would estimate completely different models, so choose wisely!

The mathematical details of these examples is outside of the scope of this text. If you have not learned about dummy variables in a regression course, or if you have not considered the difference between multinomial logistic regression and ordinal logistic regression, or if you have but you're just a little rusty, that is totally fine. I only mention these as examples for how the factor type can trigger special behavior.

In addition to creating one with factor(), there are two other common ways that you can end up with factors:

1.  creating factors from numerical data, and

2.  when reading in an external data file, one of the columns is coerced to a factor.

Here is an example of (1). We can take non-categorical data, and cut() it into something categorical.

![](images/comp07_3.jpg)

Finally, be mindful of how different functions read in external data sets. When reading in an external file, if a particular function comes across a column that has characters in it, it will need to decide whether to store that column as a character vector, or as a factor. For example, read.csv() and read.table() have a stringsAsFactors= argument that you should be mindful of.

## 7.2 Two Options for Categorical Data in Pandas

Pandas provides two options for storing categorical data. They are both very similar to R's factors. You may use either

1.  a Pandas Series with a special dtype, or

2.  a Pandas Categorical container.

Pandas' Series were discussed earlier in [Sections 3.2](#chapter3.xhtml_sec3_2) and [3.4](#chapter3.xhtml_sec3_4). These were containers that forced every element to share the same dtype. Here, we specify dtype="category" in pd.Series().

![](images/comp07_4.jpg)

The second option is to use Pandas' Categorical containers. They are quite similar, so the choice is subtle. Like Series containers, they also force all of their elements to share the same shared dtype.

![](images/comp07_5.jpg)

You might have noticed that, with the Categorical container, methods and data members were not accessed through the .cat accessor. It is also more similar to R's factors because you can specify more arguments in the constructor.

![](images/comp07_6.jpg)

With Pandas' Series it's more difficult to specify a nondefault dtype. One option is to change them after the object has been created.

![](images/comp07_7.jpg)

Another option is to create the dtype before you create the Series, and pass it into pd.Series().

![](images/comp07_8.jpg)

Just like in R, you can convert numerical data into categorical. The function even has the same name as in R: pd.cut()[²](#chapter7.xhtml_fn7_2). Depending on the type of the input, it will return either a Series or a Categorical[³](#chapter7.xhtml_fn7_3).

![](images/comp07_9.jpg)

Finally, when reading in data from an external source, choose carefully whether you want character data to be stored as a string type, or as a categorical type. Here we use pd.read_csv()[⁴](#chapter7.xhtml_fn7_4) to read in Fisher's Iris data set [(Fisher, 1988)](#refbib.xhtml_refbib20) hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). More information on Pandas' DataFrames can be found in the next chapter.

![](images/comp07_10.jpg)

## 7.3 Exercises

### 7.3.1 R Questions

1.  Read in this chess data set (mis, 1989), hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18), with the following code. You will probably have to change your working directory, but if you do, make sure to comment out that code before you submit your script to me.

    ![](images/comp07_11.jpg)
    1.  Are all of the columns factors? Assign TRUE or FALSE to allFactors.

    2.  Should any of these factors be ordered? Assign TRUE or FALSE to ideallyOrdered. Hint: read the data set description from [https://archive.ics.uci.edu/ml/datasets/Chess+%28King-Rook+vs.+King-Pawn%29](https://archive.ics.uci.edu).

    3.  Are any of these factors currently ordered? Assign TRUE or FALSE to currentlyOrdered.

    4.  What percent (between 0 and 100) of the time is the first column equal to 'f'? Assign your answer to percentF.

2.  Suppose you have the following vector. Please make sure to include this code in your script.

    ![](images/comp07_12.jpg)
    1.  create a factor from normSamps. Map each element to "within 1 sd" or "outside 1 sd" depending on whether the element is within 1 theoretical standard deviation of 0 or not. Call the factor withinOrNot.

### 7.3.2 Python Questions

1.  Consider the following simulated letter grade data for two students:

    ![](images/comp07_13.jpg)
    1.  Convert the two Numpy arrays to one of the Pandas types for categorical data that the textbook discussed. Call these two variables s1 and s2.

    2.  These data are categorical. Are they ordinal? Make sure to adjust s1 and s2 accordingly.

    3.  Calculate the two student GPAs. Assign the floating point numbers to variables named s1_gpa and s2_gpa. Use grade_values to convert each letter grade to a number, and then average all the numbers for each student together using equal weights.

    4.  Is each category equally-spaced? If yes, then these are said to be *interval data*. Does your answer to this question affect the legitimacy of averaging together any ordinal data? Assign a str response to the variable ave_ord_data_response. Hint: consider (any) two different data sets that happen to produce the same GPA. Is the equality of these two GPAs misleading?

    5.  Compute the mode grade for each student. Assign your answers as strs to the variables s1_mode and s2_mode. If there are more than one modes, then assign the one that comes first alphabetically.

2.  Suppose you are creating a *classifier* whose job it is to predict labels. Consider the following DataFrame of predicted labels next to their corresponding actual labels. Please make sure to include this code in your script.

    ![](images/comp07_14.jpg)
    1.  Assign the prediction accuracy, as a percent (between 0 and 100), to the variable perc_acc.

    2.  Create a *confusion matrix* to better assess *which* labels your classifier has a difficult time with. This should be a 3 × 3 Numpy ndarray of percentages. The row will correspond to the predicted label, the column will correspond to the actual label, and number in location (0, 2), say, will be the percent of observations where your model predicted label 1 and the actual was a label 3. Call the variable confusion.

# 8Data Frames

DOI: [10.1201/9781003263241-8](https://doi.org/10.1201/9781003263241-8)

The rectangular array of information (e.g. an Excel spreadsheet) is what many think of when they hear the word “data.” Each column contains elements of a shared data type, and these data types can vary from column to column.

There is a type for this in R and Python: a data frame. It might even be the most common way that data is stored in both R and Python programs because many functions that read in data from an external source return objects of this type (e.g. read.csv() in R and pd.read_csv() in Python).

R and Python's data frames have a number of things in common:

1.  each column must be the same length as all other columns,

2.  each column's elements will all have the same type,

3.  elements in any rows can have different types,

4.  columns and rows can be named in different ways,

5.  there are many ways to get and set different subsets of data, and

6.  when reading in data, the same sorts of difficulties arise in both languages.

## 8.1 Data Frames in R

Let's consider as an example Fisher's “Iris” data set [(Fisher, 1988)](#refbib.xhtml_refbib20) hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). We will read this data set in from a comma separated file (more information on input/output can be found in [Chapter 9](#chapter9.xhtml)). This file can be downloaded from this link: [https://archive.ics.uci.edu/ml/datasets/iris](https://archive.ics.uci.edu).

![](images/comp08_1.jpg)

There are some exceptions, but most data sets can be stored as a data.frame. These kinds of two-dimensional data sets are quite common. Any particular row is often an observation on one experimental unit (e.g. person, place or thing). Looking at a particular column gives you one kind of measurement stored for all observations.

A data.frame is a special case of a list[¹](#chapter8.xhtml_fn8_1). Every element of the list is a column. Columns can be vectors or factors, and they can all be of a different type. This is one of the biggest differences between data frames and matrixs. They are both two-dimensional, but a matrix needs elements to be all the same type. Unlike a general list, a data.frame requires all of its columns to have the same number of elements. In other words, the data.frame is not a “*ragged*” list.

Often times you will need to extract pieces of information from a data.frame. This can be done in many ways. If the columns have names, you can use the $ operator to access a single column. Accessing a single column might be followed up by creating a new vector. You can also use the [ operator to access multiple columns by name.

![](images/comp08_2.jpg)

The [ operator is also useful for selecting rows and columns by index numbers, or by some logical criteria.

![](images/comp08_3.jpg)

In the code above, irisData$species == "Iris-setosa" creates a logical vector (try it!) using the vectorized == operator. The [ operator selects the rows for which the corresponding element of this logical vector is TRUE.

In R, data.frames might have row names. You can get and set this character vector with the rownames() function. You can access rows by name using the square bracket operator.

![](images/comp08_4.jpg)

Code that modifies data usually looks quite similar to code extracting data. You'll notice a lot of the same symbols (e.g. $, [, etc.), but the (< -) will point in the other direction.

![](images/comp08_5.jpg)

## 8.2 Data Frames in Python

The Pandas library in Python has data frames that are modeled after R's [(McKinney, 2017)](#refbib.xhtml_refbib40).

![](images/comp08_6.jpg)

The structure is very similar to that of R's data frame. It's two dimensional, and you can access columns and rows by name or number.[²](#chapter8.xhtml_fn8_2) Each column is a Series object, and each column can have a different dtype, which is analogous to R's situation. Again, because the elements need to be the same type along columns only, this is a big difference between 2-d Numpy ndarrays and DataFrames (c.f. R's matrix versus R's data.frame).

Square brackets are a little different in Python than they are in R. Just like in R, you can access columns by name with square brackets, and you can also access rows. Unlike R, though, you don't have to specify both rows and columns every time you use the square brackets.

![](images/comp08_7.jpg)

You can select columns and rows by number with the .iloc method[³](#chapter8.xhtml_fn8_3). iloc is (probably) short for “integer location.”

![](images/comp08_8.jpg)

Selecting columns by anything besides integer number can be done with the .loc() method[⁴](#chapter8.xhtml_fn8_4). You should generally prefer this method to access columns because accessing things by *name* instead of *number* is more readable. Here are some examples.

![](images/comp08_9.jpg)

Notice we used a slice (i.e. ‘sepal.width’:‘pedal.width’) to access many columns by only referring to the left-most and the right-most. Unlike slicing with numbers, the right end is included[⁵](#chapter8.xhtml_fn8_5). Also note that this does not work with the regular square bracket operator (i.e. iris_data[‘sepal.width’:‘pedal.width’]). The second example filters out the rows where the "species" column elements are equal to "Iris-setosa".

Each DataFrame in Pandas comes with an .index attribute. This is analogous to a row name in R, but it's much more flexible because the index can take on a variety of types. This can help us highlight the difference between .loc and .iloc. Recall that .loc was *label-based selection.* Labels don't necessarily have to be strings. Consider the following example.

![](images/comp08_10.jpg)

iris_data.loc[0] selects the 0th index. The second line reversed the indexes, so this is actually the last row. If you want the first row, use iris_data.iloc[0].

Modifying data inside a data frame looks quite similar to extracting data. You'll recognize a lot of the methods mentioned earlier.

![](images/comp08_11.jpg)

You can also use the .assign() method[⁶](#chapter8.xhtml_fn8_6) to create a new column. This method does not modify the data frame in place. It returns a new DataFrame with the additional column.

![](images/comp08_12.jpg)

## 8.3 Exercises

### 8.3.1 R Questions

1.  Consider the data set "original_rt_snippets.txt" [(Socher et al., 2013)](#refbib.xhtml_refbib44), which is hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). We will calculate the *term frequency-inverse document frequency statistics* [(Jones, 1972)](#refbib.xhtml_refbib31) on this data set, which is a common data transformation technique used in text mining and natural language processing. You may use the stringr library for this question, if you wish.

    1.  read in this data set as a vector and call it corpus.

    2.  create a vector called dictionary that contains the following phrases: “charming”,“fantasy”, “hate”, and “boring”.

    3.  Construct a data.frame with four columns called bagOfWords that contains the number of appearances of each word in the dictionary. Match the exact phrases. For simplicity, don't worry about the case of letters or using regular expressions (c.f. [Section 3.9](#chapter3.xhtml_sec3_9)). Label the columns of this data.frame with the phrases you're searching for. Try to write code that is easy to modify if you decide to change the set of phrases in your dictionary.

    4.  Create a data.frame with four columns called termFrequency. Each element should correspond with the count from the previous data.frame. Instead of the count, each element should be log (1 + count).

    5.  Create a vector of length four called invDocFrequency. The inverse document frequency formula for any term *t* is log ([number ofdocuments in corpus]) minus log ([number of documents that containterm *t*]). Make sure the names of this vector are the same as the words in the dictionary.

    6.  Create a data.frame called tfidf (short for “term frequency-inverse document frequency”). For row/document *d*, and column/term *t*, the formula is the product: [term frequency of term *t* and document *d*] × [inverse doc. freq. of term *t*].

    7.  Extract the elements of corpus that have at least one nonzero element in the corresponding row of tfidf. Call the vectorinformativeDocuments.

    8.  Do you see any documents that were labeled as informative, that do not actually contain the words you searched for?

2.  mtcars is a data set that is built into R, so you don't need to read it in. You can read more about it by typing ?datasets::mtcars.

    1.  Create a new data.frame called withoutDisp that is the same as mtcars, but has its disp column removed.

    2.  Create a new column for withoutDisp called coolnessScore. The formula is $\frac{1}{\text{mpg}} + \text{quarter~mile~time}$.

    3.  Create a new data.frame called sortedWD that is equal to withoutDisp, but sorted in descending order by the coolness score.

    4.  Create a new data.frame from sortedWD called specialRows that keeps only rows where weight (1000lbs) + rear axle ratio < 7

    5.  Calculate the percent reduction in number of rows, going from sortedWD to specialRows. Call it percReduction. Make sure it is between 0 and 100.

3.  This question investigates the *Zillow Home Value Index (ZHVI)*[⁷](#chapter8.xhtml_fn8_7) for single family homes.

    1.  read in "Zip_zhvi_uc_sfr_tier_0.33_0.67_sm_sa_month.csv". Call the data.framehomeData. Remember to be careful with file paths. Also, when looking at the data set with a text editor, be sure that “word wrap” is not turned on.

    2.  Extract the rows of homeData that correspond with Charlottesville, VA, and assign them as a data.frame to the variable cvilleData

    3.  Assign all the unique zip codes to a character vector called cvilleZips.

    4.  Extract the columns of cvilleData that correspond with home prices, and transpose them so that each row of the result corresponds with a different month. Call this new data.frametimeSeriesData. Also, make sure that the column names of this new data.frame are set equal to the appropriate zip codes.

    5.  Write a function called getAveMonthlyChange that takes in a numeric vector, and returns the average change. Your function should not return an NA, so be sure to deal with NAs appropriately.

    6.  Calculate the average monthly price change for each zip code. Store your results in a vector called aveMonthlyChanges. Make sure this vector has named elements so one can extract elements by zip code.

### 8.3.2 Python Questions

1.  This question deals with looking at historical prices of the S & P500 Index. This data was downloaded from [https://finance.yahoo.com](https://finance.yahoo.com) (gsp, 2021). It contains prices starting from “2007-01-03” and going until “2021-10-01”.

    1.  Read in the data file "gspc.csv" as a data.frame and call the variable gspc.

    2.  Use .set_index()[⁸](#chapter8.xhtml_fn8_8) to change the index of gspc to its "Index" column. Store the new DataFrame as gspc_good_idx.

    3.  Recall the formula for *log returns* provided in exercises of [Chapter 3](#chapter3.xhtml). Add a column to gspc_good_idx called log_returns. Calculate them from the column GSPC.Adjusted. Make sure to scale them by 100 and put an np.nan in the first element where you don't have a return.

    4.  Extract all the returns that are available for the year 2021, and store them as a Series called this_year_returns.

    5.  Add a column to gspc_good_idx containing the *drawdown* time series. Call this column drawdown. To calculate drawdown at a given date, subtract that date's price from the running maximum price that is current at that date. Use only adjusted close prices for this calculation.

    6.  Add a column to gspc_good_idx containing the percent drawdown time series. Call this column perc_drawdown. Use the previous column, but make this number a percent of the corresponding running maximum.

    7.  What is the maximum drawdown of this time series? Store it as a percent in the value mdd.

2.  In this question we'll look at some data on radon measurements[⁹](#chapter8.xhtml_fn8_9) [(Gelman and Hill, 2007)](#refbib.xhtml_refbib23). Instead of reading in a text file, we will load the data into Python using the tensorflow_datasets module[^(10)](#chapter8.xhtml_fn8_10) (TFD, 2021).

    Please include the following code in your submission.

    ![](images/comp08_13.jpg)

    Many of you will need to install tensorflow and tensorflow_datasets before you're able to import it. If that's so, please read [Section 10.2](#chapter10.xhtml_sec10_2) for more information on how to install packages.

    1.  Assign to worst_row the row of d that is associated the highest recorded level of radon. Make sure it a DataFrame.

    2.  Assign to nrows and ncols the number of rows and columns of d, respectively.

    3.  Assign the most common column data type to most_common_dtype. Make sure the variable is of type numpy.dtype

    4.  Are there any observations from Virginia in this data set? If so, assign True to any_va. Otherwise assign False.

    5.  Create a new column in d called dist_from_cville. Use the **Haversine formula** to calculate distance between each row and the University of Virginia, in kilometers.

        *   Assume the University of Virginia is at 38.0336^∘ N, 78.5080^∘W

        *   Assume the Earth's radius *r* = 6378.137 kilometers.

        *   The formula for distance between (*λ*[1], *ϕ*[1]) (signed longitude in radians, signed latitude in radians) and (*λ*[2], *ϕ*[2]) is

        $$\begin{array}{r} {2r\text{arcsin}\left( \sqrt{{\sin}^{2}\left( \frac{\phi_{2} - \phi_{1}}{2} \right) + \cos(\phi_{1})\cos(\phi_{2}){\sin}^{2}\left( \frac{\lambda_{2} - \lambda_{1}}{2} \right)} \right)} \end{array}$$(8.1)

    6.  What is the average radon measurement between all measurements taken at the place that is closest to where we are now? Assign your answer as a float to close_ave

# Part IICommon Tasks and Patterns

# 9Input and Output

DOI: [10.1201/9781003263241-9](https://doi.org/10.1201/9781003263241-9)

## 9.1 General Input Considerations

So far, this text has been favoring the creation of small pieces of data *within our scripts.* The avoidance of reading in data from an external file has been avoided primarily for pedagogical purposes. In general, one might have

*   data read in from a plain text file (e.g. "my_data.csv" or "log_file.txt") ,

*   data read in from a database (e.g. MySQL, PostgreSQL, etc.), or

*   data created in a script (either deterministically or randomly).

When discussing reading in data, this text mostly focuses on the first category. Here are the reasons for its doing so:

1.  text-files are more readily-available to students than databases,

2.  teaching the second category requires teaching SQL, and that would introduce conceptual overlap, and

3.  the third category is programmatically self-explanatory.

Even though this chapter is written to teach you how to read in files into R and Python, you should not expect that you will know how to read in *all* data sets after reading this section. For both R and Python, there are an enormous amount of functions, different functions have different return types, different functions are suited for different file types, many functions are spread across a plethora of third party libraries, and many of these functions have an enormous amount of arguments. You will probably not be able to memorize everything. In my very humble opinion, I doubt you should want to.

Instead, **focus on developing your ability to identify and diagnose data input problems.** Reading in a data set correctly is often a process of trial-and-error. After attempting to read in a data set, always check the following items. Many of these points were previously mentioned in section @(data-frames-in-r). Some apply to reading in text data more than reading in structured data from a database, and vice versa.

1.  Check that **the correct column *separator* was used, or the correct “fixed-width format” was expected.** If mistakes are made, data frame columns are going to be combined or split apart in weird ways, and often the wrong types are going to be used for pieces of data (e.g. "2,3" instead of 2 and 3.) Also, watch out for when separators are found inside data elements or column names. For example, sometimes it's unclear whether people's names in the “last, first” format can be stored in one or two columns. Also, text data might surprise you with unexpected spaces or other whitespace is a common separator.

2.  Check that **the column names were parsed and stored correctly.** Column names should not be stored as data in R/Python. Functions that read in data should not expect column names when they don't exist in the actual file.

3.  Check that **empty space and metadata was ignored correctly.** Data descriptions are sometimes stored in the same file as the data itself, and that should be skipped over when it's being read in. Empty space between column names and data shouldn't be stored. This can occur at the beginning of the file, and even at the end of the file.

4.  **Check that type choice and recognition of special characters are performed correctly.** Are letters stored as strings or as something else such as an R factor? Are dates and times stored as a special date/time type, or as strings? Is missing data correctly identified? Sometimes data providers use outrageous numbers like −9999 to represent missing data—don't store that as a float or integer!

5.  **Be ready to prompt R or Python to recognize a specific character encoding if you are reading in text data written in another language.** All text data has a character encoding, which is a mapping of numbers to characters. Any specific encoding will dictate what characters are recognizable in a program. If you try to read in data written in another language, the function you are using will likely complain about unrecognized characters. Fortunately, these errors and warnings are easily fixed by specifying a nondefault argument such as encoding= or fileEncoding=.

This is no small task. To make matters worse:

*   you can't (or shouldn't) edit the raw data to suit your needs, to make it easier to read in. You have to work with what you are given. If you were allowed to edit, say, a text file you downloaded onto your own machine, you shouldn't—it will lead to code that doesn't run anywhere else. Additionally, if you abuse write privileges on your company's database, for example—that could be very dangerous as well.

*   Data sets are often quite large, so manually checking each element is often impossible. In this situation you will have to resign yourself to checking the top and bottom of a data set, or maybe anticipate a specific place where problems are likely to appear.

## 9.2 Reading in Text Files with R

You've seen examples of read.csv() used earlier in the book, so it should not surprise you that this is one of the most common ways to read in data in R. Another important function is read.table().

If you look at the source code for read.csv() (type the name of the function without parentheses into the console and press the < Enter > key), you will see it calls read.table(). The primary difference between these functions is default arguments. **Mind the default arguments.** Do not be completely averse to writing a long-line of code to read in a data set correctly. Or do, and choose the function with the best default arguments.

Consider the “Challenger USA Space Shuttle O-Ring Data Set”[¹](#chapter9.xhtml_fn9_1) from [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). The first few rows of the raw text file[²](#chapter9.xhtml_fn9_2) looks like this.

![](images/comp09_1.jpg)

It does not use commas as separators, and there is no header information, so read.csv() used with its default arguments will produce an incorrect result. It will miss the first row by counting it as a column name, and store everything in one column with the wrong type.

![](images/comp09_2.jpg)

Specifying header=FALSE fixes the column name issue, but sep = " " does not fix the separator issue.

![](images/comp09_3.jpg)

One space is strictly one space. Some rows have two, though. This causes there to be two too many columns filled with NAs.

After digging into the documentation a bit further, you will notice that "" works for “one or more spaces, tabs, newlines or carriage returns.” This is why read.table(), with its default arguments, works well.

![](images/comp09_4.jpg)

This data set has columns whose widths are “fixed”, too. It is in “fixed width format” because any given column has all its elements take up a constant amount of characters. The third column has integers with two or three digits, but no matter what, each row has the same number of characters.

You may choose to exploit this and use a specialized function that reads in data in a fixed width format (e.g. read.fwf()). The frustrating thing about this approach, though, is that you have to specify what those widths are. This can be quite tedious, particularly if your data set has many columns and/or many rows. The upside though, is that the files can be a little bit smaller, because the data provider does not have to waste characters on separators.

In the example below, we specify widths that include blank spaces to the left of the digits. On the other hand, if we specified widths=c(2,2,4,4,1), which includes spaces to the *right* of digits, then columns would have been recognized as characters.

![](images/comp09_5.jpg)

If you need to read in some text data that does not possess a tabular structure, then you may need readLines(). This function will read in all of the text, separate each line into an element of a character vector, and will not make any attempt to parse lines into columns. Further processing can be accomplished using the techniques from [Section 3.9](#chapter3.xhtml_sec3_9).

![](images/comp09_6.jpg)

Some of you may have had difficulty reading in the above data. This can happen if your machine's default character encoding is different than mine. For instance, if your character encoding is “GBK”[³](#chapter9.xhtml_fn9_3), then you might get a warning message like “invalid input found on input connection.” This message means that your machine didn't recognize some of the characters in the data set.

These errors are easy to fix, though, so don't worry. Just specify an encoding argument in your function that reads in data.

![](images/comp09_7.jpg)

## 9.3 Reading in Text Files with Pandas

A wide variety of different file formats can be read in with Pandas.[⁴](#chapter9.xhtml_fn9_4) I will only mention a few functions here.

Recall R has read.table() and read.csv(), and that they are very similar. In Pandas, pd.read_csv()[⁵](#chapter9.xhtml_fn9_5) and pd.read_table()[⁶](#chapter9.xhtml_fn9_6) have a lot in common, too. Their primary difference is the default column separator, as well.

Recall the O-Ring data from above. The columns are *not* separated by commas, so if we treat it as a comma-separated file, the resulting Pandas DataFrame is going to be missing all but one of its columns.

![](images/comp09_8.jpg)

By default, pd.read_csv() is expecting column labels, which is also a problem. Unlike R, though, the header= argument is not expected to be a Boolean. You will need to provide a None, instead. The separator needs to be just right, too.

![](images/comp09_9.jpg)

Reading in fixed width files can be done in a way that is nearly identical to the way we did it in R. Here is an example.

![](images/comp09_10.jpg)

If you had chosen widths=[2,2,4,4,1], instead, then the trailing whitespace will cause Pandas to recognize a dtype of object. The reason it is not recognized as a string is because strings can be of different length, and all string types specify a maximum length. If you want to enforce a maximum length, there may be some speed advantages. In the below example, we use d.astype()[⁷](#chapter9.xhtml_fn9_7) to convert two columns' types to pd.StringDtype[⁸](#chapter9.xhtml_fn9_8).

![](images/comp09_11.jpg)

Just like in R, you may run into an encoding issue with a file. For instance, the following will not work because the file contains Chinese characters. If you mostly work with UTF-8 files, you will receive a UnicodeDecodeError if you try to run the following code.

![](images/comp09_12.jpg)

However, the error messages disappear when you specify encoding="gbk".[⁹](#chapter9.xhtml_fn9_9)

![](images/comp09_13.jpg)

You may also read in unstructured, nontabular data with Python. Use the built-in open()[^(11)](#chapter9.xhtml_fn9_11) function to open up a file in read mode, and then use f.readlines() to return a list of strings.

![](images/comp09_14.jpg)

## 9.4 Saving Data in R

Storing data is important for saving your progress. For example, sometimes running a script that performs data cleaning can take a very long time. Saving your progress might free you from the responsibility of running that script many times.

In R, there are many options for storing data. I will mention two: writing data out to a plain text file, and saving a serialized object.

### 9.4.1 Writing Out Tabular Plain Text Data in R

If you want to write out tabular data to a text file, use write.table() or write.csv(). There are two arguments that you must specify, at a minimum: the first argument is your R object (typically a matrix or data.frame), and the second argument is the file path on your hard drive.

Here is an example of writing out d to a file called "oring_out.csv". I choose to include column names, but not row names. I also use commas to separate columns.

![](images/comp09_15.jpg)

The above will not print anything to the R console, but we can use a text editor to take a look at the raw text file on our hard drive. Here are the first three rows.

![](images/comp09_16.jpg)

### 9.4.2 Serialization in R

Alternatively you may choose to store your data in a **serialized** form. With this approach, you are still saving your data in a more permanent way to your hard drive, but it is stored in format that's usually more memory efficient.

For instance, let's save the object d in a file called oring.rds.

![](images/comp09_17.jpg)

After it is saved with saveRDS(), we are free to delete the variable with rm(), because it can be read back in later on. To do this, call readRDS(). This is file has a special format that is recognized by R, so you will not need to worry about any of the usual struggles that occur when reading in data from a plain text file. Additionally, .rds files are typically smaller—oring.rds is only 248 bytes, while "oring_out.csv" is 332 bytes.

![](images/comp09_18.jpg)

You can serialize multiple objects at once, too! Convention dictates that these files end with the .RData suffix. Save your entire global environment with save() or save.image(), and bring it back with load() or attach().

![](images/comp09_19.jpg)

## 9.5 Saving Data in Python

### 9.5.1 Writing Out Tabular Plain Text Data in Python

You can write out tabular data with a variety of DataFrame methods that are named to_*().[^(12)](#chapter9.xhtml_fn9_12). pd.DataFrame.to_csv()[^(13)](#chapter9.xhtml_fn9_13) has a lot of common with write.csv() in R. Below we write out d to a file called oring_out2.csv.

![](images/comp09_20.jpg)

Here is how the first few rows of that file looks in a text editor.

![](images/comp09_21.jpg)

### 9.5.2 Serialization in Python

Serialization functionality is readily available in Python, just like it is in R. In Python, the pickle[^(14)](#chapter9.xhtml_fn9_14) and cPickle libraries are probably the most commonly used. Serializing objects with these libraries is known as *pickling* an object.

Pandas has a .to_pickle()[^(15)](#chapter9.xhtml_fn9_15) wrapper method attached to every DataFrame. Once the pickled object is saved, the file can be read back into Python with pd.read_pickle()[^(16)](#chapter9.xhtml_fn9_16). These functions are extremely convenient, because they call all the required pickle code and hide a decent amount of complexity.

Here is an example of writing out d and then reading the pickled object back in. In Python 3, the file suffix for pickled objects is usually .pickle, but there are many other choices.

![](images/comp09_22.jpg)

In Python, unlike in R, it is more difficult to serialize all of the objects you currently have in memory. It is possible, but it will likely require the use of a third-party library.

Speaking of third-party code, there are many that provide alternative serialization solutions in both R and Python. I do not discuss any in this text. However, I will mention that some of them may provide combinations of the following: an increase in read and write speed, a decrease in required memory, improved security[^(17)](#chapter9.xhtml_fn9_17), improved human readability and interoperability between multiple programming languages. If any of these sound potentially beneficial, I encourage you to conduct further research.

## 9.6 Exercises

### 9.6.1 R Questions

1.  Consider again the data set called "gspc.csv", which contains daily open, high, low and close values for the S & P500 Index.

    1.  Read in this data set as a data.frame, and call it myData. Do not include the code that achieves this in your assignment submission.

    2.  Write out this object as myData.rds. After you are finished, remove myData from memory. Do not include the code that achieves this in your assignment submission.

    3.  Read in myData.rds, and store the variable as financialData. *Do* include the code that achieves this in your project submission. Make sure this code assumes that myData.rds is in the same folder as the code file io_lab.R.

### 9.6.2 Python Questions

1.  We will use the "Google.html" data set mentioned in the chapter.

    1.  Use open() to open the "Google.html" file. Store the output of the function as my_file.

    2.  Use the .readlines() method of the file to write the contents of the file as a list called html_data

    3.  Coerce the list to a DataFrame with one column called html

    4.  Create a Series called nchars_ineach that stores the number of characters in each line of text. Hint: the Series.str attribute has a lot of helpful methods[^(19)](#chapter9.xhtml_fn9_19).

    5.  Create an int-like variable called num_div_tags that holds the total number of times the phrase “< div >” appears in the file.

2.  Consider the data set called "gspc.csv", which contains daily open, high, low and close values for the S & P500 Index.

    1.  Read in this data set as a DataFrame, and call it my_data. Do not include the code that achieves this in your assignment submission.

    2.  Write out this object as "my_data.pickle". After you are finished, remove my_data from memory. Do not include the code that achieves this in your assignment submission.

    3.  Read in "my_data.pickle", and store the variable as financial_data. *Do* include the code that achieves this in your project submission. Make sure this code assumes that "my_data.pickle" is in the same folder as the code file io_lab.py.

# 10Using Third-Party Code

DOI: [10.1201/9781003263241-10](https://doi.org/10.1201/9781003263241-10)

Before using third-party code, it must first be installed. After it is installed, it must be “loaded in” to your session. I will describe both of these steps in R and Python.

## 10.1 Installing Packages in R

In R, there are thousands of free, user-created **packages** [(Lander, 2017)](#refbib.xhtml_refbib36). You can download most of these from the *Comprehensive R Archive Network*[¹](#chapter10.xhtml_fn10_1). You can also download packages from other publishing platforms like Bioconductor[²](#chapter10.xhtml_fn10_2), or Github[³](#chapter10.xhtml_fn10_3). Installing from CRAN is more commonplace, and extremely easy to do. Just use the install.packages() function. This can be run inside your R console, so there is no need to type things into the command line.

![](images/comp10_1.jpg)

## 10.2 Installing Packages in Python

In Python, installing packages is more complicated. Commands must be written in the command line, and there are multiple package managers. This isn't surprising, because Python is used more extensively than R in fields other than data science.

If you followed the suggestions provided in earlier in the text, then you installed Anaconda. This means you will usually be using the conda command[⁴](#chapter10.xhtml_fn10_4). Point-and-click interfaces are made available as well.

![](images/comp10_2.jpg)

There are some packages that will not be available using this method. For more information on that situation, see here.[⁵](#chapter10.xhtml_fn10_5)

## 10.3 Loading Packages in R

After they are installed on your machine, third-party code will need to be “loaded” into your R or Python session.

Loading in a package is relatively simple in R, however complications can arise when different variables share the same name. This happens relatively often because

*   it's easy to create a variable in the global environment that has the same name as another object you don't know about, and

*   different packages you load in sometimes share names accidentally.

Starting off with the basics, here's how to load in a package of third-party code. Just type the following into your R console.

![](images/comp10_3.jpg)

You can also use the require() function, which has slightly different behavior when the requested package is not found.

To understand this more deeply, we need to talk about **environments** again. We discussed these before in [6.3](#chapter6.xhtml_sec6_3), but only in the context of user-defined functions. When we load in a package with library(), we make its contents available by putting it all in an environment for that package.

An environment[⁶](#chapter10.xhtml_fn10_6) holds the names of objects. There are usually several environments, and each holds a different set of functions and variables. All the variables you define are in an environment, every package you load in gets its own environment, and all the functions that come in R pre-loaded have their own environment.

Moreover, all of these environments are connected in a chain-like structure. To see what environments are loaded on your machine, and what order they were loaded in, use the search() function. This displays the **search path[⁷](#chapter10.xhtml_fn10_7)**, or the ordered sequence of all of your environments.

Alternatively, if you're using RStudio, the search path, and the contents of each of its environments, are displayed in the “Environment” window (see [Figure 10.1](#chapter10.xhtml_fig10_1)). You can choose which environment you'd like to look at by selecting it from the drop-down menu. This allows you to see all of the variables in that particular environment. The **global environment** (i.e. ".GlobalEnv") is displayed by default, because that is where you store all the objects you are creating in the console.

![A screenshot of the search path and content of each of the environments of the Environment window.](images/fig10_1.jpg) <details id="kfig10_1"><summary>Long Description for Figure 10.1</summary> 

The top of the window has tabs; Environment, History, Connections, Tutorial, and Presentation. The environment tab is selected. The Global environment is chosen, and displays the details of data and values. The data section displays the results of the data Set, First three rows, First two columns, Iris data, my list, results, and setosa Only. The values section displays the details of a, all elements, b, baby Data, first column, missile Launch Codes set, my double, my Int, my Sum, and responses.</details> 

[Figure 10.1:](#chapter10.xhtml_b10fig10_1) The environment window in RStudio.

When you call library(thePackage), the package has an environment created for it, and it is *inserted between the global environment, and the most recently loaded package.* When you want to access an object by name, R will first search the global environment, and then it will traverse the environments in the search path in order. These has a few important implications.

*   First, **don't define variables in the global environment that are already named in another environment.** There are many variables that come pre-loaded in the base package (to see them, type ls("package:base")), and if you like using a lot of packages, you're increasing the number of names you should avoid using.

*   Second, **don't library() in a package unless you need it, and if you do, be aware of all the names it will mask it packages you loaded in before**. The good news is that library will often print warnings letting you know which names have been masked. The bad news is that it's somewhat out of your control—if you need two packages, then they might have a shared name, and the only thing you can do about it is watch the ordering you load them in.

*   Third, don't use library() inside code that is source()'d in other files. For example, if you attach a package to the search path from within a function you defined, anybody that uses your function loses control over the order of packages that get attached.

All is not lost if there is a name conflict. The variables haven't disappeared. It's just slightly more difficult to refer to them. For instance, if I load in Hmisc [(Harrell Jr et al., 2021)](#refbib.xhtml_refbib26), I get the warning warning that format.pval and units are now masked because they were names that were in "package:base". I can still refer to these masked variables with the double colon operator (::).

![](images/comp10_4.jpg)

## 10.4 Loading Packages in Python

In Python, you use the import statement to access objects defined in another file. It is slightly more complicated than R's library() function, but it is also more flexible. To make the contents of a package called, say, the_package available, type *one of the following* inside a Python session.

![](images/comp10_5.jpg)

To describe the difference between these three approaches, as well as to highlight the important takeaways and compare them with the important takeaways in the last section, we need to discuss what a Python module is, what a package is, and what a Python namespace is.[⁸](#chapter10.xhtml_fn10_8)

*   A Python **module[⁹](#chapter10.xhtml_fn10_9)** is a .py file, separate from the one you are currently editing, with function and/or object definitions in it.[^(10)](#chapter10.xhtml_fn10_10)

*   A package[^(11)](#chapter10.xhtml_fn10_11) is a group of modules.[^(12)](#chapter10.xhtml_fn10_12)

*   A **namespace[^(13)](#chapter10.xhtml_fn10_13)** is “a mapping from names to objects.”

With these definitions, we can define importing. According to the Python documentation[^(14)](#chapter10.xhtml_fn10_14), “[t]he import statement combines two operations; it searches for the named module, then it binds the results of that search to a name in the local scope.”

The sequence of places Python looks for a module is called the search path. This is not the same as R's search path, though. In Python, the search path is a list of places to look for *modules*, not a list of places to look for variables. To see it, import sys, then type sys.path.

After a module is found, the variable names inside it become available to the importing module. These variables are available in the global scope, but the names you use to access them will depend on what kind of import statement you used. From there, you are using the same scoping rules that we described in [6.6](#chapter6.xhtml_sec6_6), which means the LEGB acronym still applies.

### 10.4.1 Importing Examples

In the example below, we import the entire numpy package in a way that lets us refer to it as np. This reduces the amount of typing that is required of us, but it also protects against variable name clashing. We then use the normal() function to simulate normal random variables. This function is in the random sub-module[^(15)](#chapter10.xhtml_fn10_15), which is a sub-module in numpy that collects all of the pseudorandom number generation functionality together.

![](images/comp10_6.jpg)

This is one use of the dot operator (.). It is also used to access attributes and methods of objects (more information on that will come later in [Chapter 14](#chapter14.xhtml)). normal is *inside of* random, which it itself inside of np.

As a second example, suppose we were interested in the stats sub-module[^(16)](#chapter10.xhtml_fn10_16) found inside the scipy package. We could import all of scipy, but just like the above example, that would mean we would need to consistently refer to a variable's module, the sub-module, and the variable name. For long programs, this can become tedious if we had to type scipy.stats.norm over and over again. Instead, let's import the sub-module (or sub-package) and ignore the rest of scipy.

![](images/comp10_7.jpg)

So we don't have to type scipy every time we use something in scipy.stats.

Finally, we can import the function directly, and refer to it with only one letter. This is highly discouraged, though. We are much more likely to accidentally use the name n twice. Further, n is not a very descriptive name, which means it could be difficult to understand what your program is doing later.

![](images/comp10_8.jpg)

Keep in mind, you're always at risk of accidentally re-using names, even if you aren't importing anything. For example, consider the following code.

![](images/comp10_9.jpg)

This is very bad, because now you cannot use the n() function that was imported from the numpy.random sub-module earlier. In other words, it is longer *callable*. The error message from the above code will be something like TypeError: 'int’ object is not callable.

Use the dir() function to see what is available inside a module. Here are a few examples. Type them into your own machine to see what they output.

![](images/comp10_10.jpg)

## 10.5 Exercises

1.  What are important differences in the package installation procedures of R and Python? Select all that apply.

    1.  Installing R packages can be done from within R, while installing packages in Python can be done in the command line.

    2.  Installing R packages can usually be done with the same function install.packages(), while installing packages in Python can be done with a variety of package installers such as pip install and conda install.

    3.  There is only one package repository for R, but many for Python.

    4.  There is only one package repository for Python, but many for R.

2.  What are important similarities and differences in the package loading procedures of R and Python? Select all that apply.

    1.  R and Python both have a search path.

    2.  R's :: operator is very similar to Python's . operator because they can both help access variable names inside packages.

    3.  Python namespaces are unlike R environments in that they are not arranged into a sorted list.

    4.  library(package) in R is similar to from package import * in Python because it will allow you to refer to all variables in package without qualification.

    5.  Python packages might have sub-modules whereas R's packages do not.

3.  In Python, which of the following is, generally speaking, the best way to import?

    *   import the_package

    *   from the_package import *

    *   import the_package as tp

4.  In Python, which of the following is, generally speaking, the worst way to import?

    *   import the_package

    *   from the_package import *

    *   import the_package as tp

5.  In R, if you want to use a function func() from package, do you always have to use library(package) or require(package) first?

    *   Yes, otherwise func() won't be available.

    *   No, you can just use package::func() without calling any function that performs pre-loading.

# 11Control Flow

DOI: [10.1201/9781003263241-11](https://doi.org/10.1201/9781003263241-11)

## 11.1 Conditional Logic

We discussed Boolean/logical objects in 2\. We used these for

*   counting the number of times a condition appeared, and

*   subsetting vectors and data frames.

Another way to use them is to conditionally execute code. You can choose to execute code depending on whether or not a Boolean/logical value is true or not.

This is what an if statement looks like In R[¹](#chapter11.xhtml_fn11_1):

![](images/comp11_1.jpg)

In Python[²](#chapter11.xhtml_fn11_2), you don't need curly braces, but the indentation needs to be just right, and you need a colon [(Lutz, 2013)](#refbib.xhtml_refbib38).

![](images/comp11_2.jpg)

There can be more than one test of truth. To test alternative conditions, you can add one or more else if (in R) or elif (in Python) blocks. The first block with a Boolean that is found to be true will execute, and none of the resulting conditions will be checked.

If no if block or else if/elif block executes, an else block will always execute. That's why else blocks don't need to look at a Boolean. Whether they execute only depends on the Booleans in the previous blocks. If there is no else block, and none of the previous conditions are true, nothing will execute.

![](images/comp11_3.jpg)![](images/comp11_4.jpg)

## 11.2 Loops

One line of code generally does one “thing,” unless you're using loops. Code written inside a loop will execute many times.

The most common loop for us will be a for loop. A simple for loop in R[³](#chapter11.xhtml_fn11_3) might look like this

![](images/comp11_5.jpg)

1.  seq_len(myLength) gives us a vector.

2.  i is a variable that takes on the values found in seq_len(myLength).

3.  Code inside the loop (inside the curly braces), is repeatedly executed, and it may or may not reference the dynamic variable i.

Here is an example of a for loop in Python[⁴](#chapter11.xhtml_fn11_4) [(Lutz, 2013)](#refbib.xhtml_refbib38):

![](images/comp11_6.jpg)

1.  Unsurprisingly, Python's syntax opts for indentation and colons instead of curly braces and parentheses.

2.  Code inside the loop (indented underneath the for line), is repeatedly executed, and it may or may not reference the dynamic variable i.

3.  for loops in Python are more flexible because they iterate over many different types of data structures—in this case range() returns an object of type range[⁵](#chapter11.xhtml_fn11_5).

4.  The range[⁶](#chapter11.xhtml_fn11_6) doesn't generate all the numbers in the sequence at once, so it saves on memory. This can be quite useful if you're looping over a large collection, and you don't need to store everything all at once. However, in this example, r is a list that *does* store all the consecutive integers.

Loops are for repeatedly executing code. for loops are great when you know the number of iterations needed ahead of time. If the number of iterations is not known, then you'll need a while loop. While loops will only terminate after a condition is found to be true. Here are some examples in R[⁷](#chapter11.xhtml_fn11_7) and in Python[⁸](#chapter11.xhtml_fn11_8).

![](images/comp11_7.jpg)![](images/comp11_8.jpg)

Python also provides an alternative way to construct lists similar to the one we constructed in the above example. They are called **list comprehensions[⁹](#chapter11.xhtml_fn11_9)**. These are convenient because you can incorporate iteration and conditional logic in one line of code.

![](images/comp11_9.jpg)

You might also have a look at *generator expressions[^(10)](#chapter11.xhtml_fn11_10)* and *dictionary comprehensions[^(11)](#chapter11.xhtml_fn11_11)*.

R can come close to replicating the above behavior with vectorization, but the conditional part is hard to achieve without subsetting.

![](images/comp11_10.jpg)

## 11.3 Exercises

### 11.3.1 R Questions

1.  Suppose you have a vector of numeric data: *x*[1], …, *x*[*n*]. Write a function called cappedMoveAve(dataVector) that takes in a vector and returns a 3-period “capped” moving average. Make sure to use a for loop. The formula you should use is

    $$\begin{array}{r} {y_{t} = \min\left( {10,\frac{1}{3}{\sum\limits_{i = 0}^{2}x_{t - i}}} \right).} \end{array}$$(11.1)

    The function should return *y*[1], …, *y*[*n*] as a vector. Let *y*[1] = *y*[2] = 0.

2.  Say we have a target[^(12)](#chapter11.xhtml_fn11_12) distribution that we want to sample from:

    $$\begin{array}{l} {p(x) = \left\{ \begin{array}{ll} \frac{x^{2}(1 - x)}{\int_{0}^{1}y^{2}(1 - y)dy} & {0 < x < 1} \\ 0 & \text{otherwise} \end{array}~ \right..} \end{array}$$(11.2)

    The denominator, ∫[0]¹*y*²(1 − *y*)*d**y*, is the target's normalizing constant. You might know how to solve this integral (it's equal to 1/12), but let's pretend for the sake of our example that it's too difficult for us. We want to sample from *p*(*x*) while only being able to evaluate (not sample) from its unnormalized version *f*(*x*) :  = *x*²(1 − *x*). This is a situation that arises often—wanting to sample from some complicated distribution whose density you can only evaluate up to a constant of proportionality.

    Next, let's choose a uniform distribution for our *proposal distribution*: *q*(*x*) = 1 if 0 < *x* < 1. This means we will sample from this distribution, because it's easier. We just need to “adjust” our samples somehow, because it's not the same as our target.

    We can plot all three functions (see [Figure 11.1](#chapter11.xhtml_fig11_1)). The area under the *p*(*x*) and *q*(*x*) curves is 1, because they are true probability density functions. *f*(*x*), however, is not.

    ![A graph plots a line for the function f of x, and two probability density functions, p of x, and q of x.](images/fig11_1.jpg) <details id="kfig11_1"><summary>Long Description for Figure 11.1</summary> 

    The horizontal axis represents x, with values ranging from 0.0 to 1.0\. The vertical axis ranges from 0.0 to 1.5\. The left skewed normal curve p of x begins at (0.0, 0.0), increases gradually to reach the peak at (0.65, 18), decreases rapidly, and ends at (1.0, 0.0). The curve f(x) begins at (0.0, 0.0), reaches a peak at (0.7, 0.2), and ends at (1.0, 0.0). The curve q(x) is a horizontal line drawn at 1.0\. All data are estimated.</details> 

    [Figure 11.1:](#chapter11.xhtml_b11fig11_1) Visualizing our three functions.

    Note that this algorithm allows for other proposal distributions. The only requirement of a proposal distribution is that its range of possible values must subsume the range of possible values of the target.

    1.  Write a function called arSamp(n) that samples from *p*(*x*) using accept-reject sampling. It should take a single argument that is equal to the number of samples desired. Below is one step of the accept-reject algorithm. You will need to do many iterations of this. The number of iterations will be random, because some of these proposals will not be accepted.

    **Algorithm 1**: Accept-Reject Sampling (One Step)

    1.  Find *M* such that $M > \frac{f(x)}{q(x)}$ for all possible *x* (the smaller the better).

    2.  Sample *X* from *q*(*x*).

    3.  Sample *Y* ∣ *X* from $\text{Bernoulli}\left( \frac{f(X)}{q(X)M} \right)$.

    4.  If *Y* = 1, then return *X*.

    5.  Otherwise, return nothing.

3.  Write a function called multiplyTwoMats(A,B) that performs matrix multiplication. It should take two matrix arguments: A and B. Then it should return the matrix product AB. Use two nested for loops to write this function. Make sure to test this function against the usual tool you use to multiply matrices together: %*%.

4.  Suppose you are trying to predict a value of *Y* given some information about a corresponding independent variable *x*. Suppose further that you have a historical data set of observations (*x*[1], *y*[1]), …, (*x*[*n*], *y*[*n*]). One approach for coming up with predictions is to use **Nadaraya—Watson Kernel Regression** [(Nadaraya, 1964)](#refbib.xhtml_refbib41) [(Watson, 1964)](#refbib.xhtml_refbib47). The prediction this approach provides is simply a weighted average of all of the historically-observed data points *y*[1], …, *y*[*n*]. The weight for a given *y*[*i*] will be larger if *x*[*i*] is “close” to the value *x* that you are obtaining predictions for. On the other hand, if *x*[*j*] is far away from *x*, then the weight for *y*[*j*] will be relatively small, and so this data point won't influence the prediction much.

    Write a function called kernReg(xPred,xData,yData,kernFunc) that computes the Nadaraya—Watson estimate of the prediction of *Y* given *X* = *x*. Do not use a for loop in your function definition. The formula is

    $$\begin{array}{r} {{\sum\limits_{i = 1}^{n}\frac{K(x - x_{i})}{{\sum\limits_{j = 1}^{n}K}(x - x_{j})}}y_{i},} \end{array}$$(11.3)

    where *x* is the point you're trying to get a prediction for.

    *   Your function should return one floating point number.

    *   The input xPred will be a floating point number.

    *   The input xData is a one-dimensional vector of numerical data of independent variables.

    *   The input yData is a one-dimensional vector of numerical data of dependent variables.

    *   kernFunc is a function that accepts a numeric vector and returns a floating point. It's vectorized.

    Below is some code that will help you test your predictions. The kernel function, gaussKernel(), implements the Gaussian kernel function $K(z) = \exp\lbrack - z^{2}/2\rbrack/\sqrt{2\pi}$. Notice the creation of preds was commented out. Use a for loop to generate predictions for all elements of xTest and store them in the vector preds.

    ![](images/comp11_11.jpg)

### 11.3.2 Python Questions

1.  Suppose you go to the casino with 10 dollars. You decide that your policy is to play until you go broke, or until you triple your money. The only game you play costs $1 to play. If you lose, you lose that dollar. If you win, you get another $1 in addition to getting your money back.

    1.  Write a function called sim_night(p) that simulates your night of gambling. Have it return a Pandas Series with the running balance of money you have over the course of a night. For example, if you lose 10 games in a row, and go home early, the returned Series contains 9, …, 1, 0. This function will only take one input, p, which is the probability of winning any/every game you play.

    2.  Use a for loop to call your function 5000 times with probability p=.5. Each time, store the number of games played. Store them all in a Numpy array or Pandas Series called simulated_durations.

    3.  Take the average of simulated_durations. This is your Monte Carlo estimate of the expected duration. How does it compare with what you think it should be theoretically?

    4.  Perform the same analysis to estimate the expected duration when *p* = .7. Store your answer as a float called expec_duration.

2.  Suppose you have the following data set. Please include the following snippet in your submission.

    ![](images/comp11_12.jpg)

    This question will demonstrate how to implement **The Bootstrap** [(Efron, 1979)](#refbib.xhtml_refbib19), which is a popular nonparametric approach to understand the distribution of a statistic of interest. The main idea is to calculate your statistic over and over again on *bootstrapped* data sets, which are data sets randomly chosen, with replacement, from your original data set my_data. Each bootstrapped data set is of the same size as the original data set, and each bootstrapped data set will yield one statistic. Collect all of these random statistics, and it is a good approximation to the statistic's theoretical distribution.

    1.  Calculate the mean of this data set and store it as a floating point number called sample_mean.

    2.  Calculate 5,000 bootstrap sample means. Store them in a Numpy array called bootstrapped_means. Use a for loop, and inside the loop, sample with replacement 1000 times from the length 1000 data set. You can use the function np.random.choice() to accomplish this.

    3.  Calculate the sample mean of these bootstrapped means. This is a good estimate of the *theoretical* mean/expectation of the sample mean. Call it mean_of_means.

    4.  Calculate the sample variance of these bootstrapped means. This is a good estimate of the *theoretical* variance of the sample mean. Call it var_of_means.

3.  Write a function called ar_samp(n) that samples from *p*(*x*) using accept-reject sampling. Use any proposal distribution that you'd like. It should take a single argument that is equal to the number of samples desired. Sample from the following target:

    $$\begin{array}{r} {p(x) \propto f(x): = \exp\lbrack\cos(2\pi x)\rbrack x^{2}(1 - x),0 < x < 1.} \end{array}$$(11.4)

# 12Reshaping and Combining Data Sets

DOI: [10.1201/9781003263241-12](https://doi.org/10.1201/9781003263241-12)

## 12.1 Ordering and Sorting Data

Sorting a data set, in ascending order, say, is a common task. You might need to do it because

1.  ordering and ranking is commonly done in *nonparametric statistics*,

2.  you want to inspect the most “extreme” observations in a data set,

3.  it's a pre-processing step before generating visualizations.

In R, it all starts with vectors. There are two common functions you should know: sort() and order(). sort() returns the sorted *data*, while order() returns the *order indexes*.

![](images/comp12_1.jpg)

order() is useful if you're sorting a data frame by a particularly column. Below, we inspect the top 5 most expensive cars in an example data set (sas, 2021). Notice that we need to clean up the MSRP (a character vector) a little first. We use the function gsub() to find patterns in the text, and replace them with the empty string.

![](images/comp12_2.jpg)![](images/comp12_3.jpg)

In Python, Numpy has np.argsort()[¹](#chapter12.xhtml_fn12_1) and np.sort()[²](#chapter12.xhtml_fn12_2).

![](images/comp12_4.jpg)

For Pandas' DataFrames, most of the functions I find useful are methods attached to the DataFrame class. That means that, as long as something is inside a DataFrame, you can use dot notation.

![](images/comp12_5.jpg)

Pandas' DataFrames and Series have a .replace()[³](#chapter12.xhtml_fn12_3) method. We use this to remove dollar signs and commas from the MSRP column. Note that we had to access the .str attribute of the Series column before we used it. After the string was processed, we converted it to a Series of floats with the astype() method.

Finally, sorting the overall data frame could have been done with the same approach as the code we used in R (i.e. raw subsetting by row indexes), but there is a built-in method called sort_values()[⁴](#chapter12.xhtml_fn12_4) that will do it for us.

## 12.2 Stacking Data Sets and Placing Them Shoulder to Shoulder

Stacking data sets on top of each other is a common task. You might need to do it if

1.  you need to add a new row (or many rows) to a data frame,

2.  you need to recombine data sets (e.g. recombine a train/test split), or

3.  you're creating a matrix in a step-by-step way.

In R, this can be done with rbind() (short for “row bind”). Consider the following example that makes use of GIS data queried from [(Albemarle County Geographic Data Services Office, 2021)](#refbib.xhtml_refbib8) and cleaned with code from [(Ford, 2016)](#refbib.xhtml_refbib22).

![](images/comp12_6.jpg)

The above example was with data.frames. This example of rbind() is with matrix objects.

![](images/comp12_7.jpg)

In Python, you can stack data frames with pd.concat()[⁵](#chapter12.xhtml_fn12_5). It has a lot of options, so feel free to peruse them. You can also replace the call to pd.concat() below with test.append(train)[⁶](#chapter12.xhtml_fn12_6). Consider the example below that uses the Albemarle County real estate data [(Albemarle County Geographic Data Services Office, 2021)](#refbib.xhtml_refbib8) [(Ford, 2016)](#refbib.xhtml_refbib22).

![](images/comp12_8.jpg)

Take note of the extra square brackets when we create test. If you use real_estate.iloc[0,] instead, it will return a Series with all the elements coerced to the same type, and this won't pd.concat() properly with the rest of the data!

## 12.3 Merging or Joining Data Sets

If you have two different data sets that provide information about the same experimental units, you can put the two data sets together using a **merge** (aka **join**) operation. In R, you can use the merge() function[⁷](#chapter12.xhtml_fn12_7). In Python, you can use the .merge() method[⁸](#chapter12.xhtml_fn12_8).

Merging (or joining) data sets is not the same as placing them shoulder to shoulder. Placing data sets shoulder to shoulder will not reorder the rows of your data and the operation requires that both input data sets have the same number of rows to start off with. On the other hand, merging data takes care to match rows together in an intelligent way, and it can handle situations of missing or duplicate matches. In both cases, the resulting data set is wider, but with merging, the output might end contain either more or fewer rows.

Here's a clarifying example. Suppose you have to sets of supposedly anonymized data about individual accounts on some online platforms.

![](images/comp12_9.jpg)

The first thing you need to ask yourself is *“which column is the unique identifier that is shared between these two data sets?”* In our case, they both have an “identification number” column. However, these two data sets are coming from different online platforms, and these two places use different schemes to number their users.

In this case, it is better to merge on the email addresses. Users might be using different email addresses on these two platforms, but there's a stronger guarantee that matched email addresses means that you're matching the right accounts. The columns are named differently in each data set, so we must specify them by name.

![](images/comp12_10.jpg)

In Python, merge() is a method attached to each DataFrame instance.

![](images/comp12_11.jpg)

The email addresses [anotherfake@gmail.com](mailto:anotherfake@gmail.com) and [notreal@gmail.com](mailto:notreal@gmail.com) exist in both data sets, so each of these email addresses will end up in the result data frame. The rows in the result data set are wider and have more attributes for each individual.

Notice the duplicate email address, too. In this case, either the user signed up for two accounts using the same email, or one person signed up for an account with another person's email address. In the case of duplicates, both rows will match with the same rows in the other data frame.

Also, in this case, all email addresses that weren't found in both data sets were thrown away. This does not necessarily need to be the intended behavior. For instance, if we wanted to make sure no rows were thrown away, that would be possible. In this case, though, for email addresses that weren't found in both data sets, some information will be missing. Recall that Python and R handle missing data differently ([Section 3.8.2](#chapter3.xhtml_sec3_8_2)).

![](images/comp12_12.jpg)![](images/comp12_13.jpg)

You can see it's slightly more concise in Python. If you are familiar with SQL, you might have heard of inner and outer joins. This is where Pandas takes some of its argument names from[⁹](#chapter12.xhtml_fn12_9).

Finally, if both data sets have multiple values in the column you're joining on, the result can have more rows than either table. This is because *every possible match* shows up.

![](images/comp12_14.jpg)![](images/comp12_15.jpg)

## 12.4 Long versus Wide Data

### 12.4.1 Long versus Wide in R

Many types of data can be stored in either a **wide** or **long** format.

The classical example is data from a *longitudinal study.* If an experimental unit (in the example below this is a person) is repeatedly measured over time, each row would correspond to an experimental unit *and* an observation time in a data set in a long form.

![](images/comp12_16.jpg)

A long format can also be used if you have multiple observations (at a single time point) on an experimental unit. Here is another example.

![](images/comp12_17.jpg)

If you would like to reshape the long data sets into a wide format, you can use the reshape() function. You will need to specify which columns correspond with the experimental unit, and which column is the “factor” variable.

![](images/comp12_18.jpg)![](images/comp12_19.jpg)

reshape() will also go in the other direction: it can take wide data and convert it into long data

![](images/comp12_20.jpg)

### 12.4.2 Long versus Wide in Python

With Pandas, we can take make long data wide with pd.DataFrame.pivot()[^(10)](#chapter12.xhtml_fn12_10), and we can go in the other direction with pd.DataFrame.melt()[^(11)](#chapter12.xhtml_fn12_11).

When going from long to wide, make sure to use the pd.DataFrame.reset_index()[^(12)](#chapter12.xhtml_fn12_12) method afterwards to reshape the data and remove the index. Here is an example similar to the one above.

![](images/comp12_21.jpg)

Here's one more example showing the same functionality—going from long to wide format.

![](images/comp12_22.jpg)

Here are some examples of going in the other direction: from wide to long with pd.DataFrame.melt()[^(13)](#chapter12.xhtml_fn12_13). The first example specifies value columns by integers.

![](images/comp12_23.jpg)

The second example uses strings to specify value columns.

![](images/comp12_24.jpg)

## 12.5 Exercises

### 12.5.1 R Questions

1.  Recall the car.data data set (mis, 1997), which is hosted by [(Dua and Graff, 2017)](#refbib.xhtml_refbib18).

    1.  Read in the data set as carData.

    2.  Convert the third and fourth columns to *ordered* factors.

    3.  Order the data by the third and then the fourth column (simultaneously). Do not change the data in place. Instead store it under the name ordCarData1

    4.  Order the data by the fourth and then the third column (simultaneously). Do not change the data in place. Instead store it under the name ordCarData2

2.  ![](images/comp12_25.jpg)
    1.  Pretend day1Data and day2Data are two separate data sets that possess the same type of measures but on different experimental units. Stack day1Data on top of day2Data and call the result stackedData.

    2.  Pretend day1Data and day2Data are different measurements on the same experimental units. Place them shoulder to shoulder and call the result sideBySide. Put day1Data first, and day2Data second.

3.  If you are dealing with random matrices, you might need to **vectorize** a matrix object. This is not the same as “vectorization” in programming. Instead, it means you write the matrix as a big column vector by stacking the columns on top of each other. Specifically, if you have a *n* × *p* real-valued matrix **X**, then

    $$\begin{array}{l} {\text{vec}(\mathbf{X}) = \left\lbrack \begin{array}{l} \mathbf{X}_{1} \\ \vdots \\ \mathbf{X}_{p} \end{array} \right\rbrack} \end{array}$$(12.1)

    where **X**[*i*] is the *i*th column as an *n* × 1 column vector. There is another operator that we will use, the **Kronecker product:**

    $$\begin{array}{l} {\mathbf{A} \otimes \mathbf{B} = \left\lbrack \begin{array}{ll} {a_{11}\mathbf{B}} & {\cdots a_{1n}\mathbf{B}} \\ \vdots & {\ddots \vdots} \\ {a_{m1}\mathbf{B}} & {\cdots a_{mn}\mathbf{B}} \end{array} \right\rbrack.} \end{array}$$(12.2)

    If **A** is *m* × *n* and **B** is *p* × *q*, then **A** ⊗ **B** is *p**m* × *q**n*.

    1.  Write a function called vec(myMatrix). Its input should be one matrix object. It's output should be a vector. Hint: matrix objects are stored in column-major order.

    2.  Write a function called unVec(myVector, nRows) that takes in the vectorized matrix as a vector, splits that into elements with nRows elements, and then places them together shoulder-to-shoulder as a matrix.

    3.  Write a function called stackUp(m, BMat) that returns **1**[*m*] ⊗ **B** where **1**[*m*] is a length *m* column vector of ones. You may check your work with %x%, but do not use this in your function.

    4.  Write a function called shoulderToShoulder(n, BMat) that returns **1**[*n*]^⊤ ⊗ **B** where **1**[*n*]^⊤ is a length *n* row vector of ones. You may check your work with %x%, but do not use this in your function.

4.  This problem uses the Militarized Interstate Disputes (v5.0) [(Palmer et al.,)](#refbib.xhtml_refbib42) data set from The Correlates of War Project[^(14)](#chapter12.xhtml_fn12_14). There are four .csv files we use for this problem. MIDA 5.0.csv contains the essential attributes of each militarized interstate dispute from 1/1/1816 through 12/31/2014. MIDB 5.0.csv describes the participants in each of those disputes. MIDI 5.0.csv contains the essential elements of each militarized interstate incident, and MIDIP 5.0.csv describes the participants in each of those incidents.

    1.  Read in the four data sets and give them the names mida, midb, midi, and midp. Take care to convert all instances of -9 to NA.

    2.  Examine all rows of midb where its dispnum column equals 2. Do not change midb permanently. Are these two rows corresponding to the same conflict? If so, assign TRUE to sameConflict. Otherwise, assign FALSE.

    3.  Join the first two data sets together on the dispute number column (dispnum). Call the resulting data.framejoin1. Do not address any concerns about duplicate columns.

    4.  Is there any difference between doing an inner join and an outer join in the previous question? If there was a difference, assign TRUE to theyAreNotTheSame. Otherwise, assign FALSE to it.

    5.  Join the last two data sets together by incidnum and call the result join2. Is there any difference between an inner and an outer join for this problem? Why or why not? Do not address any concerns about duplicate columns.

    6.  The codebook mentions that the last two data sets don't go as far back in time as the first two. Suppose then that we only care about the events in join2. Merge join2 and join1 in a way where all undesired rows from join1 are discarded, and all rows from join2 are kept. Call the resulting data.framemidData. Do not address any concerns about duplicate columns.

    7.  Use a scatterplot to display the relationship between the maximum duration and the end year. Plot each country as a different color.

    8.  Create a data.frame called longData that has the following three columns from midp: incidnum (incident identification number) stabb (state abbreviation of participant) and fatalpre (precise number of fatalities). Convert this to “wide” format. Make the new table called wideData. Use the incident number row as a unique row-identifying variable.

    9.  Bonus Question: identify all column pairs that contain duplicate information in midData, remove all but one of the columns, and change the column name back to its original name.

### 12.5.2 Python Questions

1.  Once again, recall the "car.data" data set (mis, 1997).

    1.  Read in the data set as car_data.

    2.  Order the data by the third and then the fourth column. Do not change the data in place. Instead store it under the name ord_car_data1

    3.  Order the data by the fourth and then the third column. Do not change the data in place. Instead store it under the name ord_car_data2

2.  Consider the following random data set.

    ![](images/comp12_26.jpg)
    1.  Pretend d1 and d2 are two separate data sets that possess the same type of measures but on different experimental units. Stack d1 on top of d2 and call the result stacked_data_sets. Make sure the index of the result is the numbers 0 through 39

    2.  Pretend d1 and d2 are different measurements on the same experimental units. Place them shoulder to shoulder and call the result side_by_side_data_sets. Put d1 first, and d2 second.

3.  Consider the following two data sets:

    ![](images/comp12_27.jpg)
    1.  Join/merge the two data sets together in such a way that there is a row for every dog, whether or not both tables have information for that dog. Call the result merged1.

    2.  Join/merge the two data sets together in such a way that there are only rows for every dog in dataset1, whether or not there is information about these dogs' breeds. Call the result merged2.

    3.  Join/merge the two data sets together in such a way that there are only rows for every dog in dataset2, whether or not there is information about the dogs' nicknames. Call the result merged3.

    4.  Join/merge the two data sets together in such a way that all rows possess complete information. Call the result merged4.

4.  Let's consider Fisher's “Iris” data set [(Fisher, 1988)](#refbib.xhtml_refbib20) again.

    1.  Read in iris.csv and store the DataFrame with the name iris. Let it have the column names ‘a’, ‘b’, ‘c’, ‘d’ and ‘e’.

    2.  Create a DataFrame called name_key that stores correspondences between long names and short names. It should have three rows and two columns. The long names are the unique values of column five of iris. The short names are either ‘s’, ‘vers’ or ‘virg’. Use the column names ‘long name’ and ‘short name’.

    3.  Merge/join the two data sets together to give iris a new column with information about short names. Do not overwrite iris. Rather, give the DataFrame a new name: iris_with_short_names. Remove any columns with duplicate information.

    4.  Change the first four column names of iris_with_short_names to s_len, s_wid, p_len, and p_wid. Use Matplotlib to create a figure with 4 subplots arranged into a 2 × 2 grid. On each subplot, plot a histogram of these four columns. Make sure to use x-axis labels so viewers can tell which column is being plotted in each subplot.

    5.  Let's go back to iris. Change that to long format. Store it as a DataFrame called long_iris. Make the column names row, variable and value, in that order. Last, make sure it is sorted (simultaneously/once) by row and then variable.

# 13Visualization

DOI: [10.1201/9781003263241-13](https://doi.org/10.1201/9781003263241-13)

I describe a few plotting paradigms in R and Python below. Note that these descriptions are brief. More details could easily turn any of these subsections into an entire textbook.

## 13.1 Base R Plotting

R comes with some built-in plotting functions such as plot(), hist() and boxplot(). Many of these reside in package:graphics, which comes pre-loaded into the search path. plot() on the other hand, is higher up the search path in package:base—it is a generic method whose methods can reside in many places (e.g. in package:graphics or some place else).

Base plotting will usually cover most of your needs, so that is what we spend the most time learning about. However, there are a large number of third-party libraries for plotting that you might consider looking into if you want to use a certain aesthetic, or if you want plotting functionality that is specialized for certain cases (e.g. geospatial plots).

Recall our Albemarle Real Estate data set [(Albemarle County Geographic Data Services Office, 2021)](#refbib.xhtml_refbib8) [(Ford, 2016)](#refbib.xhtml_refbib22).

![](images/comp13_1.jpg)

If we wanted to get a general idea of how expensive homes were in Albemarle County, we could use a histogram. This helps us visualize a univariate numerical variable/column. The (natural) logarithm of home prices is plotted as a histogram in [Figure 13.1](#chapter13.xhtml_fig13_1).

![](images/comp13_2.jpg)![A histogram plots the natural logarithm of home prices in Albemarle County.](images/fig13_1.jpg) <details id="kfig13_1"><summary>Long Description for Figure 13.1</summary> 

The horizontal axis measures the natural logarithm of home prices and ranges from 10 to 16\. The vertical axis measures the frequency and ranges from 0 to 12000\. Ten adjoining bars of uniform width of 0.5 units are drawn from 10.5 to 15.5\. The approximate heights of the successive bars are as follows: 100, 800, 1800, 6200, 11500, 7000, 2300, 800, and 300.</details> 

[Figure 13.1:](#chapter13.xhtml_b13fig13_1) A simple histogram.

I specified the xlab= and main= arguments, but there are many more that could be tweaked. Make sure to skim the options in the documentation (?hist).

plot() is useful for plotting *two* univariate numerical variables. This can be done in time series plots (variable versus time) and scatter plots (one variable versus another). For an example of two scatter plots, see [Figure 13.2](#chapter13.xhtml_fig13_2).

![](images/comp13_3.jpg)![](images/comp13_4.jpg)![Two scatterplots depict the total value and lot size, and the logarithmic total value and logarithmic lot size.](images/fig13_2.jpg) <details id="kfig13_2"><summary>Long Description for Figure 13.2</summary> 

The first scatterplot has the horizontal axis measuring total value in dollars, with the values 0 e plus 0 0, 4 e plus 0 6, and 8 e plus 0 6\. The vertical axis measures lot size and ranges from 0 to 800 square feet in increments of 200 square feet. A cluster of data points is plotted in a triangular pattern between 0 e plus 0 0 and 6 e plus 0 6 of the total value and between 0 to 200 square feet of lot size. Several data points are distributed randomly between 400 and 800 square feet of lot size and between 0 e plus 0 0 and 8 e plus 0 6\. Diagonal lines connect the data points with the origin. The second scatterplot shows the horizontal axis measuring the logarithmic total ranging from 10 to 16\. The vertical axis measuring logarithmic lot size ranges from negative 4 to 6\. A horizontal line is drawn at 1.4\. A cluster of data points is plotted between 11 and 15 on the horizontal axis, and between negative 4 and 6 on the vertical axis. Several data points surround the cluster. All data are estimated.</details> 

[Figure 13.2:](#chapter13.xhtml_b13fig13_2) Some scatterplots.

I use some of the many arguments available (type ?plot). xlab= and ylab= specify the x- and y-axis labels, respectively. col= is short for “color.” pch= is short for “point character.” Changing this will change the symbol shapes used for each point. type= is more general than that, but it is related. I typically use it to specify whether or not I want the points connected with lines.

I use a couple other functions in the above code. abline() is used to superimpose lines over the top of a plot. They can be horizontal, vertical, or you can specify them in slope-intercept form, or by providing a linear model object. I also used par() to set a graphical parameter. The graphical parameter par()$mfrow sets the layout of a multiple plot visualization. I then set it back to the standard 1 × 1 layout afterwards.

## 13.2 Plotting with ggplot2

ggplot2[¹](#chapter13.xhtml_fn13_1) is a popular third-party visualization package for R. There are also libraries in Python (e.g. plotnine[²](#chapter13.xhtml_fn13_2)) that have a similar look and feel. This subsection provides a short tutorial on how to use ggplot2 in R, and it is primarily based off of the material provided in [(Wickham, 2016)](#refbib.xhtml_refbib50). Other excellent descriptions of ggplot2 are [(Kabacoff, 2015)](#refbib.xhtml_refbib32) and [(Chang, 2013)](#refbib.xhtml_refbib15).

ggplot2 code looks a lot different than the code in the above section[³](#chapter13.xhtml_fn13_3). There, we would write a series of function calls, and each would change some state in the current figure. Here, we call different ggplot2 functions that create S3 objects with special behavior (more information about S3 objects in [subsection 14.2.2](#chapter14.xhtml_sec14_2_2)), and then we “add” (i.e. we use the + operator) them together.

This new design is not to encourage you to think about S3 object-oriented systems. Rather, it is to get you thinking about making visualizations using the “grammar of graphics” [(Wilkinson, 2005)](#refbib.xhtml_refbib52). ggplot2 makes use of its own specialized vocabulary that is taken from this book. As we get started, I will try to introduce some of this vocabulary slowly.

The core function in this library is the ggplot() function[⁴](#chapter13.xhtml_fn13_4). This function initializes figures; it is the function that will take in information about *which* data set you want to plot, and *how* you want to plot it. The raw data is provided in the first argument. The second argument, mapping=, is more confusing. The argument should be constructed with the aes() function. In the parlance of ggplot2, aes() constructs an **aesthetic mapping**. Think of the “aesthetic mapping” as stored information that can be used later on—it “maps” data to visual properties of a figure.

Consider this first example by typing the following into your own console.

![](images/comp13_5.jpg)

You'll notice a few things about the code and the result produced:

1.  No geometric shapes show up!

2.  A Cartesian coordinate system is displayed, and the x-axis and y-axis were created based on aesthetic mapping provided (confirm this by typing summary(mpg$displ) and summary(mpg$hwy)).

3.  The axis labels are taken from the column names provided to aes().

To display geometric shapes (aka *geoms* in the parlance of ggplot2), we need to add **layers[⁵](#chapter13.xhtml_fn13_5)** to the figure. “Layers” is quite a broad term—it does not only apply to geometric objects. In fact, in ggplot2, a layer can be pretty much anything: raw data, summarized data, transformed data, annotations, etc. However, the functions that add geometric object layers usually start with the prefix geom_. In RStudio, after loading ggplot2, type geom_, and then press < Tab > (autocomplete) to see some of the options.

Consider the function geom_point()[⁶](#chapter13.xhtml_fn13_6). It too returns an S3 instance that has specialized behavior. In the parlance of ggplot2, it adds a scatterplot[⁷](#chapter13.xhtml_fn13_7) layer to the figure. The result of the following code is displayed in [Figure 13.3](#chapter13.xhtml_fig13_3).

![](images/comp13_6.jpg)![A scatterplot depicts the negative relationship between the display and the highway.](images/fig13_3.jpg) <details id="kfig13_3"><summary>Long Description for Figure 13.3</summary> 

The horizontal axis represents d i s p l and ranges from 2 to 7 in increments of 1 unit. The vertical axis represents h w y and ranges from 0 to 40\. The data points follow a decreasing linear trend for displays 1.5 to 6\. The highway ranges of a few displays are as follows: For display 1.5, the dots range between 25 and 37 on the highway. For display 2, the dots range between 25 to 30 on the highway. For display 2.5, the dots range between 20.5 and 30.5 on the highway. For display 4, the dots range between 15 and 26\. The same pattern then continues until display 5.5 for which dots range between 15.5 and 20 on the highway. All data are estimated.</details> 

[Figure 13.3:](#chapter13.xhtml_b13fig13_3) A second scatterplot.

Notice that we did not need to provide any arguments to geom_point()—the aesthetic mappings were used by the new layer.

There are *many* types of layers that you can add, and you are not limited to any number of them in a given plot. For example, if we wanted to add a title, we could use the ggtitle() function to add a title layer. Unlike geom_point(), this function will need to take an argument because the desired title is not stored as an aesthetic mapping. Try running the following code on your own machine.

![](images/comp13_7.jpg)

Additionally, notice that the same layer will behave much differently if we change the aesthetic mapping. The result after adding a ‘color=’ aesthetic is displayed in [Figure 13.4](#chapter13.xhtml_fig13_4).

![](images/comp13_8.jpg)![A scatterplot depicts the negative relationship between the display and the highway after adding colors.](images/fig13_4.jpg) <details id="kfig13_4"><summary>Long Description for Figure 13.4</summary> 

The legends are given for each of the fifteen car manufacturers. Each color represents each auto manufacturer; red denotes Audi, orange denotes Chevrolet, blue denotes Nissan, green denotes Hyundai, pink denotes Volkswagen, etcetera. The graph has the same set of dots plotted for the relationship between the display and the highway. The data points are plotted in a decreasing linear trend. For display 1.5, the dots range between 25 and 37 on the highway. For display 2, the dots range between 25 to 30 on the highway. For display 2.5, the dots range between 20.5 and 30.5 on the highway. Multicolored dots are plotted throughout the dots in the same pattern. All data are estimated.</details> 

[Figure 13.4:](#chapter13.xhtml_b13fig13_4) Adding some color.

If we want tighter control on the aesthetic mapping, we can use **scales[⁸](#chapter13.xhtml_fn13_8)**. Syntactically, these are things we “add” (+) to the figure, just like layers. However, these scales are constructed with a different set of functions, many of which start with the prefix scale_. We can change attributes of the axes like this (see [Figure 13.5](#chapter13.xhtml_fig13_5)).

![](images/comp13_9.jpg)![A scatterplot depicts the positive relationship between the display and the highway after changing scales.](images/fig13_5.jpg) <details id="kfig13_5"><summary>Long Description for Figure 13.5</summary> 

The horizontal axis represents display and ranges from 1.5 to 6\. The vertical axis represents h w y and ranges from 40 to 20 from bottom to top. The data points are plotted in an increasing linear trend. The highway ranges for some of the displays are as follows. For display 1.5, the highway ranges from 35 to 25\. For display 2, the highway ranges from 31 to 26\. For display 2.5, the highway ranges from 31 to 24\. For display 4, the highway ranges from 28 to 21\. The data points of increasing trend range between 15 and 35 on the highway. All data are estimated.</details> 

[Figure 13.5:](#chapter13.xhtml_b13fig13_5) Changing scales.

We can also change plot colors with scale layers. Let's add an aesthetic called fill= so we can use colors to denote the value of a numerical (not categorical) column. This data set doesn't have any more unused numerical columns, so let's create a new one called score. We also use a new geom layer from a function called geom_tile() (see [Figure 13.6](#chapter13.xhtml_fig13_6)).

![](images/comp13_10.jpg)![A scatterplot shows the negative relationship between the display and the highway, after changing the fill.](images/fig13_6.jpg)

[Figure 13.6:](#chapter13.xhtml_b13fig13_6) Changing the fill.

If we didn't like these colors, we could change them with a scale layer. Personally, I like this one (see [Figure 13.7](#chapter13.xhtml_fig13_7)).

![](images/comp13_11.jpg)![A scatterplot shows the negative relationship between display and highway, after changing the fill again with multicolor tile layers.](images/fig13_7.jpg) <details id="kfig13_7"><summary>Long Description for Figure 13.7</summary> 

A legend is provided for the fill type score, which ranges from 0.006 to 0.001\. The low score of 0.001 is represented with dark blue and the high score of 0.006 is represented with yellow. The horizontal axis represents display and ranges from 1.5 to 7\. The vertical axis represents the highway and ranges from 10 to 45\. The rectangular tiles are plotted in a decreasing linear trend from 40 to 15 units of the highway as the display increases from 1.5 to 6\. The tiles of data above 25 units of the highway are shown in blue while below 25 units of the highway are green and yellow. All data are estimated.</details> 

[Figure 13.7:](#chapter13.xhtml_b13fig13_7) Changing the fill again.

There are many to choose from, though. Try to run the following code on your own to see what it produces.

![](images/comp13_12.jpg)

## 13.3 Plotting with Matplotlib

Matplotlib [(Hunter, 2007)](#refbib.xhtml_refbib29) is a third-party visualization library in Python. It is the oldest and most heavily-used, so it is the best way to start making graphics in Python, in my humble opinion. It also comes installed with Anaconda.

This short introduction borrows heavily from the myriad of tutorials[⁹](#chapter13.xhtml_fn13_9) on Matplotlib's website. I will start off making a simple plot, and commenting on each line of code. If you're interested in learning more, [(VanderPlas, 2016)](#refbib.xhtml_refbib46) and [(McKinney, 2017)](#refbib.xhtml_refbib40) are also terrific resources.

![](images/comp13_13.jpg)

[Figure 13.8](#chapter13.xhtml_fig13_8) displays a histogram generated from the above code. In the first line, we import the pyplot submodule of matplotlib. We rename it to plt, which is short, and will save us some typing. Calling it plt follows the most popular naming convention.

![A histogram plots the pyplot style figure in Matplotlib software.](images/fig13_8.jpg) <details id="kfig13_8"><summary>Long Description for Figure 13.8</summary> 

The horizontal axis ranges from negative 3 to 4 in increments of 1 unit. The vertical axis ranges from 0 to 300 in increments of 50 units. Eight adjoining bars of uniform width are drawn from negative 3 to 2.5. The approximate heights of the successive bars from left to right are 10, 30, 100, 225, 280, 225, 80, and 20.</details> 

[Figure 13.8:](#chapter13.xhtml_b13fig13_8) Another simple histogram.

Second, we import Numpy in the same way we always have. Matplotlib is written to work with Numpy arrays. If you want to plot some data, and it isn't in a Numpy array, you should convert it first.

Third, we call the subplots() function, and use *sequence unpacking* to unpack the returned container into individual objects without storing the overall container. “Subplots” sounds like it will make many different plots all on one figure, but if you look at the documentation[^(10)](#chapter13.xhtml_fn13_10) the number of rows and columns defaults to one and one, respectively.

plt.subplots() returns a tuple[^(11)](#chapter13.xhtml_fn13_11) [^(12)](#chapter13.xhtml_fn13_12) of two things: a Figure object, and one or more Axes object(s). These two classes will require some explanation.

1.  A Figure object[^(13)](#chapter13.xhtml_fn13_13) is the overall visualization object you're making. It holds onto all of the plot elements. If you want to save all of your progress (e.g. with fig.savefig(‘my_picture.png’)), you're saving the overall Figure object.

2.  One or more Axes objects[^(14)](#chapter13.xhtml_fn13_14) are contained in a Figure object. Each is “what you think of as ‘a plot’[^(15)](#chapter13.xhtml_fn13_15).” They hold onto two Axis objects (in the case of 2-dimensional plots) or three (in the case of 3-dimensional arguments). We are usually calling the methods of these objects to effect changes on a plot.

In line four, we call the hist() method[^(16)](#chapter13.xhtml_fn13_16) of the Axes object called ax. We assign the output of .hist() to a variable _. This is done to suppress the printing of the method's output, and because this variable name is a Python convention that signals the object is temporary and will not be used later in the program. There are many more plots available than plain histograms. Each one has its own method, and you can peruse the options in the documentation[^(17)](#chapter13.xhtml_fn13_17).

If you want to make figures that are more elaborate, just keep calling different methods of ax. If you want to fit more subplots to the same figure, add more Axes objects. Here is an example using some code from one of the official Matplotlib tutorials[^(18)](#chapter13.xhtml_fn13_18). The plot generated from the code is displayed in [Figure 13.9](#chapter13.xhtml_fig13_9).

![](images/comp13_14.jpg)![Two side by side line graphs plot the linear, quadratic, cubic, and sine wave in matplotlib software.](images/fig13_9.jpg) <details id="kfig13_9"><summary>Long Description for Figure 13.9</summary> 

The first graph titled Simple Plot. The horizontal axis represents x labels and has values ranging from 0 to 6\. The vertical axis represents the y label, with values ranging from 0 to 250\. A linear curve is a horizontal line at the vertical axis value of 0\. The quadratic curve begins at (0, 0) and increases to (6, 40). The cubic curve begins at (0, 0) and increases to (6, 250). The second graph has the x axis ranging from 0 to 6 and the y axis ranging from negative 1.00 to 1.00\. The sine wave begins at (0, 0.0), peaks at (2, 1.00), inflects at (3, negative 0.25), reaches a low point at (4.5, negative 1.00), and again increases to (6, 0.0). All data are estimated.</details> 

[Figure 13.9:](#chapter13.xhtml_b13fig13_9) Side-by-side line plots in matplotlib.

## 13.4 Plotting with Pandas

Pandas provides several DataFrame and Series methods that perform plotting. These methods are mostly just wrapper functions around Matplotlib code. They are written for convenience, so generally speaking, plotting can be done more quickly with Pandas compared to Matplotlib. Here I describe a few options that are available, and the documentation[^(19)](#chapter13.xhtml_fn13_19) provides many more details for the curious reader.

The .plot()[^(20)](#chapter13.xhtml_fn13_20) method is very all-encompassing because it allows you to choose between many different plot types: a line plot, horizontal and vertical bar plots, histograms, boxplots, density plots, area plots, pie charts, scatterplots and hexbin plots. If you only want to remember one function name for plotting in Pandas, this is it.

If you already have Pandas imported, you can make good-looking plots in just one line of code. The default plot type for .plot() is a line plot, so there tends to be less typing if you're working with time series data.

![](images/comp13_15.jpg)

Choosing among nondefault plot types can be done in a variety of ways. You can either use the .plot accessor data member of a DataFrame, or you can pass in different strings to .plot()'s kind= parameter. Third, some plot types (e.g. boxplots and histograms) have their own dedicated methods.

![](images/comp13_16.jpg)

There are also several freestanding plotting functions[^(21)](#chapter13.xhtml_fn13_21) (not methods) that take in DataFrames and Series objects. Each of these functions is typically imported individually from the pandas.plotting submodule.

The following code is an example of creating a “lag plot,” which is simply a scatterplot between a time series' lagged and nonlagged values. The primary benefit of this function over .plot() is that this function does not require you to construct an additional column of lagged values, and it comes up with good default axis labels.

![](images/comp13_17.jpg)

## 13.5 Exercises

### 13.5.1 R Questions

1.  The density of a particular bivariate Gaussian distribution is

    $$\begin{array}{r} {f(x,y) = \frac{1}{2\pi}\exp\left\lbrack {- \frac{x^{2} + y^{2}}{2}} \right\rbrack.} \end{array}$$(1)

    The random elements *X* and *Y*, in this particular case, are independent, each have unit variance, and zero mean. In this case, the marginal for *X* is a mean 0, unit variance normal distribution:

    $$\begin{array}{r} {g(x) = \frac{1}{\sqrt{2\pi}}\exp\left\lbrack {- \frac{x^{2}}{2}} \right\rbrack.} \end{array}$$(2)

    1.  Generate two plots of the bivariate density. For one, use persp(). For the other, use contour().

    2.  Generate a third plot of the univariate density.

2.  Consider again the Militarized Interstate Disputes (v5.0) [(Palmer et al.,)](#refbib.xhtml_refbib42) data set from The Correlates of War Project[^(22)](#chapter13.xhtml_fn13_22). A description of this data was given in the previous chapter. Feel free to re-use the code you used in the related exercise.

    1.  Use a scatterplot to display the relationship between the maximum duration and the end year. Plot each country as a different color.

### 13.5.2 Python Questions

1.  Reproduce [Figure 15.1](#chapter15.xhtml_fig15_1)) in [Section 15.2.1.1](#chapter15.xhtml_sec15_2_1_1) that displays the simple “spline” function. Feel free to use any of the visible code in the text.

2.  The “4 Cs of diamonds”—or the four most important factors that explain a diamond's price—are cut, color, clarity and carat. How does the price of diamonds vary as these three factors vary?

    *   Consider the data set diamonds.csv from [(Wickham, 2016)](#refbib.xhtml_refbib50) and plot the price against carat.

    *   Visualize the other categorical factors simultaneously. Determine the most elegant way of visualizing all four factors at once and create a plot that does that. Determine the worst way to visualize all factors at once, and create that plot as well.

# Part IIIProgramming Styles

# 14An Introduction to Object-Oriented Programming

DOI: [10.1201/9781003263241-14](https://doi.org/10.1201/9781003263241-14)

**Object-Oriented Programming (OOP)** is a way of thinking about how to organize programs. This way of thinking focuses on objects. In the next chapter, we focus on organizing programs by functions, but for now we stick to objects. We already know about objects from the last chapter, so what's new here?

The difference is that we're creating our own *types* now. In the last chapter we learned about built-in types: floating point numbers, lists, arrays, functions, etc. Now we will discuss broadly how one can create his own types in both R and Python. These user-defined types can be used as cookie cutters. Once we have the cookie cutter, we can make as many cookies as we want!

We will not go into this too deeply, but it is important to know how how code works so that we can use it more effectively. For instance, in Python, we frequently write code like my_data_frame.doSomething(). The material in this chapter will go a long way to describe how we can make our own types with custom behavior.

_________________________________________

Here are a few abstract concepts that will help thinking about OOP. They are not mutually exclusive, and they aren't unique to OOP, but understanding these words will help you understand the purpose of OOP. Later on, when we start looking at code examples, I will alert you to when these concepts are coming into play.

*   **Composition** refers to the idea when one type of object *contains* an object of another type. For example, a linear model object could hold on to estimated regression coefficients, residuals, etc.

*   **Inheritance** takes place when an object can be considered to be of another type(s). For example, an analysis of variance linear regression model might be a special case of a general linear model.

*   **Polymorphism** is the idea that the programmer can use the same code on objects of different types. For example, built-in functions in both R and Python can work on arguments of a wide variety of different types.

*   **Encapsulation** is another word for complexity hiding. Do you have to understand every line of code in a package you're using? No, because a lot of details are purposefully hidden from you.

*   **Modularity** is an idea related to encapsulation—it means splitting something into independent pieces. How you split code into different files, different functions, different classes—all of that has to do with modularity. It promotes encapsulation, and it allows you to think about only a few lines of code at a time.

*   The **interface**, between you and the code you're using, describes *what* can happen, but not *how* it happens. In other words, it describes some functionality so that you can decide whether you want to use it, but there are not enough details for you to make it work yourself. For example, all you have to do to be able to estimate a complicated statistical model is to look up some documentation.[¹](#chapter14.xhtml_fn14_1) In other words, you only need to be familiar with the interface, not the implementation.

*   The **implementation** of some code you're using describes *how* it works in detail. If you are a package author, you can change your code's implementation “behind the scenes” and ideally, your end-users would never notice.

## 14.1 OOP in Python

### 14.1.1 Overview

In Python, classes[²](#chapter14.xhtml_fn14_2) are user-defined types. When you define your own class, you describe what kind of information it holds onto, and how it behaves.

To define your own type, use the class keyword[³](#chapter14.xhtml_fn14_3). Objects created with a user-defined class are sometimes called **instances**. They behave according to the rules written in the class definition—they always have data and/or functions bundled together in the same way, but these instances do not all have the same data.

To be more clear, classes may have the following two things in their definition.

*   **Attributes (aka data members)** are pieces of data “owned” by an instance created by the class.

*   **(Instance) methods** are functions “owned” by an instance created by the class. They can use and/or modify data belonging to the class.

### 14.1.2 A First Example

Here's a simple example. Say we are interested in calculating, from numerical data *x*[1], …, *x*[*n*], a sample mean:

$$\begin{array}{r} {{\overline{x}}_{n} = \frac{\sum\limits_{i = 1}^{n}x_{i}}{n}.} \end{array}$$(14.1)

In Python, we can usually calculate this one number very easily using np.average. However, this function requires that we pass into it all of the data at once. What if we don't have all the data at any given time? In other words, suppose that the data arrive intermittently. We might consider taking advantage of a recursive formula for the sample means.

$$\begin{array}{r} {{\overline{x}}_{n} = \frac{(n - 1){\overline{x}}_{n - 1} + x_{n}}{n}} \end{array}$$(14.2)

How would we program this in Python? A first option: we might create a variable my_running_ave, and after every data point arrives, we could

![](images/comp14_1.jpg)

There are a few problems with this. Every time we add a data point, the formula slightly changes. Every time we update the average, we have to write a different line of code. This opens up the possibility for more bugs, and it makes your code less likely to be used by other people and more difficult to understand. And if we were trying to code up something more complicated than a running average? That would make matters even worse.

A second option: write a class that holds onto the running average, and that has

1.  an update method that updates the running average every time a new data point is received, and

2.  a get_current_xbar method that gets the most up-to-date information for us.

Using our code would look like this:

![](images/comp14_2.jpg)

That's much better! Notice the *encapsulation*—while looking at this code we do not need to think about the mathematical formula that is used to process the data. We only need to type in the correct data being used. In other words, the *implementation* is separated from the *interface*. The interface in this case, is just the name of the class methods, and the arguments they expect. That's all we need to know about to use this code.

Classes (obviously) need to be defined before they are used, so here is the definition of our class.

![](images/comp14_3.jpg)

Here are the details of the class definition:

1.  Defining class methods looks exactly like defining functions! The primary difference is that the first argument must be self. If the definition of a method refers to self, then this allows the class instance to refer to its own (heretofore undefined) data attributes. Also, these method definitions are indented inside the definition of the class.

2.  This class owns two data attributes. One to represent the number of data points seen up to now (n), and another to represent the current running average (current_xbar).

3.  Referring to data members requires dot notation. self.n refers to the n belonging to any instance. This data attribute is free to vary between all the objects instantiated by this class.

4.  The _ _ init_ _ method performs the setup operations that are performed every time any object is instantiated.

5.  The update method provides the core functionality using the recursive formula displayed above.

6.  get_current_xbar simply returns the current average. In the case that this function is called before any data has been seen, it returns None.

A few things you might find interesting:

1.  Computationally, there is never any requirement that we must hold *all* of the data points in memory. Our data set could be infinitely large, and our class will hold onto only one floating point number, and one integer.

2.  This example is generalizable to other statistical methods. In a mathematical statistics course, you will learn about a large class of models having *sufficient statistics*. Most sufficient statistics have recursive formulas like the one above. Second, many algorithms in *time series analysis* have recursive formulas and are often needed to analyze large streams of data. They can all be wrapped into a class in a way that is similar to the above example.

### 14.1.3 Adding Inheritance

How can we use inheritance in statistical programming? A primary benefit of inheritance is code re-use, so one example of inheritance is writing a generic algorithm as a base class, and a specific algorithm as a class that inherits from the base class. For example, we could re-use the code in the RunningMean class in a variety of other classes.

Let's make some assumptions about a *parametric model* that is generating our data. Suppose I assume that the data points *x*[1], …, *x*[*n*] are a “random sample”[⁴](#chapter14.xhtml_fn14_4) from a normal distribution with mean *μ* and variance *σ*² = 1. *μ* is assumed to be unknown (this is, after all, and interval for *μ*), and *σ*² is assumed to be known, for simplicity.

A 95% confidence interval for the true unknown population mean *μ* is

$$\begin{array}{r} {\left( {\overline{x} - 1.96\sqrt{\frac{\sigma^{2}}{n}},\overline{x} + 1.96\sqrt{\frac{\sigma^{2}}{n}}} \right).} \end{array}$$(14.3)

The width of the interval shrinks as we get more data (as *n* → ∞). We can write another class that, not only calculates the center of this interval, $\overline{x}$, but also returns the interval endpoints.

If we wrote another class from scratch, then we would need to rewrite a lot of the code that we already have in the definition of RunningMean. Instead, we'll use the idea of *inheritance[⁵](#chapter14.xhtml_fn14_5)*.

![](images/comp14_4.jpg)

The parentheses in the first line of the class definition signal that this new class definition is inheriting from RunningMean. Inside the definition of this new class, when I refer to self.current_xbar Python knows what I'm referring to because it is defined in the base class. Last, I am using super() to access the base class's methods, such as _ _ init_ _.

![](images/comp14_5.jpg)

This example also demonstrates **polymorphism.** Polymorphism comes from the Greek for “many forms.” “Forms” means “type” or “class” in this case. If the same code (usually a function or method) works on objects of different types, that's polymorphic. Here, the update method worked on an object of class RunningCI, as well as an object of RunningMean.

Why is this useful? Consider this example.

![](images/comp14_6.jpg)

Inside the inner for loop, there is no need for include conditional logic that tests for what kind of type each thing is. We can iterate through time more succinctly.

![](images/comp14_7.jpg)

If, in the future, you add a new class called class7, then you need to change this inner for loop, as well as provide new code for the class.

### 14.1.4 Adding in Composition

*Composition* also enables code re-use. Inheritance ensures an “is a” relationship between base and derived classes, and composition promotes a “has a” relationship. Sometimes it can be tricky to decide which technique to use, especially when it comes to statistical programming.

Regarding the example above, you might argue that a confidence interval isn't a particular type of a sample mean. Rather, it only *has a* sample mean. If you believe this, then you might opt for a composition based model instead. With composition, the derived class (the confidence interval class) will be decoupled from the base class (the sample mean class). This decoupling will have a few implications. In general, composition is more flexible, but can lead to longer, uglier code.

1.  You will lose polymorphism.

2.  Your code might become less re-usable.

    *   You have to write any derive class methods you want because you don't inherit any from the base class. For example, you won't automatically get the .update() or the .get_current_xbar() method for free. This can be tedious if there are a lot of methods you want both classes to have that should work the same exact way for both classes. If there are, you would have to re-write a bunch of method definitions.

    *   On the other hand, this could be good if you have methods that behave completely differently. Each method you write can have totally different behavior in the derived class, even if the method names are the same in both classes. For instance, .update() could mean something totally different in these two classes. Also, in the derive class, you can still call the base class's .update() method.

3.  Many-to-one relationships are easier. It's generally easier to “own” many base class instances rather than inherit from many base classes at once. This is especially true if this is the only book on programming you plan on reading—I completely avoid the topic of multiple inheritance!

Here is an example implementation of a confidence interval using composition. Notice that this class “owns” a RunningMean instance called self.mean. This is contrast with *inheriting* from the RunningMean class.

![](images/comp14_8.jpg)

## 14.2 OOP in R

R, unlike Python, has many different kinds of classes. In R, there is not only one way to make a class. There are many! I will discuss

*   S3 classes,

*   S4 classes,

*   Reference classes, and

*   R6 classes.

If you like how Python does OOP, you will like reference classes and R6 classes, while S3 and S4 classes will feel strange to you.

It's best to learn about them chronologically, in my opinion. S3 classes came first, S4 classes sought to improve upon those. Reference classes rely on S4 classes, and R6 classes are an improved version of Reference classes [(Wickham, 2014)](#refbib.xhtml_refbib49).

### 14.2.1 S3 Objects: The Big Picture

With S3 (and S4) objects, calling a method print() will not look like this.

![](images/comp14_9.jpg)

Instead, it will look like this:

![](images/comp14_10.jpg)

The primary goal of S3 is *polymorphism* [(Grolemund, 2014)](#refbib.xhtml_refbib24). We want functions like print(), summary() and plot() to behave differently when objects of a different type are passed in to them. Printing a linear model should look a lot different than printing a data frame, right? So we can write code like the following, we only have to remember fewer functions as an end-user, and the “right” thing will always happen. If you're writing a package, it's also nice for your users that they're able to use the regular functions that they're familiar with. For instance, I allow users of my package cPseudoMaRg[⁶](#chapter14.xhtml_fn14_6) [(Brown, 2021)](#refbib.xhtml_refbib13) to call print() on objects of type cpmResults. In [Section 13.2](#chapter13.xhtml_sec13_2), ggplot2 instances, which are much more complicated than plain numericvectors, are +ed together.

![](images/comp14_11.jpg)

This works because these “high-level” functions (such as print()), will look at its input and choose the most appropriate function to call, based on what kind of type the input has. print() is the high-level function. When you run some of the above code, it might not be obvious which specific function print() chooses for each input. You can't see that happening, yet.

Last, recall that this discussion only applies to S3 objects. Not all objects are S3 objects, though. To find out if an object x is an S3 object, use is.object(x).

### 14.2.2 Using S3 Objects

Using S3 objects is so easy that you probably don't even know that you're actually using them. You can just try to call functions on objects, look at the output, and if you're happy with it, you're good. However, if you've ever asked yourself: “why does print() (or another function) do different things all the time?” then this section will be useful to you.

print() is a **generic function[⁷](#chapter14.xhtml_fn14_7)** which is a function that looks at the type of its first argument, and then calls another, more specialized function depending on what type that argument is. Not all functions in R are generic, but some are. In addition to print(), summary() and plot() are the most ubiquitous generic functions. Generic functions are an *interface*, because the user does not need to concern himself with the details going on behind the scenes.

In R, a **method** is a specialized function that gets chosen by the generic function for a particular type of input. The method is the *implementation*. When the generic function chooses a particular method, this is called **method dispatch**.

If you look at the definition of a generic function, let's take plot() for instance, it has a single line that calls UseMethod().

![](images/comp14_12.jpg)![](images/comp14_13.jpg)

UseMethod() performs method dispatch. Which methods can be dispatched to? To see that, use the methods() function.

![](images/comp14_14.jpg)![](images/comp14_15.jpg)

All of these S3 class methods share the same naming convention. Their name has the generic function's name as a prefix, then a dot (.), then the name of the class that they are specifically written to be used with.

Method dispatch works by looking at the class attribute of an S3 object argument. An object in R may or may not have a set of **attributes[⁸](#chapter14.xhtml_fn14_8)**, which are a collection of name/value pairs that give a particular object extra functionality. Regular vectors in R don't have attributes (e.g. try running attributes(1:3)), but objects that are “embellished” versions of a vector might (e.g. run attributes(factor(1:3))). Attributes in R are similar to attributes in Python, but they are usually only used as “tags” to elicit some sort of behavior when the object is passed into a function.

Also, these methods are not *encapsulated* inside a class definition like they are in Python, either. They just look like loose functions—the method definition for a particular class is not defined inside the class. These class methods can be defined just as ordinary functions, out on their own, in whatever file you think is appropriate to define functions in.

As an example, let's try to plot() some specific objects.

![](images/comp14_16.jpg)![A ten by ten matrix of scatterplot has the elements of the main diagonal labeled X 1 through X 10\. The plotted data points in each panel are similar. The data points in each panel show null distribution.](images/fig14_1.jpg)

[Figure 14.1:](#chapter14.xhtml_b14fig14_1) A scatterplot matrix.

Because aDF has its class set to data.frame, this causes plot() to try to find a plot.data.frame() method. If this method was not found, R would attempt to find/use a plot.default() method. If no default method existed, an error would be thrown. In this case, plot() produces a matrix of scatterplots (see [Figure 14.1](#chapter14.xhtml_fig14_1)).

As another example, we can play around with objects created with the ecdf() function. This function computes an *empirical cumulative distribution function*, which takes a real number as an input, and outputs the proportion of observations that are less than or equal to that input[⁹](#chapter14.xhtml_fn14_9) (see [Figure 14.2](#chapter14.xhtml_fig14_2)).

![](images/comp14_17.jpg)![A graph depicts the empirical cumulative distribution with real numbers as input and the proportion of observations as output.](images/fig14_2.jpg) <details id="kfig14_2"><summary>Long Description for Figure 14.2</summary> 

The horizontal axis represents x, with values ranging from negative 3 to 2\. The vertical axis represents F n of x, with values ranging from 0 to 1 in increments of 0.2\. The function, e c d f, open parenthesis, r norm, open parenthesis 100 close parenthesis, close parenthesis is plotted. The plotted data points almost follow a sigmoid trend, beginning with (negative 2.5, 0.0), passing through (0, 0.5), and ending with (2, 1.0). All data are estimated.</details> 

[Figure 14.2:](#chapter14.xhtml_b14fig14_2) Plotting an empirical cumulative distribution function.

This is how *inheritance* works in S3\. The ecdf class inherits from the stepfun class, which in turn inherits from the function class. When you call plot(myECDF), ultimately plot.ecdf() is used on this object. However, if plot.ecdf() did not exist, plot.stepfun() would be tried. S3 inheritance in R is much simpler than Python's inheritance!

### 14.2.3 Creating S3 Objects

Creating an S3 object is very easy, and is a nice way to spruce up some bundled up object that you're returning from a function, say. All you have to do is tag an object by changing its class attribute. Just assign a character vector to it!

Here is an example of creating an object of CoolClass.

![](images/comp14_18.jpg)

myThing is now an instance of CoolClass, even though I never defined what a CoolClass was ahead of time! If you're used to Python, this should seem very strange. Compared to Python, this approach is very flexible, but also, kind of dangerous, because you can change the classes of existing objects. You shouldn't do that, but you could if you wanted to.

After you start creating your own S3 objects, you can write your own methods associated with these objects. That way, when a user of your code uses typical generic functions, such as summary(), on your S3 object, you can control what interesting things will happen to the user of your package. Here's an example.

![](images/comp14_19.jpg)

The summary() method I wrote for this class is the following.

![](images/comp14_20.jpg)

When writing this, I kept the signature the same as summary()'s.

### 14.2.4 S4 Objects: The Big Picture

S4 was developed after S3\. If you look at your search path (type search()), you will see package:methods. That's where all the code you need to do S4 is. Here are the similarities and differences between S3 and S4.

*   They both use generic functions and methods work in the same way.

*   Unlike in S3, S4 classes allow you to use multiple dispatch, which means the generic function can dispatch on multiple arguments, instead of just the first argument.

*   S4 class definitions are strict—they aren't just name tags like in S3.

*   S4 inheritance feels more like Python's. You can think of a base class object living inside a child class object.

*   S4 classes can have default data members via prototypes.

Much more information about S4 classes can be obtained by reading [Chapter 15](#chapter15.xhtml) in Hadley Wickham's book.[^(10)](#chapter14.xhtml_fn14_10)

### 14.2.5 Using S4 Objects

One CRAN package that uses S4 is the Matrix package.[^(11)](#chapter14.xhtml_fn14_11) Here is a short and simple code example.

![](images/comp14_21.jpg)

Inside an S4 object, data members are called **slots**, and they are accessed with the @ operator (instead of the $ operator). Objects can be tested if they are S4 with the function isS4(). Otherwise, they look and feel just like S3 objects.

### 14.2.6 Creating S4 Objects

Here are the key takeaways:

*   create a new S4 class with setClass(),

*   create a new S4 object with new(),

*   S4 classes have a fixed amount of slots, a name, and a fixed inheritance structure.

Let's do an example that resembles the example we did in Python, where we defined a RunningMean class and a RunningCI class.

![](images/comp14_22.jpg)

Here, unlike in S3 class's, we actually have to define a class with setClass(). In the parlance of S4, slots= are a class' data members, and contains= signals that one class inherits from another (even though “contains” kind of sounds like it's suggesting *composition*).

New objects can be created with the new() function after this is accomplished.

![](images/comp14_23.jpg)

Next we want to define an update() generic function that will work on objects of both types. This is what gives us *polymorphism*. The generic update() will call specialized methods for objects of class RunningMean and RunningCI.

Recall that in the Python example, each class had its own update method. Here, we still have a specialized method for each class, but S4 methods don't have to be defined inside the class definition, as we can see below.

![](images/comp14_24.jpg)![](images/comp14_25.jpg)

Here's a demonstration of using these two classes that mirrors the example in [subsection 14.1.3](#chapter14.xhtml_sec14_1_3)

![](images/comp14_26.jpg)

This looks more *functional* (more information on functional programming is available in [Chapter 15](#chapter15.xhtml)) than the Python example because the update() function does not change an object with a side effect. Instead, it takes the old object, changes it, returns the new object, and uses assignment to overwrite the object. The benefit of this approach is that the assignment operator (< -) signals to us that something is changing. However, there is more data copying involved, so the program is presumably slower than it needs to be.

The big takeaway here is that S3 and S4 don't feel like Python's encapsulated OOP. If we wanted to write stateful programs, we might consider using Reference Classes, or R6 classes.

### 14.2.7 Reference Classes: The Big Picture

**Reference Classes[^(12)](#chapter14.xhtml_fn14_12)** are built on top of S4 classes, and were released in late 2010\. They feel very different from S3 and S4 classes, and they more closely resemble Python classes, because

1.  their method definitions are *encapsulated* inside class definitions like in Python, and

2.  the objects they construct are *mutable*.

So it will feel much more like Python's class system. Some might say using reference classes that will lead to code that is not very R-ish, but it can be useful for certain types of programs (e.g. long-running code, code that performs many/high-dimensional/complicated simulations, or code that circumvents storing large data set in your computer's memory all at once).

### 14.2.8 Creating Reference Classes

Creating reference classes is done with the function setRefClass. I create a class called RunningMean that produces the same behavior as that in the previous example.

![](images/comp14_27.jpg)

This tells us a few things. First, data members are called *fields* now. Second, changing class variables is done with the < < -. We can use it just as before.

![](images/comp14_28.jpg)

Compare how similar this code looks to the code in [14.1.2](#chapter14.xhtml_sec14_1_2)! Note the paucity of assignment operators, and plenty of side effects.

### 14.2.9 Creating R6 Classes

I quickly implement the above example as an R6 class. A more detailed introduction to R6 classes is provided in the vignette from the package authors.[^(13)](#chapter14.xhtml_fn14_13)

You'll notice the reappearance of the self keyword. R6 classes have a self keyword just like in Python. They are similar to reference classes, but there are a few differences:

1.  they have better performance than reference classes[^(14)](#chapter14.xhtml_fn14_14), and

2.  they don't make use of the < < - operator.

![](images/comp14_29.jpg)

## 14.3 Exercises

### 14.3.1 Python Questions

1.  If you are interested in estimating a linear regression model, there is a LinearRegression class[^(15)](#chapter14.xhtml_fn14_15) that you might consider using in the sklearn.linear_model submodule. In this lab, we will create something similar, but a little more simplified.

    A simple linear regression model will take in *n* independent variables *x*[1], …, *x*[*n*], and *n* dependent variables *y*[1], …, *y*[*n*], and try to describe their relationship with a function:

    $$\begin{array}{r} {y_{i} = \beta_{0} + \beta_{1}x_{i} + \epsilon_{i}.} \end{array}$$(14.4)

    The coefficients *β*[0] and *β*[1] are unknown, and so must be estimated with the data. Estimating the variance of the noise terms *ϵ*[*i*] may also be of interest, but we do not concern ourselves with that here.

    The formulas for the estimated slope (i.e. *β̂*[1]) and the estimated intercept (i.e. *β̂*[0]) are as follows:

    $$\begin{array}{r} {{\hat{\beta}}_{1} = \frac{{\sum\limits_{i = 1}^{n}{(x_{i} - \overline{x})}}(y_{i} - \overline{y)}}{\sum\limits_{j = 1}^{n}{(x_{j} - \overline{x})}^{2}}} \end{array}$$(14.5)

    $$\begin{array}{r} {{\hat{\beta}}_{0} = \overline{y} - {\hat{\beta}}_{1}\overline{x}.} \end{array}$$(14.6)

    Create a class that performs simple linear regression.

    *   Name it SimpleLinReg.

    *   Its ._ _init_ _() method should not take any additional parameters. It should set two data attributes/members est_intercept and est_slope, to np.nan.

    *   Give it a .fit() method that takes in two 1-dimensional Numpy arrays. The first should be the array of independent values, and the second should be the set of dependent values.

    *   .fit(x,y) should not return anything, but it should store two data attributes/members: est_intercept and est_slope. Every time .fit() is called, it will re-calculate the coefficient/parameter estimates.

    *   Give it a .get_coeffs() method. It should not make any changes to the data attributes/members of the class. It should simply return a Numpy array with the parameter estimates inside. Make the first element the estimated intercept, and the second element the estimated slope. If no such coefficients have been estimated at the time of its calling, it should return the same size array but with the initial np.nans inside.

    After you've finished writing your first class, you can bask in the glory and run the following test code:

    ![](images/comp14_30.jpg)
2.  Reconsider the above question that asked you to write a class called SimpleLinReg.

    *   Write a new class called LinearRegression2 that preserves all of the existing functionality of SimpleLinReg. Do this in a way that does not excessively copy and paste code from SimpleLinReg.

    *   Give your new class a method called .visualize() that takes no arguments and plots the most recent data, the data most recently provided to .fit(), in a scatterplot with the estimated regression line superimposed.

    *   Unfortunately, SimpleLinReg().fit(x,y).get_coeffs() will not return estimated regression coefficients. Give your new class this functionality. In other words, make LinearRegression2().fit(x,y).get_coeffs() spit out regression coefficients. Hint: the solution should only require one extra line of code, and it should involve the self keyword.

3.  Consider the following time series model [(West and Harrison, 1989)](#refbib.xhtml_refbib48)

    $$\begin{array}{r} {y_{t} = \beta_{t} + \epsilon_{t}\beta_{t} = \beta_{t - 1} + w_{t}\beta_{1} = w_{1}} \end{array}$$(14.7)

    Here *y*[*t*] is observed time series data, each *ϵ*[*t*] is measurement noise with variance *V* and each *w*[*t*] is also noise but with variance *W*. Think of *β*[*t*] as a time-varying regression coefficient.

    Imagine our data are arriving sequentially. The **Kalman Filter** [(Kalman, 1960)](#refbib.xhtml_refbib35) cite provides an “optimal” estimate of each *β*[*t*] given all of the information we have up to time *t*. What's better is that the algorithm is recursive. Future estimates of *β*[*t*] will be easy to calculate given our estimates of *β*[*t* − 1].

    Let's call the mean of *β*[*t* − 1] (given all the information up to time *t* − 1) *m*[*t* − 1], and the variance of *β*[*t* − 1] (given all the information up to time *t* − 1) *P*[*t* − 1]. Then the Kalman recursions for this particular model are

    $$\begin{array}{r} {M_{t} = M_{t - 1} + \left( \frac{P_{t - 1} + W}{P_{t - 1} + W + V} \right)(y_{t} - M_{t - 1})} \end{array}$$(14.8)

    $$\begin{array}{r} {P_{t} = \left( {1 - \frac{P_{t - 1} + W}{P_{t - 1} + W + V}} \right)(P_{t - 1} + W)} \end{array}$$(14.9)

    for *t* ≥ 1.

    *   Write a class called TVIKalman (TVI stands for time-varying intercept).

    *   Have TVIKalman take two floating points in to its ._ _init_ _() method in this order: V and W. These two numbers are positive, and are the variance parameters of the model. Store these two numbers. Also, store 0 and *W* + *V* as members/attributes called filter_mean and filter_variance, respectively.

    *   Give TVIKalman another method: .update(yt). This function should not return anything, but it should update the filtering distribution's mean and variance numbers, filter_mean and filter_variance, given a new data point.

    *   Give TVIKalman another method: .get_confidence_interval(). It should not take any arguments, and it should return a length two Numpy array. The ordered elements of that array should be *M*[*t*] plus and minus two standard deviations—a standard deviation at time *t* is $\sqrt{P_{t}}$.

    *   Create a DataFrame called results with the three columns called yt, lower, and upper. The last two columns should be a sequence of confidence intervals given to you by the method you wrote. The first column should contain the following data: [-1.7037539, -0.5966818, -0.7061919, -0.1226606, -0.5431923]. Plot all three columns in a single line plot. Initialize your Kalman Filter object with both V and W set equal to. 5.

### 14.3.2 R Questions

1.  Which of the following classes in R produce objects that are mutable? Select all that apply: S3, S4, reference classes, and R6.

2.  Which of the following classes in R produce objects that can have methods? Select all that apply: S3, S4, reference classes, and R6.

3.  Which of the following classes in R produce objects that can store data? Select all that apply: S3, S4, reference classes, and R6.

4.  Which of the following classes in R have encapsulated definitions? Select all that apply: S3, S4, reference classes, and R6.

5.  Which of the following classes in R have “slots”? Select all that apply: S3, S4, reference classes, and R6.

6.  Which of the following class systems in R is the newest? S3, S4, reference classes, or R6?

7.  Which of the following class systems in R is the oldest? S3, S4, reference classes, or R6?

8.  Which of the following classes in R requires you to library() in something? Select all that apply: S3, S4, reference classes, and R6.

9.  Suppose you have the following data set: *X*[1], …, *X*[*n*]. You assume it is a random sample from a Normal distribution with unknown mean and variance parameters, denoted by *μ* and *σ*², respectively. Consider testing the null hypothesis that *μ* = 0 at a significance level of *α*. To carry out this test, you calculate

    $$\begin{array}{r} {t = \frac{\overline{X}}{S/\sqrt{n}}} \end{array}$$(14.10)

    and you reject the null hypothesis if |*t*| > *t*[*n* − 1, *α*/2]. This is **Student's T-Test** [(Student, 1908)](#refbib.xhtml_refbib45). Here $S^{2} = {\sum\limits_{i}{(X_{i} - \overline{X})}^{2}}/(n - 1)$ is the sample variance, and *t*[*n* − 1, *α*/2] is the 1 − *α*/2 quantile of a t-distribution with *n* − 1 degrees of freedom.

    *   Write a function called doTTest() that performs the above hypothesis test. It should accept two parameters: dataVec (a vector of data) and significanceLevel (which is *α*). Have the second parameter default to .05.

    *   Have it return an S3 object created from a list. The class of this list should be "TwoSidedTTest". The elements in the list should be named decision and testStat. The decision object should be either "reject" or "fail to reject". The test stat should be equal to the calculation you made above for *t*.

    *   Create a summary method for this new class you created: TwoSidedTTest.

10.  Suppose you have a target density *p*(*x*) that you are only able to evaluate up to a normalizing constant. In other words, suppose that for some *c* > 0, *p*(*x*) = *f*(*x*)/*c*, and you are only able to evaluate *f*(⋅). Your goal is that you would like to be able to approximate the expected value of *p*(*x*) (i.e. ∫*x**p*(*x*)*d**x*) using some proposal distribution *q*(*x*). *q*(*x*) is flexible in that you can sample from it, and you can evaluate it. We will use **importance sampling** [(Kahn, 1950a)](#refbib.xhtml_refbib33) [(Kahn, 1950b)](#refbib.xhtml_refbib34) to achieve this.[^(16)](#chapter14.xhtml_fn14_16)

    **Algorithm 1**: Importance Sampling i) Sample *X*¹, …, *X*^(*n*) from *q*(*x*), ii. For each sample *x*^(*i*), calculate an unnormalized weight ${\widetilde{w}}^{i}: = \frac{f(x^{i})}{q(x^{i})}$, iii. Calculate the normalized weights $w^{i} = {\widetilde{w}}^{i}/{\sum\limits_{j}{\widetilde{w}}^{j}}$. iv. Calculate the weighted average ${\sum\limits_{i = 1}^{n}w^{i}}x^{i}$.

    In practice it is beneficial to use log-densities, because it will avoid underflow issues. After you evaluate each log *w̃*^(*i*), before you exponentiate them, subtract a number *m* from all the values. A good choice for *m* is max[*i*](log *w̃*^(*i*)). These new values will produce the same normalized weights because

    $$\begin{array}{r} {w^{i} = \exp\lbrack\log{\widetilde{w}}^{i} - m\rbrack/{\sum\limits_{j}{\exp}}\lbrack\log{\widetilde{w}}^{j} - m\rbrack.} \end{array}$$(14.11)

    *   Create an R6 class called ImpSamp that performs importance sampling.

    *   It should store function data values qSamp, logQEval, and logFEval.

    *   Give it an initialize() method that takes in three arguments: logFEvalFunc, qSampFunc and logQEvalFunc.

    *   initialize() will set the stored function values equal to the function objects passed in.

    *   The functions performing random sampling should only take a single argument referring to the number of samples desired.

    *   The evaluation functions should take a vector as an input and return a vector as an output.

    *   Write a method called computeApproxExpec that computes and returns the importance sampling estimate of ∫*x**p*(*x*)*d**x*. Have this method take an integer argument that represents the number of desired samples to use for the computation.

    *   Is it better to make this code object-oriented, or would you prefer a simple function that spits out the answer? Why?

# 15An Introduction to Functional Programming

DOI: [10.1201/9781003263241-15](https://doi.org/10.1201/9781003263241-15)

**Functional Programming (FP)** is another way of thinking about how to organize programs. We talked about OOP—another way to organize programs—in the last chapter ([Chapter 14](#chapter14.xhtml)). So how do OOP and FP differ? To put it simply, FP focuses on functions instead of objects. Because we are talking a lot about functions in this chapter, we will assume you have read and understood Section 6.

Neither R nor Python is a purely functional language. For us, FP is a style that we can choose to let guide us, or that we can disregard. You can choose to employ a more functional style, or you can choose to use a more object-oriented style, or neither. Some people tend to prefer one style to other styles, and others prefer to decide which to use depending on the task at hand.

More specifically, a functional programming style takes advantage of **first-class functions** and favors functions that are **pure**.

1.  **First-class functions** are [(Abelson and Sussman, 1996)](#refbib.xhtml_refbib7) functions that

    *   can be passed as arguments to other functions,

    *   can be returned from other functions, and

    *   can be assigned to variables or stored in data structures.

2.  **Pure functions**

    *   return the same output if they are given the same input, and

    *   do not produce **side-effects**.

Side-effects are changes made to non-temporary variables, to the “state” of the program.

We discussed (1) in the beginning of [Chapter 6](#chapter6.xhtml). If you have not used any other programming languages before, you might even take (1) for granted. However, using first-class functions can be difficult in other languages not mentioned in this text.

There is more to say about definition (2). This means you should keep your functions as *modular* as possible, unless you want your overall program to be much more difficult to understand. FP stipulates that

*   **ideally functions will not refer to non-local variables;**

*   **ideally functions will not (refer to and) modify non-local variables; and**

*   **ideally functions will not modify their arguments.**

Unfortunately, violating the first of these three criteria is very easy to do in both of our languages. Recall our conversation about *dynamic lookup* in [subsection 6.8](#chapter6.xhtml_sec6_8). Both R and Python use dynamic lookup, which means you can't reliably control *when* functions look for variables. Typos in variable names easily go undiscovered, and modified global variables can potentially wreak havoc on your overall program.

Fortunately it is difficult to modify global variables inside functions in both R and Python. This was also discussed in [subsection 6.8](#chapter6.xhtml_sec6_8). In Python, you need to make use of the global keyword (mentioned in [Section 6.7.2](#chapter6.xhtml_sec6_7_2)), and in R, you need to use the rare super assignment operator (it looks like < < -, and it was mentioned in [Section 6.7.1](#chapter6.xhtml_sec6_7_1)). Because these two symbols are so rare, they can serve as signals to viewers of your code about when and where (in which functions) global variables are being modified.

Last, violating the third criterion is easy in Python and difficult in R. This was discussed earlier in [Section 6.7](#chapter6.xhtml_sec6_7). Python can mutate/change arguments that have a mutable type because it has *pass-by-assignment* semantics (mentioned in [Section 6.7.2](#chapter6.xhtml_sec6_7_2)), and R generally can't modify its arguments at all because it has *pass-by-value* semantics [Section 6.7.1](#chapter6.xhtml_sec6_7_1).

This chapter avoids the philosophical discussion of FP. Instead, it takes the applied approach, and provides instructions on how to use FP in your own programs. I try to give examples of *how* you can use FP, and *when* these tools are especially suitable.

One of the biggest tip-offs that you should be using functional programming is if you need to evaluate a single function many times, or in many different ways. This happens quite frequently in statistical computing. Instead of copy/pasting similar-looking lines of code, you might consider *higher-order* functions that take your function as an input, and intelligently call it in all the many ways you want it to. A third option you might also consider is to use a loop (c.f. [11.2](#chapter11.xhtml_sec11_2)). However, that approach is not very functional, and so it will not be heavily-discussed in this section.

Another tip-off that you need FP is if you need many different functions that are all “related” to one another. Should you define each function separately, using excessive copy/paste-ing? Or should you write a function that can elegantly generate any function you need?

Not repeating yourself and re-using code is a primary motivation, but it is not the only one. Another motivation for **functional programming** is clearly explained in Advanced R[¹](#chapter15.xhtml_fn15_1) [²](#chapter15.xhtml_fn15_2):

> A functional style tends to create functions that can easily be analysed in isolation (i.e. using only local information), and hence is often much easier to automatically optimise or parallelise.

All of these sound like a good things to have in our code, so let's get started with some examples!

## 15.1 Functions as Function Inputs in R

Many of the most commonly-used functionals in R have names that end in “apply”. The ones I discuss are sapply(), vapply(), lapply(), apply(), tapply() and mapply(). Each of these takes a function as one of its arguments. Recall that this is made possible by the fact that R has first-class functions.

### 15.1.1 sapply() and vapply()

Suppose we have a data.frame that has 10 rows and 100 columns. What if we want to take the mean of each column?

An amateurish way to do this would be something like the following.

![](images/comp15_1.jpg)

You will need one line of code for each column in the data frame! For data frames with a lot of columns, this becomes quite tedious. You should also ask yourself what happens to you and your collaborators when the data frame changes even slightly, or if you want to apply a different function to its columns. Third, the results are not stored in a single container. You are making it difficult on yourself if you want to use these variables in subsequent pieces of code.

Instead, prefer the use of sapply() in this situation. The “s” in sapply() stands for “simplified.” In this bit of code mean() is called on each column of the data frame. sapply() applies the function over columns, instead of rows, because data frames are internally a list of columns.

![](images/comp15_2.jpg)

Each call to mean() returns a doublevector of length 1\. This is necessary if you want to collect all the results into a vector—remember, all elements of a vector have to have the same type. To get the same behavior, you might also consider using vapply(myDF, mean, numeric(1)).

In the above case, “simplify” referred to how one-hundred length-1 vectors were simplified into one length-100vector. However, “simplified” does not necessarily imply that all elements will be stored in a vector. Consider the summary function, which returns a double vector of length 6\. In this case, one-hundred length-6 vectors were simplified into one 6 × 100 matrix.

![](images/comp15_3.jpg)

### 15.1.2 lapply()

For functions that do not return amenable types that fit into a vector, matrix or array, they might need to be stored in list. In this situation, you would need lapply(). The “l” in lapply() stands for “list”. lapply() always returns a list of the same length as the input.

![](images/comp15_4.jpg)

### 15.1.3 apply()

I use sapply() and lapply() the most, personally. The next most common function I use is apply(). You can use it to apply functions to *rows* of rectangular arrays instead of columns. However, it can also apply functions over columns, just as the other functions we discussed can.[³](#chapter15.xhtml_fn15_3)

![](images/comp15_5.jpg)

Another example where it can be useful to apply a function to rows is **predicate functions.** A predicate function is just a fancy name for a function that returns a Boolean. I use them to filter out rows of a data.frame. Without a predicate function, filtering rows might look something like this on our real estate data [(Albemarle County Geographic Data Services Office, 2021)](#refbib.xhtml_refbib8) [(Ford, 2016)](#refbib.xhtml_refbib22).

![](images/comp15_6.jpg)

Complicated filtering criteria can become quite wide, so I prefer to break the above code into three steps.

*   Step 1: write a predicate function that returns TRUE or FALSE;

*   Step 2: construct a logical vector by apply()ing the predicate over rows;

*   Step 3: plug the logical vector into the [ operator to remove the rows.

![](images/comp15_7.jpg)

### 15.1.4 tapply()

tapply() can be very handy when you need it. First, we've alluded to the definition before in [subsection 8.1](#chapter8.xhtml_sec8_1), but a **ragged array** is a collection of arrays that all have potentially different lengths. I don't typically construct such an object and then pass it to tapply(). Rather, I let tapply() construct the ragged array for me. The first argument it expects is, to quote the documentation, “typically vector-like,” while the second tells us how to break that vector into chunks. The third argument is a function that gets applied to each vector chunk.

If I wanted the average home price for each city, I could use something like this.

![](images/comp15_8.jpg)

You might be wondering why we put albRealEstate$City into a list. That seems kind of unnecessary. This is because tapply() can be used with multiple factors—this will break down the vector input into a finer partition. The second argument must be one object, though, so all of these factors must be collected into a list. The following code produces a “pivot table.”

![](images/comp15_9.jpg)

### 15.1.5 mapply()

The documentation of mapply()[⁴](#chapter15.xhtml_fn15_4) states mapply() is a multivariate version of sapply(). sapply() worked with univariate functions; the function was called multiple times, but each time with a single argument. If you have a function that takes *multiple arguments*, and you want those arguments to change each time the function is called, then you might be able to use mapply().

Here is a short example. Regarding the n= argument of rnorm(), the documentation explains, “[i]f length(n) > 1, the length is taken to be the number required.” This would be a problem if we want to sample three times from a mean 0 normal first, then twice from a mean 100 normal, and then third, once from a mean 42 normal distribution. We only get three samples when we want six!

![](images/comp15_10.jpg)![](images/comp15_11.jpg)![](images/comp15_12.jpg)![](images/comp15_13.jpg)

### 15.1.6 Reduce() and do.call()

Unlike the other examples of functions that take other functions as inputs, Reduce() and do.call() don't have many outputs. Instead of collecting many outputs into a container, they just output one thing.

Let's start with an example: “combining” data sets. In section 12 we talked about several different ways of combining data sets. We discussed stacking data sets on top of one another with rbind() (c.f. [subsection 12.2](#chapter12.xhtml_sec12_2)), stacking them side-by-side with cbind() (also in 12.2), and intelligently joining them together with merge() (c.f. [12.3](#chapter12.xhtml_sec12_3)).

Now consider the task of combining *many* data sets. How can we combine three or more data sets into one? Also, how do we write DRY code and abide by the DRY principle? As the name of the subsection suggests, we can use either Reduce() or do.call() as a higher-order function. Just like the aforementioned *apply() functions, they take in either cbind(), rbind(), or merge() as a function input. Which one do we pick, though? The answer to that question deals with *how many arguments our lower-order function takes.*

Take a look at the documentation to rbind(). Its first argument is …, which is the dot-dot-dot[⁵](#chapter15.xhtml_fn15_5) symbol. This means rbind() can take a varying number of data.frames to stack on top of each other. In other words, rbind() is **variadic**.

On the other hand, take a look at the documentation of merge(). It only takes two data.frames at a time[⁶](#chapter15.xhtml_fn15_6). If we want to combine many data sets, merge() needs a helper function.

This is the difference between Reduce() and do.call(). do.call() calls a function once on many arguments, so its function must be able to handle many arguments. On the other hand, Reduce() calls a binary function many times on pairs of arguments. Reduce()'s function argument gets called on the first two elements, then on the first output and the third element, then on the second output and fourth element, and so on.

Here is an initial example that makes use of four data sets d1.csv, d2.csv, d3.csv, and d4.csv. To start, ask yourself how we would read all of these in. There is a temptation to copy and paste read.csv calls, but that would violate the DRY principle. Instead, let's use lapply() an anonymous function that constructs a file path string, and then uses it to read in the data set the string refers to.

![](images/comp15_14.jpg)

Notice how the above code would only need to be changed by one character if we wanted to increase the number of data sets being read in![⁷](#chapter15.xhtml_fn15_7)

Next, cbind()ing them all together can be done as follows. do.call() will call the function only once. cbind() takes many arguments at once, so this works. This code is even better than the above code in that if dfs becomes longer, or changes at all, *nothing* will need to be changed.

![](images/comp15_15.jpg)

What if we wanted to merge() all these data sets together? After all, the id column appears to be repeating itself, and some data from d2 isn't lining up.

![](images/comp15_16.jpg)

Again, this is very DRY code. Nothing would need to be changed if dfs grew. Furthermore, trying to do.call() the merge() function wouldn't work because it can only take two data sets at a time.

## 15.2 Functions as Function Inputs in Python

### 15.2.1 Functions as Function Inputs in Base Python

I discuss two functions from base Python that take functions as input. Neither return a list or a np.array, but they do return different kinds of **iterables**, which are “objects capable of returning their members one at a time,” according to the Python documentation.[⁸](#chapter15.xhtml_fn15_8) map(), the function, will return objects of type map. filter(), the function, will return objects of type filter. Often times we will just convert these to the container we are more familiar with.

#### 15.2.1.1 map()

map()[⁹](#chapter15.xhtml_fn15_9) can call a function repeatedly using elements of a container as inputs. Here is an example of calculating outputs of a *spline* function, which can be useful for coming up with predictors in regression models. This particular spline function is *f*(*x*) = (*x* − *k*)1(*x* ≥ *k*), where *k* is some chosen “knot point (see [Figure 15.1](#chapter15.xhtml_fig15_1)).”

![](images/comp15_17.jpg)![A graph of a spline function depicts the output for the predictors in regression models.](images/fig15_1.jpg) <details id="kfig15_1"><summary>Long Description for Figure 15.1</summary> 

The horizontal axis ranges from 0 to 6 in increments of 1 unit. The vertical axis ranges from 0.0 to 3.0 in increments of 0.5 units. The function begins at (0, 0.0), runs horizontally to the right until (3, 0.0), and then increases linearly to the right until (6, 3.5). All data are estimated.</details> 

[Figure 15.1:](#chapter15.xhtml_b15fig15_1) Our spline function.

We can visualize the mathematical function by plotting its outputs against its inputs. More information on visualization was given in subsection 13.

map() can also be used like mapply(). In other words, you can apply it to two containers,

![](images/comp15_18.jpg)

#### 15.2.1.2 filter()

filter()[^(10)](#chapter15.xhtml_fn15_10) helps remove unwanted elements from a container. It returns an iterable of type filter, which we can iterate over or convert to a more familiar type of container. In this example, I iterate over it without converting it.

This code also provides our first example of a **lambda function[^(11)](#chapter15.xhtml_fn15_11)** [(Lutz, 2013)](#refbib.xhtml_refbib38). Lambda functions are simply another way to define functions. Notice that in this example, we didn't have to name our function. In other words, it was **anonymous**. We can also save a few lines of code.

![](images/comp15_19.jpg)

### 15.2.2 Functions as Function Inputs in Numpy

Numpy provides a number of functions[^(12)](#chapter15.xhtml_fn15_12) that facilitate working with np.ndarrays in a functional style. For example, np.apply_along_axis()[^(13)](#chapter15.xhtml_fn15_13) is similar to R's apply(). apply() had a MARGIN= input (1 sums rows, 2 sums columns), whereas this function has a axis= input (0 sums columns, 1 sums rows).

![](images/comp15_20.jpg)

### 15.2.3 Functional Methods in Pandas

Pandas' DataFrames have an .apply() method[^(14)](#chapter15.xhtml_fn15_14) that is very similar to apply() in R,[^(15)](#chapter15.xhtml_fn15_15) but again, just like the above function, you have to think about an axis= argument instead of a MARGIN= argument.

![](images/comp15_21.jpg)

Another thing to keep in mind is that DataFrames, unlike ndarrays, don't have to have the same type for all elements. If you have mixed column types, then summing rows, for instance, might not make sense. This just requires subsetting columns before .apply()ing a function to rows. Here is an example of computing each property's “score”.

![](images/comp15_22.jpg)

.apply() also works with more than one function at a time.

![](images/comp15_23.jpg)

If you do not want to waste two lines defining a function with def, you can use an anonymous lambda function. Be careful, though—if your function is complex enough, then your lines will get quite wide. For instance, this example is pushing it.

![](images/comp15_24.jpg)

The previous example .apply()s a *binary* function to each row. The function is binary because it takes two elements at a time. If you want to apply a *unary* function (i.e. it takes one argument at a time) function to each row for, and for each column, then you can use .applymap()[^(16)](#chapter15.xhtml_fn15_16).

![](images/comp15_25.jpg)

Last, we have a .groupby()[^(17)](#chapter15.xhtml_fn15_17) method, which can be used to mirror the behavior of R's tapply(), aggregate() or by(). It can take the DataFrame it belongs to, and group its rows into multiple sub-DataFrames. The collection of sub-DataFrames has a lot of the same methods that an individual DataFrame has (e.g. the subsetting operators, and the .apply() method), which can all be used in a second step of calculating things on each sub-DataFrame.

![](images/comp15_26.jpg)

Here is an example that models some pretty typical functionality. It shows two ways to get the average home price by city. The first line groups the rows by which City they are in, extracts the TotalValue column in each sub-DataFrame, and then .apply()s the np.average() function on the sole column found in each sub-DataFrame. The second .apply()s a lambda function to each sub-DataFrame directly. More details on this “split-apply-combine” strategy can be found in the Pandas documentation.[^(18)](#chapter15.xhtml_fn15_18)

![](images/comp15_27.jpg)

## 15.3 Functions as Function Outputs in R

Functions that create and return other functions are sometimes called **function factories.** Functions are first-class objects in R, so it's easy to return them. What's more interesting is that supposedly temporary objects inside the outer function can be accessed during the call of the inner function after it's returned.

Here is a first quick example.

![](images/comp15_28.jpg)

Notice that **the greetingMessage= argument that is passed in, "Hello", isn't temporary anymore.** It lives on so it can be used by all the functions created by funcFactory(). This is the most surprising aspect of writing function factories.

Let's now consider a more complicated and realistic example. Let's implement a variance reduction technique called **common random numbers**.

Suppose *X* ∼ Normal(*μ*, *σ*²), and we are interested in approximating an expectation of a function of this random variable. Suppose that we don't know that

$$\begin{array}{r} {\mathbb{E}\lbrack\sin(X)\rbrack = \sin(\mu)\exp\left( {- \frac{\sigma^{2}}{2}} \right)} \end{array}$$(15.1)

for any particular choice of *μ* and *σ*², and instead, we choose to use the Monte Carlo method:

$$\begin{array}{r} {\hat{\mathbb{E}}\lbrack\sin(X)\rbrack = \frac{1}{n}{\sum\limits_{i = 1}^{n}{\sin}}(X^{i})} \end{array}$$(15.2)

where $X^{1},\ldots,X^{n}\overset{\text{iid}}{\sim}\text{Normal}(\mu,\sigma^{2})$ is a large collection of draws from the appropriate normal distribution, probably coming from a call to rnorm(). In more realistic situations, the theoretical expectation might not be tractable, either because the random variable has a complicated distribution, or maybe because the functional is very complicated. In these cases, a tool like Monte Carlo might be the only available approach.

Here are two functions that calculate the above quantities for *n* = 1000. actualExpectSin() is a function that computes the theoretical expectation for any particular parameter pair. monteCarloSin() is a function that implements the Monte Carlo approximate expectation.

![](images/comp15_29.jpg)

One-off approximations aren't as interesting as visualizing many expectations for many parameter inputs. Below we plot the expectations for many different parameter vectors/configurations/settings (see [Figure 15.2](#chapter15.xhtml_fig15_2)).

![](images/comp15_30.jpg)![Two graphs depict the Monte Carlo approximations of actual expects and exact evaluations.](images/fig15_2.jpg) <details id="kfig15_2"><summary>Long Description for Figure 15.2</summary> 

Both graphs have a horizontal axis measuring mu, with values ranging from negative 10 to 10 in increments of 5 units. The vertical axis measures sigma, with values ranging from 0 to 5 in increments of 1 unit. The first graph depicts actual expectations. Seven vertical lines are drawn from mu values negative 10 to 10 in equal intervals. Field lines of different values are drawn on either side of each of the vertical lines with different sigma values as follows: negative 0.2 with a sigma value of 1.8, negative 0.4 with a sigma value of 1.4 in an arch shape, negative 0.6 with a sigma value of 0.8, and negative 0.8 with a sigma value of 0.5\. The second graph depicts Monte Carlo without common random numbers. Seven zig zag vertical lines are drawn from negative 10 to 10 in equal intervals to a sigma value of 2\. For a sigma greater than 2, the zig zag curves spread as several irregular small curves throughout the graph. The same field lines in the first graph are drawn as zig zag lines. All data are estimated.</details> 

[Figure 15.2:](#chapter15.xhtml_b15fig15_2) Monte Carlo approximations versus exact evaluations.

There are three problems with this implementation:

*   monteCarloSin() is not pure because it captures the n variable,

*   the only way to increase the accuracy of the plot in the right panel is to increase n, and

*   every time we re-run this code the plot on the right looks different.

If we wanted to use common random numbers, we could generate $Z^{1},\ldots,Z^{n}\overset{\text{iid}}{\sim}\text{Normal}(0,1)$, and use the fact that

$$\begin{array}{r} {X^{i} = \mu + \sigma Z^{i}} \end{array}$$(15.3)

This leads to the Monte Carlo estimate

$$\begin{array}{r} {\widetilde{\mathbb{E}}\lbrack\sin(X)\rbrack = \frac{1}{n}{\sum\limits_{i = 1}^{n}{\sin}}(\mu + \sigma Z^{i})} \end{array}$$(15.4)

Here is one function that naively implements Monte Carlo with common random numbers. We generate the collection of standard normal random variables once, globally. Each time you call monteCarloSinCRNv1(c(10,1)), you get the same answer.

![](images/comp15_31.jpg)

Let's compare using common random numbers to going without. As you can see in [Figure 15.3](#chapter15.xhtml_fig15_3), common random numbers make the plot look “smoother.” In other words, we increase our sampling accuracy without spending more computational time.

![](images/comp15_32.jpg)![](images/comp15_33.jpg)![Two graphs depict the Monte Carlo approximations with and without common random numbers.](images/fig15_3.jpg) <details id="kfig15_3"><summary>Long Description for Figure 15.3</summary> 

Both graphs have a horizontal axis measuring mu, with values ranging from negative 10 to 10 in increments of 5 units. The vertical axis measures sigma, with values ranging from 0 to 5 in increments of 1 unit. The first graph depicts the Monte Carlo approximation without common random numbers. Seven zig zag vertical lines are drawn from negative 10 to 10 in equal intervals to a sigma value of 2\. For a sigma greater than 2, the zig zag curves spread as several irregular small closed curves throughout the graph. Field lines of different values are drawn on either side of each of the vertical lines with different sigma values as follows: negative 0.2 with a sigma value of 1.8, negative 0.4 with a sigma value of 1.4, negative 0.6 with a sigma value of 0.8, and negative 0.8 with a sigma value of 0.5\. The second graph depicts Monte Carlo with common random numbers. Seven decreasing cubic curves are drawn from negative 10 to 10 in equal intervals. Arch shaped field lines of values negative 0.2, negative 0.4, negative 0.6, and negative 0.8 are drawn between the decreasing curves. All data are estimated.</details> 

[Figure 15.3:](#chapter15.xhtml_b15fig15_3) Monte Carlo: With and without common random numbers.

There are some new downsides to this implementation to consider:

*   we have another global variable—a bunch of samples called commonZs floating around, and

*   the dependence on the global variable for sample size is even further obscured.

We can fix these two problems very nicely by using a function factory.

![](images/comp15_34.jpg)

This is much better because

*   the desired sample size must be passed in as a function argument instead of being captured,

*   the re-used standard normal variates are not in the global environment anymore, and

*   a sensible default number of samples is provided in the event that the programmer forgets to specify one.

The inner function did in fact capture commonZs, but it captured from the enclosing scope, not the global scope. Capturing isn't always a terrible idea. It would be difficult to modify these variables, so we don't need to worry about function behavior changing in unpredictable ways. Actually capturing a variable instead of passing it in is an intelligent design choice—now the end-users of functions created by this factory don't need to worry about plugging in extra parameters.

Let's use 1000 samples again and make sure this function works by comparing its output to the known true function. Run the following code on your own machine. Note the new Greek letters in the axis labels.

![](images/comp15_35.jpg)

## 15.4 Functions as Function Outputs in Python

We can write function factories in Python, too. Here is another implementation of the first example from the previous section. Again, just as it did in R, str passed in as greeting_message persists well after func_factory() is finished working.

![](images/comp15_36.jpg)

Let's consider another less trivial example. Recall the spline function from earlier in the chapter:

![](images/comp15_37.jpg)

This function is limited in that it takes in only one element at a time. Unfortunately, we would not be able to provide an entire Numpy array as an argument (e.g. spline(np.arange(3))). Many functions do possess this behavior, and it is generally advantageous to take advantage of it. If you recall our discussion about universal functions in [section 3.4](#chapter3.xhtml_sec3_4), you might have grown accustomed to taking advantage of writing vectorized code.

Fortunately there's a way to automatically vectorize functions like the one above: np.vectorize()[^(19)](#chapter15.xhtml_fn15_19). np.vectorize() takes in a unary function, and outputs a vectorized version of it that is able to take entire arrays as an input. Here's an example. Compare this to us using map() before.

![](images/comp15_38.jpg)

The above code doesn't just demonstrate how to return functions from a function. It is also an example of using functions as function inputs. When a function takes in and spits out functions, there is an alternative way to use it that is unique to Python. You can use **function decorators[^(20)](#chapter15.xhtml_fn15_20).** You can *decorate* a function by using the @ operator [(Lutz, 2013)](#refbib.xhtml_refbib38).

If you decorate a function, it is equivalent to passing that function in to a function factory (aka outer function). That function will take the function you defined, alter it, and then give it back to you with the same name that you chose in the first place.

![](images/comp15_39.jpg)

### 15.4.1 Writing Our Own Decorators

We can write our own function factory that can be used as decoration. The main restriction is that this function factory must take a function as an argument, too. This can sometimes be restrictive. You might have noticed that the definition of func_factory() from earlier in this section did not do that. If you don't believe me, as an exercise, after you read this section, you might consider trying to rewrite the example from [Section 15.3](#chapter15.xhtml_sec15_3) that implements Monte Carlo sampling using common random numbers.

Before we get too ahead of ourselves, let's describe the basics. Here is our first decorator function add_greeting().

![](images/comp15_40.jpg)

The decorator add_greeting() returns a function that is an embellished version of the function it is given. When we decorate a function with it, it looks like this.

![](images/comp15_41.jpg)

You could get the same behavior by typing the following. They are equivalent!

![](images/comp15_42.jpg)

Things can get a little more complicated when your decorators take additional arguments.

![](images/comp15_43.jpg)

So how do we write decorators that accomplish this? The important thing to remember is that @add_greeting("How you doin") in the previous code block is equivalent to writing this after the function definition: print_name = add_greeting("How you doin")(print_name). This is a function returning a function returning a function! The definition of add_greeting() could look something like this.

![](images/comp15_44.jpg)

Now that you know how decorators work, you can feel comfortable using third-party ones. You might come across, for example, the @jit decorator from Numba[^(21)](#chapter15.xhtml_fn15_21), which will translate your Python function into faster machine code, the @lru_cache decorator from the functools module[^(22)](#chapter15.xhtml_fn15_22)—this can make your code faster by saving some of its outputs—or decorators that perform application specific tasks like @tf.function[^(23)](#chapter15.xhtml_fn15_23) from Tensorflow.

## 15.5 Exercises

### 15.5.1 Python Questions

1.  Write a function decorator called @log_dens_eval(left_bound, right_bound). When it decorates a function, say func(x), it will not change that function's input or output, but it will verify that the input to the function (in this case x) is between left_bound and right_bound. If it is not, it will return negative infinity.

2.  The Split-Apply-Combine strategy might be useful in writing code for a tree-based model [(Breiman et al., 1984)](#refbib.xhtml_refbib12). We won't discuss how these models are estimated, but we will write a function that generates another function that is able to generate predictions by stratifying the input/predictor/feature space.

    1.  Import the data "winequality-red.csv", call it wine, and remove all columns except for fixed acidity, volatile acidity, and quality.

    2.  Write a function called generate_pred_func(fixed_cutoff, vol_cutoff, dataset).

        *   The dataset argument should be a Pandas DataFrame that has three columns called fixed acidity, volatile acidity, and quality.

        *   The fixed_cutoff argument should be a floating point number that separates fixed acidity into two regions.

        *   The vol_cutoff argument should be a floating point number that separates volatile acidity into two regions.

        *   The function should return a function, say func(fixed_acidity, volatile_acidity). The two arguments are floating points. This function should return the most frequent quality observation out of all points whose inputs lie in in the corresponding region in the feature space.

    After you finish the problem, you should have a definition of a generate_pred_func() that could be used as follows:

    ![](images/comp15_45.jpg)
3.  Let's predict what type of activity some is doing based on measurements taken from their cell phone. We will begin implementing a **K-Nearest Neighbors (KNN) classifier** [(Fix and Hodges, 1989)](#refbib.xhtml_refbib21) [(Cover and Hart, 1967)](#refbib.xhtml_refbib17).

    Consider the data files "X_train.txt" and "y_train.txt" from [(Anguita et al., 2013)](#refbib.xhtml_refbib10), which is available from the UCI Machine Learning Repository [(Dua and Graff, 2017)](#refbib.xhtml_refbib18). The first data set consists of recorded movements from a cell phone, and the second data set consists of activity labels of people. Labels 1 through 6 correspond to walking, walking upstairs, walking downstairs, sitting, standing and laying, respectively.

    1.  Read in "X_train.txt" as a DataFrame called x_train.

    2.  Read in "y_train.txt" as a DataFrame called y_train

    3.  Define a function called standardize(arr) that takes in an array-like and returns a standardized version of the array-like. Do this by subtracting from each element the overall mean and dividing each element by the standard deviation (use the length as a denominator, not length minus 1).

    4.  Apply standardize() to each column and transform x_train by replacing all of its column by their standardized versions. Make sure to overwrite x_train. Do this in one line of code.

    5.  Write a function called euclid_dist(arr1, arr2) that calculates Euclidean distance between two points/array-likes.

    6.  What is the most common label among the 5 rows that are closest to the first row? Assign your answer to my_predict. Assume that the two data sets you imported have the same order. Don't include the first row in these 5*nearest neighbors*. Take care not to modify x_train or y_train.

### 15.5.2 R Questions

1.  The density of a particular bivariate Gaussian distribution is

    $$\begin{array}{r} {f(x,y) = \frac{1}{2\pi}\exp\left\lbrack {- \frac{x^{2} + y^{2}}{2}} \right\rbrack.} \end{array}$$(1)

    The random elements *X* and *Y*, in this particular case, are independent, each have unit variance, and zero mean. In this case, the marginal for *X* is a mean 0, unit variance normal distribution:

    $$\begin{array}{r} {g(x) = \frac{1}{\sqrt{2\pi}}\exp\left\lbrack {- \frac{x^{2}}{2}} \right\rbrack.} \end{array}$$(2)

    1.  Write a function called fTwoArgs(x,y) that takes two arguments, and returns the value of the above density in equation (1) at those two points.

    2.  Write a function called fOneArg(vec) that takes one argument: a length two vector. It should return a density in equation (1) evaluated at that point.

    3.  Write a function called gOneArg(x) that evaluates the density in (2).

    4.  Generate two sequences called xPoints and yPoints. Have them contain the twenty equally-spaced numbers going from −3 to 3, inclusive.

    5.  Use expand.grid() to create a data.frame called myGrid. It should have two columns, and it should contain in its rows every possible pair of two points from the above sequences. The “x” coordinates should be in the first column.

    6.  Use mapply() to evaluate the bivariate density on every grid point. Store your results in a vectormEvals.

    7.  Use apply() to evaluate the bivariate density on every grid point. Store your results in a vectoraEvals.

    8.  Use sapply() to evaluate the univariate density on every element of xPoints. Store your results in a vectorsEvals.

    9.  Use vapply to evaluate the univariate density on every element of xPoints. Store your results in vectorvEvals.

    10.  Use lapply to evaluate the univariate density on every element of xPoints. Store your results in a listlEvals.

    11.  Generate two plots of the bivariate density. For one, use persp(). For the other, use contour(). Feel free to revive the code you used in [Chapter 13's](#chapter13.xhtml) Exercise 1.

    12.  Generate a third plot of the univariate density. Feel free to revive the code you used in [Chapter 13's](#chapter13.xhtml) Exercises.

2.  Write a function that reads in all of the data sets contained in any given folder.

    *   The function should be called readAllData(path, extensions).

    *   The first argument, path, should be a string representing which folder you would like to search for files.

    *   The second argument, extensions, should be a character vector of all the file extensions you are interested in reading in (e.g. c(.txt,.csv)). Be careful about using regular expressions!

    *   The function should return a list of data.frames.

3.  Consider the Militarized Interstate Disputes (v5.0) [(Palmer et al.,)](#refbib.xhtml_refbib42) data sets again: "MIDA 5.0.csv", "MIDB 5.0.csv", "MIDI 5.0.csv", and "MIDIP 5.0.csv".

    1.  Read these data sets in as a list of data.frames. Call it dfList.

    2.  Use lapply() and do.call() to calculate the biggest column average for all of these data sets. Store this average as biggestAve. Store the name of the column that had this biggest average as whichBiggestAve. Don't worry about storing which data set this column mean was found in.

    3.  Use Reduce() and lapply() to, once again, calculate the biggest column average. Store this number as biggestAve2

# Bibliography

*   (1989). Chess (King-Rook vs. King-Pawn). UCI Machine Learning Repository.
*   (1996). Adult. UCI Machine Learning Repository.
*   (1997). Car Evaluation. UCI Machine Learning Repository.
*   (2021). Gspc data. [https://finance.yahoo.com/quote/](https://finance.yahoo.com) Accessed: 2021-10-03.
*   (2021). Sas^® viya^® example data sets. [https://support.sas.com/documentation/onlinedoc/viya/examples.htm](https://support.sas.com). Accessed: 2021-12-12.
*   (2021). TensorFlow Datasets, a collection of ready-to-use datasets. [https://www.tensorflow.org/datasets](https://www.tensorflow.org).
*   [Abelson, H](#chapter15.xhtml_b15refbib7). and Sussman, G. J. (1996). Structure and Interpretation of Computer Programs. MIT Press, Cambridge, MA, USA, 2nd edition.
*   [Albemarle](#chapter12.xhtml_b12refbib8) County Geographic Data Services Office (2021). Albemarle County GIS Web. Accessed on 12.07.2021.
*   [Albon, C](#chapter4.xhtml_b4refbib9). (2018). Machine Learning with Python Cookbook: Practical Solutions from Preprocessing to Deep Learning. O'Reilly Media, Inc., 1st edition.
*   [Anguita, D](#chapter15.xhtml_b15refbib10)., Ghio, A., Oneto, L., Parra, X., and Reyes-Ortiz, J. L. (2013). A public domain dataset for human activity recognition using smartphones. In *ESANN*.
*   [Beazley, D. M](#chapter2.xhtml_b2refbib11). and Jones, B. K. B. K. (2014). Python Cookbook: Recipes for Mastering Python 3. Third edition.
*   [Breiman, L](#chapter15.xhtml_b15refbib12)., Friedman, J. H., Olshen, R. A., and Stone, C. J. (1984). *Classification and Regression Trees*. Wadsworth and Brooks, Monterey, CA.
*   [Brown, T](#chapter14.xhtml_b14refbib13). (2021). *cPseudoMaRg: Constructs a Correlated Pseudo-Marginal Sampler*. R package version 1.0.0.
*   [Carvalho, C. M](#chapter3.xhtml_b3refbib14)., Polson, N. G., and Scott, J. G. (2009). Handling sparsity via the horseshoe. *In* van Dyk, D. and Welling, M., editors, Proceedings of the Twelth International Conference on Artificial Intelligence and Statistics, volume 5 *of Proceedings of Machine Learning Research*, pages 73–80, Hilton Clearwater Beach Resort, Clearwater Beach, Florida USA. PMLR.
*   [Chang, W](#chapter13.xhtml_b13refbib15). (2013). R Graphics Cookbook. O'Reilly Media, Inc.
*   [Cortez, P](#chapter4.xhtml_b4refbib16)., Cerdeira, A., Almeida, F., Matos, T., and Reis, J. (2009). Modeling wine preferences by data mining from physicochemical properties. Decis. Support Syst., 47(4):547–553.
*   [Cover, T](#chapter15.xhtml_b15refbib17). and Hart, P. (1967). Nearest neighbor pattern classification. IEEE Transactions on Information Theory, 13(1):21–27.
*   [Dua, D](#chapter4.xhtml_b4refbib18). and Graff, C. (2017). UCI machine learning repository.
*   [Efron, B](#chapter11.xhtml_b11refbib19). (1979). Bootstrap Methods: Another Look at the Jackknife. The Annals of Statistics, 7(1):1–26.
*   [Fisher, R.A](#chapter5.xhtml_b5refbib20). & Creator, T. (1988). Iris. UCI Machine Learning Repository.
*   [Fix, E](#chapter15.xhtml_b15refbib21). and Hodges, J. L. (1989). Discriminatory analysis. nonparametric discrimination: Consistency properties. International Statistical Review/Revue Internationale de Statistique, 57(3):238–247.
*   [Ford, C](#chapter12.xhtml_b12refbib22). (2016). ggplot: Files for UVA StatLab workshop, Fall 2016\. [https://github.com/clayford/ggplot2](https://github.com).
*   [Gelman, A](#chapter8.xhtml_b8refbib23). and Hill, J. (2007). Data Analysis Using Regression and Multilevel/Hierarchical Models. Analytical methods for social research. Cambridge University Press.
*   [Grolemund, G](#chapter14.xhtml_b14refbib24). (2014). Hands-On Programming with R: Write Your Own Functions and Simulations. O'Reilly Media.
*   [Guttman, L](#chapter6.xhtml_b6refbib25). (1946). Enlargement Methods for Computing the Inverse Matrix. The Annals of Mathematical Statistics, 17(3):336–343.
*   [Harrell Jr, F. E](#chapter10.xhtml_b10refbib26)., with contributions from Charles Dupont, and many others. (2021). *Hmisc: Harrell Miscellaneous*. R Package Version 4.5-0.
*   [Harris, C. R](#chapter3.xhtml_b3refbib27)., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., Gérard-Marchant, P., Sheppard, K., Reddy, T., Weckesser, W., Abbasi, H., Gohlke, C., and Oliphant, T. E. (2020). Array programming with NumPy. Nature, 585(7825):357–362.
*   [Hunt, A](#chapter15.xhtml_b15refbib28). and Thomas, D. (2000). The Pragmatic Programmer: From Journey-Man to Master. Addison-Wesley, Boston [etc.].
*   [Hunter, J. D](#chapter13.xhtml_b13refbib29). (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3):90–95.
*   [Janosi, A](#chapter5.xhtml_b5refbib30)., Steinbrunn, W., Pfisterer, M., and Detrano, R. (1988). Heart Disease. UCI Machine Learning Repository.
*   [Jones, K. S](#chapter8.xhtml_b8refbib31). (1972). A statistical interpretation of term specificity and its application in retrieval. Journal of Documentation, 28:11–21.
*   [Kabacoff, R. I](#chapter13.xhtml_b13refbib32). (2015). R in Action. Manning, 2nd edition.
*   [Kahn, H](#chapter14.xhtml_b14refbib33). (1950a). Random sampling (monte carlo) techniques in neutron attenuation problems–i. Nucleonics, 6 5.
*   [Kahn, H](#chapter14.xhtml_b14refbib34). (1950b). Random sampling (monte carlo) techniques in neutron attenuation problems. ii. Nucleonics (U.S.) Ceased publication, Vol: 6, No. 6.
*   [Kalman, R. E](#chapter14.xhtml_b14refbib35). (1960). A New Approach to Linear Filtering and Prediction Problems. Journal of Basic Engineering, 82(1):35–45.
*   [Lander, J. P](#chapter10.xhtml_b10refbib36). (2017). R for Everyone: Advanced Analytics and Graphics (2nd Edition). Addison-Wesley Professional, 2nd edition.
*   [López, F](#chapter3.xhtml_b3refbib37). (2014). Mastering Python regular expressions: leverage regular expressions in Python even for the most complex features. Packt Pub, Birmingham, UK.
*   [Lutz, M](#chapter5.xhtml_b5refbib38). (2013). Learning Python. O'Reilly, Beijing, 5th edition.
*   [Matloff, N](#chapter4.xhtml_b4refbib39). (2011). The Art of R Programming: A Tour of Statistical Software Design. No Starch Press, USA, 1st edition.
*   [McKinney, W](#chapter8.xhtml_b8refbib40). (2017). Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython. O'Reilly Media, Inc., 2nd edition.
*   [Nadaraya, E. A](#chapter11.xhtml_b11refbib41). (1964). On estimating regression. Theory of Probability & Its Applications, 9(1):141–142.
*   [Palmer, G](#chapter12.xhtml_b12refbib42)., McManus, R. W., D'Orazio, V., Kenwick, M. R., Karstens, M., Bloch, C., Dietrich, N., Kahn, K., Ritter, K., and Soules, M. J. (0). The mid5 dataset, 2011–2014: Procedures, coding rules, and description.*Conflict Management and Peace Science*, 0(0):0738894221995743.
*   [Robert, C. P](#chapter3.xhtml_b3refbib43). and Casella, G. (2005). Monte Carlo Statistical Methods (Springer Texts in Statistics). Springer-Verlag, Berlin, Heidelberg.
*   [Socher, R](#chapter8.xhtml_b8refbib44)., Perelygin, A., Wu, J., Chuang, J., Manning, C., Ng, A., and Potts, C. (2013). Parsing With Compositional Vector Grammars. In *EMNLP*.
*   [Student](#chapter14.xhtml_b14refbib45) (1908). The probable error of a mean. Biometrika, pages 1–25.
*   [VanderPlas, J](#chapter13.xhtml_b13refbib46). (2016). Python Data Science Handbook: Essential Tools for Working with Data. O'Reilly Media, Inc., 1st edition.
*   [Watson, G. S](#chapter11.xhtml_b11refbib47). (1964). Smooth regression analysis. Sankhyā: The Indian Journal of Statistics, Series A (1961-2002), 26(4):359–372.
*   [West, M. A](#chapter14.xhtml_b14refbib48). and Harrison, J. (1989). Bayesian forecasting and dynamic models.
*   [Wickham, H](#chapter14.xhtml_b14refbib49). (2014). Advanced R. Chapman & Hall/CRC The R Series. Taylor & Francis.
*   [Wickham, H](#chapter13.xhtml_b13refbib50). (2016). ggplot2: Elegant Graphics for Data Analysis. Springer-Verlag New York.
*   [Wickham, H](#chapter3.xhtml_b3refbib51). and Grolemund, G. (2017). R for Data Science: Import, Tidy, Transform, Visualize, and Model Data. O'Reilly Media, Inc., 1st edition.
*   [Wilkinson, L](#chapter13.xhtml_b13refbib52). (2005). The Grammar of Graphics (Statistics and Computing). Springer-Verlag, Berlin, Heidelberg.

# Index

*   array in R, [48](#chapter4.xhtml_p48)
*   assignment operator
    *   assignment operator in Python, [8](#chapter1.xhtml_p8)
    *   assignment operator in R, [5](#chapter1.xhtml_p5), [65](#chapter6.xhtml_p65), [203](#chapter14.xhtml_p203)
    *   super assignment operator in R, [82](#chapter6.xhtml_p82)

*   broadcasting, *see* [recycling](#index.xhtml_ieidx_41)

*   capture groups, [39](#chapter3.xhtml_p39)
*   capturing variables, [79](#chapter6.xhtml_p79)
*   closures in R, [72](#chapter6.xhtml_p72)
*   console
    *   console in RStudio, [3](#chapter1.xhtml_p3)
    *   console in Spyder, [7](#chapter1.xhtml_p7)
*   copy
    *   deep copy, [29](#chapter3.xhtml_p29)
    *   shallow copy, [28](#chapter3.xhtml_p28)
    *   view in Python, [27](#chapter3.xhtml_p27)

*   data frame, [97](#chapter8.xhtml_p97)
    *   data frames in Python, [100](#chapter8.xhtml_p100)
    *   data frames in R, [98](#chapter8.xhtml_p98)
*   dicts, [59](#chapter5.xhtml_p59)
*   DRY code, *see* [WET code](#index.xhtml_ieidx_51)
*   dynamic lookup, [79](#chapter6.xhtml_p79), [214](#chapter15.xhtml_p214)

*   environments in R, [68](#chapter6.xhtml_p68), [128](#chapter10.xhtml_p128)
*   escape character, [10](#chapter1.xhtml_p10), [34](#chapter3.xhtml_p34), [35](#chapter3.xhtml_p35)
*   escape sequence, [35](#chapter3.xhtml_p35)

*   factors in R, [87](#chapter7.xhtml_p87)
*   for loops, [138](#chapter11.xhtml_p138)
*   functions, [65](#chapter6.xhtml_p65)
    *   creating functions in Python, [66](#chapter6.xhtml_p66)
    *   creating functions in R, [65](#chapter6.xhtml_p65)
    *   first-class functions, [213](#chapter15.xhtml_p213)
    *   function decorators, [234](#chapter15.xhtml_p234)
    *   function factory, [72](#chapter6.xhtml_p72)
    *   functional programming, [213](#chapter15.xhtml_p213)
    *   pure functions, [213](#chapter15.xhtml_p213)

*   ggplot2, [170](#chapter13.xhtml_p170)

*   if statement
    *   if statement in Python, [137](#chapter11.xhtml_p137)
    *   if statement in R, [137](#chapter11.xhtml_p137)
*   indexing
    *   indexing Numpy arrays, [24](#chapter3.xhtml_p24)
    *   indexing Pandas data frames, [101](#chapter8.xhtml_p101)
    *   indexing Pandas series, [25](#chapter3.xhtml_p25)
    *   indexing vectors in R, [24](#chapter3.xhtml_p24)
*   integrated development (IDE)
    *   RStudio, [3](#chapter1.xhtml_p3)
*   integrated development environment (IDE), [3](#chapter1.xhtml_p3)
    *   Spyder, [3](#chapter1.xhtml_p3)

*   join, *see* [merge](#index.xhtml_ieidx_28)

*   lists
    *   lists in Python, [60](#chapter5.xhtml_p60)
    *   lists in R, [59](#chapter5.xhtml_p59)

*   Matplotlib, [175](#chapter13.xhtml_p175)
*   matrix in R, [48](#chapter4.xhtml_p48)
*   merge
    *   merging in Python, [155](#chapter12.xhtml_p155)
    *   merging in R, [153](#chapter12.xhtml_p153)
*   missing data, [30](#chapter3.xhtml_p30)
*   modules in Python, [131](#chapter10.xhtml_p131)
*   mutable in Python, [77](#chapter6.xhtml_p77), [214](#chapter15.xhtml_p214)

*   namespace in Python, [131](#chapter10.xhtml_p131), [132](#chapter10.xhtml_p132)
*   Numpy arrays in Python, [18](#chapter3.xhtml_p18), [47](#chapter4.xhtml_p47)

*   object-oriented programming, [185](#chapter14.xhtml_p185)
    *   attributes in Python, *see* data member
    *   attributes in R, [196](#chapter14.xhtml_p196)
    *   class keyword in Python, [186](#chapter14.xhtml_p186)
    *   classes in Python, [186](#chapter14.xhtml_p186)
    *   composition, [185](#chapter14.xhtml_p185)
    *   encapsulation, [186](#chapter14.xhtml_p186)
    *   generic functions in R, [195](#chapter14.xhtml_p195)
    *   implementation, [186](#chapter14.xhtml_p186)
    *   inheritance, [185](#chapter14.xhtml_p185)
    *   instance, [186](#chapter14.xhtml_p186)
    *   interface, [186](#chapter14.xhtml_p186)
    *   method dispatch in R, [196](#chapter14.xhtml_p196)
    *   methods in Python, [187](#chapter14.xhtml_p187)
    *   methods in R, [194](#chapter14.xhtml_p194), [196](#chapter14.xhtml_p196)
    *   modularity, [186](#chapter14.xhtml_p186)
    *   polymorphism, [185](#chapter14.xhtml_p185)
    *   R6 classes in R, [205](#chapter14.xhtml_p205)
    *   Reference Classes in R, [204](#chapter14.xhtml_p204)
    *   S3 classes in R, [194](#chapter14.xhtml_p194)
    *   S4 classes in R, [200](#chapter14.xhtml_p200)

*   packages
    *   packages in Python, [127](#chapter10.xhtml_p127), [131](#chapter10.xhtml_p131)
    *   packages in R, [127](#chapter10.xhtml_p127)
*   Pandas, [19](#chapter3.xhtml_p19), [60](#chapter5.xhtml_p60), [62](#chapter5.xhtml_p62), [90](#chapter7.xhtml_p90), [100](#chapter8.xhtml_p100), [119](#chapter9.xhtml_p119), [150](#chapter12.xhtml_p150), [179](#chapter13.xhtml_p179), [225](#chapter15.xhtml_p225)
*   Pandas series, [19](#chapter3.xhtml_p19)
*   pass-by-assignment, [76](#chapter6.xhtml_p76), [214](#chapter15.xhtml_p214)
*   pass-by-value, [76](#chapter6.xhtml_p76), [214](#chapter15.xhtml_p214)
*   pickling in Python, [124](#chapter9.xhtml_p124)

*   recycling, *see* [broadcasting](#index.xhtml_ieidx_3)
*   regular expressions, [33](#chapter3.xhtml_p33)

*   scope
    *   function scope in Python, [73](#chapter6.xhtml_p73)
    *   function scope in R, [70](#chapter6.xhtml_p70)
    *   LEGB in Python, [73](#chapter6.xhtml_p73)
*   script, [4](#chapter1.xhtml_p4)
    *   script in Python, [7](#chapter1.xhtml_p7)
    *   scripts in R, [4](#chapter1.xhtml_p4)
*   search path
    *   search path in Python, [131](#chapter10.xhtml_p131)
    *   search path in R, [129](#chapter10.xhtml_p129)
*   side effects, [82](#chapter6.xhtml_p82)
*   slicing, [103](#chapter8.xhtml_p103)

*   tuples in Python, [61](#chapter5.xhtml_p61), [177](#chapter13.xhtml_p177)

*   vectorization, [19](#chapter3.xhtml_p19)
    *   universal functions, [20](#chapter3.xhtml_p20)
*   vectors in R, [14](#chapter2.xhtml_p14), [17](#chapter3.xhtml_p17)

*   WET code, *see* [DRY code](#index.xhtml_ieidx_11)
*   working directory, [5](#chapter1.xhtml_p5)
    *   working directory in Python, [8](#chapter1.xhtml_p8)
    *   working directory in R, [5](#chapter1.xhtml_p5)