![](Images/cover00136.jpeg)

# DATA SCIENCE USING PYTHON: A HANDS-ON APPROACH VOLUME-2

### VENKATESH PAPPAKRISHNAN, PH.D.

*SciPy, Matplotlib, Scikit-Learn, ScraPy, BeautifulSoup, Seaborn, and Requests*
**Disclaimer:**

The advice and strategies found within may not be suitable for every situation. This work is sold with the understanding that neither the author nor the publisher is held responsible for the results accrued from the advice in this book. The speed and depth of the understanding of the topics and modules presented here depends on the reader’s experience in the coding language and commitment towards learning, neither the author nor the publisher can be held responsible.

Copyright © 2022 Venkatesh Pappakrishnan. All rights reserved.

*No part of this publication may be reproduced, distributed, or transmitted in any form or by any means, including photocopying, recording, or other electronic or mechanical methods, without prior written permission of the publisher, except in the case of brief quotations embodied in reviews and certain other non-commercial uses permitted by copyright law.*

ISBN-13: 978-1-959084-10-5

Please contact the author at *pappakrishnan.venkatesh@gmail.com* https://medium.com/@venkatesh.pappakrishnan
https://www.linkedin.com/in/venkateshpappakrishnan/ https://twitter.com/VPappakrishnan

*To future data scientists and data engineers*

# Table of Contents

[PREFACE ..........................................................................................................................................................8](#part0000.xhtml_link0)
[ACKNOWLEDGEMENTS ....................................................................................................................................9](#part0000.xhtml_link1)
[AUTHOR BIOGRAPHY.....................................................................................................................................10](#part0000.xhtml_link2)
[INTRODUCTION .............................................................................................................................................11](#part0000.xhtml_link3)
[SCIPY .............................................................................................................................................................12](#part0000.xhtml_link4)

[S CIPY ORGANIZATION............................................................................................................................................ 12](#part0000.xhtml_link5)
[1.1 SCIPY CONSTANTS](#part0000.xhtml_link6)[........................................................................................................................................... 13](#part0000.xhtml_link6)
[*1.1.1 Constants in SciPy............................................................................................................................... 13*](#part0000.xhtml_link7)
[Physical Constants: ..................................................................................................................................................14](#part0000.xhtml_link8)
[1.2 SCIPY OPTIMIZERS](#part0000.xhtml_link9) [.......................................................................................................................................... 15](#part0000.xhtml_link9)
*[1.2.1 Optimizers in SciPy ............................................................................................................................. 15](#part0000.xhtml_link10)
[1.2.2 Optimizers in SciPy ............................................................................................................................. 16](#part0000.xhtml_link11)
[1.2.3 Roots of an Equation .......................................................................................................................... 16](#part0000.xhtml_link12)
[1.2.4 Minimizing a Function ........................................................................................................................ 16](#part0000.xhtml_link13)*
[Finding Minima ........................................................................................................................................................16](#part0000.xhtml_link14)
[1.3 SCIPY SPARSE DATA](#part0000.xhtml_link15) [........................................................................................................................................ 17](#part0000.xhtml_link15)
*[1.3.1 What is Spares Data? ......................................................................................................................... 17](#part0000.xhtml_link16)
[1.3.2 Working with Spares Data ................................................................................................................. 17](#part0000.xhtml_link17)
[1.3.3 Creating a CSR Matrix ........................................................................................................................ 18](#part0000.xhtml_link18)
[1.3.4 Sparse Matrix Methods ...................................................................................................................... 18](#part0000.xhtml_link19)*
[1.4 SCIPY GRAPH](#part0000.xhtml_link20)[................................................................................................................................................. 19](#part0000.xhtml_link20)
*[1.4.1 Working with Graphs ......................................................................................................................... 19](#part0000.xhtml_link21)
[1.4.2 Adjacency Matrix................................................................................................................................ 19](#part0000.xhtml_link22)*
[Connected Components ..........................................................................................................................................21](#part0000.xhtml_link23)
[Dijkstra .....................................................................................................................................................................21](#part0000.xhtml_link24)
[Depth First Order .....................................................................................................................................................21](#part0000.xhtml_link25)
[Breadth First Order ..................................................................................................................................................21](#part0000.xhtml_link26)
[1.5 SCIPY SPATIAL DATA](#part0000.xhtml_link27)[........................................................................................................................................ 22](#part0000.xhtml_link27)
*[1.5.1 Working with Spatial Data ................................................................................................................. 22](#part0000.xhtml_link28)
[1.5.2 Triangulation ...................................................................................................................................... 22](#part0000.xhtml_link29)
[1.5.3 Convex Hull......................................................................................................................................... 23](#part0000.xhtml_link30)
[1.5.4 Distance Matrix .................................................................................................................................. 25](#part0000.xhtml_link31)
[1.6.1 Working with Matlab Arrays .............................................................................................................. 25](#part0000.xhtml_link32)
[1.6.2 Exporting Data in Matlab Format ...................................................................................................... 25](#part0000.xhtml_link33)
[1.6.3 Import Data from Matlab Format ...................................................................................................... 26](#part0000.xhtml_link34)*
[1.7 SCIPY INTERPOLATION](#part0000.xhtml_link35)[...................................................................................................................................... 27](#part0000.xhtml_link35)
*[1.7.1 What is Interpolation? ....................................................................................................................... 27](#part0000.xhtml_link36)
[1.7.2 How to Implement it in SciPy?............................................................................................................ 27](#part0000.xhtml_link37)
[1.7.2.1 1D Interpolation .............................................................................................................................. 27](#part0000.xhtml_link38)
[1.7.2.2 Spline Interpolation ......................................................................................................................... 27](#part0000.xhtml_link39)
[1.7.2.3 Interpolation with Radial Basis Function......................................................................................... 28](#part0000.xhtml_link40)
[1.7.3 SciPy Statistical Significance Tests...................................................................................................... 29](#part0000.xhtml_link41)*

[**MATPLOTLIB ..................................................................................................................................................30**](#part0000.xhtml_link42)

[2.1 INSTALLATION OF MATPLOTLIB .......................................................................................................................... 30](#part0000.xhtml_link43)
[2.2 IMPORT MATPLOTLIB....................................................................................................................................... 31](#part0000.xhtml_link44)
[2.3 PLOT GRAPHS](#part0000.xhtml_link45)[................................................................................................................................................. 31](#part0000.xhtml_link45)
*[2.3.1 Pyplot ................................................................................................................................................. 31](#part0000.xhtml_link46)
[2.3.2 Plotting............................................................................................................................................... 32](#part0000.xhtml_link47)*
[2.3.2.1 Plotting with line ..........................................................................................................................................32](#part0000.xhtml_link48)
[2.3.2.2 Plotting without line.....................................................................................................................................33](#part0000.xhtml_link49)
[2.3.2.3 Multiple Points .............................................................................................................................................34](#part0000.xhtml_link50)

 [*2.3.3 Markers .............................................................................................................................................. 35*](#part0000.xhtml_link51)
[2.3.3.1 Line Reference .............................................................................................................................................36](#part0000.xhtml_link52)
[2.3.3.2 Color Reference............................................................................................................................................36](#part0000.xhtml_link53)
[2.3.3.3 Marker Size ..................................................................................................................................................37](#part0000.xhtml_link54)
2.3.3.4 Marker Color ................................................................................................................................................37
[2.3.3.4 Marker Color ................................................................................................................................................37](#part0000.xhtml_link55)
[*2.3.4 Line ..................................................................................................................................................... 38*](#part0000.xhtml_link56)
[2.3.4.1 Shorter Syntax..............................................................................................................................................38](#part0000.xhtml_link57)
[2.3.4.1 Line Styles ....................................................................................................................................................39](#part0000.xhtml_link58)
[*2.3.5 Adding Grid Lines ............................................................................................................................... 39*](#part0000.xhtml_link59)
[2.3.5.2 Set Line Properties for the Grid....................................................................................................................40](#part0000.xhtml_link60)
[*2.3.6 Scatter ................................................................................................................................................ 41*](#part0000.xhtml_link61)
[2.3.6.2 Compare Plots..............................................................................................................................................42](#part0000.xhtml_link62)
[2.3.6.3 ColorMap .....................................................................................................................................................43](#part0000.xhtml_link63)
[2.3.6.4 How to use ColorMap ..................................................................................................................................43](#part0000.xhtml_link64)
[2.3.6.5 Size ...............................................................................................................................................................45](#part0000.xhtml_link65)
[*2.3.7 Bars .................................................................................................................................................... 46*](#part0000.xhtml_link66)
[2.3.7.2 Horizontal Bars.............................................................................................................................................47](#part0000.xhtml_link67)
[2.3.7.3 Change Color................................................................................................................................................47](#part0000.xhtml_link68)
[*2.3.8 Histograms ......................................................................................................................................... 48*](#part0000.xhtml_link69)
[2.3.8.1 Create a Histogram ......................................................................................................................................49](#part0000.xhtml_link70)
*[2.3.9 Pie Charts ........................................................................................................................................... 50](#part0000.xhtml_link71)
.................................................................................................................................................................... 50*
[2.3.9.2 Labels ...........................................................................................................................................................50](#part0000.xhtml_link72)
[2.3.9.3 Explode.........................................................................................................................................................51](#part0000.xhtml_link73) 

[**SCIKIT LEARN .................................................................................................................................................52**](#part0000.xhtml_link74)

[3.1 DATASET LOADING.......................................................................................................................................... 53](#part0000.xhtml_link75)
[3.2 SPLITTING THE DATASET.................................................................................................................................... 54](#part0000.xhtml_link76)
[3.3 TRAIN THE MODEL .......................................................................................................................................... 55](#part0000.xhtml_link77)
[3.4 MODEL PERSISTENCE....................................................................................................................................... 56](#part0000.xhtml_link78)
[3.5 PREPROCESSING THE DATA](#part0000.xhtml_link79) [............................................................................................................................... 56](#part0000.xhtml_link79)
*[3.5.1 Binarization ........................................................................................................................................ 56](#part0000.xhtml_link80)
[3.5.2 Mean Removal..................................................................................................................................... 57](#part0000.xhtml_link81)
[3.5.3 Scaling ................................................................................................................................................ 58](#part0000.xhtml_link82)
[3.6.1 L1 Normalization ................................................................................................................................ 58](#part0000.xhtml_link83)
[3.6.2 L2 Normalization ................................................................................................................................ 59](#part0000.xhtml_link84)*
[3.7 DATA REPRESENTATION](#part0000.xhtml_link85)[.................................................................................................................................... 60](#part0000.xhtml_link85)
[*3.7.1 Data as Table ..................................................................................................................................... 60*](#part0000.xhtml_link86)
[3.8 SUPERVISED ALGORITHMS IN SCIKIT-LEARN.......................................................................................................... 62](#part0000.xhtml_link87)
[3.9 UNSUPERVISED ALGORITHMS INSCIKIT-LEARN...................................................................................................... 62](#part0000.xhtml_link88)

[**SCRAPY ..........................................................................................................................................................63**](#part0000.xhtml_link89)

[4.1 FEATURES OF SCRAPY....................................................................................................................................... 63](#part0000.xhtml_link90)
[4.2 SCRAPY SPIDER](#part0000.xhtml_link91)[............................................................................................................................................... 63](#part0000.xhtml_link91)
*[4.3.1 Constructing Selectors........................................................................................................................ 64](#part0000.xhtml_link92)
[4.3.2 Using Selectors ................................................................................................................................... 65](#part0000.xhtml_link93)
[4.3.3 Nesting Selectors................................................................................................................................ 65](#part0000.xhtml_link94)
[4.3.4 Selectors Using Regular Expressions .................................................................................................. 65](#part0000.xhtml_link95)*
[4.4 SCRAPY SELECTORS](#part0000.xhtml_link96)[.......................................................................................................................................... 66](#part0000.xhtml_link96)
[*4.4.1 Built-in Link Extractor's Reference...................................................................................................... 66*](#part0000.xhtml_link97)
[4.5 SCRAPY REQUESTS AND RESPONSES](#part0000.xhtml_link98)[.................................................................................................................... 67](#part0000.xhtml_link98)
[Passing Additional Data to Callback Functions.........................................................................................................67](#part0000.xhtml_link99)

[**BEAUTIFUL SOUP ...........................................................................................................................................68**](#part0000.xhtml_link100)

[5.1 WHAT IS WEB SCRAPING?................................................................................................................................ 68](#part0000.xhtml_link101)
[5.2 WHY WEB SCRAPING?..................................................................................................................................... 68](#part0000.xhtml_link102)
[5.3 CHALLENGES OF WEB SCRAPING........................................................................................................................ 69](#part0000.xhtml_link103)
[5.4 SCRAPING WITH BEAUTIFULSOUP](#part0000.xhtml_link104)[....................................................................................................................... 69](#part0000.xhtml_link104)
*[5.4.1 Find Elements by ID ............................................................................................................................ 70](#part0000.xhtml_link105)
[5.4.2 Find Elements by HTML Class Name .................................................................................................. 71](#part0000.xhtml_link106)
[5.4.3 Extract Text from HTML Elements...................................................................................................... 72](#part0000.xhtml_link107)
[5.4.4 Find Elements by Class Name and Text Content ................................................................................ 73](#part0000.xhtml_link108)
[5.4.5 Pass a Function to a Beautiful Soup Method...................................................................................... 73](#part0000.xhtml_link109)
[5.4.6 Access Parent Elements...................................................................................................................... 74](#part0000.xhtml_link110)
[5.4.7 Extract Attributes from HTML Elements............................................................................................. 76](#part0000.xhtml_link111)*

[**PYTEST ...........................................................................................................................................................78**](#part0000.xhtml_link112)

[6.1 INSTALLING PYTEST.......................................................................................................................................... 78](#part0000.xhtml_link113)
[6.2 FEATURES OF PYTEST](#part0000.xhtml_link114)[........................................................................................................................................ 78](#part0000.xhtml_link114)
*[6.2.1 Less Boilerplate .................................................................................................................................. 79](#part0000.xhtml_link115)
[6.2.2 Nicer Output....................................................................................................................................... 81](#part0000.xhtml_link116)
[6.2.3 Less to Learn....................................................................................................................................... 83](#part0000.xhtml_link117)*
[6.3 CATEGORIZING TESTS....................................................................................................................................... 86](#part0000.xhtml_link118)
[6.4 PARAMETRIZATION: COMBINING TESTS............................................................................................................... 87](#part0000.xhtml_link119)
[6.5 DURATIONS REPORTS: FIGHTING SLOW TESTS ...................................................................................................... 89](#part0000.xhtml_link120)
[6.6 USEFUL PYTEST PLUGINS](#part0000.xhtml_link121)[................................................................................................................................... 90](#part0000.xhtml_link121)
*[6.6.1 pytest-randomly ................................................................................................................................. 90](#part0000.xhtml_link122)
[6.6.2 pytest-cov ........................................................................................................................................... 90](#part0000.xhtml_link123)
[6.6.3 pytest-django ..................................................................................................................................... 90](#part0000.xhtml_link124)
[6.6.4 pytest-bdd .......................................................................................................................................... 91](#part0000.xhtml_link125)*

[**REQUESTS ......................................................................................................................................................92**](#part0000.xhtml_link126)

[7.1 INSTALLING REQUESTS...................................................................................................................................... 92](#part0000.xhtml_link127)
[7.2 THE GET REQUEST.......................................................................................................................................... 93](#part0000.xhtml_link128)
[7.3 THE RESPONSE](#part0000.xhtml_link129) [............................................................................................................................................... 93](#part0000.xhtml_link129)
*[7.3.1 Status Codes ....................................................................................................................................... 94](#part0000.xhtml_link130)
[7.3.2 Content............................................................................................................................................... 95](#part0000.xhtml_link131)
[7.3.3 Headers .............................................................................................................................................. 97](#part0000.xhtml_link132)*
[7.4 QUERY STRING PARAMETERS............................................................................................................................. 97](#part0000.xhtml_link133)
[7.5 REQUEST HEADERS.......................................................................................................................................... 98](#part0000.xhtml_link134)
[7.6 OTHER HTTP METHODS .................................................................................................................................. 99](#part0000.xhtml_link135)
[7.7 THE MESSAGE BODY...................................................................................................................................... 100](#part0000.xhtml_link136)
[7.8 INSPECTING YOUR REQUEST............................................................................................................................ 101](#part0000.xhtml_link137)
[7.9 AUTHENTICATION.......................................................................................................................................... 101](#part0000.xhtml_link138)
[7.10 SSL CERTIFICATE VERIFICATION ..................................................................................................................... 103](#part0000.xhtml_link139)
[7.11 PERFORMANCE](#part0000.xhtml_link140)[........................................................................................................................................... 103](#part0000.xhtml_link140)
[Timeouts ................................................................................................................................................................103](#part0000.xhtml_link141)
[The Session Object .................................................................................................................................................105](#part0000.xhtml_link142)
[Max Retries ............................................................................................................................................................105](#part0000.xhtml_link143)

[**SEABORN .....................................................................................................................................................107**](#part0000.xhtml_link144)

[8.1 FEATURES OF SEABORN.................................................................................................................................. 107](#part0000.xhtml_link145)
[8.2 INSTALLING SEABORN..................................................................................................................................... 107](#part0000.xhtml_link146)
[8.3 IMPORTING LIBRARIES.................................................................................................................................... 107](#part0000.xhtml_link147)
[8.4 IMPORTING DATASET](#part0000.xhtml_link148)[..................................................................................................................................... 108](#part0000.xhtml_link148)
[*8.4.1 Importing Dataset as Pandas DataFrame ........................................................................................ 108*](#part0000.xhtml_link149)
[8.5 FIGURE AESTHETICS](#part0000.xhtml_link150)[....................................................................................................................................... 109](#part0000.xhtml_link150)
*[8.5.1 Seaborn Figure Styles ....................................................................................................................... 111](#part0000.xhtml_link151)
[8.5.2 Removing Axes Spines ...................................................................................................................... 112](#part0000.xhtml_link152)
[8.5.3 Overriding the Elements................................................................................................................... 113](#part0000.xhtml_link153)*
[8.6 HISTOGRAM](#part0000.xhtml_link154)[................................................................................................................................................. 116](#part0000.xhtml_link154)
*[8.7.2 Fitting Parametric Distribution......................................................................................................... 119](XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX)
8.7.4 Hexbin Plot ....................................................................................................................................... 120*
8.8 HEXBIN PLOT ............................................................................................................................................... 121

*8.9.1 stripplot().......................................................................................................................................... 122
8.9.2 swarmplot() ...................................................................................................................................... 124*
8.10 STATISTICAL ESTIMATION.............................................................................................................................. 124
*8.10.1 Bar Plot........................................................................................................................................... 125*
8.10 POINT PLOTS.............................................................................................................................................. 127

**CONCLUSION ...............................................................................................................................................128**

# Preface

Python is one of the most used high-level programming languages among data scientists both for developing proof-of-concepts and deploying in production systems. Python is gaining popularity and has been adopted by an increasing number of data scientists.

This is a two-part book on python with focus on data analysis and modeling for data scientists. The first volume was initially released under the series name of *Python for Aspiring Data Scientists: A Hands-on Approach* and later changed it to *Python for Data Science: A Hands-on Approach*. The *Volume-2* of the *Python for Data Science: A Hands-on Approach* series. Just like the first volume, I have written this book in such a way that it is easily digestible for all readers. In the second volume, I have covered more important modules that I consider are important which are also the module that I use every single day for my data analysis and ML modeling. Each chapter is presented with a module and numerous examples or hands-on code for practice.

The chapters are independent, and the readers are flexible to read any chapter and practice. The chapters also contain plenty of useful visualizations for each of the examples presented.
Please feel free to reach out to me if you need any help.
Good luck!!
Venkatesh Pappakrishnan

Please contact the author at *pappakrishnan.venkatesh@gmail.com* https://medium.com/@venkatesh.pappakrishnan
https://www.linkedin.com/in/venkateshpappakrishnan/ https://twitter.com/VPappakrishnan

# **Acknowledgements**

I would like to thank the experts who have written a book or published a website or simply made contributions in python for data science that are publicly available.

# **Author Biography**

Venkatesh Pappakrishnan has a Ph.D. in Physics, M.S. in Applied Physics, and M.S. in Electrical Engineering. He has over 14 years of experience in analytical modeling and numerical algorithms including 8 years of professional experience leading several critical projects involving or saving millions of dollars.

Venkatesh is passionate about writing and teaching, especially to young data scientists, and has written many high-impact articles and books including *Data Science Using Python: A Hands-On Approach* (previously *Python for Aspiring Data Scientists*), *Essential SQL Skills for Data Scientists and Data Engineers: Hands-on Approach and Crack the Interview: For Data Scientists and Machine Learning Engineers-Questions and Answers.* His specializations include physics, algorithms, computer programming, electrical engineering, IoT, and cloud security. On algorithms, his expertise includes machine learning, numerical algorithms, time series analysis, anomaly detection, and recommendation systems. Venkatesh is also an active reviewer of peer-reviewed journals in both data science and physics and served as session chair in conferences. He has given multiple invited talks on data science and physics and received numerous invitations to write books and teach courses in data science and computer programming.

# **INTRODUCTION**

In the volume-1 of the series Python for Data Science: A Hands-on Approach, we have covered the basics of Python including the data structures and important modules for data science such as NumPy and Pandas in detail with plenty of examples and visualizations.

In the second part of the series, volume 2, we will be covering the rest of the important modules for data science. These are the modules that are commonly used among the data scientists on a daily basis.

At the end of the book, you should be able to:

1\. Familiar with **SciPy** module for applying suitable mathematical functions for your project
2\. Able to create visualizations using **Matplotlib** and **Seaborn** with ease
3\. Understand the scope of **Scikit-learn** module and how it can be used to build machine learning models
4\. Skilled at high level web crawling and scraping using **Scrapy** and **BeautifulSoup** and
5\. Ability to make different types of API requests through **Requests** module.

# **SCIPY**

SciPy stands for Scientific Python. It is a collection of mathematical algorithms and convenience functions that uses NumPy underneath. It adds significant power to the interactive Python session by providing the user with high-level commands and classes for manipulating and visualizing data. SciPy helps in developing sophisticated programs and specialized applications. Scientific applications can benefit from the development of additional modules in numerous niches of the software landscape by developers across the world. Everything from parallel programming to web and database subroutines and classes has been made available to the programmer. All of this power is available in addition to the mathematical libraries in SciPy.
A multidimensional array provided by the NumPy module is the basic data structure used by SciPy. NumPy provides some functions for Linear Algebra, Fourier Transforms, and Random Number Generation, but not with the generality of the equivalent functions in SciPy.

SciPy is organized into sub-packages covering different scientific computing domains. I have categorized it into 7 different sub-modules.

1\. SciPy Constants
2\. SciPy Optimizers
3\. SciPy Sparse Data
4\. SciPy Graphs
5\. SciPy Spatial Data
6\. SciPy Matlab Arrays
7\. SciPy Interpolation

## **SciPy Organization**

SciPy is organized into sub-packages covering different scientific computing domains. These are summarized below:

cluster - Clustering algorithms
constants - Physical and mathematical constants
fftpack - Fast Fourier Transform routines
integrate - Integration and ordinary differential equation solvers interpolate - Interpolation and smoothing splines
io - Input and Output
linalg - Linear algebra
ndimage - N-dimensional image processing
odr - Orthogonal distance regression
optimize - Optimization and root-finding routines signal - Signal processing
sparse - Sparse matrices and associated routines spatial - Spatial data structures and algorithms special - Special functions
stats - Statistical distributions and functions

## 1.1 SciPy Constants

### 1.1.1 Constants in SciPy

The SciPy constants package provides various constants which are used in various mathematical and scientific functions. These constants can be highly helpful when you are working with Data Science projects. Before using the constants we have to import the required constant and use them as needed. Let us see how these constant variables are imported and used.

In [340]: from scipy import constants print(constants.pi)
Out [340]: 3.141592653589793
A list of all units under the constants module can be seen using the dir() function.
In [341]: from scipy import constants print(dir(constants))
Out [341]: [Avogadro', 'Boltzmann', 'Btu', 'Btu_IT',........]
Following is the list of available constants in SciPy: **Mathematical Constants:**
pi - pi
golden - Golden Ratio
**Physical Constants:**

c - Speed of light in vacuum
speed_of_light - Speed of light in vacuum h - Planck constant
Planck - Planck constant h
G Newton’s gravitational constant
e - Elementary charge
R - Molar gas constant
Avogadro - Avogadro constant
k - Boltzmann's constant
electron_mass OR m_e - electronic mass proton_mass OR m_p - Proton mass neutron_massn OR m_n - Neutron mass

### 1.1.2 Constant Units

The units are placed under the following categories:
Metric, Binary, Mass, Angle, Time, Length, Pressure, Volume, Speed, Temperature, Energy, and PowerForce.
Following are some of the Units in SciPy
In [342]: from scipy import constants
constants.giga #1000000000.0
constants.mega #1000000.0
constants.kilo #1000.0
constants.hecto #100.0
constants.deci #0.1
constants.centi #0.01
constants.milli #0.001
constants.micro #1e-06

### 1.1.3 Other Important Constants

gram - 0.001 kg
atomic mass - Atomic mass constant degree - Degree in radians
minute - One minute in seconds day - One day in seconds
inch - One inch in meters
micron - One micron in meters
light_year - One light-year in meters
atm - Standard atmosphere in pascals
acre - One acre in square meters
liter - One liter in cubic meters
gallon - One gallon in cubic meters
kmh - Kilometers per hour in meters per seconds degree_Fahrenheit - One Fahrenheit in kelvins

SciPy has dozens of others constants which are hard to remember. To get the fit key of a specific person we can usescipy.constants.find() method.
Example:
In [343]: from scipy import constants

res = scipy.constants.physical_constants ["alpha particle mass"]
print(res)

The above program will generate the following output, which is a list of keywords.

 Out [343]: [
'alpha particle mass',
'alpha particle mass energy equivalent', 'alpha particle mass energy equivalent in MeV', 'alpha particle mass in u',
'electron to alpha particle mass ratio' 

]

## 1.2 SciPy Optimizers

### 1.2.1 Optimizers in SciPy

In SciPy, Optimizers are a set of procedures that either find the minimum value of a function or the root of an equation. The scipy.optimize package provides a number of commonly used optimization algorithms such as,

• Unconstrained and constrained minimization of multivariate scalar functions.
• Global optimization routines.
• Least-squares minimization and curve fitting algorithms.
• Scalar univariate functions minimizers and root finders.
• Multivariate equation system solvers using a variety of algorithms.

### **1.2.2 Optimizers in SciPy**

Essentially, all the Machine Learning algorithms are nothing more than some complex equations that need to be minimized with the help of given data.

### **1.2.3 Roots of an Equation**

Numpy has several functions in finding roots, like finding roots for polynomials and linear equations. But it can not find roots for non-linear equations, Let us learn how to find roots using SciPy.
We can use SciPy's optimze.root function to find roots.
Example:
In [344]: from scipy.optimize import root

from math import cos
def eqn(x):
return x + cos(x) myroot = root(eqn, 0) print(myroot.x)
Out [344]: [-0.73908513]

### **1.2.4 Minimizing a Function**

In this context, a function represents a curve. Curves have 2 points. high points and low points. The high points are called *maxima* and the low points are called *minima*.
Here, the highest point in the whole curve is called *global maxima*, whereas the rest of the curves are called *local maxima*.
Similarly, the lowest point in whole curve is called *global minima*, and the rest of the curves are called *local minima*.

**Finding Minima**
In [345]: from scipy.optimize import minimize def eqn(x):
return x**2 + x + 2 mymin = minimize(eqn, 0, method='BFGS') print(mymin)
Out [345]: fun: 1.75
hess_inv: array([[ 0.50000001]])
jac: array([ 0.])

 message: 'Optimization terminated successfully.' nfev: 12
nit: 2

njev: 4
status: 0
success: True 

x: array([-0.50000001])

## 1.3 SciPy Sparse Data

### 1.3.1 What is Spares Data?

A variable with sparse data is one in which a relatively high percentage of the variable's cells do not contain actual data. Such "empty," or NA, values take up storage space in the file. In simple words, Sparse data is data that has mostly unused elements which are elements that don't carry any information.
Example
[1, 0, 2, 0, 0, 3, 0, 0, 0, 0, 0, 0]
Here the above list is a data set where most of the item values are zero. Hence it is known as a Sparse Data.

### **1.3.2 Working with Spares Data**

SciPy provides tools for creating sparse matrices using multiple data structures, as well as tools for converting a dense matrix to a sparse matrix. It has a module, scipy.sparse that provides functions to deal with sparse data.

Primarily used types of sparse matrices are:
CSC - Compressed Sparse Column.
CSC is used for efficient arithmetic, fast column slicing. CSR - Compressed Sparse Row.
CSR is used for fast row slicing, faster matrix vector products

### **1.3.3 Creating a CSR Matrix**

We can create a Compressed Sparse Row matrix by passing an array into function scipy.sparse.csr_matrix() as shown below.
In [346]: import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([0, 0, 0, 0, 0, 1, 1, 0, 2]) print(csr_matrix(arr))

 Out [346]: (0, 5) 1
(0, 6) 1
(0, 8) 2 

### **1.3.4 Sparse Matrix Methods**

There are several methods in SciPy to work with Sparse data. Some are mentioned here;
Viewing stored data (not the zero items) with the data property:

 In [347]: import numpy as np
from scipy.sparse import csr_matrix
arr = np.array([[0, 0, 0], [0, 0, 1], [1, 0, 2]]) 

print(csr_matrix(arr))
Out [347]: [1 1 2]
▪ Counting nonzeros with the count_nonzero() method: In [348]: print(csr_matrix(arr).count_nonzero())
Out [348]: 3
▪ Removing zero-entries from the matrix with the eliminate_zeros() method:

 In [349]: mat = csr_matrix(arr)
mat.eliminate_zeros()
print(mat)

Out [349]: (1, 2) 1
(2, 0) 1
(2, 2) 2 

▪ Eliminating duplicate entries with the sum_duplicates() method:

 In [350]: mat = csr_matrix(arr)
mat.sum_duplicates()
print(mat)

Out [350]: (1, 2) 1
(2, 0) 1
(2, 2) 2 

▪ Converting from CSR to CSC with the tocsc() method: In [350]: newarr = csr_matrix(arr).tocsc() print(newarr)

 Out [350]: (2, 0) 1
(1, 2) 1
(2, 2) 2 

## 1.4 SciPy Graph

### 1.4.1 Working with Graphs

A Graph is a non-linear data structure consisting of nodes and edges. The nodes are sometimes also referred to as vertices and edges. Graphs are an essential data structure. SciPy provides a module scipy.sparse.csgraph for working with graph data structures.

### **1.4.2 Adjacency Matrix**

An adjacency matrix is a square matrix used to represent a finite graph. The elements of the matrix indicate whether pairs of vertices are adjacent or not in the graph. Adjacency matrix is a nxn matrix where n is the number of elements in a graph. And the values represent the connection between the elements.

![](Images/image00096.gif)*Figure 1.1 Adjacency Matrix*

For a graph like this, with elements A, B, and C, the connections are: *A & B* are connected with weight 1.
*A & C* are connected with weight 2.
*C & B* is not connected.

The Adjacency Matrix would look like this:
A B C
A:[0 1 2]
B:[1 0 0]
C:[2 0 0]

Here are some of the most used methods for working with adjacency matrices: First, let's import some of the common modules.
In [351]: import numpy as np
from scipy.sparse import csr_matrix

 arr = np.array([
[0, 1, 2],
[1, 0, 0],
[2, 0, 0] 

])
newarr = csr_matrix(arr)
**Connected Components**
Find all of the connected components with the connected_components() method.
In [352]: from scipy.sparse.csgraph import connected_components print(connected_components(newarr))
Out [352]: (1, array([0, 0, 0], dtype=int32))
**Dijkstra**
Use the dijkstra method to find the shortest path in a graph from one element to another.

 In [353]: from scipy.sparse.csgraph import dijkstra print(dijkstra(newarr,
return_predecessors=True, indices=0)) 

Out [353]: (array([ 0., 1., 2.]), array([-9999, 0, 0], dtype=int32))

**Depth First Order**
The depth_first_order() method returns a depth-first traversal from a node. This function takes the following arguments:

● the graph.
● the starting element to traverse the graph from.
In [354]: from scipy.sparse.csgraph import depth_first_order

 arr = np.array([ [0, 1, 0, 1], [1, 1, 1, 1], [2, 1, 1, 0], [0, 1, 0, 1]
]) 

newarr = csr_matrix(arr)
print(depth_first_order(newarr, 1))
Out [354]: (array([1, 0, 3, 2], dtype=int32), array([1, -9999, 1, 0], dtype=int32))
**Breadth First Order**
The breadth_first_order() method returns a breadth-first traversal from a node.

This function takes the following arguments:
• the graph.
• the starting element to traverse the graph from.

 In [355]: from scipy.sparse.csgraph import breadth_first_order arr = np.array([
[0, 1, 0, 1],
[1, 1, 1, 1],
[2, 1, 1, 0],
[0, 1, 0, 1]
]) 

newarr = csr_matrix(arr)
print(breadth_first_order(newarr, 1))
Out [355]: (array([1, 0, 2, 3], dtype=int32), array([1, -9999, 1, 1], dtype=int32))

## 1.5 SciPy Spatial Data

### 1.5.1 Working with Spatial Data

Spatial data, unlike tabular data, have all observations related spatially to one another. It refers to data that is represented in a geometric space. E.g., points on a coordinate system. We deal with spatial data problems on several tasks, like finding if a point is inside a boundary or not. SciPy provides a module scipy.spatial, which has functions for working with spatial data.

### **1.5.2 Triangulation**

A Triangulation of a polygon is to divide the polygon into multiple triangles with which we can compute an area of the polygon. A Triangulation with points means creating a surface composed of triangles in which all of the given points are on at least one vertex of any triangle on the surface. One method to generate these triangulations through points is the Delaunay() Triangulation.
Create a triangulation from the following points:
In [356]: import numpy as np

from scipy.spatial import Delaunay import matplotlib.pyplot as plt

 points = np.array([
[2, 4],[3, 4],[3, 0],[2, 2],[4, 1] ]) 

simplices = Delaunay(points).simplices
plt.triplot(points[:, 0], points[:, 1], simplices) plt.scatter(points[:, 0], points[:, 1], color='r')
plt.show()
Out [356]:
![](Images/image00097.jpeg)*Figure 1.2 Triangulation*

### **1.5.3 Convex Hull**

The convex hull of a simple polygon encloses the given polygon and is partitioned by it into regions, one of which is the polygon itself. The other regions, bounded by a polygonal chain of the polygon and a single convex hull edge, are called pockets. We can use the ConvexHull() method to create a Convex Hull.

 In [357]: import numpy as np
from scipy.spatial import ConvexHull import matplotlib.pyplot as plt

points = np.array([ [2, 4],
[3, 4],
[3, 0],
[2, 2],
[4, 1],
[1, 2],
[5, 0],
[3, 1],
[1, 2],
[0, 2] 

])
hull = ConvexHull(points) hull_points = hull.simplices
plt.scatter(points[:,0], points[:,1])
for simplex in hull_points:
plt.plot(points[simplex,0], points[simplex,1], 'k')
plt.show()
Out [357]: ![](Images/image00098.gif)*Figure 1.3 Convex Hull*

### **1.5.4 Distance Matrix**

A distance matrix is a square matrix (two-dimensional array) containing the distances, taken pairwise, between the elements of a set. There are many Distance Metrics used to find various types of distances between two points in data science, Euclidean distance, cosine distance etc. The distance between two vectors may not only be the length of straight line between them, it can also be the angle between them from origin, or number of unit steps required etc. Many of the Machine Learning algorithm's performance depends greatly on distance metrices. E.g., "K Nearest Neighbors", or "K Means" etc.
Some of the Distance Metrices are:

• Euclidean Distance
• City block Distance (Manhattan Distance)
• Cosine Distance
• Hamming Distance

## 1.6 SciPy Matlab Arrays

### **1.6.1 Working with Matlab Arrays**

As we studied previously, NumPy provides us with methods to persist the data in readable formats for Python. But SciPy provides us with interoperability with Matlab as well. It has a module scipy.io, which has functions for working with Matlab arrays.

### **1.6.2 Exporting Data in Matlab Format**

The savemat() function allows us to export data in Matlab format.
The method takes the following parameters:
**filename** - the file name for saving data.
**mdict** - a dictionary containing the data.
**do_compression** - a boolean value that specifies whether to compress the result or not. Default value is set to False.

In [358]: from scipy import io
import numpy as np
arr = np.arange(10)
io.savemat('arr.mat', {"vec": arr})

The example above saves a file name **"arr.mat"** on your computer.

### **1.6.3 Import Data from Matlab Format**

The loadmat() function allows us to import data from a Matlab file.
The function takes one required parameter:
**filename** - the file name of the saved data.
It will return a structured array whose keys are the variable names, and the corresponding values are the variable values.

In [359]: from scipy import io import numpy as np
arr = np.array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9,])
# Export:
io.savemat('arr.mat', {"vec": arr})
# Import:
mydata = io.loadmat('arr.mat')
print(mydata)
Out [359]: {
'__header__': b'MATLAB 5.0 MAT-file

 Platform: nt, Created on: Tue Sep 22 13:12:32 2020', '__version__': '1.0',
'__globals__': [],
'vec': array([[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]]) 

}
We can use the variable name "**vec**" to display only the array from the matlab data
In [360]: ...
print(mydata['vec']) Out [360]: [[0 1 2 3 4 5 6 7 8 9]]

## 1.7 SciPy Interpolation

### 1.7.1 What is Interpolation?

Interpolation is a method for generating points between given points. For example: for points 1 and 2, we may interpolate and find points 1.33 and 1.66\. Interpolation has many usage, in Machine Learning we often deal with missing data in a dataset, interpolation is often used to substitute those values.
This method of filling values is called imputation. Apart from imputation, interpolation is often used where we need to smooth the discrete points in a dataset.

### **1.7.2 How to Implement it in SciPy?**

SciPy provides us with a module called scipy.interpolate which has many functions to deal with interpolation:

### **1.7.2.1 1D Interpolation**

The function interp1d() is used to interpolate a distribution with 1 variable.
It takes x and y points and returns a callable function that can be called with new x and returns corresponding y.

For given xs and ys interpolate values from 2.1, 2.2... to 2.9: In [361]: from scipy.interpolate import interp1d import numpy as np
xs = np.arange(10) ys = 2*xs + 1

 interp_func = interp1d(xs, ys)
newarr = interp_func(np.arange(2.1, 3, 0.1)) print(newarr) 

Out [361]: [5.2 5.4 5.6 5.8 6\. 6.2 6.4 6.6 6.8]

### **1.7.2.2 Spline Interpolation**

In 1D interpolation the points are fitted for a single curve whereas in Spline interpolation the points are fitted against a piecewise function defined with polynomials called splines. The UnivariateSpline() function takes xs and ys and produce a callable function that can be called with new xs
**Piecewise function**: A function that has different definition for different ranges. Find univariate spline interpolation for 2.1, 2.2... 2.9 for the following non linear points:

In [362]: from scipy.interpolate import UnivariateSpline import numpy as np
xs = np.arange(10)
ys = xs**2 + np.sin(xs) + 1
interp_func = UnivariateSpline(xs, ys) newarr = interp_func(np.arange(2.1, 3, 0.1))
print(newarr)

 Out [362]: [5.62826474 6.03987348 6.47131994 6.92265019
7.3939103 7.88514634 8.39640439 8.92773053
9.47917082] 

### **1.7.2.3 Interpolation with Radial Basis Function**

Radial basis function is a function that is defined corresponding to a fixed reference point. The Rbf() function also takes xs and ys as arguments and produces a callable function that can be called with new xs.

Interpolate following xs and ys using rbf and find values for 2.1, 2.2 ... 2.9:
In [362]: from scipy.interpolate import Rbf import numpy as np
xs = np.arange(10)
ys = xs**2 + np.sin(xs) + 1
interp_func = Rbf(xs, ys)
newarr = interp_func(np.arange(2.1, 3, 0.1))
print(newarr)

 Out [362]: [6.25748981 6.62190817 7.00310702 7.40121814 7.8161443 8.24773402
8.69590519 9.16070828 9.64233874 ] 

### **1.7.3 SciPy Statistical Significance Tests**

Statistical significance refers to the claim that a result from data generated by testing or experimentation is likely to be attributable to a specific cause. A high degree of statistical significance indicates that an observed relationship is unlikely to be due to chance. It means that the result that was produced has a reason behind it, it was not produced randomly, or by chance.
SciPy provides us with a module called scipy.stats, which has functions for performing statistical significance tests.

*************

# **MATPLOTLIB**

Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python. Matplotlib is a low-level graph plotting library in python that serves as a visualization utility.
Matplotlib is open source, and we can use it freely. Matplotlib is mostly written in python, a few segments are written in C, Objective-C and JavaScript for Platform compatibility. One of the greatest benefits of visualization is that it allows us visual access to huge amounts of data in easily digestible visuals. Matplotlib consists of several plots like line, bar, scatter, histogram etc. In this module we will be learning various usages of Matplotlib and visualize our data using the handy methods.

Following are the plots we will be going through this module:

• Pyplot
• Plotting
• Markers
• Line
• Grid
• Scatter
• Bars
• Histograms
• Pie Charts

## **2.1 Installation of Matplotlib**

You must have Python and pip installed in your system to work with Matplotlib. If you have those are already installed, then installation of Matplotlib is very easy.
Install it using this command:
>> pip install matplotlib You can alse use python distributions like Anaconda, Spyder etc. to get the work easily.

## **2.2 Import Matplotlib**

Once Matplotlib is installed, import it in your applications by adding the import module statement:

 In [364]: import matplotlib
#check the version
print(matplotlib.__version__) 

Out [364]: 2.0.0

## **2.3 Plot Graphs**

Now it’s time to look through the utility functions used to plot the graphs. Matplotlib has various plot methods. We can use as per our requirement. It makes easy to plot the graphs with few lines of code.
There are various kinds of plots. We can move one-by-one.

### **2.3.1 Pyplot**

Most of the Matplotlib utilities lies under the pyplot submodule, and are usually imported under the plt alias:
import matplotlib.pyplot as plt
Now the Pyplot package can be referred to as plt.
*Example*: Draw a line in a diagram from position **(0,0)** to position **(6,250)**:
In [365]: import matplotlib.pyplot as plt import numpy as np
xpoints = np.array([0, 6]) ypoints = np.array([0, 250])
plt.plot(xpoints, ypoints) plt.show()
Out [365]:
![](Images/image00099.jpeg)*Figure 2.1 Pyplot*

### **2.3.2 Plotting**

To draw points or markers in a diagram we can use the plot() function. By default, the plot() function draws a line from point to point. It takes parameters for specifying points in the diagram.
Parameter 1 is an array containing the points on the x-axis.
Parameter 2 is an array containing the points on the y-axis.
For example: If we need to plot a line from (1, 3) to (8, 10), we have to pass two arrays [1, 8] and [3, 10] to the plot function.

**2.3.2.1 Plotting with line**
In [366]: import matplotlib.pyplot as plt
import numpy as np
xpoints = np.array([1, 8])
ypoints = np.array([3, 10])
plt.plot(xpoints, ypoints)
plt.show()
*Figure 2.2 Plotting with Line*
**2.3.2.2 Plotting without line**

We can plot only the markers, also we can use the shortcut string notation parameter 'o', which means 'rings'.
Let's draw two points in the diagram, one at position (1, 3) and one in position (8, 10):

In [367]: import matplotlib.pyplot as plt import numpy as np
xpoints = np.array([1, 8]) ypoints = np.array([3, 10])
plt.plot(xpoints, ypoints, 'o') plt.show()
*Figure 2.3 Plotting without Line*
**2.3.2.3 Multiple Points**

You can plot as many points as you like, just make sure you have the same number of points on both axes.
Let's draw a line in a diagram from position (1, 3) to (2, 8) then to (6, 1) and finally to position (8, 10):

In [368]: import matplotlib.pyplot as plt import numpy as np
xpoints = np.array([1, 2, 6, 8]) ypoints = np.array([3, 8, 1, 10])
plt.plot(xpoints, ypoints) plt.show()
*Figure 2.4 Multiple Points*

### **2.3.3 Markers**

We can use the keyword argument marker to emphasize each point with a specified marker:
In [369]: import matplotlib.pyplot as plt import numpy as np
ypoints = np.array([3, 8, 1, 10])
plt.plot(ypoints, marker = 'o') plt.show()
*Figure 2.5 Markers*
**2.3.3.1 Line Reference**
We can change the style of the line with various characters. Following are the list of references.

'-' Solid line
':' Dotted line
'--' Dashed line
'-.' Dashed/dotted line

**2.3.3.2 Color Reference**
We can change the color of lines using the marker argument.

'r' Red
'g' Green 'b' Blue
'c' Cyan
'm' Magenta 'y' Yellow 'k' Black 'w' White

**2.3.3.3 Marker Size**
You can use the keyword argument markersize or the shorter version, ms to set the size of the markers.
**2.3.3.4 Marker Color**
You can use the keyword argument markeredgecolor or the shorter mec to set the color of the edge of the markers.
**2.3.3.4 Marker Color**
You can use the keyword argument markeredgecolor or the shorter mec to set the color of the edge of the markers.
So let’s plot a line with the previously learned properties. Following code produces a line with a bullet marker colored blue and bordered with red. Markers are sized with 20.
In [370]: import matplotlib.pyplot as plt import numpy as np
ypoints = np.array([3, 8, 1, 10])
Out [370]:

 plt .plot(ypoints, marker = 'o', ms = 20, mec = 'red', mfc = 'blue')
plt.show() 

![](Images/image00100.jpeg)*Figure 2.6 Marker Color*

### **2.3.4 Line**

So we have modified the default styles of markers. Now let’s work with lines. We can use the keyword argument linestyle, or shorter ls, to change the style of the plotted line.
In [371]: import matplotlib.pyplot as plt import numpy as np
ypoints = np.array([3, 8, 1, 10])
plt.plot(ypoints, linestyle = 'dotted') plt.show()
Out [371]:
![](Images/image00101.jpeg)*Figure 2.7 Line*
**2.3.4.1 Shorter Syntax**

The line style can be written in a shorter syntax:
linestyle can be written as **ls**
dotted can be written as **:**
dashed can be written as **-**

**2.3.4.1 Line Styles**

We can choose any of these styles: solid (default)
dotted :
dashed '--'
dashdot '-.'
None '' or ' '

### **2.3.5 Adding Grid Lines**

With Pyplot, you can use the grid() function to add grid lines to the plot.
In [372]: import matplotlib.pyplot as plt import numpy as np

 x = np.array([80, 85, 90, 95, 100, 105, 110, 115, 120, 125])
y = np.array([240, 250, 260, 270, 280, 290, 300, 310, 320, 330])

plt .title("Sports Watch Data") plt.xlabel("Average Pulse") plt.ylabel("Calorie Burnage")

Out [372]:

plt .plot(x, y)
plt.grid()
plt.show() 

![](Images/image00102.jpeg)39
*Figure 2.8 Adding Grid Lines*
**2.3.5.2 Set Line Properties for the Grid**
We can also set the line properties of the grid:
grid(color = 'color', linestyle = 'linestyle', linewidth = number)
In [372]: import matplotlib.pyplot as plt import numpy as np

 x = np.array([ 80, 85, 90, 95, 100, 105, 110, 115, 120, 125])
y = np.array([240, 250, 260, 270, 280, 290, 300, 310, 320, 330])

plt .title("Sports Watch Data") plt.xlabel("Average Pulse") plt.ylabel("Calorie Burnage") 

plt.plot(x, y)
plt.grid(color = 'green', linestyle = '--', linewidth = 0.5)
Out [372]:
plt.show()
![](Images/image00103.jpeg)*Figure 2.9 Set Line Properties for the Grid*

### **2.3.6 Scatter**

With Pyplot, you can use the scatter() function to draw a scatter plot.
The scatter() function plots one dot for each observation. It needs two arrays of the same length, one for the values of the x-axis, and one for values on the y-axis:

In [373]: import matplotlib.pyplot as plt import numpy as np
x = np.array([5,7,8,7,2,17,2,9,4,11,12,9,6]) y = np.array([99,86,87,88,111,86,103,87,94,78, 77,85,86])
plt.scatter(x, y)
Out [373]:
plt.show()
![](Images/image00104.gif)*Figure 2.10 Scatter*
**2.3.6.2 Compare Plots**
In the example above, there seems to be a relationship between speed and age, but what if we plot the observations from another day as well? Will the scatter plot tell us something else?
In [374]:
import matplotlib.pyplot as plt import numpy as np

 #day one, the age and speed of 13 cars:
x = np.array([5,7,8,7,2,17,2,9,4,11,12,9,6])
y = np.array([99,86,87,88,111,86,103,87,94,78,77,85,86]) plt.scatter(x, y)

#day two, the age and speed of 15 cars:
x = np.array([2,2,8,1,15,8,12,9,7,3,11,4,7,14,12])
y = np.array([100,105,84,105,90,99,90,95,94,100,79,112,91,80,85]) 

plt.scatter(x, y) plt.show()
Out [374]:
![](Images/image00105.gif)*Figure 2.11 Compare Plots*
**2.3.6.3 ColorMap**

The Matplotlib module has several available colormaps.
A colormap is like a list of colors, where each color has a value that ranges from 0 to 100\. Here is an example of a colormap

![](Images/image00106.jpeg)*Figure 2.12 ColorMap*
This colormap is called 'viridis' and as you can see it ranges from 0, which is a purple color, and up to 100, which is a yellow color.
**2.3.6.4 How to use ColorMap**

We can specify the colormap with the keyword argument cmap with the value of the colormap, in this case 'viridis' which is one of the built-in colormaps available in Matplotlib. In addition you have to create an array with values (from 0 to 100), one value for each of the point in the scatter plot:

In [375]: import matplotlib.pyplot as plt import numpy as np

 x = np.array([5,7,8,7,2,17,2,9,4,11,12,9,6])
y = np.array([99,86,87,88,111,86,103,87,94,78,77,85,86]) colors = np.array([0, 10, 20, 30, 40, 45, 50, 55, 60, 70, 80, 90,100]) 

plt.scatter(x, y, c=colors, cmap='viridis') plt.show()
Out [375]:
![](Images/image00107.jpeg)*Figure 4*
You can include the colormap in the drawing by including the plt.colorbar() statement:
![](Images/image00108.jpeg)*Figure 2.12 How to use ColorMap*
**2.3.6.5 Size**

We can change the size of the dots with the s argument.
Just like colors, make sure the array for sizes has the same length as the arrays for the x- and y-axis:

In [376]: import matplotlib.pyplot as plt import numpy as np

 x = np.array([5,7,8,7,2,17,2,9,4,11,12,9,6]) y = np.array([99,86,87,88,111,86,103,87,94,78,77,85,86]) sizes = np.array([20,50,100,200,500,1000,60,90, 

10,300,600,800,75])
plt.scatter(x, y, s=sizes) plt.show()
Out [376]:
![](Images/image00109.jpeg)*Figure 2.13 Size of dots*

### **2.3.7 Bars**

With Pyplot, you can use the bar() function to draw bar graphs:
In [377]: import matplotlib.pyplot as plt import numpy as np
x = np.array(["A", "B", "C", "D"]) y = np.array([3, 8, 1, 10])
plt.bar(x,y)
plt.show()
Out [377]:
![](Images/image00110.gif)*Figure 2.14 Bars*
The bar() function takes arguments that describes the layout of the bars. The categories and their values represented by the first and second argument as arrays.

x = [ "APPLES", "BANANAS"]
y = [400, 350]
plt.bar(x, y)

**2.3.7.2 Horizontal Bars**
We can also display the bars horizontally instead of vertically, use the barh() function:
In [378]: import matplotlib.pyplot as plt import numpy as np
x = np.array(["A", "B", "C", "D"]) y = np.array([3, 8, 1, 10])
plt.barh(x,y)
plt.show()
Out [378]:
![](Images/image00111.gif)*Figure 2.15 Horizontal Bars*
**2.3.7.3 Change Color**
The bar() and barh() takes the keyword argument color to set the color of the bars:
In [378]: import matplotlib.pyplot as plt
import numpy as np
x = np.array(["A", "B", "C", "D"])
y = np.array([3, 8, 1, 10])
plt.bar(x,y, color = "red")
plt.show()
Out [378]:
![](Images/image00112.gif)*Figure 2.16 Change Color of Bars*

### **2.3.8 Histograms**

A histogram is a graph showing frequency distributions and the number of observations within each given interval.
*Example*: Height of 250 people can be plotted with a histogram like this:

![](Images/image00113.gif)*Figure 2.17 Histograms*

We can read from the histogram that there are approximately:
2 people from 140 to 145cm
5 people from 145 to 150cm
15 people from 151 to 156cm
31 people from 157 to 162cm
46 people from 163 to 168cm
53 people from 168 to 173cm
45 people from 173 to 178cm
28 people from 179 to 184cm
21 people from 185 to 190cm
4 people from 190 to 195cm

**2.3.8.1 Create a Histogram**
In Matplotlib, we use the hist() function to create histograms. This function will use an array of numbers to create a histogram, the array is sent into the function as an argument.

In [379]: import matplotlib.pyplot as plt import numpy as np
x = np.random.normal(170, 10, 250)
plt.hist(x)
plt.show()
Out [379]:
![](Images/image00113.gif)*Figure 2.18 Create a Histogram*

### **2.3.9 Pie Charts**

With Pyplot, you can use the pie() function to draw pie charts:
In [380]: import matplotlib.pyplot as plt import numpy as np

 y = np.array([35, 25, 25, 15]) plt.pie(y)
plt.show() 

Out [380]:
![](Images/image00114.jpeg)*Figure 2.19 Pie Charts*
**2.3.9.2 Labels**
We can also add labels to the pie chart with the label parameter which must be an array with one label for each wedge:

 In [381]: #import statements
y = np.array([35, 25, 25, 15])
mylabels = ["Apples", "Bananas", "Cherries", "Dates"] plt.pie(y, labels = mylabels) 

Out [381]:
![](Images/image00115.jpeg)50
*Figure 2.20 Labels*
**2.3.9.3 Explode**

If we want one of the wedges to stand out, we can use the explode parameter which allows us to do that.
The explode parameter, if specified, and not None, must be an array with one value for each wedge.
Each value represents how far from the centre each wedge is displayed:

In [382]: import matplotlib.pyplot as plt import numpy as np

 y = np.array([35, 25, 25, 15])
mylabels = ["Apples", "Bananas", "Cherries", "Dates"] myexplode = [0.2, 0, 0, 0] 

plt.pie(y, labels = mylabels, explode = myexplode) plt.show()
Out [382]: ![](Images/image00116.jpeg)*Figure 2.21 Pie Chart Explode*
************

# **SCIKIT LEARN**

Scikit-learn (Sklearn) is a robust library for machine learning in Python. It provides a selection of efficient tools for machine learning and statistical modelling including classification, regression, clustering and dimensionality reduction in Python. This library, largely written in Python, is built upon NumPy, SciPy and Matplotlib.
To implement Scikit learn, we first need to import the previously mentioned packages. We can install using the pip command as we did in the previous modules.

>> pip install scikit-learn matplotlib scipy

Now we have installed all the required packages and let’s dive into the implementation of Sciki t Learn.
Scikit learn comes with some sample datasets, such as iris flower classification and digits classification. We can import the datasets and play around with them.
Let us take an example where we will take the digits dataset and it will categorize the numbers for us, for example 0 1 2 3 4 5 6 7 8 9.

 In [383]: import matplotlib.pyplot as plt from sklearn import datasets from sklearn import svm

digits= datasets.load_digits() print(digits.data)

Out [383]: [[ 0\. 0\. 5\. ..., 0\. 0\. 0.] [ 0\. 0\. 0\. ..., 10\. 0\. 0.] [ 0\. 0\. 0\. ..., 16\. 9\. 0.] ...,
[ 0\. 0\. 1\. ..., 6\. 0\. 0.] [ 0\. 0\. 2\. ..., 12\. 0\. 0.] [ 0\. 0\. 10\. ..., 12\. 1\. 0.]] 

This is a basic example of working with a dataset using Scikit-learn. We will be exploring several algorithms with custom datasets and understanding how to train and test the data through this module.

## **3.1 Dataset Loading**

A collection of data is called a dataset. It has two components:

• **Features:** The variables of data are called their features. They are also known as predictors, inputs or attributes.
• **Response:** It is the output variable that basically depends upon the feature variables. They are also known as target, label or output.

Let’s load some datasets and perform some actions on them.
Example: Here we are working on a sample dataset to classify various species of Iris flower.

 In [384]: from sklearn.datasets import load_iris # Loading irirs dataset
iris = load_iris()

X = iris.data y = iris.target
feature_names = iris.feature_names target_names = iris.target_names

print ("Feature names:", feature_names) print("Target names:", target_names) print("\nFirst 10 rows of X:\n", X[:10])

Out [384]: Feature names: ['sepal length (cm)', 'sepal width(cm)', 'petal length (cm)', 'petal width
(cm)']
Target names: ['setosa' 'versicolor' 'virginica']

First 10 rows of X: [
[5.1 3.5 1.4 0.2] [4.9 3\. 1.4 0.2] [4.7 3.2 1.3 0.2] …………………
[4.4 2.9 1.4 0.2] [4.9 3.1 1.5 0.1] ] 

## **3.2 Splitting the dataset**

To check the accuracy of our model, we need to divide the dataset into two pieces
• Training Set
• Testing Set

Use the former to train the model and the latter to test the model. Then, we can evaluate how well our model performs.
The following example will split the data into a 70:30 ratio, i.e., 70% of data will be used as training data and 30% will be used as testing data. The dataset is the iris dataset as in the above example.

In [385]: #import required libraries # load iris dataset as seen above
from sklearn.model_selection import train_test_split

 X_train , X_test, y_train, y_test = train_test_split( X, y, test_size = 0.3, random_state = 1
)

print(X_train.shape) print(X_test.shape)
print(y_train.shape) print(y_test.shape)

Out [385]: (105, 4) (45, 4) (105,) (45,) 

As seen in the above example, it uses the train_test_split() function of Scikit-learn to split the dataset. This function has the following arguments:
**X, y**: Here, X is the feature matrix and y is the response vector, which needs to be split.

**test_size** : This represents the ratio of test data to the total given data. As in the above example, we are setting **test_data** = 0.3 for 150 rows of X. It will produce test data of 150*0.3 = 45 rows.
**random_size**: It is used to guarantee that the split will always be the same. This is useful in situations where you want reproducible results.

## **3.3 Train the Model**

Once the data is split into training and testing sets, we can use our dataset to train some prediction-model. As discussed, sci-kit-learn has a wide range of Machine Learning (ML) algorithms which have a consistent interface for fitting, predicting accuracy, recall etc. In the example below, we are going to use KNN (K Nearest Neighbours) classifier.

 In [386]: from sklearn.datasets import load_iris from sklearn.neighbors import KNeighborsClassifier from sklearn import metrics

iris = load_iris()
X = iris.data
y = iris.target
from sklearn.model_selection import train_test_split X_train, X_test, y_train, y_test = train_test_split(

X, y, test_size = 0.4, random_state=1)

classifier_knn = KNeighborsClassifier(n_neighbors = 3) classifier_knn.fit(X_train, y_train)
y_pred = classifier_knn.predict(X_test)

# Finding accuracy by comparing actual response values(y_test)with predicted response value(y_pred)
print("Accuracy:", metrics.accuracy_score(y_test, y_pred))
# Providing sample data and the model will make predictions out of that data

sample = [[5, 5, 3, 2], [2, 4, 3, 5]]
preds = classifier_knn.predict(sample)
pred_species = [iris.target_names[p] for p in preds] print("Predictions:", pred_species) 

Out [386]: Accuracy: 0.983333
Predictions: ['versicolor', 'virginica']

## **3.4 Model Persistence**

Once we train the model, it is desirable that the model should persist for future use so that we do not need to retrain it again. It can be done with the help of the dump and load features of joblib package.
Consider the example below in which we will be saving the above-trained model (classifier_knn) for future use.

In [387]: from sklearn.externals import joblib joblib.dump(classifier_knn, 'iris_classifier_knn.joblib')

The above code will save the model into a file named iris_classifier_knn.joblib. Now, the object can be reloaded from the file with the help of the following code:
In [388]: joblib.load('iris_classifier_knn.joblib')

## **3.5 Preprocessing the Data**

Typically, dataset will be in its raw form, before we feed the data into a machine learning algorithm, we need to convert it into meaningful data. This process is called **pre-processing the data**. Scikit-learn has a built-in module named preprocessing for this purpose.

### **3.5.1 Binarization**

This pre-processing technique is used when we need to convert our numerical values into Boolean values.
In [389]: import numpy as np
from sklearn import preprocessing

 input_data = np.array(
[2.1, 1.9, 5.5],
[1.5, 2.4, 3.5],
[0.5, 7.9, 5.6],
[5.9, 2.3, 5.8]]

)
data_binarized =
preprocessing.Binarizer(threshold=0.5) 

.transform(input_data)
print("\nBinarized data:\n", data_binarized)
In the above example, we used threshold value = 0.5 and that is why, all the values above 0.5 would be converted to 1, and all the values below 0.5 would be converted to 0.

Out [389]: Binarized data:[
[ 1\. 0\. 1.] [ 0\. 1\. 1.] [ 0\. 0\. 1.] [ 1\. 1\. 0.]]

### 3.5.2 Mean Removal

This technique is used to eliminate the mean from the feature vector so that every feature centred on zero.

 In [390]: import numpy as np
from sklearn import preprocessing Input_data = np.array(

[ 2.1, 1.9, 5.5],
[1.5, 2.4, 3.5],
[0.5, 7.9, 5.6],
[5.9, 2.3, 5.8]]

)

#displaying the mean and the standard deviation of the input data
print("Mean =", input_data.mean(axis=0))
print("Stddeviation = ", input_data.std(axis=0))

#Removing the mean and the standard deviation of the input data
data_scaled = preprocessing.scale(input_data) print("Mean_removed =", data_scaled.mean(axis=0)) print("Stddeviation_removed =",
data_scaled.std(axis=0))

Out [390]: Mean = [ 1.75 -1.275 2.2 ]
Stddeviation = [ 2.71431391 4.20022321 4.69414529] Mean_removed = [ 1.11022302e-16 0.00000000e+00 

0.00000000e+00]
Stddeviation_removed = [ 1\. 1\. 1.]

### **3.5.3 Scaling**

This pre-processing technique is used to scale the feature vectors. Scaling of feature vectors is important because the features should not be synthetically large or small.

 In [391]: import numpy as np
from sklearn import preprocessing Input_data = np.array(

[
[2.1, 1.9, 5.5],
[1.5, 2.4, 3.5],
[0.5, 7.9, 5.6],
[5.9, 2.3, 5.8]

]
)
data_scaler_minmax =
preprocessing.MinMaxScaler(feature_range=(0,1)) data_scaled_minmax =
data_scaler_minmax.fit_transform(input_data) print ("\nMin max scaled data:\n", data_scaled_minmax)

Out [391]: Min max scaled data:
[[ 0.48648649 0.58252427 0.99122807] [ 0\. 1\. 0.81578947]
[ 0.27027027 0\. 1.]
[ 1\. 0.99029126 0.]] 

## 3.6 Normalization

Normalization is used to modify the feature vectors. The normalisation of feature vectors is necessary so that the feature vectors can be measured at a common scale. There are two types of normalization as follows:

### **3.6.1 L1 Normalization**

It is also called **Least Absolute Deviations**. It modifies the value in such a manner that the sum of the absolute values remains always up to 1 in each row. The following example shows the implementation of L1 normalisation on input data.

 In [392]: import numpy as np
from sklearn import preprocessing input_data = np.array(

[
[2.1, 1.9, 5.5], [1.5, 2.4, 3.5], [0.5, 7.9, 5.6], [5.9, 2.3, 5.8]

])

data_normalized_l1 =
preprocessing.normalize(input_data, norm='l1') print("\nL1 normalized data:\n", data_normalized_l1)

Out [392]: L1 normalized data:
[[ 0.22105263 -0.2 0.57894737] [-0.2027027 0.32432432 0.47297297] [ 0.03571429 -0.56428571 0.4 ] [ 0.42142857 0.16428571 -0.41428571]] 

### **3.6.2 L2 Normalization**

It is also called **Least Squares**. It modifies the value in such a manner that the sum of the squares remains always up to 1 in each row. The following example shows the implementation of L2 normalization on input data:

 In [393]: import numpy as np
from sklearn import preprocessing input_data = np.array(

[
[2.1, 1.9, 5.5],
[1.5, 2.4, 3.5],
[0.5, 7.9, 5.6],
[5.9, 2.3, 5.8]

]
)
data_normalized_l2 =
preprocessing.normalize(input_data, norm='l2') print("\nL1 normalized data:\n", data_normalized_l2)

Out [393]: L2 normalized data:
[[ 0.33946114 -0.30713151 0.88906489] [-0.33325106 0.53320169 0.7775858 ] 

[ 0.05156558 -0.81473612 0.57753446] [ 0.68706914 0.26784051 -0.6754239 ]]

## **3.7 Data Representation**

As we studied that machine learning is about creating models from data and predicting new values. For this purpose, the computer must understand the data first. Next, we are going to discuss various ways to represent the data.

### **3.7.1 Data as Table**

The best way to represent data in Scikit-learn is in the form of **tables**. A table represents a 2-D grid of data where rows represent the individual elements of the dataset, and the columns represent the quantities related to those individual elements.
E.g.: With the example given below, we can download the iris dataset in the form of a Pandas DataFrame with the help of the python seaborn library.

 In [394]: import seaborn as sns
iris = sns.load_dataset('iris') iris.head()

Out [394]:
sepal_length sepal_width petal_length petal_width species
0 5.1 3.5 1.4 0.2 setosa
1 4.9 3.0 1.4 0.2 setosa
2 4.7 3.2 1.3 0.2 setosa
3 4.6 3.1 1.5 0.2 setosa
4 5.0 3.6 1.4 0.2 setosa 

Looking at the above output, we can see that each row of the data represents a single observed flower, and the number of rows represents the total number of flowers in the dataset. Generally, we refer to the rows of the matrix as samples. On the other hand, each column of the data represents quantitative information describing each sample. Generally, we refer to the columns of the matrix as features.

### 3.7.2 Data as Feature Matrix

### 3.7.2 Data as Feature Matrix

D matrix. It is stored in a variable named X and assumed to be two-dimensional with shape [n_samples, n_features]. Mostly, it is contained in a NumPy array or a Pandas DataFrame. As told earlier, the samples always represent the individual objects described by the dataset and the features represent the distinct observations that describe each sample in a quantitative manner.

### 3.7.3 Data as Target array

Along with the Features matrix, denoted by X, we also have a target array. It is also called a label. It is denoted by y. The label or target array is usually one-dimensional having length n_samples. It is generally contained in NumPy **array** or **Pandas Series**. Target array may have both the values, continuous numerical values and discrete values.
We can distinguish both by one point that the target array is usually the quantity we want to predict from the data i.e. in statistical terms it is the dependent variable.

 In [395]: import seaborn as sns
iris = sns.load_dataset('iris')
%matplotlib inline
import seaborn as sns;
sns.set()
sns.pairplot(iris, hue='species', height=3); 

Out [395]:
![](Images/image00117.jpeg)*Figure 3.1 Seaborn Data as Target array*

X_iris = iris.drop('species', axis=1) X_iris.shape
y_iris = iris['species']
y_iris.shape

## **3.8 Supervised Algorithms in Scikit-Learn**

As we discussed earlier, Machine Learning algorithms are categorized as Supervised and Unsupervised. Let’s see some of the most popular supervised algorithms bundled in the Scikit learn library:

• Support Vector Machines
• Nearest Neighbours
• Generalized Linear Models
• Naive Bayes
• Decision Trees
• Stochastic Gradient Descent
• Neural network models (supervised)
• Multiclass and multilabel algorithms

## **3.9 Unsupervised Algorithms in Scikit-Learn**

Scikit-learn also offers many useful unsupervised algorithms. Some of them are:
• Clustering
• Manifold learning
• Gaussian mixture models
• Novelty and Outlier Detection
• Neural network models (unsupervised).

*************

# **SCRAPY**

Scrapy is a free and open-source web-crawling framework written in Python. Originally designed for web scraping, it can also be used to extract data using APIs or as a general-purpose web crawler. It is mostly used to extract the data from the web page with the help of selectors based on XPath.

## **4.1 Features of Scrapy**

• Scrapy is an open-source and free-to-use web crawling framework.
• Scrapy generates feed exports in formats such as JSON, CSV, and XML.
• Scrapy has built-in support for selecting and extracting data from sources either by XPath or CSS expressions.
• Scrapy based on crawler allows extracting data from the web pages automatically.

Scrapy can be installed by using **pip**. To install, run the following command: >> pip install Scrapy
Now we have installed Scrapy and it’s time to explore the features of this amazing library.

## **4.2 Scrapy Spider**

Spider is a class responsible for defining how to follow the links through a website and extract the information from the pages.
In [396]: import scrapy

class FirstSpider(scrapy.Spider): name = "first"
def __init__(self, group = None, *args, **kwargs): super(FirstSpider, self).__init__(*args, **kwargs)
self.start_urls =
["http://www.example.com/group/%s" % group]

## 4.3 Scrapy Selectors

When you are scraping the web pages, you need to extract a certain part of the HTML source by using the mechanism called **selectors**, achieved by using either XPath or CSS expressions. Selectors are built upon the **lxml** library, which processes the XML and HTML in Python language.
Let’s learn using a simple example. Use the following code snippet to define different concepts of selectors:

<html>
<head>
<title>My Website</title> </head>

<body>
<span>Hello world!!!</span>
<div class = 'links'>

<a href = 'one.html'>Link 1<img src = 'image1.jpg'/></a> <a href = 'two.html'>Link 2<img src = 'image2.jpg'/></a> <a href = 'three.html'>Link 3<img src = 'image3.jpg'/></a>

</div>
</body>
</html>

### **4.3.1 Constructing Selectors**

We can construct the selector class instances by passing the **text** or **TextResponse** object. Based on the provided input type, the selector chooses the following rules
In [397]:from scrapy.selector import Selector from scrapy.http import HtmlResponse
Selector(text = body).xpath('//span/text()').extract()
Out [395]: [u'Hello world!!!']
You can construct from the response as:
In [398]: response = HtmlResponse(url = 'http://mysite.com', body = body) Selector(response = response).xpath('//span/text()').extract() Out [398]: [u'Hello world!!!']

### **4.3.2 Using Selectors**

Using the above simple code snippet, you can construct the XPath for selecting the text which is defined in the title tag as shown below:
>> response.selector.xpath('//title/text()')
Now, we can extract the textual data using the .extract() method shown as follows: >> response.xpath('//title/text()').extract()

### **4.3.3 Nesting Selectors**

Using the above code, you can nest the selectors to display the page link and image source using the **.xpath()** method, shown as follows:
In [399]: links = response.xpath('//a[contains(@href, "image")]')
for index, link in enumerate(links):
args = (index, link.xpath('@href').extract(), link.xpath('img/@src').extract()) print 'The link %d to url %s and image %s' % args

 Out [399]:
Link 1 to url [u'one.html'] and image [u'image1.jpg'] Link 2 to url [u'two.html'] and image [u'image2.jpg'] Link 3 to url [u'three.html'] and image
[u'image3.jpg'] 

### **4.3.4 Selectors Using Regular Expressions**

Scrapy allows to extract data using regular expressions, which uses the .re() method. From the above HTML code, we will extract the image names shown as follows −
In [400]: response.xpath('//a[contains(@href,
"image")]/text()').re(r'Name:\s*(.*)')

 Out [400]: [u'Link 1', u'Link 2', u'Link 3'] 

## **4.4 Scrapy Selectors**

As the name itself indicates, Link Extractors are the objects that are used to extract links from web pages using scrapy.http.Response objects. In Scrapy, there are built-in extractors such as scrapy.linkextractors import LinkExtractor. By implementing a simple interface, you can customise your own link extractor according to your needs.

Every link extractor has a public method called extract_links which includes a Response object and returns a list of scrapy.link.Link objects. You can instantiate the link extractors only once and call the extract_links method various times to extract links with different responses. The CrawlSpiderclass uses link extractors with a set of rules whose main purpose is to extract links.

### **4.4.1 Built-in Link Extractor's Reference**

Normally link extractors are grouped with Scrapy and are provided in scrapy.linkextractors module. By default, the link extractor will be LinkExtractor which is equal in functionality to LxmlLinkExtractor

In [401]: from scrapy.linkextractors import LinkExtractor class
scrapy.linkextractors.lxmlhtml.LxmlLinkExtractor( allow = (), deny = (), allow_domains = (), deny_domains = (), deny_extensions = None, restrict_xpaths = (), restrict_css = (), tags = ('a', 'area'), attrs = ('href', ), canonicalize = True, unique = True,
process_value = None)

The following code is used to extract the links:
<a href = "javascript:goToPage('../other/page.html'); return false">Link text</a>

The following code function can be used in process_value:
In [402]: def process_value(val):
m = re.search("javascript:goToPage\('(.*?)'", val) if m:
return m.group(1)

## **4.5 Scrapy Requests and Responses**

Scrapy can crawl websites using the Request and Response objects. The request objects pass over the system, uses the spiders to execute the request and get back to the request when it returns a response object.

The request object is a **HTTP** request that generates a response. It has the following class:

In [403]: class scrapy.http.Request(url[, callback, method = 'GET', headers, body, cookies, meta,
encoding = 'utf-8', priority = 0, dont_filter
False, errback])

**Passing Additional Data to Callback Functions**
The callback function of a request is called when the response is downloaded as its first parameter.
In [404]: def parse_page1(self, response):

return scrapy.Request("http://www.something.com/some_page.html",
callback = self.parse_page2)
def parse_page2(self, response):
self.logger.info("%s page visited", response.url) *****************

# **BEAUTIFUL SOUP**

The incredible amount of data on the Internet is a rich resource for any field of research or personal interest. To effectively harvest that data, you’ll need to become skilled at web scraping. The Python libraries requests, and Beautiful Soup are powerful tools for the job. If you like to learn with hands-on examples and have a basic understanding of Python and HTML, then this tutorial is for you.

In this tutoria l, we’ll learn how to:
• Inspect the HTML structure of your target site with your browser’s developer tools
• Decipher data encoded in URLs
• Use requests and Beautiful Soup for scraping and parsing data from the Web
• Step through a web scraping pipeline from start to finish
• Build a script that fetches job offers from the Web and displays relevant information in

your console

Working through this project will give you the knowledge of the process and tools you need to scrape any static website out there on the World Wide Web. You can download the project source code by clicking on the link below:

## **5.1 What Is Web Scraping?**

Web scraping is the process of gathering information from the Internet. Even copying and pasting the lyrics of your favourite song is a formof web scraping! However, the words “web scraping” usually refer to a process that involves automation. Some websites don’t like it when automatic scrapers gather their data, while others don’t mind.
If you’re scraping a page respectfully for educational purposes, then you’re unlikely to have any problems. Still, it’s a good idea to do some research on your own and make sure that you’re not violating any Terms of Service before you start a large-scale project.

## **5.2 Why Web Scraping?**

Consider that you’re looking for a job. However, you’re not looking for just any job. With a surfer’s mindset, you’re waiting for the perfect opportunity to roll your way! There’s a job site that offers precisely the kinds of jobs you want. Unfortunately, a new position only pops up once in a blue moon, and the site doesn’t provide an email notification service. You think about
checking up on it every day, but that doesn’t sound like the most fun and productive way to spend your time.
Thankfully, the world offers other ways toapply that surfer’s mindset! Instead of looking at the job site every day, you can use Python to help automate your job search’s repetitive parts. Automated web scraping can be a solution to speed up the data collection process. You write your code once, and it will get the information you want many times and from many pages. In contrast, when you try to get the information you want manually, you might spend a lot of time clicking, scrolling, and searching, especially if you need large amounts of data from websites that are regularly updated with new content. Manual web scraping can take a lot of time and repetition.
There’s so much information on the Web, and new information is constantly added. You’ll probably be interested in at least some of that data, and much of it is just out there for the taking. Whether you’re actually on the job hunt or you want to download all the lyrics of your favourite artist, automated web scraping can help you accomplish your goals.

## **5.3 Challenges of Web Scraping**

The Web has grown organically out of many sources. It combines many different technologies, styles, and personalities, and it continues to grow to this day. In other words, the Web is a hot mess! Because of this, you’ll run into some challenges when scraping the Web:

**Variety** : Every website is different. While you’ll encounter general structures that repeat themselves, each website is unique and will need personal treatment if you want to extract the relevant information.

**Durability** : Websites constantly change. Say you’ve built a shiny new web scraper that automatically cherry-picks what you want from your resource of interest. The first time you run your script, it works flawlessly. But when you run the same script only a short while later, you run into a discouraging and lengthy stack of tracebacks!

## **5.4 Scraping with BeautifulSoup**

**Beautiful Soup** is a Python library for parsing structured data. It allows you to interact with HTML in a similar way to how you interact with a web page using developer tools. The library exposes a couple of intuitive functions you can use to explore the HTML you received. To get started, use your terminal to install Beautiful Soup:

Beautiful Soup can be installed by using **pip**. To install, run the following command: >> pip install beautifulsoup4
Then, import the library in your Python script and create a Beautiful Soup object:
In [405]: import requests
from bs4 import BeautifulSoup
URL = "https://realpython.github.io/fake-jobs/" page = requests.get(URL)
soup = BeautifulSoup(page.content, "html.parser")
When you add the two highlighted lines of code, you create a Beautiful Soup object that takes page.content, which is the HTML content you scraped earlier, as its input.

### **5.4.1 Find Elements by ID**

In an HTML web page, every element can have an id attribute assigned. As the name already suggests, that id attribute makes the element uniquely identifiable on the page. You can begin to parse your page by selecting a specific element by its ID.
Switch back to developer tools and identify the HTML object that contains all the job postings. Explore by hovering over parts of the page and using right-click to Inspect.
It helps to periodically switch back to your browser and interactively explore the page using developer tools. This helps you learn how to find the exact elements you’re looking for. The element you’re looking for is a <div> with an id attribute that has the value "ResultsContainer". It has some other attributes as well, but below is the gist of what you’re looking for:

< div id="ResultsContainer">
<!-- all the job listings -->
</div>
Beautiful Soup allows you to find that specific HTML element by its ID:

results = soup.find(id="ResultsContainer")

For easier viewing, you can prettify any Beautiful Soup object when you print it out. If you call prettify()on the results variable that you just assigned above, then you’ll see all the HTML contained within the <div>:
When you use the element’s ID, you can pick out one element from among the rest of the HTML. Now you can work with only this specific part of the page’s HTML. It looks like the soup just got a little thinner! However, it’s still quite dense

### **5.4.2 Find Elements by HTML Class Name**

You’ve seen that every job posting is wrapped in a <div> element with the class card-content. Now you can work with your new object called results and select only the job postings in it. These are, after all, the parts of the HTML that you’re interested in! You can do this in one line of code:

job_elements = results.find_all("div", class_="card-content")

Here, you call .find_all() on a Beautiful Soup object, which returns an iterable containing all the HTML for all the job listings displayed on that page.
Take a look at all of them:

for job_element in job_elements: print(job_element, end="\n"*2)

That’s already pretty neat, but there’s still a lot of HTML! You saw earlier that your page has descriptive class names on some elements. You can pick out those child elements from each job posting with find():

for job_element in job_elements:
title_element = job_element.find("h2", class_="title") company_element = job_element.find("h3", class_="company") location_element = job_element.find("p", class_="location") print(title_element)
print(company_element)
print(location_element)
print()

Each job_element is another BeautifulSoup() object. Therefore, you can use the same methods on it as you did on its parent element, results.
With this code snippet, you’re getting closer and closer to the data that you’re actually interested in. Still, there’s a lot going on with all those HTML tags and attributes floating around:

< h2 class="title is-5">Senior Python Developer</h2> <h3 class="subtitle is-6 company">Payne, Roberts and Davis</h3> <p class="location">Stewartbury, AA</p>
Next, you’ll learn how to narrow down this output to access only the text content you’re interested in.

### **5.4.3 Extract Text from HTML Elements**

You only want to see the title, company, and location of each job posting. And behold! Beautiful Soup has got you covered. You can add .text to a Beautiful Soup object to return only the text content of the HTML elements that the object contains:

for job_element in job_elements:
title_element = job_element.find("h2", class_="title") company_element = job_element.find("h3", class_="company") location_element = job_element.find("p", class_="location") print(title_element.text)
print(company_element.text)
print(location_element.text)
print()

Run the above code snippet, and you’ll see the text of each element displayed. However, it’s possible that you’ll also get some extra whitespace. Since you’re now working with Python strings, you can strip() the superfluous whitespace. You can also apply any other familiar Python string methods to further clean up your text:

for job_element in job_elements:
title_element = job_element.find("h2", class_="title") company_element = job_element.find("h3", class_="company") location_element = job_element.find("p", class_="location") print(title_element.text.strip())
print(company_element.text.strip())
print(location_element.text.strip())
print()

The results finally look much better: Senior Python Developer
Payne, Roberts and Davis
Stewartbury, AA
Energy engineer
Vasquez-Davidson
Christopherville, AA
Legal executive
Jackson, Chambers and Levy Port Ericaburgh, AA

That’s a readable list of jobs that also includes the company name and each job’s loca tion. However, you’re looking for a position as a software developer, and these results contain job postings in many other fields as well.

### **5.4.4 Find Elements by Class Name and Text Content**

You only want to see the title, company, and location of each job posting. And behold! Beautiful Soup has got you covered
Not all of the job listings are developer jobs. Instead of printing out all the jobs listed on the website, you’ll first filter them using keywords.
You know that job titles in the page are kept within <h2> elements. To filter for only specific jobs, you can use the string argument:

python_jobs = results.find_all("h2", string="Python")

This code finds all <h2> elements where the contained string matches "Python" exactly. Note that you’re directly calling the method on your first results variable. If you go ahead and print() the output of the above code snippet to your console, then you might be disappointed because it’ll be empty:

>>> print(python_jobs) []

There was a Python job in the search results, so why is it not showing up?
When you use string= as you did above, your program looks for that string exactly. Any differences in spelling, capitalization, or whitespace will prevent the element from matching. In the next section, you’ll find a way to make your search string more general.

### **5.4.5 Pass a Function to a Beautiful Soup Method**

In addition to strings, you can sometimes pass functions as arguments to Beautiful Soup methods. You can change the previous line of code to use a function instead:
python_jobs = results.find_all(
"h2", string=lambda text: "python" in text.lower())

Now you’re passing an anonymous function to the string= argument. The lambda function looks at the text of each <h2> element, converts it to lowercase, and checks whether the substring "python" is found anywhere. You can check whether you managed to identify all the Python jobs with this approach:

>>> print(len(python_jobs)) Out: 10

Your program has found 10 matching job posts that include the word "python" in their job title! Finding elements depending on their text content is a powerful way to filter your HTML response for specific information. Beautiful Soup allows you to use either exact strings or functions as arguments for filtering text in Beautiful Soup objects.
However, when you try to run your scraper to print out the information of the filtered Python jobs, you’ll run into an error:

AttributeError: 'NoneType' object has no attribute 'text'

This message is a common error that you’ll run into a lot when you’re scraping information from the Internet. Inspect the HTML of an element in your python_jobs list. What does it look like? Where do you think the error is coming from?

### **5.4.6 Access Parent Elements**

One way to get access to all the information you need is to step up in the hierarchy of the DOM starting from the <h2> elements that you identified. Take another look at the HTML of a single job posting. Find the <h2> element that contains the job title as well as its closest parent element that contains all the information that you’re interested in:

<div class="card">
<div class="card-content">
<div class="media">
<div class="media-left">
<figure class="image is-48x48">
<img
src="https://files.realpython.com/media/realpython-logo-thumbnail.7f0db70c2ed2.jpg"
alt="Real Python Logo"
/>

 </ figure>
</div>
<div class="media-content">

<h2 class="title is-5">Senior Python Developer</h2> <h3 class="subtitle is-6 company">Payne, Roberts and Davis</h3>
</div> </div>

< div class="content">
<p class="location">Stewartbury, AA</p> <p class="is-small has-text-grey">

< time datetime="2021-04-08">2021-04-08</time> </p>
</div>
<footer class="card-footer">

< a
href="https://www.realpython.com"
target="_blank"
class="card-footer-item"
>Learn</a>

< a href="https://realpython.github.io/fake-jobs/jobs/seniorpython-developer-0.html"
target="_blank"
class="card-footer-item">Apply
</a>
</footer> </div>
</div> 

The <div> element with the cardcontent class contains all the information you want. It’s a third-level parent of the <h2> title element that you found using your filter.
With this information in mind, you can now use the elements in python_jobs and fetch their great-grandparent elements instead to get access to all the information you want:

 python_jobs = results.find_all(
"h2", string=lambda text: "python" in text.lower()
)

python_job_elements = [
h2_element.parent.parent.parent for h2_element in
python_jobs
] 

You added a list comprehension that operates on each of the <h2> title elements in python_jobs that you got by filtering with the lambda expression. You’re selecting the parent element of the parent element of the parent element of each <h2>title element. That’s three generations up! When you were looking at the HTML of a single job posting, you identified that this specific parent element with the class name card-content contains all the information you need. Now you can adapt the code in your *for* loop to iterate over the parent elements instead:

for job_element in python_job_elements: # -- snip -

When you run your script another time, you’ll see that your code once again has access to all the relevant information. That’s because you’re now looping over the <div class="card- content"> elements instead of just the <h2> title elements.

Using the .parent attribute that each Beautiful Soup object comes with gives you an intuitive way of stepping through your DOM structure and addressing the elements you need. You can also access child elements and sibling elements in a similar manner. Read up on navigating the tree for more information.

### **5.4.7 Extract Attributes from HTML Elements**

One way to get access to all the information you need is to step up in the hierarchy of the DOM starting from the
At this point, your Python script already scrapes the site and filters its HTML for relevant job postings. Well done! However, what’s still missing is the link to apply for a job. While you were inspecting the page, you found two links at the bottom of each card. If you handlethe link elements in the same way as you handled the other elements, you won’t get the URLs that you’re interested in:

 for job_element in python_job_elements: # -- snip -
links = job_element.find_all("a") for link in links: 

print(link.text.strip())

If you run this code snippet, then you’ll get the link texts Learn and Apply instead of the associated URLs.
That’s because the .text attribute leaves only the visible content of an HTML element. It strips away all HTML tags, including the HTML attributes containing the URL, and leaves you with just the link text. To get the URL instead, you need to extract the value of one of the HTML attributes instead of discarding it.
The URL of a link element is associated with the href attribute. The specific URL that you’re looking for is the value of the href attribute of the second <a> tag at the bottom the HTML of a single job posting:

<!-- snip -->
<footer class="card-footer">

 < a href="https://www.realpython.com" target="_blank" class="card-footer-item">Learn</a>
<a href="https://realpython.github.io/fakejobs/jobs/senior-python-developer-0.html"
target="_blank"
class="card-footer-item">Apply</a>
</footer>
</div>
</div> 

Start by fetching all the <a> elements in a job card. Then, extract the value of their href attributes using square-bracket notation:

 for job_element in python_job_elements: # -- snip -
links = job_element.find_all("a") for link in links: 

link_url = link["href"]
print(f"Apply here: {link_url}\n")

In this code snippet, you first fetched all links from each of the filtered job postings. Then you extracted the href attribute, which contains the URL, using ["href"] and printed it to your console.

*****************

# **PYTEST**

Testing your code brings a wide variety of benefits. It increases your confidence that the code behaves as you expect and ensures that changes to your code won’t cause regressions. Writing and maintaining tests is hard work, so you should leverage all the tools at your disposal to make it as painless as possible. pytest is one of the best tools that you can use to boost your testing productivity.

In this module, we’ll learn:
• What benefits pytest offers
• How to ensure your tests are stateless
• How to make repetitious tests more comprehensible
• How to run subsets of tests by name or custom groups
• How to create and maintain reusable testing utilities

## **6.1 Installing pytest**

To follow along with some of the examples in this module, you’ll need to install pytest. As most Python packages, pytest is available on PyPI. You can install it in a virtual environment using pip:
Beautiful Soup can be installed by using pip. To install, run the following command: >> pip install pytest

The pytest command will now be available in your installation environment.

## **6.2 Features of pytest**

If you’ve written unit tests for your Python code before, then you may have used Python’s built-in unittest module. unittest provides a solid base on which to build your test suite, but it has a few shortcomings.
A number of third-party testing frameworks attempt to address some of the issues with unittest, and pytest has proven to be one of the most popular. pytest is a feature-rich, plugin-based ecosystem for testing your Python code.

If you haven’t had the pleasure of using pytest yet, then you’re in for a treat! Its philosophy and features will make your testing experience more productive and enjoyable. With pytest, common tasks
require less code and advanced tasks can be achieved through a variety of time-saving commands and plugins. It’ll even run your existing tests out of the box, including those written with unittest.

As with most frameworks, some development patterns that make sense when you first start using pytest can start causing pains as your test suite grows. This tutorial will help you understand some of the tools pytest provides to keep your testing efficient and effective even as it scales.

### **6.2.1 Less Boilerplate**

Most functional tests follow the Arrange-Act-Assert model:
1\. **Arrange**, or set up, the conditions for the test
2\. **Act by** calling some function or method
3\. **Assert** that some end condition is true

Testing frameworks typically hook into your test’s assertions so that they can provide information when an assertion fails. unittest, for example, provides a number of helpful assertion utilities out of the box. However, even a small set of tests requires a fair amount of boilerplate code.
Imagine you’d like to write a test suite just to make sure that unittest is working properly in your project. You might want to write one test that always passes and one that always fails:

# test_with_unittest.py
from unittest import TestCase

 class TryTesting(TestCase): def test_always_passes(self): self.assertTrue(True) 

def test_always_fails(self): self.assertTrue(False)
You can then run those tests from the command line using the discover option of unittest:

 (venv) $ python -m unittest discover
F.
============================================================== ========
FAIL: test_always_fails (test_with_unittest.TryTesting)
-------------------------------------------------------------
-------
Traceback (most recent call last):

 File "...\effective-python-testing-withpytest\test_with_unittest.py",
line 10, in test_always_fails
self.assertTrue(False)
AssertionError: False is not true 

-------------------------------------------------------------
-------
Ran 2 tests in 0.006s
FAILED (failures=1)

As expected, one test passed and one failed. You’ve proven that unittest is working, but look at what you had to do:
Import the TestCase class from unittest
Create TryTesting, a subclass of TestCase
Write a method in TryTesting for each test
Use one of the self.assert* methods from unittest.TestCase to make assertions That’s a significant amount of code to write, and because it’s the minimum you need for any test, you’d end up writing the same code over and over. pytest simplifies this workflow by allowing you to use normal functions and Python’s assert keyword directly:

# test_with_pytest.py
def test_always_passes(): assert True
def test_always_fails(): assert False

That’s it. You don’t have to deal with any imports or classes. All you need to do is include a function with the test_ prefix. Because you can use the assert keyword, you don’t need to learn or remember all
the different self.assert* methods in unittest, either. If you can write an expression that you expect to evaluate to True, and then pytest will test it for you.
Not only does pytest eliminate a lot of boilerplates, but it also provides you with a much more detailed and easy-to-read output.

### **6.2.2 Nicer Output**

You can run your test suite using the pytest command from the top-level folder of your project:

 (venv) $ pytest
rootdir: ...\effective-python-testing-with-pytest collected 4 items

Test_with_pytest.py .F [ 50%] test_with_unittest.py F. [100%]

===============================FAILURES===================== ____________________test_always_fails _________________ def test_always_fails():
> assert False
E assert False

test_with_pytest.py:7: AssertionError
_____________ TryTesting.test_always_fails _____________
self = <test_with_unittest.TryTesting testMethod=test_always_fails>

def test_always_fails(self): > self.assertTrue(False) E AssertionError: False is not true

test_with_unittest.py:10: AssertionError
================ short test summary info ===================== FAILED test_with_pytest.py::test_always_fails - assert False FAILED test_with_unittest.py::
TryTesting::test_always_fails AssertionError:... 

================ 2 failed, 2 passed in 0.20s ===============
pytest presents the test results differently than unittest, and the test_with_unittest.py file was also automatically included. The report shows:

1\. The system state, including which versions of Python, pytest, and any plugins you have installed
2\. The rootdir, or the directory to search under for configuration and tests
3\. The number of tests the runner discovered

These items are presented in the first section of the output:

===================== test session starts =======================
platform win32 -- Python 3.10.5, pytest-7.1.2, pluggy-1.0.0 rootdir: ...\effective-python-testing-with-pytest
collected 4 items
The output then indicates the status of each test using a syntax similar to unittest: **A dot (.)** means that the test passed.
**An F** means that the test has failed.
**An E** means that the test raised an unexpected exception.
The special characters are shown next to the name with the overall progress of the test suite shown on the right:

Test_with_pytest.py .F
[50%]
test_with_unittest.py .F
[50%]

For tests that fail, the report gives a detailed breakdown of the failure. In the example, the tests failed because assert False always fails:

 ======================= FAILURES =================================
____________________ test_always_fails ___________________________

def test_always_fails(): > assert False
E assert False

test_with_pytest.py:7: AssertionError
____________________ TryTesting.test_always_fails _______________ 

self = <test_with_unittest.TryTesting testMethod=test_always_fails>
def test_always_fails(self): > self.assertTrue(False)
E AssertionError: False is not true
test_with_unittest.py:10: AssertionError
This extra output can come in extremely handy when debugging. Finally, the report gives an overall status report of the test suite:

================== short test summary info =======================
FAILED test_with_pytest.py::test_always_fails - assert False FAILED test_with_unittest.py :: TryTesting::test_always_fails AssertionError:...

================== 2 failed, 2 passed in 0.20s ======================
When compared to unittest, the pytest output is much more informative and readable. In the next section, you’ll take a closer look at how pytest takes advantage of the existing assert keyword.

### **6.2.3 Less to Learn**

Being able to use the assert keyword is also powerful. If you’ve used it before, then there’s nothing new to learn. Here are a few assertion examples so you can get an idea of the types of tests you can make:

# test_assert_examples.py
def test_uppercase():
assert "loud noises".upper() == "LOUD NOISES"
def test_reversed():
assert list(reversed([1, 2, 3, 4])) == [4, 3, 2, 1]

 def test_some_primes():
assert 37 in {
num
for num in range(2, 50)
if not any(num % div == 0 for div in range(2, num)) 

}

They look very much like normal Python functions. All of this makes the learning curve for pytest shallower than it is for unittest because you don’t need to learn new constructs to get started.

Note that each test is quite small and self-contained. This is common —you’ll see long function names and not a lot going on within a function. This serves mainly to keep your tests isolated from each other, so if something breaks, you know exactly where the problem is. A nice side effect is that the labelling is much better in the output.
To see an example of a project that creates a test suite along with the main project, check out the Build a Hash Table in Python with TDD tutorial. Additionally, you can work on Python practice problems to try test-driven development yourself while you get ready for your next interview or parse CSV files.

In the next s ection, you’re going to be examining fixtures, a great pytest feature to help you manage test input values.
Easier to Manage State and Dependencies
Your tests will often depend on types of data or test doubles that mock objects your code is likely to encounter, such as dictionaries or JSON files.
With unittest, you might extract these dependencies into .setUp() and .tearDown() methods so that each test in the class can make use of them. Using these special methods is fine, but as your test classes get larger, you may inadvertently make the test’s dependence entirely implicit. In other words, by looking at one of the many tests in isolation, you may not immediately see that it depends on something else.

Over time, implicit dependencies can lead to a complex tangle of code that you have to unwind to make sense of your tests. Tests should help to make your code more understandable. If the tests themselves are difficult to understand, then you may be in trouble! pytest takes a different approach. It leads you toward explicit dependency declarations that are still reusable thanks to the availability of fixtures. pytest fixtures are functions that can create data, test doubles, or initialize system state for the test suite. Any test that wants to use a fixture must explicitly use this fixture function as an argument to the test function, so dependencies are always stated up front:

# fixture_demo.py
import pytest
@pytest.fixture
def example_fixture(): return 1
def test_with_fixture(example_fixture): assert example_fixture == 1

Looking at the test function, you can immediately tell that it depends on a fixture, without needing to check the whole file for fixture definitions.
You usually want to put your tests into their own folder called tests at the root level of your project.
For more information about structuring a Python application, check out the video course on that very topic.
Fixtures can also make use of other fixtures, again by declaring them explicitly as dependencies. That means that, over time, your fixtures can become bulky and modular. Although the ability to insert fixtures into other fixtures provides enormous flexibility, it can also make managing dependencies more challenging as your test suite grows. Later in this tutorial, you’ll learn more about fixtures and try a few techniques for handling these challenges.

### 6.2.4 Easy to Filter Tests

As your test suite grows, you may find that you want to run just a few tests on a feature and save the full suite for later. pytest provides a few ways of doing this:

• **Name-based filtering:** You can limit pytest to running only those tests whose fully qualified names match a particular expression. You can do this with the -k parameter.
• **Directory scoping:** By default, pytest will run only those tests that are in or under the current directory.
• **Test categorization:** pytest can include or exclude tests from particular categories that you define. You can do this with the -m parameter.
Test categorization in particular is a subtly powerful tool. pytest enables you to create marks, or custom labels, for any test you like. A test may have multiple labels, and you can use them for granular control over which tests to run. Later in this tutorial, you’ll see an example of how pytest marks work and learn how to make use of them in a large test suite.

### 6.2.5 Allows Test Parametrization

When you’re testing functions that process data or perform generic transformations, you’ll find yourself writing many similar tests. They may differ only in the input or output of the code being tested. This requires duplicating test code and doing so can sometimes obscure the behavior that you’re trying to test.
unittest offers a way of collecting several tests into one, but they don’t show up as individual tests in result reports. If one test fails and the rest pass, then the entire group will still return a single failing result. pytest offers its own solution in which each test can pass or fail independently. You’ll see how to parametrize tests with pytest later in this tutorial.

### 6.2.6 Has a Plugin-Based Architecture

One of the most beautiful features of pytest is its openness to customization and new features. Almost every piece of the program can be cracked open and changed. As a result, pytest users have developed a rich ecosystem of helpful plugins.
Although some pytest plugins focus on specific frameworks like Django, others are applicable to most test suites. You’ll see details on some specific plugins later in this tutorial.

## **6.3 Categorizing Tests**

In any large test suite, i t would be nice to avoid running all the tests when you’re trying to iterate quickly on a new feature. Apart from the default behavior of pytest to run all tests in the current working directory, or the filtering functionality, you can take advantage of markers. pytest enables you to define categories for your tests and provides options for including or excluding categories when you run your suite. You can mark a test with any number of categories.
Marking tests is useful for categorizing tests by subsystem or dependencies. If some of your tests require access to a database, for example, then you could create a @pytest.mark.database_access mark for them.
When the time comes to run your tests, you can still run them all by default with the pytest command. If you’d like to run only those tests that require database access, then you can use pytest -m database_access. To run all tests except those that require database access, you can use pytest -m "not database_access". You can even use an autouse fixture to limit database access to those tests marked with database_access.
Some plugins expand on the functionality of marks by adding their own guards. The pytestdjango plugin, for instance, provides a django_db mark. Any tests without this mark that try to access the database will fail. The first test that tries to access the database will trigger the creation of Django’s test database.
The requirement that you add the django_db mark nudges you toward stating your dependencies explicitly. That’s the pytest philosophy, after all! It also means that you can much more quickly run tests that don’t rely on the database, because pytest -m "not django_db" will prevent the test from triggering database creation. The time savings really add up, especially if you’re d iligent about running your tests frequently.

pytest provides a few marks out of the box:
• **skip** skips a test unconditionally.
• **skipif** skips a test if the expression passed to it evaluates to True.
• **xfail** indicates that a test is expected to fail, so if the test does fail, the overall suite can

still result in a passing status.
• **parametrize** creates multiple variants of a test with different values as arguments.

You’ll learn more about this mark shortly.
You can see a list of all the marks that pytest knows about by running pytest --markers. On the topic of parametrization, that’s coming up next.

## **6.4 Parametrization: Combining Tests**

You saw earlier in this tutorial how pytest fixtures can be used to reduce code duplication by extracting common dependencies. Fixtures aren’t quite as useful when you have several tests with slightly different inputs and expected outputs. In these cases, you can parametrize a single test definition, and pytest will create variants of the test for you with the parameters you specify. Imagine you’ve written a function to tell if a string is a palindrome. An initial set of tests could look like this:

def test_is_palindrome_empty_string(): assert is_palindrome("")
def test_is_palindrome_single_character(): assert is_palindrome("a")
def test_is_palindrome_mixed_casing(): assert is_palindrome("Bob")
def test_is_palindrome_with_spaces(): assert is_palindrome("Never odd or even")
def test_is_palindrome_with_punctuation(): assert is_palindrome("Do geese see God?")
def test_is_palindrome_not_palindrome(): assert not is_palindrome("abc")
def test_is_palindrome_not_quite(): assert not is_palindrome("abab")
All of these tests except the last two have the same shape:
def test_is_palindrome_<in some situation>(): assert is_palindrome("<some string>")

This is starting to smell a lot like boilerplate. pytest so far has helped you get rid of boilerplate, and it’s not about to let you down now. You can use @pytest.mark.parametrize() to fill in this shape with different values, reducing your test code significantly:

 @pytest .mark.parametrize("palindrome", [ "",
"a",
"Bob",
"Never odd or even",
"Do geese see God?",

])
def test_is_palindrome(palindrome): assert is_palindrome(palindrome)

@pytest .mark.parametrize("non_palindrome", [ "abc",
"abab", 

])
def test_is_palindrome_not_palindrome(non_palindrome): assert not is_palindrome(non_palindrome)

The first argument to parametrize() is a commadelimited string of parameter names. You don’t have to provide more than one name, as you can see in this example. The second argument is a list of either tuples or single values that represent the parameter value(s). You could take your parametrization a step further to combine all your tests into one:

 @pytest .mark.parametrize("maybe_palindrome, expected_result", [ ("", True),
("a", True),
("Bob", True),
("Never odd or even", True),
("Do geese see God?", True),
("abc", False),
("abab", False), 

])
def test_is_palindrome(maybe_palindrome, expected_result): assert is_palindrome(maybe_palindrome) == expected_result

Even though this shortened your code, it’s important to note that in this case you actually lost some of the more descriptive nature of the original functions. Make sure you’re not parametrizing your test suite into incomprehensibility. You can use parametrization to separate the test data from the test behaviourso that it’s clear what the test is testing, and also to make the different test cases easier to read and maintain.

## **6.5 Durations Reports: Fighting Slow Tests**

Each time you switch contexts from implementation code to test code, you incur some overhead. If your tests are slow to begin with, then overhead can cause friction and frustration.

You read earlier about using marks to filter out slow tests when you run your suite, but at some point you’re going to need to run them. If you want to improve the speed of your tests, then it’s useful to know which tests might offer the biggest improvements. pytest can automatically record test durations for you and report the top offenders.

Use the --durations option to the pytest command to include a duration report in your test results. --durations expect an integer value n and will report the slowest n number of tests. A new section will be included in your test report:

 (venv) $ pytest --durations=5
...
======================= slowest 5 durations =======================
3.03s call test_code.py::test_request_read_timeout 1.07s call test_code.py::test_request_connection_timeout 0.57s call test_code.py::test_database_read

(2 durations < 0.005s hidden. Use -vv to show these durations.) =================== short test summary info ======================= 

Each test that shows up in the durations report is a good candidate to speed up because it takes an above-average amount of the total testing time. Note that short durations are hidden by default. As spelled out in the report, you can increase the report verbosity and show these by passing -vv together with --durations.

Be aware that some tests may have an invisible setup overhead. You read earlier about how the first test marked with django_db will trigger the creation of the Django test database. The durations report reflects the time it takes to set up the database in the test that triggered the database creation, which can be misleading.
You’re well on your way to full test coverage. Next, you’ll be taking a look at some of the plugins that are part of the rich pytest plugin ecosystem.

## **6.6 Useful pytest Plugins**

You learned about a few valuable pytest plugins earlier in this tutorial. In this section, you’ll be exploring those and a few others in more depth—everything from utility plugins like pytestrandomly to library-specific ones, like those for Django.

### **6.6.1 pytest-randomly**

Often the order of your tests is unimportant, but as your codebase grows, you may inadvertently introduce some side effects that could cause some tests to fail if they were run out of order. pytest-randomly forces your tests to run in a random order. pytest always collects all the tests it can find before running them. pytest-randomly just shuffles that list of tests before execution. This is a great way to uncover tests that depend on running in a specific order, which means they have a stateful dependency on some other test. If you built your test suite from scratch in pytest, then this isn’t very likely. It’s more likely to happen in test suites that you migrate to pytest.
The plugin will print a seed value in the configuration description. You can use that value to run the tests in the same order as you try to fix the issue.

### **6.6.2 pytest-cov**

If you want to measure how well your tests cover your implementation code, then you can use the coverage package. pytest-cov integrates coverage, so you can run pytest --cov to see the test coverage report and boast about it on your project front page.

### **6.6.3 pytest-django**

pytest-django provides a handful of useful fixtures and marks for dealing with Django tests. You saw the django_db mark earlier in this tutorial. The rf fixture provides direct access to an instance of Django’s RequestFactory. The settings fixture provides a quick way to set or override Django settings. These plugins are a great boost to your Django testing productivity! If you’re interested in learning more about using pytest with Django, then check out How to Provide Test Fixtures for Django Models in Pytest.

### **6.6.4 pytest-bdd**

pytest can be used to run tests that fall outside the traditional scope of unit testing. Behaviordriven development (BDD) encourages writing plain-language descriptions of likely user actions and expectations, which you can then use to determine whether to implement a given feature. pytest-bdd helps you use Gherkin to write feature tests for your code.

**************

# **REQUESTS**

The requests library is the de facto standard for making HTTP requests in Python. It abstracts the complexities of making requests behind a beautiful, simple API so that you can focus on interacting with services and consuming data in your application.

Throughout this article, you’ll see some of the most useful features that requests has to offer as well as how to customize and optimize those features for different situations you may come across. You’ll also learn how to use requests in an efficient way as well as how to prevent requests to external services from slowing down your application.

**In this module, you’ll learn how to:**
• Make requests using the most common HTTP methods
• Customize your requests’ headers and data, using the query string and message body
• Inspect data from your requests and responses
• Make authenticated requests
• Configure your requests to help prevent your application from backing up or slowing

down
Let’s dive in and see how you can use requests in your application!

## **7.1 Installing requests**

To follow along with some of the examples in this module, you’ll need to install **requests**. As most Python packages, **requests** is available on PyPI. You can install it in a virtual environment using pip:
requests can be installed by using **pip**. To install, run the following command:

>> pip install requests
If you prefer to use Pipenv for managing Python packages, you can run the following:
>> pipenv install requests
Once *requests* module is installed, you can use it in your application. Importing requests looks like this:
In [406]: import requests
Now that we’re all set up, it’s time to begin your journey through requests. Our first goal will be learning how to make a **GET** request.

## **7.2 The GET Request**

HTTP methods such as GET and POST, determine which ac tion you’re trying to perform when making an HTTP request. Besides GET and POST, there are several other common methods that you’ll use later in this tutorial.

One of the most common HTTP methods is GET. The GET method indicates that you’re trying to get or retrieve data from a specified resource. To make a GET request, invoke requests.get().
To test this out, you can make a GET request to GitHub’s Root REST API by calling get() with the following URL:
>>> requests.get('https://api.github.com') <Response [200]>
Congratulations! You’ve made your first request. Let’s dive a little deeper into the response of that request.

## **7.3 The Response**

A **Response**is a powerful object for inspecting the results of the request. Let’s make that same request again, but this time store the return value in a variable so that you can get a closer look at its attributes and behaviors:

>>> response = requests.get('https://api.github.com')

In this example, you’ve captured the return value of get(), which is an instance of Response, and stored it in a variable called response. You can now use response to see a lot of information about the results of your GET request.

### **7.3.1 Status Codes**

The first bit of information that you can gather from Response is the status code. A status code informs you of the status of the request.
For example, a 200 OK status means that your request was successful, whereas a 404 NOT FOUND status means that the resource you were looking for was not found. There are many other possible status codes as well to give you specific insights into what happened with your request.

By accessing .status_code, you can see the status code that the server returned:
>>> response.status_code 200

. status_code returned a 200, which means your request was successful and the server responded with the data you were requesting.
Sometimes, you might want to use this information to make decisions in your code:

if response.status_code == 200: print('Success!')
elif response.status_code == 404: print('Not Found.')

With this logic, if the server returns a 200 status code, your program will print Success! If the result is a 404, your program will print Not Found.
requests goes one step further in simplifying this process for you. If you use a Response instance in a conditional expression, it will evaluate to True if the status code was between 200 and 400, and False otherwise.
Therefore, you can simplify the last example by rewriting the if statement:

if response:
print('Success!')
else:
print('An error has occurred.')

Keep in mind that this method is not verifying that the status code is equal to 200\. The reason for this is that other status codes within the 200 to 400 range, such as 204 NO CONTENT and 304 NOT MODIFIED, are also considered successful in the sense that they provide some workable response.
For example, the 204 tells you that the response was successful, but there’s no content to return in the message body.
So, make sure you use this convenient shorthand only if you want to know if the request was generally successful and then, if necessary, handle the response appropriately based on the status code.
Let’s say you don’t want to check the response’s status code in an if statement. Instead, you want to raise an exception if the request was unsuccessful. You can do this using .raise_for_status():
import requests
from requests.exceptions import HTTPError

In [407]: for url in ['https://api.github.com', 'https://api.github.com/invalid']: try:
response = requests.get(url) # If the response is successful, no Exception will be raised

 response .raise_for_status()
except HTTPError as http_err:
print(f'HTTP error occurred: {http_err}') except Exception as err:
print(f'Other error occurred: {err}') else:
print('Success!') 

If you invoke .raise_for_status(), an HTTPError will be raised for certain status codes. If the status code indicates a successful request, the program will proceed without that exception being raised. Now, you know a lot about how to deal with the status code of the response you got back from the server. However, when you make a **GET** request, you rarely only care about the status code of the response. Usually, you want to see more. Next, you’ll see how to view the actual data that the server sent back in the body of the response.

### **7.3.2 Content**

The response of a **GET** request often has some valuable information, known as a payload, in the message body. Using the attributes and methods of Response, you can view the payload in a variety of different formats.
To see the response’s content in bytes, you use .content:

In [408]: response = requests.get('https://api.github.com') response.content
Out[408]: b'{"current_user_url":"https://api.github.com/user",

 "current_user_authorizations_html_url":"https://git …………
………… 

While .content gives you access to the raw bytes of the response payload, you will often want to convert them into a string using a character encoding such as UTF-8\. response will do that for you when you access .text:

response .text
'{"current_user_url":"https://api.github.com/user","c …………………………………
…………………………………

Because the decoding of bytes to a str requires an encoding scheme, requests will try to guess the encoding based on the response’s headers if you do not specify one. You can provide an explicit encoding by setting .encoding before accessing .text:

response .encoding = 'utf-8' # Optional: requests infers this internally
>>> response.text
'{"current_user_url":"https://api.github.com/user","current_u …………………………………
…………………………………

If you take a look at the response, you’ll see that it is actually serialized JSON content. To get a dictionary, you could take the str you retrieved from .text and deserialize it using json.loads(). However, a simpler way to accomplish this task is to use .json():

>>> response .json()
{'current_user_url': 'https://api.github.com/user', 'current_user_authorizations_html_url':
…………………………………

The type of the return value of .json() is a dictionary, so you can access values in the object by key.
You can do a lot with status codes and message bodies. But, if you need more information, like metadata about the response itself, you’ll need to look at the response’s headers.

### **7.3.3 Headers**

The response headers can give you useful information, such as the content type of the response payload and a time limit on how long to cache the response. To view these headers, access .headers:

In [409]: response.headers

 Out [409]: {'Server': 'GitHub.com',
'Date': 'Mon, 10 Dec 2018 17:49:54 GMT', 'Content-Type': 'application/json; charset=utf-8', 'Transfer-Encoding': 'chunked',
'Status': '200 OK',
'X-RateLimit-Limit': '60',
'X-RateLimit-Remaining': '59',
'X-RateLimit-Reset': '1544467794',
'Cache-Control': 'public, max-age=60, smaxage=60',

……………………………
……………………………
……………………………
} 

## **7.4 Query String Parameters**

One common way to customize a GET request is to pass values through query string parameters in the URL. To do this using get(), you pass data to params. For example, you can use GitHub’s Search API to look for the requests library:

import requests

 response = requests.get(
'https://api.github.com/search/repositories', params={'q': 'requests+language:python'},

)

# Inspect some attributes of the `requests` repository json_response = response.json()
repository = json_response['items'][0]
print(f'Repository name: {repository["name"]}')
print(f'Repository description: {repository["description"]}') 

By passing the dictionary {'q': 'requests+language:python'} to the params parameter of .get(), you are able to modify the results that come back from the Search API.
You can pass params to get() in the form of a dictionary, as you have just done, or as a list of tuples:

## **7.5 Request Headers**

To customize headers, you pass a dictionary of HTTP headers to get() using the headers parameter. For example, you can change your previous search request to highlight matching search terms in the results by specifying the text-match media type in the Accept header:

import requests

 response = requests.get(
'https://api.github.com/search/repositories',
params={'q': 'requests+language:python'},
headers={'Accept': 'application/vnd.github.v3.textmatch+json'},
)

# View the new `text-matches` array which provides information # about your search term within the results
json_response = response.json()
repository = json_response['items'][0]
print(f'Text matches: {repository["text_matches"]}') 

The Accept header tells the server what content types of your application can handle. In this case, since you’re expecting the matching search terms to be highlighted, you’re using the header value application/vnd.github.v3.text-match+json, which is a proprietary GitHub Accept header where the content is a special JSON format.
Before you learn more ways to customize requests, let’s broaden the horizon by exploring other HTTP methods.

## **7.6 Other HTTP Methods**

Aside from GET, other popular HTTP methods include POST, PUT, DELETE, HEAD, PATCH, and OPTIONS. requests provides a method, with a similar signature to get(), for each of these HTTP methods:

>>> requests.post('https://httpbin.org/post', data={'key':'value'})
>>> requests.put('https://httpbin.org/put', data={'key':'value'})
>>> requests.delete('https://httpbin.org/delete') >>> requests.head('https://httpbin.org/get') >>> requests.patch('https://httpbin.org/patch', data={'key':'value'})
>>> requests.options('https://httpbin.org/get')

Each function call makes a request to the httpbin service using the corresponding HTTP method. For each method, you can inspect their responses in the same way you did before:

 >>> response = requests.head('https://httpbin.org/get') >>> response.headers['Content-Type']
'application/json'

>>> response = requests.delete('https://httpbin.org/delete') >>> json_response = response.json()
>>> json_response['args']
{} 

Headers, response bodies, status codes, and more are returned in the Response for each method. Next, we’ll take a closer look at the POST, PUT, and PATCH methods and learn how they differ from the other request types.

## **7.7 The Message Body**

According to the **HTTP** specification, **POST, PUT**, and the less common **PATCH** requests pass their data through the message body rather than through parameters in the query string. Using requests, you’ll pass the payload to the corresponding function’s data parameter. data takes a dictionary, a list of tuples, bytes, or a filelike object. You’ll want to adapt the data you send in the body of your request to the specific needs of the service you’re interacting with. For example, if your request’s content type is application/x-www-form-urlencoded, you can send the form data as a dictionary:

>>> requests.post('https://httpbin.org/post', data={'key':'value'})
<Response [200]>

You can also send that same data as a list of tuples:

>>> requests.post('https://httpbin.org/post', data=[('key', 'value')])
<Response [200]>

If, however, you need to send JSON data, you can use the json parameter. When you pass JSON data via json, requests will serialize your data and add the correct Content-Type header for you. httpbin.org is a great resource created by the author of requests, Kenneth Reitz. It’s a service that accepts test requests and responds with data about the requests. For instance, you can use it to inspect a basic POST request:

 >>> response = requests.post('https://httpbin.org/post', json={'key':'value'})
>>> json_response = response.json()
>>> json_response['data']
'{"key": "value"}' 

>>> json_response['headers']['Content-Type'] 'application/json'
You can see from the response that the server received your request data and headers as you sent them. requests also provides this information to you in the form of a PreparedRequest.

## **7.8 Inspecting Your Request**

When you make a request, the requests library prepares the request before actually sending it to the destination server. Request preparation includes things like validating headers and serializing JSON content.
You can view the PreparedRequest by accessing .request:

>>> response = requests.post('https://httpbin.org/post', json={'key':'value'})
>>> response.request.headers['Content-Type']
'application/json'
>>> response.request.url
'https://httpbin.org/post'
>>> response.request.body
b'{"key": "value"}'

Inspecting the PreparedRequest gives you access to all kinds of information about the request being made such as payload, URL, headers, authentication, and more.
So far, you’ve made a lot of different kinds of requests, but they’ve all had one thing in common: they’re unauthenticated requests to public APIs. Many services you may come across will want you to authenticate in some way.

## **7.9 Authentication**

Authentication helps a service understand who you are. Typically, you provide your credentials to a server by passing data through the Authorization header or a custom header defined by the service. All the request functions you’ve seen to this point provide a parameter called auth, which allows you to pass your credentials.
One example of an API that requires authentication is GitHub’s Authenticated User API. This endpoint provides information about the authenticated user’s profile. To make a request to the Authenticated User API, you can pass your GitHub username and password in a tuple to get():

>>> from getpass import getpass
>>> requests.get('https://api.github.com/user', auth=('username', getpass()))
<Response [200]>

The request succeeded if the credentials you passed in the tuple to auth are valid. If you try to make this request with no credentials, you’ll see that the status code is 401 Unauthorized:
>>> requests.get('https://api.github.com/user') <Response [401]>

When you pass your username and password in a tuple to the auth parameter, requests is applying the credentials using HTTP’s Basic access authentication scheme under the hood. Therefore, you could make the same request by passing explicit Basic authentication credentials using HTTPBasicAuth:

>>> from requests.auth import HTTPBasicAuth >>> from getpass import getpass
>>> requests.get(
... 'https://api.github.com/user',
... auth=HTTPBasicAuth('username', getpass()) ... )
<Response [200]>

Though you don’t need to be explicit for Basic authentication, you may want to authenticate using another method. requests provides other methods of authentication out of the box such as HTTPDigestAuth and HTTPProxyAuth.
You can even supply your own authentication mechanism. To do so, you must first create a subclass of AuthBase. Then, you implement __call__():

import requests
from requests.auth import AuthBase
class TokenAuth(AuthBase):
"""Implements a custom authentication scheme."""
def __init__(self, token): self.token = token

 def __call__(self, r):
"""Attach an API token to a custom auth header.""" r.headers['X-TokenAuth'] = f'{self.token}' # Python 

3.6+
return r
requests.get('https://httpbin.org/get', auth=TokenAuth('12345abcde-token'))

Here, your custom TokenAuth mechanism receives a token, then includes that token in the XTokenAuth header of your request.
Bad authentication mechanisms can lead to security vulnerabilities, so unless a service requires a custom authentication mechanism for some reason, you’ll always want to use a tried-and-true auth scheme like Basic or OAuth.
While you’re thinking about security, let’s consider dealing with SSL Certificates using requests.

## **7.10 SSL Certificate Verification**

Any time the data you are trying to send or receive is sensitive, security is important. The way that you communicate with secure sites over HTTP is by establishing an encrypted connection using SSL, which means that verifying the target server’s SSL Certificate is critical. The good news is that requests does this for you by default. However, there are some cases where you might want to change this behavior.
If you want to disable SSL Certificate verification, you pass False to the verify parameter of the request function:

 >>> requests.get('https://api.github.com', verify=False) InsecureRequestWarning: Unverified HTTPS request is being made. Adding certificate verification is strongly advised. See: https://urllib3.readthedocs.io/en/latest/advancedusage.html#ssl-warnings 

InsecureRequestWarning)
<Response [200]>
requestseven warns you when you’re making an insecure request to help you keep your data safe!

## **7.11 Performance**

When using requests, es pecially in a production application environment, it’s important to consider performance implications. Features like timeout control, sessions, and retry limits can help you keep your application running smoothly.

**Timeouts**
When you make an inline request to an external service, your system will need to wait upon the response before moving on. If your application waits too long for that response, requests to your service could back up, your user experience could suffer, or your background jobs could hang.
By default, requests will wait indefinitely on the response, so you should almost always specify a timeout duration to prevent these things from happening. To set the request’s timeout, use the timeout parameter. timeout can be an integer or float representing the number of seconds to wait on a response before timing out:

>>> requests.get('https://api.github.com', timeout=1) <Response [200]>
>>> requests.get('https://api.github.com', timeout=3.05) <Response [200]>

In the first request, the request will timeout after 1 second. In the second request, the request will timeout after 3.05 seconds.
You can also pass a tuple to timeout with the first element being a connect timeout (the time it allows for the client to establish a connection to the server), and the second being a read timeout (the time it will wait on a response once your client has established a connection):

>>> requests.get('https://api.github.com', timeout=(2, 5)) <Response [200]>

If the request establishes a connection within 2 seconds and receives data within 5 seconds of the connection being established, then the response will be returned as it was before. If the request times out, then the function will raise a Timeout exception:

import requests
from requests.exceptions import Timeout

 try : response = requests.get('https://api.github.com',
timeout=1)
except Timeout:
print('The request timed out')
else:
print('The request did not time out') 

Your program can catch the Timeout exception and respond accordingly.

**The Session Object**
Until now, you’ve been dealing with high level requests APIs such as get() and post(). These functions are abstractions of what’s going on when you make your requests. They hide implementation details such as howconnections are managed so that you don’t have to worry about them.
Underneath those abstractions is a class called Session. If you need to fine-tune your control over how requests are being made or improve the performance of your requests, you may need to use a Session instance directly.
Sessions are used to persist parameters across requests. For example, if you want to use the same authentication across multiple requests, you could use a session:

import requests
from getpass import getpass

 # By using a context manager, you can ensure the resources used by
# the session will be released after use
with requests.Session() as session:

session.auth = ('username', getpass())
# Instead of requests.get(), you'll use session.get() response = session.get('https://api.github.com/user')

# You can inspect the response just like you did before print(response.headers)
print(response.json()) 

Each time you make a request with session, once it has been initialized with authentication credentials, the credentials will be persisted.
The primary performance optimization of sessions comes in the form of persistent connections. When your app makes a connection to a server using a Session, it keeps that connection around in a connection pool. When your app wants to connect to the same server again, it will reuse a connection from the pool rather than establishing a new one.

**Max Retries**
When a request fails, you may want your application to retry the same request. However, requests will not do this for you by default. To apply this functionality, you need to implement a custom Transport Adapter.
Transport Adapters let you define a set of configurations per service you’re interacting with. For example, let’s say you want all requests to https://api.github.com to retry three times before finally raising a ConnectionError.
You would build a Transport Adapter, set its max_retries parameter, and mount it to an existing Session:

 import requests
from requests.adapters import HTTPAdapter from requests.exceptions import ConnectionError

github_adapter = HTTPAdapter(max_retries=3)
session = requests.Session()

# Use `github_adapter` for all requests to endpoints that start with this URL
session.mount('https://api.github.com', github_adapter)

try : session.get('https://api.github.com')
except ConnectionError as ce:
print(ce) 

When you mount the HTTPAdapter, github_adapter, to session, session will adhere to its configuration for each request to https://api.github.com.
Timeouts, Transport Adapters, and sessions are for keeping your code efficient and your application resilient.

You’re now able to:
• Make requests using a variety of different HTTP methods such as GET, POST, and

PUT
• Customize your requests by modifying headers, authentication, query strings, and
message bodies
• Inspect the data you send to the server and the data the server sends back to you
• Work with SSL Certificate verification
• Use requests effectively using max_retries, timeout, Sessions, and Transport Adapters

****************

# **SEABORN**

Seaborn is a library that uses Matplotlib underneath to plot graphs. It will be used to visualize random distributions. In the world of Analytics, the best way to get insights is by visualizing the data. Data can be visualized by representing it as plots which are easy to understand, explore and grasp. Such data helps in drawing the attention of key elements.
To analyse a set of data using Python, we make use of Matplotlib, a widely implemented 2D plotting library. Likewise, Seaborn is a visualization library in Python. It is built on top of Matplotlib.

## **8.1 Features of Seaborn**

Seaborn is built on top of Python’s core visualization library Matplotlib. It is meant to serve as a complement, and not a replacement. However, Seaborn comes with some very important features. Let us see a few of them here. The features help in:

• Built-in themes for styling matplotlib graphics
• Visualizing univariate and bivariate data
• Fitting in and visualizing linear regression models
• Plotting statistical time series data
• Seaborn works well with NumPy and Pandas data structures
• It comes with built-in themes for styling Matplotlib graphics

## **8.2 Installing Seaborn**

To follow along with some of the examples in this module, you’ll need to i nstall **Seaborn**. As with most Python packages, **Seaborn** is available on PyPI. You can install it in a virtual environment using pip:
Seaborn can be installed by using **pip**. To install, run the following command:

>> pip install seaborn

## **8.3 Importing Libraries**

Let us start by importing Pandas, which is a great library for managing relational (tableformat) datasets. Seaborn comes in handy when dealing with DataFrames, which is the most widely used data structure for data analysis. The following command will help you import Pandas

>> import pandas as pd
Now, let us import the Matplotlib library, which helps us customize our plots.
>> from matplotlib import pyplot as plt
We will import the Seaborn library with the following command − >> import seaborn as sb

## **8.4 Importing Dataset**

We have imported the required libraries. In this section, we will understand how to import the required datasets. Seaborn comes with a few important datasets in the library. When Seaborn is installed, the datasets download automatically. You can use any of these datasets for your learning. With the help of the following function, you can load the required dataset

load_dataset()

### **8.4.1 Importing Dataset as Pandas DataFrame**

Now, let’s import a dataset. This data set loads as Pandas DataFrame by default. If there is any function in the Pandas DataFrame, it works on this DataFrame. The following line of code will help you import the dataset

 In [406]: import seaborn as sb
df = sb.load_dataset('tips') print df.head()

Out [406]:
total_bill tip sex smoker day time size
0 16.99 1.01 Female No
1 10.34 1.66 Male No
2 21.01 3.50 Male No
3 23.68 3.31 Male No
4 24.59 3.61 Female No
Sun Dinner 2 Sun Dinner 3 Sun Dinner 3 Sun Dinner 2 Sun Dinner 4 

To view all the available data sets in the Seaborn library, you can use the following command with the get_dataset_names() function as shown below
In [407]: import seaborn as sb
print sb.get_dataset_names()

 Out [407]: [u'anscombe', u'attention', u'brain_networks', u'car_crashes', u'dots', u'exercise', u'flights', u'fmri', u'gammas', u'iris', u'planets', u'tips', u'titanic'] 

DataFrames store data in the form of rectangular grids by which the data can be overviewed easily. Each row of the rectangular grid contains values of an instance, and each column of the grid is a vector which holds data for a specific variable. This means that rows of a DataFrame do not need to contain, values of the same data type, they can be numeric, character, logical, etc. DataFrames for Python come with the Pandas library, and they are defined as twodimensional labelled data structures with potentially different types of columns.

## **8.5 Figure Aesthetics**

Visualizing data is one step and further making the visualized data more pleasing is another step. Visualization plays a vital role in communicating quantitative insights to an audience to catch their attention. Aesthetics means a set of principles concerned with nature and appreciation of beauty, especially in art. Visualization is the art of representing data in an effective and easiest possible way.
Matplotlib library highly supports customization but knowing what settings to tweak to achieve an attractive and anticipated plot is what one should be aware of to make use of it. Unlike Matplotlib, Seaborn comes packed with customized themes and a high-level interface for customizing and controlling the look of Matplotlib figures.

 In [408]: import numpy as np
from matplotlib import pyplot as plt
def sinplot(flip = 1): 

x = np.linspace(0, 14, 100)
for i in range(1, 5):
plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip) sinplot()
Out [408]:
![](Images/image00118.jpeg)*Figure 8.1 Seaborn Figure Aesthetics*
To change the same plot to Seaborn defaults, use the set() function:

 In [409]: import numpy as np
from matplotlib import pyplot as plt
def sinplot(flip = 1):

x = np.linspace(0, 14, 100)
for i in range(1, 5):
plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set()
sinplot()
plt.show() 

Out [409]:
![](Images/image00119.jpeg)*Figure 8.2 Figure Aesthetics*

The above two figures show the difference in the default Matplotlib and Seaborn plots. The representation of data is the same, but the representation style varies in both. Basically, Seaborn splits the Matplotlib parameters into two groups:

• Plot styles
• Plot scale

### **8.5.1 Seaborn Figure Styles**

The interface for manipulating the styles is set_style(). Using this function, you can set the theme of the plot. As per the latest updated version, below are the five themes available.
• Darkgrid
• Whitegrid
• Dark
• White
• Ticks

Let us try applying a theme from the above-mentioned list. The default theme of the plot will be the dark grid which we have seen in the previous example.
In [410]: import numpy as np
from matplotlib import pyplot as plt
def sinplot(flip=1):
x = np.linspace(0, 14, 100)
for i in range(1, 5):
plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)
import seaborn as sb
sb.set_style("whitegrid")
sinplot() ![](Images/image00120.jpeg)*Figure 8.3 Seaborn Figure Styles*

### **8.5.2 Removing Axes Spines**

In the white and ticks themes, we can remove the top and right axis spines using the despine() function.
Let us try applying a theme from the above-mentioned list. The default theme of the plot will be the dark grid which we have seen in the previous example.
In [411]: import numpy as np
from matplotlib import pyplot as plt

 def sinplot(flip=1):
x = np.linspace(0, 14, 100)
for i in range(1, 5):

plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)

import seaborn as sb
sb.set_style("white")
sinplot() 

sb.despine()
![](Images/image00121.jpeg)*Figure 8.4 Removing Axes Spines*
In the regular plots, we use left and bottom axes only. Using the despine() function, we can avoid the unnecessary right and top axes spines, which are not supported in Matplotlib.

### **8.5.3 Overriding the Elements**

If you want to customize the Seaborn styles, you can pass a dictionary of parameters to the set_style() function. Parameters available are viewed using axes_style() function.
In [412]: import seaborn as sb
print sb.axes_style

 Out [412]: {'axes.axisbelow' : False,
'axes.edgecolor' : 'white',
'axes.facecolor' : '#EAEAF2',
'axes.grid' : True,
'axes.labelcolor' : '.15',
'axes.linewidth' : 0.0,
'figure.facecolor' : 'white',
'font.family' : [u'sans-serif'],
'font.sans-serif' : [u'Arial', u'Liberation

Sans', u'Bitstream Vera Sans', u'sans-serif'],
'grid.color' : 'white',
'grid.linestyle' : u'-',
'image.cmap' : u'Greys', 'legend.frameon' : False, 'legend.numpoints' : 1,
'legend.scatterpoints': 1,
'lines.solid_capstyle': u'round', 'text.color' : '.15', 'xtick.color' : '.15', 'xtick.direction' : u'out', 'xtick.major.size' : 0.0, 'xtick.minor.size' : 0.0, 'ytick.color' : '.15', 'ytick.direction' : u'out', 'ytick.major.size' : 0.0, 'ytick.minor.size' : 0.0} 

Altering the values of any of the parameters will alter the plot style.

 In [413]: import numpy as np
from matplotlib import pyplot as plt
def sinplot(flip=1):

x = np.linspace(0, 14, 100)
for i in range(1, 5):
plt.plot(x, np.sin(x + i * .5) * (7i) * flip)

import seaborn as sb
sb.set_style("darkgrid", {'axes.axisbelow': False}) sinplot()
sb.despine()
plt.show() 

Out [413]:
![](Images/image00122.jpeg)*Figure 8.5 Overriding the Elements*

### **8.5.3 Scaling Plot Elements**

We also have control over the plot elements and can control the scale of the plot using the set_context() function. We have four preset templates for contexts, based on relative size, the contexts are named as follows

• Paper
• Notebook
• Talk
• Poster

By default, context is set to notebook; and was used in the plots above.
In [414]: import numpy as np
from matplotlib import pyplot as plt

 def sinplot(flip = 1):
x = np.linspace(0, 14, 100)
for i in range(1, 5):

plt.plot(x, np.sin(x + i * .5) * (7 - i) * flip)
import seaborn as sb
sb.set_style("darkgrid", {'axes.axisbelow': False})

sinplot ()
sb.despine() plt.show() 

Out [414]:
![](Images/image00123.jpeg)*Figure 8.6 Scaling Plot Elements*
The output size of the actual plot is bigger in size when compared to the above plots.

## **8.6 Histogram**

Histograms represent the data distribution by forming bins along the range of the data and then drawing bars to show the number of observations that fall in each bin.
Seaborn comes with some datasets, and we have used a few datasets in our previous chapters. We have learnt how to load the dataset and how to look up the list of available datasets. Seaborn comes with some datasets, and we have used a few datasets in our previous chapters. We have learnt how to load the dataset and how to look up the list of available datasets.

 In [415]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt 

df = sb.load_dataset('iris')
sb.distplot(df['petal_length'],kde = False)
plt.show()
Out [415]:
![](Images/image00124.jpeg)*Figure 8.7 Histogram*

## **8.7 Kernel Density Estimates**

Kernel Density Estimation (KDE) is a way to estimate the probability density function of a continuous random variable. It is used for non-parametric analysis.
Setting the hist flag to False in distplot will yield the kernel density estimation plot.

 In [416]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt 

df = sb.load_dataset('iris')
sb.distplot(df['petal_length'],hist=False)
plt.show()
Out [416]:
![](Images/image00125.jpeg)*Figure 8.8 Kernel Density Estimates*
**distplot**() is used to visualize the parametric distribution of a dataset.

 In [417]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt 

df = sb.load_dataset('iris') sb.distplot(df['petal_length'])
plt.show()
Out [417]:
![](Images/image00126.jpeg)*Figure 5*

Bivariate Distribution is used to determine the relation between two variables. This mainly deals with the relationship between two variables and how one variable is behaving with respect to the other.
The best way to analyze Bivariate Distribution in seaborn is by using the jointplot() function. Jointplot creates a multi-panel figure that projects the bivariate relationship between two variables and also the univariate distribution of each variable on separate axes.

### 8.7.3 Scatter plot

A Scatter plot is the most convenient way to visualize the distribution where each observation is represented in a two-dimensional plot via the **x** and **y-axis**.

 In [418]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.jointplot(x = 'petal_length', y = 'petal_width',
data = df) 

plt.show()
Out [418]:
![](Images/image00127.jpeg)*Figure 8.9 Fitting Parametric Distribution*

The above figure shows the relationship between the **petal_length** and **petal_width** in the Iris data. A trend in the plot says that a positive correlation exists between the variables under study.

### **8.7.4 Hexbin Plot**

Hexagonal binning is used in bivariate data analysis when the data is sparse in density i.e., when the data is very scattered and difficult to analyze through scatterplots. An addition parameter called ‘kind’ and value ‘hex’ plots the **hexbin plot**.

 In [419]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.jointplot(x = 'petal_length', y = 'petal_width',
data = df,
kind = 'hex') 

plt.show() Out [419]:
![](Images/image00128.jpeg)

## **8.8 Hexbin Plot**

Kernel density estimation is a non-parametric way to estimate the distribution of a variable. In seaborn, we can plot a kde using jointplot().
Pass value‘kde’ to the parameter kind to plot kernel plot.

 In [420]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.jointplot(x = 'petal_length', y = 'petal_width',
data = df,
kind = 'hex') 

plt.show() Out [420]: ![](Images/image00129.jpeg)

## 8.9 Plotting Categorical

In the previous section we have learnt scatter plots, hexbin plots and kde plots which are used to analyze the continuous variables under study. These plots are not suitable when the variable under study is categorical.
When one or both the variables under study are categorical, we use plots like striplot(), swarmplot(), etc,. Seaborn provides interface to do so.

### **8.9.1 stripplot()**

In this section, we will learn about categorical scatter plots.
stripplot() is used when one of the variable under study is categorical. It represents the data in sorted order along any one of the axis.

 In [421]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.stripplot(x = "species", y = "petal_length",
data = df) 

plt.show()
Out [421]:
![](Images/image00130.jpeg)122*Figure 8.12 stripplot*

 In [422]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.stripplot(x = "species", y = "petal_length",
data = df,
jitter = Ture) 

plt.show()
Out [422]:
![](Images/image00131.jpeg)*Figure 8.13 stripplot*
Now, the distribution of points can be seen easily.

### **8.9.2 swarmplot()**

Another option which can be used as an alternate to ‘Jitter’ is function swarmplot(). This function positions each point of scatter plot on the categorical axis and thereby avoids overlapping points −

 In [423]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('iris') sb.swarmplot(x = "species", y = "petal_length",
data = df) 

plt.show()
Out [423]: ![](Images/image00132.jpeg)*Figure 8.14 swarmplot*

## **8.10 Statistical Estimation**

Typically, we deal with estimations of the whole distribution of the data. But when it comes to central tendency estimation, we need a specific way to summarize the distribution. Mean and median are the very often used techniques to estimate the central tendency of the distribution. In all the plots that we learnt in the previous sections, we made the visualization of the whole distribution. Now, let us discuss regarding the plots with which we can estimate the central tendency of the distribution.

### **8.10.1 Bar Plot**

The barplot() shows the relation between a categorical variable and a continuous variable. The data is represented in rectangular bars where the length the bar represents the proportion of the data in that category.
Bar plot represents the estimate of central tendency. Let us use the ‘titanic’ dataset to learn bar plots.

 In [424]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('titanic') sb.barplot(x = "sex",
y = "survived",
hue = "class",
data = df) 

plt.show()
Out [424]:
![](Images/image00133.jpeg)*Figure 8.15 Bar Plot*

In the above example, we can see that the average number of survivals of male and female in each class. From the plot we can understand that a greater number of females survived than males. In both males and females a greater number of survivals are from first class. A special case in barplot is to show the no of observations in each category rather than computing a statistic for a second variable. For this, we use countplot().

 In [425]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('titanic') sb.countplot(x = "class", data = df,
palette = "Blues") 

plt.show()
Out [425]:
![](Images/image00134.jpeg)*Figure 8.16 Bar Plot 2*
Plot says that, the number of passengers in the third class are higher than first and second class.

## **8.10 Point Plots**

Point plots serve same as bar plots but in a different style. Rather than the full bar, the value of the estimate is represented by the point at a certain height on the other axis.

 In [426]: import pandas as pd
import seaborn as sb
from matplotlib import pyplot as plt

df = sb. load_dataset('titanic') sb.pointplot(x = "sex",
y = "survived",
hue = "class",
data = df
) 

plt.show() Out [426]: ![](Images/image00135.jpeg)*Figure 8.17 Point Plots*
****************

# **CONCLUSION**

We have covered some of the important modules that are required for a data scientist role. Hope you enjoyed reading and practised the examples presented in the book.
By now you should be:

1\. Skilled at **SciPy** module for applying suitable mathematical functions for your project
2\. Able to create visualizations using **Matplotlib** and **Seaborn** with ease
3\. Understand the scope of **Scikit-learn** module and how it can be used to build machine learning models
4\. Familiar with high level web crawling and scraping techniques using **Scrapy** and **BeautifulSoup** and
5\. Ability to make different types of API requests through **Requests** module.