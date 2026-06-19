Data Driven Guide for Python Programming : Master Essentials to Advanced Data Structures

Younes Hamdani

Published by Younes Hamdani, 2023.

While every precaution has been taken in the preparation of this book, the publisher assumes no responsibility for errors or omissions, or for damages resulting from the use of the information contained herein.

DATA DRIVEN GUIDE FOR PYTHON PROGRAMMING : MASTER ESSENTIALS TO ADVANCED DATA STRUCTURES

**First edition. October 18, 2023.**

Copyright © 2023 Younes Hamdani.

Written by Younes Hamdani.

10 9 8 7 6 5 4 3 2 1

CONTENT

[CHAPTER 1: Pythons Basic Abstract Data Structure (List, Tuple, and Sets)](#index_split_001.html_id_Toc000001)

[](#index_split_001.html_id_Toc000001)[1.1 Introduction](#index_split_002.html_id_Toc141643360)

[1.2 Python list, tuple, and set](#index_split_002.html_id_Toc141643361)

[1.3 Other Types of sets](#index_split_002.html_id_Toc141643367)

[1.4 Summary](#index_split_002.html_id_Toc141643370)

[CHAPTER 2: The Power of Loops and Iteration in Python Programming: Strategies and Examples](#index_split_003.html_id_Toc000002)

[](#index_split_003.html_id_Toc000002)[2.1 Introduction           16](#index_split_004.html_id_Toc141619592)

[2.2 Python loops           17](#index_split_004.html_id_Toc141619593)

[2.3 List Comprehension           22](#index_split_004.html_id_Toc141619598)

[2.4 Iteration and lazy evaluation           26](#index_split_004.html_id_Toc141619602)

[2.5 Itertools module           31](#index_split_005.html_id_Toc141619606)

[2.6 Python Generator Expression           39](#index_split_005.html_id_Toc141619613)

[2.8 Summary           42](#index_split_005.html_id_Toc141619616)

[CHAPTER 3: Dictionaries](#index_split_006.html_id_Toc000003)

[](#index_split_006.html_id_Toc000003)[3.1 Introduction           45](#index_split_007.html_id_Toc141626170)

[3.2 Create and initialize a dictionary in Python           45](#index_split_007.html_id_Toc141626171)

[3.3 Python dictionary operations           47](#index_split_007.html_id_Toc141626174)

[3.4 Nested dictionary           51](#index_split_007.html_id_Toc141626178)

[3.5 Summary           57](#index_split_007.html_id_Toc141626183)

[CHAPTER 4: Mastering Python's Collection Module for Advanced Data Handling](#index_split_008.html_id_Toc000004)

[](#index_split_008.html_id_Toc000004)[4.1 Introduction           60](#index_split_009.html_id_Toc141821014)

[4.2 Python OrderedDict: retain the order of key-value pairs and allow predictable iteration           61](#index_split_009.html_id_Toc141821015)

[4.3 Python defaultdict: efficient key-value mapping with automatic default values           65](#index_split_009.html_id_Toc141821022)

[4.4 Python ChainMap: efficient dictionary composition and access           68](#index_split_009.html_id_Toc141821027)

[4.5 Python Counter: effortless counting and frequency analysis           73](#index_split_009.html_id_Toc141821034)

[4.6 Python deque: efficient double-ended queue operations           78](#index_split_010.html_id_Toc141821041)

[4.7 Python namedtuple: managing structured and immutable data           83](#index_split_010.html_id_Toc141821048)

[4.8 Extending Python's Core Data Types: UserDict, UserList, and UserString           89](#index_split_010.html_id_Toc141821056)

[4.9 Summary           92](#index_split_010.html_id_Toc141821060)

[CHAPTER 5: Mastering Numerical Data with Python NumPy Arrays](#index_split_011.html_id_Toc000005)

[5.1 Introduction           94](#index_split_012.html_id_Toc141625609)

[5.2 Initialize NumPy array:           95](#index_split_012.html_id_Toc141625610)

[5.3 Loop and iterate over NumPy Array           96](#index_split_012.html_id_Toc141625611)

[5.4 Main operations of NumPy array           99](#index_split_012.html_id_Toc141625614)

[5.5 Searching and filtering information from NumPy Array           108](#index_split_013.html_id_Toc141625619)

[5.6 Real world examples of using sorting and searching methods           110](#index_split_013.html_id_Toc141625620)

[5.7 Aggregate operations for NumPy array in Python           111](#index_split_013.html_id_Toc141625621)

[5.8 Statistical operations for NumPy array in Python           114](#index_split_013.html_id_Hlk127981776)

[5.9 Linear Algebra and matrix operations           116](#index_split_013.html_id_Toc141625627)

[5.10 Summary           117](#index_split_013.html_id_Toc141625629)

[](#index_split_011.html_id_Toc000005)[CHAPTER 6: The Essence of Series and Time Series in Python](#index_split_014.html_id_Toc000006)

[6.1 Introduction           119](#index_split_015.html_id_Toc141562049)

[6.2 Pandas series           119](#index_split_015.html_id_Toc141562050)

[6.3 Pandas Time series           133](#index_split_015.html_id_Toc141562058)

[6.4 Summary           138](#index_split_015.html_id_Toc141562063)

[](#index_split_014.html_id_Toc000006)[CHAPTER 7: Mastering Pandas DataFrames](#index_split_016.html_id_Toc000007)

[7.1 Introduction           141](#index_split_017.html_id_Toc140587640)

[7.2 Manipulate and query over DataFrames           141](#index_split_017.html_id_Toc140587641)

[7.3 Reshape DataFrames           154](#index_split_018.html_id_Hlk129718494)

[7.4 Combine DataFrames           158](#index_split_018.html_id_Toc140587648)

[7.5 Advanced Transformation of DataFrames           163](#index_split_018.html_id_Toc140587649)

[7.6 Managing Indexes in Pandas           173](#index_split_019.html_id_Toc140587653)

[7.7 Multi-indexed DataFrame           177](#index_split_019.html_id_Toc140587656)

[7.8 Summary           182](#index_split_019.html_id_Toc140587660)

[CHAPTER 8: Mastering Tree Structures: Navigating Data Relationships and Insights](#index_split_020.html_id_Toc000008)

[8.1 Introduction           185](#index_split_021.html_id_Toc141992280)

[8.2 Creating and rendering a tree data structure           186](#index_split_021.html_id_Toc141992281)

[8.3 Tree Traversing           186](#index_split_021.html_id_Toc141992282)

[8.4 Main Characteristics of Tree           188](#index_split_021.html_id_Toc141992283)

[8.5 Accessing and searching nodes           190](#index_split_021.html_id_Toc141992284)

[8.6 Tree modification Operations           192](#index_split_021.html_id_Toc141992285)

[8.7 Binary search tree (BST)           193](#index_split_021.html_id_Toc141992286)

[8.8 Advanced example of using tree for data analysis           197](#index_split_021.html_id_Toc141992289)

[CHAPTER 9: Navigating Graph Structures: From Creation to Analysis](#index_split_022.html_id_Toc000009)

[9.1 Introduction           201](#index_split_023.html_id_Toc141993039)

[9.2 Create and render a graph           202](#index_split_023.html_id_Toc141993040)

[9.3 Graph characteristics           202](#index_split_023.html_id_Toc141993041)

[9.4 Traversing a graph           204](#index_split_023.html_id_Toc141993042)

[9.5 Accessing and searching nodes in a graph           207](#index_split_023.html_id_Toc141993045)

[9.6 Modification of a graph           208](#index_split_023.html_id_Toc141993046)

[9.7 Use case of graph analysis           209](#index_split_023.html_id_Toc141993047)

Welcoming

Welcome to the captivating world of modern Python programming, where a treasure trove of knowledge awaits to transform your skills. Imagine having a special toolkit that not only makes your code smarter but also equips you to solve intricate problems with ease.

Get ready to dive into Python's data structures toolkit, the essential building blocks not just for coding, but also for data analysis and data science. This book is your ultimate guide, your trusted companion, leading you through the exciting terrain of these powerful tools.

Consider this book your personal roadmap to mastering Python's data toolkit. As we journey together, you'll uncover the mysteries of each data structure, from the basic to the advanced. We'll break down the technicalities, demystify the jargon, and unveil how these tools can supercharge your programming journey.

It's not just about learning syntax; it's about changing your mindset. As we explore each concept, you'll witness their practical applications through real-world examples. You'll not only see code come to life but also grasp how these structures excel in different situations. Irrespective of your computer-related background, whether you're a programmer, data analyst, data scientist, or developer, this guide is here to assist you. Let's delve into concrete scenarios and discover how Python's ADT toolkit can tangibly enhance your productivity in your challenges:

Who Will Find Value in This Book:

*   Are you a programmer striving to create clean, modular, and efficient code? Embracing Python's ADT toolkit can significantly elevate your software development projects. Picture this: you're building a dynamic application that requires rapid data retrieval and updates. ADTs, such as dictionaries, enable you to store key-value pairs, making data retrieval lightning-fast. Moreover, the built-in methods of ADTs ensure that your code remains concise and readable. This results in code that's not only performant but also easier to debug and maintain, saving you precious time during development cycles.
*   Are you a data scientist aiming to unravel complex data puzzles? Proficiency in Python's Abstract Data Types (ADT) toolkit, including Numpy arrays and Pandas data frames, is your ticket to success. Picture yourself working on image recognition tasks. Numpy arrays allow you to efficiently manipulate pixel data, accelerating processing times for machine learning models. Meanwhile, pandas data frames simplify data preprocessing, enabling you to merge, filter, and transform data effortlessly. Additionally, if you're dealing with decision trees and graphs to model intricate relationships, ADTs empower you to visualize and analyze these structures, leading to more accurate predictions and insights.
*   Are you a data analyst striving to unearth actionable insights from intricate datasets? Mastering Python's ADT toolkit, including Pandas data frames, is your secret weapon. Envision working with sales data across different regions. Pandas data frames allow you to aggregate, group, and analyze data effortlessly, revealing sales trends and regional patterns. Furthermore, if you encounter hierarchical data in the form of trees or need to analyze complex networks represented by graphs, ADTs empower you to navigate and extract valuable information, enabling you to provide data-driven recommendations with confidence.
*   Are you a developer aiming to build robust applications that handle data effectively? Mastering Python's ADT toolkit empowers you to create software that scales seamlessly. Consider building a content management system with user-generated content. Utilizing ADTs like sets ensures data integrity, preventing duplicate entries. Additionally, ADTs offer methods to sort, search, and manipulate data efficiently, enhancing the user experience and application performance. This translates into satisfied users and a reputation for delivering dependable software solutions.

Gains Await You Within This Book

This book isn't just about knowledge; it's about transformation. You'll find crystal-clear explanations, hands-on code demos, and relatable scenarios that bridge theory and practice. Each concept opens a door to leveling up your skills.

So, whether you're a coding newcomer or a seasoned pro, this book is your gateway to mastering Python's data structures. It's your chance to upgrade your skills, to arm yourself with tools that can turn ordinary code into extraordinary solutions.

Are you excited to start this adventure? Get ready, because your voyage into Python's ADT toolkit begins right now. Let's unlock the potential and elevate your programming skills to unprecedented heights!

CHAPTER 1

Pythons Basic Abstract Data Structure (List, Tuple, and Sets)

CONTENTS

[1.1 Introduction](#index_split_002.html_id_Toc141643360)

[1.2 Python list, tuple, and set](#index_split_002.html_id_Toc141643361)

[1.2.1 Initialize a Python List or tuple and set](#index_split_002.html_id_Toc141643362)

[1.2.2 Main differences between list, tuple, and set](#index_split_002.html_id_Toc141643363)

[1.2.3 Common operations performed on list and tuples](#index_split_002.html_id_Toc141643364)

[1.2.4 Common operations performed on list and sets for modifications](#index_split_002.html_id_Toc141643365)

[1.2.5 Set operators](#index_split_002.html_id_Toc141643366)

[1.3 Other Types of sets](#index_split_002.html_id_Toc141643367)

[1.3.1 Frozen set](#index_split_002.html_id_Toc141643368)

[1.3.2 Power set](#index_split_002.html_id_Toc141643369)

[1.4 Summary](#index_split_002.html_id_Toc141643370)

# 1.1 Introduction

This chapter is dedicated for Python's fundamental Abstract Data Types (ADTs) - lists, tuples, and sets. These data structures are vital tools for anyone learning programming, as they provide efficient ways to organize and manipulate data.

In this chapter, we'll start by looking at lists, which are like containers that can hold different items. Lists can be modified and adjusted as per our needs. We'll explore tuples as well, which are like lists, but once created, their elements cannot be changed. We'll see how tuples can be useful for preserving important data that should not be altered.

But there's more! We'll also learn about sets. Sets are collections of unique elements, which means they do not allow duplicates. We will learn about the inherent property of sets to create an unordered collection of elements, and we'll explore all the set operations that are designed to work with them. Additionally, we'll discover another type of sets that prove to be particularly useful for programmers.

Understanding and using these ADTs is crucial for several reasons:

1.  **Efficient Data Organization:** Lists, tuples, and sets allow you to organize data in a way that makes it easy to access, modify, and work with different elements.
2.  **Flexibility:** These data structures are flexible and adaptable, allowing you to add, remove, or change elements as needed.
3.  **Effective Data Analysis:** When analyzing data, using the right data structure can significantly impact the performance and efficiency of your code.
4.  **Streamlined Development:** Knowledge of lists, tuples, and sets enables you to write code more effectively, saving time and effort in the development process.

Throughout this chapter, you'll learn how to create, modify, and perform various operations on these data structures. Understanding their strengths and weaknesses will help you to make informed decisions about when and how to use them in your programs.

By the end of this chapter, you'll have a solid foundation in using Python's basic abstract data structures. This knowledge will be invaluable as you continue your programming journey, enabling you to write more efficient and effective code for various tasks and projects. So, let's get started on this essential aspect of programming!

# 1.2 Python list, tuple, and set

List: A dynamic and muutable sequence Data Structure

In Python, lists are like containers that can hold many different items. They are very flexible and can change in size and content as required. Programmers use lists to store and organize collections of elements. We can place numbers, words, or even other lists inside a list.

Lists are very useful as they allow us to arrange items in a specific order, just like a list of items to buy at the grocery store. We can easily go through each item on the list one by one and do something with it. Numerous operations can be done with lists. We can add new items to the list, delete them or modify them whenever you like. This flexibility allows us to modify and update our data as and when we need to.

For example, if we have a list of numbers, we can add a new number to the list or delete one you no longer need. Lists are extremely useful for all kinds of tasks. They can help us manipulate data, for example by sorting or filtering information. We can use lists to create algorithms, which are like step-by-step instructions for solving a problem. Lists are also handy for storing temporary or intermediate results while you work on a more important task. They can even be used to manage complex data structures, which means organizing and structuring information in a more structured way.

In a technical sense, lists are dynamic arrays, meaning they can grow or shrink in size during runtime. When we create a list, Python allocates a block of memory to hold the list elements. As we append or remove items from the list, Python automatically resizes the memory block to accommodate the changes.

Tuple: An Immutable and Ordered sequence Data Structure

Tuples are like lists but with some important differences. One key difference is that tuples cannot be changed once created, meaning they are "immutable." This makes tuples reliable because the data inside them cannot be accidentally modified. Tuples are great for storing and accessing collections of items in a specific order.

Imagine we have some information that should always stay the same, like the coordinates of a point on a map. We can store those coordinates in a tuple, and we can be sure they won't be accidentally changed later on. Tuples are also useful for situations where we need to return multiple values from a function. Instead of creating separate variables for each value, we can group them together in a tuple and return the tuple. This makes it easier to work with multiple values at once.

Additionally, tuples can be used to create "hashable" objects. Without getting too technical, this means we can use tuples as keys in dictionaries (a type of data structure) or in other situations where you need a unique identifier for an object. Overall, tuples offer reliability and efficiency because they can't be changed, they allow for easy access to ordered collections of items, and they have various practical uses like representing fixed-length data or returning multiple values from functions.

Technically speaking, tuples are implemented as a lightweight data structure, and their memory allocation is done when the tuple is created. Since tuples are immutable, their size and contents cannot be changed, making them more memory-efficient than lists in certain situations.

Set: An Unordered and distinct Set sequence Data Structure

Sets in Python are groups of items that are not arranged in any particular order. What makes sets special is that they only allow unique elements. This means that we can't have the same item appearing multiple times in a set.

Sets are useful for tasks where we need to quickly check if something is a part of the set or not. For example, if we have a set of fruits, we can easily check if an apple is in the set. Sets are also helpful when we want to get rid of duplicate items. If we have a list of names, we can convert it to a set, and it will automatically remove any duplicate names for us.

Sets are also useful for doing mathematical-like operations. We can combine two sets to create a new set that has all the unique elements from both sets. This is called the union operation. We can also find the common elements between two sets, which is called the intersection operation. Sets can also help we find the elements that are unique to each set, which is called the difference operation.

Sets are efficient when it comes to eliminating duplicates, checking for item existence, and performing mathematical or logical calculations. They are particularly handy for tasks like cleaning up data by removing duplicates, finding unique values in a large dataset, or solving problems that involve mathematical or logical operations.

Sets are implemented using a data structure called a hash table or hash set, which allows for efficient membership tests and set operations like union, intersection, and difference.

Comparing with Arrays

Arrays in Python are different from lists, sets, and tuples. Arrays in Python are implemented using the Numpy array module and are more memory-efficient than lists because they store elements of the same data type. However, unlike lists, arrays have a fixed size upon creation and cannot be resized during runtime. If you need to add or remove elements from an array, you typically have to create a new array with the desired size and copy the elements from the old array.

In general, arrays in Python are more memory-efficient than lists when it comes to storing large quantities of data of the same type. Whereas lists, sets, and tuples offer greater flexibility and dynamic resizing capabilities, they may use a little more memory due to their additional features.

## 1.2.1 Initialize a Python List or tuple and set

The initialization of a Python list, tuple, or set, refers to the process of creating and assigning values to these data structures for initial use. Initialization defines the list's structure and elements, tuple, or set. The following table presents various methods for initializing each built-in data structure.

| Initialisationmethod | List | Tuple | Set |
| Simple | my_list = [1, 2, 3, 4, 5]print(my_list)# Output: [1, 2, 3, 4, 5] | my_tuple = (1, 2, 3, 4, 5)print(my_tuple)# Output: (1, 2, 3, 4, 5) | my_set = {1, 2, 3, 4, 5}print(my_set)# Output: {1, 2, 3, 4, 5} |
| Using constructor | my_list = list([1, 2, 3, 4, 5])print(my_list) | my_tuple = tuple((1, 2, 3, 4, 5))print(my_tuple) | my_set = set({1, 2, 3, 4, 5})print(my_set) |
| Usingrange function | my_tuple = tuple(range(1, 6))print(my_tuple) | my_list = list(range(1, 6))print(my_list) | my_set = set(range(1, 6))print(my_set) |
| Empty structure | my_list = []print(my_list) | my_tuple = ()print(my_tuple) | my_set = set([0] * 5)print(my_set) |
| value repeated multiple times | my_list = [0] * 5print(my_list) | my_tuple = (0,) * 5print(my_tuple) | my_set = set([0] * 5)print(my_set) |

## 1.2.2 Main differences between list, tuple, and set

Lists in Python are mutable and ordered collections that allow duplicate elements. They support indexing and slicing operations. Tuples, on the other hand, are immutable and ordered collections that also allow duplicate elements. They also support indexing and slicing. Sets are mutable, unordered collections that do not allow duplicate elements. Sets do not support indexing and slicing. The table below summarize and list the difference according to multiple criteria:

| Criteria | List | Tuple | Set |
| Mutability | Lists are mutable, meaning we can change their elements after they are created. | Tuples are immutable, meaning their elements cannot be changed after they are created. | Sets are mutable |
| Indexing | Lists support indexing, which allows us to access and modify individual elements of the collection. | Tuples support indexing | Sets do not support indexing. |
| Duplicates | Lists allow duplicate elements | Tuples allow duplicate elements | Sets do not allow duplicate elements. In a set, every element must be unique. |
| Ordering | Lists preserve the order of their elements | Tuples preserve the order of their elements | Sets do not preserve the order of their elements. The elements in a set have no guaranteed order. |
| Use cases | Lists are best used when we need a collection that is mutable, ordered, and allows duplicates. | Tuples are best used when we need a collection that is immutable, ordered, and allows duplicates. | Sets are best used when you need a collection that is immutable, unordered and does not allow duplicates. |

## 1.2.3 Common operations performed on list and tuples

Both lists and tuples are common data structures in Python and support various operations. Here are some common operations performed on lists and tuples:

| Operation | List | Tuple |
| Slicing | # Creating a listl = [1, 2, 3, 4]print(l[1:3]) # Output: [2, 3] | # Creating a tuplet = (1, 2, 3, 4)print(t[1:3])# Output: (2, 3) |
| Concatenating | # Creating a listl = [1, 2, 3, 4]l2 = [5, 6]print(l + l2)# Output: [1, 2, 3, 4, 5, 6] | t = (1, 2, 3, 4)t2 = (5, 6)print(t + t2)# Output: (1, 2, 3, 4, 5, 6) |
| Checkingmembership | # Creating a listl = [1, 2, 3, 4]print(3 in l) # Output: Trueprint(7 in l) # Output: False | t = (1, 2, 3, 4)print(3 in t) # Output: Trueprint(7 in t) # Output: False |
| Repetition | # Creating a listl = [1, 2, 3, 4]print(l * 2)# Output: [1, 2, 3, 4, 1, 2, 3, 4] | t = (1, 2, 3, 4)print(t * 2)# Output: (1, 2, 3, 4, 1, 2, 3, 4) |

## 1.2.4 Common operations performed on list and sets for modifications

Both lists and sets in Python support common operations for modifying their contents. Lists are mutable data structures, meaning they allow modifications to their elements after creation. Some of the common operations performed on lists for modifications are summarized in the table below:

| Operation | List |
| Adding | Append | adds an element to the end of the list. | my_list = [1, 2, 3]my_list.append(4)print(my_list)# Output: [1, 2, 3, 4] |
| Insert | inserts an element at the specified index. The first argument is the index, and the second argument is the element. | my_list = [1, 2, 3, 4, 5]my_list.insert(2, 6)print(my_list)# Output: [1, 2, 6, 3, 4, 5] |
| Extend | adds multiple elements to the end of the list. The argument can be a list or any other iterable object. | my_list = [1, 2, 3]my_list.extend([4, 5, 6])print(my_list)# Output: [1, 2, 3, 4, 5, 6] |
| Delete | Remove | removes the first occurrence of the specified element from the list. If the element is not found, a **ValueError** is raised. | my_list = [1, 2, 3, 4, 5]my_list.remove(3)print(my_list)# Output: [1, 2, 4, 5] |
| Pop | Removes and returns the element at a specific position in the list. | my_list = [1, 2, 3]popped_element = my_list.pop(1)print(popped_element)# Output: 2print(my_list)# Output: [1, 3] |
| Modify | Replace | Individual elements of a list can be replaced using indexing and assignment | my_list = [1, 2, 3, 4, 5]my_list[2] = 6print(my_list)# Output: [1, 2, 6, 4, 5] |
| Reverse | Reverses the elements in the list in place. | my_list = [1, 2, 3]my_list.reverse()print(my_list)# Output: [3, 2, 1] |
| Sort | Sorts the elements in the list in ascending order in place | my_list = [3, 2, 1]my_list.sort()print(my_list)# Output: [1, 2, 3] |

On the other hand, sets are also mutable, but they are different from lists in that they store unique elements and do not maintain any particular order. Some of the common operations performed on sets are summarized in the table below:

| Operation | Set |
| Adding | Add | Adds an element to the set | my_set = {1, 2, 3}my_set.add(4)print(my_set)# Output: {1, 2, 3, 4} |
| Update | Adds multiple elements to the set. The argument can be a set, list, or any other iterable object. | my_set = {1, 2, 3, 4, 5}my_set.update({6, 7, 8})print(my_set)# Output: {1, 2, 3, 4, 5, 6, 7, 8} |
| Delete | Remove | Removes the specified element from the set. If the element is not found, a **KeyError** is raised. | my_set = {1, 2, 3, 4, 5}my_set.remove(3)print(my_set)# Output: {1, 2, 4, 5} |
| Discard | Removes the specified element from the set if it is present. If the element is not found, no error is raised. | my_set = {1, 2, 3, 4, 5}my_set.discard(3)print(my_set)# Output: {1, 2, 4, 5} |

## 1.2.5 Set operators

In Python, sets have various operators that allow us to perform operations such as set union, intersection, difference, and more. Here are the main set operators in Python:

| Set-operation | Example of code | Description |
| Union | A = {1, 2, 3}B = {3, 4, 5}C = A &#124; Bprint(C)# Output: {1, 2, 3, 4, 5} | The union operator ”**&#124;**” combines two sets and returns a new set that contains all elements from both sets. |
| Intersection | A = {1, 2, 3}B = {3, 4, 5}C = A & Bprint(C)# Output: {3} | The difference operator “**-**“ returns a new set that contains elements that are present in the first set but not in the second set. |
| Symmetric difference: | A = {1, 2, 3}B = {3, 4, 5}C = A ^ Bprint(C)# Output: {1, 2, 4, 5} | The symmetric difference operator “**^**” returns a new set that contains elements that are present in either set, but not in both. |
| Subset | A = {1, 2, 3}B = {1, 2, 3, 4, 5}C = A <= Bprint(C)# Output: True | The subset operator “**<=**” returns **True** if all elements of the first set are present in the second set, and **False** otherwise. |
| Superset | A = {1, 2, 3, 4, 5}B = {1, 2, 3}C = B < Aprint(C)# Output: True | The proper subset operator ”**<**” returns **True** if all elements of the first set are present in the second set, but the sets are not equal, and **False** otherwise. |

Python provides additional methods for set operations other than the usual set operators (&, |, -, etc.). These methods offer more flexibility and convenience when working with sets. The table below explores these set of operations :

| Set-methods | Syntax | Description |
| Union | new_set =set1.union(set2, set3, ...) | The **union()** method performs the set union operation, which combines two or more sets and returns a new set containing all the unique elements from all the sets. In other words, it creates a new set that includes all the elements present in any of the input sets without any duplicates. |
| Intersection | common_elements = set1.intersection(set2, set3, ...) | The **intersection()** method performs the set intersection operation, which finds the common elements shared by two or more sets. It returns a new set containing only the elements that are present in all of the input sets. |
| Symmetric difference: | unique_elements = set1.symmetric_difference(set2) | The **symmetric_difference()** method performs the set symmetric difference operation, which finds the elements that are unique to each set while excluding the common elements. It returns a new set containing elements that are present in only one of the input sets. |
| Subset | is_subset =set1.issubset(set2) | The **issubset()** method checks whether one set is a subset of another set. It returns **True** if all the elements of the first set are present in the second set, and **False** otherwise. |
| Superset | is_superset =set1.issuperset(set2) | The **issuperset()** method checks whether one set is a superset of another set. It returns **True** if the first set contains all the elements of the second set, and **False** otherwise. |

In all of these methods, the original sets remain unchanged, and the methods return new sets representing the results of the respective set operations. These set methods are very useful for performing set-related tasks, such as finding common elements, identifying unique elements, checking for subset/superset relationships, and creating new sets from existing ones in Python. Here are two examples that shows the utility of such operation:

Example 1 of using set operators:

Let's consider we have two sets representing the preferences of users for different types of food:

user1_preferences = {'Pizza', 'Burger', 'Pasta', 'Salad'} and

user2_preferences = {'Burger', 'Sandwich', 'Salad', 'Sushi'}

# Union of preferences

all_preferences = user1_preferences.union(user2_preferences)

# Intersection of preferences

common_preferences = user1_preferences.intersection(user2_preferences)

# Difference of preferences

user1_unique_preferences = user1_preferences.difference(user2_preferences)

user2_unique_preferences = user2_preferences.difference(user1_preferences)

# Symmetric Difference of preferences

unique_preferences = user1_preferences.symmetric_difference(user2_preferences)

print(all_preferences) # Output : {'Sushi', 'Sandwich', 'Salad', 'Burger', 'Pizza', 'Pasta'}

print(common_preferences) # Output : {'Burger', 'Salad'}

print(user1_unique_preferences) # Output : {'Pizza', 'Pasta'}

print(user2_unique_preferences) # Output : {'Sushi', 'Sandwich'}

print(unique_preferences) # Output : {'Sushi', 'Sandwich', 'Pasta', 'Pizza'}

In this example, we have two users with their food preferences stored as sets: user1_preferences and user2_preferences.

*   **Union of preferences:** Combine the preferences of both users to get all the unique food items liked by either user.
*   **Intersection of preferences:** Find the food items that are liked by both users. These are the common preferences.
*   Difference of preferences: Determine the food items that are liked by one user but not the other. user1_unique_preferences contains the items liked by user1 but not by user2, and user2_unique_preferences contains the items liked by user2 but not by user1.
*   **Symmetric Difference of preferences:** Find the food items that are liked by one user or the other, but not both. The unique preferences contain the items that are liked by either user1 or user2, but not by both.

By performing these four set operations, we can analyze the food preferences of the users, identify common preferences, determine unique preferences for each user, and find the overall unique food items liked by either user.

Example 2 of using set operators:

Suppose you have four sets representing attendees who have registered for different events. We want to find out which events have common attendees, which events have unique attendees, and which events have all the registered attendees combined. The following code illustrates how set operators can be used for analyzing event registrations efficiently in Python.

# Set of attendees registered for Event A

eventA_attendees = {"Amine", "Basim", "Chamile", "Doaa"}

# Set of attendees registered for Event B

eventB_attendees = {"Chamile", "Doaa", "Eman", "Farid"}

# Set of attendees registered for Event C

eventC_attendees = {"Amine", "Farid", "Gasim", "Chamile"}

# Set of attendees registered for Event D

eventD_attendees = { "Farid", "Gasim"}

# Find common attendees among all events (Intersection)

common_attendees = eventA_attendees.intersection(eventB_attendees,eventC_attendees )

print("Common Attendees in all events:", common_attendees)

# Output: {'Chamile'}

# Find unique attendees across the events A and B (Symmetric Difference)

unique_attendees = eventA_attendees.symmetric_difference(eventB_attendees)

print("Unique Attendees across all events:", unique_attendees)

# Output: {'Amine', 'Basim', 'Farid', 'Eman'}

# Check if Event A is a subset of Event C

is_a_subset_of_c = eventA_attendees.issubset(eventC_attendees)

print("Is Event A a subset of Event C?", is_a_subset_of_c)

# Output: False

# Check if Event C is a superset of Event D

is_c_superset_of_a = eventC_attendees.issuperset(eventD_attendees)

print("Is Event C a superset of Event A?", is_c_superset_of_a)

# Output: True

# 1.3 Other Types of sets

In programming, various types of sets exist, and among them, two commonly used ones are frozen set and Power set. These concepts are closely related to sets in both mathematics and programming. Let's understand what each concept means and see how they can be used in practical situations with some easy-to-understand examples using Python.

## 1.3.1 Frozen set

A frozen set is like a regular set, but it cannot be changed once it is created. It is "frozen" or "immutable." This means that once you create a frozen set, we cannot add or remove elements from it. It is useful when we want to ensure that a set of elements remains the same and cannot be accidentally modified. For example, we can create a frozen set of colors that should always stay the same, and you can use it to perform operations like checking if a particular color is in the set. Here's an example of how to create a frozen set:

# Initializing a frozen set

fruits = frozenset(['apple', 'banana', 'orange'])

# Accessing elements in a frozen set

for fruit in fruits:

print(fruit)

# # Attempting to modify a frozen set (results in an error)

# fruits.add('mango') # Raises an AttributeError

# Performing set operations with a frozen set

vegetables = frozenset(['carrot', 'broccoli', 'spinach'])

union = fruits.union(vegetables)

intersection = fruits.intersection(vegetables)

# Displaying the results

print("Union:", union) # Output : Union: frozenset({'orange', 'apple', 'carrot', 'spinach', 'broccoli', 'banana'})

print("Intersection:", intersection) # Output : Intersection: frozenset()

In this example, we first initialize a frozen set called fruits containing three elements. We then iterate over the elements of the frozen set using a loop. Next, we attempt to modify the frozen set by adding a new element, which results in an AttributeError since the frozen sets are immutable. Finally, we demonstrate some set operations by creating another frozen set called vegetables. We perform a union operation between the fruits and vegetables sets, as well as an intersection operation. The results are then displayed using the print function.

While there are similarities between the frozen set and tuple abstract data types (ADTs), they are fundamentally different and each is suited for specific use cases. In Python, the key distinction lies in the fact that a frozen set represents an immutable set, whereas a tuple represents an ordered collection of elements that can include duplicates and is also immutable.

Advantages of frozen set over tuple:

*   **Set Operations:** Frozen set supports set operations such as union, intersection, difference, and symmetric difference. These operations can be useful for performing set-related computations efficiently.
*   **Unique Elements:** Frozen set only allows unique elements, meaning duplicates are automatically removed. This can be advantageous when working with collections that require distinct elements.
*   **Hashability:** Frozen set objects are hashable, which means they can be used as keys in dictionaries or elements of other sets. This property is not guaranteed with tuples, as they may contain unhashable elements.

Advantages of tuple over frozen set:

*   **Order Preservation:** Tuples maintain the order of elements, which can be important in scenarios where the order of elements matters.
*   **Element Duplication:** Tuples can contain duplicate elements, whereas a frozen set automatically removes duplicates. This can be useful when you need to preserve multiple occurrences of the same element.
*   **Indexing and Slicing:** Tuples support indexing and slicing operations, allowing you to access individual elements or subranges of elements.
*   In summary, the choice between a frozen set and a tuple depends on the specific needs of users. If the user requires immutability and set operations, a frozen set is a suitable choice. On the other hand, if the user needs to preserve order, allow duplicate elements, or perform indexing and slicing, a tuple would be more appropriate.

## 1.3.2 Power set

The power set refers to the collection of all possible subsets that can be formed from a given set. In simpler terms, it includes every combination of elements, including the empty set and the original set itself. For example, if we have a set {1, 2}, the power set would consist of {}, {1}, {2}, and {1, 2}. Another example is if we have a set of menu options for a restaurant, we can use the Power Set to generate all possible combinations of dishes for a meal. The power set grows exponentially as the number of elements in the original set increases, and it provides a way to explore and analyze all the potential subsets of a set.

In Python, there is no built-in implementation of the power set as an Abstract Data Type (ADT). However, we can easily generate the power set using existing Python libraries or by implementing a custom function. Let's consider an example of how to create a power set using Python code:

def power_set(s):

if len(s) == 0:

return [[]]

subsets = []

first = s[0]

rest = s[1:]

for subset in power_set(rest):

subsets.append(subset)

subsets.append([first] + subset)

return subsets

# call the function power_set()

s = [1, 2, 3]

print(power_set(s))

# Output : [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]

This implementation uses a recursive approach to generate the power set. The power_set function takes a list s as input and returns a list of all its subsets. If the input list is empty, it returns the empty list (i.e., the only subset of an empty set is the empty set). If the input list is non-empty, it takes the first element as first, and the rest as rest, and then generates the power set of rest using the same power_set function. Finally, it appends each subset in the power set of rest to subsets and also appends the concatenation of the first and each subset in the power set of rest to subsets.

The power set is particularly useful in problems that involve analyzing or generating combinations of elements. It can be applied in various scenarios, such as:

*   **Subsets or combinations:** When we need to examine or generate all possible subsets or combinations of elements from a given set, the power set provides an efficient solution. This can be useful in tasks like generating permutations, finding all possible combinations of a set of values, or solving combinatorial problems.
*   **Subset sum or subset product**: The power set can be utilized to solve problems like the Subset Sum or Subset Product, where you need to find subsets whose elements sum up to a specific value or multiply to a given target. By generating the power set and analyzing each subset, we can efficiently search for the desired subsets that satisfy the given conditions.
*   **Algorithm design:** The power set can be employed as part of an algorithm's design to explore all possible combinations or subsets of elements. For example, in algorithms like backtracking, exhaustive search, or dynamic programming, the power set can help generate all potential solutions or states to find an optimal or desired outcome.
*   **Decision making or optimization:** In certain decision-making problems, especially those related to optimization or finding the best arrangement of elements, the power set can be used to analyze and compare different combinations. By evaluating each subset's properties or criteria, we can determine the most suitable or optimal subset based on the given problem constraints.

**Note**: Overall, the power set is a valuable tool for exploring and analyzing all possible combinations of elements, making it useful in a variety of programming scenarios, especially those involving combinatorial problems, decision-making, or optimization.

# 1.4 Summary

Python's basic Abstract Data Types (ADTs) - lists, tuples, and sets - are essential tools for programmers, data analysts, and developers. They provide powerful capabilities for organizing, manipulating, and analyzing data efficiently. Understanding and utilizing these ADTs is crucial for efficient coding, effective data analysis, and streamlined development workflows.

Lists are flexible containers that allow for storing and organizing collections of elements. They can be modified as needed, making them ideal for tasks like data manipulation, algorithm implementation, and managing complex data structures.

Tuples, are immutable and provide reliable storage for ordered collections. They are useful for representing fixed-length data, returning multiple values, or creating hashable objects.

Sets are unordered collections of unique elements. They excel at tasks like fast membership testing, duplicate removal, and set-based calculations. Sets efficiently handle data cleansing, finding unique values, removing duplicates, and solving mathematical or logical problems.

By understanding the strengths and applications of lists, tuples, and sets, developers can make informed decisions about when and how to use them in their programs. These ADTs offer versatile tools for managing and analyzing data, empowering programmers to unlock the full potential of Python.

CHAPTER 2

The Power of Loops and Iteration in Python Programming: Strategies and Examples

CONTENTS

[2.1 Introduction           16](#index_split_004.html_id_Toc141619592)

[2.2 Python loops           17](#index_split_004.html_id_Toc141619593)

[2.2.1 The for loop           17](#index_split_004.html_id_Toc141619594)

[2.2.1.1 The for loop Options           18](#index_split_004.html_id_Toc141619595)

[2.2.1.2 The use of range() method:           19](#index_split_004.html_id_Toc141619596)

[2.2.2 The while loop           20](#index_split_004.html_id_Toc141619597)

[2.3 List Comprehension           22](#index_split_004.html_id_Toc141619598)

[2.3.1 Using a simple or nested loop expression           23](#index_split_004.html_id_Toc141619599)

[2.3.2 Using ternary (i.e., conditional) Operator           24](#index_split_004.html_id_Toc141619600)

[2.3.3 List Comprehension vs for loop           24](#index_split_004.html_id_Toc141619601)

[2.4 Iteration and lazy evaluation           26](#index_split_004.html_id_Toc141619602)

[2.4.1 Eager vs lazy evaluation           26](#index_split_004.html_id_Toc141619603)

[2.4.2 What is an Iterator?           28](#index_split_005.html_id_Toc141619604)

[2.4.3 Iteration using map() function           29](#index_split_005.html_id_Toc141619605)

[2.5 Itertools module           31](#index_split_005.html_id_Toc141619606)

[2.5.1 Generating sequences using itertools functions           32](#index_split_005.html_id_Toc141619607)

[2.5.2 Filtering iterators           33](#index_split_005.html_id_Toc141619608)

[2.5.3 Transforming an Iterator           35](#index_split_005.html_id_Toc141619609)

[2.5.4 Slicing an iterator           36](#index_split_005.html_id_Toc141619610)

[2.5.5 Grouping items with itertools module           37](#index_split_005.html_id_Toc141619611)

[2.5.6 Generating combinations and permutations           39](#index_split_005.html_id_Toc141619612)

[2.6 Python Generator Expression           39](#index_split_005.html_id_Toc141619613)

[2.6.1 Main usage and examples           40](#index_split_005.html_id_Toc141619614)

[2.6.2 Difference between generation expression and itertool functions           42](#index_split_005.html_id_Toc141619615)

[2.8 Summary           42](#index_split_005.html_id_Toc141619616)

# 2.1 Introduction

Loops are a fundamental concept in programming that enable us to execute a block of code repeatedly. They allow to automate repetitive tasks and save us from writing the same lines of code over and over again. With loops, we can perform actions such as iterating through a list of items, processing each item one by one, and performing specific operations on them.

Iteration goes hand in hand with loops and refers to the process of accessing each item in a collection, like a list or a set. It enables to perform operations on every element in a collection without having to manually write separate lines of code for each item. This ability to handle large amounts of data efficiently is especially valuable for data analysts who need to process and analyze large datasets.

The power of loops and iteration extends beyond just processing data. They allow us to implement complex algorithms, create dynamic and interactive programs, and automate repetitive tasks. Whether we're building a web application, analyzing data for insights, or developing a game, loops and iteration are indispensable tools in our programming toolkit.

Python, with its elegant and intuitive syntax, provides a rich set of loop and iteration constructs that make it incredibly easy to harness this power. By mastering these constructs, programmers can write cleaner and more efficient code, data analysts can process and analyze large datasets effortlessly, and developers can build robust and dynamic applications. The ability to automate tasks, handle data effectively, and create efficient algorithms sets Python apart as a language of choice for programmers, data analysts, and developers.

This chapter aims to explore the captivating domain of loops and iteration in Python programming. We will delve into the strategies and techniques that make them indispensable for addressing various programming challenges. From straightforward repetitive tasks to intricate data processing and analysis, loops and iteration act as the foundation for many Python programs.

# 2.2 Python loops

In Python, loops are control structures that allow to repeatedly execute a block of code based on a specified condition. They enable us to iterate over a sequence of elements or perform a set of instructions repeatedly until a certain condition is met. Python provides two types of loops: the for loop  and the while loop. To give better understanding of these both constructs let’s imagine you are a teacher and you have a stack of papers that need to grade. Each paper represents an iteration or a repetition of a task.

*   The for loop is like going through each paper in the stack one by one. We start with the first paper, grade it, then move on to the next paper until reach the end of the stack. We know exactly how many papers we have, so can count and stop when we reach the last one. In programming, the for loop is useful when we know the number of times need to repeat a task.
*   On the other hand, the while loop is like grading papers until a specific condition is met. For example, we might keep grading papers as long as there are papers left in the stack. We don't know in advance how many papers there are, but we keep grading until there are no more papers left. In programming, the while loop is useful when want to repeat a task until a certain condition becomes false.

## 2.2.1 The for loop

The for loop provides an efficient way to perform repetitive tasks on a sequence of elements without the need to write redundant code. It is widely used for tasks such as iterating over elements in a collection, processing data, performing calculations, and more. In addition to iterating over sequences, the for loop can also work with other iterable objects like strings, dictionaries, sets, and generators. It provides flexibility and control in handling various types of data structures in a concise and readable manner.

This is a syntax with an example of the basic use of for loop in python:

for variable in sequence:

# block of code to be executed for each item in the sequence

fruits = ["apple", "banana", "cherry"]

for fruit in fruits:

print(fruit)

### 2.2.1.1 The for loop Options

The For loop is a versatile construct and it can be used with many options with different ways. The table below highlight such options:

| Case | Syntax + Example | Description |
| **for** loop with **break** statement: | for variable in sequence:# block of code to be executedif some_condition:break | The **break** statement is used to prematurely exit a **for** loop. If **some_condition** is **True**, the loop will immediately exit and any remaining items in the sequence will not be iterated over. In the example, we use the **break** statement to exit the **for** loop prematurely if the current fruit is "banana". Without the **break** statement, the loop would continue to iterate over all the fruits. |
| fruits = ["apple", "banana", "cherry"]for fruit in fruits:print(fruit)if fruit == "banana":break # Output: apple banana |
| **for** loop with **continue** statement: | for variable in sequence:if some_condition:continue# block of code to be executed | The **continue** statement is used to skip over a certain item in the sequence and continue iterating over the rest of the items. If **some_condition** is **True**, the current item is skipped and the loop moves on to the next item in the sequence. In the example, we use the continue statement to skip over the fruit **banana** and continue executing the loop block for all other fruits. |
| fruits = ["apple", "banana", "cherry"]for fruit in fruits:if fruit == "banana":continueprint(fruit) # Output: apple cherry |
| **for** loop with **else** statement: | for variable in sequence:# block of code to be executedelse:# code to be executed after the loop has completed | The **else** statement can be used to execute a block of code after the for loop has been completed. This block of code is only executed if the loop completes without being prematurely exited by a break statement. In this example, we use the **else** statement to print "Loop completed." after the **for** loop finishes executing. If the loop is terminated early by a **break** statement, the **else** block will not be executed. |
| fruits = ["apple", "banana"]for fruit in fruits:print(fruit)else:print("Loop completed.") # Output :# apple# banana# Loop completed. |
| **for** loop with **enumerate()** function | for index, value in enumerate(sequence):# block of code to be executed for each index-value pair | The **enumerate()** function is used to iterate over a sequence while also keeping track of the index of each item. The index variable represents the index of the current item in the sequence, and the value variable represents the item itself. In this example, we use the **enumerate()** function to iterate over a list of fruits and their corresponding index values, which are printed out in the loop. |
| fruits = ["apple", "banana", "cherry"]for i, fruit in enumerate(fruits):print(f"{i}: {fruit}") # Output:# 0: apple# 1: banana# 2: cherry |
| Nested **for** loop | for variable1 in sequence1:for variable2 in sequence2:# block of code to be executed | Nested **for** loops are used when we need to iterate over multiple sequences at the same time. In this example, each item in sequence1 is paired with every item in sequence2, and the block of code is executed for each pair. In this example, we use nested **for** loops to print all possible combinations of **i** and **j** values, where **i** ranges from 0 to 1 and **j** ranges from 0 to 1. |
| for i in range(2):for j in range(2):print(f"i = {i}, j = {j}") # Output :# i = 0, j = 0# i = 0, j = 1# i = 1, j = 0# i = 1, j = 1 |
| for loop with **zip()**function | for variable1, variable2 in zip(sequence1, sequence2):# block of code to be executed for each pair of items in the sequences | The **zip()** function is used to iterate over two or more sequences at the same time, pairing up the corresponding items from each sequence. The loop iterates over each pair of items, with **variable1** representing the item from **sequence1** and **variable2** representing the item from **sequence2**. In the example, we use the **zip()** function to iterate over two lists of fruits and colors, pairing each fruit with its corresponding color in the loop block. |
| fruits = ["apple", "banana", "cherry"]colors = ["red", "yellow", "red"]for fruit, color in zip(fruits, colors):print(f"The {fruit} is {color}.") # Output:# The apple is red.# The banana is yellow.# The cherry is red. |

### 2.2.1.2 The use of range()  method:

The range() method is used to generate a sequence of numbers within a given range. It is a built-in function in Python, which returns an iterable object that can be used to iterate over a sequence of numbers. Here's the full syntax for the range() method including all the different options we can use:

range(stop)

range(start, stop)

range(start, stop, step)

where:

*   Stop (Required): Specifies the upper limit of the sequence. The sequence will include all numbers up to, but not including, this value.
*   Start (Optional). Specifies the starting value of the sequence. If not specified, the sequence will start at 0.
*   Step (Optional): Specifies the step value of the sequence, i.e., the difference between each number in the sequence. If not specified, the step value is assumed to be 1.

Note: The range() function, when combined with a for loop, allows us to iterate over a sequence of numbers easily. It helps to control the number of loop iterations and perform actions a specific number of times. The range() function generates a sequence of numbers, which the for loop uses to execute the desired code repeatedly. It simplifies tasks like printing numbers, accessing list elements by index, or performing operations based on a specified range of values. Overall, the range() function enhances the flexibility and efficiency of for loops in Python. Here are some examples of how we could use each of these options:

# Generate a sequence of numbers from 0 to 4 using range(stop)

for i in range(5):

print(i)

# Output: 0 1 2 3 4

# Generate a sequence of numbers from 2 to 6 using range(start, stop)

for i in range(2, 7):

print(i)

# Output: 2 3 4 5 6

# Generate a sequence of even numbers from 0 to 8 range(start, stop, step)

for i in range(0, 10, 2):

print(i)

# Output: 0 2 4 6 8

Alternatively, we can convert the range object to a list and then use the reverse() method on the list. Also, If we want to iterate over a range in reverse order, we can do so by using a negative step value with the range() function, as I explained in my previous answer:

# Iterate over a range from 10 to 1 in reverse order

for i in range(10, 0, -1):

print(i)

# Output: 10 9 8 7 6 5 4 3 2 1

# Create a range object from 1 to 10

my_range = range(1, 11)

# Convert the range object to a list and reverse it

my_list = list(my_range)

my_list.reverse()

# Iterate over the reversed list

for i in my_list:

print(i)

# Output: 10 9 8 7 6 5 4 3 2 1

However, keep in mind that this method involves converting the range object to a list, which can be memory-intensive for large ranges.

## 2.2.2 The while loop

The while loop is a fundamental construct in Python that allows to execute a block of code repeatedly as long as a certain condition is true. It provides a way to create loops that continue until a specific condition is met. The syntax of the while loop is as follows:

while condition:

# code to be executed while condition is true

The condition is a boolean expression that is checked before each iteration of the loop. If the condition is true, the block of code inside the loop is executed. After the code is executed, the condition is checked again, and if it is still true, the code is executed again. This process continues until the condition becomes false. Here is an example of a while loop in Python:

count = 0

while count < 5:

print(count)

count += 1

In this example, the while loop executes as long as the count variable is less than 5\. Inside the loop, the current value of count is printed, and then count is incremented by 1\. This continues until count reaches 5, at which point the condition becomes false and the loop terminates. Here are some options summarized in the below table that are related to the while loop operator in Python:

| Case | Syntax + Example | Description |
| **while** loop with **break** statement | while True:# code to be executedif some_condition:break | The **break** statement is used to exit a **while** loop prematurely if a certain condition is met. In this example, the loop will continue to execute the block of code until **some_condition** is **true**, at which point the **break** statement is executed, and the loop terminates. We use the **break** statement to exit the **while** loop prematurely if **x** reaches the value of 3\. Without the **break** statement, the loop would continue to execute indefinitely. |
| x = 0while True:print(x)if x == 3:breakx += 1# Output : O 1 2 3 |
| **while** loop with **continue** statement | while condition:# code to be executedif some_condition:continue# more code to be executed if some_condition is false | The **continue** statement is used to skip over the rest of the loop block and start the next iteration of the loop. In this example, if **some_condition** is **true**, the code after the **continue** statement will be skipped, and the loop will start again from the beginning. We use the **continue** statement to skip over the value of **x** equal to 3 and continue executing the loop block for all other values of **x**. |
| x = 0while x < 4:x += 1if x == 3:continueprint(x) # Output: 1 2 4 |
| **while** loop with **else** statement | while condition:# code to be executed while condition is trueelse:# code to be executed when the loop condition becomes false | The **else** statement is used to execute code after the **while** loop block has finished executing. If the loop completes all iterations without encountering a **break** statement, the code in the else block will be executed. We use the **else** statement to print **Loop completed**. after the **while** loop finishes executing. If the loop is terminated early by a **break** statement, the **else** block will not be executed. |
| x = 0while x < 3:print(x)x += 1else:print("Loop completed.")  # Output:# 0# 1# 2# Loop completed. |
| **while** loop with **pass** statement: | while condition:pass | The **pass** keyword is a null operation in Python, meaning that it does nothing. In the example we use the **pass** keyword as a placeholder inside the **while** loop block, allowing the loop structure to be defined without yet knowing what code to put inside it. In this case, the loop will continue to execute as long as **x < 5**, but no code will be executed inside the loop block because pass does nothing. This is often used as a temporary placeholder when defining a loop, allowing us to write the loop's structure without yet knowing what code to put inside it. |
| x = 0while x < 5:passx += 1 |
| Nested **while** loop | while condition:while inner_condition:# code to be executed while both conditions are true | The **while** loop can be nested inside another **while** loop to create more complex loops. In this case, the inner loop will continue to execute as long as both conditions are **true**. In the example we use nested **while** loops to print all possible combinations of **x** and **y** values, where **x** ranges from 0 to 2 and **y** ranges from 0 to 1. |
| x = 0while x < 2:y = 0while y < 2:print(f"x = {x}, y = {y}")y += 1x += 1# Output :# x = 0, y = 0# x = 0, y = 1# x = 1, y = 0# x = 1, y = 1 |
| **while** infinite loop | while True:# code to be executed indefinitely | Infinite loops are used to repeatedly execute code indefinitely. In this example, the loop will continue to execute the block of code inside it indefinitely, until the program is interrupted or a **break** statement is executed. |
| while True:print("This loop will execute indefinitely.") |

The for loop and while loop are both used to repeat a block of code multiple times, but they have some key differences:

*   Syntax: The syntax of the for loop is more concise and easier to read than the while loop. In a for loop, we simply loop over a sequence of values and execute a block of code for each item in the sequence. In a while loop, we need to explicitly initialize a variable, set a condition when the loop should stop, and increment the variable each time the loop is executed.
*   Control Flow: A for loop is used when we know in advance the number of times we need to repeat the block of code, and we have a fixed sequence of items to loop over. A while loop is used when we need to repeat the block of code until a certain condition is met, and we may not know in advance how many times the loop will be executed.
*   Risk of Infinite Loop: One risk with while loops is the potential for an infinite loop if the loop condition is not properly defined. This can cause the program to become stuck in an infinite loop, which can be difficult to diagnose and fix. With for loops, this risk is minimized because we are looping over a finite sequence of items.
*   Range of Applications: The for loop is commonly used for iterating over a range of values, such as a list or a tuple, and performing a certain operation for each item in the range. The while loop is commonly used for performing a repetitive operation until a certain condition is met, such as reading input from a user until they enter a valid value.

Note: In general, the choice between a for loop and a while loop depends on the specific use case and the problem we are trying to solve. Both types of loops have their own strengths and weaknesses and can be used effectively depending on the situation.

Even though the for loop is widely developed and used for most cases, but there are several cases where using a while loop can be more beneficial than a for loop. Here are a few examples:

1\. Reading input until a specific condition is met: If we need to repeatedly ask the user for input until a specific condition is met, a while loop is the most appropriate choice. For example, we could ask the user to enter a positive integer, and keep asking until they do so:

num = -1

while num < 0:

num = int(input("Enter a positive integer: "))

print("You entered:", num)

2\. Removing items from a list: If we need to remove items from a list based on a certain condition, a while loop can be more appropriate than a for loop. This is because the length of the list can change as we remove items, and using a for loop may result in skipping over some items or processing the same item multiple times. Here's an example:

lst = [1, 2, 3, 4, 5, 6]

i = 0

while i < len(lst):

if lst[i] % 2 == 0:

lst.pop(i)

else:

i += 1

print(lst) # Output: [1, 3, 5]

3\. Reading data from a file until a specific condition is met: If we need to read data from a file until we reach the end of the file or until we encounter a specific condition, a while loop is the most appropriate choice. Here's an example that reads lines from a file until it reaches the end of the file or until it encounters a line that starts with a certain prefix:

with open("file.txt", "r") as f:

line = f.readline()

while line != "" and not line.startswith("###"):

print(line.strip())

line = f.readline()

In general, a while loop is useful when we need to repeat a block of code until a specific condition is met, and the number of iterations is not known in advance or may change dynamically during execution.

# 2.3 List Comprehension

List comprehension is a powerful and useful tool for iterating over sequences in Python. It is a concise and efficient way of creating new lists by iterating over an existing list or other iterable objects such as strings, tuples, and sets. As an analogy, it’s like having a camera with a special lens that automatically captures the specific objects we want from a busy market. Instead of manually taking individual photos, we can specify conditions or filters to select and capture only the objects that meet r criteria.

Using list comprehension for iteration has several advantages:

*   **Concise code:** List comprehension allows us to write concise and readable code in a single line, rather than writing a loop over multiple lines.
*   **Efficiency:** List comprehension is generally more efficient than using a loop because it avoids the overhead of calling a function for each iteration.
*   **Readability:** List comprehension code is often easier to read and understand than a loop, especially for simple operations.
*   **Flexibility:** List comprehension can be used to perform a wide range of operations on sequences, including filtering, mapping, and combining.

However, list comprehension is not always the best option for iteration, especially for complex operations that require multiple lines of code. In such cases, using a traditional loop may be more readable and easier to maintain. The syntax for list Comprehension is as follows:

new_list = [expression for item in iterable if condition]

where:

*   new_list: The new list that will be created based on the expression and conditions given.
*   expression: The operation or value to be performed or assigned to each item in the iterable.
*   item: The current item in the iterable.
*   iterable: The original list or sequence of items to be iterated over.
*   condition (optional): A filter that is applied to each item in the iterable. Only items that satisfy the condition are included in the new list. This is an optional part of the syntax.

The figure below illustrates how to create a list comprehension with its main components as described by the list comprehension syntax.

![Image](images/image2.png)

Figure 1: Structure and declaration of List comprehension

List comprehension provides various approaches for effectively iterating over sequences and performing operations on their elements. Here are the different ways illustrated by examples to use List Comprehension for iterating over sequences:

## 2.3.1 Using a simple or nested loop expression

In this section, we present examples of using List comprehension with simple and nested loop expressions:

Simple loop Expression:

Suppose we have a list of numbers from 1 to 5, and we want to create a new list that contains the square of each number. We can use list comprehension with a simple loop expression to achieve this as follows:

original_list = [1, 2, 3, 4, 5]

new_list = [num**2 for num in original_list]

print(new_list) # Output: [1, 4, 9, 16, 25]

In the above code, we iterate over the elements of the original_list using the num variable, and use the expression num**2 to calculate the square of each number. The resulting new_list contains the squares of the original numbers, which are [1, 4, 9, 16, 25].

Nested loop Expression:

Suppose we have two lists list1 and list2 containing the letters a, b, c and 1, 2, 3 respectively, and we want to create a new list that contains all possible combinations of pairs of elements from both lists. We can use list comprehension with a nested loop expression to achieve this as follows:

list1 = ['a', 'b', 'c']

list2 = ['1', '2', '3']

new_list = [(x, y) for x in list1 for y in list2]

print(new_list) # Output: [('a', '1'), ('a', '2'), ('a', '3'), ('b', '1'), ('b', '2'), ('b', '3'), ('c', '1'), ('c', '2'), ('c', '3')]

In the above code, we use list comprehension with a nested loop expression to iterate over the elements of both lists list1 and list2, and utilize the expression (x, y) to create a tuple of each pair of elements. The resulting new_list contains all possible combinations of pairs of elements from both lists.

## 2.3.2 Using ternary (i.e., conditional) Operator

The ternary operator is a shorthand conditional expression that allows us to write an if-else statement in a single line. To better grasp this concept, imagine we are deciding whether to go outside or stay inside based on the weather. we have a rule: if it's sunny, we'll go outside, but if it's rainy, we'll stay inside.

The ternary operator in programming is like a shortcut to make such decisions in one line of code. It's like a predictor that helps us decide what to do without writing lots of if-else statements. In Python, the syntax of the ternary operator is as follows:

expression_if_true if condition else expression_if_false

Within the list comprehension, we can use the ternary operator to filter elements based on a condition, and this by using either a simple if condition statement or a nested if condition statement.

Ternary operator: simple if

Suppose we have a list of numbers from 1 to 10, and we want to create a new list that contains only the even numbers. We can use the ternary operator in list comprehension to achieve this as follows:

original_list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

new_list = [num for num in original_list if num % 2 == 0]

print(new_list) # Output: [2, 4, 6, 8, 10]

In the above code, we iterate over the elements of the original_list using the num variable and use the ternary operator in the list comprehension to filter out the odd numbers. The condition num % 2 == 0 checks if the number is even, and if it is true, the expression num is added to the new list. If the condition is false, the expression is skipped and the iteration continues to the next element. The resulting new_list contains only the even numbers, which are [2, 4, 6, 8, 10]

Ternary operator: nested if

Suppose we have a list of numbers from 1 to 10, and we want to create a new list that contains only the even numbers that are also greater than 5\. We can use list comprehension with the ternary operator and nested if statements to achieve this as follows:

original_list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

new_list = [num for num in original_list if num % 2 == 0 if num > 5 else None]

print(new_list) # Output: [6, 8, 10]

In the above code, we use list comprehension with the ternary operator and nested if statements to filter the even numbers that are greater than 5 from the original_list. The expression num for num in original_list  is used to iterate over the elements of the original_list. The first conditional statement if  num % 2 == 0 checks if the current number is even. The second if statement if num > 5 checks if the current number is greater than 5\. If both conditions are true, then we include the number in the new_list. Otherwise, we include None. Finally, the resulting new_list contains only the even numbers that are greater than 5, which are [6, 8, 10].

## 2.3.3 List Comprehension vs for loop

In simple terms, think of for loops as a manual way of iterating over a sequence and performing operations, while list comprehension is like a shortcut that allows us to achieve the same results in a more concise and elegant way. List comprehension can often simplify our code and make it easier to understand, especially when the operations on the sequence are straightforward.

When using for loop with an if statement, the syntax is more verbose and requires multiple lines of code. Here's an example:

original_list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

new_list = []

for num in original_list:

if num % 2 == 0:

new_list.append(num)

print(new_list) # Output: [2, 4, 6, 8, 10]

In the above code, we use a traditional for loop and an if statement to filter the even numbers from the original_list, and append them to a new list. The resulting new_list contains only the even numbers, which are [2, 4, 6, 8, 10].

On the other hand, when using the ternary operator, the syntax is more concise and allows us to write the code in a single line. Here's an example:

original_list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

new_list = [num for num in original_list if num % 2 == 0]

print(new_list) # Output: [2, 4, 6, 8, 10]

In the above code, we use list comprehension with the ternary operator to filter the even numbers from the original_list. The resulting new_list contains only the even numbers, which are [2, 4, 6, 8, 10]. Overall, using the ternary operator in list comprehension can make the code more concise and readable, especially for simple filtering operations. However, for more complex operations or multiple conditions, using a traditional if statement may be more appropriate for readability and maintainability.

When list Comprehension is the most efficient way for iteration?

List comprehension is often the most efficient way to iterate over a sequence when we need to create a new list based on the elements of an existing list or sequence. This is because list comprehension is a concise and optimized way to create new lists using a single line of code. Here are some cases where list comprehension can be the most efficient way to iterate:

*   Filtering elements: If we need to filter elements from an existing list based on some condition, list comprehension can be more efficient than using a for loop and appending elements to a new list. This is because list comprehension filters elements as they are generated, avoiding the overhead of creating and appending elements to a new list in memory. For example:

# Using list comprehension to filter even numbers

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

evens = [x for x in numbers if x % 2 == 0]

print(evens) # Output: [2, 4, 6, 8, 10]

*   Transforming elements: If we need to transform elements from an existing list, list comprehension can be more efficient than using a for loop and appending transformed elements to a new list. This is because list comprehension applies the transformation as the elements are generated, avoiding the overhead of creating and appending transformed elements to a new list in memory. For example:

# Using list comprehension to square numbers

numbers = [1, 2, 3, 4, 5]

squares = [x**2 for x in numbers]

print(squares) # Output: [1, 4, 9, 16, 25]

*   Creating new sequences: If we need to create a new sequence based on elements from an existing sequence, list comprehension can be more efficient than using a for loop and appending elements to a new sequence. This is because list comprehension generates elements more efficiently using a single line of code, avoiding the overhead of creating and appending elements to a new sequence in memory. For example:

# Using list comprehension to create a list of tuples

names = ["Alice", "Bob", "Charlie"]

tuples = [(name, len(name)) for name in names]

print(tuples) # Output: [('Alice', 5), ('Bob', 3), ('Charlie', 7)]

Note : Overall, the choice between for loops and list comprehension depends on the complexity of the task and our preferences for code readability. For simple operations that can be expressed as a single line of code, list comprehension is usually preferred due to its simplicity and conciseness. For more complex tasks or when we need more control over the iteration process, a for loop might be more suitable.

# 2.4 Iteration and lazy evaluation

Imagine you are a student and you have a list of homework assignments to complete. You have two options for how to approach the work: lazy evaluation and eager evaluation. Lazy evaluation is like waiting until the last minute to start your homework. You know you have a list of assignments, but you don't actually start working on them until your teacher asks for them. This way, you are deferring the work until it's explicitly required. Eager evaluation, on the other hand, is like starting your homework as soon as you receive the assignment, even if it's not due for a few days. You want to get it done right away, regardless of when it is needed. In programming, the same concept applies to iteration. Lazy evaluation means delaying the execution of a task until it is absolutely necessary, just like waiting until the teacher asks for your completed homework. Eager evaluation means performing the task immediately, even if it is not needed right away. In this section, we explain this type of iteration in detail and provides examples.

## 2.4.1 Eager vs lazy evaluation

In Python, eager evaluation refers to evaluating an expression as soon as it is defined, while lazy evaluation refers to evaluating an expression only when it is needed. The choice between eager and lazy evaluation can affect performance, memory usage, and program behavior in different ways. Here are some cases where

each type of evaluation can be beneficial.

Eager evaluation is beneficial when:

*   The result of the computation is needed immediately, and there is no need to delay the evaluation.
*   The computation is small and simple, and the overhead of lazy evaluation would be too high.
*   The result is guaranteed to be finite, and there is no risk of an infinite loop or other runtime errors.

Let’s explore the following code example of an eager evaluation:

def double(x):

print(f"Doubling {x}")

return x * 2

numbers = [1, 2, 3, 4, 5]

doubled_numbers = []

for num in numbers:

doubled_num = double(num)

doubled_numbers.append(doubled_num)

print(doubled_numbers)

In this example, we have the same double() function that doubles a given number. We have a list of numbers [1, 2, 3, 4, 5], and we iterate over each number in the list using a for loop. Inside the loop, we call the double() function for each number and immediately compute the doubled value. We then store the doubled value in the doubled_numbers list using the append() method. As we run the code, we will see that the Doubling {x} messages are printed for each number before the result is stored in doubled_numbers. This indicates that eager evaluation is happening, where each expression is evaluated immediately. Finally, when we print the doubled_numbers list, we can see the computed results.

Note : Lazy evaluation is beneficial when:

*   The computation is expensive or time-consuming, and there is no need to perform it immediately.
*   The result is not needed until later in the program, or may not be needed at all.
*   The computation involves infinite or unpredictable data, and there is a risk of an infinite loop or other runtime errors.

Let’s explore the following code example of a lazy evaluation:

def double(x):

print(f"Doubling {x}")

return x * 2

numbers = [1, 2, 3, 4, 5]

doubled_numbers = map(double, numbers)

print("Map function called. Results not computed yet.")

for num in doubled_numbers:

print(num)

print("Map function completed.")

In this example, we define a double() function that simply doubles a given number. We have a list of numbers [1, 2, 3, 4, 5], and we apply the map() function to double each number in the list. When we run this code, we'll notice that the map() function is called. “Results not computed yet” message is printed before the double() function is actually called. This indicates that the map() function doesn't immediately evaluate the results.

The map() function returns an iterator, and we iterate over it using a for loop. As we request each value from the iterator, the double() function is called and the corresponding value is computed. We'll see the Doubling {x} messages printed as each value is computed. Finally, after we've iterated over all the values, the "Map function completed." message is printed. This shows that the map() function has completed its evaluation.

Another key difference between eager evaluation and lazy evaluation when iterating over sequences is that eager evaluation generates the entire sequence upfront before iterating over it, while lazy evaluation generates each element of the sequence on the fly as it is requested by the user. Eager evaluation is simple and works well for small sequences, while lazy evaluation is more memory-efficient and is useful for large or infinite sequences.

Let’s consider some other examples to understand this key difference. Suppose we have a list of numbers and we want to square each number and print the result. We can do this using a for loop and a list comprehension as follows:

# Eager Evaluation using a List Comprehension

numbers = [1, 2, 3, 4, 5]

squares = [n**2 for n in numbers]

for s in squares:

print(s)

The above code generates a new list of squared numbers using a list comprehension before iterating over the result and printing each element. This approach is considered as an eager evaluation because the entire list of squared numbers is generated before any elements are printed. Here is a step-by-step breakdown of what happens in the above code:

*   The list of numbers [1, 2, 3, 4, 5] is created and assigned to the variable numbers.
*   A new list of squared numbers is generated using a list comprehension. The list comprehension iterates over numbers, squares each number, and generates a new list of squared numbers. The new list is assigned to the variable squares.
*   The for loop iterates over the list squares and prints each element.

This approach is simple and works well for small lists, but it can be memory-intensive for large lists or infinite sequences. This is because it generates the entire list of squared numbers upfront and stores it in memory.

In contrast, we can use lazy evaluation to generate the squared numbers on-the-fly as we iterate over the list of numbers. We can use the map() function to generate an iterator that applies the square function to each element of the list. Here is an illustrative code example:

# Lazy Evaluation using map()

numbers = [1, 2, 3, 4, 5]

squares = map(lambda n: n**2, numbers)

for s in squares:

print(s)

The above code generates an iterator of squared numbers using the map() function before iterating over the result and printing each element. With this approach, each element of the iterator is generated on the fly as it is requested by the for loop. Here is a step-by-step breakdown of what happens in the above code:

*   The list of numbers [1, 2, 3, 4, 5] is created and assigned to the variable numbers.
*   A new iterator of squared numbers is generated using the map() function. The map() function takes two arguments: a function that squares its input, and an iterator of numbers. The map() function applies the square function to each element of the iterator and generates a new iterator of squared numbers. The new iterator is assigned to the variable squares.
*   The for loop iterates over the iterator squares and prints each element. The iterator generates each squared number on-the-fly as it is requested by the for loop.

The iteration using lazy approach is more memory-efficient because it generates each squared number on-the-fly as it is requested by the for loop. This is especially useful for large lists or infinite sequences where generating the entire list upfront would be impractical or impossible.

## 2.4.2 What is an Iterator?

Think of a list (a type of sequence) like a playlist of songs on your phone. You have complete control over this playlist. You can choose to play any song from the list at any time, you can skip songs, repeat a song, or even jump to the last song directly. This is similar to a list in Python, where you can directly access any element in the list using its index, no matter its position.

Now, consider a radio station as an iterator. When you tune in, a song is playing, but you can't skip to the next song, repeat the current song, or jump to the last song. You have to listen to the songs in the order the radio station plays them. The only control you have is to listen to the current song or wait for it to finish so the next song can play. This is how an iterator in Python works. It provides you with one element at a time, in a specific order, starting from the first element and going up to the last. You can't skip to a specific element directly. Once an element is used, it's done - you can't repeat it unless you create a new iterator. You get elements one at a time and only move forward.

An iterator is an object that produces a sequence of values one at a time, whereas a list is a collection of values that are stored in memory all at once. Iterators provide a more memory-efficient way of working with sequences, because they generate values on-the-fly as needed, rather than creating an entire list in memory all at once. This makes iterators particularly useful for working with large or infinite sequences. In addition, iterators can only be traversed once, whereas lists can be accessed multiple times. Once an iterator has been exhausted (i.e., all values have been generated), it cannot be used again, whereas a list can be accessed multiple times as needed. To illustrate the difference, consider the following code:

# Using an iterator

my_iterator = iter([1, 2, 3, 4, 5])

for i in my_iterator:

print(i) # Output: 1 2 3 4 5

# Using a list

my_list = [1, 2, 3, 4, 5]

for i in my_list:

print(i) # Output: 1 2 3 4 5

# Accessing an Iterator a second time

for i in my_iterator:

print(i) # no result

# Accessing a list multiple times

my_list = [1, 2, 3, 4, 5]

print(my_list) # Output: [1, 2, 3, 4, 5]

print(my_list) # Output: [1, 2, 3, 4, 5]

In the first example, we create an iterator from a list and then use it to generate values one at a time. In the second example, we simply iterate over the list directly. In the third example, we try to access the iterator a second time but we don’t obtain any result since it has been exhausted. In the contrary, in the last example third, we access the list another time. Below, is another simple example of how an iterator works:

r = range(3)

it = iter(r)

print(next(it)) # Output : 0

print(next(it)) # Output : 1

print(next(it)) # Output : 2

print(next(it)) # Output : StopIteration

As we can see, calling next() on the iterator generates the next value in the sequence, until it reaches the end and raises a StopIteration exception. This process of generating values on-the-fly as needed is called lazy evaluation, which is more memory-efficient and allows for the processing of infinitely long sequences. When an iterator is created, it stores the current state of the iteration, which includes any variables or data that are necessary to continue iterating over the sequence. For example, if we create an iterator for a list [1, 2, 3, 4], the iterator would start at the first element (1) and store the index of the next element to be returned, which is

1\. The iterator also stores the length of the list and any other information necessary to continue iterating over the list. The figure 2 illustrates the process of iteration using an iterator:

![A diagram of a function Description automatically generated](images/image.png)

Figure 2: The process of iterating over a sequence using an iterator

In addition to storing the current state of the iteration, an iterator also stores the rule for generating the next value. This rule is typically defined by the sequence being iterated over, and it determines how the next value is generated. For example, when iterating over a list, the rule might be to simply return the next element in

the list. When iterating over a generator, the rule might be to call the next yield statement. Here is an example of how an iterator creates the rule for generating the next value:

def my_range(start, end):

current = start

while current < end:

yield current

current += 1

# Create an iterator from the generator

my_iterator = my_range(0, 5)

# Get the next value from the iterator

print(next(my_iterator)) # Output: 0

# Get the next value from the iterator

print(next(my_iterator)) # Output: 1

A for loop can be used to iterate over a sequence without allocating memory for a new list. However, the key difference between iterating with a for loop and using an iterator is that a for loop loads the entire sequence into memory at once, whereas an iterator loads only one element at a time, making it a more memory-efficient choice for large datasets.

In contrast, an iterator loads only one element at a time, using the next() function to retrieve the next value in the sequence as needed. This allows the iterator to be more memory-efficient since only one element is loaded into memory at a time. The same principle applies to list comprehension as well. A list comprehension creates a new list by iterating over an iterable object and evaluating an expression for each element. However, unlike a for loop, a list comprehension creates the entire list in memory before returning it. So, if the iterable object is large, it can consume a lot of memory. On the other hand, if the iterable object is small, list comprehension can be a more concise and readable way to create a list.

## 2.4.3 Iteration using map() function

In simple terms, the map() function in Python is a useful tool that takes a list of items and a special rule (function) as input. It then applies this special rule to each item in the list and creates a new list with the results (see figure below).

![Image](images/image4.png)

Figure 3: Inputs and outputs of map() function

In the figure 3, the map() function takes a specific function f() as argument and applies it to each element of the iterable, and the results are collected and returned as a new iterable. To better grasp how this function works, think of the map() function as a special magic translator or language converter. We have a list of words written in one language (the iterable) and we want to translate each word into another language using a specific dictionary (the function) that provides translations. We have two different sets of dictionaries: one for English into French and another for English into Spanish. Each dictionary contains pairs of words, where the English word is associated with its corresponding French or Spanish translation. We now want to use the map() function to translate the word list from English into French and Spanish. So we pass the English word list and the appropriate dictionary (French or Spanish) to the map() function. The map() function then acts as a magic translator. It takes each English word (element) in the list, looks up its translation in the supplied dictionary (the function) and creates a new list containing the words translated into French or Spanish, depending on the dictionary used.

The syntax of the map() function for iteration is:

map(func, iter, ...)

Here, func is the function that will be applied to each element of the iterable, and iter is the sequence or the list of items that will be passed to the function. The three points ... indicates that we can pass one or more iterable arguments to map(), and the function should take as many arguments as there are iterables. The map() function returns a map object, which is an iterator that yields the results of applying the function to each element of the iterable(s). We can convert this map object to a list, tuple, or other iterable if needed. Here's an example of the map() syntax for doubling the values in a list:

numbers = [1, 2, 3, 4, 5]

doubled_numbers = map(lambda x: x * 2, numbers)

print(list(doubled_numbers)) # Output : [2, 4, 6, 8, 10]

In this example, the lambda function lambda x: x * 2 is applied to each element of the numbers list using map(), and the results are converted to a list using the list() function. Here are some examples of using map() to iterate over sequences in different ways:

*   Using map() with a function:

def square(x):

return x ** 2

numbers = [1, 2, 3, 4, 5]

squares = map(square, numbers)

print(list(squares)) # Output: [1, 4, 9, 16, 25]

Using **map()** with a lambda function:

numbers = [1, 2, 3, 4, 5]

squares = map(lambda x: x ** 2, numbers)

print(list(squares)) # Output: [1, 4, 9, 16, 25]

*   Using map() with multiple iterables and a function:

def add(x, y):

return x + y

numbers1 = [1, 2, 3]

numbers2 = [4, 5, 6]

sums = map(add, numbers1, numbers2)

print(list(sums)) # Output: [5, 7, 9]

In all these examples, map() is used to apply a function or method to each element of a sequence or multiple sequences, and the results are collected in a new iterable.

In terms of performance, map() can be more efficient than a for loop when we're applying a function to each element of a sequence, because map() uses C code under the hood which can be faster than Python's interpreted bytecode. However, this performance gain may be negligible for small datasets or simple functions.

Note: List comprehensions can also be very efficient for simple operations, and may be more readable than map() in some cases. Additionally, list comprehensions can often replace the need for a separate for loop and a temporary list, which can improve memory efficiency. That being said, the efficiency of any approach for iterating over sequences depends on the specific use case, the size of the dataset, and the complexity of the operation being performed. It is always a good idea to benchmark different approaches and choose the one that performs best for our specific situation.

The map()  function can be more efficient than a for  loop or list comprehension in certain use cases, such as:

*   When we're applying a built-in or library function to each element of a sequence, and the function is optimized for use with map(). For example, if we're applying the str() function to each element of a list, map(str, my_list) can be more efficient than [str(x) for x in my_list] or a for loop.
*   When we're applying a complex function to each element of a sequence, and the function is implemented in C or another compiled language. In this case, map() can be faster than a Python for loop or list comprehension, which executes the function in interpreted bytecode.
*   When we're applying a function that takes multiple arguments to each element of two or more sequences, and we want to avoid the overhead of a nested loop or a list comprehension. In this case, map() can take multiple iterables as input, and apply the function to the corresponding elements of each iterable.

Specifically, using map() can be more efficient than a list comprehension or a for loop because:

*   It avoids the overhead of creating a new list object in memory for the output. Instead, map() returns an iterator that generates the output values on-the-fly as they are needed. This can save memory and reduce the overall memory footprint of our program.
*   It can take advantage of any internal optimizations that are implemented in the built-in function. For example, the built-in str() function is optimized for performance and can handle a wide variety of input types efficiently. By using map(str, my_list) instead of [str(x) for x in my_list], we allow the interpreter to take advantage of these optimizations, which can make our code faster.

Note: That being said, it's important to note that the performance benefits of map() over a list comprehension or a for loop are generally small and may not be noticeable in most cases. In some cases, a list comprehension or a for loop may even be faster than map(), depending on the specific use case and the size of the input data. Therefore, it is always a good idea to test our code using different approaches and measure the performance to determine which approach is the most efficient for our particular use case.

# 2.5 Itertools module

The itertools module was designed to provide a set of efficient and memory-friendly functions for working with iterators and iterable objects in Python. It provides a lot of functionality that is not available with the basic for loop, list comprehension, or map functions. Here are some advantages of using itertools over other ways of iterating over sequences:

*   **Memory efficiency:** The itertools functions are designed to be memory efficient. They produce iterators that do not create new lists in memory, which can be particularly useful when working with large datasets.
*   **Laziness:** The itertools functions are lazy, which means that they only generate items on demand. This allows us to work with potentially infinite sequences, such as those generated by itertools.cycle, without running out of memory.
*   Functionality: The itertools module provides a wide range of functions that are not available with other ways of iterating over sequences. For example, itertools.permutations and itertools.combinations can be used to generate all possible permutations or combinations of a given sequence.
*   Performance: The itertools functions are optimized for performance. They are typically faster than equivalent implementations using for loops or list comprehensions, particularly when working with large datasets.

In summary, itertools provides a powerful set of functions for working with iterators and iterable objects in Python. While other ways of iterating over sequences may be suitable for simpler tasks, itertools provides more advanced functionality, memory efficiency, laziness, and performance.

## 2.5.1 Generating sequences using itertools functions

Here are some examples of the main functions for generating sequences using the itertools module:

Itertools Count function:

This function generates an infinite sequence of numbers, starting from the start value and incrementing by step for each element. Here's an example:

import itertools

for i in itertools.count(start=0, step=2):

print(i)

if i > 6:

break

# Output : 0 2 4 6 8

In this example, we're generating an infinite sequence of even numbers, starting from 0 and incrementing by 2 for each element. The loop breaks once we reach a value greater than 10\. Let’s consider a concrete example of using count() to generate IDs for database records :

When inserting records into a database, it's often useful to assign a unique ID to each record. We can use count() to generate a sequence of IDs starting from a specified number. Here's an example:

import itertools

# Start with ID 1000

id_generator = itertools.count(1000)

for record in records_to_insert:

# Assign the next ID from the generator

record['id'] = next(id_generator)

# Insert the record into the database

database.insert(record)

In this example, we're using itertools.count() to generate a sequence of IDs starting from 1000\. We assign the next ID from the generator to each record before inserting it into the database. Using count() in this way is more efficient than manually incrementing a counter variable because it's optimized for generating sequences of numbers, and we don't need to worry about keeping track of the current value ourselves.

Itertools cycle function:

This function generates an infinite sequence by cycling through the elements of the

given iterable. Here’s an example:

import itertools

colors = ['red', 'green', 'blue']

for color in itertools.cycle(colors):

print(color)

if color == 'green':

break

# Output : red green

In this example, we are generating an infinite sequence by cycling through the colors in the colors list. The loop breaks once we reach the color 'green'. Let’s consider a concrete example of using cycle() to generate to turn around a maximum value :

Suppose we want to generate a sequence of numbers, where the first number is 1, the second number is 2, the third number is 3, and so on, up to some maximum value. Once we reach the maximum value, we want to start over at 1 and continue the sequence again, repeating this pattern indefinitely. We could accomplish this using itertools.cycle() and a generator expression:

import itertools

max_value = 3

numbers = itertools.cycle(range(1, max_value+1))

for i in range(9):

print(next(numbers)) # Output : 1 2 3 1 2 3 1 2 3

As we can see, the itertools.cycle() function allows us to create an infinite iterator that cycles through the numbers 1 to 3, and the next() function is used to retrieve the next number in the sequence. This can be useful in many different scenarios, such as when we need to generate a repeating pattern of numbers or when we need to simulate a cyclic behavior in a system.

Itertools repeat function:

This function generates a sequence of elem values, repeated n times. Here's an example:

import itertools

repeated_numbers = itertools.repeat(7, times=3)

print(list(repeated_numbers)) # Output : [7, 7, 7]

In this example, we're generating a sequence of the number 7, repeated 3 times. Let’s consider a concrete example of using repeat() to initialize a two-dimensional list :

Suppose we want to create a list of lists, where each sublist has the same number of elements and all of the elements are initialized to a specific value. We can use itertools.repeat() to generate an iterator that produces the same value multiple times, and use a list comprehension to create the sublists:

import itertools

num_rows = 3

num_cols = 4

value = 0

my_list = [[x for x in itertools.repeat(value, num_cols)] for j in range(num_rows)]

print(my_list) # Output : [[0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]

As we can see, the itertools.repeat() function is used to generate an iterator that produces the value 0 multiple times, and a list comprehension is used to create the sublists. This can be useful in many different scenarios, such as when we need to initialize a multi-dimensional array with a known value or when we need to generate test data with a consistent value.

**Note:** using the itertools module to generate sequences is more efficient and flexible than writing custom code because it uses optimized algorithms that are specific to each task, works with any iterable, and generates values lazily, which means that it only generates the next value when it's needed. This can lead to significant memory and time savings, particularly for large datasets.

## 2.5.2 Filtering iterators

Filtering refers to the process of selectively choosing certain elements from a collection based on specific criteria or conditions. It allows us to narrow down a larger set of data to only include the elements that meet our desired criteria. Here are five different ways to filter an iterator using the itertools module in Python:

Using the itertools.filterfalse function: This function takes two arguments: a function that returns a boolean value (predicate) and an iterable to filter. It returns an iterator that yields only the elements of the input iterable for which the predicate function returns False. Here is an example:

import itertools

data = [1, 2, 3, 4, 5]

def is_odd(x):

return x % 2 == 1

result = itertools.filterfalse(is_odd, data)

print(list(result)) # Output: [2, 4]

In this example, we use itertools.filterfalse to filter the data iterable by the is_odd() function. Only the elements of data for which is_odd() returns False are included in the filtered iterable.

**Using a list comprehension with itertools :** A list comprehension can also be used to filter an iterator using the itertools module. Here’s an example:

import itertools

# Define an iterator

data = [1, 2, 3, 4, 5]

# Use a list comprehension to filter elements

filtered_data = (x for x in data if x % 2 == 1)

# Iterate over the filtered iterator

for item in filtered_data:

print(item)

In this example, we define an iterator called data that contains the numbers 1 through 5\. We then use a list comprehension to create a new iterator called filtered_data that contains only the odd numbers from data. The list comprehension uses a conditional expression to filter out even numbers. Finally, we iterate over the filtered_data iterator and print each element.

**Using a list comprehension with itertools:** A list comprehension can also be used to filter an iterator using the itertools module. Here’s an example:

import itertools

# Define an iterator

data = [1, 2, 3, 4, 5]

# Use a list comprehension to filter elements

filtered_data = (x for x in data if x % 2 == 1)

# Iterate over the filtered iterator

for item in filtered_data:

print(item)

In this example, we define an iterator called data that contains the numbers 1 through 5\. We then use a list comprehension to create a new iterator called filtered_data that contains only the odd numbers from the data. The list comprehension uses a conditional expression to filter out even numbers. Finally, we iterate over the filtered_data iterator and print each element.

Using itertools.chain() and itertools.filterfalse() :  The itertools.chain() function can be used to combine multiple iterators into a single iterator. Here’s an example that uses itertools.chain() and itertools.filterfalse() to filter an iterator

import itertools

list1 = [1, 2, 3]

list2 = [-2, -1, 0, 1, 2, 3, 4, 5, 6]

list3 = [4, 5, 6, 7, 8, 9]

def is_negative(x):

return x < 0

def is_odd(x):

return x % 2 == 1

result = list(itertools.filterfalse(is_negative, itertools.chain(list1, list2, list3)))

result = list(itertools.filterfalse(is_odd, result))

print(result) # Output : [2, 0, 2, 4, 6, 4, 6, 8]

In this example, we have three lists (list1, list2, and list3) that we want to filter. We first use itertools.chain() to combine the lists into a single iterable, which we then pass to itertools.filterfalse() to remove negative numbers. Then, we use itertools.filterfalse() again to remove odd numbers from the filtered iterable. Finally, the resulting iterator is converted to a list and printed.

Using itertools.compress(): This function can be used to filter an iterator based on a corresponding boolean mask. It takes two arguments: an iterable to filter and a sequence of boolean values (selectors) that determine which elements to include in the filtered iterable. The compress() function returns an iterator that yields only the elements of the input iterable for which the corresponding selector is true. Here’s an example

import itertools

# Define an iterator

data = [1, 2, 3, 4, 5]

# Define a Boolean mask

mask = [True, False, True, False, True]

# Use compress() to create a filtered iterator

filtered_data = itertools.compress(data, mask)

# Iterate over the filtered iterator

for item in filtered_data:

print(item)

In this example, we define an iterator called data that contains the numbers 1 through 5\. We also define a boolean mask that corresponds to data. The mask list contains True values for the odd numbers and False values for the even numbers. We then use the itertools.compress() function to create a new iterator called filtered_data that contains only the odd numbers from data. The compress() function uses the mask list to select the elements of data that correspond to True values in the mask. Finally, we iterate over the filtered_data iterator and print each element.

Using itertools.takewhile(): The function can be used to filter an iterator based on a condition that is true for the first elements of the iterator. It takes two arguments: a function and an iterable. It returns an iterator that yields items from the iterable as long as the function returns True. Here's an example:

import itertools

numbers = [1, 3, 5, 7, 2, 4, 6, 8]

def less_than_six(x):

return x < 6

result = list(itertools.takewhile(less_than_six, numbers))

print(result) # Output : [1, 3, 5]

In this example, the less_than_six() function returns True for any number less than 6\. The itertools.takewhile()  function is called with less_than_six and numbers as arguments, which means it will return an iterator that yields items from numbers as long as less_than_six returns True. In this case, the iterator will yield 1, 3, and 5, but will stop at 7 because less_than_six(7) returns False. The result is then converted to a list and printed.

## 2.5.3 Transforming an Iterator

The itertools module provides various functions that can be used for transforming iterators, allowing us to create new iterators that are based on the original iterators. Here are some examples of how we can use itertools for transforming iterators:

Using itertools.chain.from_iterable(): This function combines multiple iterables into a single iterable. It takes an iterable of iterables as its argument and returns an iterator that yields the elements of each iterable in sequence. Here is an example:

import itertools

data = [[1, 2, 3], [4, 5], [6, 7, 8, 9]]

result = itertools.chain.from_iterable(data)

print(list(result)) # Output: [1, 2, 3, 4, 5, 6, 7, 8, 9]

In this example, we use chain.from_iterable() to transform the data iterable by combining the inner iterables into a single iterable that yields all the elements of each iterable in sequence.

**itertools.starmap():** Applies a function to each tuple of arguments in an iterator.

import itertools

def add(x, y):

return x + y

data = [(1, 2), (3, 4), (5, 6)]

result = itertools.starmap(add, data)

print(list(result)) # Output: [3, 7, 11]

The itertools.starmap() function is used to apply the add function to each tuple in the data list. The starmap() function takes a function and an iterable (in this case, data), and it unpacks each tuple in the iterable as separate arguments when calling the function. In this code, starmap(add, data) applies the add function to each tuple in data, resulting in a generator object called result. To obtain the actual values, the list() function is used to convert the generator object result into a list.

## 2.5.4 Slicing an iterator

Slicing an iterator means taking a smaller portion or a specific range of elements from a sequence as we iterate through it. It's like cutting a cake into smaller pieces and only working with the piece we want at a time. Slicing allows us to focus on a particular section of the sequence, making it easier to analyze or modify specific parts of the data. The main function used for this purpose is itertools.islice(). This function returns a slice of an iterator, starting at the specified start index and ending at the specified stop index. Here is an example:

import itertools

data = [1, 2, 3, 4, 5]

result = itertools.islice(data, 2, 4)

print(list(result)) # Output: [3, 4]

In this example, we use islice() to create a new iterator that yields a slice of the data iterable, starting at index 2 and ending at index 4 (exclusive). The function **islice()** is useful when we want to process only a portion of an iterator without creating a new list or a new iterator. This is especially useful when working with large or infinite iterators that we don't want to load entirely into memory. We can work with complex **itertools.islice()** by using multiple arguments for the **start**, **stop**, and **step** parameters. Here's an example that shows how to use **islice()** to extract a submatrix from a matrix:

import itertools

matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# Extract a 2x2 submatrix starting at (0, 1)

result = itertools.islice((itertools.islice(row, 1, 3) for row in matrix), 2)

# Convert the result to a list

submatrix = [list(row) for row in result]

print(submatrix) # Output: [[2, 3], [5, 6]]

In this example, we have a matrix of numbers represented as a list of lists. We want to extract a submatrix that starts at row 0, column 1, and has a size of 2x2\. In this code, we are using **itertools.islice()** twice: first, the inner **itertools.islice()** is used to extract a slice of each row that starts at index 1 and ends at index 3 (exclusive). This gives us a sequence of 2-element tuples: (2, 3) and (5, 6). Then, the outer **itertools.islice()** is used to extract the first two elements from the sequence of 2-element tuples. This gives us an iterator that yields the tuples (2, 3) and (5, 6). Finally, we convert the iterator to a list by iterating over it using a list comprehension. This gives us the expected output: [[2, 3], [5, 6]].

**Note:** Both **itertools.islice()** and NumPy array slicing may they look similar but each one is appropriate for specific cases of usage. For instance, NumPy is optimized for numerical computations and provides many built-in functions and operations that make working with numerical data more efficient and easier. NumPy arrays are stored in contiguous blocks of memory, which allows for fast operations on the entire array or subsets of the array. However, consider a scenario where we have a large file containing lines of text, and we need to extract a specific range of lines from the file. Using NumPy array slicing may not be appropriate in this case, since the entire file would need to be loaded into memory as a NumPy array before any slicing could be done.

Using **itertools.islice()** to extract a range of lines from the file one at a time can be more memory-efficient and allow us to work with files that are too large to fit into memory. **itertools.islice()** works by taking an iterable object and returning an iterator that produces a slice of that iterable. The key advantage of **itertools.islice()** over other slicing methods is that it does not need to load the entire iterable into memory at once, and instead processes it on-the-fly. When used with a file object, **itertools.islice()** can be used to read a specific range of lines from the file one at a time, without having to read the entire file into memory. Here's an example:

import itertools

# Open the file

with open('example.txt', 'r') as f:

# Use itertools.islice to extract lines 5-10 from the file

lines = itertools.islice(f, 4, 10)

# Iterate over the selected lines

for line in lines:

print(line)

In this example, **itertools.islice()** takes the file object f and produces an iterator that starts at line 5 (since Python uses 0-based indexing, we use 4 as the starting index) and stops at line 10\. The **for** loop then iterates over the selected lines one at a time, without loading the entire file into memory. By using **itertools.islice()** in this way, we can process large files without running out of memory, or extract specific ranges of lines from a file without having to read the entire file into memory.

## 2.5.5 Grouping items with itertools module

Grouping items refers to the process of organizing or categorizing elements based on certain criteria or properties. It's like sorting a collection of objects into different boxes based on their similarities. By grouping items together, we can easily access or process them as a collective unit, making it more efficient to work with related data. The function that is used for this purpose is itertools.groupby(). It is a Python function that is part of the itertools module in the standard library. It is a powerful tool for grouping data based on common keys or properties. The syntax for itertools.groupby() is:

itertools.groupby(iterable, key=None)

The iterable parameter is the collection of items to group. It can be any iterable object, such as a list, tuple, or generator. The key parameter is an optional function that is used to extract a key from each item in the iterable. By default, key is None, which means that the items themselves are used as the keys.groupby() returns an iterator that produces pairs of keys and groups. Each group is itself an iterator that produces the items in the group. The groups are produced in order based on the keys.

There are different grouping startegies using groupby() function :

*   Grouping only by the value: It involves gathering together items that share the same value into a group or category.

import itertools

# Define a list of numbers

numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]

# Use groupby to group the numbers by value

grouped_numbers = itertools.groupby(numbers)

# Iterate over the groups and print them

for key, group in grouped_numbers:

print(key, list(group)) # Output :

# 1 [1]

# 2 [2, 2]

# 3 [3, 3, 3]

# 4 [4, 4, 4, 4]

As we can see, the groupby() function has grouped the numbers together based on their value, and produced an iterator of pairs where each pair consists of a key (the number itself) and a group (an iterator over the occurrences of the number in the original list).

*   Grouping by key function: Grouping related items together in an iterable based on a key function. Here's an example:

import itertools

data = [(1, 'A'), (2, 'A'), (3, 'B'), (4, 'C'), (5, 'C'), (6, 'C')]

groups = itertools.groupby(data, lambda x: x[1])

for key, group in groups:

print(key, list(group)) # Output :

# A [(1, 'A'), (2, 'A')]

# B [(3, 'B')]

# C [(4, 'C'), (5, 'C'), (6, 'C')]

In this example, we have a list of tuples, each representing a data point with a numeric value and a category represented by a letter. We want to group the data points together based on their category. To do this, we use itertools.groupby() and pass in the data and a key function that extracts the category from each data point. This key function takes a single argument, a data point, and returns the category. The itertools.groupby() function returns an iterator that produces pairs of the form (key, group) where key is the category and the group is an iterator over all the data points that belong to that category.

*   Grouping using custom equation function: Suppose we have a list of names and we want to group them based on the first letter of the name, but we want to treat both uppercase and lowercase letters as equivalent. Here's how we can do that with itertools.groupby() and a custom equality function:

import itertools

def case_insensitive_equal(a, b):

return a.lower() == b.lower()

names = ["Alice", "bob", "Charlie", "Eve"]

# group the names by the first letter, ignoring case

groups = itertools.groupby(sorted(names), key=lambda name: name[0])

for letter, group in groups:

# print the letter and the list of names starting with that letter

print(f"{letter}: {[name for name in group]}") # Output :

# A: ['Alice']

# C: ['Charlie']

# E: ['Eve']

# b: ['bob']

In this example, we define a custom equality function case_insensitive_equal() that takes two strings a and b, and returns true if they are equal, ignoring the case. We then create a list of names and sort them, and use itertools.groupby() to group the names based on the first letter of each name, using a lambda function as the key function. Finally, we iterate over the groups and print out each letter and the list of names that start with that letter.

Let's take another useful example. Suppose we have a list of strings that represent dates in the format "yyyy-mm-dd", and we want to group them by month and year, ignoring the day. Here's how we can perform that with itertools.groupby() and a custom equality function:

import itertools

def ignore_day(date_str):

return date_str[:-2]

dates = ["2021-01-01", "2021-01-15", "2021-02-03", "2022-01-01"]

# group the dates by month and year, ignoring the day

groups = itertools.groupby(sorted(dates), key=lambda date_str: ignore_day(date_str))

for month_year, group in groups:

# print the month/year and the list of dates in that month/year

print(f"{month_year}: {[date_str for date_str in group]}") # Output :

# 2021-01-: ['2021-01-01', '2021-01-15']

# 2021-02-: ['2021-02-03']

# 2022-01-: ['2022-01-01']

In this example, we define a custom equality function ignore_day() that takes a date string in the format "yyyy-mm-dd" and returns the string without the last two characters (i.e., the day). We then create a list of date strings and sort them, and use itertools.groupby() to group the dates by month and year, using a lambda function with ignore_day() as the key function. Finally, we iterate over the groups and print out each month/year and the list of dates that fall within that month/year.

## 2.5.6 Generating combinations and permutations

Combinations are all possible ways of selecting a specified number of items from a larger set, without regard to order. For example, if we have a set of three items (A, B, C) and we want to find all the combinations of two items, the combinations would be: AB, AC, and BC. Note that the order of the items in each combination does not matter. Permutations, on the other hand, are all possible ways of arranging a set of items in a specific order. For example, if we have the same set of three items (A, B, C) and we want to find all the permutations of two items, the permutations would be: AB, AC, BA, BC, CA, and CB. Note that the order of the items in each permutation matters. Another way to think about the difference is that combinations are "selections" while permutations are "arrangements”. Combinations involve selecting a subset of items without regard to order, while permutations involve arranging the items in a specific order. Here's an example to illustrate the difference between combinations and permutations using the itertools library:

import itertools

# Example set of items

items = ['A', 'B', 'C']

# All combinations of 2 items

combinations = list(itertools.combinations(items, 2))

print("Combinations:", combinations)

# All permutations of 2 items

permutations = list(itertools.permutations(items, 2))

print("Permutations:", permutations) # Output :

# Combinations: [('A', 'B'), ('A', 'C'), ('B', 'C')]

# Permutations: [('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')]

The code uses the itertools module to generate combinations and permutations from a list of items. The combinations are created using itertools.combinations(), and the permutations are created using itertools.permutations(). The results are stored in the combinations and permutations variables, respectively, and then printed.

# 2.6 Python Generator Expression

A Python generator expression is a compact and efficient way to create an iterator. It allows to define a sequence of values that are generated on the fly, as we need them, rather than creating and storing the entire sequence in memory. Think of a generator expression as a recipe for generating values. Instead of preparing a large batch of items in advance, it provides instructions for producing one item at a time. It's like having a magical machine that produces items on demand. When we use a generator expression, it creates an iterator that can be used to retrieve the values one by one. Each time we request the next value, the generator expression performs the necessary computations or operations and yields the result. The key benefit is that it saves memory because it doesn't need to store the entire sequence at once. Generator Expressions are similar to list comprehensions, but they create generator objects that produce values on-the-fly, saving memory and providing lazy evaluation of elements.

This is particularly useful when working with large or infinite sequences, where generating and storing all the values would be impractical or impossible. By using a generator expression, we can efficiently iterate over the sequence, retrieving only the values we need, when we need them. In Python, we can create a generator expression by enclosing it in parentheses and using a special syntax that defines how the values are generated. It's a concise and readable way to express complex computations or transformations in a sequence.

## 2.6.1 Main usage and examples

Here are some examples of how to use generator expressions to iterate over sequences:

*   **Filtering a sequence:**

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Using a for-loop with an if-statement

even_numbers = []

for n in numbers:

if n % 2 == 0:

even_numbers.append(n)

print(even_numbers) # Output: [2, 4, 6, 8]

# Using a generator expression with an if-clause

even_gen = (n for n in numbers if n % 2 == 0)

print(list(even_gen)) # Output: [2, 4, 6, 8]

In this example, we have a list of numbers called numbers, and we want to create a new list that contains only the even numbers from the original list. First, we use a for loop with an if statement to iterate over each number in the numbers list. If the number is even, we append it to a new list called even_numbers. Next, we use a generator expression with an if clause to achieve the same result in a more concise way. The generator expression generates a new sequence that contains only the elements from the numbers list that satisfy the condition of being even. This sequence is then converted to a list using the list() function and printed to the console, resulting in the same output as the for loop. Using a generator expression in this case allows us to filter the elements of the sequence without creating a temporary list. This can be useful when working with large sequences that would consume a lot of memory if we were to create a filtered list of all the elements in the sequence.

*   **Combining filtering and mapping of elements of a sequence:**

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Using a for-loop with an if-statement and a list comprehension

even_squared = [n**2 for n in numbers if n % 2 == 0]

print(even_squared) # Output: [4, 16, 36, 64]

# Using a generator expression with a filter and map operation

even_squared_gen = (n**2 for n in numbers if n % 2 == 0)

print(list(even_squared_gen)) # Output: [4, 16, 36, 64]

In this example, we have a list of numbers called numbers, and we want to create a new list that contains the squares of only the even numbers from the original list. First, we use a for loop with an if statement and a list comprehension to iterate over each number in the numbers list. If the number is even, we append its square to a new list called even_squared. Next, we use a generator expression with a filter and map operation to achieve the same result in a more concise way. The generator expression generates a new sequence that contains only the even numbers from the numbers list and then squares each element. This sequence is then converted to a list using the list() function and printed to the console, resulting in the same output as the for loop.

*   **Iterating over a nested sequence:**

matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# Using nested for-loops

flattened_list = []

for row in matrix:

for element in row:

flattened_list.append(element)

print(flattened_list) # Output: [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Using generator expression with nested loops

flattened_gen = (element for row in matrix for element in row)

print(list(flattened_gen)) # Output: [1, 2, 3, 4, 5, 6, 7, 8, 9]

In this example, we have a nested sequence called matrix that contains lists of numbers. The goal is to flatten the matrix into a single list that contains all of the numbers in the matrix. First, we use nested for loops to iterate over each row in the matrix and then iterate over each element in the row, appending each element to a new list called flattened_list. Next, we use a generator expression with nested loops to achieve the same result in a more concise way. The generator expression generates a new sequence of all the elements in the matrix by iterating over each row in the matrix and then iterating over each element in the row. This sequence is then converted to a list using the list() function and printed to the console, resulting in the same output as the nested for loops.

*   **Iterating over the sequence with the ternary operator:**

numbers = [1, 2, 3, 4, 5]

# Using a for-loop with a conditional statement

filtered_list = []

for n in numbers:

if n % 2 == 0:

filtered_list.append(n)

else:

filtered_list.append(-n)

print(filtered_list) # Output: [-1, 2, -3, 4, -5]

# Using a generator expression with a ternary operator

filtered_gen = (n if n % 2 == 0 else -n for n in numbers)

print(list(filtered_gen)) # Output: [-1, 2, -3, 4, -5]

In this example, we have a list of numbers called numbers, and we want to create a new list that contains the same numbers but with the negative sign for odd numbers. First, we use a for loop with a conditional statement to iterate over each number in the numbers list. If the number is even, we append it to a new list called filtered_list. Otherwise, we append the negation of the number to the list. Next, we use a generator expression with a ternary operator to achieve the same result in a more concise way. The generator expression generates a new sequence that put a minus sign for the even numbers and leaves the odd numbers unchanged. This sequence is then converted to a list using the list() function and printed to the console, resulting in the same output as the for loop.

*   **Grouping elements of a sequence:**

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Using a for-loop and a dictionary

groups = {}

for n in numbers:

key = n % 3

if key not in groups:

groups[key] = []

groups[key].append(n)

print(groups) # Output: {1: [1, 4, 7], 2: [2, 5, 8], 0: [3, 6, 9]}

# Using a generator expression with a groupby function from itertools

from itertools import groupby

key_func = lambda n: n % 3

groups_gen = {key: list(group) for key, group in groupby(sorted(numbers, key=key_func), key_func)}

print(groups_gen) # Output: {0: [3, 6, 9], 1: [1, 4, 7], 2: [2, 5, 8]}

In this example, we have a list of numbers called numbers, and we want to group them into sublists based on their modulo 3 value. First, we use a for loop and a dictionary to iterate over each number in the numbers list. For each number, we calculate its modulo 3 value and use it as a key in a dictionary called groups. If the key does not exist in the dictionary, we create an empty list as its value. We then append the number to the list corresponding to its key in the groups dictionary. Next, we use a generator expression with a groupby() function from the itertools module to achieve the same result in a more concise way. The generator expression first sorts the numbers list based on their modulo 3 value using the sorted() function with a key function key_func. The groupby() function then groups the sorted numbers based on their key value, and the resulting iterator is converted to a dictionary using a dictionary comprehension.

## 2.6.2 Difference between generation expression and itertool functions

Generator expressions and itertools are both powerful tools for iterating over sequences in Python, but they have some key differences. Here are some of the main differences between using generator expressions and itertools:

*   Memory usage: Generator expressions are more memory-efficient than itertools, as they generate elements on-the-fly instead of creating a new list or sequence. This can be especially useful when working with large sequences that would consume a lot of memory if we were to create a filtered or mapped list of all the elements in the sequence. In fact, all of the functions in itertools return lazy iterators that generate elements on-the-fly instead of creating a new list or sequence. However, there is still a difference in memory usage between generator expressions and itertools. Generator expressions use less memory because they don't create an intermediate iterator object like itertools does. For example, let's say we want to iterate over a large sequence and filter out some elements using either a generator expression or the filter() function from itertools:

numbers = range(1000000)

# Using a generator expression to filter out even numbers

filtered_numbers_gen = (n for n in numbers if n % 2 == 0)

# Using the filter() function from itertools to filter out even numbers

filtered_numbers_it = filter(lambda n: n % 2 == 0, numbers)

In this case, both filtered_numbers_gen and filtered_numbers_it are lazy iterators that generate only the even numbers in the original sequence. However, the filter() function from itertools creates an intermediate iterator object that consumes additional memory, whereas the generator expression does not. So, when working with very large sequences, using a generator expression can be more memory-efficient than using itertools.

*   **Flexibility:** Generator expressions are more flexible than itertools, as they can be combined with other Python features such as list comprehensions, conditionals, and ternary operators to create complex sequences that suit our specific needs. In contrast, itertools provides a fixed set of functions that are useful for common iteration tasks, but may not be sufficient for more specialized use cases.
*   Speed: In some cases, itertools may be faster than generator expressions due to its use of highly optimized C code. However, this speed advantage may be minimal or negligible depending on the specific use case.
*   **Ease of use:** Generator expressions are generally easier to use than itertools, as they have a simpler syntax and are easier to read and understand. In contrast, itertools may require some additional knowledge and understanding of functional programming concepts such as generators, iterators, and higher-order functions.

# 2.7 Summary

In conclusion, grasping the concepts and tools related to loops and iteration in Python is crucial for achieving effective and efficient programming. Here are the key points we have learned in this chapter:

*   The for and while loops allow us to repeat a block of code multiple times, either for a specific number of iterations or until a certain condition is met. They provide us with control over the flow of execution and enable us to automate repetitive tasks.
*   List comprehension is a powerful technique that simplifies the creation of lists by combining looping and conditionals into a concise and readable syntax. It allows us to create new lists by iterating over existing sequences and applying transformations or filtering elements based on certain conditions.
*   Lazy evaluation is a programming paradigm that focuses on deferring computation until the result is actually needed. It contrasts with eager evaluation, where expressions are evaluated immediately. It can save memory and improve performance by only computing values as they are required.
*   Tools for lazy evaluation, such as the map() function, itertools, and generators, provide additional flexibility and efficiency in handling large or infinite sequences of data. The map() function allows us to apply a specific operation to each element in a sequence, returning a new sequence of transformed values. The itertools module provides various tools for working with iterators and creating efficient looping constructs. Generators are a powerful tool for lazy evaluation, allowing us to define functions that can generate a sequence of values on the fly, as they are needed.

By using these concepts and tools, programmers can write more concise and efficient code, handle large datasets or infinite sequences effectively, and optimize memory usage. Understanding the differences between lazy and eager evaluation and having a grasp of the various tools available will empower developers to solve complex problems and improve the performance of their Python programs.

CHAPTER 3

Dictionaries

CONTENTS

[3.1 Introduction           45](#index_split_007.html_id_Toc141626170)

[3.2 Create and initialize a dictionary in Python           45](#index_split_007.html_id_Toc141626171)

[3.2.1 Initialize a Python dictionary           45](#index_split_007.html_id_Toc141626172)

[3.2.2 Iterate over a Python dictionary           46](#index_split_007.html_id_Toc141626173)

[3.3 Python dictionary operations           47](#index_split_007.html_id_Toc141626174)

[3.3.1 Accessing and retrieving data from dictionary           48](#index_split_007.html_id_Toc141626175)

[3.3.2 Modification operations of dictionary           49](#index_split_007.html_id_Toc141626176)

[3.3.3 Filter data from dictionary           50](#index_split_007.html_id_Toc141626177)

[3.4 Nested dictionary           51](#index_split_007.html_id_Toc141626178)

[3.4.1 Store multiple values for a single key in a Python dictionary:           53](#index_split_007.html_id_Toc141626179)

[3.4.1.1 Create and access a tree with nested dictionary           54](#index_split_007.html_id_Toc141626180)

[3.4.1.2 Create and access a graph with nested dictionary           55](#index_split_007.html_id_Toc141626181)

[3.4.2 Filter nested dictionary           55](#index_split_007.html_id_Toc141626182)

[3.5 Summary           57](#index_split_007.html_id_Toc141626183)

# 3.1 Introduction

It is a collection of key-value pairs, where each key is unique and associated with a corresponding value. Think of it as a way to store and retrieve information using a specific key. To understand this concept, imagine a physical dictionary where we look up a word (key) and find its definition (value). Similarly, in Python, we can use a dictionary to store and retrieve data using keys. The keys act as the ‘words" we search for, and the values are the "definitions" or data associated with those keys.

In Python, dictionaries are implemented as hash tables. A hash table is a data structure that stores key-value pairs, where the keys are hashed to indices in an underlying array. When a key is added to the dictionary, it is hashed to an index in the array using a hash function. The value associated with the key is then stored at that index. When a key is looked up in the dictionary, the same hash function is used to find its index in the array. If the key is present, its value is returned; if it is not present, an error is raised.

The implementation of dictionaries in Python provides fast lookups and efficient memory usage, as well as the ability to handle a large number of key-value pairs. The implementation also takes care of handling collisions, which occur when two keys hash to the same index in the array. In Python, collisions are resolved using chaining, where a linked list of key-value pairs is stored at each index in the array.

Overall, the implementation of dictionaries in Python provides a flexible and efficient way to store and access key-value pairs, making it a versatile and widely-used data structure.

Advantages of using dictionaries in Python over other data structures:

*   Fast Lookup: Lookups in a dictionary are very fast, as they use a hash table implementation. The time complexity of looking up a value in a dictionary is O(1) on average, which makes dictionaries well-suited for large datasets.
*   **Dynamic Size:** Dictionaries can grow or shrink dynamically, as needed. This means that we don't have to worry about pre-allocating a certain amount of space or resizing the data structure as the size of our dataset changes.
*   **Unordered**: Dictionaries are unordered, which means that we don't have to worry about maintaining a particular order when adding or removing elements. This can make dictionaries faster and more efficient than other data structures, such as lists or arrays, for certain use cases.
*   **Key-Value Pairs:** Dictionaries store key-value pairs, which makes them ideal for representing complex relationships between data elements. This is particularly useful in cases where we need to map one value to another or store multiple values for a single key.
*   **Flexibility:** Dictionaries are a very flexible data structure, and can be used to represent a wide range of data structures, including graphs, trees, and other complex data structures.

Overall, dictionaries are versatile and efficient data structure that is well-suited to many applications. They are particularly useful in cases where we need to perform fast lookups on large datasets or store complex relationships between data elements.

# 3.2 Create and initialize a dictionary in Python

Initializing and creating a Python dictionary refers to the process of defining and setting up a dictionary data structure. In simple terms, it means creating a dictionary variable and assigning values to it.

## 3.2.1 Initialize a Python dictionary

To initialize a dictionary, we use curly braces {} and separate key-value pairs using a colon (:). Each key-value pair represents an element in the dictionary, where the key is used to access the corresponding value. The following table  summarize the different ways to create and initialize a dictionary :

| Initialization | Code | Description |
| Using curly braces {} | d = {}d['key1'] = 'value1'd['key2'] = 'value2'print(d) # Output : {'key1': 'value1', 'key2': 'value2'} | This is the most common way to create an empty dictionary. We can then add key-value pairs to the dictionary using square brackets **[]**. |
| Using a dictionary literal | d = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'} | We can also create a dictionary with initial key-value pairs using a dictionary literal. |
| Using the dict constructor | d = dict(key1='value1', key2='value2', key3='value3') | We can create a dictionary using the **dict** constructor, which can take several arguments to create the initial key-value pairs. |
| Using a list of tuples | pairs = [('key1', 'value1'), ('key2', 'value2'), ('key3', 'value3')]d = dict(pairs) | We can also create a dictionary from a list of tuples, where each tuple contains a key-value pair. |
| Using a dictionary comprehension | keys = ['key1', 'key2', 'key3']values = ['value1', 'value2', 'value3']d = {key: value for key, value in zip(keys, values)} | We can also create a dictionary using dictionary comprehension, which is similar to list comprehension but generates a dictionary instead of a list. |

In general, the method we choose to initialize a dictionary will depend on the specific use case and the data we are working with. All of these methods can be used to create an initial key-value mapping for a dictionary in Python.

## 3.2.2 Iterate over a Python dictionary

Iterating over a Python dictionary involves looping through its keys, values, or key-value pairs. Here are several ways to iterate over a dictionary in Python:

| Iteration Method | Code | Description |
| Using the **items()** method | d = {'key1': 'value1', 'key2': 'value2'}for key, value in d.items():print(key, value) # Output :# key1 value1# key2 value2 | We can use the **items** method to get a list of the dictionary's key-value pairs, and then use a **for** loop to iterate over the pairs. |
| Using the **keys()** method | d = {'key1': 'value1', 'key2': 'value2'}for key in d.keys():print(key, d[key]) | We can use the **keys** method to get a list of the dictionary's keys, and then use a **for** loop to iterate over the keys. |
| Using the **values()** method | d = {'key1': 'value1', 'key2': 'value2'}for val in d.values():print(val) # Output :# value1# value2 | We can use **values()** method to enable iterating only over the values of the dictionary. |
| Using the **enumerate()** function | d = {'key1': 'value1', 'key2': 'value2'}for i, key in enumerate(d):print(i, key, d[key]) # Output :# 0 key1 value1# 1 key2 value2 | We can use the **enumerate** function to iterate over the keys in a dictionary. |
| Using a dictionary comprehension | d = {'key1': 2, 'key2': 12, 'key3': 5}new_d = {k.upper(): v * 2 for k, v in d.items()}print(new_d) # Output :# {'KEY1': 4, 'KEY2': 24, 'KEY3': 10} | For each key-value pair, we create a new key by converting the original key to uppercase using the **upper()** method. We are also creating a new value by multiplying the original value by 2\. Finally, we are using the curly braces **{}** and colon **:** to define the key-value pairs of the new dictionary, and the **for** loop to iterate over the items of the original dictionary. |

Note: The dictionary comprehension can be used to filter items from the original dictionary, create nested dictionaries, and perform other complex operations as well.

The most optimal way to iterate over a Python dictionary

It depends on the specific use case and what we want to do with the key-value pairs in the dictionary.

*   If we only need to access the values of a dictionary and don't care about the keys, then using the values() method is the most efficient way to iterate over the dictionary:

d = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}

for value in d.values():

print(value)

*   If we need both the keys and values, then using the items() method is the most efficient way to iterate over the dictionary:

d = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}

for key, value in d.items():

print(key, value)

Both the values() and items() methods return an iterable view of the dictionary, which is efficient and avoids the overhead of creating a list of key-value pairs before iterating over them.

*   If we need to modify the dictionary during iteration, it's generally recommended to iterate over a copy of the dictionary's keys instead of the dictionary itself:

d = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}

for key in list(d.keys()):

print(key, d[key])

if some_condition:

del d[key]

This is because iterating over the dictionary directly while modifying it can result in unpredictable behavior and raise an error in some cases.

Note: In Python, dictionaries are not inherently lazy iterable objects like generators or iterators. However, we can achieve lazy iteration over a dictionary by using the dict.items() method along with a generator expression.

Here's an example:

my_dict = {'a': 1, 'b': 2, 'c': 3}

lazy_iter = (item for item in my_dict.items())

# Iterate lazily over the dictionary

for key, value in lazy_iter:

print(key, value) # Output : a 1 b 2 c 3

In the above example, the dict.items() method returns a view object that represents the key-value pairs of the dictionary. By wrapping it inside a generator expression (item for item in my_dict.items()), we create a lazy iterable that produces the key-value pairs on-demand. This allows us to iterate over the dictionary lazily, processing one item at a time.

By using lazy iteration, we can potentially save memory and improve performance when dealing with large dictionaries, as we only fetch and process items as needed.

# 3.3 Python dictionary operations

A Python dictionary provides a number of operations that can be applied to the data structure. Here are some of the most commonly used operations:

## 3.3.1 Accessing and retrieving data from dictionary

Here are some of the most commonly used operations for accessing and retrieving data in Python dictionaries:

*   Accessing values by key: We can access the value of a specific key in a dictionary by using that key. If the key is not present in the dictionary, this will raise a KeyError.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Access the value of the "name" key

print(person["name"]) # Output: "John"

*   Using the get() method: The get() method allows us to retrieve the value of a key from a dictionary, but it will not raise a KeyError if the key is not present in the dictionary. Instead, it will return None (or a specified default value).

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Retrieve the value of the "name" key using get()

print(person.get("name")) # Output: "John"

# If the key is not present, get() returns None

print(person.get("country")) # Output: None

# We can specify a default value to be returned if the key is not present

print(person.get("country", "USA")) # Output: "USA"

*   Retrieving keys and values as lists: We can retrieve a list of all keys in a dictionary using the keys() method, and a list of all values using the values() method.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Get a list of all keys

print(list(person.keys())) # Output: ['name', 'age', 'city']

# Get a list of all values

print(list(person.values())) # Output: ['John', 30, 'New York']

*   Retrieving keys and values as tuples: We can retrieve a list of key-value pairs in the dictionary as tuples using the items() method.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Get a list of tuples containing key-value pairs

print(list(person.items())) # Output: [('name', 'John'), ('age', 30), ('city', 'New York')]

*   Checking if a key exists: We can check if a key is present in a dictionary using the in keyword.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Check if the "name" key exists

if "name" in person:

print("The 'name' key exists!")

else:

print("The 'name' key does not exist.")

# Check if the "country" key exists

if "country" in person:

print("The 'country' key exists!")

else:

print("The 'country' key does not exist.")

# Output :

# The 'name' key exists!

# The 'country' key does not exist.

## 3.3.2 Modification operations of dictionary

Modification operations of a dictionary in Python refer to the actions performed to add, update, or delete key-value pairs within a dictionary. Dictionaries are mutable data structures, which means their content can be modified after they are created. The table below summarize the common modification operations performed on dictionaries:

| Modification Method | Code |
| Adding or updating key-value pairs | # Creating an empty dictionarymy_dict = {}# Adding a new key-value pairmy_dict['name'] = 'Ahmed'print(my_dict) # Output : {'name': 'Ahmed'}# Updating an existing key-value pairmy_dict['name'] = 'Karim'print(my_dict) # Output : {'name': 'Karim'} |
| Removing a key-value pair | # Creating a dictionarymy_dict = {'name': 'John', 'age': 30}# Removing a key-value pairdel my_dict['age']print(my_dict) # Output : {'name': 'John'} |
| Merging dictionaries | # Creating two dictionariesdict1 = {'name': 'John'}dict2 = {'age': 30}# Merging the dictionariesdict1.update(dict2)print(dict1) # Output : {'name': 'John', 'age': 30} |
| Clearing a dictionary | # Creating a dictionarymy_dict = {'name': 'John', 'age': 30}# Clearing the dictionarymy_dict.clear()print(my_dict) # Output : {} |
| Copying a dictionary | # Creating a dictionarymy_dict = {'name': 'John', 'age': 30}# Copying the dictionarynew_dict = my_dict.copy()print(new_dict) # Output : {'name': 'John', 'age': 30} |

In addition to these modification operations, there are different ways to apply the operation of removal over a dictionary:

*   Using the pop() method: The pop() method removes and returns the value for a specified key. If the key is not present in the dictionary, this will raise a KeyError.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Remove and return the value for the "age" key

age = person.pop("age")

print(age) # Output: 30

# The "age" key is now removed from the dictionary

print(person) # Output: {"name": "John", "city": "New York"}

*   Using the popitem() method: The popitem() method removes and returns the last key-value pair in the dictionary. This is useful if we need to remove items from a dictionary in a last-in, first-out order.

# Define a dictionary

person = {"name": "John", "age": 30, "city": "New York"}

# Remove and return the last key-value pair in the dictionary

last_pair = person.popitem()

print(last_pair) # Output: ("city", "New York")

# The last key-value pair is now removed from the dictionary

print(person) # Output: {"name": "John", "age": 30}

*   Using the setdefault() method: The setdefault() method returns the value for a specified key in the dictionary. If the key is not present in the dictionary, it will add the key with a specified default value.

# Define a dictionary

person = {"name": "John", "age": 30}

# Get the value of the "city" key (which is not present)

city = person.setdefault("city", "New York")

print(city) # Output: "New York"

# The "city" key is now added to the dictionary

print(person) # Output: {"name": "John", "age": 30, "city": "New York"}

# Get the value of the "age" key (which is already present)

age = person.setdefault("age", 35)

print(age) # Output: 30

# The value of the "age" key is not changed

print(person) # Output: {"name": "John", "age": 30, "city": "New York"}

## 3.3.3 Filter data from dictionary

To filter data from a Python dictionary, we can use dictionary comprehension or the built-in filter() function. Here's an example of using dictionary comprehension to filter data from a dictionary:

Filtering by value

data = {"Alice": 25, "Bob": 30, "Charlie": 35, "Dave": 40}

# Filter the data to include only the keys with values less than 35

filtered_data = {k: v for k, v in data.items() if v < 35}

print(filtered_data) # Output : {'Alice': 25, 'Bob': 30}

In this example, we have dictionary data containing the ages of four people. We use dictionary comprehension to filter the data and create a new dictionary filtered_data that includes only the keys with values less than 35\. The resulting dictionary filtered_data contains the ages of Alice and Bob, but not Charlie or Dave.

Filtering by key:

Suppose we have a dictionary my_dict and we want to filter it to only include key-value pairs where the key starts with the letter 'a':

my_dict = {'apple': 3, 'banana': 7, 'apricot': 2, 'orange': 9}

filtered_dict = {k: v for k, v in my_dict.items() if k.startswith('a')}

print(filtered_dict) # Output : {'apple': 3, 'apricot': 2}

In this code, we use the startswith() method to check if the key starts with the letter "a". If it does, we include the key-value pair in the filtered_dict

Filtering by value type:

Suppose we have a dictionary my_dict that contains both strings and integers as values, and we want to filter it to only include key-value pairs where the value is an integer:

my_dict = {'a': 3, 'b': 'hello', 'c': 2, 'd': 'world'}

filtered_dict = {k: v for k, v in my_dict.items() if isinstance(v, int)}

print(filtered_dict) # Output : {'a': 3, 'c': 2}

In the code above, we use the isinstance() function to check if the value is an integer. If it is, we include the key-value pair in the filtered_dict.

Filtering by multiple conditions:

Suppose we have a dictionary my_dict that contains both strings and integers as values, and we want to filter it to only include key-value pairs where the value is an integer greater than 5:

my_dict = {'a': 3, 'b': 7, 'c': 'hello', 'd': 9}

filtered_dict = {k: v for k, v in my_dict.items() if isinstance(v, int) and v > 5}

print(filtered_dict) # Output : {'b': 7, 'd': 9}

In this code, we use the isinstance() function to check if the value is an integer, and we use the and operator to check if the value is also greater than 5\. If both conditions are true, we include the key-value pair in the filtered_dict. Alternatively, we can use the filter() function to achieve the same result:

data = {"Alice": 25, "Bob": 30, "Charlie": 35, "Dave": 40}

# Define a filtering function

def filter_func(key):

return data[key] < 35

# Use the filter() function to filter the keys

filtered_keys = filter(filter_func, data.keys())

# Create a new dictionary with the filtered keys and values

filtered_data = {key: data[key] for key in filtered_keys}

print(filtered_data) # Output : {'Alice': 25, 'Bob': 30}

In this code, we have a dictionary called data that stores information about people, where the keys are their names and the values are their ages. Next, we define a filtering function called filter_func. This function takes a key as input and checks if the corresponding value in the data dictionary is less than 35\. If the value is less than 35, the function returns True, indicating that the key should be included in the filtered output. We use the filter() function to apply the filter_func to each key in the data dictionary. This returns an iterable containing the keys that pass the filtering condition. Using a dictionary comprehension, we create a new dictionary called filtered_data. For each key in the filtered_keys iterable, we assign the corresponding value from the data dictionary to the filtered_data dictionary.

# 3.4 Nested dictionary

A nested dictionary is a dictionary that contains other dictionaries as values. It is a way of organizing and representing hierarchical data structures in Python. In simple terms, we can think of a nested dictionary as a collection of dictionaries, where each dictionary represents a specific category or sub-category of information. Each inner dictionary is associated with a unique key within the outer dictionary, forming a nested structure.

For example, imagine we have a dictionary called student_records that stores information about students. Each student has a unique ID, and for each ID, there is an inner dictionary containing details like name, age, and grade. The nested dictionary structure allows us to access and manipulate student information in a structured manner.

We can access values in a nested dictionary by using multiple keys, where the outer key accesses the inner dictionary, and the inner key accesses the desired value. This hierarchical structure provides a convenient way to organize and retrieve data in a nested manner. Nested dictionaries are useful when dealing with complex data structures or when we need to represent relationships between different sets of data. They allow for flexible and efficient data organization and manipulation, making them valuable for various programming tasks. Here's a generic example of a nested dictionary:

nested_dict = {

'first_level_key': {

'second_level_key': 'second_level_value',

'second_level_key_2': 'second_level_value_2'

},

'first_level_key_2': {

'second_level_key_3': 'second_level_value_3'

}

}

In this example, there are two levels of nesting. The outer dictionary has two keys (first_level_key and first_level_key_2), each of which maps to another dictionary. The inner dictionaries have two and one keys, respectively. To access values in a nested dictionary, we can use a sequence of keys separated by [] brackets. For example, to access the value 'second_level_value', we can use the following code:

value = nested_dict['first_level_key']['second_level_key']

To add a new key-value pair to a nested dictionary, we can use the same syntax as for a regular dictionary:

nested_dict['first_level_key']['new_second_level_key'] = 'new_second_level_value'

To delete a key-value pair from a nested dictionary, we can use the **del** statement:

del nested_dict['first_level_key']['second_level_key_2']

**Note**: Overall, the same techniques used for working with regular dictionaries can be used with nested dictionaries, but we need to pay attention to the nesting structure and use the appropriate keys for accessing values at different levels.

We can see also a concrete example of using nested dictionary:

# Define the student_records dictionary

student_records = {

"001": {"name": "Alice", "age": 18, "grade": "A"},

"002": {"name": "Bob", "age": 17, "grade": "B"},

"003": {"name": "Charlie", "age": 19, "grade": "A+"}

}

# Accessing student information

student_id = "002"

print("Student ID:", student_id) # Output : Student ID: 002

print("Name:", student_records[student_id]["name"]) # Output : Name: Bob

print("Age:", student_records[student_id]["age"]) # Output : Age: 17

print("Grade:", student_records[student_id]["grade"]) # Output : Grade: B

# Modifying student information

student_id = "001"

student_records[student_id]["grade"] = "B+"

print("Updated Grade:", student_records[student_id]["grade"]) # Output : Updated Grade: B+

# Adding a new student

student_id = "004"

student_records[student_id] = {"name": "Dave", "age": 20, "grade": "A"}

print("New student added:", student_records[student_id]) # Output :

# New student added: {'name': 'Dave', 'age': 20, 'grade': 'A'}

In this code, the student_records dictionary represents student information. Each student ID is associated with an inner dictionary that contains details like name, age, and grade. To access a specific student's information, we can use the student ID as the outer key and the desired field (name, age, or grade) as the inner key. The code demonstrates accessing and modifying information for a specific student. Additionally, the code showcases adding a new student to the student_records dictionary by assigning a new key-value pair, where the key is the student ID and the value is the inner dictionary containing the student's details.

The nested dictionary structure allows us to organize and manipulate student information in a structured manner, making it easier to work with and retrieve specific details for each student.

## 3.4.1 Store multiple values for a single key in a Python dictionary:

Store multiple values for a single key in a Python dictionary means that we can associate more than one value with a particular key in a dictionary. Normally, a dictionary allows us to store a single value for each key, but there are situations where we might need to associate multiple values with the same key. To accomplish this, we can use data structures like lists, sets, or tuples to store multiple values as the value associated with a single key in a dictionary. This allows us to group related values together under a common key, making it easier to access and manipulate the values collectively. Here are different ways to attach multiple values for a single key:

**1\. Using Lists:** We can store a list of values for each key in the dictionary. For example:

d = {}

d['a'] = [1, 2, 3]

d['b'] = [4, 5, 6]

**2\. Using Tuples:** We can also store a tuple of values for each key in the dictionary. For example:

d = {}

d['a'] = (1, 2, 3)

d['b'] = (4, 5, 6)

**3\. Using Dictionaries:** We can create a nested dictionary, where the value for each key is another dictionary with its own keys and values. For example:

d = {}

d['a'] = {'x': 1, 'y': 2, 'z': 3}

d['b'] = {'x': 4, 'y': 5, 'z': 6}

**Using Sets:** We can store a set of values for each key in the dictionary. For example:

d = {}

d['a'] = {1, 2, 3}

d['b'] = {4, 5, 6}

We can choose the approach that best fits our needs, depending on the type of values we want to store, and the operations we need to perform on those values.

![Lightbox](images/image-1.jpeg)

Figure 4: Example of storing multiple values for a single key in a dictionary

Here are examples of how to access a multi-valued dictionary where the values in the dictionary are lists:

grades = {

"Alice": [80, 85, 90],

"Bob": [75, 82, 78],

"Charlie": [92, 88, 95]

}

# Accessing the values for a single key

alice_scores = grades["Alice"]

print(alice_scores) # Output: [80, 85, 90]

# Accessing an individual value by index

first_score = alice_scores[0]

print(first_score) # Output: 80

# Iterating over the values for a key

for score in alice_scores:

print(score) # Output: 80 85 90

In this example, we access the values associated with the key "**Alice**" using **grades["Alice"]**, which returns the list [80, 85, 90]. We can then access individual values by their index, such as **alice_scores[0]** to retrieve the first score, which is 80\. Finally, we can iterate over the values using a loop to process each score individually. By accessing the values in this way, we can perform various operations on the collection of values for a specific key, such as calculations, comparisons, or any other manipulations we need to perform on the grouped values. Here's another example where the values in the dictionary are themselves nested dictionaries:

student_records = {

"Alice": {"age": 25, "grade": "A"},

"Bob": {"age": 30, "grade": "B"},

"Charlie": {"age": 35, "grade": "A"}

}

# Accessing the values for a single key

alice_info = student_records["Alice"]

print(alice_info) # Output: {'age': 25, 'grade': 'A'}

# Accessing individual values by key within the nested dictionary

alice_age = alice_info["age"]

alice_grade = alice_info["grade"]

print(alice_age) # Output: 25

print(alice_grade) # Output: A

# Iterating over the values for a key

for key, value in student_records.items():

print(key, value) # Output :

# Alice {'age': 25, 'grade': 'A'}

# Bob {'age': 30, 'grade': 'B'}

# Charlie {'age': 35, 'grade': 'A'}

In this example, the values in the **student_records** dictionary are nested dictionaries containing information about each student. To access the values for a specific key, such as **"Alice"**, we use **student_records["Alice"]**, which returns **{'age': 25, 'grade': 'A'}**. We can then access individual values within the nested dictionary using their respective keys, such as **alice_info["age"]** to retrieve the age of **"Alice"**, which is 25\. Similarly, we can iterate over the dictionary using a loop, and for each key-value pair, we can access both the key and the nested dictionary value. This allows us to process the nested dictionaries and retrieve specific information for each student.

### 3.4.1.1Create and access a tree with nested dictionary

To create a tree using nested dictionaries, each dictionary represents a node, and its keys represent attributes of the node, such as the value or label. The values of these keys can be either a simple value or another nested dictionary representing a child node. Here's a simplified example of creating and accessing a tree with nested dictionaries:

# create the tree

tree = {

'A': {

'B': {

'E': None,

'F': None

},

'C': {

'G': None

},

'D': None

}

}

# access the tree

print(tree['A']) # Output : {'B': {'E': None, 'F': None}, 'C': {'G': None}, 'D': None}

print(tree['A']['B']) # Output : {'E': None, 'F': None}

print(tree['A']['B']['E']) # Output : None

In this example, we first create the tree using a nested dictionary with the same structure as in the previous example. Then, we access the tree by using the keys in the dictionary to navigate through the tree. For example, tree['A'] returns the dictionary representing the root node, and tree['A']['B'] returns the dictionary representing the 'B' child of the root node. Finally, tree['A']['B']['E'] returns None because 'E' is a leaf node with no children.

### 3.4.1.2 Create and access a graph with nested dictionary

A graph consists of a set of vertices (nodes) connected by edges. Each vertex may have associated attributes or properties, which can be stored in a dictionary. In this context, a nested dictionary represents the graph structure, where the keys of the outer dictionary represent the vertices, and the values associated with these keys are inner dictionaries. The inner dictionaries represent the adjacent vertices connected to a particular vertex, along with any attributes associated with the edges. Here's a simplified example of creating and accessing a graph with nested dictionaries:

graph = {

"A": {"B": 1, "C": 2},

"B": {"A": 1, "C": 3},

"C": {"A": 2, "B": 3}

}

# Accessing the neighbors of a vertex

neighbors_of_A = graph["A"]

print(neighbors_of_A) # Output: {'B': 1, 'C': 2}

# Accessing the weight of an edge between two vertices

weight_AB = graph["A"]["B"]

print(weight_AB) # Output: 1

# Accessing all vertices in the graph

vertices = list(graph.keys())

print(vertices) # Output: ['A', 'B', 'C']

In this example, the graph is represented using a nested dictionary structure. Each key in the outer dictionary represents a vertex, and its associated value is an inner dictionary. The inner dictionary represents the neighboring vertices of the current vertex, where the keys are the neighboring vertices and the values are the attributes associated with the edges between the vertices. We can access the graph's vertices and their respective neighbors by using the dictionary keys. For example, graph["A"] returns the inner dictionary for vertex A, which contains the neighbors B and C along with their edge attributes. By creating and accessing a graph using nested dictionaries, we can easily represent the connectivity and attributes of the vertices and edges.

## 3.4.2 Filter nested dictionary

Suppose we have a nested dictionary **my_dict** containing information about fruits and their properties:

my_dict = {'apple': {'color': 'red', 'price': 0.99, 'in_stock': True},

'banana': {'color': 'yellow', 'price': 0.25, 'in_stock': False},

'kiwi': {'color': 'brown', 'price': 1.49, 'in_stock': True},

'orange': {'color': 'orange', 'price': 0.75, 'in_stock': True}}

We want to filter out the fruits that are not in stock and only keep the fruits that are in stock. Here's how we can use a dictionary comprehension to achieve this:

filtered_dict = {fruit: fruit_dict for fruit, fruit_dict in my_dict.items() if fruit_dict['in_stock']}

print(filtered_dict) # Output :

# {'apple': {'color': 'red', 'price': 0.99, 'in_stock': True},

# 'kiwi': {'color': 'brown', 'price': 1.49, 'in_stock': True},

# 'orange': {'color': 'orange', 'price': 0.75, 'in_stock': True}}

In the code example above, we use a dictionary comprehension to iterate over the key-value pairs in **my_dict**. For each key-value pair, we check if the nested value for the **in_stock** key is **True** using the if statement. If it is, we include the key-value pair in the **filtered_dict** using the syntax fruit: **fruit_dict**. As a result, the **filtered_dict** contains only the fruits that are currently in stock.

Use NumPy array for filtering nested dictionary

While NumPy is primarily a library for numerical computing, it does include some functionality for working with arrays of structured data. Here's an example of using NumPy to filter a nested dictionary based on a condition:

Suppose we have the same nested dictionary **my_dict** containing information about students:

my_dict = {

'student1': {

'name': 'Alice',

'age': 18,

'grades': [85, 92, 78]

},

'student2': {

'name': 'Bob',

'age': 17,

'grades': [75, 68, 82]

},

'student3': {

'name': 'Charlie',

'age': 18,

'grades': [92, 88, 90]

},

'student4': {

'name': 'David',

'age': 17,

'grades': [82, 80, 85]

}

}

We want to filter out the students who have an average grade below 80\. Here's how we can use NumPy to calculate the average grades and filter the dictionary:

import numpy as np

# Create a structured array from the nested dictionary

dtype = [('name', 'U10'), ('age', int), ('grades', float, 3)]

data = np.array([(value['name'], value['age'], value['grades']) for key, value in my_dict.items()], dtype=dtype)

# Calculate the average grade for each student

average_grades = np.mean(data['grades'], axis=1)

# Filter out the students with an average grade below 80

filtered_data = data[average_grades >= 80]

# Convert the filtered array back to a dictionary

filtered_dict = dict([(key, {'name': value['name'], 'age': value['age'], 'grades': value['grades'].tolist()}) for key, value in filtered_data.tolist()])

print(filtered_dict) # Output :

# {'student1': {'name': 'Alice', 'age': 18, 'grades': [85.0, 92.0, 78.0]},

# 'student3': {'name': 'Charlie', 'age': 18, 'grades': [92.0, 88.0, 90.0]}}

In this code example, we use NumPy to create a structured array from the nested dictionary. The **dtype** variable specifies the names and data types of the fields in the array. We use a list comprehension to extract the relevant fields from each nested dictionary and create a tuple for each student. We then use the **np.mean()** function to calculate the average grade for each student along the grades axis. The resulting **average_grades** array has the same shape as the number of students in the dictionary. We use NumPy boolean indexing to filter the structured array based on the condition that the average grade is greater than or equal to 80\. The resulting **filtered_data** array contains only the rows that satisfy the condition. Finally, we convert the filtered array back to a dictionary by iterating over its rows and constructing a new dictionary with the same structure as the original.

This approach is more complex than using a **for** loop or a list comprehension to filter the dictionary, but it can be useful when we need to perform more complex computations on the nested data or when we want to integrate the filtered data with other NumPy arrays or functions.

In the case, we want to filter out the students who have at least one grade below 80\. Here's how we can use the **filter()** function with a lambda function to achieve this:

filtered_dict = dict(filter(lambda x: all(grade >= 80 for grade in x[1]['grades']), my_dict.items()))

print(filtered_dict) # Output :

# {'student1': {'name': 'Alice', 'age': 18, 'grades': [85, 92, 78]},

# 'student3': {'name': 'Charlie', 'age': 18, 'grades': [92, 88, 90]}}

In this code example, we use the **filter()** function to create a new filter object that contains only the key-value pairs of **my_dict** that satisfy the condition. We pass in a lambda function that takes a key-value pair **x** and returns **True** if all grades in the nested grades list are greater than or equal to 80, and **False** otherwise.

Note: Note that we convert the filter object to a dictionary using the dict() function to obtain the final filtered dictionary. This approach is more concise and efficient than using a for loop to iterate over the key-value pairs of the dictionary and check the condition for each one. It's also a good option when we want to apply more complex filtering conditions to a nested dictionary.

# 3.5 Summary

In this chapter, we explored the various aspects of working with dictionaries in Python. We start by learning how to create and initialize dictionaries, followed by iterating over their keys and values. We then delved into different operations that can be performed on dictionaries, such as accessing and retrieving data, modifying the dictionary, and filtering its contents.

A key highlight of this chapter was understanding the concept of nested dictionaries. We discover how to store multiple values for a single key, which can be useful in scenarios where we need to associate multiple pieces of information with a particular key.

Furthermore, we explore creating and accessing tree and graph structures using nested dictionaries. This enables us to represent hierarchical relationships and interconnected data in a structured manner, facilitating efficient manipulation and analysis.

Lastly, we touch upon the topic of filtering nested dictionaries, allowing us to extract specific information based on certain criteria.

By mastering these concepts and techniques, we can effectively leverage dictionaries in Python to organize and manipulate data in a flexible and efficient manner. Dictionaries are powerful data structures that offer versatility and convenience, making them essential tools for programmers and data analysts alike.

CHAPTER 4

Mastering Python's Collection Module for Advanced Data Handling

CONTENTS

[4.1 Introduction           60](#index_split_009.html_id_Toc141821014)

[4.2 Python OrderedDict: retain the order of key-value pairs and allow predictable iteration           61](#index_split_009.html_id_Toc141821015)

[4.2.1 Main characteristic operations of OrderedDict           61](#index_split_009.html_id_Toc141821016)

[4.2.2 Iterate over OrderedDict           62](#index_split_009.html_id_Toc141821017)

[4.2.3 Ways to filter OrderedDict           63](#index_split_009.html_id_Toc141821018)

[4.2.4 Example of using OrderedDict           63](#index_split_009.html_id_Toc141821019)

[4.2.5 Nested OrderedDict           64](#index_split_009.html_id_Toc141821020)

[4.2.6 The implementation of OrderedDict           64](#index_split_009.html_id_Toc141821021)

[4.3 Python defaultdict: efficient key-value mapping with automatic default values           65](#index_split_009.html_id_Toc141821022)

[4.3.1 Initialization of defaultdict           65](#index_split_009.html_id_Toc141821023)

[4.3.2 Comparing defaultdict with ordinary dictionary           66](#index_split_009.html_id_Toc141821024)

[4.3.3 Examples of usage of defaultdict           67](#index_split_009.html_id_Toc141821025)

[4.3.4 The implementation of defaultdict           68](#index_split_009.html_id_Toc141821026)

[4.4 Python ChainMap: efficient dictionary composition and access           68](#index_split_009.html_id_Toc141821027)

[4.4.1 Initializing ChainMap           69](#index_split_009.html_id_Toc141821028)

[4.4.2 Common operations on ChainMap Object           70](#index_split_009.html_id_Toc141821029)

[4.4.3 Create nested dictionary with ChainMap           71](#index_split_009.html_id_Toc141821030)

[4.4.4 Main usage of ChainMap           71](#index_split_009.html_id_Toc141821031)

[4.4.5 Examples of use cases of using ChainMap           72](#index_split_009.html_id_Toc141821032)

[4.4.6 The implementation of ChainMap           73](#index_split_009.html_id_Toc141821033)

[4.5 Python Counter: effortless counting and frequency analysis           73](#index_split_009.html_id_Toc141821034)

[4.5.1 Initializing a Counter           74](#index_split_009.html_id_Toc141821035)

[4.5.2 Iterating over a Counter           75](#index_split_009.html_id_Toc141821036)

[4.5.3 Characteristic operations over a Counter           75](#index_split_010.html_id_Toc141821037)

[4.5.4 Comparing Counter with defaultdict           76](#index_split_010.html_id_Toc141821038)

[4.5.5 Example of usage of Python Counter           77](#index_split_010.html_id_Toc141821039)

[4.5.6 The Implementation of Counter and comparison           77](#index_split_010.html_id_Toc141821040)

[4.6 Python deque: efficient double-ended queue operations           78](#index_split_010.html_id_Toc141821041)

[4.6.1 Initializing a deque           78](#index_split_010.html_id_Toc141821042)

[4.6.2 Iteration over a deque           79](#index_split_010.html_id_Toc141821043)

[4.6.3 Characteristic operations of deque           80](#index_split_010.html_id_Toc141821044)

[4.6.4 Filter the deque           80](#index_split_010.html_id_Toc141821045)

[4.6.5 Example of usage of deque           81](#index_split_010.html_id_Toc141821046)

[4.6.6 The implementation of deque           82](#index_split_010.html_id_Toc141821047)

[4.7 Python namedtuple: managing structured and immutable data           83](#index_split_010.html_id_Toc141821048)

[4.7.1 Initializing namedtuple           83](#index_split_010.html_id_Toc141821049)

[4.7.2 Iterate over namedtuple           84](#index_split_010.html_id_Toc141821050)

[4.7.3 Filtering namedtuple           85](#index_split_010.html_id_Toc141821051)

[4.7.4 Main operations over namedtuple           86](#index_split_010.html_id_Toc141821052)

[4.7.5 Nested namedtuple           87](#index_split_010.html_id_Toc141821053)

[4.7.6 Usage of namedtuple           87](#index_split_010.html_id_Toc141821054)

[4.7.7 Namedtuple implementation           88](#index_split_010.html_id_Toc141821055)

[4.8 Extending Python's Core Data Types: UserDict, UserList, and UserString           89](#index_split_010.html_id_Toc141821056)

[4.8.1 Python UserDict           89](#index_split_010.html_id_Toc141821057)

[4.8.2 Python UserList           90](#index_split_010.html_id_Toc141821058)

[4.8.3 Python UserString           91](#index_split_010.html_id_Toc141821059)

[4.9 Summary           92](#index_split_010.html_id_Toc141821060)

# 4.1 Introduction

The Python Collection module is a helpful toolbox that provides different data structures to make programming easier. It offers benefits to programmers, data analysts, and developers by expanding the functionality of Python's built-in data type. The Collection module adds special data structures like namedtuples, defaultdicts, and counters, which make it simpler to solve complex problems. These structures are designed for specific tasks and make code easier to read and maintain. Data analysts can benefit from the Collection module's tools for data manipulation and analysis. Structures like defaultdicts help handle missing or empty data, while counters are useful for counting and analyzing how often things appear. The module also includes ordered dictionaries, which keep the order of data intact, making it easier to work with. Developers find the Collection module useful because it offers specialized data structures that improve efficiency and code optimization. For example, the deque structure allows for efficient adding and removing of elements from both ends, which is handy for creating queues and stacks. The ChainMap structure helps work with multiple dictionaries more easily. The Collection module integrates smoothly with other Python libraries and frameworks, making it even more powerful. It works well with popular modules like NumPy, Pandas, and scikit-learn, enabling seamless data processing, analysis, and machine learning tasks.

The main data structures included in Collection module are:

1.  Counter: A dictionary-like object that is used to count occurrences of elements in a collection.
2.  OrderedDict: A dictionary-like object that remembers the order in which items were inserted.
3.  defaultdict: A dictionary-like object that provides a default value for a key if it doesn't exist in the dictionary.
4.  deque: A double-ended queue that allows elements to be added or removed from both ends.
5.  ChainMap: A data structure that allows multiple dictionaries to be treated as a single entity.
6.  namedtuple: A subclass of tuple that adds named fields to elements in the tuple.
7.  UserDict, UserList, and UserString: Classes that provide a way to subclass the built-in dictionaries, lists, and strings, respectively.

These data structures can be used in a variety of situations where the built-in data structures might not be suitable or where additional functionality is needed. The collections module provides a convenient way to access these additional data structures and helps to improve the performance and functionality of Python code. We can summarize the advantages of these data structures as follows:

*   **Increased functionality**: The additional data structures in the collection’s module provide functionality that is not available in the built-in data structures, such as the ability to count occurrences of elements, remember the order of insertion, provide default values for keys, or easily combine multiple dictionaries into a single entity.
*   **Improved performance**: The data structures in the collection’s module are optimized for specific use cases, such as efficiently counting elements or providing fast access to values.
*   **Increased readability**: The additional data structures in the collection’s module often provide a more intuitive and readable way of representing and manipulating data, making the code easier to understand and maintain.
*   **Increased compatibility**: The data structures in the collection’s module are designed to be compatible with a wide range of use cases, making it easier to interchange data between different parts of the code or with other systems.
*   By using the data structures provided by the collection’s module, developers can write more efficient, readable, and compatible code for their Python applications.
*   The collections module provides several data structures that can be initialized in different ways. Here are some examples of how to initialize some of the data structures in the collection’s module:

Let's take an in-depth look at each of these data structures:

# 4.2 Python OrderedDict: retain the order of key-value pairs and allow predictable iteration

OrderedDict is a class in the Python collections module that is similar to a regular dictionary, but with one key difference: It remembers the order in which items were inserted.

In a regular dictionary, the order of the keys is not guaranteed, and may change if the dictionary is modified. However, in an OrderedDict, the order of the keys remains constant, even if new items are added or existing items are deleted. The OrderedDict class is useful when we need to maintain the order of items in a dictionary, for example, when we want to iterate over the items in a specific order.

To understand this data structure, imagine we have a playlist of songs that we want to listen to in a specific order. We carefully curate the playlist, ensuring that each song is in the desired sequence. We don't want the songs to play randomly or in any other order than the one we chose. In this scenario, the playlist acts like an OrderedDict. It maintains the exact order of the songs as we added them, guaranteeing that when we play the playlist, the songs will be played in the same sequence we intended. Even if you shuffle the playlist, the OrderedDict ensures that the original order remains intact, allowing us to enjoy our favorite songs exactly as we arranged them. Similarly, in Python, an OrderedDict preserves the order of key-value pairs. It guarantees that when we iterate through the OrderedDict, the items will be retrieved in the same order they were initially inserted. We can initialize an OrderedDict in several ways:

*   **From a sequence of (key, value) pairs:** We can initialize an **OrderedDict** by passing a list of tuples containing the key-value pairs to the constructor of the **OrderedDict**. For example:

from collections import OrderedDict

d = OrderedDict([('a', 1), ('b', 2), ('c', 3)])

print(d) # Output: OrderedDict([('a', 1), ('b', 2), ('c', 3)])

*   **Using keyword arguments:** We can also initialize an **OrderedDict** using keyword arguments where the keys are the argument names and the values are the argument values. For example:

from collections import OrderedDict

d = OrderedDict(a=1, b=2, c=3)

print(d) # Output: OrderedDict([('a', 1), ('b', 2), ('c', 3)])

*   **From an existing dictionary:** We can create an **OrderedDict** from an existing dictionary by passing the dictionary to the constructor of the **OrderedDict**. This will preserve the order of the keys in the original dictionary. For example:

from collections import OrderedDict

d = {'a': 1, 'b': 2, 'c': 3}

od = OrderedDict(d)

print(od) # Output: OrderedDict([('a', 1), ('b', 2), ('c', 3)])

*   **Using update() method:** We can also initialize an **OrderedDict** using the **update()** method to add key-value pairs. This method can be used to update an empty **OrderedDict** or to add key-value pairs to an existing **OrderedDict**. For example:

from collections import OrderedDict

od = OrderedDict()

od.update(a=1, b=2, c=3)

print(od) # Output: OrderedDict([('a', 1), ('b', 2), ('c', 3)])

## 4.2.1 Main characteristic operations of OrderedDict

OrderedDict is a subclass that maintains the order of insertion of items in the dictionary. In addition to the usual dictionary operations, such as get, set, and delete, OrderedDict supports the following main characteristic operations:

| Operation | Code | Description |
| Using popitem() | from collections import OrderedDictod = OrderedDict([('a', 1), ('b', 2), ('c', 3)])key, value = od.popitem()print(key, value) # Output: c 3key, value = od.popitem(last=False)print(key, value) # Output: a 1 | **popitem(last=True):** This method removes and returns the last item inserted into the dictionary if **last=True** (default), or the first item inserted into the dictionary if **last=False**. |
| Using move_to_end() | from collections import OrderedDictod = OrderedDict([('a', 1), ('b', 2), ('c', 3)])od.move_to_end('a', last=True)print(list(od.keys())) # Output: ['b', 'c', 'a'] | **move_to_end(key, last=True):** This method moves the item with the given key to the end of the dictionary if **last=True (default)**, or to the beginning of the dictionary if **last=False**. |
| Using keys(), values() and items() methods | from collections import OrderedDictod = OrderedDict([('a', 1), ('b', 2), ('c', 3)])keys = list(od.keys())print(keys) # Output: ['a', 'b', 'c']values = list(od.values())print(values) # Output: [1, 2, 3]items = list(od.items())print(items) # Output: [('a', 1), ('b', 2), ('c', 3)] | keys(), values() and items() methods :  returns a view object that contains respectively the keys, the values and the key-value pairs of the dictionary, in the order of their insertion. |
| Using update() | from collections import OrderedDictod = OrderedDict([('a', 1), ('b', 2), ('c', 3)])od.update([('d', 4), ('e', 5)])print(od) # Output: OrderedDict([('a', 1), ('b', 2), ('c', 3), ('d', 4), ('e', 5)]) | **update(other_dict=None, **kwargs):** This method updates the dictionary with the key-value pairs from another dictionary or an iterable of key-value pairs. If an item in the dictionary has the same key as an item in the other dictionary or iterable, its value is updated. |

Overall, the main characteristic operations of OrderedDict are focused on maintaining the order of insertion of items in the dictionary, and providing additional methods to manipulate and access the items based on their order.

## 4.2.2 Iterate over OrderedDict

We can iterate over an **OrderedDict** using several methods other than the standard dictionary iteration. Here are some ways to iterate over an **OrderedDict**:

from collections import OrderedDict

od = OrderedDict()

od['a'] = 1

od['b'] = 2

od['c'] = 3

#keys() method returns an iterable of the keys in the order they were inserted

for key in od.keys():

value = od[key]

print(key, value)

#values() method returns an iterable of the values in the order they were inserted.

for value in od.values():

print(value)

#items() method returns an iterable of tuples containing the key-value pairs in the order they were inserted.

for key, value in od.items():

print(key, value)

#reversed() method can be used for loop to iterate over the reversed sequence of keys, values, or items.

for key in reversed(od.keys()):

value = od[key]

print(key, value)

## 4.2.3 Ways to filter OrderedDict

OrderedDict can be filtered in several ways, depending on the specific requirements of the use case. Here are some of the ways to filter an OrderedDict:

*   Using a list comprehension: A list comprehension can be used to create a new OrderedDict that contains only the desired key-value pairs. For example:

from collections import OrderedDict

od = OrderedDict([('apple', 5), ('banana', 2), ('orange', 3)])

filtered_od = OrderedDict([(k, v) for k, v in od.items() if k != 'banana'])

print(filtered_od) # Output: OrderedDict([('apple', 5), ('orange', 3)])

This creates a new OrderedDict that contains all the key-value pairs from od, except for the one with key 'banana'.

*   Using the filter() function: The filter() function can be used to create a new OrderedDict that contains only the key-value pairs that satisfy a certain condition. For example:

from collections import OrderedDict

od = OrderedDict([('apple', 5), ('banana', 2), ('orange', 3)])

filtered_od = OrderedDict(filter(lambda item: item[1] > 2, od.items()))

print(filtered_od) # Output: OrderedDict([('apple', 5), ('orange', 3)])

This creates a new OrderedDict that contains only the key-value pairs from od where the value is greater than 2.

## 4.2.4 Example of using OrderedDict

One real-world case for using OrderedDict is when we need to preserve the order of elements when iterating over them or performing other operations. For example, suppose we are writing a program that reads in a configuration file and stores the configuration parameters as key-value pairs. We want to ensure that the parameters are stored in the same order they appear in the file, and that they are processed in that order when our program reads them. Here's an example of how we can use OrderedDict to read in a configuration file and preserve the order of the parameters:

from collections import OrderedDict

config = OrderedDict()

with open('config.txt', 'r') as f:

for line in f:

if not line.startswith('#'):

key, value = line.strip().split('=')

config[key] = value

# Print the configuration parameters in the order they were added

for key, value in config.items():

print(f'{key} = {value}')

In this example, we create an empty OrderedDict called config, and then read in a configuration file called config.txt. We iterate over each line in the file and add the key-value pairs to the config dictionary. Finally, we print the configuration parameters in the order they were added to the dictionary, using the items() method to iterate over the key-value pairs. Using an OrderedDict in this way ensures that the configuration parameters are processed in the same order they appear in the file, which can be important for ensuring that the program behaves correctly. If we used a regular dictionary instead, we could not guarantee that the parameters would be processed in the correct order, since dictionaries do not preserve the order of elements.

## 4.2.5 Nested OrderedDict

A nested OrderedDict is simply an OrderedDict that contains other OrderedDicts as its values. Here's an example of a nested OrderedDict in Python:

from collections import OrderedDict

# Create a nested OrderedDict

nested_dict = OrderedDict({

'outer_key1': OrderedDict({

'inner_key1': 'value1',

'inner_key2': 'value2'

}),

'outer_key2': OrderedDict({

'inner_key3': 'value3',

'inner_key4': 'value4'

})

})

# Print the nested OrderedDict

print(nested_dict) # Output:

OrderedDict([('outer_key1', OrderedDict([('inner_key1', 'value1'), ('inner_key2', 'value2')])), ('outer_key2', OrderedDict([('inner_key3', 'value3'), ('inner_key4', 'value4')]))])

As we can see, the nested OrderedDict maintains the order of the keys and values at each level of nesting. Accessing values in a nested OrderedDict is similar to accessing values in a regular dictionary, but we need to chain the keys together using square brackets. In this example, we have created a nested OrderedDict that contains two outer keys, outer_key1 and outer_key2. Each of these outer keys contains an inner OrderedDict with two inner keys and values. To access a value in a nested OrderedDict, we can use chained keys like this:

print(nested_dict['outer_key1']['inner_key1']) # Output : value1

This return the value associated with the inner key inner_key1 in the outer key outer_key1.

## 4.2.6 The implementation of OrderedDict

OrderedDict is implemented using a combination of a hash table and a doubly linked list. The hash table is used to store the key-value pairs and provides constant-time complexity for most operations such as accessing, inserting, and deleting elements. The doubly linked list is used to maintain the order of the elements based on their insertion order. Each node in the doubly linked list contains a key, a value, and two pointers, one to the previous node and one to the next node in the list. The head of the linked list points to the first element inserted into the OrderedDict, and the tail points to the last element inserted. The hash table stores the key-value pairs and also contains a pointer to the corresponding node in the doubly linked list.

When a new key-value pair is inserted into the OrderedDict, a new node is created and inserted at the end of the doubly linked list. The hash table stores the key-value pair and a pointer to the new node. When an element is accessed, the corresponding node is located using the hash table, and the linked list is traversed to find the node. When an element is deleted, the corresponding node is removed from the doubly linked list, and the hash table is updated to remove the key-value pair and the corresponding pointer to the node.

The use of a doubly linked list allows for efficient insertion and deletion of elements while maintaining the order of the elements. The use of a hash table provides fast lookup and retrieval of elements. The combination of these two data structures allows for efficient implementation of the OrderedDict data structure. There are several data structures that are similar to OrderedDict in Python in that they maintain the order of insertion of elements. Here are a few examples:

*   LinkedHashMap in Java: This is a data structure in Java that maintains the order of insertion of elements and provides a predictable iteration order. It is similar to OrderedDict that it stores its entries as key-value pairs in a linked list, with each entry containing a reference to the next and previous entries in the list.
*   OrderedMap in C++ Boost Library: This is a data structure in the Boost C++ Library that maintains the order of insertion of elements and provides a predictable iteration order.
*   LinkedHashList in Apache Commons Collections Library: This is a data structure in the Apache Commons Collections Library that maintains the order of insertion of elements and provides a predictable iteration order.
*   OrderedDictionary in .NET Framework: This is a data structure in the .NET Framework that maintains the order of insertion of elements and provides a predictable iteration order

# 4.3 Python defaultdict: efficient key-value mapping with automatic default values

The defaultdict is a class in Python's collections module that provides a convenient way to create dictionaries with default values for non-existing keys. By default, accessing a non-existing key in a regular dictionary raises a KeyError exception. However, a defaultdict allows us to specify a default value to be returned instead of the KeyError exception when we try to access a non-existing key. This eliminates the need for manual checks and handling of missing keys. It ensures that every key has a corresponding value, simplifying data organization and reducing potential errors. Here's an example of initializing and using defaultdict:

from collections import defaultdict

d = defaultdict(int)

d['a'] = 1

print(d['a']) # 1

print(d['b']) # 0 (default value for int)

In this example, d is a defaultdict with default value of int. When we access the key a, it returns the value 1, which we assigned to it earlier. When we access the key b, which does not yet exist in the dictionary, it creates the key and assigns it the default value of 0, which is the default value for an integer.

## 4.3.1 Initialization of defaultdict

There are a few different ways to initialize a defaultdict in Python, depending on the type of default value we want to use. Here are a few examples:

| Initialisation method | Code Example | Description |
| Using **int** as the default value | from collections import defaultdictd = defaultdict(int) | This initializes a **defaultdict** with a default value of 0, which is the default value of int. |
| Using **list** as the default value | from collections import defaultdictd = defaultdict(list) | This initializes a **defaultdict** with a default value of an empty list []. |
| Using **set** as the default value | from collections import defaultdictd = defaultdict(set) | This initializes a **defaultdict** with a default value of an empty set**{}**. |
| Using a lambda function as the default value | from collections import defaultdictd = defaultdict(lambda: 'default') | This initializes a **defaultdict** with a default value of **default**. We can use any lambda function here to create a more complex default value. |
| Using **dict** as the default value | from collections import defaultdictd = defaultdict(dict) | This initializes a **defaultdict** with a default value of an empty dictionary **{}**. This is useful for creating nested dictionaries, where each key in the outer dictionary maps to an inner dictionary. |

These are just a few examples of how to initialize a defaultdict. We can use any callable as the default factory, and pass any arguments to it that we need.

Example of initializing defaultdict with a lambda function

from collections import defaultdict

# Define a lambda function that takes an integer argument and returns a list of that length

get_default = lambda x: [0] * x

# Initialize a defaultdict with the lambda function as the default factory

d = defaultdict(lambda: get_default(3))

# Add some values to the dictionary

d['key1'][0] = 1

d['key2'][1] = 2

d['key3'][2] = 3

# Print the values in the dictionary

print(d)

#output : {'key1': [1, 0, 0], 'key2': [0, 2, 0], 'key3': [0, 0, 3]}

In this example, we create a lambda function called get_default that takes an integer argument x and returns a list of length x with all elements initialized to 0\. We then initialize a defaultdict called d with a lambda function that returns the result of calling get_default with argument 3 as the default factory. We add some values to the dictionary by setting elements in the lists associated with keys 'key1', 'key2', and 'key3'.

Finally, we print the values in the dictionary using the print function. The output should be a dictionary with three keys ('key1', 'key2', and 'key3') and their associated lists of length 3 with different values. If we had initialized the dictionary without the lambda function, we would have received a KeyError when we tried to set elements in the lists, since the keys did not exist in the dictionary. However, the lambda function with argument 3 ensures that a list of length 3 with all elements initialized to 0 is created as the default value when a new key is accessed, allowing us to set elements in the list without any errors.

## 4.3.2 Comparing defaultdict with ordinary dictionary

Python defaultdict class behaves just like a regular dictionary, but with the added feature that if we try to access a non-existent key, it automatically creates a new entry for that key with a default value that we specify when we create the defaultdict object. However, the main advantage of defaultdict over an ordinary dictionary is that it allows us to specify a default value that will be returned if we try to access a key that doesn't exist in the dictionary. This can be useful in a variety of situations, such as:

**1\. Simplifying code:** We can avoid having to check whether a key exists in the dictionary before performing an operation on it. For example, instead of writing:

if key in my_dict:

my_dict[key] += 1

else:

my_dict[key] = 1

We can simply write:

my_dict = defaultdict(int)

my_dict[key] += 1

In this case, the defaultdict is initialized with the default value of 0 (int) when a key is accessed for the first time. Therefore, we can directly increment the value associated with the key without checking its existence. If the key doesn't exist, it will be automatically created with the default value of 0, and then incremented by 1\. This simplifies the code and makes it more concise.

2\. Reducing code complexity: We can eliminate the need for special cases or error handling when a key is not found in the dictionary. For example, we might want to count the occurrences of items in a list, and we can use a defaultdict to simplify the code:

from collections import defaultdict

fruit_counts = defaultdict(int)

fruits = ['apple', 'banana', 'orange', 'apple', 'orange', 'banana', 'apple']

for fruit in fruits:

fruit_counts[fruit] += 1

print(fruit_counts) # Output :

defaultdict(<class 'int'>, {'apple': 3, 'banana': 2, 'orange': 2})

3\. Increased performance: Using a defaultdict can be faster than using an ordinary dictionary if we have a large number of keys that need to be initialized to the same default value. This is because defaultdict initializes all keys to the default value when the dictionary is created, rather than initializing each key on demand when it is first accessed.

It’s worth noting that defaultdict does have some limitations compared to an ordinary dictionary. For example, we cannot use it for keys that require special handling, such as keys that are tuples or lists. Additionally, the default value must be specified when the dictionary is created, so we cannot change it later.

## 4.3.3 Examples of usage of defaultdict

Python defaultdict can be used in many scenarios where we need to create a dictionary with a default value for non-existing keys. Here are some examples of how defaultdict can be used:

*   Grouping items in a list by some criteria:

from collections import defaultdict

lst = ['apple', 'banana', 'cherry', 'avocado', 'orange']

# create a defaultdict with default value of an empty list

d = defaultdict(list)

# group the items in the list by their first letter

for item in lst:

d[item[0]].append(item)

# the value associated with 'a' is ['apple', 'avocado'], and the value associated with 'b' is ['banana']

print(d['a']) # Output: ['apple', 'avocado']

print(d['b']) # Output: ['banana']

*   Keeping track of dependencies between items:

from collections import defaultdict

dependencies = [('a', 'b'), ('b', 'c'), ('a', 'd'), ('d', 'c')]

# create a defaultdict with default value of an empty list

d = defaultdict(list)

# build a dependency graph

for item, dependency in dependencies:

d[item].append(dependency)

# the value associated with 'a' is ['b', 'd'], and the value associated with 'd' is ['c']

print(d['a']) # Output: ['b', 'd']

print(d['d']) # Output: ['c']

In this example, we use defaultdict to create a graph of dependencies between items. Each item in the dependencies list has a dependency that we store in the dictionary. By using a defaultdict with a default value of an empty list, we can easily append dependencies to the list associated with each item.

## 4.3.4 The implementation of defaultdict

The implementation works by taking advantage of Python's object-oriented programming capabilities. When creating a defaultdict, we can specify the default value type or provide a function that generates the default value. This default value is assigned to any key that is accessed but doesn't exist in the dictionary. Under the hood, defaultdict achieves this behavior by overriding the missing() method of the dict class. This method is called whenever a key is accessed but not found in the dictionary. By customizing the missing() method, defaultdict is able to generate and assign the default value to the key instead of raising a “KeyError”. Other programming languages may not have a built-in equivalent to defaultdict, but some data structures that provide similar functionality include:

1.  Hash Table: A hash table can be used to store a mapping between keys and values, and it can be initialized with a default value that is returned when a key is not found. However, unlike defaultdict, the default value must be a constant value and cannot be a function or callable.
2.  TreeMap: A TreeMap is a data structure that stores key-value pairs sorted by the keys. It can be used to provide a default value for a nonexistent key by using the floorEntry() method to find the nearest key less than or equal to the target key, and returning its value.
3.  Java Map: Java's Map interface can be implemented with a HashMap or TreeMap to provide similar functionality to defaultdict. The computeIfAbsent() method can be used to compute a default value for a nonexistent key based on a provided function.
4.  C++ unordered_map: In C++, std::unordered_map can be used as a hash table to provide a default value for a nonexistent key. The operator [] can be used to access a key's value, and it will create a new entry with the default value if the key does not exist.
5.  Ruby Hash: Ruby's Hash class provides a similar default method that can be used to set a default value for nonexistent keys. The default value can be a constant or a callable.
6.  Perl Hash: Perl's hash data structure provides a default method that can be used to set a default value for nonexistent keys. The default value can be a constant or a subroutine.

Note: Note that while these data structures provide similar functionality to defaultdict, they may have different time and space complexities and may behave differently in certain edge cases.

# 4.4 Python ChainMap: efficient dictionary composition and access

ChainMap is a class in the collection’s module of Python's standard library. It is a container that allows us to combine multiple dictionaries or mappings into a single object. To well understand such a concept, let’s Imagine that we have a collection of recipe books, each dedicated to a specific type of cuisine or cooking style. Each recipe book represents a separate dictionary of recipes, with unique dishes and their corresponding ingredients. In this scenario, the collection of recipe books represents a ChainMap. When we want to search for a specific recipe, we consult the top book in the collection first. If the recipe is found, we can immediately access the ingredients and instructions. However, if the recipe is not found in the top book, we continue searching through the remaining books until we either find the desired recipe or exhaust the entire collection. Just as the ChainMap allows us to access recipes across multiple books, it combines dictionaries in a way that provides a unified view of the available recipes. The ChainMap searches through the dictionaries in the order they are arranged, prioritizing the most recently added or top dictionary. Additionally, we can make modifications within the top book, such as adding new recipes or updating existing ones. These modifications only affect the top book and do not alter the original dictionaries, providing a convenient way to manage and customize the recipes without directly modifying the individual books. This makes ChainMap acts as a dynamic view or a layered view of the original dictionaries. For example, if we add a new recipe or update an existing recipe in the top dictionary of the ChainMap, those changes will be reflected when accessing the ChainMap. However, the original dictionaries that were used to create the ChainMap remain unchanged. The modifications are limited to the specific view provided by the ChainMap, and they do not affect the underlying dictionaries outside of the ChainMap context. Using the ChainMap, us can effortlessly navigate and access recipes across different cuisines or cooking styles. It simplifies searching, retrieval, and modification of data across multiple dictionaries, just as a collection of recipe books allows us to explore various recipes in a unified and organized manner.

The signature of the ChainMap constructor is as follows:

class collections.ChainMap(*maps)

The ChainMap constructor takes one or more mappings as positional arguments, which can be dictionaries or other mapping objects. The order of the mappings is significant, as it determines the order in which the mappings are searched when a key is looked up. Here is an example of how to create a ChainMap:

from collections import ChainMap

d1 = {'a': 1, 'b': 2}

d2 = {'b': 3, 'c': 4}

d3 = {'d': 5}

# Create a ChainMap with the three dictionaries

cm = ChainMap(d1, d2, d3)

print(cm) # Output : ChainMap({'a': 1, 'b': 2}, {'b': 3, 'c': 4}, {'d': 5})

In this example, we create a ChainMap with three dictionaries d1, d2, and d3. When a key is looked up in the ChainMap, it is searched first in d1, then in d2, and finally in d3. If the key is found in more than one dictionary, the value from the first dictionary in the ChainMap that contains the key is returned.

## 4.4.1 Initializing ChainMap

There are multiple ways to initialize a ChainMap object in Python. Here are some examples:

*   Initializing with dictionaries directly:  We can initialize a ChainMap object by passing multiple dictionaries directly to the constructor, like this:

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

dict3 = {'e': 5, 'f': 6}

chain_map = ChainMap(dict1, dict2, dict3)

print(chain_map) # Output :

# ChainMap({'a': 1, 'b': 2}, {'c': 3, 'd': 4}, {'e': 5, 'f': 6})

This creates a new ChainMap object that combines the three dictionaries dict1, dict2, and dict3.

*   Initializing with a list of dictionaries: We can also initialize a ChainMap object by passing a list of dictionaries using the * operator, like this:

from collections import ChainMap

dict_list = [{'a': 1, 'b': 2}, {'c': 3, 'd': 4}, {'e': 5, 'f': 6}]

chain_map = ChainMap(*dict_list)

This creates a new ChainMap object that combines the dictionaries in the list dict_list.

*   Combining multiple ChainMap objects: We can also combine multiple ChainMap objects into a single ChainMap object, like this:

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

dict3 = {'e': 5, 'f': 6}

chain_map1 = ChainMap(dict1, dict2)

chain_map2 = ChainMap(dict2, dict3)

chain_map = chain_map1.new_child(dict3)

print(chain_map) # Output :

# ChainMap({'e': 5, 'f': 6}, {'a': 1, 'b': 2}, {'c': 3, 'd': 4})

This creates two ChainMap objects (chain_map1 and chain_map2) and then combines them into a new ChainMap object chain_map. Note that in this example, the new_child method is used to add dict3 to chain_map1.

## 4.4.2 Common operations on ChainMap Object

Here are some of the common operations that can be applied to ChainMap objects:

*   Adding a dictionary to the chain: We can add a new dictionary to the ChainMap by using the “new_child” method. This method returns a new ChainMap with the added dictionary as the first dictionary in the chain. For example:

from collections import ChainMap

# Create dictionaries

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

# Create a ChainMap

chain_map = ChainMap(dict1)

# Print the ChainMap

print(chain_map) # Output : ChainMap({'a': 1, 'b': 2})

# Add dict2 to the ChainMap

new_chain_map = chain_map.new_child(dict2)

# Print the updated ChainMap

print(new_chain_map) # Output : ChainMap({'c': 3, 'd': 4}, {'a': 1, 'b': 2})

*   Removing a dictionary from the chain: We can remove the first dictionary from the ChainMap by using the “del” statement and access the maps attribute of the ChainMap. By deleting the element at specific index (ex. Index 1), we remove it from the ChainMap. For example:

from collections import ChainMap

# Create dictionaries

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

# Create a ChainMap

chain_map = ChainMap(dict1, dict2)

# Print the ChainMap

print(chain_map) # Output : ChainMap({'a': 1, 'b': 2}, {'c': 3, 'd': 4})

# Remove dict2 from the ChainMap

del chain_map.maps[1]

# Print the updated ChainMap

print(chain_map) # Output : ChainMap({'a': 1, 'b': 2})

*   Reversing the order of the dictionaries in the chain: We can reverse the order of the dictionaries in the ChainMap by using the reversed() method. This method returns a new ChainMap with the dictionaries in reverse order. Here is the syntax of how to use such a method:

chain_map = reversed(chain_map)

*   Copying a ChainMap: We can create a copy of a ChainMap by using the copy() method. This method returns a new ChainMap with the same dictionaries in the same order. Here is the syntax of how to use such a method:

new_chain_map = chain_map.copy()

## 4.4.3 Create nested dictionary with ChainMap

Here we give an example of creating nested dictionnary with ChainMap

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

dict3 = {'e': 5, 'f': 6}

# create a nested dictionary using ChainMap

nested_dict = ChainMap(dict1, dict2, {'nested': dict3})

# access values from the nested dictionary

print(nested_dict['a']) # Output: 1

print(nested_dict['c']) # Output: 3

print(nested_dict['nested']['e']) # Output: 5

In this example, we create three dictionaries dict1, dict2, and dict3. We then create a nested dictionary by passing these dictionaries to the ChainMap constructor along with a new dictionary that contains the key 'nested'and the value of dict3. This creates a new dictionary where the key 'nested' points to dict3\. We can access the values in this nested dictionary by using the key 'nested' followed by the key of the value we want to access.

## 4.4.4 Main usage of ChainMap

*   **Combining Multiple Dictionaries:** Suppose we have two dictionaries **dict1** and **dict2**, and we want to combine them into a single dictionary. We can use **ChainMap** to create a view that combines both dictionaries:

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

combined_dict = ChainMap(dict1, dict2)

print(combined_dict['a']) # Output: 1

print(combined_dict['c']) # Output: 3

*   **Overriding Values:** We can use **ChainMap** to create a view that overrides values in the dictionaries. Suppose we have two dictionaries **dict1** and **dict2**, and we want to override the value of key **'a'** in **dict1** with the value from **dict2**. We can use **ChainMap** to create a view that prioritizes the values from **dict2**:

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'a': 3, 'd': 4}

overridden_dict = ChainMap(dict1, dict2)

print(overridden_dict['a']) # Output: 3

*   **Default Values:** We can use **ChainMap** to create a view that provides default values for missing keys. Suppose we have two dictionaries **dict1** and **dict2**, and we want to provide a default value of 0 for missing keys in **dict2**. We can use **ChainMap** to create a view that provides default values for missing keys:

from collections import ChainMap

dict1 = {'a': 1, 'b': 2}

dict2 = {'c': 3, 'd': 4}

default_dict = ChainMap(dict1, {'c': 0}, dict2)

print(default_dict['b']) # Output: 2

print(default_dict['c']) # Output: 0

In this example, {'c': 0} is used to provide a default value of 0 for missing keys in dict2. When default_dict is accessed with the key 'e', it returns the default value of 0\. In general, we can summarize the main advantages of ChainMap as follow:

*   Combining multiple dictionaries: ChainMap allows us to combine multiple dictionaries or mappings into a single object, which can be useful when we need to work with multiple dictionaries as a single unit.
*   Preserving the order of mappings: ChainMap preserves the order of mappings, which means that the order in which the mappings are added to the ChainMap is preserved.
*   Efficient memory usage: ChainMap provides an efficient way to manage multiple dictionaries without copying the data from the original dictionaries. This means that it can be more memory-efficient than creating a new dictionary and copying the data from the original dictionaries.
*   Easy to update and modify:  ChainMap objects provide methods for updating and modifying the underlying dictionaries, making it easy to add, remove, or modify key-value pairs.
*   Easy to access and lookup: ChainMap objects provide a unified view of the underlying dictionaries, which makes it easy to access and lookup key-value pairs without having to know which dictionary contains the key. If a key is present in more than one of the underlying dictionaries, the value from the first mapping that contains the key is returned.

Note: Overall, ChainMap provides a convenient and efficient way to work with multiple dictionaries or mappings as a single object, while preserving the order of mappings and providing methods for easy updates and modifications.

## 4.4.5 Examples of use cases of using ChainMap

ChainMap is a powerful tool for combining multiple dictionaries or mappings into a single view. Here are some common use cases for ChainMap with code examples:

1\. Configuration Files: A common use case for ChainMap is to combine multiple configuration files into a single view. Suppose we have three configuration files default_config.json, user_config.json, and local_config.json. We can use ChainMap to create a view that combines all three configuration files:

import json

from collections import ChainMap

with open('default_config.json') as f:

default_config = json.load(f)

with open('user_config.json') as f:

user_config = json.load(f)

with open('local_config.json') as f:

local_config = json.load(f)

config = ChainMap(local_config, user_config, default_config) print(config['database']['host'])

In this example, ChainMap combines the local_config, user_config, and default_config dictionaries into a single view. When a key is accessed, ChainMap searches the dictionaries in order until it finds the key.

2\. Command-Line Arguments: Another common use case for ChainMap is to combine command-line arguments with default arguments. Suppose we have a script that takes several command-line arguments, and we want to provide default arguments for missing values. We can use ChainMap to create a view that provides default values for missing arguments:

import argparse

from collections import ChainMap

parser = argparse.ArgumentParser()

parser.add_argument('--host', default='localhost')

parser.add_argument('--port', default=8080)

args = parser.parse_args()

default_args = {'host': '127.0.0.1', 'port': 8000}

config = ChainMap(args.__dict__, default_args)

print(config['host'])

In this example, ChainMap combines the command-line arguments (args.__dict__) with the “default_args” dictionary into a single view. When a key is accessed, ChainMap searches the dictionaries in order until it finds the key.

## 4.4.6 The implementation of ChainMap

ChainMap is implemented using a data structure known as a linked list. The linked list is used to store a sequence of dictionaries or mappings, with each dictionary or mapping pointing to the next one in the sequence. When a key is accessed, ChainMap searches the dictionaries in order until it finds the key. Here is a high-level overview of how ChainMap is implemented:

1.  The ChainMap is a class in the collection’s module. When an instance of ChainMap is created, it initializes an empty linked list.
2.  The ChainMap class provides several methods for adding dictionaries or mappings to the linked list, including new_child() and maps.
3.  The new_child() method adds a new dictionary or mapping to the front of the linked list. The new dictionary or mapping becomes the first one to be searched when a key is accessed.
4.  The maps property provides a way to create a new ChainMap instance that combines the dictionaries or mappings from the current instance with additional dictionaries or mappings. The resulting ChainMap instance has a linked list that includes all of the dictionaries or mappings from the original instance, followed by the additional dictionaries or mappings.
5.  When a key is accessed, ChainMap searches the dictionaries in the linked list in order until it finds the key. If the key is not found in any of the dictionaries, a KeyError is raised.
6.  ChainMap also provides methods for iterating over the keys, values, and items in the linked list, including keys(), values(), and items().

Overall, ChainMap provides a convenient way to combine multiple dictionaries or mappings into a single view, with support for adding, removing, and searching the dictionaries or mappings in the linked list.

The ChainMap data structure is similar to other data structures in other programming languages that allow for the merging or chaining of mappings or dictionaries. Here are a few examples:

*   Java's Properties class: The Properties class in Java allows for the merging of multiple property files, with later files overriding earlier files. Like ChainMap, the Properties class uses a linked list data structure to store the properties.
*   Ruby's Hash class: Ruby's Hash class includes a merge() method that allows for the merging of two or more hashes. Like ChainMap, the merge() method combines the keys and values of the hashes, with later hashes overriding earlier ones.
*   JavaScript's Object.assign() method: The Object.assign() method in JavaScript allows for the merging of two or more objects. Like ChainMap, the method combines the properties of the objects, with later objects overriding earlier ones.
*   C#'s Dictionary class: C#'s Dictionary class includes a Concat() method that allows for the concatenation of two dictionaries. Like ChainMap, the Concat() method combines the keys and values of the dictionaries, with later dictionaries overriding earlier ones.

These data structures all provide similar functionality to ChainMap, allowing for the merging or chaining of multiple mappings or dictionaries. However, the specific implementation details and syntax may differ between languages.

# 4.5 Python Counter: effortless counting and frequency analysis

In Python, Counter is a built-in class that provides a convenient way to count occurrences of elements in a collection. It is part of the collections module and is a subclass of the dict class. To understand better this concept, imagine we are managing a retail store, and we need to keep track of the number of sales for each product. To simplify the process, we have a dedicated tally counter for each product on our shelves. Each counter starts at zero and increments by one each time a product is sold. In this scenario, the tally counters represent a Counter object in Python. Each counter corresponds to a unique item, and the count value represents the number of occurrences or sales recorded for that item. Using the Counter, we can efficiently count the occurrences of items in a collection, just as the tally counters help us track the sales for each product. The Counter provides a convenient way to obtain frequency information for elements in a list, dictionary, or any iterable object. Additionally, the Counter object offers various operations like addition, subtraction, and intersection, allowing us to perform calculations and comparisons between different counters. It enables us to answer questions such as "Which product sold the most?" or "How many unique products were sold?". The Counter not only counts occurrences but also provides a powerful tool for data analysis, allowing us to gain insights into the distribution and frequency of items in a collection.

As its syntax in python, a Counter object takes an iterable as input and returns a dictionary where the keys are the elements of the iterable, and the values are the counts of each element. For example:

from collections import Counter

lst = ['apple', 'banana', 'apple', 'orange', 'banana', 'banana']

counter = Counter(lst)

print(counter) # Output: Counter({'banana': 3, 'apple': 2, 'orange': 1})

As we can see, the Counter object returns a dictionary where the keys are the elements of the input list, and the values are the counts of each element. In this case, 'banana' appears three times, 'apple' appears twice, and 'orange' appears once.

## 4.5.1 Initializing a Counter

There are several ways to initialize a Counter object in Python, depending on the type of input data. Here are some examples:

| Initialization method | Code Example |
| Initializing from a list | from collections import Counterlst = ['apple', 'banana', 'apple', 'orange', 'banana', 'banana']counter = Counter(lst)print(counter) # Output: Counter({'banana': 3, 'apple': 2, 'orange': 1}) |
| Initializing from a string | from collections import Counters = 'hello world'counter = Counter(s)print(counter) # Output: Counter({'l': 3, 'o': 2, 'h': 1, 'e': 1, ' ': 1, 'w': 1, 'r': 1, 'd': 1}) |
| Initializing from a dictionary | from collections import Counterd = {'apple': 2, 'banana': 3, 'orange': 1}counter = Counter(d)print(counter) # Output: Counter({'banana': 3, 'apple': 2, 'orange': 1}) |
| Initializing from keyword arguments | from collections import Countercounter = Counter(apple=2, banana=3, orange=1)print(counter) # Output: Counter({'banana': 3, 'apple': 2, 'orange': 1}) |
| Initializing an empty counter and updating it later | from collections import Countercounter = Counter()counter.update(['apple', 'banana', 'apple', 'orange', 'banana', 'banana'])print(counter) # Output: Counter({'banana': 3, 'apple': 2, 'orange': 1}) |

In all these examples, the Counter object is initialized with different types of input data, such as lists, strings, dictionaries, and keyword arguments. The resulting Counter object contains the counts of each element in the input data.

## 4.5.2 Iterating over a Counter

Since a Counter is a subclass of the dict class, we can iterate over it as we can iterate over an ordinary dictionary. However, in this section we expose the most optimal way to iterate over a counter.

The most efficient way to iterate over a Python Counter is to use the items() method, which returns an iterable view of the counter's items as (key, value) pairs. This approach allows us to efficiently access both the keys and values of the counter in a single iteration. Here's an example:

from collections import Counter

c = Counter('carsircarsir')

for key, value in c.items():

print(key, value)

The items() method returns a view object, which provides a dynamic view on the counter's entries. This is more efficient than creating a static list of the counter's items with the list() method, especially if the counter is large, since it doesn't require creating an intermediate data structure in memory.

If we only need to access the keys or values of the counter, we can use the **keys()** or **values()** method in a similar way:

from collections import Counter

c = Counter('abracadabra')

for key in c.keys():

print(key)

for value in c.values():

print(value)

Note : Note that using the keys() or values() method will be slightly more efficient than using items() if we only need to access one of these, since it avoids the need to create and unpack the tuples returned by items(). However, the difference in efficiency is likely to be small unless the counter is very large.

## 4.5.3 Characteristic operations over a Counter

Here are some of the main characteristic operations of a Counter with code examples:

| Operation | Code Example | Description |
| Counting elements | from collections import Counterc = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])print(c['apple']) # Output : 2 | We can count the number of occurrences of an element in a Counter using the square bracket notation. |
| Combining Counters | from collections import Counterc1 = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])c2 = Counter(['apple', 'banana', 'pear', 'pear'])c1.update(c2)print(c1)#Output : Counter({'apple': 3, 'banana': 3, 'pear': 3}) | We can find the most common elements in a Counter using the **most_common()** method. |
| Finding the most common elements | from collections import Counterc = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])print(c.most_common(2))# Output : [('apple', 2), ('banana', 2)] | The **most_common()** method returns a list of the n most common elements and their counts from the most common to the least common. |
| Removing elements | from collections import Counterc = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])del c['apple']print(c) # Output : Counter({'banana': 2, 'pear': 1})c.pop('banana')print(c) # Output : Counter({'pear': 1}) | We can remove elements from a **Counter** using the del statement or the **pop()** method. |
| Subtracting Counters: | from collections import Counterc1 = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])c2 = Counter(['apple', 'banana', 'pear', 'pear'])c3 = c1 - c2print(c3) # Output : Counter({'apple': 1, 'banana': 1}) | We can subtract one **Counter** from another using the (**-**) operator. |
| Checking for containment | from collections import Counterc = Counter(['apple', 'banana', 'apple', 'pear', 'banana'])print('banana' in c) # Output : TRUEprint('grape' in c) # Output : FALSE | We can check whether a Counter contains a particular element using the **in** operator. |
| Intersection and Union of Counters | from collections import Countercounter1 = Counter({1: 2, 2: 2, 3: 1})counter2 = Counter({1: 1, 2: 1, 3: 2, 4: 1})intersect_counter = counter1 & counter2union_counter = counter1 &#124; counter2print(intersect_counter) # Output : Counter({1: 1, 2: 1, 3: 1})print(union_counter) # Output : Counter({1: 2, 2: 2, 3: 2, 4: 1}) | We can find the intersection and union of two Counters by using the **&** and **&#124;** operators, respectively. This returns a new Counter object that contains the elements that are common between the two **Counters** and the elements that are in either one of the **Counters**. |

These are some additional main operations of the Python Counter. They can be very useful for various programming tasks, especially when dealing with large datasets.

## 4.5.4 Comparing Counter with defaultdict

Counter and defaultdict are both subclasses of the built-in dict class in Python, but they have different purposes and functionalities. The defaultdict data structure allows us to specify a default value that will be returned if we try to access a key that doesn't exist in the dictionary. This default value can be any callable object, such as a function or a class. When we try to access a missing key, defaultdict creates a new entry with the specified default value. On the other hand, Counter is a dictionary subclass that allows us to count the occurrences of items in a sequence. When we create a Counter object, we pass it an iterable (e.g. a list or a string) and it counts the occurrences of each item in the iterable. We can then access the counts using the item as the key. Here's an example that demonstrates the difference between defaultdict and Counter:

from collections import defaultdict, Counter

# Using a defaultdict to count the occurrences of items in a list

fruits = ['apple', 'banana', 'orange', 'apple', 'orange', 'banana', 'apple']

fruit_counts = defaultdict(int)

for fruit in fruits:

fruit_counts[fruit] += 1

print(fruit_counts) # defaultdict(<class 'int'>, {'apple': 3, 'banana': 2, 'orange': 2})

# Using a Counter to count the occurrences of items in a list

fruit_counts = Counter(fruits)

print(fruit_counts) # Counter({'apple': 3, 'banana': 2, 'orange': 2})

As we can see, both defaultdict and Counter can be used to count the occurrences of items in a list. However, Counter is specifically designed for this purpose and provides additional functionality, such as the ability to retrieve the most common items and perform arithmetic operations on counts. defaultdict, on the other hand, is more general-purpose and can be used for any situation where we want to specify a default value for missing keys.

## 4.5.5 Example of usage of Python Counter

Python Counter is a very useful data structure that has many practical applications. Here are some real-world use cases of using Python Counter with code examples:

*   Counting Word Occurrences: One of the most common use cases for Python Counter is counting the occurrences of words in a document. Here's an example code that reads a text file, splits it into words, and counts their occurrences using Counter:

from collections import Counter

with open('example.txt', 'r') as f:

text = f.read()

words = text.split()

word_counts = Counter(words)

print(word_counts.most_common(10))

# Output example: [('the', 7), ('of', 6), ('in', 5), ('to', 4), ('and', 3), ('a', 3), ('is', 2), ('for', 2)]

In this example, the code reads a text file named example.txt, splits it into words using the split() method, and then creates a Counter object to count the occurrences of each word. Finally, the most_common() method is used to print the ten most common words in the text file.

*   Analyzing user behavior in a web application: Python Counter can also be used to analyze user behavior in a web application. Here's an example:

from collections import Counter

# Simulate user behavior data

user_behavior = ['click', 'scroll', 'click', 'scroll', 'scroll', 'click', 'hover']

# Count the frequency of each user behavior

behavior_counts = Counter(user_behavior)

# Print the most common behaviors and their frequency

for behavior, count in behavior_counts.most_common(3):

print(behavior, count)

# Output: scroll 3 click 3 hover 1

In this example, we simulate user behavior data and use the Counter to count the frequency of each user behavior. We then print the three most common behaviors and their frequency. This type of analysis can help us understand how users interact with our web application and make data-driven decisions to improve user experience. These are just a few more examples of the many use cases of Python Counter. It's a versatile tool that can be used for a wide range of data analysis and processing tasks.

## 4.5.6 The Implementation of Counter and comparison

Python's Counter is implemented as a subclass of the dict class, which means that it inherits all the methods and properties of the dictionary data structure. However, Counter extends the dict class by adding additional methods that are useful for counting and tallying items in a collection or sequence. The core data structure of Counter is a dictionary, where each unique item in the input iterable is a key, and its count is the value. When a new item is encountered, the count for that item is incremented by one.

The data structure that is most equivalent to Python's Counter is a multiset, which is a mathematical concept that represents a collection of objects where each object may appear more than once. In a multiset, the objects are called elements, and their counts represent the number of times they appear in the collection. For instance, “C++: std::multiset” is a data structure that is most equivalent to Counter in C++. It is a container that allows for multiple instances of an element in a collection and automatically keeps track of the frequency of each element.

# 4.6 Python deque: efficient double-ended queue operations

A deque in Python (short for "double-ended queue") is a data structure that allows us to efficiently append and pop elements from both ends of a sequence. It is implemented as a dynamic array of blocks, with each block containing multiple elements, and supports O(1) time complexity for adding or removing elements from both ends of the deque. This makes deque an ideal choice for use cases that require efficient queue or stack operations. To better understand such a concept, let’s imagine we are playing a game of cards with a group of friends. As we play, we need to keep track of the cards we have in our hands and the cards we have already played. In this scenario, we can use a deque to represent our card collection. The front of the deque represents the top of our hands, and the back of the deque represents the bottom of our hands. As we draw cards from the deck, we add them to the back of the deque, and when we play a card, we remove it from the front of the deque. Using the Deque, we can efficiently add cards to our hands or remove cards from our hands during the game. The bidirectional nature of the deque allows for easy access to the top and bottom of our hands, ensuring that we can quickly draw and play cards as needed. Additionally, the deque supports operations like appending or popping elements from either end, checking the size, and accessing elements in constant time from both ends. This enables smooth card management and efficient gameplay. The deque not only resembles a card collection but also offers advantages beyond a regular queue or stack, making it a versatile data structure for various programming tasks. We can create a new deque object using the following syntax:

mydeque = deque(iterable, maxlen=None)

The iterable argument is optional and can be used to initialize the deque with an iterable sequence of elements. The maxlen argument is also optional and can be used to specify a maximum length for the deque. If maxlen is not specified or set to None, the deque has unlimited length.

A deque can be used to implement a queue, a stack, or any other data structure that requires efficient insertion and removal from both ends. Compared to a Python list, which provides similar operations but has linear time complexity for inserting or removing elements from the beginning, a deque is more efficient for scenarios where we need to perform these operations frequently.

## 4.6.1 Initializing a deque

There are several ways to initialize a deque in Python. Here are some examples:

| Initialization method | Code Example | Description |
| Empty **deque** | from collections import dequemydeque = deque() | This creates an empty **deque** object. |
| Using sequence of values | from collections import dequemylist = [1, 2, 3, 4, 5]mydeque = deque(mylist) | This creates a **deque** object initialized with the elements of **mylist**. |
| Using a maximum length | from collections import dequemydeque = deque(maxlen=3) | This creates an empty **deque** object with a maximum length of 3\. When new elements are added to the **deque** and the maximum length is exceeded, the oldest elements will be automatically removed from the deque to maintain the maximum length. |
| Using a lambda function as the default value | from collections import dequemylist = [1, 2, 3, 4, 5]mydeque = deque(mylist, maxlen=3) | This initializes a **defaultdict** with a default value of **default**. We can use any lambda function here to create a more complex default value. |
| with both a sequence of elements and a maximum length | from collections import defaultdictd = defaultdict(dict) | This creates a **deque** object initialized with the elements of **mylist** and a maximum length of 3\. When new elements are added to the **deque** and the maximum length is exceeded, the oldest elements will be automatically removed from the **deque** to maintain the maximum length. In this case, the **deque** will contain the elements [3, 4, 5]. |
| using the **extend()** or **extendleft()** methods | from collections import dequed = deque()d.extend([1, 2, 3])d.extendleft([4, 5, 6]) | It enables to Add multiple elements to the right end of the **deque**. This will create a **deque** with the elements [6, 5, 4, 1, 2, 3]. |

## 4.6.2 Iteration over a deque

We can iterate over a deque in Python using various methods. Here are some of the ways to iterate over a deque:

| Iteration method | Code Example |
| Using a for loop | from collections import dequed = deque([1, 2, 3, 4])for element in d:print(element) # Output : 1 2 3 4 |
| Using the while loop with the **popleft()** method | from collections import dequed = deque([1, 2, 3, 4])while len(d) > 0:element = d.popleft()print(element) # Output : 1 2 3 4 |
| Using the while loop with the **pop()** method | from collections import dequed = deque([1, 2, 3, 4])while len(d) > 0:element = d.pop()print(element) # Output : 4 3 2 1 |
| Using a list comprehension | from collections import dequed = deque([1, 2, 3, 4])elements = [element for element in d]for element in elements:print(element) # Output : 1 2 3 4 |
| Using the **map()** function: | from collections import dequed = deque([1, 2, 3, 4])mapped = map(lambda x: x * 2, d)for element in mapped:print(element) # Output : 2 4 6 8 |
| Using the **enumerate()** function: | from collections import dequed = deque([1, 2, 3, 4])for index, element in enumerate(d):print(index, element) # Output 01 12 23 34 |
| Using the **iter()** function and **next()** | from collections import dequed = deque([1, 2, 3, 4])iterator = iter(d)while True:try:element = next(iterator)print(element) # Output : 1 2 3 4except StopIteration:break |

## 4.6.3 Characteristic operations of deque

Here are some characteristic operations of deque in Python along with code examples:

| Operation | Code Example | Description |
| Using **appendleft()** | from collections import dequed = deque([1, 2, 3])d.appendleft(0)print(d) # Output : deque([0, 1, 2, 3]) | This method adds elements to the left of the **deque**. |
| Using **popleft()** method | from collections import dequed = deque([0, 1, 2, 3])leftmost = d.popleft()print(leftmost) # Output : 0print(d) # Output : deque([1, 2, 3]) | This method removes and returns the leftmost element of the **deque**. |
| Using **append()** method | from collections import dequed = deque([0, 1, 2])d.append(3)print(d) # Output : deque([0, 1, 2, 3]) | Adding elements to the right of the **deque**. |
| Using **pop()** method | from collections import dequed = deque([0, 1, 2, 3])rightmost = d.pop()print(rightmost) # Output : 3print(d) # Output : deque([0, 1, 2]) | Removing and returning the rightmost element of the **deque**. |
| Using **reverse()** method: | from collections import dequed = deque([0, 1, 2, 3])d.reverse()print(d) # Output : deque([3, 2, 1, 0]) | Reversing the order of elements in the **deque**. |
| Using **count()** method | from collections import dequed = deque([0, 1, 2, 3, 2, 1, 0])count = d.count(1)print(count) # Output : 2 | Counting the number of occurrences of a value in the **deque** using **count()** method. |
| Using **insert()** method | from collections import dequed = deque([0, 1, 2, 3])d.insert(2, 10)print(d) # Output : deque([0, 1, 10, 2, 3]) | Inserting an element at a specific position in the **deque**. |
| Using **extend()** method | from collections import deque# create a deque with some initial elementsd = deque([0, 1, 2])# add multiple elements to the right end of the dequed.extend([3, 4, 5])print(d) # Output : deque([0, 1, 2, 3, 4, 5])# extend the deque with elements from another dequed2 = deque([6, 7, 8])d.extend(d2)print(d) # Output : deque([0, 1, 2, 3, 4, 5, 6, 7, 8]) | Adding multiple elements to the right end of the **deque**. It takes an iterable (such as another **deque**, **list**, **tuple**, or **set**) as an argument and adds its elements to the right end of the **deque**. |

## 4.6.4 Filter the deque

We can filter a deque using the filter() function, list comprehension, or the built-in deque methods. Here are some ways to filter a deque:

*   Using the filter() function: We can use the filter() function to filter the elements of a deque based on a condition. The filter() function takes two arguments: A function that returns a boolean value, and an iterable. It returns a new iterable that contains only the elements for which the function returns True. Here's an example that uses filter() to filter a deque:

from collections import deque

d = deque([1, 2, 3, 4, 5])

# filter the elements that are greater than 2

filtered = deque(filter(lambda x: x > 2, d))

print(filtered) # Output: deque([3, 4, 5])

*   Using list comprehension: We can use a list comprehension to filter the elements of a deque based on a condition. A list comprehension is a concise way of creating a new list by applying an expression to each element of an iterable that satisfies a condition. Here's an example that uses a list comprehension to filter a deque:

from collections import deque

d = deque([1, 2, 3, 4, 5])

# filter the elements that are greater than 2

filtered = deque([x for x in d if x > 2])

print(filtered) # Output: deque([3, 4, 5])

*   Using built-in deque methods: The deque class provides several methods for filtering its elements. Here are some of the built-in methods we can use to filter a deque:

*   **deque.remove(x): Removes all occurrences of x from the deque.**
*   **deque.count(x): Returns the number of occurrences of x in the deque.**

Here's an example that uses the **remove()** method to filter a deque:

from collections import deque

d = deque([1, 2, 3, 4, 5])

# remove all elements that are equal to 2

while True:

try:

d.remove(2)

except ValueError:

break

print(d) # Output: deque([1, 3, 4, 5])

In this example, we create a **deque** with some elements and use the **remove()** method to remove all elements that are equal to 2\. We use a while loop with a try and except block to remove all occurrences of 2 from the **deque**.

## 4.6.5 Example of usage of deque

Python deque is a useful data structure that can be used in a variety of scenarios where we need to efficiently add or remove elements from the beginning or end of a collection. Here are some real-world use cases where Python deque can be used:

*   Queue Implementation: Python deque can be used to implement a queue. In a queue, elements are added to the back of the collection and removed from the front. The append() and popleft() operations of deque can be used to implement these operations efficiently. Here's an example:

from collections import deque

# create a deque to use as a queue

queue = deque()

# add elements to the back of the queue

queue.append("apple")

queue.append("banana")

queue.append("cherry")

# remove elements from the front of the queue

print(queue.popleft()) # Output: apple

print(queue.popleft()) # Output: banana

print(queue.popleft()) # Output: cherry

*   Implementing a sliding window: A sliding window is a common algorithmic technique that involves maintaining a fixed-size window over a stream of data, and processing the data within the window. Here's an example of using a deque to implement a sliding window:

from collections import deque

def sliding_window(data, window_size):

window = deque()

result = []

for i, x in enumerate(data):

window.append(x)

if i >= window_size:

window.popleft()

if i >= window_size - 1:

result.append(sum(window) / window_size)

return result

In this example, we define a sliding_window() function that takes a sequence of data and a window size as input, and returns a list of the moving averages of the data within the window. The function uses a deque to efficiently maintain the window and compute the moving averages.

## 4.6.6 The implementation of deque

The deque in Python is implemented using a doubly-linked list. A doubly-linked list is a data structure in which each element has a pointer to the next and the previous element in the list. This makes it easy to add and remove elements from both ends of the list in constant time. The implementation of deque is highly optimized for performance. The elements in a deque are stored in a continuous block of memory to reduce the overhead of pointer chasing. The deque class also provides efficient methods for appending and popping elements from both ends of the deque. In addition to the doubly-linked list, the implementation of deque also includes a block-oriented memory allocator that reduces memory fragmentation and improves performance. This allocator allocates memory for a fixed number of elements at a time, which reduces the overhead of managing small memory allocations. Overall, the implementation of deque is highly optimized for both performance and memory usage. This makes it an ideal data structure for cases where we need to add or remove elements from both ends of the collection and want to do so efficiently.

deque vs built-in list

Python deque and Python list are two data structures in Python that can be used to store collections of elements. While they share some similarities, there are several differences between the two:

*   Memory Usage: A deque is implemented as a doubly-linked list, whereas a list is implemented as an array. This means that a deque uses more memory than a list, but it provides better performance for certain operations, especially those that involve adding or removing elements from the beginning of the collection.
*   Accessing Elements: Both deque and list provide constant-time access to elements using their index. However, accessing elements in a list is slightly faster than accessing elements in a deque.
*   Adding and Removing Elements: Adding or removing elements from the beginning of a list is an expensive operation because all the other elements have to be shifted to a new position. In contrast, adding or removing elements from the beginning of a deque is a constant-time operation because it involves updating only two pointers.
*   Operations:  deque provides operations that are not available in a list, such as appendleft(), popleft(), and rotate(). These operations can be useful in certain scenarios, such as when we need to maintain a queue or a circular buffer.

deque vs doubly-linked list

A python deque and doubly-linked list are similar in that they both provide efficient operations for adding and removing elements from both ends of the data structure. However, there are some key differences between the two:

1.  Memory allocation: A deque is implemented as a collection of fixed-size memory blocks, while a doubly-linked list is implemented as a collection of nodes that are dynamically allocated on the heap. This means that a deque has better memory locality and fewer memory allocations compared to a doubly-linked list.
2.  Random access: A deque supports random access to its elements, while a doubly-linked list does not. This means that accessing an element at a particular index in a deque takes constant time, while accessing an element in a doubly-linked list takes linear time in the size of the list.
3.  Implementation complexity: A deque is more complex to implement than a doubly-linked list, as it requires a block-oriented memory allocator to efficiently manage the memory blocks. A doubly-linked list, on the other hand, is a simpler data structure that can be implemented using only pointers.
4.  Usage: A deque is typically used when we need to efficiently add or remove elements from both ends of the collection, while a doubly-linked list is used when we need to efficiently add or remove elements from the beginning or end of the collection, but not both ends.

Note: Overall, a deque is a more efficient and versatile data structure than a doubly-linked list when it comes to adding and removing elements from both ends of the collection. However, a doubly-linked list can be a simpler and more appropriate data structure for certain use cases, such as when we only need to add or remove elements from one end of the list.

# 4.7 Python namedtuple: managing structured and immutable data

Imagine we have a dataset containing information about students in a class. Each student has attributes such as their name, age, and grade. Traditionally, we might represent each student's information as a dictionary with keys representing the attributes. However, with Python's namedtuple data structure, we can think of each student as a structured entity, similar to a student ID card. Just as an ID card holds specific pieces of information about a student, a namedtuple holds specific attributes for each student.

In this case, the namedtuple acts as a structured template for storing the student's information. It defines the fields or attributes that each student object will have, such as name, age, and grade. Just as an ID card template specifies the necessary information fields, the namedtuple structure ensures that each student object follows the same structure. Using the namedtuple, we can efficiently access the attributes of each student by their field names, similar to how we can quickly identify specific details on an ID card, such as the student's name or age. The namedtuple provides the benefits of both tuples and dictionaries. It is more memory-efficient than dictionaries, as the field names are stored only once, and it retains the immutability of tuples, ensuring that the attributes of each student remain consistent. In general, namedtuple is often used in situations where a tuple with named fields is needed, such as representing database records, configuration parameters, or function arguments.

## 4.7.1 Initializing namedtuple

There are several ways to initialize a namedtuple in Python. We summarize them in the following table:

| Initialization method | Code Example |
| Using the **namedtuple()** constructor with the a list of field names | from collections import namedtuplePerson = namedtuple('Person', ['name', 'age', 'gender']) |
| Using the **namedtuple()** constructor with a string of space-separated field names | from collections import namedtuplePerson = namedtuple('Person', 'name age gender') |
| Using the **namedtuple()** constructor with an iterable of field names: | from collections import namedtuplefields = ['name', 'age', 'gender']Person = namedtuple('Person', fields) |
| Using the **_fields** attribute of an existing **namedtuple** to create a new **namedtuple** with the same field names: | from collections import namedtuplePerson = namedtuple('Person', ['name', 'age', 'gender'])Student = namedtuple('Student', Person._fields + tuple(['major'])) |

In all of these cases, a new namedtuple class is created with the specified field names, and instances of the class can be created by passing values for each field as keyword arguments:

p = Person(name='John', age=30, gender='Male')

s = Student(name='Alice', age=20, gender='Female', major='Computer Science')

## 4.7.2 Iterate over namedtuple

Once we have created a namedtuple object in Python, we can iterate over it in the same way we would iterate over any other tuple or sequence. In terms of performance, iterating over a namedtuple object in Python using a for loop is generally the most efficient approach. This is because Python tuples are optimized for indexing and iteration, and iterating over a tuple is typically faster than iterating over a list or dictionary. Here is an example of using a for loop to iterate over a namedtuple object:

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'gender'])

p = Person(name='John', age=30, gender='Male')

for element in p:

print(element)

# Output: John 30 Male

This approach is efficient since it directly accesses the elements of the namedtuple without any additional function calls or data structure conversions. However, if we need to access specific fields of the namedtuple by name, it may be more efficient to use the getattr() function and the _fields attribute to dynamically access the fields of the namedtuple:

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'gender'])

p = Person(name='John', age=30, gender='Male')

for field in Person._fields:

print(getattr(p, field))

# Output: John 30 Male

This approach is also efficient, but it involves more function calls and attribute lookups than iterating over the namedtuple directly. The most efficient approach will depend on the specific requirements of our code.

Here is another example of using a for loop to iterate over a collection of namedtuple objects:

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

for person in people:

print(person.name, person.age, person.gender)

# Output: John 30 Male Mary 25 Female David 40 Male

In the case we need to access specific fields of the namedtuple by name, it may be more efficient to use the _asdict() method to convert the namedtuple to an ordered dictionary and then iterate over the dictionary. Here is an example:

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

for person in people:

person_dict = person._asdict()

for field, value in person_dict.items():

print(field, value)

# Output: name John age 30 gender Male name Mary age 25 gender Female name David age 40 gender Male

In this example, we use the _asdict() method to convert each namedtuple object in the people collection to an ordered dictionary. We then use a nested for loop to iterate over each field and value in the dictionary. This approach can be more efficient than accessing the fields of the namedtuple directly if we need to access specific fields by name and the number of fields in the namedtuple is large. However, it involves additional function calls and data structure conversions, so it may not be the most efficient approach for all use cases.

We can also use list comprehension or generator expressions to iterate over a collection of namedtuple objects and perform some operation on each namedtuple. Here is an example using list comprehension:

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

ages = [person.age for person in people]

print(ages) # Output: [30, 25, 40]

In this example, we use list comprehension to create a new list called ages that contains the age field of each namedtuple object in the people collection. We then print the ages list to the console.

## 4.7.3 Filtering namedtuple

There are several ways to filter a collection of namedtuple objects in Python:

*   **Using a list comprehension:**

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

filtered_people = [p for p in people if p.age > 30]

print(filtered_people) # Output : [Person(name='David', age=40, gender='Male')]

In this example, we create a new list filtered_people that contains only the namedtuple objects where the age field is greater than 30.

*   Using the filter() function:

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

filtered_people = filter(lambda p: p.age > 30, people)

# Convert the filtered_people iterator to a list

filtered_people_list = list(filtered_people)

print(filtered_people_list) # Output : [Person(name='David', age=40, gender='Male')]

In this example, we use the filter() function to create an iterator that yields only the namedtuple objects where the age field is greater than 30\. We can convert the iterator to a list if we need to use the filtered data as a list.

*   Using the itertools module:

from collections import namedtuple

from itertools import filterfalse

Person = namedtuple('Person', ['name', 'age', 'gender'])

people = [

Person(name='John', age=30, gender='Male'),

Person(name='Mary', age=25, gender='Female'),

Person(name='David', age=40, gender='Male')

]

filtered_people = list(filterfalse(lambda p: p.age <= 30, people))

filtered_people_list = list(filtered_people)

print(filtered_people_list) # Output : [Person(name='David', age=40, gender='Male')]

In this example, we use the filterfalse() function from the itertools module to create a new list filtered_people that contains only the namedtuple objects where the age field is greater than 30\. The filterfalse() function returns an iterator that yields the elements of the input iterable that evaluate to False for the given predicate function. We convert the iterator to a list to get the filtered data as a list.

## 4.7.4 Main operations over namedtuple

We summarize the main operations over **namedtuple** through this code snippet:

from collections import namedtuple

# Creating a namedtuple called Point with fields x and y

Point = namedtuple('Point', ['x', 'y'])

# Creating an instance of the Point namedtuple

p = Point(1, 2)

# Converting the Point namedtuple to a dictionary

print(p._asdict()) # Output: {'x': 1, 'y': 2}

# Creating a dictionary

d = {'x': 3, 'y': 4}

# Creating a Point namedtuple from the dictionary

p = Point(**d)

print(p) # Output: Point(x=3, y=4)

# Creating two instances of the Point namedtuple

p1 = Point(1, 2)

p2 = Point(1, 2)

# Comparing the two Point namedtuples

print(p1 == p2) # Output: True

# Unpacking the fields of the Point namedtuple

x, y = p1

print(x) # Output: 1

print(y) # Output: 2

# Iterating over the fields of the Point namedtuple

for field in Point._fields:

print(field)

# Output: x y

## 4.7.5 Nested namedtuple

A nested namedtuple is a namedtuple that contains one or more fields that are also namedtuple instances. This allows us to create complex data structures that are easy to read and manipulate. To create a nested namedtuple, we can define a new namedtuple class as a field of another namedtuple. Here's an example:

from collections import namedtuple

# Define a nested namedtuple class

Person = namedtuple('Person', 'name age')

Address = namedtuple('Address', 'city state')

Contact = namedtuple('Contact', 'email phone')

# Define an outer namedtuple class that contains nested namedtuples

User = namedtuple('User', 'id name address contact')

# Create an instance of the outer namedtuple class

user = User(1, 'Alice', Address('New York', 'NY'), Contact('alice@example.com', '555-1234'))

# Access fields of the nested namedtuples

print(user.name) # Output: Alice

print(user.address.city) # Output: New York

print(user.contact.phone) # Output: 555-1234

In this example, we define three namedtuple classes: Person, Address, and Contact. We then define an outer namedtuple class “User” that contains fields of type “Person”, “Address”, and “Contact”. Finally, we create an instance of the “User” class and access fields of the nested namedtuple instances using dot notation. Nested namedtuple instances can be created and accessed in the same way as regular namedtuple instances. When defining the fields of an outer namedtuple, simply use the nested namedtuple class as the type of the field. namedtuple involving arrays can also be used to represent more complex data structures. For example, we can create a namedtuple that includes fields with nested arrays or nested namedtuple instances. Here's an example:

from collections import namedtuple

# Define a namedtuple with nested arrays and namedtuple instances

Student = namedtuple('Student', 'name: str grades: int[3] courses: Course[2]')

Course = namedtuple('Course', 'name: str professor: str')

# Create an instance of the namedtuple

s = Student('Alice', [85, 92, 78], [Course('Math', 'Dr. Smith'), Course('History', 'Dr. Jones')])

# Access the fields of the namedtuple

print(s.name) # Output: Alice

print(s.grades) # Output: [85, 92, 78]

print(s.courses[0].name) # Output: Math

print(s.courses[1].professor) # Output: Dr. Jones

In this example, we define two namedtuple classes, “Student” and “Course”. The Student class includes three fields: “Name”, “Grades”, and “Courses”. The “grades” field is an array of length 3, and the “Courses” field is an array of length 2, with each element of the courses array being an instance of the Course class. The “Course” class includes two fields: “name” and “professor”. We create an instance of the “Student” class, passing in the necessary data for the fields. We can then access the fields of the “Student” instance using dot notation, including the fields of the nested “Course” instances. Using namedtuple involving arrays and nested namedtuple instances can be useful for representing complex data structures in a concise and readable way.

## 4.7.6 Usage of namedtuple

The namedtuple data structure could be used for multiple use cases. For examples:

*   Return multiple values from a function: The namedtuple can be used to return multiple values from a function in a way that's more readable than returning a plain tuple. For example:

from collections import namedtuple

def calculate_statistics(numbers):

Stats = namedtuple('Stats', ['mean', 'median', 'mode'])

mean = sum(numbers) / len(numbers)

median = sorted(numbers)[len(numbers) // 2]

mode = max(set(numbers), key=numbers.count)

return Stats(mean, median, mode)

stats = calculate_statistics([1, 2, 3, 3, 4, 5, 5])

print(stats.mean)

print(stats.mode)

*   Data serialization: The namedtuple objects can be easily serialized to and deserialized from JSON, XML, or other data formats, making them useful for exchanging data between different systems. For example:

from collections import namedtuple

Person = namedtuple('Person', ['name', 'age', 'city'])

person = Person('John Smith', 35, 'New York')

# Serialize to JSON:

person_json = json.dumps(person._asdict())

# Deserialize from JSON:

person_dict = json.loads(person_json)

person2 = Person(**person_dict)

print(person2.city)

*   Immutable objects: The Namedtuple objects are immutable, which means they cannot be modified once they are created. This makes them useful for representing data that should not be changed, such as configuration settings. Here's an example:

from collections import namedtuple

Config = namedtuple('Config', ['debug_mode', 'logging_level', 'max_requests'])

config = Config(True, 'DEBUG', 100)

# Attempting to modify the namedtuple will result in an error:

# config.max_requests = 100

*   **Representing rows in a database:** Another use case for **namedtuple** is to represent rows in a database. Here is an example:

from collections import namedtuple

Person = namedtuple('Person', ['id', 'name', 'age'])

rows = [

Person(1, 'Alice', 25),

Person(2, 'Bob', 30),

Person(3, 'Charlie', 35)

]

for row in rows:

print(row.id, row.name, row.age)

In this example, we define a namedtuple called “Person” with three fields: “id”, “name”, and “age”. We then create a list of “Person” instances, rows, with different data for each person. We can access the data for each person using dot notation.

## 4.7.7 Namedtuple implementation

The namedtuple object consists of a factory function that returns a new subclass of tuple with named fields. It is implemented as a class factory function in the collection’s module of the Python standard library. When the namedtuple function is called, it generates a new class that subclasses tuple. The class has a “__new__” method that sets the default values for the named fields and returns a new tuple instance. The class also has a “__repr__” method that generates a string representation of the tuple with the field names.

The most equivalent data structure to namedtuple in other languages depends on the specific language, but generally, the concept of a named tuple with named fields exists in many programming languages.

*   In C++, for example, the “std::tuple” class provides a similar functionality to namedtuple. A “std::tuple” is a fixed-size collection of elements of different types, with each element accessible by its index or a named field. The “std::tuple” class also provides a similar set of operations as namedtuple, such as “std::get”, “std::tie”, and “std::make_tuple”, which can be used for accessing, unpacking, and constructing tuples.
*   In Java, the Record feature introduced in Java 14 provides a similar functionality to namedtuple. A Record is a type that consists of a fixed number of components, where each component has a name and a type. A Record is immutable and provides automatically generated methods for accessing its components.
*   In Ruby, the Struct class provides a similar functionality to namedtuple. A Struct is a simple way to create a class with a fixed set of attributes, where each attribute has a name and a type. A Struct instance is immutable and provides accessors and equality methods for its attributes.

In general, many modern programming languages provide some form of named tuple or record data structure, which can be useful for representing data with named fields in a concise and readable way.

# 4.8 Extending Python's Core Data Types: UserDict, UserList, and UserString

Python provides special classes called UserDict, UserList, and UserString, which allow programmers to create their own versions of dictionaries, lists, and strings with extra features or changes. These classes give programmers the ability to customize and modify the behavior of these basic data types to better fit their specific needs. In simpler terms, it's like having a toolkit that lets us make personalized versions of dictionaries, lists, and strings in Python.

## 4.8.1 Python UserDict

A UserDict is a class in Python's collections module that allows users to create their own custom dictionary classes. It is designed to be subclassed by users to create a custom dictionary class that behaves like the built-in dict class, but with additional or modified functionality. When creating a custom dictionary class, UserDict can be used as the base class to provide a set of default methods and attributes, including:

*   __init__(): Initializes the dictionary with the specified values.
*   __getitem__(): Gets the value associated with a given key.
*   __setitem__(): Associates a given value with a given key.
*   __delitem__(): Removes the key-value pair associated with a given key.
*   __contains__(): Checks if a given key is in the dictionary.
*   keys(): Returns a list of keys in the dictionary.
*   items(): Returns a list of key-value pairs in the dictionary.
*   values(): Returns a list of values in the dictionary.
*   get(): Gets the value associated with a given key, or a default value if the key is not present.
*   pop(): Removes and returns the value associated with a given key.
*   popitem(): Removes and returns a key-value pair from the dictionary.

By subclassing UserDict and adding additional methods and attributes, users can create a custom dictionary class that suits their specific needs. For example, users can create a custom dictionary class that automatically converts all keys to uppercase, or that restricts the types of values that can be added to the dictionary. Here is an example of how to create a custom dictionary class by subclassing UserDict:

from collections import UserDict

class MyDict(UserDict):

def __init__(self, data):

super().__init__(data)

def __setitem__(self, key, value):

super().__setitem__(key.upper(), value)

In this example, MyDict is a custom dictionary class that automatically converts all keys to uppercase. When a new key-value pair is added to the dictionary using the __setitem__() method, the key is first converted to uppercase using the upper() method before being added to the dictionary using the super().__setitem__() method.

## 4.8.2 Python UserList

A UserList is a class in Python's collections module that allows users to create their own custom list classes. It is designed to be subclassed by users to create a custom list class that behaves like the built-in list class, but with additional or modified functionality.

When creating a custom list class, UserList can be used as the base class to provide a set of default methods and attributes, including:

*   __init__(): Initializes the list with the specified values.
*   __getitem__(): Gets the value at a given index.
*   __setitem__(): Sets the value at a given index.
*   __delitem__(): Deletes the value at a given index.
*   __len__(): Returns the number of elements in the list.
*   append(): Appends a given value to the end of the list.
*   extend(): Appends the values from another list to the end of the list.
*   insert(): Inserts a given value at a given index.
*   remove(): Removes the first occurrence of a given value from the list.
*   pop(): Removes and returns the value at a given index.
*   index(): Returns the index of the first occurrence of a given value in the list.
*   count(): Returns the number of occurrences of a given value in the list.
*   sort(): Sorts the list in ascending order.
*   reverse(): Reverses the order of the elements in the list.

By subclassing UserList and adding additional methods and attributes, users can create a custom list class that suits their specific needs. For example, users can create a custom list class that automatically sorts its elements, or that allows only unique elements to be added.

Here is an example of how to create a custom list class by subclassing UserList:

from collections import UserList

class MyList(UserList):

def __init__(self, data):

super().__init__(data)

def append(self, value):

if value not in self:

super().append(value)

def sort(self):

super().sort(reverse=True)

In this example, MyList is a custom list class that only allows unique elements to be added and sorts the elements in reverse order. When a new element is added to the list using the append() method, the method first checks if the element is already present in the list using the in keyword, and only adds the element if it is not already present. When the sort() method is called on the list, the elements are sorted in reverse order using the reverse=True parameter to the super().sort() method.

## 4.8.3 Python UserString

A UserString is a class in Python's collections module that allows users to create their own custom string classes. It is designed to be subclassed by users to create a custom string class that behaves like a regular string, but with additional or modified functionality.

When creating a custom string class, UserString can be used as the base class to provide a set of default methods and attributes, including:

*   __init__(): Initializes the string with the specified value.
*   __getitem__(): Gets the character at a given index.
*   __setitem__(): Sets the character at a given index.
*   __delitem__(): Deletes the character at a given index.
*   __len__(): Returns the length of the string.
*   __str__(): Returns the string representation of the object.
*   data: A property that returns the underlying string data as a regular string.

By subclassing UserString and adding additional methods and attributes, users can create a custom string class that suits their specific needs. For example, users can create a custom string class that automatically converts all characters to uppercase, or that allows only alphanumeric characters to be added.

Here is an example of how to create a custom string class by subclassing UserString:

from collections import UserString

class MyString(UserString):

def __init__(self, data):

super().__init__(data)

def __setitem__(self, index, value):

if not value.isalnum():

raise ValueError("Only alphanumeric characters allowed")

super().__setitem__(index, value)

def upper(self):

return MyString(super().upper())

In this example, MyString is a custom string class that allows only alphanumeric characters to be added and provides a custom upper() method that returns a new MyString object with all characters converted to uppercase. When a new character is added to the string using the __setitem__() method, the method first checks if the character is alphanumeric using the isalnum() method, and raises a ValueError if it is not. When the upper() method is called on the string, a new MyString object is returned with all characters converted to uppercase using the super().upper() method.

# 4.9 Summary

In summary, this chapter provided an exploration of Python's powerful Collection module, which offers a diverse set of data structures to efficiently organize and customize data. Here are the key points we learned:

1.  **OrderedDict**: This data structure maintains the order of elements, allowing predictable traversal. It ensures that elements are accessed in the same order they were inserted, offering consistency and reliability.
2.  **defaultdict**: With this data structure, matching keys with values becomes more straightforward, even if the key doesn't exist initially. It provides a default value for missing keys, reducing the need for error handling.
3.  **ChainMap**: By combining different dictionaries, the ChainMap facilitates quick and efficient data retrieval. It acts as a single view of multiple dictionaries, simplifying searches and lookups.
4.  **Counter**: The Counter data structure is an invaluable tool for counting and analyzing the frequency of elements. It efficiently tallies occurrences, making it ideal for various statistical applications.
5.  **deque**: This data structure allows for efficient addition or removal of items from both ends of a line (double-ended queue). It is particularly useful for scenarios involving frequent queue operations.
6.  **UserDict, UserList, and UserString**: These customizable data structures enable us to modify the behavior of dictionaries, lists, and strings to suit specific requirements. They empower us to tailor data manipulation to our unique needs.

By utilizing these powerful tools, Python programming becomes more efficient, adaptable, and user-friendly. The Collection module equips programmers with versatile data structures, enhancing data organization, retrieval, and analysis.

CHAPTER 5

Mastering Numerical Data with

Python NumPy Arrays

CONTENTS

[5.1 Introduction           94](#index_split_012.html_id_Toc141625609)

[5.2 Initialize NumPy array:           95](#index_split_012.html_id_Toc141625610)

[5.3 Loop and iterate over NumPy Array           96](#index_split_012.html_id_Toc141625611)

[5.3.1 Eager iteration over NumPy arrays           96](#index_split_012.html_id_Toc141625612)

[5.3.2 Lazy iteration over NumPy arrays           97](#index_split_012.html_id_Toc141625613)

[5.4 Main operations of NumPy array           99](#index_split_012.html_id_Toc141625614)

[5.4.1 Indexing, slicing a NumPy array           99](#index_split_012.html_id_Toc141625615)

[5.4.2 Dimension and Shape manipulation           101](#index_split_012.html_id_Toc141625616)

[5.4.3 Broadcasting           103](#index_split_012.html_id_Toc141625617)

[5.4.4 Sorting NumPy Array           105](#index_split_012.html_id_Toc141625618)

[5.5 Searching and filtering information from NumPy Array           108](#index_split_013.html_id_Toc141625619)

[5.6 Real world examples of using sorting and searching methods           110](#index_split_013.html_id_Toc141625620)

[5.7 Aggregate operations for NumPy array in Python           111](#index_split_013.html_id_Toc141625621)

[5.7.1 Usual aggregate functions           111](#index_split_013.html_id_Toc141625622)

[5.7.2 Custom aggregate functions           113](#index_split_013.html_id_Toc141625623)

[5.7.3 Real-world example of using aggregating functions           113](#index_split_013.html_id_Toc141625624)

[5.8 Statistical operations for NumPy array in Python           114](#index_split_013.html_id_Hlk127981776)

[5.8.1 A real-world example of using statistical operations           115](#index_split_013.html_id_Toc141625626)

[5.9 Linear Algebra and matrix operations           116](#index_split_013.html_id_Toc141625627)

[5.9.1 Real-world example of using statistical functions           116](#index_split_013.html_id_Toc141625628)

[5.10 Summary           117](#index_split_013.html_id_Toc141625629)

# 5.1 Introduction

NumPy (Numerical Python) is a Python library that provides support for large, multi-dimensional arrays and matrices, as well as a wide variety of mathematical functions to operate on these arrays.

Python NumPy arrays are like a toolbox filled with tools designed to simplify the manipulation of numerical data. They provide programmers, data analysts, and developers with a standardized and efficient way to work with data, enabling them to write cleaner code, extract insights, and build robust applications. With NumPy arrays, we have the power to tackle complex tasks with ease and efficiency.

NumPy arrays are implemented as homogeneous, multi-dimensional arrays of fixed-size items. Each element in a NumPy array is of the same data type, and the entire array is stored as a contiguous block of memory. This design allows for efficient computation on large arrays and facilitates the use of optimized, low-level code libraries for numerical computing. NumPy arrays are more efficient and faster than Python's built-in data structures such as lists or tuples, especially for larger arrays. They are widely used in scientific computing, data analysis, and machine learning.

The NumPy array object is implemented in C, with a Python interface that provides high-level functionality and convenient syntax for working with arrays. The C code handles the low-level details of memory management, data alignment, and array indexing, while the Python interface provides a convenient and familiar programming environment for working with arrays. When we create a NumPy array, the memory for the array is allocated in a contiguous block, and the data is stored in a flat, one-dimensional array. The array's shape and any additional information such as the data type and stride (i.e., the number of bytes to step in each dimension) are stored separately from the data buffer.

Overall, the implementation of NumPy arrays is optimized for high-performance numerical computing, with a focus on efficient memory usage, fast computation, and easy integration with other scientific computing libraries.

The main characteristics of a NumPy array are described in the table and figure 5 below:

![A diagram of a rectangular object Description automatically generated with medium confidence](images/image-1.png)

Figure 5 : Numpy arrays with different dimension and shapes

| Component | Definition | Example |
| Dimension | The dimension of a NumPy array refers to the number of axes it has. For example, a 1-dimensional array has one axis, a 2-dimensional array has two axes, and so on. The size of a NumPy array is the total number of elements in the array. It is equal to the product of the dimensions of the array. Here are examples of NumPy arrays with different dimensions: |
| **One Dimensional Array:** It is also called a vector, is a simple list of values. It has only one axis and can be created using the **np.array()** function. | import numpy as npa = np.array([1, 2, 3, 4])print(a.ndim) # output : 1 |
| **Two-Dimensional Array:** It is also called a matrix, is a collection of vectors. It has two axes, rows and columns, and can be created using the **np.array()** function. | import numpy as npb = np.array([[1, 2, 3], [4, 5, 6]])print(b.ndim) # output : 2 |
| **Three-Dimensional Array:** It is a collection of matrices. It has three axes, which are referred to as depth, rows, and columns, and can be created using the **np.array()** function. | import numpy as npc = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])print(c.ndim) # Output : 3 |
| **n-Dimensional Array:** It has n axes and can be created using the **np.array()** function. In this example, we create a 4-dimensional array with a shape of (2, 3, 4, 5), meaning it has 2 layers, each with 3 matrices of size 4x5. | import numpy as npd = np.zeros((2, 3, 4, 5))print(d.ndim) # output : 4 |
| Shape | It refers to the dimensions of the array and is represented as a tuple of integers. For example, a 2-dimensional array might have a shape of (3, 4), meaning it has 3 rows and 4 columns. Here's an example of creating a 2-dimensional NumPy array with a shape of (2, 3): | import numpy as npb = np.array([[1, 2, 3], [4, 5, 6]])print(b.shape) #output (2, 3) |
| Data | The data stored in a NumPy array can be of any numerical type, such as integer, float, or complex. It is stored in a contiguous block of memory, which makes it efficient for mathematical operations | import numpy as npa = np.array([1, 2, 3]) |

Together, these components allow NumPy to efficiently store and manipulate numerical data in multi-dimensional arrays, making it a popular choice for numerical and scientific computing.

# 5.2 Initialize NumPy array

Initializing a NumPy array means creating a new array and assigning initial values to its elements. It's like setting up a blank canvas where we can start storing and manipulating data.

Think of it as creating an empty box with a specified size and shape. The array can be one-dimensional (like a row of boxes), two-dimensional (like a grid of boxes), or even multi-dimensional (like a stack of boxes). When we initialize a NumPy array, we can provide initial values to populate the array. These values can be numbers, strings, or other types of data. The initial values determine the starting content of the array and define the data type that the array will hold.

| Initialization | Code |
| **From a Python list or tuple:** We can create a NumPy array by passing a list or tuple to the **numpy.array()** function | arr = np.array([1, 2, 3, 4, 5])print(arr) # Output:# [1 2 3 4 5] |
| **Using np.ones():**This function creates a NumPy array of ones with the given shape. | import numpy as nparr = np.ones((2, 3))print(arr) #Output :# [[1\. 1\. 1.][1\. 1\. 1.]] |
| **Using np.zeros():**This function creates a NumPy array of zeros with the given shape. | import numpy as nparr = np.zeros((2, 4))print(arr) # Output:# [[0\. 0. 0\. 0.] 0\. 0\. 0\. 0.]] |
| **Using np.arange():** This function creates a NumPy array with evenly spaced values within a given interval. | import numpy as nparr = np.arange(0, 10, 2) # start, stop, stepprint(arr) # Output:# [0 2 4 6 8] |
| **Using np.linspace():** This function creates a NumPy array with evenly spaced values within a given interval, where the number of elements is specified. | import numpy as nparr = np.linspace(0, 1, 5) # start, stop, numprint(arr) #Output:# [0. 0.25 0.5 0.75 1\. ] |
| **Using np.random.rand():**This function creates a NumPy array with random values between 0 and 1 with the given shape. | import numpy as nparr = np.random.rand(2, 3)print(arr) #Output :# [[0.55391535 0.98900551 0.30267089]# [0.2093514 0.97173915 0.86466557]] |
| **Using np.random.randn():** This function creates a NumPy array with random values from a standard normal distribution with the given shape. | import numpy as nparr = np.random.randn(2, 3)print(arr) #Output :# [[-0.55047178 -1.59980146 -2.00329278]# [ 1.88497276 1.68537443 0.00422627]] |

We can also use list comprehension to create and initialize a NumPy array:

import numpy as np

my_list = [1, 2, 3, 4, 5]

my_array = np.array([x**2 for x in my_list])

print(my_array) # Output :

# [ 1 4 9 16 25]

In this example, we first create a list my_list containing some integers. Then, we use a list comprehension to create a new list containing the squares of each integer in my_list. Finally, we pass this list to the numpy.array() function to create a NumPy array my_array. Note that the output is a one-dimensional array with the same number of elements as the input list.

To create a 2D NumPy array using list comprehension, we can use nested list comprehension. Here's an example:

import numpy as np

my_list = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

my_array = np.array([[x**2 for x in row] for row in my_list])

print(my_array) # Output :

# [[ 1 4 9] [16 25 36] [49 64 81]]

In this example, we first create a nested list my_list containing some sublists. We then use nested list comprehension to create a new 2D list containing the squares of each element in each sublist of my_list. Finally, we pass this nested list to the numpy.array() function to create a NumPy array my_array. Note that the output is a 2D array with the same number of rows and columns as the input nested list.

# 5.3 Loop and iterate over NumPy array

Iterating over a NumPy array means going through each element one by one and performing operations on them. This allows us to efficiently process and analyze data. In Chapter 2, we learned about two different ways of iteration: eager evaluation and lazy evaluation. Eager evaluation is the traditional method where all elements are processed immediately. On the other hand, lazy evaluation is an advanced method where elements are processed on-demand, improving efficiency for large datasets. The good news is that the NumPy library provides both options for iteration. Let's explore them further:

## 5.3.1 Eager iteration over NumPy array

By default, iterating over a NumPy array is not considered a lazy operation. When we iterate over a NumPy array using a loop, it accesses and processes each element sequentially, which is an eager evaluation approach. The table below summarize main ways to eagerly iterate over NumPy arrays

| Iteration method | Code Example |
| **Using simple For loop:** For a two-dimensional array we can use a nested loop **‘For’** to iterate over it. | import numpy as nparr = np.array([[1, 2], [3, 4]])for row in arr:for x in row:print(x) # Output:# 1 # 2 # 3 # 4 |
| **Using flat attribute:** The flat attribute returns a 1-dimensional iterator over the array. This can be used to iterate over all the elements of the array, regardless of its shape. | import numpy as nparr = np.array([[1, 2], [3, 4]])for x in arr.flat:print(x)# Output: # 1 # 2 # 3 # 4 |
| **Using boolean indexing:** Boolean indexing allows us to select specific elements of an array based on a condition. This can be used to iterate over a subset of the array that meets a specific criterion. | import numpy as nparr = np.array([1, 2, 3, 4, 5])for x in arr[arr > 2]:print(x)# Output: # 3 # 4 # 5 |
| **Using fromiter() function:** This method allows we to create a new array by iterating over an iterable object. It creates efficiently a NumPy array from iterable data (ex. Lis, tuple, ect.) when we know the length of the iterable in advance. It avoids creating an intermediate list, which can be memory-intensive for large datasets. Instead, it directly populates the array while iterating over the iterable. | import numpy as npiterable = range(4)arr = np.fromiter(iterable, dtype=int)for x in arr:print(x)# Output: # 0 # 1 # 2 # 3 |

## 5.3.2 Lazy iteration over NumPy array

Using a lazy iteration approach can be beneficial when dealing with large arrays or when we only need to access a subset of the array's elements. It helps save memory and computational resources by evaluating elements only when needed.

There are three main functions provided by NumPy that can help any programmer to perform lazy iteration over NumPy arrays these functions are: numpy.nditer(), numpy.ndenumerate(), or numpy.ndindex(). Here is their syntax:

numpy.nditer(array, flags=['readwrite'])

numpy.ndenumerate(array)

numpy.ndindex(shape)

where:

*   array: The input NumPy array that we want to iterate over.
*   flags: Optional. Specifies the behavior of the iterator. It can take values like 'readonly', 'readwrite', 'writeonly', 'no_broadcast', etc.
*   shape: The shape of the array for which index arrays are generated.

The choice of which function (numpy.nditer(), numpy.ndenumerate(),  or numpy.ndindex()) is the best and optimal for iterating over a NumPy array depends on the specific use case and requirements. Here are examples illustrating when each function can be a preferred choice:

*   numpy.nditer() is a versatile function that allows flexible and efficient iteration over NumPy arrays. It provides various iteration modes and options, making it suitable for many scenarios. It is a good choice when we need to perform element-wise operations or modify the array values during iteration. For example:

import numpy as np

# Create a 2D numpy array

arr = np.array([[1, 2], [3, 4]])

# Iterate over the array using numpy.nditer() to perform element-wise operations

for x in np.nditer(arr, op_flags=['readwrite']):

x[...] = element * 2

print(element) # Output : 2 4 6 8

In this code, the **x[...]** syntax is used to assign the multiplied value back to the array.

This is just one example of how to use the **nditer()** function to perform element-wise operations on a NumPy array. We can use this function in a wide range of use cases, such as performing complex mathematical operations, applying custom functions to array elements, or iterating over multiple arrays simultaneously. Here's an example to illustrate how to iterate over multiple arrays simultaneously:

import numpy as np

# Create two 1D numpy arrays

a = np.array([1, 2, 3])

b = np.array([4, 5, 6])

# Create an iterator to iterate over both arrays simultaneously

iter = np.nditer([a, b])

# Iterate over the arrays and perform operations on corresponding elements

for x, y in iter:

# Perform operations involving x and y

result = x + y

print(result) # Output : 5 7 9

Note: By using the nditer() function, we can take advantage of the high-performance computing capabilities of NumPy and efficiently manipulate large amounts of data.

*   numpy.ndenumerate() is useful when we need to iterate over an array while also obtaining the index or position of each element. It provides a convenient way to access both the index and value simultaneously. It is suitable for scenarios where we need to process or analyze elements based on their positions. For example:

import numpy as np

# Create a 2D numpy array

arr = np.array([[1, 2], [3, 4]])

# Iterate over the array using numpy.ndenumerate() to access index and value

for index, element in np.ndenumerate(arr):

print(f"Index: {index}, Value: {element}") # Output :

# Index: (0, 0), Value: 1

# Index: (0, 1), Value: 2

# Index: (1, 0), Value: 3

# Index: (1, 1), Value: 4

*   **numpy.ndindex()** is helpful when we want to generate and iterate over the indices of a multi-dimensional array explicitly. It provides a convenient way to access and manipulate the indices while iterating. It is suitable for scenarios where we need fine-grained control over the indexing process. For example:

import numpy as np

# Create a 3D numpy array

arr = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

# Iterate over the array using numpy.ndindex() to access and manipulate indices

for i, j, k in np.ndindex(arr.shape):

print(f"Element at ({i}, {j}, {k}): {arr[i, j, k]}") # Output :

# Element at (0, 0, 0): 1

# Element at (0, 0, 1): 2

# Element at (0, 1, 0): 3

# Element at (0, 1, 1): 4

# Element at (1, 0, 0): 5

# Element at (1, 0, 1): 6

# Element at (1, 1, 0): 7

# Element at (1, 1, 1): 8

These examples highlight the specific use cases where each function (numpy.nditer(), numpy.ndenumerate(), and numpy.ndindex()) is a suitable and optimal choice for iterating over a NumPy array. Consider the requirements of our task, such as the need for element-wise operations, index access, or explicit index control, to determine the most appropriate function to use.

# 5.4 Main operations of NumPy array

NumPy arrays can be manipulated using a variety of operations. Some of the most common operations include:

*   **Mathematical operations:** NumPy provides a variety of mathematical operations, including addition, subtraction, multiplication, division, and exponentiation. These operations can be performed element-wise on arrays or between arrays and scalars.
*   **Aggregate functions:** NumPy provides several aggregate functions, such as sum, mean, max, min, and standard deviation, that can be used to calculate summary statistics for arrays.
*   Sorting and searching: NumPy provides functions for sorting arrays in ascending or descending order and for finding the indices of the minimum and maximum elements in an array.
*   **Indexing and slicing:** NumPy arrays can be indexed and sliced like lists, allowing us to extract subarrays and modify elements of arrays.
*   **Broadcasting:** Broadcasting allows us to perform mathematical operations between arrays with different shapes, as long as one of them has a size of 1 in a particular dimension.
*   Shape manipulation: NumPy provides functions for changing the shape of arrays, such as numpy.reshape() and numpy.ravel(), which can be used to flatten arrays or change their shape.
*   **Matrix operations:** NumPy provides functions for performing matrix operations, such as matrix multiplication and matrix transposition.
*   **Statistical operations:** NumPy provides functions for performing statistical operations, such as calculating the covariance matrix or finding the least squares solution to a system of linear equations.

These are just a few examples of the operations that can be performed on NumPy arrays in Python. The NumPy library is very rich and provides a wide range of functions for manipulating arrays and performing scientific computations.

## 5.4.1 Indexing, slicing a NumPy array

Indexing and slicing in NumPy refers to the ways in which we can access specific elements or subsets of elements from a NumPy array. Imagine we have a deck of cards, and each card represents an element in the array. Indexing is like selecting a specific card from the deck. We can use an index number to pinpoint the exact location of the card we want. In NumPy, indexing starts at 0, so the first card is at index 0, the second card is at index 1, and so on. Slicing is like taking a subset of cards from the deck. We can select a range of cards by specifying the start and end indices. The slice includes all the cards from the start index up to, but not including, the end index. The table below describe summarize the different ways for indexing and slicing NumPy arrays. The figure 6 explains this slicing concept where, for each data array, the colored cells indicate those that are selected via the indexing shown at the top of the array.

![A screenshot of a computer Description automatically generated](images/image-2.png)

Figure 6: Ways of slicing and selection from a NumPy array. The colored cells are the one selected

| Method | Code | Description |
| Simple Indexing | import numpy as nparr = np.array([1, 2, 3, 4, 5])# Access the first element of the arrayprint(arr[0]) #  Output: 1# Access the last element of the arrayprint(arr[-1]) # Output: 5# Create a two-dimensional arrayarr = np.array([[1, 2], [3, 4], [5, 6]])# Access the element in the first row and second columnprint(arr[0, 1]) # Output: 2 | In NumPy, we can index an array using square brackets **[ ]**  and provide the index value. We can also use indexing to access elements of a multi-dimensional array. In this case, we need to provide a tuple of index values.Also, we can use integer array indexing to select elements from an array using an array of indices. The indices should be a one-dimensional integer array. |
| Basic Slicing(colon operator “:”) | import numpy as np# Create a One-dimensional arraya = np.array([1, 2, 3, 4, 5, 6])b = a[1:5:2] # slice the elements from index 1 to index 4 with a step of 2print(b) # output: [2 4]# Slicing with negative indexesc = a[-4:-1] # slice the elements from the 4th last to the 2nd last elementprint(b) # output: [3 4 5]b = a[2:] # slice with a single colon, the elements from index 2 to the end of the arrayprint(b) # output: [3 4 5 6]# Create a two-dimensional arraye = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])f = a[1:3, 0:2] # slice the rows from index 1 to index 2 and columns from index 0 to index 1print(f) # output: [[4 5] [7 8]]g = a[:2, :2] # select the first two rows and columnsprint(g) # output: [[1 2] [4 5]]# Create an integer array of indicesindices = np.array([0, 1])# Select the elements using the indicesprint(arr[indices]) # Output: [[1 2] [3 4]] | In general, colon slicing in NumPy works by specifying a range of indices separated by a colon. The syntax for slicing a NumPy array is **array[start : stop : step]**, where **start** is the index of the first element, **stop** is the index of the last element (exclusive), and **step** is the interval between elements to be included in the slice. If any of these parameters are omitted, they default to the beginning of the array, the end of the array, and a step of 1, respectively. We present two examples, the first for slicing one and two-dimensional arrays and the second for slicing a three-dimensional array. |
| import numpy as np# Create a three-dimensional arraya = np.arange(24).reshape(3, 2, 4)print(a) # Output :# [ [[ 0 1 2 3]# [ 4 5 6 7]]# [[ 8 9 10 11]# [12 13 14 15]]# [[16 17 18 19]# [20 21 22 23]] ]b = a[:2, :, :] # select all elements along the first dimension up to index 2 (exclusive)print(b) # Output :# [ [[ 0 1 2 3][ 4 5 6 7]] [[ 8 9 10 11][12 13 14 15]] ]c= a[:, 0, :] # select all elements along the second dimension with just the first index (0)print(c) # Output :# [ [ 0 1 2 3] [ 8 9 10 11] [16 17 18 19] ]d = a[:, :, 1:3] # select all elements along the third dimension from the index 1 and up the index 3print(d) # Output :# [ [[ 1 2] [ 5 6]] [[ 9 10] [13 14]] [[17 18] [21 22]] ] |
| Slicing using Boolean Mask | import numpy as np# create an array of integersarr = np.array([[1, 2, 3],[4, 5, 6],[7, 8, 9]])# create a boolean mask based on a conditionmask = arr > 5# use the mask to slice the arraysliced_arr = arr[mask]print(mask) # Output : [ [False False False] [False False True] [ True True True] ]print(sliced_arr) # Output : [6 7 8 9] | To slice a NumPy array using a boolean mask, we can use the boolean mask to index the array. The boolean mask should have the same shape as the array, and the values in the mask should be **True** or **False** depending on whether we want to include or exclude the corresponding elements in the array. In this example, we created a 3x3 array of random integers and then created a boolean mask based on the condition that the values in the array are greater than 5. We then used this mask to slice the array and extract the elements that satisfy the condition. The resulting sliced array contains only elements that are greater than 5. |
| Using Ellipsis Notation | import numpy as np# Create a three-dimensional arrayarr = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])# Select the second element of the second row of the second arrayprint(arr[1, 1, 0]) # Output: 7# Select all elements in the second column of the second arrayprint(arr[..., 1]) # Output: [[2, 4], [6, 8]] | Ellipsis notation **(...)** is used to select a range of elements along multiple axes (i.e., dimensions). The ellipsis represents any number of additional axes. |

Here are additional methods that can be used for slicing and selecting from a NumPy array

*   Using np.take: We can use np.take to select elements from an array along a given axis using a list of indices. For example, np.take(arr, [0, 3, 5], axis=1) returns the elements at positions 0, 3, and 5 along the second axis of the array arr.
*   Using np.choose: We can use np.choose to select elements from an array based on a list of index arrays. For example, np.choose([0, 1, 2], arr) returns an array that contains the first element of the first row, the second element of the second row, and the third element of the third row. This function is useful when we need to choose elements from multiple arrays based on a set of indices.
*   Using np.where: We can use np.where to select elements from an array based on a condition. For example, np.where(arr > 5) returns a tuple of arrays containing the row and column indices of elements in arr that are greater than 5\. This function is useful when we need to locate the indices of elements that satisfy a given condition, while boolean slicing is useful when we want to extract the elements themselves that satisfy a given condition.
*   Using np.nonzero: We can use np.nonzero to select elements from an array that are non-zero. For example, np.nonzero(arr) returns a tuple of arrays containing the row and column indices of elements in arr that are non-zero.
*   Using np.ix_: We can use np.ix_ to select a subset of elements from an array using Boolean indexing. For example, arr[np.ix_([True, False, True], [True, False, True])] returns a subarray of arr that includes the elements in the first and third rows and the first and third columns.

## 5.4.2 Dimension and shape manipulation

Dimension and shape manipulation in NumPy refer to changing the structure and size of an existing array. It allows us to modify the number of dimensions and the size of each dimension in the array, without changing the actual data contained within the array.

Imagine we have a container with compartments, where each compartment can hold some value. The dimension of the array represents the number of compartments, and the shape represents the size of each compartment. Dimension manipulation involves changing the number of compartments or adding/removing compartments from the array. It allows us to transform a one-dimensional array into a two-dimensional array, or vice versa. It's like reorganizing the compartments in the container, grouping them differently or separating them based on our needs. Shape manipulation involves changing the size of each compartment. It allows us to resize the dimensions of the array without changing the total number of elements. It's like adjusting the size of each compartment in the container, making them bigger or smaller to accommodate different amounts of data. NumPy provides a set of functions for manipulating the dimensions as well as the shape of arrays. Here are some of the most commonly used ones:

| Dimension and shape manipulation method | Code Example | Description |
| Changing the shape of an array using reshape() function | import numpy as np# Creating a 1D arrayarr = np.array([1, 2, 3, 4, 5, 6])# Reshaping the array to a 2x3 matrixarr_reshaped = arr.reshape(2, 3)print(arr) # Output: [1 2 3 4 5 6]print(arr_reshaped) # Output: [[1 2 3] [4 5 6]] | This function returns a new array that has the same data as the original array, but with a new shape. The new shape should be compatible with the original shape, meaning that the total number of elements in both arrays should be the same. For example, if we have a 1D array with 12 elements, we can reshape it into a 2D array with 4 rows and 3 columns, or a 3D array with 2 rows, 2 columns, and 3 layers. |
| Flattening an array using **flatten()** or **ravel()** | import numpy as nparr = np.array([[1, 2, 3], [4, 5, 6]])# Using flatten()arr_flatten = arr.flatten()arr_flatten[0] = 99print(arr) # Output: [[1 2 3] [4 5 6]]print(arr_flatten) # Output: [99 2 3 4 5 6]# Using ravel()arr_ravel = arr.ravel()arr_ravel[0] = 99print(arr) # Output: [[99 2 3] [ 4 5 6]]print(arr_ravel) # Output: [99 2 3 4 5 6] | Both functions are used to convert a multidimensional array into a one-dimensional array. However, there is a subtle difference between the two:The **flatten()** function returns a copy of the input array collapsed into one dimension. The returned array is always a copy of the original array, even if it is already one-dimensional.Ehereas, the **ravel()** function returns a flattened view of the input array. If the input array is already one-dimensional, then **ravel()** will return a view of the original array. However, if the input array is multidimensional, **ravel()** will return a flattened view of the array, but it will not create a copy of the data unless necessary. In other words, if we modify the output of **ravel(),** the original array may also be modified. |
| Adding a new axis to an array using **expand_dims()** or **np.newaxis()** | import numpy as np# Create a 2D numpy arrayarr = np.array([[1, 2, 3],[4, 5, 6]])# Use np.expand_dims to add a new dimensionnew_arr_1 = np.expand_dims(arr, axis=0)# Use np.newaxis to add a new dimensionnew_arr_2 = arr[np.newaxis, :]print(arr) # Output [[1 2 3] [4 5 6]]print(new_arr_1) # Output [[[1 2 3] [4 5 6]]]print(new_arr_2) # Output [[[1 2 3] [4 5 6]]] | The **np.expand_dims()** method creates a new axis at the specified position (in this case, the first axis), while **np.newaxis** is used to add a new axis to the array. In the example, **np.newaxis** is used to add a new axis at position 0, which creates a new first axis that has a length of 1. This is equivalent to using **np.expand_dims(arr, axis=0)**.The main advantage of using **np.expand_dims** over **np.newaxis** is that **np.expand_dims** allows us to specify the position of the new axis using the axis argument. This makes it more flexible than **np.newaxis**, which can only add a new axis at the end of the array. Additionally, **np.expand_dims** can be used to add multiple new axes at once, whereas **np.newaxis** can only add one new axis at a time. |
| Concatenate two or more arrays using **concatenate()** | import numpy as np# Creating two 2D arraysarr1 = np.array([[1, 2], [3, 4]])arr2 = np.array([[5, 6], [7, 8]])# Concatenating the arrays along axis 0 (vertically)arr_concat_ver = np.concatenate((arr1, arr2), axis=0)# Concatenating the arrays along axis 1 (horizontally)arr_concat_hor = np.concatenate((arr1, arr2), axis=1)print(arr_concat_ver) # Output : [[1 2] [3 4] [5 6] [7 8]]print(arr_concat_hor) # Output : [[1 2 5 6] [3 4 7 8]] | This function is used to concatenate two or more arrays along a specified axis. Here's the basic syntax: **numpy.concatenate((array1, array2, ...), axis=0, out=None)**where the first argument consists of arrays to concatenate. They must have the same shape along the specified axis. The second argument consists of the axis along which to concatenate the arrays. If not provided, the arrays are flattened before concatenation. The third argument is an optional output array in which to place the result. |
| Reduce dimensions with size 1 from an array using **squeeze()** | import numpy as np# Create a column vectora = np.array([[1], [2], [3]])# Squeeze the vector to remove the second axisb = np.squeeze(a, axis=1)# Print the original and squeezed vectorsprint(a) #output: [[1][2][3]]print(b) #output: [1 2 3] | The method **squeeze ()** is a function used to remove single-dimensional entries (i.e., dimensions of size 1) from a NumPy array. It returns a new array with all single-dimensional entries removed. Here's the basic syntax: **numpy.squeeze(a, axis=None)** where the first argument is the input array to be squeezed and the second argument is the optional integer or tuple of integers indicating the axes to be squeezed. If this parameter is not provided, all single-dimensional entries will be removed. |
| Permutate axes of an array using **transpose()** | import numpy as np# Create a 2D array with shape (2, 3)a = np.array([[1, 2, 3], [4, 5, 6]])# Transpose the array to have shape (3, 2) by permuting the axesb = np.transpose(a, (1, 0))# Print the shapes of the original and transposed 2D arraysprint(a.shape) # output : (2,3)print(b.shape) # output : (3,2)# Create a 3D array with shape (2, 3, 4)c = np.arange(24).reshape((2, 3, 4))# # Transpose the array to have shape (4, 2, 3)d = np.transpose(c, (2, 0, 1))# Print the shapes of the original and transposed 3D arraysprint(c.shape) # output : (2,3,4)print(d.shape) # output : (4,2,3) | The **numpy.transpose()** function is used to reverse or permute the axes of a NumPy array. The basic syntax for **numpy.transpose()** is **numpy.transpose(a, axes=None)**Where the first argument is the input array to be transposed and the second argument consists of an optional tuple of axisindices indicating the desired permutation of the axes. If this parameter is not provided, the axes will be reversed. |

## 5.4.3 Broadcasting

NumPy broadcasting refers to the way in which arrays with different dimension and shapes are treated during arithmetic operations. Broadcasting allows for arithmetic operations to be performed on arrays with different shapes, without the need for explicit loops or memory copies. The simple figure below shows how using NumPy's broadcast mechanism, we can perform a simple addition operation with two arrays of different dimensions, the first a two-dimensional array of the shape (3,3) and the second a one-dimensional array of the shape (3).

Figure 7: Broadcasting operation between two NumPy arrays to execute an addition operation

![A diagram of a number Description automatically generated](images/image-3.png)

In the figure 7, the one-dimensional array y is automatically expanded to match the shape of the two-dimensional array x, resulting in a new array where each element in y is added to the corresponding elements in each row of y. The addition operation is performed element-wise, and the result is stored in the result array.

In order to correctly apply the broadcast mechanism, NumPy employs the following rules:

*   When operating on two arrays, NumPy compares their shapes element-wise. It starts with the trailing dimensions and works its way forward. Two dimensions are compatible when they are equal, or one of them is 1.
*   If the two arrays differ in their number of dimensions, the shape of the one with fewer dimensions is padded with ones on its leading (left) side.
*   If the shape of the two arrays does not match in any dimension, NumPy will raise a "ValueError: operands could not be broadcast together" exception.

Here are some code examples to illustrate these rules:

Example 1: Broadcasting with scalar values

import numpy as np

# Scalar and 1-D array

x = np.array([1, 2, 3])

y = 2

print(x + y) # Output: [3 4 5]

# Scalar and 2-D array

x = np.array([[1, 2], [3, 4]])

y = 2

print(x + y) # Output: [[3 4] [5 6]]

In this example, first, we have a 1-dimensional array x with values [1, 2, 3] and a scalar value **y** equal to 2. When we perform the operation **x + y**, broadcasting occurs. The scalar value **y** is automatically expanded or replicated to match the shape of the array **x**, resulting in an array with the same shape [2, 4, 6]. The addition operation is then applied element-wise, adding the corresponding elements of **x** and **y** together, resulting in the output [3, 4, 5]. Secondly, we have a 2-dimensional array **x** with values [[1, 2], [3, 4]] and again a scalar value y equal to 2\. Similar to before, broadcasting takes place. The scalar value **y** is expanded to match the shape of **x**, resulting in an array of the same shape [[2, 2], [2, 2]]. The addition operation is applied element-wise, resulting in the output [[3, 4], [5, 6]].

Example 2: Broadcasting with arrays of different shapes

import numpy as np

# 3-D array and 1-D array

x = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

y = np.array([1, 2])

print(x + y) # Output: [[[ 2 4] [ 4 6]] [[ 6 8] [ 8 10]]]

# 2-D array and 1-D array

x = np.array([[1, 2], [3, 4]])

y = np.array([1, 2])

print(x + y) # Output: [[2 4] [4 6]]

# 3-D array and 2-D array

x = np.array([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])

y = np.array([[1, 2], [3, 4]])

print(x + y) # Output: [[[ 2 4] [ 6 8]] [[ 6 8] [10 12]]]

In the first example, firstly, we have a 3-dimensional array x with shape (2, 2, 2) and a 1-dimensional array **y** with shape (2). When we perform the operation **x + y**, broadcasting occurs. The 1-dimensional array **y** is expanded to match the shape of **x**, resulting in an array of the same shape (2, 2, 2). The addition operation is then applied element-wise, adding the corresponding elements of **x** and **y** together, resulting in the output array [[[2, 4], [4, 6]], [[6, 8], [8, 10]]]. Secondly, we have a 2-dimensional array **x** with shape (2, 2) and a 1-dimensional array **y** with shape (2). Again, broadcasting occurs. The 1-dimensional array **y** is expanded to match the shape of **x**, resulting in an array of the same shape (2, 2). The addition operation is applied element-wise, resulting in the output array [[2, 4], [4, 6]]. Finally, we have a 3-dimensional array **x** with shape (2, 2, 2) and a 2-dimensional array **y** with shape (2, 2). Once again, broadcasting occurs. The 2-dimensional array **y** is expanded to match the shape of **x**, resulting in an array of the same shape (2, 2, 2). The addition operation is applied element-wise, resulting in the output array [[[2, 4], [6, 8]], [[6, 8], [10, 12]]].

Example 3: Broadcasting with arrays of different shapes, with leading dimension padding

import numpy as np

# 2-D array and 1-D array with leading dimension padding

x = np.array([[1, 2], [3, 4]])

y = np.array([[1], [2]])

print (x + y) # Output: [[2 3] [5 6]]

Leading dimension padding is a broadcast type operation in NumPy that allows arrays with different shapes to be combined by adding extra dimensions to one of the arrays to match the shape of the other array. In the given example, we have a 2-dimensional array **x** with shape (2, 2) and a 2-dimensional array y with shape (2, 1). The leading dimension padding occurs when we perform the operation **x + y**. Since **x** has two columns and **y** has only one column, NumPy automatically adds an extra dimension to y to match the shape of **x**. This extra dimension is added in the leading dimension (at the beginning) of **y**. So, **y** becomes a 2-dimensional array with shape (2, 1). After padding, the addition operation is applied element-wise. Each element in **x** is added to the corresponding element in y. The resulting output array has the same shape as **x**, which is (2, 2). In this specific example, the operation x + y results in the output array [[2, 3], [5, 6]]. The first element of **x(1)** is added to the first element of **y(1)**, and the second element of **x(3)** is added to the second element of **y(2)**.

In the above examples, NumPy uses broadcasting to make arithmetic operations possible between arrays with different shapes. The resulting arrays have the same shape as the largest input array.

## 5.4.4 Sorting NumPy array

Sorting operation in NumPy is essential for data analysis, numerical computations, and other tasks where the arrangement or identification of elements in an array is required. Sorting involves arranging the elements of an array in either ascending or descending order. NumPy provides functions allowing us to sort the elements of an array along a specified axis or flatten the array and sort the flattened version. Below we explore different methods and functions that NumPy provides for both sorting:

#### Sorting by ascending and descending order:

NumPy provides two functions for sorting arrays by ascending and descending order: numpy.sort() and numpy.argsort(). Here's the basic syntax for numpy.sort() and for numpy.argsort():

numpy.sort(a, axis=-1, kind='quicksort', order=None)

numpy.argsort(a, axis=-1, kind='quicksort', order=None)

The parameters are:

*   a: the input array to be sorted
*   axis: the axis along which to sort the array. By default, the last axis is used (-1).
*   kind: the sorting algorithm to use. The default is 'quicksort', but other options include 'mergesort' and 'heapsort'.
*   order: if the input is a structured array, this parameter specifies the field(s) to use for sorting.

Note: The numpy.sort() method is used to return a sorted copy of an array, while numpy.argsort() returns the indices that would sort an array. Both functions can sort arrays in ascending or descending order.

Here are some code examples of sorting 2D NumPy arrays in ascending and descending order using **numpy.sort()** and **numpy.argsort()**:

import numpy as np

# Create a 2D numpy array

a = np.array([[3, 2, 1], [6, 5, 4],[9, 8, 7]])

# Ex 1 : Sort the array along the last axis in ascending order using numpy.sort()

a_sorted = np.sort(a, axis=-1)

print(a_sorted)

# Output: [[1 2 3][4 5 6] [7 8 9]]

# Ex 2 : Get the indices that would sort the array along the last axis in ascending order using numpy.argsort()

a_sorted_indices = np.argsort(a, axis=-1)

print(a_sorted_indices)

# Output:  [[2 1 0][2 1 0] [2 1 0]]

# Ex 3 : Sort the array along the last axis in descending order using numpy.sort()

a_sorted_desc = np.sort(a, axis=-1)[:, ::-1]

print(a_sorted_desc)

# Output:[[3 2 1][6 5 4][9 8 7]]

# Ex 4 : Get the indices that would sort the array along the last axis in descending order using numpy.argsort()

a_sorted_desc_indices = np.argsort(a, axis=-1)[:, ::-1]

print(a_sorted_desc_indices)

# Output:[[0 1 2][0 1 2][0 1 2]]

In the first example, we sort the 2D array a in ascending order along the last axis (**axis=-1**) using **numpy.sort()**, and store the sorted array in **a_sorted**. We print the sorted array to confirm the result.

In the second example, we use **numpy.argsort()** to get the indices that would sort the 2D array a in ascending order along the last axis (**axis=-1**), and store the resulting array of indices in **a_sorted_indices**. We print the array of indices to confirm the result.

In the third example, we sort the 2D array a in descending order along the last axis (axis=-1) using **numpy.sort()**, and store the sorted array in **a_sorted_desc**. We use the **[:, ::-1]** indexing syntax to reverse the order of the columns in the sorted array. We print the sorted array to confirm the result.

In the fourth example, we use **numpy.argsort()** to get the indices that would sort the 2D array a in descending order along the last axis (**axis=-1**), and store the resulting array of indices in **a_sorted_desc_indices**. We use the **[:, ::-1]** indexing syntax to reverse the order of the columns in the array of indices. We print the array of indices to confirm the result.

#### Sorting by using multiple keys:

Sorting by using multiple keys in NumPy refers to the process of sorting an array based on multiple columns or criteria. In other words, it allows us to specify multiple conditions for sorting the elements of an array. When sorting with multiple keys in NumPy, we prioritize the keys in a specific order. The sorting is performed first based on the values of the first key, then based on the values of the second key, and so on.

The numpy.lexsort() method is a function that performs an indirect stable sort on multiple keys. It is useful when we want to sort an array based on multiple keys in a specific order. The function sorts the keys based on the last key first, then the second to last key, and so on, until it sorts based on the first key. This means that the sort order is based on the order of the keys provided to the function. The numpy.lexsort() function takes a sequence of keys as input and returns an array of indices that can be used to sort the original data. Here's the syntax for using numpy.lexsort():

numpy.lexsort(keys, axis=-1)

where keys parameter consists of a sequence of arrays or tuples containing the keys to sort by. The order of the keys is from the last to the first. The axis parameter specifies the axis along which to sort the data. If axis is not specified, the function assumes the data is a 1D array. Here's an example of using numpy.lexsort() to sort a 2D array based on multiple columns:

import numpy as np

# Create a 2D numpy array

a = np.array([[1, 2, 3],[3, 2, 1], [2, 3, 1], [1, 3, 2], [2, 2, 2]])

# Sort the array based on the third column, then the second column, then the first column

indices = np.lexsort((a[:, 0], a[:, 1], a[:, 2]))

# Use the indices to sort the original array

a_sorted = a[indices]

print(a_sorted) # Output: [[3 2 1] [2 3 1] [2 2 2] [1 3 2] [1 2 3]]

In the given code example, we have a 2D NumPy array a with three columns. To perform a multiple key sort, we use the np.lexsort() function. This function takes a tuple of arrays representing the keys to sort by. In this case, we pass three arrays: a[:, 0] (the first column), a[:, 1] (the second column), and a[:, 2] (the third column).

The np.lexsort() function returns an array of indices that would sort the original array based on the specified keys. These indices indicate the desired order of the rows in the sorted array. We then use these indices to sort the original array a by indexing it with a[indices]. The resulting sorted array is stored in a_sorted array. In simpler terms, the code sorts the original array a based on the values in the third column, and for rows with the same value in the third column, it further sorts them based on the values in the second column, and so on. This operation helps us arrange the rows of the array based on multiple criteria or keys.

#### Partionning of NumPy array:

Partitioning in NumPy refers to dividing an array into two or more parts based on a specified condition or index. It allows us to split an array into multiple sections or segments for further analysis or processing. To well understand this concept, imagine we have a large library with a vast collection of books. To efficiently manage and retrieve books, the library organizes them into different sections or partitions based on certain characteristics, such as genre, author, or publication date. In this scenario, the library partitions represent the partitions of a NumPy array. Each partition contains a subset of the original array's elements that satisfy a specific condition or criterion.

We use the function **numpy.partition()** which can be used to perform an in-place partition of a 1D or 2D NumPy array along a specified axis. The function returns a new array with the same shape as the original array, but with the elements rearranged such that the values in one partition are less than or equal to the values in the other partition. The basic syntax of **numpy.partition()** is:

numpy.partition(a, kth, axis=-1, kind='introselect', order=None)

The parameters are:

*   a: the input NumPy array to be partitioned.
*   kth: the k-th element to use as the pivot. If kth is an integer, the array will be partitioned such that the kth element is in its final sorted position. If kth is an array of integers, the array will be partitioned such that the elements at the indices in kth are in their final sorted position.
*   axis: the axis along which to perform the partition. If axis is not specified, the default is -1, which means the partition is performed along the last axis.
*   kind: the algorithm to use for partitioning. The default is 'introselect', which uses an adaptive algorithm that switches between quicksort and heapsort depending on the size of the input array.
*   order: the sorting order for the array. The default is None, which means the array is sorted in ascending order.

Here are some code examples to illustrate the usage of this function:

Example 1: Using numpy.partition() to partition a 1D NumPy array:

import numpy as np

# Create a 1D numpy array

a = np.array([3, 1, 4, 1, 5, 9, 2, 6, 5, 3])

# Partition the array such that the 3rd smallest element is in its final sorted position

b = np.partition(a, 2)

print(b) # Output: [1 1 2 3 5 9 4 6 5 3]

In this example, the array is partitioned such that the third smallest element (i.e., the value 2) is in its final sorted position. The function returns a new array with the same elements as the original array, but with the elements rearranged such that the first 2 elements are less than or equal to the 3rd element, and the 3rd element is less than or equal to the remaining elements.

Example 2: Using numpy.partition() to partition a 2D NumPy array along the rows:

import numpy as np

# Create a 2D numpy array

a = np.array([[3, 1, 4], [1, 5, 9], [2, 6, 5]])

# Partition the rows of the array such that the 2nd smallest element in each row is in its final sorted position

b= np.partition(a, 1, axis=1)

print(b) # Output: array([[1, 3, 4], [1, 5, 9], [2, 5, 6]])

In this example, the rows of the array are partitioned such that the 2nd smallest element in each row is in its final sorted position. The function returns a new array with the same elements as the original array, but with the elements in each row rearranged such that the first element is less than or equal to the 2nd element, and the 2nd element is less than or equal to the remaining elements.

## 5.5 Searching and filtering information from NumPy array

Searching in NumPy arrays involves finding specific values or indices within the array. NumPy provides functions allowing us to find the indices of maximum and minimum values, locate elements satisfying certain conditions, or find the indices of non-zero elements in the array. Two main functions are used for this operation which are numpy.where() and numpy.extract(). They are used to extract elements from an array that meet a specified condition. However, they have different ways of returning the elements that meet the condition. Let’s explore each of these functions;

### The numpy.where() method

The numpy.where() method is a NumPy function that returns an array of indices where a specified condition is true. It takes a single condition as an input and returns an array of indices where the condition is true. It can also take two optional arguments, x and y, which specify what values to put in the output array where the condition is true or false, respectively.

The signature of **np.where()** function is as follows:

numpy.where(condition, [x, y])

where:

*   condition: (array like, bool, required) - This is the condition on which the output values will be based.
*   x: (array-like, optional) - This is the value to be placed in the output array where the condition is True. This parameter is optional and if not provided then the output will contain only the indices where the condition is True.
*   y: (array-like, optional) - This is the value to be placed in the output array where the condition is False. This parameter is optional and if not provided then the output will contain only the indices where the condition is True.

Here's a basic example of using np.where():

import numpy as np

a = np.array([1, 2, 3, 4, 5, 6])

b = np.where(a > 3)

print(b) # Output : (array([3, 4, 5], dtype=int64),)

In this example, we create a NumPy array a with six elements. We use **np.where()** to find the indices where the elements of a are greater than 3\. The function returns a tuple containing a single array of indices where the condition is true, which is **array([3, 4, 5])**. This means that the elements at indices 3, 4, and 5 in a are greater than 3\. We can also use the optional **x** and **y** arguments to specify what values to put in the output array where the condition is true or false, respectively. Here's an example:

import numpy as np

a = np.array([1, 2, 3, 4, 5, 6])

b = np.where(a > 3, "far", "near")

print(b) #output: ['near' 'near' 'near' 'far' 'far' 'far']

In this example, we use **np.where()** to create a new array b based on the condition **a > 3**. Wherever the condition is true, the value **'far'** is placed in the corresponding element of **b**. Wherever the condition is false, the value **'near'** is placed in the corresponding element of **b**. The resulting array **b** is **['small' 'small' 'small' 'big' 'big' 'big']**.

The np.where() method is a versatile function that can be used in many different ways to create new arrays based on specified conditions. The output of np.where() depends on the arguments passed to it:

*   If only the condition argument is passed, then it returns a tuple of arrays containing the indices where the condition is True.
*   If both condition and x arguments are passed, then it returns an array of the same shape as condition where the values corresponding to the True condition are replaced by the values from x.
*   If all the three arguments condition, x, and y are passed, then it returns an array of the same shape as condition where the values corresponding to True condition are replaced by the values from x, and the values corresponding to False condition are replaced by the values from y.

Here's an example of using np.where() with a complex condition and output:

import numpy as np

a = np.array([1, 2, 3, 4, 5, 6])

b = np.array([10, 20, 30, 40, 50, 60])

c = np.where((a > 3) & (b < 40), a * 2, b)

print(c) # Output [10 20 30 8 10 12]

In this example, we create two NumPy arrays a and b with six elements each. We use np.where() to create a new array c based on the condition (a > 3) & (b < 40). This condition is true where the elements of a are greater than 3 and the elements of b are less than 40\. Wherever the condition is True, the value a * 2 is placed in the corresponding element of c. Wherever the condition is False, the value from the corresponding element of b is placed in the corresponding element of c. The resulting array c is [10 20 30 8 10 12].

**Note** : Note that the condition can be arbitrarily complex, using any combination of logical and comparison operators. The output can also be arbitrarily complex, using any combination of arrays and scalars, as long as the dimensions match up. Now let’s explore the second main function for searching in NumPy array:

### The numpy.extract() method

The numpy.extract() method  is a function that returns a 1D array of elements that meet the specified condition. It can be used to extract a subset of the original array that meets the condition.

The signature of **numpy.extract()** function is as follows:

numpy.extract(condition, arr)

where:

*   **condition: (**array_like) - This is the boolean condition on the input array. Only those elements corresponding to **True** in this array are returned.
*   **arr: (**array_like) - This is the input array from which elements are extracted based on the condition.

The output of **numpy.extract()** is a 1-D array containing the elements of **arr** that satisfy the given condition. The output array is a flattened version of the input array.

Note : Note that numpy.extract() is equivalent to arr[condition], but it always returns a 1-D array, whereas arr[condition] returns an array of the same shape as the input array. Here's an example of how to use numpy.extract() to filter an array based on a condition:

import numpy as np

# create an array of random integers

arr = np.random.randint(1, 10, size=10)

# create a boolean mask to filter the array

mask = arr % 2 == 0 # select even numbers

# use extract() to filter the array using the mask

filtered_arr = np.extract(mask, arr)

# print the original and filtered arrays

print("Original array:", arr) # Output : [2 9 6 4 2 1 8 7 1 9]

print("Filtered array:", filtered_arr) # Output : [2 6 4 2 8]

In this example, we first create an array of 10 random integers between 1 and 10 using numpy.random.randint(). We then create a boolean mask that selects only the even numbers in the array. We use numpy.extract() to filter the array based on this mask, creating a new array that contains only the even numbers. Finally, we print both the original array and the filtered array to confirm that the filtering was successful.

Here are some other functions commonly used for searching information from a NumPy array:

1\. np.argmax(array) and np.argmin(array):

*   Return the indices of the maximum and minimum values in the array, respectively.
*   Example: np.argmax(a) returns the index of the maximum value in array a.

2\. np.nonzero(array):

*   Returns the indices of the nonzero elements in the array.
*   Example: np.nonzero(a) returns the indices of the nonzero elements in array a.

3\. np.searchsorted(array, value):

*   Returns the index where a value should be inserted in a sorted array to maintain sorted order.
*   Example: np.searchsorted(a, 3) returns the index where the value 3 should be inserted in array a to maintain sorted order.

These functions provide different ways to search for specific information in a NumPy array. We can utilize them based on our requirements to extract relevant data, find specific indices, or perform operations based on search results.

## 5.6 Real world examples of using sorting and searching methods

**Example 1:** We suppose we have a NumPy array representing the number of likes and comments for a set of social media posts. We could use NumPy's sorting and searching operations to identify the most popular posts or the posts with the most engagement. Here's an example code snippet that demonstrates how to use NumPy to sort and perform searching operations on a social media data array:

import numpy as np

# array representing the number of likes and comments for a set of social media posts

data_array = np.array([[100, 50],

[200, 75],

[50, 30],

[150, 100]])

# sort the data array in descending order based on the number of likes

sorted_array = data_array[data_array[:, 0].argsort()][::-1]

# find the indexes of posts with more than 100 likes

like_indexes = np.where(data_array[:, 0] > 100)[0]

# find the indexes of posts with more than 50 comments

comment_indexes = np.where(data_array[:, 1] > 50)[0]

print("Sorted data array:\n", sorted_array)

#Output : Sorted data array:

# [[200 75]

# [150 100]

# [100 50]

# [50 30]]

print("Indexes of posts with more than 100 likes:", like_indexes)

#Output : Indexes of posts with more than 100 likes: [1 3]

print("Indexes of posts with more than 50 comments:", comment_indexes)

#Output : Indexes of posts with more than 50 comments: [1 3]

In this example, we use NumPy's **argsort** function to sort the **data_array** in descending order based on the number of likes, and we use the where function to find the indexes of posts with more than 100 likes or more than 50 comments. This information can help social media managers understand which posts are most popular or engaging with their audience.

**Example 2:** Medical images such as X-rays, CT scans, and MRI scans are commonly used to diagnose and treat various medical conditions. When analyzing medical images, it is often necessary to sort and search for specific features or regions of interest within the images. For instance, suppose we have a dataset of MRI brain images for patients with a particular neurological disorder. We want to identify the patients with the largest and smallest brain volumes in the dataset and locate any abnormalities or lesions in their brain images.

Here's how we can do it with NumPy:

import numpy as np

# load the MRI brain images data as a numpy array

brain_images = np.load('brain_images.npy')

# calculate the brain volumes for each patient by summing the voxel values in each image

brain_volumes = np.sum(brain_images, axis=(1,2,3))

# sort the brain volumes in ascending order and get the indices

sorted_volumes = np.argsort(brain_volumes)

# get the patient with the smallest and largest brain volumes

patient_small_brain = sorted_volumes[0]

patient_large_brain = sorted_volumes[-1]

# locate any abnormalities or lesions in the brain images of the selected patients

abn_small_brain = np.where(brain_images[patient_small_brain] < 70)

abn_large_brain = np.where(brain_images[patient_large_brain] > 250)

# print the results

print(f"Patient with the smallest brain volume: {patient_small_brain}")

print(f"Patient with the largest brain volume: { patient_large_brain}")

print(f"Abnormalities in the brain image of patient { patient_small_brain }: { abn_small_brain }")

print(f"Abnormalities in the brain image of patient { patient_large_brain }: { abn_large_brain}")

In this code, we first load the MRI brain images data as a NumPy array using the **np.load** function. We then calculate the brain volumes for each patient by summing the voxel values in each image along the 1st, 2nd, and 3rd axes using the **np.sum** function.

Next, we sort the brain volumes in ascending order using the **np.argsort** function and get the indices. We then use the sorted indices to get the patient with the smallest and largest brain volumes. Finally, we use the **np.where** function to locate any abnormalities or lesions in the brain images of the selected patients. In this example, we assume that abnormalities have voxel values less than 50 and lesions have voxel values greater than 200\. By identifying the patients with the smallest and largest brain volumes and locating any abnormalities or lesions in their brain images, the medical professional can better diagnose and treat the neurological disorder.

# 5.7 Aggregate operations for NumPy array in Python

Aggregate operations for NumPy arrays involve performing computations or calculations that summarize or aggregate the data in the array. These aggregate operations allow us to extract valuable statistical information from the array, such as the overall sum, average, spread, or distribution of the data. They provide a way to summarize and analyze the contents of the NumPy array efficiently and effectively.

## 5.7.1 Usual aggregate functions

NumPy provides a number of aggregate functions that can be used to summarize and analyze data in arrays. Here are some of the most commonly used aggregate functions:

| Method | Code Example | Description |
| Calculate minimum and maximum | import numpy as npa = np.array([[1, 2, 3], [4, 5, 6]])# Find the minimum and maximum values in the arraymin_all = np.min(a)max_all = np.max(a)print(min_all) #Output : 1print(max_all) #Output : 6# Find the minimum and maximum values in each rowmin_rows = np.min(a, axis=1)max_rows = np.max(a, axis=1)print(min_rows) #Output : [1 4]print(max_rows) #Output : [3 6]# Find the minimum and maximum values in each columnmin_cols = np.min(a, axis=0)max_cols = np.max(a, axis=0)print(min_cols) #Output : [1 2 3]print(max_cols) #Output : [4 5 6] | The **np.min()** function returns the minimum value in the array or along a specific axis.The **np.max()** function returns the maximum value in the array or along a specific axis. |
| Calculate the Sum and the average | import numpy as nparr = np.array([[1, 2], [3, 4]])# Sum and mean of all elementsprint(np.sum(arr)) # Output: 10print(np.mean(arr)) # Output: 2.5# Sum and mean of elements along axis 0print(np.sum(arr, axis=0)) # Output: [4 6]print(np.mean(arr, axis=0)) # Output: [2. 3.]# Sum of elements along axis 1print(np.sum(arr, axis=1)) # Output: [3 7]print(np.mean(arr, axis=1)) # Output: [1.5 3.5] | The **np.sum()** function computes the sum of all elements in the array or along a specific axis.The **np.mean()** function computes the arithmetic mean of all elements in the array or along a specific axis. |
| Calculate The variation and the standard deviation | import numpy as nparr = np.array([[1, 2], [3, 4]])# Variance of all elementsprint(np.var(arr)) # Output: 1.25print(np.std(arr)) #Output: 1.118033# Variance of elements along axis 0print(np.var(arr, axis=0)) # Output: [1. 1.]print(np.std(arr, axis=0)) # Output: [1. 1.]# Variance of elements along axis 1print(np.var(arr, axis=1)) #Output: [0.25 0.25]print(np.std(arr, axis=1)) #Output: [0.5 0.5] | The **var()** function returns the variance of the elements in an array. It can be used to find the spread of the elements in an array.The **std()** function returns the standard deviation of the elements in an array. It can be used to find the spread of the elements in an array. |

There several other aggregate operations that could be applied to the NumPy arrays with the same ways it is described in the table above. Here we cite some of them:

*   Count of non-zero values np.count_nonzero(): Counts the number of non-zero elements in the array.
*   Count of unique values np.unique: Counts the number of unique elements in the array.
*   Cumulative sum np.cumsum: Calculates the cumulative sum of the elements in the array.
*   Cumulative product np.cumprod: Calculates the cumulative product of the elements in the array.
*   Range np.arange: Calculates the difference between the maximum and minimum values in the array.

## 5.7.2 Custom aggregate functions

If the built-in NumPy functions do not meet our specific needs, we have the flexibility to define custom aggregation functions using NumPy's np.vectorize() function or by using loops and conditional statements in Python :

*   Using **np.vectorize()** allows us to create a vectorized version of our custom function, which can be applied element-wise to the array. This can lead to improved performance compared to traditional loops. Here's an example of defining a custom aggregation function that returns the square of the element if it is positive, otherwise returns 0 using **np.vectorize():**

import numpy as np

def custom_function(x):

# Custom logic to perform aggregation

# Example: return the square of the element if it is positive, otherwise return 0

return x**2 if x > 0 else 0

# Vectorize the custom function

vectorized_func = np.vectorize(custom_function)

# Create a numpy array

array = np.array([1, -2, 3, -4, 5])

# Apply the custom aggregation function element-wise to the array

result = vectorized_func(array)

print(result) # Output: [1 0 9 0 25]

In this example, we use **np.vectorize()** to create a vectorized function **custom_function** that applies the logic defined inside it to each element of the input array. In this case, the logic is squaring the element if it is positive, otherwise returning 0. When the function is applied element-wise to the array, it produces the output **[1, 0, 9, 0, 25]**.

*   Alternatively, we can use traditional loops and conditional statements to define our custom aggregation function. This approach provides more flexibility but may be slower for large arrays compared to vectorized functions.

import numpy as np

def custom_function(array):

# Custom logic to perform aggregation using loops and conditionals

result = 0

for element in array:

if element > 0:

result += element**2

return result

# Create a numpy array

array = np.array([1, -2, 3, -4, 5])

# Apply the custom aggregation function

result = custom_function(array)

print(result) # Output: 35

The second code snippet defines the custom_function to aggregate the elements of the input array using loops and conditionals. It initializes a result variable to 0 and iterates over each element in the array. If the element is positive, it squares it and adds it to the result. Finally, it returns the computed result, which in this case is 35\. The second code snippet performs the aggregation by looping through the elements and conditionally updating the result variable.

## 5.7.3 Real-world example of using aggregating functions

Suppose we have a dataset of exam scores for a class of students, where each row represents a student and each column represents a subject such as math, science, and history. We want to analyze the performance of the students in each subject and identify the top-performing and bottom-performing students in each subject.

import numpy as np

# generate random exam scores data

data = np.random.randint(low=50, high=100, size=(50, 3))

# calculate the mean and standard deviation of each subject

means = np.mean(data, axis=0)

stds = np.std(data, axis=0)

# sort the data by each subject in descending order

math_sort = data[:, 0].argsort()[::-1]

science_sort = data[:, 1].argsort()[::-1]

history_sort = data[:, 2].argsort()[::-1]

# get the top 5 and bottom 5 students in each subject

top_math = math_sort[:5]

bottom_math = math_sort[-5:]

top_science = science_sort[:5]

bottom_science = science_sort[-5:]

top_history = history_sort[:5]

bottom_history = history_sort[-5:]

In this code, we first generate a 50x3 NumPy array of random exam scores using the np.random.randint function. We then use np.mean and np.std to calculate the mean and standard deviation of each subject, i.e., math, science, and history, by taking the mean and standard deviation of each column along the 0th axis. Next, we sort the data by each subject in descending order using the argsort method with the [::-1] slicing to reverse the order. We then extract the top 5 and bottom 5 students in each subject by indexing the sorted arrays. Finally, we print the results in a formatted way. By analyzing the exam scores data and identifying the top-performing and bottom-performing students in each subject, the teacher can provide appropriate feedback and support to the students to improve their performance.

# 5.8 Statistical operations for NumPy array in Python

NumPy provides several functions for performing statistical operations on arrays in Python. Here are some of the most commonly used statistical operations:

| Method | Code Example | Description |
| Calculate Correlation | import numpy as np#compute correlation beween two 1D arraysa = np.array([1, 2, 3, 4, 5])b = np.array([5, 4, 3, 2, 1])print(np.corrcoef(a, b)) # Output: [[ 1\. -1.], [-1\. 1.]]# create two 2D arrays of random valuesx = np.random.rand(3, 2)y = np.random.rand(3, 2)# compute the correlation matrix for the columns of x and ycorr_matrix = np.corrcoef(x, y, rowvar=False)print(corr_matrix) #Output:# [[ 1. 0.45126203 -0.72196935 0.87957935]# [ 0.45126203 1\. 0.29167067 0.82147798]# [-0.72196935 0.29167067 1\. -0.30584447]# [ 0.87957935 0.82147798 -0.30584447 1\. ]] | **numpy.corrcoef(x, y=None, rowvar=True):** is used to compute the correlation coefficient between two or more arrays. Where **x** is a required input array or sequence of arrays and **y**: is an optional input array or sequence of arrays. If provided, the matrix of correlation coefficients is computed for the corresponding columns of **x** and **y**.**rowvar:** Optional. A Boolean indicating whether each row of **x** represents a variable and each column a single observation (**True**, by default), or vice versa (**False**).The returned matrix is symmetric and has a shape of **(N, N)**, where **N** is the number of variables or observations. The diagonal of the matrix contains 1, representing the correlation of each variable with itself. The off-diagonal elements contain the correlation coefficients between pairs of variables. |
| Calculate Covariance | import numpy as npa = np.array([1, 2, 3, 4, 5])b = np.array([5, 4, 3, 2, 1])print(np.cov(a, b))# Output [[2.5, -2.5], [-2.5, 2.5]] | **numpy.cov():** A function that takes an input array or sequence of arrays and computes the covariance matrix. By default, it assumes that each row represents a variable, and each column represents an observation. However, the user can specify whether the input arrays should be interpreted as variables or observations by setting the **rowvar** parameter to **True** or **False**. |
| Generate polynomial function | import numpy as npx = np.array([0, 1, 2, 3, 4, 5])y = np.array([1.2, 3.4, 4.5, 6.7, 8.9, 10.1])coeffs = np.polyfit(x, y, 2)print(coeffs)# Output: [ 0.2125, 0.7500, 1.0500] | **numpy.polyfit():** It is used to fit a polynomial of a specified degree to a set of data points. The function takes in three arguments: **numpy.polyfit(x, y, deg)** where **x** is a 1-D array representing the x-coordinates of the data points, **y** is also a 1-D array representing the y-coordinates of the data points and deg is an integer representing the degree of the polynomial to fit the data. The function returns an array of coefficients that define the polynomial in descending order of degree. For example, the coefficient **array [a, b, c]** corresponds to the polynomial **a*x^2 + b*x + c.** |
| Generate Linear regression function | import numpy as npx = np.array([0, 1, 2, 3, 4, 5])y = np.array([1.2, 3.4, 4.5, 6.7, 8.9, 10.1])slope, intercept, rvalue, pvalue, stderr = np.linregress(x, y)print("Slope:", slope)print("Intercept:", intercept)print("Correlation coefficient:", rvalue)print("Two-sided p-value:", pvalue)print("Standard error:", stderr)# Outputs#Slope: 1.82#Intercept: 1.1200000000000006#Correlation coefficient: 0.9979653993825058#Two-sided p-value: 1.2433433296861903e-09#Standard error: 0.06346837117092917 | **numpy.linregress():** This function returns the linear regression between the elements in two arrays.It takes in two arguments: **numpy.linregress(x, y)**Where **x**: is a 1-D array representing the x-coordinates of the data points, **y** is a 1-D array representing the y-coordinates of the data points.The function returns a tuple of five values:- **slope:** The slope of the regression line.- **intercept:** The y-intercept of the regression line.- **rvalue:** The correlation coefficient between **x** and **y**.- **pvalue:** The two-sided p-value for a hypothesis test whose null hypothesis is that the slope is zero.- **stderr:** The standard error of the estimated gradient.The **numpy.linregress()** function uses the least squares method to fit a straight line to the data points. The slope and intercept of the regression line are calculated using the following formulas: |

These are some of the most commonly used statistical operations for NumPy arrays in Python. They provide a powerful and flexible way to perform data analysis and make statistical inferences from arrays of data.

5.8.1 A real-world example of using statistical operations

Suppose we are a data analyst for a healthcare company, and we are given a CSV file containing information about patients' health records. Our task is to analyze the data and find the correlation between patients' age and blood pressure. To accomplish this task, we can use NumPy to read the CSV file into a NumPy array, perform advanced statistics operations on the array, and save the results to a new CSV file. Here's some example code:

import numpy as np

import csv

# read the CSV file into a numpy array

with open('patient_data.csv', newline='') as csvfile:

reader = csv.reader(csvfile)

data = np.array([row for row in reader])

# extract the age and blood pressure columns from the data

age = data[:, 0].astype(int)

blood_pressure = data[:, 1].astype(float)

# calculate the correlation between age and blood pressure

correlation = np.corrcoef(age, blood_pressure)[0, 1]

# save the results to a new CSV file

with open('patient_stats.csv', 'w', newline='') as csvfile:

writer = csv.writer(csvfile)

writer.writerow(['Correlation between age and blood pressure:', correlation])

In this example, we first read the CSV file into a NumPy array using the CSV module and **np.array**. We then extract the age and blood pressure columns from the data using array indexing and type conversion. We calculate the correlation between age and blood pressure using **np.corrcoef**. Finally, we save the results to a new CSV file using the CSV module and writerow. Note that the code assumes that the CSV file has the following format: **Age Blood Pressure**. If our CSV file has a different format, we may need to modify the code accordingly.

# 5.9 Linear algebra and matrix operations

Linear algebra operations are fundamental operations in machine learning and data science. NumPy is a popular library in Python used for linear algebra computations. Here are some main linear algebra operations with NumPy array along with code examples:

| Method | Code Example | Description |
| Matrix multiplication | import numpy as npa = np.array([[1, 2], [3, 4]])b = np.array([[5, 6], [7, 8]])matrix_product = np.matmul(a, b)print(matrix_product) # Output: [[19, 22], [43, 50]] | Matrix multiplication is the process of multiplying two matrices by computing the dot product of the rows of the first matrix with the columns of the second matrix. |
| Matrix determinant | import numpy as npa = np.array([[1, 2], [3, 4]])det_a = np.linalg.det(a)print(det_a) # Output: -2.0 | The determinant of a square matrix is a scalar value that can be used to determine if the matrix has an inverse. |
| Matrix inverse | import numpy as npa = np.array([[1, 2], [3, 4]])inv_a = np.linalg.inv(a)print(inv_a) # Output: [[-2\. , 1. ], [ 1.5, -0.5]] | The inverse of a square matrix is a matrix that when multiplied by the original matrix results in the identity matrix. |
| Generate Eigenvalues and eigenvectors | import numpy as npa = np.array([[1, 2], [3, 4]])eigenvalues, eigenvectors = np.linalg.eig(a)print("Eigenvalues: ", eigenvalues)# Output: [(-0.3722813232690143+0j), (5.372281323269014+0j)]print("Eigenvectors: ", eigenvectors)# Output: [[-0.82456484 -0.41597356], [ 0.56576746 -0.90937671]] | This code uses the **np.linalg.eig()** function from NumPy's linear algebra module to calculate the eigenvalues and eigenvectors of the matrix **a**. Eigenvalues are special numbers associated with a matrix, and eigenvectors are special vectors that correspond to those eigenvalues. They have important applications in various fields, such as physics, engineering, and data analysis. The **np.linalg.eig()** function calculates the eigenvalues and eigenvectors of the input matrix a and returns them as separate arrays. The variable eigenvalues will store the calculated eigenvalues, and eigenvectors will store the corresponding eigenvectors. |

5.9.1 Real-world example of using statistical functions

Suppose we are a data scientist for a financial company, and we are working on a project that involves analyzing the performance of various stocks in a portfolio. We have a dataset with the daily returns of 5 stocks over the past year, represented as a 365x5 NumPy array. We want to use linear algebra operations to calculate the expected return and risk of the portfolio, which can help us optimize the portfolio's performance. Here's some example code:

import numpy as np

# load the dataset from a CSV file into a numpy array

data = np.loadtxt('stock_returns.csv', delimiter=',')

# calculate the mean returns and covariance matrix using numpy's built-in functions

mean_returns = np.mean(data, axis=0)

cov_matrix = np.cov(data, rowvar=False)

# set the weights of the portfolio

weights = np.array([0.2, 0.2, 0.2, 0.2, 0.2])

# calculate the expected return of the portfolio using dot product

expected_return = np.dot(weights, mean_returns)

# calculate the risk of the portfolio using matrix multiplication

risk = np.sqrt(np.dot(weights, np.dot(cov_matrix, weights.T)))

# print the expected return and risk of the portfolio

print('Expected Return:', expected_return)

print('Risk:', risk)

In this example, we first load the dataset from a CSV file using **np.loadtxt**. We then use **np.mean** and **np.cov** to calculate the mean returns and covariance matrix of the stocks. The **axis=0** and **rowvar=False** arguments indicate that the mean and covariance should be calculated across the columns of the dataset. We set the weights of the portfolio using a 1D NumPy array. We calculate the expected return of the portfolio using the dot product of the weights and mean returns. We calculate the risk of the portfolio using matrix multiplication of the weights, covariance matrix, and the transpose of the weights. Finally, we print the expected return and risk of the portfolio using print. By analyzing the expected return and risk of the portfolio, we can make informed decisions about which stocks to include in the portfolio and in what proportions. For example, if we find that the expected return is high but the risk is also high, we may want to adjust the weights to reduce the risk.

# 5.10 Summary

In conclusion, this chapter has provided a comprehensive exploration of NumPy array operations, a vital component in Python's data processing toolkit. We have covered a wide range of key topics, including array initialization, iteration techniques, and essential element-wise operations.

Our investigation into eager and lazy iteration approaches has demonstrated their relevance in optimizing data processing, offering flexibility and efficiency in handling large datasets. Moreover, we have extensively explored main array operations, helping us to perform mathematical computations and broadcasting operations with ease.

The understanding of indexing, slicing, and dimension manipulation has facilitated precise data extraction and reshaping, enhancing data organization and manipulation capabilities. Sorting and searching methods have proved invaluable in data organization and analysis, while aggregate functions have allowed us to derive meaningful insights from array data.

Furthermore, our exploration of statistical operations has enriched our data analysis capabilities, empowering us to draw inferences and identify patterns in the data. The chapter also revealed the significance of linear algebra and matrix operations in handling complex mathematical computations.

Overall, this chapter has equipped us with a solid foundation in NumPy array operations, arming us with powerful tools to handle numerical data tasks efficiently.

CHAPTER 6

The Essence of Series and Time Series in Python

CONTENTS

[6.1 Introduction           119](#index_split_015.html_id_Toc141562049)

[6.2 Pandas series           119](#index_split_015.html_id_Toc141562050)

[6.2.1 Initializing Pandas Series           120](#index_split_015.html_id_Toc141562051)

[6.2.2 Indexing and slicing Pandas series           121](#index_split_015.html_id_Toc141562052)

[6.2.3 Iteration over Pandas Series           123](#index_split_015.html_id_Toc141562053)

[6.2.4 Filtering and selecting Pandas Series           125](#index_split_015.html_id_Toc141562054)

[6.2.5 Sorting Pandas series           127](#index_split_015.html_id_Toc141562055)

[6.2.6 Aggregation over Pandas series           128](#index_split_015.html_id_Toc141562056)

[6.2.7 Pandas windows functions           130](#index_split_015.html_id_Toc141562057)

[6.3 Pandas Time series           133](#index_split_015.html_id_Toc141562058)

[6.3.1 Select and slice a Pandas time series           133](#index_split_015.html_id_Toc141562059)

[6.3.2 Time shifting           134](#index_split_015.html_id_Toc141562060)

[6.3.3 Resampling of Pandas time series           135](#index_split_015.html_id_Toc141562061)

[6.3.4 Handling time zones           137](#index_split_015.html_id_Toc141562062)

[6.4 Summary           138](#index_split_015.html_id_Toc141562063)

# 6.1 Introduction

In today's data-driven era, the ability to effectively analyze and interpret vast amounts of information is paramount. This is where series and time series, along with the mastery of these concepts by programmers, data analysts, and developers, play a crucial role.

Series, a fundamental data structure in Pandas, provides a powerful tool for organizing and manipulating data. It acts as a backbone for storing and accessing information, similar to the way a library catalog organizes books by title, author, or genre. By mastering series, programmers gain the ability to efficiently handle data, enabling them to perform operations like filtering, aggregation, and transformation with ease.

Time series takes the analysis a step further by introducing the dimension of time. It represents a sequence of data points recorded over regular intervals, such as hourly, daily, or monthly. Just as a historian studies the chronology of events to understand patterns and trends, time series analysis allows us to uncover valuable insights hidden within temporal data. This is particularly important for making predictions, identifying seasonality, detecting anomalies, and understanding how data evolves over time.

For data analysts, a deep understanding of series and time series is indispensable. These concepts provide the framework for exploring, visualizing, and extracting meaningful information from complex datasets. By employing statistical techniques, data analysts can uncover patterns, correlations, and trends that can drive strategic decision-making. They can identify market trends, forecast demand, optimize resource allocation, and provide valuable insights to guide business strategies.

Developers, too, greatly benefit from mastering series and time series. They have the opportunity to build sophisticated applications and systems that leverage historical data to deliver intelligent solutions. By integrating time-aware algorithms and predictive models, developers can create real-time monitoring tools, forecasting systems, and recommendation engines. This empowers businesses to make data-driven decisions, automate processes, and enhance overall efficiency.

In this chapter, we will learn how to use Pandas to manipulate and analyze series and time series data. It's an important skill for working with data effectively and extracting useful insights.

# 6.2 Pandas series

Pandas is a popular Python library that helps us work with data more easily. It introduces two main things called series and DataFrame. Let's focus on series for now.

A series is like a special container that can hold different types of data, such as numbers or words. It's similar to a column in a table or a single variable in programming. One cool thing about series is that each piece of data has a unique label, like a name tag. This makes it easy to find and work with specific data points using these labels. For example, imagine we have a series called "temperatures" that stores the daily temperature for a week. Each temperature value is labeled with the corresponding day of the week. We can access the temperature for a specific day by using its label, like "Monday" or "Wednesday". This makes it convenient to find and manipulate the data we need.

Overall, the role of a series is to provide a convenient and powerful way to work with one-dimensional data. Some of the common use cases for a series include:

1.  **Data retrieval:** A series allows for fast and efficient access to individual elements or subsets of elements based on their index labels.
2.  **Data manipulation:** A series supports various operations and methods for filtering, sorting, grouping, and transforming data based on different criteria.
3.  **Data analysis**: A series provides many built-in functions and methods for computing descriptive statistics, such as mean, median, standard deviation, and correlation, and for visualizing data using various types of plots and charts.
4.  **Data integration:** A series can be combined with other series or DataFrames to create more complex data structures for analysis or modeling.

The constructor for creating a Pandas series object is defined as follows:

import pandas

sr = pandas.Series(data=None, index=None, dtype=None, name=None, copy=False, fastpath=False)

The arguments for the constructor are:

*   data: This can be a list, a NumPy array, a dictionary, or a scalar value that will be repeated to fill the specified index.
*   index: This is an optional parameter that can be used to specify the index for the series. If not provided, a default range index will be created.
*   dtype: This is an optional parameter that can be used to specify the data type for the series.
*   name: This is an optional parameter that can be used to give a name to the series.
*   copy: This is a boolean parameter that specifies whether to copy the data or not. By default, it is set to False.
*   fastpath: This is a boolean parameter that specifies whether to take a fast path when creating the series. By default, it is set to False.

The figure 8 illustrates a representation of series standard format with all the parameters that we just describe.

![A screenshot of a data Description automatically generated](images/image-4.png)

Figure 8: Representation of Python series standard format

## 6.2.1 Initializing Pandas series

Initializing a Pandas series simply means creating a new series object and assigning it values. In other words, it's the process of setting up or preparing a series to hold data. To initialize a Pandas series, we typically provide the data that we want to store in the series, along with an optional index. The index represents labels or names assigned to each data point in the series, allowing for easy and meaningful access to the data. There are several ways to initialize a Pandas series in Python, depending on the data source and the desired format. Here are some of the most common ways:

| Description | Code Example |
| From a list: A series can be created from a Python list using the **pd.Series()** method. The list is passed as an argument to this method, which creates a new series object with the list values. | import pandas as pddata = [10, 20, 30, 40]s = pd.Series(data)print(s) # Output:# 0 10# 1 20# 2 30# 3 40 |
| From a dictionary: A series can also be created from a Python dictionary. The keys of the dictionary become the index of the series, and the values become the data. | import pandas as pddata = {'a': 10, 'b': 20, 'c': 30}s = pd.Series(data)print(s) # Output :# a 10# b 20# c 30 |
| From Numpy array: The series will have default integer index values starting from 0\. Each element in the series corresponds to the elements in the original NumPy array, and the data type of the series is inferred from the NumPy array's data type. | import numpy as npimport pandas as pddata = np.array([10, 20, 30, 40])s = pd.Series(data)print(s) # Output :# 0 10# 1 20# 2 30# 3 40 |
| From a scalar value and a range: The **pd.Series()** constructor is used to create the series, where each element in the series will have the value of 5, and the index will be the range of values mentioned from 0 to 3. | import pandas as pds = pd.Series(5, index=[0, 1, 2, 3])print(s) # Output:# 0 5# 1 5# 2 5# 3 5 |
| From a function: A series can also be created from a function using the **apply()** method. The **apply()** method applies the function to each element of the series and returns a new series with the results. | import pandas as pddef func(n):return n ** 2s = pd.Series(range(4)).apply(func)print(s) # Output:# 0 0# 1 1# 2 4# 3 9 |

**Note**: These are just a few examples of how to initialize a Pandas series. Pandas also provides many other ways to create series, such as from CSV files, Excel files, SQL databases, and more.

## 6.2.2 Indexing and slicing Pandas series

Indexing and slicing in Pandas series refer to the ways of accessing specific elements or subsets of data from a series object. It allows us to retrieve or extract specific data points based on their positions or labels within the series. Pandas series supports various ways of indexing and slicing the data. Here are some examples:

| Description | Code Example |
| Indexing using position | import pandas as pdseries = pd.Series([10, 20, 30, 40, 50])print(series[1:4]) # Output: [20, 30, 40] (slicing elements from position 1 to 4)print(series[:3]) # Output: [10, 20, 30] (slicing elements from the beginning up to position 3)print(series[::2]) # Output: [10, 30, 50] (slicing every second element) |
| Indexing using label | import pandas as pd# Creating a Pandas Series using a Python listmy_list = [10, 20, 30, 40, 50]s = pd.Series(my_list, index=['A', 'B', 'C', 'D', 'E'])# Accessing element with label 'C'print(s['C']) # Output: 30 |
| Slicing using position | # Creating a Pandas Series using a Python listmy_list = [10, 20, 30, 40, 50]s = pd.Series(my_list)# Slicing elements from position 2 to 4print(s[2:5]) # Output:# 2 30# 3 40# 4 50 |
| Slicing using label | # Creating a Pandas Series using a Python listmy_list = [10, 20, 30, 40, 50]s = pd.Series(my_list, index=['A', 'B', 'C', 'D', 'E'])# Slicing elements with labels 'B' to 'D'print(s['B':'D']) # Output:# B 20# C 30# D 40 |
| Fancy indexing | import pandas as pd# Creating a Pandas Series using a Python listmy_list = [10, 20, 30, 40, 50]s = pd.Series(my_list)# Accessing elements at positions 1 and 3print(s[[1, 3]]) # Output:# 1 20# 3 40 |
| Boolean indexing | import pandas as pd# Creating a Pandas Series using a Python listmy_list = [10, 20, 30, 40, 50]s = pd.Series(my_list)# Selecting elements greater than 30print(s[s > 30]) # Output:# 3 40# 4 50 |

Indexing in Pandas series allows us to access individual elements of the series using their positions or labels. Position-based indexing uses integer positions starting from 0, similar to indexing in Python lists. Label-based indexing uses the labels or names assigned to each data point in the series. We can access a single element by specifying its position or label within square brackets. On the other hand, slicing allows us to extract a subset of data from a Pandas series by specifying a range of positions or labels. It enables us to retrieve multiple elements or a continuous portion of the series. Slicing in Pandas series follows the syntax start:stop:step, where start is the starting position or label, stop is the stopping position or label (exclusive), and step is the increment or step size.

In addition to using label and position-based slicing, we distinguish two other ways of slicing:

*   **Fancy Slicing:** Fancy slicing, also known as label-based slicing, allows us to select specific elements from a Pandas series by providing a list or array of labels. It enables us to cherry-pick elements based on their labels, regardless of their order or position in the series.
*   Boolean Slicing: Boolean slicing in Pandas series involves selecting elements based on a specified condition or criteria. It allows us to filter the series by providing a boolean expression that evaluates to either True or False for each element in the series. Only the elements corresponding to True values are selected and returned as a new series.

Overall, indexing and slicing in Pandas series provide flexibility in accessing specific elements or subsets of data, making it convenient for data analysis, filtering, and manipulation tasks. It allows us to focus on the relevant portions of the series and perform operations on them as needed.

## 6.2.3 Iteration over Pandas series

There are different ways to iterate over a Pandas series in Python. Here are some of the most common methods with code examples:

Using Eager iteration

A Pandas series can be iterated over using a **for** loop. Here is an example:

import pandas as pd

# Create a Pandas Series

data = [1, 2, 3, 4, 5]

series = pd.Series(data)

# Perform a computation on each element using eager iteration

result = []

for element in series:

# Square each element

squared_value = element ** 2

result.append(squared_value)

# Print the result

print(result) # Output: [1, 4, 9, 16, 25]

In this example, a **for** loop is used to iterate over the elements of the Pandas series. Within each iteration, the value of the element is squared and stored in the result list. This allows for fine-grained control over each element, and custom operations can be easily applied.

Using Lazy iteration

*   Using iteritems() or items() : Both of them return an iterator that provides pairs of index and corresponding value for each element in the series. In earlier versions of Pandas (prior to version  0.20), the method was called iteritems(). However, to align with the naming conventions used in Python's built-in dict data structure, starting from pandas version 0.20, the method was renamed to items().

import pandas as pd

# Create a Pandas Series

data = [1, 2, 3, 4, 5]

series = pd.Series(data)

# Using iteritems() for lazy iteration

result_items = []

for index, value in series.iteritems():

result_items.append((index, value))

# Using items() for lazy iteration

result_keys = []

result_values = []

for key, value in series.items():

result_keys.append(key)

result_values.append(value)

# Print the results

print(result_items) # Output : [(0, 1), (1, 2), (2, 3), (3, 4), (4, 5)]

print(result_keys) # Output : [0, 1, 2, 3, 4]

print(result_values) # Output : [1, 2, 3, 4, 5]

*   Using the apply() and map() methods: Imagine we have a basket of fruits, each representing a value in a Pandas series or DataFrame. We want to perform some operations on these fruits. Using map() is like taking each fruit from the basket, applying a specific operation to it (like peeling it or cutting it into pieces), and putting the modified fruit back in the basket. We can use pre-defined operations (like slicing the fruit or changing its color) or create our own custom operations (like making fruit salad). The result is a basket with the modified fruits. On the other hand, apply() is like taking the entire basket of fruits, applying an operation to the basket as a whole, and getting a result. We have more flexibility in terms of selecting specific rows or columns of fruits to operate on. For example, we can calculate the total weight of all the fruits in the basket, or find the average size of fruits in a particular column. Again, we can use built-in operations or create our own custom operations.

In this analogy, map() focuses on individually modifying each fruit, while apply() allows us to perform operations on groups of fruits or on the basket as a whole. So, map() is like modifying each fruit individually, while apply() is like operating on groups of fruits or the basket itself. Both functions can handle custom operations, giving us the flexibility to manipulate our data in different ways.

Note: In Pandas, both the apply() and map() methods are considered forms of lazily iterating over a Pandas series. These methods allow us to apply a function to each element of the series without explicitly writing a loop.

Here is an example that shows how to iterate over Pandas series using apply() and map() functions and the same time showing the difference between both functions :

import pandas as pd

# Create a Pandas Series

numbers = pd.Series([1, 2, 3, 4, 5])

# Example 1: Using map() for element-wise operation

squared_numbers_map = numbers.map(lambda x: x ** 2)

print(squared_numbers_map)

# Output: 0 1

# 1 4

# 2 9

# 3 16

# 4 25

# Example 2: Using apply() for element-wise operation

squared_numbers_apply = numbers.apply(lambda x: x ** 2)

print(squared_numbers_apply)

# Output: 0 1

# 1 4

# 2 9

# 3 16

# 4 25

# Example 3: Using apply() for cumulative sum along the Series

cumulative_sum = numbers.apply(lambda x: numbers[:x].sum())

print(cumulative_sum)

# Output:0 1

# 1 3

# 2 6

# 3 10

# 4 15

In the first example, both map() and apply() are used for an element-wise operation, where each number in the series is squared. The result is the same for both methods.

In the second example, apply() is used again for an element-wise operation, but this time it calculates the cumulative sum of the numbers up to the current index. This demonstrates the flexibility of apply() to perform more complex operations.

In the third example, apply() is used with a lambda function to perform the cumulative sum operation. The lambda function takes an argument x, which represents the index of each element in the numbers series. It then calculates the cumulative sum by slicing the numbers series up to index x and taking the sum of those elements.

Note: Overall, the key difference between map() and apply() lies in the types of operations they are commonly used for. The map() method is typically used for simple element-wise operations, while apply() is more versatile and can handle more complex operations, including both element-wise and row/column-wise computations.

*   **Using vectorized operations:** Vectorized operations in Pandas refer to performing operations on entire arrays (or series) rather than iterating over individual elements. These operations are implemented using optimized, low-level code and are much faster than traditional iterative operations. Some common vectorized operations available for Pandas series include arithmetic operations, mathematical functions, logical operations, and string operations. These operations are applied element-wise to the series, resulting in a new series with the computed values. Here are examples of using vectorized operations on a Pandas series:

import pandas as pd

import numpy as np

# Create two Series

s1 = pd.Series([1, 2, 3])

s2 = pd.Series([4, 5, 6])

s3 = pd.Series([True, False, True])

# Arithmetic operations:

# Add the two Series element-wise

result = s1 + s2

print(result) # Output: [5, 7, 9]

# Mathematical functions:

# Take the square root of each element

result = np.sqrt(s1)

print(result) # Output: [1.0, 1.41421356, 1.73205081]

# Logical operations:

# Perform logical negation on each element

result = ~s3

print(result) # Output: [False, True, False]

# String operations:

# Create a Series of strings

s = pd.Series(['apple', 'banana', 'cherry'])

# Convert each string to uppercase

result = s.str.upper()

print(result) # Output: ['APPLE', 'BANANA', 'CHERRY']

These vectorized operations are highly efficient and concise, allowing us to perform complex computations on Pandas series with fewer lines of code. They take advantage of optimized underlying libraries, such as NumPy, to execute the operations efficiently.

## 6.2.4 Filtering and selecting Pandas series

Filtering and selecting in Pandas series refers to the process of extracting specific elements or subsets of data based on certain conditions or criteria. It allows us to choose and retrieve only the relevant data that meets our requirements. Filtering involves specifying a condition or criteria and then selecting the elements from the series that satisfy that condition. For example, we can filter a series of student grades to only include the grades that are above a certain threshold. Selecting involves choosing specific elements or subsets of data based on their position or label. We can select elements by their index or by specific labels associated with them. This allows us to retrieve specific data points or sections of the series that we need. Pandas series provides various ways for filtering the data. Here are some common ways:

*   Boolean indexing: We can use boolean indexing to filter the data based on a condition. To perform boolean indexing, we create a boolean condition that evaluates to either True or False for each element in the series. This condition can be based on various comparisons, such as greater than, less than, equal to, or any other logical operation. When we apply the boolean condition to the series using square brackets [], Pandas will return a new series that includes only the elements where the condition is True. This means that the elements that do not meet the condition will be excluded from the resulting series. For example:

import pandas as pd

# Creating a Pandas Series using a Python list

my_list = [10, 20, 30, 40, 50]

s = pd.Series(my_list)

# Filtering elements greater than 30

result = s[s > 30]

print(result) # Output:

# 3 40

# 4 50

*   Using loc[] method: This method is used to access and select data based on labels or conditions. It allows us to retrieve specific elements or a subset of elements from the series. To use loc[], we provide the label or index value of the element we want to access inside the square brackets. We can also provide a list of labels to retrieve multiple elements at once. For example:

import pandas as pd

# Creating a Pandas Series using a Python list

my_list = [10, 20, 30, 40, 50]

s = pd.Series(my_list, index=['A', 'B', 'C', 'D', 'E'])

# Filtering elements with labels 'B' and 'D'

result = s.loc[['B', 'D']]

print(result) # Output:

# B 20

# D 40

We can also use boolean conditions with loc[] to filter the data. For example, if we want to select only the cities with a population greater than a certain threshold, we can use loc[] with a boolean condition like population.loc[population > 100000].

*   Using iloc[] method: This method is used to access and select data based on integer positions. It allows us to retrieve specific elements or a subset of elements from the series using their numerical positions. To use iloc[], we provide the integer position of the element we want to access inside the square brackets. The positions start from 0 for the first element, 1 for the second element, and so on. For example:

import pandas as pd

# Creating a Pandas Series using a Python list

my_list = [10, 20, 30, 40, 50]

s = pd.Series(my_list)

# Filtering elements at positions 1 and 3

result = s.iloc[[1, 3]]

print(result) # Output:

# 1 20

# 3 40

We can also provide a range of positions to retrieve multiple elements at once. For example, iloc[1:4] will retrieve the elements from position 1 to position 3.

*   Using isin() method: The isin() method in Pandas series is used to filter the data based on a list of values. We pass a list of values as an argument to the method, and it returns a boolean series indicating whether each element of the series is present in the provided list. When we use isin() with a list of values, it filters the series and returns a boolean series where each element is True if it matches any value in the list, and False otherwise. This allows us to easily select the rows of the series that contain specific values. For example:

import pandas as pd

# Creating a Pandas Series using a Python list

my_list = [10, 20, 30, 40, 50]

s = pd.Series(my_list)

# Filtering elements with values 20 and 50

result = s[s.isin([20, 50])]

print(result) # Output:

# 1 20

# 4 50

*   Indexing with str.contains(): The str.contains() method in Pandas series is used to check whether a particular pattern or substring is present in the elements of the series. It returns a boolean series where each element is True if the pattern is found and False otherwise. To use str.contains(), we provide the pattern or substring we want to search for inside the parentheses. It will search for the pattern in each element of the series and return True if it finds a match, and False otherwise. For example:

import pandas as pd

s = pd.Series(['apple', 'banana', 'cherry', 'date'])

# filter the Series to select only values that contain the substring 'an'

s_filtered = s[s.str.contains('an')]

print(s_filtered) # Output:

# 1 banana

In this example, we create a pandas series s with values ['apple', 'banana', 'cherry', 'date']. We use the str.contains() method to filter the series and select only the values that contain the substring 'an'. The resulting series s_filtered has values ['banana']. We can also use regular expressions as the pattern for more complex matching. For example, str.contains("^b") will match all names that start with the letter 'b'.

The most efficient way to filter a Pandas series depends on the specific use case and the size of the series. However, there are some general tips that can improve the performance of filtering operations:

*   **Use vectorized operations:** Whenever possible, use vectorized operations instead of iterating over the series. Vectorized operations are optimized for performance and can perform the same operation on multiple elements of the series at once. For example, instead of using a for loop to iterate over the series and check each value, use boolean indexing to select the relevant values at once.
*   Use the most appropriate method for the task: There are several methods available in Pandas for filtering series, such as boolean indexing, isin(), str.contains(), and query(). Choose the method that is best suited for the task at hand. For example, if we need to filter a large series based on a complex logical expression, query() may be the most efficient method.
*   Avoid creating unnecessary copies of the series: When filtering a series, make sure to avoid creating unnecessary copies of the data. For example, instead of using the copy() method to create a new copy of the series before filtering, use the inplace parameter to modify the original series in place.
*   Consider using parallel processing: If we have a large series and filtering takes a long time, consider using parallel processing to speed up the operation. We can use the multiprocessing module in Python to parallelize the filtering operation across multiple CPU cores.

Overall, the key to efficient filtering in Pandas is to choose the most appropriate method for the task and to avoid unnecessary iterations or copying of the data.

## 6.2.5 Sorting Pandas series

Sorting a Pandas series refers to arranging its elements in a specific order based on their values. This allows you to organize and analyze the data more effectively. When sorting a Pandas series, we can specify whether we want to sort in ascending or descending order. By default, the sorting is done in ascending order. Sorting can be useful when we want to identify the highest or lowest values in a series, find trends in the data, or reorder the data for visualization or further analysis. In Pandas, we can find multiple ways to sort series, for example:

*   Using the sort_values() method: The sort_values() method is used to sort the values in a Pandas series in ascending or descending order. By default, it sorts the values in ascending order, but we can set the ascending parameter to False to sort in descending order. For example:

import pandas as pd

s = pd.Series([5, 3, 8, 1, 2])

# sort in ascending order

sorted_s_asc = s.sort_values()

print(sorted_s_asc) # Output:

# 3 1

# 5 2

# 1 3

# 0 5

# 2 8

# sort in descending order

sorted_s_desc = s.sort_values(ascending=False)

print(sorted_s_desc) # Output:

# 2 8

# 0 5

# 1 3

# 5 2

# 3 1

*   Using the sort_index() method: The sort_index() method is used to sort a Pandas series by its index in ascending or descending order. By default, it sorts the index in ascending order, but we can set the ascending parameter to False to sort in descending order. For example:

import pandas as pd

s = pd.Series([5, 3, 8, 1, 9, 2], index=['a', 'f', 'd', 'c', 'b', 'e'])

# sort by index in ascending order

sorted_s_index_asc = s.sort_index()

print(sorted_s_index_asc) # Output:

# a 5

# b 9

# c 1

# d 8

# e 2

# f 3

# sort by index in descending order

sorted_s_index_desc = s.sort_index(ascending=False)

print(sorted_s_index_desc) # Output:

# f 3

# e 2

# d 8

# c 1

# b 9

# a 5

*   Using nlargest() and nsmallest() methods: The nlargest() and nsmallest() methods are used to get the n largest or smallest values in a Pandas series, respectively. For example:

import pandas as pd

s = pd.Series([5, 3, 8, 1, 9, 2])

# get the 3 largest values

largest = s.nlargest(3)

print(largest) # Output:

# 4 9

# 2 8

# 0 5

# get the 3 smallest values

smallest = s.nsmallest(3)

print(smallest) # Output:

# 3 1

# 5 2

# 1 3

## 6.2.6 Aggregation over Pandas series

Aggregation in the context of a Pandas series refers to the process of combining multiple values into a single summary value. It involves applying a specific operation or function to the elements of the series to calculate a single result. For example, imagine we have a list of numbers representing daily temperatures for a month. Aggregating this series of temperatures could involve finding the highest temperature, the lowest temperature, the average temperature, or even the total temperature for the month. These summary values give you a quick understanding of the temperature patterns without looking at each individual temperature.

Grouping in Pandas allows us to group a Pandas series based on a specific criterion, such as date, month, category, etc., and then perform aggregate operations on each group. Here are some ways to group a Pandas series with code examples:

*   Group by date: This means organizing and categorizing the data based on the dates present in the series. It allows us to group the data by date and perform calculations or analysis on each group separately. For example:

import pandas as pd

import numpy as np

# Create a sample Pandas series with dates as index

data = pd.Series(np.random.randn(10), index=pd.date_range('2022-01-01', periods=10, freq='D'))

# Group the series by month

grouped = data.groupby(pd.Grouper(freq='M'))

# Compute the mean of each group

monthly_mean = grouped.mean()

print(monthly_mean) # Output :

# 2022-01-31 0.273629

# Freq: M, dtype: float64

In this code, we group the series by month using the groupby() function, then we pass pd.Grouper(freq='M') as the argument to specify that we want to group the data by month. Finally, We compute the mean of each group using the mean() function on the grouped object. This calculates the average value for each month.

*   Group by category: Grouping by category in Pandas means grouping the data based on distinct categories or labels present in a series. This allows us to perform aggregate operations and analysis on subsets of data belonging to each category. For example:

import pandas as pd

# create a sample series

data = pd.Series([3, 4, 2, 7, 6, 5], index=['A', 'B', 'C', 'A', 'B', 'C'])

# create a sample category mapping

category = {'A': 'Group 1', 'B': 'Group 2', 'C': 'Group 1'}

# convert the index to categories using the category mapping

data.index = pd.CategoricalIndex(data.index, categories=category.keys())

data.index = data.index.map(category)

# group the series by category and calculate the sum

grouped_data = data.groupby(data.index).sum()

print(grouped_data) # Output :

# Group 1 17

# Group 2 10

In the code above, category mapping is defined using a dictionary. The keys represent the original index labels, and the values represent the corresponding categories. For example, 'A' is mapped to 'Group 1', 'B' is mapped to 'Group 2', and 'C' is again mapped to 'Group 1'. Then, to convert the index labels of the series to categories based on the mapping, pd.CategoricalIndex is used. It takes the original index labels (data.index) and the keys of the category mapping (category.keys()). This creates a new categorical index for the series. Next, the categorical index is mapped to the categories using the data.index.map(category) operation. This replaces the index labels with their corresponding categories based on the mapping. The series is then grouped by the mapped categories using data.groupby(data.index). This creates a grouped object where the data is divided into separate groups based on the categories. Finally, the sum() function is applied to each group to calculate the sum of values within each group. The resulting grouped data is stored in the grouped_data variable.

Group by custom function: Grouping by a custom function allows us to define our own criteria for grouping the data. When we group by a custom function, we are specifying our own logic to determine how the data should be divided into groups. The custom function takes each value from the series and returns a key that represents the group to which the value belongs. It provides flexibility in how we want to group and analyze our data. Let’s explore an example:

import pandas as pd

# Create a sample Pandas series

data = pd.Series(np.random.randn(10))

# Define a custom function to group the series

def custom_group(x):

if x < 0:

return 'Negative'

else:

return 'Positive'

# Group the series using the custom function

grouped = data.groupby(custom_group)

# Compute the mean of each group

custom_mean = grouped.mean()

print(custom_mean)

# Output : Positive 0.0152

In this example, we first create a sample Pandas series data with 10 random data points. We then define a custom function **custom_group()** that groups the series based on whether each data point is positive or negative. Finally, we group the series using the custom function and compute the mean of each group using the **mean()** method. The resulting **custom_mean** series will contain the mean of each group (Positive or Negative). We can also perform other aggregate operations like **sum()**, **max()**, **min()**, etc., on each group.

## 6.2.7 Pandas windows functions

Imagine we have a library filled with many books arranged in a long row. Each book represents a data point in a series, such as its genre, author, or publication year. Now, think of a window as a specific shelf or section of the library. This section can be defined in different ways, such as a fixed number of books before and after a particular book, a specific genre, or a combination of criteria.

A window function is like a librarian assigned to that section of the library. Their job is to perform calculations or analyses on the books within the window. For example, they can count the number of mystery novels, calculate the average publication year, or find the book with the highest rating.

Now, let's talk about sliding and rolling windows. A sliding window moves along the row of books, step by step, analyzing each section it encounters. It's like using a magnifying glass to examine a continuous sequence of overlapping bookshelves. Each time the window moves, the librarian recalculates their task for the new section.

On the other hand, a rolling window is a specific type of sliding window that always contains the same number of books. As it moves along the row, it maintains a fixed-size window. This means that new books enter the window from one end while older books exit from the other end. It's like having a window of a fixed size that rolls through the row, always including a set number of books.

In the Pandas library, a window function is a function that operates on a sliding window of data. The window function computes a new value for each position in the window, based on the values within that window.

Here are some of the window functions available in Pandas:

1.  rolling: This function creates a rolling window of the data. It takes in the window size and applies a function to the values within that window. This function can be used for simple calculations like moving average or sum over a given window of data.
2.  expanding: This function computes a statistic for all values in the data up to the current point. It starts with a minimum window size and increases it over time. This function is used to calculate cumulative quantities like cumulative sum or running mean.
3.  ewm (Exponential Weighted Moving): This function calculates an exponentially weighted moving average of the data. It assigns exponentially decreasing weights to the values in the window, with more recent values having a higher weight.
4.  rolling().apply(): This function allows us to apply any custom function to the data in the window. It works like the rolling function but allows us to define a custom function to apply to the data in each window.

Window functions in Pandas have various roles and benefits in data analysis. They allow us to perform aggregation, smoothing, trend analysis, time series analysis, and feature engineering. With window functions, we can calculate statistics within specific windows, filter noisy data, analyze trends over time, work with time-related data, and create new features based on window characteristics. These functions provide powerful tools for gaining insights and enhancing data analysis capabilities.

These are some of the commonly used window functions available in the Pandas library. Here are some examples of Pandas series window functions with code:

*   rolling: The rolling function in Pandas is used to perform calculations on a rolling or sliding window of data within a series. Think of it like a window that moves along the series and calculates a result based on a specified number of preceding or succeeding data points. For example, imagine we have a series of daily stock prices. By applying the rolling function with a window size of 3, we can calculate the average stock price over a rolling period of 3 days. As the window moves along the series, it includes the current day's price and the previous 2 days' prices, recalculating the average each time. This allows us to see the trend and average price over time, smoothing out any short-term fluctuations. Here's an example that shows how to use rolling to calculate the rolling sum over a window of size 3:

import pandas as pd

# Create a sample Pandas series of daily stock prices

prices = pd.Series([50, 55, 60, 57, 65, 62])

# Calculate the 3-day moving average using the rolling function

moving_average = prices.rolling(window=3).mean()

print(moving_average) # Output :

# 0 NaN

# 1 NaN

# 2 55.000000

# 3 57.333333

# 4 60.666667

# 5 61.333333

*   expanding: Imagine we are climbing a mountain, and each step we take represents a value in a Pandas series. The expanding function can be likened to keeping track of our cumulative elevation gain as we ascend.

At the start of our climb, we are standing at the base of the mountain, which represents the initial value. As we take each step, we note down the elevation gain from that step and add it to our cumulative elevation gain. With each subsequent step, our cumulative elevation gain increases, reflecting the total distance we have climbed so far. The expanding function in Pandas operates in a similar way. It progressively includes more values from the series, calculating cumulative statistics (such as the sum or average) as it goes along. Overall, the expanding function in Pandas is used to calculate cumulative statistics or aggregates over a series. It considers all the preceding values in the series and gradually includes more data points as it moves forward. Here's an example that shows how to use expanding to calculate the cumulative sum:

import pandas as pd

# Create a Series with random data

data = pd.Series([1, 2, 3, 4, 5, 6])

# Calculate the cumulative sum

cumulative_sum = data.expanding().sum()

print(cumulative_sum) # Output:

# 0 1.0

# 1 3.0

# 2 6.0

# 3 10.0

# 4 15.0

# 5 21.0

ewm (Exponential Weighted Moving): Imagine we are on a hiking trail, and we want to estimate the overall difficulty level of the trail based on the steepness of each segment. Each segment represents a value in a Pandas series. The Exponential Weighted Moving function can be compared to calculating a weighted average of the steepness values, where more weight is given to recent segments while gradually decreasing the influence of older segments. To compute the weighted average, we assign different weights to each segment based on its position in the series. The weight assigned to a segment decreases exponentially as we move further back along the trail. This means that recent segments have a higher weight, indicating that their steepness has a greater impact on the overall difficulty level. By considering the exponential decay of weights, the function ensures that the influence of older segments diminishes gradually while placing a stronger emphasis on recent ones. This allows us to capture the changing difficulty level of the trail over time, giving more significance to recent segments.

The **ewm** function can be used to calculate an exponentially weighted moving average of the data. Here's an example that shows how to use **ewm** to calculate the exponential moving average over a window of size 3:

import pandas as pd

# Create a Series with random data

data = pd.Series([1, 2, 3, 4, 5, 6])

# Calculate the exponential moving average over a window of size 3

ema = data.ewm(span=3).mean()

print(ema) # Output:

# 1 1.666667

# 2 2.428571

# 3 3.266667

# 4 4.161290

# 5 5.095238

**rolling().apply()**  : Let's say we have a Pandas series representing the daily temperature in a city. We want to calculate the moving average temperature over a specific window size, but instead of using the built-in mean function, we have a custom function that calculates a different metric, such as the temperature range. This function allows us to apply any custom function to the data in the window. Here's an example that shows how to use this function to calculate the rolling mean over a window of size 3:

import pandas as pd

# Create a sample Pandas series representing daily temperature

temperature = pd.Series([25, 28, 30, 27, 29])

# Define a custom function to calculate temperature range

def calculate_range(window):

return window.max() - window.min()

# Apply the custom function to a rolling window of size 3

rolling_range = temperature.rolling(3).apply(calculate_range)

print(rolling_range) # Output :

# 0 NaN

# 1 NaN

# 2 5.0

# 3 3.0

# 4 3.0

In the example above, we start by creating a Pandas series temperature with daily temperature values. Next, we define a custom function **calculate_range** that takes a window of temperatures and calculates the range by subtracting the minimum value from the maximum value. We apply the **rolling()** function to the temperature series with a window size of 3, indicating that we want to compute the rolling window over three consecutive temperatures. Finally, we use the **apply()** function to apply our custom function **calculate_range** to each rolling window, resulting in a new series **rolling_range** that contains the calculated temperature ranges within each window. The output will be the calculated temperature ranges for each rolling window.

# 6.3 Pandas Time series

Imagine we have a diary where we record our daily activities. Each entry includes the date and time when an activity occurred. This diary acts as a time series because it captures events in chronological order. In Pandas, a time series refers to a collection of data points indexed by their respective timestamps or dates. It's like our diary, where each entry represents a data point associated with a specific time. Time series data is often used to analyze patterns, trends, and changes over time. Think of it as a table with two columns: one column for the timestamps/dates and another column for the data values.

The index of the series allows for easy and efficient access to data based on specific points in time. By using the Pandas DateTimeIndex, we can ensure that the index is in a proper datetime format, enabling various time-related operations and calculations. This makes it convenient to work with time series data and perform tasks such as filtering, resampling, and calculating rolling statistics.

Pandas time series data can be stored in a variety of formats, including CSV, Excel, SQL databases, and more. Pandas provides a wide range of functions and methods for working with time series data, such as data aggregation, filtering, manipulation, and visualization.

Time series analysis is used in a variety of fields, such as finance, economics, engineering, and environmental science, to understand and forecast trends and patterns in time-based data. Pandas provides an easy-to-use and efficient way to work with time series data in Python. Here's an example of creating a Pandas time series in Python:

import pandas as pd

# Create a Pandas time series using a DatetimeIndex

dates = ['2022-01-01', '2022-01-02', '2022-01-03', '2022-01-04', '2022-01-05']

data = [10, 20, 15, 25, 30]

ts = pd.Series(data, index=pd.to_datetime(dates))

print(ts)

In this example, we create a Pandas time series **ts** using a **DatetimeIndex**. We first create a list of dates and a list of data points, and then use the **pd.Series()** function to create the time series. We use the **pd.to_datetime()** function to convert the list of dates to a **DatetimeIndex**, which we then use as the index for the time series. The resulting time series **ts** will have the following output:

2022-01-01 10

2022-01-02 20

2022-01-03 15

2022-01-04 25

2022-01-05 30

The index of the time series is a **DatetimeIndex** object, and the data points are stored as a NumPy array with the data type **int64**. We can perform a wide range of operations on Pandas time series, such as filtering, aggregation, resampling, and visualization, using the many functions and methods provided by Pandas.

## 6.3.1 Select and slice a Pandas time series

Selecting and slicing from a Pandas time series refers to the process of extracting specific portions or subsets of data from the time series based on certain criteria. This allows us to focus on specific time periods, date ranges, or specific data points within the series. Here's an example of different ways of selecting and slicing a time series:

import pandas as pd

# Create a sample time series with DateTimeIndex

dates = pd.date_range(start='2022-01-01', end='2022-12-31', freq='D')

values = range(len(dates))

series = pd.Series(values, index=dates)

# Selecting a specific date

specific_date = series['2022-01-15']

print("Specific Date:")

print(specific_date)

# Selecting a range of dates

date_range = series['2022-02-01':'2022-02-15']

print("Date Range:")

print(date_range)

# Selecting data for a specific month

specific_month = series['2022-03']

print("Specific Month:")

print(specific_month)

# Selecting data for a specific year

specific_year = series['2022']

print("Specific Year:")

print(specific_year)

# Slicing based on index position

first_five = series[:5]

print("First Five Data Points:")

print(first_five)

specific_range = series[10:20]

print("Specific Range of Data Points:")

print(specific_range)

## 6.3.2 Time shifting

Time shifting in the context of Pandas time series refers to the process of moving or shifting the data points in a time series forwards or backwards in time. It allows us to manipulate the time index of the series without modifying the actual data points.

Time shifting is important in time series analysis for various reasons:

*   **Aligning Data:** Time shifting can be used to align data points with specific reference points or events. For example, we can shift the data points to align with a specific date or time, such as the start of a financial quarter or the beginning of a trading session.
*   **Lagging and Leading Indicators:** Time shifting can be used to create lagging or leading indicators. By shifting the data points backwards or forwards in time, we can analyze the relationship between past or future values of the series and current values. This is useful for studying trends, patterns, and correlations in the data.
*   **Comparative Analysis:** Time shifting allows us to compare the data at different points in time. For example, we can shift the data points by a fixed time interval to compare performance across different time periods. This is particularly useful for analyzing seasonality or cyclical patterns in the data.
*   **Data Preprocessing:** Time shifting can be used as a preprocessing step to align multiple time series or to synchronize them for further analysis or modeling. It helps in ensuring that the data points are properly aligned for accurate comparisons and calculations.

Pandas provides the shift() function to perform time shifting on time series data. The syntax of the shift() function is as follows:

shifted_series = series.shift(periods=, freq=)

The shift() function accepts two main arguments:

*   periods: This argument specifies the number of periods to shift the values. Positive values shift the values forward (into the future), while negative values shift the values backward (into the past). For example, periods=1 shifts the values one step forward, and periods=-2 shifts the values two steps backward.
*   freq (optional): This argument is used when the series has a datetime index. It represents the frequency of the data points. By specifying the freq, we can align the shifted values with specific time intervals. Common frequency strings include 'D' for daily, 'M' for monthly, 'H' for hourly, and so on.

Here's an example of how to shift a Pandas time series:

import pandas as pd

# Create a sample time series

dates = pd.date_range(start='2022-01-01', end='2022-01-05')

data = pd.Series(range(len(dates)), index=dates)

# Original time series

print("Original Time Series:")

print(data) # Output :

# Original Time Series:

# 2022-01-01 0

# 2022-01-02 1

# 2022-01-03 2

# 2022-01-04 3

# 2022-01-05 4

# Time shift by 2 days forward

shifted_forward = data.shift(periods=2)

print("\nTime Series Shifted Forward by 2 days:")

print(shifted_forward) # Output :

# Time Series Shifted Forward by 1 Week:

# 2022-01-01 NaN

# 2022-01-02 NaN

# 2022-01-03 0.0

# 2022-01-04 1.0

# 2022-01-05 2.0

# Time shift by 3 days backward

shifted_backward = data.shift(periods=-3)

print("\nTime Series Shifted Backward by 3 Days:")

print(shifted_backward) # Output :

# Time Series Shifted Backward by 3 Days:

# 2022-01-01 3.0

# 2022-01-02 4.0

# 2022-01-03 NaN

# 2022-01-04 NaN

# 2022-01-05 NaN

# Time shift by 3 hours backward

shifted_backward_freq = data.shift(periods=-3, freq='H')

print("\nTime Series Shifted Backward by 3 Hours:")

print(shifted_backward_freq) # Output :

# Time Series Shifted Backward by 3 Hours:

# 2021-12-31 21:00:00 0

# 2022-01-01 21:00:00 1

# 2022-01-02 21:00:00 2

# 2022-01-03 21:00:00 3

# 2022-01-04 21:00:00 4

First, a sample time series is created using the **pd.date_range()** function to generate a sequence of dates from January 1, 2022, to January 5, 2022. The values of the series are set to range from 0 to 4\. The original time series is printed, showing the dates and corresponding values. The time series is then shifted forward by 2 days using **data.shift(periods=2)**. This means that each value in the series is moved two positions forward in time. The resulting shifted series is printed. Similarly, the time series is shifted backward by 3 days using **data.shift(periods=-3)**. This moves each value three positions backward in time. The shifted series is printed. Finally, the time series is shifted backward by 3 hours using **data.shift(periods=-3, freq='H')**. Here, the **freq** parameter is set to '**H'** to indicate hourly frequency. The shifted series is printed.

## **6.3.3 Resampling of Pandas time series**

Imagine we have access to a weather station that records temperature readings every 15 minutes throughout the day. This data represents a high-frequency time series. However, we might be interested in analyzing the temperature data at different levels of granularity:

*   **Aggregating to a lower frequency:** Resampling to a lower frequency would be similar to summarizing the temperature data to a lower time resolution, such as hourly or daily. It's like looking at the average or maximum temperature for each hour or day instead of examining temperature readings every 15 minutes. This allows us to observe broader patterns in temperature, such as daily temperature variations, average monthly temperatures, or seasonal temperature trends.
*   **Upsampling to a higher frequency:** Upsampling would be akin to zooming in on specific time intervals and interpolating the temperature values between recorded data points. For example, if we have temperature data at the hourly level, we might want to upsample it to the 15-minute level. This interpolation estimates the temperature values for the missing 15-minute intervals, providing a more detailed view of temperature changes within each hour.

By resampling the temperature data, we can analyze and interpret it at different time resolutions, allowing us to gain insights into long-term climate patterns, compare temperature fluctuations across different time periods, or even forecast temperature changes at finer time intervals. Resampling helps us extract meaningful information from the temperature data while adjusting the level of detail to suit our analysis needs.

In Pandas time series, resampling serves a similar purpose. It allows us to change the frequency of data points, aggregating or expanding the data to different time intervals, enabling us to explore patterns, trends, and variations in our data at various levels of granularity.Top of Form Here are a few key points about the importance of resampling:

*   **Data summarization:** Resampling allows us to summarize or aggregate the data over a specific time period. For example, we can calculate the monthly average, total, or maximum of a time series that originally has daily data points. This can provide a higher-level overview of the data.
*   **Visualization and plotting:** Resampling helps in creating more meaningful and less cluttered visualizations of the time series. By reducing the number of data points, we can plot the data in a more manageable and informative way. This is especially useful when dealing with large or high-frequency datasets.
*   **Dealing with unevenly spaced data:** Resampling is useful when dealing with unevenly spaced time series data. It allows us to fill in missing data or interpolate values at regular intervals, making it easier to perform analysis and calculations.
*   **Comparing different frequencies:** Resampling allows us to compare time series data with different frequencies on a common time scale. For example, we can compare daily and monthly data points side by side to identify any discrepancies or patterns that may emerge.
*   **Model fitting and forecasting:** Resampling can be helpful in model fitting and forecasting tasks. By resampling the data to a lower frequency, we can capture long-term trends and remove noise, making it easier to build accurate models and make predictions.

Pandas uses resample() function to change the frequency of a time series data. It allows us to convert the data to a lower or higher frequency, aggregating or interpolating the values as necessary. Here is the syntax and some important arguments of the resample() function:

data.resample(rule, axis=0, closed=None, label=None, convention='start', kind=None, loffset=None, base=0, on=None, level=None, origin='start_day')

*   rule: This argument specifies the new frequency to which the data will be resampled. It can be a string representing the desired frequency (e.g., 'D' for daily, 'M' for monthly) or an offset alias (e.g., '5D' for every 5 days, '2H' for every 2 hours).
*   axis: This argument specifies the axis along which the resampling will be performed. By default, it is set to 0, indicating the resampling will be done along the index.
*   closed and label: These arguments define how the interval boundaries are closed and labeled. They can take values like 'left', 'right', 'both', or 'neither' to determine whether the interval is inclusive or exclusive.
*   convention: This argument specifies the convention used to label the resampled data. It can be 'start', 'end', or 's', 'e'.
*   kind: This argument determines the resampling method, such as 'mean', 'sum', 'max', 'min',  'first', 'last', etc. It can also be a custom function that defines how the data should be aggregated or interpolated.
*   Other arguments like loffset, base, on, level, and origin provide additional customization options for resampling.

Here's an example of using the resample() function on a Pandas time series with different ways :

import pandas as pd

import numpy as np

# Create a sample time series with hourly data

dates = pd.date_range(start='2022-01-01', end='2022-01-10', freq='H')

data = pd.Series(np.random.randint(1, 10, len(dates)), index=dates)

# Resample the data to daily frequency, taking the average value

daily_mean = data.resample('D').mean()

print("Daily Mean:")

print(daily_mean)

# Resample the data to weekly frequency, summing the values

weekly_sum = data.resample('W').sum()

print("\nWeekly Sum:")

print(weekly_sum) # Output :

# Weekly Sum:

# 2022-01-02 237

# 2022-01-09 837

# 2022-01-16 4

# Resample the data to monthly frequency, using custom aggregation function

monthly_custom = data.resample('M').apply(lambda x: np.max(x) - np.min(x))

print("\nMonthly Custom:")

print(monthly_custom) # Output :

# Monthly Custom:

# 2022-01-31 8

# Resample the data to quarterly frequency, interpolating missing values

quarterly_interpolated = data.resample('Q').interpolate()

print("\nQuarterly Interpolated:")

print(quarterly_interpolated) # Output :

# Quarterly Interpolated:

# 2022-03-31 NaN

In this example, we start with a time series of hourly data. We then use the **resample()** function with different ways. First, we use **resample('D').mean()** to resamples the data at daily frequency and calculates the mean value for each day. Then we use **resample('W').sum()** to resample the data at weekly frequency and calculates the sum of values for each week. Next, we use apply a lambda function to resample the data at monthly frequency and applies a custom aggregation function that calculates the range **(max - min)** of values for each month. Finally, we use **resample('Q').interpolate()** to resamples the data to quarterly frequency and interpolates any missing values using linear interpolation. This example demonstrates how the **resample()** function can be used with different ways to transform and analyze time series data at various frequencies and with different aggregation or interpolation techniques.

## 6.3.4 Handling time zones

Imagine we have a team of researchers located in different cities around the world, each collecting data on local weather conditions. One researcher is in New York, another in London, and a third in Tokyo. They all record the temperature and humidity readings at different times throughout the day. Now, if we were to analyze this data without considering time zones, it would be like trying to compare apples and oranges. The data collected in New York would be in Eastern Standard Time (EST), London data would be in Greenwich Mean Time (GMT), and Tokyo data would be in Japan Standard Time (JST). To make meaningful comparisons and draw accurate conclusions, we need to handle time zones. By converting all the data to a common time zone, such as Coordinated Universal Time (UTC), we can align the readings and analyze them accurately. This is similar to adjusting all the clocks to a universal time, so we can compare the readings without any confusion. Furthermore, handling time zones is important when dealing with daylight saving time transitions. For example, during daylight saving time, the clocks are adjusted forward by one hour. Without considering these changes, our analysis may be impacted, as the timestamps could appear inconsistent.

In general, handling time zones in Pandas refers to the ability to work with and convert time series data from one time zone to another. Time zones are geographical regions that observe a standardized offset from Coordinated Universal Time (UTC) to account for differences in local time. The importance of handling time zones in Pandas time series lies in the ability to accurately analyze and compare data across different time zones. Some key points regarding the importance of handling time zones are:

*   **Consistency:** Time zone handling ensures that all timestamps in a time series are represented consistently across different regions. This is particularly important when working with data from multiple sources or when analyzing data from different locations.
*   **Data Alignment:** Time zone conversion allows for aligning data from different time zones to a common reference. This enables meaningful comparisons and calculations between time series data, even if they originate from different regions.
*   **Daylight Saving Time:** Time zone handling accounts for changes related to Daylight Saving Time (DST), where local time may shift by an hour. This is important for accurate analysis and interpretation of time series data during periods when DST transitions occur.
*   **International Operations:** For organizations operating in multiple time zones or dealing with international partners, the ability to handle time zones becomes crucial for scheduling, coordination, and analysis of time-based data.

Note: In Pandas, time zone handling is supported through the pytz library. Especially, we use the function tz_convert which takes as input the target time zone to which the time series will be converted. It can be specified as a string representing the desired time zone, such as 'UTC', 'US/Pacific', or 'Asia/Kolkata'. The tz_convert function returns a new time series with the time zone converted to the specified time zone. It does not modify the original time series.

Here's an example of how to handle time zones in Pandas time series:

import pandas as pd

import pytz

# Create a DatetimeIndex with time zone information

index = pd.date_range(start='2022-01-01', end='2022-01-03', freq='H', tz='Asia/Kolkata')

# Create a Series with random data and the time zone aware index

data = pd.Series([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12], index=index)

# Print the original Series

print('Original Series:')

print(data)

# Convert the time zone of the Series to UTC

data_utc = data.tz_convert('UTC')

# Print the Series with the new time zone

print('\nSeries with UTC time zone:')

print(data_utc)

# Convert the time zone of the Series to US/Pacific

data_pacific = data.tz_convert('US/Pacific')

# Print the Series with the new time zone

print('\nSeries with US/Pacific time zone:')

print(data_pacific)

This code illustrates how Pandas can handle time zones in time series data, allowing us to work with data in different time zones and perform operations accordingly.

# 6.4 Summary

In this chapter, we cover various aspects of Pandas series, starting with initialization and exploring indexing and slicing techniques to extract specific data points. Iteration over series and filtering methods are also discussed, enabling efficient data manipulation and analysis. Sorting and aggregation techniques are explained to gain insights from the data.

Moving on to time series, we delve into Pandas' capabilities for handling temporal data. We learn about time shifting to adjust data points and explore resampling techniques to aggregate data over different time intervals. The importance of handling time zones is highlighted, allowing for accurate analysis and comparison of data across different regions.

In summary, mastering Pandas series and time series is essential for programmers, data analysts, and developers. These skills empower us to effectively organize, manipulate, and analyze data, leading to valuable insights and informed decision-making. By understanding the concepts covered in this chapter, professionals can unlock the full potential of Pandas and leverage its capabilities to drive success in various data-driven applications.

CHAPTER 7

Mastering Pandas DataFrames

CONTENTS

[7.1 Introduction           141](#index_split_017.html_id_Toc140587640)

[7.2 Manipulate and query over DataFrames           141](#index_split_017.html_id_Toc140587641)

[7.2.1 Initialize a DataFrame           141](#index_split_017.html_id_Toc140587642)

[7.2.2 Iterating over Pandas DataFrame           143](#index_split_017.html_id_Toc140587643)

[7.2.3 Filtering and selecting from DataFrame           144](#index_split_017.html_id_Toc140587644)

[7.2.4 Sorting a DataFrame           150](#index_split_018.html_id_Toc140587645)

[7.2.5 Examples for filtering and sorting DataFrames           152](#index_split_018.html_id_Toc140587646)

[7.3 Reshape DataFrames           154](#index_split_018.html_id_Hlk129718494)

[7.4 Combine DataFrames           158](#index_split_018.html_id_Toc140587648)

[7.5 Advanced Transformation of DataFrames           163](#index_split_018.html_id_Toc140587649)

[7.5.1 Grouping and aggregation of DataFrames           163](#index_split_018.html_id_Toc140587650)

[7.5.2 Windows functions           166](#index_split_019.html_id_Toc140587651)

[7.5.3 Apply() Function for transforming DataFrames           170](#index_split_019.html_id_Toc140587652)

[7.6 Managing Indexes in Pandas           173](#index_split_019.html_id_Toc140587653)

[7.6.1 The method set_index()           173](#index_split_019.html_id_Toc140587654)

[7.6.2 The method reset_index() :           175](#index_split_019.html_id_Toc140587655)

[7.7 Multi-indexed DataFrame           177](#index_split_019.html_id_Toc140587656)

[7.7.1 Ways to create multi-indexed DataFrame           177](#index_split_019.html_id_Toc140587657)

[7.7.2 Access to multi-indexed DataFrame :           178](#index_split_019.html_id_Toc140587658)

[7.7.3 Analysis and manipulation scenarios over multi-indexed DataFrame           179](#index_split_019.html_id_Toc140587659)

[7.8 Summary           182](#index_split_019.html_id_Toc140587660)

# 7.1 Introduction

A Pandas DataFrame can be thought of as a two-dimensional table, similar to a spreadsheet, with rows and columns. It allows for seamless handling, transformation, and analysis of structured data. Programmers find Pandas DataFrames valuable due to their intuitive and user-friendly interface, which simplifies the process of data manipulation and analysis tasks.

For data analytics, Pandas DataFrames provide a robust toolkit that enables quick exploration and transformation of data. The library offers a wide range of functions and methods that facilitate tasks such as data cleaning, filtering, merging, grouping, and aggregation. With Pandas DataFrames, data analysts can efficiently process and analyze large datasets, extracting meaningful insights and patterns.

Developers also benefit from Pandas DataFrames as they provide a convenient and efficient way to handle and transform data within their applications. The flexibility of Pandas allows developers to seamlessly integrate DataFrame operations into their workflows, enabling tasks such as data preprocessing, feature engineering, and data integration. Pandas DataFrames also play a crucial role in data visualization, facilitating the creation of informative and visually appealing plots and charts.

Moreover, Pandas DataFrames offer compatibility with other popular libraries and tools in the Python ecosystem, such as NumPy, Matplotlib, and scikit-learn, enabling seamless integration into existing data analysis and machine learning pipelines.

# 7.2 Manipulate and query over DataFrames

In the context of DataFrames, manipulating refers to making changes or performing operations on the data stored in a DataFrame. This includes, initializing, filtering rows, adding or removing columns, changing values, sorting, grouping, and more. These operations allow us to extract useful insights or prepare it for further analysis. In other hands, querying refers to retrieving specific information from the data stored in a DataFrame. When we query a DataFrame, we are essentially asking it to return a subset of the data that matches certain conditions or criteria. For example, we might want to retrieve all the rows where a certain column has a specific value or find the maximum value in a particular column. By querying the DataFrame, we can extract the exact information we need without having to manually search through the entire dataset.

## 7.2.1 Initialize a DataFrame

Initializing a Pandas DataFrame refers to the process of creating a new DataFrame object and assigning it initial values or data. In simpler terms, it's the step of setting up a blank table-like structure that can hold and organize data. When initializing a DataFrame, we typically provide the data to be stored in the form of a dictionary, a list of lists, a NumPy array, or another DataFrame. The data can be structured with labeled columns and rows, similar to a table or spreadsheet (see figure 9).

![A screenshot of a data table Description automatically generated](images/image-5.png)

Figure 9: representation and structure of Pandas DataFrame

The basic syntax of the  constructor is:

import pandas as pd

df = pd.DataFrame(data=None, index=None, columns=None, dtype=None, copy=False)

Here's a brief explanation of each parameter:

*   data: The data that will be used to create the DataFrame. It can be a NumPy ndarray, dict, or another DataFrame.
*   index: The row labels for the DataFrame. This parameter should be a sequence of values with the same length as the number of rows in the data.
*   columns: The column labels for the DataFrame. This parameter should be a sequence of values with the same length as the number of columns in the data.
*   dtype: The data type for the DataFrame. This parameter should be a NumPy dtype.

The table below describes the code of different ways of initializations:

| Description | Code Example |
| Create an empty DataFrame and add data later | import pandas as pddf = pd.DataFrame()df['Name'] = ['John', 'Peter', 'Amy', 'James']df['Age'] = [32, 25, 18, 45]df['Gender'] = ['M', 'M', 'F', 'M'] |
| Create a DataFrame from a dictionary | import pandas as pddata = {'Name': ['John', 'Peter', 'Amy', 'James'],'Age': [32, 25, 18, 45],'Gender': ['M', 'M', 'F', 'M']}df = pd.DataFrame(data) |
| Create a DataFrame from a list of lists | import pandas as pddata = [['John', 32, 'M'],['Peter', 25, 'M'],['Amy', 18, 'F'],['James', 45, 'M']]df = pd.DataFrame(data, columns=['Name', 'Age', 'Gender']) |
| Create a DataFrame from a list of dictionaries | import pandas as pddata = [{'Name': 'John', 'Age': 32, 'Gender': 'M'},{'Name': 'Peter', 'Age': 25, 'Gender': 'M'},{'Name': 'Amy', 'Age': 18, 'Gender': 'F'},{'Name': 'James', 'Age': 45, 'Gender': 'M'}]df = pd.DataFrame(data) |
| Create a DataFrame from a Python function that generates data | import pandas as pdimport numpy as npdef generate_data(n):data = {'x': np.random.randn(n), 'y': np.random.randn(n)}return pd.DataFrame(data)df = generate_data(100) |
| Create a DataFrame from a NumPy array | import pandas as pdimport numpy as npdata = np.array([['John', 32, 'M'],['Peter', 25, 'M'],['Amy', 18, 'F'],['James', 45, 'M']])df = pd.DataFrame(data, columns=['Name', 'Age', 'Gender']) |
| Create a DataFrame from another data sources | #from a Numpy arrayimport pandas as pdimport numpy as npdata = np.array([['John', 32, 'M'],['Peter', 25, 'M'],['Amy', 18, 'F'],['James', 45, 'M']])df = pd.DataFrame(data, columns=['Name', 'Age', 'Gender']) |
| #from a JSON filedf2 = pd.read_json('data.json') |
| #from a SQL databaseconn = sqlite3.connect('mydatabase.db')query = "SELECT * FROM mytable"df = pd.read_sql_query(query, conn) |

## 7.2.2 Iterating over a DataFrame

Iterating over a Pandas DataFrame means going through each element, row, or column of the DataFrame to perform some operations or access the data. It allows us to process the data in a sequential manner and perform tasks like calculations, filtering, or transformation on the DataFrame's content.

Iterating over a DataFrame in Pandas can be accomplished using different methods, including iterrows(), itertuples(),  or iteritems(). These methods provide access to the rows, tuples, or items of the DataFrame, allowing us to perform specific operations on them. As we discussed in the previous chapter on Pandas series, different ways of iteration can be categorized as lazy, eager, or utilizing vectorized operations. In this chapter, we will summarize the main approaches for iterating over a DataFrame in the table format below. For more detailed information, please refer to the chapter on Pandas series.

| Description | Code Example |
| **Using iterrows():** This method iterates over the rows of the DataFrame as (index, Series) pairs, where the index is the row label and the Series is a Pandas Series containing the data for the row. However, it can be slow and inefficient for large DataFrames. | import pandas as pddf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie'],'age': [25, 30, 35]})for index, row in df.iterrows():print(row['name'], row['age']) |
| **Using itertuples():** This method is faster than **iterrows()** because it returns a named tuple for each row instead of a Series object. The named tuple has fields for each column, and the field names are the same as the column names. | import pandas as pddf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie'],'age': [25, 30, 35]})for row in df.itertuples():print(row.name, row.age) |
| **Using vectorized operations:** Pandas is designed to work with vectorized operations, which are much faster than iterating over rows. Instead of iterating, we can use built-in functions like **apply()**, **map()**, **groupby()**, and **agg()** to perform operations on the entire DataFrame or specific columns. | import pandas as pddf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie'],'age': [25, 30, 35]})# example using apply()df['name_length'] = df['name'].apply(len)print(df) #Output :# name age name_length# 0 Alice 25 5# 1 Bob 30 3# 2 Charlie 35 7 |
| **Using a list comprehension:** List comprehension is primarily used to create new lists, and if we need to modify or access individual elements of a DataFrame. | import pandas as pd# Create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'],'Age': [25, 30, 35]})# Use a list comprehension to iterate over the DataFrameages = [age for age in df['Age']]# Print the ages listprint(ages) |

In addition, we can iterate over the columns of a DataFrame as follow:

import pandas as pd

# Create a sample DataFrame

data = {'Name': ['John', 'Emma', 'Michael'],

'Age': [25, 30, 35],

'City': ['New York', 'London', 'Paris']}

df = pd.DataFrame(data)

# Iterate over columns

for column in df:

print(column)

print(df[column])

In this code, we use a for loop to iterate over the columns of the DataFrame. In each iteration, the variable column represents the name of the current column. Inside the loop, we print the column name using **print(column)**. This will output the name of the column (**Name**, **Age**, or **City**). We use **df[column]** to access the data in the current column. This will give us a Series object containing the data for that column.

Another practical way to iterate over columns of DataFrame is by using the function **iteritems()**. Here is an example:

import pandas as pd

# Create a sample DataFrame

data = {'Name': ['John', 'Emma', 'Michael'],

'Age': [25, 30, 35],

'City': ['New York', 'London', 'Paris']}

df = pd.DataFrame(data)

# Iterate over columns

for column_name, column_data in df.iteritems():

print("Column:", column_name)

print("Data:")

print(column_data)

In this example, we use the **iteritems()** method to iterate over the columns of the DataFrame. Inside the loop, we have access to both the column name and the column data. The **iteritems()** method returns an iterator that yields pairs of column names and Series (**column_data**). During each iteration, the column name is provided as the key, and the corresponding Series object is provided as the value. This approach allows us to perform specific operations or access the data in each column individually during the iteration.

## 7.2.3 Filtering and selecting from DataFrame

Filtering and selecting from a DataFrame involve the process of extracting specific rows or columns based on certain conditions or criteria. It allows us to narrow down the data to focus only on the information that meets our requirements. Filtering typically refers to the process of selecting rows from a DataFrame that satisfy specific conditions. For example, we can filter a DataFrame to only include rows where the Age column is greater than 30\. Selecting, on the other hand, refers to choosing specific columns or variables from a DataFrame that we want to work with. For instance, we can select only the Name and Salary columns from a DataFrame while excluding others. Both filtering and selecting are important operations in data analysis as they allow us to focus on relevant data subsets and perform calculations or analyses on them. By applying conditions or specifying columns of interest, we can extract meaningful insights or perform further manipulations on the selected data. Here are some common methods for filtering and selecting from DataFrame:

| Description | Code |
| Using Boolean indexing: It’s a technique used to filter rows of a Pandas DataFrame based on a Boolean condition. It involves using a Boolean expression to create a Boolean mask, which is then used to select the rows of the DataFrame where the mask evaluates to **True**. | import pandas as pd# Create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35], 'Gender': ['M', 'M', 'F']})# Filter the DataFrame based on one conditionfiltered_df_one = df[df['Age'] > 25]# Filter the DataFrame based on multiple conditionsfiltered_df_multiple = df[(df['Age'] > 25) & (df['Gender'] == 'F')]# Print the filtered DataFramesprint(filtered_df_one) # Output :# Name Age Gender# 1 Bob 30 M# 2 Charlie 35 Fprint(filtered_df_multiple) # Output:# Name Age Gender# 2 Charlie 35 F |
| Using **loc[]**: This method is used to filter a DataFrame based on label-based indexing. It allows us to select specific rows and columns by specifying the labels or boolean conditions.The general syntax for using **loc[]** to filter a DataFrame is as follows:df.loc[row_label(s), column_label(s)] | import pandas as pd# Create a sample DataFramedata = {'Name': ['Alice', 'Bob', 'Charlie', 'Dave', 'Eve'],'Age': [25, 32, 28, 40, 35],'City': ['New York', 'London', 'Paris', 'Tokyo', 'Sydney'] }df = pd.DataFrame(data)# 1\. Selecting specific rowsprint(df.loc[2]) # Select a single rowprint(df.loc[[1, 3, 4]]) # Select multiple rows# 2\. Selecting specific columnsprint(df.loc[:, 'Name']) # Select a single columnprint(df.loc[:, ['Name', 'Age']]) # Select multiple columns# 3\. Selecting specific rows and columnsprint(df.loc[2, 'Name']) # Select a single row and columnprint(df.loc[[1, 3, 4], ['Name', 'Age']]) # Select multiple rows and columns# 4\. Filtering based on conditionsprint(df.loc[df['Age'] > 30]) # Filter rows based on a condition |
| Using **isin()**: This method provides a way to filter a DataFrame based on whether values in a particular column belong to a specified list or array. It allows us to select rows that have values matching any element in the given list. The general syntax for using **isin()** to filter a DataFrame is as follows:df[df['column_name'].isin(list_or_array)] | import pandas as pd# Create a sample DataFramedata = {'Name': ['Alice', 'Bob', 'Charlie', 'Dave', 'Eve'],'Age': [25, 32, 28, 40, 35],'City': ['New York', 'London', 'Paris', 'Tokyo', 'Sydney'] }df = pd.DataFrame(data)# Case 1: Selecting rows based on multiple valuesfiltered_df = df[df['City'].isin(['New York', 'London'])]print(filtered_df)# Case 2: Filtering with a list or array variablecities_to_include = ['Paris', 'Tokyo']filtered_df = df[df['City'].isin(cities_to_include)]print(filtered_df)# Case 3: Applying isin() to multiple columnsfiltered_df = df[df['City'].isin(['New York', 'London']) &#124; df['Age'].isin([40, 35])]print(filtered_df) |
| Using **between()**:This method allows us to extract rows based on a range of values for a specific column. This method is useful when we want to include only the rows that fall within a specified range. The syntax for using **between()** is as follows:_df = df[df['column_name'].between(left,right, inclusive=both)] 
*   **left**: The left endpoint of the range.
*   **right**: The right endpoint of the range.
*   **inclusive**: parameter having three possible values: **'both'**, **'left'**, and **'right'**

This method is optimized for range-based filtering and can take advantage of internal optimizations in Pandas, resulting in faster execution. | import pandas as pddata = {'Values': [1, 2, 3, 4, 5]}df = pd.DataFrame(data)# Filter the DataFrame based on the 'Values' column between 2 and 4 (inclusive on both bounds)filtered_df_both = df[df['Values'].between(2, 5, inclusive='both')]print(filtered_df_both) # Output : 2 3 4 5# Filter the DataFrame based on the 'Values' column between 2 and 4 (inclusive on the left bound)filtered_df_left = df[df['Values'].between(2, 5, inclusive='right')]print(filtered_df_left) # Output : 3 4 5# Filter the DataFrame based on the 'Values' column between 2 and 4 (inclusive on the right bound)filtered_df_right = df[df['Values'].between(2, 5, inclusive='Left')]print(filtered_df_right) # Output : 2 3 4 |
| Using list comprehension: It can provide a flexible way to filter a DataFrame based on custom conditions. However, it may not be as efficient as other built-in methods like **query()**, **where()**, or **isin()**, especially for large datasets. | import pandas as pd# Create a DataFramedata = {'Name': ['Alice', 'Bob', 'Charlie', 'Dave'],'Age': [25, 30, 35, 40]}df = pd.DataFrame(data)# Filter the DataFrame using list comprehensionfiltered_rows = [row for index, row in df.iterrows() if row['Age'] > 30]# Create a new DataFrame from the filtered rowsfiltered_df = pd.DataFrame(filtered_rows)# Print the filtered DataFrameprint(filtered_df) |
| Selecting multiple columns : In this example, we select the **Name** and **Gender** columns of the DataFrame df using the indexing operator **[]** and a list of column names. The resulting **name_gender_columns** DataFrame contains only the selected columns. | import pandas as pd# Create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35], 'Gender': ['F', 'M', 'M']})# Select the Name and Gender columnsname_gender_columns = df[['Name', 'Gender']]# Print the Name and Gender columnsprint(name_gender_columns) # Output :# Name Gender# 0 Alice F# 1 Bob M# 2 Charlie M |

In addition to these common methods, Pandas offers two more powerful methods for filtering and querying DataFrames:

### Using query() method

This method provides a convenient way to filter a DataFrame based on a specified expression. It allows us to select rows that meet certain conditions by providing a string containing the filtering criteria. The general syntax for using query() to filter a DataFrame is as follows:

DataFrame.query(expr, inplace=False, **kwargs)

where :

*   expr: The expression to evaluate as a string. It should be a boolean expression or a query string.
*   inplace (optional): If set to True, the original DataFrame will be modified in place. Default is False.
*   **kwargs (optional): Additional keyword arguments that can be used to refer to variables in the query expression.

Here's a code example demonstrating the different cases of using the query() method to filter a DataFrame:

import pandas as pd

# Create a sample DataFrame

data = {

'Name': ['Alice', 'Bob', 'Charlie', 'Dave', 'Eve'],

'Age': [25, 32, 28, 40, 35],

'City': ['New York', 'London', 'Paris', 'Tokyo', 'Sydney'] }

df = pd.DataFrame(data)

# Basic filtering

filtered_df = df.query('Age > 30')

print(filtered_df)

# Complex filtering : combining multiple conditions using logical operators

filtered_df = df.query('Age > 30 and City == "London"')

print(filtered_df)

# Referencing variables

age_threshold = 30

filtered_df = df.query('Age > @age_threshold')

print(filtered_df)

In addition, we can select specific columns from a DataFrame by including the column names in the query string. Here's how we can select columns using the **query()** function:

selected_columns = df.query('Age > 26')[['Name', 'City']]

In short, using the query() method to filter DataFrames has a number of advantages:

1.  Simplified Syntax: The query() method allows us to write filtering conditions using a string-based expression, making it more similar to standard SQL syntax. This can be advantageous if we are already familiar with SQL or find it more intuitive to write conditions as strings.
2.  Column Name Usage: With query(), we can directly reference column names in the query expression without explicitly referencing the DataFrame variable. This can make the code more readable and reduce the chances of errors caused by incorrect DataFrame references.
3.  Expression Evaluation: The query() method performs expression evaluation internally, which can lead to potential performance optimizations. It enables to use efficient query parsers and can take advantage of underlying optimizations provided by Pandas. In certain cases, this can result in faster execution compared to boolean indexing.

### Using Where() method

This function is used to filter a DataFrame based on a specified condition. It returns a new DataFrame with the same shape as the original DataFrame but with values from the original DataFrame where the condition is met and NaN (Not a Number) where the condition is not met. The general syntax for using where() to filter a DataFrame is as follows:

df.where(condition, other=NaN, inplace=False, axis=None, level=None, errors='raise')

Here's an explanation of the parameters and behavior of the where() function:

*   condition: The condition that determines whether to keep the value or replace it with NaN. It can be a boolean expression or a callable that takes a DataFrame and returns a boolean DataFrame.
*   other: The value to replace the elements that do not satisfy the condition. By default, it is set to NaN.
*   inplace: If set to True, the original DataFrame will be modified in-place, and no new DataFrame could be returned. By default, it is set to False.
*   axis: Specifies the axis along which to apply the filtering. By default, it is applied to both rows and columns.
*   level: Specifies the level(s) on which to apply the filtering if the DataFrame has a MultiIndex.
*   errors: Specifies how to handle errors when evaluating the condition. The default value is raise, which raises any errors encountered.

# Create a sample DataFrame

data = {

'Name': ['Alice', 'Bob', 'Charlie', 'Dave', 'Eve'],

'Age': [25, 32, 28, 40, 35],

'City': ['New York', 'London', 'Paris', 'Tokyo', 'Sydney'],

'Salary': [50000, 60000, 45000, 70000, 55000]

}

df = pd.DataFrame(data)

# Case 1: Filtering based on a condition

condition = df['Age'] > 30

filtered_df = df.where(condition)

print("Case 1: Filtering based on a condition")

print(filtered_df)

# Case 2: Filtering rows selectively

condition = df['City'].isin(['London', 'Paris', 'Sydney'])

filtered_df = df.where(condition, axis=0)

print("\nCase 3: Filtering rows selectively")

print(filtered_df)

# Case 3: Handling missing values

condition = df['Age'] > 30

filtered_df = df.where(condition, other=-1)

print("\nCase 4: Handling missing values")

print(filtered_df)

# Case 4: Filtering using logical operators

condition1 = df['Age'] > 30

condition2 = df['Salary'] < 60000

filtered_df = df.where(condition1 & condition2)

print("\nCase 5: Filtering using logical operators")

print(filtered_df)

Using where(), we can also apply different conditions to different attributes/columns of the DataFrame. Here are two cases:

Case 1: When the logical statement between the two conditions is an 'AND'

If we want to assign different **other** values for each attribute based on the conditions using the **AND** operator, we apply **np.where()** twice in sequence. Here's an example:

condition1 = df['Age'] > 30

condition2 = df['Salary'] < 60000

filtered_df = df.where(condition1, other=np.nan).where(condition2, other=0)

The logical statement between the two conditions is an **AND** operation. The **where()** method is applied twice in sequence, and each time it is applied with a different condition.

*   The first where() operation filters the DataFrame based on the statement condition1  = (df['Age'] > 30), replacing the values that do not satisfy the condition with NaN.
*   The second where() operation is applied on the result of the previous operation. It filters the DataFrame further based on the statement condition2 = (df['Salary'] < 60000), replacing the values that do not satisfy the condition with 0.

Therefore, the resulting DataFrame filtered_df will contain values where both conditions condition1 and condition2 are satisfied. Values that do not meet either condition will be replaced with NaN.

Case 2: When the logical statement between the two conditions is an 'AND'

If we want to assign different other values for each attribute based on the conditions using the OR operator, we can use multiple np.where() statements. Here's an example:

filtered_df = pd.DataFrame({

'Age': np.where(df['Age'] > 30, df['Age'], np.nan),

'Salary': np.where(df['Salary'] < 60000, df['Salary'], 0)

})

In this code, two separate np.where() statements are used to apply different conditions to different attributes/columns of the DataFrame:

*   For the Age column, it checks if each value is greater than 30\. If the condition is True, it assigns the original value, otherwise, it assigns np.nan.
*   For the Salary column, it checks if each value is less than 60000\. If the condition is True, it assigns the original value, otherwise, it assigns 0.

By using separate np.where() statements, we can assign different other values for each attribute based on the conditions using the OR operator.

To achieve efficient and concise complex data manipulations and filtering, especially when working with DataFrames, Pandas provides a powerful combination of the where() function with anonymous lambda functions, along with the versatile apply() method. Let's delve into an explanation of how these mechanisms work:

Using Lambda Function with where() for DataFrame Filtering

We propose the code below that demonstrates the usage of a lambda function for complex filtering conditions, replacing values based on conditions using where(), and how the choice of axis parameter affects whether the lambda function is applied column-wise or row-wise.

import pandas as pd

# Create a sample DataFrame

data = {'Name': ['Alice', 'Saida', 'Pep', 'David'],

'Age': [25, 30, 35, 40],

'Salary': [50000, 60000, 70000, 80000]}

df = pd.DataFrame(data)

# Filter the DataFrame using a lambda function with complex conditions

filtered_df = df.where(lambda x: (x['Age'] > 30) & (x['Salary'] < 70000) | (x['Name'].str.contains('a', case=False)), other=pd.Series({'Name': 'Unknown', 'Age': -1, 'Salary': -1}), axis=1)

print(filtered_df) # Output :

# Name Age Salary

# 0 Alice 25 50000

# 1 Saida 30 60000

# 2 Unknown -1 -1

# 3 David 40 80000

# Create a new attribute whose replaced values are defined by a formula using a lambda function.

filtered_df['AdjustedSalary'] = filtered_df['Salary'].where(lambda x: x > 55000, lambda x: x * 1.1)

# Print the filtered DataFrame

print(filtered_df) # Output :

# Name Age Salary AdjustedSalary

# 0 Alice 25 50000 55000.0

# 1 Saida 30 60000 60000.0

# 2 Unknown -1 -1 -1.1

# 3 David 40 80000 80000.0

In this example, the lambda function combines multiple conditions using logical operators (& and |). It filters the DataFrame based on the following conditions:

*   Age greater than 30 and Salary less than or equal to 70000
*   Name contains the letter 'a' (case-insensitive)

If the conditions are met for a particular row, the values in that row are kept unchanged. Otherwise, the row values are replaced with the corresponding other values specified (Name: Unknown, Age: -1, Salary: -1).

Finally, a new column called 'AdjustedSalary' is created in filtered_df. The where() function is used to apply a lambda function to each value in the 'Salary' column. If the value is greater than 55000, it remains unchanged. Otherwise, the lambda function multiplies the value by 1.1 (adding a 10% increase to salaries that are below 55000). In short, this example shows that by using a lambda function, we can implement complex filtering scenarios that involve multiple conditions and different logical operators, offering greater flexibility in data manipulation.

Another important aspect to take into consideration when we use where() function is the axis parameter. It helps us specify whether we want to apply a lambda function column-wise (axis=1) or row-wise (axis=0).

When axis=1 is used in the where() function, the lambda function is applied column-wise, and the filtering condition is checked for each column individually. This means that we are treating each column as an individual entity, and the lambda function operates on the values within each column separately. If the condition is not met for a particular column, the values in that column are replaced with the corresponding other values specified. In our example, if we apply a lambda function row-wise (axis=0), we would consider each row separately. We can perform operations or conditions on the values within each row, combining information from different columns of that specific row.

Using Apply() Function with where() for DataFrame Filtering

The main usage of using apply() function along with where() in order to filter a Pandas DataFrame is when we need to apply a custom function or perform complex operations on each element or row, and then selectively filter the DataFrame based on the results. Here are some common use cases where this combination can be beneficial:

import pandas as pd

# Create a sample DataFrame

data = {'Name': ['Alice', 'Saida', 'Pep', 'David'],

'Age': [25, 30, 35, 40],

'Salary': [50000, 60000, 70000, 80000]}

df = pd.DataFrame(data)

# Use of apply function with Custom function using if logic for labeling 'High' or 'Low' based on 'Salary'

def label_salary(row):

if row['Salary'] >= 70000:

return 'High'

else:

return 'Low'

df['Salary_Label'] = df.apply(label_salary, axis=1)

# Use of apply function with lambda function using if logic for labeling 'High' or 'Low' based on 'Salary'

df['Age_Label'] = df['Age'].apply(lambda x: 'Senior' if x > 30 else 'Junior')

print(df) # Output :

# Name Age Salary Salary_Label Age_Label

# 0 Alice 25 50000 Low Junior

# 1 Saida 30 60000 Low Junior

# 2 Pep 35 70000 High Senior

# 3 David 40 80000 High Senior

In the code above, firstly, we define a custom function named label_salary that takes a row as input. It checks if the 'Salary' value in that row is greater than or equal to 70000\. If it is, it assigns the label 'High'; otherwise, it assigns the label 'Low'. We then use apply() with axis=1 to apply this custom function to each row of the DataFrame and assign the results to a new column called 'Salary_Label'. Then, secondly, we use apply() with a lambda function to apply a conditional logic on the Age column. The lambda function checks if the value x is greater than 30\. If it is, it assigns the label 'Senior'; otherwise, it assigns the label 'Junior'. The results are assigned to a new column called 'Age_Label'.

The intent of this code is to showcase how to use apply() with a custom function and a lambda function to apply specific logic on DataFrame columns. In this case, it labels the Salary column as 'High' or 'Low' based on a threshold and labels the Age column as 'Senior' or 'Junior' based on another threshold.

### 7.2.4 Sorting a DataFrame

Sorting a DataFrame involves arranging the rows or columns in a specific order based on the values in one or more columns. For example, we can sort a DataFrame of student records by the Name column in alphabetical order or sort it by the Age column in ascending order to see the youngest students first. Sorting helps us easily identify trends, find specific values, or perform further analyses on the organized data. Sorting a DataFrame can be done in either ascending or descending order. Ascending order means arranging the values from the lowest to the highest (e.g., sorting numbers from 1 to 10), while descending order means arranging them from the highest to the lowest (e.g., sorting numbers from 10 to 1).

The main method proposed for sorting a DataFrame is the function sort_values() which is used to sort the rows of a DataFrame by the values in one or more columns. It returns a new DataFrame sorted in ascending or descending order, based on the values in the specified column(s).

The basic syntax for sort_values() is:

DataFrame.sort_values(by, axis=0, ascending=True, inplace=False, ignore_index=False, key=None)

where the arguments are defined as follows:

by (Required): A string or list of strings that represent the column(s) to sort by. If by is a list, the columns will be sorted by the first element in the list first, then by the second element in the list, and so on.

Axis (Optional): An integer that represents the axis to sort along. axis=0 (default) sorts by rows, while axis=1 sorts by columns.

Ascending(Optional): A boolean or a list of booleans that represent the sorting order. True sorts in ascending order, while False sorts in descending order. If ascending is a list, it must be of the same length as the by parameter.

inplace(Optional): A boolean that represents whether to modify the original DataFrame in place or return a new sorted DataFrame. If inplace=True, the method will return None.

ignore_index(Optional): A boolean that represents whether to reset the index of the returned DataFrame to a new RangeIndex or not. If ignore_index=True, the new index will start from 0.

key(Optional): A function that is applied to the values in the specified column(s) before sorting. This can be useful for sorting values that are not naturally sortable, such as strings with mixed cases.

There are other several ways to sort a Pandas DataFrame in Python. Here are some common methods with examples:

| Description | Code Example |
| Sort by a single or multiple columns : To sort a DataFrame by a single column, we can use the **sort_values()** method. | import pandas as pd# create a sample DataFramedf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie'],'age': [25, 30, 20], 'salary': [50000, 70000, 40000] })# sort by the 'age' column in descending orderdf_sorted_one = df.sort_values(by='salary', ascending=False)print(df_sorted_one) # Output :# name age salary# 1 Bob 30 70000# 0 Alice 25 50000# 2 Charlie 20 40000# sort by the 'age' column and then by the 'salary' columndf_sorted_mult = df.sort_values(by=['age', 'salary'])print(df_sorted_mult) # Output :# name age salary# 2 Charlie 20 40000# 0 Alice 25 50000# 1 Bob 30 70000 |
| Sort by index : To sort a DataFrame by index, we can use the **sort_index()** method. | import pandas as pd# create a sample DataFramedf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie'],'age': [25, 30, 20], 'salary': [50000, 70000, 40000]}, index=[2, 0, 1])# sort by index in descending orderdf_sorted = df.sort_index(ascending=False)print(df_sorted) # Output :# name age salary# 2 Alice 25 50000# 1 Charlie 20 40000# 0 Bob 30 70000 |
| Sorting using **nlargest()** and **nsmallest()** :They are methods that can be used to get the top n largest or smallest values from a DataFrame or Series. | # create a sample DataFramedf = pd.DataFrame({'name': ['Alice', 'Bob', 'Charlie', 'David'],'age': [25, 30, 20, 35], 'salary': [50000, 70000, 40000, 80000] })# Sort by the top 2 salariesdf_sorted_top = df.nlargest(2, 'salary')print(df_sorted_top) # Output :# name age salary# 3 David 35 80000# 1 Bob 30 70000# sort by the bottom 2 salariesdf_sorted_bottom = df.nsmallest(2, 'salary')print(df_sorted_bottom) # Output :# name age salary# 2 Charlie 20 40000# 0 Alice 25 50000 |
| Sorting using **rank()** : It’s used to assign ranks to the elements in a DataFrame or Series based on the values. It returns a new DataFrame or Series with the same shape as the input, but with a new column or index containing the rank values. | import pandas as pd# create a sample DataFramedata = {'Name': ['Alice', 'Bob', 'Charlie', 'Dave'],'Score': [87, 72, 65, 92]}df = pd.DataFrame(data)# assign ranks to the 'Score' columndf['Rank'] = df['Score'].rank(ascending=False)# print the resultprint(df) # Output :# Name Score Rank# 0 Alice 87 2.0# 1 Bob 72 3.0# 2 Charlie 65 4.0# 3 Dave 92 1.0 |

### 7.2.5 Examples for filtering and sorting DataFrames

Example 1: Suppose we have a JSON file containing information about movies, including the title, year of release, director, and genre. we want to load the JSON data into a Pandas DataFrame, filter the DataFrame to only include movies released in the last 15 years, and then sort the resulting DataFrame by director in alphabetical order. To do this, we could use the following code:

import pandas as pd

import json

# load JSON data into DataFrame

with open('movies.json') as f:

data = json.load(f)

df = pd.DataFrame(data)

# filter DataFrame to only include movies released in the last 10 years

this_year = pd.Timestamp.today().year

df_filtered = df[df['year'] >= this_year - 15]

# sort filtered DataFrame by director in alphabetical order

df_sorted = df_filtered.sort_values('director', ascending=True)

# display resulting DataFrame

print(df_sorted)

Assuming the **movies.json** file contains data like this:

[ { "title": "The Shawshank Redemption", "year": 1994, "director": "Frank Darabont", "genre": "Drama" },

{ "title": "The Dark Knight", "year": 2008, "director": "Christopher Nolan", "genre": "Action" },

{ "title": "Inception", "year": 2010, "director": "Christopher Nolan", "genre": "Science Fiction" },

...]

The output would be:

**title**  **year**  **director**  **genre**

4 The Dark Knight 2008 Christopher Nolan Action

6 Inception 2010 Christopher Nolan Science Fiction

12 The Social Network 2010 David Fincher Drama

7 Django Unchained 2012 Quentin Tarantino Western/Action

This DataFrame includes only movies released in the last 15 years, and is sorted by director in alphabetical order.

Example 2:  Suppose we have a CSV file containing information about movies, including the movie title, director, year of release, box office revenue, and the movie's rating on Rotten Tomatoes. We want to load the CSV data into a Pandas DataFrame, filter the DataFrame to only include movies directed by either Quentin Tarantino or Martin Scorsese that were released between 1990 and 2020 and made at least $100 million at the box office. Then, we want to sort the resulting DataFrame by the Rotten Tomatoes rating in descending order. To do this, we could use the following code:

import pandas as pd

# load CSV data into DataFrame

df = pd.read_csv('movies.csv')

# filter DataFrame to only include movies directed by Quentin Tarantino or Martin Scorsese released

# between 1990 and 2020 with box office revenue of at least $100 million

df_filtered = df[(df['director'].isin(['Quentin Tarantino', 'Martin Scorsese'])) &

(df['year'] >= 1990) & (df['year'] <= 2020) &

(df['box_office'] >= 100000000)]

# sort filtered DataFrame by Rotten Tomatoes rating in descending order

df_sorted = df_filtered.sort_values('rotten_tomatoes', ascending=False)

# display resulting DataFrame

print(df_sorted)

This DataFrame includes only movies directed by Quentin Tarantino or Martin Scorsese released between 1990 and 2020 that made at least $100 million at the box office, and is sorted by Rotten Tomatoes rating in descending order.

Example 3:

Suppose we have a NumPy array that contains information about the performance of different stocks, including their ticker symbols, prices, and volumes. we want to convert this NumPy array into a Pandas DataFrame, filter the DataFrame to only include stocks that have a price-to-earnings (P/E) ratio under a certain threshold, and then sort the resulting DataFrame by volume.

import numpy as np

import pandas as pd

# Create a sample numpy array

data = np.array([

['AAPL', 150.25, 25.0],

['GOOG', 1000.10, 30.0],

['TSLA', 600.75, 200.0],

['AMZN', 2500.50, 35.0],

['FB', 300.25, 40.0]

])

# Convert the numpy array into a pandas DataFrame

df = pd.DataFrame(data, columns=['Ticker', 'Price', 'PE Ratio'])

# Filter the DataFrame to only include stocks with a P/E ratio under 50

filtered_df = df[df['PE Ratio'] < 50]

# Sort the filtered DataFrame by volume in descending order

sorted_df = filtered_df.sort_values(by='Price', ascending=False)

print(sorted_df)

In this example, we convert the NumPy array into a Pandas DataFrame using the **pd.DataFrame()** function and specify the column names. We then filter the DataFrame using Pandas syntax to only include stocks with a P/E ratio under 50, and create a new filtered DataFrame. Finally, we sort the filtered DataFrame by volume using the **sort_values()** method.

The resulting output will be:

# Ticker Price PE Ratio

# 3 AMZN 2500.50 35.0

# 2 TSLA 600.75 200.0

# 4 FB 300.25 40.0

# 1 GOOG 1000.10 30.0

This output shows the stocks that meet the P/E ratio filter, sorted by price in descending order.

## 7.3 Reshape DataFrames

Reshaping a DataFrame means restructuring its layout or changing its organization to make it more organized and suitable for analysis or presentation. Imagine we have a table that represents a football tournament, and each row corresponds to a specific team. The columns contain information about the team's performance, such as the number of wins, losses, draws, and points earned. Reshaping the DataFrame involves reorganizing this table to better showcase the data. There are two common formats in which a DataFrame can be reshaped: wide format and long format (see figure 10).

![A table of sports teams Description automatically generated with medium confidence](images/image-6.png)

Figure 10: wide format (left) and long format(right) representation of Pandas DataFrame

1.  **Wide format:** In the wide format, each attribute (Wins, Losses, Draws, Points) has its own column. It's like having a table where each column represents a separate category. Each row corresponds to a specific team, and the values in each column provide information about that team's performance in the respective category. The wide format allows for easy comparison and quick analysis of individual attributes across different teams.
2.  **Long format:** In the long format, the attributes are gathered into a single column, and additional columns are used to identify the specific attribute and its corresponding value. It's like transforming the table into a more compact and organized representation. Each row consists of multiple columns, including the football team's name, the attribute name (such as Wins, Losses, Draws, Points), and the corresponding value for that attribute. The long format allows for flexibility in handling multiple attributes or variables. It's especially useful when we want to compare and analyze the different attributes of each team.

**Note**: Reshaping a DataFrame typically does not involve binary operations aimed at combining two or more DataFrames. Reshaping focuses on reorganizing the structure and layout of a single DataFrame, rather than combining multiple DataFrames. Reshaping operations, such as pivoting, stacking, or melting, are applied to a single DataFrame to transform its structure or orientation. These operations can involve rearranging rows, columns, or values within the same DataFrame.

Here is a description of the main reshaping methods and how they can be used:

*   pivot() method: This function is used to reshape DataFrames from long to wide format. It requires that the combination of index and column values be unique in the original DataFrame. If there are duplicate values, pivot() will raise a ValueError because it cannot handle multiple values for the same index and column combination. The constructor of this method is the following:

pv = pd.pivot(df, index='A', columns='B', values='C', aggfunc=np.sum)

And the commonly used arguments are:

*   index: The column(s) to use as the new index.
*   columns:  The column(s) to use as the new column headers.
*   values: The column(s) to use as the values.
*   aggfunc:  The function to use for aggregating values that have the same index/column combination.

import pandas as pd

# create a sample DataFrame

df = pd.DataFrame({

'Date': ['2021-01-01', '2021-01-01', '2021-01-02', '2021-01-02'],

'Country': ['USA', 'Canada', 'USA', 'Canada'], 'Cases': [100, 200, 150, 250]

})

# print original DataFrame

print(df)

# Date Country Cases

# 0 2021-01-01 USA 100

# 1 2021-01-01 Canada 200

# 2 2021-01-02 USA 150

# 3 2021-01-02 Canada 250

# pivot the DataFrame

pivoted_df = df.pivot(index='Date', columns='Country', values='Cases')

# print pivoted DataFrame

print(pivoted_df)

# Country Canada USA

# Date

# 2021-01-01 200 100

# 2021-01-02 250 150

*   pivot_table()  method : This function in Pandas allows us to transform a DataFrame by pivoting its columns and rows, which similar to pivot() function, but in addition, It allows us to specify an aggregation function, such as sum, average, count, etc., to determine how to consolidate multiple values for the same index and column combination. The constructor of this method is the following:

pvt = pivot_table(data, values=None, index=None, columns=None, aggfunc='mean', fill_value=None, margins=False, margins_name='All', dropna=True, observed=False)

*   data: The DataFrame to pivot.
*   values: The column to use for the values in the resulting table. If not specified, all columns will be used.
*   index: The column(s) to use as the index (rows) in the resulting table.
*   columns: The column(s) to use as the columns in the resulting table.
*   aggfunc: The aggregation function to use for calculating summary statistics. The default is 'mean'.
*   fill_value: The value to replace missing values with. The default is None.
*   margins: Whether to include row and column totals in the resulting table. The default is False.
*   margins_name: The name to use for the row and column totals. The default is 'All'.
*   dropna: Whether to exclude rows or columns with missing values. The default is True.
*   observed: Whether to only include observed values. The default is False.

import pandas as pd

# create a sample DataFrame

data = {'Name': ['John', 'Alice', 'Bob', 'John', 'Alice', 'Bob'],

'Subject': ['Math', 'Math', 'Science', 'Math', 'Science', 'Science'],

'Score': [85, 92, 78, 90, 89, 92]}

df = pd.DataFrame(data)

# pivot the DataFrame

pivoted_df = pd.pivot_table(df, values='Score', index='Name', columns='Subject', aggfunc='mean')

print(pivoted_df) # Output :

# Subject Math Science

# Name

# Alice 92.0 89.0

# Bob NaN 85.0

# John 87.5 NaN

Note: It's important to note that pivot_table() offers additional functionality beyond reshaping, as it allows us to perform advanced data aggregations and calculations based on grouping, filtering, and other parameters. pivot_table() is particularly useful for creating summary tables or generating insights from our data.

*   melt() method: This function is used to reshape DataFrames from wide to long format by unpivoting specified columns into rows. The constructor of this method is the following:

mg = pd.melt(df, id_vars='A', value_vars=['B', 'C'], var_name='variable', value_name='value')

and the commonly used arguments are:

*   id_vars: The column(s) to use as identifier variables.
*   value_vars: The column(s) to unpivot.
*   var_name:  The name of the new column to store the unpivoted column names.
*   value_name: The name of the new column to store the unpivoted column values.

import pandas as pd

# create a sample DataFrame

df = pd.DataFrame({

'Name': ['Alice', 'Bob'], 'Math': [90, 80], 'Science': [95, 85] })

# print original DataFrame

print(df) # Output :

# Name Math Science

# 0 Alice 90 95

# 1 Bob 80 85

# melt the DataFrame

melted_df = pd.melt(df, id_vars=['Name'], var_name='Subject', value_name='Score')

# print melted DataFrame

print(melted_df) # Output :

# Name Subject Score

# 0 Alice Math 90

# 1 Bob Math 80

# 2 Alice Science 95

# 3 Bob Science 85

*   stack() and unstack() methods: These methods in Pandas are used to reshape a DataFrame by converting between wide and long formats.

stack(): Think of stacking as piling up things on top of each other, like stacking blocks. The stack() method takes a DataFrame and turns the columns into rows, creating a longer and narrower format. It's like taking the columns and stacking them vertically to create a single column with a new index level. This operation is useful when we want to make our data more compact or when we have multiple variables measured at different time points or categories. The constructor of this method is the following:

stk = df.stack(level=-1, dropna=True)

*   level (optional): The level(s) of column labels to stack. By default, it stacks the innermost level (level=-1). We can specify an integer, list, or slice of levels.
*   dropna (optional): A boolean flag indicating whether to drop rows containing missing values (True by default).

unstack(): Think of unstacking as spreading things out, like unfolding a stack of folded clothes. The unstack() method takes a DataFrame and turns a specific index level into columns, creating a wider format. It's like taking the values at an index level and spreading them horizontally to create separate columns. This operation is useful when we want to compare and analyze different attributes or variables for each index value. The constructor of this method is the following:

unstk = df.unstack(level=-1, fill_value=None)

*   level (optional): The level(s) of the index to unstack. By default, it unstacks the innermost level (level=-1). We can specify an integer, list, or slice of levels.
*   fill_value (optional): A scalar value to use for filling any missing values created during the unstacking process.

Here is a code snippet showing how to employ these two methods:

import pandas as pd

# create a DataFrame

data = {'Name': ['John', 'Mary'],

'Math': [80, 90],

'English': [85, 92],

'Science': [92, 78]}

df = pd.DataFrame(data)

# Print original DataFrame

print(df) # Output :

# Name Math English Science

# 0 John 80 85 92

# 1 Mary 90 92 78

stacked_df = df.set_index('Name').stack().reset_index(level=1)

stacked_df.columns = ['Subject', 'Marks']

# Print stacked DataFrame

print(stacked_df) # Output :

# Subject Marks

# Name

# John Math 80

# John English 85

# John Science 92

# Mary Math 90

# Mary English 92

# Mary Science 78

unstacked_df = stacked_df.set_index(['Name', 'Subject']).unstack('Subject')

unstacked_df.columns = unstacked_df.columns.get_level_values(1)

print(unstacked_df) # Output :

# Subject English Math Science

# Name

# John 85 80 92

# Mary 92 90 78

As we can see, the stack() function has pivoted the DataFrame from a wide format to a long format by stacking the columns 'Math', 'English', and 'Science' into a single column 'Subject', creating a new index level 'Name'. Whereas, the unstack() function has pivoted the DataFrame from a long format to a wide format by unstacking the 'Subject' index level and creating new columns for each 'Subject'.

*   transpose() method: This method works by swapping the rows and columns in the DataFrame. The index labels become the column headers, and the column headers become the index labels. The values of the DataFrame remain the same, but their positions change. Here is a code snippet showing how to use this method:

import pandas as pd

# create a sample DataFrame

data = {'Name': ['John', 'Alice', 'Bob'],

'Age': [25, 30, 35],

'Country': ['USA', 'Canada', 'Australia']}

df = pd.DataFrame(data)

# transpose the DataFrame

df_transposed = df.transpose()

print(df) # Output:

# Name Age Country

# 0 John 25 USA

# 1 Alice 30 Canada

# 2 Bob 35 Australia

print(df_transposed) # Output:

# 0 1 2

# Name John Alice Bob

# Age 25 30 35

# Country USA Canada Australia

As we can see, the transpose function has flipped the rows and columns of the DataFrame. The column names are now row indices, and the row indices are now column names. Transposing a DataFrame can be useful when we want to rearrange the data to make it easier to work with. For example, if we have a DataFrame with many columns and we want to compare values across rows, it may be easier to transpose the DataFrame so that the rows become columns and the values become rows.

**Note** : It's important to note that transposing a DataFrame does not modify the original DataFrame. Instead, it returns a new transposed DataFrame that we can assign to a new variable if we want to keep the transposed version.

## 7.4 Combine DataFrames

Combining DataFrames refers to merging, joining, or concatenating multiple DataFrames together to create a larger, more comprehensive dataset. It's like bringing together different pieces of information from multiple sources to form a complete picture. Imagine we have several individual datasets, each containing different aspects of the same overall information. For example, we may have one DataFrame with customer names, another with their purchase history, and a third with their demographic information. When we combine these DataFrames, we merge or join them based on common columns or keys to create a new DataFrame that integrates all the available information. Pandas provides different ways and methods to combine DataFrames:

Using combine() method: This function in Pandas is used to combine two or more DataFrames or series with the same index or columns. The main role of such a method is to fill the missing values in one DataFrames with the values in another DataFrames.

Df3 = df1.combine(df2, func, fill_value=None)

Arguments:

*   df1: The first DataFrames.
*   df2: The second DataFrames.
*   func: The function to apply to the two DataFrames element-wise.
*   fill_value (optional): The value to use to fill NaN values in either DataFrames before applying the function. By default, NaN values are not filled.

Here's an example of the way this function can be used to combine two DataFrames:

import pandas as pd

import numpy as np

# create the first DataFrame

df1 = pd.DataFrame({

'A': [1, np.nan, np.nan, 4], 'B': [5, np.nan, np.nan, 8], 'C': [9, np.nan, 12, 13]

})

# create the second DataFrame

df2 = pd.DataFrame({

'A': [np.nan, 2, 3, np.nan], 'B': [np.nan, 6, 7, np.nan], 'C': [10, 11, np.nan, 14]

})

# combine the two DataFrames using the values from df1 where available

df_combined = df1.combine(df2, lambda x, y: np.where(pd.isna(x), y, x))

# print the combined DataFrame

print(df_combined) # Output:

# A B C

# 0 1.0 5.0 9.0

# 1 2.0 6.0 11.0

# 2 3.0 7.0 12.0

# 3 4.0 8.0 13.0

As we can see, **combine()** has combined the values from **df1** and **df2** by using the values from **df1** where they are available, and using the values from **df2** where the corresponding cells in **df1** are **NaN**. The resulting DataFrame contains columns '**A**', **'B'**, and **'C'**. We use the **where()** function from the NumPy library to apply the condition. The **where()** function checks if the value in **df1** is missing (**pd.isna(x)**), and if so, returns the corresponding value in **df2**, otherwise, it returns the value in **df1**. The **combine()** function can also be used to perform arithmetic operations between two DataFrames, such as addition, subtraction, multiplication, and division. In this case, the function fills missing values with 0 before performing the arithmetic operation. Here is an example:

import pandas as pd

import numpy as np

df1 = pd.DataFrame({'A': [1, 2, np.nan, 4], 'B': [5, np.nan, 7, 8]})

df2 = pd.DataFrame({'A': [10, 20, 30, 40], 'B': [50, 60, 70, 80]})

# Adding the two DataFrames using combine()

df3 = df1.combine(df2, lambda x, y: x + y, fill_value=0)

print(df3) #Output :

# A B

# 0 11.0 55.0

# 1 22.0 60.0

# 2 30.0 77.0

# 3 44.0 88.0

In this example, we have two DataFrames **df1** and **df2** with some missing values in **df1**. We use **combine()** to add the two DataFrames together and fill missing values with 0 before performing the addition. The lambda function provided to **combine()** specifies that we want to perform addition of the corresponding values from the two DataFrames.

**Using concat() method**: This function in Pandas is used to concatenate two or more DataFrames or series along a specified axis. It can concatenate DataFrames vertically or horizontally. It can handle DataFrames with different columns and indexes.

df = pd.concat(objs, axis=0, join='outer', ignore_index=False)

*   objs: A sequence or mapping of DataFrames or series.
*   axis (optional): The axis along which to concatenate the DataFrames or series (0 for row-wise, 1 for column-wise). The default is 0.
*   join (optional): The type of join to perform (inner, outer, left, or right). The default is 'outer'.
*   ignore_index (optional): Whether to reset the index of the concatenated DataFrames. The default is False.

Here's an example of the way this function can be used to concatenate two DataFrames:

import pandas as pd

# create the first DataFrame

df1 = pd.DataFrame({

'Name': ['Alice', 'Bob'], 'Age': [25, 30], 'City': ['New York', 'London'] })

# create the second DataFrame

df2 = pd.DataFrame({

'Name': ['Dave', 'Eve'], 'Age': [40, 45], 'City': ['Toronto', 'Sydney']})

# concatenate the two DataFrames vertically

df_concatenated = pd.concat([df1, df2])

# print the concatenated DataFrame

print(df_concatenated) # Output :

# Name Age City

# 0 Alice 25 New York

# 1 Bob 30 London

# 0 Dave 40 Toronto

# 1 Eve 45 Sydney

As we can see, concat() has simply stacked the rows from df2 beneath those of df1, creating a new DataFrame that contains all the rows from both original DataFrames. Note that the index values of the original DataFrames have been preserved in the concatenated DataFrame, so we end up with rows with index values 0, 1, and 2 from df1, followed by rows with index values 0, 1, and 2 from df2.

Using merge() method: It combines DataFrames based on matching values in one or more common columns. It's like finding common attributes or keys between the DataFrames and merging them horizontally, resulting in a DataFrame with combined information from both datasets.

df = pd.merge(left, right, how='inner', on=None, left_on=None, right_on=None)

*   left: The left DataFrames to merge.
*   right: The right DataFrames to merge.
*   how (optional): The type of merge to perform (inner, outer, left, or right). The default is 'inner'.
*   on (optional): The name or list of names of the key column(s) to merge on (if the column names are the same in both DataFrames).
*   left_on (optional): The name or list of names of the key column(s) in the left DataFrames to merge on (if the column names are different in the left and right DataFrames).
*   right_on (optional): The name or list of names of the key column(s) in the right DataFrames to merge on (if the column names are different in the left and right DataFrames).

Here's an example of the way this function can be used to merge two DataFrames:

import pandas as pd

# create the first DataFrame

df1 = pd.DataFrame({

'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35], 'City': ['New York', 'London', 'Paris']

})

# create the second DataFrame

df2 = pd.DataFrame({

'Name': ['Alice', 'Charlie', 'Dave'], 'Occupation': ['Doctor', 'Engineer', 'Lawyer'],

'Salary': [100000, 80000, 120000]

})

# merge the two DataFrames on the 'Name' column

df_merged = pd.merge(df1, df2, on='Name')

# print the merged DataFrame

print(df_merged) # Output :

# Name Age City Occupation Salary

# 0 Alice 25 New York Doctor 100000

# 1 Charlie 35 Paris Engineer 80000

As we can see, **merge()** has combined the rows from **df1** and **df2** where the **Name** column matches. The resulting DataFrame contains columns for **Age**, **City**, **Occupation**, and **Salary**.

Note: Note that in this example, the resulting DataFrame only includes the rows where the Name column was present in both df1 and df2. If there were any rows in one DataFrame that did not have a corresponding row in the other DataFrame, they would have been excluded from the merged DataFrame.

**Using join() method:** It is used to join two or more DataFrames along a specified axis using a common key or index. Its syntax is as follows:

df = pd.join(other, on=None, how='left', lsuffix='', rsuffix='', sort=False)

Here, **other** is the DataFrame to be joined, **on** is the column or index level(s) on which to join the DataFrames, “**how**” specifies the type of join to be performed (e.g. **'left'**, **'right'**, **'inner'**, **'outer'**), **lsuffix** and **rsuffix** are the suffixes to be appended to the overlapping column names in the left and right DataFrame respectively, and **sort** specifies whether to sort the resulting DataFrame by the columns used for the join.

Here's an example of the way this function can be used to join two DataFrames:

import pandas as pd

# create the first DataFrame

df1 = pd.DataFrame({ 'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35],

'City': ['New York', 'London', 'Paris'] })

# create the second DataFrame

df2 = pd.DataFrame({

'Name': ['Alice', 'Charlie', 'Dave'], 'Occupation': ['Doctor', 'Engineer', 'Lawyer'],

'Salary': [100000, 80000, 120000] })

# set the 'Name' column as the index for both DataFrames

df1.set_index('Name', inplace=True)

df2.set_index('Name', inplace=True)

# join the two DataFrames based on the index (i.e., the 'Name' column)

df_joined = df1.join(df2, how='outer')

# print the joined DataFrame

print(df_joined) # Output :

# Age City Occupation Salary

# Name

# Alice 25 New York Doctor 100000.0

# Bob 30 London NaN  NaN

# Charlie 35 Paris Engineer 80000.0

**Using merge_asof()**  **method**: It is used to merge two DataFrames using the closest match between the join keys. Its syntax is as follows:

df = pd.merge_asof(left, right, on=None, left_on=None, right_on=None, left_index=False, right_index=False, direction='backward', tolerance=None)

Here, **left** and **right** are the DataFrames to be merged, **on** is the column(s) to join on, **left_on** and **right_on** are the columns to join on in the left and right DataFrames respectively, **left_index** and **right_index** specify whether to use the index of the left and/or right DataFrame for the join, **direction** specifies whether to search for the closest match forward or backward in time, and **tolerance** specifies the maximum difference allowed between the join keys.

Here's an example of the way this function can be used to merge two DataFrames:

import pandas as pd

# create the first DataFrame

df1 = pd.DataFrame({

'time': pd.to_datetime(['2021-01-01 00:00:00', '2021-01-01 00:02:00',

'2021-01-01 00:03:00', '2021-01-01 00:05:00']),

'value1': [1, 2, 3, 4] })

# create the second DataFrame

df2 = pd.DataFrame({

'time': pd.to_datetime(['2021-01-01 00:00:30', '2021-01-01 00:01:30',

'2021-01-01 00:04:00']),

'value2': ['a', 'b', 'c'] })

# merge the two DataFrames based on the nearest values of the 'time' column

df_merged = pd.merge_asof(df1, df2, on='time')

# print the merged DataFrame

print(df_merged) # Output :

# time value1 value2

# 0 2021-01-01 00:00:00 1 NaN

# 1 2021-01-01 00:02:00 2 b

# 2 2021-01-01 00:03:00 3 b

# 3 2021-01-01 00:05:00 4 c

As we can see, **merge_asof()** has merged the rows from **df1** and **df2** based on the nearest values of the **time** column. The resulting DataFrame contains columns for **time**, **value1**, and **value2**. Note that in this example, the resulting DataFrame includes all the rows from **df1**, even if there was no matching value in **df2**. In such cases, the corresponding cells in the merged DataFrame are filled with the value from the nearest row in **df2**. Also note that the **merge_asof()** function requires the values in the merging column (i.e., **time**) to be sorted.

**Using append() method:** It is used to add new rows to an existing DataFrame. It takes a DataFrame as an argument and appends its rows to the original DataFrame. The two DataFrames must have the same columns. If the columns are different, the function will raise an error.

df = pd.append(other, ignore_index=False, verify_integrity=False, sort=False)

Here, **other** is the DataFrame(s) to be appended, **ignore_index** specifies whether to reset the index of the resulting DataFrame, **verify_integrity** specifies whether to check for duplicate indices in the resulting DataFrame, and **sort** specifies whether to sort the resulting DataFrame by the columns. This makes the difference regarding the function **concat()** which combine DataFrames both vertically and horizontally and can handle DataFrames with different columns and indexes.

Here's an example of the way this function can be used to append a DataFrame to another one:

import pandas as pd

# create the first DataFrame

df1 = pd.DataFrame({

'Name': ['Alice', 'Bob'],

'Age': [25, 30],

'City': ['New York', 'London']

})

# create the second DataFrame

df2 = pd.DataFrame({

'Name': ['Dave', 'Emily'],

'Age': [40, 45],

'City': ['Sydney', 'Toronto']

})

# append the second DataFrame to the first DataFrame

df_appended = df1.append(df2, ignore_index=True)

# print the appended DataFrame

print(df_appended) # Output :

# Name Age City

# 0 Alice 25 New York

# 1 Bob 30 London

# 2 Dave 40 Sydney

# 3 Emily 45 Toronto

As we can see, **append()** has appended the rows from **df2** to the end of **df1**, resulting in a new DataFrame with five rows. Note that the **ignore_index=True** argument is used to reset the index of the appended DataFrame to start from 0, instead of continuing from the last index of **df1**.

It seems that the set of Pandas functions that perform combinations over two or multiple DataFrames have similarities and may at first glance be perceived as functioning in the same way. However, each of them has its own distinctive features, which we will explore in this comparison:

Comparaison 1: append() vs concat() :

Both concat() and append() functions in Pandas are used to combine DataFrames, but they have some key differences:

1.  Source of data:  concat() can combine multiple DataFrames, whereas append() is used to append a single DataFrame to another DataFrame.
2.  Operation: The concat() method concatenates DataFrames either vertically or horizontally, depending on the axis argument passed, whereas the method append() appends one DataFrame vertically to another DataFrame.
3.  Inplace operation: The concat() method returns a new concatenated DataFrame, whereas append() can either return a new DataFrame or append the DataFrame in-place.
4.  Syntax: The syntax for concat() and append() is different. The concat() method takes as inputs a list of DataFrames to concatenate and an axis argument, whereas append() takes as input a single DataFrame to append.
5.  Performance: Depending on the size and structure of the DataFrames, one function may perform better than the other. In general, concat() is faster when concatenating multiple DataFrames, while append() is faster when appending a single DataFrame.

In summary, the concat() method is used to concatenate multiple DataFrames either vertically or horizontally, while the append() method is used to append a single DataFrame to another DataFrame vertically. The choice between the two functions depends on the specific requirements of the data analysis task and the structure of the DataFrames being combined.

Comparaison 2: join() vs Merge()

Both join() and merge() are used to combine DataFrames in Pandas, but they have some key differences in their behavior and syntax:

1.  Joining on indexes vs. columns: The join() method is used to combine DataFrames based on their indexes, while merge() is used to combine DataFrames based on one or more columns.
2.  Default behavior: By default, join() performs a left join using the index of the left DataFrame as the join key, while merge() performs an inner join using all common columns between the DataFrames as the join key.
3.  Syntax: The syntax for specifying the join keys and the type of join to perform is different for join() and merge(). The merge() method offers more flexibility in how to specify the join keys and the type of join, while join() offers a simpler syntax for combining DataFrames based on their indexes or common columns.
4.  Performance: Depending on the size and structure of the DataFrames, one function may perform better than the other. In general, merge() may perform better for large DataFrames with many common columns, while join() may perform better for DataFrames with a simple index-based structure.

In summary, the choice between join() and merge() depends on the specific requirements of the data analysis task and the structure of the DataFrames being combined.

# 7.5 Advanced transformation of DataFrames

The advanced transformation of a DataFrame means doing more complex operations on a collection of data, like information about countries, their population, and how their GDP changes over time. It's like digging deeper into a big pile of information. There are three important parts to this process: summarizing data, looking closely at specific parts, and making changes to get new insights. First, we summarize the data by grouping it together based on categories like continents or income levels. Then, we find important facts like the total number of people or the average GDP for each group. This helps us get a big picture of what's going on.

Next, we zoom in and look closely at smaller sections or specific time periods. We want to see if there are any interesting patterns or changes happening. For example, we might want to know which countries are growing their economy the fastest. Lastly, we make changes to the data to learn even more. We might calculate new things like the GDP per person or the percentage change in GDP from year to year. These changes give us extra insights and help us understand the data in different ways. By doing these advanced transformations, we can learn more about the data we have, discover new things, and make better decisions based on what we find.

## 7.5.1 Grouping and aggregation of DataFrames

Grouping and aggregation of DataFrames in simple terms mean organizing and summarizing data based on specific categories or groups. It's like putting similar things together and then calculating useful information about each group. Grouping and aggregation allow us to gain insights about the data by examining it in smaller, more manageable groups and summarizing key information for each group. It helps us understand patterns, make comparisons, and draw meaningful conclusions from the data. Pandas is a popular Python library for data manipulation and analysis, and it provides many powerful tools for grouping and aggregating data. Here are some ways we can group and aggregate a Pandas DataFrame:

1\. Group by one column and calculate the mean of another column:

Here is the syntax:

df.groupby('column1')['column2'].mean()

Here is an example:

import pandas as pd

# create a sample DataFrame

data = {'Country': ['USA', 'USA', 'Canada', 'Canada', 'Mexico', 'Mexico'],

'GDP': [19390604, 20936628, 1643104, 1730919, 1212724, 1226994],

'Population': [328239523, 331130825, 37742154, 38067911, 128932753, 130222815]}

df = pd.DataFrame(data)

# group the DataFrame by 'Country' and calculate the mean of 'GDP'

grouped = df.groupby('Country')['GDP'].mean()

# print the result

print(grouped) # Output :

# Country

# Canada 1687011.5

# Mexico 1219859.0

# USA 20163616.0

In this example, we create a DataFrame with three columns: Country, GDP, and Population. We then used the groupby() method to group the DataFrame by the Country column and calculate the mean of the GDP column for each group. The resulting object is a Pandas Series that shows the mean GDP for each country.

2\. Group by multiple columns and aggregate over another column

Here is the syntax:

df.groupby(['column1', 'column2'])['column3'].sum()

Here is an example:

import pandas as pd

# create a sample DataFrame

data = {'Country': ['USA', 'USA', 'Canada', 'Canada', 'Mexico', 'Mexico'],

'Year': [2018, 2019, 2018, 2019, 2018, 2019],

'GDP': [19390604, 20936628, 1643104, 1730919, 1212724, 1226994],

'Population': [328239523, 331130825, 37742154, 38067911, 128932753, 130222815]}

df = pd.DataFrame(data)

# group the DataFrame by 'Country' and 'Year', and calculate the sum of 'GDP'

grouped = df.groupby(['Country', 'Year'])['GDP'].sum()

# print the result

print(grouped) # Output :

# Country Year

# Canada 2018 1643104

# 2019 1730919

# Mexico 2018 1212724

# 2019 1226994

# USA 2018 19390604

# 2019 20936628

In this example, we create a DataFrame with four columns: Country, Year, GDP, and Population. We then used the groupby() method to group the DataFrame by the Country and Year columns, and calculate the sum of the GDP.

3\. Group by one column and calculate multiple aggregate functions

Here is the syntax:

df.groupby('column1')[['column2']].agg(['sum', 'mean', 'count'])

Here is an example:

import pandas as pd

# create a sample DataFrame

data = {'Country': ['USA', 'USA', 'Canada', 'Canada', 'Mexico', 'Mexico'],

'Year': [2019, 2020, 2019, 2020, 2019, 2020],

'GDP': [19390604, 20936628, 1643104, 1730919, 1212724, 1226994],

'Population': [328239523, 331130825, 37742154, 38067911, 128932753, 130222815]}

df = pd.DataFrame(data)

# group the DataFrame by 'Country' and calculate multiple aggregate functions

grouped = df.groupby('Country')[['GDP', 'Population']].agg(['sum', 'mean'])

# print the result

print(grouped) # Output :

# GDP Population

# sum mean sum mean

# Country

# Canada 3374023 1687011.5 75810065 37905032.5

# Mexico 2439718 1219859.0 259155568 129577784.0

# USA 40327232 20163616.0 659370348 329685174.0

In this example, we use the groupby() method to group the DataFrame by the 'Country' column and calculate the sum and mean of the 'GDP' and 'Population' columns for each group. The resulting object is a Pandas DataFrame that shows the sum and mean of GDP and Population for each country.

4\. Group by multiple columns and calculate multiple aggregate functions:

Here is the Syntax:

df.groupby(['column1', 'column2'])['column3'].agg(['sum', 'mean', 'count'])

Here is an example:

import pandas as pd

# create a sample DataFrame

data = {'Country': ['USA', 'USA', 'Canada', 'Canada'],

'Year': [2019, 2020, 2019, 2020],

'GDP': [19390604, 20936628, 1643104, 1730919],

'Population': [328239523, 331130825, 37742154, 38067911]}

df = pd.DataFrame(data)

# group the DataFrame by 'Country' and 'Year', and calculate multiple aggregate functions

grouped = df.groupby(['Country', 'Year'])['GDP', 'Population'].agg(['sum', 'mean'])

# print the result

print(grouped) # Output :

# Country Year

# Canada 2019 1643104 1643104.0 37742154 37742154.0

# 2020 1730919 1730919.0 38067911 38067911.0

# USA 2019 19390604 19390604.0 328239523 328239523.0

# 2020 20936628 20936628.0 331130825 331130825.0

In this example, we use the groupby() method to group the DataFrame by both Country and Year columns and calculated the sum and mean of the GDP and Population columns for each group.

5\. Use the pivot_table method to create a cross-tabulation of two columns:

Here is the Syntax:

pd.pivot_table(df, values='column1', index='column2', columns='column3', aggfunc='count')

Here is an example:

import pandas as pd

# create a sample DataFrame

data = {'Region': ['East', 'East', 'West', 'West', 'East', 'West'],

'Month': ['January', 'February', 'January', 'February', 'February', 'January'],

'Sales': [1000, 1500, 2000, 2500, 3000, 3500]}

df = pd.DataFrame(data)

# create a cross-tabulation of 'Region' and 'Month' columns using 'Sales' as the value

pivot = pd.pivot_table(df, values='Sales', index='Region', columns='Month', aggfunc='sum')

# print the result

print(pivot) # Output :

# Month February January

# Region

# East 4500 1000

# West 2500 5500

In this example, we create a DataFrame with three columns: Region, Month, and Sales. We then use the pivot_table() method to create a cross-tabulation of the Region and Month columns, using Sales as the value. The resulting object is a Pandas DataFrame that shows the total sales for each combination of region and month.

## 7.5.2 Windows functions

Imagine we want to study the performance of a particular stock over time. To do so, we use a magnifying glass to focus on specific periods of the stock's price movements. The rolling window in Pandas is like the view through a magnifying glass. It represents a fixed-size window that moves along the timeline of stock prices.

As we slide the magnifying glass along the timeline, we observe a new set of price data within its view. The size of the window is determined by the window parameter in Pandas, which can be a specific number of days or a time duration. The window slides forward with each step and the step size determines the distance the window moves with each step. This allows us to control how much the window moves at each step, which can be useful for different analysis purposes.

### Rolling Function

The rolling window is helpful for calculating various statistics or performing computations on the stock price data within the window. For example, we can calculate the rolling average, rolling standard deviation, or other indicators that provide insights into the stock's performance within specific time intervals. By applying the Pandas rolling window method to the stock price data, we can gain valuable insights about the stock's trends, volatility, or other factors that might influence its value.

The syntax for using the pandas rolling window method is as follows:

rolling(window, min_periods=None, center=False, win_type=None, on=None, axis=0, closed=None, **kwargs)

Here is a brief description of the parameters used:

*   window: The size of the rolling window. It can be an integer or a datetime/timedelta object. If an integer is used, it represents the number of observations in the window. If a datetime/timedelta object is used, it represents the time duration of the window.
*   min_periods: The minimum number of observations required to have a non-null result. If not specified, it defaults to the size of the window. For example, if window=3 and min_periods=None, then the first two rows will have NaN values because there are not enough observations to compute the rolling statistic.
*   center: A boolean value that specifies whether the window should be centered on the current value or not. If True, the window will be centered on the current value, which means that half of the window will be on the left and half on the right of the current value. If False, the window will be to the right of the current value.
*   win_type: The type of window function to use. It can be one of the following strings: 'boxcar', 'triang', 'blackman', 'hamming', 'bartlett', 'parzen', 'bohman', 'blackmanharris', 'nuttall', 'barthann', 'kaiser' or a callable. If a callable is used, it should take an array of data as input and return a weighted average of the data.
*   on: The column name or index level name to apply the rolling window to in a multi-level DataFrame.
*   axis: The axis to apply the rolling window along. By default, it is set to 0 (apply to columns), but it can also be set to 1 (apply to rows).
*   closed: A string that specifies whether the interval endpoints are included in the window. It can be one of the following: 'left', 'right', 'both', 'neither'. By default, it is set to 'right'.
*   kwargs: Additional keyword arguments that can be passed to the window function specified by win_type.

Note : The rolling() method returns a rolling object, which can be used to apply various rolling window functions, such as mean, sum, std, etc.

There are two main ways of applying the rolling() function to a DataFrame :

1\. Rolling window function for computing statistics

import pandas as pd

# create sample DataFrame

data = {'A': [1, 2, 3, 4], 'B': [6, 7, 8, 9]}

df = pd.DataFrame(data)

# compute rolling mean for column A and B with a window of 3

rolling_mean = df.rolling(window=3).mean()

# compute rolling correlation between column A and B with a window of 3

rolling_corr = df['A'].rolling(window=3).corr(df['B'])

# add rolling statistics as columns to the DataFrame

df['rolling_mean_A'] = rolling_mean['A']

df['rolling_mean_B'] = rolling_mean['B']

df['rolling_corr'] = rolling_corr

# print the updated DataFrame

print(df) # Output :

# A B  rolling_mean_A  rolling_mean_B  rolling_corr

# 0 1 6 NaN  NaN  NaN

# 1 2 7 NaN  NaN  NaN

# 2 3 8 2.0 7.0 1.0

# 3 4 9 3.0 8.0 1.0

In this example, we first create a sample DataFrame with two columns A and B. We then compute the rolling mean of both columns with a window of 3 using the rolling() method. Next, we compute the rolling correlation between columns A and B using the rolling() method with corr() function. We add the rolling mean and correlation columns to the original DataFrame using the column assignment operator. Finally, we print the updated DataFrame which includes the rolling mean and correlation columns.

2\. Rolling window by Applying custom function:

import pandas as pd

# create sample DataFrame

data = {'A': [1, 2, 3, 4], 'B': [6, 7, 8, 9]}

df = pd.DataFrame(data)

# define custom function to compute the range of a series

def compute_range(s):

return s.max() - s.min()

# compute rolling range for column A with a window of 3

rolling_range = df['A'].rolling(window=3).apply(compute_range)

# add rolling range as a column to the DataFrame

df['rolling_range'] = rolling_range

# print the updated DataFrame

print(df) # Output :

# A B  rolling_range

# 0 1 6 NaN

# 1 2 7 NaN

# 2 3 8 2.0

# 3 4 9 2.0

In this example, we first create a sample DataFrame with two columns 'A' and 'B'. We then define a custom function called compute_range that takes a Pandas series as input and computes the range of the values in the series. We then apply this custom function to a rolling window of column 'A' with a window size of 3 using the apply() method. We add the rolling range as a new column to the original DataFrame using the column assignment operator. Finally, we print the updated DataFrame which includes the rolling range column.

### Expanding function

This function allows us to perform calculations on an expanding window of data. It computes statistics for all the data up to the current point. For example, to calculate the cumulative sum of a column, we can use the **expanding()** function followed by the aggregation function. The syntax for using the Pandas expanding window method is as follows:

expanding(min_periods=1, center=False, axis=0)

Here is a brief description of the parameters used:

*   min_periods: The minimum number of observations required to have a non-null result. By default, it is set to 1, which means that the function will start computing the statistic as soon as there is at least one non-null observation.
*   center: A boolean value that specifies whether the window should be centered on the current value or not. If True, the window will be centered on the current value, which means that half of the window will be on the left and half on the right of the current value. If False, the window will be to the left of the current value.
*   axis: The axis to apply the expanding window along. By default, it is set to 0 (apply to columns), but it can also be set to 1 (apply to rows).

Note : Note that the expanding() method returns an expanding object, which can be used to apply various expanding window functions, such as mean, sum, std, etc. Here is an example of applying this function on a DataFrame:

1\. Expanding window for computing statistics

import pandas as pd

df = pd.DataFrame({

'date': ['2022-01-01', '2022-01-02', '2022-01-03', '2022-01-04'],

'sales': [100, 150, 200, 175]

})

df['date'] = pd.to_datetime(df['date'])

df.set_index('date', inplace=True)

df['cumulative_sales'] = df['sales'].expanding().sum()

print(df) # Output :

# sales cumulative_sales

# date

# 2022-01-01 100 100.0

# 2022-01-02 150 250.0

# 2022-01-03 200 450.0

# 2022-01-04 175 625.0

As we can see, the cumulative_sales column now contains the cumulative sum of sales up to each day, calculated using an expanding window.

2\. Expanding window by Applying custom function:

import pandas as pd

# Define a function to calculate the cumulative average

def cumulative_average(window):

return window.mean()

# Create a sample DataFrame

df = pd.DataFrame({'price': [10, 15, 20, 25]})

# Apply the function to the expanding window

df['cumulative_average'] = df['price'].expanding().apply(cumulative_average)

# Print the result

print(df) # Output :

# price cumulative_average

# 0 10 10.0

# 1 15 12.5

# 2 20 15.0

# 3 25 17.5

This code demonstrates the use of Expanding function to calculate the cumulative average of a numerical column in a DataFrame. A function called cumulative_average() is defined to calculate the cumulative average. It takes a window as an input, which represents a subset of the data, and returns the mean value of that window. The expanding() method, then, is applied to the price column, which creates an expanding window that grows over time and includes all previous rows. The apply() function is used with cumulative_average as the function to apply to the expanding window. This calculates the cumulative average of the price column for each window. The resulting cumulative averages are stored in a new column called cumulative_average in the DataFrame.

### Window functions with groupby()

The combination between window functions and groupby() allows us to perform calculations on a subset of data within groups. For example, to calculate the rolling average of a column within each group, we can use the groupby() function followed by the rolling() and aggregation functions.

1\. Rolling average: Suppose we have a DataFrame with columns group, date, and value, and we want to calculate the rolling average of value for each group over a window of 3 days. Here's how we can do it:

import pandas as pd

# create the DataFrame

df = pd.DataFrame({

'group': ['A', 'A', 'A', 'B', 'B', 'B'],

'date': pd.date_range('2022-01-01', periods=6, freq='D'),

'value': [1, 2, 3, 4, 5, 6]

})

# group by 'group' and calculate the rolling average over a window of 3 days

df['rolling_avg'] = df.groupby('group')['value'].rolling(window=3).mean().reset_index(0, drop=True)

print(df) # Output :

# group date value  rolling_avg

# 0 A 2022-01-01 1 NaN

# 1 A 2022-01-02 2 NaN

# 2 A 2022-01-03 3 2.0

# 3 B 2022-01-04 4 NaN

# 4 B 2022-01-05 5 NaN

# 5 B 2022-01-06 6 5.0

2\. Expanding sum: Suppose we have a DataFrame with columns group and value, and we want to calculate the expanding sum of value for each group. Here's how we can do it:

import pandas as pd

# create the DataFrame

df = pd.DataFrame({

'group': ['A', 'A', 'A', 'B', 'B', 'B'],

'value': [1, 2, 3, 4, 5, 6]

})

# group by 'group' and calculate the expanding sum

df['expanding_sum'] = df.groupby('group')['value'].expanding().sum().reset_index(0, drop=True)

print(df) # Output :

# group value  expanding_sum

# 0 A 1 1.0

# 1 A 2 3.0

# 2 A 3 6.0

# 3 B 4 4.0

# 4 B 5 9.0

# 5 B 6 15.0

3\. Exponentially weighted moving average: Suppose we have a DataFrame with columns group, date, and value, and we want to calculate the exponentially weighted moving average of value for each group with a decay factor of 0.5\. Here's how we can do it:

import pandas as pd

# create the DataFrame

df = pd.DataFrame({

'group': ['A', 'A', 'A', 'B', 'B', 'B'],

'date': pd.date_range('2022-01-01', periods=6, freq='D'),

'value': [1, 2, 3, 4, 5, 6]

})

# group by 'group' and calculate the exponentially weighted moving average with a decay factor of 0.5

df['ewm'] = df.groupby('group')['value'].apply(lambda x: x.ewm(alpha=0.5).mean()).reset_index(0, drop=True)

print(df) # Output :

# group date value  ewm

# 0 A 2022-01-01 1 1.000000

# 1 A 2022-01-02 2 1.666667

# 2 A 2022-01-03 3 2.428571

# 3 B 2022-01-04 4 4.000000

# 4 B 2022-01-05 5 4.666667

# 5 B 2022-01-06 6 5.428571

## 7.5.3 Using apply() function for transforming DataFrames

The apply() function is a powerful and versatile method in Pandas that is used to apply a function to every row or column of a DataFrame. The apply() function in Pandas allows us to apply a function to each column or row of a DataFrame or to each element of a Series. This is a powerful feature of functional programming, as it allows us to apply a function to multiple elements of a dataset in a single operation. Additionally, the apply() function allows us to pass a user-defined function as an argument, which is another key aspect of functional programming. By using the apply() function in Pandas, we can take advantage of the principles of functional programming to create more efficient and readable code. For example, we can use lambda functions or other functional programming concepts to define our applied function and pass it to the apply() function in a single line of code. The syntax for apply() function is as follows:

DataFrame.apply(func, axis=0, raw=False, result_type=None, args=(), **kwds)

*   func: This is the function to be applied to each column or row of the DataFrame. This function can be a built-in function, a lambda function or a user-defined function.
*   axis: This argument specifies whether the function should be applied along the rows (axis=0) or columns (axis=1) of the DataFrame. The default is axis=0.
*   raw: This is a boolean flag that determines whether the function should be applied to the underlying data (raw=True) or to the array of values (raw=False). The default is raw=False.
*   result_type: This argument specifies the type of the returned object. If result_type=None, then the type is inferred from the return type of the applied function. If result_type='expand', then the result is a DataFrame with columns corresponding to the output of the applied function. If result_type='reduce', then the result is a series or a scalar value. The default is result_type=None.
*   convert_dtype: This is a boolean flag that determines whether the data type of the Series should be converted before the function is applied. The default is convert_dtype=True.
*   args: This is a tuple of additional arguments to be passed to the applied function.
*   **kwds: These are additional keyword arguments to be passed to the applied function.

There are several ways to use the apply() function on a Pandas DataFrame:

**1\.** Apply a function to each element of a column:

import pandas as pd

# create a sample DataFrame

data = {'name': ['Alice', 'Bob', 'Charlie'],

'age': [25, 30, 35]}

df = pd.DataFrame(data)

# define a function to add 10 to a number

def add_ten(x):

return x + 10

# apply the add_ten function to the age column

df['new_age'] = df['age'].apply(add_ten)

print(df) # Output :

# name age  new_age

# 0 Alice 25 35

# 1 Bob 30 40

# 2 Charlie 35 45

**2\.** Apply a function to more than one column:

import pandas as pd

# Create a sample DataFrame

df = pd.DataFrame({'A': [1, 2, 3], 'B': [4, 5, 6], 'C': [7, 8, 9]})

# Define a function to be applied

def my_func(x):

return x * 2

# Apply the function to columns A and B

df[['A', 'B']] = df[['A', 'B']].apply(my_func)

# Display the modified DataFrame

print(df) # Output :

# A B C

# 0 2 8 7

# 1 4 10 8

# 2 6 12 9

3. Apply a function to each row of a DataFrame:  We can apply a function to each row of a DataFrame using the  apply()  function with axis=1. For example:

import pandas as pd

# create a sample DataFrame

data = {'name': ['Alice', 'Bob', 'Charlie'],

'age': [25, 30, 35]}

df = pd.DataFrame(data)

# define a function to concatenate the name and age columns

def concat_name_age(row):

return row['name'] + ' is ' + str(row['age']) + ' years old'

# apply the concat_name_age function to each row

df['details'] = df.apply(concat_name_age, axis=1)

print(df) # Output :

# name age details

# 0 Alice 25 Alice is 25 years old

# 1 Bob 30 Bob is 30 years old

# 2 Charlie 35 Charlie is 35 years old

4\. Apply a function to each element of a DataFrame: We can apply a function to each element of a DataFrame using the applymap() function. For example:

import pandas as pd

# create a DataFrame with strings

df = pd.DataFrame({'A': ['foo', 'bar', 'baz'], 'B': ['qux', 'quux', 'corge']})

# apply a function that converts all strings to uppercase

df_upper = df.applymap(lambda x: x.upper())

# print the original and new DataFrames

print(df_upper) # Output :

# A B

# 0 FOO QUX

# 1 BAR QUUX

# 2 BAZ CORGE

5\. Apply a function to each group in a DataFrame: We can apply a function to each group in a DataFrame using the groupby() function with apply(). For example:

import pandas as pd

# create a sample DataFrame

data = {'name': ['Alice', 'Bob', 'Alice', 'Bob'],

'score': [85, 90, 92, 87]}

df = pd.DataFrame(data)

# define a function to calculate the difference between each score and the group mean

def group_diff(x):

return x - x.mean()

# apply the group_diff function to each group in the DataFrame

df['score_diff'] = df.groupby('name')['score'].apply(group_diff)

print(df) # Output :

# name score  score_diff

# 0 Alice 85 -3.5

# 1 Bob 90 1.5

# 2 Alice 92 3.5

# 3 Bob 87 -1.5

5\. Use apply function as an argument within groupby

Here are some use cases for using the apply() function as an argument for groupby():

*   Aggregation: We can use apply() to perform aggregation operations on each group created by groupby(). For example, we might group a DataFrame by a categorical variable and then calculate the mean or median of each group using the apply() function.

import pandas as pd

# Create a sample DataFrame

data = {'category': ['A', 'B', 'A', 'B', 'A', 'B', 'A', 'A'],

'value': [10, 15, 20, 25, 30, 35, 40, 45]}

df = pd.DataFrame(data)

# Group by category and calculate the mean value of each group

result = df.groupby('category')['value'].apply(lambda x: x.mean())

print(result) # Output :

# category

# A 29.0

# B 25.0

*   Transformation: We can use apply() to perform transformation operations on each group created by groupby(). For example, we might group a DataFrame by a categorical variable and then normalize each group using the apply() function.

import pandas as pd

# Create a sample DataFrame

data = {'category': ['A', 'B', 'A', 'B', 'A', 'A'],

'value': [10, 15, 20, 25, 30, 35]}

df = pd.DataFrame(data)

# Group by category and normalize each group

result = df.groupby('category')['value'].apply(lambda x: (x - x.mean()) / x.std())

print(result) # Output :

# 0 -1.240216

# 1 -0.707107

# 2 -0.338241

# 3 0.707107

# 4 0.563735

# 5 1.014722

*   Filtering: We can use apply() to perform filtering operations on each group created by groupby(). For example, we might group a DataFrame by a categorical variable and then filter out groups with a mean value below a certain threshold using the apply() function.

import pandas as pd

# Create a sample DataFrame

data = {'category': ['A', 'B', 'A', 'B', 'A', 'B', 'A', 'A'],

'value': [10, 15, 20, 25, 30, 35, 40, 45]}

df = pd.DataFrame(data)

# Group by category and filter out groups with mean value less than 25

result = df.groupby('category')['value'].apply(lambda x: x.mean() > 25)

print(result) # Output :

# category

# A True

# B False

# 7.6 Managing indexes for Dataframes

In Pandas, an index is a data structure used to uniquely identify each row or column of a DataFrame or a Series. By default, when we create a DataFrame or Series, it is assigned an integer-based index starting from 0 and increasing by 1 for each row or column.

To create a Pandas DataFrame with an index, we can use the pd.DataFrame() constructor and pass the index parameter with a list of index labels. Here's an example:

import pandas as pd

# Create a DataFrame with an index

data = {'col1': [1, 2, 3], 'col2': [4, 5, 6]}

index = ['row1', 'row2', 'row3']

df = pd.DataFrame(data, index=index)

print(df) # Output :

# col1 col2

# row1 1 4

# row2 2 5

# row3 3 6

In this example, we create a dictionary with data and a list of index labels. We passe both to the pd.DataFrame() constructor and assign the resulting DataFrame to the variable df. Finally, we print the DataFrame to the console to verify that it has the desired index. However, we can also create custom indexes using various methods provided by Pandas. Some of the common methods to create custom indexes are:

1.  Setting an index: We can set a column or a list of columns as the index of a DataFrame using the set_index() method.
2.  Renaming the index: We can rename the existing index or the column used as the index using the rename() method.
3.  Resetting the index: We can reset the index to the default integer-based index using the reset_index() method.

## 7.6.1 The method set_index()

The set_index() method is a Pandas function that is used to set one or more columns of a DataFrame as the index. It returns a new DataFrame with the specified column(s) as the index. The syntax for set_index() is as follows:

DataFrame.set_index(keys, drop=True, append=False, inplace=False, verify_integrity=False)

where keys can be either a column label or a list of column labels that will become the new index. The other parameters are optional where:

*   drop: If True, the specified column(s) will be removed from the DataFrame. The default is True.
*   append: If True, the new index will be appended to the existing index. The default is False.
*   inplace: If True, the DataFrame will be modified in place and no new object will be created. The default is False.
*   verify_integrity: If True, the method will verify that the new index does not contain duplicates. The default is False.

The table below summarizes the different use cases related the using the method set_index() :

| Description | Code Example |
| **Setting a column as the index**: We can use **set_index()** to set a column as the index of a DataFrame. | import pandas as pd# create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'],'Age': [25,30,35],'City': ['New York', 'London', 'Amsterdam']})# set the 'Name' column as the indexdf.set_index('Name', inplace=True)# print the resultprint(df) # Output :# Age City# Name# Alice 25 New York# Bob 30 London# Charlie 35 Amsterdam |
| **Setting multiple columns as the index:** We can use **set_index()** to set multiple columns as the index of a DataFrame. | import pandas as pd# create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'],'Color': ['Red', 'Green', 'Blue'],'Value': [1, 2, 3]})# set the 'Name' and 'Color' columns as the indexdf.set_index(['Name', 'Color'], inplace=True)# print the resultprint(df) # Output :# Value# Name Color# Alice Red 1# Bob Green 2# Charlie Blue 3 |
| **Replacing the index:** We can use **set_index()** to replace the existing index of a DataFrame with a new index. | import pandas as pd# create a DataFrame with a default indexdf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35],'City': ['New York', 'London', 'Paris']})# create a new indexnew_index = ['A', 'B', 'C']# set the new indexdf.set_index(pd.Index(new_index), inplace=True)# print the resultprint(df) # Output :# Name Age City# A Alice 25 New York# B Bob 30 London |
| **Hierarchical indexing:** We can use **set_index()** to create a hierarchical index, also known as a multi-level index, by setting multiple columns as the index. | import pandas as pd# create a DataFramedf = pd.DataFrame({'Year': [2018, 2018, 2019, 2019],'Quarter': [1, 2, 1, 2],'Sales': [100, 200, 150, 250]})# set the 'Year' and 'Quarter' columns as the indexdf.set_index(['Year', 'Quarter'], inplace=True)# print the resultprint(df) # Output :# Sales# Year Quarter# 2018 1 100# 2 200# 2019 1 150# 2 250 |
| **Merging DataFrames:** We can use **set_index()** to create an index that can be used to merge multiple DataFrames based on a common column. | import pandas as pd# create two DataFrames with a common columndf1 = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35],'City': ['New York', 'London', 'Paris']})df2 = pd.DataFrame({'Name': ['Alice', 'Charlie', 'David'],'Salary': [50000, 60000, 70000],'Department': ['HR','IT','Finance']})# set the 'Name' column as the index for both DataFramesdf1.set_index('Name', inplace=True)df2.set_index('Name', inplace=True)# merge the two DataFrames based on the indexmerged_df = pd.merge(df1, df2, left_index=True, right_index=True)# print the resultprint(merged_df) # Output :# Age City Salary Department# Name# Alice 25 New York 50000 HR# Charlie 35 Paris 60000 IT |

## 7.6.2 The method reset_index()

The reset_index() method is a Pandas function that is used to reset the index of a DataFrame to a default sequential index. It returns a new DataFrame with the index reset to the default integer index. The syntax for reset_index() is as follows:

DataFrame.reset_index(level=None, drop=False, inplace=False, col_level=0, col_fill='')

where level specifies the level(s) of the index to reset (if the DataFrame has a MultiIndex), drop determines whether to drop the index columns or not, inplace determines whether to modify the original DataFrame or not, col_level specifies the column level to use as the new column index level (if the columns are a MultiIndex), and col_fill specifies the value to use for missing column labels. The parameters are optional. Here are some examples of how to use reset_index():

| Description | Code Example |
| This example contains two cases. The first one consists of moving index columns to regular columns: Sometimes, we may want to move the index columns of a DataFrame to regular columns. In such cases, we can use **reset_index()** with the drop parameter set to **False**. While the second case consists of removing the index: We can use **reset_index()** to remove the index completely and create a default integer index. | import pandas as pd# create a DataFrame with a non-default indexdf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'], 'Age': [25, 30, 35]},index=['a', 'b', 'c'])# reset the index and transform the defined index to a normal columndf.reset_index(inplace=True, drop=False)print(df) # Output :# index Name Age# 0 a Alice 25# 1 b Bob 30# 2 c Charlie 35# change the index attribute from a column to an indexdf.set_index('index', inplace=True)print(df)# reset the index to create a default integer index and delete the defined indexdf.reset_index(drop=True, inplace=True)print(df) # Output :# Name Age# 0 Alice 25# 1 Bob 30# 2 Charlie 35 |
| This example shows how to reset the index and renaming the columns. | import pandas as pd# create a DataFramedf = pd.DataFrame({'Name': ['Alice', 'Bob', 'Charlie'],'Age': [25, 30, 35]}, index=['a','b','c'])# reset the index and rename the columnsdf = df.reset_index().rename(columns={'index': 'ID'})#print the updated DataFrameprint(df) # Output :# ID Name Age# 0 a Alice 25# 1 b Bob 30# 2 c Charlie 35 |
| This example shows how to group and aggregate data: When we group and aggregate data in Pandas, the resulting DataFrame will typically have a hierarchical index, which can be difficult to work with. We can use **reset_index()** to convert the hierarchical index to a flat index. | import pandas as pd# create a DataFrame with a hierarchical indexdf = pd.DataFrame({'Name': ['Alice', 'Alice', 'Bob', 'Bob'],'Color': ['Red', 'Green', 'Red', 'Blue'], 'Value': [1, 2, 3, 4]})df.set_index(['Name', 'Color'], inplace=True)# group the data and calculate the sum of the valuesgrouped = df.groupby(level=['Name', 'Color']).sum()# Print the resulted grouped DataFrameprint(grouped) # Output :# Value# Name Color# Alice Green 2# Red 1# Bob Blue 4# Red 3# reset the index to create a flat indexgrouped.reset_index(inplace=True)print(grouped) # Output :# Name Color Value# 0 Alice Green 2# 1 Alice Red 1# 2 Bob Blue 4# 3 Bob Red 3 |
| This example shows how to reset the index and converting an index level to a column. | import pandas as pd# create a multi-level index DataFramedf = pd.DataFrame({'Year': [2018, 2018, 2019, 2019],'Quarter': [1, 2, 1, 2],'Sales': [100, 200, 150, 250]})# reset a multi-level index based on two columnsdf.set_index(['Year', 'Quarter'], inplace=True)print(df) # Output :# Sales# Year Quarter# 2018 1 100# 2 200# 2019 1 150# 2 250# reset the index and convert the 'Quarter' index level to a columndf = df.reset_index(level='Quarter')print(df) # Output :# Quarter Sales# Year# 2018 1 100# 2018 2 200# 2019 1 150# 2019 2 250 |

# 7.7 Multi-indexed DataFrame

A multi-indexed DataFrame is a type of DataFrame in which there is more than one index. It is also referred to as a hierarchical DataFrame or a panel data structure. This data structure allows for data to be organized in a more complex manner than a simple 2-dimensional table. In a multi-indexed DataFrame, the rows and columns are both indexed by multiple keys, forming a multi-level hierarchy (see figure 11). This allows for more complex and flexible data analysis and manipulation.

To understand this concept, let’s consider a DataFrame that stores information about books, including their titles, authors, genres, and publication years. With a multi-indexed DataFrame, we can create separate levels of indexing based on different criteria. For example, the first level of indexing can be the genre, and the second level can be the author. This means we can easily access books by specifying both the genre and the author.

A multi-indexed DataFrame provides a powerful way to organize and access data using multiple levels of indexing. It improves data organization, enables efficient querying, and simplifies data analysis, ultimately aiding programmers and data analysts in exploring and extracting insights from complex datasets.

![A diagram of a number of numbers and a number of text Description automatically generated with medium confidence](images/image-7.png)

Figure 11: Structure of multi-indexed DataFrame

## 7.7.1 Ways to create multi-indexed DataFrame

| Description | Code Example |
| **Using the pd.MultiIndex.from_arrays() method:** We can create a multi-index object and then use it to create a DataFrame. | import pandas as pddata = {'sales': [100, 200, 150, 250, 120, 300],'profit': [20, 40, 30, 50, 24, 60]}index = pd.MultiIndex.from_arrays([['Product A', 'Product A', 'Product B', 'Product B', 'Product C', 'Product C'],['East', 'West', 'East', 'West', 'East', 'West']])df = pd.DataFrame(data, index=index)print(df) # Output :# sales profit# Product A East 100 20# West 200 40# Product B East 150 30# West 250 50# Product C East 120 24# West 300 60 |
| **Using the pd.MultiIndex.from_tuples() method:** We can create a multi-index object from a list of tuples and then use it to create a DataFrame. | import pandas as pddata = {'sales': [100, 200, 150, 250, 120, 300],'profit': [20, 40, 30, 50, 24, 60]}index = pd.MultiIndex.from_tuples([('Product A', 'East'), ('Product A', 'West'),('Product B', 'East'), ('Product B', 'West'),('Product C', 'East'), ('Product C', 'West') ])df = pd.DataFrame(data, index=index) |
| **Using the pd.MultiIndex.from_product() method:** We can create a multi-index object from the Cartesian product of multiple lists and then use it to create a DataFrame. | import pandas as pddata = {'sales': [100, 200, 150, 250, 120, 300],'profit': [20, 40, 30, 50, 24, 60]}levels = [['Product A', 'Product B', 'Product C'], ['East', 'West']]index = pd.MultiIndex.from_product(levels, names=['Product', 'Region'])df = pd.DataFrame(data, index=index) |
| **Using the pd.MultiIndex.from_frame() method:** With this method, we can create a multi-indexed DataFrame. | import pandas as pd# Create a DataFrame with columns as level names and rows as level valuesdata = {'Product': ['A', 'A', 'B', 'B', 'C', 'C'],'Region': ['East', 'West', 'East', 'West', 'East', 'West']}df_index = pd.DataFrame(data)# Set the index of the DataFrame to be the columns in df_indexdf = pd.DataFrame({'Sales': [100, 200, 150, 250, 120, 300],'Profit': [20, 40, 30, 50, 24, 60]},index=pd.MultiIndex.from_frame(df_index)) |

## 7.7.2 Access to multi-indexed DataFrame :

We can access data at a specific level of the hierarchy using the **loc[]** accessor, like this:

import pandas as pd

# create a multi-indexed DataFrame

data = {'Product': ['A', 'A', 'B', 'B', 'C', 'C'],

'Store': ['X', 'Y', 'X', 'Y', 'X', 'Y'],

'Region': ['East', 'West', 'East', 'West', 'East', 'West'],

'Sales': [100, 200, 150, 250, 175, 225]}

df = pd.DataFrame(data)

df = df.set_index(['Product', 'Store', 'Region'])

# access data at the Product level

print(df.loc['A']) # Output :

# Sales

# Store Region

# X East 100

# Y West 200

# access data at the Product and Store levels

print(df.loc[('A', 'X')]) # Output :

# Sales

# Region

# East 100

# access data at the Region level

print(df.loc[:, :, 'East']) # Output :

# Sales

# Product Store Region

# A X East 100

# B X East 150

# C X East 175

Accessing multi-indexed DataFrame can be different from accessing a normal DataFrame. As an example, we can show the differences between the two DataFrames by accessing the values of the **Sales** column using the **loc[]** accessor:

import pandas as pd

data = {'Year': [2018, 2018, 2019, 2019], 'Quarter': ['Q1', 'Q2', 'Q1', 'Q2'],

'Sales': [100, 200, 150, 300]}

df = pd.DataFrame(data)

print(df) # Output :

# Year Quarter Sales

# 0 2018 Q1 100

# 1 2018 Q2 200

# 2 2019 Q1 150

# 3 2019 Q2 300

# Set the index of the DataFrame to 'Year' and 'Quarter'

df_multi = df.set_index(['Year', 'Quarter'])

# Print the result

print(df_multi) # Output :

# Sales

# Year Quarter

# 2018 Q1 100

# Q2 200

# 2019 Q1 150

# Q2 300

# Access the 'Sales' column of the normal DataFrame for the year 2019, quarter Q2

sales_normal = df.loc[(df['Year'] == 2019) & (df['Quarter'] == 'Q2'), 'Sales'].values[0]

# Access the 'Sales' column of the multi-indexed DataFrame for the year 2019, quarter Q2

sales_multi = df_multi.loc[(2019, 'Q2'), 'Sales'].values[0]

# Print the results

print('Normal DataFrame: ', sales_normal) # Output : # Normal DataFrame: 300

print('Multi-Indexed DataFrame: ', sales_multi) # Output : # Multi-Indexed DataFrame: 300

Note: Accessing data from a multi-indexed DataFrame is slightly different from accessing data from a normal DataFrame. With a multi-indexed DataFrame, we need to pass a tuple of index values to the loc[] accessor, whereas, with a normal DataFrame, we can simply use a boolean condition to filter the rows.

## 7.7.3 Analysis and manipulation scenarios over multi-indexed DataFrame

Multi-indexed DataFrames can be useful for a wide range of analysis and manipulation scenarios where data is organized hierarchically, and it is necessary to group or aggregate the data by multiple levels of the hierarchy. Here are some main scenarios where multi-indexed DataFrames can be particularly useful:

**1\. Grouping and aggregating data:** Multi-indexed DataFrames are ideal for grouping and aggregating data by multiple levels of a hierarchy. This is useful in situations where it is necessary to perform operations on subsets of data that are grouped by different levels of the hierarchy. For example, let's say we have data on the population of different cities in different states in the United States. We can create a multi-indexed DataFrame with the state and city as the index levels:

import pandas as pd

data = {'State': ['California', 'California', 'California', 'New York', 'New York', 'Texas', 'Texas'],

'City': ['Los Angeles', 'San Francisco', 'San Diego', 'New York City', 'Buffalo', 'Houston', 'Dallas'],

'Population': [3977683, 883305, 1419516, 8336817, 258071, 2320268, 1343573]}

df = pd.DataFrame(data)

df.set_index(['State', 'City'], inplace=True)

# group and aggregate the data by state : get the total population by state

total_population_by_state = df.groupby('State')['Population'].sum()

print(total_population_by_state) # Output :

# State

# California 6280504

# New York 8594888

# Texas 3663841

# use the multi-index to filter the data : get the population of Los Angeles

population_of_los_angeles = df.loc[('California', 'Los Angeles')]['Population']

print(population_of_los_angeles) # Output : 3977683

First, a dictionary of data is created which includes the states, cities, and population. Then a DataFrame is created using this dictionary. Next, the index of the DataFrame is set to the State and City columns to create a multi-index DataFrame. After that, the groupby method is used to group the data by State and Population columns. Then, the sum() method is used to calculate the total population of each state. Finally, the loc[] method is used to filter the data based on the state and city. Specifically, it retrieves the population of Los Angeles, which is located in California, by specifying the index values ('California', 'Los  Angeles') and the column Population.

**2\. Time series analysis:** Multi-indexed DataFrames are also useful for time series analysis, where data is organized by multiple levels such as date, time, and location. In this case, the multi-index can be used to quickly filter and aggregate data by specific time intervals or locations.

import pandas as pd

# create the DataFrame

data = {

'Year': [2018, 2018, 2018, 2019, 2019, 2019],

'Month': [1, 2, 3, 1, 2, 3],

'Product': ['A', 'B', 'C', 'A', 'B', 'C'],

'Sales': [1000, 1500, 2000, 1200, 1700, 2200]

}

df = pd.DataFrame(data)

# set the multi-index

df.set_index(['Year', 'Month', 'Product'], inplace=True)

# calculate the average monthly sales for each product

df_avg = df.groupby('Product')['Sales'].mean()

print(df_avg) # Output :

# Product

# A 1100.0

# B 1600.0

# C 2100.0

# calculate the rolling average of sales for each product over a 2-month period

df_roll = df.groupby('Product')['Sales'].rolling(window=2).mean()

print(df_roll) # Output :

# Product Year Month Product

# A 2018 1 A NaN

# 2019 1 A 1100.0

# B 2018 2 B NaN

# 2019 2 B 1600.0

# C 2018 3 C NaN

# 2019 3 C 2100.0

First, a DataFrame is created with columns for year, month, product, and sales. The set_index() method is then used to set a multi-index on the DataFrame with the columns Year, Month, and Product. Next, the groupby() method is used to group the data by product. The mean() method is then called on the Sales column to calculate the average monthly sales for each product. Lastly, the rolling() method is used to calculate the rolling average of sales for each product over a 2-month period. This is done by specifying a window size of 2 in the rolling() method. The resulting DataFrame contains the rolling average for each product at each time period.

**3\. Cross-sectional data analysis:** Multi-indexed DataFrames can also be useful for cross-sectional data analysis, where data is organized by multiple categories such as age, gender, and income level. In this case, the multi-index can be used to quickly filter and aggregate data by specific combinations of categories.

import pandas as pd

# create the DataFrame

data = {

'Year': [2018, 2018, 2018, 2019, 2019, 2019],'Month': [1, 2, 3, 1, 2, 3],

'Product': ['A', 'B', 'C', 'A', 'B', 'C'],

'Region': ['North', 'South', 'East', 'North', 'South', 'East'],

'Sales': [1000, 1500, 2000, 1200, 1700, 2200]

}

df = pd.DataFrame(data)

# set the multi-index

df.set_index(['Product', 'Region'], inplace=True)

# calculate the total sales for each product in each region

df_total = df.groupby(['Product', 'Region'])['Sales'].sum()

print(df_total) # Output :

# Product Region

# A North 2200

# B South 3200

# C East 4200

# reshape the data for visualization

df_unstacked = df_total.unstack(level='Region')

print(df_unstacked) # Output :

# Region East North South

# Product

# A NaN 2200.0  NaN

# B NaN  NaN 3200.0

# C 4200.0 NaN NaN

The code first creates a Pandas DataFrame object called df from dictionary data. The DataFrame has columns Year, Month, Product, Region, and Sales. Then the code sets the multi-index of the DataFrame using columns Product and Region. In the next step, the code groups the DataFrame by Product and Region columns and computes the sum of sales in each group. The result is another Pandas DataFrame object called df_total. Finally, we reshape the df_total DataFrame into a more convenient format for visualization by unstacking the Region column to produce a new DataFrame where each column represents a region and each row represents a product with the total sales for each region.

**4\. Merging and joining data:** Multi-indexed DataFrames can be useful when merging or joining data from multiple sources, especially when the data has different levels of granularity or organization. The multi-index can be used to align the data at the appropriate levels of the hierarchy and combine the data into a single DataFrame.

import pandas as pd

# create the sales dataset

data_sales = {

'Region': ['East', 'East', 'West', 'West'],

'Product': ['A', 'B', 'A', 'B'],

'Sales': [100, 200, 150, 250]

}

df_sales = pd.DataFrame(data_sales)

# create the inventory dataset

data_inventory = {

'Region': ['East', 'East', 'West', 'West'],

'Product': ['A', 'B', 'A', 'B'],

'Inventory': [50, 75, 100, 125]

}

df_inventory = pd.DataFrame(data_inventory)

# set the multi-index for each DataFrame

df_sales.set_index(['Region', 'Product'], inplace=True)

df_inventory.set_index(['Region', 'Product'], inplace=True)

# merge the two datasets based on the 'Region' and 'Product' columns

df_merged = pd.merge(df_sales, df_inventory, left_index=True, right_index=True)

print(df_merged) # Output :

# Sales Inventory

# Region Product

# East A 100 50

# B 200 75

# West A 150 100

# B 250 125

The code sets a multi-index for each DataFrame using the set_index() method, with the Region and Product columns as the levels of the index. This makes it easier to merge the two datasets based on these columns later on. Then, the code uses the merge() method to merge the two datasets based on the common Region and Product columns. The resulting df_merged DataFrame contains columns for Sales and Inventory, with the Region and Product columns as the levels of the index.

**5\. Reshaping and pivoting data:** Multi-indexed DataFrames can be useful for reshaping and pivoting data to display it in a more meaningful or informative way. The multi-index can be used to reshape the data into different formats, such as wide or long formats, or to pivot the data to display it in a cross-tabulated format.

import pandas as pd

# create a multi-indexed DataFrame

index = pd.MultiIndex.from_product([['Product A', 'Product B'], ['Region 1', 'Region 2']], names=['Product', 'Region'])

df = pd.DataFrame({'Sales': [100, 150, 200, 250]}, index=index)

# reshape the DataFrame to show sales by region and product

reshaped_df = df.unstack(level=0)

# print the result

print(reshaped_df) # Output :

# Sales

# Product Product A Product B

# Region

# Region 1 100 200

# Region 2 150 250

In this example, we create a multi-indexed DataFrame with two levels, Product and Region, and a single column Sales. We then reshape the DataFrame to create a new DataFrame that shows sales by region and product. The unstack() method is used to move the Product level of the index from rows to columns. The resulting DataFrame has ‘Region 1’ and ‘Region 2’ as the index, ‘Product A’ and ‘Product B’ as columns, and Sales as the values.

Overall, multi-indexed DataFrames are a powerful tool for organizing, analyzing, and manipulating hierarchical data. They enable efficient and flexible grouping, filtering, and aggregation of data by multiple levels of the hierarchy, making it easier to gain insights and draw meaningful conclusions from complex datasets.

# 7.8 Summary

In conclusion, our exploration of manipulating and querying DataFrames in Pandas has equipped us with a versatile toolkit for efficient data handling. We begin by learning how to initialize a DataFrame and gain insights into iterating over its elements. Filtering and selecting data based on specific conditions allow us to extract meaningful subsets of information while sorting provided a means to organize the data in a desired order.

We then turn our attention to reshaping DataFrames, understanding the transformation between wide and long formats and the benefits they offer for different analytical needs. The combination of DataFrames allowed us to merge and join data from various sources, enabling comprehensive analysis.

Delving deeper, we embarked on advanced transformations that involved grouping and aggregation of data, utilizing window functions to analyze specific subsets within the dataset. Additionally, the apply() function empowered us to apply custom transformations, tailoring the DataFrame to our specific requirements.

We explored the significance of managing indexes, understanding how the set_index() and reset_index() methods shape the DataFrame's structure and provide flexibility in organizing and accessing data. Lastly, the concept of multi-indexed DataFrames introduced a hierarchical structure, facilitating efficient organization and retrieval of information.

Throughout this chapter, we encounter diverse scenarios and examples that illustrate the practical application of these techniques in real-world data analysis and manipulation tasks.

Overall, this exploration of Pandas DataFrame manipulation and querying has equipped us with a solid foundation to handle and extract valuable insights from our data efficiently. By leveraging the diverse functionalities and techniques discussed, data analysts and programmers can effectively navigate and manipulate DataFrames to derive meaningful information and make informed decisions.

CHAPTER 8

Mastering Tree Structures: Navigating Data Relationships and Insights

CONTENTS

[8.1 Introduction           185](#index_split_021.html_id_Toc141992280)

[8.2 Creating and rendering a tree data structure           186](#index_split_021.html_id_Toc141992281)

[8.3 Tree Traversing           186](#index_split_021.html_id_Toc141992282)

[8.4 Main Characteristics of Tree           188](#index_split_021.html_id_Toc141992283)

[8.5 Accessing and searching nodes           190](#index_split_021.html_id_Toc141992284)

[8.6 Tree modification Operations           192](#index_split_021.html_id_Toc141992285)

[8.7 Binary search tree (BST)           193](#index_split_021.html_id_Toc141992286)

[8.7.1 Create and search within the binary search tree           193](#index_split_021.html_id_Toc141992287)

[8.7.2 Binary search tree balancing issue           195](#index_split_021.html_id_Toc141992288)

[8.8 Advanced example of using tree for data analysis           197](#index_split_021.html_id_Toc141992289)

# 8.1 Introduction

A tree data structure is a hierarchical data structure that consists of nodes connected by edges or branches. It is called a tree because it resembles a tree in the natural world, with the nodes representing the branches and the edges representing the leaves. A tree data structure has a root node at the top, and each node can have zero or more child nodes connected to it. Nodes with no child nodes are called leaf nodes. In a tree data structure, every node has only one parent node, except for the root node, which has no parent. A node that has the same parent as another node is called a sibling node. The depth of a node is the number of edges from the root node to that node. The height of a tree is the maximum depth of any node in the tree. The tree data structure is widely used in computer science and programming because of its ability to represent hierarchical relationships between data. It is used in a variety of applications such as file systems, databases, XML parsing, and web page navigation. The advantages of using a tree data structure compared to other data structures include:

*   **Efficient searching**: A tree data structure allows for efficient data searching and retrieval. Because the tree is structured hierarchically, it is easy to search for data by traversing the tree in a specific order.
*   **Ordered data**: The nodes in a tree are arranged in a specific order, making it easy to find the minimum or maximum value in the tree.
*   **Fast insertion and deletion:** Adding or removing nodes from a tree is fast and efficient. This is because the tree structure makes it easy to find the location where the new node should be inserted or the old node should be deleted.
*   **Space efficiency:** A tree data structure uses memory efficiently because it only stores the necessary data. This makes it an ideal data structure for large datasets.

Overall, understanding and utilizing tree data structures enhance a programmer's problem-solving abilities and enable efficient and elegant solutions to a wide range of computational challenges.

Python is considered a suitable programming language for handling tree data structures because of its support for dynamic memory allocation and its built-in data structures such as lists and dictionaries. While Python's standard library does not include a built-in tree data structure, there are several libraries available that can help us work with and manipulate tree data structures:

*   anytree: This library allows us to easily construct and manipulate trees. It supports simple tree creation, traversal, search, and even rendering the tree. It does not include tree balancing or searching algorithms, so it is most useful for simpler tree-related tasks.
*   treelib: It provides functionalities to create tree structures and manipulate the hierarchical data. The library allows us to create a tree, add nodes, and then freely move around the tree, and it supports exporting data in multiple formats.
*   ete3 (Environment for Tree Exploration): This library is more specialized and is often used in bioinformatics. It provides functionalities for creating, manipulating, and analyzing hierarchical trees.
*   bintrees: This library provides implementations of AVL, Red-Black and Binary Search trees. It's a good option if we need these specific types of self-balancing binary trees.
*   sortedcontainers: It is a Python library that provides sorted lists, sorted dictionaries, and sorted sets, which can be useful alternatives to binary trees in many cases. It's fast, pure-Python, and uses less memory than other implementations.

For our scenario, we will utilize the anytree library to create and manipulate the tree data structure. This choice is due to its comprehensive features and functionality tailored specifically for working with tree data structures. The library provides a user-friendly interface for creating, manipulating, and traversing trees, making it suitable for our needs. It offers support for various tree algorithms and operations, allowing us to efficiently perform tasks such as tree construction, node insertion, deletion, and traversal. Additionally,  anytree library provides convenient methods for visualizing and rendering trees, aiding in analyzing and understanding complex hierarchical structures.

# 8.2 Creating and rendering a tree data structure

Creating a tree data structure involves defining the nodes and their relationships while rendering the tree involves visually representing the structure for better understanding and analysis. Here is an example of code that illustrate that:

from anytree import Node, RenderTree

# Create the root node

root = Node("root")

list_trav=[]

# Create nodes with root as parent

child1 = Node("child1", parent=root)

child2 = Node("child2", parent=root)

# Create nodes with child1 as parent

grandchild1 = Node("gchild1", parent=child1)

grandchild2 = Node("gchild2", parent=child1)

# Create node with child2 as parent

grandchild3 = Node("gchild3", parent=child2)

# Display the tree

print("Tree:")

for pre, fill, node in RenderTree(root):

print("%s%s" % (pre, node.name))

![A diagram of a child Description automatically generated](images/image-8.png)

Figure 12: Example of a visualized tree

In this code, first, we're importing two things from the anytree module. Node is a class that represents a node in the tree. RenderTree is a function that helps us print the tree in a human-readable format. Then, we create the root node of the tree. We pass in a string root as an argument, which is the name of the node. Then, additional nodes are created as children of the root or other nodes. Each node is given a unique name such as child1, child2, gchild1, and so on. Finally, we're printing the tree. The RenderTree(root) returns a generator that iterates over the tree in pre-order, which means it starts at the root and visits each node before its children.

For each node, it gives us three things:

*   pre: A string that represents the indentation or prefix to use when printing this node. It includes characters like └──, and │ to show the structure of the tree.
*   fill: A string that we can use if we want to print a line that spans the entire width of the tree. In this case, we don't use it.
*   node: This is the actual node object that is currently being processed in the tree traversal. It contains information about the node's name and other attributes.

Inside the loop, the code prints the pre (indentation) and node.name (the name of the current node) for each node in the tree. This printing is done to display the tree in a hierarchical manner, where the indentation reflects the node's position in the tree.

# 8.3 Tree Traversing

Tree traversal is a process of visiting (checking or updating) each node in a tree data structure, exactly once. Traversing a tree is important for various tasks, such as searching for a value, printing the tree structure, or performing operations on each node. There are two primary methods for tree traversal:

*   **Depth-First Traversal:** It is like exploring a maze with a strategy of always following a path as far as it goes before backtracking to explore other paths. In this method, we visit a node and then move deeper into the tree before visiting its siblings. Here's a breakdown of the three types of depth-first traversals:

*   **Pre-order:** In pre-order traversal, we visit a node first, then its left subtree, and finally its right subtree (if applicable). We can think of it as walking along the leftmost wall of the maze, marking each junction before moving on to explore its connected paths. We always prioritize exploring the left paths first, followed by the right paths. Once we reach a dead-end, we retrace our steps to the nearest unexplored path and repeat the process.
*   **In-order:** In-order traversal applies only to binary trees, where each node has at most two children. In this method, we visit the left subtree first, then the node itself, and finally the right subtree. Imagine walking through the maze and, at each junction, first exploring the left path, then marking the junction, and finally exploring the right path. The in-order traversal is particularly useful for binary search trees, as it visits the nodes in sorted order.
*   **Post-order:** In post-order traversal, we visit the left subtree first, then the right subtree, and finally the node itself. Using the maze analogy, we walk along the leftmost wall, exploring the left and right paths before marking the junction. When we reach a dead-end, we backtrack, marking junctions only after we have explored all connected paths. Post-order traversal is useful when we need to process a node's children before the node itself, such as when deleting nodes or evaluating expression trees.

*   **Breadth-First Traversal (Level-Order Traversal):** It is like exploring a tree by visiting all the nodes on the same level before moving down to the next level. Imagine we are in a building with multiple floors connected by staircases. Each floor represents a level in the tree, and each room on a floor represents a node. We start on the top floor and visit each room before moving down to the next floor. Once we have visited all the rooms on a floor, we proceed to the next floor and repeat the process until we have visited all the rooms in the building. This represents the concept of a breadth-first or level-order traversal.

**Note** : In both traversal methods, we systematically visit every node in the tree, but the order in which we visit them is different. The choice of traversal method depends on the problem we are solving and the specific requirements of our application.

Let's create a tree using the **anytree** library and traverse it using these traversal methods:

from anytree import Node, RenderTree, PreOrderIter, PostOrderIter, LevelOrderIter

# Create the root node

root = Node("root")

list_trav=[]

# Create nodes with root as parent

child1 = Node("child1", parent=root)

child2 = Node("child2", parent=root)

# Create nodes with child1 as parent

grandchild1 = Node("gchild1", parent=child1)

grandchild2 = Node("gchild2", parent=child1)

# Create node with child2 as parent

grandchild3 = Node("gchild3", parent=child2)

# Display the tree

print("Tree:")

for pre, fill, node in RenderTree(root):

print("%s%s" % (pre, node.name))

# Pre-order Traversal

preorder = [node.name for node in PreOrderIter(root)]

print("\nPre-order Traversal:", preorder) # Output :

# Pre-order Traversal: ['root', 'child1', 'gchild1', 'gchild2', 'child2', 'gchild3']

# Post-order Traversal

postorder = [node.name for node in PostOrderIter(root)]

print("\nPost-order Traversal:", postorder) # Output :

# Post-order Traversal: ['gchild1', 'gchild2', 'child1', 'gchild3', 'child2', 'root']

# Level-order Traversal (Breadth-First)

levelorder = [node.name for node in LevelOrderIter(root)]

print("\nLevel-order Traversal:", levelorder) # Output :

# Level-order Traversal: ['root', 'child1', 'child2', 'gchild1', 'gchild2', 'gchild3']

In this code, we first import the necessary classes and functions from the **anytree** module. **Node** is used to create nodes in the tree. **RenderTree** is used to print the tree structure. **PreOrderIter**, **PostOrderIter**, and **LevelOrderIter** are iterator classes used for different types of tree traversal. After creating a tree structure and rendering it, we traverse it in different ways. For each way, we use the traversal method that returns an iterator that yields the nodes of the tree in a specific order:

*   PreOrderIter(root) returns an iterator that yields the nodes in pre-order, which are root, left, and right. This means it first visits a node, then its left child, then its right child (if any), and so on. In other words, it first visits a node, then recursively visits its descendants (children), in the order they are defined.
*   PostOrderIter(root) returns an iterator that yields the nodes in post-order, which are left, right, and root. This means it first visits a node's left child, then its right child (if any), and then the node itself. In other words, it first recursively visits a node's descendants, and then the node itself.
*   LevelOrderIter(root) returns an iterator that yields the nodes in level-order, also known as a breadth-first traversal. This means it visits all nodes at the current level before moving to the next level, starting from the root.

The general syntax for traversal method is as follow:

PreOrderIter(node, filter=None, stop=None, maxlevel=None)

PostOrderIter(node, filter=None, stop=None, maxlevel=None)

LevelOrderIter(node, filter=None, stop=None, maxlevel=None)

Where:

*   node: Consists of the root node of the tree we want to traverse.
*   filter: (Optional) consists of a function that takes a node as an argument and returns a boolean value. Only nodes for which this function returns True are included in the traversal.
*   stop: (Optional) consists of a function that takes a node as an argument and returns a boolean value. Traversal stops when this function returns True.
*   maxlevel: (Optional) consists of an integer that specifies the maximum level of the tree to traverse. Level 1 means only the root node will be included in the traversal.

Finally, in each traversal, list comprehension is used to create a list of node names in the traversal order. The resulting lists are then printed to the console.

# 8.4 Main Characteristics of Tree

The characteristics of a tree refer to the defining properties and features that are inherent to tree data structures. These characteristics provide a comprehensive understanding of the structure, relationships, and behavior of trees. They help us describe and analyze trees, and they play a crucial role in the efficient use and implementation of tree-based algorithms and operations. The characteristics of a tree include:

*   **Root Node:** The root node is the topmost node in a tree. It serves as the starting point for traversing the tree and does not have a parent node.
*   **Parent and Child Nodes:** In a tree, every node except the root node has a parent node. Nodes directly connected below a parent node are called its child nodes. This parent-child relationship forms the hierarchical structure of the tree.
*   **Siblings:** Nodes that share the same parent are called siblings. They are at the same level in the tree and have the same parent node.
*   **Leaf Nodes:** Leaf nodes, also known as terminal nodes, are nodes without any child nodes. They are located at the lowest level of the tree and do not have any descendants.
*   **Depth:** The depth of a node is the length of the path from the root to that node. The root node itself has a depth of 0, and each level deeper adds 1 to the depth. It represents the distance between a node and the root node.
*   **Height:** The height of a tree is the length of the longest path from the root to any leaf node. It represents the maximum depth among all the nodes in the tree. The height indicates the "tallness" or "depth" of the tree.
*   **Degree:** The degree of a node is the number of child nodes it has. A node with no children is called a leaf node and has a degree of 0\. A node with multiple children has a higher degree.
*   **Ancestor**  **and Descendant:** An ancestor of a node is any node that lies on the path from the root to that node. In other words, an ancestor is a node that comes before a given node when following the edges toward the root. Conversely, a descendant of a node is any node that can be reached by following edges from that node. Ancestors and descendants form the lineage of nodes in a tree.
*   **Subtree**: A subtree is a portion of a tree that consists of a node and all its descendants. It forms a smaller tree within the larger tree, retaining the hierarchical structure of the original tree. Each node within the subtree can be considered as the root of its own subtree.
*   **Forest**: A forest is a collection of disjoint trees, meaning it is a set of multiple trees that are not connected to each other. Each tree within the forest maintains its own root node and hierarchy.

Here's a Python code that creates a tree using the **anytree** library and showcases the characteristics we have just mentioned:

from anytree import Node, RenderTree

# Create the tree nodes

root = Node("Root")

node1 = Node("Node 1", parent=root)

node2 = Node("Node 2", parent=root)

node3 = Node("Node 3", parent=node1)

node4 = Node("Node 4", parent=node1)

node5 = Node("Node 5", parent=node2)

node6 = Node("Node 6", parent=node2)

# Print the tree structure

for pre, fill, node in RenderTree(root):

print(f"{pre}{node.name}")

# Root Node

print(f"Root Node: {root.name}") # Output : Root Node: Root

# Parent and Child Nodes

print(f"Children of Root Node: {[child.name for child in root.children]}") # Output :

# Children of Root Node: ['Node 1', 'Node 2']

print(f"Parent of Node 3: {node3.parent.name}") # Output : Parent of Node 3: Node 1

# Siblings

print(f"Siblings of Node 3: {[sibling.name for sibling in node3.siblings]}") # Output :

# Siblings of Node 3: ['Node 4']

# Leaf Nodes

print(f"Leaf Nodes: {[leaf.name for leaf in root.leaves]}") # Output :

# Leaf Nodes: ['Node 3', 'Node 4', 'Node 5', 'Node 6']

# Depth

print(f"Depth of Node 4: {node4.depth}") # Output : Depth of Node 4: 2

# Height

print(f"Height of the Tree: {root.height}") # Output : Height of the Tree: 2

# Degree

print(f"Degree of Node 1 is : {len(node1.children)}") # Output : Degree of Node 1 is : 2

# Ancestors and Descendants

print(f"Ancestors of Node 4: {[ancestor.name for ancestor in node4.ancestors]}") # Output :

# Ancestors of Node 4: ['Root', 'Node 1']

print(f"Descendants of Root Node: {[descendant.name for descendant in root.descendants]}") # Output :

# Descendants of Root Node: ['Node 1', 'Node 3', 'Node 4', 'Node 2', 'Node 5', 'Node 6']

# Subtree

print(f"Subtree rooted at Node 2:")

for pre, fill, node in RenderTree(node2):

print(f"{pre}{node.name}") # Output :

# Node 2

# ----Node 5

# ----Node 6

# Forest

forest_root = Node("Forest Root")

forest_node1 = Node("Forest Node 1", parent=forest_root)

forest_node2 = Node("Forest Node 2", parent=forest_root)

# Print the forest structure

for pre, fill, node in RenderTree(forest_root):

print(f"{pre}{node.name}") # Output :

# Forest Root

# ----Forest Node 1

# ----Forest Node 2

We utilize various attributes and methods provided by the **anytree** library to showcase the characteristics of the tree:

*   **Root Node:** We access the name attribute of the root node to retrieve its name.
*   **Parent and Child Nodes:** By using the children attribute of a node, we obtain a list of its child nodes. Additionally, the parent attribute allows us to retrieve the parent of a specific node.
*   **Siblings:** The siblings attribute provides a list of sibling nodes for a given node. We access this attribute and retrieve the names of the siblings.
*   **Leaf Nodes:** The leaves attribute returns a list of leaf nodes in the tree. We access this attribute and obtain the names of all the leaf nodes.
*   **Depth:** Each node has a depth attribute that represents its depth in the tree. By accessing this attribute, we retrieve the depth of a specific node.
*   **Height:** The height attribute of the root node gives us the height of the entire tree, which is the maximum depth among all nodes.
*   **Degree:** We determine the degree of a specific node by accessing its children attribute and obtaining the length of the list of child nodes.
*   **Ancestors and Descendants:** The ancestors attribute returns a list of ancestor nodes for a given node, while the descendants’ attribute provides a list of descendant nodes. We access these attributes and retrieve the names of the ancestors and descendants respectively.

By combining these characteristics, we gain insights into the structure and properties of the tree.

# 8.5 Accessing and searching nodes

Accessing a tree involves reaching a specific node or information within the tree. It typically involves traversing the tree by following the edges or paths between nodes. On the other hand, searching a tree involves finding a specific node or information within the tree that satisfies certain criteria. It is often performed by examining the nodes of the tree in a systematic manner until the desired node or information is found. Here's a Python code that demonstrates accessing and searching techniques using the **anytree** library:

from anytree import Node, RenderTree, PreOrderIter, LevelOrderIter, findall

# Create the tree nodes

root = Node("Root")

node1 = Node("Node 1", parent=root)

node2 = Node("Node 2", parent=root)

node3 = Node("Node 3", parent=node1)

node4 = Node("Node 4", parent=node1)

node5 = Node("Node 5", parent=node2)

node6 = Node("Node 6", parent=node2)

# Print the tree structure

print("Tree Structure:")

for pre, fill, node in RenderTree(root):

print(f"{pre}{node.name}")

# Accessing by Node

access_node = node4

print(f"Accessing Node: {access_node.name}") # Output : Accessing Node: Node 4

# Accessing by Path

path = [root.name, node1.name, node4.name]

accessed_node = root

for node_name in path:

accessed_node = findall(accessed_node, filter_=lambda node: node.name == node_name)[0]

print(accessed_node.name) # Output : Root Node 1 Node 4

# Find a specific node by name

target_node_name = "Node 4"

target_node = next((node for node in PreOrderIter(root) if node.name == target_node_name), None)

if target_node is not None:

print(f"\nFound Node: {target_node.name}")

else:

print(f"\nNode '{target_node_name}' not found in the tree.")

# Output : Found Node: Node 4

After creating and rendering the given tree, we show accessing a specific node in the tree by directly specifying the desired node using its name. In this example, we access and print the name of **node4**. In addition, we showcase accessing a node by traversing the tree using a **path**, which is a sequence of node names. We iterate over the **path** and use the **findall** function to find the desired node based on its name. We print the name of each accessed node. Here's how this works:

*   We define a path list that contains the names of nodes we want to access in the tree.
*   We initialize the accessed_node variable with the root node.
*   In the for loop, we iterate over each node name in the path.
*   Using the findall function, we search for nodes with the corresponding name starting from the accessed_node. We specify a lambda function as the filter_ parameter to match the desired node name.
*   We access the first (and only) node in the result list and assign it to accessed_node.
*   Finally, we print the name of the accessed node.

Next, we perform a search using a list comprehension and the PreOrderIter function. The list comprehension iterates over the nodes returned by PreOrderIter(root), which performs a depth-first search (DFS) traversal. The condition within the list comprehension checks if the node's name matches the target node name. If the target node is found, we print a message indicating that the node has been found. Otherwise, we print a message indicating that the target node was not found in the tree.

Here's another example of Python code using the **anytree** library to search a tree and find a specific node or information within the tree based on certain criteria:

from anytree import Node, RenderTree

# Define a class representing a person

class Person:

def __init__(self, name, age):

self.name = name

self.age = age

# Create the tree nodes with associated person information

root = Node(Person("John", 30))

node1 = Node(Person("Alice", 25), parent=root)

node2 = Node(Person("Bob", 35), parent=root)

node3 = Node(Person("Charlie", 40), parent=node1)

node4 = Node(Person("Eve", 20), parent=node1)

node5 = Node(Person("Frank", 45), parent=node2)

node6 = Node(Person("Grace", 50), parent=node2)

# Print the tree structure

print("Tree Structure:")

for pre, fill, node in RenderTree(root):

print(f"{pre}{node.name.name} (Age: {node.name.age})")

# Search for a person based on age

target_age = 40

# Function to check if a person's age matches the target age

def find_person_by_age(node, age):

if node.name.age == age:

return node

for child in node.children:

found_node = find_person_by_age(child, age)

if found_node:

return found_node

return None

# Search for the person with the target age

target_node = find_person_by_age(root, target_age)

# Print the search result

if target_node:

print(f"\nFound Person: {target_node.name.name} (Age: {target_node.name.age})")

else:

print(f"\nNo person found with age {target_age}.")

# Output: Found Person: Charlie (Age: 40)

We define a Person class representing an individual with name and age attributes. Then, we create the tree nodes with associated **Person** objects and their parent-child relationships, similar to the previous examples.

We define the target age that we want to search for within the tree. In this example, we search for a person with an age of 40\. We define a recursive function **find_person_by_age** to traverse the tree and check if a person's age matches the target age. It starts from a given node, compares the age of the person associated with that node, and recursively explores the children nodes until a match is found or the entire tree is traversed. We call the **find_person_by_age** function, passing the root node and the target age, to search for the person with the specified age within the tree. Finally, we print the search result. If a person with the target age is found, we display their name and age. Otherwise, we print a message indicating that no person with the target age was found in the tree.

# 8.6 Tree modification Operations

Applying modifications to a tree refers to making changes or updates to the structure, attributes, or relationships of the nodes within the tree data structure. Modifying a tree involves performing operations that alter its organization, content, or properties.

Some common modifications that can be applied to a tree include:

*   **Adding Nodes:** New nodes can be added to the tree structure, either as root nodes or as child nodes of existing nodes. This involves creating new node objects and establishing the necessary parent-child relationships.
*   **Removing Nodes:** Nodes can be removed from the tree, thereby severing their connections with other nodes. This operation requires updating the parent-child relationships and potentially reorganizing the tree structure.
*   **Updating Node Attributes:** The attributes of nodes within the tree can be modified, such as changing the values or updating other node-specific properties. This allows for updating or maintaining the information associated with the nodes.
*   **Rearranging Nodes:** Nodes can be rearranged within the tree, altering the hierarchy and relationships between nodes. This can involve changing the parent-child relationships or repositioning nodes within their respective levels.
*   **Reorganizing the Tree Structure:** The overall structure of the tree can be modified, such as redefining the root node or adjusting the connections between nodes. This can involve restructuring or reorganizing parts of the tree to accommodate changes or optimize the tree's organization.
*   **Modifying Relationships:** Relationships between nodes can be modified, such as changing the parent-child connections or establishing new connections between nodes. This allows for dynamic updates to the relationships and associations within the tree.
*   **Handling Tree Balancing:** In specific types of trees, such as balanced search trees, modifications may involve ensuring the tree remains balanced and adheres to specific rules or properties. Balancing operations, such as rotations or restructuring, can be performed to maintain the desired balance.

Here's a Python code that demonstrates common modifications that can be applied to a tree using the anytree library:

from anytree import Node, RenderTree

# Create the initial tree structure

root = Node("Root")

node1 = Node("Node 1", parent=root)

node2 = Node("Node 2", parent=root)

node3 = Node("Node 3", parent=node1)

node4 = Node("Node 4", parent=node1)

node5 = Node("Node 5", parent=node2)

node6 = Node("Node 6", parent=node2)

# Print the initial tree structure

print("Initial Tree Structure:")

for pre, fill, node in RenderTree(root):

print(f"{pre}{node.name}")

# Adding Nodes

new_node1 = Node("New Node 1", parent=root)

new_node2 = Node("New Node 2", parent=node1)

# Removing Nodes

node2.parent = None # Remove node2 from the tree

# Updating Node Attributes

node1.name = "Updated Node 1"

# Rearranging Nodes

node6.parent = node1 # Move node6 under node1

# Reorganizing the Tree Structure

root.parent = node3 # Change the root to be a child of node3

# Modifying Relationships

node4.parent = node5 # Change the parent of node4 to be node5

Applying modifications to a tree allows for dynamic changes to its structure, content, or relationships to reflect evolving requirements, updates, or optimizations. These modifications can be performed based on specific operations, algorithms, or conditions, depending on the intended functionality and objectives of the tree.

# 8.7 Binary search tree (BST)

A binary tree is a type of tree data structure in which each node can have at most two children, referred to as the left child and the right child. It is a hierarchical structure where each node represents an element, and the connections between nodes are defined by the parent-child relationship. In a binary tree, the left child is typically smaller or less than the parent, while the right child is greater or equal to the parent. Advantages of Binary tree:

*   Efficient Searching: Binary trees provide efficient searching algorithms like binary search, which has a time complexity of O(log n) on average. This makes binary trees suitable for applications that require fast search operations.
*   **Ordered Storage:** Binary trees, especially binary search trees (BSTs), maintain the elements in a specific order. This order allows for efficient operations such as sorting, range queries, and finding minimum or maximum values.
*   **Balanced Representation:** Balanced binary trees, such as AVL trees and Red-Black trees, ensure that the height of the tree remains balanced, resulting in optimized search, insertion, and deletion operations.

## 8.7.1 Create and search within the binary search tree

Here's the Python code that creates a binary search tree (BST) using the **anytree** library. It includes functions for searching and inserting nodes:

Creates a binary search tree (BST) from a list of keys. The argument consists of a list of keys to be inserted into the BST. The function returns a Root node of the created BST.

from anytree import Node, RenderTree

def create_bst(keys):

# Create the root node with the first key

root = Node(keys[0])

# Insert the remaining keys into the BST

for key in keys[1:]:

insert_bst(root, key)

return root

# create bst insertion function

def insert_bst(root, key):

if key < root.name:

if root.children:

# If the left child exists, recursively insert into the left subtree

insert_bst(root.children[0], key)

else:

# If the left child is None, create a new node as the left child

Node(key, parent=root)

else:

if len(root.children) > 1:

# If the right child exists, recursively insert into the right subtree

insert_bst(root.children[1], key)

else:

# If the right child is None, create a new node as the right child

Node(key, parent=root)

return root

The **create_bst()** function takes a list of keys as input and creates a binary search tree by iteratively inserting the keys into the tree using the **insert_bst()** function. The root node of the BST is returned. On the other hand, the **insert_bst()** function recursively inserts a new node with the given key into the BST. It compares the key with the current node's key and moves to the left or right subtree accordingly until it finds an empty spot to insert the new node.

Searching a node with a given key/value within a BST is advantageous for several reasons:

*   Efficient Search: Binary search trees provide an efficient search algorithm with a time complexity of O(log n) on average. This means that the search operation can quickly locate the desired node, even in large trees, by eliminating half of the remaining nodes at each step.
*   **Sorted Order:** Binary search trees maintain a specific order among the elements. The left subtree of a node contains keys that are smaller than the node's key, while the right subtree contains keys that are greater. This property allows for efficient searching by recursively navigating the tree based on the key comparison.
*   **Versatility:** BSTs support various search operations, such as finding the node with the minimum or maximum key, searching for the predecessor or successor of a given key, and performing range queries. These operations can be easily implemented using the binary search property of the tree.

Here is an example of python code function that searching a node using key element:

def search_bst(root, key):

if root is None or key == root.name:

# Base case: Found the node or reached an empty subtree

return root

elif key < root.name:

# Recursively search in the left subtree

return search_bst(root.children[0], key)

else:

# Recursively search in the right subtree

return search_bst(root.children[1], key)

Here is an example of the usage of this function:

# Example usage

keys = [50, 30, 20, 40, 70, 60, 80]

# Create the binary search tree

bst_root = create_bst(keys)

# Print the BST structure

print("Binary Search Tree:")

for pre, _, node in RenderTree(bst_root):

print(f"{pre}{node.name}") # Output :

# 50

# ---30

# --- 20

# --- 40

# ---70

# --- 60

# --- 80

# Search for a node with a given key

target_key = 40

target_node = search_bst(bst_root, target_key)

if target_node:

print(f"Node with key {target_key} found.")

else:

print(f"Node with key {target_key} not found.")

# Output : Node with key 40 found.

This code includes these main steps:

*   The search_bst() function searches for a node with a specific key in a binary search tree (BST). It takes two parameters: root (the root node of the BST) and key (the value to be searched). The function uses a recursive approach to traverse the BST and find the desired node.
*   Then, the base case is checked first: If root is None, indicating an empty subtree, or if the key matches the key of the current root node, the function returns the current root node. This means that either the node with the matching key has been found, or the search has reached the end of a branch without finding a match.
*   The function is called recursively with these recursive Steps:

*   If the key is less than the root node's key, it means the desired node should be in the left subtree.
*   The function is called recursively with the left child of the current root node (i.e., root.children[0]) as the new root for the next search iteration.
*   If the key is greater than the root node's key, it means the desired node should be in the right subtree.
*   The function is called recursively with the right child of the current root node (i.e., root.children[1]) as the new root for the next search iteration.

*   The function continues the recursive search until it either finds the node with the matching key or reaches an empty subtree. If the desired node is found, it is returned. Otherwise, if the search ends without finding a match, None is returned.

## 8.7.2 Binary search tree balancing issue

The BST balancing problem refers to the challenge of maintaining a balanced structure in a BST to ensure efficient search and insertion operations. In an unbalanced BST, the height of the left and right subtrees can differ significantly, leading to performance degradation.

To better understand this problem, let's consider a simple example. Suppose we have a binary search tree where the nodes are inserted in ascending order: 1, 2, 3, 4, 5, 6, 7\. The resulting BST would look like a straight line with all nodes on the right side. In this case, the tree is highly unbalanced, and the search operation may become inefficient. For instance, if we search for the key 7, we would need to traverse through all the nodes in the tree, resulting in a time complexity of **O(n)**, where n is the number of nodes in the tree.

To address the BST balancing problem, various balancing techniques and algorithms have been developed. One of the most commonly used techniques is called the self-balancing BST, with the AVL tree and Red-Black tree being popular implementations.

These self-balancing tree structures ensure that the heights of the left and right subtrees differ by at most one level. This balancing property guarantees that search, insert, and delete operations have an average time complexity of **O(log n)**, significantly improving performance.

For example, an AVL tree automatically performs rotations during insertion or deletion to maintain balance. Consider the same sequence of values: 1, 2, 3, 4, 5, 6, 7\. An AVL tree would reorganize the nodes to maintain balance. In this balanced AVL tree, the search operation for key 7 would only require traversing through a maximum of three nodes, resulting in a time complexity of **O(log n)**. For instance, with the **bintrees** library, we can use the **BinaryTree** class to create binary trees, and the **AVLTree** class to create AVL trees. These data structures offer efficient search, insertion, and deletion operations.

Here's an example demonstrating the usage of the **bintrees** library to create and operate on binary trees:

from bintrees import BinaryTree

# Create a binary tree

tree = BinaryTree()

# Insert nodes into the tree

tree.insert(50, "Node 50")

tree.insert(30, "Node 30")

tree.insert(20, "Node 20")

tree.insert(40, "Node 40")

tree.insert(70, "Node 70")

tree.insert(60, "Node 60")

tree.insert(80, "Node 80")

# Perform a search operation

node = tree.get(40)

if node:

print("Node found:", node)

else:

print("Node not found.")

# Print the tree structure

print("Binary Tree:")

for node in tree.items():

print(node)

# Delete a node

tree.remove(30)

# Print the updated tree structure

print("Updated Binary Tree:")

for node in tree.items():

print(node)

In this example, we create a **BinaryTree** object from the **bintrees** library and insert nodes into it. We can then perform search operations using the **get()** method and print the tree structure using the **items()** method. We can also delete nodes using the **remove()** method.

Here's an example of creating and using an AVL tree with **bintrees**:

from bintrees import AVLTree

# Create an empty AVL tree

avl_tree = AVLTree()

# Insert nodes into the AVL tree

avl_tree.insert(10, "Apple")

avl_tree.insert(5, "Banana")

avl_tree.insert(15, "Orange")

avl_tree.insert(7, "Grape")

avl_tree.insert(12, "Mango")

# Retrieve the value associated with a specific key

value = avl_tree.get(7)

print(value) # Output: Grape

# Check if a key exists in the AVL tree

exists = avl_tree.__contains__(10)

print(exists) # Output: True

# Remove a node from the AVL tree

avl_tree.remove(15)

# Iterate over the AVL tree in-order

for key, value in avl_tree.items():

print(key, value)

# Output: 5 Banana 7 Grape 10 Apple 12 Mango

In this example, we import the **AVLTree** class from the **bintrees** library and create an empty AVL tree using the **AVLTree** constructor. We then insert nodes into the tree using the **insert** method, where each node has a key-value pair. We can retrieve the value associated with a specific key using the **get** method, and we can check if a key exists in the tree using the **__contains__** method. To remove a node from the tree, we use the **remove** method. Finally, we iterate over the AVL tree in-order using the **items** method, which returns an iterator of key-value pairs. In this case, we print the key and value of each node in the tree.

Note: Note also that bintrees library implements Red-Black trees with RBTree class which is another type of self-balancing binary search tree. Red-Black trees maintain balance through color assignments to nodes and by performing rotations and modifications to ensure that certain properties are maintained.

# 8.8 Advanced example of using tree for data analysis

Here are two real-world examples that demonstrate the usage of Tree data structure for data analysis:

Example 1: Analyzing Organizational Hierarchy

Let's say we have a large company with multiple departments and employees. We can use the **anytree** library to represent the organizational hierarchy as a tree. Each node in the tree represents an employee and the parent-child relationships represent the reporting structure.

from anytree import Node, RenderTree, LevelOrderIter

# Create the organizational hierarchy

CEO = Node("CEO")

CTO = Node("CTO", parent=CEO)

CFO = Node("CFO", parent=CEO)

Manager1 = Node("Manager1", parent=CTO)

Manager2 = Node("Manager2", parent=CTO)

Employee1 = Node("Employee1", parent=Manager1)

Employee2 = Node("Employee2", parent=Manager1)

Employee3 = Node("Employee3", parent=Manager2)

Employee4 = Node("Employee4", parent=Manager2)

# Print the organizational hierarchy

print("Organizational Hierarchy:")

for pre, fill, node in RenderTree(CEO):

print(f"{pre}{node.name}")

# Advanced Analysis 1: Determining the Chain of Command

print("\nChain of Command:")

for employee in LevelOrderIter(CEO):

print(f"{employee.name}: {employee.path}")

# Advanced Analysis 2: Identifying Department Structures

print("\nDepartment Structures:")

departments = set()

for employee in LevelOrderIter(CEO):

departments.add(employee.name)

print(f"{employee.name} (Level {employee.depth}): {employee.parent.name if employee.parent else 'None'}")

print("Departments:", departments)

# Advanced Analysis 3: Calculating Employee Count

print("\nEmployee Count:")

for employee in LevelOrderIter(CEO):

print(f"{employee.name} (Level {employee.depth}): {sum(1 for _ in LevelOrderIter(employee))}")

In this example, we use the **anytree** library to represent an organizational hierarchy as a tree structure. The hierarchy is created by defining nodes for each employee, where the parent-child relationships represent the reporting structure. The tree is rooted at the CEO node, and other nodes are added accordingly. We then visualize the organizational hierarchy using the **RenderTree** function to display the tree structure. For advanced analysis, we perform several operations on the organizational hierarchy. First, we determine the chain of command by traversing the tree using **LevelOrderIter** and printing the path for each employee. This helps us understand the reporting lines and establish clear communication channels within the organization.

Next, we identify the department structures by iterating through the tree and printing each employee's department and their corresponding parent. This analysis allows us to identify different departments and their hierarchical relationships within the organization. Lastly, we calculate the employee count at each level in the hierarchy by summing the number of employees using **LevelOrderIter** for each employee. This analysis helps us assess the organization's size, and distribution of the workforce, and identify potential areas of expansion or consolidation. By utilizing the **anytree** library to represent and analyze the organizational hierarchy, we can gain valuable insights into reporting relationships, department structures, and the size of the organization.

Example 2: Analyzing Stock Market Data with AVL Tree

Let's consider a scenario where we want to analyze stock market data, specifically the historical prices of stocks. We can use the bintrees library's AVL tree implementation to store and efficiently search for stock data based on their date.

from bintrees import AVLTree

# Create an AVL tree for stock market data

stock_data = AVLTree()

# Insert stock data into the AVL tree

stock_data.insert("2022-01-01", 100.50)

stock_data.insert("2022-01-02", 102.20)

stock_data.insert("2022-01-03", 98.75)

stock_data.insert("2022-01-04", 105.80)

stock_data.insert("2022-01-05", 101.90)

# Advanced Analysis 1: Calculating Moving Averages

def calculate_moving_average(data, window):

moving_averages = []

for i in range(len(data) - window + 1):

window_data = list(data[i:i+window])

moving_average = sum(window_data) / window

moving_averages.append(moving_average)

return moving_averages

prices = list(stock_data.values())

window = 3

moving_averages = calculate_moving_average(prices, window)

print("Moving Averages (Window:", window, "):", moving_averages)

# Advanced Analysis 2: Identifying Price Volatility

def calculate_price_volatility(data):

price_changes = [data[i] - data[i-1] for i in range(1, len(data))]

volatility = sum(price_changes) / len(price_changes)

return volatility

volatility = calculate_price_volatility(prices)

print("Price Volatility:", "volatility")

In the code example for analyzing stock market data with an AVL tree, we start by creating an AVL tree using the AVLTree class from the bintrees library. The historical stock market data is inserted into the AVL tree, with dates as keys and corresponding stock prices as values.

For advanced analysis, we calculate the moving averages of the stock prices using a sliding window approach. The function calculate_moving_average iterates over the data, calculates the moving average for each window, and returns the results. In this example, we use a window size of 3 and print the moving averages. Next, we compute the price volatility by calculating the average price change. The function calculate_price_volatility takes the stock price data as input, subtracts each price from its previous price to get the price changes, and then calculates the average change. The volatility value is printed as the result. By using an AVL tree to store and access the stock market data, we ensure efficient searching and retrieval of data, allowing us to perform advanced analyses such as calculating moving averages and identifying price volatility effectively. In addition, we can achieve efficient insertion and deletion, and maintain a reliable and balanced data structure. These advantages allow for more effective analysis of historical prices, trend identification, and various other data-driven insights in the stock market domain.

# 8.9 Summary

In this chapter, we explored the world of tree structures and how they can be used in various situations. We started by understanding what trees are, like how family trees show connections between relatives. We then learned how to create and visualize these structures, similar to drawing family trees. Moving through trees was compared to finding different routes in a city. We also discovered important terms like "root," "parent," "child," and "leaf," which help us understand trees better. Finding specific information in trees is like finding a particular person on a family tree.

We saw that we can change trees by adding or removing elements, similar to adjusting a family tree. Binary search trees are like a special kind of tree that helps us find things quickly. We practiced making and exploring these trees, much like adding new members to a family tree. Balancing binary search trees is like making sure everyone has a fair number of relatives.

Finally, we applied what we learned by using trees to understand complex data, just as we might analyze family history. This chapter gave us both theoretical knowledge and practical skills, so we can work with data in a more organized and insightful way. Armed with this understanding, we're now better equipped for our programming journey, using the power of trees to our advantage.

CHAPTER 9

Navigating Graph Structures: From Creation to Analysis

CONTENTS

[9.1 Introduction           201](#index_split_023.html_id_Toc141993039)

[9.2 Create and render a graph           202](#index_split_023.html_id_Toc141993040)

[9.3 Graph characteristics           202](#index_split_023.html_id_Toc141993041)

[9.4 Traversing a graph           204](#index_split_023.html_id_Toc141993042)

[9.4.1 Depth-First and Breadth-First Traversal           204](#index_split_023.html_id_Toc141993043)

[9.4.2 Find the shortest path           206](#index_split_023.html_id_Toc141993044)

[9.5 Accessing and searching nodes in a graph           207](#index_split_023.html_id_Toc141993045)

[9.6 Modification of a graph           208](#index_split_023.html_id_Toc141993046)

[9.7 Use case of graph analysis           209](#index_split_023.html_id_Toc141993047)

# 9.1 Introduction

A graph data structure is a collection of nodes (also called vertices) that are connected by edges. It is a non-linear data structure that represents relationships between different elements. In a graph, nodes can be connected to multiple other nodes, forming complex networks of relationships. Unlike a tree data structure, which is a specific type of graph, a graph does not have a hierarchical structure or a specific root node. In a graph, nodes can have any number of connections and can be interconnected in various ways. This flexibility allows for more complex relationships and connectivity patterns compared to a tree. Here are some key differences between a graph and a tree:

*   **Structure**: A tree is a specific type of graph that has a hierarchical structure with a single root node and a parent-child relationship between nodes. In contrast, a graph does not have a specific hierarchical structure and can have multiple connections and relationships between nodes.
*   **Connectivity**: In a tree, each node (except the root) has exactly one parent and can have multiple children. There are no cycles or loops in a tree. In a graph, nodes can be connected to multiple other nodes, allowing for more diverse connectivity patterns, including cycles and loops.
*   **Directionality**: A tree is a directed graph, meaning that the edges have a specific direction from parent to child. In a graph, the edges can be either directed (one-way) or undirected (two-way), depending on the nature of the relationships between nodes.
*   **Usage**: Trees are commonly used in hierarchical structures, such as file systems, organizational charts, and family trees, where the relationships have a specific parent-child hierarchy. Graphs, on the other hand, are more versatile and can be used to model various real-world scenarios, including social networks, transportation networks, computer networks, and more.

In general, while a tree is a specific type of graph with a hierarchical structure and specific connectivity rules, a general graph data structure allows for more diverse connectivity patterns and relationships between nodes.

The graph data structure is highly useful in programming for modeling and solving a wide range of problems that involve relationships and connectivity. Here are some ways in which the graph data structure can be beneficial in programming:

*   **Modeling Relationships**: Graphs allow us to represent and model complex relationships between objects or entities. For example, in social networking applications, a graph can be used to represent friendships or connections between users. In transportation systems, graphs can model routes and connections between different locations.
*   Pathfinding and Routing: Graph algorithms, such as Dijkstra's algorithm and A* algorithm, can be applied to find the shortest path or optimal routes between nodes. These algorithms are commonly used in navigation systems, network routing, and logistics optimization.
*   **Network Analysis:** Graphs are instrumental in analyzing and understanding complex networks such as social networks, computer networks, and biological networks. Graph algorithms can be applied to identify influential nodes, analyze connectivity patterns, detect communities, and study network properties.
*   **Dependency Management:** Graphs can be employed to manage dependencies in software projects. By representing dependencies between modules or components as a graph, we can analyze and resolve dependencies, ensure proper build order, and identify potential circular dependencies.
*   **Recommendation Systems:** Graphs can be utilized in recommendation systems to model user-item relationships. By analyzing the graph structure and applying algorithms like collaborative filtering or personalized PageRank, recommendations can be generated based on similar user preferences or item relationships.
*   **Game Development:** Graphs can be employed in game development for pathfinding, AI decision-making, and game world representation. Graph algorithms enable NPCs (Non-player character) to navigate the game world efficiently, make intelligent decisions based on the environment, and simulate complex interactions.
*   **Data Representation and Analysis:** Graph databases are designed to store and process graph data, allowing for efficient querying and analysis. Graph databases excel at handling complex relationships and are particularly useful in applications that involve interconnected data, such as social media analytics, fraud detection, and recommendation systems.

These are just a few examples of how the graph data structure can be leveraged in programming. The flexibility and versatility of graphs make them a powerful tool for solving a wide range of problems related to connectivity, relationships, and analysis.

In this chapter, we will opt to use NetworkX for graph manipulation due to its extensive functionality, widespread adoption, and user-friendly interface. It offers a wide range of algorithms, data structures, and visualization tools, making it a valuable choice for efficiently creating, manipulating, and analyzing graphs. NetworkX's comprehensive documentation and strong community support further enhance its appeal, providing access to abundant resources and expertise. With NetworkX, we can effectively solve graph-related problems and derive meaningful insights from complex network structures.

# 9.2 Create and render a graph

Here's an example of creating a graph using the Python NetworkX library and rendering it (see figure 13):

import networkx as nx

import matplotlib.pyplot as plt

# Create an empty graph

G = nx.Graph()

# Add nodes to the graph

G.add_nodes_from([1, 2, 3, 4, 5])

# Add edges to the graph

G.add_edges_from([(1, 2), (1, 3), (2, 3), (2, 4), (3, 4), (4, 5)])

# Draw the graph

nx.draw(G, with_labels=True, node_color='lightblue', edge_color='gray')

# Show the graph

plt.show()

![A diagram of a network Description automatically generated](images/image-9.png)

**Figure 13: Simple graph rendering**

In this code, we first import the necessary libraries: NetworkX for creating and manipulating graphs, and Matplotlib for visualizing the graph. Next, we create an empty graph using nx.Graph(). We can add nodes to the graph using the add_nodes_from() function, passing in a list of node labels. In this example, we add nodes 1, 2, 3, 4, and 5\. Then, we add edges to the graph using the add_edges_from() function, passing in a list of tuples representing the node pairs connected by each edge. In this example, we connect nodes 1-2, 1-3, 2-3, 2-4, 3-4, and 4-5\. To visualize the graph, we use the nx.draw() function. We set with_labels to True to display the node labels. We can also customize the appearance of the nodes and edges, such as setting the node color to light blue and the edge color to gray. Finally, we call plt.show() to render and display the graph.

# 9.3 Graph characteristics

The fundamental characteristics or properties of a graph are:

*   **Directed vs. Undirected:** This property refers to whether the edges in a graph have a direction or not. In a directed graph, the edges are ordered pairs, indicating a one-way relationship between nodes. In an undirected graph, the edges have no direction and represent a bidirectional relationship.
*   **Weighted vs. Unweighted**: This property relates to whether the edges in a graph have associated weights or not. In a weighted graph, each edge has a numerical value or weight that represents a measure of the relationship or distance between nodes. In an unweighted graph, all edges have the same default weight.
*   **Connected vs. Disconnected:** This property describes the connectivity between nodes in a graph. A connected graph has a path between any pair of nodes, meaning there is a way to reach any node from any other node. A disconnected graph consists of multiple components or subgraphs, where there is no path between nodes in different components.
*   **Cyclic vs. Acyclic:** This property refers to the presence or absence of cycles in a graph. A cyclic graph contains one or more cycles, which are paths that start and end at the same node. An acyclic graph, also known as a tree or a forest, does not contain any cycles.
*   **Degree**: The degree of a node in a graph is the number of edges incident to that node. In a directed graph, the degree is further divided into in-degree (number of incoming edges) and out-degree (number of outgoing edges). The degree distribution provides insights into the connectivity and centrality of nodes in a graph.
*   **Density**: The density of a graph measures the number of edges relative to the maximum possible number of edges. It indicates how well connected the nodes are in the graph. A graph with high density has many edges, while a graph with low density has fewer edges.
*   **Diameter**: The diameter of a graph is the longest shortest path between any pair of nodes. It represents the maximum distance or number of edges required to travel between any two nodes in the graph. The diameter provides insights into the overall size and reachability of the graph.
*   **Clustering Coefficient:** The clustering coefficient measures the degree to which nodes in a graph tend to cluster or form groups. It quantifies the tendency of neighboring nodes to be connected to each other. A high clustering coefficient indicates a high level of local interconnectedness.
*   **Transitivity**: The transitivity or global clustering coefficient measures the tendency of nodes in a graph to form triangles or clusters. It quantifies the likelihood that two nodes, which are connected to a common neighbor, are also connected to each other. Transitivity captures the presence of clustering at the global level.
*   **Sparsity**: Sparsity refers to the proportion of missing or non-existent edges in a graph. A sparse graph has relatively fewer edges compared to the total number of possible edges. Sparsity is useful in scenarios where the graph represents sparse or incomplete relationships.

**Note**: These characteristics provide valuable insights into the structure, connectivity, and complexity of a graph. They are used to analyze, classify, and compare different types of graphs in various domains, including social networks, transportation networks, biological networks, and more.

Here's an example Python code snippet that creates and uses the same previous graph in the figure 13, using the Networkx library and explores its fundamental characteristics/properties:

import networkx as nx

# Create an empty graph

G = nx.Graph()

# Add nodes to the graph

G.add_nodes_from([1, 2, 3, 4, 5])

# Add edges to the graph

G.add_edges_from([(1, 2), (1, 3), (2, 3), (2, 4), (3, 4), (4, 5)])

# Print the nodes and edges of the graph

print("Nodes:", G.nodes())

print("Edges:", G.edges())

# Check if the graph is directed or undirected

print("Is Directed:", G.is_directed())

# Check if the graph is connected or disconnected

print("Is Connected:", nx.is_connected(G))

# Check if the graph is acyclic

print("Is Acyclic:", nx.is_directed_acyclic_graph(G) if G.is_directed() else nx.is_forest(G))

# Get the degree of each node

degrees = G.degree()

print("Node Degrees:", degrees)

# Calculate the density of the graph

density = nx.density(G)

print("Density:", density)

# Calculate the diameter of the graph

diameter = nx.diameter(G)

print("Diameter:", diameter)

# Calculate the clustering coefficient of the graph

clustering_coefficient = nx.average_clustering(G)

print("Clustering Coefficient:", clustering_coefficient)

Where the set of outputs are:

# The set of Outputs :

# Nodes: [1, 2, 3, 4, 5]

# Edges: [(1, 2), (1, 3), (2, 3), (2, 4), (3, 4), (4, 5)]

# Is Directed: False

# Is Connected: True

# Is Acyclic: False

# Node Degrees: [(1, 2), (2, 3), (3, 3), (4, 3), (5, 1)]

# Density: 0.6

# Diameter: 3

# Clustering Coefficient: 0.5333333333333333

*   In this code, we start by importing the Networkx library. We then create an empty graph object G using the Graph() function. We add nodes to the graph using the add_nodes_from() function and edges using the add_edges_from() function.
*   Next, we print the nodes and edges of the graph using the nodes() and edges() functions. We determine if the graph is directed or undirected using the is_directed() function. We check if the graph is connected or disconnected using the is_connected() function.
*   To check if the graph is cyclic or acyclic, we can use the function is_directed_acyclic_graph() for directed graphs and is_forest() for undirected graphs to determine if the graph is acyclic.
*   We calculate the degree of each node using the degree() function and store the results in the degrees variable. The density of the graph is calculated using the density() function and stored in the density variable. The diameter of the graph is calculated using the diameter() function and stored in the diameter variable. Finally, we calculate the clustering coefficient of the graph using the average_clustering() function and store the result in the clustering_coefficient variable.

By running this code, we will be able to explore various fundamental characteristics and properties of the created graph, such as its connectivity, cyclicality, degree distribution, density, diameter, and clustering coefficient.

# 9.4 Traversing a graph

Graph traversing refers to the process of visiting all the vertices or nodes of a graph in a systematic way. It involves exploring the graph by visiting each vertex and its adjacent vertices according to a specific traversal algorithm. Traversing a graph allows us to analyze its structure, find paths between vertices, discover connected components, and perform various graph operations.

## 9.4.1 Depth-First and Breadth-First Traversal

Generally, there are two main ways to traverse a graph: depth-first traversal (DFS) and breadth-first traversal (BFS). These traversal methods differ in the order in which they visit the nodes of the graph:

*   **Depth-First Traversal (DFS):** In DFS, we start from a specific node and explore as far as possible along each branch before backtracking. Then, the traversal follows a depth-first order, meaning it goes deep into each branch before exploring neighboring branches. In general, DFS can be implemented using recursion or by using a stack to keep track of the visited nodes. This traversal is useful for exploring paths and finding connected components in a graph.
*   **Breadth-First Traversal (BFS):** In BFS, we start from a specific node and explore all its neighbors before moving on to their neighbors. The traversal follows a breadth-first order, meaning it visits all the nodes at the current level before moving to the next level. BFS uses a queue to keep track of the visited nodes and their neighbors. This traversal is useful for finding the shortest path between two nodes and exploring the graph level by level.

Note: Besides these two main traversal methods, there are other specialized traversal algorithms, such as Dijkstra's algorithm for finding the shortest path in weighted graphs and A* algorithm for finding the shortest path with heuristic values.

Here's an example Python code for traversing a graph using the **Networkx** library:

import networkx as nx

# Create a graph

G = nx.Graph()

G.add_edges_from([(1, 2), (1, 3), (2, 4), (3, 4), (4, 5)])

# Depth-First Traversal (DFS)

def dfs_traversal(graph, start_node):

visited = set()

stack = [start_node]

while stack:

node = stack.pop()

if node not in visited:

print(node)

visited.add(node)

stack.extend(list(graph.neighbors(node)))

# Breadth-First Traversal (BFS)

def bfs_traversal(graph, start_node):

visited = set()

queue = [start_node]

while queue:

node = queue.pop(0)

if node not in visited:

print(node)

visited.add(node)

queue.extend(list(graph.neighbors(node)))

# Perform DFS traversal

print("DFS Traversal:")

dfs_traversal(G, 1)

# Output : [1 3 4 5 2]

# Perform BFS traversal

print("BFS Traversal:")

bfs_traversal(G, 1)

# Output : [1 2 3 4 5]

This code demonstrates the concepts of Depth-First Traversal (DFS) and Breadth-First Traversal (BFS) on a graph using the **NetworkX** library:

*   First, a graph is created with nodes and edges using the nx.Graph() class and the add_edges_from() method.
*   The dfs_traversal() function implements the Depth-First Traversal algorithm. It uses a stack to keep track of visited nodes and explores each node and its neighbors in a depth-first manner. The function prints each visited node and adds it to the visited set. The neighbors of each node are added to the stack for further exploration.
*   The bfs_traversal() function implements the Breadth-First Traversal algorithm. It uses a queue to keep track of visited nodes and explores each node and its neighbors in a breadth-first manner. The function prints each visited node and adds it to the visited set. The neighbors of each node are added to the queue for further exploration.

The code then performs the DFS and BFS traversals starting from the node with value 1 using the respective traversal functions. The output will display the nodes visited during the DFS traversal and BFS traversal, respectively.

## 9.4.2 Find the shortest path

Here's another example code for graph traversal that uses **NetworkX** to find the shortest path in a weighted graph using Dijkstra's algorithm:

import networkx as nx

# Create a directed and weighted graph

G = nx.DiGraph()

G.add_edge('A', 'B', weight=4)

G.add_edge('A', 'C', weight=2)

G.add_edge('B', 'C', weight=1)

G.add_edge('B', 'D', weight=5)

G.add_edge('C', 'D', weight=8)

G.add_edge('C', 'E', weight=10)

G.add_edge('D', 'E', weight=2)

# Find the shortest path using Dijkstra's algorithm

shortest_path = nx.dijkstra_path(G, 'A', 'E')

path_length = nx.dijkstra_path_length(G, 'A', 'E')

# Print the shortest path and path length

print("Shortest Path:", shortest_path)

# Output : Shortest Path: ['A', 'B', 'D', 'E']

print("Path Length:", path_length)

# Output : Path Length: 11

![A diagram of a triangle with circles and lines Description automatically generated](images/image-10.png)

Figure 14: Graph shortest path using Dijkstra's algorithm

*   In this code, we first create a weighted graph using the nx.Graph() class and add edges with their corresponding weights using the add_edge() method.
*   To find the shortest path, we use the nx.dijkstra_path() function, passing the graph, the source node, and the target node as arguments. This function returns a list of nodes representing the shortest path from the source to the target.
*   We also use the nx.dijkstra_path_length() function to find the length of the shortest path between the source and target nodes.
*   Finally, we print the shortest path and path length to the console.

**Note** : Note that Dijkstra's algorithm works with non-negative edge weights. If there are negative weights in the graph, we may need to use a different algorithm such as Bellman-Ford. The figure 14 shows the calculated path with red color.

# 9.5 Accessing and searching nodes in a graph

In the context of a graph, accessing and searching nodes refer to the operations performed to find and retrieve specific nodes or information associated with them. Accessing nodes typically involves retrieving the attributes or properties of a specific node in the graph. This can include accessing the node's label, value, or any other data associated with it. Accessing nodes allows us to obtain information about the individual nodes in the graph. Searching nodes in a graph involves finding specific nodes based on certain criteria. This can include searching for nodes with a particular label, value, or other attributes. The search operation helps in locating nodes that meet certain conditions or criteria within the graph.

import networkx as nx

# Create a weighted graph

G = nx.Graph()

G.add_edge('A', 'B', weight=4)

G.add_edge('A', 'C', weight=2)

G.add_edge('B', 'C', weight=1)

G.add_edge('B', 'D', weight=5)

G.add_edge('C', 'D', weight=8)

G.add_edge('C', 'E', weight=10)

G.add_edge('D', 'E', weight=2)

# Accessing Node Attributes

node_attributes = G.nodes['A']

print("Attributes of Node 'A':", node_attributes)

# Accessing Node Degree

node_degree = G.degree['B']

print("Degree of Node 'B':", node_degree)

# Accessing Edge Attributes

edge_attributes = G.edges[('A', 'B')]

print("Attributes of Edge ('A', 'B'):", edge_attributes)

# Accessing Edge Weight

edge_weight = G.edges[('A', 'B')]['weight']

print("Weight of Edge ('A', 'B'):", edge_weight)

# Accessing Neighbors of a Node

neighbors_of_node = list(G.neighbors('C'))

print("Neighbors of Node 'C':", neighbors_of_node)

Where the outputs are:

# Outputs:

# Attributes of Node 'A': {}

# Degree of Node 'B': 3

# Attributes of Edge ('A', 'B'): {'weight': 4}

# Weight of Edge ('A', 'B'): 4

# Neighbors of Node 'C': ['A', 'B', 'D', 'E']

*   To access the attributes of a specific node (let's say 'A'), we can use the syntax G.nodes['A']. The attributes associated with the node are then stored in the variable node_attributes.
*   The degree of a node represents the number of edges connected to that node. To access the degree of a specific node (let's say 'B'), we can use the syntax G.degree['B']. The degree value is stored in the variable node_degree.
*   If we want to access the attributes of a specific edge (for example, the edge between nodes 'A' and 'B'), we can use the syntax G.edges[('A', 'B')]. The attributes associated with the edge are stored in the variable edge_attributes. If an edge has a weight attribute, we can retrieve its value. For instance, to retrieve the weight of the edge between nodes 'A' and 'B', we can use the syntax G.edges[('A', 'B')]['weight']. The weight value is then stored in the variable edge_weight.
*   Finally, to retrieve the neighbors of a specific node (let's say 'C'), we can use the syntax G.neighbors('C'). The neighbors of the node are stored in the variable neighbors_of_node as a list.

When it comes to searching within a graph, here's a Python code that demonstrates different ways to search nodes and paths within a weighted graph using the **NetworkX** library. The code includes examples of searching nodes by attribute value, degree, and using custom criteria:

import networkx as nx

# Create a weighted graph with attributes

G = nx.Graph()

G.add_edge('A', 'B', weight=4)

G.add_edge('A', 'C', weight=2)

G.add_edge('B', 'C', weight=1)

G.add_edge('B', 'D', weight=5)

G.add_edge('C', 'D', weight=8)

G.add_edge('C', 'E', weight=10)

G.add_edge('D', 'E', weight=2)

# Add attributes to nodes

nx.set_node_attributes(G, {'A': {'color': 'red'}, 'B': {'color': 'blue'}, 'C': {'color': 'red'}, 'D': {'color': 'green'}, 'E': {'color': 'blue'}})

# Search nodes by attribute value

attr = 'color'

val = 'red'

matching_nodes = [node for node, attributes in G.nodes(data=True) if attributes.get(attr) == val]

print(f"Nodes with attribute '{attr}' equal to '{val}':", matching_nodes) # Output :

# Nodes with attribute 'color' equal to 'red': ['A', 'C']

# Search nodes by degree

degree_threshold = 2

matching_nodes = [node for node, degree in G.degree if degree >= degree_threshold]

print(f"Nodes with degree greater than or equal to {degree_threshold}:", matching_nodes) # Output :

# Nodes with degree greater than or equal to 2: ['A', 'B', 'C', 'D', 'E']

# Search nodes using custom criteria

def custom_search_criteria(node):

return G.nodes[node]['color'] == 'blue'

matching_nodes = [node for node in G.nodes() if custom_search_criteria(node)]

print("Nodes matching the custom search criteria:", matching_nodes) # Output :

# Nodes matching the custom search criteria: ['B', 'E']

*   After creating the weighted graph, we add attributes to the nodes using the set_node_attributes function. Here, we assign a color attribute to each node. We search nodes by attribute value by iterating over the nodes and their attributes.
*   The matching_nodes which is a list comprehension, filters the nodes based on the specified attribute and value. Next, we search nodes by degree by iterating over the nodes and their degree values. The matching_nodes list comprehension filters the nodes based on the specified degree threshold.
*   Finally, we define a custom search criteria function that checks if a node's color attribute is equal to 'blue'. We search nodes using the custom criteria by iterating over the nodes and applying the custom function. The matching_nodes list comprehension filters the nodes that meet the criteria.

# 9.6 Modification of a graph

The operations of modification on a graph refer to the actions that can be performed to add, remove, or update nodes and edges in the graph. These operations allow us to change the structure and properties of the graph as needed. Here are the common operations of graph modification using Python code with **NetworkX** that demonstrates various modification operations on a graph:

import networkx as nx

# Create a graph

G = nx.Graph()

# Add nodes

G.add_node(1)

G.add_nodes_from([2, 3, 5])

# Add edges

G.add_edge(1, 2)

G.add_edges_from([(2, 3), (3, 1)])

# Print the initial graph

print("Initial Graph:")

print(G.edges()) # Output :

# Initial Graph:

# [(1, 2), (1, 3), (2, 3)]

# Add a new node

G.add_node(4)

# Add a new edge

G.add_edge(1, 4)

# Remove a node

G.remove_node(5)

# Remove an edge

G.remove_edge(2, 3)

# Update node attribute

G.nodes[2]['color'] = 'red'

# Update edge attribute

G.edges[1, 4]['weight'] = 20

# Print the modified graph

print("\nModified Graph:")

print(G.edges()) # Output :

# Modified Graph:

# [(1, 2), (1, 3), (1, 4)]

These modification operations provide flexibility in manipulating the graph to reflect changes in the underlying data or to perform various graph algorithms and analyses.

# **9.7 Use case of graph analysis**

Example 1: Let's consider a real case scenario of analyzing a co-authorship network in academic research. We'll use **NetworkX** to perform various data analysis tasks on the graph. Here's an example:

import networkx as nx

import matplotlib.pyplot as plt

# Create a co-authorship network graph

G = nx.Graph()

# Add nodes (authors)

G.add_node('Author 1')

G.add_node('Author 2')

G.add_node('Author 3')

G.add_node('Author 4')

G.add_node('Author 5')

# Add edges (co-authorships) with weights (number of collaborations)

G.add_edge('Author 1', 'Author 2', weight=3)

G.add_edge('Author 1', 'Author 3', weight=2)

G.add_edge('Author 2', 'Author 3', weight=4)

G.add_edge('Author 2', 'Author 4', weight=1)

G.add_edge('Author 3', 'Author 4', weight=5)

G.add_edge('Author 3', 'Author 5', weight=2)

# Calculate degree centrality

degree_centrality = nx.degree_centrality(G)

print("Degree Centrality:", degree_centrality)

# Calculate clustering coefficient

clustering_coefficient = nx.clustering(G)

print("Clustering Coefficient:", clustering_coefficient)

# Identify important authors using betweenness centrality

betweenness_centrality = nx.betweenness_centrality(G)

important_authors = [author for author, centrality in betweenness_centrality.items() if centrality > 0.1]

print("Important Authors:", important_authors)

# Visualize the co-authorship network

pos = nx.spring_layout(G)

nx.draw_networkx(G, pos, node_color='lightblue', edge_color='gray', with_labels=True)

labels = nx.get_edge_attributes(G, 'weight')

nx.draw_networkx_edge_labels(G, pos, edge_labels=labels)

plt.title("Co-authorship Network Analysis")

plt.show()

*   In this code, we create a co-authorship network graph using NetworkX's undirected graph (Graph). We add nodes to represent authors and edges to represent co-authorships, with weights indicating the number of collaborations between authors.
*   We then perform various data analysis tasks on the graph. We calculate the degree centrality, which measures the relative importance of each author based on the number of collaborations. We compute the clustering coefficient, which indicates the level of clustering or interconnectedness among authors.
*   We also identify important authors based on their betweenness centrality, which quantifies the extent to which an author acts as a bridge or intermediary between other authors.
*   Finally, we visualize the co-authorship network graph using draw_networkx() function. Nodes are colored in light blue, and edges are shown in gray. Edge labels display the number of collaborations between authors.

We can extend this analysis by adding more authors, considering other centrality measures, or exploring different aspects of the co-authorship network.

Example 2: Let's take another example code that performs various data analysis tasks on a road network using **NetworkX**:

import networkx as nx

import matplotlib.pyplot as plt

# Load the road network graph

G = nx.read_shp('road_network.shp')

# Basic Information

print("Number of Nodes:", len(G.nodes))

print("Number of Edges:", len(G.edges))

# Shortest Path Analysis

source = 'A'

target = 'B'

shortest_path = nx.shortest_path(G, source, target)

shortest_path_length = nx.shortest_path_length(G, source, target)

print(f"Shortest Path from {source} to {target}:", shortest_path)

print(f"Shortest Path Length from {source} to {target}:", shortest_path_length)

# Centrality Measures

closeness_centrality = nx.closeness_centrality(G)

betweenness_centrality = nx.betweenness_centrality(G)

degree_centrality = nx.degree_centrality(G)

print("Closeness Centrality:", closeness_centrality)

print("Betweenness Centrality:", betweenness_centrality)

print("Degree Centrality:", degree_centrality)

# Visualization

pos = nx.spring_layout(G)

nx.draw(G, pos, node_size=50, node_color='blue', edge_color='gray')

nx.draw_networkx_labels(G, pos, font_size=8, font_color='white')

plt.title("Road Network")

plt.show()

In this example, we're utilizing the **NetworkX** library to perform data analysis on a road network graph, which represents the spatial connectivity of roads. Here's a breakdown of the analysis performed:

*   Loading the Road Network Graph: We load the road network graph from a shapefile using the nx.read_shp() function. This shapefile contains spatial information such as nodes and edges of the road network.
*   **Basic Information:** We print the number of nodes and edges in the road network graph to understand its size and complexity.
*   Shortest Path Analysis: We specify a source and target node, and then use the nx.shortest_path() and nx.shortest_path_length() functions to find the shortest path between them in the road network. The shortest path represents the optimal route from one location to another, considering the road network connectivity.
*   **Centrality Measures:** We calculate various centrality measures to understand the importance of nodes in the road network. Closeness centrality measures how quickly a node can be reached from other nodes, betweenness centrality measures the extent to which a node lies on the shortest paths between other nodes, and degree centrality measures the number of connections a node has. We print the centrality values for all nodes in the road network.

By performing these analyses, we gain insights into the road network's structure, connectivity, and the most efficient routes between different locations. This information can be valuable for urban planning, transportation optimization, and other geospatial analysis tasks.

# 9.8 Summary

Throughout this chapter, our exploration began with the creation and visualization of graphs, allowing us to depict and understand relationships in a structured manner. We delved into the essential characteristics of graphs, unveiling their fundamental properties.

Traversing graphs were thoroughly explored, presenting us with both Depth-First and Breadth-First Traversal methods. These techniques equipped us to navigate through complex networks efficiently. Moreover, we acquired the skill to determine the shortest path within a graph, a valuable asset in optimizing data traversal.

Our understanding extended to accessing and searching for specific nodes within graphs, honing our ability to retrieve precise information. Modifying graphs demonstrated their dynamic nature, enabling us to adjust and adapt structures to changing scenarios.

Furthermore, we embraced the practical application of graph analysis across various domains, witnessing how these structures enhance our ability to model real-world relationships and scenarios.

Final Reflections and Next Steps

In closing, this book serves as a comprehensive and in-depth guide to mastering fundamental Python data manipulation techniques and programming concepts. Throughout each chapter, you've been exposed to a wealth of insights and hands-on skills that are intended to strengthen you in tackling various programming challenges related to data mastering. The goal of this book has been to equip you with not just theoretical knowledge, but practical examples that you can apply to real-world scenarios.

As you now possess a solid foundation in Python's core data structures, operations, and programming paradigms, it's important to recognize that this is just the beginning of your journey. The field of Python programming is vast and continually evolving, offering an abundance of opportunities for growth and innovation. In this dynamic landscape, your commitment to continuous learning and hands-on application will be the driving forces behind your mastery of these concepts.

Whether you identify as a seasoned programmer, a data analyst seeking to enhance analytical capabilities, or simply a passionate learner eager to expand your coding horizons, the path forward involves embracing new challenges and exploring advanced topics. Consider diving into areas like object-oriented programming, algorithm design, web development frameworks, or data science libraries. By delving into these domains, you'll not only deepen your knowledge but also expand your repertoire of skills to tackle an array of projects.

Always remember that learning is a lifelong journey, and Python's versatility ensures that there's always something new to discover. Don't hesitate to seek out additional resources, online communities, and tutorials that can supplement your learning. Engaging with coding forums, participating in coding challenges, and collaborating on open-source projects are excellent ways to further sharpen your skills.

As you embark on your future coding challenges, whether they involve building complex applications, conducting data analyses, or crafting innovative solutions, I wish you abundant success and boundless creativity. May this book's insights serve as a stepping stone, propelling you toward new heights in your coding journey.

With utmost encouragement,

Younes Hamdani

# Don't miss out!

Click the button below and you can sign up to receive emails whenever Younes Hamdani publishes a new book. There's no charge and no obligation.

[https://books2read.com/r/B-H-TIIU-KUOPC![Sign Me Up](d2d_images/new_release_sign_up_button.png)](https://books2read.com/r/B-H-TIIU-KUOPC)

[https://books2read.com/r/B-H-TIIU-KUOPC](https://books2read.com/r/B-H-TIIU-KUOPC)

![books2read](d2d_images/b2r_image.png)

Connecting independent readers to independent writers.

![Younes Hamdani](d2d_images/ata_image.jpg)

# About the Author

Younes Hamdani is a distinguished computer scientist with a doctoral degree and a keen focus on research in the fields of information systems and Geospatial data. Beyond the academic realm, Younes wears many hats, serving as a proficient software developer, a passionate computer science educator, and a dedicated researcher in the intriguing domains of information systems and Artificial Intelligence applied to databases. With a wealth of knowledge and a penchant for innovation, Younes also lends expertise as a sought-after consultant in these fields.Younes Hamdani is a distinguished computer scientist with a doctoral degree and a keen focus on research in the fields of information systems and Geospatial data. Beyond the academic realm, Younes wears many hats, serving as a proficient software developer, a passionate computer science educator, and a dedicated researcher in the intriguing domains of information systems and Artificial Intelligence applied to databases. With a wealth of knowledge and a penchant for innovation, Younes also lends expertise as a sought-after consultant in these fields.