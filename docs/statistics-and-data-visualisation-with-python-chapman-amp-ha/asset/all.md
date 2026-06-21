![](images/cover.jpg)

![Cover: Statistics and Data Visualisation with Python, The Python Series, written by Jesús Rogel-Salazar, published by CRC Press, Taylor and Francis Group, Boca Raton, London, New York, CRC Press is an imprint of the Taylor and Francis Group, an informa business, a Chapman and Hall book.](images/cover.jpg)

# **Chapman & Hall/CRC**

**The Python Series**

**About the Series**

Python has been ranked as the most popular programming language, and it is widely used in education and industry. This book series will offer a wide range of books on Python for students and professionals. Titles in the series will help users learn the language at an introductory and advanced level, and explore its many applications in data science, AI, and machine learning. Series titles can also be supplemented with Jupyter notebooks.

**Image Processing and Acquisition using Python, Second Edition**

*Ravishankar Chityala, Sridevi Pudipeddi*

**Python Packages**

*Tomas Beuzen and Tiffany-Anne Timbers*

**Statistics and Data Visualisation with Python**

*Jesús Rogel-Salazar*

For more information about this series please visit: [https://www.crcpress.com/Chapman–HallCRC/book-series/PYTH](https://www.crcpress.com/Chapman–HallCRC/book-series/PYTH)

First edition published 2023

by CRC Press

6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

and by CRC Press

4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

*CRC Press is an imprint of Taylor & Francis Group, LLC*

© 2023 Taylor & Francis Group, LLC

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access [www.copyright.com](http://www.copyright.com) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400\. For works that are not available on CCC please contact [mpkbookspermissions@tandf.co.uk](mailto:mpkbookspermissions@tandf.co.uk)

*Trademark notice*: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

**Library of Congress Cataloging-in-Publication Data**

Names: Rogel-Salazar, Jesus, author.

Title: Statistics and data visualisation with Python/Dr. Jesús Rogel-Salazar.

Description: First edition. | Boca Raton, FL: CRC Press, 2023\. | Series: Chapman & Hall/CRC Press the python series | Includes bibliographical references and index. | Identifiers: LCCN 2022026521 (print) | LCCN 2022026522 (ebook) | ISBN 9780367749361 (hbk) | ISBN 9780367744519 (pbk) | ISBN 9781003160359 (ebk)

Subjects: LCSH: Mathematical statistics–Data processing. | Python (Computer program language) | Information visualization.

Classification: LCC QA276.45.P98 R64 2023 (print) | LCC QA276.45.P98 (ebook) | DDC 519.50285/5133–dc23/eng20221026

LC record available at [https://lccn.loc.gov/2022026521](https://lccn.loc.gov/2022026521)

LC ebook record available at [https://lccn.loc.gov/2022026522](https://lccn.loc.gov/2022026522)

ISBN: 978-0-367-74936-1 (hbk)

ISBN: 978-0-367-74451-9 (pbk)

ISBN: 978-1-003-16035-9 (ebk)

DOI: [10.1201/9781003160359](https://doi.org/10.1201/9781003160359)

Typeset in URWPalladioL-Roman

by KnowledgeWorks Global Ltd.

*Publisher’s note:* This book has been prepared from camera-ready copy provided by the author.

*To Luceli, Rosario and Gabriela*

*Thanks and lots of love!*

# List of Figures

1.  [1   Do you know what type of data you have? Use this flow chart to guide you about the tests you may want to use](#preface.xhtml_fig1).

2.  [1.1 Diagrammatic representation of the data project workflow](#chapter1.xhtml_fig1_1).

3.  [1.2 The power of questions on a scale](#chapter1.xhtml_fig1_2).

4.  [2.1 Slicing and dicing a list](#chapter2.xhtml_fig2_1).

5.  [2.2 Conditional control flow](#chapter2.xhtml_fig2_2).

6.  [2.3 While loop control flow](#chapter2.xhtml_fig2_3).

7.  [2.4 For loop control flow](#chapter2.xhtml_fig2_4).

8.  [3.1 Scatter plot of synthetic data and a line of best fit obtained with simple matrix operations](#chapter3.xhtml_fig3_1).

9.  [3.2 Average population in millions for the city classification created for the GLA report data](#chapter3.xhtml_fig3_2).

10.  [5.1 Probability distribution of the number of S faces in Two-Face's fair coin flipped 100 times](#chapter5.xhtml_fig5_1).

11.  [5.2 The uniform distribution](#chapter5.xhtml_fig5_2).

12.  [5.3 The Bernoulli distribution](#chapter5.xhtml_fig5_3).

13.  [5.4 The binomial distribution](#chapter5.xhtml_fig5_4).

14.  [5.5 The hypergeometric distribution](#chapter5.xhtml_fig5_5).

15.  [5.6 The Poisson distribution](#chapter5.xhtml_fig5_6).

16.  [5.7 Measures of a standard imperial Klingon kellicam in metres](#chapter5.xhtml_fig5_7).

17.  [5.8 The normal or Gaussian distribution](#chapter5.xhtml_fig5_8).

18.  [5.9 The empirical rule gives us approximations about the percentage of data observations within a number of standard deviations from the mean](#chapter5.xhtml_fig5_9).

19.  [5.10 Positive and negative skewed distributions](#chapter5.xhtml_fig5_10).

20.  [5.11 Kurtosis of different distributions](#chapter5.xhtml_fig5_11).

21.  [5.12 Probability distributions for the Student's t-distribution for *ν* = 1, 5, 30. For comparison we show the normal distribution as a dashed curve](#chapter5.xhtml_fig5_12).

22.  [5.13 The Student's *t*-distribution for *ν* = 3](#chapter5.xhtml_fig5_13).

23.  [5.14 Probability density function for the chi-square distribution for different degrees of freedom](#chapter5.xhtml_fig5_14).

24.  [5.15 The chi-squared distribution for *k* = 3](#chapter5.xhtml_fig5_15).

25.  [6.1 A schematic way to think about hypothesis testing](#chapter6.xhtml_fig6_1).

26.  [6.2 One- v Two-Tail Tests](#chapter6.xhtml_fig6_2).

27.  [6.3 Q-Q plots for a normally distributed dataset, and a skewed dataset](#chapter6.xhtml_fig6_3).

28.  [6.4 Two possible datasets to be analysed using analysis of variance. We have three populations and their means. Although the means are the same in both cases, the variability in set 2) is greater](#chapter6.xhtml_fig6_4).

29.  [7.1 A scatter plot for the jackalope.csv dataset](#chapter7.xhtml_fig7_1).

30.  [7.2 Anscombe's quartet. All datasets have the same summary statistics, but they have very different distributions](#chapter7.xhtml_fig7_2).

31.  [7.3 Visual variables and their ease of perception](#chapter7.xhtml_fig7_3).

32.  [7.4 How many letters “t” are there in the sequence?](#chapter7.xhtml_fig7_4)

33.  [7.5 Compare the area of the circles v compare the length of the bars](#chapter7.xhtml_fig7_5).

34.  [7.6 Combining visual variables can help our visualisations be more effective](#chapter7.xhtml_fig7_6).

35.  [7.7 Plot of the function *y* = sin (*x*) generated with matplotlib](#chapter7.xhtml_fig7_7).

36.  [7.8 Plot of the functions sin (*x*) and cos (*x*) generated with matplotlib](#chapter7.xhtml_fig7_8).

37.  [7.9 Subplots can also be created with matplotlib. Each subplot can be given its own labels, grids, titles, etc](#chapter7.xhtml_fig7_9).

38.  [7.10 A surface plot obtained with the plot_surface command. Please note that this requires the generation of a grid with the command meshgrid](#chapter7.xhtml_fig7_10).

39.  [8.1 Time series plot created with pandas](#chapter8.xhtml_fig8_1).

40.  [8.2 Time series plot created with Bokeh](#chapter8.xhtml_fig8_2).

41.  [8.3 Time series plot created with seaborn](#chapter8.xhtml_fig8_3).

42.  [8.4 Time series plot created with Plotly](#chapter8.xhtml_fig8_4).

43.  [8.5 Scatterplot of city population versus its approximate radius size. The plot was created with matplotlib](#chapter8.xhtml_fig8_5).

44.  [8.6 Scatterplot of city population versus its approximate radius size, the colour is given by the city size category in the dataset. The plot was created with pandas](#chapter8.xhtml_fig8_6).

45.  [8.7 Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Seaborn](#chapter8.xhtml_fig8_7).

46.  [8.8 Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Bokeh](#chapter8.xhtml_fig8_8).

47.  [8.9 Bubble chart of city population versus its approximate radius size, the colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Bokeh using the Pandas Bokeh backend](#chapter8.xhtml_fig8_9).

48.  [8.10 Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Plotly](#chapter8.xhtml_fig8_10).

49.  [8.11 A scatter plot for the jackalope.csv dataset including a regression line and marginal histograms created with the jointplot method of Seaborn](#chapter8.xhtml_fig8_11).

50.  [8.12 A bar chart for the total population per country for the cities contained in our dataset. The plot was created with matplotlib](#chapter8.xhtml_fig8_12).

51.  [8.13 A horizontal bar chart for the total population per country for the cities contained in our dataset. The plot was created with pandas](#chapter8.xhtml_fig8_13).

52.  [8.14 A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with pandas](#chapter8.xhtml_fig8_14).

53.  [8.15 A column bar for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Seaborn](#chapter8.xhtml_fig8_15).

54.  [8.16 A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Pandas Bokeh](#chapter8.xhtml_fig8_16).

55.  [8.17 A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Plotly](#chapter8.xhtml_fig8_17).

56.  [8.18 Top: A pie chart of the information shown in Table 8.2\. The segments are very similar in size and it is difficult to distinguish them. Bottom: A bar chart of the same data](#chapter8.xhtml_fig8_18).

57.  [8.19 A donut chart of the data from Table 8.2 created with pandas](#chapter8.xhtml_fig8_19).

58.  [8.20 A histogram of the miles per gallon variable in the cars dataset. The chart is created with matplotlib](#chapter8.xhtml_fig8_20).

59.  [8.21 Histogram of the miles per gallon as a function of the type of transmission. The chart is created with pandas](#chapter8.xhtml_fig8_21).

60.  [8.22 Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Seaborn](#chapter8.xhtml_fig8_22).

61.  [8.23 Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Pandas Bokeh](#chapter8.xhtml_fig8_23).

62.  [8.24 Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Plotly](#chapter8.xhtml_fig8_24).

63.  [8.25 Pairplot of the cars dataset showing the relationship between miles per gallon and horse power per transmission type](#chapter8.xhtml_fig8_25).

64.  [8.26 Anatomy of a boxplot](#chapter8.xhtml_fig8_26).

65.  [8.27 Box plot of the miles variable in the cars dataset. The chart is created with matplotlib](#chapter8.xhtml_fig8_27).

66.  [8.28 Box plot of the miles per gallon as a function of the type of transmission. The chart is created with pandas](#chapter8.xhtml_fig8_28).

67.  [8.29 Left: Box plots of the miles per gallon as a function of the type of transmission. Middle: Same information but including a swarm plot. Right: Same information represented by violin plots. Graphics created with Seaborn](#chapter8.xhtml_fig8_29).

68.  [8.30 Box plot of the miles per gallon as a function of the type of transmission. The chart is created with Plotly](#chapter8.xhtml_fig8_30).

69.  [8.31 Area plot of the data from Table 8.3 created using matplotlib](#chapter8.xhtml_fig8_31).

70.  [8.32 Unstacked area plot of the data from Table 8.3 created with pandas](#chapter8.xhtml_fig8_32).

71.  [8.33 Area plot of the data from Table 8.3 created using Pandas Bokeh](#chapter8.xhtml_fig8_33).

72.  [8.34 Area plot of the data from Table 8.3 created using Plotly](#chapter8.xhtml_fig8_34).

73.  [8.35 Heatmap of the number of cars by transmission type and number of cylinders. Plot created using matplotlib](#chapter8.xhtml_fig8_35).

74.  [8.36 Heatmap of the number of cars by transmission type and number of cylinders in a pandas dataframe](#chapter8.xhtml_fig8_36).

75.  [8.37 Heatmap of the number of cars by transmission type and number of cylinders created with Seaborn](#chapter8.xhtml_fig8_37).

76.  [8.38 Heatmap of the number of cars by transmission type and number of cylinders created with Plotly](#chapter8.xhtml_fig8_38).

77.  [8.39 Heatmap of the number of cars by transmission type and number of cylinders created with Bokeh](#chapter8.xhtml_fig8_39).

# List of Tables

1.  [1.1 Common orders of magnitude for data](#chapter1.xhtml_tbl1_1)

2.  [1.2 Ranking of companies by market capitalisation in billions of U.S. dollars in 2020](#chapter1.xhtml_tbl1_2)

3.  [1.3 Examples of outcomes and outputs](#chapter1.xhtml_tbl1_3).

4.  [2.1 Arithmetic operators in Python](#chapter2.xhtml_tbl2_1).

5.  [2.2 List methods in Python](#chapter2.xhtml_tbl2_2).

6.  [2.3 Tuple methods in Python](#chapter2.xhtml_tbl2_3).

7.  [2.4 Dictionary methods in Python](#chapter2.xhtml_tbl2_4).

8.  [2.5 Set methods in Python](#chapter2.xhtml_tbl2_5).

9.  [2.6 Comparison and logical operators in Python](#chapter2.xhtml_tbl2_6).

10.  [3.1 Student marks in three different subjects](#chapter3.xhtml_tbl3_1).

11.  [3.2 Population and area of some selected global cities](#chapter3.xhtml_tbl3_2).

12.  [3.3 Pandas data types](#chapter3.xhtml_tbl3_3).

13.  [3.4 Some of the input sources available to pandas](#chapter3.xhtml_tbl3_4).

14.  [4.1 Ratings for some Château Picard wine](#chapter4.xhtml_tbl4_1).

15.  [5.1 Probability of our coin flipping experiment](#chapter5.xhtml_tbl5_1).

16.  [5.2 Special cases of the PDF and CDF for the Student's t-distribution with different degrees of freedom](#chapter5.xhtml_tbl5_2).

17.  [6.1 Types of errors when performing hypothesis testing](#chapter6.xhtml_tbl6_1).

18.  [6.2 Results from a random sample of 512 Starfleet officers about their preference for Mexican food and their rank](#chapter6.xhtml_tbl6_2).

19.  [6.3 Results from the regression analysis performed on the brain and body dataset](#chapter6.xhtml_tbl6_3).

20.  [6.4 Results of the planetary Cromulon musical competition](#chapter6.xhtml_tbl6_4).

21.  [6.5 Ratings for the perceived effect of two Starfleet pain relief medications](#chapter6.xhtml_tbl6_5).

22.  [6.6 Pre- and post-treatment general health measures of Starfleet volunteers in the Kabezine study](#chapter6.xhtml_tbl6_6).

23.  [6.7 Pre- and post-treatment general health measures of *USS Cerritos* volunteers in the Kabezine study](#chapter6.xhtml_tbl6_7).

24.  [6.8 Table summarising the results of an analysis of variance (ANOVA)](#chapter6.xhtml_tbl6_8).

25.  [6.9 Performance of three Caprica City toasters in hours in excess of 1500 hours of use](#chapter6.xhtml_tbl6_9).

26.  [6.10 Results of the different methods to learn Python for Data Science at Starfleet Academy](#chapter6.xhtml_tbl6_10).

27.  [6.11 A typical data arrangement for a two-factor ANOVA](#chapter6.xhtml_tbl6_11).

28.  [6.12 Table summarising the results of a two-way analysis of variance (two-way ANOVA)](#chapter6.xhtml_tbl6_12).

29.  [7.1 Effectiveness ranking of perceptual tasks for different visual variables](#chapter7.xhtml_tbl7_1).

30.  [7.2 Colours and line styles that can be used by matplotlib](#chapter7.xhtml_tbl7_2).

31.  [7.3 Names of colormaps available in matplotlib](#chapter7.xhtml_tbl7_3).

32.  [8.1 Given the question of interest, and the type of data provided, this table provides guidance on the most appropriate chart to use](#chapter8.xhtml_tbl8_1).

33.  [8.2 A table of values to create a pie chart and compare to a bar chart](#chapter8.xhtml_tbl8_2).

34.  [8.3 First encounters by notable Starfleet ships](#chapter8.xhtml_tbl8_3).

# Preface

“This is the last time” are the words I remember thinking after finishing the corrections of *Advanced Data Science and Analytics with Python*[¹](#preface.xhtml_fn0_1). However, I do know myself and here we are again. Actually, this is exactly what happens after finishing running a half-marathon: After the race I think I would not sign up for another one, and then a few weeks later I am training again. The same has happened with this book. Although I thought I was not going to write another one, the niggling feeling was there and the end result is in your hands.

The motivation for the book has been the conversations with colleagues and students about the need to have a statistical bridge for graduates and business practitioners interested in using their skills in the area of data science and analytics. The book is also intended to be a refresher for readers that have taken some courses in statistics, but who have not necessarily used it in their day-to-day work. Having said that, the material covered can be suitable for readers interested in the subject as a first encounter with statistical work in Python.

*Statistics and Data Visualisation with Python* aims to build statistical knowledge from the ground up enabling us to understand the ideas behind inferential statistics and formulate hypotheses that can serve as the basis for the applications and algorithms in business analytics, machine learning and applied machine learning. The book starts with the basics of programming in Python and data analysis to construct a solid background in statistical methods and hypothesis testing useful in a variety of modern applications.

As with my previous books, Python is the chosen language to implement computations. Unlike other books in statistics, where step-by-step manual calculations are shown, we concentrate on the use of programming to obtain statistical quantities of interest. To that end, we make use of a number of modules and packages that Pythonistas have created. We assume that you have access to a computer with Python 3.x installed and you are encouraged to use a Jupyter notebook. For reference, the versions of some of the packages used in the book are as follows:

| Python - 3.8.*x* | pandas - 1.3.*x* |
| NumPy - 1.21.*x* | SciPy - 1.7.*x* |
| StatsModels - 0.13.*x* | Matplotlib - 3.5.*x* |
| Seaborn - 0.11.*x* | Plotly Express - 5.6.*x* |
| Bokeh - 2.4.*x* | pandas Bokeh - 0.5 |

As before, I am using the Anaconda Python distribution[²](#preface.xhtml_fn0_2) provided by Continuum Analytics. Remember that there are other ways of obtaining Python as well as other versions of the software: For instance, directly from the Python Software Foundation, as well as distributions from Enthought Canopy, or from package managers such as Homebrew.

We show computer code by enclosing it in a box as follows:

![](images/comp01_1.jpg)

We use a diple (>) to denote the command line terminal prompt shown in the Python shell. Keeping to the look and feel of the previous books, we use margin notes, such as the one that appears to the right of this paragraph, to highlight certain areas or commands, as well as to provide some useful comments and remarks.

The book starts with an introduction to what statistics is and how it has evolved over the years from the administrative activities around a city and its population, to the powerful tool on which a lot of us come to rely on a day-to-day basis. The first chapter serves as a preamble to the rest of the book and this can be read independently of the rest of the book.

Since we will be using Python throughout the book, in [Chapter 2](#chapter2.xhtml) we present a programming primer that provides the basics of Python from assigning variables and managing collections like lists, tuples and dictionaries to building programming logic using loops and conditionals. In [Chapter 3](#chapter3.xhtml) we build from the basics of Python to start using some powerful modules that let us delve into statistical analysis in an easy way. The chapter introduces NumPy, SciPy and pandas to manipulate data and start extracting information from it. If you are familiar with Python you can safely skip these two chapters and jump straight into [Chapter 4](#chapter4.xhtml).

I recommend you read [Chapters 4](#chapter4.xhtml) to [6](#chapter6.xhtml) sequentially. The reason for this is that later chapters build on the content from previous ones. In [Chapter 4](#chapter4.xhtml) we discuss different measures that are important in descriptive statistics and provide the footing to consider datasets as a whole. In [Chapter 5](#chapter5.xhtml) we talk about random variables and probability, opening up the discussion to different probability distributions that let us start thinking of hypothesis testing. This is the subject of [Chapter 6](#chapter6.xhtml), where we look various statistical tests, both parametric and non-parametric.

If you are interested in jumping to a particular section of the book, use the diagram shown in [Figure 1](#preface.xhtml_fig1) where you can follow the flow chart depending on the characteristics of the data you have. Note that each test has some assumptions behind it; use the information in the rest of the book to support your analysis. Bear in mind that there is an element of randomness and uncertainty in any given data, and I hope that the discussions do not leave you singing random Pavarotti songs like good old Rex the Runt's friend Vince. The chapters mentioned above shall let us handle that randomness and uncertainty in a systematic way.

![](images/chfm_fig076.jpg)

[Figure 1:](#preface.xhtml_bfig1) Do you know what type of data you have? Use this flow chart to guide you about the tests you may want to use.

Remember that statistics is a discipline that studies methods of collecting, analysing and presenting data. With the latter in mind, the last two chapters of the book are dedicated to the discussion of data visualisation from perception of visual aspects, to best practices in [Chapter 7](#chapter7.xhtml) and examples on how to create common statistical visualisations with Python in [Chapter 8](#chapter8.xhtml).

I sincerely hope that the contents of the book are useful to many of you. Good statistical thinking is a great tool to have in many walks of life and it is true to say that the current availability of data makes it even more important to have a good grasp of the concepts and ideas that underpin a sound statistical analysis, with great visuals to support our arguments. Stay in touch and who knows I may be saying “maybe one more” after having uttered yet again “this is the last time”!

London, UK *Dr Jesús Rogel-Salazar*

June 2022

# About the Author

**Dr Jesús Rogel-Salazar is** a lead data scientist working for companies such as Tympa Health Technologies, AKQA, IBM Data Science Studio, Dow Jones, Barclays, to name a few. He is a visiting researcher at the Department of Physics at Imperial College London, UK and a member of the School of Physics, Astronomy and Mathematics at the University of Hertfordshire, UK. He obtained his doctorate in Physics at Imperial College London for work on quantum atom optics and ultra-cold matter.

He has held a position as Associate Professor in mathematics, as well as a consultant and data scientist in a variety of industries including science, finance, marketing, people analytics and health, among others. He is the author of *Data Science and Analytics with Python* and *Advanced Data Science and Analytics with Python*, as well as *Essential MATLAB® and Octave*, published by CRC Press. His interests include mathematical modelling, data science and optimisation in a wide range of applications including optics, quantum mechanics, data journalism, finance and health tech.

# Other Books by the Same Author

*   ***Data Science and Analytics with Python*** CRC Press, 2018, ISBN 978-1-138-04317-6 (hardback) 978-1-4987-4209-2 (paperback)

    *Data Science and Analytics with Python* is designed for practitioners in data science and data analytics in both academic and business environments. The aim is to present the reader with the main concepts used in data science using tools developed in Python. The book discusses what data science and analytics are, from the point of view of the process and results obtained.

*   ***Advanced Data Science and Analytics with Python*** CRC Press, 2020, ISBN 978-0-429-44661-0 (hardback) 978-1-138-31506-8 (paperback)

    *Advanced Data Science and Analytics with Python* enables data scientists to continue developing their skills and apply them in business as well as academic settings. The subjects discussed in this book are complementary and a follow-up to the topics discussed in *Data Science and Analytics with Python*. The aim is to cover important advanced areas in data science using tools developed in Python such as SciKit-learn, pandas, NumPy, Beautiful Soup, NLTK, NetworkX and others. The model development is supported by the use of frameworks such as Keras, TensorFlow and Core ML, as well as Swift for the development of iOS and MacOS applications.

*   ***Essential MATLAB^® and Octave*** CRC Press, 2014, ISBN 978-1-138-41311-5 (hardback) 978-1-4822-3463-3 (paperback)

    Widely used by scientists and engineers, well-established MATLAB® and open-source Octave provide excellent capabilities for data analysis, visualisation, and more. By means of straightforward explanations and examples from different areas in mathematics, engineering, finance, and physics, the book explains how MATLAB and Octave are powerful tools applicable to a variety of problems.

# 1Data, Stats and Stories – An Introduction

DOI: [10.1201/9781003160359-1](https://doi.org/10.1201/9781003160359-1)

Data is everywhere around us and we use it to our advantage: From wearing clothes appropriate for the weather outside, to finding our way to a new location with the aid of GPS and deciding what to buy in our weekly shopping. Furthermore, not only are we consumers of data but each and every one of us is a data creator. It has never been easier to create and generate data. Consider your daily use of technology such as your humble smartphone or tablet: How many emails do you read or write? How many pictures do you take? How many websites do you visit? And many other similar questions. Each of these interactions generates a bunch of data points.

There are even accounts about the amount of data that is being generated. For example, in 2013 SINTEF[¹](#chapter1.xhtml_fn1_1) reported that the 90% of the world's data had been created in the previous two years. And the pace will keep up and even accelerate given the number of new devices, sensors and ways to share data.

In this chapter we will look at how the current availability of data has given rise to the need for more and better data analysis techniques. We will see how these techniques are underpinned by strong foundations in statistics. We will also cover some of the historical developments that have made statistics a sought-after skill and will provide a framework to tackle data-driven enquiry. Let us get started.

## 1.1 From Small to Big Data

Big things start from small ones. Think of the vastness of a desert, and consider the smallness of each grain of sand. Or look at a single star and expand your view to the large number of them in a galaxy, and then to the number of galaxies, most of them seeded with their own black holes. The same applies to data: Each data point on its own may not be all that powerful, but when combined with others the possibilities open up.

The interest in data may range from looking at historical trends that in turn may hold some clues as to what may happen in the future and even tell us what we should do. These are the different levels required for a robust analytics environment. Or put in different terms:

*   Descriptive analytics - use data in aggregation to look at the past and answer questions such as “what happened?”

*   Predictive analytics - use statistical models and forecasting techniques to answer questions such as “what will happen?”

*   Prescriptive analytics - Use optimisation and simulation techniques to look at possible outcomes and answer questions such as “what will happen if…? and what should we do?”

The use of relevant data is central to each of these types of analytics. As such, the volume of data together with their variability and richness can power up various applications. These days, services underpinned by machine learning have become all the rage, and every successful company out there is actually a data company in one way or another. *The Economist* reported in 2017 that the data created and copied every year will reach 180 zettabytes in 2025\. Sending that information via an average broadband connection, was calculated by *The Economist* to take 450 million years[²](#chapter1.xhtml_fn1_2).

Just for reference, one single exabyte corresponds to 1,048,576 terabytes (TB). You can refer to [Table 1.1](#chapter1.xhtml_tbl1_1) to look at the relationship between different common measures for data. You may want to know that it would take 728,177 floppy disks or 1,498 CD-ROM discs to store just 1 TB worth of information. 1024 TB is one petabyte (PB) and this would take over 745 million floppy disks or 1.5 million CD-ROM discs.

[Table 1.1:](#chapter1.xhtml_b1tbl1_1) Common orders of magnitude for data.

| Name | Value | Bytes | Magnitude |
| --- | --- | --- | --- |
| Byte (B) | 1 | 1 | 1 |
| Kilobyte (KB) | 1, 024¹ | 1,024 | 10³ |
| Megabyte (MB) | 1, 024² | 1,048,576 | 10⁶ |
| Gigabyte (GB) | 1, 024³ | 1,073,741,824 | 10⁹ |
| Terabyte (TB) | 1, 024⁴ | 1,099,511,627,776 | 10^(12) |
| Petabyte (PB) | 1, 024⁵ | 1,125,899,906,842,624 | 10^(15) |
| Exabyte (EB) | 1, 024⁶ | 1,152,921,504,606,846,976 | 10^(18) |
| Zettabyte (ZB) | 1, 024⁷ | 1,180,591,620,717,411,303,424 | 10^(21) |
| Yottabyte (YB) | 1, 024⁸ | 1,208,925,819,614,629,174,706,176 | 10^(24) |

Numbers like these sound fanciful, but consider that there are examples of companies resorting to the use shipping containers pulled by trucks to transfer data. Given the different geographical locations where relevant data is generated and captured, it is not unusual to hear about physical transfer of data. A simple example is provided by the capture of the first image ever obtained of a black hole in 2019\. With the use of eight radio telescopes located around the globe, scientists where able to record an image of a black hole by improving upon a technique that allows for the imaging of far-away objects known as Very Long Baseline Interferometry, or VLBI[³](#chapter1.xhtml_fn1_3). Each telescope would capture 350 TB of data per day for one week. In this way, from each grain of sand, a great desert is created.

The telescopes are not physically connected and the data is not networked. However, they synchronise the data with atomic clocks to time their observations in a precise manner. The data was stored on high-performance helium-filled hard drives and flown to highly specialised supercomputers — known as correlators — at the Max Planck Institute for Radio Astronomy and MIT Haystack Observatory to be combined. They were then painstakingly converted into an image using novel computational tools developed by the collaboration. All that for a single, magnificent image that let's us gaze into the abyss.

The availability of data in such quantities is sometimes described using the umbrella term “Big Data”. I am not a huge fan of the term, after all *big* is a comparative adjective — i.e. “big” compared to what and according to whom? Despite my dislike for the term, you are likely to have come across it. Big data is used to describe large volumes of data which we would not be able to process using a single machine or traditional methods.

In the definition provided above you may be able to see why I have a problem with this term. After all, if I am a corner shop owner with a spreadsheet large enough for my decades-old computer I already have big data; whereas this spreadsheet is peanuts for a server farm from a big corporation like Google or Amazon. Sometimes people refer to the 4 *V*'s of big data for a more precise definition. We have already mentioned one of them, but let us take a look at all of them:

*   Volume – The sheer volume of data that is generated and captured. It is the most visible characteristic of big data.

*   Velocity – Not only do we need large quantities of data, but they also need to be made available at speed. High velocity requires suitable processing techniques not available with traditional methods.

*   Variety – The data that is collected not only needs to come from different sources, but also encompasses different formats and show differences and variability. After all, if you just capture information from StarTrek followers, you will think that there is no richness in Sci-Fi.

*   Veracity – This refers to the quality of the data collected. This indicates the level of trustworthiness in the datasets you have. Think of it – if you have a large quantity of noise, all you have is a high pile of rubbish, not *big data* by any means.

I would like to add a couple of more *V*'s to the mix. All for good measure. I mentioned **visibility** earlier on, and that is a very important *V* in big data. If the data that we have captured is sequestered in silos or simply not made available for analysis, once again we have a large storage facility and nothing else.

The other *V* I would like to talk about is that of **value**. At the risk of falling for the cliché of talking about data being the new oil, there is no question that data — well curated, maintained and secured data — holds value. And to follow the overused oil analogy, it must be said that for it to achieve its potential, it must be distilled. There are very few products that use crude oil in its raw form. The same is true when using data.

We can look at a proxy for the value of data by looking at the market capitalisation of some of the largest companies. By the end of 2020, according to *Statista*[⁴](#chapter1.xhtml_fn1_4), 7 out of the 10 most valuable companies in the world are technology companies that rely on the use of data, including Microsoft, Apple and Alphabet. Two are multinational conglomerates or corporations whose component firms surely use data. The other company in the top 10, funny enough, is an oil company. See the ranking in [Table 1.2](#chapter1.xhtml_tbl1_2).

[Table 1.2:](#chapter1.xhtml_b1tbl1_2) Ranking of companies by market capitalisation in billions of U.S. dollars in 2020.

| Rank | Name |
| --- | --- |
| 1 | Saudi Arabian Oil Company (Saudi Aramco) (Saudi Arabia) |
| 2 | Microsoft (United States) |
| 3 | Apple (United States) |
| 4 | Amazon (United States) |
| 5 | Alphabet (United States) |
| 6 | Facebook (United States) |
| 7 | Alibaba (China) |
| 8 | Tencent Holdings (China) |
| 9 | Berkshire Hathaway (United States) |
| 10 | Johnson & Johnson (United States) |

According to Gartner[⁵](#chapter1.xhtml_fn1_5), more and more companies will be valued on their information portfolios and the data they have. Companies are using data to improve their businesses from operations to services, increase revenue, predict behaviour, etc. Using the different forms of analytics we mentioned earlier on, companies are able to look at what has happened in the recent past, and be able to predict what will happen and drive changes given different scenarios. This is an area that will continue developing and change is required. For example, current Generally Accepted Accounting Principles (GAAP) standards do not allow for intangible assets such as data to be capitalised.

In any event, companies and businesses in general are in an environment where customers expect them to provide services that are personalised, and cater to their wants and needs with every transaction or interaction. This requires a panoramic view informed by the richness of data including the customer journey and user experience, sales, product usage, etc. Measuring the value of our data can be a hard task. James E. Short and Steve Todd tackle[⁶](#chapter1.xhtml_fn1_6) the problem with a few different approaches including monetisation of the raw data itself by analysing its value for their customer; the usage value that the data holds, in other words, how frequently the data is accessed, the transaction rate or application workload; the expected value of the data by looking at the cash flow or income they generate or comparing to existing, tracked datasets.

Independently of the valuation of the data that businesses may be able to undertake, there is no doubt that better data enable better decisions; which in turn leads to better outcomes. For instance, in 2014 the McKinsey Global Institute reported[⁷](#chapter1.xhtml_fn1_7) on the use of customer analytics across different sectors concluding that data-driven organisations are better equipped and can improve profits and growth. Companies that leverage their customer data are 23 times more likely to acquire customers, 6 times as likely to retain their customers, and 19 times as likely to be profitable as a result.

All the benefits we have mentioned above are part of the appeal in developing internal data science teams and analytics squads that are able to harness the power of data. There is no doubt that this is a way forward, but it is important not to be distracted by dazzling artificial intelligence promises. That is not to say that A.I. or its cousin, machine learning, are not useful. However, in many cases we forget that strong foundations in data analysis and statistics underpin a lot of the successful stories out there.

For all the great outcomes provided by the use of data, privacy and ethics are important ingredients to include. There are some excellent resources you can look at such as the work of Annika Richterich[⁸](#chapter1.xhtml_fn1_8), or look at the cautionary tales edited by Bill Franks[⁹](#chapter1.xhtml_fn1_9). This is a vast area outside the scope of this book. However, it is paramount to remember that behind each data point there may be a corporation, an individual, a user whose information is being analysed. Bear in mind their privacy and consider the ethical implications of the decisions that are being made with the help of this data.

In previous works[^(10)](#chapter1.xhtml_fn1_10) I have argued about the rise of the role of data science and analytics in modern business settings. You will find my referring to data science jackalopes to counter the need for magic unicorns that are able to cover the data workflow and produce results in no time, while still having a fabulous mane. Data science, as a team sport played by a team of data science jackalopes, may indeed use some deep learning or support vector machines, they may invent something new or adapt an existing approach. What I have found though, is that if you can answer a question simply by aggregating, slicing and dicing — counting really — well-curated data and do so rigorously, then it is OK and you are definitely in the right track.

Think of it from your experience. Consider the following example: You have just attended a fine social event with colleagues and are thinking of going back home. The weather in London is its usual self and it is pouring down with cold rain and you have managed to miss the last tube home. You decide to use one of those ride-hail apps on your mobile. It does not matter how many clever algorithms – from neural to social network analysis – they have used, if the cab is not there in the *x* minutes they claimed it would take, the entire proposition has failed and you will think twice before using the service again.

Part of the success (or failure) in the example above is down to having a good user experience (UX) in designing the product and presenting correct and useful information. That information needs to rely on accurate data and its robust analysis. Perhaps a weighted average is a good measure for the time presented to the user and may be quicker to calculate than using a more computationally expensive method that takes longer to update. Understanding uncertainty, probable outcomes, and interpreting the results rests on a solid foundation of statistical concepts. This is the main motivation behind this book.

## 1.2 Numbers, Facts and Stats

Thinking about statistics as the art of learning from data, provides us with a powerful perspective. Statistical knowledge helps us tackle tasks that deal with data in general: From collection, to analysis and even presentation of results. Not only is statistics an important component of the scientific process, but also of many everyday subjects from weather to insurance, health and sport. A good statistical foundation will help us understand a problem better and lead us to sound conclusions, as well as spotting areas that require further analysis.

Consider how many decisions, even opinions, are based on data as evidence. It stands to reason that having a good grasp of statistics can help us assess the quality of an analysis presented to us; perhaps even carry out the analysis ourselves. Statistics is therefore more than just numbers and facts such as 9 *out of 10 dental professionals prefer this toothpaste*, or *the possibility of successfully navigating an asteroid field being approximately 3,720 to 1*. The real power of statistics is to understand how they came up with those figures: How many dentists and hygienists were asked? What were they consulted on and what other toothpaste brands were presented to them? As for our protocol android, how recent is the data consulted? Is that the figure for freighters only? And what are the chances of a collision given that 5 of the main characters in the story are on board?

As a matter of fact, a good statistical analysis will also take into account uncertainties and errors in the results presented. You will hear about conclusions being statistically significant (or not) and care is taken to ensure that the analysis is based on reliable data, that the data in question is analysed appropriately and that the conclusions are reasonable based on the analysis done. The current scientific and business environments have more and better data to be analysed and given the benefits that statistics brings to the table, no wonder there has been a surge in the need for people with statistical skills. If on top of that you consider that quite a few of the tools used in statistics are a good foundation for applications of machine learning and artificial intelligence, then the requirement is even more compelling.

You may think that statistics is a recent human endeavour, particularly when looking at the prevalence of mathematics and even computational prowess that is emphasised these days. However, statistics has had a long journey. Our capabilities for storing and analysing data have been evolving gradually and areas such as data collection started much earlier than the computer revolution. One of the earliest examples of data collection is the Ishango Bone[^(11)](#chapter1.xhtml_fn1_11) dated 18,000 BCE and discovered in 1960 in present-day Uganda. The bone has some non-random markings thought to have been used for counting[^(12)](#chapter1.xhtml_fn1_12).

Other tools and devices have been used to keep track of information or for performing calculations. For example, the abacus provided ancient cultures with a calculating device that is used to this day. Simply look at the soroban competitions in Japan. As for early examples of abaci, perhaps the Salamis Tablet[^(13)](#chapter1.xhtml_fn1_13) is one of the oldest counting boards, certainly a precursor. Discovered in 1846 in the Greek island of Salamis dating back to 300 BEC and used by the Babylonians.

Different forms of counting have been developed by very different people at different times in various different places. For example, the Incas and other cultures in the Andes in South America would use knots on a string, known as a *quipu* or *khipu*[^(14)](#chapter1.xhtml_fn1_14) to record and communicate information. Pre-dating the height of the Incan Empire as far back as 2500 BCE, quipus would be able to record dates, statistics, accounts, and even represent, in abstract form, key episodes from traditional folk stories and poetry. The Mayans[^(15)](#chapter1.xhtml_fn1_15) in Mexico and Central America (Classic Period – 250-900 CE) developed a positional vigesimal numeral system requiring a zero as a place-holder. Its use in astronomy and calendar calculations was aided by their number system. A remarkable achievement!

With the registering of information, it becomes possible to keep records of all sorts: Goods, taxes, assets, laws, etc. One of the earliest examples of the practice comes from Ancient Egypt where specialised bookkeepers would maintain records of goods in papyrus as early as 4000 BCE. Papyrus was not only used for administrative accounting, but also for recording literature and even music[^(16)](#chapter1.xhtml_fn1_16). In more recent times, paper-like material has been used by other cultures for record-keeping. For instance, the use of *amate* in pre-Hispanic civilisations such as the Aztecs. An example of economic records is shown in Section 2 of the Codex Mendoza[^(17)](#chapter1.xhtml_fn1_17) listing 39 provinces containing more than 400 towns that were required to pay tribute. The codex has been held at the Bodleian Library at the University of Oxford since 1659.

An impressive achievement of ancient data storage is epitomised by the Library of Alexandria (300 BCE - 48 CE) with half a million scrolls covering a large proportion of knowledge acquired by that time. We all know what happened when the Romans invaded … and it is indeed the Romans who we shall thank for the origin of the word *statistics*. Let's take a look.

## 1.3 A Sampled History of Statistics

The word statistics is derived from the Latin *statisticum collegium* or “council of state” which could be understood to be an account of the state of affairs. This is also where the Italian word *statista* (politician/statesman) originates and where the relationship with the word *state* becomes clear. The word *statistics* was used to encapsulate the information resulting from the administrative activity of a state, in particular economic data and its population.

In the eighteenth-century, in the book by Gottfried Achenwall[^(18)](#chapter1.xhtml_fn1_18) entitled *Staatsverfassung der heutigen vornehmsten europäischen Reiche und Völker im Grundrisse*, the term *statistik* was first used to mean the comprehensive description of the sociopolitical and economic characteristics of a state. In the process, Achenwall provided a word for this description in various other languages. By the following decades, the term was broaden to include the collection and analysis of wider types of data and started being used in conjunction with probability to end up becoming what we now know as statistical inference. The rest is history.

Today, the term has a much wider meaning including not only the colloquial use of the word to mean *facts and figures* but also the branch of mathematics dealing with the collection, analysis, interpretation and representation of data and the different types of methods and algorithms that enable us to analyse data. Many have been the contributions and contributors to the science of statistics and here I would like to mention but a few.

Some fundamental concepts, such as the mean of two numbers or the mode, were well-known to the ancient Greeks. Extensions to obtaining the mean (or average) of more than two numbers was used in the late sixteenth century to estimate astronomical locations. In 1750s Thomas Simpson showed in his work on the theory of errors that the arithmetic mean was better than a single observation.

The median is another important basic measure that we all learn at school. It was first described by Edward Wright, a cartographer and mathematician, to determine location for navigation with the help of a compass. Another important application of the median includes the work of Roger Joseph Boskovich, astronomer and physicist, who used it as a way to minimise the sum of absolute deviations. This is effectively a regression model[^(19)](#chapter1.xhtml_fn1_19) based on the *L*1-norm or Manhattan distance. The actual word *median* was coined by Francis Galton in 1881.

Now that we have mentioned regression, it is pertinent to talk about least squares. Apart from Boskovich's efforts mentioned earlier, Adrien-Marie Legendre's work in the area is perhaps better known. In 1805 Legendre made contributions on least squares in the context of astronomical calculations[^(20)](#chapter1.xhtml_fn1_20). Some say that least squares is to statistics what calculus is to mathematics. It is a standard approach that many of us would have been introduced to in many courses of probability and statistics.

And talking about probability, it started as a way to understand games of chance among mathematicians such as Pierre de Fermat and Blaise Pascal in the mid-1600s. Some of the elements of early probability had been proposed a century earlier by Girolamo Cardano although not published at the time. Jacob Bernoulli applied the techniques to understand how, from given outcomes of a game of chance, it was possible to understand the properties of the game itself, starting us up going down the road towards inferential statistics. Abraham de Moivre considered the properties of samples from Bernoulli's binomial distribution as the sample size increased to very large numbers ending up with a discrete version of the normal distribution.

Data was also used to quantify other phenomena. For instance, in 1662 John Graunt estimated the population of London using records on the number of funerals per year, death rate and the average size family. Pierre Simon, Marquis de Laplace used a similar method for the French population in 1802\. Among the many contributions that Laplace made to the wider field of mathematics and physics, he also played an important role in the establishment of the normal distribution generalising the work of Moivre.

In 1774, Laplace proposed an error curve[^(21)](#chapter1.xhtml_fn1_21) — now called imaginatively the Laplace distribution — noting that an error in a measurement can be expressed as an exponential function of the absolute value of its magnitude. In 1880 his formulation of the Central Limit theorem confirmed the assumptions that Carl Friedrich Gauss used for his derivation of the normal distribution — also known as the Gaussian distribution— to model errors in astronomical observations. In many applications, it is often the case that we treat the error of an observation as the result of many small, independent errors. This is a powerful thing that lets us apply the central limit theorem, and treat the errors as normally distributed.

We mentioned Galton earlier, on and his work not only included giving name to the mode or indeed advancing fingerprints as evidence in court or even guessing the weight of a fat ox and the statistical implications of the estimates provided[^(22)](#chapter1.xhtml_fn1_22). He also fitted normal curves to data and proposed the idea of regression to the mean by noticing the form by which a distribution is dispersed looking at the ideas of what we now call variance and standard deviation. His 1886 work on the relative size/height of children and their parents provided us with the name for *regression* and the use of correlation.

We cannot mention correlation without referring to Karl Pearson, whose work on the method of moments and correlation analysis provided a foundation for mathematical statistics. His work is also encapsulated in the use of *p*-values and principal component analysis. He is also credited[^(23)](#chapter1.xhtml_fn1_23) with introducing the histogram as a tool to visualise data. His chi-square test of goodness of fit is one of the main ways to test for significance in statistics. There is no doubt that both Galton and Pearson made great contributions to the field, but it is also important to reflect on the impact that their views on eugenics have had in the world. It is great that University College London decided to rename three facilities that bore their names. UCL's president and provost, Prof Michael Arthur, is quoted saying[^(24)](#chapter1.xhtml_fn1_24)

> “This problematic history has, and continues, to cause significant concern for many in our community and has a profound impact on the sense of belonging that we want all of our staff and students to have. Although UCL is a very different place than it was in the 19th century, any suggestion that we celebrate these ideas or the figures behind them creates an unwelcoming environment for many in our community.”

In terms of statistical testing, we need to mention William Sealy Gosset, aka *Student*, who proposed the famous Student's *t* distribution in 1908[^(25)](#chapter1.xhtml_fn1_25). Gosset published his work under the pseudonym of Student to appease his employer, the Guinness Brewery in Dublin, who were reluctant for his work to be published in case competitors came to realise they were relying on *t*-tests to determine the quality of their raw materials.

Perhaps the Guinness brewers were happy with the initial reception of what could be a dry piece of mathematical writing without much fizz. Except, that is, if you are Ronald Aylmer Fisher, who considered how certain a result would be compared to chance and if those chances are low we can consider the result to be *significant*. Fisher introduced techniques such as the analysis of variance and estimation theory. He also contributed to the development of better experimental design. Some even consider him to have founded modern statistics. The Rothamsted Research[^(26)](#chapter1.xhtml_fn1_26) released in 2020 a statement condemning Fisher's involvement with eugenics and distancing themselves from his views. Similarly, Gonville and Caius College[^(27)](#chapter1.xhtml_fn1_27) of the University of Cambridge announced the removal of a stained-glass window commemorating his work.

The traditional use of statistics up until Fisher had been mainly inferential where hypothesis testing and *p*-values take centre stage. A different focus was brought in by John Tukey who considered the importance of exploring the data at hand to see what it is telling us and with that exploratory data analysis was born[^(28)](#chapter1.xhtml_fn1_28). He is also the inventor of the box plot, contributed to the development of fast Fourier transform algorithms and is even credited with coining the term “bit” as a contraction of “binary digit” and now widely used in computer science and beyond. The influence that he has had in the field can be felt in the more recent world of data science. For an account of the trials and tribulations of the jackalope data scientist, take a look at [Chapter 1](#chapter1.xhtml) of *Data Science and Analytics with Python* and for techniques and algorithms see the rest of the book and its counterpart *Advanced Data Science and Analytics with Python*[^(29)](#chapter1.xhtml_fn1_29).

Let us now turn our attention to the field of data visualisation. We have mentioned above the contributions by Pearson and Tukey in the form of histograms and box plots, but there are a couple more people that we would like to mention in this sampled history. The first is the Scottish engineer William Playfair, whose background ranges from engineering through economics, banking, and even espionage[^(30)](#chapter1.xhtml_fn1_30). In this account of contributions he gets a mention for having invented different types of data representation that we use to this day. Examples include the line chart, the area plot and the bar chart, even the infamous pie chart. All that without the aid of modern plotting software!

Cartography has always been a rich ground for data depiction and the use of maps overlaying other information has been with us for a long time. A pioneer of these sort of maps is the French engineer Charles Joseph Minard. The flow maps he created depict the traffic of existing roads in the Dijon area in 1845; this may have helped with laying the railroad infrastructure in the area later on. Even more famous is his graphical representation of the Napoleonic Russian campaign of 1812 showing the deployment and eventual demise of Napoleon's army on their way to and back from Moscow. This is effectively a predecessor of what we now refer to as Sankey diagrams. They are named after Matthew Hery Phineas Riall Sankey, who used them to depict energy efficiency in a steam engine.

A notable entry is that of Florence Nightingale who not only founded modern nursing[^(31)](#chapter1.xhtml_fn1_31) but was also a social reformer, statistician and data visualiser. Building on work from Playfair, she was able to use charts effectively in her publications to draw attention to important results. An excellent example is her use of polar area charts or coxcombs to elucidate the actual causes of death by month in the Crimean War. In 1859 she was elected the first female member of the Royal Statistical Society.

Around the same time that Nightingale was persuading Queen Victoria and Members of Parliament of the need to improve conditions in military hospitals, John Snow was mapping the locations of cholera cases[^(32)](#chapter1.xhtml_fn1_32), in particular deaths, showing a clear concentration around a now infamous water pump in Broad Street in Soho, London. He was able to use this information not only to stop the outbreak but also to change the way we understand the cause and spread of disease.

Talking about maps, a well-deserved mention goes to Pierre Charles François Dupin[^(33)](#chapter1.xhtml_fn1_33) for the creation of the choropleth map to illustrate the illiteracy rate in France in 1826\. This kind of thematic map uses shadings in proportion to the variable that represents an aggregate summary for each area.

There is much more we can cover in this sampled history. However, we will finish this section with the mention of Jacques Bertin and his 1967 book *Sémiologie Graphique*[^(34)](#chapter1.xhtml_fn1_34). We can think of his work to be to data visualisation what Mendeleev's periodic table did for chemistry. In [Chapter 7](#chapter7.xhtml) we will cover some of this organisation of the visual and perceptual elements of graphics according to the features and relations in data. Can’t wait!

## 1.4 Statistics Today

As we have already seen, the field of statistics has an interesting and varied history. Today, the field has seen a renewed interest in light of the data availability that we discussed in [Section 1.1](#chapter1.xhtml_sec1_1). In a way, we can think of statistics as a way to describe the methods and ideas dealing with the collection, presentation, analysis and interpretation of data. All this with the purpose of using data to understand a variety of phenomena.

Largely speaking we can consider two different approaches to statistical analysis and both can be used in conjunction with each other. We mentioned them in the previous section and surely you have heard about descriptive and inferential statistics. Descriptive statistics, as the name suggests, is used to describe data from a group of observations, usually referred to as a population. In that way, descriptive statistics deals with the aggregation and summarisation of data. The use of tables, charts, or graphical displays is the norm in this area, as well as the calculation of some measures that provide information about the bulk of the data and how spread the observations are. Descriptive statistics enables us to see data in a meaningful way and provides us with clues not only about the shape of the data, but also about what to do next with it.

And some of those things include going beyond the aggregations and reach conclusions from the evidence provided by the data although it may not be made explicit. This is the role of inferential statistics. The methods and estimations made with inferential statistics lets us make inferences about the population from a sample. In this way we can study relationships between different attributes or values, called variables and make generalisations or predictions. It is then possible for us to test a hypothesis, in other words a proposed explanation for the phenomena we are seeing. Our aim is therefore to accept or reject the hypothesis based on the data at hand. Typically we would consider a quantity to be measured and propose that its value is zero. This is called the **null hypothesis**. We can then look at the results of two models for example, and we deem our results to be **statistically significant** if data would be unlikely to occur if the null hypothesis were true given a significance level provided by a threshold probability.

There are other classifications of statistics you may hear from time to time, for example, whether it is parametric or nonparametric. In the parametric methods, we work under the idea that there is a set of fixed parameters that describe our model and therefore its probability distribution. Parametric statistical methods are typically used when we know that the population is near normal, or we can approximate such a distribution. The normal distribution has two parameters: The mean and the standard deviation. If you are able to determine those two parameters, you have a model.

What about nonparametric statistics? Well, these are methods that do not need to make assumptions on parameters to describe the population at hand. This means that the distribution is not fixed and sometimes we refer to these models as distribution-free. These methods are usually applied when we have ordinal data, in other words, data that relies on ranking or a certain order. A good example of a simple descriptive nonparametric statistic is a histogram plot.

Another distinction you may encounter from time to time regards the approach to making inference. This may be even thought of as “philosophies” behind the approach: You can do frequentist inference or Bayesian. The differences between frequentist and Bayesian statistics is rooted in the interpretation of the concept of probability. In frequentist statistics, only repeatable random events have probabilities. These are equal to the long-term frequency of occurrence of the events in which we are interested. In the Bayesian approach, probabilities are used to represent the uncertainty of an event and as such it is possible to assign a probability value to non-repeatable events! We are then able to improve our probability estimate as we get more information about an event, narrowing our uncertainty about it. This is encapsulated in Bayes’ theorem.

In a nutshell, the main goals of inferential statistics can be summarised as follows:

*   Parameter estimation: If we are using parametric methods, we are interested in determining the distribution from which our samples came.

*   Data prediction: Given the distribution obtained from the previous goal, we are now interested in predicting the future. With our model under our arm, we are able to apply it to tell us something about observations outside our sample.

*   Model comparison: If we have a couple of models that can be applied, we are interested in determining which one explains the observed data better.

In general, statistics is interested in a set of observations describing a population and not about a single particular observation. In statistics we are interested in the uncertainty of a phenomenon and make a distinction between the uncertainties we can control and those we cannot. That uncertainty is framed in the context of probability. We need to be mindful not only about the methods that we use and the interpretation of the results obtained, but also about the reliability of the data collection, processing and storage.

## 1.5 Asking Questions and Getting Answers

As we have seen above, statistics is a general discipline that can be applied to a varied range of questions. It is a great tool to have under our belt to design laboratory and field experiments, surveys or other data collection tasks. It supports our work in planning inquiries and enables us to draw conclusions as well as making predictions.

The use of statistics can be seen in every branch of knowledge, from physics to biology, genetics to finance, marketing to medicine. Any businessperson, or engineer, marketer or doctor can employ statistical methods in their work. A key to this use is the generation of suitable questions that can seek for an answer based on data. There may be different approaches to tackle data-driven work and a few steps are represented in the diagram shown in [Figure 1.1](#chapter1.xhtml_fig1_1).

![](images/ch01_fig001.jpg)

[Figure 1.1:](#chapter1.xhtml_b1fig1_1) Diagrammatic representation of the data project workflow.

I always advocate[^(35)](#chapter1.xhtml_fn1_35) for strong foundations to support successful data-related projects. This includes the three pillar roles of:

*   Project manager

*   Lead statistician or data scientist

*   Lead data architect

A very important step for the team above is to establish a clearly defined objective and explore how it informs the questions we might ask. A great starting point is to ask ourselves what it is we are trying to learn. In this way we are able to provide a direction and a goal to work towards. At the same time it helps us and our team to stay the course and clear out any noise. Similarly, it lets us plan the best way to use our budget and resources.

Once we have clarity in the questions the need answering, it becomes much easier to determine what datasets may be useful in tackling those questions. I do despair when someone approaches me with a given dataset and asks to tell them “something they don’t know”… In any case, if you find yourselves in that situation, use the diagram above to take them through the workflow. Alongside the datasets it is also important to determine what metrics we are interested in calculating and/or driving. In the first part of this book we will cover some of the statistical methods that will enable us to use data to answer questions that meet our objectives. We will use Python as the main programming language to carry out the analysis. In the next chapter we will give a concise introduction to the language and in the next chapters we will use it in the context of statistical analysis.

An important consideration at this point in our workflow is the distinction between outcomes and outputs. These should be driven by the objectives we have set out. In other words, once we have a clear aim for what we want to learn, we need to develop the specific questions we will be answering with our analysis, and agree how we will assess the answers we obtain. For instance, our output may be related to the number of products we offer in the form of a report, whereas the outcome we expect is related to an increase in revenue and usage of those products. The distinction between outcomes and outputs may be a subtle one, but it is an important one to bear in mind particularly during conversations with interested parties who need the results or the actions stemming from them. Some examples of outcomes and outputs are shown in [Table 1.3](#chapter1.xhtml_tbl1_3).

[Table 1.3:](#chapter1.xhtml_b1tbl1_3) Examples of outcomes and outputs.

| Outcomes | Outputs |
| --- | --- |
| Increase revenue | Reports |
| Change in cost | Spreadsheets |
| Rate of growth | Dashboards |
| Increased customer satisfaction | Infographics |
| Retain more customers | Brochures |
| Etc. | Etc. |

Think of it this way: Outputs tell the story of what we have produced or indeed the activities of our team or organisation. Outputs themselves do not measure the impact of the work done, that is done by the outcomes. An outcome indicates the level of performance or achievement that occurred because of the activities carried out. In a way, the outcome should be contained in the output. Outcomes often focus on changing things and they let us take a look at what may be the variables that impact our figures and provide us with insights. In turn, this leads us to making better decisions based on evidence. Finally, we can close the circuit by enabling the decisions made to plan for the next iteration in the workflow.

A key component of the workflow described above is the formulation of good data questions. A good data question is one that covers the following points:

*   It uses simple and direct language

*   It is sharp and specific

*   It asks technical teams to predict or estimate something

*   It indicates what type of data is needed

*   It involves data modelling or analysis

Learning to ask better questions helps us make better requests to our teams and also enables us to clarify requirements. The way in which we formulate our questions can lead us to the answers we are looking for. Although all questions are important, in the workflow outlined above, some question words are more powerful than others. See the scale presented in [Figure 1.2](#chapter1.xhtml_fig1_2). As we can see, “why” questions are more powerful than others. This is because they are more open-ended and allow for more exploration. At the opposite side of the spectrum we have question words such as “which, where, who”. These tend to be more specific and hence more directive.

![](images/ch01_fig002.jpg)

[Figure 1.2:](#chapter1.xhtml_b1fig1_2) The power of questions on a scale.

Do not be fooled into thinking that because they are marked as “less powerful” these questions are not important and should not be used. On the contrary, since they are more specific they help us narrow on specifics and may enable us to identify the data needed. The questions on the right-hand side of our diagram are more open and therefore can help us identify the objective of our data analysis.

Finally, I would like to mention the potential that we can tap into by realising what data we are missing. This is something that David Hand[^(36)](#chapter1.xhtml_fn1_36) has called *dark data* in analogy to the dark matter that composes much of the universe. The data we have and measure does not necessarily capture all the information that is required to answer the questions we have. I would like to think that this is also reflected in the models we create with that data. Remember the data we do have. that there are not perfect models, just good enough ones. And we can extend that maxim by saying, “just good enough given the data we do have”. Be mindful of this!

## 1.6 Presenting Answers Visually

I would like to finish this chapter by talking about the use of visuals to present the answers we have obtained from the data analysis workflow we talked about in the previous section. Many outputs we may generate such as reports or dashboards do end up making use of visual representations of the analysis done. This includes tables, charts, graphics and other visual cues that tell the story of the outcomes we have generated.

Representing data in tables can be a good way to drive a summary of the data. However, you would not like your audience to hunt for the patterns that drive your analysis in a long list of numbers. Instead, you may want to present a nice, elegant chart that is easy to understand and drives the point you want to make.

Our data and the statistical analysis we perform on it does tell a story. Presenting the answers to our questions should fit the audience that we are addressing. This can be made a much easier task by asking the following three questions:

1.  **What** is the purpose of generating a visual output for our data?

2.  **Who** are we intending to communicate that purpose to?

3.  **How** can we visualise that purpose in the best possible way?

The answers to those questions will start shaping up the visual outputs we need to design. However, that is just the beginning of the story. It is not uncommon to see some very cluttered visualisations, and this is because there may be a tendency to present anything and everything. The end result is not only a busy visual but also one that misses the point of the message we are trying to create, leaving our audience trying to figure out what we are trying to convey at best, or utterly confused at worst.

Our visuals are not about us, but instead about two things:

1.  the data analysis performed, and more importantly

2.  making sure our audience gets our message in a clear and concise manner.

That is why we should avoid the temptation of including everything, and instead make sure that we are using the visuals that are in line with the purpose of our communication.

In the latter part of this book we will look at some aspects of data visualisation that will help us make decisions about the best way to present our results. Bear in mind that this part of the statistical work has a firm overlap with design and as such it may be a good opportunity to add your own creative flare to the work you do. Having said that, be mindful of adding extra design elements that may end up distorting or adding ambiguity to the statistical message.

OK, let us get started with a bit of Python!

# 2Python Programming Primer

DOI: [10.1201/9781003160359-2](https://doi.org/10.1201/9781003160359-2)

Python programming is a lot of fun. No wonder the language is becoming ever more popular and used in academic and commercial settings. As programming languages go, Python is versatile and with a very gentle learning curve. The emphasis it puts on readability and productivity does help its cause.

Python was created around 1989 by Guido van Rossum who continued to be Python's *Benevolent Dictator for Life* until his “permanent vacation” announcement in 2018\. He named the language after the British comedy troupe *Monty Python* and it has nothing to do with the snake that bears the same name. In this chapter we will cover some of the most important aspects of programming with Python. As a modern language, Python exploits the paradigms of object orientation and a lot can be said about this. However, we are not going to cover those aspects of the language here, instead we will concentrate on the basics that enable the use of programming in an interactive way.

Python's attention to readability means that almost anyone can pick up a piece of code and understand what the programme is doing. We mentioned above that Python can be used interactively which is enabled by the fact that Python is an interpreted language. This means Python executes code without having to translate it into machine-language instructions. In contrast, compiled languages such as C/C++, FORTRAN or Java get executed by the computer's CPU. It can be argued that interpreted code may run less quickly than compiled code, but by the same token we can execute the same programme on multiple platforms without modification.

The Python programmer community has the advantage that the standard library of the language is quite powerful and comprehensive. Sometimes this is referred to as having “batteries included”. Some of those batteries are things such as working with file system directories and reading files, manipulating strings, parsing JSON and XML, handling CSV files and database access, multiprocessing, mathematics, etc. Some of the more idiosyncratic features of the language include the use of indentation to mark blocks of data, the lack of punctuation to mark the code statements and the use of idiomatic shorthand notation known as “pythonic style”.

If you are a seasoned ninja Pythonista you may want to skip this chapter. You may be interested in a refresher and if so you are more than welcome to continue reading. If you are a newcomer to the Pythonista community, you are welcome. Please do take a look at this chapter and enjoy the party.

## 2.1 Talking to Python

Having a dialogue is an enriching experience, from talking to friends and family to interacting with colleagues and collaborators. Performing data analysis as a form of dialogue with our data is a more rewarding exercise that can tell us where to move next depending on the answers we are getting. The capabilities that Python offers us in this regard are well suited. Not only are we able to run batch scripts to perform an established pattern of analysis and even produce reports programmatically, but we are also able to establish a dialogue with the data we are analysing thanks to the flexibility and interactivity provided by the Python ecosystem.

Python in an interpreted language. This means that the programmes we write are executed one statement at a time. In a simplified way, we are asking the computer to read the statements provided, evaluate them, provide us with an answer and move to the next statement. This cycle is sometimes called REPL:

1.  **R**ead the user input.

2.  **E**valuate the commands provided.

3.  **P**rint any results if available.

4.  **L**oop back to step 1.

The REPL is one of the most attractive features of Python. One implementation that has gained the hearts of many data scientists and statisticians, as well as scientists in general, is the Jupyter notebook. The notebook gives us a fully fledged IDE that lives in a plain JSON file and is rendered as a website. We can use the REPL to ask Python to extract, load and transform our data in an interactive manner, executing code in each of the cells in the notebook. Interactivity is not exclusive of the Jupyter notebook, indeed this can be achieved even with an interactive terminal such as the iPython shell, but it may not be an experience rated highly by all.

Another important feature that is often cited as an advantage of the Python ecosystem is the plethora of modules that are readily available to the Pythonista community. We will be discussing in more detail the use of some of those modules or libraries, but as a starter we can mention a few of the more popular ones used for statistical analysis and data science. For example, NumPy is a module that lets us carry out numerical analysis work extending Python to use multidimensional arrays and matrices. With this we can do computational linear algebra and other mathematical operations needed in statistical work. Further to that, we have the SciPy module which builds on the functionality provided by NumPy extending library to include implementations of functions and algorithms used in many scientific applications.

As you can see, Python programmers are able to use the modularity of Python to extend existing libraries or modules. A great example of the power of that extensibility is the pandas module. It uses, among other modules, NumPy and SciPy to enable us to carry out panel data analysis with the use of dataframes, i.e. extensions to the arrays used in NumPy for example. Within pandas we are able to do data manipulations and analysis including plotting. This is thanks to the use of a library widely used for visualisation purposed in Python: Matplotlib. In terms of statistical analysis, there are some useful implementations of algorithms used in the area within NumPy and SciPy. More targeted approaches are provided by modules such as Statsmodels for statistical modelling and Seaborn for statistical data visualisation.

We have mentioned that Python is an interpreted language and this brings about another aspect that makes code written in Python flexible and portable. This means that unlike compiled programmes, the scripts we develop in Python can be executed in machines with different architectures and operating systems. Python interpreters are available in Windows, Mac and Unix/Linux systems and your work can be run in any of them, provided you have the correct version installed.

Talking about Python versions, in this book we are working with version 3.x. Remember that Python 2 was sunset on January 1, 2020\. This means that there will be no more releases for that version and should there be any security patches needed or bugs that need fixing, there will not be any support from the community. If you or your organisation, school, university, or local Pythonista club are using Python 2, consider upgrading to the next version as soon as you can.

If you want an easy way to install the latest version of the language, I usually recommend looking at the Anaconda distribution[¹](#chapter2.xhtml_fn2_1), built by Continuum Analytics. It offers an easy way to install Python and a number of modules that can get you ready to go in no time. You may also want to look at Miniconda in case you want a streamlined version of the distribution. If you do use it, please remember that you may have to install individual modules separately. You can do that with the help of package managers such as pip, easy-install, homebrew or others. As you can imagine, there are other ways to obtain Python and any of them should be suitable for the explanations and code that will be used in the rest of the book.

### 2.1.1 Scripting and Interacting

We now understand that Python can be used in an interactive manner. This can be done for instance in a terminal or shell to establish a dialogue with Python. This is only one part of the story. We can actually use Python in a more traditional way by writing the entire sequence of commands we need to execute and run them in one go without interrupting the computer. Depending on the type of analysis, you have the flexibility of using one approach or the other. In fact you can start with an interactive session and once you are happy with the results, you can save the commands in a stand-alone script.

We mentioned above using a terminal or shell to interact with Python. A shell lets us access the command line interface, where we can input text to let our computer know what to do using text. In the case of Python we may want to use something like an iPython shell to run Python commands. Within the shell we can see the result of the commands we issue and be able to take the output of the latest code executed as input for the next. This is very useful in prototyping and testing.

One disadvantage of using the shell directly is that, although we can interact with Python, we are not able to persist or save the programmes we write. In many cases you would like to save your programmes so that you can use them at a later point in time. In those cases you may want to use scripts. These are simple text files that can be executed with the Python interpreter. If you have saved your script with the name myprogramme.py, you can execute it from the terminal as follows:

![](images/comp02_1.jpg)

We are assuming that the script has been saved in the local path. In this way we can run the programme as many times as we want; we can also add instructions and extend our analysis.

For the purposes of the explanations and implementations shown in this book, we will make the assumption that you are using an interactive shell such as iPython. This will let us break the code as we go along, and when appropriate, we can see the output we are generating. You may decide to save the commands in a single script for reuse. The code will be presented with a starting diple (>) to indicate that a command has been entered in the shell. Here is an example:

![](images/comp02_2.jpg)

As you can see, when running this command Python prints out the answer. Remember that we are using the REPL and Python is printing the result of the operation for us.

In other cases we may need to show more than one command in our explanations. In those cases we will be presenting the code in a script format and we will not show the diple. The same will be done for the cases where the REPL is not expected to print the result. For example, in the case of assigning a value to a variable, the interactive shell does not print anything. In this case the code will be presented as follows:

![](images/comp02_3.jpg)

The commands we issue to communicate with Python are enough for the interpreter to know what it is required to do. However, with the principle of readability in mind, human interpreters or our code are better off when we provide extra explanations for what we are trying to achieve. This is where comments come in handy. A comment in Python is created with a hash symbol, #. Here is an example:

![](images/comp02_4.jpg)

In the example above we have assigned the value 3.141592 to the variable called pi and have done so with the help of the = sign. Note that Python is ignoring everything after the hash symbol. The most typical way to enter comments is to start a line with a hash. Including comments in our programme makes it easier for other programmers to understand the code. An added advantage of using comments is that we can remove some lines of code from execution without deleting them from our script. We simply comment them out, and if we need them again, we can always remove the hash.

### 2.1.2 Jupyter Notebook

Having interactive shells is great as we can see the outcome of the code we have written as it executes. In many cases this is enough but sometimes we would like a bit more than readability in a plain-looking terminal. Wouldn’t it be great to be able to have that interactivity together with a way in which the comments we add are formatted nicely and even include pictures or plots as well as being able to share the script not only with other programmers but a more general audience?

Well, all that and more is possible with the Jupyter notebook. As the name indicates, a notebook provides us with a way to keep our programmes or scripts annotated and we are able to run them interactively. Code documentation can be done beyond the simple use of comments as the notebook understands markdown and it is presented as part of a a web-based interface.

A Jupyter notebook is effectively a JSON file and it lets us include plain text, mathematical expression and inline graphics as well as other rich media such as websites, images or video. The notebook format has the extension .ipynb so you can easily recognise one. In many cases though, it is not possible to open a notebook directly by double-clicking in the file. Instead, you open it via the Jupyter web interface. Portability is the name of the game with Jupyter notebooks and this means that we can convert our files into plain Python scripts or even create presentations, export to PDF or HTML and even LaTeX files. Furthermore, the Jupyter project supports the use of other programming languages. We recommend that you use notebooks as you work through the content of the book. We will not show a Jupyter interface to facilitate readability for the book.

## 2.2 Starting Up with Python

Up until now we have been talking about the benefits of using Python and how the interactive capabilities of an interpreted language are well suited to our needs in data analysis and statistics. Furthermore, in the brief examples above we have seen how Python uses well-known notation to perform arithmetic operations such as subtraction (-) and I am sure you can see how other operators fit in within that syntax. These operators are shown in [Table 2.1](#chapter2.xhtml_tbl2_1), perhaps the one operator that needs some attention is the exponentiation, which is represented with a double asterisk, **. These operators are available to be used with numbers, and like many other programming languages Python has types. Let us take a look.

[Table 2.1:](#chapter2.xhtml_b2tbl2_1) Arithmetic operators in Python.

| Operation | Operator |
| --- | --- |
| Addition | + |
| Subtraction | - |
| Multiplication | * |
| Division | / |
| Exponentiation | ** |

### 2.2.1 Types in Python

In Python we do not need to declare variables before we use them and furthermore, we do not have to tell the interpreter what type the variables or objects are. Each variable we create is automatically a Python object. Instead, Python is a dynamically typed language. This means that the type of an object is checked as the code runs and the type is allowed to change over its lifetime. However, we still need to know some of the basic types supported in Python so that we can build other objects. Let us take a look.

### 2.2.2 Numbers: Integers and Floats

As you can imagine, Python can be used as a calculator and therefore supporting numbers is part and parcel of this use case. Python supports two basic number types: Integers and floating point numbers, in Python called floats. In that way it is possible for us to assign an integer value to a variable as follows:

![](images/comp02_5.jpg)

Remember that assignation does not require Python to print anything as a result. It is possible for us to check the type of an object with the command type:

![](images/comp02_6.jpg)

Python will let us know what type of object we are dealing with; in this case the object magic is of type integer. Let us see an example for a floating point number:

![](images/comp02_7.jpg)

In this case we can see that the type of the object trick is float. Notice that since Python is dynamically typed we can mix integers and floats to carry out operations and the Python interpreter will make the appropriate conversion or casting for us. For example:

![](images/comp02_8.jpg)

You can check that the result of the operation above results in a float:

![](images/comp02_9.jpg)

We can cast the type of a variable too. For example, if we require the result stored in trick2 to be an integer we can do the following:

![](images/comp02_10.jpg)

We can see that if we print the value assigned to trick2 after the casting operation above, we get an integer. We can see that as it has no decimal part:

![](images/comp02_11.jpg)

We are using functions to do the casting for us, these include:

*   int() creates an integer number from an integer literal, a float literal by removing all decimals, or a string literal (so long as the string represents a whole number)

*   float() creates a float number from an integer literal, a float literal or a string literal (so long as the string represents a float or an integer)

*   str() creates a string from a wide variety of data types, including strings, integer literals and float literals

Take a look at these examples:

![](images/comp02_12.jpg)

We mentioned strings above, but we have not said what they are. Not to worry, let us string along.

### 2.2.3 Strings

A sequence of characters is called a string. Strings in Python are defined by enclosing the characters in question in either single (’ ’) or double quotes (‘‘ ’’). Here are a couple of examples:

![](images/comp02_13.jpg)

Strings can be used to print messages to the standard output with the help of the print function:

![](images/comp02_14.jpg)

We can check the type of example1 as we have done before:

![](images/comp02_15.jpg)

As we can see the type of the variable is reported to be a str or a string.

Python knows how to add to numbers, and should we use the + operator between two strings, Python knows what to do. Instead of giving an error, it overloads the operator to concatenate the two strings:

![](images/comp02_16.jpg)

If you program in other languages, the statement above may look surprising. In Python is it possible to assign multiple values to multiple variables in one single line of code. This is part of the pythonic style of coding mentioned at the beginning of this chapter. In the statement above we are assigning the value ‘‘Live Long’’ to the variable vulcan, whereas the variable salute has the value Prosper. Furthermore, in the concatenation we have added the string ’ and ’ to get the traditional salute made famous by Mr. Spock.

It is important to note that the operator would not work if we were to mix strings and either floats or integers. Let us take a look:

![](images/comp02_17.jpg)

We can see that Python is telling us in the error message that we cannot concatenate the two values. Instead, we can use casting to correct for this as follows:

![](images/comp02_18.jpg)

Note that there is no space between the g and the 3 characters as we never asked for one!

Python also overloads the multiplication operator * to be used with strings and in this case it replicates the string. For example:

![](images/comp02_19.jpg)

Finally, it is possible to create strings over multiple lines with the use of triple single or double quotes. This is also useful to define docstrings for functions

![](images/comp02_20.jpg)

There are a few other tricks that strings can do and we will cover some of those later on. One more thing to mention about strings is that they are immutable objects. This means that it is not possible to change individual elements of a string. We shall discuss more about immutable objects in the context of tuples in [Section 2.3.3](#chapter2.xhtml_sec2_3_3).

### 2.2.4 Complex Numbers

We have seen that Python understands the use of numbers such as integers and floats. If you are interested in doing mathematical operations, we may also be interested in using complex numbers too, and Python has you covered. In a very engineering style, Python denotes the imaginary number $i = \sqrt{- 1}$ as j, and so for a number *m*, mj is interpreted as a complex number.

Let us see an example: If we want to define the complex number *z* = 42 + 24*i* we simply tell Python the following:

![](images/comp02_21.jpg)

As any complex number, we can get its real and imaginary parts. Let us take a look:

![](images/comp02_22.jpg)

You can see that Python is casting the integer numbers used to define z as floats. The curious among you may have noticed a few interesting things in the string above. First, we have broken out our statement into several lines of code with the use of a backslash (\). This helps with readability of the code. Furthermore, we have used a string method called format that helps format specified values and insert them in the given placeholders denoted by the number inside curly brackets. In that way, the value of z.real is replaced in the {0} placeholder for example.

You may also have noticed that we have referred to the real and imaginary parts with .real and .imag. These are methods of the complex type. This makes sense when we remember that each entity in Python is an object. Each object has a number of possible actions they are able to perform, i.e. methods.

There is an alternative way to define a complex number in Python: The complex() function:

![](images/comp02_23.jpg)

As you can imagine, Python knows how to do complex arithmetics:

![](images/comp02_24.jpg)

Python has a couple of modules that extend its functionality to define mathematical functions. For real numbers we can use math and for complex numbers we have cmath.

## 2.3 Collections in Python

An organised group of objects acquired and maintained for entertainment, study, display or simply for fun is known as a collection. I am sure you have one yourself, even if you do not know it or want to admit it. Some of us collect stamps, mugs, frogs or cats. Whatever you collect, each item in your collection is important. The collection itself may get bigger or smaller over time, and sometimes you would like to know where each item is. Well, Python has a pretty good idea of what collections are too and in fact they work in a similar manner to the collection of ornamental plates you keep in the attic.

A collection in Python is effectively a container type that is used to represent different data type items as a single unit. Depending on the use case, different collection types have ways to manipulate data and manage storage. Python has four collection types: **Lists, sets, tuples** and **dictionaries**. Let us take a look at each of them. Collections are said to be iterables. In Python an iterable is an object that can be used as a sequence. We are able to loop over an iterable and thus access the individual items. This, as we shall see, is a very useful feature of the language.

### 2.3.1 Lists

A list is a useful collection that I am sure you already know how to use. We all maintain a list of things to do, or a shopping list, or a list of friends and foes. In Python a list is a very versatile type that puts items in a sequence. The items in a Python list can be of different types and they can be accessed one by one, they can be added or deleted, and you can sort them or loop through them.

A list in Python is defined with square brackets, [ ]. Lists are mutable objects and therefore it is possible to change individual elements in a list. Furthermore the items in a list are ordered and we can have duplicates. Let us create a few simple lists:

![](images/comp02_25.jpg)

We mentioned above that you can look at the individual items in our collection, and a list is no different. Since order is important in a list, we can refer to each of the elements in the list by their position. This is given by an index that is part of the list. We can do this as follows:

![](images/comp02_26.jpg)

Note that we are referring to the first element in the list numbers with the index 0\. If you were playing hide and seek with Python it would start counting as: “0, 1, 2, 3, … ”. In the second command above you can also see how we can refer to a sub-sequence in the list. This is often referred to as slicing and dicing the sequence. We refer to the sub-sequence with the help of a colon as start:end, where start refers to the first element we want to include in the sub-sequence and end is the last element we want to consider in the slice.

Since Python counts from 0, the slicing notation means that we are requesting for the last entry in our sub-sequence to be the end-1 element of the original list. In our example, we are asking for the sub-list to read item 2 and up to 4, but not including 4\. That is why only the third and fourth elements of the vulcan list are returned.

A more general way to obtain a slice of a list L sequence is as follows:

$$\begin{array}{r} {L\lbrack start:end:step\rbrack,} \end{array}$$ (2.1)

which lets us traverse the list with an increment given by step, which by default has the value 1\. We can also omit the start and/or end to let Python know that we want to start at the beginning of the list and/or finish at the end of it.

We can use negative indices to slice our list from the end. In this case the last item has the index −1, the next one −2 and so on. We can see how the indices and the slicing operator work in the picture shown in [Figure 2.1](#chapter2.xhtml_fig2_1). We can think of each of the letters shown to be individual items in a list. However, you may be surprised to find out that strings can actually be sliced and diced in the same way as lists. Let us look at slicing the word shown in [Figure 2.1](#chapter2.xhtml_fig2_1):

![](images/comp02_27.jpg)![](images/ch02_fig003.jpg)

[Figure 2.1:](#chapter2.xhtml_b2fig2_1) Slicing and dicing a list.

List are mutable objects and this means that we can change individual items in the list. Let us create a list to play with:

![](images/comp02_28.jpg)

Let us change the name of our favourite Sci-Fi saga by changing the last four items in our list:

![](images/comp02_29.jpg)

We have changed the item with index 4 to be the letter “W”, index 5 to “a”, 6 with “r” and 7 with “s”.

Immutability also means that we can add elements to a list. We can do this with the append method:

![](images/comp02_30.jpg)

The new element (a period .) is added to the scifi list at the end, increasing the length of the list by one element.

Concatenation of lists is easily achieved with the + operator. Let us concatenated the numbers and vulcan lists:

![](images/comp02_31.jpg)

Since the order of elements in a list is important, the concatenation of lists is not commutative. In other words numbers + vulcan is not the same as vulcan + numbers. Another important thing to note is that lists are not arrays and this means that the + operator will not sum the elements of the list. We will talk about arrays in the next chapter.

We know that lists have order and as they are mutable we are able to change that order. In particular, we can sort the items in our collection. We do this with the sort method. Let us take a look:

![](images/comp02_32.jpg)

We can now call the sort method as follows:

![](images/comp02_33.jpg)

Note that since this is a method, we call it with the dot (.) notation. The sorting is done in place and this means that now our list has changed. We can see that when we print the list we get the Fibonacci numbers from our original list in ascending order. If we wanted them in reverse order we simply pass this as a parameter as follows:

![](images/comp02_34.jpg)

Python also has functions that can act on objects. In this case there is a function for lists that can help us order the items. This is the sorted function and the difference is that the function will create a new object rather than changing the original:

![](images/comp02_35.jpg)

We can check that the original object has not been modified by printing it:

![](images/comp02_36.jpg)

In principle we could have assigned the result of applying the sorted function to a new variable. In that way we can refer to the newly created object at a later point in time.

As before, if we need the elements in descending order we can simply pass the reverse parameter to the function:

![](images/comp02_37.jpg)

The elements of a list can be other types of objects, for example they can be other lists. Let us define a short list of lists as follows:

![](images/comp02_38.jpg)

We can select items in the list:

![](images/comp02_39.jpg)

and continue drilling down to obtain the sub-elements in the lists that comprise the main list:

![](images/comp02_40.jpg)

We can obtain the length of a list with the len function. For example:

![](images/comp02_41.jpg)

In this case we can see that the list m has 3 elements.

Please note that it is not possible to simply copy a list by assignation. In other words list2 = list1 does not result in a copy of list1. Instead it is a reference to it and any changes made to list1 will be made to list2. If you require a copy, you need to use the copy() method. Other methods you can use with lists can be seen in [Table 2.2](#chapter2.xhtml_tbl2_2).

[Table 2.2:](#chapter2.xhtml_b2tbl2_2) List methods in Python.

| List method | Description |
| --- | --- |
| append(item) | Add item at the end of the list |
| clear() | Remove all items |
| copy() | Copy the list |
| count(value) | Number of items with the given value |
| extend(iterable) | Add items of an iterable at the end of the current list |
| index(value) | Index of the first item with the given value |
| insert(position, item) | Add item at the specified position |
| pop(position) | Remove item at given position |
| remove(value) | Remove item with given value |
| reverse() | Reverses the order of the list |
| sort(reverse=True&#124;False, key=func) | Sort the list, func is a function to specify sorting |

### 2.3.2 List Comprehension

There is a very pythonic way of creating lists. This is known as *list comprehension* and it lets us create a new list based on the items of an existing one. For example, we can take a list of numbers and create a new one whose elements are the square of the original items:

![](images/comp02_42.jpg)

In a more traditional way, the code above could be written in an explicit for loop using a counter. As we shall see, we do not need counters in Python when using an iterator and this can be used to our advantage as we can include the for loop inside the list definition as shown above.

Moreover, the syntax can accommodate the use of a condition too. The full syntax is as follows:

$$\begin{aligned} \text{newlist} & {= \lbrack\text{expression}\mathbf{for}\text{item}\mathbf{in}\text{iterable}} \\ & {\mathbf{if}\text{condition==True}\rbrack.} \end{aligned}$$ (2.2)

Let us look at an example:

![](images/comp02_43.jpg)

In this case we are telling Python to create a list of lists. Each element in our list l3 is a list whose elements are a number and its square. We are reading the elements of list l1 and only applying the operation if the item from l1 is smaller or equal to 3\. All that in a single line of pythonic code!

### 2.3.3 Tuples

We have seen that a list is an ordered sequence that we can change. What happens if we want to use a sequence where order is important, but we also require it to be immutable? Well, the answer is that we need to use a tuple. The items of a tuple can also be of different types but immutability means that we are not able to change the items. Tuples support duplicate values too and we define a tuple in Python with round brackets, (), and each element in the tuple is separated with a comma.

Let us take a look at some tuples:

![](images/comp02_44.jpg)

The items in the variables defined above are the same as in the previous section. The main difference is that these variables are tuples instead of lists. We can see this as they have been defined with round brackets. We can ask for the type to make sure:

![](images/comp02_45.jpg)

We know that tuples are iterables where order is important. This means that we can use the colon notation we learned in [Section 2.3.1](#chapter2.xhtml_sec2_3_1) to slice and dice our tuples:

![](images/comp02_46.jpg)

Notice that in the example above, the result of the slicing command returns a sub-tuple. You can also use negative indices as we did for lists and the diagram shown in [Figure 2.1](#chapter2.xhtml_fig2_1).

As we have mentioned above, immutable objects cannot be changed. In other words, we cannot add or remove elements and thus, unlike lists, they cannot be modified in place. Let us see what happens when we try to change one of the elements of a tuple:

![](images/comp02_47.jpg)

Similarly we are not able to apply a method to sort a tuple in place. However, we can create a new list whose elements are the sorted items from the original tuple. We can do this with the sorted function. Let us define a tuple as follows:

![](images/comp02_48.jpg)

We can now apply the sorted function to the tuple:

![](images/comp02_49.jpg)

We mentioned above that the result would be a list and we can see that, as the object above is printed with square brackets. We can check this with the type command:

![](images/comp02_50.jpg)

This behaviour is due to the immutability of tuples. Since we cannot change the tuple directly we transform it into a list. This also means that the number of methods available for tuples is limited too, as shown in [Table 2.3](#chapter2.xhtml_tbl2_3).

[Table 2.3:](#chapter2.xhtml_b2tbl2_3) Tuple methods in Python.

| Tuple method | Description |
| --- | --- |
| count(value) | Number of items with the given value |
| index(value) | Index of the first item with the given value |

Let us look at a couple of examples:

![](images/comp02_51.jpg)

We can see that there are two items with the value 1 in the tuple t1, and that the first item with value 1 is in the position with index 3, i.e. the fourth element in the tuple. We can obtain the length of a tuple with the len function:

![](images/comp02_52.jpg)

The immutability of tuples may be a strange thing if you are coming from other programming languages. You may be asking yourself, why do they exist? Well, the answer is that their use indicates to other programmers, and indeed to the Python interpreter, that the programme contains an object that will never change, which means that they also offer some performance optimisations.

A useful way to create a tuple is via the zip() function. It takes one or more iterables as input, and merges them item by item based on their indices. The result is a tuple **iterator**. An iterator is an object used to iterate over an iterable object. The iterator that results from the application of zip() yields tuples on demand and can be traversed only once. Let us zip the list numbers with the tuple vulcan_tuple as follows:

![](images/comp02_53.jpg)

As you can see, the result is an object of class zip. If you try to print the object directly, you get a strange result:

![](images/comp02_54.jpg)

This is because we are trying to print an iterator. Instead, we need to ask Python to yield the items one by one until the iterable is exhausted. We can do this with a for loop as we will see in [Section 2.4.4](#chapter2.xhtml_sec2_4_4) or by passing the request to a list as follows:

![](images/comp02_55.jpg)

We can see how the association worked and we can use this as a form of dictionary to get the name of the numbers in vulcan. Perhaps though, we can use an actual dictionary for these purposes. Let us take a look.

### 2.3.4 Dictionaries

How do we go about counting from 1 to 3 in Vulcan? Well, it is only logical to ask the Enterprise computer to give you some information and what we will get is effectively a dictionary. Like a human dictionary, a Python one lets us find the information associated with a key. We do not have to iterate over every entry in the dictionary to find the information, we simple search for it by key. A dictionary in Python is made out of *key* and *value* pairs.

We define a dictionary in Python with the use of curly brackets, { }. Each key-value pair is constructed with a colon (:) between the key and the value and pairs are separated from each other by a comma. Let us take a look at some examples:

![](images/comp02_56.jpg)

With the dictionary above we can check the rank of each of the senior command officers on the Enterprise. The keys in this case are strings, and that is the typical case. In general the keys of a dictionary can be any immutable Python object including numbers, strings and tuples. The value associated with a particular key can be changed by reassigning the new value to the dictionary item with the correct key. This means that dictionaries are mutable and duplicate keys are not allowed.

We can obtain the value for a given key as follows:

![](images/comp02_57.jpg)

In this case the result is a list. In general, the value associated with a key can be any object. Since the result of that particular entry is a list, we can ask for the *n*-th element of the list:

![](images/comp02_58.jpg)

If we attempt to search for a key that does not exist, Python will let us know that there is an error.

![](images/comp02_59.jpg)

However, as dictionaries are mutable we are able to add new key-value pairs:

![](images/comp02_60.jpg)

Furthermore, we can change the value associated with a key simply by reassigning the new value. We can, for example, correct the rank of Scotty:

![](images/comp02_61.jpg)

You may be interested in getting to see all the keys in the dictionary and there is a method that lets us do just that: keys():

![](images/comp02_62.jpg)

The object created is a view object which provides a dynamic view of the dictionary's entries. They can be iterated over and work in a similar way to a list. Let us update our dictionary and print the content of names:

![](images/comp02_63.jpg)

As we can see, the addition of Mr McCoy to the dictionary was immediately picked up by the viewer object names, no need to update it separately. The same behaviour happens for two other methods, one to see all the values values() and one for the key-value pairs items():

![](images/comp02_64.jpg)

In the code above we have added Mr Sulu to our dictionary and created two new view objects, one with the values associated with the keys in the dictionary and a second one with the associated pairs. Let us look at the contents:

![](images/comp02_65.jpg)

You can see that the view object that corresponds to the items in the dictionary is made of tuples containing the key and value for each entry.

In [Section 2.3.2](#chapter2.xhtml_sec2_3_2) we saw how list comprehension can help us create lists in a streamlined manner. We can apply the same logic to the creation of new dictionaries in Python. In this case we also use the pythonic style of multiple assignation. Dictionary comprehension is also able to take a condition if necessary. Let us create a dictionary out of the zipped translate object we created in [Section 2.3.3](#chapter2.xhtml_sec2_3_3):

![](images/comp02_66.jpg)

We are taking each item in the zip object and assigning the values to two variables: k for the key and v for the value. We then use these variables to construct the entries of our new dictionary as k:v. The result is a new dictionary that works in the usual way:

![](images/comp02_67.jpg)

With a zip object there is another more succinct way to create the dictionary without comprehension. We could have simply used the dict() function:

![](images/comp02_68.jpg)

In [Table 2.4](#chapter2.xhtml_tbl2_4) we can see some of the dictionary methods we have described along with others that can be useful in your work.

[Table 2.4:](#chapter2.xhtml_b2tbl2_4) Dictionary methods in Python.

| Dictionary method | Description |
| --- | --- |
| clear() | Remove all items |
| copy() | Copy the dictionary |
| fromkeys(keys, val) | Dictionary with the given keys. val is optional and is applied to all keys |
| get(key) | Value of given key list |
| items() | View of all key-value pairs |
| keys() | View of all keys |
| pop(key) | Remove entry with given key |
| popitem() | Remove last inserted entry |
| setdefault(key, val) | Returns the value of specified key. If key does not exist it inserts it with the specified val |
| update(dict) | Inserts dict into the dictionary |
| values() | View of all the values |

### 2.3.5 Sets

A set is a collection that covers some aspects that are not included in the collections we have discussed so far. If you remember your set theory course from school, using Venn diagrams and things like intersections, unions and differences, then you are ready to go. No worries if that is not the case, we shall cover this below.

In Python, a set is an unordered collection whose elements are unique and they cannot be changed, although we can add new ones. We can create a set with the use of curly brackets, { }. We used them to create dictionaries, but in this case we have single elements separated by commas instead of key-value pairs. Let us create an initial set based on Cylons:

![](images/comp02_69.jpg)

We can see that the type of the object significant_seven is a set. You can see that the definition above has multiple copies of some of our favorite antagonist characters in Sci-Fi. However, it does not matter how many copies we have of each model, there are only 7 models in this set. So, there may be a Sharon “Boomer” Valerii as a sleeper agent in Galactica, or a Sharon “Athena” Agathon in Caprica, but both are a Cylon 8 model. The same with the many copies of Cylon model 6: Caprica Six talking to Baltar, or Gina Inviere in *Pegasus* or Natalie leading the rebels versus Cylon model 1\. All of them are instances of the same model and the set should only contain one entry for them. Let us see if that is the case in our set:

![](images/comp02_70.jpg)

An alternative way to create a set is via the set() method. All we have to do is pass an iterable with the elements that need to be included in the set. Let us create some sets with the rest of the Cylon models. First, there is of course the extinct model 7 dubbed “Daniel”:

![](images/comp02_71.jpg)

Finally, we cannot forget to mention the final five:

![](images/comp02_72.jpg)

Please note that the items that we use to create a set have to be immutable, otherwise Python will complain. For example, if you pass a list an error is returned:

![](images/comp02_73.jpg)

However, we are able to pass a tuple, because they are immutable:

![](images/comp02_74.jpg)

If we pass a string to the set() method we obtain a set of characters in the string:

![](images/comp02_75.jpg)

However, items placed in curly brackets are left intact:

![](images/comp02_76.jpg)

We can have empty sets; we simply pass no arguments to the set() method, or include no elements in between the curly brackets:

![](images/comp02_77.jpg)

We can check the size of a set with the len() method:

![](images/comp02_78.jpg)

We can check for membership using the in keyword:

![](images/comp02_79.jpg)

Phew! So we know that President Roslin is not a Cylon but Senior Petty Officer Galen Tyrol is indeed a Cylon!

A lot of the operations that we have used for other collections are not possible for sets. For instance, they cannot be indexed or sliced. Nonetheless, Python provides a whole host of operations on set objects that generally mimic the operations that are defined for mathematical sets.

One of the most important operations to carry out over a set is the union. A union contains all the items of the sets in question and any duplicates are excluded. We can create the union of sets with the union method:

![](images/comp02_80.jpg)

Another way to obtain the union of sets is with the pipe operator |. Note that it lets us get the union of more than two sets:

![](images/comp02_81.jpg)

Let us create a new set containing some of the officers in Galactica:

![](images/comp02_82.jpg)

Another important operation is the intersection of sets. The operation results in the items that exist simultaneously in each of the sets in question. We can use the intersection() method or the & operator. Let us see who are the Cylons in our officers set:

![](images/comp02_83.jpg)

This will give us a set that contains those who are officers in Galactica and who are also Cylons. In this case, this corresponds to Chief and Galactica's XO. Well, our Cylon detector needs to be better, right? We could detect the presence of two of the final five, but a copy of model number 8 has infiltrated Galactica. Let us try to rectify this situation.

We can do this by adding elements to the set. Although the elements in a set are immutable, sets themselves can be modified. We can add elements one by one with add() or update the set with the union of sets using update():

![](images/comp02_84.jpg)

Let us see if our Cylon detector is working a bit better. We can run the intersection operation on the updated set and officers:

![](images/comp02_85.jpg)

There you go, we can now detect the presence of the Cylon infiltrator!

It is possible to check for humans in the officers set by taking out the Cylons. We can do this with the difference() method, which will return the set of elements that are in the first set but not in the second. The same operation can be done with the minus sign (-):

![](images/comp02_86.jpg)

With the difference operation we go through the sets from left to right. This means that the operation is not commutative. Let us take a look:

![](images/comp02_87.jpg)

We may be interested in getting all the elements that are in either of two sets but not in both. In this case we can use the symmetric_difference operation. This is effectively equivalent to subtracting the intersection of the sets in question. For more than two sets we can use the ^ operator too. Let us take a look at the symmetric difference of officers and cylons:

![](images/comp02_88.jpg)

There are a number of other methods that we can use with sets and some of them are shown in [Table 2.5](#chapter2.xhtml_tbl2_5).

[Table 2.5:](#chapter2.xhtml_b2tbl2_5) Set methods in Python.

| Set method | Description |
| --- | --- |
| add(item) | Add item to the set |
| clear() | Remove all elements |
| copy() | Copy the set |
| difference(set) | Difference between sets |
| discard(item) | Remove item from set. If item not in set return None |
| intersection(set) | Intersection of sets |
| isdisjoint(set) | Check if two sets have a intersection |
| issubset(set) | Check if another set contains this one |
| issuperset(set) | Check if this set contains another one |
| pop(item) | Return and remove item from set |
| remove(item) | Remove item from set. If item not in set raise an error |
| symmetric_difference(set) | Symmetric difference between sets |
| union(set) | Union of sets |
| update(set) | Update set with the union of this set and others |

## 2.4 The Beginning of Wisdom: Logic & Control Flow

We have now a better understanding of how Python works and some of the types and objects that are available to us out of the box. However, as Mr. Spock has said, *“Logic is the beginning of wisdom, not the end,”* and indeed we are able to use some wisdom in Python thanks to the logical operators available to us. With them we are able to control the flow of a programme to construct algorithms.

In Python, line breaks and indentation define blocks of code. This means that in Python, whitespace is important. Unlike other programming languages, there are no curly brackets to define blocks, or there is no need for other extra symbols like semicolons. There is, however, the need to use a colon to start classes, functions, methods, and loops as we shall see. It is only logical to get started.

### 2.4.1 Booleans and Logical Operators

We have discussed some of the types in Python including integers, floats and strings. One type that we have not mentioned yet is the Boolean type. Boolean values represent one of two values: True or False. Please note that in Python we write these two values with capital letters. We get these values when we run comparisons between two values, for example:

![](images/comp02_89.jpg)

As we can see Python returns True for the first comparison and False for the second comparison. We can see that the type of the result is a bool:

![](images/comp02_90.jpg)

In Python we can combine our comparisons to perform logical operations such as and, or and not. In [Table 2.6](#chapter2.xhtml_tbl2_6) we can see the comparison and logical operators available to us. We can use this to create more complex comparisons as in the next examples:

![](images/comp02_91.jpg)

[Table 2.6:](#chapter2.xhtml_b2tbl2_6) Comparison and logical operators in Python.

| Operation | Operator |
| --- | --- |
| Equal | == |
| Different | != |
| Greater than | > |
| Less than | < |
| Greater or equal to | >= |
| Less or equal to | <= |
| Object identity | is |
| Negated object identity | is not |
| Logical AND | and |
| Logical OR | or |
| Logical NOT | not |

Boolean operators are a must when having to write programmes in any language as they let us make decisions about the flow of our analysis or algorithm execution. This is what we call control flow. Let us look at controlling the flow of our programmes in Python.

### 2.4.2 Conditional Statements

Being able to decide what to do next depending on the result of a previous operation is an important part of programming. We can do this with the help of the Boolean operations we discussed in [Section 2.4.1](#chapter2.xhtml_sec2_4_1). A conditional statement lets us decide what to do if a condition is fulfilled, otherwise we can take a different action or actions, as we can add other conditions too. In Python we can do this with the following syntax:

![](images/comp02_92.jpg)

We can see a diagram representing the control flow of a conditional statement in [Figure 2.2](#chapter2.xhtml_fig2_2).

![](images/ch02_fig004.jpg)

[Figure 2.2:](#chapter2.xhtml_b2fig2_2) Conditional control flow.

Please note that each block of actions after each test expression is indented at the same level. The moment we go back to the previous indentation level, the block is automatically finished. Note that the colon (:) following each expression is required.

The expressions we can test can be simple comparisons or more complex expressions that combine the logical operators and, or and not. We can test as many conditions as we require with the help of the “else if” operand elif. The conditions are tested in the order we have written them and the moment one condition is met, the rest of the conditions are not tested.

![](images/comp02_93.jpg)

In this case our expression is given by checking set membership. We are interested to know what to do if our Cylon detector tells us whether President Roslin is a Cylon, or whether she is part of the military and democracy has been put in jeopardy. In this case we can breathe as things are all good.

### 2.4.3 While Loop

Repeating a set of actions is also a typical thing to do in programming. Sometimes we do not necessarily know how many times we need to repeat the actions and we only stop when a condition is met. In this case we need to apply a while loop.

![](images/comp02_94.jpg)

See [Figure 2.3](#chapter2.xhtml_fig2_3) for a diagrammatic representation of the syntax above.

![](images/ch02_fig005.jpg)

[Figure 2.3:](#chapter2.xhtml_b2fig2_3) While loop control flow.

You can see a couple of things that are similar to the syntax we saw for conditional statements. First, we need a colon after the condition. Second, the block of code that is executed as long as the condition is True is indented. One more example where whitespace is important in Python.

Please note that if the condition is not True at the beginning of the loop, the block of code will never execute. Also, you need to remember that the test variable in the condition needs to be updated as part of the block of code. Otherwise you end up with an infinite loop and Python will continue repeating the block forever.

We can see how this works for the Enterprise. So long as there is enough dilithium, Captain Picard is able to ask the crew to engage the engine:

![](images/comp02_95.jpg)

As soon as the dilithium reserves are exhausted, we are not able to continue warping around space, the final frontier.

### 2.4.4 For Loop

When we know how many times we need to repeat an action, we are better off using a for loop. Either the number of rounds is provided in advance or, as is typical in Python, we traverse an iterable object such as a list, tuple or a string. Since Python has access to the length of the iterable the number of rounds is determined. In [Figure 2.4](#chapter2.xhtml_fig2_4) we can see how this works. The syntax for a for loop is as follows:

![](images/comp02_96.jpg)![](images/ch02_fig006.jpg)

[Figure 2.4:](#chapter2.xhtml_b2fig2_4) For loop control flow.

Once again we have the colon after defining the sequence to loop over and the indentation to define the actions that need repeating. Let us salute each of the Galactica officers we know:

![](images/comp02_97.jpg)

Let us rewrite the code for Captain Picard and define a range for the dilithium available to the Enterprise:

![](images/comp02_98.jpg)

In the example above we used the range(start, end, step) function to generate a sequence of numbers from start to end−1 in steps given by step.

## 2.5 Functions

That has been a warp! Now that we have a good understanding of the fundamentals of Python, we are able to continue expanding our code to achieve specific goals we have in mind. Many times those goals can be attained by applying the same set of instructions. For instance, we know that Captain Picard prefers his beverage to be *Tea. Earl Grey. Hot* so we may be able to put together the steps in a block of code under the name picard_beverage to get the Captain's order right every time.

We are talking about creating a function with a given name. The function may have input parameters and may be able to return a result. In Python, the syntax to build a function is as follows:

![](images/comp02_99.jpg)

We define a function with the keyword def at the beginning of our block. As before, we need a colon at the end of the first line and the block of code that forms the function is indented. Here is what our picard_beverage function may look like:

![](images/comp02_100.jpg)

We can run the code by calling the function:

![](images/comp02_101.jpg)

In this case our function is not taking any arguments and it returns a string as output. In general a function is able to take arguments arg1, arg2,…, argn that can be used in the block of code that makes up our function. It is possible to define default values for some of these parameters. Parameters with default values must be defined last in the argument list.

In the syntax shown above you can see a line of code that starts with triple quotes. This is called a *documentation string* and it enables us to describe what our function does. You can take a look at the contents as follows:

![](images/comp02_102.jpg)

Let us define a function to calculate the area of a triangle given its base and height:

![](images/comp02_103.jpg)

Notice that height has been given the default value of 1\. This means that we are able to call this function with one parameter, which will be used for the base, and the function will use the default value for height.

![](images/comp02_104.jpg)

In this case we are giving the function only one argument such that the value of 50 is assigned to the base of the triangle and the height is automatically assumed to be 1\. We can provide the second argument to override the default value for height:

![](images/comp02_105.jpg)

The functions we define can make use of the control flow commands that we have discussed and make decisions depending on the parameters provided by the user. For example we can create a function to convert temperatures from centigrade to Fahrenheit and vice versa. We can convert from centigrade to Fahrenheit with the following formula:

$$\begin{array}{r} {F = \frac{9}{5}C + 32,} \end{array}$$ (2.3)

and from centigrade to Fahrenheit with:

$$\begin{array}{r} {C = \left( {F - 32} \right)\left( \frac{5}{9} \right).} \end{array}$$ (2.4)

Let us take a look at creating a function to do the conversion:

![](images/comp02_106.jpg)

We are required to provide a temperature and the scale used for that temperature. When we pass the scale C, the temperature is measured in centigrade and we convert it to Fahrenheit. However, if the scale is F, we are converting from Fahrenheit to centigrade. Notice that if we use any other character the function does not make any conversions and instead it tells us what scales to use. Let us convert 451 Fahrenheit to centigrade:

![](images/comp02_107.jpg)

In some cases we may not need to define a full function as before and instead create an anonymous function that has a single expression. This is called a lambda function and there is no need to name the function, we simply use the following syntax:

![](images/comp02_108.jpg)

where, as before, arg1, arg2,… are the input parameters and expression is the code to be executed with the input provided.

For example, if we require to calculate the square of a number, we could try the following code:

![](images/comp02_109.jpg)

We can then use the object sq as a function. For instance let us calculate the square of 3:

![](images/comp02_110.jpg)

What about if we had a list of numbers and we require to obtain the square of the items in the list. Well, no problem, we can use our lambda function in a list comprehension.

![](images/comp02_111.jpg)

With functions we are able to create reusable pieces of code that can be used to carry out a specific task and make our programmes more readable. As we create more functions to do things for us we can put them together to create useful scripts and modules.

## 2.6 Scripts and Modules

Writing commands to ask the computer to do things for us is lots of fun. However, if we had to retype everything every time we need to execute the commands, things become rather tedious very quickly. Instead, we would prefer to have the capability of writing our commands and saving them for later use. We are able to do this with the help of scripts in Python. These scripts or programmes are plain text files with the extension .py. Furthermore, if we use the interactivity provided by Jupyter, it is also possible to save our notebooks in a JSON formatted notebook with the extension .ipynb.

Python has the advantage of being cross-platform. This means that we can execute our script in any computer that has a Python interpreter with the correct version. All we need to do is open a terminal and invoke Python followed by the name of the file that contains our commands. In the example below we have a script that defines a function called main(). It asks users for a temperature and scale, then makes use of the function conv_temp we created earlier to convert the temperature from one scale to the other one. Finally, the main() function is executed in the same script. Let us tale a look:

![](images/comp02_112.jpg)

We can save this function together with the definition of conv_temp in a file called convert_user_temperature.py. In this case we are asking the user for a temperature t and the scale (C or F). This is provided to us via the input() command. We need to ensure that the value is cast as a float. Finally, the conversion is made with the conv_temp function and the result is printed.

Now that we have saved the script we are able to execute it. Open a terminal, navigate to the place where the script is saved and type the following command:

![](images/comp02_113.jpg)

This is great, we can rerun this script over and over and obtain the results required. We may envisage a situation where other functions to transform different units are developed and expand our capabilities until we end up with enough of them to create a universal converter. We may decide to put all these functions under a single umbrella and make it available to others. This is what a module in Python is.

A module is a collection of scripts with related Python functions and objects to complete a defined task. Modules let us extend Python and there are thousands of them. All we need to do is install them and off we go. Furthermore, if you are using distributions such as Anaconda, many modules are already available to you. All we need to do is import them whenever we need to use them. This is not dissimilar to what Trinity and Neo do when they asked the Operator to import functionality to fly a helicopter or Kung-Fu fight! All the Operator would have to do is type import helicopter or import kungfu and presto, Trinity and Neo can save the day as they have now all the functionality of the helicopter or kungfu modules. Please note these two modules are purely fictional at this stage!

In an example closer to home, we may not want to Kung-Fu fight, but we can try to do some trigonometry. We can ask the Operator (in this case Python) to import the math module. In that way, we can ask for the value of *π* and just like that we can create a function to calculate the area of a circle of radius *r* for example:

![](images/comp02_114.jpg)

Running the programme will result in the following output in a terminal:

![](images/comp02_115.jpg)

You may have seen in the code above that we require to tell Python that the constant *π* is part of the math module. This is done as math.pi. In the example above we are importing all the functions of the math module. This can be somewhat inefficient in cases where only specific functionality is needed. Instead we could have imported only the value of *π* as follows:

![](images/comp02_116.jpg)

With this syntax we can refer to *π* only as pi without the dot notation. In many cases it is preferable to use the dot notation to make it clear where functions, methods, constants and other objects are coming from. This aids with readability of our code and as you remember, this is an important component of programming in Python.

We mentioned that there are many modules available to us. A large number of modules are available from the Python Standard Library and more information can be found in [https://docs.python.org/3/library/](https://docs.python.org). We can create our own modules and these modules can be organised in packages. We will talk about some useful packages for statistics in the rest of the book.

# 3Snakes, Bears & Other Numerical Beasts: NumPy, SciPy & pandas

DOI: [10.1201/9781003160359-3](https://doi.org/10.1201/9781003160359-3)

Programming offers endless possibilities and in the previous chapter we covered some of the basic aspects of programming with Python. We finished that chapter by looking at ways to break tasks into smaller, separate subtasks that can be imported into memory. It turns out that when we have created a large number of functions that support specific tasks in our workflow, it becomes much easier to put them together. This is called a module or package and there are many of them. In this chapter we are going to concentrate on a few that are useful in statistical analysis, namely NumPy, SciPy and pandas. For other packages you may want to check the Python Package Index ([https://pypi.org](https://pypi.org)). In the rest of the book we will deal with a few of these modules and packages.

## 3.1 Numerical Python – NumPy

One of the most useful packages in the Python ecosystem is NumPy[¹](#chapter3.xhtml_fn3_1). It stands for “numerical Python” and it is widely used as an important component for many other packages, particularly for data analysis and scientific computing. It provides functionality for multidimensional arrays that lists cannot even dream of executing.

To get a feeling of the capabilities of NumPy, let us take a look at some of the computations we would like to perform. A typical case is the use of linear algebra, as matrix calculations can facilitate the implementation of suitable statistical analysis workflows and treatments.

In that manner, the data analysis workflow, form processing to visualisation, benefits from the use of vectors and matrices. In Python we can define these as arrays. An array is a data type used to store multiple values under a single identifier and each element can be referenced by its index. This is similar to the collections we discussed in the previous chapter. However, in this case the elements are of the same type.

NumPy arrays are used to store numerical data in the form of vectors and matrices, and these numerical objects have a defined set of operations such as addition, subtraction, or multiplication, as well as other more specialised ones such as transposition, inversion, etc.

### 3.1.1 Matrices and Vectors

A matrix is a rectangular array with *m* rows and *n* columns. We say that such an array is an *m* × *n* matrix. When *m* = 1 we have a column vector and when *n* = 1 we have a row vector. We can represent a matrix **A** with elements *a*[*m*, *n*] as follows:

$$\begin{array}{l} {\mathbf{A} = \left( \begin{array}{lll} a_{1,1} & a_{1,2} & {\cdots a_{1,n}} \\ a_{2,1} & a_{2,2} & {\cdots a_{2,n}} \\ \vdots & {\vdots \ddots} & \vdots \\ a_{m,1} & a_{m,2} & {\cdots a_{m,n}} \end{array} \right).} \end{array}$$ (3.1)

We know that lists can be used to group elements in what may be row or column vectors. Consider the following two lists and let us push them to their computational limit:

![](images/comp03_1.jpg)

On the surface these two objects may resemble a pair of vectors. After all, they are collections of numbers. However, Python considers these objects as lists, and for the interpreter these have specific operations. If we tried to add these two lists with the + symbol, Python will interpret the command as concatenation, not as the element-wise addition of the arrays:

![](images/comp03_2.jpg)

What happens if we try to carry out the multiplication of the two lists? Let us see:

![](images/comp03_3.jpg)

Lists are excellent Python objects, but their use is limited for some of the operations we need to execute with numerical arrays. Python is able to use these lists as a starting point to build new objects with their own operations and functions letting us do the mathematical manipulations we require. In this case, modules such as NumPy and SciPy are already available to us for the use of *n*-dimensional arrays (i.e. ndarray) that can be used in mathematical, scientific, and engineering applications including statistical analysis.

### 3.1.2 N-Dimensional Arrays

The possibility of creating objects that are suitable for the operations mentioned above is open thanks to NumPy. The module lets us define *n*-dimensional arrays for this purpose. An *n*-dimensional array is a multidimensional container whose elements are of the same type and size. In Python, the type of an *n*-dimensional array is ndarray. The number of dimensions in an ndarray is its shape, which is a tuple of *n* integers specifying the sizes of each dimension. The type of the elements in an array is specified by a separate data-type object (called dtype) associated with each array. For convenience we will refer to ndarray objects as arrays in the rest of the text.

We can think of arrays as an enhancement on lists and you would not be surprised to know that we can create arrays with the help of lists:

![](images/comp03_4.jpg)

In the code above we are importing the NumPy package and using the alias np to refer to the module. With the help of the array command in NumPy we transform a list into an array object. Let us check the type of one of these new objects:

![](images/comp03_5.jpg)

As you can see, the type of object A is an *n* dimensional array. Since these are arrays, the sum is a well-defined operation now:

![](images/comp03_6.jpg)

This time Python has added the arrays element by element as expected for a vector operation. In this way the following vector operations are defined for NumPy arrays:

*   Vector addition: +

*   Vector subtraction: -

*   Element-wise multiplication: *

*   Scalar product: dot()

*   Cross product: cross()

### 3.1.3 N-Dimensional Matrices

NumPy also defines matrix objects with np.matrix. Let us create a couple of them:

![](images/comp03_7.jpg)

Notice that the type of these objects is numpy.matrix:

![](images/comp03_8.jpg)

We can use apply arithmetic operations as defined for matrices. For example matrix addition:

![](images/comp03_9.jpg)

or matrix multiplication:

![](images/comp03_10.jpg)

In this case the result is the same as M2 because M1 is the 2 × 2 identity matrix. Note that we can also cast NumPy arrays as matrices with the mat command.

An operation that is specific to matrices is transposition. We can achieve this with the of the transpose method:

![](images/comp03_11.jpg)

We can check the shape of the vectors or matrices with the shape method as follows:

![](images/comp03_12.jpg)

Similarly, we can obtain the types of the elements stored in arrays and matrices. In this case, we use the dtype method:

![](images/comp03_13.jpg)

As you can see, array A has integer elements whereas the matrix M2 has float elements.

We can create an array with all elements initialised to 0 using the function zeros():

![](images/comp03_14.jpg)

We can also create an array with all elements initialised to 1 using the function ones():

![](images/comp03_15.jpg)

### 3.1.4 Indexing and Slicing

Array objects created with NumPy can also be indexed as well as sliced and even iterated over. The same notation we have used for lists and tuples is valid too. In other words start:end:step will extract the appropriate elements starting at start in steps given by step and until end−1. Let us create an array of the first 12 numbers and store it in a variable called a:

![](images/comp03_16.jpg)

In the example above we are first selecting the elements from 1 and up to but not including 4\. We then ask for the elements from 0 through to 10 in steps of 2.

We can do the same for arrays with higher dimensions. For example, let us first create an array with two rows, one containing the first 5 numbers and the second with the same information but divided by 2:

![](images/comp03_17.jpg)

This array has shape 2 × 5 and in this case we can select elements from row 1 as follows:

![](images/comp03_18.jpg)

We can also get, for instance, the elements in column 2 of the array:

![](images/comp03_19.jpg)

This can be very useful when considering panel data that can be put in the form of a table. Let us consider an example where we have captured results for school tests in a (very small) class of 5 students. See the results in [Table 3.1](#chapter3.xhtml_tbl3_1)

[Table 3.1:](#chapter3.xhtml_b3tbl3_1) Student marks in three different subjects.

| Name | Physics | Spanish | History |
| --- | --- | --- | --- |
| Antonio | 8 | 9 | 7 |
| Ziggy | 4.5 | 6 | 3.5 |
| Bowman | 8.5 | 10 | 9 |
| Kirk | 8 | 6.5 | 9.5 |
| María | 9 | 10 | 7.5 |

We can create a 5 × 3 array to capture the marks of the 5 students in each of the 3 subjects.

![](images/comp03_20.jpg)

If we wanted to obtain the marks that Bowman got for Spanish, we need to obtain the element in row 2 for column 1\. This can be done as follows:

![](images/comp03_21.jpg)

Similarly we can get the marks for Physics by requesting the values of row 0 for all the students:

![](images/comp03_22.jpg)

### 3.1.5 Descriptive Statistics

NumPy also provides us with some functions to perform operations on arrays such as descriptive statistics including: maximum, minimum, sum, mean and standard deviation. Let us see some of those for the Physics test marks:

![](images/comp03_23.jpg)

Furthermore, we can obtain these statistics for the entire frame or along rows or columns. For example, the mean of the marks across all subjects is:

![](images/comp03_24.jpg)

The average mark for each subject can be obtained by telling the function to operate on each column, this is axis=0:

![](images/comp03_25.jpg)

We can see that the average mark for Physics is 7.6 (which is the value we calculated above), for Spanish 8.3 and for History 7.3. Finally, we may be interested in looking at the average marks for each student. In this case we operate on each row. In other words axis=1:

![](images/comp03_26.jpg)

The student with the best average mark is Bowman with 9.16, whereas the student that needs some support for the finals is Ziggy, with an average mark of 4.66.

It is possible to find unique elements in an array with the unique method. Consider the following array:

![](images/comp03_27.jpg)

We can get the unique values as follows:

![](images/comp03_28.jpg)

We can also obtain the frequency of each unique element with the return_counts argument as follows:

![](images/comp03_29.jpg)

In this way, we see that number 3 appears 3 times, number 4 twice, 5 once, and so on. The same also works for multidimensional arrays. Let us take a look at our table of student marks:

![](images/comp03_30.jpg)

If we are interested in finding entire unique rows or columns, we need to specify the axis. For rows we use axis=0 and for columns axis=1.

Now that we have access to arrays, we can start expanding the type of operations we can do with these objects. A lot of those operations and algorithms are already available to us in the SciPy package.

## 3.2 Scientific Python – SciPy

The computational demands of scientific applications require the support of dedicated libraries available to us. In the case of Python, the SciPy[²](#chapter3.xhtml_fn3_2) package provides us with implementations of algorithms and sub-modules that enables us to carry out calculations for statistics, use special functions, apply optimisation routines, and more. In this section we will cover only some of the richness of SciPy and you can explore some of the sub-packages that make up the library depending on your needs:

*   cluster for clustering algorithms

*   constants including physical and mathematical constants

*   fftpack for Fast Fourier Transform routines

*   integrate covering integration and ordinary differential equation solvers

*   interpolate for interpolation and smoothing splines

*   io for input and output

*   linalg with linear algebra routines

*   ndimage for N-dimensional image processing

*   odr for orthogonal distance regression

*   optimize with optimisation and root-finding routines

*   signal for signal processing

*   sparse to manage sparse matrices and associated routines

*   spatial for spatial data structures and algorithms

*   special with implementations of special functions

*   stats for statistical analysis including distributions and functions

The SciPy package depends on NumPy for a lot of functionality. The typical way to import the required modules is to bring NumPy first, and then the required sub-module from SciPy. For instance, to use the stats sub-module we can import the following:

![](images/comp03_31.jpg)

### 3.2.1 Matrix Algebra

Let us take a look at some things that we can do with SciPy such as inverting a matrix. This is useful in solving systems of linear equations, for example.:

![](images/comp03_32.jpg)

We can now use these two arrays *x* and *y* to calculate the following expression: *c**o**e**f* = (*x*^(*T*)*x*)^(−1)*x*^(*T*)*y*. This gives us the coefficients that define a line of best fit as given by a linear regression. We can break down the calculation into two parts. First *n* = (*x*^(*T*)*x*)^(−1), where we need to calculate a transpose and apply the inverse. The second part is given by *k* = *x*^(*T*)*y*, such that *c**o**e**f* = *n**k*:

![](images/comp03_33.jpg)

In [Figure 3.1](#chapter3.xhtml_fig3_1) we can see a scatter plot of the synthetic data created and a line of best fit *y* = 0.10612*x* − 0.09558 given by the coefficients we have calculated. In this case the coefficients are stored in the coef object.

![](images/comp03_34.jpg)![](images/ch03_fig007.jpg)

[Figure 3.1:](#chapter3.xhtml_b3fig3_1) Scatter plot of synthetic data and a line of best fit obtained with simple matrix operations.

We can use the linear algebra operations in SciPy to calculate other important quantities, for instance the determinant:

![](images/comp03_35.jpg)

We can also obtain the eigenvalues and eigenvectors of a matrix:

![](images/comp03_36.jpg)

### 3.2.2 Numerical Integration

SciPy lets us preform numerical integration of integrals of the following kind:

$$\begin{array}{r} {I = \int_{a}^{b}f(x)dx.} \end{array}$$ (3.2)

A number of routines are in the scipy.integrate library. One example is the quad() function, which takes the function *f*(*x*) as an argument, as well as the limits *a* and *b*. It returns a tuple with two values: One is the computed results, and the other is an estimation of the numerical error of that result. We can, for instance, calculate the area under the curve for half of a Gaussian curve:

$$\begin{array}{r} {\int_{0}^{\infty}e^{- x^{2}} = \frac{\sqrt{\pi}}{2}.} \end{array}$$ (3.3)

![](images/comp03_37.jpg)

### 3.2.3 Numerical Optimisation

We can also find roots of functions with the optimize module in SciPy. Root finding consists in searching for a value *x* such that

$$\begin{array}{r} {f(x) = 0.} \end{array}$$ (3.4)

Let us find (one) solution for the following transcendental equation:

$$\begin{array}{r} {\tan(x) = 1} \end{array}$$ (3.5)

We can rewrite our problem in the form: *f*(*x*) = tan (*x*) − 1 = 0. We can now find the root with the fsolve() function in SciPy as follows:

![](images/comp03_38.jpg)

### 3.2.4 Statistics

An important module for us is stats, as it contains statistical tools and probabilistic descriptions that can be of great use in many statistical analyses. This, together with the random number generators from NumPy's random module, enables us to do a lot of things. For example, we can calculate a histogram for a set of observations of a random process:

![](images/comp03_39.jpg)

In this case we are drawing samples from a normal (Gaussian) distribution and calculate the histogram for *b* bins and we require the result to be the value of the probability density function at the bin (density=True).

The histogram is an estimator of the probability density function (PDF) for the random process. We can use the stats module to calculate the probability density function for a normal distribution as follows:

![](images/comp03_40.jpg)

We can estimate the parameters of the underlying distribution for a random process. In the example above, knowing that the samples belong to a normal distribution we can fit a normal process to the observed data:

![](images/comp03_41.jpg)

In this case this is close to a distribution with 0 mean and standard deviation equal to 1.

We know that we can use NumPy to calculate the mean and median:

![](images/comp03_42.jpg)

Other percentiles may be calculated too. We know that the median is effectively the percentile 50, as half of the observations are below it. We can calculate the percentiles with scoreatpercentile:

![](images/comp03_43.jpg)

Other percentiles are easily obtained, for instance the percentile 75:

![](images/comp03_44.jpg)

We can also carry out some statistical testing. For example, given two sets of observations, which are assumed to have been generated from Gaussian processes, we can use a *t*-test to decide if the means are significantly different:

![](images/comp03_45.jpg)

The result comes in two parts. First the so-called *t*-statistic value tells us about the significance of the difference between the processes. The second is the *p*-value, which is the probability that the two processes are identical. If the value is close to 0, the more likely the processes have different means.

We will explore some of the concepts discussed above in greater detail later in the book. In the meantime, we can see that the arrays, matrices and vectors we have been playing with all contain numerical data. In many cases, data comes in different formats and we should not expect all of it to have the same type. NumPy and SciPy are unrivalled for numerical calculations, but we need other modules to be able to deal with different data types coming from a variety of sources. This is where packages such as pandas come to the rescue.

## 3.3 Panel Data = pandas

Pandas, more specifically, giant pandas are indeed those charismatic mammals with distinctive black-and-white markings that give part of its scientific name. Giant pandas, unlike most bears, do not have round pupils. Instead, they have vertical slits, similar to those of cats! There is of course the red panda, which may not be as famous, but it is equally endangered. Here, we will be talking about a different kind of panda, a numerical beast that is friends with Python, and no, not the snake, but the programming language.

Pandas[³](#chapter3.xhtml_fn3_3) started life as a project by Wes McKinney in 2008 with the aim to make Python a practical statistical computing environment. Pandas is now used in a wider range of applications including machine learning and data science[⁴](#chapter3.xhtml_fn3_4). It is a powerful Python package that makes it easy for us to work with panel data. Panel data is typically encountered in economics, social science or epidemiology and the term is used to refer to datasets that have observations about different cross sections across time.

With the help of pandas, we can read data from a variety of sources and have it ready in a dataframe that can be easily manipulated. Pandas supports indexed, structured data with many columns and has functions to deal with missing values, encoding, manage multiple dataframes, etc.

### 3.3.1 Series and Dataframes

The most basic type of data array in pandas is called a series, which is a 1-D array. A collection of series is called a dataframe. Each series in a dataframe has a data type and, as you can imagine, pandas builds these capabilities on top of NumPy and SciPy. A NumPy array can be used to create a pandas series as follows::

![](images/comp03_46.jpg)

We can check the type of the object s1 in the usual way:

![](images/comp03_47.jpg)

As you can see the type of the object is a series, and each series (and dataframe) has a number of methods. The first thing to do is get to grips with the tabular data that we are able to manipulate with pandas. Let us look at some data published[⁵](#chapter3.xhtml_fn3_5) in 2016 by the Greater London Authority about population density. In [Table 3.2](#chapter3.xhtml_tbl3_2) we show the population and area (in square kilometres) for four global cities contained in the report.

[Table 3.2:](#chapter3.xhtml_b3tbl3_2) Population and area of some selected global cities.

| City | Population | Area (sq km) |
| --- | --- | --- |
| Greater London | 8,663,300 | 1572 |
| Tokyo | 9,272,565 | 627 |
| Paris | 2,229,621 | 105 |
| New York | 8,491,079 | 784 |

We can load this data into Python by creating lists with the appropriate information about the two features describing the cities in the table:

![](images/comp03_48.jpg)

Let us use the DataFrame method in pandas with a dictionary as input. The keys will become our column names and the values will be the lists we created above:

![](images/comp03_49.jpg)

We can see that the type of the df object is a pandas dataframe:

![](images/comp03_50.jpg)

### 3.3.2 Data Exploration with pandas

Now that the data is loaded into a pandas dataframe we can start exploring it. The first couple of entries in the dataframe df can be seen with the command .head():

![](images/comp03_51.jpg)

We can also see the last few rows with .tail():

![](images/comp03_52.jpg)

We can get information about our dataframe with some useful methods. For example, we can see the size of our dataframe with .shape:

![](images/comp03_53.jpg)

The result is a tuple that contains the dimensions of the rectangular table. The first number corresponds to the number of rows and the second the number of columns.

### 3.3.3 Pandas Data Types

We can also take a look at the type of data that is stored in each of the columns of our dataframe:

![](images/comp03_54.jpg)

This tells us that the population and area columns have integers, and the cities one is either made out of strings or mixed data. We can see the overlap between pandas, Python and NumPy data types in [Table 3.3](#chapter3.xhtml_tbl3_3).

[Table 3.3:](#chapter3.xhtml_b3tbl3_3) Pandas data types.

| Pandas dtype | Python type | NumPy Type | Description |
| --- | --- | --- | --- |
| object | string or mixed | string_, unicode_, mixed types | Text or mixed numeric and non-numeric values |
| int64 | int | int_, int8, int16, int32, int64, uint8, uint16, uint32, uint64 | Integer numbers |
| float64 | float | float_, float16, float32, float64 | Floating point numbers |
| bool | bool | bool_ | True/False values |
| datetime64 | datetime | datetime64[ns] | Date and time values |
| timedelta[ns] | NA | NA | Differences between two datetimes |
| category | NA | NA | Finite list of text values |

More information about the dataframe can be obtained with the .info() method:

![](images/comp03_55.jpg)

We may have situations where we require to change the type of the data held in a column. In those cases, we can use the astype() function. Let us change the area column from integers to floats:

![](images/comp03_56.jpg)

### 3.3.4 Data Manipulation with pandas

Let us now look at some easy data manipulation we can perform with the help of pandas. You may recall that a dictionary can be used to create a pandas. The keys become the column names in our table. We can check the column names as follows:

![](images/comp03_57.jpg)

This means that we can use these names to refer to the data in each of the columns. For example, we can retrieve the data about the population of the cities in rows 2 and 3 as follows:

![](images/comp03_58.jpg)

Notice that we have referred to the name of the column as a string. Also, we have used slicing to select the data required.

You may notice that there is an index running along the left-hand side of our dataframe. This is automatically generated by pandas and it starts counting the rows in our table from 0\. We can use this index to refer to our data. For example, we can get the city name and area for the first row in our table:

![](images/comp03_59.jpg)

We may want to define our own unique index for the data we are analysing. In this case, this can be the name of the cities. We can change the index with the set_index() method as follows:

![](images/comp03_60.jpg)

In this way, we are able to locate data by the index name with the help of the loc method:

![](images/comp03_61.jpg)

In the example above, we looked at all the entries for Tokyo. We can also specify the columns we require. For instance, we can search for the population of Greater London as follows:

![](images/comp03_62.jpg)

As we have seen, there are various useful commands in pandas that facilitate different tasks to understand the contents in a dataframe. A very handy one is the describe method. It gives us a fast way to obtain descriptive statistics for numerical columns in our dataframe. Instead of having to calculate the count, mean, standard deviation, and quartiles for our data, we can simply ask pandas to give us a description, and in one line of code we get a wealth of information:

![](images/comp03_63.jpg)

Note that using the describe method with categorical data provides a count, number of unique entries, the top category and frequency.

It is very easy to add new columns to a dataframe. For example, we can add a column that calculates the population density given the two existing columns in our dataframe:

![](images/comp03_64.jpg)

The operation above is applied to each entry of the columns in question, and the result is added as a new column such that the result of the operation is aligned with the inputs used for the calculation. Let us take a look:

![](images/comp03_65.jpg)

### 3.3.5 Loading Data to pandas

In the sections above we have entered our data by typing the entries. However, in many real situations, the data that we need to analyse has already been captured and stored in a database, a spreadsheet or a comma-separated-value (CSV) file. Since pandas was created to facilitate data analysis work, it is not surprising to hear that there are a number of ways we can bring data into a pandas dataframe. [Table 3.4](#chapter3.xhtml_tbl3_4) lists some of the sources that we can use as data input.

[Table 3.4:](#chapter3.xhtml_b3tbl3_4) Some of the input sources available to pandas.

| Source | Command |
| --- | --- |
| Flat file | read_table() |
| read_csv() |
| read_fwf() |
| Excel file | read_excel() |
| ExcelFile.parse() |
| JSON | read_json() |
| json_normalize() |
| SQL | read_sql_table() |
| read_sql_query() |
| read_sql() |
| HTML | read_html() |

Let us look at an example: The cities in [Table 3.2](#chapter3.xhtml_tbl3_2) is only a small part of the actual data from the Greater London Authority report. The full dataset is available at[⁶](#chapter3.xhtml_fn3_6) [https://doi.org/10.6084/m9.figshare.14657391.v1](https://doi.org/10.6084/m9.figshare.14657391.v1) as a comma-separated value file with the name “GLA_World_Cities_2016.csv”. Once you have downloaded the file and saved it in a known location in your computer, you can read the data into pandas as follows:

![](images/comp03_66.jpg)

The read_csv() function can take a number of parameters, such as sep for the separator or delimiter used in the file, header to define the rows that should be used as column names, or encoding to tell Python what encoding to use for UTF when reading or writing text.

Let us look at some of the rows in our dataset. For printing purposes we will only show some limited information here:

![](images/comp03_67.jpg)

You can see that row 0 has NaN as entries. This means that the row has missing data, and in this case, it turns out that there is an empty row in the table. We can drop rows with missing information as follows:

![](images/comp03_68.jpg)

The dropna method also has a number of parameters to use. In this case have used how=’all’ to drop rows whose rows have all NaN values. The second parameter we used indicates to pandas that the dropping of rows should be done in the same dataframe object. We now have a table with 17 rows and 11 columns:

![](images/comp03_69.jpg)

For convenience we can rename the columns of our dataframe. This is easily done with the help of a dictionary whose keys are the existing column names and the values of the new names:

![](images/comp03_70.jpg)

Let us look at the column names we have after the change above:

![](images/comp03_71.jpg)

We will now create a new column to capture the population density per square kilometre. If you do the following, you will get an error:

![](images/comp03_72.jpg)

The reason for this is that the data for the Population, Area Km2 and Dwellings columns has been read as strings and, as we know, we are not allowed to divide strings. We can fix this issue by changing the type of our columns. We will also need to get rid of the commas used to separate thousands in the file provided. All this can be done by chaining the changes as follows:

![](images/comp03_73.jpg)

First we use the replace() method for strings to remove the comma, and then we apply the astype() function to transform the data into a float. We do the same for the other two columns:

![](images/comp03_74.jpg)

We can now create our new column:

![](images/comp03_75.jpg)

It is also easy to make calculations directly with the columns of our dataframe. For instance, we can create a column that shows the population in units of millions:

![](images/comp03_76.jpg)

This can make it easier for us and other humans to read the information in the table. The important thing is to note that pandas has effectively vectorised the operation and divided each and every entry in the column by a million. If we need to apply a more complex function, for instance one we have created ourselves, it can also be applied to the dataframe. First, let us create a function that categorises the cities into small, medium, large and mega. Please note that this categorisation is entirely done for demonstration purposes and it is not necessarily a real demographic definition:

![](images/comp03_77.jpg)

We can now use the apply method of a series to categorise our cities:

![](images/comp03_78.jpg)

Pandas enables us to filter the data by simply making comparisons on the values of columns directly. For example, we can ask for the rows in the table for the cities classified as small:

![](images/comp03_79.jpg)

We can also request a handful of columns instead of the entire table. For example, let us filter the data for the city name and population in millions for the cities with populations greater than 8 million:

![](images/comp03_80.jpg)

### 3.3.6 Data Grouping

Having data organised in a table makes it possible to ask for aggregations and groupings given the values of some columns of interest. Pandas makes it easy for us to create groups and apply aggregations to our dataframes with functions such as .groupby() and .agg(). Let us look at counting the number of cities that are in each of the classifications we created in the previous section. First, let us group the cities by the City Size column:

![](images/comp03_81.jpg)

We will now use the size() function to look at the size of the groups created:

![](images/comp03_82.jpg)

We can also apply aggregation functions. Let us calculate the average population of the city classifications we created:

![](images/comp03_83.jpg)

It is possible to apply multiple aggregations with the .agg() function we mentioned above:

![](images/comp03_84.jpg)

In this case, we are getting the mean and standard deviation with the help of NumPy.

There are many more things we can do with pandas. For example, it is possible to create plots directly from a dataframe. We can create a horizontal bar chart of the average population in our city classification as follows:

![](images/comp03_85.jpg)

We are sorting the values before passing the data to the plotting function. The result can be seen in [Figure 3.2](#chapter3.xhtml_fig3_2). We will cover data visualisation in more detail in [Chapters 7](#chapter7.xhtml) and [8](#chapter8.xhtml).

![](images/ch03_fig008.jpg)

[Figure 3.2:](#chapter3.xhtml_b3fig3_2) Average population in millions for the city classification created for the GLA report data.

As you can see, NumPy, SciPy and pandas provide us with a wide range of tools to analyse and manipulate data in a coherent ecosystem. Here, we have only covered some of the capabilities of these libraries, and we will continue using them in the rest of the book as we explore the world of statistics with Python.

# 4The Measure of All Things – Statistics

DOI: [10.1201/9781003160359-4](https://doi.org/10.1201/9781003160359-4)

We mentioned in [Chapter 1](#chapter1.xhtml) that statistics is the art of learning from data. Statistics enables the creation of new knowledge and a good statistical foundation will help us understand a problem better and lead us to sound conclusions.

In that sense, statistics is not about simply looking at numbers, but about understanding data. In other words, statistics is all about numbers in context. We may take a look at a list of numbers and be able to calculate things like the mean or the standard deviation, but the context around the numbers enables us to make interpretations about the results we are seeing. Statistics lets us measure all sorts of things and make sense of information around us and not be overwhelmed or overloaded by it.

In order to do this we need to be methodical in the way we acquire, organise and analyse available data. Given a particular phenomenon of interest, we know that the measurements we may record about it are varied. After all, if all measurements were exactly identical we would live in a very boring universe. Think of the students whose grades we encountered in [Section 3.1.4](#chapter3.xhtml_sec3_1_4), wouldn’t it be strange if all af the grades were exactly the same for all students in all subjects?

Being methodical about our analysis is supported by having some definitions under our belt. We call a *population* the entire collection of things or subjects about which information is obtained for our analysis. A *sample* is a subset of the population, selected for study. Descriptive statistics help us describe data from our population, and we can use tables and graphs, as well as numerical aggregations to help us with our description. The data about our population may consist of a single or multiple characteristics, features or variables. In the case of a single variable, we are talking about a *univariate* dataset, and a *multivariate* one when we have two or more variables.

The variables captured about our population can be *categorical* or *qualitative* if the individual observations correspond to categories or classes. If, however, the observations are numbers, the variables are said to be *numerical* or *quantitative*. In turn, numerical variables can be of different kinds. If the numbers resulting from the observation of our population are isolated points in the number line we have *discrete* data. If the observations can take any possible value along the number line we have *continuous* data.

With a phenomenon under study, for a sample in a population, we can set up an *experiment*, in other words set up a study where one or more *explanatory or independent variables* or *factors* are considered to observe the effects on a *response or dependent variable*. The former are the variables whose values are controlled, whereas the latter are measured as part of the experiment. An *experimental condition* or *treatment* is the name we give to a particular combination of values for the explanatory variables.

The first thing to do after having collected the appropriate data is to explore it. Data exploration lets us build context around the data and in turn create suitable models. The source of the data is an important component of the exploration and whenever possible it is recommended to include any information that the data owners can provide about the data. For example, are the numbers we are seeing actually referring to categories, or are the dates provided in a specific format? The type of exploration may depend on the answers to some of those questions. Some of the typical things we would like to achieve during the exploration phase of a project include:

*   Detecting erroneous data

*   Determining how much missing data there is

*   Understanding the structure of the data

*   Identifying important variables in the data

*   Sense-checking the validity of the data

*   Determining any data refinement or cleaning required

Perhaps one of the most important outcomes of the data exploration step is the information that descriptive statistics gives us.

## 4.1 Descriptive Statistics

Think of your favourite place on Earth. Without telling Mr Spock the name of the place or its location, can you tell him about some of the most important things that distinguish this place? In other words, can you describe it? He can perhaps do the same about his home planet Vulcan. With some characteristics such as being a rocky planet, retaining a suitable atmosphere to sustain humanoid life, a surface abundant in water and with an orbit in the habitable zone of its system, the United Federation of Planets would consider both Earth and Vulcan as Class M worlds. Initial descriptions can let appropriate survey teams plan for further expeditions. The same is true of datasets.

In the case of datasets, instead of using phrases for the description, we use numbers to summarise and describe the data. The descriptions provided by these summary figures is simply a description, they do not aim to generalise anything beyond the data points available and we refer to them as *descriptive statistics*. As the name says, descriptive statistics are just descriptive; their use does not generalise or tries to tell us anything beyond the data at hand.

When we use descriptive statistics for our data, we are interested in coming up with a number that is representative of the observations we have. Typically, we are interested to know where the data is located or “centred” and thus this is called a measure of central tendency. Let us take a look at some of them.

## 4.2 Measures of Central Tendency and Dispersion

Think of your favourite dataset. It may contain a few dozens of points, or thousands, even millions. Unless you are an Operator in the Matrix universe, you may not be able to look at a cascade of green neon figures, and make decisions accordingly. Instead, you will probably want to summarise the data and a useful aggregation is one that tells us something about the distribution of the data points. For that matter, locating where the data is centred is very useful. A second measure you will be interested in is how spread your data is.

Consider the student marks we looked at in [Chapter 3](#chapter3.xhtml), shown in [Table 3.1](#chapter3.xhtml_tbl3_1). A student with a given score may want to know how close they are to the maximum mark. They may also be interested in comparing their score to that of others. For example, María will be very pleased to have got 9/10 in Physics. Not only is it a mark close to the maximum, but is higher than the rest. However, her History mark of 7.5/10 is not as pleasing, but where is she compared to the rest of the class? This is where central tendency comes to the rescue.

## 4.3 Central Tendency

Central tendency is the trend that a given set of data points have to pile up around a single value. That single value is called a measure of central tendency and lets us condense the dozens, thousands or millions of observations into a single number. In the example above, it lets María know how well she has performed compared to her classmates, but also in comparison to other subjects, and as a class in the school. Some common measures of central tendency include:

*   Mode

*   Median

*   Arithmetic mean

*   Geometric mean

*   Harmonic mean

We will cover these measures in the following sections. For that purpose, we will use some data about car road tests[¹](#chapter4.xhtml_fn4_1) from 1973 to 1974\. The dataset comprises fuel consumption and some information on automobile design and performance for 32 cars. The data can be obtained from[²](#chapter4.xhtml_fn4_2) [https://doi.org/10.6084/m9.figshare.3122005.v1](https://doi.org/10.6084/m9.figshare.3122005.v1) as a comma-separated value file with the name “cars.csv”. The variables included in this dataset are as follows:

1.  mpg: Miles/(US) gallon

2.  cyl: Number of cylinders

3.  disp: Displacement (cu.in.)

4.  hp: Gross horsepower

5.  drat: Rear axle ratio

6.  wt: Weight (1000 lbs)

7.  qsec: 1/4 mile time

8.  vs: Engine shape (0 = v-shaped, 1 = straight)

9.  am: Transmission (0 = automatic, 1 = manual)

10.  gear: Number of forward gears

11.  carb: Number of carburettors

### 4.3.1 Mode

A good way to get a sense of the values in a set of observations is to look for the value that is present in the data the most times. This is called the *mode* and it corresponds to the most common value in the dataset. In some cases we can even get more than one mode and this is called a multi-modal distribution.

Let us look at an example. Consider the student marks we saw in [Table 3.1](#chapter3.xhtml_tbl3_1). The mode for each subject is:

*   Physics - 8

*   Spanish - 10

*   History - multiple values

For History we have a multi-modal distribution. This is because each of the values appears the same number of times. We can use SciPy to help us with the calculation:

![](images/comp04_1.jpg)

In this case Python tells us the mode for each column in the NumPy array marks and also gives us the frequency. For the History column, the mode reported is the smallest value.

Let us look at the cars dataset, in particular we want to see the mode of the fuel consumption in miles per gallon.

![](images/comp04_2.jpg)

In this case we also have a multi-modal distribution. We can apply the same measure of central tendency to different groups. For example, we may want to see the mode of fuel consumption for each of the cars with automatic (0) and manual (1) transmissions.

![](images/comp04_3.jpg)

Once again we have more than one value. For the automatic cars we have three mode values, whereas for manual we have two. Note that since mode is not a function that reduces the dataset, like for example a sum of values, pandas does not have a method for grouped dataframes.

In a nutshell, to calculate the mode we need to tabulate how many times each of the values appear, i.e. we calculate their frequency. The entries with the highest frequency are the mode. The mode tells us what the most common value in a dataset is, but it may not be a good choice to summarise some data. Think for instance of the marks for Physics. The mode is 10 but it may not be a good choice to represent the rest of the marks for the class. Similarly, for the cars dataset, since we have a multi-modal distribution it may be difficult to discern a central value. Fear not, that is where other centrality measures come handy.

### 4.3.2 Median

Instead of looking at the most common values, we can summarise our data by looking at their position in our dataset. This is exactly what the median does; it corresponds to the middle-most value when our set of observations is arranged in ascending (or descending) order of magnitude. In the case of our student marks for Physics we have that the data would be sorted as follows:

$$\begin{array}{r} {\text{Physics} = \lbrack\, 4.5,\, 8,\, 8,\, 8.5,\, 9\,\rbrack} \end{array}$$

In this case, the middle value is 8 and that is our median. Note that here we have an odd number of observations and determining the middle value is easy. However, when the number of observations is even we sum the two values in the middle and divide the result by 2.

We can calculate the median of the three subjects our students have been studying with the help of NumPy as follows:

![](images/comp04_4.jpg)

The median for Physics is 8 as calculated above, for Spanish it is 9 and for History 7.5.

In a pandas dataframe we can use the .median() method as follows:

![](images/comp04_5.jpg)

The median fuel consumption for the cars in our dataset is 19.2\. We can see the median per transmission as follows:

![](images/comp04_6.jpg)

In this case, pandas does have a method for us to apply directly. We can see that the median fuel consumption for automatic cars (17.3) is lower than that for manual ones (22.8). Also, note that the values are different from the median obtained for the entire dataset. One may start to wonder if there is a marked difference in fuel consumption for cars with different transmission, and this may help us decide what car is best for us.

### 4.3.3 Arithmetic Mean

Finding the centre of a distribution, as we have seen, can be done from an actual position, and this has the great‘ advantage of being unbiased to having large or small values in the dataset. There are other ways to find the centre, and one of the most widely used methods is the arithmetic mean or simply the mean or the average.

It is important to note that when we use the entire collection of data, i.e. the population, to calculate the mean, we refer to this as the **population mean** and denote it with the Greek letter *μ*. In contrast, when we use a sample we call it the **sample mean** and denote it as $\overline{X}$.

The arithmetic mean takes into account all the observations in the dataset (population or sample) and summarises them in a single number. Given a set of *n* values in an array **X**, the average is found by adding up all the observations *x*[1], *x*[2], …, *x*[*n*] and dividing the result by the number of elements:

$$\begin{array}{r} {\overline{X} = \frac{1}{n}{\sum\limits_{i = 1}^{n}x_{i}}.} \end{array}$$ (4.1)

Unlike the median, the average is susceptible to the presence of large values in the data. Say we are at the Battlestar Galactica mess, and there are 5 human officers there. If we ask their ages, they may report the following values:

$$\begin{array}{r} {\text{ages} = \lbrack\, 45,\, 30,\, 50,\, 26,\, 40\,\rbrack.} \end{array}$$ (4.2)

The average age would be given by:

$$\begin{array}{r} {\frac{1}{5}\left( {45 + 30 + 50 + 26 + 40} \right) = 38.2.} \end{array}$$ (4.3)

Suddenly, a Cylon arrives. It turns out to be one of the Final Five, and their age is, say, 2052\. What happens to the average age? Let's take a look:

$$\begin{array}{r} {\frac{1}{6}\left( {45 + 30 + 50 + 26 + 40 + 2052} \right) = 373.833.} \end{array}$$ (4.4)

The presence of the Cylon has skewed the average age to the point that it does not represent the majority of the values in the dataset. The median of this dataset is 42.5 and that may be a better description for this group of officers (and Cylon). This is because the median disregards the values present and concentrates on the most central value (in terms of ordered position).

Let us take a look at the student marks we have been using to demonstrate how we use Python to calculate these central measures. The average for Physics is:

![](images/comp04_7.jpg)

We are using the mean function defined in NumPy for this task, and as we can see the mean is 7.6\. We can calculate the mean for all the subjects in one go by passing the array of values and the axis:

![](images/comp04_8.jpg)

Note that NumPy arrays also have a mean method. This means that we can calculate the mean by the following means:

![](images/comp04_9.jpg)

This is very similar to what we would do for a pandas dataframe. Let us see the average of the fuel consumption for our cars dataset:

![](images/comp04_10.jpg)

We know that we have two different types of transmission in our dataset. Let us see if the average fuel consumption is different between automatic and manual:

![](images/comp04_11.jpg)

The automatic cars have a mean fuel consumption of 17.15 miles per gallon, whereas the mean for manual is 24.4\. Is this difference significant? Well, this is a question we shall tackle later on in the book.

There may be some applications where each data point is given a weight such that each data point is contributing a different amount to the average. This is called a weighted arithmetic mean and is calculated as:

$$\begin{array}{r} {\overline{X} = \frac{{\sum\limits_{i = 1}^{n}w_{i}}x_{i}}{\sum\limits_{i = 1}^{n}w_{i}}.} \end{array}$$ (4.5)

A weighted arithmetic mean is used for instance to calculate the return for a portfolio of securities[³](#chapter4.xhtml_fn4_3).

### 4.3.4 Geometric Mean

An alternative measure of central tendency is the geometric mean. In this case, instead of using the sum of the observations as in the arithmetic mean, we calculate their product. The geometric mean is therefore defined as the *n*-th root of the product of observations.

In other words, given a set of *n* values in an array **X**, with all elements *x*[1], *x*[2], …, *x*[*n*] being positive, the geometric mean is calculated as follows:

$$\begin{array}{r} {GM = \left( {\prod\limits_{1 = 1}^{n}x_{i}} \right)^{1/n}.} \end{array}$$ (4.6)

The geometric mean is suitable to be used for observations that are exponential in nature, for instance growth figures such as interest rates or populations. We can express Equation (4.6) as follows:

$$\begin{array}{r} {\left( {\prod\limits_{1 = 1}^{n}x_{i}} \right)^{1/n} = \exp\left\lbrack {\frac{1}{n}{\sum\limits_{i = 1}^{n}\ln}x_{i}} \right\rbrack.} \end{array}$$ (4.7)

It is clear from the expression above that we can calculate the geometric mean by computing the arithmetic mean of the logarithm of the values, and use the exponential to return the computation to its original scale. This way of calculating the geometric mean is the typical implementation used in computer languages.

To calculate the geometric mean using NumPy we can define a function that implements Equation (4.7):

![](images/comp04_12.jpg)

For the BSG officers list of ages we can then use this function to calculate the geometric mean:

![](images/comp04_13.jpg)

Including the 2052-year-old Cylon will result in a value of 72.4\. A more human-like value for an age.

An alternative to creating our own function is using the gmean() function implemented in SciPy. For example, we can use this to calculate the geometric mean for the Physics marks:

![](images/comp04_14.jpg)

We can also calculate the geometric mean for all the subjects as follows:

![](images/comp04_15.jpg)

Finally, for a pandas dataframe, we can continue using the SciPy function. For our fuel consumption column we have:

![](images/comp04_16.jpg)

And for the car data grouped by transmission we have:

![](images/comp04_17.jpg)

For datasets containing positive values with at least a pair of unequal ones, the geometric mean is lower than the arithmetic mean. Furthermore, due to its multiplicative nature, the geometric mean can be used to compare entries in different scales. Imagine that we have the ratings shown in [Table 4.1](#chapter4.xhtml_tbl4_1) for some Château Picard wine:

[Table 4.1:](#chapter4.xhtml_b4tbl4_1) Ratings for some Château Picard wine.

| Vintage | Rater | Rate |
| --- | --- | --- |
| 2249 | Commander Data | 3.5 |
| Commander Raffi Musiker | 80 |
| 2286 | Commander Data | 4.5 |
| Commander Raffi Musiker | 75 |

In this case, Commander Data has provided his ratings in a scale from 1 to 5, whereas Commander Raffi Musiker has given her ratings in a scale of 100\. If we were to take the arithmetic mean on the raw data we would have a biased view:

$$\begin{array}{r} \left. \text{2249~vintage}\rightarrow(3.5 + 80)/2 = 41.75 \right. \end{array}$$ (4.8)

$$\begin{array}{r} \left. \text{2286~vintage}\rightarrow(4.5 + 75)/2 = 39.75 \right. \end{array}$$ (4.9)

With the arithmetic mean, the 2249 vintage seems the better wine. However, the fact that we have ratings with different scales means that large numbers will dominate the arithmetic mean. Let us use the geometric mean to see how things compare:

$$\begin{array}{r} \left. \text{2249~vintage}\rightarrow\sqrt{3.5*80} = 16.73 \right. \end{array}$$ (4.10)

$$\begin{array}{r} \left. \text{2286~vintage}\rightarrow\sqrt{4.5*75} = 18.37 \right. \end{array}$$ (4.11)

The better rated wine with the geometric mean seems to be the 2286 vintage. The geometric mean can help with the varying proportions, but notice that we lose the scaling. In other words, we can compare the values but we cannot say that we have an average rating of 16.73 out of neither 100 or 5\. The other solution would be to normalise the data into a common scale first and then apply the calculations.

We can also define a weighted geometric mean as follows:

$$\begin{array}{r} {WGM = \exp\left\lbrack \frac{{\sum\limits_{i = 1}^{n}\ln}w_{i}x_{i}}{\sum\limits_{i = 1}^{n}w_{i}} \right\rbrack.} \end{array}$$ (4.12)

This can be useful when we need to calculate a mean in a dataset with a large number of repeated values.

### 4.3.5 Harmonic Mean

Another alternative to summarising our data with a single central number is the harmonic mean. In this case, instead of using the sum or the multiplication of the numbers like the arithmetic or the geometric means, we rely on the sum of the reciprocals.

To calculate the harmonic mean we need to do the following:

1.  Take the reciprocal of each value in our data.

2.  Calculate their arithmetic mean.

3.  Take the reciprocal of the result and multiply by the number of values.

In other words:

$$\begin{array}{r} {HM = \frac{n}{\sum\limits_{i = 1}^{n}\frac{1}{x_{1}}} = n\left( {\sum\limits_{i = 1}^{n}x_{i}^{- 1}} \right)^{- 1}.} \end{array}$$ (4.13)

We can create a function in Python to obtain the harmonic mean as follows:

![](images/comp04_18.jpg)

Note that the code above, as indeed shown in Equation (4.13), is not able to handle zeroes in the list on numbers x. For our age list of Battlestar Galactica officers we have that the harmonic mean is given by:

![](images/comp04_19.jpg)

Note that the harmonic mean is always the least of the three means we have discussed, with the arithmetic mean being the greatest. If we include the 2052-year-old Cylon the harmonic mean is 43.

The harmonic mean is a useful centrality measure when we are interested in data that relates to ratios or rates. In financial applications, for example in price-to-earnings (P/E) ratios in an index. Let us see an example.

Say for instance that you have two companies, Weyland Corp and Cyberdyne Systems. Each with a market capitalisation of $60 billion and $40 billion respectively. Their earnings are $2.5 billion and $3 billion each. With this information we have that Wayland Corp has a P/E ratio of 24, and Cyberdyne systems of 13.33.

Consider now that we have an investment that has 20% in Wayland and the rest in Cyberdyne. We can calculate the P/E ratio of the index with a weighted harmonic mean defined as follows:

$$\begin{array}{r} {WHM = \frac{\sum\limits_{i = 1}^{n}w_{i}}{{\sum\limits_{i = 1}^{n}w_{i}}x_{i}^{- 1}}.} \end{array}$$ (4.14)

For the index mentioned above we have that the weighted harmonic mean is given by:

$$\begin{array}{r} {PE_{WHM} = \frac{0.2 + 0.8}{\frac{0.2}{24} + \frac{0.8}{13.33}} = 14.63.} \end{array}$$ (4.15)

If we were to use the weighted arithmetic mean we will overestimate the P/E ratio:

$$\begin{array}{r} {PE_{wAM} = (0.2)(24) + (0.8)(13.22) = 18.93.} \end{array}$$ (4.16)

This is because the arithmetic mean gives more weight to larger values.

For another example where the harmonic mean is used is in the context of rates, think for example speed. Consider a trip performed by Captain Suru of the *USS Discovery* to rescue Commander Michael Burnham:

*   On the way to the rescue, *USS Discovery* travelled 180 Light Years in 2.6 seconds

*   After the successful rescue, due to damaged sustained to the spore drive, *USS Discovery* made the trip back in 8 seconds

*   Captain Suru instructed Lieutenant Commander Stamets to use the same route both ways

If we are interested in determining the average speed across the entire trip, back and forth, we can use the arithmetic mean and make the following calculation:

$$\begin{array}{r} {0.5\left\lbrack {\left( \frac{180}{2.6} \right) + \left( \frac{180}{8} \right)} \right\rbrack = 45.86\frac{\text{LY}}{\text{sec}}.} \end{array}$$ (4.17)

This would be a good estimate if we had travelled different distances at different speeds. However, given that we used the same route, the arithmetic mean would imply that we actually travelled more slowly on the way there. However, we know that the spore drive was in spotless condition to start with. Let us use instead the harmonic mean:

$$\begin{array}{r} {2\left\lbrack {\left( \frac{2.6}{180} \right) + \left( \frac{3.4}{180} \right)} \right\rbrack^{- 1} = 33.96\frac{\text{LY}}{\text{sec}}.} \end{array}$$ (4.18)

In this case we take into account that we covered the first 180 Light Years quicker and therefore spent less time travelling compared to the second leg. The harmonic mean does this for us at lightning speed.

We should also note that the harmonic mean is used in the definition of the F1 score used in classification modelling[⁴](#chapter4.xhtml_fn4_4). It is effectively the harmonic mean of precision and recall, both of which are actually rates, and as we have seen, the harmonic mean is helpful when comparing these sorts of quantities.

## 4.4 Dispersion

Knowing where our data is centred is of great help. However, that is not the end of the tale. There is much more we can tell from the tail, quite literally. If we know how far our values are from the centre of the distribution, we get a better picture of the data we have in front of us. This is what we mean by dispersion, and it helps us understand variability. If all the values in our data are very close to the central value, we have a very homogeneous dataset. The wider the distribution, the more heterogeneous our data is. Let us take a look at some useful dispersion measures.

### 4.4.1 Setting the Boundaries: Range

A very straightforward measure of dispersion is the width covered by the values in the dataset. This is called the range and it is simply the difference between the maximum and minimum values in the dataset.

The first step in calculating the range is to obtain the boundaries. In other words, we need to find the maximum and minimum values. For our Physics marks from [Table 3.1](#chapter3.xhtml_tbl3_1) we can do this as follows:

![](images/comp04_20.jpg)

We can then simply calculate the difference:

![](images/comp04_21.jpg)

This is such a common thing to do that NumPy has a method for arrays called .ptp() or peak-to-peak:

![](images/comp04_22.jpg)

With it we can also calculate the range for the marks array in one go:

![](images/comp04_23.jpg)

We can see from the results above that History (6) has a wider range and this means that the variability in the marks is higher than for Spanish (4).

For our pandas dataframe we can use pretty much the same methods as above. Let us take a look at the maximum and minimum values of the fuel consumption column we have been analysing:

![](images/comp04_24.jpg)

We can actually apply the NumPy peak-to-peak function to the pandas series too:

![](images/comp04_25.jpg)

For the car data grouped by transmission type we can calculate the range as follows:

![](images/comp04_26.jpg)

### 4.4.2 Splitting One's Sides: Quantiles, Quartiles, Percentiles and More

In many cases it is useful to group observations into several equal groups. This is effectively what we are doing with the median: It represents the middle position of our data when dividing it into two parts. Half of the data has values lower than the median and the other half is higher. Positions like the median are useful as they indicate where a specified proportion of our data lies. These landmark points are known as *quantiles* and they split our observations into equal groups.

We may want to create not only two groups, but for example four groups, such that the values that split the data give 25% of the full set each. In this case these groups have a special name: *quartiles*. Note that if we partition our data into *n* groups, we have *n* − 1 quantiles. In the case of quartiles we have therefore 3 of them, with the middle one being equal to the median. Other quantiles with special names include deciles, which split the data into 10 groups, and percentiles split it into 100 groups. In this case the 50^(*t**h*) percentile corresponds to the median.

We find our *n* − 1 quantiles by first ranking the data in order, and then cutting it into *n* − 1 equally spaced points on the interval, obtaining *n* groups. It is important to mention that the terms quartile, decile, percentile, etc. refer to the cut-off points and not to the groups obtained. The groups should be referred to as quarters, tenths, etc.

As we mentioned before, quantiles are useful to specify the position of a set of data. In that way, given an unknown distribution of observations we may be able to compare its quantiles against the values of a known distribution. This can help us determine whether a model is a good fit for our data. A widely used method is to create a scatterplot known as the Q-Q plot or quantile-quantile plot. If the result is (roughly) linear, the model is indeed a good fit.

Let us take a look at the quartiles for the Physics marks in [Table 3.1](#chapter3.xhtml_tbl3_1). We will use the quantile method in NumPy, where we pass the array we need to analyse as a first argument, followed by the desired quantile. In the case of quartiles we want to partition our data into *n* = 4 groups and thus we require *n* − 1 = 3 quartiles, namely 0.25, 0.5 and 0.75:

![](images/comp04_27.jpg)

The quantile method can take a sequence for the quantiles required and we can indicate which axes we are interested in analysing. In this way, we can obtain the quartiles for each subject in a single line of code:

![](images/comp04_28.jpg)

In a pandas dataframe we can do pretty much the same as above as there is also a quantile method for dataframes:

![](images/comp04_29.jpg)

The method can also take an array of quantile values as the NumPy one. Let us get, for example, the first and 100-th percentile for the miles per gallon column in our dataset:

![](images/comp04_30.jpg)

Note that we can use the describe method in a pandas dataframe to obtain some measures such as the quartiles:

![](images/comp04_31.jpg)

We get the quartiles as calculated above and we also get other information such as the maximum and minimum we described in the previous section. We also get the count of data and mean as defined in [Section 4.3.3](#chapter4.xhtml_sec4_3_3) and the standard deviation (std), which we will discuss in [Section 4.4.4](#chapter4.xhtml_sec4_4_4).

### 4.4.3 Mean Deviation

Think of how you would describe the departure from an established route or course of action, even an accepted standard. The larger that gap, the bigger the departure or *deviation*. We can use this idea to consider the variation of all the observations of a dataset from a central value, for example the mean. If we calculate the mean of the deviations of all values from the arithmetic mean, we are obtaining the mean deviation of our dataset.

By definition the chosen measure of central tendency is indeed central, and so we expect to have values larger and lower than it. In order for our mean deviation to avoid cancelling out positive and negative values, we take the absolute value of the deviations, in this case given by the difference from the point *x*[*i*] from the mean *μ*, in other words |*x*[*i*] − *μ*|. The mean deviation for *n* observations is therefore given by:

$$\begin{array}{r} \left. MD = \frac{1}{n}\left. \sum\limits_{i = 1}^{n} \right|x_{i} - \mu \middle| . \right. \end{array}$$ (4.19)

The mean deviation provides us with information about how far, on average, our observations are spread out from a central point, in this case the mean. We can create a function to calculate the mean deviation:

![](images/comp04_32.jpg)

With that function in place, we can calculate the mean absolute deviation for our Physics marks:

![](images/comp04_33.jpg)

We can also apply it to our array of marks:

![](images/comp04_34.jpg)

Notice than the mean deviation for Spanish and History marks is the same. This means that on average, the marks for these two subjects are 1.64 units from their respective means; 8.3 for Spanish and 7.3 for History. Notice that the interpretation of the mean deviation requires, therefore, the context of the average value.

In pandas we have a dataframe method called mad that calculates the mean absolute deviation of the values in the dataframe. For our cars observations, the mean absolute deviation for fuel consumption is:

![](images/comp04_35.jpg)

Similarly, for the mean absolute deviation for fuel consumption by transmission is:

![](images/comp04_36.jpg)

### 4.4.4 Variance and Standard Deviation

We have seen that we can get a measure of the dispersion from a central value by calculating the difference from it. In the previous section we took the differences and used the absolute value to avoid the cancelling out of positive and negative values. Another possibility is to take the square of each difference. We ensure in that way that we obtain positive values, and have the advantage that we make the measure more sensitive. Let us take a look.

#### Variance

This new measure of dispersion is called the *variance* and for a population with mean *μ*, the population variance is given by:

$$\begin{array}{r} {\sigma^{2} = \frac{1}{n}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \mu} \right)^{2}}.} \end{array}$$ (4.20)

For a sample, the variance is calculated as follows:

$$\begin{array}{r} {s^{2} = \frac{1}{n - 1}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \overline{X}} \right)^{2}}.} \end{array}$$ (4.21)

Notice that the only difference between the population and sample variances is the factor used in the calculation. We use *n* − 1 for the sample variance to obtain an unbiased estimate of the variability. This is because for a sample we would tend to obtain a lower value than the real variance for the population. The factor *n* − 1 makes the sample variance larger.

In many cases we are interested in calculating the sample variance to estimate the population variance, or we may be interested in saying something about the sampling error of the mean. If the sample size is *n* and the population mean *μ* is known, then the most appropriate estimation of the population variance is given by Equation (4.20). And we are done.

However, it is usually the case that we do not know the value of *μ*. Instead we can estimate it by using the sample mean $\overline{X}$. With a fixed value of $\overline{X}$ we need to know *n* − 1 of the elements in the sample to determine the remaining element. That element, therefore, cannot be freely assigned; and although we have used *n* elements to calculate the mean, we need to reduce the number by one to obtain the mean squared deviation. The number of values that are free to vary is called the *degrees of freedom* of a statistic.

#### Standard Deviation

Calculating the square of the difference is helpful, but it leaves us with much larger units and in some cases units that are difficult to interpret as they would be the square of the unit. If we are interested in expressing the dispersion measurement in the same units as the original values, we need to simply take the square root of the variance. This measure of dispersion is called the *standard deviation*.

The population standard deviation is therefore given by:

$$\begin{array}{r} {\sigma = \sqrt{\frac{1}{n}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \mu} \right)^{2}}}.} \end{array}$$ (4.22)

The sample standard deviation is calculated as:

$$\begin{array}{r} {s = \sqrt{\frac{1}{n - 1}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \overline{X}} \right)^{2}}}.} \end{array}$$ (4.23)

We can calculate the population variance and standard deviation with the help of NumPy. For our Physics marks we can do the following:

![](images/comp04_37.jpg)

If we need to calculate the sample variance and standard deviation, we simply use the delta degrees of freedom parameter ddof, and we use n - ddof in the calculation. For our Physics marks we have:

![](images/comp04_38.jpg)

We can apply the same functions to the array of marks too. For the population variance and standard deviation:

![](images/comp04_39.jpg)

You may remember that when calculating the mean deviation for our student marks we obtained the same value for Spanish and History. With the standard deviation above we obtain markedly different values for the variance and standard deviation. From the values obtained we can see that the marks for History are spread wider than those for Spanish.

We can use the delta degrees of freedom parameter for the sample variance and standard deviation:

![](images/comp04_40.jpg)

For a pandas dataframe we can use the .var and .std methods provided. However, please note that these two methods provide by default the sample variance and standard deviation measures. If we are interested in the population variance and standard deviation we need to pass the parameter ddof=0. Let us take a look. For the fuel consumption variable in our cars dataset we have:

![](images/comp04_41.jpg)

Since the default is ddof=1 for these methods, to obtain the sample variance and standard deviation we simply do the following:

![](images/comp04_42.jpg)

For our grouped data by transmission we get the following sample variance and standard deviation measures:

![](images/comp04_43.jpg)

## 4.5 Data Description – Descriptive Statistics Revisited

As we have seen, we can summarise a lot of information from a dataset using the descriptive statistics discussed so far. The mean and standard deviation are the most common measures that are quoted in many data description tasks. This is because they can provide a good view of what our data looks like and these measures, as we shall see, can be used to compare against well-known distributions.

When the data does not match a distribution, or there it is skewed, it is sometimes preferable to use the median and the centiles such as the 10^(*t**h*) and 90^(*t**h*). We know that the .describe() method in pandas quotes the first and third quartiles. This is useful as it lets us define the interquartile range.

Although descriptive statistics tell us a lot about our data, they do not tell us everything. We may look at the mean or median value, but we cannot say anything about the outliers that happen to be in the data for example. We may want to look at the dispersion too and even then, different distributions have very different shapes and still have the same mean and standard deviation.

If we know that the data matches a known distribution we can use this information to our advantage. If the mean and the standard deviation are known, we can for instance express the values in our dataset as deviations from the mean as a multiple of the standard deviation. This is called a *Z*-score or standard score:

$$\begin{array}{r} {Z = \frac{x - \mu}{\sigma}.} \end{array}$$ (4.24)

The advantage of using these scores is that the values are effectively normalised, enabling us to make comparisons.

Other times, we may have two distributions that have similar average values and thus we can compare the standard deviations. However, if the units are different, or the average value is different, we need a variability measure that is independent of the units used and takes into account the means. In this case we can use the following transformation:

$$\begin{array}{r} {CV = \frac{100\sigma}{\mu},} \end{array}$$ (4.25)

and it is called the coefficient of variation. It is expressed as a percentage, and is defined as the ratio of the standard deviation to the mean. It encapsulates the degree of variability in relation to the mean of the population.

As you can imagine, we need other tools to continue making sense of the data we are analysing, and having a better view of different distributions is our next step.

# 5Definitely Maybe: Probability and Distributions

DOI: [10.1201/9781003160359-5](https://doi.org/10.1201/9781003160359-5)

The type statistical analysis we have seen in the previous chapters has concentrated on describing our data. However, we are also interested in making predictions based on it. In order to do that, we rely on the probability that certain phenomena will occur. We can quantify that probability with a number between 0 and 1, where the former is equivalent to saying that the phenomenon is impossible, and the latter that the phenomenon will occur for certain.

We can define probability in terms of relative frequency. In other words, from the number of times that an event happens, divided by the total number of trials in an actual experiment. Think of flipping a coin; the theoretical probability of getting a head is 1/2. If we flipped the coin 100 times we may not get exactly 50 heads, but a number close to it. Relative frequencies let us estimate the probability we are after based on the outcomes of an experiment or trial.

## 5.1 Probability

When we talk about uncertainty we tend to use the language of probability. Capturing data about the specific phenomena of interest provides us with important information to understand the randomness in the results obtained. This is known as empirical probability and it is obtained from experimental measurement. We call Ω the set of all possible events that may occur around the phenomenon we are interested in studying. There are some important properties that probabilities follow.

1.  In the sample space (Ω) for an experiment, the probability of *P*(*Ω*) is 1.

2.  For an event *A*, the probability of the event happening is given by *P*(*A*) = |*A*|/|*Ω*| where |⋅| is the cardinality of the event.

3.  Given the statement above, for any event *A*, the probability *P*(*A*) is between 0 and 1.

4.  For an any event *A* and its complement *A*^′, *P*(*A*) + *P*(*A*^′) = 1.

5.  If two events, *A* and *B*, are independent from each other, the probability of them occurring simultaneously is *P*(*A* ∪ *B*) = *P*(*A**B*) = |*A**B*|/|*Ω*| = *P*(*A*)*P*(*B*).

6.  If two events, *A* and *B*, cannot occur at the same time, we say they form a disjoint event. The probability of *A* or *B* occurring is given by *P*(*A* ∩ *B*) = *P*(*A*) + *P*(*B*).

7.  If two events, *A* and *B*, are not mutually exclusive, the probability of both occurring is *P*(*A* ∪ *B*) = *P*(*A*) + *P*(*B*) − *P*(*A* ∩ *B*).

We may also be interested in knowing the probability of an event *A* happening based on the occurrence of another event *B*. This is known as the conditional probability and is denoted as *P*(*A*|*B*). This is read as the probability of *A* given *B* and is calculated as:

$$\begin{array}{r} \left. P(A \middle| B) = \frac{|AB|}{|B|} = \frac{\frac{|AB|}{|\Omega|}}{\frac{|B|}{\Omega}}. \right. \end{array}$$ (5.1)

It is possible to ask about the conditional probability of *B* given *A* and the expression for this is given by:

$$\begin{array}{r} \left. P(B \middle| A) = \frac{|BA|}{|A|}. \right. \end{array}$$ (5.2)

We can substitute Equation (5.2) into Equation (5.1) and we obtain the following expression:

$$\begin{array}{r} \left. P(A \middle| B) = \frac{\left. P(B \middle| A)P(A) \right.}{P(B)}, \right. \end{array}$$ (5.3)

and this is known as Bayes’ theorem. It is named after the 18th-century English statistician and Presbyterian minister Thomas Bayes based a posthumous publication[¹](#chapter5.xhtml_fn5_1) presented to the Royal Society in 1763\. There is an alternative interpretation of the concept of probability known as Bayesian probability. Instead of using the relative frequency of an event, probability is thought of as reasonable expectation representing a state of knowledge or as quantification of a personal belief. This expectation can be updated from prior ones.

The probability *P*(*A*|*B*) in Equation (5.3) is known as the *posterior* probability, and *P*(*A*) is the *prior*. *P*(*B*|*A*) is called the likelihood. Bayes’ theorem can be thought of as a rule that enables us to update our belief about a hypothesis *A* in light of new evidence *B*, and so our posterior belief *P*(*A*|*B*) is updated by multiplying our prior belief *P*(*A*) by the likelihood *P*(*B*|*A*) that *B* will occur if *A* is actually true.

This rule has had a number of very successful applications, for example, in machine learning classification[²](#chapter5.xhtml_fn5_2) problems where the Naïve Bayes Classifier is a favourite. It can also be applied to a variety of things, even in space, the final frontier. An example I enjoy of the use of this approach is the account of Laplace determining the mass of Saturn[³](#chapter5.xhtml_fn5_3). Let us know talk about the role that random variables have in the calculation of probabilities and their distribution.

## 5.2 Random Variables and Probability Distributions

We have been referring to important concepts in statistics, for instance in [Chapter 4](#chapter4.xhtml) we talked about population and sample. We know that the idea of taking samples is to draw conclusions about the population. We may be interested in understanding a given characteristic of the population, but we may not have the entire data. This can be solved by estimating a parameter from the sample statistic to determine a parameter that describes the population. The samples can be taken at random and thus we need to understand some ideas behind random variables.

### 5.2.1 Random Variables

Let us consider the following example. You are faced with Harvey Dent, aka Two-Face, and Batman is nowhere to be seen. Mr Dent uses his coin to wield his weapon of choice: Decisions. Depending on whether the coin lands on the scarred or the clear face, we may end with different outcomes, evil or less so. Say that the coin is flipped twice and it can land on either the scarred face (S) or the clear face (C). For this situation, we have the following possible outcomes:

*   SS

*   SC

*   CS

*   CC

In the encounter with Mr Dent above, we have managed to create a random variable. A random variable is a variable that takes on different values determined by chance.

If we are interested in the number of times that the coin leads Two-Face to act evilly, we need to count the number of times the coin lands on the S face. We will call our variable of interest *X*, and according to the information above, it can take the values 0, 1, or 2.

We can use this information to build a table that tells us how frequent the outcomes may be. In particular, we can look at the relative frequency of the outcomes, which in turn can be interpreted as the probability of a particular outcome to be realised. For example, there is only one time in four that no S occurs in our experiment. The relative frequency of this outcome is 1/4. This means that we have a 0.25 probability of getting this result.

[Table 5.1](#chapter5.xhtml_tbl5_1) shows the probabilities for all outcomes and it represents the probability distribution of our statistical experiment.

[Table 5.1:](#chapter5.xhtml_b5tbl5_1) Probability of our coin flipping experiment.

| *X* | Probability *P*(*X* = *x*) | Cumulative Probability *P*(*X* ≤ *x*) |
| --- | --- | --- |
| 0 | 0.25 | 0.25 |
| 1 | 0.50 | 0.75 |
| 2 | 0.25 | 1.00 |

We can now ask about the probability that the value of our random variable *X* falls within a specified range. This is called the cumulative probability. For example, if we are interested in the probability of obtaining one or fewer S outcomes, we can calculate the probability of obtaining no S, plus the probability of getting one S:

$$\begin{aligned} {P(X \leq 1)} & {= P(X = 0) + P(X = 1),} \\ & {= 0.25 + 0.50 = 0.75.} \end{aligned}$$ (5.4)

For our coin experiment with Two-Face, the cumulative probability distribution for *P*(*X* ≤ *x*) is in the last column of [Table 5.1](#chapter5.xhtml_tbl5_1).

### 5.2.2 Discrete and Continuous Distributions

The variable *X* in our experiment with Two-Face's coin can only take four possible outcomes and thus we refer to its probability distribution as a discrete probability distribution. The frequency function that describes our discrete random variable experiment is called the probability mass function or PMF.

If the random variable we are studying can take any value between two specified values, then the variable is called continuous and, imaginatively enough, its probability distribution is called a continuous probability distribution.

The probability that a continuous random variable will take a particular value is zero and this means that we cannot express the distribution in the form of a table. We require instead a mathematical expression. We refer to this expression as the probability density function or PDF. The area under the curve described by the PDF is equal to 1 and it tells us the probability:

$$\begin{array}{r} {\int_{- \infty}^{\infty}p(x)dx = 1,} \end{array}$$ (5.5)

and the probability that our random variable takes a value between two values *a* and *b* is given by the area under the curve bounded by *a* and *b*.

Sometimes it is useful to go the other way around. In other words, given a distribution, we may want to start with a probability and compute the corresponding *x* for the cumulative distribution. This can be done with the percent point function (PPF). We can think of the PPF as the inverse of the cumulative distribution function.

### 5.2.3 Expected Value and Variance

Given the scenario above with Mr Dent, we can ask what value we should expect to obtain. To answer this question we need to find the expected value of our random variable. For a discrete random variable the expected value *E*(*X*) is given by:

$$\begin{array}{r} {E(X) = \mu = {\sum x_{i}}p_{i},} \end{array}$$ (5.6)

where *p*[*i*] is the probability associated with the outcome *x*[*i*]. This is effectively a weighted average as described in [Section 4.3.4](#chapter4.xhtml_sec4_3_4). For our experiment above we have that the mean value is:

$$\begin{array}{r} {\mu = E\lbrack X\rbrack = 0(0.25) + 1(0.5) + 2(0.25) = 1.} \end{array}$$ (5.7)

This means that if we flip a fair coin 2 times we expect 1 S face; or equivalently the fraction of heads for two flips is one half. But what about the variability in our experiment. Well, we are therefore interested in looking at the variance of our discrete random variable which is given by:

$$\begin{aligned} {Var(X)} & {= \sigma^{2} = E\left\lbrack \left( {X - E\lbrack X\rbrack} \right)^{2} \right\rbrack,} \\ & \\ & {= = E\left\lbrack {X^{2} - 2XE\lbrack X\rbrack + E{\lbrack X\rbrack}^{2}} \right\rbrack,} \end{aligned}$$

$$\begin{aligned} {Var(X)} & {= E\lbrack X^{2}\rbrack - 2E\lbrack X\rbrack E\lbrack X\rbrack + E{\lbrack X\rbrack}^{2},} \\ & \\ & {= = E\lbrack X^{2}\rbrack - E\lbrack X\rbrack^{2}.} \end{aligned}$$ (5.8)

In other words, the variance of *X* is equal to the mean of the square of *X* minus the square of the mean of *X*. For our coin experiment this can be written as:

$$\begin{array}{r} {\sigma^{2} = {\sum x_{i}^{2}}p_{i} - \mu^{2}.} \end{array}$$ (5.9)

Substituting the values we have that:

$$\begin{array}{r} {\sigma^{2} = 0^{2}(0.25) + 1^{2}(0.5) + 2^{2}(0.25) - 1^{2} = 0.5.} \end{array}$$ (5.10)

In the case of a continuous variable with PDF *f*(*x*), we have that the expected value is defined as:

$$\begin{array}{r} {E(X) = \mu = \int_{- \infty}^{\infty}xf(x)dx,} \end{array}$$ (5.11)

and the variance is given by:

$$\begin{aligned} {Var(X)} & {= E\lbrack X^{2}\rbrack - \mu^{2},} \\ & \\ & {= \int_{- \infty}^{\infty}x^{2}f(x) - \left\lbrack {\int_{- \infty}^{\infty}xf(x)} \right\rbrack^{2}.} \end{aligned}$$ (5.12)

The results obtained in Equations (5.7) and (5.10) are suitable for two flips of Mr Dent's coin. However, we are now curious to know about the probability distribution for the fraction of S faces we get if we were to increase the number of flips to, say, 100\. We can ask Python to help us.

![](images/comp05_1.jpg)

With the help of the random.choice function in the random module in Python, we can choose values at random from the list provided, in this case between the discrete values 0 or 1\. Let 1 be the S face we are interested in. We throw the fateful coin 100 times by default (nflips=100), and we store the results in a list called flips. Let us see the result of a few of instances of the 100 flips:

![](images/comp05_2.jpg)

We have performed 100 flips on three different trials. In the first trial we obtained 57 scar faces, 46 in the second trial and 54 in the third. The fraction of scar faces is close to 50, but to be able to assert the expected value we may need to do the experiment several more times. Perhaps 100, 250, 1000 or even 10000 times. Once again, lets get Python to help:

![](images/comp05_3.jpg)

Here, we store the number of S faces obtained in each trial in the array called results. We can now ask Python to throw the coins:

![](images/comp05_4.jpg)

We can look at the mean, variance and standard deviations obtained in each of the experiments:

![](images/comp05_5.jpg)

We are looking at the fraction of S faces obtained and that is why we are dividing by the total number of flips, i.e. *n**f**l**i**p**s* = 100. We can look at the frequency of each result. This can be seen in the histogram shown in [Figure 5.1](#chapter5.xhtml_fig5_1). We can see that as the number of experiments increases, we get a better defined distribution.

![](images/ch05_fig009.jpg)

[Figure 5.1:](#chapter5.xhtml_b5fig5_1) Probability distribution of the number of S faces in Two-Face's fair coin flipped 100 times.

The distribution that emerges as the number of experiments grows is called the normal distribution and this is the result of taking a random sample of size *n* from any distribution. For sufficiently large *n*, the sample mean $\overline{X}$ follows approximately the normal distribution with mean *μ* and standard deviation $\sigma/\sqrt{n}$ where *μ* and *σ* are the mean and standard deviation of the population from which the sample was selected. This is the central limit theorem and we will look at this in more detail later on in [Section 5.4.4](#chapter5.xhtml_sec5_4_4).

## 5.3 Discrete Probability Distributions

Now that we are better acquainted with what a probability distribution is, we will take a look at a few of the most widely used discrete probability distributions.

### 5.3.1 Uniform Distribution

Let us start with one of the most straightforward probability distributions, the uniform distribution. As the name implies, it describes the case where every possible outcome has an equal likelihood of happening. An example of this is the casting of a fair die: Each face is equally likely to be obtained with a probability of 1/6. Another example is drawing any card from a standard deck of cards, where each card has a probability of 1/52 to be drawn.

The probability mass function (PMF) for the uniform distribution is given by:

$$\begin{array}{r} {f(x) = \frac{1}{n},} \end{array}$$ (5.13)

where *n* is the number of values in the range. It is also possible to use upper and lower bounds, denoted as *U* and *L* respectively. In this way we can express the number of values in the range as *n* = *U* − *L* + 1.

In terms of upper and lower bounds, the probability mass function for the uniform distribution can be written as:

$$\begin{array}{l} {f(x) = \left\{ \begin{array}{ll} \frac{1}{U - L + 1} & {\text{for~}L \leq x \leq U + 1,} \\ & \\ {\, 0} & {\text{for~}x < L\text{~or~}x > U + 1.} \end{array}~ \right.} \end{array}$$ (5.14)

The cumulative distribution function for the uniform distribution is given by:

$$\begin{array}{l} {F(x) = \left\{ \begin{array}{ll} 0 & {\text{for~}x < L,} \\ & \\ {\,\frac{x - L}{U - L + 1}} & {\text{for~}L \leq x \leq U + 1,} \\ & \\ {\, 1} & {\text{for~}x > U + 1.} \end{array}~ \right.} \end{array}$$ (5.15)

The mean of the uniform distribution can be calculated as follows:

$$\begin{aligned} \mu & {= {\sum\limits_{1}^{n}x_{i}}f(x_{i}) = \frac{1}{n}{\sum\limits_{i = 0}^{n - 1}i},} \\ & \\ & {= \frac{1}{n}\frac{n(n - 1)}{2},} \\ & \\ & {= \frac{n - 1}{2},} \end{aligned}$$ (5.16)

where we have used the following identity:

$$\begin{array}{r} {{\sum\limits_{i = 0}^{n - 1}i} = \frac{n(n - 1)}{2}.} \end{array}$$ (5.17)

Equation (5.16) is the standard version of the mean for the uniform distribution where the lower bound is 0\. Recalling that *E*[*X* + *c*] = *E*[*X*] + *c*, where *c* is a constant, we can write our mean as follows:

$$\begin{array}{r} {\mu = \frac{n - 1}{2} + L = \frac{L + U}{2},} \end{array}$$ (5.18)

where the last expression is obtained by substituting *n* = *U* − *L* + 1. This shows that the mean value of the uniform distribution is the arithmetic mean of the upper and lower bounds.

The variance of the uniform distribution is given by *σ*² = *E*[*X*²] − *E*[*X*]² and thus:

$$\begin{array}{r} {\sigma^{2} = \frac{1}{n}{\sum\limits_{i = 0}^{n - 1}i^{2}} + \left( \frac{n - 1}{2} \right)^{2}.} \end{array}$$ (5.19)

The second term of the expression above is given by Equation (5.16), whereas the first term can be calculated with the identity:

$$\begin{array}{r} {{\sum\limits_{i = 0}^{n - 1}i^{2}} = \frac{n(n - 1)(2n - 1)}{6}.} \end{array}$$ (5.20)

Substituting Equation (5.20) into Equation (5.19) and expanding:

$$\begin{aligned} \sigma^{2} & {= \frac{1}{n}\frac{n(n - 1)(2n - 1)}{6} + \frac{n^{2} - 2n + 1}{4},} \\ & \\ & {= \frac{2n^{2} - 3n + 1}{6} + \frac{n^{2} - 2n + 1}{4},} \\ & \\ & {= \frac{4n^{2} - 6n + 2 - 3n^{2} + 6n - 3}{12} = \frac{n^{2} - 1}{12}.} \end{aligned}$$ (5.21)

Let us go back to the idea of throwing a die. We can model the PMF of the uniform distribution in Python with the help of uniform from scipy.stats as follows:

![](images/comp05_6.jpg)

The array x in the code above represents our random variable. Here, the values refer to the faces of our die. We can now call the pdf(x, loc, scale) method, where x is the random variable. The distribution is uniform on *[*0,1*]*. If we use the parameters loc and scale, we obtain the uniform distribution on [loc, loc + scale]. We can see the depiction of the uniform distribution PDF in the upper left-hand panel of [Figure 5.2](#chapter5.xhtml_fig5_2).

![](images/comp05_7.jpg)![](images/ch05_fig010.jpg)

[Figure 5.2:](#chapter5.xhtml_b5fig5_2) The uniform distribution.

The cumulative distribution function can be obtained with cdf(x, loc, scale) as shown in the code below. We can see a depiction for our die rolls in the upper right-hand side panel of [Figure 5.2](#chapter5.xhtml_fig5_2).

![](images/comp05_8.jpg)

As we can see, the probabilities add up to 1 as expected. Let us now look at the percent point function (PPF). We start by postulating some probabilities and calculate the corresponding random variables:

![](images/comp05_9.jpg)

We store the probabilities from 0.1 to 1 in steps of 0.1 in the probs array. We then calculate the PPDF with the ppf method. The result is shown in the lower left-hand side panel of [Figure 5.2](#chapter5.xhtml_fig5_2).

Finally, let us look at generating random variates that follow the uniform distribution. We can do this with the help of rvs(loc, scale, size), where the last parameter specifies the shape of the arrays requested. Let us look at generating 10000 random variates. Please note that the entries will be of type float, so we will cast them as integers to get a better feel for the actual throw of a die:

![](images/comp05_10.jpg)

Since in our example we can only obtain integer numbers from our dice, we are casting the random variates given by rvs as integers. A histogram of these random variates is shown in the lower right-hand side panel of [Figure 5.2](#chapter5.xhtml_fig5_2).

Let us see what the mean and population variance for the random variables above are:

![](images/comp05_11.jpg)

Using the Equations (5.18) and (5.21) we can check the values from the theoretical distribution:

![](images/comp05_12.jpg)

### 5.3.2 Bernoulli Distribution

Remember our encounter with Mr Dent and his fateful coin? Provided that his coin is fair, for a single coin flip we have one of two outcomes each with a probability of 50%. This scenario can be described by the Bernoulli distribution.

The distribution bears the name of the 17-th century mathematician Jacob Bernoulli who defined what we now call a Bernoulli trial: An experiment with only two possible outcomes. His posthumous book *Ars Conjectandi*[⁴](#chapter5.xhtml_fn5_4) is perhaps one of the first textbooks on formal probability, and in it the probabilistic folklore of trials with outcomes described as “success” or “failure” started getting cemented.

Coin flipping is a classic example of the Bernoulli distribution as there are only two possible outcomes. In the case of Mr Dent's coin we have the scarred and the clear faces. One could argue that for a fair coin the distribution could be a uniform distribution too. Similarly, the case of rolling a die can be cast as a Bernoulli distribution if we fold the outcomes into 2, for instance getting an odd or an even number. The two outcomes of our Bernoulli trial are such that a success (1) is obtained with probability *p* and a failure (0) with probability *q* = 1 − *p*. This is therefore the PMF of the Bernoulli distribution:

$$\begin{array}{r} {f(x) = p^{x}{(1 - p)}^{1 - x},\text{~for~}x \in \left\{ 0,1 \right\}.} \end{array}$$ (5.22)

For our coin *p* = *q* = 0.5, but the probabilities need not be equal. The coin may be biased, or the Bernoulli trial may be the outcome of a fight between me and Batman… He is much more likely to win! My success may be 0.12 and his 0.88.

The mean of the Bernoulli distribution is:

$$\begin{array}{r} {\mu = (1)(p) + 0(1 - p) = p.} \end{array}$$ (5.23)

For our coin flipping experiment the mean is *μ* = 0.5. The variance of the Bernoulli distribution is:

$$\begin{aligned} \sigma^{2} & {= {(p - 1)}^{2}p + {(p - 0)}^{2}(1 - p),} \\ & {= p - p^{2},} \\ & {= p(1 - p).} \end{aligned}$$ (5.24)

The variance is the multiplication of the two possible outcomes. For our coin flipping experiment the variance is *σ*² = 0.25.

Python has us covered with the bernoulli implementation in SciPy. Let us create a distribution for the encounter between me and Batman. The outcomes are failure (0) or success (1) and *p* = 0.12 for my success. The PMF can be seen in the top left-hand panel of [Figure 5.3](#chapter5.xhtml_fig5_3) and we calculate it with Python as follows:

![](images/comp05_13.jpg)![](images/ch05_fig011.jpg)

[Figure 5.3:](#chapter5.xhtml_b5fig5_3) The Bernoulli distribution.

The CDF for the Bernoulli distribution is easily obtained:

![](images/comp05_14.jpg)

The PPF, as you expect, will return the outcome given certain probabilities:

![](images/comp05_15.jpg)

We can obtain random variates that follow the Bernoulli distribution as follows:

![](images/comp05_16.jpg)

Let us compare the result obtained versus theoretical values:

![](images/comp05_17.jpg)

### 5.3.3 Binomial Distribution

Let us revisit our coin toss encounter with Two-Face, where we know that flipping a coin one time has one of two possible outcomes: Either the scarred face or the clear one. What if we were to challenge our villainous friend to make his decision on 2 out of 3 flips, or 4 out of 5 or many more throws, say *k* out of *n* flips. Well, we are facing a situation similar to that encountered in [Section 5.2.3](#chapter5.xhtml_sec5_2_3) where we tested with 100 trials and went up to 10000.

Each of the coin flips follows a Bernoulli distribution as explained in [Section 5.3.2](#chapter5.xhtml_sec5_3_2). The repeated trials imply the sum of these Bernoulli random variables. This sum will follow the binomial distribution. We require though that each of the trials has the same probability of success (and therefore of failure). Also, each trial is independent from any other trial, in other words, the previous flip does not influence the outcome of the next one.

Back to the challenge to Two-Face. We may be interested in the way we obtain *k* results out of *n* items, irrespective of their order. We can calculate this with the help of the **binomial coefficient[⁵](#chapter5.xhtml_fn5_5)**:

$$\begin{array}{r} {\left( \begin{array}{l} n \\ k \end{array} \right) = \frac{n!}{(n - k)!k!},} \end{array}$$ (5.25)

where *n*! stands for *n* factorial, and we can read the binomial coefficient as “choose *k* out of *n*” or “*n* choose *k*”. Check [Appendix D](#appD.xhtml_appD) for a derivation of the binomial coefficient, and there are no prizes for guessing why this distribution is called binomial.

The probability mass function for the binomial distribution is given by:

$$\begin{array}{r} {f(k,n,p) = \left( \begin{array}{l} n \\ k \end{array} \right)p^{k}q^{(n - k)},} \end{array}$$ (5.26)

where *p* is the probability of success in each trial, *q* = 1 − *p* is the probability of failure, *n* is the number of trials and *k* is the number of successes that can occur among the *n* trials. Remember that the values for *p* and *q* should remain the same from one trial to the next, and they do not need to be equal to each other.

We can use Equation (5.26) to determine the probability of getting no (0) scar faces in 3 flips:

$$\begin{aligned} {f(0,3,0.5)} & {= \frac{3!}{3!0!}{(0.5)}^{0}{(1 - 0.5)}^{3 - 0},} \\ & {= (1)(1){(0.5)}^{3},} \\ & {= 0.125.} \end{aligned}$$ (5.27)

The mean of the binomial distribution can be obtained as follows:

$$\begin{aligned} \mu & {= {\sum\limits_{k = 1}^{n}k} \cdot \left( \begin{array}{l} n \\ k \end{array} \right)p^{k}q^{(n - k)},} \end{aligned}$$ (5.28)

$$\begin{array}{r} {= n{\sum\limits_{k = 1}^{n}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)}p^{k}q^{(n - k)},} \end{array}$$ (5.29)

$$\begin{aligned} & \\ & {= np{\sum\limits_{k = 1}^{n}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)}p^{(k - 1)}{(1 - p)}^{(n - k)}.} \end{aligned}$$ (5.30)

In Equation (5.28) we start the sum from 1 as the case *k* = 0 does not have a contribution. In Equation (5.29) we have used the binomial property:

$$\begin{array}{r} {k \cdot \left( \begin{array}{l} n \\ k \end{array} \right) = n \cdot \left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right),} \end{array}$$ (5.31)

We have taken the factor *n* out of the sum as the latter does not depend on *n*. Now, we are going to do some re-writing and express *n* − *k* as (*n* − 1) − (*k* − 1):

$$\begin{aligned} \mu & {= np{\sum\limits_{k = 1}^{n}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)}p^{(k - 1)}{(1 - p)}^{(n - 1) - (k - 1)},} \end{aligned}$$ (5.32)

$$\begin{array}{r} {= np{\sum\limits_{j = 0}^{m}\left( \begin{array}{l} m \\ j \end{array} \right)}p^{j}{(1 - p)}^{m - j},} \end{array}$$ (5.33)

$$\begin{array}{r} {= np.} \end{array}$$ (5.34)

Here, we have made some substitutions in Equation (5.33), such that *n* − 1 = *m*, and *k* − 1 = *j*. The sum in Equation (5.33) is equal to 1 as it is the sum of all probabilities for all outcomes.

The variance of the binomial distribution is given by:

$$\begin{aligned} \sigma^{2} & {= E\lbrack X^{2}\rbrack - \mu^{2},} \\ {= {\sum\limits_{k = 1}^{n}k^{2}}\left( \begin{array}{l} n \\ k \end{array} \right)p^{k}{(1 - p)}^{n - k} - {(np)}^{2},} & \end{aligned}$$ (5.35)

$$\begin{array}{r} {= n{\sum\limits_{k = 1}^{n}k}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)p^{k}{(1 - p)}^{n - k} - {(np)}^{2}.} \end{array}$$ (5.36)

The sum in Equation (5.35) runs from 1 as the case *k* = 0 does not contribute to it. In Equation (5.36) we have used the following property:

$$\begin{array}{r} {k^{2}\left( \begin{array}{l} n \\ k \end{array} \right) = kk\left( \begin{array}{l} n \\ k \end{array} \right) = kn\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right).} \end{array}$$ (5.37)

Let us now use the following identity *p*^(*k*) = *p**p*^(*k* − 1):

$$\begin{array}{r} {\sigma^{2} = np{\sum\limits_{k = 1}^{n}k}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)p^{k - 1}{(1 - p)}^{n - k} - {(np)}^{2},} \end{array}$$ (5.38)

and we can simplify the expression above:

$$\begin{aligned} {\sigma^{2} =} & {np{\sum\limits_{k = 1}^{n}k}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)p^{k - 1} \cdot} \\ & {{(1 - p)}^{(n - 1) - (k - 1)} - {(np)}^{2},} \end{aligned}$$ (5.39)

$$\begin{aligned} & {= np{\sum\limits_{j = 0}^{m}{(j + 1)}}\left( \begin{array}{l} m \\ j \end{array} \right)p^{j}{(1 - p)}^{m - j} - {(np)}^{2},} \end{aligned}$$ (5.40)

$$\begin{aligned} & \\ = & {np\left( {(n - 1)p + 1} \right) - {(np)}^{2},} \end{aligned}$$ (5.41)

$$\begin{aligned} {\sigma^{2} =} & {{(np)}^{2} + np(1 - p) - {(np)}^{2},} \end{aligned}$$ (5.42)

$$\begin{aligned} & {= np(1 - p).} \end{aligned}$$ (5.43)

In Equation (5.40) we have distributed the sum and expressed it as two terms, the first being the expected value of the binomial distribution and the second the sum of all probabilities:

$$\begin{aligned} {{\sum\limits_{j = 0}^{m}j}\left( \begin{array}{l} m \\ j \end{array} \right)p^{j}{(1 - p)}^{m - j}} & {+ {\sum\limits_{j = 0}^{m}\left( \begin{array}{l} m \\ j \end{array} \right)}p^{j}{(1 - p)}^{m - j},} \end{aligned}$$ (5.44)

$$\begin{aligned} & \\ {mp} & {+ 1,} \end{aligned}$$ (5.45)

$$\begin{aligned} & \\ {(n - 1)p} & {+ 1.} \end{aligned}$$ (5.46)

Note that the binomial distribution for the case where *n* = 1 is actually a Bernoulli distribution. You can check the mean and variance for the Bernoulli distribution is recovered when only one trial is run.

In Python, the binomial distribution can be calculated with binom. For our several attempts with our coin, we can check the probability obtained in Equation (5.27) as follows:

![](images/comp05_18.jpg)

Let us calculate the probability mass function (PMF) and the cumulative distribution function for obtaining 0, 1, …, 100 scar faces in 100 attempts. The results can be seen in the top panels of [Figure 5.4](#chapter5.xhtml_fig5_4):

![](images/comp05_19.jpg)![](images/ch05_fig012.jpg)

[Figure 5.4:](#chapter5.xhtml_b5fig5_4) The binomial distribution.

The PPF for our experiment can be seen in the bottom left-hand side of [Figure 5.4](#chapter5.xhtml_fig5_4) and is calculated as follows:

![](images/comp05_20.jpg)

Finally, let us obtain 10000 random variates that follow the binomial distribution as shown in the bottom right-hand side of [Figure 5.4](#chapter5.xhtml_fig5_4):

![](images/comp05_21.jpg)

We can see what the mean and variance are for our experiment and compare with the sample mean and sample variance above:

![](images/comp05_22.jpg)

### 5.3.4 Hypergeometric Distribution

Starbuck has been chasing Cylons that jumped well into our quadrant and she is now stranded in our planet. After recovering for a few days, to pass the time she talks to us about an interesting card game popular among the Twelve Colonies: Triad. In the game, hexagonal cards show a large star surrounded by a border with smaller stars. After trying to explain the rules to us, and realising that we do not have a triad deck of cards, we teach her some of the card games we play in this planet, like poker or Texas hold ’em. Let us play: Starbuck starts with a deck of 52 cards, and she is dealt 4 cards. If those 4 cards are returned to the deck, the next time we deal the probabilities remain the same, but if we hold those cards, the deck now has only 48 cards. What happens then?

Let us go through a first deal with Starbuck by considering the probability of getting an ace of any suit. There are 4 aces in a deck and for the first card we have 4/52, or 1/13, chance of getting an ace. Starbuck is a lucky person and she gets an ace! For the second card, since the ace obtained is no longer in the deck, the probability of getting an ace is now different. In the case where an ace is drawn in the first hand, the probability would be 3/51, but if Starbuck did not get an ace in the first hand, the chances would be 4/51. The game continues and, as you can see, the outcome of the next trial depends on the outcome of the previous one, and one of the key assumptions behind the binomial distribution is broken.

For repeated trials where the probabilities remain constant, or when replacement is enabled, the distribution is binomial. For a single trial, we recover the Bernoulli distribution. But what about a different type trial, like the simple game with our Battlestar Galactica officer? The outcome may still be either success or failure, but without replacing the cards, the probabilities shift. This type of trial is called a hypergeometric experiment and its distribution is called a hypergeometric distribution.

It sounds like a grandiose name, and perhaps a little bit scary, but there is a reason behind the it. Consider first a sequence where each succeeding term is produced by multiplying the previous term by a fixed number, called the common ratio. This type of sequence is called a geometric progression and they have been studied for centuries. Simply take a look at Euclid's Elements[⁶](#chapter5.xhtml_fn5_6). An example of a geometric progression with common ratio 1 − *p* is:

$$\begin{array}{r} {p,\, p(1 - p),\, p{(1 - p)}^{2},\ldots,p{(1 - p)}^{n}.} \end{array}$$ (5.47)

Generalisations of these types of progressions have been used in a variety of applications from quantum mechanics to engineering[⁷](#chapter5.xhtml_fn5_7) for the description of elliptic curves or solving differential equations. The idea behind the generalisation is that successive terms, say *k* and *k* + 1, get applied different proportions that vary relative to each other, all this determined by a rational function. Since these progressions go beyond the geometric one described above, they are referred to as hypergeometric.

The probability mass function for the hypergeometric distribution in a population of size *N* is given by the number of samples that result in *k* successes divided by the number of possible samples of size *n*:

$$\begin{array}{r} {f(k,N,K,n) = \frac{\left( \begin{array}{l} K \\ k \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} N \\ n \end{array} \right)},} \end{array}$$ (5.48)

where *K* is the number of successes in the population. As mentioned above, the denominator is the number of samples of size *n*. The numerator is made out of two factors, the first one is the number of combinations of *k* successes observed out of the number of successes in the population (*K*). The second corresponds to the failures, where *N* − *K* is the total number of failures in the population.

Let us go back to our card game with Starbuck, and we can now consider the probability of getting 2 aces when 4 cards are dealt. This means that *k* = 2, *N* = 52, *K* = 4 and *n* = 4:

$$\begin{aligned} {f(2,52,4,4)} & {= \frac{\left( \begin{array}{l} 4 \\ 2 \end{array} \right)\left( \begin{array}{l} {52 - 4} \\ {4 - 2} \end{array} \right)}{\left( \begin{array}{l} 52 \\ 4 \end{array} \right)},} \\ & \\ & {= \frac{(6)(1128)}{270725},} \\ & {= 0.02499954.} \end{aligned}$$ (5.49)

In other words, there is about 2.5% chance of Starbuck getting 2 aces when dealt 4 cards. In Python, we can use the SciPy implementation of the hypergeometric PMF as follows:

![](images/comp05_23.jpg)

For cases where the population *N* is large, the hypergeometric distribution approximates the binomial. Let us go catch some Pokémon with Ash Ketchum and Pikachu. We have a large container of Poké Balls; the container has two types of balls, 575 Poké Balls and 425 Beast Balls. Pikachu will take 10 balls out of the container for us. What is the probability that we will get 3 Beast Balls? Well, we can use the hypergeometric PMF to get the result:

$$\begin{aligned} {f(3,1000,425,10)} & {= \frac{\left( \begin{array}{l} 425 \\ 3 \end{array} \right)\left( \begin{array}{l} {1000 - 425} \\ {10 - 3} \end{array} \right)}{\left( \begin{array}{l} 1000 \\ 10 \end{array} \right)},} \\ & \\ & {= \frac{(1.2704 \times 10^{7})(3.9748 \times 10^{15})}{2.6340 \times 10^{23}},} \\ & {= 0.19170.} \end{aligned}$$ (5.50)

Using Python we have that:

![](images/comp05_24.jpg)

We can compare this to a binomial point estimate:

$$\begin{array}{r} {\left( \begin{array}{l} 10 \\ 3 \end{array} \right){(0.425)}^{3}{(0.575)}^{7} = 0.19143.} \end{array}$$ (5.51)

The results are pretty close and the idea behind this proximity is that as the population *N* grows to be larger and larger, although we do not replace the Poké Balls, the probability of the next event is nearly the same as before. This is indeed because we have a large population. We can now go and “catch ’em all”.

We are now interested in describing the mean and variance for the hypergeometric distribution. Let us start with the mean; let *P*[*X* = *k*] = *f*(*k*, *N*, *K*, *n*) and we calculate the expectation value for *X*^(*r*):

$$\begin{array}{r} {E\lbrack X^{r}\rbrack = {\sum\limits_{k = 0}^{n}k^{r}}\frac{\left( \begin{array}{l} K \\ k \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} N \\ n \end{array} \right)}.} \end{array}$$ (5.52)

We can use some useful identities of the binomial coefficient:

$$\begin{aligned} {k\left( \begin{array}{l} K \\ k \end{array} \right)} & {= K\left( \begin{array}{l} {K - 1} \\ {k - 1} \end{array} \right),} \end{aligned}$$ (5.53)

$$\begin{array}{r} {\left( \begin{array}{l} N \\ n \end{array} \right) = \frac{1}{n} \cdot n\left( \begin{array}{l} N \\ n \end{array} \right) = \frac{1}{n} \cdot N\left( \begin{array}{l} {N - 1} \\ {n - 1} \end{array} \right).} \end{array}$$ (5.54)

Substituting Expressions (5.53) and (5.54) into Equation (5.52) and writing *k*^(*r*) as *k* ⋅ *k*^(*r* − 1):

$$\begin{array}{r} {E\lbrack X^{r}\rbrack = \frac{nK}{N}{\sum\limits_{k = 1}^{n}k^{r - 1}}\frac{\left( \begin{array}{l} {K - 1} \\ {k - 1} \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} {N - 1} \\ {n - 1} \end{array} \right)}.} \end{array}$$ (5.55)

We are writing the sum from *k* = 1 as the case for 0 does not contribute to the sum. If we define *j* = *k* − 1 and *m* = *K* − 1 we can rewrite the above expression as:

$$\begin{array}{r} {E\lbrack X^{r}\rbrack = \frac{nK}{N}{\sum\limits_{j = 0}^{n - 1}{(j + 1)}^{r - 1}}\frac{\left( \begin{array}{l} m \\ j \end{array} \right)\left( \begin{array}{l} {(N - 1) - m} \\ {(n - 1) - j} \end{array} \right)}{\left( \begin{array}{l} {N - 1} \\ {n - 1} \end{array} \right)}.} \end{array}$$ (5.56)

The sum in Expression (5.56) can be seen as the expectation value of a random variable *Y* with parameters *N* − 1, *K* and *n* − 1 and we end up with the following recursion formula:

$$\begin{array}{r} {E\lbrack X^{r}\rbrack = \frac{nK}{N}E\lbrack{(Y + 1)}^{r - 1}\rbrack,} \end{array}$$ (5.57)

and therefore the mean is given by:

$$\begin{array}{r} {\mu = \frac{nK}{N}.} \end{array}$$ (5.58)

For the variance, remember that *V**a**r*[*X*] = *E*[*X*²] − *E*²[*X*]. We can use the recursion formula obtained above to get the first term in the variance and thus:

$$\begin{aligned} \sigma^{2} & {= \frac{nK}{N}\left( {\frac{(n - 1)(K - 1)}{N - 1} + 1} \right) - \left( \frac{nK}{N} \right)^{2},} \\ & \\ & {= \frac{nK}{N}\left( {\frac{(n - 1)(K - 1)}{N - 1} + 1 - \frac{nK}{N}} \right),} \\ & \\ & {= \frac{nK}{N}\left( \frac{N^{2} - Nn - NK + nK}{N(N - 1)} \right),} \\ & \\ & {= \frac{nK}{N}\left( \frac{N - n}{N - 1} \right)\left( {1 - \frac{K}{N}} \right).} \end{aligned}$$ (5.59)

Let us play a different card game with Starbuck. This time it is Bridge, where a hand is such that 13 cards are selected at random and without replacement. We can use the hypergeom implementation in SciPy to understand this game better. Let us look at the distribution of hearts in a bridge hand. Let us see what Starbuck may experience. First, let us see the PMF and CDF for our experiment:

![](images/comp05_25.jpg)

The PMF can be seen in the upper left-hand panel of [Figure 5.5](#chapter5.xhtml_fig5_5), and the CDF in the upper right-hand one. Notice that there are 13 cards for each of the suits in the deck. If we were to ask for the distribution of red cards, the distribution will start looking more and more like a binomial.

![](images/ch05_fig013.jpg)

[Figure 5.5:](#chapter5.xhtml_b5fig5_5) The hypergeometric distribution.

The PPF for our game of bridge can be seen in [Figure 5.5](#chapter5.xhtml_fig5_5) in the lower left-hand panel and here is the code for that:

![](images/comp05_26.jpg)

Finally, let us create a set of 1000 observations following this hypergeometric distribution:

![](images/comp05_27.jpg)

A histogram of these values can be seen in the lower right-hand panel of [Figure 5.5](#chapter5.xhtml_fig5_5). We can compare these values with the mean and variance for the hypergeometric distribution:

![](images/comp05_28.jpg)

### 5.3.5 Poisson Distribution

After having played cards with Starbuck in the previous section, we start talking about the number of Cylon Raptors that she had experienced in the day prior to landing on our planet. For some time, nothing seemed to appear, and then two of them may show up in succession. A bit like waiting for a bus at your local bus stop.

Events like these may be described, within their context, as rare in the sense that they do not happen that often. Some examples include: The release of an electron by the change of a neutron to a proton in radioactive beta decay[⁸](#chapter5.xhtml_fn5_8), the number of hits to your website over a period of time, the number of births in a hospital during a given day, the number of road accidents occurring at a particular interval, the number of single photons detected[⁹](#chapter5.xhtml_fn5_9) in an experiment, or as mentioned, the number of buses arriving to your local bus stop, and even the number of Cylon Raptors scouting for Battlestar Galactica.

These phenomena can be described with the Poisson distribution. It is named after the French mathematician Siméon Denis Poisson, and it was derived in 1837\. It was famously used by Bortkiewicz to describe the number of deaths by horse kicking in the Prussian army[^(10)](#chapter5.xhtml_fn5_10). A Poisson experiment is such that the following conditions are met:

*   The number of successes can be counted

*   The mean number of successes that occurs in a specific interval is known

*   Outcomes are independent of each other

*   The probability that a success occurs is proportional to the size of the interval

Consider the time interval *t* in which Starbuck is looking for Cylon Raptors. We can break that time in smaller intervals, *δ**t*, small enough so that no two events occur in the same interval. We find an event with probability *P*(1, *δ**t*) = *l**δ**t* and its complement, i.e. no event with probability *P*(0, *δ**t*) = 1 − *l**δ**t*. We are interested in determining the probability of getting *n* Cylon Raptor sightings in the interval *t*.

Let us assume that we know *P*(0, *t*). We can reasonably ask about the probability of observing a Cylon Raptor in the interval *t* + *δ**t*. Since the events are independent the probability is given by the product of the individual probabilities:

$$\begin{array}{r} {P(0,t + \delta t) = P(0,t)(1 - l\delta t).} \end{array}$$ (5.60)

We can rewrite the expression above as a rate of change as follows:

$$\begin{array}{r} {\frac{P(0,t + \delta t) - P(0,t)}{\delta t} = \frac{dP(0,t)}{dt} = - lP(0,t).} \end{array}$$ (5.61)

The solution of this differential equation is *P*(0, *t*) = *C**e*^(−*l**t*). At *t* = 0 we have no sightings and thus the probability *P*(0, 0) = 1 which means that *C* = 1:

$$\begin{array}{r} {P(0,t) = e^{- lt}.} \end{array}$$ (5.62)

What is the probability for the case where there are Cylon Raptor sightings, i.e. *n* ≠ 0. We can break this into two parts as follows:

1.  The probability of having all *n* sightings in the interval *t* and none in *δ**t*, and

2.  Having *n* − 1 sightings in *t* and one in *δ**t*.

Let us take a look:

$$\begin{array}{r} {P(n,t + \delta t) = P(n,t)(1 - l\delta t) + P(n - 1,t)l\delta.} \end{array}$$ (5.63)

In the limit *δ**t* → 0, the expression above is given by the following differential equation for *P*(*n*, *t*):

$$\begin{array}{r} {\frac{dP(n,t)}{dt} + lP(n,t) = lP(n - 1,t).} \end{array}$$ (5.64)

From Equation (5.64) it is possible to show that the probability of finding *n* events in the interval *t* is given by the following expression:

$$\begin{array}{r} {P(n,\mu) = \frac{\mu^{n}}{n!}e^{- \mu},} \end{array}$$ (5.65)

where *μ* = *l**t*. The expression above is the probability mass function for the Poisson distribution. We can now turn our attention to obtaining the mean and variance for the Poisson distribution.

The mean or expected value of the Poisson distribution can be calculated directly from the probability mass function obtained in Equation (5.65):

$$\begin{aligned} {E\lbrack X\rbrack} & {= {\sum\limits_{n = 0}^{\infty}n}P(n,\mu) = {\sum\limits_{n = 0}^{\infty}n}\frac{\mu^{n}}{n!}e^{- \mu},} \\ & \\ & {= e^{- \mu}{\sum\limits_{n = 1}^{\infty}n}\frac{\mu^{n}}{n!} = \mu e^{- \mu}{\sum\limits_{n = 1}^{\infty}\frac{\mu^{n - 1}}{(n - 1)!}},} \\ & {= \mu e^{- \mu}{\sum\limits_{m = 0}^{\infty}\frac{\mu^{m}}{m!}}.} \end{aligned}$$ (5.66)

We can recognise the Taylor expansion for *e*^(*μ*) in expression (5.66) and thus:

$$\begin{array}{r} {E\lbrack X\rbrack = \mu e^{- \mu}e^{\mu} = \mu.} \end{array}$$ (5.67)

The parameter *μ* in the Poisson distribution is therefore the mean number of successes that occur during a specific interval.

For the variance, we know that *V**a**r*[*X*] = *E*[*X*²] − *E*²[*X*]. The second term can be easily obtained from the mean value above. For the first term we can use the following identity: *E*[*X*²] = *E*[*X*(*X* − 1)] + *E*[*X*]. For this expression, the second term is known, and we can use a similar approach to the one used for calculating the mean to obtain the value of *E*[*X*(*X* − 1)]:

$$\begin{aligned} {E\lbrack X(X - 1)\rbrack} & {= {\sum\limits_{n = 0}^{\infty}n}(n - 1)\frac{\mu^{n}}{n!}e^{- \mu} = \mu^{2}e^{- \mu}{\sum\limits_{n = 2}^{\infty}\frac{\mu^{n - 2}}{(n - 2)!}},} \\ & \\ & {= \mu^{2}e^{- \mu}{\sum\limits_{m = 0}^{\infty}\frac{\mu^{m}}{m!}} = \mu^{2}e^{- \mu}e^{\mu} = \mu^{2}.} \end{aligned}$$ (5.68)

Hence the variance is given by:

$$\begin{array}{r} {Var\lbrack X\rbrack = \mu^{2} + \mu - \mu^{2} = \mu.} \end{array}$$ (5.69)

As we can see, the variance of the Poisson distribution is equal to the mean value *μ*.

Let us say that Starbuck has experienced an average of *μ* = 2 Cylon Raptors per hour. We can use Equation (5.65) to determine the probability of getting 0, 1, 2 or 3 sightings:

$$\begin{aligned} {P(0,2)} & {= 2^{0}\frac{e^{- 2}}{0!} = 0.1353,} \\ {P(1,2)} & {= 2^{1}\frac{e^{- 2}}{1!} = 0.2707,} \\ {P(2,2)} & {= 2^{2}\frac{e^{- 2}}{2!} = 0.2707,} \\ {P(3,2)} & {= 2^{3}\frac{e^{- 2}}{3!} = 0.1805.} \end{aligned}$$

Let us see what Python returns for the example above. We can use the poisson implementation in SciPy and calculate the PMF as follows:

![](images/comp05_29.jpg)

The Poisson distribution can be obtained as a limit of the binomial distribution we discussed in [Section 5.3.3](#chapter5.xhtml_sec5_3_3). This can be done by letting *n* be a large number of trials, in other words *n* → ∞. We also fix the mean rate *μ* = *n**p*. Equivalently, we can make the probability *p* be very small such that *p*→ 0. In doing so, we are effectively saying that there is no longer a fixed number of events in the interval in question. Instead, each new event does not depend on the number of events already occurred, recovering the statistical independence for the events. The PMF for the binomial distribution given by Equation (5.26) can be written as follows:

$$\begin{aligned} {P(X)} & {= \lim\limits_{n\rightarrow\infty}\frac{n!}{k!(n - k)!}\left( \frac{\mu}{n} \right)^{k}\left( {1 - \frac{\mu}{n}} \right)^{n - k},} \end{aligned}$$ (5.70)

$$\begin{aligned} & \\ & {= \frac{\mu^{k}}{k!}e^{- \mu}.} \end{aligned}$$ (5.71)

which is the Poisson PMF we obtained before.

Let us go back to the SciPy implementation of the Poisson distribution. We know that the PMF can be calculated with poisson.pmf. If the average number of Cylon Raptors were 4, the PMF will be given by the top leff-hand panel of [Figure 5.6](#chapter5.xhtml_fig5_6) and can be calculated as follows:

![](images/comp05_30.jpg)![](images/ch05_fig014.jpg)

[Figure 5.6:](#chapter5.xhtml_b5fig5_6) The Poisson distribution.

The PMF shows the probability of sighting between 0 and 14 Cylon Raptors in the same time interval.

The cumulative distribution function can be seen in the top right-hand panel of [Figure 5.6](#chapter5.xhtml_fig5_6) and is calculated as follows:

![](images/comp05_31.jpg)

We can calculate the occurrences for a given probability with the PPF:

![](images/comp05_32.jpg)

and the result is shown in the lower left-hand panel of [Figure 5.6](#chapter5.xhtml_fig5_6).

Finally, we can generate random variates that follow the Poisson distribution as follows:

![](images/comp05_33.jpg)

Here, we started with *μ* = 4, which in the Poisson distribution corresponds to the mean and variance. As we can see, the values obtained from the 1000 random variates we generated are close to that parameter. The histogram of these values can be seen in the lower right-hand panel of [Figure 5.6](#chapter5.xhtml_fig5_6).

## 5.4 Continuous Probability Distributions

The probability distributions we have discussed so far have all been discrete. We now turn our attention to continuous distributions. Remember that if the random variable of interest can take any value between two specified values, then the variable is called continuous, and imaginatively enough, its probability distribution is called a continuous probability distribution.

### 5.4.1 Normal or Gaussian Distribution

No self-respecting book on statistics would avoid talking about the normal distribution. It can be argued that it would be better to simply call it Gaussian as it seems that normal is not the norm. Gaussian alludes to the description of the famous bell-shaped curve by Carl Friedrich Gauss. As a matter of fact its original name was *law of errors* as given that Gauss[^(11)](#chapter5.xhtml_fn5_11) used it to model errors in astronomical observations in 1823 as we mentioned in [Section 1.3](#chapter1.xhtml_sec1_3).

One may argue that there is nothing normal about the normal distribution. As we will see, the distribution runs from minus infinity to infinity, and never ever touches or crosses the *x*-axis. If we were to use this to describe, for example, the height of “normal” people, we would not be surprised to find that Gulliver's discovery of tiny Lilliputians, or Jack's encounter with a bone-bread-making giant are real. The term “normal” has become a moniker to mean typical or common. The use became more popular thanks to Karl Pearson who later clarified[^(12)](#chapter5.xhtml_fn5_12) the use of “normal” in the sense of being typical, as opposed to being normative:

> “Many years ago I called the Laplace–Gaussian curve the normal curve, which name, while it avoids an international question of priority, has the disadvantage of leading people to believe that all other distributions of frequency are in one sense or another ‘abnormal’. That belief is, of course, not justifiable. It has led many writers to try and force all frequency by aid of one or another process of distortion into a ’normal’ curve.”

We mentioned that Gauss used the normal distribution to model errors in astronomy. We can motivate our discussion with a StarTrek example: Consider the use of *kellicams* or *qellqams* by the Klingon empire to measure distance.

Lieutenant Commander Worf informs us that a kellicam is roughly equal to two kilometers. But, how close is that correspondence? As good lower decks, we take the mission and make some measurements. The first measurement is 1.947 metres. For the second we get 2.099 metres. So what is it? The first or the second? Well, let us measure it again and then again and again. As it happens, each measure gives us a different answer and we end up with the following list of measures:

$$\begin{array}{l} \begin{array}{lll} 2.098 & 2.096 & 2.100 \\ 2.101 & 2.099 & 2.098 \\ 2.099 & 2.098 & 2.099 \\ 2.099 & 2.100 & 2.100 \\ 2.100 & 2.099 & 2.099 \end{array} \end{array}$$

A histogram of this data, shown in [Figure 5.7](#chapter5.xhtml_fig5_7), indicates that the “true” value for a kellicam in metres is 2.099 to the nearest millimetre. We can think of the measurements above in terms of errors: If there is a true value for the metres in a kellicam, as we measure the distance, we may incur some errors, but we are likely to obtain a measure close, or on target, for that value. As we get farther and farther from the true value, our chances of obtaining it are reduced. In other words, the rate at which the frequencies decrease is proportional to the distance from the true value.

![](images/ch05_fig015.jpg)

[Figure 5.7:](#chapter5.xhtml_b5fig5_7) Measures of a standard imperial Klingon kellicam in metres.

This is, however, not the end of the story. If that was the only condition on the frequencies, we may end up with a distribution that follows a parabolic curve. In that case, as we move farther from the true value, the frequencies would become negative, and as Mr. Spock would remind us, that is highly illogical. We can get the frequencies to level off as they get closer and closer to zero by requiring that the rate at which they fall off is proportional to the frequencies themselves. We say that data is normally distributed if the rate at which the frequencies observed fall off 1) is proportional to the distance of the score from the central value, and 2) is proportional to the frequencies themselves. This can be expressed by the following differential equation:

$$\begin{array}{r} {\frac{df(x)}{dx} = - k(x - \mu)f(x),} \end{array}$$ (5.72)

where *k* is a positive constant. We can solve this equation as follows:

$$\begin{aligned} {\int\frac{df(x)}{f(x)}} & {= - k\int(x - \mu)dx,} \\ {f(x)} & {= C\exp\left\lbrack {- \frac{k}{2}{(x - \mu)}^{2}} \right\rbrack.} \end{aligned}$$ (5.73)

We can find the value of *C* by recalling that this is a probability distribution and therefore the area under the curve must be equal to 1:

$$\begin{array}{r} {C\int_{- \infty}^{\infty}\exp\left\lbrack {- \frac{k}{2}{(x - \mu)}^{2}} \right\rbrack dx = 1.} \end{array}$$ (5.74)

It can be shown that the constant $C = \sqrt{k/2\pi}$. Our probability distribution is thus far given by

$$\begin{array}{r} {f(x) = \sqrt{\frac{k}{2\pi}}\exp\left\lbrack {- \frac{k}{2}{(x - \mu)}^{2}} \right\rbrack.} \end{array}$$ (5.75)

We can use Equation (5.75) to calculate the expected value. In order to simplify our calculation, let us consider transforming our variable such that *ν* = *x* − *μ* and therefore *E*[*x*] = *E*[*ν*] + *μ*. The expected value of *ν* is:

$$\begin{array}{r} {E\lbrack\nu\rbrack = \sqrt{\frac{k}{2\pi}}\int_{- \infty}^{\infty}\nu e^{- \frac{k}{2}\nu^{2}}d\nu.} \end{array}$$ (5.76)

Let $w = - \frac{k}{2}\nu^{2}$, and therefore *d**w* = −*k**ν**d**ν*. Substituting into (5.76):

$$\begin{aligned} {E\lbrack\nu\rbrack} & {= \sqrt{\frac{1}{2\pi k}}\int_{- \infty}^{\infty}e^{w}dw = 0} \\ {E\lbrack x\rbrack} & {= E\lbrack\nu\rbrack + \mu = 0 + \mu = \mu.} \end{aligned}$$ (5.77)

As expected, the expected value for the normal distribution is *μ*.

For the variance we have:

$$\begin{aligned} \sigma^{2} & {= \int_{- \infty}^{\infty}{(x - \mu)}^{2}f(x)dx,} \\ & \\ & {= \sqrt{\frac{k}{2\pi}}\int_{- \infty}^{\infty}{(x - \mu)}^{2}\exp\left\lbrack {- \frac{k}{2}{(x - \mu)}^{2}} \right\rbrack dx.} \end{aligned}$$

Let us make the following change of variable: *w* = *x* − *μ* and *d**w* = *d**x*. The variance of the normal distribution can then be expressed as:

$$\begin{array}{r} {\sigma^{2} = \sqrt{\frac{k}{2\pi}}\int_{- \infty}^{\infty}w^{2}e^{- \frac{k}{2}w^{2}}dw.} \end{array}$$ (5.78)

We can integrate the (5.78) by parts with:

$$\begin{array}{rlll} & {u = w,} & & {v = - \frac{1}{k}e^{- \frac{k}{2}w^{2}},} \\ & {du = dw,} & & {dv = we^{- \frac{k}{2}w^{2}}dw.} \end{array}$$

Substituting into our integral, we have:

$$\begin{array}{r} {\sigma^{2} = \sqrt{\frac{k}{2\pi}}\left\lbrack {- \frac{we^{- \frac{k}{2}w^{2}}}{k}} \right\rbrack_{- \infty}^{\infty} + \frac{1}{k}\sqrt{\frac{k}{2\pi}}\int_{- \infty}^{\infty}e^{- \frac{k}{2}w^{2}}dw.} \end{array}$$ (5.79)

The first term is zero, and the second one contains the PDF of the normal distribution multiplied by 1/*k* and therefore we have that:

$$\begin{aligned} \sigma^{2} & {= \frac{1}{k},} \\ k & {= \frac{1}{\sigma^{2}}.} \end{aligned}$$ (5.80)

This gives meaning to the constant *k* in terms of the variance of the normal distribution. As such, we are able to write our PDF in terms of the mean *μ* and the standard deviation *σ* as:

$$\begin{array}{r} {f(x) = \frac{1}{\sigma\sqrt{2\pi}}\exp\left\lbrack {- \frac{1}{2}\left( \frac{x - \mu}{\sigma} \right)^{2}} \right\rbrack.} \end{array}$$ (5.81)

We can determine the maximum of the probability distribution function of the normal distribution and show that the peak corresponds to the mean value *μ*. Furthermore, the points of inflection for the PDF are given by *μ* ± *σ*. In other words, the points where the PDF changes concavity lie one standard deviation above and below the mean. Given the importance of the parameters *μ* and *σ* to define the normal distribution, we sometimes use the notation *N*(*μ*, *σ*) to refer to a normal distribution with mean *μ* and standard deviation *σ*.

Let us go back to our measurements of the Klingon kellicam. Our Starfleet colleagues have amassed an impressive collection of measurements that follow a normal distribution with mean *μ* = 2.099 and standard deviation *σ* = 0.2. We can use this information to calculate the probability distribution function with Python as follows:

![](images/comp05_34.jpg)

A graph of the probability distribution function can be seen in the top-left hand panel of [Figure 5.8](#chapter5.xhtml_fig5_8).

![](images/ch05_fig016.jpg)

[Figure 5.8:](#chapter5.xhtml_b5fig5_8) The normal or Gaussian distribution.

As the normal distribution is continuous, obtaining the cumulative distribution function is as easy as calculating the following integral:

$$\begin{array}{r} {F(x) = \int_{- \infty}^{a}\frac{1}{\sigma\sqrt{2\pi}}\exp\left\lbrack {- \frac{1}{2}\left( \frac{x - \mu}{\sigma} \right)^{2}} \right\rbrack.} \end{array}$$ (5.82)

Unfortunately, there is no simple closed formula for this integral and the computation is best done numerically. Python is well suited to help with this. Another alternative is to use probability tables. In Python we can obtain the CDF as follows:

![](images/comp05_35.jpg)

The graph of the CDF for the normal distribution can be seen in the top right-hand panel of [Figure 5.8](#chapter5.xhtml_fig5_8). We can use the CDF to find the probability that a measurement is below 2 metres for example:

![](images/comp05_36.jpg)

Similarly, we can ask for the probability that a measurement is between one standard deviation above and below the mean:

![](images/comp05_37.jpg)

In other words, the probability of a kellicam measurement being between 1.89 and 2.299 metres is:

$$\begin{array}{r} {P(1.89 \leq X \leq 2.299) = 0.6826,} \end{array}$$ (5.83)

or equivalently, 68.2% of the observations are within 1 standard deviation of the mean. We will revisit this fact in the next section when we talk about the empirical rule and the standard normal distribution Z.

Now, given a normal distribution with parameters *μ* and *σ*, we can use Python to calculate the percent point function (PPF):

![](images/comp05_38.jpg)

and the result is shown in the bottom left-hand panel of [Figure 5.8](#chapter5.xhtml_fig5_8).

Another useful thing that we can do with Python is to create random variates that follow a normal distribution with parameters *μ* and *σ*.

![](images/comp05_39.jpg)

A histogram of these random variates is shown in the bottom right-hand panel of [Figure 5.8](#chapter5.xhtml_fig5_8). Let us compare the mean and standard deviations obtained with our randomly generated values and the parameters of our Gaussian function:

![](images/comp05_40.jpg)

#### The Binomial Distribution Approximated by a Normal Distribution

In [Section 5.2.3](#chapter5.xhtml_sec5_2_3) we looked at the repeated flipping of a coin in a growing number of experiments. As suggested by the last panel of [Figure 5.1](#chapter5.xhtml_fig5_1), the binomial distribution that describes our experiment can be approximated by a Gaussian curve with the same mean and standard deviation, i.e. *μ* = *n**p* and $\sigma = \sqrt{npq}$. This works well under the following conditions:

1.  the number of trials *n* is large,

2.  the probability of success is sufficiently small, and

3.  the mean *μ* = *n**p* is a finite number.

What does “sufficiently small” probability mean though? Well, to start with, if the underlying binomial distribution is skewed, the approximation is not going to be that good, so the closer the probability is to 0.5 the better. Let us consider the bulk of the Gaussian distribution to be two standard deviations from its mean and use this information to determine some bounds for the number of trials. We can express this in terms of the following inequalities:

$$\begin{array}{r} {\mu - 2\sigma > 0,\text{\quad\quad}\mu + 2\sigma < n,} \end{array}$$ (5.84)

substituting the mean and standard deviation for the binomial we have that:

$$\begin{array}{rlll} {np} & {> \sqrt{npq},} & {np + 2\sqrt{npq}} & {< n,} \\ {np} & {> 4q,} & {2\sqrt{npq}} & {< n(1 - p),} \\ {np} & {> 4 - 4p,} & {4 - 4q} & {< nq,} \\ {np} & {\geq 5,} & 5 & {\leq nq.} \end{array}$$ (5.85)

Since *p* and *q* are probabilities, their values must stay between 0 and 1, and therefore the inequalities are satisfied if *np* and *nq* are greater than 5.

Remember that the normal distribution is a continuous probability distribution, however the binomial is discrete. If we want to use the approximation we need to apply a continuity correction. The simplest thing to do is to add or subtract 0.5 to or from the discrete value.

### 5.4.2 Standard Normal Distribution Z

In the previous section, we motivated the discussion of the normal distribution from measurements obtained by our Starfleet colleagues to determine the length of a Klingon kellicam in metres. This gave us information to calculate the mean and standard deviation of the measures obtained. Depending on the mean and standard deviation, the shape of the probability distribution is different but the characteristics are the same. For instance, the inflection points will be given by *μ* ± *σ*, no matter what the individual values of *μ* and *σ* are. This means that we can use these characteristics to help us understand our data.

Consider for example a case where we need to compare different distributions. If we are able to bring them under the same footing, we have a better chance of comparing them. This is called standardisation, and the standard normal distribution is what we end up with. Think of the standard normal distribution as a special case of the normal distribution where the mean is 0 and the standard deviation is 1\. We can standardise our data by taking each raw measurement, subtracting the mean from it and dividing the result by the standard deviation. In other words:

$$\begin{array}{r} {z = \frac{X - \mu}{\sigma}.} \end{array}$$ (5.86)

This is usually referred to as the *z*-score and the values represent the number of standard deviations a specific observation is away from the mean. For example, if a *z*-score is −1.2 it means that the observation is 1.2 below the mean. This turns out to be a very effective way to understand each observation relative to the full distribution. It also helps with the comparison of distributions that have different parameters.

Furthermore, if our data is well described by a normal curve, we can use the standard normal to tell us something about the observations we have. In Equation (5.83) we calculated the probability that our Klingon kellicam measurement fell within a standard deviation of the mean obtaining a probability of around 68.2%. This is the case for any normal curve and this part of what we call the Empirical Rule. On a normal distribution:

*   about 68.2% of data will be within one standard deviation of the mean,

*   about 95.4% will be within two standard deviations of the mean, and

*   about 99.7% will be within three standard deviations of the mean

This is shown schematically in [Figure 5.9](#chapter5.xhtml_fig5_9). This information lets us make predictions about the probabilities of the phenomena we are studying, provided that the data is normally distributed. It is also a great way to identify outliers. Since 99.7% of the observations are supposed to be within three standard deviations of the mean, any value that is outside can be considered as a potential outlier. We can even use the Empirical Rule as a simplistic test for normality of our data: If more than 0.3% of the data is outside the three standard deviations from the mean, the data may not follow a normal distribution.

![](images/ch05_fig017.jpg)

[Figure 5.9:](#chapter5.xhtml_b5fig5_9) The empirical rule gives us approximations about the percentage of data observations within a number of standard deviations from the mean.

In Python, using SciPy, the standard normal distribution is obtained with the same methods used in the previous section. The default values for the mean and standard deviation are *μ* = 0 and *σ* = 1. We can get the probability distribution for the standard normal as follows:

![](images/comp05_41.jpg)

Notice that we do not need to specify the values for the mean or the standard deviation. Alternatively, we could have written this as norm.pdf(x, 1, 0). Similarly, we can use norm.cdf to obtain the cumulative distribution. Let us see the values obtained for the empirical rule:

![](images/comp05_42.jpg)

### 5.4.3 Shape and Moments of a Distribution

An important feature in the description of the empirical rule discussed above is the symmetry of the normal distribution around the mean. The shape of the distribution is a helpful measure of the normality of a distribution, and a way to characterise the shape is through the moments of the distribution. The *k*-th moment is defined as the expectation of the *k*-th power of the random variable *X*, i.e. *m*[*k*] = *E*[*X*^(*k*)]. As a matter of fact, we have already dealt with some of the moments of a distribution. The first moment is the expectation value or mean, whereas the second moment is the standard deviation.

The *k*-th moment of a distribution can be expressed as:

$$\begin{array}{r} {m_{k} = \frac{\mu_{k}}{\sigma_{k}} = \frac{E\left\lbrack \left( {X - \mu} \right)^{k} \right\rbrack}{E\left\lbrack \left( {X - \mu} \right)^{2} \right\rbrack^{k/2}}.} \end{array}$$ (5.87)

Thinking of our standard normal distribution, we can see that the first moment is indeed *μ* = 0:

$$\begin{aligned} m_{1} & {= \frac{\mu_{1}}{\sigma} = \frac{E\left\lbrack \left( {X - \mu} \right) \right\rbrack}{E\left\lbrack {(X - \mu)}^{2} \right\rbrack^{1/2}},} \\ & {= \frac{\mu - \mu}{(E\lbrack\left( {X - \mu)^{2}\rbrack} \right)^{1/2}} = 0} \end{aligned}$$ (5.88)

We said that the second moment of a distribution corresponds to the variance, and for a standard normal this has the value 1:

$$\begin{array}{r} {m_{2} = \frac{\mu_{2}}{\sigma^{2}} = \frac{E\left\lbrack \left( {X - \mu} \right)^{2} \right\rbrack}{E\left\lbrack {(X - \mu)}^{2} \right\rbrack^{2/2}} = 1} \end{array}$$ (5.89)

The mean tells us where our distribution is centred and the variance tells us about the dispersion in our distribution. It is clear that obtaining the moments of a distribution is a useful task and there is an easier way to generate them. We can do this with moment generating functions.

If *X* is a random variable, its moment generating function is given by:

$$\begin{array}{ll} {\phi(t)} & {= E\lbrack e^{tX}\rbrack,} \\ & {= \left\{ \begin{array}{ll} {{\sum\limits_{x}e^{tx}}P(X = x)} & \text{discrete~case,} \\ {\int_{- \infty}^{\infty}e^{tx}f(x)dx} & {\text{continuous~case}\text{.}} \end{array}~ \right.} \end{array}$$ (5.90)

The name of this mathematical object should be clear enough to explain what it does. Nonetheless, let us take a further look and write its Taylor expansion:

$$\begin{aligned} {E(e^{tX})} & {= E\lbrack 1 + tX + \frac{1}{2}t^{2}X^{2} + \frac{1}{3!}t^{3}X^{3} + \cdots\rbrack} \\ & {= 1 + tEX + \frac{1}{2}t^{2}E\lbrack X^{2}\rbrack + \frac{1}{3!}t^{3}E\lbrack X^{3}\rbrack + \cdots} \end{aligned}$$

As we can see we can generate the *k*-th moment *m*[*k*] = *E*[*X*^(*k*)] out of this series and we note that:

$$\begin{aligned} \left. \frac{d}{dt}E\left\lbrack e^{tX} \right\rbrack \right|_{t = 0} & {= E\lbrack X\rbrack,} \\ \left. \frac{d^{2}}{dt^{2}}E\left\lbrack e^{tX} \right\rbrack \right|_{t = 0} & {= E\lbrack X^{2}\rbrack.} \end{aligned}$$

We can compute the moment generating function for a standard normal random variable as follows:

$$\begin{aligned} {\phi(t)} & {= \frac{1}{\sqrt{2\pi}}\int_{- \infty}^{\infty}e^{tx}e^{- x^{2}/2}dx,} \\ & {= \frac{1}{\sqrt{2\pi}}e^{t^{2}/2}\int_{- \infty}^{\infty}e^{{(x - t)}^{2}/2}dx = e^{t^{2}/2},} \end{aligned}$$ (5.91)

where we have used the following expression:

$$\begin{array}{r} {tx - \frac{1}{2}x^{2} = - \frac{1}{2}( - 2tx + x^{2}) = \frac{1}{2}({(x - t)}^{2} - t^{2}).} \end{array}$$

We can obtain the moments of the normal distribution carrying out an integration by parts. For the standard normal we have that:

$$\begin{aligned} {\int_{- \infty}^{\infty}x^{n}e^{- \frac{x^{2}}{2}}dx} & {= \frac{x^{n + 1}}{n + 1}e^{- \frac{x^{2}}{2}}|_{- \infty}^{\infty} - \int_{- \infty}^{\infty}\frac{x^{n + 1}}{n + 1}\left( {- xe^{- \frac{x^{2}}{2}}} \right)dx,} \\ & {= \frac{1}{n + 1}\int_{- \infty}^{\infty}x^{n + 2}e^{- \frac{x^{2}}{2}}dx.} \end{aligned}$$

In terms of moments, we therefore have the following recurrence relation:

$$\begin{array}{r} {m_{n + 2} = (n + 1)m_{n}.} \end{array}$$ (5.92)

Now that we are able to obtain moments of a distribution in a more expeditious way, let us return to our description of the shape of our distributions: **Skewness** and **kurtosis**. Let us look first at skewness. Consider the distributions shown in [Figure 5.10](#chapter5.xhtml_fig5_10), as we can see, the symmetry shown by the standard normal distribution is broken and the tails of each distribution taper differently.

![](images/ch05_fig018.jpg)

[Figure 5.10:](#chapter5.xhtml_b5fig5_10) Positive and negative skewed distributions.

In a positive skewed distribution, the right tail is longer and thus the mass of the distribution is concentrated on the left of the curve. For a negative skewed distribution, the left tail is longer and the mass is concentrated on the right of the curve.

The third moment provides us with a way to measure the **skewness**. We denote it as *g*[1] and it is usually referred to as the Fisher-Pearson coefficient of skewness:

$$\begin{array}{r} {g_{1} = m_{3} = \frac{\mu_{3}}{\sigma^{3}}.} \end{array}$$ (5.93)

To correct for statistical bias, the adjusted Fisher-Pearson standardised moment coefficient is given by:

$$\begin{array}{r} {G_{1} = \frac{\sqrt{n(n - 1)}}{n - 1}g_{1}.} \end{array}$$ (5.94)

For data that is normally distributed, the skewness must be close to zero. This is because the skewness for the standard normal is 0:

$$\begin{array}{r} {E\lbrack X^{3}\rbrack = m_{3} = (1 + 1)m_{1} = 0.} \end{array}$$ (5.95)

If the Fisher-Pearson coefficient of skewness is greater than zero, we have a positive skewed dataset; if the value is smaller than zero we have a negative skewed dataset. We can calculate the Fisher-Pearson coefficient of skewness in Python with the help of skew in the statistics module of SciPy. Note that we can obtain the unbiased value with the bias=False parameter. Let us see the skewness of our kellicam measurements:

![](images/comp05_43.jpg)

Another measure about the shape of the normal distribution is the **kurtosis**. It tells us how curved the distribution is and whether it is heavy-tailed or light-tailed compared to the normal. The normal distribution is said to be mesokurtic. If a distribution has lighter tails than a normal curve it will tend to give us fewer and less extreme outliers than the normal. These distributions are called leptokurtic. Finally, if a distribution has heavier tails than a normal curve, we have a platykurtic distribution and we tend to have more outliers than with the normal. The three different kurtoses mentioned above are depicted in [Figure 5.11](#chapter5.xhtml_fig5_11).

![](images/ch05_fig019.jpg)

[Figure 5.11:](#chapter5.xhtml_b5fig5_11) Kurtosis of different distributions.

The kurtosis is measured with the fourth standard moment and defined therefore as:

$$\begin{array}{r} {g_{2} = m_{4} = \frac{\mu_{4}}{\sigma^{4}}.} \end{array}$$ (5.96)

Let us see the value of the kurtosis for the standard normal:

$$\begin{array}{r} {E\lbrack X^{4}\rbrack = m_{4} = (2 + 1)m_{2} = 3.} \end{array}$$ (5.97)

The kurtosis of a normal distribution is 3 and therefore platykurtic distributions have values lower than 3, whereas leptokurtic ones have values greater than 3\. Sometimes it is useful to subtract 3 from the value obtained and thus a normal distribution has a kurtosis value of 0. This makes it easier to compare. This is known as the Fisher definition of kurtosis.

In Python we can use kurtosis in the statistics module of SciPy. Note that we can obtain the unbiased value with the bias=False parameter. By default, the implementation used Fisher's definition of kurtosis. If you need the value in terms of the fourth moment, simply use the fisher=False parameter. Let us see the kurtosis of our kellicam measures:

![](images/comp05_44.jpg)

### 5.4.4 The Central Limit Theorem

The expected value and variance are concepts we are now familiar with. In particular, we looked at an experiment with a fair coin performed multiple times. We observed that the distribution starts resembling a normal distribution as the number of trials increases. Let us consider this in light of what we know now about the standard normal distribution.

What we did for our experiment consists of getting a sequence of independent and identically distributed (i.i.d.) random variables *X*[1], *X*[2], …*X*[*n*]. Let us consider that each of these observations has a finite mean such that *E*[*X*[*i*]] = *μ* and variance *σ*². The central limit theorem tells us that the sample mean $\overline{X}$ follows approximately the normal distribution with mean *μ* and standard deviation $\frac{\sigma}{\sqrt{n}}$. In other words $\overline{X} \simeq N(\mu,\frac{\sigma}{\sqrt{n}})$. We can even standardise the values and use $z = \sqrt{n}(\overline{x} - \mu)/\sigma$.

Let us look at this in terms of the moment generating function. Let *X*[*n*] be a random variable with moment generating function *ϕ*[*X*[*n*]](*t*), and *X* be a random variable with moment generating function *ϕ*[*X*](*t*). The central limit theorem therefore tells us that as *n* increases:

$$\begin{array}{r} {\lim\limits_{n\rightarrow\infty}\phi_{X_{n}}(t) = \phi_{X}(t),} \end{array}$$ (5.98)

and thus the CDF of *X*[*n*] converges to the CDF of *X*.

Let us use the information above to look at the central limit theorem. Assume that *X* is a random variable with mean *μ* and standard deviation *σ*. If, as in our experiment, *X*[1], *X*[2], …*X*[*n*] are independent and identically distributed following *X*, let $T_{n} = \frac{{\sum\limits_{i}X_{i}} - n\mu}{\sigma\sqrt{n}}$. The central limit theorem says that for every *x*, the probability *P*(*T*[*n*] ≤ *x*) tends to *P*(*Z* ≤ *z*) as *n* tends to infinity, where *Z* is a standard normal random variable.

To show this, let us define $Y = \frac{X - \mu}{\sigma}$ and $Y_{i} = \frac{X_{i} - \mu}{\sigma}$. Then *Y*[*i*] are independent, and distributed as *Y* with mean 0 and standard deviation 1, and $T_{n} = {\sum\limits_{i}Y_{i}}/\sqrt{n}$. We aim to prove that as *n* tends to infinity, the moment generating function of *T*[*n*], i.e. *ϕ*[*T*[*n*]](*t*), tends to the moment generating function of the standard normal. Let us take a look:

$$\begin{aligned} {\phi_{T_{n}}(t)} & {= E\left\lbrack e^{T_{n}t} \right\rbrack,} \\ & {= E\left\lbrack e^{\frac{t}{\sqrt{n}}Y_{1}} \right\rbrack \times \cdots \times E\left\lbrack e^{\frac{t}{\sqrt{n}}Y_{n}} \right\rbrack,} \\ & {= E\left\lbrack e^{\frac{t}{\sqrt{n}}Y} \right\rbrack^{n},} \\ & {= \left( {1 + \frac{t}{\sqrt{n}}E\lbrack Y\rbrack + \frac{t^{2}}{2n}E\lbrack Y^{2}\rbrack + \frac{t^{3}}{6n^{3/2}}E\lbrack Y^{3}\rbrack + \cdots} \right)^{n},} \\ & {= \left( {1 + 0 + \frac{t^{2}}{2n} + \frac{t^{3}}{6n^{3/2}}E\lbrack Y^{3}\rbrack + \cdots} \right)^{n},} \\ & {\simeq \left( {1 + \frac{t^{2}}{2n}} \right)^{2},} \\ & \left. \rightarrow e^{t^{2}/2}. \right. \end{aligned}$$ (5.99)

As we showed in Equation (5.91), *ϕ*[*Z*](*t*) = *e*^(*t*²/2) and therefore the limiting distribution is indeed the standard normal *N*(0, 1).

## 5.5 Hypothesis and Confidence Intervals

Our measurements for the length of a standard Klingon kellicam has proved so useful that the Vulcan Science Academy has asked us to take a look at an issue that has been puzzling Starfleet for quite some time and we are eager to help. It turns out that there has been a report of a gas leakage whose properties seem to be similar to hexafluorine gas, used in starship and sensor construction. The possibilities of an alternative gas for anti-intruder systems that is less lethal to non-Vulcans or non-Romulans seem exciting. We have been tasked with finding more about this gas, particularly after some reports have come about the potential anti-gravity effects that it seems to have on some Starfleet officers.

Since the gas is still under strict Federation embargo, we are not able to get the full details of all the population that has been exposed to the gas, but we have a sample of the crew members that first encountered it. We select 256 crew members that provide a good sample for what happened in the starship, and although we may not be able to account for all systematic variables, we are in a position to account for the hexafluorine-like substance. All in all, if we do find differences between crew that has been affected by this gas and those who have not, we may have a good case to continue with a more complete investigation. The mild anti-gravity effect the gas has is reflected in the mass of the person affected. We obtain a mean of 81.5 kg. Measuring the average weight of the crew seems to be around the right track, but this may tell us nothing about the comparison of the affected population with those who were not. For instance, a difference may be due to having selected heavier, non-affected crew members.

However, we are able to compare a score to a population of scores, in this case the mean. In other words, we can consider selecting every possible sample of size 256 of the unaffected population and calculate each sample mean. This will give us a distribution that can be used as a benchmark. We already have the sample from the affected starship and we can now compare these two populations of sample means. If we find a difference, we are now onto something. Sadly, we currently only have the mean of our 256 gravity-challenged colleagues!

What should we do? Well, it is only logical to look at what we have been discussing in this chapter. We do not need to go out of our way to obtain every possible sample of the unaffected population. We know that for a large enough sample we obtain a normal distribution. We can use this information to test the hypothesis that the gas has an anti-gravity effect and we need to ascertain a significance level for this hypothesis, find the *z*-score, and obtain the probability to make our decision.

If we consider that we have a population with mean *μ* and standard deviation *σ*, and provided that we have a large number of observations for the central limit theorem to apply, we can define a confidence interval as:

$$\begin{array}{r} {\overline{x} \pm (z\text{~critical~value~})\left( \frac{\sigma}{\sqrt{n}} \right).} \end{array}$$ (5.100)

A typical critical value is to consider a 95% confidence interval. In terms of *z*-scores, the probability of randomly selecting a score between −1.96 and +1.96 standard deviations from the mean is around 95%. Let us check this with Python's help:

![](images/comp05_45.jpg)

We can use this information to say that if we have less than a 5% chance of randomly selecting a raw score, we have a statistically significant result. We call this the **level of significance** and is denoted as *α*.

Back to our gravity-defying effect, let us say that the mean of our sampling distribution is 83 kg with a standard deviation 4.3\. The 95% confidence interval will be:

$$\begin{array}{r} {83 \pm (1.96)\left( \frac{4.3}{\sqrt{256}} \right) = (82.47325,83.52675).} \end{array}$$ (5.101)

In other words, plausible values of the mean are between 82.4 and 83.5 kg.

What about our measurement for the affected population? Well, let us take a look: The score we are after is calculated as:

$$\begin{array}{r} {Z = \frac{\overline{X} - \mu}{\frac{\sigma}{n}} = \frac{81.5 - 83}{\frac{4.3}{\sqrt{256}}} = - 5.5813.} \end{array}$$

Let us ask Python to give us the probability *p* of obtaining a sample mean as low or even lower than 81.5 kgs:

![](images/comp05_46.jpg)

This is well below a significance level of *α* = 0.05, or similarly well below the bottom 5% of the unaffected sampling distribution. We can conclude that a sample mean of 81.5 kg is so uncommon in the unaffected Starfleet population that the distribution obtained from our colleagues who encountered this gas is not the same as the benchmark, and hence the hypothesis that the hexafluorine-like gas may indeed have some anti-gravity effects.

The hypothesis that proposes that there are no differences between the characteristics of two populations of interest is called the **null hypothesis** and is usually denoted as *H*[0]. The counterpart of the null hypothesis is called the **alternative hypothesis**. In our example above we can therefore say that we accept or reject the null hypothesis with a level of significance *α* = 0.05. Please note that there is nothing special about the value chosen, but it is a common value to use. In the next chapter we will expand our discussions about hypothesis testing.

The probability *p* mentioned above to help us reject (or not) the null hypothesis is imaginatively called the *p*-value and it tells us how likely it is that our data could have occurred under the null hypothesis. The calculation of a *p*-value depends on the statistical test we are using to check our hypothesis. Sometimes we refer to statistical significance and that is a way to say that the *p*-value for a given statistical test is small enough to reject the null hypothesis. There are some criticisms about the misuse and misinterpretation of *p*-values. The debate is a long one, and part of the problem is the interpretation of the meaning of these values. It is not unusual to think that the *p*-value is the probability of the null hypothesis given the data. Actually it is the probability of the data given the null hypothesis.

The American Statistical Association released a statement[^(13)](#chapter5.xhtml_fn5_13) on the use of statistical significance and *p*-values. The statement addresses six principles around the use of *p*-values:

1.  *p*-values can indicate how incompatible the data are with a specified statistical model.

2.  *p*-values do not measure the probability that the studied hypothesis is true, or the probability that the data were produced by random chance alone.

3.  Scientific conclusions and business or policy decisions should not be based only on whether a *p*-value passes a specific threshold.

4.  Proper inference requires full reporting and transparency

5.  A *p*-value, or statistical significance, does not measure the size of an effect or the importance of a result.

6.  By itself, a *p*-value does not provide a good measure of evidence regarding a model or hypothesis.

We are entering the realm of statistical inference, where we are interested in performing hypothesis tests. The comparison of statistical models is said to be statistically significant if, according to the threshold probability chosen, the observations obtained would be unlikely to occur if the null hypothesis were true. In order to do this, we have a variety of tests and distributions that can be used. In this section we are going to talk about two particular distributions that are commonly used in statistical inference.

### 5.5.1 Student's *t* Distribution

Imagine you are a working at your local brewery in Dublin, Ireland and your employer is highly interested in bringing some quality control to the brewing of your famous stouts. As a connoisseur of beer, you already know that brewing has an element of uncertainty, and you have been tasked with eliminating that uncertainty as much as possible. The ingredients that make your beer do have an inherent variability: From the malted barly you buy to the hops and yeast the brewer has cultivated over the years. Your task involves not only the assessment of these ingredients but also doing so in a cost-effective manner. Instead of wasting a lot of valuable ingredients in tests, you are looking at carrying out experiments with small samples to come to some conclusions.

Unlike the example of the fictitious hexafluorine-like gas, this is an actual historical one. William Sealy Gosset was indeed working at the Guinness brewery in Ireland, and his work led to the effective use of small samples to show that the distribution of the means deviated from the normal distribution. This meant that he could not rely on methods devised under the assumption of normality to draw valid conclusions. He therefore could not use conventional statistical methods based upon a normal distribution to draw his conclusions.

In 1908 Gosset published[^(14)](#chapter5.xhtml_fn5_14) a paper about his work under the pseudonym of Student. In this paper, he shows how having *n* observations, within which lays the mean of the sample population, can be used to determine within what limits the mean of the sampled population lay. He provides values (from 4 to 10) which become the cumulative distribution function of what now we know as the Student's *t*-distribution. The *t*-distribution can be used to describe data that follow a normal-like curve, but with the greatest number of observations close to the mean and fewer data points around the tails. As shown by Gosset, it is useful in cases where we have smaller sample sizes, and where the standard deviation of the data is not known. Instead, the standard deviation is estimated based on the degrees of freedom of the dataset, in other words, the total number of observations minus one.

As you would expect, as the degrees of freedom increase, the *t*-distribution converges to the normal distribution. Anecdotally, this happens to be the case above 30 degrees of freedom, at which point we can use the standard normal distribution *z*.

For a series of independently and identically distributed random variables *X*[1], *X*[2], …, *X*[*n*], let $\overline{X} = \frac{1}{n}{\sum\limits_{i}X_{i}}$ be the sample mean and let $S^{2} = \frac{1}{n - 1}{\sum\limits_{i}{(X_{i} - \overline{X})}^{2}}$ be the sample variance. The random variable $Z = \frac{\overline{X} - \mu}{\sigma/\sqrt{n}}$ has a standard normal distribution, and the variable:

$$\begin{array}{r} {t = \frac{\overline{X} - \mu}{\frac{S}{\sqrt{n}}},} \end{array}$$ (5.102)

has a Student *t*-distribution with *ν* = *n* − 1 degrees of freedom. The value of *S* may not be close to *σ*, particularly for small *n* and this introduces more variability in our model. The *t*-distribution tends to be more spread than the standard normal.

The probability density function of the *t*-distribution is given by:

$$\begin{array}{r} {f(t) = \frac{\Gamma\left( \frac{\nu + 1}{2} \right)}{\sqrt{\nu\pi}\Gamma\left( \frac{\nu}{2} \right)}\left( {1 + \frac{t^{2}}{\nu}} \right)^{- \frac{\nu + 1}{2}},} \end{array}$$ (5.103)

where *ν* = *n* − 1 is the degrees of freedom and *Γ*(⋅) is the gamma function. For a positive integer *n*, the gamma function is related to the factorial:

$$\begin{array}{r} {\Gamma(n) = (n - 1)!.} \end{array}$$ (5.104)

We can also define the gamma function[^(15)](#chapter5.xhtml_fn5_15) for all complex numbers, except non-positive integers:

$$\begin{array}{r} {\Gamma(z) = \int_{0}^{\infty}x^{z - 1}e^{- x}dx.} \end{array}$$ (5.105)

Expressions for the cumulative distribution function can be written in terms of the regularised incomplete beta function[^(16)](#chapter5.xhtml_fn5_16), *I*:

$$\begin{array}{r} {F(t) = \int_{- \infty}^{t}f(u)du = 1 - \frac{1}{2}I_{x(t)}\left( {\frac{\nu}{2},\frac{1}{2}} \right),} \end{array}$$ (5.106)

where *x*(*t*) = *ν*/(*t*² + *ν*). For some values of the degrees of freedom we have some simple forms for the PDF and CDF of the Student's *t*-distribution as shown in [Table 5.2](#chapter5.xhtml_tbl5_2).

[Table 5.2:](#chapter5.xhtml_b5tbl5_2) Special cases of the PDF and CDF for the Student's t-distribution with different degrees of freedom.

| *ν* | PDF | CDF |
| --- | --- | --- |
| *ν* = 1 | $\frac{1}{\pi(1 + t^{2})}$ | $\frac{1}{2} + \frac{1}{\pi}\arctan(t)$ |
| *ν* = 2 | $\frac{1}{2\sqrt{2}\left( {1 + \frac{t^{2}}{2}} \right)^{3/2}}$ | $\frac{1}{2} + \frac{t}{2\sqrt{2}\left( {1 + \frac{t^{2}}{2}} \right)^{2/2}}$ |
| *ν* = 3 | $\frac{2}{\pi\sqrt{3}\left( {1 + \frac{t^{2}}{3}} \right)^{2}}$ | $\frac{1}{2} + \frac{1}{\pi}\left\lbrack {\frac{t}{\sqrt{3}\left( {1 + \frac{t^{2}}{3}} \right)} + \arctan\left( \frac{t}{\sqrt{3}} \right)} \right\rbrack$ |
| *ν* = 4 | $\frac{3}{8\left( {1 + \frac{t^{2}}{4}} \right)^{\frac{5}{2}}}$ | $\frac{1}{2} + \frac{3}{8}\frac{t}{\sqrt{1 + \frac{t^{2}}{4}}}\left\lbrack {1 - \frac{1}{12}\frac{t^{2}}{1 + \frac{t^{2}}{4}}} \right\rbrack.$ |
| *ν* = 5 | $\frac{8}{3\pi\sqrt{5}\left( {1 + \frac{t^{2}}{5}} \right)^{3}}$ | $\frac{1}{2} + \frac{1}{\pi}\left\lbrack {\frac{t}{\sqrt{5}\left( {1 + \frac{t^{2}}{5}} \right)}\left( {1 + \frac{2}{3\left( {1 + \frac{t^{2}}{5}} \right)}} \right) + \arctan\left( \frac{t}{\sqrt{5}} \right)} \right\rbrack$ |
| *ν* = ∞ | $\frac{1}{\sqrt{2\pi}}e^{- t^{2}/2}$ | $\frac{1}{2}\left\lbrack {1 + \text{erf}\left( \frac{t}{\sqrt{2}} \right)} \right\rbrack$ |

As we saw in Equation (5.102) we can define a *t*-score for the *t*-distribution similar to the *z*-score for the standard normal one. It represents the number of standard deviations from the mean and we can use this to define upper and lower bounds for our confidence interval and obtain *p*-values for *t*-tests.

As we mentioned above, the Student *t*-distribution is useful when the standard deviation is not known. If the sample size is large, we can use the confidence interval definition used for the normal distribution shown in Equation (5.100). Otherwise, we need to rely on the sample data to estimate the standard deviation and thus our confidence interval is given by:

$$\begin{array}{r} {\overline{x} \pm (t\text{~critical~value})\left( \frac{S}{\sqrt{n}} \right),} \end{array}$$ (5.107)

where the *t* critical value is defined in terms of *ν*, the degrees of freedom. Remember that if *n* is large, we can use the normal distribution for our estimation. The confidence interval above is suitable only for small *n* provided that the population distribution is approximately normal. If that is not the case, a different estimation method should be considered. In [Figure 5.12](#chapter5.xhtml_fig5_12) we can see a comparison of the probability density of the normal distribution versus Student's *t*-distributions for different values of the degrees of freedom *ν*.

![](images/ch05_fig020.jpg)

[Figure 5.12:](#chapter5.xhtml_b5fig5_12) Probability distributions for the Student's t-distribution for *ν* = 1, 5, 30. For comparison we show the normal distribution as a dashed curve.

For *ν* = 1, the *t*-distribution is much flatter and has flatter tails than the standard Gaussian curve. This is advantageous in the case of smaller sample sizes as it provides a more conservative estimate of the probability density compared to using the normal distribution. As the degrees of freedom increase, we can see that the curves match quite well.

Python lets us calculate the Student's *t*-distribution in much the same way as we have seen for others. The PDF can be calculated with the t.pdf method and we need to provide the degrees of freedom as a required parameter. Note that you are also able to provide a parameter loc to shift the distribution and use the parameter scale to scale it. Otherwise, Python will assume you are requesting a standardised *t*-distribution. Let us calculate the PDF for standard *t*-distribution for the *ν* = 3 case which can be seen in the top left-hand panel of [Figure 5.13](#chapter5.xhtml_fig5_13):

![](images/comp05_47.jpg)![](images/ch05_fig021.jpg)

[Figure 5.13:](#chapter5.xhtml_b5fig5_13) The Student's *t*-distribution for *ν* = 3.

The CDF for the Student's *t*-distribution also requires us to provide the degrees of freedom. The CDF for the case *ν* = 3 can be seen in the top right-hand panel of [Figure 5.13](#chapter5.xhtml_fig5_13):

![](images/comp05_48.jpg)

As before, the PPF can easily be obtained too:

![](images/comp05_49.jpg)

and the result is shown in the bottom left-hand panel of [Figure 5.13](#chapter5.xhtml_fig5_13).

Finally, as we have done with other distributions, we are able to create random variates with the rvs method. In this case we are creating random variates following the Student's *t*-distribution for *ν* = 3. The results are shown in the bottom right-hand panel of [Figure 5.13](#chapter5.xhtml_fig5_13).

![](images/comp05_50.jpg)

### 5.5.2 Chi-squared Distribution

A new replicator has finally been delivered to our ship, the *USS Cerritos*. We, along with Mariner, Rutherford, Boimler and Tendi and 94 other Starfleet colleagues, are trying to decide whether the enchiladas or the tacos are the best choice of Mexican food. In the best democratic style, a vote is required and we have 60 colleagues going for enchiladas, whereas the rest, i.e. 40, are voting for the tacos. The requirement here has been a tally of frequency counts on categorical data, in this case enchiladas and tacos. We can extend our sample to the rest of the ship and the frequency data collected can be used to determine a test for the hypothesis that there is a preference for replicator enchiladas, hmmm!

A way to analyse frequency data is the use of the chi-squared distribution and we can use it to test if the variables are independent. We arrange the data to the expectation that the variables are independent. If the data does not fit the model, the likelihood is that the variables are dependent and thus rejecting the null hypothesis. We start our analysis based on the *z*-score and we obtain our *χ*² statistic simply by squaring *z*:

$$\begin{array}{r} {\chi^{2} = z^{2} = \frac{{(X - \mu)}^{2}}{\sigma^{2}}.} \end{array}$$ (5.108)

As you can see, the values are always positive. In any event, if the categories we are selecting things from are mutually independent, then the sum of individual *χ*² follows a chi-square distribution, i.e. ∑*x*² = *χ*². This means that we can find a chi-square for each of the categories and their sum will also be a chi-square. If that is not the case, the categories are not independent!

The shape of the chi-square distribution depends on the degrees of freedom, which in this case is the number of categories minus one. For our enchiladas and tacos vote, we have *k* = 2 − 1 = 1, in other words one degree of freedom. The probability distribution function of the chi-squared distribution is given by:

$$\begin{array}{l} {f(x) = \left\{ \begin{array}{ll} {\frac{x^{\frac{k}{2} - 1}e^{- \frac{x}{2}}}{2^{\frac{k}{2}}\Gamma\left( \frac{k}{2} \right)},} & {x > 0;} \\ {0,} & {\text{otherwise}\text{.}} \end{array}~ \right.} \end{array}$$ (5.109)

where *k* corresponds to the degrees of freedom and *Γ*(⋅) is the gamma function.

For each chi-squared variable of degree *k*, the mean is actually *k* and its variance is 2*k*. Using the central limit theorem, we can see that as *n* tends to infinity, the chi-square distribution converges to a normal distribution of mean *k* and standard deviation $\sqrt{2k/n}$. In practical terms, for *k* greater than 50 the normal distribution can safely be used. We can see the probability density function of the chi-square distribution for different degrees of freedom in [Figure 5.14](#chapter5.xhtml_fig5_14).

![](images/ch05_fig022.jpg)

[Figure 5.14:](#chapter5.xhtml_b5fig5_14) Probability density function for the chi-square distribution for different degrees of freedom.

When *k* = 1 we expect that, if the categories are indeed independent, most of the results will be close to 0 as we can see in [Figure 5.14](#chapter5.xhtml_fig5_14). As we add more and more degrees of freedom we are effectively adding together independent chi-distributions each with *k* = 1. Although they individually bunch close to 0, when added together the centre of the distribution starts shifting. The more values we add, the more symmetrical the distribution becomes, until we converge to a normal distribution.

The cumulative distribution function is expressed in terms of the gamma function, *Γ*(⋅), we encountered in the previous section, and the lower incomplete gamma function[^(17)](#chapter5.xhtml_fn5_17) *γ*(⋅):

$$\begin{array}{r} {F(x) = \frac{\gamma\left( {\frac{k}{2},\frac{x}{2}} \right)}{\Gamma\left( \frac{k}{2} \right)}.} \end{array}$$ (5.110)

We can obtain values for the PDF with Python with the help of the chi2 implementation in SciPy:

![](images/comp05_51.jpg)

The distribution can be seen in the top left-hand panel of [Figure 5.15](#chapter5.xhtml_fig5_15). You need to provide the degrees of freedom as a parameter. As before the distribution can be shifted with loc and scaled with scale.

![](images/ch05_fig023.jpg)

[Figure 5.15:](#chapter5.xhtml_b5fig5_15) The chi-squared distribution for *k* = 3.

The CDF is calculated in Python as follows:

![](images/comp05_52.jpg)

We can see the shape of the CDF in the top right-hand panel of [Figure 5.15](#chapter5.xhtml_fig5_15). The PPF can be seen in the bottom left-hand panel of [Figure 5.15](#chapter5.xhtml_fig5_15) and obtained as follows:

![](images/comp05_53.jpg)

Finally, we can get random variates following the chi-squared distribution with *k* = 3 with rvs:

![](images/comp05_54.jpg)

A histogram of the values obtained is shown in the bottom right-hand panel of [Figure 5.15](#chapter5.xhtml_fig5_15).

Let us go back to our initial survey of preferred Mexican food. From our data, we have that the probability for enchiladas is *p*[*e*] = 0.6 and the probability for tacos is *p*[*t*] = 0.4. We could explore whether obtaining 72 and 28 is significantly different from the values obtained. There are therefore two *χ*² distributions we need to add up:

$$\begin{array}{r} {\chi^{2} = \frac{{(72 - 60)}^{2}}{60} + \frac{{(28 - 40)}^{2}}{40} = 6.} \end{array}$$ (5.111)

Let us find the critical value for a chi-squared distribution for 95% confidence with *k* = 1. We can use the PPF to find the value:

![](images/comp05_55.jpg)

As the value obtained is larger than the one shown by the chi-distribution we can conclude that there is indeed a strong preference for enchiladas! In this case we may not need to resort to a test, but as the number of categories increases, the chi-square is a good friend to have.

# 6Alluring Arguments and Ugly Facts – Statistical Modelling and Hypothesis Testing

DOI: [10.1201/9781003160359-6](https://doi.org/10.1201/9781003160359-6)

We have come a long way in our journey; with the knowledge we have now, we are in a position to start interrogating our data a bit more. In this chapter we will introduce the idea of statistical modelling as a way to understand and interpret the observations we have gathered. This will let us identify potential relationships between variables and make predictions.

We will first expand on our discussion of hypothesis testing from the previous chapter and look at the difference between one-tailed and two-tailed tests. This will give us the opportunity to talk about testing for normality, i.e. to check if a set of data follow a normal distribution. We will apply hypothesis testing to more specific tests that will help us tease out ugly facts in alluring arguments, and sometimes the other way around too.

## 6.1 Hypothesis Testing

In the previous chapter we talked about the characteristics of various probability distributions and we also looked at how these distributions can help us with determining whether we should accept or reject a hypothesis. We now understand that for us to absolutely determine if a hypothesis is true or false, we need absolute knowledge and hence we will have to examine a full population or populations. This is clearly not possible in many cases. Instead, we use a random sample, and use its properties to see if there is enough evidence to support the hypothesis or not.

Let us recall from [Section 5.5](#chapter5.xhtml_sec5_5) that we have two hypotheses:

*   *H*[0]: the null hypothesis, and

*   *H*[*a*]: the alternative hypothesis.

We may want to test if the alternative hypothesis is likely to be true and hence we have two possible results:

*   we reject the null hypothesis and accept the alternative one as we have enough evidence in favour of *H*[*a*], or

*   we do not reject the null hypothesis because we do not have enough evidence in favour of the alternative.

Note that not rejecting the null hypothesis does not necessarily mean that *H*[0] it is true. It only means that we do not have enough evidence to support *H*[*a*].

Let us consider an example. The toaster manufacturer in Caprica City has issued a technical statement saying that their Model-5 artificially intelligent toasters are really good. However, they mentioned that their defective rate is 5%. We would like to investigate if the true probability, *p*, of a toaster being defective is indeed equal to the value mentioned by the manufacturer, or actually greater than that. Our hypothesis can be formulated as follows:

*   *H*[0]: *p* = 0.05,

*   *H*[*a*]: *p* > 0.05.

We take a sample of 100 Model-5 toasters and perform some quality control tests to determine if the toasters are defective or not. Let us denote the number of defective toasters *X*, and it is our **test statistic**. We will reject the null hypothesis if *X* ≥ 10, with 10 being our **critical value**. The region that provides evidence about the rejection of the null hypothesis is called the **critical region**. Look at [Figure 6.1](#chapter6.xhtml_fig6_1) to give you an idea of what we are dealing with. You may be thinking, why 10? Well, as we said, the value is arbitrary, but not random. Let us take a look.

![](images/ch06_fig024.jpg)

[Figure 6.1:](#chapter6.xhtml_b6fig6_1) A schematic way to think about hypothesis testing.

The result of our quality testing on each Model-5 toaster is effectively a Bernoulli process. As discussed in [Section 5.3.2](#chapter5.xhtml_sec5_3_2), there are only two outcomes for each trial, either the Model-5 toaster is defective or it is not. If the probability of defect is *p* = 0.05, in a sample of 100 toasters we expect to have 100 × 0.05 = 5 defective toasters. If we find 10 defective ones, we have strong evidence to reject the null hypothesis.

Taking measurements is not an exact science, and we need to come to terms with the idea that we may make some errors. If we reject the null hypothesis when the alternative one is actually correct we are good! That is also the case when we do not reject the null hypothesis when it is in fact true. But, what happens when we make an error. We can use [Table 6.1](#chapter6.xhtml_tbl6_1) to think of the possible situations.

[Table 6.1:](#chapter6.xhtml_b6tbl6_1) Types of errors when performing hypothesis testing.

|  | *H*[0] is true | *H*[*a*] is true |
| --- | --- | --- |
| Do not reject *H*[0] | Correct decision | Type II error |
| True Negative | False Negative |
| 1 − *α* | *β* |
| Reject *H*[0] | Type I error | Correct decision |
| False Positive | True Positive |
| *α* | 1 − *β* |

As we can see, we have a Type I error when we have a false positive. In other words, we reject the null hypothesis when in fact it is true. If this was a courtroom case, this is equivalent to convicting a defendant when in fact they are innocent. The probability of committing a Type I error is called the **level of significance**, and we denote it with the letter *α*. The lower the value of *α*, the less likely we are to commit a Type I error. As discussed in the [Section 5.5](#chapter5.xhtml_sec5_5) we generally choose values smaller than 0.05.

We know from [Section 5.3.3](#chapter5.xhtml_sec5_3_3) that repeated Bernoulli trials follow a binomial distribution. We can therefore use the probability mass function (PMF) of the binomial to determine the level of significance for our test, i.e. *α* = *P**r*(*X* ≥ 10) when *p* = 0.05. Let us use Python to do this:

![](images/comp06_1.jpg)

And we can see the significance value calculated:

![](images/comp06_2.jpg)

Let us now turn our attention to Type II errors. These come about when we fail to reject the null hypothesis when in fact the alternative hypothesis is true. This is a false negative and the probability of committing a Type II error is denoted as *β*. If we have a true positive when rejecting *H*[0], the probability is 1 − *β* and this is called the **power** of a test.

In order to compute *β*, we need to look at specific alternative hypotheses. In our example, since we do not know the true value of *p*, all we can do is compute *β* for specific cases, for example *H*[*a*] : *p* = 0.08. In other words, *β* = *P**r*(*X* < 10) when *p* = 0.08:

![](images/comp06_3.jpg)

Note that there is an interplay between *α* and *β*. If we reduce the critical region, we reduce *α* but this will increase *β*. The inverse is also true, we can reduce *β* by increasing the critical region, but then *α* increases. There is a way to reduce both *α* and *β* simultaneously: We need to increase the sample size!

Hang on a minute! Increasing the sample size implies that we can make use of the central limit theorem as discussed in [Section 5.4.4](#chapter5.xhtml_sec5_4_4) and we can approximate our distribution with a Gaussian curve. For our example with a binomial distribution, we have that the mean is *np* and the standard deviation is *n**p*(1 − *p*). We can use this information to obtain our *z*-score:

$$\begin{array}{r} {z = \frac{X - np}{\sqrt{np(1 - p)}}.} \end{array}$$ (6.1)

Let us say that we increase our sample to 550 toasters to test, and our critical value to 45\. We can use Python to calculate *α* with the help of the CDF of the normal distribution for our *z*-score:

![](images/comp06_4.jpg)

With these values, we are very unlikely to commit a Type I error! This is such a common thing that Python has a shortcut for us in the form of the so-called survival function sf=1-cdf:

![](images/comp06_5.jpg)

### 6.1.1 Tales and Tails: One- and Two-Tailed Tests

So, you have a hypothesis? Now what? Well, let us recap a few of the things we mentioned in the previous section. After having identified your null hypothesis *H*[0], and your alternative hypothesis *H*[*a*], you are interested in determining if there is enough evidence to show that the null hypothesis can be rejected.

*   *H*[0] assumes that there is no difference between a parameter and a given value, or that there is no difference between two parameters

*   *H*[*a*] assumes that there is a difference between a parameter and a given value, or that there is a difference between two parameters

*   The critical region is the range of values that indicate that a significant difference is found, and therefore the null hypothesis should be rejected

*   The non-critical region is the range of values that indicates that the difference is probably due to chance, and we should not reject the null hypothesis

*   The critical value separates the critical and non-critical regions

*   The significance level is the maximum probability of committing a Type I error, or in other words getting a false positive i.e *P*(Type I error)|*H*[0] is true) = *α*.

In the previous section, we considered an example where the Model-5 toaster manufacturer in Caprica City claimed that their defective rate was equal to a given value, *θ*[0]. The alternative hypothesis in that example was to assume that the probability was bigger than *θ*[0]. In other words:

*   *H*[0]:  *θ* = *θ*[0]

*   *H*[*a*]:  *θ* > *θ*[0]

In this case the critical region was only on the right-hand side of the distributions. This is why we call tests like these **one-tailed tests**; here we have a right-tailed test. We can see a depiction of this situation in the top panel of [Figure 6.2](#chapter6.xhtml_fig6_2).

![](images/ch06_fig025.jpg)

[Figure 6.2:](#chapter6.xhtml_b6fig6_2) One- v Two-Tail Tests.

We could have formulated a one-tailed test where the tails is located on the left-hand side.

*   *H*[0]:  *θ* = *θ*[0]

*   *H*[*a*]:  *θ* < *θ*[0]

This left-tailed test is depicted in the middle panel of [Figure 6.2](#chapter6.xhtml_fig6_2). Finally, we have the case where we check for differences:

*   *H*[0]:  *θ* = *θ*[0]

*   *H*[*a*]:  *θ* ≠ *θ*[0]

Here, we have a situation where the critical region is on both sides of the distribution and hence we call this a **two-tailed test**. Note that the significance level is split so that the critical region covers *α*/2 on each side.

Let us go back to our Model-5 toaster manufacturer in Caprica City for an example of a two-tailed test. This time the statement is that their toasters have a resistor of 48*Ω*. We take a sample of 100 toasters and look at the resistors obtaining a sample mean of 46.5*Ω*. Let us assume that we have a known population standard deviation of 9.5, following a normal distribution. The steps that we need to complete in hypothesis testing can be summarised as follows:

1.  State the hypotheses and identify the claim. This helps formulate *H*[0] and *H*[*a*].

2.  Find the critical value or values.

3.  Compute the test value.

4.  Decide whether to reject the null hypothesis or not.

5.  Explain the result.

For the first step, we have that our hypothesis is that the manufacturer used a 48*Ω* resistor. Our null hypothesis corresponds to the claim made. If we reject the null hypothesis we are saying that there is enough evidence to reject the claim. When the alternative hypothesis is the claim, rejecting the null hypothesis means that there is enough evidence to support the claim. In our Model-5 toaster case, our hypothesis test is given by:

*   *H*[0]:  *μ* = 48

*   *H*[*a*]:  *μ* ≠ 48

Since we have information about the population standard deviation, we are going to use as our test statistic a *z*-test:

$$\begin{array}{r} {z = \frac{\overline{X} - \mu_{0}}{\frac{\sigma}{\sqrt{n}}}.} \end{array}$$ (6.2)

Let us select a significance level *α* = 0.05. We can then calculate a critical value, *cv*. Since this is a two-tailed test, we need to check that the test statistic given by our *z*-score value is between −*c**v* and *cv*, otherwise we will reject the null hypothesis:

![](images/comp06_6.jpg)

We can now use the information from our data to calculate our test value:

![](images/comp06_7.jpg)

Let us take a look:

![](images/comp06_8.jpg)

Since the test value is between −1.96 and 1.96, we cannot reject the null hypothesis and conclude that the sample data support the claim that the resistors in the Model-5 toasters are 48*Ω* at a 5% significance level. In this example we have made use of a standard normal distribution, however, in many cases a Student's *t*-distribution is used for this type of test.

In the example above we selected the significance value first. We can also employ a *p*-value to test our hypothesis. Remember that a *p*-value is the probability of getting a sample statistic, for example the mean, or a more extreme sample statistic pointing toward the alternative hypothesis when the null hypothesis is considered to be true. In other words, the *p*-value is the lowest level of significance at which the observed value of a test statistic is significant. This means that we are calculating the minimum probability of a Type I error with which the null hypothesis can still be rejected. Let us see what the *p*-value is for our Model-5 toasters:

![](images/comp06_9.jpg)

This *p*-value is such that we would not be able to reject the null hypothesis, as the minimum significance is *p* = 1.8856. In this case the claim from the manufacturers of the Model-5 toasters holds.

Now that we have a better understanding of how hypothesis testing works, we will concentrate on more specific ways in which this general methodology can be applied to make sure that ugly facts are not hidden behind alluring arguments, and vice versa.

## 6.2 Normality Testing

There is no doubt of the importance of the normal or Gaussian distribution. It arises in many situations and applications. Thanks to the central limit theorem many variables will have distributions that approximate the normal. Furthermore, given its mathematical closed form, it is easy to manipulate and consequently it underpins many statistical tests. Many statistical analyses start with some exploratory data analysis as described in [Chapter 4](#chapter4.xhtml), followed by some normality testing. This will let us decide if other tests described in this chapter are suitable to be applied.

The Gaussian distribution can be fully determined by two parameters: The mean and the standard deviation. In terms of shape, we know that it is a symmetrical distribution and the empirical rule indicates the percentage of data observations within a number of standard deviations from the mean. One way to assess the normality of our data is to do it graphically. We shall see how to use Python to create a histogram in [Section 8.7](#chapter8.xhtml_sec8_7) and a box plot in [Section 8.8](#chapter8.xhtml_sec8_8). Let us start with a graphical test call the Q-Q plot and we will then discuss some more formal tests.

### 6.2.1 Q-Q Plot

A Q-Q plot, or quantile-quantile plot, is a graphical way to assess if a dataset resembles a given distribution such as the normal. The idea is to look at the distribution of data in each of the quantiles. In [Section 4.4.2](#chapter4.xhtml_sec4_4_2) we discussed the grouping of observations into quantiles, and in this graphical test we create a scatterplot that shows the quantiles of two sets of data, the dataset in question and that of a theoretical distribution such as the normal.

The idea is that if both sets of quantiles come from the same distribution, the plot will show a straight line. The further the plot is from a straight line, the less likely it is that the two distributions are similar. Note that this is only a visual check and it is recommended to use a more formal test as discussed in the rest of this section.

Let us take a look at some example data containing random samples taken from a normal distribution, and compare them to some that are skewed. The data can be obtained[¹](#chapter6.xhtml_fn6_1) from [https://doi.org/10.6084/m9.figshare.17306285.v1](https://doi.org/10.6084/m9.figshare.17306285.v1) as a comma-separated value file with the name “normal_skewed.csv”. Let us read the data into a pandas dataframe:

![](images/comp06_10.jpg)

We now can call the probplot method from the stats module in SciPy. It lets us generate a Q-Q plot of sample data against the quantiles of a specified theoretical distribution. The default is the normal distribution and in the example below we explicitly say so with dist=’norm’. Note that we request for a plot to be produced with the help of matplotlib. Let us look at the normal example first:

![](images/comp06_11.jpg)

We are directly passing the pandas series to the probplot method and indicate the reference distribution via dist. The result can be seen in the left-hand side of [Figure 6.3](#chapter6.xhtml_fig6_3). The plot shows a reference diagonal line. If the data come from the same distribution, the points should align with this reference. For this example, we can see that the data in question is normally distributed.

![](images/ch06_fig026.jpg)

[Figure 6.3:](#chapter6.xhtml_b6fig6_3) Q-Q plots for a normally distributed dataset, and a skewed dataset.

The more the data points depart from the reference line in the Q-Q plot, the greater the chance the datasets come from different distributions. We can see the Q-Q plot for the skewed dataset by using the corresponding pandas series:

![](images/comp06_12.jpg)

The result is shown in the right-hand side of [Figure 6.3](#chapter6.xhtml_fig6_3). As we can see, the points deviate from the reference line significantly. In this case, we can visually assess that the dataset in question is not normally distributed.

### 6.2.2 Shapiro-Wilk Test

Testing for normality in a visual way as done in the previous section provides us with a quick way to assess our data. However, in many cases this subjective approach requires more robust ways to test our hypothesis. With that in mind, one of the most widely used tests for normality is the one proposed by Samuel Sanford Shapiro and Martin Wilk in 1965[²](#chapter6.xhtml_fn6_2). The Shapiro-Wilk test statistic is called *W* and is given by:

$$\begin{array}{r} {W = \frac{\left( {{\sum\limits_{i}a_{i}}x_{(i)}} \right)^{2}}{\sum\limits_{i}{(x_{i} - \overline{x})}^{2}},} \end{array}$$ (6.3)

where $\overline{x}$ is the sample mean and *x*[(*i*)] is the *i*-th order statistic, in other words the *i*-th smallest number in the sample.

In order to compare to the normal distribution, the test takes samples from a normal distribution and calculates expected values *m*[*i*] of the order statistics of normally distributed samples. We denote *m* = (*m*[*i*], …, *m*[*n*])^(*T*) the vector of these expected values, and *V* the covariance matrix of those normal order statistics. These mathematical objects enable us to calculate the coefficients *a*[*i*] in Equation (6.3):

$$\begin{array}{r} {(a_{i},\ldots,a_{n}) = \frac{m^{T}V^{- 1}}{\left| {V^{- 1}m} \right|}.} \end{array}$$ (6.4)

The test makes the null hypothesis that a random sample is independent and identically distributed (i.i.d) and came from a normal distribution *N*(*μ*, *σ*) for some unknown *μ* and *σ* > 0. If the *p*-value obtained from the test is less than the chosen level of significance *α*, the null hypothesis is rejected, indicating that the data is not normally distributed. In Python we can use the implementation of the test in the statistics module in SciPy. The function is called shapiro and takes an array of sample data. It returns the test statistic and a *p*-value. Let us import the function:

![](images/comp06_13.jpg)

Now that we know how the test considers the null and alternative hypotheses, we can create a function that takes the sample data and returns the result of the test:

![](images/comp06_14.jpg)

Let us take a look at applying the Shapiro-Wilk test to the example data used in the previous section:

![](images/comp06_15.jpg)

For the skewed data we have the following:

![](images/comp06_16.jpg)

### 6.2.3 D’Agostino K-squared Test

We are all familiar with the shape of the Gaussian distribution, and in [Section 5.4.3](#chapter5.xhtml_sec5_4_3) we discussed how the moments of the normal distribution can help us characterise the normality of sample data. We know that a normal distribution has kurtosis equal to *g*[2] = 3, and skewness *g*[1] = 0. Looking at these measures for our sample data can help us formulate a test. This is where the D’Agostino proposal [³](#chapter6.xhtml_fn6_3) comes into play.

Looking at the skewness, *g*[1], and kurtosis, *g*[2], of the sample data is a good start. In fact, if the samples are drawn from a population that is normally distributed, it is possible to write down expressions of the skewness and kurtosis in terms of their mean (*μ*[1]), variance (*μ*[2]), skewness (*γ*[1]) and kurtosis (*γ*[2]). Unfortunately, the convergence of these expressions to the theoretical distribution is slow. This means that we may require a large number of observations. In order to remedy this, D’Agostino's proposal is to use the following transformation:

$$\begin{array}{r} {Z_{1}(g_{1}) = \delta\text{~asinh}\left( \frac{g_{1}}{\alpha\sqrt{\mu_{2}}} \right),} \end{array}$$ (6.5)

where:

$$\begin{aligned} W^{2} & {= \sqrt{2\gamma_{2} + 4} - 1,} \\ \delta & {= {(\ln W)}^{- 1/2},} \\ \alpha^{2} & {= \frac{2}{W^{2} - 1}.} \end{aligned}$$

A further proposal was explored by D’Agostino[⁴](#chapter6.xhtml_fn6_4) to use an omnibus test that combines skewness and kurtosis. For this we define a statistic *D* such that:

$$\begin{array}{r} {D = \frac{{\sum\limits_{i}\left( {i - \frac{1}{2}(n + 1)} \right)}X_{i,n}}{n^{2}S},} \end{array}$$ (6.6)

where *X*[*i*, *n*] are the ordered observations derived from a random sample *X*[1], …, *X*[*n*], and $S^{2} = {\sum{(X_{i} - \overline{X})}^{2}}/n$. An approximate standardised variable with asymptotically mean zero and variance one is:

$$\begin{array}{r} {Y = \left( {D - \frac{1}{2\sqrt{\pi}}} \right)\left( \frac{24\pi n}{12\sqrt{3} - 37 + 2\pi} \right).} \end{array}$$ (6.7)

If a sample is drawn from a non-normal distribution, the expected value of *Y* tends to be different from zero.

This approach and some empirical results[⁵](#chapter6.xhtml_fn6_5) to test for the departure from the normal distribution have been used to implement a statistical test that combines skewness and kurtosis in SciPy. The null hypothesis is that the sample comes from a normal distribution and the implementation in the statistics module in SciPy is called the normaltest. The test is two-sided.

We will again create a function that makes it clearer when we are able to reject the null hypothesis and interpret the result:

![](images/comp06_17.jpg)

Let us take a look at applying the Shapiro-Wilk test to the example data used in the previous section:

![](images/comp06_18.jpg)

For the skewed data we have the following:

![](images/comp06_19.jpg)

### 6.2.4 Kolmogorov-Smirnov Test

Another method for testing for normality is, given a set of random samples *X*[*i*], …, *X*[*n*], we need to check if an empirical distribution, *F*[*n*](*x*), is consistent with a theoretical known distribution *F*(*x*). Note that the theoretical distribution does not need to be a Gaussian and the test can check for other distributions, but we assume that the population mean and standard deviation are known.

Consider the order statistics *y*[*z*] < *y*[2] < ⋯ < *y*[*n*] of the observed random samples, with no tied observations, then the empirical distribution is defined as:

$$\begin{array}{l} {F_{n}(x) = \left\{ \begin{array}{ll} {0,} & {\text{~for~}x \leq y_{1},} \\ {\frac{k}{n},} & {\text{~for~}y_{k} \leq x < y_{k + 1},\quad k = 1,2,\ldots,n - 1,} \\ {1,} & {\text{~for~}x \geq y_{n}.} \end{array}~ \right.} \end{array}$$

We describe our empirical distribution as the fraction of sample values that are equal to, or less than *x*. We are using a step function that jumps by 1/*n* in height at each observation. When we have *n*[*k*] tied observations the jump is *n*[*k*]/*n*.

With this information we can justify creating a test statistic that helps us check whether a cumulative distribution function *F*[*n*](*x*) equals a theoretical distribution function *F*(*x*) such that:

$$\begin{array}{r} {D_{n} = \max_{x}\left\lbrack \left| F_{n}(x) - F(x) \right| \right\rbrack.} \end{array}$$ (6.8)

This is the Kolmogorov-Smirnov test, and the hypothesis testing can be summarised as:

*   *H*[0]: *F*[*n*](*x*) = *F*(*x*), i.e. the distributions are the same,

*   *H*[*a*]: *F*[*n*](*x*) ≠ *F*(*x*), i.e. the distributions are different.

If the *p*-value obtained is lower than the significance level *α*, we reject the null hypothesis and assume that the distribution of our data is not normal. If, on the other hand, the *p*-value is larger than the significance level, we fail to reject the null hypothesis and assume that our data is normally distributed.

The Kolmogorov-Smirnov test[⁶](#chapter6.xhtml_fn6_6) is a non-parametric test. This means that we are not making any assumption about the frequency distribution of the variables. Instead, rely on order statistics. The test relies on the fact that as the sample size *n* tends to infinity, the empirical distribution function, *F*[*n*](*x*), converges with probability 1 and uniformly in *x*, to the theoretical distribution function *F*(*x*). If at any point there is a large difference between the two, we take this as evidence that the distributions are different.

In Python we are able to use the kstest implementation of the Kolmogorov-Smirnov test in the stats module of SciPy. It lets us perform both one- and two-sided tests with the help of the alternative parameter. Notice that the default is the two-sided test, and that is what we will be using here. Let us write a function to test our hypothesis. Remember that we are using the two-sided test:

![](images/comp06_20.jpg)

We can apply this function to check the example normal data we have used in the rest of this section:

![](images/comp06_21.jpg)

For the skewed example data we have that:

![](images/comp06_22.jpg)

## 6.3 Chi-square Test

In [Section 5.5.2](#chapter5.xhtml_sec5_5_2) we introduced the chi-squared distribution as a way to analyse frequency data. Now that we have a better understanding of hypothesis testing, we can see how to use this distribution to look at the comparison of observed frequencies, *O*, with those of an expected pattern, *E*.

### 6.3.1 Goodness of Fit

We can obtain observed frequencies from collected data, and we may have an expectation of what these frequencies should be. As you may imagine, the expected frequencies are those corresponding to situations where the null hypothesis is true. In general, however, we can check if the observed frequencies match any pattern of expected frequencies we are interested in, and hence we call this a “goodness of fit”. In this way, we can decide if the set of observations is a good fit for our expected frequencies.

Let us then consider *k* different categories in our data and our hypotheses are as follows:

*   *H*[0]:

    *   *p*[1] - hypothesised proportion for category 1

    *   *p*[2] - hypothesised proportion for category 2

    *   …

    *   *p*[*k*] - hypothesised proportion for category *k*

*   *H*[*a*]: the null hypothesis is not true

Our test statistics is:

$$\begin{array}{r} {X^{2} = {\sum\frac{{(O - E)}^{2}}{E}}.} \end{array}$$ (6.9)

with degrees of freedom *ν* = *k* − 1. In the example used in [Section 5.5.2](#chapter5.xhtml_sec5_5_2) we have that our colleagues in *USS Cerritos* are testing the new replicator and there is a vote for the chosen Mexican food for the evening meal, with 60 colleagues going for enchiladas, and 40 voting for tacos.

If we expected the proportions to be equally distributed, are the observed frequencies a good fit for our expected pattern? Well, let us take a look with Python's help. We can use the chisquare implementation in SciPy providing an array for the observed frequencies, and one for the expected ones:

![](images/comp06_23.jpg)

We can now pass these arrays to our chisquare function:

![](images/comp06_24.jpg)

With *p* < 0.05 there is a significant difference between the observed and expected frequencies and therefore the enchiladas and tacos are not equally preferred. Enchiladas for dinner it is!

### 6.3.2 Independence

We mentioned in [Section 5.5.2](#chapter5.xhtml_sec5_5_2) that independence can be inferred from the chi-squared distribution and our hypotheses are:

*   *H*[0]: Two variables are independent,

*   *H*[*a*]: Two variables are not independent.

Our test statistic is the same as before, given by Equation (6.9).

In this case, it is convenient to organise the frequency table in a contingency table with *r* rows and *c* columns with the intersection of a row and a column called a cell. We can calculate the expected values for our table as:

$$\begin{array}{r} {\text{Expected~value~of~a~cell} = \frac{\text{row~total} \times \text{column~total}}{\text{overall~total}}} \end{array}$$ (6.10)

Suppose that we want to know whether or not the rank of a Starfleet officer is associated with their preference for a particular Mexican dish created by the new replicator delivered to the *USS Cerritos*. [Table 6.2](#chapter6.xhtml_tbl6_2) has the result of a simple random sample of 512 officers and their choice for Mexican food for dinner.

[Table 6.2:](#chapter6.xhtml_b6tbl6_2) Results from a random sample of 512 Starfleet officers about their preference for Mexican food and their rank.

|  | Tacos | Enchiladas | Chilaquiles | Total |
| --- | --- | --- | --- | --- |
| Senior Officers | 125 | 93 | 38 | 256 |
| Junior Officers | 112 | 98 | 46 | 256 |
| Total | 237 | 191 | 84 | 512 |

In Python we can use the chi2_contingency function in SciPy stats where we provide as an input an array in the form of a contingency table with the frequencies in each category.

![](images/comp06_25.jpg)

The result of the function comprises 4 objects:

*   the test statistic,

*   the *p*-value,

*   the degrees of freedom, and

*   an array with the expected frequencies.

Let us create a function that helps us interpret the results:

![](images/comp06_26.jpg)

We can now apply our function to the contingency table above:

![](images/comp06_27.jpg)

As we can see, with a *p* > 0.05 we fail to reject the null hypothesis and we conclude that we do not have sufficient evidence to say that there is an association between the rank of the officers and their preference for Mexican food. After all, who can resist the flavours of such fascinating cuisine.

## 6.4 Linear Correlation and Regression

Tall Vulkan parents seem to have tall Vulkan children, and shorter Vulkan parents, have shorter Vulkan children. There seems to be a relationship there, but every so often we find that some tall Vulkan parents have shorter kids and vice versa. We are interested to know if, despite the counter examples, there is a relationship. In other words, we would like to see whether the height of a Vulkan parent correlates to the height of their children.

We do not need to travel the galaxy to encounter a question like this; as a matter of fact Francis Galton asked that question about human parents and children and in the process he gave us the term *regression[⁷](#chapter6.xhtml_fn6_7)*. If we are able to determine that there is a correlation between two variables, then we shall be able to create a regression model. In particular, if the relationship is linear we have a linear regression model. Our first task is therefore the quantification of the correlation. We can then take a look at performing a regression analysis.

### 6.4.1 Pearson Correlation

One way to start looking at the relationship between two random variables is to calculate the covariance. This will let us see if the change in one of the variables is proportional to the change in the other one. For observations *x*[1], *x*[2], …, *x*[*n*] and *y*[1], *y*[2], …, *y*[*n*] their covariance is given by:

$$\begin{aligned} {Cov(x,y)} & {= \frac{1}{n}{\sum\limits_{i = 1}^{n}{(x_{i} - \overline{x})}}(y_{i} - \overline{y})} \\ & {= \frac{1}{n}\left( {{\sum\limits_{i = 1}^{n}x_{i}}y_{i} - n\overline{x}\overline{y}} \right).} \end{aligned}$$ (6.11)

If the covariance is positive the two variables move in the same direction, if it is negative they move in opposite direction, and if it is 0 there is no relation between them.

Let us assume further that the data that we need to analyse follows a normal distribution. In that case, we know that we can standardise our values by subtracting the mean, and dividing by the standard deviation. We have therefore the following expression:

$$\begin{aligned} \rho & {= \frac{1}{n}{\sum\limits_{i}\left( \frac{x_{i} - \overline{x}}{\sigma_{x}} \right)}\left( \frac{y_{i} - \overline{y}}{\sigma_{y}} \right)} \\ & {= \frac{Cov(x,y)}{\sigma_{x}\sigma_{y}}} \end{aligned}$$ (6.12)

This is known as the Pearson correlation coefficient. If we express the Pearson correlation coefficient in terms of vectors $\mathbf{a} = (x_{1} - \overline{x},x_{2} - \overline{x},\ldots,x_{n} - \overline{x})$ and $\mathbf{b} = (y_{1} - \overline{y},y_{2} - \overline{y},\ldots,y_{n} - \overline{y})$ we can write it as:

$$\begin{array}{r} {\rho = \frac{\mathbf{a} \cdot \mathbf{b}}{\left| \mathbf{a} \middle| \middle| \mathbf{b} \right|},} \end{array}$$ (6.13)

and since **a** ⋅ **b** = |**a**||**b**|cos *θ* we can see that the Pearson coefficient is bounded between −1 and 1, the former value indicating perfect negative correlation and the latter perfect positive correlation.

We may want to look at testing the significance of the coefficient calculated and make the following hypotheses:

*   *H*[0]: The correlation between the variables is zero, i.e. *ρ* = 0

*   *H*[*a*]: The correlation between the variables is not zero, i.e. *ρ* ≠ 1

Under the null hypothesis, the sample correlation is approximately normally distributed with standard error[⁸](#chapter6.xhtml_fn6_8) $\sqrt{(1 - \rho^{2})/(n - 2)}$ and the *t*-statistic is therefore:

$$\begin{array}{r} {t = \rho\frac{\sqrt{n - 2}}{\sqrt{1 - \rho^{2}}}.} \end{array}$$ (6.14)

The *p*-value is calculated as the corresponding two-tailed *p*-value for the *t*-distribution with *n* − 2 degrees of freedom.

It is time to look at some data and bring the ideas above to life. Let us use the cities data we looked at in [Chapter 3](#chapter3.xhtml). Remember that dataset is available at[⁹](#chapter6.xhtml_fn6_9) [https://doi.org/10.6084/m9.figshare.14657391.v1](https://doi.org/10.6084/m9.figshare.14657391.v1) as a comma-separated value file with the name “GLA_World_Cities_2016.csv”. As before we read it into pandas for convenience:

![](images/comp06_28.jpg)

We will assume here that the data is cleaned up as before. We will create a copy of the dataframe to ensure we do not destroy the dataset. We drop the missing values as the Pearson coefficient implementation in SciPy does not work with them:

![](images/comp06_29.jpg)

Let us now calculate the Pearson correlation coefficient with pearsonr from scipy.stats for the population of the cities and their radius:

![](images/comp06_30.jpg)

The first number is the correlation coefficient and therefore we have that *ρ* = 0.7913. The second number given by Python is the *p*-value. For a 95% confidence, in the example above we can reject the null hypothesis as the value obtained is lower than 0.05 and say that the correlation coefficient we have calculated is statistically significant.

Let us check that we can obtain the *p*-value above. We have that *n* = 16 and *ρ* = 0.7913. We can therefore calculate our test statistic as:

![](images/comp06_31.jpg)

Let us see the result:

![](images/comp06_32.jpg)

The one-tailed *p*-value can be obtained from the cumulative distribution function (CDF) of the *t*-distribution with *n* − 2 degrees of freedom. Since, we require the two-tailed value, we simply multiply by 2:

![](images/comp06_33.jpg)

This is effectively the same value reported by the pearsonr implementation. An alternative method to obtain the one-tailed *p*-value is to use the survival function, defined as 1-cdf:

![](images/comp06_34.jpg)

Pandas is able to calculate the correlation coefficients too. Furthermore, we are able to obtain a correlation matrix between the columns provided, and we do not need to worry about missing values. Let us calculate the correlation coefficient of the population, radius of the city and the people per dwelling in the original gla_cities dataframe. All we need to do is use the corr method:

![](images/comp06_35.jpg)

Remember that the correlation coefficient is a measure of the existence of a linear relationship. It is possible that there is a non-linear relationship between variables, in which case the correlation coefficient is not a good measure. Another important thing to mention is that although correlation may be present, it does not necessarily imply that there is a causal relationship between the variables.

### 6.4.2 Linear Regression

Now that we have a way to quantify the correlation we may want to take a look at building a model to describe the relationship. We mentioned that if the relationship is linear we can build a linear regression model. Let us take a look at doing exactly that.

Our model needs to capture the relationship between the dependent variable **y** and the independent variables **x**[*i*]. Since the relationship is assumed to be linear our model can be written as:

$$\begin{array}{r} {\mathbf{\mathbf{y}} = \mathbf{\mathbf{\beta}X} + \mathbf{\mathbf{\varepsilon}},} \end{array}$$ (6.15)

where **β** = (*β*[0], …, *β*[*i*])^(*T*) are the regression coefficients and we aim to find their value; **ε** are the residuals which are random deviations and are assumed to be independent and identically normally distributed.

One way to find the regression coefficients is to minimise the sum of squared residuals[^(10)](#chapter6.xhtml_fn6_10):

$$\begin{aligned} {SSR} & {= \mathbf{\mathbf{\varepsilon}}^{2},} \end{aligned}$$ (6.16)

$$\begin{aligned} & {= \left| {\mathbf{\mathbf{Y}} - \mathbf{\mathbf{X}\beta}} \right|^{2},} \\ & {= \left( {\mathbf{\mathbf{Y}} - \mathbf{\mathbf{X}\beta}} \right)^{T}\left( {\mathbf{\mathbf{Y}} - \mathbf{\mathbf{X}\beta}} \right),} \\ & {= \mathbf{\mathbf{Y}}^{T}\mathbf{\mathbf{Y}} - \mathbf{\mathbf{\beta}}^{T}\mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{Y}} - \mathbf{\mathbf{Y}}^{T}\mathbf{\mathbf{X}\beta} + \mathbf{\mathbf{\beta}}^{T}\mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{X}\beta}.} \end{aligned}$$ (6.17)

Since we require the minimum of the *SSR* quantity above, we take its derivative with respect to each of the *β*[*i*] parameters and equal the result to zero. This leads us to the following expression:

$$\begin{array}{r} {\frac{\partial(SSR)}{\partial\beta_{i}} = - \mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{Y}} + \left( {\mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{X}}} \right)\mathbf{\mathbf{\beta}} = 0.} \end{array}$$ (6.18)

The regression coefficients are therefore given by:

$$\begin{array}{r} {\mathbf{\mathbf{\beta}} = \left( {\mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{X}}} \right)^{- 1}\mathbf{\mathbf{X}}^{T}\mathbf{\mathbf{Y}}.} \end{array}$$ (6.19)

We refer to Equation (6.19) as the normal equation associated with the regression model, and this method is known as Ordinary Least Squares or OLS for short.

To calculate the coefficients in Python we are able to use the Statsmodels package that has an implementation for OLS. Let us start by importing the module:

![](images/comp06_36.jpg)

We will be using the formula notation that uses a tilde (~) to show the dependency among variables. In this case we want to show the relationship between the city population and the radius of the city. Before we do that let us rename the city radius variable so that we can use the formula:

![](images/comp06_37.jpg)

We are now able to fit our regression model:

![](images/comp06_38.jpg)

Let us look at the parameters we have obtained:

![](images/comp06_39.jpg)

This indicates that the intercept of the model is *β*[0] = −1.797364 × 10⁶ and the slope of the line is *β*[1] = 4.762102 × 105. The results object has further information for us and you can look at a summary with the following command:

![](images/comp06_40.jpg)

We will select some of the entries in the summary report and explain what they mean:

![](images/comp06_41.jpg)

First we can see that the model is using the Population data as the dependent variable and that the model is the ordinary least squares we have discussed above. We have a total of *n* = 16 observations and we are using *k* = 1 predictive variable, denoted as Df Model. The Df residuals is the number of degrees of freedom in our model, calculated as *n* − *k* − 1.

R-squared is known as the coefficient of determination and is related to the Pearson correlation coefficient so that *ρ*² = *R*². This is perhaps the most important measure in the summary. In our case we have an *R*² = 0.626 indicating that around 62% of the total variance is explained with our simple model. However, we need to be careful when only looking at *R*². This is because it is known that when adding more explanatory variables to our regression model, this measure will be equal or higher. This may give the impression that the model is getting more accurate with more variables, but that may not be true.

In order to mitigate this risk, the adjusted *R*² introduces a penalty as extra variables are included in the model:

$$\begin{array}{r} {R_{Adj}^{2} = 1 - \frac{(1 - R^{2})(n - 1)}{n - k - 1}.} \end{array}$$ (6.20)

We are also interested in knowing if the global result of the regression is significant or not. One way to do that is to test the null hypothesis that **all** of the regression coefficients are equal to zero. If so, this would mean that the model has no predictive capabilities. This can be done with the help of an F test which compares our linear model to a model where only the intercept is present. This lets us decide if our coefficients are such that they make our model useful. The OLS results provide some information about the F test:

![](images/comp06_42.jpg)

In this case the *p*-value is 0.000260\. For a value of *α* = 0.05 we can reject the null hypothesis. We also get a measure of the log-likelihood, ln (*L*), which is a way to measure the goodness-of-fit for a model. In general, the higher this value the better the model fits the data provided. It ranges from minus infinity to infinity though, and on its own the measure is not very useful. Instead you can use the value of the log-likelihood for a model and compare it to others. Other ways to compare and select models is via the comparison of the Akaike and Bayesian Information Criteria, AIC and BIC:

$$\begin{aligned} {AIC} & {= 2k_{p} - 2\ln(L),} \end{aligned}$$ (6.21)

$$\begin{aligned} {BIC} & {= k_{p}\ln(n) - 2ln(L).} \end{aligned}$$ (6.22)

where *k*[*p*] is the number of estimated parameters.

The summary of model also has a breakdown of the variables that have been included, and it helps us determine whether the components we have chosen have an impact in the predictability of the model. In [Table 6.3](#chapter6.xhtml_tbl6_3) we present the results of the individual components in our model. We can see the coefficients for the Intercept and City_Radius in the column called “coef”.

[Table 6.3:](#chapter6.xhtml_b6tbl6_3) Results from the regression analysis performed on the brain and body dataset.

|  | coef | std err | t | P¿—t— | [0.025      0.975 ] |
| --- | --- | --- | --- | --- | --- |
| Intercept | −1.797 × 10⁶ | 1.24 × 10⁶ | −1.453 | 0.168 | 4.45 × 10⁶  8.56 × 10⁵ |
| City_Radius | 4.762 × 10⁵ | 9.83 × 10⁴ | 4.844 | 0.000 | 2.65 × 10⁵ 6.87 × 10⁵ |

The standard deviation of the coefficients is shown in the “std err” column. The column “t” has the *t*-statistic helping us determine if our estimate is statistically significant. This is where the column “ P¿—t—” comes in: It shows the *p*-value for the estimate, and for a given significance value we can use this to reject (or not) the null hypothesis that the coefficient is equal to zero. Finally, the “[0.025” and “0.975]” columns give us the upper and lower values for our 95% confidence interval.

There are a few other measures that are presented at the end of the summary:

![](images/comp06_43.jpg)

The omnibus measure describes a test of normality for the distribution of the residuals based on a chi-squared test using skewness and kurtosis, which are also shown in the summary. The *p*-value for the omnibus test is shown as Prob(omnibus). Another measure of normality is given by the Jarque-Bera measurement and its *p*-value is given by Prob(JB).

One of the main assumptions in regression modelling is that there is no correlation between consecutive residuals, this is called autocorrelation of the residuals and the Durbin-Watson measurement is used to detect autocorrelation in the residuals of our model. The null hypothesis is that there is no correlation among residuals, and the test is calculated as follows:

$$\begin{array}{r} {d = \frac{\sum\limits_{t = 2}^{T}\left( {\varepsilon_{t} - \varepsilon_{t - 1}} \right)^{2}}{\sum\limits_{t = 1}^{T}\varepsilon_{t}^{2}},} \end{array}$$ (6.23)

where *T* is the total number of observations and *ε*[*t*] is the *t*-th residual from the regression model. The statistic above ranges between 0 and 4, and we can interpret the results as follows:

*   *d* = 2 indicates no autocorrelation

*   *d* < 2 indicates positive autocorrelation

*   *d* > 2 indicates negative autocorrelation

Finally, another important assumption in linear regression modelling is the fact that no multicollinearity should be present. This refers to a situation where there is perfect or exact relationship between the regression exploratory variables. One way to measure for this is the use of the condition number. For an object *x*, the condition number is defined[^(11)](#chapter6.xhtml_fn6_11) as the norm of *x* times the norm of the inverse of *x*. For a matrix, the condition number tells us whether inverting the matrix is numerically unstable with finite-precision numbers. If the condition number is above 30, the regression may have severe multicollinearity.

### 6.4.3 Spearman Correlation

We have decided to get schwifty and join the famous planetary Cromulon musical competition. Our song is a blast, and we think that we will win. However, there is a question hanging in the air: Are the scores of two of the head judges related? Since the scores provided are ordinal values between 0 and 10, it is not possible to use the Pearson correlation we described in the [Section 6.4.1](#chapter6.xhtml_sec6_4_1). Instead, we need to use the ranks that the ordinal values provide.

It is possible to find a correlation coefficient using the ranks of the data, and it is commonly known as the Spearman correlation coefficient, *r*[*s*]. To calculate it, we need to rank the scores from lowest to highest and we simply calculate a Pearson correlation on the ranks rather than on the values. Note that since the ranks do not come from a normal distribution, we cannot use our standard normal, or for that matter, any other parametric distributions. Instead, we call this type of test non-parametric.

Similar to the Pearson correlation, the Spearman one varies between −1 and 1, with 0 indicating no correlation. In this way the hypothesis testing can be expressed as follows:

*   *H*[0]: The correlation between the variables is zero, i.e. *r* = 0

*   *H*[*a*]: The correlation between the variables is not zero i.e. *r* ≠ 0

For two variables that need to be checked for correlation, when using ranks they will have the same standard deviation *σ*[*x*] = *σ*[*y*] = *σ* and so we can write the Spearman correlation as:

$$\begin{array}{r} {r = \frac{Cov(R(x),R(y))}{\sigma^{2}},} \end{array}$$ (6.24)

where *R*(⋅) denotes the rank. If there are no values that can be assigned the same rank, we say that there are no ties in our data. We can simplify our expression by noting that

$$\begin{array}{r} {Cov(R(x),R(y)) = \sigma^{2} - \frac{1}{2}{\sum d^{2}},} \end{array}$$ (6.25)

where *d* is the difference between a subject's ranks on the two variables in question. This may be easier to see with an example. Let us go back to our planetary musical competition. For Singer X, Judge 1 has given a mark that corresponds to rank 7, whereas the mark from Judge 2 corresponds to rank 4\. The difference *d* for Singer X is *d* = 7 − 2 = 5.

When using ranks, we have that the standard deviation is related to the number of observations *n* as *σ*² = (*n*³ − *n*)/12. Substituting this expression in Equation (6.25), for the case of no ties, the Spearman correlation can be written as:

$$\begin{array}{r} {r = 1 - \frac{6}{n^{3} - n}{\sum d^{2}}.} \end{array}$$ (6.26)

Let us consider the results of the Cromulon competition considering two judges as shown in [Table 6.4](#chapter6.xhtml_tbl6_4). If we were to calculate the Spearman correlation manually, we would have to order the scores for each judge separately and assign them a rank. This will let us calculate *d*. If there are no ties we can use the Equation (6.26), otherwise we need to calculate the covariances.

[Table 6.4:](#chapter6.xhtml_b6tbl6_4) Results of the planetary Cromulon musical competition.

| Singer | A | B | C | D | E | F | G | H | I | J |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Judge 1 | 2 | 10 | 7 | 8 | 5 | 7 | 5 | 8 | 6 | 4 |
| Judge 2 | 4 | 9 | 8 | 8 | 2 | 9 | 4 | 7 | 6 | 3 |

Instead, we are going to rely on Python and use the implementation of the Spearman correlation coefficient in SciPy called spearmanr. As with the Pearson correlation, the implementation will return the value of the coefficient and the *p*-value to help us test our hypothesis.

Let us first create a pandas dataframe with the date from [Table 6.4](#chapter6.xhtml_tbl6_4):

![](images/comp06_44.jpg)

We can now simply pass the values to the spearmanr function:

![](images/comp06_45.jpg)

We can see that the Spearman rank correlation is *r*(*n* − 2 = 8) = 0.8148 with a *p*-value smaller than 0.05\. Given this information, for a 95% confidence level, we reject the null hypothesis and say that the values in the data are monotonically correlated.

## 6.5 Hypothesis Testing with One Sample

We have a pretty good idea about how hypothesis testing works, and in [Section 6.1](#chapter6.xhtml_sec6_1) we have covered a lot of the things we need to consider when formulating a hypothesis and testing it statistically. A good example for using hypothesis testing is when we want to check if the estimated parameter from a population is significantly different from a hypothesised population value. We call this type of test a one-sample test.

This is similar to the treatment we addressed in [Section 6.1](#chapter6.xhtml_sec6_1) where we were using the standard normal *z*-distribution. For datasets where we know the population variance, or the sample size, *n*, is big we can use the *z*-distribution, but in cases where the sample size is smaller, we are better off using the *t*-distribution for our test.

### 6.5.1 One-Sample *t*-test for the Population Mean

A typical case for the use of sample testing is to check the mean value of a normally distributed dataset against a reference value. Our test statistic is the Student *t*-distribution we encountered in [Section 5.5.1](#chapter5.xhtml_sec5_5_1) given by the following expression:

$$\begin{array}{r} {t = \frac{\overline{X} - \mu}{\frac{s}{\sqrt{n}}},} \end{array}$$ (6.27)

with *ν* = *n* − 1 degrees of freedom.

Our null hypothesis is that the mean is equal to a hypothesised value *μ*[0], i.e. *H*[0]: *μ* = *μ*[0]. Our alternative hypothesis may be any of the following:

*   *H*[*a*]:  *μ* > *μ*[0],

*   *H*[*a*]:  *μ* < *μ*[0],

*   *H*[*a*]:  *μ* ≠ *μ*[0].

In the first two cases we have a one-tailed test, and in the last one, a two-tailed test.

Let us revisit our test for the Model-5 toaster: The Caprica City manufacturer is still claiming that their toasters have a resistor of 48*Ω*. This time we have a set of 12 measurements for the resistor:

$$\begin{array}{l} \begin{array}{lll} {\lbrack\, 54.79,} & {59.62,} & {57.33,} \\ {48.57,} & {51.14,} & {25.78,} \\ {53.50,} & {50.75,} & {43.34,} \\ {45.81,} & {43.88,} & {60.47\,\rbrack} \end{array} \end{array}$$

Our null hypothesis is *H*[0]: *μ* = 48*Ω*, the alternative hypothesis is *H*[*a*]: *μ* ≠ 48. We can calculate the mean and standard deviation of the sample with Python as follows:

![](images/comp06_46.jpg)

Let us take a look at the values:

![](images/comp06_47.jpg)

Our test statistic is therefore given by:

$$\begin{array}{r} {t = \frac{49.58 - 48}{\frac{9.43}{\sqrt{12}}} = 0.58081.} \end{array}$$ (6.28)

In Python we can calculate the statistic in one go, together with the corresponding *p*-value with the help of the test_1samp function is the stats module of SciPy:

![](images/comp06_48.jpg)

We have used the survival function for the *t*-distribution in the calculation above. We are multiplying the result by 2 as this is a two-sided test.

This is such a common process that there is a function in the stats module of SciPy to calculate the test statistic and its *p*-value. All we need to do is to call the test_1samp function, which takes an array of data and a popmean parameter for the expected value in the null hypothesis.

![](images/comp06_49.jpg)

We can also ask if we are doing a one- or two-sided test with the help of the alternative parameter which takes values ’two-sided’, ’less’ or ’greater’. In our case we have that:

![](images/comp06_50.jpg)

The values obtained are the same as the ones we calculated above using the Student's t-distribution directly. Let us take a look at the results we have obtained: For a significance level of *α* = 0.05, given the *p*-value obtained, we are not able to reject the null hypothesis. We can therefore conclude that there is no evidence in the data we have that the mean resistance for the resistor in the Model-5 toaster is different from 48*Ω*.

We can build the following function to help us with the interpretation of the results for other *t*-tests:

![](images/comp06_51.jpg)

We can use this function to solve our problem:

![](images/comp06_52.jpg)

### 6.5.2 One-Sample *z*-test for Proportions

We have seen how we can use a one-sample test for the mean of a population. Another useful thing for which we can use the test is the proportion of successes in a single population to a known or hypothesised proportion *p*[0]. Let us motivate the discussion with an example: We have been assessing Dr Gaius Baltar's Cylon detector techniques and he claims that the proportion of Cylons in any one ship of the convoy is 40%. We select a simple random sample of the crew and people aboard the Battlestar Galactica and test whether they are Cylon or not. The proportion in the sample population surely will be different from Dr Baltar's claim. The question is whether the difference is statistically significant or not.

Our null hypothesis is that the population proportion is the same as the hypothesised value *p*[0], i.e. *H*[0]: *p* = *p*[0]. The alternative hypothesis can be any of the following:

*   *H*[*a*]:  *p* > *p*[0],

*   *H*[*a*]:  *p* < *p*[0],

*   *H*[*a*]:  *p* ≠ *p*[0].

As before, the first two cases refer to one-tailed tests, and the third one is a two-tailed one.

Our test statistic is given by:

$$\begin{array}{r} {z = \frac{\overline{p} - p_{0}}{\sqrt{\frac{p_{0}(1 - p_{0})}{n}}},} \end{array}$$ (6.29)

where $\overline{p}$ is the estimated proportion and *n* is the sample size. Going back to our Cylon detection example, after taking a look at our data, we find that the observed sample proportion is 36 in a sample of size *n* = 100. We can use the same logic for the testing done in [Section 6.1.1](#chapter6.xhtml_sec6_1_1). Instead we are going to look at the proportions_ztest function in the Statsmodels module for Python. The function takes the following parameters:

*   count – The number of successes in the number of trials or observations

*   nobs – The number of trials or observations, with the same length as count

*   value – The value used for the null hypothesis

*   alternative – Whether we require a two-sided or one-sided test. Options are ’two-sided’, ’smaller’ or ’larger’

Let us take a look at our test:

![](images/comp06_53.jpg)

We can see that our test statistic is 0.816 and the corresponding *p*-value is 0.4142\. Since this value is not lower than *α* = 0.05, we are not able to reject the null hypothesis. In other words, we do not have enough evidence to say that the proportion of Cylons is different from 40%. We will find you out Baltar!

Let us look at a second example. In this case we have received a report that 75% of Starfleet Academy applicants in general indicated that they have learnt Python in the past year. The recruiting officer wants to assess whether applicants from Vulkan have also learned Python in the same proportion. A sample of 256 Vulkan applicants are surveyed, and the results indicate that 131 of them have knowledge of Python. Is there a significant difference in the Vulkan applicants compared to the overall population? Well, let us take a look:

![](images/comp06_54.jpg)

We can use the *z*-score to assess our null hypothesis, or we can use the proportions_ztest. In this case let us create a function to help us with the interpretation:

![](images/comp06_55.jpg)

Let us take a look using the values calculated above:

![](images/comp06_56.jpg)

At a 95% confidence level we reject the null hypothesis as the *p*-value obtained is lower than 0.05. We can conclude that there is a statistically significant difference in the proportion of Vulkan applicants to Starfleet Academy that learn Python compared to the proportion in the overall population of applicants.

### 6.5.3 Wilcoxon Signed Rank with One-Sample

Up until now our discussion has assumed that the data we have is normally distributed and we have therefore used parametric methods for our one-sample tests. If instead we have data that is not normally distributed, we make use of non-parametric methods and the equivalent of the *t*-test discussed in [Section 6.5.1](#chapter6.xhtml_sec6_5_1) is the one-sample Wilcoxon test.

First proposed by Frank Wilcoxon[^(12)](#chapter6.xhtml_fn6_12) in 1945, the test does not assume that the samples are normally distributed and is typically is used to test if the samples come from a symmetric population with a specified median, *m*[0]. The test is sometimes referred to as the Wilcoxon *t*-test.

The null hypothesis is therefore that the median is the same as the hypothesised value *m*[0], i.e. *H*[0]: *m* = *m*[0]. The alternative hypothesis can be any of the following:

*   *H*[*a*]:  *m* > *m*[0],

*   *H*[*a*]:  *m* < *m*[0],

*   *H*[*a*]:  *m* ≠ *m*[0].

Consider a set of *X*[*i*] samples for our test. We calculate |*X*[*i*] − *m*[0]| and determine the rank *R*[*i*] for each observation in ascending order according to their magnitude. The Wilcoxon signed-rank test statistic is calculated as follows:

$$\begin{array}{r} {W = {\sum\limits_{i = 1}^{n}\psi_{i}}R_{i},} \end{array}$$ (6.30)

where,

$$\begin{array}{l} {\psi_{1} = \left\{ \begin{array}{ll} 1 & {\text{if~}\left| X_{i} - m_{0} \middle| > 0, \right.} \\ & \\ 0 & {\text{if~}\left| X_{i} - m_{0} \middle| < 0\. \right.} \end{array}~ \right.} \end{array}$$ (6.31)

Let us stop for a moment to consider the distribution of the sum of a set of numbers *U*[*i*] such that $U = {\sum\limits_{i}U_{i}}$; each number has an equal chance of being included in the sum or not and thus $P(U_{i} = i) = P(U_{i} = 0) = \frac{1}{2}$. Our test statistic *W* has the same distribution as *U*. For a large number of samples, *n*, we have that the expected value is given by:

$$\begin{array}{r} {E(W) = E(U) = {\sum\limits_{i = 1}^{n}E}(U_{i}).} \end{array}$$

With the information above we can calculate the expected value as follows:

$$\begin{aligned} {E\lbrack W\rbrack} & {= {\sum\limits_{i = 1}\left\lbrack {0\left( \frac{1}{2} \right) + i\left( \frac{1}{2} \right)} \right\rbrack},} \\ & {= \frac{1}{2}{\sum\limits_{i = 1}^{n}i} = \frac{1}{2}\frac{n(n + 1)}{2},} \\ & {= \frac{n(n + 1)}{4}.} \end{aligned}$$ (6.32)

Note that $Var(W) = Var(U) = {\sum\limits_{i}V}ar(U_{i})$; this is because the *U*[*i*] are independent from each other under the null hypothesis. The variance can be calculated as follows:

$$\begin{aligned} {Var(U_{i})} & {= E(U_{i}^{2}) - E{(U_{i})}^{2},} \\ & {= \left\lbrack {0^{2}\left( \frac{1}{2} \right) + i^{2}\left( \frac{1}{2} \right)} \right\rbrack - \left( \frac{i}{2} \right)^{2},} \\ & {= \frac{i^{2}}{2} - \frac{i^{2}}{4} = \frac{i^{2}}{4}.} \end{aligned}$$ (6.33)

We have therefore that:

$$\begin{aligned} {Var(W)} & {= {\sum\limits_{i = 1}^{n}V}ar(U_{i}) = \frac{1}{4}{\sum\limits_{i = 1}^{n}i^{2}},} \\ & {= \frac{1}{4}\frac{n(n + 1)(2n + 1)}{6}.} \end{aligned}$$ (6.34)

We can use this information to create our test statistic:

$$\begin{array}{r} {W' = \frac{W - E(W)}{\sqrt{Var(W)}},} \end{array}$$ (6.35)

which follows an approximate standard normal distribution.

The implementation of the Wilcoxon test in scipy.stats is called wilcoxon and it takes an array of data from which we need to subtract the hypothesised mean. It also can take an alternative parameter to identify whether we need a one-sided or a two-sided test. Note that the default is the two-sided test. Let us create a function to help with the interpretation:

![](images/comp06_57.jpg)

Let us now see the Wilcoxon test in action using Python. We are continuing our study of Starfleet Academy applicants. We have heard that the median age at which Starfleet officers receive the rank of lieutenant is 41 years of age. We have collated the following information for recently promoted officers:

$$\begin{array}{l} \begin{array}{lllll} {\lbrack\, 32.4,} & {55.2,} & {40.5,} & {47.9,} & {33.4,} \\ {34.3,} & {28.1,} & {43.0,} & {34.8,} & {60.2,} \\ {48.5,} & {52.2,} & {29.7,} & {29.9,} & {26.6,} \\ {44.4,} & {43.6,} & {50.4,} & {47.3,} & {34.2,} \\ {38.5,} & {61.0,} & {55.3,} & {45.2,} & {58.6\,\rbrack.} \end{array} \end{array}$$

Let us enter the data into Python:

![](images/comp06_58.jpg)

and let us check our hypothesis:

![](images/comp06_59.jpg)

## 6.6 Hypothesis Testing with Two Samples

In the previous section we concentrated on testing whether an estimated parameter is significantly different from a hypothesised one. In many cases, we are interested in comparing two different populations, for example by estimating the difference between two population means or determining whether this difference is statistically significant. We require therefore to use notation that lets us distinguish between the two populations.

If the parameter to be compared is the mean, instead of simply using *μ*, we may need to refer to *μ*[1] for one population and *μ*[2] for the other one. The hypotheses we formulate can be recast in different manners, for example we can hypothesise that the population means are equal and test *μ*[1] = *μ*[2]. This is equivalent to checking for the difference to be equal to zero, i.e. *μ*[1] − *μ*[2] = 0. In the same manner we can express the test that *μ*[1] > *μ*[2] as *μ*[1] − *μ*[2] > 0 and *μ*[1] < *μ*[2] as *μ*[1] − *μ*[2] < 0.

One important consideration that we need to make is how the data for each population is sampled. We say that the samples are **independent** if the selection for one of the populations does not affect the other. Another option is to select the populations in a way that they are related. Think, for example, of a study of a “before” and “after” treatment. In this case the samples are said to be **paired**. In this section we will take a look at how to run hypothesis testing for independent and paired populations.

### 6.6.1 Two-Sample *t*-test – Comparing Means, Same Variances

For independent samples, we know that we can estimate the population mean *μ*[*i*] with the sample mean $\overline{x_{i}}$. We can therefore use $\overline{x_{1}} - \overline{x_{2}}$ as an estimate for *μ*[1] − *μ*[2]. The mean value of the sampling distribution $\overline{x_{1}} - \overline{x_{2}}$ is $\mu_{\overline{x_{1}} - \overline{x_{2}}} = \mu_{\overline{x_{1}}} - \mu_{\overline{x_{2}}} = \mu_{1} - \mu_{2}$. Similarly, the standard deviation of $\overline{x_{1}} - \overline{x_{2}}$ is given by $\sigma_{\overline{x_{1}} - \overline{x_{2}}}^{2} = \sigma_{\overline{x_{1}}}^{2} + \sigma_{\overline{x_{2}}}^{2} = \frac{\sigma_{1}^{2}}{n_{1}} + \frac{\sigma_{2}^{2}}{n_{2}}$.

A typical test to perform is the comparison of two population means. The null hypothesis can be formulated as *H*[0]: *μ*[1] − *μ*[2] = *c*, where *c* is a hypothesised value. If the test is to check that the two population means are the same, we have that *c* = 0. Our alternative hypothesis may be any of the following:

*   *H*[*a*]:  *μ*[1] − *μ*[2] > *c*,

*   *H*[*a*]:  *μ*[1] − *μ*[2] < *c*,

*   *H*[*a*]:  *μ*[1] − *μ*[2] ≠ *c*.

When the number of observations *n*[1] and *n*[2] for our samples is large, their distributions are approximately normal, and if we know the standard deviations, we can calculate a *z*-distribution such that:

$$\begin{array}{r} {z = \frac{(\overline{x_{1}} - \overline{x_{2}}) - (\mu_{1} - \mu_{2})}{\sqrt{\frac{\sigma_{1}^{2}}{n_{1}} + \frac{\sigma_{2}^{2}}{n_{2}}}}.} \end{array}$$ (6.36)

However, in practice we may not know the standard deviations of the populations and instead we use the standard deviations, *s*[*i*], for the samples. If we are confident that the population variances of the two samples are equal, we can use a weighted average of the samples to estimate the population variance. For group 1 with sample variance *s*[1]², and group 2 with sample variance *s*[2]², the pooled variance can be expressed as:

$$\begin{array}{r} {s_{p}^{2} = \frac{s_{1}^{2}(n_{1} - 1) + s_{2}^{2}(n_{2} - 1)}{n_{1} + n_{2} - 2}.} \end{array}$$ (6.37)

We can use this information to calculate a *t*-distribution such that:

$$\begin{array}{r} {t = \frac{(\overline{x_{1}} - \overline{x_{2}}) - (\mu_{1} - \mu_{2})}{s_{p}\sqrt{\frac{1}{n_{1}} + \frac{1}{n_{2}}}},} \end{array}$$ (6.38)

that approximates a *t*-distribution with *d**f* = *n*[1] + *n*[2] − 2 degrees of freedom.

Let us look at an example using Python. In this case we will revisit the cars dataset we used in [Chapter 4](#chapter4.xhtml) in [Section 4.3](#chapter4.xhtml_sec4_3). We saw that the fuel consumption in miles per gallon for cars in the dataset with automatic (0) and manual (1) transmissions had different means:

![](images/comp06_60.jpg)

We are now better equipped to answer the question as to whether the difference is statistically significant and we can do this with a two-sample *t*-test! First let us create arrays for our automatic and manual observations:

![](images/comp06_61.jpg)

Let us check whether the data is normally distributed. We can use the Shapiro-Wilk function described in [Section 6.2.2](#chapter6.xhtml_sec6_2_2) to test for normality.

![](images/comp06_62.jpg)

We would like to see if the means are different and thus we use a two-sided test. Let us first take a look at the two-sample *t*-test implemented in SciPy. The function is called ttest_ind and it takes a parameter called alternative with the default value ’two-sided’. We can also specify heteroscedasticity with the parameter equal_var. In this case we use the value True.

![](images/comp06_63.jpg)

Let us look at the results:

![](images/comp06_64.jpg)

With a test statistic of −4.1061 we have a *p*-value less than 0.05\. For a 95% confidence level we reject the null hypothesis. We have sufficient evidence to say that the difference in mean fuel consumption between automatic and manual transmission cars in our dataset are statistically significant.

We can also use the implementation of the two-sample *t*-test in the Statsmodels package. The name of the function is the same ttest_ind and we are distinguishing them with a method notation. The implementation also takes an alternative parameter and in this case the heteroscedasticity is defined with the parameter usevar=’pooled’:

![](images/comp06_65.jpg)

Let us look at the results:

![](images/comp06_66.jpg)

Note that the values obtained are the same, but we get the degrees of freedom with the Statsmodels implementation.

### 6.6.2 Levene's Test – Testing Homoscedasticity

We mentioned in the previous section that one of the assumptions used in the sample *t*-test is homoscedasticity. In other words, the implementation of the test relies on the assumption that the variances of the two groups are equal. It is therefore fair to consider a statistical test for this situation and this is the main objective of the Levene test. The test was introduced by Howard Levene[^(13)](#chapter6.xhtml_fn6_13) in 1960 for the mean and then extended by Morton B. Brown and Alan B. Forsythe[^(14)](#chapter6.xhtml_fn6_14) for the median and the trimmed mean.

The hypotheses in the Levene test are:

*   *H*[0]: *σ*[1]² = *σ*[2]² = … = *σ*[*k*]²,

*   *H*[*a*]: *σ*[*i*]² ≠ *σ*[*j*]², for at least one pair (*i*, *j*).

The test statistic *W* is defined for a variable *Y* with sample size *N* divided into *k* groups, with *N*[*i*] being the sample size of group *i*:

$$\begin{array}{r} {W = \frac{N - k}{k - 1}\frac{{\sum\limits_{i = 1}^{k}N_{i}}{(Z_{i \cdot} - Z_{\cdot \cdot})}^{2}}{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{N_{i}}{(Z_{ij} - Z_{i \cdot})}^{2}}},} \end{array}$$ (6.39)

where:

$$\begin{array}{ll} Z_{ij} & {= \left\{ \begin{array}{ll} \left| Y_{ij} - \overline{Y_{i}} \middle| , \right. & {\overline{Y_{i}}\text{~is~a~mean~of~the~i-th~group,}} \\ \left| Y_{ij} - \widetilde{Y_{i}} \middle| , \right. & {\widetilde{Y_{i}}\text{~is~a~median~of~the~i-th~group,}} \end{array}~ \right.} \\ Z_{i \cdot} & {= \frac{1}{N_{i}}{\sum\limits_{j = 1}^{N_{i}}Z_{ij}}\text{~is~the~mean~of~the~}Z_{ij}\text{~for~group~}i,} \\ Z_{\cdot \cdot} & {= \frac{1}{N}{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{N_{i}}Z_{ij}}}\text{~is~the~mean~of~all~}Z_{ij}.} \end{array}$$

In Python we can use the implementation in SciPy called levene that takes a parameter called center which can be any of ’median’, ’mean’, ’trimmed’, with the median being the default.

We can take a look at the cars data we used before and check if indeed our assumption of heteroscedasticity was correct:

![](images/comp06_67.jpg)

With *α* = 0.05, we can see that we reject the null hypothesis in this case. Sadly the variances in our data appear to be different. So, what do we do in cases like this. Well, let us see in the next section.

### 6.6.3 Welch's *t*-test – Comparing Means, Different Variances

Comparing two means when the datasets are not homoscedastic requires a different approach to the one discussed in [Section 6.6.1](#chapter6.xhtml_sec6_6_1). Using a pooled variance, as we did before, works well to detect evidence to reject *H*[0] if the variances are equal. However, the results can lead to erroneous conclusions in cases where the population variances are not equal, i.e. we have heteroscedasticity. The test was proposed by Bernard Lewis Welch[^(15)](#chapter6.xhtml_fn6_15) as an adaptation to the Student *t*-test.

The approach is still the same for our null and alternative hypotheses and the main difference is the consideration of the variances. In this case, since we do not assume equality, we have that the test statistic is

$$\begin{array}{r} {t = \frac{(\overline{x_{1}} - \overline{x_{2}}) - (\mu_{1} - \mu_{2})}{\sqrt{\frac{s_{1}^{2}}{n_{1}} + \frac{s_{2}^{2}}{n_{2}}}},} \end{array}$$ (6.40)

which approximates a *t*-distribution with degrees of freedom given by the Welch-Satterthwaite equation[^(16)](#chapter6.xhtml_fn6_16):

$$\begin{array}{r} {\nu = \frac{{(V_{1} + V_{2})}^{2}}{\frac{V_{1}^{2}}{n_{1} - 1} + \frac{V_{2}^{2}}{n_{2} - 1}},} \end{array}$$ (6.41)

where $V_{i} = \frac{s_{i}^{2}}{n_{i}}$.

One advantage of using this approach is that if the variances are the same, the degrees of freedom obtained with Welch's test are the same as the ones for the Student *t*-test. In a practical way, it is recommended to use the Welch test as you do not have to concern yourself with assumptions about the variance. Note that the degrees of freedom in Welch's *t*-test are not integers and they need to be rounded in case you are using statistical tables. Fortunately we are using Python.

In Python, the implementation of Welch's test is done using the same methods used in [Section 6.6.1](#chapter6.xhtml_sec6_6_1). In the SciPy implementation we need to use the parameter equal_var=False. Let us see the results for our cars data:

![](images/comp06_68.jpg)

In the case of the Statsmodels implementation we have to use the parameter usevar=’unequal’ to apply Welch's test to our data:

![](images/comp06_69.jpg)

Let us see the results:

![](images/comp06_70.jpg)

As before, we have a *p*-value smaller than 0.05 and we reject the null hypothesis. We have sufficient evidence to say that the difference in mean fuel consumption between automatic and manual transmission cars in our dataset are statistically significant.

### 6.6.4 Mann-Whitney Test – Testing Non-normal Samples

When we are interested in comparing samples where we have a small number of observations, or the samples are not normally distributed, the tests described above are not suitable. Instead, we need to resort to non-parametric techniques. The Mann-Whitney test is a non-parametric test, proposed in 1947[^(17)](#chapter6.xhtml_fn6_17), that helps us compare the differences between two independent, non-normal, samples of ordinal or continuous variables.

The null hypothesis *H*[0] is that the distributions of the two populations are equal. The typical alternative hypothesis *H*[*a*] is that they are not, in other words, we have a two-sided test. The main idea for the test is based on the comparison of the ranks of the data. If we are able to identify a systematic difference between the samples, then most of the high ranks will be attached to one of the samples, and most of the lower ones to the other one. If the two samples are similar, then the ranks will be distributed more evenly.

For samples with sizes *n*[1] and *n*[2], the test involves pooling the observations from the two samples while keeping track of the sample from which each observation came. The ranks for the pooled sample range from 1 to *n*[1] + *n*[2]. The Mann-Whitney test statistic is denoted as *U* and tells us about the difference between the ranks, and usually it is the smaller of *U*[1] and *U*[2]

$$\begin{aligned} U_{1} & {= n_{1}n_{2} + \frac{n_{1}(n_{1} + 1)}{2} - R_{1}} \end{aligned}$$ (6.42)

$$\begin{aligned} U_{2} & {= n_{1}n_{2} + \frac{n_{2}(n_{2} + 1)}{2} - R_{2}} \end{aligned}$$ (6.43)

with *R*[*i*] being the sum of the ranks for group *i*. Note that *U*[1] + *U*[2] = *n*[1]*n*[2]. The theoretical range of the test statistic *U* ranges between:

*   0: Complete separation of the two samples, and thus *H*[0] most likely to be rejected, and

*   *n*[1]*n*[2]: Suggesting evidence in support of *H*[*a*].

In Python we can use the mannwhitneyu implementation in SciPy's stats module. Note that this implementation always reports the *U*[*i*] statistic associated with the first sample. As with other tests we can pass an alternative parameter to select whether we require a ’two-sided’ (default), ’less’, or ’greater’ test.

Let us look at an example: In [Section 5.5](#chapter5.xhtml_sec5_5) we tackled the mystery posed to us by the Vulcan Academy regarding a gas similar to hexafluorine with alleged anti-gravity effects on some Starfleet officers. Although we found that the anti-gravity hypothesis was not supported, colleagues reported some headaches that turned out to be indeed caused by the gas. This presented us with a great opportunity to compare the effectiveness of some new pain killers: “Headezine” and “Kabezine”. We found 15 volunteers to trial the medication and have randomly allocated them to one or the other treatment. We have asked them to report their perceived effectiveness in a scale from 0 (no effect) to 10 (very effective). The results are shown in [Table 6.5](#chapter6.xhtml_tbl6_5).

[Table 6.5:](#chapter6.xhtml_b6tbl6_5) Ratings for the perceived effect of two Starfleet pain relief medications.

| Headezine |  | Kabezine |  |
| --- | --- | --- | --- |
| Volunteer | Rating | Volunteer | Rating |
| --- | --- | --- | --- |
| 1 | 4 | 1 | 8 |
| 2 | 2 | 2 | 7 |
| 3 | 6 | 3 | 5 |
| 4 | 2 | 4 | 10 |
| 5 | 3 | 5 | 6 |
| 6 | 5 | 6 | 9 |
| 7 | 7 | 7 | 8 |
| 8 | 8 |  |  |

We would like to know if there is a significant difference in the perceived effectiveness of the two pain relief medications. We can start by looking at the medians of the ratings provided:

![](images/comp06_71.jpg)

We can see that the medians are different, but we want to know if the difference is statistically significant. We can use the Mann-Whitney test for this purpose:

![](images/comp06_72.jpg)

With a *p*-value lower than *α* − 0.05, we can reject the null hypothesis and conclude that the difference is statistically significant. Note that since we carried out a two-tailed test we can only strictly conclude that there is a difference in the perceived effectiveness. If we wanted to assert that Kabezine is perceived to be more effective among the Starfleet volunteers, we can use a one-tailed test. Here, our alternative hypothesis being that Kabezine has a lower median:

![](images/comp06_73.jpg)

We can reject the null hypothesis and conclude that indeed Kabezine is perceived to be more effective.

### 6.6.5 Paired Sample *t*-test

We have a follow up to the Starfleet challenge with the hexafluorine-like gas and the headaches reported by some of our colleagues. We are interested in the self-reported scores from volunteers taking “Kabezine” before and after treatment. Since we have a pair of measurements for each subject, we should take this relationship into account. This is a good scenario to use a paired sample *t*-test. Sometimes this is referred as a dependent samples *t*-test.

The null hypothesis is that the population means are equal. This can be expressed in terms of the difference as follows: *H*[0]: *μ*[1] − *μ*[2] = *c*, where *c* is the hypothesised value. A typical case is for *c* = 0. The alternative hypothesis can be any of the following:

*   *H*[*a*]:  *μ*[1] − *μ*[2] > *c*,

*   *H*[*a*]:  *μ*[1] − *μ*[2] < *c*,

*   *H*[*a*]:  *μ*[1] − *μ*[2] ≠ *c*.

Notice that we are interested in the difference between the values of each subject in the data. With *n* sample differences, our test statistic is therefore given by

$$\begin{array}{r} {t = \frac{\overline{x_{d}} - c}{\frac{s_{d}}{\sqrt{n}}},} \end{array}$$ (6.44)

where $\overline{x_{d}}$ is the mean of the sample differences and *s*[*d*] is their standard deviation. The degrees of freedom are *ν* = *n* − 1.

Let us go back to our Kabezine study. This time we have requested for volunteers affected by the hexafluorine-like gas to have a medical examination with Dr McCoy before and after treatment with Kabezine. The measures provided by the medical examination are numbers in the range 1-10 in a continuous scale, with 10 being great general health. The results are shown in [Table 6.6](#chapter6.xhtml_tbl6_6). Let us look at entering our data in Python:

![](images/comp06_74.jpg)

[Table 6.6:](#chapter6.xhtml_b6tbl6_6) Pre- and post-treatment general health measures of Starfleet volunteers in the Kabezine study.

| Volunteer | Pre-Treatment | Post-Treatment | Difference |
| --- | --- | --- | --- |
|  1 |  6 | 7.3 | 1.3 |
|  2 |  7 | 8.3 | 1.3 |
|  3 | 5.4 | 5.7 | 0.3 |
|  4 | 7.3 |  8 | 0.7 |
|  5 | 6.8 | 5.3 | −1.5  |
|  6 |  8 | 9.7 | 1.7 |
|  7 | 5.7 | 6.7 |  1 |
|  8 |  7 | 7.7 | 0.7 |
|  9 | 7.7 | 6.3 | −1.3  |
| 10 |  6 | 6.7 | 0.7 |
| 11 | 4.7 |  5 | 0.3 |
| 12 | 4.1 | 5.1 |  1 |
| 13 | 5.2 |  6 | 0.8 |
| 14 | 6.3 | 8.8 | 2.5 |
| 15 |  6 |  6 |  0 |
| 16 | 6.7 |  8 | 1.3 |
| 17 |  4 |  6 |  2 |
| 18 | 7.3 | 8.3 |  1 |
| 19 |  5 | 6.4 | 1.4 |
| 20 | 5.7 | 5.7 |  0 |

We can use our lists to create a pandas dataframe, which will let us create a new column for the differences:

![](images/comp06_75.jpg)

Let us see the mean and (sample) standard deviation for the differences:

![](images/comp06_76.jpg)

Let us look at whether the data seems to be normally distributed. In this case we will use the Shapiro-Wilk test function from [Section 6.2.2](#chapter6.xhtml_sec6_2_2). First, the pre-treatment measurements:

![](images/comp06_77.jpg)

And the post-treatment ones:

![](images/comp06_78.jpg)

So far so good. We have that the mean of the differences is $\overline{x_{d}} = 0.755$ with a sample standard deviation equal to 0.9805\. We can use this to build our test statistic. In Python we can use the ttest_rel function in SciPy's stat module. The default for alternative is ’two-sided’.

![](images/comp06_79.jpg)

With a *p*-value lower than 0.05 we can reject the null hypothesis and conclude that there is strong evidence that, on average, Kabezine does offer improvements to the headaches in Starfleet colleagues affected by the gas under investigation.

### 6.6.6 Wilcoxon Matched Pairs

As you can imagine, we may have a situation when a parametric test is not suitable with paired data, either because we have a small dataset, or the data is not normally distributed. A non-parametric alternative to the paired *t*-test is the Wilcoxon matches pairs test.

The paired test follows the same logic as the single sample version we saw in [Section 6.5.3](#chapter6.xhtml_sec6_5_3). The null hypothesis is that the medians of the populations are equal. As before we can express this as *H*[0]: *m*[1] − *m*[2] = *c*. The alternative hypothesis can be any of the following:

*   *H*[*a*]:  *m*[1] − *m*[2] > *c*,

*   *H*[*a*]:  *m*[1] − *m*[2] < *c*,

*   *H*[*a*]:  *m*[1] − *m*[2] ≠ *c*.

In this case we consider a set of paired samples (*X*[*i*], *Y* − *i*). For each observation we calculate |*X*[*i*] − *Y*[*i*]| and determine the rank, *R*[*i*], compared to the other observations. The Wilcoxon signed-rank test statistic is calculated in the same way as before:

$$\begin{array}{r} {W = {\sum\limits_{i = 1}^{n}\psi_{i}}R_{i},} \end{array}$$ (6.45)

where,

$$\begin{array}{l} {\psi_{1} = \left\{ \begin{array}{ll} 1 & {\text{if~}\left| X_{i} - Y_{i} \middle| > 0, \right.} \\ 0 & {\text{if~}\left| X_{i} - Y_{i} \middle| < 0\. \right.} \end{array}~ \right.} \end{array}$$ (6.46)

The normalised test statistic remains the same too:

$$\begin{array}{r} {W' = \frac{W - E(W)}{\sqrt{Var(W)}}.} \end{array}$$ (6.47)

Given the similarities with the one-sample test, in Python we actually use the same wilcoxon function. The main difference is that we pass two arrays instead of one. We can continue using the alternative parameter to identify whether we need a one-sided or a two-sided test.

Let us consider an example: It turns out that Commander T’Ana of the *USS Cerritos* is interested in reproducing the results of our study of Kabezine and enlists a limited number of volunteers to assess the feasibility of a study. With a small dataset, Commander T’Ana is better using a nonparametric test. The results of the small study are as shown in [Table 6.7](#chapter6.xhtml_tbl6_7). Let us capture the data:

![](images/comp06_80.jpg)

[Table 6.7:](#chapter6.xhtml_b6tbl6_7) Pre- and post-treatment general health measures of *USS Cerritos*volunteers in the Kabezine study.

| Volunteer | Pre-Treatment | Post-Treatment | Difference |
| --- | --- | --- | --- |
| 1 | 8.2 | 8.3 | 0.1 |
| 2 | 7.3 | 9.3 | 2.0 |
| 3 | 7.2 | 9.6 | 2.4 |
| 4 | 8.0 | 9.1 | 1.1 |
| 5 | 1.6 | 2.0 | 0.4 |
| 6 | 9.6 | 8.8 | −0.8 |
| 7 | 4.0 | 9.9 | 5.9 |
| 8 | 4.7 | 4.0 | −0.7 |
| 9 | 7.9 | 7.4 | −0.5 |
| 10 | 2.9 | 3.5 | 0.6 |
| 11 | 5.0 | 8.5 | 3.5 |
| 12 | 2.0 | 5.8 | 3.8 |

Let us calculate the difference between post- and pre-treatment and look at the median:

![](images/comp06_81.jpg)

The null hypothesis is that the median of the differences is equal to 0\. Let us test our hypothesis:

![](images/comp06_82.jpg)

With a *p*-value of 0.0425 at *α* = 0.05 level of significance, we can reject the null hypothesis and conclude that the difference is statistically significant. In this case we used a two-sided test as we left the alternative parameter out of the command, using the default value.

## 6.7 Analysis of Variance

Up until now we have looked at ways in which we can test for situations where our null hypothesis has been a comparison of two populations, i.e. *H*[0]: *μ*[1] = *μ*[2] or checking a single population against a hypothesised value, i.e. *H*[0]: *μ*[1] = *c*. In many cases, we may need to carry out a comparison of more than two populations and running pairwise tests may not be the best option. Instead, we look at estimating the “variation” among and between groups.

We may encounter some situations similar to those shown in [Figure 6.4](#chapter6.xhtml_fig6_4). We have three populations depicted by open circles, filled circles and plus signs. In each of the cases 1) and 2) we have a different distribution of the observations for each population. In both cases, however, we have that the population means are located in the same positions in our scale. In the first situation the samples of each population are more clearly separated and we may agree by initial inspection the three means are different from each other.

![](images/ch06_fig027.jpg)

[Figure 6.4:](#chapter6.xhtml_b6fig6_4) Two possible datasets to be analysed using analysis of variance. We have three populations and their means. Although the means are the same in both cases, the variability in set 2) is greater.

However, in the second case we can see that there is a wider spread in the samples for each population and there is even some overlap. The separation between the means may be attributed to the variability in the populations rather than actual differences in the mean.

In case 1) shown in [Figure 6.4](#chapter6.xhtml_fig6_4) the within-sample variability is small compared to the between-sample one, whereas in case 2) the overall variability observed is due to higher variability within-sample. If we can account for the differences between sample means by variability within-sample, then there is no reason to reject the null hypothesis that the means are all equal. Understanding the variation can be done with the so-called analysis of variance, or ANOVA for short. Not only did Ronald Fisher coin the term “variance”[^(18)](#chapter6.xhtml_fn6_18), but also popularised the ANOVA methodology in his book *Statistical Methods for Research Workers[^(19)](#chapter6.xhtml_fn6_19)* first published in 1925\. We have never looked back and analysis of variance is a useful tool to understand.

Let us consider a study where we need to compare two or more populations. Typically, we would be interested in a particular variable for the comparison. This would be a variable that enables us to distinguish among the samples. We call that variable a factor under investigation. Sometimes we talk about **levels** to refer to values of a factor. Let us say that we are interested in how one factor affects our response variable; in this case we want to use a one-factor ANOVA, also known as one-way ANOVA. Similarly, we use a two-factor ANOVA, or two-way ANOVA, to analyse how two factors affect a response variable. In this situation, we are also interested in determining if there is an interaction between the two factors in question, having an impact on the response variable. Let us take a look.

### 6.7.1 One-factor or One-way ANOVA

A one-factor analysis of variance is used in the comparison of *k* populations, or treatments, with means *μ*[1], *μ*[2], …, *μ*[*k*] and our aim is to test the following hypotheses:

*   *H*[0]: *μ*[1] = *μ*[2] = ⋯ = *μ*[*k*],

*   *H*[*a*]: at least two of the means are different.

As with other statistical tests we have seen, there are a number of assumptions that are made in order to apply a one-way ANOVA. We assume that:

1.  The observations are independent and selected randomly from each of the *k* populations.

2.  The observations for each of the *k* populations, or factor levels, are approximately normally distributed.

3.  The normal populations in question have a common variance *σ*².

For a population with *k* levels such that each level has *n*[*i*] observations we have that the total number of observations is $n = {\sum\limits_{i}^{k}n_{i}}$. Let us now zoom in the levels themselves and say that the *j*-th observation in the *i*-th level is *x*[*i**j*] with *j* = 1, 2, …*n*[*i*]. The sum of *n*[*i*] observations in level *i* is denoted as $T_{i} = {\sum\limits_{j}x_{ij}}$ and thus the sum of all *n* observations is $T = {\sum\limits_{i}T_{i}} = {\sum\limits_{i}{\sum\limits_{j}x_{ij}}}$.

As we did in [Section 6.4.2](#chapter6.xhtml_sec6_4_2), for a linear regression, we are interested in minimising a sum of squares. In this case we would like to compare the sum of squares between samples and within samples. Let us take a look. The total sum of squares is:

$$\begin{array}{r} {SS_{T} = {\sum\limits_{i}{\sum\limits_{j}x_{ij}^{2}}} - \frac{T^{2}}{n},} \end{array}$$ (6.48)

similarly, the sum of squares between samples is:

$$\begin{array}{r} {SS_{B} = {\sum\limits_{i}\frac{T_{i}^{2}}{n_{i}}} - \frac{T^{2}}{n},} \end{array}$$ (6.49)

and so we can calculate the sum of squares within samples by subtracting the two quantities above:

$$\begin{array}{r} {SS_{W} = SS_{T} - SS_{B}.} \end{array}$$ (6.50)

Let us recall from [Section 4.4.4](#chapter4.xhtml_sec4_4_4) that a sample variance can be obtained by taking the sum of squares and dividing by the population minus one as shown in Equation (4.21). This means that we can obtain a mean square for the quantities above as follows:

$$\begin{aligned} {MS_{T}} & {= \frac{SS_{T}}{n - 1},\,\text{~total~mean~square},} \end{aligned}$$ (6.51)

$$\begin{aligned} {MS_{B}} & {= \frac{SS_{B}}{k - 1},\,\text{~mean~square~between~samples},} \end{aligned}$$ (6.52)

$$\begin{aligned} {MS_{W}} & {= \frac{SS_{W}}{n - k},\,\text{~mean~square~within~samples}.} \end{aligned}$$ (6.53)

When the null hypothesis is true, the between- and within-sample mean squares are equal, i.e. *M**S*[*B*] = *M**S*[*W*]. Otherwise, *M**S*[*B*] > *M**S*[*W*], and as the difference among the sample means is bigger, the greater *M**S*[*B*] will be compared to *M**S*[*W*]. We can therefore think of creating a test statistic that looks at the ratio of these two mean squares, or effectively, variances. This is called the F statistic:

$$\begin{array}{r} {F = \frac{MS_{B}}{MS_{W}} = \frac{\text{between~sample~variance}}{\text{within~sample~variance}},} \end{array}$$ (6.54)

The F distribution with degrees of freedom *ν*[1] and *ν*[2] is the distribution described by:

$$\begin{array}{r} {X = \frac{S_{1}/\nu_{1}}{S_{2}/\nu_{2}},} \end{array}$$ (6.55)

where *S*[1] and *S*[2] are independent random variables with chi-squared distributions with respective degrees of freedom *ν*[1] and *ν*[2]. Its probability distribution function is given by:

$$\begin{array}{r} {f(x,\nu_{1},\nu_{2}) = \frac{x^{\frac{\nu_{1}}{2} - 1}}{\text{B}\left( {\frac{\nu_{1}}{2},\frac{\nu_{2}}{2}} \right)}\left( \frac{\nu_{1}}{\nu_{2}} \right)^{\frac{\nu_{1}}{2}}\left( {1 + \frac{\nu_{1}}{\nu_{2}}x} \right)^{- \frac{\nu_{1} + \nu_{2}}{2}},} \end{array}$$ (6.56)

for real *x* > 0, and where B is the beta function[^(20)](#chapter6.xhtml_fn6_20). The expected value for the F distribution is given by:

$$\begin{array}{r} {\mu = \frac{\nu_{2}}{\nu_{2} - 2},\text{~for~}\nu_{2} > 2,} \end{array}$$ (6.57)

and its variance by:

$$\begin{array}{r} {\sigma^{2} = \frac{2\nu_{2}^{2}(\nu_{1} + \nu_{2} - 2)}{\nu_{1}{(\nu_{2} - 2)}^{2}(\nu_{2} - 4)},\text{~for~}\nu_{2} > 4.} \end{array}$$ (6.58)

The cumulative distribution function of the F distribution is given by:

$$\begin{array}{r} {F(x,\nu_{1},\nu_{2}) = I_{\frac{\nu_{1}x}{\nu_{1}x + \nu_{2}}}\left( {\frac{\nu_{1}}{2},\frac{\nu_{2}}{2}} \right),} \end{array}$$ (6.59)

where *I* is the regularised incomplete beta function[^(21)](#chapter6.xhtml_fn6_21).

It is important to note that for unbalanced data, there are three different ways to determine the sums of squares involved in ANOVA. If we consider a model that includes 2 factors, say *A* and *B*, we can consider their main effects as well as their interaction. We may represent that model as *S**S*(*A*, *B*, *A**B*). We may be interested in looking at the sum of squares for the effects of *A* after those of the *B* factor and ignore interactions. This will be represented as: *S**S*(*A*|*B*) = *S**S*(*A*, *B*) − *S**S*(*B*). Another example: *S**S*(*A**B*|*A*, *B*) = *S**S*(*A*, *B*, *A**B*) − *S**S*(*A*, *B*) is the sum of squares for the interaction of *A* and *B* after the main individual effects. This bring us to the types mentioned above:

*   Type I: Sequential sum of squares: First assigns maximum variation to *A*: *S**S*(*A*), then to *B*: *S**S*(*B*|*A*), followed by the interaction *S**S*(*A**B*|*B*, *A*), and finally to the residuals. In this case the order of the variables makes a difference and in many situations this is not what we want.

*   Type II: Sum of squares no interaction: First assigns the variation to factor *A* taking into account factor *B*, i.e. *S**S*(*A*|*B*). Then the other way around, i.e. *S**S*(*B*|*A*). We leave the interaction out.

*   Type III: Sum of squares with interaction: Here we look at the effect of factor *A* after the effect of *B* and the interaction *AB*, i.e. *S**S*(*A*|*B*, *A**B*). Then the other way around for the main effects: *S**S*(*B*|*A*, *A**B*). If the interactions are not significant we should use Type II.

Let us take a closer look at the assumptions we are making about the model. First we are assuming that the observations in our dataset are normally distributed, i.e. *x*[*i**j*] ∼ *N*(*μ*[*i*], *σ*²) for *j* = 1, 2, …, *k*. We can centre the distributions and thus *x*[*i**j*] − *μ*[*i*] = *ε*[*i**j*] = *N*(0, *σ*²), where *ε*[*i**j*] denotes the variation of *x*[*i**j*] about its mean *μ*[*i*] and can be interpreted as random variations that are part of the observations themselves.

Now, if the overall mean is $\mu = {\sum\limits_{i}\mu_{i}}/k$, then we can assert that ${\sum\limits_{i}{(\mu_{i} - \mu)}} = 0$. Let us denote the quantity in parenthesis as *L*[*i*] and thus *μ*[*i*] = *μ* + *L*[*i*]. The assertion above would indicate that the sum of *L*[*i*] is equal to 0\. We can interpret *L*[*i*] as the mean effect of factor level *i* relative to the mean *μ*. With this information we are able to define the following model:

$$\begin{array}{r} {x_{ij} = \mu + L_{i} + \varepsilon_{ij},} \end{array}$$ (6.60)

for *i* = 1, 2, …, *k* and *j* = 1, 2, …, *n*[*i*]. For the case where the null hypothesis holds, we have that *μ*[*i*] = *μ* for all *i* and this is equivalent to having *L*[*i*] = 0 for all *i*, implying that there are no effects for any of the available levels. As you can see, we can consider ANOVA as a regression analysis problem with categorical variables such that for a response variable *Y* we are interested to see how the levels *X*[1], *X*[2], …, *X*[*k*] influence the response and so we have a model that can be written as:

$$\begin{array}{r} {Y = \beta_{0} + \beta_{1}X_{1} + \beta_{2}X_{2} + \cdots + \beta_{k}X_{k} + \varepsilon.} \end{array}$$ (6.61)

Under the null hypothesis we have that *β*[1] = *β*[2] = ⋯ = 0, versus the alternative hypothesis that *β*[*j*] ≠ 0 for any *j*.

The results of the ANOVA analysis are conveniently presented as a summary in the form of a table as shown in [Table 6.8](#chapter6.xhtml_tbl6_8). As usual the *p*-value obtained can help with our decisions to reject, or not, the null hypothesis.

[Table 6.8:](#chapter6.xhtml_b6tbl6_8) Table summarising the results of an analysis of variance (ANOVA).

| Source of variation | Sum of Squares | Degrees of Freedom | Mean Square | F statistic |
| --- | --- | --- | --- | --- |
| Between samples | *S**S*[*B*] | *k* − 1 | *M**S*[*B*] | $\frac{MS_{B}}{MS_{W}}$ |
| Within samples | *S**S*[*W*] | *n* − *k* | *M**S*[*W*] |  |
| Total | *S**S*[*T*] | *n* − 1 |  |  |

Let us now consider an example to see ANOVA in action with Python. We will go back to our toaster manufacturer in Caprica City and we are interested in the performance of three models of toaster, including Model 5\. The manufacturer has provided information of ours in excess of 1500 hours for three models as shown in [Table 6.9](#chapter6.xhtml_tbl6_9).

[Table 6.9:](#chapter6.xhtml_b6tbl6_9) Performance of three Caprica City toasters in hours in excess of 1500 hours of use.

| Model 5 | Model Centurion | Model 8 |
| --- | --- | --- |
| 14 | 17 | 24 |
| 17 | 19 | 33 |
| 12 | 19 | 28 |
| 14 | 22 | 22 |
| 22 | 18 | 29 |
| 19 | 17 | 32 |
| 16 | 18 | 31 |
| 17 | 19 | 28 |
| 15 | 17 | 29 |
| 16 | 16 | 30 |

Let us capture this data into NumPy arrays and look at the means. Assuming we have already imported NumPy:

![](images/comp06_83.jpg)

We can see that the mean performance for toaster model 8 is larger than for the other 2 models. The question is whether this is a statistically significant difference. We can use ANOVA to look at the null hypothesis, that all the means are the same, and the alternative hypothesis, that at least one of them is different. In Python we can use the f_oneway implementation in SciPy:

![](images/comp06_84.jpg)

With an F statistic of 59.3571 we have a *p*-value lower than *α* = 0.05, for a 95% confidence level we can reject the null hypothesis. We conclude at least one of the means is different from the others.

Note that the SciPy implementation only gives us the F statistic and the *p*-value, but none of the other information shown in [Table 6.8](#chapter6.xhtml_tbl6_8). Furthermore, the function only uses the Type II sum of squares. If we require more information, we can resort to the fact that we can express our problem as a linear model and use Statsmodels to help us. The first thing to mention is that we may need to reorganise our data into a long form table. We will therefore create a pandas dataframe with the information from [Table 6.9](#chapter6.xhtml_tbl6_9):

![](images/comp06_85.jpg)

To get a long form table, we melt the dataframe as follows:

![](images/comp06_86.jpg)

The result will be a long dataframe with a column containing the name of the toaster model and another one with the excess hours. We can use this to write a model such that:

$$\begin{array}{r} {{excesshours} = \beta_{0} + \beta_{1}*{toastermodel},} \end{array}$$ (6.62)

where the toastermodel variable contains three levels: five, centurion, eight. We can now use the ordinary least squares method we saw in [Section 6.4.2](#chapter6.xhtml_sec6_4_2) and apply the anova_lm function to get more information about our analysis of variance. Let us first import the modules:

![](images/comp06_87.jpg)

We can now implement our ordinary least squares for the model in Equation (6.62):

![](images/comp06_88.jpg)

As you can see, we are creating a model that explains the excess hours as a function of the toaster model. The C in front of the variable toastermodel makes it clear to Python that the variable should be treated as categorical. Note also that we are able to specify the type of sum of squares we want to apply as a parameter to anova_lm. Let us look at the results:

![](images/comp06_89.jpg)

This table still does not show the sum of squares and the totals. We can write a function to help us with that:

![](images/comp06_90.jpg)

Let us take a look:

![](images/comp06_91.jpg)

The F statistic and *p*-value are the same as obtained before, but we now have more information about the results of our analysis of variance. However, we do not know which groups are different from each other, we simply know that there are differences.

Let us consider another example that may help put some of the discussions about other tests we have learned into perspective. Usually ANOVA is best employed in the comparison of three or more groups. In the case of two groups we can use a two-sample *t*-test as we did for our cars dataset in [Section 6.6.1](#chapter6.xhtml_sec6_6_1). We can, in principle, use ANOVA to make the comparison and simply remember the following relationship for our test statistics in the case of two groups: *F* = *t*².

Let us take a look and note that we are considering that the cars dataset has been loaded as before:

![](images/comp06_92.jpg)

In this case the F statistic obtained is *F*(1, 30) = 16.8602 with *p* < 0.05. In [Section 6.6.1](#chapter6.xhtml_sec6_6_1) we obtained a t statistic of −4.1061 and we can verify that *F* = *t*². The result of our ANOVA test indicates that we reject the null hypothesis and so the mpg for automatic cars is different from that of manual ones.

Let us do one more thing with our cars dataset. We have a variable cyl and so we can get the mean mpg per cyl:

![](images/comp06_93.jpg)

We have three groups and using ANOVA to determine if these means are the same or not is now easy to implement:

![](images/comp06_94.jpg)

The results obtained also indicate that the fuel consumption for cars with different numbers of cylinders is different with *F*(2, 19) = 39.6975, *p* < 0.005. But where is the difference? Well, Tukey's range test may be able to help.

### 6.7.2 Tukey's Range Test

We have analysed the toaster data provided by the Caprica City manufacturer and concluded that at least one of the mean values is statistically different from the others. But which one? One common post hoc test that can be applied is the Tukey's range test, or simply Tukey's test, which compares the means of each group to every other group pairwise, i.e. *μ*[*i*] − *μ*[*j*] and identifies any difference between two means that is greater than the expected standard error. In Python we can use the pairwise_tukeyhsd function in Statsmodels under statsmodels.stats.multicomp:

![](images/comp06_95.jpg)

The *p*-value for the comparison between the Centurion toaster and Model Five is greater than 0.05 and thus, for a 95% confidence level, we cannot reject the null hypothesis. In other words, there is no statistically significant difference between the means of the Centurion and Five models. The *p*-values for the comparison between the Centurion toaster and the Model Eight one, on the one hand, and Models Eight and Five on the other hand, are below our significance value. We reject the null hypothesis and can say that there is a statistically significant difference between the means of these groups.

### 6.7.3 Repeated Measures ANOVA

As we saw in [Section 6.6.5](#chapter6.xhtml_sec6_6_5), sometimes we have data that corresponds to a given treatment of the same subject in a repeated manner, for example a measurement that takes into account a before and after situation such as a treatment. We know that these are paired datasets, and in the case of more than two groups, we are interested in looking at the variability effects within subjects as opposed to the between samples approach used in [Section 6.7.1](#chapter6.xhtml_sec6_7_1) for ANOVA. With that in mind, we want to take a closer look at the within-samples sum of squares, *S**S*[*W*], and break it further, leaving the sum of squares between samples, *S**S*[*B*], out of the discussion. The hypotheses are:

*   *H*[0]: *μ*[1] = *μ*[2] = ⋯ = *μ*[*k*], i.e. there is no difference among the treatments

*   *H*[*a*]: at least one mean is different from the rest

The variation in this case may arise, in part, due to our variables having different means. We want to account for this in our model. Let us call this *S**S*[*M*], and the variance that is not accounted for is called *S**S*[*e*], which we treat as an error term. We are now left with the comparison between *S**S*[*M*] and *S**S*[*e*]. When *S**S*[*M*] > *S**S*[*e*], then the variation within subjects is mostly accounted for by our model, leading to a large F statistic that is unlikely for the null hypothesis that the means are all equal.

For a dataset with *n* subjects with *k* treatments, we denote the observation for subject *i* on treatment *j* as *x*[*i**j*]. The mean for subject *i* overall treatments is denoted as *x*[*i*⋅], whereas the mean for treatment *j* among all subjects is *x*[⋅*j*]. Finally *x*[⋅⋅] is the grand mean for the dataset. The within-subjects sum of squares is:

$$\begin{array}{r} {SS_{W} = {\sum\limits_{i}^{n}{\sum\limits_{j}^{k}{(x_{ij} - x_{i \cdot})}^{2}}},} \end{array}$$ (6.63)

and the sum of squares for our model is:

$$\begin{array}{r} {SS_{M} = n{\sum\limits_{j}^{k}{(x_{\cdot j} - x_{\cdot \cdot})}^{2}},} \end{array}$$ (6.64)

and thus *S**S*[*e*] = *S**S*[*W*] − *S**S*[*M*]. The degrees of freedom for our model is *ν*[*M*] = *k* − 1, and *ν*[*e*] = (*k* − 1)(*n* − 1). As done in the previous section, the mean squares are *M**S*[*M*] = *S**S*[*M*]/*ν*[*M*] and *M**S*[*e*] = *S**S*[*e*]/*ν*[*e*] and our F statistic is given by *F* = *M**S*[*M*]/*M**S*[*e*].

In Python, we can use the AnovaRM implementation in the Statsmodels package. We need to specify a melted dataframe containing our data, the dependent variable (depvar), the column that contains the subject identifier (subject), and a list with the within-subject factors. Let us take a look at applying a repeated ANOVA to help of our colleagues at the *USS Cerritos*. Commander T’Ana is looking at the headache treatment study she started and has enlisted the help of 20 volunteers that have been given different drugs: Kabezine, Headezine, Paramoline and Ibuprenine. The overall health score of the volunteers is measured on each of the four drugs.

The data can be obtained from[^(22)](#chapter6.xhtml_fn6_22) [https://doi.org/10.6084/m9.figshare.19089896.v1](https://doi.org/10.6084/m9.figshare.19089896.v1) as a comma-separated value file with the name “starfleetHeadacheTreatment.csv”. Let us load the data into a pandas dataframe:

![](images/comp06_96.jpg)

As we can see, the data is organised as a neat table that is great for a human to read. However, we know that the AnovaRM function is expecting a long format table. Let us melt the dataframe taking the Volunteer column as the IDs and the values as the columns in our original dataframe. We will rename the variable name as drug and the value columns as health:

![](images/comp06_97.jpg)

We can get the tail of the dataframe to see how things look:

![](images/comp06_98.jpg)

Let us now feed our melted dataframe to our repeated measures function AnovaRM:

![](images/comp06_99.jpg)

We can take a look at the results by printing the summary provided by the model instance:

![](images/comp06_100.jpg)

With a statistic *F*(3, 57) = 19.4528, *p* < 0.05 we can reject the null hypothesis for a 95% confidence level, and conclude that the type of drug used leads to statistically significant differences in overall health measures taken by Commander T’Ana's team.

### 6.7.4 Kruskal-Wallis – Non-parametric One-way ANOVA

By now we are well aware that when our data is not normally distributed, we may need to revert to other methods, such as non-parametric tests. This is also true for carrying out an analysis of variance, and one way to evaluate if the medians, *m*[*i*], of two or more groups are equal (or not) is the Kruskal-Wallis test. The test is named after William Kruskal and W. Allen Wallis[^(23)](#chapter6.xhtml_fn6_23). The test statistic is denoted with the letter *H* and it can be seen as an extension of the Mann-Whitney *U* test we discussed in [Section 6.6.4](#chapter6.xhtml_sec6_6_4), as we estimate the differences in the ranks of the observations.

As mentioned before, we do not make any assumption about the distribution of the groups except that they have the same shapes. We evaluate the observations in either an ordinal, ratio or interval scale and they are assumed to be independent. As with the Mann-Whitney test, we first need to rank the *n* observations in the *k* groups with $n = {\sum\limits_{i}^{k}n_{i}}$. Our hypotheses are as follows:

*   *H*[0]: *m*[1] = *m*[2] = ⋯ = *m*[*k*],

*   *H*[*a*]: at least two of the medians are different.

With *R*[*i**j*] being the rank of the *j*-th observation in the *i*-th group, and $\overline{R_{i\cdot}}$ being the average rank of the observations in the *i*-th group, the *H* test statistic for the Kruskal-Wallis test is given by:

$$\begin{array}{r} {H = \left( {n - 1} \right)\frac{{\sum\limits_{i = 1}^{k}n_{i}}\left( {\overline{R_{i\cdot}} - \overline{R}} \right)^{2}}{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}\left( {R_{ij} - \overline{R}} \right)^{2}}},} \end{array}$$ (6.65)

where $\overline{R} = (n + 1)/2$, i.e. the average of all the *R*[*i**j*]. When the data does not have ties, we can express the test statistic as:

$$\begin{array}{r} {H = \frac{12}{n(n + 1)}{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - 3(n + 1).} \end{array}$$ (6.66)

Now that we have our test statistic, to decide on whether we reject the null hypothesis or not, we compare *H* to a critical cutoff point determined by the chi-square distribution, this is due to the fact that this distribution is a good approximation for *H* for samples sizes greater than 5\. The degrees of freedom for the chi-distribution is *ν* = *k* − 1, where *k* is the number of groups. When the *H* statistic is greater than the cutoff, we reject the null hypothesis.

In Python we can use the kruskal function in the stats module of SciPy. We simply need to provide arrays with the data in each of the groups. Let us consider an example. We are following up the learning of Python by new recruits to Starfleet Academy. We saw in [Section 6.5.2](#chapter6.xhtml_sec6_5_2) that 75% of applicants learn some Python, however they still need to take a course in their first year. New recruits are randomly assigned to one of 3 different methods of learning:

*   Instructor-led course with Commander Data in a face-to-face format

*   Remote lectures via holographic communicator with Hologram Janeway

*   Project-led course following “Data Science and Analytics with Python”[^(24)](#chapter6.xhtml_fn6_24) and “Advanced Data Science and Analytics with Python”[^(25)](#chapter6.xhtml_fn6_25)

We are interested to know if the medians of the results are the same or not, indicating that either the method of learning is not important, or it actually makes a difference. Perhaps doing practical work with quality material is better than having Commander Data trying to simplify explanations, or better than just simply having remote lectures without practicals. After having sat the courses, the students are assessed and the results are shown in [Table 6.10](#chapter6.xhtml_tbl6_10).

[Table 6.10:](#chapter6.xhtml_b6tbl6_10) Results of the different methods to learn Python for Data Science at Starfleet Academy.

| Instructor | Holographic Communicator | Project & Book |
| --- | --- | --- |
| 81.4 | 75.4 | 85.1 |
| 90.4 | 100.0 | 95.5 |
| 85.2 | 83.2 | 93.8 |
| 100.0 | 80.7 | 100.0 |
| 98.9 | 78.9 | 88.2 |
| 89.0 | 78.2 | 91.7 |
| 90.7 | 84.8 | 93.2 |

We will use the Kruskal-Wallis test, but first let us capture the data in Python:

![](images/comp06_101.jpg)

Let us look at the median for each method of learning:

![](images/comp06_102.jpg)

And now we run our statistical test:

![](images/comp06_103.jpg)

With an *H* statistic of 6.7188 and a *p*-value lower than 0.05, we reject the null hypothesis for a 95% confidence level and conclude that there are differences in the medians for the three different methods of learning.

### 6.7.5 Two-factor or Two-way ANOVA

We know how to assess the impact of one factor in a response variable over a number of groups with a one-factor ANOVA. We may also be interested in the impact of two factors on the response variable and get a sense of whether there is an interaction between the two factors in question. In those cases we need to use a two-factor ANOVA.

When the interactions are important, we need to have multiple measurements for each combination of the levels of the two factors in our analysis. Two-way ANOVA also requires that the samples at each factor level combination are normally distributed, and that the samples have a common variance. We can organise our data in a tabular form such that we have one factor in the columns and another one in the rows as show in [Table 6.11](#chapter6.xhtml_tbl6_11).

[Table 6.11:](#chapter6.xhtml_b6tbl6_11) A typical data arrangement for a two-factor ANOVA.

|  | Factor *C* |  |
| --- | --- | --- |
| Factor *R* |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
|  | Level *C*[1] | Level *C*[2] | … | Level *C*[*c*] |  |
| --- | --- | --- | --- | --- | --- |
|  | *x*[*R*[1]*C*[1]1] | *x*[*R*[1]*C*[2]1] | … | *x*[*R*[1]*C*[*c*]1] |  |
| Level *R*[1] | *x*[*R*[1]*C*[1]2] | *x*[*R*[1]*C*[2]2] | … | *x*[*R*[1]*C*[*v*]2] |  |
|  | ⋮ | ⋮ | ⋱ | ⋮ |  |
|  | *x*[*R*[1]*C*[1]*n*] | *x*[*R*[1]*C*[2]*n*] | … | *x*[*R*[1]*C*[*c*]*n*] |  |
|  | *T*[*R*[1]*C*[1]] | *T*[*R*[1]*C*[2]] | … | *T*[*R*[1]*C*[*c*]] | *T*[*R*[1]] |
|  | *x*[*R*[2]*C*[1]1] | *x*[*R*[2]*C*[2]1] | … | *x*[*R*[2]*C*[*c*]1] |  |
| Level *R*[2] | *x*[*R*[2]*C*[1]2] | *x*[*R*[2]*C*[2]2] | … | *x*[*R*[2]*C*[*c*]2] |  |
|  | ⋮ | ⋮ | ⋱ | ⋮ |  |
|  | *x*[*R*[2]*C*[1]*n*] | *x*[*R*[2]*C*[2]*n*] | … | *x*[*R*[2]*C*[*c*]*n*] |  |
|  | *T*[*R*[2]*C*[1]] | *T*[*R*[2]*C*[2]] | … | *T*[*R*[2]*C*[*c*]] | *T*[*R*[2]] |
|  | ⋱ | ⋱ | ⋱ | ⋱ |  |
|  | *x*[*R*[*r*]*C*[1]1] | *x*[*R*[*r*]*C*[2]1] | … | *x*[*R*[*r*]*C*[*c*]2] |  |
| Level *R*[*r*] | *x*[*R*[*r*]*C*[1]2] | *x*[*R*[*r*]*C*[2]2] | … | *x*[*R*[*r*]*C*[*c*]2] |  |
|  | ⋮ | ⋮ | ⋱ | ⋮ |  |
|  | *x*[*R*[*r*]*C*[1]*n*] | *x*[*R*[*r*]*C*[2]*n*] | … | *x*[*R*[*r*]*C*[*c*]*n*] |  |
|  | *T*[*R*[*r*]*C*[1]] | *T*[*R*[*r*]*C*[2]] | … | *T*[*R*[*r*]*C*[*c*]] | *T*[*R*[*r*]] |
|  | *T*[*C*[1]] | *T*[*C*[2]] | … | *T*[*C*[*c*]] | *T* |

We can denote the number of levels in the column factor as *c*, and the number of levels in the row factor as *r*. We have *N* observations, and the observation in the *rck* cell of our table is *x*[*r**c**k*], where *r* = *R*[1], *R*[2], …, *R*[*r*], *c* = *C*[1], *C*[2], …, *C*[*c*] and *k* = 1, 2, …, *n*. With this in mind, we have that $T = {\sum\limits_{r}{\sum\limits_{c}{\sum\limits_{k}x_{rck}}}}$ is the sum of all *N* = *r**c**n* observations. In the same manner we have the following sums:

$$\begin{aligned} {\sum T_{R}^{2}} & {= T_{R_{1}}^{2} + T_{R_{2}}^{2} + \cdots + T_{R_{r}}^{2},} \end{aligned}$$ (6.67)

$$\begin{aligned} {\sum T_{C}^{2}} & {= T_{C_{1}}^{2} + T_{C_{2}}^{2} + \cdots + T_{C_{c}}^{2},} \end{aligned}$$ (6.68)

$$\begin{aligned} {\sum T_{RC}^{2}} & {= T_{R_{1}C_{1}}^{2} + T_{R_{1}C_{2}}^{2} + \cdots + T_{R_{r}C_{c}}^{2}.} \end{aligned}$$ (6.69)

As with the one-factor ANOVA, we are interested in different sums of squares, and for the two-factor we have some extra ones. Let us take a look:

$$\begin{aligned} {SS_{T} =} & {{\sum\limits_{r}{\sum\limits_{c}{\sum\limits_{k}x_{rck}^{2}}}} - \frac{T^{2}}{N},} \end{aligned}$$ (6.70)

$$\begin{aligned} {SS_{R} =} & {\frac{\sum T_{R}^{2}}{nc} - \frac{T^{2}}{N},} \end{aligned}$$ (6.71)

$$\begin{aligned} {SS_{C} =} & {\frac{\sum T_{C}^{2}}{nr} - \frac{T^{2}}{N},} \end{aligned}$$ (6.72)

$$\begin{aligned} {SS_{RC} =} & {\frac{\sum T_{RC}^{2}}{n} - \frac{T^{2}}{N} - SS_{R} - SS_{C},} \end{aligned}$$ (6.73)

$$\begin{aligned} {SS_{E} =} & {SS_{T} - SS_{R} - SS_{C} - SS_{RC},} \end{aligned}$$ (6.74)

As we did in [Section 6.7.1](#chapter6.xhtml_sec6_7_1), we need to calculate mean squares quantities from the sums above, dividing by the corresponding degrees of freedom. The degrees of freedom follow this relationship: *N* − 1 = (*r* − 1) + (*c* − 1)+ (*r* − 1)(*c* − 1) + *r**c*(*n* − 1).

The logic is the same as for one-way ANOVA, and we look at the *F* distribution to assess our hypothesis. For two-way ANOVA we have the following set of null hypotheses:

*   The sample means for the first factor are all equal

*   The sample means for the second factor are all equal

*   There is no interaction between the two factors

The first and second hypotheses are equivalent to performing a one-way ANOVA for either the row or the column factor alone. We can use a table to summarise the results of a two-factor ANOVA, as shown in [Table 6.12](#chapter6.xhtml_tbl6_12).

[Table 6.12:](#chapter6.xhtml_b6tbl6_12) Table summarising the results of a two-way analysis of variance (two-way ANOVA).

| Source of Variation | Sum of Squares | Degrees of Freedom | Mean Square | F Statistic |
| --- | --- | --- | --- | --- |
| Between rows | *S**S*[*R*] | *r* − 1 | *M**S*[*R*] | $\frac{MS_{R}}{MS_{E}}$ |
| Between columns | *S**S*[*C*] | *c* − 1 | *M**S*[*C*] | $\frac{MS_{C}}{MS_{E}}$ |
| Interaction | *S**S*[*R**C*] | (*r* − 1)(*c* − 1) | *M**S*[*R**C*] | $\frac{MS_{RC}}{MS_{E}}$ |
| Residual | *S**S*[*E*] | *r**c*(*n* − 1) | *M**S*[*E*] |  |
| Total | *S**S*[*T*] | *N* − 1 |  |  |

Sometimes it is useful to look at the degree of association between an effect of a factor or an interaction, and the dependent variable. This can be thought of as a form of correlation between them, and the square of the measure can be considered as the proportion of variance in the dependent variable that is attributable to each effect. Two widely-used measures for the effect size are the eta-squared, *η*², and omega-squared, *ω*²:

$$\begin{aligned} \eta^{2} & {= \frac{SS_{effect}}{SS_{T}},} \end{aligned}$$ (6.75)

$$\begin{aligned} \omega^{2} & {= \frac{SS_{effect} - \nu_{effect}MS_{E}}{MS_{E} + SS_{T}},} \end{aligned}$$ (6.76)

where *ν*[*e**f**f**e**c**t*] is the degrees of freedom for the effect.

Let us expand on our study of Python learning among Starfleet Academy. We know that the recruits are assigned to 3 delivery methods of learning as described in [Section 6.7.4](#chapter6.xhtml_sec6_7_4): instructor, holographic communicator, and project. We are now also encouraging them to revise, and they are assigned 2 methods: mock exams and weekly quizzes. We would like to conduct a two-way ANOVA that compares the mean score for each level of delivery combined with each level of revision.

The dataset for this is available at[^(26)](#chapter6.xhtml_fn6_26) [https://doi.org/10.6084/m9.figshare.19208676.v1](https://doi.org/10.6084/m9.figshare.19208676.v1) as a comma-separated value file with the name “Python_Study_Scores.csv”. Let us read the data into a pandas dataframe:

![](images/comp06_104.jpg)

Let us look at the mean scores per delivery and revision methods. We can do this easily via a pivot table with pandas:

![](images/comp06_105.jpg)

Let us now run our two-way ANOVA. We do this with the help of a linear model as we did in [Section 6.7.1](#chapter6.xhtml_sec6_7_1):

![](images/comp06_106.jpg)

Notice that in this case our model takes into account each of the factors and the interaction:

$$\begin{aligned} {{Score} =} & {\,\beta_{0} + \beta_{d}*{Delivery} + \beta_{r}*{Revision} +} \\ & {\beta_{dr}*{Delivery}*{Revision}.} \end{aligned}$$

We can apply the same function we created in [Section 6.7.1](#chapter6.xhtml_sec6_7_1) to the resulting table from our code above, giving us information about the mean squares:

![](images/comp06_107.jpg)

For a 95% confidence level, since the *p*-values for Delivery and Revision are both less than 0.05, we can conclude that both factors have a statistically significant effect on the score, rejecting the null hypothesis that the means for each factor are all equal. We can now turn our attention to the interaction effect, with *F*(2, 54) = 4.9636 and *p* = 0.010, indicating that there is a significant interaction between the delivery and revision methods on the score obtained.

If we are interested in the effect sizes, we can apply the following function to our results table:

![](images/comp06_108.jpg)

Applying this function to the results above, will add the following columns:

![](images/comp06_109.jpg)

## 6.8 Tests as Linear Models

We have been discussing an entire zoo of statistical tests. It is useful to understand the different assumptions behind them and familiarise ourselves with the names that others use for them so that we can understand the results and interpretations for the given data. A lot of these tests can be expressed in a more familiar way. Take for instance the ANOVA test in [Section 6.7](#chapter6.xhtml_sec6_7) where we appealed to expressing the result in terms of a linear model. It turns out that many of the tests we have described can be expressed in terms of a linear model too.

### 6.8.1 Pearson and Spearman Correlations

We start with a linear model such that:

$$\begin{array}{r} {y = \beta_{0} + \beta_{1}x.} \end{array}$$ (6.77)

For the Pearson correlation, the null hypothesis corresponds to having a zero slope in our model, i.e. *H*[0]: *β*[1] = 0. We use Statsmodels instead of scipy.stats.pearson(x,y):

![](images/comp06_110.jpg)

The linear model will give you the slope, not the coefficient *r*. If you require the correlation coefficient simply scale the data by the standard deviation.

For the Spearman correlation we simply take the rank of the data and so the model is:

$$\begin{array}{r} {\text{rank}(y) = \beta_{0} + \beta_{1}\text{rank}(x).} \end{array}$$ (6.78)

Instead of using scipy.stats.spearman(x,y) we can use Statsmodels:

![](images/comp06_111.jpg)

### 6.8.2 One-sample *t*- and Wilcoxon Signed Rank Tests

In one-sample tests, we are interested in a single number. For a one-sample *t*-test we have:

$$\begin{array}{r} {y = \beta_{0},} \end{array}$$ (6.79)

and our null hypothesis corresponds to *H*[0]: *β*[0] = 0. Instead of using scipy.stats.1samp(y) we can use Statsmodels as follows:

![](images/comp06_112.jpg)

For the Wilcoxon signed rank we simply take the signed rank of the data:

$$\begin{array}{r} {\text{signed}\_\text{rank}(\text{y})\text{=}\beta_{\text{0}}.} \end{array}$$ (6.80)

This approximation is better as the number of observations is large, and good enough for *n* > 14. Instead of using scipy.stats.wilcoxon(y) we can use Statsmodels:

![](images/comp06_113.jpg)

where we have defined the following function to calculate the signed rank:

![](images/comp06_114.jpg)

### 6.8.3 Two-Sample *t*- and Mann-Whitney Tests

For two-sample tests, we are interested to know if a data point belongs to one group (0) or the other (1). We can use a dummy variable *x*[*i*] as an indicator for the group, and thus the linear model can be expressed as:

$$\begin{array}{r} {y = \beta_{0} + \beta_{1}x_{i},} \end{array}$$ (6.81)

For the two-sample independent *t*-test our null hypothesis corresponds to *H*[0]: *β*[1] = 0. Instead of using scipy.stats.ttest_ind(y1, y2) we can use Statsmodels:

![](images/comp06_115.jpg)

where group is a dummy variable for each of the two samples.

For the Mann-Whitney test we simply take the signed rank of the data:

$$\begin{array}{r} {\text{signed}\_\text{rank}(\text{y})\text{=}\beta_{\text{0}}\text{+}\beta_{\text{1}}\text{x}_{\text{i}}.} \end{array}$$ (6.82)

This approximation is better as the number of observations is large, and good enough for *n* > 11. Instead of using scipy.stats.mannwhitney(y1, y2) we can use Statsmodels to fit linear model:

![](images/comp06_116.jpg)

### 6.8.4 Paired Sample *t*- and Wilcoxon Matched Pairs Tests

When we have paired data, we are after a single number that predicts pairwise differences. Our linear model can then be written as:

$$\begin{array}{r} {y_{2} - y_{1} = \beta_{0},} \end{array}$$ (6.83)

and we can actually simplify this as *y* = *y*[2] − *y*[1]. This means that we can express this as a one-sample *t* test on the pairwise differences. Our null hypothesis is to *H*[0]: *β*[0] = 0. Instead of using scipy.stats.ttest_rel(y1, y2) we can use Statsmodels, provided we calculate diff_y2_y1=y1-y2:

![](images/comp06_117.jpg)

For the Wilcoxon matched pairs test we simply take the signed rank of the data:

$$\begin{array}{r} {\text{signed}\_\text{rank}(\text{y}_{\text{2}}\text{-y}_{\text{1}})\text{=}\beta_{\text{0}}.} \end{array}$$ (6.84)

This approximation is better as the number of observations is large, and good enough for *n* > 14. Instead of using scipy.stats.wilcoxon(y1, y2) we can use Statsmodels:

![](images/comp06_118.jpg)

### 6.8.5 One-way ANOVA and Kruskal-Wallis Test

We have seen the relationship between ANOVA and the linear model before, but we can summarise it here as follows: For one mean for each group we have a model:

$$\begin{array}{r} {y = \beta_{0} + \beta_{1}x_{1} + \cdots + \beta_{k}x_{k},} \end{array}$$ (6.85)

where *x*[*i*] are group indicators (0, 1) created as dummy variables. The null hypothesis is therefore *H*[0]: *y* = *β*[0].

Notice that when we have two groups, the test reverts to the equivalent of the independent two-sample *t*-test, and when there is one group we recover the one-sample *t*-test. We saw in [Section 6.7.1](#chapter6.xhtml_sec6_7_1) how we can use Statsmodels instead of scipy.stats.f_oneway.

In the case of the Kruskal-Wallis test we need to take the rank of the data:

$$\begin{array}{r} {\text{rank}(y) = \beta_{0} + \beta_{1}x_{1} + \cdots + \beta_{k}x_{k}.} \end{array}$$ (6.86)

Et voilà!

# 7Delightful Details – Data Visualisation

DOI: [10.1201/9781003160359-7](https://doi.org/10.1201/9781003160359-7)

When looking at answering questions for research, business decisions or simply to understand and explain things to ourselves, the tools and techniques that we have described in the previous chapters are invaluable. We are able to make sound comparisons and draw conclusions based on evidence. In many occasions, however, simply presenting a table of numbers, or the result of a statistical test and its significance, is not enough. Results are more impactful and call to action when using visual tools to bring the message home.

We mentioned briefly in [Section 1.6](#chapter1.xhtml_sec1_6) that representing data in tables may work well for some, but there is something to be said about thinking critically about the design choices that help putting across a message that we wish to convey. We are talking about telling a story and we should consider at least the what, who and how for that story to drive meaning. In this chapter we will cover some background on the importance of visual representation and design, particularly in the context of presenting statistical quantities. We will then look at how matplotlib helps us with the creation of charts, and cover some best practices when creating data visualisations.

## 7.1 Presenting Statistical Quantities

Presenting statistical information requires us not only to consider the data and the analysis we have performed (or are performing), but also our target audience. In some cases, the creation of infographics is suitable, but in general, a well-crafted visualisation with visual integrity and excellence is far more powerful. Generally speaking, data can be presented in three ways: Text, tabular or graphical form. The best method is, as always, determined by the data itself, including its format and location. We also need to consider the method of analysis used, and the message we need to convey.

A table may be more appropriate in situations where all the information requires equal attention or when we want to enable viewers to pick the data of their interest. Similarly, when referring to certain data points in a written paragraph, a table can be of help. In contrast, a graphical representation will enable viewers to have a more general overview of the data. We can use the visual elements described in the previous section to help our viewers understand the results and draw their attention to specific aspects. Let us take a look at each of the methods mentioned above.

### 7.1.1 Textual Presentation

This method of presentation is one that we are all familiar with. It conveys information in writing and where information is presented in sentences, paragraphs, sections, etc. Think of a report or an essay where we are able to provide explanations and interpretations. We need to have clarity in our writing, and this is helped by organising our thoughts into meaningful sentences.

When the statistical information to be conveyed is a few numbers, textual presentation may be suitable. Think for example of summary statistics. However, as the numbers increase, it may be more suitable to use a different kind of presentation, for instance if the message is about trends we may prefer to show a graph.

### 7.1.2 Tabular Presentation

A table is a systematic summary of statistical information organised into rows and columns. A good table is accompanied by a reference number, a title and a description of the rows and columns included. Tables are most appropriate to use when individual pieces of information are required to be presented.

A distinctive advantage of using tables is that we are able to present both quantitative and qualitative information. We are able to present data that may be difficult to show in a graph, for example by showing figures within a significant number of decimal places. They also let us present data that may be expressed in different units or dimensions in a way that summarises the data. The data in a table must be organised in a way that lets the viewer draw comparisons between different components, and therefore balance between its length and breadth is important. In this way, anyone is able to understand the data presented.

Since the data in a table receive the same importance, tables must be avoided when appealing to the viewer to select information or when emphasis is required. Using coloured tables such as heatmaps may support required emphasis, but one may argue that heatmap tables fall into the category of graphical presentation.

### 7.1.3 Graphical Presentation

The use of graphics in statistics is a combination that should be up there together with great partnerships: R2-D2 and C3-PO, Moulder and Scully, Thelma and Louise, Spock and Kirk, Batman and Robin, or peanut butter and jelly. Graphical representation lets us simplify and summarise complex information through the use of visual elements. Unlike tables, where individual pieces of information are presented, graphical representation lets us take a look at the bigger picture, letting the viewer capture trends, patterns and relationships in a faster and more concise way.

A graphical presentation for our data requires the choice of visual elements that help us understand the information encoded in them. In the next chapter we will explore a variety of graphs from line and bar charts, to scatter plots or histograms. Before we get there, there are a few things that we need to take into account to be able to choose a chart that most appropriately presents the data at hand, and the message we need to convey. Shall we take a look?

## 7.2 Can You Draw Me a Picture? – Data Visualisation

They say that a picture is worth a thousand words, and if that picture helps make better decisions it may be worth even more. Think, for example, of a recent news article you have read: There would have been one or two key numbers that are suitable to understand the issue in the article, but whenever there is more complex information to capture, our brain is better equipped at understanding patterns, differences and relationships in a visual way. Surely you can do that in words alone, but a visualisation is able to present the key information in a more compact, accessible and faster way. That does not mean that any old picture would do. We all have seen bad visualisations. This is why understanding some ideas behind design and representation comes handy when using pictures to help tell our data stories.

Data visualisation can be thought of as the representation of data using charts, text, colours, infographics and even animations. Its aim is to display simple, and complex, information to understand relationships, differences and patterns to reveal important details that help transform information into knowledge. It is important to mention that data visualisation is not the exclusive realm of designers, or for that matter of data and statistical teams. On the contrary, data visualisation can be used by anyone that requires to tell a story with data, with the aim to generate thoughts, illustrate ideas or discover meaning.

Let us look at an example. Consider the dataset available at[¹](#chapter7.xhtml_fn7_1) [https://doi.org/10.6084/m9.figshare.19221666.v3](https://doi.org/10.6084/m9.figshare.19221666.v3) as a comma-separated value file with the name “jackalope.csv”. Let us load that into a pandas dataframe and look at some descriptive statistics:

![](images/comp07_1.jpg)

We can see that we have 3 columns and 261 data observations. We can ask pandas for a description:

![](images/comp07_2.jpg)

We obtain the mean and standard deviation for the dataset in a matter of seconds. We can even ask for a correlation matrix:

![](images/comp07_3.jpg)

It is perhaps not the strongest anticorrelation and we may want to check if it is statistically significant. However, before we do any of that, let us look at a scatter plot of the data. The result is shown in [Figure 7.1](#chapter7.xhtml_fig7_1).

![](images/ch07_fig028.jpg)

[Figure 7.1:](#chapter7.xhtml_b7fig7_1) A scatter plot for the jackalope.csv dataset.

What happened there? Well, although we are able to obtain descriptive statistics and actually run statistical analysis on the data, it turns out that in this case the dataset contains a picture of a cute jackalope. Had we not looked at the data before, we could have started an extensive analysis on a dataset that makes no sense.

Furthermore, it may be that we are facing datasets whose descriptive statistics are very similar, but whose underlying distributions are very different. This is a point that is best described with the help of the so-called Anscombe's quartet. In 1973 Frank J. Anscombe presented[²](#chapter7.xhtml_fn7_2) four datasets consisting of eleven points each. They all have identical descriptive statistics, but the distributions are very different. Let us take a look at the dataset, available at[³](#chapter7.xhtml_fn7_3) [https://doi.org/10.6084/m9.figshare.19221720.v3](https://doi.org/10.6084/m9.figshare.19221720.v3) as a comma-separated value file with the name “anscombe.csv”. Let us load the data into a pandas dataframe and take a look:

![](images/comp07_4.jpg)

The data is organised in long form, with each of the four datasets identified by a letter from A to D. Let us group the data and look at the mean and standard deviations:

![](images/comp07_5.jpg)

As we can see, the mean and standard deviations are virtually the same. Let us see the correlation:

![](images/comp07_6.jpg)

Once again, the correlation coefficients are effectively indistinguishable. Should we use any of these datasets to perform a regression analysis, we would end up with the same line of best fit. You may think that is great, until you look at the graphic representation of these datasets as shown in [Figure 7.2](#chapter7.xhtml_fig7_2).

![](images/ch07_fig029.jpg)

[Figure 7.2:](#chapter7.xhtml_b7fig7_2) Anscombe's quartet. All datasets have the same summary statistics, but they have very different distributions.

Without looking at the data, we could have used a linear model to explain data that is clearly not linear, as shown for example for dataset B; or used a regression for continuous variables for something that may well be categorical, for example dataset D.

It is quite unlikely that when collecting data we end up with a pattern like the jackalope one shown in [Figure 7.1](#chapter7.xhtml_fig7_1). However, I hope you get the idea behind the importance of visualising your data. It helps us in many important things such as:

*   Record information: Answer questions, make decisions, contextualise data

*   Support reasoning: Develop and assess hypotheses, detect anomalies, find patterns

*   Communicate: Present arguments, persuade others, collaborate and find solutions.

Before we are able to run our analyses, and even before we consider what charts are best for our purposes, it is good to take a step back and consider the way our datasets are organised. Not only are we interested in cleaning and curating our data, but we may want to consider if the sets contain information that may be chronological or temporal in nature, spatial or geographical, qualitative or quantitative. It is useful to revise some type of data as this will help choose not just the best visualisation, but also the most appropriate method of analysis.

*   Nominal data: Refers to the use of names or labels in the data. For example, robot types: Astromech, Protocol droid, Cylon Centurion, Cylon “toaster”, Soong-type synthetic intelligence android-lifeform, etc. A suitable operation for this kind of data is to check for equality using = or ≠ operators

*   Ordered data: Refers to the use of natural ordering of the data in question. For example t-shirt sizes: Small, medium, large and extra large. Suitable operators include: =,≠,<,>

*   Interval data: This is data that is measured along a scale on which each point is placed at an equal distance from any other point. The location of 0 may be arbitrary. We cannot divide or multiply this data, simply add or subtract it. For example, temperature scale in centigrade, or dates.

*   Ratio data: This data has an absolute 0 and, like the interval data above, it uses continuous intervals where a ratio between different data points is available so that we are able to measure proportions. For example, counts and amounts of money in Republic credits, Mexican Pesos, Euros or Pound Sterling.

With this in mind, we can start thinking of creating impactful graphics that support the activities mentioned above and consider the type of data we have at hand. Before we do that, it is useful to consider some aspects of data representation and design. Let us have a look.

## 7.3 Design and Visual Representation

Creating a visualisation based on data requires us to think not only of the data available, but also the different visual elements that help us represent the data in a meaningful way. Design principles that help us determine what a “good” representation is should be considered and we may learn a thing of two from Edward Tufte, a leading voice in the area of information design and data visualisation. As a matter of fact, the outline of this book follows some of his ideas[⁴](#chapter7.xhtml_fn7_4). We will not do justice to the volume of work from Tufte, but we will draw some general principles that may help us in our quest to find good representations for our data and information.

Considering that we are interested in using visualisation to help our communication, we can argue that a “good” representation is one that is the most fit for our purpose for maximum benefit. Unfortunately, this means that there is not a single representation that fits all cases, and therefore we need to consider different criteria to help us get there. Tufte talks about “graphical excellence” in terms of usability. In other words, it is the representation of data that provides the user with the greatest number of ideas in the shortest time, using the least amount of ink in the smallest space. Notice that this is different from having a purely decorative image. For a data representation to be of graphical excellence it needs to offer value.

Part of that value comes from the fact that the data representation requires “visual integrity”. What Tufte talks about in this respect is almost a moral requirement, in the sense that the representation chosen should not distort the underlying data and it should not create a false impression or interpretation. For example, the dimensions used in an image should be dictated by the data itself. Any variations that happen in the representation should relate to the data itself, and not to the creative choices that we may have in the design. For instance, we should not exaggerate a rise or fall in a curve, or use arbitrary starting points in our axes. If we use legends or keys, these should be presented only when necessary and should not be distorted or ambiguous.

This brings us to the idea of “maximising the data-ink ratio” which refers to removing superfluous elements from our data representation. Extra elements such as backgrounds, 3D elements or icons may simply distract from the information we are trying to present. Data-ink is defined by Tufte as the ink that is used for the presentation of the data, the data-ink ratio is thus:

$$\begin{array}{r} {\text{Data-ink~ratio} = \frac{\text{Data-ink}}{\text{Total~ink~used}}.} \end{array}$$ (7.1)

If we remove the data-ink, our graphic loses its content. In contrast, non-data-ink is the ink that can be removed and our representation keeps its integrity. Our goal is to design a representation with the highest possible data-ink ratio.

We also need to mention the idea of “graphical elegance”. Tufte considers this not in terms of the subjective beauty of the representation, but instead on the balance between the complexity of the data and the simplicity of the design. This can be thought of as the aim of making complex data accessible. That accessibility may be best assessed by the way our brains are able to more easily perceive visual cues. In 1967 Jacque Bertin published his *Semiologie Graphique[⁵](#chapter7.xhtml_fn7_5)*, later released in an English translation, where he identified visual variables that can be manipulated to encode information. An interpretation based on these visual variables is shown in [Figure 7.3](#chapter7.xhtml_fig7_3).

![](images/ch07_fig030.jpg)

[Figure 7.3:](#chapter7.xhtml_b7fig7_3) Visual variables and their ease of perception.

An important aspect to consider when looking at the visual variables we may want to use is the fact that they are processed by our brain pre-attentively. In other words, they have an impact on us at an immediate level. We can see an example in [Figure 7.4](#chapter7.xhtml_fig7_4), where we are asked to determine how many letters “t” there are in the sequence. By presenting the information in a way that appeals to our pre-attentive perception, we can more easily see that there are 7 letters “t” in panel B. We may be able to describe pre-attentiveness as being “seen” rather than “understood”.

![](images/ch07_fig031.jpg)

[Figure 7.4:](#chapter7.xhtml_b7fig7_4) How many letters “t” are there in the sequence?

With this in mind, from [Figure 7.3](#chapter7.xhtml_fig7_3), we are able to “see” position more immediately than size, and colour hue more immediately than texture. Similarly, we perceive data points more easily than lines, and we understand differences in length more immediately than differences in area or volume. This is one of the reasons why pie charts, in particular 3D pie charts, are much maligned. We can nonetheless look at comparing areas versus comparing lengths. Take a look at [Figure 7.5](#chapter7.xhtml_fig7_5). We are presented with two circles and are asked to compare the areas. We can tell that one circle is larger than the other one, but it is not immediately obvious by how much. Instead, when we are asked to compare the length of the bars. We can still tell that one is larger than the other one, but crucially in this case we may be more easily able to tell that the larger bar is about three and a half times longer than the shorter bar.

![](images/ch07_fig032.jpg)

[Figure 7.5:](#chapter7.xhtml_b7fig7_5) Compare the area of the circles v compare the length of the bars.

Combining some of these visual variables in a way that supports graphical excellence can help with communication and usability of our visualisation. Take a look at the pictures shown in [Figure 7.6](#chapter7.xhtml_fig7_6). The use of different shapes immediately helps with distinguishing some points from others. Adding colour differences makes these points jump out of the page.

![](images/ch07_fig033.jpg)

[Figure 7.6:](#chapter7.xhtml_b7fig7_6) Combining visual variables can help our visualisations be more effective.

An effectiveness ranking of some of these visual variables is helpfully presented by Jock Mackinlay[⁶](#chapter7.xhtml_fn7_6). The rankings are given in terms of the type of data that is encoded with the visual variables. We present the rankings in [Table 7.1](#chapter7.xhtml_tbl7_1) and we can see that position is the highest ranking visual variable for quantitative, ordinal and nominal data. We can also see that length consistently outranks angle, area and volume. In other words, when presenting data, a viewer may be more easily persuaded to notice a difference in length than a difference in angle or area.

[Table 7.1:](#chapter7.xhtml_b7tbl7_1) Effectiveness ranking of perceptual tasks for different visual variables.

| Quantitative | Ordinal | Nominal |
| --- | --- | --- |
| Position | Position | Position |
| Length | Density (Color Value) | Color Hue |
| Angle | Color Saturation | Texture |
| Slope | Color Hue | Connection |
| Area | Texture | Containment |
| Volume | Connection | Density (Color Value) |
| Density (Color Value) | Containment | Color Saturation |
| Color Saturation | Length | Shape |
| Color Hue | Angle | Length |
| Texture | Slope | Angle |
| Connection | Area | Slope |
| Containment | Volume | Area |
| Shape | Shape | Volume |

Another aspect that we have not mentioned before is the textual information that accompanies a visual. The data-ink ratio principle will tell us to minimise superfluous ink. However, in many cases it is preferred, and even unavoidable, to add text to a graphic. Consideration for a suitable typeface is an important area that aids the viewer understand the graphic. We must therefore choose a typeface that makes it easy for a viewer to read short bursts of text such as a heading, bullets or other textual components. Along-side the typeface, we also need to consider the font size, text justification and even colour.

With a better understanding of the visual variables we can use to encode information, we can turn our attention to the design principles that we can use for our visualisation. Some useful visual design principles that we need to consider include:

*   Balance: How are the visual elements distributed in our visualisation? Are we using a symmetrical or an asymmetrical approach to organising the elements? Is it suitable to organise elements in a radial manner? Are the elements evenly distributed?

*   Proximity: How close are the elements that need to be consumed together? Are the elements that are close to each other related?

*   Alignment: Are the visual elements suitably aligned vertically, horizontally or diagonally? Are the more important visual elements at the top?

*   Emphasis: Are there any visual elements that need to attract more attention? Can we use proximity to bring together or isolate important elements that need to be emphasised? Is there a hierarchical order that we can exploit?

*   Contrast: Are there any differences that need to be highlighted?

*   Unity: While there are various visual elements in any visualisation, does it feel like they all work together to drive our message? Is there a unifying, harmonious theme, for example by using repetition without becoming monotonous? Are there similar colours, shapes or textures?

As many of us know, design is not a set of ready-made formulae that render perfect results. In many cases, what seems to be a simple and elegant data visualisation may have taken several iterations to be completed so as to distill the complexity into an effective visual. Be prepared to sketch multiple times including with pen and paper. The results will pay off.

## 7.4 Plotting and Visualising: Matplotlib

If we want to apply the principles above in practice, we need to find a way to help us create the graphical elements that are required to bring our data to life via a chart. There are a great number of excellent data visualisation tools, and they all have their advantages and disadvantages. Given that we have been using Python for our discussions in the implementation of statistical analysis, it makes sense to use some of the modules that are available in Python. There are some really good modules that support very nice visuals such as Seaborn, or interactivity such as Bokeh. The standard library used for plotting in Python is called matplotlib[⁷](#chapter7.xhtml_fn7_7) and if you are familiar with MATLAB there is an API called pyplot that uses similar syntax.

Matplotlib supports the object orientation used in Python, and offers a comprehensive set of tools to create static, interactive and animated visualisations. As usual, the first step is to load the module:

![](images/comp07_7.jpg)

### 7.4.1 Keep It Simple: Plotting Functions

Imagine you require to graph a simple function such as *y* = sin (*x*), and we are interested in creating a graph between −*π* ≤ *x* ≤ *π*. The first thing we require is to get the necessary data to create the plot. We can generate it with Python by creating an equally spaced vector to hold the values for *x*, and use that as an input to calculate *y*. An easy way to create the vector is to use NumPy and its linspace(a,b,n) which creates an *n*-array between the values *a* and *b*.

![](images/comp07_8.jpg)

Finally the plot of the points can be obtained as follows:

![](images/comp07_9.jpg)

We are creating a couple of objects to hold the figure and axes with the subplots method. As you can see, we can specify the size of the figure with a tuple. The show command displays all open figures. Although the command above creates the plot as required, there may be other information that we may want to include such as a suitable different line style or labels and a title.

![](images/ch07_fig034.jpg)

[Figure 7.7:](#chapter7.xhtml_b7fig7_7) Plot of the function *y* = sin (*x*) generated with matplotlib.

### 7.4.2 Line Styles and Colours

By default, the line plots created with matplotlib use solid lines with a colour palette that starts with a pale blue color. If we wanted to specify a blue, solid line we could use the following command:

![](images/comp07_10.jpg)

The third argument is a string whose first character specifies the colour, and the second the line style. The options for colours and styles are shown in [Table 7.2](#chapter7.xhtml_tbl7_2). We can also indicate the thickness of the line to be used in the plot with the linewidth argument. For example, to create a black, solid line of width 3 we issue the following command:

![](images/comp07_11.jpg)

[Table 7.2:](#chapter7.xhtml_b7tbl7_2) Colours and line styles that can be used by matplotlib.

| Colours | Styles |
| --- | --- |
| b | blue | o | circle |
| c | cyan | -. | dash dot |
| g | green | -- | dashed |
| k | black | : | dotted |
| m | magenta | + | plus |
| r | red | . | point |
| w | white | - | solid |
| y | yellow | * | star |
|  |  | x | x mark |

### 7.4.3 Titles and Labels

It is usually a very good practice to add information that tells the viewer what is being plotted as well as include a descriptive title to the figure. In matplotlib we can add labels and a title with the following methods: xlabel, ylabel and title. For our sinusoidal plot from [Section 7.4.1](#chapter7.xhtml_sec7_4_1) we want to label the axes *x* and *y* and include a title that reads: “Plot of sin (*x*) ”. We can do this with the following commands:

![](images/comp07_12.jpg)

Please note that we are able to use LaTeX style commands in the annotations, and with the help of fontsize we can dictate the size of the font for each annotation.

### 7.4.4 Grids

In some cases the addition of grids may be helpful to guide the eye of our viewers to some particular values in the plot. We can add a grid in a similar way to the creation of the plot itself:

![](images/comp07_13.jpg)

In this case we have a grey dotted line of width 0.5\. The end result of all the commands above can be seen in [Figure 7.7](#chapter7.xhtml_fig7_7).

## 7.5 Multiple Plots

Some graphics may require us to show multiple plots in the same figure. All we need to do is tell matplotlib to use the same axes. Let us create a figure that shows not only sin (*x*) but also cos (*x*). We replace the code above with the following:

![](images/comp07_14.jpg)

You can see that we have added a new parameter to our commands: label. This helps us add a label to each line so that we can include a legend:

![](images/comp07_15.jpg)

This will create a text box that provides a list of line–styles, as they appeared in the plot command, followed by the label provided. The end result can be seen in [Figure 7.8](#chapter7.xhtml_fig7_8).

![](images/ch07_fig035.jpg)

[Figure 7.8:](#chapter7.xhtml_b7fig7_8) Plot of the functions sin (*x*) and cos (*x*) generated with matplotlib.

## 7.6 Subplots

We have seen how to plot two line charts in the same axes. This is useful when a comparison between the plots needs to be highlighted. In other cases we may want to create separate figures for each plot. In this case we can exploit the fact that we are using subplots to generate our figure. The arrangement can be achieved with the subplot(m,n), where *m* and *n* define the plot array. For example, take a look at the following code:

![](images/comp07_16.jpg)

Apart from specifying the size of the overall figure, the first command contains the following syntax: subplot(2,2). This specifies that the window should be split into a 2 × 2 array. The object axs is now an array of axes, and we can refer to each one of them with relevant array notation. We can see that we have plotted the sin (*x*) and cos (*x*) functions in the first two axes, and then we added plots for *x* and *x*² to the other two.

Each of the axes in the figure has its own title, labels, legend, etc. We can add labels to the *x* axes for the bottom row of plots, and to the *y* axes of the first column of plots:

![](images/comp07_17.jpg)

In this example we are using the object-oriented syntax for matplotlib and hence the difference in some commands used in the previous section.

We can modify the range of the axes with the help of set_xlim() and set_ylim(). Here we will change the x limits for the bottom row of axes:

![](images/comp07_18.jpg)

We can flatten the axs object to run a loop over it. In this case we will add a title counting the number of axes:

![](images/comp07_19.jpg)

The end result can be seen in [Figure 7.9](#chapter7.xhtml_fig7_9).

![](images/ch07_fig036.jpg)

[Figure 7.9:](#chapter7.xhtml_b7fig7_9) Subplots can also be created with matplotlib. Each subplot can be given its own labels, grids, titles, etc.

## 7.7 Plotting Surfaces

We can also use matplotlib to create graphs in three dimensions. We refer to these graphs as surfaces and they are defined by a function *z* = *f*(*x*, *y*). We need to specify the fact that we need to plot this in a 3d projection as follows:

![](images/comp07_20.jpg)

We also require to consider the range of values for the *x* and *y* variables. In this case we are going to use an interval [−5, 5] for both of them. We will use this information to create a grid that contains each of the pairs given by the *x* and *y* values. Let us consider a spacing of 0.25 between points; we can therefore calculate *x* and *y* as:

![](images/comp07_21.jpg)

and our grid can be calculated with the NumPy command meshgrid:

![](images/comp07_22.jpg)

We can check that the new arrays generated are two-dimensional:

![](images/comp07_23.jpg)

We are now able to evaluate our surface. Let us look at the following function:

$$\begin{array}{r} {f(x,y) = \exp\left( {- x^{2} - y^{2}} \right).} \end{array}$$ (7.2)

This is a Gaussian function in 3D. In Python we can calculate this as follows:

![](images/comp07_24.jpg)

We create our surface as follows:

![](images/comp07_25.jpg)

Notice that we are importing the cm module which contains colour maps that provide us with colour palettes for our graphs. In [Table 7.3](#chapter7.xhtml_tbl7_3) we have the names of the colour maps available in matplotlib.

[Table 7.3:](#chapter7.xhtml_b7tbl7_3) Names of colormaps available in matplotlib.

| Sequential | Sequential 2 | Diverging | Qualitative | Miscellaneous | Cyclic |
| --- | --- | --- | --- | --- | --- |
| Greys | binary | PiYG | Pastel1 | flag | twilight |
| Purples | gist_yarg | PRGn | Pastel2 | prism | twilight_shifted |
| Blues | gist_gray | BrBG | Paired | ocean | hsv |
| Greens | gray | PuOr | Accent | gist_earth |  |
| Uranges | bone | RdGy | Dark2 | terrain |  |
| Reds | pink | RdBu | Setl | gist_stern |  |
| YIOrBr | spring | RoYIBu | Set2 | gnuplot |  |
| YOrRd | summer | RaYIGn | Set3 | gnuplot2 |  |
| OrRd | autumn | Spectral | tab10 | CMRmap |  |
| PuRd | winter | coolwarm | tab20 | cubehelix |  |
| RdPu | cool | bwr | tab20b | brg |  |
| BuPu | Wistia | seismic | tab20c | gist_rainbow |  |
| GnBu | hot |  |  | rainbow |  |
| PuBu | afmhot |  |  | jet |  |
| Y GnBu | gist_heat |  |  | turoo |  |
| PuBuGn | copper |  |  | nipy_spectral |  |
| BuGn |  |  |  | gist_ncar |  |

Let us now add a colour bar to aid with reading the values plotted and include some labels. The result can be seen in [Figure 7.10](#chapter7.xhtml_fig7_10).

![](images/comp07_26.jpg)![](images/ch07_fig037.jpg)

[Figure 7.10:](#chapter7.xhtml_b7fig7_10) A surface plot obtained with the plot_surface command. Please note that this requires the generation of a grid with the command meshgrid.

## 7.8 Data Visualisation – Best Practices

With the knowledge we now have regarding design, visual variables, perception and even matplotlib, we are in a better position to consider more specific points about widely used charts and when they are best suited. We close this chapter with some best practices that will make our work more impactful.

Visual cues are all around us, and visual communication permeates every aspect of our lives. With so much information presented to us, we may end up becoming blind to the messages encoded in graphics, rendering them ineffective and even forgettable. It is our aim to make decisions that make our data visualisation simple and effective carriers of information. The following areas can help set the scene for this:

*   **If content is King, context is Queen**: Assuming that you have identified a suitable source of reliable data, and it is ready to be used for analysis, you can embark on extracting useful information from it. Your content is ready and without it there is no message. However, it is also important to take into account the overall background of that information, setting the arena for it to become knowledge and drive action. Context is therefore Queen: An equal companion to content

*   **Message clarity for the appropriate audience**: We have mentioned that data visualisation communicates. If so, what is the message that you need to convey and what is the goal of the visualisation? That clarification can be sharpened by considering who the intended audience for the visualisation is. One thing that I find useful is to think about what the viewer is trying to achieve when presented with the graphic, and take into account the questions they may care about. It is sometimes useful to direct the query to them in the first place. In that way you are more likely to create a visualisation that addresses their needs

*   **Choose a suitable visual**: This is easier said than done, but in order to be effective in communicating with a visual, we need to make sure that we are selecting a display that is appropriate for the type of data we need to present. We also need to consider if the audience may be familiar with the graphics we use, particularly if we use complex visualisations. We also need to ensure that the graphical representations we create have integrity in the sense discussed in [Section 7.3](#chapter7.xhtml_sec7_3). It is important that from the first moment the viewer looks at the visual they get an accurate portrayal of the data. Consider what it is that you are showing:

    *   Comparison: Use bar charts, column charts, line charts, tables or heat maps

    *   Relationship: Use a scatter plot or a bubble chart

    *   Composition and structure: Use stacked bars or pie charts

    *   Distribution: Use histograms, box plots, scatter plots or area charts

*   **Simplicity is best**: This is a case where the cliché of “less is more” is definitely true. A simple graphic is much more effective than one that has a lot of clutter. Make sure that you include scales and labels on axes. However, you may not need labels in every single data point or every bar in a chart. Are you using a colour palette that is effective in communicating your message and are they accessible to a wide range of viewers? Include only the necessary data and if appropriate add a succinct title

*   **Iterate and sketch**: A good, effective visualisation may require you to consider different designs, and you should be prepared to take an iterative approach to the task. Sketching your ideas may help bring better, more polished designs that communicate better.

# 8Dazzling Data Designs – Creating Charts

DOI: [10.1201/9781003160359-8](https://doi.org/10.1201/9781003160359-8)

R2-D2 and C3-PO, Spock and Kirk, Eddie and Patsy, Tom and Jerry… I am sure you can think of many other famous couples, and in [Chapter 7](#chapter7.xhtml) we added to the list the amazing pairing of statistical analysis and data visualisation. They go so well with one another that it is almost impossible to think of any statistical analysis that does not rely on the use of graphics to explore, explain and exhort. In many cases, we are so used to certain charts, that we need no further instruction on how to read the information in them. Nonetheless, when we are trying to paint a picture with our data, it is useful to remind ourselves of what kind of data we are able to present with each of them, but also consider which chart may aid our data story better.

## 8.1 What Is the Right Visualisaton for Me?

Dazzling data designs can be created more easily when we consider the general aim of some of the charts we know and love. In a simplified manner, we can think of several aims for our visualisations. In [Table 8.1](#chapter8.xhtml_tbl8_1) we show some of the questions and aims that we may have for our graphics, while taking into account the type of data needed for each. The following are typical use cases:

[Table 8.1:](#chapter8.xhtml_b8tbl8_1) Given the question of interest, and the type of data provided, this table provides guidance on the most appropriate chart to use.

| Question | Aim | Data Types | Chart |
| --- | --- | --- | --- |
| How is the data distributed? | Distribution | 1 Continuous | Histogram, Box plot, Violin plot |
| How often does each value appear? | Comparison | 1 Categorical | Bar chart, Pie chart |
| How do the parts relate to the whole? | Composition | 1 Categorical | Bar chart, Stacked bar chart |
| Is there a trend or pattern? | Trend | 1 Continuous & 1 Ordinal | Line chart, Area chart |
| Is there a correlation between variables? | Relationship | 2 Continuous | Scatterplot, Bubble chart |
| How often do certain values occur? | Comparison | 2 Categorical | Heatmap |
| Are the distributions similar in each grouping? | Distribution & Comparison | 1 Continuous & 1 Categorical | Small multiples of 1 continuous with a categorical encoding (e.g. colour) |

1.  **Distribution**: We are interested to use charts that show us how items are distributed to different parts. Some charts that are useful for this are line charts, histograms and scatter plots.

2.  **Relationship**: A typical use of statistics is to show the relationship between variables. Scatter plots or bubble charts are great choices for this.

3.  **Trend**: Sometimes we need to indicate the direction or tendency of our data over a period of time or over an ordered progression. Line charts or bar charts as well as area charts can help.

4.  **Comparison**: We can use visualisations to compare 2 or more variables. Items can be compared with the use if bar charts, heatmaps, pie charts. If we need to compare different partitions of our dataset we can use small multiples.

5.  **Composition**: Sometimes we are interested to find out how the whole is composed of different parts. A typical example of this is a pie chart. Area charts and stacked bar charts are also good for this aim.

Following these general guidelines will help you create your dazzling data designs that will inform, persuade and delight. They will help you choose the most appropriate visualisation to use, and save you a lot of time. For example, if you have data that changes over time, a line chart is a good solution. If you have more than one variable over the same period of time, you can present multiple lines in the same graphic. In the case where you need to emphasise how the values rise and fall you may want to experiment using an area chart.

For comparisons, a bar chart works really well in the vast majority of cases. Not only is it a chart that needs no explanation, but also uses length as the visual encoding for the comparison, making it really easy for your viewer to understand. If the comparison is over groups of data you can use grouped or stacked bar charts.

To show parts of a whole or talk about proportions, consider using bar charts, stacked bar charts or even pie or donut charts. Remember that areas and angles are more difficult to discern than length, and if you have many parts to show, a pie chart may get too busy.

If what you want to show is a distribution, a histogram or a box plot may be the best choice. Scatter plots let us present a large number of values and display the trend. If you have three variables to encode, a bubble chart lets us encode the third variable in the size of the marker. We will cover each of these choices in more detail later on in this chapter. Before we do that, let us talk about available Python tools that can help us in our task

## 8.2 Data Visualisation and Python

The next thing to consider for creating our data visualisation master pieces is what tools we have at our disposal. There are several options and since this is a book based on Python, we will mention a couple of tools you may want to explore. In the previous chapter we have already talked about matplotlib as the standard module for data visualisation. There are other options and we will briefly introduce them here. We will start with the visualisation capabilities of pandas, making this a really well-rounded module for end-to-end data analysis. We will also introduce a couple of widely-used libraries: Seaborn, Bokeh and Plotly. Later in the chapter we will address the creation of the charts mentioned above using these tools.

### 8.2.1 Data Visualisation with Pandas

We know that pandas is an excellent companion to manage data structures and data analysis. In Section ?? we covered how pandas can help us make our data analysis much simpler by using series and dataframes. In turn, these objects let us carry out data exploration with the use of various methods. One important method that is part of these objects is the plot, which is a wrapper on the plot methods from matplotlib's pyplot. In other words, we can apply this method directly to series or dataframes to create visualisations for the information contained in the objects.

This means that we can employ similar syntax to that of matplotlib, but apply it directly to the objects. Consider creating the following dataframe based on some random data generated with NumPy. We name the columns in our dataframe A and B and use the cumsum method to find the cumulative sum over each column:

![](images/comp08_1.jpg)

We can now apply our knowledge of pandas to describe the data and look at some potentially useful information. In this case, we are interested in creating a line plot to visualise the cumulative sum for each column. We can easily do this as follows:

![](images/comp08_2.jpg)

Note that we are using the plot method for the pandas dataframe, and we are passing arguments to determine the style of each line. We also add a title to the plot. The styling follows the same syntax discussed in [7.4.2](#chapter7.xhtml_sec7_4_2). The result can be seen in [Figure 8.1](#chapter8.xhtml_fig8_1).

![](images/ch08_fig038.jpg)

[Figure 8.1:](#chapter8.xhtml_b8fig8_1) Time series plot created with pandas.

As you can see, it is very straightforward to create a line plot. The same philosophy can be used for other charts, and all we need to do is to specify the kind of chart we are interested in with the kind parameter, including:

*   Bar plots: ’bar’ or ’barh’

*   Histograms: ’hist’

*   Boxplots: ’box’

*   Area plots: ’area’

*   Scatter plots: ’scatter’

*   Pie charts: ’pie’

We will look at each of these separately in the following pages.

### 8.2.2 Seaborn

Creating plots with matplotlib, or pandas for that matter, seems to be enough, so why use other libraries? The answer to that may become clear when you try to create visualisations that are more than a pair of axes and a few lines or bars. Things can get a very complex, very quickly. Michael Waskom introduced seaborn[¹](#chapter8.xhtml_fn8_1) as a way to simplify some of those complexities via a high-level interface to matplotlib, with close integration to pandas data structures.

Seaborn understands statistical analysis and this makes it easier to create visualisations that need to communicate statistical results from scratch. Furthermore, the library automatically maps data values to visual attributes such as style, colour and size. It also adds informative labels such as axis names and legends. To use Seaborn all you need to do is install the library, and import it as follows:

![](images/comp08_3.jpg)

You may find that the standard alias or abbreviation for the library is sns. It is said that the alias was proposed by Waskom as a tribute to the fictional character Samuel Norman Seaborn from the TV show The West Wing, played by Rob Lowe for four seasons.

In Seaborn we can specify the dataframe where our data is stored, and operate on the entire object. We can use the columns in the dataset to provide encodings for different attributes such as colour, hue, size, etc. We can re-create the plot from the previous section as follows:

![](images/comp08_4.jpg)

Note that we are specifying a theme for our plot and Seaborn gives us some beautiful styles for our plots. Here we are using one that automatically adds grids for our axes. The line plots are created with the lineplot function and we specify the data to be plotted with the data parameter; you can see that we are also adding a palette to be used and the line width for our graph. Finally, we use the set method to include a title. The end result can be seen in [Figure 8.2](#chapter8.xhtml_fig8_2).

![](images/ch08_fig039.jpg)

[Figure 8.2:](#chapter8.xhtml_b8fig8_2) Time series plot created with Bokeh.

### 8.2.3 Bokeh

Sometimes it is useful to provide our viewers not only with a chart, but also enable them to interact with it. One tool that lets us do that is Bokeh. Bokeh[²](#chapter8.xhtml_fn8_2) is a powerful and versatile library with concise syntax to create interactive graphics over large or streaming datasets. The name of the library is taken from the term *bokeh* used in photography, in turn derived from the Japanese word 暈け/ ボケ meaning “blur”. It refers to the aesthetic quality of the blur produced in images with parts that are out-of-focus.

The rendering in Bokeh is done directly in HTML and JavaScript. This means that we can extend our creations by adding custom JavaScript. After installing Bokeh in your machine you can call import the following:

![](images/comp08_5.jpg)

The code above assumes we are working on a Jupyter notebook. That is why we are importing the output_notebook function. If you are working on a script, you will probably be better sending the output to a file and you will instead need to import the following:

![](images/comp08_6.jpg)

Note that in the code above we are sending the output to an HTML file with the name myfilename.html.

For us to reproduce the cumulative sum plot from [Section 8.2.1](#chapter8.xhtml_sec8_2_1) we are adding a column to our cm dataframe to serve as the values for the *x*-axis:

![](images/comp08_7.jpg)

We are doing this so that we can use the dataframe as a source of data for Bokeh. This will become clearer when we start creating our chart.

The following code creates a Bokeh figure with a given title. We then add different elements to our chart, in this case two lines with data coming from our cm dataframe:

![](images/comp08_8.jpg)

We are passing the names of the columns inside the dataframe to the parameters for x and y, indicating the dataframe in the source parameter. In the third code line we are changing the colour and line style. Finally, we indicate to Bokeh where to place the legend with the information given to legend_label for each of the lines. [Figure 8.3](#chapter8.xhtml_fig8_3) shows the chart created. In your notebook or HTML page you will see a menu that lets you interact with the chart by panning and zooming and even a way to export your chart.

![](images/ch08_fig040.jpg)

[Figure 8.3:](#chapter8.xhtml_b8fig8_3) Time series plot created with seaborn.

### 8.2.4 Plotly

Another great tool to create interactive plots is Plotly[³](#chapter8.xhtml_fn8_3). The API is provided by Plotly, a company headquartered in Quebec, Canada, and offers a number of open-source and enterprise products. Their JavaScript library called Plotly.js is offered as open-source and it powers Plotly.py for Python. They also support other programming languages such as R, MATLAB, Julia, etc.

We will assume that you are using a Jupyter notebook to create your Plotly charts. We will be using the Plotly Express module, which provides functions that let us create entire figures in a simple way. Plotly Express is part of the full Plotly library, and is a good starting point to use Plotly.

After installing Plotly you can import Plotly Express as follows:

![](images/comp08_9.jpg)

We will be using the original dataframe for our cumulative sum. We can re-create the chart from [Section 8.2](#chapter8.xhtml_sec8_2) as follows:

![](images/comp08_10.jpg)

The result will be an interactive chart similar to the one shown in [Figure 8.4](#chapter8.xhtml_fig8_4). In your Jupyter notebook you will also find some controls to interact with the plot, letting you pan, zoom, autoscale and export the chart.

![](images/ch08_fig041.jpg)

[Figure 8.4:](#chapter8.xhtml_b8fig8_4) Time series plot created with Plotly.

Note that Plotly has automatically added a legend and placed it outside the plot area. It also added labels to the axes and has rendered the plot in a nice looking theme. You can also see that hovering on top of the line gives us information about that part of the plot.

## 8.3 Scatter Plot

A scatter plot displays the values of two different variables as individual points. The data for each point is represented along the horizontal and vertical axes of our chart. The main use of a scatter plot is to show the relationship of two numeric variables given by the pattern that emerges from the position of the individual data points.

In [Section 6.4](#chapter6.xhtml_sec6_4) we used some cities data to take a look at measuring correlation. That dataset is available at[⁴](#chapter8.xhtml_fn8_4) [https://doi.org/10.6084/m9.figshare.14657391.v1](https://doi.org/10.6084/m9.figshare.14657391.v1) as a comma-separated value file with the name “GLA_World_Cities_2016.csv”. Let us start by creating a simple scatter plot of the population of a city versus its approximate radius. Let us create the plot first with matplotlib:

![](images/comp08_11.jpg)

The result can be seen in [Figure 8.5](#chapter8.xhtml_fig8_5). The position of each dot on the horizontal and vertical axes indicates the value of each of the two variables in question. We can use the plot to visually assess the relationship between the variables. We are using the attribute s as the size of the dots in the scatterplot.

![](images/ch08_fig042.jpg)

[Figure 8.5:](#chapter8.xhtml_b8fig8_5) Scatterplot of city population versus its approximate radius size. The plot was created with matplotlib.

We may want to encode other information in the scatterplot, for example, capture the classification for the size of the city, i.e. Mega, Large, Medium or Small. We can map the categories into a colour map and use this to present the information as the colour of the dot in the scatter plot:

![](images/comp08_12.jpg)

We are colouring Mega with red, Large with blue, Medium with green and Small with black.

Let us now create the plot with this new information using pandas with the help of the scatter method. In this case we are using the mapping above as the value passed to the c attribute, which manages the colour of the marker. The result can be seen in [Figure 8.6](#chapter8.xhtml_fig8_6).

![](images/comp08_13.jpg)![](images/ch08_fig043.jpg)

[Figure 8.6:](#chapter8.xhtml_b8fig8_6) Scatterplot of city population versus its approximate radius size, the colour is given by the city size category in the dataset. The plot was created with pandas.

In the example above we have not added a legend to clarify what each colour means. This is not a good thing as we want our plot to communicate effectively. We can write some code to create the legend or we can use other visualisation tools that simplify the work for us. Let us take a look at embedding the category of the city in the colour of the marker, and furthermore embed yet another property in the size of the marker. This is sometimes referred to as a bubble chart. We will use Seaborn to create the plot. In this case we need to use the scatterplot method.

![](images/comp08_14.jpg)

Here, the colour of the markers is managed by the hue property, and we are using the column City Size for this purpose. In case the markers overlap, we are using a transparency of 0.8 given by the alpha parameter. Finally, the size of the bubbles is given by the People per dwelling column in the dataset and we pass a tuple that manages the minimum and maximum sizes for the bubbles. The end result can be seen in [Figure 8.7](#chapter8.xhtml_fig8_7). Please note that the legends are automatically generated for us.

![](images/ch08_fig044.jpg)

[Figure 8.7:](#chapter8.xhtml_b8fig8_7) Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Seaborn.

In Bokeh the scatter plot can be reproduced as follows: To make the code a bit more readable, we first create some arrays with the information to be used in the plot:

![](images/comp08_15.jpg)

We can now pass these objects to the scatter method. Note that we are passing the array called s as the size of the markers, and using the colours mapping created for the pandas example. The result can be seen in [Figure 8.8](#chapter8.xhtml_fig8_8).

![](images/comp08_16.jpg)![](images/ch08_fig045.jpg)

[Figure 8.8:](#chapter8.xhtml_b8fig8_8) Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Bokeh.

The solution above looks good, but it still leaves us with some work to do with the legends and the colour mapping. A great solution to this is the plotting backend provided by Pandas Bokeh[⁵](#chapter8.xhtml_fn8_5), providing support for pandas dataframes. Let us first import the library:

![](images/comp08_17.jpg)

We now create a new column to hold the sizes of the markers based on the People per dwelling column:

![](images/comp08_18.jpg)

We can now use the plot_bokeh method for the pandas dataframe to create our scatter plot.

![](images/comp08_19.jpg)![](images/ch08_fig046.jpg)

Figure 8.9: Bubble chart of city population versus its approximate radius size, the colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Bokeh using the Pandas Bokeh backend.

As you can see we have the best of both worlds, a simple way of creating a scatter plot and the interactivity provided by Bokeh.

Finally, let us create the scatter plot with the help of Plotly. In this case we call the scatter method of Plotly Express. The result is shown in [Figure 8.10](#chapter8.xhtml_fig8_10).

![](images/comp08_20.jpg)![](images/ch08_fig047.jpg)

[Figure 8.10:](#chapter8.xhtml_b8fig8_10) Bubble chart of city population versus its approximate radius size. The colour is given by the city size category in the dataset, and the marker size by the people per dwelling. The plot was created with Plotly.

## 8.4 Line Chart

A line chart is exactly what it sounds like: It is a plot that uses connected line segments, organised from left to right, to show changes in a given value. The variable shown in the horizontal axis is continuous, providing meaning to the connection between segments. A typical case is time. It is important to ensure that the intervals of the continuous variable in the horizontal axis are regular or equally distributed. The values in the vertical axis represent a metric of interest across the continuous progression.

Since a line chart emphasises the changes in the values of the variable shown in the vertical axis as a function of the variable shown in the horizontal one, this can be used to find patterns in that change. A good example is the result of a regression analysis, where a line of best fit can be shown together with a scatter plot of the data in question.

The examples discussed in [Section 8.2](#chapter8.xhtml_sec8_2) when talking about the different visualisation packages used in this chapter are all line charts. We will therefore avoid repetition and simply encourage you to refer to that section to see how to create line charts. In summary we have the following commands for creating line plots with the libraries we are exploring in this book:

*   Matplotlib: Use the plot method of pyplot

*   Pandas: Use the plot method of the DataFrame object

*   Seaborn: Use the lineplot method of seaborn

*   Bokeh: Use the line method of the figure object

*   Plotly: Use the line method of plotly.express

However, we will show a nice feature of Seaborn to plot regression lines out of the box. For this matter we will use the “jackalope.csv” dataset from [Section 7.2](#chapter7.xhtml_sec7_2). We will be using the jointplot method that lets us combine different plots in a simple manner. We need to provide the kind of plot to draw; the options include:

*   ’scatter’ for a scatter plot

*   ’kde’ for a kernel density estimate

*   ’hist’ for a histogram

*   ’hex for a hexbin plot

*   ’reg’ for a regression line

*   ’resid’ for a residuals plot

As mentioned above, we are interested in creating a regression line given the observation. We first read the data into a pandas dataframe and then create the plot:

![](images/comp08_21.jpg)

Note that we are plotting the values of *x* and *y* in the dataset contained in the dataframe df and request a regression plot with the kind=’reg’ parameter. The result contains a scatter plot plus marginal histograms and a regression line including a confidence interval. The result is in [Figure 8.11](#chapter8.xhtml_fig8_11).

![](images/ch08_fig048.jpg)

[Figure 8.11:](#chapter8.xhtml_b8fig8_11) A scatter plot for the jackalope.csvdataset including a regression line and marginal histograms created with the jointplot method of Seaborn.

## 8.5 Bar Chart

In many situations it is necessary to compare values for different categories. As we know from the discussion on perception and visual representation in [Section 7.3](#chapter7.xhtml_sec7_3), we are better at distinguishing differences in length than other encodings. In a bar chart the comparison between different categories uses the length of each bar, and this can be done either horizontally or vertically.

Let us continue working with the data from the “GLA_World_Cities_2016.csv” file. We are interested in comparing the total population of the cities contained in the data by country. We first create a dataframe with the information grouped by country:

![](images/comp08_22.jpg)

We can now use this dataframe, indexed by country, to create a bar chart with matplotlib as follows:

![](images/comp08_23.jpg)

The result can be seen in [Figure 8.12](#chapter8.xhtml_fig8_12). Note that we are using the index of the grouped dataframe for the horizontal axis, whereas the height is given by the population column of the grouped dataframe. We also specify the colour and the edge line for all the bars.

![](images/ch08_fig049.jpg)

[Figure 8.12:](#chapter8.xhtml_b8fig8_12) A bar chart for the total population per country for the cities contained in our dataset. The plot was created with matplotlib.

Let us re-create the same plot but this time using the methods of the pandas dataframe itself:

![](images/comp08_24.jpg)

With the help of the plot method of the dataframe we create a horizontal bar chart (kind=’barh’), and we specify that the labels are rotated by 45 degrees.

Sometimes it is important to represent multiple types of data in a single bar, breaking down a given category (shown in one of the axes) into different parts. In these situations we can use a stacked bar chart where each bar is segmented into the components of the subcategory shown in the graph.

![](images/ch08_fig050.jpg)

Figure 8.13: A horizontal bar chart for the total population per country for the cities contained in our dataset. The plot was created with pandas.

For example, we may want to look at the population per country in the cities contained in the dataset as above, but we are interested in looking at how each of the city size categories contribute to each population. We can do this with the help of groupby in pandas:

![](images/comp08_25.jpg)

In the code above, we are asking pandas to unstack the dataframe, so that we can use the full dataframe to create our stacked bar chart as follows:

![](images/comp08_26.jpg)

In this case we use the property stacked=True to create a stacked bar chart. The result of the code above is shown in [Figure 8.14](#chapter8.xhtml_fig8_14). We can create a column chart with stacked=False where the bars will be shown side by side. This can be useful for comparisons within each category.

![](images/ch08_fig051.jpg)

[Figure 8.14:](#chapter8.xhtml_b8fig8_14) A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with pandas.

Let us create a column chart with Seaborn:

![](images/comp08_27.jpg)

Since Seaborn is geared towards statistical plotting it creates by default a plot for the mean of the values. We can change the default and instead in get a total. This is why we use the estimator=sum parameter. We are removing the confidence interval with ci=None. Note that we are not required to use pandas to group the data first. Finally, we can orient the plot by placing the categorical variable in either the x or y parameter. The result can be seen in [Figure 8.15](#chapter8.xhtml_fig8_15)

![](images/ch08_fig052.jpg)

[Figure 8.15:](#chapter8.xhtml_b8fig8_15) A column bar for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Seaborn.

It is also possible to flatten the grouped dataframe and use it to create our plot. Let us do that and use Pandas Bokeh to create our chart.

![](images/comp08_28.jpg)![](images/ch08_fig053.jpg)

Figure 8.16: A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Pandas Bokeh.

Finally, let us create a stacked bar chart using Plotly using the popf dataframe created above. The result is shown in [Figure 8.17](#chapter8.xhtml_fig8_17).

![](images/comp08_29.jpg)![](images/ch08_fig054.jpg)

[Figure 8.17:](#chapter8.xhtml_b8fig8_17) A stacked bar chart for the total population per country for the cities contained in our dataset categorised by city size. The plot was created with Plotly.

## 8.6 Pie Chart

An alternative to a bar chart to show comparison between values is the pie chart. A pie chart is a circular chart that reflects the proportion of different data groups or categories. Instead of showing the actual value (as in the bar chart), a pie chart shows the percentage contribution as a part of the whole. Since this is a circular chart, there are no horizontal or vertical axes, and instead we show the proportion with the help of an angle.

As you may recall from our discussion on perception and visual representation in [Section 7.3](#chapter7.xhtml_sec7_3), we know that it is easier to visualise differences in length and differences in area. This is one of the reasons why sometimes bar charts are preferred to the use of pie charts, particularly on occasions where the distinction between segments in the pie chart are close to each other. Consider the data shown in [Table 8.2](#chapter8.xhtml_tbl8_2).

[Table 8.2:](#chapter8.xhtml_b8tbl8_2) A table of values to create a pie chart and compare to a bar chart.

| Category | Value |
| --- | --- |
| A | 10 |
| B | 11 |
| C | 12 |
| D | 13 |
| E | 11 |
| F | 12 |
| G | 14 |

Let us put the data above in a pandas dataframe.

![](images/comp08_30.jpg)

We now calculate a percentage of the total for each entry:

![](images/comp08_31.jpg)

Let us create a pie chart with this information:

![](images/comp08_32.jpg)

We are using the pie method in matplotlib to plot the percentage column calculated before and labelling the segments with the corresponding category. The startangle parameter determines where we start drawing the pie. The result can be seen in the top part of [Figure 8.18](#chapter8.xhtml_fig8_18).

![](images/ch08_fig055.jpg)

[Figure 8.18:](#chapter8.xhtml_b8fig8_18) Top: A pie chart of the information shown in [Table 8.2](#chapter8.xhtml_tbl8_2). The segments are very similar in size and it is difficult to distinguish them. Bottom: A bar chart of the same data.

The segments are so similar in size that it is difficult to distinguish which may be larger or even which are actually the same. We may have to add legends to support our viewers, but this implies altering the data-ink ratio of our chart. If the segments shown are more obviously different in size from each other, a pie chart is great. However, as we have seen in the example above, we may be asking for extra cognitive power from our viewers. This gets much worse as we add more and more segments to the pie, making it impossible to read. These are some of the reasons why there are some detractors to the use of pie charts.

Instead, let's see what happens when we create a bar chart with the same data as shown at the bottom of [Figure 8.18](#chapter8.xhtml_fig8_18). First, we may be able to use the actual values rather than a percentage. Second, the length of the bars can be easily compared with each other, and it is immediately obvious to see which one is the longest.

A compromise between the compactness of a pie chart, and the readability of a bar chart is a donut chart. It is a pie chart with its centre cut out. This is a simple change, but it helps avoid confusion with the area or angle perception issues of the pie chart. Let us create a donut chart of the data in [Table 8.2](#chapter8.xhtml_tbl8_2) with pandas:

![](images/comp08_33.jpg)

We are able to take the centre our with the wedgeprops property where the width indicates the width of the segments in the donut. In this case we are also adding labels for the percentage value of each segment and indicate the format to be used. Finally, we take out the legend as it is not necessary. The plot can be seen in [Figure 8.19](#chapter8.xhtml_fig8_19).

![](images/ch08_fig056.jpg)

[Figure 8.19:](#chapter8.xhtml_b8fig8_19) A donut chart of the data from [Table 8.2](#chapter8.xhtml_tbl8_2) created with pandas.

With Pandas Bokeh we can recreate the pie chart as follows:

![](images/comp08_34.jpg)

Whereas in Plotly we can draw the same graph with:

![](images/comp08_35.jpg)

Since the plots obtained with Bokeh and Plotly are very similar to the one obtained with matplotlib we are not showing them here. Please note that Seaborn relies on matplotlib to create pie charts so we are also skipping that. All in all, pie charts are recommended to be used only in cases where there is no confusion, and in general you are better off using a bar chart. One thing you should definitely avoid is to use 3D pie charts or exploding pies, even if for comedic effects!

## 8.7 Histogram

We have been talking extensively about the distribution of data and how important it is when thinking about statistical tests. In [Chapter 5](#chapter5.xhtml) we cover a few of the most important probability distributions and in their shape is a distinctive feature for each of them. When thinking of data points, we often need to consider how they are distributed and one way to represent this distribution is through a histogram.

A histogram is similar to a bar chart in the sense that we use rectangular shapes to construct our representation. In a histogram we use the length of the rectangle to represent the frequency of an observation, or a set of observations, in an interval. The base of each rectangle represents the class interval or bin. Note that the shape of the histogram depends on the number of class intervals or bins we use. The rectangles in a histogram are presented right next to each other. Throughout [Chapter 5](#chapter5.xhtml) we used histograms to show the shape of various probability distributions.

Let us start by looking at how to build a histogram with matplotlib. We are going to be using the cars dataset we encountered in [Chapter 4](#chapter4.xhtml) and available[⁶](#chapter8.xhtml_fn8_6) at [https://doi.org/10.6084/m9.figshare.3122005.v1](https://doi.org/10.6084/m9.figshare.3122005.v1). We will create a histogram of the miles per gallon variable:

![](images/comp08_36.jpg)

We are using hist to create the histogram and we provide the number of bins with the bins parameter; here we have 15 bins. The histogram generated by the code above can be seen in [Figure 8.20](#chapter8.xhtml_fig8_20). You can try changing this number and see what happens to your histogram. The default is 10.

![](images/ch08_fig057.jpg)

[Figure 8.20:](#chapter8.xhtml_b8fig8_20) A histogram of the miles per gallon variable in the cars dataset. The chart is created with matplotlib.

We may want to look at the distribution of our variable cut by a different feature. For instance, we may need to look at the histogram for automatic and manual transmission given by the variable am:

![](images/comp08_37.jpg)

We can use these dataframes to create our histograms. We are going to be using the hist method of the pandas dataframes:

![](images/comp08_38.jpg)

We are using the default bins (i.e. 10) and we are also adding a suitable legend to our plot so that we can distinguish the automatic from the manual data. The plot is shown in [Figure 8.21](#chapter8.xhtml_fig8_21).

![](images/ch08_fig058.jpg)

[Figure 8.21:](#chapter8.xhtml_b8fig8_21) Histogram of the miles per gallon as a function of the type of transmission. The chart is created with pandas.

Seaborn can make the task a bit easier with histplot as we can pass the hue parameter to separate the automatic and manual histograms. Let us take a look:

![](images/comp08_39.jpg)

The result is shown in [Figure 8.22](#chapter8.xhtml_fig8_22). Notice that we are also requesting Seaborn to plot a kernel density estimate (KDE) with kde=True. This is a representation of the data using a continuous probability density curve. We are also improving the look of the legend a bit to make it more readable.

![](images/ch08_fig059.jpg)

[Figure 8.22:](#chapter8.xhtml_b8fig8_22) Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Seaborn.

We can combine the individual series obtained before into a single dataframe and use it to create our plot:

![](images/comp08_40.jpg)

Let us use the dataframe df above to plot our histogram using Pandas Bokeh. The plot can be seen in [Figure 8.23](#chapter8.xhtml_fig8_23).

![](images/comp08_41.jpg)![](images/ch08_fig060.jpg)

[Figure 8.23:](#chapter8.xhtml_b8fig8_23) Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Pandas Bokeh.

Finally, let us create the histogram with Plotly as follows:

![](images/comp08_42.jpg)

The result is in [Figure 8.24](#chapter8.xhtml_fig8_24). Before we close this section, let us see the pairplot method in Seaborn. It shows pairwise relationships in a dataset. In this way we can look at the distribution of a variable in the diagonal of the grid chart, and scatter plots of the pairwise relations in the off-diagonal. Let us create one to see the relationship of the miles per gallon and the horse power per transmission:

![](images/comp08_43.jpg)![](images/ch08_fig061.jpg)

[Figure 8.24:](#chapter8.xhtml_b8fig8_24) Histogram of the miles per gallon as a function of the type of transmission. The chart is created with Plotly.

The pairplot created is shown in [Figure 8.25](#chapter8.xhtml_fig8_25). Notice that we can choose to show a histogram in the diagonal by changing diag_kind to ’hist’ and we could obtain regression lines by changing kind to ’reg’. Try that for yourself!

![](images/ch08_fig062.jpg)

[Figure 8.25:](#chapter8.xhtml_b8fig8_25) Pairplot of the cars dataset showing the relationship between miles per gallon and horse power per transmission type.

## 8.8 Box Plot

We have seen how the distribution of a variable can be seen with the help of a histogram, but that is not the only way to visualise this information. An alternative way is the use of a box plot, sometimes referred to as a whisker plot.

Take a look at the box plot diagram shown in [Figure 8.26](#chapter8.xhtml_fig8_26). A box plot represents the quartiles of the data, the maximum and minimum values and even outliers by showing them past the whiskers of the boxplot. The body of the box plot is given by the first and third quartiles (*Q*[1] and *Q*[3] in the diagram), the line inside the box represents the median of the data and the whiskers show the maximum and minimum values.

![](images/ch08_fig062a.jpg)

[Figure 8.26:](#chapter8.xhtml_b8fig8_26) Anatomy of a boxplot.

Let us take a look at creating a box plot for the miles per gallon variable in our cars dataset.

![](images/comp08_44.jpg)

The box plot is shown in [Figure 8.27](#chapter8.xhtml_fig8_27). Notice how the box plot summarises the data in a neat single graphic.

![](images/ch08_fig063.jpg)

[Figure 8.27:](#chapter8.xhtml_b8fig8_27) Box plot of the miles variable in the cars dataset. The chart is created with matplotlib.

In [Section 6.6.1](#chapter6.xhtml_sec6_6_1) we use the cars data as an example of the comparison of the mean of two groups. In that case we wanted to know if the difference in the mean value of the miles per gallon variable as a function of the transmission was statistically significant. We can depict that information with the help of a box plot. Let us use pandas to create the plot shown in [Figure 8.28](#chapter8.xhtml_fig8_28).

![](images/ch08_fig064.jpg)

[Figure 8.28:](#chapter8.xhtml_b8fig8_28) Box plot of the miles per gallon as a function of the type of transmission. The chart is created with pandas.

![](images/comp08_45.jpg)

Notice that the width of the box does not have meaning, but it is possible to use other representations. For example, in the case of the so-called violin plot, instead of using a rectangle for the body of the graphic, we use approximate density distribution curves. Let us use Seaborn to see the different things we can do to represent the same data:

![](images/comp08_46.jpg)

The code above will generate the chart showing in the left panel of [Figure 8.29](#chapter8.xhtml_fig8_29).

![](images/ch08_fig065.jpg)

[Figure 8.29:](#chapter8.xhtml_b8fig8_29) Left: Box plots of the miles per gallon as a function of the type of transmission. Middle: Same information but including a swarm plot. Right: Same information represented by violin plots. Graphics created with Seaborn.

Sometimes it is useful to superimpose the data points that make up the box plot, and we can do this in Seaborn by combining the code above with a swarm plot as follows:

![](images/comp08_47.jpg)

The result is the chart shown in the middle panel of [Figure 8.29](#chapter8.xhtml_fig8_29). Finally, we can create the violin plot shown in the right panel of [Figure 8.29](#chapter8.xhtml_fig8_29) as follows:

![](images/comp08_48.jpg)

You may notice that in the violin plot, right in the middle of each density curve, there is a small box plot, showing a little box with the first and third quartiles and a central dot to show the median. Violin plots are sometimes difficult to read, so I would encourage you to use them sparingly.

Finally, let us re-create the box plot chart with the help of Plotly as shown in [Figure 8.30](#chapter8.xhtml_fig8_30).

![](images/comp08_49.jpg)![](images/ch08_fig066.jpg)

[Figure 8.30:](#chapter8.xhtml_b8fig8_30) Box plot of the miles per gallon as a function of the type of transmission. The chart is created with Plotly.

Notice that we are using the points=’all’ parameter to show the data observations alongside the box plots. This is similar to the swarm plot created with Seaborn.

## 8.9 Area Chart

An area chart is a special form of a line graph. We can think of it as a combination of a line and a bar chart to show how the values of a variable change over the progression of a second (continuous) variable. The fact that the area below the line is filled with a solid colour lets us demonstrate how various data series rise and fall.

Consider the data in [Table 8.3](#chapter8.xhtml_tbl8_3) showing the number of recent first encounters made by notable Starfleet ships. We assume that we have created a pandas dataframe called df with this data ready to plot some area charts. In matplotlib we can use the stackplot method, see [Figure 8.31](#chapter8.xhtml_fig8_31).

[Table 8.3:](#chapter8.xhtml_b8tbl8_3) First encounters by notable Starfleet ships.

| Star date | Enterprise | Cerritos | Discovery |
| --- | --- | --- | --- |
| 47457.1 | 22 | 9 | 2 |
| 47457.2 | 21 | 6 | 3 |
| 47457.3 | 15 | 9 | 5 |
| 47457.4 | 18 | 5 | 7 |
| 47457.5 | 13 | 7 | 7 |
| 47457.6 | 25 | 5 | 2 |
| 47457.7 | 13 | 6 | 1 |
| 47457.8 | 21 | 4 | 9 |
| 47457.9 | 11 | 8 | 4 |
| 47458.0 | 13 | 5 | 5 |

![](images/ch08_fig067.jpg)

[Figure 8.31:](#chapter8.xhtml_b8fig8_31) Area plot of the data from [Table 8.3](#chapter8.xhtml_tbl8_3) created using matplotlib.

![](images/comp08_50.jpg)

The values in the area chart are stacked, in other words, the count of the second series starts at the end of the first series, not at zero. Let us create an unstacked area chart with pandas and the area method of the dataframe. See [Figure 8.32](#chapter8.xhtml_fig8_32).

![](images/ch08_fig068.jpg)

[Figure 8.32:](#chapter8.xhtml_b8fig8_32) Unstacked area plot of the data from [Table 8.3](#chapter8.xhtml_tbl8_3) created with pandas.

![](images/comp08_51.jpg)

The area chart can be reproduced in Pandas Bokeh with the area method. The result of the code below is shown in [Figure 8.33](#chapter8.xhtml_fig8_33):

![](images/comp08_52.jpg)![](images/ch08_fig069.jpg)

[Figure 8.33:](#chapter8.xhtml_b8fig8_33) Area plot of the data from [Table 8.3](#chapter8.xhtml_tbl8_3) created using Pandas Bokeh.

Finally, let us use Plotly to create the same graph, shown in [Figure 8.34](#chapter8.xhtml_fig8_34). We employ the area method as follows:

![](images/comp08_53.jpg)![](images/ch08_fig070.jpg)

[Figure 8.34:](#chapter8.xhtml_b8fig8_34) Area plot of the data from [Table 8.3](#chapter8.xhtml_tbl8_3) created using Plotly.

## 8.10 Heatmap

A heatmap is a chart that depicts the values in a variable of interest using colours in a scale that ranges from smaller to higher values. As we discussed in [Section 7.3](#chapter7.xhtml_sec7_3), presenting information in a way that appeals to our pre-attentive perception makes it easier to pick out patterns. If we are interested in grabbing the attention of our viewers by highlighting important values, we make sure that the colours used in our heatmap do the work for us.

Let us prepare a small summary of the number of cars per transmission and number of cylinders:

![](images/comp08_54.jpg)

A pivot table lets us summarise our information:

![](images/comp08_55.jpg)

We can now create our heatmap with matplotlib as follows:

![](images/comp08_56.jpg)

The heatmap created with the code above is shown in [Figure 8.35](#chapter8.xhtml_fig8_35).

![](images/ch08_fig071.jpg)

[Figure 8.35:](#chapter8.xhtml_b8fig8_35) Heatmap of the number of cars by transmission type and number of cylinders. Plot created using matplotlib.

In pandas we can modify the styling of the dataframe to show the table cells with the appropriate gradient.

![](images/comp08_57.jpg)

Notice that we are using the parameter axis=None to apply the same gradient to the entire table. We are also changing the font size of the cells so that they are easily read. The result is shown in [Figure 8.36](#chapter8.xhtml_fig8_36).

![](images/ch08_fig072.jpg)

[Figure 8.36:](#chapter8.xhtml_b8fig8_36) Heatmap of the number of cars by transmission type and number of cylinders in a pandas dataframe.

Let us see how Seaborn has us covered to create the same heatmap. See [Figure 8.37](#chapter8.xhtml_fig8_37).

![](images/comp08_58.jpg)![](images/ch08_fig073.jpg)

[Figure 8.37:](#chapter8.xhtml_b8fig8_37) Heatmap of the number of cars by transmission type and number of cylinders created with Seaborn.

As you can see, Seaborn provides a much easier way to create the heatmap compared to matplotlib. With Plotly we also have a simple way to create the heatmap:

![](images/comp08_59.jpg)

The result of the code above is shown in [Figure 8.38](#chapter8.xhtml_fig8_38).

![](images/ch08_fig074.jpg)

[Figure 8.38:](#chapter8.xhtml_b8fig8_38) Heatmap of the number of cars by transmission type and number of cylinders created with Plotly.

With Pandas Bokeh there is no heatmap API, but we can use the native Bokeh instructions to create it. We will be working with the carcount dataframe:

![](images/comp08_60.jpg)

In the code above we have created a few objects that will help us create our heatmap. First we are using a black-and-white colour palette given by Greys, and reversing the order of the colours to match the look of our other heatmaps. We need to map the range of values in the dataset to the palette and that is the aim of mapper. Finally, the TOOLS string lets Bokeh know what tools to show when rendering the chart.

Let us now create the heatmap. This requires a bit more code than in the previous examples. First we create a figure object with the range of the horizontal axis to cover the transmission types. We also let Bokeh know what tools to show and their location. The tooltips object lets us specify what information will be shown when users hover on the squares that form our heatmap grid. Here we show the transmission type and the number of cars.

![](images/comp08_61.jpg)

We are now ready to attach the rectangles that will form our heatmap. We do this with the rect method, where we specify the information that goes in each of the axes as well as the height and width of the rectangular area. We also specify the colour of the rectangles and the lines.

![](images/comp08_62.jpg)

Finally, we add a colour bar that will help users determine what the colours mean and how they relate to each other. Here is where we use our mapper object and determine the ticks to show as well as the format. We add the bar to the layout and show our finished heatmap. The result is the heatmap shown in [Figure 8.39](#chapter8.xhtml_fig8_39).

![](images/comp08_63.jpg)![](images/ch08_fig075.jpg)

[Figure 8.39:](#chapter8.xhtml_b8fig8_39) Heatmap of the number of cars by transmission type and number of cylinders created with Bokeh.

# AVariance: Population v Sample

Let us start with the population variance where we take the sum of the square differences from the mean and divide by the size of the population, *n*:

$$\begin{array}{r} {\sigma^{2} = \frac{1}{n}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \mu} \right)^{2}}.} \end{array}$$ (A.1)

For a sample, we are interested in estimating the population variance. We can start from the definition above:

$$\begin{array}{r} {\sigma_{b}^{2} = \frac{1}{n}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \overline{X}} \right)^{2}}.} \end{array}$$ (A.2)

This is a biased estimate. To correct for this we need to consider that we are only taking samples.

In this case, the random variable *x*[*i*] deviates from the sample mean $\overline{X}$ with variance *σ*[*b*]². In turn, the sample mean $\overline{X}$ also deviates from *μ* with variance $\frac{\sigma^{2}}{n}$. This can easily be seen by considering that the sample mean, $\overline{X}$, is calculated every time using different values from one sample to the next. In other words, it is a random variable with mean *μ* and variance $\frac{\sigma^{2}}{n}$.

We are interested in estimating an unbiased value of *σ*², i.e. *s*², the sample variance. We have therefore a random variable *x*[*i*] that deviates from *μ* with a two-part variance: $s^{2} = \sigma_{b}^{2} + \frac{s^{2}}{n}$. This relationship can be expressed as:

$$\begin{array}{r} {s^{2} = \frac{n}{n - 1}\sigma_{b}^{2},} \end{array}$$ (A.3)

which tells us what our unbiased estimator should be. Replacing this information in (A.2) we have that:

$$\begin{array}{r} {s^{2} = \frac{1}{n - 1}{\sum\limits_{i = 1}^{n}\left( {x_{i} - \overline{X}} \right)^{2}},} \end{array}$$ (A.4)

which is the expression for the population variance given in Equation (4.21).

# BSum of First *n* Integers

We are interested in calculating the sum of the first *n* integers *S*[*n*] = 1 + 2 + ⋯ + *n*. Let us arrange the sum as follows:

$$\begin{aligned} S_{n} & {= 1 + 2 + 3 + \cdots + n} \end{aligned}$$ (B.1)

$$\begin{aligned} S_{n} & {= n + (n - 1) + (n - 2) + \cdots + 1} \end{aligned}$$ (B.2)

We can calculate 2*S*[*n*] by grouping the two expressions above:

$$\begin{aligned} {2S_{n}} & {= n + 1 + (2 + n - 1) + (3 + n - 2) + \cdots} \\ & {+ (n + 1)} \end{aligned}$$ (B.3)

$$\begin{aligned} & {= (n + 1) + (n + 1) + (n + 1) + \cdots} \\ & {+ (n + 1)} \end{aligned}$$ (B.4)

The factor *n* + 1 is repeated *n* times and therefore we can write that

$$\begin{array}{r} {2S_{n} = n(n + 1).} \end{array}$$ (B.5)

Therefore we have that:

$$\begin{array}{r} {S_{n} = {\sum\limits_{k = 1}^{n}k} = \frac{n(n + 1)}{2}.} \end{array}$$ (B.6)

# CSum of Squares of the First *n* Integers

Let us start with the following binomial expansion:

$$\begin{array}{r} {{(k - 1)}^{3} = k^{3} - 3k^{2} + 3k - 1.} \end{array}$$ (C.1)

We can rearrange the terms as follows:

$$\begin{array}{r} {k^{3} - {(k - 1)}^{3} = 3k^{2} - 3k + 1.} \end{array}$$ (C.2)

Let us now sum both sides:

$$\begin{array}{r} {{\sum\limits_{k = 1}^{n}{(k^{3} - (}}k - 1)^{3}) = 3{\sum\limits_{k = 1}^{n}k^{2}} - 3{\sum\limits_{k = 1}^{n}k} + {\sum\limits_{k = 1}^{n}1}} \end{array}$$ (C.3)

It is useful at this point to consider the definition of a telescoping sum. This refers to a finite sum where pairs of consecutive terms cancel each other, leaving only the initial and final terms. For example, if *a*[*k*] is a sequence of numbers, then:

$$\begin{array}{r} {{\sum\limits_{k = 1}^{n}\left( {a_{k} - a_{k - 1}} \right)} = a_{n} - a_{0}.} \end{array}$$ (C.4)

The sum on the left-hand side of Equation (C.3) telescopes and is equal to *n*³. We have therefore the following:

$$\begin{aligned} n^{3} & {= 3{\sum\limits_{k = 1}^{n}k^{2}} - 3\frac{n(n + 1)}{2} + n} \end{aligned}$$ (C.5)

$$\begin{aligned} {3{\sum\limits_{k = 1}^{n}k^{2}}} & {= n^{3} + 3\frac{n(n + 1)}{2} - n} \end{aligned}$$ (C.6)

$$\begin{aligned} {\sum\limits_{k = 1}^{n}k^{2}} & {= \frac{n^{3}}{3} + \frac{n(n + 1)}{2} - \frac{n}{3}} \end{aligned}$$ (C.7)

$$\begin{aligned} {\sum\limits_{k = 1}^{n}k^{2}} & {= \frac{n(n + 1)(2n + 1)}{6}.} \end{aligned}$$ (C.8)

# DThe Binomial Coefficient

Let us motivate the discussion of the binomial coefficient by thinking of sequences. We can consider making an ordered list of distinct elements of length *k* from *n* elements. For the first element in our sequence there are *n* ways to pick it. Once the first element is chosen, there are *n* − 1 ways to pick the second, and *n* − 2 to pick the third. This will continue until we get to the *k*-th element: There are *n* − *k* + 1 ways to pick it. The number of sequences that can be constructed is therefore given by:

$$\begin{array}{r} {n(n - 1)(n - 2)\ldots(n - k + 1) = \frac{n!}{(n - k)!} = P(n,k),} \end{array}$$ (D.1)

where *P*(*n*, *k*) is called a permutation of *k* elements from *n*.

The permutation above is an ordered sequence. If instead we are interested in unordered arrangements, we are looking for a combination *C*(*n*, *k*). For each sequence, we want to identify the *k*! permutations of its elements as being the same sequence, this means that the combinations are given by

$$\begin{array}{r} {C(n,k) = \frac{n!}{(n - k)!k!} = \left( \begin{array}{l} n \\ k \end{array} \right).} \end{array}$$ (D.2)

## D.1 Some Useful Properties of the Binomial Coefficient

We are going to start by deriving a useful expression for the *C*(*n* − 1, *k* − 1):

$$\begin{aligned} {C(n - 1,k - 1)} & {= \left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right),} \end{aligned}$$ (D.3)

$$\begin{aligned} & {= \frac{(n - 1)!}{\left( {(n - 1) - (k - 1)} \right)!(k - 1)!},} \end{aligned}$$ (D.4)

$$\begin{aligned} & {= \frac{(n - 1)!}{(n - k)!(k - 1)!}.} \end{aligned}$$ (D.5)

For the next useful property, let us recall that *x*! = *x*(*x* − 1)!. This lets us express the binomial coefficient as:

$$\begin{aligned} \left( \begin{array}{l} n \\ k \end{array} \right) & {= \frac{n(n - 1)!}{(n - k)!k(k - 1)!},} \end{aligned}$$ (D.6)

$$\begin{aligned} & {= \frac{n}{k}\frac{(n - 1)!}{(n - k)(k - 1)!},} \end{aligned}$$ (D.7)

$$\begin{aligned} & {= \frac{n}{k}\left( \begin{array}{l} {n - 1} \\ {k - 1} \end{array} \right)} \end{aligned}$$ (D.8)

# EThe Hypergeometric Distribution

## E.1 The Hypergeometric vs Binomial Distribution

Let us start with the hypergeometric distribution:

$$\begin{array}{r} {f(k,N,K,n) = \frac{\left( \begin{array}{l} K \\ k \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} N \\ n \end{array} \right)},} \end{array}$$ (E.1)

and let us keep the ratio *K*/*N* = *p* fixed. We want to show that:

$$\begin{array}{r} {\lim\limits_{N\rightarrow\infty}f(k,N,K,n) = \left( \begin{array}{l} n \\ k \end{array} \right)p^{k}{(1 - p)}^{n - k}.} \end{array}$$ (E.2)

Let us express Equation (E.1) in terms of factorials:

$$\begin{aligned} \frac{\left( \begin{array}{l} K \\ k \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} N \\ n \end{array} \right)} & {= \frac{K!}{k!(K - k)!} \cdot \frac{(N - K)!}{(n - k)!(N - n - (K - k))!)} \cdot} \\ & \frac{n!(N - n)!}{N!} \end{aligned}$$ (E.3)

We now rearrange some of the terms so that we can recover the binomial coefficient $\begin{pmatrix} n \\ k \end{pmatrix}$:

$$\begin{aligned} \frac{\left( \begin{array}{l} K \\ k \end{array} \right)\left( \begin{array}{l} {N - K} \\ {n - k} \end{array} \right)}{\left( \begin{array}{l} N \\ n \end{array} \right)} & {= \frac{n!}{k!(n - k)!} \cdot \frac{K!}{(K - k)!} \cdot \frac{(N - K)!}{(N - n - (K - k))!}} \\ & {\frac{(N - n)!}{N!},} \end{aligned}$$ (E.4)

$$\begin{aligned} & \\ & {= \left( \begin{array}{l} n \\ k \end{array} \right) \cdot \frac{K!/(K - k)!}{N!/(N - k)!} \cdot} \\ & \frac{(N - K)!(N - n)!}{(N - k)!(N - K - (n - k))!)} \end{aligned}$$ (E.5)

$$\begin{aligned} & \\ & {= \left( \begin{array}{l} n \\ k \end{array} \right) \cdot \frac{K!/(K - k)!}{N!/(N - k)!} \cdot} \\ & \frac{(N - K)!/(N - K - (n - k))!}{(N - n + (n - k))!/(N - n)!} \end{aligned}$$ (E.6)

$$\begin{aligned} & \\ & {= \left( \begin{array}{l} n \\ k \end{array} \right) \cdot {\prod\limits_{i = 1}^{k}\frac{(K - k + i)}{(N - k + i)}} \cdot} \\ & {\prod\limits_{j = 1}^{n - k}\frac{(N - K - (n - k) + j)}{(N - n + j)}} \end{aligned}$$ (E.7)

Taking the limit for large *N* and fixed *K*/*N*, *n* and *k*, we have:

$$\begin{array}{r} {\lim\limits_{N\rightarrow\infty}\frac{K - k + i}{N - k + i} = \lim\limits_{N\rightarrow\infty}\frac{K}{N} = p,} \end{array}$$ (E.8)

and similarly:

$$\begin{array}{r} {\lim\limits_{N\rightarrow\infty}\frac{N - K - (n - k) + j}{N - n + j} = \lim\limits_{N\rightarrow\infty}\frac{N - K}{N} = 1 - p.} \end{array}$$ (E.9)

Hence:

$$\begin{array}{r} {\lim\limits_{N\rightarrow\infty}f(k,N,K,n) = \left( \begin{array}{l} n \\ k \end{array} \right)p^{k}{(1 - p)}^{n - k}} \end{array}$$ (E.10)

# FThe Poisson Distribution

## F.1 Derivation of the Poisson Distribution

In [Section 5.3.5](#chapter5.xhtml_sec5_3_5) we obtained the following differential equation to find the probability of getting *n* successes in the time interval *t*:

$$\begin{array}{r} {\frac{dP(n,t)}{dt} + lP(n,t) = lP(n - 1,t).} \end{array}$$ (F.1)

The equation above can be solved by finding an integrating factor, *ν*(*t*), such that we can get a total derivative for the left-hand side when multiplying by *ν*(*t*), i.e.:

$$\begin{array}{r} {\nu(t)\left\lbrack {\frac{dP(n,t)}{dt} + lP(n,t)} \right\rbrack = \frac{d}{dt}\left\lbrack {\nu(t)P(n,t)} \right\rbrack.} \end{array}$$ (F.2)

The integrating factor for the equation above is:

$$\begin{array}{r} {\nu(t) = \exp\left\lbrack {\int ldt} \right\rbrack = e^{lt},} \end{array}$$ (F.3)

and thus we have that:

$$\begin{array}{r} {\frac{d}{dt}\left\lbrack {e^{lt}P(n,t)} \right\rbrack = e^{lt}lP(n - 1,t).} \end{array}$$ (F.4)

Using Equation (F.4) we have that for *n* = 1:

$$\begin{array}{r} {\frac{d}{dt}\left\lbrack {e^{lt}P(1,t)} \right\rbrack = e^{lt}lP(0,t) = le^{lt}e^{- lt} = l} \end{array}$$ (F.5)

where we have used Equation (5.62). We can now integrate both sides of the result above:

$$\begin{array}{r} {e^{lt}P(1,t) = \int ldt = lt + C_{1}} \end{array}$$ (F.6)

Since the probability of finding an event at *t* = 0 is 0, we have that *C*[1] = 0. This result can be generalised to *n* by induction giving us the following expression for the Poisson probability:

$$\begin{array}{r} {P(n,t) = \frac{{(lt)}^{n}}{n!}e^{- lt}.} \end{array}$$ (F.7)

## F.2 The Poisson Distribution as a Limit of the Binomial Distribution

In [Section 5.3.5](#chapter5.xhtml_sec5_3_5) we mentioned that the Poisson distribution can be obtained as a limit of the binomial distribution. As we divide the time interval into more subintervals, the binomial distribution starts behaving more and more like the Poisson distribution. This is the case for a large number of trials i.e. *n* → ∞, and we fix the mean rate *μ* = *n**p*. Equivalently, we can make the probability *p* be very small, i.e. *p*→ 0.

Let us start with the binomial distribution, and we express the probability *p* = *μ*/*n*:

$$\begin{aligned} {P(X)} & {= \lim\limits_{n\rightarrow\infty}\left( \begin{array}{l} n \\ k \end{array} \right)\left( \frac{\mu}{n} \right)^{k}\left( {1 - \frac{\mu}{n}} \right)^{n - k},} \end{aligned}$$ (F.8)

$$\begin{aligned} & \\ & {= \lim\limits_{n\rightarrow\infty}\frac{n!}{k!(n - k)!}\left( \frac{\mu}{n} \right)^{k}\left( {1 - \frac{\mu}{n}} \right)^{n - k},} \end{aligned}$$ (F.9)

$$\begin{aligned} & \\ & {= \lim\limits_{n\rightarrow\infty}\frac{n!}{(n - k)!n^{k}}\left( \frac{\mu^{k}}{k!} \right)\left( {1 - \frac{\mu}{n}} \right)^{n}\overset{.}{}} \\ & \\ & {\left( {1 - \frac{\mu}{n}} \right)^{- k}.} \end{aligned}$$ (F.10)

Let us look at the ratio *n*!/(*n* − *k*!): For the case where integer *n* is greater than the *k*. This can be expressed as the successive product of *n* with (*n* − *i*) down to (*n* − (*k* − 1)):

$$\begin{array}{r} {\frac{n!}{(n - k)} = n(n - 1)(n - 2)\cdots(n - k + 1),\text{\quad\quad}k < n,} \end{array}$$ (F.11)

In the limit *n* → ∞ the expression above is a polynomial whose leading term is *n*^(*k*) and thus:

$$\begin{array}{r} {\lim\limits_{n\rightarrow\infty}\frac{n(n - 1)(n - 2)\cdots(n - k + 1)}{n^{k}} = 1.} \end{array}$$ (F.12)

Our expression for the probability mass function is therefore written as:

$$\begin{array}{r} {P(X) = \left( \frac{\mu^{k}}{k!} \right)\lim\limits_{n\rightarrow\infty}\left( {1 - \frac{\mu}{n}} \right)^{n}\lim\limits_{n\rightarrow\infty}\left( {1 - \frac{\mu}{n}} \right)^{- k}.} \end{array}$$ (F.13)

We can use the following identities to simplify the expression above:

$$\begin{aligned} {\lim\limits_{n\rightarrow\infty}\left( {1 - \frac{x}{n}} \right)^{- n}} & {= e^{- x},} \end{aligned}$$ (F.14)

$$\begin{aligned} & \\ {\lim\limits_{n\rightarrow\infty}\left( {1 - \frac{x}{n}} \right)^{- k}} & {= 1,} \end{aligned}$$ (F.15)

and therefore the probability mass function is given by

$$\begin{array}{r} {P(X) = \frac{\mu^{k}}{k!}e^{- \mu},} \end{array}$$ (F.16)

which is the expression for the probability mass function of the Poisson distribution.

# GThe Normal Distribution

## G.1 Integrating the PDF of the Normal Distribution

In [Section 5.4.1](#chapter5.xhtml_sec5_4_1) we mentioned that we can find the proportionality constant *C* in Equation (5.74) for the probability distribution function of the normal distribution. Given that the area under the curve must be one, we have that:

$$\begin{array}{r} {f(x) = C\int_{- \infty}^{\infty}\exp\left\lbrack {- \frac{k}{2}{(x - \mu)}^{2}} \right\rbrack dx = 1.} \end{array}$$ (G.1)

Sadly, the integral above does not have a representation in terms of elementary functions. However, there are some things we can do to evaluate it. We can follow the steps of Poisson himself.

Before we do that, let us make a couple of changes to the expression above. First let us define the variable:

$$\begin{array}{r} {u = \sqrt{\frac{k}{2}}(x - \mu),\text{~and~so~}du = \sqrt{\frac{k}{2}}dx.} \end{array}$$

In this way, we can express Equation (G.1) as:

$$\begin{array}{r} {f(x) = C\sqrt{\frac{2}{k}}\int_{- \infty}^{\infty}e^{- u^{2}}du = 1.} \end{array}$$ (G.2)

Let us concentrate on the integral in expression (G.2):

$$\begin{array}{r} {J = \int_{- \infty}^{\infty}e^{- u^{2}}du.} \end{array}$$ (G.3)

Instead of tackling the integral as above, we are going to look at squaring it and transform the problem into a double integral:

$$\begin{aligned} J^{2} & {= \left( {\int_{- \infty}^{\infty}e^{- x_{1}^{2}}dx_{1}} \right)\left( {\int_{- \infty}^{\infty}e^{- y_{1}^{2}}dy_{1}} \right),} \\ & \\ & {= \int_{- \infty}^{\infty}\int_{- \infty}^{\infty}e^{- (x_{1}^{2} + y_{1}^{2})}dx_{1}dy_{1}.} \end{aligned}$$ (G.4)

We can express the double integral in polar coordinates such that

$$\begin{array}{r} {J = \int_{0}^{2\pi}\int_{0}^{\infty}re^{- r^{2}}drd\theta.} \end{array}$$ (G.5)

The radial part of the integral can be done by letting *u* = *r*², and thus *d**u* = 2*r**d**r*. Applying this to Equation (G.5):

$$\begin{aligned} J^{2} & {= \frac{1}{2}\int_{0}^{2\pi}\int_{0}^{\infty}e^{- u}dud\theta,} \\ & \\ & {= - \frac{1}{2}e^{- r^{2}}|_{0}^{\infty}\int_{0}^{2\pi}d\theta,} \\ & \\ & {= - \frac{1}{2}(1)\int_{0}^{2\pi}d\theta.} \end{aligned}$$

The angular part is readily solved as follows:

$$\begin{aligned} J^{2} & {= \frac{1}{2}\int_{0}^{2\pi}d\theta,} \\ & \\ & {= \frac{1}{2}\theta|_{0}^{2\pi},} \\ & \\ & {= \pi,} \end{aligned}$$

and therefore $J = \sqrt{\pi}$.

Substituting back into Equation (G.1), we have that:

$$\begin{aligned} & {C\sqrt{\frac{2}{k}}\sqrt{\pi} = 1,} \\ & \\ & {C = \sqrt{\frac{k}{2\pi}}.} \end{aligned}$$ (G.6)

and recall that *k* = 1/*σ*² as shown in Equation (5.80).

## G.2 Maximum and Inflection Points of the Normal Distribution

We are now interested in finding the maximum value of the probability distribution function of the normal distribution, as well as its inflection points. For the maximum we have need to calculate *d**f*(*x*) = 0:

$$\begin{array}{r} {df(x) = - \frac{1}{\sigma^{3}\sqrt{2\pi}}(x - \mu)\exp\left\lbrack \left( \frac{x - \mu}{\sigma} \right)^{2} \right\rbrack = 0} \end{array}$$ (G.7)

The expression above is only equal to zero when *x* − *μ* = 0 and hence *x* = *μ*. This tells us that the Gaussian function has its maximum at the mean value *μ*.

Let us now look at the inflection points. In this case, we need to solve for *d*²*f*(*x*) = 0:

$$\begin{array}{r} {d^{2}f(x) = - \frac{1}{\sigma^{3}\sqrt{2\pi}}\left( {\frac{{(x - \mu)}^{2}}{\sigma^{2}} - 1} \right)e^{- \frac{1}{2}{(\frac{x - \mu}{\sigma})}^{2}} = 0.} \end{array}$$ (G.8)

The expression above is equal to zero when:

$$\begin{array}{r} {\left( \frac{x - \mu}{\sigma} \right)^{2} = 1.} \end{array}$$ (G.9)

Solving for *x* we have that the inflection points of the Gaussian distribution are at *x* = *μ* ± *σ*. This means that they lie one standard deviation above and below the mean.

# HSkewness and Kurtosis

Expressions for the sample skewness and kurtosis in terms of their mean (*μ*[1]), variance (*μ*[2]), skewness (*γ*[1]) and kurtosis (*γ*[2])[¹](#appH.xhtml_fn9_1). With *n* being the sample size, for the skewness, we have that:

$$\begin{aligned} {\mu_{1}(g_{1})} & {= 0,} \\ {\mu_{2}(g_{1})} & {= \frac{6(n - 2)}{(n + 1)(n + 3)},} \\ {\gamma_{1}(g_{1})} & {= \frac{\mu_{3}(g_{1})}{\mu_{2}{(g_{1})}^{3/2}} = 0,} \\ {\gamma_{2}(g_{1})} & {= \frac{\mu_{4}(g_{1})}{\mu_{2}{(g_{1})}^{2}} - 3,} \\ & {= \frac{36(n - 7)(n^{2} + 2n - 5)}{(n - 2)(n + 5)(n + 7)(n + 9)}.} \end{aligned}$$

For the kurtosis:

$$\begin{aligned} {\mu_{1}(g_{2})} & {= \frac{6}{n + 1},} \\ {\mu_{2}(g_{2})} & {= \frac{24n(n - 2)(n - 1)}{{(n + 1)}^{2}(n + 3)(n + 5)},} \\ {\gamma_{1}(g_{2})} & {= \frac{6(n^{2} - 5n + 2)}{(n + 7)(n + 9)}\sqrt{\frac{(n + 3)(n + 5)}{n(n - 2)(n - 3)}},} \\ {\gamma_{2}(g_{2})} & {= \frac{36(15n^{6} - 36n^{5} - 628n^{4} + 982n^{3} + 5777n^{2} - 6402n + 900)}{n(n - 3)(n - 2)(n + 7)(n + 9)(n + 11)(n + 13)}.} \end{aligned}$$

# IKruskal-Wallis Test – No Ties

Let us start with the following expression for the *H* statistic:

$$\begin{array}{r} {H = \left( {n - 1} \right)\frac{{\sum\limits_{i = 1}^{k}n_{i}}\left( {\overline{R_{i\cdot}} - \overline{R}} \right)^{2}}{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}\left( {R_{ij} - \overline{R}} \right)^{2}}}.} \end{array}$$ (I.1)

Let us concentrate on the denominator and expand it:

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}\left( {R_{ij} - \overline{R}} \right)^{2}}} = {\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}R_{ij}^{2}}} - 2R_{ij}\overline{R} + {\overline{R}}^{2}.} \end{array}$$ (I.2)

Let us recall that $\overline{R} = (n + 1)/2$, and we can rewrite as a sum as follows ${\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}R_{ij}}}/N$. We can use these expressions to write the following:

$$\begin{array}{r} {\frac{n(n + 1)}{2} = {\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}R_{ij}}}.} \end{array}$$ (I.3)

We can use the expression above to recast Equation (I.2) in terms of a double sum:

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}R_{ij}^{2}}} - {\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}2}}R_{ij}\overline{R} + {\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}{\overline{R}}^{2}}}.} \end{array}$$ (I.4)

With the assumption that there are no ties in the ranked observations, the first term of Equation (I.4) is the sum of squared ranks, i.e. 1² + 2² + ⋯ + *n*² and thus can be expressed as:

$$\begin{array}{r} {\frac{n(n + 1)(2n + 1)}{6}.} \end{array}$$ (I.5)

The second term of Equation (I.4) can be written as:

$$\begin{array}{r} {2\overline{R}\frac{n(n + 1)}{2} = \frac{n{(n + 1)}^{2}}{2}.} \end{array}$$ (I.6)

Finally, the third term of Equation (I.4) shows that ${\overline{R}}^{2}$ appears *n* times and thus we can express it as:

$$\begin{array}{r} {n{\overline{R}}^{2} = \frac{n{(n + 2)}^{2}}{4}.} \end{array}$$ (I.7)

We can therefore express the denominator as follows:

$$\begin{array}{r} {\frac{n(n + 1)(2n + 1)}{6} - \frac{n{(n + 1)}^{2}}{2} + \frac{n{(n + 1)}^{2}}{4},} \end{array}$$

$$\begin{array}{r} {\frac{\lbrack 2n(n + 1)(2n + 1)\rbrack - \lbrack 6n{(n + 1)}^{2}\rbrack + \lbrack 3n{(n + 1)}^{2}\rbrack}{12},} \end{array}$$

$$\begin{array}{r} {\frac{(n + 1)\lbrack 2n(2n + 1) - 6n(n + 1) + 3n(n + 1)\rbrack}{12},} \end{array}$$

$$\begin{array}{r} {\frac{(n + 1)(n^{2} - n)}{12} = \frac{(n + 1)n(n - 1)}{12}.} \end{array}$$ (I.8)

Let us now look at the numerator and do the same sort of expansion:

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}n_{i}}{(\overline{R_{i\cdot}} - \overline{R})}^{2} = {\sum\limits_{i = 1}^{k}n_{i}}\left( {{\overline{R_{i\cdot}}}^{2} - 2\overline{R_{i\cdot}}\,\overline{R} + {\overline{R}}^{2}} \right),} \end{array}$$

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - n_{i}2\overline{R_{i\cdot}}\,\overline{R} + n_{i}{\overline{R}}^{2},} \end{array}$$

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - {\sum\limits_{i = 1}^{k}n_{i}}2\overline{R_{i\cdot}}\,\overline{R} + {\sum\limits_{i = 1}^{k}n_{i}}{\overline{R}}^{2}.} \end{array}$$ (I.9)

Let us look at the second term of Equation (I.9). We know that the $\overline{R_{i\cdot}} = {\sum\limits_{j = 1}^{n_{i}}R_{ij}}/n_{i}$, and thus:

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}n_{i}}2\overline{R_{i\cdot}}\,\overline{R} = (n + 1){\sum\limits_{i = 1}^{k}{\sum\limits_{j = 1}^{n_{i}}R_{ij}}}.} \end{array}$$ (I.10)

The double sum above is the sum of ranks such that 1 + 2 + ⋯ + *n* and that is equal to *n*(*n* + 1)/2 when there are no ties. The second term thus is equal to *n*(*n* + 1)²/2.

For the last term of Equation (I.9) we have that:

$$\begin{array}{r} {{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R}}^{2} = \frac{{(n + 1)}^{2}}{4}{\sum\limits_{i = 1}^{k}n_{i}} = \frac{n{(n + 1)}^{2}}{4}.} \end{array}$$ (I.11)

Let us now plug back Equations (I.8), (I.9) and (I.10) as well as (I.11) into our original Expression (I.1):

$$\begin{aligned} H & {= \frac{12(n - 1)}{n(n + 1)(n - 1)}\left( {{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - \frac{n{(n + 1)}^{2}}{2} + \frac{n{(n + 1)}^{2}}{4}} \right),} \\ & {= \frac{12}{n(n + 1)}{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - \frac{12}{n(n + 1)}\frac{n{(n + 1)}^{2}}{4},} \\ & {= \frac{12}{n(n + 1)}{\sum\limits_{i = 1}^{k}n_{i}}{\overline{R_{i\cdot}}}^{2} - 3(n + 1).} \end{aligned}$$ (I.12)

# Bibliography

*   Abramowitz, M. and I. Stegun (1965). *Handbook of Mathematical Functions: With Formulas, Graphs, and Mathematical Tables*. Applied Mathematics Series. Dover Publications.
*   Anaconda (2016, November). Anaconda Software Distribution. Computer Software. V. 2-2.4.0. [https://www.anaconda.com](https://www.anaconda.com).
*   Anscombe, F. J. (1973). Graphs in statistical analysis. The American Statistician *27*(1), 17–21.
*   Arfken, G., H. Weber, and F. Harris (2011). Mathematical Methods for Physicists: A Comprehensive Guide. Elsevier Science.
*   Bayes, T. (1763). An essay towards solving a problem in the doctrine of chances. Philosophical Transactions *53*, 370–418.
*   Berkowitz, B. D. (2018). Playfair: The True Story of the British Secret Agent Who Changed How We See the World. George Mason University Press.
*   Bernoulli, J., J. Bernoulli, and E. D. Sylla (2006). The Art of Conjecturing, Together with Letter to a Friend on Sets in Court Tennis. Johns Hopkins University Press.
*   Bertin, J. and M. Barbut (1967). Sémiologie graphique: Les diagrammes, les réseaux, les cartes. Gauthier-Villars.
*   Bokeh Development Team (2018). Bokeh: Python library for interactive visualization. [https://bokeh.pydata.org/en/latest/](https://bokeh.pydata.org).
*   Bostridge, M. (2015). Florence Nightingale: The Woman and Her Legend. Penguin Books Limited.
*   Bowley, A. L. (1928). The Standard Deviation of the Correlation Coefficient. Journal of the American Statistical Association *23*(161), 31–34.
*   Bradley, M. Charles Dupin (1784 - 1873) and His Influence on France. Cambria Press.
*   Brown, M. B. and A. B. Forsythe (1974). Robust tests for the equality of variances. Journal of the American Statistical Association *69*(346), 364–367.
*   Buckmaster, D. (1974). The Incan Quipu and the Jacobsen hypothesis. Journal of Accounting Research *12*(1), 178–181.
*   Busby, M. (2020). Cambridge college to remove window commemorating eugenicist. [www.theguardian.com/education/2020/jun/27/cambridge-gonville-caius-college-eugenicist-window-ronald-fisher](http://www.theguardian.com). Accessed: 2021-02-14.
*   D’Agostino, R. and E. S. Pearson (1973). Tests for Departure from Normality. Empirical Results for the Distributions of *b*[2] and √*b*[1]. Biometrika *60*(3), 613–622.
*   D’Agostino, R. B. (1971, 08). An omnibus test of normality for moderate and large size samples. Biometrika *58*(2), 341–348.
*   D’Agostino, R. B. (1970, 12). Transformation to normality of the null distribution of *g*[1]. Biometrika *57*(3), 679–681.
*   de Heinzelin, J. (1962, Jun). Ishango. Scientific American (206:6), 105–116.
*   Daz Daz, R. (2006). Apuntes sobre la aritmética maya. Educere *10*(35), 621–627.
*   Fisher, R. (1963). *Statistical Methods for Research Workers*. Biological monographs and manuals. Hafner Publishing Company.
*   Franks, B. (2020). 97 Things About Ethics Everyone in Data Science Should Know. O’Reilly Media.
*   Gartner (2017). Gartner Says within Five Years, Organizations Will Be Valued on Their Information Portfolios. [www.gartner.com/en/newsroom/press-releases/2017-02-08-gartner-says-within-five-years-organizations-will-be-valued-on-their-information-portfolios](http://www.gartner.com). Accessed: 2021-01-04.
*   Gauss, C. F. (1823). *Theoria combinationis observationum erroribus minimis obnoxiae*. Number V. 2 in Commentationes Societatis Regiae Scientiarum Gottingensis recentiores: Classis Mathemat. H. Dieterich.
*   Good, I. J. (1986). Some statistical applications of Poisson’s work. Statistical Science *1*, 157–170.
*   Hand, D. J. (2020). Dark Data: Why What You Don’t Know Matters. Princeton University Press.
*   Hassig, R. (2013). El tributo en la economía prehispánica. Arqueología Mexicana *21*(124), 32–39.
*   [Heath, T. L](#chapter5.xhtml_b5refbib0_28). (2017). Euclid’s Elements (The Thirteen Books). [Digireads.com](http://Digireads.com) Publishing.
*   Heffelfinger, T. and G. Flom (2004). Abacus: Mystery of the Bead. [http://totton.idirect.com](http://totton.idirect.com). Accessed: 2021-02-03.
*   Henderson, H. V. and P. F. Velleman (1981). Building multiple regression models interactively. Biometrics *37*(2), 391–411.
*   Howard, L. (1960). Robust tests for equality of variances. In I. Olkin and H. Hotelling (Eds.), Contributions to Probability and Statistics: Essays in Honor of Harold Hotelling, pp. 278–292. Stanford University Press.
*   Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering *9*(3), 90–95.
*   Ioannidis, Y. (2003). The history of histograms (abridged). [www.vldb.org/conf/2003/papers/S02P01.pdf](http://www.vldb.org). Accessed: 2021-02-14.
*   Jones, E., T. Oliphant, P. Peterson, et al. (2001–). SciPy: Open source scientific tools for Python. [http://www.scipy.org/](http://www.scipy.org).
*   Kolmogorov, A. (1933). Sulla determinazione empirica di una legge di distribuzione. Inst. Ital. Attuari, Giorn. *4*, 83–91.
*   Laplace, P. S. and A. Dale (2012). *Pierre-Simon Laplace Philosophical Essay on Probabilities: Translated from the Fifth French Edition of 1825 with Notes by the Translator*. Sources in the History of Mathematics and Physical Sciences. Springer New York.
*   Lichtheim, M. (2019). Ancient Egyptian Literature. University of California Press.
*   Loupart, F. (2017). Data is giving rise to a new economy. [https://www.economist.com/briefing/2017/05/06/data-is-giving-rise-to-a-new-economy](https://www.economist.com) *The Economist* - [www.economist.com/briefing/2017/05/06/data-is-giving-rise-to-a-new-economy](http://www.economist.com). Accessed: 2021-01-02.
*   Mackinlay, J. (1986, Apr). Automating the Design of Graphical Presentations of Relational Information. ACM Trans. Graph. *5*(2), 110–141.
*   Mann, H. B. and D. R. Whitney (1947, Mar). On a test of whether one of two random variables is stochastically larger than the other. Ann. Math. Statist. *18*(1), 50–60.
*   McCann, L. I. (2015). Introducing students to single photon detection with a reverse-biased LED in avalanche mode. In E. B. M. Eblen-Zayas and J. Kozminski (Eds.), BFY Proceedings. American Association of Physics Teachers.
*   McKinney, W. (2012). Python for Data Analysis: Data Wrangling with Pandas, NumPy, and IPython. O’Reilly Media.
*   McKinsey & Co. (2014). Using customer analytics to boost corporate performance.
*   Melissinos, A. C. and J. Napolitano (2003). Experiments in Modern Physics. Gulf Professional Publishing.
*   P. Hlobil (2021). Pandas Bokeh. [https://github.com/PatrikHlobil/Pandas-Bokeh](https://github.com).
*   PA Media (2020). UCL renames three facilities that honoured prominent eugenicists. [www.theguardian.com/education/2020/jun/19/ucl-renames-three-facilities-that-honoured-prominent-eugenicists](http://www.theguardian.com). Accessed: 2021-02-14.
*   Pearson, E. S. (1931, 05). I. Note on tests for normality. Biometrika *22*(3-4), 423–424.
*   Pearson, K. (1920). Notes on the history of correlation. Biometrika *13*(1), 25–45.
*   Pearson, K. (1968). Tables of the Incomplete Beta-Function: With a New Introduction. Cambridge University Press.
*   Pletser, V. (2012). Does the Ishango Bone Indicate Knowledge of the Base 12? An Interpretation of a Prehistoric Discovery, the First Mathematical Tool of Humankind. arXiv math.HO *1204.1019*.
*   Plotly Technologies Inc (2015). Collaborative data science. [https://plot.ly](https://plot.ly).
*   R. A. Fisher (1918). The correlation between relatives on the supposition of mendelian inheritance. Philos. Trans. R. Soc. Edinb. *52*, 399–433.
*   Richterich, A. (2018). *The Big Data Agenda: Data Ethics and Critical Data Studies*. Critical, Digital and Social Media Studies. University of Westminster Press.
*   Rogel-Salazar, J. (2014). Essential MATLAB and Octave. CRC Press.
*   Rogel-Salazar, J. (2016, Mar). Motor Trend Car Road Tests. [https://doi.org/10.6084/m9.figshare.3122005.v1](https://doi.org/10.6084/m9.figshare.3122005.v1).
*   Rogel-Salazar, J. (2020). *Advanced Data Science and Analytics with Python*. Chapman & Hall/CRC Data Mining and Knowledge Discovery Series. CRC Press.
*   Rogel-Salazar, J. (2021a, May). GLA World Cities 2016\. [https://doi.org/10.6084/m9.figshare.14657391.v1](https://doi.org/10.6084/m9.figshare.14657391.v1).
*   Rogel-Salazar, J. (2021b, Dec). Normal and Skewed Example Data. [https://doi.org/10.6084/m9.figshare.17306285.v1](https://doi.org/10.6084/m9.figshare.17306285.v1).
*   Rogel-Salazar, J. (2022a, Feb). Anscombe’s Quartet. [https://doi.org/10.6084/m9.figshare.19221720.v3](https://doi.org/10.6084/m9.figshare.19221720.v3).
*   Rogel-Salazar, J. (2022b, Feb). Jackalope Dataset. [https://doi.org/10.6084/m9.figshare.19221666.v3](https://doi.org/10.6084/m9.figshare.19221666.v3).
*   Rogel-Salazar, J. (2022c, Feb). Python Study Scores. [https://doi.org/10.6084/m9.figshare.19208676.v1](https://doi.org/10.6084/m9.figshare.19208676.v1).
*   Rogel-Salazar, J. (2022d, Jan). Starfleet Headache Treatment - Example Data for Repeated ANOVA. [https://doi.org/10.6084/m9.figshare.19089896.v1](https://doi.org/10.6084/m9.figshare.19089896.v1).
*   Rogel-Salazar, J. (2017). *Data Science and Analytics with Python*. Chapman & Hall/CRC Data Mining and Knowledge Discovery Series. CRC Press.
*   Rothamsted Research (2020). Statement on R. A. Fisher. [www.rothamsted.ac.uk/news/statement-r-fisher](http://www.rothamsted.ac.uk). Accessed: 2021-02-14.
*   Samueli, J.-J. (2010). Legendre et la méthode des moindres carrés. Bibnum [journals.openedition.org/bibnum/580](https://journals.openedition.org). Accessed: 2021-02-14.
*   Satterthwaite, F. E. (1946). An approximate distribution of estimates of variance components. Biometrics Bulletin *2*(6), 110–114.
*   Scheinerman, E. A. (2012). Mathematics: A Discrete Introduction. Cengage Learning.
*   Scientific Computing Tools for Python (2013). NumPy. [http://www.numpy.org](http://www.numpy.org).
*   Seaborn, J. B. (2013). *Hypergeometric Functions and Their Applications*. Texts in Applied Mathematics. Springer New York.
*   Shapiro, S. S. and Wilk, M. B. (1965, 12). An analysis of variance test for normality (complete samples)†. Biometrika *52*(3-4), 591–611.
*   Short, J. E. and S. Todd (2017). What’s your data worth? [https://sloanreview.mit.edu/article/whats-your-data-worth/MIT](https://sloanreview.mit.edu) Sloan Management Review, [sloanreview.mit.edu/article/whats-your-data-worth/](http://sloanreview.mit.edu). Accessed: 2021-01-08.
*   SINTEF (2013). Big Data, for better or worse: 90% of world’s data generated over last two years. [www.sciencedaily.com/releases/2013/05/130522085217.htm](http://www.sciencedaily.com). Accessed: 2021-01-01.
*   Smirnov, N. V. (1939). Estimate of deviation between empirical distribution functions in two independent samples. Bulletin Moscow University *2*(2), 3–16.
*   Stahl, S. (2006). The evolution of the normal distribution. Mathematics Magazine *79*(2), 96.
*   Statista (2020). The 100 largest companies in the world by market capitalization in 2020\. [www.statista.com/statistics/263264/top-companies-in-the-world-by-market-capitalization](http://www.statista.com). Accessed: 2021-01-03.
*   Strang, G. (2006). Linear Algebra and Its Applications. Thomson, Brooks/Cole.
*   Student (1908). The probable error of a mean. Biometrika *6*(1), 1–25.
*   The Event Horizon Telescope Collaboration (2019). First M87 Event Horizon Telescope Results. I. The Shadow of the Supermassive Black Hole. ApJL *875*(L1), 1–17.
*   Three Dragons, David Lock Associates, Traderisks, Opinion Research Services, and J. Coles (2016). Lessons from Higher Density Development. Report to the GLA.
*   Tufte, E. (2022). The Work of Edward Tufte and Graphics Press. [https://www.edwardtufte.com/tufte/](https://www.edwardtufte.com). Accessed: 2022-23-02.
*   Tukey, J. W. (1977). *Exploratory Data Analysis*. Number v. 2 in Addison-Wesley Series in Behavioral Science. Addison-Wesley Publishing Company.
*   van der Zande, J. (2010). Statistik and history in the German enlightenment. Journal of the History of Ideas *71*(3), 411–432.
*   Vinten-Johansen, P., H. Brody, N. Paneth, S. Rachman, M. Rip, and D. Zuck (2003). Cholera, Chloroform, and the Science of Medicine: A Life of John Snow. Oxford University Press.
*   Waskom, M. L. (2021). Seaborn: Statistical data visualization. Journal of Open Source Software *6*(60), 3021.
*   Wasserstein, R. L. and N. A. Lazar (2016). The ASA statement on p-values: Context, process, and purpose. The American Statistician *70*(2), 129–133.
*   Welch, B. L. (1947, 01). The generalization of ‘Student’s’ problem when several different population variances are involved. Biometrika *34*(1-2), 28–35.
*   Wilcoxon, F. (1945). Individual comparisons by ranking methods. Biometrics Bulletin *1*(6), 80–83.
*   William H. Kruskal and W. Allen Wallis (1952). Use of ranks in one-criterion variance analysis. Journal of the American Statistical Association *47*(260), 583–621.

# Index

*   *L*1-norm, [15](#chapter1.xhtml_p15)
*   *p*-value, [250](#chapter5.xhtml_p250), [251](#chapter5.xhtml_p251), [278](#chapter6.xhtml_p278)
*   *t*-statistic, [120](#chapter3.xhtml_p120)
*   *t*-test, [120](#chapter3.xhtml_p120), [255](#chapter5.xhtml_p255), [378](#chapter6.xhtml_p378)–[381](#chapter6.xhtml_p378)
*   *z*-score, [177](#chapter4.xhtml_p177)
*   LaTeX, [405](#chapter7.xhtml_p405)

*   Achenwall, Gottfried, [14](#chapter1.xhtml_p14)
*   Alexandria, Library of, [14](#chapter1.xhtml_p14)
*   Alphabet, [6](#chapter1.xhtml_p6)
*   Amate, [13](#chapter1.xhtml_p13)
*   Amazon, [5](#chapter1.xhtml_p5)
*   Analysis of variance, [345](#chapter6.xhtml_p345)
    *   ANOVA
        *   One-way, [347](#chapter6.xhtml_p347), [380](#chapter6.xhtml_p380)
        *   Repeated measures, [361](#chapter6.xhtml_p361)
        *   Two-way, [369](#chapter6.xhtml_p369)
    *   F statistic, [349](#chapter6.xhtml_p349)
    *   Factor, [347](#chapter6.xhtml_p347)
    *   Kruskal-Wallis, [365](#chapter6.xhtml_p365), [380](#chapter6.xhtml_p380)
    *   Level, [347](#chapter6.xhtml_p347)
    *   Tukey's test, [360](#chapter6.xhtml_p360)
*   Ancient Egypt, [13](#chapter1.xhtml_p13)
*   Apple, [6](#chapter1.xhtml_p6)
*   Arithmetic mean, [152](#chapter4.xhtml_p152)
*   Arithmetic operators, [43](#chapter2.xhtml_p43)
*   Artificial intelligence, [9](#chapter1.xhtml_p9)
*   Atomic clock, [4](#chapter1.xhtml_p4)
*   Autocorrelation, [307](#chapter6.xhtml_p307)
*   Average, [152](#chapter4.xhtml_p152)
*   Aztecs, [13](#chapter1.xhtml_p13)

*   Backslash, [50](#chapter2.xhtml_p50)
*   Battlestar Galactica
    *   Cylon, [73](#chapter2.xhtml_p73)
*   Battlestar Galactica, [73](#chapter2.xhtml_p73)
    *   Caprica, [73](#chapter2.xhtml_p73)
*   Bayes’ theorem, [24](#chapter1.xhtml_p24), [181](#chapter5.xhtml_p181)
*   Bayes, Thomas, [181](#chapter5.xhtml_p181)
*   Bernoulli trial, [197](#chapter5.xhtml_p197)
*   Bernoulli, Jacob, [16](#chapter1.xhtml_p16)
*   Big data, [5](#chapter1.xhtml_p5)
    *   Value, [6](#chapter1.xhtml_p6)
    *   Variety, [6](#chapter1.xhtml_p6)
    *   Velocity, [5](#chapter1.xhtml_p5)
    *   Veracity, [6](#chapter1.xhtml_p6)
    *   Visibility, [6](#chapter1.xhtml_p6)
    *   Volume, [5](#chapter1.xhtml_p5)
*   Black hole, [4](#chapter1.xhtml_p4)
*   Bokeh, [425](#chapter8.xhtml_p425)
*   Boskovich, Roger Joseph, [15](#chapter1.xhtml_p15)
*   Box plot, [19](#chapter1.xhtml_p19)

*   Cardano, Girolamo, [16](#chapter1.xhtml_p16)
*   Central limit theorem, [17](#chapter1.xhtml_p17), [191](#chapter5.xhtml_p191), [245](#chapter5.xhtml_p245), [272](#chapter6.xhtml_p272), [279](#chapter6.xhtml_p279)
*   Central tendency, [145](#chapter4.xhtml_p145), [146](#chapter4.xhtml_p146)
    *   Arithmetic mean, [152](#chapter4.xhtml_p152)
    *   Geometric mean, [155](#chapter4.xhtml_p155)
    *   Harmonic mean, [159](#chapter4.xhtml_p159)
    *   Median, [150](#chapter4.xhtml_p150)
    *   Mode, [147](#chapter4.xhtml_p147)
*   Chi-square, [291](#chapter6.xhtml_p291)
    *   Goodness of fit, [291](#chapter6.xhtml_p291)
    *   Independence, [293](#chapter6.xhtml_p293)
*   Choropleth map, [21](#chapter1.xhtml_p21)
*   Code readability, [50](#chapter2.xhtml_p50)
*   Coefficient of variation, [178](#chapter4.xhtml_p178)
*   Collection
    *   Comprehension, [60](#chapter2.xhtml_p60), [71](#chapter2.xhtml_p71)
    *   Dictionary, [66](#chapter2.xhtml_p66)
    *   List, [52](#chapter2.xhtml_p52)
    *   Set, [72](#chapter2.xhtml_p72)
    *   Tuple, [61](#chapter2.xhtml_p61)
*   Collections, [51](#chapter2.xhtml_p51)
*   Condition number, [308](#chapter6.xhtml_p308)
*   Confidence intervals, [247](#chapter5.xhtml_p247)
*   Control flow
    *   For loop, [87](#chapter2.xhtml_p87)
    *   If statement, [82](#chapter2.xhtml_p82)
    *   While loop, [85](#chapter2.xhtml_p85)
*   Covariance, [283](#chapter6.xhtml_p283), [296](#chapter6.xhtml_p296)
*   Critical value, [269](#chapter6.xhtml_p269)
*   Customer journey, [8](#chapter1.xhtml_p8)

*   Data science, [19](#chapter1.xhtml_p19)
*   Data exploration, [143](#chapter4.xhtml_p143)
*   Data presentation, [384](#chapter7.xhtml_p384)
    *   Graphical, [386](#chapter7.xhtml_p386)
    *   Tabular, [385](#chapter7.xhtml_p385)
    *   Textual, [385](#chapter7.xhtml_p385)
*   Data privacy, [9](#chapter1.xhtml_p9)
*   Data visualisation, [383](#chapter7.xhtml_p383), [387](#chapter7.xhtml_p387), [417](#chapter8.xhtml_p417)
    *   Area chart, [20](#chapter1.xhtml_p20), [464](#chapter8.xhtml_p464)
    *   Bar chart, [20](#chapter1.xhtml_p20), [440](#chapter8.xhtml_p440)
        *   Horizontal, [442](#chapter8.xhtml_p442)
        *   Stacked, [443](#chapter8.xhtml_p443)
    *   Best practices, [414](#chapter7.xhtml_p414)
    *   Bokeh, [403](#chapter7.xhtml_p403), [425](#chapter8.xhtml_p425)
    *   Box plot, [459](#chapter8.xhtml_p459)
    *   Bubble chart, [433](#chapter8.xhtml_p433)
    *   Chart types, [417](#chapter8.xhtml_p417)
    *   Design, [394](#chapter7.xhtml_p394)
    *   Donut chart, [450](#chapter8.xhtml_p450)
    *   Heatmap, [468](#chapter8.xhtml_p468)
    *   Histogram, [452](#chapter8.xhtml_p452)
    *   Line chart, [20](#chapter1.xhtml_p20), [438](#chapter8.xhtml_p438)
    *   Matplotlib, [402](#chapter7.xhtml_p402)
    *   Pairplot, [458](#chapter8.xhtml_p458)
    *   pandas, [421](#chapter8.xhtml_p421)
    *   Pie chart, [20](#chapter1.xhtml_p20), [447](#chapter8.xhtml_p447)
    *   Plot, [403](#chapter7.xhtml_p403)
    *   Plotly, [428](#chapter8.xhtml_p428)
    *   Presentation, [384](#chapter7.xhtml_p384)
    *   Python modules, [420](#chapter8.xhtml_p420)
    *   Scatter plot, [430](#chapter8.xhtml_p430)
    *   Seaborn, [403](#chapter7.xhtml_p403), [423](#chapter8.xhtml_p423)
    *   Small multiples, [419](#chapter8.xhtml_p419)
    *   Statistical quantities, [384](#chapter7.xhtml_p384)
    *   Swarm plot, [462](#chapter8.xhtml_p462)
    *   Violin plot, [462](#chapter8.xhtml_p462)
    *   Visual representation, [394](#chapter7.xhtml_p394)
*   Deep learning, [9](#chapter1.xhtml_p9)
*   Degrees of freedom, [173](#chapter4.xhtml_p173)
*   Descriptive statistics, [109](#chapter3.xhtml_p109), [144](#chapter4.xhtml_p144)
    *   max, [110](#chapter3.xhtml_p110)
    *   mean, [110](#chapter3.xhtml_p110)
    *   min, [110](#chapter3.xhtml_p110)
    *   standard deviation, [110](#chapter3.xhtml_p110)
    *   sum, [110](#chapter3.xhtml_p110)
*   Design, [394](#chapter7.xhtml_p394), [417](#chapter8.xhtml_p417)
*   Determinant, [116](#chapter3.xhtml_p116)
*   Dictionaries
    *   items, [69](#chapter2.xhtml_p69)
    *   keys, [68](#chapter2.xhtml_p68)
    *   values, [69](#chapter2.xhtml_p69)
*   Dispersion, [163](#chapter4.xhtml_p163)
*   dot command, [114](#chapter3.xhtml_p114)
*   dtype, [106](#chapter3.xhtml_p106)
*   Dupin, Charles, [21](#chapter1.xhtml_p21)
*   Durbin-Watson test, [307](#chapter6.xhtml_p307)

*   Eigenvalue, [116](#chapter3.xhtml_p116)
*   Eigenvector, [116](#chapter3.xhtml_p116)
*   Ethical implications, [9](#chapter1.xhtml_p9)
*   Expected value, [186](#chapter5.xhtml_p186)

*   F distribution, *see* [ANOVA](#index.xhtml_ieidx_141), [305](#chapter6.xhtml_p305), [305](#chapter6.xhtml_p305), [349](#chapter6.xhtml_p349)
*   Fermat, Pierre de, [16](#chapter1.xhtml_p16)
*   Fisher, Ronald Aylmer, [18](#chapter1.xhtml_p18)
*   Flow map, [20](#chapter1.xhtml_p20)
*   Function, [89](#chapter2.xhtml_p89)
    *   Definition, [89](#chapter2.xhtml_p89)

*   GAAP, [7](#chapter1.xhtml_p7)
*   Galton, Francis, [15](#chapter1.xhtml_p15)
*   Gauss, Carl Friedrich, [17](#chapter1.xhtml_p17), [224](#chapter5.xhtml_p224)
*   Gaussian distribution, [17](#chapter1.xhtml_p17), [116](#chapter3.xhtml_p116)
*   Giant panda, [121](#chapter3.xhtml_p121)
*   Google, [5](#chapter1.xhtml_p5)
*   Gosset, William Sealy, [18](#chapter1.xhtml_p18)
*   Graunt, John, [16](#chapter1.xhtml_p16)
*   Guinness, [18](#chapter1.xhtml_p18)

*   Harmonic mean, [159](#chapter4.xhtml_p159)
*   Heteroscedasticity, [326](#chapter6.xhtml_p326)
*   Histogram, [18](#chapter1.xhtml_p18), [118](#chapter3.xhtml_p118)
*   Homoscedasticity, [326](#chapter6.xhtml_p326), [330](#chapter6.xhtml_p330)
*   Hypothesis, [23](#chapter1.xhtml_p23), [247](#chapter5.xhtml_p247)
    *   Alternative, [251](#chapter5.xhtml_p251)
    *   Null, [251](#chapter5.xhtml_p251)
*   Hypothesis testing, [267](#chapter6.xhtml_p267), [268](#chapter6.xhtml_p268)
    *   Linear models, [376](#chapter6.xhtml_p376)
    *   One-sample, [312](#chapter6.xhtml_p312)
        *   *t*-test for the mean, [312](#chapter6.xhtml_p312), [378](#chapter6.xhtml_p378)
        *   *z*-test, [277](#chapter6.xhtml_p277)
        *   *z*-test for proportions, [316](#chapter6.xhtml_p316)
        *   Paired sample *t*-test, [338](#chapter6.xhtml_p338), [380](#chapter6.xhtml_p380)
        *   Wilcoxon matched pairs, [342](#chapter6.xhtml_p342), [380](#chapter6.xhtml_p380)
        *   Wilcoxon signed rank, [320](#chapter6.xhtml_p320), [378](#chapter6.xhtml_p378)
    *   Two-sample, [324](#chapter6.xhtml_p324)
        *   Independent, [325](#chapter6.xhtml_p325)
        *   Levene's test, [330](#chapter6.xhtml_p330)
        *   Mann-Whitney, [334](#chapter6.xhtml_p334), [379](#chapter6.xhtml_p379)
        *   Paired, [325](#chapter6.xhtml_p325)
        *   Two-sample *t*-test, [325](#chapter6.xhtml_p325), [379](#chapter6.xhtml_p379)
        *   Welch's test, [332](#chapter6.xhtml_p332)

*   Immutable object
    *   Strings, [49](#chapter2.xhtml_p49)
    *   Tuple, [49](#chapter2.xhtml_p49), [64](#chapter2.xhtml_p64)
*   INAOE, [4](#chapter1.xhtml_p4)
*   Incas, [13](#chapter1.xhtml_p13)
*   Indentation, [80](#chapter2.xhtml_p80)
*   Indexing, [54](#chapter2.xhtml_p54), [107](#chapter3.xhtml_p107)
    *   Colon notation (:), [54](#chapter2.xhtml_p54)
*   Infinite loop, [86](#chapter2.xhtml_p86)
*   Information criterion
    *   Akaike, [306](#chapter6.xhtml_p306)
    *   Bayesian, [306](#chapter6.xhtml_p306)
*   Intangible assets, [7](#chapter1.xhtml_p7)
*   Ishango bone, [12](#chapter1.xhtml_p12)

*   JSON, [95](#chapter2.xhtml_p95)

*   Klingon, [225](#chapter5.xhtml_p225)
*   Kurtosis
    *   Leptokurtic, [243](#chapter5.xhtml_p243)
    *   Mesokurtic, [243](#chapter5.xhtml_p243)
    *   Platykurtic, [243](#chapter5.xhtml_p243)

*   Lambda function, [93](#chapter2.xhtml_p93)
*   Laplace
    *   Pierre Simon, [182](#chapter5.xhtml_p182)
*   Laplace distribution, [17](#chapter1.xhtml_p17)
*   Laplace, Pierre Simon Marquis de, [16](#chapter1.xhtml_p16)
*   Least squares, [15](#chapter1.xhtml_p15)
*   Legendre, Adrien-Marie, [15](#chapter1.xhtml_p15)
*   Level of significance, [250](#chapter5.xhtml_p250)
*   Level of significance, [270](#chapter6.xhtml_p270)
*   Linear algebra, [100](#chapter3.xhtml_p100)
*   Linear correlation, [296](#chapter6.xhtml_p296)
*   Linear regression, [296](#chapter6.xhtml_p296), [301](#chapter6.xhtml_p301)
    *   Normal equation, [303](#chapter6.xhtml_p303)
*   List
    *   append, [56](#chapter2.xhtml_p56)
    *   Comprehension, [60](#chapter2.xhtml_p60)
    *   Concatenation, [56](#chapter2.xhtml_p56), [101](#chapter3.xhtml_p101)
    *   sort, [57](#chapter2.xhtml_p57)
    *   sorted, [58](#chapter2.xhtml_p58)
*   Log-likelihood, [306](#chapter6.xhtml_p306)
*   Logical operators, [80](#chapter2.xhtml_p80)

*   Machine learning, [9](#chapter1.xhtml_p9)
*   Manhattan distance, [15](#chapter1.xhtml_p15)
*   MATLAB, [403](#chapter7.xhtml_p403)
*   Matplotlib, [402](#chapter7.xhtml_p402)
*   Matrix, [101](#chapter3.xhtml_p101)
    *   Inverse, [114](#chapter3.xhtml_p114)
*   Matrix algebra, [114](#chapter3.xhtml_p114)
*   Matrix calculus, [100](#chapter3.xhtml_p100)
*   Max Planck Institute for Radio Astronomy, [4](#chapter1.xhtml_p4)
*   Mayans, [13](#chapter1.xhtml_p13)
*   Mean, [15](#chapter1.xhtml_p15), [152](#chapter4.xhtml_p152)
    *   Population, [152](#chapter4.xhtml_p152)
*   Mean deviation, [169](#chapter4.xhtml_p169)
*   Mendoza Codex, [13](#chapter1.xhtml_p13)
*   Microsoft, [6](#chapter1.xhtml_p6)
*   Minard, Charles Joseph, [20](#chapter1.xhtml_p20)
*   MIT Haystack Observatory, [4](#chapter1.xhtml_p4)
*   Mode, [15](#chapter1.xhtml_p15)
    *   Multi-modal, [147](#chapter4.xhtml_p147)
*   Modules, [96](#chapter2.xhtml_p96)
*   Moivre, Abraham de, [16](#chapter1.xhtml_p16)
*   Multicollinearity, [308](#chapter6.xhtml_p308)
*   Multivariate dataset, [142](#chapter4.xhtml_p142)
*   Mutable object
    *   List, [53](#chapter2.xhtml_p53)

*   Nightingale, Florence, [20](#chapter1.xhtml_p20)
*   Non-parametric statistics, [289](#chapter6.xhtml_p289), [309](#chapter6.xhtml_p309)
*   Normal distribution, [17](#chapter1.xhtml_p17), [190](#chapter5.xhtml_p190)
    *   Kurtosis, [238](#chapter5.xhtml_p238), [243](#chapter5.xhtml_p243), [285](#chapter6.xhtml_p285)
    *   Moments, [238](#chapter5.xhtml_p238), [239](#chapter5.xhtml_p239)
    *   Skewness, [238](#chapter5.xhtml_p238), [285](#chapter6.xhtml_p285)
*   Normality testing, [279](#chapter6.xhtml_p279)
    *   D’Agostino K-squared test, [285](#chapter6.xhtml_p285)
    *   Kolmogorov-Smirnov test, [288](#chapter6.xhtml_p288)
    *   Q-Q plot, [280](#chapter6.xhtml_p280)
    *   Shapiro Wilk, [282](#chapter6.xhtml_p282)
*   Numerical integration, [116](#chapter3.xhtml_p116)
*   Numerical optimisation, [117](#chapter3.xhtml_p117)
*   NumPy, [99](#chapter3.xhtml_p99), [100](#chapter3.xhtml_p100), [102](#chapter3.xhtml_p102), [104](#chapter3.xhtml_p104)
    *   Arrays, [102](#chapter3.xhtml_p102)
    *   Matrix, [104](#chapter3.xhtml_p104)
    *   Transpose, [105](#chapter3.xhtml_p105)

*   One-tailed test, [273](#chapter6.xhtml_p273)
*   Order statistic, [283](#chapter6.xhtml_p283)
*   Ordinary least squares, [303](#chapter6.xhtml_p303)

*   pandas, [99](#chapter3.xhtml_p99), [121](#chapter3.xhtml_p121), [421](#chapter8.xhtml_p421)
    *   agg(), [138](#chapter3.xhtml_p138)
    *   astype(), [126](#chapter3.xhtml_p126), [134](#chapter3.xhtml_p134)
    *   CSV, [130](#chapter3.xhtml_p130)
    *   Data types, [125](#chapter3.xhtml_p125)
    *   DataFrame, [122](#chapter3.xhtml_p122), [123](#chapter3.xhtml_p123)
    *   describe, [129](#chapter3.xhtml_p129)
    *   dropna(), [132](#chapter3.xhtml_p132)
    *   dtypes, [125](#chapter3.xhtml_p125)
    *   Excel, [130](#chapter3.xhtml_p130)
    *   Group by, [136](#chapter3.xhtml_p136)
    *   groupby(), [137](#chapter3.xhtml_p137)
    *   groups, [137](#chapter3.xhtml_p137)
    *   head, [124](#chapter3.xhtml_p124)
    *   iloc, [128](#chapter3.xhtml_p128)
    *   Index, [127](#chapter3.xhtml_p127), [128](#chapter3.xhtml_p128)
    *   info, [125](#chapter3.xhtml_p125)
    *   loc, [128](#chapter3.xhtml_p128)
    *   read_csv(), [131](#chapter3.xhtml_p131)
    *   rename(), [133](#chapter3.xhtml_p133)
    *   replace, [134](#chapter3.xhtml_p134)
    *   Series, [122](#chapter3.xhtml_p122)
    *   size(), [137](#chapter3.xhtml_p137)
    *   tail, [124](#chapter3.xhtml_p124)
*   Panel data, [121](#chapter3.xhtml_p121)
*   Papyrus, [13](#chapter1.xhtml_p13)
*   Parameter estimation, [118](#chapter3.xhtml_p118)
*   Parametric statistics, [309](#chapter6.xhtml_p309)
*   Partition values, [166](#chapter4.xhtml_p166)
*   Pascal, Blaise, [16](#chapter1.xhtml_p16)
*   Pearson correlation, [296](#chapter6.xhtml_p296), [377](#chapter6.xhtml_p377)
*   Pearson, Karl, [17](#chapter1.xhtml_p17), [224](#chapter5.xhtml_p224)
*   Percent point function, [186](#chapter5.xhtml_p186)
*   Percentiles, [119](#chapter3.xhtml_p119), [166](#chapter4.xhtml_p166)
*   Playfair, William, [20](#chapter1.xhtml_p20)
*   Plot
    *   Colours, [404](#chapter7.xhtml_p404)
    *   Grid, [406](#chapter7.xhtml_p406)
    *   Labels, [405](#chapter7.xhtml_p405)
    *   Lines, [404](#chapter7.xhtml_p404)
    *   Multiple, [407](#chapter7.xhtml_p407)
    *   Subplot, [407](#chapter7.xhtml_p407)
    *   Surface, [410](#chapter7.xhtml_p410)
    *   Title, [405](#chapter7.xhtml_p405)
*   Plotly, [428](#chapter8.xhtml_p428)
*   Plotting, [402](#chapter7.xhtml_p402)
*   Pooled standard deviation, [327](#chapter6.xhtml_p327)
*   Population, [142](#chapter4.xhtml_p142)
*   Power of a test, [271](#chapter6.xhtml_p271)
*   Probability, [179](#chapter5.xhtml_p179), [180](#chapter5.xhtml_p180), [182](#chapter5.xhtml_p182), [184](#chapter5.xhtml_p184)
    *   Conditional, [181](#chapter5.xhtml_p181)
    *   Cumulative, [184](#chapter5.xhtml_p184)
    *   Empirical, [180](#chapter5.xhtml_p180)
    *   Likelihood, [182](#chapter5.xhtml_p182)
    *   Posterior, [182](#chapter5.xhtml_p182)
    *   Prior, [182](#chapter5.xhtml_p182)
    *   Theoretical, [179](#chapter5.xhtml_p179)
*   Probability density function, [118](#chapter3.xhtml_p118), [185](#chapter5.xhtml_p185)
*   Probability distribution, [179](#chapter5.xhtml_p179), [182](#chapter5.xhtml_p182), [184](#chapter5.xhtml_p184), [185](#chapter5.xhtml_p185)
    *   Bernoulli, [197](#chapter5.xhtml_p197)
    *   Binomial, [201](#chapter5.xhtml_p201), [233](#chapter5.xhtml_p233)
    *   Chi-squared, [260](#chapter5.xhtml_p260)
    *   Continuous, [185](#chapter5.xhtml_p185), [223](#chapter5.xhtml_p223)
    *   Discrete, [185](#chapter5.xhtml_p185), [191](#chapter5.xhtml_p191)
    *   Hypergeometric, [208](#chapter5.xhtml_p208)
    *   Normal, [224](#chapter5.xhtml_p224)
    *   Poisson, [216](#chapter5.xhtml_p216)
    *   Standard Normal, [235](#chapter5.xhtml_p235)
    *   Student's *t*, [253](#chapter5.xhtml_p253)
    *   Uniform, [191](#chapter5.xhtml_p191)
    *   Z-score, [235](#chapter5.xhtml_p235)
*   Probability mass function, [185](#chapter5.xhtml_p185)
*   Programming, [33](#chapter2.xhtml_p33)
*   Python, [33](#chapter2.xhtml_p33)
    *   Anaconda, [38](#chapter2.xhtml_p38)
    *   Casting, [44](#chapter2.xhtml_p44)
    *   Commenting code, [40](#chapter2.xhtml_p40)
    *   Control flow, [80](#chapter2.xhtml_p80)
    *   easy-install, [38](#chapter2.xhtml_p38)
    *   Homebrew, [38](#chapter2.xhtml_p38)
    *   Indentation, [34](#chapter2.xhtml_p34)
    *   Interactive shell, [39](#chapter2.xhtml_p39)
    *   iPython notebook, [41](#chapter2.xhtml_p41)
    *   Iterable, [52](#chapter2.xhtml_p52)
    *   Jupyter notebook, [36](#chapter2.xhtml_p36), [41](#chapter2.xhtml_p41)
    *   Matplotlib, [37](#chapter2.xhtml_p37)
    *   Methods, [50](#chapter2.xhtml_p50)
    *   Miniconda, [38](#chapter2.xhtml_p38)
    *   Modules, [94](#chapter2.xhtml_p94)
    *   Monty Python, [33](#chapter2.xhtml_p33)
    *   Multiple assignation, [47](#chapter2.xhtml_p47)
    *   NumPy, [36](#chapter2.xhtml_p36)
    *   Object oriented, [50](#chapter2.xhtml_p50)
    *   pandas, [36](#chapter2.xhtml_p36)
    *   pip, [38](#chapter2.xhtml_p38)
    *   Portability, [37](#chapter2.xhtml_p37)
    *   REPL, [35](#chapter2.xhtml_p35)
    *   SciPy, [36](#chapter2.xhtml_p36)
    *   Scripts, [94](#chapter2.xhtml_p94)
    *   Seaborn, [37](#chapter2.xhtml_p37)
    *   shell, [38](#chapter2.xhtml_p38)
    *   Statsmodels, [37](#chapter2.xhtml_p37)
    *   Strings, [46](#chapter2.xhtml_p46)
    *   View object, [69](#chapter2.xhtml_p69)

*   Quartiles, [120](#chapter3.xhtml_p120), [166](#chapter4.xhtml_p166)
*   Queen Victoria, [21](#chapter1.xhtml_p21)
*   Quipu (Khipu), [13](#chapter1.xhtml_p13)

*   Radio telescope, [4](#chapter1.xhtml_p4)
*   Random number, [118](#chapter3.xhtml_p118)
*   Random variable, [183](#chapter5.xhtml_p183)
*   Range, [163](#chapter4.xhtml_p163)
*   Red panda, [121](#chapter3.xhtml_p121)
*   Relative frequency, [179](#chapter5.xhtml_p179), [184](#chapter5.xhtml_p184)
*   Root finding, [117](#chapter3.xhtml_p117)

*   Sample, [142](#chapter4.xhtml_p142)
*   Sankey diagram, [20](#chapter1.xhtml_p20)
*   Sankey, Matthew H. P. R., [20](#chapter1.xhtml_p20)
*   SciPy, [99](#chapter3.xhtml_p99), [102](#chapter3.xhtml_p102), [112](#chapter3.xhtml_p112)
*   Seaborn, [423](#chapter8.xhtml_p423)
*   Set, *see* [Collection](#index.xhtml_ieidx_65), [76](#chapter2.xhtml_p76)
    *   Difference, [78](#chapter2.xhtml_p78)
    *   Intersection, [77](#chapter2.xhtml_p77)
    *   Symmetric difference, [79](#chapter2.xhtml_p79)
    *   Union, [76](#chapter2.xhtml_p76)
    *   Update, [77](#chapter2.xhtml_p77)
*   shape, [105](#chapter3.xhtml_p105)
*   Simpson, Thomas, [15](#chapter1.xhtml_p15)
*   Skewness
    *   Fisher-Pearson coefficient, [242](#chapter5.xhtml_p242)
*   Slicing, [54](#chapter2.xhtml_p54), [107](#chapter3.xhtml_p107)
    *   Colon notation (:), [54](#chapter2.xhtml_p54)
*   Snow, John, [21](#chapter1.xhtml_p21)
*   Soroban, [12](#chapter1.xhtml_p12)
*   Spearman correlation, [308](#chapter6.xhtml_p308), [377](#chapter6.xhtml_p377)
*   Standard deviation, [17](#chapter1.xhtml_p17), [171](#chapter4.xhtml_p171), [173](#chapter4.xhtml_p173)
*   StarTrek, [5](#chapter1.xhtml_p5)
*   Statistical inference, [252](#chapter5.xhtml_p252)
*   Statistical learning, [12](#chapter1.xhtml_p12)
*   Statistical modelling, [267](#chapter6.xhtml_p267)
*   Statistical significance, [251](#chapter5.xhtml_p251)
*   Statistical test, [120](#chapter3.xhtml_p120)
*   Statistics, [1](#chapter1.xhtml_p1), [118](#chapter3.xhtml_p118), [141](#chapter4.xhtml_p141)
    *   Bayesian, [24](#chapter1.xhtml_p24)
    *   Descriptive, [22](#chapter1.xhtml_p22)
    *   Frequentist, [24](#chapter1.xhtml_p24)
    *   Inferential, [23](#chapter1.xhtml_p23)
    *   Introduction, [1](#chapter1.xhtml_p1)
    *   Nonparametric, [23](#chapter1.xhtml_p23)
    *   Parametric, [23](#chapter1.xhtml_p23)
*   String
    *   Concatenation, [47](#chapter2.xhtml_p47)
*   Support vector machine, [9](#chapter1.xhtml_p9)
*   Survival function, [273](#chapter6.xhtml_p273), [314](#chapter6.xhtml_p314)

*   Test statistic, [269](#chapter6.xhtml_p269)
*   The Matrix, [145](#chapter4.xhtml_p145)
*   Tufte, Edward, [395](#chapter7.xhtml_p395)
    *   Data-ink ratio, [396](#chapter7.xhtml_p396)
    *   Graphical elegance, [396](#chapter7.xhtml_p396)
    *   Graphical excellence, [395](#chapter7.xhtml_p395)
    *   Visual integrity, [395](#chapter7.xhtml_p395)
*   Tukey, John, [19](#chapter1.xhtml_p19)
    *   Tukey's test, [360](#chapter6.xhtml_p360)
*   Tuple
    *   zip, [65](#chapter2.xhtml_p65)
*   Two-tailed test, [273](#chapter6.xhtml_p273)
*   type (command), [44](#chapter2.xhtml_p44)
*   Typeface, [401](#chapter7.xhtml_p401)
*   Types, [43](#chapter2.xhtml_p43)
    *   Boolean, [80](#chapter2.xhtml_p80)
    *   Complex numbers, [49](#chapter2.xhtml_p49)
    *   Float, [43](#chapter2.xhtml_p43)
    *   Integer, [43](#chapter2.xhtml_p43)
    *   String, [46](#chapter2.xhtml_p46)

*   Unique elements, [111](#chapter3.xhtml_p111)
*   Univariate dataset, [142](#chapter4.xhtml_p142)
*   University College London, [18](#chapter1.xhtml_p18)
*   User experience, [8](#chapter1.xhtml_p8), [10](#chapter1.xhtml_p10)
*   UX, [10](#chapter1.xhtml_p10)

*   van Rossum, Guido, [33](#chapter2.xhtml_p33)
*   Variable, [23](#chapter1.xhtml_p23)
    *   Categorical, [142](#chapter4.xhtml_p142)
    *   Continuous, [142](#chapter4.xhtml_p142)
    *   Discrete, [142](#chapter4.xhtml_p142)
    *   Numerical, [142](#chapter4.xhtml_p142)
*   Variance, [17](#chapter1.xhtml_p17), [171](#chapter4.xhtml_p171), [172](#chapter4.xhtml_p172)
*   Vector, [101](#chapter3.xhtml_p101)
*   Visualisation, [383](#chapter7.xhtml_p383)
*   Vulcan, [144](#chapter4.xhtml_p144)

*   Whitespace, [80](#chapter2.xhtml_p80)
*   Wright, Edward, [15](#chapter1.xhtml_p15)