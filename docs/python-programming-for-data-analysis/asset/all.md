![](images/978-3-030-68952-0_CoverFigure.jpg)

José UnpingcoUniversity of California, San Diego, CA, USAISBN 978-3-030-68951-3e-ISBN 978-3-030-68952-0[https://doi.org/10.1007/978-3-030-68952-0](https://doi.org/10.1007/978-3-030-68952-0)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Switzerland AG

The registered company address is: Gewerbestrasse 11, 6330 Cham, Switzerland

*To Irene, Nicholas, and Daniella, for all their patient support.*

Preface

This book grew out of notes for the ECE143 Programming for Data Analysis class that I have been teaching at the University of California, San Diego, which is a requirement for both graduate and undergraduate degrees in Machine Learning and Data Science. The reader is assumed to have some basic programming knowledge and experience using another language, such as Matlab or Java. The Python idioms and methods we discuss here focus on data analysis, notwithstanding Python’s usage across many other topics. Specifically, because raw data is typically a mess and requires much work to prepare, this text focuses on specific Python language features to facilitate such cleanup, as opposed to only focusing on particular Python modules for this.

As with ECE143, here we discuss why things are the way they are in Python instead of just that they are this way. I have found that providing this kind of context helps students make better engineering design choices in their codes, which is especially helpful for newcomers to both Python and data analysis. The text is sprinkled with little tricks of the trade to make it easier to create readable and maintainable code suitable for use in both production and development.

The text focuses on using the Python language itself effectively and then moves on to key third-party modules. This approach improves effectiveness in different environments, which may or may not have access to such third-party modules. The Numpy numerical array module is covered in depth because it is the foundation of all data science and machine learning in Python. We discuss the Numpy array data structure in detail, especially its memory aspects. Next, we move on to Pandas and develop its many features for effective and fluid data processing. Because data visualization is key to data science and machine learning, third-party modules such as Matplotlib are developed in depth, as well as web-based modules such as Bokeh, Holoviews, Plotly, and Altair.

On the other hand, I would *not* recommend this book to someone with no programming experience at all, but if you can do a little Python already and want to improve by understanding how and why Python works the way it does, then this is a good book for you.

To get the most out of this book, open a Python interpreter and type-along with the many code samples. I worked hard to ensure that all of the given code samples work as advertised.

## Acknowledgements

I would like to acknowledge the help of Brian Granger and Fernando Perez, two of the originators of the Jupyter Notebook, for all their great work, as well as the Python community as a whole, for all their contributions that made this book possible. Hans Petter Langtangen was the author of the Doconce [1] document preparation system that was used to write this text. Thanks to Geoffrey Poore [2] for his work with PythonTeX and LATE X, both key technologies used to produce this book.

References

1.  1.

    H.P. Langtangen, DocOnce markup language. [https://​github.​com/​hplgit/​doconce](https://github.com/hplgit/doconce)

2.  2.

    G.M. Poore, Pythontex: reproducible documents with latex, python, and more. Comput. Sci. Discov. **8**(1), 014010 (2015)

José UnpingcoSan Diego, CA, USAFebruary, 2020© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_1](https://doi.org/10.1007/978-3-030-68952-0_1)

# 1. Basic Programming

José Unpingco^([1](#463775_1_En_1_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsPythonListDictionaryFunctionsAsyncioAsynchronousDecoratorsGenerators

## 1.1 Basic Language

Before we get into the details, it is a good idea to get a high-level orientation to Python. This will improve your decision-making later regarding software development for your own projects, especially as these get bigger and more complex. Python grew out of a language called ABC, which was developed in the Netherlands in the 1980s as an alternative to BASIC to get scientists to utilize microcomputers, which were new at the time. The important impulse was to make non-specialist scientists able to productively utilize these new computers. Indeed, this pragmatic approach continues to this day in Python which is a direct descendent of the ABC language.

There is a saying in Python—*come for the language, stay for the community*. Python is an open source project that is community driven so there is no corporate business entity making top-down decisions for the language. It would seem that such an approach would lead to chaos but Python has benefited over many years from the patient and pragmatic leadership of Guido van Rossum, the originator of the language. Nowadays, there is a separate governance committee that has taken over this role since Guido’s retirement. The open design of the language and the quality of the source code has made it possible for Python to enjoy many contributions from talented developers all over the world over many years, as embodied by the richness of the standard library. Python is also legendary for having a welcoming community for newcomers so it is easy to find help online for getting started with Python.

The pragmatism of the language and the generosity of the community have long made Python a great way to develop web applications. Before the advent of data science and machine learning, upwards of 80% of the Python community were web developers. In the last five years (at the time of this writing), the balance is tilted to an almost even split between web developers and data scientists. This is the reason you find a lot of web protocols and technology in the standard library.

Python is an interpreted language as opposed to a compiled language like C or FORTRAN. Although both cases start with a source code file, the compiler examines the source code end-to-end and produces an executable that is linked to system-specific library files. Once the executable is created, there is no longer any need for the compiler. You can just run the executable on the system. On the other hand, an interpreted language like Python you must always have a running Python process to execute the code. This is because the Python process is an abstraction on the platform it is running on and thus must interpret the instructions in the source code to execute them on the platform. As the intermediary between the source code on the platform, the Python interpreter is responsible for the platform specific issues. The advantage of this is that source code can be run on different platforms as long as there is a working Python interpreter on each platform. This makes Python source codes portable between platforms because the platform specific details are handled by the respective Python interpreters. Portability between platforms was a key advantage of Python, especially in the early days. Going back to compiled languages, because the platform specific details are embedded in the executable, the executable is tied to a specific platform and to those specific libraries that have been linked into the executable. This makes these codes are less portable than Python, but because the compiler is able to link to the specific platform it has the option to exploit platform- specific level optimizations and libraries. Furthermore, the compiler can study the source code file and apply compiler-level optimizations that accelerate the resulting executable. In broad strokes, those are the key differences between interpreted and compiled languages. We will later see that there are many compromises between these two extremes for accelerating Python codes.

It is sometimes said that Python is *slow* as compared to compiled languages, and pursuant to the differences we discussed above, that may be expected, but it is really a question of where the clock starts. If you start the clock to account for developer time, not just code runtime, then Python is clearly faster, just because the development iteration cycle does not require a tedious compile and link step. Furthermore, Python is just simpler to use than compiled languages because so many tricky elements like memory management are handled automatically. Pythons quick turnaround time is a major advantage for product development, which requires rapid iteration. On the other hand, codes that are compute-limited and must run on specialized hardware are not good use-cases for Python. These include solving systems of parallel differential equations simulating large-scale fluid mechanics or other large-scale physics calculations. Note that Python *is* used in such settings but mainly for staging these computations or postprocessing the resulting data.

### 1.1.1 Getting Started

Your primary interface to the Python interpreter is the commandline. You can type in python in your terminal you should see something like the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figa_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figa_HTML.png)

There is a lot of useful information including the version of Python and its provenance. This matters because sometimes the Python interpreter is compiled to allow fast access to certain preferred modules (i.e., math module). We will discuss this more when we talk about Python modules.

### 1.1.2 Reserved Keywords

Although Python will not stop you, do not use these as variable or function names.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figb_HTML.png)nor these neither![../images/463775_1_En_1_Chapter/463775_1_En_1_Figc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figc_HTML.png)

For example, a common mistake is to assign sum=10, not realizing that now the sum( ) Python function is no longer available.

### 1.1.3 Numbers

Python has common-sense number-handling capabilities. The comment character is the hash (#) symbol.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figd_HTML.png)Note that division in Python 2 is integer-division and in Python 3 it is floating point division with the // symbol providing integer-division. Python is *dynamically* typed, so we can do the following assignments without declaring the types of width and height.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fige_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fige_HTML.png)It is best to think of assignments as labeling values in memory. Thus, width is a label for the number 20. This will make more sense later.^([¹](#fn1))Since Python 3.8, the *walrus* assignment operator allows the assignment itself to have the value of the assignee, as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figf_HTML.png)The operator has many other subtle uses and was introduced to improve readability in certain situations. You can also cast among the numeric types in a common-sense way:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figg_HTML.png)

Importantly, Python integers are of arbitrary length and can handle extremely large integers. This is because they are stored as a list of digits internally. This means that they are slower to manipulate than Numpy integers which have fixed bit-lengths, provided that the integer can fit into allocated memory.

**Programming Tip: IPython**

The default Python interpreter is useful and you should be familiar with it but the IPython interpreter^([²](#fn2))is a useful extension that provides features like sophisticated tab-completion and many other conveniences that make it easier to work with Python in the terminal.

### 1.1.4 Complex Numbers

Python has rudimentary support for complex numbers.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figh_HTML.png)

We typically use Numpy for complex numbers, though.

### 1.1.5 Strings

String-handling is very well developed and highly optimized in Python. We just cover the main points here. First, single or double quotes define a string and there is no precedence relationship between single and double quotes.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figi_HTML.png)Python strings have C-style escape characters for newlinewsnewlines, tabs, etc. String literals defined this way are by default encoded using UTF-8 instead of ASCII, as in Python 2\. The triple single (’) or triple double quote (") denotes a block with embedded newlines or other quotes. This is particularly important for function documentation docstrings that we will discussed later.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figj_HTML.png)Strings can be controlled with a character before the single or double quote. For example, see the comments (#) below for each step,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figk_HTML.png)Note that a f-string evaluates (i.e., *interpolates*) the Python variables in the current scope,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figl_HTML.png)Beware that an f-string is not resolved until run-time because it has to resolve the embedded variables. This means that you *cannot* use f-strings as docstrings. Importantly, Python strings are *immutable* which means that once a string is created, it *cannot* be changed in-place. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figm_HTML.png)

This means you have to create new strings to make this kind of change.

Strings vs BytesIn Python 3, the default string encoding for string literals is UTF-8. The main thing to keep in mind is that bytes and strings are now distinct objects, as opposed to both deriving from basestring in Python 2\. For example, given the following unicode string,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fign_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fign_HTML.png)Note the distinction between bytes and strings. We can convert bytes to strings using decode,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figo_HTML.png)An important consequence is that you cannot append strings and bytes as in the following: u"hello"+b"goodbye". This used to work fine in Python 2 because bytes would automatically be decoded using ASCII, but this no longer works in Python 3\. To get this behavior, you have to explicitly decode/encode. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figp_HTML.png)Slicing StringsPython is a zero-indexed language (like C). The colon (:) character denotes .![../images/463775_1_En_1_Chapter/463775_1_En_1_Figq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figq_HTML.png)String OperationsSome basic numerical operations work with strings.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figr_HTML.png)Python has a built-in and very powerful regular expression module (re) for string manipulations. String substitution creates new strings.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figs_HTML.png)Formatting StringsThere are *so* many ways to format strings in Python, but here is the simplest that follows C-language sprintf conventions in conjunction with the modulo operator % .![../images/463775_1_En_1_Chapter/463775_1_En_1_Figt_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figt_HTML.png)Alternatively, you can just join them using +,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figu_HTML.png)You can format using dictionaries as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figv_HTML.png)You can use the format method on the string,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figw_HTML.png)The advantage of format is you can reuse the placeholders as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figx_HTML.png)

And also the f-string method we discussed above.

**Programming Tip: Python 2 Strings**

In Python 2, the default string encoding was 7-bit ASCII. There was no distinction between bytes and strings. For example, you could read from a binary-encoded JPG file as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figy_HTML.png)

This works fine in Python 2 but throws a UnicodeDecodeError error in Python 3\. To fix this in Python 3, you have to read using the rb binary mode instead of just the r file mode.

Basic Data Structures

Python provides many powerful data structures. The two most powerful and fundamental are the list and dictionary. Data structures and algorithms go hand-in-hand. If you do not understand data structures, then you cannot effectively write algorithms and vice versa. Fundamentally, data structures provide guarantees to the programmer that will be fulfilled if the data structures are used in the agreed-upon manner. These guarantees are known as the *invariants* for the data structure.

ListsThe list is an order-preserving general container that implements the *sequence* data structure. The invariant for the list is that indexing a non-empty list will always give you the next valid element in *order*. Indeed, the list is Python’s primary ordered data structure. This means that if you have a problem where order is important, then you should be thinking about the list data structure. This will make sense with following examples.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figz_HTML.png) ![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaa_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaa_HTML.png)

**Programming Tip: Sorting Lists**

The built-in function sorted sorts lists,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figab_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figab_HTML.png)Lists can also be sorted in-place using the sort( ) list method,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figac_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figac_HTML.png)

Both of these use the powerful Timsort algorithm. Later, we will see more variations and uses for these sorting functions.

Now that we have a feel for how to index and use lists, let us talk about the invariant that it provides: as long as you index a list within its bounds, it provides the next ordered element of the list. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figad_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figad_HTML.png)Notice that the list data structure filled in the gap after removing 10. This is extra work that the list data structure did for you without explicitly programming. Also, list elements are accessible via integer indices and integers have a natural ordering and thus so does the list. The work of maintaining the invariant does not come for free, however. Consider the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figae_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figae_HTML.png)

Seem harmless? Sure, for small lists, but not so for large lists. This is because to maintain the invariant the list has to scoot (i.e., memory copy) the remaining elements over to the right to accommodate the new element added at the beginning. Over a large list with millions of elements and in a loop, this can take a substantial amount of time. This is why the default append( ) and pop( ) list methods work at the tail end of the list, where there is no need to scoot items to the right.

TuplesTuples are another general purpose sequential container in Python, very similar to lists, but these are *immutable*. Tuples are delimited by commas (parentheses are grouping symbols). Here are some examples,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaf_HTML.png)

It may seem redundant to have tuples which behave in terms of their indexing like lists, but the key difference is that tuples are immutable, as the last line above shows. The key advantage of immutability is that it comes with less overhead for Python memory management. In this sense, they are lighter weight and provide stability for codes that pass tuples around. Later, we will see this for function signatures, which is where the major advantages of tuples arise.

**Programming Tip: Understanding List Memory**

Python’s id function shows an integer corresponding to the internal reference for a given variable. Earlier, we suggested considering variable assignment as labeling because internally Python works with a variable’s id, not its variable name/label.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figag_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figag_HTML.png)This is more consequential for mutable data structures like lists. Consider the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figah_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figah_HTML.png)Because x and y are merely two labels for the same underlying list, changes to one of the labels affects *both* lists. Python is inherently stingy about allocating new memory so if you want to have two different lists with the same content, you can force a copy as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figai_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figai_HTML.png)Tuple UnpackingTuples unpack assignments in order as follows:,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaj_HTML.png)Python 3 can unpack tuples in chunks using the * operator,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figak_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figak_HTML.png)Note how the z variable collected the remaining items in the assignment. You can also change the order of the chunking,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figal_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figal_HTML.png)

This unpacking is sometimes called *de-structuring*, or *splat*, in case you read this term elsewhere.

DictionariesPython dictionaries are central to Python because many other elements (e.g., functions, classes) are built around them. Effectively programming Python *means* using dictionaries effectively. Dictionaries are general containers that implement the *mapping* data structure, which is sometimes called a hash table or associative array. Dictionaries require a key/value pair, which maps the key to the value.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figam_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figam_HTML.png)The curly braces and the colon make the dictionary. To retrieve the value from the x dictionary, you must index it with the key as shown,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figan_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figan_HTML.png)Let us get started with some basic syntax.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figao_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figao_HTML.png)Dictionaries can also be created with the dict built-in function,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figap_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figap_HTML.png)

As generalized containers, dictionaries can contain other dictionaries or lists or other Python types.

**Programming Tip: Unions of Dictionaries**

What if you want to create a union of dictionaries in one- line?![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaq_HTML.png)

Pretty slick.

The invariant that the dictionary provides is that as long as you provide a valid key, then it will always retrieve the corresponding value; or, in the case of assignment, store the value reliably. Recall that lists are *ordered* data structures in the sense that when elements are indexed, the next element can be found by a relative offset from the prior one. This means that these elements are laid out contiguously in memory. Dictionaries do *not* have this property because they will put values wherever they can find memory, contiguous or not. This is because dictionaries do not rely upon relative offsets for indexing, they rely instead on a hash function. Consider the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figar_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figar_HTML.png)Indexing both variables looks notationally the same in both cases, but the process is different. When given a key, the dictionary computes a hash function and the stores the value at a memory location based upon the hash function. What is a hash function? A hash function takes an input and is designed to return, with very high probability, a value that is unique to the key. In particular, this means that two keys cannot have the same hash, or, equivalently, cannot store different values in the same memory location. Here are two keys which are almost identical, but have very different hashes.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figas_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figas_HTML.png)

All this is with respect to probability, though. Because memory is finite, it could happen that the hash function produces values that are the same. This is known as a *hash collision* and Python implements fallback algorithms to handle this case. Nonetheless, as memory becomes scarce, especially on a small platform, the struggle to find suitable blocks of memory can be noticeable if your code uses many large dictionaries.

As we discussed before, inserting/removing elements from the middle of a list causes extra memory movement as the list maintains its invariant but this does *not* happen for dictionaries. This means that elements can be added or removed without any extra memory overhead beyond the cost of computing the hash function (i.e., constant-time lookup). Thus, dictionaries are ideal for codes that do *not* need ordering. Note that since Python 3.6+, dictionaries are *ordered* in the sense of the order in which items were inserted to the dictionary. In Python 2.7, this was known as collections.OrderedDict but has since become the default in Python 3.6+.

Now that we have a good idea of how dictionaries work, consider the inputs to the hash function: the keys. We have mainly used integers and strings for keys, but any immutable type can also be used, such as a tuple,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figat_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figat_HTML.png)However, if you try to use a mutable type as a key,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figau_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figau_HTML.png)

Let us think about why this happens. Remember that the hash function guarantees that when given a key it will always be able to retrieve the value. Suppose that it *were* possible use mutable keys in dictionaries. In the above code, we would have hash( a) ->132334, as an example, and let us suppose the 10 value is inserted in that memory slot. Later in the code, we could change the contents of a as in a[0]=3. Now, because the hash function is guaranteed to produce different outputs for different inputs, the hash function output would be *different* from 132334 and thus the dictionary could not retrieve the corresponding value, which would violate its invariant. Thus we have arrived at a contradiction that explains why dictionary keys must be immutable.

SetsPython provides mathematical sets and corresponding operations with the set( ) data structure, which are basically dictionaries without values.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figav_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figav_HTML.png)Note that since Python 3.6+, keys can be used as set objects, as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaw_HTML.png)This also works for dictionary items if the values are hashable,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figax_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figax_HTML.png)Once you create a set, you can add individual elements or remove them as follows:,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figay_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figay_HTML.png)Remember sets are not ordered and you cannot directly index any of the constituent items. Also, the subset( ) method is for a *proper* subset not a partial subset. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figaz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figaz_HTML.png)And likewise for issuperset. Sets are optimal for fast lookups in Python, as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figba_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figba_HTML.png)

which works *really* fast, even for large sets.

### 1.1.6 Loops and Conditionals

There are two primary looping constructs in Python: the for loop and the while loop. The syntax of the for loop is straightforward:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbb_HTML.png)Note the colon character at the end. This is your hint that the next line should be indented. In Python, blocks are denoted by whitespace indentation (four spaces is recommended) which makes the code more readable anyway. The for loop iterates over items that provided by the iterator, which is the range( 3) list in the above example. Python abstracts the idea of iterable out of the looping construction so that some Python objects are iterable all by themselves and are just waiting for an iteration provider like a for or while loop to get them going. Interestingly, Python has an else clause, which is used to determine whether or not the loop exited with a break^([³](#fn3))or not.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbc_HTML.png)

The else block is only executed when the loop terminates without breaking.

The while loop has a similar straightforward construct:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbd_HTML.png)

This also has a corresponding optional else block. Again, note that the presence of the colon character hints at indenting the following line. The while loop will continue until the boolean expression (i.e., i<10) evaluates False. Let us consider boolean and membership in Python.

Logic and MembershipPython is a *truthy* language in the sense that things are true except for the following:

*   None

*   False

*   zero of any numeric type, for example, 0, 0L, 0.0, 0j.

*   any empty sequence, for example, ’’, ( ) , [].

*   any empty mapping, for example, {}.

*   instances of user-defined classes, if the class defines a __nonzero__() or __len__() method, when that method returns the integer zero or bool value False.

Let us try some examples,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbe_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbe_HTML.png)Python is syntactically clean about numeric intervals!![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbf_HTML.png)You can use disjunctions (or), negations (not), and conjunctions (and) also.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbg_HTML.png)Use grouping parentheses for readability. You can use logic across iterables as in the following:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbh_HTML.png)Do not use relative comparison for Python strings (i.e., ’a’<’b’) which is obtuse to read. Use string matching operations instead (i.e., ==). Membership testing uses the in keyword.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbi_HTML.png)If you are testing membership across millions of elements it is *much* faster to use set( ) instead of list. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbj_HTML.png)The is keyword is stronger than equality, because it checks if two objects are the *same*.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbk_HTML.png)However, is checks the id of each of the items:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbl_HTML.png)

By virtue of this, the following idioms are common: x is True, x is None. Note that None is Python’s singleton.

ConditionalsNow that we understand boolean expressions, we can build conditional statements using if.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbm_HTML.png)There is an else and elif, but no switch statement.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbn_HTML.png)There is a rare one-liner for conditionals![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbo_HTML.png)List ComprehensionsCollecting items over a loop is so common that it is its own idiom in Python. That is,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbp_HTML.png)This can be abbreviated as a list comprehension.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbq_HTML.png)Conditional elements can be embedded in the list comprehension.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbr_HTML.png)which is equivalent to the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbs_HTML.png)These comprehensions also work with dictionaries and sets.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbt_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbt_HTML.png)

### 1.1.7 Functions

There are two common ways to define functions. You can use the def keyword as in the following:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbu_HTML.png)Note that you need a return statement and the trailing parenthesis to invoke the function. Without the return statement, the functions returns the None singleton. Functions are first-class objects.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbv_HTML.png)In the early days of Python, this was a key feature because otherwise only pointers to functions could be passed around and those required special handling. Practically speaking, firsts-class objects can be manipulated like any other Python object—they can be put in containers and passed around without any special handling. Naturally, we want to supply arguments to our functions. There are two kinds of function arguments *positional* and *keyword*.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbw_HTML.png)Positional arguments can be specified with their names,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbx_HTML.png)The variables x and y can be specified by their position as follows:,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figby_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figby_HTML.png)These can also be specified using the names instead of the positions as follows:,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figbz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figbz_HTML.png)Keyword arguments allow you to specify defaults.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figca_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figca_HTML.png)You can have multiple specified defaults,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcb_HTML.png)**Programming Tip: Documenting Functions**

Whenever possible, provide meaningful variable names and defaults for your functions along with documentation strings. This makes your code easy to navigate, understand, and use.

Python makes it easy to include documentation for your functions using *docstrings*. Thise makes the help function more useful for functions.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcc_HTML.png)

Thus, by using meaningful argument and function names and including basic documentation in the docstrings, you can *greatly* improve the usability of your Python functions. Also, it is recommended to make function names verb-like (e.g., get_this, compute_field).

In addition to using the def statement, you can also create one-line functions using lambda. These are sometimes called *anonymous* functions.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcd_HTML.png)As first-class objects, functions can be put into lists just like any other Python object,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figce_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figce_HTML.png)So far, we have not made good use of tuple, but these data structures become very powerful when used with functions. This is because they allow you to separate the function arguments from the function itself. This means you can pass them around and build function arguments and then later execute them with one or more functions. Consider the following function,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcf_HTML.png)The star notation in front of the tuple unpacks the tuple into the function signature. We have already seen this kind of unpacking assignment with tuples.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcg_HTML.png)This is the same behavior for unpacking into the function signature. The double asterisk notation does the corresponding unpacking for keyword arguments,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figch_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figch_HTML.png)You can use both at the same time:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figci_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figci_HTML.png)Function Variable ScopingVariables within functions or subfunctions are local to that respective scope. Global variables require special handling if they are going to be changed inside the function body.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcj_HTML.png)Function Keyword FilteringUsing **kwds at the end allows a function to disregard unused keywords while filtering out (using the function signature) the keyword inputs that it *does* use.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figck_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figck_HTML.png)This means you can call any of these with an unspecified keyword as in![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcl_HTML.png)

and the zeta_variable will be passed through unused because no function uses it. Thus, you can inject some other function in the calling sequence that *does* use this variable, without having to change the call signatures of any of the other functions. Using keyword arguments this way is very common when using Python to wrap other codes.

Because this is such an awesome and useful Python feature, here is another example where we can trace how each of the function signatures is satisfied and the rest of the keyword arguments are passed through.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcm_HTML.png)Then,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcn_HTML.png)

Notice how the function signatures of each of the functions are satisfied and the rest of the keyword arguments are passed through.

Python 3 has the ability to force users to supply keywords arguments using the * symbol in the function signature,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figco_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figco_HTML.png)Then,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcp_HTML.png)Using *args and **kwargs provides a general interface function arguments but these do *not* play nicely with integrated code development tools because the variable introspection does not work for these function signatures. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcq_HTML.png)

This leaves it up to the function to process the arguments, which makes for an unclear function signature. You should *avoid* this whenever possible.

Functional Programming IdiomsAlthough not a *real* functional programming language like Haskell, Python has useful functional idioms. These idioms become important in parallel computing frameworks like PySpark.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcr_HTML.png)This applies the given (lambda) function to each of the iterables in range( 10) but you have to convert it to a list to get the output.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcs_HTML.png)This gives the same output as the corresponding list comprehension,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figct_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figct_HTML.png)There is also a reduce function,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcu_HTML.png)Pay attention to the recursive problem that functools.reduce solves because functools.reduce is super-fast in Python. For example, the least common multiple algorithm can be effectively implemented using functools.reduce, as shown:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcv_HTML.png)**Programming Tip: Beware Default Containers in Functions**![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcw_HTML.png)Unspecified arguments are usually handled with None in the function signature,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcx_HTML.png)

The logic of the code resolves the missing items.

Function Deep DiveLet us see how Python constructs the function object with an example:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcy_HTML.png)The __code__ attribute of the foo function contains the internals of the function. For example, foo.__code__.co_argcount show the number of arguments for the foo function.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figcz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figcz_HTML.png)The co_varnames attribute gives the name of the argument as a tuple of strings,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figda_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figda_HTML.png)Local variables are also contained in the function object.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdb_HTML.png)Recall that functions can also use *args for arbitrary inputs not specified at the time of function definition.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdc_HTML.png)The argument count did not increase because *args is handled with the co_flags attribute of the function object. This is a bitmask that indicates other aspects of the function object.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdd_HTML.png)

Note that the third bit (i.e., 2ˆ2 coefficient) is 1 which indicates that the function signature contains a *args entry. In hexadecimal, the 0x01 mask corresponds to co_optimized (use fast locals), 0x02 to co_newlocals (new dictionary for code block), 0x04 to co_varags (has *args), 0x08 to co_varkeywords (has **kwds in function signature), 0x10 to co_nested (nested function scope), and finally 0x20 to co_generator (function is a generator).

The dis module can help unpack the function object.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figde_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figde_HTML.png)Note that constants are *not* compiled into byte-code, but are stored in the function object and then referenced later in the byte-code. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdf_HTML.png)where the None singleton is always available here for use in the function. Now, we can examine the byte-code in the co_code attribute in more detail using dis.dis![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdg_HTML.png)where LOAD_CONST takes the constants previously stored in the function and LOAD_FAST means use a local variable and the rest are self-explanatory. Functions store default values in the __defaults__ tuple. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdh_HTML.png)The scoping rules for functions follow the order Local, Enclosing (i.e., closure), Global, Built-ins (LEGB). In the function body, when Python encounters a variable, it first checks to see if it is a local variable (co_varnames)) and then checks for the rest if it is not. Here is an interesting example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdi_HTML.png)Why is this? Let us look at the function internals:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdj_HTML.png)

When Python tries to resolve x, it checks to see if it is a local variable, and it is because it shows up in co_varnames, but there has been no assignment to it and therefore generates the UnboundLocalError.

Enclosing for function scoping is more involved. Consider the following code,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdk_HTML.png)We saw this error above. Let us examine the function object,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdl_HTML.png)This means that the inner function thinks these variables are local to it when they actually exist in the enclosing function scope. We can fix this with the nonlocal keyword.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdm_HTML.png)If you go back and check the co_varnames attribute, you will see that it is empty. The co_freevars in the inner function contains the info for the nonlocal variables,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdn_HTML.png)so that the inner function knows what these are in the enclosing scope. The outer function also knows which variables are being used in the embedded function via the co_cellvars attribute.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdo_HTML.png)

Thus this enclosing relationship goes both ways.

Function Stack FramesNested Python functions are put on a stack. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdp_HTML.png)

So when goo is called, it calls foo so that foo is on top of goo in the stack. The *stack frame* is the data structure that maintains program scope and information about the state of the execution. Thus, in this example, there are two frames for each function with foo on the topmost level of the stack.

We can inspect the internal execution state via the stack frame using the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdq_HTML.png)

where depth is the number of calls below the top of the stack and 0 corresponds to the current frame. Frames contain local variables (frame.f_locals) in the current scope and global variables (frame.f_globals) in the current module. Note that local and global variables can also be accessed using the locals( ) and globals( ) built-in functions. The frame object also has the f_lineno (current line number), f_trace (tracing function), and f_back (reference to prior frame) attributes. During an unhandled exception, Python navigates backwards to display the stack frames using f_back. It is important to delete the frame object otherwise there is the danger of creating a reference cycle.

The stack frame also contains frame.f_code which is executable byte-code. This is different from the function object because it does not contain the same references to the global execution environment. For example, a code object can be created using the compile built-in.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdr_HTML.png)

Note that eval evaluates the expression for the code object. The code object contains the co_filename (filename where created), co_name (name of function/module), co_varnames (names of variables), and co_code (compiled byte-code) attributes.

**Programming Tip: Asserts in Functions**

Writing clean and reusable functions is fundamental to effective Python programming. The easiest way to vastly improve your functions’ reliability and reusability is sprinkle assert statements into your code. These statements raise an AssertionError if False and provide a good way to ensure that your function is behaving as expected. Consider the following example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figds_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figds_HTML.png)If the intention of the function is work with numerical inputs, then the foo( ’x’) slipped right through, but is still valid Python. This is called *fail-through* and is the most insidious byproduct of dynamic typing. A quick way to fix this is to assert the input as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdt_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdt_HTML.png)

Now, the function is restricted to work with integer inputs and will raise AssertionError otherwise. Beyond checking types, assert statements can ensure the business logic of your functions by checking that intermediate computations are always positive, add up to one, or whatever. Also, there is a command line switch on python that will allow you to turn off assert statements, if need be; but your assert statements should not be excessively complicated, but rather should provide a fallback position for unexpected usages. Think of assert statements and pre-placement of debugger breakpoints that you can use later.

Clear and expressive functions are the hallmark of solid Python programming. Using variable and function names that are clear, with corresponding detailed docstrings means that users of your functions (including later versions of yourself) will thank you. A good general rule of thumb is that your docstring should be *longer* than the body of your function. If not, then break up your function into smaller chunks. For examples of outstanding Python code, check out the networkx ^([⁴](#fn4))project.

Lazy Evaluation and Function SignaturesConsider the following function,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdu_HTML.png)Note that the interpreter does not complain when you define this function even though the variable a is not defined. It will only complain when you try to run the function. This is because Python functions are lazy evaluated, which means that the function bodies are only processed when called. Thus, the function does not know about the missing a variable until it tries to look it up in the namespace. Although the function bodies are lazy evaluated, the function signature is eagerly evaluated. Consider the following experiment,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdv_HTML.png)

Note that the foo was not called but report( ) was because it appears in the function signature of foo.

### 1.1.8 File Input/Output

It is straightforward to read and write files using Python. The same pattern applies when writing to other objects, like sockets. The following is the traditional way to get file I/O in Python.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdw_HTML.png)Once you have the file handle, you can use methods like seek( ) to move the pointer around in the file. Instead of having to explicitly close the file, the with statement handles this automatically,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdx_HTML.png)

The main advantage is that the file will automatically be closed at the end of the block, which means you do not have to remember to close it later using f.close. Briefly, when the with block is entered, Python runs the f.__enter__ method to open the file and then at the end of the block runs the f.__exit__ method. The with statement works with other conformable objects that respect this protocol and with context managers.^([⁵](#fn5))

Note that for writing non-text files, you should use the rb read-binary and wb write-binary equivalents of the above. You can also specify a file encoding with the open function.

**Programming Tip: Other I/O Modules**

Python has many tools for handling file I/O at different levels of granularity. The struct module is good for pure binary reading and writing. The mmap module is useful for bypassing the filesystem and using virtual memory for fast file access. The StringIO module allows read and write of strings as files.

Serialization: Saving Complex objects

Serialization means packing Python objects to be shipped between separate Python processes or separate computers, say, through a network socket. The multiplatform nature of Python means that one cannot be assured that the low-level attributes of Python objects (say, between platform types or Python versions) will remain consistent.

For the vast majority of situations, the following will work.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdy_HTML.png)

**Programming Tip: Serialization via Sockets**

You can also serialize strings and transport them with intermediate file creation, using sockets, or some other protocol.

Pickling a FunctionThe internal state of a function and how it is hooked into the Python process in which it was created makes it tricky to pickle functions. As with everything in Python, there are ways around this, depending on your use-case. One idea is to use the marshal module to dump the function object in a binary format, write it to a file, and then reconstruct it on the other end using types.FunctionType. The downside of this technique is that it may not be compatible across different major Python versions, even if they are all CPython implementations.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figdz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figdz_HTML.png)Then in the remote process (after transferring code_string):![../images/463775_1_En_1_Chapter/463775_1_En_1_Figea_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figea_HTML.png)

**Programming Tip: Dill Pickles**

The dill module can pickle functions and handle all these complications. However, import dill hijacks *all* pickling from that point forward. For more fine-grained control of serialization using dill without this hijacking, do dill.extend( False) after importing dill.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeb_HTML.png)

### 1.1.9 Dealing with Errors

This is where Python really shines. The approach is to ask for forgiveness rather than permission. This is the basic template.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figec_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figec_HTML.png)

The above except block will capture and process any kind of exception that is thrown in the try block. Python provides a long list of built-in exceptions that you can catch and the ability to create your own exceptions, if needed. In addition to catching exceptions, you can raise your own exception using the raise statement. There is also an assert statement that can throw exceptions if certain statements are not True upon assertion (more on this later).

The following are some examples of the exception handling powers of Python.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figed_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figed_HTML.png)Exceptions can be very specific,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figee_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figee_HTML.png)The exceptions that are caught change the code flow,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figef_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figef_HTML.png)The order of the exceptions in the try block matters,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeg_HTML.png)Blocks can be nested but if these get more than two layers deep, it bodes poorly for the code overall.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeh_HTML.png)The finally clause always runs.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figei_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figei_HTML.png)Exceptions can be grouped in tuples,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figej_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figej_HTML.png)Although you can catch *any* exception with an unqualified except line, that would not tell you what exception was thrown, but you can use Exception to reveal that.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figek_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figek_HTML.png)**Programming Tip: Using Exceptions to Control Function Recursion**As discussed previously, nested function calls result in more stack frames which eventually hits a recursion limit. For example, the following recursive function will eventually fail with large enough n.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figel_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figel_HTML.png)Python exceptions can be used to stop additional frames piling on the stack. The following Recurse is a subclass of Exception and does little more than save the arguments. The recurse function importantly raises the Recurse exception which stops growing the stack when called. The purpose of these two definitions is to create the tail_recursive decorator within which the real work occurs. The decorator returns a function that embeds an infinite while-loop that can exit only when the so-decorated function terminates without triggering an additional recursive step. Otherwise, the input arguments to the decorated function are passed on and the input arguments actually hold the intermediate values of the recursive calculation. This technique bypasses the built-in Python recursion limit and will work as a decorator for *any* recursive function that uses input arguments to store intermediate values.^([⁶](#fn6))![../images/463775_1_En_1_Chapter/463775_1_En_1_Figem_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figem_HTML.png)

### 1.1.10 Power Python Features to Master

Using these Python built-ins indicates maturity in your Python coding skills.

The zip FunctionPython has a built-in zip function that can combine iterables pair-wise.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figen_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figen_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeo_HTML.png)The slick part is reversing this operation using the * operation,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figep_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figep_HTML.png)When combined with dict, zip provides a powerful way to build Python dictionaries,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeq_HTML.png)The max FunctionThe max function takes the maximum of a sequence.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figer_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figer_HTML.png)If the items in the sequence are tuples, then the *first* item in the tuple is used for the ranking![../images/463775_1_En_1_Chapter/463775_1_En_1_Figes_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figes_HTML.png)This function takes a key argument that controls how the items in the sequence are evaluated. For example, we can rank based on the second element in the tuple,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figet_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figet_HTML.png)

The key argument also works with the min and sorted functions.

The with StatementSet up a context for subsequent code![../images/463775_1_En_1_Chapter/463775_1_En_1_Figeu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figeu_HTML.png)Most commonly, with statements are used with files:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figev_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figev_HTML.png)This is the better way to open close files that makes it harder to forget to close the files when you are done.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figew_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figew_HTML.png)contextlib for Fast Context ConstructionThe contextlib module makes it very easy to quickly create context managers.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figex_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figex_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Figey_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figey_HTML.png)Python Memory ManagementEarlier, we used the id function to get the unique identifier of each Python object. In the CPython implementation, this is actually the memory location of the object. Any object in Python has a *reference counter* that keeps track of the labels that point to it. We saw this earlier in our discussion of lists with different labels (i.e., variable names). When there are no more labels pointing to a given object, then the memory for that object is released. This works fine except for container objects that can generate cyclical references. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figez_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figez_HTML.png)In this situation, the reference counter will never count down to zero and be released. To defend this, Python implements a garbage collector, which periodically stops the main thread of execution in order to find and remove any such references. The following code uses the powerful ctypes module to get direct access to the reference counter field in the C-structure in object.h for CPython.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfa_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfa_HTML.png)Let us return to our example and see the number of references that point to the list labeled x.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfb_HTML.png)Now, after we create the circular reference,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfc_HTML.png)Even deleting x does not help,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfd_HTML.png)We can force the garbage collector to work with the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfe_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfe_HTML.png)

So we can finally get rid of that x list. Importantly, you should *not* have to manually fire the garbage collector because Python decides when to do that efficiently. A key aspect of these algorithms is whether or not the container is mutable. Thus, from a garbage collection standpoint, it is better to use tuples instead of lists because tuples do not have to be policed by the garbage collector like regular lists do.

### 1.1.11 Generators

Generators provide just-in-time memory-efficient containers.

*   Produces a stream of on-demand values

*   Only executes on next( )

*   The yield( ) function produces a value, but saves the function’s state for later

*   Usable exactly once (i.e., not re-usable after used the first time)

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figff_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figff_HTML.png)Emptying the generator raises the StopIteration exception. What is happening in the next block?![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfg_HTML.png)The problem is that the generator is not saved to a variable wherein the current state of the generator can be stored. Thus, the above code creates a *new* generator at every line, which starts the iteration at the beginning for each line. You can also iterate on these directly:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfh_HTML.png)Generators maintain an internal state that can be returned to after the yield. This means that generators can pick up where they left off.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfi_HTML.png)Generators can implement algorithms that have infinite loops.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfj_HTML.png)You can also send( ) to an existing generator by putting the yield on the right side of the equal sign,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfk_HTML.png)These can be daisy-chained also:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfl_HTML.png)Generators can also be created as list comprehensions by changing the bracket notation to parentheses.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfm_HTML.png)Now, x is a generator. The itertools module is key to using generators effectively. For example, we can clone generators,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfn_HTML.png)This delayed execution method becomes particularly useful when working with large data sets.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfo_HTML.png)

Note that y is also a generator and that nothing has been computed yet. You can also map functions onto sequences using it.starmap.

Yielding from GeneratorsThe following idiom is common to iterate over a generator,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfp_HTML.png)Then you can feed the generator x into foo,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfq_HTML.png)With yield from, this can be done in one line![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfr_HTML.png)Then,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfs_HTML.png)

There is much more that yield from can do, however. Suppose we have a generator/coroutine that receives data.

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figft_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figft_HTML.png)Let us see how this works,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfu_HTML.png)What if you have a composition of functions and you wanted to pass sent values down into the embedded coroutine?![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfv_HTML.png)Then, we could do something like this,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfw_HTML.png)Note how the sent values pass directly through to the embedded coroutine. For fun, we can wrap this twice,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfx_HTML.png)Now that we know how that works, the wrapper can be abbreviated as the following![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfy_HTML.png)and everything would work the same (try it!). Additionally, this automatically handles embedded errors with the same transparency. A useful example is the case where you want to flatten a list of embedded containers like![../images/463775_1_En_1_Chapter/463775_1_En_1_Figfz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figfz_HTML.png)There is another syntax that is used for generators that makes it possible to simultaneously send/receive. One obvious problem with our previous accumulate function is that you do not receive the accumulated value. That is remedied by changing one line of the previous code,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figga_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figga_HTML.png)Then, we can do,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgb_HTML.png)Note that it returned zero.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgc_HTML.png)

### 1.1.12 Decorators

Decorators are functions that make functions out of functions. It sounds redundant, but turns out to be very useful for combining disparate concepts. In the code below, notice that the input to my_decorator is a function. Because we do not know the input arguments for that function, we have to pass them through into the new_function that is defined in the body using args and kwargs. Then, within the new_function, we explicitly call the input function fn and pass in those arguments. The most important line is the last line where we return the function defined within the body of my_decorator. Because that function includes the explicit call to fn, it replicates the functionality of fn, but we are free to do other tasks within the body of new_function.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgd_HTML.png)In the output above, notice that goo faithfully reproduces goo but with the extra output we put into the body of new_function. The important idea is that whatever the new functionality we built into the decorator, it should be *orthogonal* to the business logic of the input function. Otherwise, the identity of the input function gets mixed into the decorator, which becomes hard to debug and understand later. The following log_arguments decorator is a good example of this principle. Suppose we want to monitor a function’s input arguments. The log_arguments decorator additionally prints out the input arguments to the input function but does *not* interfere with the business logic of that underlying function.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figge_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figge_HTML.png)You can stack a decorator on top of a function definition using the @ syntax. The advantage is that you can keep the original function name, which means that downstream users do not have to keep track of another decorated version of the function.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgf_HTML.png)

Decorators are very useful for caches, which avoid re-computing expensive function values,

![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgg_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgh_HTML.png)

The simple_cache decorator runs the input function but then stores each output in the cache dictionary with keys corresponding to function inputs. Then, if the function is called again with the same input, the corresponding function value is *not* re-computed, but is instead retrieved from cache, which can be very efficient if the input function takes a long time to compute. This pattern is so common it is now in functools.lru_cache in the Python standard library.

**Programming Tip: Modules of Decorators**

Some Python modules are distributed as decorators (e.g., the click module for creating commandline interfaces) to make it easy to bolt-on new functionality without changing the source code. The idea is whatever the new functionality that the decorator provides, it should be distinct from the business logic of the function that is being decorated. This *separates the concerns* between the decorator and the decorated function.

Decorators are also useful for executing certain functions in threads. Recall that a thread is a set of instructions that the CPU can run separately from the parent process. The following decorator wraps a function to run in a separate thread.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgi_HTML.png)The wrap function from the functools module fixes the function signature. This decorator is useful when you have a small side-job (like a notification) that you want to run out of the main thread of execution. Let us write a simple function that does some fake *work*.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgj_HTML.png)Consider the following code block:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgk_HTML.png)Using the decorator, we can make asynchronous versions of this function:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgl_HTML.png)And with the same block of statements above, we obtain the following sequence of printed outputs:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgm_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgn_HTML.png)

Notice that the last print statement in the block actually executed *before* the individual functions were completed. That is because the main thread of execution handles those print statements while the separate threads are sleeping for different amounts of time. In other words, in the first example the last statement is *blocked* by the previous statements and has to wait for them to finish before it can do the final print. In the second case, there is no blocking so it can get to the last statement right away while the other work goes on in separate threads.

Another common use of decorators is to create *closures*. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgo_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgo_HTML.png)

In this case, note that the embedded goo function requires a parameter a that is not defined in its function signature. Thus, the foo function manufactures different versions of the embedded goo function as shown. For example, suppose you have many users with different certificates to access data that are accessible via goo. Then foo can close the certificates over goo so that every user effectively has her own version of the goo function with the corresponding embedded certificate. This simplifies the code because the business logic and function signature of goo need not change and the certificate will automatically disappear when goo goes out of scope.

**Programming Tip: Python Threads**

Threads in Python are primarily used for making applications responsive. For example, if you have a GUI with lots of buttons and you want the application to react to each button as it is clicked, even though the application itself is busy rendering the display, then threads are the right tool. As another example, suppose you are downloading files from multiple websites, then doing each website using a separate thread makes sense because the availability of the content on each of the sites will vary. This is something you would not know ahead of time.

The main difference between threads and processes is that processes have their own compartmentalized resources. The C-language Python (i.e., CPython) implements a Global Interpreter Lock (GIL) that prevents threads from fighting over internal data structures. Thus, the GIL employs a course-grained locking mechanism where only one thread has access to resources at any time. The GIL thus simplifies thread programming because running multiple threads simultaneously requires complicated bookkeeping. The downside of the GIL is that you cannot run multiple threads simultaneously to speed up compute-constrained tasks. Note that certain alternative implementations of Python like IronPython use a finer-grain threading design rather than the GIL approach.

As a final comment, on modern systems with multiple cores, it could be that multiple threads actually slow things down because the operating system may have to switch threads between different cores. This creates additional overheads in the thread switching mechanism that ultimately slows things down. CPython implements the GIL at the level of byte-code, which means the byte-code instructions across different threads are prohibited from simultaneously execution.

### 1.1.13 Iteration and Iterables

Iterators permit finer control for looping constructs.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgp_HTML.png)The hasattr check above is the traditional way to check if a given object is iterable. Here’ is the modern way,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgq_HTML.png)You can also use iter( ) with functions to create sentinels,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgr_HTML.png)

You can use this with a file object f as in iter( f.readline,’’) which will read lines from the file until the end.

EnumerationThe standard library has an enum module to support enumeration. Enumeration means binding symbolic names to unique, constant values. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgs_HTML.png)Once these have been defined, trying to change them will raise an AttributeError. Names and values can be extracted,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgt_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgt_HTML.png)Enumerations can be iterated over,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgu_HTML.png)Enumerations can be created directly with sensible defaults,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgv_HTML.png)You can look up the names corresponding to a value,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgw_HTML.png)You can use the unique decorator to ensure that there are no duplicated values,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgx_HTML.png)This will raise a ValueError![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgy_HTML.png)Type AnnotationsPython 3 enables type annotations, which is a way to provide variable typing information for functions so that other tools like mypy can analyze large code bases to check for typing conflicts. This does *not* affect Python’s dynamically typing. It means that in addition to creating unit tests, type annotations provide a supplemental way to improve code quality by uncovering defects *distinct* from those revealed by unit-testing.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figgz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figgz_HTML.png)Running this through mypy on the terminal command line by doing![../images/463775_1_En_1_Chapter/463775_1_En_1_Figha_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figha_HTML.png)will produce the following error:![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighb_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighb_HTML.png)Functions that are not annotated (i.e., dynamically typed) are allowed in the same module as those that are annotated. The mypy might attempt to call out typing errors against these dynamically typed functions, but this behavior is considered unstable. You can supply both type annotations and default values, as in the following:![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighc_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighc_HTML.png)Types are *not* inferred from the types of the default values. The built-in typing module has definitions that can be used for type hinting,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighd_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighd_HTML.png)The above declaration says that the input is an iterable (e.g., list) of strings and the function returns a single string as output. Since Python 3.6, you can also use type annotations for variables, as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighe_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighe_HTML.png)Keep in mind that these additions are ignored in the interpreter and are processed by mypy separately. Type annotations also work with classes, as shown below,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighf_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighf_HTML.png)

Because type -hinting can become elaborate, especially with complex object patterns, type annotations can be segregated into pyi files. At this point, however, my feeling is that we have entered into a point of diminishing returns as the complexity burden is likely to overwhelm the benefits of maintaining such type checking. In the case of critical code that is maintained as separate functions utilizing primarily built-in Python types, then this additional burden may be warranted, but otherwise, and at least until the tooling required to aid the development and maintenance of type -annotations matures further, it is probably best to leave this aside.

PathlibPython 3 has a new pathlib module that makes it easier to work with filesystems. Before pathlib, you had to use os.walk or another combination of directory searching tools to work with directories and paths. To get started, we import Path from the module,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighg_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighg_HTML.png)The Path object itself provides useful information,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighh_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighh_HTML.png)You can give the object a starting path,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighi_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighi_HTML.png)Then, you can search the directory path using its methods,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighj_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighj_HTML.png)which returns a generator you can iterate through to obtain all log files in the named directory. Each returned element of the iteration is a PosixPath object with its own methods![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighk_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighk_HTML.png)For example, the stat method provides the file metadata,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighl_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighl_HTML.png)

The pathlib module can do much more such as creating files or processing elements of individual paths.

Asyncio

We have seen that generators/coroutines can exchange and act upon data so long as we manually drive this process. Indeed, one way to think about coroutines is as objects that require external management in order to do work. For generators, the business logic of the code usually manages the flow, but async simplifies this work and hides the tricky implementation details for doing this at large scale.

Consider the following function defined with the async keyword,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighm_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighm_HTML.png)We can start this like we would a regular generator![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighn_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighn_HTML.png)Now, we get an event loop to drive this,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figho_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figho_HTML.png)Now the loop can drive the coroutine,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighp_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighp_HTML.png)Let us put this in a synchronous *blocking* loop.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighq_HTML.png)Nothing happened! If we want to use the sleepy function inside other code, we need the await keyword,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighr_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighr_HTML.png)Roughly speaking, the await keywords means that the calling function should be suspended until the target of await has completed and control should be passed back to the event loop in the meantime. Next, we drive it as before with the event loop.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighs_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighs_HTML.png)

Without the await keyword, the naptime function would just return the sleepy objects instead of the outputs from those objects. The function bodies *must* have asynchronous code in them or they will block. Python modules are developing that can play with this framework, but that is ongoing (e.g., aiohttp for asynchronous web access) at this time.

Let us consider another example that shows how the event loop is passed control for each of the asynchronous functions.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fight_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fight_HTML.png)With all that set up, we have to kick this off with the event loop,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighu_HTML.png)The await asyncio.sleep( 0) statement tells the event loop pass control to the next item (i.e., future or coroutine) because the current one is going to be busy waiting so the event loop might as well execute something else in the meantime. This means that tasks can finish out of order depending on how long they take when the event loop gets back to them. This next block demonstrates this.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighv_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighw_HTML.png)This is all well and good from within the ecosystem of asyncio, but what to do for *existing* codes that are not so configured? We can use concurrent.futures to provide futures we can fold into the framework.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighx_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighx_HTML.png)We can decorate a *blocking* version of sleepy as shown next and use asyncio.wrap_future to fold the thread into the asyncio framework,![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighy_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighy_HTML.png)With the following output. Note the non-ordering of the results.![../images/463775_1_En_1_Chapter/463775_1_En_1_Fighz_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Fighz_HTML.png)Debugging and Logging PythonThe easiest way is to debug Python is on the command line,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figia_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figia_HTML.png)

and you will automatically enter the debugger. Otherwise, you can put import pdb; pdb.set_trace() source file where you want breakpoints. The advantage of using the semi-colon to put this all on one line is that it makes it easier to find and delete that one line later in your editor.

A cool trick that will provide a fully interactive Python shell anywhere in the code is to do the following:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figib_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figib_HTML.png)Since Python 3.7, we have the breakpoint function, which is essentially the same as the import pdb; pdb.set_trace() line above but which allows for using the PYTHONBREAKPOINT environment variable to turn the breakpoint off or on, as in![../images/463775_1_En_1_Chapter/463775_1_En_1_Figic_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figic_HTML.png)In this case because the environment variable is set to zero, the breakpoint line in the source code of foo.py is ignored. Setting the environment variable to one will do the opposite. You can also choose your debugger using the environment variable. For example, if you prefer the ipdb IPython debugger, then you can do the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figid_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figid_HTML.png)Using this environment variable, you can also have breakpoint run custom code when invoked. Given the following function,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figie_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figie_HTML.png)Then, given we have breakpoint set in the foo.py file, we can do the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figif_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figif_HTML.png)and then the code will be run. Note that because this code is not invoking a debugger, the execution will not stop at the breakpoint. The breakpoint function can also take arguments,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figig_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figig_HTML.png)in your source code and then the invoking function will process those inputs, as in the following,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figih_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figih_HTML.png)

Then, the value of those variables at runtime will be printed out. Note that you can also explicitly invoke the debugger from within your custom breakpoint function by including the usual import pdb; pdb.set_trace() which will stop the code with the built-in debugger.

### 1.1.14 Using Python Assertions to Pre-debug Code

Asserts are a great way to provide sanity checks for your code. Using these is the quickest and easiest way to increase the *reliability* of your code! Note you can turn these off by running python on the command line with the -O option.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figii_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figii_HTML.png)Consider the following code,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figij_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figij_HTML.png)Any input x that understands the multiply operator will pass through. For example,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figik_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figik_HTML.png)which may not be what you want. To defend foo from this effect and enforce numeric input, you can do the following:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figil_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figil_HTML.png)Or, even better, using abstract data types,![../images/463775_1_En_1_Chapter/463775_1_En_1_Figim_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figim_HTML.png)

There is a philosophical argument about using assert in this situation because Python’s duck-typing is supposed to reconcile this, but sometimes waiting for the traceback to complain is not feasible for your application. Assertions do much more than input type-checking. For example, suppose you have a problem where the sum of all the items in an intermediate list should add up to one. You can use assert in the code to verify this is true and then assert will automatically raise AssertionError if it is not.

### 1.1.15 Stack Tracing with sys.settrace

Although the pdb debugger is great for general purpose work, sometimes it ’is too painstaking to step through a long complicated program to find bugs. Python has a powerful tracing function that makes it possible to report every line of code that Python executes and also filter those lines. Save the following code into a file and run it.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figin_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figin_HTML.png)The key step is feeding the tracer function into sys.settrace which will run the tracer function on the stack frames and report out specified elements. You can also use the built-in tracer like![../images/463775_1_En_1_Chapter/463775_1_En_1_Figio_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figio_HTML.png)

This will dump a *lot* of material so you probably want to use the other flags for filtering.

**Programming Tip: Pysnooper**

The tracing code above is helpful and a good place to start but the pynsooper module available on Pypi makes tracing *extremely* easy to implement and monitor and is highly recommended!

### 1.1.16 Debugging Using IPython

You can also use IPython from the command line as in![../images/463775_1_En_1_Chapter/463775_1_En_1_Figip_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figip_HTML.png)You can also do this in the source code if you want to use the IPython debugger instead of the default.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiq_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figiq_HTML.png)This provides the usual IPython dynamic introspection. This is compartmentalized into the ipdb package from PyPI. You can also invoke an embedded IPython shell by doing:![../images/463775_1_En_1_Chapter/463775_1_En_1_Figir_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figir_HTML.png)

This is handy when embedding Python in a GUI. Your mileage may vary otherwise, but it is a good trick in pinch!

### 1.1.17 Logging from Python

There is a powerful built-in logging package that beats putting print statements everywhere in your code, but it takes some setting up.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figis_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figis_HTML.png)Note that the numerical values of the levels are defined as![../images/463775_1_En_1_Chapter/463775_1_En_1_Figit_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figit_HTML.png)so when the logging level is set to INFO, only INFO and above messages are reported. You can also format the output using formatters.![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiu_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figiu_HTML.png)So far, we have been using the *root* logger, but you can have many layers of organized logging based on the logger’s name. Try running demo_log1.py in a console and see what happens![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiv_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figiv_HTML.png)![../images/463775_1_En_1_Chapter/463775_1_En_1_Figiw_HTML.png](images/463775_1_En_1_Chapter/463775_1_En_1_Figiw_HTML.png)

Now, try changing the name of the main logger in demo_log1.py and see what happens. The logging in the demo_log2.py will *not* log unless it is subordinate to the main logger. You can see how embedding this in your code makes it easy to turn on various levels of code diagnosis. You can also have multiple handlers for different log levels.

Footnotes[1](#463775_1_En_1_Chapter.xhtml_Fn1_source)[2](#463775_1_En_1_Chapter.xhtml_Fn2_source)[3](#463775_1_En_1_Chapter.xhtml_Fn3_source)[4](#463775_1_En_1_Chapter.xhtml_Fn4_source)[5](#463775_1_En_1_Chapter.xhtml_Fn5_source)[6](#463775_1_En_1_Chapter.xhtml_Fn6_source)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_2](https://doi.org/10.1007/978-3-030-68952-0_2)

# 2. Object-Oriented Programming

José Unpingco^([1](#463775_1_En_2_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsMethodsInheritanceClass variablesClass functionsStatic methodsHashingSuperMonkey patchingAbstract base classesDescriptorsDesign patterns

Python is an object-oriented language. Object-oriented programming facilitates encapsulation of variables and functions and separates the various concerns of the program. This improves reliability because common functionality can be focused into the same code. In contrast with C++ or Java, you do not have to write custom classes in order to interact with Python’s built-in features because object-oriented programming is not the only programming style that Python supports. In fact, I would argue that you want to wire together the built-in objects and classes that Python already provides as opposed to writing to own classes from scratch. In this section, we build up the background so you can write your own custom classes, if need be.

## 2.1 Properties/Attributes

The variables encapsulated by an object are called *properties* or *attributes*. Everything in Python is an object. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figa_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figa_HTML.png)We have just hung an attribute on the function object. We can even reference it from within the function if we wanted.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figb_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figb_HTML.png)For safety reasons this arbitrary attaching of attributes to objects is blocked for certain built-in objects (c.f., __slots__), but you get the idea. You can create your own objects with the class keyword. The following is the simplest possible custom object,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figc_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figc_HTML.png)We can instantiate our Foo object by calling it with parenthesis like a function in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figd_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figd_HTML.png)Note that we can attach our properties one-by-one as we did earlier with the built-in function object but we can use the __init__ method to do this for all instances of this class.![../images/463775_1_En_2_Chapter/463775_1_En_2_Fige_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Fige_HTML.png)The self keyword references the so-created instance. We can instantiate this object in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figf_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figf_HTML.png)The __init__ constructor builds the attributes into all so-created objects,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figg_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figg_HTML.png)You can supply arguments to the __init__ function that are called upon instantiation,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figh_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figh_HTML.png)

Remember that the __init__ function is just another Python function and follows the same syntax. The surrounding double underscores indicate that the function has a special low-level status.

**Programming Tip: Private vs. Public Attributes**

Unlike many object-oriented languages, Python does *not* have to implement private versus public attributes as part of the language. Rather, these are managed by convention. For example, attributes that start with a single underscore character are (only by convention) considered *private*, although nothing in the language provides them special status.

## 2.2 Methods

Methods are functions that are attached to objects and have access to the internal object attributes. They are defined within the body of the class definition,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figi_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figi_HTML.png)

Note that you can access the variables that were attached in self.x from within the function body of foo with the self variables. A common practice in Python coding is to pack all the non-changing variables in the attributes in the __init__ function and the set up the method so that the frequently changing variables are then function variables, to be supplied by the user upon invocation. Also, self can maintain state between method calls so that the object can maintain an internal history and change the corresponding behavior of the object methods.

Importantly, methods always have at least one argument (i.e., self). For example, see the following error,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figj_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figj_HTML.png)

It looks like the method legitimately takes one argument for the first line, but why does the error message say this method takes two arguments? The reason is that Python sees f.foo( 10) as Foo.foo( f,10) so the first argument is the instance f which we referenced as self in the method definition. Thus, there are two arguments from Python’s perspective. This can be confusing the first time you see it.

**Programming Tip: Functions and Methods**Access to the attributes of the object is the distinction between methods and functions. For example, we can create a function and tack it onto an existing object, as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figk_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figk_HTML.png)

This is a legitimate function, and it can be called like a method f.func( 10) but that function has *no* access to any of the internal attributes of f and must get all its arguments from the invocation.

Not surprisingly, methods can call other methods in the same object as long as they are referenced with the prefix self. Operations like the plus (+ operator) can be specified as methods.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figl_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figl_HTML.png)

The operators module has a list of implemented operators.

**Programming Tip: Calling Objects as Functions**Functions are objects in Python and you can make your class callable like a function by adding a __call__ method to your class. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figm_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figm_HTML.png)Now we can do something like,![../images/463775_1_En_2_Chapter/463775_1_En_2_Fign_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Fign_HTML.png)

The advantage of this technique is that now you can supply additional variables in the __init__ function and then just use the object like any other function.

## 2.3 Inheritance

Inheritance facilitates code-reuse. Consider the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figo_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figo_HTML.png)Now, let us suppose Foo works great except that we want to change the way compute_this works for a new class. We do not have to rewrite the class, we can just inherit from it and change (i.e., overwrite) the parts we do not like.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figp_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figp_HTML.png)Now, this gives us everything in Foo except for the updated compute_this function.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figq_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figq_HTML.png)

The idea is to reuse your own codes (or, better yet, someone else’s) with inheritance. Python also supports multiple inheritance and delegation (via the super keyword).

As an example, consider inheritance from the built-in list object where we want to implement a special __repr__ function.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figr_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figr_HTML.png)**Programming Tip: The Advantages of a Good** **__repr__**The repr built-in function triggers the __repr__ method, which is how the object is represented as a string. Strictly speaking, repr is supposed to return a string, when evaluated with the built-in eval( ) function, returns the an instance given object. Practically speaking, repr returns a string representation of the object and is an excellent opportunity to add useful psychologically advantageous notation to your objects, which makes your objects easier to reason about in the interactive interpreter or debugger. Here’s an example of an object at represents an interval on the real line, which may be open or closed.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figs_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figs_HTML.png)

Now it is visually obvious whether or not the given interval is open or closed by the enclosing parenthesis or square brackets. Providing this kind of psychological hint to yourself will make it much easier to reason about these objects.

Once you can write your own classes, you can reproduce the behavior of other Python objects, like iterables, for instance,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figt_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figt_HTML.png)

## 2.4 Class Variables

So far, we have been discussing properties and methods of objects as instances. You can specify variables tied to a class instead of an instance using *class variables*.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figu_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figu_HTML.png)This also works with functions, not just variables, but only with the @classmethod decorator. Note that the existence of class variables does not make them known to the rest of the class definition automatically. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figv_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figv_HTML.png)will result in the following error: NameError: global name ’x’ is not defined. This can be fixed by providing the full class reference to x as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figw_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figw_HTML.png)

Although, it is probably best to avoid hard-coding the class name into the code, which makes downstream inheritance brittle.

## 2.5 Class Functions

Functions can be attached to classes also by using the classmethod decorator.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figx_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figx_HTML.png)This can be useful if you want to transmit a parameter to all class instances after construction. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figy_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figy_HTML.png)This can be tricky to keep track of because the class itself holds the class variable. For example:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figz_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figz_HTML.png)![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaa_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaa_HTML.png)Notice how the new object g got the changes in the class variable that we made by the f instance. Now, if we do the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figab_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figab_HTML.png)

Note that the class variable is attached to the class definition so deleting the class instances did *not* affect it. Make sure this is the behavior you expect when you set up class variables this way!

Class variables and methods are *not* lazy evaluated. This will become apparent when we get to dataclasses. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figac_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figac_HTML.png)Notice that we did *not* have to instantiate an instance of this class in order to execute the print statement. This has important subtleties for object-oriented design. Sometimes platform-specific parameters are inserted as class variables so they will be set up by the time any instance of the class is instantiated. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figad_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figad_HTML.png)

## 2.6 Static Methods

As opposed to class methods, a staticmethod is attached to the class definition but does not need access to the internal variables. Consider the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figae_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figae_HTML.png)The staticmethod does not have access to the internal self or cls that a regular method instance or classmethod has, respectively. It is just a way to attach a function to a class. Thus,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaf_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaf_HTML.png)

Sometimes you will find these in mix-in objects, which are objects that are designed to not touch any of the internal self or cls variables.

## 2.7 Hashing Hides Parent Variables from Children

By convention, methods and attributes that start with a single underscore character are considered *private* but those that start with a double underscore are internally *hashed* with the class name,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figag_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figag_HTML.png)Note that the count function utilizes the double underscored variable self.__x.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figah_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figah_HTML.png)

This means that the __x variable in the Foo declaration is attached to the Foo class. This is to prevent a potential subclass from using the Foo.count( ) function with a subclass’s variable (say, self._x, without the double underscore).

## 2.8 Delegating Functions

In the following, try to think through where the abs function is originating from in the chain of inheritance below.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figai_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figai_HTML.png)

When Python sees m.abs( ) it first checks to see if the Moo class implements the abs( ) function. Then, because it does not, it reads from left to right in the inheritance and finds Goo. Because Goo *does* implement the abs( ) function it uses this one but it requires self.x which Goo gets from its parent Foo in order to finish the calculation. The abs( ) function in Goo relies upon the built-in Python abs( ) function.

## 2.9 Using super for Delegation

Python’s super method is a way to run functions along the class’ Method Resolution Order (MRO). A better name for super would be next-method-in-MRO. In the following, both classes A and B inherit from Base,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaj_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaj_HTML.png)With all of that set up, let us create a new class that inherits from both A and B with the inheritance tree in Fig. [2.1](#463775_1_En_2_Chapter.xhtml_Fig1),![../images/463775_1_En_2_Chapter/463775_1_En_2_Fig1_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Fig1_HTML.png)

Fig. 2.1

Method resolution order

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figak_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figak_HTML.png)

What happened? As shown in Fig. [2.1](#463775_1_En_2_Chapter.xhtml_Fig1), the method resolution looks for an abs function in the class C, finds it, and then goes to the next method in the order of the inheritance (class A). It finds an abs function there and executes it and then moves on to the next class in the MRO (class B) and then also finds an abs function there and subsequently executes it. Thus, super basically daisy-chains the functions together.

Now let us see what happens when we change the method resolution order by starting at class A as in the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figal_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figal_HTML.png)Notice that it picks up the method resolution after class A (see Fig. [2.2](#463775_1_En_2_Chapter.xhtml_Fig2)). We can change the order of inheritance and see how this affects the resolution order for super.![../images/463775_1_En_2_Chapter/463775_1_En_2_Fig2_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Fig2_HTML.png)

Fig. 2.2

Method resolution order

![../images/463775_1_En_2_Chapter/463775_1_En_2_Figam_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figam_HTML.png)

To sum up, super allows you to mix and match objects to come up with different usages based upon how the method resolution is resolved for specific methods. This adds another degree of freedom but also another layer of complexity to your code.

## 2.10 Metaprogramming: Monkey Patching

Monkey Patching means adding methods to classes or instances outside of the formal class definition. This makes it very hard to debug, because you do not know exactly where functions have been hijacked. Although highly inadvisable, you can monkey patch class methods also:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figan_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figan_HTML.png)This can be useful for last-minute debugging![../images/463775_1_En_2_Chapter/463775_1_En_2_Figao_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figao_HTML.png)**Programming Tip: Keep It Simple**

It is easy to get fancy with Python classes, but it is best to use classes and object-oriented programming where they conceptually simplify and unify codes, avoid code redundancy, and maintain organizational simplicity. To see a perfect application of Python object-oriented design, study the Networkx [[2](#463775_1_En_2_Chapter.xhtml_CR2)] graph module.

## 2.11 Abstract Base Classes

The collections module contains Abstract Base Classes which serve two primary functions. First, they provide a way to check if a given custom object has a desired interface using isinstance or issubclass. Second, they provide a minimum set of requirements for new objects in order to satisfy specific software patterns. Let us consider a function such as g = lambda x:x**2. Suppose we want to test if g is a *callable*. One way to check this is to use the callable function as in![../images/463775_1_En_2_Chapter/463775_1_En_2_Figap_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figap_HTML.png)Alternatively, using Abstract Base Classes, we can do the same test as in the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaq_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaq_HTML.png)The Abstract Base Classes extend this capability to the given interfaces as described in the main Python documentation. For example, to check whether or not a custom object is iterable, we can do the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figar_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figar_HTML.png)

Beyond this kind of interface checking, Abstract Base Classes also allow object designers to specify a minimum set of methods and to get the remainder of the methods that characterize a particular Abstract Base Class. For example, if we want to write a dictionary-like object, we can inherit from the MutableMapping Abstract Base Class and then write the __getitem__, __setitem__, __delitem__, __iter__, __len__ methods. Then, we get the other MutableMapping methods like clear( ) , update( ) , etc. for free as part of the inheritance.

ABCMeta ProgrammingThe machinery that implements the above metaclasses is also available directly via the abc module. Abstract Base Classes can also enforce subclass methods by using the abc.abstractmethod decorator. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figas_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figas_HTML.png)This means that all the subclasses of Dog have to implement a bark method or TypeError will be thrown. The decorator marks the method as *abstract*.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figat_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figat_HTML.png)So you must implement the bark method in the subclass,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figau_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figau_HTML.png)Then,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figav_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figav_HTML.png)Besides subclassing from the base class, you can also use the register method to take another class and make it a subclass, assuming it implements the desired abstract methods, as in the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaw_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaw_HTML.png)Then, even though Bulldog is not written as a subclass of Dog, it will still act that way:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figax_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figax_HTML.png)

Note that without the bark method, we would *not* get an error if we tried to instantiate the Bulldog class.

Even though the concrete implementation of the abstract method is the responsibility of the subclass writer, you can still user super to run the main definition in the parent class. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figay_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figay_HTML.png)Then,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figaz_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figaz_HTML.png)

## 2.12 Descriptors

Descriptors expose the internal abstractions inside of the Python object-creation technology for more general usage. The easiest way to get started with descriptors is to hide input validation in an object from the user. For example:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figba_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figba_HTML.png)This object has a simple attribute called x. There is nothing stopping the user from doing the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbb_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbb_HTML.png)In other words, nothing is stopping the attribute x from being assigned to all of these different types. This might not be what you want to do. If you want to ensure that this attribute is only ever assigned an integer, for example, you need a way to enforce that. That is where descriptors come in. Here is how:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbc_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbc_HTML.png)The interesting part happens with the property decorator. This is where we explicitly change how Python deals with the x attribute. From now on, when we try to set the value of this attribute instead of going directly to the Foo.__dict__, which is the object dictionary that holds all of the attributes of the Foo object, the x.setter function will be called instead and the assignment will be handled there. Analogously, this also works for retrieving the value of the attribute, as shown below with the x.getter decorator:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbd_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbd_HTML.png)The advantage of this @getter technique is that now we can return a computed value every time the attribute is accessed. For example, we could do something like the following:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbe_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbe_HTML.png)So now, unbeknownst to the user, the attribute is computed dynamically. Now, here comes the punchline: the entire descriptor machinery can be abstracted away from the class definition. This is really useful when the same set of descriptors have to be reused multiple times within the same class definition and rewriting them one-by-one for every attribute would be error-prone and tedious. For example, suppose we have the following class for FloatDescriptor and then another class that describes a Car.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbf_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbf_HTML.png)![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbg_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbg_HTML.png)Note that FloatDescriptor appears as class variables in the class definition of Car. This will have important ramifications later, but for now let us see how this works.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbh_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbh_HTML.png)This is because the descriptor demands float parameters.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbi_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbi_HTML.png)

Now that we have abstracted away the management and validation of the attributes of the Car class using FloatDescriptor and we can then reuse FloatDescriptor in other classes. However, there is a big caveat here because we had to use FloatDescriptor at the class level in order to get the descriptors hooked in correctly. This means that we have to ensure that the assignment of the instance attributes is placed on the correct instance. This is why self.data is a dictionary in the FloatDescriptor constructor. We are using the instance itself as the key to this dictionary in order to ensure that the attributes get placed on the correct instance, as in the following: self.data[instance] = value. This can fail for classes that are non-hashable and that therefore cannot be used as dictionary keys. The reason the __get__ has an owner argument is that these issues can be resolved using metaclasses, but that is far outside of our scope.

To sum up, descriptors are the low-level mechanism that Python classes use internally to manage methods and attributes. They also provide a way to abstract the management of class attributes into separate descriptor classes that can be shared between classes. Descriptors can get tricky for non-hashable classes and there are other issues with extending this pattern beyond what we have discussed here. The book *Python Essential Reference* [[1](#463775_1_En_2_Chapter.xhtml_CR1)] is an excellent reference for advanced Python.

## 2.13 Named Tuples and Data Classes

Named tuples allow for easier and more readable access to tuples. For example,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbj_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbj_HTML.png)We have just created a new class called Produce that has the attributes color, shape, and weight. Note that you cannot have Python keywords or duplicated names in the attributes specification. To use this new class, we just instantiate it like any other class,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbk_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbk_HTML.png)Note that we can get at the elements of the tuple by using the usual indexing,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbl_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbl_HTML.png)We can get the same by using the named attributes,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbm_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbm_HTML.png)Tuple unpacking works as with regular tuples,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbn_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbn_HTML.png)You can get the names of the attributes also,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbo_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbo_HTML.png)We can create new namedtuple objects by replacing values of the existing attributes with the _replace method, as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbp_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbp_HTML.png)

Under the hood, namedtuple automatically generates code to implement the corresponding class (Produce in this case). This idea of auto-generating code to implement specific classes is extended with dataclasses in Python 3.7^+.

Data ClassesIn Python 3.7^+, dataclasses extend the code generation idea beyond namedtuple to more generic data-like objects.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbq_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbq_HTML.png)Do not be tricked into thinking that the given types are enforced,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbr_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbr_HTML.png)We get many additional methods for free using the dataclass decorator,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbs_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbs_HTML.png)The __hash__() and __eq__() are particularly useful for allowing these objects to be used as keys in a dictionary but you have to use the frozen=True keyword argument as shown,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbt_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbt_HTML.png)You can also use order=True if you want the class to order based on the tuple of inputs. Default values can be assigned as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbu_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbu_HTML.png)Unlike namedtuple, you can have custom methods,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbv_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbv_HTML.png)Unlike namedtuple, dataclass is not iterable. There are helper functions that can be used. The field function allows you to specify how certain declared attributes are created by default. The example below uses a list factory to avoid all the instances of the class sharing the same list as a class variable.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbw_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbw_HTML.png)Thus, two different instances of Produce have different mutable track lists. This avoids the problem of using a mutable object in the initializer. Other arguments for dataclass allow you to automatically define an order on your objects or make them immutable, as in the following.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbx_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbx_HTML.png)The asdict function easily converts your dataclasses to regular Python dictionaries, which is useful for serialization. Note that this will only convert the *attributes* of the instance.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figby_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figby_HTML.png)If you have variables that are dependent on other initialized variables, but you do not want to auto-create them with every new instance, then you can use the field function, as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figbz_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figbz_HTML.png)That is a little cumbersome and is the reason for the __post_init__ method. Remember that the __init__ method is auto-generated by dataclass.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figca_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figca_HTML.png)

To sum up, dataclasses are new and it remains to be seen how they will ultimately fit into common workflows. These dataclasses are inspired by the third-party attrs module, so read up on that module to understand if their use cases apply to your problems.

## 2.14 Generic Functions

Generic functions are those that change their implementations based upon the types of the inputs. For example, you could accomplish the same thing using the following conditional statement at the start of a function as shown in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcb_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcb_HTML.png)With the following usage,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcc_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcc_HTML.png)In this case, you can think of foo as a *generic* function. To put more reliability behind this pattern, since Python 3.3, we have functools.singledispatch. To start, we need to define the top level function that will template-out the individual implementations based upon the type of the *first* argument.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcd_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcd_HTML.png)With the corresponding output,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figce_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figce_HTML.png)To get the dispatch to work we have to register the new implementations with foo using the type of the input as the argument to the decorator. We can name the function _ because we do not need a separate name for it.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcf_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcf_HTML.png)Now, let us try the output again and notice that the new int version of the function has been executed.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcg_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcg_HTML.png)We can tack on more type-based implementations by using register again with different type arguments,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figch_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figch_HTML.png)With the corresponding output,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figci_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figci_HTML.png)Existing functions can be attached using the functional form of the decorator,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcj_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcj_HTML.png)With the corresponding output,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figck_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figck_HTML.png)You can see the implemented dispatches using foo.registry.keys( ) , as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcl_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcl_HTML.png)You can pick out the individual functions by accessing the dispatch, as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcm_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcm_HTML.png)

These register decorators can also be stacked and used with Abstract Base Classes.

**Programming Tip: Using Slots to Cut Down Memory**The following class definition allows arbitrary addition of attributes.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcn_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcn_HTML.png)This is because there is a dictionary inside Foo, which creates memory overhead, especially for many such objects (see prior discussion of garbage collection). This overhead can be removed by adding __slots__ as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figco_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figco_HTML.png)

This raises AttributeError because __slots__ prevents Python from creating an internal dictionary for each instance of Foo.

## 2.15 Design Patterns

Design Patterns are not as popular in Python as opposed to Java or C^(++) because Python has such a wide-ranging and useful standard library. Design Patterns represent canonical solutions to common problems. The terminology derives from architecture. For example, suppose you have a house and your problem is how to enter the house while carrying a bag of groceries. The solution to this problem is the *door pattern*, but this does not specify the shape or size of the door, its color, or whether or not it has a lock on it, etc. These are known as *implementation details*. The main idea is that there are canonical solutions for common problems.

### 2.15.1 Template

The Template Method is a behavioral design pattern that defines the skeleton of an algorithm in the base class but lets subclasses override specific steps of the algorithm without changing its structure. The motivation is to break an algorithm into a series of steps where each step is has an abstract implementation. Specifically, this means that the implementation details of the algorithm are left to the subclass while the base class orchestrates the individual steps of the algorithm.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcp_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcp_HTML.png)Python throws a TypeError if you try to instantiate this object directly. To use the class, we have to subclass it as in the following,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcq_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcq_HTML.png)

The advantage of the template pattern is that it makes it clear that the base class coordinates the details that are implemented by the subclasses. This separates the concerns clearly and makes it flexible to deploy the same algorithm in different situations.

### 2.15.2 Singleton

Singleton is a creational design pattern to guarantee that a class has only one instance. For example, there can be many printers but only *one* printer spooler. The following code hides the singular instance in the class variable and uses the __new__ method to customize object creation before __init__ is called.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcr_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcr_HTML.png)

Note that there are many ways to implement this pattern in Python, but this is one of the simplest.

### 2.15.3 Observer

Observer is a behavioral design pattern that defines communication between objects so that when one object (i.e., publisher) changes state, all its subscribers are notified and updated automatically. The traitlets module implements this design pattern.![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcs_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcs_HTML.png)With all that set up, we can have multiple subscribers to published attributes![../images/463775_1_En_2_Chapter/463775_1_En_2_Figct_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figct_HTML.png)

Additionally, the traitlets module does type-checking of the object attributes that will raise an exception if the wrong type is set to the attribute, implementing the descriptor pattern. The traitlets module is fundamental to the interactive web-based features of the Jupyter ipywidgets ecosystem.

### 2.15.4 Adapter

The Adapter patterns facilitate reusing existing code by impersonating the relevant interfaces using classes. This permits classes to interoperate that otherwise could not due to incompatibilities in their interfaces. Consider the following class that takes a list,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcu_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcu_HTML.png)This returns only the even terms as shown below,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcv_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcv_HTML.png)But now we want to use the same class where the input seq is now a generator instead of a list. We can do this with the following GeneratorAdapter class,![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcw_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcw_HTML.png)Now we can go back and use this with the EvenFilter as follows:![../images/463775_1_En_2_Chapter/463775_1_En_2_Figcx_HTML.png](images/463775_1_En_2_Chapter/463775_1_En_2_Figcx_HTML.png)

The main idea for the adapter pattern is to isolate the relevant interfaces and impersonate them with the adapter class.

© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_3](https://doi.org/10.1007/978-3-030-68952-0_3)

# 3. Using Modules

José Unpingco^([1](#463775_1_En_3_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsModulesPipCondaImportMambaVirtualenvModules allow for code-reuse and portability. It is generally better to use widely used and heavily tested code than to write your own from scratch. The import statement is how modules are loaded into the current namespace. Behind the scenes, importing is a complex process. Consider the following import statement:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figa_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figa_HTML.png)

To import this module, Python will search for a valid Python module in the order of the entries in the sys.path directory list. The items in the PYTHONPATH environment variable are added to this search path. How Python was compiled affects the import process. Generally speaking, Python searches the filesystem for modules, but certain modules may be compiled into Python directly, meaning that it knows where to load them without searching the filesystem. This can have massive performance consequences when starting thousands of Python process on a shared filesystem because the filesystem may cause significant startup delays as it is pounded during searching.

## 3.1 Standard Library

Python is a *batteries included* language, meaning that lots of excellent modules are already included in the base language. Due to its legacy as a web programming language, most of the standard libraries deal with network protocols and other topics important to web development. The standard library modules are documented on the main Python site. Let us look at the built-in math module,![../images/463775_1_En_3_Chapter/463775_1_En_3_Figb_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figb_HTML.png)

Once a module is imported, it is included in the sys.modules dictionary. The first step of import is to check this dictionary for the desired module and not re-import it again. This means that doing import somemodule multiple times in your interpreter is *not* reloading the module. This is because the first step in the resolution protocol import is to see if the desired module is already in the sys.modules dictionary and then to *not* import it if it already there.

Sometimes you just need a specific function from a given module. The from <module>import <name> syntax handles that case,![../images/463775_1_En_3_Chapter/463775_1_En_3_Figc_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figc_HTML.png)

Note that you have to use the importlib.reload function to re-import modules into the workspace. Importantly, importlib.reload will not work with the from syntax used above. Thus, if you are developing code and constantly reloading it, it is better to keep the top level module name so you can keep reloading it with importlib.reload.

There are many places to hijack the import process. These make it possible to create virtual environments and to customize execution, but it is best to stick with the well-developed solutions for these cases (see conda below).

## 3.2 Writing and Using Your Own Modules

Beyond using the amazingly excellent standard library, you may want to share your codes with your colleagues. The easiest way to do this is to put your code in a file and send it to them. When interactively developing code to be distributed this way, you must understand how your module is updated (or not) in the active interpreter. For example, put the following code in a separate file named mystuff.py:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figd_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figd_HTML.png)and then return to the interactive session![../images/463775_1_En_3_Chapter/463775_1_En_3_Fige_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Fige_HTML.png)Now, add the following function to your mystuff.py file:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figf_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figf_HTML.png)And change your previous function in the file:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figg_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figg_HTML.png)and then return to the interactive session![../images/463775_1_En_3_Chapter/463775_1_En_3_Figh_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figh_HTML.png)Did you get what you expected?![../images/463775_1_En_3_Chapter/463775_1_En_3_Figi_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figi_HTML.png)

You have to importlib.reload in order to get new changes in your file into the interpreter. A directory called __pycache__ will automatically appear in the same directory as mystuff.py. This is where Python stores the compiled byte-codes for the module so that Python does not have to re-compile it from scratch every time you import mystuff.py. This directory will automatically be refreshed every time you make changes to mystuff.py. It is important to *never* include the __pycache__ directory into your Git repository because when others clone your repository, if the filesystem gets the timestamps wrong, it could be that __pycache__ falls out of sync with the source code. This is a painful bug because others may make changes to the mystuff.py file and those changes will not be implemented when mystuff module is imported because Python is still using the version in __pycache__. If you are working with Python 2.x, then the compiled Python byte-codes are stored in the same directory without __pycache__ as .pyc files. These should also never be included in your Git repository for the same reason.

**Programming Tip: IPython Automated Reloading**

IPython provides some autoreloading via the % autoreload magic, but it comes with lots of caveats. Better to explicitly use importlib.reload.

### 3.2.1 Using a Directory as a Module

Beyond sticking all your Python code into a single file, you can use a directory to organize your code into separate files. The trick is to put a __init__.py file in the top level of the directory you want to import from. The file can be empty. For example,![../images/463775_1_En_3_Chapter/463775_1_En_3_Figj_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figj_HTML.png)So, if package is in your path, you can do import package. If __init__.py is empty, then this does nothing. To get any of the code in moduleA.py, you have to explicitly import it as import package.moduleA, and then you can get the contents of that module. For example,![../images/463775_1_En_3_Chapter/463775_1_En_3_Figk_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figk_HTML.png)

runs the foo function in the moduleA.py file. If you want to make foo available upon importing package, then you have to put from .moduleA import foo in the __init__.py file. Relative import notation is required in Python 3\. Then, you can do import package and then run the function as package.foo( ) . You can also do from package import foo to get foo directly. When developing your own modules, you can have fine-grained control of which packages are imported using relative imports.

## 3.3 Dynamic Importing

In case you do not know the names of the modules that you need to import ahead of time, the __import__ function can load modules from a specified list of module names.![../images/463775_1_En_3_Chapter/463775_1_En_3_Figl_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figl_HTML.png)**Programming Tip: Using** **__main__**Namespaces distinguish between importing and running a Python script.![../images/463775_1_En_3_Chapter/463775_1_En_3_Figm_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figm_HTML.png)

There is also __file__ which is the filename of the imported file. In addition to the __init__.py file, you can put a __main__.py file in the top level of your module directory if you want to call your module using the -m switch on the commandline. Doing this means the __init__.py function will also run.

## 3.4 Getting Modules from the Web

Python packaging has really improved over the last few years. This had always been a sore point, but now it is a *lot* easier to deploy and maintain Python codes that rely on linked libraries across multiple platforms. Python packages in the main Python Package Index support pip.![../images/463775_1_En_3_Chapter/463775_1_En_3_Fign_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Fign_HTML.png)

This figures out all the dependencies and installs them, too. There are many flags that control how and where packages are installed. You do not need root access to use this. See the ---user flag for non-root access. Modern Python packaging relies on the so-called wheel files that include fragments of compiled libraries that the module depends on. This usually works, but if you have problems on the Windows platform, there is a treasure trove of modules for Windows in the form of wheel files at Christoph Gohlke’s lab at UCI.^([⁷](#fn7))

## 3.5 Conda Package Management

You should really use conda whenever possible. It soothes so many package management headaches, and you do not need administrator/root rights to use it effectively. The *anaconda* toolset is a curated list of scientific packages that is supported by the Anaconda company. This has just about all the scientific packages you want. Outside of this support, the community also supports a longer list of scientific packages as conda-forge. You can add conda-forge to your usual repository list with the following:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figo_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figo_HTML.png)And then you can install new modules as in the following:![../images/463775_1_En_3_Chapter/463775_1_En_3_Figp_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figp_HTML.png)Additionally, conda also facilitates self-contained sub-environments that are a great way to safely experiment with codes and even different Python versions. This can be key for automated provisioning of virtual machines in a cloud-computing environment. For example, the following will create an environment named my_test_env with the Python version 3.7.![../images/463775_1_En_3_Chapter/463775_1_En_3_Figq_HTML.png](images/463775_1_En_3_Chapter/463775_1_En_3_Figq_HTML.png)

The difference between pip and conda is that pip will use the requirements for the desired package to ensure that to install any missing modules. The conda package manager will do the same but will additionally determine if there are any conflicts in the versions of the desired packages and its dependencies versus the existing installation and provide a warning beforehand.^([⁸](#fn8)) This avoids the problem of overwriting the dependencies of a pre-existing package to satisfy a new installation. The best practice is to prefer conda when dealing with scientific codes with many linked libraries and then rely on pip for the pure Python codes. Sometimes it is necessary to use both because certain desired Python modules might not yet be supported by conda. This can become a problem when conda does not know how to integrate the new pip installed packages for internal management. The conda documentation has more information and bear in mind that conda is also under constant development.

Another way to create virtual environments is with the venv (or virtualenv), which comes with Python itself. Again, this is a good idea for pip installed packages and particularly for pure Python codes, but conda is a better alternative for scientific programs. Nonetheless, virtual environments created with venv or virtualenv are particularly useful for segregating commandline programs that may have odd dependencies that you do not want to carry around or have interfere with other installations.

**Programming Tip: Mamba Package Manager**

The mamba package manager is multiple times faster than conda because of its more efficient satisfiability solver, and is an excellent replacement for conda.

The following are listed in the Bibliography as excellent books for learning more about Python: [[1](#463775_1_En_3_Chapter.xhtml_CR1)–[4](#463775_1_En_3_Chapter.xhtml_CR4), [4](#463775_1_En_3_Chapter.xhtml_CR4)–[13](#463775_1_En_3_Chapter.xhtml_CR13), [13](#463775_1_En_3_Chapter.xhtml_CR13)–[15](#463775_1_En_3_Chapter.xhtml_CR15)].

Footnotes[1](#463775_1_En_3_Chapter.xhtml_Fn1_source)[2](#463775_1_En_3_Chapter.xhtml_Fn2_source)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_4](https://doi.org/10.1007/978-3-030-68952-0_4)

# 4. Numpy

José Unpingco^([1](#463775_1_En_4_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsSlicingArrays and memoryOverlapping arraysMemory stridesUniversal functionsLinear algebraBroadcastingMasked arraysDtypesNumpy provides a unified way to manage numerical arrays in Python. It consolidated the best ideas from many prior approaches to numerical arrays in Python. It is the cornerstone of many other scientific computing Python modules. To understand and to be effective with scientific computing and Python, a solid grasp on Numpy is essential!![../images/463775_1_En_4_Chapter/463775_1_En_4_Figa_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figa_HTML.png)

## 4.1 Dtypes

Although Python is dynamically typed, Numpy permits fine-grained specification of number types using dtypes,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figb_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figb_HTML.png)Numerical arrays follow the same pattern,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figc_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figc_HTML.png)Note that you *cannot* tack on extra elements to a Numpy array after creation,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figd_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figd_HTML.png)This is because the block of memory has already been delineated and Numpy will not allocate new memory and copy data without explicit instruction. Also, once you create the array with a specific dtype, assigning to that array will cast to that type. For example,![../images/463775_1_En_4_Chapter/463775_1_En_4_Fige_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Fige_HTML.png)

This is different from systems like Matlab because the copy/view array semantics are so fundamentally different.

## 4.2 Multidimensional Arrays

Multidimensional arrays follow the same pattern,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figf_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figf_HTML.png)The maximum limit on the number of dimensions depends on how it is configured during the Numpy build (usually thirty-two). Numpy offers many ways to build arrays automatically,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figg_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figg_HTML.png)You can also create Numpy arrays using functions,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figh_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figh_HTML.png)Numpy arrays can also have fieldnames,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figi_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figi_HTML.png)Numpy arrays can also be accessed by their attributes using recarray,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figj_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figj_HTML.png)

## 4.3 Reshaping and Stacking Numpy Arrays

Arrays can be stacked horizontally and vertically,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figk_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figk_HTML.png)There is also a dstack method if you want to stack in the third *depth* dimension. Numpy np.concatenate handles the general arbitrary-dimension case. In some codes (e.g., scikit-learn), you may find the terse np.c_ and np.r_ used to stack arrays column-wise and row-wise:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figl_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figl_HTML.png)

## 4.4 Duplicating Numpy Arrays

Numpy has a repeat function for duplicating elements and a more generalized version in tile that lays out a block matrix of the specified shape,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figm_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figm_HTML.png)You can also have non-numerics like strings as items in the array![../images/463775_1_En_4_Chapter/463775_1_En_4_Fign_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Fign_HTML.png)

Note that the ’U4’ refers to string of length 4, which is the longest string in the sequence.

Reshaping Numpy arraysNumpy arrays can be reshaped after creation,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figo_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figo_HTML.png)For the truly lazy, you can replace one of the dimensions above by negative one (i.e., reshape( -1,5) ), and Numpy will figure out the conforming other dimension. The array transpose method operation is the same as the .T attribute,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figp_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figp_HTML.png)

The conjugate transpose (i.e., Hermitian transpose) is the .H attribute.

## 4.5 Slicing, Logical Array Operations

Numpy arrays follow the same zero-indexed slicing logic as Python lists and strings:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figq_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figq_HTML.png)The colon character means take all along the indicated dimension![../images/463775_1_En_4_Chapter/463775_1_En_4_Figr_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figr_HTML.png)Numpy’s where function can find array elements according to specific logical criteria. Note that np.where returns a tuple of Numpy indices,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figs_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figs_HTML.png)Additionally, Numpy arrays can be indexed by logical Numpy arrays where only the corresponding True entries are selected,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figt_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figt_HTML.png)

## 4.6 Numpy Arrays and Memory

Numpy uses pass-by-reference semantics so that slice operations are *views* into the array without implicit copying, which is consistent with Python’s semantics. This is particularly helpful with large arrays that already strain available memory. In Numpy terminology, *slicing* creates views (no copying) and advanced indexing creates copies. Let us start with advanced indexing.

If the indexing object (i.e., the item between the brackets) is a non-tuple sequence object, another Numpy array (of type integer or boolean), or a tuple with at least one sequence object or Numpy array, then indexing creates copies. For the above example, to extend and copy an existing array in Numpy, you have to do something like the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figu_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figu_HTML.png)Because of advanced indexing, the variable y has its own memory because the relevant parts of x were copied. To prove it, we assign a new element to x and see that y is not updated:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figv_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figv_HTML.png)However, if we start over and construct y by slicing (which makes it a view) as shown below, then the change we made *does* affect y because a view is just a window into the same memory:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figw_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figw_HTML.png)Note that if you want to explicitly force a copy without any indexing tricks, you can do y=x.copy( ) . The code below works through another example of advanced indexing versus slicing:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figx_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figx_HTML.png)

In this example, y is a copy, not a view, because it was created using advanced indexing, whereas z was created using slicing. Thus, even though y and z have the same entries, only z is affected by changes to x. Note that the flags.ownsdata property of Numpy arrays can help sort this out until you get used to it.

Overlapping Numpy ArraysManipulating memory using views is particularly powerful for signal and image processing algorithms that require overlapping fragments of memory. The following is an example of how to use advanced Numpy to create overlapping blocks that do not actually consume additional memory,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figy_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figy_HTML.png)The above code creates a range of integers and then overlaps the entries to create a 7x4 Numpy array. The final argument in the as_strided function are the strides, which are the steps in bytes to move in the row and column dimensions, respectively. Thus, the resulting array steps four bytes in the column dimension and eight bytes in the row dimension. Because the integer elements in the Numpy array are four bytes, this is equivalent to moving by one element in the column dimension and by two elements in the row dimension. The second row in the Numpy array starts at eight bytes (two elements) from the first entry (i.e., 2) and then proceeds by four bytes (by one element) in the column dimension (i.e., 2,3,4,5). The important part is that memory is re-used in the resulting 7x4 Numpy array. The code below demonstrates this by reassigning elements in the original x array. The changes show up in the y array because they point at the same allocated memory:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figz_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figz_HTML.png)Bear in mind that as_strided does *not* check that you stay within memory block bounds. So, if the size of the target matrix is not filled by the available data, the remaining elements will come from whatever bytes are at that memory location. In other words, there is no default filling by zeros or other strategy that defends memory block bounds. One defense is to explicitly control the dimensions as in the following code:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaa_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaa_HTML.png)

## 4.7 Numpy Memory Data Structures

Let us examine the following data structure typedef in the Numpy source code:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figab_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figab_HTML.png)Let us create a Numpy array of 16-bit integers and explore it:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figac_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figac_HTML.png)We can see the raw data using the x.data attribute,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figad_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figad_HTML.png)Notice the orientation of the bytes. Now, change the dtype to unsigned two-byte big-endian integer,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figae_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figae_HTML.png)Again notice the orientation of the bytes. This is what little/big endian means for data in memory. We can create Numpy arrays from bytes directly using frombuffer, as in the following. Note the effect of using different dtypes,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaf_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaf_HTML.png)Once a ndarray is created, you can re-cast it to a different dtype or change the dtype of the view. Roughly speaking, casting copies data. For example,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figag_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figag_HTML.png)Alternatively, we can re-interpret the data using a view,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figah_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figah_HTML.png)

Note that y is not new memory, it is just referencing the existing memory and re-interpreting it using a different dtype.

Numpy Memory StridesThe strides of the typedef above concern how Numpy moves between and across arrays. A *stride* is the number of bytes to reach the next consecutive array element. There is one stride per dimension. Consider the following Numpy array:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figai_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figai_HTML.png)Thus, if we want to index x[1,2], we have to use the following offset:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaj_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaj_HTML.png)Numpy supports C-order (i.e., column-wise) and Fortran-order (i.e., row-wise). For example,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figak_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figak_HTML.png)Note the difference between the strides for the two orderings. For C-order, it takes 3 bytes to move between the rows and 1 byte to move between columns, whereas for Fortran-order, it takes 1 byte to move between rows, but 2 bytes to move between columns. This pattern continues for higher dimensions:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figal_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figal_HTML.png)To get the [1,2,3] element using byte offsets, we can do the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figam_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figam_HTML.png)Once again, creating views by slicing just changes the stride!![../images/463775_1_En_4_Chapter/463775_1_En_4_Figan_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figan_HTML.png)Transposing also just swaps the stride,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figao_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figao_HTML.png)

In general, reshaping does *not* just alter the stride but may sometimes make copies of the data. The memory layout (i.e., strides) can affect performance because of the CPU cache. The CPU pulls in data from main memory in blocks so that if many items can consecutively be operated on in a single block then that reduces the number of transfers needed from main memory that speeds up computation.

## 4.8 Array Element-Wise Operations

The usual pairwise arithmetic operations are element-wise in Numpy:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figap_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figap_HTML.png)**Programming Tip: Beware Numpy in-place Operations**

It is easy to mess up in-place operations such as x -= x.T for Numpy arrays so these should be avoided in general and can lead to hard-to-find bugs later.

## 4.9 Universal Functions

Now that we know how to create and manipulate Numpy arrays, let us consider how to compute with other Numpy features. Universal functions (*ufuncs*) are Numpy functions that are optimized to compute Numpy arrays at the C-level (i.e., outside the Python interpreter). Let us compute the trigonometric sine:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaq_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaq_HTML.png)Note that Python has a built-in math module with its own sine function:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figar_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figar_HTML.png)The output is a list, not a Numpy array, and to process all the elements of a, we had to use the list comprehensions to compute the sine. This is because Python’s math function only works one at a time with each member of the array. Numpy’s sine function does not need these extra semantics because the computing runs in the Numpy C-code *outside* of the Python interpreter. This is where Numpy’s 200–300 times speed-up over plain Python code comes from. So, doing the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figas_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figas_HTML.png)entirely defeats the purpose of using Numpy. Always use Numpy ufuncs whenever possible!![../images/463775_1_En_4_Chapter/463775_1_En_4_Figat_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figat_HTML.png)

## 4.10 Numpy Data Input/Output

Numpy makes it easy to move data in and out of files:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figau_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figau_HTML.png)

Numpy arrays can be saved with the corresponding np.savetxt function.

## 4.11 Linear Algebra

Numpy has direct access to the proven LAPACK/BLAS linear algebra code. The main entryway to linear algebra functions in Numpy is via the linalg submodule,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figav_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figav_HTML.png)To get matrix row–column products, you can use the matrix object,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaw_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaw_HTML.png)More generally, you can use Numpy’s dot product,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figax_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figax_HTML.png)The advantage of dot is that it works in arbitrary dimensions. This is handy for tensor-like contractions (see Numpy tensordot for more info). Since Python 3.6, there is also the @ notation for Numpy matrix multiplication![../images/463775_1_En_4_Chapter/463775_1_En_4_Figay_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figay_HTML.png)

## 4.12 Broadcasting

Broadcasting is incredibly powerful, but it takes time to understand. Quoting from the *Guide to NumPy* by Travis Oliphant [[1](https://doi.org/10.1007/978-3-030-68952-0)]:

1.  1.

    All input arrays with ndim smaller than the input array of largest ndim have 1’s pre-pended to their shapes.

2.  2.

    The size in each dimension of the output shape is the maximum of all the input shapes in that dimension.

3.  3.

    An input can be used in the calculation if it is the shape in a particular dimension either matches the output shape or has value exactly 1.

4.  4.

    If an input has a dimension size of 1 in its shape, the first data entry in that dimension will be used for all calculations along that dimension. In other words, the stepping machinery of the ufunc will simply not step along that dimension when otherwise needed (the stride will be 0 for that dimension).

An easier way to think about these rules is the following:

1.  1.

    If the array shapes have different lengths, then left-pad the smaller shape with ones.

2.  2.

    If any corresponding dimension does not match, make copies along the 1-dimension.

3.  3.

    If any corresponding dimension does not have a one in it, raise an error.

Some examples will help. Consider these two arrays:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figaz_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figaz_HTML.png)and you want to compute the element-wise product of these. The problem is that this operation is not defined for arrays of different shapes. We can define what this element-wise product means in this case with the following loop,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figba_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figba_HTML.png)But now we have lost the input dimensions of x and y. We can conserve these by reshaping the output as follows:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbb_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbb_HTML.png)Another way to think about what we have just computed is as the matrix outer product,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbc_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbc_HTML.png)But how can you generalize this to handle multiple dimensions? Let us consider adding a *singleton* dimension to y as![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbd_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbd_HTML.png)We can use np.newaxis instead of None for readability. Now, if we try this directly, broadcasting will handle the incompatible dimensions by making copies along the singleton dimension:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbe_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbe_HTML.png)and this works with more complicated expressions:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbf_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbf_HTML.png)But what if you do not like the shape of the resulting array?![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbg_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbg_HTML.png)Now, let us consider a bigger example![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbh_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbh_HTML.png)where you want to element-wise multiply these two together. The result will be a 2 x 4 x 3 x 5 multidimensional matrix:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbi_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbi_HTML.png)Let us unpack this one at a time and see what broadcasting is doing with each multiplication,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbj_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbj_HTML.png)We can sum the items along any dimension with the axis keyword argument,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbk_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbk_HTML.png)**Abbreviating Loops with Broadcasting**Using broadcasting, compute the number of ways a quarter (i.e., 25 cents) can be split into pennies, nickels, and dimes:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbl_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbl_HTML.png)This can be done in *one* line with broadcasting:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbm_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbm_HTML.png)

This means the nested for loops above are equivalent to Numpy broadcasting so whenever you see this nested loop pattern, it may be an opportunity for broadcasting.

## 4.13 Masked Arrays

Numpy also allows for masking sections of Numpy arrays. This is very popular in image processing:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbn_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbn_HTML.png)**Making Numpy Arrays from Custom Objects**To make custom objects compatible with Numpy arrays, we have to define the __array__ method:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbo_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbo_HTML.png)

## 4.14 Floating Point Numbers

There are precision limitations when representing floating point numbers on a computer with finite memory. For example, the following shows these limitations when adding two simple numbers,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbp_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbp_HTML.png)Why is the output not 0.3? The issue is the floating point representation of the two numbers and the algorithm that adds them. To represent an integer in binary, we just write it out in powers of 2. For example, 230 = (11100110)[2]. Python can do this conversion using string formatting,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbq_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbq_HTML.png)

To add integers, we just add up the corresponding bits and fit them into the allowable number of bits. Unless there is an overflow (the results cannot be represented with that number of bits), then there is no problem. Representing floating point is trickier because we have to represent these numbers as binary fractions. The IEEE 754 standard requires that floating point numbers to be represented as ± *C* × 2^(*E*), where C is the significand (*mantissa*) and E is the exponent.

To represent a regular decimal fraction as a binary fraction, we need to compute the expansion of the fraction in the following form *a* [1]∕2 + *a* [2]∕2² + *a* [3]∕2³... In other words, we need to find the *a* [*i*] coefficients. We can do this using the same process we would use for a decimal fraction: just keep dividing by the fractional powers of 1∕2 and keep track of the whole and fractional parts. Python’s divmod function can do most of the work for this. For example, to represent 0.125 as a binary fraction,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbr_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbr_HTML.png)The first item in the tuple is the quotient and the other is the remainder. If the quotient was greater than 1, then the corresponding *a* [*i*] term is one and is zero otherwise. For this example, we have *a* [1] = 0\. To get the next term in the expansion, we just keep multiplying by 2, which moves us rightward along the expansion to *a* [*i*+1] and so on. Then,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbs_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbs_HTML.png)

The algorithm stops when the remainder term is zero. Thus, we have that 0.125 = (0.001)[2]. The specification requires that the leading term in the expansion be one. Thus, we have 0.125 = (1.000) × 2^(−3). This means the significand is 1 and the exponent is -3.

Now, let us get back to our main problem 0.1+0.2 by developing the representation 0.1 by coding up the individual steps above:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbt_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbt_HTML.png)Note that the representation has an infinitely repeating pattern. This means that we have ![ $$(1.\overline {1001})_2 \times 2^{-4}$$ ](images/463775_1_En_4_Chapter/463775_1_En_4_Chapter_TeX_IEq1.png). The IEEE standard does not have a way to represent infinitely repeating sequences. Nonetheless, we can compute this:![ $$\displaystyle \begin{aligned}\sum_{n=1}^\infty \frac{1}{2^{4 n-3}} +\frac{1}{2^{4 n}} = \frac{3}{5} \end{aligned}$$ ](images/463775_1_En_4_Chapter/463775_1_En_4_Chapter_TeX_Equa.png)Thus, 0.1 ≈ 1.6 × 2^(−4). Per the IEEE 754 standard, for float type, we have 24 bits for the significand and 23 bits for the fractional part. Because we cannot represent the infinitely repeating sequence, we have to round off at 23 bits, 10011001100110011001101. Thus, whereas the significand’s representation used to be 1.6, with this rounding, it is now![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbu_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbu_HTML.png)Thus, we now have 0.1 ≈ 1.600000023841858 × 2^(−4) = 0.10000000149011612\. For the 0.2 expansion, we have the same repeating sequence with a different exponent, so that we have 0.2 ≈ 1.600000023841858 × 2^(−3) = 0.20000000298023224. To add 0.1+0.2 in binary, we must adjust the exponents until they match the higher of the two. Thus,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbv_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbv_HTML.png)Now, the sum has to be scaled back to fit into the significand’s available bits so the result is 1.00110011001100110011010 with exponent -2. Computing this in the usual way as shown below gives the result:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbw_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbw_HTML.png)which matches what we get with numpy![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbx_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbx_HTML.png)

The entire process proceeds the same for 64-bit floats. Python has fractions and decimal modules that allow more exact number representations. The decimal module is particularly important for certain financial computations.

Round-off Error

Let us consider the example of adding 100,000,000 and 10 in 32-bit floating point.

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figby_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figby_HTML.png)This means that 100, 000, 000 = (1.01111101011110000100000000)[2] × 2^(26). Likewise, 10 = (1.010)[2] × 2³. To add these, we have to make the exponents match as in the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figbz_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figbz_HTML.png)Now, we have to round off because we only have 23 bits to the right of the decimal point and obtain 1.0111110101111000010000, thus losing the trailing 10 bits. This effectively makes the decimal 10 = (1010)[2] we started out with become 8 = (1000)[2]. Thus, using Numpy again,![../images/463775_1_En_4_Chapter/463775_1_En_4_Figca_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figca_HTML.png)The problem here is that the order of magnitude between the two numbers was so great that it resulted in loss in the significand’s bits as the smaller number was right-shifted. When summing numbers like these, the Kahan summation algorithm (see math.fsum( ) ) can effectively manage these round-off errors:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcb_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcb_HTML.png)Cancellation Error

Cancellation error (loss of significance) results when two nearly equal floating point numbers are subtracted. Let us consider subtracting 0.1111112 and 0.1111111. As binary fractions, we have the following:

![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcc_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcc_HTML.png)As a binary fraction, this is 1.11 with exponent -23 or (1.75)[10] × 2^(−23) ≈ 0.00000010430812836\. In Numpy, this loss of precision is shown in the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcd_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcd_HTML.png)

To sum up, when using floating point, you must check for approximate equality using something like Numpy allclose instead of the usual Python equality (i.e., ==) sign. This enforces error bounds instead of strict equality. Whenever practicable, use fixed scaling to employ integer values instead of decimal fractions. Double precision 64-bit floating point numbers are much better than single precision and, while not eliminating these problems, effectively kick the can down the road for all but the strictest precision requirements. The Kahan algorithm is effective for summing floating point numbers across very large data without accruing round-off errors. To minimize cancellation errors, re-factor the calculation to avoid subtracting two nearly equal numbers.

**Programming Tip:** **decimal** **Module**

Python has a built-in decimal module that uses a different method to manage floating point numbers, especially for financial calculations. The downside is that decimal is much slower than the IEEE standard for floating point described here.

## 4.15 Advanced Numpy dtypes

Numpy dtypes can also help read structured sections of binary data files. For example, a WAV file has a 44-byte header format:

  Item                Description  ------------------- ---------------------------------------  chunk_id           "RIFF"  chunk_size         4-byte unsigned little-endian integer  format              "WAVE"  fmt_id             "fmt"  fmt_size           4-byte unsigned little-endian integer  audio_fmt          2-byte unsigned little-endian integer  num_channels       2-byte unsigned little-endian integer  sample_rate        4-byte unsigned little-endian integer  byte_rate          4-byte unsigned little-endian integer  block_align        2-byte unsigned little-endian integer  bits_per_sample   2-byte unsigned little-endian integer  data_id            "data"  data_size          4-byte unsigned little-endian integerYou can open this test sample file off the web using the following code to get the first four bytes of the chunk_id:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figce_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figce_HTML.png)Reading the next four little-endian bytes gives the chunk_size:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcf_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcf_HTML.png)Note that there is an issue of the endianness of the returned bytes. We can get next four bytes as follows:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcg_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcg_HTML.png)Continuing like this, we could get the rest of the header, but it is better to use the following custom dtype:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figch_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figch_HTML.png)Then, we start all over and do the following but with urlretrieve, which writes the temporary file that Numpy needs:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figci_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figci_HTML.png)

Note that the output neatly encapsulates the individual bytes with their corresponding endian issues. Now that we have the header that tells us how many bytes are in the data, and we can read the rest of the data and process it correctly using the other header fields.

**Formatting Numpy Arrays**Sometimes Numpy arrays can get very dense to view. The np.set_printoptions function can help reduce the visual clutter by providing custom formatting options for the different Numpy data types. Keep in mind that is a formatting issue and none of the underlying data is changed. For example, to change the representation of floating point Numpy arrays to % 3.2f, we can do the following:![../images/463775_1_En_4_Chapter/463775_1_En_4_Figcj_HTML.png](images/463775_1_En_4_Chapter/463775_1_En_4_Figcj_HTML.png)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_5](https://doi.org/10.1007/978-3-030-68952-0_5)

# 5. Pandas

José Unpingco^([1](#463775_1_En_5_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsSeriesDataFrameReindexingIndexingBroadcastingCategoricalsMergeMemory usageDisplaying DataFramesMultiIndexPipesDatabasesCustomizingRolling and filling

Pandas is a powerful module that is optimized on top of Numpy and provides a set of data structures particularly suited to time-series and spreadsheet-style data analysis (think of pivot tables in Excel). If you are familiar with the R statistical package, then you can think of Pandas as providing a Numpy-powered DataFrame for Python. Pandas provides a DataFrame object (among others) built on a Numpy platform to ease data manipulation (especially for time-series) for statistical processing. Pandas is particularly popular in quantitative finance. Key features of Pandas include fast data manipulation and alignment, tools for exchanging data between different formats and between SQL databases, handling missing data, and cleaning up messy data.

## 5.1 Using Series

The easiest way to think about Pandas Series objects is as a container for two Numpy arrays, one for the index and the other for the data. Recall that Numpy arrays already have integer-indexing just like regular Python lists.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figa_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figa_HTML.png)This object can be indexed in plain Numpy style,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figb_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figb_HTML.png)We can also get the Numpy arrays directly,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figc_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figc_HTML.png)Unlike Numpy arrays, you can have mixed types,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figd_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figd_HTML.png)Beware that mixed types in a single column can lead to downstream inefficiencies and other problems. The index in the pd.Series generalizes beyond integer-indexing. For example,![../images/463775_1_En_5_Chapter/463775_1_En_5_Fige_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fige_HTML.png)Because of its legacy as a financial data (i.e., stock prices) processing tool, Pandas is *really* good at managing time-series![../images/463775_1_En_5_Chapter/463775_1_En_5_Figf_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figf_HTML.png)You can do some basic descriptive statistics on the data (not the index!) right away![../images/463775_1_En_5_Chapter/463775_1_En_5_Figg_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figg_HTML.png)You can also plot (see Fig. [5.1](#463775_1_En_5_Chapter.xhtml_Fig1)) the Series using its methods:![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig1_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fig1_HTML.png)

Fig. 5.1

Quick plot of Series object

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figh_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figh_HTML.png)Data can be summarized by the index. For example, to count the individual days of the week for which we had data:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figi_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figi_HTML.png)Note that the convention 0 is Monday, 1 is Tuesday, and so forth. Thus, there was only one Sunday (day 6) in the dataset. The groupby method partitions the data into disjoint groups based on the predicate given via the by keyword argument. Consider the following Series,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figj_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figj_HTML.png)Let us group it in the following according to whether the elements in the values are even or odd using the modulus (% ) operator,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figk_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figk_HTML.png)The first line groups the elements of the Series object by whether or not the index is even or odd. The lambda function returns 0 or 1 depending on whether or not the corresponding index is even or odd, respectively. The next line shows the 0 (i.e., even) group and then the one after shows the 1 (odd) group. Now that we have separate groups, and we can perform a wide variety of summarizations on each to reduce it to a single value. For example, in the following, we get the maximum value of each group:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figl_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figl_HTML.png)

Note that the operation above returns another Series object with an index corresponding to the [0,1] elements. There will be as many groups as there are unique outputs of the by function.

## 5.2 Using DataFrame

While the Series object can be thought of as encapsulating two Numpy arrays (index and values), the Pandas DataFrame is an encapsulation of group of Series objects that share a *single* index. We can create a DataFrame with dictionaries as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figm_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figm_HTML.png)Note that the keys in the input dictionary are now the column headings (labels) of the DataFrame, with each corresponding column matching the list of corresponding values from the dictionary. Like the Series object, the DataFrame also has an index, which is the [0,1,2,3] column on the far left. We can extract elements from each column using the iloc, which ignore the given index and return to traditional Numpy slicing,![../images/463775_1_En_5_Chapter/463775_1_En_5_Fign_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fign_HTML.png)or by directly slicing or by using the *dot* notation as shown below:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figo_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figo_HTML.png)**Programming Tip: Spaces in Column Names**

As long as the names of the columns in the DataFrame do *not* contain spaces or other eval-able syntax like hyphens, you can use the dot notation attribute-style access to the column values. You can report the column names using df.columns.

Subsequent operations on the DataFrame preserve its column-wise structure as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figp_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figp_HTML.png)where each column was totaled. Grouping and aggregating with the DataFrame is even more powerful than with Series. Let us construct the following DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figq_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figq_HTML.png)In the above DataFrame, note that the col1 column has only two *distinct* entries. We can group the data using this column as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figr_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figr_HTML.png)Note that each group corresponds to entries for which col1 was either of its two values. Now that we have grouped on col1, as with the Series object, we can also functionally summarize each of the groups as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figs_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figs_HTML.png)

where the sum is applied across each of the dataframes present in each group. Note that the index of the output above is each of the values in the original col1.

The DataFrame can compute new columns based on the existing columns using the eval method as shown below:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figt_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figt_HTML.png)Note that you can assign the output to a new column to the DataFrame as shown. We can group by multiple columns as shown below:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figu_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figu_HTML.png)Doing the sum operation on each group gives the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figv_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figv_HTML.png)This output is much more complicated than anything we have seen so far, so let us carefully walk through it. Below the headers, the first row 2 1 1 indicates that for sum_col=2 and for all values of col1 (namely, just the value 1), the value of col2 is 1. For the next row, the same pattern applies except that for sum_col=3, there are now two values for col1, namely 0 and 1, which each have their corresponding two values for the sum operation in col2. This layered display is one way to look at the result. Note that the layers above are not uniform. Alternatively, we can unstack this result to obtain the following tabular view of the previous result:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figw_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figw_HTML.png)

The NaN values indicate positions in the table where there is no entry. For example, for the pair (sum_col=2,col2=0), there is no corresponding value in the DataFrame, as you may verify by looking at the penultimate code block. There is also no entry corresponding to the (sum_col=4,col2=1) pair. Thus, this shows that the original presentation in the penultimate code block is the same as this one, just without the above-mentioned missing entries indicated by NaN.

Let us continue with indexing dataframes.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figx_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figx_HTML.png)Now, you can access each of the columns by name, as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figy_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figy_HTML.png)Or, using a quicker attribute-style notation![../images/463775_1_En_5_Chapter/463775_1_En_5_Figz_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figz_HTML.png)Now, we can do some basic computing and indexing.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaa_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaa_HTML.png)

## 5.3 Reindexing

A DataFrame or Series has an index that can align data using reindexing,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figab_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figab_HTML.png)Note how the newly created Series object has a new index and fills in missing items with NaN. You can fill in by other values by using the fill_value keyword argument in reindex. It is also possible to do back-filling and forward-filling (ffill) of values when working with ordered data as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figac_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figac_HTML.png)More complicated interpolation methods are possible, but not directly using reindex. Reindexing also applies to dataframes, but in either or both of the two dimensions.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figad_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figad_HTML.png)Now, we can reindex this by the index as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figae_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figae_HTML.png)Note how the missing z element has been filled in as with the prior Series object. The same behavior applies to reindexing the columns as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaf_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaf_HTML.png)

Again, we have the same filling behavior, now just applied to the columns. The same back-filling and forward-filling works with ordered columns/indices as before.

## 5.4 Deleting Items

Returning to our previous Series object,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figag_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figag_HTML.png)To get rid of the data at the ’a’ index, we can use the drop method that will return a new Series object with the specified data removed,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figah_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figah_HTML.png)Bear in mind this is a *new* Series object unless we use the inplace keyword argument or explicitly using del,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figai_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figai_HTML.png)The same pattern applies to DataFrames.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaj_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaj_HTML.png)Or, along the column dimension,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figak_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figak_HTML.png)

Again, the same comments regarding using del and inplace also apply for DataFrames.

## 5.5 Advanced Indexing

Pandas provides very powerful and fast slicing,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figal_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figal_HTML.png)Note that unlike regular Python indexing, *both* endpoints are included here when slicing with labels. This can also be used to assign values as in the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figam_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figam_HTML.png)Analogous behavior applies to DataFrames.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figan_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figan_HTML.png)You can pick out individual columns without the colon (:).![../images/463775_1_En_5_Chapter/463775_1_En_5_Figao_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figao_HTML.png)Mixing label-based slices with Numpy-like colon slicing is possible using loc,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figap_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figap_HTML.png)The idea is that the first argument to loc indexes the rows and the second indexes the columns. Heuristics allow for Numpy-like indexing without worrying about the labels. You can go back to plain Numpy indexing with iloc.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaq_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaq_HTML.png)

## 5.6 Broadcasting and Data Alignment

The main thing to keep in mind when operating on one or more Series or DataFrame objects is that the index always aligns the computation.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figar_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figar_HTML.png)Note that y is missing one of the indices in x, so when we add them,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figas_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figas_HTML.png)Note that because y was missing one of the indices, it was filled in with a NaN. This behavior also applies to dataframes,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figat_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figat_HTML.png)Note that the non-overlapping elements are filled in with NaN. For simple operations, you can specify the fill value using the named operation. For example, in the last case,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figau_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figau_HTML.png)![../images/463775_1_En_5_Chapter/463775_1_En_5_Figav_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figav_HTML.png)When we add this Series object with the full DataFrame, we obtain the following:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaw_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaw_HTML.png)Compare this to the original DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figax_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figax_HTML.png)This shows that the Series object was broadcast down the rows, aligning with the columns in the DataFrame. Here is an example of a different Series object that is missing some of the columns in the DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figay_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figay_HTML.png)

Note that the broadcasting still happens down the rows, aligning with the columns, but fills in the missing entries with NaN.

Here is a quick Python test that uses regular expressions to test for relatively small prime numbers,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figaz_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figaz_HTML.png)Now, we can find which column label has the most prime numbers in it![../images/463775_1_En_5_Chapter/463775_1_En_5_Figba_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figba_HTML.png)The booleans are automatically cast in the sum below:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbb_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbb_HTML.png)

This just scratches the surface of the kinds of fluid data analysis that are almost automatic using Pandas.

**Programming Tip: Pandas Performance**

Pandas groupby, apply, and applymap are flexible and powerful, but Pandas has to evaluate them in the Python interpreter and *not* in the optimized Pandas code, which results in significant slowdown. Thus, it is always best to use the functions that are built into Pandas itself instead defining pure Python functions to feed into these methods.

## 5.7 Categorical and Merging

Pandas supports a few relational algebraic operations like table joins.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbc_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbc_HTML.png)The table join is implemented in the merge function.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbd_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbd_HTML.png)The on keyword argument says to merge the two DataFrames where they have matching corresponding entries in the A column. Note that the index was not preserved in the merge. To make things more interesting, let us make the ef DataFrame different by dropping one of the rows,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbe_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbe_HTML.png)Now, let us try the merge again.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbf_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbf_HTML.png)Note that only the elements of A that match both DataFrames (i.e., are in the intersection of both) are preserved. We can alter this by using the how keyword argument.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbg_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbg_HTML.png)The how=left keyword argument tells the join to keep all the keys on the left DataFrame (df in this case) and fill in with NaN wherever missing in the right DataFrame (ef). If ef has elements along A that are absent in df, then these would disappear,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbh_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbh_HTML.png)![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbi_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbi_HTML.png)Likewise, we can do how=right to use the right DataFrame keys,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbj_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbj_HTML.png)We can use how=outer to get the union of the keys,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbk_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbk_HTML.png)Another common task is to split continuous data into discrete bins.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbl_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbl_HTML.png)The pd.cut function takes the data in the array and puts them into the categorical variable cats.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbm_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbm_HTML.png)The half-open intervals indicate the bounds of each category. You can change the parity of the intervals by passing the right=False keyword argument.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbn_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbn_HTML.png)The -1 above means that the 0 is not included in either of the two categories because the interval is open on the left. You can count the number of elements in each category as shown next,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbo_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbo_HTML.png)Descriptive names for each category can be passed using the labels keyword argument.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbp_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbp_HTML.png)Note that if you pass an integer argument for bins, it will automatically split into equal-sized categories. The qcut function is very similar except that it splits on quartiles.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbq_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbq_HTML.png)

## 5.8 Memory Usage and dtypes

You will find yourself processing a *lot* of data with Pandas. Here are some tips to do that efficiently. First, we need the Penguins dataset from Seaborn,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbr_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbr_HTML.png)This is not a particularly big dataset, but it will suffice. Let us examine the dtypes of the DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbs_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbs_HTML.png)Notice that some of these are marked object. This is usually means inefficiency because this generalized dtype may consume an inordinate amount of memory. Pandas comes with a simple way to assess the memory consumption of your DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbt_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbt_HTML.png)Now, we have an idea of our memory consumption for this DataFrame, and we can improve it by changing the dtypes. The categorical type we discussed previously can be specified as a new dtype for the sex column,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbu_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbu_HTML.png)This results in almost a 40 times reduction in memory for this, which may be significant if the DataFrame had thousands of rows, for example. This works because there are many more rows than distinct values in the sex column. Let us continue using category as the dtype for the species and island columns.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbv_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbv_HTML.png)To compare, we can put these side-by-side into a new DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbw_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbw_HTML.png)This shows a much smaller memory footprint for the columns that we changed to categorical dtype. We can also change the numerical types from the default float64, if we do not need that level of precision. For example, the flipper_length_mm column is measured in millimeters and there is no fractional part to any of the measurements. Thus, we can change that column as the following dtype and save four times the memory,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbx_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbx_HTML.png)Here is the summary again,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figby_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figby_HTML.png)

Thus, by changing the default object dtype to other smaller dtypes can result in significant savings and potentially speed up downstream processing for dataframes. This is particularly true when scraping data from the web directly into dataframes using pd.read_html, which, even though the data looks numerical on the webpage, will typically result in the unnecessarily heavy object dtype.

## 5.9 Common Operations

A common problem is how to split a string column into components. For example,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figbz_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figbz_HTML.png)The key step is the expand keyword argument that converts the result into a DataFrame. The result can be assigned into the same DataFrame using the following,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figca_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figca_HTML.png)Note that failing to use the expand keyword argument results in an output list instead of a DataFrame![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcb_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcb_HTML.png)This can be fixed by using apply on the output to convert from a list into a Series object as shown,^([⁹](#fn9))![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcc_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcc_HTML.png)

The apply method is one of the most powerful and general DataFrame methods. It operates on the individual columns (i.e., pd.Series) objects of the DataFrame. Unlike the applymap method that leaves the shape of the DataFrame unchanged, the apply method can return objects of a different shape. For example, doing something like df.apply( lambda i:i[i>3]) on a DataFrame with numeric rows will return a small truncated NaN-filled DataFrame. Further, the df.apply( raw=True) keyword argument speeds up the method by operating directly on the underlying Numpy array in the DataFrame columns. This means that the ’apply’ method processes the Numpy arrays directly instead of the usual ’pd.Series’ objects.

The transform method is closely related to apply but must produce an output DataFrame of the same dimensions. For example,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcd_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcd_HTML.png)We can group by ’A’ and reduce using the usual aggregation,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figce_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figce_HTML.png)But by using .transform( ) we can broadcast the results to their respective places in the original DataFrame.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcf_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcf_HTML.png)The describe DataFrame method is useful for summarizing a given DataFrame, as shown below,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcg_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcg_HTML.png)It is often useful to get rid of accidental duplicated entries.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figch_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figch_HTML.png)

The keep keyword argument decides which of the duplicated entries to retain.

## 5.10 Displaying DataFrames

Pandas has the set_option method to change the visual display of DataFrames while *not* altering the corresponding data elements.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figci_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figci_HTML.png)Note that the argument is a callable that produces the formatted string. These custom settings can be undone with reset_option, as in![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcj_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcj_HTML.png)The chop option is handy for trimming excessive display precision,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figck_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figck_HTML.png)Within the Jupyter Notebook, formatting can utilize HTML elements with the style.format DataFrame method. For example, as shown in Fig. [5.2](#463775_1_En_5_Chapter.xhtml_Fig2),![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig2_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fig2_HTML.png)

Fig. 5.2

HTML-highlighted items in DataFrame

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcl_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcl_HTML.png)formats the resulting table with the minimum closing price highlighted in red and the maximum closing price highlighted in green. Providing these kinds of quick visual cues is critically important for picking out key data elements. Note that the parenthesis above is for using the newlines to separate the dot methods, which is a style inherited from the R DataFrame. The key step is to expose the style formatting with format( ) and then use its methods to style the resulting HTML table in Jupyter Notebook. The following changes the color-wise visual gradient of the Volume column as in Fig. [5.3](#463775_1_En_5_Chapter.xhtml_Fig3).![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig3_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fig3_HTML.png)

Fig. 5.3

Custom color gradients for HTML DataFrame rendering

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcm_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcm_HTML.png)Background barcharts can also be embedded in the table representation in Jupyter Notebook, as in the following (see Fig. [5.4](#463775_1_En_5_Chapter.xhtml_Fig4)),![../images/463775_1_En_5_Chapter/463775_1_En_5_Fig4_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Fig4_HTML.png)

Fig. 5.4

Customized background barcharts for DataFrame

![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcn_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcn_HTML.png)

## 5.11 Multi-index

We encountered the Pandas MultiIndex when using groupby with multiple columns, but these can be created separately:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figco_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figco_HTML.png)which is more compact than the following,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcp_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcp_HTML.png)But recall that we did not give the index a name when we created it, which explains the uniformative headers, level_0 and level_1. We can swap the two levels of the index in the DataFrame,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcq_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcq_HTML.png)The pd.IndexSlice makes it much easier to index the DataFrame using the loc accessor,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcr_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcr_HTML.png)Note that there can be many more levels to a multi-index. These can also go in the column index,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcs_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcs_HTML.png)You can use pd.IndexSlice for both the columns and rows,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figct_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figct_HTML.png)It is helpful to add names to the levels of the index,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcu_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcu_HTML.png)Even with these complicated multi-indices on the rows/columns, the groupby method still works, but with a full specification of the particular column as ( ’B’,2) ,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcv_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcv_HTML.png)To understand how this works, take the column slice and examine its unique elements. This explains the values in the resulting row index of the output.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcw_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcw_HTML.png)Now, we have to examine the partitions that are created in the DataFrame by each of these values such as:![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcx_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcx_HTML.png)and then summing over these groups produces the final output. You can also use the apply function on the group to calculate non-scalar output. For example, to subtract the minimum of each element in the group we can do the following,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcy_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcy_HTML.png)

## 5.12 Pipes

Pandas implements method-chaining with the pipe function. Even though this is un-Pythonic, it is easier than composing functions together that manipulate dataframes from end-to-end.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figcz_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figcz_HTML.png)Suppose we need to find the cases for which the sum of the columns is an odd number. We can create an intermediate throw-away variable t using assign and then extract the corresponding section of the DataFrame as in the following,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figda_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figda_HTML.png)

The assign method takes either a function whose argument is the DataFrame itself or the named DataFrame. The query method then filters the intermediate result according to the oddness of t and the final step is to remove the t variable that we no longer need in the output.

## 5.13 Data Files and Databases

Pandas has powerful I/O utilities for manipulating Excel and CSV spreadsheets.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdb_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdb_HTML.png)

You will find that the given spreadsheet has the dates formatted according to Excel’s internal date representation.

If you have PyTables installed, you can write to HDFStore. You can also manipulate HDF5 directly from PyTables.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdc_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdc_HTML.png)You can later read this using![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdd_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdd_HTML.png)to get your data back. You can create a SQLite database right away because SQLite is included with Python itself.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figde_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figde_HTML.png)Now, we can reload from the database using the usual relational algebra![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdf_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdf_HTML.png)

## 5.14 Customizing Pandas

Since Pandas 0.23, we have extensions.register_dataframe_accessor, which allows for easy extension of Pandas Dataframes/Series without subclassing.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdg_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdg_HTML.png)The following code defines a custom accessor that behaves as if it is a native DataFrame method.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdh_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdh_HTML.png)Now, with that established, we can use our new method prefixed with the custom namespace, as in the following,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdi_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdi_HTML.png)

Importantly, you can use any word you want besides custom. You just have to specify it in the decorator. The analogous register_series_accessor does the same thing for Series objects and the register_index_accessor for Index objects.^([^(10)](#fn10))

## 5.15 Rolling and Filling Operations

Due to Pandas’ legacy in quantitative finance, many rolling time-series calculations are easy to compute. Let us load some stock price data.![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdj_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdj_HTML.png)We can compute the mean over the trailing three elements,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdk_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdk_HTML.png)Note that we only get valid outputs for a fully filled trailing window. Whether or not the endpoints of the window are used in the calculation is determined by the closed keyword argument. Besides the default rectangular window, other windows such as Blackman and Hamming are available. The df.rolling( ) function produces a Rolling object with methods such as apply, aggregate, and others. Similar to rolling, exponentially weighted windowed calculations can be computed with the ewm( ) method,![../images/463775_1_En_5_Chapter/463775_1_En_5_Figdl_HTML.png](images/463775_1_En_5_Chapter/463775_1_En_5_Figdl_HTML.png)

We have barely scratched the surface of what Pandas is capable of and we have completely ignored its powerful features for managing dates and times. There is much more to learn and the online documentation and tutorials at the main Pandas site are great for learning more.

Footnotes[1](#463775_1_En_5_Chapter.xhtml_Fn1_source)[2](#463775_1_En_5_Chapter.xhtml_Fn2_source)© The Editor(s) (if applicable) and The Author(s), under exclusive license to Springer Nature Switzerland AG 2021J. UnpingcoPython Programming for Data Analysis[https://doi.org/10.1007/978-3-030-68952-0_6](https://doi.org/10.1007/978-3-030-68952-0_6)

# 6. Visualizing Data

José Unpingco^([1](#463775_1_En_6_Chapter.xhtml_Aff2)  )(1)University of California, San Diego, CA, USAKeywordsBokehAltairHoloviewsPlotlySeabornMatplotlib

The following sections discuss visualizing data using key Python modules, but before we get to that, it is important to grasp specific principles of data visualization because these modules can handle the *how* of plotting but not the *what*.

Before building a data visualization, the main thing is to put yourself in the position of the viewer. This part is easy to get wrong because you (as the author) typically have a larger visual vocabulary than the viewer, and, combined with your familiarity with the data, makes you prone to overlook many points of confusion from the viewer’s perspective.

To make this worse, human perception is mainly a figment of the imagination, driven to compensate for the limitations of our physical visual hardware. This means that it is not just beauty that is in the eye of the beholder, but so is your data visualization! Good data science strives to communicate dispassionate facts but our emotional response to visuals is pre-cognitive, meaning that we have already responded to the presentation far before we are consciously aware of doing so. Viewers later justify their initial emotional impressions of the presentation after the fact, rather than seriously coming to a reasoned conclusion. Thus the visualization author must constantly be on guard for such problems.

Nothing we are discussing here is *new* and the visual presentation of quantitative information is a well-established field, worthy of study in its own right. At a minimum, you should be familiar with the perceptual properties of data graphics as a hierarchy in terms of communication accuracy. At the top (i.e., most accurate) is using position to represent data (i.e., scatter plots) because our human visual cognition is very good at picking out clusters of points in the distance. Thus, whenever possible, strive to use position to communicate the most important aspect of your visual. Next in order is length (i.e., barcharts) because we can easily distinguish differences in length, insofar as everything else in the graphic is aligned. After length is angle, which explains why cockpits in airplanes have gauges that all point in the same direction, allowing the pilot to instantly detect when a gauge is amiss because of the angular deflection of the needle. Next is area and then volume, and then density. It is difficult for us to detect whether two circles have the same area unless one is significantly larger than the other. Volume is the worst as it is strongly influenced by shape. If you have every tried to pour a jug of water into a square pan, then you know how hard that is to judge. Color is also hard because color comes with strong emotional baggage that can be distracting, notwithstanding issues of color-blindness.

Thus, the protocol is to figure out what the main message of the data visualization is and then to use the graphical hierarchy to encode that message using position, whenever possible. Collateral messages are then relegated to items further down the hierarchy like angle or color. Then, remove everything else from the visualization that does not contribute to your messages, including default colors, lines, axes, text, or anything else that gets in the way. Keep in mind that the Python visualization modules come with their own defaults, which may not be conducive to your *particular* desired message.

## 6.1 Matplotlib

Matplotlib is the primary visualization tool for scientific graphics in Python. Like all great open-source projects, it originated to satisfy a personal need. At the time of its inception, John Hunter primarily used Matlab for scientific visualization, but as he began to integrate data from disparate sources using Python, he realized he needed a Python solution for visualization, so he wrote the initial version of Matplotlib. Since those early years, Matplotlib has displaced the other competing methods for two-dimensional scientific visualization and today is a very actively maintained project, even without John Hunter, who sadly passed away in 2012\. Further, other projects like seaborn leverage Matplotlib primitives for specialized plotting. In this way, Matplotlib has soaked into the infrastructure of visualization for the Scientific Python community. The key and enduring strength of Matplotlib is its completeness—just about any kind of two-dimensional scientific plot you can think of can be generated, in full publication quality, using Matplotlib, as can be seen with the *John Hunter Excellence in Plotting Contest*.

There are two main conceptual pieces for Matplotlib: the canvas and artists. The canvas can be thought of as the target for the visualization and the artists *draw* on the canvas. To create a canvas in Matplotlib, you can use the plt.figure function shown below. Then, the plt.plot function puts Line2D artists onto the canvas that draw Fig. [6.1](#463775_1_En_6_Chapter.xhtml_Fig1) and are returned as output in a Python list. Later, we will manipulate these returned artists.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig1_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig1_HTML.png)

Fig. 6.1

Basic Matplotlib plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figa_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figa_HTML.png)

Note that if you execute the above in a plain Python interpreter, the process will freeze (or, *block*) at the last line. This is because Matplotlib is preoccupied with rendering the GUI window, which is the ultimate target of the resulting graphic. The plt.show function triggers the artists to render upon the canvas. The reason this comes last is so that the artists can be mustered to render all at once.

Although using these functions is the traditional way to use Matplotlib, the object-oriented interface is more organized and compact. The following re-does the above using the object-oriented style:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figb_HTML.png)

Note that the key step is to use the subplots function to generate objects for the figure window and the axes. Then, plotting commands are thereby attached to the respective ax object. This makes it easier to keep track of multiple visualizations overlaid on the same ax.

### 6.1.1 Setting Defaults

You can set the defaults for plotting using rcParams dictionary![../images/463775_1_En_6_Chapter/463775_1_En_6_Figc_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figc_HTML.png)Alternatively, you could have set the linewidth on a per-line basis using keyword arguments,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figd_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figd_HTML.png)

### 6.1.2 Legends

Legends identify the lines on the plot (see Fig. [6.2](#463775_1_En_6_Chapter.xhtml_Fig2)) and loc indicates the position of the legend.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig2_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig2_HTML.png)

Fig. 6.2

Multiple lines on the same axes with a legend

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fige_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fige_HTML.png)

### 6.1.3 Subplots

The same subplots function permits multiple subplots (see Fig. [6.3](#463775_1_En_6_Chapter.xhtml_Fig3)) with each axis indexed like a Numpy array,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig3_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig3_HTML.png)

Fig. 6.3

Multiple subplots in the same figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figf_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figf_HTML.png)

### 6.1.4 Spines

The rectangle that contains the plots has four so-called *spines*. These are managed with the spines object. In the example below, note that the axs contains a slice-able array of individual axes objects (see Fig. [6.4](#463775_1_En_6_Chapter.xhtml_Fig4)). The subplot on the top left corresponds to axs[0,0]. For this subplot, the spine on the right is made invisible by setting its color to ’none’. Note that for Matplotlib, the string ’none’ is handled differently than the usual Python None. The spine at the bottom is moved to the center using set_position and the positions of the ticks are assigned with set_ticks_position.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig4_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig4_HTML.png)

Fig. 6.4

Spines refer to the frame edges and can be moved within the figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figg_HTML.png)The next subplot on the bottom left, axes[1,0] has the bottom spine moved to the ’zero’ position of the data.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figh_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figh_HTML.png)The next subplot on the top right, axes[0,1] has the bottom spine moved to the 0.1 position of the axes coordinate system with the left spine at the 0.6 position of the axes coordinate system (more about coordinate systems later).![../images/463775_1_En_6_Chapter/463775_1_En_6_Figi_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figi_HTML.png)

### 6.1.5 Sharing Axes

The subplots function also allows sharing of individual axes between plots using sharex and sharey (see Fig. [6.5](#463775_1_En_6_Chapter.xhtml_Fig5)) which is particularly helpful for aligning time-series plots.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig5_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig5_HTML.png)

Fig. 6.5

Multiple subplots can share a single *x*-axis

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figj_HTML.png)

### 6.1.6 3D Surfaces

Matplotlib is primarily a two-dimensional plotting package, but it has some limited three-dimensional capabilities that are primarily based on projection mechanisms. The main machinery for this is in the mplot3d submodule. The following code draws Fig. [6.6](#463775_1_En_6_Chapter.xhtml_Fig6). The Axes3D object has the plot_surface method for drawing the three-dimensional graphic while the cm module has the colormaps.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig6_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig6_HTML.png)

Fig. 6.6

Three-dimensional surface plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figk_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figk_HTML.png)

### 6.1.7 Using Patch Primitives

You can plot circles, polygons, etc. using primitives available in the matplotlib. patches module (see Fig. [6.7](#463775_1_En_6_Chapter.xhtml_Fig7)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig7_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig7_HTML.png)

Fig. 6.7

Matplotlib *patches* draw graphic primitives onto the canvas

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figl_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figl_HTML.png)You can use cross-hatches instead of colors as well (see Fig. [6.8](#463775_1_En_6_Chapter.xhtml_Fig8)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig8_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig8_HTML.png)

Fig. 6.8

Cross-hatching instead of colors

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figm_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figm_HTML.png)

### 6.1.8 Patches in 3D

You can also add patches to 3D axes. The three-dimensional axis is created by passing the subplot_kw keyword argument the {'projection':'3d'} dictionary. The Circle patches are created in the usual way and then added to this axis. The pathpatch_2d_to_3d method from the art3d module changes the viewer’s perspective to each patch along the indicated direction. This is what creates the three-dimensional effect (see Fig. [6.9](#463775_1_En_6_Chapter.xhtml_Fig9)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig9_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig9_HTML.png)

Fig. 6.9

Matplotlib patch primitives can be drawn in three dimensions also

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fign_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fign_HTML.png)Two-dimensional graphs can also be stacked in three dimensions (see Fig. [6.10](#463775_1_En_6_Chapter.xhtml_Fig10)). The paths of the individual closed polygons of the plots are extracted using get_paths and then used to create the PathPatch objects are added to the axis. As before, the final step is to set the perspective view on each patch using pathpatch_2d_to_3d.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig10_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig10_HTML.png)

Fig. 6.10

Custom patch primitives can be created from other Matplotlib renderings

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figo_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figo_HTML.png)

### 6.1.9 Using Transformations

One of Matplotlib’s underappreciated strengths is how it manages multiple coordinate systems as it creates data visualizations. These coordinate systems provide the scale mappings between the data and the space of the rendered visualization. The data coordinate system is the coordinate system of the data points whereas the display coordinate system is the system of the displayed figure. The ax.transData method converts the data coordinates ( 5, 5) into coordinates in the display coordinate system (see Fig. [6.11](#463775_1_En_6_Chapter.xhtml_Fig11)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig11_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig11_HTML.png)

Fig. 6.11

Graphical elements in different coordinate systems appear on the same figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figp_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figp_HTML.png)If we create axes with different sizes using the figsize keyword argument, then the transData method returns different coordinates for each axis, even though they refer to the same point in data coordinates.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figq_HTML.png)

Furthermore, if you plot this in a GUI window (not in the Jupyter notebook) and resize the figure using the mouse and do this again, you also get different coordinates depending on how the window was resized. As a practical matter, you rarely work in display coordinates. You can go back to data coordinates using ax.transData.inverted( ) .transform.

The axes coordinate system is the unit box that contains the axes. The transAxes method maps into this coordinate system. For example, see Fig. [6.12](#463775_1_En_6_Chapter.xhtml_Fig12) where the transAxes method is used for the transform keyword argument,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig12_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig12_HTML.png)

Fig. 6.12

Elements can be fixed to positions in the figure regardless of the data coordinates using the axes coordinate system

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figr_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figr_HTML.png)This can be useful for annotating plots consistently irrespective of the data. You can combine this with the patches to create a mix of data coordinate and axes coordinate items in your graphs as in Fig. [6.13](#463775_1_En_6_Chapter.xhtml_Fig13), from the following code:![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig13_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig13_HTML.png)

Fig. 6.13

Matplotlib patch primitives can be used in different coordinate systems

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figs_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figs_HTML.png)

### 6.1.10 Annotating Plots with Text

Matplotlib implements a unified class for text which means that you can manipulate text the same way anywhere it appears in a visualization. Adding text is straightforward with ax.text (see Fig. [6.14](#463775_1_En_6_Chapter.xhtml_Fig14)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig14_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig14_HTML.png)

Fig. 6.14

Text can be added in the figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figt_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figt_HTML.png)We can also use bounding boxes to surround text as in the following Fig. [6.15](#463775_1_En_6_Chapter.xhtml_Fig15) by using the bbox keyword argument,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig15_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig15_HTML.png)

Fig. 6.15

Bounding boxes can be added to text

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figu_HTML.png)

### 6.1.11 Annotating Plots with Arrows

Plots can be annotated with arrows using ax.annotate as in the following (Fig. [6.16](#463775_1_En_6_Chapter.xhtml_Fig16)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig16_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig16_HTML.png)

Fig. 6.16

Arrows call attention to points on the graph

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figv_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figv_HTML.png)We can also specify the text coordinate using textcoords system, as we discussed previously (see Fig. [6.17](#463775_1_En_6_Chapter.xhtml_Fig17)) where the coordinate system is specified with the string ’axes fraction’ instead of using ax.transAxes.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig17_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig17_HTML.png)

Fig. 6.17

The representation of arrows can be carefully detailed

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figw_HTML.png)Sometimes, you just want the arrow and *not* the text as in Fig. [6.18](#463775_1_En_6_Chapter.xhtml_Fig18), where xytext coordinates are for the tail of the arrow and connectionstyle specifies the curve of the arc.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig18_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig18_HTML.png)

Fig. 6.18

Arrow without the text

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figx_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figx_HTML.png)

As arrows are important for pointing to graphical elements or for representing complicated vector fields (e.g., wind-speeds and directions), Matplotlib provides many customization options.

### 6.1.12 Embedding Scalable and Non-scalable Subplots

Embedded subplots can scale or not scale with the rest of the plotted data. The following embedded circles in Fig. [6.19](#463775_1_En_6_Chapter.xhtml_Fig19) will not change even if other data are plotted within the same figure via AnchoredDrawingArea. Note that we artists are added to the anchored drawing area, their dimensions are in pixel coordinates, even if the transform keyword argument is set for the artist.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig19_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig19_HTML.png)

Fig. 6.19

Embedded subplots can be independent of scaling data in the same figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figy_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figy_HTML.png)This is different from AnchoredAuxTransformBox which will facilitate scaling with data coordinates in Fig. [6.20](#463775_1_En_6_Chapter.xhtml_Fig20) where the embedded ellipse scales with ax,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig20_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig20_HTML.png)

Fig. 6.20

As opposed to Fig. [6.19](#463775_1_En_6_Chapter.xhtml_Fig19), this subplot *will* change with the scaling of other data graphics in this figure

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figz_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figz_HTML.png)

Adding plots to this *will* leave the circles unchanged.

### 6.1.13 Animations

Matplotlib provides flexible animations that utilize all of the other graphical primitives. One way to create animations is to generate a sequences of artists in an iterable and then animate them (see Fig. [6.21](#463775_1_En_6_Chapter.xhtml_Fig21)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig21_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig21_HTML.png)

Fig. 6.21

Matplotlib animations utilize the other graphical primitives

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaa_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaa_HTML.png)This works fine for relatively few frames, but you can also dynamically create frames on the fly (see Fig. [6.22](#463775_1_En_6_Chapter.xhtml_Fig22)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig22_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig22_HTML.png)

Fig. 6.22

Animations can be generated dynamically with functions

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figab_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figab_HTML.png)To get these to animate in a Jupyter notebook you have to convert them to corresponding JavaScript animations using to_jshtml. For example, in one cell, do the following (see Fig. [6.23](#463775_1_En_6_Chapter.xhtml_Fig23)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig23_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig23_HTML.png)

Fig. 6.23

Animations in the Jupyter notebook can be played in the browser using to_jshtml

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figac_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figac_HTML.png)and in the next cell, do the following:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figad_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figad_HTML.png)

### 6.1.14 Using Paths Directly

Further low-level access to plotting is available in Matplotlib by using paths, which you can think of as programming a stylus that is drawing on the canvas. For example, patches are made of paths. Paths have vertices and corresponding draw commands. For instance, for Fig. [6.24](#463775_1_En_6_Chapter.xhtml_Fig24), this draws a line between two points![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig24_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig24_HTML.png)

Fig. 6.24

Paths draw on the canvas using specific pen-like instructions

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figae_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figae_HTML.png)Paths can also use quadratic and cubic Bezier curves to connect points, as in Fig. [6.25](#463775_1_En_6_Chapter.xhtml_Fig25),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig25_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig25_HTML.png)

Fig. 6.25

Paths can have Bezier curves

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaf_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaf_HTML.png)Arrows and plots can be combined into a single figure to show the directional derivative at points on the curve (see Fig. [6.26](#463775_1_En_6_Chapter.xhtml_Fig26)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig26_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig26_HTML.png)

Fig. 6.26

Arrows tangent to the curve

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figag_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figag_HTML.png)

### 6.1.15 Interacting with Plots Using Sliders

The Matplotlib GUI widget (Qt or other backend) can have callbacks to respond to key or mouse movements. This makes it easy to add basic interactivity plots in the GUI window. These are also available in matplotlib.widgets from within the Jupyter notebook. The widgets are attached to the callback update function using on_changed or on_clicked and changes to the specific widgets trigger the callback (see Fig. [6.27](#463775_1_En_6_Chapter.xhtml_Fig27)) where the Slider , RadioButtons and Button widgets are attached to callbacks.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig27_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig27_HTML.png)

Fig. 6.27

Interactive widgets can be attached to the Matplotlib GUI backend

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figah_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figah_HTML.png)

### 6.1.16 Colormaps

Matplotlib provides many useful colormaps. The imshow function takes an input array and plots the cells in that array with color corresponding to the value of each entry (see Fig. [6.28](#463775_1_En_6_Chapter.xhtml_Fig28)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig28_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig28_HTML.png)

Fig. 6.28

Matplotlib imshow displays matrix elements as colors

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figai_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figai_HTML.png)Matplotlib colors are organized in the matplotlib.colors submodule and the matplotlib.pylab.cm module has the colormaps in a single interface. For every named colormap in cm, there is a reversed colormap. For example, cm.Blues and cm.Blues_r. We can use this colormap with imshow as in Fig. [6.28](#463775_1_En_6_Chapter.xhtml_Fig28) to create Fig. [6.29](#463775_1_En_6_Chapter.xhtml_Fig29) with the cmap keyword argument.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig29_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig29_HTML.png)

Fig. 6.29

Same as Fig. [6.28](#463775_1_En_6_Chapter.xhtml_Fig28) but with the cm.Blues colormap

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaj_HTML.png)

Because colors have a strong perceptual impact for understanding data visually, Matplotlib are organized in terms of cyclic, sequential, diverging, or qualitative, each tailored for specific kinds of numerical, categorical, or nominal data.

### 6.1.17 Low-Level Control Using setp and getp

Because there are so many Matplotlib elements and so many corresponding attributes, the getp and setp functions make it easier to discover and change the attributes of any particular element (see Fig. [6.30](#463775_1_En_6_Chapter.xhtml_Fig30)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig30_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig30_HTML.png)

Fig. 6.30

Matplotlib elements’ attributes can be discovered and changed using getp and setp

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figak_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figak_HTML.png)

### 6.1.18 Interacting with Matplotlib Figures

Matplotlib provides several underlying callback mechanisms to expand interactive use of the figure window using the Qt or other GUI backend. These work with the Jupyter notebook using the ipympl module and the % matplotlib widget cell magic.

### 6.1.19 Keyboard Events

The Matplotlib GUI figure window is capable of listening and responding to keyboard events (i.e., typed keystrokes) when the figure window has focus. The mpl_connect and mpl_disconnect functions attach listeners to the events in the GUI window and trigger the corresponding callback when changes are detected. Note the use of the sys.stdout.flush( ) to clear the standard output.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figal_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figal_HTML.png)Now, you should be able to type in keys in the figure window and see some output in the terminal. We can make the callback interact with the artists in the figure window by referencing them, as in the following example:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figam_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figam_HTML.png)You can also increase the marker size using this same technique by tacking on another callback as in the following example:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figan_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figan_HTML.png)You can also use modifier keys like alt, ctrl, shift.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figao_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figao_HTML.png)

Now, you can use the given numbers, letters, and modifiers in your keystrokes to alter the embedded line. Note that there is also a on_key_press_release event if you want to hook into multiple letters or have a noisy keyboard.

### 6.1.20 Mouse Events

You can also tap into mouse movement and clicks in the figure window using a similar mechanism. These events can respond with figure/data coordinates and an integer ID of the button (i.e., left/middle/right) pressed.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figap_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figap_HTML.png)Here is another version that puts points at every click point.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaq_HTML.png)In addition to clicks, you can also position the mouse over an artist on the canvas and click on it to access that artist. This is known as the pick event.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figar_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figar_HTML.png)

By clicking on the circles in the figure, you can randomly change their corresponding colors. Note that you have to set the picker=True keyword argument when the artist is instantiated. You can also do help( plt.connect) to use other events.

## 6.2 Seaborn

Seaborn facilitates specialized plots that make it quick and easy to visually assess statistical aspects of data. Because Seaborn is built on top of Matplotlib, it can target any output that Matplotlib supports. Seaborn is extraordinarily well-written with fantastic documentation and easy-to-read source code. We can import Seaborn in the usual way, noting that we also want to load the traditional plt interface to Matplotlib.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figas_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figas_HTML.png)Seaborn comes with many interesting datasets,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figat_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figat_HTML.png)We can easily investigate relations between pairs of variables using sns. relplot( ) in Fig. [6.31](#463775_1_En_6_Chapter.xhtml_Fig31),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig31_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig31_HTML.png)

Fig. 6.31

Scatterplot for tips dataset

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figau_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figau_HTML.png)

Although we could easily re-create this plot in plain Matplotlib using scatter, the Seaborn practice is to pass in the Pandas dataframe tips and reference the columns to be plotted with the x and y keyword arguments. Then, other dataframe columns can be assigned to other graphical *roles* in the rendering that permit layers of graphical concepts onto a single figure. Further, the background and frame are stylistically different than the Matplotlib defaults. Importantly, the resulting object returned is a seaborn.axisgrid.FacetGrid instance so if we want to retrieve the native Matplotlib elements, we have to extract them from FacetGrid as the attributes, fig and ax, for example.

By assigning the hue role to the smoker column of the dataframe, the resulting plot is the same as before except the individual circles are colored by the smoker categorical column of the dataframe, as in Fig. [6.32](#463775_1_En_6_Chapter.xhtml_Fig32),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig32_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig32_HTML.png)

Fig. 6.32

Individual data points colored using the categorical column smoker

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figav_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figav_HTML.png)Instead of changing the color for each smoker category, we can assign the smoker column to the style role, which changes the shape of the marker in Fig. [6.33](#463775_1_En_6_Chapter.xhtml_Fig33),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig33_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig33_HTML.png)

Fig. 6.33

Instead of color, different markers can be used with the categorical smoker column

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaw_HTML.png)You can also specify any valid Matplotlib marker type for each of the two categorical values of the smoker column in Fig. [6.34](#463775_1_En_6_Chapter.xhtml_Fig34) by specifying the markers keyword argument,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig34_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig34_HTML.png)

Fig. 6.34

Custom markers can be specified for individual data points using the categorical smoker column

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figax_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figax_HTML.png)The size column of the input dataframe can be used to scale each of the markers in Fig. [6.35](#463775_1_En_6_Chapter.xhtml_Fig35),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig35_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig35_HTML.png)

Fig. 6.35

The size categorical column in the tips dataset can scale the individual points

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figay_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figay_HTML.png)This is discrete because of the unique values of that column in the dataframe,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figaz_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figaz_HTML.png)These sizes can be scaled between bounds specified by the sizes keyword argument, such as sizes=( 5,10) . Note that supplying a continuous numerical column like total_bill for the size keyword argument will bin that column automatically, instead of allowing for a continuous range of marker sizes. The transparency value of each point is specified by the alpha keyword argument which is passed down to Matplotlib to render. This means Seaborn does not use it to filter the options that flow down to Matplotlib scatter as in Fig. [6.36](#463775_1_En_6_Chapter.xhtml_Fig36).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig36_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig36_HTML.png)

Fig. 6.36

Options such as transparency (i.e., alpha value) that are not used by Seaborn can be passed down to the Matplotlib renderer as keyword arguments

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figba_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figba_HTML.png)

Further, because Seaborn processes the size keyword argument it is not possible to push the scatter size keyword argument through to the final Matplotlib rendering. Thus, the trade-off is that Seaborn makes specific editorial changes on the appearance of the resulting graphic that may be hard to tweak outside of Seaborn semantics. The scatter plot is the default kind for relplot( ) but a line plot can be used instead with the kind=’line’ keyword argument.

### 6.2.1 Automatic Aggregation

If a dataset has multiple x values with different y-values, then Seaborn will aggregate these values to produce a containing envelope for the resulting line.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbb_HTML.png)There are fifty-six signal values for each of the timepoint values,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbc_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbc_HTML.png)Here are some statistics on the timepoint=0 group,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbd_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbd_HTML.png)Because of this multiplicity, Seaborn will plot the mean of each of the points as shown with the marker=’o’ with confidence intervals above and below specifying the 95% confidence interval of the mean estimate as in Fig. [6.37](#463775_1_En_6_Chapter.xhtml_Fig37),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig37_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig37_HTML.png)

Fig. 6.37

Data containing multiple *x*-values for differing *y*-values can be automatically aggregated with bootstrapped estimate of confidence intervals

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbe_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbe_HTML.png)The downside is that the estimate is computed using bootstrapping, which can be slow for large datasets and can be turned off using the ci=None keyword argument or replaced with ci=’sd’, which will instead use the easier-to-compute standard deviation. The estimator=None keyword argument will make this stop altogether. As with kind=’scatter’, additional dataframe columns can be recruited to distinguish the resulting graphic. The following uses hue=’event’ to draw distinct line plots for each of the categories of fmri.event,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbf_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbf_HTML.png)Now, we have distinct line plots for each fmri.event categorical as in Fig. [6.38](#463775_1_En_6_Chapter.xhtml_Fig38),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig38_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig38_HTML.png)

Fig. 6.38

The categorical event column can color each dataset differently

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbg_HTML.png)If the hue column is numerical instead of categorical, then the colors will be scaled over a continuous interval. Consider the following dataset and corresponding Fig. [6.39](#463775_1_En_6_Chapter.xhtml_Fig39):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig39_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig39_HTML.png)

Fig. 6.39

When columns are numerical instead of categorical, the colors can be scaled along a continuous range

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbh_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbh_HTML.png)There are two different line styles because there are two different unique values in the choice column. The lines are colored according to the numerical coherence column. Seaborn is particularly strong with color palettes. The following generates a colormap over n_colors:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbi_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbi_HTML.png)Then, re-drawing the same plot in Fig. [6.40](#463775_1_En_6_Chapter.xhtml_Fig40) makes the individually colored lines somewhat more distinct, especially with a slightly thicker line width,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig40_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig40_HTML.png)

Fig. 6.40

Same as Fig. [6.39](#463775_1_En_6_Chapter.xhtml_Fig39) except with different colors

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbj_HTML.png)

### 6.2.2 Multiple Plots

Because relplot returns a FacetGrid object, it is straightforward to create multiple subplots be specifying the row and col keyword arguments. The following Fig. [6.41](#463775_1_En_6_Chapter.xhtml_Fig41) stacks the two subplots side-by-side in two columns because there are two unique values for the time column in the dataframe.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig41_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig41_HTML.png)

Fig. 6.41

Matplotlib subplots are called *facets* in Seaborn

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbk_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbk_HTML.png)![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbl_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbl_HTML.png)Multiple gridded plots can be generated along multiple rows and columns. The col_wrap keyword argument keeps the following Fig. [6.42](#463775_1_En_6_Chapter.xhtml_Fig42) from filling very wide graph and instead puts each of the subplots into separate rows,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig42_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig42_HTML.png)

Fig. 6.42

Facets support complex tilings

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbm_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbm_HTML.png)

### 6.2.3 Distribution Plots

Visualizing data distributions is fundamental to any statistical analysis as well as to diagnosing problems with machine learning models. Seaborn is particularly strong at providing well-thought-out options for visualizing data distributions. The simplest univariate data distribution visualization technique is the histogram,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbn_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbn_HTML.png)Seaborn’s displot draws a quick histogram in Fig. [6.43](#463775_1_En_6_Chapter.xhtml_Fig43),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig43_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig43_HTML.png)

Fig. 6.43

Seaborn supports histograms

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbo_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbo_HTML.png)

The width of the bins in the histogram can be selected with the binwidth keyword argument and the number of bins can be selected with the bins keyword argument. For categorical data with a few distinct values, bins can be selected as a sequence of distinct values, like bins=[1,3,5,8]. Alternatively, Seaborn can automatically handle this with the discrete=True keyword argument.

Other columns can be used to create overlapping semi-transparent histograms as in the following Fig. [6.44](#463775_1_En_6_Chapter.xhtml_Fig44):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig44_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig44_HTML.png)

Fig. 6.44

Multiple histograms can be overlaid using colors and transparency

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbp_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbp_HTML.png)

Seaborn intelligently selects the bins to match for each respective histogram, which is hard to do with Matplotlib’s default hist( ) function.

Sometimes the vertical lines of the histogram can become distracting. These can be removed with the element=’step’ keyword argument in Fig. [6.45](#463775_1_En_6_Chapter.xhtml_Fig45),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig45_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig45_HTML.png)

Fig. 6.45

Same as Fig. [6.44](#463775_1_En_6_Chapter.xhtml_Fig44) except with no distracting vertical lines

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbq_HTML.png)Instead of layering using transparency, histograms can be stacked on top of each other (see Fig. [6.46](#463775_1_En_6_Chapter.xhtml_Fig46)) but this can be hard to reconcile with many histograms and a few *dominant* histograms that may overwhelm or obscure the others.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig46_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig46_HTML.png)

Fig. 6.46

Multiple histograms can be stacked

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbr_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbr_HTML.png)

Alternatively, if there are few histograms, the bars can be narrowed enough to fit side-by-side using the multiple=’dodge’ keyword argument. For histograms to be used as estimates of legitimate probability density functions, they have to be scaled appropriately and this is done via the stat=’probability’ keyword argument.

Histograms approximate the univariate probability density function with rectangular functions but Gaussian functions can be used to create smoother Kernel Density Estimates (KDE) of same the probability density function in Fig. [6.47](#463775_1_En_6_Chapter.xhtml_Fig47) by using the kind keyword argument.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig47_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig47_HTML.png)

Fig. 6.47

Seaborn also supports Kernel Density Estimates (KDEs)

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbs_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbs_HTML.png)

The smoothness of the resulting plot is determined by the KDE bandwidth parameter which is available as the bw_adjust keyword argument. Keep in mind that even though smoothness may be visually pleasing, it may be mis-representing discontinuities or suppressing features in the data that may be important.

Beyond univariate probability density functions, Seaborn provides powerful visualization tools for bivariate probability density functions (see Fig. [6.48](#463775_1_En_6_Chapter.xhtml_Fig48)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig48_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig48_HTML.png)

Fig. 6.48

Bivariate histogram

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbt_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbt_HTML.png)Figure [6.48](#463775_1_En_6_Chapter.xhtml_Fig48) shows the two-dimensional grid which tallies the number of data points in each with corresponding color scale for these counts. Using the kind=’kde’ keyword argument works with bivariate distributions also. If there is not a lot of overlap between the bivariate distributions, then these can be plotted in different colors using the hue keyword argument (see Fig. [6.49](#463775_1_En_6_Chapter.xhtml_Fig49)). Different bin-widths for each coordinate dimension can be selected using the binwidth keyword argument but with a tuple defining the bin width for each coordinate dimension. The cbar keyword argument draws the corresponding color scale but when combined with the hue keyword argument, it will draw multiple color scales (one for each category encoded with hue), which makes the resulting Fig. [6.49](#463775_1_En_6_Chapter.xhtml_Fig49) very crowded.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig49_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig49_HTML.png)

Fig. 6.49

Multiple bivariate histograms can be drawn together with different colors

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbu_HTML.png)Plotting the marginal distributions of a bivariate distribution is very helpful and Seaborn makes that easy with the jointplot as in Fig. [6.50](#463775_1_En_6_Chapter.xhtml_Fig50).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig50_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig50_HTML.png)

Fig. 6.50

Marginal distributions corresponding to bivariate distributions can be drawn along the horizontal/vertical axes

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbv_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbv_HTML.png)The jointplot returns a JointGrid object which allows for drawing the marginals separately using the plot_marginals() method for Fig. [6.51](#463775_1_En_6_Chapter.xhtml_Fig51),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig51_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig51_HTML.png)

Fig. 6.51

Customized marginal distributions can also be drawn

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbw_HTML.png)

Note that the marginals are now KDE plots instead of box plots. Unused keyword arguments in plot_marginals() are passed down to the function argument (fill=True for sns.kdeplot in this case). Beyond jointplot, Seaborn provides pairplot which will produce a jointplot for all pairs of columns in the input dataframe.

Seaborn provides many options for visualizing categorical plots. Whereas we have been mainly using categories to provide distinct colors or overlay plots, Seaborn provides specialized visualizations specifically for categorical data. For example, the following jittered plot in Fig. [6.52](#463775_1_En_6_Chapter.xhtml_Fig52) shows the scatter of the total_bill based on the day of the week.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig52_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig52_HTML.png)

Fig. 6.52

Discrete distributions along categorical variables

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbx_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbx_HTML.png)

Importantly, the individual points are randomly scattered along the horizontal direction to avoid overlaying and obscuring the points. This can be turned off using the jitter=False keyword argument.

An interesting method instead of using jitter to avoid obscuring data is to use a swarmplot by using the kind=’swarm’ keyword argument in Fig. [6.53](#463775_1_En_6_Chapter.xhtml_Fig53),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig53_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig53_HTML.png)

Fig. 6.53

Same as Fig. [6.52](#463775_1_En_6_Chapter.xhtml_Fig52) but using a *swarm* plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figby_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figby_HTML.png)The extent of the extended Christmas tree-like arms in Fig. [6.53](#463775_1_En_6_Chapter.xhtml_Fig53) replaces the random positioning due to jitter. One fascinating aspect of this plot is the clustering effect it produces which automatically draws your attention to certain features that would be hard to ascertain beforehand. For example, Fig. [6.53](#463775_1_En_6_Chapter.xhtml_Fig53) seems to show that the total bill for males is greater than for females on Saturday, and, in particular, is around total_bill=20. Using Seaborn’s displot, we can verify that quickly with the following code for Fig. [6.54](#463775_1_En_6_Chapter.xhtml_Fig54):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig54_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig54_HTML.png)

Fig. 6.54

Histogram shows details of swarm plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figbz_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figbz_HTML.png)

Colors, lines, and general presentation of Seaborn graphics can be controlled with sns.set_theme() on a global level or on a figure-specific level by using a context manager like with sns.axes_style("white"), for example. Finer-grain control of fonts and other details are available with the set( ) function. Sequences of colors for discrete data or clear distinguishable colors for continuous data are strongly supported in Seaborn, as we have seen previously with color_palette . The human perceptual system responds strongly to colors and many of the common pitfalls have been reconciled in Seaborn’s approach to managing colors for data.

## 6.3 Bokeh

The combination of web-based visualization technologies and Python opens up a wide-range of possibilities for web-based interactive visualization using modern Javascript frameworks. This makes it possible to deploy Python data visualizations with users interacting via modern web browsers such as Google Chrome or Mozilla Firefox (not Internet Explorer!). Bokeh is an open-source Python module that makes it much easier to develop and deploy such interactive web-based visualizations because it provides primitives that sidestep writing low-level Javascript.

### 6.3.1 Using Bokeh Primitives

Here is a quick example that generates Fig. [6.55](#463775_1_En_6_Chapter.xhtml_Fig55):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig55_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig55_HTML.png)

Fig. 6.55

Basic Bokeh plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figca_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figca_HTML.png)

Bokeh follows the same philosophy as Matplotlib in terms of layering the graphical elements on the canvas. Because Bokeh can render to multiple endpoints (including Jupyter notebooks), we choose the endpoint as an output html file with the output_file function. Once that is settled, the main step is to create a figure canvas with the figure function and supply parameters for the figure like the x_axis_label and width. Then, we add the line with the line method on the figure object include line parameters like line_width. Finally, the show function actually writes the HTML to the file specified in output_file. Thus, the key benefit of Bokeh is that it allows staging the interactive visualization in Python while rendering the necessary Javascript into the HTML output file.

On the right margin of the figure, we have the default tools for the figure. The pan tool at the top drags the line around with the figure frame. The zoom tool is just below that. These tools are embedded in the HTML as Javascript functions that are run by the browser. This means that Bokeh created both the static HTML *and* the embedded Javascript. The data for the plot is also likewise embedded in the so-rendered HTML document. Like Matplotlib, Bokeh provides low-level control of every element that is rendered on the canvas. Simultaneously, this means you can create powerful and compelling graphics using the primitives in the toolkit at the cost of programming every element in the graphic. Like Matplotlib, Bokeh also supports a gallery^([^(11)](#fn11)) of detailed example graphics you can use as starting points for your own visualizations.

You can specify the individual properties of a graphical element (i.e., glyph) when it is added to the canvas. The next line adds red circles of a specified radius to mark each of the data points (Fig. [6.56](#463775_1_En_6_Chapter.xhtml_Fig56)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig56_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig56_HTML.png)

Fig. 6.56

Plot with customized markers for each data point

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcb_HTML.png)You can also add properties after the fact by saving the individual object as in the following:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcc_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcc_HTML.png)

To add multiple glyphs to your figure, use the figure object methods (e.g., p.circle( ) , p.line( ) , p.square( ) ). The main documentation [[1](https://doi.org/10.1007/978-3-030-68952-0)] has a comprehensive list of available primitives. It is just a matter of learning the vocabulary of available glyphs and assigning their properties

### 6.3.2 Bokeh Layouts

Analogous to the subplots function in Matplotlib, Bokeh has the row and column functions that arrange individual figures on the same canvas. The next example uses the row function to put two figures side-by-side (Fig. [6.57](#463775_1_En_6_Chapter.xhtml_Fig57)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig57_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig57_HTML.png)

Fig. 6.57

Bokeh row plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcd_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcd_HTML.png)In this example, we created the individual figure objects and then used the show( ) method on the row( ) function to create the side-by-side layout of the two f1 and f2 figures. This can be combined with the column function to create grid layouts as in the following (Fig. [6.58](#463775_1_En_6_Chapter.xhtml_Fig58)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig58_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig58_HTML.png)

Fig. 6.58

Bokeh row-column plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figce_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figce_HTML.png)

Note that because the individual figures are treated separately, they have their own set of tools. This can be alleviated using bokeh.layouts.gridplot or the more general bokeh.layouts.layout function.

### 6.3.3 Bokeh Widgets

Interactive widgets allow the user to interact and explore the Bokeh visualization. The main site has the inventory of available widgets. These are primarily based on the Bootstrap JavaScript library. All widgets have the same two-step implementation pattern. The first step is to create the widget as it will be laid out on the canvas. The second step is to create the callback that will be triggered when the user interacts with the widget.

Here is where things get tricky. Given that the callback specifies some kind of action based on the widget, where is that action going to take place? If the output is a HTML file that is rendered by the browser, then that action must be handled via Javascript and run in the browser. The complications start when that interaction is driven by or dependent upon objects in the Python workspace. Remember that after the HTML file has been created, there is no more Python. If you want callbacks that utilize a Python process, you have to use bokeh serve to host that application (Fig. [6.59](#463775_1_En_6_Chapter.xhtml_Fig59)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig59_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig59_HTML.png)

Fig. 6.59

JavaScript callback for button widget

Let us start with the callbacks that are handled by Javascript in the static HTML output, as in the following:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcf_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcf_HTML.png)

The key step here is the CustomJS function which takes the embedded string of valid Javascript and packages it for the static HTML file. The button widget does not have any arguments so the args variable is just an empty dictionary. The next important part is the js_on_event function which specifies the event (i.e., ButtonClick) and the callback that is assigned to handle that event. Now, when the output HTML file is created and you render the page in the browser and then click on the button named *Hit me!* you will get a popup from the browser with the text *ouch* in it.

Following this structure, we can try something more involved, as in the following (Fig. [6.60](#463775_1_En_6_Chapter.xhtml_Fig60)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig60_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig60_HTML.png)

Fig. 6.60

JavaScript callback for drop-down widget

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcg_HTML.png)

In this example, we are using the DropDown widget and populating it with the items in the menu. The first element of the tuple is the string that will appear in the dropdown and the second element is the Javascript variable that is associated with it. The callback is the same alert as before except now with the cb_obj variable. This is the callback object that is automatically passed into the Javascript function when it is activated. In this case, we specified the callback in the callback keyword argument instead of relying on the event types as before. Now, after the pages rendered in the browser and you click and pulldown on an element in the menu, you should see the popup window.

The following example combines the pulldown and the line graph we created earlier. The only new element here is passing the line object into the CustomJS function via the args keyword argument. Once inside the Javascript code, we can change the embedded line_color of the line glyph based on the value selected in the pulldown via the cb_obj.value variable. This allows us to have a widget control the color property of the line. Using the same approach, we can alter other properties of other objects as long as we pass them in via the args keyword argument to the CustomJS function (Fig. [6.61](#463775_1_En_6_Chapter.xhtml_Fig61)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig61_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig61_HTML.png)

Fig. 6.61

Javascript callback updates line color

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figch_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figch_HTML.png)The last example shows how to manipulate line properties using browser-executed callback. Bokeh can go deeper by altering the data itself and then letting the embedded figure react to those changes. The next example is very similar to the last example except here we use the ColumnDataSource object to ferry data into the browser from Python. Then, in the embedded Javascript code, we unpack the data and then change the data array based on the action in the pulldown. The crucial part is to trigger the data update and draw using the source.change.emit( ) function (Fig. [6.62](#463775_1_En_6_Chapter.xhtml_Fig62)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig62_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig62_HTML.png)

Fig. 6.62

Javascript callback updates graph sine wave frequency

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figci_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figci_HTML.png)The advantage of this approach is that it creates a self-contained HTML file that no longer needs Python. On the other hand, it could be that the callback requires active Python computation that is not possible for in-the-browser JavaScript. In this case, we can use the bokeh server as in![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcj_HTML.png)which will run a small server and open a web page pointing to the local page. The web page contains basically the same content as the last example, although you may notice that the page is less responsive than the last example. This is because the interaction has to round-trip back to the server process and then back to the browser instead of updating in the browser itself. The contents of bokeh_ColumnDataSource_server are shown below![../images/463775_1_En_6_Chapter/463775_1_En_6_Figck_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figck_HTML.png)Note the Select element takes the place of the DropDown menu. The freq_select.on_change('value',cb) is how the pulldown selection is communicated to the Python server process. Importantly, the options keyword argument takes a sequence of strings [’1’,’5’,’10’] even though we have to convert the strings back to float in the callback.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcl_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcl_HTML.png)

The final key step is to include curdoc().add_root(column(freq_select,p)) which creates an oriented column that is attached to the document and that will respond to the callback. Note there are many configuration options for deploying a bokeh server, including using Tornado as a backend and running multiple threads (see main documentation for details). Bokeh also has many integration options with Jupyter notebook.

Bokeh is under active development and the overall design and architecture of Bokeh is well thought-out. The combination of JavaScript and Python visualizations vended through web browsers is a topic of incredible growth in the open-source community. Bokeh represents just one (and arguably the best) of many implementations of this joint strategy. Stay tuned for further development and features from the Bokeh team, but bear in mind that in contrast to Matplotlib, Bokeh is less mature.

## 6.4 Altair

Another project in the space of web-based scientific visualizations is Altair which is a *declarative* visualization module. Declarative means the data elements are assigned a visual role that Altair implements; in contrast to Matplotlib wherein all the details of the construction have to be specified (i.e., imperative visualization). Altair implements the Vega-Lite JSON graphical grammar for visualization. This means that the low-level rendered graphics are actually implemented in JavaScript via Vega. The best way to work with Altair is via Jupyter notebooks as creating stand-alone visualizations takes a number of additional steps, details of which are on the main documentation site. When using Jupyter Notebook, you may have to enable the Altair renderer,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcm_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcm_HTML.png)The main Altair object is the Chart object.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcn_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcn_HTML.png)Importantly, data input to Chart should be a Pandas dataframe, altair.Data object, or a URL referencing a CSV or JSON file in so-called *tidy* format, which basically means that the columns are variables and the rows of the dataframe are observations of those variables. To create the Altair visualization, you have to decide on a mark (i.e., glyph) for the data values. Doing chart.mark_point() will just draw a circle in the Jupyter notebook. To draw a plot, you have to specify *channels* for the other elements of the dataframe as in the following corresponding to Fig. [6.63](#463775_1_En_6_Chapter.xhtml_Fig63):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig63_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig63_HTML.png)

Fig. 6.63

One-dimensional Altair chart

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figco_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figco_HTML.png)which creates a one-dimensional scatterplot using the Displacement column of the input dataframe. Conceptually, encode means create a mapping between the data and its visual representation. Using this pattern, to create a two-dimensional X-Y plot, we need to specify an additional channel for the y-data as in the following (see Fig. [6.64](#463775_1_En_6_Chapter.xhtml_Fig64)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig64_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig64_HTML.png)

Fig. 6.64

Two-dimensional Altair chart

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcp_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcp_HTML.png)This creates a two-dimensional plot of acceleration versus displacement. Note that the chart object has access to the column names in the input dataframe so that we can access them by their string names as keyword arguments to the encode method. Because each row has a corresponding categorical name, we can use that as the color dimension in the so-created X-Y plot using the color keyword argument as in the following Fig. [6.65](#463775_1_En_6_Chapter.xhtml_Fig65):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig65_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig65_HTML.png)

Fig. 6.65

The color of each maker is determined by the Origin column in the input dataframe

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcq_HTML.png)

The key to using Altair is to realize that it is a thin layer that leverages the Vega-Lite JavaScript visualization library. Thus, you can build any kind of Vega-lite visualization in Altair and connect it to Pandas dataframes or other Python constructs without having to write the JavaScript yourself. If you want to change the individual colors or line widths of the glyphs, then you have to use the Vega editor and then pull the Vega-lite specification back into Altair, which is not difficult, but involves multiple steps. The point is that this kind of customization is not what Altair is good for. As a declarative visualization module, the idea is to leave those details to Altair and concentrate on mapping the data to visual elements.

### 6.4.1 Detailing Altair

Controlling the individual elements of the visual presentation in Altair can be accomplished using the family of configure_ top level functions as in Fig. [6.66](#463775_1_En_6_Chapter.xhtml_Fig66).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig66_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig66_HTML.png)

Fig. 6.66

The title font family and size can be set with configure_axis

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcr_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcr_HTML.png)Note that the titleFontSize for the titles on each of the axes has increased and the corresponding font family has been updated. Instead of taking the default column names as the title labels, we can use the alt.X( ) and alt.Y( ) objects to customize these as in the following Fig. [6.67](#463775_1_En_6_Chapter.xhtml_Fig67):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig67_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig67_HTML.png)

Fig. 6.67

With alt.X and alt.Y, the labels on each axis can be changed

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcs_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcs_HTML.png)

Note that each of the labels has units. If we wanted to control the vertical axis, we could have specified configure_axisLeft and only that axis would have been affected by these changes. There are also configure_axisTop and configure_axisRight , configure_axisX, configure_axisY also. The labeling of the tick marks on the axis is controlled via the labelFontSize and other related parameters.

Barcharts are generated following the same pattern except with mark_bar, as in the following Fig. [6.68](#463775_1_En_6_Chapter.xhtml_Fig68):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig68_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig68_HTML.png)

Fig. 6.68

Barcharts are generated by mark_bar on the named x and y columns in the dataframe

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figct_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figct_HTML.png)

Likewise, area plots are generated using mark_area and so forth. You can stick interactive( ) at the end of the call to make the plot zoomable with the mouse-wheel. Charts can be automatically saved into PNG and SVG formats but these require additional browser automation tools or altair_saver. Charts can also be saved into HTML files with the requisite JavaScript embeddings.

### 6.4.2 Aggregations and Transformations

Altair can perform certain aggregations on data elements from a dataframe. This saves you from having to add the aggregations into another separate dataframe that would have to be passed as input (see Fig. [6.69](#463775_1_En_6_Chapter.xhtml_Fig69)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig69_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig69_HTML.png)

Fig. 6.69

Aggregations like taking the mean are available via Altair

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcu_HTML.png)

The text mean in the string means that the average of the Horsepower will be used for the y-value (see Fig. [6.69](#463775_1_En_6_Chapter.xhtml_Fig69)). The suffix :T means that the Year column in the dataframe should be treated as a *timestamp*. The arguments to the mark_point function control the size and fill properties of the point markers.

In the prior Fig. [6.69](#463775_1_En_6_Chapter.xhtml_Fig69), we computed the mean of the Horsepower but included all vehicle origins. If we wanted to include only US-made vehicles, then we can use the transform_filter method, as in the following Fig. [6.70](#463775_1_En_6_Chapter.xhtml_Fig70):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig70_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig70_HTML.png)

Fig. 6.70

Filters can be used in the aggregations with transform_filter

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcv_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcv_HTML.png)The filter transformation ensures that only the US vehicles are concluded in the mean calculation. The word datum is how Vega-lite refers to its data elements. In addition to expressions, Altair provides predicate objects that can perform advanced filtering operations. For example, using the FieldRangePredicate, we can select out a range of values from a continuous variable as in the following Fig. [6.71](#463775_1_En_6_Chapter.xhtml_Fig71):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig71_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig71_HTML.png)

Fig. 6.71

The alt.FieldRangePredicate filters a range of values

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcw_HTML.png)This means that only Horsepower values between 75 and 100 will be considered in the calculation and the resulting Altair chart (Fig. [6.72](#463775_1_En_6_Chapter.xhtml_Fig72)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig72_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig72_HTML.png)

Fig. 6.72

The axis limits can be adjusted using alt.Scale

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcx_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcx_HTML.png)

Note that the scale limits of the resulting figure have been adjusted using alt.Scale with the domain keyword. Predicates can be combined using logical operations like LogicalNotPredicate and others.

The transform_calculate method allows basic expressions to be applied to data elements. For example, to calculate the square of the horsepower, we can do the following Fig. [6.73](#463775_1_En_6_Chapter.xhtml_Fig73):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig73_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig73_HTML.png)

Fig. 6.73

Embedded calculations are implemented with transform_calculate

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcy_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcy_HTML.png)

Note that the type of the resulting calculation has to be specified using the :Q (for *quantitative*) in reference to the resultant.

We can also use the transform_aggregate method to use the resulting sqh variable from the previous transform_calculate method to compute the mean over the squares as shown below while grouping over the Year as in Fig. [6.74](#463775_1_En_6_Chapter.xhtml_Fig74),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig74_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig74_HTML.png)

Fig. 6.74

Transform and aggregations compute intermediate items in Altair visualizations

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figcz_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figcz_HTML.png)These two charts can be overlaid using the + operator (Fig. [6.75](#463775_1_En_6_Chapter.xhtml_Fig75)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig75_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig75_HTML.png)

Fig. 6.75

Charts can be overlaid with the plus operator

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figda_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figda_HTML.png)

There are other functions in the transform_∗ family including transform_lookup, transform_window, and transform_bin. The main documentation site has details.

### 6.4.3 Interactive Altair

Altair has interactive features that are inherited from Vega-lite. These are expressed as tools that can be easily assigned to Altair visualizations. The core component of interactions is the *selection* object. For example, the following creates a selection_interval() object (see Fig. [6.76](#463775_1_En_6_Chapter.xhtml_Fig76)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig76_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig76_HTML.png)

Fig. 6.76

Interactive selection can be enabled with alt.selection_interval

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdb_HTML.png)Now, we can attach the brush to an Altair chart (Fig. [6.76](#463775_1_En_6_Chapter.xhtml_Fig76)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdc_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdc_HTML.png)From within the web browser, you can drag the mouse in the chart and you will see a rectangular selection box appear, but nothing will change because we have not attached the brush selector to an *action* on the chart. To change the color of the so-selected objects on the chart, we can use the alt.condition method in the encode method (Fig. [6.77](#463775_1_En_6_Chapter.xhtml_Fig77)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig77_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig77_HTML.png)

Fig. 6.77

Selecting elements in the chart triggers alt.Condition, which changes how the elements are rendered

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdd_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdd_HTML.png)

The condition means that if the items in the brush selection is True, then the points are colored according to their Origin values and otherwise set to lightgray using the alt.value, which sets the value to use for the encoding.

Selectors can be shared across charts, as in the following (Fig. [6.78](#463775_1_En_6_Chapter.xhtml_Fig78)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig78_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig78_HTML.png)

Fig. 6.78

Interactive selectors can be shared across Altair charts

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figde_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figde_HTML.png)

A number of subtle things have happened here. First, note that the chart variable only has the x coordinate defined and that the cars data is embedded. The vertical ampersand & symbol stacks the two vertically. It is only on the last line that the y coordinate for each chart is selected. The selector is used for both charts so that selecting using the mouse in either one of them will cause the selection (via the alt.condition) to highlight on both charts. This is a complicated interaction that took very few lines of code!

The other selection objects like alt.selection_multi and alt.selection_single allow for individual item selection using mouse click or mouse hover actions (e.g., alt.selection_single(on='mouseover')). Selections for alt.selection_multi require mouse-clicking while holding down the shift key.

Altair is a novel and smart take on the fast-changing visualization landscape. By piggy-backing on Vega-lite, the module has ensured that it can keep up with that important body of work. Altair brings new visualizations that are not part of the standard Matplotlib or Bokeh vocabulary into Python. Still, Altair is far less mature than either Matplotlib or Bokeh. Vega-lite itself is a complicated package with its own JavaScript dependencies. When something breaks, it is hard to fix because the problem may be too deep and spread out in the JavaScript stack for a Python programmer to reach (or even identify!).

## 6.5 Holoviews

Holoviews provide a means for annotating data to facilitate downstream visualization using Bokeh, Plotly, or Matplotlib. The key concept is to provide semantics to the data elements that enable construction of data visualizations. This a declarative approach similar to Altair but it is agnostic with respect to the downstream visualization construction whereas altair has a fixed downstream target of Vega-Lite.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdf_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdf_HTML.png)The hv.extension part declares that Bokeh should be used as the downstream visualization constructor. Let us create some data,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdg_HTML.png)To visualize this dataframe with Holoviews we have to decide on what we want to render and how we want to render it. One way to do that is using a Holoviews Curve (see Fig. [6.79](#463775_1_En_6_Chapter.xhtml_Fig79)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig79_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig79_HTML.png)

Fig. 6.79

Plotting data using Holoviews Curve

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdh_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdh_HTML.png)The Holoviews Curve object declares that the data is from a continuous function that maps x into y columns in the dataframe. To render this plot, we use the built-in Jupyter display,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdi_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdi_HTML.png)Note that the Bokeh widgets are already included in the plot. The Curve object still retains the embedded dataframe which can be manipulated via the data attribute. Note that we could have supplied Numpy arrays, Python lists, or a Python dictionary instead of the Pandas dataframe.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdj_HTML.png)We can choose Holoviews Scatter instead of Curve if we want to *not* fill line segments between the data points (see Fig. [6.80](#463775_1_En_6_Chapter.xhtml_Fig80)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig80_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig80_HTML.png)

Fig. 6.80

Plotting use Holoviews Scatter

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdk_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdk_HTML.png)We can combine these two plots side-by-side in Fig. [6.81](#463775_1_En_6_Chapter.xhtml_Fig81) using the overloaded + operator,![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig81_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig81_HTML.png)

Fig. 6.81

Side-by-side layouts via the addition operator

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdl_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdl_HTML.png)These can be overlaid using the overloaded * operator (Fig. [6.82](#463775_1_En_6_Chapter.xhtml_Fig82)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig82_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig82_HTML.png)

Fig. 6.82

Overlaid plots with multiplication operator

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdm_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdm_HTML.png)Options like width and height on the figure can be sent directly as shown in Fig. [6.83](#463775_1_En_6_Chapter.xhtml_Fig83)![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig83_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig83_HTML.png)

Fig. 6.83

Visualization dimensions can be set using width and height in the options method

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdn_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdn_HTML.png)You can also use the % opts magic within the Jupyter notebook to manage these options. While this is a very well organized approach, it only works within the Jupyter notebook. To reset the title as shown in Fig. [6.84](#463775_1_En_6_Chapter.xhtml_Fig84), we use the relabel method.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig84_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig84_HTML.png)

Fig. 6.84

Visualization titles are set using relabel on the Holoviews object

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdo_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdo_HTML.png)There are many other options for plotting as shown in the reference gallery. Figure [6.85](#463775_1_En_6_Chapter.xhtml_Fig85) is an example using Bars. Note the use of the to method to create the Bars object from the Scatter object. The xrotation alters the orientation of the *x*-axis ticklabels.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig85_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig85_HTML.png)

Fig. 6.85

Barplots are available in Holoviews

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdp_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdp_HTML.png)Data can be *sliced* from the Holoviews object where the indexing is based on the x coordinate and None means until the end of the x data. Recall that the plus operator combines the plots into Fig. [6.86](#463775_1_En_6_Chapter.xhtml_Fig86),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig86_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig86_HTML.png)

Fig. 6.86

The underlying data in Holoviews graphs can be sliced and automatically rendered

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdq_HTML.png)Holoviews references *key* dimensions and kdims and *value* dimensions as vdims. These categorize which elements are to be considered independent or dependent variables (respectively) in the plot.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdr_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdr_HTML.png)

### 6.5.1 Dataset

A Holoviews Dataset is *not* built-in metadata that enables visualization. Rather, a Dataset is a way of creating a set of dimensions that will later be inherited by the downstream visualizations that are created from the Dataset. In the following, only the key dimensions need to be specified. The other columns are inferred to be value dimensions (vdims), which can later be grouped using groupby.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figds_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figds_HTML.png)Note that the groupby output shows the independent variable (i.e., key dimension) year or country that corresponds to any of the other value dimensions (dependent variables). In Fig. [6.87](#463775_1_En_6_Chapter.xhtml_Fig87), the to method creates a corresponding pulldown widget for country.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig87_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig87_HTML.png)

Fig. 6.87

Holoviews can group and plot data in one step

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdt_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdt_HTML.png)We can also group by and other key dimension with a corresponding slider for year as shown in Fig. [6.88](#463775_1_En_6_Chapter.xhtml_Fig88). Note that the type of widget was inferred from the type of the key dimension (i.e., slider for continuous year and pulldown for discrete country).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig88_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig88_HTML.png)

Fig. 6.88

Holoviews automatically chooses the slider widget based on the type of data in the remaining dimension

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdu_HTML.png)In Fig. [6.89](#463775_1_En_6_Chapter.xhtml_Fig89), we do not use any of the declared key dimensions so that they *both* go into corresponding widgets.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig89_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig89_HTML.png)

Fig. 6.89

Holoviews chooses widgets based on key dimensions

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdv_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdv_HTML.png)

### 6.5.2 Image Data

Holoviews elements can handle two-dimensional tabular or grid-based data, such as images (see Fig. [6.90](#463775_1_En_6_Chapter.xhtml_Fig90)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig90_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig90_HTML.png)

Fig. 6.90

Holoviews creates heatmap images

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdw_HTML.png)![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdx_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdx_HTML.png)We can get a useful histogram in Fig. [6.91](#463775_1_En_6_Chapter.xhtml_Fig91) of the image colors using the hist method![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig91_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig91_HTML.png)

Fig. 6.91

Histograms added to images

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdy_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdy_HTML.png)

### 6.5.3 Tabular Data

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figdz_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figdz_HTML.png)Grouping the elements is possible by specifying the vdims as a list of column names and providing the Holoviews object with the color_index column name and a color from the color palettes available (hv.Palette.colormaps.keys( ) ). Note that specifying the hover tool means the data for each element is shown when hovering over it with the mouse (see Fig. [6.92](#463775_1_En_6_Chapter.xhtml_Fig92)). Be careful that all of the legend items will not appear unless the figure is tall enough to accommodate it.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig92_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig92_HTML.png)

Fig. 6.92

holoviews014

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figea_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figea_HTML.png)Using Dataset also works for two-dimensional visualizations like heatmaps. Hovering the mouse over Fig. [6.93](#463775_1_En_6_Chapter.xhtml_Fig93) shows the corresponding data for each cell.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig93_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig93_HTML.png)

Fig. 6.93

Holoviews Dataset supports two-dimensional visualizations

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeb_HTML.png)

### 6.5.4 Customizing Interactivity

DynamicMap adds interactivity to Holoviews visualizations. The angle key dimension is supplied by the slider widget. The named function is lazily evaluated (Fig. [6.94](#463775_1_En_6_Chapter.xhtml_Fig94)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig94_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig94_HTML.png)

Fig. 6.94

Holoviews automatically builds widgets for specified key dimensions

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figec_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figec_HTML.png)Figure [6.95](#463775_1_En_6_Chapter.xhtml_Fig95) is another example using corresponding slider widgets. Note that by declaring the slider widget variables ranges as floats, we obtain more resolution on the slider movement for the function.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig95_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig95_HTML.png)

Fig. 6.95

Automatically created Holoviews widgets derive from the types of the plotted dimensions

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figed_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figed_HTML.png)

### 6.5.5 Streams

Holoviews use streams to feed data into containers or elements instead of (for example) using the sliders for inputs. Once the stream is defined, then hv.DynamicMap can draw them in Fig. [6.96](#463775_1_En_6_Chapter.xhtml_Fig96),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig96_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig96_HTML.png)

Fig. 6.96

Holoviews DynamicMap processes streams

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figee_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figee_HTML.png)The streaming is triggered by sending the event,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figef_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figef_HTML.png)We can also use the nonblocking .periodic( ) method,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeg_HTML.png)

### 6.5.6 Pandas Integration with hvplot

Holoviews can be integrated with Pandas dataframes to accelerate common plotting scenarios by putting additional plotting options on the Pandas DataFrame object.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeh_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeh_HTML.png)Recall the following dataframe,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figei_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figei_HTML.png)Plots can be generated directly from the dataframe hvplot( ) method (see Fig. [6.97](#463775_1_En_6_Chapter.xhtml_Fig97)),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig97_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig97_HTML.png)

Fig. 6.97

Holoviews plots generated directly from Pandas dataframes using hvplot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figej_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figej_HTML.png)Here is a grouping created using Pandas and drawn with Holoviews. Notice that there is no y-label on the graph. This is because the intermediate object created by the grouping is a Series object without a labeled column. The horizontal barchart (barh( ) ) is shown in Fig. [6.98](#463775_1_En_6_Chapter.xhtml_Fig98).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig98_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig98_HTML.png)

Fig. 6.98

Holoviews barcharts using groupby

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figek_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figek_HTML.png)Note the type of the intermediate output,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figel_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figel_HTML.png)One way to fix the missing y-label is to cast the intervening Series object as a dataframe using to_frame() with a labeled column for the summation (see Fig. [6.99](#463775_1_En_6_Chapter.xhtml_Fig99)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig99_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig99_HTML.png)

Fig. 6.99

The column names of the Pandas dataframe set labels in the visualization

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figem_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figem_HTML.png)We can also use Pandas to order the bars by value using sort_values() as shown in Fig. [6.100](#463775_1_En_6_Chapter.xhtml_Fig100).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig100_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig100_HTML.png)

Fig. 6.100

Barcharts can be ordered using Pandas sort_values( ) method

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figen_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figen_HTML.png)Unstacking the grouping gives Fig. [6.101](#463775_1_En_6_Chapter.xhtml_Fig101),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig101_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig101_HTML.png)

Fig. 6.101

holoviews025

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeo_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeo_HTML.png)The barchart is missing colors for each country. Note that we have to supply the hv.Dimension to get the y-label scaling fixed but the label does not show. We also used the rot keyword argument to change the tick label orientation. The legend is also too tall (see Fig. [6.102](#463775_1_En_6_Chapter.xhtml_Fig102)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig102_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig102_HTML.png)

Fig. 6.102

More control for axes and labels comes from hv.Dimension

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figep_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figep_HTML.png)These can be fixed in Fig. [6.103](#463775_1_En_6_Chapter.xhtml_Fig103) using the cell magic with the Variable as the color_index because the dataframe does not supply a corresponding name for the values in the cells of the dataframe. The y-label is still not accessible but using relabel, at least we can get a title near the *y*-axis.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig103_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig103_HTML.png)

Fig. 6.103

Holoviews can draw stacked barcharts with few lines of code

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeq_HTML.png)The x-range of the bars can be selected via slicing the resulting holoviews object, as shown below showing only years beyond 1980 (Fig. [6.104](#463775_1_En_6_Chapter.xhtml_Fig104)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig104_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig104_HTML.png)

Fig. 6.104

Holoviews visualizations can be sliced like Numpy arrays

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figer_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figer_HTML.png)The main problem with the labeling with hvplot is that the reduce operation in the groupby does not have a name that holoviews can grab, which makes it hard to apply labels. The next block re-shapes the data into the format that holoviews prefers (see Fig. [6.105](#463775_1_En_6_Chapter.xhtml_Fig105)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig105_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig105_HTML.png)

Fig. 6.105

Holoviews uses the names of Pandas columns and indices for labels

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figes_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figes_HTML.png)

### 6.5.7 Network Graphs

Holoviews provides tools to make network graphs and integrates nicely with networkx. Here are some handy defaults,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figet_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figet_HTML.png)We can use networkx to create Fig. [6.106](#463775_1_En_6_Chapter.xhtml_Fig106). Note that by hovering on the circles, you can get info about the nodes that are embedded in the graph. Note that the hover also shows the index of the node.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig106_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig106_HTML.png)

Fig. 6.106

Holoviews supports drawing network graphs

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figeu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figeu_HTML.png)Let us create the Holoviews graph separately so we can inspect it. Note that nodes and edgepaths are how Holoviews internally represents the graph. The nodes show the independent variables in the graph in brackets and the dependent variables in parentheses. In this case it means that club is a node-attribute of the graph. The edgepaths are the positions of the individual nodes that are determined by the nx.layout.circular_layout call.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figev_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figev_HTML.png)Let us add some edge weights to the networkx graph and then rebuild the corresponding Holoviews graph in Fig. [6.107](#463775_1_En_6_Chapter.xhtml_Fig107),![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig107_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig107_HTML.png)

Fig. 6.107

Edge weights added to Holoviews network graphs

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figew_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figew_HTML.png)Note that hovering over the edges now displays the edge weights, but you can no longer inspect the nodes themselves, as in the previous rendering. Also note that the edge is highlighted upon hovering.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figex_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figex_HTML.png)You can at least color the edges based upon their weight values and choose the colormap.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figey_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figey_HTML.png)It is inelegant, but you can overlay two graphs using the multiplication operator with different inspection policies to get hover info on the nodes *and* edges (Figs. [6.108](#463775_1_En_6_Chapter.xhtml_Fig108) and [6.109](#463775_1_En_6_Chapter.xhtml_Fig109)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig108_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig108_HTML.png)

Fig. 6.108

Holoviews inspection policies control what the mouse hover shows

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig109_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig109_HTML.png)

Fig. 6.109

Holoviews network graphs can have different edge thicknesses

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figez_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figez_HTML.png)You can further change the thickness of the edges using hv.dim.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfa_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfa_HTML.png)You can use the Set1 colormap to color the nodes based upon the *club* values in the graph.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfb_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfb_HTML.png)We can inspect a minimum spanning tree for this graph using what we have learned so far about Holoviews graphs in Fig. [6.110](#463775_1_En_6_Chapter.xhtml_Fig110).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig110_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig110_HTML.png)

Fig. 6.110

Holoviews network graphs can have colored nodes

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfc_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfc_HTML.png)Saving Holoviz ObjectsHoloviews provides a hv.save( ) method for saving the rendered graphics into an HTML file. As long as there are no server-dependent callbacks, the so-generated HTML is a static file that is easy to distribute (Fig. [6.111](#463775_1_En_6_Chapter.xhtml_Fig111)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig111_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig111_HTML.png)

Fig. 6.111

Holoviews network graph shows a minimum spanning tree

### 6.5.8 Holoviz Panel for Dashboards

Panel makes dashboards with dynamically updated elements.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfd_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfd_HTML.png)Similar to ipywidgets, Panel has an interact for attaching a Python callback to a widget. The following example shows how to report a value based on a slider (see Fig. [6.112](#463775_1_En_6_Chapter.xhtml_Fig112)):![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig112_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig112_HTML.png)

Fig. 6.112

Panel interact connects callbacks to widgets

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfe_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfe_HTML.png)The object returned by pn.interact is index-able and can be re-oriented. Note that the text appears on the left instead of at the bottom (as shown in Fig. [6.113](#463775_1_En_6_Chapter.xhtml_Fig113)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig113_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig113_HTML.png)

Fig. 6.113

Holoviews panel supports markdown text

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figff_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figff_HTML.png)Panel Component TypesThere are three main types of components in Panel:

*   Pane: A Pane wraps a view of an external object (text, image, plot, etc.).

*   Panel: A Panel lays out multiple components in a row, column, or grid.

*   Widget: A Widget provides input controls to add interactive features to your Panel.

The following shows a pn.panel object rendering markdown (excluding MathJaX):![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfg_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfg_HTML.png)You can also have raw HTML as a Panel element,![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfh_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfh_HTML.png)The main layout mechanism for panes is pn.Row and pn.Column. There is also pn.Tabs and pn.GridSpec for more complicated layouts.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfi_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfi_HTML.png)We can use a widget and connect to the panes. One way to do this is with the @pn.depends decorator, which connects the inputbox’s input string to the title_text callback function (Fig. [6.114](#463775_1_En_6_Chapter.xhtml_Fig114)). Note that you have to hit ENTER to update the text.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig114_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig114_HTML.png)

Fig. 6.114

The panel depends decorator connects callbacks to widgets

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfj_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfj_HTML.png)Here is a neat autocompletion widget. Note that you have to type at least two characters (Figs. [6.115](#463775_1_En_6_Chapter.xhtml_Fig115) and [6.116](#463775_1_En_6_Chapter.xhtml_Fig116)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig115_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig115_HTML.png)

Fig. 6.115

Panel autocompletion widget

![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig116_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig116_HTML.png)

Fig. 6.116

Panel supports dashboards with embedded Holoviews visualizations

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfk_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfk_HTML.png)

Once you are satisfied with your app, you can annotate it with servable( ) . In the Jupyter notebook, this annotation has no effect, but running the panel serve command with the Jupyter notebook (or plain Python file) will create a local Web server with the annotated dashboard.

We can create a quick dashboard of our economic_data by using these elements. Note the decorator parameters on the barchart function. You can set the extremes of the IntRangeSlider and then move the interval by dragging the middle of the indicated widget.![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfl_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfl_HTML.png)

Note that the callback is Python so it requires a backend Python server to update the plot.

## 6.6 Plotly

Plotly is a web-based visualization library that is easiest to use with plotly_ express. The key advantage of plotly_express over plain plotly is that it is far less tedious to create common plots. Let us consider the following dataframe:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfm_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfm_HTML.png)The scatter function draws the plot in Fig. [6.117](#463775_1_En_6_Chapter.xhtml_Fig117).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig117_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig117_HTML.png)

Fig. 6.117

Basic Plotly scatter plot

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfn_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfn_HTML.png)

’

The dataframe’s columns that are to be drawn are selected using the x and y keyword arguments. The width and height keywords specify the size of the plot. The fig object is a package of Plotly instructions that are passed to the browser to render using Plotly Javascript functions that include an interactive toolbar of common graphic functions like zooming, etc.

As with Altair, you can assign dataframe columns to graphic attributes. The following Fig. [6.118](#463775_1_En_6_Chapter.xhtml_Fig118) assigns the categorical continent column to the color in the figure.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig118_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig118_HTML.png)

Fig. 6.118

Same scatterplot as Fig. [6.117](#463775_1_En_6_Chapter.xhtml_Fig117) but now the respective countries are colored separately

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfo_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfo_HTML.png)Figure [6.119](#463775_1_En_6_Chapter.xhtml_Fig119) assigns the ’pop’ dataframe column to the size of the marker in the figure and also specifies the figure’s size with the width and height keyword arguments. The size and size_max ensure the marker sizes fit neatly in the plot window.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig119_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig119_HTML.png)

Fig. 6.119

Same as Fig. [6.118](#463775_1_En_6_Chapter.xhtml_Fig118) with population value scaling the marker sizes

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfp_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfp_HTML.png)In the browser, hovering the mouse over the data marker will trigger a popup note with the country name in Fig. [6.120](#463775_1_En_6_Chapter.xhtml_Fig120).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig120_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig120_HTML.png)

Fig. 6.120

Same as Fig. [6.119](#463775_1_En_6_Chapter.xhtml_Fig119) but with hover tool tips on the markers and new plot size

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfq_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfq_HTML.png)Subplots in Matplotlib are known as *facets* in Plotly. By specifying the facet_col, the scatter plot can be split into these facets as shown in Fig. [6.121](#463775_1_En_6_Chapter.xhtml_Fig121), where log_x changes the horizontal scale to logarithmic.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig121_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig121_HTML.png)

Fig. 6.121

Plotly facets are roughly equivalent to Matplotlib subplots

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfr_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfr_HTML.png)Plotly can also build animations. The animation_frame argument indicates the animation should increment of the year column in the data frame. The animation_group argument triggers the given groups to be re-rendered at each animation frame. When building animations, it is important to keep the axes fixed so that the motion of the animation is not confusing. The range_x and range_y arguments ensure the axes (Fig. [6.122](#463775_1_En_6_Chapter.xhtml_Fig122)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig122_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig122_HTML.png)

Fig. 6.122

Plotly can animate complex plots with the animation_frame keyword argument

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfs_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfs_HTML.png)Common statistical plots are easy with plotly_express. Consider the following data:![../images/463775_1_En_6_Chapter/463775_1_En_6_Figft_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figft_HTML.png)The histogram of the sum of the tips partitioned by smoker status is shown in Fig. [6.123](#463775_1_En_6_Chapter.xhtml_Fig123)![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig123_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig123_HTML.png)

Fig. 6.123

Plotly histogram categorized by smoker status

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfu_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfu_HTML.png)Everything Plotly needs to render the graphic in the browser is contained in the fig object; so to change anything in the plot, you have to change the corresponding item in this object. For example, to change the color of one of the histograms in Fig. [6.123](#463775_1_En_6_Chapter.xhtml_Fig123), we access and update the fig.data[0].marker.color object attribute. The result is shown in Fig. [6.124](#463775_1_En_6_Chapter.xhtml_Fig124)![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig124_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig124_HTML.png)

Fig. 6.124

Same as Fig. [6.123](#463775_1_En_6_Chapter.xhtml_Fig123) but with color change

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfv_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfv_HTML.png)Plotly can draw other statistical plots like the notched boxplot shown in Fig. [6.125](#463775_1_En_6_Chapter.xhtml_Fig125). The orientation keyword argument lays out the boxplots horizontally.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig125_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig125_HTML.png)

Fig. 6.125

Boxplots can be either horizontally or vertically oriented

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfw_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfw_HTML.png)Violin plots are an alternative way to display one-dimensional distributions (see Fig. [6.126](#463775_1_En_6_Chapter.xhtml_Fig126)).![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig126_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig126_HTML.png)

Fig. 6.126

Plotly supports violin plots for one-dimensional probability density function visualizations

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfx_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfx_HTML.png)Marginal plots can be included using the marginal_x and marginal_y keyword arguments as shown in Fig. [6.127](#463775_1_En_6_Chapter.xhtml_Fig127). The trendline keyword argument means that the ordinary least-squares fit should be used to draw the trend line in the middle subplot.![../images/463775_1_En_6_Chapter/463775_1_En_6_Fig127_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Fig127_HTML.png)

Fig. 6.127

Plots in the margins of a central graphic are possible using the marginal_x and marginal_y keyword arguments

![../images/463775_1_En_6_Chapter/463775_1_En_6_Figfy_HTML.png](images/463775_1_En_6_Chapter/463775_1_En_6_Figfy_HTML.png)

This short section just scratches the surface of what Plotly is capable of. The main documentation site is the primary resource for emerging graphical types. Plotly express makes it much easier to generate the complex Plotly specifications that are rendered by the Plotly Javascript library, but the full power of Plotly is available using the bare plotly namespace.

Footnotes[1](#463775_1_En_6_Chapter.xhtml_Fn1_source)IndexAAltairAggregations and TransformationsFieldRangePredicateAssertsAsyncioBBokehLayoutsWidgetsCConditionalsContext managersDData structuresDebuggingbreakpointIPythonsettraceDebugging and LoggingDecoratorsCachesClosuresThreadsDesign PatternsAdapterObserverSingletonTemplateDictionariesEEnumerationEnumerationsError handlingFf-stringFile Input/OutputFloating-point numbersFor loopFormatting stringsFunctional Programming IdiomsFunctionsKeyword argumentskeyword filteringLazy EvaluationPositional argumentsrecursionscoping rulesserializationStack FramesVariable ScopingGGeneratorscoroutinesyield fromHHash functionHoloviewsCurveDatasetDynamicMapgroupbyhvplotImagesNetwork GraphsrelabelScatterslicingStreamsTabular DataIIEEE 754IterablesLListsComprehensionsmemoryLoggingLogic and MembershipMMatplotlib3D Patches3D SurfacesAnimationsAnnotating PlotsArrowsColormapsEmbedding subplotsKeyboard EventsLegendsMouse EventsPatch PrimitivesPathsSetting defaultsSharing AxesSlidersSpinesSubplotsTransformationsMemory ManagementModulesModules__init__Modules__main__condaDynamic ImportingimportMambapipreloadsys.modulesvirtualenvNNumpyArrays and MemoryBroadcastingdtypesDuplicating arraysI/OLinear algebraMasked arraysMemoryMemory stridesMultidimensional arraysOverlapping arraysReshaping and stackingSlicingUniversal FunctionsOObject-oriented programmingAbstract Base ClassesClass FunctionsClass VariablesDescriptorsDesign PatternsGeneric functionsHashingInheritanceMethodsMonkey PatchingnamedtupleStatic methodssuperOrderedDictPPandasAdvanced IndexingBroadcastingCategoricalsCustomizingDatabasesDataFrameDisplaying DataFramesMemory UsagemergeMultiIndexPipesReindexingRolling and FillingSeriesPanelPathlibPlotlyPYTHONPATHSSeabornaggregationDistribution plotsFacetGridSerializationSetsSlicingTTuple unpackingTuplesType AnnotationsType annotationsUUnicodeWWalrus assignmentWhile loop

* * *

1.  Note [http://​www.​pythontutor.​com](http://www.pythontutor.com) is a great resource for exploring how variables are assigned in Python.[↩︎](#fnref1)

2.  See [http://​github.​com/​ipython/​ipython](http://github.com/ipython/ipython) for the latest on how to get started with IPython.[↩︎](#fnref2)

3.  There is also a continue statement which will jump to the top of the for or while loop.[↩︎](#fnref3)

4.  See [https://​networkx.​org/​](https://networkx.org/).[↩︎](#fnref4)

5.  See the contextlib built-in module.[↩︎](#fnref5)

6.  See [https://​chrispenner.​ca/​posts/​python-tail-recursion](https://chrispenner.ca/posts/python-tail-recursion) for in-depth discussion of this technique.[↩︎](#fnref6)

7.  See [https://​www.​l.​uci.​edu/​~gohlke/​pythonlibs.​](https://www.l.uci.edu/~gohlke/pythonlibs.).[↩︎](#fnref7)

8.  To resolve conflicts, conda implements a satisfiability solver (SAT), which is a classic combinatorial problem.[↩︎](#fnref8)

9.  There are many other Python string methods in the .str submodule such as rstrip, upper, and title.[↩︎](#fnref9)

10.  The third-party data-cleaning module pyjanitor utilizes this approach extensively.[↩︎](#fnref10)

11.  [https://​docs.​bokeh.​org/​en/​latest/​docs/​gallery.​html](https://docs.bokeh.org/en/latest/docs/gallery.html).[↩︎](#fnref11)