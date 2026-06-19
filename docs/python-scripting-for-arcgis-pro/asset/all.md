![](OEBPS/image/cover.jpg)

![Cover of Python Scripting for ArcGIS Pro, third edition, by Paul A. Zandbergen. A snakelike graphic filled with lines of code winds across a map colored in blue, purple and green.](OEBPS/image/cover.jpg)ivEsri Press, 380 New York Street, Redlands, California 92373-8100 Copyright © 2024 Esri. Third edition All rights reserved. print ISBN: 9781589488014 ebook ISBN: 9781589488021 The Library of Congress has designated the print edition as follows: 2024932402 The information contained in this document is the exclusive property of Esri or its licensors. This work is protected under United States copyright law and other international copyright treaties and conventions. No part of this work may be reproduced or transmitted in any form or by any means, electronic or mechanical, including photocopying and recording, or by any information storage or retrieval system, except as expressly permitted in writing by Esri. All requests should be sent to Attention: Director, Contracts and Legal Department, Esri, 380 New York Street, Redlands, California 92373-8100, USA. The information contained in this document is subject to change without notice. US Government Restricted/Limited Rights: Any software, documentation, and/or data delivered hereunder is subject to the terms of the License Agreement. The commercial license rights in the License Agreement strictly govern Licensee’s use, reproduction, or disclosure of the software, data, and documentation. In no event shall the US Government acquire greater than RESTRICTED/LIMITED RIGHTS. At a minimum, use, duplication, or disclosure by the US Government is subject to restrictions as set forth in FAR §52.227-14 Alternates I, II, and III (DEC 2007); FAR §52.227-19(b) (DEC 2007) and/or FAR §12.211/12.212 (Commercial Technical Data/Computer Software); and DFARS §252.227-7015 (DEC 2011) (Technical Data – Commercial Items) and/or DFARS §227.7202 (Commercial Computer Software and Commercial Computer Software Documentation), as applicable. Contractor/Manufacturer is Esri, 380 New York Street, Redlands, California 92373-8100, USA. Esri products or services referenced in this publication are trademarks, service marks, or registered marks of Esri in the United States, the European Community, or certain other jurisdictions. To learn more about Esri marks, go to links.esri.com/EsriProductNamingGuide. Other companies and products or services mentioned herein may be trademarks, service marks, or registered marks of their respective mark owners. For purchasing and distribution options (both domestic and international), please visit esripress.esri.com. 188530

# Preface

For those new to Python scripting, welcome to a whole new world! Programming has become an increasingly important aspect of the skill set of GIS professionals in many fields. Most GIS jobs require at least some experience in programming, and Python is often at the top of the list. If you are looking to jump-start your GIS programming skills, this book is for you.

Python scripting allows you to automate tasks in ArcGIS^® Pro that would be cumbersome using the regular menu-driven interface. For example, consider having to convert 1,000 shapefiles into feature classes in a geodatabase. You could run the appropriate tool 1,000 times to complete the task, but surely there must be a more efficient and robust way to do it. That’s where Python scripting comes in, and you need only a handful of lines of code to carry out the task. About halfway through the book, you will write a script that does exactly that.

Before getting further into the contents of this book, a bit of history is in order. In 2013, Esri^® Press published Python Scripting for ArcGIS. I wrote the book to serve as an easy-to-understand introduction to Python as a means of creating scripts for ArcGIS Desktop. At the time, ArcGIS Desktop was version 10.1 and used Python version 2\. The book quickly became popular among students and professionals, but several years later the book was no longer up-to-date.

ArcGIS Pro was released in 2015 and further established Python as the preferred scripting language within the ArcGIS platform. ArcGIS Pro uses Python version 3, which is significantly different from version 2\. As the industry started to shift from ArcGIS Desktop 10.*x* to ArcGIS Pro, interest grew in an updated version of the book. Both the changes in ArcGIS and the differences in Python versions necessitated a completely new book—not just minor code updates to the existing book.

The second edition of this book was released in 2020 and was written for ArcGIS Pro 2.5, which used Python 3.6.9\. Changes in the ArcGIS Pro software have prompted this third edition. The current book is written for ArcGIS Pro 3.2, which uses Python 3.9.18\. Most of the code in the current book will work in earlier versions of ArcGIS Pro, except for the most recently added functionality. As new functionality is added to future releases of ArcGIS Pro, the code in this book will continue to work. However, much of the code will not work in ArcGIS Desktop 10.*x*.

This book is designed to make the power of Python scripting available to those who have limited experience writing code. The book starts with the basics, such as what scripting is and how to write and run simple lines of code. Following this, the book covers how to write scripts that work with spatial data in ArcGIS Pro. A good familiarity with ArcGIS Pro is assumed, including managing data, creating cartographic output, and running tools. You should also be familiar with the basic concepts of GIS, including coordinate systems, data formats, table operations, and basic spatial analysis methods. If you have some experience in writing code in any programming language, it will be helpful but is not required.

Why Python? For a couple of reasons. First, Python is free and open source, meaning it can be freely distributed and shared. Second, it is a powerful and versatile programming language although still relatively easy to learn. Third, Python is the preferred language for working with ArcGIS Pro, which is strongly reflected in the functionality of the software.

Although Python is part of the installation of ArcGIS Pro, it is important to remember that Python was not developed by Esri. A large and active Python community maintains and continues to improve Python. As you learn the fundamentals of Python in this book, the additional benefit is that you may find other uses for Python beyond working with ArcGIS Pro. Many introductory computer science courses use Python to explain fundamental concepts in computer programming. This book introduces you to some of these fundamentals, but the emphasis is on writing code specifically designed to work with spatial data in ArcGIS Pro.

There is no ArcGIS-specific version of the Python language, so you can also use any of the general Python books to start learning Python syntax. However, the tasks you work with in ArcGIS Pro, such as managing feature classes, creating geometry objects, and running geoprocessing tools, are different from the more generic tasks used as examples in other Python books. This lack of geospatial content makes it difficult for an experienced ArcGIS Pro user to pick up a general Python book and start writing scripts for ArcGIS Pro. Students and professionals alike will benefit greatly from this book, which covers Python with a specific emphasis on writing scripts for ArcGIS Pro.

The primary audience for this book is experienced ArcGIS Pro users who want to learn Python but who have limited programming or scripting experience. Those already familiar with writing scripts in Python for ArcGIS Desktop 10.*x* may want to focus on the content that is significantly different relative to the Python Scripting for ArcGIS book, including chapter 2 on working with Python editors and chapter 11 on map scripting. Several chapters have also been expanded compared with the previous book, including chapter 4 on Python fundamentals, chapter 8 on manipulating spatial and tabular data, chapter 9 on working with geometries, and chapter 10 on rasters.

This book is also intended for upper-division undergraduate and graduate courses in GIS. Many colleges and universities teach courses in GIS programming, which has become one of the core skills in GIS degrees and specializations.

This book contains 11 chapters. The first few chapters cover setting up a Python editor to work with ArcGIS Pro and the fundamentals of geoprocessing in ArcGIS Pro, as well as the fundamentals of the Python language. Depending on your background and experience, you may already be familiar with some of this material. The remaining chapters cover writing Python scripts that work with spatial data. This includes chapters on running tools in Python, describing data, manipulating and creating data, working with raster data, and map scripting. By the end of the book, you will be able to write Python scripts to automate tasks in ArcGIS Pro.

Although this book covers the fundamentals of writing Python scripts to work with ArcGIS Pro, other skills will help you take full advantage of the benefits of using Python. Once you complete this book, the next logical step is to continue with the book Advanced Python Scripting for ArcGIS Pro, also published by Esri Press (2024). That book covers more advanced topics, including creating script tools and Python toolboxes; sharing tools; managing packages using conda; using third-party packages other than ArcPy™; migrating scripts and tools from ArcGIS Desktop 10.*x* to ArcGIS Pro; and using the ArcGIS API for Python and Jupyter Notebook. These topics follow logically on the topics covered in Python Scripting for ArcGIS Pro.

The chapters in this book are accompanied by exercises that reinforce the concepts covered in the chapters. These exercises and the data are online, at [links.esri.com/PythonPro3rdEditionData](https://links.esri.com/PythonPro3rdEditionData). For general book information, go to [links.esri.com/PythonPro3rdEdition](https://links.esri.com/PythonPro3rdEdition). You should first read each chapter and then complete the accompanying exercise before moving on to the next chapter. Depending on your learning style and familiarity with coding, you can try out some of the code in the chapters as you read them, but you can also read the entire chapter first, and then start the exercise. You should complete the chapters and exercises in order because the concepts introduced in each chapter build on the preceding ones. To complete the exercises, you must have ArcGIS Pro 3.2 or later installed on your computer.

This book will teach you the techniques to automate tasks in ArcGIS Pro. Perhaps by the end of the book, you will become a Python aficionado, or perhaps you will simply be able to save yourself hours of work by using one of the scripts from the book. Whatever the case, beyond the specific skills of writing Python scripts for ArcGIS Pro, you will learn the basic logic of writing code. This knowledge will be helpful beyond the specific task at hand. My hope is that the book will contribute to demystifying what “writing code” really is for those who may be a little intimidated. And that it will show that writing code is not difficult to learn. Coding as an approach to solving problems is not only a powerful tool but is also applicable to many endeavors. I sincerely hope this book will allow you to experience the versatility and power of Python coding.

Paul A. Zandbergen

Vancouver, BC, Canada

# Acknowledgments

A book of this scope materializes only with the support of many individuals.

First, I would like to recognize the numerous students in my courses over the years at several institutions. You learn something best by teaching it to others, and I’m fortunate to have worked with many aspiring GIS professionals interested in learning Python. Much of what I know about what needs to go in a book like this, I have learned from them.

The contributions of the staff at Esri Press cannot be underestimated. Their ongoing feedback throughout the writing and editing of the manuscript has been invaluable. Other Esri staff members also have left their mark on the book, especially Noah Krach, David Wynne, Jeff Barrette, and Nawajish Noman. Their insider perspectives have made the book more accurate and more complete.

Since the publication of the first book, Python Scripting for ArcGIS, I have received a lot of feedback from numerous students, instructors, GIS professionals, and anonymous reviewers. I’ve done my best to incorporate all that I’ve learned from them into this new book.

I would also like to thank my parents, who always encouraged me to seek a career path that would allow me to fulfill my curiosity about the world while at the same time trying to make it a better place.

Most importantly, this book would not be possible without the continued support of my family. Marcia, Daniel, and Sofia, thank you for believing in me and allowing me to pursue my passions.

Paul A. Zandbergen

Vancouver, BC, Canada

# Chapter 1 Introducing Python

## 1.1 Introduction

Python is a programming language that is both simple and powerful. For those who have struggled to learn programming languages, this fact may come as a pleasant surprise. This chapter describes some of the main features of Python and its use as a programming language to write scripts for ArcGIS^® Pro. The logic and structure of Python Scripting for ArcGIS Pro, third edition, is described, followed by examples of how Python is used.

This book represents a completely updated and revised version of Python Scripting for ArcGIS, published by Esri Press (Redlands, California) in 2013, which was written for ArcGIS Desktop 10.x. The current book is written for ArcGIS Pro. Not only does it incorporate the changes in the ArcGIS software and the Python programming language, but it also includes functionality not previously available in ArcGIS.

## 1.2 Exploring the features of Python

Python has several features that make it the programming language of choice for working with ArcGIS Pro. Among them:

It is **simple and easy to learn**. Python is easy to learn compared with other highly structured programming languages such as C++. The <dfn id="PythonScr-1.xhtml_syntax" class="calibre20">syntax</dfn>, or rules that define the combinations of symbols that form correctly structured statements or expressions, is simple, which gives you more time to focus on solving problems rather than learning the language itself. Key terms used in each chapter appear in blue and are included alphabetically at the end of the chapter.

It is **free and open source**. Python is <dfn id="PythonScr-1.xhtml_free_and_open-source_software_(FOSS)" class="calibre20">free and open-source software (FOSS)</dfn>. You can freely distribute copies of the software, read the source code, make changes to it, and use pieces of it in new free programs. One of the reasons Python works so well is that it has been created, and is constantly being improved, by an active and dedicated user community. The FOSS nature of Python makes it possible for Esri^® to distribute Python within its ArcGIS Pro software.

It is **cross-platform**. Python is supported on different platforms, including Windows, macOS, and Linux. Python programs work on any of these platforms with minimal change or often no change. Because ArcGIS Pro runs only on Windows, it may not seem like a big advantage, but the user community for Python is large, in part because of its <dfn id="PythonScr-1.xhtml_cross-platform" class="calibre20">cross-platform</dfn> nature.

It is **interpreted**. Many programming languages require that a program be converted from the source language, such as C++, into binary code that the computer can understand. This conversion requires a compiler with various options. Python is an <dfn id="PythonScr-1.xhtml_interpreted_language" class="calibre20">interpreted language</dfn>, which means it does not need compilation to binary code before you run it. You simply run the program directly from the source code, which makes Python easier to work with and much more portable than some other programming languages.

It is <dfn id="PythonScr-1.xhtml_object_oriented" class="calibre20">object oriented</dfn>. Python is an <dfn id="PythonScr-1.xhtml_object-oriented_programming_(OOP)" class="calibre20">object-oriented programming (OOP)</dfn> language. An object-oriented program involves a collection of interacting objects, as opposed to the conventional list of tasks. Many modern programming languages support object-oriented programming.

These features make Python one of the most popular programming languages in the world, and its popularity continues to grow. It has become a widely used language for teaching introductory computer programming courses in colleges and universities. The popularity of Python also means numerous resources are available for learning it.

Python has many other benefits, including that its open-source nature leads to the development of numerous third-party packages that can be installed to add functionality.

It is important to recognize that Python was not created to work specifically with GIS software or geospatial datasets. It is a general-purpose programming language used for numerous tasks, from developing web apps to creating games and from automating operating system procedures to developing machine learning algorithms. This versatility means that the Python skills you learn in this book will also be helpful for tasks other than those related to GIS. And perhaps because of its general-purpose nature, Python is widely used in the geospatial community. This adaptability is, in part, because Python is easy to learn and can be used for many different tasks, but it is also because Python has a large developer community, and with it, a growing library of packages to extend its functionality, including for geospatial tasks. Esri has fully embraced Python as one of the key programming languages to work with ArcGIS Pro. Several other GIS software applications also use Python as a programming language, and your investment in learning Python will pay off beyond its use in ArcGIS Pro.

## 1.3 Scripting versus programming

Although Python is a programming language, it is often referred to as a scripting language. So what is the difference? In general, a <dfn id="PythonScr-1.xhtml_scripting_language" class="calibre20">scripting language</dfn> refers to automating certain functionality within another program, whereas a <dfn id="PythonScr-1.xhtml_programming_language" class="calibre20">programming language</dfn> involves the development of more sophisticated multifunctional applications. Scripting is a programming task that allows you to connect diverse existing components to accomplish a new, related task. Scripting is the glue that allows you to put various existing elements together. Programming, on the other hand, allows you to build components from scratch, as well as the applications that incorporate these components. Languages that work with these lower-level primitives and the raw resources of the computer are referred to as <dfn id="PythonScr-1.xhtml_system_language" class="calibre20">system languages</dfn>. Examples of system languages include C++ and .NET languages such as C#. Scripting languages use built-in higher-level functions and mask some of the details that a system language manages. Examples of scripting languages include Python, Perl, PHP, R, and Ruby.

Esri, for example, relies primarily on C++ as the programming language to create ArcGIS Pro software and all the components, or objects, in the software. You can then use .NET languages to write your own software that uses these same objects as well as create your own objects. However, you can also use scripting to access the existing functionality of ArcGIS Pro and connect those functions in new ways to extend that functionality.

One of the strengths of Python is that it is both a scripting language and a programming language, although it does not have quite the depth of a system language such as C++. You can use it for relatively simple scripts as well as more advanced programming tasks. The focus of this book is writing Python <dfn id="PythonScr-1.xhtml_script" class="calibre20">scripts</dfn> to carry out tasks in ArcGIS Pro. Python can also be used for application development, but these aspects of using Python are not addressed in this book. Python is used here as an interpreted language to work directly with the existing functionality in ArcGIS Pro.

## 1.4 Using scripting in ArcGIS Pro

ArcGIS Pro provides support for the use of Python as a scripting language. Python can access all the tools available in ArcGIS Pro, including those that are part of an extension. This feature makes Python scripting an attractive and efficient method for automating tasks. Although the same automation can be accomplished using a system language such as C++ or a .NET language, scripting often requires much less effort.

Python scripting has become a fundamental tool for GIS professionals to extend the functionality of ArcGIS Pro and automate workflows. In earlier releases of ArcMap™ software, a typical approach was to use the built-in Visual Basic for Applications (VBA) programming tools. With ArcMap 10.x, VBA was largely replaced with Python, and the use of Python is only strengthened within ArcGIS Pro. Although application development will continue to employ languages such as those used by .NET, Python has several advantages, especially for GIS professionals who are not full-time programmers.

As the scripting language of choice to work with ArcGIS Pro, Python is included in every ArcGIS Pro installation. Python is also directly embedded in many tools in ArcGIS Pro. For example, Python is one of the standard expression types for field calculations. As another example, several geoprocessing tools in ArcGIS Pro consist of Python scripts, even though the casual user does not necessarily notice this fact (or need to). Esri has officially embraced Python as the preferred scripting tool for working with desktop ArcGIS, and ArcGIS Pro includes further integration of Python within the desktop software interface.

## 1.5 Python history and versions

Python was created by Guido van Rossum at the Centrum voor Wiskunde en Informatica (CWI) in the Netherlands and was first released in 1991. Van Rossum remained active in the ongoing development of Python but was joined by numerous contributors. The name Python was inspired by the British comedy group Monty Python—it is a common misconception that the name has anything to do with the snake species.

Python’s features include basic <dfn id="PythonScr-1.xhtml_data_type" class="calibre20">data types</dfn> such as strings, numbers, lists, and dictionaries, as well as many advanced elements common in object-oriented programming languages. The robustness of Python reflects the need to include the basic features that all programmers need, as well as more advanced functionality that is common in other, more complex programming languages.

Compared with other languages, Python has gone through a limited number of versions, reflecting a philosophy of incremental change and backward compatibility. Python 2 was introduced in 2000, and its most recent (and final) version is 2.7\. With every version, new features were added, and over time some inconsistencies and design flaws crept into the code. Python 3 was released in 2008 as a major overhaul, with the primary goal to clean up the code base and remove redundancy. The most recent version at the time of this writing is 3.12.

Some of the changes made in Python 3 are fundamental, which result in breaking with the <dfn id="PythonScr-1.xhtml_backward_compatibility" class="calibre20">backward compatibility</dfn> philosophy of Python. As a result, not all code written in Python 3 will work in Python 2\. Some of the new functionality added in Python 3 has been added to Python 2, a process known as <dfn id="PythonScr-1.xhtml_backporting" class="calibre20">backporting</dfn>. With careful attention to detail, you can write code that works in both versions.

Both versions of Python are currently in use, which can be confusing. The two versions will continue to coexist for some time, but officially maintenance of Python 2.7 stopped in 2020\. Any existing code will continue to work, but no further improvements will be made to version 2.7\. Chapter 4 covers the fundamentals of the Python language. Important for now is to address how the two versions relate to ArcGIS Pro.

When Python was first selected as the scripting language to work with ArcMap 9.0, the version selected was Python 2\. Since then, every new version of ArcGIS Desktop software has installed with the current version of Python 2\. For example, ArcGIS Desktop 10.8.2 uses Python 2.7.18\. When ArcGIS Pro was developed, it was designed from the beginning to use Python 3\. At the time of writing, the most recent release of ArcGIS Pro is version 3.2, and this version works with Python 3.9.18\. The choice of Python 3 was logical because of the impending retirement of Python 2, but it was also facilitated by the availability of other Python packages in version 3 that were not available when ArcGIS Desktop 10.0 was introduced in 2010.

The fact that ArcGIS Desktop 10.x uses Python 2.7, whereas ArcGIS Pro uses Python 3.9, has many implications. If you are going to write scripts for both versions, you must learn the differences between the two versions of Python, as well as the functionality of ArcGIS Desktop 10.x and ArcGIS Pro. The same applies if you are already an experienced Python programmer and are planning to migrate scripts and tools from ArcGIS Desktop 10.x to ArcGIS Pro. Many resources and utilities exist to assist with this conversion.

The purpose of this book is to focus on writing scripts for ArcGIS Pro using Python 3\. Some of the most relevant differences between ArcGIS Desktop 10.x and Python 2.7 are mentioned in selected chapters, but all the code in the book is written for ArcGIS Pro and Python 3\. Although Python code is not 100 percent backward compatible between versions 3 and 2, it is, in principle, possible to write Python code that works for both versions. However, because of fundamental differences between ArcGIS Desktop 10.x and ArcGIS Pro, many scripts written for one version are unlikely to work in the other. Nonetheless, sometimes the differences are small.

If you are relatively new to learning ArcGIS, the only desktop software you may be familiar with is ArcGIS Pro. Good familiarity with ArcGIS Pro is expected for users of this book, but experience with Python is not required. If you are familiar only with ArcGIS Pro, you can essentially ignore the occasional note that refers to ArcGIS Desktop 10.x or Python 2.

## 1.6 The structure of this book

Python Scripting for ArcGIS Pro consists of 11 chapters that explain the structure and syntax of Python and illustrate how to write scripts for ArcGIS Pro. Sample code is provided throughout the text. Review questions are included at the end of each chapter for discussion.

Chapter 1 introduces Python, explains why Python is used for writing scripts for ArcGIS Pro, and illustrates several example scripts that were developed using Python.

Chapter 2 explains how to use Python editors to write and test your code. Several different editors are used in this book, including IDLE and PyCharm. Chapter 2 also describes the Python window in ArcGIS Pro, which allows you to run one or several lines of Python code directly from within ArcGIS Pro. Code written in the Python window can be saved to a script, and existing code from a script can be loaded into the Python window.

Chapter 3 introduces the ArcGIS geoprocessing framework, including the use of tools and the ModelBuilder™ application. Experienced ArcGIS Pro users will be familiar with most of the material, but a good review will be beneficial. Knowing what is possible with the existing set of geoprocessing tools will be helpful in writing effective scripts. Similarly, Python scripts and ModelBuilder are often used in combination, so a good knowledge of ModelBuilder is recommended to get the most from Python scripting.

Chapter 4 explains the fundamentals of the Python language, including the use of data types and data structures, variables, keywords, statements and expressions, methods, functions, and modules; controlling workflow; and best practices for writing scripts. Chapter 4 covers the basic syntax of Python for the novice Python user. Experienced Python users will be familiar with this material.

Chapter 5 describes ArcPy, which makes it possible to perform many of the tasks commonly carried out in ArcGIS Pro using Python. ArcPy includes numerous modules, classes, and functions, which provide an effective way to integrate ArcGIS Pro and Python. Chapter 5 also includes working with data paths, environment settings, and licenses.

Chapter 6 includes techniques for data exploration, including describing data, as well as working with lists to characterize data before using it in other operations.

Chapter 7 describes error-handling techniques for anticipating common errors and making your code more robust. The code debugging environment, which allows you to test your code interactively, is also covered.

Chapter 8 introduces how to manipulate spatial and tabular data, including the use of cursors, searching for data, and working with tables and fields. The lessons in this chapter make it possible to use Python to run SQL queries on spatial data and to write expressions for field calculations.

Chapter 9 describes how to work with the geometric properties of spatial objects, including how to use the properties of existing features and create new features.

Chapter 10 describes how to work with rasters in Python, including the tools of the ArcGIS Spatial Analyst™ extension. The Spatial Analyst module of ArcPy contains many specialized map algebra operators and other classes for using rasters in spatial analysis.

Chapter 11 describes the ArcPy mapping module for automating mapping tasks. This chapter includes working with projects, maps, and layers, as well as exporting and printing layouts.

If you are an experienced developer and have already written scripts and tools in Python for ArcGIS Desktop 10.x and are looking to upgrade your skills to make the move to ArcGIS Pro, many of the chapters in this book will cover material you already know. You may want to focus on chapters that cover materials that have changed the most relative to the Python Scripting for ArcGIS book that was written for ArcGIS Desktop 10.x. These chapters include chapter 2 on working with Python editors and chapter 11 on map scripting.

Several chapters are also expanded and improved substantially compared with the previous book. Chapter 4 on Python fundamentals is completely revised to update all the syntax to Python 3, and new sections are added on working with tuples, dictionaries, and sets; print formatting; Boolean logic; working with long lines of code; and file management. Chapter 8 has a new section on Python expressions for field calculations. Chapter 9 is expanded substantially with more examples on how to work with geometry objects. Chapter 10 on rasters has new sections on the expanded functionality of the Image Analyst and Spatial Analyst extensions, as well as working with the Raster Cell Iterator and using raster functions.

Several important topics with respect to Python scripting for ArcGIS Pro are not included in this book to maintain a manageable length. These topics are covered in the book Advanced Python Scripting for ArcGIS Pro, second edition (Esri Press, 2024). Topics include creating script tools and Python toolboxes; sharing tools; managing packages using conda; using third-party packages other than ArcPy; migrating scripts and tools from ArcGIS Desktop 10.x to ArcGIS Pro; and using the ArcGIS API for Python and Jupyter Notebook. These topics follow logically on the topics covered in the current book. Therefore, if you have mastered all the topics in Python Scripting for ArcGIS Pro, the next logical step is to continue with Advanced Python Scripting for ArcGIS Pro.

## 1.7 Exploring how Python is used

This section uses several examples to illustrate how Python is used to create scripts for working with ArcGIS Pro. These examples resemble the scripts used in later chapters in this book. One of the reasons for presenting these examples is for you to become familiar with looking at Python code. One of the best ways to learn how to write code is to work with existing examples. You are not expected to fully understand the code at this point, but the examples will give you a flavor of what is to come.

### Example 1: Copying shapefiles to a geodatabase

A common task in ArcGIS Pro is to copy datasets from one format to another. For example, consider the scenario in which you have several shapefiles in a folder, and you must copy these shapefiles to a new feature dataset inside a file geodatabase. In addition, you want to copy only the polygon shapefiles. The figure shows a typical folder with several shapefiles.

![Catalog view of a folder called Data with five shapefiles, including two polygon shapefiles.](OEBPS/image/ch01_fig001.jpg)

Accomplishing this task in ArcGIS Pro requires running several tools. You must run Create File Geodatabase and Create Feature Dataset to establish the desired database structure. Then you have several options to copy the shapefiles, including Feature Class to Feature Class, Feature Class to Geodatabase, or Copy Features. In ArcGIS Pro, you typically must run these tools for every shapefile you want to copy. The Feature Class to Geodatabase tool allows you to use multiple shapefiles as input features, but they must be selected manually in the tool dialog box. Running these tools for a handful of shapefiles is not difficult, but what if you had 100 or more shapefiles to copy? Running the tools 100 times would be cumbersome and prone to errors. This is where a Python script is beneficial.

The following script accomplishes the task. Read through the script to see whether you can follow the general logic of the script.

```
import arcpy, osÍws = "C:/Data"
gdb = "Database.gdb"
prj = "myprojection.prj"
arcpy.env.workspace = ws
arcpy.CreateFileGDB_management(ws, gdb)
sr = arcpy.SpatialReference(os.path.join(ws, prj))
arcpy.CreateFeatureDataset_management(gdb, "Polygons", sr)
fc_list = arcpy.ListFeatureClasses()
for fc in fc_list:
    fc_desc = arcpy.Describe(fc)
    if fc_desc.shapeType == "Polygon":
        newfc = os.path.join(gdb, "Polygons", fc_desc.basename)
        arcpy.CopyFeatures_management(fc, newfc)
```

The same code is also shown as a completed script in a Python editor.

![Code as a completed script.](OEBPS/image/ch01_fig002.jpg)

There is no expectation that you fully understand the code at this point. The next chapters walk you through how to write and run this type of script. Chapter 2 on Python editors explains where to write this code. Chapter 4 on Python fundamentals explains the syntax used in a Python script. Chapters 5 and 6 cover the fundamentals of ArcPy to use geoprocessing tools in a Python script.

The example script can do more than what geoprocessing tools can do, such as creating a list of all the shapefiles in a folder and filtering out only those that consist of polygons. Without scripting, these are manual tasks in ArcGIS Pro.

The result of running the script is a new geodatabase with a feature dataset containing the copied polygon feature classes.

![Catalog view of Data folder.](OEBPS/image/ch01_fig003.jpg)

<details id="1"><summary>Description</summary>

Data folder contains a file geodatabase called Database.gdb, a feature dataset called Polygons, and two polygon feature classes called parks and zip.</details> 

The 14 lines of carefully written code automate the entire task. The script can process any number of inputs because the code is written to read and process the contents of a folder, regardless of how many shapefiles are included. The cumbersome and repetitive task of manually copying 100 or more shapefiles is replaced by a single run of the Python script. Of course, it takes skill, time, and effort to develop the script, but once the script is written, it can be used multiple times and revised for different scenarios.

The bottom line is that the time and effort that go into writing a script are typically offset by the time savings that result from using the script to automate repetitive tasks.

### Example 2: Creating points along a line

The next example is a bit more complex in terms of the Python code. Consider the example of a feature class containing one or more polylines. The task is to create points placed along each polyline at regularly spaced intervals. It requires reading the geometry of each feature and creating points based on the properties of the geometry relative to the interval. The figure shows an example of regularly spaced points along a polyline to illustrate what the Python script accomplishes.

![On the left side is a single polyline, and on the right side is the same polyline overlaid with regularly spaced points.](OEBPS/image/ch01_fig004.jpg)

The following script accomplishes the task. Read through the script to see whether you can follow the general logic. Notice how comments are added to make it easier to understand how the script works. The script includes options to place points by distance or by percentage, and an option to include the endpoints or not include img src=them.

```
# Import modules and set workspace
import arcpy, os
home = "C:/Data"
arcpy.env.workspace = home
# Script parameters
in_fc = "route.shp"
out_fc = "points9.shp"
interval = 500
use_percent = False
end_points = True
# Create output feature class
desc = arcpy.Describe(in_fc)
sr = desc.spatialReference
arcpy.CreateFeatureclass_management(home, out_fc, "POINT", 
                                    "", "", "", sr)
# Add a field to transfer FID from input
fid_name = "NEW_ID"
arcpy.AddField_management(out_fc, fid_name, "LONG")
# Create new points based on input lines
with arcpy.da.SearchCursor(in_fc, ["SHAPE@", "OID@"]) as search_cur:
     with arcpy.da.InsertCursor(out_fc, ["SHAPE@", 
                                fid_name]) as insert_cur:
        for row in search_cur:
            line = row[0]
            if line:
                if end_points:
                    insert_cur.insertRow([line.firstPoint, row[1]])
                cur_length = interval
                max_position = 1
                if not use_percent:
                    max_position = line.length
                while cur_length < max_position:
                      insert_cur.insertRow(
                              [line.positionAlongLine(cur_length, 
                              use_percent), row[1]])
                    cur_length += interval
                if end_points:
                    insert_cur.insertRow([line.lastPoint, row[1]])
```

The same code is also shown as a completed script in a Python editor.

![Python script shown in a Python editor with the same code as in the text.](OEBPS/image/ch01_fig005.jpg)

Again, there is no expectation that you fully understand the code at this point, but you can probably identify elements that look familiar, especially with the help of the comments shown in red, with number signs in front.

This example script is longer and more complex than the first example. If you have not worked with Python or other programming languages, this code can look intimidating. However, the purpose of this book is to make you familiar with Python syntax and the logic behind it for carrying out tasks in ArcGIS Pro. The specific skills necessary to write this example script are explained in chapters 8 and 9\. By the end of the book, you will be able not only to understand this script, but also to write scripts of similar complexity. With each chapter, your skills will build gradually, from writing your first line of code to authoring complex scripts that automate workflows in ArcGIS Pro.

Even if you are just starting to learn how to write Python scripts, you can benefit from these examples because they provide insight into why you would develop such scripts in the first place. Perhaps you have been using ArcGIS Pro for a while and have wondered why there is not a tool for a certain task. Or you have established a workflow that requires many repetitive tasks, and you are looking for a way to automate the steps. Having a strong motivation to develop a specific script will make it easier as you embark on learning the fundamentals of writing scripts.

Once you learn the basics of how to use Python for writing scripts, you will find that one of the best ways to keep learning Python scripting is to work with existing code. Using example code can also speed up the process of writing your own scripts. Soon you will be on your way to writing scripts that automate your own workflows.

## Points to remember

*   ArcGIS Pro supports the use of scripting to automate workflows. Python is the preferred scripting language for working with ArcGIS Pro.
*   Python is not created by Esri. It is an open-source programming language and therefore can be distributed for free by third parties, including Esri.
*   Python is easy to use. There is a large user community, and there are many resources for learning Python. A growing set of packages for use in Python provide additional functionality.
*   ArcGIS Pro works with Python 3, whereas ArcGIS Desktop 10.x works with Python 2\. This book covers only the use of ArcGIS Pro and Python 3\. The Esri Press title Python Scripting for ArcGIS covers the use of Python 2 and ArcGIS Desktop 10.x.
*   One of the strengths of Python is that it is both a scripting language and a programming language. You can use it for relatively simple scripts as well as for more advanced programming tasks. Using Python to develop scripts for ArcGIS Pro is the focus of this book.
*   Python is an interpreted language, which means it does not need to be compiled. Python scripts are run directly from the source code, making Python easier to work with and more portable than code in compiled languages such as C#.
*   One of the best ways to continue learning Python scripting is to examine the work published by others. Many published examples of Python scripts developed for ArcGIS Pro are available.

## Key terms

*   <dfn class="calibre20">[backporting](#PythonScr-1.xhtml_backporting)</dfn>
*   <dfn class="calibre20">[backward compatibility](#PythonScr-1.xhtml_backward_compatibility)</dfn>
*   <dfn class="calibre20">[cross-platform](#PythonScr-1.xhtml_cross-platform)</dfn>
*   <dfn class="calibre20">[data type](#PythonScr-1.xhtml_data_type)</dfn>
*   <dfn class="calibre20">[free and open-source software (FOSS)](#PythonScr-1.xhtml_free_and_open-source_software_(FOSS))</dfn>
*   <dfn class="calibre20">[interpreted language](#PythonScr-1.xhtml_interpreted_language)</dfn>
*   <dfn class="calibre20">[object oriented](#PythonScr-1.xhtml_object_oriented)</dfn>
*   <dfn class="calibre20">[object-oriented programming (OOP)](#PythonScr-1.xhtml_object-oriented_programming_(OOP))</dfn>
*   <dfn class="calibre20">[programming language](#PythonScr-1.xhtml_programming_language)</dfn>
*   <dfn class="calibre20">[script](#PythonScr-1.xhtml_script)</dfn>
*   <dfn class="calibre20">[scripting language](#PythonScr-1.xhtml_scripting_language)</dfn>
*   <dfn class="calibre20">[system language](#PythonScr-1.xhtml_system_language)</dfn>
*   <dfn class="calibre20">[syntax](#PythonScr-1.xhtml_syntax)</dfn>

## Review questions

*   What are some of the key features of Python that make it suitable as a scripting language to work with ArcGIS Pro?
*   What does it mean that Python is an interpreted language?
*   What are some of the differences between scripting and programming?
*   Which version of Python is used with ArcGIS Pro?
*   What are some of the reasons to invest time and effort into learning Python?
*   What is the main goal of developing scripts for ArcGIS Pro using Python?

# Chapter 2 Working with Python editors

## 2.1 Introduction

This chapter introduces the use of Python editors, or integrated development environments (IDEs), to write and test your scripts. Many different IDEs are used by the Python community, and experienced developers often have a strong personal preference for a specific editor. Although the choice of which IDE to use is important, Python code is the same regardless of which editor is used.

This chapter explains the ways you can run Python code and introduces several IDEs, including IDLE and PyCharm. Notebooks provide an alternative to traditional IDEs to write Python code and allow you to interact with data and maps directly in ArcGIS Pro. The Python window in ArcGIS Pro presents another way to write Python code directly within ArcGIS Pro without having to work in a separate application.

## 2.2 Python installation

Before examining how to work with Python code, it is useful to review how Python is installed. Python is installed as part of the ArcGIS Pro installation. This includes all the packages that are necessary to support common GIS-related workflows using Python. A <dfn id="PythonScr-2.xhtml_package" class="calibre20">package</dfn> refers to functionality created by a third party that can be added to your Python installation. To make it easier to manage and install Python packages, the Python community uses <dfn id="PythonScr-2.xhtml_package_manager" class="calibre20">package managers</dfn>. ArcGIS Pro integrates a widely used package manager called <dfn id="PythonScr-2.xhtml_conda" class="calibre20">conda</dfn>.

The easiest way to use conda is from within ArcGIS Pro. Start ArcGIS Pro with a new project. Click Project from the top menu and then click Package Manager. This brings up a user-friendly interface to conda.

![Package Manager for Python, R, and system libraries.](OEBPS/image/ch02_fig001a.jpg)

The Package Manager shows you the active environment and which packages are currently installed as part of that environment and allows you to update and add packages. Packages are managed using environments. An <dfn id="PythonScr-2.xhtml_environment" class="calibre20">environment</dfn> refers to a particular version of Python that is installed and the packages that come with it. They are referred to as <dfn id="PythonScr-2.xhtml_virtual_environment" class="calibre20">virtual environments</dfn> because they replicate what a different installation on a different computer would look like but they reside on the same computer. They are also referred to as <dfn id="PythonScr-2.xhtml_Python_environment" class="calibre20">Python environments</dfn>. The default environment is called arcgispro-py3. When you first install ArcGIS Pro, this is the only environment available to use. This environment comes with more than 200 of the most widely used Python packages for GIS-related workflows.

Specific tasks may require additional specialized packages, and you can add packages to an existing environment. The Package Manager gives you access to more than 9,000 specialized packages. However, the default environment arcgispro-py3 cannot be modified and is kept in a pristine state. To add packages, therefore, you first need to clone the default environment. You can clone environments using the Package Manager. Cloning effectively creates a copy of the original Python installation that you can then modify by adding packages.

For this book, you do not need to clone environments or update or add packages. The arcgispro-py3 environment contains all the functionality necessary to run the code in all the chapters. Details on cloning environments and managing packages using conda are covered in depth in chapter 6 of the Advanced Python Scripting for ArcGIS Pro book (Esri Press, 2024).

Although it is useful to review how Python is installed using the Package Manager, when you are just learning how to code using Python you typically do not need to make changes to this installation. The default environment consists of the correct version of Python (3.9.18 for ArcGIS Pro 3.2) and includes all the necessary packages for most tasks. When you update the software—for example, to ArcGIS Pro 3.3—the version of Python and the packages are automatically updated.

Finally, it is useful to consider where Python is installed. For a typical installation of ArcGIS Pro, Python is installed in the following folder:

C:\Program Files\ArcGIS\Pro\bin\Python

The default environment is installed in the following subfolder:

C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3

These paths may be slightly different on your computer depending on how ArcGIS Pro was installed. The following sections of this chapter assume the paths referenced above. A common alternative path is

C:\Users\<username>\AppData\Local\Programs\ArcGIS\Pro\bin\Python

where <username> is the name of an individual user.

You can use File Explorer to confirm where ArcGIS Pro is installed on your computer and update the paths in the following sections accordingly.

## 2.3 Using a Python editor or IDE

A computer script is essentially a list of commands that can be run by a program or scripting engine. Scripts are usually plain text documents that have a specific file extension and contain instructions written in a scripting language. Most scripts can be opened and edited using a basic text editor. However, using a specialized script editor to work with a script provides additional functionality when you’re writing the script and allows you to run the script as well.

You can work with Python in many ways. The most basic approach is to use the so-called <dfn id="PythonScr-2.xhtml_command_line" class="calibre20">command line</dfn> or <dfn id="PythonScr-2.xhtml_command_prompt" class="calibre20">command prompt</dfn>. If you have used other programming languages, you may be familiar with this type of interface. To access the Python command line in Windows, search for the application called Python Command Prompt. This application resides in the ArcGIS program group.

![Python command line in Windows.](OEBPS/image/ch02_fig001.jpg)

On a typical computer, this is not the only Python command prompt. For example, if you installed ArcGIS Desktop 10.*x*, you also have a command prompt in the ArcGIS program group called Python (command line), which works with Python 2.7\. If you installed other programs that use Python, you may have additional command prompts. When working with ArcGIS Pro, you should use the specific command prompt installed with the software, which ensures that you have the correct version of Python that works with ArcGIS Pro and that you have access to the necessary packages.

Notice that the first line in the command prompt starts with (arcgispro-py3), which is the default Python environment that is installed as part of ArcGIS Pro. As the name suggests, this environment is specific to using ArcGIS Pro and Python 3.

Following the environment is the full path where the specific environment is installed on your local hard drive. This path will vary depending on how ArcGIS Pro is installed. The path is the default working directory when running Python; in many cases, you will want to change it to a custom directory of your choice.

Although this interface provides full access to all of Python’s functionality, it provides limited support for writing and testing scripts. So instead of using the command prompt interface, it is typically more productive to use a Python editor. A <dfn id="PythonScr-2.xhtml_Python_editor" class="calibre20">Python editor</dfn> has a menu-driven interface and tools for organizing and testing Python scripts to make working with Python easier.

A Python editor is also referred to as an <dfn id="PythonScr-2.xhtml_integrated_development_environment_(IDE)" class="calibre20">integrated development environment (IDE)</dfn>. The terms “Python editor” and “Python IDE” are often used interchangeably. Many IDEs exist, including several open-source and commercial software applications. Some IDEs are developed for specific platforms, such as Windows, macOS, or Linux, whereas others are designed to work with one or more specific programming languages, such as Java or a .NET language.

A comprehensive list of Python editors can be found on the Python wiki page ([https://wiki.python.org/moin/PythonEditors](https://wiki.python.org/moin/PythonEditors)). The editor you use is largely a matter of preference, and experienced Python programmers have their favorites. Python syntax remains the same for different editors, so you don’t need different scripts to work with different editors.

The two IDEs discussed in the rest of this chapter are IDLE and PyCharm. These editors were chosen because they represent a range of functionality, from very basic to relatively sophisticated. However, all the code in this book can be used by any IDE that is properly configured to work with ArcGIS Pro.

In addition to IDLE and PyCharm, this chapter also discusses the use of Notebooks and the Python window to write and run Python code. These two approaches are not considered IDEs, but they provide some of the same functionality.

## 2.4 Using IDLE

The default IDE that comes with any installation of Python is the <dfn id="PythonScr-2.xhtml_Integrated_DeveLopment_Environment_(IDLE)" class="calibre20">Integrated DeveLopment Environment (IDLE)</dfn>. Notice how the *L* is capitalized. IDE is the general term used for Python editors, whereas IDLE is the specific editor that is provided as the default application to work with Python scripts. IDLE is basic, but because it is the default editor that is installed with Python, it is good to become familiar with it. The screen captures of Python code you saw in chapter 1 used IDLE. Any computer that has Python installed will have IDLE installed, so you can count on it being available. IDLE is also often referred to as the <dfn id="PythonScr-2.xhtml_Python_Shell" class="calibre20">Python Shell</dfn>. “Shell” is a general computing term to describe a user interface, as opposed to the command line interface.

To access IDLE, type the `idle` command in the Python command prompt. You type it at the blinking cursor at the end of the line following the `>` symbol.

![Typing the idle command in the Python command prompt.](OEBPS/image/ch02_fig002.jpg)

Then press the Enter key. This command brings up IDLE.

![The IDLE Shell interface.](OEBPS/image/ch02_fig003.jpg)

Notice how the name of the application at the top is <dfn id="PythonScr-2.xhtml_IDLE_Shell" class="calibre20">IDLE Shell</dfn> 3.9.18\. The application is commonly referred to as both IDLE and Shell, and you will see these references in some of the menu options. Because you started IDLE from the arcgispro-py3 environment, the version of Python being used is the one that installs with ArcGIS Pro. At the time of this writing, it is version 3.9.18 for ArcGIS Pro 3.2, but this will change with future releases of the software.

Because it is somewhat inconvenient to launch IDLE by first starting the command prompt, you can also create a shortcut for IDLE on your desktop or add it to the ArcGIS Pro program group. The path to run IDLE is as follows for a typical installation of ArcGIS Pro:

C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\idlelib\idle.bat

Although no program shortcut is created for IDLE, File Explorer has a built-in shortcut. Browse to a folder in which one or more of your Python scripts are located. When you right-click on a Python script—i.e., a file with a .py extension—it brings up various options to work with the file, including Edit with IDLE (ArcGIS Pro). This option appears only if ArcGIS Pro is installed on your local computer.

![Built-in shortcut for using IDLE to open existing scripts.](OEBPS/image/ch02_fig003a.jpg)

If you have another installation of Python or another Python editor, additional options may be available. For example, if you have ArcMap 10.*x* installed, an option called Edit with IDLE (ArcGIS Desktop) is available. This option opens the version of IDLE installed with ArcMap 10.*x*—i.e., Python 2.7.18.4 when using ArcMap 10.8.2\. There may also be an option called Edit with IDLE, which is typically associated with a separate installation of Python apart from ArcGIS Pro or ArcMap 10.*x*.

Clicking Edit with IDLE (ArcGIS Pro) opens the correct version of IDLE to work with ArcGIS Pro. The script opens in a script window. To launch the Shell, click Run > Python Shell.

This built-in shortcut is helpful because it uses the active environment in ArcGIS Pro. By default, this is the arcgispro-py3 environment, but if the ArcGIS Pro application is using a different environment, that environment will be used when launching IDLE in this manner. This feature is helpful because other shortcuts (e.g., entries in the program group or desktop shortcuts) are specific to one environment only. However, from within IDLE, it is not immediately clear which environment is being used. You must open ArcGIS Pro and check the active environment.

Alternatively, to check the environment being used from within IDLE, run the following code in the IDLE Shell:

```
>>> import numpy
>>> print(numpy.__file__)
```

Note that there are two underscores before and after `file`. This code prints the location where the files for one of the packages reside—in this example, the NumPy package. This location indirectly tells you the environment being used. When using the default environment, the result looks something like this:

C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\lib\site-packages\numpy\__init__.py

In IDLE, the result is shown in the figure.

![Python code in IDLE to check the location of the file of the NumPy package.](OEBPS/image/ch02_fig003b.jpg)

The result confirms that the environment being used is arcgispro-py3.

Although IDLE is installed as part of the ArcGIS Pro installation, no program shortcut is created because every environment has a different version of IDLE. Therefore, be careful when using any shortcuts you create for IDLE because they are specific to one environment.

To add this shortcut in Windows, right-click on your desktop, and click New > Shortcut. On the dialog box, enter the path to run IDLE. If you are not sure that is the correct location, you can also browse to the file.

![Creating a desktop shortcut for IDLE.](OEBPS/image/ch02_fig004.jpg)

Click Next, and in the next dialog box, enter a meaningful name such as IDLE for Pro. This step creates a shortcut with a generic icon by default.

![Generic icon for IDLE.](OEBPS/image/ch02_fig005.jpg)

You can replace the generic icon with the actual IDLE icon. Right-click the shortcut, click Properties, and on the Shortcut tab, click Change Icon. Browse to the idle.ico file, which is typically located in the following location:

C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\idlelib\Icons\idle.ico.

This file replaces the icon with the actual IDLE icon.

![Specific icon for IDLE.](OEBPS/image/ch02_fig006.jpg)

You can now double-click the icon to start IDLE.

Every Python installation comes with its own version of IDLE. If you have ArcGIS Desktop 10.*x* installed, you typically will have a shortcut under the ArcGIS program group called IDLE (Python GUI). If you are using ArcMap 10.8.2, and you start IDLE using this shortcut, you will see that it uses Python 2.7.18.4\. To work with ArcGIS Pro, you should use only the version of IDLE that is installed with ArcGIS Pro in the location referenced previously. Using this version of IDLE ensures that you have the correct version of Python and have access to the packages needed to work with ArcGIS Pro.

Descriptions of the various menu items of IDLE can be obtained from the help menu. On the IDLE Shell menu bar, click Help > IDLE Help to view these descriptions. More information on IDLE can be found at [https://www.python.org/idle](https://www.python.org/idle).

Notice that the last line in the IDLE Shell window starts with the symbol `>>>`. This notation is the <dfn id="PythonScr-2.xhtml_prompt" class="calibre20">prompt</dfn> of the interactive Python interpreter. This prompt signals where you can type code and press Enter, and the <dfn id="PythonScr-2.xhtml_interactive_interpreter" class="calibre20">interactive interpreter</dfn> carries out your command.

Are you ready for your first line of Python? At the prompt in IDLE, type the following text after the prompt:

```
>>> print("Hello World")
```

When you press Enter, the following output appears:

```
Hello World
>>>
```

What’s happening here? When you press Enter, the interactive Python interpreter reads the input command, printing `Hello World` to the next line, and gives you a new prompt on the following line, waiting for the next input. The term <dfn id="PythonScr-2.xhtml_print" class="calibre20">print</dfn> here refers to writing text to the screen, not sending a file to an external printer.

You have now seen why Python is called an <dfn id="PythonScr-2.xhtml_interpreted_programming_language" class="calibre20">interpreted programming language</dfn>. When you finish typing your commands and press Enter, these commands are interpreted and immediately carried out.

You will also notice something else about the interactive Python interpreter. As soon as you type some text, it is given a color based on the nature of the input. For example, as soon as you type the word `print`, it turns purple. Similarly, the string `"Hello World"` is green. And the print output is blue.

![Coloring of interpreted code elements.](OEBPS/image/ch02_fig007.jpg)

This coloring is a way for the interactive Python interpreter to show how the elements of the code are being interpreted. In this case, purple is for functions, green is for strings, and blue is for output. This <dfn id="PythonScr-2.xhtml_syntax_highlighting" class="calibre20">syntax highlighting</dfn> is a helpful means of learning about code and error checking as you write it. Be aware, however, that syntax highlighting conventions vary between Python editors, so don’t get too used to a specific color scheme.

What if you type something else that does not make sense to the interactive Python interpreter? For example:

```
>>> I like eggs and bacon for breakfast.
```

You get immediate feedback that the syntax is invalid:

```
SyntaxError: invalid syntax
>>>
```

When you are learning the basics of Python syntax, it is useful to work directly in the interactive Python interpreter. You get immediate results, and you can keep going with new lines of code without worrying about saving your work. However, when you are ready to write slightly more complex code that consists of multiple lines, it is more beneficial to write it as a script file you can save. Remember that code written to the interactive Python interpreter is generally not meant to be saved—although you can copy it to a script and continue it there.

Next, you will see how writing a script differs from writing code in the interactive Python interpreter. On the IDLE Shell menu bar, click File > New File. This command opens a new window named untitled. This is a script window, and there is no prompt.

![Opening a new script window in IDLE.](OEBPS/image/ch02_fig008.jpg)

Now type the same line of code as before:

```
print("Hello World")
```

Notice that the same syntax highlighting shows up. When you press Enter, however, the cursor jumps to the next line, but otherwise nothing happens. This inactivity is because a <dfn id="PythonScr-2.xhtml_script" class="calibre20">script</dfn> itself is not interactive. A script must be <dfn id="PythonScr-2.xhtml_run" class="calibre20">run</dfn> as a program for the commands to be executed. Before you can run a script, however, it must be saved. On the menu bar, click File > Save As, and save your script as hello.py. The file extension .py indicates it is a Python script.

![Contents of hello.py script file.](OEBPS/image/ch02_fig009.jpg)

Now it is time to run the script. On the menu bar, click Run > Run Module. The string `Hello World` is printed to the interactive Python interpreter.

![Text printed to the interactive Python interpreter.](OEBPS/image/ch02_fig010.jpg)

When you are coding, it is useful to have both the interactive Python interpreter and your script(s) open at the same time. If you want to try out something quickly or check the syntax of a line of code, you can use the interactive Python interpreter. The script window, on the other hand, contains the actual lines of code you want to save and keep working on. You can test your script by producing results that are printed to the interactive Python interpreter.

IDLE is a good basic editor, and most experienced Python programmers are familiar with it. It is, however, somewhat limited in its functionality, and most programmers use at least one other IDE—sometimes several. The other IDE used in this book is PyCharm, which is reviewed next. For the remainder of this book, it is assumed that you have access to IDLE and PyCharm. The syntax of your Python code, however, is the same, independent of the editor. The major differences between editors lie in how Python scripts are created, organized, and tested, but the actual code is the same.

## 2.5 Using PyCharm as your Python IDE

<dfn id="PythonScr-2.xhtml_PyCharm" class="calibre20">PyCharm</dfn> is the second IDE discussed here. PyCharm is developed by a company called JetBrains. PyCharm has a lot of features for professional developers, many of which we won’t need at this point, but it is a popular IDE among Python programmers. PyCharm has both a paid professional edition and a free community edition; the latter will suffice for this book. Although specifically targeted to Python, PyCharm also supports several other programming languages, including JavaScript and HTML.

PyCharm must be downloaded and installed separately. You can download the software from [https://www.jetbrains.com/pycharm](https://www.jetbrains.com/pycharm). Once you download and install the Windows version of the free community edition, some configuration is required. As you will recall, IDLE is installed as part of ArcGIS Pro. This installation ensures the editor uses the correct environment. This is not the case for PyCharm, which is installed separately from ArcGIS Pro.

The installation of PyCharm allows you to add a desktop shortcut, but you can also add it manually using the following file, although the version number will change over time:

C:\Program Files\JetBrains\PyCharm Community Edition 2023.3.2\bin\pycharm64.exe

The desktop shortcut is as follows:

![PyCharm desktop shortcut.](OEBPS/image/ch02_fig024.jpg)

The following steps outline how to configure PyCharm, assuming PyCharm was installed with the initial default settings.

Start PyCharm Community Edition by double-clicking on the desktop shortcut. If you are prompted to import PyCharm settings, select the option Do Not Import Settings and click OK.

In the Welcome to PyCharm dialog box, click Customize in the left panel and select your preferred color theme. The Light color theme is used in the following screen captures.

![Selecting Light color theme in Welcome dialog box.](OEBPS/image/ch02_fig024a.jpg)

Click Projects in the left panel and then New Project. In the New Project dialog box, specify a location for your project and give the project a name.

![Giving your project a name and location.](OEBPS/image/ch02_fig024b.jpg)

Next, you need to configure PyCharm to use the correct environment to work with ArcGIS Pro. For Interpreter Type, choose Custom Environment. For Environment, choose Select Existing. For Type, choose Conda from the drop-down options. For Path to Conda, browse to the following conda executable:

C:\Program Files\ArcGIS\Pro\bin\Python\Scripts\conda.exe

Click Reload Environments. For Environment, choose arcgispro-py3 from the drop-down options.

![Configuring Conda to use the correct environment to work with ArcGIS Pro.](OEBPS/image/ch02_fig024c.jpg)

Click Create. This starts a new project in your selected directory using the selected interpreter arcgispro-py3\. The active interpreter is shown in the lower-right corner.

![New project using the selected interpreter.](OEBPS/image/ch02_fig024d.jpg)

The Welcome to PyCharm dialog box only appears the first time you start the PyCharm application. It is therefore useful to know how to set the correct interpreter when a project is already open. For example, consider the scenario in which you use the default system interpreter that is installed as part of PyCharm. In that case, the active interpreter is Python 3.12 (or the latest version of Python). This version does not allow you to work with ArcGIS Pro.

![Default system interpreter for PyCharm, Python 3.12.](OEBPS/image/ch02_fig024e.jpg)

To access the menu options within PyCharm, click the main menu icon on the right of the PyCharm logo.

![PyCharm main menu.](OEBPS/image/ch02_fig024f.jpg)

You can change the active interpreter for an existing project under File > Settings, but it is typically more useful to set the interpreter for new projects going forward.

From the File menu, click New Projects Setup > Settings for New Projects. Click the Python Interpreter option in the left panel. If you have previously configured the arcgispro-py3 environment in PyCharm, it will appear in the drop-down options for the Python Interpreter. You can select this environment and click OK to close the Settings dialog box. If arcgispro-py3 does not appear in the drop-down options, you will need to follow the configuration steps below.

Click Add Interpreter on the right of the Project Interpreter drop-down arrow.

![Selecting a Project Interpreter in PyCharm.](OEBPS/image/ch02_fig025.jpg)

Click the Add Local Interpreter option to bring up the Add Python Interpreter dialog box. Click the Conda Environment option on the left side. The Conda Executable entry is currently empty. Click the browse icon on the right side of the Conda Executable entry to bring up the Conda Executable dialog box. Browse to the conda.exe as follows:

C:\Program Files\ArcGIS\Pro\bin\Python\Scripts\conda.exe

Click OK to select this conda.exe file and close the Conda Executable dialog box.

Now that the conda executable has been selected, the next step is to select the correct environment. Click the Load Environments button and choose Use Existing Environments. Set the Use Existing Environments option to arcgispro-py3 using the drop-down list.

![Complete settings for the Conda Executable dialog box.](OEBPS/image/ch02_fig026.jpg)

If you have not previously cloned your environment, the only environment that appears is arcgispro-py3\. The drop-down menu shows two options: the path C:\Program Files\ArcGIS\Pro\bin\Python and arcgispro-py3, but only the latter is an actual environment. The path appears here because it is the location of the conda executable.

![Existing Python environment is arcispro-p3.](OEBPS/image/ch02_fig027a.jpg)

If you have cloned your environment, these cloned environments will also appear in the drop-down options.

![Drop-down options including cloned environments.](OEBPS/image/ch02_fig027b.jpg)

Using the default environment arcgispro-py3 suffices for this book. Select this environment using the drop-down menu.

Click OK to close the Add Python Interpreter dialog box.

The Settings dialog box now shows arcgispro-py3 as the Python Interpreter.

![Default now set as the Python Interpreter.](OEBPS/image/ch02_fig027c.jpg)

After the correct interpreter is set, the list of packages that are part of the arcgispro-py3 environment are shown. This is the same list as those shown in the Package Manager in ArcGIS Pro. However, environments should not be managed from within PyCharm, but by using conda through the Package Manager.

Once these settings are applied, you need to start a new project to use the correct interpreter. From the File menu, click New Project. The New Project dialog box allows you to specify the name and location of your project, and the existing conda environment has been selected by default.

![New project with the conda environment selected.](OEBPS/image/ch02_fig027d.jpg)

Notice that the Environment in the dialog box is shown as C:\Program Files\ArcGIS\Pro\bin\Python, but the actual environment used is arcgispro-py3, which is the first (and often only) environment shown in the drop-down options.

Click Create to create the project.

![Creating a new project.](OEBPS/image/ch02_fig027e.jpg)

When a project opens, the current interpreter is shown in the lower-right corner.

![Current interpreter, arcgispro-py3.](OEBPS/image/ch02_fig027f.jpg)

This confirms that the correct interpreter is being used.

To make the interactive interpreter visible in PyCharm, click on the Python <dfn id="PythonScr-2.xhtml_console" class="calibre20">Consol</dfn> icon on the left side.

![Python Console icon.](OEBPS/image/ch02_fig027g.jpg)

You can enlarge the Python Console to better see the contents. It is also recommended to turn on soft wrapping to better view long lines of text. Click the Output Actions icon (at the bottom of the list of icons in the Python Console) and select the Soft-Wrap option.

![Soft-Wrap option selected.](OEBPS/image/ch02_fig027h.jpg)

This option ensures that long lines of text remain visible within the console regardless of the width of the window. The Python Console is an interactive interpreter like the IDLE Shell.

![PyCharm interface with the Python Console.](OEBPS/image/ch02_fig027.jpg)

Notice how the Python Console shows the correct version of Python (3.9.18), as well as the correct interpreter (arcgispro-py3). You can now use this console as an interactive interpreter by typing a line of code and pressing Enter. PyCharm uses a different type of prompt for the interactive interpreter. The `>>>` prompt in IDLE is replaced by `In [n],` where *n* is an integer number that increases with every new prompt.

Type the following code at the prompt:

```
print("Hello World")
```

and press Enter. The command is executed, the text is printed to the next line, and a new prompt appears.

![Running code in the Python Console in Python.](OEBPS/image/ch02_fig028.jpg)

To write your code in a script file, in the Project panel on the left, right-click on your working folder, and click New > Python File. After you give it a name, your script is saved to your working folder and shows up in the panel on the left. You can write your script, and then run it by right-clicking inside the script and clicking Run. You can also run a script by right-clicking inside the script in the Project panel and clicking Run, or from the Run menu, click Run.

The result is printed to a new window below the script. This is not the same Python Console from earlier, but a new Run window that is specific to the results from running the current script. Regardless of how the results are presented, the Python code and the results are identical to the earlier examples using IDLE.

![Results from the script printed to the Run window in PyCharm.](OEBPS/image/ch02_fig029.jpg)

PyCharm has a lot of options and features that make it a relatively sophisticated IDE. The user interface can also be intimidating for the beginning programmer. If you are just getting started with programming, IDLE is a good place to start, but you are encouraged to try PyCharm to become familiar with a different interface and learn additional functionality. PyCharm also makes it easier to run multiple environments within the same application.

The examples in this book use IDLE as the primary Python editor, with some references to PyCharm to illustrate functionality not available in IDLE. Choosing a Python editor is largely up to you, but you are encouraged to try several to determine which one you find easier to use. You may also benefit from talking to colleagues or classmates about which IDE they use. The code examples in this book can be used in any IDE that is compatible with Python 3, provided it is configured to use the correct ArcGIS Pro environment.

## 2.6 Notes on other IDEs

In addition to dedicated Python editors such as PyCharm, general-purpose code editors can also be used to write Python scripts. These editors usually offer syntax highlighting, formatting options, and other options for working with code. Examples of widely used code editors include Microsoft Visual Studio and Eclipse. Typically, these code editors work with multiple programming languages. As a result, experienced code developers may use a single editor to work with multiple languages. For example, Visual Studio is primarily intended to develop applications that run on the .NET framework using C# but can also be used to work with Python. Similarly, Eclipse is widely used to work with Java, but by adding the PyDev module, you can use it to work with Python.

It should be noted that editors such as Visual Studio and Eclipse have a lot of functionality that the beginning Python coder does not need. To make the learning curve a bit less steep, if you are just getting started with Python, you are encouraged to use a Python-dedicated editor such as IDLE or PyCharm. Dedicated Python editors have some advantages over other editors, including that it requires little custom configuration to write Python scripts.

## 2.7 Using notebooks

In addition to Python editors such as IDLE or PyCharm, <dfn id="PythonScr-2.xhtml_notebook" class="calibre20">notebooks</dfn> are widely used to write and run Python code. This section explains what notebooks are and how they are used to work with Python code inside ArcGIS Pro.

<dfn id="PythonScr-2.xhtml_Jupyter_Notebook" class="calibre20">Jupyter Notebook</dfn> is an open-source web application for working with many programming languages, including Julia, Python, and R. Although Jupyter Notebook does not have the same functionality as more traditional IDEs, it provides an intuitive and interactive way to develop code. Jupyter Notebook is popular for applications in data science and visualization. This approach has been incorporated into ArcGIS Pro and is referred to as ArcGIS Notebooks. You can create a notebook in ArcGIS Pro to write and run Python code without having to use a separate application.

A notebook is stored as a file with extension .ipynb. A single notebook document contains more than just code and can contain regular text, images, external links, and other elements created by the user. This is meaningfully different from a Python script file with extension .py, which contains only code and regular text in the form of comments.

You can work with .ipynb files in a web browser using web apps such as Jupyter Notebook or JupyterLab. For more information, see [https://jupyter.org](https://jupyter.org). When using Python for GIS-related workflows, however, the most convenient way to work with notebooks is directly inside ArcGIS Pro.

On the ribbon in ArcGIS Pro, click the Analysis tab, and in the Geoprocessing group, click the drop-down arrow for the Python button and click Python Notebook.

![Python Notebook in ArcGIS Pro.](OEBPS/image/ch02_fig30a.jpg)

Clicking the Python button directly also opens a new notebook, but the drop-down menu allows you to see that you have a choice between Python Notebook and Python Window. The Python window is another way to run Python code in ArcGIS Pro, which is explained in the next section.

Once the notebook opens, it appears as a new view in the main window of ArcGIS Pro. The new notebook is stored as an .ipynb file in your project home folder. The new notebook also appears under the Notebooks folder in the Catalog pane.

Code inside a notebook is organized in cells. Click inside the empty cell in the notebook.

![New notebook with an empty cell.](OEBPS/image/ch02_fig30b.jpg)

The outline turns green. Type the following line of code:

```
print("Hello Notebook!")
```

![Code typed in notebook cell.](OEBPS/image/ch02_fig30c.jpg)

On the toolbar above the cell, click the Run button.

The code in the cell runs, and the result is printed below the cell. A new empty cell is added below it.

![New empty cell added below executed code.](OEBPS/image/ch02_fig30d.jpg)

You can also run the currently selected cell by pressing Ctrl+Enter. You can add multiple lines of code within a single cell by pressing Enter after each line. This is somewhat counterintuitive compared with running code in the interactive window of a Python editor, in which pressing Enter results in running the line of code.

The code in a notebook is organized in cells. The order in which cells have been run is indicated by the numbers beside the cells after they are run. Notebooks have tools to manage cells, including merging, copying, pasting, and moving. In addition to Python code, notebooks can include other elements, including formatted text, URLs, graphics, mathematical notation, HTML pages, and various types of multimedia.

One of the benefits of using notebooks in ArcGIS Pro is that it is not necessary to install or configure a Python editor. When running Python code in a notebook, the active environment in ArcGIS Pro is automatically used. Notebooks can also be hosted in ArcGIS Enterprise or ArcGIS Online.

Notebooks lack some features found in Python editors, such as syntax checking and debugging, but the close integration with the ArcGIS Pro application makes them a meaningful alternative for working with Python code. The remaining chapters in this book rely on more traditional Python IDEs such as IDLE and PyCharm. Most of the code in this book can also be run using a notebook in ArcGIS Pro. However, the look and feel of writing and testing code is a bit different, especially for viewing results.

## 2.8 Using the Python window

You can also work with Python directly from within ArcGIS Pro by using the <dfn id="PythonScr-2.xhtml_Python_window" class="calibre20">Python window</dfn>. To open the Python window in ArcGIS Pro, click on the Analysis tab, and then on the down arrow next to Python, click the Python window icon.

![Python window icon in ArcGIS Pro.](OEBPS/image/ch02_fig030.jpg)

In the Python window, the top section is called the transcript, and the bottom section is called the Python prompt. The <dfn id="PythonScr-2.xhtml_transcript" class="calibre20">transcript</dfn> is initially blank. It provides a record of previously entered Python code and its results.

![Empty Python window without any code.](OEBPS/image/ch02_fig031.jpg)

You can type your line of code in the Python prompt. Notice that it is called a prompt, even though it has no `>>>` symbol.

![Python window with a single line of code typed in the prompt.](OEBPS/image/ch02_fig032.jpg)

Once the code is typed, press Enter to run the code. The line of code is copied to the transcript, and the result appears in the next line in the transcript.

![Python window with the line of code and the results appearing in the transcript.](OEBPS/image/ch02_fig033.jpg)

The Python window allows for rapid testing of relatively simple lines of code, but there is no separate script window. The Python window is therefore equivalent to the interactive interpreter in IDLE and the console in PyCharm, but it lacks the full functionality of an IDE.

## 2.9 Important notes about Python scripts and sample code in this book

Python scripts, by definition, are <dfn id="PythonScr-2.xhtml_module" class="calibre20">modules</dfn>. Modules are Python’s highest level of organizing code. The actual file that contains the Python script is a simple text file, and therefore any text editor can be used to write a script. The file extension for a Python script is .py, which is automatically associated with a Python editor. So even though a Python script has the file extension .py, the content is plain text without any formatting.

When you use a Python editor, the code comes alive in the form of syntax highlighting and other functionality, as the previous examples illustrate. This functionality makes it easier to review existing code and write new lines of code.

Be careful using basic text editors, such as Notepad, to write Python scripts. Text editors are not designed specifically for writing code. They do not preserve the proper formatting of a script and do not provide syntax highlighting or any other tools that help with writing properly formatted scripts. Make sure your editor is specifically designed for working with Python code, such as the example IDEs discussed in this chapter.

Python script names must start with a letter and can be followed by any number of letters, digits, or underscores. Script names should not use Python keywords. Chapter 4 covers the Python keywords.

Whenever sample code in the book is preceded by the prompt (`>>>`), the code is being written in an interactive interpreter such as the Python window in ArcGIS Pro or the interactive window in IDLE. When you press Enter, the line of code is executed immediately. An example of code preceded by the prompt is

```
>>> print("Hello World")
```

As the earlier examples have shown, not all editors use the same `>>>` symbol. For example, the Python console in PyCharm uses the notation `In [n]`, where *n* represents a line number. The Python window in ArcGIS Pro does not use a symbol at all. As a result, the `>>>` symbol is used simply to indicate that the code should be run interactively, regardless of which editor is used and which symbol, if any, precedes it.

Whenever sample code is not preceded by the prompt, as shown, the code is being written to a script window. The code must be saved to a script file with a .py extension, and then it must be run from the script for the code to be executed.

```
print("Hello World")
```

The results of running a script are printed to the interactive window. Most of the sample code in this book, however, can be run in both an interactive interpreter and as part of a script.

## 2.10 Writing and running code in the Python window

The Python window is a quick and convenient way to write short Python code to run geoprocessing tools while taking advantage of the full functionality of Python. It also provides a great way for beginners to learn Python.

The Python window can be used to run one or more lines of Python code. It is a useful place to experiment with syntax and work with short snippets of code. The term <dfn id="PythonScr-2.xhtml_snippet" class="calibre20">snippet</dfn> is used in programming to indicate a small portion of code, typically only a few lines long. Scripting ideas can be tested within the Python window before using the code in a larger stand-alone script. The availability of Python functionality directly within ArcGIS Pro also provides an efficient mechanism for accessing and executing geoprocessing tasks.

The Python window is a <dfn id="PythonScr-2.xhtml_pane" class="calibre20">pane</dfn> in ArcGIS Pro, similar to the Geoprocessing or Catalog pane. Panes can be resized, moved, and docked as needed. Although it is a pane within the terminology of ArcGIS Pro, everyone calls it the Python window.

![Python window in ArcGIS Pro.](OEBPS/image/ch02_fig034.jpg)

The bottom section of the Python window is the interactive Python interpreter, also called the Python prompt, or input section. This is where you enter Python code line by line. Notice how the default message is “Enter Python code here,” but this message disappears once you start using the Python window. There is no command prompt (`>>>`) as there is in some other interactive interpreters.

The top section of the Python window is called the transcript, or output section. When Python code is entered in the prompt and the line of code is run, the transcript section shows this code followed by the result. The transcript provides a record of all previously entered Python code, which is where the name comes from.

The split between the transcript and prompt sections can be a bit counterintuitive at first because it differs from other interactive interpreters such as IDLE. In IDLE, you enter a line of code, press Enter, and the result is printed to the next line in the same window. On the other hand, the split between input and output is common in other user interfaces, and it is relatively easy to get used to.

Python code is entered one line at a time in the prompt section of the Python window. After pressing Enter, the code is executed, and the result is displayed immediately in the transcript section. Consider the following example.

Enter this line of code in the prompt:

```
x = 7
```

This code assigns the value of 7 to the variable x.

![Line of code in the Python window.](OEBPS/image/ch02_fig035.jpg)

When you press Enter at the end of the line of code, the code is executed. The line of code now appears in the transcript section.

![Executed code appears in the transcript section of the Python window.](OEBPS/image/ch02_fig036.jpg)

Next, enter the following line of code:

```
x * 3
```

Executing this code carries out a simple calculation. When you enter the code and press Enter, the code appears in the transcript section followed by the result of the calculation on the next line.

![Executed code and results appear in the transcript section of the Python window.](OEBPS/image/ch02_fig037.jpg)

You can keep entering code in this manner to perform a longer workflow.

To clear the transcript, right-click inside the transcript section, and click Clear Transcript. Keep in mind that when you clear the transcript, any variables you used in your code keep their value in the current session. All the previously executed code is also kept in memory, even if it is no longer showing in the Python window. When you close the Python window, all the code is also kept in memory, and the contents of the transcript stay the same. When you save your project, the contents of the transcript and all the code you used are saved. This feature allows you to return to working on your code where you left off.

In some cases, a single line of code cannot be run by itself. Consider the following code example:

```
x = 17
if x == 17:
    print("Correct")
```

This example assigns a value to a variable called x, and then checks the value. In a real-world scenario, the value for x could be provided from an outside source such as a user. The `if` statement signifies the beginning of a block of code, and as a result, the next line must be indented. The `if` statement is part of a <dfn id="PythonScr-2.xhtml_multiline_construct" class="calibre20">multiline construct</dfn>—there must be at least one additional line of code for it to be executable. In other words, the second line of code cannot be run by itself.

The Python window recognizes this construct, so when you enter the second line of code and press Enter, the code is not run but instead the prompt jumps to the next line.

![Start of a block of code following the if statement.](OEBPS/image/ch02_fig038.jpg)

The Python window also adds <dfn id="PythonScr-2.xhtml_indentation" class="calibre20">indentation</dfn> to the next line of code. When you type the next line of code, it is automatically indented because the `if` statement is always followed by a block of code with indentation.

You can now proceed with entering the third and final line of code.

![Block of code following the if statement.](OEBPS/image/ch02_fig039.jpg)

By default, the Python window does not assume the multiline construct is finished, and you can continue writing the block of code without the code being run. When you press Enter, the cursor jumps to the next line of indented code.

![New indented line of code.](OEBPS/image/ch02_fig040.jpg)

When you are finished writing the block of code and want to run it, simply press Enter at the prompt without entering any new code. This step runs the block of code, and the code is shown in the transcript, including any results.

![Executed code and results appear in the transcript section of the Python window.](OEBPS/image/ch02_fig041.jpg)

When a line of code is not executed but instead jumps to the next line of code, it is also referred to as a <dfn id="PythonScr-2.xhtml_secondary_prompt" class="calibre20">secondary prompt</dfn>. Secondary prompts make it possible to complete several lines of code before running them all at once. The Python window recognizes multiline constructs automatically, such as the `if` statement example. This usage is consistent with the functionality of other Python IDEs.

All the core functionality of Python, as well as all the geoprocessing tools in ArcGIS Pro, can be used in the Python window. In programming terminology, this means the functionality is <dfn id="PythonScr-2.xhtml_exposed" class="calibre20">exposed</dfn>. In addition, one of the advantages of working in the Python window is that you can interact with layers in your map.

An example of the use of a geoprocessing tool in the Python window follows. The Get Count tool determines the number of rows for a feature class or table. In this example, the feature class is obtained from a layer in the current map, and the result of the Get Count tool is printed.

![Results of running the Get Count tool on a map layer.](OEBPS/image/ch02_fig042.jpg)

The layer called `rivers` is in the current map and therefore can be called directly by its name. You can also reference feature classes and other datasets on disk; chapter 5 covers this topic. Again, don’t worry about the syntax at this point. The basic idea is that the Python window can be used to call any of the available geoprocessing tools. You can test code, practice Python syntax, and save your code, all within ArcGIS Pro.

When you run a line of code, the prompt section of the Python window is disabled, and you will see an X at the upper left of the prompt and a series of dots moving across to indicate that the code is running, as shown in the figure.

![Example of code running in the Python window.](OEBPS/image/ch02_fig043.jpg)

Typically, this indicator only shows very briefly, but if the X remains visible and you wish to cancel, you can click the X to stop the code.

Initially, it may appear that running a tool from the Python window takes more effort compared with using the regular tool dialog boxes. However, using the Python window has many advantages:

*   In addition to being able to use all regular geoprocessing tools, other nontool functions can be used, such as listing and describing data, working with environment settings, and accessing geoprocessing messages.
*   Autocompletion functionality can assist in writing correct code, including the syntax needed for geoprocessing tools. Section 2.11 covers autocompletion.
*   Conditional execution can be accomplished using `if-else` logic.
*   Iteration over many sets of data can be accomplished using `for` and `while` loops.
*   Any functionality in standard Python modules can be accessed, including manipulation of strings, files, and folders.
*   Python provides access to many third-party packages that expand the possibilities for manipulating data.
*   Blocks of code written in the Python window can be saved to a Python file for use in a Python editor, and code from existing script files can be loaded into the Python window.

Some of these advantages are explored in the following sections, whereas others are covered in later chapters.

## 2.11 Getting assistance in the Python window

When working in the Python window, it is common to make small mistakes. Consider the following example in which the name of a layer is typed incorrectly.

![Example error message in the Python window.](OEBPS/image/ch02_fig044.jpg)

<details id="2"><summary>Description</summary>

Error 000732: Input Rows: Dataset river does not exist or is not supported. Failed to execute (GetCount).</details> 

The layer `river` does not exist in the current map—it should have been `rivers`. Several messages are reported to indicate that the tool did not run because of invalid parameters. You can click on the error code to link to the ArcGIS help pages with a detailed explanation of the error.

Instead of typing the line of code again, you can use the up arrow and down arrow keys to access previously entered code. You can simply bring up the previous line of code and make the change.

With your cursor inside the prompt, press the up arrow to bring up the previous line of code.

![Bringing up the previous lines of code using the up arrow.](OEBPS/image/ch02_fig045.jpg)

Then make the correction and run the code.

![Results of running the corrected code.](OEBPS/image/ch02_fig046.jpg)

The up arrow and down arrow keys limit the amount of retyping needed when you want to access previous lines of code.

The need for typing can also be minimized by using <dfn id="PythonScr-2.xhtml_autocompletion_prompt" class="calibre20">autocompletion prompts</dfn>. For example, when you start typing `arcpy.Get`, you are shown a drop-down list of all the ArcPy functions that start with `Get`. You can choose from the list by clicking on an item, and the prompt is populated with the item.

![Example of autocompletion prompts in the Python window.](OEBPS/image/ch02_fig047.jpg)

This feature greatly reduces the need to memorize the exact names of geoprocessing tools and other functions, limits the number of typos, and is much faster than typing the full name.

The Python window autocompletion prompts also include aids for setting parameter values. For example, when you start entering tool parameters and an input feature class is expected, you are prompted with a list of available layers, such as the example shown in the figure.

![Example of parameter prompts in the Python window.](OEBPS/image/ch02_fig048.jpg)

<details id="3"><summary>Description</summary>

Three available layers include rivers, soils, and wetlands.</details> 

In this case, the map contains three layers, each of which makes for a meaningful input parameter for the Get Count tool. You choose the layer of interest, and the prompt is populated with the name of the layer. The resulting code automatically includes the correct syntax—in this case, the use of quotation marks, or quotes, around the name of the layer and parentheses around the parameter.

![Example of complete and correct code.](OEBPS/image/ch02_fig049.jpg)

<details id="4"><summary>Description</summary>

count = arcpy.management.GetCount(‘rivers’).</details> 

Prompts in the Python window also extend to variables used in earlier lines of code. For example, when you start typing `print(co`, you are prompted by a list of elements, starting with the letters co, that could logically be used. In the example, this includes the variable `count`, which was assigned a value in the previous line.

![Example of autocompletion prompts in the Python window.](OEBPS/image/ch02_fig050.jpg)

<details id="5"><summary>Description</summary>

Autocompletion prompts include compile(), complex(), ConnectionAborted Error(), and so on up to count.</details> 

Another useful aspect of autocompletion is assistance with syntax. For example, when you start typing `print(`, the Python window automatically adds the closing parenthesis at the end, even before you have finished typing what comes after the opening parenthesis.

Making effective use of these prompts limits the amount of typing necessary and reduces typos. The prompts also remind you of the proper syntax, so they can help you learn how to write Python code.

Another example of the assistance provided by the Python window is the display of the general tool syntax. When the exact name of the tool is entered in the prompt, a pop-up window shows the tool syntax, as illustrated.

![Example of tool syntax in a pop-up window.](OEBPS/image/ch02_fig051.jpg)

This pop-up window shows the parameters of a specific tool and explains each parameter. Hovering over the blue info icon brings up an explanation of the tool, and clicking on the icon links to the online help page for the tool.

The Get Count tool has only a single parameter, and the syntax is intuitive. However, for some tools that you have not used often, the syntax may not be as intuitive. Some tools also have a substantial number of parameters, making it more difficult to write the code without looking up the syntax.

The example shown in the figure illustrates a much less commonly used tool with many parameters. Having the syntax available in the prompt makes it easier to write the correct syntax.

![Example of the syntax of a tool with many parameters.](OEBPS/image/ch02_fig052.jpg)

The pop-up window consists of two sections. The top section shows the syntax of the tool, whereas the bottom section shows an explanation of the active parameter. This active parameter updates as you are writing, and the explanation updates accordingly.

The Python window is fully integrated into the geoprocessing framework. For example, any outputs from a geoprocessing tool that are run in the Python window are added to the current map. In addition, any tools you run in the Python window appear in the geoprocessing history, which is accessed from the History pane.

The example in the following figure shows how the Buffer tool was run from the Python window using a layer from the current map as the input. The resulting geodatabase feature class is added to the current map, and the tool is added to the geoprocessing history.

![Results from running the Buffer tool in the Python window are added to the current map, and the tool is added to the geoprocessing history.](OEBPS/image/ch02_fig053.jpg)

Another way to save on typing is to drag things directly into the Python window. With the Python window open, you can drag many elements from other panes in ArcGIS Pro, including tools from the Geoprocessing pane, one or more layers from the Contents pane, and even tools you have already run from the History pane. The example in the figure shows what happens when you drag the previously run tool from the geoprocessing history into the prompt section of the Python window.

![Code in the Python window after dragging the Buffer entry from the geoprocessing history into the prompt.](OEBPS/image/ch02_fig054.jpg)

<details id="6"><summary>Description</summary>

Transcript section shows the code for running the Buffer tool, with only the first three parameters. Prompt section shows the code from the history, with all parameters filled out.</details> 

The syntax may look somewhat different, but the tool parameters are, in fact, identical. Chapter 5 provides details about working with tool parameters in Python.

Being able to drag geoprocessing history entries into the Python window is a great way to learn about Python syntax. You can run a geoprocessing tool using the regular tool dialog box, and then drag the code snippet from the History pane into the Python window to see the syntax.

## 2.12 Exploring Python window options

Several other options are available by right-clicking in the Python window. In the transcript section, you can select one or more lines, right-click on them, and then click Copy. You can also right-click in the transcript section, and then click the Select All option before copying. This can be useful if you want to copy the code to another file, such as a script, in a different IDE. Other options let you clear the transcript or save the entire transcript.

The prompt section contains right-click options to Copy, Cut, Paste, and Select All. In addition, Clear Window removes any code from the prompt section, and Load Code allows you to bring in existing code from a Python file.

Of these options, Save Transcript and Load Code are some of the most useful. The following sections discuss these features in more detail.

## 2.13 Saving your work in the Python window

The Python window is great for running relatively short sections of Python code. You can experiment with Python statements and get immediate results. Single lines of code can also be run a second time. The Python window, however, is not intended to create longer and more complex Python code. For this, you need Python scripts.

To use the code that you have already written in the Python window in another editor, save the contents by right-clicking in the Python window and then clicking Save Transcript. The contents of the Python window can be saved as a Python file (.py) that you can then open in your preferred IDE.

Consider the example in the figure from earlier sections.

![Example code in the transcript section of the Python window.](OEBPS/image/ch02_fig055.jpg)

<details id="7"><summary>Description</summary>

count = arcpy.management.GetCount(‘points’)

print(count)

22</details> 

Saving the transcript to a Python file makes it possible to open the script in a different Python editor—in this case, IDLE, as shown in the figure.

![Contents of the getcount.py script in IDLE.](OEBPS/image/ch02_fig056.jpg)

The script includes all the lines of code from the transcript section of the Python window, whereas any results are shown as comments preceded with the # symbol. The first line of code also provides a comment on the use of UTF-8 coding. This line of code means the code uses 8-bit blocks to represent a character, which is one of several ways to encode characters. Chapter 4 provides more information on <dfn id="PythonScr-2.xhtml_encoding" class="calibre20">encoding</dfn>.

You can now edit your script in your Python editor of choice.

## 2.14 Loading code into the Python window

The Python window is an interactive interpreter and, in general, you can use it for the quick execution of a few short lines of code. However, you can also load code into the Python window that has already been written and saved as a file. You can copy code from a Python editor or text editor and paste it into the Python window. You can also use the Load Code option to import the complete contents of a script.

Consider the script that was previously exported (i.e., getcount.py). Starting off with an empty prompt section in the Python window, right-click and click Load Code. Then choose a Python script file, such as the getcount.py script.

![Contents of the getcount.py script loaded into the Python window.](OEBPS/image/ch02_fig057.jpg)

When the existing script is loaded, notice that all the lines are added to the prompt section, including any comments. The lines of code from the script are not run one by one as they are loaded. This allows you to preview all the lines of code and make any necessary changes before running the code.

When you run the code by pressing Enter, the code is executed and appears in the transcript, again including any comments.

![Results of running the script loaded into the Python window.](OEBPS/image/ch02_fig058.jpg)

Normally, you would not want to run lengthy scripts from within the Python window, but loading blocks of existing code saves time compared with typing or copying and pasting individual lines of code.

Being able to save your work as scripts, load existing code from scripts, and copy and paste code from existing scripts makes it easier to go back and forth between the Python window and a Python editor. Ultimately, you will typically want to save your final code as a script file for future use.

## 2.15 Using IDEs for ArcGIS Desktop 10.x

Although this book is focused strictly on the use of Python for ArcGIS Pro, many users who are still using ArcGIS Desktop 10.*x* may find themselves running scripts for both versions. Running both versions can present a challenge because you are using two different versions of Python. The two versions can exist side by side on a single computer, but you will need to adjust how you use your IDE. This section explains how to configure your IDE so you can run both versions.

First, using IDLE for ArcGIS Desktop 10.*x* is straightforward because it is installed as a shortcut with the typical installation. You can launch IDLE by searching for the application called IDLE (Python GUI). This application resides in the ArcGIS program group. Running this application brings up the Python Shell.

![Python Shell for Python 2.7.18.4.](OEBPS/image/ch02_fig059.jpg)

This version of IDLE runs Python version 2.7.18.4 and cannot be used to run scripts that are written for Python 3 for use with ArcGIS Pro. The interface, however, is nearly identical to the IDLE 3.9.18 Shell. ArcGIS Desktop 10.*x* uses only a single environment, so you don’t have to worry about different versions of IDLE.

PyCharm is an excellent choice to work with both versions of Python because the configuration is relatively easy. A single installation of PyCharm can use multiple interpreters. To configure PyCharm for this purpose, click File > New Projects Setup > Settings for New Projects. In the Settings dialog box, click Project Interpreter in the left panel. Ignore the existing options in the drop-down menu, and instead click Add Interpreter on the right. Then click Add Local Interpreter. In the Add Python Interpreter dialog box, click System Interpreter on the left side. PyCharm will likely have recognized the interpreters that are installed as part of a typical ArcGIS installation, including C:\Python27\ArcGIS10.8\python.exe. If this interpreter is not recognized, you can browse to this file manually.

![Adding an interpreter for Python 2.7 in PyCharm.](OEBPS/image/ch02_fig060.jpg)

Once the system interpreter has been selected, it will show up as the project interpreter. The list of packages for this interpreter is also shown. Click OK to apply the project interpreter. You may need to restart your computer for the settings to take effect. When you start a new project in PyCharm, you have the option to choose one of the preconfigured interpreters. In the New Project dialog box, click the Existing interpreter option. You now have the option to use the Python 2.7 interpreter for ArcGIS Desktop 10.*x* or the Python 3.9 interpreter for ArcGIS Pro.

![Options for using an existing interpreter in PyCharm.](OEBPS/image/ch02_fig061.jpg)

PyCharm can be used to easily switch between Python 2.7 and Python 3.9, as well as between multiple environments for ArcGIS Pro—all with a single installation of PyCharm. This ability makes PyCharm a robust IDE for complex projects with multiple versions or environments.

## Points to remember

*   Working with Python requires the use of an editor, such as a general-purpose code editor or a specific Python editor. The default Python editor that installs with every version of Python is called IDLE. This book uses IDLE and PyCharm. PyCharm must be installed and/or configured separately.
*   IDLE is installed by default but you may need to add a desktop shortcut manually. PyCharm requires a separate installation, followed by some configuration steps so it uses the correct Python environment for ArcGIS Pro.
*   Although each editor has a different look and feel, all editors allow you to run Python code line by line using an interactive interpreter and as a complete Python script. The actual Python code is identical and does not depend on the editor being used.
*   If your projects require writing script for both ArcGIS Pro and ArcGIS Desktop 10.*x*, PyCharm is recommended as an editor because it can handle multiple versions and environments more easily. IDLE requires a different version for each Python version and environment.
*   Notebooks are a good alternative to traditional Python editors like IDLE and PyCharm. Notebooks are integrated into ArcGIS and require no installation or configuration. Python code in a notebook is organized in cells. In addition to Python code, notebooks can include formatted text, URLs, images, and several other elements.
*   ArcGIS Pro includes the Python window, which works as an interactive interpreter for Python. The Python window is a quick and convenient way to run geoprocessing tools while taking advantage of the full functionality of Python. It also provides a great way for beginners to learn Python.
*   You enter code into the prompt section of the Python window, and the transcript section records all the code that has been run, as well as any results or messages.
*   The Python window is fully integrated with the geoprocessing framework in ArcGIS Pro. You can use layers in the current map as tool inputs, outputs are added to the current map, and the executed tools are added to the geoprocessing history. You can also drag layers and tools into the Python window to assist with writing your code.
*   The Python window includes several types of autocompletion prompts to assist with writing proper syntax and reducing typos.
*   You can save code from the Python window to a script file, and you can load code from existing scripts into the Python window.

## Key terms

*   <dfn class="calibre20">[autocompletion prompt](#PythonScr-2.xhtml_autocompletion_prompt)</dfn>
*   <dfn class="calibre20">[command line](#PythonScr-2.xhtml_command_line)</dfn>
*   <dfn class="calibre20">[command prompt](#PythonScr-2.xhtml_command_prompt)</dfn>
*   <dfn class="calibre20">[conda](#PythonScr-2.xhtml_conda)</dfn>
*   <dfn class="calibre20">[console](#PythonScr-2.xhtml_console)</dfn>
*   <dfn class="calibre20">[encoding](#PythonScr-2.xhtml_encoding)</dfn>
*   <dfn class="calibre20">[environment](#PythonScr-2.xhtml_environment)</dfn>
*   <dfn class="calibre20">[exposed](#PythonScr-2.xhtml_exposed)</dfn>
*   <dfn class="calibre20">[IDLE Shell](#PythonScr-2.xhtml_IDLE_Shell)</dfn>
*   <dfn class="calibre20">[indentation](#PythonScr-2.xhtml_indentation)</dfn>
*   <dfn class="calibre20">[integrated development environment (IDE)](#PythonScr-2.xhtml_integrated_development_environment_(IDE))</dfn>
*   <dfn class="calibre20">[Integrated DeveLopment Environment (IDLE)](#PythonScr-2.xhtml_Integrated_DeveLopment_Environment_(IDLE))</dfn>
*   <dfn class="calibre20">[interactive interpreter](#PythonScr-2.xhtml_interactive_interpreter)</dfn>
*   <dfn class="calibre20">[interpreted programming language](#PythonScr-2.xhtml_interpreted_programming_language)</dfn>
*   <dfn class="calibre20">[Jupyter Notebook](#PythonScr-2.xhtml_Jupyter_Notebook)</dfn>
*   <dfn class="calibre20">[module](#PythonScr-2.xhtml_module)</dfn>
*   <dfn class="calibre20">[multiline construct](#PythonScr-2.xhtml_multiline_construct)</dfn>
*   <dfn class="calibre20">[notebook](#PythonScr-2.xhtml_notebook)</dfn>
*   <dfn class="calibre20">[package](#PythonScr-2.xhtml_package)</dfn>
*   <dfn class="calibre20">[package manager](#PythonScr-2.xhtml_package_manager)</dfn>
*   <dfn class="calibre20">[pane](#PythonScr-2.xhtml_pane)</dfn>
*   <dfn class="calibre20">[print](#PythonScr-2.xhtml_print)</dfn>
*   <dfn class="calibre20">[prompt](#PythonScr-2.xhtml_prompt)</dfn>
*   <dfn class="calibre20">[PyCharm](#PythonScr-2.xhtml_PyCharm)</dfn>
*   <dfn class="calibre20">[Python editor](#PythonScr-2.xhtml_Python_editor)</dfn>
*   <dfn class="calibre20">[Python environment](#PythonScr-2.xhtml_Python_environment)</dfn>
*   <dfn class="calibre20">[Python Shell](#PythonScr-2.xhtml_Python_Shell)</dfn>
*   <dfn class="calibre20">[Python window](#PythonScr-2.xhtml_Python_window)</dfn>
*   <dfn class="calibre20">[run](#PythonScr-2.xhtml_run)</dfn>
*   <dfn class="calibre20">[script](#PythonScr-2.xhtml_script)</dfn>
*   <dfn class="calibre20">[secondary prompt](#PythonScr-2.xhtml_secondary_prompt)</dfn>
*   <dfn class="calibre20">[snippet](#PythonScr-2.xhtml_snippet)</dfn>
*   <dfn class="calibre20">[syntax highlighting](#PythonScr-2.xhtml_syntax_highlighting)</dfn>
*   <dfn class="calibre20">[transcript](#PythonScr-2.xhtml_transcript)</dfn>
*   <dfn class="calibre20">[virtual environment](#PythonScr-2.xhtml_virtual_environment)</dfn>

## Review questions

*   What does IDE stand for?
*   What does it mean that Python is an interpreted language?
*   Which Python editor comes installed with every version of Python?
*   What are some of the recommended Python editors to work with ArcGIS Pro?
*   What are some of the differences and similarities between the recommended Python editors?
*   What are the general steps to install and/or configure each of the recommended Python editors?
*   What is the default Python environment when working with ArcGIS Pro?
*   What is syntax highlighting?
*   What is the file extension for a Python script file?
*   How do you open the Python window in ArcGIS Pro?
*   What are the two sections of the Python window, and what purpose does each one serve?
*   What are some typical examples of autocompletion prompts in the Python window, and how do they help you write proper code?
*   Which features of the Python window illustrate that it is fully integrated with the geoprocessing framework of ArcGIS Pro?
*   How can you save your code from the Python window to a script file, and how can you load an existing script into the Python window?

# Chapter 3 Geoprocessing in ArcGIS Pro

## 3.1 Introduction

This chapter introduces the geoprocessing framework in ArcGIS Pro, including the use of tools, models, and scripts. Understanding the geoprocessing framework is helpful in writing effective Python scripts. Python and ModelBuilder are often used in tandem, so a good knowledge of ModelBuilder is recommended to get the most out of Python scripting.

## 3.2 What is geoprocessing?

<dfn id="PythonScr-3.xhtml_geoprocessing" class="calibre20">Geoprocessing</dfn> in ArcGIS Pro allows you to perform spatial analysis and modeling as well as automate GIS tasks. A typical <dfn id="PythonScr-3.xhtml_geoprocessing_tool" class="calibre20">geoprocessing tool</dfn> takes input data (a feature class, raster, or table), performs a geoprocessing task, and produces output data as a result. ArcGIS Pro contains more than a thousand geoprocessing tools. Examples of geoprocessing tools include tools for creating a buffer, adding a field to a table, and geocoding a table of addresses.

![Conceptual representation of a geoprocessing tool.](OEBPS/image/ch03_fig001.jpg)

Geoprocessing supports the automation of workflows by creating a sequence that combines a series of tools. The output of one tool effectively becomes the input for the next tool. Creating these automated workflows by combining geoprocessing tools can be accomplished in ArcGIS Pro using models and scripts.

The <dfn id="PythonScr-3.xhtml_geoprocessing_framework" class="calibre20">geoprocessing framework</dfn> in ArcGIS Pro consists of a set of windows and dialog boxes to organize and run tools. This framework makes it easy to create, run, manage, document, and share geoprocessing workflows. Geoprocessing includes a set of tools that operate on data. The basic geoprocessing framework comprises the following:

*   A collection of tools, organized in toolboxes and toolsets
*   Methods to find and run tools
*   Environment settings and other geoprocessing options that control how tools are run
*   Tool dialog boxes for specifying tool parameters and controlling the execution of tools
*   ModelBuilder, a visual programming language for creating models that allow for the sequencing of tools
*   Python window for running tools using Python
*   Geoprocessing history that logs the tools being executed
*   Methods for creating Python scripts and using them as tools

The sections that follow describe these components in more detail. A few characteristics of this geoprocessing framework make it possible to work with tools in a consistent yet flexible manner. These characteristics include the following:

*   All tools can be accessed from their toolbox, which makes for a consistent procedure for accessing tools, models, and scripts.
*   All tools are documented in a similar manner, which allows for consistent cataloging and searching.
*   All tools have a similar user interface (the tool dialog box) for specifying the tool parameters.

## 3.3 Using toolboxes and tools

Geoprocessing tools perform operations on datasets. Exactly which tools you have available depends in part on which license level you have: Basic, Standard, or Advanced. Almost all the typical tools, however, are part of the Basic license. Availability of tools also depends on whether you have a license for extensions, such as ArcGIS 3D Analyst™, ArcGIS Network Analyst™, and ArcGIS Spatial Analyst™. The organization of the tools, however, remains the same, regardless of the license level or extensions.

Geoprocessing tools are typically accessed using the Geoprocessing pane. To open this pane from within ArcGIS Pro, click on the Analysis tab, and click Tools.

![Geoprocessing pane.](OEBPS/image/ch03_fig002.jpg)

Locating tools using the Geoprocessing pane is accomplished in a variety of ways:

*   You can search for tools by name.
*   Tools can be added to a list of favorites—a default list with commonly used tools is already present.
*   Tools that have recently been run will show up below the favorites.
*   You can browse to Toolboxes to locate specific tools.
*   Tools available through Portal for ArcGIS are listed separately.

Geoprocessing tools are organized into <dfn id="PythonScr-3.xhtml_toolbox" class="calibre20">toolboxes</dfn>—for example, Analysis Tools, Cartography Tools, and Geocoding Tools, among others.

![Toolboxes in the Geoprocessing pane.](OEBPS/image/ch03_fig003.png)

Each toolbox typically contains one or more <dfn id="PythonScr-3.xhtml_toolset" class="calibre20">toolsets</dfn>, and each toolset contains one or more tools.

![Example toolbox, Analysis Tools, containing toolsets and tools.](OEBPS/image/ch03_fig004.png)

Considering the number of tools available, browsing can be cumbersome if you don’t know where to look.

You can find the tools you need in several ways. First, some of the most used tools can be accessed directly from the Analysis tab in ArcGIS Pro. However, only a handful of tools are listed under the Analysis Gallery.

![Tools in the Analysis gallery.](OEBPS/image/ch03_fig005.png)

Although the number of tools here is limited, you can customize the Analysis Gallery to show the tools you use frequently.

Second, you can search for tools. The Geoprocessing pane includes a search bar at the top. Enter a search term here to see the available tools. The search returns tools with the exact name of the tool, as well as other tools in which the term appears in the description or which provide similar functionality.

![Search result for tools with the term “buffer.”](OEBPS/image/ch03_fig006.jpg)

A search for the term “buffer” returns the tools Buffer, Buffer 3D, Graphic Buffer, and so on, as well as tools such as Select Layer By Location, which includes a distance option. You can also enter more conceptual terms that describe the nature of the analysis instead of the actual tool name. For example, terms such as “proximity,” “overlay,” “summary,” or “regression” will suggest tools that may be of interest within those general types of analysis.

Scroll through the search results and double-click on the tool of interest to bring up the tool dialog box.

## 3.4 Types and categories of tools

ArcGIS Pro contains several types of tools, and each is designated by a different symbol.

<dfn id="PythonScr-3.xhtml_built-in_tool" class="calibre20">Built-in tools</dfn>: These tools are built using ArcObjects and a compiled programming language such as C++. Esri creates these tools when authoring its software, and most of the tools in ArcGIS Pro are built-in tools.

![A hammer symbol for built-in tools.](OEBPS/image/ch03_fig007.jpg)

<dfn id="PythonScr-3.xhtml_script_tool" class="calibre20">Script tools</dfn>: These tools consist of Python scripts that are accessible using a tool dialog box. When a tool is executed, a script is run to carry out the geoprocessing operations.

![A script symbol for script tools.](OEBPS/image/ch03_fig008.jpg)

<dfn id="PythonScr-3.xhtml_model_tool" class="calibre20">Model tools</dfn>: These tools are created using ModelBuilder.

![A model symbol for model tools.](OEBPS/image/ch03_fig009.jpg)

Although these types of tools are created using different methods, the tool dialog boxes for all tools look the same, which is one of the strengths of the geoprocessing framework in ArcGIS Pro.

There are also two categories of tools:

*   <dfn id="PythonScr-3.xhtml_system_tool" class="calibre20">System tools</dfn>: These tools are created by Esri and installed as part of the regular ArcGIS Pro software. Exactly which system tools are available depends on the product license level and number of extensions. Most system tools are built-in tools, but several script tools are also authored by Esri.
*   <dfn id="PythonScr-3.xhtml_custom_tool" class="calibre20">Custom tools</dfn>: These tools commonly consist of script and model tools. Custom tools can be created by a user but can also be obtained from a third party and added to ArcGIS Pro.

When using geoprocessing tools, you may not notice which tools are system tools and which are custom tools because they are designed to work the same way. Once a custom tool is created, it can be added to a geoprocessing workflow the same way as any of the system tools.

## 3.5 Running tools using tool dialog boxes

When you find a tool, you can open it by clicking it, which brings up the tool dialog box. Each tool has parameters that must be specified before the tool can be run. A <dfn id="PythonScr-3.xhtml_tool_parameter" class="calibre20">tool parameter</dfn> is a text string, number, or other input. The <dfn id="PythonScr-3.xhtml_tool_dialog_box" class="calibre20">tool dialog box</dfn> provides an easy-to-use interface for specifying these parameters. The tool dialog box allows browsing for and choosing datasets, choosing options from a list, and entering values.

Most tools require one or more input datasets. Other common parameters are preset text strings called <dfn id="PythonScr-3.xhtml_keyword" class="calibre20">keywords</dfn>. Although each tool has one or more parameters, not all parameters are required. Optional parameters have default values that are set by the tool. You can accept the default value simply by not changing the parameter or not specifying a value. Default values for keywords are typically shown in the tool dialog box when it is first opened. An example of the tool dialog box for the Clip tool is shown in the figure.

![Clip tool dialog box.](OEBPS/image/ch03_fig010.jpg)

You can get help with a tool in a few ways. Hovering over the blue question mark in the upper right causes a pop-up window to appear that shows a quick summary of the tool. If you are not familiar with the tool, this description is useful for ensuring you have the correct tool.

![Pop-up window with a summary of the Clip tool.](OEBPS/image/ch03_fig011.jpg)

Clicking on the blue question mark symbol brings up the online help page for the tool using your default browser. The help provides a more complete description of the tool, including a detailed description of the tool parameters.

![Online help page for the Clip tool.](OEBPS/image/ch03_fig012.jpg)

You will view help pages in more detail in later chapters for examples of how to use a tool in a Python script.

From within the tool dialog box, you can also get help on each parameter by hovering over the blue information symbol that appears on the left of the parameter name.

![Help on tool parameter from within the tool dialog box using the information symbol.](OEBPS/image/ch03_fig013.jpg)

The tool dialog box contains the parameters that must be specified for the tool to run. Notice that the Clip tool has a total of three parameters. Parameters that are flagged by a small red asterisk are required and need a value. Some tools also have optional parameters, as indicated by the absence of an asterisk symbol. You do not need to specify a value for optional parameters for tools to run. A default value will be used.

The tool dialog box has several mechanisms for ensuring proper inputs. For example, instead of typing a path and file name, you can click the drop-down arrow to choose from a list of feature layers in the current map. The drop-down arrow appears only when there are acceptable feature layers in your map to choose from.

![Drop-down list of feature layers to choose from in the tool dialog box.](OEBPS/image/ch03_fig014.jpg)

You can also use the Browse button to browse to data on disk. These options not only prevent typos, but also check for valid data input. For example, the Union tool input features must consist of polygon feature classes, so the selection and browsing options show only polygon feature classes.

You can also specify parameters by dragging feature layers from the Contents pane or Catalog pane.

Consider an example dialog box that has the parameters completed. The input features consist of a feature class called roads, which is being clipped by a feature class called floodzones. The output feature class is a feature class called roads_clip.

![Completed parameters for the Clip tool.](OEBPS/image/ch03_fig015.jpg)

When you click Run, the Clip tool runs. A progress bar at the bottom appears and shows the tool being executed. Upon completion, a confirmation message appears with a check mark and two links: View Details and Open History.

![Tool dialog box following successful tool completion.](OEBPS/image/ch03_fig016.jpg)

The View Details link brings up a summary of the tool’s execution, including the parameters and geoprocessing messages. This summary is particularly helpful for warnings or errors.

![Summary of the Clip tool execution.](OEBPS/image/ch03_fig017.jpg)

The History pane shows a complete list of all the geoprocessing tools that were run in the current session.

![History pane.](OEBPS/image/ch03_fig018.jpg)

Hovering over, or clicking on, an entry in the history brings up the same information for an individual tool as the View Details link. Double-clicking on an entry opens the tool dialog box with the parameters already populated. Reviewing the geoprocessing history can be valuable in several ways. First, you can review the parameters that were used to run a tool. After running many tools, it is easy to forget all the parameters you used. Second, you can run the same tool again directly from the history. The tool dialog box will be populated with the same parameters as before, and you can use these same parameters or modify them. Finally, you can review any warning or error messages. The geoprocessing history is saved as part of the project so you can return to it in the future.

When a tool is finished running, the resulting feature class is added by default as a feature layer to the contents of the current map. However, not all tools create outputs that can be added to a map. For example, the Get Count tool has only one input parameter, which is a feature class or table.

![Get Count tool dialog box.](OEBPS/image/ch03_fig019.jpg)

<details id="8"><summary>Description</summary>

Single parameter is Input Rows, with roads as the feature class.</details> 

The output is a count of the number of rows in the input feature class or table.

![Summary of the Get Count tool execution, with a row count of 6,644 roads.](OEBPS/image/ch03_fig020.jpg)

In this case, the only way to see the result of running the tool is to check the summary of the tool execution.

Take a moment to review the tool parameters in a tool dialog box again. When an incorrect parameter is specified, an error symbol appears.

![Error symbol for incorrect parameter for Clip Features.](OEBPS/image/ch03_fig021.jpg)

Hovering over the symbol shows a brief description whereas clicking the symbol brings up a more detailed error message. In this case, the clip features do not exist.

![Error message for incorrect parameter.](OEBPS/image/ch03_fig022.jpg)

Sometimes a warning symbol appears, indicating that running the tool may lead to undesired results.

![Warning symbol for parameter leading to an undesired output.](OEBPS/image/ch03_fig023.jpg)

A warning message does not prevent the tool from running, but you may want to review the warning before running the tool. In this case, the output dataset already exists and will be overwritten if the tool is executed.

![Warning message for parameter that feature class already exists.](OEBPS/image/ch03_fig024.jpg)

This message is common. Once a tool is executed, the tool dialog box remains open, and the tool parameters continue to be populated with the same values. Because the tool created the output features, the feature class already exists.

## 3.6 Specifying environment settings

Geoprocessing operations are influenced by <dfn id="PythonScr-3.xhtml_environment_setting" class="calibre20">environment settings</dfn>. These settings function as additional parameters that affect how a tool is run. You can view Environments from the Analysis tab. The Environments dialog box allows you to view and set the environments for all geoprocessing operations.

![Environments dialog box.](OEBPS/image/ch03_fig025.jpg)

Many settings are available, but one of the most important is the current workspace. Most geoprocessing tools use datasets as inputs and then output new datasets. A <dfn id="PythonScr-3.xhtml_workspace" class="calibre20">workspace</dfn> consists of a path to where these datasets are located. Complete path and file names for datasets can be quite long—for example, C:\Data\project_A12\water\final.gdb\roads. After your workspace is set, you need to specify only the base name in the tool dialog box. In the preceding example, you set the workspace to C:\Data\project_A12\water\final.gdb, and then enter only the base name “roads” when specifying tool parameters. This shortcut results in not having to type these lengthy paths every time (and possibly introduce typos). After you set your current workspace, it is the default location when you browse for a file on disk.

An example of a current workspace is shown in the figure.

![Example of a current workspace, C:\Demo\Project.gdb.](OEBPS/image/ch03_fig026.jpg)

Once the workspace is set, you can specify a feature class inside this workspace by typing only the base name of the feature class. Once the base names are entered and you hover again inside the parameter, the full path appears.

![Using base names roads and zones for tool parameters.](OEBPS/image/ch03_fig027.jpg)

The current workspace applies to both input and output datasets. Valid workspaces include folders (for stand-alone datasets such as shapefiles), geodatabases, and geodatabase feature datasets. The default workspace is the default geodatabase for the project.

There are two types of workspaces: (1) the <dfn id="PythonScr-3.xhtml_current_workspace" class="calibre20">current workspace</dfn>, which specifies, by default, where inputs are taken from and where outputs are placed; and (2) the <dfn id="PythonScr-3.xhtml_scratch_workspace" class="calibre20">scratch workspace</dfn>, which is primarily used by model and script tools to write intermediate data.

There are also settings for specific data types (such as a geodatabase, raster, or TIN [triangulated irregular network]) and specific types of functions (such as geostatistical analysis). Typically, you need to set only a few of these environments for a workflow because many of them do not apply to the data and tools you are using.

Environments are always at work. In other words, even if you don’t specify them, they have default values that are used when a tool is run. For example, the default output coordinate system is the same as the input. Therefore, when you run a tool, the coordinate system is not changed, unless you specify otherwise in the Environments dialog box.

Environments can be specified at several levels, and a specific hierarchy commands this process:

*   The first level is the application. On the Analysis tab, click Environments to bring up the Environments dialog box. Any settings created here are passed to the geoprocessing tools that are called by the application.
*   The second level is the individual tool. Every tool dialog box has an Environments tab. When you click this tab, only those environments that are relevant to the tool are shown. Any settings created here are applied only to the current running of the tool, and these settings temporarily override the settings passed by the application from the Environments dialog box. These settings are not saved to the tool but apply only to a single execution of the tool.

![Environment settings for the Clip tool.](OEBPS/image/ch03_fig028.jpg)

*   The third level is a model. Environments can be created as part of the model properties. Any settings created in the model override the settings passed by the application settings. Model environments are saved as part of the model.
*   The fourth and final level is a script. Environment settings can be coded into a Python script, and these settings override the settings passed by the application or the tool dialog box. These settings are saved as part of the Python code in the script file.

In general, environments are passed down in this hierarchical system, but you can override these settings at each level. In practice, you typically set a few environment settings at the level of the application and only use the lower levels if you have a specific reason to do so. For example, when you need the output coordinate system for just one tool to be different from the rest of your analysis, you can set the environment at the level of that tool.

Python script tools and Python toolboxes run within the ArcGIS Pro application, and as a result, the environment settings from the application are passed to these tools. Stand-alone Python scripts that run separately from ArcGIS Pro, however, do not recognize the application’s environment settings. As a result, a stand-alone script may require code to specifically address relevant environment settings.

## 3.7 Using batch processing and dynamic naming

Most tools use a limited number of input datasets. For example, the Clip tool uses only a single input feature class and clips it using a single clip feature class. What if you wanted to run the same tool using similar settings on many input datasets? This is where batch processing comes in. In the context of geoprocessing in ArcGIS Pro, <dfn id="PythonScr-3.xhtml_batch_processing" class="calibre20">batch processing</dfn> means running a single tool multiple times using different parameters without further intervention.

Most geoprocessing tools can be run in <dfn id="PythonScr-3.xhtml_batch_mode" class="calibre20">batch mode</dfn>. The logic of batch processing is that the same tool is run multiple times with only slight modifications of the parameters. Each run is called an <dfn id="PythonScr-3.xhtml_iteration" class="calibre20">iteration</dfn>. In the case of multiple input feature classes that each require processing, the batch tool iterates over all the input feature classes and performs the same task on each one.

To bring up the batch version of a geoprocessing tool, from the list of tools in the Geoprocessing pane, right-click on a tool, and click Batch.

![Batch option for geoprocessing tools.](OEBPS/image/ch03_fig029.jpg)

The tool name is replaced by the batch version—for example, Batch Clip for the Clip tool.

![Batch Clip tool dialog box.](OEBPS/image/ch03_fig030.jpg)

For tools with multiple input parameters, you must choose which parameter to use as a batch parameter. You can choose only one. For example, in the case of the Clip tool, you can use multiple input feature classes to clip with the same clip feature class or one input feature class to clip with multiple clip feature classes, but not both.

You can make a temporary batch tool or save the batch tool to a toolbox. The latter would be a good option if you anticipate doing the same type of batch processing several times.

In the next panel of the dialog box, you enter the tool parameters. The batch tool dialog box looks much the same as the regular version of the same tool, but the chosen batch parameter now has multiple entries. The figure shows an example of a completed batch tool dialog box.

![Completed batch tool dialog box with three input features: parks, rivers, and soils.](OEBPS/image/ch03_fig031.jpg)

The batch inputs are entered one at a time. Every time you enter a value, a new empty row is created to enter the next one. For the other parameters, you provide only a single value, which is the same as in the regular tool. The outputs, in this case, require some special consideration. The Batch Clip tool creates an output feature class for every input feature class. To avoid entering a unique name for each output, a special naming technique is used called <dfn id="PythonScr-3.xhtml_dynamic_naming" class="calibre20">dynamic naming</dfn>. This technique uses the variable %Name% in the name of the output feature class. This technique means that the first part of the name is obtained from the input feature class, followed by the rest of the name—in this example, _clip. In the example, the input feature classes are called parks, rivers, and soils, and the corresponding output feature classes are called parks_clip, rivers_clip, and soils_clip. If the %Name% variable is not used, the tool creates the same output feature class with every iteration, effectively overwriting the previous results.

Dynamic naming using %Name% relies on a technique known as <dfn id="PythonScr-3.xhtml_inline_variable_substitution" class="calibre20">inline variable substitution</dfn>. Effectively, the value of the variable is substituted by another value. This technique is used in ModelBuilder and applied here for batch processing tools.

Dynamic naming does not apply only to the names of feature classes or raster datasets. You can also specify other elements of the output, including workspaces, catalog paths, and file extensions. The %Workspace Name% variable allows you to specify the workspace or folder name. This means, for example, that each output can be saved to its own folder. The %Path% variable allows you to specify the catalog location—i.e., any part of the path other than the name of the dataset. The %Extension% variable makes it possible to specify different file extensions.

Not all batch tools require dynamic naming. Consider, for example, the Add Field tool. Running this tool in batch mode allows you to add the same new field to many input feature classes. Because the tool updates each input feature class, there are no output files to name.

![Batch Add Field tool dialog box.](OEBPS/image/ch03_fig032.jpg)

Running a tool in batch mode can be useful for setting up many geoprocessing tasks. Although filling out the batch tool requires some effort, once the batch parameter values are filled in, the tool runs in batch mode multiple times without additional user input. Running a tool in batch mode, however, does not reduce the time it takes for a tool to run. For example, running the Clip tool in batch mode using 20 input feature classes takes the same amount of time as running the stand-alone Clip tool 20 times with the identical parameters. Time is saved by the quicker setup, not by faster tool execution.

Batch mode is not available for all geoprocessing tools. Most notably, some tools already work with multiple input datasets—for example, Intersect and Union. For these tools, the batch option is dimmed.

Some tools allow you to process multiple inputs, but they still can be run in batch mode. Consider the Cell Statistics tool in the raster domain. The tool allows you to enter several rasters and calculate a specific overlay statistic on a per-cell basis.

![Cell Statistics tool dialog box.](OEBPS/image/ch03_fig034.jpg)

In batch mode, the input rasters cannot be used as the batch parameter, but instead the overlay statistic can be used. Batch mode allows you to determine multiple statistics for multiple input rasters.

![Batch Cell Statistics tool dialog box.](OEBPS/image/ch03_fig035.jpg)

Dynamic naming is used here to capture the name of the overlay statistic. In the example, after tool execution, the output rasters are called “statistics_MEAN,” “statistics_MAXIMUM,” and “statistics_MINIMUM.”

Recall that when setting up a tool to run in batch mode, you have the option to make a temporary batch tool or save the batch tool to a toolbox. Saving the batch tool makes it possible to reuse the same tool. It also makes it possible to take a closer look at how batch tools work. Consider the earlier example of using the Batch Clip tool to process three input feature classes. The batch tool is saved to a custom toolbox file.

![Batch Clip tool dialog box.](OEBPS/image/ch03_fig036.jpg)

Following tool execution, the tool is added to the toolbox as a model tool. All batch tools are, in fact, created as models, regardless of whether they are created as a temporary tool or saved to a toolbox. The latter option makes it easier to locate the model tool after tool execution, and it can be used in other projects.

![Batch tool saved as a model to a custom toolbox.](OEBPS/image/ch03_fig037.jpg)

Double-clicking the model tool brings up the Batch Clip tool with the chosen batch parameter, but the parameter values are not preserved.

![Batch Clip model tool dialog box.](OEBPS/image/ch03_fig038.jpg)

Batch geoprocessing makes it easier to automate certain tasks, but there are limitations. First, only one tool parameter can be used as the batch parameter. Second, the values for the batch parameter must be entered one by one. Thus, batch processing is useful for processing a relatively small number of datasets, but it is not a realistic option for large numbers. Python scripting, on the other hand, has no such limitations.

In addition to running regular geoprocessing tools in batch mode, a handful of specific batch system tools is available. For example, the Data Management toolbox contains the Project tool, which creates a new feature class with a different coordinate system from the input feature class. The Project tool uses only a single input feature class. The Batch Project tool, on the other hand, is the batch version of this tool and allows for multiple input feature classes. The same can be accomplished by running the Project tool in batch mode, but the parameter controls vary slightly.

![Batch Project tool dialog box.](OEBPS/image/ch03_fig039.jpg)

Other batch system tools include Batch Import Data, Batch Update Fields, Batch Build Pyramids, and Batch Calculate Statistics. Most of these batch system tools are written as script tools.

## 3.8 Using models and ModelBuilder

The execution of single tools is a practical way to accomplish certain GIS tasks. In a typical GIS workflow, however, you often need to run a sequence of tools to obtain the desired result. You could simply run through the sequence by running one tool at a time, but this process has limitations, especially if your workflows are long and repetitive. ModelBuilder is one approach to creating this sequence of tools, in which the output of one tool becomes the input to another tool. <dfn id="PythonScr-3.xhtml_ModelBuilder" class="calibre20">ModelBuilder</dfn> is like a visual programming language—rather than using text-based instructions, it uses a visual flowchart to sequence geoprocessing tasks. A <dfn id="PythonScr-3.xhtml_model" class="calibre20">model</dfn>, in this context, is a visual representation of a sequence of geoprocessing tasks. Within ArcGIS Pro, models are tools, and once they are created, they work just like any other tool.

You can use any system or custom tool in your model, and there is no limit to how many tools you can use in a single model. Models can also include other models (because models are tools), and you can use iteration loops and conditions to control the flow of a model.

Before looking at how to create and run a model, first familiarize yourself with the basic elements of a model. <dfn id="PythonScr-3.xhtml_element" class="calibre20">Elements</dfn> are the building blocks of a model. Elements include tools, data variables, value variables, and connectors.

![Elements of a model, including tools, input data, output data, values, and connectors, which are shown as arrows.](OEBPS/image/ch03_fig040.jpg)

Geoprocessing tools are the basic building blocks of a model. Tools perform geoprocessing operations on geographic data. Data variables reference data on disk (or a layer in a map). Data variables can be inputs or outputs. Value variables are items such as strings, numbers, Boolean values (True or False), spatial references, linear units, and extents. In short, value variables contain anything but references to data on disk. <dfn id="PythonScr-3.xhtml_variable" class="calibre20">Variables</dfn> can be used as both inputs and outputs of tools. Derived data, or the output of one tool, becomes the input for another tool.

Data and values are connected to tools by <dfn id="PythonScr-3.xhtml_connector" class="calibre20">connectors</dfn>. The connector arrows show the direction of geoprocessing tasks. Connectors come in four types: (1) data connectors, which connect data and value variables to tools; (2) environment connectors, which connect a variable containing an environment setting to a tool; (3) precondition connectors, which connect a variable to a tool; and (4) feedback connectors, which connect the output of a tool back into the same tool or a previous tool as input.

![Four types of connectors used in models.](OEBPS/image/ch03_fig041.jpg)

Connectors create model processes. A <dfn id="PythonScr-3.xhtml_model_process" class="calibre20">model process</dfn> consists of at least one tool and the variables connected to the tool. The connector arrows specify the sequence of processing. A typical model contains several connected processes. Complex models can contain hundreds of processes.

Creating a model and running tools in ModelBuilder consists of several steps:

1.  Create a model.
2.  Add data and tools to the model.
3.  Create connectors and fill in the tool parameters.
4.  Save the model.
5.  Run the model.
6.  Examine the model results.

Each of these steps is explained in more detail, including an example as follows.

1.  **Create a model:** Two main ways exist to create a model: (1) On the Analysis tab in ArcGIS Pro, you can click the ModelBuilder button; or (2) you can right-click a toolbox in the Catalog pane, and then click New > Model, which opens a new blank model in ModelBuilder.

![New blank model in ModelBuilder.](OEBPS/image/ch03_fig042.jpg)

1.  **Add data and tools to the model:** You can add data to the model by dragging layers from the Contents pane or datasets on disk from the Catalog pane into the Model window. You can add tools to the model by using the Tools drop-down arrow on the ModelBuilder tab and searching for a tool by name. You can also add tools by dragging them from the Geoprocessing pane. In the model in the figure, a feature class named roads has been added as a data element, and the Buffer tool has been added as a tool. Because the output of the Buffer tool is a new feature class, it is automatically added as a derived data element.

![Adding elements to a model, including data and tools.](OEBPS/image/ch03_fig043.jpg)

1.  **Create connectors and fill in the tool parameters:** When you initially drag tools and data to a model, the process is not ready to run because the required parameter values have not been specified. When any part of a process appears gray in the model, it means that parameters are still missing. Parameters can be specified by opening the tool dialog box for each tool and then specifying tool parameters as you would for any tool. Setting parameters creates connecting arrows, or connectors, between datasets and tools. Once all the required parameters for a process are set, the model process elements are turned into a specific color to show they’re ready to run.

![Ready-to-run model process with tool parameters completed.](OEBPS/image/ch03_fig044.jpg)

1.  **Save the model:** You can save your model by clicking Save on the ModelBuilder tab. Click Properties to change the name of the model and its label.
2.  **Run the model:** Once all the parameters are specified, the model is ready to run. You can run the entire model by clicking Run on the ModelBuilder tab. You can also run a single process by itself by right-clicking a tool and clicking Run. A model progress dialog box indicates the progress made in running the tools included in the model. When the model run is completed, the model elements (other than the data inputs) have drop shadows to indicate the tools have been run and the output datasets have been created.

![Complete model process with drop shadows for executed tools and output datasets.](OEBPS/image/ch03_fig045.jpg)

1.  **Examine the model results:** By default, output datasets created by a model are considered intermediate, which means they are saved to disk but not automatically added to the map. To examine the model result, you can right-click the model element that contains the output dataset, and click Add To Display, which adds the dataset to the current map so you can examine the result.

Additional tools and data can be added to the model using the same steps. In the example model in the figure, the roads layer is buffered, and then intersected with a layer named floodzones. The intersect result is then clipped using a basin layer.

![Additional tools added to the model.](OEBPS/image/ch03_fig046.jpg)

A model in ModelBuilder serves as a visual flowchart of a sequence of geoprocessing tools. The ModelBuilder interface provides an intuitive way to create this sequence. The key is that a model is a tool in a toolbox, which makes it possible to save the model for future use and share it. The model developed so far is relatively simple. However, there is no limit to the number of datasets and tools that can be used in a single model. Sophisticated models can contain many geoprocessing tasks.

Among the advantages of using models to create geoprocessing workflows:

*   ModelBuilder provides an intuitive interface to create workflows.
*   Models provide an efficient mechanism to document workflows.
*   Models can be organized in toolboxes and shared.

Because a model is a tool in a toolbox, it can be scheduled to run at a specific time. When you click Run in a tool dialog box, by default the tool runs immediately. You can also click the drop-down arrow on the right of the Run button to schedule when the tool should be executed.

![Scheduling tool execution.](OEBPS/image/ch03_fig047.jpg)

Scheduling includes options to run the tool at a specific frequency—for example, every day at the same time. The History pane lists all the tools that are scheduled to run. These scheduling options apply to any geoprocessing tool, not just model tools. You can also schedule a model by writing a Python script that imports the toolbox containing the model, and then schedule the script to run at a specific time to run the model as part of the script.

ModelBuilder has much to learn, which is beyond the scope of this book. The ArcGIS Pro help pages provide extensive documentation on ModelBuilder.

A model can be exported to a Python script by clicking Export on the ModelBuilder tab. A model can be exported to a Python file (.py), or it can be sent to the Python window. Exporting a model to Python code can be helpful to learn how tools and environments are used in Python, but limitations exist because not all functionality in ModelBuilder translates perfectly to Python. For example, certain model tools and inline variable substitution must be replaced with equivalent Python functionality. It is not possible to export Python code to a model because of these differences in functionality.

## 3.9 Using scripting

Just as ModelBuilder can be used to create models that run a sequence of tools, a scripting language can be used to create and run this sequence. Scripting languages are relatively easy to learn, and the scripting language used in ArcGIS Pro is Python.

Scripts are analogous to models: ModelBuilder is used to create models, and Python is used to create scripts. ModelBuilder is a visual programming language, and Python is a text-based programming language. And just as models are tools within ArcGIS Pro, scripts can also be tools. Once a script is created, it can become a tool that you can run on its own or use in a model or in another script. Scripts can also be run as stand-alone scripts, outside of ArcGIS Pro. In this case, they are not geoprocessing tools, but it is relatively easy to add a script as a script tool to a toolbox as needed.

If models and scripts are so similar, why use a script instead of a model? ModelBuilder is an intuitive way to create tools and relatively easy to learn for the beginning ArcGIS Pro user. It requires no programming experience, and it has little syntax to learn. Many geoprocessing workflows can be accomplished using models created in ModelBuilder. These models can be shared and modified. ModelBuilder, however, has certain limitations, and some of the more complex geoprocessing operations cannot be accomplished by a model alone. Some specific things you can do with a script that are not possible with a model include the following:

*   Some lower-level tasks are possible only in scripts. For example, cursors let you loop through records in a table, reading the existing rows and inserting new rows.
*   Scripting allows for more advanced programming logic, such as advanced error handling and the use of more advanced data structures. Many scripting languages, including Python, have been extended with additional packages that offer more advanced functions.
*   Scripting can be used to wrap other software–that is, to glue together applications. This capability facilitates the integration of various software applications. For example, Python can be used to access functionality in Microsoft Excel or in the statistical software environment R.
*   A script can be run as a stand-alone script on disk outside ArcGIS Pro. In most cases, you still must have ArcGIS Pro installed on your computer, but ArcGIS Pro does not need to be running for the script to work.

Python scripts can be created and run using a Python editor. You can also run Python code in the Python window of ArcGIS Pro. The Python window works like an interactive interpreter, and code is executed immediately.

To run a tool in Python, type the tool name followed by its parameters. For example, the Python code shown in the figure runs the Clip tool.

![Python code to execute the Clip tool in the Python window.](OEBPS/image/ch03_fig048.jpg)

<details id="9"><summary>Description</summary>

Python code: `arcpy.Clip_analysis('rivers', 'basin', 'rivers_clip')`</details> 

The result is printed to the Python window, and the resulting feature class is added to the current map.

![Result of running the code to execute the Clip tool in the Python window.](OEBPS/image/ch03_fig049.jpg)

Notice that the Python code uses arcpy. This is the ArcPy package, which chapter 5 describes in detail. Don’t worry too much about the exact syntax of the code for now. The basic idea is that you can run a tool by typing the tool name followed by its parameters.

Python code can be entered in the Python window and run immediately. You can also use a text editor or a Python editor to create and run Python files on disk. Python files have a .py extension and are known as <dfn id="PythonScr-3.xhtml_script" class="calibre20">scripts</dfn>. Scripts are programs that can be run from the operating system, from a Python editor, or by using a script tool that runs the script. Following is an example of each.

The code contained in the script clip_example.py is shown in IDLE in the figure. This code is a modified version of the script that is provided on the help page for the Clip tool. Again, don’t worry too much about the exact syntax for now.

![Python script in IDLE to run the Clip tool.](OEBPS/image/ch03_fig050.jpg)

You can browse to the location of this script and double-click the file to run it. You do not need to have ArcGIS Pro open or open the script in a Python editor for the script to run. You can confirm the results of the script execution by examining the data in ArcGIS Pro. Running a script directly has several benefits—most notably, you can set a script to run at a specific time without user intervention.

Another way to run a script is to use a Python editor, such as IDLE or PyCharm. You can open a script in the editor, verify its content, and then run the script. Like running a script directly from the operating system, you do not need to have the ArcGIS Pro application open for the script to run, although you do need to have ArcGIS Pro installed and licensed on your computer to use any geoprocessing tools. One of the benefits of running a script using a Python editor is that messages are printed to the interactive window, including any error messages.

The third way to run a script is to create a script tool that runs the script. For example, you can create your own toolbox, create a script tool (for example, My Clip Tool), and then add the clip_example.py script to this tool.

![Custom toolbox with a scrip tool.](OEBPS/image/ch03_fig051.jpg)

<details id="10"><summary>Description</summary>

MyAnalysis.tbx with script tool My Clip Tool.</details> 

You can then run the script as you would any other geoprocessing tool from within ArcGIS Pro. The benefit of running a script as a script tool from within ArcGIS Pro is that you can integrate the script tool with other tools and models. The tool has its own dialog box, and the tool can be added to a model in ModelBuilder or called by another script. Running a script in this manner also does not require any knowledge of Python because the tool looks and feels like a regular geoprocessing tool. This similarity makes script tools suitable for sharing.

The script used here so far is basic and, in fact, does nothing more than the regular Clip tool. However, it is relatively easy to create scripts whose functionality exceeds that of existing tools—later chapters cover these scripts.

## 3.10 Running scripts as tools

As discussed in the previous section, scripts can be run in various ways. Running a script as a tool is a great way to integrate Python scripts into ArcGIS Pro workflows. In fact, many standard tools written by Esri are written in Python. For example, consider the Extract toolset within the Analysis toolbox. Notice that the Split By Attributes tool is a script tool, as shown in the figure.

![Split By Attributes tool, under Analysis Tools > Extract, has a scroll icon next to it.](OEBPS/image/ch03_fig052.jpg)

When you open the tool dialog box, it looks like a regular tool with several required parameters. Therefore, from the perspective of a regular ArcGIS Pro user, all geoprocessing tools look the same, including script tools.

![Split By Attributes tool dialog box.](OEBPS/image/ch03_fig053.jpg)

For most system tools in ArcGIS Pro, the underlying code cannot be viewed. However, for script tools, you can look under the hood by opening the script. To view the contents of a script, right-click the script tool, and click Edit. Editing shows that the tool calls a script named splitbyattribute.py. These scripts are typically located in C:\Program Files\ArcGIS\Pro\Resources\ArcToolBox\Scripts. Several dozen of the system tools that come with ArcGIS Pro are script tools, and their contents can be viewed in this manner.

The splitbyattribute.py script that is attached to the Split By Attributes tool is shown in the figure.

![The script file splitbyattribte.py shown in IDLE.](OEBPS/image/ch03_fig054.jpg)

Reading through this code can give you some ideas for writing your own code. The script is too lengthy to discuss in detail here. However, the basic idea is that you can create a script and add it as a tool to a toolbox so that it becomes a script tool that another user can use without having to work directly with the Python code.

Keep in mind that not all system tools are necessarily updated to reflect the latest possibilities in Python scripting. For example, the Batch Project script still uses the `arcgisscripting` module, the predecessor to the ArcPy package. Esri does not necessarily update all its code because the tool works fine using the older code. However, tools that are altered substantially from earlier versions are likely to be rewritten.

The script tools that are part of the system tools are read-only and cannot be edited. However, you can copy parts of the code, or you can copy the script file itself to a different location and make edits to the script.

## 3.11 Scheduling a Python script to run at prescribed times

Stand-alone scripts can be set to run at prescribed times. Scheduling can be useful for such things as carrying out routine data maintenance tasks. The steps for scheduling are as follows:

1.  In the search bar, type Task Scheduler. Click on the Task Scheduler entry in the search results.
2.  Double-click Add Scheduled Task (or Create Basic Task).
3.  Complete the options on the wizard.

Configure the times you want the script to run. When asked to click the program you want Windows to run, click the Browse button to choose the Python script.

Many Python scripts require arguments to run. These can be set as part of the scheduled task. On the last dialog box of the wizard, check the check box “Open the properties dialog for this task when I click Finish.”

On the dialog box that opens, the script to be run is shown under the Actions tab. For a script to run with arguments, the settings may need to be changed to a string that contains the Python executable file, the script, and the arguments to be passed to the script. Passing arguments is similar to how parameters are passed to a script from a script tool. If all information needed to run the script is hard-coded in the script itself, no arguments are needed.

Scheduling a Python script to run at prescribed times appears relatively simple, but potential obstacles exist. First, the computer must be turned on for a scheduled task to be executed. Second, scheduled tasks typically require administrative access, and login information must be provided when the task is set up. Finally, many Windows-based PCs are configured to be locked or to log off current users after a certain period of inactivity, which can interfere with running scheduled tasks. Before you can rely on scripts being run in this manner, it is worthwhile to test your computer configuration to ensure scheduled tasks are run properly.

## Points to remember

*   The geoprocessing framework in ArcGIS Pro provides a powerful yet flexible system for organizing and running tools.
*   ArcGIS Pro has many tools, organized in toolboxes and toolsets as part of the geoprocessing framework. The different types of tools include built-in tools, script tools, and model tools.
*   A tool is run by specifying tool parameters, including input and output datasets and other parameters that control how a tool is executed.
*   Environments also control how tools are executed and can be set at different levels. The most important environment setting is the current workspace.
*   You can create your own tools using models and scripts. Once you create your own tools, they work exactly like regular tools.
*   ModelBuilder provides a visual programming language for creating a sequence of geoprocessing tasks. Models are like a flowchart.
*   Python provides a text-based programming language for creating a sequence of geoprocessing and other tasks. Python code can be run in the Python window directly within ArcGIS Pro. Python scripts (.py files) typically consist of more complex code and can be executed in various ways: directly from within the operating system, using a Python editor such as IDLE, or from a script tool within ArcGIS Pro.
*   Both models and script tools work like tools within the ArcGIS Pro geoprocessing framework. Models can be converted to a script, but scripts cannot be converted to a model because their functionality is different.

## Key terms

*   <dfn class="calibre20">[batch mode](#PythonScr-3.xhtml_batch_mode)</dfn>
*   <dfn class="calibre20">[batch processing](#PythonScr-3.xhtml_batch_processing)</dfn>
*   <dfn class="calibre20">[built-in tool](#PythonScr-3.xhtml_built-in_tool)</dfn>
*   <dfn class="calibre20">[connector](#PythonScr-3.xhtml_connector)</dfn>
*   <dfn class="calibre20">[current workspace](#PythonScr-3.xhtml_current_workspace)</dfn>
*   <dfn class="calibre20">[custom tool](#PythonScr-3.xhtml_custom_tool)</dfn>
*   <dfn class="calibre20">[dynamic naming](#PythonScr-3.xhtml_dynamic_naming)</dfn>
*   <dfn class="calibre20">[element (of a model)](#PythonScr-3.xhtml_element)</dfn>
*   <dfn class="calibre20">[environment setting](#PythonScr-3.xhtml_environment_setting)</dfn>
*   <dfn class="calibre20">[geoprocessing](#PythonScr-3.xhtml_geoprocessing)</dfn>
*   <dfn class="calibre20">[geoprocessing framework](#PythonScr-3.xhtml_geoprocessing_framework)</dfn>
*   <dfn class="calibre20">[geoprocessing tool](#PythonScr-3.xhtml_geoprocessing_tool)</dfn>
*   <dfn class="calibre20">[inline variable substitution](#PythonScr-3.xhtml_inline_variable_substitution)</dfn>
*   <dfn class="calibre20">[iteration](#PythonScr-3.xhtml_iteration)</dfn>
*   <dfn class="calibre20">[keyword (for tool parameters)](#PythonScr-3.xhtml_keyword)</dfn>
*   <dfn class="calibre20">[model](#PythonScr-3.xhtml_model)</dfn>
*   <dfn class="calibre20">[ModelBuilder](#PythonScr-3.xhtml_ModelBuilder)</dfn>
*   <dfn class="calibre20">[model process](#PythonScr-3.xhtml_model_process)</dfn>
*   <dfn class="calibre20">[model tool](#PythonScr-3.xhtml_model_tool)</dfn>
*   <dfn class="calibre20">[scratch workspace](#PythonScr-3.xhtml_scratch_workspace)</dfn>
*   <dfn class="calibre20">[script](#PythonScr-3.xhtml_script)</dfn>
*   <dfn class="calibre20">[script tool](#PythonScr-3.xhtml_script_tool)</dfn>
*   <dfn class="calibre20">[system tool](#PythonScr-3.xhtml_system_tool)</dfn>
*   <dfn class="calibre20">[toolbox](#PythonScr-3.xhtml_toolbox)</dfn>
*   <dfn class="calibre20">[tool dialog box](#PythonScr-3.xhtml_tool_dialog_box)</dfn>
*   <dfn class="calibre20">[tool parameter](#PythonScr-3.xhtml_tool_parameter)</dfn>
*   <dfn class="calibre20">[toolset](#PythonScr-3.xhtml_toolset)</dfn>
*   <dfn class="calibre20">[variable](#PythonScr-3.xhtml_variable)</dfn>
*   <dfn class="calibre20">[workspace](#PythonScr-3.xhtml_workspace)</dfn>

## Review questions

*   Describe some of the general elements of the geoprocessing framework in ArcGIS Pro.
*   What are the three types of tools in ArcGIS Pro?
*   Explain the difference between system tools and custom tools.
*   Provide examples of commonly used environments and how they impact running geoprocessing tools.
*   What are the strengths and limitations of batch processing in ArcGIS Pro?
*   Explain the use of dynamic naming in batch processing.
*   What are some of the similarities and differences between model tools and script tools in ArcGIS Pro?
*   Why would you consider developing a script to automate a specific workflow instead of a model?
*   What are the typical ways to run Python code in the context of automating workflows in ArcGIS Pro?

# Chapter 4

## 4.1 Introduction

This chapter covers the fundamentals of the Python language, including the use of data types and data structures, variables, keywords, statements and expressions, methods, functions, and modules. These elements make up the basic syntax for writing code in Python. The second part of the chapter deals with controlling workflow, including the use of conditional statements, branching, and looping. These structures are an important element of geoprocessing scripts for ArcGIS Pro and are fundamental to batch operations. The third part of the chapter is dedicated to best practices in writing scripts, including naming conventions, code organization, and providing comments.

## 4.2 Locating Python documentation and resources

Before getting into Python syntax, it is useful to review where to look for Python documentation. If you installed Python as part of a typical ArcGIS Pro installation, you can find links to the Python manuals from within IDLE. Start IDLE, and from the upper menu, click Help > Python Docs. The Python manuals include the complete documentation for the version of Python that is installed on your computer.

The same Python documentation can also be found online at [http://docs.python.org](http://docs.python.org). You will find multiple versions of the documentation for the various Python versions, including 2.7, 3.6, 3.7, 3.8, and so on. The versions available will change over time as updates are released. You can also download the complete documentation in PDF, HTML, and text formats.

The Python documentation is extensive. The PDF version of the Python Library Reference, for example, is more than 2,000 pages. This can be intimidating if you are just getting started in Python. The documentation, however, is not meant to be read cover to cover. Instead, the documentation is typically used to selectively look up the syntax for specific tasks. This chapter introduces you to the fundamentals of Python, which will give you the basic terminology needed to use the documentation more effectively.

The Python website at [https://www.python.org](https://www.python.org) also contains many additional resources for learning Python, including a “Beginner’s Guide to Python” at [https://wiki.python.org/moin/BeginnersGuide](https://wiki.python.org/moin/BeginnersGuide) and a set of introductory tutorials at [https://wiki.python.org/moin/BeginnersGuide/NonProgrammers](https://wiki.python.org/moin/BeginnersGuide/NonProgrammers). You will quickly realize that there is a wealth of resources on Python, created by a large and active user community.

## 4.3 Working with data types and structures

Python uses several data types, including strings, numbers, Booleans, lists, tuples, dictionaries, and more. The <dfn id="PythonScr-4.xhtml_data_type" class="calibre20">data type</dfn> of an object determines what type of values it can have and what operations can be performed on the object. <dfn id="PythonScr-4.xhtml_string" class="calibre20">String</dfn> values consist of characters, which can include letters, numbers, or other types of characters. There are two numeric data types: <dfn id="PythonScr-4.xhtml_integer" class="calibre20">integers</dfn> (whole numbers) and <dfn id="PythonScr-4.xhtml_float" class="calibre20">floats</dfn>, or floating-point numbers (fractions). <dfn id="PythonScr-4.xhtml_Boolean" class="calibre20">Booleans</dfn> can contain only the values `True` or `False`. Lists, tuples, and dictionaries are more complex data types that consist of a collection of data elements.

Some data types can contain more than a single value, and these are referred to as <dfn id="PythonScr-4.xhtml_data_structure" class="calibre20">data structures</dfn>. A data structure is a collection of elements that are structured in some meaningful way—for example, elements that are numbered sequentially. The most basic data structure in Python is the <dfn id="PythonScr-4.xhtml_sequence" class="calibre20">sequence</dfn>, in which each element is assigned a number, or <dfn id="PythonScr-4.xhtml_index" class="calibre20">index</dfn>. Strings, lists, and tuples are examples of sequences. Because sequences share the same inherent data structure, you can do certain things with any type of sequence; examples of working with sequences appear later in this chapter.

Strings, numbers, and tuples are <dfn id="PythonScr-4.xhtml_immutable" class="calibre20">immutable</dfn>, which means you can’t modify them but only replace them with new values. Lists and dictionaries are <dfn id="PythonScr-4.xhtml_mutable" class="calibre20">mutable</dfn>, which means the data elements can be modified. The following sections illustrate these concepts.

## 4.4 Working with numbers

Numbers can be integers or floats. Integers are whole numbers—that is, numbers that have no fractional part, meaning no decimals—for example, 1 and −34\. Floats, or floating-point numbers, are numbers that have a decimal point—for example, 1.0 and −34.8307\. Although both integers and floats are numeric data types, they act differently depending on Python syntax, so the distinction is important.

Consider a simple example:

```
>>> 3 − 8
−5
```

The result is the value of −5\. Simple enough. In Python terminology, the numbers 3 and 8 are called <dfn id="PythonScr-4.xhtml_operand" class="calibre20">operands</dfn>, and the minus sign is an <dfn id="PythonScr-4.xhtml_operator" class="calibre20">operator</dfn>. Of the many types of operators, this section focuses on arithmetic operators.

Another basic example of an arithmetic operator:

```
>>> 5 + 12
17
```

Next, consider the use of division in Python:

```
>>> 7 / 2
3.5
```

The code results in 3.5\. Even though the numerator and denominator are integers, the result is reported as a float to capture the fractional part. This is referred to as <dfn id="PythonScr-4.xhtml_true_division" class="calibre20">true division</dfn>, or floating-point division.

Another type of division that results in an integer is called <dfn id="PythonScr-4.xhtml_floor_division" class="calibre20">floor division</dfn> and uses the `//` symbol. You simply type the symbol for division (`/`) twice. Consider the example:

```
>>> 7 // 2
3
```

The result is 3\. The result from the division is truncated (not rounded) to zero decimal places. Floor division can be a bit tricky when working with negative numbers. In this case, the round operator rounds “up” to the nearest integer, but mathematically speaking, it is rounding down because the result is negative. Consider the example:

```
>>> −7 // 2
−4
```

The result of −4 may appear counterintuitive at first, so be careful with floor division. Also note that floor division does not always return a result of type integer, even though the value is a whole integer. When either the numerator or denominator is a float, the actual return value will also be a float, but it will still round to the nearest integer.

```
>>> −7.0 // 2
−4.0
```

How about the next calculation?

```
>>> 17 % 4
1
```

The % operator here stands for <dfn id="PythonScr-4.xhtml_modulus" class="calibre20">modulus</dfn>, or the remainder after the division. So, 17 % 4 evaluates the remainder of 17 divided by 4, which results in 1.

What if the calculation includes a float?

```
>>> 17.0 % 4
1.0
```

The result is a float, which is consistent with the earlier examples for division.

Next, consider multiplication in Python:

```
>>> 3 * 8
24
```

And what if a float is used?

```
>>> 3.0 * 8
24.0
```

No surprise here.

Finally, for <dfn id="PythonScr-4.xhtml_exponent" class="calibre20">exponents</dfn>, the exponent operator uses the `**` symbol. You simply type the symbol for multiplication (*) twice. Consider the following example:

```
>>> 8 ** 3
512
```

And again, the use of a float will influence the result:

```
>>> 8.0 ** 3
512.0
```

The basic arithmetic operators for integers and floats are summarized in table 4.1.

Table 4.1\. Common operators for integers and floats in Python

| Operator | Description | Integer | Floating point |
| --- | --- | --- | --- |
| Example | Result | Example | Result |
| --- | --- | --- | --- |
| − | Subtraction | 9 – 2 | 7 | 9 – 2.0 | 7.0 |
| + | Addition | 9 + 2 | 11 | 9 + 2.0 | 11.0 |
| / | Division | 9 / 2 | 4.5 | 9 / 2.0 | 4.5 |
| // | Floor division | 9 // 2 | 4 | 9 // 2.0 | 4.0 |
| % | Modulus | 9 % 2 | 1 | 9 % 2.0 | 1.0 |
| * | Multiplication | 9 * 2 | 18 | 9 * 2.0 | 18.0 |
| ** | Exponent | 9 ** 2 | 81 | 9 ** 2.0 | 81.0 |

The following sections explore the use of additional operators.

## 4.5 Working with variables and naming

Python scripts use variables to store information. A <dfn id="PythonScr-4.xhtml_variable" class="calibre20">variable</dfn> is basically a name that represents or refers to a <dfn id="PythonScr-4.xhtml_value" class="calibre20">value</dfn>. You can also consider it a container that stores a value. For example, you may want to use a variable x to represent the number 17\. Here is how you do it in Python:

```
>>> x = 17
```

In this <dfn id="PythonScr-4.xhtml_assignment" class="calibre20">assignment</dfn> statement, you assign the value of 17 to variable x. Once you assign a value to a variable, you can use the variable in an expression. For example:

```
>>> x = 17
>>> x * 2
34
```

Note that you must assign a value to a variable before you can use it. The line of code `x * 2` requires that it be preceded by the line of code `x = 17`, which assigns the value of 17 to x.

What if you use a variable before it is assigned a value? You will get an error. Consider the following example where the variable y is not used in earlier parts of your code:

```
>>> y * 2
```

This code will result in an error message, which will include the following:

```
NameError: name 'y' is not defined
```

Always make sure your variables are assigned a value before you use them in an expression with an operator.

A brief note about other programming languages is in order. If you are familiar with languages such as C++ or Java, you will have learned to first declare a variable and define its type (e.g., string, numeric, and others) before you can assign it a value. Python does not require you to declare it, and you can directly assign it a value. If you have not used other programming languages, the use of variables in Python is intuitive. It is also efficient and results in fewer lines of code.

How does Python know what type your variable is? The type is implicit in the value you assign it. For instance, `x = 17` means that x is an integer, whereas `x = 17.629` means that x is a float, and `x = "GIS"` means that x is a string. This type of assignment is known as <dfn id="PythonScr-4.xhtml_dynamic_assignment" class="calibre20">dynamic assignment</dfn>, sometimes referred to as dynamic typing.

You can change the type of a variable by assigning it a new value. For example:

```
>>> a = 0.123
>>> 2 * a
0.246
>>> a = 123
>>> 2 * a
246
```

Initially, the variable a is assigned the value of 0.123 and is therefore a float. Later in the code, the same variable is assigned the value of 123 and becomes an integer instead. This example illustrates the consequences of dynamic assignment in Python.

Multiple variables can be assigned on the same line, which keeps your scripts compact. For example:

```
>>> x, y, z = 1, 2, 3
```

is the same as:

```
>>> x = 1
>>> y = 2
>>> z = 3
```

Sometimes you must use a variable in your script, but you may not know in advance what the value is going to be. Python has two ways in which you can create the variable without assigning it a value. The first option creates an empty string:

```
k = ""
```

Note that no space is used between the quotation marks, or quotes.

The second option creates a variable without a type:

```
p = None
```

Technically, the type of this variable is `NoneType` if you checked the data type using the `type()` function, but it simply means the variable has no value.

When you write your code, you get to decide on your own variable names. You have quite a bit of flexibility, but some basic rules for naming variables apply:

*   Variable names can consist of only letters, digits, and underscores (_). No spaces or other special characters are allowed.
*   Variable names cannot begin with a digit. Thus, var3 is a valid variable name, but 3var is not.
*   Python <dfn id="PythonScr-4.xhtml_keyword" class="calibre20">keywords</dfn> cannot be used as variable names. Keywords include statements such as `if` and `try`. Later in this chapter, you will see more keywords, as well as learn how to view all the keywords in Python.
*   Python functions should not be used as variable names. This includes functions such as `print()` and `type()`. Although using a function as a variable name does not produce an immediate error, it interferes with the proper use of the function if it is used in the same script.
*   Variable names are case sensitive. Thus, var3 and Var3 are two different variables.

In addition to the rules that make variables technically correct, here are some guidelines for creating good variable names:

*   Use descriptive names. Thinking ahead about what you call a variable will help you write code that is easy to follow. It can also help you remember what the variable means. For example, a variable called “count” is more meaningful than one simply called “c.”
*   Follow conventions. Most programming languages have certain traditions, and Python has an official Style Guide for Python Code (PEP 8). The suggested style for variable names is to use short, all-lowercase names with words separated by underscores as necessary for legibility. Avoid using an underscore as the first letter because this symbol has special meaning in Python. The complete style guide can be found at [https://www.python.org/dev/peps/pep-0008](https://www.python.org/dev/peps/pep-0008).
*   Keep it short. Although long variable names are technically OK, why call your variable something like number_of_cells_in_a_raster_dataset? Lengthy names increase the chance of typos and make your code harder to read.
*   Avoid confusion. Generally, avoid using the following in variable names: lowercase letter *l*, uppercase letter *I*, and uppercase letter *O*. The first two letters look similar to each other and the number 1, and the third one looks like the number 0.

Naming Python scripts follows these same basic rules and guidelines.

Following are some examples of good variable names:

*   counter
*   field5
*   my_file

The following are examples of variable names that will produce an error:

*   1var (starts with a number)
*   del (Python keyword)
*   name$ (contains a special character)
*   my name (contains a space)

Finally, the following are examples of variable names that will not produce an error but are not encouraged:

*   dataSize (uses uppercase letter)
*   FEATURECLASS (uses all caps)
*   gisprojectdatabasetablerelationship (too long and confusing)
*   o10LOil (confusing characters)

The first of these bad examples, dataSize, employs a style known as <dfn id="PythonScr-4.xhtml_camel_case" class="calibre20">camel case</dfn>, also written as camelCase. In this style, variable names consist of the combination of two or more words without spaces or underscores, where the first word is written in all lowercase and the rest of the words start with an uppercase letter. This style is popular, but the Style Guide for Python Code discourages its use. If you want to strictly follow the official style, camel case should not be used. However, camel case is the most typical style used for variable names in other programming languages, such as C++ and Java. Therefore, programmers who use multiple languages often also use this style in Python because it does not cause syntax issues.

Better alternatives that follow the style guide would be datasize, or data_size to improve legibility. This latter example is called <dfn id="PythonScr-4.xhtml_snake_case" class="calibre20">snake case</dfn>, also referred to as snake_case, in which words are separated with an underscore and no spaces.

Regardless of which style is used, the most important aspect for naming conventions is consistency. Therefore, if you employ a certain style, be consistent throughout your code. This applies not only to variables but to other code elements as well as script names themselves. Consistency makes it easier to recognize code elements.

## 4.6 Writing statements and expressions

Once you have variables to work with, you can start writing Python statements and expressions.

An <dfn id="PythonScr-4.xhtml_expression" class="calibre20">expression</dfn> is a value or the representation of a value. For example, `2 * 17` is an expression, representing the value of 34\. Simple expressions are built from <dfn id="PythonScr-4.xhtml_literal" class="calibre20">literal</dfn> values (such as 17) by using operators and functions. Section 4.10 covers functions. More complicated expressions can be created by combining simpler expressions. Expressions can also contain variables.

A <dfn id="PythonScr-4.xhtml_statement" class="calibre20">statement</dfn>, on the other hand, is an instruction that tells the computer to do something. This can consist of changing the value of variables through assignment, printing values to the screen, importing modules, and many other operations.

The difference between expressions and statements is a bit subtle but important. Consider the following example:

```
>>> 2 * 17
34
```

Here, `2 * 17` is an expression. It has a value (34), which is automatically printed to the screen of the interactive Python interpreter. Now consider the following:

```
>>> x = 2 * 17
```

Here, `x = 2 * 17` is a statement. The variable x is assigned a value, but the statement itself is not a value. A defining property of statements is that they do something. A statement itself is not a value, and hence, in the preceding example, the interactive Python interpreter does not print a value—you need to use the `print()` function for that:

```
>>> x = 2 * 17
>>> print(x)
34
```

Statements that assign values to variables are among the most important statements in any programming language. At first glance, assignment statements may appear to serve only as temporary containers for values, but the real power lies in the fact that you do not need to know what values they hold to manipulate them. As a result, you can write Python scripts that manipulate variables without knowing the values they may eventually hold. For example, you can write code to process a list of numbers and find the largest number in the list, but you don’t need to know the exact list of numbers when you write the code.

## 4.7 Using strings

Among the most important data types are strings. A set of characters surrounded by quotation marks is called a <dfn id="PythonScr-4.xhtml_string_literal" class="calibre20">string literal</dfn>, or simply a string. You already saw an example of it when you wrote the code `print("Hello World")` in chapter 2\. You can create a string variable by assigning a string literal to it. Consider the following example:

```
>>> name = "Paul"
```

The variable name has been assigned the value of Paul, and because the value is in quotation marks, the variable is a string. The quotation marks are required here. For example, the following code will produce an error:

```
>>> name = Paul
```

The error message will include the following:

```
NameError: name 'Paul' is not defined
```

Therefore, the quotation marks are required to create a string.

You can use single quotation marks (`' '`) or double quotation marks (`" "`). In Python, these two styles of quotation marks have the same purpose and are used interchangeably. Quotation marks are like bookends, telling the computer where the string begins and where it ends. Having two ways to indicate bookends provides flexibility. For example, if you use a pair of double quotation marks to surround your text, you can use as many single quotation marks inside the string as you want, and vice versa. For example:

```
>>> print("I said: 'Let's go!'")
```

Using single quotation marks around this string would be confusing. It would also generate a syntax error because the end of the string would not be read correctly.

```
>>> print('I said: "Let's go!"')
```

```
SyntaxError: invalid syntax
```

Even though the two types of quotation marks can be used interchangeably, they must be used in pairs. Either of the two quotation marks can be used as an opening quote, but only the same type of quotation mark can be used as a closing quote. For example:

```
>>> name = "Paul'
SyntaxError: EOL while scanning string literal
```

The result is a specific type of syntax error known as an End Of Line error, or EOL, because no closing quote could be found.

As a reminder, quotation marks in Python are always straight up, for both single (`'`) and double (`"`) quotes. When you type quotation marks in a Python editor, they are automatically formatted correctly. When you type quotation marks in a word processing application, they are often automatically formatted to curly or slanted quotation marks—for example, “new text.” These quotes are typographically correct when writing text, but copying these quotation marks to Python will produce errors:

```
x = “new text”
SyntaxError: invalid character in identifier
```

Strings are used frequently in geoprocessing scripts, especially when defining tool parameters. For example, paths or partial paths are used to define the inputs and outputs of a tool, and these paths are stored as strings. Therefore, string operators are important in working with datasets in different workspaces.

Consider a few things you can do with strings. For example, you can concatenate strings by simply “adding” them up:

```
>>> x = "G"
>>> y = "I"
>>> z = "S"
>>> print(x + y + z)
GIS
```

It may appear counterintuitive to use arithmetic operators on strings. However, when you consider that strings are simply sequences of characters, it makes sense to combine the existing sequences into a new one. And the easiest way to combine things is with the plus (`+`) operator.

When combining strings to form a new string, you may want to add spacing in between by using double quotation marks around a space (`" "`). For example:

```
>>> x = "Geographic"
>>> y = "Information"
>>> z = "Systems"
>>> print(x + " " + y + " " + z)
Geographic Information Systems
```

Strings can contain numeric characters. However, when trying to combine strings and numbers, numbers must first be converted to a string. Consider the following example:

```
>>> temp = 32
>>> print("The temperature is " + temp + " degrees")
```

The result is an error message because you cannot add a string and a number together:

```
TypeError: must be str, not int
```

You can use the `str()` function to convert the number to a string. The correct code is as follows:

```
>>> temp = 100
>>> print("The temperature is " + str(temp) + " degrees")
The temperature is 100 degrees
```

In this example, `str()` is an example of a function. Converting the value of the variable from one type to another is known as <dfn id="PythonScr-4.xhtml_casting" class="calibre20">casting</dfn>. The preceding example code is another example of string formatting using the `+` operator to concatenate strings. Section 4.13 covers alternative ways to format strings.

In Python, strings are, by default, <dfn id="PythonScr-4.xhtml_Unicode" class="calibre20">Unicode</dfn> strings. In general, you can think of strings as “plain text.” Text is stored as particular characters, and different languages use different sets of characters. This diversity can cause problems across different computer platforms, and characters may not display correctly. You may have encountered this situation when trying to read web pages or emails in different languages. To overcome these problems, the Unicode system is designed to represent every character from every language. This contrasts with other types of strings—for example, ASCII (American Standard Code Information Interchange) is limited to 256 characters. When you think of all the languages of the world (e.g., Chinese, French, German, Russian, Thai, and so on), 256 different characters is clearly not enough.

ASCII and Unicode are both <dfn id="PythonScr-4.xhtml_encoding_system" class="calibre20">encoding systems</dfn>—standard schemes for representing real-world characters in bytes used by computers. ASCII uses only a single byte, which is where the 256 total characters comes from (i.e., 1 byte equals 8 bits, and 2 (for binary) raised to the power of 8 equals 256). The most widely used standard for Unicode is UTF-8 (8-bit Unicode Transformation Format). This standard uses 1 to 8 bytes. It is backward compatible with ASCII, but it provides support for all the major languages in the world. UTF-8 can contain approximately 1.1 million different character codes, although presently only about 10 percent are assigned to real-world characters. Most of the world’s web pages in use today use UTF-8.

Because Python uses Unicode strings, you can work with characters from many different languages. You can write specific characters in Unicode by using the `\u` escape sequence. For example, Unicode 0394 is used for the Greek capital-letter delta:

```
>>> "\u0394"
'Δ'
```

As another example, Unicode 00E7 is used for the Latin small letter *c* with cedilla:

```
>>> "\u00E7"
'ç'
```

Finally, Unicode 0B90 is used for the Tamil letter U:

```
>>> "\u0B89"
'உ'
```

You don’t need to remember any of these codes. The point is that characters from all major languages in the world are supported in Python. And because Python employs the widely used UTF-8 standard, numerous online utilities are available to look up the codes for any given character.

By default, strings in Python are Unicode strings. Other forms of encoding can be used in Python, but it must be specified in the comments at the start of the script.

## 4.8 Using lists

Another important data type in Python is lists. A <dfn id="PythonScr-4.xhtml_list" class="calibre20">list</dfn> consists of a sequence of items surrounded by brackets ([ ]), sometimes referred to as square brackets, and the items are separated by commas. The items themselves can consist of numbers, strings, or several other data types, including lists. All the items in a single list are typically the same data type, although it is not required. Lists are used frequently in geoprocessing scripts. For example, you may want to create a list of all the feature classes in a workspace and perform an operation on all the feature classes in the list.

One way to create a list is to type all the items. The following example creates a list of numbers:

```
>>> mylist = [1, 2, 4, 8, 16, 32, 64]
```

Notice that the items are separated by commas, followed by a space. The space is not required, but it makes the list easier to read.

List items are not limited to numbers but can also consist of strings:

```
>>> mywords = ["jpg", "bmp", "tif", "img"]
```

You can print the contents of the list using the `print()` function as follows:

```
>>> print(mywords)
["jpg", "bmp", "tif", "img"]
```

Notice that the items retain their original order when printed. A list is an ordered sequence of items. Section 4.15 discusses how to manipulate lists, including the order of the items.

Generally, the elements of a list are all the same type, like the examples given. However, the elements can be of varying types, as in the following example:

```
>>> newlist = [1, 2, 4, 8, "jpg", "bmp"]
```

Although this format is allowed, few scenarios would want you to use such a list.

## 4.9 Working with Python objects

Now that you have seen several different data types in Python (i.e., numbers, strings, and lists), it is important to revisit the concept of Python being an <dfn id="PythonScr-4.xhtml_object-oriented_programming" class="calibre20">object-oriented programming</dfn> language and everything in Python being an object. Each <dfn id="PythonScr-4.xhtml_object" class="calibre20">object</dfn> has the following: (1) a value; (2) an identity, which is a unique identifier; and (3) a type, which is the kind of values an object can hold.

Consider the following example:

```
>>> name = "Paul"
```

This statement creates an object (name), and this object has a value (Paul):

```
>>> name
'Paul'
```

The object also has a unique identifier, which varies depending on the specific computer being used. You can obtain this unique identifier using the `id()` function:

```
>>> id(name)
593835200
```

The unique identifier is provided by the computer to keep track of the object (and its value and properties), but it is not important to know the actual number being used.

Finally, the object has a type, which can be determined using the `type()` function:

```
>>> type(name)
<class 'str'>
```

Another important concept is that variables in Python are dynamic. Consider the following example:

```
>>> var1 = 100
>>> type(var1)
<class 'int'>
>>> var2 = 2.0
>>> type(var2)
<class 'float'>
```

The object type of the variables is determined by the nature of the value assigned to it. This feature is somewhat unique to Python, because in many other programming languages, variables must first be declared (and given a type), which remains fixed.

Object type conversion can be accomplished using casting. Consider the following example:

```
>>> var = 100
>>> type(var)
<class 'int'>
>>> 2 * var
200
```

The variable called `var` is an integer, and you can use it in calculations. Next, the variable is cast as a string:

```
>>> newvar = str(var)
>>> type(newvar)
<class 'str'>
>>> print(newvar)
100
>>> 2 * newvar
'100100'
```

Once the variable is cast as a string, the value is still 100, but now it is a string, not an integer. When you print the value, it still looks like a number. Once you perform an operation on it—for example, using an arithmetic operator—it becomes clear that the value is no longer a number. In this example, using the multiplication operator on the string results in the value being printed twice, as `'100100'` and not `200`.

Trying to cast a string such as `"Paul"` as a number, however, is not logical. For example:

```
>>> name = "Paul"
>>> newname = int(name)
```

The result is an error message:

```
ValueError: invalid literal for int() with base 10: 'Paul'
```

Casting a number as a string is commonly employed to allow for such tasks as printing messages. The reverse, casting a string as a number, is also widely used. A typical scenario is when a script reads values from a text file or other source that contains a combination of text and numbers. Once you have identified the numeric parts, you can use casting to ensure that the values are read as numbers instead of as strings. Casting an integer as a float, and vice versa, is also common.

## 4.10 Using functions

Python expressions and statements use variables and functions among other elements. Variables were discussed earlier in this chapter. A <dfn id="PythonScr-4.xhtml_function" class="calibre20">function</dfn> is like a little program that is used to carry out an action. You have already seen several functions, including `int()`, `print()`, `str()`, and `type()`. This section takes a closer look at what functions are and how to use them.

The general syntax of a function is

```
<function>(<parameters>)
```

In this syntax, `<function>` stands for the name of the function, followed by the <dfn id="PythonScr-4.xhtml_parameter" class="calibre20">parameters</dfn> of the function in parentheses. Function parameters are also called <dfn id="PythonScr-4.xhtml_argument" class="calibre20">arguments</dfn>. And these terms are often used interchangeably. The general syntax can therefore also be written as follows:

```
<function>(<arguments>)
```

Most functions require one or more parameters or arguments, which serve as the input for the function. Using a function is referred to as <dfn id="PythonScr-4.xhtml_call" class="calibre20">calling</dfn> the function. When you call a function, you supply it with parameters, and it returns a value. And because it returns a value, a function call is a type of expression.

Consider the `print()` function you are already familiar with.

```
>>> name = "Paul"
>>> print(name)
Paul
```

In this example, the parameter of the `print()` function is a variable, and this variable has a value. The `print()` function outputs the value to the interactive interpreter by printing it to the next line of code.

Using the print statement in Python 3 results in a syntax error:

```
>>> name = "Paul"
>>> print name
SyntaxError: Missing parentheses in call to 'print'
```

Python includes a set of core functions referred to as the <dfn id="PythonScr-4.xhtml_built-in_function" class="calibre20">built-in functions</dfn>, which you can use directly in any statement or expression. The `print()` , `str()`, and `type()` functions are part of these built-in functions. Another example of a built-in function is the power function `pow()`, as follows:

```
>>> pow(2,3)
8
```

The `pow()` function returns 2 to the power of 3, or the value of 8\. In this case, the parameters are 2 and 3, and the function returns a value of 8.

To see the available built-in functions, you can use the `dir()` function as follows:

```
>>> dir(__builtins__)
```

The `dir()` function returns all the properties and methods of the specified object. In this example, `builtins` is a module that contains all the built-in functions, and `dir(__builtins__)` returns a list of those functions. If you first import the module using `import builtins`, you can also use `dir(builtins)`.

You can also consult the Python documentation to see the available built-in functions. For Python 3.9, the complete list of built-in functions can be viewed here: [https://docs.python.org/3.9/library/functions.html](https://docs.python.org/3.9/library/functions.html).

Python includes several dozen built-in functions—too many to review here in detail, but several of them are used in upcoming examples. Once you identify a function you want to use, you may need to review the description of the function and the syntax. This description is stored in a documentation string, or <dfn id="PythonScr-4.xhtml_docstring" class="calibre20">docstring</dfn>. You can view the docstring by using the `__doc__` property. For example:

```
>>> print(pow.__doc__)
```

In this example, the `print()` function is not required in the interactive Python interpreter, but it provides slightly better formatting of the output.

A more intuitive alternative to printing the docstring is to use the built-in `help()` function, as follows:

```
>>> help(pow)
```

The `help()` function prints a description of the `pow()` function:

```
Help on built-in function pow in module builtins:
pow(x, y, z=None, /)
Equivalent to x**y (with two arguments) or x**y % z (with three arguments)
Some types, such as ints, are able to use a more efficient algorithm when invoked using the three-argument form.
```

The online Python documentation typically provides more detailed information, as shown in the figure.

![Explanation of the pow() function in the online Python documentation.](OEBPS/image/ch04_fig001.jpg)

The `pow()` function has three arguments, which are separated by commas. Two of these arguments are required (x and y), and the third (z) is optional, which is indicated by brackets. The description refers to (`**`), which is the basic operator in Python for exponentiation.

Several other common built-in functions are listed in table 4.2\. This list is not exhaustive, but it contains some of the more widely used functions.

Table 4.2\. Common built-in functions in Python

| Function | Description | Example | Returns |
| --- | --- | --- | --- |
| abs(x) | Returns the absolute value of a number | abs(-8) | 8 |
| float(x) | Converts a string or number to a float | float("8.0") | 10.0 |
| int(x) | Converts a string or number to an integer | int("8") | 8 |
| pow(x,y[,z]) | Returns x to the power of y | pow(4, 3) | 64 |
| round(x[,n]) | Rounds off the given float to n digits after the decimal | round(2.3648, 2) | 2.36 |
| str(x) | Returns a string representation of a given object | str(10) | "10" |

Python is not limited to built-in functions, and additional functions can be accessed using modules, as discussed in section 4.20\. You can also create your own functions.

## 4.11 Using methods

Methods are like functions. A <dfn id="PythonScr-4.xhtml_method" class="calibre20">method</dfn> is a function that is coupled to an object—for example, a number, string, or list. A method is used as follows:

```
<object>.<method>(<arguments>)
```

This syntax looks like calling a function, but now the object is put before the method with a period separating them. The use of this period is called <dfn id="PythonScr-4.xhtml_dot_notation" class="calibre20">dot notation</dfn>. Dot notation is widely used in object-oriented programming. It indicates that what comes after the dot belongs to what comes before the dot. In this case, the method belongs to the object. Later sections in this chapter illustrate other uses of dot notation.

Here is a simple example:

```
>>> topic = "Geographic Information Systems"
>>> topic.count("i")
2
```

In this example, the variable topic is assigned a string. Because the variable is defined as a string, Python automatically makes all methods associated with a string object available. In the second line of code, the `count()` method is called. The argument, in this case, is a substring (the letter *i*), and the result is a count of the number of times the substring occurs in the string object. The `count()` method is case sensitive, as is most of Python syntax, so the uppercase letter *I* is not counted.

Methods are not limited to strings—many of Python’s built-in data types have associated methods, and they are widely used when working with objects in Python scripts. The following sections include more examples of using methods.

## 4.12 Working with strings

Strings are a useful built-in data type and are frequently used in Python scripts. Many geoprocessing parameters are strings—for example, the name of a project in a workspace, the name of a feature class in a geodatabase, and the name of a field in a table. In many cases, these strings are somewhat complex. For example, the path of a feature class might look like C:\EsriPress\Python\Data\zipcodes.shp. It is therefore useful to review additional string methods to work with strings.

The `lower()` method returns a lowercase version of the string value:

```
>>> mytext = "GIS is cool"
>>> print(mytext.lower())
gis is cool
```

The `upper()` method returns an uppercase version of the string value:

```
>>> mytext = "GIS is cool"
>>> print(mytext.upper())
GIS IS COOL
```

The `title()` method returns a title-case version of the string value—that is, each word starts with an uppercase letter:

```
>>> mytext = "GIS is cool"
>>> print(mytext.title())
Gis Is Cool
```

Strings (and other Python sequences such as lists) have an <dfn id="PythonScr-4.xhtml_index_positioning_system" class="calibre20">index positioning system</dfn>, which uses a range of values enclosed in brackets. Each character in a string is assigned an index number. Python is a <dfn id="PythonScr-4.xhtml_zero-based_language" class="calibre20">zero-based language</dfn>, which means the first character in a sequence starts with index zero [0]. Spaces are counted like any other character. Consider the following string:

```
>>> mystring = "Geographic Information Systems"
```

The code to obtain the first character is as follows:

```
>>> mystring[0]
'G'
```

This approach can be used to obtain any character:

```
>>> mystring[23]
'S'
```

You can use negative index numbers to start counting from the end. The last item in the list is index −1\. This makes it possible to get the last item without knowing the exact count:

```
>>> mystring[-1]
's'
```

For any given string, you can therefore point to a specific character using two index numbers: a positive index based on forward indexing and a negative index based on reverse indexing.

![Forward indexing and reverse indexing of the term “Geography.”](OEBPS/image/ch04_fig002.jpg)

To illustrate this pattern for the example string in the figure:

```
>>> text = "Geography"
>>> text[5]
'a'
>>> text[-4]
'a'
```

Obtaining an individual character from a string (or, more generally, a single element from a sequence) is called <dfn id="PythonScr-4.xhtml_indexing" class="calibre20">indexing</dfn>.

Strings can be sliced into smaller strings. <dfn id="PythonScr-4.xhtml_slicing" class="calibre20">Slicing</dfn> uses two indices separated by a colon. The first index is the number of the first character you want to include. The second index is the number of the first character you do not want to include. For example, the following code creates a list containing the elements starting with index number 11, up to but not including the element with index number 22:

```
>>> mystring = "Geographic Information Systems"
>>> mystring[11:22]
'Information'
```

Initially, slicing can be confusing and a common source of errors. The key to understanding slicing is to recognize that the second index is the number of the first character not to include. Carefully consider the following example:

```
>>> text = "Geography"
>>> text[2:5]
"ogr"
```

The first index number 2 corresponds to the letter *o*—this is the first character to include. The second index number 5 corresponds to the letter *a*—this is the first character not to include. Therefore, the last character to include is the letter *r* at index number 4, and the letter *a* is not returned.

Leaving out one of the indices means you are not putting a limit on the range. For example, the following code returns a string consisting of the characters starting with index number 11, up to and including the highest index number or the last character:

```
>>> mystring = "Geographic Information Systems"
>>> mystring[11:]
'Information Systems'
```

On the other hand, the following code returns a string consisting of the characters starting with the lowest index number (which is zero), up to and including index number 9.

```
>>> mystring = "Geographic Information Systems"
>>> mystring[:10]
'Geographic'
```

This index positioning system is also used for other sequences, including lists; section 4.15 reviews the use of index numbers in more detail.

The `find()` method identifies a substring and returns the leftmost index number when the string is found. A value of −1 is returned when the string is not found.

```
>>> mystring = "Geographic Information Systems"
>>> mystring.find("Info")
11
```

The Python `find()` method is case sensitive, as is most of Python, as follows:

```
>>> mystring = "Geographic Information Systems"
>>> mystring.find("info")
−1
```

The returned value of −1 means that the substring was not found.

The `in` keyword is similar to the `find()` method but returns a Boolean value of `True` or `False`:

```
>>> mystring = "Geographic Information Systems"
>>> "Info" in mystring
True
```

The `join()` method is used to join elements of a list:

```
>>> list_gis = ["Geographic", "Information", "Systems"]
>>> string_gis = " "
>>> string_gis.join(list_gis)
'Geographic Information Systems'
```

Here, the elements in the list are joined into a single string. The string object (`string_gis`) has a method called `join()`. The value of the string object, in this case, is a space (`" "`), and the argument of the `join()` method is the list of elements to be joined into a single string.

The opposite of the `join()` method is the `split()` method. The argument of the `split()` method is the separator to split the input string into a list of elements. The following example also uses a space, but it can be any character.

```
>>> pythonstring = "Geoprocessing using Python scripts"
>>> pythonlist = pythonstring.split(" ")
>>> pythonlist
['Geoprocessing', 'using', 'Python', 'scripts']
```

Another commonly used method to manipulate path and file names is the `strip()` method. The generic `strip()` method allows you to remove any combination of characters in any order from the ends of an existing string. For example:

```
>>> mytext = "Commenting scripts is good"
>>> mytext.strip("Cdo")
'mmenting scripts is g'
```

Notice that the `strip()` method is not specific: It removes any characters from the start or end of the string, irrespective of the order in which the characters are listed in the argument, and irrespective of whether all the characters are included on either end of the string.

The `lstrip()` and `rstrip()` methods provide a bit more control by limiting stripping to either the left side or right side of the string, respectively. For example:

```
>>> mytext = "Commenting scripts is good"
>>> mytext.rstrip("Cdo")
'Commenting scripts is g'
```

Notice that, in this case, the leading “Co” is not removed because the `rstrip()` method removes only trailing characters.

Calling one of the strip methods without any arguments removes leading or trailing spaces, also referred to as <dfn id="PythonScr-4.xhtml_whitespace" class="calibre20">whitespace</dfn> in coding. This method is useful for cleaning up strings that may have been formatted in another program. Consider the following example:

```
>>> white = " this is my text "
>>> white.strip()
'this is my text'
```

Instead of `strip(),` you can also use `strip(" ")`.

The `replace()` method is much more specific and replaces all occurrences of a specific substring with another substring. This works like a find-and-replace operation in a text editor. For example:

```
>>> mygis = "Geographic Information Systems"
>>> mygis.replace("Systems", "Science")
'Geographic Information Science'
```

The `replace()` method can also be used to remove the file extensions from file names by replacing a substring with an empty string (`" "`). This approach is more specific than the `strip()` method because it removes a specific substring wherever it occurs and then replaces it. For example:

```
>>> myfile = "streams.shp"
>>> myfile.replace(".shp", "")
'streams'
```

The `replace()` method is more robust than stripping methods. Consider the same example code using the `rstrip()` method instead:

```
>>> myfile = "streams.shp"
>>> myfile.rstrip(".shp")
'stream'
```

The `rstrip()` method removes not only the file extension, but also another character from the file name—the final letter *s* from “streams.” It removes any characters from the end of the string, regardless of the order in which the characters are listed in the argument. This removal is clearly not desired, and therefore stripping methods are not recommended to manipulate file extensions.

## 4.13 Printing and string formatting

Printing is widely used in scripts to check the values of variables and confirm that a step is completed. Printing is also necessary to solicit inputs from a user and provide results to a user in the form of messages. The `print()` function prints the values of variables as messages to the interactive interpreter, and those values often include strings. As shown in earlier examples, this sometimes requires the casting of variables, as follows:

```
>>> temp = 100
>>> print("The temperature is " + str(temp) + " degrees")
The temperature is 100 degrees
```

However, this type of string concatenation can become a bit cumbersome. A better alternative is to employ <dfn id="PythonScr-4.xhtml_string_formatting" class="calibre20">string formatting</dfn>, which provides a more flexible and robust approach to the use of strings, including for printing purposes. String formatting can be applied in several ways.

One of the most widely used techniques is the use of the `format()` method. Its most basic usage is to insert a value into a string using a placeholder or replacement field. Consider the earlier example rewritten to use the `format()` method:

```
>>> temp = 100
>>> print("The temperature is {0} degrees".format(temp))
The temperature is 100 degrees
```

In this example, `{0}` is a <dfn id="PythonScr-4.xhtml_replacement_field" class="calibre20">replacement field</dfn> consisting of an index number surrounded by braces { }. Anything that is not contained in the braces is considered literal text. The value inside the replacement field is replaced by the argument of the `format()` method—in this case, the value of the variable temp.

The index number is not required, and the following code produces the same result:

```
>>> print("The temperature is {} degrees".format(temp))
```

This approach to string formatting is not limited to single replacement fields, as follows:

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print("{0}'s password is {1}".format(username, password))
Paul's password is surf$&9*
```

Again, the index numbers are not required, and the following is also correct:

```
>>> print("{}'s password is {}".format(username, password))
```

By default, the arguments of the `format()` method are expected to be in the same order as the replacement fields. The index numbers are therefore optional. However, the index numbers make it possible to use the arguments out of order. Consider the following example where the arguments are used out of order by adjusting the index numbers:

```
>>> print("{1}'s password is {0}".format(password, username))
Paul's password is surf$&9*
```

The `format()` method is widely used to organize print messages in a consistent manner. An alternative technique is to use the % operator as a placeholder, sometimes referred to as “old-style” string formatting. Using this approach, the earlier example is as follows:

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print("%s's password is %s" %(username, password))
Paul's password is surf$&9*
```

In this example, the use of `%s` indicates that the placeholder is intended for a string. Other options include `%i` for integer and `%d` for decimal.

Although the difference between the two approaches to string formatting seems subtle, the use of the `format()` method is preferred. For example, the use of indices makes it possible to rearrange the display order of the arguments.

In addition to the `format()` method and the % operator, a newer approach to format strings is called <dfn id="PythonScr-4.xhtml_f-string" class="calibre20">f-strings</dfn>. F-strings are also called formatted string literals. They are string literals prefixed with the letter *f* and contain expressions in braces. These expressions are replaced with their values at runtime.

Consider the earlier example but now using f-strings, as follows:

```
>>> temp = 100
>>> print(f"The temperature is {temp} degrees")
The temperature is 100 degrees
```

This example shows how f-strings are similar to the use of `str.format()`but shorter.

F-strings also work for multiple values:

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print(f"{username}'s password is {password}")
```

Although the other ways of formatting strings can still be used, f-strings are concise, readable, and convenient. They are also fast and less prone to error. As a result, f-strings are strongly recommended.

## 4.14 Using Boolean logic

Python also works with <dfn id="PythonScr-4.xhtml_Boolean_logic" class="calibre20">Boolean logic</dfn>, which is built around the truth value of expressions and objects. Many expressions are evaluated in a Boolean context, which allows you to evaluate conditions (i.e., whether they are true or false) and decide how to proceed depending on the result of those conditions. Boolean logic is implemented in Python in various ways, including a Boolean data type, Boolean variables, Boolean expressions, and Boolean operators. This section reviews these concepts with examples.

Python provides a Boolean data type, which can have only one of two values, `True` or `False`. For example, you can check to see whether a variable has a certain value or not, and the result can be only `True` or `False`. The following code assigns a number to a variable, and then checks to see whether this number is smaller than another number:

```
>>> x = 7
>>> x < 10
True
```

Or you can check to see if the number is equal to another number:

```
>>> x = 3
>>> x == 8
False
```

A single equal-sign (`=`) is used for an assignment statement, whereas a double equal-sign (`==`) is used to check whether two objects have the same value.

These expressions are referred to as <dfn id="PythonScr-4.xhtml_Boolean_expression" class="calibre20">Boolean expressions</dfn>, which are expressions that evaluate to `True` or `False`. These expressions can use logical or Boolean operators. Logical operators include equal to (`==`), not equal to (`!=`), less than (`<`), greater than (`>`), and several others. The result can be assigned to a variable:

```
>>> x = 7
>>> t = x < 10
>>> t
True
```

The data type of this variable is Boolean:

```
>>> type(t)
<class 'bool'>
```

The Boolean values `True` and `False` are case sensitive, and `true` or `TRUE` will produce an error. For example:

```
>>> a = True
```

creates a Boolean, whereas

```
>>> a = true
```

produces an error:

```
NameError: name 'true' is not defined
```

Boolean expressions can also use <dfn id="PythonScr-4.xhtml_Boolean_operator" class="calibre20">Boolean operators</dfn> using the Python keywords `and`, `or`, and `not`. Consider a Boolean variable that is set to `True`:

```
>>> a = True
```

The `not` operator logically reverses this:

```
>>> not a
False
```

The `and` and `or` operators are used to compare two Booleans. The `or` operator results in `True` if either Boolean is `True`:

```
>>> a = True
>>> b = False
>>> a or b
True
```

The `and` operator results in `True` only if both Booleans are `True`:

```
>>> a and b
False
```

Boolean operators are case sensitive. For example, the use of `And` or `AND` will produce an error.

```
>>> a AND b
SyntaxError: invalid syntax
```

Data types such as strings or numbers may not appear to be true or false, but what if the string is empty or the number is zero? You can check the truthfulness of a value by using the `bool()` function, which determines whether the object is true or false. Consider the following example:

```
>>> text = "Something"
>>> bool(text)
True
```

When a string contains at least one character, the string evaluates to `True`. And when the string is empty?

```
>>> notext = ""
>>> bool(notext)
False
```

An empty string evaluates to `False`.

The results are similar for numeric values:

```
>>> number = 123
>>> bool(number)
True
>>> zero = 0
>>> bool(zero)
False
```

The number zero (0 or 0.0) evaluates to `False`, whereas any other number evaluates to `True`.

Two other Python keywords are worthy of mention here: `is` and `None`. First, the `is` keyword evaluates whether two variables refer to the same object.

```
>>> var1 = [1, 2, 3]
>>> var2 = var1
>>> var1 is var2
True
```

An expression using the `is` keyword returns a Boolean. The expression determines whether the two variables refer to the same object, not whether they have the same value. For example, the following code compares two variables with the same value, but they are different objects.

```
>>> var1 = [1, 2, 3]
>>> var2 = [1, 2, 3]
>>> var1 is var2
False
```

These examples illustrate the difference between the `is` keyword and the equal to (`==`) operator, which compares the values of the variables, not the objects themselves.

```
>>> var1 = [1, 2, 3]
>>> var2 = [1, 2, 3]
>>> var1 == var2
True
```

The `None` keyword in Python is used to define a null value or no value at all. `None` is a data type of its own—i.e., `NoneType`:

```
>>> x = None
>>> type(x)
<class 'NoneType'>
```

The data type `None` evaluates to False:

```
>>> bool(x)
False
```

The `None` data type is sometimes used to check whether user inputs have a valid value or not. This is different from the number zero or an empty string.

```
>>> empty = ""
>>> empty == None
False
```

Boolean logic, including the keywords in this section, are widely used in scripts to evaluate conditions and determine the appropriate course of action based on those conditions.

## 4.15 Working with lists

Lists are a versatile Python data type and can be manipulated in many ways. In an earlier section, you saw how items in a list were joined to form a single string and how a single string was split into items in a list. In this section, you will see a few more ways to manipulate lists.

Consider the following list:

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
```

The number of items in a list can be determined using Python’s built-in `len()` function, as follows:

```
>>> print(len(cities))
5
```

Lists can be sorted using the `sort()` method. The default sorting is alphanumerical, but it can be reversed by using the `reverse()` argument of the `sort()` method, as follows:

```
>>> cities.sort(reverse=True)
>>> print(cities)
['Eugene', 'Denver', 'Cleveland', 'Baltimore', 'Austin']
>>> cities.sort()
>>> print(cities)
['Austin', 'Baltimore', 'Cleveland', 'Denver', 'Eugene']
```

Notice how methods such as s`ort()` modify the list but don’t return anything. That is why the print messages are added so you can see what happened to the list. When using an interactive interpreter, you could simply use `cities` instead of `print(cities)`, and the result would be the same. When testing your code in a stand-alone script, however, `print(cities)` makes the message appear in the interactive window, whereas just using `cities` would not do anything. It is therefore recommended to use print messages for testing purposes.

Lists in Python are sequences, just like strings. Therefore, just like strings, Python lists are indexed, starting with the index zero [0]. These index numbers can obtain specific items in the list or slice the list into smaller lists. The code to obtain the second item from the preceding list is as follows:

```
>>> cities[1]
'Baltimore'
```

You can use negative index numbers to start counting from the end. The last item in the list is index −1\. The use of a negative index number makes it possible to get the last item without knowing the exact count:

```
>>> cities[−1]
'Eugene'
```

The following code obtains the second-to-last item:

```
>>> cities[−2]
'Denver'
```

The use of indices does not modify the original list but simply obtains the item from the list as a value.

Lists can be sliced into smaller lists. Again, it works just like the slicing of strings. Slicing uses two indices separated by a colon. The first index is the number of the first element you want to include. The second index is the number of the first element you do not want to include. For example, the following code creates a list containing the elements starting with index number 2, up to but not including the element with index number 4:

```
>>> cities[2:4]
['Cleveland', 'Denver']
```

Leaving out one of the indices means you are not putting a limit on the range. For example, the following code creates a new list consisting of the items starting with index number 2, up to and including the highest index number:

```
>>> cities[2:]
['Cleveland', 'Denver', 'Eugene']
```

The following code obtains the items up to but not including the index number 2:

```
>>> cities[:2]
['Austin', 'Baltimore']
```

Using a single index number—for example, `cities[1]`—returns the value of a single item—in this case, a string. By contrast, slicing returns a new list, even if it contains only a single item. Consider the differences. Here is the code to obtain the second item from the list as a string:

```
>>> cities[1]
'Baltimore'
```

And here is the code to obtain the second item from the list as a new list:

```
>>> cities[1:2]
['Baltimore']
```

This distinction is important because strings and lists are different types of objects, and you can do different things with each type. What if you have a list with only a single element, and you want to obtain the value of that element—i.e., not as a list? Use the index zero [0].

```
>>> mylist = ["Peter"]
>>> mylist[0]
'Peter'
```

Another important list operation determines membership using the `in` keyword. It checks whether something is true and returns a value of `True` or `False`. Consider the following example:

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> "Baltimore" in cities
True
>>> "Seattle" in cities
False
```

Elements can be deleted using the `del` statement. For example, the following code deletes a specific element from a list based on the index number:

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> del cities[2]
>>> cities
['Austin', 'Baltimore', 'Denver', 'Eugene']
```

In addition to using index numbers, you can manipulate lists using methods. You have already seen the `sort()` method. Other commonly used list methods include `append()`, `count()`, `extend()`, `index()`, `insert()`, `pop()`, and `remove()`. A brief discussion of some of these list methods follows.

The `append()` method appends an element to the end of the list:

```
>>> cities = ["Austin", "Baltimore"]
>>> cities.append("Cleveland")
>>> cities
['Austin', 'Baltimore', 'Cleveland']
```

The `count()` method determines the number of times an element occurs in a list:

```
>>> yesno = ["True", "True", "False", "True", "False"]
>>> yesno.count("True")
3
```

The `extend()` method allows you to append several values at once:

```
>>> list1 = [1, 2, 3, 4]
>>> list2 = [11, 12, 13, 14]
>>> list1.extend(list2)
>>> list1
[1, 2, 3, 4, 11, 12, 13, 14]
```

The `index()` method finds the index of the first occurrence of a value:

```
>>> mylist = ["The", "quick", "fox", "jumps", "over", "the", "lazy", "dog"]
>>> mylist.index("the")
5
```

Recall that Python is case sensitive, which is why the result is index number 5, not zero (0).

The `insert()` method makes it possible to insert an element into a list at a specified location, as follows:

```
>>> cities = ["Austin", "Cleveland", "Denver", "Eugene"]
>>> cities.insert(1, "Baltimore")
>>> cities
['Austin', 'Baltimore', 'Cleveland', 'Denver', 'Eugene']
```

The `pop()` method removes an element from a list at a specified location and returns the value of this element, as follows:

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> cities.pop(3)
'Denver'
>>> cities
['Austin', 'Baltimore', 'Cleveland', 'Eugene']
```

The `pop()` method accomplished the same thing as the `del` statement. The only difference is that the `pop()` method returns the value of the element being removed, whereas the `del` statement does not.

The `remove()` method removes the first occurrence of a value, as follows:

```
>>> numbers = [1, 0, 1, 0, 1, 0, 1, 0, 1, 0]
>>> numbers.remove(0)
>>> numbers
[1, 1, 0, 1, 0, 1, 0, 1, 0]
```

You do not need to memorize all these methods. Code autocompletion prompts will help you by listing all the applicable methods. For example, consider the following code example in the Python window. After you create a list called cities, the interactive Python interpreter recognizes it as a list when you start typing the next line of code. Therefore, after typing cities followed by a dot (`.`), you are prompted by a drop-down list of list methods, as shown in the following figure.

![Python window with a drop-down list of methods for the list called cities.](OEBPS/image/ch04_fig003.jpg)

<details id="11"><summary>Description</summary>

List includes `append()`, `clear()`, `copy()`, `count()`, `extend()`, `index()`, `insert()`, `pop()`, `remove()`, `reverse()`, and so on.</details> 

Once you have chosen a method, you are prompted with the syntax for the method, as shown in the figure.

![Python window with a prompt of the syntax for the remove() method.](OEBPS/image/ch04_fig004.jpg)

The earlier examples have shown how you can create the elements of a list by typing the values directly into your code. You can also create an empty list first, and then add elements to it, as follows:

```
>>> letters = [ ]
>>> letters.append("A")
```

This can be helpful if you are obtaining the elements from a function or other source, and you need a list to add them to.

Another way to create a list is to convert another object that contains the elements of interest. This other object must be an <dfn id="PythonScr-4.xhtml_iterable" class="calibre20">iterable</dfn>, or iterator object, which means you should be able to iterate over its contents. Sequences are an example of iterables, which include strings, lists, and tuples. The built-in `list()` function creates a list from the elements in an iterable.

Consider the following example:

```
>>> letter_string = ("GIS")
>>> letter_list = list(letter_string)
>>> print(letter_list)
['G', 'I', 'S']
```

The `list()` function creates a list that consists of every character in the string. This is similar to casting between string and integer using `str()` and `int()`. However, the use of the `list()` function is a bit different. For example, it does not work in reverse, and you cannot convert the list back to the original string using `str()`:

```
>>> str(letter_list)
"['G', 'I', 'S']"
```

Another limitation is that you cannot convert a number to a list. For example:

```
>>> numbers = 123
>>> list(numbers)
```

This produces an error:

```
TypeError: 'int' object is not iterable
```

Numbers are not iterable, and therefore they are not a valid argument of the `list()` function. To convert the numbers to a list, you must first convert the value to an iterable, such as a string, as follows:

```
>>> list(str(numbers))
['1', '2', '3']
```

To add the actual value as an element to a list (instead of the individual digits), you can start off with an empty list, and then add the number, as follows:

```
>>> number = 123
>>> number_list = []
>>> number_list.append(number)
>>> print(number_list)
[123]
```

The `list()` function can also be used on tuples and dictionaries; the next sections cover these elements in more detail. In the case of a dictionary, the `list()` function returns only the keys (unique objects) of a dictionary.

```
>>> ages = {"Adam": 23, "Beatrice": 25, "Calvin": 19}
>>> list(ages)
['Adam', 'Beatrice', 'Calvin']
```

In the case of a tuple, a sequence of immutable objects, each element of the tuple becomes an element in the list. For example:

```
>>> mytuple = (4, 5, 6)
>>> list(mytuple)
[4, 5, 6]
```

Another common use of the `list()` function is to create a list of values from an object created by a different function. For example, the built-in `range()` function creates a list of values. The following code creates an object that contains the values 1 through 5:

```
>>> r = range(1, 6)
```

The `range()` function returns a range object, not a list. The `list()` function creates a list from this range object, as follows:

```
>>> list(r)
[1, 2, 3, 4, 5]
```

Lists are a common data type when writing geoprocessing scripts. Chapter 6 provides additional examples of working with lists.

## 4.16 Working with tuples

Lists are common in Python, and you will often use lists when writing geoprocessing scripts, including lists of projects, maps, layers, feature classes, fields, and more. Lists are versatile since you can modify them in many ways, as discussed in the previous section. Sometimes, however, you may want to use a list without allowing its elements to be modified. That is where tuples come in. A <dfn id="PythonScr-4.xhtml_tuple" class="calibre20">tuple</dfn> (rhymes with “quintuple”) is a sequence of elements, just like a list, but a tuple is immutable, meaning that it cannot be changed. The syntax of a tuple is simple—separate a sequence of values with commas, and you have a tuple. For example, the following code returns a tuple with five elements:

```
>>> mytuple = 1, 2, 3, 4, 5
>>> mytuple
(1, 2, 3, 4, 5)
```

To create a tuple, it is not necessary to use parentheses, although they are often added for clarity. How to get a tuple with only one element? Add a comma, even though no element follows the comma:

```
>>> 6,
(6,)
```

Working with tuples is like working with lists. Elements in the tuple have an index, which can be used to obtain specific elements of the tuple. For example:

```
>>> x = ("a", "b", "c")
>>> x[0]
'a'
```

However, the sequence of elements cannot be modified. Therefore, list operations such as deleting, appending, removing, and others are not supported by tuples. The only methods that work on tuples are `count()` and `index()` because these methods do not modify the sequence of elements. Other operations, such as slicing, can be applied but return a different tuple. Running the following code slices a tuple and returns a different tuple:

```
>>> x = ("a", "b", "c", "d", "e", "f", "g")
>>> x[2:5]
('c', 'd', 'e')
```

Notice that the slicing operation returns another tuple, and the original tuple remains the same as before. You cannot modify the elements of a tuple, unlike the elements of a list.

If you cannot modify a tuple, why are tuples important? First, some built-in Python functions return tuples—in which case, you must deal with them. Second, tuples are often used in dictionaries, which are covered next. In addition, many geoprocessing tools in ArcGIS Pro use both lists and tuples as input parameters. Although lists and tuples cannot be used interchangeably, sometimes they are used for the same purpose.

The built-in `tuple()` function converts an iterable to a tuple. The following code shows how a list is converted to a tuple.

```
>>> mylist = [1, 2, 3]
>>> tuple(mylist)
(1, 2, 3)
```

The `tuple()` function also works on strings and dictionaries, but not on numbers, the same as the `list()` function.

## 4.17 Working with dictionaries

Lists and tuples are useful for grouping elements into a structure, and the elements can be referred to by their index number, starting with zero [0]. Working with index numbers works fine, but it has its limitations. Consider the example of the following list of cities:

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver"]
```

Suppose you want to have a database that contains the state for each city. You can do this by creating a list as follows:

```
>>> states = ["Texas", "Maryland", "Ohio", "Colorado"]
```

Because the index numbers correspond, you can access elements from one list by using the index number from the other list. For example, to get the state for Cleveland, use the following code:

```
>>> states[cities.index("Cleveland")]
'Ohio'
```

This process is useful but cumbersome. For example, some lists have many elements, making it tedious to read through the contents of each list. In addition, in the example of states and cities, some states will have more than one city. Also, making only a minor edit to one of the lists would disrupt the entire sequence. You can use tuples to ensure no changes are made to the sequence, but that also has its limitations. What you really need is a <dfn id="PythonScr-4.xhtml_lookup_table" class="calibre20">lookup table</dfn> that works as follows:

```
>>> statelookup["Cleveland"]
'Ohio'
```

A lookup table is commonly used to display information from one table based on a corresponding value in another table. A table join operation in ArcGIS Pro is an example of using a lookup table. In Python, one way to implement a lookup table is to use a <dfn id="PythonScr-4.xhtml_dictionary" class="calibre20">dictionary</dfn>. Dictionaries consist of pairs of <dfn id="PythonScr-4.xhtml_key" class="calibre20">keys</dfn> and their corresponding values. Pairs are also referred to as the <dfn id="PythonScr-4.xhtml_item" class="calibre20">items</dfn> of the dictionary. A dictionary item consists of a key, followed by a colon, and then the corresponding value. Items are separated by a comma. The dictionary itself is surrounded by braces.

The dictionary for the preceding example is as follows:

```
>>> statelookup = {"Austin": "Texas", "Baltimore": "Maryland", "Cleveland": "Ohio", "Denver": "Colorado"}
```

You can now use this dictionary to look up the state for each city:

```
>>> statelookup["Cleveland"]
'Ohio'
```

The order in which the items are created in the dictionary does not matter. The dictionary can be modified, and if the pairs of keys and their corresponding values are intact, the dictionary will continue to function. Keep in mind when creating the dictionary that the keys must be unique, but the values do not have to be. In the earlier example, the dictionary can have multiple cities in the same state, but the dictionary should not contain duplicate city names.

Dictionaries can be created and populated at the same time, as in the preceding example. You can also create an empty dictionary first using only braces, and then add items to it. Here is the code to create a new empty dictionary:

```
>>> zoning = {}
```

Items can be added using brackets and an assignment statement as follows:

```
>>> zoning["RES"] = "Residential"
```

You can continue to add items to the dictionary. The code is as follows:

```
>>> zoning["IND"] = "Industry"
>>> zoning["WAT"] = "Water"
>>> print(zoning)
```

```
{'IND': 'Industry', 'RES': 'Residential', 'WAT': 'Water'}
```

Items can be modified using the same syntax. Setting the value using a key that is already in use overwrites the existing value. The code is as follows:

```
>>> zoning["IND"] = "Industrial"
>>> print(zoning)
{'IND': 'Industrial', 'RES': 'Residential', 'WAT': 'Water'}
```

Items can be deleted using brackets and the `del` statement as follows:

```
>>> del zoning["WAT"]
>>> print(zoning)
{'IND': 'Industry', 'RES': 'Residential'}
```

There are several dictionary methods. The `keys()` method returns a <dfn id="PythonScr-4.xhtml_view_object" class="calibre20">view object</dfn> that displays a list of all the keys in the dictionary, as follows:

```
>>> zoning.keys()
dict_keys(['IND', 'RES'])
```

A dictionary view object is like a window on the keys and values. The `list()` function obtains a list of the keys inside the view object, as follows:

```
>>> list(zoning.keys())
['IND', 'RES']
```

The `values()` method returns a view object that displays a list of all the values in the dictionary. The `list()` function obtains a list of the values, as follows:

```
>>> list(zoning.values())
['Industrial', 'Residential']
```

The `items()` method returns a view object that displays a list of all the items in the dictionary—that is, all key-value pairs. The `list()` function obtains a list of the items, as follows:

```
>>> list(zoning.items())
[('IND', 'Industrial'), ('RES', 'Residential')]
```

Dictionaries and lists have several characteristics in common. Both are mutable, which means elements can be added or removed. Both can be nested, which means that a list can contain a list, a list can contain a dictionary, a dictionary can contain a list, and so on. Lists and dictionaries are different, however, in how elements are accessed. List elements are accessed by their position in the list, whereas dictionary elements are accessed by their key. In addition, lists are considered sequences, and the elements are sorted based on how the list was created. Dictionaries are not sequences, and the elements are not ordered in that way.

Later chapters provide several examples of the use of dictionaries when writing geoprocessing scripts.

## 4.18 Using sets

In addition to lists, tuples, and dictionaries, Python includes another data type to organize elements called a <dfn id="PythonScr-4.xhtml_set" class="calibre20">set</dfn>. A set is an unordered collection of elements without duplicates. This characteristic makes a set like a list, but there is no order to the elements, and the elements of a set are unique. Creating a set is like creating a list or a tuple, but the elements are enclosed with braces:

```
>>> number_set = {0, 1, 2, 4, 5}
```

When duplicates are entered, they are automatically removed.

```
>>> number_set = {1, 1, 1}
>>> number_set
{1}
```

Elements of a set must be immutable, which includes integers, floats, strings, and tuples.

A set can also be created by converting a list or a tuple using the `set()` function. For example:

```
>>> mylist = ["G", "I", "S"]
>>> myset = set(mylist)
>>> myset
{'I', 'S', 'G'}
```

This example illustrates that the order of the elements is not necessarily preserved because the elements of a set are not ordered.

You can also use a string as the argument of the `set()` function, but because a string is iterable, every unique character becomes an element of the set:

```
>>> mytext = "Mississippi"
>>> myset = set(mytext)
>>> myset
{'p', 's', 'i', 'M'}
```

It is possible to create an empty set, but empty braces ({ }) are interpreted as an empty dictionary. The only way to create an empty set is therefore to use the `set()` function:

```
>>> newset = set()
>>> type(newset)
<class 'set'>
```

Some of the operations you can perform on lists and tuples can also be applied to sets—for example, the `len()` function and the `in` operator:

```
>>> myset = set("tesselation")
>>> myset
{'t', 'l', 'i', 's', 'a', 'n', 'o', 'e'}
>>> len(myset)
8
>>> "s" in myset
True
```

One of the strengths of sets is that they can be easily manipulated using various operators. Consider the following two sets:

```
>>> set1 = {1, 2, 4, 7, 8}
>>> set2 = {1, 5, 8, 10}
```

The union of the two sets consists of all the elements in either set. You can use the union operator (`|`) or the `union()` method:

```
>>> set1 | set2
```

or

```
>>> set1.union(set2)
```

This results in

```
{1, 2, 4, 5, 7, 8, 10}
```

The intersection of the two sets consists of all the elements common to both sets:

```
>>> set1 & set2
```

or

```
>>> set1.intersection(set2)
```

This results in

```
{8, 1}
```

Several other operators can be used to compare two or more sets, including determining the difference between two sets (`difference()` method or `-` operator), determining whether two sets have any elements in common (`isdisjoint()` method), and determining whether one set is a subset of the other (`issubset()` method or `<=` operator).

A set is mutable, just like a list, and can therefore be modified using several methods, including `add()`, `pop()`, `remove()`, and `update()`. On the other hand, a set does not support indexing because the elements of a set are not ordered.

## 4.19 Working with paths

When files are organized in a computer, a folder structure is used to facilitate retrieving files using a path. A path consists of folder names separated by <dfn id="PythonScr-4.xhtml_backslash" class="calibre20">backslashes</dfn> (\), optionally followed by a file name. An example of a path for a workspace is C:\EsriPress\Python\Data\. An example of a path for a shapefile is C:\EsriPress\Python\Data\rivers.shp.

Although the backslash is commonly used when writing paths, Python treats a backslash as an <dfn id="PythonScr-4.xhtml_escape_character" class="calibre20">escape character</dfn>. For example, `\n` represents a line feed, and `\t` represents a tab. So, in Python, you should avoid using backslashes in paths. An example to illustrate this behavior follows. Try the following path:

```
>>> mypath = "C:\Projects\Nanaimo\Data.gdb"
```

Looks simple enough. But when you press Enter to run this line of code, you will get an error, as shown in the figure.

![Error message in the interactive interpreter in IDLE when using a backslash character in a string.](OEBPS/image/ch04_fig005.jpg)

The syntax error is caused by using `\N` in the path. Because `\n` is used for a line feed, the underlying assumption is that you meant to type `\n` instead of `\N`. What happens if you use `\n` instead?

```
>>> mypath = "C:\Projects\nanaimo\Data.gdb"
```

No error appears. But all is not well:

```
>>> print(mypath)
C:\Projects
anaimo\Data.gdb
```

Even though the path is in quotation marks and therefore a string, the use of `\n` results in a new line with the characters `\` and `n` being dropped. A similar issue occurs when using `\t`. This code results in a tab being added, and the characters `\` and `t` are dropped:

```
>>> mypath = "C:\Projects\temp.gdb"
>>> print(mypath)
C:\Projects	emp.gdb
```

As a result, you should not use regular backslashes (\) in your paths, even if you are not using `\n` or `\t` for any given path. The chance is too great that you will forget and inadvertently introduce an error in your scripts.

There are three correct ways to specify a path in Python:

*   Use a forward slash (/)—for example, `"C:/EsriPress/Python/Data"`
*   Use two backward slashes (\\)—for example, `"C:\\EsriPress\\Python\\Data"`
*   Use a string literal by placing the letter *r* before a string—for example, `r"C:\EsriPress\Python\Data"`

The letter *r* stands for “raw string,” which means that a backslash will not be read as an escape character.

The style you use for paths is a matter of preference. It is recommended to adopt a single style and stay with it. This book uses forward slashes, such as `"C:/EsriPress/Python/Data"`, but it is good to be aware of the other types of notation.

One approach that some coders use to reduce typing and avoid typos is to copy their path directly from their file manager. Open your file manager (i.e., File Explorer), and browse to the folder of interest. Once the folder is shown in the top navigation bar, right-click on the bar, and click Copy Address as Text.

![Copying a path in File Explorer as text.](OEBPS/image/ch04_fig006.jpg)

You can then paste the exact path into a script. When you do this, however, the path uses the standard backslash (\). For example:

```
C:\Projects\Data\Study_Area\Itaquaquecetuba
```

To avoid replacing each backslash, it is faster to type the *r* character in front:

```
r"C:\Projects\Data\Study_Area\Itaquaquecetuba"
```

This ease of use is one reason why this is a popular style for writing paths.

In Python, paths are stored as strings. For example, the following code assigns the path for a shapefile to a string variable:

```
>>> inputfc = "C:/EsriPress/Python/Data/rivers.shp"
```

Once a path is assigned to a variable, the path can be used to reference data on disk.

## 4.20 Working with modules

Many more functions are available in Python than just the built-in functions. Using them requires the use of modules. A <dfn id="PythonScr-4.xhtml_module" class="calibre20">module</dfn> is like an extension that can be imported into Python to extend its capabilities. Typically, a module consists of several specialized functions. Modules are imported using a special statement called `import`. The general syntax for the `import` statement is as follows:

```
>>> import <module>
```

A commonly used module is the `math` module. Importing it into Python works like this:

```
>>> import math
```

Once you import a module, all functions in that module are available to use in Python. To call a function from the imported module, you must still refer to the module itself by writing:

```
<module>.<function>
```

Notice that the syntax shows the same dot notation that was used for objects and methods. Dot notation is used here to indicate that the function belongs to the module.

For example, to use the cosine function `cos()` of the `math` module, use the following code:

```
>>> math.cos(1)
0.54030230586813977
```

It is important to recognize that this code works only after you import the module. For example, if you started your code with `math.cos(1)` as the first line of code without first importing the `math` module, you would receive an error message that includes the following:

```
NameError: name 'math' is not defined
```

Note that the `math.cos()` function assumes the input value is in radians. To get the description of a function, use the `help()` function:

```
>>> help(math.cos)
```

Note the result:

```
Help on built-in function cos in module math:
cos(...)
    cos(x):
    Return the cosine of x (measured in radians).
```

The `help()` function is a convenient way to access the documentation of modules, functions, classes, and methods in Python.

To get the list of all the functions in a module, use the `dir()` function:

```
>>> dir(math)
```

This function prints all the functions of the `math` module in alphabetical order as a Python list.

All the modules also have their own documentation. For example, the `math` module is explained in detail for Python 3.9 at [https://docs.python.org/3.9/library/math.html](https://docs.python.org/3.9/library/math.html).

One of the reasons for using the syntax `<module>.<function>` to call a function is that functions from different modules can have the same name. If you are sure you won’t be using more than one function with the same name in the same script, you can shorten your code by using a variant of the `import` statement:

```
>>> from math import cos
>>> cos(1)
0.54030230586813977
```

Once you use the `from <module> import <function>` statement, you can use the function without its module prefix.

Another module is the `time` module. You can review the functions of the `time` module using the following code:

```
>>> import time
>>> dir(time)
```

The code prints a list of all the functions in the `time` module. Try some of the simpler ones. The `time.time()` function determines the current time as the number of seconds since the “epoch,” or reference, date. It is platform dependent—for UNIX, it is 0 hours January 1, 1970, and that is what Python uses by default.

```
>>> time.time()
1539107680.2387223
```

The result varies from platform to platform, but you can use the function to reliably time something. For example, if you want to determine how long it takes to carry out a procedure, you record the time before and after the procedure to determine the difference.

The `localtime()` function converts the time in seconds to the components that make up the current local date and time:

```
>>> time.localtime()
```

```
time.struct_time(tm_year=2024, tm_mon=2, tm_mday=21, tm_hour=15, tm_min=26, tm_sec=40, tm_wday=2, tm_yday=52, tm_isdst=0)
```

The code returns a tuple containing the following elements: year, month, day of the month, hour, minute, second, day of the week (Monday is 0), day of the year, and daylight-saving time.

The `asctime()` function converts time to a string, as follows:

```
>>> time.asctime()
'Wed Feb 21 15:26:40 2024'
```

The `keyword` module can be used to see a list of Python keywords. Keywords should never be used as variable names, so it is useful to review the list of keywords, as follows:

```
>>> import keyword
>>> print(keyword.kwlist)
['False', 'None', 'True', 'and', 'as', 'assert', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

Examine the list, and notice that `import` is included, as are `del` and `in`. You will become familiar with many of these keywords—for example, the section on workflows later in this chapter covers the statements `if`, `elif`, and `else`.

Many more modules are available in Python, and upcoming chapters provide examples of them throughout. It is also important to recognize that you can import modules from other sources. The most relevant example is ArcPy. ArcPy is referred to as a <dfn id="PythonScr-4.xhtml_package" class="calibre20">package</dfn> because it contains multiple modules, but from the perspective of writing a script, it looks like a module. When you write scripts to work with ArcGIS Pro, the first thing you typically do is import ArcPy to gain access to all the tools in ArcGIS Pro. ArcPy uses the same `<module>.<function>` syntax you have already seen in this chapter. Chapter 5 covers this syntax in greater detail, as well as a much more detailed look at the functionality of ArcPy.

## 4.21 Controlling workflow using conditional statements

The code you have looked at so far has a simple, sequential flow. Each statement or expression is run once, in the order of occurrence. More complex applications require that you selectively run certain portions of your code or repeat parts of it. <dfn id="PythonScr-4.xhtml_branching" class="calibre20">Branching</dfn> is one way to control the workflow in your script. It basically means deciding to take one path or another. Branching typically uses the `if` structure and its variants. Under the `if` structure, scripts can branch into a section of code or skip it based on the conditions that are set. Consider a simple example that employs the `random` module.

```
import random
x = random.randint(1, 6)
print(x)
if x == 6:
    print("You win!")
```

The `random.randint(1, 6)` expression creates a random integer between 1 and 6, as if throwing a single dice, and the value is printed. If the value is 6, the string “You win!” is printed. What happens if the value is not equal to 6? Nothing—the next line of code is skipped.

All `if` structures have a <dfn id="PythonScr-4.xhtml_condition" class="calibre20">condition</dfn> that is either true or false. Conditions are most often created by using <dfn id="PythonScr-4.xhtml_comparison_operator" class="calibre20">comparison operators</dfn>. The basic operators are listed in table 4.3\. Notice that the symbol for “equal to” is a double equal-sign (==), not a single equal-sign (=) as you might expect. The use of the single equal-sign is reserved for assigning a value to a variable. Therefore, `x = 6` is an assignment, whereas `x == 6` is a condition.

Table 4.3\. Comparison operators in Python

Table 4.3\. Comparison operators in Python

| Operator | Description | Example Conditions | Result |
| --- | --- | --- | --- |
| == | Equal to | 4 == 9 | False |
| != | Not equal to | 4 != 9 | True |
| > | Greater than | 4 > 9 | False |
| < | Less than | 4 < 9 | True |
| >= | Greater than or equal to | 3 >= 3 | True |
| <= | Less than or equal to | 3 <= 2 | False |

Also notice a few things about the syntax of the branching structure. First, the `if` statement is followed by a colon—this syntax is required and indicates the beginning of indented code on the next line. Second, the `if` statement can be used on its own—that is, without being followed by an `elif` or `else` statement, as is often required in other programming languages. Third, the line following the `if` statement is indented—this indentation is a critical part of coding in Python.

To review, the basic structure of an `if` statement is as follows:

```
if x == 6:
    print("You win!")
```

In the first line of code, the keyword `if` is followed by a condition and then a colon. Then there is a block of code—that is, one or more lines indented in the same manner. If the condition evaluates to `True`, the lines of code that make up the block are run. If the condition evaluates to `False`, the lines of code are skipped, and the program moves on to the next statement after the `if` structure. Notice that there is no `endif` statement as you might expect if you are familiar with other programming languages. So how does Python know when you have reached the end of the `if` structure? When you stop indenting your code—therefore, accurate indentation is the key to making this type of structure work.

The `if` structure has several variations using the `elif` and `else` statements. In the following example, the `elif` statement is executed only if the condition in the `if` statement is `False`. The `elif` statement can be repeated as many times as necessary, giving you the option to specify an action for every possible input. The `else` statement is executed only if all the previous conditions are `False` and can be used only once in a single `if` structure. The `else` statement (if used) comes after all the `elif` statements and does not include a condition—it is executed only when none of the previous conditions evaluate to `True`, and it does not test any additional condition. For example:

```
import random
x = random.randint(0,6)
print(x)
if x == 6:
    print("You win!")
elif x == 5:
    print("Try again!")
else:
    print("You lose!")
```

The `if` structure and its variants are referred to as <dfn id="PythonScr-4.xhtml_control_structure" class="calibre20">control structures</dfn> because the structure directs the order of execution for the statements in a series. Under the `if` structure, only certain parts of your code are executed whereas other parts are skipped.

## 4.22 Compound statements and indentation

The use of <dfn id="PythonScr-4.xhtml_indentation" class="calibre20">indentation</dfn> in the previous section requires a bit more explanation. By indenting a line, the code becomes a block. A <dfn id="PythonScr-4.xhtml_block" class="calibre20">block</dfn> of code is one or more consecutive lines indented by the same amount. Indentation sets lines off visually—but also logically.

Blocks are commonly used as part of a control structure such as the `if` statement. Blocks form the statement, or group of statements, that is run if the condition is `True`. Indenting in Python is not optional; it is the only way to define a block.

More generally speaking, the `if` statement is one example of a <dfn id="PythonScr-4.xhtml_compound_statement" class="calibre20">compound statement</dfn>. Examples of other compound statements are `for`, `try`, `while`, and `with`. Later sections of this chapter as well as other chapters cover these statements. Compound statements in Python contain a group of statements or a block, and these blocks are created using indentation.

The beginning of a compound statement is defined by a colon at the end of the preceding line of code. All lines after this colon should be indented. Incorrect indentation will result in a syntax error. For example, consider the earlier example code using the `if` statement, but this time without any indentation, as shown in the figure.

![Code example in IDLE without indentation following an if statement, resulting in a syntax error.](OEBPS/image/ch04_fig007.jpg)

This error illustrates the importance of indentation.

You can create indentation using tabs or spaces. There is some debate in the Python community over which one is better—and how many spaces to use if you use spaces—but this choice is largely a matter of personal preference. The key is consistency—that is, if you indent blocks using four spaces, always use four spaces. Mixing tabs and spaces may appear to be identical visually, but this inconsistency will cause problems. Common styles are to use either one tab, or two spaces or four spaces. The choice is yours—just be consistent. Some IDEs have built-in tools to automatically convert between the use of tabs and spaces, making it easier to create a consistent indentation style in your code.

Python editors assist with using proper indentation. First, after you write a statement that ends with a colon and press Enter, the next line is automatically indented, usually with a tab, as shown in the figure.

![Automatic indentation following an if statement.](OEBPS/image/ch04_fig008.jpg)

Second, once you start a block of code, every time you press Enter at the end of a line of code, the next line will be indented in the same manner as the previous line. Despite this assistance, however, indentation errors are common when you start writing Python code.

Indentation is somewhat unique to Python. Many other programming languages, including Java and C++, use braces to indicate a group of statements. A simplified example in Java is as follows:

```
if (<condition>) {
    <statement1>
    <statement2>
}
```

Note that this is not meaningful Python code—braces in Python are used for dictionaries and sets.

Instead of braces, Python code uses indentation, a syntax that makes code shorter and easier to read. However, programmers who have been writing their code in a language that uses braces may take a while to get used to indentation as a critical part of Python code.

## 4.23 Controlling workflow using looping structures

Another way to control your workflow is to use <dfn id="PythonScr-4.xhtml_looping" class="calibre20">looping</dfn> structures, also called <dfn id="PythonScr-4.xhtml_loop" class="calibre20">loops</dfn>. Loops allow you to repeat a certain part of your code until a specified condition is reached or until all possible inputs are used. Python has two basic forms of looping structures: `while` loops and `for` loops.

Here is an example of a simple `while` loop:

```
i = 0
while i <= 10:
    print(i)
    i += 1
```

The variable *i* is set to a beginning value of zero (0). The `while` statement checks the value of the variable. If this condition evaluates to `True`, the block of code is run. In this block, the value of the counter variable is printed, and on the next line, the value is increased by 1\. After one iteration of the loop, the value of the variable is therefore 1\. The block of code is repeated until the condition evaluates to `False`. The result of the code is a printout of the numbers 0 through 10\. There are simpler ways to accomplish this result, but this example serves to illustrate the use of the `while` statement.

A `while` statement requires an <dfn id="PythonScr-4.xhtml_exit_condition" class="calibre20">exit condition</dfn>. The variable used in the exit condition (*i*, in the case of the preceding code) is called a <dfn id="PythonScr-4.xhtml_sentry_variable" class="calibre20">sentry variable</dfn> or <dfn id="PythonScr-4.xhtml_loop_variable" class="calibre20">loop variable</dfn>. The sentry variable is compared with some other value or values. It is important to make sure that your exit condition is robust—that is, after a certain number of repetitions, the exit condition must be reached; otherwise, the loop would keep going. For example, what if your script read as follows:

```
i = 0
while i <= 10:
    print(i)
```

In this case, the sentry variable does not change in the `while` loop, and the exit condition is never reached. This code results in an infinite loop. You want to avoid infinite loops in your scripts because it often means that you must crash the application to exit. Therefore, make sure to confirm that the exit condition is, in fact, reached at some point.

However, several options are available to exit an infinite loop. Typically, pressing Ctrl+C stops the script from running. You will see a message `KeyboardInterrupt` in the interactive interpreter. Ctrl+C typically works in IDLE. Python editors such as PyCharm provide additional options, including a Stop button (a small red square).

On the other hand, you also want to make sure it is possible for the exit condition to evaluate to `True` at some point—otherwise, the block will never run. Take the following code, for example:

```
i = 12
while i <= 10:
    print(i)
    i += 1
```

In this script, the code block will never run, because the value assigned to the sentry variable (12) prevents the condition in the `while` loop from ever evaluating to `True`. This may appear like simple logic, but as your scripts become more complex, it becomes easier to overlook the simple things.

The `while` loop repeats part of your code based on a condition. The `for` loop, on the other hand, also repeats part of your code but not based on a condition. Instead, the `for` loop is typically based on a sequence, such as a string or list. A `for` loop repeats a block of code for each element in the sequence. When it reaches the end of the sequence, the loop ends.

Here is an example of a simple `for` loop:

```
mylist = ["A", "B", "C", "D"]
for letter in mylist:
    print(letter)
```

In this example, `letter` is the name of a variable, and for each iteration of the loop, this variable is assigned a different value from the list.

The result is a printout of every value in the sequence. A `for` loop iterates over every value in the sequence until the sequence ends. The preceding example code uses a list, but a `for` loop can also be used to iterate over strings, tuples, and dictionaries.

It is important to note that when writing the `for` loop to iterate over a list, you typically don’t know how many elements the list contains. Unless you first check the length of the list, there is no way of knowing how many times the block of code inside the `for` loop will execute. What you do know is that the `for` loop will repeat until the code has iterated over all the elements of the list.

## 4.24 Working with long lines of code

Although most lines of code in Python tend to be short, sometimes you may end up writing long lines of code. Consider the following example where you want to print a long string:

```
message = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
print(message)
```

You can use long lines of code in a Python editor, but it will be cumbersome to read. Long lines of code are not wrapped to fit the window, as they are in a typical word processing application. Instead, you must scroll across to see the entire line or make the window wider. The example in the figure shows how only part of the line of code is visible in a script window in IDLE.

![Example script in IDLE where a long string in a single line of code is cut off.](OEBPS/image/ch04_fig009.jpg)

The solution to make the code more readable is to manually break the line of code into multiple lines. You can place your cursor inside the line of code, press Enter, and place a backslash for <dfn id="PythonScr-4.xhtml_line_continuation" class="calibre20">line continuation</dfn>, as follows:

```
message = "Lorem ipsum dolor sit amet, consectetur \
adipiscing elit, sed do eiusmod tempor incididunt \
ut labore et dolore magna aliqua."
print(message)
```

The backslash indicates that the line of code continues, and in a Python editor, the first three lines are read as a single line of code.

![Example script in IDLE with backslashes used to break up a long line of code into three lines of readable code.](OEBPS/image/ch04_fig010.jpg)

The Style Guide for Python Code recommends a maximum of 79 characters for a single line, but this is more a practical consideration to keep the script window size manageable.

In addition to backslashes, Python uses <dfn id="PythonScr-4.xhtml_implied_line_continuation" class="calibre20">implied line continuation</dfn>. This includes the use of parentheses ( ), brackets [ ], and braces { }. Consider the example of a long list of elements, such as all Canadian provinces and territories:

```
provinces = ["Alberta", "British Columbia", "Manitoba", "New Brunswick", "Newfoundland and Labrador", "Northwest Territories", "Nova Scotia", "Nunavut", "Ontario", "Prince Edward Island", "Quebec", "Saskatchewan", "Yukon"]
```

At 222 characters, the list is much too long to fit in a manageable window.

![Example script in IDLE with a list of provinces cut off after New Brunswick.](OEBPS/image/ch04_fig011.jpg)

Instead of using backslashes, the line of code can be broken up by pressing Enter, without using any backslashes, as follows:

```
provinces = ["Alberta", "British Columbia", "Manitoba",
"New Brunswick", "Newfoundland and Labrador",
"Northwest Territories", "Nova Scotia",
"Nunavut", "Ontario", "Prince Edward Island",
"Quebec", "Saskatchewan", "Yukon"]
```

A Python list requires a pair of brackets, but the first line does not end with a closing bracket. As a result, the Python interpreter continues to read the next line(s) until the closing bracket is encountered. Everything up to and including the closing bracket is part of the same line of code. Line continuation is implied through syntax—i.e., a pair of brackets in this case.

The example presents a bit of a legibility issue, because at first glance, it is easy to overlook the brackets, and all the lines of code start at the same position. As a result, it is common to use a special form of indentation that aligns the subsequent lines of code with the opening bracket, as follows:

```
provinces = ["Alberta", "British Columbia", "Manitoba",
             "New Brunswick", "Newfoundland and Labrador",
             "Northwest Territories", "Nova Scotia",
             "Nunavut", "Ontario", "Prince Edward Island",
             "Quebec", "Saskatchewan", "Yukon"]
```

In a typical Python editor, including IDLE, this indentation is applied automatically when you press Enter following an opening bracket (or parenthesis or brace) if you are not using a closing bracket (or parenthesis or brace). The indentation is created using spaces, but these are ignored when the code is run.

![Example script in IDLE where the line of code for provinces is automatically indented following an opening bracket when breaking the code into multiple lines.](OEBPS/image/ch04_fig012.jpg)

This type of indentation has no specific name, but it can be described as aligning the indentation with the opening bracket (or parenthesis or brace).

Implied line continuation works for anything that uses parentheses, brackets, or braces. Functions use parentheses, and line continuation is often used for functions with many arguments. Consider the Emerging Hot Spot Analysis tool in ArcGIS Pro. Following is one of the examples in the tool reference in the ArcGIS Pro help pages:

```
import arcpy
arcpy.env.workspace = r"C:\STPM"
arcpy.EmergingHotSpotAnalysis_stpm("Homicides.nc", "COUNT", "EHS_Homicides.shp", "5 Miles", 2, "#", "FIXED_DISTANCE", "3")
```

The third line is 133 characters long. The legibility of the script can be improved using implied line continuation, as shown in the figure.

![Implied line continuation.](OEBPS/image/ch04_fig013.jpg)

<details id="12"><summary>Description</summary>

Example script in IDLE with the parameters for the `EmergingHotSpotAnalysis()` function broken into multiple lines using implied line continuation.</details> 

The indentation does not have to align with the opening parenthesis and can essentially be anywhere to improve legibility. This style is referred to as <dfn id="PythonScr-4.xhtml_hanging_indentation" class="calibre20">hanging indentation</dfn>.

![Example script in IDLE with the parameters to a function broken into multiple lines using hanging indentation.](OEBPS/image/ch04_fig014.jpg)

Generally, implied line continuation is preferred over the use of backslashes. This preference presents an issue for the earlier example of a long string because there are no parentheses, brackets, or braces to work with. The solution is to add a pair of parentheses for line continuation. This syntax presents another issue because any line break inside the string results in an error: `EOL while scanning string literal`, where EOL stands for End Of Line.

![Syntax error due to a line break inside a string.](OEBPS/image/ch04_fig015.jpg)

The error is caused by a missing closing quotation mark for the string in the first line. A missing quotation mark does not indicate implied line continuation. The solution is to use a pair of quotation marks for each line, as shown in the figure.

![Use of quotation marks for each line allows for implied line continuation using strings.](OEBPS/image/ch04_fig016.jpg)

Line continuation can be cumbersome, especially establishing a meaningful and consistent alignment, but it greatly enhances the readability of your code.

## 4.25 Getting user input

Many Python scripts require inputs from outside the script itself. These inputs can be obtained in several ways, including the use of the `input()` function:

```
>>> x = input("")
```

Running this line of code in the interactive Python interpreter allows a user to enter a value. Exactly how this takes place varies with the IDE being used. For example, when the preceding line is run in IDLE, the cursor jumps to the next line of code but without a command prompt.

![Interactive interpreter in IDLE showing the cursor without a command prompt.](OEBPS/image/ch04_fig017.jpg)

After you type a value and press Enter, the command prompt appears again on the next line, and you can use the value in your code. The following example asks a user to enter an integer value:

```
>>> x = input("Type an integer and press Enter: ")
```

The message is printed to the next line, and the cursor is paused at the end of the message for a user to enter a value.

```
Type an integer and press Enter:
```

Once the user enters a value and presses Enter, the value is assigned to the variable. The `input()` function always returns a string. Therefore, if you want to use the numeric input as a number, the value must be cast as an integer. For example, the following code calculates the squared values of the user input and prints the result to a message:

```
>>> x = input("Type an integer and press Enter: ")
Type an integer and press Enter: 12
>>> y = int(x)**2
>>> print("The squared value of your integer is: {0}".format(y))
The squared value of your integer is: 144
```

Different Python editors vary slightly in terms of how user input is obtained using the `input()` function. For example, the same code in PyCharm is shown in the figure.

![Python Console in PyCharm with a >? prompt for user input.](OEBPS/image/ch04_fig018.jpg)

The actual Python code is identical, but the `>?` prompt makes it clear that a user is expected to type a value.

The Python window in ArcGIS Pro, on the other hand, is not set up to receive user input in this manner. When you run the same code in the Python window, you will receive an error.

![Error message in the Python window when using the input() function.](OEBPS/image/ch04_fig019.jpg)

The Python window works fine as an interactive interpreter for most tasks, but it does not have all the functionality of a regular Python IDE.

Although user input is sometimes important, the inputs for geoprocessing scripts don’t typically consist of values a user would type. Instead, user inputs consist of things such as input feature classes and tool parameters.

## 4.26 File management

Many tasks require working with folders and files. Python has several built-in modules to facilitate these tasks. The most important of them is the `os` module, which includes several functions related to the operating system.

A commonly used function is the `os.mkdir()` function, which creates a new folder, also referred to as a <dfn id="PythonScr-4.xhtml_directory" class="calibre20">directory</dfn>. The following example creates a new folder in the current working directory:

```
import os
os.mkdir("test")
```

As discussed in an earlier section, to use a module, it must first be imported. You can then call the function using the `<module>.<function>` syntax.

By default, the current working directory is the folder where the script is stored. You can also create a folder in a different location by specifying the complete path:

```
import os
os.mkdir("C:/Data/testing")
```

The implicit assumption here is that C:\Data already exists.

Instead of writing full paths, it is common to combine different elements into a path. Consider the example of a variable that contains a working directory that is different from your script, and you want to create one or more directories inside this working directory. You can create the full path using the `os.path.join()` function:

```
import os
folder = "C:/Projects/Demo"
subfolder = "test1"
newpath = os.path.join(folder, subfolder)
os.mkdir(newpath)
```

Note that, in this example, `os.path` is a submodule of the `os` module, and `join()` is a function of the `os.path` module. The `os.path.join()` function concatenates the two strings into a new string and ensures the correct backslash is included between the two strings. You could have created this path using regular string concatenation, as follows:

```
newpath = folder + "/" + subfolder
```

However, it is cumbersome to check which backslash and how many to include to create a valid path, so the use of `os.path.join()` is recommended when creating paths.

You can create a list of files in a folder using the `os.listdir()` function. This function returns a list of file names. The following example prints the names of all files in a specified folder:

```
import os
folder = "C:/Projects/Demo"
files = os.listdir(folder)
for f in files:
    print(f)
```

A common scenario is to look for files with a specific file extension. You can use the string method `endswith()` to check the file extension of each file name. This method is case sensitive, which means you should first convert the file names to lowercase using the `lower()` method. The following example prints the names of all files in a specified folder with the file extension .gif or .GIF:

```
import os
folder = "C:/Demo"
files = os.listdir(folder)
for f in files:
    if f.lower().endswith(".gif"):
        print(f)
```

In addition to illustrating the use of the `os` module, this example also illustrates the use of a `for` loop to iterate over a list and the use of an `if` statement to check a condition. Note that if there are no GIF files in the folder, the script prints nothing.

A few other observations are in order. First, `os.listdir()` returns a list of strings, so the variable `files` is a list. A `for` loop is used to iterate over the list. Every element of the list is a string, so the variable `f` is a string. The `lower()` method returns a lowercase string, so `f.lower()` is also a string. Finally, the `endswith()` method returns a Boolean depending on whether the string ends with the specific suffix. This result makes it possible to use it directly in a condition.

The `os` module has many other uses; the following chapters cover some of them. For example, `os.path.exists()` is used to determine whether a specific file folder already exists, and `os.walk()` is used to browse through all the folders, subfolders, and file names of a specific folder.

Several other modules work with folders and files. They include the `glob` module (short for “global”) to search for patterns of file names and the `shutil` module (short for “shell utilities”) for file operations such as copying, renaming, or removing.

## 4.27 Commenting scripts

Well-developed scripts contain <dfn id="PythonScr-4.xhtml_comment" class="calibre20">comments</dfn> that help users understand them. Consider the script generatepointsfromlines.py that is used by the Generate Points From Line geoprocessing tool. The first section provides the name of the script, the author, and a brief description. In this case, the tool was authored by Esri staff. Comments are preceded by the number sign (`#`), also referred to as a hash mark. When the script is run, any line that starts with the `#` symbol is not executed. In IDLE, the default color for comments is red.

![Points script.](OEBPS/image/ch04_fig020.jpg)

<details id="13"><summary>Description</summary>

Contents of the generatepointsfromlines.py script in IDLE with comments at the top of the script.</details> 

Using the number sign is not the only way to indicate that a line is a comment. Sometimes double number signs (`##`) are used instead, although this symbol is often reserved for temporarily commenting out code, or making it a comment so it can be used later. The effect is the same: lines of code that start with one or more number signs are not run as part of the script.

Comments can also be placed on the same line after pieces of code. For example, consider a sample from the same generatepointsfromlines.py script. In the sample shown, a line of code is followed by a comment on the same line. The comment is preceded by a number sign and is shown in red.

![Screen capture of a script in IDLE in which a line of code is followed by a comment, preceded by a number sign, on the same line.](OEBPS/image/ch04_fig021.jpg)

Again, the text following the number sign is not run, but the code preceding it on the same line is executed.

Sometimes your comment will require multiple lines. Unlike other languages, Python does not have a way to write multiline comments. Consider the following example:

```
# This is a comment,
but this is not.
```

The first line will be ignored and read as a comment, but the second line will be read as code and result in an error. So you must start every line of comment with the # symbol, as follows:

```
# This is a comment,
# and so is this.
```

An alternative is to use a multiline string by wrapping comments inside a pair of triple quotation marks, also referred to as triple quotes:

```
"""
This is a multiline string,
which is technically not a comment,
but is widely used.
"""
```

Using triple quotes means that the value inside them is a string. Because it is not assigned to a variable, it is not used anywhere in the script. It does not do anything at runtime and effectively acts as a comment. However, triple quotes are also used for docstrings, which provide documentation for things such as functions and classes directly in the script. Because triple quotes are used for docstrings, their use for comments is not recommended.

Comments are used to provide generic descriptions of who authored the script and how it works, as well as any pertinent details about specific code elements. Commenting helps others understand how the script works and can also help the original coder remember how the code was created and why.

Commenting is not required for a script to work properly. However, using comments is good coding practice—both as a service to others who use the script as well as a reminder to yourself of how the code works. At a minimum, each script should contain a heading section that describes what the script does, who created it and when, and what the requirements are for the script to run.

In addition to comments, you can use blank lines to organize code. Technically, blank lines in a Python script are ignored on execution, but they make it easier to read the code. Usually, blank lines are used to keep lines of related code together and separate them from other sections. Like comments, blank lines are not required for a script to work properly, but they make code easier to read.

## 4.28 Following coding guidelines

Python enforces certain coding standards, and code that does not meet these standards will produce errors. In addition, coding guidelines can assist in making sure your code is not only error free, but also efficient, portable, and easy to follow. These guidelines are formalized in the Style Guide for Python Code, also known as PEP 8\. This is part of a larger set of Python Enhancement Proposals (PEPs).

Following are several coding guidelines for the topics covered so far. These guidelines reflect PEP 8, as well as other considerations. As you learn more about Python and start writing your own s[https://www.python.org/dev/peps/pep-0008](https://www.python.org/dev/peps/pep-0008). Some pointers follow.

### Variable names

*   Start with a character and avoid using special characters such as an asterisk (*).
*   Use all lowercase, such as mycount.
*   Use underscores if they improve readability, such as count_final.
*   Use descriptive variable names, and avoid using slang terms or abbreviations.
*   Keep variable names short.

### Script names

*   Script names should follow the preceding variable naming guidelines—that is, use all lowercase, and use underscores to improve readability.

### Indentation

*   The use of a single tab is recommended to define each indentation level.
*   Never mix tabs and spaces for indentation.

### Comments

*   Scripts should contain adequate commenting. Each logical section should have an explanation.
*   Each script should have a header that contains the script name, a description of how the script works, its requirements, who wrote it, and when it was written.

It is important to recognize that following the Python guidelines is not required—that is, if you break from the guidelines, it will not necessarily result in errors. However, following the guidelines will improve the consistency and readability of your code.

## Points to remember

This chapter introduced you to the fundamentals of the Python language. There is a lot more to learn about Python, but these fundamentals will allow you to get started writing geoprocessing scripts. A few points to remember about Python:

*   Python fundamentals include data types and data structures, variables, keywords, statements and expressions, methods, functions, and modules. These elements make up the basic syntax for writing code in Python. Python is an object-oriented programming language. Each object has a value, an identity, and a type.
*   Python syntax is case sensitive, for the most part.
*   Data types in Python include numbers (integers and floats), strings, lists, tuples, dictionaries, sets, and Booleans.
*   Variables are used to store values. Variable names should be all lowercase and contain only characters, digits, and underscores. Variables are given a value using an assignment statement.
*   Individual lines of Python typically consist of expressions, which represent a value or values, or statements, which do something.
*   Python contains several built-in functions, which can be used by employing a function call. To use a function that is not one of the built-in functions, you must first import the module that it is part of, and then call the function using `<module>.<function>`.
*   Strings can be manipulated using Python’s built-in methods for string objects, including finding specific substrings, joining strings together, splitting strings by a separator, stripping characters from the start and end of a string, converting the case of a string, and more.
*   Lists are a versatile Python data type. Specific elements from a list can be obtained using the element’s index number, starting with zero (0)—for example, `mylist[0]`. Several built-in Python functions and methods can be used to manipulate lists. These include ways to sort a list, slice a list into smaller lists, delete elements, append elements, insert elements, and more.
*   Tuples and dictionaries are important data structures in Python. A tuple is a sequence of elements, just like a list, but the elements of a tuple cannot be changed. A dictionary consists of pairs of keys and their corresponding values. Dictionaries work the same way as lookup tables.
*   Workflows in Python scripts can be controlled using control and looping structures. These structures use indentation to identify blocks of code. Indentation is part of the Python syntax and is not optional.
*   Working with paths in Python requires careful consideration of the use of backslashes. Alternatives are to use forward slashes (/), two backward slashes (\\), or string literals (adding the letter *r* before a string).
*   The legibility of long lines of codes can be improved by breaking a line of code into multiple lines. Line continuation can be accomplished using backslashes, whereas implied line continuation relies on the use of parentheses, brackets, and braces.
*   Adding comments to a script is highly recommended to explain how a script works. Lines in a script that start with # or ## are considered comments and are not executed when the script is run.
*   The Style Guide for Python Code includes many guidelines for writing Python code. Although not required, following coding guidelines improves the consistency and readability of your code.

## Key terms

*   <dfn class="calibre20">[argument](#PythonScr-4.xhtml_argument)</dfn>
*   <dfn class="calibre20">[assignment](#PythonScr-4.xhtml_assignment)</dfn>
*   <dfn class="calibre20">[backslash](#PythonScr-4.xhtml_backslash)</dfn>
*   <dfn class="calibre20">[block (of code)](#PythonScr-4.xhtml_block)</dfn>
*   <dfn class="calibre20">[Boolean](#PythonScr-4.xhtml_Boolean)</dfn>
*   <dfn class="calibre20">[Boolean expression](#PythonScr-4.xhtml_Boolean_expression)</dfn>
*   <dfn class="calibre20">[Boolean logic](#PythonScr-4.xhtml_Boolean_logic)</dfn>
*   <dfn class="calibre20">[Boolean operator](#PythonScr-4.xhtml_Boolean_operator)</dfn>
*   <dfn class="calibre20">[branching](#PythonScr-4.xhtml_branching)</dfn>
*   <dfn class="calibre20">[built-in function](#PythonScr-4.xhtml_built-in_function)</dfn>
*   <dfn class="calibre20">[calling (a function)](#PythonScr-4.xhtml_call)</dfn>
*   <dfn class="calibre20">[camel case](#PythonScr-4.xhtml_camel_case)</dfn>
*   <dfn class="calibre20">[casting](#PythonScr-4.xhtml_casting)</dfn>
*   <dfn class="calibre20">[comment](#PythonScr-4.xhtml_comment)</dfn>
*   <dfn class="calibre20">[comparison operator](#PythonScr-4.xhtml_comparison_operator)</dfn>
*   <dfn class="calibre20">[compound statement](#PythonScr-4.xhtml_compound_statement)</dfn>
*   <dfn class="calibre20">[condition](#PythonScr-4.xhtml_condition)</dfn>
*   <dfn class="calibre20">[control structure](#PythonScr-4.xhtml_control_structure)</dfn>
*   <dfn class="calibre20">[data structure](#PythonScr-4.xhtml_data_structure)</dfn>
*   <dfn class="calibre20">[data type](#PythonScr-4.xhtml_data_type)</dfn>
*   <dfn class="calibre20">[dictionary](#PythonScr-4.xhtml_dictionary)</dfn>
*   <dfn class="calibre20">[directory](#PythonScr-4.xhtml_directory)</dfn>
*   <dfn class="calibre20">[dot notation](#PythonScr-4.xhtml_dot_notation)</dfn>
*   <dfn class="calibre20">[dynamic assignment](#PythonScr-4.xhtml_dynamic_assignment)</dfn>
*   <dfn class="calibre20">[encoding system](#PythonScr-4.xhtml_encoding_system)</dfn>
*   <dfn class="calibre20">[escape character](#PythonScr-4.xhtml_escape_character)</dfn>
*   <dfn class="calibre20">[exit condition](#PythonScr-4.xhtml_exit_condition)</dfn>
*   <dfn class="calibre20">[exponent](#PythonScr-4.xhtml_exponent)</dfn>
*   <dfn class="calibre20">[expression](#PythonScr-4.xhtml_expression)</dfn>
*   <dfn class="calibre20">[float](#PythonScr-4.xhtml_float)</dfn>
*   <dfn class="calibre20">[floor division](#PythonScr-4.xhtml_floor_division)</dfn>
*   <dfn class="calibre20">[f-string](#PythonScr-4.xhtml_f-string)</dfn>
*   <dfn class="calibre20">[function](#PythonScr-4.xhtml_function)</dfn>
*   <dfn class="calibre20">[hanging indentation](#PythonScr-4.xhtml_hanging_indentation)</dfn>
*   <dfn class="calibre20">[immutable](#PythonScr-4.xhtml_immutable)</dfn>
*   <dfn class="calibre20">[implied line continuation](#PythonScr-4.xhtml_implied_line_continuation)</dfn>
*   <dfn class="calibre20">[indentation](#PythonScr-4.xhtml_indentation)</dfn>
*   <dfn class="calibre20">[index](#PythonScr-4.xhtml_index)</dfn>
*   <dfn class="calibre20">[indexing](#PythonScr-4.xhtml_indexing)</dfn>
*   <dfn class="calibre20">[index positioning system](#PythonScr-4.xhtml_index_positioning_system)</dfn>
*   <dfn class="calibre20">[integer](#PythonScr-4.xhtml_integer)</dfn>
*   <dfn class="calibre20">[item (of a dictionary)](#PythonScr-4.xhtml_item)</dfn>
*   <dfn class="calibre20">[iterable](#PythonScr-4.xhtml_iterable)</dfn>
*   <dfn class="calibre20">[key (of a dictionary)](#PythonScr-4.xhtml_key)</dfn>
*   <dfn class="calibre20">[keyword](#PythonScr-4.xhtml_keyword)</dfn>
*   <dfn class="calibre20">[line continuation](#PythonScr-4.xhtml_line_continuation)</dfn>
*   <dfn class="calibre20">[list](#PythonScr-4.xhtml_list)</dfn>
*   <dfn class="calibre20">[literal](#PythonScr-4.xhtml_literal)</dfn>
*   <dfn class="calibre20">[lookup table](#PythonScr-4.xhtml_lookup_table)</dfn>
*   <dfn class="calibre20">[loop](#PythonScr-4.xhtml_loop)</dfn>
*   <dfn class="calibre20">[looping](#PythonScr-4.xhtml_looping)</dfn>
*   <dfn class="calibre20">[loop variable](#PythonScr-4.xhtml_loop_variable)</dfn>
*   <dfn class="calibre20">[method](#PythonScr-4.xhtml_method)</dfn>
*   <dfn class="calibre20">[module](#PythonScr-4.xhtml_module)</dfn>
*   <dfn class="calibre20">[modulus](#PythonScr-4.xhtml_modulus)</dfn>
*   <dfn class="calibre20">[mutable](#PythonScr-4.xhtml_mutable)</dfn>
*   <dfn class="calibre20">[object](#PythonScr-4.xhtml_object)</dfn>
*   <dfn class="calibre20">[object-oriented programming](#PythonScr-4.xhtml_object-oriented_programming)</dfn>
*   <dfn class="calibre20">[operand](#PythonScr-4.xhtml_operand)</dfn>
*   <dfn class="calibre20">[operator](#PythonScr-4.xhtml_operator)</dfn>
*   <dfn class="calibre20">[package](#PythonScr-4.xhtml_package)</dfn>
*   <dfn class="calibre20">[parameter](#PythonScr-4.xhtml_parameter)</dfn>
*   <dfn class="calibre20">[replacement field](#PythonScr-4.xhtml_replacement_field)</dfn>
*   <dfn class="calibre20">[sentry variable](#PythonScr-4.xhtml_sentry_variable)</dfn>
*   <dfn class="calibre20">[sequence](#PythonScr-4.xhtml_sequence)</dfn>
*   <dfn class="calibre20">[set](#PythonScr-4.xhtml_set)</dfn>
*   <dfn class="calibre20">[slicing](#PythonScr-4.xhtml_slicing)</dfn>
*   <dfn class="calibre20">[snake case](#PythonScr-4.xhtml_snake_case)</dfn>
*   <dfn class="calibre20">[statement](#PythonScr-4.xhtml_statement)</dfn>
*   <dfn class="calibre20">[string](#PythonScr-4.xhtml_string)</dfn>
*   <dfn class="calibre20">[string formatting](#PythonScr-4.xhtml_string_formatting)</dfn>
*   <dfn class="calibre20">[string literal](#PythonScr-4.xhtml_string_literal)</dfn>
*   <dfn class="calibre20">[true division](#PythonScr-4.xhtml_true_division)</dfn>
*   <dfn class="calibre20">[tuple](#PythonScr-4.xhtml_tuple)</dfn>
*   <dfn class="calibre20">[Unicode](#PythonScr-4.xhtml_Unicode)</dfn>
*   <dfn class="calibre20">[value (of a dictionary)](#PythonScr-4.xhtml_value)</dfn>
*   <dfn class="calibre20">[variable](#PythonScr-4.xhtml_variable)</dfn>
*   <dfn class="calibre20">[view object](#PythonScr-4.xhtml_view_object)</dfn>
*   <dfn class="calibre20">[whitespace](#PythonScr-4.xhtml_whitespace)</dfn>
*   <dfn class="calibre20">[zero-based language](#PythonScr-4.xhtml_zero-based_language)</dfn>

## Review questions

*   What are the main data types in Python? Which data types are sequences? Which data types are mutable, and which ones are immutable?
*   Describe the difference between true division and floor division.
*   Explain what dynamic assignment of variables means.
*   Give examples of good variable names, and explain why they are good.
*   What is the difference between an expression and a statement in Python? Give examples.
*   Explain the use of quotation marks in Python.
*   What are Unicode strings?
*   Name five built-in functions in Python and provide an example of each one’s use.
*   What is dot notation?
*   Describe the use of forward and reverse indexing of sequences. Provide examples using slicing of strings and lists.
*   Name three methods of string objects in Python and provide an example of each one’s use.
*   What are some of the key similarities and differences between lists and tuples in Python?
*   Describe the use of Boolean expressions to evaluate a condition.
*   Describe the steps to create a dictionary and to add new items to the dictionary.
*   Why should backslashes typically be avoided when writing paths in Python?
*   Describe how branching is implemented in Python code.
*   What is a compound statement in Python?
*   Describe the two main looping structures in Python.
*   Which approaches can be used to break a long line of code into multiple lines to improve readability?
*   Why should you add comments to your scripts?

# Chapter 5 Geoprocessing using Python

## 5.1 Introduction

This chapter describes the ArcPy package, which allows for a close integration of ArcGIS Pro and Python. ArcPy includes many modules, classes, and functions, which makes it possible to use all the geoprocessing tools in ArcGIS Pro in a Python script. The chapter provides an overview of the functionality of ArcPy with a focus on using geoprocessing tools. It also covers additional nontool functions related to running geoprocessing tools, including establishing environments, setting paths to data, and managing licenses. Subsequent chapters cover additional functionality available in ArcPy.

## 5.2 Using the ArcPy package

The geoprocessing functionality of ArcGIS Pro can be accessed through Python using the ArcPy package. A <dfn id="PythonScr-5.xhtml_package" class="calibre20">package</dfn> in Python is a collection of modules and other elements that adds functionality to Python. A package works like a module, but a package contains multiple modules as well as functions and classes.

ArcPy was introduced in version 10 of ArcGIS Desktop with the goal of making Python scripting easier and more powerful. Before ArcGIS Desktop 10.*x*, the geoprocessing functionality of ArcGIS was accessed in Python using the `arcgisscripting` module. Scripts written for earlier versions of ArcGIS Desktop typically use this module. The focus in this book is on ArcPy, and the older module is not covered in this book. Although `arcgisscripting` is still supported in ArcGIS Pro, its use is not encouraged.

ArcPy is organized into modules, functions, and classes, which are described in the following sections.

## 5.3 Importing ArcPy

Working with ArcPy starts with importing the package. A typical geoprocessing script therefore starts with the following line of code:

```
import arcpy
```

Once you import ArcPy, you can run all the geoprocessing tools found in the toolboxes installed with ArcGIS Pro.

ArcPy contains several modules, including a module for working with data (`arcpy.da`), a map scripting module (`arcpy.mp`), a module for image analysis and interpretation (`arcpy.ia`), and a module for map algebra and raster analysis (`arcpy.sa`). Once you import ArcPy, you can start using its modules, functions, and classes.

Importing ArcPy in your script not only exposes the functionality of ArcPy, but it also performs two important checks: the availability of ArcPy and the availability of a license. First, it determines whether ArcPy is, in fact, available, which requires that ArcPy is installed and that the Python editor used to run the script is configured to use ArcPy. ArcPy is installed as part of the installation of ArcGIS Pro, and the ArcPy package is part of the default arcgispro-py3 environment. Therefore, if you have ArcGIS Pro installed on your computer, you also have ArcPy. When you are using IDLE to write your code, and if you are using the version of IDLE installed as part of the ArcGIS Pro installation, ArcPy is available. The default installation of other IDEs—for example, PyCharm—requires additional steps for ArcPy to be available. If ArcPy is not available, the line of code `import arcpy` will generate the following error message:

```
ImportError: No module named arcpy
```

When ArcPy is available, the second check is whether a license is available. It is important to recognize that ArcPy is part of ArcGIS Pro and therefore requires licensing. Python itself is open-source software, as are many other packages for Python. This means the software can be distributed freely. ArcPy, on the other hand, is not open source, and as a result it is necessary to check that a license is available. If ArcPy is installed but no license is available, the line of code `import arcpy` will generate the following error message:

```
RuntimeError: NotInitialized
```

When writing code in the Python window in ArcGIS Pro, you do not need to import ArcPy or check for licensing. Because you are running code from within the ArcGIS Pro application, the availability and licensing of ArcPy is implicit. Any Python script that runs outside ArcGIS Pro—for example, using IDLE or PyCharm—must use `import arcpy`.

## 5.4 Setting up a workspace

Typically, one of the first tasks in a script is to set the current workspace. A <dfn id="PythonScr-5.xhtml_workspace" class="calibre20">workspace</dfn> provides a default location for the files you will be working with, such as inputs and outputs of geoprocessing tools. For example, here is how to set the current workspace to C:\Data:

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

Notice that the path is a string variable.

A stand-alone Python script also has a current working directory, which by default is the location of the script. You can obtain the current working directory using `os.getcwd()`, and you can change it using `os.chdir()`. However, these options are not enough to work with geospatial datasets because not all valid workspaces in ArcGIS Pro are recognized by the Windows operating system. As a result, the workspace in a geoprocessing script should be set using `arcpy.env.workspace`.

A workspace is one of several <dfn id="PythonScr-5.xhtml_environment" class="calibre20">environments</dfn>, which are exposed as properties of ArcPy’s `env` class. Section 5.9 explains classes in more detail. These properties retrieve the current values or set them. In the preceding code, `env` is a class, and `workspace` is a property of this class. When using classes in ArcPy, the syntax is

```
arcpy.<class>.<property>
```

You will see more examples of this syntax later in the chapter.

One alternative is to import only the `env` class. You can use the `from import` statement to import only a portion of a module or package. The following code imports just the `env` class. Once the class is imported, instead of accessing environment properties using `arcpy.env`, you can simplify it to `env`.

```
from arcpy import env
env.workspace = "C:/Data"
```

Although this approach is common, it does not save much typing. As a result, it is recommended to use `arcpy.env.workspace` instead of `from arcpy import env` followed by `env.workspace`.

You can further control the import by giving a module or part of a module a custom name using the `from import as` statement as follows:

```
from arcpy import env as myenv
myenv.workspace = "C:/Data"
```

Although using custom names does not shorten the length of your code, it can make it easier to read.

The `from <module> import <class> as *` statement goes a step further. In this case, the contents of the module are imported directly into the namespace, meaning that you no longer need to add a prefix to the contents or use the module name.

```
from arcpy import env as *
workspace = "C:/Data"
```

A <dfn id="PythonScr-5.xhtml_namespace" class="calibre20">namespace</dfn> in Python is a system to make sure all the names are unique and can be used without any conflicts. In simple terms, a namespace is a collection of names used in a script. When you use `from <module> import *` or `from` `<module> import <class> as *`, you are importing all the names directly into the current namespace.

## 5.5 Using geoprocessing tools

ArcPy gives you access to all the geoprocessing tools in ArcGIS Pro. In Python, geoprocessing tools are referred to by name. This name does not correspond exactly to the tool label, which is how the tool appears in ArcGIS Pro. A <dfn id="PythonScr-5.xhtml_tool_name" class="calibre20">tool name</dfn> is generally the same as the <dfn id="PythonScr-5.xhtml_tool_label" class="calibre20">tool label</dfn> but contains no spaces. For example, the name of the Add Field tool in the Data Management toolbox is `AddField` in ArcPy.

In addition to using the tool name, a reference to a tool also requires the <dfn id="PythonScr-5.xhtml_toolbox_alias" class="calibre20">toolbox alias</dfn>. This is because multiple tools in different toolboxes can share the same name. For example, there are multiple Clip tools: one in the Analysis toolbox (i.e., Clip) and one in the Data Management toolbox (i.e., Clip Raster, but the name in ArcPy is `Clip`). The toolbox alias is not the same as either the name or the label of the toolbox—it is typically an abbreviated version. For example, the alias of the Data Management toolbox is “management.”

The Clip tool in the Analysis toolbox is referenced as `Clip_analysis()`. The name of the toolset (i.e., Extract in this case) is not referenced. On the other hand, the Clip Raster tool in the Data Management toolbox is referenced as `Clip_management()`.

A tool in a line of Python code can be accessed in two ways. The easiest way to use a tool is to call its corresponding function. All geoprocessing tools are available as functions in ArcPy. A function in Python is a defined bit of functionality that does a specific task; therefore, it makes sense for each geoprocessing tool in ArcGIS Pro to be a function in ArcPy. The syntax for calling a tool by its function is

```
arcpy.<toolname_toolboxalias>(<parameters>)
```

For example, the following code runs the Clip tool:

```
import arcpy
arcpy.env.workspace = "C:/Data"
arcpy.Clip_analysis("streams.shp", "study.shp", "result.shp")
```

Tools are also available by using modules that match the toolbox alias name. An alternative way to access a tool is to first call the toolbox as a module, and then the tool as a function of this module, followed by the tool’s parameters. The syntax is

```
arcpy.<toolboxalias>.<toolname>(<parameters>)
```

Here is what the example looks like for running the Clip tool:

```
import arcpy
arcpy.env.workspace = "C:/Data"
arcpy.analysis.Clip("streams.shp", "study.shp", "result.shp")
```

Both methods are correct; the approach you use is a matter of preference and coding habits.

Just a few quick reminders regarding Python syntax:

*   Python is case sensitive, so `Clip` is correct, but `clip` is not. When you use `clip_analysis`, you will get an error message because the function cannot be found: `AttributeError: module 'arcpy' has no attribute 'clip_analysis'`.
*   The use of spaces, or whitespace, in a line of code has no effect on its execution. For example, `workspace="C:/Data"` is the same as `workspace = "C:/Data"`. Whitespace is recommended to improve readability but is not required. However, do not include spaces between modules, functions, classes, methods, and properties. For example, `env.workspace` is correct, but `env. workspace` (with a space in between) is not. Also, do not include spaces between functions and their arguments, so `<toolname>(<parameters>)` is correct, but `<toolname> (<parameters>)` is not.

*   Quotation marks in Python are always straight and not slanted or curly, so use `" "` and not `“ ”`. For code typed in a Python editor, the correct style of quotation marks is entered automatically. However, incorrect quotation marks can occur when copying code from other applications, such as a Microsoft Word document or a PDF file.

A key aspect of running geoprocessing tools is to get the syntax right for the parameters. Every geoprocessing tool has parameters, including required and optional, that provide the tool with the information it needs to run. Common parameters are input datasets, output datasets, and keywords that control running the tool. Parameters themselves have properties, such as the following:

*   **Name:** a unique name for each tool parameter
*   **Type:** the type of data expected, such as feature class, integer, string, or raster
*   **Direction:** whether the parameter defines input or output values
*   **Required:** whether a value must be provided for a parameter or is optional

The documentation of each tool in ArcGIS Pro helps describe its parameters and properties. Once a valid set of parameters is provided, the tool is ready to run. Most parameters are specified as a string. Strings consist of text that identifies a parameter value, such as a path to a dataset or a keyword.

The Clip tool’s documentation, part of which is shown in the figure, describes its parameters.

![A chart for the Clip tool, showing parameters, an explanation, and the data type.](OEBPS/image/ch05_fig001.jpg)

<details id="14"><summary>Description</summary>

| Name | Explanation | Data Type |
| --- | --- | --- |
| in_features | The features that will be clipped. | Feature Layer; Scene Layer; File; Building Scene Layer |
| clip_features | The features that will be used to clip the input features. | Feature Layer |
| out_feature_class | The dataset that will be created. | Feature Class; File |
| cluster_tolerance (Optional) | The minimum distance separating all feature coordinates as well as the distance a coordinate can move in x or y (or both). Set the value higher for data with less coordinate accuracy and lower for data with extremely high accuracy. Caution: Changing this parameter's value may cause failure or unexpected results. It is recommended that you do not modify this parameter. It has been removed from view on the tool dialog box. By default, the input feature class's spatial reference x,y tolerance property is used. | Linear Unit |</details> 

The Clip tool has four parameters, with the last one (`cluster_tolerance`) being optional. The syntax of the Clip tool is

```
Clip(in_features, clip_features, out_feature_class,
     {cluster_tolerance})
```

The name of the Clip tool is followed by the tool’s parameters in parentheses. Parameters are separated by a comma. Optional parameters are surrounded by braces { }. A single space is used between the parameters, but it is only to improve legibility and is not required.

The syntax of geoprocessing tools typically follows the same general pattern, as follows:

*   Required parameters come first, followed by optional parameters. This order reflects the general design of the tools in the geoprocessing framework in ArcGIS Pro.
*   The input datasets are usually the first parameter or parameters, followed by the output dataset(s) if one exists. Next are additional required parameters and, finally, optional parameters. This order is not always followed exactly, especially for tools with many parameters.
*   Parameter names for input datasets are prefixed by “in_” (such as `in_data`, `in_features`, `in_table`, `in_workspace`), and parameter names for output datasets are prefixed by “out_” (such as, `out_data`, `out_features`, `out_table`).

Listing required parameters first makes it easy to simply leave out the optional parameters when they are not needed. Sometimes, however, some of the optional parameters must be set. Because parameters must be specified in the order that they are listed in the tool syntax, it can mean that some optional parameters may need to be skipped.

Consider, for example, the syntax of the Buffer tool:

```
Buffer(in_features, out_feature_class, 
       buffer_distance_or_field, {line_side}, 
       {line_end_type}, {dissolve_option}, {dissolve_field},
       {method})
```

A code example of the Buffer tool is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
arcpy.Buffer_analysis("roads", "buffer", "100 METERS")
```

Using this example, how would you specify the optional `dissolve_option` parameter and skip the other optional parameters that follow the required parameters? Specifying this parameter can be accomplished in different ways, as follows:

*   By setting the optional parameters using an empty string (`""`), the number sign (`"#"`), or the value `None`
*   By specifying by name the parameter that must be set, bypassing all others

The Buffer tool has three required parameters and five optional parameters. To specify a dissolve option (e.g., LIST) and the field to use in this dissolve (e.g., CODE), two optional parameters must be skipped. This can be done in several ways:

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", "", "", 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", "#", "#", 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", None, None, 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", 
                      dissolve_option="LIST", dissolve_field="CODE")
```

In each of these four cases, the optional parameters `line_side` and `line_end_type` are left to their default values.

The use of `None` warrants a brief discussion. `None` is a Python keyword and is used to define a null value or no value at all. It is not the same as an empty string, but it has the same effect in the context of setting parameters for a tool. `None` is its own data type in Python—i.e., `NoneType`. This keyword is capitalized, and therefore the use of `none` is incorrect and would produce an error. It is also not the same as using a string with the same characters, and the use of `"none"`, `"None",` or `"NONE"` would also produce an error. These similar words can lead to confusion because some parameter values of geoprocessing tools use NONE as one of the options. So, in a different scenario, the value of a parameter could be set as <`parameter_name>="NONE"`. In this example, `NONE` is a string and not the same as the Python keyword `None`. Therefore, when you see `"NONE"` in a code example of tool documentation, the parameter is set to this string, which has a specific meaning for that tool. It does not mean the parameter is set to a null value.

In the examples so far, the parameters of the tool use the actual file name (for example, roads). Thus, the file names are <dfn id="PythonScr-5.xhtml_hard-coded" class="calibre20">hard-coded</dfn>. That is, the parameters are not set as variables but use the values directly. Although this syntax is correct and works fine, it is often more useful to make your code flexible by using variables for parameters instead of hard-coded values. First, you must create variables and assign them a value. Then you can use the variables for the parameters. These variables are passed to the tool when the function is called. For example, in the case of the Clip tool, it would look like the following:

```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "result.shp"
arcpy.Clip_analysis(infc, clipfc, outfc)
```

Note that the variables do not need to have the same names as the parameters in the tool’s syntax. For example, in the syntax of the Clip tool, the name of the parameter for the input features is in_features, whereas the script uses infc as the variable. You can essentially use any valid variable name, but it is good practice to give your variables meaningful names.

In this example script, the names of the datasets are still hard-coded in the script itself but not in the specific line of code that calls the Clip tool. The next logical step is to have the values of the variables provided by a user or another script or tool, which means the file names no longer appear in the script. For example, the following code runs the Copy tool, and the input and output feature classes are obtained from user input using the `arcpy.GetParameterAsText()` function:

```
import arcpy
infc = arcpy.GetParameterAsText(0)
outfc = arcpy.GetParameterAsText(1)
arcpy.Copy_management(infc, outfc)
```

Setting tool parameters based on user input is commonly used for script tools. Working with variables in this way gives you more flexibility and makes much of your code reusable.

Here are a few quick reminders regarding variable names in Python. Variable names can consist of any combination of valid characters. However, adopting a consistent coding style is recommended. For example, the Style Guide for Python Code recommends using all lowercase characters, and using underscores only if it improves readability—for example, my_clip or clip_result. Variable names should also be kept short (but meaningful) to limit the need for typing and associated typos—for example, clipfc instead of clipfeatureclass.

## 5.6 Working with `Result` objects

ArcPy returns the output of a tool as a `Result` object. When the output of a tool is a new or updated feature class, the `Result` object includes the path to the dataset. For other tools, however, the `Result` object can consist of a string, a number, or a Boolean value. One of the advantages of `Result` objects is that you can keep track of information about the running of tools. This includes not only the output, but also messages and parameters.

For example, in the following code, a geoprocessing tool is run, and the output is returned as a `Result` object:

```
import arcpy
arcpy.env.workspace = "C:/Data"
mycount = arcpy.GetCount_management("streams.shp")
print(mycount)
```

This code displays the string representation of the `Result` object—for example:

```
3153
```

When the output of a tool consists of a feature class, the `Result` object includes the path to the dataset. For example, the following code runs the Clip tool:

```
import arcpy
arcpy.env.workspace = "C:/Data"
myresult = arcpy.Clip_analysis("streams.shp", "study.shp", 
                               "result.shp")
print(myresult)
```

Running the code displays the string representation of the path to the output dataset:

```
C:/Data/result.shp
```

The `Result` object can be used as an input to another function. For example, in the following code, a feature class is buffered using the Buffer tool. The output polygon feature class is returned as an object, and the object is used as the input to the Get Count tool, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
buffer = arcpy.Buffer_analysis("str", "str_buf", "100 METERS")
count = arcpy.GetCount_management(buffer)
print(count)
```

You can probably see where this is going. You can create a series of geoprocessing operations, the same as in ModelBuilder, and only the final desired output is returned to the application that called the script.

The `Result` object also has properties and methods, as illustrated next, whereas section 5.12 covers methods related to messages.

Although many tools have only a single output, some tools have multiple outputs. The `getOutput()` method of the `Result` object can obtain a specific output by using an index number, as follows:

```
count = arcpy.GetCount_management(buffer).getOutput(0)
```

The outputs are also indexed, so you can also use an index number directly to obtain a specific result:

```
count = arcpy.GetCount_management(buffer)[0]
```

## 5.7 Working with toolboxes

When ArcPy is imported into Python, all the system toolboxes are available. When custom tools are created and stored in a custom toolbox, these tools can be accessed in Python only by importing the custom toolbox. Therefore, even if a custom toolbox has been added to a project in ArcGIS Pro, Python is not aware of this toolbox until it is imported. Importing is accomplished using the `arcpy.ImportToolbox()` function. The following code illustrates how to import a toolbox:

```
import arcpy
arcpy.ImportToolbox("C:/Data/sampletools.atbx")
```

Notice that the `ImportToolbox()` function references the actual file on disk—that is, the toolbox (.atbx) file, not the name of the toolbox.

After importing a toolbox, the syntax for accessing a tool in Python is

```
arcpy.<toolname>_<toolboxalias>
```

This syntax is the same as for accessing tools from system toolboxes. ArcPy depends on toolbox aliases to access and run the correct tool. System toolboxes have well-defined aliases, but this may not be the case for custom toolboxes. The alias of a toolbox is different from both the name (which is the file name of the .atbx file) and the label (which is the display name of the toolbox). Whereas a toolbox is given an alias by default (e.g., NewToolbox), it is good practice to always define a custom toolbox alias together with the tool name and label. However, if a toolbox alias is not defined, a temporary alias can be set as the second parameter of the `ImportToolbox()` function, as follows:

```
arcpy.ImportToolbox("sampletools.atbx", mytools)
```

Once the alias is set, tools in the toolbox can be accessed using Python. For example, if the sampletools.atbx file contains a tool named MyModel, the syntax to access this tool is

```
arcpy.MyModel_mytools(<parameters>)
```

Or alternatively:

```
arcpy.mytools.MyModel(<parameters>)
```

The `ImportToolbox()` function also adds geoprocessing services from an internet or local server—for example, using an ArcGIS Server connection (.ags) file.

Although ArcPy provides access to all the geoprocessing tools in ArcGIS Pro, the tools that are available depend on the license level (Basic, Standard, or Advanced) and whether any extensions are available. In addition, custom toolboxes may be installed, which adds new tools.

Once a tool is identified, the tool’s syntax can be accessed using Python’s built-in `help()` function. For example, the following code prints the syntax of the Clip tool:

```
print(help(arcpy.Clip_analysis))
```

Although accessing the syntax directly from within Python is helpful, it is recommended to view the online help for a tool because the help provides an explanation of the tool and its parameters, as well as Python code examples.

## 5.8 Using functions

A <dfn id="PythonScr-5.xhtml_function" class="calibre20">function</dfn> in Python performs a specific task. Nearly all geoprocessing tools in ArcGIS Pro are provided as functions in ArcPy. In addition, ArcPy provides several functions that are not tools. Functions can list datasets, retrieve properties of a dataset, check for the existence of data, validate names of datasets, and perform many other useful tasks. These functions are designed for Python workflows, and therefore are available only in ArcPy and not as tools in ArcGIS Pro. These functions are sometimes referred to as <dfn id="PythonScr-5.xhtml_nontool_function" class="calibre20">nontool functions</dfn>. To summarize, nearly all geoprocessing tools in ArcGIS Pro are functions in ArcPy, but not all ArcPy functions are geoprocessing tools in ArcGIS Pro.

The general form of a function is like that of a tool. A function has parameters (also referred to as arguments), which can be required or optional. A function returns values. These values can be a path to a dataset, a string, a number, a Boolean value, or a geoprocessing object.

The syntax of a function in ArcPy is the same as for tools:

```
arcpy.<functionname>(<arguments>)
```

For example, the following code determines whether a dataset exists, and then prints either `True` or `False`:

```
import arcpy
print(arcpy.Exists("C:/Data/streams.shp"))
```

The `arcpy.Exists()` function returns a Boolean value. Other functions return other types of values, including strings and numbers.

ArcPy functions can be divided into the following categories:

*   ArcGIS Online/Portal
*   Cursor
*   Data store
*   Describing data
*   Environment
*   Field
*   General
*   General data
*   Geodatabase administration
*   Geometry
*   Licensing and installation
*   Listing data
*   Logging
*   Message and error handling
*   Parameter
*   Progress dialog
*   Publishing
*   Raster
*   Spatial reference and transformation
*   Tool and toolbox

These categories are created primarily to provide a logical organization of the functions, but the names of these categories do not appear in Python syntax. Unlike tools, these functions are always called directly, without reference to the category. ArcGIS Pro help provides a complete list of ArcPy functions and a detailed description of each. Later chapters revisit several of these functions.

Technically speaking, nearly all geoprocessing tools are functions in ArcPy, and they are accessed like any other Python function. To avoid confusion, ArcPy functions are divided into tool functions and nontool functions, with several important distinctions between the two:

*   The documentation is in different sections of ArcGIS Pro help. Tools are documented under Tool Reference. The documentation can also be obtained from the tool dialog box when running a tool in ArcGIS Pro. Nontool functions are documented only in the ArcPy documentation under the Python tab on the ArcGIS Pro help pages.
*   Tools are licensed by license level (Basic, Standard, and Advanced) and by extension (3D Analyst, Network Analyst, Spatial Analyst, and more). The Tool Reference indicates the license level that is required for each tool. Nontool functions, on the other hand, are not licensed separately. All ArcPy nontool functions are available for use in ArcPy, independent of the license level.
*   Tools produce geoprocessing messages, which can be accessed through a variety of functions. Nontool functions do not produce these messages.
*   Calling tools requires the use of the toolbox alias or the module name, whereas nontool functions do not.

Later chapters explore many of these nontool functions.

## 5.9 Using classes for tool parameters

Many tool parameters are straightforward—for example, feature classes, field names, and numerical values. They are relatively easy to work with and often can be specified using a simple string value. Some tool parameters, however, are more complex—for example, using a coordinate system as a parameter, or a reclassification table when working with raster data. This is one scenario in which <dfn id="PythonScr-5.xhtml_class" class="calibre20">classes</dfn> come into play. ArcPy classes are often used as shortcuts for tool parameters that would otherwise have a more complicated equivalent. Classes can be used to create objects, and once the object is created, its <dfn id="PythonScr-5.xhtml_property" class="calibre20">properties</dfn> and <dfn id="PythonScr-5.xhtml_method" class="calibre20">methods</dfn> can be used.

Consider the example of the ArcPy `env` class used earlier in this chapter. Environments are exposed as properties of the `env` class. For example, `workspace` is a property of the `env` class, so the syntax becomes `env.workspace`.

The syntax for setting the property of a class in ArcPy is

```
arcpy.<classname>.<property> = <value>
```

As discussed earlier, the code to set the current workspace is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

Another frequently used ArcPy class is the `SpatialReference` class. This class has several properties, including the coordinate system parameters. To work with these properties, however, the class must first be <dfn id="PythonScr-5.xhtml_instantiated" class="calibre20">instantiated</dfn>, which means having an object created. A class is like a blueprint for <dfn id="PythonScr-5.xhtml_object" class="calibre20">objects</dfn>, and you can create an object based on the blueprint using an <dfn id="PythonScr-5.xhtml_instance" class="calibre20">instance</dfn> of the class. The syntax for a new instance of a class is

```
arcpy.<classname>(parameters)
```

For example, the code to create a new instance of the `arcpy.SpatialReference` class is as follows:

```
import arcpy	
prjfile = "C:/Data/myprojection.prj"
spatialref = arcpy.SpatialReference(prjfile)
```

In this example, `SpatialReference` is the class that creates a `SpatialReference` object called `spatialref` by reading an existing projection (.prj) file. The actual .prj file already exists on disk and is used to create the object, or instance of the class. In this example, `SpatialReference` is the name of the ArcPy class, and there is only one correct way to write it. The variable name spatialref, on the other hand, is chosen by the author of the script, and any other meaningful name could be used—e.g., sr or my_spref.

Once the object is created, you can work with the properties of the object. For example, in the case of the `SpatialReference` class, you can work with any of the specific parameters that define a spatial reference file, such as the coordinate system parameters, tolerances, and domains. For example, the following code creates a spatial reference object based on an existing .prj file, and then uses the `name` property to get the name of the spatial reference, as follows:

```
import arcpy	
prjfile = "C:/Data/streams.prj"
spatialref = arcpy.SpatialReference(prjfile)
print(spatialref.name)
```

Running the code prints the name of the spatial reference—for example:

```
NAD_1983_StatePlane_Florida_East_FIPS_0901_Feet
```

Classes are often used to avoid using long and complicated strings. A good example is using classes for complex tool parameters. Most tool parameters are defined using simple strings, including dataset names, paths, keywords, field names, and others. However, some parameters are harder to define by simple strings because the parameters require more properties. For example, think of the coordinate system of a feature class. For a shapefile, it is stored in a .prj file—a regular text file with the file extension .prj. Opening a .prj file in Notepad looks something like the example in the figure.

![A .prj file in Notepad.](OEBPS/image/ch05_fig002.jpg)

Working with this type of string can be a bit cumbersome. It would be much easier if you could refer to it simply by using the name of the coordinate system or referencing the .prj file that contains the string value. Working with the `SpatialReference` class is the way to accomplish this task.

For example, a `SpatialReference` object can be created and used to define the output coordinate system of a new feature class. The new feature class is created using the Create Feature Class tool. The syntax of the Create Feature Class tool is as follows:

```
CreateFeatureclass(out_path, out_name, {geometry_type}, 
                   {template}, {has_m}, {has_z}, 
                   {spatial_reference}, {config_keyword}, 
                   {spatial_grid_1}, {spatial_grid_2}, 
                   {spatial_grid_3}, {out_alias}, {oid_type})
```

The following code creates a spatial reference object and uses it to define the output coordinate system of a new (empty) feature class:

```
import arcpy
out_path = "C:/Data"
out_name = "lines.shp"
prjfile = "C:/Data/streams.prj"
spatialref = arcpy.SpatialReference(prjfile)
arcpy.CreateFeatureclass_management(out_path, out_name, 
                                    "POLYLINE", "", "", "", 
                                    spatialref)
```

Using the `SpatialReference` object is a lot easier than trying to work with the actual string value contained in the .prj file.

## 5.10 Working with coordinate systems

The previous section used an existing .prj file to create a `SpatialReference` object. This approach is somewhat unique to shapefiles, because shapefiles store their coordinate system in a separate file. For example, a shapefile called rivers consists of several files, and one of them is rivers.prj. Other spatial data formats do not store their spatial reference information in a separate file, and therefore another approach is needed.

The first alternative is to use the `arcpy.Describe()` or `arcpy.da.Describe()` function. This approach can be used to determine the spatial reference information for any dataset, including feature classes, raster datasets, TINs, and so on. The use of these functions is covered in detail in chapter 6.

The second alternative is to use the name of the coordinate system. For example, the code for using the name of the earlier example is as follows:

```
sr = arcpy.SpatialReference("NAD 1983 StatePlane Texas Central FIPS 
                            4203 (US Feet)")
```

The projection name used as the input parameter for the `SpatialReference` class and the `name` property are not identical, which can be a source of confusion. Consider the following example:

```
import arcpy
sr = arcpy.SpatialReference("Hawaii Albers Equal Area Conic")
print(sr.name)
```

The result is

```
Hawaii_Albers_Equal_Area_Conic
```

Spaces in the projection name are replaced by underscores (_) in the `name` property. This is the most common difference, but some coordinate systems have additional differences. Consider the following example:

```
import arcpy
sr = arcpy.SpatialReference("NAD 1983 HARN Florida GDL Albers 
                            (Meters)")
print(sr.name)
```

The name property does not include the units:

```
NAD_1983_HARN_Florida_GDL_Albers
```

Another common issue is the use of alternative writing styles. For example, the projection name “UTM Zone 10N NAD1983” produces an error because the only recognized name is “NAD 1983 UTM Zone 10N,” even though both styles are used in typical metadata documents. These subtle differences make using the projection name prone to error. To overcome some of these challenges, the `arcpy.ListSpatialReferences()` function can search for the correct projection name, as explained at the end of this section.

The third alternative is to use the <dfn id="PythonScr-5.xhtml_factory_code" class="calibre20">factory code</dfn> instead of the name. This code is also referred to as the <dfn id="PythonScr-5.xhtml_well-known_ID_(WKID)" class="calibre20">well-known ID (WKID)</dfn>. The code for the same coordinate system used in the earlier example is

```
sr = arcpy.SpatialReference(2277)
```

To illustrate how this works, the following example uses the WKID of a coordinate system, and then prints the name for confirmation, whether the coordinate system is projected or geographic, and what the linear units are. The code is as follows:

```
import arcpy
sr = arcpy.SpatialReference(2277)
print(sr.name)
print(sr.type)
print(sr.linearUnitName)
```

The result is as follows:

```
NAD_1983_StatePlane_Texas_Central_FIPS_4203_Feet
Projected
Foot_US
```

Although it may initially appear counterintuitive to remember a unique ID number for a coordinate system, in many GIS workflows you end up working with only a handful of unique coordinate systems. Having access to these WKID values will come in handy and make your code a lot shorter than working with the full names.

Instead of manually looking up the WKID value for a coordinate system, you can also use the `factoryCode` property of the `SpatialReference` class, as follows:

```
import arcpy	
prjfile = "C:/Data/bike_routes.prj"
sr= arcpy.SpatialReference(prjfile)
print(sr.factoryCode)
```

This code prints the WKID value:

```
2277
```

Finally, you can create a `SpatialReference` object using a <dfn id="PythonScr-5.xhtml_well-known_text_(WKT)" class="calibre20">well-known text</dfn> string, or <dfn id="PythonScr-5.xhtml_WKT" class="calibre20">WKT</dfn> file. This format was originally developed by the Open Geospatial Consortium (OGC). WKT files are widely used in the open-source geospatial community, so it allows you to exchange coordinate system information between open-source software and ArcPy in your scripts. Code examples are provided in the documentation of the `SpatialReference` class.

To facilitate identifying the correct spatial reference names, use the `ListSpatialReferences()` function to search through all valid names. The general syntax of this function is

```
arcpy.ListSpatialReferences({wild_card}, {spatial_reference_type})
```

The wildcard makes it possible to search by name, whereas the spatial reference type filters the results by type—i.e., GCS for geographic coordinate systems and PCS for projected coordinate systems. For example, the following code prints all the spatial reference names that have Hawaii in their name and are projected:

```
import arcpy
srs_hawaii = arcpy.ListSpatialReferences("*Hawaii*", "PCS")
for sr in srs_hawaii:
    print(sr)
```

The result prints the names of several dozen coordinate systems for Hawaii. The first line of the results is as follows:

```
Projected Coordinate Systems/Continental/North America/Hawaii Albers Equal Area Conic
```

Qualifying information about each spatial reference is included, separated by forward slashes. This structure reflects how you navigate to a specific spatial reference in ArcGIS Pro.

To narrow your search, you can create multiple lists and determine the elements common to both. This is easily accomplished using sets, which have more options for manipulation. For example, the following code prints a list of all the spatial reference names in Florida that use the state plane coordinate system (SPCS) with units in feet:

```
import arcpy
srs_fl = arcpy.ListSpatialReferences("*Florida*")
srs_sp = arcpy.ListSpatialReferences("*State Plane*")
srs_ft = arcpy.ListSpatialReferences("*Feet*")
srs = set(srs_fl) & set(srs_sp) & set(srs_ft)
for sr in srs:
    print(sr)
```

The script creates three lists, each using a different wildcard. These lists are converted to a set, and the elements common to all three sets are obtained using the bitwise AND operator (`&`).

Once the correct spatial reference name is identified, it can be used as the parameter of the `SpatialReference` class.

Working with spatial reference information is a critical aspect of most geoprocessing scripts. Thus, for commonly used datasets, it is useful to have the exact name or factory code readily available.

## 5.11 Using environments

Environments are essentially hidden parameters that influence how a tool runs. You have already seen how to set environments in Python using the `env` class. This section covers these settings in more detail because environments are fundamental to controlling geoprocessing workflows.

Environments are exposed as properties of the `env` class. These properties retrieve the current values or set them. Each property has a name and a label. The labels are displayed in the Environments dialog box in ArcGIS Pro, but Python works with names only. The syntax for accessing the properties from the environment class is

```
arcpy.env.<property>
```

For example, to set the current workspace, use the following code:

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

The `env` class has many other properties. A complete list can be found in the ArcPy documentation. Some important properties include the extent, output coordinate system, scratch workspace, and XY domain. Some properties are specific either to feature classes or raster datasets. For example, cell size, compression, and mask are used for raster datasets only. The following code sets the cell size to 30:

```
import arcpy
arcpy.env.cellSize = 30
```

This code means that any output rasters created by geoprocessing tools will be created using a cell size of 30, regardless of the cell size of the input rasters. The unit is set by the coordinate system for outputs, another environment.

The properties of the `env` class not only specify environments for running geoprocessing tools but can also be used to retrieve their current values. For example, the following code retrieves the current settings for XY tolerance:

```
import arcpy
print(arcpy.env.XYTolerance)
```

Running the code prints the current value of the XY Tolerance parameter. The default value of `None` is printed unless the value has previously been set.

To view a complete list of all the properties of the env class, use the `dir()` function, as follows:

```
import arcpy
print(dir(arcpy.env))
```

The result is

```
['MDomain', 'MResolution', 'MTolerance', ...]
```

One additional environment is of special interest. You may recall from chapter 3 that the geoprocessing options include the option to allow geoprocessing tools to overwrite existing datasets. In ArcGIS Pro, this option is not part of the Environments dialog box but is a separate entry in the Options dialog box for the project under Geoprocessing. In ArcPy, overwriting is a property of the `env` class. The default value of this `overwriteOutput` property is `False`. The following code sets the value to `True`:

```
import arcpy
arcpy.env.overwriteOutput = True
```

When testing code, it is common to set this property in your script because it allows you to overwrite output from earlier runs of the same script without manually deleting the files or renaming the outputs.

## 5.12 Working with tool messages

When tools are run, messages are written about the tool’s success or failure of completion. Communication between tools and users is accomplished using messages. Typical information in these messages consists of the following:

*   The exact time when running the tool started and ended
*   Information about the progress in running the tool (information messages)
*   Warnings of potential problems in running the tool (warning messages)
*   Any errors that prevented the tool from completing (error messages)

When a tool is run from within ArcGIS Pro, these geoprocessing messages can be accessed by clicking the View Details link at the bottom of a tool dialog box when the tool is finished running. The following figure shows an example of a completed tool.

![View Details shows Buffer tool completed.](OEBPS/image/ch05_fig003.jpg)

When you click View Details, the dialog box that pops up includes details about the parameters and environments, as well as any messages, errors, or warnings.

![Tool completed with no errors or warnings.](OEBPS/image/ch05_fig004.jpg)

Messages also appear in the History pane. You can view this pane by using the Open History link at the bottom of a completed tool dialog box, or by opening the History pane from the Analysis tab. A typical history after a tool is run is shown in the example in the figure. Hovering over or clicking on the tool that has been run brings up the same pop-up window as the View Details link on the tool dialog box.

![History pane for running the Buffer tool.](OEBPS/image/ch05_fig005.jpg)

When a tool is run from the Python window in ArcGIS Pro, error messages are printed if a situation prevented the tool from successfully completing. When a tool runs as expected, only a reference to the `Result` object prints. The example shows how the same Buffer tool is run using the Python window.

![Buffer tool that’s been run in the Python window.](OEBPS/image/ch05_fig006.jpg)

Note that, in the example, the environments are included in the code, but they could also be set at the level of the ArcGIS Pro application.

When tools are run using code in the Python window, the tool’s execution is also added to the geoprocessing history. Other than the time, however, the entries are identical, and the geoprocessing history does not show whether a tool was run using a tool dialog box or from the Python window.

![History shows the Buffer tool was run twice.](OEBPS/image/ch05_fig007.jpg)

When a stand-alone Python script is run, no entry is added to the geoprocessing history. In other words, no direct link exists between a script running in a Python editor and ArcGIS Pro. The script will run regardless of whether ArcGIS Pro is running, and there is no record in ArcGIS Pro that the script ran and executed tools.

Consider the same code as a stand-alone Python script in IDLE.

![Python script that’s been run in IDLE.](OEBPS/image/ch05_fig008.jpg)

When the script runs as expected, the only thing that happens is that the Python Shell opens at the command prompt.

![IDLE Shell opens but with little information.](OEBPS/image/ch05_fig009.jpg)

The results from running the script are not very informative. The lack of an error message suggests that the script ran successfully, but the only way to check is to open ArcGIS Pro and inspect the results. To make running stand-alone scripts more informative, you can obtain geoprocessing messages from within the script. You can print the messages, write them to a file, or query them. This can be accomplished using the `arcpy.GetMessages()` function. This code is illustrated in the figure.

![Code to get messages added to the script.](OEBPS/image/ch05_fig010.jpg)

This code prints the geoprocessing messages to the interactive interpreter, as shown in the figure.

![Geoprocessing messages printed to the interactive interpreter.](OEBPS/image/ch05_fig011.jpg)

Working with messages warrants a closer look. First, all messages have a severity property. This property is an integer with a value of 0 (information), 1 (warning), or 2 (error). Table 5.1 describes these three levels of severity in more detail.

Table 5.1 Severity level of messages

| Severity level | Description |
| --- | --- |
| severity = 0 (information message) | As the name suggests, this type of message provides information about running the tool. This includes general information such as the tool’s progress, the start and completion time of the tool, and information about the tool results. These messages are never used to indicate problems. |
| severity = 1 (warning message) | Warning messages indicate a possible problem. This could be a situation that may cause a problem during the tool’s execution or a situation in which the result may not be what you might expect. Warning messages will not prevent a tool from running, but they warrant inspection. |
| severity = 2 (error message) | Error messages indicate that a situation prevents the tool from running. Typically, this means that one or more parameter settings are invalid. |

Both warning and error messages are accompanied by a six-digit ID code. The ID codes are documented, and the description of each ID code may be helpful in identifying the causes of potential problems and how they can be dealt with.

Messages from the last tool run are maintained by ArcPy and can be retrieved using the `GetMessages()` function. This function returns a single string containing all the messages from the tool that was last run. The messages can be filtered by providing the severity argument.

The basic syntax for retrieving messages and printing them is

```
print(arcpy.GetMessages())
```

Here is an example for retrieving the messages for the Clip tool in a stand-alone script:

```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "result.shp"
arcpy.Clip_analysis(infc, clipfc, outfc)
print(arcpy.GetMessages())
```

Running the code results in a list of messages such as the following:

```
Start Time: March-19-24 6:20:51 PM
Analyzing input features...
Dissolving clip features...
Clipping input features...
Succeeded at March-19-24 6:20:51 PM (Elapsed Time: 0.45 seconds)
```

Individual messages can be retrieved using the `arcpy.GetMessage()` function. (Note that this is different from the `GetMessages()` function). This function has only one parameter, which is the index number of the message. For example, the following code retrieves the first message only:

```
print(arcpy.GetMessage(0))
```

The result is

```
Start Time: March-19-24 6:22:39 PM
```

The number of messages from the last tool run can be obtained using the `arcpy.GetMessageCount()` function. This function is particularly useful for retrieving just the last message. Since you typically will not know in advance how many messages may have resulted from running a tool, you can use the message count to retrieve the last message. The code to obtain the message count is

```
arcpy.GetMessageCount()
```

To retrieve the last message only, you would use the following:

```
count = arcpy.GetMessageCount()
print(arcpy.GetMessage(count-1))
```

The result would be as follows:

```
Succeeded at March-19-24 6:24:34 PM (Elapsed Time: 0.11 seconds)
```

In addition to getting the number of messages, you can also query the maximum severity of the messages using the `arcpy.GetMaxSeverity()` function as follows:

```
print(arcpy.GetMaxSeverity())
```

In the previous example of running the Clip tool, running the code would return the value of 0 because the only messages are information messages.

Although the `GetMessage()`, `GetMessageCount()`, and `GetMaxSeverity()` functions are useful, in practice the `GetMessages()` function is the most widely used. Messages are most important when a tool fails, and so the `GetMessages()` function is commonly used in combination with error-handling techniques.

The functions discussed thus far allow you to retrieve the messages from the last tool that was run because the messages are maintained by ArcPy. However, as soon as another tool is run, you can no longer retrieve messages from tools run previously. To retrieve messages even after multiple tools are run, you can use `Result` objects to retrieve and interpret geoprocessing tool messages. Instead of running a tool to create new output files saved to disk, the result of the geoprocessing operation is returned as an object. For example:

```
import arcpy
arcpy.env.workspace = "C:/Data"
myresult = arcpy.GetCount_management("streams.shp")
```

The `Result` class has several properties and methods. The `messageCount` property returns the number of messages, and `getMessage()` returns a specific message. For example, running the following code retrieves the number of messages, followed by the last message:

```
import arcpy
arcpy.env.workspace = "C:/Data"
result = arcpy.GetCount_management("streams.shp")
count = result.messageCount
print(result.getMessage(count-1))
```

Notice that the syntax is similar, but not identical, to using the general message functions. When using `arcpy.GetMessage()`,you are calling a function, whereas using `<object>.getMessage()`, you are retrieving the properties of an object. The `Result` class has several advantages over calling message functions, most notably that messages can be maintained after running multiple tools. The `Result` class also has several additional properties and methods, including options to count the number of outputs and the ability to work with specific outputs from a geoprocessing tool.

## 5.13 Working with licenses

Running geoprocessing tools requires an ArcGIS Pro license. This is, of course, true for running a tool from within ArcGIS Pro, but it also applies to running a stand-alone Python script that uses these tools. If a license is not available, a tool will fail and return an error message. Higher license levels provide access to a greater number of tools. For example, if you have a Basic license and attempt to run a tool that requires an Advanced license, the tool will fail to run.

A tool from an ArcGIS Pro extension, such as 3D Analyst or Spatial Analyst, requires an additional license for that extension. Therefore, if you do not have a Spatial Analyst license and attempt to run a tool that is part of the Spatial Analyst toolbox, the tool will fail to run. For example, in the following code, the Slope function from the Spatial Analyst module is called with a raster digital elevation model (DEM) as input:

```
import arcpy
arcpy.sa.Slope("C:/Data/dem", "DEGREE")
```

If no ArcGIS Spatial Analyst license is available, the following error is generated:

```
ERROR 000824: The tool is not licensed.
Failed to execute (Slope).
```

Before discussing how licenses are handled using Python, it is important to consider how ArcGIS Pro is licensed. The three types of licenses are as follows:

*   Named User license
*   Single Use license
*   Concurrent Use license

The Named User license is the default license type for ArcGIS Pro. Product types and extensions are assigned to members of an organization by an administrator. You can view the licenses from within ArcGIS Pro under Project > Licensing. The figure shows a typical example, but the product types and extensions vary between users. Licensing is controlled by requiring a user to sign in to ArcGIS Pro.

![Named User license with available Esri extensions.](OEBPS/image/ch05_fig012.jpg)

A Single Use license authorizes only a single user to use ArcGIS Pro on one computer. Once this licensing is configured, a user does not need to sign in. This type of license is not common for ArcGIS Pro.

A Concurrent Use license enables multiple users to share access to ArcGIS Pro from any computer on a network. This allows an administrator to manage the distribution of a pool of shared licenses. Once this licensing is configured, a user does not need to sign in.

When using a Named User license, which is the most common type of license for ArcGIS Pro, the product level and extensions are set by the user account, and these are available automatically from ArcPy. So, certain functions, such as `arcpy.CheckOutExtension()` and `arcpy.CheckInExtension()`, have no effect and need to be used only when using a Concurrent License.

Every geoprocessing tool that is run in Python checks to ensure that it has the proper license. To avoid having a script fail because of an unlicensed tool, you can check for licenses at the beginning of the script. Licenses for the following six products can be checked:

*   `arcview` (Basic)
*   `arceditor` (Standard)
*   `arcinfo` (Advanced)
*   `engine` (Engine Runtime)
*   `enginegeodb` (Engine Geodatabase Update)
*   `arcserver` (Server)

The product level can be set by importing the appropriate product module before importing ArcPy. For example, to set the desktop product license level to ArcGIS Desktop Basic (`arcview`), a script would start with the following code:

```
import arcview
import arcpy
```

The desktop product level cannot be set once ArcPy is imported. If a license is not explicitly set, the license is initialized based on the highest available license level the first time ArcPy is imported. In general, therefore, you do not need to set the product level in Python, and you will not see many scripts that include it.

The `arcpy.CheckProduct()` function can check whether the requested license is available. For example, the following code determines whether an ArcGIS Desktop Advanced (`arcinfo`) license is available:

```
if arcpy.CheckProduct("arcinfo") == "Available":
```

The only parameter for `CheckProduct()` is a single string, which should be one of the six product codes listed previously. It is not case sensitive, so `"arcinfo"` is the same as `"ArcInfo"`. The result of the `CheckProduct()` function is a string, which can have one of five possible values:

*   `AlreadyInitalized` (license is already set in the script)
*   `Available` (requested license is available to be set)
*   `Unavailable` (requested license is not available to be set)
*   `NotLicensed` (requested license is not valid)
*   `Failed` (system failure occurred during the request)

The `arcpy.ProductInfo()` function reports what the current product license is, as follows:

```
import arcpy
print(arcpy.ProductInfo())
```

The `ProductInfo()` function returns a string value that has the value `NotInitialized` if no license is set yet, or else it returns the current product license (e.g., `ArcInfo`).

As already mentioned, tools from an ArcGIS Pro extension, such as 3D Analyst or Spatial Analyst, require an additional license for that extension. The `arcpy.CheckExtension()` function is used to check whether a license is available. For example:

```
import arcpy
arcpy.CheckExtension("spatial")
```

License names for extensions also are not case sensitive. In addition, license names do not use spaces. As an example, the license name for the Data Reviewer extension is `DataReviewer`, which can also be written as `datareviewer`.

The `CheckExtension()` function returns a string and can have one of four possible values:

*   `Available` (requested license is available to be set)
*   `Unavailable` (requested license is not available to be set)
*   `NotLicensed` (requested license is not valid)
*   `Failed` (system failure occurred during license request)

Once the availability of a license is determined, the `CheckOutExtension()` function can obtain the license. After a script runs the tools that require the license, the `CheckInExtension()` function can return the license. For example, the following code first checks the availability of a license for 3D Analyst, and if the license is available, a license is obtained and then returned after the tool is finished running:

```
import arcpy
arcpy.env.workspace = "C:/Data"
if arcpy.CheckExtension("3D") == "Available":
    arcpy.CheckOutExtension("3D")
    arcpy.Slope_3d("dem", "slope", "DEGREES")
    arcpy.CheckInExtension("3D")
else:
    print("3D Analyst license is unavailable.")
```

The `CheckOutExtension()` function returns a string, with three possible return values: (1) `NotInitialized`, (2) `Unavailable`, and (3) `CheckedOut`. Typically, you would use the `CheckExtension()` function to first determine the availability of the license before using the `CheckOutExtension()` function. The `CheckInExtension()` function returns a string, with three possible return values: (1) `NotInitialized`, (2) `Failed`, and (3) `CheckedIn`.

The most widely used type of licensing for ArcGIS Pro is a Named User license. For this type of license, it is important in your scripts to check the availability of a license for any necessary extensions using the `CheckExtension()` function. However, if no license is available, it is not possible to check out an extension using ArcPy, and this can be addressed only by managing the user account.

## 5.14 Accessing ArcGIS Pro help

The ArcGIS Pro help pages contain a wealth of information on using ArcPy and using Python to run geoprocessing tools. The main support page for ArcGIS Pro is [https://pro.arcgis.com/en/pro-app/help](https://pro.arcgis.com/en/pro-app/help). The Python tab brings up the ArcGIS Pro Python reference, which includes the official documentation of all the functionality of ArcPy. All ArcPy functions and classes are listed and described in detail, and sample code is provided. Separate sections are included on the various modules of ArcPy, such as the data access, Image Analyst, Spatial Analyst, and mapping modules. Chapters 6, 8, and 9 cover the data access module (`arcpy.da`); chapter 10 covers the Image Analyst module (`arcpy.ia`) and the Spatial Analyst module (`arcpy.sa`); and chapter 11 covers the mapping module (`arcpy.mp`).

![The ArcGIS Pro Python reference.](OEBPS/image/ch05_fig013.jpg)

All the help pages contain sample code. For example, the help page for the `Exists()` function (Python tab > ArcPy functions > General data functions) includes a general description of the function, additional discussion on the function’s usage, and the syntax of the function with an explanation of the function’s parameters.

![Help page for the Exists() function.](OEBPS/image/ch05_fig014.jpg)

The sample code assumes familiarity with Python scripting but typically provides good examples of how a function (or class) is used. You can copy all or parts of the code and paste it into a Python editor to get a head start on your own script.

![Sample code for using the Exists() function.](OEBPS/image/ch05_fig015.jpg)

Individual geoprocessing tools also include help pages with an explanation of how the tool works, as well as the tool syntax and sample Python code. Recall that all geoprocessing tools in ArcGIS Pro are functions of ArcPy. Therefore, if you are looking for an explanation of how to use a geoprocessing tool in Python, you should look at the documentation for the tool because it is not listed under the ArcPy functions. In other words, when you browse to the Python tab and click ArcPy functions, what you see are all the nontool functions. The documentation of the tool functions can be found under the Tool Reference tab by clicking Tools. The tools here are organized by toolbox and toolset, just as they are in the Geoprocessing pane in ArcGIS Pro.

The help page for each tool can be accessed in several ways. First, from the main support page, [https://pro.arcgis.com/en/pro-app/help](https://pro.arcgis.com/en/pro-app/help), you can search using the name of the tool. A search for a term brings up a list of all the help pages of tools with that term in the name or description. This is helpful if you are not sure about the exact name of the tool. For example, a search for the term “join” will bring up the help pages for the Spatial Join, Join Features, and Join Field tools, among others. Second, from the main support page, you can navigate to the Tool Reference tab and browse to the specific tool, but this approach requires that you know the toolbox and toolset where it is located. Third, from within ArcGIS Pro, when you have a tool dialog box open, you can click the light-blue help icon (that uses the ? symbol) near the upper-right corner, which opens the help page for that tool using your default browser application.

All tool reference pages have the same structure. For example, the help page for the Clip tool in the Analysis toolbox in the Extract toolset is shown in the figure.

![Help page for the Clip tool in ArcGIS Pro.](OEBPS/image/ch05_fig016.jpg)

Following a description of the tool, the Python syntax is provided, with a detailed explanation of each parameter. The code samples are typically short but demonstrate the specific use of the tool.

## Points to remember

*   The ArcPy package provides access from Python to the geoprocessing functionality in ArcGIS Pro. ArcPy is organized in modules, functions, and classes.
*   Nearly all geoprocessing tools in ArcGIS Pro are provided as functions of ArcPy. Once ArcPy is imported into a Python script, you can run the geoprocessing tools found in the standard toolboxes that are installed with ArcGIS Pro. The syntax for running a tool is `arcpy.<toolname_toolboxalias>(<parameters>)`. The documentation for each tool provides details on the required and optional parameters needed for a tool to run. Additional nontool functions in ArcPy are available to support geoprocessing and other tasks.
*   Classes in ArcPy are used to create objects. Commonly used classes are the `env` class and the `SpatialReference` class. The syntax for setting the property of a class is `arcpy.<classname>.<property> = <value>`.
*   Messages that result from running a tool can be retrieved using message functions, including `GetMessages()`, `GetMessage()`, and `GetMaxSeverity()`. Messages can consist of information, warning, or error messages.
*   Several functions are available to check available licenses for products and extensions, to check out licenses, and to check licenses back in.
*   The help pages of ArcGIS Pro contain many examples of Python code, including the help pages for individual geoprocessing tools.

## Key terms

*   <dfn class="calibre20">[class](#PythonScr-5.xhtml_class)</dfn>
*   <dfn class="calibre20">[environment](#PythonScr-5.xhtml_environment)</dfn>
*   <dfn class="calibre20">[factory code (of a coordinate system)](#PythonScr-5.xhtml_factory_code)</dfn>
*   <dfn class="calibre20">[function](#PythonScr-5.xhtml_function)</dfn>
*   <dfn class="calibre20">[hard-coded](#PythonScr-5.xhtml_hard-coded)</dfn>
*   <dfn class="calibre20">[instance](#PythonScr-5.xhtml_instance)</dfn>
*   <dfn class="calibre20">[instantiated](#PythonScr-5.xhtml_instantiated)</dfn>
*   <dfn class="calibre20">[method](#PythonScr-5.xhtml_method)</dfn>
*   <dfn class="calibre20">[namespace](#PythonScr-5.xhtml_namespace)</dfn>
*   <dfn class="calibre20">[nontool function](#PythonScr-5.xhtml_nontool_function)</dfn>
*   <dfn class="calibre20">[object](#PythonScr-5.xhtml_object)</dfn>
*   <dfn class="calibre20">[package](#PythonScr-5.xhtml_package)</dfn>
*   <dfn class="calibre20">[property](#PythonScr-5.xhtml_property)</dfn>
*   <dfn class="calibre20">[toolbox alias](#PythonScr-5.xhtml_toolbox_alias)</dfn>
*   <dfn class="calibre20">[tool label](#PythonScr-5.xhtml_tool_label)</dfn>
*   <dfn class="calibre20">[tool name](#PythonScr-5.xhtml_tool_name)</dfn>
*   <dfn class="calibre20">[well-known ID (WKID)](#PythonScr-5.xhtml_well-known_ID_(WKID))</dfn>
*   <dfn class="calibre20">[well-known text (WKT)](#PythonScr-5.xhtml_well-known_text_(WKT))</dfn>
*   <dfn class="calibre20">[workspace](#PythonScr-5.xhtml_workspace)</dfn>

## Review questions

*   Explain the relationship between the geoprocessing tools in ArcGIS Pro and the functions in ArcPy.
*   What exactly is the difference between required and optional parameters of geoprocessing tools, and how does this impact writing code to use these tools in a script?
*   Give an example of the use of variables for parameters instead of using hard-coded values to make your code more versatile.
*   Explain some of the uses of the `Result` object.
*   Why are classes used as input parameters for geoprocessing tools?
*   Describe some of the approaches that can be used to reference the coordinate system of a dataset in a script.
*   What are some of the typical environments set in a script?
*   Which ArcPy functions are used to obtain meaningful messages from running geoprocessing tools in a script? What is each function used for?
*   Explain how ArcGIS Pro is licensed and how this impacts handling licensing when writing scripts.

# Chapter 6 Exploring spatial data

## 6.1 Introduction

This chapter describes several approaches to exploring spatial data, including checking for the existence of datasets, describing datasets, and listing datasets in a workspace. List functions are used not only to list datasets, but also to list elements such as workspaces, fields, and tables. The built-in Python functions can be used to manipulate lists. Lists are common in scripts because they make it possible to iterate over the elements to automate workflows.

## 6.2 Checking for the existence of data

To work with geoprocessing tools in ArcGIS Pro, you typically specify input datasets in the tool dialog box by choosing from a list of available layers or by browsing to the correct dataset. Tool dialog boxes have built-in mechanisms to validate tool parameters. For example, if you enter the name of a dataset that does not exist, an error message will appear next to the parameter on the tool dialog box, preventing you from running the tool. In Python scripts, however, you may need to determine whether datasets do, in fact, exist. This task can be done using the `arcpy.Exists()` function. This function returns a Boolean value of `True` or `False`, indicating whether the element exists or not. The `Exists()` function determines the existence of feature classes, tables, datasets, workspaces, layers, and other files.

The syntax of the `Exists()` function is

```
arcpy.Exists(<dataset>)
```

For example, the following code determines whether a shapefile exists:

```
import arcpy
print(arcpy.Exists("C:/Data/streams.shp"))
```

The returned value (`True` or `False`) prints to the screen.

When working with Python, you should keep two types of paths in mind:

*   <dfn id="PythonScr-6.xhtml_system_path" class="calibre20">System paths</dfn>—these are the paths recognized by the Windows operating system.
*   <dfn id="PythonScr-6.xhtml_catalog_path" class="calibre20">Catalog paths</dfn>—these are the paths that only ArcGIS Pro recognizes.

For example, C:\Data and C:\Data\streams.shp are system paths that are recognized by Windows and therefore also by Python. On the other hand, C:\Data\study.gdb\final\streets is a catalog path used in ArcGIS Pro. In this example, study.gdb is a file geodatabase, final is a feature dataset, and streets is a feature class. Such catalog paths are recognized by ArcGIS Pro, but not by Windows or Python. The existence of a system path can be determined in Python using `os.path.exists()`. However, these functions do not work with catalog paths. To work with catalog paths in Python, you must use ArcPy functions such as `Exists()`.

A few other notes pertain to catalog paths and types of geodatabases. A file geodatabase is referred to as “.gdb”—for example, study.gdb. An enterprise geodatabase is referred to as “.sde”—for example, study.sde.

Catalog paths consist of two parts: the workspace and the base name. In the preceding example, C:\Data\study.gdb\final is the workspace, and streets is the base name. System paths also contain a base name, which is the last part of the path that does not contain a slash. For example, in C:\Data\streams.shp, the base name is streams.shp. Identifying the base name is important for managing datasets, such as converting them to a different format.

Working with elements inside a geodatabase presents some challenges. For example, how does ArcPy interpret a string such as C:\Data\study.gdb\final? Is “final” interpreted as a feature class, a feature dataset, a raster, or a table? The interpretation is context specific. For example, if the string is used to set the current workspace, “final” is considered the name of a feature dataset, but if the string is used to specify an output feature class, “final” is considered the name of the feature class. The next section explains how to determine the type of element used, which takes the guessing out of the interpretation of catalog paths.

## 6.3 Describing data

Geoprocessing tools work with all types of geospatial data. Each data type has properties that control the flow of a script. ArcPy functions can determine the properties of the input feature class for a geoprocessing tool, including the feature type (point, polyline, polygon, and others). The properties of a dataset are often needed to validate tool parameters. For example, when using the Union tool, the input features parameter must consist of polygon feature classes, and other geometry types are invalid. Tool dialog boxes have built-in validation to prevent choosing feature classes that are an invalid feature type. In a Python script, you must use functions to determine the feature type of a dataset before using it in a tool.

ArcPy has two functions to describe datasets: `arcpy.Describe()` and `arcpy.da.Describe()`. The two perform the same tasks, but the functions are structured somewhat differently. Both functions are commonly used so it is good to know both.

First, the `Describe()` function is a regular function of ArcPy, like `Exists()` or `ImportToolbox()`. The `Describe()` function returns a `Describe()` object, and you can use the object to check its properties, such as the data type. The properties of the `Describe()` object are <dfn id="PythonScr-6.xhtml_dynamic" class="calibre20">dynamic</dfn>, which means that the properties available for use vary with the nature of the object being described. This behavior provides a great deal of flexibility but can also lead to confusion because you won’t know which properties are available until you determine the data type.

Second, the `da.Describe()` function is a function of the `arcpy.da` module, or data access module. In addition to describing data, this ArcPy module is used for editing tasks and as support for database workflows, such as versioning, replicas, domains, and subtypes. Later chapters use the data access module for other tasks, but in this chapter the focus is on describing data. The `da.Describe()` function returns the same information as the `Describe()` function but in the form of a dictionary. The differences between these two functions are discussed in more detail, including several code examples to illustrate.

The syntax to describe a dataset using the `Describe()` function is

```
arcpy.Describe(<input dataset>, {datatype})
```

Running the code returns a `Describe` object that contains the properties of the dataset. These properties can be accessed using the `<object>.<property>` notation. For example, the following code describes a shapefile and then prints the geometry shape type:

```
import arcpy
desc = arcpy.Describe("C:/Data/streams.shp")
print(desc.shapeType)
```

For a polyline shapefile, the result is `Polyline`. In this example, `desc` is the `Describe` object returned by the function, and `shapeType` is a property of the object.

The same task can be accomplished using the `da.Describe()` function. The syntax for this function is

```
arcpy.da.Describe(<input dataset>, {datatype})
```

Running the code returns a dictionary with items that describe the input dataset. A Python dictionary consists of pairs of keys and their corresponding values. The keys in the dictionary correspond to the properties of the `Describe` object returned by the `Describe()` function. In other words, the dictionary contains the same information as the object, but instead of properties and their values, the dictionary uses keys and their corresponding values.

For example, the following code accomplishes the same task as the previous script but this time using the `da.Describe()` function:

```
import arcpy
desc = arcpy.da.Describe("C:/Data/streams.shp")
print(desc["shapeType"])
```

The printed result is the same—i.e., `Polyline`. The code is a bit different because the `da.Describe()` function returns a dictionary. In this dictionary, `shapeType` is the key, and `Polyline` is the corresponding value.

Despite the differences in syntax, both functions accomplish the same task. The `da.Describe()` function is a more recent addition to the functionality of ArcPy. Therefore, you will see the `Describe()` function used more widely. For new scripts, however, you are encouraged to use the `da.Describe()` function. Although the use of the `Describe()` function is faster than the `da.Describe()` function, the latter is more transparent because the keys are readily available.

You may have noticed that both functions have `datatype` as an optional parameter. This parameter can be used when naming conflicts exist. Consider the earlier example of a catalog path called C:\Data\study.gdb\final. If you know that “final” is a feature dataset and not a feature class or raster, you can specify the data type as a parameter to avoid any confusion.

Both the `Describe()` function and the `da.Describe()` function can be used on various datasets, including geodatabase feature classes, shapefiles, rasters, and tables. For both functions, the results are dynamic. In the case of the `Describe()` function, the properties of the object are dynamic, whereas in the case of the `da.Describe()` function, the keys of the dictionary are dynamic. Being dynamic means that the properties or keys available depend on the data type being described.

Because so many properties exist, they are organized into a series of property groups. This grouping does not affect the syntax—the name of the property group does not appear in the syntax—but it provides a logical organization of all the properties.

One important property group is `FeatureClass`. It includes the `shapeType` property used in the preceding example code. The `FeatureClass` properties provide access to the `FeatureClass` data type, which can be a geodatabase, shapefile, or other type of feature class.

In many cases, you must access the properties to specify tool parameters correctly. For example, the following code determines the geometry shape type of features, and the Clip tool is run only if the shape type is a polygon:

```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "streams_clip.shp"
desc = arcpy.da.Describe(clipfc)
type = desc["shapeType"]
if type == "Polygon":
    arcpy.Clip_analysis(infc, clipfc, outfc)
else:
    print("The clip features are not polygons.")
```

Code can often be shortened. For example, lines 6, 7, and 8 in the script can be replaced by the following line:

```
if arcpy.da.Describe(clipfc)["shapeType"] == "Polygon":
```

Although this code is a lot shorter, it is also somewhat more difficult to read, so it is good practice to break your code into smaller, easier-to-follow steps. In addition, you may need the intermediate steps. For example, if you must access additional properties, you may benefit from assigning the dictionary to a variable so you can use it again later in the same script without having to use `da.Describe()` again.

There are many other useful property groups, including the `Dataset` properties. This property group includes properties such as the type of dataset and the spatial reference. The following code describes a shapefile and prints the type of dataset and the name of the spatial reference:

```
import arcpy
fc = "C:/Data/streams.shp"
desc = arcpy.da.Describe(fc)
sr = desc["spatialReference"]
print("Dataset type: " + desc["shapeType"])
print("Spatial reference: " + sr.name)
```

In the case of a shapefile named streams.shp, the dataset type is a feature class. However, in many cases the dataset type is not so obvious. The following code determines the dataset type of an element inside a geodatabase:

```
import arcpy
element = "C:/Data/study.gdb/final"
desc = arcpy.da.Describe(element)
print("Dataset type: " + desc["datasetType"])
```

Determining the data type can be important because elements inside a geodatabase do not have file extensions. An element named “final” could be a feature class, a feature dataset, a geodatabase table, or any other valid data type. There are numerous valid dataset types, including `FeatureClass`, `FeatureDataset`, `RasterBand`, `RasterDataset`, and `Table`. The ArcGIS Pro help pages for the `Describe()` and `da.Describe()` functions contain a complete list of valid dataset types.

The two functions to describe datasets also access many other relevant properties. These properties include the file path, catalog path, name, file name, and base name. Running the following code prints several of these properties:

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
element = "roads"
desc = arcpy.da.Describe(element)
print("Data type: " + desc["dataType"])
print("File path: " + desc["path"])
print("Catalog path: " + desc["catalogPath"])
print("File name: " + desc["file"])
print("Base name: " + desc["baseName"])
print("Name: " + desc["name"])
```

The result is as follows:

```
Data type: FeatureClass
File path: C:/Data/study.gdb
Catalog path: C:/Data/study.gdb/roads
File name: roads
Base name: roads
Name: roads
```

Paths and names can be confusing, so these properties can be used to confirm their values, especially for elements inside a geodatabase because they do not have a file extension. Chapter 10 provides additional examples of using the `Describe()` and `da.Describe()` functions on rasters.

## 6.4 Listing data

Batch processing, running a single tool multiple times using different parameters, is one of the primary reasons for developing geoprocessing scripts. In chapter 3, you saw several ways to use batch processing, including the option to run tools in batch mode. However, using batch mode has limitations, and scripting provides a more powerful and flexible framework for batch processing.

One of the key tasks in batch processing is to make an inventory of the available data so a script can iterate over the data during processing. ArcPy includes several functions to inventory data. These functions return a list, which consists of a list of items. A list can contain any type of data, but strings are the most common type when working with ArcPy’s list functions.

The principle behind using a list is that a script can loop through the values in the list to work with each one individually. Working with a list in Python typically requires a `for` loop. The ArcPy list functions include `ListFields()`, `ListIndexes()`, `ListDatasets()`, `ListFeatureClasses()`, `ListFiles()`, `ListRasters()`, `ListTables()`, `ListWorkspaces()`, and `ListVersions()`.

The parameters of these functions are similar. Some functions require an input dataset because the items of interest are located within a dataset or object. Other functions do not require a dataset because the items of interest are located within the current workspace. A workspace is required because you cannot pass a path to these functions. All functions have a wildcard parameter (`*`), which defines a name filter. A <dfn id="PythonScr-6.xhtml_wildcard" class="calibre20">wildcard</dfn> is a symbol that represents one or more characters. In the context of the ArcPy list functions, the wildcard is used to list only the elements that meet a specific criterion based on their name.

One of the most widely used list functions is the `arcpy.ListFeatureClasses()` function, which returns a list of feature classes in the current workspace. The syntax of the function is as follows:

```
arcpy.ListFeatureClasses({wild_card}, {feature_type}, 
                         {feature_dataset})
```

This function has three parameters, all of which are optional. These parameters make it possible to limit the list by name, feature type, or feature dataset. For example, the following code returns a list of all feature classes in the current workspace, without setting any of the optional parameters:

```
import arcpy
arcpy.env.workspace = "C:/Data"
fclist = arcpy.ListFeatureClasses()
```

All the list functions return a list. To confirm the contents of a list, you can print the values using a statement such as the following:

```
print(fclist)
```

A printed list of feature classes follows— for example:

```
['floodzone.shp', 'roads.shp', 'streams.shp', 'wetlands.shp', 'zipcodes.shp']
```

A Python list of elements is surrounded by brackets [ ], and the elements are separated by commas. In the case of a list of feature classes, the elements are strings representing the names of feature classes.

The wildcard limits the list by name. For example, the following code creates a list of all feature classes in the current workspace that start with the letter *w*:

```
fclist = arcpy.ListFeatureClasses("w*")
```

The second parameter in the `ListFeatureClasses()` function is the feature type. This parameter restricts the list to match certain data properties, such as point feature classes only. For example, the following code creates a list of all the point feature classes in the current workspace:

```
fclist = arcpy.ListFeatureClasses("", "point")
```

Notice the use of an empty string (`""`) for the wildcard. Parameters must be entered in the order defined by the syntax and cannot be skipped unless you specifically refer to them by name. Using `"*"` provides the same result for this parameter as an empty string. Valid feature types include annotation, arc, dimension, edge, junction, label, line, multipatch, node, point, polygon, polyline, region, route, and tic. Several of these feature types represent legacy types associated with coverages, which are no longer supported in ArcGIS Pro.

To create a list of raster datasets in the current workspace, use the `arcpy.ListRasters()` function. The syntax is close to that of the `ListFeatureClasses()` function:

```
arcpy.ListRasters({wild_card}, {raster_type})
```

The two parameters are optional and allow you to restrict the list by name or type. The following code creates a list of all raster datasets in the current workspace:

```
import arcpy
arcpy.env.workspace = "C:/Data"
rasterlist = arcpy.ListRasters()
```

To restrict the list to all rasters that are TIFF images, specify the raster type parameter as follows:

```
rasterlist = arcpy.ListRasters("", "TIF")
```

The raster type parameter should be specified as the file extension, not the generic name of the format. For example, a TIFF file has the file extension .tif, so `"TIF"` is the correct syntax. Similarly, a JPEG file has the file extension .jpg, so `"JPG"` is the correct syntax. The syntax for raster data types is not case sensitive, so both `"TIF"` and `"``tif"` are correct. Also note that the Esri GRID format does not have a file extension, and the proper syntax for this format is `"GRID"` (also not case sensitive). Valid raster data types consist of `BMP`, `GIF`, `IMG`, `JP2`, `JPG`, `PNG`, `TIF`, and `GRID`.

Another commonly used list function is `arcpy.ListFields()`. This function lists the fields in a feature class or table for a specified dataset. The syntax is

```
arcpy.ListFields(dataset, {wild_card}, {field_type})
```

The `ListFields()` function has three parameters, of which only the first one (dataset) is required. The dataset is the feature class or table whose fields will be returned as values in a list. For example, the following code creates a list of all the fields in a shapefile:

```
import arcpy
arcpy.env.workspace = "C:/Data"
fieldlist = arcpy.ListFields("roads.shp")
```

The two optional parameters allow you to restrict the list by name or field type. The following code creates a list of all the fields in a shapefile that are integers:

```
fieldlist = arcpy.ListFields("roads.shp", "", "Integer")
```

Valid field types include `BLOB` (binary large object), `Date`, `Double`, `Geometry`, `GlobalID`, `GUID`, `Integer`, `OID`, `Raster`, `Single`, `SmallInteger`, and `String`. Field types are written as strings and are not case sensitive.

Note that the names of the field types used by the `ListFields()` function are not identical to those used in the ArcGIS Pro application. The type `Integer` is referred to as Long; `Single` is referred to as Float; `SmallInteger` is referred to as Short; and `String` is referred to as Text. This naming can be a source of confusion because the `arcpy.AddField()` function is consistent with the terminology of the ArcGIS Pro application. When adding a field using the `AddField()` function, the previous field types are referred to as `LONG`, `FLOAT`, `SHORT`, and `TEXT`, respectively.

The `ListFields()` function returns a list of `Field` objects. By contrast, most of the other list functions return a list of strings. A `Field` object represents a column in a table. `Field` object properties include the `name`, `alias`, `type`, and `length`. The next section includes an example of using these properties. Note that the `type` property uses the same field types as the `ListFields()` function—i.e., a long integer is referred to as an `Integer` and so on.

Another useful list function is `arcpy.ListFiles()`. This function returns a list of all the files in a workspace. The general syntax of the `ListFiles()` function is

```
arcpy.ListFiles({wild_card})
```

The only parameter is an optional wildcard to limit the results. The `ListFiles()` function is similar to opening the folder of interest in a file manager application such as Windows Explorer. This is slightly different from viewing files in the Catalog pane in ArcGIS Pro. Consider the following example of the Catalog view of a folder called Greenway.

![Catalog view of a folder called Greenway with several files in the root folder as well as a Project subfolder.](OEBPS/image/ch06_fig001.jpg)

The folder C:\Greenway contains various subfolders, as well as a file geodatabase (.gdb), a Microsoft Excel file (.xlsx), a toolbox file (.tbx), a shapefile (.shp), and several CSV files (.csv). The code to use the `ListFiles()` function on this folder is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Testing/Demo/Greenway"
for file in arcpy.ListFiles():
    print(file)
```

The result prints as follows:

```
datasheet1.csv
datasheet2.csv
datasheet3.csv
Greenway.aprx
Greenway.gdb
Greenway.tbx
ImportLog
Index
parks.dbf
parks.prj
parks.sbn
parks.sbx
parks.shp
parks.shp.xml
parks.shx
Project
Report.docx
survey_results.xlsx
```

The results illustrate a few things about the `ListFiles()` function. First, subfolders are included, but the contents inside those folders are not. For example, the shapefiles inside the Project folder are not on the list of files. Second, file geodatabases are included, but their contents are not. For example, the feature classes inside the Greenway.gdb file are not on the list. Third, individual shapefiles consist of multiple files with the same base name and different file extensions. The `ListFiles()` function lists all those files separately, which consist of only a single shapefile entry in the Catalog view. And finally, some files are not shown in the Catalog view in ArcGIS Pro, but they are listed. These files include the Microsoft Word document called Report.docx.

These results indicate that the `ListFiles()` function takes a file management perspective and does not consider the nature of the underlying data. When working with spatial data formats, such as shapefiles and geodatabases, it is therefore recommended to use other ArcPy list functions, including `ListFeatureClasses()`, `ListWorkspaces()`, `ListDatasets()`, and so on.

The `ListFiles()` function commonly is used to list stand-alone files that are not spatial datasets, including CSV files, Microsoft Excel files, and plain text files (.txt). For example, the following example code creates a list of only the CSV files in a workspace:

```
import arcpy
arcpy.env.workspace = "C:/Testing/Demo/Greenway"
for file in arcpy.ListFiles("*.csv"):
    print(file)
```

The result prints as follows:

```
datasheet1.csv
datasheet2.csv
datasheet3.csv
```

Instead of printing the file names, a typical GIS workflow uses the list of CSV files to do something more meaningful, such as copying the data from each CSV file to a geodatabase table or using the data in each CSV file to create new features. Chapter 8 revisits these examples.

## 6.5 Workspaces and listing data

When working with ArcPy’s list functions, it is critical to be aware of the workspace used and what workspaces mean in the context of spatial data formats. Consider a scenario in which you have a folder that contains both shapefiles and a file geodatabase with multiple feature classes.

![Catalog view of a folder called MyData](OEBPS/image/ch06_fig002.jpg)

<details id="15"><summary>Description</summary>

MyData folder contains a geodatabase called City.gdb, with feature classes bus_routes and bus_stops, and shapefiles called facilities.shp, parks.shp, and roads.shp in the root folder.</details> 

Consider what happens when you use the `ListFeatureClasses()` function on this folder by setting the workspace to MyData:

```
import arcpy
arcpy.env.workspace = "C:/Testing/MyData"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

The result prints as follows:

```
['facilities.shp', 'parks.shp', 'roads.shp']
```

The resulting list of feature classes includes only the shapefiles. Why are the feature classes inside the geodatabase not part of the result? The answer lies in a closer look at the use of workspaces. For example, the workspace for the shapefile parks.shp is C:\MyData. However, the workspace for the geodatabase feature class bus_routes is the geodatabase itself—i.e., C:\MyData\City.gdb. To list the geodatabase feature classes, you must specify the geodatabase as the workspace, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Testing/MyData/City.gdb"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

The result prints as follows:

```
['bus_routes', 'bus_stops']
```

Elements inside a geodatabase require a different approach from shapefiles and other stand-alone datasets because of the way “workspaces” is defined. The workspace for an element inside a geodatabase is the geodatabase itself, whereas for stand-alone datasets, the workspace is simply the root folder.

To get a better handle on workspaces, use the `arcpy.ListWorkspaces()` function. Consider a more complex folder structure, with one subfolder that contains more shapefiles and two file geodatabases.

![Catalog view of a folder called Project.](OEBPS/image/ch06_fig003.jpg)

<details id="16"><summary>Description</summary>

Project folder contains a subfolder called Shapefiles, with shapefiles called facilities.shp, parks.shp, and roads.shp; a geodatabase called City.gdb, with feature classes called bus_routes and bus_stops; a geodatabase called Water.gdb, with feature classes called monitoring, streams, and watersheds; and a shapefile called boundaries.shp in the root folder.</details> 

When the workspace in the script is set to C:\Project, the `ListFeatureClasses()` function returns only the shapefile boundaries.shp. You can use the `ListWorkspaces()` function to list the workspaces within the set workspace. The general syntax for this function is

```
arcpy.ListWorkspaces({wild_card}, {workspace_type})
```

The two parameters for this function are optional. Consider how the `ListWorkspaces()` function can be used for the more complex folder structure:

```
import arcpy
arcpy.env.workspace = "C:/Project"
wspaces = arcpy.ListWorkspaces()
print(wspaces)
```

The result prints as follows:

```
['C:/Project\\City.gdb', 'C:/Project\\Shapefiles', 
 'C:/Testing\\Water.gdb']
```

The result includes the two geodatabases and the folder that contains the shapefiles. Each of these three elements is a separate workspace within the workspace set in the script.

The `ListWorkspaces()` function recognizes five different types of workspaces:

*   ACCESS (personal geodatabases)
*   COVERAGE (coverages)
*   FILEGDB (file geodatabases)
*   FOLDER (shapefiles)
*   SDE (enterprise geodatabase)

The first two of these types are legacy workspaces for data formats that are no longer supported. The type of workspace can be set as the second parameter of the `ListWorkspaces()` function, as follows:

```
wspaces = arcpy.ListWorkspaces("", "FILEGDB")
```

The result prints as follows:

```
['C:/Project\\City.gdb', 'C:/Project\\Water.gdb']
```

This example is helpful because it allows you to list all the geodatabases in a workspace. There is no ArcPy function called `ListGeodatabases()`or similar, so you can accomplish this task by listing all file geodatabase workspaces. As an alternative, you could use the `ListFiles()` function and filter the results based on the file extension .gdb.

A few observations are in order when using the `ListWorkspaces()` function:

*   Even though personal geodatabases and coverages are supported as a type of workspace, these data formats are no longer supported in ArcGIS Pro, and their use is not encouraged.
*   The FOLDER workspace type is a bit misleading: any regular system folder that could potentially contain shapefiles or other datasets is included here, even if the folder does not contain any files. The function does not determine whether any shapefiles or other spatial datasets are present.

Working with complex folder structures includes additional challenges. Consider the following example of a folder containing multiple geodatabases and shapefiles in a subfolder structure.

![Catalog view of a more complex folder called Project.](OEBPS/image/ch06_fig004.jpg)

<details id="17"><summary>Description</summary>

Project folder contains a subfolder called Planning, with a geodatabase called Education.gdb, with feature classes called schools and units; a subfolder called Shapefiles, with shapefiles called facilities.shp, parks.shp, and roads.shp; two geodatabases called City.gdb and Water.gdb in the root folder; and a shapefile called boundaries.shp in the root folder.</details> 

In this example, a file geodatabase called Education.gdb resides in a subfolder called Planning. Consider the use of the `ListWorkspaces()` function here:

```
wspaces = arcpy.ListWorkspaces()
```

The result prints as follows:

```
['C:/Project\\City.gdb', 'C:/Project\\Planning', 
 'C:/Project\\Shapefiles', 'C:/Project\\Water.gdb']
```

The folder C:\Planning is included in the results because it is recognized as a FOLDER workspace—not because it contains spatial datasets but because it is a regular system folder. The file geodatabase Education.gdb is not recognized because it resides in a subfolder and not in the workspace set in the script.

Feature datasets inside a geodatabase provide one more complication. Consider the following geodatabase, Transportation.gdb.

![Catalog view of a geodatabase called Transportation.gdb.](OEBPS/image/ch06_fig005.jpg)

<details id="18"><summary>Description</summary>

Transportation geodatabase contains a feature dataset called Cycling, with feature classes called bike_routes and crossings; and feature classes called roads and traffic_lights in the root of the geodatabase.</details> 

When the geodatabase is set as the workspace, the function `ListFeatureClasses()` returns the two feature classes in the root of the database, roads and traffic_lights, but not the feature classes inside the feature dataset. To get at those feature classes, the feature dataset Cycling needs to be set as the workspace, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Project/Transportation.gdb/Cycling"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

The result prints as follows:

```
['bike_routes', 'crossings']
```

It is important to recognize that feature datasets can be used as a workspace, but they are not a type of workspace that is returned by the `ListWorkspaces()` function. In other words, if the workspace is set to a file geodatabase, using `ListWorkspaces()` returns an empty list. If you are specifically looking for feature datasets, use the `arcpy.ListDatasets()` function.

The general syntax of this function is

```
arcpy.ListDatasets({wild_card}, {feature_type})
```

When applied to the example geodatabase, the function returns the feature dataset, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Project/Transportation.gdb"
dsets = arcpy.ListDatasets()
print(dsets)
```

The result prints as follows:

```
['Cycling']
```

The `ListDatasets()` function can also return several other geodatabase elements, including geometric networks, networks, raster catalog, topology, and more.

By now, it should be clear that listing all the data in a folder is complicated by different data formats and subfolder structures. To facilitate working with more complex folder and file structures, you can use the `arcpy.da.Walk()` function. This is a function of the data access module, and it is specifically designed to “walk” up and down the folder and database structure.

The general syntax for the `da.Walk()` function is

```
arcpy.da.Walk(top, {topdown}, {onerror}, {followlinks}, {datatype}, 
              {type})
```

The only required argument is the top-level workspace that will be used. Optional parameters make it possible to filter the results by data type, as well as control other aspects of the function.

The result is a tuple of three for each directory or workspace that includes the workspace, folder names, and file names. To view the results, you must iterate over the elements of the tuple. Consider the earlier example of the MyData folder, as shown in the figure.

![Catalog view of a folder called MyData.](OEBPS/image/ch06_fig002.jpg)

<details id="19"><summary>Description</summary>

MyData folder contains a geodatabase called City.gdb, with feature classes bus_routes and bus_stops, and shapefiles called facilities.shp, parks.shp, and roads.shp in the root folder.</details> 

The `da.Walk()` function can be applied to this structure as follows:

```
import arcpy
walk = arcpy.da.Walk("C:/MyData")
for dirpath, dirnames, filenames in walk:
    print(dirpath, dirnames, filenames)
```

The top-level workspace is set to C:\MyData. A `for` loop is used to iterate over the items in the resulting tuple. For each “level,” the `da.Walk()` function returns the workspace, folder names, and file names as follows:

```
C:/MyData ['City.gdb'] ['facilities.shp', 'parks.shp', 'roads.shp']
C:\MyData\City.gdb [] ['bus_routes', 'bus_stops']
```

Carefully consider the result. The first “level” is the C:\MyData folder. The results consist of the workspace (C:\MyData), a folder name (City.gdb), and three file names (shapefiles, in this case). Next, the function “walks” to the next level down, which is the City.gdb geodatabase. The result is the workspace (C:\MyData\City.gdb), no folder names (hence the empty list), and two file names (geodatabase feature classes, in this case).

For more complicated folder structures, the results from the `da.Walk()` function can become somewhat cumbersome to read. Consider the earlier example of the Project folder, as shown in the figure.

![Catalog view of a folder called Project.](OEBPS/image/ch06_fig004.jpg)

<details id="20"><summary>Description</summary>

Project folder contains a subfolder called Planning, with a geodatabase called Education.gdb, with feature classes called schools and units; a subfolder called Shapefiles, with shapefiles called facilities.shp, parks.shp, and roads.shp; two geodatabases called City.gdb and Water.gdb in the root folder; and a shapefile called boundaries.shp in the root folder.</details> 

The result of the `da.Walk()` function using the C:\Project folder as the argument is as follows:

```
C:/Project ['City.gdb', 'Planning', 'Shapefiles', 'Water.gdb'] ['boundaries.shp']
C:\Project\City.gdb [] ['bus_routes', 'bus_stops']
C:\Project\Planning ['Education.gdb'] []
C:\Project\Planning\Education.gdb [] ['schools', 'units']
C:\Project\Shapefiles [] ['facilities.shp', 'parks.shp', 'roads.shp']
C:\Project\Water.gdb [] ['streams', 'monitoring', 'watersheds']
```

All the elements are printed, including all the workspaces, folders, and file names, but the results are somewhat difficult to read. It is more common to focus on a specific task, such as listing all the feature classes and their catalog paths. The `datatype` parameter of the `da.Walk()` function can be used to filter the results. In addition, the code can be modified to iterate over the list of file names and print each feature class separately, as follows:

```
import arcpy
walk = arcpy.da.Walk("C:/Project")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(file)
```

The result prints as follows:

```
boundaries.shp
bus_routes
bus_stops
schools
units
facilities.shp
parks.shp
roads.shp
streams
monitoring
watersheds
```

The file names returned by the `da.Walk()` function include only the base name, without any path components. To use the results in another part of the script, the full paths are often needed. The full path can be added by using `os.path.join()` and the directory path:

```
import arcpy
import os
walk = arcpy.da.Walk("C:/Project", datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(os.path.join(dirpath, file))
```

The result prints as follows:

```
C:/Project\boundaries.shp
C:\Project\City.gdb\bus_routes
C:\Project\City.gdb\bus_stops
C:\Project\Planning\Education.gdb\schools
C:\Project\Planning\Education.gdb\units
C:\Project\Shapefiles\facilities.shp
C:\Project\Shapefiles\parks.shp
C:\Project\Shapefiles\roads.shp
C:\Project\Water.gdb\streams
C:\Project\Water.gdb\monitoring
C:\Project\Water.gdb\watersheds
```

This example illustrates how `da.Walk()` can navigate complex folder structures without having to know the exact nature of the workspaces in advance. The function also recognizes feature datasets. Consider the earlier example of the geodatabase Transportation.gdb, as shown in the figure.

![Catalog view of a geodatabase called Transportation.gdb.](OEBPS/image/ch06_fig005.jpg)

<details id="21"><summary>Description</summary>

Transportation geodatabase contains a feature dataset called Cycling, with feature classes called bike_routes and crossings; and feature classes called roads and traffic_lights in the root of the geodatabase.</details> 

The code to read all the feature classes in this geodatabase is as follows:

```
import arcpy
import os
walk = arcpy.da.Walk("C:/Transit/Transportation.gdb", 
                     datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(os.path.join(dirpath, file))
```

The result prints as follows:

```
C:/Transportation.gdb\traffic_lights
C:/Transportation.gdb\roads
C:\Transportation.gdb\Cycling\bike_routes
C:\Transportation.gdb\Cycling\crossings
```

This code makes it possible to list all the feature classes without setting the workspace separately for each feature dataset.

## 6.6 Using lists in `for` loops

Once you have a list of desired values, you can use the list for batch processing of multiple datasets. This processing is usually accomplished using a `for` loop. A `for` loop iterates over the list, one element at a time; the loop is finished when no values are left to be iterated. The earlier example of the use of `da.Walk()` already illustrates an example of using a `for` loop. Although this function returns a tuple, the iteration over the elements using a `for` loop is identical to working with lists. This section takes a closer look at iteration using `for` loops.

For example, consider using a `for` loop with raster data. The code is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data"
tifflist = arcpy.ListRasters("", "TIF")
for tiff in tifflist:
    arcpy.BuildPyramids_management(tiff)
```

In this example, the `ListRasters()` function is used to create a list of TIFF files. The `for` loop iterates over each element in the list and builds pyramids for each raster. This code becomes powerful because it can automate tedious tasks. For example, building pyramids for hundreds of rasters could become time-consuming. The few lines of Python code used here are enough to carry out this task, and the code is the same whether you have only a few raster datasets or several hundred.

In another example, iteration using a `for` loop used in combination with the `ListFields()` function provides a detailed description of the fields and their properties. The following code creates a list of fields in a single shapefile, and then prints the name, type, and length of each field:

```
import arcpy
arcpy.env.workspace = "C:/Data"
fieldlist = arcpy.ListFields("roads.shp")
for field in fieldlist:
    print("{0} is a field of type {1} with a length of {2}".
          format(field.name, field.type, field.length))
```

Python lists often are used to automate repetitive tasks. Consider a scenario in which the original data consists of several shapefiles in a single folder. Your task is to read all the shapefiles and copy them to an existing geodatabase. Here is the code for this task:

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy.da.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    arcpy.CopyFeatures_management(fc, outfc)
```

A few observations are in order. A shapefile has a file extension .shp. To remove this file extension, the `da.Describe()` function obtains the `baseName` property of the shapefile. For example, for a shapefile named rivers.shp, the `baseName` property is rivers, and that is used as the name for the output feature class. The Copy Features tool, however, requires the full path—i.e., C:\Transportation\City.gdb\rivers. This full path can be obtained using `os.path.join()`.

A somewhat different approach is needed when subfolders are present. Consider the following file structure of a folder called City with subfolders containing shapefiles and a folder called City_Copy with a geodatabase, as shown in the figure.

![Catalog view of a folder called City.](OEBPS/image/ch06_fig009.jpg)

<details id="22"><summary>Description</summary>

City folder contains a subfolder called Environment, with shapefiles called parks.shp and trails.shp; a subfolder called Transportation, with shapefiles called bike_routes.shp, facilities.shp, and roads.shp; a subfolder called Zoning, with a shapefile called neighborhoods.shp; and a folder called City_Copy containing an empty geodatabase called Study.gdb.</details> 

Your task is to copy all the shapefiles into an existing geodatabase. The shapefiles reside in different folders. This folder structure complicates the use of the `ListFeatureClasses()` function because each folder is a separate workspace. The `da.Walk()` function is an alternative and more efficient way to locate all the shapefiles and copy them. Here is the code for this task:

```
import arcpy
import os
workspace = "C:/City"
outgdb = "C:/City_Copy/Study.gdb"
walk = arcpy.da.Walk(workspace, datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        infc = os.path.join(dirpath, file)
        desc = arcpy.da.Describe(infc)
        outfc = os.path.join(outgdb, desc["baseName"])
        arcpy.CopyFeatures_management(infc, outfc)
```

The code differs from the previous solution in several ways. First, `env.workspace` is not used because the workspace is set explicitly in the `da.Walk()` function. Second, the file names returned by the `da.Walk()` function do not include the full path, and as a result the path for the input feature classes must be created using `os.path.join()`.

The result of the script is a copy of all the shapefiles in the target geodatabase, as shown in the figure.

![Catalog view of a geodatabase called Study.gdb with six feature classes: bike_routes, facilities, neighborhoods, parks, roads, and trails.](OEBPS/image/ch06_fig010.jpg)

Later chapters use `for` loops for many other workflow scenarios.

## 6.7 Working with lists

Lists are a versatile Python data type that can be manipulated in several ways. Although a list of feature classes, fields, or rasters is created using an ArcPy function, the list is manipulated using Python’s built-in functions and methods for lists. Following are a few examples of the most common built-in functions and methods.

The number of feature classes in a workspace can be determined using the built-in Python `len()` function. The code is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/Example.gdb"
fcs = arcpy.ListFeatureClasses()
print(len(fcs))
```

For a geodatabase with five feature classes, this code prints the number 5.

Lists can be sorted using the `sort()` method. The default sorting is in alphanumeric order, but it can be reversed using the `reverse` argument of the `sort()` method. The following code creates a list of feature classes, sorts them alphanumerically, and prints their names. The sorting is then reversed, and the names are printed again. The code is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/Example.gdb"
fcs = arcpy.ListFeatureClasses()
fcs.sort()
print(fcs)
fcs.sort(reverse=True)
print(fcs)
```

The result for a geodatabase with five feature classes looks something like the following:

```
['hospitals', 'parks', 'roads', 'streams', 'wetlands']
['wetlands', 'streams', 'roads', 'parks', 'hospitals']
```

Indexing, slicing, and list methods can be used when working with lists of feature classes, tables, fields, rasters, or other spatial data types.

One additional approach to working with lists is called <dfn id="PythonScr-6.xhtml_list_comprehension" class="calibre20">list comprehension</dfn>. A list comprehension in Python is a concise way to create a list by iterating over an iterable object. It provides compact syntax that is just like a `for` loop. Consider the following generalized example of a `for` loop:

```
for <item> in <list>:
    <expression>
```

The equivalent using list comprehension is

```
[<expression> for <item> in <list>]
```

The syntax of a list comprehension uses brackets, which means the result is always a list.

A typical `for` loop can be rewritten as a list comprehension. Consider the following code:

```
squares = []
for x in range(6):
    squares.append(x * x)
print(squares)
```

The result is

```
[0, 1, 4, 9, 16, 25]
```

The script creates an empty list, and in the `for` loop, the numbers 0 through 5 are squared, and those values are added to the list. The same results can be obtained using a single line of code using list comprehension, as follows:

```
squares = [x * x for x in range(6)]
print(squares)
```

Next is another example of a typical list comprehension. In this example, each of the letters in an existing list is converted to lowercase, and the result is a new list with only lowercase strings:

```
old_list = ["G", "I", "S"]
new_list = [letter.lower() for letter in old_list]
print(new_list)
```

The result is

```
['g', 'i', 's']
```

List comprehension also supports the use of element filtering with conditions. The generalized form for the use of such a condition is

```
[<expression> for <item> in <list> if <condition>]
```

The following example uses list comprehension to filter the characters of a string by evaluating whether they are a digit using the `isdigit()` method. The result is a new list with only the characters that are, in fact, digits.

```
mystring = "This string is 28 characters"
digits = [x for x in mystring if x.isdigit()]
print(digits)
```

The result is

```
['2', '8']
```

List comprehension can be used in combination with the list functions of ArcPy. The following script uses the `ListFields()` function to create a list of fields of a feature class. Recall that the `ListFields` function returns a list of `Field` objects. You can obtain a list of the field names by iterating over these `Field` objects and using the `name` property, as follows:

```
import arcpy
fc = "C:/Data/Study.gdb/zones"
field_names = []
for f in arcpy.ListFields(fc):
    field_names.append(f.name)
print(field_names)
```

The same task can be accomplished using list comprehension in a more concise manner:

```
import arcpy
fc = "C:/Data/Study.gdb/zones"
field_names = [f.name for f in arcpy.ListFields(fc)]
print(field_names)
```

These examples illustrate that list comprehension provides a concise alternative to regular `for` loops. Most `for` loops can be rewritten as a list comprehension. Python not only supports list comprehension but has similar syntax for sets and dictionaries.

## Points to remember

*   ArcPy includes several functions for exploring spatial data, including checking for the existence of datasets and describing datasets in a workspace. Lists of datasets are commonly used because they allow you to iterate over the elements to automate workflows.
*   The `Exists()` function determines whether a dataset exists. The `Describe()` and `da.Describe()` functions determine the properties of a dataset. These functions ensure that inputs for a script conform to expectations.
*   List functions facilitate batch processing. Once a list of elements is created, a script can be designed to iterate over all the elements in the list. For example, the `ListFeatureClasses()` function creates a list of all feature classes in a workspace, and a `for` loop iterates over all the elements in the list to perform the same operation on each feature class. List functions exist for different types of elements, including workspaces, files, datasets, feature classes, fields, rasters, tables, and others.
*   When exploring data, it is critical to be aware of the workspace being used as well as the use of catalog and system paths. Most list functions in ArcPy return data elements in the current workspace. Several functions can be used to carefully explore datasets, including `ListWorkspaces()`, `ListDatasets()`, and `ListFiles()`.
*   Listing all the data elements is complicated by different data formats and subfolder structures. To facilitate working with more complex situations, you can use the `da.Walk()` function to “walk” up and down the folder and database structure to obtain all the elements inside a folder.
*   List comprehensions provide a concise alternative to regular `for` loops when working with lists.

## Key terms

*   <dfn class="calibre20">[catalog path](#PythonScr-6.xhtml_catalog_path)</dfn>
*   <dfn class="calibre20">[dynamic (property)](#PythonScr-6.xhtml_dynamic)</dfn>
*   <dfn class="calibre20">[list comprehension](#PythonScr-6.xhtml_list_comprehension)</dfn>
*   <dfn class="calibre20">[system path](#PythonScr-6.xhtml_system_path)</dfn>
*   <dfn class="calibre20">[wildcard](#PythonScr-6.xhtml_wildcard)</dfn>

## Review questions

*   What are the key similarities and differences between the `Describe()` and `da.Describe()` functions?
*   Explain the difference between system and catalog paths and how they affect exploring data in a folder.
*   When using the `ListFeatureClasses()` function, how do you know whether your results consist of shapefiles or geodatabase feature classes or both?
*   Describe the use of `da.Walk()` to list all the data elements in a folder with a complex subfolder structure.
*   Give examples of the use of a `for` loop to iterate over a list of data elements to carry out repetitive tasks.
*   What is list comprehension, and when would you consider using it?

# Chapter 7 Debugging and error handling

## 7.1 Introduction

This chapter discusses debugging procedures and provides a review of the most common Python errors. Error-handling procedures are also discussed, including how to get the most out of `try-except` statements.

No matter how careful you are in writing code, errors are bound to happen. Python has three main types of errors: syntax errors, exceptions, and logic errors. Syntax errors prevent code from running in the first place. When an exception occurs, a script will stop running midprocess. A<dfn id="PythonScr-7.xhtml_logic_error" class="calibre20">logic error</dfn> means the script will run but produce undesired results. Syntax errors and exceptions are reviewed next, with strategies on how to address them.

## 7.2 Working with syntax errors

<dfn id="PythonScr-7.xhtml_syntax_error" class="calibre20">Syntax errors</dfn> pertain to spelling, punctuation, indentation, and other conventions of the Python language. Common syntax errors result from misspelled keywords or variables, missing punctuation, and inconsistent indentation. See whether you can spot the error in the following code:

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist
    count = arcpy.GetCount_management(fc)
    print(count)
```

The colon at the end of the first line of the `for` loop is missing. The following syntax error is displayed when you try to run this code:

```
SyntaxError: invalid syntax
```

Python IDEs have built-in checking processes, which work similar to a spellchecker in a word-processing application. Consider the example script in IDLE.

![Script with an error.](OEBPS/image/ch07_fig001.jpg)

<details id="23"><summary>Description</summary>

Script window in IDLE with the same code as in the text—i.e., with a missing colon at the end of the first line of the `for` loop.</details> 

From the top menu, click Run > Check Module. This process performs a syntax check without running the code. A pop-up dialog box appears to report the syntax error.

![SyntaxError dialog box.](OEBPS/image/ch07_fig002.jpg)

<details id="24"><summary>Description</summary>

Pop-up dialog box called SyntaxError with a message reporting “invalid syntax”.</details> 

In the script itself, the location of the syntax error is also shown as a red bar.

![Red bar shows location of error.](OEBPS/image/ch07_fig003.jpg)

<details id="25"><summary>Description</summary>

Script window in IDLE with the same code as in the text, showing a red horizontal bar at the end of line 4 to show the location of the syntax error.</details> 

The error check does not tell you exactly what the error is (i.e., a missing colon), only the location of the syntax error.

Changing line 4 to the following code, adding the colon, fixes the syntax error:

```
for fc in fclist:
```

When you click Run > Check Module, no error message appears, and the interactive interpreter opens. This means the script is ready to run.

Basic error checking also includes <dfn id="PythonScr-7.xhtml_indentation" class="calibre20">indentation</dfn> and <dfn id="PythonScr-7.xhtml_spacing" class="calibre20">spacing</dfn>. For example, the following block of code uses inconsistent indentation:

```
for fc in fclist:
    count = arcpy.GetCount_management(fc)
      print(count)
```

Checking this code in IDLE produces the following message:

```
SyntaxError: unexpected indent
```

Similar errors can occur if your indentation uses a combination of spaces and tabs. Especially when you copy from other sources, such as Microsoft Word, Microsoft PowerPoint, or Adobe PDF, blocks of code may appear to be indented correctly visually but may use a combination of spaces and tabs.

Other IDEs have similar functionality for basic syntax checking. The syntax error checking in PyCharm is carried out as you write your code, but the display is subtle. Syntax errors are shown as a red squiggly line, just as spelling errors are shown in Microsoft Word and other applications. This can make the display hard to see because often the syntax error is only a single character wide.

![Syntax error in PyCharm shown as red squiggly line.](OEBPS/image/ch07_fig006.jpg)

<details id="26"><summary>Description</summary>

Script window in PyCharm with the same code as in the earlier examples, showing a red squiggly line at the end of the first line of the `for` loop.</details> 

In addition, the popular display theme Darcula (dark background, light code) makes these colors somewhat difficult to spot. The light display theme (light background, dark code) used in the figures typically makes it easier to see these colors.

When you place your cursor at the spot of the syntax error, the error shows up in the lower-left corner of the application in the status bar. When you pause with your cursor over the spot of the syntax error, a pop-up window appears with the syntax error as well.

![PyCharm syntax error shows as “Colon expected.”](OEBPS/image/ch07_fig007.jpg)

<details id="27"><summary>Description</summary>

Script window in PyCharm with the same code as in the earlier examples, showing a pop-up window with the message “Colon expected.”</details> 

Being able to recognize syntax errors as you write your code can be helpful. In addition, PyCharm can generate a report with all the errors and warnings in a script. From the top menu, click Code > Inspect Code, and then select the current script. Consider the following script with two syntax errors:

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist
    count = arcpy.GetCount_management(fc)
      print(count)
```

PyCharm’s code inspection produces the following results, as shown in the figure.

![Inspection Results window in PyCharm, showing a list of syntax errors, style violations, and typos.](OEBPS/image/ch07_fig008.jpg)

The inspection results include the two syntax errors of a missing colon and inconsistent indentation but also several warnings and spelling issues. Although these issues may warrant attention, they do not prevent the code from running. Some of the warnings are duplicates of the syntax errors, whereas some of the spelling issues are related to the names of datasets or variables for which normal spelling rules don’t apply.

Another helpful feature of PyCharm in this context is that it checks for the internal consistency of variable names. Consider the following code:

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in mylist:
    count = arcpy.GetCount_management(fc)
    print(count)
```

The code has no syntax issues, but the variable `fclist` is assigned a value in line 3 and is incorrectly referred to as `mylist` in line 4\. This variable name is not a syntax error and does not prevent the code from running. However, the code would not run correctly because `mylist` has not been given a value. PyCharm reports this issue as an unresolved reference.

![Unresolved reference ‘mylist.’](OEBPS/image/ch07_fig009.jpg)

<details id="28"><summary>Description</summary>

Script window in PyCharm with the same code as in the text, showing a pop-up window with the message “Unresolved reference ‘mylist.’”</details> 

Like syntax errors, the feedback does not tell you exactly how to fix the issue, but it does point you in the right direction.

Built-in code-checking features such as those provided by PyCharm make these editors more versatile compared with IDLE, which catches only syntax errors.

## 7.3 Recognizing exceptions

Syntax errors are frustrating, but they are relatively easy to catch compared with other errors. Consider the following example that has the syntax corrected:

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist:
    count = arcpy.GetCount_management(fc)
    print(count)
```

When you run the script again, it runs without a syntax error. But what if no count is printed? Is that an error? Perhaps the workspace is incorrect, or perhaps there are no feature classes in the workspace. Perhaps the feature classes are all empty?

Rather than referring to these incidents as errors, programming languages commonly discern between a normal course of events and something exceptional. There might be errors, or there may simply be events you did not anticipate. These events are called <dfn id="PythonScr-7.xhtml_exception" class="calibre20">exceptions</dfn>. Exceptions refer to errors that are detected while the script is running. When an exception is detected, the script stops running unless the exception is handled properly. Exceptions are said to be “thrown,” as in “the script throws an exception.” If the exception is handled properly—that is, it is “caught”—the program can continue running. Later sections in the chapter provide examples of exceptions and proper error-handling techniques.

## 7.4 Using debugging

When code results in exceptions or logic errors, you may need to look more closely at the values of the variables in your script, which can be accomplished using a debugging procedure. <dfn id="PythonScr-7.xhtml_debugging" class="calibre20">Debugging</dfn> is a methodological process for finding errors in your script. Debugging procedures range from basic to complex. Debugging procedures include the following:

*   Carefully reviewing the content of error messages
*   Adding print messages to your script
*   Selectively commenting out code
*   Using a Python debugger

This section reviews each of these approaches in more detail. Keep in mind that most of the time, debugging does not tell you why a script did not run properly, but it will tell you where—that is, on which line of code it failed. Typically, you must still figure out why the error occurred.

### Carefully reviewing the content of error messages

Error messages generated by ArcPy are usually informative. Consider the following example:

```
import arcpy
arcpy.env.workspace = "C:/Data"
infcs = ["streams.shp", "floodzone.shp"]
outfc = "union.shp"
arcpy.Union_analysis(infcs, outfc)
```

This script carries out a union between two input feature classes, which are entered as a list. The result should be a new output feature class in the same workspace. The error message is as follows:

```
ExecuteError: Failed to execute. Parameters are not valid.
ERROR 000366: Invalid geometry type
Failed to execute (Union).
```

This specific error message produced by ArcPy is also referred to as an `ExecuteError` exception. The message is useful because it includes the text `Invalid geometry type`. Closer inspection of the input feature classes reveals that one of the inputs (streams.shp) is a polyline feature class, and the Union tool works with polygon features only. Therefore, the error message does not tell you exactly what is wrong (that is, it does not say that streams.shp is the geometry type polyline and that the Union tool does not accept this geometry type), but it does point you in the right direction.

When a specific error code is included in the error message, such as ERROR 000366, you can learn more about it in ArcGIS Pro help. You can search for the meaning of an error message by entering the error code—i.e., “000366.”

![The 000366 code shows as “Invalid geometry type.”](OEBPS/image/ch07_fig010.jpg)

<details id="29"><summary>Description</summary>

The error code includes a description, saying that the geometry type is invalid, and a solution, to check which geometry type is supported for the operation and should be used as input.</details> 

Not all error messages are as useful. Consider the following script:

```
import arcpy
arcpy.env.workspace = "C:/mydata"
infcs = ["streams.shp", "floodzone.shp"]
outfc = "union.shp"
arcpy.Union_analysis(infcs, outfc)
```

This script is the same as before, but it uses a different workspace (C:\mydata), which does not exist. The error message in IDLE is as follows:

```
Traceback (most recent call last):
  File "C:\Data\myunion.py", line 5, in <module>
    arcpy.Union_analysis(infcs, outfc)
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\analysis.py", line 737, in Union
    raise e
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\analysis.py", line 734, in Union
    retval = convertArcObjectToPythonObject(gp.Union_analysis(*gp_fixargs((in_features, out_feature_class, join_attributes, cluster_tolerance, gaps), True)))
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\geoprocessing\_base.py", line 498, in <lambda>
    return lambda *args: val(*gp_fixargs(args, True))
arcgisscripting.ExecuteError: Failed to execute. Parameters are not valid.
ERROR 000732: Input Features: Dataset streams does not exist or is not supported
Failed to execute (Union).
```

The error message is misleading. It appears to suggest that the error is on line 5 of the code (where the Union is carried out) and that an issue exists with the tool parameters. The error is, in fact, on line 2, where an invalid workspace is defined, and the invalid parameter message results from the fact that no feature classes could be obtained from the nonexistent workspace. The built-in error reporting functions don’t always report a more specific error message, such as “workspace does not exist.”

Examining error messages carefully is useful because they may hold the answer to fixing a problem. But don’t look at them too long because the error may be something different, and the error messages could prove misleading.

### Adding print messages to your script

When you have multiple lines of code that contain geoprocessing tools, it may not always be clear on which line an error occurred. In such cases, it may be useful to print messages after each geoprocessing tool or other important steps to confirm they were run successfully. Consider the following code:

```
import arcpy
arcpy.env.overwriteOutput = True
arcpy.env.workspace = "C:/Data"
arcpy.Buffer_analysis("roads.shp", "buffer.shp", "1000 METERS")
print("Buffer completed")
arcpy.Erase_analysis("buffer.shp", "zone.shp", "erase.shp")
print("Erase completed")
arcpy.Clip_analysis("erase.shp", "wetlands.shp", "clip.shp")
print("Clip completed")
```

If an error message occurs, the print messages will illustrate which steps are completed, regardless of how cryptic the error message is. The error can then most likely be traced to the block of code just before the print message that did not execute.

Printing is also used to check the values of variables in your script. Consider the example from chapter 6 in which a script is used to copy existing shapefiles in a workspace into a geodatabase:

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy.da.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    arcpy.CopyFeatures_management(fc, outfc)
```

What if the output feature classes are not created, but running the script does not produce any meaningful errors? Paths and file names are a common issue, so one thing you can try is to print the values of the output feature classes as a check. Typically, you comment out, or remove through commenting, the rest of the script to focus on only the path and file names:

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy.da.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    print(outfc)
    ##arcpy.CopyFeatures_management(fc, outfc)
```

The printout would look something like this:

```
C:/Transportation/City.gdb\arterials
C:/Transportation/City.gdb\bike_routes
C:/Transportation/City.gdb\major_roads
```

The printout allows you to confirm that the values are as expected, and you can focus your efforts on other possible issues with the script.

Adding print messages can be effective, but they are most useful when you already have a good idea of what might be causing the error. One of the downsides of printing messages is that they must be cleaned up once the error is fixed, which can be a substantial amount of work.

### Selectively commenting out code

Selectively <dfn id="PythonScr-7.xhtml_commenting_out_code" class="calibre20">commenting out code</dfn> involves removing certain lines to see whether this eliminates the error in the script. The script in the earlier section already showed an example of this approach. If your script has a typical sequential workflow, you can work from the bottom up. For example, the following code illustrates how the lower lines of code are commented out, using double number signs (##) to isolate the error:

```
import arcpy
arcpy.env.overwriteOutput = True
arcpy.env.workspace = "C:/Data"
arcpy.Buffer_analysis("roads.shp", "buffer.shp", "1000 METERS")
##arcpy.Erase_analysis("buffer.shp", "streams.shp", "erase.shp")
##arcpy.Clip_analysis("erase.shp", "wetlands.shp", "clip.shp")
```

You can manually comment out code by typing the number sign twice at the start of a line of code. Python IDEs also include built-in functionality for this task, so you can comment out multiple lines of code in one step. In IDLE, for example, you highlight one or more lines and click Format > Uncomment Region.

As with printing messages, commenting out lines of code does not identify why an error occurs but only helps you isolate where it occurs.

### Using a Python debugger

Another, more systematic approach to debugging code is to use a Python debugger. A <dfn id="PythonScr-7.xhtml_debugger" class="calibre20">debugger</dfn> is a tool that allows you to step through your code line by line, to place breakpoints in your code to examine the conditions at that point, and to follow how certain variables change throughout your code. Python has a built-in debugger package called `pdb`. It can be cumbersome to use because it lacks a user interface and can be used only from command line. However, Python editors such as IDLE and PyCharm include a debugging environment, which is easier to use. In the example that follows, the IDLE debugger is used. This debugger provides basic functionality, which is enough to illustrate how debugging works.

A typical debugging procedure is as follows:

1.  Check for any syntax errors and save the script.
2.  Set breakpoints, allowing you to pause running the script at specific lines.
3.  Run the script using a debugger.
4.  Step through the script, keeping an eye on the values of pertinent variables.

The script used earlier in this section is used here to illustrate these steps. First, a check is run to determine any syntax issues. Once the syntax is checked, <dfn id="PythonScr-7.xhtml_breakpoint" class="calibre20">breakpoints</dfn> are set in the script. Debugging works through a script line by line, but this process can be cumbersome. Breakpoints are set manually at specific points in the script. The debugger will run until a breakpoint is reached. To set breakpoints in a script in IDLE, place the cursor on the line of interest, right-click, and click Set Breakpoint. The line with the breakpoint turns yellow. In the example script, breakpoints are set on the lines with the `for` loop and with the path and file name for the output feature class.

![Breakpoints highlighted in yellow.](OEBPS/image/ch07_fig011.jpg)

<details id="30"><summary>Description</summary>

Script window in IDLE with the same code as in the text, with lines 6 and 8 highlighted in yellow to indicate breakpoints.</details> 

With the breakpoints set, you can start the debugger. In IDLE, you start from the Python Shell (or interactive window), not from the script window. If the Python Shell is not visible, from the top menu in the script window, click Run > Python Shell. From the top menu in the Python Shell, click Debug > Debugger. Below the prompt, the message [DEBUG ON] is printed.

![Interactive interpreter in IDLE with the message [DEBUG ON] printed.](OEBPS/image/ch07_fig012.jpg)

At the same time, the Debug Control window appears.

![Debug Control window in IDLE.](OEBPS/image/ch07_fig013.jpg)

All the controls are dimmed because the script has not started running yet. To start the debugging, return to the script window, and run the script as usual. Because you are running it in debugging mode, only the first line of the script is run. The Debug Control window opens and shows the conditions after this first line of code.

![Debug Control window in IDLE showing the conditions after the first line of code.](OEBPS/image/ch07_fig014.jpg)

The next steps in the debugging process are controlled form the Debug Control window. Click the Go button to run the script until the first breakpoint. This step brings up the conditions of the variables at that line in the script.

![Debug Control window in IDLE showing the conditions at the first breakpoint.](OEBPS/image/ch07_fig015.jpg)

The Debug Control window confirms the location of the breakpoint (i.e., line 6 in the script) and shows the important variables. In this case, it shows the value of the variable fcs, as follows:

```
['arterials.shp', 'bike_routes.shp', 'major_roads.shp']
```

This result simply provides a confirmation that the variable was assigned a meaningful value—in this case, a list of strings that point to feature classes in the workspace. You can scroll through the panel at the bottom of the dialog box to view all the variables. This list includes not only variables you created in the script, but also things such as the specific modules being used and their paths.

Click Go again to run the code until the next breakpoint. This time the variable fc is added and contains the value of the first element of the list of feature classes. Click Go again, and the full path of the output feature class is shown.

![Debug Control window in IDLE showing the conditions at the second breakpoint, with the value for the variable fc added.](OEBPS/image/ch07_fig016.jpg)

With every step that follows, the values of fc and outfc are updated to the next element in the list. Effectively, you are stepping through the `for` loop one iteration at a time. This procedure is an effective way to confirm that the iteration works correctly.

Once all breakpoints are completed, the debugger stops, and the options in the Debug Control window are dimmed again.

The debugging process in IDLE provides several other options. The Step tool allows you to step through the script, line by line, without jumping ahead to specified breakpoints. The Over and Out tools allow you to skip ahead as necessary. For example, if the current line of code contains a call to a different module, function, or method, using the Step tool results in stepping into that procedure. Using the Over tool runs the line of code without stepping into that procedure—you are “stepping over” the details of that procedure. Once you step into a procedure, you can use the Out tool to step out of the procedure without stepping through the rest of the lines of code. This feature allows you to fast-forward and return to the next line of code that called the procedure. Generally, stepping through your script line by line is not necessary and can, in fact, bring up code from modules being used that you normally don’t need to look at. The use of selective breakpoints is therefore strongly recommended.

Finally, the Quit tool brings the debugging of the current script to an end, but the debugging mode remains on. To stop debugging completely, from the top menu in the Python Shell, click Debug and uncheck the Debugger. This step prints [DEBUG OFF] below the prompt.

Debugging procedures in PyCharm work in a similar manner although the functionality of the interface is slightly different. In PyCharm, you can add breakpoints by clicking next to the line number—i.e., between the line number and the code.

![Script window in PyCharm with the same code as in the text, showing red dots in front of lines 5 and 8 to indicate breakpoints.](OEBPS/image/ch07_fig019.jpg)

To start debugging, from the top menu click Run > Debug. This step brings up the Debug Tool window in the lower panel. This window provides a full set of controls for debugging, including various toolbars and windows to track variables.

A detailed review of debugging procedures using PyCharm is beyond the scope of this chapter. PyCharm includes many options for debugging, and these are described in detail in PyCharm’s online documentation. Although powerful, these tools can take time to learn. To automate geoprocessing tasks for relatively simple stand-alone scripts, the use of syntax checking and the Inspect Code tools in PyCharm are often enough.

## 7.5 Using debugging tips and tricks

Following are some general tips and tricks to help you debug your scripts:

*   Remember that ArcGIS Pro often places a lock on a file, which may prevent a script from overwriting the file. If you have ArcGIS Pro open to review your results, you may need to close the ArcGIS Pro application to release any locks.
*   When working with large files, first try your code on a small file with similar properties.
*   For iterations over long lists, consider adding a counter to process only a small number of elements to make sure the code works correctly before processing the entire list.
*   Watch how the values of variables are changing by inserting print messages or setting breakpoints in the code as part of a formal debugging procedure.
*   Place breakpoints inside blocks of code where repetition should be occurring.
*   If your Python editor does not stop running while you are debugging, you can interrupt the code by using Ctrl+C on your keyboard. Some Python editors, including PyCharm, have an actual Stop button.

## 7.6 Error handling for exceptions

Although debugging procedures can contribute to writing correct code, exception errors are still likely to occur in your scripts. Exceptions refer to errors that are detected as the script is running. One key reason for exceptions is that many scripts rely on user inputs, and you can’t always control the inputs other users provide. Well-written scripts, therefore, include error-handling procedures to handle exceptions. Error-handling procedures are written to avoid having a script fail and not provide meaningful feedback.

To handle exceptions, you could use conditional statements to check for certain scenarios using `if` statements. You have already encountered some examples in previous chapters. For example, the existence of a path can be determined in Python using a built-in Python function such as `os.path.exists()`. For catalog paths, you can use the `Exists()` function of ArcPy to determine whether datasets exist. For example, the following code determines whether a shapefile exists:

```
import arcpy
arcpy.env.workspace = "C:/Data"
shape_exists = arcpy.Exists("streams.shp")
print(shape_exists)
```

The `Exists()` function can be used for feature classes, tables, datasets, shapefiles, workspaces, layers, and files in the current workspace. The function returns a Boolean value indicating whether the element exists.

Besides determining whether data exists, you can determine whether the data is the right type by using the `Describe()` and `da.Describe()` functions of ArcPy. For example, if your script requires a feature class, you can use the `datasetType` property to determine whether it is a feature class or something else.

Writing conditional statements for many possible errors is tedious. And it is impossible to foresee every error. In the example code earlier in this section, you would have to check the following: (1) whether the workspace is valid, (2) whether at least one feature class is in the workspace, and (3) whether it has a feature class with at least one feature. These checks could easily double the code in the script.

Two strategies let you check for errors and report them in a meaningful manner:

*   Use Python exception objects inside `try-except` statements.
*   Report messages using the ArcPy messaging functions.

A powerful alternative to conditional statements is the use of Python <dfn id="PythonScr-7.xhtml_exception_object" class="calibre20">exception objects</dfn>. When Python encounters an error, it raises, or throws, an exception, which typically means the script stops running. If such an exception object is not handled, also referred to as caught or trapped, the script terminates with a runtime error, sometimes referred to as a <dfn id="PythonScr-7.xhtml_traceback" class="calibre20">traceback</dfn>.

Consider the simple example of trying to divide by zero. In the Python window, this results in a runtime error, as shown in the figure.

![Python window with a “division by zero” message following a line of code 1/0.](OEBPS/image/ch07_fig020.jpg)

The following sections illustrate how exceptions are raised and how the `try-except` statement effectively traps errors.

## 7.7 Raising exceptions

Exceptions are raised automatically when something goes wrong while running a script, as illustrated in the examples in earlier sections. You can also raise exceptions yourself by using the `raise` statement. For example, you can raise a generic exception using the `raise Exception` statement, as follows:

```
raise Exception
```

This statement results in something like the following:

```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
Exception
```

You can also add a specific message, as follows:

```
raise Exception("invalid workspace")
```

This statement results in the following:

```
Exception: invalid workspace
```

You can view the many types of exceptions by importing the `builtins` module and using the `dir()` function to list all of them, as follows:

```
import builtins
dir(builtins)
```

Running this code results in a long printout (not shown in its entirety here):

```
['ArithmeticError', 'AssertionError', 'AttributeError', 'BaseException', 'BlockingIOError', 'BrokenPipeError', 'BufferError', 'BytesWarning' ...]
```

Note that this code also prints other elements of the `builtins` module, including all the built-in functions and constants, but the exceptions are printed first.

Each of these exceptions can be used in the `raise` statement. For example:

```
raise ValueError
```

This statement results in the following:

```
ValueError
```

This example is a <dfn id="PythonScr-7.xhtml_named_exception" class="calibre20">named exception</dfn>—that is, the specific exception is called by name. Named exceptions allow a script to handle specific exceptions in different ways, which can be beneficial. Using the generic `Exception` is referred to as an <dfn id="PythonScr-7.xhtml_unnamed_exception" class="calibre20">unnamed exception</dfn>.

A complete description of built-in Python exceptions can be found in the Python documentation. In the documentation, go to Library Reference, and browse to the section “Built-in Exceptions.” The documentation also illustrates a hierarchy of errors: for example, `ZeroDivisionError` is one of several types of arithmetic errors (`ArithmeticError`).

## 7.8 Handling exceptions

Exceptions in a script can be handled—that is, caught or trapped—using a `try-except` statement. When an exception is properly handled, the script does not produce a runtime error but instead reports a more meaningful error message to the user. The script finishes and reports information messages if an error occurred.

Consider the following script that divides two user-supplied numbers:

```
x = input("First integer: ")
y = input("Second integer: ")
print(int(x)/int(y))
```

The script will work fine until zero (0) is entered as the second number, resulting in the following error message:

```
ZeroDivisionError: division by zero
```

The `try-except` statement traps this exception and provides additional <dfn id="PythonScr-7.xhtml_error_handling" class="calibre20">error handling</dfn>, as follows:

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except ZeroDivisionError:
    print("The second integer cannot be zero.")
```

Notice the structure of the `try-except` statement. The first line of code consists of only the `try` statement, followed by a colon. Next is a block of indented code with the procedure you want to carry out. Then comes the `except` statement, which includes a specific exception, followed by a colon. Next is a block of indented code that will be carried out if the specific exception is raised. The exception `ZeroDivisionError` is a named exception, which means it is built in.

In this example, a simple `if` statement might have been just as effective to determine whether the value of y is zero (0). However, for more elaborate code, you might need many such `if` statements, and a single `try-except` statement will suffice to trap the error.

Multiple `except` statements can catch different named exceptions. For example:

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except ZeroDivisionError:
    print("The second integer cannot be zero.")
except ValueError:
    print("Only integers are valid entries.")
```

You can also catch multiple exceptions with a single block of code by specifying them as a tuple, as follows:

```
except (ZeroDivisionError, ValueError):
    print("Your entries were not valid.")
```

In this case, the error handling is not specific to the type of exception, and only a single message is printed, no matter which of the two errors caused the exception. The error message, in this case, is less specific because it describes several exceptions. Although combining exceptions in this manner makes your code shorter, more specific individual exceptions are generally preferred.

The exception object itself can also be called by providing an additional argument:

```
except (ZeroDivisionError, ValueError) as e:
    print(e)
```

Running this code allows you to catch the exception object itself, and you can print it to see what happened rather than printing a custom error message.

It can be difficult sometimes to predict all the types of exceptions that might occur. Especially in a script that relies on user input, you may not be able to foresee all the possible scenarios. Therefore, to catch all the exceptions, no matter what type, you can simply omit the specific exception from the `except` statement, as follows:

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except Exception as e:
    print(e)
```

In this example, the exception is unnamed.

You may wonder how this is different from simply not using a `try-except` statement and allowing the error to occur, resulting in an error message. The key difference is that when you use a `try-except` statement, the script continues and finishes normally. If the error is not trapped, the script is stopped midprocess. Therefore, with a `try-except` statement, any code that follows it will still be executed, regardless of the error, whereas an error that is not trapped will result in the script being terminated before that portion of the code runs. Therefore, trapping errors results in more robust and user-friendly scripts.

The `try-except` statement can also include an `else` statement, which is like a conditional statement. For example:

```
while True:
    try:
        x = input("First integer: ")
        y = input("Second integer: ")
        print(int(x)/int(y))
    except:
        print("Please try again.")
    else:
        break
```

In this example, the `try` block of code is repeated in a `while` loop when an exception is raised. The loop is broken by the `break` statement in the `else` block only when no exception is raised. If a user enters invalid values such as a string, a float, or the value 0 for the second input, the script does not produce an error but prompts the user to try again. The script prints the result only when valid entries are provided.

One more addition to the `try-except` statement is the `finally` statement. Whatever the result of previous `try`, `except`, or `else` blocks of code, the `finally` block of code will always be executed. This block typically consists of cleanup tasks and can include checking in licenses or deleting references to files.

Instead of using one of the existing named exceptions, you can also create your own exceptions. Consider the following example code in which a user is asked to provide a new password, and the script checks whether the entry contains at least six characters:

```
try:
    password = input("Enter a new password: ")
    if len(password) > 5:
        print("Your password is long enough.")
    else:
        raise ValueError
except ValueError:
    print("Your password is too short.")
```

The named exception `ValueError` is used here, but many other similar checks could be performed, including allowable characters, using uppercase and lowercase letters, using a mix of letters and numbers, and so on. Any of these errors would also be a `ValueError` exception. It would therefore be helpful to have a specific exception for the case in which the password is too short. This can be accomplished using a <dfn id="PythonScr-7.xhtml_custom_exception" class="calibre20">custom exception</dfn>. This involves creating a <dfn id="PythonScr-7.xhtml_custom_class" class="calibre20">custom class</dfn> using the `class` keyword, as follows:

```
class TooShortError(ValueError):
    pass
```

The custom exception is given a name and is based on the existing `ValueError` exception.

Creating a new class uses the keyword `class`, followed by the name of the class and any arguments. The line of code ends with a colon, and the block of code that follows contains what the class does. Because, in this case, the exception needs only to exist and does not need to do anything else; no code is needed. However, a colon must always be followed by a block of code, and therefore at least one line of code is needed that does not do anything. This line of code is accomplished using the `pass` keyword, which means “there is no code to execute here.”

The entire script is now as follows:

```
class TooShortError(ValueError):
    pass
try:
    password = input("Enter a new password: ")
    if len(password) > 5:
        print("Your password is long enough.")
    else:
        raise TooShortError
except TooShortError:
    print("Your password is too short.")
```

Creating the custom class is at the top of the script because any classes must be defined before they can be used. The rest of the script is the same, but the named exception `ValueError` is replaced by the custom exception `TooShortError`. The use of custom exception classes makes your code easier to understand.

## 7.9 Handling geoprocessing exceptions

So far, the exceptions raised are quite general. A Python script can, of course, fail for many reasons that are not specifically related to a geoprocessing tool, as the previous examples illustrate. However, because errors related to geoprocessing tools are somewhat unique in nature, they warrant more attention.

You can think of errors as falling into two categories: geoprocessing errors and everything else. When a geoprocessing tool writes an error message, ArcPy generates a system error. Specifically, when a geoprocessing tool fails to run, it throws an `ExecuteError` exception, which can be used to handle specific geoprocessing errors. It is not one of the built-in Python exception classes, but it is generated by ArcPy, and thus the `arcpy.ExecuteError` class must be used.

Consider this example:

```
import arcpy
arcpy.env.workspace = "C:/Data"
in_features = "streams.shp"
out_features = "streams.shp"
try:
    arcpy.CopyFeatures_management(in_features, out_features)
except arcpy.ExecuteError:
    print(arcpy.GetMessages(2))
except:
    print("There has been a nontool error.")
```

The Copy Features tool generates an error because the input and output feature classes cannot be the same, as follows:

```
Failed to execute. Parameters are not valid.
ERROR 000725: Output Feature Class: Dataset C:/Data\streams.shp already exists.
Failed to execute (CopyFeatures).
```

In the example code, the first `except` statement traps any geoprocessing errors, and the second `except` statement traps any other errors not related to geoprocessing. This example illustrates how both named and unnamed exceptions can be used in the same script. It is important to first check the named exceptions, such as except `arcpy.ExecuteError`, and then the unnamed exceptions. If the unnamed exceptions were checked first, the statement would catch all exceptions, including any `arcpy.ExecuteError` exceptions. You would never know whether a named exception (that you put in the script) occurred.

In larger scripts, it can be difficult to determine the precise location of an error. You can use the Python `traceback` module to isolate the location and cause of an error.

The `traceback` structure is as follows:

```
import arcpy
import sys
import traceback
try:
    <block of code including geoprocessing tools>
except:
    tb = sys.exc_info()[2]
    tbinfo = traceback.format_tb(tb)[0]
    pymsg = ("PYTHON ERRORS:\nTraceback info:\n" + tbinfo + 
             "\nError Info:\n" + str(sys.exc info() [1]))
    msgs = "ArcPy ERRORS:\n" + arcpy.GetMessages(2) + "\n"
    arcpy.AddError(pymsg)
    arcpy.AddError(msgs)
    print(pymsg)
    print(msgs)
```

In this code, two types of errors are trapped: geoprocessing errors and all other types of errors. The geoprocessing errors are obtained using the `arcpy.GetMessages()` function. The errors are returned for use in a script tool using `arcpy.AddError()` and are printed to the standard Python output using `print()`. All other types of errors are retrieved using the `traceback` module. Some formatting is applied, and the errors are returned for use in a script tool and printed to the standard Python output.

Following is one more example of a `try-except` statement using the `finally` statement. In this example, a custom exception class is created to handle a license error. A license is checked out in the `try` code block, and the license is checked in as part of the `finally` code block. These steps ensure the license is checked in, no matter the outcome of running the earlier code blocks, as follows:

```
class LicenseError(Exception):
    pass
import arcpy
try:
    if arcpy.CheckExtension("3D") == "Available":
        arcpy.CheckOutExtension("3D")
    else:
        raise LicenseError
    arcpy.env.workspace = "C:/Raster"
    arcpy.Slope_3d("elevation", "slope")
except LicenseError:
    print("3D license is unavailable")
except:
    print(arcpy.GetMessages(2))
finally:
    arcpy.CheckInExtension("3D")
```

The general `ExecuteError` exception class is useful, and some scripts rely on the simple but effective `try-except` statement without using additional exception classes. However, it is better to employ more explicit error checking, including custom exceptions such as the `LicenseError` exception in the previous example.

Using the `try-except` statement for error trapping is common. Sometimes, you will see an entire script wrapped in a `try-except` statement. It looks something like the following, in which the `try` code block can contain hundreds of lines of code:

```
import arcpy
import sys
import traceback
try:
    ## multiple lines of code here
except:
    tb = sys.exc_info()[2]
    tbinfo = traceback.format_tb(tb)[0]
    pymsg = ("PYTHON ERRORS:\nTraceback info:\n" + tbinfo + 
             "\nError Info:\n" + str(sys.exc_info()[1]))
    msgs = "ArcPy ERRORS:\n" + arcpy.GetMessages(2) + "\n"
    arcpy.AddError(pymsg)
    arcpy.AddError(msgs)
```

This approach to error handling is a relatively common structure for complex scripts, and it is widely used in this or slightly modified form.

## 7.10 Using other error-handling methods

In addition to a `try-except` statement for trapping errors in scripts, several other error-handling methods can be used. Some of them are covered in other chapters but they warrant further mention here:

*   Validating table and field names using the `arcpy.ValidateTableName()` and `arcpy.ValidateFieldName()` functions, respectively.
*   Checking for licenses for products using the `arcpy.CheckProduct()` function and for extensions using the `arcpy.CheckExtension()` function.
*   Checking for data locks—many geoprocessing tools will not run properly if data locks exist on the input.

## 7.11 Watching for common errors

Following are several common errors to look out for when you are scanning your scripts and examining your data.

### Common Python code errors

*   Simple spelling mistakes
*   Forgetting to import modules, such as `arcpy` or `os`
*   Case sensitivity—for example, `mylist` versus `myList`
*   Paths—for example, using a single backslash (\), such as C:\Data\newstreams.shp
*   Forgetting colons after statements (`for`, `while`, `else`, `try`, `except`)
*   Incorrect or inconsistent indentation
*   Conditional (==) versus assignment (=) statements

### Common geoprocessing-related errors

*   Forgetting to determine whether data exists. A small typo in the name of a workspace or feature class will cause a script to fail. Always double-check that the inputs to a script exist.
*   Forgetting to check for overwriting output. The default setting is not to overwrite outputs, so unless overwriting is specifically allowed, a script that attempts to overwrite existing files will not run. A common scenario is to run a script and it works (at least partially), but when you run it a second time, it fails because the result from the first run is being overwritten. Fixing this problem could be as simple as setting the `overwriteOutput` property of the `env` class to `True`.
*   Data is being used in another application. You may be trying to run a script, but it will not run because you are also using the data in ArcGIS Pro. This scenario is common because often you are exploring the data that is being used in the script. Closing ArcGIS Pro and trying the script again may resolve a script error.
*   Not checking the properties of parameters and objects returned by tools. For example, it may sound logical that the Get Count tool produces a count—that is, a number. But instead, it returns a `Result` object that is printed to the Results window, so you must use the `getOutput()` method to obtain the number. Similarly, distinctions between feature classes and feature layers may seem trivial, but they can be the difference between proper script execution and failure. Carefully examine script syntax, and determine the exact nature of the inputs and outputs.

It is worth noting that many geoprocessing-related errors can be prevented when using script tools or Python toolboxes. Validation for preventing invalid parameters is included in these tools.

Some of these suggestions may appear rudimentary, but the solutions often can be simple if you only know where to look. The syntax of a good Python script can be relatively simple, which is part of the beauty of using Python.

## Points to remember

*   Errors in geoprocessing scripts are bound to happen. These errors include syntax errors, exceptions, and logic errors. One of the benefits of Python IDEs such as PyCharm is that they provide interactive syntax checking and other code-checking features, which makes it easier to correct issues as you write your code. Although syntax errors are relatively easy to catch, your script may contain other types of errors that prevent proper script execution. Scripts can be made more robust by incorporating error-handling procedures.
*   Various debugging methods exist. Relatively simple approaches include carefully examining error messages, adding print messages to the code to review intermediate results, and selectively commenting out code. If these methods are not enough to identify and fix errors, a Python debugger can be used. A debugger allows you to carefully step through the code, line by line, to review error messages and examine the state of variables. Breakpoints often are used to step through larger blocks of code instead of evaluating a script line by line. Specific debugging procedures vary somewhat depending on the IDE being used.
*   A debugging procedure typically identifies where the error occurs but not exactly why it occurs. It is therefore good practice to always be aware of common errors, including Python coding errors and ArcGIS Pro geoprocessing errors.
*   Basic error-handling procedures include checking whether data exists, determining whether data inputs are the right type, checking for licenses and extensions, and validating table and field names. Typically, an `if` statement is used for this type of error handling.
*   It is nearly impossible to anticipate every type of error, and code that checks for such errors would become too cumbersome to write. Whenever something goes wrong in a script, an exception is automatically raised. These exceptions can be trapped using a `try-except` statement. This type of statement makes it possible to identify the type of error. Customized error-handling procedures can be implemented based on the error. Additional statements, including `else` and `finally`, can be added to the `try-except` statement to ensure efficient error trapping.
*   Built-in exceptions include the general `Exception` class as well as many other named exceptions. You can also create your own custom exceptions, which make your scripts more robust and easier to understand.
*   Error messages can be useful for identifying the nature of the error and how to fix the script. These include both general Python messages and error messages resulting from the `arcpy.ExecuteError` exception class.

## Key terms

*   <dfn class="calibre20">[breakpoint](#PythonScr-7.xhtml_breakpoint)</dfn>
*   <dfn class="calibre20">[commenting out code](#PythonScr-7.xhtml_commenting_out_code)</dfn>
*   <dfn class="calibre20">[custom class](#PythonScr-7.xhtml_custom_class)</dfn>
*   <dfn class="calibre20">[custom exception](#PythonScr-7.xhtml_custom_exception)</dfn>
*   <dfn class="calibre20">[debugger](#PythonScr-7.xhtml_debugger)</dfn>
*   <dfn class="calibre20">[debugging](#PythonScr-7.xhtml_debugging)</dfn>
*   <dfn class="calibre20">[error handling](#PythonScr-7.xhtml_error_handling)</dfn>
*   <dfn class="calibre20">[exception](#PythonScr-7.xhtml_exception)</dfn>
*   <dfn class="calibre20">[exception object](#PythonScr-7.xhtml_exception_object)</dfn>
*   <dfn class="calibre20">[indentation](#PythonScr-7.xhtml_indentation)</dfn>
*   <dfn class="calibre20">[logic error](#PythonScr-7.xhtml_logic_error)</dfn>
*   <dfn class="calibre20">[named exception](#PythonScr-7.xhtml_named_exception)</dfn>
*   <dfn class="calibre20">[spacing](#PythonScr-7.xhtml_spacing)</dfn>
*   <dfn class="calibre20">[syntax error](#PythonScr-7.xhtml_syntax_error)</dfn>
*   <dfn class="calibre20">[traceback](#PythonScr-7.xhtml_traceback)</dfn>
*   <dfn class="calibre20">[unnamed exception](#PythonScr-7.xhtml_unnamed_exception)</dfn>

## Review questions

*   Provide examples of some of the most common syntax errors.
*   What are exceptions? How does handling exceptions result in more robust scripts?
*   Describe some of the typical debugging procedures.
*   Explain the steps involved in using a Python debugger.
*   Explain the use of the `try-except` statement to handle exceptions.
*   Describe how the use of custom exceptions can make your code more robust.

# Chapter 8 Manipulating spatial and tabular data

## 8.1 Introduction

This chapter takes a closer look at the ArcPy data access module `arcpy.da` for working with data. This module allows control of an edit session, editing operations, cursor support, functions for converting tables and feature classes to and from NumPy arrays for additional processing, and support for versioning and replica workflows. This chapter focuses on cursors, which are used to iterate over rows in a table. Different types of cursors search records, add new records, and make changes to existing records. Search cursors carry out SQL query expressions in Python. The chapter also covers validation of text and field names.

## 8.2 Using cursors to access data

In chapter 6, you saw how list functions can be used to iterate over a set of values in a list, including feature classes, tables, and fields. A similar approach can be used with a cursor to work with the rows in a table. A <dfn id="PythonScr-8.xhtml_cursor" class="calibre20">cursor</dfn> is a database technology term for accessing a set of records in a table. Conceptually, it works the way list functions work, where a cursor is used to manipulate a list of records. A cursor can be used to iterate over the records in a table or to insert new records into a table. Records in a table are referred to as <dfn id="PythonScr-8.xhtml_row" class="calibre20">rows</dfn>. In ArcGIS Pro, cursors can also be used to read and write geometries to and from records, row by row.

The three types of cursors are search, insert, and update. These cursors have the following characteristics:

*   A <dfn id="PythonScr-8.xhtml_search_cursor" class="calibre20">search cursor</dfn> retrieves rows. This type of cursor finds specific records based on attribute values, similar to performing a query, as well as reads the geometry and attribute values of all records.
*   An <dfn id="PythonScr-8.xhtml_insert_cursor" class="calibre20">insert cursor</dfn> inserts rows. This type of cursor adds new rows to a table, which can then be populated with new attribute values and new geometry.
*   An <dfn id="PythonScr-8.xhtml_update_cursor" class="calibre20">update cursor</dfn> updates and deletes rows. This type of cursor modifies existing attribute values or deletes rows from a table.

Each type of cursor is created by the corresponding class of the `arcpy.da` module: `arcpy.da.SearchCursor`, `arcpy.da.InsertCursor`, and `arcpy.da.UpdateCursor`. All three cursors can work on a table, a table view, a feature class, or a feature layer. Table 8.1 describes the cursor methods of each class. All three cursor classes create a cursor object that can be used to access row objects. The methods supported by the cursor object depend on the type of cursor created.

Table 8.1: Cursor methods for each class

| Cursor Class | Method | Description |
| --- | --- | --- |
| da.SearchCursor | `reset()` | Resets the cursor back to the first row |
| da.InsertCursor | `insertRow(row)` | Inserts a row object into the table |
| da.UpdateCursor | `deleteRow()` | Removes a row from the table |
| `reset()` | Resets the cursor back to the first row |
| `updateRow(row)` | Updates the current row with a modified row object |

Cursors navigate only in a forward direction. If a script must make multiple passes over the data through iteration, the cursor must be reset. Cursors can iterate over the records in a table using a `for` loop or a `while` loop.

All three cursors have two required arguments: an input table and a list (or tuple) of field names. The general syntax for each cursor is as follows:

```
arcpy.da.InsertCursor(in_table, field_names, {datum_transformation}, 
                      {explicit})
```

```
arcpy.da.SearchCursor(in_table, field_names, {where_clause}, 
                      {spatial_reference}, {explode_to_points} 
                      {sql_clause}, {datum_transformation})
```

```
arcpy.da.UpdateCursor(in_table, field_names, {where_clause}, 
                      {spatial_reference}, {explode_to_points} 
                      {sql_clause}, {datum_transformation}, 
                       {explicit})
```

Each row retrieved from a table by using a cursor is returned as a list (or tuple) of field values, in the same order as specified by the `field_names` argument. The underlying logic is that a cursor is set to iterate over all the records in a table but using only a few specific fields that are needed for a given task. This feature limits the amount of processing needed when using cursors.

Following is an example of using a search cursor to iterate over the rows in a table. In the example code, the `SearchCursor` object retrieves the rows in a table. A `for` loop iterates over the rows in the table and prints the attribute values for a given field.

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.SearchCursor(fc, "STREET_NAME")
for row in cursor:
    print("Street name = {0}".format(row[0]))
```

The `field_names` parameter of the `SearchCursor` class is specified as a list or tuple of field names as strings. However, if only a single field is used, as is the case here, a single string can be used instead. Therefore, both `"STREET_NAME"` and `["STREET_NAME"]` are correct. For more than one field, the use of a list (or tuple) is required—e.g., `["STREET_NAME", "STREET_TYPE"]`.

Consider for a moment why `row[0]` is used here and not just `row`, even though only a single field is used to set the cursor. The reason is that the `SearchCursor` object returns a tuple of values. Therefore, you must use index zero [0] to obtain the first (and only) element of the tuple.

The attribute table of the roads feature class is shown in the figure.

![Attribute table of the roads feature class with a field called STREET_NAME.](OEBPS/image/ch08_fig001.jpg)

The script results in a printout that reads as follows:

```
Street name = DEW DROP
Street name = LION
Street name = HARRIER MARSH
Street name = POWELL
Street name = WEST
Street name = CLEAR LAKE
Street name = MARC TAYLOR
...
```

Working with these values is revisited later in this chapter.

Cursors also support `with` statements. A `with` statement has the advantage of guaranteeing closure, releasing data locks, and resetting iteration, regardless of whether the cursor finished running successfully. Data locks are revisited later in this section.

The previous example using a `with` statement is coded as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.SearchCursor(fc, "STREET_NAME") as cursor:
    for row in cursor:
        print("Street name = {0}".format(row[0]))
```

The following code illustrates how a new row is inserted. A cursor object is created using the `InsertCursor` class. Once the cursor is created, the `insertRow()` method is used to insert the values that the new row will comprise. The code is as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    cursor.insertRow(["NEW STREET"])
```

The new values must be specified as a list or tuple, even if only a single value is used.

You can insert multiple rows using a loop, as follows:

```
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    x = 1
    while x <= 5:
        cursor.insertRow(["NEW STREET"])
        x += 1
```

By default, the new rows are inserted at the bottom of the table. Fields in the table that are not included in the cursor are assigned the field’s default value. Typically, this value will be null, but this value varies with the database format, and any default values set using domains will also be applied.

Note that in this case, the insert cursor adds new rows and writes the new attribute values to the specified field, but no new geometry is created. Chapter 9 addresses writing geometries.

The update cursor updates or deletes the row at the current position of the cursor. The `updateRow()` method updates the row. After a row object is retrieved from the cursor, the row is modified as needed, and the modified row is passed to the table by calling the `updateRow()` method.

In the following example, the cursor object is created using the `UpdateCursor` class. In the `for` loop, the values of one field (Acres) in the row are updated using the values of another field (Shape_Area). If the Shape_Area field is in square feet, the value must be divided by 43,560 to obtain the area in acres. The row is updated using the `updateRow()` method on the row object.

```
import arcpy
fc = "C:/Data/study.gdb/zones"
with arcpy.da.UpdateCursor(fc, ["ACRES", "SHAPE_AREA"]) as cursor:
    for row in cursor:
        row[0] = row[1] / 43560
        cursor.updateRow(row)
```

Two fields are used here when setting the cursor object. In the example code, `row[0]` refers to the first field (“`ACRES`”) and `row[1]` refers to the second field (“`SHAPE_AREA`”). The new value of `row[0]` is calculated using the existing value of `row[1]`. Any existing values in the Acres field will be overwritten.

The `deleteRow()` method deletes the row at the current position of the `UpdateCursor`. After the cursor retrieves the row object, calling the `deleteRow()` method deletes the row, as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.UpdateCursor(fc, "STREET_NAME") as cursor:
    for row in cursor:
        if row[0] == "MAIN ST":
            cursor.deleteRow()
```

Insert and update cursors support editing operations, and as a result, a lock is set on the table when the cursor object is created. <dfn id="PythonScr-8.xhtml_data_lock" class="calibre20">Data locks</dfn> prevent multiple processes from changing the same table at the same time in two different applications. The two types of locks are shared and exclusive. A <dfn id="PythonScr-8.xhtml_shared_lock" class="calibre20">shared lock</dfn> is applied when a table or dataset is accessed. For example, opening a feature class in ArcGIS Pro and performing a query results in a shared lock on the dataset. Multiple shared locks can exist, but no exclusive locks are permitted if a shared lock already exists. An <dfn id="PythonScr-8.xhtml_exclusive_lock" class="calibre20">exclusive lock</dfn> is applied when changes are being made to a table or dataset. Examples include editing and saving a feature class in ArcGIS Pro, changing the schema of a table or feature class in ArcGIS Pro, and using an insert or update cursor on a feature class in Python.

Insert and update cursors apply an exclusive lock to a table or feature class, preventing other processes from making changes. In addition, insert and update cursors cannot be applied if an exclusive lock already exists. For example, two scripts cannot simultaneously create an insert or update cursor on the same dataset.

Once a script creates an exclusive lock, the lock persists until the script releases the lock. The lock can be released in several ways:

**Option 1:** Using the cursor inside a `with` statement, which guarantees closure and release of database locks. This is the recommended approach.

**Option 2:** Deleting the cursor explicitly by using a `del` statement.

**Option 3:** Calling the `reset()` method on the cursor, which is available for the `SearchCursor` and `UpdateCursor` classes of `arcpy.da`.

Each of these approaches is illustrated with examples. Here is the earlier example using a `with` statement:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    cursor.insertRow(["NEW STREET"])
```

The same example using a `del` statement is as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.InsertCursor(fc, "STREET_NAME")
cursor.insertRow(["NEW STREET"])
del cursor
```

Without the `del` statement, a lock could needlessly block other applications or scripts from accessing the dataset. The `del` statement is not needed when the cursor is used inside a `with` statement.

A common error is to include the `del` statement inside an earlier iteration, which deletes the variable before the iteration over all the rows is completed. Consider the following example:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
    del cursor
```

In this example, the `del` statement is indented, and therefore the cursor variable is deleted after the first iteration. The correct script is as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
del cursor
```

The same example using the `reset()` method is as follows:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
cursor.reset()
```

The `reset()` method is available only for the search and update cursors of `arcpy.da`. It resets the cursor back to the first row. This reset makes it possible to perform a second iteration using the same cursor. This task is not common because most tasks require only a single iteration.

## 8.3 Using SQL expressions in Python

One of the most common steps in geoprocessing is to apply a query using <dfn id="PythonScr-8.xhtml_Structured_Query_Language_(SQL)" class="calibre20">Structured Query Language (SQL)</dfn>. SQL defines one or more criteria based on attributes, operators, and calculations. For example, SQL is used in ArcGIS Pro geoprocessing tools such as the Select tool and the Select Layer By Attributes tool.

SQL queries can be carried out in Python using the `SearchCursor` class. The syntax for the `SearchCursor` class is as follows:

```
arcpy.da.SearchCursor(in_table, field_names {where_clause}, 
                      {spatial_reference}, {explode_to_points}, 
                      {sql_clause}, {datum_transformation})
```

The optional `where_clause` parameter consists of a SQL expression. SQL syntax can vary slightly depending on the type of dataset being queried, and the same syntax rules apply when SQL is used in the search cursor parameters.

The following code shows an example of using a SQL expression:

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.SearchCursor(fc, ["STREET_NAME", "CLASSCODE"], 
                           '"CLASSCODE" = 1') as cursor:
    for row in cursor:
        print(row[0])
```

Notice that the `where_clause` parameter is `'"CLASSCODE" = 1'`. The actual SQL WHERE clause is `"CLASSCODE" = 1`, which uses double quotes around the field name. But the `where_clause` parameter of the search cursors must be a string; therefore, single quotes are placed around the entire SQL WHERE clause.

Field delimiters vary depending on the data format, which can be a source of confusion. For example, although file geodatabases and shapefiles use double quotes (`"CLASSCODE"`), enterprise geodatabases don’t use any field delimiters (`CLASSCODE`). To avoid confusion, use the `arcpy.AddFieldDelimiters()` function. The syntax of this function is

```
arcpy.AddFieldDelimiters(datasource, field)
```

The function recognizes the type of dataset being used, such as a shapefile or enterprise geodatabase, and adds the correct delimiters. In the following example code, the field name is first assigned to a variable, and the `AddFieldDelimiters()` function adds the correct delimiters to the field name before using it in a SQL expression. To improve legibility, a variable is also used for the `where_clause` parameter:

```
import arcpy
fc = "C:/Data/zipcodes.shp"
fieldname = "CITY"
delimfield = arcpy.AddFieldDelimiters(fc, fieldname)
sqlwhere = delimfield + " = 'LONGWOOD'"
with arcpy.da.SearchCursor(fc, ["NAME", "CLASSCODE"], 
                           sqlwhere) as cursor:
    for row in cursor:
        print(row[0])
```

A brief note about the `where_clause` is in order. The actual SQL WHERE clause here would be `"CITY" = 'LONGWOOD'`. In this statement, `"CITY"` is the name of the field in double quotes, and `'LONGWOOD'` is the value of interest. Because the value is a string, it must be in single quotes as part of SQL syntax. Then to use the clause as the `where_clause` parameter, the entire expression must be a string. This requirement presents an issue because both types of quotation marks would result in a syntax issue. Neither `""CITY" = 'LONGWOOD'"` or `'"CITY" = 'LONGWOOD''` results in the correct string because of inconsistent use of quotation marks. One solution is to use an <dfn id="PythonScr-8.xhtml_escape_character" class="calibre20">escape character</dfn> (`\`) to make sure the quotation marks are read correctly. The correct string is

```
sqlwhere = "\"CITY\" = 'LONGWOOD'"
```

In this code, the escape character ensures that `"CITY"` is read correctly as the field name. The `AddFieldDelimiters()` function makes use of the escape characters unnecessary and makes writing the `where_clause` parameters somewhat less confusing.

An alternative is the use of <dfn id="PythonScr-8.xhtml_triple_quotes" class="calibre20">triple quotes</dfn> in Python. The original expression `"CITY" = 'LONGWOOD'` is surrounded by triple quotes, which also enforces that the expression is read as a string:

```
sqlwhere = """"CITY" = 'LONGWOOD'"""
```

Triple quotes are also used in Python to organize long strings on multiple lines, including for documentation strings (docstrings) inside a script, but the functionality is used here to enforce the use of a string, regardless of which quotation marks are used in between the pair of triple quotes. Triple quotes can use double quotes (`""" """`) or single quotes (`''' '''`). Whether you use escape characters (`\`) or triple quotes is mostly a matter of preference.

SQL is commonly used in tool functions as well—for example, in the Select tool. The generic syntax of the Select tool is

```
Select(in_features, out_feature_class, {where_clause})
```

The `where_clause` parameter is a SQL expression, and to avoid confusion over the proper field delimiters, the following example code uses the `AddFieldDelimiters()` function:

```
import arcpy
infc = "C:/Data/zipcodes.shp"
fieldname = "CITY"
outfc = "C:/Data/zip_select.shp"
delimfield = arcpy.AddFieldDelimiters(infc, fieldname)
arcpy.Select_analysis(infc, outfc, delimfield + " = 'LONGWOOD'")
```

In addition to a SQL WHERE clause, you can also use a limited number of other <dfn id="PythonScr-8.xhtml_SQL_clause" class="calibre20">SQL clauses</dfn>. Both the `SearchCursor` and `UpdateCursor` classes have the optional `sql_clause` parameter. Supported clauses include DISTINCT, GROUP BY, ORDER, and TOP. These clauses give you more control over the results. To use these <dfn id="PythonScr-8.xhtml_SQL_keyword" class="calibre20">SQL keywords</dfn> effectively, a brief look at how <dfn id="PythonScr-8.xhtml_SQL_statement" class="calibre20">SQL statements</dfn> are written is needed. The basic structure of a SQL statement used in ArcGIS Pro is

SELECT * FROM <table> WHERE <condition>

This basic structure selects records from a database table. The wildcard * means all fields are included by default, and the condition is the WHERE clause. Additional keywords can be added to this statement—for example, ORDER BY. This SQL keyword allows you to sort the results in ascending order, as follows:

SELECT * FROM <table> WHERE <condition> ORDER BY <field>

This statement sorts the result based on the values in a specific field. The ORDER BY keyword comes after the WHERE clause and is referred to as a <dfn id="PythonScr-8.xhtml_postfix_clause" class="calibre20">postfix clause</dfn>.

Another example of a SQL keyword is TOP, which allows you to select a specific number of records, as follows:

SELECT TOP 5 * FROM <table> WHERE <condition>

This statement selects only the first five records that meet the condition. The TOP keyword comes before the WHERE clause and is referred to as a <dfn id="PythonScr-8.xhtml_prefix_clause" class="calibre20">prefix clause</dfn>.

Returning to Python and ArcPy, the cursor classes support only a limited number of SQL keywords. DISTINCT and TOP are prefix clauses, and ORDER BY and GROUP BY are postfix clauses. The `sql_clause` parameter consists of a pair of SQL prefix and postfix clauses organized in a list or tuple. If you want to use only one clause, the other one would be specified as `None`.

For example, the following code uses the ORDER BY keyword to sort the results in ascending order:

```
import arcpy
fc = "C:/Data/study.gdb/roads""
fields = "STREET_NAME"
sql = (None, "ORDER BY STREET_NAME")
with arcpy.da.SearchCursor(fc, fields, sql_clause=sql) as cursor:
    for row in cursor:
        print(row[0])
```

The result prints the street names in ascending order:

```
BIRD HOUSE
BIRD HOUSE
CEDAR BEND
CLEAR LAKE
CLEAR LAKE
CLEAR LAKE
COMANCHE
DEW DROP
EAGLES NEST
...
```

The DISTINCT keyword selects only distinct (i.e., unique) values and removes any duplicates. DISTINCT is a prefix clause that can be used in combination with a postfix clause, as follows:

```
sql = ("DISTINCT", "ORDER BY STREET_NAME")
```

The result prints the street names in ascending order but with duplicates removed:

```
BIRD HOUSE
CEDAR BEND
CLEAR LAKE
COMANCHE
DEW DROP
EAGLES NEST
...
```

The use of the `sql_clause` parameter does not exclude the use of the `where_clause` parameters at the same time. You can combine the SQL WHERE clause with any combination of the SQL prefix and postfix clauses in the same cursor.

The use of these keywords has limitations. First, not all data formats support them. DISTINCT and ORDER BY are supported only in geodatabases, not in formats such as shapefiles and DBF tables. TOP is supported only by SQL Server databases. Second, you can use only one prefix and one postfix clause at a time because the parameter must consist of a pair of values in a list or tuple.

Although the SQL clauses provide additional functionality, they represent only a small fraction of the keywords available in SQL. ArcPy does not give you full access to the functionality of SQL through cursors. On the other hand, the keywords provide functionality that is not available through the regular SQL options in geoprocessing tools in ArcGIS Pro.

Finally, it should be noted that much of the functionality provided by the `sql_clause` parameter can be accomplished using Python functions. For example, if you read the values as a Python list, you can use the built-in sorting functions. The following code shows how this is accomplished:

```
import arcpy
fc = "C:/Data/study.gdb/roads""
fields = "STREET_NAME"
mylist = []
with arcpy.da.SearchCursor(fc, fields) as cursor:
    for row in cursor:
        mylist.append(row[0])
mylist.sort()
print(mylist)
```

The script creates a new empty list, and in the `for` loop, the values for each record are added to the list using the `append()` method. The list is then sorted using the `sort()` method. Similar approaches can be used to replicate the functionality of other SQL keywords.

## 8.4 Working with table and field names

When working with many datasets, it is important to determine whether tables and fields have a valid and unique name. This is especially important when creating data in a geodatabase to avoid accidentally overwriting data. The `Exists()` function covered in chapter 6 can determine whether a specific table is unique to a given workspace, but several other functions can ensure database integrity.

Tables must have a valid name, which means the name cannot contain an invalid character (such as a space) or have an invalid starting character (such as a number). The `arcpy.ValidateTableName()` function obtains a valid table name for a specific workspace. The syntax of this function is

```
arcpy.ValidateTableName(name, {workspace})
```

The function takes a table name and a workspace and returns a valid table name for the workspace. If the table name is already valid, the function returns a string that is the same as the input. If the input name contains invalid characters, they are replaced by an underscore (_). Specific databases also may have words that are reserved and cannot be used in a table name (such as the word “table” itself).

For example, the following script determines whether `new roads` is a valid table name for a file geodatabase:

```
import arcpy
tablename = arcpy.ValidateTableName("new roads", "C:/Data/study.gdb")
print(tablename)
```

In this example, the value `new_roads` is returned for the table name. An underscore is added because the table name cannot contain spaces. Table names commonly are validated when moving data from one workspace to another. For example, the following code uses the Copy Features tool to copy all shapefiles from a folder to a geodatabase. The .shp file extension is removed from the file name using the `baseName` property, and the names are validated before copying the shapefiles to feature classes, as follows:

```
import arcpy
import os
arcpy.env.workspace = "C:/Data"
outworkspace = "C:/Data/study.gdb"
fclist = arcpy.ListFeatureClasses()
for shapefile in fclist:
    fcname = arcpy.Describe(shapefile).baseName
    newfcname = arcpy.ValidateTableName(fcname, outworkspace)
    outfc = os.path.join(outworkspace, newfcname)
    arcpy.CopyFeatures_management(shapefile, outfc)
```

One thing to note about this example is that the script effectively uses two workspaces. The first workspace is set to C:\Data using `arcpy.env.workspace`. This workspace makes it possible to list all the feature classes in this folder. However, the target location for copying is a geodatabase—i.e., C:\Data\study.gdb, which is the second workspace. It is not possible to use two workspaces at the same time using `arcpy.env.workspace`, so to avoid directly entering the full path of the second workspace, the path is assigned to a variable. Also note that the second workspace is used for the second parameter of the `ValidateTableName()` function to ensure the correct workspace type (i.e., geodatabase) to validate the table name.

An alternative approach is to use `arcpy.env.workspace` to set the second workspace after the first workspace is no longer needed—i.e., once the list of feature classes (i.e., shapefiles) is created. The alternative solution is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data"
fclist = arcpy.ListFeatureClasses()
arcpy.env.workspace = "C:/Data/study.gdb"
for shapefile in fclist:
    fcname = arcpy.Describe(shapefile).baseName
    outfc = arcpy.ValidateTableName(fcname)
    arcpy.CopyFeatures_management(shapefile, outfc)
```

The code examples also illustrate that `ValidateTableName()` works on feature classes, not only on stand-alone tables as the name might suggest.

A similar approach can be applied to field names using the `arcpy.ValidateFieldName()` function. Fields cannot be added unless their name is valid, so unless field names are validated first, a script may fail during execution. The syntax for this function is

```
arcpy.ValidateFieldName(name, {workspace})
```

The `ValidateFieldName()` function takes a field name and a workspace and returns a valid field name for the workspace. Invalid characters are replaced by an underscore. The following code validates the name of a new field, and then uses the returned value to add the new field using the Add Field tool:

```
import arcpy
import os
fc = "C:/Data/roads.shp"
fieldname = arcpy.ValidateFieldName("NEW%^", os.path.dirname(fc)))
arcpy.AddField_management(fc, fieldname, "TEXT", "", "", 12)
```

In this example, the string `"NEW%^"` is replaced by `"NEW__"`.

Like the `ValidateTableName()` function, the `ValidateFieldName()` function does not determine whether the field name exists, so a script could still fail, or an existing field could still be overwritten. To determine whether a field name exists, the `ListFields()` function creates a list of the fields in a table or feature class, and the new field name can be compared against this list.

An alternative for determining whether a table name exists is to use the `arcpy.CreateUniqueName()` function. This function creates a unique name in the specified workspace by appending a number to the input name. This number is increased until the name is unique. For example, if the name “Clip” already exists, the `CreateUniqueName()` function changes it to “Clip0”; if this name also exists, the function changes the name to “Clip1,” and so on. This function can create unique table names only within a workspace. It does not work for field names. For example:

```
import arcpy
arcpy.env.workspace = "C:/Data"
unique_name = arcpy.CreateUniqueName("buffer.shp")
arcpy.Buffer_analysis("roads.shp", unique_name, "100 FEET")
```

When this code is run the first time and the file buffer.shp does not exist, the resulting feature class is called buffer.shp. When the code is then run a second time, the resulting feature class is called buffer0.shp. This function provides an alternative to overwriting existing files using the `overwriteOutput` property of the `env` class.

You may notice that most geoprocessing tool dialog boxes in ArcGIS Pro use a similar approach to providing default names for output datasets. For example, when the Clip tool is run on a feature class, the output, by default, is the name of the input feature class followed by _Clip, such as rivers_Clip. When the Clip tool is run again on the same feature class and the workspace has not been altered, the default name becomes rivers_Clip1.

## 8.5 Parsing table and field names

The ArcGIS Pro geoprocessing environment always uses fully qualified names for feature classes and tables. For example, to process a feature class called roads, a geoprocessing tool must know not only the name, but also the path, the name of the database, and the owner of the data. This information is essential when working with geodatabases. Splitting the fully qualified name for a dataset into its components is commonly referred to as <dfn id="PythonScr-8.xhtml_parsing" class="calibre20">parsing</dfn>. The `arcpy.ParseTableName()` function can be used for this task. The syntax of this function is

```
arcpy.ParseTableName(name, {workspace})
```

The `ParseTableName()` function returns a single string with the database name, owner name, and table name, each separated by a comma. For example, the following code uses the `ParseTableName()` function on a list of feature classes to obtain the components of the fully qualified name, and then splits these components into a list:

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    fullname = arcpy.ParseTableName(fc)
    namelist = fullname.split(", ")
    databasename = namelist[0]
    ownername = namelist[1]
    fcname = namelist[2]
    print(databasename)
    print(ownername)
    print(fcname)
```

A similar approach can be used to split the fully qualified name of a field in a table into its components using the `arcpy.ParseFieldName()` function. This function returns a single string with the database name, owner name, table name, and field name, each separated by a comma.

## 8.6 Python expressions for field calculations

In addition to the use of ArcPy to write scripts for tasks such as geoprocessing and other workflows, Python is also used in other parts of ArcGIS Pro. Several tools use Python to write expressions as one of the tool parameters. These tools include Calculate Field, Calculate Fields, and Calculate Value.

Consider the example of the Calculate Field tool, one of the most widely used tools in typical GIS workflows.

![Calculate Field tool dialog box.](OEBPS/image/ch08_fig002.jpg)

The Calculate Field tool is used to calculate the values of a field in a table. It can consist of a single value that is identical for every record, or it can be based on the values in other fields, including several operators. A “calculation,” in this context, consists of more than just the manipulation of numerical values and includes other data types such as strings, dates, and geometry.

The Calculate Field tool supports four types of expressions: Python, Arcade, SQL, and VBScript. Python is the default and is the most widely used. Arcade is an expression language specifically written by Esri for use in the ArcGIS platform. Arcade has some of the same functionality as other scripting languages, such as Python and JavaScript, but it has fewer security vulnerabilities. Because Arcade is employed for a small number of specific tasks compared with a general-purpose scripting language, it is also relatively simple. An example of using an Arcade expression in a Python script is included toward the end of this section. SQL expressions are supported only by feature services hosted in ArcGIS Online and enterprise geodatabases and are not discussed here.

When using the Calculate Field tool, the field to be calculated needs to exist, and the existing values are overwritten.

The simplest example of an expression is to enter the same value for every record. For example, to write a string to a field, the expression consists of a Python string:

```
TEXTFIELD = "Sample text"
```

Both double quotes and single quotes can be used. A string without quotation marks results in an error. The completed tool dialog box is shown in the figure.

![Calculate Field tool dialog box with input parameters and Python expression completed.](OEBPS/image/ch08_fig003.jpg)

In the completed tool dialog box, you choose the field of interest as the Field Name parameter—e.g., TEXTFIELD. Once a field is chosen, the name of the field shows up on top of the expression box—i.e., TEXTFIELD =. You can then type the expression below it. For example, to enter the expression `TEXTFIELD = "Sample text"`, you enter only `"Sample text"` as the expression because the `TEXTFIELD =` portion is already part of the tool dialog box. In the examples that follow, the complete expression is included to show the field name.

![Completed Python expression TEXTFIELD = “Sample text”.](OEBPS/image/ch08_fig004.jpg)

To write a number to a field, the expression consists of an integer or float:

```
NUMFIELD = 123.456
```

The data type of the field is important because it determines which values are valid. For example, a TEXT field can contain both strings and numbers (as strings), but a numeric field (SHORT, LONG, FLOAT, DOUBLE) cannot contain strings. Understanding data types is relevant because the built-in validation of the Calculate Field tool does not consider the data type of the field. When you click on the Verify icon (green check mark), the expression is validated without considering the data type of the field. Therefore, the expression may be valid (i.e., use correct Python syntax), but the tool results in an error because the data type is not meaningful. For example, consider writing a string to a numeric field:

```
NUMFIELD = "TEST"
```

The expression is considered valid, but running the tool fails and reports an error:

```
Failed on input OID 1, could not write value 'TEST' to output field NUMFIELD.
```

Many expressions don’t consist of the same value for every record but use the values of other fields. For example, you can copy the values of an existing field without making any changes. Fields in the table must be referenced using the field name surrounded by exclamation points, as follows:

```
TEXTFIELD = !CODE!
```

The expression copies the values of the CODE field to the field chosen in the tool—i.e., TEXTFIELD.

The use of exclamation points takes a bit of getting used to because it is unique to how fields are referenced in these expressions. You are writing Python code, but for the code to use the existing fields, you must use the exclamation points. This syntax will not work in a regular Python IDE.

You can perform calculations by using an operator. Consider a field called ACRES, which is calculated using the values in the Shape_Area field in square feet. The conversion is calculated as follows:

```
ACRES = !Shape_Area! / 43560
```

All regular Python operators can be used, including addition (`+`), subtraction (`−`), multiplication (`*`), division (`/`), floor division (`//`), modulo (`%`), and exponent (`**`). You can add spaces to improve legibility, but spaces do not impact the expression. Except for the use of exclamation points to reference existing field names, regular Python syntax applies.

When working with strings, you can use string methods to manipulate the values. String methods use Python’s regular `<object>.<method>` dot notation, in which the object is the reference field. For example, the following code creates a lowercase string of the values in the reference field:

```
TEXTFIELD = !CODE!.lower()
```

Indexing and slicing can also be used. The following example copies only the first three characters of an existing string:

```
TEXTFIELD = !CODE![:3]
```

You can also use several of Python’s built-in functions, including `max()`, `min()`, `round()`, and `sum()`. The following example calculates the maximum value from a list of fields:

```
max([!NUM1!, !NUM2!, !NUM3!])
```

Python’s built-in modules can be used directly, including `math`. Consider an existing field called VALUE, whose numbers must be <dfn id="PythonScr-8.xhtml_log-transformed" class="calibre20">log-transformed</dfn>, or transformed to their logarithmic values, and the new numbers must be written to a field called LOG_VALUE:

```
LOG_VALUE = math.log(!VALUE!)
```

Many of Python’s other built-in modules are useful for creating expressions, including `datetime`, `random`, `time`, and several others. You do not need to import these modules first to use them in an expression as you must do in a script.

In addition to working with the values of existing fields in the table, you can also use properties from the geometry object. This is similar to using the `SHAPE@` token when using cursors as explained in more detail in chapter 9\. For example, the following expression uses the `area` property to write the area of each feature to a field called AREA:

```
AREA = !Shape.area!
```

Note that this version is different from the earlier !Shape_Area!, which references a field called Shape_Area, which is part of the fields of any polygon geodatabase feature class. The preceding expression references the geometry object through the Shape field and then uses the property for area.

Unit conversions are built in, which is convenient. The following code calculates the area directly into acres:

```
ACRES = !Shape.area@acres!
```

Other properties include `type`, `extent`, `centroid`, `firstPoint`, `lastPoint`, `length`, `isMultipart`, and `partCount`. For example, the following expression determines the number of parts for each feature and writes this number to a field called PCOUNT:

```
PCOUNT = !Shape.partCount!
```

Many typical expressions can be written as a single line of code. More complex expressions can be built using the code block. This feature allows you to write a custom function in Python to carry out more elaborate calculations.

The following example illustrates how to write this type of function. The expression calls the function and passes the argument. In the following example, the custom function is called m2_to_ft2, and the argument is the area of the feature (in square meters) as a floating-point number. The function converts the area from square meters to square feet.

```
Area_SQFT = m2_to_ft2(!Shape.area!)
```

This function uses the math module so this module must be imported in the code block, as follows:

```
import math
```

The custom function is defined in the code block by using the `def` keyword followed by the name of the function and the argument (if any) in parentheses. In this case, the argument is the area of the feature. This variable is called “area” in the following example, but it could be called something else:

```
def m2_to_ft2(area):
```

The line of code with the `def` statement ends with a colon, and what follows is an indented block of code to carry out the function itself. In this example, the area in square meters is converted to square feet. This value must be returned from the function using a `return` statement, as follows:

```
 return math.pow(3.2808, 2) * area
```

The completed expression and code block are shown in the figure.

![Expression and code block for converting area in square meters to square feet using the same code as in the text.](OEBPS/image/ch08_fig005.jpg)

Determining the area in square feet can also be accomplished using a single-line expression, but the example illustrates how a code block works.

A more elaborate example follows that uses the values of an existing text field to assign numerical codes. This is like a reclassification in raster but now applied to the values of a table. In the example, unique land-use categories are assigned an integer value using an `if-else` structure. The expression references the existing LU_TXT text field that contains the descriptive categories, and the numerical values are written to the LU_NUM field. The expression is

```
LU_NUM = reclass(!LU_TXT!)
```

And the code block is as follows:

```
def reclass(landuse):
    if (landuse == "GOVERNMENT"):
        return 1
    elif (landuse == "INSTITUTIONAL"):
        return 2
    else:
        return 3
```

In most cases, running code in the expression or in the code block produces the same result. An exception is when working with random numbers. Consider the Python code to create a random number between 0 and 100:

```
random.random() * 100
```

You can run this code as an expression to write the results to a field:

```
RAND100 = random.random() * 100
```

Although this code produces a random number, the result is the same for every record since the `random()` function of the `random` module is only called once. How to obtain a different random number for every record? This calls for a <dfn id="PythonScr-8.xhtml_custom_function" class="calibre20">custom function</dfn>. The expression is

```
RAND100 = rand()
```

This expression calls a custom function called `rand()` but does not pass any arguments. The code block is as follows:

```
import random
def rand():
    return random.random() * 100
```

The code looks identical, but by using a custom function, the `random()` function is called for every record in the table.

These code blocks can become elaborate. You can export the code to a .cal file, and these .cal files can be imported again later. A .cal file is a text file with the contents of both the expression and the code block formatted for importing. Although a .cal file is not a Python script file, you can open it as a text file and work with the Python code.

Earlier examples have already illustrated that you can work with geometry objects in expressions. Not only can you read properties, but you can also modify them. The following example illustrates how to use a code block to shift the x-coordinate of a point feature by a certain distance.

To work with geometry objects, the field name must be set to the Shape field. This syntax is comparable to setting a cursor using `SHAPE@`. The expression calls a custom function:

```
Shape = shift(!Shape!)
```

The code block defines a custom function that shifts the x-coordinate by 25 units (of the coordinate system):

```
def shift(shape):
    point = shape.getPart(0)
    point.X += 25
    return point
```

This code requires a bit of explanation. First, the Shape field is used, meaning the actual geometry object, rather than just a property, is being referenced. Referencing the geometry object is required because the geometry of the feature is being modified. Second, the geometry object is passed to the function. Third, in theory, the feature could consist of multiple parts, so the `getPart()` method is used with index zero [0], to get the first (and only) part of the geometry, which is a point. Finally, the x-coordinate of the point feature is shifted, and the new point is returned.

Because the Calculate Field tool makes changes to the data, the edits to the geometry are written to the feature class in a similar way to attribute values.

This code block is relatively complicated, and the same task can be accomplished using cursors. Chapter 9 revisits the use of cursors to read and write geometries in more depth.

Several useful elements to assist with writing expressions and code blocks are built into the Calculate Field tool under the Helpers section of the tool dialog box. This section lists commonly used code elements such as functions of the math module (e.g., `math.log()`) and methods for string objects (e.g., `lower()`). The section also includes elements to assist with writing code blocks, including `if-else`, `for`, `while`, and others, as well as templates for common tasks. For example, there is a code block template to create a sequential number. The expression calls a custom function, as follows:

```
NEWID = SequentialNumber()
```

The code block defines a custom function, as follows:

```
rec = 0
def SequentialNumber():
    global rec
    pStart = 1
    pInterval = 1
    if (rec == 0):
        rec = pStart
    else:
        rec = rec + pInterval
    return rec
```

The code uses the `global` keyword, which makes it possible to modify a variable outside the current scope. By defining the variable rec as a global variable inside the function, the variable can be used outside the function.

The result is shown in the figure.

![Expression and code block for creating a sequential number using the same code as in the text.](OEBPS/image/ch08_fig006.jpg)

Additional examples can be found in the ArcGIS Pro help pages under the topic “Calculate Field Python Examples.”

The examples so far have shown how to write the Python expression in the tool dialog box of the Calculate Field tool. Because this is a regular geoprocessing tool, it is also a function in ArcPy. The syntax of the tool is as follows:

```
CalculateField(in_table, field, expression, {expression_type}, 
               {code_block}, {field_type}, {enforce_domains})
```

The syntax does not follow the design of the tool dialog box exactly because the expression type is listed after the expression in the syntax, but it is shown before the expression in the tool dialog box. This is because the expression type has a default—i.e., Python. Note that the expression type is referred to as Python in the tool dialog box, but when using the function in a script, the correct expression type is written as `PYTHON3`. Because it is the default, there is typically no need to use it.

Consider the earlier example in which the values are copied from one field to another. The following script adds a new text field to a feature class and uses the Calculate Field tool to copy the values from the existing field CODE to the new field, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "NEWCODE", "TEXT", "", "", "20")
arcpy.CalculateField_management(fc, "NEWCODE", "!CODE!")
```

Any of the expressions discussed earlier could be used as well. Working with code blocks, however, is a bit different because a code block consists of multiple lines. The solution is to use a string variable that spans across multiple lines using triple quotes, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "LU_NUM", "SHORT")
expression = "reclass(!LU_TXT!)"
codeblock = """
def reclass(landuse):
    if (landuse == "GOVERNMENT"):
        return 1
    elif (landuse == "INSTITUTIONAL"):
        return 2
    else:
        return 3"""
arcpy.CalculateField_management(fc, "LU_NUM", expression, "", 
                                codeblock)
```

Although field values can be updated using the Calculate Field tool, an alternative solution is to use an update cursor. For example, in the previous example in which the LU_NUM field is updated based on the values in the LU_TXT field, you set the update cursor on these two fields, and then use a similar `if-else` structure to assign the new value.

For comparison, the code solution using an update cursor is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "LU_NUM", "SHORT")
with arcpy.da.UpdateCursor(fc, ["LU_TXT", "LU_NUM"]) as cursor:
    for row in cursor:
        if row[0] == "GOVERNMENT":
            row[1] = 1
        elif row[0] == "INSTITUTIONAL":
            row[1] = 2
        else:
            row[1] = 3
        cursor.updateRow(row)
```

Both solutions are equally valid, although the solution using the update cursor is shorter because it does not require creating the custom function.

A brief mention of Arcade is in order because Arcade expressions can be used in a Python script. Consider the earlier example in which a field is log-transformed. This task can be accomplished using the following Python expression in the Calculate Field tool:

```
LOG_VALUE = math.log(!VALUE!)
```

Arcade expressions also refer to field names, but the field name is preceded by `$feature`. Arcade has many built-in functions, including `log()`. The Arcade expression to accomplish the same calculation is as follows:

```
LOG_VALUE = log($feature.VALUE)
```

In addition to differences in syntax, when writing Arcade expressions in the Calculate Field tool, you use just one block of code instead of separate entries for an expression and a code block. In the Tool dialog box, this code looks like that in the figure.

![Calculate Field tool dialog box with an Arcade expression that is the same as in the text.](OEBPS/image/ch08_fig007.jpg)

You can also use an Arcade expression in a script, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
expression = "log($feature.VALUE)"
arcpy.CalculateField_management(fc, "LOG_VALUE", expression, 
                                "ARCADE")
```

Using Arcade expressions in a Python script has little benefit, and they could easily be rewritten in Python with minor modifications. But this feature makes it possible to reuse already existing, more elaborate Arcade expressions.

## 8.7 Working with text files

So far, most of the data you have worked with in this book, such as paths, values, lists of values, and more, is located inside the script itself or inside data files in GIS format, such as shapefiles, geodatabases, and database tables. In many cases, however, data is also located in plain text files or other tabular data formats. Python has several functions to work with different formats. In many cases, these files come from other applications, and Python can be used to manipulate these files for use in ArcGIS Pro. This section examines the use of plain text files (.txt).

You can open text files using the `open()` function, which has the following syntax:

```
open(name, {mode}, {buffering})
```

The only required argument is a file name, and the function returns a file object. For example, the following code opens an existing text file from disk:

```
f = open("C:/Data/sample.txt")
```

Using only a file name as a parameter returns a file object you can read from. If you want to do something else, such as write to the file, it must be stated explicitly by specifying a <dfn id="PythonScr-8.xhtml_mode" class="calibre20">mode</dfn>. The most common values for mode are as follows:

`r`: read mode

`w`: write mode

`+`: read/write mode (added to another mode)

`b`: binary mode (added to another mode—e.g., rb, wb, and others)

`a`: append mode

If no mode argument is provided, the read mode is used by default. Write mode allows you to write to the file. Read/write mode can be added to any of the other modes to indicate both reading and writing are allowed. Binary mode allows you to change the way a file is handled. By default, Python assumes you are dealing with text files, which contain characters. If you are working with some other kind of file such as an image, you can add `b` to the mode—for example, `"rb"`. Append mode means that any data written to the file is automatically added to the end of the file.

The buffering parameter controls the buffering of the files. When buffering is used, Python may use memory instead of disk space to improve performance. For modest file sizes, buffering normally is not needed.

To create a new text file, you can use the `open()` function and specify write mode:

```
f = open("C:/Data/mytext.txt", "w")
```

Several file methods exist to manipulate the contents of a text file, including `write()`, `read()`, and `close()`. Consider the following example:

```
f = open("C:/Data/mytext.txt", "w")
f.write("Geographic Information Systems")
f.close()
```

Running this code creates a new file object. If the file mytext.txt already exists, the existing file will be overwritten, so be careful. If you are creating files in this manner in scripts that are to be used by others, you may need to add a check to determine whether the files already exist. The `write()` method writes a string to the file, and the `close()` method closes the file (and saves its contents).

The code for reading a file is as follows:

```
f = open("C:/Data/mytext.txt")
f.read()
```

The result is

```
'Geographic Information Systems'
```

When opening a file just to read its contents, it is not necessary to specify a mode because read mode is the default. The `read()` method is used to read the contents of the text file. When no argument is specified, the script reads the entire contents of the file. An optional argument can be supplied to indicate the number of characters to be read.

Most text files consist of multiple lines, and several file methods can be used to work with lines. You can read a single line using the `readline()` method. To read all the lines of a file and have them returned as a list, you can use the `readlines()` method.

Next, consider some examples. Consider the text file, as shown in the figure.

![Text file called sqltext.txt in Notepad, with the words Structured, Query, and Language, each on a separate line.](OEBPS/image/ch08_fig008.jpg)

Reading the contents of this file can be accomplished in several ways, starting with the `read()` method, as follows:

```
f = open("C:/Data/sqltext.txt")
f.read()
```

The result is

```
'Structured\nQuery\nLanguage'
```

Notice that the `read()` method reads all the lines and returns the result as a single string. The <dfn id="PythonScr-8.xhtml_line_separator" class="calibre20">line separators</dfn> in the returned text file are the characters \n.

Next is the `readline()` method. For example:

```
f = open("C:/Data/sqltext.txt")
f.readline()
```

The result is

```
'Structured\n'
```

And run again:

```
f.readline()
```

The result is

```
'Query\n'
```

And run again:

```
f.readline()
```

The result is

```
'Language'
```

The `readline()` method reads the next line from the text file and returns it as a string. Continuing to use the `readline()` method returns the lines that follow. The line separators (\n) are also returned.

Finally, the `readlines()` method reads all the lines in the files and returns the result as a list. For example:

```
f = open("C:/Data/sqltext.txt")
f.readlines()
```

The result is

```
['Structured\n', 'Query\n', 'Language']
```

Writing a file with multiple lines can be accomplished using the `write()` and `writelines()` methods. To add new lines, the line separator (\n) must be used. For example:

```
f = open("C:/Data/tintext.txt", "w")
f.write("Triangulated\nIrregular\nNode")
f.close()
```

Running this code creates a new text file with three lines, as shown in the figure.

![Text file called tintext.txt in Notepad, with the words Triangulated, Irregular, and Node, each on a separate line.](OEBPS/image/ch08_fig009.jpg)

The `writelines()` method can be used to modify the string for a line. For example:

```
f = open("C:/Data/tintext.txt")
lines = f.readlines()
f.close()
lines[2] = "Network"
f = open("C:/Data/tintext.txt", "w")
f.writelines(lines)
f.close()
```

In this example, the `readlines()` method is used to return the contents of the text file as a list. The file is then closed, and a new value is assigned to one of the elements in the list. The file is opened again in write mode, and the `writelines()` method is used to update the string value of that line. Running this code results in the text file shown in the figure.

![Text file called tintext.txt in Notepad, with the words Triangulated, Irregular, and Network, each on a separate line.](OEBPS/image/ch08_fig010.jpg)

Keep in mind that new lines are not added automatically, which means you must add them yourself using the line separator (\n).

Typically, you should close your files by calling the `close()` method. When you open a file in read mode, calling this method is not critical because the file object is closed automatically when you quit the program using the file.

When working with files, logically the first thing you do is open them. As illustrated in the previous examples, opening is usually done using the built-in `open()` function. The next thing to learn is how to properly close files. Typically, when a script terminates, a file that was opened will be closed automatically, but there is no sure way to know exactly when this happens. This uncertain state can lead to undesirable behavior. Closing your files also prevents files from being needlessly locked. When writing to a file, you should always close it when you are finished, because Python may buffer in memory the data you have written, and if the program crashes, the data may not be written at all. It is therefore good practice to properly close a file as part of the script.

An alternative approach to closing a file is to use a `with` statement, which takes the following form:

```
with open(<file>) as <variable>:
    <code to process file>
```

The `with` statement automatically closes the file once the `with` block of code is completed, even in the case of errors. The `close()` method is not needed in this case. As a result, the use of `with` statements is highly recommended when opening files. It results in cleaner code and facilitates handling errors. Building on an earlier example, the following code uses a `with` statement to create a new empty text file and write some text:

```
with open("C:/Data/with.txt", "w") as f:
    f.write("Use more with statements.")
```

A file can be closed using the `close()` method, as illustrated in the previous examples. This approach can be made more robust by using a `try-finally` structure. For example:

```
f = open("mytext.txt")
try:
    <code to process file>
finally:
    f.close()
```

The use of the `try-finally` structure ensures that the file is closed regardless of any errors in the previous lines of code.

In the earlier examples, you saw how to write a new value to a specific line. Modifying a text file using Python is a commonly used technique. Many data files from other applications are in text format but are not directly usable by ArcGIS Pro. Rather than manually manipulating the text file, you can use Python to automate this task. In the previous example, a change was made at a specific location. It is much more common, however, to perform a find-and-replace search that will make changes to the text wherever necessary.

Consider the following example of a text file that contains geographic coordinates:

```
ID: 1, Latitude: 35.099722, Longitude: -106.527550
ID: 2, Latitude: 35.133015, Longitude: -106.583581
ID: 3, Latitude: 35.137142, Longitude: -106.650632
ID: 4, Latitude: 35.093650, Longitude: -106.573590
```

To make the file easier to use, you want it to look as follows:

```
1 35.099722 -106.527550
2 35.133015 -106.583581
3 35.137142 -106.650632
4 35.093650 -106.573590
```

One approach is to open the file in a text editor and perform a find-and-replace search. However, the same can be accomplished directly in Python. It requires that you iterate over the contents of a file and perform the same action repeatedly. You can iterate over the file in several ways. In most cases, you can stick with one approach, but it is useful to know some of the other options, especially when trying to understand someone else’s code.

Although iterating over individual characters can be useful, it is more common to iterate over lines in a text file. You can iterate over lines of text in several ways.

First, files in Python can be used directly in a `for` loop to iterate over their lines. The code is as follows:

```
with open("C:/Data/mytext.txt") as f:
    for line in f:
        <processing>
```

This code is perhaps the most elegant version of iteration over lines of text because the code is short and makes direct use of the fact that you can iterate over the lines in the file.

Iteration can also be accomplished using the `readlines()` method. For example:

```
with open("C:/Data/mytext.txt") as f:
    while True:
        line = f.readline()
        if not line:
            break
        <processing>
```

For relatively small files, you can read the entire file in one step using the `read()` method (to read the entire file as a string) or the `readlines()` method (to read the file into a list of strings). For example:

```
with open("C:/Data/mytext.txt") as f:
    for line in f.readlines():
        <processing>
```

Reading the entire file using the `read()` method or the `readlines()` method can use excessive memory. One alternative is to use a `while` loop with the `readline()` method. A second alternative is to use the `fileinput` module instead of the `open()` function. This module allows you to create an object that you can iterate over in a `for` loop. The following example uses the `input()` function of the `fileinput` module, which is similar to using cursors when using ArcPy to work with feature classes and functions:

```
import fileinput
with fileinput.input("C:/Data/mytext.txt") as f:
    for line in f:
        <processing>
```

The approach you use is largely a matter of preference, but `fileinput` is often used when the files are likely to be large.

Now that you have seen the general structure of iteration over lines, it is time to look at an actual example and revisit the text file we’ve been using, called coordinates.txt, shown in the figure.

![Text file called coordinates.txt in Notepad, with four lines of text including values for ID, latitude, and longitude, matching earlier text.](OEBPS/image/ch08_fig011.jpg)

Suppose you want to reduce it to a text file that includes only the relevant attribute values separated by a space, without the names of the fields (ID, Latitude, Longitude). You can accomplish this by iterating over the lines and using the `replace()` method for strings. When manipulating text files, it is good practice to save your result to a new file. This way you won’t lose any of your original data if the code does not perform exactly as expected.

The following script opens an existing file in `read()` mode and creates a new output file in `write()` mode. A `for` loop is used to iterate over the lines in the input file. In the block of code that follows, the `replace()` method is used three times to remove specific strings from each line. The resulting string is written to the output file. The code is as follows:

```
with open("C:/Data/coordinates.txt") as input:
    with open("C:/Data/coordinates_clean.txt", "w") as output:
        for line in input:
            mystr = line.replace("ID: ", "")
            mystr = mystr.replace(", Latitude:", "")
            mystr = mystr.replace(", Longitude:", "")
            output.write(mystr)
```

The example also illustrates the use of nested `with` statements—the first one to read the existing text file and the second one to write to a new empty text file. An alternative to using nested `with` statements is to put them in a combined statement in a single line of code as follows:

```
with open("C:/Data/coordinates.txt") as input, open(
          "C:/Data/coordinates_clean.txt", "w") as output:
```

The use of the combined statement reduces the need for an extra level of indentation, but the line of code can get long and complicated.

Running this code results in the text file shown in the figure.

![Text file called coordinates_clean.txt in Notepad, with four lines of text consisting of only numerical values without any other text.](OEBPS/image/ch08_fig012.jpg)

Chapter 9 shows how a text file such as this can be used to create new geometries.

## 8.8 Working with CSV files

Although text files are widely used, they often lack standardized formatting. If you must convert text files to a database table, for example, you typically must open each text file to determine what kind of cleanup is necessary. As an alternative, another widely used format is <dfn id="PythonScr-8.xhtml_comma-separated_values_(CSV)" class="calibre20">comma-separated values (CSV)</dfn>. As the name suggests, a CSV file consists of plain text without any formatting, but the values of interest are separated by commas.

The following figure shows an example CSV file.

![Example CSV file in Notepad with lines of numerical values separated by commas.](OEBPS/image/ch08_fig013.jpg)

The file looks like a plain text file, but the values of interest are separated by commas. There are no empty spaces between the values. CSV files are created by saving an existing text file with a .csv file extension, or by exporting a file from a spreadsheet or database application.

Looking at CSV files in a Windows operating system can be misleading if you are using Microsoft Office because they appear as Microsoft Excel CSV files. This is a file type association used by Microsoft Office, and CSV files are not the same as regular Excel files. When you double-click on a CSV file in File Explorer in Windows, however, the file opens as if it is an Excel worksheet.

![CSV file shown as an Excel worksheet.](OEBPS/image/ch08_fig014.jpg)

CSV files can be used in Python scripts by using the built-in `csv` module. The `csv` module contains all the necessary functionality to work with CSV files, most notably the `csv.reader()` function.

Consider the following example to read the contents of a CSV file:

```
import csv
with open("C:/Data/csv_example.csv") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

This results in the following:

```
['ID', 'POINT_X', 'POINT_Y']
['1', '510812.53', '3899995.64']
['2', '510594.00', '3899400.97']
['3', '509414.30', '3898450.97']
...
```

You first import the `csv` module and open the CSV file using the `open()` function in a `with` statement. Next, the `csv.reader()` function reads the contents of the file line by line, or row by row. This is similar to setting a cursor, although ArcPy uses cursor classes, and `csv.reader()` is a function.

The `csv.reader()` function makes it possible to iterate over the lines, and for each line (or row), the function returns a list of values. Because the result is a list, it is convenient to manipulate. For example, you can obtain the ID values by using an index:

```
print(row[0])
```

In similar fashion, you can assign the coordinates to variables. The first line of this specific CSV file has a minor issue. The first line consists of a header that includes the field names. Although this is relevant information, you don’t need these values to create a table of coordinate pairs. You can skip the first line using Python’s built-in `next()` function before the iteration. This function ensures the iteration starts at the second line, where the coordinate information starts.

The following code reads the CSV file, skips the first line, and assigns the ID number and coordinates to variables:

```
import csv
with open("C:/Data/csv_example.csv") as f:
    reader = csv.reader(f)
    next(reader)
    for row in reader:
        ID = row[0]
        xcoord = row[1]
        ycoord = row[2]
        print(ID, xcoord, ycoord)
```

Just for confirmation, the values are printed as follows:

```
1 510812.53 3899995.64
2 510594.00 3899400.97
3 509414.30 3898450.97
4 510486.66 3898251.44
...
```

Printing just serves as a temporary placeholder for another task, such as creating new features using the coordinates. Chapter 9 covers this task.

Although the contents of CSV files can be manipulated directly using Python, geoprocessing tools that use a table as an input parameter typically accept a CSV file as a valid input. For example, the XY Table to Point tool creates a new point feature class based on x,y coordinates in a table, and this table can be in CSV format. The following code illustrates an example of the XY Table to Point tool:

```
import arcpy
arcpy.env.workspace = "C:/Data"
csvfile = "csv_example.csv"
outfc = "testpoints.shp"
arcpy.XYTableToPoint_management(csvfile, outfc, "POINT_X", "POINT_Y")
```

Although some geoprocessing tools accept CSV files as input, being able to read and manipulate CSV files directly in Python provides more options for cleaning and processing their contents.

## Points to remember

*   The ArcPy data access module, `arcpy.da`, provides support for editing and working with cursors to manipulate data.
*   Cursors can iterate over rows in a table. Iteration is typically accomplished using a `for` loop.
*   Search cursors iterate over records and find features of interest. Insert cursors add new records and create new features. Update cursors make changes, including modifying attribute values and deleting records.
*   SQL expressions in Python can query data using search cursors. Queries carried out using SQL in Python use a WHERE clause. Proper syntax of queries is facilitated using the `AddFieldDelimiters()` function. Other supported SQL clauses include DISTINCT, GROUP BY, ORDER, and TOP.
*   Table and field names can be validated using the `ValidateTableName()` and `ValidateFieldName()` functions, respectively. These functions convert all invalid characters into an underscore (_). The `CreateUniqueName()` function can create a unique name by adding a number to an existing name.
*   Table and field names can be parsed into separate elements using the ArcPy parsing functions `ParseTableName()` and `ParseFieldName()`.
*   Python is also used to write expressions in the Calculate Field tool. This includes basic expressions to calculate field values based on another existing field, as well as more complex calculations using custom functions in a code block.
*   The contents of text files can be manipulated in Python. The `open()` function creates a file object, and several methods can be used to read and write text, including `read()`, `readline()`, `readlines()`, `write()`, and `writelines()`. One of the more common operations on files is to iterate over their lines to perform the same manipulation repeatedly, such as replacing strings to make the text files more usable.
*   CSV files represent a widely used alternative to text files when working with tabular data. Python’s built-in `csv` module can be used to read the contents of CSV files.

## Key terms

*   <dfn class="calibre20">[cursor](#PythonScr-8.xhtml_cursor)</dfn>
*   <dfn class="calibre20">[comma-separated values (CSV)](#PythonScr-8.xhtml_comma-separated_values_(CSV))</dfn>
*   <dfn class="calibre20">[custom function](#PythonScr-8.xhtml_custom_function)</dfn>
*   <dfn class="calibre20">[data lock](#PythonScr-8.xhtml_data_lock)</dfn>
*   <dfn class="calibre20">[escape character](#PythonScr-8.xhtml_escape_character)</dfn>
*   <dfn class="calibre20">[exclusive lock](#PythonScr-8.xhtml_exclusive_lock)</dfn>
*   <dfn class="calibre20">[insert cursor](#PythonScr-8.xhtml_insert_cursor)</dfn>
*   <dfn class="calibre20">[line separator](#PythonScr-8.xhtml_line_separator)</dfn>
*   <dfn class="calibre20">[log-transformed](#PythonScr-8.xhtml_log-transformed)</dfn>
*   <dfn class="calibre20">[mode](#PythonScr-8.xhtml_mode)</dfn>
*   <dfn class="calibre20">[parsing](#PythonScr-8.xhtml_parsing)</dfn>
*   <dfn class="calibre20">[postfix clause](#PythonScr-8.xhtml_postfix_clause)</dfn>
*   <dfn class="calibre20">[prefix clause](#PythonScr-8.xhtml_prefix_clause)</dfn>
*   <dfn class="calibre20">[row](#PythonScr-8.xhtml_row)</dfn>
*   <dfn class="calibre20">[search cursor](#PythonScr-8.xhtml_search_cursor)</dfn>
*   <dfn class="calibre20">[shared lock](#PythonScr-8.xhtml_shared_lock)</dfn>
*   <dfn class="calibre20">[SQL clause](#PythonScr-8.xhtml_SQL_clause)</dfn>
*   <dfn class="calibre20">[SQL expression](#PythonScr-8.xhtml_SQL_expression)</dfn>
*   <dfn class="calibre20">[SQL keyword](#PythonScr-8.xhtml_SQL_keyword)</dfn>
*   <dfn class="calibre20">[SQL statement](#PythonScr-8.xhtml_SQL_statement)</dfn>
*   <dfn class="calibre20">[Structured Query Language (SQL)](#PythonScr-8.xhtml_Structured_Query_Language_(SQL))</dfn>
*   <dfn class="calibre20">[triple quotes](#PythonScr-8.xhtml_triple_quotes)</dfn>
*   <dfn class="calibre20">[update cursor](#PythonScr-8.xhtml_update_cursor)</dfn>

## Review questions

*   What are the three cursors, and what purpose does each one serve?
*   Explain how data locks occur and how they can be removed.
*   When writing SQL expressions, why are quotation marks sometimes an issue? Explain strategies to address this issue.
*   Which SQL clauses are supported when writing queries for use in ArcPy functions?
*   Give examples of the use of ArcPy functions to validate the names of datasets.
*   Explain the use of a custom function to perform field calculations using the Calculate Field tool.
*   Describe the steps to read data from a text file or a CSV file in a script.

# Chapter 9 Working with geometries

## 9.1 Introduction

This chapter describes how to work with geometries, including how to read the properties of geometry objects from existing features and create new geometry objects from coordinate information. Individual features, such as points, polylines, and polygons, can be broken down into their vertices. Geometries are written by creating geometry objects from a list of coordinates of those vertices. Being able to read and write geometries provides detailed control of feature classes, features, and the parts and vertices that make up features.

## 9.2 Working with geometry objects and tokens

Each feature in a feature class consists of vertices. A <dfn id="PythonScr-9.xhtml_vertex" class="calibre20">vertex</dfn> is a pair of x,y coordinates. These vertices can be accessed using <dfn id="PythonScr-9.xhtml_geometry_object" class="calibre20">geometry objects</dfn>, such as points, polylines, and polygons. You can work with geometry objects and their properties by setting a cursor on the geometry field, typically named Shape, of a feature class. Setting a cursor is accomplished by using a <dfn id="PythonScr-9.xhtml_geometry_token" class="calibre20">geometry token</dfn> instead of a field name. The following example illustrates the use of a search cursor to read the geometry objects of a feature class by using the token `SHAPE@`.

```
import arcpy
fc = "C:/Data/roads.shp"
with arcpy.da.SearchCursor(fc, "SHAPE@") as cursor:
    <processing>
```

Recall from chapter 8 that using a `with` statement is best practice when working with cursors to release any potential data locks. Alternatively, the same script can be written without the `with` statement as follows:

```
import arcpy
fc = "C:/Data/roads.shp"
cursor = arcpy.da.SearchCursor(fc, "SHAPE@") as cursor:
<processing>
```

If a `with` statement is not used, the cursor object typically is deleted at the end of the script—i.e., `del cursor`—although deleting is not required for a search cursor because it does not result in an exclusive lock.

The `SHAPE@` token gives access to the full geometry object and all its properties. Accessing full geometry objects can be time-consuming. As a result, scripts that work with the full geometry objects of large datasets can become relatively slow. If you need only specific properties of the geometry, you can use specific geometry tokens as shortcuts to access these geometry properties. For example, `SHAPE@XY` returns a tuple of x,y coordinates representing the feature’s centroid, and `SHAPE@LENGTH` returns the feature’s length. The use of these tokens is generally faster than using `SHAPE@` to access the full geometry object. The following example determines the combined length of all features in a polyline feature class:

```
import arcpy
fc = "C:/Data/roads.shp"
with arcpy.da.SearchCursor(fc, "SHAPE@LENGTH") as cursor
    length = 0
    for row in cursor:
        length += row[0]
        print(length)
```

In this example, the search cursor uses the `SHAPE@LENGTH` geometry token. When only specific properties are needed, the use of geometry tokens will suffice. You can think of geometry tokens as shortcuts to specific properties. More complex operations, as well as creating new geometry, require the use of the full geometry object using `SHAPE@`.

## 9.3 Understanding geometry objects

Each feature in a feature class consists of one or more vertices that define point, polyline, or polygon features. In the case of a point feature class, each point feature consists of a single vertex. Polyline and polygon features consist of multiple vertices. Each vertex is a location defined by a pair of x,y coordinates. The figure illustrates how points, polylines, and polygons are defined by vertices in Cartesian coordinate space. The examples are only conceptual and do not represent a real-world coordinate system.

![Vertices for a point, polygon, and polyline.](OEBPS/image/ch09_fig001.jpg)

<details id="31"><summary>Description</summary>

Vertices for different feature types. Vertices for a point are (2,4); for a polyline (1,2), (2,1), and (4,1); and for a polygon (4,4), (6,4), (6,3), (5,2), and (4,3).</details> 

ArcPy has several classes to work with geometry objects. First, a generic `arcpy.Geometry` class creates geometry objects. The general syntax of the `Geometry` class is as follows:

```
arcpy.Geometry(geometry, inputs, {spatial_reference}, 
               {has_z}, {has_m})
```

The `geometry` parameter specifies the type of geometry as a string—i.e., point, polyline, polygon, or multipoint. The `inputs` parameter represents the coordinates (i.e., vertices) used to create the object. These vertices can be in the form of either `Point` or `Array` objects, which are explained later in this section.

Geometry objects are often used to carry out tasks in memory instead of creating a new temporary feature class or modifying existing feature classes. Consider the following example code that uses the `Geometry` class to determine the total length of all the features in a feature class:

```
import arcpy
fc = "C:/Data/roads.shp"
geoms = arcpy.CopyFeatures_management(fc, arcpy.Geometry())
length = 0
for geom in geoms:
    length += geom.length
print(length)
```

A few observations about this example are in order. The `Geometry` class has two required parameters, but they are not explicitly stated. Instead, the parameters are provided implicitly because `arcpy.Geometry()` is the output parameter of a geoprocessing tool. As a result, the code works for any type of geometry. It is somewhat intuitive that a polyline feature class called roads.shp has a length property, but the same code also works on point and polygon features. In the case of polygons, the result is the sum of the perimeters of the polygon features. In the case of points, the result is zero. All geometry objects have the same properties and methods, but some don’t apply to specific types, including area and length for point features.

Although the generic `Geometry` class can create any type of geometry, ArcPy has four other geometry classes: `MultiPoint`, `PointGeometry`, `Polygon`, and `Polyline`. In addition, ArcPy uses two other classes to assist with constructing geometry: `Array` and `Point`. The relationship between these classes requires a bit of explanation.

The most basic object is the `Point` object, which is created using the `Point` class. This object is equivalent to a single vertex and is used to create all other geometry objects. The general syntax of the `Point` class is

```
arcpy.Point({X}, {Y}, {Z}, {M}, {ID})
```

None of the parameters is required, which allows you to create an empty `Point` object and populate its properties later. Logically, however, it would not make sense to use a `Point` object unless you have at least an x,y coordinate pair. The following example creates a single `Point` object:

```
point = arcpy.Point(4.900160, 52.378424)
```

As the example illustrates, a `Point` object typically is no more than a pair of x,y coordinates. In this example, the coordinates represent the latitude and longitude of Central Station in Amsterdam, the Netherlands, but it is important to recognize that the spatial reference is not part of the `Point` class.

A `Point` object is not a geometry object, but it can be used to construct geometry. This task can be accomplished using the `PointGeometry` class. The general syntax of this class is

```
arcpy.PointGeometry(inputs, {spatial_reference}, {has_z}, {has_m})
```

Note that this syntax is identical to the syntax of the `Geometry` class except for the geometry parameter, which is implicit in the type of geometry object for this class—i.e., a point feature. The `PointGeometry` class has a spatial reference parameter. The following code illustrates how a `Point` object constructs a geometry object using the `PointGeometry` class:

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

The spatial reference is indicated by the factory code for the geographic coordinate system (GCS) with the World Geodetic System 1984 (WGS84) datum. As an alternative, the name `"GCS_WGS_1984"` could be used. Once the geometry object is created, it can be used in geoprocessing operations or to create a new feature in a feature class. Sections 9.7 and 9.9 discuss these examples.

It is important to recognize the difference between the `Point` and `PointGeometry` objects. A `Point` object consists of little more than a pair of x,y coordinates and has a limited number of properties and methods. For example, it does not have a spatial reference, regardless of the nature of the coordinates. A `PointGeometry` object is a geometry object and, as a result, has a much more extensive number of properties and methods, including a spatial reference.

Polyline and polygon features consist of multiple vertices and are constructed using two or more `Point` objects. To facilitate working with multiple `Point` objects, ArcPy uses the `Array` class. This class is created specifically to construct polyline and polygon geometry objects. The following example shows how two `Point` objects are used to create one `Polyline` object:

```
point1 = arcpy.Point(0, 0)
point2 = arcpy.Point(100, 100)
array = arcpy.Array([point1, point2])
polyline = arcpy.Polyline(array)
print(polyline.length)
```

The result prints `141.4213562373095`.

In this example, the `Array` object is created using a list of two `Point` objects. Conceptually, an `Array` object is like a list, but it is used specifically to store `Point` objects instead of other types of elements. The `Array` object creates a single `Polyline` object. Because it is a geometry object, you can work with its properties, such as length. Because no spatial reference is set, the units of the length property are not defined.

You can create multiple geometry objects and compare them directly using the methods of geometry objects. For example, the following code creates two `Polyline` objects and determines whether they cross each other:

```
import arcpy
point1a = arcpy.Point(0,0)
point1b = arcpy.Point(100, 100)
point2a = arcpy.Point(100, 0)
point2b = arcpy.Point(0, 100)
array1 = arcpy.Array([point1a, point1b])
array2 = arcpy.Array([point2a, point2b])
polyline1 = arcpy.Polyline(array1)
polyline2 = arcpy.Polyline(array2)
print(polyline1.crosses(polyline2))
```

The result prints `True` because the two polylines cross at the location (50, 50).

Although these two polylines are simple and do not use a real-world coordinate system, they illustrate the versatility of geometry objects. Geometry properties and relationships between geometry objects can be determined without writing any files to disk and without running any geoprocessing tools.

The syntax for creating `Polygon` objects is similar, but a meaningful polygon feature requires at least three `Point` objects, as follows:

```
import arcpy
point1 = arcpy.Point(0,0)
point2 = arcpy.Point(100, 0)
point3 = arcpy.Point(50, 50)
array = arcpy.Array([point1, point2, point3, point1])
polygon = arcpy.Polygon(array)
print(polygon.area)
```

The `Array` object in this example consists of four `Point` objects because the starting vertex is repeated to ensure proper closure. This is similar to closing a polygon when you manually edit a feature in ArcGIS Pro.

The examples so far use simple features, but they illustrate the key points of geometry objects. Coordinate values are used to create vertices in the form of `Point` objects. These `Point` objects are used to construct geometry objects using the `PointGeometry` class. Multiple `Point` objects are combined using the `Array` class, which is used to construct geometry objects using the `Polyline` and `Polygon` classes. A simplifying assumption so far is that geometry objects consist of only a single part; section 9.5 discusses multipart objects.

Working with geometry objects provides several benefits. First, by creating geometry objects, you can write features to a feature class. A typical scenario is to create features from a table of coordinate values. Second, geometry objects can be used in geoprocessing operations. Instead of creating temporary feature classes to hold the geometry, you can create geometry objects in memory and use them directly in a geoprocessing tool. The next section examines how you can use your understanding of geometry objects to read the properties of existing features; this is followed by a later section on how to write new geometries to feature classes.

## 9.4 Reading geometries

Your understanding of geometry objects facilitates reading geometries. Geometry objects (and their vertices) of an existing feature class can be accessed using a search cursor. The search cursor is set on the geometry field and can be used to return the entire geometry object (i.e., `SHAPE@`) or a specific property through a geometry token (e.g., `SHAPE@LENGTH`). When using a search cursor, a point feature returns a `PointGeometry` object, which is composed of a `Point` object. Other feature types (e.g., polyline and polygon) return multiple `Point` objects for each feature. The organization of these `Point` objects into polylines and polygons is somewhat complicated by the fact that features can have multiple parts.

In the following example, a search cursor and a `for` loop iterate over the rows of a point feature class. A geometry token retrieves the x,y coordinates of the point features, which are then printed. The script is as follows:

```
import arcpy
fc = "C:/Data/Demo.gdb/marinas"
with arcpy.da.SearchCursor(fc, ["SHAPE@XY"]) as cursor:
    for row in cursor:
        x, y = row[0]
        print("{0}, {1}".format(x,y))
```

Note that, in this example, the `SHAPE@XY` token returns a tuple of coordinates, and these are assigned to the variables x and y, using `x, y = row[0]`. An alternative is to use two separate tokens when setting the cursor—i.e. ,`["SHAPE@X", "SHAPE@Y"]`, and then use `x = row[0]` and `y = row[1]`.

The feature class consists of point features and is shown in the figure. Each point has a pair of x,y coordinates.

![Point features.](OEBPS/image/ch09_fig002.jpg)

Running the script on the feature class returns a list of x,y coordinate pairs, as follows:

```
3069300.0599277616, 10129811.119859427
3047366.5099629313, 10121935.790137678
3047945.780129835, 10126083.489847511
3049913.8099864274, 10129118.71999751
3056989.9798891693, 10125885.980071917
3058335.0999023467, 10133584.949910179
...
```

Point feature classes are relatively simple because each feature has only a single `Point` object. Polylines and polygons consist of multiple `Point` objects for each feature. These `Point` objects are organized in an `Array` object, as discussed in the previous section. To work with these `Array` objects, extra iterations are needed. In a typical script, a `for` loop iterates over the rows in the table, and a second `for` loop iterates over the `Point` objects in each array object.

In the following example code, a `for` loop iterates over the rows in a shapefile. For every row, the value of the unique identifier field is printed—without it, you could not tell the start and end of each polyline feature. For each row, a geometry object is obtained, and the `getPart()` method obtains an array of `Point` objects for the first (and only) part of the geometry. The next section discusses working with multiple parts in more detail. A `for` loop iterates over all the `Point` objects in the `Array` object and prints the x,y coordinates. The code is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "pipes"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        for point in row[1].getPart(0):
            print("{0}, {1}".format(point.X, point.Y))
```

This example code assumes there are no multipart features.

Also, notice the use of the string `"OID@"` to reference the unique identifier field. This field typically is called FID for shapefiles and OBJECTID for geodatabase feature classes. Instead of determining which data format is being used, the `"OID@"` string serves as a token to point to the unique identifier regardless of the field name. For example, if you use the string `"FID"` for a geodatabase feature class, the search cursor returns the error `RuntimeError: A column was specified that does not exist`. The use of `OID@` makes the code more robust. Another difference between shapefiles and geodatabase feature classes is that FID values start with the value of 0 whereas OBJECTID values start with the value of 1\. This numbering system has no bearing on the code examples here, but the print output will look slightly different based on the data format being used.

The pipes feature class, which is shown in the figure, has vertices that are shown for emphasis—these vertices are usually not visible for polyline features. The feature class consists of three polylines, which have coincident geometry in one location.

![Three polyline features, which have coincident geometry at one location, with vertices shown for emphasis.](OEBPS/image/ch09_fig003.jpg)

When the preceding script is run on the pipes feature class, the lists of x,y coordinates of the vertices in each of the three features are printed. The coincident vertices representing the pipes intersection are shaded for emphasis as follows:

```
Feature 1: 
3114489.914429754, 10071031.541552678
3114455.196651429, 10071041.880114675
Feature 2: 
3114457.9210554212, 10071051.170778498
3114455.196651429, 10071041.880114675
Feature 3: 
3114455.196651429, 10071041.880114675
3114435.4978719205, 10071047.747557
```

Several other things should be noted about this script. First, the `getPart()` method uses an index of zero, as in `GetPart(0)`. The method returns only the first part of the geometry object, which has index zero [0]. For regular (that is, <dfn id="PythonScr-9.xhtml_single-part_feature" class="calibre20">single-part</dfn>) feature classes, the first part is also the only part. Second, the script can be used for both polyline and polygon feature classes, but not for point feature classes.

The final example of reading geometries is for a polygon feature class. The script is essentially identical to the previous script because it works for both polyline and polygon feature classes. The only, minor change is in the (optional) formatting of the print output:

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "parcels"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        for point in row[1].getPart(0):
            print("{0:.2f}, {1:.2f}".format(point.X, point.Y))
```

The print formatting uses a <dfn id="PythonScr-9.xhtml_format_code" class="calibre20">format code</dfn> to specify the precision of the output. The format codes used here are `(0:.2f)` and `(1:.2f)`, where `2` represents the digits of precision and `f` represents a floating-point number. This format code limits the print output to two decimal places to make the output easier to read.

The feature class used in the script consists of a single parcel and is shown in the following figure with the vertices added for emphasis. The start vertex is shown in a different color.

![Polygon feature with vertices shown for emphasis and a different color for the start vertex.](OEBPS/image/ch09_fig004.jpg)

When the script is run on the parcels feature class, the list of x,y coordinates of the vertices is printed.

```
Feature 1: 
427837.21, 5450864.65
427837.80, 5450898.34
427842.31, 5450898.89
427846.84, 5450899.18
427851.39, 5450899.24
427859.98, 5450899.11
427859.42, 5450867.42
427837.21, 5450864.65
```

The first and the last x,y coordinate pairs are the same, as highlighted. For a polygon feature, the start and the end vertex are coincident, and therefore their coordinates are identical.

The next two sections review two complications when working with feature geometry: multipart features and polygons with holes.

## 9.5 Working with multipart features

Features in a feature class can have multiple parts, making them <dfn id="PythonScr-9.xhtml_multipart_feature" class="calibre20">multipart features</dfn>. Such features are sometimes needed when a feature has multiple physical parts but only one set of attributes. A classic example of a multipart feature is the state of Hawaii: each of the islands is its own part, but for Hawaii to be shown as a single record in the attribute table, these parts must form a single feature.

![Hawaiian Islands shown as polygon features.](OEBPS/image/ch09_fig005.jpg)

In the case of points, these features are referred to as <dfn id="PythonScr-9.xhtml_multipoint_feature" class="calibre20">multipoint features</dfn>, and in the case of polylines and polygons, they are referred to as multipart. To determine whether a feature is multipart, the `isMultipart` property of the geometry object is used. The property returns a value of `True` if the number of parts is more than one. The `partCount` property of the geometry object returns the number of geometry parts of a feature. When a feature class contains multipart features, however, it does not mean that every feature in the feature class is multipart. This is the reason why properties such as `isMultipart` and `partCount` are properties of the geometry object (i.e., each individual feature), not the entire feature class.

The syntax for working with multipart geometries is like the syntax for single-part features. The key difference is that for multipart features, an array containing multiple arrays of `Point` objects is returned for every feature, instead of a single array of `Point` objects for single-part features. A script working with geometry, therefore, must iterate not just over the rows of a table, but also over the parts of each geometry object, followed by an iteration over the array of `Point` objects for each geometry part.

The following example code illustrates how this iteration is accomplished for polyline and polygon feature classes:

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "multipart_features"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        partnum = 1
        for part in row[1]:
            print("Part {0}:".format(partnum))
            for point in part:
                print("{0}, {1}".format(point.X, point.Y))
            partnum += 1
```

This script works for both single-part and multipart features. For single-part features, the number of parts is one, and the code block in the second `for` loop is run only once for each geometry object. For multipart features, the code block in the second `for` loop is repeated for every part. This script works for polyline and polygon feature classes, but not for point feature classes.

Recall that an earlier script used `getPart(0)` to limit the iterations to only two: the first iteration over the polyline or polygon features (or records) of a feature class, and the second iteration over the single array of `Point` objects for each feature. This iteration works only under the assumption that there are no multipart features. When multipart features may be present, however, the script must also iterate over the parts of each feature.

When applied to the single-part pipes feature class used in an earlier example, the output is as follows:

```
Feature 1: 
Part 1:
3114489.914429754, 10071031.541552678
3114455.196651429, 10071041.880114675
Feature 2: 
Part 1:
3114457.9210554212, 10071051.170778498
3114455.196651429, 10071041.880114675
Feature 3: 
Part 1:
3114455.196651429, 10071041.880114675
3114435.4978719205, 10071047.747557
```

The script prints the feature ID and part number, followed by the vertices of each part. For single-part features, the part number will always be 1\. When the script is run on multipart features, however, the vertices in each part are printed separately. For example, when the script is applied to a feature class of the State of Hawaii where all the islands are part of one multipart feature, the output is as follows:

```
Feature 1:
Part 1:
829161.2377500497, 2245088.4863696164
829562.0140070709, 2244825.5500601856
830272.0191802941, 2245082.653893076
...
```

```
Part 2:
757434.8462445247, 2276341.3831276996
757032.135862602, 2276024.285794495
756636.4266655683, 2276085.913662538
...
```

```
Part 3:
710001.6202032189, 2315999.2709145965
712130.1452008054, 2315404.376263119
712929.5685427614, 2315461.879625261
...
...
Part 11:
448104.910351872, 2455572.1504373224
449256.0443817233, 2455521.0768535445
449660.53156614857, 2456094.041689389
...
```

In total, the Hawaii feature class consists of one feature and 11 parts.

## 9.6 Working with polygons with holes

In addition to multipart features, <dfn id="PythonScr-9.xhtml_polygon_with_holes" class="calibre20">polygons with holes</dfn> present a unique challenge when working with geometries. If a polygon contains holes, the geometry object will consist of several rings: one exterior ring and one or more interior rings. A <dfn id="PythonScr-9.xhtml_ring" class="calibre20">ring</dfn> is a closed path that defines a two-dimensional area. A <dfn id="PythonScr-9.xhtml_path" class="calibre20">path</dfn> is a series of vertices with a starting vertex (from) and an ending vertex (to). A valid ring consists of a valid path in which the from and to points have the same x,y coordinates. An <dfn id="PythonScr-9.xhtml_exterior_ring" class="calibre20">exterior ring</dfn> is defined as a clockwise ring, and an <dfn id="PythonScr-9.xhtml_interior_ring" class="calibre20">interior ring</dfn> is defined as a counterclockwise ring. This convention is to keep the rings separate, but the direction holds no other meaning. This characteristic is different form polylines, in which the direction is used to establish properties such as the direction of flow through a network.

For a polygon with holes, the geometry object returns an array containing the `Point` objects that describe the vertices of the exterior ring and all the interior rings. The exterior ring is always returned first, followed by the interior rings. A <dfn id="PythonScr-9.xhtml_null_point" class="calibre20">null point</dfn>—that is, a `Point` object without values—is used as the separator between rings.

A script to read the geometry of polygons with holes is like the script in the preceding section for multipart features. The third `for` loop is replaced by a block of code that checks for the occurrence of a null point. Following is the complete script.

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "polygon_holes"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        partnum = 1
        for part in row[1]:
            print("Part {0}:".format(partnum))
            for point in part:
                if point:
                    print("{0}, {1}".format(point.Y, point.Y))
                else:
                    print("Interior Ring")
            partnum += 1
```

The only addition consists of an `if-else` statement. For a geometry object with rings, null points are used as separators between rings. Therefore, if the next object following a null point is a point object, it means there is an interior ring. This block of code is run for every null point separator, resulting in the vertices of each interior ring being listed separately.

Polygons with holes are common, especially in feature classes that describe natural features, such as vegetation and soils. The example in the figure illustrates a typical soil polygon.

![Polygon feature with several holes.](OEBPS/image/ch09_fig006.jpg)

Running the script on the soil polygon results in the following output: a single feature (feature 1) that has one exterior ring (part 1) and multiple interior rings. In this example, the rings are not numbered. The output is as follows:

```
Feature 1:
Part 1:
549563.387926 1623728.65919
549615.387903 1623700.65924
...
Interior Ring
547042.700688 1625044.65659
546906.386611 1624984.65647
...
Interior Ring
548234.35805 1621938.65839
548210.169534 1621866.65838
...
Interior Ring
546255.274993 1623827.6562
546215.180853 1623815.65616
...
```

Considering some of the challenges discussed so far, a single script to read the geometries of a features class that handles all possible scenarios becomes elaborate. Such a script must consider: (1) geometry type—i.e., point versus polyline or polygon features; (2) presence of multipart features; and (3) presence of polygons with holes. This script requires several `if-else` statements, with separate blocks of code to handle these challenges.

## 9.7 Writing geometries

As discussed in an earlier section, geometry objects can be created using ArcPy’s geometry classes. This section addresses how to write new features using these geometry objects. In a typical scenario, the coordinates of the vertices are obtained from a separate file.

New features are created using the `InsertCursor` class of the `arcpy.da` module. This process requires creating a geometry object, and then saving the result as a feature using the `insertRow()` method. These steps build on the previous sections that discussed how to create geometry objects. Consider the earlier example to create a point geometry object:

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

The `PointGeometry` class is required here, in part, to assign the `Point` object a coordinate system. When working with an insert cursor, however, the implicit assumption is that a feature class already exists, and the `PointGeometry` class is therefore not necessary. If a feature class does not exist, the `CreateFeatureclass()` function can create a new, empty feature class. The syntax of this function is as follows:

```
CreateFeatureclass(out_path, out_name, {geometry_type}, {template}, 
                   {has_m}, {has_z}, {spatial_reference}, 
                   {config_keyword}, {spatial_grid_1}, 
                   {spatial_grid_2}, {spatial_grid_3}, 
                   {out_alias})
```

The only required parameters are the path for the location of the new feature class (folder or geodatabase) and the name of the new feature class. The default value of the geometry is Polygon. The spatial reference has no default, so if none is specified, the coordinate system is “unknown.”

The following code example creates a new empty feature class and adds a new point feature:

```
import arcpy
fgdb = "C:/Data/Demo.gdb"
arcpy.env.workspace = fgdb
fc = "newpoints"
arcpy.CreateFeatureclass_management(fgdb, fc, "Point", 
                                    "", "", "", 4326)
point = arcpy.Point(4.900160, 52.378424)
with arcpy.da.InsertCursor(fc, "SHAPE@") as cursor:
    cursor.insertRow([point])
```

The `CreateFeatureclass()` function creates a new empty feature class with the correct geometry type and coordinate system. The `PointGeometry` class is not needed to create a geometry object from the `Point` object because the spatial reference is implicit when the insert cursor is set on this feature class. This approach works only for point features because they are simple relative to polylines and polygons. When creating new polyline or polygon features using an insert cursor, you should use the `Polyline` or `Polygon` class, respectively, to create a geometry object.

Once the insert cursor is set on the new feature class, the new point feature is created by calling the `insertRow()` method of the cursor object. This is the only method of the `InsertCursor` class. If no argument is provided, an empty row is added without geometry or attribute values. In the example script, the argument is a `Point` object, which creates the new point feature. The `Point` object must be provided as a list or tuple. The geometry is written to the feature class, but no attribute values are updated if the feature class contains any additional fields. As a result, the only attributes that are populated are the OBJECTID field (i.e., a value of 1) and the geometry field (i.e., Point).

Because point features are relatively simple, the `SHAPE@XY` geometry token can be used instead of the geometry object `SHAPE@`. The previous example code is identical except for the cursor object:

```
with arcpy.da.InsertCursor(fc, "SHAPE@XY") as cursor:
```

The use of this geometry token produces the same result and improves performance. The use of geometry tokens to create new geometries is an option only for working with point features. Creating new polyline or polygon features always requires the entire geometry object `SHAPE@`.

Creating new features typically is accomplished using an insert cursor, as illustrated in the previous example. Alternative solutions exist that do not require the use of a cursor. Consider the earlier example in which a new geometry object is created in memory:

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

Because geometry objects can be used as inputs to geoprocessing operations, the geometry objects can be used in a tool that copies the inputs to a new feature class, such as the Copy Features tool. The general syntax of this tool is as follows:

```
CopyFeatures(in_features, out_feature_class, {config_keyword}, 
             {spatial_grid_1}, {spatial_grid_2}, {spatial_grid_3})
```

To create new features, the geometry object or objects are used as the input features, and these objects are copied to a new output feature class. This approach to writing geometries does not require the use of a cursor. The code for this task is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
arcpy.CopyFeatures_management(pointgeo, "points")
```

This code is a concise and elegant way to create new features, and the same approach can be used for polyline and polygon features. Copying geometry objects in this manner has some disadvantages compared with using a cursor. First, you cannot create or update the attributes of features when copying geometry. Therefore, if you must create new features and attribute values at the same time, you must use a cursor. Second, creating many features, especially if they consist of many vertices, may reduce performance because all geometry objects must be loaded into memory at the same time to copy them to a feature class. When using a cursor, you can create each new feature with every iteration over the cursor object, which allows for better performance when handling many features.

Both approaches discussed so far—i.e., copying geometry objects to a feature class and using an insert cursor—also work for polyline and polygon features. Consider a script to create a new polygon feature from a list of x,y coordinate pairs. Because the coordinates are provided as a list, the script must iterate over the list, create a `Point` object for each coordinate pair, and add these `Point` objects to an `Array` object. The process requires setting up an empty `Point` object and an empty `Array` object, as follows:

```
import arcpy
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
```

Next, the code iterates over the list of coordinate pairs and creates a new `Point` object with each iteration. Each `Point` object is added to the `Array` object:

```
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
```

Finally, the geometry object is constructed by using the `Array` object as input and setting the spatial reference:

```
polygon = arcpy.Polygon(array, 2277)
```

The script so far has created the geometry object only in memory. To create a new polygon feature in a feature class, the same two solutions used earlier for point features can be used. The first solution is to use an insert cursor. This process requires creating a new polygon feature class, setting the insert cursor on the geometry object `SHAPE@`, and writing the new geometry using the `insertRow()` method. The complete solution is as follows:

```
import arcpy
fgdb = "C:/Data/Demo.gdb"
fc = "newpoly"
arcpy.env.workspace = fgdb
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
polygon = arcpy.Polygon(array)
arcpy.CreateFeatureclass_management(fgdb, fc, "Polygon", 
                                    "", "", "", 2277)
with arcpy.da.InsertCursor(fc, "SHAPE@") as cursor:
    cursor.insertRow([polygon])
```

Notice that, in this solution, the spatial reference is set when creating the new feature class, and it does not have to be set when creating the geometry object. The result is a new polygon feature, as shown in the figure with the vertices shown for emphasis.

![Polygon feature shown as a rectangle with four vertices for emphasis.](OEBPS/image/ch09_fig007.jpg)

The second solution is to copy the geometry object using the Copy Features tool without using a cursor. The complete solution is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "newpoly"
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
polygon = arcpy.Polygon(array, 2277)
arcpy.CopyFeatures_management(polygon, fc)
```

In this solution, the spatial reference must be set for the geometry object, and therefore it is part of the arguments when creating the `Polygon` object.

In the examples so far, the coordinate information is hard-coded into the script. A common scenario is for the coordinates to reside in a separate file, such as a database table or text file. The following example reads the coordinates from a text file. The text file lists 21 points, each starting with an ID number followed by an x-coordinate and a y-coordinate. The three values are separated by a space. These coordinates are stored in a plain text file named points.txt.

![Plain text file with 21 points and their x- and y-coordinates.](OEBPS/image/ch09_fig008.jpg)

These coordinates will be used to create a new polygon—notice that the coordinates of the first point and the last point in the list are identical: `1 542935 1619969` and `21 542935 1619969`.

The script solution for this task looks like the earlier example to create a polygon but uses the `fileinput` module to read the contents of the text file. The first part of the script looks like the earlier example, as follows:

```
import arcpy
import fileinput
fgdb = "C:/Data/Demo.gdb"
textfile = "C:/Data/points.txt"
fc = "lake"
sr = arcpy.SpatialReference(2236)
arcpy.env.workspace = fgdb
arcpy.CreateFeatureclass_management(fgdb, fc, "Polygon", 
                                    "", "", "", sr)
with arcpy.da.InsertCursor(fc, ["SHAPE@"]) as cursor:
    array = arcpy.Array()
    point = arcpy.Point()
```

The only additions are importing the `fileinput` module, pointing to the input text file, and setting the coordinate system as a variable.

Next, the properties of the `Point` objects must be set using the values in the text file. This step requires the `fileinput` module to read the text file and the `split()` method to parse the text into separate strings for the point ID number, the x-coordinate, and the y-coordinate. The script must iterate over the lines of the input text file, create a `Point` object for every line, and add each `Point` object to the `Array` object. These lines of code are as follows:

```
 for line in fileinput.input(textfile):
        point.ID, point.X, point.Y = line.split()
        array.add(point)
```

The `split()` method returns a list of strings using the argument of the method as the delimiter. When no argument is specified (as is the case here), the `split()` method uses consecutive spaces as the delimiter. For each line, the `split()` method returns a list of three strings. These values are then assigned to the ID, X, and Y properties of the `Point` object.

The final lines of code create the `Polygon` object from the array of `Point` objects and create the polygon feature. The text file is closed to avoid any data locks, as follows:

```
 polygon = arcpy.Polygon(array)
    cursor.insertRow([polygon])
    fileinput.close()
```

The result of the script is a new feature class called lake with a single polygon feature, as shown in the figure.

![Polygon feature representing a lake.](OEBPS/image/ch09_fig009.jpg)

The script solution uses a cursor to create the new polygon feature, but the alternative solution that copies the geometry object to a new feature class is equally valid.

## 9.8 Using cursors to set the spatial reference

The spatial reference for a feature class describes the coordinate system, the spatial domain, and the precision. The spatial reference is typically set when the feature class is created, as illustrated in the earlier examples. However, specifying a spatial reference is not required, and when none is specified, it results in an unknown coordinate system. In this case, the Define Projection tool can be used to record the coordinate system information for the feature class after it is created.

A spatial reference applies to all the features in a feature class. By default, the spatial reference of the geometry of an object returned from a cursor is, therefore, the same as the spatial reference of the feature class opened by the cursor. In certain circumstances, however, you may be working with geometries that have a different spatial reference from the feature class—for example, if you have a feature class in a state plane coordinate system and you want to insert new features using a text file that has Universal Transverse Mercator (UTM) coordinates. In this case, you could set the spatial reference on the insert cursor to ensure proper conversions. You would open an insert cursor on the feature class and set the spatial reference of the cursor to UTM, thus declaring that the geometries to be inserted must be converted from UTM to state plane.

You can also set the spatial reference of a search cursor. Specifying a spatial reference that is different from the spatial reference of the feature class results in geometries that are converted into the spatial reference of the cursor.

Consider the example of using a point feature class in state plane coordinates and writing a script that exports the x,y coordinate pairs of the point features in decimal degrees. The `SearchCursor` class establishes a read-only cursor on the state plane coordinates of the feature class, but the spatial reference of this cursor is set to the desired geographic coordinate system, in decimal degrees. Setting the spatial reference is accomplished using the following code:

```
import arcpy
arcpy.env.workspace = "C:/Data"
mytext = "C:/Data/result.txt"
fc = "hospitals.shp"
prjfile = "C:/Projections/GCS_NAD_1983.prj"
sr = arcpy.SpatialReference(prjfile)
with arcpy.da.SearchCursor(fc, ["SHAPE@"], "", sr) as cursor:
```

Next, an output file is created, using the `open()` function. This function opens the file in write mode (`"w"`) so that new lines of text can be written to it, as follows:

```
 output = open("result.txt", "w")
```

The next step is to iterate over the rows, create a geometry object for each row, and write the x,y coordinates to the output file using the `write()` method. This part of the code is as follows:

```
 for row in cursor:
        point = row[0]
        output.write(f"{point.X} {point.Y}\n")
```

The coordinates are written as decimal degrees in a string, with a space separating the coordinates of point features, and with a line break (\n) to start each pair of coordinates on a new line. The last step is to close the output file using the `close()` method. The complete code is as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data"
mytext ="C:/Data/result.txt"
fc = "hospitals.shp"
prjfile = "C:/Projections/GCS_NAD_1983.prj"
sr = arcpy.SpatialReference(prjfile)
with arcpy.da.SearchCursor(fc, ["SHAPE@"], "", sr) as cursor:
    output = open(mytext, "w")
    for row in cursor:
        point = row[0]
        output.write(f"{point.X} {point.Y}\n")
    output.close()
```

In this example, the spatial reference is set by using an existing projection file (.prj), but it also can be obtained from an existing feature class or by using a factory code.

## 9.9 Using geometry objects to work with geoprocessing tools

Inputs for geoprocessing tools often consist of feature classes. Sometimes, however, these feature classes do not yet exist and must be created from geometry information. In this case, you can create a new feature class, populate the feature class using cursors, and then use the feature class in geoprocessing tools. This workflow can become cumbersome, however. As discussed earlier in this chapter, an alternative is to use geometry objects instead of temporary feature classes to make geoprocessing simpler. This section examines this alternative in more detail.

For example, the following code creates a list of geometry objects from a list of coordinates, and then uses the geometry objects as input to the Buffer tool, as follows:

```
import arcpy
arcpy.env.workspace = "C:/Data"
coordlist = [[523017.4, 4260650.0],
             [523125.8, 4260732.6],
             [523084.1, 4260787.2]]
pointlist = []
sr = arcpy.SpatialReference("NAD 1983 UTM Zone 10N")
for x, y in coordlist:
    point = arcpy.Point(x,y)
    pointgeometry = arcpy.PointGeometry(point, sr)
    pointlist.append(pointgeometry)
arcpy.Buffer_analysis(pointlist, "buffer.shp", "10 METERS")
```

In the example code, the geometry objects are created as a list of `Point` objects. First, an empty list is created using `pointlist = []` to store the geometry objects. In the `for` loop, the list of coordinate pairs is used to create `Point` objects using the `Point` class. These objects are used by the `PointGeometry` class to create geometry objects with a spatial reference, which are appended to the list. This list of geometry objects becomes the input for the Buffer tool. An alternative is to first create a feature class based on the list of coordinates, but if this feature class is not necessary for anything else, the use of geometry objects will result in more efficient code. No files are written to the output other than the final desired result.

Geometry objects can also be created directly as the output of geoprocessing tools. For example, the following code uses geometry objects as the output of the Copy Features tool. The result is a list of geometry objects, which can be used to determine certain properties, as follows:

```
import arcpy
fc = "C:/Data/roads.shp"
geolist = arcpy.CopyFeatures_management(fc, arcpy.Geometry())
length = 0
for geometry in geolist:
    length += geometry.length
print(f"Total length: {length}")
```

The use of geometry objects can improve the efficiency of your code because it avoids the steps of creating temporary feature classes and using a cursor to read through all the features.

## Points to remember

*   Points, polylines, and polygons are examples of geometry objects. You can work with geometry objects and their properties by setting a cursor on the Shape field of a feature class. You can work with the full geometry object (i.e., `SHAPE@`), including all its properties, such as length and area, but you can also use geometry tokens (e.g., `SHAPE@XY`) as shortcuts to specific properties.
*   Geometry objects are often used to carry out tasks in memory instead of creating a new temporary feature class or modifying existing feature classes.
*   Reading geometries can be accomplished using a search cursor. Specific approaches are necessary to read the properties of multipart features and polygons with holes.
*   ArcPy includes several classes to work with geometry objects. The most basic is the `Point` class, which is the equivalent of a single vertex and is used to create all other geometry objects. Polyline and polygon features consist of multiple vertices and are constructed using two or more `Point` objects.
*   New features can be created using an insert cursor on a feature class or by using a geoprocessing tool to copy geometry objects to a new feature class. Features are constructed from vertices, which are created using `Point` objects. Coordinates can be entered directly into a script or read from a file to create `Point` objects. To create polyline and polygon features, multiple `Point` objects are combined into an `Array` object.
*   The spatial reference can be set on cursors to work with geometries in a coordinate system that is different from that of the feature class.

## Key terms

*   <dfn class="calibre20">[exterior ring](#PythonScr-9.xhtml_exterior_ring)</dfn>
*   <dfn class="calibre20">[format code](#PythonScr-9.xhtml_format_code)</dfn>
*   <dfn class="calibre20">[geometry object](#PythonScr-9.xhtml_geometry_object)</dfn>
*   <dfn class="calibre20">[geometry token](#PythonScr-9.xhtml_geometry_token)</dfn>
*   <dfn class="calibre20">[interior ring](#PythonScr-9.xhtml_interior_ring)</dfn>
*   <dfn class="calibre20">[multipart feature](#PythonScr-9.xhtml_multipart_feature)</dfn>
*   <dfn class="calibre20">[multipoint feature](#PythonScr-9.xhtml_multipoint_feature)</dfn>
*   <dfn class="calibre20">[null point](#PythonScr-9.xhtml_null_point)</dfn>
*   <dfn class="calibre20">[path](#PythonScr-9.xhtml_path)</dfn>
*   <dfn class="calibre20">[polygon with holes](#PythonScr-9.xhtml_polygon_with_holes)</dfn>
*   <dfn class="calibre20">[ring](#PythonScr-9.xhtml_ring)</dfn>
*   <dfn class="calibre20">[single-part feature](#PythonScr-9.xhtml_single-part_feature)</dfn>
*   <dfn class="calibre20">[vertex](#PythonScr-9.xhtml_vertex)</dfn>

## Review questions

*   Explain when you would use the full geometry object (i.e., `SHAPE@`) and when you would use a different geometry token when working with cursors.
*   What is the difference between the `Point` and `PointGeometry` class in ArcPy?
*   Describe the steps involved in reading the geometry of existing features and printing the coordinates of the vertices.
*   How do multipart features and polygons with holes impact the way you work with geometry objects?
*   Describe the steps involved in creating new features using geometry objects based on a list of coordinate values.
*   What purpose does the `Array` class in ArcPy serve, and when would you use it?

# Chapter 10 Working with rasters

## 10.1 Introduction

Rasters present a unique type of spatial data, and many geoprocessing tools are designed specifically to take advantage of the raster data structure. ArcPy includes the `arcpy.sa` (Spatial Analyst) and `arcpy.ia` (Image Analyst) modules, which provide access to many geoprocessing tools to work with imagery and raster data. This chapter illustrates how to use ArcPy to work with raster objects, to list and describe rasters, and to perform raster data analysis and processing. ArcPy also integrates map algebra into the Python environment. Additional functions and classes of the `arcpy.sa` and `arcpy.ia` modules are also covered, including specific classes to support tool parameters, the Raster Cell Iterator to iterate over individual cells, and functions to replicate the capabilities of raster functions.

## 10.2 Understanding raster data

In the raster data model, the surface of the earth is represented as a grid of equally sized <dfn id="PythonScr-10.xhtml_cell" class="calibre20">cells</dfn>, also called <dfn id="PythonScr-10.xhtml_pixel" class="calibre20">pixels</dfn>. Each cell represents one small portion of the earth. The attributes of the cell tell us something about that part of the earth.

The terms <dfn id="PythonScr-10.xhtml_imagery" class="calibre20">imagery</dfn> and <dfn id="PythonScr-10.xhtml_raster" class="calibre20">raster</dfn> often are used interchangeably, but they are not identical. An image is a two-dimensional pictorial representation—for example, an aerial photograph or satellite image. Raster is the data model used to store information in the form of cells. In GIS, imagery is stored as raster datasets. A <dfn id="PythonScr-10.xhtml_raster_dataset" class="calibre20">raster dataset</dfn> is a raster spatial data model that is stored on disk or in a geodatabase. However, many raster datasets do not represent imagery—for example, a raster of elevation data or rainfall amounts. Effectively, all images are rasters, but not all rasters are images. Many of the tools that work on imagery also work on other types of rasters, so the distinction is not always critical for learning how to perform processing and analysis of raster datasets.

Some rasters store only one piece of information about a cell—for example, an elevation raster may store the elevation value in meters only. This information can be stored in a single <dfn id="PythonScr-10.xhtml_raster_band" class="calibre20">raster band</dfn>, which represents one layer in a raster dataset. Other rasters store multiple pieces of information about a cell—for example, a satellite image may capture information at different wavelengths. This information requires multiple bands.

In a raster dataset, each cell contains the attribute information for that location. Typically, the attribute is determined by taking the average value of the entire space that each cell occupies. For example, if a Landsat image has a cell size of 30 meters, every cell corresponds to an area of 30 by 30 meters on the ground. The attributes recorded for a given cell (e.g., reflectance values) represent the average value for that area of 30 by 30 meters. So rasters with small cells, which cover a smaller area on the ground, provide greater detail. The cell size of a raster is also referred to as the raster’s <dfn id="PythonScr-10.xhtml_spatial_resolution" class="calibre20">spatial resolution</dfn>. A small cell size means more detail, which means a higher spatial resolution. Other types of resolution include spectral resolution (number of bands), temporal resolution (frequency), and radiometric resolution (sensitivity of the sensor).

Raster data types are based on what the data represents. They include <dfn id="PythonScr-10.xhtml_continuous_raster" class="calibre20">continuous rasters</dfn>, for phenomena such as elevation or rainfall; <dfn id="PythonScr-10.xhtml_discrete_raster" class="calibre20">discrete rasters</dfn>, for phenomena such as land use and soils; and imagery, obtained using airplanes, drones, and satellites. Imagery is a special form of continuous raster because the cell values typically store reflectance values on a continuous scale.

Raster datasets can be stored in several formats, including stand-alone formats such as TIFF (.tif file extension) and Esri GRID (no file extension). Raster datasets can also be stored in a geodatabase. A raster dataset is any valid raster format organized into one or more bands. Multiple raster datasets can be appended together to create a mosaic dataset for a larger area. A <dfn id="PythonScr-10.xhtml_mosaic_dataset" class="calibre20">mosaic dataset</dfn> is a collection of raster datasets stored in a catalog.

ArcGIS Pro has many features for managing, analyzing, visualizing, and sharing raster data. ArcPy has several approaches to using these features in Python scripting. These approaches include the following:

*   Many data management tasks for raster and imagery can be accomplished using ArcPy functions. For example, the Data Management Toolbox in ArcGIS Pro includes a Raster toolset with several dozen geoprocessing tools for basic manipulation of raster data, including processing raster datasets, working with mosaics, and managing properties of raster datasets. Several other tools for raster data can be found in other toolboxes and toolsets—for example, for data conversions between raster and other formats for projections.
*   The Spatial Analyst and Image Analyst extensions of ArcGIS Pro include many other specialized geoprocessing tools to work with imagery and raster data. Most of these tools are available as functions of the `arcpy.sa` and `arcpy.ia` modules, respectively.
*   Additional functions of `arcpy.sa` and `arcpy.ia` replicate the functionality found in raster functions in ArcGIS Pro. Raster functions include capabilities not found in geoprocessing tools.
*   Raster datasets can be converted to a NumPy array to be used in other Python packages.

The following sections review these capabilities.

## 10.3 Using the Spatial Analyst and Image Analyst modules

ArcGIS Pro includes two extensions to work with raster data and imagery: Spatial Analyst and Image Analyst. The functionality of these extensions is implemented in ArcPy using the `arcpy.sa` and `arcpy.ia` modules, respectively. The functionality provided by these modules is largely the same as that of the tools in their respective toolboxes. For example, you can use the `arcpy.sa` module to run the Slope tool. In addition, the `arcpy.sa` and `arcpy.ia` modules integrate map algebra directly into the Python environment. <dfn id="PythonScr-10.xhtml_map_algebra" class="calibre20">Map algebra</dfn> is a language that defines the syntax for combining raster layers by applying operators to create new raster layers. The two modules provide support for <dfn id="PythonScr-10.xhtml_map_algebra_operator" class="calibre20">map algebra operators</dfn>. These operators are the same as those used in geoprocessing tools such as Raster Calculator—for example, addition (`+`), multiplication (`*`), and Boolean And (`&`).

The functionality of the Spatial Analyst and Image Analyst modules overlaps substantially. Tools that are common to both modules include tools for map algebra, overlay, image classification, and statistical analysis. Tools that are unique to Spatial Analyst include many general raster analysis tools (e.g., tools for distance analysis, interpolation, reclassification, and several others), as well as more domain-specific tools (e.g., tools for groundwater, hydrology, and solar radiation). Tools that are unique to Image Analyst include specialized tools for deep learning and motion imagery analysis. All these tools are available in ArcPy through the `arcpy.sa` and `arcpy.ia` modules.

Combined, the two modules provide access to many raster geoprocessing tools. Consider the following code that runs the Slope tool:

```
import arcpy
elev = arcpy.Raster("C:/Raster/elevation")
outraster = arcpy.sa.Slope(elev)
```

The example code creates a raster object using the `Raster` class; the next section discusses this in more detail. Notice that the Slope tool is called using `arcpy.sa.Slope`, which appears to follow the regular syntax used for all tools: `arcpy.<toolboxalias>.<toolname>`. However, the alternative `arcpy.<toolname>_<toolboxalias>` syntax does not apply here, and `arcpy.Slope_sa` is not valid. Because `sa` is a module, and not just the alias of a toolbox, the code can be simplified as follows:

```
import arcpy
from arcpy.sa import *
elev = arcpy.Raster("C:/Raster/elevation")
outraster = Slope(elev)
```

The statement `from arcpy.sa import *` imports all the functions from the `arcpy.sa` module, and tools therefore can be called directly—for example, `Slope` versus `arcpy.sa.Slope`. Initially, this may not appear to be much of a saving, but imagine having several dozen functions in a single script—omitting `arcpy.sa` several dozen times makes your code shorter and easier to read.

Spatial Analyst and Image Analyst, like other extensions, require a license. Chapter 5 covers licensing in detail. The most common licensing type in ArcGIS Pro is a Named User license. With this type of license, the licensing of extensions is set by the user account. You should check whether a Spatial Analyst or Image Analyst license is available before running a tool from `arcpy.sa` or `arcpy.ia`.

A typical script accomplishes this task as follows:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
if arcpy.CheckExtension("Spatial") == "Available":
    print("Spatial Analyst license is available.")
    <map algebra or geoprocessing tools>
    print("Processing complete.")
else:
    print("Spatial Analyst license is unavailable.")
```

For Concurrent Use licenses, you can obtain a license for extensions from within the script using the `CheckOutExtension()` function. Chapter 5 provides code examples.

Because of the overlap between the two extensions, many tools are available through both the `arcpy.sa` and `arcpy.ia` modules. This overlap also impacts how licenses are used. Consider the example of the Con tool, which is available with either a Spatial Analyst or Image Analyst license. The following script uses the Con tool from the `arcpy.ia` module:

```
import arcpy
from arcpy.ia import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
inras = Raster("elevation")
where = "VALUE >= 1500"
outras = Con(inras, 1, 0, where)
outras.save("outcon")
```

Consider the scenario in which, at runtime, no license for Image Analyst is available, but a license for Spatial Analyst is available. The script completes successfully because at least one of the necessary licenses is available. That is, for tools available in both `arcpy.sa` and `arcpy.ia`, you do not need to worry about which module to use in your scripts. Even so, only a handful of tools are available in `arcpy.ia` that are not available in `arcpy.sa`, and `arcpy.sa` includes by far the largest number of tools. Most scripts that use tools common to both modules, therefore, should employ the `arcpy.sa` module.

## 10.4 Working with raster objects

ArcPy contains a `Raster` class that references a raster dataset. A <dfn id="PythonScr-10.xhtml_raster_object" class="calibre20">raster object</dfn> can be created in three ways: (1) by referencing an existing raster on disk, (2) by running a geoprocessing tool, or (3) by using a map algebra statement. Raster objects are important when working with raster datasets in Python scripting because they are widely used as the inputs and outputs of geoprocessing tools.

The syntax for the raster object is

```
Raster(inRaster, {is_multidimensional})
```

The `inRaster` parameter is the input raster dataset or list of raster datasets. You can also use a `RasterInfo` object as the input, which describes a set of raster properties. This latter approach is useful for creating a new raster dataset from an existing one while modifying some of its properties. The `is_multidimensional` parameter is a Boolean to indicate whether the input is multidimensional. The default is `False`. Multidimensional data represents data captured at different times and different depths or heights, which is common for atmospheric and oceanographic data. Common formats for multidimensional data are netCDF and HDF. Raster datasets consisting of multiple bands, however, are not considered multidimensional.

The following code illustrates how to create a raster object by referencing a raster on disk:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
myraster = arcpy.Raster("elevation")
```

The `Raster` class is a regular class of ArcPy, not of the `arcpy.sa` or `arcpy.ia` module. As a result, the preceding example code does not require using one of these modules.

Many geoprocessing tools return a raster object, as follows:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
outraster = Slope("elevation")
```

Because the Slope tool is employed, it is necessary to use the `arcpy.sa` module. In both cases, the resulting raster object can be used in Python statements, additional geoprocessing tools, and map algebra expressions.

Raster objects have many properties, including `bandCount`, `compressionType`, `format`, `height`, `width`, `pixelType`, `spatialReference`, and others. These properties are mostly read-only. The same properties can also be obtained using the `Describe()` and `da.Describe()` functions, which section 10.5 explains in more detail. Although it is best practice to access the properties of a raster dataset using the raster object, using the `Describe()` and `da.Describe()` functions is also valid and sometimes required.

The following example shows how to access these properties. The script creates a raster object by referencing a raster dataset on disk and prints selected properties, as follows:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
ras = Raster("elevation")
print(ras.catalogPath)
print(ras.compressionType)
print(ras.format)
print(ras.pixelType)
print(ras.spatialReference.name)
```

Most properties return a string or numeric value, which can be printed directly. The `spatialReference` property returns a `SpatialReference` object, which in turn has many properties. The `name` property of the `SpatialReference` object is printed here for illustration.

For this raster dataset, the result is as follows:

```
C:\Raster\Study.gdb\elevation
LZ77
FGDBR
S16
NAD_1983_Transverse_Mercator
```

Raster objects that are not multidimensional have only one method: `save()`. The raster object (the variable and associated dataset) returned from a geoprocessing tool or map algebra expression is temporary by default. The variable and the dataset are deleted when the variable goes out of scope—for example, when ArcGIS Pro is closed or when a stand-alone script is closed. The `save()` method can be used to make the raster object permanent. The syntax of the `save()` method is

```
Raster.save({name})
```

Building on the earlier examples, the raster object returned by the Slope tool is temporary but can be made permanent using the following code:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
outraster = Slope("elevation")
outraster.save("slope")
```

It may appear counterintuitive that geoprocessing operations and map algebra expressions result in temporary outputs and that you need a separate step to save the result. Typically, you want the result to be a file on disk. Keep in mind that a typical workflow using rasters often involves numerous steps. If only the final output is needed, using temporary outputs for intermediate steps results in fewer output files and lower storage requirements.

Multidimensional raster objects have additional methods to obtain the attributes, names, and values of multidimensional data.

## 10.5 Describing raster properties

Rasters can be described using the `Describe()` and `da.Describe()` functions. Chapter 6 discusses these functions. Both functions return the properties of a specified data element. These properties are dynamic, which means they depend on the data type being described. For example, when the `Describe()` function is used on rasters, a set of generic properties is returned in addition to properties that are unique to the specific raster element.

As a reminder, the two functions give you access to the same information but in a slightly different manner. The `Describe()` function returns the information as properties of the `Describe` object, whereas the `da.Decribe()` function returns the information as a dictionary where the keys correspond to the properties. Although this difference impacts the syntax, the general functionality of both functions is the same.

The previous section discussed how properties for raster datasets can be accessed using raster objects, and there is substantial overlap between those properties and the functionality of the `Describe()` and `da.Describe()` functions. However, in some scenarios, it is more convenient to use the two functions instead of working with raster objects. This includes working with raster bands, as opposed to working with raster datasets. A clear distinction between these two important raster data elements is therefore in order:

*   Raster dataset—a raster spatial data model that is stored on disk or in a geodatabase. Raster datasets can be stored in many formats, including TIFF, JPEG, IMAGINE, Esri GRID, and MrSID. Raster datasets can be single band or multiband.
*   Raster band—one layer in a raster dataset that represents data values for a specific range in the electromagnetic spectrum or other values derived by manipulating the original image bands. Many types of satellite images, for example, contain multiple bands.

Properties for each of these elements vary. For example, the format (TIFF, JPEG, and others) is a property of the raster dataset whereas the cell size is a property of the raster band. The general `dataType` property can be used to determine the type of data element. All properties, however, are accessed using the same `Describe()` and `da.Describe()` functions.

The following code illustrates the use of the `Describe()` function, which returns an object with properties that can be accessed:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.Describe(raster)
print(desc.dataType)
```

For this example of a raster in TIFF format, the `dataType` property returns the type `RasterDataset`. The same information can be obtained using `da.Describe()`, but the function returns a dictionary. In this dictionary, `dataType` is the key, and `RasterDataset` is the corresponding value:

```
desc = arcpy.da.Describe(raster)
print(desc["dataType"])
```

Although both functions can be used to obtain the same information, the rest of this chapter uses `da.Describe()` because the dictionary provides several advantages.

Properties that are specific only to raster datasets include the following:

*   `bandCount`—the number of bands in the raster dataset
*   `compressionType`—the <dfn id="PythonScr-10.xhtml_compression" class="calibre20">compression</dfn> type (LZ77, JPEG, JPEG2000, or None), where compression reduces the size of the file on disk
*   `format`—the raster format (GRID, IMAGINE, TIFF, and more)
*   `permanent`—indicates the permanent state of the raster: `False` if the raster is temporary, `True` if the raster is permanent
*   `sensorType`—the sensor type used to capture the image

Once it is determined that an element is a raster dataset, these properties can be accessed. For example, the following code includes several properties used to describe the TIFF file:

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.da.Describe(raster)
print(desc["dataType"])
print(desc["bandCount"])
print(desc["compressionType"])
```

This .tif file is a single-band uncompressed TIFF, and therefore the property `bandCount` returns a value of `1,` and `compressionType` returns a value of `None`. All these properties can also be determined using a raster object.

Many other properties commonly associated with rasters can be accessed for individual raster bands only. For example, the cell resolution is an important raster property, but individual bands within one raster dataset can have different resolutions. Several properties are specific to raster bands, including the following:

*   `height`—the number of rows
*   `isInteger`—indicates whether the raster band is an integer type
*   `meanCellHeight`—the cell size in y direction
*   `meanCellWidth`—the cell size in x direction
*   `noDataValue`—the NoData value of the raster band
*   `pixelType`—the pixel type, such as 8-bit integer, 16-bit integer, single-precision floating point, and others
*   `primaryField`—the index of the field
*   `tableType`—the class name of the table
*   `width`—the number of columns

For single-band raster datasets, the band itself does not have to be specified (there is only one, after all), and the properties can be accessed directly by describing the raster dataset. For example, the following code determines the cell size and pixel type of a <dfn id="PythonScr-10.xhtml_single-band_raster" class="calibre20">single-band raster</dfn>:

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.da.Describe(raster)
print(desc["meanCellHeight"])
print(desc["meanCellWidth"])
print(desc["pixelType"])
```

For this example, the code returns values of 30.0 by 30.0 and U8—meaning the cell size is 30 by 30 meters, and the pixel type is an unsigned 8-bit integer. An unsigned integer does not store negative values, whereas a signed integer does. These properties do not report the horizontal units, which must be obtained from the spatial reference information. For example, the following code determines the name of the spatial reference and the unit:

```
spatialref = desc["spatialReference"]
print(spatialref.name)
print(spatialref.linearUnitName)
```

For <dfn id="PythonScr-10.xhtml_multiband_raster" class="calibre20">multiband rasters</dfn>, however, the individual bands must be specified. Without a specific band, properties such as cell size, height, width, and pixel type cannot be determined. Consider the following example of a raster called tm.img that consists of three bands using the same script:

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "tm.img"
desc = arcpy.da.Describe(raster)
print(desc["meanCellHeight"])
```

Because the raster dataset tm.img contains multiple bands, the band-specific properties cannot be accessed for the raster dataset itself, and the code returns an error:

```
KeyError: 'meanCellHeight'
```

Specific bands are referenced using Band_1, Band_2, and so on. The following code illustrates how the properties for a band in a multiband raster dataset are accessed:

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
rasband = "sentinel.tif/Band_1"
desc = arcpy.da.Describe(rasband)
print(desc["dataType"])
print(desc["meanCellHeight"])
```

This code returns `RasterBand` for the data type as well as the cell size for this specific raster band.

Individual bands in a raster are sometimes referenced as Layer_1, Layer_2, and so on instead of Band_1, Band_2, and the like. You can determine the names of the bands using the `children` property. This property returns a dictionary, just like the dictionary returned by the `da.Describe()` function. You can access the properties of each band using the dictionary’s keys, just as you can access the properties of a raster dataset. The following example code determines the names of the bands of a multiband raster dataset:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
landsat = "tm.img"
desc = arcpy.da.Describe(landsat)
for rband in desc["children"]:
    print(rband["name"])
```

For a typical multiband raster dataset, the result is as follows:

```
Layer_1
Layer_2
Layer_3
```

When writing scripts to work with rasters, you may need to determine the number of bands. Code that works for a single-band raster may not work for a multiband raster. The `bandCount` property of a raster dataset can determine the number of bands. If the number of bands is greater than 1, the raster dataset is considered multiband. You can use the band count to generate a list of band names using the base Layer_ or Band_.

The following example code prints the number of rows and columns for both single-band and multiband rasters. For multiband rasters, the properties for each band are printed.

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "tm.img"
rdesc = arcpy.da.Describe(raster)
bandcount = rdesc["bandCount"]
if bandcount == 1:
    print("Raster name: " + str(rdesc["baseName"]))
    print("No. rows: " + str(rdesc["height"]))
    print("No. columns: " + str(rdesc["width"]))
if bandcount > 1:
    counter = 1
    while counter <= bandcount:
        band = "Layer_" + str(counter)
        bdesc = arcpy.da.Describe(raster + "/" + band)
        print("Raster name: " + str(rdesc["baseName"]))
        print("Band name: " + str(bdesc["baseName"]))
        print("No. rows: " + str(bdesc["height"]))
        print("No. columns: " + str(bdesc["width"]))
        counter += 1
```

The script uses the `bandCount` property of the raster dataset to determine whether the raster is single band or multiband. For single-band raster datasets, the name, height, and width are obtained for the raster dataset, and you do not need to specify a specific band. For multiband raster datasets, the script iterates over the bands called Layer_1, Layer_2, and so on until the total number of bands is reached. The name, height, and width are determined for each band.

For a typical multiband raster dataset, the output is as follows:

```
Raster name: tm
Band name: Layer_1
No. rows: 1913
No. columns: 1990
Raster name: tm
Band name: Layer_2
No. rows: 1913
No. columns: 1990
Raster name: tm
Band name: Layer_3
No. rows: 1913
No. columns: 1990
```

In this example, the properties are the same for all the bands in the multiband raster, but this is not always the case.

Note that the assumption in this example code is that the names of the bands start with `"``Layer_"`, but if that is not certain, you can use the `children` property to confirm the names, which is a more robust solution.

Although you can describe the bands in the multiband raster using `Describe()` or `da.Describe()`, certain types of analysis may require you to access the bands as raster objects. This is accomplished by iterating over the bands and using the `Raster` class to create a raster object of each band. The catalog paths are printed for confirmation:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
landsat = "tm.img"
desc = arcpy.da.Describe(landsat)
for rband in desc["children"]:
    name = rband["name"]
    ras = arcpy.Raster("tm.img" + "/" + name)
    print(ras.catalogPath)
```

The result for a typical multiband raster is as follows:

```
C:\Raster\tm.img\Layer_1
C:\Raster\tm.img\Layer_2
C:\Raster\tm.img\Layer_3
```

This solution is more robust and concise than the previous example because you do not need to determine the band count as a separate step, and the names of the bands are determined in the script without making any assumptions about their names.

## 10.6 Listing rasters

The examples so far have worked with individual raster datasets. In many cases, scripting is used to perform processing and analysis tasks of many raster datasets. This is where list functions come in. Chapter 6 explains list functions but this chapter revisits these functions to demonstrate their use in working with raster datasets. The `ListRasters()` function returns a Python list of raster names in a workspace. The syntax of the function is

```
ListRasters({wild_card}, {raster_type})
```

An optional `wild_card` parameter limits the list based on the names of the rasters. The optional `raster_type` parameter limits the list based on the type of raster—for example, JPEG or TIFF.

The following code illustrates the use of the `ListRasters()` function to print a list of raster names in a workspace:

```
import arcpy
arcpy.env.workspace = "C:/raster"
rasterlist = arcpy.ListRasters()
for raster in rasterlist:
    print(raster)
```

The output is as follows:

```
elevation
landcover.tif
tm.img
```

The name of each raster is printed, along with an optional file extension. For example, the file extension is .img for the ERDAS IMAGINE format, .tif for the TIFF format, .jpg for the JPEG format, and so on. No file extensions are added for the Esri GRID (global resource information database) format or for rasters stored in a geodatabase. Therefore, when no file extension is present, make sure to determine whether you are working with a raster in GRID format or with a raster in a geodatabase.

The parameters of the `ListRasters()` function filter the results. For example, the following code prints a list of the rasters in the workspace that are in the ERDAS IMAGINE format:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
rasterlist = arcpy.ListRasters("*", "IMG")
for raster in rasterlist:
    print(raster)
```

Once the raster names are obtained, other functions can be used to describe the data or perform other processing tasks. It is important to recognize that the `ListRasters()` function returns a list of names of raster datasets, not raster objects. The following example illustrates how to iterate over the list of raster names and create a raster object for each raster dataset:

```
import arcpy
arcpy.env.workspace = "C:/Raster"
rasterlist = arcpy.ListRasters()
for raster in rasterlist:
    myras = arcpy.Raster(raster)
    print(myras.name)
    print(myras.format)
```

The script prints the name and format of each raster object, but printing them serves only as a temporary placeholder for more meaningful tasks. Once the raster objects are obtained, they can be used in geoprocessing tools and map algebra statements.

## 10.7 Raster analysis using geoprocessing tools

An important aspect of working with raster data in scripting is to perform raster data analysis. Most of the tools of the Spatial Analyst and Image Analyst extensions are available as functions of the `arcpy.sa` and `arcpy.ia` modules. Earlier sections have already illustrated examples of running tools from these modules, but this process is revisited here in more detail.

Consider the following example that runs the Slope tool from the `arcpy.sa` module:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
elev = arcpy.Raster("C:/Raster/"elevation")
outraster = Slope(elev)
```

The syntax of the Slope tool is as follows:

```
Slope(in_raster, {output_measurement}, {z_factor}, 
      {method}, {z_unit}, {analysis_target_device})
```

When comparing this syntax to the tool dialog box of the Slope tool, however, something appears to be missing. The tool dialog box shows the output raster as a required parameter, but this parameter is missing from the syntax of the function in `arcpy.sa`.

![Slope tool dialog box showing Output Raster as a required parameter.](OEBPS/image/ch10_fig001.jpg)

The output from running the Slope tool using `arcpy.sa.Slope` is a raster object, and this object is assigned to a variable, as follows:

```
outraster = Slope(elev)
```

Returning the output as a raster object is different from other geoprocessing tools, in which the output is a parameter of the tool. It is important to recognize that unless the output is assigned to a variable, the raster object is not stored. For example, consider the following line of code:

```
Slope(elev)
```

This code runs the Slope tool and returns a raster object, but the result is not stored, and the line of code does not accomplish anything.

The raster object is temporary but can be made permanent by calling the `save()` method on the raster object. However, you do not need to make raster objects permanent to use them in later steps in the same script.

The following example runs the Slope tool, followed by the Con tool to classify the resulting slope raster into two categories based on a threshold of 10 degrees:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = Raster("elevation")
slope = Slope(elev)
slope_con = Con(slope, 1, 0, "VALUE >= 10")
slope_con.save("slope_class")
```

The result of the script is a new raster dataset called slope_class with values of 0 and 1\. The result from running the Slope tool is stored only in memory as a temporary raster object. This approach to scripting is faster than writing all the intermediate datasets to disk, and it saves file storage space.

As illustrated in the previous examples, the output from running a geoprocessing tool as a function of `arpy.sa` or `arcpy.ia` is a raster object. This output is not a parameter of the function. Some raster tools, however, have other outputs, and these are handled differently.

Consider the Viewshed tool, which determines the locations visible to a set of observer locations. The general syntax of this tool is as follows:

```
Viewshed(in_raster, in_observer_features, {z_factor}, 
         {curvature_correction}, {refractivity_coefficient}, 
         {out_agl_raster})
```

The required inputs are the input surface raster (e.g., an elevation raster) and one or more point or polyline features to be used as observer locations. An optional parameter is called `out_agl_raster`. This is referred to as the above ground level (AGL) raster. AGL represents the height that must be added to an otherwise nonvisible cell to make it visible by at least one observer.

First, Viewshed is run without specifying the AGL output:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Visibility"
dem = Raster("elevation")
obs = "summits.shp"
view = Viewshed(dem, obs)
view.save("view.tif")
```

The result of the Viewshed tool is a raster object that can be made permanent if needed. To obtain the optional AGL output, it must be specified as a parameter of the function:

```
view = Viewshed(dem, obs, out_agl_raster="agl.tif")
```

The AGL output is saved directly as a raster dataset on disk and not returned as a raster object. Running the tool still returns the viewshed result as a raster object, but the second output is saved directly as a file on disk.

Not all raster tools create raster datasets as outputs. Consider the Tabulate Area tool, which creates a cross tabulation between two datasets and outputs the results as a table. The general syntax of this tool is as follows:

```
TabulateArea(in_zone_data, zone_field, in_class_data, class_field, 
             out_table, {processing_cell_size}, {classes_as_rows})
```

The two data inputs can be integer rasters or feature layers. The two fields specify the zone and class values to be used when performing the cross tabulation. A typical application of this tool is to use a raster of elevation zones (e.g., low, medium, high) and land cover (water, grassland, forest, and so on) and determine the area of each land cover class in each elevation zone. The output table contains a summary of the area of each class in each zone.

Because the output of the Tabulate Area tool is a table, it is not returned as a raster object as with other raster tools, but the output table is specified as a tool parameter. The following script carries out a cross tabulation between elevation zones and land cover and saves the result as a geodatabase table:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
zones = Raster("elev_zones")
lc = Raster("landcover")
TabulateArea(zones, "VALUE", lc, "VALUE", "crosstab")
```

In this example, you do not need to assign the output to a variable because the output table is saved as a permanent geodatabase table. Because the tool does not create raster output, the tool returns a result object rather than a raster object as other geoprocessing tools do. You do not need to work with this result object to save the output table, but it does make it possible to use the outputs in subsequent steps or to retrieve messages.

## 10.8 Using map algebra operators

In addition to providing access to all the geoprocessing tools, the `arcpy.sa` and `arcpy.ia` modules also include map algebra operators. Most of these operators are available as geoprocessing tools under the Math toolset but are also available as operators in Python. Consider the following example, which converts elevation values from feet to meters using the Times tool:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster)
inras = arcpy.Raster("elev_ft")
outras = Times(inras, "0.3048")
outras.save("elev_m")
```

Instead of using the Times tool, the map algebra operator (`*`) can be used. The second-to-last line of code would be as follows:

```
outras = inras * 0.3048
```

This alternative is shorter, but more importantly, it makes it possible to write more elaborate map algebra expressions relatively easily.

Consider the example of a suitability model in which you create three rasters, each representing a different factor in the suitability model. In the final analysis step, you want to add these three rasters together and determine the average suitability score. Your code could be as follows:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
f1 = arcpy.Raster("factor1")
f2 = arcpy.Raster("factor2")
f3 = arcpy.Raster("factor3")
temp1raster = Plus(f1, f2)
temp2raster = Plus(temp1raster, f3)
outraster = Divide(temp2raster, "3")
outraster.save("final")
```

The Plus tool must be used twice to add the three rasters together because the tool can use only two inputs at a time. The Divide tool divides the sum of the three rasters by 3\. Using map algebra expressions, this code can be shortened as follows:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
f1raster = arcpy.Raster("factor1")
f2raster = arcpy.Raster("factor2")
f3raster = arcpy.Raster("factor3")
outraster = (f1 + f2 + f3) / 3
outraster.save("final")
```

This use of expressions saves a fair amount of code and makes it easier to recognize the map algebra expression that represents the logic of the suitability model. If this kind of statement looks familiar, it is probably because you have used Raster Calculator before.

The Raster Calculator tool dialog box looks like the example in the figure.

![Raster Calculator tool dialog box showing sections for Rasters and Tools categories to create a map algebra expression.](OEBPS/image/ch10_fig002.jpg)

The dialog box allows you to create an expression by selecting from the layers and tools. For example, the expression needed for the suitability model is

```
("factor1" + "factor2" + "factor3") / 3
```

In the Raster Calculator tool dialog box, the output raster is specified in a separate entry, as shown in the figure.

![Raster Calculator tool dialog box with the expression from the text entered as the map algebra expression.](OEBPS/image/ch10_fig003.jpg)

The expression looks just like the Python code used earlier. In effect, the map algebra expression in the Raster Calculator tool uses Python syntax. Notice, for example, the double quotes around the names of the rasters, which are strings in the expression. The Raster Calculator tool is one of the few geoprocessing tools that is not part of ArcPy. It can be used as a stand-alone tool or as a tool in ModelBuilder, but it is not a function in ArcPy. The reason is that you can write a map algebra expression directly into a script, without having to use a separate function.

Table 10.1 shows a list of the map algebra operators that are available from the `arcpy.sa` and `arcpy.ia` modules. They are grouped into four categories: Arithmetic, Bitwise, Boolean, and Relational. The equivalent tools in Spatial Analyst are shown in the last column.

Table 10.1 Map algebra operators

| Category | Operator | Description | Spatial Analyst tool |
| --- | --- | --- | --- |
| Arithmetic | - | Subtraction | Minus |
| - | Unary Minus | Negate |
| % | Modulo | Mod |
| * | Multiplication | Times |
| / | Division | Divide |
| // | Integer Division | n/a |
| + | Addition | Plus |
| + | Unary Plus | n/a |
| ** | Power | Power |
| Bitwise | >> | Bitwise Right Shift | Bitwise Right Shift |
| << | Bitwise Left Shift | Bitwise Left Shift |
| Boolean | ~ | Boolean Complement | Boolean Not |
| & | Boolean And | Boolean And |
| ^ | Boolean Exclusive Or | Boolean XOr |
| &#124; | Boolean Or | Boolean Or |
| Relational | < | Less Than | Less Than |
| <= | Less Than And Equal To | Less Than Equal |
| > | Greater Than | Greater Than |
| >= | Greater Than And Equal To | Greater Than Equal |
| == | Equal To | Equal To |
| != | Not Equal To | Not Equal |

A detailed discussion of each operator is beyond the scope of this chapter, but some observations are in order:

*   Most operators have an equivalent tool in the Math toolset, but two do not: // (integer division) and + (unary plus). However, the same task can be accomplished using a combination of other tools.
*   Many of the tools in the Math toolset do not have an equivalent map algebra operator in Python, including commonly used tools such as Abs, Int, Float, Exp10, and Log10.

Some of the most common map algebra operators are illustrated with a few examples. Consider an elevation raster with values ranging from approximately 1,500 to 4,000 feet. For part of a suitability model, you want to identify the areas between 2,500 and 3,000 feet. The following script uses map algebra to carry out this task and saves the results to a new raster:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = arcpy.Raster("elevation")
goodelev = (elev > 2500) & (elev < 3000)
goodelev.save("elev_good")
```

The result is a new raster dataset with values of 1 (for elevation between 2,500 and 3,000) and 0 (for all other elevation values). Saving the result to a new permanent raster is often not necessary if the outputs are used in subsequent analysis steps. When testing your code, however, you may need to save intermediate steps to visualize the results and confirm they are correct.

Notice how the map algebra statement uses parentheses to ensure that the operators are run in the correct order. For example, the same statement without parentheses is

```
elev > 2500 & elev < 3000
```

This statement produces an error:

```
ValueError: The truth value of a raster is ambiguous. Invalid use of raster with Boolean operator or function. Check the use of parentheses where applicable.
```

Specifically, `& elev` is invalid because the elev raster object is not a Boolean. The proper use of parentheses ensures the Boolean And operator (`&`) is placed between two Boolean rasters. Details on using map algebra operators, including the operator precedence, is covered in the ArcGIS Pro help topic “Working with Operators in Map Algebra.”

To expand upon the example, consider a land cover raster using a modified Anderson Land Cover Classification System. Land cover values range from 11 for open water to 95 for emergent herbaceous wetlands. Land cover values of interest are 41 (deciduous forest), 42 (evergreen forest), and 43 (mixed forest). The script must identify those areas that are forest, which can be accomplished using the Boolean Or (|) operator. Finally, the elevation range and land cover types of interest must be combined, resulting in a raster that includes only forested areas between 2,500 and 3,000 feet. The script solution is as follows:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = arcpy.Raster("elevation")
lc = arcpy.Raster("landcover")
goodelev = (elev > 2500) & (elev < 3000)
goodland = (lc == 41) | (lc == 42) | (lc ==43)
result = goodelev & goodland
result.save("final")
```

In this solution, only the final result is saved as a permanent raster. Many other applications of map algebra operations are possible. The map algebra operator can be combined with regular tools to create more complex expressions.

## 10.9 Using classes of the `arcpy.sa` and `arcpy.ia` modules

The `arcpy.sa` and `arcpy.ia` modules contain several classes that are primarily used for defining parameters of raster tools. Typically, these classes are used as shortcuts for tool parameters that otherwise would require a more complicated string value.

Consider the example of the Reclassification tool. With this tool, raster cells are given a new value based on a <dfn id="PythonScr-10.xhtml_remap_table" class="calibre20">remap table</dfn>, also referred to as a reclassification table. The remap table shows how each old value is mapped to a new value. The tool dialog box in the figure shows an example of a land use raster being reclassified into several new values as part of a suitability model.

![Reclassify tool dialog box showing land use values reclassified as new integer values.](OEBPS/image/ch10_fig004.jpg)

In this example, the input values consist of strings that describe the land use type, but these values can also be numeric.

The syntax of the Reclassify tool is

```
Reclassify(in_raster, reclass_field, remap, {missing_values})
```

Typing all the values of the remap table directly as a parameter would be complicated because this table can have many entries. Instead, the `remap` parameter is used so that the remap table can be created as a separate object. Two classes can be used for the `remap` parameter, depending on the nature of the reclassification:

*   `RemapValue`—a list of individual input values to be reclassified
*   `RemapRange`—a list identifying ranges of input values to be reclassified

The syntax of the `RemapValue` object is

```
RemapValue(remapTable)
```

A `remapTable` object is defined using a Python list of lists in which each list contains old and new values, similar to the remap table in the tool dialog box. The syntax of a remap table for use in a `RemapValue` object is

```
[[oldValue1, newValue1], [oldValue2, newValue2], ...]
```

The following code illustrates the use of a remap object to carry out a reclassification of a raster representing land use:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
myremap = RemapValue([["Brush/transitional", 2],
                      ["Water", 0], ["Barren land", 1],
                      ["Built up", 1], ["Agriculture", 3],
                      ["Forest", 5], ["Wetlands", 4]])
outreclass = Reclassify("landuse", "LANDUSE", myremap)
outreclass.save("lu_reclass")
```

You do not need to add an entry for NoData unless there is a need to assign NoData values in the input to a different value. When using the Reclassify tool dialog box, you have the option to save a remap table created in the tool dialog box to a text file or to load a previously created remap table as a text file into the tool dialog box. For a script, the remap tables must be created as a Python list in the script.

The `RemapRange` object works in a similar manner but uses ranges rather than individual values. The syntax of a remap table for use in a `RemapRange` object is

```
[[startValue, endValue, newValue], ...]
```

The following code illustrates the use of a remap object to carry out a reclassification of a raster of elevation:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
myremap = RemapRange([[1, 1000, 0], [1000, 2000, 1],
                      [2000, 3000, 2], [3000, 4000, 3]])
outreclass = Reclassify("elevation", "VALUE", myremap)
outreclass.save("elev_recl")
```

Notice that the end value of the first range (1–1000) is the same as the start value of the second range (1000–2000), and so on. This type of remap table is common when data is continuous, as in the case of a raster of elevation. In addition to the Reclassify tool, remap tables are also used in the Weighted Overlay tool.

The `arcpy.sa` module contains many other classes. They can be grouped into several categories based on logical functionality. Table 10.2 lists these categories.

Table 10.2 Categories of classes of the `arcpy.sa` module

| Category | Description |
| --- | --- |
| Fuzzy | Defines the membership functions for fuzzy logic analysis |
| Horizontal Factor | Identifies the horizontal factor for the Path Distance tools |
| Kriging Model | Defines the model for creating surfaces with kriging |
| Neighborhood | Defines the input neighborhood for a series of tools |
| Overlay | Creates input tables for the Weighted Overlay and Weighted Sum tools |
| Radius | Identifies a radius for the IDW and kriging tools |
| Remap | Defines remap tables used in the Reclassify and Weighted Overlay tools |
| Time | Identifies the time interval to use in solar radiation tools |
| Topo | Defines the input for the Topo To Raster tool |
| Transformation Function | Defines the type of transformation as input for the Rescale by Function tool |
| Vertical Factor | Identifies the vertical factor for the Path Distance tools |

The `arcpy.ia` module contains several classes, including Mensuration, to work with pixel blocks and raster collections: `PixelBlock`, `PixelBlockCollection`, and `RasterCollection`. These classes are primarily used to prepare raster data for use in other tools.

Among the more widely used classes of the `arcpy.sa` module, in addition to the remap classes already discussed, are the neighborhood classes, which define <dfn id="PythonScr-10.xhtml_neighborhood" class="calibre20">neighborhoods</dfn> of different shapes and sizes. Consider, for example, the Focal Statistics tool. This tool, as well as other tools in the Neighborhood toolbox, requires the definition of a specific neighborhood.

![Focal Statistics tool dialog box with settings for the neighborhood parameter.](OEBPS/image/ch10_fig005.jpg)

The neighborhood settings vary with the type of neighborhood. For example, for the default rectangular neighborhood, settings include height and width in cell or map units. However, for the wedge neighborhood, the parameters include start angle, end angle, and a radius in cell or map units.

![Settings for the wedge neighborhood type, including radius, start angle, end angle, and units type.](OEBPS/image/ch10_fig006.jpg)

Because of the variability of these parameters, neighborhood functions include a neighborhood object. For example, the syntax of the Focal Statistics tool is as follows:

```
FocalStatistics(in_raster, {neighborhood}, {statistics_type},
                {ignore_nodata}, {percentile_value}))
```

The six neighborhood objects each have their own unique set of parameters. They are as follows:

*   `NbrAnnulus`—defines an annulus, or ringlike, neighborhood, which is created by specifying an inner circle’s and outer circle’s radii in either map units or number of cells.
*   `NbrCircle`—defines a circular neighborhood, which is created by specifying the radius in either map units or number of cells.
*   `NbrIrregular`—defines an irregular neighborhood, which is created by a kernel file.
*   `NbrRectangle`—defines a rectangular neighborhood, which is created by specifying the height and width in either map units or number of cells.
*   `NbrWedge`—defines a wedge neighborhood, which is created by specifying a radius and two angles in either map units or number of cells.
*   `NbrWeight`—defines a weight neighborhood, which identifies the cell positions to be included within the neighborhood and the weights for multiplying the cell values of the input raster.

For example, the syntax of the `NbrRectangle` object is

```
NbrRectangle({width}, {height}, {units})
```

The following code defines a neighborhood object and uses it in the `FocalStatistics` function:

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
mynbr = NbrRectangle(5, 5, "CELL")
outraster = FocalStatistics("landuse", mynbr, "VARIETY")
outraster.save("lu_var")
```

In this example, the output is a raster of land cover variety based on a rectangular neighborhood of by 5 cells.

Many other categories of classes are specialized and used in only one or a small number of tools. For example, the topo classes include nine classes but are used in only the Topo to Raster tool.

## 10.10 Working with the Raster Cell Iterator

The `arcpy.sa` module includes another approach to working with raster data called the <dfn id="PythonScr-10.xhtml_rci" class="calibre20">Raster Cell Iterator (RCI)</dfn>. The Raster Cell Iterator, also referred to as the <dfn id="PythonScr-10.xhtml_raster_iterator" class="calibre20">raster iterator</dfn>, makes it possible to iterate through all the cells of one or more rasters. You can read and write individual cell values, and cells are referenced by their location in the raster using an indexing system consisting of row and column pairs. This approach to working with rasters is different from geoprocessing tools, in which you typically process the entire raster without explicitly inspecting individual cell values at each location.

Typical tasks performed with RCI include assigning values to specific cells, creating empty rasters, and handling NoData values. RCI is available as part of the `arcpy.sa` module of ArcPy. The ArcGIS Pro application has no direct equivalent, so the same functionality cannot be replicated with geoprocessing tools.

The functionality of RCI can be used in two ways: (1) using the implicit iterator that is defined on a raster object, and (2) using the explicit `RasterCellIterator` class. The key difference is that the implicit iterator works only for a single raster dataset, whereas the explicit iterator is designed to work with multiple raster datasets. In this section, only the implicit iterator is discussed. Details on the explicit iterator can be found in the documentation of the `RasterCellIterator` class in the ArcGIS Pro help pages.

Using RCI requires a raster object created using the `Raster` class. The following code creates a raster object called `vegras`:

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
```

An implicit iterator is defined on this raster object, which enumerates row and column index pairs. No additional code is necessary to start using the iterator because it is available when the raster object is created. By convention, rows are often referred to by the lowercase letter *i* and columns by the letter *j*. The location of any cell in a raster can be referred to by its index pair [i, j]. The cell value for a cell can be obtained by using this index pair—for example, vegras[i, j].

The following code iterates over all the cells in the raster object and prints the location of every cell and its value using this index notation:

```
for i, j in vegras:
    print(i, j, veg[i, j])
```

Consider a small raster with only five rows and five columns, with five different cell values, as shown in the figure.

![Raster with five different cell values (1, 2, 3, 4, and 5), shown as different colors.](OEBPS/image/ch10_fig007.jpg)

The top section of the printout from the preceding example script is as follows:

```
0 0 5
0 1 5
0 2 2
0 3 5
0 4 2
1 0 5
1 1 2
...
```

The complete printout consists of 25 lines, one for each individual cell. Printing out the cell values for an entire raster is not useful on its own, but it illustrates the use of the implicit raster iterator to inspect the values of all the cells and the use of index notation for the location of individual cells.

A common task using RCI is to assign values to specific raster cells and modify the raster dataset. When raster objects are created from an existing raster dataset, their `readOnly` property is set to `True`. To modify a raster dataset, this property must be set to `False`. Once the raster cells are assigned a new value, the raster dataset must be saved using the `save()` method. The complete script is as follows:

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    if vegras[i, j] == 4:
        vegras[i, j] = 2
vegras.save()
```

In this script, the raster iterator is used to iterate over all the cells, and if the cell value is equal to the value of 4, it is replaced with the value of 2\. The resulting raster is shown in the figure.

![Raster with four different cell values (1, 2, 3, and 5), shown as different colors, with cell values of 4 changed to 2.](OEBPS/image/ch10_fig008.jpg)

Another example of this fine-grained control is to change cell values based on specific locations. The following script changes the cell value for a single row of the raster dataset:

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    vegras[4, j] = 5
vegras.save()
```

In this script, all cell values in row 4 are replaced with the value of 5\. The resulting raster is shown in the figure.

![Raster with four different cell values (1, 2, 3, and 5), shown as different colors, with the lowest row changed to a value of 5.](OEBPS/image/ch10_fig009.jpg)

Another typical example of using the raster iterator is to work with NoData values. A cell value of NoData corresponds to the value `NaN` in Python. `NaN` stands for “not a number” and is used for missing values. You can work with the value `NaN` using the `math` module or the `NumPy` package. The following script changes a specific cell value to NoData by using `math.nan`, which is a floating-point `NaN` value.

```
import math
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    if vegras[i, j] == 3:
        vegras[i, j] = math.nan
vegras.save()
```

In this script, all cell values of 3 are replaced with the value of NoData. The resulting raster is shown in the figure.

![Raster with three different cell values (1, 2, and 5), shown as different colors, with cell values of 3 no longer visible.](OEBPS/image/ch10_fig010.jpg)

To query whether a cell value is NoData, you can use the `math.isnan()` function. This function determines whether a value is `NaN` and returns a Boolean.

Some of these results can also be accomplished using other approaches—for example, using geoprocessing tools such as Reclassification or map algebra expressions using a Con statement. But RCI provides additional fine-grained control not possible with these approaches, and the changes are made to the existing raster dataset instead of producing a new raster object. More advanced examples are included in the Raster Cell Iterator documentation.

## 10.11 Using Spatial Analyst functions

The `arcpy.sa` and `arcpy.ia` modules include many additional functions for working with raster data. Most of these functions are based on <dfn id="PythonScr-10.xhtml_raster_function" class="calibre20">raster functions</dfn> in ArcGIS Pro. Raster functions in ArcGIS Pro are operations that apply processing directly to the cells of raster datasets without writing a new raster to disk. This processing contrasts with geoprocessing tools, which typically write results to disk in the form of new raster datasets. When using a raster function, calculations are applied to the cells as the raster is displayed, so only cells that are visible on the screen are processed. The output of a raster function is a virtual raster layer.

In the ArcGIS Pro application, you access raster functions from the Imagery tab by clicking Raster Functions, which brings up the Raster Functions pane.

![Raster Functions pane showing selected raster functions under the Analysis category.](OEBPS/image/ch10_fig011.jpg)

Raster functions include many functions. Some functions are equivalent to geoprocessing tools (e.g., Weighted Overlay), whereas others are unique (e.g., Wind Chill). Each function has a dialog box, which looks like a geoprocessing tool dialog box.

![Wind Chill Properties dialog box with parameters, similar to a geoprocessing tool dialog box.](OEBPS/image/ch10_fig012.jpg)

The dialog boxes for raster functions and geoprocessing tools have several differences, but the key difference is that the output from a raster function is a new virtual raster layer instead of a new raster dataset saved to disk. That is why the raster function dialog box shows Create New Layer (instead of Run), and there is no output parameter.

Raster functions are stored as raster function templates (RFTs). You can create a workflow that includes a sequence of raster functions using the Function Editor. The Function Editor is a visual programming language, like ModelBuilder, but specifically designed for imagery and raster analysis workflows. These workflows can be saved as new RFTs. Raster functions are written in Python, but the code is not easily accessible from within ArcGIS Pro. You can locate some of the associated .py files in the ArcGIS Pro installation folder, typically located at C:\Program Files\ArcGIS\Pro\Resources\Raster\Functions\System. The script Windchill.py is shown in the figure as an example.

![Script window in IDLE showing the code of the Windchill.py script.](OEBPS/image/ch10_fig013.jpg)

You can also create your own custom raster functions, which are written in Python. Even though raster functions use Python, they do not use ArcPy. For example, the preceding Windchill.py script does not use `import arcpy`, but instead relies heavily on NumPy for raster data processing.

Even though raster functions do not use ArcPy, many raster functions are also functions of the `arcpy.sa` and `arcpy.ia` modules. These functions effectively duplicate functionality but make it possible to use selected raster functions from within ArcPy. Many of these functions do not require a Spatial Analyst or Image Analyst license, but they are part of the `arcpy.sa` and `arcpy.ia` modules.

Consider the `WindChill()` function of `arcpy.sa`. The syntax of this function is as follows:

```
WindChill(temperature_raster, wind_speed_raster, {temperature_units}, 
          {wind_speed_units}, {wind_chill_units})
```

This function uses input rasters for temperature and windspeed to compute a wind chill factor using a well-known formula. The default value for temperature units is Fahrenheit and for windspeed units is miles per hour (mph). The following example script creates a new windchill raster using default units, as follows:

```
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
t = "temperature.tif"
ws = "windspeed.tif"
chill = WindChill(t, ws)
chill.save("windchill.tif")
```

Because the output from the `WindChill()` function is a temporary raster object, the `save()` method is used to make it permanent.

It is important to recognize that the `WindChill()` function is a function of the `arcpy.sa` module, so it can be used in a script that employs other ArcPy functionality. The functionality is identical to the raster function called Wind Chill in the Raster Function pane in ArcGIS Pro. However, you are not importing this functionality because raster functions in ArcGIS Pro cannot be called using ArcPy unlike geoprocessing tools. In addition, the script WindChill.py is also not used directly. You can consult this script if you are interested in seeing exactly how the calculations are carried out, but the actual code to perform the calculations is available when importing the `arcpy.sa` module. The underlying code is duplicated to further enhance the functionality of ArcPy.

The functionality of several dozen raster functions is available as functions of the `arcpy.sa` and `arcpy.ia` modules. These functions are organized in several categories, including Analysis, Appearance, Band Indices, Classification, Conversion, Correction, Data Management, Distance, Hydrology, Math, Reclass, Statistical, and Surface. Some of these functions require a license for Spatial Analyst or Image Analyst, but many do not. Although there is some overlap with geoprocessing tools, many of the functions provide unique analysis and processing capabilities.

## 10.12 Working with NumPy arrays

Two more functions should be mentioned: `NumPyArrayToRaster()` and `RasterToNumPyArray()`. These are regular ArcPy functions, not functions of the `arcpy.sa` or `arcpy.ia` modules. These two functions allow for conversions between rasters and NumPy arrays.

A <dfn id="PythonScr-10.xhtml_NumPy_array" class="calibre20">NumPy array</dfn> is designed to work with very large datasets. NumPy is a Python package used for scientific computing with Python. NumPy is short for “numerical Python,” and is typically pronounced as NUM-pie, but sometimes as NUM-pee. Among other things, NumPy provides a powerful n-dimensional array object. This type of object makes it possible to move data between databases. For example, the SciPy package contains numerous algorithms that may be useful for an application, such as Fourier transforms, maximum entropy models, and multidimensional image processing, to name a few. Rather than trying to build a tool or model in ArcGIS Pro that carries out these specialized functions, you could write a script that converts a raster to a NumPy array, and then calls specialized functions from the SciPy package. A generic script would be as follows:

```
import arcpy
import scipy
from arcpy.sa import *
inRaster = arcpy.Raster("C:/Raster/myraster")
my_array = RasterToNumPyArray(inRaster)
outarray = scipy.<module>.<function>(my_array)
outraster = NumPyArrayToRaster(outarray)
outraster.save("C:/Raster/result")
```

This is a simplified example and references a generic SciPy function, yet it illustrates how NumPy array functions can be used to export data for processing with another package and to import the result back into an ArcGIS Pro–compatible format—all within the same Python script.

In addition to supporting specialized functions, NumPy arrays are also used for simpler tasks to improve performance. NumPy arrays are read into memory, which makes processing them very fast. For example, the following script determines basic descriptive statistics of a raster after converting the raster to a NumPy array:

```
import arcpy
import numpy
raster = "C:/Raster/elevation"
array = arcpy.RasterToNumPyArray(raster)
print(array.min())
print(array.max())
print(array.mean())
print(array.std())
```

The same basic statistics can also be obtained directly as properties of the raster object, as follows:

```
import arcpy
dem = arcpy.Raster("C:/Raster/elevation")
print(dem.minimum)
print(dem.maximum)
print(dem.mean)
print(dem.standardDeviation)
```

Although both solutions produce the same statistics, working with NumPy arrays typically is faster. In addition, NumPy includes many other functions that have no direct equivalent in ArcPy—for example, median and variance.

In some cases, you can read raster and other datasets directly into NumPy, without relying on the ArcGIS conversion functions. Consider the example of an elevation dataset in ASCII format. This text file follows a specific type of formatting. <dfn id="PythonScr-10.xhtml_ASCII" class="calibre20">ASCII</dfn> is a commonly used format to transfer data between applications and platforms. This type of file can be converted to a raster dataset using the ASCII to Raster tool in ArcGIS Pro, but it can also be read directly to a NumPy array using the `numpy.loadtext()` function. When opened in a text editor, a typical ASCII file representing raster data looks like the following figure.

![ASCII file opened as text in Notepad.](OEBPS/image/ch10_fig014.jpg)

The first six rows represent the <dfn id="PythonScr-10.xhtml_header" class="calibre20">header</dfn> information, which includes the number of columns and rows, the x,y coordinates of the lower-left corner of the lower-left cell, the cell size, and the NoData value. When reading the ASCII file, these first six lines should not be part of the actual elevation values. You can use the `skiprows` argument of the `numpy.loadtxt()` function to skip the first six rows as follows:

```
import numpy
infile = "C:/Project/dem.asc"
array = numpy.loadtxt(infile, skiprows=6)
print array.min()
print array.max()
print array.mean()
print array.std()
```

Being able to work with raster datasets using NumPy and SciPy gives access to many additional analyses.

## Points to remember

*   ArcPy includes the `arcpy.sa` (Spatial Analyst) and `arcpy.ia` (Image Analyst) modules, which provide access to many geoprocessing tools to work with imagery and raster data.
*   The `Raster` class of ArcPy is used to reference a raster dataset. Raster objects are important when working with raster datasets in Python scripting because they are widely used as the inputs and outputs of geoprocessing tools and map algebra statements.
*   ArcPy includes several functions to work with raster data. The `Describe()` and `da.Describe()` functions describe raster datasets and raster bands. The `ListRasters()` function lists rasters in a workspace.
*   The `arcpy.sa` and `arcpy.ia` modules integrate raster analysis and map algebra into the Python environment. In addition to providing access to all the tools in the Spatial Analyst and Image Analyst toolboxes, the modules contain several map algebra operators, which make scripting with rasters more efficient.
*   The `arcpy.sa` and `arcpy.ia` modules also contain several classes, which are used primarily for defining specific parameters unique to raster tools.
*   The Raster Cell Iterator makes it possible to iterate through all the cells of one or more rasters. Cells are referenced by their location in the raster using an indexing system consisting of row and column pairs. You can read and write raster cell values, which provide a detailed level of control not found in geoprocessing tools.
*   Raster functions in ArcGIS Pro are operations that apply processing directly to the cells of raster datasets without writing a new raster to disk. Many raster functions are also available as functions of `arcpy.sa` and `arcpy.ia`, which provide additional functionality for the processing and analyses of raster data. This functionality includes several specialized functions not available as geoprocessing tools.
*   Conversion functions are available to export a raster to a NumPy array, which makes it possible to use analysis functions from other Python packages.

## Key terms

*   <dfn class="calibre20">[ASCII](#PythonScr-10.xhtml_ASCII)</dfn>
*   <dfn class="calibre20">[cell](#PythonScr-10.xhtml_cell)</dfn>
*   <dfn class="calibre20">[compression](#PythonScr-10.xhtml_compression)</dfn>
*   <dfn class="calibre20">[continuous raster](#PythonScr-10.xhtml_continuous_raster)</dfn>
*   <dfn class="calibre20">[discrete raster](#PythonScr-10.xhtml_discrete_raster)</dfn>
*   <dfn class="calibre20">[header](#PythonScr-10.xhtml_header)</dfn>
*   <dfn class="calibre20">[imagery](#PythonScr-10.xhtml_imagery)</dfn>
*   <dfn class="calibre20">[map algebra](#PythonScr-10.xhtml_map_algebra)</dfn>
*   <dfn class="calibre20">[map algebra operator](#PythonScr-10.xhtml_map_algebra_operator)</dfn>
*   <dfn class="calibre20">[mosaic dataset](#PythonScr-10.xhtml_mosaic_dataset)</dfn>
*   <dfn class="calibre20">[multiband raster](#PythonScr-10.xhtml_multiband_raster)</dfn>
*   <dfn class="calibre20">[neighborhood](#PythonScr-10.xhtml_neighborhood)</dfn>
*   <dfn class="calibre20">[NumPy array](#PythonScr-10.xhtml_NumPy_array)</dfn>
*   <dfn class="calibre20">[pixel](#PythonScr-10.xhtml_pixel)</dfn>
*   <dfn class="calibre20">[raster](#PythonScr-10.xhtml_raster)</dfn>
*   <dfn class="calibre20">[raster band](#PythonScr-10.xhtml_raster_band)</dfn>
*   <dfn class="calibre20">[Raster Cell Iterator (IRC)](#PythonScr-10.xhtml_rci)</dfn>
*   <dfn class="calibre20">[raster dataset](#PythonScr-10.xhtml_raster_dataset)</dfn>
*   <dfn class="calibre20">[raster function](#PythonScr-10.xhtml_raster_function)</dfn>
*   <dfn class="calibre20">[raster iterator](#PythonScr-10.xhtml_raster_iterator)</dfn>
*   <dfn class="calibre20">[raster object](#PythonScr-10.xhtml_raster_object)</dfn>
*   <dfn class="calibre20">[remap table](#PythonScr-10.xhtml_remap_table)</dfn>
*   <dfn class="calibre20">[single-band raster](#PythonScr-10.xhtml_single-band_raster)</dfn>
*   <dfn class="calibre20">[spatial resolution](#PythonScr-10.xhtml_spatial_resolution)</dfn>

## Review questions

*   What is a `raster` object, and why do geoprocessing operations and map algebra expressions using rasters often result in temporary outputs?
*   Which functions for working with rasters are part of the `arcpy.sa` and `arcpy.ia` modules, and which functions are regular ArcPy functions?
*   What are the differences between raster datasets and raster bands, and how do these differences impact the way their properties are accessed using Python?
*   What are some of the advantages of using map algebra statements in a Python script instead of equivalent geoprocessing tools to carry out the same task?
*   Give some examples of the use of map algebra using Python to work with rasters.
*   Describe the steps to carry out reclassification of raster datasets using Python.
*   Explain how the Raster Cell Iterator is used to modify a raster dataset and what functionality this provides that is not available through geoprocessing tools.
*   What are the differences between raster functions in ArcGIS Pro and their equivalent functions in `arcpy.sa` or `arcpy.ia`?

# Chapter 11 Map scripting

## 11.1 Introduction

This chapter describes the ArcPy mapping module, also referred to as `arcpy.mp`. This module’s primary purpose is to manipulate the contents of existing projects (.aprx) and layer files (.lyrx). This includes working with maps, layers, and tables; applying symbology; and managing layouts.

The mapping module contains many functions and classes. A good familiarity with mapping-related tasks in ArcGIS Pro is required to take advantage of the mapping module using Python because many of the functions and classes replicate the typical workflows in the ArcGIS Pro application.

## 11.2 Working with the ArcPy mapping module

The ArcPy mapping module automates ArcGIS Pro workflows to speed up repetitive tasks. Some typical examples of uses for the ArcPy mapping module include the following:

*   Finding a layer with a specific data source and replacing it with another data source
*   Modifying the display properties of a specific layer in multiple maps
*   Generating reports that describe the contents of projects, including maps, layers, tables, and layouts
*   Searching for and replacing a text string in multiple layouts in a project

The highly visual ArcGIS Pro environment is the recommended application for creating new projects, as well as creating maps, layers, and layouts within a project. Once they are created, however, the ArcPy mapping module can automate certain mapping tasks, especially repetitive tasks across many elements. The ArcPy mapping module allows you to automate many of the tasks you would normally carry out using ArcGIS Pro.

Working with the ArcPy mapping module follows the workflow used within an ArcGIS Pro session. For example, a typical workflow consists of opening a project, modifying properties of a map, adding a layer, modifying the properties of that layer, changing several elements of a layout, and then exporting that layout to a PDF file. Scripts that employ the functions and classes of the ArcPy mapping module automate these steps.

## 11.3 Referencing projects

A <dfn id="PythonScr-11.xhtml_project" class="calibre20">project</dfn> in ArcGIS Pro is stored as an .aprx file on disk—for example, C:\Mapping\Study.aprx. The ArcPy mapping module allows you to reference and manipulate .aprx files, in addition to layer files (.lyrx), which contain properties for individual layers.

You can start working with a project using the ArcPy mapping module in two ways: (1) reference an existing .aprx file stored on disk, or (2) use the project from the current ArcGIS Pro session. The `arcpy.mp.ArcGISProject()` function accomplishes both. The syntax of this function is

```
arcpy.mp.ArcGISProject(aprx_path)
```

The `aprx_path` parameter is a string representing the full path to an .aprx file on disk. The following code references an ArcGIS Pro project:

```
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Study.aprx")
```

This approach is versatile because it works both within the ArcGIS Pro application as well as in a stand-alone script. As a result, this syntax is the most widely used and recommended method.

To use the current project in ArcGIS Pro, the keyword CURRENT (in all uppercase letters) is used:

```
aprx = arcpy.mp.ArcGISProject("CURRENT")
```

To use the CURRENT keyword, ArcGIS Pro must be running, and this method can be used only from within the ArcGIS Pro application. This includes running code in the Python window in ArcGIS Pro or running script tools. The CURRENT keyword does not work for stand-alone scripts because the ArcGIS Pro application is not recognized at runtime.

When an existing .aprx file is used, the script can be run independently of ArcGIS Pro. The use of a system path to open an ArcGIS Pro project is recommended because it makes your code more versatile and gives more control over how the script is run. Still, using the CURRENT keyword can be useful to quickly test code in the Python window. Whenever you see the CURRENT keyword used in an example script, you can typically replace it with the full path to an .aprx file.

The `ArcGISProject()` function returns an `ArcGISProject` object. In other words, `ArcGISProject` is both a function and a class of the `arcpy.mp` module. The `ArcGISProject` class provides access to many different properties and methods of projects. The class also provides access to the other objects within a project. For example, to obtain maps, layers, or layouts, you must first reference an `ArcGISProject` object. As a result, the `ArcGISProject` object typically is the first object reference created in a mapping script.

Once the `ArcGISProject` object is created, properties of the project can be read and modified. Before looking at how these changes are made, first consider how they are saved. If you are working with a project in ArcGIS Pro and make a change, such as adding a layer, you can save the .aprx file in two ways: by clicking Save or Save As. When Save is used, the changes are saved to the same .aprx file; when Save As is used, the changes are saved to a new .aprx file that you specify. In a scripting environment, the `ArcGISProject` object uses the `save()` and `saveACopy()` methods. The `saveACopy()` method accomplishes the same thing as the Save As option in the ArcGIS Pro application.

When an `ArcGISProject` object is referenced in a script, the .aprx file is locked. This lock prevents other applications from making changes to the file. It is therefore good practice to remove the reference to a project when it is no longer needed in a script by using the Python `del` statement. This statement does not delete the actual .aprx file, only the reference to the object in memory. A mapping script therefore often has a structure that looks like the following:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Study.aprx")
<code that modifies project properties>
aprx.save()
del aprx
```

When a script is finished running, Python automatically removes references to objects, so the `del` statement is not required but still reduces the likelihood of unwanted locks.

To reference an .aprx file on disk, you must provide the full path—e.g., C:\Mapping\Study.aprx. Contrary to working with datasets and other files, setting a workspace is not enough for .aprx files. Consider the following code:

```
import arcpy
arcpy.env.workspace = "C:/Mapping"
aprx = arcpy.mp.ArcGISProject("Study.aprx")
```

Setting the workspace has no effect and produces an error unless the script resides in the same folder as the .aprx file. In other words, a reference such as `arcpy.mp.ArcGISProject``("Study.aprx")` works only if the script and the .aprx file are in the same folder. Otherwise, you must provide the full path. Many scripts, however, use a workspace for other reasons. If the .aprx file resides in that same workspace, you can use the following code to reference the full path:

```
import arcpy
import os
ws = "C:/Mapping"
arcpy.env.workspace = ws
aprxpath = os.path.join(ws, "Study.aprx")
aprx = arcpy.mp.ArcGISProject(aprxpath)
```

## 11.4 Accessing project properties and methods

The properties of an `ArcGISProject` object include basic descriptive properties such as `activeMap` (the map associated with the focused view), `dateSaved` (the last date the project was saved), `documentVersion` (the version of the document when it was last saved), and `filePath` (the full project path and file name). These properties are all read-only. Several other properties are read and write, including `defaultGeodatabase` (the project’s default geodatabase location), `defaultToolbox` (the project’s default toolbox), and `homeFolder` (the project’s home folder location).

For example, the following code prints some of the read-only properties:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
print(aprx.documentVersion)
print(aprx.filePath)
del aprx
```

The `del` statement ensures that the project lock is removed.

The printout from the script is as follows:

```
3.2.0
C:/Mapping/Demo.aprx
```

To change one of the read-and-write properties, the property must be assigned a new value, and the project must be saved, as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
aprx.defaultGeodatabase = "C:/Mapping/Data.gdb"
aprx.save()
del aprx
```

Although the third line of code looks like a simple assignment statement, the code validates the geodatabase’s full path and file name. If the geodatabase does not exist, the assignment statement results in an error.

As you review these examples, remember that they can be used to automate more complex tasks, such as making changes to multiple projects rather than one.

In addition to properties, the `ArcGISProject` object provides several methods, including the `save()` and `saveACopy()` methods already mentioned, as well as methods to work with the contents of projects. These methods are reviewed here in some detail.

The `importDocument()` method makes it possible to import <dfn id="PythonScr-11.xhtml_map_document" class="calibre20">map documents</dfn> (.mxd files), globe documents (.3dd files), and scene documents (.sxd) into a project. ArcGIS Desktop 10.*x* used separate applications to work with these documents—i.e., ArcMap, ArcGlobe, and ArcScene, respectively. The functionality of these applications is integrated into ArcGIS Pro. You can also import the contents of map files (.mapx), layout files (.pagx), and report files (.rptx). The syntax of this method is as follows:

```
ArcGISProject.importDocument(document_path, {include_layout}, 
                             {reuse_existing_maps})
```

The `document_path` variable consists of a string that represents the full path and name of the document. You can import only one document at a time, so to import multiple documents, you must repeat the method. A map document always includes a layout, whereas globe documents and scene documents do not. The optional `include_layout` parameter is a Boolean to indicate whether you want to import the layout. The default is `True`. If this parameter is set to `False`, only the data frames of the map document are imported as maps, not the layout. The optional `reuse_existing_maps` parameter is a Boolean to avoid duplicating maps when importing a layout file (.pagx). The following example illustrates how to import a map document:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
aprx.importDocument("C:/Mapping/Austin.mxd")
aprx.saveACopy("C:/Mapping/Demo_copy.aprx")
del aprx
```

Map documents consist of one or more <dfn id="PythonScr-11.xhtml_data_frame" class="calibre20">data frames</dfn> and one <dfn id="PythonScr-11.xhtml_layout" class="calibre20">layout</dfn>. The original data frames and layout are converted to ArcGIS Pro map and layout formats. Importing a map document using this method in Python is similar to doing the same task in ArcGIS Pro. In the Catalog pane in ArcGIS Pro, browse to an .mxd file, right-click, and click Import and Open. The `arcpy.mp` module attempts to replicate some of these mapping workflows in ArcGIS Pro, but there are differences. In this case, the `importDocument()` method gives you the option to exclude the layout (which is not possible using Import and Open in ArcGIS Pro), whereas using Import and Open in ArcGIS Pro opens one of the maps or the layout in a view (which `importDocument()` does not).

When importing map documents, it is important to recognize what you are importing exactly. Every data frame in the .mxd file becomes a map in the .aprx file. This map includes all the layers and their symbology. The only layout in the .mxd file becomes a layout in the .aprx file. This layout includes all the layout elements, including the scale bar, legend, and so on. You are not importing any of the data files. Layers continue to reference the same data sources, and none of the data files are copied.

The `ArcGISProject` class includes several methods to handle broken data sources: `listBrokenDataSources()`, `updateConnectionProperties()`, and `updateFolderConnections()`. Several other methods of the `ArcGISProject` class are used to list the contents of a project. These methods include the following:

*   `listColorRamps()`—returns a list of `ColorRamp` objects
*   `listLayouts()`—returns a list of `Layout` objects
*   `listMaps()`—returns a list of `Map` objects
*   `listReports()`—returns a list of `Report` objects

These methods return a list of objects, and therefore work like a list function in ArcPy. They are not functions of `arcpy.mp`, however, but methods of the `ArcGISProject` object. The methods return a list of objects, and each type of object corresponds to a class of the `arcpy.mp` module. The following sections cover how to use these methods and the resulting objects.

Managing the contents of a project is also supported by the `copyItem()` and `deleteItem()` methods. The `copyItem()` method is used to copy an existing layout, map, or report. This method is particularly useful for layouts and reports because no functionality exists to create these project item types. A copy of the layout, map, or report is created inside the project with a new name. The `deleteItem()` method is used to permanently delete a project item such as a layout, map, or report.

Creating a map inside a project is accomplished using the `createMap()` method. This is similar to inserting a new map using the ArcGIS Pro interface. The syntax of this method is

```
createMap({name}, {map_type})
```

You can provide an optional name for the new map, but if no name is provided, the default name for maps is used—for example, Map, Map1, and so on. The `map_type` parameter is used to specify the type of map. Options include GLOBE, MAP (default), and SCENE. A basemap is added automatically. The method returns a new `Map` object.

The `closeViews()` method makes it possible to close all views in a project of a given type. The types of views that can be closed include layouts, maps, and reports. This method works on a project that is currently open in ArcGIS Pro and has no effect if run outside the application.

One of the limitations of the `arcpy.mp` module is that it cannot be used to author a new project from scratch, and you can work only with existing projects. Similarly, you cannot create new layouts, layout elements, or reports. The exception is that both the `GraphicElement` and `TextElement` objects have a `clone()` method to create a copy of these elements on a layout.

If you need to start a new project from scratch in your scripts, a workaround is to author a basic <dfn id="PythonScr-11.xhtml_template" class="calibre20">template</dfn> project in ArcGIS Pro. This project would contain only the minimal elements—i.e., at least one map and one layout, and you can then manipulate the contents using `arcpy.mp`.

## 11.5 Working with maps

A <dfn id="PythonScr-11.xhtml_map" class="calibre20">map</dfn> in ArcGIS Pro represents a collection of symbolized geographic data layers and tabular data. A project contains one or more maps, and each map typically contains one or more layers and can contain one or more tables. Maps, layers, and tables are perfect objects for use in lists, which can help automate tasks.

To visualize the contents of a map in ArcGIS Pro, open a <dfn id="PythonScr-11.xhtml_map_view" class="calibre20">map view</dfn> or add a map frame to a layout. The same map can be displayed in multiple map views or map frames. Changing the layers of a map also changes all map views and map frames that reference that map.

Maps are accessed using the `listMaps()` method of the `ArcGISProject` class. This method returns a list of `Map` objects in a project. The syntax is

```
ArcGISProject.listMaps({wild_card})
```

Once you have a list of maps in a project, you can examine them or modify their properties. Running the following code prints a list of all the maps in a project:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
maps = aprx.listMaps()
for m in maps:
    print(m.name)
del aprx
```

A note about variable naming is in order. The preceding example code uses the variable name “maps” for the list of maps, but this list could be called anything else, such as mymaps or maplist. When iterating over the list of maps in the example script, the variable name *m* is used. Intuitively, map would be a good variable name instead. However, `map()` is one of Python’s built-in functions. It applies a function to all the elements of an iterable, and it returns a map object. This function, and the object it returns, are completely different from the maps in ArcGIS Pro. Using the variable map in your code would conflict with being able to use the `map()` function, and in general, it is poor coding practice to use built-in functions and keywords as variable names. Therefore, no matter how intuitive the variable name map seems, it should not be used in your scripts. The examples in the chapter mostly use the variable name *m* instead, but good alternatives are mymap, map1, newmap, and so on. Another alternative is to use mp, but this name can lead to confusion because that is the name of the mapping module itself and therefore should be avoided.

In ArcGIS Pro, it is possible to have multiple maps that use the same name. Identical names become confusing when trying to reference maps in Python, and therefore it is important to uniquely name each map so they can be referenced using the `name` property.

If you want to work with just one of the maps, you can use its index number, as follows:

```
m = aprx.listMaps()[2]
```

The order of a list of maps is the same as the order used in ArcGIS Pro, which is alphabetical. You can also use the optional `wild_card` property of the `ArcGISProject.listMaps()` method to filter the resulting list based on the map name. Keep in mind, however, that `ArcGISProject.listMaps()` always returns a list of `Map` objects, even if the list contains only a single map. Therefore, even when you filter the list to obtain a single map, you must still use an index to obtain the map from the list. For example, the following code obtains a single `Map` object named Parks:

```
m_parks = aprx.listMaps("Parks")[0]
```

The index zero [0] obtains the first (and only) map from the list.

The wildcard is not case sensitive, and you can use a combination of asterisks and characters to limit the results. For example, “parks” is the same as “Parks,” whereas “Park*” would limit the result to maps starting with the characters “Park,” including “Park,” “Parks,” “Park Management,” and so on.

An alternative way to access maps is to use a `MapFrame` object. A <dfn id="PythonScr-11.xhtml_map_frame" class="calibre20">map frame</dfn> is an element in a layout to display the contents of a map. You can list all the map frames in a layout, and then access the map associated with a map frame through the properties of the `MapFrame` object. Therefore, the two approaches to obtain `Map` objects are the `ArcGISProject.listMaps()` method and the `MapFrame.map` property. The former returns a list of maps, whereas the latter returns a single map. Sections 11.11 and 11.12 provide more information on using layouts and map frames. You can use `arcpy.mp` to work with maps and map frames in a project, but you cannot access map views. The `arcpy.mp` module includes a `MapView` class, but it prints or accesses a web map that doesn’t contain page layout elements and is independent of any map views saved to a project.

A `Map` object has several properties. You have already seen the `name` property, which is read-and-write. Other important properties include `mapType`, `mapUnits`, and `referenceScale`. The `mapType` property is read-only and returns a string value of MAP for 2D maps and SCENE for 3D maps. The map type is important because the type impacts how to use cameras for the map. Cameras control display properties such as <dfn id="PythonScr-11.xhtml_scale" class="calibre20">scale</dfn> and <dfn id="PythonScr-11.xhtml_extent" class="calibre20">extent</dfn> for 2D maps and the viewing position for 3D maps. The `mapUnits` property is read-only and returns a string with the map units set for the map. The `referenceScale` property is read-and-write and gives access to the reference scale of the map. The following code reads these properties:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
print(m.mapType)
print(m.mapUnits)
print(m.referenceScale)
del aprx
```

A typical result is as follows:

```
MAP
Foot_US
100000.0
```

A `Map` object also has several methods to manage its contents. Most of these methods fall into two broad categories: (1) methods to add, remove, or rearrange layers and tables and (2) methods to list the existing layers and tables. The most relevant methods to manipulate the layers in a map are as follows:

*   `addBasemap()`—add or replace a basemap layer within a map
*   `addDataFromPath()`—add a layer to a map by providing a local path or URL
*   `addLayer()`—add a layer to a map using basic placement options
*   `addTable()`—add a table to a map
*   `insertLayer()`—add a layer to a map by specifying a specific location
*   `moveLayer()`—move a layer or group layer to a specific location in the layer stack
*   `removeLayer()`—remove a layer from a map
*   `removeTable()`—remove a table from a map

The next section on working with layers revisits in more detail the most important of these methods. The two methods to list the contents of a map are `Map.listLayers()` (returns a list of `Layer` objects) and `Map.listTables()` (returns a list of `Table` objects).

The various methods often work together. For example, you might use `Map.listLayers()` to obtain a specific layer in a map, and then use `Map.addLayer()` or `Map.insertLayer()` to add this `Layer` object to a different map in the same project.

You may have also noticed a pattern in how the `arcpy.mp` module works. You create an object (e.g., `ArcGISProject`), and then use a list method of the object (e.g., `ArcGISProject.listMaps()`) to obtain specific elements (e.g., `Map` objects). The method returns a list of objects, and you use another list method (e.g., `Map.listLayers()`) to obtain the next elements (e.g., `Layer` objects). This organization provides an object-oriented flow to your code. This flow is somewhat different from other aspects of ArcPy, which employ stand-alone list functions (e.g., `ListFeatureClasses()`) instead of methods.

## 11.6 Working with layers

A map in ArcGIS Pro typically contains one or more layers. A <dfn id="PythonScr-11.xhtml_layer" class="calibre20">layer</dfn> is a reference to a data source, such as a shapefile, geodatabase feature class, or raster, that defines how the data is symbolized on a map. Two classes in `arcpy.mp` work with layers: `Layer` and `LayerFile`. Both types of objects are used to manage layers, and many of their properties and methods are similar. Each reflects a slightly different approach to reference layers, which are illustrated throughout this section.

The layers in a map can be accessed using the `Map.listLayers()` method. The syntax is

```
Map.listLayers({wild_card})
```

No parameter is required. An optional `wild_card` parameter can be used to limit the result. The method returns a list of `Layer` objects, which have properties and methods. For example, the following code iterates over the maps in a project, and then prints the names of all the layers in each map:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
maps = aprx.listMaps()
for m in maps:
    print("Map: " + m.name)
    lyrs = m.listLayers()
    for lyr in lyrs:
        print(lyr.name)
del aprx
```

You can reference a specific layer by using an index number or the `wild_card` parameter, or both. For example, the following code returns a layer called city_parks inside a map called Parks and prints the data source for the layer:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
parklyr = m.listLayers("city_parks")[0]
print(parklyr.dataSource)
```

Because list methods return a Python list, an index zero [0] is needed to return the map object and list object instead of a list. The index numbers for the layers in a map are generated based on the order of the layers in the table of contents from top to bottom.

The resulting data source is

```
C:\Mapping\Data.gdb\city_parks
```

`Layer` objects have many properties, and you have already seen `name` and `dataSource`. However, the many types of layers in ArcGIS Pro represent different types of data. The `arcpy.mp` module uses a single `Layer` object to represent all types. The different layer types in ArcGIS Pro include 3D layer, basemap layer, feature layer, group layer, network analyst layer, network dataset layer, raster layer, and web layer. Instead of using a single layer type property, the type of layer is determined using an `is*` property—e.g., `is3DLayer`, `isBasemapLayer`, `isFeatureLayer`, and so on. These properties return a Boolean depending on whether a layer is that type. The lack of a single property to determine the layer type makes it cumbersome to determine the types of layer in a map because you must check each type using a series of `if` statements. Consider, for example, a map with several layers.

![Contents pane of a map called Parks with the following layers: historical_landmarks, city_parks, and World Topographic Map.](OEBPS/image/ch11_fig001.jpg)

The following code checks the layers for three types:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    if lyr.isBasemapLayer:
        print(lyr.name + " is a basemap layer")
    if lyr.isFeatureLayer:
        print(lyr.name + " is a feature layer")
    if lyr.isRasterLayer:
        print(lyr.name + " is a raster layer")
del aprx
```

The result prints as follows:

```
historical_landmarks is a feature layer
city_parks is a feature layer
World Topographic Map is a basemap layer
```

The script considers only some of the most common types of layers. The layer type is important because not all layers support all properties. For example, the `definitionQuery` property (a layer’s definition query) applies to feature layers but not raster layers. It is therefore common to check the layer type of a layer before using certain properties.

Several specialized layer types have no `is*` property, including annotation, dimension features, terrain datasets, topology datasets, and several others. Because you cannot determine the type of these layers, you may need to check whether a specific layer supports a property before trying to get or set its value.

An alternative to determining the layer type is to use the `supports()` method on a `Layer` object to test whether a layer supports a particular property before trying to apply a property to that layer. This test is easier than first determining the layer type and then determining whether a property applies to that type or not. The syntax for the `supports()` method is

```
Layer.supports(layer_property)
```

The `supports()` method returns a Boolean to indicate whether a layer supports that property or not. You can test only one property at a time. Not all properties must be tested using `supports()`. Boolean properties, for example, return a value of `False` if that layer property is not supported for that layer type so you can check the property directly without first using `supports()`.

The following example code determines whether the layers in a map support a definition query:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    dq = str(lyr.supports("DEFINITIONQUERY"))
    print(lyr.name + " supports definition query: " + dq)
del aprx
```

The result prints as follows:

```
historical_landmarks supports definition query: True
city_parks supports definition query: True
World Topographic Map supports definition query: False
```

The use of the `supports()` method greatly reduces the need for error trapping because you can determine in advance whether a particular property applies to a specific layer.

Several other properties of `Layer` objects are of interest, especially those related to display and symbology:

*   `brightness`—an integer value between −100 and 100
*   `contrast`—an integer value between −100 and 100
*   `showLabels`—a Boolean to draw labels or not
*   `symbology`—provides access to a layer’s symbology and returns a `Symbology` object
*   `transparency`—an integer value between 0 and 100
*   `visible`—a Boolean to draw the layer or not

All these properties are read-and-write. The properties that are integers are typical properties to check using the `supports()` method. The following example code tests whether a layer supports transparency, and if it does, the transparency property is set to 50%:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = m.listLayers("city_parks")[0]
if lyr.supports("TRANSPARENCY"):
    lyr.transparency = 50
aprx.save()
del aprx
```

`Layer` objects have several other methods in addition to `supports()`. These methods include the `saveACopy()` method to save a layer to a layer file (.lyrx) on disk. Saving a copy of the layer makes it possible to use a layer in a different project.

As mentioned at the start of this section, another class can work with layers: `LayerFile`. The `arcpy.mp.LayerFile()` function references a layer file (.lyr or .lyrx) on disk. This approach is similar to how project files (.aprx) are referenced. The syntax of the `LayerFile()` function is

```
arcpy.mp.LayerFile(lyr_file_path)
```

The parameter of the `LayerFile()` function is the full path and file name of an existing .lyr or .lyrx file. For example:

```
lyrx = arcpy.mp.LayerFile("C:/Mapping/examplelyr.lyrx")
```

The `LayerFile()` function returns a `LayerFile` object, which means that `LayerFile` is both a function and a class of `arcpy.mp`. The `LayerFile` class includes properties and methods to provide access to individual layers contained in a layer file.

ArcGIS Pro can read both .lyr and .lyrx files. The .lyr format is a legacy format from ArcGIS Desktop 10.*x*. Notable differences exist between .lyr and .lyrx files, and they cannot be used interchangeably. As a result, in ArcGIS Pro, you can save only .lyrx files. Therefore, if you are making changes to a .lyr file, you must save the changes using the `LayerFile.saveACopy()` method. On the other hand, it is relatively easy to use the legacy .`lyr` files in ArcGIS Pro to add a layer or assign symbology to existing layers, and the layers and their symbology can be saved as part of the project without having to save them as .lyrx files.

Layer names can be confusing. The name of a layer is what is shown in the Contents pane in ArcGIS Pro. This name may or may not be the same as the name of the source dataset for the layer. By default, when a dataset is added to a map, the name of the layer is the same as the name of the source dataset, but the layer name can be changed. In any case, the name of a layer does not have a file extension. For example, the name of a feature class could be hospitals.shp, but as a layer in ArcGIS Pro, the name of the layer is hospitals by default.

Also remember that strings are case sensitive, so Hospitals is different from hospitals. To make your statements insensitive to case, you can use basic string operators. For example:

```
if lyr.name.lower() == "hospitals":
```

Several other layer properties involve names. The `dataSource` property returns the complete path of the layer source, which includes the full workspace path and the name of the dataset. For example, for a layer that appears as Hospitals in the Contents pane, the `name` property would be Hospitals, and the `dataSource` property could be something such as C:\Data\hospitals.shp. The `dataSource` property is read-only, whereas the `name` property is read-and-write. Finally, the `longName` property is useful for describing group layers because it includes the group layer folder structure.

## 11.7 Adding, removing, inserting, and moving layers

One of the typical tasks carried out with the `arcpy.mp` module is to manipulate the layers in one or more maps. This manipulation includes adding, removing, inserting, and moving layers. The `Map` object has methods for each of these tasks. Each of these methods works with one layer at a time. To manipulate more than one layer, you need some form of iteration to repeat the steps.

Basemaps can be added to a map in ArcGIS Pro from ArcGIS Online. To add a basemap, click on the Map tab, click Basemap, and choose a type of basemap. The `Map.addBasemap()` method replicates this functionality in ArcPy. The syntax of this function is

```
Map.addBasemap(basemap_name)
```

The only required parameter is the name of the basemap as it appears in the gallery of basemaps in ArcGIS Pro. If no basemap is present in the map, the new one will be added. If a basemap is already present, it will be replaced with the new one. You can use only one basemap at a time. Consider the following contents of a map with a topographic basemap, as shown again in the figure.

![Contents pane of a map called Parks with one basemap layer, World Topographic Map.](OEBPS/image/ch11_fig001.jpg)

The following code replaces the existing basemap with a different one:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
m.addBasemap("Imagery")
aprx.save()
del aprx
```

The result is that the topographic basemap is replaced by the imagery basemap.

![Contents pane of a map called Parks with the World Imagery basemap.](OEBPS/image/ch11_fig003.jpg)

Note that the `basemap_name` parameter is based on the display name in the basemap gallery (i.e., Imagery), and not the name of the layer after it is added to the map (i.e., World Imagery).

![Gallery of basemaps in ArcGIS Pro, including Imagery, Topographic, and others.](OEBPS/image/ch11_fig004.jpg)

You can remove a basemap using the `Map.removeLayer()` method.

In ArcGIS Pro, you can add data to a map by dragging a dataset from the Catalog pane or by clicking Add Data on the Map tab. This functionality is replicated in ArcPy using the `Map.addDataFromPath()` method. The syntax of this method is

```
Map.addDataFromPath(data_path)
```

The `data_path` parameter is a string that represents a local path or URL. The following code adds a feature class to an existing map:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
m.addDataFromPath("C:/Mapping/Data.gdb/sidewalks")
aprx.save()
del aprx
```

The feature class is added as a layer based on the standard rules for layer weight and geometry type, identical to how a layer is added from within the ArcGIS Pro application. In this example, the polygon feature layer is added below the existing point feature layer and above the existing polyline feature layer.

![Contents pane of a map called Parks with the sidewalks polyline feature layer added between historical_landmarks and city_parks.](OEBPS/image/ch11_fig005.jpg)

A layer can be removed using the `Map.removeLayer()` method. The syntax of this method is

```
Map.removeLayer(remove_layer)
```

The `remove_layer` parameter is a `Layer` object. This syntax means you can’t call a layer directly by its name or index, but you must create a `Layer` object first. As seen in previous examples, you can create a `Layer` object using the `Map.listLayers()` method with a combination of the layer name and index. The code to remove a specific layer is as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = m.listLayers("historical_landmarks")[0]
m.removeLayer(lyr)
aprx.save()
del aprx
```

This code removes the specific layer, as shown in the figure.

![Contents pane of a map called Parks with the historical_landmarks layer removed.](OEBPS/image/ch11_fig006.jpg)

If you know in advance the index number of the layer to be removed, the index number alone would suffice. When you use the layer name to create the `Layer` object, you must still use the index zero [0] because the `Map.listLayers()` method returns a list of `Layer` objects.

In addition to adding a new layer to a map by referencing data on disk, you can add a layer by referencing a `Layer` or `LayerFile` object. You can add a layer using the `Map.addLayer()` and `Map.insertLayer()` methods. These methods work in similar ways, but the latter provides more fine-grained control over layer placement. The syntax for the first of these two methods is

```
Map.addLayer(add_layer_or_layerfile, {add_position})
```

The first parameter is a reference to an existing `Layer` or `LayerFile` object, whereas the second optional parameter determines the placement of the layer. Placement options consist of AUTO_ARRANGE (default) based on layer weight rules and geometry, BOTTOM (at the bottom of the layer stack), and TOP (on top of the layer stack). The code example creates a `LayerFile` object by referencing a .lyrx file on disk and then adds this layer to the map, as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = arcpy.mp.LayerFile("C:/Mapping/hospitals.lyrx")
m.addLayer(lyr)
aprx.save()
del aprx
```

The layer is added to the top position based on the default AUTO_ARRANGE placement option.

![Contents pane of a map called Parks with the hospitals feature layer added at the top.](OEBPS/image/ch11_fig007.jpg)

This syntax looks like the `addDataFromPath()` method, but a .lyrx file includes not only a reference to the source data, but also custom symbology created by the author of the layer file. A .lyrx file can be created using the Save to Layer File geoprocessing tool. Creating layer files is commonly used for sharing symbology between projects and between users.

The `Map.addLayer()` method can also use a `Layer` object instead of a `LayerFile` object. A typical application of this approach is to reference a layer in one map and add it to another map in the same project. The following code references a layer called city_parks in the Parks map, and then adds this layer to a Facilities map:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m1 = aprx.listMaps("Parks")[0]
lyr = m1.listLayers("city_parks")[0]
m2 = aprx.listMaps("Facilities")[0]
m2.addLayer(lyr, "BOTTOM")
aprx.save()
del aprx
```

This approach can be extended to include multiple projects. For example, you can reference a layer in one project and add it to a different project, without having to create a layer file on disk.

The `Map.insertLayer()` method is a lot like the `Map.addLayer()` method. The syntax is as follows:

```
Map.insertLayer(reference_layer, insert_layer_or_layerfile, 
                {insert_position})
```

The first parameter is a `Layer` object representing an existing layer in a map to be used as a reference for placement purposes. The second parameter is a `Layer` or `LayerFile` object representing the layer to be added, also known as the “source layer.” The third parameter is a string to determine whether the layer will be added BEFORE or AFTER the reference layer in the layer stack. The following example code inserts the source layer at a specific position in the layer stack:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m1 = aprx.listMaps("Parks")[0]
lyr = m1.listLayers("city_parks")[0]
m2 = aprx.listMaps("Facilities")[0]
reflyr = m2.listLayers("parcels")[0]
m2.insertLayer(reflyr, lyr, "BEFORE")
aprx.save()
del aprx
```

Finally, the `Map.moveLayer()` method relies on the same concept of a reference layer to control placement in the stack. The syntax is

```
Map.moveLayer(reference_layer, move_layer, {insert_position})
```

This method takes an existing layer and moves it to a new location in the layer stack either BEFORE or AFTER the reference layer. This approach can be used to move a layer only within the same map.

## 11.8 Working with layer symbology

An important aspect of working with layers is their <dfn id="PythonScr-11.xhtml_symbology" class="calibre20">symbology</dfn>. When you work with `Layer` objects, their symbology is preserved. For example, when referencing a layer in one map and using the `Map.insertLayer()` method to add the layer to another map, the symbology is identical. In addition, you can modify some aspects of symbology through the properties of the `Layer` object, including brightness, contrast, and transparency. These properties are read-and-write. Many other aspects of symbology, however, require finer-grained control. Working with symbology is accomplished through the `Symbology` class, which can be accessed through the `symbology` property of a `Layer` object. In a typical workflow, you reference the `symbology` property of a layer, make changes to the `Symbology` object, and then apply these changes to the layer.

The `Symbology` class has two properties that define how a layer is symbolized: `colorizer` (for raster layers) and `renderer` (for feature layers). These properties return the <dfn id="PythonScr-11.xhtml_colorizer" class="calibre20">colorizer</dfn> or <dfn id="PythonScr-11.xhtml_renderer" class="calibre20">renderer</dfn> being used to symbolize the layer. You can also change the type of colorizer or renderer using the `updateColorizer()` (for raster layers) and `updateRenderer()` (for feature layers) methods.

Because the `Symbology` class is used for both raster and feature layers, you must check the layer type before making changes. The `colorizer` and `renderer` properties return a `Colorizer` and `Renderer` object, respectively. Raster layers and feature layers have several classes, and each of these classes has different properties based on the nature of the symbology. All the classes have a `type` property in common, which can be used to determine the type of colorizer and renderer.

Consider the following example map, with several layers, as shown in the figure.

![Layers for Plan map.](OEBPS/image/ch11_fig008.jpg)

<details id="32"><summary>Description</summary>

Contents pane for a map called Parks with several feature layers (facilities, trails, and parks) and two raster layers (landuse and elevation).</details> 

These layers were added to a new empty map using the default settings. The `Symbology` class can be used to determine the type of colorizer or renderer. One complicating factor is that not all raster layers or feature layers have a valid colorizer or renderer, respectively. So, in addition to checking the type of layer (raster or feature), you must also make sure that a layer supports a colorizer or renderer. You can perform this check using Python’s built-in `hasattr()` function, short for “has attribute.” This function checks whether an object has a named property, and the function returns a Boolean.

The following example code iterates over the layers in a map. For each layer, it creates a `Symbology` object using the `symbology` property of the `Layer` object. Then it performs two checks: (1) the type of layer and (2) whether the layer supports a colorizer or renderer.

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    sym = lyr.symbology
    if lyr.isFeatureLayer:
        if hasattr(sym, "renderer"):
            print(lyr.name + ": " + sym.renderer.type)
    if lyr.isRasterLayer:
        if hasattr(sym, "colorizer"):
            print(lyr.name + ": " + sym.colorizer.type)
```

The result for the five layers in the map prints as follows:

```
facilities: SimpleRenderer
trails: SimpleRenderer
parks: SimpleRenderer
landuse: RasterUniqueValueColorizer
elevation: RasterStretchColorizer
```

For the three feature layers, the default symbology is `SimpleRenderer`. For the landuse raster, the default symbology is `RasterUniqueValueColorizer`. For the elevation raster, the default symbology is `RasterStretchCalculator`.

Raster layers have three types of colorizer:

*   `RasterClassifyColorizer`—like the Classify symbology for rasters in ArcGIS Pro
*   `RasterUniqueValueColorizer`—like the Unique Values symbology for rasters in ArcGIS Pro
*   `RasterStretchColorizer`—like the Stretch Values symbology for rasters in ArcGIS Pro

Compared with the symbology options for rasters in ArcGIS Pro, several are missing, including Discrete, Shaded Relief, and Vector Field.

![Symbology options for raster layers in ArcGIS Pro: Stretch, Discrete, Shaded Relief, and Vector Field.](OEBPS/image/ch11_fig009.jpg)

Feature layers have five renderers:

*   `GraduatedColorsRenderer`—like the Graduated Colors symbology for features in ArcGIS Pro
*   `GraduatedSymbolsRenderer`—like the Graduated Symbols symbology for features in ArcGIS Pro
*   `SimpleRenderer`—like the Single Symbol symbology for features in ArcGIS Pro
*   `UnclassedColorsRenderer`—like the Unclassed Colors symbology for features in ArcGIS Pro
*   `UniqueValueRenderer`—like the Unique Values symbology for features in ArcGIS Pro

Compared with the symbology options for features in ArcGIS Pro, several are missing. They include Bivariate Colors, Charts, Dictionary, Dot Density, and Proportional Symbols.

![Symbology options for feature layers in ArcGIS Pro include Single Symbol, Unique Values, Graduated Colors, and Bivariate Colors.](OEBPS/image/ch11_fig010.jpg)

<details id="33"><summary>Description</summary>

Additional options include Unclassed Colors, Graduated Symbols, Proportional Symbols, Dot Density, Charts, and Dictionary.</details> 

The different types of symbology for raster and feature layers illustrate why the script must check the layer type and which symbology is supported.

Although the properties of the `Symbology` object are read-only, its methods can be used to change the type of colorizer or renderer. In addition, the properties of the `Symbology` object give access to the colorizer or renderer object, which in turn gives access to properties that can be changed. A few examples follow to illustrate how to make these changes for the different types of layers and symbology.

First, the symbology for a polyline feature layer is changed. The type (`SimpleRenderer`) is kept the same, but the color is modified. The `SimpleRenderer` class has a `symbol` property, which returns a `Symbol` object. The color of the polyline can be modified using the `color` property of the `Symbol` object. The color of a symbol is set using a Python dictionary for a specific color model. The following code updates the color of the polyline using RGB (red, green, blue) values:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyr = m.listLayers("trails")[0]
sym = lyr.symbology
red = {"RGB": [255, 0, 0, 100]}
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.renderer.symbol.color = red
    lyr.symbology = sym
aprx.save()
del aprx
```

The result is that the color of the polyline is changed.

![Symbology for trails changed to a red line.](OEBPS/image/ch11_fig011.jpg)

The code requires a bit of explanation. The first four lines of code create the `Layer` object of interest. The next line `sym = lyr.symbology` creates a `Symbology` object. The color red is created using RGB values in the form of a dictionary. Even though RGB uses only three values (for red, green, and blue), the <dfn id="PythonScr-11.xhtml_color_model" class="calibre20">color models</dfn> in ArcGIS Pro use one additional value called <dfn id="PythonScr-11.xhtml_alpha" class="calibre20">alpha</dfn>, or <dfn id="PythonScr-11.xhtml_opacity" class="calibre20">opacity</dfn>. This value is the opposite of transparency. In other words, an alpha value of 100 means 0% transparency. Two checks are performed to make sure the layer is a feature layer and supports a renderer. One additional check could be performed to make sure the type of renderer is `SimpleRenderer`, but that check is left out here. The line `sym.renderer.symbol.color = red` assigns the RGB value to the `color` property of the `Symbol` object, which is obtained using the `symbol` property of the `SimpleRenderer` object, which in turn is a property of the `Symbology` object. The code up to this point has not changed the layer yet, only the `Symbology` object. Therefore, the new symbology must be applied to the layer using `lyr.symbology = sym`. And then, finally, the project is saved for the change to take effect.

This code may appear relatively complex just to change the color of a polyline feature layer, but keep in mind that this approach can be used to change the color of many layers in many maps in many projects.

Working with the `Symbol` class gives you fine-grained control over basic symbol properties, including color, outline color, and size. You can also use a predefined style from the symbol gallery by referencing its name.

![ Symbology pane showing a gallery of predefined styles for line features.](OEBPS/image/ch11_fig012.jpg)

Once you identify the name of a style, you can update the symbology using the `applySymbolFromGallery()` method of the `Symbol` class. The code is as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyr = m.listLayers("trails")[0]
sym = lyr.symbology
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.renderer.symbol.applySymbolFromGallery("Dashed 4:4")
    lyr.symbology = sym
aprx.save()
del aprx
```

Some symbols have the same name, especially for point symbols where the same name is used for the same symbols of different sizes. The `Symbol.applySymbolFromGallery()` method has an optional second parameter to use an index number to return the desired symbol. For example, the default gallery includes three symbols with the name Hospital.

![ Symbology pane showing a gallery of predefined styles for point features called Hospital, with three symbols.](OEBPS/image/ch11_fig013.jpg)

The index number corresponds to the order of the symbols in the gallery, starting with zero. The following code applies the second of the three symbols, provided a point feature layer is being used:

```
sym.renderer.symbol.applySymbolFromGallery("Hospital", 1)
```

Because different projects may have different collections of symbols, the `Symbol.listSymbolsFromGallery()` method can be used to create a list of symbols, and then you can use properties such as size or color to identify the symbol of interest.

The examples so far have assumed a `SimpleRenderer`, and this type has remained the same. The other types of renderers for feature layers are `GraduatedColorsRenderer`, `GraduatedSymbolsRenderer`, and `UniqueValueRenderer`. Each type of renderer has different properties and requires a slightly different approach to modifying the symbology. The next section reviews the use of the `GraduatedColorsRenderer`.

## 11.9 Applying graduated color symbology

Graduated color symbology in ArcGIS Pro is a quantitative thematic mapping technique in which differences in attribute values of features are shown using a range of colors. This map type is also referred to as a choropleth map and is widely used to map quantitative variables, such as census data on population, employment, ethnicity, education, and so on. Typically, variables used in graduated color mapping are normalized, which means they are adjusted for the underlying population or area. For example, instead of mapping a count of the number of people that are unemployed, the total population is used as a normalizing variable, which results in a fraction or percentage of people that are unemployed. In addition, graduated color mapping groups features with similar values into the same category by using class breaks. Creating a graduated color map in ArcGIS Pro requires making decisions on the field to be used as the variable of interest, the field to be used for normalization (if any), the classification method, the number of classes, and the color ramp. These decisions are implemented in `arcpy.mp` using the `GraduatedColorsRenderer` class.

Although an existing feature layer may already have this type of renderer applied, a more typical scenario is for a layer to have the default renderer (i.e., `SimpleRenderer`), which must be changed to the renderer of interest. You change the renderer using the `Symbol.updateRenderer()` method.

The following script opens a project and references a single layer in an existing map. This polygon feature layer is the most common type of feature layer used for graduated color maps. A `Symbology` object is created using `sym = lyr.symbology`. Two checks are performed to make sure the layer is a feature layer and supports a renderer. The code is as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Housing.aprx")
mymap = aprx.listMaps("State")[0]
lyr = mymap.listLayers("Counties")[0]
sym = lyr.symbology
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.updateRenderer("GraduatedColorsRenderer")
```

So far, this code is nearly identical to the earlier examples. The last line of code is different, however, because instead of working with the existing renderer, the `Symbol.updateRenderer()` method is used to change the renderer of the layer. The result is that the existing renderer (regardless of its type) is replaced by the `GraduatedColorsRenderer`. The `GraduatedColorsRenderer` class includes several read-and-write properties, which are like the settings in ArcGIS Pro when creating a graduated color map.

The following example uses the raw count of vacant houses (in a field called VACANT) and normalizes this count by the raw count of all housing units (in a field called HSE_UNITS), resulting in a fraction. An equal-interval classification is applied using five classes:

```
 sym.renderer.classificationField = "VACANT"
    sym.renderer.normalizationField = "HSE_UNITS"
    sym.renderer.classificationMethod = "EqualInterval"
    sym.renderer.breakCount = 5
```

The next step in creating the graduated color symbology is to apply a color ramp. You apply a color ramp using the `colorRamp` property of the `GradautedColorsRenderer` class. This property gives access to the `ColorRamp` class, which makes it possible to use any of the color ramps that are available in the project. The color ramp is not referenced by name directly, but instead is obtained using the `ArcGISProject.listColorRamps()` method. This method ensures the color ramp exists and is referenced correctly. The argument of this method is a wildcard based on the name of the color ramp. Because the method returns a list, an index obtains the color ramp itself instead of the list, as follows:

```
 sym.renderer.colorRamp = aprx.listColorRamps("Yellow-Orange-Red 
                                                 (5 Classes)")[0]
```

Finally, the new symbology is applied to the layer using `lyr.symbology = sym`, and the project is saved for the change to take effect:

```
 lyr.symbology = sym
aprx.saveACopy("Housing_Choropleth.aprx")
del aprx
```

To view a list of all the color ramps in a project, use the following code:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Housing.aprx")
ramps = aprx.listColorRamps()
for ramp in ramps:
    print(ramp.name)
```

A typical project has several hundred color ramps. The number varies depending on whether custom color ramps have been created. Also note that ArcGIS Pro refers to color ramps as <dfn id="PythonScr-11.xhtml_color_scheme" class="calibre20">color schemes</dfn>. Many types of color ramps exist, and not all are suitable for graduated color mapping. In addition, some color ramps can be used for any number of classes (e.g., Yellow-Green-Blue (Continuous)), whereas some color ramps are created for a specific number of classes (e.g., Yellow-Orange-Brown (5 Classes)). It is recommended that you become familiar with specific color ramps in the ArcGIS Pro application before using them in a script.

## 11.10 Applying symbology to raster layers

Raster layers support three colorizers to work with their symbology using `arcpy.mp`: `RasterClassifyColorizer`, which is like the Classify symbology for rasters in ArcGIS Pro; `RasterStretchColorizer`, which is like the Stretch symbology for rasters in ArcGIS Pro; and `RasterUniqueValueColorizer`, which is like the Unique Values symbology for rasters.

The `RasterUniqueValueColorizer` typically is used for categorical data such as land use. Consider the earlier example of the raster layer using default symbology.

![Contents pane showing a raster layer called landuse with unique values symbology for LANDUSE values.](OEBPS/image/ch11_fig015.jpg)

<details id="34"><summary>Description</summary>

The values are brush/transitional, water, barren land, built up, agriculture, forest, and wetlands.</details> 

The type of colorizer used here is correct, and the descriptive labels are meaningful, but the colors are not appropriate. The `RasterUniqueValueColorizer` class can update these colors.

The following script opens a project and references a single raster layer in an existing map. A `Symbology` object is created using `sym = lyr.symbology`. A check is performed to make sure the layer is using a `RasterUniqueValueColorizer`.

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Rasters.aprx")
studymap = aprx.listMaps("Study")[0]
lyr = studymap.listLayers("landuse")[0]
sym = lyr.symbology
if sym.colorizer.type == "RasterUniqueValueColorizer":
```

The properties of the `RasterUniqueValueColorizer` class can modify the symbology of the raster layer. For example, the `colorRamp` property can apply a different color ramp, but this does not provide fine-tuned control over specific colors. Instead, each land-use category is given a specific color.

Before working with the colors, the field property must be specified. This field is used by the colorizer to determine the unique set of values. The field of interest is called LANDUSE and is set as follows:

```
 sym.colorizer.field = "LANDUSE"
```

The next step is tricky because of the nature of unique value symbology for rasters. The `groups` property of the colorizer returns a list of `ItemGroup` objects. An `ItemGroup` represents a category of items, and by default, there is only one `ItemGroup`. The `items` property of the `ItemGroup` class returns a list of `RasterItems`. Each `RasterItems` object represents the unique values of interest. The properties `color` and `label` can modify the symbology of each unique value. In the following code, the item with the label Water is given a new color:

```
 for group in sym.colorizer.groups:
        for item in group.items:
            if item.label == "Water":
                item.color = {'RGB': [0, 0, 255, 100]}
```

The next step is to assign a custom color to each item, as follows:

```
 if item.label == "Brush/transitional":
                item.color = {'RGB': [170, 255, 0, 100]}
            if item.label == "Barren land":
                item.color = {'RGB': [170, 115, 0, 100]}
            if item.label == "Built up":
                item.color = {'RGB': [175, 175, 175, 100]}
            if item.label == "Agriculture":
                item.color = {'RGB': [225, 225, 0, 100]}
            if item.label == "Forest":
                item.color = {'RGB': [115, 175, 0, 100]}
            if item.label == "Wetlands":
                item.color = {'RGB': [0, 255, 185, 100]}
```

Finally, the new symbology is applied to the layer using `lyr.symbology = sym`, and the project is saved for the change to take effect.

```
lyr.symbology = sym
aprx.saveACopy("Rasters_Landuse.aprx")
```

The result is shown in the figure.

![Raster layer landuse with a more meaningful color for each LANDUSE category.](OEBPS/image/ch11_fig016.jpg)

The second colorizer to modify the symbology of raster layers is `RasterStretchColorizer`. This colorizer stretches values from the minimum to the maximum value along a color ramp. The class includes properties for color ramp and stretch type. Code examples can be found in the ArcGIS Pro help pages.

The third colorizer to modify the symbology of raster layers is `RasterClassifyColorizer`. This colorizer is like graduated color symbology for feature layers. The class includes properties for the classification field, number of classes, classification method, and color ramp. Code examples can be found in the ArcGIS Pro help pages.

## 11.11 Working with layouts

Map scripting can also be used to work with layouts. A single project in ArcGIS Pro can contain multiple layouts. The `ArcGISProject.listLayouts()` method obtains a list of layouts in a project. The general syntax of this method is

```
ArcGISProject.listLayouts({wildcard})
```

The method returns a list of `Layout` objects, each of which references a single-page layout. The only argument of the method is a wildcard based on the layout name to filter the results. The `Layout` object provides access to properties such as the name, page size, and page units of the layout. A specific page layout is referenced by the `name` property. Therefore, it is important that each layout in a project have a unique name. The `Layout` object also provides access to all the elements of the layout, as well as several export methods.

The following example code obtains a list of all the layouts in a project and prints their names:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyts = aprx.listLayouts()
for lyt in lyts:
    print(lyt.name)
del aprx
```

You obtain a specific layout by using a combination of the name and/or an index:

```
lyt = aprx.listLayouts("Parks")[0]
```

As seen in earlier examples, the index zero [0] is needed to obtain the `Layout` object instead of a list.

A typical layout includes several elements, including maps, charts, a legend, text, a scale bar, a north arrow, and others. Several of these elements have their own class in the `arcpy.mp` module, which makes it possible to manipulate the properties of each element. Typical properties that can be changed include name, size, and position, whereas other properties vary with each element type. Layout elements cannot be created using scripting, except for cloning graphic and text elements, so they must already exist in a project. You can obtain all the elements in a specific layout by using the `Layout.listElements()` method. The syntax for this method is

```
Layout.listElements ({element_type}, {wildcard})
```

The method includes two optional parameters. By default, the `Layout.listElements()` method returns a list of all elements, but this list can be filtered using the parameter for the element type and a wildcard.

The following code determines all the elements for a single layout and prints their name and type:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
elems = lyt.listElements()
for elem in elems:
    print(elem.name + " " + elem.type)
del aprx
```

The printout may look like the following:

```
Legend LEGEND_ELEMENT
Alternating Scale Bar MAPSURROUND_ELEMENT
North Arrow MAPSURROUND_ELEMENT
Title TEXT_ELEMENT
Study Area MAPFRAME_ELEMENT
```

The specific element types that can be used in scripting are listed as follows. Each of these element types corresponds to a class in the `arcpy.mp` module, as follows:

*   GRAPHIC_ELEMENT—for `GraphicElement` objects
*   LEGEND_ELEMENT—for `LegendElement` objects
*   MAPFRAME_ELEMENT—for `MapFrame` objects
*   MAPSURROUND_ELEMENT—for `MapsurroundElement` objects
*   PICTURE_ELEMENT—for `PictureElement` objects
*   TEXT_ELEMENT—for `TextElement` objects

Each of these element types has different properties, but they all have a `name` property. When creating an element in ArcGIS Pro, this property is set in the element properties dialog box. Elements should be given a unique name so that the element can be uniquely identified. All element types also have a `type` property to determine the element type.

Some elements are part of a group element. Grouping is common for text elements. The `Layout.listElements()` method returns the elements within a group element as a flattened list so you do not need to navigate through the group element structure. For example, if a group element consists of three elements, the method returns four elements as a list: one for the group element itself and one for each individual element.

Not all elements typically found in a layout have their own element type. For example, elements such as scale bars and north arrows fall under the `MapSurroundElement` class. All text elements, regardless of whether they are a title or a note, fall under the `TextElement` class. Again, none of these elements can be created using scripting, and they must already exist for you to be able to work with them.

Once it is determined which layout elements are available, a specific element is referenced using: (1) the index number of the element, (2) the `element_type` parameter, and (3) the `wild_card` parameter as appropriate. For example, to work with the title element, the following three code examples can be used to obtain only the object that contains the title.

Using the index number directly, assuming the title is at index 3 in the list of elements, the code is

```
title = lyt.listElements()[3]
```

Using the `element_type` parameter, assuming the title is the first or only text element:

```
title = lyt.listElements("TEXT_ELEMENT")[0]
```

Using the `wild_card` parameter, assuming the title element is, indeed, called Title, which may not always be the case:

```
title = lyt.listElements("", "Title")[0]
```

In the case of the `element_type` and `wild_card` parameters, the `Layout.listElements()` method returns a list with a single object. Using an index zero [0] on this list returns the object instead of a list.

Once a specific element is referenced, various properties can be accessed. Most of these properties are read-and-write, so they can also be modified. The only property that cannot be modified is the `type` property.

If you can’t create or delete most layout elements, what can you do with them? First, you can change the size of an element using the `elementHeight` and `elementWidth` properties. These properties are both in page units. Second, you can change the placement of the element by modifying the `elementPositionX` and `elementPositionY` properties. These properties are also in page units. Several element types also have an `elementRotation` property to control the element’s rotation angle in degrees. Third, the `name` property is read-and-write, so you can change the name. Keep in mind that elements should already have a unique name to tell them apart. Fourth, the `visible` property can be used to change the visibility of an element. This property is a Boolean. Finally, specific element types have unique properties that can be modified. For example, the `PictureElement` class has a `sourceImage` property, which consists of a text string that represents the path of the data source for the image. Because this is a read-and-write property, you can update the images on your layouts using a script, as illustrated in the following example:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
photo = lyt.listElements("PICTURE_ELEMENT")[0]
photo.sourceImage = "C:/Mapping/logo.png"
aprx.save()
del aprx
```

In this example, the assumption is that there is only a single `PictureElement` object in the layout of interest. If there are multiple elements of the same type, the wildcard parameter can be used to filter the results based on the name.

The `TextElement` object is somewhat unique in that it has a `text` property that can be changed. For other elements, you cannot change the contents. For example, you cannot change the type of scale bar or the entries in a legend. But for text elements, you can change the contents. The following example illustrates how a specific text string is updated:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
title = lyt.listElements("TEXT_ELEMENT")[0]
title.text = "New Study Area"
aprx.save()
del aprx
```

In addition to the text string itself, you can update the angle of the text and the text size in points. Many other properties of text, however, cannot be accessed using `arcpy.mp`, including font, style, color, and so on.

## 11.12 Working with maps, map frames, and cameras

A map is the primary object for referencing and managing layers in ArcGIS Pro. The `arcpy.mp` module includes a `Map` class, which represents a collection of tabular and symbolized geographic data layers. In the ArcGIS Pro application, the only way to visualize the contents of a map is to use a map view or add the map to a page layout by using a map frame. Map frames are like containers for maps on the page layout. The use of map frames makes it possible to distinguish the display of the map on a page layout from any map view. For example, the extent of the map inside a map frame is unique and independent of any map view. The contents, however, are not independent. A map frame is therefore just like having another map view open, but on a page layout.

Maps in a project are accessed using the `ArcGISProject.listMaps()` method. This method returns a list of `Map` objects. Map frames on a layout are accessed using the `Layout.listElements()` method by filtering for MAPFRAME_ELEMENT as the element type. This method returns a list of `MapFrame` objects. You can access a map using the `map` property of a `MapFrame` object. In other words, if you first reference a `MapFrame` object in a layout, you can determine the associated map by finding the `Map` object displayed in the map frame. It is not possible to access map views using `arcpy.mp`. The `MapView` class is used for web map printing and is not related to the map views saved to a project.

As discussed, a map frame is a layout element to display the geographic information in a map. The same map can be used by more than one map frame. Once a map frame is referenced in a script, you can access its associated map using the `map` property, making it possible to manage the layers on the map. In addition, you can change the `Map` object referenced by a map frame, allowing you to switch maps while maintaining the map frame on the layout. This functionality includes switching between 2D and 3D maps.

Another important and related property of the `MapFrame` object is the `camera` property. This property gives access to the `Camera` object, which controls the location and viewing position of the data displayed in the map frame. The `Camera` object of `arcpy.mp` provides access to the 2D and 3D displays in a map frame. The `Camera` object controls the XYZ values of the view. For 2D maps, the XY values are based on the center of the map frame, whereas the Z value is not supported. For 3D maps, the XYZ values represent the position of the camera relative to the view. The `Camera` object also includes a scale property, which applies only to 2D maps because of their planimetric view. The `mode` property of the `camera` object returns the viewer mode, which consists of GLOBAL or LOCAL for 3D maps and MAP for 2D maps. Because both display types are available, some of the other properties require careful interpretation. For example, the `pitch` property of a 2D map has a fixed value of −90.0, which means looking straight down.

The extent of a map frame is controlled using the `Camera` property of the `MapFrame` class. Although extent is not a direct property of the `Camera` class, it is a derived property based on the `X`, `Y`, and `scale` properties. To facilitate working with extents, the `Camera` class includes two methods: `getExtent()` to obtain the existing extent of a 2D map frame and `setExtent()` to set the map extent based on an existing `Extent` object. A common task is to equalize the extents of several map frames, and these methods can be used for this task. The following code example takes the extent of one map frame and applies the same extent to a second map frame in the same layout:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
mf1 = lyt.listElements("MAPFRAME_ELEMENT", "Park A")[0]
ext = mf1.camera.getExtent()
mf2 = lyt.listElements("MAPFRAME_ELEMENT", "Park B")[0]
mf2.camera.setExtent(ext)
aprx.save()
del aprx
```

The `Camera.getExtent()` method returns an `Extent` object. An extent is a rectangle specified by the coordinates of the lower-left corner and the upper-right corner in map units. In the example, the `Extent` object is obtained from the `Camera` object, but an extent can be obtained in alternative ways. For example, you can obtain the extent for a layer using the `MapFrame.getLayerExtent()` method. The extent of spatial datasets (including feature classes and rasters) can be obtained using the `Describe()` and `da.Describe()` functions. Individual geometry objects also have an `extent` property, which returns an `Extent` object.

## 11.13 Exporting and printing layouts

One of the most common tasks to automate using `arcpy.mp` is to export a layout to a file. Exporting a layout can be accomplished using export methods associated with a `Layout` object. Each file format has a different method, as follows:

*   `exportToAIX()`
*   `exportToBMP()`
*   `exportToEMF()`
*   `exportToEPS()`
*   `exportToGIF()`
*   `exportToJPEG()`
*   `exportToPAGX()`
*   `exportToPDF()`
*   `exportToPNG()`
*   `exportToSVG()`
*   `exportToTGA()`
*   `exportToTIFF()`

These methods all work in a similar manner. The only required argument for the export methods is the path and file name of the output file. All methods also have an optional argument for the resolution of the file, with the default of 96 dots per inch (dpi) for most types. Each method has additional parameters for color mode, image quality, and compression, which vary by file format. These parameters match the settings of the Export and Print panes in the ArcGIS Pro application.

For example, the syntax of the `exportToBMP()` method is as follows:

```
exportToBMP(out_bmp, {resolution}, {bmp_color_mode}, 
            {bmp_image_compression}, {embed_color_profile}, 
            {clip_to_elements})
```

And the syntax for the `exportToJPEG()` method is as follows:

```
exportToJPEG(out_jpg, {resolution}, {jpeg_color_mode}, 
             {jpeg_quality}, {embed_color_profile}, 
             {clip_to_elements})
```

These examples illustrate small differences in parameters because of the differences in each image format. For example, color mode and compression vary between formats, and therefore these parameters are unique.

The <dfn id="PythonScr-11.xhtml_color_mode" class="calibre20">color mode</dfn> parameter for JPEG can be set to 8-bit grayscale or a 24-bit color (default), and the JPEG image quality is a value between 0 and 100 (default 80) to control the amount of <dfn id="PythonScr-11.xhtml_compression" class="calibre20">compression</dfn>. JPEG files are a popular format on the web because file sizes are smaller than many other formats, but the algorithm uses <dfn id="PythonScr-11.xhtml_lossy_compression" class="calibre20">lossy compression</dfn>, meaning some data is lost from the original image, and elements such as drawings and text can become blurred. A more widely recommended format for map images is PNG:

```
exportToPNG(out_png, {resolution}, {color_mode}, 
            {transparent_background}, {embed_color_profile}, 
            {clip_to_elements})
```

PNG files support high bit depth and use a <dfn id="PythonScr-11.xhtml_lossless_compression" class="calibre20">lossless compression</dfn>, without loss of data, which make them ideally suited to preserve the display quality of map images. The color mode options for PNG files include 8-bit adaptive, 8-bit grayscale, 24-bit true color (the default), and 32-bit with alpha. The following code exports a single layout to a PNG image:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
lyt.exportToPNG("C:/Mapping/parks.png")
```

Because only a single image is created, it is easy enough to include the path and file name in the script. When exporting multiple layouts, the layout name can be used to generate the name of the output file, as follows:

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyts = aprx.listLayouts()
for lyt in lyts:
    png_name = f"C:/Mapping/Images/{lyt.name}.png"
    lyt.exportToPNG(png_name)
```

Unlike maps, layouts in a single project cannot have the same name, which is required to tell them apart in a script.

PDF has become a widely used format for exporting layouts, in part because it can be viewed and printed across different platforms. PDF files can also be edited in other applications and retain much of the information in a layout, including georeferencing information, annotation, and labeling. The export method for PDF includes several additional parameters, as follows:

```
exportToPDF(out_pdf, {resolution}, {image_quality}, 
            {compress_vector_graphics}, {image_compression}, 
            {embed_fonts}, {layers_attributes}, {georef_info}, 
            {jpeg_compression_quality}, {clip_to_elements}, 
            {output_as_image}, {embed_color_profile}, 
            {pdf_accessibility})
```

The default resolution is 300 dpi, and the default quality ratio is set to BEST. Image compression is set to ADAPTIVE by default, which uses JPEG for large images with many unique colors and DEFLATE for all other images. There are also parameters for embedding fonts (default is `True`), including feature attributes (default is LAYERS_ONLY), and enabling the export of coordinate system information (default is `True`).

Because PDF documents are so widely used to export layouts, `arcpy.mp` includes a `PDFDocument` class to manage PDF files, including merging multiple files, deleting pages, and managing document security settings. The `PDFDocument` class has only one property: `pageCount`, which is an integer for the number of pages. The `PDFDocument` class has six methods: `appendPages()`, `deletePages()`, `insertPages()`, `saveAndClose()`, `updateDocProperties()`, and `updateDocSecurity()`.

Two functions in `arcpy.mp` facilitate working with PDF documents. The `PDFDocumentOpen()` function returns a `PDFDocument` object by pointing to a PDF file on disk, whereas the `PDFDocumentCreate()` function creates a new `PDFDocument` object in memory. A typical scenario using these functions is the creation of a map book in PDF format. You can create a new (empty) `PDFDocument` in memory using the `PDFDocumentCreate()` function, and then add pages by using the `appendPages()` or `insertPages()` methods of the `PDFDocument` object.

The following code creates an empty `PDFDocument` using the `PDFDocumentCreate()` function and appends three existing PDF files to this document in memory. The `saveAndClose()` method saves the resulting PDF, as follows:

```
import arcpy
pdfpath = "C:/Mapping/MapBook.pdf"
pdfdoc = arcpy.mp.PDFDocumentCreate(pdfpath)
pdfdoc.appendPages("C:/Mapping/Cover.pdf")
pdfdoc.appendPages("C:/Mapping/Map1.pdf")
pdfdoc.appendPages("C:/Mapping/Map2.pdf")
pdfdoc.saveAndClose()
del pdfdoc
```

## 11.14 CIM access using Python

In addition to the functionality already discussed, you can access the Esri® Cartographic Information Model (CIM) using Python. CIM is a technical specification used to document cartographic descriptions of GIS datasets and applies to maps, scenes, layouts, layers, symbols, and styles. The specification is represented in JSON format, which makes it possible to view its contents and structure. CIM allows you to make more specific changes that are not possible using the other functionality of `arcpy.mp`. For example, you can obtain a layer’s CIM definition using the `Layer.getDefinition()` method, modify some of the properties of the symbology, and then apply those changes to the layer using the `Layer.setDefinition()` method. The properties you can modify directly using the functionality of `arcpy.mp` are limited to relatively simple properties, but CIM makes it possible to access all the properties that you work with in the ArcGIS Pro application.

A more detailed explanation can be found in the topic “Python CIM Access” in the ArcGIS Pro help pages. The specification for CIM is also hosted at GitHub at [https://github.com/esri/cim-spec](https://github.com/esri/cim-spec).

## 11.15 Other functionality of arcpy.mp

Several other tasks can be accomplished using `arcpy.mp` that are not covered in detail here. These include the following:

*   Applying a unique values renderer to a feature layer
*   Managing labeling properties of a layer
*   Working with bookmarks
*   Updating and fixing data sources
*   Web map printing
*   Working with reports
*   Creating a map series

Each of these topics is documented in detail in the ArcGIS Pro help pages.

## Points to remember

*   The `arcpy.mp` module makes it possible to automate mapping tasks. Several specific mapping classes and functions allow for the manipulation of projects, maps, layers, tables, and layouts.
*   The functionality of the `arcpy.mp` module reflects some of the typical workflows in ArcGIS Pro to produce cartographic output. Some tasks, however, are not part of the `arcpy.mp` module. For example, creating a new project or adding a new layout to a project can only be done using ArcGIS Pro. Using `arcpy.mp`, you can only manipulate existing projects, maps, and layouts. The `arcpy.mp` module typically is used to automate certain repetitive tasks, such as updating the data sources for many layers in a map, adding the same layer to every map in a project, or replacing text in multiple projects.
*   Projects can be accessed by referencing an .aprx file on disk or by calling the project that is currently open. Properties of the `ArcGISProject` class can be read, modified, and saved. Legacy map documents (.mxd files) from ArcGIS Desktop 10.*x* can be imported using the `ArcGISProject.importDocument()` method.
*   Maps within a project can be accessed using the `ArcGISProject.listMaps()` method. Properties of the `Map` class can be read, modified, and saved.
*   Layers within a map can be accessed using the `Map.listLayers()` method. Properties of the `Layer` class can be read, modified, and saved. The `supports()` method of the `Layer` class can be used to determine whether a layer supports a specific property. Layers in a map can be manipulated using methods of the `Map` class, including adding a basemap, adding data from a path, adding a layer, moving a layer, and removing a layer.
*   The `symbology` property of a `Layer` object provides access to a layer’s symbology by returning a `Symbology` object. The symbology of a layer can be manipulated by modifying the colorizer (for raster layers) or renderer (for feature layers). Modifiable properties include symbol type, color, size, and more. Symbology can also be manipulated by applying a style from the symbology gallery.
*   Map scripting can also be used to work with layouts. A single project in ArcGIS Pro can contain multiple layouts. The `ArcGISProject.listLayouts()` method obtains a list of layouts in a project. The `Layout` object provides access to basic properties, such as the name, page size, and page units of the layout, as well as all the elements of the layout and several export methods.
*   Individual elements in page layouts can be accessed using the `Layout.listElements()` method. Individual elements can be modified, but these changes typically are limited to changing the size and placement. Except for text and pictures, the actual contents of layout elements cannot be modified using scripting.
*   When a map is added to a layout, a map frame is created. The `MapFrame` object gives access to its associated map, as well as to a `Camera` object, which controls the location and viewing position of the data displayed in a map frame.
*   Layouts can be exported to various formats, including JPEG, PDF, and PNG.
*   You can access the Cartographic Information Model using Python, giving you fine-grained access to cartographic settings.

## Key terms

*   <dfn class="calibre20">[alpha](#PythonScr-11.xhtml_alpha)</dfn>
*   <dfn class="calibre20">[colorizer](#PythonScr-11.xhtml_colorizer)</dfn>
*   <dfn class="calibre20">[color mode](#PythonScr-11.xhtml_color_mode)</dfn>
*   <dfn class="calibre20">[color model](#PythonScr-11.xhtml_color_model)</dfn>
*   <dfn class="calibre20">[color scheme](#PythonScr-11.xhtml_color_scheme)</dfn>
*   <dfn class="calibre20">[compression](#PythonScr-11.xhtml_compression)</dfn>
*   <dfn class="calibre20">[data frame](#PythonScr-11.xhtml_data_frame)</dfn>
*   <dfn class="calibre20">[extent](#PythonScr-11.xhtml_extent)</dfn>
*   <dfn class="calibre20">[layer](#PythonScr-11.xhtml_layer)</dfn>
*   <dfn class="calibre20">[layout](#PythonScr-11.xhtml_layout)</dfn>
*   <dfn class="calibre20">[lossless compression](#PythonScr-11.xhtml_lossless_compression)</dfn>
*   <dfn class="calibre20">[lossy compression](#PythonScr-11.xhtml_lossy_compression)</dfn>
*   <dfn class="calibre20">[map](#PythonScr-11.xhtml_map)</dfn>
*   <dfn class="calibre20">[map document](#PythonScr-11.xhtml_map_document)</dfn>
*   <dfn class="calibre20">[map frame](#PythonScr-11.xhtml_map_frame)</dfn>
*   <dfn class="calibre20">[map view](#PythonScr-11.xhtml_map_view)</dfn>
*   <dfn class="calibre20">[opacity](#PythonScr-11.xhtml_opacity)</dfn>
*   <dfn class="calibre20">[project](#PythonScr-11.xhtml_project)</dfn>
*   <dfn class="calibre20">[renderer](#PythonScr-11.xhtml_renderer)</dfn>
*   <dfn class="calibre20">[scale](#PythonScr-11.xhtml_scale)</dfn>
*   <dfn class="calibre20">[symbology](#PythonScr-11.xhtml_symbology)</dfn>
*   <dfn class="calibre20">[template](#PythonScr-11.xhtml_template)</dfn>

## Review questions

*   Describe how to determine the contents of a project in ArcGIS Pro (.aprx file), including maps, layers, and layouts.
*   Which layer properties can be changed directly using the `arpy.mp` module?
*   Describe the steps involved in referencing a layer in one map and adding it to another map in the same project in ArcGIS Pro.
*   Explain the difference between `Layer` and `LayerFile` objects.
*   Which colorizers and renderers are available to modify the symbology of raster layers and feature layers, respectively?
*   Describe the steps involved in changing the symbology of a feature layer from the default symbology to using a specific color or symbol.
*   Explain how the `Camera` class is used to control the extent of a map frame.
*   What are some of the common tasks in ArcGIS Pro to work with projects, maps, and layouts that cannot be accomplished using the arcpy.mp module?

# About Esri Press

Esri Press is an American book publisher and part of Esri, the global leader in geographic information system (GIS) software, location intelligence, and mapping. Since 1969, Esri has supported customers with geographic science and geospatial analytics, what we call The Science of Where^®. We take a geographic approach to problem-solving, brought to life by modern GIS technology, and are committed to using science and technology to build a sustainable world.

At Esri Press, our mission is to inform, inspire, and teach professionals, students, educators, and the public about GIS by developing print and digital publications. Our goal is to increase the adoption of ArcGIS and to support the vision and brand of Esri. We strive to be the leader in publishing great GIS books, and we are dedicated to improving the work and lives of our global community of users, authors, and colleagues.

## Acquisitions

*   Stacy Krieg
*   Claudia Naber
*   Alycia Tornetta
*   Craig Carpenter
*   Jenefer Shute

## Editorial

*   Carolyn Schatz
*   Mark Henry
*   David Oberman

## Production

*   Monica McGregor
*   Victoria Roberts

## Sales & Marketing

*   Eric Kettunen
*   Sasha Gallardo
*   Beth Bauler

## Contributors

*   Christian Harder
*   Matt Artz

## Business

*   Catherine Ortiz
*   Jon Carter
*   Jason Childs

## Related titles

[](https://www.esri.com/en-us/esri-press/browse/advanced-python-scripting-for-arcgis-pro-second-edition)![](OEBPS/image/AdvancedPython-4c-S.jpg)

**Advanced Python Scripting for ArcGIS Pro**
Paul A. Zandbergen
9781589488038

[](https://www.esri.com/en-us/esri-press/browse/top-20-essential-skills-for-arcgis-pro)![](OEBPS/image/Top20AGPro_cover_4c_S.jpg)

**Top 20 Essential Skills for ArcGIS Pro**
Bonnie Shrewsbury and Barry Waite
9781589487505

[](https://www.esri.com/en-us/esri-press/browse/)![](OEBPS/image/Top20_Python_CMYK_S.jpg)

**Top 20 Essential Skills for Python in ArcGIS**
Daniel Yaw, GISP, and David Crawford
9781589487987

[](https://www.esri.com/en-us/esri-press/browse/getting-to-know-arcgis-pro-3-2)![](OEBPS/image/GTKAGPro3-2_cover_4c-S.jpg)

**Getting to Know ArcGIS Pro 3.2**
Michael Law and Amy Collins
9781589487772

For information on Esri Press books, ebooks, and resources, visit our website at [**esripress.com**](https://www.esri.com/en-us/esri-press/overview).

![Back cover of Advanced Python Scripting for ArcGIS Pro.](OEBPS/image/back.jpg)

*Transcription:*

Python Scripting for ArcGIS^® Pro

Unlock the power of Python in ArcGIS Pro with this definitive, easy-to-follow guide designed for users with limited programming or scripting experience.

Get started learning to write Python scripts to automate tasks in ArcGIS Pro with Python Scripting for ArcGIS Pro. This book begins with the fundamentals of Python programming and then dives into how to write useful Python scripts that work with spatial data in ArcGIS Pro. You’ll learn how to use geoprocessing tools; describe, create, and update data; and execute specialized tasks. With step-by-step instructions, practical examples, and insightful guidance, you’ll be able to write scripts that will automate and improve your ArcGIS Pro workflows.

Helpful points to remember, key terms, and review questions are included at the end of each chapter to reinforce your understanding of Python. Corresponding data and tutorials are available online.

Whether you’re new to Python or already have some experience, Python Scripting for ArcGIS Pro is the go-to resource for learning the versatility of Python coding to solve problems and enhance productivity and efficiency in ArcGIS Pro.

**Dr. Paul A. Zandbergen** is a professor in the GIS program at Vancouver Island University. His teaching includes courses in introductory GIS, spatial analysis and modeling, spatial statistics, and GIS programming. His research focuses on the robustness of spatial analytical techniques in the areas of crime analysis, environmental science, public health, spatial ecology, and water resources. His research has been funded by the National Science Foundation, the National Institute of Justice, and the National Institutes of Health. He has published over 50 journal articles and book chapters. He is the author of Python Scripting for ArcGIS, published in 2013 with Esri Press, and Advanced Python Scripting for ArcGIS Pro, second edition, in 2024\. He lives with his family in Vancouver, British Columbia, Canada.

Published by Esri Press.