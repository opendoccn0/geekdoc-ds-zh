![](images/978-3-030-61541-3_CoverFigure.jpg)

Sergei KurgalinDigital Technologies Department, Voronezh State University, Voronezh, RussiaSergei BorzunovDigital Technologies Department, Voronezh State University, Voronezh, RussiaISBN 978-3-030-61540-6e-ISBN 978-3-030-61541-3[https://doi.org/10.1007/978-3-030-61541-3](https://doi.org/10.1007/978-3-030-61541-3)© Springer Nature Switzerland AG 2021This work is subject to copyright. All rights are reserved by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed.The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use.The publisher, the authors and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Springer imprint is published by the registered company Springer Nature Switzerland AG.

The registered company address is: Gewerbestrasse 11, 6330 Cham, Switzerland

Preface

The rapid development of computing places special demands on the training of young specialists in this field. The complexity of the problems that must be solved to satisfy the needs of science, technology, industry and the economy also grows, simultaneously with the rapid growth in the power of modern computer systems. In this connection, we believe that it is essential that computing specialists have fundamental knowledge about the development of the related mathematical frameworks and about how to create methods for solving the above problems.

Algebra and geometry are deemed important areas whose ideas and results are actively used in the development of information systems, as well as in software developed for business projects. The basic notions of algebra are numerical matrices and the methods for working with matrix algorithms. They may be used extensively in scientific and technical problems and in the game industry. The rapid development of game technologies, as well as augmented and alternative reality technologies, means that we must pay special attention to university courses in analytical geometry and linear algebra, pattern properties in 3D space and fast algorithms for working with two- and three-dimensional objects.

Another promising area of application for linear algebra algorithms that has seen rapid development in recent years is Big Data. Analysis of extremely large arrays requires not only knowledge and use of the known methods, but it also issues the challenge to develop new approaches and high-performance algorithms.

This textbook is an introduction to linear algebra and analytical geometry for higher-education students in the natural sciences. It is based on the courses Algebra and Geometry, Analytical Geometry and Fundamental and Computer Algebra, which are taught to first-year students of the Faculty of Computer Sciences at the Voronezh State University. The teaching is meant for theoretical training, as a supplement to the existing textbooks, for practical and laboratory classes, and also for self-study. Going forward, the terms “Algebra” and “Linear Algebra” will be considered equivalent, as well as “Geometry” and “Analytical Geometry”.

The authors have attempted to lay the material down in the most comprehensible form while not sacrificing strictness in definitions and theorems. The statements (theorems, properties) are accompanied with proofs, or references to specialist literature for advanced study of the materials.

The fundamentals of algebra and geometry are presented in the form most suitable for future specialists in computing. We have considered the basic algorithms for working with matrices, vectors and systems of linear equations. The theoretical material contains solutions of most types of problems and is supplemented with plenty of analysed examples. The end of an example is designated by the symbol ![ $$\square $$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq1.png). Each chapter ends with problems for self-study. Many of them are provided not only with full answers but also with detailed solutions. The asterisk sign (*****) marks the advanced (enhanced complexity) problems.

Apart from the sections traditionally included in algebra and geometry courses, one of the chapters is devoted to the mathematical fundamentals of the modern section of cryptography, namely elliptic curve cryptography. The availability of this chapter will be a connecting link between the mathematical courses and methods applied in practice by the application software developers.

The section about quantum computing is devoted to one of the examples of the application of algebra. It demonstrates that the notions of linear algebra are used for constructing new algorithms, whose computation capacity exceeds the existing ones considerably.

Let us briefly summarize the content of this textbook. The first four chapters are devoted to classical divisions of linear algebra; they consider matrices and determinants, and systems of linear equations; definitions are given for the notion of vector space and the fundamental solution of a homogeneous system. The next few chapters introduce the fundamentals of vector algebra and the coordinate method on a plane and in a 3D space. The following subjects are considered: vectors in three-dimensional space, the equation of a line on a plane, the equation of a plane in space and the equation of a line in space. Second-order curves are analysed. Material on elliptic curves is usually not included in a “traditional” algebra and geometry course. However, its presence in this book, in our opinion, contributes to a deeper understanding of the methods of linear algebra and analytical geometry and provides an example of the implementation of such methods for solving problems in theoretical and practical cryptography.

We use the Python programming language for illustration of the considered algorithms. This allows us to familiarize readers with implementation at the initial stage of study. Python was selected because it is a universal and widely used general-purpose programming language, suitable for the successful realization of numerical algorithms; Python is a continuously evolving language; and many of its realizations are open source. Python has the necessary tools to automatically check for the errors that might appear in the program code in the process of its creation. The availability of a great number of additional libraries (such as *NumPy*, *SciPy*, *pandas*) substantially expands the programmer’s capabilities. Thus, this language is quite suitable for teaching linear algebra and analytical geometry algorithms.

As the time of writing, the version of Python known as “Python 2” is still being used in many significant projects and in the literature. However, official support for Python 2 is diminishing and is scheduled to end. So, we use the latest major version, “Python 3”, in this book. Note that there are significant differences between Python 2 and Python 3; however, extended support documentation and tools are available for conversion between the two major versions. Refer to the official Python webpage ([https://​www.​python.​org/​](https://www.python.org/)) for more details.

The book offers a list of training literature on linear algebra and analytical geometry, which may be used for a more detailed study on the issues touched upon in this textbook.

The appendices contain reference information, including basic operators in Python and C, trigonometric formulae and the Greek alphabet. These reduce the necessity to address reference literature.

Below you can see the chart of the chapter information dependence in the form of an oriented graph reflecting the preferable order of covering the academic material. For instance, after having studied Chaps. [1](#480021_1_En_1_Chapter.xhtml), [2](#480021_1_En_2_Chapter.xhtml) and [3](#480021_1_En_3_Chapter.xhtml), you can move to one of the two chapters, Chap. [4](#480021_1_En_4_Chapter.xhtml) or Chap. [6](#480021_1_En_6_Chapter.xhtml), the contents of which are relatively independent. After Chap. [9](#480021_1_En_9_Chapter.xhtml), we think Chaps. [11](#480021_1_En_11_Chapter.xhtml) and [12](#480021_1_En_12_Chapter.xhtml) can be mastered in any order.

![../images/480021_1_En_BookFrontmatter_Figb_HTML.png](images/480021_1_En_BookFrontmatter_Figb_HTML.png)

## Acknowledgements

The authors express sincere gratitude to their colleagues for useful discussions and critical remarks. Very useful to the improvement of the text were the valuable remarks of Artem Atanov, Alexey Bukhovets, Tatiana Churakova, Andrei Fediakov, Evgenii Kiselev, Alexander Loboda, Pavel Lukin, Peter Meleshenko, Leonid Minin, Mikhail Semenov and Sergei Zapryagaev.

Enormous help at all stages of working on this book was provided by the experts at Springer. We are especially grateful to editors Aliaksandr Birukou, Ronan Nugent and Wayne Wheeler in collaboration with whom we have been fruitfully working on this and our previous books. Checking of the program code located in the book was performed with the assistance of students of the Faculty of Computer Sciences, Voronezh State University—Anna Danilova, Artem Konovskoy, Nikolai Paukov, Margarita Tepliakova, Vladimir Ushakov and Sergei Zaitsev.

The manuscript of this book was used as the basic teaching for the students at the Voronezh State University, for several semesters. Their interest and enthusiasm had a positive influence on the content of the training course. We thank all the students who took the course in algebra and geometry, and for helping to eradicate some of the misprints and mistakes found in the first versions of the manuscript. Great help in checking the solutions and answers to the problems and exercises was rendered by students Pavel Burdyug, Dmitry Demianov, Kirill Ganigin, Elizaveta Koroteyeva, Zakhar Korsakov, Denis Makushin, Pavel Nekrasov, Natalya Salova, Anna Tsybulskaia, Dmitry Tynyanyy and Anna Yankevich.

Of course, all other mistakes remaining in the text are exclusively on the authors’ conscience.

Sergei Kurgalin is especially grateful to Olga Kurgalina and Alexander Shirokov for their constant support during the work on the book.

Sergei KurgalinSergei BorzunovVoronezh, RussiaVoronezh, RussiaJuly 2019Notation

![ $$\mathbb {N}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq2.png)

The set of natural numbers

![ $$\mathbb {Z}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq3.png)

The set of integers

![ $$\mathbb {Q}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq4.png)

The set of rational numbers

![ $$\mathbb {R}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq5.png)

The set of real numbers

![ $$\mathbb {C}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq6.png)

The set of complex numbers

![ $$\mathbb {R}^n$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq7.png)

*n*-dimensional vector space

![ $$\varnothing $$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq8.png)

The empty set

*A* ⇒ *B*

Logical consequence, or implication

*A* ⇔ *B*

Logical equivalence

∀*x*(*P*(*x*))

For all *x*, the statement *P*(*x*) is true

∃*x*(*P*(*x*))

There exists such *x* that the statement *P*(*x*) is true

*A* **and**  *B*

Conjunction of logical expressions *A* and *B*

*A* **or**  *B*

Disjunction of logical expressions *A* and *B*

*A* ≡ *B*

Equivalency

{*a* [1] ,  *a* [2] ,  … ,  *a* [*n*]  }

The set consisting of the elements *a* [1], *a* [2], …, *a* [*n*]

![ $$\sum \limits _{i=1}^n a_i$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq9.png)

The sum *a* [1] + *a* [2] + ⋯ + *a* [*n*]

![ $$\prod \limits _{i=1}^n a_i$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq10.png)

The product *a* [1] *a* [2]…*a* [*n*]

*A* = (*a* [*ij*]  )

Matrix formed by the elements *a* [*ij*]

*A* ^(*T*)  

Matrix transposed relative to *A*

*I*

Identity matrix

*O*

Zero matrix

*δ* [*ij*]  

Kronecker delta

[*A*,  *B*]

Commutator of the matrices *A* and *B*

tr *A*

Trace of the matrix *A*

*O*(*g*(*n*))

Class of functions growing not faster than the function *g*(*n*)

*G*(*V*,  *E*)

*G* is a graph with vertex set *V*  and edge set *E*

*d*(*v*)

Degree of vertex *v* of a graph

*D*(*V*,  *E*)

*D* is a directed graph with vertex set *V*  and edge set *E*

*d* ^+ (*v*)

Out-degree of vertex *v* in a digraph

*d* ^− (*v*)

In-degree of vertex *v* in a digraph

⌊*x*⌋

Floor function of *x*, i. e., the greatest integer less than or equal to the real number *x* (see definition on page 78)

*M* [*ij*]  

Additional minor of the matrix element placed at the intersection of the *i*-th row and the *j*-th column

*A* [*ij*]  = (−1) ^(*i*+*j*)  *M* [*ij*]  

Cofactor of the element *a* [*ij*]

*A* ^(−1) 

Inverse of the matrix *A*

![ $$M_{j_1,j_2,\dots ,j_k}^{i_1,i_2,\dots ,i_k}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq11.png)

Minor of the *k*-th order (see page 59)

rk *A*

Rank of the matrix *A*

*e* ^(*A*)   or ![ $$\exp A$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq12.png)

Exponential of the matrix *A*

![ $$\ln A$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq13.png)

Logarithm of the matrix *A*

![ $$i = \sqrt {-1}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq14.png)

Imaginary unit

*z* ^∗ 

Complex number conjugate of the complex number *z*

|*z*|

Modulus of the complex number *z*

![ $$\arg z$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq15.png)

Argument of the complex number

*Z* ^(*H*)  

Hermitian conjugate matrix

|*ψ*〉

Quantum state

|0〉, |1〉

Basic quantum states of the qubit

*σ* [1] ,  *σ* [2] ,  *σ* [3] 

Pauli matrices

***x***= [*x* [1] , … , *x* [*n*] ] ^(*T*)

Vector of the *n*-dimensional space ![ $$\mathbb {R}^n$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq16.png)

***0***

Zero vector

∥***x*** ∥

Euclidean norm of the vector ***x***

*X* [gen.] 

General solution of a homogeneous system of linear equations

*X* [spec.] 

Specific solution of a non-homogeneous system of linear equations

Pr [*L*] ***a***

Projection of the vector ***a*** onto the line *L* (see page 256)

***i***,    ***j*** ,    ***k*** 

Normalized vectors of the Cartesian coordinate system

***a***⊥ ***b*** 

Orthogonality of the vectors ***a*** and ***b***

(***a*** ⋅ ***b*** )

Scalar or inner product of vectors

***a***× ***b*** 

Vectorial or outer product of vectors

(***a*** ,  ***b*** ,  ***c*** )

Scalar triple product

***a*** × (***b***   ×   ***c*** )

Vector triple product

abs(*x*)

Absolute value of the real number *x*

sgn(*x*)

Sign of the real number *x*

*μ*

Normalizing factor (see pages 285 and 311)

*δ*

Deviation of a point from a line or a plane

![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {y})$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq17.png)

Bilinear form

*ω*(***x*** )

Quadratic form

*ε*

Eccentricity of a curve of the second order

Γ

Elliptic curve with real points

Ξ

Elliptic curve with rational points

![ $$\mathcal {O}$$ ](images/480021_1_En_BookFrontmatter_OnlinePDF_TeX_IEq18.png)

Point at infinity of an elliptic curve

*A* ⊕ *B*

The sum of two points *A* and *B* on an elliptic curve

© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_1](https://doi.org/10.1007/978-3-030-61541-3_1)

# 1. Matrices and Matrix Algorithms

Sergei Kurgalin^([1](#480021_1_En_1_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_1_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 1.1 Matrices and Operations with Them

**Matrix** of size *m* × *n* is a rectangular table of numbers with *m* rows  and *n* columns.

A matrix is written in the form![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ1_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ1_HTML.png)(1.1)

Matrices are usually denoted by capital Latin letters  , for example, *A*, *B*, *U*, …

Numbers *a* [*ij*], included into the matrix, are its **elements** . An ordered set of elements *a* [*i*1], *a* [*i*2], …, *a* [*in*] of the matrix *A*, having similar first index *i*, is referred to as the *i*-th **row** of the matrix, while an ordered set of elements *a* [1*j*], *a* [2*j*], …, *a* [*mj*], having similar second index *j*, is referred to as the *j*-th **column** . Thus, the first index of an arbitrary element *a* [*ij*] indicates the row number, while the second index indicates the column number, at the intersection of which this element is situated.

A brief matrix record is widely used  :![ $$\displaystyle \begin{aligned} A = (a_{ij}), \;\; i = 1,2,\dots,m; \;\; j=1,2,\dots,n. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ2.png)(1.2)

The column of *n* numbers is also called *n*-**vector** , or simply **vector** . So, the 1st vector represents a single number, or, in other words, **scalar** .

Note

Matrices were initially introduced for a compact record of linear equations. Now, they are used in various divisions of mathematics and physics and their applications for simpler presentation of various mathematical operations on matrix elements.

Example 1.1A point on a computer screen in RGB format is presented in the form of a 3-vector with components![ $$\displaystyle \begin{aligned} P = \begin{bmatrix} p_R\\ p_G\\ p_B \end{bmatrix} , \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ3.png)(1.3)where *p* [*R*], *p* [*G*], *p* [*B*] are real numbers from interval [0, 1], they characterize the intensity of red, green and blue colour components, respectively. Various combinations of the component values allow obtaining any colour. In particular, vectors![ $$\displaystyle \begin{aligned} P_1 = \begin{bmatrix} \;1\;\;\\ \;0\;\;\\ \;0\;\; \end{bmatrix}\text{ and }\; P_2 = \begin{bmatrix} \;0{.}2\;\;\\ \;0{.}2\;\;\\ \;0{.}6\;\; \end{bmatrix} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ4.png)(1.4)determine red and dark-blue colours, respectively. ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq1.png)

If the condition *m* = *n* is met, then the matrix is called **square matrix of order** *n* . If the number of rows is not equal to the number of columns, and thus the inequality *m*≠*n* is met, then such a matrix is a **rectangular** one.

NoteFor presentation of matrices, the following notations are also used  :![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ5_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ5_HTML.png)(1.5)

The elements of **real** matrices are real numbers from the set ![ $$\mathbb {R}=(-\infty ,\infty )$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq2.png), while the elements of **complex**   matrices are complex numbers.

Note

In a standard mathematical notation, the indices of the elements begin with one: *i*, *j* = 1, 2, … In many programming languages, including Python  and C  , rows and columns are numbered from zero to *m* − 1 and *n* − 1, respectively. This difference should be paid attention to when realizing matrix algorithms in the mentioned languages.

For the matrix *A* we will build a new matrix *B*, where we transpose the rows and the columns:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ6_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ6_HTML.png)(1.6)Such a matrix *B* is called **transposed** with respect to *A* and is denoted as *A* ^(*T*). As is easy to see, reapplication of the transposition operation returns to the initial matrix: (*A* ^(*T*))^(*T*) = *A*.Example 1.2

Transposed with respect to the matrix ![ $$A=\begin {bmatrix}5 &amp; 0 &amp; -4\\ 2 &amp; -1 &amp; 3\\ \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq3.png) is the matrix ![ $$A^T=\begin {bmatrix} 5 &amp; 2\\ 0 &amp; -1\\ -4 &amp; 3\\ \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq4.png). ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq5.png)

Let *A* be a square matrix. Its **main diagonal** is a set of elements *a* [11], *a* [22], …, *a* [*nn*], having the same indices, and **secondary diagonal** , or **cross-diagonal** , is the set of elements *a* [*n*1], *a* [(*n*−1)2], …, *a* [1*n*] of the matrix.

A square matrix is called **diagonal** , if all of her elements located outside the main diagonal are equal to zero:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ7_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ7_HTML.png)(1.7)If in a diagonal matrix of form ([1.7](#480021_1_En_1_Chapter.xhtml_Equ7)) for all values *i* = 1, 2, …, *n* the equalities *d* [*i*] = 1 are true, then the matrix is called **identity matrix** , or **unit matrix** , and is denoted through *I*, while of all the elements *d* [*i*] = 0, then it is called **zero matrix** , or **null matrix** , and is denoted by *O*:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ8_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ8_HTML.png)(1.8)For notation of the elements of an identity matrix, **Kronecker** ^([¹](#fn1)) **symbol** is used, defined as follows:![ $$\displaystyle \begin{aligned} \delta_{ij}= \begin{cases} 1,\;\text{ if }i=j,\\ 0,\;\text{ if }i\neq j. \end{cases} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ9.png)(1.9)Thus, in symbolic notations, we have *I* = (*δ* [*ij*]), where *i*, *j* = 1, 2…, *n*.Note

Often, in the notation of Kronecker symbol, the indices are divided by commas: *δ* [*i*,*j*].

The matrix *A* = (*a* [*ij*]) is called **upper triangular** , if *a* [*ij*] = 0 at *i* > *j*, i.e. all the elements, positioned below the main diagonal, are equal to zero. Similarly the matrix *B* = (*b* [*ij*]) is called **lower triangular** , if *b* [*ij*] = 0 at *i* < *j*, i.e. all the elements above the main diagonal are equal to 0.

Upper and lower triangular matrices may schematically be denoted as shown in Fig. [1.1](#480021_1_En_1_Chapter.xhtml_Fig1).![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig1_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Fig1_HTML.png)

Fig. 1.1

Schematic notation for upper *A* and lower *B* triangular matrices. Highlighted is the position of the elements other than zero

Square matrix *A* = (*a* [*ij*]) is called **symmetric** , if for all values *i*, *j* = 1, 2, …, *n* elements *a* [*ij*] = *a* [*ji*], in other words, all the elements symmetric with respect to the main diagonal are equal to each other.

Taking into account the notion of transposed matrix  , the symmetry condition may be written in the form of the equality *A* = *A* ^(*T*).

For the **antisymmetric** matrix, the elements *a* [*ij*] = −*a* [*ji*], where *i*, *j* = 1, 2, …, *n*.

Let us turn to the notion of equality of matrices. Two matrices *A* = (*a* [*ij*]) and *B* = (*b* [*ij*]) of size *m* × *n* are **equal** to each other if and only if *a* [*ij*] = *b* [*ij*] for all *i* and *j*. Thus, the property of equality can only be met for the matrices of the same size.

Example 1.3Consider two matrices *C* and *D*:![ $$\displaystyle \begin{aligned} C= \begin{bmatrix} 1 &amp; c^2\\ -c^2 &amp; c^4 \end{bmatrix},\quad D= \begin{bmatrix} d^2 &amp; -d\\ d &amp; d^2 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ10.png)(1.10)where *c* and *d* are some real numbers.Equality of matrices *C* = *D* is equivalent to the system of equations reflecting equality of separate elements:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ11_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ11_HTML.png)(1.11)

Then, the matrices *C* and *D* are equal if and only if the equalities *c* = ±1 and *d* = −1 are met. ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq6.png)

Example 1.4

**Binary matrix** or (0, 1)-**matrix** is called a matrix, whose elements take values 0 or 1\. Let us calculate how many binary matrices of size *m* × *n* exist.

Each element of such a matrix may only take two values. Since the matrix consisting of *m* rows and *n* columns has a total of *mn* elements, then we obtain 2^(*mn*) ways to assign values to the elements. Hence, the number of binary matrices of size *m* × *n* is 2^(*mn*). ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq7.png)

Consider the basic operations on matrices. Operations on matrices are introduced using the well-known arithmetic operations on their elements. Addition and multiplication of real numbers are naturally transferred to the matrices and form the basic operations of **matrix algebra** .

**Sum** of two matrices *A* = (*a* [*ij*]) and *B* = (*b* [*ij*]) of the same size *m* × *n* is the matrix *C* = (*c* [*ij*]) of the same size, consisting of the elements *c* [*ij*] = *a* [*ij*] + *b* [*ij*]. And, for the sum of matrices, it is written *C* = *A* + *B*.

Note, that one may only add square or rectangular matrices of the same size.

Example 1.5Given two matrices *A* and *B*:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix},\quad B= \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ12.png)(1.12)Find their sum *A* + *B*, having performed the operations of addition of the respective elements:![ $$\displaystyle \begin{aligned} A+B= \begin{bmatrix} 2+0 &amp; 0+5 &amp; -1+3\\ 1+2 &amp; 3+1 &amp; 4+4 \end{bmatrix}= \begin{bmatrix} 2 &amp; 5 &amp; 2\\ 3 &amp; 4 &amp; 8 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ13.png)(1.13)![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq8.png)

**Product** *αA* of the real number *α* and the matrix *A* = (*a* [*ij*]) is the matrix *C* = (*c* [*ij*]), consisting of the elements *c* [*ij*] = *α* ⋅ *a* [*ij*].

Example 1.6

Assume that the real numbers *α* = 2, *β* = −3 are set, and the matrix ![ $$A=\begin {bmatrix} 0 &amp; -1 &amp; 2\\ -2 &amp; 3 &amp; 4 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq9.png). Then ![ $$\alpha A = 2A =\begin {bmatrix} 0 &amp; -2 &amp; 4\\ -4 &amp; 6 &amp; 8\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq10.png), ![ $$\beta A = (-3)A =\begin {bmatrix}0 &amp; 3 &amp; -6\\ 6 &amp; -9 &amp; -12\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq11.png).

![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq12.png)

Based on the introduced operations, we may make up a difference  of matrices according to the definition: *A* − *B* = *A* + (−1)*B*. Thus, the matrices difference is nothing but the sum of the first summand and the second summand, multiplied by the number (−1).

Note that for antisymmetric matrix *A* the equality *A* ^(*T*) = −*A* is true.

Example 1.7Find the difference of the matrices defined in Example [1.5](#480021_1_En_1_Chapter.xhtml_FPar5):![ $$\displaystyle \begin{aligned} A-B= &amp;\begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix} - \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix} = \begin{bmatrix} 2 &amp; 0 &amp; -1\\ 1 &amp; 3 &amp; 4 \end{bmatrix} +(-1) \begin{bmatrix} 0 &amp; 5 &amp; 3\\ 2 &amp; 1 &amp; 4 \end{bmatrix}\\= &amp;\begin{bmatrix} 2+(-1)0 &amp; 0+(-1)5 &amp; -1+(-1)3\\ 1+(-1)2 &amp; 3+(-1)1 &amp; 4+(-1)4 \end{bmatrix}= \begin{bmatrix} 2 &amp; -5 &amp; -4\\ -1 &amp; 2 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equc.png)

![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq13.png)

The introduced operations have the following properties that are true for arbitrary matrices *A*, *B* and *C* and all ![ $$\lambda ,\mu \in \mathbb {R}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq14.png):

1.  1.

    *A* + *B* = *B* + *A* (commutativity of addition)  ;

2.  2.

    (*A* + *B*) + *C* = *A* + (*B* + *C*) (associativity of addition)  ;

3.  3.

    *λ*(*μA*) = (*λ* ⋅ *μ*)*A*;

4.  4.

    *λ*(*A* ± *B*) = *λA* ± *λB*;

5.  5.

    (*λ* ± *μ*)*A* = *λA* ± *μA*;

6.  6.

    *A* + *O* = *O* + *A* = *A*.

The primary operation of linear algebra is the product of matrices. It, based on the two initial matrices, allows constructing a new matrix.

In order to introduce this notion, let us first consider one special case. The product of a row of *n* elements by a column of *n* elements is the element, equal to the sum of the products of the respective elements of the raw and the column:![ $$\displaystyle \begin{aligned} \begin{bmatrix} a_1 &amp; a_2 &amp; \dots &amp; a_n \end{bmatrix} \begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_n \end{bmatrix} = a_1b_1 + a_2b_2 + \dots + a_nb_n. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ14.png)(1.14)Example 1.8Calculate the product of the row [1, 2, 4, 8, 16] by the column [16, 8, 4, 2, 1]^(*T*):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 2 &amp; 4 &amp; 8 &amp; 16 \end{bmatrix} \begin{bmatrix} 16 \\ 8 \\ 4 \\ 2 \\ 1 \end{bmatrix} = 1\cdot 16 + 2\cdot 8 + 4\cdot 4 + 2\cdot 8 + 1\cdot 16=80\. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ15.png)(1.15)

![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq15.png)

Now let us consider the general case of matrices of an arbitrary size.

**Product of the matrix** *A* = (*a* [*ij*]) of size *m* × *n* and the matrix *B* = (*b* [*ij*]) of size *n* × *p* is the matrix *C* = (*c* [*ij*]) of size *m* × *p*, whose elements are expressed in accordance with the rule:![ $$\displaystyle \begin{aligned} c_{ij}=\sum^{n}_{k=1}a_{ik}b_{kj}.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ16.png)(1.16)The product of matrices is written as *C* = *A* ⋅ *B* or *C* = *AB*.Thus, the element *c* [*ij*] of the matrix *C* = *AB* is the sum of the products of the elements of the *i*-th row of the matrix *A* by the respective elements of the *j*-th column of the matrix *B* (Fig. [1.2](#480021_1_En_1_Chapter.xhtml_Fig2)).![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig2_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Fig2_HTML.png)

Fig. 1.2

Multiplication of matrices (*a* [*ij*]) and (*b* [*ij*])

Example 1.9Execute the operation of multiplication of matrices ![ $$\begin {bmatrix} 1 &amp; 2 \\ -3 &amp; 4\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq16.png) and ![ $$\begin {bmatrix}-3 &amp; 6 \\ 5 &amp; -4\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq17.png):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 2 \\ -3 &amp; 4 \end{bmatrix} \begin{bmatrix} -3 &amp; 6 \\ 5 &amp; -4 \end{bmatrix}&amp;= \begin{bmatrix} 1\cdot (-3)+2\cdot 5 &amp; 1\cdot 6 + 2\cdot(-4) \\ (-3)\cdot (-3)+4\cdot 5 &amp; (-3)\cdot 6 + 4\cdot(-4) \end{bmatrix} \\&amp;= \begin{bmatrix} 7 &amp; -2 \\ 29 &amp; -34 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ17.png)(1.17)![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq18.png)Note

The definition of the product of matrices introduced above looks less natural than the definition of the sum. However, exactly this method of introducing the operation of multiplication allows, in matrix algebra, preserving many properties typical for the product of real numbers.

The following properties are met:

1.  1.

    *A*(*B* + *C*) = *AB* + *AC*, (*B* + *C*)*A* = *BA* + *CA* (distributivity of multiplication with respect to addition)  ;

2.  2.

    (*AB*)*C* = *A*(*BC*) (associativity of multiplication)  ;

3.  3.

    *OA* = *AO* = *O* (property of zero matrix)  ;

4.  4.

    *IA* = *AI* = *A* (property of identity matrix)  .

In the general case, in the product of matrices, their order is essential, which is demonstrated by the following example.

Example 1.10

Let ![ $$A=\begin {bmatrix}2 &amp; -1 \\ 1 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq19.png) and ![ $$B=\begin {bmatrix}3 &amp; 0\\ 1 &amp; -1\end {bmatrix}.$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq20.png)

Then we have![ $$\displaystyle \begin{aligned} A\,B= \begin{bmatrix} 2 &amp; -1 \\ 1 &amp; 0 \end{bmatrix} \begin{bmatrix} 3 &amp; 0\\ 1 &amp; -1 \end{bmatrix}= \begin{bmatrix} 2\cdot 3 + (-1)\cdot 1 &amp; 2\cdot 0 + (-1)\cdot (-1) \\ 1\cdot 3 + 0\cdot 1 &amp; 1\cdot 0 + 0\cdot (-1) \\ \end{bmatrix}= \begin{bmatrix} 5 &amp; 1\\ 3 &amp; 0 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ18.png)(1.18)at the same time, the product of matrices, executed in a different order, is equal to![ $$\displaystyle \begin{aligned} B\,A= \begin{bmatrix} 3 &amp; 0\\ 1 &amp; -1 \end{bmatrix} \begin{bmatrix} 2 &amp; -1 \\ 1 &amp; 0 \end{bmatrix}= \begin{bmatrix} 3\cdot 2 + 0\cdot 1 &amp; 3\cdot (-1) + 0\cdot 0 \\ 1\cdot 2 + (-1)\cdot 1 &amp; 1\cdot (-1) + (-1)\cdot 0 \\ \end{bmatrix}= \begin{bmatrix} 6 &amp; -3\\ 1 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ19.png)(1.19)![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq21.png)

So, matrix multiplication is **non-commutative**, i.e. when the multipliers are permuted, the result may change.

As it directly follows from the definition of matrix product, they can be multiplied when and only when the number of rows of the first multiplier—matrix *A*, coincides with the number of rows of the second multiplier—matrix *B*. We should also note that the existence of the product *AB* does not imply the existence of the product *BA*.

Matrix Commutator and Matrix TraceMatrices *A* and *B* are called **commuting** (or **permutation**), if *AB* = *BA*. The commuting matrices are necessarily square and have the same order. **Commutator** of two square matrices of the same order is the value![ $$\displaystyle \begin{aligned}{}[A,B] = AB - BA.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ20.png)(1.20)By definition for commuting matrices, the condition [*A*, *B*] = *O* is met.

*Example 1.11*

Calculate [*A*, *B*], if![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} -1 &amp; 2 &amp; -2\\ 2 &amp; 1 &amp; -1\\ -1 &amp; -1 &amp; -1 \end{bmatrix},\quad B= \begin{bmatrix} 1 &amp; 0 &amp; -1\\ -1 &amp; 1 &amp; 1\\ 2 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ21.png)(1.21)Solution![ $$\displaystyle \begin{aligned} AB= \begin{bmatrix} -1 &amp; 2 &amp; -2\\ 2 &amp; 1 &amp; -1\\ -1 &amp; -1 &amp; -1 \end{bmatrix} \; \begin{bmatrix} 1 &amp; 0 &amp; -1\\ -1 &amp; 1 &amp; 1\\ 2 &amp; 0 &amp; 0 \end{bmatrix}= \begin{bmatrix} -7 &amp; 2 &amp; 3\\ -1 &amp; 1 &amp; -1\\ -2 &amp; -1 &amp; 0 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ22.png)(1.22)![ $$\displaystyle \begin{aligned} BA= \begin{bmatrix} 1 &amp; 0 &amp; -1\\ -1 &amp; 1 &amp; 1\\ 2 &amp; 0 &amp; 0 \end{bmatrix} \, \begin{bmatrix} -1 &amp; 2 &amp; -2\\ 2 &amp; 1 &amp; -1\\ -1 &amp; -1 &amp; -1 \end{bmatrix}= \begin{bmatrix} 0 &amp; 3 &amp; -1\\ 2 &amp; -2 &amp; 0\\ -2 &amp; 4 &amp; -4 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ23.png)(1.23)![ $$\displaystyle \begin{aligned}{}[A,B]= AB-BA= \begin{bmatrix} -7 &amp; -1 &amp; 4\\ -3 &amp; 3 &amp; -1\\ 0 &amp; -5 &amp; 4 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ24.png)(1.24)

![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq22.png)

Example 1.12Prove **Jacobi** ^([²](#fn2)) **identity** , true for the commutators of any matrices of size *n* × *n*:![ $$\displaystyle \begin{aligned}{}[[P,Q],R] + [[Q,R],P] + [[R,P],Q] \equiv \textit{O}.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ25.png)(1.25)ProofUse the definition of commutator [*P*, *Q*] = *PQ* − *QP*, then![ $$\displaystyle \begin{aligned}{}[[P,Q],R] &amp; = [PQ-QP,R] = (PQ-QP)R-R(PQ-QP) \notag\\ &amp; = PQR-QPR-RPQ+RQP.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ26.png)(1.26)Then, in a similar manner, we will present the remaining summands in the sum:![ $$\displaystyle \begin{aligned}{}[[Q,R],P] &amp;= QRP - RQP - PQR + PRQ,{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ27.png)(1.27)![ $$\displaystyle \begin{aligned}{}[[R,P],Q] &amp;= RPQ - PRQ - QRP + QPR.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ28.png)(1.28)

The sum of the values ([1.26](#480021_1_En_1_Chapter.xhtml_Equ26)), ([1.27](#480021_1_En_1_Chapter.xhtml_Equ27)) and ([1.28](#480021_1_En_1_Chapter.xhtml_Equ28)), as is easy to see after reducing such summands, is equal to zero. Thus, the Jacobi identity is proved.

![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq23.png)

**Trace** tr *A* of the square matrix *A* = (*a* [*ij*]), where ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq24.png), is the sum of its diagonal elements:![ $$\displaystyle \begin{aligned} \mathrm{tr}\,A=\sum_{i=1}^n a_{ii}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ29.png)(1.29)Another designation of the matrix *A* trace is Sp *A*, from a German word “spur”  .Example 1.13

The trace of the identity matrix *I* of size *n* × *n* is equal to its order: tr *I* = *n* . ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq25.png)

Estimate of the Number of Multiplication Operations When Multiplying Matrices

In order to estimate the working time of the computing algorithms it is necessary to know the number of the multiplication operations executed in the program. Let us determine this number for the matrix multiplication operation.

Let both product matrices be square and have the same order *n*. Then *AB* is the matrix *n* × *n*. For calculation of all the result elements we will need *n* ² multiplications of row by column. The multiplication of row by column contains exactly *n* multiplications of real numbers. Hence, in order to determine the product *AB* we will need *n* ³ real multiplications.

Note

There exist non-elementary algorithms that allow multiplying matrices in a smaller number of operations. Among the most well known of such algorithms is **Strassen** ^([³](#fn3)) **algorithm** . Note that the advantages of using Strassen algorithm and similar non-elementary methods of matrices multiplication become apparent only for sufficiently large matrix size values [[20](#480021_1_En_1_Chapter.xhtml_CR20)].

Modern scientific and technical tasks, game industry projects, and technologies of augmented and alternative reality require fast execution of matrix operations on the mass data. This is why such actions with matrices as transposition, multiplication and others are presently executed using the parallel programming methods. Working with matrices on high-performance parallel systems has its own peculiarities associated with the methods of data presentation in the computer memory and the methods of interprocessor communication. In the works [[5](#480021_1_En_1_Chapter.xhtml_CR5), [27](#480021_1_En_1_Chapter.xhtml_CR27), [56](#480021_1_En_1_Chapter.xhtml_CR56)] basic algorithms of matrix algebra are presented, adapted for application on high-performance computing systems  . The examples of implementation of such algorithms are provided in [[42](#480021_1_En_1_Chapter.xhtml_CR42)].

Note

As was noted above, the matrix elements are real and complex numbers. Apart from this, the elements may also be functions on which algebraic operations can be performed. In such a case we say about **functional matrices** . Later on, unless otherwise specified, only numerical matrices are considered.

## 1.2 Concept of Algorithm, Correctness of Algorithms

In the Sect. [1.4](#480021_1_En_1_Chapter.xhtml_Sec4) will be shown algorithms for working with matrices in Python language. This is why, below we will preliminarily consider the concept of algorithm and algorithm correctness and show how to estimate their efficiency. **Algorithm** is an exact prescription defining the computational process leading from the varying source data to the result sought for (the data is the ordered set of symbols) [[48](#480021_1_En_1_Chapter.xhtml_CR48), [49](#480021_1_En_1_Chapter.xhtml_CR49)]. In other words, an algorithm describes a certain computational procedure with the help of which a computational problem is solved. As a rule, the algorithm is used for solving some class of problems rather than one certain problem [[16](#480021_1_En_1_Chapter.xhtml_CR16), [69](#480021_1_En_1_Chapter.xhtml_CR69)]. The term “algorithm” derives from the name of a medieval mathematician al-Khwarizmi.^([⁴](#fn4))

The concept of algorithm belongs to basic fundamental notions of mathematics. Many researchers use various definitions of algorithm that differ from each other. However, all definitions express or imply the following **algorithm properties** [[48](#480021_1_En_1_Chapter.xhtml_CR48), [49](#480021_1_En_1_Chapter.xhtml_CR49)].

1.  1.

    *Discreteness* . An algorithm must represent a process of problem solving as a sequential execution of separate steps. Execution of each algorithm step takes some time, and each operation is only executed wholly and cannot be executed partly.

2.  2.

    *Elementary character of steps* . The method of execution of each command should be known and simple enough.

3.  3.

    *Determinateness* (from Latin *dētermināre*—determine). Each successive step of the algorithm operation is uniquely determined. The result should be the same for the same source data.

4.  4.

    *Directedness* . It should be known what to consider as the algorithm operation result.

5.  5.

    *Mass character* . There must be a possibility to apply the algorithm to all collections of source data from the certain pre-fixed set.

Correctness of Algorithms

Consider the algorithm ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq26.png) that solves a certain computational problem. The possibility of applying this algorithm in a computer program requires justification of correct problem solution for all input data, i.e. we should carry out the **proof of the algorithm** ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq27.png) **correctness**  . For this, we need to trace all changes of the variables’ values that occur as a result of the algorithm’s operation. From the mathematical point of view, we are talking about establishing the true values of some predicates describing the variables.

Assume that *P* is a predicate true for the input data of the algorithm ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq28.png), *Q* is a predicate taking a true value after completion of ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq29.png). The introduced predicates are called **precondition**   and **postcondition**  , respectively.

Proposition ![ $$\{P\}\mathcal {A}\{Q\}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq30.png) means the following: “if operation of the algorithm ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq31.png) starts from the true value of the predicate *P*, then it will end at the true value of *Q*”. We obtain that the proof of correctness of the algorithm ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq32.png) is equivalent to the proof of trueness of ![ $$\{P\}\mathcal {A}\{Q\}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq33.png). The pre- and postcondition together with the algorithm itself are referred to as the **Hoare** ^([⁵](#fn5)) **triple**  . The Hoare triple describes how the execution of the given fragment of the computer program changes the state of computation [[59](#480021_1_En_1_Chapter.xhtml_CR59)].

*Example 1.14*

Let us prove the correctness of the algorithm of exchanging the values of two variables.

*Listing 1.1*

1  # Exchanging of values of variables a and b

2 temp = a

3 a = b

4 b = temp

*Proof*

Let the variables *a* and *b* take the following values: *a* = *a* [0], *b* = *b* [0].

Precondition: *P* = {*a* = *a* [0], *b* = *b* [0]}, postcondition: *Q* = {*a* = *b* [0], *b* = *a* [0]}.

Substitute the values of the variables *a* and *b* into the body of the algorithm ![ $$\mathcal {A}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq34.png), which will result in the following values: *temp* = *a* [0], *a* = *b* [0], *b* = *a* [0]. This is why the predicate ![ $$\{P\}\mathcal {A}\{Q\}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq35.png) takes the true value, and thus the correctness of the algorithm swapa b is proved. ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq36.png)

## 1.3 Estimation of Algorithm Efficiency

An important task of the algorithm analysis is the estimation of the number of operations executed by the algorithm over a certain class of input data. The exact number of elementary operations does not play any significant role here, since it depends on the software implementation of the algorithm, the computer’s architecture and other factors. This is why the algorithm’s performance indicator is the growth rate of this value with the growth of the input data volume [[16](#480021_1_En_1_Chapter.xhtml_CR16), [51](#480021_1_En_1_Chapter.xhtml_CR51)].

In order to analyse the algorithm efficiency, it is necessary to estimate the running time of the computer that solves the set problem, as well as the volume of memory used. The estimate of the running time of the computing system is usually obtained by calculating the number of elementary operations performed during computations (such operations are called **basic operations** ). With the supposition that one elementary operation is performed in a strictly defined time, the function *f*(*n*), defined as the number of operations during computations on input data of size *n*, is called a **time-complexity function** [[51](#480021_1_En_1_Chapter.xhtml_CR51)].

In algorithm analysis, the number of **basic operations** is estimated, and it is assumed that execution of each of the listed below operations takes constant and not depending on *n* time [[52](#480021_1_En_1_Chapter.xhtml_CR52)].

1.  1.

    Binary arithmetic operations (+ , −, ∗, ∕) and operations of comparison of real numbers (< , ![ $$\leqslant $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq37.png), > , ![ $$\geqslant $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq38.png), = , ≠ ).

2.  2.

    Logic operations (**and**, **or**).

3.  3.

    Branching operations.

4.  4.

    Calculation of the values of elementary functions for relatively small values of their arguments.

During implementation of matrix algorithms, in most cases the basic operation is considered as the operation of multiplication of two real numbers.

Let us consider the functions ![ $$f,g\colon \mathbb {N}\rightarrow (0,\infty )$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq39.png). Assume that *g*(*n*) describes the time complexity of the known algorithm.

It is said that a function *f*(*n*) belongs to the class *O*(*g*(*n*)) (read as “big O of *g*”), if the growth rate of *f*(*n*) does not exceed the growth rate of *g*(*n*)  . We give a strict definition: *f*(*n*) = *O*(*g*(*n*)), if, for all values of the argument *n*, starting from a threshold value *n* = *n* [0], the inequality ![ $$f(n)\leqslant cg(n)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq40.png) is valid for some positive *c*:![ $$\displaystyle \begin{aligned} O(g(n))=\{f(n)\colon &amp;\exists c&gt;0,\,n_0\in\mathbb{N}\text{ such that for all } n\geqslant n_0 \notag\\ &amp;f(n)\leqslant cg(n) \text{ is valid} \}.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ30.png)(1.30)

The notation *f*(*n*) ∈ *O*(*g*(*n*)) can be read as “the function *g* **majorizes** the function *f*”.

Since *O*(*g*(*n*)) denotes a set of functions growing no faster than the function *g*(*n*), then, in order to indicate that a function belongs to this set, the notation *f*(*n*) ∈ *O*(*g*(*n*)) is used. Another notation is rather common in the literature: *f*(*n*) = *O*(*g*(*n*)), where the equals sign is understood conventionally, namely in the sense of belonging to the set. The class *O*(*g*(*n*)) are referred also to as the **“big** *O* **notation”** .

Example 1.15

Prove that the asymptotic estimate 3*n* ³ ∈ *O*(*n* ⁴) is true.

Proof

According to the definition ([1.30](#480021_1_En_1_Chapter.xhtml_Equ30)) we should prove that there exists a positive constant *c* such that starting from some number *n* [0], the inequality ![ $$3n^3\leqslant c{}n^4$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq41.png) is met, or ![ $$(cn-3)n^3\geqslant 0$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq42.png).

Assume that *c* = 3, then, starting from *n* [0] = 1, the last inequality is true. Then, 3*n* ³ ∈ *O*(*n* ⁴). ![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq43.png)

NoteThe notation *O*(*f*(*t*)) is used not only for *t* →*∞*, but may also be generalized in case of an arbitrary limit value of the argument *t* → *t* [0]. For example, the expression![ $$\displaystyle \begin{aligned} f(t)=O(g(t))\text{ at }t\to t_0 \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ31.png)(1.31)means that the limit of the ration limit of the functions *f*(*t*) and *g*(*t*) is taken at the point *t* = *t* [0]:![ $$\displaystyle \begin{aligned} \lim\limits_{t\to t_0}\dfrac{f(t)}{g(t)}=\mathrm{const}\geqslant 0\. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ32.png)(1.32)

## 1.4 Primitive Matrix Operations in Python

In the programs in Python language  , the matrices are presented in the form of two-dimensional arrays  [[62](#480021_1_En_1_Chapter.xhtml_CR62)]. For the arrays in Python, a special term “*list*” is used  . List is an ordered sequence of numbers or other presentable in the computing system’s memory objects. Thus, the matrix is specified in the form of a list, whose elements are lists of the same length. In particular, the matrix![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 11 &amp; 13 &amp; 15 &amp; 17 \\ -9 &amp; -8 &amp; -7 &amp; -6 \\ -1 &amp; -2 &amp; 12 &amp; 14 \end{bmatrix}{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ33.png)(1.33)in a Python program will be presented as

A=[[11, 13, 15, 17], [-9, -8, -7, -6], [-1, -2, 12, 14]] As is seen, for formation of a list an enumeration of its elements separated by commas is used. In order to address the matrix elements, square brackets are used, for example, A[i, j].

Note that the indices of arrays in Python begin from zero rather than one. For example, for the matrix ([1.33](#480021_1_En_1_Chapter.xhtml_Equ33)) we have the following equalities:

A[0, 0] = 11 A[2, 1] = -2

Note

The agreement about zero starting values of indices is also used in such programming languages as C  and Java  [[39](#480021_1_En_1_Chapter.xhtml_CR39)]. However, in Fortran  and Pascal  languages, the indices by default begin from one [[12](#480021_1_En_1_Chapter.xhtml_CR12), [74](#480021_1_En_1_Chapter.xhtml_CR74)].

Let us show a program code used for inputting the matrix elements from the console and outputting the matrix to the console (see Listing 1.2).

*Listing 1.2*

1 def read_matrix_from_console():

2  n = int(input()) # Number of rows

3  m = int(input()) # Number of columns

4  A = []

5 

6  for i in range(n):

7  row = input().split()

8  for j in range(m):

9  row[j] = int(row[j])

10  A.append(row)

11  return A

12 

13 

14 def print_matrix_to_console(A):

15  for row in A:

16  for elem in row:

17  print(elem, end= ’ ’)

18  print()

Example of call of functions read_matrix_from_console( ) and

print_matrix_to_console( ) :

A = read_matrix_from_console()print_matrix_to_console(A)

The following functions presented in Listing 1.3 perform standard operations on matrices: addition, multiplication by a number and transposition.

*Listing 1.3*

1 def matrix_add(A, B):

2  if len(A) == len(B) and \

3  len(A[0]) == len(B[0]):

4  C = [[0 for j in range(len(A[0]))] \

5  for i in range(len(A))]

6 

7  for i in range(len(A)):

8  for j in range(len(A[0])):

9  C[i][j] = A[i][j] + B[i][j]

10 

11  return C

12 

13 

14 def matrix_mult_by_scalar(A, alpha):

15  C = [[0 for j in range(len(A[0]))] \

16  for i in range(len(A))]

17 

18  for i in range(len(A)):

19  for j in range(len(A[0])):

20  C[i][j] = alpha * A[i][j]

21 

22  return C

23 

24 

25 def matrix_subtract(A, B):

26  if len(A) == len(B) and \

27  len(A[0]) == len(B[0]):

28  C = [[0 for j in range(len(A[0]))] \

29  for i in range(len(A))]

30 

31  for i in range(len(A)):

32  for j in range(len(A[0])):

33  C[i][j] = A[i][j] - B[i][j]

34 

35  return C

36 

37 

38 def matrix_transpose(A):

39  C = [[0 for j in range(len(A))] \

40  for i in range(len(A[0]))]

41 

42  for i in range(len(A)):

43  for j in range(len(A[0])):

44  C[j][i] = A[i][j]

45 

46  return C

An important function calculating the product of matrices by formula ([1.16](#480021_1_En_1_Chapter.xhtml_Equ16)) is presented in Listing 1.4.

*Listing 1.4*

1  # Multiplication of matrices A and B

2 def matrix_mult(A, B):

3  C = [[0 for j in range(len(B[0]))] \

4  for i in range(len(A))]

5 

6  for i in range(len(A)):

7  for j in range(len(B[0])):

8  s = 0

9 

10  for k in range(len(B)):

11  s += A[i][k] * B[k][j]

12 

13  C[i][j] = s

14 

15  return C

### 1.4.1 NumPy Library

For high-performance calculations, the library NumPy  with open source code is widely used [[46](#480021_1_En_1_Chapter.xhtml_CR46), [57](#480021_1_En_1_Chapter.xhtml_CR57)]. In this package, for presentation of matrices in the memory, the data type *array* is introduced. Apart from this, when including NumPy using the command

from numpy import* a great number of matrix functions and procedures become available. The most important ones are listed in Table [1.1](#480021_1_En_1_Chapter.xhtml_Tab1).Table 1.1

Matrix functions and NumPy procedures

| Name | Comment |
| --- | --- |
| dot( A,B) | The product of matrices A and B |
| trace( A) | Trace of matrix |
| linalg.inv( A) | Inversion of matrix |
| linalg.det( A) | Determinant of matrix |
| linalg.matrix_power( A, n) | Raising matrix A to power n |
| linalg.eigvals( A) | Calculation of eigenvalues of matrix |
| linalg.eig( A) | Solution of problems on eigenvalues and eigenvectors, the function return all solutions (*λ*, X) of the system AX = *λ* X |
| linalg.solve( A, B) | Solution of the system of linear equations AX = B with vector B on its right side |

In particular, transposition of arbitrary rectangular matrices is performed using the method “.T”:

A=array( [[11, 13, 15, 17], [-9, -8, -7, -6], [-1, -2, 12, 14]]) A.T To the console (more specifically, into the standard output stream) will be sent![../images/480021_1_En_1_Chapter/480021_1_En_1_Figa_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Figa_HTML.png)

## 1.5 Matrix Algorithms in the Graph Theory

As an example of the algorithm’s operation with matrices, let us consider one of the important algorithms of the graph theory—Warshall^([⁶](#fn6)) algorithm [[1](#480021_1_En_1_Chapter.xhtml_CR1), [61](#480021_1_En_1_Chapter.xhtml_CR61)]  , which is used for calculating the reachability matrix of the specified directed graph  *D*(*V*, *E*).

First we will recall the basic notions of the graph theory . Everywhere below, the multiplication operation signs “⋅” and “×” will be considered as equivalent. In some cases, when it is clear that we are dealing with multiplication, they may be omitted.

**Graph** is a pair ![ $$G=\left (V,\;E\right )$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq44.png), where *V*  is the set of vertices  , while *E* is the set of edges  , connecting some pairs of vertices [[22](#480021_1_En_1_Chapter.xhtml_CR22), [31](#480021_1_En_1_Chapter.xhtml_CR31), [55](#480021_1_En_1_Chapter.xhtml_CR55), [73](#480021_1_En_1_Chapter.xhtml_CR73)]. In **directed graphs**  , the edges are the *ordered* pair of vertices, i.e. it is of importance which vertex is the beginning of the edge and which one is the end. Directed graphs are also referred to as **digraphs**  .

A drawing where the graph vertex is shown as points and the edges are shown as segments or arcs is called a **graph diagram** .

Two vertices *u* and *v* of the graph are **adjacent**, if they are connected by the edge *r* = *uv*. In this case it is said that the vertices *u* and *v* are the **endpoints** of the edge *r*. If the vertex *v* is the endpoint of the edge *r*, then *v* and *r* are considered to be **incident** (from Latin *incēdere*—to distribute).

The number of elements (**cardinality** ) of any set, for example *V* , is denoted as |*V* |.

**Adjacency matrix** *M* is a binary matrix of a relation over the set of vertices of the graph *G*(*V*, *E*), which is specified by its edges. The adjacency matrix as the size |*V* |×|*V* |, and its elements are determined in accordance with the rule![ $$\displaystyle \begin{aligned} M(i,j)= \begin{cases} 1, &amp; \text{if edge } ij\in E, \\ 0, &amp; \text{if edge } ij\notin E. \end{cases} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ34.png)(1.34)

A **path** of length *k* in the graph *G* is a sequence of vertices *v* [0], *v* [1], …, *v* [*k*] such that ∀*i* = 1, …, *k* the vertices *v* [*i*−1] and *v* [*i*] are adjacent. There are also considered **trivial** paths of the form *v* [*i*], *v* [*i*]. For undirected graphs  , paths are also called **routes** .

The **length** of the path is the number of edges in it, taking into account the iterations.

Example 1.16Consider a digraph *D*(*V*, *E*), the set of vertices *V*  and the set of edges *E* of which are specified as follows:![ $$\displaystyle \begin{aligned} V=\{a,b,c,d,e\},\quad E=\{ab,ae,bc,bd,dc,de,ec\}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equd.png)The graph *D*(*V*, *E*) is presented in Fig. [1.3](#480021_1_En_1_Chapter.xhtml_Fig3).![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig3_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Fig3_HTML.png)

Fig. 1.3

The digraph *D*(*V*, *E*) to the Example [1.3](#480021_1_En_1_Chapter.xhtml_FPar3)

The adjacency matrix *M* of the digraph *D* has the form:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equ35_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equ35_HTML.png)(1.35)**Reachability matrix** *M* ^∗ of the digraph *D*(*V*, *E*) is a logic closing matrix by transitivity relation *E*. The reachability matrix stores the information about the existence of paths between the digraph vertices: at the intersection of the *i*-th row and the *j*-the column stands 1 when and only when there exists a path from the vertex *v* [*i*] to *v* [*j*]. *M* ^∗ may be calculated by a formula using the logical operation **or** [[29](#480021_1_En_1_Chapter.xhtml_CR29)]![ $$\displaystyle \begin{aligned} M^* = M\,\mathbf{ or }\,M^2\,\mathbf{ or }\,\dots\mathbf{ or }\,M^n,{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ36.png)(1.36)where *n* is the number of vertices of the directed graph, i.e. *n* = |*V* |. Note, that determining the elements of the matrix *M* ^∗ by formula ([1.36](#480021_1_En_1_Chapter.xhtml_Equ36)) is associated with a considerable volume of calculations, this is why for the digraphs with a great number of vertices, the **Warshall algorithm** is used, also known as the **algorithm of Roy** ^([⁷](#fn7))–**Warshall** [[61](#480021_1_En_1_Chapter.xhtml_CR61)].

The Warshall algorithm is based on formation of a sequence of auxiliary binary matrices *W* ^((0)), *W* ^((1)), …, *W* ^((*n*)), where *n* = |*V* |. The first matrix is set equal to the adjacency matrix *M* of the digraph. The elements ![ $$W^{(k)}_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq45.png), where ![ $$1\leqslant i,j,k\leqslant n$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq46.png), are calculated by the rule: ![ $$W^{(k)}_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq47.png), if there exists a path connecting the vertices *v* [*i*] and *v* [*j*] such that all the inner vertices belong to the set *V* [*k*] = {*v* [1], *v* [2], …, *v* [*k*]}, and ![ $$W^{(k)}_{ij}=0$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq48.png) otherwise. Note that the inner vertex of the path *P* = *v* [*i*], …, *v* [*l*], …, *v* [*j*] is any vertex *v* [*l*], ![ $$1\leqslant l\leqslant n$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq49.png), belonging to *P*, except the first *v* [*i*] and the last *v* [*j*]. The resulting matrix *W* ^((*n*)) appears to be equal to *W* ^((*n*)) = *M* ^∗, since ![ $$M^*_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq50.png) when and only when there exists the path *v* [*i*], …, *v* [*j*], all inner vertices of which are contained in *V* = {*v* [1], *v* [2], …, *v* [*n*]}.

The principal moment is that the matrix *W* ^((*k*)) can be obtained from *W* ^((*k*−1)) as follows. The path *v* [*i*], …, *v* [*j*], containing the inner vertices only from the set *V* [*k*], exists when and only when one of the conditions is fulfilled:

1.  1.

    there exists a path *v* [*i*], …, *v* [*j*] with inner vertices only from *V* [*k*−1] = {*v* [1], *v* [2], …, *v* [*k*−1]};

2.  2.

    there are paths *v* [1], …, *v* [*k*] and *v* [*k*], …, *v* [*j*], also containing inner vertices only from *V* [*k*−1].

We obtain two cases: either ![ $$W^{(k-1)}_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq51.png), if *v* [*k*] is included into the set of vertices allowed at this stage, or ![ $$W^{(k-1)}_{ik}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq52.png) and ![ $$W^{(k-1)}_{kj}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq53.png). Therefore, using the logical operations **or** (disjunction)  and **and** (conjunction)  we may write![ $$\displaystyle \begin{aligned} W^{(k)}_{ij} = W^{(k-1)}_{ij}\,\mathbf{ or }\,\big(W^{(k-1)}_{ik}\,\mathbf{ and }\,W^{(k-1)}_{kj}\big). \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ37.png)(1.37)

Let us show a respective algorithm for constructing *M* ^∗ by the specified adjacency matrix *M* of size *n* × *n*, where *n* > 1\. The intermediate matrices *W* ^((*k*)), where ![ $$0\leqslant k\leqslant n-1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq54.png), should not necessarily be stored in memory until the end of the algorithm’s operation, this is why, in the suggested realization, the elements *W* ^((*k*−1)) are substituted by the elements of the subsequent matrix *W* ^((*k*)).

*Listing 1.5*

1 def Warshall_algorithm(M):

2  n = len(M)

3 

4  W = [[0 for j in range(n)] \

5  for i in range(n)]

6 

7  for i in range(n):

8  for j in range(n):

9  W[i][j] = M[i][j]

10 

11  for k in range(n):

12  for i in range(n):

13  for j in range(n):

14  W[i][j] = W[i][j] or \

15  (W[i][k] and W[k][j])

16 

17  return W

Correctness of algorithm WarshallAlgo can be proved by the method of mathematical induction (see the description of this method below on page 53)  [[61](#480021_1_En_1_Chapter.xhtml_CR61)]. Solution of the problem for finding *M* ^∗ is also investigated in Problem [**1.39**](#480021_1_En_1_Chapter.xhtml_Par419) and in [[61](#480021_1_En_1_Chapter.xhtml_CR61)].

Example 1.17Let digraph *D* be specified (Fig. [1.4](#480021_1_En_1_Chapter.xhtml_Fig4)). Construct the reachability matrix *M* ^∗, using Warshall algorithm.![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig4_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Fig4_HTML.png)

Fig. 1.4

Directed graph *D*

SolutionThe matrix *W* ^((0)) coincides with the adjacency matrix of the digraph and has the form![../images/480021_1_En_1_Chapter/480021_1_En_1_Eque_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Eque_HTML.png)Calculate *W* ^((1)). If ![ $$W^{(0)}_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq55.png), then the respective element ![ $$W^{(1)}_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq56.png) is also equal to 1: ![ $$W^{(1)}_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq57.png). If ![ $$W^{(0)}_{ij}=0$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq58.png), then attention should be paid to the elements of the first row and the first column, standing at the intersection with the *j*-th column and the *i*-the row: if ![ $$W^{(0)}_{1j}=W^{(0)}_{i1}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq59.png), then ![ $$W^{(1)}_{ij}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq60.png). The condition ![ $$W^{(0)}_{1j}=W^{(0)}_{i1}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq61.png) is fulfilled for the two pairs (*i*, *j*), namely for *i* = *j* = 2 and *i* = 4, *j* = 2\. Then, ![ $$W^{(1)}_{22}=W^{(1)}_{42}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq62.png), and all the rest elements *W* ^((1)) coincide with the respective elements of the matrix *W* ^((0)). For illustration, in the notation of the matrix we will highlight in bold and underline the elements *W* ^((1)) that have changed values at this step:![../images/480021_1_En_1_Chapter/480021_1_En_1_Equf_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equf_HTML.png)Then we will calculate *W* ^((2)). Consider the second row and the second column of the matrix *W* ^((1)). The elements *W* ^((1)) that are positioned in the same row with the elements of ![ $$W^{(1)}_{i2}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq63.png) from the second column and in the same column with the elements of ![ $$W^{(1)}_{2j}=1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq64.png) from the second row, will change their values in *W* ^((1)) for 1. Such will be the elements ![ $$W^{(1)}_{11}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq65.png) and ![ $$W^{(1)}_{13}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq66.png). The rest of the elements *W* ^((2)) coincide with the respective elements of the matrix *W* ^((1)).![../images/480021_1_En_1_Chapter/480021_1_En_1_Equg_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equg_HTML.png)At the next step, the vertex *c* is added to the set of vertices. This does not result in appearance of new elements with value 1.![../images/480021_1_En_1_Chapter/480021_1_En_1_Equh_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equh_HTML.png)At the final step, we obtain *W* ^((4)) = *W* ^((3)), and the reachability matrix of digraph *D* will have the form![../images/480021_1_En_1_Chapter/480021_1_En_1_Equi_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equi_HTML.png)![ $$\square $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq67.png)Review Questions

1.  1.

    Define diagonal matrix, upper triangular matrix, lower triangular matrix, symmetric matrix and binary matrix.

2.  2.

    How is the matrix transposition operation performed?

3.  3.

    How is the Kronecker delta determined?

4.  4.

    What matrices are called symmetric? antisymmetric?

5.  5.

    Formulate the definition of product of two matrices of size *m* × *n* and *n* × *p*.

6.  6.

    What is the commutator of the matrices *A* and *B*?

7.  7.

    Define trace of a square matrix.

8.  8.

    What is algorithm?

9.  9.

    Enumerate the properties of an algorithm.

10.  10.

    How is the algorithm efficiency estimated?

11.  11.

    Explain the meaning of the notation *O*(*f*(*n*)).

12.  12.

    Describe the presentation of matrices in Python.

13.  13.

    Enumerate the basic matrix functions and the procedures of NumPy library.

14.  14.

    How are graphs presented in the computer memory?

15.  15.

    For solution of what problem is the Warshall algorithm used?

Problems

1.  1.1.

    Calculate 3*A* + 2*B*, where ![ $$A=\begin {bmatrix}2 &amp; 1 &amp; -1\\ 0 &amp; 1 &amp; 4\end {bmatrix},\;B=\begin {bmatrix}-2 &amp; 1 &amp; 0\\ -3 &amp; 2 &amp; 2\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq68.png).

2.  1.2.

    Calculate *AB*, where ![ $$A =\begin {bmatrix}1 &amp; -1 &amp; 0\\ 2 &amp; 3 &amp; 4 \end {bmatrix}\,{,}\; B= \begin {bmatrix} 1 &amp; 1\\ 2 &amp; -1\\ 3 &amp; 0 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq69.png). Find *B* ^(*T*) *A* ^(*T*) and (*A* *B*)^(*T*).

3.  1.3.Let the matrix *A* = (*a* [*ij*]) be of size *n* [1] × *n* [2] and the matrix *B* = (*b* [*ij*]) be of size *n* [2] × *n* [1]. Prove that the following equality is fulfilled:![ $$\displaystyle \begin{aligned} (AB)^T = B^T A^T,{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ38.png)(1.38)

    i.e. the transposed product of two matrices is equal to product of the transposed matrices in reversed order.

4.  1.4.

    Write the matrices of size 3 × 3, whose elements are determined by the formulas:

    1.  (1)

        *a* [*ij*] = (−1)^(*i*+*j*−1);

    2.  (2)

        ![ $$b_{ij} = \dfrac {i+j+|i-j|}{2}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq70.png);

    3.  (3)

        *c* [*ij*] = (*i* − 2)² + (*j* − 2)²;

    4.  (4)

        ![ $$d_{ij} = \sin {}(|i-j|)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq71.png).

    Calculate the sum of all elements *S* of each matrix.

5.  1.5.

    Let *A* = (*a* [*ij*]) be a square matrix of order ![ $$n\geqslant 3$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq72.png). Using the summation symbol ![ $$\sum $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq73.png), write the following values:

    1.  (1)

        the sum of the elements of the third row;

    2.  (2)

        the sum of the elements of the second column;

    3.  (3)

        the sum of squares of the diagonal elements;

    4.  (4)

        the module of the sum of the elements positioned on the secondary diagonal.

6.  1.6.

    How to write the sum of the elements of the square matrix positioned above the main diagonal using the summation sign? How to do this for the elements positioned below the main diagonal?

7.  1.7.A student carrying out an experiment in a chemical laboratory has accidentally spilled a reagent on an algebra notes page, where antisymmetric matrix was written. As a result, it was impossible to read some of its elements. If we denote such elements by symbol “?”, the notation will look as![ $$\displaystyle \begin{aligned} \begin{bmatrix} 0 &amp; 1 &amp; -1 &amp; ? \\ ? &amp; 0 &amp; 2 &amp; 2 \\ ? &amp; ? &amp; ? &amp; ? \\ 7 &amp; ? &amp; 0 &amp; ? \\ \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equj.png)

    Restore the unknown elements and write the original matrix.

8.  1.8.

    Determine the number of binary matrices of *n* rows and *n* columns that are

    1.  (1)

        symmetric and

    2.  (2)

        antisymmetric

    relative to the main diagonal.

9.  1.9.Calculate![ $$\displaystyle \begin{aligned} \mbox{a)} \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 1 &amp; 1 &amp; 2\\ 2 &amp; 2 &amp; 3\\ 3 &amp; 3 &amp; 4 \end{bmatrix} \begin{bmatrix} -1 &amp; -1\\ 2 &amp; 2\\ 1 &amp; 1\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix};\quad \mbox{b)} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix}^3\. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equk.png)
10.  1.10.Consider the binary matrices![ $$\displaystyle \begin{aligned} Q_1= \begin{bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad Q_2= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equl.png)

    Calculate *Q* [1] *Q* [2], *Q* [2] *Q* [1], ![ $$Q_1^2$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq74.png) and ![ $$Q_2^2$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq75.png).

11.  1.11.

    For what matrices *D* of the second order the square of *D* ² is equal to the zero matrix?

12.  1.12.

    Let the matrices *L* = [−2, −1, 0, 1, 2], *M* = [0, 2, 4, 6, 8] be specified. Calculate the products of *LM* ^(*T*) and *M* ^(*T*) *L*.

13.  1.13.The elements of the matrix *G* = (*g* [*ij*]) are determined in accordance with the rule![ $$\displaystyle \begin{aligned} g_{ij}= \begin{cases} 1, \text{ if }i\geqslant j,\\ 0, \text{ if }i &lt; j. \end{cases} \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equm.png)

    What are the elements of the matrix *G* ² equal to?

14.  1.14.

    At the examination in linear algebra, a student says that multiplication of two non-zero matrices will necessarily result in a non-zero matrix. Is the student right?

15.  ∗1.15.

    Let us denote by *x* [*i*] the number of processors produced by some plant starting from the beginning of the year. In particular, the plant’s operation during the first month is described by the vector *X* = [*x* [1], *x* [2], …, *x* [31]]^(*T*). Determine the matrix *D*, which should influence the *X*, in order to obtain the vector *Y* = [*x* [2] − *x* [1], *x* [3] − *x* [2], …, *x* [*n*] − *x* [*n*−1]]^(*T*): *Y* = *D* ⋅ *X*. The vector *Y*  reflects the daily production capacity gain of the plant.

16.  1.16.Calculate the product of the functional matrices *A*(*ψ*)*B*(*θ*)*A*(*φ*), if![ $$\displaystyle \begin{aligned} A(\varphi) = \begin{bmatrix} \cos\varphi &amp; \sin\varphi &amp; 0\\ -\sin\varphi &amp; \cos\varphi &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad B(\theta)= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; \cos\theta &amp; \sin\theta \\ 0 &amp; -\sin\theta &amp; \cos\theta \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equn.png)
17.  1.17.

    Calculate the commutator [*A*, *B*], if

    ![ $$A=\begin {bmatrix}7 &amp; 5 &amp; 3\\ 1 &amp; 3 &amp; 2\\ 2 &amp; 2 &amp; 7\end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq76.png), ![ $$B=\begin {bmatrix}6 &amp; 2 &amp; 3\\ 5 &amp; 2 &amp; 1\\ 1 &amp; 1 &amp; 6\end {bmatrix}.$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq77.png)

18.  1.18.

    Calculate the commutator [*A*, *B*], if *A* is an arbitrary matrix, *B* = *I* is identity matrix of the same order as *A*.

19.  1.19.Consider the matrices![ $$\displaystyle \begin{aligned} P_1= \begin{bmatrix} 0 &amp; -1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix},\quad P_2= \begin{bmatrix} 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; -1\\ 0 &amp; 1 &amp; 0 \end{bmatrix},\quad P_3= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ -1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ39.png)(1.39)

    Calculate the commutators [*P* [1], *P* [2]], [*P* [2], *P* [3]] and [*P* [3], *P* [1]].

20.  1.20.

    Is it true that for any square matrices *A*, *B* and *C* of the same size the equality [*A* + *B*, *C*] = [*A*, *C*] + [*B*, *C*] is fulfilled?

21.  1.21.Prove that for any matrices *A*, *B* and *C* of the same size, the identity is true![ $$\displaystyle \begin{aligned}{}[AB,C]\equiv A[B,C]+[A,C]B.{} \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ40.png)(1.40)
22.  1.22.

    Is it true that for any square matrices *A*, *B* and *C* of the same size the equality [*A*, [*B*, *C*]] = [[*A*, *B*], *C*] is fulfilled?

23.  1.23.

    Given the square matrices *A* and *B* of the same order. In what case the equality (*A* + *B*)² = *A* ² + 2*AB* + *B* ² is true?

24.  1.24.

    Is it true that if [*A*, *B*] = *O* and [*A*, *C*] = *O*, then the matrices *B* and *C* are commuting?

25.  1.25.

    Suppose that the sizes of the matrices *A*, *B* and *C* are equal to *n* [1] × *n* [2], *n* [2] × *n* [3] and *n* [3] × *n* [4], respectively. In order to calculate the product of *ABC*, the multiplication operations can be executed in two ways: (*A* ⋅ *B*) ⋅ *C* or *A* ⋅ (*B* ⋅ *C*). With what relation between the variables *n* [1], *n* [2], *n* [3] and *n* [4] the calculation using the first method—as (*A* ⋅ *B*) ⋅ *C*—will require less operations of multiplication of real numbers in comparison with the second method?

26.  1.26.

    Prove the correctness of the algorithm of change of values of two variables without using the auxiliary variable.

    *Listing 1.6*

    1  # Exchanging of values of variables a and b

    2  # without using the auxiliary variable

    3 a = a + b

    4 b = a - b

    5 a = a - b

27.  1.27.

    Prove the correctness of the algorithm of addition of square matrices.

    *Listing 1.7*

    1  # Addition of matrices A and B

    2 def matrix_add(A, B):

    3  if len(A) == len(B) and \

    4  len(A[0]) == len(B[0]):

    5  C = [[0 for j in range(len(A[0]))] \

    6  for i in range(len(A))]

    7 

    8  for i in range(len(A)):

    9  for j in range(len(A[0])):

    10  C[i][j] = A[i][j] + B[i][j]

    11 

    12  return C

28.  1.28.

    Prove the correctness of the square matrix multiplication algorithm.

    *Listing 1.8*

    1  # Multiplication of matrices A and B

    2 def matrix_mult(A, B):

    3  C = [[0 for j in range(len(B[0]))] \

    4  for i in range(len(A))]

    5 

    6  for i in range(len(A)):

    7  for j in range(len(B[0])):

    8  s = 0

    9 

    10  for k in range(len(B)):

    11  s += A[i][k] * B[k][j]

    12 

    13  C[i][j] = s

    14 

    15  return C

29.  1.29.

    Prove the correctness of the optimized matrix multiplication algorithm.

    *Listing 1.9*

    1  # Optimized multiplication

    2  # of matrices a and b

    3 def matrix_mult2(A, B):

    4  n = len(A)

    5 

    6  C = [[0 for i in range(n)] \

    7  for j in range(n)]

    8 

    9  D = [0 for i in range(n)]

    10 

    11  for i in range(n):

    12  for j in range(n):

    13  s = 0

    14 

    15  for k in range(n):

    16  D[k] = B[k][j]

    17 

    18  for k in range(n):

    19  s += A[i][k] * D[k]

    20 

    21  C[i][j] = s

    22 

    23  return C

    Note

    The considered option of matrix multiplication is optimized in such a manner as to preliminarily select the elements of the column *b*(*k*, *j*) into the intermediate array *d*, which may fully be placed in a fast cache memory.

30.  1.30.

    Determine the number of operations of addition of two numbers executed by the algorithm matrix_add for the matrices of size *N* × *N*.

31.  1.31.

    Determine the number of operations of addition and multiplication, executed by the algorithm matrix_mult for the matrices of size *N* × *N*.

32.  1.32.

    Suggest a method to decrease the number of addition operations executed by the algorithm matrix_mult.

33.  1.33.

    Let *A* [1], *A* [2] and *A* [3] be numerical matrices of size 50 × 25, 25 × 30 and 30 × 10, respectively. Determine the minimal number of multiplication operations required to calculate the product of *A* [1] *A* [2] *A* [3] by the standard algorithm matrix_mult, whose realization for square matrices is presented in Problem **1.28**.

34.  1.34.

    Let *A* [1], *A* [2], *A* [3] and *A* [4] be numerical matrices of size 25 × 10, 10 × 50, 50 × 5 and 5 × 30, respectively. Find the minimal number of multiplication operations, required for calculation of the product of *A* [1] *A* [2] *A* [3] *A* [4] by the standard algorithm matrix_mult.

35.  1.35.

    Let *A* [1], *A* [2], *A* [3] and *A* [4] be numerical matrices of size 100 × 20, 20 × 15, 15 × 50 and 50 × 100, respectively. Find the minimal number of multiplication operations required for calculation of the product of *A* [1] *A* [2] *A* [3] *A* [4] by the standard algorithm matrix_mult.

36.  ∗1.36.Prove that the number of methods for calculation of the product of the matrices *A* [1] *A* [2]…*A* [*m*+1], ![ $$m\geqslant 1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq78.png), or, in other words, the number of ways to place brackets in this product, where *A* [1], *A* [2], …, *A* [*m*+1] are numerical matrices of size *n* [1] × *n* [2], *n* [2] × *n* [3], …, *n* [*m*+1] × *n* [*m*+2], respectively, is equal to the **Catalan** ^([⁸](#fn8)) **number** ![ $$\mathcal {C}_m$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq79.png), determined by formula![ $$\displaystyle \begin{aligned} \mathcal{C}_m=\dfrac{1}{m+1}C(2m,m) \text{ for all } m\geqslant 1, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equ41.png)(1.41)

    where *C*(2*m*, *m*) is a binomial coefficient.

37.  1.37.

    Estimate the number of operations executed by Warshall algorithm  for obtaining the reachability matrix  of a digraph  .

38.  1.38.Using the Warshall algorithm, calculate the reachability matrix of the digraph *D*, presented in Fig. [1.5](#480021_1_En_1_Chapter.xhtml_Fig5).![../images/480021_1_En_1_Chapter/480021_1_En_1_Fig5_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Fig5_HTML.png)

    Fig. 1.5

    To Problem [**1.38**](#480021_1_En_1_Chapter.xhtml_Par418)

39.  1.39.

    One of the ways to modify the Warshall algorithm  consists in presentation of the rows of binary matrices as bit strings. In this case, for calculation of the elements of the matrices *W* ^((*k*)) for ![ $$1\leqslant i\leqslant N$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq80.png), the bitwise operation **or** is used. Find the number of operation in the bit strings executed by the given realization of the Warshall algorithm.

40.  1.40.

    Write the analytical expression for the function *f*(*n*), represented by the algorithm:

    *Listing 1.10*

    1 def f(n: int):

    2  temp = 0

    3 

    4  for i in range(1, n + 1):

    5  for j in range(1, n + 1):

    6  for k in range(j, n + 1):

    7  temp += 1

    8 

    9  return temp

41.  ∗1.41.

    Write the analytical expression for the function *g*(*n*), represented by the algorithm:

    *Listing 1.11*

    1 def g(n: int):

    2  temp = 0

    3 

    4  for i in range(1, n + 1):

    5  for j in range(n, i - 1, -1):

    6  for k in range(1, j + 1):

    7  temp += 1

    8 

    9  return temp

42.  ∗1.42.

    Write the analytical expression for the function *h*(*n*), represented by the algorithm:

    *Listing 1.12*

    1 def h(n: int):

    2  temp = 0

    3 

    4  for i in range(1, n + 1):

    5  for j in range(1, i + 1):

    6  for k in range(1, j + 1):

    7  for l in range(1, k + 1):

    8  temp += 1

    9 

    10  return temp

43.  1.43.Calculate the trace of the matrix *A* = (*a* [*ij*]), where ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq81.png), whose elements are specified by the formulas:

    1.  (1)

        *a* [*ij*] = *i* + *j*;

    2.  (2)

        *a* [*ij*] = *i* − *j*;

    3.  (3)

        ![ $$a_{ij} = \ln (i^2+j^2)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq82.png);

    4.  (4)

        ![ $$a_{ij} = \max (i,n-j)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq83.png);

    5.  (5)

        ![ $$a_{ij} = \min \left (\dfrac {1}{i},\dfrac {1}{j}\right )$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq84.png);

    6.  (6)

        ![ $$a_{ij} = \sin {}(\pi (i+2j))$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq85.png);

    7.  (7)

        ![ $$a_{ij} = \dfrac {n}{2}-(i+j)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq86.png);

    8.  (8)

        ![ $$a_{ij} = i+\dfrac {1}{j}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq87.png).

44.  1.44.

    Prove that the trace of the product of the square matrices does not depend on the order of multipliers: tr (*AB*) = tr (*BA*)  .

Answers and Solutions

1.  1.1

    *Solution.*

    We calculate the summands in the sum: ![ $$3A = \begin {bmatrix} 6 &amp; 3 &amp; -3\\ 0 &amp; 3 &amp; 12 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq88.png), ![ $$2B= \begin {bmatrix} -4 &amp; 2 &amp; 0\\ -6 &amp; 4 &amp; 4 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq89.png).

    We perform the matrix summation operation: ![ $$3A+2B = \begin {bmatrix} 2 &amp; 5 &amp; -3\\ -6 &amp; 7 &amp; 16 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq90.png).

1.  1.2

    *Solution.*

    We will calculate the product *AB* relying on the formula ([1.16](#480021_1_En_1_Chapter.xhtml_Equ16)) on page 7:![ $$\displaystyle \begin{aligned} A \cdot B &amp;= \begin{bmatrix} 1 &amp; -1 &amp; 0\\ 2 &amp; 3 &amp; 4 \end{bmatrix} \begin{bmatrix} 1 &amp; 1\\ 2 &amp; -1\\ 3 &amp; 0 \end{bmatrix} \\ &amp;=\begin{bmatrix} 1 \cdot 1 + (-1) \cdot 2 + 0 \cdot 3 &amp; 1 \cdot 1 + (-1) \cdot (-1) + 0 \cdot 0\\ 2 \cdot 1 + 3 \cdot 2 + 4 \cdot 3 &amp; 2 \cdot 1 + 3 \cdot (-1) + 4 \cdot 0 \end{bmatrix}= \begin{bmatrix} -1 &amp; 2\\ 20 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equo.png)

    We execute the matrix transposition operation:

    *A* ^(*T*) =  [ 1 2−1 3 0 4 ], *B* ^(*T*) =  [ 1 2 3 1 −1 0 ];

    ![ $$\displaystyle \begin{aligned} B^T \cdot A^T&amp;= \begin{bmatrix} 1 \cdot 1 + 2 \cdot (-1) + 3 \cdot 0 &amp; 1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4\\ 1 \cdot 1 + (-1) \cdot (-1) + 0 \cdot 0 &amp; 1 \cdot 2 + (-1) \cdot 3 + 0 \cdot 4\\ \end{bmatrix}\\ &amp;=\begin{bmatrix} -1 &amp; 20 \\ 2 &amp; -1 \\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equp.png)

    ![ $$(A \cdot B)^T= \begin {bmatrix} -1 &amp; 20\\ 2 &amp; -1 \end {bmatrix}.$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq91.png)

    Note that the equality (*AB*)^(*T*) = *B* ^(*T*) *A* ^(*T*) is fulfilled for any matrices *A* and *B*, for which the product *AB* is determined.

1.  1.3

    *Proof.*

    Based on the definition of the matrix transposition and on the formula ([1.16](#480021_1_En_1_Chapter.xhtml_Equ16)), the left part of the equality ([1.38](#480021_1_En_1_Chapter.xhtml_Equ38)) consists of elements:![ $$\displaystyle \begin{aligned} \big ((AB)^T\big )_{ij} = (AB)_{ji} = \sum _{k=1}^{n_1} a_{jk}b_{ki}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equq.png)

    where ![ $$1\leqslant i\leqslant n_3$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq92.png), ![ $$1\leqslant j\leqslant n_1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq93.png).

    Further, we represent elements of the right side of Eq. ([1.38](#480021_1_En_1_Chapter.xhtml_Equ38)) in the form![ $$\displaystyle \begin{aligned} (B^T A^T)_{ij} = \sum _{k=1}^{n_2} (B^T)_{ik}(A^T)_{kj} = \sum _{k=1}^{n_2} b_{ki}a_{jk} = \sum _{k=1}^{n_2} a_{jk}b_{ki}, \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equr.png)

    where ![ $$1\leqslant i\leqslant n_3$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq94.png), ![ $$1\leqslant j\leqslant n_1$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq95.png).

    It is proved that for all possible numbers *i* and *j* elements of matrices (*AB*)^(*T*) and *B* ^(*T*) *A* ^(*T*) coincide. In accordance with the definition of equality of matrices on page 4 we get![ $$\displaystyle \begin{aligned} (AB)^T = B^T A^T. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equs.png)

1.  1.4

    *Solution.*

    Having calculated the matrix elements by the specified formulas, we obtain

    1.  (1)

        ![ $$\begin {bmatrix} -1 &amp; 1 &amp; -1\\ 1 &amp; -1 &amp; 1\\ -1 &amp; 1 &amp; -1 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq96.png), the sum of all elements *S* = −1;

    2.  (2)

        [ 123 2 2 3 3 33 ], *S* = 22;

    3.  (3)

        [ 212 1 0 1 2 12 ], *S* = 12;

    4.  (4)

        ![ $$\begin {bmatrix} 0 &amp; \sin 1 &amp; \sin 2 \\ \sin 1 &amp; 0 &amp; \sin 1 \\ \sin 2 &amp; \sin 1 &amp; 0 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq97.png), ![ $$S = 4\sin 1 + 2\sin 2$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq98.png).

1.  1.5*Solution.*

    1.  (1)

        For the elements of the third row we have *i* = 3, *j* = 1, 2, …, *n*. Therefore, the sum of the elements of the third row is presented in the form ![ $$\sum \limits _{j=1}^n a_{3j}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq99.png).

    2.  (2)

        The elements of the second column may be written as *a* [*i*2], where *i* = 1, 2, …, *n*. Then, their sum is equal to ![ $$\sum \limits _{i=1}^n a_{i2}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq100.png).

    3.  (3)

        For the diagonal elements, the indices *i* and *j* coincide: *a* [*ii*]. The sum of squares of such elements is ![ $$\sum \limits _{i=1}^n a_{ii}^2$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq101.png).

    4.  (4)

        The secondary diagonal is formed by the elements whose sum of indices is greater by one to the order of the matrix: *i* + *j* = *n* + 1\. Therefore, *j* = (*n* + 1) − *i*, the module of the sum of these elements is also equal to ![ $$\mathrm {abs}\left (\sum \limits _{i=1}^n a_{i(n+1-i)}\right )$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq102.png).

1.  1.6

    *Solution.*

    Let us write the sum of the elements of the square matrix positioned above the main diagonal. The number of the elements to be summed up in the rows above the main diagonal decreases by one as the row number increases. Due to this, summation of the elements in the *i*-th row begins with *i* + 1, then the sum in one row will be ![ $$\sum \limits _{j=i+1}^n a_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq103.png). Performing the summation operation over all rows, we obtain ![ $$\sum \limits _{i=1}^n\sum \limits _{j=i+1}^n a_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq104.png).

    Now let us write the sum of the elements positioned below the main diagonal. The number of the elements to be summed up below the main diagonal increases by one as the row number increases. Then, the upper summation threshold should be equal to *i* − 1, and the sum for one row is calculated as ![ $$\sum \limits _{j=1}^{i-1} a_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq105.png). For the sum of the elements positioned below the main diagonal, we obtain ![ $$\sum \limits _{i=1}^n\sum \limits _{j=1}^{i-1} a_{ij}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq106.png).

1.  1.7

    *Solution.*

    By definition of an antisymmetric matrix, *A* ^(*T*) = −*A*, then![ $$\displaystyle \begin{aligned} A^T= \begin{bmatrix} 0 &amp; a_{21} &amp; a_{31} &amp; 7 \\ 1 &amp; 0 &amp; a_{32} &amp; a_{42} \\ -1 &amp; 2 &amp; a_{33} &amp; 0 \\ a_{14} &amp; 2 &amp; a_{34} &amp; a_{44} \\ \end{bmatrix},\quad -A= \begin{bmatrix} 0 &amp; -1 &amp; 1 &amp; -a_{14} \\ -a_{21} &amp; 0 &amp; -2 &amp; -2 \\ -a_{31} &amp; -a_{32} &amp; -a_{33} &amp; -a_{34} \\ -7 &amp; -a_{42} &amp; 0 &amp; -a_{44} \\ \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equt.png)Equating the respective matrix elements, we obtain![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 0 &amp; 1 &amp; -1 &amp; -7 \\ -1 &amp; 0 &amp; 2 &amp; 2 \\ 1 &amp; -2 &amp; 0 &amp; 0 \\ 7 &amp; -2 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equu.png)

1.  1.8

    *Solution.*

    First of all we should note that the number of the elements on the main diagonal of the matrix is *n*, while the number of the elements lying above it is *n*(*n* − 1)∕2.

    1.  (1)

        The elements of the symmetric matrix lying below the main diagonal are uniquely determined by the upper triangular part of the matrix; this can be done by 2^(*n*(*n*−1)∕2) methods. There exist 2^(*n*) methods for selection of diagonal elements. We obtain that the number of symmetric matrices of *n* rows and *n* columns is equal to 2^(*n*(*n*−1)∕2) ⋅ 2^(*n*) = 2^(*n*(*n*+1)∕2).

    2.  (2)

        The main diagonal of the antisymmetric matrix is filled with zeros. In order to determine such a matrix, it is sufficient to specify the elements above the main diagonal; this can be done by 2^(*n*(*n*−1)∕2) methods. Therefore, all in all there exist 2^(*n*(*n*−1)∕2) antisymmetric matrices of size *n* × *n*.

1.  1.9

    *Solution.*

    ![ $$\displaystyle \begin{aligned} \mbox{a)} \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 1 &amp; 1 &amp; 2\\ 2 &amp; 2 &amp; 3\\ 3 &amp; 3 &amp; 4 \end{bmatrix} \begin{bmatrix} -1 &amp; -1\\ 2 &amp; 2\\ 1 &amp; 1\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix}= \begin{bmatrix} 1 &amp; 1\\ 3 &amp; 3\\ 5 &amp; 5\\ 7 &amp; 7\\ \end{bmatrix} \begin{bmatrix} 4\\ 1 \end{bmatrix}= \begin{bmatrix} 5 \\ 15\\ 25\\ 35 \end{bmatrix}; \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equv.png)![ $$\displaystyle \begin{aligned} \mbox{b)} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix}^3&amp;= \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix}= \begin{bmatrix} -5 &amp; 6\\ -9 &amp; 10 \end{bmatrix} \begin{bmatrix} 1 &amp; -2\\ 3 &amp; -4 \end{bmatrix}{}\\{}&amp;= \begin{bmatrix} 13 &amp; -14\\ 21 &amp; -22 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equw.png)

1.  1.10

    *Solution.*

    ![ $$Q_1Q_2= \begin {bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix} \begin {bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end {bmatrix}= \begin {bmatrix} 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\\ 1 &amp; 0 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq107.png);

    ![ $$Q_2Q_1= \begin {bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end {bmatrix} \begin {bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix}= \begin {bmatrix} 0 &amp; 0 &amp; 1\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 1 &amp; 0 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq108.png);

    ![ $$Q_1^2= \begin {bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix} \begin {bmatrix} 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix}= \begin {bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq109.png);

    ![ $$Q_2^2= \begin {bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end {bmatrix} \begin {bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 0 \end {bmatrix}= \begin {bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq110.png).

1.  1.11

    *Solution.*

    Let the matrix *D* have the form [ *ab* *c* *d* ], where *a*, *b*, *c*, *d* are unknown real numbers.

    Let us square the *D* and equate the obtained result to the zero matrix.

    ![ $$\begin {bmatrix} a &amp; b\\ c &amp; d\\ \end {bmatrix} \begin {bmatrix} a &amp; b\\ c &amp; d\\ \end {bmatrix} = \begin {bmatrix} a^2+bc &amp; ab + bd\\ ac+dc &amp; bc + d^2\\ \end {bmatrix}= \begin {bmatrix} 0 &amp; 0\\ 0 &amp; 0\\ \end {bmatrix}.$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq111.png)

    Let us write the system of relatively unknown *a*, *b*, *c*, *d*:

    ![ $$\left \{ \begin {array}{rcl} a^2 + bc &amp; = &amp; 0,\\ c(a+d) &amp; = &amp; 0,\\ b(a+d) &amp; = &amp; 0,\\ bc + d^2 &amp; = &amp; 0.\\ \end {array} \right .\;$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq112.png)

    From the obtained system it follows that the matrix *D* should have the form ![ $$\begin {bmatrix} a &amp; b \\ c &amp; -a \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq113.png), and the variables *a*, *b* and *c* are bound by the condition *a* ² + *bc* = 0.

1.  1.12

    *Answer:*

    The size of the matrix *L* is equal to 1 × 5, the size of the matrix *M* ^(*T*) is equal to 5 × 1\. Therefore, the matrices *LM* ^(*T*) and *M* ^(*T*) *L* have the sizes 1 × 1 (this is a scalar) and 5 × 5, respectively. Having executed the multiplication operations, we obtain![ $$\displaystyle \begin{aligned} LM^T = [-2,-1,0,1,2]\, \begin{bmatrix} 0\\ 2\\ 4\\ 6\\ 8 \end{bmatrix} =(-2)\cdot 0+(-1)\cdot 2+0\cdot 4+1\cdot 6+2\cdot 8=20; \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equx.png)![ $$\displaystyle \begin{aligned} M^T L = \begin{bmatrix} 0\\ 2\\ 4\\ 6\\ 8 \end{bmatrix}\, [-2,-1,0,1,2] = \begin{bmatrix} 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0\\ -4 &amp; -2 &amp; 0 &amp; 2 &amp; 4\\ -8 &amp; -4 &amp; 0 &amp; 4 &amp; 8\\ -12 &amp; -6 &amp; 0 &amp; 6 &amp; 12\\ -16 &amp; -8 &amp; 0 &amp; 8 &amp; 16 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equy.png)

1.  1.13

    *Answer:*

    Let *H* = *G* ², then![../images/480021_1_En_1_Chapter/480021_1_En_1_Equz_HTML.png](images/480021_1_En_1_Chapter/480021_1_En_1_Equz_HTML.png)

1.  1.14

    *Solution.*

    Let *A* =  [ *t*0 0 0 ], ![ $$B= \begin {bmatrix} 0 &amp; 0\\ t &amp; 0 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq114.png), where ![ $$t\in \mathbb {R}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq115.png).

    As is easy to see, the equality *AB* = *O* is fulfilled here, therefore, the product of two non-zero matrices may be equal to a zero matrix. The student is wrong.

1.  1.16*Solution.*![ $$\displaystyle \begin{aligned} A(\psi ) B(\theta ) &amp;= \begin{bmatrix} \cos \psi &amp; \sin \psi &amp; 0\\ -\sin \psi &amp; \cos \psi &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; \cos \theta &amp; \sin \theta \\ 0 &amp; -\sin \theta &amp; \cos \theta \end{bmatrix} {}\\ {}&amp;= \begin{bmatrix} \cos \psi &amp; \sin \psi \cos \theta &amp; \sin \psi \sin \theta \\ -\sin \psi &amp; \cos \psi \cos \theta &amp; \cos \psi \sin \theta \\ 0 &amp; -\sin \theta &amp; \cos \theta \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equaa.png)![ $$\displaystyle \begin{aligned}\displaystyle A(\psi )B(\theta )A(\varphi ) {}\\\displaystyle {}= \begin{bmatrix} \cos \psi &amp; \sin \psi \cos \theta &amp; \sin \psi \sin \theta \\ -\sin \psi &amp; \cos \psi \cos \theta &amp; \cos \psi \sin \theta \\ 0 &amp; -\sin \theta &amp; \cos \theta \end{bmatrix} \begin{bmatrix} \cos \varphi &amp; \sin \varphi &amp; 0\\ -\sin \varphi &amp; \cos \varphi &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix} {}\\{}= \begin{bmatrix} \cos \psi \cos \varphi -\sin \psi \cos \theta \sin \varphi &amp; \cos \psi \sin \varphi +\sin \psi \cos \theta \cos \varphi &amp; \sin \psi \sin \theta \\ -\sin \psi \cos \varphi -\cos \psi \cos \theta \sin \varphi &amp; -\sin \psi \sin \varphi +\cos \psi \cos \theta \cos \varphi &amp; \cos \psi \sin \theta \\ \sin \theta \sin \varphi &amp; -\sin \theta \cos \varphi &amp; \cos \theta \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equab.png)

1.  1.17

    *Solution.*

    ![ $$AB= \begin {bmatrix} 7 &amp; 5 &amp; 3\\ 1 &amp; 3 &amp; 2\\ 2 &amp; 2 &amp; 7 \end {bmatrix} \, \begin {bmatrix} 6 &amp; 2 &amp; 3\\ 5 &amp; 2 &amp; 1\\ 1 &amp; 1 &amp; 6 \end {bmatrix}= \begin {bmatrix} 70 &amp; 27 &amp; 44\\ 23 &amp; 10 &amp; 18\\ 29 &amp; 15 &amp; 50 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq116.png),

    ![ $$BA= \begin {bmatrix} 6 &amp; 2 &amp; 3\\ 5 &amp; 2 &amp; 1\\ 1 &amp; 1 &amp; 6 \end {bmatrix} \, \begin {bmatrix} 7 &amp; 5 &amp; 3\\ 1 &amp; 3 &amp; 2\\ 2 &amp; 2 &amp; 7 \end {bmatrix}= \begin {bmatrix} 50 &amp; 42 &amp; 43\\ 39 &amp; 33 &amp; 26\\ 20 &amp; 20 &amp; 47 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq117.png),

    ![ $$[A,B]= AB-BA= \begin {bmatrix} 20 &amp; -15 &amp; 1\\ -16 &amp; -23 &amp; -8\\ 9 &amp; -5 &amp; 3 \end {bmatrix}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq118.png).

1.  1.18

    *Answer:* [*A*, *I*] = *O*.

1.  1.19

    *Answer:*

    [*P* [1], *P* [2]] = *P* [3], [*P* [2], *P* [3]] = *P* [1] and [*P* [3], *P* [1]] = *P* [2].

1.  1.20

    *Solution.*

    Yes, the equality [*A* + *B*, *C*] = [*A*, *C*] + [*B*, *C*] is true for any square matrices *A*, *B* and *C* of the same size. Simple calculations show that![ $$\displaystyle \begin{aligned}{}[(A+B), C] = (A+B)C-C(A+B)= AC-CA+BC-CB =[A,C]+[B,C]. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equac.png)

1.  1.21

    *Proof.*

    Transform the right side of the equality ([1.40](#480021_1_En_1_Chapter.xhtml_Equ40)), relying on the definition of ([1.20](#480021_1_En_1_Chapter.xhtml_Equ20)):![ $$\displaystyle \begin{aligned} A[B,C]+[A,C]B = A(BC-CB) + (AC-CA)B. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equad.png)Then, remove the brackets and indicate the similar summands, following which use the definition of the commutator once again:![ $$\displaystyle \begin{aligned} A[B,C]+[A,C]B = ABC - ACB + ACB - CAB = ABC - CAB = [AB,C]. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equae.png)

    Thus the identity ([1.40](#480021_1_En_1_Chapter.xhtml_Equ40)) is proved.

1.  1.22

    *Solution.*

    No, the equality [*A*, [*B*, *C*]] = [[*A*, *B*], *C*] is fulfilled not for all *A*, *B* and *C*, as the following counterexample shows:![ $$\displaystyle \begin{aligned} &amp;A= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 0 \end{bmatrix},\; B= \begin{bmatrix} 0 &amp; 1 \\ 0 &amp; 0 \end{bmatrix},\; C= \begin{bmatrix} 0 &amp; 0 \\ 1 &amp; 0 \end{bmatrix},\\ &amp;[A,[B,C]]= \begin{bmatrix} 0 &amp; 0 \\ 0 &amp; 0 \end{bmatrix},\; [[A,B],C]= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equaf.png)

    Therefore, for the arbitrary matrices [*A*, [*B*, *C*]] ≠ [[*A*, *B*], *C*].

1.  1.23

    *Answer:* the equality is true in the case *AB* = *BA*, i.e. if the matrices are commuting.

1.  1.24

    *Solution.*

    This is not true. The following counterexample can be given to the proposition from the problem situation:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix},\quad B= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix},\quad C= \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equag.png)In this case, the equalities [*A*, *B*] = [*A*, *C*] = *O* are fulfilled, while![ $$\displaystyle \begin{aligned}{}[B,C]= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix} \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix}- \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}= \begin{bmatrix} 0 &amp; -2 \\ -2 &amp; 0 \end{bmatrix}\neq O. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equah.png)

    Therefore, the matrices *B* and *C* are not necessarily commuting.

1.  1.25

    *Solution.*

    Calculate the number of multiplication operations for each of the two methods.

    1.  (1)

        During multiplication of each row of the matrix *A* by each column of the matrix *B*, *n* [2] multiplication operations are performed. Since the number of rows is *n* [1], and the number of columns is *n* [3], as a result we obtain *n* [1] *n* [2] *n* [3] operations. The matrix *AB* has the size *n* [1] × *n* [3]; then for obtaining the matrix *ABC* from *AB* and *C* we need *n* [1] *n* [3] *n* [4] operations of multiplication of real numbers. Thus, the calculation of (*AB*)*C* requires *n* [1] *n* [3](*n* [2] + *n* [4]) multiplication operations.

    2.  (2)

        Reasoning similarly, we obtain *n* [2] *n* [4](*n* [1] + *n* [3]) multiplication operations required for calculation by the scheme *A*(*BC*).

    As a result, calculation by the first method—as (*AB*)*C*—requires less operations of multiplication of real numbers when fulfilling the condition *n* [1] *n* [3](*n* [2] + *n* [4]) < *n* [2] *n* [4](*n* [1] + *n* [3]).

1.  1.30

    *Answer:* for calculation of the sum of two matrices *A* and *B* we will need *N* ² additions for determining each of *N* ² elements *A* + *B*.

1.  1.31

    *Solution.*

    Each of *N* ² elements of the matrix *AB* is calculated as a scalar product of two vectors of size *N*, which, respectively, requires *N* additions and *N* multiplications. The total number of both additions and multiplications appears to be equal to *N* ⋅ *N* ² = *N* ³.

1.  1.32

    *Solution.*

    The cycle body by the variable *k* may be rewritten in the form

        C[i][j] = A[i][0] ∗ B[0][j]    for k in range(1, len(B)):        C[i][j] = C[i][j] + A[i][k] ∗ B[k][j]

    Then the number of additions reduces to *N* ³ − *N* ², while the number of multiplications remains unchanged.

1.  1.33

    *Solution.*

    As is known, the number of multiplication operations required to calculate the product of matrices of size *n* [1] × *n* [2] and *n* [2] × *n* [3] equals to *n* [1] *n* [2] *n* [3]. (Recall that the product of two matrices is defined if the number of columns of the first one coincides with the number of rows of the second one.) Due to associativity of the multiplication operation, the product *A* [1] *A* [2] *A* [3] can be calculated in two ways: (*A* [1] *A* [2])*A* [3] and *A* [1](*A* [2] *A* [3]).

    In the first case, we will need 50 ⋅ 25 ⋅ 30 + 50 ⋅ 30 ⋅ 10 = 52 500 multiplications and in the second case— 25 ⋅ 30 ⋅ 10 + 50 ⋅ 25 ⋅ 10 = 20 000\. So, the minimal number of multiplication operations required to calculate the elements of the matrix *A* [1] *A* [2] *A* [3] by the standard algorithm equals to 20 000.

    Note

    There exists an efficient algorithm for finding the order of multiplications in the product *A* [1] *A* [2]…*A* [*n*], *n* > 2, with the minimal number of operations [[16](#480021_1_En_1_Chapter.xhtml_CR16)].

1.  1.34

    *Answer:* 7500.

1.  1.35

    *Answer:* 255,000.

1.  1.37

    *Solution.*

    In order to calculate *W*[*i*, *j*] in the rows with numbers 14–15 (see the algorithm on page 21), two logical operations are required. Since this row is executed *N* × *N* × *N* = *N* ³ times, where *N* is the size of the adjacency matrix of the digraph, the full number of operations for obtaining *M* ^∗ equals to 2*N* ³.

1.  1.38*Answer:*![ $$\displaystyle \begin{aligned} M^*= \begin{bmatrix} 0 &amp; 1 &amp; 1 &amp; 1 &amp; 1 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 1 &amp; 1 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equai.png)

1.  1.40

    *Answer:* ![ $$f(N)=\dfrac {N^2(N+1)}{2}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq119.png).

1.  1.41

    *Answer:* ![ $$g(N)=\dfrac {N(N+1)(2N+1)}{6}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq120.png).

1.  1.42

    *Answer:* ![ $$h(N)=\dfrac {N(N+1)(N+2)(N+3)}{24}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq121.png).

1.  1.43*Answer:*

    1.  (1)

        tr *A* = *n*(*n* + 1);

    2.  (2)

        tr *A* = 0;

    3.  (3)

        ![ $$\mathrm {tr}\,A = n\ln 2+2\ln (n!)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq122.png), where ![ $$n!=\prod \limits _{i=1}^n i$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq123.png) is factorial of the number *n*;

    4.  (4)

        ![../images/480021_1_En_1_Chapter/480021_1_En_1_IEq124_HTML.gif](images/480021_1_En_1_Chapter/480021_1_En_1_IEq124_HTML.gif) where ![ $$k\in \mathbb {N}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq125.png);

    5.  (5)

        tr *A* = *H* [*n*], where ![ $$H_n=\sum \limits _{i=1}^n \dfrac {1}{i}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq126.png) is the *n*-th harmonic number;

    6.  (6)

        tr *A* = 0;

    7.  (7)

        ![ $$\mathrm {tr}\,A = -\dfrac {1}{2}n(n+2)$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq127.png);

    8.  (8)

        ![ $$\mathrm {tr}\,A = \dfrac {1}{2}n(n+1)+H_n$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_IEq128.png), where *H* [*n*] is harmonic number (see above).

1.  1.44

    *Proof.*

    The trueness of the statement tr (*AB*) = tr (*BA*) follows from the chain of equalities:![ $$\displaystyle \begin{aligned} \mathrm{tr}\,(AB)=\sum _{i,j}a_{ij}b_{ji} =\sum _{i,j}b_{ji}a_{ij}\stackrel{i\leftrightarrow j}{=}\sum _{i,j}b_{ij}a_{ji}=\mathrm{tr}\,(BA). \end{aligned}$$ ](images/480021_1_En_1_Chapter/480021_1_En_1_Chapter_TeX_Equaj.png)

Footnotes[1](#480021_1_En_1_Chapter.xhtml_Fn1_source)[2](#480021_1_En_1_Chapter.xhtml_Fn2_source)[3](#480021_1_En_1_Chapter.xhtml_Fn3_source)[4](#480021_1_En_1_Chapter.xhtml_Fn4_source)[5](#480021_1_En_1_Chapter.xhtml_Fn5_source)[6](#480021_1_En_1_Chapter.xhtml_Fn6_source)[7](#480021_1_En_1_Chapter.xhtml_Fn7_source)[8](#480021_1_En_1_Chapter.xhtml_Fn8_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_2](https://doi.org/10.1007/978-3-030-61541-3_2)

# 2. Matrix Algebra

Sergei Kurgalin^([1](#480021_1_En_2_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_2_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 2.1 Determinant of a Matrix: Determinants of the Second and Third Order

One of the fundamental notions of linear algebra is the **determinant of a square matrix** . Let us begin considering this notion with the determinants of the second  and third  order.

We will associate the matrix ![ $$A=\begin {bmatrix} a_{11} &amp; a_{12}\\ a_{21} &amp; a_{22}\\ \end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq1.png) of size 2 × 2 with the number![ $$\displaystyle \begin{aligned} a_{11}a_{22}-a_{21}a_{12},{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ1.png)(2.1)which is called the **second order determinant** of the matrix *A* and is denoted as![ $$\displaystyle \begin{aligned} \Delta \equiv \det A \equiv |A| \equiv \begin{vmatrix} a_{11} &amp; a_{12}\\ a_{21} &amp; a_{22} \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ2.png)(2.2)Example 2.1

If ![ $$A=\begin {bmatrix}3 &amp; 2\\ 1 &amp; 5\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq2.png), then ![ $$\Delta =\begin {vmatrix}3 &amp; 2\\ 1 &amp; 5\end {vmatrix} = 3 \cdot 5 - 1\cdot 2=13.$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq3.png) ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq4.png)

**Third order determinant** of the matrix *A* of size 3 × 3 is a number obtained by the following formula:![ $$\displaystyle \begin{aligned} \Delta&amp; \equiv &amp;\det A \equiv |A| \equiv \begin{vmatrix} a_{11} &amp; a_{12} &amp; a_{13}\\ a_{21} &amp; a_{22} &amp; a_{23}\\ a_{31} &amp; a_{32} &amp; a_{33} \end{vmatrix}\\ &amp;=&amp; a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}\\ &amp;&amp;-a_{13}a_{22}a_{31}-a_{12}a_{21}a_{33}-a_{11}a_{23}a_{32}. {} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ3.png)(2.3)The formula ([2.3](#480021_1_En_2_Chapter.xhtml_Equ3)) can be easily remembered with the help of the **triangle rule**:  the value of the third order determinant is equal to the algebraic sum of six terms, each being a product of three elements, one from each row and each column of the matrix *A*. The sign “+ ” is taken by the product of the elements lying on the main diagonal, and two products of the elements forming within the matrix triangles with bases parallel to the main diagonal. The sign “−” is taken by the products of the elements lying on the secondary diagonal, and two products of the elements forming triangles with bases parallel to the secondary diagonal (see Fig. [2.1](#480021_1_En_2_Chapter.xhtml_Fig1)). Unfortunately, triangle rule is only applicable to calculation of the determinants of matrices of size 3 × 3\. The next Sect. [2.2](#480021_1_En_2_Chapter.xhtml_Sec2) describes what to do with the matrices of greater size.![../images/480021_1_En_2_Chapter/480021_1_En_2_Fig1_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Fig1_HTML.png)

Fig. 2.1

The scheme “triangle rule” for calculation of the third order determinant

Example 2.2![ $$\displaystyle \begin{aligned} \det A &amp;= {} |A| = \begin{vmatrix} 4 &amp; 2 &amp; 2\\ -4 &amp; -3 &amp; 1\\ 3 &amp; 0 &amp; 3 \end{vmatrix}\\ &amp;= 4\cdot (-3)\cdot 3 + 2\cdot 1\cdot 3 + 2\cdot (-4)\cdot 0 \\ &amp;\quad -2\cdot (-3)\cdot 3 - 2\cdot (-4) \cdot 3- 4\cdot 1 \cdot 0 \\ &amp; = -36 + 6 + 0 + 18 + 24 - 0 = 12\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equa.png)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq5.png)

Note that the first order determinant  for the matrix *A* = [*a* [11]], consisting of one element, is equal to the value of this element: ![ $$\det [a_{11}] = a_{11}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq6.png).

## 2.2 Determinants of the *n*-th order: Minors

The determinant of the *n*-th order  , where ![ $$n\geqslant 2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq7.png), has the form![ $$\displaystyle \begin{aligned} \Delta = \begin{vmatrix} a_{11} &amp; a_{12} &amp; \dots &amp; a_{1n}\\ a_{21} &amp; a_{22} &amp; \dots &amp; a_{2n}\\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ a_{n1} &amp; a_{n2} &amp; \dots &amp; a_{nn} \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ4.png)(2.4)

By analogy with ([2.3](#480021_1_En_2_Chapter.xhtml_Equ3)) it is a polynomial each summand of which is a product of exactly *n* elements of the matrix (*a* [*ij*]), and only one multiplier is included into the product from each row and each column of this matrix.

Now let us turn to strict definitions.

Let the ordered set of indices (*k* [1], *k* [2], …, *k* [*n*]) form some permutation of the numbers 1, 2, …, *n*. For *n* first natural numbers, as is easy to see, there exist *n*! pairwise different permutations.

**Inversion in permutation** or simply **inversion** is the pair (*k* [1], *k* [2]), where the greater number stands before the smaller one: *k* [1] > *k* [2].

Example 2.3

In the collection (4, 3, 2, 1) there are six inversions: (4, 3), (4, 2), (4, 1), (3, 2), (3, 1), (2, 1); there are no other inversions in this collection. ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq8.png)

Note

The only permutation that contains no inversion is the identity permutation  (1, 2, …, *n*).

**Determinant** of the *n*-th order  of the matrix (*a* [*ij*]) is the sum![ $$\displaystyle \begin{aligned} \det A = \sum_{\text{perm}} (-1)^{\sigma} a_{1k_1}a_{2k_2}\dots a_{nk_n},{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ5.png)(2.5)where summation is performed over all permutations, *σ* is the number of inversions in the permutation (*k* [1], *k* [2], …, *k* [*n*]). The determinant contains *n*! terms, half of which is taken with a positive sign and half with a negative sign.Example 2.4

Let us expand the definition ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5)) for the case *n* = 2.

SolutionFor *n* = 2 we have 2! = 1 ⋅ 2 = 2 permutations, namely *k* [1] = 1, *k* [2] = 2 and *k* [1] = 2, *k* [2] = 1\. The sum in ![ $$\det A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq9.png) will consist of two terms: *a* [11] *a* [22] and *a* [12] *a* [21], taken with positive and negative signs, respectively:![ $$\displaystyle \begin{aligned} \det A = \sum_{\text{perm}} (-1)^{\sigma} a_{1k_1}a_{2k_2}=(-1)^0a_{11}a_{22}+(-1)^1a_{12}a_{21}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ6.png)(2.6)The obtained formula exactly correlates with the definition ([2.1](#480021_1_En_2_Chapter.xhtml_Equ1)), provided in Sect. [2.1](#480021_1_En_2_Chapter.xhtml_Sec1). ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq10.png)

If we remove from the matrix *A* of the *n*-th order the *i*-th row and the *j*-th column, then we will obtain the matrix of the (*n* − 1)-th order, whose determinant is called the **complementary minor of the element** *a* [*ij*] of the matrix *A* and is denoted by *M* [*ij*].

The variable *A* [*ij*] = (−1)^(*i*+*j*) *M* [*ij*] is called the **algebraic complement** (**cofactor**)  of the element *a* [*ij*] of the matrix *A*.

Example 2.5Given the determinant![ $$\displaystyle \begin{aligned} \Delta= \begin{vmatrix} 2 &amp; 1 &amp; -2\\ 3 &amp; -1 &amp; 4\\ -3 &amp; 5 &amp; 0 \end{vmatrix}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ7.png)(2.7)then the complementary minors of the elements of the matrix *a* [23] and *a* [31] and their cofactors are equal to![ $$\displaystyle \begin{aligned} M_{23}= \begin{vmatrix} 2 &amp; 1\\ -3 &amp; 5 \end{vmatrix} =10+3=13, \;\; A_{23}=(-1)^{2+3} M_{23} = (-1) \cdot 13=-13, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ8.png)(2.8)![ $$\displaystyle \begin{aligned} M_{31}= \begin{vmatrix} 1 &amp; -2\\ -1 &amp; 4 \end{vmatrix}=4-2=2, \;\; A_{31}=(-1)^{3+1}M_{31}=2\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ9.png)(2.9)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq11.png)Theorem 2.1 (Laplace^([⁹](#fn9)))*For the determinant of the matrix A *= (*a* [*ij*]) *the following formulas are true:*![ $$\displaystyle \begin{aligned} \det A = \sum_{j=1}^n a_{ij}A_{ij},\quad i=1,2,\dots, n,{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ10.png)(2.10)![ $$\displaystyle \begin{aligned} \det A = \sum_{i=1}^n a_{ij}A_{ij},\quad j=1,2,\dots, n,{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ11.png)(2.11)

*i.e. the determinant can be expanded over any row or any column, using the cofactors of the matrix elements.*

The formulas ([2.10](#480021_1_En_2_Chapter.xhtml_Equ10)) and ([2.11](#480021_1_En_2_Chapter.xhtml_Equ11)) allow reducing the calculation of the determinant of the *n*-th order to calculation of the determinant of the (*n* − 1)-th order. The procedure of reduction of order continues until we arrive at the determinants of the second and third order, which are relatively easy to calculate.

Relations ([2.10](#480021_1_En_2_Chapter.xhtml_Equ10)) and ([2.11](#480021_1_En_2_Chapter.xhtml_Equ11)) are referred to as the **Laplace expansions** .

Example 2.6Let us calculate the determinant of the fourth order, expanding it in the first column:![ $$\displaystyle \begin{aligned} \Delta=&amp; \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 2 &amp; 1 &amp; -1 &amp; 2\\ 6 &amp; 2 &amp; 1 &amp; 0\\ 2 &amp; 3 &amp; 0 &amp; -5 \end{vmatrix}= 2 \begin{vmatrix} 1 &amp; -1 &amp; 2\\ 2 &amp; 1 &amp; 0\\ 3 &amp; 0 &amp; -5 \end{vmatrix}- 2 \begin{vmatrix} 3 &amp; -3 &amp; 4\\ 2 &amp; 1 &amp; 0\\ 3 &amp; 0 &amp; -5 \end{vmatrix}+ 6 \begin{vmatrix} 3 &amp; -3 &amp; 4\\ 1 &amp; -1 &amp; 2\\ 3 &amp; 0 &amp; -5\\ \end{vmatrix}\\ &amp;-2 \begin{vmatrix} 3 &amp; -3 &amp; 4\\ 1 &amp; -1 &amp; 2\\ 2 &amp; 1 &amp; 0\\ \end{vmatrix} =2(-5+0+0-6-0-10)\\ &amp;-2(-15+0+0-12-0-30)+6(15-18+0+12-0-15)\\ &amp;-2(0-12+4+8-6-0)=-42+114-36+12=48\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equb.png)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq12.png)

## 2.3 General Properties of Determinants: Elementary Transformations of a Matrix

Let us enumerate the general properties of determinants [[43](#480021_1_En_2_Chapter.xhtml_CR43), [63](#480021_1_En_2_Chapter.xhtml_CR63)].

Property 1During transposition of a matrix, its determinant does not change:![ $$\displaystyle \begin{aligned} \det\,A^T=\det\,A. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ12.png)(2.12)Property 2

After exchange of two rows (columns) of a matrix, the determinant changes its sign.

Property 3

The determinant of a matrix with two identical rows (columns) is equal to zero.

Property 4

The determinant of a matrix with two proportional rows (columns) is equal to zero.

Property 5

The determinant of a matrix will not change if to all elements of its row (column) are added the respective elements of another row (column), multiplied by the same number.

Property 6The determinant of a product of matrices is equal to the product of determinants, i.e.![ $$\displaystyle \begin{aligned} \det (A\cdot B)=\det\,A \cdot \det\,B. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ13.png)(2.13)Property 7

The determinant of a triangular matrix coincides with the product of the elements standing on the main diagonal.

Property 8

If all the elements of some row (column) of a matrix are multiplied by the same number, its determinant will be multiplied by this number.

Property 9If all the elements of the *i*-th row of a determinant are given as a sum of two terms *a* [*ij*] = *u* [*j*] + *v* [*j*] for *j* = 1, …, *n*, then the determinant is equal to the sum of two determinants of the following form:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ14_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ14_HTML.png)(2.14)Property 10

If all the elements of some row or column of a matrix are equal to zero, then its determinant is equal to zero.

**Elementary transformations** of a matrix are such transformations that are associated with Properties 2, 5, 8: exchange of two rows (columns); multiplication of a row (column) by a non-zero number; addition to one of the matrix row of another one, multiplied by any non-zero number (the same for the columns).

With the help of the elementary transformations, the matrix may be reduced to a triangular form, while its determinant may then be easily obtained using Property 7.

Example 2.7Calculate the determinant![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 2 &amp; 1 &amp; -1 &amp; 2\\ 6 &amp; 2 &amp; 1 &amp; 0\\ 2 &amp; 3 &amp; 0 &amp; -5 \end{vmatrix} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ15.png)(2.15)using the elementary transformations of the matrix corresponding to this determinant.Solution

1.  (1)

    We subtract from the second and fourth rows the first row, and from the third row—the first row multiplied by 3.

    As a result we obtain![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 2 &amp; 1 &amp; -1 &amp; 2\\ 6 &amp; 2 &amp; 1 &amp; 0\\ 2 &amp; 3 &amp; 0 &amp; -5 \end{vmatrix} = \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 0 &amp; -2 &amp; 2 &amp; -2\\ 0 &amp; -7 &amp; 10 &amp; -12\\ 0 &amp; 0 &amp; 3 &amp; -9 \end{vmatrix}; \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ16.png)(2.16)
2.  (2)add to the third row the second row multiplied by ![ $$-\dfrac {7}{2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq13.png):![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 0 &amp; -2 &amp; 2 &amp; -2\\ 0 &amp; 0 &amp; 3 &amp; -5\\ 0 &amp; 0 &amp; 3 &amp; -9 \end{vmatrix}; \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ17.png)(2.17)
3.  (3)subtract from the fourth row the third row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 3 &amp; -3 &amp; 4\\ 0 &amp; -2 &amp; 2 &amp; -2\\ 0 &amp; 0 &amp; 3 &amp; -5\\ 0 &amp; 0 &amp; 0 &amp; -4 \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ18.png)(2.18)

As a result we obtain the determinant of the upper triangular matrix, which is equal to the product of the elements positioned on the main diagonal:![ $$\displaystyle \begin{aligned} 2 \cdot (-2) \cdot 3 \cdot (-4) = 48\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ19.png)(2.19)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq14.png)Note

Note that linear algebra knows alternative methods to find the variable ![ $$\det A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq15.png), in particular, the axiomatic definition [[63](#480021_1_En_2_Chapter.xhtml_CR63)].

## 2.4 Inverse Matrix

Let *A* be a square matrix of size *n* × *n*, and *I* is an identity matrix  of the same size.

The matrix *B* is called the **inverse** of the matrix *A*, if the following equalities are fulfilled![ $$\displaystyle \begin{aligned} A\cdot B = B\cdot A = I. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equc.png)

The matrix inverse of *A* is denoted as *A* ^(−1).

Note that the inverse matrix exists not for every matrix.

Theorem 2.2

*If the determinant of the matrix A is equal to zero, i.e.* ![ $$\det \,A=0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq16.png) *, then the inverse matrix of A* ^(−1) *does not exist.*

A square matrix is referred to as **nonsingular** (or **nondegenerate** ), if an inverse matrix is determined for it. Otherwise, *A* is a **singular** (**degenerate** ) matrix. It is known that the matrix inverse of the nonsingular matrix is the only one.

Theorem 2.3*If the determinant of the matrix A *= (*a* [*ij*]) *is other than zero, i.e.* ![ $${\Delta =\det \,A \ne 0}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq17.png) *, then the inverse matrix exists:*![ $$\displaystyle \begin{aligned} A^{-1}=\dfrac{1}{\Delta} \left( A_{ij} \right)^T, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ20.png)(2.20)

*where* (*A* [*ij*]) *is a matrix formed by cofactors of the elements a* [*ij*] *of the matrix A (cofactor matrix)* .

Note

A matrix transposed to (*A* [*ij*]) is called **adjugate** , or **classical adjoint** , relative to the original one [[15](#480021_1_En_2_Chapter.xhtml_CR15), [35](#480021_1_En_2_Chapter.xhtml_CR35), [64](#480021_1_En_2_Chapter.xhtml_CR64), [65](#480021_1_En_2_Chapter.xhtml_CR65)].

The following statements are true:

1.  1.

    If the matrix *A* is invertible, then *A* ^(*T*) is also invertible, and (*A* ^(*T*))^(−1) = (*A* ^(−1))^(*T*).

2.  2.

    If the matrices *A* and *B* are invertible, then (*A* *B*)^(−1) = *B* ^(−1) *A* ^(−1).

3.  3.

    The matrix inverse of the upper (lower) triangular matrix is also the upper (lower) triangular one  .

4.  4.

    If *A* ^(−1) exists, then ![ $$\det (A^{-1}) = \dfrac {1}{\det \,A}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq18.png).

Example 2.8Find the inverse matrix of the matrix:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 2 &amp; 5 &amp; 7\\ 6 &amp; 3 &amp; 4\\ 5 &amp; -2 &amp; -3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ21.png)(2.21)SolutionThe determinant of the matrix is equal to![ $$\displaystyle \begin{aligned} \det A &amp;= 2 \begin{vmatrix} 3 &amp; 4\\ -2 &amp; -3 \end{vmatrix}- 5 \begin{vmatrix} 6 &amp; 4\\ 5 &amp; -3 \end{vmatrix}+ 7 \begin{vmatrix} 6 &amp; 3\\ 5 &amp; -2 \end{vmatrix}\notag\\ &amp;=2(-9+8)-5(-18-20)+7(-12-15)=-1\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ22.png)(2.22)Calculate the cofactors:![ $$\displaystyle \begin{aligned} A_{11}=(-1)^{1+1} \begin{vmatrix} 3 &amp; 4\\ -2 &amp; -3 \end{vmatrix}=-1,\; A_{12}=(-1)^{1+2} \begin{vmatrix} 6 &amp; 4\\ 5 &amp; -3 \end{vmatrix}=38, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ23.png)(2.23)![ $$\displaystyle \begin{aligned} A_{13}=(-1)^{1+3} \begin{vmatrix} 6 &amp; 3\\ 5 &amp; -2 \end{vmatrix}=-27,\; A_{21}=(-1)^{2+1} \begin{vmatrix} 5 &amp; 7\\ -2 &amp; -3 \end{vmatrix}=1, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ24.png)(2.24)![ $$\displaystyle \begin{aligned} A_{22}=(-1)^{2+2} \begin{vmatrix} 2 &amp; 7\\ 5 &amp; -3 \end{vmatrix}=-41,\; A_{23}=(-1)^{2+3} \begin{vmatrix} 2 &amp; 5\\ 5 &amp; -2 \end{vmatrix}=29, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ25.png)(2.25)![ $$\displaystyle \begin{aligned} A_{31}=(-1)^{3+1} \begin{vmatrix} 5 &amp; 7\\ 3 &amp; 4 \end{vmatrix}=-1,\; A_{32}=(-1)^{3+2} \begin{vmatrix} 2 &amp; 7\\ 6 &amp; 4 \end{vmatrix}=34, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ26.png)(2.26)![ $$\displaystyle \begin{aligned} A_{33}=(-1)^{3+3} \begin{vmatrix} 2 &amp; 5\\ 6 &amp; 3 \end{vmatrix}=-24\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ27.png)(2.27)Write the matrix formed by the cofactors:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1 &amp; 38 &amp; -27\\ 1 &amp; -41 &amp; 29\\ -1 &amp; 34 &amp; -24 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ28.png)(2.28)As a result, the desired inverse matrix will have the form:![ $$\displaystyle \begin{aligned} A^{-1}= \dfrac{1}{(-1)} \begin{bmatrix} -1 &amp; 1 &amp; -1\\ 38 &amp; -41 &amp; 34\\ -27 &amp; 29 &amp; -24 \end{bmatrix}= \begin{bmatrix} 1 &amp; -1 &amp; 1\\ -38 &amp; 41 &amp; -34\\ 27 &amp; -29 &amp; 24 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ29.png)(2.29)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq19.png)

## 2.5 Integer Powers of a Matrix

The notion of raising a number to an integer power in matrix algebra is easily generalized. By definition we have![ $$\displaystyle \begin{aligned} A^0=I,\quad A^1=A,\quad A^2=AA,\quad A^3=AAA,\quad \dots, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ30.png)(2.30)and if *A* is a nondegenerate matrix, then![ $$\displaystyle \begin{aligned} A^{-p}=(A^{-1})^p = (A^p)^{-1}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ31.png)(2.31)For diagonal matrices, their *p*-th power preserves the property of diagonality  :![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ32_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ32_HTML.png)(2.32)for all integer *p*.

In order to solve the following problems, we will need the mathematical induction method.

### 2.5.1 Mathematical Induction Method

For proving the statements depending on a natural parameter, mathematics widely uses the **mathematical induction method** [[1](#480021_1_En_2_Chapter.xhtml_CR1), [17](#480021_1_En_2_Chapter.xhtml_CR17), [66](#480021_1_En_2_Chapter.xhtml_CR66)] (from Latin *inductio*—derivation).

Mathematical Induction Principle

*Let P*(*n*) *be a statement defined for all natural numbers n, and let the following conditions be fulfilled:*

1.  (1)

    *P*(1) *is true;*

2.  (2)

    ![ $$\forall k\geqslant 1\;$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq20.png) *the logical implication is true P*(*k*) ⇒* P*(*k *+ 1) .

    *Then P*(*n*) *is true for any natural n.*

The proposition *1* is usually referred to as the **basis step** , and the proposition *2*—**inductive step** .

In order to prove identities by the mathematical induction method, the following is done. Let the statement *P*(*k*) take the true value when the considered identity is true for some natural number *k*. Then, two statements are proved:

1.  (1)

    basis step, i.e. *P*(1);

2.  (2)

    inductive step, i.e. *P*(*k*) ⇒ *P*(*k* + 1) for an arbitrary ![ $$k\geqslant 1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq21.png).

According to the mathematical induction method, a conclusion is made about trueness of the considered identity for all natural values of *n*.

Note that in mathematical logic a statement of the form *P*(*n*) is called **predicate** .

Example 2.9

Using the mathematical induction method, we will prove the statement:

1 + 3 + 5 + ⋯ + (2*n* − 1) = *n* ² for all natural numbers *n*.

Proof

Let *P*(*n*) be the predicate “1 + 3 + 5 + ⋯ + (2*n* − 1) = *n* ²”.

Basis step

For *n* = 1 we obtain 1 = 1², i. e. *P*(1) is true.

Inductive step

Assume that for *n* = *k* the statement 1 + 3 + 5 + ⋯ + (2*k* − 1) = *k* ² is true. Prove the trueness of *P*(*k* + 1):![ $$\displaystyle \begin{aligned} \begin{array}{rcl} &amp;\displaystyle &amp;\displaystyle 1+3+5+\dots + (2k-1) + \left(2(k+1)-1\right) \\ &amp;\displaystyle &amp;\displaystyle \quad = k^2+(2(k+1)-1) = k^2+2k+1=(k+1)^2\. \end{array} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ33.png)

Thus, for any natural *k* the implication *P*(*k*) ⇒ *P*(*k* + 1) is true. Then, by the principle of mathematical induction the predicate *P*(*n*) has a true value for all natural *n*. ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq22.png)

Example 2.10

Relying on the mathematical induction method, prove that *n* ² + *n* is even for all natural *n*.

Proof

Denote *f*(*n*) = *n* ² + *n* and *P*(*n*)—the predicate “*f*(*n*) is divisible by 2”.

Basis step

For *n* = 1 we obtain *f*(1) = 1² + 1 = 2—even number, this is why *P*(1) is true.

Inductive step

Assume that *f*(*k*) is even for natural ![ $$k\geqslant 1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq23.png). Let us prove that it implies evenness of *f*(*k* + 1):![ $$\displaystyle \begin{aligned} \begin{array}{rcl} f(k+1)&amp;\displaystyle =&amp;\displaystyle (k+1)^2+(k+1)=k^2+2k+1+k+1\\ &amp;\displaystyle =&amp;\displaystyle (k^2+k)+2k+2=f(k)+2(k+1). \end{array} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ34.png)Since in the right side of the obtained relation stands the sum of two even numbers, then *f*(*k* + 1) is divisible by 2.

*Note*

The statement of the example becomes apparent if we represent the expression *k* ² + *k* in the form *k* ² + *k* = *k*(*k* + 1). Out of two consecutive natural numbers, one is necessarily even, and their product is divisible by two.![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq24.png)

Example 2.11

Calculate the hundredth power of the matrix ![ $$A=\begin {bmatrix}a &amp; c\\ 0 &amp; a \end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq25.png).

Let us find several lower powers of this matrix:![ $$\displaystyle \begin{aligned} A^1 = \begin{bmatrix} a &amp; c\\ 0 &amp; a \end{bmatrix}\!,\; A^2 = \begin{bmatrix} a &amp; c\\ 0 &amp; a \end{bmatrix} \begin{bmatrix} a &amp; c\\ 0 &amp; a \end{bmatrix}= \begin{bmatrix} a^2 &amp; 2ac\\ 0 &amp; a^2 \end{bmatrix}\!,\; A^3 = \begin{bmatrix} a^3 &amp; 3a^2c\\ 0 &amp; a^3 \end{bmatrix}\!,\;\dots \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ35.png)(2.33)An assumption arises that for all natural values of *n* the following equality is true: ![ $$\begin {bmatrix}a &amp; c\\ 0 &amp; a\end {bmatrix}^n =\begin {bmatrix}a^n &amp; na^{n-1}c\\ 0 &amp; a^n\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq26.png).

In order to verify this assumption, let us use the mathematical induction method.

Prove that for all natural *n* the equality is fulfilled:![ $$\displaystyle \begin{aligned} A^n = \begin{bmatrix} a^n &amp; na^{n-1}c\\ 0 &amp; a^n \end{bmatrix}.{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ36.png)(2.34)Proof

Denote the predicate “![ $$A^n=\begin {bmatrix}a^n &amp; n a^{n-1} c\\ 0 &amp; a^n\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq27.png)” through *P*(*n*).

Basis step

Consider the case *n* = 1\. The equality takes the form *A* ¹ = *A*, which is the true statement.

Inductive step

Assume that *P*(*k*) for some *k* = 1, 2, … takes the true value, i.e. ![ $$A^k=\begin {bmatrix}a^k &amp; ka^{k-1}c\\ 0 &amp; a^k\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq28.png). Prove that *P*(*k* + 1) is true.

Write the predicate *P*(*k* + 1) in the form:![ $$\displaystyle \begin{aligned} A^{k+1} = \begin{bmatrix} a^{k+1} &amp; (k+1) a^k c\\ 0 &amp; a^{k+1} \end{bmatrix}.{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ37.png)(2.35)Let us use the inductive supposition and rewrite the sum *A* ^(*k*+1) as *A* ^(*k*) *A*:![ $$\displaystyle \begin{aligned} A^{k+1} = \begin{bmatrix} a^k &amp; ka^{k-1}c\\ 0 &amp; a^k \end{bmatrix} \begin{bmatrix} a &amp; c\\ 0 &amp; a \end{bmatrix}= \begin{bmatrix} a^k\cdot a &amp; a^k c + ka^{k-1}c\cdot a\\ 0 &amp; a^k\cdot a \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equd.png)After algebraic transformations we obtain![ $$\displaystyle \begin{aligned} A^{k+1} = \begin{bmatrix} a^{k+1} &amp; (k+1)a^k c\\ 0 &amp; a^{k+1} \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Eque.png)This expression coincides with ([2.35](#480021_1_En_2_Chapter.xhtml_Equ37)). Then, for any *k* = 1, 2, … the implication *P*(*k*) ⇒ *P*(*k* + 1) is true, and the mathematical induction method has proved that ![ $$A^n =\begin {bmatrix}a^n &amp; n a^{n-1} c\\ 0 &amp; a^n \end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq29.png)for all natural *n*.

Substituting in ([2.34](#480021_1_En_2_Chapter.xhtml_Equ36)) the value *n* = 100, we finally obtain ![ $$A^{100}=\begin {bmatrix}a^{100} &amp; 100a^{99} c\\ 0 &amp; a^{100}\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq30.png). ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq31.png)

The operation of raising the matrix to power can be executed by a relatively small number of calculations, if the original matrix is presentable in the form![ $$\displaystyle \begin{aligned} B= U^{-1}D U,{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ38.png)(2.36)where *D* is a diagonal matrix, *U* is a nonsingular matrix: *UU* ^(−1) = *I*. We will carry of the calculation of *B* ^(*p*) = (*U* ^(−1) *DU*)^(*p*) relying on the associativity property of the multiplication operation (see page 8):![ $$\displaystyle \begin{aligned} B^p&amp;= (U^{-1}D U)^p = \underbrace{(U^{-1}D U)(U^{-1}D U)(U^{-1}D U)\dots(U^{-1}D U)(U^{-1}D U)}_{p\text{ times}}\notag\\ &amp;=U^{-1}D (UU^{-1})D (UU^{-1})D (U\dots U^{-1})D (UU^{-1})D U\notag\\ &amp;=U^{-1}DIDID\dots DIDU=U^{-1}\underbrace{(DD\dots D)}_{p\text{ times}}U=U^{-1}D^p U. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ39.png)(2.37)The rule of raising the matrix *B* to power is generalized in case of integer negative *p* = −abs(*p*):![ $$\displaystyle \begin{aligned} B^{-\mathrm{abs}(p)} &amp;= (U^{-1}B U)^{-\mathrm{abs}(p)} = ((U^{-1}B U)^{-1})^{\mathrm{abs}(p)} \notag\\ &amp;=(U^{-1}B^{-1}(U^{-1})^{-1})^{\mathrm{abs}(p)}=(U^{-1}B^{-1}U)^{\mathrm{abs}(p)}\notag\\ &amp;=U^{-1}B^{-\mathrm{abs}(p)}U = B^p. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ40.png)(2.38)

Therefore, the above reasoning proves the theorem of raising to an integer power of matrices *B* of a special form ([2.36](#480021_1_En_2_Chapter.xhtml_Equ38)).

Theorem 2.4 (Matrix Power Theorem)*For an arbitrary matrix B, presentable in the form B *=* U* ^(−1) *DU, and the integer number p the following equality is true:*![ $$\displaystyle \begin{aligned} B^p = U^{-1}D^p U.{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ41.png)(2.39)Example 2.12Prove that various integer powers of the matrix commute![ $$\displaystyle \begin{aligned} A^{p_1} A^{p_2} = A^{p_2} A^{p_1}{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ42.png)(2.40)Proof

Indeed, based on the properties of the operation of raising to power, we have ![ $$A^{p_1} A^{p_2} = A^{p_1+p_2}=A^{p_2+p_1}=A^{p_2}A^{p_1}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq32.png). ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq33.png)

## 2.6 Functions of Matrices

A matrix may act as an argument of some function. Let us begin with consideration of a polynomial of a matrix  . As is known, a polynomial of degree *p* in variable *x* is the sum *f*(*x*) of the form:![ $$\displaystyle \begin{aligned} f(x) = c_0 + c_1x + c_2x^2 + \dots + c_px^p, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ43.png)(2.41)where *c* [*i*] (*i* = 0, 1, …, *p*) are arbitrary numerical coefficients.By the **polynomial** *f*(*A*) of degree *p* of the matrix *A* we will understand the following expression:![ $$\displaystyle \begin{aligned} f(A) = c_0I + c_1A + c_2A^2 + \dots + c_pA^p. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ44.png)(2.42)As is easy to see, the value of the function *f*(*A*) is, in its turn, some matrix as well. Its elements are expressed by the formulas:![ $$\displaystyle \begin{aligned} (f(A))_{ij} = c_0\delta_{ij}+c_1(A)_{ij}+c_2(A^2)_{ij}+\dots+c_p(A^p)_{ij}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ45.png)(2.43)Using the theorem about the power of a matrix of the special form ([2.39](#480021_1_En_2_Chapter.xhtml_Equ41)), we will write the relation![ $$\displaystyle \begin{aligned} f(U^{-1}AU) = U^{-1}f(A)U, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ46.png)(2.44)which is true for an arbitrary orthogonal matrix *U*.**Fractionally rational function** of a matrix is the value![ $$\displaystyle \begin{aligned} \dfrac{f_1(A)}{f_2(A)}=f_1(A)(f_2(A))^{-1}=(f_2(A))^{-1}f_1(A){} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ47.png)(2.45)if ![ $$\det f_2(A)\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq34.png).Let us demonstrate the correctness of the introduced definition, i.e. that two products in ([2.45](#480021_1_En_2_Chapter.xhtml_Equ47)) are always equal to each other. Indeed, having multiplied both parts of the equality *f* [1](*A*)(*f* [2](*A*))^(−1) = (*f* [2](*A*))^(−1) *f* [1](*A*) by *f* [2](*A*) on the right and then by *f* [2](*A*) on the left, we obtain![ $$\displaystyle \begin{aligned} f_2(A)f_1(A)=f_1(A)f_2(A). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ48.png)(2.46)The polynomials *f* [1](*A*) and *f* [2](*A*) depend only on the matrix *A*, and, therefore, commute. Due to this, the fraction ![ $$\dfrac {f_1(A)}{f_2(A)}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq35.png) is defined correctly [[53](#480021_1_En_2_Chapter.xhtml_CR53)].

### 2.6.1 Exponent and Logarithm

The infinite sum of the matrices of size *m* × *n* of the form![ $$\displaystyle \begin{aligned} A + B + C + \dots + Z + \cdots \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ49.png)(2.47)is called a **series** . It is said that the series **converges**, if for all *i* = 1, 2, …, *m* and *j* = 1, 2, …, *n* converge the sequences of the respective components of these matrices [[53](#480021_1_En_2_Chapter.xhtml_CR53)]:![ $$\displaystyle \begin{aligned} a_{ij}+b_{ij}+\dots+t_{ij}+\cdots \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ50.png)(2.48)By definition, the **exponent** *e* ^(*A*) of the square matrix *A* is set equal to the sum![ $$\displaystyle \begin{aligned} e^A = I + A +\dfrac{1}{2!}A^2 +\dfrac{1}{3!}A^3+\dots+\dfrac{1}{p!}A^p+\cdots{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ51.png)(2.49)It is known that this series converges for any real square matrix [[37](#480021_1_En_2_Chapter.xhtml_CR37)]. The matrix *I* in the formula ([2.49](#480021_1_En_2_Chapter.xhtml_Equ51)) is taken of the same order as *A*.In a compact form, this sum can be presented as![ $$\displaystyle \begin{aligned} e^A = \sum_{p=0}^{\infty}\dfrac{A^p}{p!}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ52.png)(2.50)

Sometimes, especially when writing formulas with fractions, another notation for the matrix exponent is used, namely ![ $$\exp A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq36.png).

Example 2.13

Calculate ![ $$\exp \begin {bmatrix}1 &amp; \lambda \\ 0 &amp; 1\end {bmatrix},$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq37.png) where ![ $$\lambda \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq38.png).

Solution

As follows from the formula ([2.34](#480021_1_En_2_Chapter.xhtml_Equ36)) in Example [2.11](#480021_1_En_2_Chapter.xhtml_FPar24), for all natural *p* the equality is fulfilled ![ $$\begin {bmatrix}1 &amp; \lambda \\ 0 &amp; 1\end {bmatrix}^p =\begin {bmatrix}1 &amp; p\lambda \\ 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq39.png). Denote ![ $$A=\begin {bmatrix}1 &amp; \lambda \\0 &amp; 1\end {bmatrix}.$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq40.png)

Using the definition ([2.49](#480021_1_En_2_Chapter.xhtml_Equ51)), we obtain![ $$\displaystyle \begin{aligned} e^A &amp;= \sum_{p=0}^{\infty}\dfrac{A^p}{p!} = \begin{bmatrix} 1 &amp; 0\\ 0 &amp; 1 \end{bmatrix}+ \begin{bmatrix} 1 &amp; \lambda\\ 0 &amp; 1 \end{bmatrix}+ \dfrac{1}{2!} \begin{bmatrix} 1 &amp; 2\lambda\\ 0 &amp; 1 \end{bmatrix}+ \dfrac{1}{3!} \begin{bmatrix} 1 &amp; 3\lambda\\ 0 &amp; 1 \end{bmatrix}+\dots\notag\\ &amp;= \begin{bmatrix} \sum_{p=0}^{\infty}\dfrac{1}{p!} &amp; \lambda\sum_{p=0}^{\infty}\dfrac{p}{p!}\\ 0 &amp; \sum_{p=0}^{\infty}\dfrac{1}{p!} \end{bmatrix}= \begin{bmatrix} e &amp; \lambda\sum_{p=1}^{\infty}\dfrac{1}{(p-1)!}\\ 0 &amp; e \end{bmatrix} =\begin{bmatrix} e &amp; \lambda e\\ 0 &amp; e \end{bmatrix}= e\begin{bmatrix} 1 &amp; \lambda\\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ53.png)(2.51)During calculation of the elements of the matrix *e* ^(*A*) we used the definition of the number *e* = 2.71818… (also known as, **bases of the natural logarithms**), known from the course the mathematical analysis [[76](#480021_1_En_2_Chapter.xhtml_CR76)]:![ $$\displaystyle \begin{aligned} e = \sum_{p=0}^{\infty}\dfrac{1}{p!} = 1+\dfrac{1}{1!}+\dfrac{1}{2!}+\dots+\dfrac{1}{p!}+\cdots \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ54.png)(2.52)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq41.png)Note

The notion of the matrix exponent is widely used in the theory of systems of differential equations [[3](#480021_1_En_2_Chapter.xhtml_CR3)].

**Logarithm** of the square matrix *A* is the sum![ $$\displaystyle \begin{aligned} \ln A = (A-I)-\dfrac{1}{2}(A-I)^2 +\dfrac{1}{3}(A-I)^3-\dots+ (-1)^{p-1}\dfrac{1}{p}(A-I)^p+\cdots,{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ55.png)(2.53)if this series converges. As in the case with the matrix exponent, the identity matrix *I* in the formula ([2.53](#480021_1_En_2_Chapter.xhtml_Equ55)) must have the same order as *A*. In a compact form, the sum ([2.53](#480021_1_En_2_Chapter.xhtml_Equ55)) can be presented as follows:![ $$\displaystyle \begin{aligned} \ln A = \sum_{p=1}^{\infty} \dfrac{(-1)^p}{p}(A-I)^{p}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equf.png)Example 2.14

Calculate ![ $$\ln \begin {bmatrix}1 &amp; \lambda \\ 0 &amp; 1\end {bmatrix},$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq42.png) where ![ $$\lambda \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq43.png).

Solution

We will need the natural powers of the difference of the matrices ![ $$(A-I)=\begin {bmatrix}0 &amp; \lambda \\ 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq44.png).

Since ![ $$(A-I)^2=\begin {bmatrix}0 &amp; \lambda \\ 0 &amp; 0\end {bmatrix}\begin {bmatrix}0 &amp; \lambda \\ 0 &amp; 0\end {bmatrix}=\begin {bmatrix}0 &amp; 0\\ 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq45.png), then all the summands of the series in ([2.53](#480021_1_En_2_Chapter.xhtml_Equ55)), except the first one, are in this case equal to the zero matrix. Therefore, the value ![ $$\ln A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq46.png) is fully defined by the first summand of the series ![ $$\ln A=\begin {bmatrix}0 &amp; \lambda \\ 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq47.png). ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq48.png)

Theorem 2.5*For the determinant of an arbitrary matrix A, the formula*![ $$\displaystyle \begin{aligned} \det A = \exp(\mathit{\text{tr }}\ln A){} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ56.png)(2.54)

*is valid.*

Note

Many examples of using various functions of matrices for solving practical problems are considered in [[34](#480021_1_En_2_Chapter.xhtml_CR34)].

## 2.7 Matrix Rank

**Minor** of the *k*-th order ![ $$M_{j_1, j_2, \dots , j_k}^{i_1, i_2, \dots , i_k}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq49.png) of the matrix *A* of size *m* × *n* is the determinant of the matrix obtained from the elements, standing at the intersection of the selected rows with numbers *i* [1], *i* [2], …, *i* [*k*] and columns with numbers *j* [1], *j* [2], …, *j* [*k*] on condition that ![ $$1\leqslant i_1&lt;i_2&lt;\dots &lt;i_k\leqslant m$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq50.png) and ![ $$1\leqslant j_1&lt;j_2&lt;\dots &lt;j_k\leqslant m$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq51.png).

Example 2.15Given the square matrix![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} a_{11} &amp; a_{12} &amp; a_{13}\\ a_{21} &amp; a_{22} &amp; a_{23}\\ a_{31} &amp; a_{32} &amp; a_{33}\\ \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ57.png)(2.55)for which the number of rows *m* and the number of columns *n* are equal to *m* = *n* = 3.Then the second order minors of the matrix *A* have the form![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} a_{11} &amp; a_{12}\\ a_{21} &amp; a_{22} \end{vmatrix},\qquad M_{1,3}^{1,2}= \begin{vmatrix} a_{11} &amp; a_{13}\\ a_{21} &amp; a_{23} \end{vmatrix}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ58.png)(2.56)![ $$\displaystyle \begin{aligned} M_{1,2}^{1,3}= \begin{vmatrix} a_{11} &amp; a_{12}\\ a_{31} &amp; a_{32} \end{vmatrix},\qquad M_{1,3}^{1,3}= \begin{vmatrix} a_{11} &amp; a_{13}\\ a_{31} &amp; a_{33} \end{vmatrix} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ59.png)(2.57)and so on until the minor![ $$\displaystyle \begin{aligned} M_{2,3}^{2,3}= \begin{vmatrix} a_{22} &amp; a_{23}\\ a_{32} &amp; a_{33} \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ60.png)(2.58)

All in all, for the matrix of size 3 × 3 nine second order minors can be formed (the number of arbitrary order matrix minors see in solution of Problem [**2.18**](#480021_1_En_2_Chapter.xhtml_Par249) ). ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq52.png)

The number *r* is called the **rank** of the matrix *A*, if there exists a minor of order *r*, other than zero, and all minors of greater order are equal to zero.

Any minor of maximal order *r*, other than zero, is referred to as **basic minor** .

For the rank of the matrix *A* the designation rk *A* is used.

In the following presentation, we need the concept of linear dependence of the matrix rows. Let us give *k* rows of the form![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ61_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ61_HTML.png)(2.59)each of which contains *n* real numbers.We multiply every element of the first row by real number *α* [1], every element of the second row multiply by *α* [1], etc. Then we add corresponding elements of rows. As a result, a new row *W* forms![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ62_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ62_HTML.png)(2.60)

The row *W* is called a **linear combination** of rows *U* (*i* = 1, 2, …, *k*). The numbers *α* [*i*], where *i* = 1, 2, …, *k*, are said to be the **coefficients of a linear combination** of rows.

If there is a collection of real numbers *α* [1], *α* [2], …, *α* [*k*], among which at least one is not equal to zero, such that *W* is the zero row, then *U* [1], *U* [2], …, *U* [*k*] are called **linearly dependent** . Otherwise, these rows are said to be **linearly independent** .

Similarly, the definition of linear dependence/independence of matrix columns is introduced  .

Example 2.16The rows ![ $$U_1=[1\; 0\; {-\!3}]$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq53.png), ![ $$U_2=[3\; {-\!2}\; 1]$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq54.png), ![ $$U_3=[5\; {-\!2}\; {-\!5}]$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq55.png) are linearly dependent, since there is a linear combination of them equal to the zero row:![ $$\displaystyle \begin{aligned} 2U_1 + U_2 - U_3 = [0\; 0\; 0]. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ63.png)(2.61)![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq56.png)Theorem 2.6 (Basic Minor Theorem)

*The number of linearly independent rows and columns of a matrix is the same and equals to the order of the basic minor. And the rows (columns), included into the basic minor, are linearly independent, and the rest are linearly expressed through them.*

Note

A zero matrix has no linearly independent rows. This is why the rank of the matrix formed by zero elements will be considered as equal to zero by definition [[36](#480021_1_En_2_Chapter.xhtml_CR36), [47](#480021_1_En_2_Chapter.xhtml_CR47)].

The elementary transformations do not change the rank of a matrix.

Recall that the **elementary transformations** of a matrix are (see Sect. [2.3](#480021_1_En_2_Chapter.xhtml_Sec3)):

1.  (a)

    exchange of two rows (columns);

2.  (b)

    multiplication of a row (column) by a non-zero number;

3.  (c)

    addition to one of the matrix row of another one, multiplied by any non-zero number (the same for the columns).

When calculating the rank of the matrix, deletion of a zero row (column) or one of the two proportional rows (columns) is used, it does not change the rank of the matrix.

The matrix is referred to as **echelon matrix** , if each its row begins with a strictly greater number of zeroes, than the previous row.

One of the basic methods of finding the rank of the matrix is the method of elementary transformations.

**Elementary transformations method** allows bringing the matrices to the echelon form with the help of the following algorithm:

1.  (1)

    Select the row at the beginning of which stands a non-zero element. This row is written first and is called the **pivot row** .

2.  (2)To all the remaining rows the pivot row is added, multiplied by![ $$\displaystyle \begin{aligned}-\dfrac{a_{i1}}{a_{11}} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ64.png)(2.62)

    (here *i* is the number of the row to which the pivot row is added). As a result, in all rows except the pivot one the first elements will be equal to zero.

3.  (3)

    Out of the remaining rows the one is selected whose second element is not equal to zero. It is written second and is considered to be the pivot one.

4.  (4)To the remaining rows the pivot row is added, multiplied by![ $$\displaystyle \begin{aligned}- \dfrac{a_{i2}}{a_{22}}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ65.png)(2.63)

    As a result in the second column the zero elements have formed, except the first and the second rows.

This process continues until obtaining the echelon matrix. The number of non-zero rows in this matrix will be its rank.

Example 2.17Find the rank of the matrix using the method of elementary transformations:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 3 &amp; 5 &amp; 7\\ 1 &amp; 2 &amp; 3\\ 1 &amp; 3 &amp; 5 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ66.png)(2.64)

The third order minor is the determinant of the matrix: ![ $$M_{1,2,3}^{1,2,3}=\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq57.png).

Calculate the determinant of the matrix *A* by the first column expansion method:![ $$\displaystyle \begin{aligned} \det\,A &amp;= 3\cdot(-1)^{1+1} \begin{vmatrix} 2 &amp; 3\\ 3 &amp; 5 \end{vmatrix}+ 1\cdot(-1)^{2+1} \begin{vmatrix} 5 &amp; 7\\ 3 &amp; 5 \end{vmatrix}+ 1\cdot(-1)^{3+1} \begin{vmatrix} 5 &amp; 7\\ 2 &amp; 3 \end{vmatrix}\notag\\ &amp;=3\cdot (10-9)-1\cdot (25-21)+1\cdot (15-14)=3-4+1=0\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equg.png)Consider the second order minor![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 3 &amp; 5\\ 1 &amp; 2 \end{vmatrix}=1\ne 0\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ67.png)(2.65)

Since it is not equal to zero, then rk *A* = 2\. ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq58.png)

It is often difficult to calculate the matrix rank based on its definition because one has to search through a great number of minors. As a rule, in order to simplify the calculation of the matrix rank, it is reduced to a simpler form using the elementary transformations (see Sect. [2.3](#480021_1_En_2_Chapter.xhtml_Sec3)).

So, the rank of the matrix presented in the echelon form is equal to the number of the non-zero rows.

In what follows, we will use the following designations for the equivalent transformations:

*   *A* → *B*—the matrix *B* is obtained as a result of the elementary transformation of the matrix *A*;

*   (*i*) + *a*(*j*)—addition to the *i*-th row of the matrix of the row with number *j*, multiplied by the constant *a*;

*   (*i*) − *a*(*j*)—subtraction from the *i*-th row of the matrix of the row with number *j*, multiplied by the constant *a*;

*   (*i*) ↔︎ (*j*)—exchange of two rows.

Similar designations will also be used for operations with columns, and the column with number *j* will be denoted by [*j*].

Example 2.18Find the rank of the matrix![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3 &amp; -1 &amp; 3 &amp; 2 &amp; 5\\ 5 &amp; -3 &amp; 2 &amp; 3 &amp; 4\\ 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 7 &amp; -5 &amp; 1 &amp; 4 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ68.png)(2.66)SolutionSwap the first and the third rows:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 5 &amp; -3 &amp; 2 &amp; 3 &amp; 4\\ 3 &amp; -1 &amp; 3 &amp; 2 &amp; 5\\ 7 &amp; -5 &amp; 1 &amp; 4 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ69.png)(2.67)To the second row, add the elements of the first row, multiplied by (−5), to the third—by (−3) and to the fourth—by (−7). As a result we obtain![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 0 &amp; 12 &amp; 27 &amp; 3 &amp; 39\\ 0 &amp; 8 &amp; 18 &amp; 2 &amp; 26\\ 0 &amp; 16 &amp; 36 &amp; 4 &amp; 50 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ70.png)(2.68)Divide the second row by 3, and the third and fourth rows by 2:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 0 &amp; 4 &amp; 9 &amp; 1 &amp; 13\\ 0 &amp; 4 &amp; 9 &amp; 1 &amp; 13\\ 0 &amp; 8 &amp; 18 &amp; 2 &amp; 25 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ71.png)(2.69)Then subtract from the third row the second one, and from the fourth row the doubled second one:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 0 &amp; 4 &amp; 9 &amp; 1 &amp; 13\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; -1 \end{bmatrix}\to^{(3)\leftrightarrow (4)} \begin{bmatrix} 1 &amp; -3 &amp; -5 &amp; 0 &amp; -7\\ 0 &amp; 4 &amp; 9 &amp; 1 &amp; 13\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; -1\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ72.png)(2.70)

We have obtained the echelon form of the matrix. The number of non-zero rows is three and therefore the rank of this matrix is three. ![ $$\square $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq59.png)

There is one more method to calculate the matrix rank. It is referred to as the **bordering minor method** and consists in the following. For computing the variable rk *A*, consecutively compute the minors, passing from the lower order minors to the higher order minors. If the *r*-th order minor is already found![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ73_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ73_HTML.png)(2.71)that is other than zero, then it is enough just to compute the minors of the (*r* + 1)-th order, bordering the minor *M*:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ74_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ74_HTML.png)(2.72)If they all appeared to be equal to zero, we obtain rk *A* = *r*.

The bordering minor method is especially convenient for the problems where functional matrices are present, or the matrices whose elements depend on the parameters (see, for example, Problem [**2.60**](#480021_1_En_2_Chapter.xhtml_Par325) ).

Review Questions

1.  1.

    What is a determinant of the second order? of the third order?

2.  2.

    Formulate the rule of triangle for computing a determinant of the third order.

3.  3.

    Define the concept of inversion.

4.  4.

    Write a formula for the determinant of the *n*-th order.

5.  5.

    How are the additional minor *M* [*ij*] of the element *a* [*ij*] and its cofactor *A* [*ij*] interconnected?

6.  6.

    Formulate Laplace theorem.

7.  7.

    Enumerate the general properties of determinants.

8.  8.

    What matrix transformations are elementary?

9.  9.

    What is an inverse matrix?

10.  10.

    What matrix is called degenerate?

11.  11.

    What is the method of mathematical induction used for?

12.  12.

    How are the functions of matrices computed?

13.  13.

    Define exponential and logarithm of a matrix.

14.  14.

    Which rows are linear dependent?

15.  15.

    Formulate the theorem of a basic minor.

16.  16.

    What is the elementary transformations method based on?

17.  17.

    Enumerate the methods of finding the matrix rank.

Problems

1.  2.1.

    Expand the definition ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5)) for the case *n* = 3.

2.  2.2.

    Find the number of inversions in the permutation (5, 1, 4, 3, 6, 8, 7, 2).

3.  2.3.

    How many inversions are there in the permutation (*n*, *n* − 1, …, 2, 1)?

4.  2.4.Find the number of inversions  in each permutation  of a collection of 2*n* numbers:

    1.  (1)

        (1, 3, 5, 7, …, 2*n* − 1, 2, 4, 6, …, 2*n*);

    2.  (2)

        (2, 4, 6, …, 2*n*, 1, 3, 5, 7, …, 2*n* − 1).

5.  2.5.

    With what sign does the summand *a* [*n*1] *a* [*n*−1,2]…*a* [2,*n*−1] *a* [1*n*] appear in the expression for the determinant ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5))?

6.  2.6.Compute the third order determinants:![ $$\displaystyle \begin{aligned} (1) \begin{vmatrix} 3 &amp; -2 &amp; 1\\ -2 &amp; 1 &amp; 3\\ 2 &amp; 0 &amp; -2 \end{vmatrix};\;\; (2) \begin{vmatrix} 1 &amp; 2 &amp; 0\\ 0 &amp; 1 &amp; 3\\ 5 &amp; 0 &amp; -1 \end{vmatrix};\;\; (3) \begin{vmatrix} 2 &amp; 0 &amp; 5\\ 1 &amp; 3 &amp; 16\\ 0 &amp; -1 &amp; 10 \end{vmatrix};\;\; \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equh.png)![ $$\displaystyle \begin{aligned} (4) \begin{vmatrix} 2 &amp; -1 &amp; 3\\ -2 &amp; 3 &amp; 2\\ 0 &amp; 2 &amp; 5 \end{vmatrix};\;\; (5) \begin{vmatrix} 2 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 3\\ 0 &amp; 5 &amp; -1 \end{vmatrix};\;\; (6) \begin{vmatrix} 2 &amp; 0 &amp; 0\\ 3 &amp; 3 &amp; 0\\ 4 &amp; 4 &amp; 4 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equi.png)
7.  2.7.Compute the determinants of the fourth order:![ $$\displaystyle \begin{aligned} \mbox{(a)} \begin{vmatrix} -3 &amp; 0 &amp; 0 &amp; 0\\ 2 &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 3 &amp; -1 &amp; 0\\ -1 &amp; 5 &amp; 3 &amp; 5 \end{vmatrix};\;\; \mbox{(b)} \begin{vmatrix} 2 &amp; -1 &amp; 3 &amp; 4\\ 0 &amp; -1 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 0 &amp; 2 \end{vmatrix};\;\; \mbox{(c)} \begin{vmatrix} 2 &amp; -1 &amp; 1 &amp; 0\\ 0 &amp; 1 &amp; 2 &amp; -1\\ 3 &amp; -1 &amp; 2 &amp; 3\\ 3 &amp; 1 &amp; 6 &amp; 1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equj.png)
8.  2.8.Solve the following equation relative to the variable *x*:![ $$\displaystyle \begin{aligned} \begin{vmatrix} x &amp; 1 &amp; 1 &amp; 1\\ 1 &amp; x &amp; 1 &amp; 1\\ 1 &amp; 1 &amp; x &amp; 1\\ 1 &amp; 1 &amp; 1 &amp; x \end{vmatrix}=0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equk.png)
9.  2.9.Compute the determinant![../images/480021_1_En_2_Chapter/480021_1_En_2_Equl_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equl_HTML.png)

    where *p* is a natural number.

10.  ∗2.10.

    Compute the determinant of the matrix *Q* of size *n* × *n*, whose elements are equal to

    1.  (a)

        *q* [*ij*] = *δ* [*i*,*j*+1] + *δ* [*i*+1,*j*],

    2.  (b)

        *q* [*ij*] = *δ* [*i*,*j*+1] − *δ* [*i*+1,*j*]

    for all ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq60.png). Here ![ $$\delta _{k_1,k_2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq61.png) is the Kronecker symbol (see page 4).

11.  2.11.**Fibonacci** ^([^(10)](#fn10)) **sequence**![ $$\displaystyle \begin{aligned} F_n=1,1,2,3,5,8,13,21,34,55,\dots\quad \text{for } n=1,2,\dots \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equm.png)

    is determined by the recurrence relation: *F* [*n*+2] = *F* [*n*] + *F* [*n*+1] with the initial conditions *F* [1] = *F* [2] = 1 [[28](#480021_1_En_2_Chapter.xhtml_CR28), [70](#480021_1_En_2_Chapter.xhtml_CR70)].

    Prove that the (*n* + 1)-the term of the Fibonacci sequence is equal to the determinant of the *n*-th order![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ75_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ75_HTML.png)(2.73)
12.  ∗2.12.The **Vandermonde** ^([^(11)](#fn11)) **determinant** is the determinant of size *n* × *n*, composed of the real numbers *a* [1], *a* [2], …, *a* [*n*]:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ76_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ76_HTML.png)(2.74)

    1.  (1)

        Verify that for *n* = 2 this determinant is equal to *V* [2] = *a* [2] − *a* [1].

    2.  (2)

        By the mathematical induction method, prove that the Vandermonde determinant *V* [*n*] is equal to the product of all the possible differences *a* [*j*] − *a* [*i*] for ![ $$1\leqslant i&lt;j \leqslant n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq62.png):

    ![ $$\displaystyle \begin{aligned} V_n = \prod_{i&lt;j} (a_j-a_i).{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ77.png)(2.75)
13.  2.13.

    Let *A* be a matrix of size *n* × *n*, *m* is an arbitrary natural number. Is it true that the equality ![ $$\det (mA)=m^n\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq63.png) is fulfilled?

14.  2.14.

    At the examination in linear algebra, the student says that the determinant of the sum of two matrices is always equal to the sum of the determinants of these matrices: ![ $$\det (A+B)=\det A+\det B$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq64.png). Is the student right?

15.  2.15.Is the determinant![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 1 &amp; 1 &amp; 1 &amp; 10000 \\ 10000 &amp; 1 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 1 &amp; 10000 &amp; 1 \\ 1 &amp; 10000 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 10000 &amp; 1 &amp; 1 \end{vmatrix} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ78.png)(2.76)

    a positive number, a negative number or zero?

16.  2.16.Is the determinant![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 10000 &amp; 3 &amp; 4 &amp; 5 \\ 5 &amp; 1 &amp; 2 &amp; 3 &amp; 10000 \\ 4 &amp; 5 &amp; 1 &amp; 10000 &amp; 3 \\ 3 &amp; 4 &amp; 10000 &amp; 1 &amp; 2 \\ 10000 &amp; 3 &amp; 4 &amp; 5 &amp; 1 \end{vmatrix} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ79.png)(2.77)

    a positive number, a negative number or zero?

17.  2.17.

    Using Python  , compute the determinants in Problems [**2.15**](#480021_1_En_2_Chapter.xhtml_Par244) and [**2.16**](#480021_1_En_2_Chapter.xhtml_Par246) and verify the correctness of the solutions of these problems.

18.  2.18.

    Find the number of minors of the *k*-th order in a matrix consisting of *m* rows and *n* columns.

19.  2.19.

    How many minors of the *k*-th order in a matrix of size *n* × *n* do not contain diagonal elements of the original matrix?

20.  ∗2.20.

    What greatest value can take the determinant of a matrix of size 3 × 3, consisting of the elements + 1 and − 1?

21.  ∗2.21.

    What greatest value can take the determinant of a matrix of size 3 × 3, consisting of the elements 0 and 1?

22.  2.22.

    Will the determinant of the matrix change if its columns are permuted in the reverse order?

23.  2.23.

    **Computing the determinant of the matrix using Python**

    In the text file input.txt are successively written in rows the elements of the integer square matrix *A*. Using the recursion, compute the determinant ![ $$\det A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq65.png). Enter the result into the text file output.txt.

24.  2.24.

    Evaluate the number of multiplications executed by the recursive algorithm for computing the determinant of the matrix of size *n* × *n* (see previous Problem).

25.  ∗2.25.Prove that the exact number of multiplications executed by the recursive algorithm for computing the determinant of the matrix of size *n* × *n* (see Problems [**2.23**](#480021_1_En_2_Chapter.xhtml_Par254) and [**2.24**](#480021_1_En_2_Chapter.xhtml_Par256) ) is equal to![ $$\displaystyle \begin{aligned} T(n)=en\Gamma(n,1)-n!, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equn.png)

    where *e* is the base of natural logarithms, ![ $$\Gamma (n,x)=\int \limits _x^\infty \!e^{-t}t^{n-1}dt$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq66.png)—**incomplete gamma function**   (for the natural ![ $$n\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq67.png) the following equality is true ![ $$\;\Gamma (n,x)=(n-1)!\,e^{-x}\sum \limits _{k=0}^{n-1}\dfrac {x^k}{k!}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq68.png)).

26.  ∗2.26.

    Obtain the asymptotic estimate of the mean value of the number of inversions *A*(*N*) in the array consisting of *N* elements, for *N* →*∞*.

27.  ∗2.27.Prove the validity of the identity![ $$\displaystyle \begin{aligned} \det(I+\varepsilon B)=1+\varepsilon\,\mathrm{tr}\,B+O(\varepsilon^2) \text{ for } \varepsilon\to 0, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ80.png)(2.78)

    where *B* is some square matrix, *I* is an identity matrix of the same size.

28.  ∗2.28.Obtain the asymptotic estimate of the variable![ $$\displaystyle \begin{aligned} \det\bigg(\dfrac{I}{(I+\varepsilon B)^p}\bigg) \text{ for } \varepsilon\to 0, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ81.png)(2.79)

    if *B* is an arbitrary square matrix, *I* is the identity matrix of the same size, ![ $$p\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq69.png).

29.  ∗2.29.Assume that *M* = *G* + *εH*, where *ε* is a real number, *G* is an invertible matrix. Relying upon the equality ![ $$\det A=\exp (\mathrm {tr}\,\ln A)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq70.png) (see the Theorem [2.5](#480021_1_En_2_Chapter.xhtml_FPar29) on page 59), prove that![ $$\displaystyle \begin{aligned} &amp;\det M \\ &amp;\quad =\det G\big(1+\varepsilon \mathrm{tr}\,(G^{-1}H)+\dfrac{1}{2}\varepsilon^2 (\mathrm{tr}^2\,(G^{-1}H)-\mathrm{tr}\,(G^{-1}H)^2)+O(\varepsilon^3)\big){} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ82.png)(2.80)

    for *ε* → 0.

30.  2.30.

    Assume that the real parameters *a*, *b*, *c* and *d* are selected, such that the inequality *ad* − *bc* ≠ 0 is valid. Compute the matrix inverse of ![ $$A=\begin {bmatrix}a &amp; b\\ c &amp; d\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq71.png).

31.  2.31.Find the inverse matrices of the following matrices:![ $$\displaystyle \begin{aligned} (1) \; \; \begin{bmatrix} 1 &amp; 2\\ 3 &amp; 4 \end{bmatrix}; \;\; (2) \; \; \begin{bmatrix} 3 &amp; 4\\ 5 &amp; 7 \end{bmatrix}; \;\; \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equo.png)![ $$\displaystyle \begin{aligned} (3) \;\; \begin{bmatrix} 3 &amp; -4 &amp; 5\\ 2 &amp; -3 &amp; 1\\ 3 &amp; -5 &amp; -1 \end{bmatrix}; \;\; (4) \;\; \begin{bmatrix} 2 &amp; 7 &amp; 3\\ 3 &amp; 9 &amp; 4\\ 1 &amp; 5 &amp; 3 \end{bmatrix}; \;\; (5) \;\; \begin{bmatrix} 1 &amp; 2 &amp; 2\\ 2 &amp; 1 &amp; -2\\ 2 &amp; -2 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equp.png)
32.  2.32.Find the inverse matrices of the following matrices:![ $$\displaystyle \begin{aligned} (1) \; \; \begin{bmatrix} 1 &amp; 1\\ 0 &amp; 2 \end{bmatrix}; \;\; (2) \; \; \begin{bmatrix} 1 &amp; 1 &amp; 1\\ 0 &amp; 2 &amp; 2\\ 0 &amp; 0 &amp; 3 \end{bmatrix}; \;\; (3) \; \; \begin{bmatrix} 1 &amp; 1 &amp; 1 &amp; 1\\ 0 &amp; 2 &amp; 2 &amp; 2\\ 0 &amp; 0 &amp; 3 &amp; 3\\ 0 &amp; 0 &amp; 0 &amp; 4\\ \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equq.png)
33.  2.33.

    Calculate the commutators [*A*, *A* ^(−1)] and [*A*, *A* ^(−1)], if *A* is an arbitrary nonsingular matrix.

34.  2.34.For what values of the real parameter *λ* the matrix does not have the inverse one?

    1.  (1)

        ![ $$\begin {bmatrix}-1 &amp; \lambda &amp; \lambda \\ \lambda &amp; \lambda &amp; 0 \\ 6 &amp; 4 &amp; \lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq72.png)

    2.  (2)

        ![ $$\begin {bmatrix}3 &amp; \lambda &amp; \lambda \\ \lambda &amp; \lambda &amp; -1 \\ -1 &amp; -1 &amp; \lambda \end {bmatrix}.$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq73.png)

35.  2.35.Compute the matrix inverse of *A*:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; \alpha &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; \beta &amp; 0 \\ 0 &amp; 0 &amp; 1 &amp; \gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equr.png)

    where ![ $$\alpha ,\beta ,\gamma \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq74.png). Does the matrix *A* ^(−1) exist for all possible values of the parameters?

36.  ∗2.36.Compute the matrix inverse of *G* [*n*] of size *n* × *n*, where ![ $$n\geqslant 2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq75.png):![../images/480021_1_En_2_Chapter/480021_1_En_2_Equ83_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equ83_HTML.png)(2.81)
37.  2.37.

    The elements of a **Hilbert** ^([^(12)](#fn12)) **matrix** *H* = (*h* [*ij*]) are set by the rule ![ $$h_{ij}=\dfrac {1}{i+j-1}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq76.png), where *i*, *j* = 1, 2, …, *n*.

    With the help of Python  , compute *H* ^(−1), *H* ⋅ *H* ^(−1) and *H* ^(−1) ⋅ *H* for *n* = 6, 7, 8.

38.  ∗2.38.Find the inverse of the following matrix:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equs_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equs_HTML.png)

    where *λ* is some real number.

39.  2.39.With the help of the mathematical induction method, prove the **matrix product inversion formula**![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{n-1}A_n)^{-1} = A_n^{-1}A_{n-1}^{-1}\dots A_2^{-1}A_1^{-1}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ84.png)(2.82)
40.  2.40.Solve the matrix equations:

    1.  (1)

        ![ $$\begin {bmatrix}2 &amp; 1 \\ 0 &amp; 2\end {bmatrix}\cdot X=\begin {bmatrix}-6 &amp; 4 \\ 2 &amp; 1\end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq77.png)

    2.  (2)

        ![ $$\begin {bmatrix}-1 &amp; 1 &amp; 1 \\ 0 &amp; 2 &amp; 2 \\ 0 &amp; 2 &amp; 3\end {bmatrix} \cdot X=\begin {bmatrix}-2 &amp; 1 &amp; 1 \\ -1 &amp; 0 &amp; 2\\ -1 &amp; -2 &amp; 0\end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq78.png)

    3.  (3)

        ![ $$X\cdot \begin {bmatrix}1 &amp; 10 &amp; -3 \\ -3 &amp; 6 &amp; 2 \\ 2 &amp; 6 &amp; -3\end {bmatrix}=\begin {bmatrix}0 &amp; -1 &amp; 2 \\ -1 &amp; -2 &amp; -2 \\ 0 &amp; 1 &amp; 10\end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq79.png)

    4.  (4)

        ![ $$\begin {bmatrix}2 &amp; 3 \\ -3 &amp; 2\end {bmatrix}\cdot X\cdot \begin {bmatrix}1 &amp; 7\\5 &amp; 4\end {bmatrix}=\begin {bmatrix}1 &amp; -1\\ 0 &amp; 1\end {bmatrix}.$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq80.png)

41.  2.41.Assuming that *a* is an arbitrary real number, raise the matrix of power:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; a &amp; 1 \end{bmatrix}^{256}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ85.png)(2.83)
42.  ∗2.42.Raise the matrix of power:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ g &amp; 1 &amp; 0 \\ h &amp; 0 &amp; 1 \end{bmatrix}^{512}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ86.png)(2.84)

    where constants ![ $$g,h\in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq81.png).

43.  2.43.Using the mathematical induction method, prove that the *n*-th power of the matrix ![ $$\mathcal {F}=\begin {bmatrix}0 &amp; 1\\ 1 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq82.png) has the form![ $$\displaystyle \begin{aligned} \mathcal{F}^n= \begin{bmatrix} F_{n-1} &amp; F_n \\ F_n &amp; F_{n+1} \end{bmatrix}{} \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equ87.png)(2.85)

    for all natural values *n* > 1, where *F* [*n*] are the Fibonacci numbers (see definition in Problem [**2.11**](#480021_1_En_2_Chapter.xhtml_Par232) on page 67).

44.  2.44.

    Compute the *n*-th power of the upper triangular matrix ![ $$A=\begin {bmatrix}1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1\end {bmatrix},$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq83.png) where *α*, *β*, ![ $$\gamma \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq84.png).

45.  2.45.Compute the *q*-th power of the functional matrix![ $$\displaystyle \begin{aligned}U(\varphi)= \begin{bmatrix} \cos\varphi &amp; \sin\varphi \\ -\sin\varphi &amp; \cos\varphi \end{bmatrix} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equt.png)

    for all integer values of ![ $$q\in \mathbb {Z}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq85.png).

46.  2.46.

    It is known about the matrices *A* and *B* that their commutator is the identity matrix: [*A*, *B*] = *I*. Compute [*A*, *B* ^(*q*)] for all integer values of the parameter ![ $$q\in \mathbb {Z}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq86.png).

47.  2.47.Compute the value of the function *f*(*x*) = *x* ² − 3*x* + 2, if as the argument is taken the matrix *A*, where

    1.  (1)

        ![ $$A=\begin {bmatrix}1 &amp; 0 \\ 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq87.png);

    2.  (2)

        ![ $$A=\begin {bmatrix}1 &amp; -2 \\ -3 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq88.png).

48.  2.48.Compute the value of the function *g*(*x*) = *x* ³ + *x* − 3, if as the argument is taken the matrix *A*, where

    1.  (1)

        ![ $$A=\begin {bmatrix}1 &amp; 0 &amp; 0\\ 1 &amp; 1 &amp; 0\\ 1 &amp; 1 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq89.png);

    2.  (2)

        ![ $$A=\begin {bmatrix}-2 &amp; 1 &amp; 0\\ 3 &amp; -1 &amp; 1\\ 2 &amp; 1 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq90.png).

49.  2.49.Compute the value of the fractionally rational function *g*(*A*), if ![ $$g(x)=\dfrac {x^3+x^2-3x-5}{x^3-5x-2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq91.png) and

    1.  (1)

        ![ $$A=\begin {bmatrix}2 &amp; 0 &amp; 0\\ 0 &amp; -4 &amp; 0\\ 0 &amp; 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq92.png);

    2.  (2)

        ![ $$A=\begin {bmatrix}1 &amp; 1 &amp; 0\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 1 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq93.png).

50.  2.50.Show that the equality![ $$\displaystyle \begin{aligned} \exp\! \begin{bmatrix} 0 &amp; -1 \\ 1 &amp; 0 \end{bmatrix} = \begin{bmatrix} \cos 1 &amp; -\sin 1 \\ \sin 1 &amp; \cos 1 \end{bmatrix} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equu.png)

    is valid.

51.  2.51.Find *e* ^(*A*) for

    1.  (1)

        ![ $$A=\begin {bmatrix}1 &amp; 0 &amp; 0\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq94.png);

    2.  (2)

        ![ $$A=\begin {bmatrix}0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq95.png).

52.  ∗2.52.Find *e* ^(*A*) for

    1.  (1)

        ![ $$A=\begin {bmatrix}1 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq96.png);

    2.  (2)

        ![ $$A=\begin {bmatrix}1 &amp; 0 &amp; 1\\ 1 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq97.png).

53.  2.53.

    For the matrices specified in the previous problem, compute ![ $$\ln A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq98.png).

54.  ∗2.54.Prove that for the commuting matrices the exponential of the sum is equal to the product of the exponentials of each of the summands:![ $$\displaystyle \begin{aligned} \exp(A+B)=\exp(A)\exp(B). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equv.png)
55.  2.55.

    Prove that ![ $$\exp (tA)=I+tA+O(t^2)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq99.png) for *t* → 0.

56.  2.56.

    Consider all possible matrices of size 3 × 3 that contain no zero column. Enumerate pairwise various echelon forms of such matrices.

57.  2.57.

    Which elementary operations with the elements of the echelon matrix preserve its echelon form?

58.  2.58.Find the ranks of the matrices:![ $$\displaystyle \begin{aligned} \mbox{(1) } A= \begin{bmatrix} 1 &amp; 2 &amp; -4 &amp; 3 &amp; -2\\ -1 &amp; 3 &amp; -6 &amp; -2 &amp; 4\\ 2 &amp; -1 &amp; 2 &amp; 5 &amp; 6 \end{bmatrix};\;\; \mbox{(2) } A= \begin{bmatrix} 2 &amp; -4 &amp; 3 &amp; 1 &amp; 0\\ 1 &amp; -2 &amp; 1 &amp; -4 &amp; 2\\ 0 &amp; 1 &amp; -1 &amp; 3 &amp; 1\\ 4 &amp; -7 &amp; 4 &amp; -4 &amp; 5 \end{bmatrix}; \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equw.png)![ $$\displaystyle \begin{aligned} \mbox{(3) } A= \begin{bmatrix} 1 &amp; 2 &amp; 1 &amp; 3\\ 4 &amp; -1 &amp; -5 &amp; -6\\ 1 &amp; -3 &amp; -4 &amp; -7\\ 2 &amp; 1 &amp; -1 &amp; 0 \end{bmatrix};\;\; \mbox{(4) } A= \begin{bmatrix} 0 &amp; 2 &amp; -4 \\ -1 &amp; -4 &amp; -5 \\ 3 &amp; 1 &amp; 7 \\ 0 &amp; 5 &amp; -10\\ 2 &amp; 3 &amp; 0 \end{bmatrix}; \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equx.png)![ $$\displaystyle \begin{aligned} \mbox{(5) } A= \begin{bmatrix} 3 &amp; 5 &amp; 7\\ 1 &amp; 2 &amp; 3\\ 1 &amp; 3 &amp; 5 \end{bmatrix};\;\; \mbox{(6) } A= \begin{bmatrix} 4 &amp; 3 &amp; 2 &amp; 2\\ 0 &amp; 2 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 3 &amp; 3 \end{bmatrix}; \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equy.png)![ $$\displaystyle \begin{aligned} \mbox{(7) } A= \begin{bmatrix} 1 &amp; -1 &amp; 2 &amp; 4 &amp; 3\\ -2 &amp; 1 &amp; 5 &amp; 2 &amp; 6\\ 2 &amp; -1 &amp; 4 &amp; 7 &amp; 2 \end{bmatrix};\;\; \mbox{(8) } A= \begin{bmatrix} 1 &amp; 3 &amp; 5 &amp; -1\\ 2 &amp; -1 &amp; -3 &amp; 4\\ 5 &amp; 1 &amp; -1 &amp; 7\\ 7 &amp; 7 &amp; 9 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equz.png)
59.  2.59.With the help of the bordering minor method, find the maximum value that the rank of the matrix Λ can take![ $$\displaystyle \begin{aligned} \Lambda = \begin{bmatrix} \beta - \gamma &amp; 0 &amp; \gamma &amp; -\beta \\ \gamma - \alpha &amp; -\gamma &amp; 0 &amp; \alpha \\ \alpha - \beta &amp; \beta &amp; -\alpha &amp; 0 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equaa.png)

    if *α*, *β* and *γ* are real constants.

60.  ∗2.60.Find the ranks of the following matrices for all possible values of the real parameter *λ*:

    1.  (a)

        ![ $$\begin {bmatrix}1 &amp; \lambda &amp; 0\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq100.png)

    2.  (b)

        ![ $$\begin {bmatrix}1-\lambda &amp; 0 &amp; 0\\ 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq101.png)

    3.  (c)

        ![ $$\begin {bmatrix}1 &amp; 2 &amp; -3\\ -1 &amp; 2-\lambda &amp; 10\\ -1 &amp; 0 &amp; 3-\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq102.png)

    4.  (d)

        ![ $$\begin {bmatrix}-\lambda &amp; 1 &amp; 1\\ 0 &amp; 1-\lambda &amp; 1\\ 0 &amp; 0 &amp; 2-\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq103.png)

    5.  (e)

        ![ $$\begin {bmatrix}1 &amp; -6 &amp; -5\\ -1 &amp; 2-\lambda &amp; 5\\-1 &amp; 6 &amp; 1-\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq104.png)

    6.  (f)

        ![ $$\begin {bmatrix}1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 2-\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 4-\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq105.png)

    7.  (g)

        ![ $$\begin {bmatrix}1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 2+\lambda \end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq106.png)

    8.  (h)

        ![ $$\begin {bmatrix}1+\lambda &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1\end {bmatrix};$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq107.png)

    9.  (i)

        ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq108_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq108_HTML.gif)

Answers and Solutions

1.  2.1

    *Solution.*

    For *n* = 3 we have 3! = 1 ⋅ 2 ⋅ 3 = 6 permutations:![ $$\displaystyle \begin{aligned} k_1=1,k_2=2,k_3=3;&amp;\quad k_1=1,k_2=3,k_3=2;\quad k_1=2,k_2=1,k_3=3;\\ k_1=2,k_2=3,k_3=1;&amp;\quad k_1=3,k_2=1,k_3=2;\quad k_1=3,k_2=2,k_3=1\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equab.png)Therefore, the sum in ![ $$\det A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq109.png) will consist of 6 terms, half of which is taken with a positive sign, and another half—with a negative sign:![ $$\displaystyle \begin{aligned} \det A &amp;= \sum _{\text{perm}} (-1)^{\sigma } a_{1k_1}a_{2k_2}a_{3k_3}\\ &amp;=(-1)^0a_{11}a_{22}a_{33}+(-1)^1a_{11}a_{23}a_{32}+(-1)^1a_{12}a_{21}a_{33}\\ &amp;\quad +(-1)^2a_{12}a_{23}a_{31}+(-1)^2a_{13}a_{21}a_{32}+(-1)^3a_{13}a_{22}a_{31}\\ &amp;=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}\\ &amp;\quad -a_{13}a_{22}a_{31}-a_{12}a_{21}a_{33}-a_{11}a_{23}a_{32}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equac.png)

    The obtained formula, of course, conforms with the definition ([2.3](#480021_1_En_2_Chapter.xhtml_Equ3)).

1.  2.2

    *Answer:* the number of inversions is equal to 10.

1.  2.3

    *Solution.*

    The first element of the permutation, equal to *n*, forms *n* − 1 inversions paired with each of the elements *n* − 1, *n* − 2, …, 1\. The second element of the permutation *n* − 1 forms with the remaining elements *n* − 2 inversions. As is easy to see, the permutation element, equal to *k*, where ![ $$1\leqslant k\leqslant n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq110.png), forms *k* − 1 inversions. Therefore, the total number of inversions in the permutation (*n*, *n* − 1, …, 2, 1) is equal to the sum ![ $$\sum \limits _{k=1}^n k = n(n-1)/2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq111.png).

1.  2.4*Answer:*

    1.  (1)

        ![ $$\dfrac {n(n-1)}{2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq112.png);

    2.  (2)

        ![ $$\dfrac {n(n+1)}{2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq113.png).

1.  2.5

    *Solution.*

    The summand *a* [*n*1] *a* [*n*−1,2]…*a* [2,*n*−1] *a* [1*n*] in the formula ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5)) is assigned the sign (−1)^(*σ*) = (−1)^(*n*(*n*−1)∕2), since the number of inversions in the permutation (*n*, *n* − 1, …, 2, 1) is equal to *σ* = *n*(*n* − 1)∕2 (see Problem [**2.3**](#480021_1_En_2_Chapter.xhtml_Par216) ).

    *Note.* With the help of the function “floor” ⌊*x*⌋—the greatest integer, which is less than or equal to the argument *x*, i.e. ![ $$ \lfloor x\rfloor =\max (n\in \mathbb {Z},\; n\leqslant x), $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq114.png) the answer can be written in a more compact form: (−1)^(*σ*) = (−1)^(⌊*n*∕2⌋).

1.  2.6*Solution.*

    1.  (1)Calculate the determinant, using the rule of triangle for calculation by the formula ([2.3](#480021_1_En_2_Chapter.xhtml_Equ3)).![ $$\displaystyle \begin{aligned} \begin{vmatrix} 3 &amp; -2 &amp; 1\\ -2 &amp; 1 &amp; 3\\ 2 &amp; 0 &amp; -2 \end{vmatrix}&amp;= 3\cdot 1\cdot (-2) + (-2)\cdot 3\cdot 2 + 1\cdot (-2)\cdot 0 \\ &amp;\quad -1\cdot 1\cdot 2 - (-2)\cdot (-2)\cdot (-2) - 3\cdot 3\cdot 0 = -12\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equad.png)
    2.  (2)Expand the determinant in the first row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 2 &amp; 0\\ 0 &amp; 1 &amp; 3\\ 5 &amp; 0 &amp; -1 \end{vmatrix}&amp;= 1 \begin{vmatrix} 1 &amp; 3\\ 0 &amp; -1 \end{vmatrix}-2 \begin{vmatrix} 0 &amp; 3\\ 5 &amp; -1 \end{vmatrix}+0 \begin{vmatrix} 0 &amp; 1 \\ 5 &amp; 0 \end{vmatrix}\\ &amp;= 1\cdot (1\cdot (-1) - 0\cdot 3) - 2 \cdot (0\cdot (-1) - 3\cdot 5) + 0\cdot (0\cdot 0 - 5\cdot 1) \\ &amp; = -1 + 30 = 29 . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equae.png)
    3.  (3)Expand the determinant in the first row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 0 &amp; 5\\ 1 &amp; 3 &amp; 16\\ 0 &amp; -1 &amp; 10 \end{vmatrix}&amp;= 2\cdot (3\cdot 10 - (-1)\cdot 16) - 0\cdot (1\cdot 10 - 0\cdot 16) \\ &amp; \quad + 5\cdot ((-1)\cdot 1 - 0\cdot 3) \\ &amp; = 92 - 5 = 87 ; \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equaf.png)
    4.  (4)Expand the determinant, for example, in the third row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; -1 &amp; 3\\ -2 &amp; 3 &amp; 2\\ 0 &amp; 2 &amp; 5 \end{vmatrix} &amp;= 0\cdot (3\cdot 3 - (-1)\cdot 2) - 2\cdot (2\cdot 2 - (-2)\cdot 3) \\ &amp;\quad +5\cdot (2\cdot 3 - (-2)\cdot (-1))= -20 + 20 = 0\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equag.png)
    5.  (5)Expand the determinant in the first row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 1 &amp; 0\\ 1 &amp; 0 &amp; 3\\ 0 &amp; 5 &amp; -1 \end{vmatrix}&amp;= 2\cdot (0\cdot (-1) - 5\cdot 3) - 1\cdot (1\cdot (-1) - 0\cdot 3) + 0\cdot (1\cdot 5 - 0\cdot 0)\\ &amp; = -30 + 1 = -29\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equah.png)
    6.  (6)The determinant of the lower triangular matrix is calculated as the product of its diagonal elements:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 0 &amp; 0\\ 3 &amp; 3 &amp; 0\\ 4 &amp; 4 &amp; 4 \end{vmatrix} = 2\cdot 3\cdot 4 = 24\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equai.png)

1.  2.7*Solution.*

    1.  (a)Expand the determinant in the first row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} -3 &amp; 0 &amp; 0 &amp; 0\\ 2 &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 3 &amp; -1 &amp; 0\\ -1 &amp; 5 &amp; 3 &amp; 5 \end{vmatrix}&amp;= -3 \cdot \begin{vmatrix} 2 &amp; 0 &amp; 0\\ 3 &amp; -1 &amp; 0\\ 5 &amp; 3 &amp; 5 \end{vmatrix}- 0 \cdot \begin{vmatrix} 2 &amp; 0 &amp; 0\\ 1 &amp; -1 &amp; 0\\ -1 &amp; 3 &amp; 5 \end{vmatrix}+ 0 \cdot \begin{vmatrix} 2 &amp; 2 &amp; 0\\ 1 &amp; 3 &amp; 0\\ -1 &amp; 5 &amp; 5 \end{vmatrix}\\ &amp;\quad -0 \cdot \begin{vmatrix} 2 &amp; 2 &amp; 0\\ 1 &amp; 3 &amp; -1\\ -1 &amp; 5 &amp; 3 \end{vmatrix} =-3\cdot (-10+0+0-0-0-0)\\ &amp;\quad -0+0-0=30\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equaj.png)

        Note that the original matrix is the lower triangular one, hence its determinant can be calculated by a simpler method as the product of diagonal elements: Δ = (−3) ⋅ 2 ⋅ (−1) ⋅ 5 = 30.

    2.  (b)Expand the determinant in the first column:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; -1 &amp; 3 &amp; 4\\ 0 &amp; -1 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 0 &amp; 2 \end{vmatrix}&amp;= 2 \cdot \begin{vmatrix} -1 &amp; 5 &amp; -3\\ 0 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 2 \end{vmatrix}- 0 \cdot \begin{vmatrix} -1 &amp; 3 &amp; 4\\ 0 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 2 \end{vmatrix}+ 0 \cdot \begin{vmatrix} -1 &amp; 3 &amp; 4\\ -1 &amp; 5 &amp; -3\\ 0 &amp; 0 &amp; 2 \end{vmatrix}\\ &amp;\quad -0 \cdot \begin{vmatrix} -1 &amp; 3 &amp; 4\\ -1 &amp; 5 &amp; -3\\ 0 &amp; 5 &amp; -3 \end{vmatrix} =2\cdot (-10+0+0-0-0-0)-0\\ &amp;\quad +0-0=-20\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equak.png)

        The result can be obtained faster if we note that the matrix is the upper triangular one. Then Δ = 2 ⋅ (−1) ⋅ 5 ⋅ 2 = −20.

    3.  (c)Expand the determinant in the first row:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; -1 &amp; 1 &amp; 0\\ 0 &amp; 1 &amp; 2 &amp; -1\\ 3 &amp; -1 &amp; 2 &amp; 3\\ 3 &amp; 1 &amp; 6 &amp; 1 \end{vmatrix}&amp;= 2 \cdot \begin{vmatrix} 1 &amp; 2 &amp; -1\\ -1 &amp; 2 &amp; 3\\ 1 &amp; 6 &amp; 1 \end{vmatrix}- (-1) \cdot \begin{vmatrix} 0 &amp; 2 &amp; -1\\ 3 &amp; 2 &amp; 3\\ 3 &amp; 6 &amp; 1 \end{vmatrix}+ 1 \cdot \begin{vmatrix} 0 &amp; 1 &amp; -1\\ 3 &amp; -1 &amp; 3\\ 3 &amp; 1 &amp; 1 \end{vmatrix}\\ &amp;\quad -0 \cdot \begin{vmatrix} 0 &amp; 1 &amp; 2\\ 3 &amp; -1 &amp; 2\\ 3 &amp; 1 &amp; 6 \end{vmatrix} =2\cdot (2+6+6+2-18+2)\\ &amp;\quad -(-1)\cdot (0+18-18+6-0-6)\\ &amp;\quad +1\cdot (0+9-3-3-0-3)-0=0\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equal.png)

1.  2.8

    *Solution.*

    Denote the determinant by Δ and expand it in the first row. We will expand the obtained third order determinants in the first row or in the row consisting of ones, if any:![ $$\displaystyle \begin{aligned} \Delta &amp;= x \begin{vmatrix} x &amp; 1 &amp; 1\\ 1 &amp; x &amp; 1\\ 1 &amp; 1 &amp; x\\ \end{vmatrix}- \begin{vmatrix} 1 &amp; 1 &amp; 1\\ 1 &amp; x &amp; 1\\ 1 &amp; 1 &amp; x\\ \end{vmatrix}+ \begin{vmatrix} 1 &amp; x &amp; 1\\ 1 &amp; 1 &amp; 1\\ 1 &amp; 1 &amp; x\\ \end{vmatrix}- \begin{vmatrix} 1 &amp; x &amp; 1\\ 1 &amp; 1 &amp; x\\ 1 &amp; 1 &amp; 1\\ \end{vmatrix}\\ &amp;=x\big (x(x^2-1)-(x-1)+(1-x)\big )-\big ((x^2-1)-(x-1)+(1-x)\big )\\ &amp;\quad +\big (-(x^2-1)+(x-1)-(1-x)\big )-\big ((x^2-1)-(x-1)+(1-x)\big )\\ &amp;=x(x^3-3x+2)-3(x^2-2x+1)=x(x-1)(x^2+x-2)-3(x-1)^2\\ &amp;=(x-1)(x^3+x^2-5x+3)=(x-1)^3(x+3). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equam.png)

    As a result, the roots of the equation Δ = 0 are equal to *x* = 1 and *x* = −3.

1.  2.9

    *Solution.*

    Apply to the determinant the following equivalent transformations: from each row, starting with the second one, subtract the first one. As a result we obtain the determinant of the upper triangular matrix:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 1 &amp; 1 &amp; \dots &amp; 1 &amp; 1\\ 0 &amp; 1 &amp; 0 &amp; \dots &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2 &amp; \dots &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; \dots &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; \dots &amp; p-1 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; \dots &amp; 0 &amp; p \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equan.png)

    Such a determinant is equal to the product of the diagonal elements of the matrix: 1 ⋅ 1 ⋅ 2…(*p* − 1) ⋅ *p* = *p*!.

1.  2.10*Solution.*

    1.  (a)Denote the determinant of the matrix *Q* by ![ $$\mathcal {Q}_n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq115.png) and write it in an explicit form:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equao_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equao_HTML.png)Let us use the expansion in its first row, following which expand the obtained the determinant of order (*n* − 1) × (*n* − 1) in the first column:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equap_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equap_HTML.png)Note that the problem reduced to computing the variable ![ $$\mathcal {Q}_{n-2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq116.png). For the smallest possible values of the order of the matrix *n* = 1 and *n* = 2 we have![ $$\displaystyle \begin{aligned} \mathcal{Q}_1 = \det [0] = 0,\quad \mathcal{Q}_2 = \det \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 0 \end{bmatrix}=-1\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equaq.png)Thus, the recurrence relation is obtained:![ $$\displaystyle \begin{aligned} \begin{cases} \mathcal{Q}_n = -\mathcal{Q}_{n-2},\\ \mathcal{Q}_1 = 0,\;\mathcal{Q}_2 = -1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equar.png)By the mathematical induction method we can show that its solution ![ $$\mathcal {Q}_n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq117.png) will have the form:![ $$\displaystyle \begin{aligned} \mathcal{Q}_n= \begin{cases} (-1)^{n/2}, &amp; \text{ if }n\text{ is even},\\ 0, &amp; \text{ if }n\text{ is odd}. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equas.png)
    2.  (b)Using Laplace’s method, similarly to item (a) we obtain the recurrence relation:![ $$\displaystyle \begin{aligned} \begin{cases} \mathcal{Q}_n = \mathcal{Q}_{n-2},\\ \mathcal{Q}_1 = 0,\;\mathcal{Q}_2 = 1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equat.png)Its solution, as is easy to show with the help of the mathematical induction method, has the form:![ $$\displaystyle \begin{aligned} \mathcal{Q}_n = \dfrac{1}{2}\big (1+(-1)^n\big ). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equau.png)

1.  2.11

    *Solution.*

    Denote by *P*(*n*) the predicate “*F* [*n*+1] = *D*(*n*)”, where *D*(*n*) is the determinant ([2.73](#480021_1_En_2_Chapter.xhtml_Equ75)). Let us use the mathematical induction method.

    Basis step

    For *n* = 1 and *n* = 2 we have![ $$\displaystyle \begin{aligned} F_2= \begin{vmatrix} 1 &amp; 1\\ -1 &amp; 1 \end{vmatrix}\text{---true,}\quad F_3= \begin{vmatrix} 1 &amp; 1 &amp; 0\\ -1 &amp; 1 &amp; 1\\ 0 &amp; -1 &amp; 1 \end{vmatrix}\text{---true.} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equav.png)

    Inductive step

    Assume the trueness of the statements *P*(*k*) for *k* = 1, 2, ….

    Prove that this entails the trueness of *P*(*k* + 1).

    Indeed, expanding the determinant *D*(*n* + 1) in the first row, we obtain![ $$\displaystyle \begin{aligned} D_{n+1}=D_{n}+D_{n-1}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equaw.png)

    According to the inductive supposition *D*(*n*) = *F* [*n*+1], *D*(*n* − 1) = *F* [*n*].

    Therefore, we have obtained the true equality *F* [*n*+2] = *F* [*n*+1] + *F* [*n*].

    Thus, the mathematical induction method has proved that *F* [*n*+1] = *D*(*n*) for all natural *n*.

1.  2.12*Solution.*

    1.  (1)According to the definition of ([2.74](#480021_1_En_2_Chapter.xhtml_Equ76)) for *n* = 2 we have![ $$\displaystyle \begin{aligned} V_n= \begin{vmatrix} 1 &amp; 1\\ a_1 &amp; a_2 \end{vmatrix}=a_2-a_1\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equax.png)
    2.  (2)

        Let us introduce for consideration the predicate “![ $$ V_n = \prod \limits _{\substack {i,j\in [1,n]\\i&lt;j}} (a_j-a_i) $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq118.png)” and denote it by *P*(*n*).

    Basis step

    The case of the least *n* = 2 is proved in item (1) of this problem.

    Inductive step

    Let for some natural ![ $$k\geqslant 2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq119.png) the equality be fulfilled ![ $$V_k = \prod \limits _{\substack {i,j\in [1,k]\\i&lt;j}} (a_j-a_i)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq120.png).

    Prove that ![ $$V_{k+1} = \prod \limits _{\substack {i,j\in [1,k+1]\\i&lt;j}} (a_j-a_i)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq121.png).

    Transform *V* [*k*+1] as follows: from the (*k* + 1)-th row subtract the *k*-th one, multiplied by *a* [1], then from the *k*-th one subtract the (*k* − 1)-th one, also multiplied by *a* [1] and so until the second row inclusive:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equay_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equay_HTML.png)The first column of the obtained determinant is formed by zeroes, except the element in the upper left corner, equal to one. Using this fact, it is easy to perform the expansion in the first column. After taking the common multipliers outside the sign of determinant, we have![../images/480021_1_En_2_Chapter/480021_1_En_2_Equaz_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equaz_HTML.png)

    As a result we have obtained the determinant *V* [*k*], which, according to the inductive supposition, is equal to the product of all the possible differences *a* [*j*] − *a* [*i*] for ![ $$1\leqslant i&lt;j \leqslant k$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq122.png).

    Therefore, the mathematical induction method has proved the formula of ([2.75](#480021_1_En_2_Chapter.xhtml_Equ77)).

    *Note.* The Vandermonde matrix, i.e. a matrix of the form![../images/480021_1_En_2_Chapter/480021_1_En_2_Equba_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equba_HTML.png)

    is widely met in the theory of approximation of functions by polynomials [[11](#480021_1_En_2_Chapter.xhtml_CR11), [58](#480021_1_En_2_Chapter.xhtml_CR58)].

1.  2.13

    *Solution.*

    In case of multiplication of any row by a real number, the determinant of this matrix is multiplied by this number. Therefore, as all the elements of the matrix *A* are multiplied by *m*, the determinant is multiplied by the value![ $$\displaystyle \begin{aligned} \underbrace{m\times m\times \dots \times m}_{n\text{ times}}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbb.png)

    Thus, for all ![ $$m\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq123.png) the equality ![ $$\det (mA)=m^n\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq124.png) is fulfilled.

1.  2.14

    *Solution.*

    The student is wrong. The determinant of the sum of two matrices is not always equal to the sum of the determinants of these matrices, which is confirmed by the following counterexample.

    Consider an identity matrix of size *n* × *n*. Then the inequality is valid:![ $$\displaystyle \begin{aligned} \det (I+I)\neq \det \,I+\det \,I, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbc.png)

    since ![ $$\det (I+I)=\det (2I)=2^n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq125.png) (see Problem [**2.13**](#480021_1_En_2_Chapter.xhtml_Par242) ). At the same time, ![ $$\det \,I+\det \,I=1+1=2\neq \det (I+I)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq126.png).

1.  2.15

    *Solution.*

    The expansion of the determinant by the formula ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5)) contains 5! = 120 summands. One of these summands of the form *a* [15] *a* [21] *a* [34] *a* [42] *a* [53] includes all the five multipliers of value 10000 and is equal to (−1)^(*σ*)10000⁵ = (−1)^(*σ*)10^(20). Here *σ* is the number of inversions in the permutation (5, 1, 4, 2, 3). As is easy to see, *σ* = 6.

    The remaining 5! − 1 = 119 summands include no more than three multipliers 10000 and, therefore, do not exceed 10000³ × 1 × 1 = 10^(12) in absolute magnitude. Hence it may be concluded that the considered determinant is no less than the difference 10^(20) − 119 ⋅ 10^(12) > 0.

    As a result, the determinant is positive.

1.  2.16

    *Solution.*

    Relying of the reasoning provided in the solution of Problem [**2.15**](#480021_1_En_2_Chapter.xhtml_Par244) , we obtain: the determinant in this case does not exceed the value![ $$\displaystyle \begin{aligned} (-10^{20}+119\cdot 4\cdot 5\cdot 10^{12}) &lt; 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbd.png)

    Therefore, this determinant is a negative number.

1.  2.17

    *Answer:*

    Computing of determinants with the help of Python provides the following results:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 1 &amp; 1 &amp; 1 &amp; 10^4 \\ 10^4 &amp; 1 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 1 &amp; 10^4 &amp; 1 \\ 1 &amp; 10^4 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; 1 &amp; 10^4 &amp; 1 &amp; 1 \end{vmatrix}= 99999990001999850004, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Eqube.png)![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 10^4 &amp; 3 &amp; 4 &amp; 5 \\ 5 &amp; 1 &amp; 2 &amp; 3 &amp; 10^4 \\ 4 &amp; 5 &amp; 1 &amp; 10^4 &amp; 3 \\ 3 &amp; 4 &amp; 10^4 &amp; 1 &amp; 2 \\ 10^4 &amp; 3 &amp; 4 &amp; 5 &amp; 1 \end{vmatrix}= -99999909053183731167\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbf.png)

    These results, of course, conform with the solution of Problems [**2.15**](#480021_1_En_2_Chapter.xhtml_Par244) and [**2.16**](#480021_1_En_2_Chapter.xhtml_Par246) .

1.  2.18

    *Solution.*

    Recall that in combinatorics the number of combinations of *n* various elements of *k* without iterations is denoted as *C*(*n*, *k*) [[1](#480021_1_En_2_Chapter.xhtml_CR1), [60](#480021_1_En_2_Chapter.xhtml_CR60)].

    In order to form the minor of the *k*-th order, one should select *k* rows and *k* columns from the matrix. The rows can be selected by *C*(*m*, *k*) methods, while the columns—by *C*(*n*, *k*) method. Applying the combinatory rule of product, we obtain, that all in all we can have *C*(*m*, *k*)*C*(*n*, *k*) minors of the *k*-th order.

1.  2.19

    *Answer:*

    The rows for formation of the minor may be selected using the number of combinations, by *C*(*n*, *k*) methods. Then the columns should be selected so that their numbers should not coincide with the numbers of the selected rows. This can be done in *C*(*n* − *k*, *k*) ways. In all, according to the combinatory rule of product, we obtain the answer: *C*(*n*, *k*)*C*(*n* − *k*, *k*) minors.

1.  2.20

    *Solution.*

    Consider the matrix *A* of size 3 × 3![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} a_{11} &amp; a_{12} &amp; a_{13} \\ a_{21} &amp; a_{22} &amp; a_{23} \\ a_{31} &amp; a_{32} &amp; a_{33} \end{bmatrix} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbg.png)and write its determinant in the form![ $$\displaystyle \begin{aligned} \det A&amp;= a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32}\notag \\ &amp;\quad -a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} \notag \\ &amp;=\alpha +\beta +\gamma \\ &amp;\quad +\delta +\varepsilon +\zeta , \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbh.png)

    where designations *α* = *a* [11] *a* [22] *a* [33], *β* = *a* [12] *a* [23] *a* [31], …, *ζ* = −*a* [13] *a* [22] *a* [31] are introduced. Each of the variables *α*, *β*, …, *ζ* takes the values from the set {−1, 1}.

    All the six summands of the determinant cannot have the same sign. Indeed, the product *αβγ* can be presented in the form of the product of nine elements of the matrix *A*:![ $$\displaystyle \begin{aligned} \alpha \beta \gamma = \prod _{i,j=1}^3 a_{ij}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbi.png)

    At the same time, there exists the equality ![ $$\delta \varepsilon \zeta = (-1)^3\prod _{i,j=1}^3 a_{ij} = -\alpha \beta \gamma $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq127.png).

    Therefore, among *α*, *β*, …, *ζ* there exist negative summands, and ![ $$\det A &lt; 6$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq128.png).

    If five terms of the determinant have one sign, and the sixth term has a different sign, then ![ $$\det A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq129.png) as an even number. Then, ![ $$\det A&lt;5$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq130.png).

    As is easy to find by direct calculation, the matrix![../images/480021_1_En_2_Chapter/480021_1_En_2_Equbj_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equbj_HTML.png)

    has ![ $$\det A = 4$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq131.png).

    Finally we obtain: the greatest value of the determinant of the matrix of size 3 × 3, consisting of the elements + 1 and − 1, is equal to 4.

1.  2.21

    *Answer:* 2.

1.  2.22

    *Answer:* the determinant will be multiplied by (−1)^(⌊*n*∕2⌋).

1.  2.23*Solution.*# The number of multiplicationscount = 0def get_determ(A):    global count    size = len(A)    if size == 1:        return A[0][0]    elif size == 2:        count += 2        return A[0][0] ∗ A[1][1] - A[0][1] ∗ A[1][0]    else:        det = 0        # Expansion over the first row        for col in range(size):            minor = [row[:col] + row[col + 1:] for row in (A[1:])]            det_sign = 1 if col % 2 == 0 else -1            det += det_sign ∗ A[0][col] ∗ get_determ(minor)            count += 1        return detmas = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]print("det =", get_determ(mas))print("count =", count)

1.  2.24

    *Solution.*

    For the matrix of size *n* × *n*, *n* recursive calls are performed and *n* multiplications are executed of the form *a* [*ij*] × *A* [*ij*], *j* = 1, …, *n*. The exit from the recursion will be at *n* = 1; no multiplications are executed in this case. Due to this, the total number of multiplications satisfies the recurrence relation:![ $$\displaystyle \begin{aligned} \begin{cases} T(n)=nT(n-1)+n,\quad n&gt;1,\\ T(1)=0\. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbk.png)Solve the obtained relation by the method of substitution, i.e. successively expressing *T*(*n* − 1) by *T*(*n* − 2), then *T*(*n* − 2) by *T*(*n* − 3), and so on:![ $$\displaystyle \begin{aligned} T(n)&amp;=nT(n-1)+n\\ &amp;=n[(n-1)T(n-2)+n-1]+n\\ &amp;=n(n-1)T(n-2)+n(n-1)+n\\ &amp;=n(n-1)[(n-2)T(n-3)+n-2]+n(n-1)+n\\ &amp;=n(n-1)(n-2)T(n-3)+n(n-1)(n-2)+n(n-1)+n. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbl.png)Similarly continuing this process until *T*(1) = 0, we obtain![ $$\displaystyle \begin{aligned} \,T(n)&amp;=n(n-1)(n-2)\dots 2\cdot T(1)\\ &amp;\quad +n(n-1)(n-2)\dots 2+n(n-1)(n-2)\dots 3+\dots +n(n-1)+n\\ &amp;=0+n!+\dfrac{n!}{2!}+\dots +\dfrac{n!}{(n-2)!}+\dfrac{n!}{(n-1)!}\\ &amp;= n!\left [1+\dfrac{1}{2!}+\dots +\dfrac{1}{(n-2)!}+\dfrac{1}{(n-1)!}\right ]= n!\sum _{k=1}^{n-1}\dfrac{1}{k!}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbm.png)

    It is possible to write an analytical expression for *T*(*n*) by non-elementary functions, however, for solution of the posed problem it is enough to evaluate the asymptotic behaviour of the function *T*(*n*).

    Note that for *n* →*∞*![ $$\displaystyle \begin{aligned} \lim _{n\rightarrow \infty }\sum _{k=1}^{n-1}\dfrac{1}{k!}=\sum _{k=1}^\infty \dfrac{1}{k!}=\sum _{k=0}^\infty \dfrac{1}{k!}-1=e-1, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbn.png)where *e* = 2.71828… is the base of natural logarithms. Hence we obtain the inequality![ $$\displaystyle \begin{aligned} n!\leqslant n!\sum _{k=1}^{n-1}\dfrac{1}{k!}\leqslant (e-1)n!, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbo.png)

    and, finally, *T*(*n*) = *O*(*n*!).

1.  2.25

    *Solution.*

    According to the result of the previous problem, ![ $$T(n)=n!\sum \limits _{k=1}^{n-1}\dfrac {1}{k!}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq132.png).

    Let us expand the expression *en* Γ(*n*, 1) − *n*!, taking into account the definition of incomplete gamma function:![ $$\displaystyle \begin{aligned} en\Gamma (n,1)-n!=en\cdot (n-1)!\,e^{-1}\sum \limits _{k=0}^{n-1}\dfrac{1^k}{k!}-n!=n!\sum \limits _{k=0}^{n-1}\dfrac{1}{k!}-n!=n!\sum \limits _{k=1}^{n-1}\dfrac{1}{k!}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbp.png)

    which coincides with *T*(*n*).

1.  2.26

    *Solution.*

    Let us find the total number of inversions *S*(*N*) contained in all permutations of *N* elements. The relation ![ $$\dfrac {S(N)}{N!}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq133.png) will be equal to the mean value of the number of inversions *A*(*N*) in the *N*-element array.

    In order to compute the variable *S*(*N*) suppose that some permutation ![ $$(a_{i_1},a_{i_2},\dots ,a_{i_{n-1}},a_{i_n})$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq134.png) contains exactly *σ* inversions.

    Note that in the permutation ![ $$(a_{i_n},a_{i_{n-1}},\dots ,a_{i_2},a_{i_1})$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq135.png) the number of inversions is ![ $$\dfrac {N(N-1)}{2}-\sigma $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq136.png). This means that the total number of inversions in the pair of arrays![ $$\displaystyle \begin{aligned} (a_{i_1},a_{i_2},\dots ,a_{i_{n-1}},a_{i_n})\text{ and } (a_{i_n},a_{i_{n-1}},\dots ,a_{i_2},a_{i_1}) \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbq.png)

    is equal to ![ $$\sigma +\Big (\dfrac {N(N-1)}{2}-\sigma \Big )=\dfrac {N(N-1)}{2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq137.png).

    Since there exist only *N*! permutations of the *N*-element array, then ![ $$S(N)=\dfrac {1}{2}N!\times \dfrac {N(N-1)}{2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq138.png), and therefore there exists the following estimate of the mean value of the number of inversions:![ $$\displaystyle \begin{aligned} A(N)=\dfrac{S(N)}{N!}=\dfrac{1}{4}N^2+O(N)\;\text{ for }\;N\to \infty . \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbr.png)

1.  2.27

    *Proof.*

    Denote the elements of the matrix *B* by *b* [*ij*], ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq139.png). Using the introduced designation, we can write that the matrix *I* + *εB* is formed by the elements (*δ* [*ij*] + *εb* [*ij*]).

    According to the definition, the variable ![ $$\det (I+\varepsilon B)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq140.png) is equal to the sum over all possible permutations:![ $$\displaystyle \begin{aligned} \det (I+\varepsilon B) = \sum _{\text{perm}}(-1)^{\sigma } (\delta _{1i_1}+\varepsilon b_{1i_1}) (\delta _{2i_2}+\varepsilon b_{2i_2}) \dots (\delta _{ni_n}+\varepsilon b_{ni_n}). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbs.png)Removing the brackets under the summation sign, we obtain![ $$\displaystyle \begin{aligned} \det (I+\varepsilon B)&amp; = \sum _{\text{perm}}(-1)^{\sigma } (\delta _{1i_1}\delta _{2i_2}\dots \delta _{ni_n}\\ &amp;\quad +\varepsilon b_{1i_1}\delta _{2i_2}\delta _{3i_3}\dots \delta _{ni_n}\\ &amp;\quad +\varepsilon b_{2i_2}\delta _{1i_1}\delta _{3i_3}\dots \delta _{ni_n}\\ &amp;\quad +\varepsilon b_{3i_3}\delta _{1i_1}\delta _{2i_2}\dots \delta _{ni_n}+\cdots \\ &amp;\quad +\varepsilon b_{ni_n}\delta _{1i_1}\delta _{2i_2}\dots \delta _{(n-1)i_{n-1}}\\ &amp;\quad +\varepsilon ^2(\dots )+\cdots ). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbt.png)

    The product ![ $$\delta _{1i_1}\delta _{2i_2}\dots \delta _{ni_n}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq141.png) is equal to one, if *i* [1] = 1, *i* [2] = 2, …, *i* [*n*] = *n*, and is equal to zero in other cases.

    Further, the products of the form![ $$\displaystyle \begin{aligned} \varepsilon b_{ki_k}\delta _{1i_1}\delta _{2i_2}\dots \delta _{(k-1)i_{k-1}}\delta _{(k+1)i_{k+1}}\dots \delta _{ni_n} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbu.png)

    reduce to the summands *εb* [*kk*].

    This implies that![ $$\displaystyle \begin{aligned} \det (I+\varepsilon B) = (-1)^{\sigma _0} \big (1+\varepsilon b_{11}+\varepsilon b_{22}+\dots +\varepsilon b_{nn}+O(\varepsilon ^2)\big ), \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbv.png)

    where *σ* [0] is the number of inversions in the permutation (*i* [1], *i* [2], …, *i* [*n*]) = (1, 2, …, *n*).

    It is clear that *σ* [0] = 0.

    As a result we obtain![ $$\displaystyle \begin{aligned} \det (I+\varepsilon B) = (-1)^{\sigma _0} \Big (1+\varepsilon \sum \limits _{k=1}^n b_{kk}+O(\varepsilon ^2)\Big ) = 1+\varepsilon \,\mathrm{tr}\,B+O(\varepsilon ^2). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbw.png)

1.  2.28

    *Answer:* ![ $$\det \bigg (\dfrac {I}{(I+\varepsilon B)^p}\bigg )=1-p\varepsilon (\mathrm {tr}\,B)+O(\varepsilon ^2)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq142.png).

1.  2.29

    *Proof.*

    Represent the matrix *M* in the form *M* = *G*(*I* + *εG* ^(−1) *H*). Calculate the determinant![ $$\displaystyle \begin{aligned} \det M &amp;= \det G\det (I+\varepsilon G^{-1}H) \\ &amp;= \det G\,\exp (\mathrm{tr}\,\ln (I+\varepsilon G^{-1}H))= \det G\,\exp \Big (\mathrm{tr}\,\sum _{k=1}^{\infty }\dfrac{(-1)^{k-1}}{k} (\varepsilon G^{-1}H)^k\Big )\\ &amp;= \det G\big (1+\varepsilon \mathrm{tr}\,(G^{-1}H)+\dfrac{1}{2}\varepsilon ^2 (\mathrm{tr}^2\,(G^{-1}H)-\mathrm{tr}\,(G^{-1}H)^2)+O(\varepsilon ^3)\big ). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbx.png)

    Thus, the formula ([2.80](#480021_1_En_2_Chapter.xhtml_Equ82)) is proved.

1.  2.30

    *Solution.*

    The determinant of the matrix is equal to ![ $$\det \,A=ad-bc$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq143.png).

    Calculate the cofactors for each of the elements of the matrix *A*:

    ![ $$\displaystyle \begin{aligned} A_{11}&amp;=(-1)^{1+1}\cdot d = d,\;\; A_{12}=(-1)^{1+2}\cdot c = -c;\\ A_{21}&amp;=(-1)^{2+1}\cdot b = -b,\;\; A_{22}=(-1)^{2+2}\cdot a = a. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equby.png)Write a matrix of cofactors:![ $$\displaystyle \begin{aligned} \begin{bmatrix} d &amp; -c\\ -b &amp; a \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equbz.png)Then the sought inverse matrix will have the form:![ $$\displaystyle \begin{aligned} A^{-1}= \dfrac{1}{ad-bc} \begin{bmatrix} d &amp; -b\\ -c &amp; a \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equca.png)

1.  2.31*Solution.*

    1.  (1)Since ![ $$\det \,A = -2 \neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq144.png), then the inverse matrix exists. Find the cofactors of the elements of the matrix *A*:![ $$\displaystyle \begin{aligned} &amp;A_{11}=4, &amp; A_{12}=-3,\\ &amp;A_{21}=-2, &amp; A_{22}=1\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcb.png)

        Therefore, the matrix of cofactors can be written in the form: ![ $$\begin {bmatrix}4 &amp; -3\\ -2 &amp; 1\end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq145.png)

        Transpose the matrix (*A* [*ij*]): ![ $$\begin {bmatrix}4 &amp; -3\\ -2 &amp; 1 \end {bmatrix}^T = \begin {bmatrix} 4 &amp; -2\\ -3 &amp; 1 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq146.png)

        For computing *A* ^(−1), divide the obtained adjoint matrix by the determinant: ![ $$A^{-1}=\begin {bmatrix} 4 &amp; -2\\ -3 &amp; 1\end {bmatrix}/(-2) = \begin {bmatrix} -2 &amp; 1\\ 3/2 &amp; -1/2 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq147.png)

    2.  (2)Since ![ $$\det \,A = 1 \neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq148.png), then the inverse matrix exists. Find the cofactors of the elements of the matrix *A*:![ $$\displaystyle \begin{gathered}A_{11} = 7, \quad A_{12}=-5,\\ A_{21} = -4, \quad A_{22}= 3\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcc.png)

        Transpose the matrix (*A* [*ij*]): ![ $$\begin {bmatrix} 7 &amp; -5\\ -4 &amp; 3 \end {bmatrix}^T = \begin {bmatrix} 7 &amp; -4\\ -5 &amp; 3\end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq149.png)

        Therefore, ![ $$A^{-1}=\dfrac {1}{\det \,A}\begin {bmatrix} 7 &amp; -4\\ -5 &amp; 3 \end {bmatrix} = \begin {bmatrix} 7 &amp; -4\\ -5 &amp; 3\end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq150.png)

    3.  (3)Compute the determinant by the method of expansion in the first column:![ $$\displaystyle \begin{aligned} \det \,A = 3 \begin{vmatrix} -3 &amp; 1\\ -5 &amp; -1 \end{vmatrix} -2 \begin{vmatrix} -4 &amp; 5\\ -5 &amp; -1 \end{vmatrix} +3 \begin{vmatrix} -4 &amp; 5\\ -3 &amp; 1 \end{vmatrix} = 24 - 58 + 33 = -1 \neq 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcd.png)Find the cofactors:![ $$\displaystyle \begin{aligned} A_{11}&amp;= \begin{vmatrix} -3 &amp; 1\\ -5 &amp; -1 \end{vmatrix} = 8,\;\; A_{12}= 5,\;\; A_{13}= -1,\\ A_{21}&amp;=-29,\;\; A_{22}=-18,\;\; A_{23}= 3,\\ A_{31}&amp;= 11,\;\; A_{32}= 7,\;\; A_{33}=-1\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equce.png)

        We will obtain the matrix of cofactors: ![ $$\begin {bmatrix}8 &amp; 5 &amp; -1\\ -29 &amp; -18 &amp; 3\\ 11 &amp; 7 &amp; -1 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq151.png)

        Perform the transposition operation:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 8 &amp; 5 &amp; -1\\ -29 &amp; -18 &amp; 3\\ 11 &amp; 7 &amp; -1 \end{bmatrix}^T = \begin{bmatrix} 8 &amp; -29 &amp; 11\\ 5 &amp; -18 &amp; 7\\ -1 &amp; 3 &amp; -1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcf.png)With the help of division by ![ $$\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq152.png) write the inverse matrix:![ $$\displaystyle \begin{aligned} A^{-1} = \dfrac{1}{\det \,A} \begin{bmatrix} 8 &amp; -29 &amp; 11\\ 5 &amp; -18 &amp; 7\\ -1 &amp; 3 &amp; -1 \end{bmatrix} = \begin{bmatrix} -8 &amp; 29 &amp; -11\\ -5 &amp; 18 &amp; -7\\ 1 &amp; -3 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcg.png)
    4.  (4)Since ![ $$\det \,A = -3 \neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq153.png), then *A* ^(−1) is determined. Find the cofactors *A* [*ij*]:![ $$\displaystyle \begin{gathered} A_{11}= 7,\;\; A_{12}=-5,\;\; A_{13}= 6,\\ A_{21}=-6,\;\; A_{22}= 3,\;\; A_{23}=-3,\\ A_{31}= 1,\;\; A_{32}= 1,\;\; A_{33}=-3\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equch.png)

        The inverse matrix is equal to ![ $$A^{-1}=\dfrac {1}{\det \,A}\begin {bmatrix}7 &amp; -6 &amp; 1\\ -5 &amp; 3 &amp; 1\\ 6 &amp; -3 &amp; -3 \end {bmatrix} = \begin {bmatrix} -\dfrac {7}{3} &amp; 2 &amp; -\dfrac {1}{3}\\ \dfrac {5}{3} &amp; -1 &amp; -\dfrac {1}{3}\\ -2 &amp; 1 &amp; 1 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq154.png)

    5.  (5)Find the determinant: ![ $$\det \,A = -27 \neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq155.png). The cofactors are equal to![ $$\displaystyle \begin{gathered} A_{11}=-3,\;\; A_{12}=-6,\;\; A_{13}=-6,\\ A_{21}=-6,\;\; A_{22}=-3,\;\; A_{23}= 6,\\ A_{31}=-6,\;\; A_{32}= 6,\;\; A_{33}=-3\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equci.png)

    Compute the elements of the inverse matrix:![ $$\displaystyle \begin{aligned} A^{-1} = \dfrac{1}{\det \,A} \begin{bmatrix} -3 &amp; -6 &amp; -6\\ -6 &amp; -3 &amp; 6\\ -6 &amp; 6 &amp; -3 \end{bmatrix} = \dfrac{1}{9} \begin{bmatrix} 1 &amp; 2 &amp; 2\\ 2 &amp; 1 &amp; -2\\ 2 &amp; -2 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcj.png)

1.  2.32

    *Answer:*

    ![ $$\displaystyle \begin{aligned} (1) \; \; \begin{bmatrix} 1 &amp; -\dfrac{1}{2}\\ {} 0 &amp; \dfrac{1}{2} \end{bmatrix}; \;\; (2) \; \; \begin{bmatrix} 1 &amp; -\dfrac{1}{2} &amp; 0\\ {} 0 &amp; \dfrac{1}{2} &amp; -\dfrac{1}{3}\\ {} 0 &amp; 0 &amp; \dfrac{1}{3} \end{bmatrix}; \;\; (3) \; \; \begin{bmatrix} 1 &amp; -\dfrac{1}{2} &amp; 0 &amp; 0\\ {} 0 &amp; \dfrac{1}{2} &amp; -\dfrac{1}{3} &amp; 0\\ {} 0 &amp; 0 &amp; \dfrac{1}{3} &amp; -\dfrac{1}{4}\\ {} 0 &amp; 0 &amp; 0 &amp; \dfrac{1}{4} \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equck.png)

1.  2.33

    *Answer:* [*A*, *A* ^(−1)] = [*A*, *A* ^(−1)] = *O*.

1.  2.34*Solution.*

    1.  (1)

        As is known, the matrix *A* does not have the inverse one when the condition ![ $$\det \,A = 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq156.png) is fulfilled.

        Calculate the determinant: ![ $$\begin {vmatrix}-1 &amp; \lambda &amp; \lambda \\ \lambda &amp; \lambda &amp; 0 \\ 6 &amp; 4 &amp; \lambda \end {vmatrix} = -\lambda ^3 -3\lambda ^2 = -\lambda ^2(\lambda +3).$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq157.png)

        Therefore, the matrix does not have the inverse one for *λ* ∈{0, −3}.

    2.  (2)

        The determinant is equal to − *λ* ³ + 3*λ* ² + *λ* − 3 = −(*λ* − 3)(*λ* − 1)(*λ* + 1). The matrix does not have the inverse one for *λ* ∈{−1, 1, 3}.

1.  2.35

    *Solution.*

    For finding the inverse matrix, compute the determinant ![ $$\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq158.png).![ $$\displaystyle \begin{aligned} \det \,A = \begin{vmatrix} 1 &amp; \alpha &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; \beta &amp; 0 \\ 0 &amp; 0 &amp; 1 &amp; \gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{vmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcl.png)

    ![ $$\det \,A=1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq159.png), since *A* is the upper triangular matrix and the determinant is equal to the product of the diagonal elements.

    Find the cofactors:![ $$\displaystyle \begin{gathered} A_{11}=1,\;\; A_{12}=0,\;\; A_{13}=0,\;\; A_{14}=0,\\ A_{21}=-\alpha ,\;\; A_{22}=1,\;\; A_{23}=0,\;\; A_{24}=0,\\ A_{31}=\alpha \beta ,\;\; A_{32}=-\beta ,\;\; A_{33}=1,\;\; A_{34}=0,\\ A_{41}=-\alpha \beta \gamma ,\;\; A_{42}=\beta \gamma ,\;\; A_{43}=-\gamma ,\;\; A_{44}=1\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcm.png)We perform transposition and obtain the adjoint matrix:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ -\alpha &amp; 1 &amp; 0 &amp; 0 \\ \alpha \beta &amp; -\beta &amp; 1 &amp; 0 \\ -\alpha \beta \gamma &amp; \beta \gamma &amp; -\gamma &amp; 1 \end{bmatrix}^T = \begin{bmatrix} 1 &amp; -\alpha &amp; \alpha \beta &amp; -\alpha \beta \gamma \\ 0 &amp; 1 &amp; -\beta &amp; \beta \gamma \\ 0 &amp; 0 &amp; 1 &amp; -\gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcn.png)Since the determinant is equal to one, then *A* ^(−1) coincides with the adjoint matrix:![ $$\displaystyle \begin{aligned} A^{-1}= \begin{bmatrix} 1 &amp; -\alpha &amp; \alpha \beta &amp; -\alpha \beta \gamma \\ 0 &amp; 1 &amp; -\beta &amp; \beta \gamma \\ 0 &amp; 0 &amp; 1 &amp; -\gamma \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equco.png)

    As is shown above, the determinant ![ $$\det \,A$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq160.png) does not depend on the parameters *α*, *β*, *γ*. Therefore, the matrix *A* ^(−1) is defined for any values of ![ $$\alpha ,\beta ,\gamma \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq161.png).

1.  2.36

    *Solution.*

    The determinant of the matrix *G* [*n*] = (*g* [*ij*]) is equal to ![ $$\det \,G_n = (-1)^{n(n-1)/2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq162.png), since non-zero product in the sum of the form ([2.5](#480021_1_En_2_Chapter.xhtml_Equ5)) is equal to *g* [1,*n*] *g* [2,*n*−1]…*g* [*n*,1] = 1, and the multiplier *σ* for this product takes the value *σ* = (−1)^(*n*(*n*−1)∕2) (see Problem [**2.5**](#480021_1_En_2_Chapter.xhtml_Par220) ).

    Construct the matrix of cofactors of the elements *g* [*ij*], where ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq163.png). The cofactor of any element equal to zero will be equal to zero. This follows from the fact that in case of deletion of the non-zero element in the corresponding minor appears a zero row and a zero column, and, in turn, such a minor is equal to zero. The minor of any element *g* [*i*,(*n*+1)−*i*], located on the secondary diagonal, will be equal to ![ $$\det \,G_{n-1}=(-1)^{(n-1)(n-2)/2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq164.png), since after deletion of *g* [*i*,(*n*+1)−*i*] we will obtain the matrix *G* [*n*−1] of size (*n* − 1) × (*n* − 1).

    Therefore, cofactors of such elements *g* [*i*,*n*−*i*] are equal to![ $$\displaystyle \begin{aligned} (-1)^{i+(n+1-i)}\cdot \det \,G_{n-1}&amp;=(-1)^{n+1}\cdot (-1)^{(n-1)(n-2)/2}\\ &amp; =(-1)^{n(n-1)/2+2}=(-1)^{n(n-1)/2}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcp.png)

    Thus, the matrix of cofactors is equal to the original *G* [*n*], multiplied by (−1)^(*n*(*n*−1)∕2).

    As is easy to see, transposition does not change the obtained matrix. The last step—divide the adjoint matrix by the determinant ![ $$\det \,G_n=(-1)^{n(n-1)/2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq165.png). Finally we obtain that the matrix inverse of *G* coincides with it itself: *G* ^(−1) ≡ *G* for all values of ![ $$n\geqslant 2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq166.png).

1.  2.37

    *Solution.*

    Let us provide a code in Python for solution of the problem.

    import numpy as npdef get_Hilbert_matrix(n):    return np.matrix([[ 1 / (i + j - 1)        for j in range(1, n + 1)] for i in range(1, n + 1)])matrix = get_Hilbert_matrix(6)inversed = np.linalg.inv(matrix)hh1 = np.matmul(matrix, inversed)h1h = np.matmul(inversed, matrix)print(matrix)print(inversed)print(hh1)print(h1h)

    The difference of the elements of the matrices *H* ⋅ *H* ^(−1) and *H* ^(−1) ⋅ *H* computed with the help of Python from the identity matrix is ∼ 10^(−10) for *n* = 6, ∼ 10^(−7) for *n* = 8 and ∼ 10^(−8) for *n* = 7\. (Here, the symbol ∼ means equality by the order of value.)

    Thus, Hilbert matrices demonstrate accumulation of machine errors when making computations with real numbers [[58](#480021_1_En_2_Chapter.xhtml_CR58)]. These matrices are very often used for testing of numerical algorithms.

    The matrix *H* ^(−1) can be found in an explicit form; the analytical representations for *h* [*ij*] are shown in [[40](#480021_1_En_2_Chapter.xhtml_CR40)]. An interesting peculiarity of this problem is also the fact that the elements of the inverse matrix are integer numbers.

1.  2.38

    *Solution.*

    This matrix is an upper triangular one, and its determinant is equal to the product of the elements positioned on the main diagonal, i.e. is equal to one.

    Construct the matrix of cofactors. The cofactors of all unit elements positioned on the main diagonal will be equal to one. Upon deleting all zeroes except those standing on the diagonal below the main one, there appear matrices with proportional rows, therefore, their minors will be equal to zero. Those zeroes that are positioned on the diagonal below the main one, as cofactors will have the values (−*λ*). The sum *i* + *j* for such elements is always odd, since they are positioned below the main diagonal, and upon their deletion we obtain an upper triangular matrix with one element *λ* and other unities on the main diagonal. Upon deletion of *λ* of any degree, except zero, we obtain an upper triangular matrix with zeroes and unities on the main diagonal. Therefore, both the minor and the cofactor are in this case equal to zero.

    Finally, having executed the transposition operation, we obtain the inverse matrix:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equcq_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equcq_HTML.png)

1.  2.39

    *Solution.*

    Let us use mathematical induction method.

    Basis step

    For the least natural *n* = 1 we have![ $$\displaystyle \begin{aligned} (A_1)^{-1}=A_1^{-1}\text{ is true}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcr.png)

    Inductive step

    Assume that for *n* = *k* the equality![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{k-1}A_k)^{-1} = A_k^{-1}A_{k-1}^{-1}\dots A_2^{-1}A_1^{-1} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcs.png)is valid. Then we should prove that for *n* = *k* + 1 the following is true:![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{k+1-1}A_{k+1})^{-1} = A_{k+1}^{-1}A_{k+1-1}^{-1}\dots A_2^{-1}A_1^{-1}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equct.png)Denote the expression for ![ $$A_k^{-1}\dots A_1^{-1}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq167.png) by *B*, Then:![ $$\displaystyle \begin{aligned} (BA_{k+1})^{-1} = A_{k+1}^{-1}B^{-1} = A_{k+1}^{-1}(A_{k}^{-1}A_{k-1}^{-1}\dots A_1^{-1}). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcu.png)Therefore, according to the mathematical induction method, ![ $$\forall n\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq168.png) the identity![ $$\displaystyle \begin{aligned} (A_1A_2\dots A_{n-1}A_n)^{-1} = A_n^{-1}A_{n-1}^{-1}\dots A_2^{-1}A_1^{-1} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcv.png)

    is valid.

1.  2.40*Solution.*

    1.  (1)

        Find the matrix inverse of the matrix ![ $$A= \begin {bmatrix}2 &amp; 1 \\ 0 &amp; 2\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq169.png).

        Its determinant is equal to ![ $$\det \,A = 4$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq170.png), the matrix of cofactors has the components ![ $$\begin {bmatrix} 2 &amp; 0\\ -1 &amp; 2\end {bmatrix}, $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq171.png) inverse of the matrix: ![ $$A^{-1}=\begin {bmatrix} 1/2 &amp; -1/4\\ 0 &amp; 1/2 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq172.png)

        We obtain the matrix *X* by multiplying *A* ^(−1) by the matrix ![ $$B=\begin {bmatrix}-6 &amp; 4 \\ 2 &amp; 1 \end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq173.png):

        ![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} 1/2 &amp; -1/4\\ 0 &amp; 1/2 \end{bmatrix}\cdot \begin{bmatrix} -6 &amp; 4\\ 2 &amp; 1 \end{bmatrix}= \begin{bmatrix} -7/2 &amp; 7/4\\ 1 &amp; 1/2 \end{bmatrix}= \dfrac{1}{4} \begin{bmatrix} -14 &amp; 7 \\ 4 &amp; 2 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcw.png)
    2.  (2)

        Let us find the matrix inverse of the matrix ![ $$A=\begin {bmatrix} -1 &amp; 1 &amp; 1 \\ 0 &amp; 2 &amp; 2 \\ 0 &amp; 2 &amp; 3\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq174.png).

        The determinant is equal to ![ $$\det \,A = -2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq175.png).

        The inverse of the matrix *A* ^(−1):![ $$\displaystyle \begin{aligned} A^{-1}= \begin{bmatrix} -1 &amp; 1/2 &amp; 0\\ 0 &amp; 3/2 &amp; -1\\ 0 &amp; -1 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcx.png)

        Multiply the matrix inverse of the matrix *A* by the matrix

        ![ $$B=\begin {bmatrix} -2 &amp; 1 &amp; 1\\ -1 &amp; 0 &amp; 2\\ -1 &amp; -2 &amp; 0 \end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq176.png):

        ![ $$\displaystyle \begin{aligned} X=A^{-1}B= \begin{bmatrix} -1 &amp; 1/2 &amp; 0\\ 0 &amp; 3/2 &amp; -1\\ 0 &amp; -1 &amp; 1 \end{bmatrix} \begin{bmatrix} -2 &amp; 1 &amp; 1\\ -1 &amp; 0 &amp; 2\\ -1 &amp; -2 &amp; 0 \end{bmatrix}= \dfrac{1}{2} \begin{bmatrix} 3 &amp; -2 &amp; 0 \\ -1 &amp; 4 &amp; 6 \\ 0 &amp; -4 &amp; -4 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcy.png)
    3.  (3)

        We obtain the solution of the equation multiplying both sides of the equation *X* ⋅ *A* = *B* by *A* ^(−1) on the right.

        To do this, find the matrix inverse of the matrix *A*:![ $$\displaystyle \begin{aligned} A^{-1} = \dfrac{1}{10} \begin{bmatrix} -30 &amp; 12 &amp; 38\\ -5 &amp; 3 &amp; 7\\ -30 &amp; 14 &amp; 36 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equcz.png)Compute the elements of an unknown matrix *X* = *B* ⋅ *A* ^(−1):![ $$\displaystyle \begin{aligned} X = \begin{bmatrix} 0 &amp; -1 &amp; 2 \\ -1 &amp; -2 &amp; -2 \\ 0 &amp; 1 &amp; 10 \end{bmatrix}\cdot \dfrac{1}{10} \begin{bmatrix} -30 &amp; 12 &amp; 38\\ -5 &amp; 3 &amp; 7\\ -30 &amp; 14 &amp; 36 \end{bmatrix} = \dfrac{1}{10} \begin{bmatrix} -55 &amp; 25 &amp; 65\\ 100 &amp; -46 &amp; -124\\ -305 &amp; 143 &amp; 367 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equda.png)
    4.  (4)

        From the equation *A* ⋅ *X* ⋅ *B* = *C*, find the unknown matrix *X* by the formula *X* = *A* ^(−1) ⋅ *C* ⋅ *B* ^(−1).

        We have![ $$\displaystyle \begin{aligned} A^{-1} = \dfrac{1}{13} \begin{bmatrix} 2 &amp; -3 \\ 3 &amp; 2 \end{bmatrix},\quad B^{-1} = \dfrac{1}{31} \begin{bmatrix} -4 &amp; 7\\ 5 &amp; -1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdb.png)Consecutively perform multiplications in the following order:![ $$\displaystyle \begin{aligned} (A^{-1}\cdot C)\cdot B^{-1}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdc.png)Multiply the matrix inverse of the matrix *A* by the matrix *C*:![ $$\displaystyle \begin{aligned} A^{-1}C = \dfrac{1}{13} \begin{bmatrix} 2 &amp; -3\\ 3 &amp; 2 \end{bmatrix} \begin{bmatrix} 1 &amp; -1\\ 0 &amp; 1 \end{bmatrix} = \dfrac{1}{13} \begin{bmatrix} 2 &amp; -5\\ 3 &amp; -1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdd.png)Finally, multiply the product *A* ^(−1) *C* by the matrix, inverse of the matrix *B*:![ $$\displaystyle \begin{aligned} X = \dfrac{1}{13} \begin{bmatrix} 2 &amp; -5\\ 3 &amp; -1 \end{bmatrix} \cdot \dfrac{1}{31} \begin{bmatrix} -4 &amp; 7\\ 5 &amp; -1 \end{bmatrix} = \dfrac{1}{403} \begin{bmatrix} -33 &amp; 19\\ -17 &amp; 22 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equde.png)

1.  2.41

    *Answer:* ![ $$\begin {bmatrix}1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 256a &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq177.png).

1.  2.42

    *Solution.*

    Having calculated the several first powers *A* ^(*k*), namely the second, third, fourth and fifth powers of the matrix ![ $$A=\begin {bmatrix}1 &amp; 0 &amp; 0 \\ g &amp; 1 &amp; 1 \\ h &amp; 0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq178.png), we have

    ![ $$\displaystyle \begin{aligned} A^2= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 2g + h &amp; 1 &amp; 2\\ 2h &amp; 0 &amp; 1 \end{bmatrix},\quad A^3= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 3g + 3h &amp; 1 &amp; 3\\ 3h &amp; 0 &amp; 1 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdf.png)![ $$\displaystyle \begin{aligned} A^4= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 4g + 6h &amp; 1 &amp; 4\\ 4h &amp; 0 &amp; 1 \end{bmatrix},\quad A^5= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 5g +10h &amp; 1 &amp; 5\\ 5h &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdg.png)Based on the obtained equalities, suppose that for all natural values of *n* the identity is fulfilled:![ $$\displaystyle \begin{aligned} A^n= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ ng + n(n-1)h/2 &amp; 1 &amp; n \\ nh &amp; 0 &amp; 1 \end{bmatrix}^{n}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdh.png)

    denote the respective predicate by *P*(*n*).

    Let us use the mathematical induction method.

    Basis step![ $$\displaystyle \begin{aligned} A^1= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 1\cdot g + 1(1-1)h/2 &amp; 1 &amp; 1 \\ 1\cdot h &amp; 0 &amp; 1 \end{bmatrix}=A\text{ is true}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdi.png)

    Inductive step

    Assume that for *n* = *k* the predicate *P*(*n*) takes the true value, Then:![ $$\displaystyle \begin{aligned} A^k= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ kg + k(k-1)h/2 &amp; 1 &amp; k\\ kh &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdj.png)Prove that for *n* = *k* + 1 the equality is valid:![ $$\displaystyle \begin{aligned} A^{k+1}= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ (k+1)g + k(k+1)h/2 &amp; 1 &amp; k+1\\ (k+1)h &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdk.png)Indeed,![ $$\displaystyle \begin{aligned} A^{k+1}&amp;= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ kg + k(k-1)h/2 &amp; 1 &amp; k\\ kh &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0\\ g &amp; 1 &amp; 1\\ h &amp; 0 &amp; 1 \end{bmatrix}\\&amp;= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ (k+1)g + k(k+1)h/2 &amp; 1 &amp; k+1\\ (k+1)h &amp; 0 &amp; 1 \end{bmatrix}.\end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdl.png)

    Thus, the predicate *P*(*n*) is proved for all ![ $$n\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq179.png).

    Substituting as the exponent of the matrix the number *n* = 512, we obtain the answer: ![ $$A^{512}=\begin {bmatrix} 1 &amp; 0 &amp; 0 \\ 256(2g + 511h) &amp; 1 &amp; 512 \\ 512h &amp; 0 &amp; 1 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq180.png)

1.  2.43

    *Solution.*

    Denote by *P*(*n*) the predicate ![ $$\mathcal {F}^n=\begin {bmatrix} F_{n-1} &amp; F_n \\ F_n &amp; F_{n+1} \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq181.png)

    Basis step

    The basis step is formed by the statement *P*(2):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 1 \end{bmatrix} \begin{bmatrix} 0 &amp; 1 \\ 1 &amp; 1 \end{bmatrix}= \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; 2 \end{bmatrix}= \begin{bmatrix} F_1 &amp; F_2 \\ F_2 &amp; F_3 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdm.png)

    which corresponds to the formula ([2.85](#480021_1_En_2_Chapter.xhtml_Equ87)).

    Inductive step

    Assume that for *n* = *k* the statement is true:

    ![ $$\displaystyle \begin{aligned} \mathcal{F}^k= \begin{bmatrix} F_{k-1} &amp; F_k\\ F_k &amp; F_{k+1} \end{bmatrix} . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdn.png)Compute the matrix *F* ^(*n*) for *n* = *k* + 1:![ $$\displaystyle \begin{aligned} \mathcal{F}^{k+1}= \begin{bmatrix} F_{k-1} &amp; F_k\\ F_k &amp; F_{k+1} \end{bmatrix} \begin{bmatrix} 0 &amp; 1\\ 1 &amp; 1 \end{bmatrix}= \begin{bmatrix} F_k &amp; F_{k-1} + F_k\\ F_{k+1} &amp; F_k + F_{k+1} \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdo.png)

    According to the definition of the Fibonacci sequence, each element of this sequence is equal to the sum of two previous ones, and for all *k* > 1 the identity *F* [*k*−1] + *F* [*k*] = *F* [*k*+1] is valid.

    Thus, the predicate *P*(*n*) is proved for all natural *n* > 1.

1.  2.44

    *Solution.*

    Let us try to find regularity in the sequence *A* ¹, *A* ², *A* ³, …. To do this, raise the matrix to the second, third and fourth powers:![ $$\displaystyle \begin{aligned} A^2= \begin{bmatrix} 1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}= \begin{bmatrix} 1 &amp; 2\alpha &amp; 2\gamma + \alpha \beta \\ 0 &amp; 1 &amp; 2\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdp.png)![ $$\displaystyle \begin{aligned} A^3=A^2\cdot A= \begin{bmatrix} 1 &amp; 2\alpha &amp; 2\gamma + \alpha \beta \\ 0 &amp; 1 &amp; 2\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}= \begin{bmatrix} 1 &amp; 3\alpha &amp; 3\gamma + 3\alpha \beta \\ 0 &amp; 1 &amp; 3\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdq.png)![ $$\displaystyle \begin{aligned} A^4=A^3\cdot A= \begin{bmatrix} 1 &amp; 3\alpha &amp; 3\gamma + 3\alpha \beta \\ 0 &amp; 1 &amp; 3\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}= \begin{bmatrix} 1 &amp; 4\alpha &amp; 4\gamma + 6\alpha \beta \\ 0 &amp; 1 &amp; 4\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdr.png)

    Analysis of the sequence of the powers *A* ¹, *A* ², *A* ³, … leads to a hypothesis that ![ $$A^n=\begin {bmatrix} 1 &amp; n\alpha &amp; n\gamma + n(n-1)\alpha \beta /2 \\ 0 &amp; 1 &amp; n\beta \\ 0 &amp; 0 &amp; 1 \end {bmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq182.png)

    Let us prove the truth of this supposition with the help of the mathematical induction method.

    Denote by *P*(*n*) the statement “![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq183_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq183_HTML.gif)”.

    Basis step

    The truth of the statement *P*(1) is obvious.

    Inductive step

    Assume that *P*(*n*) is valid for *n* = *k* for some ![ $$k\geqslant 1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq184.png):

    ![ $$\displaystyle \begin{aligned} A^k = \begin{bmatrix} 1 &amp; k\alpha &amp; k\gamma + k(k-1)\alpha \beta /2 \\ 0 &amp; 1 &amp; k\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equds.png)Prove that *P*(*k*) ⇒ *P*(*k* + 1).![ $$\displaystyle \begin{aligned} A^{k+1}&amp;=A^k\cdot A= \begin{bmatrix} 1 &amp; k\alpha &amp; k\gamma + k(k-1)\alpha \beta /2 \\ 0 &amp; 1 &amp; k\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; \alpha &amp; \gamma \\ 0 &amp; 1 &amp; \beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}\\ &amp;= \begin{bmatrix} 1 &amp; (k+1)\alpha &amp; (k+1)\gamma + k(k+1)\alpha \beta /2 \\ 0 &amp; 1 &amp; (k+1)\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdt.png)Therefore, *P*(*n*) takes the true value for all ![ $$n\geqslant 1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq185.png). Thus it is proved that![ $$\displaystyle \begin{aligned} A^n = \begin{bmatrix} 1 &amp; n\alpha &amp; n\gamma + n(n-1)\alpha \beta /2 \\ 0 &amp; 1 &amp; n\beta \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdu.png)

    for all ![ $$n\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq186.png).

1.  2.45

    *Solution.*

    Assume that *q*-th power of the matrix *U*(*φ*) is determined by the formula:![ $$\displaystyle \begin{aligned} (U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) &amp; \sin (q\varphi ) \\ -\sin (q\varphi ) &amp; \cos (q\varphi ) \end{bmatrix}, \text{ where }q\in \mathbb{Z}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdv.png)

    Denote this statement by *P*(*q*) and prove it first for ![ $$q\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq187.png). Let us apply the mathematical induction method.

    Basis step

    For *n* = 1 we have![ $$\displaystyle \begin{aligned} (U(\varphi ))^1= \begin{bmatrix} \cos (\varphi ) &amp; \sin (\varphi ) \\ -\sin (\varphi ) &amp; \cos (\varphi ) \end{bmatrix}=U(1\cdot \varphi )\text{ is true}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdw.png)

    Inductive step

    Assume that *P*(*n*) is true for *n* = *k*:![ $$\displaystyle \begin{aligned} (U(\varphi ))^k= \begin{bmatrix} \cos (k\varphi ) &amp; \sin (k\varphi ) \\ -\sin (k\varphi ) &amp; \cos (k\varphi ) \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdx.png)Prove the truth of the statement for *n* = *k* + 1.![ $$\displaystyle \begin{aligned} (U(\varphi ))^{k+1}&amp;= \begin{bmatrix} \cos (k\varphi ) &amp; \sin (k\varphi ) \\ -\sin (k\varphi ) &amp; \cos (k\varphi ) \end{bmatrix} \begin{bmatrix} \cos \varphi &amp; \sin \varphi \\ -\sin \varphi &amp; \cos \varphi \end{bmatrix}\\ &amp;= \begin{bmatrix} \cos (k\varphi )\cos \varphi - \sin (k\varphi )\sin \varphi &amp; \cos (k\varphi )\sin \varphi + \sin (k\varphi )\cos \varphi \\ -\sin (k\varphi )\cos \varphi - \cos (k\varphi )\sin \varphi &amp; -\sin (k\varphi )\sin \varphi + \cos (k\varphi )\cos \varphi \end{bmatrix}\\ &amp;= \begin{bmatrix} \cos (k+1)\varphi &amp; \sin (k+1)\varphi \\ -\sin (k+1)\varphi &amp; \cos (k+1)\varphi \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdy.png)Therefore, for ![ $$q\in \mathbb {N}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq188.png) there exists the equality:![ $$\displaystyle \begin{aligned} (U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) &amp; \sin (q\varphi ) \\ -\sin (q\varphi ) &amp; \cos (q\varphi ) \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equdz.png)

    Now it only remains for us to prove the truth of this equality for all integer *q*.

    Indeed, (*U*(*φ*))⁰ = *I* = *U*(0) and for all ![ $$\varphi \in \mathbb {R}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq189.png) there exists the inverse matrix![ $$\displaystyle \begin{aligned} U(\varphi )^{-1}=U(-\varphi ). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equea.png)

    Thus, for *q* = 0, 1, 2, … the equality (*U*(*φ*))^(−*q*) = *U*(−*qφ*) is valid.

    This means that![ $$\displaystyle \begin{aligned} (U(\varphi ))^q= \begin{bmatrix} \cos (q\varphi ) &amp; \sin (q\varphi ) \\ -\sin (q\varphi ) &amp; \cos (q\varphi ) \end{bmatrix}\text{ for } q\in \mathbb{Z}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeb.png)

1.  2.46*Answer:*![ $$\displaystyle \begin{aligned}{}[A,B^q] = qB^{q-1} \mbox{ for all } q\in \mathbb{Z}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equec.png)

1.  2.47

    *Solution.*

    Consecutively perform the algebraic operations:

    1.  (1)![ $$\displaystyle \begin{aligned} f(A)&amp;= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} -3 \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} +2 \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}\\ &amp;=\begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} - \begin{bmatrix} 3 &amp; 0 \\ 0 &amp; 3 \end{bmatrix} + \begin{bmatrix} 2 &amp; 0 \\ 0 &amp; 2 \end{bmatrix} = \begin{bmatrix} 0 &amp; 0 \\ 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equed.png)
    2.  (2)![ $$\displaystyle \begin{aligned} f(A)&amp;= \begin{bmatrix} 1 &amp; -2 \\ -3 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; -2 \\ -3 &amp; 1 \end{bmatrix} -3 \begin{bmatrix} 1 &amp; -2 \\ -3 &amp; 1 \end{bmatrix} +2 \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} = \begin{bmatrix} 7 &amp; -4 \\ -6 &amp; 7 \end{bmatrix}\\ &amp;\quad - \begin{bmatrix} 3 &amp; -6 \\ -9 &amp; 3 \end{bmatrix} + \begin{bmatrix} 2 &amp; 0 \\ 0 &amp; 2 \end{bmatrix} = \begin{bmatrix} 6 &amp; 2 \\ 3 &amp; 6 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equee.png)

1.  2.48*Solution.*

    1.  (1)![ $$\displaystyle \begin{aligned} g(A)&amp;= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 1 &amp; 1 &amp; 0 \\ 1 &amp; 1 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 1 &amp; 1 &amp; 0 \\ 1 &amp; 1 &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 1 &amp; 1 &amp; 0 \\ 1 &amp; 1 &amp; 1 \end{bmatrix} + \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 1 &amp; 1 &amp; 0 \\ 1 &amp; 1 &amp; 1 \end{bmatrix} -3 \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{bmatrix} \\ &amp;= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 3 &amp; 1 &amp; 0 \\ 6 &amp; 3 &amp; 1 \end{bmatrix} + \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 1 &amp; 1 &amp; 0\\ 1 &amp; 1 &amp; 1 \end{bmatrix} - \begin{bmatrix} 3 &amp; 0 &amp; 0 \\ 0 &amp; 3 &amp; 0 \\ 0 &amp; 0 &amp; 3 \end{bmatrix} = \begin{bmatrix} -1 &amp; 0 &amp; 0 \\ 4 &amp; -1 &amp; 0 \\ 7 &amp; 4 &amp; -1 \end{bmatrix}; \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equef.png)
    2.  (2)![ $$\displaystyle \begin{aligned} g(A)&amp;= \begin{bmatrix} -2 &amp; 1 &amp; 0 \\ 3 &amp; -1 &amp; 1 \\ 2 &amp; 1 &amp; 0 \end{bmatrix} \begin{bmatrix} -2 &amp; 1 &amp; 0 \\ 3 &amp; -1 &amp; 1 \\ 2 &amp; 1 &amp; 0 \end{bmatrix} \begin{bmatrix} -2 &amp; 1 &amp; 0 \\ 3 &amp; -1 &amp; 1 \\ 2 &amp; 1 &amp; 0 \end{bmatrix}\\ &amp;\quad + \begin{bmatrix} -2 &amp; 1 &amp; 0 \\ 3 &amp; -1 &amp; 1 \\ 2 &amp; 1 &amp; 0 \end{bmatrix} -3 \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{bmatrix}\\ &amp;= \begin{bmatrix} -21 &amp; 11 &amp; -3 \\ 27 &amp; -13 &amp; 5 \\ 7 &amp; -1 &amp; 1 \end{bmatrix} + \begin{bmatrix} -2 &amp; 1 &amp; 0 \\ 3 &amp; -1 &amp; 1 \\ 2 &amp; 1 &amp; 0 \end{bmatrix} - \begin{bmatrix} 3 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 3 \end{bmatrix} = \begin{bmatrix} -26 &amp; 12 &amp; -3 \\ 30 &amp; -17 &amp; 6 \\ 9 &amp; 0 &amp; -2 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeg.png)

1.  2.49*Solution.*

    1.  (1)The numerator of the fraction is equal to![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; -41 &amp; 0 \\ 0 &amp; 0 &amp; -6 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeh.png)In turn, the denominator forms the matrix![ $$\displaystyle \begin{aligned} \begin{bmatrix} -4 &amp; 0 &amp; 0 \\ 0 &amp; -46 &amp; 0 \\ 0 &amp; 0 &amp; -6 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equei.png)and the matrix that is inverse of it is equal to![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1/4 &amp; 0 &amp; 0 \\ 0 &amp; -1/46 &amp; 0 \\ 0 &amp; 0 &amp; -1/6 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equej.png)Having performed the multiplication operation, we obtain![ $$\displaystyle \begin{aligned} g(A)= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; -41 &amp; 0 \\ 0 &amp; 0 &amp; -6 \end{bmatrix} \begin{bmatrix} -1/4 &amp; 0 &amp; 0 \\ 0 &amp; -1/46 &amp; 0 \\ 0 &amp; 0 &amp;-1/6 \end{bmatrix} =1/92 \begin{bmatrix} -23 &amp; 0 &amp; 0 \\ 0 &amp; 82 &amp; 0 \\ 0 &amp; 0 &amp; 92 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equek.png)
    2.  (2)The numerator of the fraction is equal to![ $$\displaystyle \begin{aligned} \begin{bmatrix} -6 &amp; 2 &amp; 0 \\ 0 &amp; -6 &amp; 0 \\ 0 &amp; 2 &amp; -6 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equel.png)The denominator of this fraction is equal to![ $$\displaystyle \begin{aligned} \begin{bmatrix} -6 &amp; -2 &amp; 0 \\ 0 &amp; -6 &amp; 0 \\ 0 &amp; -2 &amp; -6 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equem.png)Let us find the matrix inverse of the denominator:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1/6 &amp; 1/18 &amp; 0 \\ 0 &amp; -1/6 &amp; 0 \\ 0 &amp; 1/18 &amp; -1/6 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equen.png)As a result we obtain![ $$\displaystyle \begin{aligned} g(A)= \begin{bmatrix} -6 &amp; 2&amp; 0 \\ 0 &amp; -6&amp; 0 \\ 0 &amp; 2&amp; -6 \end{bmatrix} \begin{bmatrix} -1/6 &amp; 1/18 &amp; 0 \\ 0 &amp; -1/6 &amp; 0 \\ 0 &amp; 1/18 &amp; -1/6 \end{bmatrix} = \dfrac{1}{3} \begin{bmatrix} 3 &amp; -2 &amp; 0 \\ 0 &amp; 3 &amp; 0 \\ 0 &amp; -2 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeo.png)

1.  2.50

    *Proof.*

    Let us consider the sequence of integer non-negative powers of the matrix ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq190_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq190_HTML.gif):

    ![ $$\displaystyle \begin{gathered} A^0= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} , A^1= \begin{bmatrix} 0 &amp; -1 \\ 1 &amp; 0 \end{bmatrix} , A^2= \begin{bmatrix} -1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix} ,\\ A^3= \begin{bmatrix} 0 &amp; 1 \\ -1 &amp; 0 \end{bmatrix} , A^4= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix} \mbox{ and so on}. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equep.png)Therefore, the elements of the matrix ![ $$\exp (A)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq191.png) are defined by the sums![ $$\displaystyle \begin{gathered} (e^A)_{11} = 1 + 0/1! - 1/2! + 0/3! + 1/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^k}{(2k)!} = \cos 1,\\ (e^A)_{12} = 0 - 1/1! - 0/2! + 1/3! + 0/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^{k+1}}{(2k+1)!} = -\sin 1,\\ (e^A)_{21} = 0 + 1/1! + 0/2! - 1/3! + 0/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^{k}}{(2k+1)!} = \sin 1,\\ (e^A)_{22} = 1 + 0/1! - 1/2! + 0/3! - 1/4! + \dots = \sum \limits _{k=0}^{\infty }\dfrac{(-1)^k}{(2k)!} = \cos 1\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeq.png)Therefore, there exists the equality![ $$\displaystyle \begin{aligned} \exp (A)= \begin{bmatrix} \cos 1 &amp; -\sin 1 \\ \sin 1 &amp; \cos 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equer.png)

1.  2.51*Solution.*

    1.  (1)Compute the lower powers of the matrix *A*:![ $$\displaystyle \begin{aligned} A^0= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad A^1= \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix},\quad A^2= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Eques.png)It is clear that ![ $$\forall n\geqslant 1\;(A^n=A)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq192.png). The elements of the matrix ![ $$\exp (A)$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq193.png) are equal to![ $$\displaystyle \begin{aligned} (e^A)_{11}= (e^A)_{22} = 1 + \dfrac{1}{1!} + \dfrac{1}{2!} + \dfrac{1}{3!} + \dots = e,\;\; (e^A)_{33}=1, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equet.png)

        and the remaining elements take zero values.

        Therefore,![ $$\displaystyle \begin{aligned} \exp (A)= \begin{bmatrix} e &amp; 0 &amp; 0 \\ 0 &amp; e &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equeu.png)
    2.  (2)The lower powers of the matrix are equal to![ $$\displaystyle \begin{aligned} A^0= \begin{bmatrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{bmatrix},\quad A^1= \begin{bmatrix} 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0 \end{bmatrix},\quad A^2= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equev.png)

        As is easy to see, *A* ³ = *O*, and all the higher natural powers of this matrix are equal to zero.

        Finally we obtain![ $$\displaystyle \begin{aligned} \exp (A)= \begin{bmatrix} 1 &amp; 1 &amp; 1/2 \\ 0 &amp; 1 &amp; 1 \\ 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equew.png)

1.  2.52*Solution.*

    1.  (1)

        By the mathematical induction method, it is easy to prove that ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq194_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq194_HTML.gif) for all integer non-negative *n*.

        According to the formula ([2.49](#480021_1_En_2_Chapter.xhtml_Equ51)), we have ![ $$e^A=\begin {bmatrix} \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} &amp; 0 &amp; \sum \limits _{k=1}^{\infty }\dfrac {k}{k!} \\ 0 &amp; \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} &amp; 0 \\ 0 &amp; 0 &amp; \sum \limits _{k=0}^{\infty }\dfrac {1}{k!} \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq195.png).

        The sums defining the diagonal elements converge to Euler’s number *e*. The sum ![ $$(e^A)_{13}=\sum \limits _{k=1}^{\infty }\dfrac {k}{k!}=\sum \limits _{k=1}^{\infty }\dfrac {1}{(k-1)!}=\sum \limits _{k=0}^{\infty }\dfrac {1}{k!}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq196.png) is also equal to *e*.

        Thus, write the answer:![ $$\displaystyle \begin{aligned} e^A= \begin{bmatrix} e &amp; 0 &amp; e \\ 0 &amp; e &amp; 0 \\ 0 &amp; 0 &amp; e \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equex.png)
    2.  (2)

        Having computed the arbitrary natural power of the matrix *A*, we obtain ![ $$A^n=\begin {bmatrix} 1 &amp; 0 &amp; n \\ n &amp; 1 &amp; n(n+1)/2 \\ 0 &amp; 0 &amp; 1 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq197.png).

        Calculation of the diagonal elements of the exponential and the element (*e* ^(*A*))[13] is performed similarly to item (1) of this problem.

        The element positioned at the intersection of the second row and the third column is defined by the sum ![ $$(e^A)_{23}=\sum \limits _{n=1}^{\infty }\dfrac {n(n+1)}{2n!}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq198.png). Transform this sum to the form![ $$\displaystyle \begin{aligned} \sum \limits _{n=1}^{\infty }\dfrac{(n+1)}{2(n-1)!}=\sum \limits _{n=1}^{\infty }\dfrac{(n-1)+2}{2(n-1)!}=\dfrac{1}{2}\sum \limits _{n=2}^{\infty }\dfrac{1}{(n-2)!}+\sum \limits _{n=1}^{\infty }\dfrac{2}{2(n-1)!}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equey.png)

        Therefore, ![ $$(e^A)_{23}=\dfrac {3}{2}e$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq199.png).

        As a result we obtain![ $$\displaystyle \begin{aligned} e^A= \begin{bmatrix} e &amp; 0 &amp; e \\ e &amp; e &amp; \dfrac{3}{2}e \\ 0 &amp; 0 &amp; e \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equez.png)

1.  2.53*Solution.*

    1.  (1)According to the formula ([2.53](#480021_1_En_2_Chapter.xhtml_Equ55)), we have![ $$\displaystyle \begin{aligned} \ln A = (A-I)-\dfrac{1}{2}(A-I)^2+\cdots , \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfa.png)or![ $$\displaystyle \begin{aligned} \ln \begin{bmatrix} 1 &amp; 0 &amp; 1\\ 0 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix}= \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix}- \dfrac{1}{2} \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix}^2+\dots = \begin{bmatrix} 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfb.png)
    2.  (2)After computing the lower powers of the matrix (*A* − *I*) we can write the general formula for (*A* − *I*)^(*n*), where ![ $$n\geqslant 1$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq200.png):![ $$\displaystyle \begin{aligned} (A-I)^n= \begin{bmatrix} 0 &amp; 0 &amp; \delta _{n1} \\ \delta _{n1} &amp; 0 &amp; \delta _{n1}+\delta _{n2} \\ 0 &amp; 0 &amp; 0 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfc.png)

        where *δ* [*ij*] is the Kronecker symbol.

    This implies that![ $$\displaystyle \begin{aligned} \ln \begin{bmatrix} 1 &amp; 0 &amp; 1\\ 1 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 1 \end{bmatrix} = \begin{bmatrix} 0 &amp; 0 &amp; 1 \\ 1 &amp; 0 &amp; \dfrac{1}{2} \\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfd.png)

1.  2.54

    *Hint.*

    Use the formula ([2.49](#480021_1_En_2_Chapter.xhtml_Equ51)) and apply the mathematical induction method.

1.  2.56

    *Answer:*

    A square matrix of size 3 × 3 after reducing it to the echelon form with the help of the elementary transformations can take one of the following forms:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; a &amp; b \\ 0 &amp; 1 &amp; c \\ 0 &amp; 0 &amp; 1 \end{bmatrix},\; \begin{bmatrix} 1 &amp; a &amp; b \\ 0 &amp; 1 &amp; c \\ 0 &amp; 0 &amp; 0 \end{bmatrix},\; \begin{bmatrix} 1 &amp; a &amp; b \\ 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 0 \end{bmatrix},\; \begin{bmatrix} 1 &amp; a &amp; b \\ 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfe.png)

    Here, by *a*, *b* and *c* are denoted the arbitrary real numbers.

1.  2.57*Answer:*

    1.  (1)

        addition the *j*-th row to the *i*-th row for *j* > *i*;

    2.  (2)

        addition the *j*-th column to the *i*-th column for *j* < *i*.

1.  2.58*Solution.*

    1.  (1)

        Perform the following elementary transformations: add to the second row the first one, subtract from the third row the doubled first one, then add to the third row the second row.

        We will obtain the matrix in the echelon form: ![ $$A\to \begin {bmatrix} 1 &amp; 2 &amp; -4 &amp; 3 &amp; -2 \\ 0 &amp; 5 &amp; -10 &amp; 1 &amp; 2 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 12 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq201.png), its rank is equal to rk *A* = 3.

    2.  (2)

        Subtract from the second row half of the first one, subtract from the fourth row two first rows, swap the second and the third rows, subtract from the fourth row the second one, swap the third and the fourth rows and, finally, subtract from the fourth row half of the third row.

        We obtain ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq202_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq202_HTML.gif), therefore, rk *A* = 3.

    3.  (3)

        Let us use the elementary transformation method. Subtract from the second row the quadruplicated first row, subtract from the third row the first one, subtract from the fourth row the doubled first row. Then, subtract from the third row the second one, multiplied by 5∕9\. Finally, subtract from the fourth row the second one, divided by 3.

        Then we obtain![ $$\displaystyle \begin{aligned}A=\begin{bmatrix} 1 &amp; 2 &amp; 1 &amp; 3\\ 0 &amp; -9 &amp; -9 &amp; -18\\ 0 &amp; 0 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equff.png)

        therefore, rk *A* = 2.

    4.  (4)

        Swap the first and the second rows, add to the third row the triplicated first row, add to the fifth row the doubled first row. Then, add to the third row the second one, multiplied by 11∕2\. Subtract from the fourth row the second one, multiplied by 5∕2\. Add to the fifth row the second one, multiplied by 5∕2\. Finally, subtract from the fifth row the third one, multiplied by 2∕3.

        After the said transformations we obtain ![../images/480021_1_En_2_Chapter/480021_1_En_2_IEq203_HTML.gif](images/480021_1_En_2_Chapter/480021_1_En_2_IEq203_HTML.gif), therefore, the rank of this matrix is equal to three.

    5.  (5)

        Perform the following elementary transformations: subtract from the second row the first row, multiplied by 1∕3\. Then, subtract from the third row the first one, multiplied by 1∕3\. And finally, subtract from the third row the quadruplicated second row.

        After that we obtain ![ $$A\to \begin {bmatrix} 3 &amp; 5 &amp; 7 \\ 0 &amp; 1/3 &amp; 2/3 \\ 0 &amp; 0 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq204.png), the rank of such a matrix is equal to two.

    6.  (6)

        The matrix is presented in the echelon form, and, as is easy to see, rk *A* = 3.

    7.  (7)

        Add to the second row the doubled first row, subtract from the third row the doubled first row, add to the third row the second row.

        Then we obtain![ $$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 &amp; -1 &amp; 2 &amp; 4 &amp; 3 \\ 0 &amp; -1 &amp; 9 &amp; 10 &amp; 12 \\ 0 &amp; 0 &amp; 9 &amp; 9 &amp; 8 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfg.png)

        and the rank of the matrix *A* is equal to three.

    8.  (8)

        Subtract from the second row the doubled first row, subtract from the third row the first one, multiplied by five. Then, subtract from the fourth row the first one, multiplied by seven. Subtract from the third row the doubled second one and swap the third and the fourth rows. Finally, subtract from the third row the doubled second row.

        After the said transformations we obtain![ $$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 &amp; 3 &amp; 5 &amp; -1 \\ 0 &amp; -7 &amp; 13 &amp; 6 \\ 0 &amp; 0 &amp; 0 &amp; -4 \\ 0 &amp; 0 &amp; 0 &amp; 0 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfh.png)

        therefore, rk *A* = 3.

1.  2.59

    *Solution.*

    Consider the minor of the first order ![ $$M_1^1=\beta -\gamma $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq205.png). If *β* ≠ *γ*, then the rank of the matrix Λ is no less than one.

    Then, consider the minor of the second order ![ $$M_{1,2}^{1,2}= \begin {vmatrix} \beta -\gamma &amp; 0 \\ \gamma -\alpha &amp; -\gamma \end {vmatrix}. $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq206.png) If the condition *γ* ≠ 0 is fulfilled, then ![ $$\mathrm {rk}\,\Lambda \geqslant 2$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq207.png).

    Finally, compute the bordering minors of the third order:![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3}= \begin{vmatrix} \beta - \gamma &amp; 0 &amp; \gamma \\ \gamma - \alpha &amp; -\gamma &amp; 0 \\ \alpha - \beta &amp; \beta &amp; -\alpha \end{vmatrix} = 0, \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfi.png)![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3}= \begin{vmatrix} \beta - \gamma &amp; 0 &amp; -\beta \\ \gamma - \alpha &amp; -\gamma &amp; \alpha \\ \alpha - \beta &amp; \beta &amp; 0 \end{vmatrix}=0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfj.png)

    Therefore, the maximum value that the rank of the matrix Λ can take is equal to two.

    Note that with the help of the Kronecker symbol (see page 4) the formula for the rank of this matrix can be written in the form rk  Λ = 2(1 − *δ* [*α*0] *δ* [*β*0] *δ* [*γ*0]).

1.  2.60*Solution.*

    1.  (a)Use the bordering minor method (see page 64):![ $$\displaystyle \begin{aligned} M_1^1 = 1\neq 0,\quad M_{1,2}^{1,2} = \begin{vmatrix} 1 &amp; \lambda \\ 1 &amp; 1 \end{vmatrix} = 1-\lambda . \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfk.png)Then, consider two cases.

        1.  (1)

            If *λ* = 1, then the matrix is equal to ![ $$\begin {bmatrix} 1 &amp; 1 &amp; 0\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1 \end {bmatrix} \to { }^{\substack {(2)-(1)\\ {}(2)\leftrightarrow (3)}} \begin {bmatrix} 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq208.png). It is clear that its rank is equal to two.

        2.  (2)If *λ* ≠ 1, then we compute the bordering minor of the third order (it is the only one):![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 &amp; \lambda &amp; 0\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; 1 \end{vmatrix} = 1-\lambda \neq 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfl.png)

        Therefore, the rank of the matrix is equal to![ $$\displaystyle \begin{aligned} \begin{cases} 2,\quad \text{if }\;\lambda = 1,\\ 3,\quad \text{if }\;\lambda \neq 1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfm.png)
    2.  (b)

        The lower minor ![ $$M_1^1 = 1-\lambda $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq209.png).

        Then, consider two cases.

        1.  (1)

            If *λ* = 1, then the matrix is equal to ![ $$\begin {bmatrix} 0 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 2 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq210.png), and its rank, as is easy to see, is equal to two.

        2.  (2)If *λ* ≠ 1, then we continue to compute the bordering minors:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1-\lambda &amp; 0 \\ 0 &amp; 2-\lambda \end{vmatrix} = (1-\lambda )(2-\lambda ). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfn.png)

        If *λ* = 2, we obtain the matrix ![ $$\begin {bmatrix} -1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq211.png), its rank is equal to two.

        If *λ* ≠ 2, then we need to compute the bordering minor ![ $$M_{1,2,3}^{1,2,3}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq212.png): ![ $$ M_{1,2,3}^{1,2,3}=(1-\lambda )(2-\lambda )(3-\lambda ) $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq213.png).

        In the case when *λ* = 3, the matrix is equal to ![ $$\begin {bmatrix} -2 &amp; 0 &amp; 0 \\ 0 &amp; -1 &amp; 0 \\ 0 &amp; 0 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq214.png), its rank is equal to two. Otherwise, the rank is equal to three.

        As a result, we form the answer:![ $$\displaystyle \begin{aligned} \begin{cases} 2,\quad \text{if }\lambda \in \{1,2,3\},\\ 3,\quad \text{otherwise}. \end{cases} \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfo.png)
    3.  (c)

        Since ![ $$M_1^1 = 1\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq215.png), then the rank of the matrix is no less than one.

        Then, consider the minors of the second order:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1 &amp; 2 \\ -1 &amp; 2-\lambda \end{vmatrix} = 4-\lambda . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfp.png)This minor is not equal to zero at *λ* ≠ 4\. For this case, consider the bordering minor of the third order:![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 &amp; 2 &amp; -3\\ -1 &amp; 2-\lambda &amp; 10\\ -1 &amp; 0 &amp; 3-\lambda \end{vmatrix} = \lambda ^2 - 4\lambda - 14\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfq.png)

        The determinant is equal to zero for ![ $$\lambda = 2\pm 3\sqrt {2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq216.png). For such values of *λ* the rank is equal to two; for other values the rank is equal to three.

        Now consider the case *λ* = 4.

        Then the non-zero minor of the second order:![ $$\displaystyle \begin{aligned} M_{2,3}^{1,2} = \begin{vmatrix} 2 &amp; -3 \\ 2-\lambda &amp; 10 \\ \end{vmatrix} = 14\neq 0 . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfr.png)

        Then, the rank is no less than two. The third order minor is the only one, but it is only equal to zero for ![ $$\lambda = 2\pm 3\sqrt {2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq217.png), as is shown above. Then, in this case the rank is equal to three.

        So, for ![ $$\lambda = 2\pm 3\sqrt {2}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq218.png) the rank of the matrix is equal to two, for other *λ* the rank of the matrix is equal to three.

    4.  (d)

        There exists ![ $$M_2^1 = 1 \neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq219.png), therefore, the rank of the matrix is no less than one.

        Then, consider the minors of the second order:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} -\lambda &amp; 1 \\ 0 &amp; 1-\lambda \end{vmatrix} = \lambda (\lambda -1). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfs.png)This minor is not equal to zero at *λ* ≠ 0 and for *λ* ≠ 1\. For this case, such for the minor of the third order:![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3}= \begin{vmatrix} -\lambda &amp; 1 &amp; 1\\ 0 &amp; 1-\lambda &amp; 1\\ 0 &amp; 0 &amp; 2-\lambda \end{vmatrix} = \lambda (\lambda -1)(2-\lambda ). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equft.png)

        *λ*(*λ* − 1)(2 − *λ*) ≠ 0 for *λ* ≠ 2 (since *λ* ≠ 1 and *λ* ≠ 0). In this case, the rank is equal to three.

        For *λ* = 2 the rank is equal to two.

        Assume that now *λ* = 0:![ $$\displaystyle \begin{gathered} \begin{bmatrix} 0 &amp; 1 &amp; 1\\ 0 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 2 \end{bmatrix}, \\ M_{2,3}^{2,3} = \begin{vmatrix} 1 &amp; 1 \\ 0 &amp; 2 \end{vmatrix} = 2\neq 0\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfu.png)Then, the rank is more than two.![ $$\displaystyle \begin{aligned} \begin{vmatrix} 0 &amp; 1 &amp; 1\\ 0 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 2 \end{vmatrix} = 0\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfv.png)

        Then, in this case the rank is equal to two.

        Now consider *λ* = 1:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1 &amp; 1 &amp; 1\\ 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 1 \end{bmatrix} . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfw.png)

        The rank is equal to two, because ![ $$M_{2,3}^{1,2}=\begin {vmatrix} 1 &amp; 1\\ 0 &amp; 1 \end {vmatrix} = 1\neq 0, $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq220.png) and the determinant of the matrix is equal to zero.

        Therefore, the rank is equal to two for *λ* ∈{0, 1, 2}, and is equal to three in other cases.

    5.  (e)

        The minor of the first order is ![ $$M_1^1 = 1\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq221.png), therefore, the rank of the matrix takes the value no less than one.

        Let us find the bordering minor of the second order:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1 &amp; -6 \\ -1 &amp; 2-\lambda \end{vmatrix} = -4-\lambda . \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfx.png)This minor is not equal to zero if *λ* ≠ − 4\. Let us find the minor of the third order for such values of *λ*:![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1 &amp; -6 &amp; -5\\ -1 &amp; 2-\lambda &amp; 5\\ -1 &amp; 6 &amp; 1-\lambda \end{vmatrix} = \lambda ^{2}+8\lambda +16\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfy.png)

        This expression may only be equal to zero for *λ* = −4. Therefore, in this case the rank is equal to three.

        Now consider the case when *λ* = −4.![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -6 &amp; -5\\ -1 &amp; 6 &amp; 5\\ -1 &amp; 6 &amp; 5 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equfz.png)

        The rank of the obtained matrix is equal to one.

        As a result, the rank is equal to one for *λ* = −4, and is equal to three for *λ* ≠ − 4.

    6.  (f)

        There exists ![ $$M_1^2 = 1\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq222.png), therefore, the rank is no less than one.

        Let us find the minors of the second order.![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 1-\lambda &amp; 2 \\ 1 &amp; 2-\lambda \end{vmatrix} = \lambda (\lambda -3). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equga.png)It is not equal to zero if *λ* ≠ 0 and *λ* ≠ 3\. Find for such values of the parameter *λ* the bordering minors of the third order.![ $$\displaystyle \begin{aligned} M_{1,2,3}^{1,2,3} = \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 \\ 1 &amp; 2-\lambda &amp; 0 \\ 0 &amp; 0 &amp; 3-\lambda \end{vmatrix} = \lambda (\lambda -3)(3-\lambda ). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgb.png)The third order minor is non-zero for all considered in this case *λ*. Let us find the minor of the fourth order (it is the only one):![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 2-\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 4-\lambda \end{vmatrix} = \lambda (\lambda -3)(3-\lambda )(4-\lambda ). \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgc.png)

        It is equal to zero only for *λ* = 4\. For this case, the rank is equal to three. For *λ* ≠ 4 the rank is equal to four.

        Then, consider the value *λ* = 0:![ $$\displaystyle \begin{gathered} M_{3,4}^{3,4} = \begin{vmatrix} 3 &amp; 0 \\ 0 &amp; 4 \end{vmatrix} = 12\neq 0 ,\\ M_{2,3,4}^{2,3,4} = \begin{vmatrix} 3 &amp; 0 &amp; 0 \\ 0 &amp; 3 &amp; 0 \\ 0 &amp; 0 &amp; 4 \end{vmatrix} = 24\neq 0 . \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgd.png)

        For *λ* = 0 the determinant of the initial matrix is equal to zero. Then, the rank is equal to three.

        For *λ* = 3:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 2 &amp; 0 &amp; 0 \\ 1 &amp; -1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equge.png)

        There is no minor of the third order that is not equal to zero. Therefore, the rank is equal to two.

        Finally we obtain the rank is equal to two for *λ* = 3, is equal to three for *λ* ∈{0, 4}, is equal to four in other cases.

    7.  (g)

        There exists ![ $$M_1^2\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq223.png), therefore, the rank is no less than one.

        Let us find the minors of the second order:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2}= \begin{vmatrix} 1-\lambda &amp; 2 \\ 1 &amp; 1+\lambda \end{vmatrix} = -(\lambda ^2+1)\neq 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgf.png)This minor is always other than zero. Consider the bordering minors of the third order:![ $$\displaystyle \begin{gathered} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda \end{vmatrix} = (2-\lambda )(-\lambda ^{2}-1) = 0 \mbox{ only for }\lambda = 2, \mbox{ but}\\ \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda \end{vmatrix} = (2+\lambda )(-\lambda ^{2}-1) = 0 \mbox{ only for }\lambda = -2\. \end{gathered} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgg.png)

        This is because the minors of the third order are not simultaneously equal to zero.

        Calculate the determinant of the initial matrix (in other words, find the minor of the fourth order):![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1-\lambda &amp; 2 &amp; 0 &amp; 0\\ 1 &amp; 1+\lambda &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2-\lambda &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 2+\lambda \end{vmatrix} = (2+\lambda )(2-\lambda )(-\lambda ^{2}-1). \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgh.png)

        For *λ* = ±2:

        (2 + *λ*)(2 − *λ*)(−*λ* ² − 1) = 0, therefore, the rank is equal to three.

        For other *λ* the rank is equal to four.

        So, the rank is equal to three for *λ* = ±2, and equal to four for *λ* ≠ ± 2.

    8.  (h)

        There exists ![ $$M_1^2\neq 0$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_IEq224.png), therefore, the rank is no less than one.

        Let us find the minors of the second order:![ $$\displaystyle \begin{aligned} M_{1,2}^{1,2} = \begin{vmatrix} 1+\lambda &amp; 2 \\ 1 &amp; 1 \end{vmatrix} = \lambda -1\neq 0 \text{ for }\lambda \neq 1\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgi.png)For this case, find the minors of the third order:![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3} = \begin{vmatrix} 1+\lambda &amp; 2 &amp; 4\\ 1 &amp; 1 &amp; 0\\ 0 &amp; 0 &amp; -1 \end{vmatrix} = -(\lambda -1)\neq 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgj.png)Then, the rank is greater than or equal to three. Calculate the determinant of the initial matrix:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1+\lambda &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 2+\lambda &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1 \end{vmatrix} = \lambda ^{2}-\lambda -12\. \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgk.png)

        The determinant is equal to zero for *λ* = 4 or − 3\. Hence, for such values of the parameter *λ* the rank is equal to three. In other cases the rank is equal to four.

        Now consider the case when *λ* = 1\. Let us find the minor of the second order:![ $$\displaystyle \begin{aligned} M_{2,3}^{2,3} = \begin{vmatrix} 1 &amp; 0 \\ 0 &amp; 3 \end{vmatrix} = 3\neq 0 . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgl.png)Calculate the minor of the third order:![ $$\displaystyle \begin{aligned} M_{1,2,4}^{1,2,3}= \begin{vmatrix} 2 &amp; 0 &amp; 4\\ 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; -1 \end{vmatrix} = 12\neq 0 . \end{aligned} $$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgm.png)Then, the rank of the matrix is no less than three. Now find the determinant of the initial matrix.![ $$\displaystyle \begin{aligned} \begin{vmatrix} 2 &amp; 2 &amp; 0 &amp; 4\\ 1 &amp; 1 &amp; 0 &amp; 0\\ 0 &amp; 0 &amp; 3 &amp; -1\\ 1 &amp; 0 &amp; 2 &amp; 1 \end{vmatrix} = -12\neq 0\. \end{aligned}$$ ](images/480021_1_En_2_Chapter/480021_1_En_2_Chapter_TeX_Equgn.png)

        This implies that in this case the rank is equal to four.

        So, the rank is equal to three for *λ* ∈{−3, 4}, and is equal to four in other cases.

    9.  (i)The size of the matrix is equal to (*n* + 1) × (*n* + 1). As is easy to see, for *λ* ∈{0, 1, …, *n*} the determinant of the matrix takes the value equal to zero. We should also note that in this case there exists a minor of the order *n*, other than zero. For example, for *λ* = 0:![../images/480021_1_En_2_Chapter/480021_1_En_2_Equgo_HTML.png](images/480021_1_En_2_Chapter/480021_1_En_2_Equgo_HTML.png)

        As is known, determinant of the upper triangular matrix is equal to the product of the diagonal terms of the matrix. Since the condition *λ* = 0 is fulfilled, then this product is not equal to zero. Therefore, the rank of the initial matrix in this case is equal to *n*. Yet, if the condition *λ* ∈{0, 1, …, *n*} is not fulfilled, then the rank of the initial matrix takes the value equal to *n* + 1.

    We obtain the final answer: the rank of the matrix is equal to *n* for *λ* ∈{0, 1, …, *n*}, and is equal to *n* + 1 for other values of *λ*.

Footnotes[1](#480021_1_En_2_Chapter.xhtml_Fn1_source)[2](#480021_1_En_2_Chapter.xhtml_Fn2_source)[3](#480021_1_En_2_Chapter.xhtml_Fn3_source)[4](#480021_1_En_2_Chapter.xhtml_Fn4_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_3](https://doi.org/10.1007/978-3-030-61541-3_3)

# 3. Systems of Linear Equations

Sergei Kurgalin^([1](#480021_1_En_3_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_3_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, RussiaThe system of *m* linear equations  with *n* unknowns is written as![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ1_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ1_HTML.png)(3.1)

Here, by *x* [1], *x* [2], …, *x* [*n*] are denoted unknown numbers, *a* [*ij*] and *b* [*i*] are prescribed numbers, also referred to as **coefficients** of the system of equations ([3.1](#480021_1_En_3_Chapter.xhtml_Equ1)). Variables *b* [*i*] are called **known terms** or right-hand sides of equations  .

**Solution of the system of equations** is such a collection of *n* numbers, which when *x* [1], *x* [2], …, *x* [*n*] are substituted into the system in place of the unknown, turns all the equations into identities. The solution is written as a vector [*x* [1], *x* [2], …, *x* [*n*]]^(*T*).

If *b* [*i*] = 0 for all *i* = 1, 2, …, *m*, then the system of equations is called **homogeneous** . If at least one of the known terms is *b* [*i*]≠0, then the system of equations is called **non-homogeneous** .

In case when *m* = *n*, the system of equations is called **square** , and when *m*≠*n*, the system is called **rectangular** .

A system of linear equations is called **consistent** , if it has at least one solution, and **inconsistent** , if there are no solutions [[65](#480021_1_En_3_Chapter.xhtml_CR65)].

If a consistent system has the only solution, it is called **determined** . If the consistent system has at least two different solutions, it is called **undetermined** .

A matrix![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ2_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ2_HTML.png)(3.2)consisting of coefficients of the unknown *a* [*ij*] is called a **system matrix** .A matrix![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ3_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ3_HTML.png)(3.3)into which a column of the constant terms *b* [*j*] is added is called an **augmented system matrix** .If the unknown and constant terms are written in the form of a column (of matrices of sizes *n* × 1 and *m* × 1, respectively):![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_{1}\\ x_{2}\\ \vdots\\ x_{n} \end{bmatrix},\quad B= \begin{bmatrix} b_{1}\\ b_{2}\\ \vdots\\ b_{m} \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ4.png)(3.4)then the system of equations ([3.1](#480021_1_En_3_Chapter.xhtml_Equ1)) can be presented in an abridged **matrix form** :![ $$\displaystyle \begin{aligned} A\cdot X = B.{} \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ5.png)(3.5)

## 3.1 Cramer’s Rule

Consider a square system  of *n* equations with *n* unknowns:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ6_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ6_HTML.png)(3.6)Theorem 3.1 (Cramer’s^([^(13)](#fn13)) Rule)

*If the determinant of the matrix A of the system* ([3.6](#480021_1_En_3_Chapter.xhtml_Equ6)) *is other than zero, then the system* ([3.6](#480021_1_En_3_Chapter.xhtml_Equ6)) *is* ***determined*** *, i.e. it has the* ***unique solution*** *. This solution can be computed by the formula*

![ $$\displaystyle \begin{aligned} x_i=\dfrac{\Delta_i}{\Delta},\;\; i=1,2,\dots ,n. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ7.png)(3.7)Here, Δ[*i*] is the determinant of the matrix obtained from the initial matrix *A* by replacement of the *i*-th column with a column of constant terms:![ $$\displaystyle \begin{aligned} \Delta_i=\left|\begin{array}{ccccccc} a_{11} &amp; \dots &amp; a_{1\; i-1} &amp; b_1 &amp; a_{1\; i+1} &amp; \dots &amp; a_{1n}\\ a_{21} &amp; \dots &amp; a_{2\; i-1} &amp; b_2 &amp; a_{2\; i+1} &amp; \dots &amp; a_{2n}\\ \vdots &amp; \ddots &amp; \vdots &amp; \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ a_{n1} &amp; \dots &amp; a_{n\; i-1} &amp; b_n &amp; a_{n\; i+1} &amp; \dots &amp; a_{nn}\\ \end{array}\right|. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ8.png)(3.8)

If Δ = 0 and at least one of the determinants Δ[*i*] is other than zero, then the system ([3.6](#480021_1_En_3_Chapter.xhtml_Equ6)) has no solutions (i.e. it is inconsistent).

If Δ = 0, but also Δ[*i*] = 0, then the system ([3.6](#480021_1_En_3_Chapter.xhtml_Equ6)) has infinitely many solutions (i.e. it is consistent but undetermined) or is inconsistent.

Example 3.1Solve the system:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x-6y &amp; = &amp; -8,\\ 5x+6y &amp; = &amp; 28.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ9.png)(3.9)For the given system we have![ $$\displaystyle \begin{aligned} \Delta = \left|\begin{array}{cc} 5 &amp; -6\\ 5 &amp; 6\\ \end{array}\right|=60,\; \Delta_x = \left|\begin{array}{cc} -8 &amp; -6\\ 28 &amp; 6\\ \end{array}\right|=120,\; \Delta_y = \left|\begin{array}{cc} 5 &amp; -8\\ 5 &amp; 28\\ \end{array}\right|=180\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ10.png)(3.10)Thus, according to Cramer’s rule![ $$\displaystyle \begin{aligned}x=\dfrac{\Delta_x}{\Delta}=\dfrac{120}{60}=2,\;\; y=\dfrac{\Delta_y}{\Delta}=\dfrac{180}{60}=3\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ11.png)(3.11)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq1.png)Example 3.2Solve the system of linear equations:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x- y+3z &amp; = &amp; 8,\\ x+ y-2z &amp; = &amp; 5,\\ 3x-2y+ z &amp; = &amp; 7.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ12.png)(3.12)SolutionCompute the determinants required to apply Cramer’s rule:![ $$\displaystyle \begin{aligned} \Delta = \left| \begin{array}{ccc} 2 &amp; -1 &amp; 3\\ 1 &amp; 1 &amp; -2\\ 3 &amp; -2 &amp; 1\\ \end{array} \right|= -14,\;\; \Delta_x = \left| \begin{array}{ccc} 8 &amp; -1 &amp; 3\\ 5 &amp; 1 &amp; -2\\ 7 &amp; -2 &amp; 1\\ \end{array} \right|= -56, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ13.png)(3.13)![ $$\displaystyle \begin{aligned} \Delta_y = \left| \begin{array}{ccc} 2 &amp; 8 &amp; 3\\ 1 &amp; 5 &amp; -2\\ 3 &amp; 7 &amp; 1\\ \end{array} \right|= -42,\;\; \Delta_z = \left| \begin{array}{ccc} 2 &amp; -1 &amp; 8\\ 1 &amp; 1 &amp; 5\\ 3 &amp; -2 &amp; 7\\ \end{array} \right|= -14\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ14.png)(3.14)Therefore![ $$\displaystyle \begin{aligned} x=\dfrac{\Delta_x}{\Delta}=4,\;\; y=\dfrac{\Delta_y}{\Delta}=3,\;\; z=\dfrac{\Delta_z}{\Delta}=1\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ15.png)(3.15)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq2.png)

## 3.2 Inverse Matrix Method

Consider the system of equations ([3.6](#480021_1_En_3_Chapter.xhtml_Equ6)). Write this system in the form *A* ⋅ *X* = *B* in accordance with ([3.5](#480021_1_En_3_Chapter.xhtml_Equ5)).

Let the matrix *A* have the inverse one *A* ^(−1). Multiply both sides of the equality *A* ⋅ *X* = *B* by *A* ^(−1) on the left:![ $$\displaystyle \begin{aligned} A^{-1}\cdot A \cdot X=A^{-1} \cdot B. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ16.png)(3.16)Transform the obtained matrix equation. Since the identities *A* ^(−1) ⋅ *A* ≡ *I* and *I* ⋅ *X* ≡ *X* are valid, the solution of the system *X* can be written in the form![ $$\displaystyle \begin{aligned} X = A^{-1}\cdot B. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ17.png)(3.17)

Therefore, if we find the inverse matrix  *A* ^(−1), then the solution of the system can be obtained as the product of the matrices *A* ^(−1) and *B*.

Example 3.3Solve the system of equations![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} -2x + 2y - 3z &amp; = &amp; -10,\\ 2x - y + 2z &amp; = &amp; 7,\\ 3x - y + 3z &amp; = &amp; 10\\ \end{array} \right.\end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ18.png)(3.18)by the inverse matrix method.SolutionThe matrix of the analysed system of equations *A* has the form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 2 &amp; -3\\ 2 &amp; -1 &amp; 2\\ 3 &amp; -1 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ19.png)(3.19)We find the inverse matrix using a cofactor matrix. The determinant of the matrix *A* is equal to![ $$\displaystyle \begin{aligned} \det A &amp;{}= -2 \begin{vmatrix} -1 &amp; 2\\ -1 &amp; 3 \end{vmatrix}- 2 \begin{vmatrix} 2 &amp; 2\\ 3 &amp; 3 \end{vmatrix}- 3 \begin{vmatrix} 2 &amp; -1\\ 3 &amp; -1 \end{vmatrix}\notag\\ &amp;{}=(-2)(-3+2)-2(6-6)-3(-2+3)=-1\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ20.png)(3.20)Calculate the cofactors:![ $$\displaystyle \begin{aligned} A_{11}=(-1)^{1+1} \begin{vmatrix} -1 &amp; 2\\ -1 &amp; 3 \end{vmatrix}=-1,\; A_{12}=(-1)^{1+2} \begin{vmatrix} 2 &amp; 2\\ 3 &amp; 3 \end{vmatrix}=0, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ21.png)(3.21)![ $$\displaystyle \begin{aligned} A_{13}=(-1)^{1+3} \begin{vmatrix} 2 &amp; -1\\ 3 &amp; -1 \end{vmatrix}=1,\; A_{21}=(-1)^{2+1} \begin{vmatrix} 2 &amp; -3\\ -1 &amp; 3 \end{vmatrix}=-3, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ22.png)(3.22)![ $$\displaystyle \begin{aligned} A_{22}=(-1)^{2+2} \begin{vmatrix} -2 &amp; -3\\ 3 &amp; 3 \end{vmatrix}=3,\; A_{23}=(-1)^{2+3} \begin{vmatrix} -2 &amp; 2\\ 3 &amp; -1 \end{vmatrix}=4, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ23.png)(3.23)![ $$\displaystyle \begin{aligned} A_{31}=(-1)^{3+1} \begin{vmatrix} 2 &amp; -3\\ -1 &amp; 2 \end{vmatrix}=1,\; A_{32}=(-1)^{3+2} \begin{vmatrix} -2 &amp; -3\\ 2 &amp; 2 \end{vmatrix}=-2, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ24.png)(3.24)![ $$\displaystyle \begin{aligned} A_{33}=(-1)^{3+3} \begin{vmatrix} -2 &amp; 2\\ 2 &amp; -1 \end{vmatrix}=-2\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ25.png)(3.25)Write the matrix formed by the cofactors:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -1 &amp; 0 &amp; 1\\ -3 &amp; 3 &amp; 4\\ 1 &amp; -2 &amp; -2 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ26.png)(3.26)As a result, the desired inverse matrix will have the form:![ $$\displaystyle \begin{aligned} A^{-1}= \dfrac{1}{(-1)} \begin{bmatrix} -1 &amp; -3 &amp; 1\\ 0 &amp; 3 &amp; -2\\ 1 &amp; 4 &amp; -2 \end{bmatrix}= \begin{bmatrix} 1 &amp; 3 &amp; -1\\ 0 &amp; -3 &amp; 2\\ -1 &amp; -4 &amp; 2 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ27.png)(3.27)Then, the solution of the system will be found using the matrix multiplication operation:![ $$\displaystyle \begin{aligned} \begin{bmatrix} x \\ y \\ z \end{bmatrix}= \begin{bmatrix} 1 &amp; 3 &amp; -1\\ 0 &amp; -3 &amp; 2\\ -1 &amp; -4 &amp; 2 \end{bmatrix} \begin{bmatrix} -10 \\ 7 \\ 10 \end{bmatrix}= \begin{bmatrix} -10+21-10\\ 0-21+20\\ 10-28+20 \end{bmatrix}= \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ28.png)(3.28)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq3.png)

## 3.3 Gaussian Elimination

The use of the notion of matrix rank allows obtaining the criterion of consistency of the system of linear equations.

Consider the system:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ29_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ29_HTML.png)(3.29)The augmented matrix  of the system of size *m* × (*n* + 1) has the form:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ30_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ30_HTML.png)(3.30)

The consistency criterion for the system of linear algebraic equations is the Kronecker–Capelli^([^(14)](#fn14)) theorem  (also referred to as the theorem of Rouché^([^(15)](#fn15))–Capelli  ) [[64](#480021_1_En_3_Chapter.xhtml_CR64)].

Theorem 3.2 (Kronecker–Capelli Theorem)

*A system of linear algebraic equations* ([3.29](#480021_1_En_3_Chapter.xhtml_Equ29)) *is consistent if and only if the rank of the basic matrix A equals to the rank of the augmented one, i.e.* rk *A *= rk *B *=* r.*

If *r* = *n*, then we obtain a square matrix with a non-zero determinant. Its solution exists and it is unique.

If *r* < *n* and the system is consistent, then there exists an infinite set of solutions.

If rk *B* > rk *A*, then the system is inconsistent.

In what follows, by **zero equations** we will understand the equations of the form 0 ⋅ *x* [1] + 0 ⋅ *x* [2] + ⋯ + 0 ⋅ *x* [*n*] = 0.

**Elementary transformations** of the system of linear equations are:

1.  1.

    interchange (swap) of any two equations;

2.  2.

    multiplying the equation by any non-zero number;

3.  3.

    adding to the equation another one multiplied by an arbitrary number;

4.  4.

    dropping the zero equations.

Gaussian^([^(16)](#fn16)) method  or **Gaussian elimination** consists in transformation of the augmented matrix *B* with the help of the elementary transformations to the echelon form. Such transformations are aimed at obtaining a system of the form:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ31_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ31_HTML.png)(3.31)Note that for bringing the system of equations to the said form we may need to change the numbering of the variables.The system ([3.31](#480021_1_En_3_Chapter.xhtml_Equ31)) may contain less equations than the initial one due to dropping of the zero equations of the form:![ $$\displaystyle \begin{aligned} 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_n = 0\. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ32.png)(3.32)If the transformations result in the equation![ $$\displaystyle \begin{aligned} 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_n = d \ne 0, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ33.png)(3.33)then the system is inconsistent.It is obvious that the minor ![ $$M_{1, 2, \dots , r}^{1, 2, \dots , r}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq4.png) is a basic minor, assuming that *x* [*r*+1], …, *x* [*n*] are free unknowns, to which we can assign arbitrary values:![ $$\displaystyle \begin{aligned} x_{r+1}=C_1,\;\dots,\; x_n=C_{n-r}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ34.png)(3.34)

Rearrange these variables to the right side; then the obtained system necessarily has a solution relative to the unknowns *x* [1], *x* [2], …, *x* [*r*].

From the last equation we find *x* [*r*], from the last but one we find *x* [*r*−1], etc.

Note

Gaussian method is sometimes referred to as **method of successive elimination of unknowns** .

Example 3.4Solve the system of equations by Gaussian method:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ35_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ35_HTML.png)(3.35)SolutionWrite the augmented matrix:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 3 &amp; -1 &amp; -2 &amp; 0 &amp; | &amp; 1\\ 2 &amp; 1 &amp; -2 &amp; -1 &amp; | &amp; 4\\ 1 &amp; 3 &amp; -2 &amp; -2 &amp; | &amp; 7 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ36.png)(3.36)Bring the obtained matrix to a triangular form. For this, subtract from the second row the triplicated first row, from the third row—the doubled first one, and from the fourth row—the first one:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ37.png)(3.37)In the next step, subtract from the third and the fourth rows the second one. The first and the second rows remain unchanged:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 0 &amp; 1 &amp; | &amp; -3\\ 0 &amp; 5 &amp; -2 &amp; -3 &amp; | &amp; 10\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ38.png)(3.38)It is clear that the ranks of the basic and the augmented matrices are equal to two. The system is consistent and undetermined. As free variables, take *x* [1] and *x* [3]. Let *x* [1] = *C* [1], and *x* [3] = *C* [2]. Then we have![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} -2\cdot x_2+ x_4 &amp; = &amp; -3-C_1,\\ 5\cdot x_2-3\cdot x_4 &amp; = &amp; 10+2\cdot C_2.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ39.png)(3.39)We are solving this system relative to the variables *x* [2] and *x* [4]:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x_2 &amp; = &amp; -1+3 \cdot C_1-2 \cdot C_2,\\ x_4 &amp; = &amp; -5+5 \cdot C_1-4 \cdot C_2.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ40.png)(3.40)We write the final answer in the form:![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} C_1 \\ -1+3C_1-2C_2 \\ C_2 \\ -5+5C_1-4C_2 \end{bmatrix}= \begin{bmatrix} 0 \\ -1 \\ 0 \\ -5 \end{bmatrix}+ C_1 \begin{bmatrix} 1 \\ 3 \\ 0 \\ 5 \\ \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ -2 \\ 1 \\ -4 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ41.png)(3.41)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq5.png)Example 3.5Solve the matrix equation relative to the unknown matrix *Y* :![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} Y \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}.{} \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ42.png)(3.42)

Note the degeneracy of one of the multipliers, namely the matrix ![ $$\begin {bmatrix}1 &amp; 3 \\ 1 &amp; 3\end {bmatrix}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq6.png).

Solution

Note that the degeneracy of the matrix ![ $$\begin {bmatrix}1 &amp; 3 \\ 1 &amp; 3\end {bmatrix}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq7.png) does not allow us to use the equation solving method with the help of the inverse matrix. In this case, reduce the problem to the system of linear equations.

Denote the elements of the matrix *Y*  by *y* [1], *y* [2], *y* [3] and *y* [4]:![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} y_1 &amp; y_2 \\ y_3 &amp; y_4 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ43.png)(3.43)Successively expand the product of the matrices:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} &amp;\begin{bmatrix} y_1 &amp; y_2 \\ y_3 &amp; y_4 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}= \begin{bmatrix} y_1-y_3 &amp; y_2-y_4 \\ -y_1+2y_3 &amp; -y_2+2y_4 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}{}\notag\\{}= &amp; \begin{bmatrix} y_1+y_2-y_3-y_4 &amp; 3y_1+3y_2-3y_3-3y_4 \\ -y_1-y_2+2y_3+2y_4 &amp; -3y_1-3y_2+6y_3+6y_4 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ44.png)(3.44)

The obtained matrix is equal to ![ $$\begin {bmatrix}-2 &amp; -6 \\ 3 &amp; 9\end {bmatrix}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq8.png).

Equating the respective elements of the matrices, we obtain a non-homogeneous system of linear equations relative to the unknowns *y* [1], *y* [2], *y* [3] and *y* [4]:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + y_2 - y_3 - y_4 &amp; = &amp; -2,\\ 3y_1 + 3y_2 - 3y_3 - 3y_4 &amp; = &amp; -6,\\ -y_1 - y_2 + 2y_3 + 2y_4 &amp; = &amp; 3,\\ -3y_1 - 3y_2 + 6y_3 + 6y_4 &amp; = &amp; 9.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ45.png)(3.45)Write the augmented matrix of this system:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 3 &amp; 3 &amp; -3 &amp; -3 &amp; | &amp; -6 \\ -1 &amp; -1 &amp; 2 &amp; 2 &amp; | &amp; 3 \\ -3 &amp; -3 &amp; 6 &amp; 6 &amp; | &amp; 9 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ46.png)(3.46)Subtract from the second row the first row, multiplied by 3; then, subtract from the fourth row the third row, multiplied by 3:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \\ -1 &amp; -1 &amp; 2 &amp; 2 &amp; | &amp; 3 \\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; | &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ47.png)(3.47)Then, add to the third row the first row. The zero rows do not influence the solution, this is why we obtain the following equivalent matrix:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -1 &amp; -1 &amp; | &amp; -2 \\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ48.png)(3.48)It corresponds to the system of equations with four unknowns![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + y_2 - y_3 - y_4 &amp; = &amp; -2,\\ y_3 + y_4 &amp; = &amp; 1\. \end{array} \right.{.}{} \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ49.png)(3.49)

The ranks of the basic and augmented matrices are equal to two. Therefore, we conclude that the system ([3.49](#480021_1_En_3_Chapter.xhtml_Equ49)) is consistent and undetermined.

As the independent variables, select, for example *y* [2] and *y* [4]:![ $$\displaystyle \begin{aligned} y_2=C_1,\quad y_4=C_2,\;\text{ where } C_1,C_2\in\mathbb{R}. {} \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ50.png)(3.50)Having substituted ([3.50](#480021_1_En_3_Chapter.xhtml_Equ50)) into the system ([3.49](#480021_1_En_3_Chapter.xhtml_Equ49)), we obtain![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 + C_1 - y_3 - C_2 &amp; = &amp; -2,\\ y_3 + C_2 &amp; = &amp; 1, \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ51.png)(3.51)or![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} y_1 &amp; = &amp; -1-C_1,\\ y_3 &amp; = &amp; 1-C_2\. \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ52.png)(3.52)Write the coefficients *y* [1]–*y* [4] in the form of a column:![ $$\displaystyle \begin{aligned} \begin{bmatrix} y_1 \\ y_2 \\ y_3 \\ y_4 \end{bmatrix}= \begin{bmatrix} -1 \\ 0 \\ 1 \\ 0 \end{bmatrix}+ C_1 \begin{bmatrix} -1 \\ 1 \\ 0 \\ 0 \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ 0 \\ -1 \\ 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ53.png)(3.53)As a result, the matrix *Y*  is equal to![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} -1-C_1 &amp; C_1 \\ 1-C_2 &amp; C_2 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ54.png)(3.54)where *C* [1], *C* [2] are arbitrary real numbers.

Thus, the matrix equation ([3.42](#480021_1_En_3_Chapter.xhtml_Equ42)) has the infinite set of solutions, depending on two real parameters.

**Check**

By direct substitution of the obtain matrix into ([3.42](#480021_1_En_3_Chapter.xhtml_Equ42)) it is easy to check that *Y*  is determined correctly:![ $$\displaystyle \begin{aligned} &amp;\begin{bmatrix} 1 &amp; -1 \\ -1 &amp; 2 \end{bmatrix} \begin{bmatrix} -1-C_1 &amp; C_1 \\ 1-C_2 &amp; C_2 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}\\ &amp;\quad = \begin{bmatrix} -2-C_1+C_2 &amp; C_1-C_2 \\ 3+C_1-2C_2 &amp; -C_1+2C_2 \end{bmatrix} \begin{bmatrix} 1 &amp; 3 \\ 1 &amp; 3 \end{bmatrix}= \begin{bmatrix} -2 &amp; -6 \\ 3 &amp; 9 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equb.png)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq9.png)

Assume that *A* and *B* are arbitrary matrices with sizes *m* × *n* and *n* × *p*, respectively. Estimate of the rank of the product of the matrices *A* and *B* is provided by the following theorem.

Theorem 3.3*The rank of the matrix product satisfies the inequality*![ $$\displaystyle \begin{aligned} \mathrm{rk}\,AB\leqslant \min(\mathrm{rk}\,A,\mathrm{rk}\,B). \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ55.png)(3.55)

In other words, the rank cannot increase when the matrices are multiplied [[63](#480021_1_En_3_Chapter.xhtml_CR63), [64](#480021_1_En_3_Chapter.xhtml_CR64)].

There exist many various methods of solving system of linear equations.

Gaussian method is one of the most frequently used.

Consider realization in Python  of Gaussian method of solving system of linear equations (Listing 3.1).

For definiteness, we will form the solutions for the systems where the number of equations and unknowns coincides, but the provided algorithm can easily be transformed for the systems with an arbitrary relation between equations and unknowns.

*Listing 3.1*

1 import math

2 

3 

4 def gaussian_elimination(A, B):

5  m = len(A)

6  n = len(A[0])

7 

8  if len(B) != m:

9  raise ValueError

10 

11  C = [[A[i][j] if j != n else B[i] \

12  for j in range(n+1)] for i in range(m)]

13 

14  # Forward elimination

15  for r in range(min(n, m)):

16  max_row_pos = r

17 

18  # Pivoting strategy

19  for i in range(r + 1, m):

20  if abs(C[i][r]) > \

21  abs(C[max_row_pos][r]):

22  max_row_pos = i

23 

24  C[r], C[max_row_pos] = \

25  C[max_row_pos], C[r]

26 

27  if math.isclose(C[r][r], 0):

28  continue

29 

30  for i in range(r + 1, m):

31  factor = C[i][r] / C[r][r]

32 

33  for j in range(r, n + 1):

34  C[i][j] -= factor * C[r][j]

35 

36  # Back substitution

37  answer = [0] * n

38 

39  for i in range(min(n - 1, m - 1), -1, -1):

40  s = 0.0

41 

42  for j in range(i + 1, n):

43  s += C[i][j] * answer[j]

44 

45  if not math.isclose(C[i][i], 0):

46  answer[i] = (C[i][n] - s) / C[i][i]

47  elif not math.isclose(C[i][n] - s, 0):

48  return None

49 

50  for i in range(n, m):

51  s = 0.0

52 

53  for j in range(n):

54  s += C[i][j] * answer[j]

55 

56  if not math.isclose(C[i][n] - s, 0):

57  return None

58 

59  return answer

Two parameters arrive at the input of the given function: the coefficient matrix with the unknowns in the system of equations A and the right side matrix B.

The realization of the function consists of three main steps. In the first step, the matrix C is constructed, which is obtained by attributing the matrix B to the initial matrix A on the right.

Then, the so-called forward pass is performed with the purpose of bringing the matrix to the echelon form (that is to the form when each successive row, viewed from left to right, contains more zeroes than the previous one). This procedure is performed by applying to the matrix C of a series of elementary transformations by the following algorithm: successively, starting from the first one, all columns are scanned. Among the elements of the current column, the one with the greatest module is found, referred to as the **basic** or **pivot** . Then, from each row, a row is subtracted that contains the pivot and is multiplied by the coefficient equal to the relation of the row element in the considered column to the pivot. Thus, all the elements in the column, except the pivot, become equal to zero. The process is performed until the matrix has a row left that contains only two variables: one coefficient of the unknown and one value in the right side.

In the third step, the “backward pass”  is performed. The values of all unknowns are consequently expressed in terms of the already found variables. So, the unique solution is obtained or it is determined that there are no solutions or the the set of solutions is infinite. The backward pass starts from the row containing the minimum number of non-zero coefficients, and continues until all the unknowns are expressed in terms of the already known ones, or until it is established that there is no unique solution.

The asymptotic complexity of Gaussian elimination  , due to triple loop nesting by the variables r, i, j, is equal to *O*(*n* ³), where *n* is the number of equations in the system.

Let us give an example (see Listing 3.2) of using the function

gaussian_elimination( A, B) for solving the system of equations whose matrix of size 100 × 100 has unities on the secondary diagonal and other elements equal to zero. The column *B* is equal to [1, 2, 3, 4, …, 100].

*Listing 3.2*

1 size = 100

2 

3 A = [[0 for j in range(size)] \

4  for i in range(size)]

5 B = [0 for i in range(size)]

6 

7 for i in range(size):

8  for j in range(size):

9  A[i][j] = 1 if j == size - i - 1 else 0

10 

11 for i in range(size):

12  B[i] = float(i)

13 

14 print(gaussian_elimination(A, B))

## 3.4 Fundamental System of Solutions of Homogeneous Systems

Consider a homogeneous system of equations that has the form![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ56_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ56_HTML.png)(3.56)where *m* is the number of equations, *n* is the number of unknowns.This system can be written in a matrix form:![ $$\displaystyle \begin{aligned} A\cdot X=0, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ57.png)(3.57)where *A* is the system matrix, and by *X* is denoted the column formed by the variables:![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} x_1\\ x_2\\ \vdots\\ x_n \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ58.png)(3.58)

This system necessarily has the solution *X* = [0, 0, …, 0]^(*T*), which is called **trivial** .

Our purpose is to find all non-trivial solutions, if any.

Theorem 3.4

*Let the matrix A of a homogeneous system of equations have the size m *×* n and the rank r. If r *=* n, then the system has only a trivial solution. If r *<* n, then there exist exactly n *−* r linearly independent solutions, referred to as* ***fundamental system of solutions*** .

Suppose that we have found the basic minor and it is located in the upper left corner (otherwise, the order of variables and equations may be changed). Let us keep only those equations whose coefficients are included into the basic minor, that is from the first to the *r*-th. The unknowns from number *r* + 1 to number *n* are referred to as **free** and rearranged to the right side of the equations:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ59_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ59_HTML.png)(3.59)Let us introduce for consideration a square matrix![ $$\displaystyle \begin{aligned} C= \begin{bmatrix} a_{11} &amp; \dots &amp; a_{1r}\\ \vdots &amp; \ddots &amp; \vdots\\ a_{r1} &amp; \dots &amp; a_{rr} \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ60.png)(3.60)and, according to the property of a basic minor, the following inequality ![ $$\det C \ne 0$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq10.png) is valid.Denote![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} x_1\\ x_2\\ \vdots\\ x_r\\ \end{bmatrix} \in\mathbb{R}^r,\quad Z= \begin{bmatrix} x_{r+1}\\ x_{r+2}\\ \vdots\\ x_n\\ \end{bmatrix} \in\mathbb{R}^{n-r}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ61.png)(3.61)Then, select *n* − *r* linearly independent vectors *Z* [1], *Z* [2], …, *Z* [*n*−*r*]. Usually, collections are taken that form the so-called **canonical basis** in ![ $$\mathbb R^{n-r}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq11.png):![ $$\displaystyle \begin{aligned} Z_1= \begin{bmatrix} 1\\ 0\\ 0\\ \vdots\\ 0 \end{bmatrix},\quad Z_2= \begin{bmatrix} 0\\ 1\\ 0\\ \vdots\\ 0 \end{bmatrix},\quad \dots,\quad Z_{n-r}= \begin{bmatrix} 0\\ 0\\ 0\\ \vdots\\ 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ62.png)(3.62)

Let us call *F* [1] the vector in the right side of the equation for the given *Z* [1], …, *F* [*n*−*r*]—for *Z* [*n*−*r*].

In this case, we have the systems of equations in a matrix form:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ63_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ63_HTML.png)(3.63)According to Cramer’s rule, the solutions *Y* [1], *Y* [2], …, *Y* [*n*−*r*] are uniquely determined. Then the full solution of the system will consist of the vectors:![ $$\displaystyle \begin{aligned} X_1= \left( \begin{array}{c} Y_1\\ Z_1\\ \end{array} \right),\dots, \; X_{n-r}= \left( \begin{array}{c} Y_{n-r}\\ Z_{n-r}\\ \end{array} \right), \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ64.png)(3.64)that are linearly independent, since *Z* [1], …, *Z* [*n*−*r*] are linearly independent.

The set of the solutions *X* [1], *X* [2], …, *X* [*n*−*r*] represents the **fundamental system of solutions (FSS)** .

If the free unknown is the only one in the system, then we assign a value to it equal to one. If there are no free unknowns, i.e. *r* = *n*, then such a system has only a trivial solution and therefore there are no fundamental solutions.

We will denote the general solution of the homogeneous system  by *X* [gen.]:![ $$\displaystyle \begin{aligned} X_{\text{gen.}}=C_1X_1+C_2X_2+\dots +C_{n-r}X_{n-r}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ65.png)(3.65)where *C* [1], *C* [2], …, *C* [*n*−*r*] are arbitrary constants.Example 3.6Find the fundamental system of solutions for the homogeneous system of equations![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1-4x_2+ 5x_3+ 3x_4 &amp; = &amp; 0, \\ 3x_1-6x_2+ 4x_3+ 2x_4 &amp; = &amp; 0, \\ 4x_1-8x_2+17x_3+11x_4 &amp; = &amp; 0\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ66.png)(3.66)SolutionFind the rank of the matrix of the given system![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; -4 &amp; 5 &amp; 3\\ 3 &amp; -6 &amp; 4 &amp; 2\\ 4 &amp; -8 &amp; 17 &amp; 11\\ \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ67.png)(3.67)by bringing it to the upper triangular form.Subtract from the third row the second one. As a result we obtain![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; -4 &amp; 5 &amp; 3\\ 3 &amp; -6 &amp; 4 &amp; 2\\ 1 &amp; -2 &amp; 13 &amp; 9\\ \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ68.png)(3.68)permute the first and the third rows:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 13 &amp; 9\\ 3 &amp; -6 &amp; 4 &amp; 2\\ 2 &amp; -4 &amp; 5 &amp; 3\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ69.png)(3.69)Subtract from the second row the first row multiplied by 3, and from the third row—the doubled first row. We have![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 13 &amp; 9\\ 0 &amp; 0 &amp; -35 &amp; -25\\ 0 &amp; 0 &amp; -21 &amp; -15\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ70.png)(3.70)Divide the second row by (−5), and the third one by (−3):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 13 &amp; 9\\ 0 &amp; 0 &amp; 7 &amp; 5\\ 0 &amp; 0 &amp; 7 &amp; 5\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ71.png)(3.71)Subtract from the third row the second one:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 13 &amp; 9\\ 0 &amp; 0 &amp; 7 &amp; 5\\ 0 &amp; 0 &amp; 0 &amp; 0\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ72.png)(3.72)

From this we see that the rank of this matrix is equal to two.

As a basic non-zero minor, take, for example, the minor ![ $$M_{3,4}^{1,2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq12.png) of the initial matrix:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 5 &amp; 3\\ 4 &amp; 2 \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ73.png)(3.73)Then, use the first two equations, whose coefficients are included into the basic minor. Rearrange to the right side of the equations the summands that are not included into the basic minor. We obtain![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 &amp; = &amp; 4x_2-2x_1, \\ 4x_3+2x_4 &amp; = &amp; 6x_2-3x_1\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ74.png)(3.74)Set two different values to the free unknowns *x* [1] and *x* [2]. The first case:![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}= \begin{bmatrix} 1 \\ 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ75.png)(3.75)Substituting these values into the system, we obtain![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 &amp; = &amp; -2, \\ 4x_3+2x_4 &amp; = &amp; -3\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ76.png)(3.76)

Solution of this system: ![ $$x_3 =- \dfrac {5}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq13.png) and ![ $$x_4 = \dfrac {7}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq14.png).

The second case:![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \\ \end{bmatrix}= \begin{bmatrix} 0 \\ 1 \\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ77.png)(3.77)Similarly to the first case, we obtain![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 5x_3+3x_4 &amp; = &amp; 4, \\ 4x_3+2x_4 &amp; = &amp; 6\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ78.png)(3.78)

While *x* [3] = 5 and *x* [4] = −7.

For the fundamental system of solutions we finally have![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}\in \left\{ \begin{bmatrix} 1 \\ 0 \\ -5/2 \\ 7/2 \end{bmatrix}, \begin{bmatrix} 0 \\ 1 \\ 5 \\ -7 \end{bmatrix} \right\}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ79.png)(3.79)The general solution of this homogeneous system may be written as![ $$\displaystyle \begin{aligned} X_{\text{gen.}}=C_1 \begin{bmatrix} 2 \\ 0 \\ -5 \\ 7 \end{bmatrix}+ C_2 \begin{bmatrix} 0 \\ 1 \\ 5 \\ -7 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ80.png)(3.80)where *C* [1] and *C* [2] are arbitrary numbers. ![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq15.png)

## 3.5 General Solution of the Non-homogeneous System of Equations

Consider a non-homogeneous system of equations:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equ81_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equ81_HTML.png)(3.81)Theorem 3.5*Let X* [*gen.*] *be the general solution of the homogeneous system, when all the values b* [*i*] *are replaced with zeroes, and X* [*spec.*] *is the particular solution of the non-homogeneous system. Then, X, the general solution of the non-homogeneous system, is equal to*![ $$\displaystyle \begin{aligned} X = X_{\mathit{\text{gen.}}}+X_{\mathit{\text{spec.}}}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ82.png)(3.82)Example 3.7Solve the system:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2-x_3-3x_4 &amp; = &amp; 2, \\ 4x_1+x_3-7x_4 &amp; = &amp; 3, \\ 2x_2-3x_3+x_4 &amp; = &amp; 1, \\ 2x_1+3x_2-4x_3-2x_4 &amp; = &amp; 3\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ83.png)(3.83)SolutionWrite the augmented system matrix:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 4 &amp; 0 &amp; 1 &amp; -7 &amp; | &amp; 3\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ 2 &amp; 3 &amp; -4 &amp; -2 &amp; | &amp; 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ84.png)(3.84)Find the rank of this matrix, for which purpose subtract from the second row the doubled first row, and from the fourth row—the first row:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 0 &amp; -2 &amp; 3 &amp; -1 &amp; | &amp; -1\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ 0 &amp; 2 &amp; -3 &amp; 1 &amp; | &amp; 1\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ85.png)(3.85)One can see that the last three rows are proportional to each other, and it is enough to keep one of them:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 2 &amp; 1 &amp; -1 &amp; -3 &amp; | &amp; 2\\ 0 &amp; -2 &amp; 3 &amp; -1 &amp; | &amp; -1\\ \end{bmatrix}.{} \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ86.png)(3.86)The rank of the basic and the augmented matrices is equal to two, therefore, the system is consistent. Find the general solution of the homogeneous system, for which purpose rearrange *x* [3] and *x* [4] to the right side of the equations. We obtain![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; x_3+3x_4, \\ -2x_2 &amp; = &amp; -3x_3+ x_4\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ87.png)(3.87)Select the following values for the independent variables:![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} 1 \\ 0 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ88.png)(3.88)in such a case, we obtain the system![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} 2x_1+x_2 &amp; = &amp; 1,\\ -2x_2 &amp; = &amp; -3,\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ89.png)(3.89)whence ![ $$x_2=\dfrac {3}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq16.png), ![ $$x_1=-\dfrac {1}{4}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq17.png).Now, selecting the values![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_3 \\ x_4 \end{bmatrix}= \begin{bmatrix} 0 \\ 1 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ90.png)(3.90)we obtain the system![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; 3,\\ -2x_2 &amp; = &amp; 1,\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ91.png)(3.91)whose solution is ![ $$x_2=-\dfrac {1}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq18.png) and ![ $$x_1=\dfrac {7}{4}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq19.png).Therefore, the general solution of the homogeneous system has the form:![ $$\displaystyle \begin{aligned} X_{\text{gen.}}= C_1 \begin{bmatrix} -\dfrac{1}{4} \\ {} \dfrac{3}{2} \\ 1 \\ 0 \end{bmatrix}+ C_2 \begin{bmatrix} \dfrac{7}{4} \\ {} -\dfrac{1}{2} \\ 0 \\ 1 \end{bmatrix}, \text{ where } C_1,C_2\in\mathbb{R}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ92.png)(3.92)If we introduce for consideration new constants ![ $$C^{\prime }_1=C_1/4$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq20.png), ![ $$C^{\prime }_2=C_2/4$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq21.png), then *X* [gen.] will be written in the form, free from fractions:![ $$\displaystyle \begin{aligned} X_{\text{gen.}}= C^{\prime}_1 \begin{bmatrix} -1 \\ 6 \\ 4 \\ 0 \end{bmatrix}+ C^{\prime}_2 \begin{bmatrix} 7 \\ -2 \\ 0 \\ 4 \end{bmatrix}, \text{ where } C^{\prime}_1,C^{\prime}_2\in\mathbb{R}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ93.png)(3.93)In order to find the particular solution, return to the augmented matrix ([3.86](#480021_1_En_3_Chapter.xhtml_Equ86)). The equations for computation of *X* [spec.] have the form:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 2x_1+x_2 &amp; = &amp; x_3+3x_4+2, \\ -2x_2 &amp; = &amp; -3x_3+ x_4-1\. \\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ94.png)(3.94)Assuming that the values of the independent variables are equal to zero, we find ![ $$x_1=\dfrac {3}{4}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq22.png), ![ $$x_2=\dfrac {1}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq23.png), and![ $$\displaystyle \begin{aligned} X_{\text{spec.}} = \begin{bmatrix} \dfrac{3}{4} \\ \dfrac{1}{2} \\ 0 \\ 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ95.png)(3.95)As a result, the general solution of the non-homogeneous system is equal to![ $$\displaystyle \begin{aligned} X = X_{\text{gen.}}+X_{\text{spec.}} = C^{\prime}_1 \begin{bmatrix} -1 \\ 6 \\ 4 \\ 0 \end{bmatrix}+ C^{\prime}_2 \begin{bmatrix} 7 \\ -2 \\ 0 \\ 4 \end{bmatrix}+ \dfrac{1}{4} \begin{bmatrix} 3 \\ 2 \\ 0 \\ 0 \end{bmatrix}, \text{ where } C^{\prime}_1,C^{\prime}_2\in\mathbb{R}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ96.png)(3.96)![ $$\square $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq24.png)Review Questions

1.  1.

    Define solution of a system of linear equations.

2.  2.

    What system of equations is called consistent? inconsistent?

3.  3.

    When is the system of equations definite? indefinite?

4.  4.

    Explain how an augmented matrix of a system of linear equations constructed.

5.  5.

    Describe the methods of solving the systems of linear equations: Gaussian method, inverse matrix method, Cramer’s method.

6.  6.

    What is the complexity of the Gaussian method?

7.  7.

    What solution does any homogeneous system of linear equations have?

8.  8.

    Define the fundamental system of solutions.

9.  9.

    How is the general solution of a non-homogeneous system computed?

Problems

1.  3.1.

    In order to expand a computer laboratory, its chief is planning to purchase 9 workstations and 7 notebooks. If 14 workstations and 9 notebooks are ordered, the cost of the purchase will grow by 1.5 times. Find how many times the workstation is more expensive than the notebook.

2.  3.2.Solve the system of linear equations using Cramer’s rule:![ $$\displaystyle \begin{aligned} {(a)}\left\{ \begin{array}{rcl} 3x-5y &amp; = &amp; 13,\\ 2x+7y &amp; = &amp; 81;\\ \end{array} \right.\;\; {(b)}\left\{ \begin{array}{rcr} 2x_1-x_2+3x_3 &amp; = &amp; 9,\\ 3x_1-5x_2-x_3 &amp; = &amp; -10,\\ 4x_1-7x_2+x_3 &amp; = &amp; -7;\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equc.png)![ $$\displaystyle \begin{aligned} {(c)}\left\{ \begin{array}{rcl} x + 2y + z &amp; = &amp; 4,\\ 3x - 5y + 3z &amp; = &amp; 1,\\ 2x + 7y - z &amp; = &amp; 8;\\ \end{array} \right.\;\; {(d)}\left\{ \begin{array}{rcr} 2x - 4y + 9z &amp; = &amp; 28,\\ 7x + 3y - 6z &amp; = &amp; -1,\\ 7x + 9y - 9z &amp; = &amp; 5;\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equd.png)![ $$\displaystyle \begin{aligned} {(e)}\left\{ \begin{array}{rcl} 7x + 2y + 3z &amp; = &amp; 15,\\ 5x - 3y + 2z &amp; = &amp; 15,\\ 10x - 11y + 5z &amp; = &amp; 36;\\ \end{array} \right.\;\; {(f)} \left\{ \begin{array}{rcr} x + y + z &amp; = &amp; 36,\\ 2x - 3z &amp; = &amp; -17,\\ 6x - 5z &amp; = &amp; 7;\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Eque.png)![ $$\displaystyle \begin{aligned} {(g)}\left\{ \begin{array}{rcl} 3x_1 + 2x_2 + x_3 &amp; = &amp; 5,\\ x_1 + x_2 - x_3 &amp; = &amp; 0,\\ 4x_1 - x_2 + 5x_3 &amp; = &amp; 3.\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equf.png)
3.  3.3.Solve the system of linear equations using Gaussian elimination:![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcl} 6x_1+2x_2+3x_3 &amp; = &amp; 74,\\ 7x_1+4x_2 &amp; = &amp; 91,\\ x_1+ x_2+ x_3 &amp; = &amp; 18; \end{array} \right.\;\; (b) \left\{ \begin{array}{rcr} 2x_1+5x_2-2x_3 &amp; = &amp; -6,\\ -3x_1-2x_2+ x_3 &amp; = &amp; 0,\\ 3x_2+2x_3 &amp; = &amp; -8; \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equg.png)![ $$\displaystyle \begin{aligned} (c) \left\{ \begin{array}{rcr} 3x_1- x_2+6x_3 &amp; = &amp; -4,\\ 3x_1-7x_2 &amp; = &amp; 2,\\ -4x_1-4x_2-3x_3 &amp; = &amp; -10; \end{array} \right.\;\; (d) \left\{ \begin{array}{rcr} 5x_1+3x_2-3x_3 &amp; = &amp; 8,\\ -4x_1-3x_2-2x_3 &amp; = &amp; 1,\\ -2x_1+3x_2+6x_3 &amp; = &amp; -29\. \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equh.png)
4.  3.4.Solve the system of linear equations using Gaussian elimination:![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} -2x_1+7x_2+4x_3 &amp; = &amp; 32,\\ 2x_1+8x_2- x_3+7x_4 &amp; = &amp; 63,\\ -6x_1+6x_2+8x_3-8x_4 &amp; = &amp; 2,\\ 6x_2-4x_3+5x_4 &amp; = &amp; 58; \end{array} \right.\;\; (b) \left\{ \begin{array}{rcr} -x_1 -2x_3- x_4 &amp; = &amp; -6,\\ -5x_1- x_2+6x_3+ x_4 &amp; = &amp; 23,\\ 5x_1-8x_2-9x_3+4x_4 &amp; = &amp; 62,\\ 6x_1-9x_2-5x_3+ x_4 &amp; = &amp; 73; \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equi.png)![ $$\displaystyle \begin{aligned} (c) \left\{ \begin{array}{rcr} 4x_1 -9x_3- x_4 &amp; = &amp; 37,\\ 7x_1- x_2-5x_3-5x_4 &amp; = &amp; 36,\\ 8x_1-5x_2 +4x_4 &amp; = &amp; -38,\\ x_1-4x_2+9x_3-4x_4 &amp; = &amp; -25; \end{array} \right.\;\; (d) \left\{ \begin{array}{rcr} -8x_1+ x_2-4x_3-8x_4 &amp; = &amp; 7,\\ -7x_2-6x_3+7x_4 &amp; = &amp; 56,\\ -8x_1+3x_2+2x_3-2x_4 &amp; = &amp; -63,\\ -8x_1-3x_2- x_3-4x_4 &amp; = &amp; -6\. \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equj.png)
5.  ∗3.5.Solve the system of linear equations relative to five unknowns:![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} 5x_1-8x_2-5x_3+8x_4+8x_5 &amp; = &amp; -5,\\ 2x_2+2x_3+ x_4- x_5 &amp; = &amp; 8,\\ -2x_1+4x_2+3x_3-8x_4+4x_5 &amp; = &amp; -39,\\ 5x_1+6x_2+2x_3-2x_4-4x_5 &amp; = &amp; 32,\\ x_1-2x_2- x_3+2x_4-2x_5 &amp; = &amp; 23; \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equk.png)![ $$\displaystyle \begin{aligned} (b) \left\{ \begin{array}{rcr} 6x_1- x_2+6x_3+3x_4-7x_5 &amp; = &amp; 6,\\ -4x_1-4x_2+3x_3- x_4-8x_5 &amp; = &amp; -30,\\ -x_1+ x_2 +5x_4- x_5 &amp; = &amp; -22,\\ 4x_1+ x_2-3x_3+3x_4-5x_5 &amp; = &amp; -3,\\ 8x_2+ x_4- x_5 &amp; = &amp; -61\. \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equl.png)
6.  ∗3.6.Solve the system of linear equations relative to six unknowns:![ $$\displaystyle \begin{aligned} (a) \left\{ \begin{array}{rcr} -x_1 +2x_3+5x_4-2x_5-4x_6 &amp; = &amp; 4,\\ -x_1 -x_2 +x_3-3x_4 +x_5-4x_6 &amp; = &amp; -46,\\ -x_1+5x_2+4x_3 -2x_5 -x_6 &amp; = &amp; -19,\\ x_1-2x_2+4x_3 -2x_5 -x_6 &amp; = &amp; -9,\\ -2x_1-5x_2+3x_3-2x_4-3x_5 &amp; = &amp; -20,\\ 3x_1 +x_2+3x_3 +x_6 &amp; = &amp; 4;\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equm.png)![ $$\displaystyle \begin{aligned} (b) \left\{ \begin{array}{rcr} -2x_1-4x_2 -4x_5+5x_6 &amp; = &amp; 2,\\ -x_1+5x_2+3x_3 +5x_5 &amp; = &amp; -12,\\ -2x_1-5x_2+5x_3-3x_4-5x_5-3x_6 &amp; = &amp; -7,\\ -4x_1-5x_2-3x_3+5x_4-2x_5+3x_6 &amp; = &amp; 10,\\ x_1+3x_2-5x_3+4x_4+3x_5+2x_6 &amp; = &amp; 8,\\ -4x_1 +x_2-4x_3+3x_4 +x_5 -x_6 &amp; = &amp; 3.\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equn.png)
7.  3.7.

    Find the fourth power polynomial *p*(*x*) with real coefficients, for which the following properties are valid: *p*(5) = 1 and *p*(1) = *p*(2) = *p*(3) = *p*(4) = 0.

8.  3.8.At what values of the parameter *λ* is the system of equations![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x_1 + x_2 &amp; = &amp; 1,\\ \lambda x_1 + x_2 &amp; = &amp; 2,\\ x_1 + \lambda x_2 &amp; = &amp; 4.\\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equo.png)

    consistent?

9.  3.9.At what values of the parameter *λ* does the system of linear equations![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcr} x_1 + \lambda x_2 &amp; = &amp; 0, \\ -x_1 + x_2 - x_3 &amp; = &amp; 5, \\ -x_2 + x_3 &amp; = &amp; -4, \\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equp.png)

    have the unique solution? With these values of *λ*, find the solution of the system using Cramer’s rule.

10.  ∗3.10.Solve the matrix equation *A* ⋅ *X* ⋅ *B* = *C*, where![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} -3 &amp; 2 &amp; 3 \\ -2 &amp; 1 &amp; 4 \\ 6 &amp; 1 &amp; 2 \\ \end{bmatrix},\, B = \begin{bmatrix} -1 &amp; 0 \\ -1 &amp; 0 \\ \end{bmatrix},\, C = \begin{bmatrix} -13 &amp; 0 \\ -25 &amp; 0 \\ -33 &amp; 0 \\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equ97.png)(3.97)

    Note the degeneracy of one of the multipliers, namely the matrix *B*.

11.  ∗3.11.

    Solve the matrix equations:

    1.  (1)

        ![ $$\begin {bmatrix} 6 &amp; 2 \\ 3 &amp; 1\end {bmatrix} \cdot X=\begin {bmatrix}-4 &amp; 4 \\ -2 &amp; 2\end {bmatrix};$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq25.png)

    2.  (2)

        ![ $$X\cdot \begin {bmatrix}15 &amp; -5 \\ -3 &amp; 1 \end {bmatrix}=\begin {bmatrix} 1 &amp; -1 \\ -2 &amp; 1\end {bmatrix};$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq26.png)

    3.  (3)

        ![ $$X\cdot \begin {bmatrix} 6 &amp; -1 &amp; 1 \\ -10 &amp; -5 &amp; 6 \\ 0 &amp; -20 &amp; 23\end {bmatrix}=\begin {bmatrix} 6 &amp; 19 &amp; -22 \\ 10 &amp; 5 &amp; -6 \\ -6 &amp; -19 &amp; 22 \end {bmatrix};$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq27.png)

    4.  (4)

        ![ $$\begin {bmatrix}-1 &amp; 2 &amp; 5 \\ 5 &amp; 3 &amp; -1 \\ 7 &amp; -1 &amp; -11 \end {bmatrix}\cdot X=\begin {bmatrix}-7 &amp; 8 &amp; 2 \\ 2 &amp; 7 &amp; 1 \\ 1 &amp; -1 &amp; 1\end {bmatrix}.$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq28.png)

12.  3.12.

    A program code is given that processes the one-dimensional array a, consisting of five elements:

    for i in range(len(a)):    temp = a[0]    for j in range(len(a) - 1):        a[j] = -2 ∗ a[j + 1]    a[len(a) - 1] += temp

    After executing this program code segment, the array a[] consists of the following elements: [-32, 32, 32, 32, 16]. Find what values the elements of the array a[i], where i = 1, …, 5, before executing this segment.

13.  3.13.

    A program code is given that processes the one-dimensional array a, consisting of seven elements:

    for i in range(len(a)):    temp = a[0]    for j in range(len(a) - 1):        a[j] = 3 ∗ a[j + 1] - 1    a[len(a) - 2] = -a[len(a) - 2] - temp

    After executing this program code segment, the array a[] consists of the following elements: [365, 608, -769, -499, -409, 107, 5]. Find what values the elements of the array a[i], i = 1, …, 7 took before executing this segment.

14.  3.14.

    There exists a modification of Gaussian elimination referred to as **Gauss–Jordan** ^([^(17)](#fn17)) **elimination** . In the Gauss–Jordan method, the coefficient matrix is brought not to a triangular, but to a diagonal form. Write the realization of this method in Python and compare its asymptotic complexity with the complexity of the standard Gaussian elimination.

15.  3.15.Find the general solution and the fundamental system of solutions for the systems of equations:![ $$\displaystyle \begin{aligned} \mbox{(1)}\left\{ \begin{array}{rcl} x_1-4x_2+x_3 &amp; = &amp; 0, \\ x_1+ x_2-x_3 &amp; = &amp; 0, \\ 3x_1-2x_2-x_3 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(2)}\left\{ \begin{array}{rcl} 2x_1- x_2+3x_3+ x_4 &amp; = &amp; 0, \\ 2x_1-5x_2- x_3 &amp; = &amp; 0, \\ 4x_1-7x_2+ x_3+3x_4 &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equq.png)![ $$\displaystyle \begin{aligned} \mbox{(3)}\left\{ \begin{array}{rcl} x_1+2x_2 +4x_3 -3x_4 &amp; = &amp; 0, \\ 3x_1+5x_2 +6x_3 -4x_4 &amp; = &amp; 0, \\ 4x_1+5x_2 -2x_3 +3x_4 &amp; = &amp; 0, \\ 3x_1+8x_2+24x_3-19x_4 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(4)}\left\{ \begin{array}{rcl} 3x_1+5x_2+2x_3 &amp; = &amp; 0, \\ 4x_1+7x_2+5x_3 &amp; = &amp; 0, \\ x_1+ x_2-4x_3 &amp; = &amp; 0, \\ 2x_1+9x_2+6x_3 &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equr.png)![ $$\displaystyle \begin{aligned} \mbox{(5)}\left\{ \begin{array}{rcl} 2x_1+4x_2+6x_3+ x_4 &amp; = &amp; 0, \\ x_1+2x_2+3x_3+ x_4 &amp; = &amp; 0, \\ 3x_1+6x_2+9x_3- x_4 &amp; = &amp; 0, \\ x_1+2x_2+3x_3+5x_4 &amp; = &amp; 0; \\ \end{array} \right.\; \mbox{(6)}\left\{ \begin{array}{rcl} x+2y+3z &amp; = &amp; 0, \\ 2x+3y+4z &amp; = &amp; 0, \\ x+y+z &amp; = &amp; 0; \\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equs.png)![ $$\displaystyle \begin{aligned} \mbox{(7)}\left\{ \begin{array}{rcl} x_1 -2x_2 +3x_3 -4x_4 &amp; = &amp; 0, \\ 2x_1 -4x_2 +5x_3 +7x_4 &amp; = &amp; 0, \\ 6x_1-12x_2+17x_3 -9x_4 &amp; = &amp; 0, \\ 7x_1-14x_2+19x_3+17x_4 &amp; = &amp; 0\. \\ \end{array} \right. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equt.png)

Answers and Solutions

1.  3.1

    *Solution.*

    Denote the price of one workstation by *x*, and of one notebook—by *y*. Assume that the cost of 9 workstations and 7 notebooks is *a*. Then, we obtain a system of linear equations relative to the unknowns *x* and *y*:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} 9x+7y &amp; = &amp; a,\\ 14x+9y &amp; = &amp; \dfrac{3}{2}a.\\ \end{array} \right .\;\; \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equu.png)

    Its solution is ![ $$x=\dfrac {3}{34}a$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq29.png), ![ $$y=\dfrac {1}{34}a$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq30.png). Therefore, the workstation is three times more expensive than the notebook.

1.  3.2*Solution.*

    1.  (a)

        The augmented matrix of the system has the form

        [ 3−5|13 2 7 | 81 ].

        Compute the required determinants:

        ![ $$\Delta = \begin {vmatrix} 3 &amp; -5 \\ 2 &amp; 7 \end {vmatrix} = 21+10 = 31$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq31.png),

        ![ $$\Delta _x= \begin {vmatrix} 13 &amp; -5 \\ 81 &amp; 7 \end {vmatrix} = 91+405 = 496$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq32.png).

        Therefore, ![ $$x = \dfrac {\Delta _x}{\Delta } = \dfrac {496}{31}=16$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq33.png).

        Δ[*y*] =  | 313 2 81 | = 243−26 = 217,

        ![ $$y = \dfrac {\Delta _y}{\Delta } = \dfrac {217}{31} = 7$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq34.png).

    2.  (b)

        The augmented matrix of the system has the form

        [ 2−1 3 | 9 3 −5−1|−10 4 −7 1 | −7 ].

        ![ $$\Delta = \begin {vmatrix} 2 &amp; -1 &amp; 3\\ 3 &amp; -5 &amp; -1\\ 4 &amp; -7 &amp; 1 \end {vmatrix}=^{(1)+3(2)} \begin {vmatrix} 11 &amp; -16 &amp; 0\\ 3 &amp; -5 &amp; -1\\ 4 &amp; -7 &amp; 1 \end {vmatrix} = 11 \cdot (-12) + 16 \cdot 7=-20$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq35.png),

        ![ $$\Delta _1= \begin {vmatrix} 9 &amp; -1 &amp; 3\\ -10 &amp; -5 &amp; -1\\ -7 &amp; -7 &amp; 1 \end {vmatrix}=^{(1)+3(2)} \begin {vmatrix} -21 &amp; -16 &amp; 0\\ -10 &amp; -5 &amp; -1\\ -7 &amp; -7 &amp; 1 \end {vmatrix}=^{(3)+(2)} \\ = \begin {vmatrix} -21 &amp; -16 &amp; 0\\ -10 &amp; -5 &amp; -1\\ -17 &amp; -12 &amp; 0 \end {vmatrix} = 252-272 = -20$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq36.png),

        ![ $$x_1 = \dfrac {\Delta _1}{\Delta } = \dfrac {-20}{-20}=1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq37.png),

        Δ[2] =  | 2 9 3 3 −10 −1 4 −7 1 | =^((1)+3(2)) | 11−21 0 3 −10 −1 4 −7 1 | =^((3)+(2)) =  | 11−21 0 3 −10 −1 7 −17 0 | = −(−1)(−187+147) = −40,

        ![ $$x_2 = \dfrac {\Delta _2}{\Delta } = \dfrac {-40}{-20}=2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq38.png),

        Δ[3] =  | 2−1 9 3 −5 −10 4 −7 −7 | =^([1]+2[2]) | 0 −1 9 −7 −5 −10 −10−7 −7 | = (49 − 100) + 9(49 − 50) = −60,

        ![ $$x_3 = \dfrac {\Delta _3}{\Delta } = \dfrac {-60}{-20}=3$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq39.png).

    3.  (c)

        The augmented matrix of the system has the form

        [ 1 2 1 |4 3 −5 3 |1 2 7 −1|8 ].

        ![ $$\Delta = \begin {vmatrix} 1 &amp; 2 &amp; 1 \\ 3 &amp; -5 &amp; 3\\ 2 &amp; 7 &amp; -1 \end {vmatrix}=^{[1]-[3]} \begin {vmatrix} 0 &amp; 2 &amp; 1 \\ 0 &amp; -5 &amp; 3 \\ 3 &amp; 7 &amp; -1 \end {vmatrix} = 3\cdot (6+5) = 33$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq40.png),

        ![ $$\Delta _x= \begin {vmatrix} 4 &amp; 2 &amp; 1 \\ 1 &amp; -5 &amp; 3\\ 8 &amp; 7 &amp; -1 \end {vmatrix}=^{(3)-2(1)} \begin {vmatrix} 4 &amp; 2 &amp; 1 \\ 1 &amp; -5 &amp; 3 \\ 0 &amp; 3 &amp; -3 \end {vmatrix} = 4\cdot (15-9)-(-6-3) = 33$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq41.png),

        ![ $$x = \dfrac {\Delta _x}{\Delta } =\dfrac {33}{33} = 1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq42.png),

        Δ[*y*] =  | 14 1 3 1 3 2 8−1 | =^([2]−4[1]) | 1 0 1 3 −11 3 2 0 −1 | = −11⋅(−1−2) = 33,

        ![ $$y = \dfrac {\Delta _y}{\Delta } = \dfrac {33}{33} = 1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq43.png),

        Δ[*z*] =  | 1 2 4 3 −5 1 2 7 8 | =^((3)−2(1)) | 1 2 4 3 −5 1 0 3 0 | = −3⋅(1−12) = 33,

        ![ $$z = \dfrac {\Delta _z}{\Delta } = \dfrac {33}{33} = 1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq44.png).

    4.  (d)

        The augmented matrix of the system has the form

        [ 2−4 9 | 28 7 3 −6|−1 7 9 −9| 5 ].

        ![ $$\Delta = \begin {vmatrix} 2 &amp; -4 &amp; 9\\ 7 &amp; 3 &amp; -6\\ 7 &amp; 9 &amp; -9 \end {vmatrix}=^{(3)-(2)} \begin {vmatrix} 2 &amp; -4 &amp; 9\\ 7 &amp; 3 &amp; -6\\ 0 &amp; 6 &amp; -3 \end {vmatrix} = 2(-9+36)-7(12-54) = 348$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq45.png),

        ![ $$\Delta _x= \begin {vmatrix} 28 &amp; -4 &amp; 9\\ -1 &amp; 3 &amp; -6\\ 5 &amp; 9 &amp; -9 \end {vmatrix}=^{(1)+(3)} \begin {vmatrix} 33 &amp; 5 &amp; 0\\ -1 &amp; 3 &amp; -6\\ 5 &amp; 9 &amp; -9 \end {vmatrix} = 6(297-25)-9(99+5) = 696$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq46.png),

        ![ $$x = \dfrac {696}{348} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq47.png),

        Δ[*y*] =  | 2 28 9 7 −1 −6 7 5 −9 | =^((3)−(2)) | 2 28 9 7 −1 −6 0 6 −3 | = 2(3+36)−7(−84−54) = 1044,

        ![ $$y = \dfrac {1044}{348} = 3$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq48.png),

        Δ[*z*] =  | 2−4 28 7 3 −1 7 9 5 | =^((3)−(2)) | 2−4 28 7 3 −1 0 6 6 | = 2(18+6)−7(−24−168) = 1392,

        ![ $$z = \dfrac {1392}{348} = 4$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq49.png).

    5.  (e)

        The augmented matrix of the system has the form

        [ 7 2 3|15 5 −3 2|15 10−115|36 ].

        ![ $$\Delta = \begin {vmatrix} 7 &amp; 2 &amp; 3 \\ 5 &amp; -3 &amp; 2 \\ 10 &amp; -11 &amp; 5 \end {vmatrix}=^{(3)-2(2)} \begin {vmatrix} 7 &amp; 2 &amp; 3 \\ 5 &amp; -3 &amp; 2 \\ 0 &amp; -5 &amp; 1 \end {vmatrix} = 5(14-15)+(-21-10) = -36$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq50.png),

        ![ $$\Delta _x = \begin {vmatrix} 15 &amp; 2 &amp; 3 \\ 15 &amp; -3 &amp; 2 \\ 36 &amp; -11 &amp; 5 \end {vmatrix}=^{(2)-(1)} \begin {vmatrix} 15 &amp; 2 &amp; 3 \\ 0 &amp; -5 &amp; -1 \\ 36 &amp; -11 &amp; 5 \end {vmatrix} = -72$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq51.png),

        ![ $$x = \dfrac {-72}{-36} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq52.png),

        Δ[*y*] =  | 7 153 5 15 2 10365 | =^((2)−(1)) | 7 15 3 −2 0 −1 10 36 5 | = 2(75−108)+(252−150) = 36,

        ![ $$y = \dfrac {36}{-36} = -1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq53.png),

        Δ[*z*] =  | 7 2 15 5 −3 15 10 11 36 | = −36,

        ![ $$z = \dfrac {-36}{-36} = 1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq54.png).

    6.  (f)

        The augmented matrix of the system has the form

        [ 11 1 | 36 2 0−3|−17 6 0−5| 7 ].

        ![ $$ \Delta = \begin {vmatrix} 1 &amp; 1 &amp; 1 \\ 2 &amp; 0 &amp; -3 \\ 6 &amp; 0 &amp; -5 \end {vmatrix} = -(-10+18) = -8 $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq55.png),

        ![ $$ \Delta _x= \begin {vmatrix} 36 &amp; 1 &amp; 1 \\ -17 &amp; 0 &amp; -3\\ 7 &amp; 0 &amp; -5 \end {vmatrix} = -(85+21) = -106 $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq56.png),

        ![ $$x = \dfrac {-106}{-8} = \dfrac {53}{4}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq57.png).

        ![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq58_HTML.gif](images/480021_1_En_3_Chapter/480021_1_En_3_IEq58_HTML.gif),

        ![ $$y = \dfrac {-66}{-8} = \dfrac {33}{4}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq59.png),

        ![ $$\Delta _z= \begin {vmatrix} 1 &amp; 1 &amp; 36 \\ 2 &amp; 0 &amp; -17\\ 6 &amp; 0 &amp; 7 \end {vmatrix} = -(14+17\cdot 6) = -116 $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq60.png),

        ![ $$z = \dfrac {-116}{-8} = \dfrac {29}{2}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq61.png).

    7.  (g)

        The augmented matrix of the system has the form

        ![ $$\begin {bmatrix} 3 &amp; 2 &amp; 1 &amp; | &amp; 5\\ 1 &amp; 1 &amp; -1 &amp; | &amp; 0\\ 4 &amp; -1 &amp; 5 &amp; | &amp; 3 \end {bmatrix}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq62.png).

        Δ =  | 3 2 1 1 1 −1 4 −1 5 | =^([1]−[2]) | 1 2 1 0 1 −1 5 −1 4 | =^([3]+[2]) | 1 2 3 0 1 0 5 −14 | = 4−15 = −11,

        ![ $$\Delta _1= \begin {vmatrix} 5 &amp; 2 &amp; 1\\ 0 &amp; 1 &amp; -1\\ 3 &amp; -1 &amp; 5 \end {vmatrix}=^{[3]+[2]} \begin {vmatrix} 5 &amp; 2 &amp; 3\\ 0 &amp; 1 &amp; 0\\ 3 &amp; -1 &amp; 4 \end {vmatrix} = 20-9 = 11,$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq63.png)

        ![ $$x_1 = \dfrac {11}{-11} = -1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq64.png).

    Δ[2] =  | 35 1 1 0 −1 4 3 5 | =^([1]+[3]) | 45 1 0 0 −1 9 3 5 | = 12−45 = −33,

    ![ $$x_2 = \dfrac {-33}{-11} = 3$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq65.png),

    Δ[3] =  | 3 2 5 1 1 0 4 −13 | =^([1]−[2]) | 1 2 5 0 1 0 5 −13 | = 3−25 = −22,

    ![ $$x_3 = \dfrac {-22}{-11} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq66.png).

1.  3.3*Solution.*

    1.  (a)

        Execute the following elementary transformations of the augmented system matrix:

        ![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq67_HTML.gif](images/480021_1_En_3_Chapter/480021_1_En_3_IEq67_HTML.gif).

        Hence it follows that ![ $$x_3 = \dfrac {38}{19} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq68.png),

        − 3*x* [2] = −35 + 14 = −21, *x* [2] = 7,

        *x* [1] = 18 − 2 − 7 = 9.

        The final answer is [*x* [1], *x* [2], *x* [3]]^(*T*) = [9, 7, 2]^(*T*).

    2.  (b)

        Execute the following elementary transformations of the augmented system matrix:

        ![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq69_HTML.gif](images/480021_1_En_3_Chapter/480021_1_En_3_IEq69_HTML.gif).

        Hence it follows that ![ $$x_3 = \dfrac {-34}{34} = -1$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq70.png),

        11*x* [2] = −18 − 4 = −22, *x* [2] = −2,

        2*x* [1] = −6 − 2 + 10 = 2, *x* [1] = 1.

        We obtain the answer: [*x* [1], *x* [2], *x* [3]]^(*T*) = [1, −2, 1]^(*T*).

    3.  (c)

        Execute the following elementary transformations of the augmented system matrix:

        ![../images/480021_1_En_3_Chapter/480021_1_En_3_IEq71_HTML.gif](images/480021_1_En_3_Chapter/480021_1_En_3_IEq71_HTML.gif).

        Hence it follows that *x* [3] = −2,

        − 16*x* [2] = −46 + 30 = −16, *x* [2] = 1,

        − 4*x* [1] = −10 − 6 + 4 = −12, *x* [1] = 3.

        We obtain the answer: [*x* [1], *x* [2], *x* [3]]^(*T*) = [3, 1, −2]^(*T*).

    4.  (d)

        Execute the following elementary transformations of the augmented system matrix:

        ![ $$\begin {bmatrix} 5 &amp; 3 &amp; -3 &amp; | &amp; 8\\ -4 &amp; -3 &amp; -2 &amp; | &amp; 1\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(2) - 2(3)} \begin {bmatrix} 5 &amp; 3 &amp; -3 &amp; | &amp; 8\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{2\cdot (1)} \\ \to \begin {bmatrix} 10 &amp; 6 &amp; -6 &amp; | &amp; 16\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(1)+5(3)} \begin {bmatrix} 0 &amp; 21 &amp; 24 &amp; | &amp; -129\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{\frac {1}{3}(1)}\\ \to \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; -9 &amp; -14 &amp; | &amp; 59\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{7\cdot (2)} = \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; -63 &amp; -98 &amp; | &amp; 413\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{(2)+9(1)} \\ \to \begin {bmatrix} 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; 0 &amp; -26 &amp; | &amp; 26\\ -2 &amp; 3 &amp; 6 &amp; | &amp; -29 \end {bmatrix}\to ^{\substack {(1)\leftrightarrow (3)\\(3)\leftrightarrow (2)}} \begin {bmatrix} -2 &amp; 3 &amp; 6 &amp; | &amp; -29\\ 0 &amp; 7 &amp; 8 &amp; | &amp; -43\\ 0 &amp; 0 &amp; -26 &amp; | &amp; 26 \end {bmatrix} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq72.png).

        Hence it follows that *x* [3] = −1,

        7*x* [2] = −43 + 8 = −35, *x* [2] = −5,

        − 2*x* [1] = −29 + 6 + 15 = −8, *x* [1] = 4.

    We obtain the answer: [*x* [1], *x* [2], *x* [3]]^(*T*) = [4, −5, −1]^(*T*).

1.  3.4*Solution.*

    1.  (a)

        Execute the following elementary transformations of the augmented system matrix:

        ![ $$ \begin {bmatrix} -2 &amp; 7 &amp; 4 &amp; 0 &amp; | &amp; 32 \\ 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \end {bmatrix}\to ^{(1)+(2)} \begin {bmatrix} 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95 \\ 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \end {bmatrix} \\ = \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63 \\ 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95 \\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58 \\ -3 &amp; 3 &amp; 4 &amp; -4 &amp; | &amp; 1 \end {bmatrix}\to ^{2(4)+3(1)} \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 15 &amp; 3 &amp; 7 &amp; | &amp; 95\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 30 &amp; 5 &amp; 13 &amp; | &amp; 191 \end {bmatrix}\to ^{2\cdot (2)} \\ \to \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 30 &amp; 6 &amp; 14 &amp; | &amp; 190\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 30 &amp; 5 &amp; 13 &amp; | &amp; 191 \end {bmatrix}\to ^{\substack {(2)-(4)\\(4)-5(3)}} \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; -1\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 0 &amp; 25 &amp; -12 &amp; | &amp; -99 \end {bmatrix}\to ^{(4)-25(2)} \\ \to \begin {bmatrix} 2 &amp; 8 &amp; -1 &amp; 7 &amp; | &amp; 63\\ 0 &amp; 6 &amp; -4 &amp; 5 &amp; | &amp; 58\\ 0 &amp; 0 &amp; 1 &amp; 1 &amp; | &amp; -1\\ 0 &amp; 0 &amp; 0 &amp; -37 &amp; | &amp; -74 \end {bmatrix} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq73.png),

        ![ $$x_4 = \dfrac {-74}{-37} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq74.png),

        *x* [3] = −1 − 2 = −3,

        6*x* [2] = 58 − 12 − 10 = 36, *x* [2] = 6,

        2*x* [1] = 63 − 48 − 3 − 14 = −2, *x* [1] = −1.

        Write the answer: [*x* [1], *x* [2], *x* [3], *x* [4]]^(*T*) = [−1, 6, −3, 2]^(*T*).

    2.  (b)

        Execute the following elementary transformations of the augmented system matrix:

        ![ $$ \begin {bmatrix} -1 &amp; 0 &amp; -2 &amp; -1 &amp; | &amp; -6 \\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23 \\ 5 &amp; -8 &amp; -9 &amp; 4 &amp; | &amp; 62 \\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{(1)\cdot (-1)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23\\ 5 &amp; -8 &amp; -9 &amp; 4 &amp; | &amp; 62\\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{(3)+(2)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ -5 &amp; -1 &amp; 6 &amp; 1 &amp; | &amp; 23\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 6 &amp; -9 &amp; -5 &amp; 1 &amp; | &amp; 73 \end {bmatrix}\to ^{\substack {(2)+5(1)\\(4)-6(1)}} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; -9 &amp; -17 &amp; -5 &amp; | &amp; 37 \end {bmatrix}\to ^{(4)-(3)}\\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; 0 &amp; -14 &amp; -10 &amp; | &amp; -48 \end {bmatrix}\to ^{\frac {-1}{2}(4)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; -9 &amp; -3 &amp; 5 &amp; | &amp; 85\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)-9(2)}\\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; -147 &amp; -49 &amp; | &amp; -392\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)+21(4)} \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; 0 &amp; 56 &amp; | &amp; 112\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24 \end {bmatrix}\to ^{(3)\leftrightarrow (4)} \\ \to \begin {bmatrix} 1 &amp; 0 &amp; 2 &amp; 1 &amp; | &amp; 6\\ 0 &amp; -1 &amp; 16 &amp; 6 &amp; | &amp; 53\\ 0 &amp; 0 &amp; 7 &amp; 5 &amp; | &amp; 24\\ 0 &amp; 0 &amp; 0 &amp; 56 &amp; | &amp; 112 \end {bmatrix} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq75.png),

        ![ $$x_4 = \dfrac {112}{56} = 2$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq76.png),

        7*x* [3] = 24 − 10 = 14, *x* [3] = 2,

        − *x* [2] = 53 − 12 − 32, *x* [2] = −9,

        *x* [1] = 6 − 2 − 4 = 0.

        Write the answer: [*x* [1], *x* [2], *x* [3], *x* [4]]^(*T*) = [0, −9, 2, 2]^(*T*).

    3.  (c)

        Execute the following elementary transformations of the augmented system matrix:

        ![ $$ \begin {bmatrix} 4 &amp; 0 &amp; -9 &amp; -1 &amp; | &amp; 37\\ 7 &amp; -1 &amp; -5 &amp; -5 &amp; | &amp; 36\\ 8 &amp; -5 &amp; 0 &amp; 4 &amp; | &amp; -38\\ 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25 \end {bmatrix}\to ^{\substack {(1)-4(4)\\(2)-7(4)\\(3)-8(4)\\ (1)\leftrightarrow (2)\\(1)\leftrightarrow (4)\\(3)\leftrightarrow (4)}}= \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 27 &amp; -68 &amp; 23 &amp; | &amp; 211\\ 0 &amp; 27 &amp; -72 &amp; 36 &amp; | &amp; 162 \end {bmatrix}\to ^{\frac {1}{9}\cdot (4)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 27 &amp; -68 &amp; 23 &amp; | &amp; 211\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{(3)-9(4)} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 16 &amp; -45 &amp; 15 &amp; | &amp; 137\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{ 3\cdot (2)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 48 &amp; -135 &amp; 45 &amp; | &amp; 411\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{(2)-16(4)} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 0 &amp; -7 &amp; -19 &amp; | &amp; 123\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{4\cdot (2)}\\ \to \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 0 &amp; -28 &amp; -76 &amp; | &amp; 492\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18 \end {bmatrix}\to ^{\substack {(2)+7(3)\\(2)\leftrightarrow (4)}} \begin {bmatrix} 1 &amp; -4 &amp; 9 &amp; -4 &amp; | &amp; -25\\ 0 &amp; 3 &amp; -8 &amp; 4 &amp; | &amp; 18\\ 0 &amp; 0 &amp; 4 &amp; -13 &amp; | &amp; 49\\ 0 &amp; 0 &amp; 0 &amp; -167 &amp; | &amp; 835 \end {bmatrix} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq77.png),

        ![ $$x_4= \dfrac {835}{-167} = -5$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq78.png),

        4*x* [3] = 49 − 65 = −16, *x* [3] = −4,

        3*x* [2] = 18 − 32 + 20 = 6, *x* [2] = 2,

        *x* [1] = −25 + 8 + 36 − 20 = −1.

        Write the answer: [*x* [1], *x* [2], *x* [3], *x* [4]]^(*T*) = [−1, 2, −4, −5]^(*T*).

    4.  (d)

        Execute the following elementary transformations of the augmented system matrix:

        ![ $$ \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ -8 &amp; 3 &amp; 2 &amp; -2 &amp; | &amp; -63\\ -8 &amp; -3 &amp; -1 &amp; -4 &amp; | &amp; -6 \end {bmatrix}\to ^{\substack {(3)-(1)\\(4)-(1)}} \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ 0 &amp; 2 &amp; 6 &amp; 6 &amp; | &amp; -70\\ 0 &amp; -4 &amp; 3 &amp; 4 &amp; | &amp; -13 \end {bmatrix}\to ^{\dfrac {1}{2}(3)}\\ \to \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; -7 &amp; -6 &amp; 7 &amp; | &amp; 56\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; -4 &amp; 3 &amp; 4 &amp; | &amp; -13 \end {bmatrix}\to ^{\substack {(2)+7(3)\\(4)+4(3)}} \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; 0 &amp; 15 &amp; 28 &amp; | &amp; -189\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; 0 &amp; 15 &amp; 16 &amp; | &amp; -153 \end {bmatrix}\to ^{(4)-(2)}\\ \to \begin {bmatrix} -8 &amp; 1 &amp; -4 &amp; -8 &amp; | &amp; 7\\ 0 &amp; 0 &amp; 15 &amp; 28 &amp; | &amp; -189\\ 0 &amp; 1 &amp; 3 &amp; 3 &amp; | &amp; -35\\ 0 &amp; 0 &amp; 0 &amp; -12 &amp; | &amp; 36 \end {bmatrix},\\ $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq79.png)

        ![ $$x_4 = \dfrac {36}{-12} = -3$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq80.png),

        15*x* [3] = 84 − 189, *x* [3] = −7,

        *x* [2] = −35 + 9 + 21 = −5,

        − 8*x* [1] = 7 − 24 − 28 + 5 = −40, *x* [1] = 5.

    Write the answer: [*x* [1], *x* [2], *x* [3], *x* [4]]^(*T*) = [5, −5, −7, −3]^(*T*).

1.  3.5*Answer:*

    1.  (a)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [6, −6, 7, 0, −6]^(*T*);

    2.  (b)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [6, −7, −1, −1, 4]^(*T*).

1.  3.6*Answer:*

    1.  (a)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5], *x* [6]]^(*T*) = [5, 0, −5, 5, −5, 4]^(*T*);

    2.  (b)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5], *x* [6]]^(*T*) = [1, −2, −2, 0, 1, 0]^(*T*).

1.  3.7

    *Solution.*

    The fourth power polynomial with real coefficients can be presented in the form:![ $$\displaystyle \begin{aligned} p(x) = a_4x^4 + a_3x^3 + a_2x^2 + a_1x + a_0, \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equv.png)where ![ $$a_0,a_1,\dots ,a_4\in \mathbb {R}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq81.png) are the unknown coefficients. We obtain system of linear equations relative to the coefficients *a* [*i*]:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{l} 5^4a_4+5^3a_3+5^2a_2+5a_1+a_0 = 1,\\ 1^4a_4+1^3a_3+1^2a_2+1a_1+a_0 = 0,\\ 2^4a_4+2^3a_3+2^2a_2+2a_1+a_0 = 0,\\ 3^4a_4+3^3a_3+3^2a_2+3a_1+a_0 = 0,\\ 4^4a_4+4^3a_3+4^2a_2+4a_1+a_0 = 0\. \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equw.png)Write the matrix of this system and bring it to the echelon form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 625 &amp; 125 &amp; 25 &amp; 5 &amp; 1 &amp; | &amp; 1\\ 1 &amp; 1 &amp; 1 &amp; 1 &amp; 1 &amp; | &amp; 0\\ 16 &amp; 8 &amp; 4 &amp; 2 &amp; 1 &amp; | &amp; 0\\ 81 &amp; 27 &amp; 9 &amp; 3 &amp; 1 &amp; | &amp; 0\\ 256 &amp; 64 &amp; 16 &amp; 4 &amp; 1 &amp; | &amp; 0 \end{bmatrix} \to \begin{bmatrix} 1 &amp; 1 &amp; 1 &amp; 1 &amp; 1 &amp; | &amp; 0\\ 0 &amp; 8 &amp; 12 &amp; 14 &amp; 15 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 6 &amp; 9 &amp; 10 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 24 &amp; 50 &amp; | &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 0 &amp; 1 &amp; | &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equx.png)we find the values of *a* [*i*]:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equy_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equy_HTML.png)As a result, the sought-for fourth power polynomial is equal to![ $$\displaystyle \begin{aligned} p(x) = \dfrac{1}{24}(x^4 - 10x^3 + 35x^2 - 50x + 24). \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equz.png)

1.  3.8

    *Solution.*

    The system of linear equations is consistent if and only if the rank of the system matrix is equal to the rank of the augmented system matrix.

    Find the rank of the basic matrix:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 1\\ \lambda &amp; 1\\ 1 &amp; \lambda \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equaa.png)![ $$\displaystyle \begin{aligned} A\rightarrow{}^{\substack{(2)-\lambda (1)\\(3)-(1)}} \begin{bmatrix} 1 &amp; 1\\ 0 &amp; 1-\lambda \\ 0 &amp; \lambda -1 \end{bmatrix} \rightarrow{}^{(3)+(2)} \begin{bmatrix} 1 &amp; 1\\ 0 &amp; 1-\lambda \\ 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equab.png)Therefore,![ $$\displaystyle \begin{aligned} \mathrm{rk}\,A = \left \{ \begin{array}{l} 2,\;\text{ if }\lambda \neq 1,\\ 1,\;\text{ if }\lambda = 1\. \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equac.png)Compute the rank of the augmented matrix:![ $$\displaystyle \begin{aligned} (A | B) = \begin{bmatrix} 1 &amp; 1 &amp; | &amp; 1\\ \lambda &amp; 1 &amp; | &amp; 2\\ 1 &amp; \lambda &amp; | &amp; 4 \end{bmatrix} \rightarrow{}^{\substack{(2)-\lambda (1)\\(3)-(1)}} \begin{bmatrix} 1 &amp; 1 &amp; | &amp; 1\\ 0 &amp; 1-\lambda &amp; | &amp; 2-\lambda \\ 0 &amp; \lambda -1 &amp; | &amp; 3 \end{bmatrix} \rightarrow{}^{(2)+(3)} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equad.png)![ $$\displaystyle \begin{aligned} \rightarrow \begin{bmatrix} 1 &amp; 1 &amp; | &amp; 1\\ 0 &amp; 1-\lambda &amp; | &amp; 2-\lambda \\ 0 &amp; 0 &amp; | &amp; 5-\lambda \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equae.png)Thus,![ $$\displaystyle \begin{aligned} \mathrm{rk}\,(A | B)= \left \{ \begin{array}{l} 2,\;\text{ if }\lambda = 5,\\ 3,\;\text{ if }\lambda \neq 5\. \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equaf.png)

    The condition rk *A* = rk (*A*|*B*) is satisfied at *λ* = 5\. Therefore the system is consistent at *λ* = 5.

1.  3.9

    *Answer:*

    The system has the unique solution at *λ* ≠ 0\. For such values of *λ* the solution of the system has the form *x* [1] = −1, *x* [2] = *λ* ^(−1), *x* [3] = *λ* ^(−1) − 4.

1.  3.10

    *Solution.*

    Since the matrix *A* has the size 3 × 3, and the matrix *B* has the size 2 × 2, then the unknown matrix *X* can be represented in the form:![ $$\displaystyle \begin{aligned} X= \begin{bmatrix} a &amp; b \\ c &amp; d \\ e &amp; f \end{bmatrix}, \text{ where }a,b,c,d,e,f\text{ are some real numbers}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equag.png)Having substituted this matrix into the equation *A* ⋅ *X* ⋅ *B* = *C*, we obtain a system of linear equations relative to the unknowns *a*, *b*, …, *f*:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equah_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equah_HTML.png)Bring the augmented system matrix to the echelon form:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equai_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equai_HTML.png)As the basic minor we select, for example, ![ $$M_{1,3,5}^{1,2,3}\neq 0$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq82.png). Hence, *b*, *d*, *f* are the independent variables by which the variables *a*, *c*, *e* are expressed:![../images/480021_1_En_3_Chapter/480021_1_En_3_Equaj_HTML.png](images/480021_1_En_3_Chapter/480021_1_En_3_Equaj_HTML.png)

1.  3.11*Answer:*

    1.  (1)

        ![ $$ X= \begin {bmatrix} a &amp; b \\ -2-3a &amp; 2-3b \end {bmatrix}, \text{ where } a,b\in \mathbb {R}; $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq83.png)

    2.  (2)

        ![ $$X\in \varnothing $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq84.png), i.e. there are no solutions;

    3.  (3)

        ![ $$ X= \dfrac {1}{5} \begin {bmatrix} 5a &amp; 3(a-1) &amp; -a-4\\ 5d &amp; 3d-5 &amp; -d\\ 5g &amp; 3(g+1) &amp; 4-g \end {bmatrix}, \text{ where } a,d,g\in \mathbb {R}; $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq85.png)

    4.  (4)

        ![ $$ X\in \varnothing . $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_IEq86.png)

1.  3.12

    *Solution.*

    Denote the initial values of the elements of the array a[] by a[1], a[2], …, a[5]. After executing the program segment code, the array a[] will contain the following elements:

    16a[1]+16a[5],

    -8a[1]+16a[2]-8a[5],

    4a[1]-8a[2]+16a[3]+4a[5],

    -2a[1]+4a[2]-8a[3]+16a[4]-2a[5],

    a[1]-2a[2]+4a[3]-8a[4]+17a[5].

    We obtain system of linear equations with five unknowns. Its solution is a1 = −4, a1 = 1, a1 = 3, a1 = 3, a1 = 2\. Hence, the initial array has the form 4 1 3 3 2.

1.  3.13

    *Answer:* 14 5 2 1 1 1 5.

1.  3.14

    *Solution.*

    import mathdef gauss_jordan_elimination(A, B):    m = len(A)    n = len(A[0])    if len(B) != m:        raise ValueError    C = [[A[i][j] if j != n else B[i]          for j in range(n+1)] for i in range(m)]    for r in range(n):        max_row_pos = r        # Pivoting strategy        for i in range(r + 1, n):            if abs(C[i][r]) > abs(C[max_row_pos][r]):                max_row_pos = i        C[r], C[max_row_pos] = C[max_row_pos], C[r]        if math.isclose(C[r][r], 0):            continue        for i in range(n):            factor = C[i][r] / C[r][r]            for j in range(n + 1):                if i != r and j != r:                    C[i][j] -= factor ∗ C[r][j]        for i in range(n):            if i != r:                C[i][r] = 0.0        for j in range(n + 1):            if j != r:                C[r][j] /= C[r][r]        C[r][r] = 1.0    answer = [0] ∗ n    for i in range(n):        if not math.isclose(C[i][i], 0):            answer[i] = C[i][n] / C[i][i]        elif not math.isclose(C[i][n], 0):            return None    return answer

    Let us give an example of a call of the function gauss_jordan_ elimination( ) :

    size = 100A = [[0 for j in range(size)]    for i in range(size)]B = [0 for i in range(size)]for i in range(size):    for j in range(size):        A[i][j] = 1 if j == i else 0for i in range(size):    B[i] = float(i)print(A)print(B)print(gauss_jordan_elimination(A, B))

    The asymptotic complexity of the Gauss–Jordan method coincides with the complexity of Gaussian method and is equal to *O*(*n* ³), where *n* is the number of equations of the initial system of equations [[58](#480021_1_En_3_Chapter.xhtml_CR58)].

1.  3.15*Solution.*

    1.  (1)Denote the system matrix by *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; -4 &amp; 1 \\ 1 &amp; 1 &amp; -1 \\ 3 &amp; -2 &amp; -1 \end{bmatrix} \to{}^{\substack{(2)-(1)\\(3)-3(1)}} \begin{bmatrix} 1 &amp; -4 &amp; 1 \\ 0 &amp; 5 &amp; -2 \\ 0 &amp; 10 &amp; -4 \end{bmatrix} \to{}^{(3)-2(2)} \begin{bmatrix} 1 &amp; -4 &amp; 1 \\ 0 &amp; 5 &amp; -2 \\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equak.png)

        The rank of the matrix is equal to two, and the number of variables is equal to three. This implies that the system will have 3 − 2 = 1 free variables.

        Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1-4x_2+x_3 &amp; = &amp; 0, \\ 5x_2-2x_3 &amp; = &amp; 0\. \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equal.png)As the independent variable, select *x* [3]:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; \dfrac{3}{5}x_3, \\ {} x_2 &amp; = &amp; \dfrac{2}{5}x_3\. \\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equam.png)

        As a result we obtain the fundamental system of solutions: {[3, 2, 5]^(*T*)}.

    2.  (2)Write the system matrix *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A&amp;= \begin{bmatrix} 2 &amp; -1 &amp; 3 &amp; 1\\ 2 &amp; -5 &amp; -1 &amp; 0\\ 4 &amp; -7 &amp; 1 &amp; 3 \end{bmatrix} \to{}^{\substack{(2)-(1)\\(3)-2(1)}} \begin{bmatrix} 2 &amp; -1 &amp; 3 &amp; 1\\ 0 &amp; -4 &amp; -4 &amp; -1\\ 0 &amp; -5 &amp; -5 &amp; 1 \end{bmatrix} \to ^{-1(2)}\\ &amp; \quad \to \begin{bmatrix} 2 &amp; -1 &amp; 3 &amp; 1\\ 0 &amp; 4 &amp; 4 &amp; 1\\ 0 &amp; -5 &amp; -5 &amp; 1 \end{bmatrix} \to{}^{4(3)+5(2)} \begin{bmatrix} 2 &amp; -1 &amp; 3 &amp; 1\\ 0 &amp; 4 &amp; 4 &amp; 1\\ 0 &amp; 0 &amp; 0 &amp; 9 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equan.png)It is clear that the rank of the matrix is rk *A* = 3, the number of variables is equal to 4\. Therefore, the system will have 4 − 3 = 1 free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} 2x_1- x_2+3x_3+ x_4 &amp; = &amp; 0, \\ 4x_2+4x_3+ x_4 &amp; = &amp; 0, \\ 9x_4 &amp; = &amp; 0\. \\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equao.png)As the independent variable, select *x* [3]:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; -2x_3, \\ x_2 &amp; = &amp; -x_3, \\ x_4 &amp; = &amp; 0\. \\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equap.png)

        The fundamental system of solutions is {[−2, −1, 1, 0]^(*T*)}.

    3.  (3)Write the system matrix *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 2 &amp; 4 &amp; -3\\ 3 &amp; 5 &amp; 6 &amp; -4\\ 4 &amp; 5 &amp; -2 &amp; 3\\ 3 &amp; 8 &amp; 24 &amp; -19 \end{bmatrix} \to{}^{\substack{(4)- (2)\\(2)-3(1)\\(3)-4(1)}} \begin{bmatrix} 1 &amp; 2 &amp; 4 &amp; -3 \\ 0 &amp; -1 &amp; -6 &amp; 5 \\ 0 &amp; -3 &amp; -18 &amp; 15 \\ 0 &amp; 3 &amp; 18 &amp; -15 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equaq.png)Note that the second, third and the fourth rows are proportional:![ $$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 &amp; 2 &amp; 4 &amp; -3\\ 0 &amp; -1 &amp; -6 &amp; 5 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equar.png)The rank of the matrix rk *A* = 2, the number of variables is 4. Therefore, the system will have 4 − 2 = 2 free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1+2x_2+4x_3-3x_4 &amp; = &amp; 0, \\ - x_2-6x_3+5x_4 &amp; = &amp; 0\. \end{array} \right . \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equas.png)As the independent variables, select *x* [3] and *x* [4]:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; 8x_3-7x_4, \\ x_2 &amp; = &amp; -6x_3+5x_4\. \end{array} \right . \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equat.png)

        The fundamental system of solutions is {[8, −6, 1, 0]^(*T*), [−7, 5, 0, 1]^(*T*)}.

    4.  (4)Write the system matrix *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A&amp;= \begin{bmatrix} 3 &amp; 5 &amp; 2\\ 4 &amp; 7 &amp; 5\\ 1 &amp; 1 &amp; -4\\ 2 &amp; 9 &amp; 6 \end{bmatrix} \to ^{(1)\leftrightarrow (3)} \begin{bmatrix} 1 &amp; 1 &amp; -4\\ 4 &amp; 7 &amp; 5\\ 3 &amp; 5 &amp; 2\\ 2 &amp; 9 &amp; 6 \end{bmatrix} \to{}^{\substack{(2)-4(1)\\(3)-3(1)\\(4)-2(1)}} \begin{bmatrix} 1 &amp; 1 &amp; -4 \\ 0 &amp; 3 &amp; 21 \\ 0 &amp; 2 &amp; 14 \\ 0 &amp; 7 &amp; 14 \end{bmatrix} \to{}^{(4)-(3)} \\ &amp; \quad \to \begin{bmatrix} 1 &amp; 1 &amp; -4 \\ 0 &amp; 3 &amp; 21 \\ 0 &amp; 2 &amp; 14 \\ 0 &amp; 5 &amp; 0 \end{bmatrix} \to{}^{3(3)-2(2)} \begin{bmatrix} 1 &amp; 1 &amp; -4 \\ 0 &amp; 3 &amp; 21 \\ 0 &amp; 0 &amp; 0 \\ 0 &amp; 5 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equau.png)The third row entirely consists of zero elements and can be eliminated from the system matrix.![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 1 &amp; -4\\ 0 &amp; 3 &amp; 21\\ 0 &amp; 5 &amp; 0 \end{bmatrix} \to ^{(2)\leftrightarrow (3)} \begin{bmatrix} 1 &amp; 1 &amp; -4\\ 0 &amp; 5 &amp; 0\\ 0 &amp; 3 &amp; 21 \end{bmatrix} \to{}^{5(3)-3(2)} \begin{bmatrix} 1 &amp; 1 &amp; -4\\ 0 &amp; 5 &amp; 0\\ 0 &amp; 0 &amp; 105 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equav.png)The rank of the matrix rk *A* = 3, the number of variables is 3. Therefore, the system has no free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1+ x_2- 4x_3 &amp; = &amp; 0, \\ 5x_2 &amp; = &amp; 0, \\ 105x_3 &amp; = &amp; 0\. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equaw.png)Therefore![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; 0, \\ x_2 &amp; = &amp; 0, \\ x_3 &amp; = &amp; 0\. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equax.png)

        As a result, the system has only the trivial solution: [0, 0, 0]^(*T*).

    5.  (5)Write the system matrix and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 2 &amp; 4 &amp; 6 &amp; 1\\ 1 &amp; 2 &amp; 3 &amp; 1\\ 3 &amp; 6 &amp; 9 &amp; -1\\ 1 &amp; 2 &amp; 3 &amp; 5 \end{bmatrix} \to{}^{(1)-(2)} \begin{bmatrix} 1 &amp; 2 &amp; 3 &amp; 0\\ 1 &amp; 2 &amp; 3 &amp; 1\\ 3 &amp; 6 &amp; 9 &amp; -1\\ 1 &amp; 2 &amp; 3 &amp; 5 \end{bmatrix} \to{}^{\substack{(2)- (1)\\(3)-3(1)\\(4)-(1)}} \begin{bmatrix} 1 &amp; 2 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 1\\ 0 &amp; 0 &amp; 0 &amp; -1\\ 0 &amp; 0 &amp; 0 &amp; 5 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equay.png)The second, third and fourth rows are proportional:![ $$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 &amp; 2 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equaz.png)The rank of the matrix rk *A* = 2, the number of variables is equal to four, therefore, the system will have 4 − 2 = 2 free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1+2x_2+3x_3 &amp; = &amp; 0, \\ x_4 &amp; = &amp; 0\. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equba.png)Therefore![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; -2x_2-3x_3, \\ x_4 &amp; = &amp; 0\. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbb.png)

        The fundamental system of solutions is {[−2, 1, 0, 0]^(*T*), [−3, 0, 1, 0]^(*T*)}.

    6.  (6)Write the matrix *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 2 &amp; 3\\ 2 &amp; 3 &amp; 4\\ 1 &amp; 1 &amp; 1 \end{bmatrix} \to{}^{\substack{(2)-2(1)\\(3)-(1)}} \begin{bmatrix} 1 &amp; 2 &amp; 3\\ 0 &amp; -1 &amp; -2\\ 0 &amp; -1 &amp; -2 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbc.png)The second and the third rows are proportional:![ $$\displaystyle \begin{aligned} A\to \begin{bmatrix} 1 &amp; 2 &amp; 3\\ 0 &amp; -1 &amp; -2 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbd.png)The rank of the matrix rk *A* = 2, the number of variables is equal to three. Therefore, the system will have 3 − 2 = 1 free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x+2y+3z &amp; = &amp; 0, \\ -y-2z &amp; = &amp; 0\. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Eqube.png)Therefore![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x &amp; = &amp; z, \\ y &amp; = &amp; -2z. \\ \end{array} \right .{} \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbf.png)

        The fundamental system of solutions is {[1, −2, 1]^(*T*)}.

    7.  (7)Write the system matrix *A* and bring it to the upper triangular form.![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 3 &amp; -4\\ 2 &amp; -4 &amp; 5 &amp; 7\\ 6 &amp; -12 &amp; 17 &amp; -9\\ 7 &amp; -14 &amp; 19 &amp; 17 \end{bmatrix} \to{}^{\substack{(2)-2(1)\\(3)-6(1)\\(4)-7(1)}} \begin{bmatrix} 1 &amp; -2 &amp; 3 &amp; -4\\ 0 &amp; 0 &amp; -1 &amp; 15\\ 0 &amp; 0 &amp; -1 &amp; 15\\ 0 &amp; 0 &amp; -2 &amp; 45 \end{bmatrix}.\end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbg.png)The second and the third rows are proportional:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -2 &amp; 3 &amp; -4\\ 0 &amp; 0 &amp; -1 &amp; 15\\ 0 &amp; 0 &amp; -2 &amp; 45 \end{bmatrix} \to{}^{(3)-2(2)} \begin{bmatrix} 1 &amp; -2 &amp; 3 &amp; -4\\ 0 &amp; 0 &amp; -1 &amp; 15\\ 0 &amp; 0 &amp; 0 &amp; 15 \end{bmatrix}.\end{aligned} $$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbh.png)The rank of the matrix rk *A* = 3, the number of variables is equal to four. Therefore, the system will have 4 − 3 = 1 free variables. Write the resulting equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1-2x_2+3x_3- 4x_4 &amp; = &amp; 0, \\ - x_3+15x_4 &amp; = &amp; 0, \\ 15x_4 &amp; = &amp; 0\. \\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbi.png)Therefore![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x_1 &amp; = &amp; 2x_2, \\ x_3 &amp; = &amp; 0, \\ x_4 &amp; = &amp; 0\. \\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_3_Chapter/480021_1_En_3_Chapter_TeX_Equbj.png)

    The fundamental system of solutions has the form {[2, 1, 0, 0]^(*T*)}.

Footnotes[1](#480021_1_En_3_Chapter.xhtml_Fn1_source)[2](#480021_1_En_3_Chapter.xhtml_Fn2_source)[3](#480021_1_En_3_Chapter.xhtml_Fn3_source)[4](#480021_1_En_3_Chapter.xhtml_Fn4_source)[5](#480021_1_En_3_Chapter.xhtml_Fn5_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_4](https://doi.org/10.1007/978-3-030-61541-3_4)

# 4. Complex Numbers and Matrices

Sergei Kurgalin^([1](#480021_1_En_4_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_4_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

As was already mentioned in Chap. [1](#480021_1_En_1_Chapter.xhtml), complex numbers may appear as matrix elements. Moreover, the characteristics of real matrices (such as eigenvalues, see Chap. [5](#480021_1_En_5_Chapter.xhtml) “Vector Spaces” on page 226) in some cases appear to be complex. In this connection, let us discuss the methods of algebra of complex numbers.

**Complex number** *z* is an ordered pair of real numbers (*a*, *b*), where ![ $$a,b\in \mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq5.png). The first number *a* is called the **real part**     of the complex number *z* = (*a*, *b*) and is denoted by symbol Re *z*, while the second number of the pair *b* is called the **imaginary part**     *z* and is denoted by Im *z* [[24](#480021_1_En_4_Chapter.xhtml_CR24)].

A complex number of the form (*a*, 0), where the imaginary part is zero, is identified with the real number *a*, i.e. (*a*, 0) ≡ *a*. This allows considering the set of all real numbers  ![ $$\mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq6.png) as a subset of a set of complex numbers  ![ $$\mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq7.png).

Two complex numbers *z* [1] = (*a* [1], *b* [1]) and *z* [2] = (*a* [2], *b* [2]) are considered equal  if and only if their real and imaginary parts are pairwise equal: *z* [1] = *z* [2] ⇔ *a* [1] = *a* [2], *b* [1] = *b* [2].

## 4.1 Arithmetic Operations with Complex Numbers

On the set ![ $$\mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq8.png) are defined the operations of addition and multiplication of complex numbers. **Sum**   of complex numbers *z* [1] = (*a* [1], *b* [1]) and *z* [2] = (*a* [2], *b* [2]) is the complex number *z*, equal to *z* [1] + *z* [2] = (*a* [1] + *a* [2], *b* [1] + *b* [2]). **Product**   of numbers *z* [1] = (*a* [1], *b* [1]) and *z* [2] = (*a* [2], *b* [2]) is such a complex number *z* = (*a*, *b*), that *a* = *a* [1] *a* [2] − *b* [1] *b* [2], *b* = *a* [1] *b* [2] + *a* [2] *b* [1].

The pair (0, 1) is of the greatest importance in the operations with complex numbers; it is denoted by (0, 1) ≡ *i* and is called **imaginary unit** . The basic property of the imaginary unit consists in that *i* ² = *i* ⋅ *i* = (0, 1) ⋅ (0, 1) = (−1, 0), or *i* ² = −1.

A complex number of the form *z* = (0, *b*) is called **purely imaginary** . Since (0, *b*) = (*b*, 0) ⋅ (0, 1), then the purely imaginary number *z* is presentable in the form of the product *z* = *bi*.

Any complex number can be presented in the form![ $$\displaystyle \begin{aligned} z = (a,b) = (a,0) + (0,b) = (a,0) + (b,0)\cdot(0,1) = a + ib. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equa.png)

Such a notation is referred to as the **algebraic form** of a complex number. This allows considering *i* as a factor, whose square is equal to − 1, and performing operations with complex numbers in the same manner as with algebraic polynomials, in intermediate calculations assuming *i* ² = −1.

Example 4.1Let *z* [1] = 2 + 5*i*, *z* [2] = −3 + 2*i*. Then, the addition of these numbers will result in a complex number![ $$\displaystyle \begin{aligned} z_1+z_2 = (2+5i) + (-3+2i) = (2-3)+(5+2)i = -1+7i. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ1.png)(4.1)The product of the numbers *z* [1] and *z* [2] is computed by multiplying the expressions (2 + 5*i*) and (−3 + 2*i*) as polynomials with regard to the equality *i* ² = −1:![ $$\displaystyle \begin{aligned} z_1z_2 &amp;{}= (2+5i)(-3+2i) = 2(-3)+2(2i)-3(5i)+(5i)(2i){}\notag\\ &amp;{}= -6+4i-15i+10i^2=-6-10+(4-15)i = -16-11i. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ2.png)(4.2)![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq9.png)

A complex number *z* ^∗ = (*a*, −*b*) = *a* − *ib* is called a **conjugate** of the complex number *z* = (*a*, *b*) = *a* + *ib*. There is one more frequent notation of a conjugate—![ $$\overline {z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq10.png). If the coefficients of the polynomial *p*(*z*) are real, the equality (*p*(*z*))^∗ = *p*(*z* ^∗) is valid.

It is convenient to present the number *z* = *a* + *ib* as the point (*x*, *y*) of a plane with Cartesian coordinates *x* = *a* and *y* = *b*. Correlate each complex number *z* with a point with coordinates (*x*, *y*) (and a position vector , connecting the origin of coordinates with this point). Such a plane  is denoted by and is referred to as **complex plane** (see Fig. [4.1](#480021_1_En_4_Chapter.xhtml_Fig1)). Note that geometric interpretation of complex numbers is sometimes referred to as the **Argand** ^([^(18)](#fn18)) **diagram** .![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig1_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Fig1_HTML.png)

Fig. 4.1

Representation of the number *z* on a complex plane

Many applications widely use a **trigonometric form** of the complex number *z*. Let us introduce the polar coordinate system  so that the pole is at the origin of Cartesian system  (*x*, *y*). The axis of the polar system  will be directed along the positive direction of the axis *Ox*.

In this case, Cartesian and polar coordinates of an arbitrary point other than the origin of coordinates are related by the formulae![../images/480021_1_En_4_Chapter/480021_1_En_4_Equb_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equb_HTML.png)As a result, we obtain a trigonometric form  of the number *z*![ $$\displaystyle \begin{aligned} z = (x, y) = x + iy= \rho(\cos\varphi + i\sin\varphi). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equc.png)

The value *ρ* is called **modulus** , and *φ*—**argument** of the complex number *z* and denoted *ρ* = |*z*|, *φ* = arg *z*. It should be noted that the argument *φ* is ambiguously determined: instead of the value *φ* we can take the value *φ* + 2*πk*, where ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq11.png). If arg *z* is chosen in such a way that ![ $$-\pi &lt;\mathrm {arg}\,z\leqslant \pi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq12.png), then such a value is called the **principal**   value of the argument.

For the numbers ![ $$z_1=\rho _1(\cos \varphi _1+i\sin \varphi _1)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq13.png) and ![ $$z_2=\rho _2(\cos \varphi _2+i\sin \varphi _2)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq14.png), specified in the trigonometric form,![ $$\displaystyle \begin{aligned} z_1 z_2&amp;=\rho_1\rho_2(\cos{}(\varphi_1+\varphi_2)+i\sin{}(\varphi_1+\varphi_2)),\\ {} \dfrac{z_1}{z_2}&amp;=\dfrac{\rho_1}{\rho_2}(\cos{}(\varphi_1-\varphi_2)+i\sin{}(\varphi_1-\varphi_2)), \;\,\rho_2\neq 0\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equd.png)Geometric illustration of the sum and the product of complex numbers is shown in Fig. [4.2](#480021_1_En_4_Chapter.xhtml_Fig2). For any ![ $$z_1,z_2\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq15.png), the position vector of the sum *z* [1] + *z* [2] is equal to the sum of the position vectors  of the summands *z* [1] and *z* [2]. The position vector  of the product *z* [1] *z* [2] is obtained by rotating the position vector of the number *z* [1] by the angle of ![ $$\arg z_2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq16.png) counter-clockwise and extending by |*z* [2]| times.![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig2_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Fig2_HTML.png)

Fig. 4.2

Sum is the panel (**a**), and product is the panel (**b**) complex numbers *z* [1] and *z* [2]

**Euler’s** ^([^(19)](#fn19)) **formula** relates the exponential function  of the imaginary argument with trigonometric functions  of the imaginary part of the argument:![ $$\displaystyle \begin{aligned} e^{i\varphi}=\cos\varphi+i\sin\varphi. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Eque.png)This is why we can introduce one more notation of the complex number, namely, **exponential** : *z* = *ρe* ^(*iφ*). The exponential notation is convenient for operations of multiplication, division, raising to a power and extraction of root. For example, the *n*-th power of the number *z* can be presented in the form![ $$\displaystyle \begin{aligned} z^n=(\rho e^{i\varphi})^n=\rho^n e^{in\varphi}=\rho^n (\cos n\varphi+i\sin n\varphi) \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equf.png)for all integer values *n*.An important consequence of the obtained formula![ $$\displaystyle \begin{aligned} (\cos\varphi+i\sin\varphi)^n = \cos n\varphi+i\sin n\varphi \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equg.png)is associated with the name of **de Moivre**.^([^(20)](#fn20))The *n*-th root  of ![ $$z=\rho (\cos \varphi +i\sin \varphi )$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq17.png) can be calculated as![ $$\displaystyle \begin{aligned} \sqrt[\leftroot{2}n]{z}\equiv z^{1/n}=\left[\rho(\cos{}(\varphi+2\pi k)+i\sin{}(\varphi+2\pi k))\right]^{1/n}\!,\quad k\in\mathbb{Z}, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equh.png)or, after applying Euler’s formula,![ $$\displaystyle \begin{aligned} \sqrt[\leftroot{2}n]{z}=\rho^{1/n}\Big(\cos\Big(\dfrac{\varphi+2\pi k}{n}\Big)+i\sin\Big(\dfrac{\varphi+2\pi k}{n}\Big)\Big),\quad k=0,1,\dots, n-1\. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equi.png)

Here we obtain *n* possible values of the *n*-th root for *k* = 0, 1, …, *n* − 1\. Other acceptable *k* do not result in new values of ![ $$\sqrt [\leftroot {2}n]{z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq18.png). For example, for *k* = *n* the argument is arg *z* = *φ*∕*n* + 2*π* and differs from the case *k* = 0 by 2*π*, which corresponds to the complex number equal to it.

Example 4.2

Denote roots  of the equation *z* ^(*n*) = 1, where *n* is a natural number, by *ω* [*k*], *k* = 0, …, *n* − 1\. Prove that on a complex plane the points corresponding to the values *ω* [*k*] are located at the vertices of a regular *n*-gon, inscribed in a unit circle, whose centre is located at the origin of coordinates [[24](#480021_1_En_4_Chapter.xhtml_CR24)].

ProofAccording to the introduced definition,![ $$\displaystyle \begin{aligned} \omega_k=(e^{2\pi i})^{k/n}=e^{2\pi i k/n},\quad k=0,1,\dots,n-1\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ3.png)(4.3)In particular, for *n* = 4 we have the following values ![ $$\sqrt [\leftroot {2}4]{1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq19.png):![ $$\displaystyle \begin{aligned} \omega_k=(e^{2\pi i})^{k/4}=e^{\pi i k/2},\quad k\in\{0,1,2,3\}, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ4.png)(4.4)or, after computing the complex exponents:![ $$\displaystyle \begin{aligned} \omega_k=1,\, i,\, -1,\, -i. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ5.png)(4.5)Modulus of the complex number *ω* [*k*] = *e* ^(2*πik*∕*n*) is equal to one for all values of the variable *k*, and the argument is equal to ![ $$\arg \omega _k\,=2\pi k/n$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq20.png), *k* = 0, 1, …, *n* − 1\. Thereby, we can conclude that the *n*-th roots of one are located on the unit circle *C*, and the first root *ω* [0], associated with *k* = 0, lies in the real axis, and *ω* [*k*] divide the circle by *n* arcs of the same length (see the example for the instance *n* = 9 in Fig. [4.3](#480021_1_En_4_Chapter.xhtml_Fig3)). ![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq21.png)![../images/480021_1_En_4_Chapter/480021_1_En_4_Fig3_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Fig3_HTML.png)

Fig. 4.3

Location of the roots of the *n*-th power of one on the unit circle for *n* = 9

## 4.2 Fundamental Theorem of Algebra

Theorem 4.1 (Fundamental Theorem of Algebra)

States that *any polynomial of a non-zero degree with complex coefficients has a complex root* [[43](#480021_1_En_4_Chapter.xhtml_CR43)]. This is why an arbitrary polynomial with real (or complex) coefficients always has some root ![ $$z\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq22.png).

Each polynomial of degree *n*![ $$\displaystyle \begin{aligned} p(z)=c_n z^n+c_{n-1}z^{n-1}+\dots+c_0, \;\;\, c_i\in\mathbb{C} \text{ for } i=0,1,\dots,n,\,\,c_n\neq 0, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equj.png)can uniquely (accurate to the order of cofactors) be expanded into the product![ $$\displaystyle \begin{aligned} p(z)=c_n (z-z_1)^{m_1}(z-z_2)^{m_2}\dots (z-z_k)^{m_k}, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equk.png)where *z* [*i*] is a root of the polynomial *p*(*z*) with a multiplicity of *m* [*i*], ![ $$1\leqslant i\leqslant k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq23.png).

For polynomials with degree  lower than the fifth, we can always find the roots having expressed them by arithmetic operations or arithmetic roots of an arbitrary multiplicity, or **radicals**. The method for calculating the cubic polynomial’s roots was suggested by **Cardanus** ^([^(21)](#fn21)) (see Sect. [4.3](#480021_1_En_4_Chapter.xhtml_Sec3) below), of the fourth degree polynomial—**Ferrari**.^([^(22)](#fn22)) However, there are no common methods for finding roots of polynomials of higher degrees, according to next theorem:

Theorem 4.2 (Abel^([^(23)](#fn23))–Ruffini^([^(24)](#fn24)) Theorem  )

*Any arbitrary equation of degree n for* ![ $$n\geqslant 5$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq24.png) *is unsolvable in radicals.* 

## 4.3 Cardano Formula

In order to determine the roots of the cubic equation![ $$\displaystyle \begin{aligned} a z^3 + b z^2+ cz + d = 0, \quad \text{ where } a,b,c,d\in\mathbb{C}, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ6.png)(4.6)proceed as follows. Using the change of the variable ![ $$z=y-\dfrac {b}{3a}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq25.png) the equation is brought to a **canonical form**  ![ $$\displaystyle \begin{aligned} y^3+py+q=0,\quad p,q\in \mathbb{C}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ7.png)(4.7)By **Cardano formula** , the roots of the cubic equation *y* [1], *y* [2], *y* [3] in the canonical form are equal [[33](#480021_1_En_4_Chapter.xhtml_CR33)]![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ8_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ8_HTML.png)(4.8)![ $$\displaystyle \begin{aligned} y_2 &amp;=-\dfrac{\alpha+\beta}{2}+i\sqrt{3}\cdot\dfrac{\alpha-\beta}{2},{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ9.png)(4.9)![ $$\displaystyle \begin{aligned} y_3 &amp;=-\dfrac{\alpha+\beta}{2}-i\sqrt{3}\cdot\dfrac{\alpha-\beta}{2},{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ10.png)(4.10)where![ $$\displaystyle \begin{aligned} \alpha &amp; =\sqrt[\leftroot{2}3]{-\dfrac{q}{2}+\sqrt{Q}}, \\ {} \beta &amp; =\sqrt[\leftroot{2}3]{-\dfrac{q}{2}-\sqrt{Q}}, \\ {} Q &amp; =\left(\dfrac{p}{3}\right)^3 +\left(\dfrac{q}{2}\right)^2\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equl.png)

Using these relations, one should for each of the three values of the cube root of *α* take that value of the root *β*, for which the equality *αβ* = −*p*∕3 is valid.

Example 4.3

Find the roots of the equation *z* ³ − 5*z* ² + 9*z* − 5 = 0, using the Cardano formula.

SolutionReplace the variable ![ $$z=y+\dfrac {5}{3}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq26.png). We obtain the cubic equation in the canonical form![ $$\displaystyle \begin{aligned} y^3+\dfrac{2}{3}y+\dfrac{20}{27}=0, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ11.png)(4.11)here ![ $$p=\dfrac {2}{3}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq27.png), ![ $$q=\dfrac {20}{27}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq28.png). Further using Cardano formula ([4.8](#480021_1_En_4_Chapter.xhtml_Equ8))–([4.10](#480021_1_En_4_Chapter.xhtml_Equ10)):![ $$\displaystyle \begin{aligned} &amp;Q=\left(\dfrac{p}{3} \right)^3+\left(\dfrac{q}{2} \right)^2=\dfrac{4}{27},\\ {} &amp;\alpha,\beta=\sqrt[\leftroot{2}3]{-\dfrac{10}{27}\pm\sqrt{\dfrac{4}{27}}}= \dfrac{1}{3}\sqrt[\leftroot{2}3]{-10\pm 6\sqrt{3}}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equm.png)Let ![ $$\alpha =\dfrac {1}{3}\sqrt [\leftroot {2}3]{6\sqrt {3}-10}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq29.png), then, in order for the condition *αβ* = −*p*∕3 to be satisfied, we choose ![ $$\beta =-\dfrac {1}{3}\sqrt [\leftroot {2}3]{6\sqrt {3}+10}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq30.png). The roots of the equation will have the form![ $$\displaystyle \begin{aligned} &amp;y_1=\dfrac{1}{3}\left(\sqrt[\leftroot{2}3]{6\sqrt{3}-10}- \sqrt[\leftroot{2}3]{6\sqrt{3}+10}\right)\!;\\ &amp;y_2=-\dfrac{1}{6}\left(\sqrt[\leftroot{2}3]{6\sqrt{3}-10} -\sqrt[\leftroot{2}3]{6\sqrt{3}+10}\right)+\dfrac{i\sqrt{3}}{6}\left(\sqrt[\leftroot{2}3]{6\sqrt{3}-10}+\sqrt[\leftroot{2}3]{6\sqrt{3}+10}\right)\!;\\ &amp;y_3=-\dfrac{1}{6}\left(\sqrt[\leftroot{2}3]{6\sqrt{3}-10} -\sqrt[\leftroot{2}3]{6\sqrt{3}+10}\right)-\dfrac{i\sqrt{3}}{6}\left(\sqrt[\leftroot{2}3]{6\sqrt{3}-10}+\sqrt[\leftroot{2}3]{6\sqrt{3}+10}\right)\!. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equn.png)The obtained expressions can be simplified, if we note that the equality ![ $$6\sqrt {3}\pm 10=(\sqrt {3}\pm 1)^3$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq31.png) is valid. Then ![ $$\sqrt [\leftroot {2}3]{6\sqrt {3}\pm 10}=\sqrt {3}\pm 1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq32.png), and![ $$\displaystyle \begin{aligned} &amp;y_1=\dfrac{1}{3}\left(\sqrt{3}-1-(\sqrt{3}+1)\right)=-\dfrac{2}{3};\\ &amp;y_2=-\dfrac{1}{6}\left(\sqrt{3}-1-(\sqrt{3}+1)\right)+\dfrac{i\sqrt{3}}{6}\left(\sqrt{3}-1+\sqrt{3}+1\right)=\dfrac{1}{3}+i;\\ &amp;y_3=-\dfrac{1}{6}\left(\sqrt{3}-1-(\sqrt{3}+1)\right)-\dfrac{i\sqrt{3}}{6}\left(\sqrt{3}-1+\sqrt{3}+1\right)=\dfrac{1}{3}-i. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equo.png)

Returning to the original variable ![ $$z=y+\dfrac {5}{3}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq33.png), we obtain *z* [1] = 1, *z* [2] = 2 + *i*, *z* [3] = 2 − *i*. ![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq34.png)

## 4.4 Complex Coefficient Matrices

Among the complex coefficient matrices, classes of Hermitian and unitary matrices play a special role in algebra and its applications.

### 4.4.1 Hermitian Matrices

Consider the matrix *Z*, containing the complex elements *Z* = (*z* [*ij*]), where *i* = 1, 2, …, *m*, *j* = 1, 2, …, *n*. **Hermitian conjugate** matrix relative to *Z* is the matrix *Z* ^(*H*), whose elements are equal to![ $$\displaystyle \begin{aligned} z_{ij}^H = z_{ji}^*. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ12.png)(4.12)In order to obtain Hermitian conjugate matrix, the operations of transposition and complex conjugation are applied to the initial matrix. The mentioned operations are independent and can be executed in any sequence.Example 4.4A Hermitian conjugate matrix relative to ![ $$Z=\begin {bmatrix}1+i &amp; 2+3i \\ -1 &amp; 5-4i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq35.png)is the matrix![ $$\displaystyle \begin{aligned} Z^H = \left( \begin{bmatrix} 1+i &amp; 2+3i \\ -1 &amp; 5-4i \end{bmatrix}^T\right)^*= \left( \begin{bmatrix} 1+i &amp; -1 \\ 2+3i &amp; 5-4i \end{bmatrix}\right)^*= \begin{bmatrix} 1-i &amp; -1 \\ 2-3i &amp; 5+4i \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ13.png)(4.13)![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq36.png)Note

Often, for designation of a Hermitian conjugate matrix, the notations *Z* ^† or *Z* ^+ are used.

Let us enumerate the main properties of the Hermitian conjugation operation:

1.  1.

    *I* ^(*H*) = *I*;

2.  2.

    ![ $$(Z_1+Z_2)^H=Z_1^H+Z_2^H$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq37.png);

3.  3.

    ![ $$(\lambda Z)^H = \lambda ^* Z^H \quad \forall \lambda \in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq38.png);

4.  4.

    (*Z* ^(*H*))^(*H*) = *Z*;

5.  5.

    if *A* ^(−1) exists, then ![ $$\left (A^{-1}\right )^H = \left (A^H\right )^{-1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq39.png);

6.  6.

    ![ $$\det A^H = \det A^* = (\det A)^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq40.png).

Theorem 4.3*If for the complex matrices Z* [1] *and Z* [2] *the product Z* [1] *Z* [2] *is determined, then*![ $$\displaystyle \begin{aligned} (Z_1Z_2)^H = Z_2^H Z_1^H.{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ14.png)(4.14)ProofThe validity of the theorem follows from the property of the matrix product transposition (see Problem [1.​3](#480021_1_En_1_Chapter.xhtml)):![ $$\displaystyle \begin{aligned} (Z_1Z_2)^T = Z_2^T Z_1^T.{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ15.png)(4.15)With the help of Eq. ([4.15](#480021_1_En_4_Chapter.xhtml_Equ15)) we obtain a chain of equalities![ $$\displaystyle \begin{aligned} (Z_1Z_2)^H = ((Z_1Z_2)^T)^* = (Z_2^T Z_1^T)^* = (Z_2^T)^*(Z_1^T)^* = Z_2^H Z_1^H, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ16.png)(4.16)which proves the identity ([4.14](#480021_1_En_4_Chapter.xhtml_Equ14)).

Among complex matrices, Hermitian matrices are very widely used. **Hermitian** matrix is a square matrix, where *Z* ^(*H*) = *Z*. A respective condition for the elements of such a matrix: ![ $$\forall i,j\; (z_{ij}=z_{ji}^*)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq41.png). In other words, the Hermitian matrix coincides with its Hermitian-conjugated.

Example 4.5The matrix ![ $$Z=\begin {bmatrix} 1 &amp; -3-i \\-3+i &amp; 1\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq42.png) is Hermitian, as is easy to see. Let us verify it.![ $$\displaystyle \begin{aligned} Z^H = \left( \begin{bmatrix} 1 &amp; -3-i \\ -3+i &amp; 1 \end{bmatrix}^T\right)^*= \left( \begin{bmatrix} 1 &amp; -3+i \\ -3-i &amp; 1 \end{bmatrix}\right)^*= \begin{bmatrix} 1 &amp; -3-i \\ -3+i &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ17.png)(4.17)

Recall that applying the complex conjugation operation to a real number does not change this number. ![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq43.png)

Note

Hermitian matrices are also referred to as **self-adjoint** matrices. The theory of self-adjoint matrices is widely used in modern physics [[44](#480021_1_En_4_Chapter.xhtml_CR44)].

### 4.4.2 Unitary Matrices

A square matrix *U* with complex elements is called **unitary** , of the condition *U* ^(*H*) *U* = *I* is met. The condition of unitarity can be written in other equivalent forms as follows:![ $$\displaystyle \begin{aligned} UU^H=I\quad \text{ or }\quad U^H=U^{-1}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ18.png)(4.18)Example 4.6Prove that the matrix ![ $$Z=\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 &amp; 1 \\ -i &amp; i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq44.png) is unitary. To do this, compute the product *Z* ^(*H*) *Z*:![ $$\displaystyle \begin{aligned} Z^H Z = \dfrac{1}{\sqrt{2}} \left( \begin{bmatrix} 1 &amp; 1 \\ -i &amp; i \end{bmatrix}\right)^H \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ -i &amp; i \end{bmatrix}= \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; i \\ 1 &amp; -i \end{bmatrix} \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ -i &amp; i \end{bmatrix}= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ19.png)(4.19)Therefore, *Z* is a unitary matrix. ![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq45.png)Theorem 4.4

*The determinant of a unitary matrix is a complex number whose modulus is equal to one.*

Proof

See in Problem [**4.51**](#480021_1_En_4_Chapter.xhtml_Par292) .

There is a close connection between unitary and Hermitian matrices: each unitary matrix *A* is presented in the form ![ $$A=\exp (iB)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq46.png), where *B* is a Hermitian matrix [[26](#480021_1_En_4_Chapter.xhtml_CR26)].

## 4.5 Fundamentals of Quantum Computing

In quantum computers  , for implementation of computing, processes of a quantum nature are used manifested in experiments with objects of the microcosm—elementary particles, atoms, molecules, molecular clusters, etc. The description of such processes is based on the application of complex numbers and complex matrices.

As is well known, the basic notion of classical information theory is **bit** [[18](#480021_1_En_4_Chapter.xhtml_CR18)]. A classical bit takes the values 0 or 1 (and no other).

Qubit (quantum bit) is the smallest element that executes the information storage function in a quantum computer [[6](#480021_1_En_4_Chapter.xhtml_CR6), [54](#480021_1_En_4_Chapter.xhtml_CR54), [75](#480021_1_En_4_Chapter.xhtml_CR75)].

**Qubit** is a quantum system ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq47_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq47_HTML.gif) that allows two states: ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq48_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq48_HTML.gif) and ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq49_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq49_HTML.gif) [[54](#480021_1_En_4_Chapter.xhtml_CR54)]. In accordance with the so-called bra-ket (bracket) Dirac^([^(25)](#fn25)) notation  , the symbols ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq50_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq50_HTML.gif) or ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq51_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq51_HTML.gif) are read as “ket 0” and “ket 1”, respectively. The brackets ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq52_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq52_HTML.gif) show that *ψ* is some state of the quantum system  .

The fundamental difference between the classical bit and the qubit consists in that the qubit can be in a state different from ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq53_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq53_HTML.gif) or ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq54_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq54_HTML.gif). The arbitrary state of the qubit is defined by the linear combination of basic states:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ20_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ20_HTML.png)(4.20)where the complex coefficients *u* and *v* satisfy the following condition:![ $$\displaystyle \begin{aligned} |u|{}^2+|v|{}^2 = 1.{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ21.png)(4.21)The mathematical description of the basic states reduces to their representation in matrix form:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ22_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ22_HTML.png)(4.22)Based on the presentation ([4.22](#480021_1_En_4_Chapter.xhtml_Equ22)) the arbitrary state of the qubit is written as![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ23_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ23_HTML.png)(4.23)A system of two qubits is set by a linear combination of basic states![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ24_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ24_HTML.png)(4.24)Similarly are introduced the states![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ25_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ25_HTML.png)(4.25)of several interacting qubits. Such quantum states are called **computational basis states** or, for short, **basis states** .

For changing the state of a quantum system, quantum operations are used referred to as **gates** (quantum gate). Thus, the gates perform logical operations with qubits. Note that the change of the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq55_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq55_HTML.gif) in time is also referred to as the **evolution**   of the quantum system.

An important step of quantum algorithms is the procedure of **measurement of state** . When the qubit state is measured, it randomly passes to one of its states: ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq56_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq56_HTML.gif) or ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq57_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq57_HTML.gif). Therefore, the complex coefficients *u* and *v* from the qubit definition ([4.20](#480021_1_En_4_Chapter.xhtml_Equ20)) are associated with probability to get the value 0 or 1 when its state is measured. According to the postulates of quantum theory, the probabilities of passing to the states ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq58_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq58_HTML.gif) and ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq59_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq59_HTML.gif) are equal to |*u*|² and |*v*|², respectively. In this connection, the equality ([4.21](#480021_1_En_4_Chapter.xhtml_Equ21)) reflects the probability conservation law. After the measurement, the qubit passes to the basic state, complying with the classical result of measurement. Generally speaking, the probabilities of getting the result 0 and 1 are different for different states of the quantum system.

In other words, the quantum computing is a sequence of simple form operations with the collection of the interacting qubits. In the final step of the quantum computing procedure, the state of the quantum system is measured and a conclusion about the computing result is made. The measurement makes it possible to obtain, at a macroscopic level, the information about the quantum state. The peculiarity of the quantum measurements is their irreversibility, which radically differentiates the quantum computing from the classical one.

A quantum system, formed by *N* two-level elements, has Σ(*N*) = 2^(*N*) independent states. The key point of functioning of such a system is the interaction of separate qubits with each other. The number of states Σ(*N*) grows exponentially with the growth of the quantum system, which allows solving practical problems of a very high asymptotic complexity (see section “Estimation of Algorithm Efficiency” on page 13). For example, an efficient quantum algorithm of prime factorization is known, which is very important for cryptography. As a result, the quantum algorithms provide exponential or polynomial acceleration in comparison with the classical solution methods for many problems.

Unfortunately, no full-function quantum computer has been created yet, although many of its elements have already been built and studied at the leading world’s laboratories [[72](#480021_1_En_4_Chapter.xhtml_CR72)]. The main obstacle to the development of quantum computing is instability of a system of many qubits. The more qubits are united into an entangled system, the more effort is required to ensure smallness of the number of measurement errors. Nevertheless, the history of quantum computer development demonstrates an enormous potential laid in the uniting of quantum theory and algorithm theory.

Prior to proceeding to describing the basic quantum operations with qubits, let us introduce the notion of the Pauli^([^(26)](#fn26)) matrices  and the Dirac matrices  .

### 4.5.1 Pauli Matrices and Dirac Matrices

The matrices *σ* [1], *σ* [2] and *σ* [3]![ $$\displaystyle \begin{aligned} \sigma_1 = \begin{bmatrix} 0 &amp; 1\\ 1 &amp; 0 \end{bmatrix},\quad \sigma_2 = \begin{bmatrix} 0 &amp; -i \\ i &amp; 0 \end{bmatrix},\quad \sigma_3 = \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; -1 \end{bmatrix}{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ26.png)(4.26)are called the **Pauli matrices** . They are widely used in quantum theory for describing half-integer spin particles, for example, an electron. (Spin is a quantum property of an elementary particle, intrinsic angular momentum [[44](#480021_1_En_4_Chapter.xhtml_CR44)]. So, electrons, protons and neutrino have half-integer spin; spin of photons and gravitons is integer).The following properties are valid for the Pauli matrices.

1.  1.The Pauli matrices are Hermitian and unitary:![ $$\displaystyle \begin{aligned} \forall k\in\{1,2,3\}\quad \sigma_k = \sigma_k^H = \sigma_k^{-1}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ27.png)(4.27)
2.  2.∀*k* ∈{1, 2, 3} the square of the Pauli matrix is equal to the identity matrix:![ $$\displaystyle \begin{aligned} \sigma_i^2 = \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ28.png)(4.28)
3.  3.∀*i*, *j* ∈{1, 2, 3} the equalities are valid![ $$\displaystyle \begin{aligned} \sigma_i\sigma_j+\sigma_j\sigma_i = 2\delta_{ij}\! \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ29.png)(4.29)

Sometimes, in linear algebra and its applications, one has to use matrices split into rectangular parts or blocks [[25](#480021_1_En_4_Chapter.xhtml_CR25), [47](#480021_1_En_4_Chapter.xhtml_CR47)]. Consider the rectangular matrix *A* = (*a* [*ij*]), where ![ $$1\leqslant i\leqslant m$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq60.png), ![ $$1\leqslant j\leqslant n$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq61.png). Let *m* = *m* [1] + *m* [2], *n* = *n* [1] + *n* [2].

Let us draw horizontal and vertical lines and split the matrix *A* into four rectangular blocks:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ30_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ30_HTML.png)(4.30)Thus, the matrix *A* is presented in the form of a **block matrix** , consisting of the blocks *B* [11], *B* [12], *B* [21], *B* [22] of size *m* [1] × *n* [1], *m* [1] × *n* [2], *m* [2] × *n* [1], *m* [2] × *n* [2], respectively.As an example of block matrix setting, we provide the definition of the Dirac matrices. Four **Dirac matrices** *α* [1], *α* [2], *α* [3], *β* are part of the equation named after him [[4](#480021_1_En_4_Chapter.xhtml_CR4)], for a half-integer spin relativistic particle, and are expressed in terms of the Pauli matrix *σ* [*k*], *k* = 1, 2, 3, as follows:![ $$\displaystyle \begin{aligned} \alpha_k = \begin{bmatrix} O &amp; \sigma_k \\ \sigma_k &amp; O \end{bmatrix},\quad \beta = \begin{bmatrix} I &amp; O \\ O &amp; -I \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ31.png)(4.31)where *O* is a non-zero matrix of size 2 × 2, *I* is an identity matrix of the same size. (Relativistic are the particles whose velocity is close to the light velocity.)Each of the Dirac matrices has a Hermitian property and a unitary property. Moreover, for all *l*, *m* ∈{1, 2, 3} the equalities are valid:![ $$\displaystyle \begin{aligned} \alpha_l \alpha_m + \alpha_m \alpha_l &amp; = 2\delta_{lm}I,{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ32.png)(4.32)![ $$\displaystyle \begin{aligned} \alpha_l \beta + \beta \alpha_l &amp; = O.{} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ33.png)(4.33)Note that the size of the matrices *I* and *O* in formulae ([4.32](#480021_1_En_4_Chapter.xhtml_Equ32)) and ([4.33](#480021_1_En_4_Chapter.xhtml_Equ33)) is equal to 4 × 4.

### 4.5.2 Basic Operations with Qubits

Consider the basic operations with qubits.

The influence of a quantum gate on the qubit ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq62_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq62_HTML.gif) is exerted by applying a **quantum-mechanical operator**  , for example, ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq63_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq63_HTML.gif) [[67](#480021_1_En_4_Chapter.xhtml_CR67), [72](#480021_1_En_4_Chapter.xhtml_CR72)]. The operators may be presented in the form of unitary matrices. In particular, the evolution of a single qubit is described by a unitary matrix of size 2 × 2.

Successive application of the series of operators *U* [1], *U* [2], …, *U* [*n*] to one qubit is equivalent to the influence of the operator *W*, whose matrix is a product of the matrices *U* [1] *U* [2]…*U* [*n*] [[54](#480021_1_En_4_Chapter.xhtml_CR54)]:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ34_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ34_HTML.png)(4.34)Such operator *W* is called a **composition** of operators *U* [1], *U* [2],…, *U* [*n*]. As a consequence of non-commutativity of the matrix multiplication operation in the general case the sequence of applying the quantum gates is of importance.Example 4.7

Let us show that the application of the operator *σ* [3] (see definition ([4.26](#480021_1_En_4_Chapter.xhtml_Equ26))) to the qubit in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq64_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq64_HTML.gif) transfers it to the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq65_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq65_HTML.gif).

ProofWrite the qubit ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq66_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq66_HTML.gif) in matrix representation:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ35_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ35_HTML.png)(4.35)Define the action of *σ* [3] on this quantum state:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ36_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ36_HTML.png)(4.36)

![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq67.png)

Graphic representation of quantum operations in the form schemes or diagrams (quantum circuit) is widely used.

Some quantum-mechanical operator *U* that transforms a single qubit (one qubit gate) is represented as follows:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equp_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equp_HTML.png)

The sequence of steps of quantum algorithms corresponds to the direction on the diagram from left to right.

In Table [4.1](#480021_1_En_4_Chapter.xhtml_Tab1) the gates  are enumerated that transform one qubit, and the matrix representations of these gates.Table 4.1

One qubit operations

![../images/480021_1_En_4_Chapter/480021_1_En_4_Figa_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Figa_HTML.png)

Let us show the method of computing a quantum operation matrix based on its action on the basic vectors.

Hadamard^([^(27)](#fn27)) gate transforms the system’s state by the rule:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ37_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ37_HTML.png)(4.37)![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ38_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ38_HTML.png)(4.38)Therefore, the arbitrary state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq68_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq68_HTML.gif) will in this case change as follows:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ39_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ39_HTML.png)(4.39)Thus, the Hadamard element is presented by the matrix ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix}1 &amp; 1 \\ 1 &amp; -1\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq69.png).Obviously, in order to execute complex algorithms, the qubits must interact with each other and exchange information. In this connection, of particular importance are the logical operations that affect two or more qubits. In Table [4.2](#480021_1_En_4_Chapter.xhtml_Tab2), the most important gates are enumerated, that transform the state of two qubits.Table 4.2

Two qubits operations

![../images/480021_1_En_4_Chapter/480021_1_En_4_Figb_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Figb_HTML.png)Example 4.8Let us determine how the qubit ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq70_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq70_HTML.gif) is transformed under the action of two applications of the Hadamard element:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equq_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equq_HTML.png)SolutionAs shown above, in matrix representation, the Hadamard element is described by the matrix![ $$\displaystyle \begin{aligned} M_H = \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ40.png)(4.40)Compute the matrix that corresponds to two applications of the Hadamard element as a matrix product (see formula ([4.34](#480021_1_En_4_Chapter.xhtml_Equ34))):![ $$\displaystyle \begin{aligned} M_H M_H = \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix} \cdot \dfrac{1}{\sqrt{2}} \begin{bmatrix} 1 &amp; 1 \\ 1 &amp; -1 \end{bmatrix}= \dfrac{1}{2} \begin{bmatrix} 2 &amp; 0 \\ 0 &amp; 2 \end{bmatrix}= \begin{bmatrix} 1 &amp; 0 \\ 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ41.png)(4.41)

An identity matrix is obtained, therefore, two applications of the Hadamard element bring the qubit back to its original state. ![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq71.png)

Example 4.9Find a matrix representation of the following quantum circuit:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equr_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equr_HTML.png)Solution

The quantum circuit consists of two elements “controlled NOT”, also referred to as “CNOT” (Controlled NOT).

The matrix of the element CNOT has the form (see Table [4.2](#480021_1_En_4_Chapter.xhtml_Tab2)):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix} \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ42.png)(4.42)In view of the matrix representation of CNOT, compute how the arbitrary state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq72_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq72_HTML.gif) will change after the action of the first CNOT:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ43_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ43_HTML.png)(4.43)This is equivalent to the fact that the states of the computational basis ([4.24](#480021_1_En_4_Chapter.xhtml_Equ24)) are transformed in accordance with the rule:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ44_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ44_HTML.png)(4.44)Note that the next element CNOT takes the input states in the reverse order relative to the first element. In this case, the basis state transformation rule has the form:![../images/480021_1_En_4_Chapter/480021_1_En_4_Equ45_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equ45_HTML.png)(4.45)Therefore, the next step of the quantum system evolution is described by the matrix![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ46.png)(4.46)We perform the matrix computations:![ $$\displaystyle \begin{aligned} \begin{bmatrix} u_1 \\ v_1 \\ v_2 \\ u_2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix} \begin{bmatrix} u_1 \\ v_1 \\ v_2 \\ u_2 \end{bmatrix}= \begin{bmatrix} u_1 \\ u_2 \\ v_2 \\ v_1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ47.png)(4.47)As a result, the original state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq73_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq73_HTML.gif) passes to [*u* [1], *u* [2], *v* [2], *v* [1]]^(*T*). The matrix representation of the circuit under analysis can be written in the form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix} \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 0 &amp; 1 &amp; 0 \\ 0 &amp; 1 &amp; 0 &amp; 0 \end{bmatrix}= \begin{bmatrix} 1 &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; 1 \\ 0 &amp; 1 &amp; 0 &amp; 0 \\ 0 &amp; 0 &amp; 1 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ48.png)(4.48)![ $$\square $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq74.png)Review Questions

1.  1.

    What is a complex number?

2.  2.

    Enumerate arithmetic operations on complex numbers.

3.  3.

    How is the number conjugate of a given complex number found?

4.  4.

    How can a complex number be presented geometrically?

5.  5.

    Explain the differences between the following forms of complex numbers: algebraic, trigonometric and exponential.

6.  6.

    Write Euler’s formula.

7.  7.

    How is the root of the *n*-th order of a complex number found? How many values does it take?

8.  8.

    Formulate the fundamental theorem of algebra.

9.  9.

    What is Cardano formula used for?

10.  10.

    What matrices are called Hermitian? unitary?

11.  11.

    Define the concepts of “bit” and “qubit”.

12.  12.

    What states are referred to as the computational basis states?

13.  13.

    What is gate?

14.  14.

    Explain how the quantum state is measured.

15.  15.

    Write Pauli and Dirac matrices.

16.  16.

    Enumerate the basic operations on one qubit.

17.  17.

    What quantum operations are applied to a system of two qubits?

Problems

1.  4.1.Perform algebraic manipulations and represent the specified complex number *z* in the algebraic form *z* = Re *z* + *i* Im *z*:

    1.  (1)

        (3 + *i*)(2 + 5*i*);

    2.  (2)

        (3 − *i*)(3 + *i*);

    3.  (3)

        (1 − *i*)⁴ + (1 + *i*)⁴;

    4.  (4)

        2 − *i* ³.

2.  4.2.Perform algebraic manipulations and represent the specified complex number *z* in the algebraic form *z* = Re *z* + *i* Im *z*:

    1.  (1)

        (2 − *i*)(−1 + *i*);

    2.  (2)

        (6 + 5*i*)(4 − *i*);

    3.  (3)

        (1 + 3*i*)² + (2 − *i*)²;

    4.  (4)

        *i* ⁵ − *i* ³.

3.  4.3.

    Given are the complex numbers *z* [1] = 5 + *i*, *z* [2] = 4 − *i*, *z* [3] = −1 + 3*i*. Find ![ $$z_1 z_3-z_2^2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq75.png).

4.  4.4.

    Given are the complex numbers *z* [1] = 1 − 2*i*, *z* [2] = −1 + *i*, *z* [3] = −*i*. Find ![ $$z_1z_2(z_3^3-z_1^3)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq76.png).

5.  4.5.Perform the actions:

    1.  (1)

        (1 + 4*i*)³ + (1 − 4*i*)³;

    2.  (2)

        (6 − *i*)⁴ + (6 + *i*)⁴.

6.  4.6.

    Having performed the division, represent the complex number ![ $$z=\dfrac {a+ib}{c+id}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq77.png), where ![ $$a,b,c,d\in \mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq78.png), *c* ≠ 0, *d* ≠ 0, in algebraic form  .

7.  4.7.Simplify the expressions:

    1.  (1)

        ![ $$\dfrac {3+i}{3-i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq79.png);

    2.  (2)

        ![ $$\dfrac {1+3i}{1-3i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq80.png);

    3.  (3)

        ![ $$\dfrac {2+i^2}{3+i^3}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq81.png);

    4.  (4)

        ![ $$\dfrac {i}{1+i}+\dfrac {i}{1-i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq82.png).

8.  4.8.

    Given are the complex numbers *z* [1] = 2 + *i*, ![ $$z_2=z_1^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq83.png), *z* [3] = *z* [1] + *z* [2]. Find (*z* [1] − *z* [3])(*z* [2] − *z* [3])∕*z* [2].

9.  4.9.

    Given are the complex numbers *z* [1] = 7 + 2*i*, *z* [2] = −*z* [1], ![ $$z_3=2-z_1^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq84.png). Find (*z* [1] *z* [2] + *z* [2] *z* [3] + *z* [1] *z* [3])∕*z* [1].

10.  4.10.Find the number conjugate with the number *z*, if:

    1.  (1)

        ![ $$z=\dfrac {1-3i}{1+3i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq85.png);

    2.  (2)

        ![ $$z=2i+\dfrac {1}{2+i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq86.png).

11.  4.11.

    Find *z*, if *z* − 3*z* ^∗ = 18 + 4*i*.

12.  4.12.

    Find *z*, if 3*z* ^∗− 7*z* = 10 − 10*i*.

13.  4.13.Prove that for arbitrary ![ $$z_1, z_2\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq87.png) the equalities are valid:

    1.  (1)

        ![ $$(z_1+z_2)^*=z_1^*+z_2^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq88.png);

    2.  (2)

        ![ $$(z_1 z_2)^*=z_1^* z_2^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq89.png).

14.  4.14.

    Prove that if |*z*| = 1, then *z* ^(−1) = *z* ^∗.

15.  ∗4.15.Prove that for any ![ $$z_1,z_2\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq90.png) **triangle inequalities** are valid:  ![ $$\displaystyle \begin{aligned} \mathrm{abs}\big(|z_1|-|z_2|\big)\leqslant |z_1+z_2| \leqslant |z_1|+|z_2|. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equs.png)
16.  ∗4.16.Calculate the sums:

    1.  (1)

        ![ $$\sum \limits _{k=1}^{10} i^k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq91.png);

    2.  (2)

        ![ $$\sum \limits _{k=-49}^{49} i^k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq92.png).

17.  4.17.

    Simplify the expression *i* ^(*m*) for arbitrary ![ $$m\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq93.png).

18.  4.18.Represent the complex number in a trigonometric form:

    1.  (1)

        2;

    2.  (2)

        3*i*;

    3.  (3)

        4 + 3*i*;

    4.  (4)

        − *i*;

    5.  (5)

        − 3 − 6*i*;

    6.  (6)

        ![ $$\sqrt {2}(1+i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq94.png);

    7.  (7)

        ![ $$\sqrt {3}(-1+3i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq95.png);

    8.  (8)

        ![ $$\dfrac {9+i}{9-i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq96.png).

19.  4.19.Represent the following complex numbers in algebraic form *z* = Re *z* + *i* Im *z*:

    1.  (1)

        ![ $$z=\cos \dfrac {\pi }{3}+i\sin \dfrac {\pi }{3}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq97.png);

    2.  (2)

        ![ $$z=4\left (\cos {}(-\dfrac {\pi }{2})+i\sin {}(-\dfrac {\pi }{2})\right )$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq98.png);

    3.  (3)

        ![ $$z=\dfrac {\sqrt {3}}{\cos \dfrac {3\pi }{4}+i\sin \dfrac {3\pi }{4}}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq99.png);

    4.  (4)

        ![ $$z=\cos {}(-\dfrac {\pi }{8})+i\sin {}(-\dfrac {\pi }{8})$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq100.png).

20.  4.20.Prove that a complex number of the type ![ $$u=\dfrac {a+ib}{a-ib}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq101.png), where ![ $$a,b\in \mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq102.png), can be presented in the form of an exponent with purely imaginary index, i. e. in the form![ $$\displaystyle \begin{aligned} u=e^{i\delta},\quad \delta\in\mathbb{R}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equt.png)
21.  4.21.

    Calculate *i* ^(*i*).

22.  4.22.Calculate:

    1.  (1)

        ![ $$\sqrt {8i}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq103.png);

    2.  (2)

        ![ $$\sqrt [\leftroot {2}6]{4096}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq104.png).

23.  ∗4.23.

    Prove the validity of the identities for the roots of unity  *ω* [*k*], where ![ $$0\leqslant k\leqslant n-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq105.png) [[24](#480021_1_En_4_Chapter.xhtml_CR24)]:

    1.  (1)

        *ω* [*k*+*n*∕2] = −*ω* [*k*] for even *n* and ![ $$0\leqslant k\leqslant n/2-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq106.png);

    2.  (2)

        ![ $$\sum \limits _{k=0}^{n-1}\omega _k=0$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq107.png) for *n* > 1;

    3.  (3)

        ![ $$\prod \limits _{k=0}^{n-1}\omega _k=(-1)^{n-1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq108.png) for all natural values *n*.

24.  ∗4.24.

    Prove the validity of the identities for the roots of unity  *ω* [*k*], where ![ $$0\leqslant k\leqslant n-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq109.png), for all natural values *n*:

    1.  (1)

        ![ $$\prod \limits _{k=0}^{n-1}(z-\omega _k)=z^n-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq110.png);

    2.  (2)

        ![ $$\sum \limits _{k=0}^{n-1}(\omega _k)^d= \begin {cases} 0, \quad 1\leqslant d\leqslant n-1;\\ n, \quad d=n. \end {cases}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq111.png)

25.  ∗4.25.

    Prove the validity of the identities for the *n*-th roots  of unity *ω* [*k*], where *k* = 0, 1, …, *n* − 1, for all values *n* > 2:

    1.  (1)

        ![ $$\sum \limits _{k=0}^{n-2}\omega _k\omega _{k+1}=-\omega _{n-1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq112.png);

    2.  (2)

        ![ $$\sum \limits _{k=1}^{n-2}\dfrac {\omega _{k-1}\omega _{k+1}}{\omega _k}=-(1+\omega _{n-1})$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq113.png);

    3.  (3)

        ![ $$\sum \limits _{\substack {k,k'=0\\ k &lt; k'}}^{n-1} \omega _k\omega _{k'}=0$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq114.png);

    4.  (4)

        ![ $$\sum \limits _{\substack {k,k'=0\\ k &lt; k'}}^{n-1} \dfrac {\omega _k\omega _{k'}}{\omega _{k'-k}}=\dfrac {n}{1-\omega _2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq115.png).

26.  ∗4.26.

    Let *ω* [*k*], where ![ $$0\leqslant k\leqslant n-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq116.png), are the *n*-th roots of unity  , *x* is an arbitrary complex number, and *x* ≠ *ω* [*k*] for any *k*. Calculate the sum ![ $$\sum \limits _{k=0}^{n-1} \dfrac {\omega _k}{x-\omega _{k}}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq117.png).

27.  ∗4.27.Prove that for natural ![ $$n\in \mathbb {N}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq118.png) and *α* ≠ 2*πk*, ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq119.png), are valid the **Lagrange’s** ^([^(28)](#fn28)) **identities**   [[38](#480021_1_En_4_Chapter.xhtml_CR38)]:

    1.  (a)

        ![ $$\cos \alpha +\cos 2\alpha +\dots +\cos n\alpha =\dfrac {\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\cos [(n+1)\alpha /2]$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq120.png);

    2.  (b)

        ![ $$\sin \alpha +\sin 2\alpha +\dots +\sin n\alpha =\dfrac {\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\sin [(n+1)\alpha /2]$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq121.png).

28.  4.28.

    Prove de Moivre’s formula  for natural values of the exponent *n*, using the mathematical induction method  .

29.  ∗4.29.

    Using de Moivre’s formula, express ![ $$\cos 3\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq122.png) and ![ $$\sin 3\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq123.png) in terms of ![ $$\cos \varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq124.png) and ![ $$\sin \varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq125.png).

30.  ∗4.30.

    Express ![ $$\cos 4\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq126.png) and ![ $$\sin 4\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq127.png) in terms of ![ $$\cos \varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq128.png) and ![ $$\sin \varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq129.png).

31.  ∗4.31.There exist relations that express polynomial’s coefficients by its roots (**Viète** ^([^(29)](#fn29)) **formulae** ). If *α* [1], *α* [2], …, *α* [*n*] are roots of the polynomial *p*(*z*) = *x* ^(*n*) + *a* [1] *x* ^(*n*−1) + ⋯ + *a* [*n*], and each root is taken the number of times corresponding to its multiplicity, then the following equalities are valid:![ $$\displaystyle \begin{aligned} \alpha_1+\alpha_2+\dots+\alpha_n&amp;=-a_1,\\ \alpha_1\alpha_2+\alpha_2\alpha_3+\dots+\alpha_1\alpha_n+\alpha_2\alpha_3+\dots+\alpha_{n-1}\alpha_n&amp;=a_2,\\ \alpha_1\alpha_2\alpha_3+\alpha_1\alpha_2\alpha_4+\dots+\alpha_{n-2}\alpha_{n-1}\alpha_n&amp;=-a_3,\\ \dots\\ \alpha_1\alpha_2\dots\alpha_{n-1}+\alpha_1\alpha_2\alpha_{n-2}\alpha_n+\dots+\alpha_{2}\alpha_{3}\dots\alpha_n&amp;=(-1)^{n-1}a_{n-1},\\ \alpha_1\alpha_2\dots\alpha_n&amp;=(-1)^n a_n. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equu.png)

    Prove validity of Viète formulae.

32.  4.32.

    Let *z* [1], *z* [2] be the roots of the quadratic trinomial *p*(*z*) = *z* ² + *uz* + *v*. Express the following values by the coefficients *u* and *v*:

    1.  (1)

        ![ $$z_1^2+z_2^2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq130.png);

    2.  (2)

        ![ $$z_1^{-2}+z_2^{-2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq131.png).

33.  4.33.

    Let *z* [1], *z* [2] be the roots of the quadratic trinomial *p*(*z*) = *z* ² + *uz* + *v*. Express the following values by the coefficients *u* and *v*:

    1.  (1)

        ![ $$z_1^4+z_2^4$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq132.png);

    2.  (2)

        ![ $$z_1^{-4}+z_2^{-4}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq133.png).

34.  4.34.

    Find the sum and the product of all roots for each equation:

    1.  (1)

        *z* ³ + 3*z* ² + 3*z* + 1 = 0;

    2.  (2)

        *z* ⁴ + 10*z* ² + 20 = 0.

35.  4.35.

    Find the sum and the product of all roots for each equation:

    1.  (1)

        *z* ^(100) − 100*z* ^(99) + *z* ^(98) = 0;

    2.  (2)

        *z* ⁵ + *z* ⁴ + 1 = 0.

36.  ∗4.36.Compute the determinant![ $$\displaystyle \begin{aligned} \Delta = \begin{vmatrix} z_1 &amp; z_2 &amp; z_3\\ z_3 &amp; z_1 &amp; z_2\\ z_2 &amp; z_3 &amp; z_1 \end{vmatrix}, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equv.png)

    where *z* [1], *z* [2] and *z* [3] are the roots of the cubic equation *z* ³ + *αz* + *β* = 0 with complex coefficients ![ $$\alpha ,\beta \in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq134.png).

37.  ∗4.37.

    Solve the equation *z* ³ − 3*z* + 2 = 0, using the Cardano formula.

38.  ∗4.38.

    Solve the equation 2*z* ³ − 13*z* ² − 17*z* + 70 = 0, using Cardano formula.

39.  4.39.

    Solve the systems of linear equations using Cramer’s rule:

    (a) ![ $$\left \{ \begin {array}{rcl} (1+i)x_1+(-2+2i)x_2+(1+i)x_3 &amp; = &amp; 1-i,\\ -x_1+ (3-i)x_2+(2+i)x_3 &amp; = &amp; -7+2i,\\ (-2-i)x_1+ (-1-i)x_3 &amp; = &amp; 3-5i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq135.png)

    (b) ![ $$\left \{ \begin {array}{rcl} (-2+2i)x_1+ (2+i)x_2+(2+2i)x_3 &amp; = &amp; 7i,\\ (-1+2i)x_1+(-2-i)x_2+ 2ix_3 &amp; = &amp; -8+2i,\\ (2+2i)x_1+ 2ix_2+ (1-i)x_3 &amp; = &amp; 2+4i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq136.png)

    (c) ![ $$\left \{ \begin {array}{rcl} (-1+i)x_3 &amp; = &amp; 1-3i,\\ (-1+i)x_1 -x_2+(-1-i)x_3 &amp; = &amp; 3-2i,\\ x_1+(4+i)x_2+ (3-i)x_3 &amp; = &amp; 4+8i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq137.png)

    (d) ![ $$\left \{ \begin {array}{rcl} (4+i)x_1-ix_2+ 3x_3 &amp; = &amp; -i,\\ 3x_1+4x_2+(1-i)x_3 &amp; = &amp; -4+9i,\\ ix_1+3x_2+ x_3 &amp; = &amp; -5+6i.\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq138.png)

40.  4.40.

    Solve the systems of linear equations using Gaussian elimination:

    (a) ![ $$\left \{ \begin {array}{rcl} (2+i)x_1+ (1-i)x_2+ (1-i)x_3 &amp; = &amp; 8i,\\ (1-i)x_1+(-1+i)x_2+ ix_3 &amp; = &amp; -2,\\ -ix_1+ (3+i)x_2+(-1-i)x_3 &amp; = &amp; 8+4i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq139.png)

    (b) ![ $$\left \{ \begin {array}{rcl} (4-i)x_1+(4-i)x_2 -ix_3 &amp; = &amp; 2+9i,\\ 5x_1+ 3x_2 -ix_3 &amp; = &amp; 5+10i,\\ 2x_1+(2+i)x_2+(1+i)x_3 &amp; = &amp; 3+5i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq140.png)

    (c) ![ $$\left \{ \begin {array}{rcl} (1+2i)x_1+ (3+2i)x_2+(-2+2i)x_3 &amp; = &amp; 11+i,\\ (4-i)x_1+(-1+2i)x_2 -x_3 &amp; = &amp; 8+3i,\\ (1+i)x_1+ 2ix_2 &amp; = &amp; 4+8i;\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq141.png)

    (d) ![ $$\left \{ \begin {array}{rcl} 5x_1+(-2-i)x_2+(-3-i)x_3 &amp; = &amp; -12-i,\\ ix_1+(1+2i)x_2+ (2-i)x_3 &amp; = &amp; -3+i,\\ 2ix_2+ x_3 &amp; = &amp; -4+i.\\ \end {array} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq142.png)

41.  ∗4.41.

    Solve the systems of linear equations relative to five variables using Gaussian elimination:

    (a) ![ $$\left \{ {\begin {array}{rcl} (4-i)x_1+ ix_2+(-1+i)x_3+(4+2i)x_4+(-3+i)x_5 &amp; = &amp; -5-9i,\\ 2x_1- x_2- 3x_3+ (2-i)x_4+(-2-i)x_5 &amp; = &amp; 3-5i,\\ (1-i)x_1+(1-i)x_2+ (2-i)x_3+(-2-i)x_4+ 3x_5 &amp; = &amp; 10+11i,\\ (1+2i)x_1- 2x_2+(2+2i)x_3- 3x_4+(-2+i)x_5 &amp; = &amp; -2,\\ (-3+2i)x_1+ x_2+(-2+i)x_3- ix_4+ 2ix_5 &amp; = &amp; -11+3i;\\ \end {array}} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq143.png)

    (b) ![ $$\left \{ {\begin {array}{rcl} -3x_1+(-3-i)x_2+ (2-i)x_3+(-2+i)x_4 +ix_5 &amp; = &amp; -2-i,\\ -x_1 +ix_2+(-3+2i)x_3 +(1+i)x_4+(4+2i)x_5 &amp; = &amp; 9+12i,\\ 2ix_1 +(2-i)x_2 +3x_3 +2x_4+(-2-i)x_5 &amp; = &amp; -9-5i,\\ (-3-i)x_1+(-3-i)x_2 +ix_3 +(1+i)x_4+(-1+i)x_5 &amp; = &amp; 4,\\ (2+i)x_1 +2x_2 +(1+i)x_3 {+}(3+2i)x_5 &amp; {=} &amp; -3+10i.\\ \end {array}} \right .$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq144.png)

42.  4.42.Which of the following matrices are Hermitian?

    1.  (1)

        ![ $$\begin {bmatrix}1 &amp; 2+10i \\ 2-10i &amp; 3\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq145.png);

    2.  (2)

        ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 &amp; -1 \\ -2 &amp; -2\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq146.png);

    3.  (3)

        ![ $$\dfrac {1}{\sqrt {6}}\begin {bmatrix}2+2i &amp; 2i \\ -2i &amp; -2+2i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq147.png);

    4.  (4)

        ![ $$\begin {bmatrix} 3 &amp; -i\\-i &amp; 3\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq148.png);

    5.  (5)

        ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix}1 &amp; 0 &amp; 2 \\0 &amp; 3 &amp; 0 \\2 &amp; 0 &amp; -i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq149.png);

    6.  (6)

        ![ $$\begin {bmatrix}1 &amp; 1 &amp; 1 &amp; 1 \\ 1 &amp; i &amp; -1 &amp; -i \\ 1 &amp; -1 &amp; 1 &amp; -1 \\ 1 &amp; -i &amp; -1 &amp; i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq150.png).

43.  4.43.

    What condition is imposed on the diagonal elements of the Hermitian matrix?

44.  4.44.

    Show that if *Z* [1] and *Z* [2] are complex matrices of the same order, then the matrix ![ $$\dfrac {1}{2}(Z_1Z_2+Z_2Z_1)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq151.png) is Hermitian.

45.  4.45.

    **Anti-Hermitian** or **skew-Hermitian** matrix is the matrix *A*, for which the relation *A* ^(*H*) = −*A* is fulfilled. In other words, Hermitian conjugate of such a matrix results in multiplying all its elements by (−1). Which of the following matrices are anti-Hermitian?

    1.  (1)

        ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix} 0 &amp; 2+i \\-2+i &amp; i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq152.png);

    2.  (2)

        ![ $$\begin {bmatrix}i &amp; -2\\3 &amp; -2i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq153.png);

    3.  (3)

        ![ $$\dfrac {1}{3}\begin {bmatrix}2+i &amp; 2i \\-2i &amp; -2+i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq154.png);

    4.  (4)

        ![ $$\dfrac {1}{5}\begin {bmatrix} 1 &amp; 5 &amp; 0 \\-5 &amp; 2i &amp; -5 \\ 0 &amp; 5 &amp; 3i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq155.png);

    5.  (5)

        ![ $$\dfrac {1}{5}\begin {bmatrix}-2i &amp; 1 &amp; 0 \\-1 &amp; 0 &amp; -3 \\ 0 &amp; 3 &amp; 2i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq156.png);

    6.  (6)

        ![ $$\begin {bmatrix}i &amp; i &amp; i &amp; i \\i &amp; i &amp; -i &amp; -i \\i &amp; -i &amp; i &amp; -i \\i &amp; -i &amp; -i &amp; i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq157.png).

46.  4.46.

    What condition is imposed on the diagonal elements of an anti-Hermitian matrix?

47.  4.47.Which of the following matrices are unitary?

    1.  (1)

        ![ $$\begin {bmatrix}1 &amp; 2 &amp; 3\\3 &amp; 2 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq158.png);

    2.  (2)

        ![ $$\dfrac {1}{\sqrt {2}}\begin {bmatrix} 1 &amp; -i \\-i &amp; 1\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq159.png);

    3.  (3)

        ![ $$\dfrac {1}{3}\begin {bmatrix}2+i &amp; 2i \\-2i &amp; -2+i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq160.png);

    4.  (4)

        ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix} 3 &amp; -i\\-i &amp; 3\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq161.png);

    5.  (5)

        ![ $$\dfrac {1}{\sqrt {10}}\begin {bmatrix}1 &amp; 0 &amp; 0 \\0 &amp; e^{2i} &amp; 0 \\0 &amp; 0 &amp; e^{4i}\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq162.png);

    6.  (6)

        ![ $$\dfrac {1}{2}\begin {bmatrix}1 &amp; 1 &amp; 1 &amp; 1 \\1 &amp; i &amp; -1 &amp; -i \\1 &amp; -1 &amp; 1 &amp; -1 \\1 &amp; -i &amp; -1 &amp; i\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq163.png).

48.  4.48.

    What condition must satisfy the complex numbers *u* [1] and *u* [2] and the real number *φ*, in order for the matrix ![ $$\begin {bmatrix} u_1 &amp; u_2 \\ -e^{i\varphi }u_2^* &amp; e^{i\varphi }u_1^*\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq164.png) to be unitary?

49.  4.49.

    At the examination in linear algebra the student says that for any square matrix *A* the equality ![ $$\ln (\exp A)=A$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq165.png) is valid. Is the student right?

50.  ∗4.50.

    Prove the identity ![ $$\det (e^A)=e^{\mathrm {tr}\,A}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq166.png), valid for the arbitrary square matrix *A* with complex coefficients.

51.  4.51.

    Prove the Theorem 4.4 (see page 182): the determinant of a unitary matrix is a complex number, whose modulus is equal to one.

52.  4.52.

    Compute the commutators of the Pauli matrices [*σ* [1], *σ* [2]], [*σ* [2], *σ* [3]] and [*σ* [3], *σ* [1]].

53.  4.53.

    Compute the product of the Pauli matrices *σ* [1] *σ* [2] *σ* [3].

54.  ∗4.54.Prove the generalization of **Euler’s identity** for Pauli matrices *σ* [1], *σ* [2] and *σ* [3]:![ $$\displaystyle \begin{aligned} \exp(i\sigma_k\varphi)=I\cos\varphi+i\sigma_k\sin\varphi\;\text{ for }\;k=1,2,3, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equ49.png)(4.49)

    where ![ $$I=\begin {bmatrix}1 &amp; 0 \\0 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq167.png) is the identity matrix of the second order.

55.  4.55.

    What is the square of the Dirac matrices *β*?

56.  4.56.

    Compute the product of the Dirac matrices *α* [1] *α* [2] *α* [3] *β*.

57.  4.57.

    Compute the result of the actions of the quantum circuit

    ![../images/480021_1_En_4_Chapter/480021_1_En_4_Equw_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equw_HTML.png)

    on a qubit that is originally in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq168_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq168_HTML.gif).

58.  4.58.

    Compute the result of the actions of the quantum circuit

    ![../images/480021_1_En_4_Chapter/480021_1_En_4_Equx_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equx_HTML.png)

    on a qubit that is originally in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq169_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq169_HTML.gif).

59.  4.59.

    Compute the result of the actions of the quantum circuit

    ![../images/480021_1_En_4_Chapter/480021_1_En_4_Equy_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equy_HTML.png)

    on a qubit that is originally in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq170_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq170_HTML.gif), where ![ $$u,v\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq171.png).

60.  4.60.

    Show that the quantum circuit

    ![../images/480021_1_En_4_Chapter/480021_1_En_4_Equz_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equz_HTML.png)

    transfers the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq172_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq172_HTML.gif) to the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq173_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq173_HTML.gif).

Answers and Solutions

1.  4.1*Solution.*

    1.  (1)Operations with complex numbers should be performed similarly to the respective operations with algebraic polynomials, using the property *i* ² = −1:![ $$\displaystyle \begin{aligned} (3+i)(2+5i)&amp;=3\cdot 2+3\cdot (5i)+i\cdot 2+i\cdot (5i)\\ &amp;= 6+15i+2i+5i^2=6+17i+5(-1)=1+17i; \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaa.png)
    2.  (2)

        (3 − *i*)(3 + *i*) = 3² − *i* ² = 10;

    3.  (3)

        (1 − *i*)⁴ + (1 + *i*)⁴ = (1 − 4*i* + 6*i* ² − 4*i* ³ + *i* ⁴) + (1 + 4*i* + 6*i* ² + 4*i* ³ + *i* ⁴)

        ![ $${=}\,2\left (1+6i^2+(i^2)^2\right )=2\left (1+6(-1)+(-1)^2\right )=-8$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq174.png);

    4.  (4)

        2 − *i* ³ = 2 − *i* ⋅ *i* ² = 2 + *i*.

1.  4.2*Answer:*

    1.  (1)

        − 1 + 3*i*;

    2.  (2)

        29 + 14*i*;

    3.  (3)

        − 5 + 2*i*;

    4.  (4)

        2*i*.

1.  4.3

    *Solution.*

    We perform algebraic transformations, taking into account that *i* ² = −1:

    ![ $$z_1 z_3 - z_2^2= (5+i)(-1+3i)-(4-i)^{2}= 5\cdot (-1)+5\cdot (3i)+i\cdot (-1)+i\cdot (3i) - (16-8i+i^2) = -8+14i-15+8i=-23+22i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq175.png).

1.  4.4

    *Solution.*

    We perform algebraic manipulations: *z* [1] *z* [2] = 1 + 3*i*, ![ $$z_3^3=i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq176.png), ![ $$z_1^3=-11+2i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq177.png), ![ $$z_3^3-z_1^3=11-i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq178.png). As a result ![ $$z_1z_2(z_3^3-z_1^3)=14+32i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq179.png).

1.  4.5*Solution.*

    1.  (1)We perform algebraic transformations:![ $$\displaystyle \begin{aligned} &amp;(1+4i)^{3}+(1-4i)^{3} \\ &amp;\quad = (1+4i+1-4i)((1+4i)^{2}-(1-4i)(1+4i)+(1-4i)^{2})\\ &amp;\quad = 2(1+8i-16-17+1-8i-16)=-47\cdot 2=-94\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equab.png)
    2.  (2)Use the Newton^([^(30)](#fn30)) binomial formula:![ $$\displaystyle \begin{aligned} (a+b)^n = \sum _{k=0}^n C(n,k)a^{n-k}b^k, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equac.png)valid for all ![ $$a,b\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq180.png) and natural *n*:![ $$\displaystyle \begin{aligned} &amp;(6-i)^{4}+(6+i)^{4} = 6^4-4\cdot 6^3\cdot i + 6\cdot 6^2 \cdot (-1) - 4\cdot 6i \cdot (-1) + (-1)\cdot (-1) \\ &amp;\quad + 6^4 + 4\cdot 6^3\cdot i + 6\cdot 6^2\cdot (-1) + 4\cdot 6i\cdot (-1) + (-1)\cdot (-1) = 2162\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equad.png)

1.  4.6

    *Solution.*

    Denote *z* [1] = *a* + *ib*, *z* [2] = *c* + *id*. The fraction of the form ![ $$\dfrac {z_1}{z_2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq181.png), where ![ $$z_1, z_2\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq182.png), can be conveniently transformed by multiplying it by ![ $$1\equiv \dfrac {z_2^*}{z_2^*}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq183.png):![ $$\displaystyle \begin{aligned} \dfrac{z_1}{z_2}=\dfrac{z_1}{z_2}\cdot 1=\dfrac{z_1}{z_2}\cdot \dfrac{z_2^*}{z_2^*}=\dfrac{z_1 z_2^*}{z_2 z_2^*}=\dfrac{z_1 z_2^*}{|z_2|{}^2}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equae.png)This is why the result of the division of two complex numbers *z* [1]∕*z* [2], where *z* [2] ≠ 0, will be the number![ $$\displaystyle \begin{aligned} \dfrac{z_1}{z_2}=\dfrac{a c+b d}{c^2+d^2}+i\dfrac{bc-ad}{c^2+d^2}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaf.png)

1.  4.7

    *Solution.*

    Using the hint offered in the previous problem (i. e. ![ $$z_1/z_2=(z_1z_2^*)/(z_2z_2^*)=(z_1z_2^*)/|z_2|{ }^2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq184.png)), we obtain

    1.  (1)

        ![ $$\dfrac {3+i}{3-i}=\dfrac {(3+i)(3+i)}{9-i^2}=\dfrac {1}{5}(4+3i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq185.png);

    2.  (2)

        ![ $$\dfrac {1+3i}{1-3i}=\dfrac {(1+3i)^2}{1-9i^2}=\dfrac {1}{5}(-4+3i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq186.png);

    3.  (3)

        ![ $$\dfrac {2+i^2}{3+i^3}=\dfrac {2-1}{3+i^2\cdot i}=\dfrac {1}{10}(3+i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq187.png);

    4.  (4)

        ![ $$\dfrac {i}{1+i}+\dfrac {i}{1-i}=\dfrac {i(1-i)+i(1+i)}{(1+i)(1-i)}=i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq188.png).

1.  4.8

    *Solution.*

    Find *z* [2] and *z* [3]: *z* [2] = 2 − *i*, *z* [3] = (2 + *i*) + (2 − *i*) = 4\. After this, we obtain (*z* [1]−*z* [3])(*z* [2]−*z* [3])∕*z* [2] = (2+*i*−4)(2−*i*−4)∕(2−*i*) = −(2−*i*)(−2−*i*)∕(2−*i*) = 2+*i*.

1.  4.9

    *Solution.*

    Find *z* [1] and *z* [2]: *z* [2] = −7 − 2*i*, *z* [3] = −5 + 2*i*.

    Then, *z* [1] *z* [2] = −45 − 28*i*, *z* [2] *z* [3] = 39 − 4*i*, *z* [1] *z* [3] = −39 + 4*i*, *z* [1] *z* [2] + *z* [2] *z* [3] + *z* [1] *z* [3] = −45 − 28*i*.

    The final answer is (*z* [1] *z* [2] + *z* [2] *z* [3] + *z* [1] *z* [3])∕*z* [1] = −7 − 2*i*.

1.  4.10*Answer:*

    1.  (1)

        ![ $$z=\dfrac {1}{5}(-4+3i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq189.png);

    2.  (2)

        ![ $$z=\dfrac {1}{5}(2-9i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq190.png).

1.  4.11

    *Solution.*

    Let *z* = *a* + *ib*, then *z* − 3*z* ^∗ = (*a* + *ib*) − 3(*a* − *ib*) = −2*a* + 4*ib*. Since complex numbers are equal if and only if their real and imaginary parts are equal, we obtain![ $$\displaystyle \begin{aligned} \begin{cases} -2a = 18,\\ 4b = 4; \end{cases}\Leftrightarrow \;\; \begin{cases} a = -9,\\ b = 1, \end{cases} \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equag.png)

    whence *z* = −9 + *i*.

1.  4.12

    *Answer:* ![ $$z=-\dfrac {5}{2}+i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq191.png).

1.  4.13

    *Proof.*

    Let *z* [1] = *x* [1] + *iy* [1], *z* [2] = *x* [2] + *iy* [2], where ![ $$x_1, x_2, y_1, y_2\in \mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq192.png).

    1.  (1)Express the left side of the equality by *x* [1], *x* [2], *y* [1] and *y* [2]:![ $$\displaystyle \begin{aligned} (z_1+z_2)^*=[(x_1+x_2)+i(y_1+y_2)]^*=(x_1+x_2)-i(y_1+y_2). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equah.png)Now transform its right side![ $$\displaystyle \begin{aligned} z_1^*+z_2^*=(x_1-iy_1)+(x_2-iy_2)=(x_1+x_2)-i(y_1+y_2). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equai.png)

        Therefore ![ $$\forall z_1, z_2\in \mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq193.png) ![ $$(z_1+z_2)^*=z_1^*+z_2^*$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq194.png).

    2.  (2)The left side of the equality![ $$\displaystyle \begin{aligned} (z_1 z_2)^*=[(x_1+iy_1)(x_2+iy_2)]^*=(x_1x_2-y_1y_2)-i(x_1y_2+x_2y_1). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaj.png)The right side coincides with the left one:![ $$\displaystyle \begin{aligned} z_1^* z_2^*=(x_1-iy_1)(x_2-iy_2)=(x_1x_2-y_1y_2)-i(x_1y_2+x_2y_1)=(z_1 z_2)^*. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equak.png)

1.  4.14

    *Proof.*

    Take the number with the modulus equal to one in exponential form: *z* = *e* ^(*iφ*). After algebraic transformations![ $$\displaystyle \begin{aligned} z^{-1}=(e^{i\varphi })^{-1}=e^{-i\varphi }=(e^{i\varphi })^*=z^* \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equal.png)

    we obtain the equality *z* ^(−1) = *z* ^∗.

1.  4.15

    *Hint.*

    Use the geometric interpretation of the numbers *z* [1] and *z* [2]. The length of a side of an arbitrary triangle is no greater than the sum of the lengths of the two other sides, and is no less than the absolute value of their difference.

1.  4.16

    *Solution.*

    Use the formula for the geometric progression sum:![ $$\displaystyle \begin{aligned} \sum _{k=1}^n q^k=q+\dots +q^n=\dfrac{q^{n+1}-q}{q-1}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equam.png)

    1.  (1)

        ![ $$\sum \limits _{k=1}^{10} i^k=\dfrac {i^{11}-i}{i-1}=\dfrac {-i-i}{i-1}=\dfrac {-2i(-i-1)}{(i-1)(-i-1)}=-1+i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq195.png).

    2.  (2)

        ![ $$\sum \limits _{k=-49}^{49} i^k=\dfrac {1}{i^{49}}\sum \limits _{k=-99}^{99} i^{(k+49)}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq196.png).

    In the last sum, replace the summation index *k′* = *k* + 49\. Then the sought sum takes the following form:![ $$\displaystyle \begin{aligned} \sum _{k=-49}^{49} i^k&amp;=i^{-49}\sum _{k'=0}^{98}i^{k'}=i^{-48-1}\dfrac{i^{99}-1}{i-1}=-i\cdot \dfrac{i^{99}-1}{i-1}\\ &amp;=-i\cdot \dfrac{i^{96}\cdot i^3-1}{i-1}=-i\cdot \dfrac{i^3-1}{i-1}=-\dfrac{i^4-i}{i-1}=\dfrac{1-i}{i-1}=1\. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equan.png)

1.  4.17

    *Solution.*

    The imaginary unit has the property *i* ⁴ = 1. Consider four cases depending on the remainder of division *m* by 4:

    1.  (1)*m* = 4*k*, ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq197.png),![ $$\displaystyle \begin{aligned} i^m=i^{4k}=(i^4)^k=1^k=1; \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equao.png)
    2.  (2)*m* = 4*k* + 1, ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq198.png),![ $$\displaystyle \begin{aligned} i^m=i^{4k+1}=i^{4k}\cdot i=1\cdot i=i; \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equap.png)
    3.  (3)*m* = 4*k* + 2, ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq199.png),![ $$\displaystyle \begin{aligned} i^m=i^{4k+2}=i^{4k}\cdot i^2=i^2=-1; \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaq.png)
    4.  (4)*m* = 4*k* + 3, ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq200.png),![ $$\displaystyle \begin{aligned} i^m=i^{4k+3}=i^{4k}\cdot i^3=-i. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equar.png)

    Thus, we finally obtain![../images/480021_1_En_4_Chapter/480021_1_En_4_Equas_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equas_HTML.png)

1.  4.18*Solution.*

    1.  (1)For transition to a trigonometric form of the complex number, we must determine the modulus *ρ* = |*z*| and the argument ![ $$\varphi =\arg z$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq201.png). Using the formulae for *ρ* and *φ*, we obtain![ $$\displaystyle \begin{aligned} \rho =\sqrt{x^2+y^2}=\sqrt{2^2+0^2}=2, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equat.png)![ $$\displaystyle \begin{aligned} \varphi =\arctan \dfrac{y}{x}+2\pi k=0+2\pi k=2\pi k,\quad k\in \mathbb{Z}, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equau.png)this is why the trigonometric form of the number 2 has the form![ $$\displaystyle \begin{aligned} 2(\cos (2\pi k)+i\sin (2\pi k)), \text{ where }k\in \mathbb{Z}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equav.png)
    2.  (2)

        ![ $$\rho =\sqrt {0+3^2}=3$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq202.png), ![ $$\varphi =\dfrac {\pi }{2}\mathrm {sgn}(3) + 2\pi k=\dfrac {\pi }{2}+2\pi k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq203.png), therefore ![ $$3i=3\left (\cos \left (\dfrac {\pi }{2}+2\pi k\right )+i\sin \left (\dfrac {\pi }{2}+2\pi k\right )\right )$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq204.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq205.png).

    3.  (3)

        ![ $$\rho =\sqrt {16+9}=5$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq206.png), ![ $$\varphi =\arctan \left (\dfrac {3}{4} + 2\pi k\right )$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq207.png),

        ![ $$4+3i=5\left (\cos \big (\arctan \dfrac {3}{4}+2\pi k\big )+i\sin \big (\arctan \dfrac {3}{4}+2\pi k\big )\right )$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq208.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq209.png).

    4.  (4)

        *ρ* = 1, ![ $$\varphi =\dfrac {\pi }{2}\mathrm {sgn}(-1) +2\pi k= -\dfrac {\pi }{2}+2\pi k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq210.png);

        ![ $$-i=\cos (\pi (2k-1/2))+i\sin (\pi (2k-1/2))$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq211.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq212.png).

    5.  (5)

        ![ $$\rho =\sqrt {9+36}=3\sqrt {5}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq213.png), ![ $$\varphi =\arctan 2 -\pi + 2\pi k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq214.png),

        ![ $$-3-6i=3\sqrt {5}(\cos (\arctan 2+\pi (2k-1))+i\sin (\arctan 2+\pi (2k-1)))$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq215.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq216.png).

    6.  (6)

        *ρ* = 2, *φ* = *π*∕4 + 2*πk*,

        ![ $$\sqrt {2}+\sqrt {2}i=2(\cos (\pi /4+2\pi k)+i\sin (\pi /4+2\pi k))$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq217.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq218.png).

    7.  (7)

        ![ $$\rho =\sqrt {30}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq219.png), ![ $$\varphi =\arctan (-3)+\pi +2\pi k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq220.png),

        ![ $$-\sqrt {3} + 3\sqrt {3}i=\sqrt {30}(\cos (\pi -\arctan 3+2\pi k))+i\sin (\pi -\arctan 3+ 2\pi k))$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq221.png), ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq222.png).

    8.  (8)Multiply the numerator and the denominator of the fraction by the value (9 + *i*) and transform the obtained expression:![ $$\displaystyle \begin{aligned} \dfrac{9+i}{9-i}=\dfrac{(9+i)(9+i)}{(9-i)(9-i)}=\dfrac{80+18i}{82}=\dfrac{40}{41}-\dfrac{9}{41}i, \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaw.png)

    ![ $$\rho =\sqrt {\Big (\dfrac {40}{41}\Big )^{2}+\Big (\dfrac {9}{41}\Big )^2}=1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq223.png), ![ $$\varphi =-\arctan \dfrac {9}{41}+2\pi k$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq224.png). We finally obtain![ $$\displaystyle \begin{aligned} \dfrac{9+i}{9-i} = \cos \Big (2\pi k - \arctan \dfrac{9}{40}\Big )+i\sin \Big (2\pi k - \arctan \dfrac{9}{40}\Big ), \quad k\in \mathbb{Z}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equax.png)

1.  4.19*Solution.*

    1.  (1)

        ![ $$\cos \dfrac {\pi }{3}+i\sin \dfrac {\pi }{3}=\dfrac {1}{2}+\dfrac {\sqrt {3}}{2}i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq225.png);

    2.  (2)

        ![ $$4\Big (\cos \big (\!-\!\dfrac {\pi }{2}\big )+i\sin \big (\!-\!\dfrac {\pi }{2}\big )\Big )=-4i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq226.png);

    3.  (3)

        ![ $$\dfrac {\sqrt {3}}{\cos \dfrac {3\pi }{4}+i\sin \dfrac {3\pi }{4}}=-\dfrac {\sqrt {6}}{2}i-\dfrac {\sqrt {6}}{2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq227.png);

    4.  (4)

        ![ $$\cos \big (\!-\!\dfrac {\pi }{8}\big )+i\sin \big (\!-\!\dfrac {\pi }{8}\big )=\dfrac {\sqrt {2+\sqrt {2}}}{2}-\dfrac {\sqrt {2-\sqrt {2}}}{2}i$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq228.png).

1.  4.20

    *Proof.*

    Turn to the exponential form of the number *u*. Let *a* + *ib* = *ρe* ^(*iφ*), then *a* − *ib* = *ρe* ^(−*iφ*) and![ $$\displaystyle \begin{aligned} u=\dfrac{a+ib}{a-ib}=\dfrac{e^{i\varphi }}{e^{-i\varphi }}=e^{i\varphi }\cdot e^{i\varphi }=e^{2i\varphi }. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equay.png)

    Therefore *u* = *e* ^(*iδ*), where *δ* = 2*φ*.

1.  4.21

    *Solution.*

    The exponential notation of the imaginary unit has the form *i* = *e* ^(*iπ*∕2+2*πik*), where ![ $$k\in \mathbb {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq229.png). Having written the imaginary unit in the base in exponential form and using the identity (*e* ^(*a*))^(*b*) = *e* ^(*ab*), we obtain![ $$\displaystyle \begin{aligned} i^i=(e^{i\pi /2+2\pi i k})^i=e^{i^2(\pi /2+2\pi k)}=e^{-\pi /2+2\pi k'}, \,\text{ where } k,k'\in \mathbb{Z}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equaz.png)

    As is seen from the considered example, the exponential function is a multifunction on the set of complex numbers ![ $$\mathbb {C}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq230.png).

1.  4.22*Answer:*

    1.  (1)

        ![ $$\sqrt {8i}=\pm 2(1+i)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq231.png);

    2.  (2)

        ![ $$\sqrt [\leftroot {2}6]{4096}\in \{\pm 4, \pm 2(1\pm i\sqrt {3}), \pm 2(1\mp i\sqrt {3})\}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq232.png).

1.  4.23*Proof.*

    1.  (1)Transform the exponential notation of the number *ω* [*k*+*n*∕2]:![ $$\displaystyle \begin{aligned} \omega _{k+n/2}=e^{\frac{2\pi i(k+n/2)}{n}}=e^{\frac{2\pi i k}{n}}e^{\pi i}=\omega _k e^{\pi i}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equba.png)

        Using the equality *e* ^(*πi*) = −1, we obtain *ω* [*k*+*n*∕2] = −*ω* [*k*] for even *n* and *k* = 0, 1, …, *n*∕2 − 1.

    2.  (2)The values *ω* [*k*] form a geometric progression, whose denominator is *ω* [1] = *e* ^(2*πi*∕*n*). Using the formula for the geometric progression sum ![ $$1+q+q^2+\dots +q^n=\dfrac {1-q^{n+1}}{1-q}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq233.png) for |*q*| < 1, we obtain![ $$\displaystyle \begin{aligned} \sum \limits _{k=0}^{n-1}\omega _k = \sum \limits _{k=0}^{n-1} e^{2\pi i k/n} = \dfrac{(e^{2\pi i/n})^n-1}{e^{2\pi i/n}-1}=0\. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbb.png)
    3.  (3)![ $$\displaystyle \begin{aligned} \prod \limits _{k=0}^{n-1}\omega _k=\prod \limits _{k=0}^{n-1} e^{2\pi i k/n}=e^{\sum \limits _{k=0}^{n-1} 2\pi i k/n}=e^{(2\pi i\sum \limits _{k=0}^{n-1} k)/n}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbc.png)

    The sum in the exponent is ![ $$\sum \limits _{k=0}^{n-1} k=\dfrac {n(n-1)}{2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq234.png), and therefore,![ $$\displaystyle \begin{aligned} \prod \limits _{k=0}^{n-1}\omega _k=e^{\pi i(n-1)}=\cos{\pi (n-1)}+i\sin{\pi (n-1)}=(-1)^{n-1}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbd.png)

1.  4.26

    *Answer:* ![ $$\dfrac {n}{x^n-1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq235.png).

1.  4.27

    *Proof.*

    Consider the sum ![ $$\mathcal {Z}=\sum \limits _{k=1}^{n}e^{i\alpha k}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq236.png). It is easy to see that the following relations are valid:![ $$\displaystyle \begin{aligned} \cos \alpha +\cos 2\alpha +\dots +\cos n\alpha ={\mathrm{Re}\,} \mathcal{Z},\\ \sin \alpha +\sin 2\alpha +\dots +\sin n\alpha ={\mathrm{Im}\,} \mathcal{Z}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Eqube.png)Calculate ![ $$\mathcal {Z}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq237.png), using the formula for the geometric progression sum:![ $$\displaystyle \begin{aligned} \mathcal{Z}=\sum \limits _{k=1}^{n}e^{i\alpha k}=\dfrac{e^{i\alpha (n+1)}-e^{i\alpha }}{e^{i\alpha }-1}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbf.png)Simplify the obtained expression, multiplying the fraction by ![ $$1=\dfrac {e^{-i\alpha /2}}{e^{-i\alpha /2}}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq238.png) and performing simple transformations:![ $$\displaystyle \begin{aligned} \mathcal{Z}=\dfrac{e^{i\alpha (n+1)}-e^{i\alpha }}{e^{i\alpha }-1}\cdot \dfrac{e^{-i\alpha /2}}{e^{-i\alpha /2}}=\dfrac{e^{i\alpha (n+1/2)}-e^{i\alpha /2}}{e^{i\alpha /2}-e^{-i\alpha /2}}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbg.png)Denominator of the obtained fraction is ![ $$e^{i\alpha /2}-e^{-i\alpha /2}=2i\sin {\alpha /2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq239.png). Rewrite the exponents in the numerator, using Euler’s formula:![ $$\displaystyle \begin{aligned} \mathcal{Z}&amp;=\dfrac{1}{2i\sin{\alpha /2}}\Big [ \cos [(n+1/2)\alpha ]+i\sin [(n+1/2)\alpha ]-(\cos \alpha /2+i\sin \alpha /2) \Big ]\\ &amp;= \dfrac{\sin [(n+1/2)\alpha ]-\sin \alpha /2}{2\sin \alpha /2}+\dfrac{\cos [(n+1/2)\alpha ]-\cos \alpha /2}{2i\sin \alpha /2}. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbh.png)Further, use the known trigonometric formulae (see Appendix B “Trigonometric Formulae”, formulae ([B.​16](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ16)) and ([B.​18](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ18)))![../images/480021_1_En_4_Chapter/480021_1_En_4_Equbi_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equbi_HTML.png)

    We obtain

    ![ $$\displaystyle \begin{aligned} \mathcal{Z}=\dfrac{\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\cos [(n+1)\alpha /2]+i\,\dfrac{\sin (n\alpha /2)}{\sin \left (\alpha /2\right )}\sin [(n+1)\alpha /2], \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbj.png)

    whence directly follow the Lagrange’s identities.

1.  4.28

    *Proof.*

    Denote the predicate “![ $$(\cos \varphi +i\sin \varphi )^n = \cos n\varphi +i\sin n\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq240.png)” by *P*(*n*) and prove the statement ∀*n* *P*(*n*) by the mathematical induction method.

    Basis step

    For *n* = 1 we obtain the valid identity ![ $$(\cos \varphi +i\sin \varphi )^1 = \cos \varphi + i\sin \varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq241.png), therefore *P*(1) is true.

    Inductive step

    Suppose that *P*(*k*), ![ $$k\in \mathbb {N}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq242.png) is true. Prove the truth of the proposition *P*(*k* + 1). We need to prove that![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1} = \cos \, (k+1)\varphi +i\sin \, (k+1)\varphi . \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbk.png)Consider the expression ![ $$(\cos \varphi +i\sin \varphi )^{k+1}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq243.png) and represent it in the form![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}=(\cos \varphi +i\sin \varphi )^k\cdot (\cos \varphi +i\sin \varphi ). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbl.png)According to the inductive supposition, the first factor is![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k}=\cos \, k\varphi +i\sin \, k\varphi . \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbm.png)Then![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}=(\cos \, k\varphi +i\sin \, k\varphi )\cdot (\cos \varphi +i\sin \varphi ). \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbn.png)Open the brackets in the obtained expression, using the known identities for trigonometric functions, provided in Appendix B, formulae ([B.​11](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ11)) and ([B.​9](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ9)):![ $$\displaystyle \begin{aligned} \cos (a+b)=\cos a\cos b-\sin a\sin b,\\ \sin (a+b)=\sin a\cos b+\cos a\sin b, \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbo.png)assuming *a* = *kφ*, *b* = *φ*. We obtain![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^{k+1}&amp;=\underbrace{(\cos k\varphi \cos \varphi -\sin k\varphi \sin \varphi )}_{\cos \,(k+1)\varphi }{}\\ &amp;\quad +i\underbrace{(\sin k\varphi \cos \varphi +\cos k\varphi \sin \varphi )}_{\sin \,(k+1)\varphi }. \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbp.png)Hence, according to the mathematical induction principle, de Moivre’s formula![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^n = \cos n\varphi +i\sin n\varphi \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbq.png)

    is valid for all natural values ![ $$n\in \mathbb {N}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq244.png).

1.  4.29

    *Solution.*

    Consider a more general case of the problem statement and express ![ $$\cos n\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq245.png) and ![ $$\sin n\varphi $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq246.png) in terms and cosine and sine of the angle *φ*.

    For this, note that in the left side of de Moivre’s formula ([4.1](#480021_1_En_4_Chapter.xhtml_Sec1)) stands an expression that can be expanded by the Newton binomial formula (see page 192). Thus, represent the left side in the form:![ $$\displaystyle \begin{aligned} (\cos \varphi +i\sin \varphi )^n &amp;= \sum _{j=0}^n C(n,j)(\cos ^{n-j} \varphi )(i\sin \varphi )^j\\ &amp;=\sum _{j=0}^n i^j\,C(n,j)\cos ^{n-j}\!\varphi \,\sin ^j\!\varphi . \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbr.png)

    It is convenient to partition the sum into two sums—by even (*j* = 2*k*) and odd (*j* = 2*k* + 1) values of *j*, and introduce a new summation variable ![ $$k\in \mathbb {N}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq247.png):

    ![ $$\displaystyle \begin{aligned} &amp;(\cos \varphi +i\sin \varphi )^n\\ &amp;\quad =\sum _{k=0}^{\lfloor n/2\rfloor }i^{2k}C(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi \\ &amp;\qquad + \sum _{k=0}^{\lfloor (n-1)/2\rfloor }i^{2k+1}C(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi \\ &amp;\quad =\sum _{k=0}^{\lfloor n/2\rfloor }(-1)^kC(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi \\ &amp;\qquad +i\sum _{k=0}^{\lfloor (n-1)/2\rfloor }(-1)^kC(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi . \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbs.png)

    Now we only have to take advantage of the fact that ![ $$\cos n\varphi ={\mathrm {Re}\,} (\cos \varphi +i\sin \varphi )^n$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq248.png),

    ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq249_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq249_HTML.gif). We obtain formulae for cosine and sine of a multiple argument:![ $$\displaystyle \begin{aligned} &amp;\cos n\varphi =\sum _{k=0}^{\lfloor n/2\rfloor }(-1)^kC(n,2k)\cos ^{n-2k} \varphi \,\sin ^{2k}\varphi ,\\ &amp;\sin n\varphi =\sum _{k=0}^{\lfloor (n-1)/2\rfloor }(-1)^kC(n,2k+1)\cos ^{n-2k-1} \varphi \,\sin ^{2k+1}\varphi . \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbt.png)For *n* = 3 the obtained formulae take the form![ $$\displaystyle \begin{aligned} &amp;\cos 3\varphi =\sum _{k=0}^1(-1)^k C(3,2k)\cos ^{3-2k} \varphi \,\sin ^{2k}\varphi =\cos ^3\varphi -3\cos \varphi \sin ^2\varphi ,\\ &amp;\sin 3\varphi =\sum _{k=0}^1(-1)^k C(3,2k+1)\cos ^{3-2k-1} \varphi \,\sin ^{2k+1}\varphi =3\cos ^2\varphi \sin \varphi -\sin ^3\varphi . \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbu.png)

1.  4.30

    *Answer:*

    ![ $$\displaystyle \begin{aligned} \cos 4\varphi &amp;=\sum _{k=0}^2(-1)^k C(4,2k)\cos ^{4-2k} \varphi \,\sin ^{2k}\varphi \\ &amp;=\cos ^4\varphi -6\cos ^2\varphi \sin ^2\varphi +\sin ^4\varphi , \\ \sin 4\varphi &amp;=\sum _{k=0}^1(-1)^k C(4,2k+1)\cos ^{4-2k-1} \varphi \,\sin ^{2k+1}\varphi \\ &amp;=4\cos ^3\varphi \sin \varphi -4\cos \varphi \sin ^3\varphi . \end{aligned} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbv.png)

1.  4.31

    *Hint.*

    Multiply the brackets in the right side of factorization of the polynomial *p*(*z*) and compare the obtained coefficients at the same powers with the coefficients *p*(*z*).

1.  4.32*Solution.*

    1.  (1)Represent ![ $$z_1^2+z_2^2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq250.png) in the form![ $$\displaystyle \begin{aligned} z_1^2+z_2^2=(z_1+z_2)^2-2z_1 z_2 \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbw.png)and express the sum and the product of the roots *p*(*z*) by Viète formulae, proved in the previous problem:![ $$\displaystyle \begin{aligned} z_1^2+z_2^2=(-u)^2-2v=u^2-2v. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbx.png)
    2.  (2)

        ![ $$ \dfrac {1}{z_1^2}+\dfrac {1}{z_2^2}=\dfrac {z_1^2+z_2^2}{z_1^2 z_2^2}=\dfrac {u^2-2v}{v^2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq251.png).

1.  4.33

    *Answer:*

    1.  (1)

        ![ $$z_1^4+z_2^4=(u^2-2v)^2-2v^2$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq252.png);

    2.  (2)

        ![ $$\dfrac {1}{z_1^4}+\dfrac {1}{z_2^4}=\dfrac {(u^2-2v)^2-2v^2}{v^4}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq253.png).

1.  4.34*Answer:*

    1.  (1)

        ![ $$\sum \limits _{k=1}^3 z_k=-3$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq254.png), ![ $$\prod \limits _{k=1}^3 z_k=-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq255.png);

    2.  (2)

        ![ $$\sum \limits _{k=1}^4 z_k=0$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq256.png), ![ $$\prod \limits _{k=1}^4 z_k=20$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq257.png).

1.  4.35*Answer:*

    1.  (1)

        ![ $$\sum \limits _{k=1}^4 z_k=100$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq258.png), ![ $$\prod \limits _{k=1}^4 z_k=0$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq259.png);

    2.  (2)

        ![ $$\sum \limits _{k=1}^5 z_k=-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq260.png), ![ $$\prod \limits _{k=1}^5 z_k=-1$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq261.png).

1.  4.36

    *Solution.*

    In the determinant, add to the first row the second and the third rows:![ $$\displaystyle \begin{aligned} \Delta = \begin{vmatrix} z_1+z_2+z_3 &amp; z_1+z_2+z_3 &amp; z_1+z_2+z_3 \\ z_3 &amp; z_1 &amp; z_2 \\ z_2 &amp; z_3 &amp; z_1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equby.png)

    According to Viète formulae (see Problem [**4.31**](#480021_1_En_4_Chapter.xhtml_Par228) ), the sum of all roots of *z* [1] + *z* [2] + *z* [3] is equal to the coefficient of the quadratic term *z* ², taken with reversed sign. For the equation *z* ³ + *αz* + *β* = 0 we have *z* [1] + *z* [2] + *z* [3] = 0, and, therefore, in the determinant Δ the first row entirely consists of zero elements. It is clear that such a determinant is equal to zero.

1.  4.37

    *Answer:* *z* [1] = −2, *z* [2] = *z* [3] = 1.

1.  4.38

    *Answer:* *z* [1] = 7, ![ $$z_2=-\dfrac {5}{2}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq262.png), *z* [3] = 2.

1.  4.39*Answer:*

    1.  (a)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [2*i*, −2, *i*]^(*T*);

    2.  (b)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [*i*, 1, 2 + 2*i*]^(*T*);

    3.  (c)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [−3, 3, −2 + *i*]^(*T*);

    4.  (d)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [1, −1 + 2*i*, −2 − *i*]^(*T*).

1.  4.40*Answer:*

    1.  (a)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [2*i*, 1 + *i*, −2 + 2*i*]^(*T*);

    2.  (b)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [3 + 2*i*, −3 + *i*, 3 − *i*]^(*T*);

    3.  (c)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [2, 3 − *i*, −1 + 2*i*]^(*T*);

    4.  (d)

        [*x* [1], *x* [2], *x* [3]]^(*T*) = [−2 + 2*i*, 3*i*, 2 + *i*]^(*T*).

1.  4.41*Answer:*

    1.  (a)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [2 + *i*, *i*, −1 + *i*, −2, 1 + 2*i*]^(*T*);

    2.  (b)

        [*x* [1], *x* [2], *x* [3], *x* [4], *x* [5]]^(*T*) = [*i*, −2, −1 − *i*, 1 + *i*, 2 + 2*i*]^(*T*).

1.  4.42

    *Answer:* Hermitian are matrices 1) and 2).

1.  4.43

    *Answer:* diagonal elements of Hermitian matrix are valid.

1.  4.44

    *Proof.*

    Introduce the notation ![ $$W=\dfrac {1}{2}(Z_1Z_2+Z_2Z_1)$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq263.png) and find Hermitian conjugate matrix relative to *W*:![ $$\displaystyle \begin{aligned} W^H=\left (\dfrac{1}{2}(Z_1Z_2+Z_2Z_1)\right )^H{=}\dfrac{1}{2}((Z_1Z_2)^H+(Z_2Z_1)^H){=}\dfrac{1}{2}(Z_2Z_1+Z_1Z_2){=}W. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equbz.png)

    It is proved that *W* is a Hermitian matrix.

1.  4.45

    *Answer:* anti-Hermitian are matrices (1), (5), (6).

1.  4.46

    *Answer:* diagonal elements of anti-Hermitian matrix are purely imaginary values.

1.  4.47

    *Answer:* unitary are matrices (2), (3), (4), (6).

1.  4.48

    *Answer:* |*u* [1]|² + |*u* [2]|² = 1, ![ $$\varphi \in \mathbb {R}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq264.png) is any real number.

1.  4.49

    *Solution.*

    In this case, the student is wrong, since for *A* = 2*πiI*, where *I* is the identity matrix, we have ![ $$\exp (A)=e^{2\pi i}I=I$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq265.png), therefore, ![ $$\ln (\exp (A))=O\neq A$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq266.png).

1.  4.50

    *Hint.*

    For the diagonal matrix ![ $$\det (e^A)=e^{\lambda _1}e^{\lambda _2}\dots e^{\lambda _n}=e^{\mathrm {tr}\,A}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq267.png). As for the non-diagonal matrix, we either diagonalize it, if possible, or, with any predefined accuracy, approximate it by a sequence of matrices, each being diagonalizable

1.  4.51

    *Proof.*

    Let *U* be an arbitrary unitary matrix. Using property (6) of Hermitian conjugate on page 181, represent the modulus of the determinant *U* in the following form:![ $$\displaystyle \begin{aligned} |\det U|=\sqrt{(\det U)(\det U)^*}=\sqrt{(\det U)(\det U^H)}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equca.png)Since the product of the determinants of matrices is equal to the determinant of their product, ![ $$\forall A,B\;(\det A\cdot \det B = \det (AB))$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq268.png), then![ $$\displaystyle \begin{aligned} |\det U|=\sqrt{\det (UU^H)}=\sqrt{\det I}=1\. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equcb.png)

    Thus, the modulus of the determinant of the unitary matrix is equal to one.

1.  4.52

    *Answer:* [*σ* [1], *σ* [2]] = 2*iσ* [3], [*σ* [2], *σ* [3]] = 2*iσ* [1], [*σ* [3], *σ* [1]] = 2*iσ* [2].

1.  4.53

    *Answer:* *σ* [1] *σ* [2] *σ* [3] = *iI*, where *I* is the identity matrix of size 2 × 2.

1.  4.55

    *Answer:* *β* ² = *I*, where *I* is an identity matrix of size 4 × 4.

1.  4.56

    *Answer:*

    ![ $$\displaystyle \begin{aligned} \alpha _1\alpha _2\alpha _3\beta = \begin{bmatrix} 0 &amp; 0 &amp; -i &amp; 0 \\ 0 &amp; 0 &amp; 0 &amp; -i \\ i &amp; 0 &amp; 0 &amp; 0 \\ 0 &amp; i &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_Equcc.png)

1.  4.57

    *Solution.*

    The state of the qubit ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq269_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq269_HTML.gif) is described by the matrix ![ $$\begin {bmatrix} 1 \\ 0 \end {bmatrix} $$ ](images/480021_1_En_4_Chapter/480021_1_En_4_Chapter_TeX_IEq270.png). Taking into account the matrix representation of the quantum elements *H*, *S* and *X* from Table [4.1](#480021_1_En_4_Chapter.xhtml_Tab1), we obtain![../images/480021_1_En_4_Chapter/480021_1_En_4_Equcd_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equcd_HTML.png)Thus, as a result of the quantum circuit’s action on a qubit in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq271_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq271_HTML.gif), it passes to the state![../images/480021_1_En_4_Chapter/480021_1_En_4_Equce_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equce_HTML.png)

1.  4.58*Answer:* as a result of the quantum circuit’s action on a qubit in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq272_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq272_HTML.gif), it passes to the state![../images/480021_1_En_4_Chapter/480021_1_En_4_Equcf_HTML.png](images/480021_1_En_4_Chapter/480021_1_En_4_Equcf_HTML.png)

1.  4.59

    *Answer:* a qubit in the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq273_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq273_HTML.gif), passes to the state ![../images/480021_1_En_4_Chapter/480021_1_En_4_IEq274_HTML.gif](images/480021_1_En_4_Chapter/480021_1_En_4_IEq274_HTML.gif).

Footnotes[1](#480021_1_En_4_Chapter.xhtml_Fn1_source)[2](#480021_1_En_4_Chapter.xhtml_Fn2_source)[3](#480021_1_En_4_Chapter.xhtml_Fn3_source)[4](#480021_1_En_4_Chapter.xhtml_Fn4_source)[5](#480021_1_En_4_Chapter.xhtml_Fn5_source)[6](#480021_1_En_4_Chapter.xhtml_Fn6_source)[7](#480021_1_En_4_Chapter.xhtml_Fn7_source)[8](#480021_1_En_4_Chapter.xhtml_Fn8_source)[9](#480021_1_En_4_Chapter.xhtml_Fn9_source)[10](#480021_1_En_4_Chapter.xhtml_Fn10_source)[11](#480021_1_En_4_Chapter.xhtml_Fn11_source)[12](#480021_1_En_4_Chapter.xhtml_Fn12_source)[13](#480021_1_En_4_Chapter.xhtml_Fn13_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_5](https://doi.org/10.1007/978-3-030-61541-3_5)

# 5. Vector Spaces

Sergei Kurgalin^([1](#480021_1_En_5_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_5_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

By *n*-**dimensional arithmetic vector** , we will mean an ordered set of *n* real numbers.

The numbers *x* [*i*] (*i* = 1, 2, …, *n*) are called **coordinates** or **components** of the vector ***x***. They are written either in the row: ***x*** = (*x* [1], *x* [2], …, *x* [*n*]), or in the column:![ $$\displaystyle \begin{aligned} \boldsymbol{x}= \begin{bmatrix} x_{1}\\ x_{2}\\ \vdots\\ x_{n} \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ1.png)(5.1)

For designation of vectors and distinguishing them from scalar values, bold font is used, for example, ***a***, ***b***, ***c***, etc.^([^(31)](#fn31))

The vectors ***x*** = (*x* [1], *x* [2], …, *x* [*n*]) and ***y*** = (*y* [1], *y* [2], …, *y* [*n*]) are called **equal vectors** , if the equalities *x* [1] = *y* [1], *x* [2] = *y* [2], …, *x* [*n*] = *y* [*n*] are valid.

**Sum** of the vectors ***x*** and ***y*** is the vector![ $$\displaystyle \begin{aligned} \boldsymbol{x}+\boldsymbol{y}=(x_1+y_1, x_2+y_2, \dots, x_n+y_n). \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ2.png)(5.2)**Product** of the number *α* and a vector ***x*** is the vector![ $$\displaystyle \begin{aligned} \alpha \boldsymbol{x}=(\alpha x_1, \alpha x_2, \dots, \alpha x_n). \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ3.png)(5.3)**Difference** of the vectors ***x*** and ***y*** is the vector![ $$\displaystyle \begin{aligned} \boldsymbol{x}-\boldsymbol{y}=\boldsymbol{x}+(-1)\boldsymbol{y}=(x_1-y_1, x_2-y_2, \dots, x_n-y_n). \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ4.png)(5.4)

**Zero vector** , or **null vector**, is the vector ***0*** = (0, 0, …, 0) that has zero coordinates. It is obvious that ***x*** + ***0*** = ***x*** −***0*** = ***x***.

For the vector ![ $$\boldsymbol {x} \in \mathbb R$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq4.png), by −***x*** denote the vector with the coordinates![ $$\displaystyle \begin{aligned} (-x_1, -x_2, \dots, -x_n), \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ5.png)(5.5)such a vector being referred to as **opposite** relative to ***x***.

From the introduced definitions, it follows that −***x*** = (−1) ⋅***x*** and ***x*** + (−***x***) = ***0***.

A set of all arithmetic vectors with the operations of addition and multiplication introduced on them is called a *n*-**dimensional arithmetic space** and denoted by ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq5.png) [[30](#480021_1_En_5_Chapter.xhtml_CR30)].

Example 5.1

![ $$\mathbb R^1$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq6.png) is a one-dimensional space  (line), ![ $$\mathbb R^2$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq7.png) is a two-dimensional space  (plane) and ![ $$\mathbb R^3$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq8.png) is a three-dimensional space  .![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq9.png)

## 5.1 Linear Dependence of Vectors in the Space ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq10.png)

Consider a set of vectors ![ $$\boldsymbol {x}_1,\boldsymbol {x}_2, \dots , \boldsymbol {x}_k \in \mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq11.png) and the real numbers ![ $$\alpha _1,\alpha _2, \dots , \alpha _k \in \mathbb R$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq12.png).

The vector ***x*** = *α* [1] ⋅***x*** [1] + *α* [2] ⋅***x*** [2] + ⋯ + *α* [*k*] ⋅***x*** [*k*] is called a **linear combination of vectors** ***x*** [1], ***x*** [2], …, ***x*** [*k*].

Example 5.2Let there be given the vectors![ $$\displaystyle \begin{aligned} \boldsymbol{x}_1= \begin{bmatrix} 3\\ -2\\ -1 \end{bmatrix},\;\; \boldsymbol{x}_2= \begin{bmatrix} 4\\ 3\\ 0 \end{bmatrix},\;\; \boldsymbol{x}_3= \begin{bmatrix} 5\\ 3\\ 7 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ6.png)(5.6)Then, the vector ![ $$\boldsymbol {x}=2\boldsymbol {x}_1-3\boldsymbol {x}_2+\boldsymbol {x}_3=\begin {bmatrix} -1\\-10\\ 5\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq13.png) is the linear combination of vectors ***x*** [1], ***x*** [2], ***x*** [3].![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq14.png)

A system of vectors ***x*** [1], ***x*** [2], …, ***x*** [*k*] is referred to as **linearly independent** one, if from the equality *α* [1] ⋅***x*** [1] + *α* [2] ⋅***x*** [2] + ⋯ + *α* [*k*] ⋅***x*** [*k*] = ***0***, it follows that *α* [1] = *α* [2] = ⋯ = *α* [*k*] = 0.

If there exists a set of real numbers *α* [1], *α* [2], …, *α* [*k*], among which at least one is not equal to zero, then the system of vectors is referred to as **linearly dependent** one.

Example 5.3

Given are the vectors ***x*** [1] = (2, −3) and ***x*** [2] = (4, 5). Show that they are linearly independent.

Find the solution of the system of equations![ $$\displaystyle \begin{aligned} \alpha_1 \begin{bmatrix} 2\\ -3 \end{bmatrix}+ \alpha_2 \begin{bmatrix} 4\\ 5 \end{bmatrix}= \begin{bmatrix} 0\\ 0 \end{bmatrix}, \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ7.png)(5.7)![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} \alpha_1 \cdot 2 + \alpha_2 \cdot 4 &amp; = &amp; 0,\\ \alpha_1 \cdot (-3) + \alpha_2 \cdot 5 &amp; = &amp; 0\. \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ8.png)(5.8)Since this system has the unique solution *α* [1] = *α* [2] = 0, the vectors ***x*** [1] and ***x*** [2] are linearly independent. ![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq15.png)NoteAssume that the vectors ***x*** [1], ***x*** [2], …, ***x*** [*k*] are linearly dependent. Then, at least one of the coefficients *α* [*i*] is other than zero (for example, *α* [1]≠0). In this case, we can write![ $$\displaystyle \begin{aligned} \boldsymbol{x}_1=-\dfrac{\alpha_2}{\alpha_1}\boldsymbol{x}_2-\dfrac{\alpha _3}{\alpha_1}\boldsymbol{x}_3- \dots - \dfrac{\alpha_k}{\alpha_1}\boldsymbol{x}_k. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ9.png)(5.9)

Thus, if the vectors are linearly dependent, then one of them is linearly expressed in terms of all others [[30](#480021_1_En_5_Chapter.xhtml_CR30)]. The converse is also true: if one of the vectors of the set is linearly expressed in terms of the others, then these vectors are linearly dependent. The last property can be considered as a definition of linear dependence of vectors.

## 5.2 Basis in the Space ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq16.png)

Prior to introducing the concept of basis in the vector space ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq17.png), let us prove the following theorem.

Theorem 5.1

*Any system of n *+ 1 *vectors in the space* ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq18.png) *is linearly dependent.*

ProofTake arbitrary *n* + 1 vectors![ $$\displaystyle \begin{aligned} \boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}), \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ10.png)(5.10)where *i* = 1, 2, …, *n* + 1.Construct their linear combination and equate it to zero vector :![ $$\displaystyle \begin{aligned} \alpha_1 \cdot \boldsymbol{x}_1+\alpha_2 \cdot \boldsymbol{x}_2+\dots+\alpha _{n+1} \cdot \boldsymbol{x}_{n+1} = \boldsymbol{0}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ11.png)(5.11)Writing this equality in a coordinate-wise manner, we arrive at a system of *n* equations with *n* + 1 unknowns *α* [1], *α* [2], …, *α* [*n*+1]:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ12_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equ12_HTML.png)(5.12)

The matrix of the system ([5.12](#480021_1_En_5_Chapter.xhtml_Equ12)) differs from the respective augmented matrix only in the zero column, this is why their ranks coincide. Therefore, according to the Kronecker–Capelli theorem  , the system has infinitely many solutions. They necessarily include a non-zero solution. Thus, there exists a non-zero set of coefficients *α* [1], *α* [2], …, *α* [*n*+1], for which the linear combination of vectors ***x*** [1], ***x*** [2], …, ***x*** [*n*+1] is equal to a non-zero vector. Therefore, the vectors ***x*** [*i*], where ![ $$1\leqslant i\leqslant n+1$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq19.png), are linearly dependent.

Any system of *n* linearly independent vectors ***b*** [1], ***b*** [2], …, ***b*** [*n*] is called a **basis** of a vector space.

Consider in the space ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq20.png) the system of vectors:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ13_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equ13_HTML.png)(5.13)These vectors are linearly independent, since from the condition![ $$\displaystyle \begin{aligned} \alpha_1 \cdot \boldsymbol{e}_1+ \dots + \alpha_n \cdot \boldsymbol{e}_n = \boldsymbol{0} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ14.png)(5.14)directly follows the system of equalities *α* [1] = *α* [2] = ⋯ = *α* [*n*] = 0.

The vectors ***e*** [1], ***e*** [2], …, ***e*** [*n*] are called **normalized vectors** of the space ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq21.png); they form the basis in this space.

**Conclusion**: a linearly independent system of vectors in ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq22.png) can have a maximum of *n* vectors.

Consider a system of *n* vectors![ $$\displaystyle \begin{aligned} \boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}),\;\text{ where } i=1,2,\dots,n. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ15.png)(5.15)Construct a matrix of coordinates of the vectors:![ $$\displaystyle \begin{aligned} \begin{bmatrix} x_{11} &amp; x_{12} &amp; \dots &amp; x_{1n}\\ x_{21} &amp; x_{22} &amp; \dots &amp; x_{2n}\\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ x_{n1} &amp; x_{n2} &amp; \dots &amp; x_{nn} \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ16.png)(5.16)

Such a matrix is called a **matrix of a system of vectors** , and its determinant is called a **determinant of a system of vectors** .

Theorem 5.2

*In order for a system of n vectors to be the basis, it is necessary and sufficient that the determinant of the system is other than zero.*

ProofConsider an arbitrary system of *n* vectors![ $$\displaystyle \begin{aligned} \boldsymbol{x}_i=(x_{1i},x_{2i},\dots,x_{ni}),\;\; i=1,2,\dots,n. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ17.png)(5.17)Construct their linear combination and equate it to zero vector:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ18_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equ18_HTML.png)(5.18)

We will obtain a homogeneous system of *n* equations with *n* unknowns and a determinant other than zero. In this case, such a system has only a zero solution, i.e. *α* [*i*] = 0, where *i* = 1, 2, …, *n*, and the system of vectors is a basis.

Theorem 5.3*Assume that the vectors* ***x*** [1], ***x*** [2], …, ***x*** [*n*] *form a basis. Then, any vector* ***y*** *of* ![ $$\mathbb R^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq23.png) *can be represented, uniquely, in the form of a linear combination of the vectors* ***x*** [*i*] (*i *= 1, 2, …, *n*):![ $$\displaystyle \begin{aligned} \boldsymbol{y}=\alpha_1 \cdot \boldsymbol{x}_1 + \alpha_2 \cdot \boldsymbol{x}_2 +\dots+ \alpha_n \cdot \boldsymbol{x}_n. {} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ19.png)(5.19)ProofWrite the expansion ([5.19](#480021_1_En_5_Chapter.xhtml_Equ19)) in projections:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ20_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equ20_HTML.png)(5.20)

We have obtained a non-homogeneous system of *n* equations with *n* unknowns. Since the determinant of this system is other than zero, by virtue of Cramer’s rule, this system has the unique solution.

Note

The formula ([5.19](#480021_1_En_5_Chapter.xhtml_Equ19)) is called an **expansion of the vector** ***y*** **in the basis** ***x*** [*i*] (*i* = 1, 2, …, *n*).

Example 5.4

Show that the vectors ***a*** = (1, 1, 4), ***b*** = (0, −3, 2) and ***c*** = (2, 1, −1) form a basis.

Construct the determinant of the system of vectors and compute it:![ $$\displaystyle \begin{aligned} \left|\begin{array}{ccc} 1 &amp; 0 &amp; 2\\ 1 &amp; -3 &amp; 1\\ 4 &amp; 2 &amp; -1\\ \end{array}\right|= 1\cdot (3-2) + 2\cdot (2+12)=29\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ21.png)(5.21)

Since the determinant of the system is other than zero, the vectors ***a***, ***b*** and ***c*** form a basis.

Example 5.5

Expand the vector ***d*** = (6, 5, −14) in the basis (***a***, ***b***, ***c***) (see previous example).

Represent the vector ***d*** in the form of the expansion:![ $$\displaystyle \begin{aligned} \boldsymbol{d}=\alpha_1 \cdot \boldsymbol{a}+\alpha_2 \cdot \boldsymbol{b}+\alpha_3 \cdot \boldsymbol{c}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ22.png)(5.22)We have![ $$\displaystyle \begin{aligned} \begin{bmatrix} 6\\ 5\\ -14 \end{bmatrix}= \alpha_1 \begin{bmatrix} 1\\ 1\\ 4 \end{bmatrix}+ \alpha_2 \begin{bmatrix} 0\\ -3\\ 2 \end{bmatrix}+ \alpha_3 \begin{bmatrix} 2\\ 1\\ -1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ23.png)(5.23)Write this equality in the form of the system of linear equations:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{ccccr} \alpha_1 &amp; &amp; +2\alpha_3 &amp; = &amp; 6,\\ \alpha_1 &amp; -3\alpha_2 &amp; + \alpha_3 &amp; = &amp; 5,\\ 4\alpha_1 &amp; +2\alpha_2 &amp; - \alpha_3 &amp; = &amp; -14.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ24.png)(5.24)

The obtained system has the unique solution *α* [1] = −2, *α* [2] = −1, *α* [3] = 4\. Thus, ***d*** = −2***a*** −***b*** + 4***c***. ![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq24.png)

## 5.3 Euclidean Vector Space

In an arbitrary *n*-dimensional vector space, it is possible to introduce a **scalar product** (known also as **inner product** , or **dot product** )—the rule according to which the two vectors ***a***, ![ $$\boldsymbol {b}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq25.png) are associated with the number (***a*** ⋅***b***). The scalar product suggests such analogues of a spatial arrangement of the multidimensional vectors ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq26.png) as orthogonality  and collinearity  . By definition, the scalar product of the vectors ***a*** = (*a* [1], *a* [2], …, *a* [*n*]) and ***b*** = (*b* [1], *b* [2], …, *b* [*n*]) is computed by the formula:![ $$\displaystyle \begin{aligned} (\boldsymbol{a}\cdot\boldsymbol{b}) = a_1b_1+a_2b_2+\dots+a_nb_n.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ25.png)(5.25)

Note that with the help of the summation sign, the variable (***a*** ⋅***b***) is compactly written as ![ $$(\boldsymbol {a}\cdot \boldsymbol {b})=\sum \limits _{i=1}^n a_ib_i$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq27.png).

Let us enumerate the properties of a scalar product.

For arbitrary ***a***, ***a*** [1], ***a*** [2], ![ $$\boldsymbol {b}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq28.png) and ![ $$\alpha \in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq29.png), the following equalities are valid  :

1.  (1)

    (***a*** ⋅***b***) = (***b*** ⋅***a***) (symmetry);

2.  (2)

    ((***a*** [1] + ***a*** [2]) ⋅***b***) = (***a*** [1] ⋅***b***) + (***a*** [2] ⋅***b***) (linearity);

3.  (3)

    (*α* ***a*** ⋅***b***) = *α*(***a*** ⋅***b***) (linearity);

4.  (4)

    ![ $$(\boldsymbol {a}\cdot \boldsymbol {a})\geqslant 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq30.png), and (***a*** ⋅***a***) = 0 ⇔***a*** = ***0*** (non-negativity).

Note

For the scalar product of the vectors ***a*** and ***b***, the designations (***a***, ***b***), ***a*** ⋅***b*** or ***ab*** are also used.

Example 5.6Let *n* = 4, and in the coordinate notation, the vectors have the form, ***a*** = (10, −2, 1, 9), ***b*** = (0, 3, 4, −2) and ***c*** = (−12, 2, −4, −5). Then,![ $$\displaystyle \begin{aligned} \boldsymbol{a}\cdot\boldsymbol{b} &amp;= 10\cdot 0+(-2)\cdot 3+1\cdot 4+9\cdot(-2)=-20,\\ \boldsymbol{a}\cdot\boldsymbol{c} &amp;= 10\cdot (-12)+(-2)\cdot 2+1\cdot (-4)+9\cdot(-5)=-173,\\ \boldsymbol{b}\cdot\boldsymbol{c} &amp;= 0\cdot (-12)+3\cdot 2+4\cdot (-4)+(-2)\cdot(-5)=0\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equf.png)![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq31.png)Example 5.7

Show that if the condition (***a*** ⋅***t***) = (***b*** ⋅***t***) is valid for all ![ $$\boldsymbol {t}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq32.png), then the vectors ***a*** and ***b*** are equal to each other.

ProofBased on the property of linearity, represent the equality (***a*** ⋅***t***) = (***b*** ⋅***t***) in the equivalent form![ $$\displaystyle \begin{aligned} (\boldsymbol{a}\cdot\boldsymbol{t})=(\boldsymbol{b}\cdot\boldsymbol{t}) \Leftrightarrow ((\boldsymbol{a}-\boldsymbol{b})\cdot\boldsymbol{t})=0\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ26.png)(5.26)Into the obtained equality, substitute ***t*** = ***a*** −***b***. Then, according to the property of non-negativity, we have (***a*** −***b***) = ***0*** or ***a*** = ***b***, which is what we set out to prove.![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq33.png)

**Length** , or **norm**,  of a vector is the value ![ $$\| \boldsymbol {a} \| = \sqrt {(\boldsymbol {a}\cdot \boldsymbol {a})}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq34.png).

Note the following easily provable properties of the norm, which are valid for arbitrary vectors ***a*** and ***b*** of Euclidean space  :

1.  (1)

    ![ $$\| \boldsymbol {a} \|\geqslant 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq35.png), and ∥***a***∥ = 0 ⇔***a*** = 0;

2.  (2)

    ∥*α* ***a***∥ = abs(*α*)∥***a***∥ for all ![ $$\alpha \in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq36.png);

3.  (3)

    ![ $$\| \boldsymbol {a}+\boldsymbol {b} \|\leqslant \| \boldsymbol {a} \|+\| \boldsymbol {b} \|$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq37.png).

The last inequality is referred to as a **triangle inequality** or **Minkowski** ^([^(32)](#fn32)) **inequality** .

Example 5.8For the vectors ***a*** = (0, −1, −1, 3, 1) and ***b*** = (5, −3, 0, −2, −1) in the space ![ $$\mathbb {R}^5$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq38.png), we have![ $$\displaystyle \begin{aligned} \| \boldsymbol{a} \|&amp;=\sqrt{(\boldsymbol{a}\cdot\boldsymbol{a})}=\sqrt{0+(-1)^2+(-1)^2+3^2+1^2}=\sqrt{12};\\ \| \boldsymbol{b} \|&amp;=\sqrt{(\boldsymbol{b}\cdot\boldsymbol{b})}=\sqrt{(-5)^2+(-3)^2+0^2+(-2)^2+(-1)^2}=\sqrt{39}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equg.png)![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq39.png)

**Orthogonal** are the vectors whose scalar product is equal to zero. Usually, the orthogonal vectors are designated as ***a*** ⊥***b***.

A set of vectors, where all vectors are pairwise orthogonal, is naturally called **orthogonal**. If in such a set all vectors have a unit norm, then such a set is **orthonormal** .

Of course, in an arbitrary basis, the vectors might not possess the property of pairwise orthogonality, a fortiori orthonormality. Show that there exists a possibility to construct a new basis from the original one, and in the new basis, all the vectors will be pairwise orthogonal. Such a procedure is called the **Gram** ^([^(33)](#fn33)) **–Schmidt** ^([^(34)](#fn34)) **process** (orthogonalization).

Assume that in a vector Euclidean space with a norm, a basis (***p*** [1], ***p*** [2], …, ***p*** [*n*]) is set. The procedure of constructing a new orthonormal basis consists in performing the following steps.

Successively compute the vectors ***q*** [1], ***q*** [2], …, ***q*** [*n*] by the formulae:![ $$\displaystyle \begin{aligned} \boldsymbol{t}_1&amp;=\boldsymbol{p}_1, \quad \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|},\\ \boldsymbol{t}_2&amp;=\boldsymbol{p}_2-(\boldsymbol{p}_2,\boldsymbol{q}_1)\boldsymbol{q}_1, \quad \boldsymbol{q}_2=\dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|},\\ \boldsymbol{t}_3&amp;=\boldsymbol{p}_3-(\boldsymbol{p}_3,\boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{p}_3,\boldsymbol{q}_2)\boldsymbol{q}_2, \quad \boldsymbol{q}_3=\dfrac{\boldsymbol{t}_3}{\|\boldsymbol{t}_3\|},\\ &amp;\dots\\ \boldsymbol{t}_n&amp;=\boldsymbol{p}_n-(\boldsymbol{p}_n,\boldsymbol{q}_1)\boldsymbol{q}_1-\dots-(\boldsymbol{p}_n,\boldsymbol{q}_{n-1})\boldsymbol{q}_{n-1}, \quad \boldsymbol{q}_n=\dfrac{\boldsymbol{t}_n}{\|\boldsymbol{t}_n\|}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equh.png)

The obtained basis (***q*** [1], ***q*** [2], …, ***q*** [*n*]) is orthonormal.

## 5.4 Eigenvalues and Eigenvectors of a Matrix

Two matrices *A* and *A′*, bound by the relation![ $$\displaystyle \begin{aligned} A'=P^{-1}AP,{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ27.png)(5.27)where *P* is some invertible matrix, are referred to as **similar** . In this case, the designation *A′*∼ *A* is used.Note

Transition from the matrix *A* to *A′* is called **similarity transformation** .

Example 5.9Matrices ![ $$\begin {bmatrix} 1 &amp; -3\\-1 &amp; 2\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq40.png) and ![ $$\begin {bmatrix}-2 &amp; 1\\-9 &amp; 5\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq41.png) are similar, since the following equality is valid:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 1\\ -9 &amp; 5 \end{bmatrix}= \begin{bmatrix} 1 &amp; -1\\ -2 &amp; 1 \end{bmatrix}^{-1} \begin{bmatrix} 1 &amp; -3\\ -1 &amp; 2 \end{bmatrix} \begin{bmatrix} 1 &amp; -1\\ -2 &amp; 1 \end{bmatrix}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ28.png)(5.28)

Indeed, ![ $$\begin {bmatrix} 1 &amp; -1\\-2 &amp; 1\end {bmatrix}^{-1}=\begin {bmatrix}-1 &amp; -1\\-2 &amp; -1\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq42.png), and the equality ([5.28](#480021_1_En_5_Chapter.xhtml_Equ28)) is easily verified by a direct multiplication of the matrices. ![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq43.png)

Theorem 5.4 (On the Matrix Similarity Properties)*The following properties of similarity are valid:*

1.  (1)

    *A *∼* A—reflexivity;*

2.  (2)

    *A *∼* B *⇒* B *∼* A—symmetry;*

3.  (3)

    ((*A *∼* B*) ***and*** (*B *∼* C*)) ⇒ (*A *∼* C*)*—transitivity.*

It follows from the theorem on the matrix similarity properties that the similarity of matrices is an equivalence relation [[1](#480021_1_En_5_Chapter.xhtml_CR1), [41](#480021_1_En_5_Chapter.xhtml_CR41), [53](#480021_1_En_5_Chapter.xhtml_CR53)].

Two similar matrices have equal determinants. Indeed, from the definition of ([5.27](#480021_1_En_5_Chapter.xhtml_Equ27)), it follows that![ $$\displaystyle \begin{aligned} |A'| = |P^{-1}AP|= |P^{-1}|\,|A|\,|P| = |A|. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ29.png)(5.29)

Note that the equality of the determinants does not at all imply the similarity of the matrices.

Example 5.10

Find out whether the following matrices are similar: ![ $$\begin {bmatrix} 0 &amp; 1 \\ 1 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq44.png) and ![ $$\begin {bmatrix} 1 &amp; 0\\ 1 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq45.png).

The determinants of these matrices are equal to − 1 and 1, respectively. Therefore, these matrices do not possess the property of similarity.![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq46.png)

The number *λ* and the non-zero vector ***b*** are referred to as **eigenvalue** and **eigenvector** of the matrix *A*, respectively, if the following equality is valid:![ $$\displaystyle \begin{aligned} A\boldsymbol{b} = \lambda\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ30.png)(5.30)The vector ***b*** is considered as a column vector. In order to find ***b*** and *λ*, represent Eq. ([5.30](#480021_1_En_5_Chapter.xhtml_Equ30)) in the following form:![ $$\displaystyle \begin{aligned} (A-\lambda I)\boldsymbol{b} = 0, \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ31.png)(5.31)where *I* is an identity matrix.We have obtained a homogeneous system of linear equations  . In order for it to have a non-zero solution, it is necessary and sufficient that the determinant of the matrix *A* − *λI* is equal to zero. Thus, in order to find *λ*, we should solve the equation![ $$\displaystyle \begin{aligned} |A-\lambda I| = 0 \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ32.png)(5.32)or, in an expanded notation![../images/480021_1_En_5_Chapter/480021_1_En_5_Equ33_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equ33_HTML.png)(5.33)

This equation is referred to as **characteristic equation** .

If we expand the determinant, we obtain a polynomial of power *n* relative to the variable *λ*:![ $$\displaystyle \begin{aligned} p(\lambda)=(-\lambda)^n + h_1(-\lambda)^{n-1} +\dots + h_{n-1}(-\lambda) + h_n,{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ34.png)(5.34)and the following properties are valid:

*   the coefficient *h* [1] is equal to the trace of the matrix *A*: *h* [1] = tr *A* = *a* [11] + *a* [22] + ⋯ + *a* [*nn*];

*   the constant term *h* [*n*] coincides with the determinant: ![ $$h_n=\det A$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq47.png).

The polynomial ([5.34](#480021_1_En_5_Chapter.xhtml_Equ34)) is also referred to as **characteristic** .

It is known that characteristic polynomials of similar matrices coincide.

According to the fundamental theorem of algebra, the characteristic equation ([5.30](#480021_1_En_5_Chapter.xhtml_Equ30)) has no more than *n* solutions. For each solution *λ*, it is associated with the eigenvector ***b***.

Note

Although the eigenvalue can be equal to zero, the eigenvector, by definition, is always different from the zero vector.

Example 5.11Find the eigenvalues and eigenvectors of the matrix![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 1 &amp; 1 &amp; 3\\ 1 &amp; 5 &amp; 1\\ 3 &amp; 1 &amp; 1\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ35.png)(5.35)Compute the determinant of the matrix *A* − *λI* and equate it to zero:![ $$\displaystyle \begin{aligned} |A-\lambda I|&amp;= \left| \begin{array}{ccc} 1-\lambda &amp; 1 &amp; 3\\ 1 &amp; 5-\lambda &amp; 1\\ 3 &amp; 1 &amp; 1-\lambda\\ \end{array} \right|\\ &amp;=(1-\lambda)\cdot [(5-\lambda)\cdot(1-\lambda)-1]-(1-\lambda)+3+3\cdot[1-3\cdot(5-\lambda)]\\ &amp;= (1-\lambda)\cdot(\lambda^2-6\cdot\lambda+3)+9\cdot\lambda-39=-\lambda^3+7\cdot\lambda^2-36\\ &amp;=-(\lambda+2)\cdot(\lambda^2-9\cdot\lambda+18)=0\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equi.png)Solving this equation, we will obtain three roots, *λ* [1] = −2, *λ* [2] = 6 and *λ* [3] = 3\. For each *λ*, find the eigenvector associated with it.

1.  1.Let *λ* = −2\. Then,![ $$\displaystyle \begin{aligned} A-\lambda_1 I= \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ36.png)(5.36)Assuming that ***b*** = (*x*, *y*, *z*), we will obtain the system of equations![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} 3x+y+3z &amp; = &amp; 0,\\ x+7y+z &amp; = &amp; 0,\\ 3x+y+3z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ37.png)(5.37)Write the matrix that corresponds to this system:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ38.png)(5.38)Add to the third row of this matrix the second one, multiplied by (−1):![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3 &amp; 1 &amp; 3\\ 1 &amp; 7 &amp; 1\\ 0 &amp; 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ39.png)(5.39)Drop the zero row and exchange places of the second and the first rows. Then, we have![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 7 &amp; 1\\ 3 &amp; 1 &amp; 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ40.png)(5.40)Bring the matrix to echelon form; add to the second row the first one, multiplied by − 3\. We obtain![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; 7 &amp; 1\\ 0 &amp; -20 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ41.png)(5.41)Proceed to the equations and write![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{ccccc} x &amp; +7y &amp; +z &amp; = &amp; 0,\\ {} &amp; y &amp; {} &amp; = &amp; 0, \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ42.png)(5.42)

    or *x* + *z* = 0.

    As a free variable, select *z*. Then, assume that *z* = 1, and then *x* = −1.

    Thus, ***b*** [1] = (−1, 0, 1).

2.  2.For *λ* = 6, we obtain the system:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -5x+y+3z &amp; = &amp; 0,\\ x-y+z &amp; = &amp; 0,\\ 3x+y-5z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ43.png)(5.43)In order to find the vector ***b*** [2], write the matrix of this system and its transformations:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -5 &amp; 1 &amp; 3\\ 1 &amp; -1 &amp; 1\\ 3 &amp; 1 &amp; -5 \end{bmatrix}\to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ -5 &amp; 1 &amp; 3\\ 3 &amp; 1 &amp; -5 \end{bmatrix}\to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ 0 &amp; -4 &amp; 8\\ 0 &amp; 4 &amp; -8 \end{bmatrix} \to \begin{bmatrix} 1 &amp; -1 &amp; 1\\ 0 &amp; 1 &amp; -2\\ \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equj.png)Proceed to the system of equations:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x-y &amp; = &amp; -z,\\ y &amp; = &amp; 2z.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ44.png)(5.44)

    Assuming that *z* = 1, we find *y* = 2 and *x* = 1.

    Thus, ***b*** [2] = (1, 2, 1).

3.  3.For *λ* = 3, we have the system:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -2x+y+3z &amp; = &amp; 0,\\ x+2y+z &amp; = &amp; 0,\\ 3x+y-2z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ45.png)(5.45)In order to find the vector ***b*** [3], we perform similar equivalent transformations:![ $$\displaystyle \begin{aligned} \begin{bmatrix} -2 &amp; 1 &amp; 3\\ 1 &amp; 2 &amp; 1\\ 3 &amp; 1 &amp; -2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ -2 &amp; 1 &amp; 3\\ 3 &amp; 1 &amp; -2 \end{bmatrix}\to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ 0 &amp; 5 &amp; 5\\ 0 &amp; -5 &amp; -5 \end{bmatrix} \to \begin{bmatrix} 1 &amp; 2 &amp; 1\\ 0 &amp; 1 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equk.png)Proceed to the system of equations:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x+2y &amp; = &amp; -z,\\ y &amp; = &amp; -z.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ46.png)(5.46)

    Assuming that *z* = 1, we find *y* = −1 and *x* = 1.

    Thus, the matrix *A* has the following eigenvalues and eigenvectors corresponding to them:![ $$\displaystyle \begin{aligned} \lambda_1 &amp; {}=-2,\; \boldsymbol{b}_1=(-1, 0, 1), \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ47.png)(5.47)![ $$\displaystyle \begin{aligned} \lambda_2 &amp; {}= 6,\; \boldsymbol{b}_2=( 1, 2, 1), \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ48.png)(5.48)![ $$\displaystyle \begin{aligned} \lambda_3 &amp; {}= 3,\; \boldsymbol{b}_3=( 1,-1, 1). \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ49.png)(5.49)

    ![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq48.png)

Note

In physics, the characteristic equation is sometimes referred to as the **secular equation** since such equations appeared during the analysis of the motion of the Solar system’s planets and their satellites over considerable periods of time (referred to as “secular” motions  ) [[2](#480021_1_En_5_Chapter.xhtml_CR2)].

**Annihilating polynomial** for the matrix *A* is such polynomial *p*(*x*) whose value of this matrix is equal to the zero matrix: *p*(*A*) = *O*.

Theorem 5.5 (Cayley^([^(35)](#fn35))–Hamilton^([^(36)](#fn36)) Theorem  )

*For any square matrix A, the characteristic polynomial is its annihilating polynomial.*

Example 5.12

Let us illustrate the Cayley–Hamilton theorem with the help of the characteristic polynomial of the matrix ![ $$A=\begin {bmatrix} 1 &amp; -10\\-6 &amp; 5\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq49.png).

Indeed, ![ $$p(\lambda ) =\det |A-\lambda I| =\begin {vmatrix} 1-\lambda &amp; -10\\ -6 &amp; 5-\lambda \end {vmatrix} = \lambda ^2-6\lambda -55$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq50.png).

Check whether the equality *p*(*A*) = *O* is valid:![ $$\displaystyle \begin{aligned} p(A) = &amp; \begin{bmatrix} 1 &amp; -10\\ -6 &amp; 5 \end{bmatrix}^2 -6 \begin{bmatrix} 1 &amp; -10\\ -6 &amp; 5 \end{bmatrix} -55 \begin{bmatrix} 1 &amp; 0\\ 0 &amp; 1 \end{bmatrix} \\= &amp; \begin{bmatrix} 61 &amp; -60\\ -36 &amp; 85 \end{bmatrix} + \begin{bmatrix} -6 &amp; 60\\ 36 &amp; -30 \end{bmatrix} + \begin{bmatrix} -55 &amp; 0\\ 0 &amp; -55 \end{bmatrix}= \begin{bmatrix} 0 &amp; 0\\ 0 &amp; 0 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equl.png)

Then, *p*(*λ*) is the annihilating polynomial for the matrix *A*.![ $$\hfill \square $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq51.png)

Recall that the similar matrices *A* and *B* are bound by the relation *B* = *P* ^(−1) *AP* for some nonsingular matrix *P*. Selecting *P* composed of the columns equal to the eigenvectors *A* (written in random order), we obtain the diagonal matrix *B*. This is the point of the procedure of **diagonalization** of the initial matrix.

Note that the sufficient condition for the possibility of diagonalization is the presence of different eigenvalues of the initial matrix, and their number should coincide with its order.

Review Questions

1.  1.

    Define *n*-dimensional arithmetic vector.

2.  2.

    Enumerate the basic operations of vectors.

3.  3.

    What is *n*-dimensional arithmetic space?

4.  4.

    How is a linear combination of a system of vectors constructed?

5.  5.

    What system of vectors is referred to as linearly dependent?

6.  6.

    Define basis of a vector space.

7.  7.

    Formulate the criterion that an arbitrary system of vectors is the basis.

8.  8.

    Explain how a scalar product of vectors can be introduced into a vector space.

9.  9.

    Enumerate the basic properties of a scalar product.

10.  10.

    How is the norm of a vector found?

11.  11.

    What is the Gram–Schmidt orthogonalization procedure used for?

12.  12.

    What two matrices are called similar?

13.  13.

    Enumerate the properties of similarity of matrices.

14.  14.

    Define the concepts of “eigenvector” and “eigenvalue” of a matrix.

15.  15.

    How can one, knowing the elements of the matrix, set up its characteristic equation?

16.  16.

    Formulate the Cayley–Hamilton theorem.

17.  17.

    What is the sufficient condition of diagonalization of a matrix?

Problems

1.  5.1.Find out whether the vectors ***p***, ***q*** and ***r*** form a basis in a three-dimensional vector space. If they do, expand the vector ***x*** in this basis.![ $$\displaystyle \begin{aligned} \mbox{(1) } \boldsymbol{p}= \begin{bmatrix} 2\\ 1\\ 0 \end{bmatrix}, \boldsymbol{q}= \begin{bmatrix} 1\\ 0\\ 1 \end{bmatrix}, \boldsymbol{r}= \begin{bmatrix} 4\\ 2\\ 1 \end{bmatrix}, \boldsymbol{x}= \begin{bmatrix} 3\\ 1\\ 3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ50.png)(5.50)![ $$\displaystyle \begin{aligned} \mbox{(2) } \boldsymbol{p}= \begin{bmatrix} 5\\ 1\\ 0 \end{bmatrix}, \boldsymbol{q}= \begin{bmatrix} 2\\ -1\\ 3 \end{bmatrix}, \boldsymbol{r}= \begin{bmatrix} 1\\ 0\\ -1 \end{bmatrix}, \boldsymbol{x}= \begin{bmatrix} 13\\ 2\\ 7 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ51.png)(5.51)![ $$\displaystyle \begin{aligned} \mbox{(3) } \boldsymbol{p}= \begin{bmatrix} 4\\ 1\\ 1 \end{bmatrix}, \boldsymbol{q}= \begin{bmatrix} 2\\ 0\\ -3 \end{bmatrix}, \boldsymbol{r}= \begin{bmatrix} -1\\ 2\\ 1 \end{bmatrix}, \boldsymbol{x}= \begin{bmatrix} -9\\ 5\\ 5 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ52.png)(5.52)
2.  5.2.The vectors ***e*** [1], ***e*** [2], ***e*** [3] and ***e*** [4] are specified by their coordinates in some basis. Show that the vectors ***e*** [1], ***e*** [2], ***e*** [3] and ***e*** [4] themselves form a basis, and find the coordinates of the vector ***x*** in this basis:![ $$\displaystyle \begin{aligned} \boldsymbol{e}_1= \begin{bmatrix} 1\\ 2\\ -1\\ -2 \end{bmatrix}, \boldsymbol{e}_2= \begin{bmatrix} 2\\ 3\\ 0\\ -1 \end{bmatrix}, \boldsymbol{e}_3= \begin{bmatrix} 1\\ 2\\ 1\\ 4 \end{bmatrix}, \boldsymbol{e}_4= \begin{bmatrix} 1\\ 3\\ -1\\ 0\\ \end{bmatrix}, \boldsymbol{x}= \begin{bmatrix} 7\\ 14\\ -1\\ 2\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ53.png)(5.53)
3.  5.3.

    Check that the vectors ***a*** = (1, 2, 3), ***b*** = (−3, −2, 3) and ***c*** = (0, −2, −2) are linearly independent and thus form a basis. Is it orthogonal? Is it orthonormal? If the answers are negative, then use the Gram–Schmidt orthogonalization process to construct an orthonormal basis.

4.  5.4.

    Check that the vectors ***a*** = (3, −1, 1, 2), ***b*** = (−3, 1, 0, −2), ***c*** = (0, −2, 2, −2) and ***d*** = (1, 4, 2, −7) form a basis in ![ $$\mathbb {R}^4$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq52.png). Is it orthogonal? Is it orthonormal? If the answers are negative, then use the Gram–Schmidt orthogonalization process to construct an orthonormal basis.

5.  5.5.

    Prove that the set of vectors {(*i*, 2 − *i*, 5), (1, 2 + *i*, −*i*), (1, *i*, −1)} is a basis in the vector space ![ $$\mathbb {C}^3$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq53.png). What are the coordinates of the vectors (1, 0, 0), (1, 1, 0) and (1, 1, 1) in this basis?

6.  5.6.

    Assume that the vectors ***v*** [1] = [*a* [1], *a* [2]]^(*T*) and ***v*** [2] = [*b* [1], *b* [2]]^(*T*) are linearly independent. What can you say about the linear dependence or independence of the vectors ***w*** [1] = [*a* [1], *b* [1]]^(*T*) and ***w*** [2] = [*a* [2], *b* [2]]^(*T*)?

7.  5.7.

    Prove that the set ![ $$\mathcal {M} = \{M_{pq}\}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq54.png) of all matrices with *p* rows and *q* columns with real elements forms a vector space relative to the operations of matrix addition and matrix multiplication by a number.

8.  5.8.

    Prove the **Cauchy** ^([^(37)](#fn37)) **–Bunyakovsky** ^([^(38)](#fn38)) **inequality** (also referred to as the **Cauchy–Schwarz** ^([^(39)](#fn39)) **inequality** ):

    For arbitrary vectors ![ $$\boldsymbol {x},\boldsymbol {y}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq55.png), the following relation is valid:![ $$\displaystyle \begin{aligned} (\boldsymbol{x}\cdot\boldsymbol{y})^2\leqslant (\boldsymbol{x}\cdot\boldsymbol{x})(\boldsymbol{y}\cdot\boldsymbol{y}),{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ54.png)(5.54)

    and the equality is valid if and only if the vectors ***x*** and ***y*** differ in the scalar factor, i.e. are proportional.

9.  5.9.

    Prove the **Pythagorean** ^([^(40)](#fn40)) **theorem** :

    *If the vectors* ![ $$\boldsymbol {x},\boldsymbol {y}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq56.png) *are orthogonal, then the equality*![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}^2 = \|\boldsymbol{x}\|{}^2+\|\boldsymbol{y}\|{}^2{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ55.png)(5.55)

    *is valid.*

10.  5.10.Check the validity of the identity![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}^2+\|\boldsymbol{x}-\boldsymbol{y}\|{}^2 \equiv 2(\|\boldsymbol{x}\|{}^2+\|\boldsymbol{y}\|{}^2){} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ56.png)(5.56)

    for arbitrary elements of the *n*-dimensional vector space ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq57.png). What is the geometric sense of this identity in the spaces ![ $$\mathbb {R}^2$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq58.png) and ![ $$\mathbb {R}^3$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq59.png)?

11.  5.11.

    It is known that the equalities ∥***x***∥ = 6, ∥***x*** + ***y***∥ = 10 and ∥***x*** −***y***∥ = 12 are valid. What is the variable ∥***x***∥?

12.  5.12.Find the maximum number of linearly independent vectors

    1.  (1)

        on the plane;

    2.  (2)

        in the three-dimensional space;

    3.  (3)

        in ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq60.png).

13.  5.13.Check that the system of vectors![ $$\displaystyle \begin{aligned}{}[1,1,1,\dots,1]^T, [0,1,1,\dots,1]^T, [0,0,1,\dots,1]^T, \dots, [0,0,0,\dots,1]^T \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equm.png)

    forms a basis in ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq61.png).

14.  5.14.Is the system of vectors![ $$\displaystyle \begin{aligned} \begin{array}{rcl} &amp;\displaystyle &amp;\displaystyle [1,1,1,\dots,1]^T,\quad [1,2,3,\dots,n]^T,\quad [1,2^2,3^2,\dots,n^2]^T,\quad \dots,\\ &amp;\displaystyle &amp;\displaystyle \quad [1,2^{n-1},3^{n-1},\dots,n^{n-1}]^T \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ57.png)

    a basis in ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq62.png)?

15.  5.15.

    Show that the matrices ![ $$\begin {bmatrix}0 &amp; 0\\a &amp; 0\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq63.png) and ![ $$\begin {bmatrix}0 &amp; a\\0 &amp; 0\end {bmatrix},$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq64.png) where ![ $$a\in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq65.png), are similar.

16.  5.16.Find whether the matrices *A* [1] and *A* [2] are similar:

    1.  (1)

        ![ $$A_1=\begin {bmatrix}1 &amp; -1\\0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq66.png) and ![ $$A_2=\begin {bmatrix}0 &amp; 0\\1 &amp; 1\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq67.png);

    2.  (2)

        ![ $$A_1=\begin {bmatrix}1 &amp; 0 &amp; 0\\0 &amp; 1 &amp; 0\\0 &amp; 0 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq68.png) and ![ $$A_2=\begin {bmatrix}1 &amp; 0 &amp; 1\\1 &amp; 0 &amp; 0\\0 &amp; 1 &amp; 0\end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq69.png).

17.  5.17.

    Is it true that the traces of similar matrices coincide?

18.  5.18.Find the eigenvalues and eigenvectors of the matrix *A*.![ $$\displaystyle \begin{aligned} (1)\;\; A= \begin{bmatrix} 4 &amp; -5 &amp; 2\\ 5 &amp; -7 &amp; 3\\ 6 &amp; -9 &amp; 4\\ \end{bmatrix}; \;\; \mbox{(2) } A= \begin{bmatrix} 3 &amp; 1 &amp; 0\\ -4 &amp; -1 &amp; 0\\ 4 &amp; -8 &amp; -2\\ \end{bmatrix}; \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ58.png)(5.57)![ $$\displaystyle \begin{aligned} (3)\;\; A= \begin{bmatrix} 2 &amp; -1 &amp; 2\\ 5 &amp; -3 &amp; 3\\ -1 &amp; 0 &amp; -2\\ \end{bmatrix};\;\; (4)\;\; A= \begin{bmatrix} 0 &amp; 1 &amp; 0\\ -4 &amp; 4 &amp; 0\\ -2 &amp; 1 &amp; 2\\ \end{bmatrix}; \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ59.png)(5.58)![ $$\displaystyle \begin{aligned} \mbox{(5) } A= \begin{bmatrix} 1 &amp; -3 &amp; 3\\ -2 &amp; -6 &amp; 13\\ -1 &amp; -4 &amp; 8\\ \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ60.png)(5.59)
19.  5.19.Diagonalize the matrix, i.e. bring the matrix to diagonal form:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 4 &amp; 15 &amp; -3\\ 8 &amp; -3 &amp; 3\\ 0 &amp; -15 &amp; 7 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equn.png)
20.  5.20.Bring the following matrices to diagonal form:

    1.  (1)![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 4 &amp; 1 &amp; 4\\ 6 &amp; 3 &amp; 6\\ -11 &amp; -5 &amp; -11 \end{bmatrix}; \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equo.png)
    2.  (2)![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} -23 &amp; -16 &amp; -28\\ 58 &amp; 39 &amp; 64\\ -11 &amp; -7 &amp; -10 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equp.png)

21.  5.21.Bring the matrix that depends on the real parameter *a* to diagonal form:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} a &amp; -1 &amp; -1\\ -1 &amp; a &amp; 1\\ 1 &amp; 1 &amp; a \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equq.png)
22.  ∗5.22.Write the characteristic equation for the matrix Ω of size *n* × *n*:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equr_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equr_HTML.png)
23.  ∗5.23.

    Using the Cayley–Hamilton theorem, compute the *n*-th power of the matrix Ω, found in the previous problem.

24.  ∗5.24.Find the value of the limit:![ $$\displaystyle \begin{aligned} \lim_{n\to\infty} \begin{bmatrix} 1 &amp; \varphi/n \\ -\varphi/n &amp; 1 \end{bmatrix}^n. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ61.png)(5.60)
25.  5.25.Bring the complex matrix to diagonal form:![ $$\displaystyle \begin{aligned} Z= \begin{bmatrix} 1-2i &amp; 2i &amp; 2\\ 0 &amp; i &amp; 0\\ i &amp; -2 &amp; 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equs.png)
26.  5.26.It is known that two out of three eigenvalues of the matrix![ $$\displaystyle \begin{aligned} Y= \begin{bmatrix} 910 &amp; 1013+57i &amp; -1013+57i\\ 57-899i &amp; 68-1070i &amp; 57+1013i\\ -57-899i &amp; 57-1013i &amp; 68+1070i \end{bmatrix} \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equt.png)

    are equal to 11 + 57*i* and 11 − 57*i*. Without solving the characteristic equation, find the third eigenvalue.

27.  5.27.

    Prove that the eigenvalues of Hermitian operator are real.

28.  ∗5.28.

    Prove that all eigenvalues of the unitary matrix lie in a complex plane, on a unit circle with the centre at the origin of coordinates.

29.  5.29.

    Compute the eigenvalues and eigenvectors of the Pauli matrices *σ* [1], *σ* [2] and *σ* [3] (see page 185).

Answers and Solutions

1.  5.3

    *Solution.*

    Write the matrix *A*, composed of the coordinates of the vectors ***a***, ***b*** and ***c***:![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} 1 &amp; -3 &amp; 0\\ 2 &amp; -2 &amp; -2\\ 3 &amp; 3 &amp; -2 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equu.png)

    Since ![ $$\det A = 16\neq 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq70.png), then the vectors are linearly independent and form a basis. The basis is neither orthogonal, because, for example, (***a*** ⋅***b***) = 2 ≠ 0, nor orthonormal, because ![ $$\|\boldsymbol {a}\|=\sqrt {14}\neq 1$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq71.png).

    In order to construct an orthonormal basis, apply the Gram–Schmidt algorithm:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{t}_1&amp;\displaystyle =&amp;\displaystyle \boldsymbol{a}= \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix},\; \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|}=\dfrac{1}{\sqrt{14}}(1,2,3);\\ \boldsymbol{t}_2&amp;\displaystyle =&amp;\displaystyle \boldsymbol{b}-(\boldsymbol{b}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} -3\\ -2\\ 3 \end{bmatrix}-\dfrac{1}{\sqrt{14}}(1\cdot (-3)+2\cdot (-2)+3\cdot 3)\dfrac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix}= \dfrac{2}{7} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix},\\ \boldsymbol{q}_2&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|}= \dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix};\\ \boldsymbol{t}_3&amp;\displaystyle =&amp;\displaystyle \boldsymbol{c}-(\boldsymbol{c}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{c}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 0\\ -2\\ -2 \end{bmatrix}-\dfrac{1}{\sqrt{14}}(0\cdot 1 - 2\cdot 2 - 2\cdot 3)\dfrac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix}\\ &amp;\displaystyle &amp;\displaystyle -\dfrac{1}{\sqrt{266}}(0\cdot (-11)-2\cdot (-8)-2\cdot 9)\dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix}= \dfrac{4}{19} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix};\\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_3}{\| \boldsymbol{t}_3\|}=\dfrac{1}{\sqrt{19}} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ62.png)As a result, we obtain the orthonormal basis:![ $$\displaystyle \begin{aligned} \boldsymbol{q}_1=\frac{1}{\sqrt{14}} \begin{bmatrix} 1\\ 2\\ 3 \end{bmatrix},\quad \boldsymbol{q}_2=\dfrac{1}{\sqrt{266}} \begin{bmatrix} -11\\ -8\\ 9 \end{bmatrix},\quad \boldsymbol{q}_3=\dfrac{1}{\sqrt{19}} \begin{bmatrix} 3\\ -3\\ 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equv.png)

1.  5.4

    *Solution.*

    Write the matrix *A*, composed of the coordinates of the specified vectors:![ $$\displaystyle \begin{aligned} A= \begin{bmatrix} 3 &amp; -3 &amp; 0 &amp; 1 \\ -1 &amp; 1 &amp; -2 &amp; 4 \\ 1 &amp; 0 &amp; 2 &amp; 2 \\ 2 &amp; -2 &amp; -2 &amp; -7 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equw.png)

    Its determinant is equal to ![ $$\det A = -72 \neq 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq72.png).

    It is clear that rk *A* = 4; then, according to the basic minor theorem, the vectors ***a*** = (3, −1, 1, 2), ***b*** = (−3, 1, 0, −2), ***c*** = (0, −2, 2, −2) and ***d*** = (1, 4, 2, −7) form a basis in the arithmetical space ![ $$\mathbb {R}^4$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq73.png).

    This basis is neither orthogonal nor orthonormal, because, for example, (***a*** ⋅***b***) = −14 ≠ 0 and (***a*** ⋅***a***) = 15 ≠ 1.

    In order to construct an orthonormal basis (***q*** [1], ***q*** [2], ***q*** [3], ***q*** [4]), apply the Gram–Schmidt algorithm:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{t}_1&amp;\displaystyle =&amp;\displaystyle \boldsymbol{a}=(3,-1,1,2),\quad \boldsymbol{q}_1=\dfrac{\boldsymbol{t}_1}{\|\boldsymbol{t}_1\|}=\dfrac{1}{\sqrt{15}}(3,-1,1,2); \\ \boldsymbol{t}_2&amp;\displaystyle =&amp;\displaystyle \boldsymbol{b}-(\boldsymbol{b}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix} -\dfrac{1}{\sqrt{15}}((-3)\cdot 3+1\cdot (-1)+0\cdot 1-2\cdot 2) \dfrac{1}{\sqrt{15}} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix}= \dfrac{1}{15} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix},\\ \boldsymbol{q}_2&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_2}{\|\boldsymbol{t}_2\|}= \dfrac{1}{\sqrt{210}} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}; \\ \boldsymbol{t}_3&amp;\displaystyle =&amp;\displaystyle \boldsymbol{c}-(\boldsymbol{c}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{c}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2= \begin{bmatrix} 0\\ -2\\ 2\\ -2 \end{bmatrix}-0\cdot \boldsymbol{q}_1-\dfrac{1}{7} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}= \dfrac{1}{7} \begin{bmatrix} 3\\ -15\\ 0\\ -12 \end{bmatrix}, \\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_3}{\|\boldsymbol{t}_3\|}= \dfrac{1}{\sqrt{42}} \begin{bmatrix} 1\\ -5\\ 0\\ 4 \end{bmatrix}; \\ \boldsymbol{t}_4&amp;\displaystyle =&amp;\displaystyle \boldsymbol{d}-(\boldsymbol{d}\cdot \boldsymbol{q}_1)\boldsymbol{q}_1-(\boldsymbol{d}\cdot \boldsymbol{q}_2)\boldsymbol{q}_2-(\boldsymbol{d}\cdot \boldsymbol{q}_3)\boldsymbol{q}_3\\ &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 4\\ 2\\ -7 \end{bmatrix} -\dfrac{3}{124} \begin{bmatrix} 1\\ -5\\ 0\\ -4 \end{bmatrix} -\dfrac{43}{210} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix} +\dfrac{13}{15} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix}= \begin{bmatrix} 4\\ 4\\ 0\\ -4 \end{bmatrix},\\ \boldsymbol{q}_4&amp;\displaystyle =&amp;\displaystyle \dfrac{\boldsymbol{t}_4}{\|\boldsymbol{t}_4\|}= \dfrac{1}{\sqrt{3}} \begin{bmatrix} 1\\ 1\\ 0\\ -1 \end{bmatrix}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ63.png)As a result, enumerate the vectors of the orthonormal basis:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{q}_1&amp;\displaystyle =&amp;\displaystyle \dfrac{1}{\sqrt{15}} \begin{bmatrix} 3\\ -1\\ 1\\ 2 \end{bmatrix},\quad \boldsymbol{q}_2= \dfrac{1}{\sqrt{210}} \begin{bmatrix} -3\\ 1\\ 14\\ -2 \end{bmatrix}, \\ \boldsymbol{q}_3&amp;\displaystyle =&amp;\displaystyle \dfrac{1}{\sqrt{42}} \begin{bmatrix} 1\\ -5\\ 0\\ -4 \end{bmatrix},\quad \boldsymbol{q}_4= \dfrac{1}{4\sqrt{3}} \begin{bmatrix} 4\\ 4\\ 0\\ -4 \end{bmatrix}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ64.png)

1.  5.5

    *Solution.*

    Construct a matrix *A* of the coordinates of the specified vectors:![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} i &amp; 1 &amp; 1 \\ 2-i &amp; 2+i &amp; i \\ 5 &amp; -i &amp;-1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equx.png)

    Its determinant is ![ $$\det A = -8-6i \neq 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq74.png), and therefore, the set of vectors forms a basis in the space ![ $$\mathbb {C}^3$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq75.png).

    Find the coordinates of the vectors ***a*** = (1, 0, 0), ***b*** = (1, 1, 0) and ***c*** = (1, 1, 1) in this basis.

    The vector ***a*** in the basis (***e*** [1], ***e*** [2], ***e*** [3]) has the coordinates (*a* [1], *a* [2], *a* [3]) that satisfy the system of equations, which in matrix notation has the form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} i &amp; 1 &amp; 1\\ 2-i &amp; 2+i &amp; i\\ 5 &amp; -i &amp; -1 \end{bmatrix}\, \begin{bmatrix} a_1\\ a_2\\ a_3 \end{bmatrix} = \begin{bmatrix} 1\\ 0\\ 0 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equy.png)In order to solve the obtained system, let us use Cramer’s rule, according to which, for *i* ∈{1, 2, 3}, the equalities ![ $$a_i=\dfrac {\Delta _i}\Delta $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq76.png) are valid.![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \Delta&amp;\displaystyle =&amp;\displaystyle -8-6i,\\ \Delta _1&amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 0 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 0 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -3-i, \\ \Delta _2&amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 0 &amp;\displaystyle i\\ 5 &amp;\displaystyle 0 &amp;\displaystyle -1 \end{vmatrix} = 2+4i, \\ \Delta _3&amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 0\\ 5 &amp;\displaystyle -i &amp;\displaystyle 0 \end{vmatrix} = -11-7i. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ65.png)Hence, we obtain the following coordinates:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{a}&amp;\displaystyle =&amp;\displaystyle (a_1,a_2,a_3), \mbox{where }a_1 = \dfrac{-3-i}{-8-6i} = \dfrac{1}{10}(3-i), a_2 = -\dfrac{1}{10}(4+2i) \text{ and} \\ a_3 &amp;\displaystyle =&amp;\displaystyle \dfrac{1}{10}(13-i). \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ66.png)Write the system of equations for the coordinates of the second vector ***b***:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \begin{bmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle i\\ 5 &amp;\displaystyle -i &amp;\displaystyle -1 \end{bmatrix} \begin{bmatrix} b_1\\ b_2\\ b_3\end{bmatrix}&amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 1\\ 0 \end{bmatrix} .\\ \Delta _1 &amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 1 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 0 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -2-2i, \\ \Delta _2 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 1 &amp;\displaystyle i\\ 5 &amp;\displaystyle 0 &amp;\displaystyle -1 \end{vmatrix} = -3+3i, \\ \Delta _3 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 1\\ 5 &amp;\displaystyle -i &amp;\displaystyle 0 \end{vmatrix} = -7-7i. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ67.png)

    The values of the coordinates are ![ $$b_1 = \dfrac {1}{25}(7+i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq77.png), ![ $$b_2 = \dfrac {1}{50}(3-21i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq78.png) and ![ $$b_3 = \dfrac {1}{50}(49+7i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq79.png).

    Finally, the coordinates of the vector ***c*** satisfy the following system of equations in matrix form:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \begin{bmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle i\\ 5 &amp;\displaystyle -i &amp;\displaystyle -1 \end{bmatrix} \begin{bmatrix} a_1\\ a_2\\ a_3\end{bmatrix} &amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1\\ 1\\ 1 \end{bmatrix}. \\ \Delta _1 &amp;\displaystyle = &amp;\displaystyle \begin{vmatrix} 1 &amp;\displaystyle 1 &amp;\displaystyle 1\\ 1 &amp;\displaystyle 2+i &amp;\displaystyle i\\ 1 &amp;\displaystyle -i &amp;\displaystyle -1 \end{vmatrix} = -4-2i, \\ \Delta _2 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i&amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 1 &amp;\displaystyle i\\ 5 &amp;\displaystyle 1 &amp;\displaystyle -1 \end{vmatrix} = 2i, \\ \Delta _3 &amp;\displaystyle =&amp;\displaystyle \begin{vmatrix} i &amp;\displaystyle 1 &amp;\displaystyle 1\\ 2-i &amp;\displaystyle 2+i &amp;\displaystyle 1\\ 5 &amp;\displaystyle -i &amp;\displaystyle 1 \end{vmatrix} = -10-4i. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ68.png)

    The coordinates of the vector ***c*** are equal to ![ $$c_1 = \dfrac {1}{25}(11-2i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq80.png), ![ $$c_2 = -\dfrac {1}{25}( 3+4i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq81.png) and ![ $$c_3 = \dfrac {1}{25}(26-7i)$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq82.png).

1.  5.6

    *Solution.*

    The criterion, i.e. the necessary and sufficient condition of the linear independence of the system of vectors ***v*** [1] and ***v*** [2] is the determinant being not equal to zero, which determinant is composed of their coordinates:![ $$\displaystyle \begin{aligned} \begin{vmatrix} a_1 &amp; b_1 \\ a_2 &amp; b_2 \end{vmatrix}\neq 0\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equz.png)As is known, transposition of a matrix does not change its determinant. Therefore, there exists the inequality![ $$\displaystyle \begin{aligned} \begin{vmatrix} a_1 &amp; a_2 \\ b_1 &amp; b_2 \end{vmatrix}\neq 0, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaa.png)

    and the vectors ***w*** [1] = [*a* [1], *b* [1]]^(*T*) and ***w*** [2] = [*a* [2], *b* [2]]^(*T*) are independent.

1.  5.7

    *Proof.*

    Each matrix from the set ![ $$\mathcal {M}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq83.png) can be presented as a numerical sequence of length *p* × *q*. Indeed, for this, it is enough to write the matrix elements row by row into a vector, or, in other words, into a one-dimensional array of size *p* × *q*. Since the vectors of the same size form an arithmetical space, then the set ![ $$\mathcal {M} = \{M_{pq}\}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq84.png) also forms a vector space relative to the operations of matrix addition and matrix multiplication by a number.

1.  5.8

    *Proof.*

    Let us introduce for consideration the vector ***z*** = ***x*** − *λ* ***y***, where *λ* is some real number.

    Based on the fourth property of scalar product, ![ $$(\boldsymbol {z},\boldsymbol {z})\geqslant 0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq85.png), or![ $$\displaystyle \begin{aligned} ((\boldsymbol{x}-\lambda \boldsymbol{y})\cdot (\boldsymbol{x}-\lambda \boldsymbol{y})) = (\boldsymbol{x}\cdot \boldsymbol{x})-2\lambda (\boldsymbol{x}\cdot \boldsymbol{y})+\lambda ^2(\boldsymbol{y}\cdot \boldsymbol{y})\geqslant 0.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ69.png)(5.61)This inequality should be valid for any ![ $$\lambda \in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq86.png). Note that the left side of the inequality ([5.61](#480021_1_En_5_Chapter.xhtml_Equ69)) is a quadratic trinomial. The necessary and sufficient condition of its non-negativity is non-positivity of the discriminant:![ $$\displaystyle \begin{aligned} (\boldsymbol{x}\cdot \boldsymbol{y})^2 - (\boldsymbol{x}\cdot \boldsymbol{x})(\boldsymbol{y}\cdot \boldsymbol{y})\leqslant 0\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equab.png)

    The obtained inequality, as it is easy to see, after transferring the summand (***x*** ⋅***x***)(***y*** ⋅***y***) to the right side, coincides with the Cauchy–Bunyakovsky inequality.

    The equals sign will occur if and only if ***z*** ≡ 0, i.e. ***x*** and ***y*** are proportional and differ in the scalar factor.

1.  5.9

    *Proof.*

    From the definition of vector length and the properties of scalar product, follow the equalities![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}^2 = ((\boldsymbol{x}+\boldsymbol{y})\cdot (\boldsymbol{x}+\boldsymbol{y})) = (\boldsymbol{x}\cdot \boldsymbol{x})+(\boldsymbol{x}\cdot \boldsymbol{y})+(\boldsymbol{y}\cdot \boldsymbol{x})+(\boldsymbol{y}\cdot \boldsymbol{y})= \|\boldsymbol{x}\|{}^2+\|\boldsymbol{y}\|{}^2\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equac.png)

    Thus, the Pythagorean theorem is proved for all orthogonal vectors ![ $$\boldsymbol {x},\boldsymbol {y}\in \mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq87.png).

1.  5.10

    *Solution.*

    Transforming the squares of norms in the left side of the identity, we obtain![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}+\boldsymbol{y}\|{}^2 &amp;=((\boldsymbol{x}+\boldsymbol{y})\cdot (\boldsymbol{x}+\boldsymbol{y}))=\|\boldsymbol{x}\|{}^2+2(\boldsymbol{x}\cdot \boldsymbol{y})+\|\boldsymbol{y}\|{}^2, \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ70.png)(5.62)![ $$\displaystyle \begin{aligned} \|\boldsymbol{x}-\boldsymbol{y}\|{}^2 &amp;=((\boldsymbol{x}-\boldsymbol{y})\cdot (\boldsymbol{x}-\boldsymbol{y}))=\|\boldsymbol{x}\|{}^2-2(\boldsymbol{x}\cdot \boldsymbol{y})+\|\boldsymbol{y}\|{}^2\. \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ71.png)(5.63)

    From these relations, follow the equality ([5.56](#480021_1_En_5_Chapter.xhtml_Equ56)). The geometric sense of this equality consists in that the sum of the squares of the parallelogram’s diagonals is equal to the sum of the squares of the sides.

1.  5.11

    *Solution.*

    Express the variable ∥***y***∥, using the identity ([5.56](#480021_1_En_5_Chapter.xhtml_Equ56)) from the previous problem:

    ![ $$\displaystyle \begin{aligned} \|\boldsymbol{y}\|=\sqrt{(\|\boldsymbol{x}+\boldsymbol{y}\|{}^2+\|\boldsymbol{x}-\boldsymbol{y}\|{}^2)/2-\|\boldsymbol{x}\|{}^2}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equad.png)

    Having substituted the numeric data, we obtain ![ $$\|\boldsymbol {y}\| = \sqrt {(100+144)/2-36}=\sqrt {86}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq88.png).

1.  5.12*Answer.*

    1.  (1)

        The maximum number of linearly independent vectors equals to 2;

    2.  (2)

        3;

    3.  (3)

        *n*.

1.  5.13

    *Solution.*

    The matrix of the system of vectors under consideration has a lower triangular form: ![../images/480021_1_En_5_Chapter/480021_1_En_5_IEq89_HTML.gif](images/480021_1_En_5_Chapter/480021_1_En_5_IEq89_HTML.gif)

    Its determinant is equal to the product of the elements located on the main diagonal. Therefore, the vectors are linearly independent and form a basis in the vector space ![ $$\mathbb {R}^n$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq90.png).

1.  5.14

    *Answer:* It is. This is easily seen from the Vandermonde determinant being not equal to zero in this case (see ([2.​74](#480021_1_En_2_Chapter.xhtml_Equ76)) on page 67).

1.  5.15

    *Solution.*

    It is easy to verify that the equality is valid:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 0 &amp; a\\ 0 &amp; 0 \end{bmatrix} = P^{-1} \begin{bmatrix} 0 &amp; 0\\ a &amp; 0 \end{bmatrix} P, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equae.png)

    where ![ $$ P= \begin {bmatrix} 0 &amp; 1\\ 1 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq91.png). Therefore, by definition of similarity relation ([5.27](#480021_1_En_5_Chapter.xhtml_Equ27)), the matrices mentioned in the statement of the problem are similar.

1.  5.16*Answer:*

    1.  (1)

        Yes, ![ $$ A_2= \begin {bmatrix} 0 &amp; 1\\ -1 &amp; 0 \end {bmatrix}^{-1} A_1 \begin {bmatrix} 0 &amp; 1\\ -1 &amp; 0 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq92.png);

    2.  (2)

        No, since the equality of the determinants of these matrices is not fulfilled.

1.  5.17

    *Solution.*

    Yes, as follows from Problem [1.​44](#480021_1_En_1_Chapter.xhtml), for any matrices *A* and the invertible matrix *P*, the equality![ $$\displaystyle \begin{aligned} \mathrm{tr}\,(P^{-1}AP)=\mathrm{tr}\,(AP^{-1}P)=\mathrm{tr}\,A \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaf.png)

    is fulfilled.

1.  5.18*Solution.*

    1.  (1)

        As is known, the eigenvector of the matrix *A* is such vector ***u***, in which multiplication of *A* by ***u*** results in the vector *λ* ***u***, where ![ $$\lambda \in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq93.png) is the eigenvalue.

        Write an equation of the form *A* ***u*** = *λ* ***u***:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 4 &amp; -5 &amp; 2\\ 5 &amp; -7 &amp; 3\\ 6 &amp; -9 &amp; 4 \end{bmatrix} \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix}=\lambda \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equag.png)or in the coordinates of the vector ***u***:![ $$\displaystyle \begin{aligned} \begin{cases} 4u_1-5u_2+2u_3 = \lambda u_1,\\ 5u_1-7u_2+3u_3 = \lambda u_2,\\ 6u_1-9u_2+4u_3 = \lambda u_3, \end{cases} \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equah.png)![ $$\displaystyle \begin{aligned} \begin{cases} (4- \lambda )u_1-5u_2+2u_3 = 0,\\ 5u_1-(7+ \lambda )u_2+3u_3 = 0,\\ 6u_1-9u_2+(4- \lambda )u_3 = 0\. \end{cases}\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equai.png)Note that the eigenvector cannot be zero by definition:![ $$\displaystyle \begin{aligned} \begin{bmatrix} u_1\\ u_2\\ u_3\\ \end{bmatrix} \neq \begin{bmatrix} 0\\ 0\\ 0\\ \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaj.png)Therefore, the equations are linearly dependent and the determinant of the system matrix is equal to zero:![ $$\displaystyle \begin{aligned} \begin{vmatrix} (4-\lambda ) &amp; 5u_2 &amp; 2u_3 \\ 5u_1 &amp; -(7+\lambda )u_2 &amp; 3u_3 \\ 6u_1 &amp; -9u_2 &amp; (4- \lambda )u_3 \end{vmatrix} = 0 .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equak.png)

        Having computed the determinant, we obtain the characteristic equation: *λ* ² − *λ* ³ = 0.

        The eigenvalues are *λ* [1,2] = 0 and *λ* [3] = 1, so zero is an eigenvalue of multiplicity two.

        Find the respective eigenvectors:

        Let *λ* = 0.![ $$\displaystyle \begin{aligned} \begin{cases} 4u_1-5u_2+2u_3 = 0,\\ 5u_1-7u_2+3u_3 = 0,\\ 6u_1-9u_2+4u_3 = 0\. \end{cases} \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equal.png)Having solved this system, we obtain![ $$\displaystyle \begin{aligned} u_1=0, u_2 = 2u_1, u_3 = 3u_1, \mbox{ or } \begin{bmatrix} u_1\\ u_2\\ u_3 \end{bmatrix} = \begin{bmatrix} u_1\\ 2u_1\\ 3u_1 \end{bmatrix} , u_1\in \mathbb{R}.\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equam.png)

        The eigenvector is ![ $$\begin {bmatrix} 1\\ 2\\ 3\\ \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq94.png).

        Let *λ* = 1.![ $$\displaystyle \begin{aligned}\begin{cases} 3u_1-5u_2+2u_3 = 0,\\ 5u_1-8u_2+3u_3 = 0,\\ 6u_1-9u_2+3u_3 = 0\. \end{cases}\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equan.png)

        Having solved this system, we obtain

        *u* [1] = *u* [2], 0*u* [2] = 0*u* [2], *u* [3] = *u* [2] or ![ $$\begin {bmatrix} u_1\\ u_2\\ u_3 \end {bmatrix} = \begin {bmatrix} u_2\\ u_2\\ u_2 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq95.png), ![ $$u_2\in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq96.png). The eigenvector is [ 1 1 1 ].

    2.  (2)By analogy with the solution from the previous item, write an equation of the form *A* ***u*** = *λ* ***u***. Then, we obtain the characteristic equation:![ $$\displaystyle \begin{aligned} -(\lambda + 2)(\lambda - 1)^2 = 0.\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equao.png)

        The eigenvalues are equal to *λ* [1] = −2 and *λ* [2,3] = 1.

        Let us find the eigenvectors.

        For *λ* = −2,![ $$\displaystyle \begin{aligned} \begin{array}{rcl} &amp;\displaystyle &amp;\displaystyle \begin{cases} 5u_1 + u_2 = 0,\\ -4u_1 + u_2 = 0,\\ 4u_1 -8u_2 = 0, \end{cases}\\ &amp;\displaystyle &amp;\displaystyle u_1 = 0, u_2 = 0, u_3 \in \mathbb{R}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ72.png)

        The eigenvector is ![ $$\begin {bmatrix} 0\\ 0\\ 1\\ \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq97.png).

        For *λ* [2,3] = 1,![ $$\displaystyle \begin{aligned} \begin{array}{rcl} &amp;\displaystyle &amp;\displaystyle \begin{cases} 2u_1 +u_2 = 0,\\ -4u_1-2u_2 = 0,\\ 4u_1-8u_2-3u_3 = 0, \end{cases} \\ &amp;\displaystyle &amp;\displaystyle u_2 = -2u_1, u_3 = \dfrac{20}{3}u_1,\\ &amp;\displaystyle &amp;\displaystyle \begin{bmatrix} u_1\\ u_2\\ u_3\\ \end{bmatrix} = \begin{bmatrix} u_1\\ -2u_1\\ \dfrac{20}{3}u_1 \end{bmatrix} , u_1\in \mathbb{R}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ73.png)

        The eigenvector is [ 3 −6 20 ].

    3.  (3)

        The characteristic equation: − *λ* ³ − 3*λ* ² − 3*λ* − 1 = 0.

        The eigenvalue is multiple of three: *λ* = −1.![ $$\displaystyle \begin{aligned} \begin{cases} 3u_1- u_2+2u_3 = 0,\\ 5u_1-2u_2+3u_3 = 0,\\ -u_1- u_3 = 0\. \end{cases} \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equap.png)

        Find non-trivial solutions: *u* [1] = −*u* [3] and *u* [2] = −*u* [3].

        The eigenvector is ![ $$\begin {bmatrix} -1\\ -1\\ 1 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq98.png).

    4.  (4)

        The characteristic equation has the form: − (*λ* − 2)³ = 0.

        The eigenvalue is *λ* = 2.

        Find the eigenvector for *λ* = 2:![ $$\displaystyle \begin{aligned} \begin{cases} -2u_1+ u_2 = 0,\\ -4u_1+2u_2 = 0,\\ -2u_1+ u_2 = 0, \end{cases}\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaq.png)

        then ***u*** = *c* [1][1∕2, 1, 0]^(*T*) + *c* [2][0, 0, 1]^(*T*).

        The eigenvectors: [1, 2, 0]^(*T*), [0, 0, 1]^(*T*).

    5.  (5)

        The characteristic equation: − *λ* ³ + 3*λ* ² − 3*λ* + 1 = 0.

        The eigenvalue *λ* = 1 is multiple of three.![ $$\displaystyle \begin{aligned} \begin{cases} -3u_2+ 3u_3 = 0,\\ -2u_1-7u_2+13u_3 = 0,\\ -u_1-4u_2+ 7u_3 = 0, \end{cases}\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equar.png)and therefore, *u* [2] = *u* [3] and *u* [1] = 3*u* [3].![ $$\displaystyle \begin{aligned} \begin{bmatrix} 3u_3\\ u_3\\ u_3 \end{bmatrix} , u_3\in \mathbb{R}.\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equas.png)

        The eigenvector is ![ $$\begin {bmatrix} 3\\ 1\\ 1 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq99.png).

1.  5.19

    *Solution.*

    Compose the characteristic equation:![ $$\displaystyle \begin{aligned} \det \begin{bmatrix} 4-\lambda &amp; 15 &amp; -3\\ 8 &amp; -3-\lambda &amp; 3\\ 0 &amp; -15 &amp; 7-\lambda \end{bmatrix}=0\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equat.png)Find the characteristic polynomial, expanding the determinant in the first column:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} p(\lambda )&amp;\displaystyle =&amp;\displaystyle (4-\lambda )((-3-\lambda )(7-\lambda )+45)-8(15(7-\lambda )-45),\\ p(\lambda )&amp;\displaystyle = &amp;\displaystyle \lambda ^3-8\lambda ^2-80\lambda +384\. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ74.png)

    Find the eigenvalues: *λ* [1] = 12, *λ* [2] = −8 and *λ* [3] = 4.

    Compose the eigenvectors.

    1.  (1)

        For *λ* [1], ![ $$ \begin {cases} -8x_1 +15x_2-3x_3=0,\\ 8x_1 -15x_2+3x_3=0,\\ -15x_2 - 5x_3 = 0 \end {cases} \Rightarrow \boldsymbol {a}_1 = c(3,1,-3). $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq100.png)

    2.  (2)For *λ* [2],![ $$\displaystyle \begin{aligned} \begin{cases} 12x_1+15x_2- 3x_3 = 0,\\ 8x_1+ 5x_2+ 3x_3 = 0,\\ -15x_2+15x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_2 = c(-1,1,1). \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equau.png)
    3.  (3)For *λ* [3],![ $$\displaystyle \begin{aligned} \begin{cases} 15x_2-3x_3=0,\\ 8x_1-7x_2+3x_3=0,\\ -15x_2+3x_3=0 \end{cases} \Rightarrow \boldsymbol{a}_3 = c(-1,1,5). \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equav.png)Write the transformation matrix and the matrix inverse of it:![ $$\displaystyle \begin{aligned} P = \begin{bmatrix} 3 &amp; -1 &amp; -1\\ 1 &amp; 1 &amp; 1\\ -3 &amp; 1 &amp; 5 \end{bmatrix},\quad P^{-1}= \dfrac{1}{4} \begin{bmatrix} 1 &amp; 1 &amp; 0\\ -2 &amp; 3 &amp; -1\\ 1 &amp; 0 &amp; 1 \end{bmatrix}.\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaw.png)As a result, the diagonalized matrix is equal to![ $$\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} 12 &amp; 0 &amp; 0\\ 0 &amp; -8 &amp; 0\\ 0 &amp; 0 &amp; 4 \end{bmatrix}, \text{ where } P= \begin{bmatrix} -3 &amp; -1 &amp; -1\\ -1 &amp; 1 &amp; 1\\ 3 &amp; 1 &amp; 5 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equax.png)

1.  5.20

    *Solution.*

    (1) The characteristic equation has the form:![ $$\displaystyle \begin{aligned} |A-\lambda{I}| = \begin{bmatrix} 4-\lambda &amp; 1 &amp; 4\\ 6 &amp; 3-\lambda &amp; 6\\ -11 &amp; -5 &amp; -11-\lambda \end{bmatrix} = 0\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equay.png)Compute the characteristic polynomial:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} p(\lambda ) &amp;\displaystyle =&amp;\displaystyle (4-\lambda )((3-\lambda )(-11-\lambda )+30)-(6(-11-\lambda )+30)\\ &amp;\displaystyle &amp;\displaystyle +4(-30-(3-\lambda )\cdot (-11)),\\ p(\lambda )&amp;\displaystyle =&amp;\displaystyle -\lambda ^3-4\lambda ^2-3\lambda . \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ75.png)

    The eigenvalues are *λ* [1] = −3, *λ* [2] = −1 and *λ* [3] = 0.

    Compose the eigenvectors.

    For *λ* [1],![ $$\displaystyle \begin{aligned} \begin{cases} 7x_1 + x_2 + 4x_3 = 0,\\ 6x_1 + 6x_2 + 6x_3 = 0,\\ -11x_1 - 5x_2 - 8x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_1=c(1,1,-2) .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equaz.png)For *λ* [2],![ $$\displaystyle \begin{aligned} \begin{cases} 5x_1 + x_2 + 4x_3 = 0,\\ 6x_1 + 4x_2 + 6x_3 = 0,\\ -11x_1 - 5x_2 - 10x_3 = 0 \end{cases} \Rightarrow \boldsymbol{a}_2=c(5,3,-7) .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equba.png)

    For *λ* [3], { 4*x* [1] + *x* [2] + 4*x* [3] = 0, 6*x* [1] + 3*x* [2] + 6*x* [3] = 0, −11*x* [1] − 5*x* [2] − 11*x* [3] = 0  ⇒***a*** [3] = *c*(−1, 0, 1).

    The transformation matrix is ![ $$P = \begin {bmatrix} 1 &amp; 5 &amp; -1\\ 1 &amp; 3 &amp; 0\\ -2 &amp; -7 &amp; 1 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq101.png),

    the matrix inverse of it has the form ![ $$P^{-1} = \begin {bmatrix} -3 &amp; -2 &amp; -3\\ 1 &amp; 1 &amp; 1\\ 1 &amp; 3 &amp; 2 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq102.png).

    The diagonalized matrix:![ $$\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} -3 &amp; 0 &amp; 0\\ 0 &amp; -1 &amp; 0\\ 0 &amp; 0 &amp; 0 \end{bmatrix}, \text{ where } P= \begin{bmatrix} 1 &amp; 5 &amp; -1\\ 1 &amp; 3 &amp; 0\\ -2 &amp; -7 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbb.png)(2) Write the characteristic equation:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} A-\lambda{I}&amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} -23-\lambda &amp;\displaystyle -16 &amp;\displaystyle -28\\ 58 &amp;\displaystyle 39-\lambda &amp;\displaystyle 64\\ -11 &amp;\displaystyle -7 &amp;\displaystyle -10-\lambda \end{bmatrix}=0, \\ p(\lambda )&amp;\displaystyle =&amp;\displaystyle (-23-\lambda )((39-\lambda )(-10-\lambda )+64\cdot 7)+16(58(-10-\lambda )\\ &amp;\displaystyle &amp;\displaystyle +11\cdot 64)-28(-7\cdot 58+11(39-\lambda )),\\ p(\lambda )&amp;\displaystyle =&amp;\displaystyle -\lambda ^3+6\lambda ^2-11\lambda +6\. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ76.png)

    The eigenvalues are *λ* [1] = 3, *λ* [2] = 2 and *λ* [3] = 1.

    Compose the eigenvectors.

    For *λ* [1],![ $$\displaystyle \begin{aligned} \begin{cases} -26x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 36x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 13x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_1=c(2,-5,1) .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbc.png)For *λ* [2],![ $$\displaystyle \begin{aligned} \begin{cases} -25x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 37x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 12x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_2=c(4,-8,1) .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbd.png)For *λ* [3],![ $$\displaystyle \begin{aligned} \begin{cases} -24x_1 - 16x_2 - 28x_3 = 0,\\ 58x_1 + 38x_2 + 64x_3 = 0,\\ -11x_1 - 7x_2 - 11x_3 = 0 \end{cases}\Rightarrow \boldsymbol{a}_3=c(5,-11,2) .\end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Eqube.png)

    The transformation matrix is ![ $$ P = \begin {bmatrix} 2 &amp; 4 &amp; 5\\ -5 &amp; -8 &amp; -11\\ 1 &amp; 1 &amp; 2 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq103.png),

    and the matrix inverse of it is ![ $$P^{-1}= \begin {bmatrix} -5 &amp; -3 &amp; -4\\ -1 &amp; -1 &amp; -3\\ 3 &amp; 2 &amp; 4 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq104.png).

    Write the diagonalized matrix:![ $$\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} 3 &amp; 0 &amp; 0\\ 0 &amp; 2 &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix}, \text{ where } P= \begin{bmatrix} 2 &amp; 4 &amp; 5\\ -5 &amp; -8 &amp; -11\\ 1 &amp; 1 &amp; 2 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbf.png)

1.  5.21

    *Answer:*

    The characteristic polynomial has the form *p*(*λ*) = *λ* ³ − 3*aλ* ² + 3*a* ² *λ* − *λ* + (*a* − *a* ³); its roots are equal to *λ* [1] = *a* − 1, *λ* [2] = *a* and *λ* [3] = *a* + 1.

    The diagonalized matrix is equal to![ $$\displaystyle \begin{aligned} B=P^{-1}AP= \begin{bmatrix} a+1 &amp; 0 &amp; 0\\ 0 &amp; a &amp; 0\\ 0 &amp; 0 &amp; a-1 \end{bmatrix}, \text{ where } P= \begin{bmatrix} -1 &amp; 1 &amp; 0\\ 1 &amp; -1 &amp; -1\\ 0 &amp; 1 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbg.png)

1.  5.22

    *Solution.*

    Write the left side of the characteristic equation ![ $$\det (\Omega -\lambda I)=0$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq105.png), expanding the determinant in the first column:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equbh_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equbh_HTML.png)

    As a result, the characteristic equation for the matrix Ω has the form (−1)^(*n*)(*λ* ^(*n*) − *ω*) = 0 or (*λ* ^(*n*) − *ω*) = 0.

1.  5.23

    *Solution.*

    According to the Cayley–Hamilton theorem, when the matrix is substituted into its characteristic equation, an identity is obtained. As is shown in Problem [**5.22**](#480021_1_En_5_Chapter.xhtml_Par211) , the characteristic equation for Ω has the form (*λ* ^(*n*) − *ω*) = 0\. Then, the equality is valid:![ $$\displaystyle \begin{aligned} \Omega ^n-\omega I = O,\text{ or }\Omega ^n=\omega I, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbi.png)

    where, as usual, *O* is the zero matrix of size *n* × *n* and *I* is the identity matrix of the same size.

1.  5.24

    *Solution.*

    Denote *A* =  [ 1 *φ*∕*n*−*φ*∕*n* 1 ].

    The eigenvalues of this matrix are equal to *λ* [1,2] = 1 ± *iφ*∕*n*; the eigenvectors corresponding to them are equal to [1, *i*]^(*T*) and [1, −*i*]^(*T*).

    Compute the power of *A* ^(*n*), having brought the matrix to diagonal form *A′* first:![ $$\displaystyle \begin{aligned} A'= \begin{bmatrix} 1 &amp; 1 \\ i &amp; -i \end{bmatrix}^{-1} \begin{bmatrix} 1 &amp; \varphi /n \\ -\varphi /n &amp; 1 \end{bmatrix} \begin{bmatrix} 1 &amp; 1 \\ i &amp; -i \end{bmatrix}= \begin{bmatrix} 1+i\varphi /n &amp; 0 \\ 0 &amp; 1-i\varphi /n \end{bmatrix}, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbj.png)and therefore, according to the theorem on the power of a special form matrix on page 56,![ $$\displaystyle \begin{aligned} \begin{array}{rcl} A^n&amp;\displaystyle =&amp;\displaystyle \begin{bmatrix} 1 &amp;\displaystyle 1 \\ i &amp;\displaystyle -i \end{bmatrix} (A')^n \begin{bmatrix} 1 &amp;\displaystyle 1 \\ i &amp;\displaystyle -i \end{bmatrix}\\ &amp;\displaystyle = &amp;\displaystyle \begin{bmatrix} 1 &amp;\displaystyle 1 \\ i &amp;\displaystyle -i \end{bmatrix}^{-1} \begin{bmatrix} (1+i\varphi /n)^n &amp;\displaystyle 0 \\ 0 &amp;\displaystyle (1-i\varphi /n)^n \end{bmatrix} \begin{bmatrix} 1 &amp;\displaystyle 1 \\ i &amp;\displaystyle -i \end{bmatrix}^{-1}. \end{array} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ77.png)After simple computations, we obtain![ $$\displaystyle \begin{aligned} A^n= \dfrac{1}{2} \begin{bmatrix} (1+i\varphi/n)^n + (1-i\varphi/n)^n &amp; i(-(1+i\varphi/n)^n + (1-i\varphi/n)^n) \\ i((1+i\varphi/n)^n - (1-i\varphi/n)^n) &amp; (1+i\varphi/n)^n + (1-i\varphi/n)^n \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbk.png)Using the relation known from mathematical analysis [[76](#480021_1_En_5_Chapter.xhtml_CR76)]![ $$\displaystyle \begin{aligned} \lim _{n \to \infty }(1+t/n)^n = e^t, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbl.png)which is valid for all ![ $$t\in \mathbb {C}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq106.png), perform the limit operation:![ $$\displaystyle \begin{aligned} \lim _{n\to \infty } A^n = \dfrac{1}{2} \begin{bmatrix} e^{i\varphi/n} + e^{-i\varphi/n} &amp; -i(e^{i\varphi/n}-e^{-i\varphi/n}) \\ -i(e^{-i\varphi/n}-e^{i\varphi/n}) &amp; e^{i\varphi/n} + e^{-i\varphi/n} \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbm.png)Representing the exponent of the imaginary number by Euler’s formula ![ $$\cos z+i\sin z=e^{iz}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq107.png), we arrive at the final answer:![../images/480021_1_En_5_Chapter/480021_1_En_5_Equbn_HTML.png](images/480021_1_En_5_Chapter/480021_1_En_5_Equbn_HTML.png)

1.  5.25*Answer:*![ $$\displaystyle \begin{aligned} Z'=P^{-1}ZP= \begin{bmatrix} -2i &amp; 0 &amp; 0\\ 0 &amp; i &amp; 0\\ 0 &amp; 0 &amp; 1 \end{bmatrix}, \text{ where } P= \begin{bmatrix} -2 &amp; -2i &amp; -i\\ 0 &amp; 1-i &amp; 0\\ 1 &amp; 2 &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbo.png)

1.  5.26

    *Solution.*

    As is known, the traces of identical matrices coincide (see Problem [**5.17**](#480021_1_En_5_Chapter.xhtml_Par202) ). Therefore, the sum of the eigenvalues of the matrix is equal to the trace of this matrix:![ $$\displaystyle \begin{aligned} \mathrm{tr\,} Y=\lambda _1+\lambda _2+\lambda _3=\sum _{i=1}^3 y_{ii} = 910+(68-1070i)+(68+1070i)=1046, \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbp.png)and the third eigenvalue is equal to![ $$\displaystyle \begin{aligned} \lambda _3=1046-(\lambda _1+\lambda _2)=1046-((11+57i)+(11-57i))=1024\. \end{aligned}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equbq.png)

1.  5.27

    *Proof.*

    Let *A* be an arbitrary Hermitian matrix of size *n* × *n* that has the eigenvector ***b***, which is satisfied by the eigenvalue *λ* [0]. This means that the equality is fulfilled![ $$\displaystyle \begin{aligned} A\boldsymbol{b} = \lambda _0\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ78.png)(5.64)Consider the expression ***b*** ^(*H*) *A* ***b***. It is equal to a real number, since according to the theorem on Hermitian conjugation of product on page 181,![ $$\displaystyle \begin{aligned} (\boldsymbol{b}^HA\boldsymbol{b})^H = \boldsymbol{b}^HA^H(\boldsymbol{b}^H)^H=\boldsymbol{b}^HA\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ79.png)(5.65)According to ([5.64](#480021_1_En_5_Chapter.xhtml_Equ78)), the equality is fulfilled![ $$\displaystyle \begin{aligned}\boldsymbol{b}^HA\boldsymbol{b} = \lambda _0\boldsymbol{b}^H\boldsymbol{b}=\lambda _0(|b_1|{}^2+|b_2|{}^2+\dots +|b_n|{}^2),{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ80.png)(5.66)

    where *b* [1], *b* [2], …, *b* [*n*] are the components of the vector ***b***.

    Comparing ([5.65](#480021_1_En_5_Chapter.xhtml_Equ79)) and ([5.66](#480021_1_En_5_Chapter.xhtml_Equ80)), we obtain that ![ $$\lambda _0\in \mathbb {R}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq108.png).

1.  5.28

    *Proof.*

    Let *U* be an arbitrary unitary matrix that has the eigenvector ***b***, which is satisfied by the eigenvalue *λ* [0]. This means that the equality is fulfilled![ $$\displaystyle \begin{aligned} U\boldsymbol{b} = \lambda _0\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ81.png)(5.67)Consider the expression (*U* ***b***)^(*H*)(*U* ***b***). By virtue of ([5.67](#480021_1_En_5_Chapter.xhtml_Equ81)), this expression can be presented in the form:![ $$\displaystyle \begin{aligned} (U\boldsymbol{b})^H(U\boldsymbol{b}) = (\lambda _0\boldsymbol{b})^H(\lambda _0\boldsymbol{b}) = (\lambda _0^*\boldsymbol{b}^H)(\lambda _0\boldsymbol{b}) = \lambda _0^*\lambda _0\boldsymbol{b}^H\boldsymbol{b} = |\lambda _0|{}^2\boldsymbol{b}^H\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ82.png)(5.68)

    Note that the transformations used property (3) of the Hermitian conjugate operation (see page 181).

    On the other hand, relying on the theorem on Hermitian conjugation of product on page 181 and on the property of unitarity of *U* ^(*H*) *U* = *I*, we obtain![ $$\displaystyle \begin{aligned} (U\boldsymbol{b})^H(U\boldsymbol{b}) = (\boldsymbol{b}^HU^H)(U\boldsymbol{b}) = \boldsymbol{b}^H(U^HU)\boldsymbol{b} = \boldsymbol{b}^H I \boldsymbol{b} = \boldsymbol{b}^H\boldsymbol{b}.{} \end{aligned} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_Equ83.png)(5.69)

    Comparing ([5.68](#480021_1_En_5_Chapter.xhtml_Equ82)) and ([5.69](#480021_1_En_5_Chapter.xhtml_Equ83)), we come to the conclusion: |*λ* [0]|² = 1.

    Therefore, the complex number *λ* [0] is located on a complex plane, at a distance of *ρ* = 1 from the origin of coordinates. The locus of all such points *λ* [0] is the unit circle with the centre at the origin of coordinates, which is what we set out to prove.

1.  5.29

    *Answer:*

    for *σ* [1], *λ* [1,2] = ±1, the eigenvectors are ![ $$\boldsymbol {b}_{1,2} = \dfrac {1}{\sqrt {2}} \begin {bmatrix} 1 \\ \pm 1 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq109.png);

    for *σ* [2], *λ* [1,2] = ±1, the eigenvectors are ![ $$\boldsymbol {b}_{1,2} = \dfrac {1}{\sqrt {2}} \begin {bmatrix} 1 \\ \pm i \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq110.png);

    for *σ* [3], *λ* [1,2] = ±1, the eigenvectors are ![ $$\boldsymbol {b}_1 = \begin {bmatrix} 1 \\ 0 \end {bmatrix} $$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq111.png) and ![ $$ \boldsymbol {b}_2 = \begin {bmatrix} 0 \\ 1 \end {bmatrix}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq112.png).

Footnotes[1](#480021_1_En_5_Chapter.xhtml_Fn1_source)[2](#480021_1_En_5_Chapter.xhtml_Fn2_source)[3](#480021_1_En_5_Chapter.xhtml_Fn3_source)[4](#480021_1_En_5_Chapter.xhtml_Fn4_source)[5](#480021_1_En_5_Chapter.xhtml_Fn5_source)[6](#480021_1_En_5_Chapter.xhtml_Fn6_source)[7](#480021_1_En_5_Chapter.xhtml_Fn7_source)[8](#480021_1_En_5_Chapter.xhtml_Fn8_source)[9](#480021_1_En_5_Chapter.xhtml_Fn9_source)[10](#480021_1_En_5_Chapter.xhtml_Fn10_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_6](https://doi.org/10.1007/978-3-030-61541-3_6)

# 6. Vectors in a Three-Dimensional Space

Sergei Kurgalin^([1](#480021_1_En_6_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_6_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

**Geometrical vector** is a directed segment ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq8.png) with the beginning at the point *A* and the end at the point *B*. Hereinafter, the word “geometrical” in this definition will be omitted for brevity.

**Zero vector** , or **null vector** , is a vector whose beginning and end coincide.

The length of the segment *AB* is called the modulus  or **magnitude** of the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq9.png) and is denoted by ![ $$|\overrightarrow {AB}|$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq10.png).

The vectors lying on parallel lines are referred to as **collinear** .

**Unit vector** is a vector whose modulus is equal to one.

The vector ***b*** is the product of the number *α* and the vector ***a***, if the following conditions are met:

1.  (1)

    |***b***| = abs(*α*)|***a***|;

2.  (2)

    directions of the vectors ***a*** and ***b*** coincide if *α* > 0, and these vectors are oppositely directed if *α* < 0.

The product of zero and ***a*** is equal to zero vector by definition.

The two vectors ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq11.png) and ![ $$\overrightarrow {CD}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq12.png) are considered to be **equal**  , and if they are collinear, they have the same moduli and are unidirectional.

A vector![ $$\displaystyle \begin{aligned} \boldsymbol{\varepsilon} = \dfrac{\overrightarrow{AB}}{|\overrightarrow{AB}|} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ1.png)(6.1)is called the **normalized vector** of the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq13.png). It is a unit vector whose direction coincides with that of the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq14.png).When determining the **sum** of vectors, the law of parallelogram should be used (see Fig. [6.1](#480021_1_En_6_Chapter.xhtml_Fig1)).![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig1_HTML.png](images/480021_1_En_6_Chapter/480021_1_En_6_Fig1_HTML.png)

Fig. 6.1

Determine the vector ***c*** as the sums of the vectors ***a*** and ***b*** (law of parallelogram)

Let the line *L* and the point *A* be specified in the space. Let us draw, through the point *A*, the plane *π*, which is orthogonal to the line *L*. The point of intersection of the plane *π* and the line *L* is called the **projection** of the point *A* on the line *L*.

Consider the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq15.png) and the line *L* in space. Let *A′* and *B′* be projections of the points *A* and *B* on the line *L*, respectively. Then, the vector ![ $$\overrightarrow {A'B'}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq16.png) is called a **projection**   of the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq17.png) on the line *L* and is denoted by ![ $$\mathrm {Pr}_L\,\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq18.png).

The **numeric projection** of the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq19.png) on the line *L* is equal to the modulus ![ $$|\overrightarrow {AB}|$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq20.png), multiplied by the cosine of the angle *α* between the vector ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq21.png) and the line *L*, i.e. ![ $$\mathrm {Pr}_L\,\overrightarrow {AB}=|\overrightarrow {AB}|\cos \alpha $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq22.png).

Numeric projections of vectors have the following properties:![ $$\displaystyle \begin{aligned} \mathrm{Pr}_L\,(\boldsymbol{a} + \boldsymbol{b})=\mathrm{Pr}_L\,\boldsymbol{a} + \mathrm{Pr}_L\,\boldsymbol{b}, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ2.png)(6.2)![../images/480021_1_En_6_Chapter/480021_1_En_6_Equ3_HTML.png](images/480021_1_En_6_Chapter/480021_1_En_6_Equ3_HTML.png)(6.3)

## 6.1 Cartesian Coordinate System

Cartesian^([^(41)](#fn41)) coordinate system is a system that consists of the reference point *O*, the mutually perpendicular axes *Ox*, *Oy*, *Oz*, that intersect at the point *O*, and a scale unit segment.

Let *A* be an arbitrary point in space. The vector ![ $$\overrightarrow {OA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq23.png) is called a **position vector**   of the point *A*. The numeric projection of the vector ![ $$\overrightarrow {OA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq24.png) on the axis *Ox* is denoted by *x* and is called an **abscissa**  , on the axis *Oy* by *y* and is called an **ordinate**  , and on the axis *Oz* by *z* and is called an **applicate**   of the point *A* [[19](#480021_1_En_6_Chapter.xhtml_CR19), [23](#480021_1_En_6_Chapter.xhtml_CR23)].

The respective coordinates of the equal vectors coincide.

The real numbers *x*, *y*, *z* are coordinates of the point *A* and the position vector ![ $$\overrightarrow {OA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq25.png), which can be written as *A*(*x*, *y*, *z*) and ![ $$\overrightarrow {OA}=(x,y,z)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq26.png).

**Normalized vectors (basis vectors)** of Cartesian coordinate system are the unit vectors ***i***, ***j***, ***k*** (see Fig. [6.2](#480021_1_En_6_Chapter.xhtml_Fig2)). In coordinate representation, they have the following form: ***i*** = (1, 0, 0), ***j*** = (0, 1, 0) and ***k*** = (0, 0, 1).![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig2_HTML.png](images/480021_1_En_6_Chapter/480021_1_En_6_Fig2_HTML.png)

Fig. 6.2

Cartesian coordinate system

An arbitrary vector ![ $$\overrightarrow {AB}=(x,y,z)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq27.png) can be represented in the form of a **basis expansion**   of Cartesian coordinate system:![ $$\displaystyle \begin{aligned} \overrightarrow{AB} = x\boldsymbol{i} + y\boldsymbol{j} + z\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ4.png)(6.4)The linear operations on vectors, i.e. addition of vectors and multiplication of a vector by a number, are said to be performed component-wise or coordinate-wise. This means that if ***a*** = (*a* [*x*], *a* [*y*], *a* [*z*]), ***b*** = (*b* [*x*], *b* [*y*], *b* [*z*]) and ![ $$c\in \mathbb {R}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq28.png), then![ $$\displaystyle \begin{aligned} \boldsymbol{a}+\boldsymbol{b}=(a_x+b_x,a_y+b_y,a_z+b_z),\quad c\boldsymbol{a}=(ca_x,ca_y,ca_z). \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ5.png)(6.5)With the help of the normalized vectors of the coordinate system, the obtained equalities can be written as![ $$\displaystyle \begin{aligned} \boldsymbol{a}+\boldsymbol{b}=(a_x+b_x)\boldsymbol{i}+(a_y+b_y)\boldsymbol{j}+(a_z+b_z)\boldsymbol{k},\quad c\boldsymbol{a}=ca_x\boldsymbol{i}+ca_y\boldsymbol{j}+ca_z\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ6.png)(6.6)

Let us illustrate the use of the introduced definitions by the following example.

Example 6.1For the vectors ***v*** [1] = (−2, −1, 7), ***v*** [2] = (0, 4, −6) and the scalar *t* = 3, we have![ $$\displaystyle \begin{aligned} \boldsymbol{v}_1+\boldsymbol{v}_2 &amp;{}=(-2+0,-1+4,7+(-6))=(-2,3,1)=-2\boldsymbol{i}+3\boldsymbol{j}+\boldsymbol{k},\\ t\boldsymbol{v}_1 &amp;{}= (3\cdot(-2),3\cdot(-1),3\cdot 7)=(-6,-3,21)=-6\boldsymbol{i}-3\boldsymbol{j}+21\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equb.png)□

## 6.2 Scalar Product of Vectors

Recall (see page 223) that the scalar product of the two vectors ***a*** = (*x* [*a*], *y* [*a*], *z* [*a*]) and ***b*** = (*x* [*b*], *y* [*b*], *z* [*b*]) is denoted by ***a*** ⋅***b*** and determined through their coordinates as follows:![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = x_a x_b + y_a y_b + z_a z_b.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ7.png)(6.7)It is easy to verify that for scalar products of basis vectors the series of equalities is valid:![ $$\displaystyle \begin{aligned} \boldsymbol{i} \cdot \boldsymbol{j} = \boldsymbol{i} \cdot \boldsymbol{k} = \boldsymbol{j} \cdot \boldsymbol{k} = 0\quad \text{and}\quad \boldsymbol{i} \cdot \boldsymbol{i} = \boldsymbol{j} \cdot \boldsymbol{j} = \boldsymbol{k} \cdot \boldsymbol{k} = 1\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ8.png)(6.8)Theorem 6.1

*The scalar product of the two vectors* ***a*** *and* ***b*** *is equal to the product of the moduli of these vectors by the cosine of the angle α between them.*

The concepts of projection of a vector on a line and scalar product of vectors are closely connected. Indeed, since the projection of the vector ***a*** on the line, containing the vector ***b***, is equal to ![ $$\mathrm {Pr}_{\boldsymbol {b}}\,\boldsymbol {a} = |\boldsymbol {a}|\cos \alpha $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq29.png) and, on the other hand, ![ $$\mathrm {Pr}_{\boldsymbol {a}}\,\boldsymbol {b}=|\boldsymbol {b}| \cos \alpha $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq30.png), then we can write![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = |\boldsymbol{a}| |\boldsymbol{b}| \cos \alpha = |\boldsymbol{a}|\,\mathrm{Pr}_{\boldsymbol{a}}\,\boldsymbol{b} = |\boldsymbol{b}|\,\mathrm{Pr}_{\boldsymbol{b}}\,\boldsymbol{a}.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ9.png)(6.9)

If ***a*** ⋅***b*** = 0, but ***a***≠***0*** and ***b***≠***0***, then such vectors are referred to as **orthogonal** , since the angle between them is equal to *π*∕2\. Recall (see page 224) that the notation of the form ***a*** ⊥***b*** is used to denote orthogonality of vectors.

Example 6.2

Compute the scalar product of the vectors ***a*** = (3, 2, 1) and ***b*** = (0, 2, 1).

Solution![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = 3\cdot 0 + 2\cdot 2 + 1 \cdot 1 = 5\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ10.png)(6.10)□The length |***a***| of the vector ***a*** = (*x* [*a*], *y* [*a*], *z* [*a*]) is computed by the formula:![ $$\displaystyle \begin{aligned} |\boldsymbol{a}| = \sqrt {x_a^2+y_a^2 + z_a^2}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ11.png)(6.11)Example 6.3

Find the length of the vector ***a*** = (5, −3, −1).

Solution

The length |***a***| is equal to ![ $$\sqrt {5^2+(-3)^2+(-1)^2}=\sqrt {25+9+1}=\sqrt {35}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq31.png). □

The **distance** between the points *A*(*x* [*a*], *y* [*a*], *z* [*a*]) and *B*(*x* [*b*], *y* [*b*], *z* [*b*]) is computed by the formula:![ $$\displaystyle \begin{aligned} AB=\sqrt{(x_a-x_b)^2+(y_a-y_b)^2+(z_a-z_b)^2}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ12.png)(6.12)Example 6.4

Find the distance between the points *A*(5, 3, 2) and *B*(0, 3, 2).

Solution![ $$\displaystyle \begin{aligned} AB=\sqrt{(5-0)^2+(3-3)^2+(2-2)^2}=5\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ13.png)(6.13)□

Find the angle between two arbitrary vectors of a three-dimensional vector space.

Let the vectors ***a*** = (*x* [*a*], *y* [*a*], *z* [*a*]) and ***b*** = (*x* [*b*], *y* [*b*], *z* [*b*]) be given. Represent the scalar product ***a*** ⋅***b*** in two ways, namely by the formulae ([6.7](#480021_1_En_6_Chapter.xhtml_Equ7)) and ([6.9](#480021_1_En_6_Chapter.xhtml_Equ9)):![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = x_a x_b + y_a y_b + z_a z_b, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ14.png)(6.14)![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = |\boldsymbol{a}| |\boldsymbol{b}| \cos \alpha. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ15.png)(6.15)Hence, we can conclude that the cosine of the angle *α* is equal to![ $$\displaystyle \begin{aligned} \cos \alpha=\dfrac{x_a x_b+y_a y_b+z_a z_b}{\sqrt{x_a^2+y_a^2+z_a^2} \sqrt{x_b^2+y_b^2+z_b^2}}.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ16.png)(6.16)It is clear that![ $$\displaystyle \begin{aligned} \alpha=\arccos\Big(\dfrac{x_a x_b+y_a y_b+z_a z_b}{\sqrt{x_a^2+y_a^2+z_a^2}\sqrt{x_b^2+y_b^2+z_b^2}}\Big).{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ17.png)(6.17)Example 6.5

Find the angle between the vectors ***a*** = (1, 2, 3) and ***b*** = (0, 2, 1).

SolutionUsing the formula ([6.17](#480021_1_En_6_Chapter.xhtml_Equ17)), we obtain![ $$\displaystyle \begin{aligned} \alpha =\arccos\Big(\dfrac{1\cdot 0 + 2\cdot 2 + 3\cdot 1}{\sqrt {1+4+9}\cdot \sqrt {0+4+1}}\Big) = \arccos\dfrac {7}{\sqrt{70}}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ18.png)(6.18)□Example 6.6

Let two vectors be given: ***a*** = (5, 4, 1) and ***b*** = (2, −2, −2). Are these vectors collinear or mutually orthogonal?

SolutionIf the vectors are collinear, then there exists such a real number *λ* that the condition ***a*** = *λ* ***b*** is satisfied. Hence, it follows:![ $$\displaystyle \begin{aligned} \dfrac{x_a}{x_b}=\dfrac{y_a}{y_b}=\dfrac{z_a}{z_b}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ19.png)(6.19)But since there exist two inequalities ![ $$\dfrac {5}{2} \ne \dfrac {4}{-2} \ne \dfrac {1}{-2}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq32.png), then the vectors ***a*** and ***b*** are non-collinear.In order to check the mutual orthogonality of the vectors, find the scalar product of ***a*** ⋅***b***:![ $$\displaystyle \begin{aligned} \boldsymbol{a} \cdot \boldsymbol{b} = 5\cdot 2 - 4\cdot 2 - 1\cdot 2 = 0\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ20.png)(6.20)Then, the vectors ***a*** and ***b*** are mutually orthogonal. □

## 6.3 Vector Product of Vectors

A **vector product** , or **cross product** , of two vectors specified in Cartesian coordinate system as ***a*** = (*x* [*a*], *y* [*a*], *z* [*a*]) and ***b*** = (*x* [*b*], *y* [*b*], *z* [*b*]) is a vector denoted by ***a*** ×***b***, or [***a***, ***b***], and determined according to the rule:![ $$\displaystyle \begin{aligned} \boldsymbol{a}\times \boldsymbol{b}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ x_a &amp; y_a &amp; z_a\\ x_b &amp; y_b &amp; z_b \end{vmatrix}= (y_a\cdot z_b - z_a\cdot y_b)\boldsymbol{i}+ (z_a\cdot x_b - x_a\cdot z_b)\boldsymbol{j}+ (x_a\cdot y_b - x_b\cdot y_a)\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ21.png)(6.21)

### 6.3.1 Properties of the Vector Product

For the arbitrary vectors of the three-dimensional vector space ![ $$\mathbb {R}^3$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq33.png), the following properties are valid  .

Property 1![ $$\displaystyle \begin{aligned} |\boldsymbol{a} \times \boldsymbol{b}|=|\boldsymbol{a}| |\boldsymbol{b}| \sin\alpha, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ22.png)(6.22)where *α* is the angle between ***a*** and ***b***.ProofProve that the equality is valid:![ $$\displaystyle \begin{aligned} |\boldsymbol{a} \times \boldsymbol{b}|{}^2= |\boldsymbol{a}|{}^2|\boldsymbol{b}|{}^2 \sin^2 \alpha.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ23.png)(6.23)Express |***a*** ×***b***|² in terms of the coordinates of the initial vectors:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} |\boldsymbol{a} \times \boldsymbol{b}|{}^2&amp;\displaystyle =&amp;\displaystyle (y_a z_b - z_a y_b)^2+(z_a x_b - x_a z_b)^2+(x_a y_b - x_b y_a)^2= y_a^2 z_b^2\\ &amp;\displaystyle &amp;\displaystyle +z_a^2 y_b^2 + z_a^2 x_b^2 + x_a^2 z_b^2 + x_a^2 y_b^2 + x_b^2 y_a^2 - 2y_a z_b z_a y_b \\ &amp;\displaystyle &amp;\displaystyle - 2z_a x_b x_a z_b - 2x_a y_b x_b y_a. \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ24.png)On the other hand, the right side of the equality ([6.23](#480021_1_En_6_Chapter.xhtml_Equ23)) can be represented in the form:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} |\boldsymbol{a}|{}^2 |\boldsymbol{b}|{}^2 \sin^2 \alpha &amp;\displaystyle =&amp;\displaystyle |\boldsymbol{a}|{}^2 |\boldsymbol{b}|{}^2 (1-\cos^2 \alpha) = (x_a^2+y_a^2+z_a^2)(x_b^2+y_b^2+z_b^2)\\ &amp;\displaystyle &amp;\displaystyle -(x_ax_b + y_ay_b+z_az_b)^2 = x_a^2x_b^2 + x_a^2y_b^2 + x_a^2z_b^2 + y_a^2x_b^2 + y_a^2y_b^2\\ &amp;\displaystyle &amp;\displaystyle + y_a^2z_b^2 + z_a^2x_b^2\\ &amp;\displaystyle &amp;\displaystyle + z_a^2y_b^2 + z_a^2z_b^2-x_a^2x_b^2-y_a^2y_b^2-z_a^2z_b^2-2x_ax_by_ay_b\\ &amp;\displaystyle &amp;\displaystyle -2x_ax_b z_az_b-2y_ay_bz_az_b \\ &amp;\displaystyle =&amp;\displaystyle y_a^2z_b^2 + z_a^2y_b^2 + z_a^2x_b^2 + x_a^2z_b^2 + x_a^2y_b^2 + x_b^2y_a^2 - 2y_az_bz_ay_b \\ &amp;\displaystyle &amp;\displaystyle - 2z_ax_bx_az_b - 2x_ay_bx_by_a. \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ25.png)(6.24)

From the relation ![ $$|\boldsymbol {a} \times \boldsymbol {b}|{ }^2=|\boldsymbol {a}|{ }^2 |\boldsymbol {b}|{ }^2 \sin ^2 \alpha $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq34.png), we finally arrive at the conclusion that ![ $${|\boldsymbol {a}\times \boldsymbol {b}|} = |\boldsymbol {a}| |\boldsymbol {b}| \sin \alpha $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq35.png).

Hence, it follows: if ***a*** and ***b*** are collinear, then ***a*** ×***b*** = 0 (since ![ $$\sin 0 = 0$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq36.png) and ![ $$\sin \pi = 0$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq37.png)).

Property 2

If the vectors ***a*** and ***b*** are non-collinear, then the vector ***c*** = ***a*** ×***b*** is orthogonal to each of the vectors ***a*** and ***b***.

ProofExpand the scalar product of the vectors with regard to their coordinates:![ $$\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{a}=y_az_bx_a-z_ay_bx_a-x_az_by_a+z_ax_by_a+x_ay_bz_a-y_ax_bz_a=0.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ26.png)(6.25)Similar to formula ([6.25](#480021_1_En_6_Chapter.xhtml_Equ26)), we obtain that (***a*** ×***b***) ⋅***b*** = 0.

Therefore, the vector ***c*** is orthogonal to both the vector ***a*** and the vector ***b***.

Property 3![ $$\displaystyle \begin{aligned} \boldsymbol{a} \times \boldsymbol{b} = - \boldsymbol{b} \times \boldsymbol{a}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ27.png)(6.26)Property 4![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{a} \times (\boldsymbol{b} + \boldsymbol{c}) = \boldsymbol{a} \times \boldsymbol{b}+ \boldsymbol{a} \times \boldsymbol{c}, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ28.png)(6.27)![ $$\displaystyle \begin{aligned} &amp;(\boldsymbol{a} + \boldsymbol{b}) \times \boldsymbol{c} = \boldsymbol{a} \times \boldsymbol{c} + \boldsymbol{b} \times \boldsymbol{c}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ29.png)(6.28)Example 6.7

The vectors ***a*** = (3, −1, −2) and ***b*** = (1, 2, −1) are given. Find the coordinates of the vector (2***a*** −***b***) × (2***a*** + ***b***).

SolutionDetermine the coordinates of the new vectors: 2***a*** −***b*** = (5, −4, −3) and 2***a*** + ***b*** = (7, 0, −5). Then, the sought-for vector will be equal to![ $$\displaystyle \begin{aligned} \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ 5 &amp; -4 &amp; -3\\ 7 &amp; 0 &amp; -5 \end{vmatrix}= 20\boldsymbol{i} + 4\boldsymbol{j} + 28\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ30.png)(6.29)

We obtain the answer: (20, 4, 28). □

Example 6.8The points *A*(1, 2, 0), *B*(3, 0, −3) and *C*(5, 2, 6) are given. Compute the area *S* [Δ*ABC*] of the triangle *ABC* (see Fig. [6.3](#480021_1_En_6_Chapter.xhtml_Fig3)).![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig3_HTML.png](images/480021_1_En_6_Chapter/480021_1_En_6_Fig3_HTML.png)

Fig. 6.3

To the computation of the area of the triangle *ABC* (Example [6.8](#480021_1_En_6_Chapter.xhtml_FPar13))

The square of the triangle *ABC* is a half of the square of parallelogram, formed by the vectors ![ $$\overrightarrow {AB}=(2,-2,-3)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq38.png) and ![ $$\overrightarrow {AC}=(4,0,6)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq39.png). Therefore,![ $$\displaystyle \begin{aligned} S_{\Delta ABC}= \dfrac{1}{2}S_{ABDC}=\dfrac{1}{2}|\overrightarrow{AB}\times\overrightarrow{AC}|. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ31.png)(6.30)Then,![ $$\displaystyle \begin{aligned} \overrightarrow{AB}\times\overrightarrow{AC}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ 2 &amp; -2 &amp; -3\\ 4 &amp; 0 &amp; 6 \end{vmatrix} = -12\boldsymbol{i}-24\boldsymbol{j}+8\boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ32.png)(6.31)Hence,![ $$\displaystyle \begin{aligned} S_{\Delta ABC}=\dfrac{1}{2}\sqrt{12^2+24^2+8^2}=14\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ33.png)(6.32)

## 6.4 Scalar Triple Product

The **scalar triple product** , or **mixed product** , of the vectors ***a***, ***b*** and ***c*** is the number (***a***, ***b***, ***c***), resulting from computation of the expression (***a*** ×***b***) ⋅***c***. First, the vectors ***a*** and ***b*** are multiplied vectorially, and then, the resulting vector is multiplied by ***c*** scalarly.

It is easy to verify the formula that expresses the scalar triple product in terms of their coordinates:![ $$\displaystyle \begin{aligned} (\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}) &amp;\equiv&amp; ((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}) = (y_az_b-z_ay_b)x_c+(z_ax_b-x_az_b)y_c+(x_ay_b-y_ax_b)z_c \!\! \\ &amp; =&amp; \begin{vmatrix} x_a &amp; y_a &amp; z_a \\ x_b &amp; y_b &amp; z_b \\ x_c &amp; y_c &amp; z_c \end{vmatrix}.{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ34.png)(6.33)

For designation of the triple scalar product (***a*** ×***b***) ⋅***c***, the notation (***abc***) is also used.

### 6.4.1 Properties of Scalar Triple Product

Property 1![ $$\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c} = \boldsymbol{a} \cdot (\boldsymbol{b} \times \boldsymbol{c}) = (\boldsymbol{c} \times \boldsymbol{a})\cdot \boldsymbol{b}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ35.png)(6.34)Property 2![ $$\displaystyle \begin{aligned} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c})=V_n, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ36.png)(6.35)where *V* [*n*] is the volume of the parallelepiped formed by the vectors ***a***, ***b*** and ***c*** (see Fig. [6.4](#480021_1_En_6_Chapter.xhtml_Fig4)).![../images/480021_1_En_6_Chapter/480021_1_En_6_Fig4_HTML.png](images/480021_1_En_6_Chapter/480021_1_En_6_Fig4_HTML.png)

Fig. 6.4

To the computation of the volume of the parallelepiped

ProofBy the definition of numeric projection of the vector ***c*** on the line, specified by the vector ***a*** ×***b***, the equality is valid:![ $$\displaystyle \begin{aligned} (\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}= |\boldsymbol{a} \times \boldsymbol{b}|\,\mathrm{Pr}_{\boldsymbol{a} \times \boldsymbol{b}}\,\boldsymbol{c}, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ37.png)(6.36)where |***a*** ×***b***| = *S* the area of the parallelogram lying in the base of the parallelepiped.

The vector ***a*** ×***b*** is orthogonal to the base of the parallelepiped, and, therefore, Pr[***a***×***b***] ***c*** coincides with the height of the parallelepiped *h*.

Thus,![ $$\displaystyle \begin{aligned} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}) = S \cdot h, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ38.png)(6.37)as we set out to prove.NoteSince the tetrahedron *ABCA′* forms one-sixth part of the volume of the parallelepiped , its volume is equal to![ $$\displaystyle \begin{aligned} V_{ABCA'}=\dfrac{1}{6} V_n=\dfrac{1}{6} \mathrm{abs}((\boldsymbol{a} \times \boldsymbol{b})\cdot \boldsymbol{c}). \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ39.png)(6.38)

Three vectors are called **coplanar** if all of them are parallel to the same plane.

Property 3

The vectors ***a***, ***b*** and ***c*** are coplanar if and only if (***a***, ***b***, ***c***) = 0.

Example 6.9

Let the vertices of the tetrahedron be given *A*(2, −1, 1), *B*(5, 5, 4), *C*(3, 2, −1) and *D*(4, 1, 3). Compute its volume.

SolutionLet us make the vectors ![ $$\overrightarrow {AB}=(3,6,3)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq40.png), ![ $$\overrightarrow {AC}=(1,3,-2)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq41.png) and ![ $$\overrightarrow {AD}=(2,2,2)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq42.png). Then, the volume of the tetrahedron *ABCD* is equal to![ $$\displaystyle \begin{aligned} V_{ABCD}= &amp; \dfrac{1}{6}\mathrm{abs}(\overrightarrow{AB}\times \overrightarrow{AC})\cdot\overrightarrow{AD})= \dfrac{1}{6}\mathrm{abs} \det \begin{bmatrix} 3 &amp; 6 &amp; 3\\ 1 &amp; 3 &amp; -2\\ 2 &amp; 2 &amp; 2 \end{bmatrix} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ40.png)(6.39)![ $$\displaystyle \begin{aligned}= &amp; \dfrac{1}{6} \cdot 3 \cdot 2 \cdot \mathrm{abs}\det \begin{bmatrix} 1 &amp; 2 &amp; 1\\ 1 &amp; 3 &amp; -2\\ 1 &amp; 1 &amp; 1 \end{bmatrix}= \mathrm{abs}(-3) = 3\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ41.png)(6.40)□Example 6.10

Find whether the following vectors are coplanar ***a*** = (2, −1, 2), ***b*** = (1, 2, −3) and ***c*** = (3, −4, 7).

SolutionFind the scalar triple product of the given vectors:![ $$\displaystyle \begin{aligned} (\boldsymbol{a},\boldsymbol{b},\boldsymbol{c}) = \begin{vmatrix} 2 &amp; -1 &amp; 2\\ 1 &amp; 2 &amp; -3\\ 3 &amp; -4 &amp; 7 \end{vmatrix} = 2\cdot(14-12)+1\cdot(7+9)+2\cdot(-4-6) = 0\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ42.png)(6.41)

Therefore, the vectors ***a***, ***b*** and ***c*** are coplanar.

## 6.5 Vector Triple Product

Having three vectors, for example, ***a***, ***b*** and ***c***, apply the vector product operation first to ***b*** and ***c***, and then vectorially multiply ***a*** and ***b*** ×***c***. As a result, we obtain the **vector triple product** ***a*** × (***b*** ×***c***).

Theorem 6.2*For arbitrary vectors of a three-dimensional vector space* ***a***, ***b*** *and* ***c*** *, the identity is valid:*![ $$\displaystyle \begin{aligned} \boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) \equiv \boldsymbol{b}(\boldsymbol{a}\cdot\boldsymbol{c}) - \boldsymbol{c}(\boldsymbol{a}\cdot\boldsymbol{b}).{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ43.png)(6.42)

For proof see Problem [**6.12**](#480021_1_En_6_Chapter.xhtml_Par142) .

Note

The relation ([6.42](#480021_1_En_6_Chapter.xhtml_Equ43)) is also referred to as **Lagrange’s identity** .

**Consequence**. *For the operation of vector triple product, the* ***Jacobi identity*** *is valid:*![ $$\displaystyle \begin{aligned} \boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) + \boldsymbol{c}\times(\boldsymbol{a}\times\boldsymbol{b}) + \boldsymbol{b}\times(\boldsymbol{c}\times\boldsymbol{a}) \equiv \mathbf{0}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ44.png)(6.43)ProofFor each of the three summands of the sum, use the expansion ([6.42](#480021_1_En_6_Chapter.xhtml_Equ43)):![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{a}\times(\boldsymbol{b}\times\boldsymbol{c}) = \boldsymbol{b}(\boldsymbol{a}\cdot\boldsymbol{c}) - \boldsymbol{c}(\boldsymbol{a}\cdot\boldsymbol{b}),{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ45.png)(6.44)![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{b}\times(\boldsymbol{c}\times\boldsymbol{a}) = \boldsymbol{c}(\boldsymbol{b}\cdot\boldsymbol{a}) - \boldsymbol{a}(\boldsymbol{b}\cdot\boldsymbol{c}),{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ46.png)(6.45)![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{c}\times(\boldsymbol{a}\times\boldsymbol{b}) = \boldsymbol{a}(\boldsymbol{c}\cdot\boldsymbol{b}) - \boldsymbol{b}(\boldsymbol{c}\cdot\boldsymbol{a}).{} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ47.png)(6.46)

Computation of the sum of the three vector products ([6.44](#480021_1_En_6_Chapter.xhtml_Equ45))–([6.46](#480021_1_En_6_Chapter.xhtml_Equ47)) after collecting similar summands results in zero. The consequence is proved.

Review Questions

1.  1.

    Define geometric vector.

2.  2.

    What are zero vector and unit vector?

3.  3.

    What vectors are called collinear?

4.  4.

    What is the condition of equality of vectors?

5.  5.

    Formulate the rule of parallelogram for addition of vectors.

6.  6.

    How is the projection of the vector ***b*** onto the vector ***a*** determined?

7.  7.

    What is the Cartesian coordinate system?

8.  8.

    Enumerate the normalizing vectors of the Cartesian coordinate system. How can one use them to expand an arbitrary vector in the Cartesian basis?

9.  9.

    Define scalar product of vectors.

10.  10.

    What vectors are called orthogonal?

11.  11.

    How do we find the distance between the two points specified by their Cartesian coordinates?

12.  12.

    Define vector product of vectors.

13.  13.

    Enumerate the properties of a vector product.

14.  14.

    Define scalar triple product of vectors.

15.  15.

    Enumerate the properties of a scalar triple product.

16.  16.

    What three vectors are called coplanar?

17.  17.

    What is vector triple product?

18.  18.

    Write Lagrange’s identity for the vector triple product.

19.  19.

    Write the Jacobi identity.

Problems

1.  6.1.Compute the scalar and vector products of the vectors ***c*** [1] = 2***a*** −***b*** and ***c*** [2] = −***a*** + 3***b***, if:

    1.  (a)

        ***a*** = (−2, 1, 1), ***b*** = (3, −2, 4);

    2.  (b)

        ***a*** = (2, 1, −2), ***b*** = (−1, 0, −2).

2.  6.2.There are given vertices of the triangle *ABC*. Compute its area and the cosine of the inner angle at the vertex *B*:

    1.  (a)

        *A*(2, 1, 0), *B*(3, 0, 3), *C*(2, −3, 7);

    2.  (b)

        *A*(4, −3, 2), *B*(−1, 4, 3), *C*(6, 3, −2).

3.  6.3.Find whether vectors ***a***, ***b***, ***c*** are coplanar:

    1.  (a)

        ***a*** = (1, 1, 1), ***b*** = (2, 3, 0), ***c*** = (3, −1, −1);

    2.  (b)

        ***a*** = (−1, 0, −2), ***b*** = (0, 0, −1), ***c*** = (−1, 0, 3).

4.  6.4.

    Prove that the points *A*(1, −1, 1), *B*(1, 3, 1), *C*(4, 3, 1) and *D*(4, −1, 1) are vertices of a rectangle. Compute the length of its diagonals.

5.  6.5.

    Compute the coordinates of the vector ***c*** that is orthogonal to the vectors ***a*** = 2***j*** −***k*** and ***b*** = −***i*** + 2***j*** − 3***k*** and forms an obtuse angle with the axis *Oy*, if ![ $$|\boldsymbol {c}|=\sqrt {7}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq43.png).

6.  6.6.

    Find the angle between the vectors ***a*** + ***b*** and ***a*** −***b***, if ***a*** = 3***i*** −***j*** + 2***k*** and ***b*** = ***i*** + ***j*** −***k***.

7.  6.7.

    The vectors ***a*** and ***b*** form the angle *π*∕3\. Find the length of the vector ***a*** − 2***b***, if |***a***| = 2, |***b***| = 1.

8.  6.8.

    For what value of the real parameter *d* are the vectors ***a*** = (12, 2, *d*) and ***b*** = (−3, 17*d*, −1) orthogonal?

9.  6.9.

    For what value of the real parameter ϰ will the vectors of the three-dimensional Euclidean vector space ***t*** [1] = ***a*** − 10***b*** and ***t*** [2] = ***a*** + ϰ***b*** be orthogonal, if |***a***| = 5, |***b***| = 3, and the angle *φ* between the vectors ***a*** and ***b*** is equal to ![ $$\dfrac {\pi }{6}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq44.png)?

10.  6.10.

    For what value of the real parameter ϰ will the vectors of the three-dimensional Euclidean vector space ***t*** [1] = 2***a*** + ϰ***b*** and ***t*** [2] = ***b*** − 2***a*** be orthogonal, if |***a***| = 1, |***b***| = 3∕2, and the angle *φ* between the vectors ***a*** and ***b*** is equal to ![ $$\dfrac {2\pi }{3}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq45.png)?

11.  6.11.

    The vectors ***a*** and ***b*** have, in Cartesian basis, the coordinates ***a*** = (*a* [1], *a* [2], 0) and ***b*** = (*b* [1], *b* [2], 0). Find the sine of the angle between these vectors.

12.  6.12.

    Prove the theorem on vector triple product ([6.42](#480021_1_En_6_Chapter.xhtml_Equ43)).

13.  6.13.Prove the identities valid for the arbitrary vectors ***a***, ***b***, ***c*** and ***d***:

    1.  (1)

        (***a*** ×***b***) ⋅ (***c*** ×***d***) ≡ (***a*** ⋅***c***)(***b*** ⋅***d***) − (***a*** ⋅***d***)(***b*** ⋅***c***);

    2.  (2)

        (***a*** ×***b***) × (***c*** ×***d***) ≡***c***(***abd***) −***d***(***abc***);

    3.  (3)

        ***a*** × (***b*** × (***c*** ×***d***)) ≡ (***b*** ⋅***d***)(***a*** ×***c***) − (***b*** ⋅***c***)(***a*** ×***d***);

    4.  (4)

        (((***a*** ×***b***) × (***b*** ×***c***))((***b*** ×***c***) × (***c*** ×***a***))((***c*** ×***a***) × (***a*** ×***b***))) ≡ (***abc***)⁴.

14.  6.14.

    Prove the identity valid for the arbitrary vectors ***a***, ***b***, ***c***, ***d***, ***e***, ***f***:

    ![ $$\displaystyle \begin{aligned} (\boldsymbol{a}\times \boldsymbol{b})\cdot ((\boldsymbol{c}\times \boldsymbol{d})\times (\boldsymbol{e}\times \boldsymbol{f})) \equiv (\boldsymbol{a}\boldsymbol{b}\boldsymbol{d})(\boldsymbol{c}\boldsymbol{e}\boldsymbol{f}) - (\boldsymbol{a}\boldsymbol{b}\boldsymbol{c})(\boldsymbol{d}\boldsymbol{e}\boldsymbol{f}). \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equc.png)
15.  ∗6.15.Simplify the vector expression that depends on the natural parameter *n*:![ $$\displaystyle \begin{aligned} \boldsymbol{f}_n = \underbrace{(\boldsymbol{a}\times\dots\times(\boldsymbol{a}\times(\boldsymbol{a}\times\boldsymbol{b}))\dots)}_{n\ \text{products}}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equd.png)
16.  6.16.Prove that for ![ $$\boldsymbol {p}_1, \boldsymbol {p}_2, \boldsymbol {p}_3, \boldsymbol {p}_4, \boldsymbol {p}_5\in \mathbb {R}^3$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq46.png) the equality is fulfilled:![ $$\displaystyle \begin{aligned} (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_3)(\boldsymbol{p}_1\boldsymbol{p}_4\boldsymbol{p}_5)= \begin{vmatrix} (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_4) &amp; (\boldsymbol{p}_1\boldsymbol{p}_2\boldsymbol{p}_5)\\ (\boldsymbol{p}_1\boldsymbol{p}_3\boldsymbol{p}_4) &amp; (\boldsymbol{p}_1\boldsymbol{p}_3\boldsymbol{p}_5) \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Eque.png)
17.  ∗6.17.Solve the system of linear equations, represented in vector form, relative to the unknown variables *x* [1], *x* [2], *x* [3]:![ $$\displaystyle \begin{aligned} &amp;\boldsymbol{\alpha}\cdot\boldsymbol{x} = \gamma,\\ &amp;\boldsymbol{\alpha}\times\boldsymbol{x} + \boldsymbol{\beta} = \mathbf{0}, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equf.png)

    where ***x*** = (*x* [1], *x* [2], *x* [3]), and the vectors ***α*** ≠ ***0***, ***β*** and the scalar *γ* do not depend on *x* [1], *x* [2], *x* [3].

18.  ∗6.18.Solve the system of linear equations, represented in vector form, relative to the unknown variables *x* [1], *x* [2], *x* [3]:![ $$\displaystyle \begin{aligned} \boldsymbol{\alpha}\cdot\boldsymbol{x} &amp;{}= c_1,\\ \boldsymbol{\beta} \cdot\boldsymbol{x} &amp;{}= c_2,\\ \boldsymbol{\gamma}\cdot\boldsymbol{x} &amp;{}= c_3, \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equg.png)

    where ***x*** = (*x* [1], *x* [2], *x* [3]), and the vectors ***α***, ***β***, ***γ*** and the constants *c* [1], *c* [2], *c* [3] do not depend on *x* [1], *x* [2], *x* [3] and (***α***, ***β***, ***γ***) ≠ 0.

19.  ∗6.19.Solve the system of equations relative to the unknown vectors ***x*** and ***y***:![ $$\displaystyle \begin{aligned} \begin{cases} \boldsymbol{\pi}\times\boldsymbol{x} + \boldsymbol{\rho}\times\boldsymbol{y} = \boldsymbol{\sigma},\\ \boldsymbol{\rho}\times\boldsymbol{x} - \boldsymbol{\pi}\times\boldsymbol{y} = \boldsymbol{\tau}, \end{cases} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equh.png)

    where ![ $$\boldsymbol {\pi }, \boldsymbol {\rho }, \boldsymbol {\sigma }, \boldsymbol {\tau }\in \mathbb {R}^n$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq47.png), and the vectors ***π*** and ***ρ*** are not equal to the zero vector simultaneously.

Answers and Solutions

1.  6.1*Solution.*

    1.  (a)

        Write the vectors ***c*** [1] and ***c*** [2] in coordinate form:

        ![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \boldsymbol{c}_1 &amp;\displaystyle =&amp;\displaystyle 2(-2,1,1)-(3,-2,4) = (-7,4,-2), \boldsymbol{c}_2 = -(-2,1,1)\\ &amp;\displaystyle &amp;\displaystyle +3(3,-2,4) = (11,-7,11). \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ48.png)

        The scalar product is equal to ***c*** [1] ⋅***c*** [2] = −7 ⋅ 11 + 4 ⋅ (−7) − 2 ⋅ 11 = −127.

        The vector product is equal to![ $$\displaystyle \begin{aligned} \boldsymbol{c}_1 \times \boldsymbol{c}_2 = \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ -7 &amp; 4 &amp; -2\\ 11 &amp; -7 &amp; 11 \end{vmatrix} = 30\boldsymbol{i}+55\boldsymbol{j}+5\boldsymbol{k} = (30,55,5).\end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equi.png)
    2.  (b)

        Write the vectors ***c*** [1] and ***c*** [2]: *c* [1] = (5, 2, −2), *c* [2] = (−5, −1, −4).

        Their scalar product is equal to ***c*** [1] ⋅***c*** [2] = 5 ⋅ (−5) + 2 ⋅ (−1) − 2 ⋅ (−4) = −19.

        The vector product:![ $$\displaystyle \begin{aligned} \boldsymbol{c}_1\times \boldsymbol{c}_2 = \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ 5 &amp; 2 &amp; -2\\ -5 &amp; -1 &amp; -4 \end{vmatrix} = -10\boldsymbol{i}+30\boldsymbol{j}+5\boldsymbol{k} = (-10,30,5). \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equj.png)

1.  6.2*Solution.*

    1.  (a)Compute the coordinates of the vectors ![ $$\overrightarrow {BA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq48.png) and ![ $$\overrightarrow {BC}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq49.png):![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \overrightarrow{BA}&amp;\displaystyle =&amp;\displaystyle (2-3,1-0,0-3)=(-1,1,-3), \\ \overrightarrow{BC}&amp;\displaystyle =&amp;\displaystyle (2-3,-3-0,7-3)=(-1,-3,4). \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ49.png)Then, find the cosine of the angle *φ* at the vertex *B*:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} \cos \varphi &amp;\displaystyle =&amp;\displaystyle \dfrac{\overrightarrow{BA}\cdot \overrightarrow{BC}}{|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|} = \dfrac{-1\cdot (-1)+1\cdot (-3)+(-3)\cdot 4}{\sqrt{(-1)^2+1^2+(-3)^2}\cdot \sqrt{(-1)^2+(-3)^2+4^2}}\\ &amp;\displaystyle =&amp;\displaystyle -\dfrac{14}{\sqrt{286}}. \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ50.png)

        The area can be computed in two ways.

        The first method

        The product of the vectors ![ $$\overrightarrow {BA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq50.png) and ![ $$\overrightarrow {BC}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq51.png) is determined as![ $$\displaystyle \begin{aligned} \overrightarrow{BA}\times \overrightarrow{BC}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k} \\ -1 &amp; 1 &amp; -3 \\ -1 &amp; -3 &amp; 4 \end{vmatrix} =(4-9)\boldsymbol{i}-(-4-3)\boldsymbol{j}+(3+1)\boldsymbol{k}=-5\boldsymbol{i}+7\boldsymbol{j}+4\boldsymbol{k}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equk.png)Substitute the obtained values of the coordinates into the formula for the area of the triangle:![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}|\overrightarrow{BA}\times \overrightarrow{BC}|= \dfrac{1}{2}\sqrt{(-5)^2 + 7^2 + 4^2}=\dfrac{3}{2}\sqrt{10}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equl.png)

        The second method

        According to the fundamental trigonometric identity (see Appendix B, formula ([B.​1](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ1))), we have![ $$\displaystyle \begin{aligned} \sin \varphi = \sqrt{1-\cos ^2\varphi }=\sqrt{1-\dfrac{14^2}{286}}=\dfrac{3\sqrt{10}}{\sqrt{286}}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equm.png)Substitute the coordinate values into the area formula:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} S&amp;\displaystyle =&amp;\displaystyle \dfrac{1}{2}|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|\cdot \sin \varphi \\ &amp;\displaystyle =&amp;\displaystyle \dfrac{1}{2}\sqrt{(-1)^2+1^2+(-3)^2}\cdot \sqrt{(-1)^2+(-3)^2+4^2}\cdot \dfrac{3\sqrt{10}}{\sqrt{286}} =\dfrac{3}{2}\sqrt{10}. \end{array} \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equ51.png)Obviously, both methods of computing the area of the triangle result in the same answer:![ $$\displaystyle \begin{aligned} \cos \varphi =-\dfrac{14}{\sqrt{286}},\;\; S=\dfrac{3}{2}\sqrt{10}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equn.png)
    2.  (b)The coordinates of the vectors ![ $$\overrightarrow {BA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq52.png) and ![ $$\overrightarrow {BC}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq53.png) are equal to![ $$\displaystyle \begin{aligned} \overrightarrow{BA}=(5,-7,-1),\quad \overrightarrow{BC}=(7,-1,-5). \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equo.png)Compute the cosine of the angle *φ* between these vectors:![ $$\displaystyle \begin{aligned} \cos \varphi {=}\dfrac{(\overrightarrow{BA}\cdot \overrightarrow{BC})}{|\overrightarrow{BA}|\cdot |\overrightarrow{BC}|} = \dfrac{5\cdot 7+(-7)\cdot (-1)+(-5)\cdot (-1)}{\sqrt{5^2+(-7)^2+(-1)^2}\cdot \sqrt{7^2+(-1)^2+(-5)^2}} = \dfrac{47}{75}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equp.png)Then, compute the vector product of ![ $$\overrightarrow {BA}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq54.png) and ![ $$\overrightarrow {BC}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq55.png):![ $$\displaystyle \begin{aligned} \overrightarrow{BA}\times \overrightarrow{BC}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k} \\ 5 &amp; -7 &amp; -1 \\ 6 &amp; -1 &amp; -5 \end{vmatrix} =34\boldsymbol{i}+18\boldsymbol{j}+44\boldsymbol{k}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equq.png)Substitute the coordinate values into the area formula:![ $$\displaystyle \begin{aligned} S=\dfrac{1}{2}|\overrightarrow{BA}\times \overrightarrow{BC}|=\dfrac{1}{2}\cdot \sqrt{34^2 + 18^2 + 44^2}=\sqrt{854}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equr.png)We finally obtain![ $$\displaystyle \begin{aligned} \cos \varphi = \dfrac{47}{75},\quad S = \sqrt{854}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equs.png)

1.  6.3

    *Solution.*

    1.  (a)Since the determinant composed of the vector coordinates is not equal to zero:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 &amp; 1 &amp; 1\\ 2 &amp; 3 &amp; 0\\ 3 &amp; -1 &amp; -1 \end{vmatrix}=-12, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equt.png)

        then the vectors ***a***, ***b*** and ***c*** are not coplanar.

    2.  (b)The determinant composed of the vector coordinates is equal to zero:![ $$\displaystyle \begin{aligned} \begin{vmatrix} -1 &amp; 0 &amp; -2\\ 0 &amp; 0 &amp; 1\\ -1 &amp; 0 &amp; 3 \end{vmatrix}=0, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equu.png)

        and, therefore, these vectors are coplanar.

1.  6.4

    *Solution.*

    Note that the points *A*, *B*, *C* and *D* lie in the same plane, since the applicate of all these points is equal to *z* = 1.

    Let us prove that these four points are vertices of a parallelogram. We have to prove that![ $$\displaystyle \begin{aligned} |\overrightarrow{AB}| = |\overrightarrow{CD}|,\quad |\overrightarrow{BC}| = |\overrightarrow{AD}|. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equv.png)Find the coordinates of the vectors introduced for consideration:![ $$\displaystyle \begin{aligned} \begin{array}{l} \overrightarrow{AB}=(1-1,3-(-1),1-1) = (0, 4,0), \\ \overrightarrow{CD}=(4-4,-1-3,1-1) = (0,-4,0), \\ \overrightarrow{BC}=(4-1,3-3,1-1) = (3, 0,0), \\ \overrightarrow{AD}=(4-1,-1-(-1),1-1) = (3, 0,0). \end{array} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equw.png)Therefore,![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{l} \begin{array}{l} |\overrightarrow{AB}| = \sqrt{0^2+4^2+0^2}=4,\\ |\overrightarrow{CD}| = \sqrt{0^2+4^2+0^2}=4,\\ |\overrightarrow{BC}| = \sqrt{3^2+0^2+0^2}=3,\\ |\overrightarrow{AD}| = \sqrt{3^2+0^2+0^2}=3; \end{array}\\ \end{array} \right . \Rightarrow \begin{array}{l} |\overrightarrow{AB}| = |\overrightarrow{CD}|,\\ |\overrightarrow{BC}| = |\overrightarrow{AD}|. \end{array} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equx.png)

    If one of the parallelogram angles is equal to ![ $$\dfrac {\pi }{2}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq56.png), then all other angles are also equal to ![ $$\dfrac {\pi }{2}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq57.png).

    Show that the scalar product of the vectors ![ $$\overrightarrow {AB}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq58.png) and ![ $$\overrightarrow {AD}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq59.png) is equal to zero:![ $$\displaystyle \begin{aligned} \overrightarrow{AB}\cdot \overrightarrow{AD}=0\cdot 3+4\cdot 0+0\cdot 0 = 0 \Rightarrow \overrightarrow{AB}\perp \overrightarrow{AD}. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equy.png)Therefore, *ABCD* is a rectangle. Find its diagonals with the help of the Pythagorean theorem:![ $$\displaystyle \begin{aligned} AC=\sqrt{AB^2+BC^2}=\sqrt{4^2+3^2}=5\. \end{aligned} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equz.png)

    It is clear that *AC* = *BD*, since the diagonals of the rectangle are equal.

    As a result, we obtain *AC* = *BD* = 5.

1.  6.5

    *Solution.*

    Let ***c*** = (*c* [*x*], *c* [*y*], *c* [*z*]), where *c* [*x*], *c* [*y*], *c* [*z*] are the unknown coordinates of the vector. The condition of orthogonality of ***a*** and ***c*** has the form ***a*** ⋅***c*** = 0, or 2*c* [*y*] − *c* [*z*] = 0\. Then, the condition of orthogonality of ***b*** and ***c*** is ***b*** ⋅***c*** = 0, or − *c* [*x*] + 2*c* [*y*] − 3*c* [*z*] = 0\. Since ![ $$|\boldsymbol {c}|=\sqrt {7}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq60.png) and the length of the vector is equal to the square root of the sum of squares of its coordinates, ![ $$\sqrt {c_x^2+c_y^2+c_z^2}=\sqrt {7}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq61.png), which can be written as ![ $$c_x^2+c_y^2+c_z^2=7$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq62.png).

    We obtain the system of three equations relative to the variables *c* [*x*], *c* [*y*], *c* [*z*]:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} 2c_y-c_z &amp; = &amp; 0,\\ -c_x+2c_y-3c_z &amp; = &amp; 0,\\ c_x^2+c_y^2+c_z^2 &amp; = &amp; 7\. \end{array} \right . \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equaa.png)

    As the independent variable select *c* [*y*] and express through it two other variables of the system: *c* [*z*] = 2*c* [*y*] and *c* [*x*] = 2*c* [*y*] − 3*c* [*z*] = 2*c* [*y*] − 3(2*c* [*y*]) = −4*c* [*y*]. Therefore, ***c*** = (−4*c* [*y*], *c* [*y*], 2*c* [*y*]) = *c* [*y*](−4, 1, 2), where ![ $$c_y\in \mathbb {R}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq63.png).

    The length of the vector ***c*** is equal to ![ $$|\boldsymbol {c}|=\sqrt {7}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq64.png), and, therefore,

    ![ $$\displaystyle \begin{gathered} \mathrm{abs}(c_y)\sqrt{(-4)^2+1^2+2^2}=\sqrt{7}, \mathrm{abs}(c_y)=\dfrac{\sqrt{7}}{\sqrt{21}}=\dfrac{1}{\sqrt{3}}, \mbox{and }c_y=\pm \dfrac{1}{\sqrt{3}}. \end{gathered} $$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equab.png)According to the problem statement, the vector ***c*** forms an obtuse angle with the axis *Oy*, i.e. ![ $$\cos \varphi &lt; 0$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq65.png), where *φ* is the angle between the vectors ***c*** and ***j***. Since![ $$\displaystyle \begin{aligned} \cos \varphi = \dfrac{\boldsymbol{c}\cdot \boldsymbol{j}}{|\boldsymbol{c}||\boldsymbol{j}|}=\dfrac{c_y}{\sqrt{7}} &lt; 0, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equac.png)

    ![ $$c_y=-\dfrac {1}{\sqrt {3}}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq66.png).

    We finally obtain ![ $$\boldsymbol {c} = \dfrac {1}{\sqrt {3}}(4,-1,-2)$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq67.png).

1.  6.6

    *Solution.*

    Write the vectors ***a*** and ***b*** in coordinate form:![ $$\displaystyle \begin{aligned} \begin{array}{l} \boldsymbol{a} = (3,-1,2),\\ \boldsymbol{b} = (1,1,-1). \end{array} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equad.png)Then, the sum and the difference of these vectors are![ $$\displaystyle \begin{aligned} \begin{array}{l} \boldsymbol{a}+\boldsymbol{b} = (3+1,-1+1,2+(-1))= (4,0,1),\\ \boldsymbol{a}-\boldsymbol{b} = (3-1,-1-1,2-(-1))= (2,-2,3). \end{array} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equae.png)Use the formula of the cosine of the angle *α* between the vectors:![ $$\displaystyle \begin{aligned} \cos \alpha = \dfrac{(\boldsymbol{a}\cdot \boldsymbol{b})}{|\boldsymbol{a}|\cdot |\boldsymbol{b}|}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equaf.png)After simple computations, we obtain![ $$\displaystyle \begin{aligned} \cos \alpha = \dfrac{(\boldsymbol{a}+\boldsymbol{b})\cdot (\boldsymbol{a}-\boldsymbol{b})}{|\boldsymbol{a}+\boldsymbol{b}|\cdot |\boldsymbol{a}-\boldsymbol{b}|}= \dfrac{4\cdot 2+0\cdot (-2)+1\cdot 3}{\sqrt{4^2+0^2+1^2}\cdot \sqrt{2^2+(-2)^2+3^2}}= \dfrac{11}{17}. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equag.png)

    Therefore, ![ $$\alpha =\arccos \dfrac {11}{17}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq68.png).

1.  6.7

    *Solution.*

    Compute |***a*** − 2***b***|²:![ $$\displaystyle \begin{aligned} |\boldsymbol{a}-2\boldsymbol{b}|{}^2=(\boldsymbol{a}-2\boldsymbol{b})\cdot (\boldsymbol{a}-2\boldsymbol{b})= \boldsymbol{a}\cdot \boldsymbol{a}-4\boldsymbol{a}\cdot \boldsymbol{b}+4\boldsymbol{b}\cdot \boldsymbol{b}= |\boldsymbol{a}|{}^2-4|\boldsymbol{a}||\boldsymbol{b}|\cos \varphi +4|\boldsymbol{b}|{}^2, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equah.png)

    where *φ* = *π*∕3 is the angle between the vectors ***a*** and ***b***. Having substituted numeric values, we obtain |***a*** − 2***b***|² = 1, and, therefore, |***a*** − 2***b***| = 1.

1.  6.8

    *Solution.*

    As is known, the necessary and sufficient condition of orthogonality of two vectors is that their scalar product is equal to zero: ***a*** ⋅***b*** = 0\. Substitute the coordinate values from the problem statement:![ $$\displaystyle \begin{aligned} \begin{array}{l} 12\cdot (-3) + 2\cdot 17d - 1\cdot d=0,\\ d=\dfrac{12}{11}. \end{array} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equai.png)

    Therefore, the vectors ***a*** and ***b*** are orthogonal for the parameter value ![ $$d=\dfrac {12}{11}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq69.png).

1.  6.9

    *Solution.*

    In order for the vectors to be orthogonal, their scalar product must be equal to zero: ***t*** [1] ⋅***t*** [2] = 0,

    ![ $$\displaystyle \begin{aligned} (\boldsymbol{a}-10\boldsymbol{b})\cdot (\boldsymbol{a}+\varkappa \boldsymbol{b})=0, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equaj.png)![ $$\displaystyle \begin{aligned} \boldsymbol{a}\cdot \boldsymbol{a} + \varkappa \boldsymbol{a}\cdot \boldsymbol{b} - 10\boldsymbol{a}\cdot \boldsymbol{b} - 10\varkappa \boldsymbol{b}\cdot \boldsymbol{b} = 0\. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equak.png)

    Then, we find ![ $$\varkappa = \dfrac {10\sqrt {3}-10}{3\sqrt {3}-36}.$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq70.png)

1.  6.10

    *Solution.*

    The necessary condition of the vector orthogonality: ***t*** [1] ⋅***t*** [2] = 0, or![ $$\displaystyle \begin{aligned} (2\boldsymbol{a}+\varkappa \boldsymbol{b})\cdot (\boldsymbol{b}-2\boldsymbol{a})=0, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equal.png)![ $$\displaystyle \begin{aligned} 2\boldsymbol{a}\boldsymbol{b} - 4|\boldsymbol{a}|{}^2+\varkappa |\boldsymbol{b}|{}^2-2\varkappa \boldsymbol{a}\boldsymbol{b}=0\. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equam.png)

    Substitute the numeric values from the problem statement: ![ $$-\dfrac {3}{2} - 4 + \dfrac {9\varkappa }{4} + \dfrac {3\varkappa }{2} = 0$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq71.png), and, therefore, ![ $$\varkappa =\dfrac {22}{15}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq72.png).

1.  6.11

    *Answer:* ![ $$\sin \varphi =\dfrac {a_1b_2-a_2b_1}{\sqrt {a_1^2+b_1^2}\sqrt {a_2^2+b_2^2}}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq73.png).

1.  6.15

    *Answer:*

    ![ $$\displaystyle \begin{aligned} \boldsymbol{f}_n = (-1)^{\lfloor n/2 \rfloor }a^{n-2} \begin{cases} a(\boldsymbol{a}\times \boldsymbol{b}), &amp; \text{ if}\ n\ \text{is odd},\\ a^2\boldsymbol{b}-(\boldsymbol{a}\cdot \boldsymbol{b})\boldsymbol{a}, &amp; \text{ if}\ n\ \text{is even}. \end{cases} \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equan.png)

1.  6.17

    *Answer:*

    ![ $$\boldsymbol {x} = \dfrac {\gamma }{\alpha ^2}\boldsymbol {\alpha }+\dfrac {1}{a^2}\boldsymbol {\alpha }\times \boldsymbol {\beta }$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq74.png).

1.  6.18

    *Answer:*

    ![ $$\boldsymbol {x} = \dfrac {1}{(\boldsymbol {\alpha },\boldsymbol {\beta },\boldsymbol {\gamma })}\Big (c_1(\boldsymbol {\beta }\times \boldsymbol {\gamma })+c_2(\boldsymbol {\gamma }\times \boldsymbol {\alpha })+c_3(\boldsymbol {\alpha }\times \boldsymbol {\beta })\Big )$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_IEq75.png).

1.  6.19

    *Solution.*

    Multiply the first equation of the system by the vector ***ρ*** scalarly on the right; multiply the second equation by the vector ***π*** scalarly on the right. Subtracting one equation from the other, we find![ $$\displaystyle \begin{aligned} \boldsymbol{x} = -\dfrac{\boldsymbol{\pi }\times \boldsymbol{\sigma }+\boldsymbol{\rho }\times \boldsymbol{\tau } }{\boldsymbol{\pi }^2+\boldsymbol{\rho }^2}+\gamma _1\boldsymbol{\pi }+\gamma _2\boldsymbol{\rho }, \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equao.png)

    where *γ* [1], *γ* [2] are real numbers.

    Having substituted the obtained expression into the first equation of the system, we find ***y***:![ $$\displaystyle \begin{aligned} \boldsymbol{y} = \dfrac{\boldsymbol{\pi }\times \boldsymbol{\tau }-\boldsymbol{\rho }\times \boldsymbol{\sigma } }{\boldsymbol{\pi }^2+\boldsymbol{\rho }^2}+\gamma _2\boldsymbol{\pi }-\gamma _1\boldsymbol{\rho }. \end{aligned}$$ ](images/480021_1_En_6_Chapter/480021_1_En_6_Chapter_TeX_Equap.png)

Footnotes[1](#480021_1_En_6_Chapter.xhtml_Fn1_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_7](https://doi.org/10.1007/978-3-030-61541-3_7)

# 7. Equation of a Straight Line on a Plane

Sergei Kurgalin^([1](#480021_1_En_7_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_7_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 7.1 Slope-Intercept Form of the Equation of a Straight Line

Consider Cartesian coordinate system  on a plane .

Let the straight line *L* intersect the axis *Oy* at the point *B* with the coordinates (0, *b*) and forms with the axis *Ox* the angle *α* (see Fig. [7.1](#480021_1_En_7_Chapter.xhtml_Fig1)). For definiteness, we will assume that the angle ![ $$\alpha &lt; \dfrac {\pi }{2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq7.png).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig1_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig1_HTML.png)

Fig. 7.1

The line *L* on the plane *xOy*

On the line, take an arbitrary point *A* with the coordinates (*x*, *y*). Then, from the point *A*, drop a perpendicular to the axis *Ox*, and from the point *B*, a perpendicular to the axis *Oy*. Consider the obtained triangle *ABC*. It is obvious that *BC* = *x*, *AC* = *y* − *b*, ![ $$\angle ABC=\alpha $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq8.png). Since ![ $$AC=BC\tan \alpha $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq9.png), we obtain ![ $$y-b=x\cdot \tan \alpha $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq10.png) or ![ $$y=\tan \alpha \cdot x+b$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq11.png).

Denote the tangent of the angle *α* by *k*. The variable ![ $$k=\tan \alpha $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq12.png) is referred to as the **slope**   of the straight line on the plane. As a result, we arrive at the equation of a straight line of the form:![ $$\displaystyle \begin{aligned} y=kx+b.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ1.png)(7.1)It is called the **slope-intercept form of the equation of a straight line** .Note

For the lines of the form *y* = const, the slope is equal to zero; for the lines of the form *x* = const, the slope is undefined.

## 7.2 General Equation of a Straight Line

**General equation of a straight line on a plane** has the form:![ $$\displaystyle \begin{aligned} Ax+By+C=0\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ2.png)(7.2)

The real numbers *A*, *B* and *C* are called **coefficients of the straight line equation** .

The variables *A* and *B* cannot simultaneously be equal to zero, because, in this case, if *C* = 0, then all points on the plane will satisfy this equation. However, if *C*≠0, then none of the points on the plain satisfies this equation.

The vector ![ $$ \boldsymbol {n}= \begin {bmatrix} A\\ B \end {bmatrix} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq13.png) is called a **normal vector**   of a line or a **normal**  . The normal vector is orthogonal to the respective line (see Fig. [7.2](#480021_1_En_7_Chapter.xhtml_Fig2)).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig2_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig2_HTML.png)

Fig. 7.2

Construction of ***n***—a normal vector to the line

Let the inequality *B*≠0 be valid. In this case, the summand *By* can be rearranged to the right, and both parts of the equation can be divided by − *B* ≠ 0\. As a result, we obtain![ $$\displaystyle \begin{aligned} Ax+C=-By \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ3.png)(7.3)or![ $$\displaystyle \begin{aligned} -\dfrac{A}{B}x - \dfrac{C}{B}=y. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ4.png)(7.4)

Let us introduce notations ![ $$-\dfrac {A}{B}=k$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq14.png) and ![ $$-\dfrac {C}{B}=b$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq15.png); then, we arrive at the equation *y* = *kx* + *b*, which is a slope-intercept form of the equation of a straight line (see Eq. ([7.1](#480021_1_En_7_Chapter.xhtml_Equ1))).

## 7.3 Slope-Intercept Form of the Equation of a Straight Line Through a Given Point

Consider the slope-intercept form of the equation of a straight line:![ $$\displaystyle \begin{aligned} y = kx + b.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ5.png)(7.5)Let this straight line pass through a point with the coordinates (*x* [0], *y* [0]). Substitute these coordinates into the equation:![ $$\displaystyle \begin{aligned} y_0 = k x_0 + b.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ6.png)(7.6)Subtract from the Eq. ([7.5](#480021_1_En_7_Chapter.xhtml_Equ5)) the Eq. ([7.6](#480021_1_En_7_Chapter.xhtml_Equ6)). We obtain the sought **slope-intercept form of the equation of a straight line passing through the given point** :![ $$\displaystyle \begin{aligned} (y-y_0) = k(x-x_0).{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ7.png)(7.7)Example 7.1

Find the slope-intercept form of the equation of a straight line *k* = 2 through *T*(1, 5).

SolutionUse the formula ([7.7](#480021_1_En_7_Chapter.xhtml_Equ7)). Then, we have![ $$\displaystyle \begin{aligned} (y-5) = 2(x-1), \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ8.png)(7.8)or![ $$\displaystyle \begin{aligned} y = 2x+3\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ9.png)(7.9)□

## 7.4 Equation of a Straight Line Through Two Given Points

Find the equation of a straight line through two given points *T* [1](*x* [1], *y* [1]) and *T* [2](*x* [2], *y* [2]) subject to the condition that *x* [1] ≠ *x* [2] and *y* [1] ≠ *y* [2]. For this purpose, write the equation of a straight line in the form ([7.7](#480021_1_En_7_Chapter.xhtml_Equ7)), assuming that is passes through the point *T* [1]:![ $$\displaystyle \begin{aligned} y-y_1=k(x-x_1).{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ10.png)(7.10)Since this line also passes through the point *T* [2], then we will substitute its coordinates into the Eq. ([7.10](#480021_1_En_7_Chapter.xhtml_Equ10)):![ $$\displaystyle \begin{aligned} y_2-y_1=k(x_2-x_1).{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ11.png)(7.11)Divide the Eq. ([7.10](#480021_1_En_7_Chapter.xhtml_Equ10)) by Eq. ([7.11](#480021_1_En_7_Chapter.xhtml_Equ11)). We obtain![ $$\displaystyle \begin{aligned} \dfrac{y-y_1}{y_2-y_1}=\dfrac{x-x_1}{x_2-x_1}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ12.png)(7.12)This is the **equation of a straight line through two given points** .Note

The formula ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12)) is not applicable in the case of equality of the abscissas or equality of the ordinates of the initial points *T* [1] and *T* [2]. If *x* [1] = *x* [2], then the equation of the line *T* [1] *T* [2] has the form *x* = *x* [1]. If the condition *y* [1] = *y* [2] is fulfilled, then the equation of this line has the form *y* = *y* [1].

Example 7.2

Find the equation of the line through *T* [1](*a*, *b*) and *T* [2](*b*, *a*), where ![ $$a,b\in \mathbb {R}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq16.png), and *a* ≠ *b*.

SolutionUse the formula ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12)). Substitute into it the coordinates of the points *x* [1] = *a*, *y* [1] = *b*, *x* [2] = *b*, *y* [2] = *a*:![ $$\displaystyle \begin{aligned} \dfrac{y-b}{a-b}=\dfrac{x-a}{b-a}. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ13.png)(7.13)After simple transformations, we obtain the equation of the straight line:![ $$\displaystyle \begin{aligned} y-b = -(x-a), \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ14.png)(7.14)![ $$\displaystyle \begin{aligned} x+y-a-b = 0\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ15.png)(7.15)□

## 7.5 Angle Between Two Straight Lines

Consider two straight lines specified by the equations *y* = *k* [1] *x* + *b* [1] and *y* = *k* [2] *x* + *b* [2] (see Fig. [7.3](#480021_1_En_7_Chapter.xhtml_Fig3)).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig3_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig3_HTML.png)

Fig. 7.3

Definition of the angle *α* between two straight lines

By the angle  *α* between the lines, we will understand the angle by which one of these lines should be turned around their intersection point, anticlockwise, until the first superposition on the other line.

From Fig. [7.3](#480021_1_En_7_Chapter.xhtml_Fig3), it is seen that the angle *α* between the lines is equal to *α* [1] − *α* [2]. And the equalities ![ $$\tan \alpha _1 = k_1$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq17.png) and ![ $$\tan \alpha _2 = k_2$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq18.png) are fulfilled. In this case, based on the formula of tangent of a difference of two arguments (see formula ([B.​14](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ14)) in Appendix B), we can write![ $$\displaystyle \begin{aligned} \tan\alpha = \tan{}(\alpha_1-\alpha_2) = \dfrac{\tan\alpha_1 - \tan\alpha_2}{1+\tan\alpha_1 \cdot \tan\alpha_2} = \dfrac{k_1-k_2}{1+k_1 k_2}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ16.png)(7.16)Hence,![ $$\displaystyle \begin{aligned} \alpha = \arctan\dfrac{k_1-k_2}{1+k_1 k_2}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ17.png)(7.17)

Having exchanged places of the parameters *k* [1] and *k* [2], we obtain the tangent of the **adjacent** angle ![ $$\widetilde {\varphi }=\pi -\varphi $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq19.png).

From the obtained formula ([7.17](#480021_1_En_7_Chapter.xhtml_Equ17)) follow two consequences:

1.  (a)

    The straight lines with the slopes *k* [1] and *k* [2] are orthogonal if the condition 1 + *k* [1] *k* [2] = 0 is fulfilled, which is equivalent to ![ $$k_2 = -\dfrac {1}{k_1}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq20.png).

2.  (b)

    The straight lines are parallel if *k* [1] = *k* [2].

Consider the straight lines specified by the equations in general form:![ $$\displaystyle \begin{aligned} A_1x+B_1y+C_1=0 \; \text{ and }\; A_2x+B_2y+C_2=0.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ18.png)(7.18)Then, ![ $$k_1=-\dfrac {A_1}{B_1}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq21.png) and ![ $$k_2=-\dfrac {A_2}{B_2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq22.png). Therefore,![ $$\displaystyle \begin{aligned} \tan\alpha=\dfrac{A_2B_1-A_1B_2}{A_1A_2+B_1B_2}{}. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ19.png)(7.19)

From ([7.19](#480021_1_En_7_Chapter.xhtml_Equ19)) directly follows that the lines specified by the Eqs. ([7.18](#480021_1_En_7_Chapter.xhtml_Equ18)) are orthogonal at *A* [1] *A* [2] + *B* [1] *B* [2] = 0 and parallel at *A* [2] *B* [1] − *A* [1] *B* [2] = 0.

Example 7.3A straight line 2*x* − 5*y* + 1 = 0 is given. Set up the equation of a straight line that passes through the point *T* [0](3, 3):

1.  (a)

    parallel to this line;

2.  (b)

    perpendicular to this line.

Solution

1.  (a)

    Find the slope ![ $$k_0=-\dfrac {A}{B} = -\dfrac {2}{(-5)}=\dfrac {2}{5}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq23.png).

    Write the equation of the straight line that passes through the given point with the specified slope *k* [1] = *k* [0]:![ $$\displaystyle \begin{aligned} y-y_0 = k_1(x-x_0), \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ20.png)(7.20)![ $$\displaystyle \begin{aligned} y-3 = \dfrac{2}{5}(x-3). \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ21.png)(7.21)

    Thus, the sought straight line has the form: 2*x* − 5*y* + 9 = 0.

2.  (b)

    Find the slope of the line that is perpendicular to the given one: ![ $$k_2=- \dfrac {1}{k_0} = -\dfrac {5}{2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq24.png).

    Write the equation of the straight line that passes through the given point with the specified slope *k* [2]:![ $$\displaystyle \begin{aligned} y-y_0=k_2(x-x_0), \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ22.png)(7.22)![ $$\displaystyle \begin{aligned} y-3=-\dfrac{5}{2}(x-3). \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ23.png)(7.23)

    We obtain the equation of the straight line: 5*x* + 2*y* − 21 = 0\. □

## 7.6 Intercept Form of the Equation of a Straight Line

Consider the equation of the line *Ax* + *By* + *C* = 0, where the variables *A*, *B* and *C* are not equal to zero.

Let us transform it as follows:![ $$\displaystyle \begin{aligned} -\dfrac{A}{C}x - \dfrac{B}{C}y = 1\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ24.png)(7.24)

Let us introduce notations: ![ $$a = -\dfrac {C}{A}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq25.png) and ![ $$b = -\dfrac {C}{B}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq26.png).

As a result, we obtain the equation:![ $$\displaystyle \begin{aligned} \dfrac{x}{a} +\dfrac{y}{b}=1, \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ25.png)(7.25)which is the **intercept form of the equation of a straight line** .It is obvious that the given line passes through the points with the coordinates (*a*, 0) and (0, *b*). It is shown in Fig. [7.4](#480021_1_En_7_Chapter.xhtml_Fig4).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig4_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig4_HTML.png)

Fig. 7.4

The line that passes through the points (*a*, 0) and (0, *b*)

Thus, this line cuts off segments of length abs(*a*) and abs(*b*) on the coordinate axes.

## 7.7 Normal (Symmetric) Form of the Equation of a Line

Consider an arbitrary straight line *L*. Let us draw, through the origin of coordinates *O*, a line, perpendicular to *L*, and denote by the letter *P* the intersection point of these lines.

On the line *OP*, take the unit vector ***n***, whose direction coincides with the direction of the vector ![ $$\overrightarrow {OP}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq27.png).

Assume that ![ $$p=|\overrightarrow {OP}|$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq28.png), and the angle *θ* is the angle between the vector ***n*** and the axis *Ox* (see Fig. [7.5](#480021_1_En_7_Chapter.xhtml_Fig5)).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig5_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig5_HTML.png)

Fig. 7.5

To the derivation of the normal form of the equation of a line

Since ***n*** is a unit vector, its coordinates are equal to the projections of this vector on the coordinate axes:![ $$\displaystyle \begin{aligned} \boldsymbol{n} = (\cos\theta,\,\sin\theta).{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ26.png)(7.26)The arbitrary point *T*(*x*, *y*) lies on the considered line *L* if and only if the projection of the vector ![ $$\overrightarrow {OT}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq29.png) on the axis determined by the vector ***n*** is equal to *p*:![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OT} = p. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ27.png)(7.27)As is well known,![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OT} = \dfrac{\overrightarrow{OT} \cdot \boldsymbol{n}}{|\boldsymbol{n}|}=\overrightarrow{OT} \cdot \boldsymbol{n}.\end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ28.png)(7.28)Bearing in mind that ![ $$\overrightarrow {OT}=(x,y)$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq30.png), and the vector ***n*** is determined by the equality ([7.26](#480021_1_En_7_Chapter.xhtml_Equ26)), we obtain the following expression for their scalar product:![ $$\displaystyle \begin{aligned} \overrightarrow{OT} \cdot \boldsymbol{n} = x\cos\theta + y\sin\theta. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ29.png)(7.29)From the above reasoning, it follows that the point *T*(*x*, *y*) lies on the line *L* if and only if the coordinates of this point satisfy the relation:![ $$\displaystyle \begin{aligned} x\cos\theta + y\sin\theta - p = 0.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ30.png)(7.30)

This equation is called the **normal form of the equation of the line** *L* or the **Hesse** ^([^(42)](#fn42)) **normal form** .

Let the straight line *L* be specified by the general equation:![ $$\displaystyle \begin{aligned} Ax+By+C=0, \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ31.png)(7.31)where *C* ≠ 0.In order to transform the general equation of a line into a normal form, multiply both sides of the equation by the so-called **normalizing factor**:![ $$\displaystyle \begin{aligned} \mu = -\dfrac{1}{\sqrt{A^2+B^2}}\mathrm{sgn}(C),{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ32.png)(7.32)where sgn(*C*) is the sign of the coefficient *C* determined by the rule:![../images/480021_1_En_7_Chapter/480021_1_En_7_Equ33_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Equ33_HTML.png)(7.33)As a result, the new coefficients at *x* and *y* (namely, *μA* and *μB*) will satisfy the condition:![ $$\displaystyle \begin{aligned} (\mu A)^2+(\mu B)^2=1\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ34.png)(7.34)

If we select the angle *θ* so that ![ $$\cos \theta =\mu A$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq31.png) and ![ $$\sin \theta = \mu B$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq32.png), while *p* = −abs(*μC*), then we will obtain the normal form of the equation of a line.

Note

If the condition *C* = 0 is fulfilled, then the line passes through the origin of coordinates, and the normalizing factor can be taken with an arbitrary sign: ![ $$\mu =\pm \dfrac {1}{\sqrt {A^2+B^2}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq33.png).

Let us introduce the concept of **deviation** of an arbitrary point *T*(*x*, *y*) from the given line *L*. Let the number *d* denote the distance from the point *T* to this line.

We will call the number + *d* the deviation *δ* of the point *T* from the line *L* in the event when the point *T* and the origin of coordinates *O* lie on the opposite sides of the line *L* and the number − *d* in the event when the points *T* and *O* lie on the same side of *L*.

Show that the left side of the normal form of the equation of the line is equal to the deviation of the point *T*(*x*, *y*) from this line.

Let *Q* be the projection of the point *T* on the axis determined by the vector ***n***.

The deviation *δ* of the point *T* from the line *L* is equal to *PQ*.

From Fig. [7.6](#480021_1_En_7_Chapter.xhtml_Fig6), it is seen that![ $$\displaystyle \begin{aligned} \delta = PQ = OQ-OP = OQ-p.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ35.png)(7.35)![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig6_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig6_HTML.png)

Fig. 7.6

The deviation *δ* = *PQ* of the point *T* from the line *L*

But ![ $$OQ=\mathrm {Pr}_{\boldsymbol {n}}\,\overrightarrow {OT}=x\cos \theta +y\sin \theta $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq34.png). So,![ $$\displaystyle \begin{aligned} OQ=x\cos\theta + y\sin\theta.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ36.png)(7.36)Correlating the obtained formulae ([7.35](#480021_1_En_7_Chapter.xhtml_Equ35)) and ([7.36](#480021_1_En_7_Chapter.xhtml_Equ36)), we obtain![ $$\displaystyle \begin{aligned} \delta = x\cos\theta + y\sin\theta - p.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ37.png)(7.37)This brings us to the following rule: in order to find the deviation *δ* of the point *T*(*x* [0], *y* [0]) from the line *L*, we should substitute to the left side of the normal form of the equation of the line the coordinates *x* [0] and *y* [0] of the point *T* instead of *x* and *y*. The distance from the point *T* to the line *L* is equal to the absolute deviation.Example 7.4

Let us compute the distance from the point *T*(5, 4) to the line through *A*(1, −2) and *B*(0, 3).

SolutionWrite the equation of a straight line through the points *A* and *B*:![ $$\displaystyle \begin{aligned} \dfrac{x-1}{-1}=\dfrac{y+2}{5}\; \text{ or }\; 5x+y-3=0\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ38.png)(7.38)Having multiplied the resulting equality by ![ $$\mu =\dfrac {1}{\sqrt {26}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq35.png), we bring the equation to the normal form:![ $$\displaystyle \begin{aligned} \dfrac{5x}{\sqrt{26}} + \dfrac{y}{\sqrt{26}} - \dfrac{3}{\sqrt{26}}=0\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ39.png)(7.39)Then, the distance *d* from the point *T* to the line is equal to![ $$\displaystyle \begin{aligned} d= \mathrm{abs}\left( \dfrac{5\cdot 5}{\sqrt{26}}+\dfrac{4}{\sqrt{26}} - \dfrac{3}{\sqrt{26}} \right)=\dfrac{26}{\sqrt{26}}=\sqrt{26}. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ40.png)(7.40)□

## 7.8 Line Segments

**Line segment** *M* [1] *M* [2] is a part of a straight line between its two points *M* [1](*x* [1], *y* [1]) and *M* [2](*x* [2], *y* [2]). The points *M* [1](*x* [1], *y* [1]) and *M* [2](*x* [2], *y* [2]) are the **endpoints** of the segment [[8](#480021_1_En_7_Chapter.xhtml_CR8)].

A set of points belonging to the segment is specified as follows:![ $$\displaystyle \begin{aligned} M_1M_2 = \{ (x,y)\colon x = (1-t)x_1+tx_2,\;y = (1-t)y_1+ty_2, t\in[0,1] \}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ41.png)(7.41)There exists an equivalent notation of *M* [1] *M* [2]:![ $$\displaystyle \begin{aligned} M_1M_2 = \{ (x,y)\colon x = x_1+(x_2-x_1)t,\;y = y_1+(y_2-y_1)t, t\in[0,1] \}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ42.png)(7.42)

The variable ![ $$0\leqslant t\leqslant 1$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq36.png) in the formulas ([7.41](#480021_1_En_7_Chapter.xhtml_Equ41)) and ([7.42](#480021_1_En_7_Chapter.xhtml_Equ42)) is referred to as the **parameter**   of the segment.

Example 7.5Let us write a program in Python that determines, by the segment endpoint coordinates, in which coordinate quadrants it is located. For example, the segment *L* [1] *L* [2] that connects the points *L* [1](−1, −2) and *L* [2](4, 1), lies in the I, III and IV quadrants. Another example: the segment that connects the points *M* [1](−1, −2) and *M* [2](−1, −2) entirely belongs to the II quadrant (see Fig. [7.7](#480021_1_En_7_Chapter.xhtml_Fig7), which shows the segments *L* [1] *L* [2] and *M* [1] *M* [2] with the numbers of each quadrant).![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig7_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig7_HTML.png)

Fig. 7.7

To the Example [7.5](#480021_1_En_7_Chapter.xhtml_FPar5). The segment *L* [1] *L* [2] lies in the I, III and IV quadrants, while the segment *M* [1] *M* [2] entirely belongs to the II quadrant

Solution

In order to represent a Cartesian plane point in the computer memory, introduce a class Point, which contains two fields: x and y, the abscissa and the ordinate of the point. Thus, the segment is determined by the boundary points; denote them by *P* [1] and *P* [2].

The main computing work is performed by the function get_quadrants( p1, p2) . It returns the list that contains the numbers of the quadrants where the segment *P* [1] *P* [2] is located.

The auxiliary function get_quadrant( p) is used to determine the number of the quadrant to which the only argument belongs, namely the point p. This function returns an integer number from the set {0, 1, 2, 3, 4}. The variable get_quadrant( p) is equal to zero if and only if p lies on the *Ox* or *Oy* axis and therefore does not belong to any of the plane quadrants.

Execution of the function get_quadrant( p1, p2) begins with checking whether the points p1 and p2 lie in the adjacent quadrants, i.e. those that form the unordered pairs 1–2, 2–3, 3–4, 4–1\. During this check, the variables p1_quad and p2_quad will be assigned the numbers of the quarters to which points p1 and p1 belong, respectively.

Since the numbers of the adjacent quadrants differ by one modulo two, the False value of the boolean variable

is_adjacent = abs( p1_quad - p2_quad) % 2 == 1 is a sufficient condition of adjacency.

Then, the following operations are executed. If the points p1 and p2 lie in the adjacent quadrants, then into the final list are written the values p1_quad and p2_quad, following which the function get_quadrants( ) terminates.

Otherwise, the equality of the numbers p1_quad and p2_quad is checked. If it is valid, then the entire segment lies in the quadrant number p1_quad, and the function get_quadrants( ) terminates.

The last case of the opposite quadrants remains, i.e. of the pairs 1–3 or 2–4\. The line drawn through the points p1 and p2 intersects the ordinate axis at the point with the coordinates (0, b), where![ $$\displaystyle \begin{aligned} \mathtt{b }=\mathtt{ ( p1.y*p2.x - p1.x*p2.y) /( p2.x - p1.x) }. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ43.png)(7.43)If p1_quad = 1 or p1_quad = 3, then at b > 0 it is necessary to additionally write the second quadrant to final list, and the fourth quadrant at b < 0\. Otherwise (in the case p1_quad ∈{2, 4}) at b > 0, it is necessary to additionally write the first quadrant to the list, and the third quadrant at b < 0.

Thus, all the possible cases of location of the segment *P* [1] *P* [2] relative to the coordinate axes are exhausted, on the condition that none of the segment endpoints lies on the coordinate axis.

Listing 7.1 provides the text of the program that determines, by the segment endpoint coordinates, in which quadrants it is located.

*Listing 7.1*

1 class Point:

2  def __init__(self, x, y):

3  self.x = x

4  self.y = y

5 

6 

7 def get_quadrant(p):

8  if p.x > 0 and p.y > 0:

9  return 1

10  elif p.x < 0 and p.y > 0:

11  return 2

12  elif p.x < 0 and p.y < 0:

13  return 3

14  elif p.x > 0 and p.y < 0:

15  return 4

16  else:

17  return 0

18 

19 

20 def get_quadrants(p1, p2):

21  p1_quad = get_quadrant(p1)

22  p2_quad = get_quadrant(p2)

23 

24  is_adjacent = abs(p1_quad - p2_quad) % 2 == 1

25 

26  if is_adjacent:

27  return [p1_quad, p2_quad]

28  elif p1_quad == p2_quad:

29  return [p1_quad]

30  else:

31  b = (p1.y * p2.x - p1.x * p2.y) \

32  / (p2.x - p1.x)

33 

34  if b == 0:

35  return [p1_quad, p2_quad]

36  elif p1_quad == 1 or p2_quad == 3:

37  quadrant = 2 if b > 0 else 4

38  return [p1_quad, p2_quad, quadrant]

39  else:

40  quadrant = 1 if b > 0 else 3

41  return [p1_quad, p2_quad, quadrant]

The most general case is when *P* [1] or *P* [2] can belong to the coordinate axes and is discussed in Problem [**7.30**](#480021_1_En_7_Chapter.xhtml_Par191) . The solution of this problem includes the function get_quadrants_general( ) , which is free from the mentioned constraint. □

Review Questions

1.  1.

    How is the slope of a straight line on a plane determined?

2.  2.

    Write the equation of a straight line with a slope.

3.  3.

    What is the form of the general equation of a straight line on a plane?

4.  4.

    What is the normal to the line?

5.  5.

    What does the equation with a slope for a straight line through a specified point look like?

6.  6.

    Write the equation of a straight line through two specified points.

7.  7.

    How is the angle between two lines computed?

8.  8.

    Write intercept form of the equation of a straight line.

9.  9.

    Define the deviation of an arbitrary point from a given line.

10.  10.

    For solution of what problem is it convenient to use the normal form of the equation of a line?

11.  11.

    How can the set of points of the segment *M* [1] *M* [2] be specified with the help of a parameter?

Problems

1.  7.1.

    Find the intersection point of the lines 2*x* − 3*y* + 4 = 0 and 4*x* + *y* − 6 = 0.

2.  7.2.

    The sides of the triangle lie on the lines 5*x* − *y* + 12 = 0, *x* + *y* + 3 = 0 and 4*x* + 3*y* − 6 = 0\. Find the coordinates of the vertices of this triangle.

3.  7.3.

    The coordinates of the vertices of a triangle are (5, −4), (6, −6) and (−15, 4). Find the equations of its sides.

4.  7.4.Show that the area of a triangle with the vertices (*x* [1], *y* [1]), (*x* [2], *y* [2]) and (*x* [3], *y* [3]) is equal to![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 &amp; y_1 &amp; 1 \\ x_2 &amp; y_2 &amp; 1 \\ x_3 &amp; y_3 &amp; 1 \end{vmatrix}.{} \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ44.png)(7.44)
5.  7.5.

    The sides of the triangle lie on the lines *x* + *y* + 1 = 0, *x* + 2*y* − 3 = 0 and 4*x* − 3*y* − 2 = 0\. Compute the area of this triangle.

6.  7.6.

    **Median** of a triangle is the segment that connects its vertex with the midpoint of the opposite side. Set up the equations of the lines on which the medians of the triangle *ABC* lie, if *A*(1, 2), *B*(4, −3), *C*(6, 6).

7.  7.7.

    Compute the distance from the point *T*(1, 7) to the line through *A*(−3, −20) and *B*(4, 17).

8.  7.8.

    Compute the distance from the origin of coordinates to the line given by the equation ![ $$\dfrac {x-x_0}{x_0}+\dfrac {y-y_0}{y_0}=0$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq37.png), where *x* [0], *y* [0] are real numbers not equal to zero.

9.  7.9.

    One of the sides of the square lies on the line *x* + 3*y* + 10 = 0\. Find the area of this square if the coordinates of one of its vertices are (−4, −4).

10.  7.10.

    At what point do the lines specified by the equations *x*∕*a* + *y*∕*b* = 1 and *x*∕*b* + *y*∕*a* = 1, where *a*, *b* ≠ 0, intersect?

11.  7.11.

    Find the angle between the lines 3*x* + 5*y* − 10 = 0 and − 2*x* + *y* + 4 = 0.

12.  7.12.Find the values of the parameters *λ* and *μ* at which the lines *λx* + 6*y* − 2 = 0 and 2*x* + 3*y* − *μ* = 0:

    1.  (1)

        have exactly one common point,

    2.  (2)

        coincide,

    3.  (3)

        are parallel.

13.  7.13.

    Compute the distance between the parallel lines specified by the equations *Ax* + *By* + *C* = 0 and *Ax* + *By* + *C′* = 0, where *C* ≠ *C′*.

14.  ∗7.14.

    On what condition do the lines *A* [1] *x* + *B* [1] *y* + *C* [1] = 0, *A* [2] *x* + *B* [2] *y* + *C* [2] = 0, …, *A* [*n*] *x* + *B* [*n*] *y* + *C* [*n*] = 0 intersect at one point?

15.  7.15.

    The line *L* passes through the point *T*(*x* [0], *y* [0]) at the angle *α* the abscissa axis. Write the equation of the line *L* ^∗ that passes through the same point *T* [0] at the angle Δ*α* to the line *L*.

16.  ∗7.16.The sides of a triangle are specified by the equation *A* [*i*] *x* + *B* [*i*] *y* + *C* [*i*] = 0, where *i* = 1, 2, 3\. Find the equation of

    1.  (a)

        median  ,

    2.  (b)

        altitude  ,

    3.  (c)

        bisector  ,

    drawn to the third side.

17.  7.17.

    Compute the area of a triangle intercepted by the line *Ax* + *By* + *C* = 0 from the quadrantal angle.

18.  7.18.

    Find the equation of the line that passes through the point *T*(*x* [0], *y* [0]) and intercepts from the quadrantal angle a triangle with an area equal to *S*. The variables *x* [0] and *y* [0] are positive.

19.  7.19.

    Assume that some line passing through the point *T*(*x* [0], *y* [0]) intercepts from the quadrantal angle a right triangle. What is the least area of this triangle? The variables *x* [0] and *y* [0] are positive.

20.  ∗7.20.The sides of a triangle are specified by the equation *α* [*i*] *x* + *β* [*i*] *y* + *γ* [*i*] = 0, where *i* = 1, 2, 3\. Show that the area of this triangle can be calculated by the formula:![ $$\displaystyle \begin{aligned} S=\dfrac{1}{2}\dfrac{\Delta^2}{\mathrm{abs}(\Delta_1\Delta_2\Delta_3)}, \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ45.png)(7.45)

    where ![ $$\Delta = \begin {vmatrix} \alpha _1 &amp; \beta _1 &amp; \gamma _1\\ \alpha _2 &amp; \beta _2 &amp; \gamma _2\\ \alpha _3 &amp; \beta _3 &amp; \gamma _3 \end {vmatrix} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq38.png), Δ[*i*] are the cofactors of the element *γ* [*i*], *i* ∈{1, 2, 3}.

21.  7.21.

    Prove that the points *T* [1](−2, −8), *T* [2](18, 2) and *T* [3](3, −11∕2) lie on the same line.

22.  7.22.

    For what values of the real parameter *a* do the points *T* [1](0, 1), *T* [2](*a*, 2) and *T* [3](3, *a*) lie on the same line?

23.  7.23.

    The coordinates of a triangle are given: *A*(1, −1), *B*(2, 4), *C*(−8, −1). Set up the equation of the line that passes through the vertex *A* parallel to the side *BC*.

24.  7.24.

    The coordinates of a triangle are given: *A*(−2, 0), *B*(2, 3), *C*(−1, −1). Set up the equation of the line that passes through the vertex *B* parallel to the side *AC*.

25.  7.25.

    It is known about the point *N* that it lies on the ordinate axis, and the distance from this point to *N′*(−2, −5∕2) is equal to ![ $$d=2\sqrt {2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq39.png). Find the coordinates of the point *N*.

26.  7.26.

    It is known that the area of the triangle is equal to *S* = 6 and its two vertices have the coordinates (1, 1) and (−2, −3). Find the coordinates of the third vertex of the triangle if this vertex lies on the abscissa axis.

27.  7.27.

    It is known that the area of the triangle is equal to *S* = 10 and its two vertices have the coordinates (−2, 3) and (−7, −1). Find the coordinates of the third vertex of the triangle if this vertex lies on the ordinate axis.

28.  7.28.

    Find the projection of the point (2, −13) on the line that passes through the points (0, 2) and (2, −8).

29.  7.29.

    Find the projection of the point (*a*, *a*) on the line that passes through the points (1, 2*a*) and (2, 3*a*), if *a* is an arbitrary real number.

30.  7.30.

    Write a program in Python that determines, by the segment endpoint coordinates, in which coordinate quadrants it is located. In contrast to the solution of the Example [7.5](#480021_1_En_7_Chapter.xhtml_FPar5) on page 287, consider the full set of possible cases, including the one when the segment endpoints can belong to the coordinate axes.

Answers and Solutions

1.  7.1

    *Answer:* (1, 2).

1.  7.2

    *Answer:* (−5∕2, −1∕2), (−30∕19, 78∕19), (15, −18).

1.  7.3

    *Solution.*

    Let us use the equation of a straight line through two given points ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12)):![ $$\displaystyle \begin{aligned} \dfrac{y-y_1}{y_2-y_1}=\dfrac{x-x_1}{x_2-x_1}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equc.png)Substituting the coordinates of the points from the problem statement, we obtain the equation of the triangle sides:![ $$\displaystyle \begin{aligned} 2x+y-6=0,\quad 2x+5y+10=0,\quad 10x+21y+66=0\. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equd.png)

1.  7.4

    *Solution.*

    Denote the triangle vertices (*x* [1], *y* [1]), (*x* [2], *y* [2]) and (*x* [3], *y* [3]) by *A* [1], *A* [2] and *A* [3], respectively.

    As is well known (see page 262), the area of an arbitrary triangle can be represented as half of the modulus of the vector product ![ $$\overrightarrow {A_1A_2}\times \overrightarrow {A_1A_3}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq40.png):![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}|\overrightarrow{A_1A_2}\times \overrightarrow{A_1A_3}|= \dfrac{1}{2} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 \\ x_3-x_1 &amp; y_3-y_1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Eque.png)This expression can be rewritten in the equivalent form:![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 &amp; y_1 &amp; 1 \\ x_2 &amp; y_2 &amp; 1 \\ x_3 &amp; y_3 &amp; 1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equf.png)

    Thus, the formula ([7.44](#480021_1_En_7_Chapter.xhtml_Equ44)) is proved. It implies that *the necessary and sufficient condition of the three points belonging to one line is that the respective third-order determinant is equal to zero*.

1.  7.5

    *Solution.*

    Solving the systems of equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x+y+1 &amp; = &amp; 0,\\ x+2y-3 &amp; = &amp; 0;\\ \end{array} \right .\quad \left \{ \begin{array}{rcl} x+y+1 &amp; = &amp; 0,\\ 4x-3y-2 &amp; = &amp; 0;\ \end{array} \right .\quad \left \{ \begin{array}{rcl} x+2y-3 &amp; = &amp; 0,\\ 4x-3y-2 &amp; = &amp; 0,\\ \end{array} \right .\quad \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equg.png)

    we find the coordinates of the vertices of the triangle: (−5, 4), (−1∕7, −6∕7), (13∕11, 10∕11).

    As is shown in Problem [**7.4**](#480021_1_En_7_Chapter.xhtml_Par157) , the area of an arbitrary triangle *A* [1] *A* [2] *A* [3], whose vertices have the coordinates (*x* [1], *y* [1]), (*x* [2], *y* [2]) and (*x* [3], *y* [3]), respectively, is equal to![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} x_1 &amp; y_1 &amp; 1 \\ x_2 &amp; y_2 &amp; 1 \\ x_3 &amp; y_3 &amp; 1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equh.png)In our case,![ $$\displaystyle \begin{aligned} S= \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} -5 &amp; 4 &amp; 1 \\ -1/7 &amp; -6/7 &amp; 1 \\ 13/11 &amp; 10/11 &amp; 1 \end{vmatrix}=\dfrac{1}{2}\mathrm{abs}\left(\dfrac{1156}{77}\right)=\dfrac{578}{77}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equi.png)

    *Note.* See Problem [**7.20**](#480021_1_En_7_Chapter.xhtml_Par180) for a general solution.

1.  7.6

    *Solution.*

    The abscissa and the ordinate of the midpoint of the segment with the endpoints (*x* [1], *y* [1]) and (*x* [2], *y* [2]) are determined by the formulae *x* [*m*] = (*x* [1] + *x* [2])∕2 and *x* [*m*] = (*y* [1] + *y* [2])∕2, respectively.

    Find the midpoints of the sides: (5∕2, −1∕2), (7∕2, 4), (5, 3∕2).

    Then, we apply the formula ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12)) and obtain the following equations of the medians of the triangle *ABC*:![ $$\displaystyle \begin{aligned} x+8y-17=0,\quad 14x+y-53=0,\quad 13x-7y-36=0\. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equj.png)

1.  7.7

    *Solution.*

    The general equation of a straight line through (−3, −20) and (4, 17) has the form 37*x* − 7*y* − 29 = 0.

    We obtain the normal equation of this line. The normalizing multiplier ([7.32](#480021_1_En_7_Chapter.xhtml_Equ32)) is equal to![ $$\displaystyle \begin{aligned} \mu =-\dfrac{1}{\sqrt{37^2+7^2}}\mathrm{sgn}(-29)=\dfrac{1}{\sqrt{1418}}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equk.png)Thus, the equation in normal form is![ $$\displaystyle \begin{aligned} \dfrac{37}{\sqrt{1418}}x-\dfrac{7}{\sqrt{1418}}y-\dfrac{29}{\sqrt{1418}}=0, \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equl.png)and the deviation of the point *T*(1, 7) from the line is equal to![ $$\displaystyle \begin{aligned} \delta = \dfrac{37}{\sqrt{1418}}\cdot 1 - \dfrac{7}{\sqrt{1418}}\cdot 7 - \dfrac{29}{\sqrt{1418}} = -\dfrac{41}{\sqrt{1418}}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equm.png)

    Therefore, the sought distance is equal to ![ $$\dfrac {41}{\sqrt {1418}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq41.png).

1.  7.8

    *Solution.*

    Bring the equation of a line to normal form.

    The normalizing multiplier is equal to![ $$\displaystyle \begin{aligned} \mu =-\dfrac{1}{\sqrt{x_0^2+y_0^2}}\mathrm{sgn}(-2x_0y_0)=\dfrac{1}{\sqrt{x_0^2+y_0^2}}\mathrm{sgn}(x_0y_0), \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equn.png)and, therefore, the equation of a line can be written in the form:![ $$\displaystyle \begin{aligned} \left(\dfrac{x_0}{\sqrt{x_0^2+y_0^2}}x+\dfrac{y_0}{\sqrt{x_0^2+y_0^2}}y-2\dfrac{x_0y_0}{\sqrt{x_0^2+y_0^2}} \right)\mathrm{sgn}(x_0y_0)=0\. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equo.png)Compute the deviation from the origin of coordinates (0, 0):![ $$\displaystyle \begin{aligned} \delta = -2\dfrac{x_0y_0}{\sqrt{x_0^2+y_0^2}}\mathrm{sgn}(x_0y_0). \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equp.png)

    The distance from the origin of coordinates to the line is equal to the absolute value of the deviation: ![ $$\dfrac {2\,\mathrm{abs}(x_0y_0)}{\sqrt {x_0^2+y_0^2}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq42.png).

1.  7.9

    *Solution.*

    The deviation from the point (−4, −4) to the line ![ $$-\dfrac {1}{\sqrt {10}}x-\dfrac {3}{\sqrt {10}}y-\dfrac {10}{\sqrt {10}}=0$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq43.png) is equal to ![ $$\delta = -3\sqrt {\dfrac {2}{5}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq44.png).

    Hence, the distance from the point to this line is equal to ![ $$d=3\sqrt {\dfrac {2}{5}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq45.png); it coincides with the length of the side of the square.

    The area of the square is *S* = *d* ² = 18∕5.

1.  7.10

    *Solution.*

    The system of equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} x/a + y/b &amp; = &amp; 1,\\ x/b + y/a &amp; = &amp; 1,\\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equq.png)

    for *a*, *b* ≠ 0 has the unique solution *x* = *y* = *ab*∕(*a* + *b*).

    Therefore, the lines intersect at the point ![ $$\Big (\dfrac {ab}{a+b},\dfrac {ab}{a+b}\Big )$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq46.png).

1.  7.11

    *Solution.*

    Take the formula ([7.19](#480021_1_En_7_Chapter.xhtml_Equ19)) in order to find the tangent of the angle between the lines specified in the general form. Substitute into it the values *A* [1] = 3, *B* [1] = 5, *A* [2] = −2 and *B* [2] = 1, and we obtain![ $$\displaystyle \begin{aligned} \tan \alpha = \dfrac{A_2B_1-A_1B_2}{A_1A_2+B_1B_2} = 13\. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equr.png)

    Therefore, the angle between the lines is ![ $$\alpha =\arctan 13$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq47.png).

1.  7.12

    *Solution.*

    Consider the system of equations:![ $$\displaystyle \begin{aligned} \left \{ \begin{array}{rcl} \lambda x + 6y &amp; = &amp; 2,\\ 2x + 3y &amp; = &amp; \mu .\\ \end{array} \right . \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equs.png)Using the bordering minor method (see page 64), we find the ranks of the system matrix and the augmented matrix:![ $$\displaystyle \begin{aligned} \mathrm{rk} \begin{bmatrix} \lambda &amp; 6\\ 2 &amp; 3 \end{bmatrix} = \begin{cases} 1,\text{ if }\lambda = 4,\\ 2,\text{ if }\lambda \neq 4; \end{cases} \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equt.png)![ $$\displaystyle \begin{aligned} \mathrm{rk}\, \begin{bmatrix} \lambda &amp; 6 &amp; 2\\ 2 &amp; 3 &amp; \mu \end{bmatrix} = \mathrm{rk}\, \begin{bmatrix} 1 &amp; 6 &amp; 2\\ 0 &amp; 0 &amp; \mu -4 \end{bmatrix}= \begin{cases} 1,\text{ if }\mu = 1,\\ 2,\text{ if }\mu \neq 1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equu.png)Therefore:

    1.  (a)

        at *λ* ≠ 4, *μ* ≠ 1, the system has the unique solution, and the lines intersect exactly at one point;

    2.  (b)

        at *λ* = 4, *μ* = 1, the system has an infinite set of solutions, and the lines coincide;

    3.  (c)

        at *λ* = 4, *μ* ≠ 1, the system has no solution, and the lines are parallel.

1.  7.13

    *Solution.*

    Find the deviation of each line from the origin of coordinates:![ $$\displaystyle \begin{aligned} \delta _1 = -\dfrac{1}{\sqrt{A^2+B^2}}C\mathrm{sgn}(C), \delta _2 = -\dfrac{1}{\sqrt{A^2+B^2}}C'\mathrm{sgn}\big(C'\big). \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equv.png)Then, as is easy to see, the distance *d* between the parallel planes is equal to the absolute value of the difference of the deviations:![ $$\displaystyle \begin{aligned} d &amp;= \mathrm{abs}(\delta _1-\delta _2) = \mathrm{abs} \left( -\dfrac{1}{\sqrt{A^2+B^2}}C\mathrm{sgn}(C)+\dfrac{1}{\sqrt{A^2+B^2}}C'\mathrm{sgn}\big(C'\big) \right)\\&amp;=\dfrac{\mathrm{abs}(C'-C)}{\sqrt{A^2+B^2}}. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equw.png)

1.  7.14*Answer:* the criterion of intersection of *n* lines at one point is the equality of the ranks of the two matrices:![../images/480021_1_En_7_Chapter/480021_1_En_7_Equx_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Equx_HTML.png)

1.  7.15

    *Solution.*

    The equation of the line *L* ^∗ that passes through the point *T*(*x* [0], *y* [0]) has the form *y* − *y* [0] = *k*(*x* − *x* [0]). In this equation, *k* is the unknown slope.

    In order to find the value of *k*, let us use its property: ![ $$k=\tan \alpha ^*$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq48.png), where *α* ^∗ is the angle of inclination of *L* ^∗ relative to the abscissa axis.

    Since *L* ^∗ passes at the angle Δ*α* to the line *L*, then the two options arise: *α* ^∗ = *α* − Δ*α* and *α* ^∗ = *α* +  Δ*α*. Write these equations in the form of a common equality:![ $$\displaystyle \begin{aligned} \alpha ^*=\alpha \pm \Delta \alpha . \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equy.png)By the formulae of tangent of sum and difference of two angles ([B.​13](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ13)) and ([B.​14](https://doi.org/10.1007/978-3-030-61541-3_BM1#Equ14)) on page 412, we have![ $$\displaystyle \begin{aligned} k=\tan (\alpha \pm \Delta \alpha ) = \dfrac{\tan \alpha \pm \tan \Delta \alpha }{1\mp \tan \Delta \alpha \tan \alpha }. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equz.png)We finally obtain the equation of the line *L* ^∗:![ $$\displaystyle \begin{aligned} y-y_0 = \dfrac{\tan \alpha \pm \tan \Delta \alpha }{1\mp \tan \Delta \alpha \tan \alpha }(x-x_0). \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equaa.png)

1.  7.16*Answer:*

    1.  (a)

        ![ $$(A_1x+B_1y+C_1) \begin {vmatrix} A_2 &amp; B_2\\ A_3 &amp; B_3 \end {vmatrix}= (A_2x+B_2y+C_2) \begin {vmatrix} A_3 &amp; B_3\\ A_1 &amp; B_1 \end {vmatrix}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq49.png);

    2.  (b)

        (*A* [1] *x* + *B* [1] *y* + *C* [1])(*A* [2] *A* [3] + *B* [2] *B* [3]) = (*A* [2] *x* + *B* [2] *y* + *C* [2])(*A* [1] *A* [3] + *B* [1] *B* [3]);

    3.  (c)

        ![ $$\dfrac {A_1x+B_1y+C_1}{\sqrt {A_1^2+B_1^2}}=-s\dfrac {A_2x+B_2y+C_2}{\sqrt {A_2^2+B_2^2}}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq50.png),

    where ![ $$ s= \mathrm{sgn} \left ( \begin {vmatrix} A_1 &amp; B_1\\ A_3 &amp; B_3 \end {vmatrix} \begin {vmatrix} A_2 &amp; B_2\\ A_3 &amp; B_3 \end {vmatrix} \right )$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq51.png).

1.  7.17

    *Solution.*

    Denote the intersection points of the line *Ax* + *By* + *C* = 0 with the coordinate axes by *P*(*x* [0], 0) and *Q*(0, *y* [0]), where ![ $$x_0 = -\dfrac {C}{A}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq52.png), ![ $$y_0=-\dfrac {C}{B}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq53.png). The coordinates *x* [0] and *y* [0] in the absolute value are equal to the lengths of the cathetuses of the right triangle *POQ* lying on the axes *Ox* and *Oy*, respectively. The area of this triangle is equal to the half of the product of the cathetuses:![ $$\displaystyle \begin{aligned} S = \dfrac{1}{2}x_0y_0 = \dfrac{1}{2}\left(-\dfrac{C}{A}\right)\left(-\dfrac{C}{B}\right) = \dfrac{C^2}{2AB}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equab.png)

1.  7.18

    *Solution.*

    Write the equation of the line that passes through the point (*x* [0], *y* [0]): *y* − *y* [0] = *k*(*x* − *x* [0]), where *k* < *∞* is the slope.

    The case *k* →*∞* does not require separate consideration, since in that case the line will not intercept the triangle from the quadrantal angle.

    Find the coordinates of the points of intersection of the line with the coordinate axes:

    with the axis *Ox*: *y* = 0, − *y* [0] = *k*(*x* ^∗− *x* [0]), ![ $$x^*=x_0-\dfrac {y_0}{k}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq54.png), where abs(*x* ^∗) is the length of the cathetus lying on the axis *Ox*;

    with the axis *Oy*: *x* = 0, *y* ^∗− *y* [0] = −*kx* [0], *y* ^∗ = *y* [0] − *kx* [0], where abs(*y* ^∗) is the length of the cathetus lying on the axis *Oy*.

    The area of such a triangle is equal to the half of the product of the cathetuses: ![ $$S=\dfrac {1}{2}\mathrm{abs}(x^*y^*)$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq55.png), ![ $$S=\dfrac {1}{2}\big (x_0 - \dfrac {y_0}{k}\big )(y_0-kx_0)=\dfrac {1}{2}\mathrm{abs}\big (\dfrac {(y_0-kx_0)^{2}}{-k}\big )$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq56.png).

    Let us express the variable *k*:

    ![ $$k^{2}x_0^{2}-2k(x_0y_0-S)+y_0^2=0$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq57.png). The solution of this square equation leads to two possible values of *k*:

    ![ $$k_{1,2} = \dfrac {x_0y_0-S\pm \sqrt {S(S-2x_0y_0)}}{x_0^2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq58.png).

    We obtain the sought equation of the line:![ $$\displaystyle \begin{aligned} y-y_0 = \left (\dfrac{x_0y_0-S\pm \sqrt{S(S-2x_0y_0)}}{x_0^2}\right )(x-x_0). \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equac.png)

1.  7.19

    *Solution.*

    As is shown in the previous problem, the area of the triangle *S* depends on the slope of the line *k* as follows: ![ $$S(k)=\dfrac {1}{2}\mathrm{abs}\Big (\dfrac {(y_0-kx_0)^{2}}{-k}\Big )$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq59.png).

    For the points *T*(*x* [0], *y* [0]), whose coordinates *x* [0] and *y* [0] are positive, the equality *k* < 0 is fulfilled, i.e. in this case the line forms an obtuse angle with the axis *Ox*.

    In order to find the minimal value of the function, let us compute the points at which the derivative ![ $$\dfrac {d\,S(k)}{d\,k}=\dfrac {y_0^2-k^2x_0^2}{k^2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq60.png) is equal to zero.

    The condition *k* < 0 is satisfied by the value ![ $$k^*=-\dfrac {y_0}{x_0}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq61.png). The point *k* ^∗ is the minimum point, since the second derivative is ![ $$\dfrac {d^2\,S(k^*)}{d\,k}=-\dfrac {2y_0^2}{(k^*)^3}&gt;0$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq62.png).

    Thus, the least value of the area of the triangle is equal to![ $$\displaystyle \begin{aligned} S_{\text{min}}=S(k^*)=2x_0y_0\. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equad.png)

1.  7.20

    *Solution.*

    Compute the coordinates of the intersection points of the line pairs. Taking into account that the area of the triangle is expressed in the form of a half of the modulus of the vector form of the vectors that from both sides, we obtain![ $$\displaystyle \begin{aligned} S&amp;=\dfrac{\beta _1\gamma _2-\beta _2\gamma _1}{\alpha _1\beta _2-\alpha _2\beta _1} \left( \dfrac{\alpha _2\gamma _3-\alpha _3\gamma _2}{\alpha _3\beta _2-\alpha _2\beta _3}- \dfrac{\alpha _3\gamma _1-\alpha _1\gamma _3}{\alpha _1\beta _3-\alpha _3\beta _1}\right)\\&amp;\quad + \dfrac{\beta _2\gamma _3-\beta _3\gamma _2}{\alpha _2\beta _3-\alpha _3\beta _2} \left( \dfrac{\alpha _3\gamma _1-\alpha _1\gamma _3}{\alpha _1\beta _3-\alpha _3\beta _1}- \dfrac{\alpha _1\gamma _2-\alpha _2\gamma _1}{\alpha _2\beta _1-\alpha _1\beta _2}\right)\\&amp;\quad + \dfrac{\beta _3\gamma _1-\beta _1\gamma _3}{\alpha _3\beta _1-\alpha _1\beta _3} \left( \dfrac{\alpha _1\gamma _2-\alpha _2\gamma _1}{\alpha _2\beta _1-\alpha _1\beta _2}- \dfrac{\alpha _2\gamma _3-\alpha _3\gamma _2}{\alpha _3\beta _2-\alpha _2\beta _3} \right). \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equae.png)Reduce the fractions to a common denominator. After simple but somewhat cumbersome algebraic transformations, we arrive at the formula:![ $$\displaystyle \begin{aligned} S= \dfrac{(\alpha _1(\beta _2\gamma _3-\beta _3\gamma _2)+\alpha _2(\beta _3\gamma _1-\beta _1\gamma _3)+\alpha _3(\beta _1\gamma _2-\beta _2\gamma _1))^2}{(\alpha _1\beta _2-\alpha _2\beta _1)(\alpha _2\beta _3-\alpha _3\beta _2)(\alpha _3\beta _1-\alpha _1\beta _3)}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equaf.png)As is easy to see, the obtained expression can be presented as![ $$\displaystyle \begin{aligned} S=\dfrac{1}{2}\dfrac{\Delta ^2}{\mathrm{abs}(\Delta _1\Delta _2\Delta _3)}, \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equag.png)

    where Δ =  | *α* [1] *β* [1] *γ* [1] *α* [2] *β* [2] *γ* [2] *α* [3] *β* [3] *γ* [3] | , Δ[*i*] are the cofactors of the elements *γ* [*i*], *i* ∈{1, 2, 3}.

1.  7.21

    *Solution.*

    Let us draw a line through the points *T* [1] and *T* [2] (see the formula ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12))). The slope of this line is *k* = 1∕2\. Then, the line *T* [1] *T* [3] has the slope *k′* = 1∕2\. Since *k* = *k′*, then the points *T* [1], *T* [2] and *T* [3] lie on the same line.

1.  7.22

    *Solution.*

    The first method

    Let the equation of the line passing through the three points *T* [1], *T* [2] and *T* [3] have the form *y* = *kx* + *b*. Having substituted the coordinates of each of these points into the equation of the line, we obtain the system of relatively unknown variables *k* and *b*:

    ![ $$ \left \{ \begin {array}{rcl} b &amp; = &amp; 1,\\ ak + b &amp; = &amp; 2,\\ 3k + b &amp; = &amp; a.\\ \end {array} \right . $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq63.png)

    The condition of definiteness of this system (i.e. the uniqueness of its solution) leads to the square equation *a* ² − *a* − 3 = 0.

    Therefore, the points *T* [1], *T* [2] and *T* [3] lie on the same line at the two values of the parameter *a*: ![ $$a_{1}=\dfrac {1}{2}(1+\sqrt {13})$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq64.png) and ![ $$a_{2}=\dfrac {1}{2}(1-\sqrt {13})$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq65.png).

    The second method

    Let us use the consequence of the formula ([7.44](#480021_1_En_7_Chapter.xhtml_Equ44)) from Problem [**7.4**](#480021_1_En_7_Chapter.xhtml_Par157) : the criterion of the three points belonging to one line is that the third-order determinant is equal to zero:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 0 &amp; 1 &amp; 1\\ a &amp; 2 &amp; 1\\ 3 &amp; a &amp; 1 \end{vmatrix} = 0\. \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equah.png)

    The obtained equation has two roots: ![ $$a_{1,2}=\dfrac {1}{2}(1\pm \sqrt {13})$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq66.png).

    *Note.* The necessary and sufficient condition for the three points *T* [1], *T* [2] and *T* [3] to lie on the same line is collinearity of the vectors ![ $$\overrightarrow {T_1T_2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq67.png) and ![ $$\overrightarrow {T_1T_3}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq68.png). In view of this, there exists one more method of solving this problem, which is based on checking whether the vector product ![ $$\overrightarrow {T_1T_2}\times \overrightarrow {T_1T_3}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq69.png) is equal to zero. Of course, different solution methods result in the same answer.

1.  7.23

    *Solution.*

    The slope of the sought line coincides with the slope of the line *BC*. The equation of the line *BC* has the form ![ $$y=\dfrac {1}{2}x+3$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq70.png) (see the formula ([7.12](#480021_1_En_7_Chapter.xhtml_Equ12))). Then, use the formula ([7.10](#480021_1_En_7_Chapter.xhtml_Equ10)) for the line that passes through a given point:![ $$\displaystyle \begin{aligned} y-y_1 = k(x-x_1), \end{aligned} $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equ46.png)(7.46)

    where ![ $$k=\dfrac {1}{2}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq71.png), *x* [1] = 1, *y* [1] = −1.

    Substituting the numeric values, we obtain the equation of the line that passes through the vertex *A* parallel to the side *BC*: *x* − 2*y* − 3 = 0.

1.  7.24

    *Answer:* *x* + *y* − 5 = 0.

1.  7.25

    *Solution.*

    Since the point *N* lies on the ordinate axis, its coordinates are equal to (0, *y*), where *y* is an unknown value. The distance *d* between the points *N* and *N′* is equal to![ $$\displaystyle \begin{aligned} d = \sqrt{(0-(-2))^2+(y-(-5/2))^2}=\sqrt{4+(y+5/2)^2}. \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equai.png)Thus, we obtain the equation relative to the variable *y*:![ $$\displaystyle \begin{aligned} \sqrt{(0-(-2))^2+(y-(-5/2))^2} = 2\sqrt{2}, \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equaj.png)

    which has the solutions *y* [1] = −1∕2 and *y* [2] = −9∕2\. Therefore, the coordinates of the point *N* are equal to (0, −1∕2) or (0, −9∕2).

1.  7.26

    *Solution.*

    By the triangle area formula expressed by the coordinates of its vertices (1, 1), (−2, −3) and (*x*, 0) (see ([7.44](#480021_1_En_7_Chapter.xhtml_Equ44)) on page 290), we obtain *S* = abs(4*x* − 1).

    According to the problem statement, *S* = 6, hence abs(4*x* − 1) = 13∕4.

    Therefore, the coordinates of the vertices of the triangle are equal to (−5∕4, 0) or (7∕4, 0).

1.  7.27

    *Solution.*

    The coordinates of the third vertex are (0, *y*).

    The area of the triangle is equal to![ $$\displaystyle \begin{aligned} S = \dfrac{1}{2}\mathrm{abs} \begin{vmatrix} -2 &amp; 3 &amp; 1 \\ -7 &amp; -1 &amp; 1 \\ 0 &amp; y &amp; 1 \end{vmatrix} = \dfrac{1}{2}\mathrm{abs}(23-5y)=10, \end{aligned}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_Equak.png)

    hence *y* = 13∕5 or *y* = 33∕5.

    The coordinates of the third vertex of the triangle are equal to (0, 13∕5) or (0, 33∕5).

1.  7.28

    *Solution.*

    Let *A*(0, 2), *B*(2, −8). The sought projection of the point is *K*(2, −13).

    The projection of the point is the foot of the perpendicular to the line *AB*. Then, the orthogonality property for the line *AB* and the perpendicular from the point *K*: *k* [1] ⋅ *k* [2] = −1 is fulfilled.

    Write the system of equations relative to the coefficients *k* [1] and *b* [1] for the line *AB*:

    ![ $$ \left \{ \begin {array}{rcl} 2 &amp; = &amp; b_1,\\ 8 &amp; = &amp; 2k_1 + b_1,\\ \end {array} \right . $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq72.png)

    From this system, we obtain that *b* [1] = 2, *k* [1] = −5\. Then, *k* [2] = 1∕5.

    Substitute *k* [2] into the equation of the line for the perpendicular from the point *K*:

    − 13 = 2 ⋅ 1∕5 + *b* [2], hence *b* [2] = −67∕5.

    Compute the coordinates of the point (*x* [0], *y* [0]), at which the lines intersect:

    1∕5*x* [0] − 67∕5 = −5*x* [0] + 2, *x* [0] = 77∕26, *y* [0] = −333∕26.

1.  7.29

    *Solution.*

    Let *A*(1, 2*a*), *B*(2, 3*a*), *K*(*a*, *a*).

    Projection of a point is a foot of a perpendicular to the line *AB*. Then, the equality is fulfilled for the line *AB* and the perpendicular from the point *K*: *k* [1] ⋅ *k* [2] = −1.

    Write the system of equations relative to the coefficients *k* [1] and *b* [1] for the line *AB*:

    ![ $$ \left \{ \begin {array}{rcl} 2a &amp; = &amp; k_1 + b_1,\\ 3a &amp; = &amp; 2k_1 + b_1.\\ \end {array} \right . $$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq73.png)

    From this system, we obtain that *b* [1] = *a*, *k* [1] = *a*. Then, *k* [2] = −1∕*a*.

    Substitute *k* [2] into the equation of the line for the perpendicular from the point *K*:

    *a* = *a*(−1∕*a*) + *b* [2], hence *b* [2] = *a* + 1.

    The coordinate of the projection of the point *K* satisfies the equation:

    *ax* [0] + *a* = −1∕*ax* [0] + *b* [2], *ax* [0] + *a* = −*x* [0]∕*a* + *a* + 1, *x* [0](*a* + 1∕*a*) = 1, ![ $$x_0= \dfrac {a}{a^2+1}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq74.png).

    Let us express the ordinate of the projection: ![ $$y_0 = -\dfrac {1}{a^2+1}+a+1 = a+\dfrac {a}{a^2+1}$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq75.png).

    The sought projection has the coordinates ![ $$\left (\dfrac {a}{a^2+1}, a+\dfrac {a}{a^2+1}\right )$$ ](images/480021_1_En_7_Chapter/480021_1_En_7_Chapter_TeX_IEq76.png).

1.  7.30

    *Solution.*

    The suggested solution generally repeats the approach discussed in Example [7.5](#480021_1_En_7_Chapter.xhtml_FPar5). Note that in order to study the full set of possible cases of mutual arrangement of the segment endpoints and the coordinate axes, the integer variable neighbor is additionally used. It plays an important role for the location of the segment illustrated in Fig. [7.8](#480021_1_En_7_Chapter.xhtml_Fig8). Here, one of the segment endpoints, namely *P* [2], is located on the coordinate axis, and into the variable neighbor will be written the number of the quadrant where the segment points from the small neighborhood *P* [2] lie.![../images/480021_1_En_7_Chapter/480021_1_En_7_Fig8_HTML.png](images/480021_1_En_7_Chapter/480021_1_En_7_Fig8_HTML.png)

    Fig. 7.8

    To Problem [**7.30**](#480021_1_En_7_Chapter.xhtml_Par191) . The segment *P* [1] *P* [2] lies in the second and third quadrants, get_quadrant( p1)  = 3, get_quadrant( p2)  = 0, neighbor = 2

    After performing all checks, into the answer will be written the numbers of the quadrants within which the segment points fall.

    class Point:    def __init__(self, x, y):        self.x = x        self.y = ydef get_quadrant(p):    if p.x > 0 and p.y > 0:        return 1    elif p.x < 0 and p.y > 0:        return 2    elif p.x < 0 and p.y < 0:        return 3    elif p.x > 0 and p.y < 0:        return 4    else:        return 0def get_quadrants_general(p1, p2):    p1_quad = get_quadrant(p1)    p2_quad = get_quadrant(p2)    is_adjacent = abs(p1_quad - p2_quad) % 2 == 1    if p1_quad == 0 and p2_quad == 0:        mid = Point((p1.x + p2.x) / 2, (p1.y + p2.y) / 2)        mid_quad = get_quadrant(mid)        return [] if mid_quad == 0 else [mid_quad]    elif p1_quad == 0:        if p1.x ∗ p2.x < 0:            neighbour = 3 - p2_quad \                if p2_quad <= 2 else 7 - p2_quad            return [p2_quad, neighbour]        if p1.y ∗ p2.y < 0:            neighbour = 5 - p2_quad            return [p2_quad, neighbour]        return [p2_quad]    elif p2_quad == 0:        if p1.x ∗ p2.x < 0:            neighbour = 3 - p1_quad if p1_quad <= 2 \                else 7 - p1_quad            return [p1_quad, neighbour]        if p1.y ∗ p2.y < 0:            neighbour = 7 - p1_quad            return [p1_quad, neighbour]        return [p1_quad]    elif is_adjacent:        return [p1_quad, p2_quad]    elif p1_quad == p2_quad:        return [p1_quad]    else:        b = (p1.y ∗ p2.x - p1.x ∗ p2.y) \            / (p2.x - p1.x)        if b == 0:            return [p1_quad, p2_quad]        elif p1_quad == 1 or p2_quad == 3:            quadrant = 2 if b > 0 else 4            return [p1_quad, p2_quad, quadrant]        else:            quadrant = 1 if b > 0 else 3            return [p1_quad, p2_quad, quadrant]

Footnotes[1](#480021_1_En_7_Chapter.xhtml_Fn1_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_8](https://doi.org/10.1007/978-3-030-61541-3_8)

# 8. Equation of a Plane in Space

Sergei Kurgalin^([1](#480021_1_En_8_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_8_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 8.1 Equation of a Plane That Is Orthogonal to the Specified Vector and Passes Through the Specified Point

Assume that it is known that the plane *π* is orthogonal to the vector ***n*** = (*A*, *B*, *C*) and passes through the point *T* [0](*x* [0], *y* [0], *z* [0]). Take an arbitrary point *T*(*x*, *y*, *z*) on the plane *π*. The vector ![ $$\overrightarrow {T_0T}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq2.png) belongs to the plane *π*. From the condition of orthogonality of the vector ***n*** of the plane *π* follows that the vector![ $$\displaystyle \begin{aligned} \overrightarrow{T_0T}=(x-x_0,y-y_0,z-z_0) \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ1.png)(8.1)is orthogonal to the vector ***n***.Relying on the property of the scalar product of orthogonal vectors, we can write![ $$\displaystyle \begin{aligned} \boldsymbol{n} \cdot \overrightarrow{T_0T} = 0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ2.png)(8.2)This equation is called the **vector equation of a plane** [[8](#480021_1_En_8_Chapter.xhtml_CR8)].Rewritten in coordinate form![ $$\displaystyle \begin{aligned} A(x-x_0)+B(y-y_0)+C(z-z_0) = 0,{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ3.png)(8.3)this equation is called the **equation of a plane that is orthogonal to the vector** ***n*** = (*A*, *B*, *C*) **and passes through the point** *T* [0](*x* [0], *y* [0], *z* [0]).

## 8.2 General Equation of a Plane

Equation of the first degree![ $$\displaystyle \begin{aligned} Ax+By+Cz+D=0, {} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ4.png)(8.4)in which *A*, *B*, *C* and *D* are arbitrary real constants such that out of the coefficients *A*, *B* and *C* at least one is other than zero, is referred to as the **general equation of a plane** .

A general equation ([8.4](#480021_1_En_8_Chapter.xhtml_Equ4)) is referred to as **complete** if all its coefficients are other than zero. If at least one of the mentioned coefficients is equal to zero, the equation is referred to as **incomplete** .

Consider the possible types of incomplete equations.

1.  (1)

    If *D* = 0, then the equation *Ax* + *By* + *Cz* = 0 determines the plane that passes through the origin of coordinates.

2.  (2)

    If *A* = 0, then the equation *By* + *Cz* + *D* = 0 determines the plane parallel to the axis *Ox*, since the normal vector of this plane ***n*** = (0, *B*, *C*) is perpendicular to the axis *Ox*.

3.  (3)

    If *B* = 0, then the equation *Ax* + *Cz* + *D* = 0 determines the plane, parallel to the axis *Oy*, since its normal vector ***n*** = (*A*, 0, *C*) is perpendicular to the axis *Oy*.

4.  (4)

    If *C* = 0, then the equation *Ax* + *By* + *D* = 0 determines the plane parallel to the axis *Oz*, since for this axis perpendicular is the normal vector with the coordinates (*A*, *B*, 0).

5.  (5)

    If *A* = *B* = 0, then the equation *Cz* + *D* = 0 determines the plane parallel to the coordinate plane *xOy*.

6.  (6)

    If *A* = 0 and *C* = 0, then the equation *By* + *D* = 0 determines the plane, parallel to the coordinate plane *xOz*.

7.  (7)

    If *B* = 0 and *C* = 0, then the equation *Ax* + *D* = 0 determines the plane, parallel to the coordinate plane *yOz*.

8.  (8)

    If *A* = 0, *B* = 0 and *D* = 0, then the equation of the plane *Cz* = 0 determines the coordinate plane *xOy*.

9.  (9)

    If *A* = 0, *C* = 0 and *D* = 0, then the equation of the plane *By* = 0 determines the coordinate plane *xOz*.

10.  (10)

    If *B* = 0, *C* = 0 and *D* = 0, then the equation of the plane *Ax* = 0 determines the coordinate plane *yOz*.

## 8.3 Intercept Form of the Equation of a Plane

Consider the general equation of the plane *Ax* + *By* + *Cz* + *D* = 0.

Assume that all the coefficients *A*, *B*, *C* and *D* are other than zero. Then this equation can be written in the form:![ $$\displaystyle \begin{aligned} \dfrac{x}{(-D/A)}+\dfrac{y}{(-D/B)}+\dfrac{z}{(-D/C)}=1.{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ5.png)(8.5)Let us introduce the notations: ![ $$a=-\dfrac {D}{A}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq3.png), ![ $$b=-\dfrac {D}{B}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq4.png), ![ $$c=-\dfrac {D}{C}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq5.png). Then Eq. ([8.5](#480021_1_En_8_Chapter.xhtml_Equ5)) will be reduced to the following form:![ $$\displaystyle \begin{aligned} \dfrac{x}{a}+\dfrac{y}{b}+\dfrac{z}{c}=1.{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ6.png)(8.6)This is the **intercept form of the equation of a plane** .In Eq. ([8.6](#480021_1_En_8_Chapter.xhtml_Equ6)) the numbers *a*, *b* and *c* have simple geometric meaning: they are equal in absolute value to the lengths of the segments (intercepts) that the plane intercepts on the coordinate axes *Ox*, *Oy* and *Oz*, respectively (see Fig. [8.1](#480021_1_En_8_Chapter.xhtml_Fig1)). The plane passes through the points (*a*, 0, 0), (0, *b*, 0), (0, 0, *c*).![../images/480021_1_En_8_Chapter/480021_1_En_8_Fig1_HTML.png](images/480021_1_En_8_Chapter/480021_1_En_8_Fig1_HTML.png)

Fig. 8.1

The intercepts that are intercepted by the plane on the coordinate axes

## 8.4 Normal Equation of a Plane

Consider the plane shown in Fig. [8.2](#480021_1_En_8_Chapter.xhtml_Fig2).![../images/480021_1_En_8_Chapter/480021_1_En_8_Fig2_HTML.png](images/480021_1_En_8_Chapter/480021_1_En_8_Fig2_HTML.png)

Fig. 8.2

To the derivation of the normal equation of a plane

Assume that *p* is the length of the vector ![ $$\overrightarrow {OP}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq6.png); *α*, *β*, *γ* are the angles between the unit vector ***n*** and the coordinate axes; *Q* is the arbitrary point on the plane with the coordinates (*x*, *y*, *z*).

It is obvious that the projection of the vector ![ $$\overrightarrow {OQ}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq7.png) on the direction ***n*** is equal to *p*:![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OQ}=p, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ7.png)(8.7)![ $$\displaystyle \begin{aligned} \mathrm{Pr}_{\boldsymbol{n}}\,\overrightarrow{OQ}=\dfrac{\overrightarrow{OQ}\cdot \boldsymbol{n}}{|\boldsymbol{n}|},\quad |\boldsymbol{n}|=1\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ8.png)(8.8)Therefore![ $$\displaystyle \begin{aligned} \overrightarrow{OQ}\cdot \boldsymbol{n}=x\cos\alpha + y\cos\beta + z\cos\gamma = p. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ9.png)(8.9)We have obtained the **normal equation of a plane** . The variables ![ $$\cos \alpha $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq8.png), ![ $$\cos \beta $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq9.png), ![ $$\cos \gamma $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq10.png) are called the **direction cosines**   of the vector ***n***.Take the general equation of a plane![ $$\displaystyle \begin{aligned} Ax+By+Cz+D=0,{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ10.png)(8.10)where *D* ≠ 0.The normalizing factor is calculated by the formula:![ $$\displaystyle \begin{aligned} \mu = -\dfrac{1}{\sqrt{A^2+B^2+C^2}}\mathrm{sgn}(D){} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ11.png)(8.11)(cf. the formula ([7.​32](#480021_1_En_7_Chapter.xhtml_Equ32))).If we multiply ([8.10](#480021_1_En_8_Chapter.xhtml_Equ10)) by the normalizing factor *μ*, then as a result we obtain the normal equation of the plane:![ $$\displaystyle \begin{aligned} \mu (Ax+By+Cz+D)=0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ12.png)(8.12)Note

If the condition *D* = 0 is met, then the plane passes through the origin of coordinates, and the normalizing factor can be taken with an arbitrary sign: ![ $$\mu =\pm \dfrac {1}{\sqrt {A^2+B^2+C^2}}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq11.png).

## 8.5 Equation of a Plane That Passes Through the Specified Point Parallel to the Two Specified Vectors

Let the plane *π* be parallel to the vectors ***a*** [1] = (*k* [1], *l* [1], *m* [1]) and ***a*** [2] = (*k* [2], *l* [2], *m* [2]) and pass through the point *T* [0](*x* [0], *y* [0], *z* [0]). Further, let *T*(*x*, *y*, *z*) be an arbitrary point on the plane. Then the vectors ***a*** [1], ***a*** [2] and ![ $$\overrightarrow {T_0T}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq12.png) are **coplanar**  . Therefore,![ $$\displaystyle \begin{aligned} (\overrightarrow{T_0T}\times \boldsymbol{a}_1)\cdot \boldsymbol{a}_2=0, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ13.png)(8.13)![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-x_0 &amp; y-y_0 &amp; z-z_0\\ k_1 &amp; l_1 &amp; m_1\\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix}=0 \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ14.png)(8.14)or![ $$\displaystyle \begin{aligned} (x-x_0) \begin{vmatrix} l_1 &amp; m_1\\ l_2 &amp; m_2 \end{vmatrix}- (y-y_0) \begin{vmatrix} k_1 &amp; m_1\\ k_2 &amp; m_2 \end{vmatrix}+ (z-z_0) \begin{vmatrix} k_1 &amp; l_1\\ k_2 &amp; l_2 \end{vmatrix}=0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ15.png)(8.15)

After expanding the second order determinants and introducing the appropriate notation, we obtain the general equation of the plane.

## 8.6 Equation of the Plane That Passes Through the Three Specified Points

Given are the following points: *T* [1](*x* [1], *y* [1], *z* [1]), *T* [2](*x* [2], *y* [2], *z* [2]) and *T* [3](*x* [3], *y* [3], *z* [3]). Take an arbitrary point *T*(*x*, *y*, *z*) and construct the vectors ![ $$\overrightarrow {T_1T}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq13.png), ![ $$\overrightarrow {T_1T_2}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq14.png) and ![ $$\overrightarrow {T_1T_3}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq15.png). They are coplanar, therefore![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-x_1 &amp; y-y_1 &amp; z-z_1 \\ x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1 \\ x_3-x_1 &amp; y_3-y_1 &amp; z_3-z_1 \\ \end{vmatrix}=0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ16.png)(8.16)

The obtained equation is the **equation of a plane that passes through the three specified points** .

## 8.7 Angle Between Two Planes

Consider the planes specified by the equations:![ $$\displaystyle \begin{aligned} A_1x+B_1y+C_1z+D_1=0, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ17.png)(8.17)![ $$\displaystyle \begin{aligned} A_2x+B_2y+C_2z+D_2=0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ18.png)(8.18)For the given planes, construct the normal vectors ***n*** [1] = (*A* [1], *B* [1], *C* [1]) and ***n*** [2] = (*A* [2], *B* [2], *C* [2]). Therefore, the angle  *ω* between the planes will be determined from the relation:![ $$\displaystyle \begin{aligned} \cos\omega= \dfrac{\boldsymbol{n}_1\cdot\boldsymbol{n}_2}{|\boldsymbol{n}_1||\boldsymbol{n}_2|}= \dfrac{A_1A_2+B_1B_2+C_1C_2}{\sqrt{A_1^2+B_1^2+C_1^2}\sqrt{A_2^2+B_2^2+C_2^2}}. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ19.png)(8.19)If ***n*** [1] ⋅***n*** [2] = 0, then the vectors ***n*** [1] and ***n*** [2] are orthogonal. Hence,![ $$\displaystyle \begin{aligned} A_1A_2+B_1B_2+C_1C_2=0 \mbox{ is the }\mathbf{condition} \ \mathbf{of} \ \mathbf{orthogonality} \ \mathbf{of} \ \mathbf{planes}. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ20.png)(8.20)

But if the equalities ![ $$\dfrac {A_1}{A_2}=\dfrac {B_1}{B_2}=\dfrac {C_1}{C_2}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq16.png) are valid, then the vectors ***n*** [1] and ***n*** [2] are collinear, and this will be the **condition of parallelism of planes**  .

## 8.8 Distance from a Point to a Plane

The concept of **deviation of the point** *T* [0](*x* [0], *y* [0], *z* [0]) **from the plane** *Ax* + *By* + *Cz* + *D* = 0 is introduced similarly to the relation ([7.​37](#480021_1_En_7_Chapter.xhtml_Equ37)):![ $$\displaystyle \begin{aligned} \delta = -\mathrm{sgn}(D)\dfrac{Ax_0+By_0+Cz_0+D}{\sqrt{A^2+B^2+C^2}}. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ21.png)(8.21)

**The distance** *d* **from the point** *T* [0] **to the plane** is determined as the absolute value of the deviation *d* = abs(*δ*).

If the plane is specified in the normal form, then the distance *d* is determined as![ $$\displaystyle \begin{aligned} d=\mathrm{abs}(\cos\alpha \cdot x_0+\cos\beta \cdot y_0+\cos\gamma \cdot z_0-p),{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ22.png)(8.22)where ![ $$\cos \alpha $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq17.png), ![ $$\cos \beta $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq18.png), ![ $$\cos \gamma $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq19.png) are the direction cosines.

## 8.9 Pencil of Planes

Assume that two planes are specified by the equations:![ $$\displaystyle \begin{aligned} \begin{cases} A_1x+B_1y+C_1z+D_1=0,\\ A_2x+B_2y+C_2z+D_2=0\. \end{cases}{} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ23.png)(8.23)If these planes are neither parallel nor coincide, then they intersect on some straight line.It is obvious that for any real constants *λ* and *μ*, the plane determined by the equation![ $$\displaystyle \begin{aligned} \lambda(A_1x+B_1y+C_1z+D_1)+\mu (A_2x+B_2y+C_2z+D_2)=0 {} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ24.png)(8.24)will also pass through this line, because all the points governed by Eqs. ([8.23](#480021_1_En_8_Chapter.xhtml_Equ23)) satisfy Eq. ([8.24](#480021_1_En_8_Chapter.xhtml_Equ24)) as well. The same equation specifies all the planes that pass through a common line.

A collection of planes passing through the same straight line is called the **pencil of planes** .

Example 8.1

Find the equation of the plane that passes through the point *T*(4, −1, 2) and a straight line that is the intersection of the planes *x* + 3*y* − *z* − 5 = 0 and − 2*x* + *y* + *z* + 4 = 0.

SolutionWrite the equation of the pencil of planes and fit *λ* and *μ* so that the required plane passes through the point *T*:![ $$\displaystyle \begin{aligned} \lambda (x+3y-z-5)+\mu (-2x+y+z+4)=0, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ25.png)(8.25)![ $$\displaystyle \begin{aligned} \lambda (4+3\cdot(-1)-2-5)+\mu (-2\cdot 4+(-1)+2+4)=0, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ26.png)(8.26)![ $$\displaystyle \begin{aligned} -6\lambda - 3\mu = 0, \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ27.png)(8.27)![ $$\displaystyle \begin{aligned} 2\lambda + \mu = 0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ28.png)(8.28)For example, take the values *λ* = 1 and *μ* = −2\. In this case, we obtain the answer:![ $$\displaystyle \begin{aligned} (x+3y-z-5)+(-2)(-2x+y+z+4) = 0, \text{ or } \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ29.png)(8.29)![ $$\displaystyle \begin{aligned} 5x+y-3z-13 = 0\. \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ30.png)(8.30)![ $$\square $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq20.png)Review Questions

1.  1.

    Write the equation of a plane orthogonal to a specified vector and passing through a specified point.

2.  2.

    Define the general equation of a plane?

3.  3.

    Write the intercept form of the equation of a plane.

4.  4.

    For solution of what problem is it convenient to use the normal form of the equation of a plane?

5.  5.

    How are the directing cosines of the vector ***a*** computed?

6.  6.

    Write the equation of a plane that passes through a specified point parallel to two specified vectors.

7.  7.

    Write the equation of a plan that passes through three specified points.

8.  8.

    How is the angle between two planes computed?

9.  9.

    Define the deviation of an arbitrary point from a given plane.

10.  10.

    What is pencil of planes?

Problems

1.  8.1.

    Set up the equation of the plane that passes through the origin of coordinates, if it has the normal vector ***n*** = (1, 2, −3).

2.  8.2.

    Set up the equation of the plane that passes through the point *T*(−1, 0, 2) and has the normal vector ***n*** = (−3, −2, 0).

3.  8.3.

    Find the equation of the plane that passes through the points *T* [1](2, −1, 0) and *T* [2](−5, 1, 1) parallel to the vector ***a*** = (0, −1, −7).

4.  8.4.

    Find the equation of the plane that passes through the point *T* [0](2, −1, 0) parallel to the vectors ***a*** [1] = (3, 5, −8) and ***a*** [2] = (4, 6, −7).

5.  8.5.

    Find the equation of the plane that passes through the point *T* [0](1∕2, 1∕2, 1∕2) parallel to the vectors ***a*** [1] = (0, 1, −1) and ***a*** [2] = (1, 1, 10).

6.  8.6.

    Find the lengths of the segments intercepted by the plane 3*x* + 4*y* + 5*z* − 12 = 0 on the coordinate axes.

7.  8.7.

    What is the distance from the point *A*(1, 2, 9) to the plane *x* + *y* − 2*z* − 17 = 0?

8.  8.8.

    Does the plane − 2*x* + 2*y* − *z* − 1 = 0 intersect the segment *P* [1] *P* [2], if the segment endpoint coordinates are as follows: *P* [1](−5, −5, −5), *P* [2](8, 8, 8)?

9.  8.9.

    Compute the distance between the parallel planes specified by the equations *Ax* + *By* + *Cz* + *D* = 0 and *Ax* + *By* + *Cz* + *D′* = 0, where *D* ≠ *D′*.

10.  ∗8.10.

    On what condition do the three planes *A* [1] *x* + *B* [1] *y* + *C* [1] *z* + *D* [1] = 0, *A* [2] *x* + *B* [2] *y* + *C* [2] *z* + *D* [2] = 0 and *A* [3] *x* + *B* [3] *y* + *C* [3] *z* + *D* [3] = 0 intersect exactly at one point? Find the coordinates of this point.

11.  8.11.

    Find the volume of a tetrahedron intercepted by the plane *Ax* + *By* + *Cz* + *D* = 0 from the quadrantal angle.

12.  8.12.

    On the axis *Oz* find the points equidistant from the two planes *x* − *y* + *z* − 10 = 0 and *x* + *y* − *z* + 8 = 0.

13.  ∗8.13.

    Compute the volume of a tetrahedron whose vertices are located at the points with the coordinates (*x* [1], *y* [1], *z* [1]), (*x* [2], *y* [2], *z* [2]), (*x* [3], *y* [3], *z* [3]) and (*x* [4], *y* [4], *z* [4]).

Answers and Solutions

1.  8.1

    *Solution.*

    Use the formula ([8.3](#480021_1_En_8_Chapter.xhtml_Equ3)) that expresses the equation of the plane that passes through the point *A* [0](*x* [0], *y* [0], *z* [0]) perpendicular to the vector ***n*** = (*n* [1], *n* [2], *n* [3]):![ $$\displaystyle \begin{aligned} n_1(x-x_0)+n_2(y-y_0)+n_3(z-z_0)=0.\end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equa.png)

    Substitute the coordinates of the point *O*(0, 0, 0): (*x* − 0) + 2(*y* − 0) − 3(*z* − 0) = 0\. Hence, the equation of the sought plane has the form *x* + 2*y* − 3*z* = 0.

1.  8.2

    *Solution.*

    Substitute into the formula ([8.3](#480021_1_En_8_Chapter.xhtml_Equ3)) the coordinates of the point *T*(−1, 0, 2) and the vector ***n*** = (−3, −2, 0); we obtain the equation of the plane:![ $$\displaystyle \begin{aligned} (-3)(x-(-1))+(-2)(y-0)+0(z-2)=0,\end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equb.png)or![ $$\displaystyle \begin{aligned} 3x+2y+3=0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equc.png)

1.  8.3

    *Solution.*

    Select an arbitrary point *T*(*x*, *y*, *z*) on the sought plane. According to the problem statement, the vectors ![ $$\overrightarrow {T_1T}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq21.png), ![ $$\overrightarrow {T_1T_2}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq22.png) and ***a*** are coplanar, therefore, their scalar triple product is equal to zero:![ $$\displaystyle \begin{aligned} (\overrightarrow{T_1T},\overrightarrow{T_1T_2},\boldsymbol{a}) = 0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equd.png)Use the formula ([6.​33](#480021_1_En_6_Chapter.xhtml_Equ34)):![ $$\displaystyle \begin{aligned} (\overrightarrow{T_1T},\overrightarrow{T_1T_2},\boldsymbol{a})= \begin{vmatrix} x-2 &amp; y+1 &amp; z \\ -7 &amp; 2 &amp; 1 \\ 0 &amp; -1 &amp; 7 \end{vmatrix} = -13x - 49y + 7z - 23 = 0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Eque.png)

    Then, the equation of the plane that passes through the points *T* [1] and *T* [2] parallel to the vector ***a*** can be presented in the form 13*x* + 49*y* − 7*z* + 23 = 0.

1.  8.4

    *Solution.*

    Consider an arbitrary point *T*(*x*, *y*, *z*) on the sought plane. The scalar triple product of ![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T})$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq23.png) is equal to zero because of coplanarity of these three vectors.

    Having computed the scalar triple product, we obtain![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_0T})= \begin{vmatrix} 3 &amp; 5 &amp; -8\\ 4 &amp; 6 &amp; -7\\ x-2 &amp; y+1 &amp; z \end{vmatrix} = 13x-11y-2z-37 = 0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equf.png)

    Hence, the equation of the plane that passes through the point *T* [0] parallel to the vectors ***a*** [1] and ***a*** [2] can be presented in the form 13*x* − 11*y* − 2*z* − 37 = 0.

1.  8.5

    *Solution.*

    Using an auxiliary point *T* with the coordinates *T*(*x*, *y*, *z*), similarly to the solution of the previous problem, we obtain![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_0T})=0, \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equg.png)![ $$\displaystyle \begin{aligned} \begin{vmatrix} 0 &amp; 1 &amp; -1 \\ 1 &amp; 1 &amp; 10 \\ x-\dfrac{1}{2} &amp; y-\dfrac{1}{2} &amp; z-\dfrac{1}{2} \end{vmatrix} =11x-y-z-\frac{9}{2}=0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equh.png)

    As a result, the equation of the plane that passes through the point *T* [0] parallel to the vectors ***a*** [1] and ***a*** [2] has the form 22*x* − 2*y* − 2*z* − 9 = 0.

1.  8.6

    *Solution.*

    Assume that the general equation of the plane *Ax* + *By* + *Cz* + *D* = 0 is specified, and *D* ≠ 0\. Pass on to the intercept form of the equation of a plane, dividing both sides of the equation by − *D*:![ $$\displaystyle \begin{aligned} -\dfrac{A}{D}x-\dfrac{B}{D}y-\dfrac{C}{D}z = 1\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equi.png)

    The variables ![ $$a=-\dfrac {D}{A}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq24.png), ![ $$b=-\dfrac {D}{B}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq25.png) and ![ $$c=-\dfrac {D}{C}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq26.png) are modulo equal to the lengths of the segments intercepted by the plane on the coordinate axes *Ox*, *Oy* and *Oz*, respectively (see the formula ([8.6](#480021_1_En_8_Chapter.xhtml_Equ6))).

    Having substituted the values of the coefficients *A* = 3, *B* = 4, *C* = 5, *D* = −12, we obtain *a* = 4, *b* = 3, ![ $$c=\dfrac {12}{5}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq27.png).

1.  8.7

    *Solution.*

    Write the equation of a plane in normal form:![ $$\displaystyle \begin{aligned} \dfrac{1}{\sqrt{1^2 + 1^2 + (-2)^2}}(x+y-2z-17)=\dfrac{1}{\sqrt6}(x+y-2z-17)=0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equj.png)Substitute the coordinates of the point from the problem statement into the normal equation and find the distance from this point to the plane:![ $$\displaystyle \begin{aligned} d=\mathrm{abs}\,\left(\dfrac{1}{\sqrt{6}}(1+2-18-17)\right)=\dfrac{32}{\sqrt{6}}. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equk.png)

1.  8.8

    *Solution.*

    The plane divides the space into two parts: − 2*x* + 2*y* − *z* − 1 > 0 and − 2*x* + 2*y* − *z* − 1 < 0\. If two endpoints of the segment are located in different parts of the space, then it is obvious that the segment intersects the plane. Substitute the coordinates of the points from the problem statement:![ $$\displaystyle \begin{aligned} -2\cdot(-5)+2\cdot(-5)-(-5)-1 = 4 &gt; 0, \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equl.png)![ $$\displaystyle \begin{aligned} -2\cdot 8 + 2\cdot 8 - 8 - 1 = -9 &lt; 0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equm.png)

    Therefore, the points *P* [1] and *P* [2] are situated on the opposite sides of the plane, and the segment *P* [1] *P* [2] intersects the plane − 2*x* + 2*y* − *z* − 1 = 0.

1.  8.9

    *Solution.*

    Find the deviation of each plane from the origin of coordinates:![ $$\displaystyle \begin{aligned} \delta_1 = -\dfrac{1}{\sqrt{A^2+B^2+C^2}}D\mathrm{sgn}(D),\quad \delta_2 = -\dfrac{1}{\sqrt{A^2+B^2+C^2}}D'\mathrm{sgn}(D'). \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equn.png)Then the distance *d* between the parallel planes is equal to the absolute value of the difference of these deviations:![ $$\displaystyle \begin{aligned} \begin{array}{rcl} d &amp;\displaystyle =&amp;\displaystyle \mathrm{abs}(\delta_1-\delta_2) \\ &amp;\displaystyle = &amp;\displaystyle \mathrm{abs}\Big(-\dfrac{1}{\sqrt{A^2+B^2+C^2}}D\mathrm{sgn}(D)+\dfrac{1}{\sqrt{A^2+B^2+C^2}}D'\mathrm{sgn}(D')\Big) \\ &amp;\displaystyle = &amp;\displaystyle \dfrac{\mathrm{abs}(D'-D)}{\sqrt{A^2+B^2+C^2}}. \end{array} \end{aligned} $$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equ31.png)

1.  8.10

    *Answer:*

    The condition of three planes intersecting at one point is that the determinant is other than zero:![ $$\displaystyle \begin{aligned} \Delta_1 = \begin{vmatrix} A_1 &amp; B_1 &amp; C_1\\ A_2 &amp; B_2 &amp; C_2\\ A_3 &amp; B_3 &amp; C_3 \end{vmatrix}\neq 0\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equo.png)The coordinates (*x* [*P*], *y* [*P*], *z* [*P*]) of the intersection point of these planes are![ $$\displaystyle \begin{aligned} x_P = -\dfrac{1}{\Delta} \begin{vmatrix} D_1 &amp; B_1 &amp; C_1\\ D_2 &amp; B_2 &amp; C_2\\ D_3 &amp; B_3 &amp; C_3 \end{vmatrix},\quad y_P = -\dfrac{1}{\Delta} \begin{vmatrix} A_1 &amp; D_1 &amp; C_1\\ A_2 &amp; D_2 &amp; C_2\\ A_3 &amp; D_3 &amp; C_3 \end{vmatrix},\quad z_P = -\dfrac{1}{\Delta} \begin{vmatrix} A_1 &amp; B_1 &amp; D_1\\ A_2 &amp; B_2 &amp; D_2\\ A_3 &amp; B_3 &amp; D_3 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equp.png)

    Note that if Δ = 0 and at least one second order minor of the matrix ![ $$\begin {bmatrix}A_1 &amp; B_1 &amp; C_1\\ A_2 &amp; B_2 &amp; C_2\\ A_3 &amp; B_3 &amp; C_3 \end {bmatrix}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq28.png) is other than zero, then all planes are parallel to the same line. But if all the second order minors are zeroes, then the planes have the common line.

1.  8.11

    *Solution.*

    Pass on to the intercept form of the equation of a plane:![ $$\displaystyle \begin{aligned} \begin{array}{l} -\dfrac{A}{D}x-\dfrac{B}{D}y-\dfrac{C}{D}z=1,\\ {} -\dfrac{D}{A}=a,\;\;-\dfrac{D}{B}=b,\;\;-\dfrac{D}{C}=c, \end{array} \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equq.png)where *a*, *b* and *c* are modulo equal to the lengths of the segments intercepted on the coordinate axes by the plane and coinciding with the edges of the tetrahedron. The volume of the tetrahedron *V* [tetr] and the volume of the parallelepiped *V* [par] are bound as follows:![ $$\displaystyle \begin{aligned} V_{\text{tetr}}=\dfrac{1}{6}V_{\text{par}},\text{ where }V_{\text{par}}=\mathrm{abs}(abc). \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equr.png)Substitute the values of *a*, *b* and *c*:![ $$\displaystyle \begin{aligned} V_{\text{tetr}}=\dfrac{1}{6}\mathrm{abs}\left(\dfrac{D^3}{A B C}\right). \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equs.png)

1.  8.12

    *Solution.*

    Find the normal equations of the planes:![ $$\displaystyle \begin{aligned} \begin{array}{lcr} \dfrac{1}{\sqrt{3}}(x-y+z-10) &amp; = &amp; 0,\\ -\dfrac{1}{\sqrt{3}}(x+y-z+8) &amp; = &amp; 0\. \end{array} \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equt.png)The coordinates of the point located on the axis *Oz* are (0, 0, *z* [0]), where ![ $$z_0\in \mathbb {R}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq29.png). In order to find the distance from this point to the plane, substitute the coordinates into Eqs. ([8.22](#480021_1_En_8_Chapter.xhtml_Equ22)):![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{lcr} \dfrac{\mathrm{abs}(z_0-10)}{\sqrt{3}} &amp; = &amp; d_1,\\ \dfrac{\mathrm{abs}(-z_0+8)}{\sqrt{3}} &amp; = &amp; d_2\. \end{array} \right. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equu.png)Equate the distances:![ $$\displaystyle \begin{aligned} \mathrm{abs}(z_0-10)=\mathrm{abs}(-z_0+8) \Rightarrow z_0=9\. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equv.png)

    So, the problem statement is satisfied by a point with the coordinates (0, 0, 9).

1.  8.13

    *Solution.*

    Denote the vertices of the tetrahedron (*x* [*i*], *y* [*i*], *z* [*i*]) by *A* [*i*], respectively (*i* = 1, 2, 3, 4). The volume of the tetrahedron is one sixth part of the absolute value of the scalar triple product ![ $$(\overrightarrow {A_1A_2},\overrightarrow {A_1A_3},\overrightarrow {A_1A_4})$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_IEq30.png):![ $$\displaystyle \begin{aligned} V= \dfrac{1}{6}\mathrm{abs} (\overrightarrow{A_1A_2},\overrightarrow{A_1A_3},\overrightarrow{A_1A_4})= \dfrac{1}{6}\mathrm{abs} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1 \\ x_3-x_1 &amp; y_3-y_1 &amp; z_3-z_1 \\ x_4-x_1 &amp; y_4-y_1 &amp; z_4-z_1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equw.png)Note that this expression can be rewritten in equivalent form:![ $$\displaystyle \begin{aligned} V= \dfrac{1}{6}\mathrm{abs} \begin{vmatrix} x_1 &amp; y_1 &amp; z_1 &amp; 1 \\ x_2 &amp; y_2 &amp; z_2 &amp; 1 \\ x_3 &amp; y_3 &amp; z_3 &amp; 1 \\ x_4 &amp; y_4 &amp; z_4 &amp; 1 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_8_Chapter/480021_1_En_8_Chapter_TeX_Equx.png)

© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_9](https://doi.org/10.1007/978-3-030-61541-3_9)

# 9. Equation of a Line in a Space

Sergei Kurgalin^([1](#480021_1_En_9_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_9_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 9.1 Equation of a Line That Passes Through the Specified Point Parallel to the Specified Vector

Assume that the line *L* passes through the point *T* [0](*x* [0], *y* [0], *z* [0]) parallel to the vector ***a*** = (*k*, *l*, *m*). Take an arbitrary point *T*(*x*, *y*, *z*) on the line and construct the vector ![ $$\overrightarrow {T_0T}=(x-x_0,y-y_0,z-z_0)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq2.png), parallel to the line *L* and collinear with the vector ***a***. Then, we can write the equation![ $$\displaystyle \begin{aligned} \dfrac{x-x_0}{k}=\dfrac{y-y_0}{l}=\dfrac{z-z_0}{m}.{} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ1.png)(9.1)

This relation is referred to as the **canonical equation of a line that passes through the specified point parallel to the specified vector** , and the vector ***a*** = (*k*, *l*, *m*) is referred to as the **directing** vector.

From the canonical equation ([9.1](#480021_1_En_9_Chapter.xhtml_Equ1)), we can easily derive the **parametric equation** of such a line:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} x-x_0 &amp; = &amp; ku,\\ y-y_0 &amp; = &amp; lu,\\ z-z_0 &amp; = &amp; mu,\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ2.png)(9.2)where ![ $$u\in \mathbb {R}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq3.png) is the **parameter**   of the line.Example 9.1

Let us find the equation of the line that passes through the point *T*(3, −1, 0) perpendicular to the plane *x* − 4*y* + 7*z* − 10 = 0.

SolutionThe normal vector of the plane ***n*** = (1, −4, 7) will in this case coincide with the directing vector for the line:![ $$\displaystyle \begin{aligned} \dfrac{x-3}{1}=\dfrac{y+1}{-4}=\dfrac{z}{7}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ3.png)(9.3)![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq4.png)Example 9.2

Let us find the canonical equation of the line that is the intersection of the planes determined by the equations − *x* − *y* + *z* + 2 = 0 and 2*x* + 4*y* − *z* = 0.

SolutionThe line is orthogonal to the normal vectors of each of the planes: ***n*** [1] = (−1, −1, 1), ***n*** [2] = (2, 4, −1). Therefore, as the directing vector of the line, we can take ***a*** = ***n*** [1] ×***n*** [2].![ $$\displaystyle \begin{aligned} \boldsymbol{a}= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k}\\ -1 &amp; -1 &amp; 1\\ 2 &amp; 4 &amp; -1 \end{vmatrix}= -3\boldsymbol{i}+\boldsymbol{j}-2\boldsymbol{k},\;\;\boldsymbol{a}=(-3,1,-2). \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ4.png)(9.4)As the coordinates of the point that lies on the line, we select any solution of the system![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -x- y+ z+2 &amp; = &amp; 0,\\ 2x+4y- z &amp; = &amp; 0.\\ \end{array} \right. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ5.png)(9.5)Let *z* = 0, then![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{rcl} -x- y &amp; = &amp; -2,\\ 2x+4y &amp; = &amp; 0,\\ \end{array} \right.\;\Rightarrow x=4,\;y=-2\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ6.png)(9.6)

Therefore, the point *T*(4, −2, 0) lies on the line.

Therefore, the equation of the sought line has the form:![ $$\displaystyle \begin{aligned} \dfrac{x-4}{-3}=\dfrac{y+2}{1}=\dfrac{z}{-2}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ7.png)(9.7)![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq5.png)

## 9.2 Equation of a Line That Passes Through the Two Specified Points

Assume that the line *L* passes through the points *T* [1](*x* [1], *y* [1], *z* [1]) and *T* [2](*x* [2], *y* [2], *z* [2]). Then, the vector ![ $$\boldsymbol {a}=\overrightarrow {T_1T_2}=(x_2-x_1,y_2-y_1,z_2-z_1)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq6.png) is parallel to the line *L*, and the **equation of a line that passes through the two specified points**   in canonical form looks as follows:![ $$\displaystyle \begin{aligned} \dfrac{x-x_1}{x_2-x_1}=\dfrac{y-y_1}{y_2-y_1}=\dfrac{z-z_1}{z_2-z_1}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ8.png)(9.8)Example 9.3The line that passes through two points with the coordinates (11, 2, −6) and (13, 0, 7) is represented by the equation:![ $$\displaystyle \begin{aligned} \dfrac{x-11}{2}=\dfrac{y-2}{-2}=\dfrac{z+6}{13}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ9.png)(9.9)![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq7.png)

## 9.3 Angle Between Two Lines

Consider two lines![ $$\displaystyle \begin{aligned} \dfrac{x-x_1}{k_1}=\dfrac{y-y_1}{l_1}=\dfrac{z-z_1}{m_1}, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ10.png)(9.10)![ $$\displaystyle \begin{aligned} \dfrac{x-x_2}{k_2}=\dfrac{y-y_2}{l_2}=\dfrac{z-z_2}{m_2}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ11.png)(9.11)The **angle between two lines** *ω* will be equal to the angle formed by the directing vectors ***a*** [1] = (*k* [1], *l* [1], *m* [1]) and ***a*** [2] = (*k* [2], *l* [2], *m* [2]):![ $$\displaystyle \begin{aligned} \omega = \arccos\dfrac{(\boldsymbol{a}_1\cdot \boldsymbol{a}_2)}{|\boldsymbol{a}_1||\boldsymbol{a}_2|}= \arccos\dfrac{k_1k_2+l_1l_2+m_1m_2}{\sqrt{k_1^2+l_1^2+m_1^2}\sqrt{k_2^2+l_2^2+m_2^2}}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ12.png)(9.12)Example 9.4Given are the lines:![ $$\displaystyle \begin{aligned} \dfrac{x-4}{6}=\dfrac{y+5}{3}=\dfrac{z+1}{-1}, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ13.png)(9.13)![ $$\displaystyle \begin{aligned} \dfrac{x-2}{2}=\dfrac{y+6}{1}=\dfrac{z+2}{-1}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ14.png)(9.14)Show that these lines are collinear and find the angle between them.Solution

The necessary and sufficient condition of collinearity of the lines is the equality to zero of the scalar triple product ![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T_2})$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq8.png), where ***a*** [1] = (6, 3, −1), ***a*** [2] = (2, 1, −1) are the directing vectors of the lines, and the points *T* [1] and *T* [2] have the coordinates *T* [1](4, −5, −1), *T* [2](2, −6, −2).

Compute ![ $$(\boldsymbol {a}_1,\boldsymbol {a}_2,\overrightarrow {T_1T_2})$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq9.png):![ $$\displaystyle \begin{aligned} (\boldsymbol{a}_1,\boldsymbol{a}_2,\overrightarrow{T_1T_2}) = \begin{vmatrix} 6 &amp; 3 &amp; -1\\ 2 &amp; 1 &amp; -1\\ -2 &amp; -1 &amp; -1 \end{vmatrix} = 0\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ15.png)(9.15)Therefore, the lines are collinear. The angle *ω* between them is determined from the condition![ $$\displaystyle \begin{aligned} \cos\omega = \dfrac{6\cdot 2+3\cdot 1+(-1)\cdot (-1)}{\sqrt{6^2+3^2+(-1)^2}\sqrt{2^2+1^2+(-1)^2}}=\dfrac{8}{\sqrt{69}}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ16.png)(9.16)As a result, we obtain the angle between the two lines![ $$\displaystyle \begin{aligned} \omega = \arccos\dfrac{8}{\sqrt{69}}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ17.png)(9.17)![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq10.png)

## 9.4 Angle Between a Line and a Plane

Assume that the line *L* and the plane *π* intersect at some point, and assume that the vectors are given: ***n*** = (*A*, *B*, *C*) is the normal vector of plane *π*, and ***a*** = (*k*, *l*, *m*) is the directing vector (see Fig. [9.1](#480021_1_En_9_Chapter.xhtml_Fig1)).![../images/480021_1_En_9_Chapter/480021_1_En_9_Fig1_HTML.png](images/480021_1_En_9_Chapter/480021_1_En_9_Fig1_HTML.png)

Fig. 9.1

The angle *α* between a line and a plane

If the line and the plane form the angle *α*, and the vectors ***n*** and ***a*** for the angle *β*, then ![ $$\alpha +\beta =\dfrac {\pi }{2}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq11.png). Then,![ $$\displaystyle \begin{aligned} \cos\beta=\dfrac{(\boldsymbol{n}\cdot \boldsymbol{a})}{|\boldsymbol{n}||\boldsymbol{a}|}, \;\; \cos\beta=\cos\left( \dfrac{\pi}{2} - \alpha \right)=\sin\alpha, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ18.png)(9.18)and the **angle** *α* **between the line and the plane** is determined from the condition:![ $$\displaystyle \begin{aligned} \sin\alpha=\dfrac{(\boldsymbol{n}\cdot\boldsymbol{a})}{|\boldsymbol{n}||\boldsymbol{a}|}= \dfrac{Ak+Bl+Cm}{\sqrt{A^2+B^2+C^2}\sqrt{k^2+l^2+m^2}}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ19.png)(9.19)**Condition of parallelism of the line** *L* **and the plane** *π* (including the belonging of *L* and *π*):![ $$\displaystyle \begin{aligned} Ak+Bl+Cm=0\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ20.png)(9.20)**Condition of perpendicularity of the line** *L* **and the plane** *π*:![ $$\displaystyle \begin{aligned} \dfrac{A}{k}=\dfrac{B}{l}=\dfrac{C}{m}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ21.png)(9.21)(Here, the equalities of the form ![ $$\dfrac {a}{b}=\dfrac {c}{d}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq12.png) are understood in terms of *ad* = *bc*.)We obtain the condition of belonging of the line![ $$\displaystyle \begin{aligned} \dfrac{x-x_1}{k}=\dfrac{y-y_1}{l}=\dfrac{z-z_1}{m} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ22.png)(9.22)to the plane *Ax* + *By* + *Cz* + *D* = 0.For this, it is necessary and sufficient that the point *T* [1](*x* [1], *y* [1], *z* [1]) should lie on the plane, and the vectors ***n*** = (*A*, *B*, *C*) and ***a*** = (*k*, *l*, *m*) should be perpendicular to each other. Therefore, the **condition of the line’s belonging to the plane** consists in the fulfilment of the equalities:![ $$\displaystyle \begin{aligned} \begin{cases} Ax_1+By_1+Cz_1+D=0,\\ Ak+Bl+Cm=0\. \end{cases} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ23.png)(9.23)

## 9.5 Condition of Two Lines’ Belonging to a Plane

The two lines:![ $$\displaystyle \begin{aligned} L_1: \dfrac{x-x_1}{k_1}=\dfrac{y-y_1}{l_1}=\dfrac{z-z_1}{m_1},\; \text{passing through the point}\; T_1(x_1,y_1,z_1),\; \text{ and } \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equa.png)![ $$\displaystyle \begin{aligned} L_2: \dfrac {x-x_2}{k_2}=\dfrac{y-y_2}{l_2}=\dfrac{z-z_2}{m_2},\; \text{passing through the point}\; T_2(x_2,y_2,z_2), \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equb.png)in space can

1.  1.

    intersect;

2.  2.

    be parallel;

3.  3.

    be skew.

In the first two cases, they lie in the same plane. The two lines that do not intersect and are not parallel are called **skew lines** .

The necessary and sufficient **condition of belonging of the lines** *L* [1] **and** *L* [2] **to the same plane** consists in coplanarity of the vectors ***a*** [1] = (*k* [1], *l* [1], *m* [1]), ***a*** [2] = (*k* [2], *l* [2], *m* [2]) and ![ $$\overrightarrow {T_1T_2}=(x_2-x_1,y_2-y_1,z_2-z_1)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq13.png), i.e. the determinant’s equality to zero must be valid:![ $$\displaystyle \begin{aligned} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1\\ k_1 &amp; l_1 &amp; m_1\\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix}=0.{} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ24.png)(9.24)**Condition of parallelism of two lines** :![ $$\displaystyle \begin{aligned} \dfrac{k_1}{k_2}=\dfrac{l_1}{l_2}=\dfrac{m_1}{m_2}.{} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ25.png)(9.25)

For **intersection of lines** , it is sufficient that at least one of the equalities ([9.25](#480021_1_En_9_Chapter.xhtml_Equ25)) is violated and the condition ([9.24](#480021_1_En_9_Chapter.xhtml_Equ24)) is valid.

Example 9.5Find the planes that pass through the line![ $$\displaystyle \begin{aligned} \dfrac{x-4}{-8}=\dfrac{y-8}{-1}=\dfrac{z+1}{3} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ26.png)(9.26)and are orthogonal to the plane − 3*x* + *y* + *z* + 3 = 0.Solution

The directing vector of the given line ***a*** = (−8, −1, 3) is the normal vector to the plane ***n*** = (−3, 1, 1).

The point *T* [0](4, 8, −1) belongs to the sought plane since it lies on the line (see Fig. [9.2](#480021_1_En_9_Chapter.xhtml_Fig2)).![../images/480021_1_En_9_Chapter/480021_1_En_9_Fig2_HTML.png](images/480021_1_En_9_Chapter/480021_1_En_9_Fig2_HTML.png)

Fig. 9.2

To Example [9.5](#480021_1_En_9_Chapter.xhtml_FPar5). Mutual arrangement of the vectors ***a*** and ![ $$ \overrightarrow {T_0T}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq14.png)

Write the equation of the plane that passes through the point *T* and is parallel to the two vectors ***a*** and ***n*** (the vectors ***a***, ***n*** and ![ $$\overrightarrow {T_0T}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq15.png) are coplanar):![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-4 &amp; y-8 &amp; z+1\\ -8 &amp; -1 &amp; 3\\ -3 &amp; 1 &amp; 1 \end{vmatrix}=0, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ27.png)(9.27)hence:![ $$\displaystyle \begin{aligned} -4(x-4)-(y-8)-11(z+1)=0\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ28.png)(9.28)Thus, we obtain the sought equation of the plane:![ $$\displaystyle \begin{aligned} 4x+y+11z-13=0\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ29.png)(9.29)![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq16.png)Example 9.6Find the equation of the plane that passes through the two parallel lines:![ $$\displaystyle \begin{aligned} \dfrac{x-U_1}{k}=\dfrac{y-V_1}{l}=\dfrac{z-W_1}{m},\;\; \dfrac{x-U_2}{k}=\dfrac{y-V_2}{l}=\dfrac{z-W_2}{m},\;\; \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ30.png)(9.30)and at least one of the inequalities is valid: *U* [1] ≠ *U* [2], *V* [1] ≠ *V* [2], *W* [1] ≠ *W* [2].Solution

The sought plane passes through the points *T* [1](*U* [1], *V* [1], *W* [1]) and *T* [2](*U* [2], *V* [2], *W* [2]) and is parallel to the directing vector ***a*** = (*k*, *l*, *m*). On the other hand, this plane is parallel to the vector ![ $$\overrightarrow {T_1T_2}=(U_2-U_1,V_2-V_2,W_2-W_1)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq17.png).

Let *T*(*x*, *y*, *z*) be the current point of the plane.

Write the condition of coplanarity of the vectors ![ $$\overrightarrow {T_1T}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq18.png), ***a*** and ![ $$\overrightarrow {T_1T_2}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq19.png):![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-U_1 &amp; y-V_1 &amp; z-W_1\\ k &amp; l &amp; m\\ U_2-U_1 &amp; V_2-V_1 &amp; W_2-W_1 \end{vmatrix}=0.{} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ31.png)(9.31)

The relation ([9.31](#480021_1_En_9_Chapter.xhtml_Equ31)) sets up the equation of the plane that passes through two parallel lines.![ $$\square $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq20.png)

Review Questions

1.  1.

    Write the equation of a straight line that passes through a specified point parallel to a specified vector.

2.  2.

    What does the equation of a line in space that passes through two specified points look like?

3.  3.

    Write the formula for computing an angle between lines in space.

4.  4.

    How is an angle between a line and a plane computed?

5.  5.

    Formulate the condition of parallelism of a line and a plane.

6.  6.

    Write the condition of perpendicularity of a line and a plane.

7.  7.

    What lines are called skew lines?

8.  8.

    What is the condition of parallelism of two lines in space?

Problems

1.  9.1.Find the intersection points of the line specified by the equation![ $$\displaystyle \begin{aligned} \begin{cases} 2x+4y+z+9=0,\\ 4x-6y-2z+1=0, \end{cases} \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equc.png)

    with the coordinate planes.

2.  9.2.Find the equation of the plane that passes through the two parallel lines:![ $$\displaystyle \begin{aligned} \dfrac{x-2}{2}=\dfrac{y}{3}=\dfrac{z-1}{-3},\;\; \dfrac{x}{4}=\dfrac{y+1}{6}=\dfrac{z+1}{-6}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equd.png)
3.  9.3.

    Find the coordinates of the foot of the perpendicular dropped from the point *T*(0, 2, −4) onto the plane *x* + *y* − *z* + 3 = 0.

4.  9.4.

    Determine whether the plane 8*x* − 3*z* + 11 = 0 and the line ![ $$\dfrac {x-2}{2}=\dfrac {y}{3}=\dfrac {z-1}{8}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq21.png) are parallel.

5.  9.5.

    Determine whether the plane *x* + 2*y* − *z* − 2 = 0 and the line ![ $$\dfrac {x-1}{3}=\dfrac {y+1}{3}=\dfrac {z}{-1}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq22.png) are parallel?

6.  9.6.

    Write the necessary and sufficient condition of perpendicularity of the plane *Ax* + *By* + *Cz* + *D* = 0 and the line ![ $$\dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq23.png).

7.  9.7.Prove that the condition of belonging of the line ![ $$\dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq24.png) to the plane *Ax* + *By* + *Cz* + *D* = 0 has the form![ $$\displaystyle \begin{aligned} \begin{cases} Ax_0+By_0+Cz_0+D=0,\\ Ak+Bl+Cm=0\. \end{cases}{} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ32.png)(9.32)
8.  ∗9.8.Show that the distance from the point *T* [0](*x* [0], *y* [0], *z* [0]) to the line ![ $$\dfrac {x-x_1}{k}=\dfrac {y-y_1}{l}=\dfrac {z-z_1}{m}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq25.png) can be calculated by the formula![ $$\displaystyle \begin{aligned} d = \sqrt{\dfrac{F_1^2+F_2^2+F_3^2}{k^2+l^2+m^2}}, \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Eque.png)where the following designations are introduced![ $$\displaystyle \begin{aligned} F_1= \begin{vmatrix} l &amp; m\\ y_1-y_0 &amp; z_1-z_0 \end{vmatrix}, F_2= \begin{vmatrix} m &amp; k\\ z_1-z_0 &amp; x_1-x_0 \end{vmatrix}, F_3= \begin{vmatrix} k &amp; l\\ x_1-x_0 &amp; y_1-y_0 \end{vmatrix}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equf.png)
9.  9.9.

    Find the acute angle between the lines specified by the equations ![ $$\dfrac {x+1}{2}=\dfrac {y-9}{-5}=\dfrac {z+2}{2}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq26.png) and ![ $$\dfrac {x}{3}=\dfrac {y+1}{-6}=\dfrac {z+4}{3}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq27.png).

10.  9.10.

    Find the obtuse angle between the lines ![ $$\dfrac {x+1}{-1}=\dfrac {y-9}{-5}=\dfrac {z+2}{7}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq28.png) and ![ $$\dfrac {x-3}{-3}=\dfrac {y-9}{3}=\dfrac {z}{5}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq29.png).

11.  9.11.Find the equation of the plane that passes through the line![ $$\displaystyle \begin{aligned} \dfrac{x-10}{-7}=\dfrac{y}{3}=\dfrac{z+10}{-1} \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ33.png)(9.33)parallel to the line![ $$\displaystyle \begin{aligned} \dfrac{x+1}{2}=\dfrac{y+2}{4}=\dfrac{z-6}{8}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ34.png)(9.34)
12.  ∗9.12.

    Compute the distance between the skew lines ![ $$\dfrac {x-x_1}{k_1}=\dfrac {y-y_1}{l_1}=\dfrac {z-z_1}{m_1}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq30.png) and ![ $$\dfrac {x-x_2}{k_2}=\dfrac {y-y_2}{l_2}=\dfrac {z-z_2}{m_2}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq31.png).

Answers and Solutions

1.  9.1

    *Answer:*

    ![ $$\Big (-\dfrac {29}{14},-\dfrac {17}{14},0\Big )$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq32.png), ![ $$\Big (-\dfrac {19}{8},0,-\dfrac {17}{4},\Big )$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq33.png), ![ $$\Big (0,-\dfrac {19}{2},29\Big )$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq34.png).

1.  9.2

    *Answer:*

    9*x* − 10*y* − 4*z* − 14 = 0.

1.  9.3

    *Solution.*

    Write the equation of the line that passes through the point *T* perpendicular to the plane:![ $$\displaystyle \begin{aligned} \dfrac{x}{1}=\dfrac{y-2}{1}=\dfrac{z+4}{-1}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ35.png)(9.35)Represent the equation of this line in parametric form:![ $$\displaystyle \begin{aligned} x=u,\; y=u+2,\; z=-u-4, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ36.png)(9.36)

    where ![ $$u\in \mathbb {R}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq35.png).

    Substitute these coordinates into the equation of the plane:![ $$\displaystyle \begin{aligned} u+(u+2)-(-u-4)+3=0, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ37.png)(9.37)

    hence, we obtain *u* = −3.

    Knowing *u*, find the coordinates of the intersection point of the line and the plane:![ $$\displaystyle \begin{aligned} x=-3,\; y=-1,\; z=-1\. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equ38.png)(9.38)

    So, the intersection point of the perpendicular dropped from the point *T* onto the plane has the coordinates (−3, −1, −1).

1.  9.4

    *Solution.*

    The condition of parallelism of the line ![ $$\dfrac {x-x_0}{k}=\dfrac {y-y_0}{l}=\dfrac {z-z_0}{m}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq36.png) and the plane *Ax* + *By* + *Cz* + *D* = 0 reduces to fulfilment of the equality *Ak* + *Bl* + *Cm* = 0 that reflects orthogonality of the directing vector ***τ*** = (*k*, *l*, *m*) and the normal to the plane ***n*** = (*A*, *B*, *C*).

    According to the problem statement, ***τ*** = (2, 3, 8), ***n*** = (8, 0, −3).

    Since the equality to zero of the scalar product (***τ*** ⋅***n***) = 0 is valid, then the line and the plane are parallel.

1.  9.5

    *Answer:* no, the plane *x* + 2*y* − *z* − 2 = 0 and the line ![ $$\dfrac {x-1}{3}=\dfrac {y+1}{3}=\dfrac {z}{-1}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq37.png) are not parallel.

1.  9.6

    *Solution.*

    The normal vector of the plane *Ax* + *By* + *Cz* + *D* = 0 has the coordinates (*A*, *B*, *C*). At the same time, the directing vector of the line ![ $$\dfrac {x-x_0}{k} = \dfrac {y-y_0}{l} = \dfrac {z-z_0}{m}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq38.png) is equal to (*k*, *l*, *m*).

    In order for the line to be perpendicular to the plane, it is necessary and sufficient that the normal vector of the plane be collinear with the directing vector of the line:![ $$\displaystyle \begin{aligned} \dfrac{A}{k}=\dfrac{B}{l}=\dfrac{C}{m}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equg.png)

1.  9.7

    *Proof.*

    Indeed, the first equation ([9.32](#480021_1_En_9_Chapter.xhtml_Equ32)) means that the point (*x* [0], *y* [0], *z* [0]), through which the line passes, belongs to the plane. The second equation reflects the fact of parallelism of the line and the plane (see Problem [**9.4**](#480021_1_En_9_Chapter.xhtml_Par59) ).

1.  9.8

    *Proof.*

    From the equation of a line, we find the coordinates of its directing vector ***s*** = (*l*, *m*, *n*). Denote the point (*x* [1], *y* [1], *z* [1]) that lies on this line by *T* [1](*x* [1], *y* [1], *z* [1]).

    It is known from the properties of the vector product that the modulus of the vector product of vectors is equal to the area of the parallelogram constructed on these vectors:![ $$\displaystyle \begin{aligned} S = |\overrightarrow{T_0T_1}\times\boldsymbol{s}|. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equh.png)

    On the other hand, the area of the parallelogram is equal to the product of its side by the height drawn to this side: *S* = |***s***|*d*.

    In our case, the height of the parallelogram is equal to the distance *d* from the point to the plane, and its side is equal to the modulus of the directing vector |***s***|.

    Having equated the expressions for the area, it is easy to obtain a formula of the distance from the point to the line:![ $$\displaystyle \begin{aligned} d = \dfrac{|\overrightarrow{T_0T_1}\times\boldsymbol{s}|}{|\boldsymbol{s}|}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equi.png)Hence, we find![ $$\displaystyle \begin{aligned} \overrightarrow{T_0T_1}\times\boldsymbol{s} &amp;= \begin{vmatrix} \boldsymbol{i} &amp; \boldsymbol{j} &amp; \boldsymbol{k} \\ x_1-x_0 &amp; y_1-y_0 &amp; z_1-z_0 \\ k &amp; l &amp; m \end{vmatrix} \\ &amp; = (m(y_1-y_0) - l(z_1-z_0)) \boldsymbol{i} {}\\ &amp;\quad + (k(z_1-z_0) - m(x_1-x_0)) \boldsymbol{j} {}\\ &amp;\quad + (l(x_1-x_0) - k(y_1-y_0)) \boldsymbol{k}. \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equj.png)Thus,![ $$\displaystyle \begin{aligned} &amp;|\overrightarrow{T_0T_1}\times\boldsymbol{s}| \\ &amp;\quad = \sqrt{ \begin{vmatrix} l &amp; m\\ y_1-y_0 &amp; z_1-z_0 \end{vmatrix}^2+ \begin{vmatrix} m &amp; k\\ z_1-z_0 &amp; x_1-x_0 \end{vmatrix}^2+ \begin{vmatrix} k &amp; l\\ x_1-x_0 &amp; y_1-y_0 \end{vmatrix}^2 }, \end{aligned} $$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equk.png)where![ $$\displaystyle \begin{aligned} |\boldsymbol{s}| = \sqrt{k^2+l^2+m^2}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equl.png)Therefore,![ $$\displaystyle \begin{aligned} d = \dfrac{ \sqrt{ \begin{vmatrix} l &amp; m\\ y_1-y_0 &amp; z_1-z_0 \end{vmatrix}^2+ \begin{vmatrix} m &amp; k\\ z_1-z_0 &amp; x_1-x_0 \end{vmatrix}^2+ \begin{vmatrix} k &amp; l\\ x_1-x_0 &amp; y_1-y_0 \end{vmatrix}^2 } }{\sqrt{k^2+l^2+m^2}}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equm.png)

1.  9.9

    *Solution.*

    The lines are specified in canonical form.

    Find the angle *α* between their directing vectors ***a*** = (2, −5, 2) and ***b*** = (3, −6, 3):![ $$\displaystyle \begin{aligned} \cos\alpha= \dfrac{(\boldsymbol{a}\cdot\boldsymbol{b})}{|\boldsymbol{a}|\cdot|\boldsymbol{b}|}; \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equn.png)![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{2\cdot3+(-5)\cdot(-6)+2\cdot3} {\sqrt{2^2+(-5)^2+2^2}\cdot \sqrt{3^2+(-6)^2+3^2}}= \dfrac{14}{3\sqrt{22}}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equo.png)

    The sought angle is ![ $$\alpha =\arccos \left (\dfrac {14}{3\sqrt {22}}\right )$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq39.png).

1.  9.10

    *Solution.*

    Find the angle *α* between the directing vectors ***a*** = (−1, −5, 7) and ***b*** = (−3, 3, 5) of the specified lines:![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{\boldsymbol{a}\cdot\boldsymbol{b}}{|\boldsymbol{a}||\boldsymbol{b}|}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equp.png)We substitute here the numeric values from the problem statement and obtain![ $$\displaystyle \begin{aligned} \cos\alpha = \dfrac{(-1)\cdot(-3)+(-5)\cdot 3 + 7\cdot 5} {\sqrt{(-1)^2+(-5)^2+7^2}\sqrt{(-3)^2+3^2+5^2}} = \dfrac{23}{5\sqrt{129}}. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equq.png)

    Therefore, the sought angle is ![ $$\pi - \alpha = \pi - \arccos \left (\dfrac {23}{5\sqrt {129}}\right )$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq40.png).

1.  9.11

    *Solution.*

    The sought plane is parallel to the directing vectors ***a*** [1] = (−7, 3, −1) and ***a*** [2] = (2, 4, 8) and passes through the point *T* [0](10, 0, −10) that lies on the first line. Thus, the vectors ***a*** [1], ***a*** [2] and ![ $$\overrightarrow {T_0T}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq41.png) are coplanar.

    Expanding the determinant that expresses the scalar triple product ![ $$(\overrightarrow {T_0T},\boldsymbol {a}_1,\boldsymbol {a}_2)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq42.png), for example, in the first row, we obtain![ $$\displaystyle \begin{aligned} \begin{vmatrix} x-10 &amp; y &amp; z+10\\ -7 &amp; 3 &amp; -1\\ 2 &amp; 4 &amp; 8 \end{vmatrix}= 28(x-10)+54y-34(z+10)=0, \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equr.png)and we finally obtain![ $$\displaystyle \begin{aligned} 14x+27y-17z-310=0\. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equs.png)

1.  9.12

    *Solution.*

    Introduce the designations *T* [1](*x* [1], *y* [1], *z* [1]), *T* [2](*x* [2], *y* [2], *z* [2]), ***a*** [1] = (*k* [1], *l* [1], *m* [1]), ***a*** [2] = (*k* [2], *l* [2], *m* [2]).

    Consider the parallelogram constructed on the vectors ![ $$\overrightarrow {T_1T_2}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq43.png), ***a*** [1] and ***a*** [2], and compute its volume *V* .

    On the one hand, the volume *V*  is equal to the product of the module of the vector product |***a*** [1] ×***a*** [2]| and the height of the parallelogram. On the other hand, ![ $$V=\mathrm {abs}(\overrightarrow {T_1T_2},\boldsymbol {a}_1,\boldsymbol {a}_2)$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_IEq44.png).

    Since the sought distance *d* between the skew lines is equal to the height, then![ $$\displaystyle \begin{aligned} d = \dfrac{\mathrm{abs}(\overrightarrow{T_1T_2},\boldsymbol{a}_1,\boldsymbol{a}_2)}{|\boldsymbol{a}_1\times\boldsymbol{a}_2|},\;\;\text{ or } \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equt.png)![ $$\displaystyle \begin{aligned} d= \dfrac{ \mathrm{abs} \begin{vmatrix} x_2-x_1 &amp; y_2-y_1 &amp; z_2-z_1 \\ k_1 &amp; l_1 &amp; m_1 \\ k_2 &amp; l_2 &amp; m_2 \end{vmatrix} } { \sqrt{ \begin{vmatrix} k_1 &amp; l_1 \\ k_2 &amp; l_2 \end{vmatrix}^2+ \begin{vmatrix} l_1 &amp; m_1 \\ l_2 &amp; m_2 \end{vmatrix}^2+ \begin{vmatrix} m_1 &amp; k_1 \\ m_2 &amp; k_2 \end{vmatrix}^2 } }. \end{aligned}$$ ](images/480021_1_En_9_Chapter/480021_1_En_9_Chapter_TeX_Equu.png)

© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_10](https://doi.org/10.1007/978-3-030-61541-3_10)

# 10. Bilinear and Quadratic Forms

Sergei Kurgalin^([1](#480021_1_En_10_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_10_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia

## 10.1 Bilinear Forms

Assume that in a *n*-dimensional vector space *L* [*n*] a basis *B* = (***e*** [1], ***e*** [2], …, ***e*** [*n*]) is specified. Consider two vectors belonging to the space *L* [*n*]:![ $$\displaystyle \begin{aligned} \boldsymbol{x}=\sum_{i=1}^n x_i \boldsymbol{e}_i,\quad \boldsymbol{y}=\sum_{i=1}^n y_i \boldsymbol{e}_i, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ1.png)(10.1)where ![ $$x_i,y_i\in \mathbb {R}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq11.png) for all *i* = 1, 2, …, *n*.The linear combination of all possible products of the projection of the vectors ***x*** and ***y*** on the basic normalized vectors![ $$\displaystyle \begin{aligned} \sum_{i,j=1}^n a_{ij}x_i y_j, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ2.png)(10.2)where *a* [*ij*] are arbitrary real numbers, is referred to as the **bilinear form** of ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq12.png) defined on the basis *B*. The matrix *A* = (*a* [*ij*]), where ![ $$1\leqslant i,j\leqslant n$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq13.png), is called the **matrix of bilinear form**  . As is easy to see, an arbitrary bilinear form can be written with the help of the matrix multiplication operation as![../images/480021_1_En_10_Chapter/480021_1_En_10_Equ3_HTML.png](images/480021_1_En_10_Chapter/480021_1_En_10_Equ3_HTML.png)(10.3)

The following **properties of linearity** of the form are fulfilled for each of its arguments:

∀***x***, ***y***, ***z*** ∈ *L* [*n*] and ![ $$\forall \alpha \in \mathbb {R}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq14.png)

1.  1.

    ![ $$\mathcal {A}(\boldsymbol {x}+\boldsymbol {y},\boldsymbol {z}) = \mathcal {A}(\boldsymbol {x},\boldsymbol {z})+\mathcal {A}(\boldsymbol {y},\boldsymbol {z})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq15.png),

2.  2.

    ![ $$\mathcal {A}(\alpha \boldsymbol {x},\boldsymbol {z})=\alpha \mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq16.png),

3.  3.

    ![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {y}+\boldsymbol {z}) = \mathcal {A}(\boldsymbol {x},\boldsymbol {y})+\mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq17.png),

4.  4.

    ![ $$\mathcal {A}(\boldsymbol {x},\alpha \boldsymbol {z})=\alpha \mathcal {A}(\boldsymbol {x},\boldsymbol {z})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq18.png).

A bilinear form is referred to as **symmetric** , if for any ***x***, ***y*** ∈ *L* [*n*] the condition ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})=\mathcal {A}(\boldsymbol {y}, \boldsymbol {x})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq19.png) is fulfilled.

A bilinear form is referred to as **positively definite** , if ∀***x*** ∈ *L* [*n*], ***x*** ≠ ***0***, the inequality ![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {x})&gt;0$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq20.png) is fulfilled.

Example 10.1Consider the vectors ***x*** = (*x* [1], *x* [2], *x* [3]) and ***y*** = (*y* [1], *y* [2], *y* [3]) of some three-dimensional vector space, and the bilinear form ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {y})=x_1y_1+3x_2y_2+8x_3y_3$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq21.png), defined on the basis of this space. The matrix *A* of bilinear form will in this case have the following diagonal form:![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 8 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ4.png)(10.4)Represent ![ $$\mathcal {A}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq22.png) in matrix notation:![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{y}) &amp;= \boldsymbol{x}^T A\, \boldsymbol{y} = [x_1, x_2, x_3] \begin{bmatrix} 1 &amp; 0 &amp; 0\\ 0 &amp; 3 &amp; 0\\ 0 &amp; 0 &amp; 8 \end{bmatrix} \begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}\notag\\ &amp;=[x_1, 3x_2, 8x_3] \begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}=x_1y_1+3x_2y_2+8x_3y_3\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ5.png)(10.5)It is easy to show that it has the properties of symmetry and positive definiteness:![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{y})&amp;=x_1y_1+3x_2y_2+8x_3y_3=y_1x_1+3y_2x_2+8y_3x_3\notag\\ &amp;=\mathcal{A}(\boldsymbol{y}, \boldsymbol{x}) \Rightarrow \text{the form is symmetric}; \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ6.png)(10.6)![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x}, \boldsymbol{x})&amp;=x_1^2+3x_2^2+8x_3^2\geqslant 0 \text{ for all non-zero vectors }\boldsymbol{x}\notag\\ &amp;\Rightarrow \mathcal{A}(\boldsymbol{x}, \boldsymbol{y})\text{is a positively definite form}. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ7.png)(10.7)![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq23.png)Example 10.2

![ $$\mathcal {M}(\boldsymbol {x},\boldsymbol {y})=x_1y_1-x_2y_2-x_3y_3-x_4y_4$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq24.png) is a bilinear form on ![ $$\mathbb {R}^4$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq25.png). As is easy to see, it is symmetric, but not positively definite. Note that this form defines the space-time metric in the special theory of relativity [[45](#480021_1_En_10_Chapter.xhtml_CR45)]. ![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq26.png)

## 10.2 Quadratic Forms

**Quadratic form** will be referred to as the expression![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \mathcal{A}(\boldsymbol{x}, \boldsymbol{x}), \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ8.png)(10.8)where ![ $$\mathcal {A}(\boldsymbol {x}, \boldsymbol {x})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq27.png) is some bilinear form. The name “quadratic form” is associated with the fulfilment for this expression of the property of the second degree homogeneity in the argument of the form: ![ $$\forall \alpha \in \mathbb {R}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq28.png) the following equation is valid:![ $$\displaystyle \begin{aligned} \omega(\alpha\boldsymbol{x})=\alpha^2\omega(\boldsymbol{x}). \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ9.png)(10.9)Example 10.3In the basis of the bilinear form ![ $$\mathcal {M}(\boldsymbol {x},\boldsymbol {y})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq29.png), defined in Example [10.2](#480021_1_En_10_Chapter.xhtml_FPar2) on page 336, we can construct the quadratic form![ $$\displaystyle \begin{aligned} \mu(\boldsymbol{x})=\mathcal{M}(\boldsymbol{x}, \boldsymbol{x})=x_1^2-x_2^2-x_3^2-x_4^2 \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ10.png)(10.10)that depends on four variables: *x* [1], *x* [2], *x* [3] and *x* [4]. ![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq30.png)If in the *n*-dimensional vector space *L* [*n*] the basis is specified and the vector ***x*** = [*x* [1], *x* [2], …, *x* [*n*]]^(*T*) is selected, then![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \boldsymbol{x}^T A\, \boldsymbol{x} =\sum_{i,j=1}^n a_{ij}x_ix_j, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ11.png)(10.11)which allows interpreting the quadratic form as a function specified on the set of all possible vectors ***x***.The matrix *A* = (*a* [*ij*]) is referred to as the **matrix of quadratic form** *ω*(***x***). This matrix can be deemed symmetric, since the expression of the form *a* [*ij*] *x* [*i*] *x* [*j*] + *a* [*ji*] *x* [*j*] *x* [*i*], due to commutativity of multiplication of real numbers, can always be represented as![ $$\displaystyle \begin{aligned} a_{ij}x_i x_j + a_{ji}x_j x_i \equiv \widetilde{a}_{ij}x_i x_j + \widetilde{a}_{ji}x_j x_i, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ12.png)(10.12)where the designation ![ $$\widetilde {a}_{ij} = \widetilde {a}_{ji} = (a_{ij}+a_{ji})/2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq31.png) is introduced.So, an arbitrary quadratic form in some basis can be specified in matrix form:![ $$\displaystyle \begin{aligned} \boldsymbol{x}^T A\,\boldsymbol{x}, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ13.png)(10.13)where ***x*** = (*x* [1], *x* [2], …, *x* [*n*]) is the column composed of variables, and the matrix *A* of quadratic form always allows a notation in symmetric form: *a* [*ji*] = *a* [*ij*] for all *i*, *j* = 1, …, *n*.The symmetric bilinear form ![ $$\mathcal {A}(\boldsymbol {x},\boldsymbol {y})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq32.png) is referred to as **polar**   to the quadratic form ![ $$\omega (\boldsymbol {x})=\mathcal {A}(\boldsymbol {x},\boldsymbol {x})$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq33.png). For the quadratic form, the formula is valid:![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) = \dfrac{1}{2} \big[ \omega(\boldsymbol{x}+\boldsymbol{y}) - \omega(\boldsymbol{x}) - \omega(\boldsymbol{y}) \big]. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ14.png)(10.14)Example 10.4

Find the bilinear form polar to *ω*(***x***) = *x* [1] *x* [2] + *x* [2] *x* [3] + *x* [1] *x* [3].

SolutionAccording to the definition of polar form ([10.14](#480021_1_En_10_Chapter.xhtml_Equ14)), we obtain![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) &amp;= \dfrac{1}{2} \big[ (x_1+y_1)(x_2+y_2)+(x_2+y_2)(x_3+y_3)+(x_1+y_1)(x_3+y_3)\notag\\ &amp;\quad -(x_1x_2+x_2x_3+x_1x_3)-(y_1y_2+y_2y_3+y_1y_3) \big]. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ15.png)(10.15)After algebraic transformations, we find the expression for the sought bilinear form:![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) = \dfrac{1}{2} (x_1y_2+x_1y_3+x_2y_1+x_2y_3+x_3y_1+x_3y_2). \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ16.png)(10.16)![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq34.png)When passing to a new basis, i.e. during nondegenerate change of the variables *x* [1], *x* [2], …, *x* [*n*] with the change matrix *C*, the matrix *A′* of quadratic form in the new basis will take the form:![ $$\displaystyle \begin{aligned} A' = C^T A\, C. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ17.png)(10.17)

It is known that changing the basis does not result in the change of the rank of the matrix in quadratic form.

Rank of the matrix in quadratic form is referred to as the **rank of quadratic form** . If this matrix has a rank equal to the dimension of the vector space, i.e. the number of variables *n*, then the quadratic form is called **nondegenerate** , and if the rank is less than *n*, then it is called **degenerate** .

Example 10.5Find the matrix of quadratic form of the three variables:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = 3x_1^2 + 2x_1x_2 - 5x_1x_3 - x_2^2 + x_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ18.png)(10.18)SolutionThe diagonal elements *a* [*ii*] of the matrix of quadratic form *ω*(***x***) are defined as the coefficients of the quadratic summands ![ $$x_i^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq35.png), and the non-diagonal ones *a* [*ij*], where *i* ≠ *j*, are twice smaller than the respective coefficients of the summands of the form *x* [*i*] *x* [*j*]:![ $$\displaystyle \begin{aligned} A = \begin{bmatrix} 3 &amp; 1 &amp; -5/2\\ 1 &amp; -1 &amp; 0\\ -5/2 &amp; 0 &amp; 1 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ19.png)(10.19)

Using any of the known methods for computing the rank of the matrix, for example, the method of bringing to echelon form, we find rk *A* = 3\. Since the tank of the matrix *A* is equal to the number of variables, then this quadratic form is nondegenerate.

In matrix notation, the quadratic form can be represented in the form:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x})= [x_1,x_2,x_3] \begin{bmatrix} 3 &amp; 1 &amp; -5/2\\ 1 &amp; -1 &amp; 0\\ -5/2 &amp; 0 &amp; 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ20.png)(10.20)![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq36.png)

## 10.3 Bringing the Quadratic Form to the Canonical Form

If, in some basis, the matrix of quadratic form takes diagonal form![../images/480021_1_En_10_Chapter/480021_1_En_10_Equ21_HTML.png](images/480021_1_En_10_Chapter/480021_1_En_10_Equ21_HTML.png)(10.21)then, as is easy to see, the quadratic form is formed by a linear combination of squares of the variables *x* [1], *x* [2], …, *x* [*n*]:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \lambda_1x_1^2 +\lambda_2x_2^2+\dots+\lambda_nx_n^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ22.png)(10.22)The crossing summands of the form *x* [*i*] *x* [*j*] for *i* ≠ *j* are in this case not included into the expression for *ω*(***x***).

Among the coefficients *λ* [*i*], where *i* = 1, 2, …, *n*, there can be positive numbers, negative numbers and numbers equal to zero.

Theorem 10.1*For each quadratic form, there exists a basis, in which it has the* ***canonical form*** :![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = \sum_{i=1}^n \lambda_i x_i^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ23.png)(10.23)

Attention should be paid to the fact that the canonical basis is defined non-uniquely.

### 10.3.1 Lagrange’s Method of Separating Perfect Squares

In applications, we often come across a problem of bringing a quadratic form to a diagonal form. Several methods have been suggested for solving this problem.

**Lagrange’s method** of bringing the quadratic form to the canonical form consists in the following.

Assume that the quadratic form ![ $$\omega (\boldsymbol {x})=\sum \limits _{i,j=1}^n a_{ij} x_i x_j$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq37.png) is given, defined in the basis of the space *L* [*n*].

Depending on the presence in the sum of the summands of the form ![ $$a_{ii}x_{i}^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq38.png), consider two cases.

1.  1.

    *At least one of the coefficients* *a* [*tt*] *of the quadratic summands is not equal to zero.*

The main idea of the method consists in separating the perfect square, uniting all the summands that contain the variable *x* [*t*]. The obtained perfect square is used as the basis for change of the variables, excluding the terms linear in *x* [*t*]. If in the form still remain crossing variables of the form *x* [*i*] *x* [*j*], then we return to the beginning of the procedure. Otherwise, the form contains only quadratic summands, and the solution is complete.

As we can see, without loss of generality, we may assume that *a* [11] ≠ 0.

Consider the first step of Lagrange’s method in more detail.

Denote by *S* the sum of all summands containing *x* [1]:![ $$\displaystyle \begin{aligned} S = a_{11}x_1^2+2a_{12}x_1x_2+\dots+2a_{1n}x_1x_n, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ24.png)(10.24)and complete the square of *S*. We obtain![ $$\displaystyle \begin{aligned} S = a_{11}\Big(x_1+\dfrac{a_{12}}{a_{11}}x_2+\dots+\dfrac{a_{1n}}{a_{11}}x_n\Big)^2-R, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ25.png)(10.25)where the expression *R* does not contain *x* [1] in its notation.Then, change the variables![ $$\displaystyle \begin{aligned} \begin{cases} x^{\prime}_1 = x_1 + \dfrac{a_{12}}{a_{11}}x_2+\dots+\dfrac{a_{1n}}{a_{11}}x_n,\\ x^{\prime}_i = x_i \quad \text{for }i=2,\dots,n. \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ26.png)(10.26)Then, the quadratic form in the new basis will take the form:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = a_{11}(x^{\prime}_1)^2+\sum_{i,j=2}^n a^{\prime}_{ij}x^{\prime}_ix^{\prime}_j. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ27.png)(10.27)From here on, the same method can be applied to the variables *x* [2], *x* [3] and so on, to finally exclude all summands of the form *x* [*i*] *x* [*j*] for *i* ≠ *j*.

1.  2.

    *All coefficients are* *a* [*ii*] = 0.

In this case, select *a* [*ij*] ≠ 0 for some *i* ≠ *j* and change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} x_i = x^{\prime}_i+x^{\prime}_j,\\ x_j = x^{\prime}_i-x^{\prime}_j,\\ x_k = x^{\prime}_k\quad \text{for }k\neq i,j. \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ28.png)(10.28)

As a result, each product *x* [*i*] *x* [*j*] will be presented in the form of a linear combination of the quadratic summands ![ $$x_ix_j = (x^{\prime }_i)^2-(x^{\prime }_j)^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq39.png), and we will arrive at the first case.

After step (1) and, when necessary, step (2), bringing of the quadratic form to the diagonal form will be completed.

Example 10.6Using Lagrange’s method, bring the following form to the canonical one![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = 2x_1x_2-6x_1x_3-x_2^2+5x_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ29.png)(10.29)SolutionCollect the summands that contain *x* [2]:![ $$\displaystyle \begin{aligned} \underbrace{-x_2^2+2x_1x_2}_{S}-6x_1x_3+5x_3^2 &amp;= -\underbrace{(x_2^2 - 2x_1x_2 + x_1^2)}_{\text{perfect square}}\underbrace{{}+x_1^2}_{-R} {}-6x_1x_3+5x_3^2 \notag \\ &amp;= -(x_1-x_2)^2+x_1^2-6x_1x_3+5x_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ30.png)(10.30)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1,\\ y_2 = x_1-x_2,\\ y_3 = x_3\. \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ31.png)(10.31)As a result, we obtain the form![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{y}) = -y_2^2+y_1^2-6y_1y_3+5y_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ32.png)(10.32)Now collect the summands that contain *y* [1], and complete the square of them![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{y}) &amp;= -y_2^2+(y_1^2-6y_1y_3+9y_3^2)-9y_3^2+5y_3^2\notag\\ &amp;=-y_2^2+(y_1-3y_3)^2-4y_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ33.png)(10.33)Perform the second change of the variables:![ $$\displaystyle \begin{aligned} \begin{cases} z_1 = y_1-3y_3,\\ z_2 = y_2,\\ z_3 = y_3\. \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ34.png)(10.34)

We finally obtain ![ $$\omega (\boldsymbol {z}) = z_1^2-z_2^2-4z_3^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq40.png). ![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq41.png)

Example 10.7Using Lagrange’s method, bring the following form to the canonical one![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = x_1x_2+x_1x_3+x_2x_3\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ35.png)(10.35)SolutionSince there are no summands of the form ![ $$x_i^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq42.png) in this expression, we change the variables![ $$\displaystyle \begin{aligned} \begin{cases} x_1 = x^{\prime}_1+x^{\prime}_2,\\ x_2 = x^{\prime}_1-x^{\prime}_2,\\ x_3 = x^{\prime}_3, \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ36.png)(10.36)as a result of which we obtain![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}') = {} &amp; \left[(x^{\prime}_1)^2+2x^{\prime}_1x^{\prime}_3+(x^{\prime}_3)^2\right]-(x^{\prime}_2)^2-(x^{\prime}_3)^2 \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ37.png)(10.37)![ $$\displaystyle \begin{aligned} = {} &amp; (x^{\prime}_1+x^{\prime}_3)^2-(x^{\prime}_2)^2-(x^{\prime}_3)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ38.png)(10.38)The new change![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x^{\prime}_1+x^{\prime}_3,\\ y_2 = x^{\prime}_2,\\ y_3 = x^{\prime}_3 \end{cases} \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ39.png)(10.39)results in the form![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{y}) = y_1^2-y_2^2-y_3^2, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ40.png)(10.40)where ![ $$y_1=\dfrac {1}{2}(x_1+x_2)+x_3$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq43.png), ![ $$y_2=\dfrac {1}{2}(x_1-x_2)$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq44.png), *y* [3] = *x* [3]. ![ $$\square $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq45.png)

### 10.3.2 Jacobi Method

Let the following determinants composed of the elements of the matrix *A* = (*a* [*ij*]) of the quadratic form *ω*(***x***) be other than zero:![ $$\displaystyle \begin{aligned} \Delta_1 = a_{11},\quad \Delta_2 = \begin{vmatrix} a_{11}&amp; a_{12}\\ a_{21}&amp; a_{22} \end{vmatrix},\quad \dots, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ41.png)(10.41)![ $$\displaystyle \begin{aligned} \Delta_n= \begin{vmatrix} a_{11} &amp; a_{12} &amp; \dots &amp; a_{1n}\\ a_{21} &amp; a_{22} &amp; \dots &amp; a_{2n}\\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots\\ a_{n1} &amp; a_{n2} &amp; \dots &amp; a_{nn} \end{vmatrix}. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ42.png)(10.42)Then, there exists the basis *B* = (***e*** [1], ***e*** [2], …, ***e*** [*n*]), in which *ω*(***x***) is presented in the form:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{z}) = \dfrac{\Delta_1}{\Delta_0}z_1^2+\dfrac{\Delta_2}{\Delta_1}z_2^2+\dots+\dfrac{\Delta_n}{\Delta_{n-1}}z_n^2, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ43.png)(10.43)where *z* [*i*], *i* = 1, 2, …, *n*, denote the coordinates of the vector ***x*** in the new basis *B*, and for uniformity, we assume that Δ[0] = 1\. This is the essence of the **Jacobi method** of bringing the quadratic form to the canonical form.

In comparison with Lagrange’s method, the Jacobi method has an advantage that the transition to the basis *B* is direct, without any intermediate steps.

The transition from the basis (***e*** [1], ***e*** [2], …, ***e*** [*n*]) to the canonical basis (***c*** [1], ***c*** [2], …, ***c*** [*n*]) is performed by the formulae![ $$\displaystyle \begin{aligned} \boldsymbol{c}_i &amp;= \sum_{j=1}^i \eta_{ij} \boldsymbol{e}_j,\quad i=1,2,\dots,n, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ44.png)(10.44)![ $$\displaystyle \begin{aligned} \eta_{ij} &amp;= (-1)^{i+j}\dfrac{\Delta_{i-1,j}}{\Delta_{i-1}}, \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ45.png)(10.45)where Δ[*i*−1,*j*] is the minor of the matrix formed by the elements from (*a* [*ij*]) that are situated at the intersection of the rows numbered *k* = 1, 2, …, *i* − 1 with the columns numbered *k* = 1, 2, …, *j* − 1, *j* + 1, …, *i*.

Note that the introduced determinants Δ[1], Δ[2], …, Δ[*n*] are called the **corner minors** of the matrix of quadratic form.

**Rank** of quadratic form is the number of non-zero coefficients *λ* [*i*] ≠ 0.

Let us introduce the following designations:

*   *n* [+]—number of positive coefficients of *λ* [*i*] > 0,

*   *n* [−]—number of negative coefficients of *λ* [*i*] < 0,

*   *n* [0]—number of coefficients equal to zero of *λ* [*i*] = 0.

The ordered set of integral non-negative numbers (*n* [+], *n* [−], *n* [0]) is called the **signature** of quadratic form.

The quadratic form *ω*(***x***) is referred to as **positively definite** , if for any non-zero ***x*** the inequality![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) &gt; 0 \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ46.png)(10.46)is fulfilled, and **negatively definite** , if *ω*(***x***) < 0 is fulfilled.The quadratic form *ω*(***x***) is referred to as **alternating** , if there exist such ***x*** [1] and ***x*** [2], that the following inequalities occur![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}_1) &gt;0,\quad \omega(\boldsymbol{x}_2) &lt; 0\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ47.png)(10.47)Sylvester’s^([^(43)](#fn43)) Criterion

*For the positive definiteness of the quadratic form* *ω*(***x***), *it is necessary and sufficient that all the primary minors of its matrix should be positive:* Δ[1] > 0, Δ[2] > 0, …, Δ[*n*] > 0.

*For the negative definiteness of the quadratic form* *ω*(***x***), *it is necessary and sufficient that the signs of the corner minors of its matrix should alternate, and* Δ[1] < 0.

The Law of Inertia

*The number of summands with positive (negative) coefficients of a quadratic form brought to the canonical form does not depend on the method used to obtain such a representation.*

Review Questions

1.  1.

    Define bilinear form.

2.  2.

    Enumerate the property of linearity of bilinear forms.

3.  3.

    What bilinear forms are called symmetric and positively defined?

4.  4.

    Define quadratic form.

5.  5.

    Explain why a matrix of an arbitrary quadratic form can always be deemed to be symmetric.

6.  6.

    What bilinear form is called polar to the quadratic form?

7.  7.

    How is the rank of a quadratic form determined?

8.  8.

    What is the difference between degenerate and nondegenerate quadratic forms?

9.  9.

    Explain the methods of bringing quadratic forms to diagonal form: Lagrange’s method and the Jacobi method.

10.  10.

    How are the corner minors of a matrix of quadratic form determined?

11.  11.

    Formulate Sylvester’s criterion.

12.  12.

    What is the law of inertia of quadratic forms?

Problems

1.  10.1.Which of the following functions *F*(***x***, ***y***) of the vectors ![ $$\boldsymbol {x}=(x_1,x_2)\in \mathbb {R}^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq46.png) and ![ $$\boldsymbol {y}=(y_1,y_2)\in \mathbb {R}^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq47.png) are bilinear forms?

    1.  (1)

        *F*(***x***, ***y***) = *x* [1] *y* [1] + *x* [2] *y* [2];

    2.  (2)

        ![ $$F(\boldsymbol {x},\boldsymbol {y}) = \sqrt {2}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq48.png);

    3.  (3)

        *F*(***x***, ***y***) = (*x* [1] − *y* [1])² − (*x* [2] − *y* [2])²;

    4.  (4)

        *F*(***x***, ***y***) = 4*x* [2] *y* [2].

2.  10.2.Find the bilinear form that is polar to the form:

    1.  (1)

        ![ $$x_1^2-2x_1x_2+3x_1x_3+7x_3^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq49.png);

    2.  (2)

        ![ $$-2x_1^2+3x_1x_3+x_2x_3$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq50.png);

    3.  (3)

        ![ $$3x_1x_3+x_2^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq51.png);

    4.  (4)

        ![ $$x_1^2+4x_1x_2+4x_1x_3-4x_2^2-2x_2x_3-x_3^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq52.png).

3.  10.3.Bring to the canonical form the quadratic form of three variables:

    1.  (1)

        ![ $$x_1^2+2x_1x_2+4x_1x_3-4x_3^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq53.png);

    2.  (2)

        *x* [1] *x* [2] + *x* [1] *x* [3] − 6*x* [2] *x* [3];

    3.  (3)

        ![ $$-2x_1^2-7x_1x_3$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq54.png);

    4.  (4)

        ![ $$x_1^2-4x_1x_2+12x_1x_3-x_2^2+4x_2x_3+3x_3^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq55.png).

4.  10.4.Bring to the canonical form the quadratic form of four variables:

    1.  (1)

        ![ $$x_1^2+2x_1x_2+2x_1x_3+2x_1x_4+3x_2^2+6x_2x_3+8x_2x_4+x_3^2+2x_3x_4+x_4^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq56.png);

    2.  (2)

        *x* [1] *x* [2] + *x* [1] *x* [4] + *x* [2] *x* [3] + *x* [3] *x* [4];

    3.  (3)

        ![ $$-5x_1^2+2x_1x_4+3x_2^2+x_2x_3-2x_2x_4-x_3^2+2x_3x_4+x_4^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq57.png);

    4.  (4)

        ![ $$x_1^2+x_1x_2+x_1x_3+x_1x_4+x_2^2+x_2x_3+x_2x_4+x_3^2+x_3x_4+x_4^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq58.png).

5.  10.5.Which of the following quadratic forms are positively definite, negatively definite and alternating?

    1.  (1)

        ![ $$x_1^2+x_1x_2+x_2^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq59.png);

    2.  (2)

        ![ $$x_1^2-9x_1x_2+x_2^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq60.png);

    3.  (3)

        *x* [1] *x* [2] + 2*x* [1] *x* [4] + 3*x* [2] *x* [3] + 4*x* [3] *x* [4];

    4.  (4)

        *x* [1] *x* [2] + *x* [3] *x* [4].

6.  ∗10.6.At what values of the real parameter *a* is the quadratic form:![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) = ax_1^2+2x_1x_2+(10-a)x_2^2 \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equ48.png)(10.48)

    positively definite and negatively definite?

7.  ∗10.7.

    Show that the form ![ $$\sum \limits _{i,j=1}^n \dfrac {x_i x_j}{i+j-1}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq61.png) is positively definite.

Answers and Solutions

1.  10.1

    *Answer:*

    The functions from items (1) and (4) are bilinear forms.

1.  10.2

    *Solution.*

    Use the formula ([10.14](#480021_1_En_10_Chapter.xhtml_Equ14)) for the polar form:

    1.  (1)![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) &amp;=\dfrac{1}{2}\big[ \omega(\boldsymbol{x}+\boldsymbol{y}) - \omega(\boldsymbol{x}) - \omega(\boldsymbol{y})\big]\\ &amp;= \dfrac{1}{2}\big[ (x_1+y_1)^2-2(x_1+y_1)(x_2+y_2)\\ &amp;\quad +3(x_1+y_1)(x_3+y_3) +7(x_3+y_3)^2 \\ &amp;\quad -(x_1^2-2x_1x_2+3x_1x_3+7x_3^2)-(y_1^2-2y_1y_2+3y_1y_3+7y_3^2) \big] \\ &amp;= x_1y_1 - x_1y_2 + \dfrac{3}{2}x_1y_3 - x_2y_1 + \dfrac{3}{2}x_3y_1 + 7 x_3y_3; \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equd.png)
    2.  (2)![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) &amp;=\dfrac{1}{2}\big[ -2(x_1+y_1)^2+3(x_1+y_1)(x_3+y_3)+(x_2+y_2)(x_3+y_3) \\ &amp;\quad -(-2x_1^2+3x_1x_3+x_2x_3)-(-2y_1^2+3y_1y_3+y_2y_3) \big] \\ &amp;= -2x_1y_1 + \dfrac{3}{2}x_1y_3 + \dfrac{1}{2}x_2y_3 + \dfrac{3}{2}x_3y_1 + \dfrac{1}{2}x_3y_2; \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Eque.png)
    3.  (3)![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y}) &amp;= \dfrac{1}{2}\big[ 3(x_1+y_1)(x_3+y_3)+(x_2+y_2)^2 \\ &amp;\quad -(3x_1x_3+x_2^2)-(3y_1y_3+y_2^2) \big] \\ &amp;= \dfrac{3}{2}x_1y_3 + x_2y_2 + \dfrac{3}{2}x_3y_1; \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equf.png)
    4.  (4)![ $$\displaystyle \begin{aligned} \mathcal{A}(\boldsymbol{x},\boldsymbol{y})&amp;=\dfrac{1}{2}\big[(x_1+y_1)(x_1+y_1)+4(x_1+y_1)(x_2+y_2)\\ &amp;\quad +4(x_1+y_1)(x_3+y_3)\\ &amp;\quad -4(x_2+y_2)^2-2(x_2+y_2)(x_3+y_3)-(x_3+y_3)(x_3+y_3) \\ &amp;\quad -(x_1^2+4x_1x_2+4x_1x_3-4x_2^2-2x_2x_3-x_3^2) \\ &amp;\quad -(y_1^2+4y_1y_2+4y_1y_3-4y_2^2-2y_2y_3-y_3^2) \big] \\ &amp; = x_1y_1 + 2x_1y_2 + 2x_1y_3 + 2x_2y_1 - x_2y_3 - 4x_2y_2\\ &amp;\quad + 2x_3y_1 - x_3y_2 - x_3y_3\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equg.png)

1.  10.3*Solution.*

    1.  (1)Transform the expression:![ $$\displaystyle \begin{aligned} &amp;x_1^2+2x_1x_2+4x_1x_3-4x_3^2 \\ &amp;\quad = x_1^2+2x_1(x_2+2x_3)+(x_2+2x_3)^2-(x_2+2x_3)^2-4x_3^2 \\ &amp;\quad = (x_1+x_2+2x_3)^2-(x_2+2x_3)^2-(2x_3)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equh.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1+x_2+2x_3,\\ y_2 = x_2+2x_3,\\ y_3 = 2x_3\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equi.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2-y_2^2-y_3^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equj.png)
    2.  (2)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} x_1 = x_1^{\prime}+x_2^{\prime},\\ x_2 = x_1^{\prime}-x_2^{\prime},\\ x_3 = x_3^{\prime}. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equk.png)Transform the expression:![ $$\displaystyle \begin{aligned} &amp;x_1x_2+x_1x_3-6x_2x_3 \\ &amp;\quad = (x_1^{\prime}+x_2^{\prime})(x_1^{\prime}-x_2^{\prime})+(x_1^{\prime}+x_2^{\prime})x_3^{\prime}-6(x_1^{\prime}-x_2^{\prime})x_3^{\prime} \\ &amp;\quad = (x_1^{\prime})^2-(x_2^{\prime})^2+x_1^{\prime}x_3^{\prime}+x_2^{\prime}x_3^{\prime}-6x_1^{\prime}x_3^{\prime}+6x_2^{\prime}x_3^{\prime} \\ &amp;\quad = (x_1^{\prime})^2-(x_2^{\prime})^2-5x_1^{\prime}x_3^{\prime}+7x_2^{\prime}x_3^{\prime} \\ &amp;\quad = (x_1^{\prime})^2-5x_1^{\prime}x_3^{\prime}+\left(\dfrac{5}{2}x_3^{\prime}\right)^2-\left(\dfrac{5}{2}x_3^{\prime}\right)^2+7x_2^{\prime}x_3^{\prime}-(x_2^{\prime})^2 \\ &amp;\quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)^2 + 7x_2^{\prime}x_3^{\prime} - (x_2^{\prime})^2 - \left(\dfrac{5}{2}x_3^{\prime}\right)^2 \\ &amp;\quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)^2-\left(x_2^{\prime}-\dfrac{7}{2}x_3^{\prime}\right)^2-\left(\dfrac{5}{2}x_3^{\prime}\right)^2-\left(\dfrac{7}{2}x_3^{\prime}\right)^2 \\ &amp;\quad = \left(x_1^{\prime}-\dfrac{5}{2}x_3^{\prime}\right)^2-\left(x_2^{\prime}-\dfrac{7}{2}x_3^{\prime}\right)^2+6(x_3^{\prime})^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equl.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1^{\prime}-\dfrac{5}{2}x_3^{\prime} = \dfrac{1}{2}(x_1+x_2-5x_3), \\ y_2 = x_2^{\prime}-\dfrac{7}{2}x_3^{\prime} = \dfrac{1}{2}(x_1-x_2-7x_3), \\ y_3 = \sqrt{6}x_3^{\prime}. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equm.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2-y_2^2+y_3^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equn.png)
    3.  (3)Transform the expression:![ $$\displaystyle \begin{aligned} &amp;-2x_1^2-7x_1x_3 \\ &amp;\quad = -\left(\sqrt{2}x_1\right)^2-7x_1x_3 - \left(\dfrac{7\sqrt{2}}{4}x_3\right)^2+\left(\dfrac{7\sqrt{2}}{4}x_3\right)^2 \\ &amp;\quad = \left(\sqrt{2}x_1+\dfrac{7\sqrt{2}}{4}x_3\right)^2+\left(\dfrac{7\sqrt{2}}{4}x_3\right)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equo.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = \sqrt{2x_1}+\dfrac{7\sqrt{2}}{4}x_3, \\ y_2 = \dfrac{7\sqrt{2}}{4}x_3\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equp.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} -y_1^2+y_2^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equq.png)
    4.  (4)Transform the expression:![ $$\displaystyle \begin{aligned} &amp; x_1^2-4x_1x_2+12x_1x_3-x_2^2+4x_2x_3+3x_3^2 \\ &amp;\quad = x_1^2-4x_1(x_2-3x_3)+(2x_2-6x_3)^2\\ &amp;\qquad -(2x_2-6x_3)^2-x_2^2+4x_2x_3+3x_3^2 \\ &amp;\quad = (x_1-2x_2+6x_3)^2-4x_2^2+24x_2x_3-36x_3^2-x_2^2+4x_2x_3+3x_3^2 \\ &amp;\quad = (x_1-2x_2+6x_3)^2-5x_2^2+28x_2x_3-33x_3^2 \\ &amp;\quad = (x_1-2x_2+6x_3)^2-\left(\sqrt{5}x_2\right)^2+28x_2x_3\\ &amp;\qquad -\left(\dfrac{14\sqrt{5}}{5}x_3\right)^2+\left(\dfrac{14\sqrt{5}}{5}x_3\right)^2-33x_3^2 \\ &amp;\quad = (x_1-2x_2+6x_3)^2-\left(\sqrt{5}x_2-\dfrac{14\sqrt{5}}{5}x_3\right)^2+\dfrac{31}{5}x_3^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equr.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1-2x_2+6x_3, \\ y_2 = \sqrt{5}\left(x_2-\dfrac{14}{5}x_3\right), \\ y_3 = \sqrt{\dfrac{31}{5}}x_3\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equs.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2-y_2^2+y_3^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equt.png)

1.  10.4*Solution.*

    1.  (1)Transform the expression:![ $$\displaystyle \begin{aligned} &amp; x_1^2+2x_1x_2+2x_1x_3+2x_1x_4+3x_2^2+6x_2x_3+8x_2x_4+x_3^2+2x_3x_4+x_4^2 \\ &amp;\quad = x_1^2+2x_1(x_2+x_3+x_4)+(x_2+x_3+x_4)^2-(x_2+x_3+x_4)^2\\ &amp;\qquad +3x_2^2+6x_2x_3+8x_2x_4+x_3^2+2x_3x_4+x_4^2 \\ &amp;\quad = (x_1+x_2+x_3+x_4)^2-x_2^2-2x_2x_3-2x_2x_4-x_3^2-2x_3x_4-x_4^2\\ &amp;\qquad +3x_2^2+6x_2x_3+8x_2x_4+x_3^2+2x_3x_4+x_4^2 \\ &amp;\quad = (x_1+x_2+x_3+x_4)^2+2x_2^2+4x_2x_3+6x_2x_4 \\ &amp;\quad = (x_1+x_2+x_3+x_4)^2 + \left(\sqrt{2}x_2\right)^2+2x_2(2x_3+3x_4)\\ &amp;\quad +\dfrac{1}{2}(2x_3+3x_4)^2-\dfrac{1}{2}(2x_3+3x_4)^2 \\ &amp;\quad = (x_1+x_2+x_3+x_4)^2+\left(\sqrt{2}x_2+\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4\right)^2\\ &amp;\qquad -\left(\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4\right)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equu.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1+x_2+x_3+x_4, \\ y_2 = \sqrt{2}x_2+\sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4, \\ y_3 = \sqrt{2}x_3+\dfrac{3\sqrt{2}}{2}x_4\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equv.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned}y_1^2+y_2^2-y_3^2.\end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equw.png)
    2.  (2)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} x_1 = x_1^{\prime}+x_2^{\prime}, \\ x_2 = x_1^{\prime}-x_2^{\prime}, \\ x_3 = x_3^{\prime}+x_4^{\prime}, \\ x_4 = x_3^{\prime}-x_4^{\prime}. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equx.png)Transform the expression:![ $$\displaystyle \begin{aligned} &amp; x_1x_2+x_1x_4+x_2x_3+x_3x_4 \\ &amp;\quad = (x_1^{\prime}+x_2^{\prime})(x_1^{\prime}-x_2^{\prime})+(x_1^{\prime}+x_2^{\prime})(x_3^{\prime}-x_4^{\prime})\\ &amp;\qquad +(x_1^{\prime}-x_2^{\prime})(x_3^{\prime}+x_4^{\prime})+(x_3^{\prime}+x_4^{\prime})(x_3^{\prime}-x_4^{\prime}) \\ &amp;\quad = (x_1^{\prime})^2-(x_2^{\prime})^2+2x_1^{\prime}x_3^{\prime}-2x_2^{\prime}x_4^{\prime}+(x_3^{\prime})^2-(x_4^{\prime})^2 \\ &amp;\quad = (x_1^{\prime})^2+2x_1^{\prime}x_3^{\prime}+(x_3^{\prime})^2-(x_2^{\prime})^2-2x_2^{\prime}x_4^{\prime}-(x_4^{\prime})^2 \\ &amp;\quad = (x_1^{\prime}+x_3^{\prime})^2-(x_2^{\prime}+x_4^{\prime})^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equy.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1^{\prime}+x_3^{\prime} = \dfrac{1}{2}(x_1+x_2+x_3+x_4), \\ {} y_2 = x_2^{\prime}+x_4^{\prime} = \dfrac{1}{2}(x_1-x_2+x_3-x_4). \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equz.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2-y_2^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equaa.png)
    3.  (3)Transform the expression:![ $$\displaystyle \begin{aligned} &amp;-5x_1^2+2x_1x_4+3x_2^2+x_2x_3-2x_2x_4-x_3^2+2x_3x_4+x_4^2 \\ &amp;\quad =x_4^2+2x_4(x_1-x_2+x_3)+(x_1-x_2+x_3)^2\\ &amp;\qquad -(x_1-x_2+x_3)^2-5x_1^2+3x_2^2+x_2x_3-x_3^2 \\ &amp;\quad = (x_1-x_2+x_3+x_4)^2-6x_1^2+2x_1x_2+2x_2^2-2x_1x_3+3x_2x_3-2x_3^2 \\ &amp;\quad = (x_1-x_2+x_3+x_4)^2-\left(\sqrt{6}x_1\right)^2+2x_1(x_2-x_3)-\left(\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)^2\\ &amp;\qquad +\left(\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)^2+2x_2^2+3x_2x_3-2x_3^2 \\ &amp;\quad = (x_1-x_2+x_3+x_4)^2-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)^2\\ &amp;\qquad +\dfrac{13}{6}x_2^2+\dfrac{8}{3}x_2x_3-\dfrac{11}{6}x_3^2 \\ &amp;\quad = (x_1-x_2+x_3+x_4)^2-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)^2\\ &amp;\qquad +\left(\sqrt{\dfrac{13}{6}}x_2\right)^2+\dfrac{8}{3}x_2x_3+\left(\dfrac{8\sqrt{78}}{78}x_3\right)^2- \left(\dfrac{8\sqrt{78}}{78}x_3\right)^2-\dfrac{11}{6}x_3^2 \\ &amp;\quad = (x_1-x_2+x_3+x_4)^2-\left(\sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3)\right)^2\\ &amp;\qquad +\left(\sqrt{\dfrac{13}{6}}x_2+\dfrac{8\sqrt{78}}{78}x_3\right)^2-\left(\sqrt{\dfrac{69}{26}}x_3\right)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equab.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1-x_2+x_3+x_4, \\ y_2 = \sqrt{6}x_1-\dfrac{\sqrt{6}}{6}(x_2-x_3), \\ y_3 = \sqrt{\dfrac{13}{6}}x_2+\dfrac{8\sqrt{78}}{78} x_3, \\ y_4 = \sqrt{\dfrac{69}{26}}x_3\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equac.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2-y_2^2+y_3^2-y_4^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equad.png)
    4.  (4)Transform the expression:![ $$\displaystyle \begin{aligned} &amp; x_1^2+x_1x_2+x_1x_3+x_1x_4+x_2^2+x_2x_3+x_2x_4+x_3^2+x_3x_4+x_4^2 \\ &amp;\quad = x_1^2+x_1(x_2+x_3+x_4)+\dfrac{1}{2}(x_2+x_3+x_4)^2-\dfrac{1}{2}(x_2+x_3+x_4)^2\\ &amp;\qquad +x_2^2+x_2x_3+x_2x_4+x_3^2+x_3x_4+x_4^2 \\ &amp;\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)^2+\dfrac{3}{4}x_2^2+\dfrac{1}{2}x_2x_3+\dfrac{1}{2}x_2x_4\\ &amp;\qquad +\dfrac{3}{4}x_3^2+\dfrac{1}{2}x_3x_4+\dfrac{3}{4}x_4^2 \\ &amp;\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)^2+\left(\dfrac{\sqrt{3}}{2}x_2\right)^2\\ &amp;\qquad +\dfrac{1}{2}x_2(x_3+x_4)+\left(\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)^2 \\ &amp;\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)^2+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)^2\\ &amp;\qquad +\dfrac{2}{3}x_3^2+\dfrac{1}{3}x_3x_4+\dfrac{2}{3}x_4^2\\ &amp;\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)^2+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)^2\\ &amp;\qquad +\left(\sqrt{\dfrac{2}{3}}x_3\right)^2+\dfrac{1}{3}x_3x_4+\left(\dfrac{\sqrt{6}}{12}x_4\right)^2-\left(\dfrac{\sqrt{6}}{12}x_4\right)^2+\dfrac{2}{3}x_4^2 \\ &amp;\quad = \left(x_1+\dfrac{1}{2}(x_2+x_3+x_4)\right)^2+\left(\dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4)\right)^2\\ &amp;\quad +\left(\sqrt{\dfrac{2}{3}}x_3+\dfrac{\sqrt{6}}{12}x_4\right)^2+\left(\dfrac{\sqrt{10}}{4}x_4\right)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equae.png)Change the variables:![ $$\displaystyle \begin{aligned} \begin{cases} y_1 = x_1+\dfrac{1}{2}(x_2+x_3+x_4), \\ y_2 = \dfrac{\sqrt{3}}{2}x_2+\dfrac{\sqrt{3}}{6}(x_3+x_4), \\ y_3 = \sqrt{\dfrac{2}{3}}x_3+\dfrac{\sqrt{6}}{12}x_4, \\ y_4 = \dfrac{\sqrt{10}}{4}x_4\. \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equaf.png)We obtain the quadratic form in the canonical form:![ $$\displaystyle \begin{aligned} y_1^2+y_2^2+y_3^2+y_4^2\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equag.png)

1.  10.5*Solution.*

    1.  (1)Write the matrix of quadratic form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; \dfrac{1}{2} \\ {} \dfrac{1}{2} &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equah.png)Use Sylvester’s criterion. For this, compute the corner minors:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 \end{vmatrix} = 1 &gt; 0,\quad \begin{vmatrix} 1 &amp; \dfrac{1}{2}\\ {} \dfrac{1}{2} &amp; 1 \end{vmatrix} = 1-\left(\dfrac{1}{2}\right)^2 &gt; 0\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equai.png)

        Therefore, the form is positively definite.

    2.  (2)Write the matrix of quadratic form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} 1 &amp; -\dfrac{9}{2} \\ {} -\dfrac{9}{2} &amp; 1 \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equaj.png)Use Sylvester’s criterion. For this, compute the corner minors:![ $$\displaystyle \begin{aligned} \begin{vmatrix} 1 \end{vmatrix} = 1 &gt; 0,\quad \begin{vmatrix} 1 &amp; -\dfrac{9}{2} \\ {} -\dfrac{9}{2} &amp; 1 \end{vmatrix} = 1-\left(\dfrac{9}{2}\right)^2&lt;0\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equak.png)

        Therefore, the form is alternating.

    3.  (3)

        Assume that *x* [3] = *x* [4] = 0\. In this case, only one non-zero summand *x* [1] *x* [2] remains in the quadratic form. It is obvious that this summand can take both positive and negative values. Therefore, the form is alternating.

    4.  (4)

        Assume that *x* [3] = 0\. In this case, only one non-zero summand *x* [1] *x* [2] remains in the quadratic form. It is obvious that this summand can be both positive and negative. Therefore, the form is alternating.

1.  10.6

    *Solution.*

    Write the matrix of quadratic form:![ $$\displaystyle \begin{aligned} \begin{bmatrix} a &amp; 1\\ 1 &amp; 10-a \end{bmatrix}. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equal.png)Use Sylvester’s criterion. For this, compute the corner minors:![ $$\displaystyle \begin{aligned} \begin{vmatrix} a \end{vmatrix} = a;\quad \begin{vmatrix} a &amp; 1\\ 1 &amp; 10-a \end{vmatrix} = a(10-a)-1\. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equam.png)In order for the form to be positively definite, it is necessary and sufficient that both determinants should be positive:![ $$\displaystyle \begin{aligned} \begin{cases} a&gt;0,\\ a(10-a)-1&gt;0; \end{cases}\Rightarrow \begin{cases} a&gt;0,\\ a^2-10a+1&lt;0; \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equan.png)![ $$\displaystyle \begin{aligned}\Rightarrow \begin{cases} a&gt;0,\\ a\in \left(5-2\sqrt{6}, 5+2\sqrt{6}\right). \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equao.png)In order for the form to be negatively definite, it is necessary and sufficient that the corner minor of the first order should be negative, and that of the second order should be positive:![ $$\displaystyle \begin{aligned} \begin{cases} a&lt;0,\\ a\in \left(5-2\sqrt{6}, 5+2\sqrt{6}\right). \end{cases} \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equap.png)

    This system is inconsistent; therefore, the form cannot be negatively definite at any values of *a*.

    Consider the cases when the corner minors are equal to zero:![ $$\displaystyle \begin{aligned} a = 0,\quad \omega(\boldsymbol{x}) = 2x_1x_2+10x_2^2; \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equaq.png)*ω*(***x***) can take a negative value, for example, at *x* [1] = −10, *x* [2] = 1;![ $$\displaystyle \begin{aligned} a = 5-2\sqrt{6}, \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equar.png)![ $$\displaystyle \begin{aligned} \omega(\boldsymbol{x}) &amp;= \left(5-2\sqrt{6}\right)x_1^2+2x_1x_2+\left(5+2\sqrt{6}\right)x_2^2 \\ &amp;= \left(\sqrt{5-2\sqrt{6}}x_1\right)^2+2x_1x_2+\left(\sqrt{5+2\sqrt{6}}x_2\right)^2 \\ &amp;= \left(\sqrt{5-2\sqrt{6}}x_1+\sqrt{5+2\sqrt{6}}x_2\right)^2\. \end{aligned} $$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equas.png)

    It is clear that ∀***x*** ≠ ***0*** the inequality *ω*(***x***) > 0 is fulfilled.

    At ![ $$a = 5+2\sqrt {6}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq62.png), the reasoning is similar.

    We obtain the final answer: the form is positively definite if and only if ![ $$a\in \left [5-2\sqrt {6}, 5+2\sqrt {6}\right ]$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq63.png).

1.  10.7

    *Solution.*

    Transform the expression, having introduced integration by the auxiliary variable *t*:![ $$\displaystyle \begin{aligned} \sum_{i,j=1}^n \dfrac{x_i x_j}{i+j-1} = \sum_{i,j=1}^n \int\limits_{0}^{1}x_i x_j t^{i+j-2}dt = \int\limits_{0}^{1}\Big(\sum_{i=1}^n x_i t^{i-1}\Big)^2dt. \end{aligned}$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_Equat.png)

    As is easy to see, the expression ![ $$\Big (\sum \limits _{i=1}^n x_i t^{i-1}\Big )^2$$ ](images/480021_1_En_10_Chapter/480021_1_En_10_Chapter_TeX_IEq64.png) is always greater than zero at the non-zero values of *x* [1], *x* [2], …, *x* [*n*] and *t* > 0.

    The initial quadratic form is positively definite, since it is the integral of the positively definite form.

Footnotes[1](#480021_1_En_10_Chapter.xhtml_Fn1_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_11](https://doi.org/10.1007/978-3-030-61541-3_11)

# 11. Curves of the Second Order

Sergei Kurgalin^([1](#480021_1_En_11_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_11_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, RussiaThe general **equation of curve of the second order** has the form![ $$\displaystyle \begin{aligned} Ax^2 + 2Bxy + Cy^2 + 2Dx + 2Ey + F = 0, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ1.png)(11.1)where the real coefficients *A*, *B*, *C* are not equal to zero simultaneously.

The expression *Ax* ² + 2*Bxy* + *Cy* ² is referred to as the **quadratic term** of the equation of this curve, 2*Dx* + 2*Ey* is referred to as the **linear term** , and *F* is referred to as the **constant term** .

In the so-called **canonical system of coordinates** , the equation of curve of the second order takes the simplest **canonical** form [[8](#480021_1_En_11_Chapter.xhtml_CR8)].

Let us consider the classification of curves of the second order based on their canonical form.

## 11.1 Ellipse

**Ellipse** is a curve of the second order that in some Cartesian rectangular system of coordinates is defined by the equation![ $$\displaystyle \begin{aligned} \dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1,{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ2.png)(11.2)where ![ $$a\geqslant b&gt;0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq1.png). The numbers *a* and *b* are referred to as the **major**   and **minor semiaxes**   of the ellipse, respectively.The points (±*a*, 0) and (0, ±*b*) are called the **vertices** of the ellipse, and (±*c*, 0), where ![ $$c=\sqrt {a^2-b^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq2.png), are its **foci**  . We will denote the foci by *F* [1] and *F* [2]. Figure [11.1](#480021_1_En_11_Chapter.xhtml_Fig1) schematically shows an ellipse in the canonical system of coordinates.![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig1_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig1_HTML.png)

Fig. 11.1

Ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq3.png). The directrices *x* = ±*a*∕*ε* are shown by the dotted lines

In case of equality of the constants *a* = *b*, the ellipse degenerates into a **circle** .

From the geometrical point of view, the ellipse is a set of points of a plane, for each of which the sum of distances to two specified points *F* [1] and *F* [2] (foci) is constant and equal to 2*a* > *F* [1] *F* [2]. The **focal distance** , i.e. the distance between *F* [1] and *F* [2], is equal to 2*c*.

The non-negative number *ε* = *c*∕*a* < 1 defines the degree of “compression” of the ellipse on the abscissa axis and is referred to as **eccentricity** . The greater is the value *ε*, the more pronounced is the “compression” (see Fig. [11.2](#480021_1_En_11_Chapter.xhtml_Fig2)). As is easy to see, the eccentricity of the circle is equal to ![ $$\varepsilon =\sqrt {a^2-b^2}/a=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq4.png). In this connection, we can say that the ellipse is obtained from the circle through its compression on the *Ox*-axis, when the ordinates of all its points decrease in the same proportion *b*∕*a*.![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig2_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig2_HTML.png)

Fig. 11.2

Ellipses with different eccentricities: *ε* = 0 (solid line), *ε* = 0.7 (dotted line), *ε* = 0.9 (dash-and-dot line)

Theorem 11.1*The distance from an arbitrary point P*(*x*, *y*)*, which belongs to the ellipse, to each focus, is equal to*![ $$\displaystyle \begin{aligned} r_1= PF_1 = a - \varepsilon x,\quad r_2 = PF_2 = a + \varepsilon x. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ3.png)(11.3)

The ellipse has two **directrices** — the straight lines of the form *x* = ±*a*∕*ε*. They are shown in Fig. [11.1](#480021_1_En_11_Chapter.xhtml_Fig1) as dotted lines. Directrices are not defined for the circle. The directrix and the focus that lie on the same side of the axis *Oy* will be considered to be corresponding to each other.

Theorem 11.2

*For any point that belongs to the ellipse, the ratio of its distance to the focus to its distance to the corresponding directrix is equal to the eccentricity of the ellipse.*

Let us consider the mutual arrangement of the ellipse and the straight line. An arbitrary straight line either does not intersect the ellipse or intersects it at one or two points. If there is the only common point, such a straight line is a **tangent** . Exactly one tangent passes through any point on the ellipse.

The equation of tangent to the ellipse at the point *P* [0](*x* [0], *y* [0]) has the form:![ $$\displaystyle \begin{aligned} \dfrac{xx_0}{a^2}+\dfrac{yy_0}{b^2}=1.{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ4.png)(11.4)

The ellipse has the following **optical property** : the light beams originating from one focus, after mirror reflection from the ellipse, pass through another focus, i.e. focus on it. This explains the origin of the term “focus” borrowed from optics.

Example 11.1

Let us find the intersection points of the coordinate axes and the tangent drawn to the ellipse ![ $$\dfrac {x^2}{9}+\dfrac {y^2}{4}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq5.png) at the point with the coordinates ![ $$(3/2,\sqrt {3})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq6.png).

SolutionDenote the tangency point by *P* [0] and verify that it belongs to the ellipse:![ $$\displaystyle \begin{aligned} \dfrac{(3/2)^2}{9}+\dfrac{(\sqrt{3})^2}{4}=1,\text{ or }1=1~\text{--- true.} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ5.png)(11.5)Taking into account that the semiaxes of the ellipse are equal to *a* = 3 and *b* = 2, substitute the coordinates *P* [0](*x* [0], *y* [0]) into the equation of tangent ([11.4](#480021_1_En_11_Chapter.xhtml_Equ4)):![ $$\displaystyle \begin{aligned} \dfrac{(3/2)x}{9}+\dfrac{\sqrt{3}y}{4}=1\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ6.png)(11.6)Therefore, the general equation of straight line has the form ![ $$2x+3\sqrt {3}y-12=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq7.png) (see Fig. [11.3](#480021_1_En_11_Chapter.xhtml_Fig3)). The intersection points of this line with the coordinate axes are (6, 0) and ![ $$(0,4/\sqrt {3})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq8.png). ![ $$\square $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq9.png)![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig3_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig3_HTML.png)

Fig. 11.3

To the Example [11.1](#480021_1_En_11_Chapter.xhtml_FPar3) The ellipse ![ $$\dfrac {x^2}{9}+\dfrac {y^2}{4}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq10.png) and the tangent to it at the point ![ $$P_0(3/2, \sqrt {3})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq11.png)

The idea of the ellipse as the compressed circle results in an alternative method of specifying the ellipse **in parametric form** .

Transform the coordinates in accordance with the formulae![ $$\displaystyle \begin{aligned} x'=x,\quad y'=\dfrac{b}{a}y.{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ7.png)(11.7)After such a transformation, the circle *x* ² + *y* ² = *a* ², in the new system of coordinates, turns into the ellipse ![ $$\dfrac {(x')^2}{a^2}+\dfrac {(y')^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq12.png). As is known, for example, from the course of mathematical analysis [[76](#480021_1_En_11_Chapter.xhtml_CR76)], any circle can be specified in parametric form as![ $$\displaystyle \begin{aligned} \begin{cases} x = a\cos t,\\ y = a\sin t, \end{cases} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ8.png)(11.8)where the real number *t* takes the values that belong to the interval [0, 2*π*).From ([11.7](#480021_1_En_11_Chapter.xhtml_Equ7)) follows that the parametric representation of the ellipse with the semiaxes *a* and *b* will have the form:![ $$\displaystyle \begin{aligned} \begin{cases} x = a\cos t,\\ y = b\sin t, \end{cases} \text{ where } 0\leqslant t &lt; 2\pi. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ9.png)(11.9)The parameter *t* is referred to as the **anomaly of eccentricity** .

## 11.2 Hyperbola

**Hyperbola** is a curve of the second order, which in some Cartesian rectangular system of coordinates is defined by the equation![ $$\displaystyle \begin{aligned} \dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=1, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ10.png)(11.10)where *a*, *b* > 0 (see Fig. [11.4](#480021_1_En_11_Chapter.xhtml_Fig4)). The numbers *a* and *b* are called **real** and **imaginary semiaxes** of the hyperbola, respectively.![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig4_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig4_HTML.png)

Fig. 11.4

Hyperbola ![ $$\dfrac {x^2}{a^2}-\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq13.png). The asymptotes ![ $$y=\pm \dfrac {b}{a}x$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq14.png) are shown by thin solid lines, the directrices ![ $$x=\pm \dfrac {a}{\varepsilon }$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq15.png)—by dotted lines

Unlike the ellipse, which is a connected curve, the hyperbola consists of two connected components: left and right branches  (sheets of the hyperbola).

**Vertices** of hyperbola are the points (±*a*, 0). **Foci** of hyperbola are the points *F* [1](−*c*, 0) and *F* [2](*c*, 0), where ![ $$c=\sqrt {a^2+b^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq16.png).

A hyperbola has **asymptotes** ![ $$y=\pm \dfrac {b}{a}x$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq17.png) that define the run of the curve for infinitely great values of coordinates.

A hyperbola contains only those points of Cartesian plane, the modulus of the difference of distances of each of which to the two given points *F* [1] and *F* [2] (foci) is constant and equal to 2*a* < *F* [1] *F* [2]. The focal distance is equal to 2*c*.

For the hyperbola, a concept of **eccentricity** *ε* = *c*∕*a* > 1 is also introduced.

Theorem 11.3*The distances r* [1] *, r* [2] *from an arbitrary point P*(*x*, *y*) *of the hyperbola to each focus are equal*![ $$\displaystyle \begin{aligned} r_1 = PF_1 = \mathit{\text{abs}}(a - \varepsilon x),\quad r_2 = PF_2 = \mathit{\text{abs}}(a + \varepsilon x). \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ11.png)(11.11)

The **directrices** of the hyperbola are specified in the canonical system of coordinates by the equations ![ $$x=\dfrac {a}{\varepsilon }$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq18.png) and ![ $$x=-\dfrac {a}{\varepsilon }$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq19.png) (see Fig. [11.4](#480021_1_En_11_Chapter.xhtml_Fig4), where the directrices are shown by dotted lines). The directrix and the focus that lie one the same side of the axis *Oy* will be considered to be corresponding to each other.

Theorem 11.4

*For an arbitrary point that lies on the hyperbola, the ratio of its distance to the focus to the distance to the corresponding directrix is equal to the eccentricity of the hyperbola.*

The equation of tangent  to hyperbola at the point *P* [0](*x* [0], *y* [0]) has the form:![ $$\displaystyle \begin{aligned} \dfrac{xx_0}{a^2}-\dfrac{yy_0}{b^2}=1\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ12.png)(11.12)

**Optical property of hyperbola** : the light from the source situated at one of the hyperbola’s foci is reflected by the second branch of the hyperbola so that the continuations of reflections of the beams intersect at the second focus.

Both for the ellipse and the hyperbola, in the canonical system of coordinates, the origin of coordinates *O*(0, 0) is the centre of symmetry of the curve, this is why the ellipse and the hyperbola belong to the class of **central** curves.

In conclusion of the section devoted to the hyperbola, we will provide its representation in parametric form:![../images/480021_1_En_11_Chapter/480021_1_En_11_Equ13_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Equ13_HTML.png)(11.13)where ![ $$t\in \mathbb {R}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq20.png), ![ $$\cosh x=(e^x+e^{-x})/2$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq21.png) is the hyperbolic cosine, and ![ $$\sinh x=(e^x-e^{-x})/2$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq22.png) is the hyperbolic sine. In the first equation of this system, the sign “+ ” corresponds to the right branch of the hyperbola, and the sign “−” corresponds to the left branch.

## 11.3 Parabola

Parabola is the noncentral curve of the second order, defined by the canonical equation in Cartesian rectangular system of coordinates![ $$\displaystyle \begin{aligned} y^2=2px, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ14.png)(11.14)where *p* > 0 is the **focal parameter** of the parabola, or simply the **parameter** .The **vertex** of the parabola is the origin of coordinates (0, 0), the **focus** is the point *F*(*p*∕2, 0). The **directrix** of the parabola is the straight line specified by the equation *x* = −*p*∕2 (see Fig. [11.5](#480021_1_En_11_Chapter.xhtml_Fig5)).![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig5_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig5_HTML.png)

Fig. 11.5

Parabola *y* ² = 2*px*. The directrix *x* = −*p*∕2 is shown by a dotted line

From the geometrical point of view, the parabola is the set of the points of the plane, for each of which the distance to the focus *F* is equal to the distance to the directrix. The distance from the focus to the directrix is equal to the parameter.

Theorem 11.5*The distance from the point P*(*x*, *y*) *lying on the parabola to its focus is equal to*![ $$\displaystyle \begin{aligned} r = x + p/2\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ15.png)(11.15)

The parabola is assigned the eccentricity equal to one.

For the parabola, the analogue of theorems [11.2](#480021_1_En_11_Chapter.xhtml_FPar2) and [11.4](#480021_1_En_11_Chapter.xhtml_FPar5) repeats its geometrical property, which allows formulating the following generalized statement.

Theorem 11.6

*For an arbitrary point that lies on the ellipse, hyperbola or parabola, the ratio of the distance from this point to the focus to the distance to the corresponding directrix (to the only directrix in case of parabola) is equal to the eccentricity of the curve.*

The equation of tangent  to parabola at the point *P* [0](*x* [0], *y* [0]) has the form:![ $$\displaystyle \begin{aligned} yy_0=p(x+x_0). \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ16.png)(11.16)

**Optical property of parabola** : the light beams originating from the focus, after mirror reflection from the parabola, will be directed parallel to its axis of symmetry. Note that this property of parabola underlies the arrangement of parabolic mirrors and parabolic antennas.

## 11.4 Degenerate Curves

Among the **degenerate** curves of the second order are the curves whose canonical form is different from the equation of ellipse, parabola or hyperbola. There exist the following types of such curves: imaginary ellipse, pair of intersecting lines, pair of imaginary intersecting lines, pair of parallel lines, pair of imaginary parallel lines and pair of coincident lines. Thus, **nondegenerate** curves of the second order are ellipse, hyperbola and parabola (and they alone).

### 11.4.1 Imaginary Ellipse

Imaginary ellipse is described in the canonical system of coordinates by the equation![ $$\displaystyle \begin{aligned} \dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=-1, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ17.png)(11.17)where ![ $$a\geqslant b &gt; 0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq23.png).

Since the sum of squares of real numbers cannot be equal to a negative number, this curve contains no points. The term “imaginary ellipse” is associated with the fact that when changing the variables *x′* = *ix*, *y′* = *iy*, where ![ $$i=\sqrt {-1}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq24.png), in the new coordinates we obtain the equation of ellipse ([11.2](#480021_1_En_11_Chapter.xhtml_Equ2)).

### 11.4.2 Pair of Intersecting Lines

The equation of the form![ $$\displaystyle \begin{aligned} \dfrac{x^2}{a^2}-\dfrac{y^2}{b^2}=0{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ18.png)(11.18)corresponds to the pair of intersecting lines. Their intersection point is the origin of coordinates.Having written the Eq. ([11.18](#480021_1_En_11_Chapter.xhtml_Equ18)) in the form![ $$\displaystyle \begin{aligned} \left(\dfrac{x}{a}-\dfrac{y}{b}\right)\left(\dfrac{x}{a}+\dfrac{y}{b}\right)=0, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ19.png)(11.19)we conclude that it is satisfied by all points of two lines *y* = *bx*∕*a* and *y* = −*bx*∕*a* intersecting at the origin of coordinates.

### 11.4.3 Pair of Imaginary Intersecting Lines

Pair of imaginary intersecting lines is described by the equation![ $$\displaystyle \begin{aligned} \dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=0\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ20.png)(11.20)

The sum of squares is equal to zero if and only if each of the summands is equal to zero: ![ $$\dfrac {x}{a}=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq25.png) and ![ $$\dfrac {y}{b}=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq26.png), i. e. *x* = *y* = 0\. This condition specifies the only point that coincides with the origin of coordinates.

### 11.4.4 Pair of Parallel Lines

The equation![ $$\displaystyle \begin{aligned} x^2-a^2=0, \text{ where }a\neq 0, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ21.png)(11.21)defines two parallel vertical lines *x* = *a* and *x* = −*a*.

### 11.4.5 Pair of Imaginary Parallel Lines

The curve of the second order, specified in the canonical system of coordinates by the equation![ $$\displaystyle \begin{aligned} x^2+a^2=0 \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ22.png)(11.22)under condition *a* ≠ 0, contains no real points.

### 11.4.6 Pair of Coincident Lines

And the final type of the general equation of curve of the second order is![ $$\displaystyle \begin{aligned} x^2=0\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ23.png)(11.23)This equation is satisfied by the coordinates of all points lying on the ordinate axis.

As a result, based on the canonical form of curves of the second order, they are subdivided into nine above classes, the most practically important being ellipse, hyperbola and parabola.

## 11.5 Algorithms for Computing the Coordinates of the Tangent Points of Second Order Curve and the Straight Line

Consider a nondegenerate curve of the second order, for example, the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq27.png), and an arbitrary point of Cartesian plane *P* [1](*x* [1], *y* [1]). Let us provide the algorithm that computes the coordinates of the tangency points of the said curve and the lines passing through *P* [1] (see Fig. [11.6](#480021_1_En_11_Chapter.xhtml_Fig6))  .![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig6_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig6_HTML.png)

Fig. 11.6

Tangents to the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq28.png), passing through a point *P* [1]

We will begin with deducing the analytical relations for the coordinates of the sought points. Denote the tangency points by *T* [1](*x* [*t*1], *y* [*t*1]) and *T* [2](*x* [*t*2], *y* [*t*2]). In Chap. [7](#480021_1_En_7_Chapter.xhtml) “Equation of a Straight Line on a Plane” it is shown that the equation of the family of lines passing through the set point *P*(*x* [1], *y* [1]) can be written in the form *y* − *y* [1] = *k*(*x* − *x* [1]), where *k* < *∞* is the slope. The case of a vertical tangent will be discussed separately.

It is known that the tangent to the ellipse intersects it exactly at one point (see page 359). Therefore, the unknown slope *k* takes such a value that the nonlinear system of equations![ $$\displaystyle \begin{aligned} \begin{cases} y-y_1 = k(x-x_1),\\ \dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1 \end{cases} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ24.png)(11.24)has a unique solution. Having substituted the first equation of this system into the second one, we obtain the quadratic equation![ $$\displaystyle \begin{aligned} (a^2k^2+b^2)x^2 - 2a^2k(kx_1-y_1)x + a^2(kx_1-y_1)^2 - a^2b^2 = 0\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ25.png)(11.25)The necessary and sufficient condition for the quadratic equation to have the only root is the discriminant’s equality to zero![ $$\displaystyle \begin{aligned} D &amp;= a^4k^2(kx_1-y_1)^2 + a^2\left(a^2k^2+b^2\right)\left(b^2-(kx_1-y_1)^2\right) \\ &amp;= a^2b^2\left(a^2k^2+b^2-(kx_1-y_1)^2\right) = 0\. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ26.png)(11.26)Solution of the equation *D* = 0 relative to the variable *k* allows writing the values of the slope:![ $$\displaystyle \begin{aligned} k=\dfrac{x_1y_1\pm\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2-a^2}. \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ27.png)(11.27)Further, let us consider three cases depending on the mutual arrangement of the point *P* [1] and the ellipse.

1.  1.

    The point *P* [1] lies inside the ellipse, i.e. ![ $$\dfrac {x_1^2}{a^2}+\dfrac {y_1^2}{b^2}&lt;1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq29.png). The radical expression ![ $$x_1^2b^2+y_1^2a^2-a^2b^2$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq30.png) in ([11.27](#480021_1_En_11_Chapter.xhtml_Equ27)) is negative, and there are no real *k* in this case. Therefore, it is impossible to draw a tangent through the point *P* [1], which is situated inside the ellipse.

2.  2.

    The point *P* [1] lies on the ellipse, i.e. ![ $$\dfrac {x_1^2}{a^2}+\dfrac {y_1^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq31.png). Then the Eq. ([11.26](#480021_1_En_11_Chapter.xhtml_Equ26)) has the only root ![ $$k=\dfrac {x_1y_1}{x_1^2-a^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq32.png), and *P* [1] is a tangency point.

3.  3.The point *P* [1] lies outside the ellipse, ![ $$\dfrac {x_1^2}{a^2}+\dfrac {y_1^2}{b^2}&gt;1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq33.png). In this case, there are two possible values of *k* that satisfy two tangents. We will find the coordinates of the tangency points by substituting ([11.27](#480021_1_En_11_Chapter.xhtml_Equ27)) into the Eq. ([11.25](#480021_1_En_11_Chapter.xhtml_Equ25)):![ $$\displaystyle \begin{aligned} x_{t1,2} = \dfrac{a^2k(kx_1-y_1)}{b^2+a^2k^2},\quad y_{t1,2} = -\dfrac{b^2(kx_1-y_1)}{b^2+a^2k^2}.{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ28.png)(11.28)

Now, let us consider a special case when *x* [1] = ±*a*, and one of the tangents is vertical (see Fig. [11.7](#480021_1_En_11_Chapter.xhtml_Fig7)).![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig7_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig7_HTML.png)

Fig. 11.7

Tangents to the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq34.png), when one of the them is vertical

In this case, one of the tangency points has the coordinates (*a*, 0) or (−*a*, 0), and the second one is computed based on the equation *D* = 0, which leads to the condition ![ $$k=\pm \dfrac {y_1^2-b^2}{2ay_1}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq35.png) and, consequently, to the coordinates ![ $$\Big (\!\pm {}a\dfrac {b^2-y_1^2}{b^2+y_1^2},\dfrac {2b^2y_1}{b^2+y_1^2}\Big )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq36.png), if *y* [1] ≠ 0, and to the equation *x* = ±*a*, if *y* [1] = 0.

As a result, we formulate the algorithm for finding the coordinates of the tangency points of the straight line and the ellipse.

1.  1.

    If ![ $$\dfrac {x_1^2}{a^2}+\dfrac {y_1^2}{b^2}&lt;1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq37.png), then there are no tangency points.

2.  2.

    If ![ $$\dfrac {x_1^2}{a^2}+\dfrac {y_1^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq38.png), then there is the only tangency point (*x* [1], *y* [1]).

3.  3.

    If *x* [1] = ±*a*, then there are two tangency points

(*x* [1], 0) and ![ $$\Big (\!\pm {}a\dfrac {b^2-y_1^2}{b^2+y_1^2}, \dfrac {2b^2y_1}{b^2+y_1^2}\Big )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq39.png).

In all other cases, *k* [1] and *k* [2] are calculated by the formulae:![ $$\displaystyle \begin{aligned} k_1=\dfrac{x_1y_1+\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2-a^2}, k_2=\dfrac{x_1y_1-\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2-a^2}, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ29.png)(11.29)and the sought tangency points will have the coordinates:![ $$\displaystyle \begin{aligned} \left( \dfrac{a^2k_1(k_1x_1-y_1)}{b^2+a^2k_1^2}, -\dfrac{b^2(k_1x_1-y_1)}{b^2+a^2k_1^2} \right)\!,\; \left( \dfrac{a^2k_2(k_2x_1-y_1)}{b^2+a^2k_2^2}, -\dfrac{b^2(k_2x_1-y_1)}{b^2+a^2k_2^2} \right). \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ30.png)(11.30)Example 11.2

Let us apply the above algorithm to the values of the parameters *a* = 8, *b* = 5 and *P* [1](6, 5). We obtain the coordinates of the two points of tangency: ![ $$T_1\bigg (\dfrac {192}{25},\dfrac {7}{5}\bigg )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq40.png) and *T* [2](0, 5). ![ $$\square $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq41.png)

Review Questions

1.  1.

    Write the general equation of a curve of the second order.

2.  2.

    What curve is called an ellipse?

3.  3.

    What is the eccentricity of an ellipse?

4.  4.

    Define directrices of an ellipse.

5.  5.

    Tell about the optical property of an ellipse.

6.  6.

    What curve is called hyperbola?

7.  7.

    What is the eccentricity of a hyperbola?

8.  8.

    Define directrices of a hyperbola.

9.  9.

    Tell about the optical property of a hyperbola.

10.  10.

    What curve is called parabola?

11.  11.

    What is the eccentricity of a parabola?

12.  12.

    How are directrices of a parabola defined.

13.  13.

    Tell about the optical property of a parabola.

14.  14.

    Write the equation of a tangent to ellipse, hyperbola and parabola.

15.  15.

    What curves of the second order are referred to as degenerate ones?

Problems

1.  11.1.

    For the ellipse ![ $$\dfrac {x^2}{18}+\dfrac {y^2}{9}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq42.png), compute the eccentricity and write the equation of directrices.

2.  11.2.Find the shortest distance from the ellipse ![ $$\dfrac {x^2}{4}+\dfrac {y^2}{3}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq43.png) to the line:

    1.  (1)

        *x* + 2*y* − 5 = 0;

    2.  (2)

        2*x* + *y* − 5 = 0.

3.  11.3.

    The ellipse *x* ² + 4*y* ² = 5 is given. Find the equation of the line that is tangent to this ellipse at the point with the coordinates *x* = 1, *y* = −1.

4.  11.4.

    Find the angle between the tangents drawn from the point (−8, 2) to the ellipse ![ $$\dfrac {x^2}{24}+\dfrac {y^2}{12}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq44.png).

5.  ∗11.5.

    From what points of Cartesian coordinate plane is the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq45.png) seen at a right angle?

6.  11.6.

    The semiaxes of an **equilateral hyperbola** are equal: *a* = *b*. Find the eccentricity of the equilateral hyperbola.

7.  11.7.

    Find the angle between the asymptotes to the hyperbola ![ $$\dfrac {x^2}{a^2}-\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq46.png).

8.  11.8.

    Find the distance from the point (4, 0) to the curve *y* ² − 2*x* = 0.

9.  11.9.

    Write the equation of tangent to the parabola *y* ² = 5*x* at the point nearest to the point *M* [0](2, 1∕2).

10.  11.10.

    The representation of hyperbola in parametric form ([11.13](#480021_1_En_11_Chapter.xhtml_Equ13)) has a disadvantage consisting in that its left and right branches  are described by different expressions with different signs. Find the parametric specification of hyperbola that does not have the said disadvantage.

11.  ∗11.11.

    Assume that it is known that the line *Ax* + *By* + *C* = 0 is tangent to the ellipse whose focal distance is equal to 2*c*. Set up the equation of this ellipse.

12.  11.12.

    Find at what points the line − 3*x* + 3*y* − 2 = 0 and the ellipse ![ $$\dfrac {x^2}{2}+\dfrac {y^2}{4}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq47.png) intersect.

13.  11.13.

    At what points do the line ![ $$x - 3y - 2 + 3\sqrt {3} = 0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq48.png) and the hyperbola *x* ² − *y* ² = 1 intersect?

14.  11.14.

    At what points do the line ![ $$x+y-5\sqrt {5}=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq49.png) and the parabola *y* ² = 6*x* intersect?

15.  11.15.

    The eccentricity of Mercury’s orbit is equal to 0.2; the major semiaxis is equal to 0.39 astronomical units (a. u.). Compute the greatest and the least distances of the planet from the Sun.

16.  11.16.

    The eccentricity of the Earth’s orbit is equal to 0.017; the major semiaxis is equal to one astronomical unit. What are the greatest and the least distances from the Earth to the Sun?

17.  11.17.

    Assume that it is known that the eccentricity of the ellipse is *ε* = 1∕2\. In the canonical system of coordinates, one of its directrices is specified by the equation *x* = 12\. Compute the distance in this coordinate system from the point *M* [1] of the ellipse with the abscissa equal to − 1 to the focus unilateral with this directrix.

18.  11.18.

    Assume that it is known that the eccentricity of the hyperbola is *ε* = 3∕2\. In the canonical system of coordinates, one of its directrices is specified by the equation *x* = −4\. Compute the distance from the point *N* [1] of the hyperbola with the ordinate equal to 9 to the focus unilateral with this directrix.

19.  ∗11.19.Find the area of the regions bounded by the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq50.png) and the right branch of the hyperbola ![ $$\dfrac {x^2}{\alpha ^2}-\dfrac {y^2}{\beta ^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq51.png) (see Fig. [11.8](#480021_1_En_11_Chapter.xhtml_Fig8), where the said region is colour-highlighted).![../images/480021_1_En_11_Chapter/480021_1_En_11_Fig8_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Fig8_HTML.png)

    Fig. 11.8

    The region bounded by the ellipse and the right branch of the hyperbola

Answers and Solutions

1.  11.1

    *Solution.*

    The semiaxes of the ellipse are equal to ![ $$a=\sqrt {18}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq52.png) and *b* = 3\. Compute the eccentricity of the ellipse:![ $$\displaystyle \begin{aligned} \varepsilon = \dfrac{c}{a} = \dfrac{\sqrt{a^2-b^2}}{a} = \dfrac{\sqrt{18-9}}{\sqrt{18}}=\dfrac{1}{\sqrt{2}}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equb.png)Write the equations of directrices:![ $$\displaystyle \begin{aligned} x =\pm\dfrac{a}{\varepsilon}\;\text{ or }\; x = \pm 6\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equc.png)

1.  11.2*Solution.*

    1.  (1)Find the equations of two lines tangent to the ellipse and parallel to the line *x* + 2*y* − 5 = 0\. For this, write the equation of tangent to the ellipse:![ $$\displaystyle \begin{aligned}\dfrac{x_0x}{a^2}+\dfrac{y_0y}{b^2}=1,\end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equd.png)where (*x* [0], *y* [0]) is the point of tangency, *a* ² = 4, *b* ² = 3. Thus, the equation of tangent takes the form:![ $$\displaystyle \begin{aligned}y = -\dfrac{3x_0x}{4y_0}+\dfrac{3}{y_0}.\end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Eque.png)The slope of the line *x* + 2*y* − 5 = 0 is equal to ![ $$k = -\dfrac {1}{2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq53.png). As is known, the slopes of parallel lines coincide. Therefore, the following equality is valid: ![ $$-\dfrac {3x_0x}{4y_0}=-\dfrac {1}{2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq54.png). Moreover, the point (*x* [0], *y* [0]) belongs to the ellipse. As a result, we obtain the system of equations:![ $$\displaystyle \begin{aligned} \begin{cases} -\dfrac{3x_0}{4y_0} = -\dfrac{1}{2},\\ \dfrac{x_0^2}{4}+\dfrac{y_0^2}{3} = 1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equf.png)

        The set of its solutions has the form ![ $$\{\left (1, 3/2\right ),\left (-1, -3/2\right )\}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq55.png).

        We obtain the equations of tangents:![ $$\displaystyle \begin{aligned} x+2y-2=0,\quad x+2y+2=0\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equg.png)

        Note that the first of them is located closer to the initial line, since the following inequality is valid: abs((−2) − (−5)) < abs(2 − (−5)) (see Problem [7.​13](#480021_1_En_7_Chapter.xhtml)).

        It only remains to find the distance from the point ![ $$\left (1, 3/2\right )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq56.png) to the line *x* + 2*y* − 5 = 0.

        Let us use the formula ([7.​37](#480021_1_En_7_Chapter.xhtml_Equ37)):![ $$\displaystyle \begin{aligned} d = \mathrm{abs}(\delta) = \dfrac{\mathrm{abs}(Ax_0+By_0+C)}{\sqrt{A^2+B^2}} = \dfrac{\mathrm{abs}(1\cdot 1+2\cdot \dfrac{3}{2} - 5)}{\sqrt{1^2+2^2}} = \dfrac{\sqrt{5}}{5}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equh.png)

        So, the shortest distance from the ellipse ![ $$\dfrac {x^2}{4}+\dfrac {y^2}{3}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq57.png) to the line *x* + 2*y* − 5 = 0 is equal to ![ $$\dfrac {\sqrt {5}}{5}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq58.png).

    2.  (2)Find the equations of two lines, tangent to the given ellipse and parallel to the line 2*x* + *y* − 5 = 0\. Similarly to the previous item of this problem, we obtain the system of equations relative to the unknown coordinates of the tangency point *x* [0] and *y* [0]:![ $$\displaystyle \begin{aligned} \begin{cases} -\dfrac{3x_0}{4y_0} = -2,\\ \dfrac{x_0^2}{4}+\dfrac{y_0^2}{3}=1\. \end{cases} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equi.png)We obtain the set of solutions ![ $$\left \{\left (\dfrac {8}{\sqrt {19}}, \dfrac {3}{\sqrt {19}}\right ), \left (-\dfrac {8}{\sqrt {19}},-\dfrac {3}{\sqrt {19}}\right )\right \}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq59.png). Find the equation of the tangents:![ $$\displaystyle \begin{aligned} y=-2x+\sqrt{19},\quad y=-2x-\sqrt{19}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equj.png)

        Note that the first of them is closer to the initial line, since the following inequality is valid: ![ $$\mathrm {abs}(-\sqrt {19}-(-5))&lt;\mathrm {abs}(\sqrt {19}-(-5))$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq60.png) (see Problem [7.​13](#480021_1_En_7_Chapter.xhtml)).

        The distance from the point ![ $$\left (\dfrac {8}{\sqrt {19}}, \dfrac {3}{\sqrt {19}}\right )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq61.png) to the line 2*x* + *y* − 5 = 0 will be found by the formula ([7.​37](#480021_1_En_7_Chapter.xhtml_Equ37)):![ $$\displaystyle \begin{aligned} d = \dfrac{\mathrm{abs}(Ax_0+By_0+C)}{\sqrt{A^2+B^2}} = \dfrac{\mathrm{abs}(2\cdot\dfrac{8}{\sqrt{19}}+1\cdot \dfrac{3}{\sqrt{19}} - 5)}{\sqrt{2^2+1^2}} = \dfrac{5\sqrt{5}-\sqrt{95}}{5}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equk.png)

        As a result, the shortest distance from the ellipse ![ $$\dfrac {x^2}{4}+\dfrac {y^2}{3}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq62.png) to the line 2*x* + *y* − 5 = 0 is equal to ![ $$\sqrt {5}-\dfrac {1}{5}\sqrt {95}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq63.png).

1.  11.3

    *Solution.*

    Use the equation of tangent to ellipse ([11.4](#480021_1_En_11_Chapter.xhtml_Equ4)):![ $$\displaystyle \begin{aligned} \dfrac{xx_0}{a^2}+\dfrac{yy_0}{b^2}=1\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equl.png)

    In our case, *a* ² = 5, ![ $$b^2=\dfrac {5}{4}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq64.png), *x* [0] = 1, *y* [0] = −1, and the equation of tangent takes the form ![ $$\dfrac {x\cdot 1}{5}+\dfrac {y\cdot (-1)}{5/4}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq65.png), or *x* − 4*y* − 5 = 0.

1.  11.4

    *Solution.*

    According to the problem statement, through the point (−8, 2) pass both tangents to the ellipse.

    As is shown in Sect. [11.5](#480021_1_En_11_Chapter.xhtml_Sec11) (formula ([11.27](#480021_1_En_11_Chapter.xhtml_Equ27))), the slopes of the tangents *k* [1] and *k* [2] are computed by the formula![ $$\displaystyle \begin{aligned} k_{1,2}=\dfrac{x_1y_1\pm\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2-a^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equm.png)

    We obtain *k* [1] = 1∕5, *k* [2] = −1.

    Based on the ([7.​17](#480021_1_En_7_Chapter.xhtml_Equ17)), we find the angle between the lines.![ $$\displaystyle \begin{aligned} \varphi = \arctan\dfrac{k_1-k_2}{1+k_1k_2} = \arctan\dfrac{1/5-(-1)}{1+(1/5)(-1)}=\dfrac{3}{2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equn.png)

    Therefore, the angle between the tangents to the ellipse is equal to ![ $$\varphi =\arctan \dfrac {3}{2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq66.png).

1.  11.5

    *Solution.*

    Since the ellipse seen at a right angle from some point *M*(*x*, *y*), then the angle between the tangents drawn from *M* to the ellipse is equal to *π*∕2\. Based on the formula ([11.27](#480021_1_En_11_Chapter.xhtml_Equ27)) on page 366 the slopes of the tangents *k* [1] and *k* [2] are equal to![ $$\displaystyle \begin{aligned} k_{1,2}=\dfrac{x_1y_1\pm\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2-a^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equo.png)Compute the angle *φ* between the tangents using the equation ([7.​17](#480021_1_En_7_Chapter.xhtml_Equ17)):![ $$\displaystyle \begin{aligned} \tan\varphi = \dfrac{k_1-k_2}{1+k_1k_2}, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equp.png)therefore,![ $$\displaystyle \begin{aligned} \varphi = \arctan\dfrac{k_1-k_2}{1+k_1k_2} = \arctan \dfrac{2\sqrt{b^2x_1^2+a^2y_1^2-a^2b^2}}{x_1^2+y_1^2-a^2-b^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equq.png)

    It follows from the obtained equation that the angle *φ* = *π*∕2, if the denominator of fraction under the arctangent is equal to zero: ![ $$x_1^2+y_1^2-a^2-b^2=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq67.png).

    As a result, the ellipse ![ $$\dfrac {x^2}{a^2}+\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq68.png) is seen at a right angle from all points of the plane that satisfy the equation![ $$\displaystyle \begin{aligned} x^2+y^2=a^2+b^2\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equr.png)

    Such points, as is easy to see, form a circle of radius ![ $$\sqrt {a^2+b^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq69.png).

1.  11.6

    *Solution.*

    The eccentricity of the hyperbola is equal to ![ $$\varepsilon =\dfrac {c}{a}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq70.png), where ![ $$c=\sqrt {b^2+a^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq71.png) is half of the interfocal distance, *a*, *b* are semiaxes of the hyperbola.

    If *a* = *b*, then![ $$\displaystyle \begin{aligned} \varepsilon=\dfrac{\sqrt{b^2+a^2}}{a}=\dfrac{\sqrt{a^2+a^2}}{a}=\sqrt{2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equs.png)

    Thus, we obtain that the eccentricity of the equilateral hyperbola is equal to ![ $$\sqrt {2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq72.png).

1.  11.7

    *Solution.*

    The asymptotes to the hyperbola ![ $$\dfrac {x^2}{a^2}-\dfrac {y^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq73.png), as is known (see page 361), are defined by the equations ![ $$y=\pm \dfrac {b}{a}x$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq74.png). The slopes of these lines are equal to ![ $$\pm \dfrac {b}{a}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq75.png). Therefore, the tangent of half of the angle *α* between the asymptotes is equal to ![ $$\tan {}(\alpha /2)=\dfrac {b}{a}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq76.png). Let us express, from the obtained relation, the sought angle:![ $$\displaystyle \begin{aligned} \alpha=2\arctan\dfrac{b}{a}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equt.png)

    Note that for the equilateral hyperbola (see Problem [**11.6**](#480021_1_En_11_Chapter.xhtml_Par99) ), the angle between the asymptotes is equal to *π*∕2.

1.  11.8

    *Solution.*

    In order to find the distance from the point (*x* [0], *y* [0]) to the curve *y* ² − 2*x* = 0, find the least value of the functions![ $$\displaystyle \begin{aligned} d_1(x)&amp;=\sqrt{(x-x_0)^2+(f_1(x)-y_0)^2} \text{ and }\\ d_2(x)&amp;=\sqrt{(x-x_0)^2+(f_2(x)-y_0)^2}, \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equu.png)

    where *x* [0] = 4, *y* [0] = 0, and by ![ $$f_{1,2}(x)=\pm \sqrt {2}x$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq77.png) are denoted two branches of the parabola *y* ² − 2*x* = 0.

    First, consider the function *d* [1](*x*): ![ $$d_1(x)=\sqrt {(x-4)^2+2x}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq78.png). Its derivative is equal to ![ $$d^{\prime }_1(x)=\dfrac {x-3}{\sqrt {(x-4)^2+2x}}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq79.png). The point suspected of being the extremum is the solution of the equation ![ $$d^{\prime }_1(x)=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq80.png), or *x* − 3 = 0\. This is the minimum point. Therefore, ![ $$\min d_1(x) = \sqrt {(3-4)^2+2\cdot 3}=\sqrt {7}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq81.png).

    Similarly, we find the least value of the function *d* [2](*x*): ![ $$\min d_2(x) =\sqrt {7}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq82.png).

    As a result, we obtain that the distance from the point (4, 0) to the parabola is equal to ![ $$\sqrt {7}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq83.png).

1.  11.9

    *Answer:*

    ![ $$5x-2\sqrt {10}y+10 = 0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq84.png).

1.  11.10*Answer:*![ $$\displaystyle \begin{aligned} \begin{cases} x = \dfrac{a}{\cos t},\\ y = b\tan t, \end{cases}{} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equv.png)

    where *t* ∈ (0, 2*π*).

1.  11.11

    *Solution.*

    Denote the tangency point by *P*(*x* [0], *y* [0]). The equation of tangent to ellipse at this point has the form:![ $$\displaystyle \begin{aligned} \dfrac{xx_0}{a^2}+\dfrac{yy_0}{b^2}=1, {} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equw.png)where *a* and *b* are the major and minor semiaxes of the ellipse, respectively. On the other hand, according to the problem statement, the general equation of line has the form *Ax* + *By* + *C* = 0, and it can be rewritten as![ $$\displaystyle \begin{aligned} \Big(-\dfrac{A}{C}\Big)x+\Big(-\dfrac{B}{C}\Big)y=1.{} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equx.png)Comparing the obtained equations, we obtain ![ $$\dfrac {x_0}{a^2}=-\dfrac {A}{C}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq85.png), ![ $$\dfrac {y_0}{b^2}=-\dfrac {B}{C}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq86.png), therefore, the coordinates of the tangency point *P* are equal to ![ $$\left (-Aa^2/C, -Bb^2/C\right )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq87.png). It is clear that the coordinates of the point *P* satisfy the equation of the ellipse ![ $$\dfrac {x_0^2}{a^2}+\dfrac {y_0^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq88.png). Moreover, from the definition of focus follows the equality *a* ² − *b* ² = *c* ², where *c* is the focal parameter. Hence, we obtain the system of equations relative to the parameters *a*, *b*:![ $$\displaystyle \begin{aligned} \begin{cases} \dfrac{1}{a^2}\Big(-\dfrac{Aa^2}{C}\Big)^2 + \dfrac{1}{b^2}\Big(-\dfrac{Bb^2}{C}\Big)^2=1,\\ a^2-b^2=c^2, \end{cases} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equy.png)or:![ $$\displaystyle \begin{aligned} \begin{cases} \dfrac{a^2A^2}{C^2}+\dfrac{b^2B^2}{C^2}=1,\\ a^2-b^2=c^2\. \end{cases} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equz.png)

    The solution of this system is: ![ $$a=\Big (\dfrac {C^2-c^2B^2}{A^2+B^2}\Big )^{1/2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq89.png), ![ $$b=\Big (\dfrac {C^2-c^2A^2}{A^2+B^2}\Big )^{1/2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq90.png).

    Thus, the sought equation of ellipse has the form:![ $$\displaystyle \begin{aligned} \dfrac{A^2+B^2}{C^2-c^2B^2}x^2+\dfrac{A^2+B^2}{C^2-c^2A^2}y^2=1\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaa.png)

1.  11.12

    *Solution.*

    Express *y* from the equation of line: ![ $$y=x+\dfrac {2}{3}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq91.png).

    Substitute *y* into the equation of ellipse:

    ![ $$\displaystyle \begin{aligned} \dfrac{x^2}{2}+\dfrac{1}{4}\left(\dfrac{4}{9}+\dfrac{4}{3}\cdot x+x^2\right)=1, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equab.png)

    or 27*x* ² + 12*x* − 32 = 0, hence, we obtain ![ $$x_1=\dfrac {8}{9}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq92.png), ![ $$y_1=\dfrac {14}{9}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq93.png); ![ $$x_2=-\dfrac {4}{3}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq94.png), ![ $$y_2=-\dfrac {2}{3}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq95.png).

    So, the intersection points of the line and the ellipse are (8∕9, 14∕9), (−4∕3, −2∕3).

1.  11.13

    *Solution.*

    Express the variable *x*: ![ $$x = 3y + 2 - 3\sqrt {3}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq96.png).

    In order to find the points at which the line and the hyperbola intersect, substitute the obtained expression for *x* into the equation of hyperbola:![ $$\displaystyle \begin{aligned} 9y^2+6y(2-3\sqrt{3})+31-12\sqrt{3}-y^2-1=0, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equac.png)or![ $$\displaystyle \begin{aligned} 8y^2+y\left(12-18\sqrt{3}\right)+30-12\sqrt{3}=0, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equad.png)

    hence: ![ $$y_1=\dfrac {5\sqrt {3}-6}{4}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq97.png), ![ $$x_1=\dfrac {3\sqrt {3}-10}{4}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq98.png); ![ $$y_2=\sqrt {3}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq99.png), *x* [2] = 2.

    Thus, the sought intersection points are ![ $$\Big (\dfrac {3\sqrt {3}-10}{4}, \dfrac {5\sqrt {3}-6}{4}\Big )$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq100.png), ![ $$(2, \sqrt {3})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq101.png).

1.  11.14

    *Solution.*

    In order to find the intersection points of the line and the parabola, solve the system of equations:![ $$\displaystyle \begin{aligned} \left\{ \begin{array}{l} x+y-5\sqrt{5}=0,\\ y^2=6x \end{array} \right. \Rightarrow \left\{ \begin{array}{l} x=-y+5\sqrt{5},\\ y^2=-6y+30\sqrt{5} \end{array} \right. \Rightarrow y^2+6y-30\sqrt{5}=0, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equae.png)The obtained quadratic equation has the roots![ $$\displaystyle \begin{aligned} y_{1,2}=-3\pm\sqrt{9+30\sqrt{5}}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaf.png)Substitute the values *y* [1,2] into the equation of a straight line ![ $$x+y-5\sqrt {5}=0$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq102.png). We obtain![ $$\displaystyle \begin{aligned} x_{1,2}=3\mp\sqrt{9+30\sqrt{5}}+5\sqrt{5}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equag.png)

    Thus, the coordinates of the intersection points are:

    ![ $$M_1(3-\sqrt {9+30\sqrt {5}}+5\sqrt {5},-3+\sqrt {9+30\sqrt {5}})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq103.png),

    ![ $$M_2(3+\sqrt {9+30\sqrt {5}}+5\sqrt {5},-3-\sqrt {9+30\sqrt {5}})$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq104.png).

1.  11.15

    *Solution.*

    According to the first law of Kepler,^([^(44)](#fn44)) all planets of the Solar system move along an ellipse, in one of the foci of which the Sun is situated [[10](#480021_1_En_11_Chapter.xhtml_CR10)]. The closest to the Sun point of the orbit *P* is referred to as the perihelion, and the farthest from the Sum point of the orbit *A* is referred to as the aphelion.

    In order to compute these values for the planet Mercury, introduce the notations: *F* [1](*c*, 0) are the coordinates of the Sun, *P*(*a*, 0) are the coordinates of the perihelion, *A*(−*a*, 0) are the coordinates of the aphelion and *O*(0, 0) is the centre of symmetry of the ellipse. Here, *a* is the major semiaxis, and *c* is the focal parameter.

    Then:![ $$\displaystyle \begin{aligned} \begin{array}{l} r_a=AF_1\text{ --- the greatest distance from Mercury to the Sun},\\ r_p=PF_1\text{ --- the least distance from Mercury to the Sun},\\ c=OF_1\. \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equah.png)Geometrically, we obtain![ $$\displaystyle \begin{aligned} \begin{array}{l} a=r_p+c,\\ a=r_a-c; \end{array} \Rightarrow \begin{array}{l} r_p=a-c,\\ r_a=a+c; \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equai.png)The eccentricity of the ellipse *ε* will be computed by the formula:![ $$\displaystyle \begin{aligned} \varepsilon=\dfrac{\sqrt{a^2-b^2}}a, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaj.png)where ![ $$\sqrt {a^2-b^2}=c$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq105.png),![ $$\displaystyle \begin{aligned} \varepsilon=\dfrac{c}{a}\Rightarrow c=a\varepsilon. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equak.png)Hence,![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a-a\varepsilon,\\ r_a=a+a\varepsilon; \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equal.png)![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a(1-\varepsilon),\\ r_a=a(1+\varepsilon). \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equam.png)Substitute the numeric values from the problem statement:![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=0{.}39\cdot(1-0{.}2)\Rightarrow r_p=0{.}312 \text{ (a. u.)},\\ r_a=0{.}39\cdot(1+0{.}2)\Rightarrow r_a=0{.}468 \text{ (a. u.)}. \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equan.png)

    So, the greatest distance from Mercury to the Sun is equal to 0.468 a.u., the least distance is equal to 0.312 a.u.

1.  11.16

    *Solution.*

    Denote the points *F* [1](*c*, 0) as the coordinates of the Sun, *P*(*a*, 0) as the coordinates of the perihelion, *A*(−*a*, 0) as the coordinates of the aphelion, *O*(0, 0) as the centre of symmetry of the ellipse. Here, *a* is the major semiaxis, and *c* is the focal parameter of the Earth’s orbit. Then (see previous problem):![ $$\displaystyle \begin{aligned} \begin{array}{l} r_a=AF_1,\\ r_p=PF_1,\\ c=OF_1; \end{array}\Rightarrow \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equao.png)![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=a(1-\varepsilon),\\ r_a=a(1+\varepsilon); \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equap.png)

    where *ε* = 0.017 is the eccentricity of the Earth’s orbit, *a* = 1 a.u.

    Perform the necessary computations:![ $$\displaystyle \begin{aligned} \begin{array}{l} r_p=1\cdot(1-0{.}017)\Rightarrow r_p=0{.}983 \text{ (a. u.)},\\ r_a=1\cdot(1+0{.}017)\Rightarrow r_a=1{.}017 \text{ (a. u.)}. \end{array} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaq.png)

    As a result we obtain that the greatest distance from the Earth to the Sun is equal to 1.017 a.u., and the least distance is equal to 0.983 a.u.

1.  11.17

    *Solution.*

    The point *M* [1] has the coordinates (−1, *y* [1]) and is situated on the left of *Oy*-axis, and the focus is on the right. The sought distance is equal to the length of the hypotenuse *r* of the triangle with the vertices *F* [1](*c*, 0), *M* [1](−1, *y* [1]) and *L*(−1, 0).

    According to the Pythagorean theorem:![ $$\displaystyle \begin{aligned} r = \sqrt{(c+1)^2 + y^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equar.png)Using the definition of directrix of ellipse ![ $$x=\pm \dfrac {a}{\varepsilon }$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq106.png), we find![ $$\displaystyle \begin{aligned} x_d = \dfrac{a}{\varepsilon},\quad \Rightarrow\quad a=\varepsilon x_d, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equas.png)

    where, according to the problem statement, *x* [*d*] = 12.

    Express the focal parameter *c* of the ellipse:![ $$\displaystyle \begin{aligned} c = a\varepsilon = \varepsilon^2 x_d. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equat.png)The coordinate *y* [1] will be determined using the equation of the ellipse ![ $$\dfrac {(-1)^2}{a^2}+\dfrac {y_1^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq107.png):![ $$\displaystyle \begin{aligned} y_1 = \pm\dfrac{b}{a}\sqrt{a^2-1}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equau.png)Since for the ellipse the following relation is valid: *b* ² = *a* ² − *c* ² = *a* ²(1 − *ε* ²), then![ $$\displaystyle \begin{aligned} y_1 = \pm\sqrt{(1-\varepsilon^2)(a^2-1)}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equav.png)Therefore, the length of the hypotenuse *F* [1] *M* [1] of the triangle *F* [1] *LM* [1] is equal to![ $$\displaystyle \begin{aligned} r = \sqrt{(c+1)^2+y_1^2} = \sqrt{(a\varepsilon+1)^2+(1-\varepsilon^2)(a^2-1)} = a+\varepsilon = \varepsilon(x_d+1). \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaw.png)

    Substitute here the numeric values from the problem statement, and we obtain the final answer: ![ $$r=\dfrac {13}{2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq108.png).

1.  11.18

    *Solution.*

    The sought distance is equal to the length of the hypotenuse of the triangle with the vertices *F* [2](−*c*, 0), *N* [1](*x* [1], *y* [1]) and *L*(*x* [1], 0), where, according to the problem statement, *y* [1] = 9. Depending on whether the point *N* [1](*x* [1], *y* [1]) is situated on the right or on the left branch of the hyperbola, we obtain two possible values of *r*:![ $$\displaystyle \begin{aligned} r = \sqrt{(x_1\pm c)^2 + y_1^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equax.png)According to the definition of directrix of the hyperbola ![ $$x=\pm \dfrac {a}{\varepsilon }$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq109.png), we have![ $$\displaystyle \begin{aligned} a = \varepsilon\,\mathrm{abs}(x_d),\;\text{ where }\;x_d = -3\. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equay.png)The parameter *c* of the hyperbola is equal to![ $$\displaystyle \begin{aligned} c = a\varepsilon = \varepsilon^2 \mathrm{abs}(x_d). \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equaz.png)Since ![ $$\dfrac {(-1)^2}{a^2}-\dfrac {y_1^2}{b^2}=1$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq110.png) and *c* ² = *a* ² − *b* ², then![ $$\displaystyle \begin{aligned} r^2 = (x_1\pm c)^2 + b^2\big( \dfrac{x_1^2}{a^2}-1 \big) = (a\pm \varepsilon x_1)^2 = \varepsilon^2(\mathrm{abs}(x_d)\pm x_1)^2, \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equba.png)

    where ![ $$x_1=\dfrac {a}{b}\sqrt {y_1^2+b^2}=\sqrt {\dfrac {y_1^2}{\varepsilon ^2-1}+\varepsilon ^2x_d^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq111.png). Having substituted the values from the problem statement, we obtain ![ $$r=9\sqrt {\dfrac {14}{5}}+6$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq112.png) or ![ $$r=9\sqrt {\dfrac {14}{5}}-6$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq113.png).

1.  11.19

    *Solution.*

    Denote the region bounded by the ellipse and the hyperbola by *D*. Due to the properties of symmetry of ellipse and hyperbola, the sought area is expressed as the doubled area of the region *D* [0]:![ $$\displaystyle \begin{aligned} S(D)=2S(D_0). \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equbb.png)

    In Fig. [11.8](#480021_1_En_11_Chapter.xhtml_Fig8) the region *D* [0] is marked with the symbol “*”.

    The equation of the part of the ellipse lying in the first quadrant has the form ![ $$y_{\text{ell}} = \dfrac {b}{a}\sqrt {a^2-x^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq114.png), where 0 < *x* < *a*.

    The equation of the part of the right branch of the hyperbola, which is situated above the abscissa axis, is: ![ $$y_{\text{hyp}} = \dfrac {\beta }{\alpha }\sqrt {\alpha ^2-x^2}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq115.png), where *x* > *α*.

    Assume that *x* [*M*] is the abscissa of the point *M* of intersection of the curves *y* [ell] and *y* [hyp], which point lies in the first quadrant.

    Note that when the condition ![ $$a\geqslant \alpha $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq116.png) is satisfied, such a point always exists. Otherwise, when *a* < *α*, the region *D* is empty, and *S*(*D*) = 0.

    So, under the condition ![ $$a\geqslant \alpha $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_IEq117.png), the following equality is valid:![ $$\displaystyle \begin{aligned} S(D_0)=\int_{\alpha}^{x_M} y_{\text{hyp}}(x)\,dx + \int_{x_M}^a y_{\text{ell}}(x)\,dx.{} \end{aligned} $$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equ31.png)(11.31)Compute the coordinate *x* [*M*]:![ $$\displaystyle \begin{aligned} y_{\text{ell}}(x_M) = y_{\text{hyp}}(x_M)\; \Rightarrow\; \dfrac{b}{a}\sqrt{a^2-x_M^2}=\dfrac{\beta}{\alpha}\sqrt{x_M^2-a^2}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equbc.png)Solution of this equation that satisfies the conditions *x* > 0, *y* > 0, has the form:![ $$\displaystyle \begin{aligned} x_M=a\alpha\sqrt{\dfrac{b^2+\beta^2}{a^2\beta^2+b^2\alpha^2}}. \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equbd.png)Substitution of *x* [*M*] into the formula ([11.31](#480021_1_En_11_Chapter.xhtml_Equ31)) for *S*(*D* [0]) results in:![../images/480021_1_En_11_Chapter/480021_1_En_11_Eqube_HTML.png](images/480021_1_En_11_Chapter/480021_1_En_11_Eqube_HTML.png)Finally, we obtain the area of the region bounded by the ellipse and the right branch of the hyperbola:![ $$\displaystyle \begin{aligned} S(D) = \begin{cases} 0, \text{ if }a\leqslant \alpha,\\ {} ab\arctan\dfrac{\beta}{\alpha}\sqrt{\dfrac{a^2+\alpha^2}{b^2+\beta^2}}-{}\\ {}-\alpha\beta\ln\left( b\sqrt{\dfrac{a^2-\alpha^2}{a^2\beta^2+\alpha^2 b^2}} + a\sqrt{\dfrac{b^2+\beta^2}{a^2\beta^2+\alpha^2 b^2}}\right), \text{ if }a&gt;\alpha. \end{cases} \end{aligned}$$ ](images/480021_1_En_11_Chapter/480021_1_En_11_Chapter_TeX_Equbf.png)

Footnotes[1](#480021_1_En_11_Chapter.xhtml_Fn1_source)© Springer Nature Switzerland AG 2021S. Kurgalin, S. BorzunovAlgebra and Geometry with Python[https://doi.org/10.1007/978-3-030-61541-3_12](https://doi.org/10.1007/978-3-030-61541-3_12)

# 12. Elliptic Curves

Sergei Kurgalin^([1](#480021_1_En_12_Chapter.xhtml_Aff3)  ) and Sergei Borzunov^([1](#480021_1_En_12_Chapter.xhtml_Aff3)  )(1)Digital Technologies Department, Voronezh State University, Voronezh, Russia**Elliptic curve** is a plane curve that has no singular points and is defined by an equation of the form![ $$\displaystyle \begin{aligned} y^2 = x^3 + ax + b, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ1.png)(12.1)where *a* and *b* are real numbers. The requirement of absence of singular points means that the curve must not have any self-intersection and cusps.^([^(45)](#fn45)) This condition will be satisfied if and only if the **discriminant** of the equation![ $$\displaystyle \begin{aligned} \Delta = -16(4a^3+27b^2)\neq 0 \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ2.png)(12.2)is other than zero. Of course, the constant factor 16 does not influence the sign of the discriminant; this factor is introduced for convenience of investigation of further and deeper properties of the curve.![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig1_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig1_HTML.png)

Fig. 12.1

Elliptic curves for the values of the parameters *a* ∈{−4, 0, 4}, *b* ∈{−2, 0, 2}. Rectangular mesh on the panels (**a**)–(**i**) has a step equal to 2\. The point (0, 0) on panel (**e**) is the cusp for the curve *y* ² = *x* ³

The name “elliptic curve” goes back to the problem of computing the length of the ellipse arc, leading to computation of the definite integral of the form![ $$\displaystyle \begin{aligned} \int_{x_1}^{x_2}\dfrac{R(x)}{\sqrt{x^3 + ax + b}}\,\mathrm{d}x \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ3.png)(12.3)for some rational function *R*(*x*) [[7](#480021_1_En_12_Chapter.xhtml_CR7), [32](#480021_1_En_12_Chapter.xhtml_CR32)]. Morphological similarity of the terms “ellipse” and “elliptic curve” is due to historic reasons. Let us emphasize that these terms belong to different mathematical concepts.

As a sphere of application of elliptic curves, we should mention the proof of Fermat’s^([^(46)](#fn46)) Last Theorem  and the discovery of a new and rapidly developing scientific field about the confidential data transfer methods—elliptic-curve cryptography . There are other known applications of such curves in mathematics and adjacent fields, in particular, in number theory [[13](#480021_1_En_12_Chapter.xhtml_CR13), [14](#480021_1_En_12_Chapter.xhtml_CR14)]  .

Depending on the sign of the discriminant, the elliptic curve is formed by one or two connected components:

*   if Δ > 0, then the curve graph consists of two connected components;

*   if Δ < 0, then the curve graph consists of one connected component.

Note

If the conditions Δ = 0 and *a* ≠ 0 are satisfied, a point of self-intersection appears on the curve, and if the equalities *a* = *b* = 0 occur, then a cusp appears.

Example 12.1

In Fig. [12.1](#480021_1_En_12_Chapter.xhtml_Fig1) are shown several elliptic curves for the values of the parameters *a* ∈{−4, 0, 4}, *b* ∈{−2, 0, 2}. Note that at *a* = *b* = 0 we obtain the equation *y* ² = *x* ³, for which Δ = 0, therefore, such a curve does not belong to the class of elliptic curves. In Fig. [12.1](#480021_1_En_12_Chapter.xhtml_Fig1) it is located on the panel *e*) and is shown by the dotted line. ![ $$\square $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq1.png)

## 12.1 Operation of Multiplication of the Elliptic Curve Points

Having fixed two points located on an arbitrary elliptic curve ![ $$\Gamma = \{(x,y)\in \mathbb {R}^2\colon y^2=x^3+ax+b\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq2.png), we can deduce a rule for constructing the third point. Such an operation will be referred to as “addition” of points on an elliptic curve.

In order to perform the operation of addition of points, the Cartesian plane ![ $$\mathbb {R}^2$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq3.png) should be expanded by introducing a **point at infinity**   *∞*. As will be clear from the further discussion, the point *∞* has the properties of a zero element in the set ![ $$\mathbb {R}^2\cup \{\infty \}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq4.png) with the operation of multiplication of points defined on it. Due to this, the designation ![ $$\mathcal {O}\equiv \infty $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq5.png) is also used for the point at infinity.

Assume that any elliptic curve passes through the point ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq6.png). We can say that two vertical lines intersect at this point.

So, let the following elliptic curve be specified![ $$\displaystyle \begin{aligned} \Gamma = \{(x,y)\in\mathbb{R}^2\colon y^2=x^3+ax+b\}\cup\{\mathcal{O}\}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ4.png)(12.4)The main idea of determining the sum *A* ⊕ *B* of the two points *A* = (*x* [*A*], *y* [*A*]) and *B* = (*x* [*B*], *y* [*B*]) on the elliptic curve consists in computing the coordinates of the intersection point of the line *AB* and Γ:![ $$\displaystyle \begin{aligned} C' = A\oplus B = \{(x_C, y_C)\colon C\in AB \text{ and }C\in\Gamma\} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ5.png)(12.5)and the subsequent reflection of *C′* relative to *Ox*-axis: *C′*→ *C*. The point *C* is deemed as the sum of the points *A* and *B*; the remaining part of this section will be devoted to the formal definition of such a summation operation.In this case, we suppose that

1.  1.

    the vertical lines of the form *x* = const pass through the point at infinity;

2.  2.

    if the line *AB* is tangent to the curve Γ, then the tangency point is taken into account twice.

The point on the elliptic curve, **opposite** to the point *A* = (*x* [*A*], *y* [*A*]), is the point − *A* = (*x* [*A*], −*y* [*A*]), resulting from the reflection of the initial point relative to the abscissa axis. As is easy to see, *A* ∈ Γ⇒−*A* ∈ Γ due to quadratic dependence of the algebraic equation that defines Γ on the variable *y*.

A new rule is introduced for the point at infinity: −*∞* = *∞*, in other words, the point *∞* is deemed opposite to itself.

Let us proceed to the rule of computing the coordinates of the point *A* ⊕ *B*. For this, consider four cases:

1.  1.

    addition of a point and ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq7.png);

2.  2.

    addition of two different points, where *A* ≠ − *B*;

3.  3.

    addition of the two opposite points *A* and − *A*;

4.  4.

    duplication of a point, i.e. computing the sums of the form *A* ⊕ *A*.

### 12.1.1 Addition of a Point and ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq8.png)

Let us define the sum of an arbitrary point *A*(*x* [*A*], *y* [*A*]) of the expanded Cartesian plane and the point ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq9.png) as![ $$\displaystyle \begin{aligned} A\oplus \mathcal{O} = \mathcal{O}\oplus A = A. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ6.png)(12.6)This means that addition of the point ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq10.png) does not change the values of the initial point coordinates. As was already mentioned above, this fact allows deeming the point at infinity to be the zero element in the set ![ $$\mathbb {R}^2\cup \{\infty \}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq11.png) with the operation of addition defined on it.

### 12.1.2 Addition of Two Different Points

In order to compute the sum *A* ⊕ *B* on the condition *A* ≠ − *B* we should find the intersection point of the line *AB* with the specified elliptic curve Γ. Denote the respective intersection point by *C′*. Then we find the point *C* = −*C′* opposite to *C′*, reflecting the point *C′* relative to the *Ox*-axis. This, the coordinates of the point *C* and *C′* are connected by the relations ![ $$x_C=x_{C'}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq12.png), ![ $$y_C=-y_{C'}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq13.png).

The sum of the points *A* and *B* is the point *C*, constructed in the above manner:![ $$\displaystyle \begin{aligned} C = A\oplus B. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ7.png)(12.7)In Fig. [12.2](#480021_1_En_12_Chapter.xhtml_Fig2) is shown a geometric method of constructing the point *A* ⊕ *B*.![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig2_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig2_HTML.png)

Fig. 12.2

Addition of two different points *A* and *B* on the elliptic curve

Solution of the system![ $$\displaystyle \begin{aligned} \begin{cases} (-y_C)^2 = x_C^3 + ax_C + b,\\ (-y_C)-y_A = \dfrac{y_B-y_A}{x_B-x_A}(x_C-x_A) \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ8.png)(12.8)reduces to solving the equation of the third degree with real coefficients. Of course, the roots of such an arbitrary equation can be found using known Cardano formulae [[41](#480021_1_En_12_Chapter.xhtml_CR41)]; however, in this case, we can perform easier computations.Using Viète’s formulae (see Problem [4.​31](#480021_1_En_4_Chapter.xhtml)), we may say that the sought coordinates of the point *C* are determined by the formulae:![ $$\displaystyle \begin{aligned} \begin{cases} x_C = \varkappa^2 - x_A - x_B,\\ y_C = - y_A +\varkappa(x_A - x_C), \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ9.png)(12.9)where the designation ![ $$\varkappa =\dfrac {y_B-y_A}{x_B-x_A}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq14.png) is introduced for the slope of the line *AB*.

### 12.1.3 Addition of Two Opposite Points

Let us proceed to the case when the summands in the sum of the points are opposite points, for example, *A* and − *A*.

Draw a line that passes through two opposite points. As can be seen from the Fig. [12.3](#480021_1_En_12_Chapter.xhtml_Fig3), such a line will be positioned vertically, and the third point, which is common for the elliptic curve and the drawn line, can only be positioned at infinity. Based on this fact, the sum of the opposite points is defined as *A* ⊕ (−*A*) = *∞*. The Fig. [12.3](#480021_1_En_12_Chapter.xhtml_Fig3) illustrates the formulated rule.![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig3_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig3_HTML.png)

Fig. 12.3

Addition of two opposite points *A* and − *A*

### 12.1.4 Duplication of a Point

The computation of the sum of the points of the form *A* ⊕ *A*, i.e. **duplication of a point** , will require the operation of passage to the limit:![ $$\displaystyle \begin{aligned} A\oplus A = \lim_{B\to A} A\oplus B. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ10.png)(12.10)Geometrically it means that we are drawing a line through two different points *A*(*x* [*A*], *y* [*A*]) and *B*(*x* [*B*], *y* [*B*]) of the elliptic curve, and the second point lies in the small neighbourhood of the first one:![ $$\displaystyle \begin{aligned} \lim_{B\to A} A\oplus B = \lim_{\substack{x_B\to x_A,\\ y_B\to y_A}} A\oplus B. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ11.png)(12.11)As is seen from the Fig. [12.4](#480021_1_En_12_Chapter.xhtml_Fig4), this case corresponds to drawing a tangent at the point *A* to the elliptic curve.![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig4_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig4_HTML.png)

Fig. 12.4

Duplication of a point *A*. On the panel (**a**), the case *y* [*A*] ≠ 0 is schematically shown; on the panel (**b**) the case *y* [*A*] = 0

Suppose that the tangent intersects the curve at the point − *C*. Note that if the ordinate of the point *A* is equal to zero, then the said tangent will be positioned vertically. Based on the previous case described in Sect. [12.1.3](#480021_1_En_12_Chapter.xhtml_Sec4), we obtain − *C* = *∞*, ![ $$A\oplus A = A\oplus (-A) = \mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq15.png). For all other values of the ordinate *y* [*A*] ≠ 0, as a result of reflection of the point − *C* relative to the horizontal axis, a point *C* = *A* ⊕ *A* will be constructed.

Let us write the respective analytical relations:![ $$\displaystyle \begin{aligned} \begin{cases} x_C = \varkappa^2 - 2x_A,\\ y_C = - y_A +\varkappa(x_A - x_C), \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ12.png)(12.12)where the value ![ $$\varkappa = \dfrac {3x_A^2+a}{2y_A}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq16.png) is equal to the tangent of the slope of the tangent line relative to the horizontal axis.

Two other cases of point duplication discussed above are illustrated in Fig. [12.4](#480021_1_En_12_Chapter.xhtml_Fig4)a and b.

Analysis of the formulated addition procedure leads to the criterion of equality ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq17.png) of the sum of three points.

Theorem 12.1

*A sum of three points is equal to* ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq18.png) *if and only if they lie on the same straight line.*

Example 12.2

Compute the sum (−2, −1) ⊕ (0, 1) of two points on the elliptic curve defined by the equation *y* ² = *x* ³ − 4*x* + 1.

Solution

Denote *A* = (−2, −1), *B* = (0, 1) and *C* = *A* ⊕ *B*. Verify that the points *A* and *B* lie on the curve *y* ² = *x* ³ − 4*x* + 1.

Indeed,![ $$\displaystyle \begin{aligned} A:\quad &amp;{} (-1)^2 = (-2)^3 -4\cdot (-2) + 1,\text{ or }1=1\text{ is true}, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ13.png)(12.13)![ $$\displaystyle \begin{aligned} B:\quad &amp;{} 1^2 = 0^3 -4\cdot 0 + 1,\text{ or }1=1\text{ is true}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ14.png)(12.14)

By definition, in order to compute the sum *A* ⊕ *B* we should find the intersection point of the line *AB* with the specified elliptic curve, following which we should reflect the intersection point relative to *Ox*-axis.

Write the equation of the line that passes through two points (see Eq. ([7.​12](#480021_1_En_7_Chapter.xhtml_Equ12)) on page 280):![ $$\displaystyle \begin{aligned} y - y_A = \dfrac{y_B - y_A}{x_B - x_A}(x - x_A),{} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ15.png)(12.15)where (*x* [*A*], *y* [*A*]) and (*x* [*B*], *y* [*B*]) are the coordinates of the initial points.Having substituted the numeric values of the coordinates into Eq. ([12.15](#480021_1_En_12_Chapter.xhtml_Equ15)), we arrive at the equation of the line *y* = *x* + 1\. The line specified by this equation intersects the elliptic curve *y* ² = *x* ³ − 4*x* + 1 at a point with the abscissa *x* [*C*], for which the following equality is valid![ $$\displaystyle \begin{aligned} (x_C+1)^2 = x_C^3 - 4x_C + 1, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ16.png)(12.16)or![ $$\displaystyle \begin{aligned} x_C^3 - x_C^2 - 6x_C =0\. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ17.png)(12.17)As is easy to see, the obtained cubic equation has the roots![ $$\displaystyle \begin{aligned} (x_{C})_1=-2,\quad (x_{C})_2=0,\quad (x_{C})_3=3\. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ18.png)(12.18)

The first two values satisfy the abscissas of the initial points *A* and *B*; the value *x* [*C*] = 3 is the abscissa of the intersection point of the line *AB* and the elliptic curve. Denote this point as *C′*: ![ $$x_{C'}=3$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq19.png).

Having substituted ![ $$x_{C'}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq20.png) into the equation *y* = *x* + 1, we obtain ![ $$y_{C'}=4$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq21.png)—the ordinate of the point *C′*.

The coordinates of the sought point *C* = *A* ⊕ *B* are equal to![ $$\displaystyle \begin{aligned} \begin{cases} x_C = x_{C'},\\ y_C = -y_{C'}. \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ19.png)(12.19)As a result, *x* [*C*] = 3, *y* [*C*] = −4, therefore, on the curve *y* ² = *x* ³ − 4*x* + 1 the following equality is valid![ $$\displaystyle \begin{aligned} (-2,-1)\oplus(0,1) = (3,-4). \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ20.png)(12.20)

Note that the use of the relations ([12.9](#480021_1_En_12_Chapter.xhtml_Equ9)) also leads to the desired result. ![ $$\square $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq22.png)

Example 12.3

Compute the sum (−2, 3) ⊕ (3, −3) of two points on the elliptic curve specified by the equation *y* ² = *x* ³ − 7*x* + 3.

Solution

Verify that the points (−2, 3) and (3, −3) belong to the curve.

The first point: 3² = (−2)³ − 7(−2) + 3, or 9 = 9 is true;

the second point: (−3)² = 3³ − 7 ⋅ 3 + 3, or 9 = 9 is true.

In order to compute the sum, use the formulae ([12.9](#480021_1_En_12_Chapter.xhtml_Equ9)), into which the values *x* [*A*] = −2, *y* [*A*] = 3, *x* [*B*] = 3, *y* [*B*] = −3 should be substituted:![ $$\displaystyle \begin{aligned} \varkappa ={}&amp; \dfrac{-3-3}{3-(-2)} = -\dfrac{6}{5}, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ21.png)(12.21)![ $$\displaystyle \begin{aligned} x_C ={}&amp; \left(-\dfrac{6}{5}\right)^2-(-2)-3=\dfrac{11}{25}, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ22.png)(12.22)![ $$\displaystyle \begin{aligned} y_C ={}&amp; -3+\left(-\dfrac{6}{5}\right)\left(-2-\dfrac{11}{25}\right)=-\dfrac{9}{125}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ23.png)(12.23)

So, by algebraic method, we have obtained the equality ![ $$(-2,3)\oplus (3,-3)=\left (\dfrac {11}{25},-\dfrac {9}{125}\right )$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq23.png). ![ $$\square $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq24.png)

For the sum of the points of the form ![ $$C=\underbrace {\,A\oplus A\oplus A\oplus \dots \oplus A\,}_{n\text{ times}}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq25.png) the designation *C* = *n* *A* is used.

For *n* < 0 the point *n* *A* is defined as the element opposite to (−*n*) *A*.

Multiplication by zero results in a point at infinity ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq26.png).

Thus, the point *n* *A*, which is the sum *n* of the points *A*, is defined for all integral *n* in accordance with the following rule:![ $$\displaystyle \begin{aligned} n\,A= \begin{cases} \underbrace{\,A\oplus A\oplus A\oplus\dots\oplus A\,}_{n\text{ times}}, &amp; \text{ if }n&gt;0,\\ \quad \mathcal{O}, &amp; \text{ if }n=0,\\ \quad -|n|A, &amp; \text{ if }n&lt;0\. \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ24.png)(12.24)Example 12.4

Compute the sum of four points 4(5, 11) on the elliptic curve, defined by the equation *y* ² = *x* ³ − 2*x* + 6.

SolutionVerify that the point (5, 11) belongs to the elliptic curve:![ $$\displaystyle \begin{aligned} 11^2 = 5^3 -2\cdot 5 + 6,\text{ or }121=121\text{ is true}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ25.png)(12.25)Use the equality![ $$\displaystyle \begin{aligned} 4(5,11) = (5,11)+(5,11)+(5,11)+(5,11) = 2(5,11)+2(5,11). \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ26.png)(12.26)By the duplication formulae ([12.12](#480021_1_En_12_Chapter.xhtml_Equ12)) we obtain![ $$\displaystyle \begin{aligned} \varkappa=\dfrac{73}{22},\quad 2(5,11) = (489/484, 23835/10648). \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ27.png)(12.27)Applying the duplication formula again and using a program in Python for computing, we arrive at the final answer:![ $$\displaystyle \begin{aligned} 4(5,11) = (&amp;-2\,160\,508\,643\,999 / 1\,099\,855\,587\,600, \notag\\ &amp;-1\,767\,794\,172\,358\,992\,751 / 1\,153\,462\,548\,939\,624\,000). \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ28.png)(12.28)

As is seen from the considered example, the arithmetic operations with the elliptic curve points are in many cases very labour-intensive and it is almost impossible to obtain the result without application of computing systems. ![ $$\square $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq27.png)

Theorem 12.2*The operation of addition of the points defined on the elliptic curve Γ on the set* ![ $$\mathbb {R}^2\cup \{\mathcal {O}\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq28.png) *has the following properties:*

1.  1.

    ![ $$A\oplus \mathcal {O} = \mathcal {O}\oplus A = A\quad \forall A\in \Gamma $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq29.png);

2.  2.

    ![ $$A\oplus (-A) = \mathcal {O}\quad \forall A\in \Gamma $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq30.png);

3.  3.

    *A *⊕* B *=* B *⊕* A* ∀*A*, *B *∈* Γ;*

4.  4.

    (*A *⊕* B*) ⊕* C *=* A *⊕ (*B *⊕* C*) ∀*A*, *B*, *C *∈* Γ.*

*The result of the operation “*⊕*” belongs to the same set* ![ $$\mathbb {R}^2\cup \{\mathcal {O}\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq31.png).

In other words, the operation “⊕” is commutative and associative. The role of the opposite to *A* is played by − *A*; the role of zero (neutral element) is played by the point ![ $$\mathcal {O}=\infty $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq32.png).

## 12.2 Elliptic Curves with Rational Points

In the previous sections of this chapter, as the universal set was considered a Cartesian plane completed with a point at infinity *∞*:![ $$\displaystyle \begin{aligned} U = \mathbb{R}^2\cup\{\mathcal{O}\}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ29.png)(12.29)Recall that the universal set, by definition, contains the entire set of values that the variables can take in a certain problem [[41](#480021_1_En_12_Chapter.xhtml_CR41)]. For cryptography and number theory, the most significant are the properties of the elliptic curves on the set of points with the rational coordinates ![ $$\mathbb {Q}^2\cup \{\infty \}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq33.png), where ![ $$\mathbb {Q}=\{p/q\colon p,q\in \mathbb {Z},\;q\neq 0\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq34.png) is a set of rational numbers. As in the case of a standard Cartesian plane, an additional point *∞* is introduced, which is considered to be rational.So, let us fix as the universal set![ $$\displaystyle \begin{aligned} U = \mathbb{Q}^2\cup\{\infty\}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ30.png)(12.30)

The operation of multiplication of points is defined by the same rule as in the previous section. Formulate this rule in the form of an algorithm.

Algorithm of addition of points on the elliptic curve*The sum of the two points A*(*x* [*A*], *y* [*A*]) *and B*(*x* [*B*], *y* [*B*]) *on the elliptic curve*![ $$\displaystyle \begin{aligned} \Xi = \{ (x,y)\in\mathbb{Q}^2\colon y^2=x^3+ax+b \}\cup\{\mathcal{O}\} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ31.png)(12.31)*is the point C*(*x* [*C*], *y* [*C*])*, whose coordinates are found by the following rule.*

1.  1.

    *If* ![ $$A=\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq35.png) *, then C *=* A *⊕* B *=* B.*

2.  2.

    *If* ![ $$B=\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq36.png) *, then C *=* A *⊕* B *=* A.*

3.  3.

    *If x* [*A*] =* x* [*B*] *and y* [*A*] = −*y* [*B*] *, then* ![ $$C = A\oplus B = \mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq37.png).

4.  4.*In other cases, the parameter* ϰ *is computed:*![ $$\displaystyle \begin{aligned} \varkappa = \begin{cases} \dfrac{y_B-y_A}{x_B-x_A},\quad \mathit{\text{if }}A\neq B,\\ {} \dfrac{3x_A^2+a}{2y_A},\quad \mathit{\text{if }}A = B, \end{cases} \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ32.png)(12.32)*and the coordinates of the point C will be equal to*![ $$\displaystyle \begin{aligned} &amp;x_C=\varkappa^2-x_A-x_B, \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ33.png)(12.33)![ $$\displaystyle \begin{aligned} &amp;y_C=\varkappa(x_A-x_C)-y_A. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ34.png)(12.34)

Here, the procedure of addition of the points is defined specifically, since it does not take the result beyond the extended set of rational numbers. Indeed, all usual arithmetic operation—addition, subtraction, multiplication and division—are performed in an algorithm on rational operands, which eventually results in rational numbers. Division by zero in an algorithm cannot take place due to preliminary processing of the exceptional case *B* = −*A*. Therefore, a theorem similar to theorem 12.2 occurs.

Theorem 12.3*The operation of addition of the points defined on the elliptic curve* Ξ *on the set* ![ $$\mathbb {Q}^2\cup \{\mathcal {O}\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq38.png) *has the following properties:*

1.  1.

    ![ $$A\oplus \mathcal {O} = \mathcal {O}\oplus A = A\quad \forall A\in \Xi $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq39.png);

2.  2.

    ![ $$A\oplus (-A) = \mathcal {O}\quad \forall A\in \Xi $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq40.png);

3.  3.

    *A *⊕* B *=* B *⊕* A* ∀*A*, *B *∈ Ξ;

4.  4.

    (*A *⊕* B*) ⊕* C *=* A *⊕ (*B *⊕* C*) ∀*A*, *B*, *C *∈ Ξ.

*The result of the operation “*⊕*” belongs to the same extended set of points with rational coordinates.*

As we can see, addition of rational point on an arbitrary elliptic curve has all the properties of a regular operation of addition of rational numbers.

## 12.3 Implementation of the Addition Algorithm

Let us consider a software implementation of an algorithm of addition of rational numbers on an elliptic curve. The program’s input data are the coordinates of the points *A* and *B*; the coordinates of the sum *A* ⊕ *B* on the set ![ $$\mathbb {Q}^2\cup \{\mathcal {O}\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq41.png) are entered into the resulting file.

*Listing 12.1*

1 class RationalFraction(object):

2  def __init__(self, n, d):

3  self.n = n

4  self.d = d

5 

6  def __eq__(self, other):

7  return self.n == other.n and \

8  self.d == other.d

9 

10  def __neg__(self):

11  return RationalFraction(-self.n, self.d)

12 

13 

14 class RationalPoint(object):

15  def __init__(self, x, y):

16  self.x = x

17  self.y = y

18 

19  def __eq__(self, other):

20  return self.x == other.x and \

21  self.y == other.y

22 

23 

24  # Denominators of coordinates of the point at infinity

25  # are equated to zero

26 O = RationalPoint(RationalFraction(1, 0), \

27  RationalFraction(1, 0))

28 

29  # Parameter a of an elliptic curve

30 a = RationalFraction(-4, 1)

31 

32 

33 def add(p1, p2):

34  if p1.x.d == 0 or p1.y.d == 0:

35  return p2

36  elif p2.x.d == 0 or p2.y.d == 0:

37  return p1

38  elif p1.x == p2.x and p1.y == (-p2.y):

39  return O

40  else:

41  k = RationalFraction(0, 0)

42  c = RationalPoint(RationalFraction(0, 0), \

43  RationalFraction(0, 0))

44 

45  if p1 == p2:

46  k.n = p1.y.d * \

47  (3 * p1.x.n * p1.x.n * a.d + \

48  a.n * p1.x.d * p1.x.d)

49  k.d = 2 * p1.y.n * p1.x.d * \

50  p1.x.d * a.d

51 

52  if k.d < 0:

53  k.n = -k.n

54  k.d = -k.d

55 

56  c.x.n = \

57  (k.n * k.n * p1.x.d * p2.x.d - \

58  p1.x.n * k.d * k.d * p2.x.d - \

59  p2.x.n * k.d * k.d * p1.x.d)

60  c.x.d = k.d * k.d * p1.x.d * p2.x.d

61 

62  c.y.n = \

63  k.n * p1.y.d * \

64  (p1.x.n * c.x.d - c.x.n * p1.x.d) - \

65  k.d * p1.x.d * c.x.d * p1.y.n

66  c.y.d = k.d * p1.x.d * c.x.d * p1.y.d

67 

68  fraction_reduce(c.x)

69  fraction_reduce(c.y)

70 

71  if c.x.d < 0:

72  c.x.n = -c.x.n

73  c.x.d = -c.x.d

74 

75  if c.y.d < 0:

76  c.y.n = -c.y.n

77  c.y.d = -c.y.d

78 

79  else:

80  # Points are different

81  k.n = p1.x.d * p2.x.d * \

82  (p2.y.n * p1.y.d - p1.y.n * p2.y.d)

83  k.d = p1.y.d * p2.y.d * \

84  (p2.x.n * p1.x.d - p1.x.n * p2.x.d)

85 

86  if k.d < 0:

87  k.n = -k.n

88  k.d = -k.d

89 

90  c.x.n = \

91  (k.n * k.n * p1.x.d * p2.x.d - \

92  p1.x.n * k.d * k.d * p2.x.d - \

93  p2.x.n * k.d * k.d * p1.x.d)

94  c.x.d = k.d * k.d * p1.x.d * p2.x.d

95 

96  c.y.n = k.n * p1.y.d * \

97  (p1.x.n * c.x.d - c.x.n * p1.x.d) - \

98  k.d * p1.x.d * c.x.d * p1.y.n

99  c.y.d = k.d * p1.x.d * c.x.d * p1.y.d

100 

101  fraction_reduce(c.x)

102  fraction_reduce(c.y)

103 

104  if c.x.d < 0:

105  c.x.n = -c.x.n

106  c.x.d = -c.x.d

107 

108  if c.y.d < 0:

109  c.y.n = -c.y.n

110  c.y.d = -c.y.d

111 

112  return c

113 

114 

115 def gcd(a, b):

116  r = 0

117 

118  # Euclid ’s algorithm

119  while b != 0:

120  r = a % b

121  a = b

122  b = r

123 

124  return a

125 

126 

127 def fraction_reduce(fraction):

128  temp = gcd(fraction.n, fraction.d)

129 

130  fraction.n //= temp

131  fraction.d //= temp

132 

133 

134 p1 = RationalPoint(RationalFraction(0, 0), \

135  RationalFraction(0, 0))

136 p2 = RationalPoint(RationalFraction(0, 0), \

137  RationalFraction(0, 0))

138 

139 with open(’input.txt ’) as file:

140  p1.x.n, p1.x.d, p1.y.n, p1.y.d = \

141  [int(num) for num in next(file).split()]

142 

143  p2.x.n, p2.x.d, p2.y.n, p2.y.d = \

144  [int(num) for num in next(file).split()]

145 

146 result = add(p1, p2)

147 

148 with open(’output.txt ’, ’w+ ’) as file:

149  output = ’(%d / %d, %d / %d ) ’ % \

150  (result.x.n, result.x.d, \

151  result.y.n, result.y.d)

152 

153  file.write(output)

For operations with rational fractions, a class RationalFraction is implemented in the program, which consists of two fields—the numerator and the denominator of the fraction.

An arbitrary rational point of the plane is characterized by its abscissa and ordinate. Each of these coordinates is a rational fraction; this is why the description of the class RationalPoint includes two fields that store the objects RationalFraction.

Thus, a rational point of the elliptical curve is represented in the program by a class containing the objects of other classes.

For example, the point *P* [1](3, −2) of the Cartesian plane can be written in the form ![ $$\Big (\dfrac {3}{1},-\dfrac {2}{1}\Big )=\mathtt {RationalPoint( RationalFraction( 3, 1) }$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq42.png), and be represented in the memory of computer as

p1  = {{3, 1}, {−2, 1}}.

The fields are referred to as follows:

*   p1.x.n—numerator of the abscissa of the point *P* [1];

*   p1.x.d—denominator of the abscissa of the point *P* [1];

*   p1.y.n—numerator of the ordinate of the point *P* [1];

*   p1.y.d—denominator of the ordinate of the point *P* [1].

The fraction’s sign will be the sign of its numerator, while in the intermediary computations the sign of the denominator will be preserved as positive.

We should separately discuss the issue of representing the point at infinity ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq43.png). In this implementation, it is introduced as an object

O = RationalPoint( RationalFraction( 1, 0) , RationalFraction( 1, 0) )

i.e. the denominators of its coordinates are equated to zero.

The main procedure that executes the addition of the points is called add( ) and it operates as follows. In its code, an algorithm presented on page 393 is directly reflected, and the arithmetic operations on rational fractions are executed separately for the numerator and for the denominator.

In particular, addition of two fractions is presented in the form:![ $$\displaystyle \begin{aligned} \dfrac{\mathtt{p1.x.n}}{\mathtt{p1.x.d}}+\dfrac{\mathtt{p2.x.n}}{\mathtt{p2.x.d}}=\dfrac{\mathtt{p1.x.n*p2.x.d}+\mathtt{p2.x.n*p1.x.d}}{\mathtt{p1.x.d*p2.x.d}}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ35.png)(12.35)Similarly, subtraction, multiplication and division are implemented in the program. Such arithmetic operations may result in a reducible fraction. For example, the summation ![ $$\dfrac {2}{3}+\dfrac {1}{3}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq44.png) is performed as follows:![ $$\displaystyle \begin{aligned} \dfrac{2}{3}+\dfrac{1}{3} = \dfrac{2\cdot 3 + 1\cdot 3}{3\cdot 3}=\dfrac{9}{9}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ36.png)(12.36)

In this connection, prior to returning the result, the function add( ) divides the numerator and the denominator of the fraction by their greatest common divisor, gcd. For this purpose, an auxiliary function fraction_reduce( ) is called.

Computing of the greatest common divisor of two integers is based on the widely known Euclid’s^([^(47)](#fn47)) algorithm [[32](#480021_1_En_12_Chapter.xhtml_CR32)].

At the final stage, the program outputs a sum of two rational points in the form

( c.x.n / c.x.d, c.y.n / c.y.d ) where c.x.n is the numerator of the abscissa of the result, c.x.d is the denominator of the abscissa of the result, etc.

Review Questions

1.  1.

    Define elliptic curve.

2.  2.

    How is the discriminant of the equation of an elliptic curve computed?

3.  3.

    Explain how one can, by the sign of the discriminant of the elliptic curve, establish the number of connected components of its graph.

4.  4.

    Enumerate the properties of the point at infinity ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq45.png).

5.  5.

    Explain how the sum of the points *A* ⊕ *B* on the elliptic curve is computed.

6.  6.

    How can one, knowing the coordinates of some point on the elliptic curve, find the coordinates of the opposite point?

7.  7.

    Formulate the necessary and sufficient condition of equality ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq46.png) of the sum of three points on the elliptic curve.

8.  8.

    Define the sum *n* of the points on the elliptic curve, where *n* is an integer.

9.  9.

    Enumerate the properties of the operation of addition of points on the elliptic curve.

Problems

1.  12.1.Which of the equations listed below specify the elliptic curves on the expanded Cartesian plane ![ $$\mathbb {R}^2\cup \{\mathcal {O}\}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq47.png)?

    1.  (1)

        *y* ² = *x* ² − *x* + 1;

    2.  (2)

        *y* ² = *x* ³ + *x* + 1;

    3.  (3)

        *y* ² = *x* + 1;

    4.  (4)

        *y* ² = *x* ³;

    5.  (5)

        *y* ² = *x* ³ + 3*x* + 2;

    6.  (6)

        *y* ² = *x* ³ − 3*x* + 2;

    7.  (7)

        *y* ² = *x* ³ − 15*x*∕27;

    8.  (8)

        *y* ² = *x* ⁴ + *x* ³.

    If the curve belongs to the class of elliptical ones, then compute its discriminant and construct a graph.

2.  12.2.

    Draw a graph of the curve *S* = {(*x*, *y*): *y* ² = *x* ³ − 12*x* + 16} and explain why it does not belong to the class of elliptic curves.

3.  12.3.Compute the discriminant for each of the following elliptic curves:

    1.  (1)

        *y* ² = *x* ³ − 2*x* + 3;

    2.  (2)

        *y* ² = *x* ³ − *x* − 1;

    3.  (3)

        *y* ² = *x* ³ + 4*x*;

    4.  (4)

        *y* ² = *x* ³ − 10*x* + 8.

    How many connected components does the graph of them contain?

4.  ∗12.4.Prove that the **duplication formula** for computing of the abscissa of the point 2*A* on the curve *y* ² = *x* ³ + *ax* + *b* can be presented in the following form:![ $$\displaystyle \begin{aligned} x_{2A} = \left( \dfrac{3x_A^2+a}{2y_A}\right)^{2}-2x_A = \dfrac{x_A^4-2ax_A^2-8bx_A+a^2}{4x_A^3+4ax_A+4b}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equ37.png)(12.37)
5.  12.5.

    Verify that the points (−2, 5), (−1, −5) and (103, 1045) belong to the elliptic curve *y* ² = *x* ³ − 7*x* + 19.

6.  12.6.Verify that on the curve *y* ² = *x* ³ + 15 the following equality![ $$\displaystyle \begin{aligned} 2(1,4) = (-119/64, -1499/512) \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equb.png)

    is valid.

7.  12.7.Compute the following sums of the points on the elliptic curves on the set ![ $$\mathbb {Q}^2$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq48.png):

    1.  (1)

        (−3, 3) ⊕ (1, 3) on the curve *y* ² = *x* ³ − 7*x* + 15;

    2.  (2)

        (1, 4) ⊕ (1, 4) on the curve *y* ² = *x* ³ + *x* + 14.

8.  12.8.Verify the validity of the equalities on the elliptic curve *y* ² = *x* ³ − 7*x* + 10:

    1.  (1)

        (5, 10) ⊕ (9, 26) = (2, 2);

    2.  (2)

        (5, 10) ⊕ (2, −2) = (9, −26);

    3.  (3)

        (5, 10) ⊕ (2, 2) = (1∕9, 82∕27);

    4.  (4)

        (5, −10) ⊕ (1, −2) = (−2, −4).

9.  12.9.Compute the sum of the points![ $$\displaystyle \begin{aligned} (-2,-4) \oplus (1,2) \oplus (2,2) \oplus (-3,2) \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equc.png)

    on the curve *y* ² = *x* ³ − 7*x* + 10.

10.  12.10.

    Perform duplication of the point (5, 12) on the curve *y* ² = *x* ³ + *x* + 14.

11.  12.11.Compute the sum of the points

    1.  (1)

        2(7, 19) on the curve *y* ² = *x* ³ + *x* + 11;

    2.  (2)

        3(1, 4) on the curve *y* ² = *x* ³ + *x* + 14.

12.  ∗12.12.Compute the sum of the points![ $$\displaystyle \begin{aligned} 2(2,4) \oplus 2(33,190) \oplus (1,2) \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equd.png)

    on the curve *y* ² = *x* ³ + 5*x* − 2.

13.  ∗12.13.Compute the sum of the points![ $$\displaystyle \begin{aligned} (6,16) \oplus (-1,-2) \oplus (-2)(9,-28) \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Eque.png)

    on the curve *y* ² = *x* ³ + 5*x* + 10.

14.  12.14.

    Write a function that checks whether the rational point *P*(*x*, *y*) belongs to the elliptic curve *y* ² = *x* ³ + *ax* + *b*.

Answers and Solutions

1.  12.1

    *Solution.*

    Elliptic curve, as is known, is defined by the relation![ $$\displaystyle \begin{aligned} y^2 = x^3 + ax + b \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equf.png)for some ![ $$a,b\in \mathbb {R}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq49.png) on the condition 4*a* ³ + 27*b* ² ≠ 0 (see page 383). Leaning upon this definition, we obtain

    1.  (1)

        *y* ² = *x* ² − *x* + 1 is not an elliptic curve, since the right side lacks the summand *x* ³;

    2.  (2)

        *y* ² = *x* ³ + *x* + 1 is an elliptic curve; the respective values of the parameters are *a* = 1, *b* = 1, the discriminant is Δ = −16(4*a* ³ + 27*b* ²) = −496;

    3.  (3)

        *y* ² = *x* + 1 is not an elliptic curve, since it lacks the cubic summand *x* ³;

    4.  (4)

        *y* ² = *x* ³ is not an elliptic curve, since *a* = 0, *b* = 0 and the equality 4*a* ³ + 27*b* ² = 0 is valid;

    5.  (5)

        *y* ² = *x* ³ + 3*x* + 2 satisfies the definition of elliptic curve with the parameters *a* = 3 and *b* = 2, the discriminant is Δ = −3456;

    6.  (6)

        *y* ² = *x* ³ − 3*x* + 2 is not an elliptic curve, since *a* = −3, *b* = 2 and 4*a* ³ + 27*b* ² = 0;

    7.  (7)

        *y* ² = *x* ³ − 5*x*∕27 satisfies the definition of elliptic curve, *a* = −5∕27 and *b* = 0, Δ = 8000∕19683;

    8.  (8)the equation *y* ² = *x* ⁴ + *x* ³ includes a summand of the fourth degree *x* ⁴, therefore, the respective curve does not belong to the class of elliptic curves (Fig. [12.5](#480021_1_En_12_Chapter.xhtml_Fig5)).![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig5_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig5_HTML.png)

        Fig. 12.5

        Elliptic curves to Problem [**12.1**](#480021_1_En_12_Chapter.xhtml_Par284) . The rectangular mesh on the panels (**a**)–(**c**) has a step equal to 2

1.  12.2

    *Solution.*

    The graph of the curve *S* is presented in Fig. [12.6](#480021_1_En_12_Chapter.xhtml_Fig6). The curve *S* is not elliptic, since the condition of its discriminant’s being other than zero is not valid: Δ = −16(4*a* ³ + 27*b* ²) = −16(4(−12)³ + 27 ⋅ 16²) = 0\. The geometric expression of this fact is the presence on the graph of a self-intersection point with the coordinates (−2, 0).![../images/480021_1_En_12_Chapter/480021_1_En_12_Fig6_HTML.png](images/480021_1_En_12_Chapter/480021_1_En_12_Fig6_HTML.png)

    Fig. 12.6

    The curve *S* to Problem [**12.2**](#480021_1_En_12_Chapter.xhtml_Par294) . The rectangular mesh has a step equal to 2\. The point (2, 0) is an intersection point for the curve *y* ² = *x* ³ − 12*x* + 16

1.  12.3

    *Solution.*

    Using the formula Δ = −16(4*a* ³ + 27*b* ²), we obtain

    1.  (1)

        Δ = −3376, the graph has one connected component;

    2.  (2)

        Δ = −368, one connected component;

    3.  (3)

        Δ = −4096, one connected component;

    4.  (4)

        Δ = 36, 352, the graph consists of two connected components.

1.  12.4

    *Solution.*

    Expanding the expression ![ $$\left ( \dfrac {3x_A^2+a}{2y_A} \right )^2-2x_A$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq50.png) and collecting similar summands, we arrive at the formula for *x* [2*A*]:![ $$\displaystyle \begin{aligned} x_{2A} &amp;{}= \left( \dfrac{9x_A^4+6a x_A^2+a^2}{4y_A^2}\right)^2-2x_A \\ &amp;{}= \dfrac{9x_A^4+6a x_A^2+a^2-8x_Ay_A^2}{4y_A^2} \\ &amp;{}= \dfrac{9x_A^4+6a x_A^2+a^2-8x_A(x_A^3+ax_A+b)}{4(x_A^3+ax_A+b)^2} \\ &amp;{}= \dfrac{x_A^4-2ax_A^2-8bx_A+a^2}{4x_A^3+4ax_A+4b}. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equg.png)

    In algebraic transformations, the equality ![ $$y_A^2=x_A^3+ax_A+b$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq51.png) was used, valid for the coordinates of all points of the elliptic curve.

    Thus, the algebraic variation of the duplication formula is proved.

1.  12.5

    *Solution.*

    Substitute the coordinates of each point into the equation of the curve *y* ² = *x* ³ − 7*x* + 19:![ $$\displaystyle \begin{aligned} 5^2 &amp;{} = (-2)^3 -7(-2) + 19, \text{ or }25=25;\\ (-5)^2 &amp;{} = (-1)^3 -7(-1) + 19, \text{ or }25=25;\\ 1045^2 &amp;{} = 103^3 -7(103) + 19, \text{ or }1\,092\,025=1\,092\,025\. \end{aligned} $$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equh.png)

    In all three cases we obtain true equalities, this is why the considered points belong to the elliptic curve *y* ² = *x* ³ − 7*x* + 19.

1.  12.6

    *Solution.*

    Use the duplication formula ([12.12](#480021_1_En_12_Chapter.xhtml_Equ12)). Substitute in it the numeric values from the problem statement *a* = 0, *b* = 15, *x* [*A*] = 1 and *y* [*A*] = 4\. Then we obtain![ $$\displaystyle \begin{aligned} \begin{cases} x_{2A} = \left(\dfrac{3\cdot 1^2+0}{2\cdot 4}\right)^2 - 2\cdot 1 = \left(\dfrac{3}{8}\right)^2-2=-\dfrac{119}{64},\\ y_{2A} = -4 + \dfrac{3}{8}\left(1 - \left(-\dfrac{119}{64}\right)\right)=-\dfrac{1499}{512}. \end{cases} \end{aligned}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_Equi.png)

    Therefore, the equality 2(1, 4) = (−119∕64, −1499∕512) is valid on the curve *y* ² = *x* ³ + 15.

1.  12.7*Answer:*

    1.  (1)

        (2, −3);

    2.  (2)

        (−7∕4, −21∕8).

1.  12.9

    *Answer:* (−2, −4).

1.  12.10

    *Answer:* (1∕36, 809∕216).

1.  12.11*Answer:*

    1.  (1)

        (422∕361, 25449∕6859);

    2.  (2)

        (793∕121, −23132∕1331).

1.  12.12

    *Answer:* (33, 190).

1.  12.13

    *Answer:* ![ $$\mathcal {O}$$ ](images/480021_1_En_12_Chapter/480021_1_En_12_Chapter_TeX_IEq52.png).

1.  12.14

    *Solution.*

    Let us assume that the rational point *P*(*x*, *y*) is represented in the computing system memory as the object of a class RationalPoint described in Listing 12.1 (lines 14–21 of the program code).

    Let us show the implementation of the function is_point( ) that returns the value True or False depending on the belonging of the point *P*(*x*, *y*) to the elliptic curve *y* ² = *x* ³ + *ax* + *b*.

    def is_point(p):    # Point at infinity    if p.x.d == 0 and p.y.d == 0:        return True    elif p.x.d == 0 or p.y.d == 0:        raise ValueError("Zero denomitator of a coordinate")    # Checking the condition y ∗ y = x ∗ x ∗ x + a ∗ x + b    temp1 = a.d ∗ b.d ∗ p.x.n ∗ p.x.n ∗ p.x.n + \            a.n ∗ b.d ∗ p.x.n ∗ p.x.d ∗ p.x.d + \            a.d ∗ b.n ∗ p.x.d ∗ p.x.d ∗ p.x.d    temp2 = a.d ∗ b.d ∗ p.x.d ∗ p.x.d ∗ p.x.d    temp3 = temp2 ∗ p.y.n ∗ p.y.n - temp1 ∗ p.y.d ∗ p.y.d    return temp3 == 0

Footnotes[1](#480021_1_En_12_Chapter.xhtml_Fn1_source)[2](#480021_1_En_12_Chapter.xhtml_Fn2_source)[3](#480021_1_En_12_Chapter.xhtml_Fn3_source)Index(0, 1)-matrix, *see* Matrix, binaryAbel–Ruffini theorem, *see* Theorem, Abel–RuffiniAbscissaAlgebraic complement, *see* CofactorAlgebraic form of a complex number, *see* Complex number, algebraic formAlgorithmof addition of points on the elliptic curvecomputing the determinantEuclid’sGram–Schmidt, *see* Gram–Schmidt processpropertiesdeterminatenessdirectednessdiscretenesselementary character of stepsmass characterRoy–Warshall, *see* Algorithm, WarshallStrassenWarshallmodifiedAlphabetGreekLatinAltitude of a triangleAngle between a line and a planeAngle between linesadjacentAngle between planesAnnihilating polynomial, *see* Polynomial, annihilatingAnomaly of eccentricityAnti-Hermitian matrix, *see* Matrix, anti-HermitianApplicateArgand diagramArgument of a complex numberprincipal valueArraytwo-dimensionalAssociativity of additionAssociativity of multiplicationAsymptotes to a hyperbolaAsymptotic complexityof Gaussian eliminationBackward passBasic minor, *see* Minor, basicBasic minor theorem, *see* Theorem, basic minorBasic operationsBasis expansion of a vectorBasis statesBasis stepBig *O* notationBilinear formpolarpositively definiteproperties of linearitysymmetricBisector of a triangleBitBlock matrixBordering minor method, *see* Method, bordering minorBranch of a hyperbolaCanonical equation of a lineCanonical form of a quadratic formCanonical form of equationCanonical form of the equation of curve of the second orderCanonical system of coordinates, *see* Coordinate system, canonicalCardinalityCauchy–Bunyakovsky inequality, *see* Inequality, Cauchy–BunyakovskyCauchy–Schwarz inequality, *see* Inequality, Cauchy–BunyakovskyCayley–Hamilton theorem, *see* Theorem, Cayley–HamiltonCentral curvesCharacteristic equationCharacteristic polynomial, *see* Polynomial, characteristicCircleclass *O*(*g*(*n*))Coefficients of a linear combinationCoefficients of a systemCoefficients of the straight line equationCofactorCollinearityCollinear vectorsColumn of a matrixColumnslinearly dependentlinearly independentCommutativity of additionCommutatorComplementary minor of the elementComplex numberalgebraic formexponential formimaginary partpurely imaginaryreal parttrigonometric formComponents of a vectorComposition of operatorsComputational basis statesCondition of belonging of lines to the same planeCondition of intersection of linesCondition of line’s belonging to the planeCondition of orthogonality of planesCondition of parallelism of a line and a planeCondition of parallelism of planesCondition of parallelism of two linesCondition of perpendicularity of a line and a planeConjugate of the complex numberConjunctionConstant termControlled NOTControlled phase elementCoordinates of a vectorCoordinate systemcanonicalCartesianpolarCoplanar vectorsCorner minor, *see* Minor, cornerC, programming languageCramer’s rule, *see* Method, CramerCross-diagonal, *see* Secondary diagonalCross product, *see* Vector productCryptographyCurves of the second orderdegeneratenon-degenerateCuspDegree of polynomialDeterminantof the first orderLaplace expansionof the *n*-th orderof the second orderof the third orderVandermondeDeterminant of a system of vectorsDeviation of a point from a planeDeviation of a point from lineDiagonalization of a matrixDiagonal matrix, *see* Matrix, square, diagonalDifference of matricesDifference of vectorsDigraph, *see* Graph, directedDirac matricesDirac notationDirecting vector, *see* Vector, directingDirection cosinesDirectrixof an ellipseof a hyperbolaof a parabolaDisjunctionDistance between the pointsDistance from a point to a planeDistributivity of multiplication with respect to additionDot product, *see* Scalar productDuplication formula, *see* Formula, of duplicationDuplication of a pointEccentricityof a hyperbolaEccentricity of an ellipseEchelon matrix, *see* Matrix, echelonEdgeEigenvalueEigenvectorElement *π*∕8Elementary transformationsElements of a matrixEllipseElliptic curveEndpointsEndpoints of a segmentEqual complex numbersEquality of matricesEqual vectorsEquation of a line that passes through the two pointsEquation of a plane that is orthogonal to the vectorEquation of a plane that passes through the three pointsEquation of a straight line through two given pointsEquation of curve of the second orderEuclidean spaceEuclid’s algorithm, *see* Algorithm, Euclid’sEuler’s formula, *see* Formula, Euler’s for complex numbersEuler’s identity for Pauli matricesEvolution of the quantum systemExpansion of the vector in the basisExponential form of a complex number, *see* Complex number, exponential formExponent of a matrixFermat last theorem, *see* Theorem, Fermat lastFocal distance of an ellipseFocal parameter of a parabolaFocusof an ellipseof a hyperbolaof a parabolaFormulaCardanode Moivre’sof duplicationEuler’s for complex numbersmatrix product inversionFortran, programming languageForward passFree unknownFunctionexponentialfractionally rationaltime-complexitytrigonometricFundamental system of solutionsFundamental theorem of algebra, *see* Theorem, fundamental of algebraGateGaussian elimination, *see* Method, GaussGeneral equation of a planecompleteincompleteGeneral equation of a straight line on a planeGram–Schmidt processGraphdirectedundirectedGraph diagramGraph theoryHadamard elementHadamard gateHermitian conjugate matrix, *see* Matrix, Hermitian conjugateHermitian matrix, *see* Matrix, HermitianHesse normal form, *see* Normal form of the equation of the lineHigh-performance computingHoare tripleHyperbolaequilateralIdentity permutation, *see* Permutation, identityIdentity transformationImaginary part of a complex number, *see* Complex number, imaginary partImaginary unitIncident vertex and edgeIncomplete gamma functionInductive stepInequalityCauchy–Bunyakovskytriangle, *see* Triangle inequalityInner product, *see* Scalar productIntercept form of the equation of a planeIntercept form of the equation of a straight lineInversionJacobi identityfor commutatorsfor vectorsJacobi method, *see* Method, JacobiJava, programming languageKnown termsKronecker–Capelli theorem, *see* Theorem, Kronecker–CapelliKronecker symbolLagrange’s identityLagrange’s method, *see* Method, Lagrange’sLaplace expansionLaw of inertiaLength of a vectorLinear combination of rowsLinear combination of vectorsLinearly dependent system of vectorsLinearly independent system of vectorsLinear termListLogarithm of a matrixLower triangular matrix, *see* Matrix, lower triangularMagnitude of a vectorMain diagonalMatrixadjacencyadjugateanti-Hermitianof bilinear formbinarybrief recordclassical adjoint, *see* Matrix, adjugatecofactorcomplexechelonfunctionalHermitianHermitian conjugateHilbertinverselower triangularnotationsof quadratic formreachabilityrealrectangularself-adjoint, *see* Matrix, Hermitiansquareantisymmetricdegenerate, *see* Matrix, square, singulardiagonalidentitynondegenerate, *see* Matrix, square, nonsingularnonsingularnull, *see* Matrix, square, zerosingularsymmetricunit, *see* Matrix, square, identityzerotransposedunitaryupper triangularMatrix algebraMatrix form of a systemMatrix of a systemaugmentedMatrix of a system of vectorsMatrix power theorem, *see* Theorem, matrix powerMatrix, skew-Hermitian, *see* Matrix, anti-HermitianMeasurement of stateMedian of a triangleMethodbordering minorCramerelementary transformationsof elimination of unknowns, *see* Method, GaussGaussGauss–Jordanof an inverse matrixJacobiLagrange’smathematical inductionMinkowski inequality, *see* Triangle inequalityMinorbasiccornerMixed product, *see* Scalar triple productModulus of a complex numberModulus of a vector*n*-dimensional spaceNormal, *see* Normal vectorNormal equation of a planeNormal form of the equation of the lineNormalized vectorNormalizing factorNormal vectorNorm of a vectorpropertiesNull vector, *see* Zero vectorNumberscomplexratioFibonacciNumber theoryNumPy, library*n*-vector, *see* VectorOpposite pointOpposite vectorOptical propertyof an ellipseof hyperbolaof a parabolaOrdinateOrthogonalityOrthonormalityParallelepipedParameter of a lineParameter of a parabola, *see* Focal parameter of a parabolaParameter of a segmentParametric equation of a lineParametric form of an ellipsePascal, programming languagePathtrivialPauli elementPauli matricesPencil of planesPermutationidentityPhase elementPivot elementPivot rowPlanecomplexPoint at infinityPolynomialannihilatingcharacteristicof a matrixPosition vectorPostconditionPreconditionPredicatePrinciple of mathematical induction, *see* Method, mathematical inductionProduct of a number and a matrixProduct of a number and a vectorProduct of complex numbersProduct of matricesProjection of a point on the lineProjection of a vector on the lineProjection on *ΓA*30*C*0*B* and *ΓA*30*C*1*B*Proof of the algorithm correctnessProperties of determinantsProperty of identity matrixProperty of zero matrixPythagorean theorem, *see* Theorem, PythagoreanPython, programming languageQuadratic formalternatingdegeneratenegatively definitenondegeneratepositively definiteQuadratic termQuantum computerQuantum-mechanical operatorQuantum systemQubitRankRank of a quadratic formReal part of a complex number, *see* Complex number, real partRight-hand side of equations, *see* Known termsRootof equation*n*-th of complex numberof unitRouché–Capelli theorem, *see* Theorem, Kronecker–CapelliRouteRow of a matrixRowslinearly dependentlinearly independentRoy–Warshall algorithm, *see* Algorithm, WarshallScalarScalar productpropertiesScalar triple productpropertiesSecondary diagonalSecular equationSecular motionSegmentSelf-adjoint matrix, *see* Matrix, HermitianSelf-intersectionSemiaxisellipsemajorhyperbolaimaginaryrealSequenceFibonacci, *see* Numbers, FibonacciSeriesSetof complex numbersof real numbersSignature of a quadratic formSimilarity transformationSimilar matricesSkew-Hermitian matrix, *see* Matrix, anti-HermitianSkew linesSlope-intercept form of the equation of a straight lineSlope-intercept form of the equation of a straight line passing through the given pointSlope of a straight lineSolution of the system of equationstrivialSpace*n*-dimensionalone-dimensionalthree-dimensionaltwo-dimensionalSpur, *see* TraceStrassen algorithm, *see* Algorithm, StrassenSum of complex numbersSum of matricesSum of vectorsSylvester’s criterionSystem of linear equationsconsistentdeterminedhomogeneousinconsistentnon-homogeneousrectangularsquareundeterminedTangentto an ellipseto a hyperbolato a parabolaTetrahedronTheoremAbel–Ruffinibasic minorCayley–HamiltonFermat lastfundamental of algebraKronecker–CapelliLaplacematrix powerPythagoreanRouché–Capelli, *see* Theorem, Kronecker–CapelliTime-complexity function, *see* Function, time-complexityTraceof the unit matrixTranspositionTriangle inequalityTriangle ruleTrigonometric form of a complex number, *see* Complex number, trigonometric formTrigonometric formulaeUnitary matrix, *see* Matrix, unitaryUnit vectorUpper triangular matrix, *see* Matrix, upper triangularVectordirectingVector equation of a planeVector productpropertiesVector triple productVertexof an ellipseof a hyperbolaof a parabolaViète formulaeWarshall algorithm, *see* Algorithm, WarshallZero equationZero vector

* * *

1.  Leopold Kronecker (1823–1891), German mathematician.[↩︎](#fnref1)

2.  Carl Gustav Jacob Jacobi (1804–1851), German mathematician.[↩︎](#fnref2)

3.  Volker Strassen (born 1936), German mathematician.[↩︎](#fnref3)

4.  al-Khwarizmi (Muḥammad ibn Mūsā al-Khwārizmı̄) (about 780–about 850), a distinguished mathematician, astronomer, geographer and philosopher. The term “algebra” derives from the name of his work containing the general techniques for solving problems reduced to several algebraic equations [[9](#480021_1_En_1_Chapter.xhtml_CR9)].[↩︎](#fnref4)

5.  Charles Antony Richard Hoare (born 1934), English scientist specializing in computer science.[↩︎](#fnref5)

6.  Stephen Warshall (1935–2006), American researcher in the field of computer sciences.[↩︎](#fnref6)

7.  Bernard Roy (born 1934), French mathematician.[↩︎](#fnref7)

8.  Eugène Charles Catalan (1814–1894), Belgian mathematician.[↩︎](#fnref8)

9.  Pierre-Simon, marquis de Laplace (1749–1827), French mathematician, physicist and astronomer.[↩︎](#fnref9)

10.  Under the name Fibonacci is known Middle Age mathematician Leonardo Pisano (about 1170—about 1250).[↩︎](#fnref10)

11.  Alexandre-Théophile Vandermonde (1735–1796), French mathematician and musician.[↩︎](#fnref11)

12.  David Hilbert (1862–1943), German mathematician.[↩︎](#fnref12)

13.  Gabriel Cramer (1704–1752) was a Genevan mathematician.[↩︎](#fnref13)

14.  Alfredo Capelli (1855–1910), Italian mathematician.[↩︎](#fnref14)

15.  Eugène Rouché (1832–1910), French mathematician.[↩︎](#fnref15)

16.  Johann Carl Friedrich Gauß (1777–1855), prominent German mathematician and astronomer.[↩︎](#fnref16)

17.  Wilhelm Jordan (1842–1899), German geodesist and mathematician.[↩︎](#fnref17)

18.  Jean-Robert Argand (1768–1822), French mathematician.[↩︎](#fnref18)

19.  Leonhard Euler (1707–1783), prominent Swiss mathematician.[↩︎](#fnref19)

20.  Abraham de Moivre (1667–1754), English mathematician of French origin.[↩︎](#fnref20)

21.  Hieronymus Cardanus (1501–1576), Italian mathematician and philosopher.[↩︎](#fnref21)

22.  Lodovico Ferrari (1522–1565), Italian mathematician.[↩︎](#fnref22)

23.  Niels Henrik Abel (1802–1829), Norwegian mathematician.[↩︎](#fnref23)

24.  Paolo Ruffini (1765–1822), Italian mathematician.[↩︎](#fnref24)

25.  Paul Adrien Maurice Dirac (1902–1984), English physicist.[↩︎](#fnref25)

26.  Wolfgang Ernst Pauli (1900–1958), Swiss and American physicist.[↩︎](#fnref26)

27.  Jacques Salomon Hadamard (1865–1963), French mathematician.[↩︎](#fnref27)

28.  Joseph-Louis Lagrange (1736–1813), French mathematician, mechanic and astronomer.[↩︎](#fnref28)

29.  François Viète, seigneur de la Bigotière (1540–1603), French mathematician.[↩︎](#fnref29)

30.  Isaac Newton (1643–1727), English mathematician, physicist, mechanic and astronomer.[↩︎](#fnref30)

31.  Another designation of vector is also used, when an arrow is placed above its symbol. For example, using this method, the vectors ***a*** and ***b*** will be designated as ![ $$\overrightarrow {a}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq2.png) and ![ $$\overrightarrow {b}$$ ](images/480021_1_En_5_Chapter/480021_1_En_5_Chapter_TeX_IEq3.png).[↩︎](#fnref31)

32.  Hermann Minkowski (1864–1909), German mathematician.[↩︎](#fnref32)

33.  Jørgen Pedersen Gram (1850–1916), Danish mathematician.[↩︎](#fnref33)

34.  Erhardt Schmidt (1876–1959), German mathematician.[↩︎](#fnref34)

35.  Arthur Cayley (1821–1895), English mathematician.[↩︎](#fnref35)

36.  William Rowan Hamilton (1805–1865), Irish mathematician and physicist.[↩︎](#fnref36)

37.  Augustin-Louis Cauchy (1789–1857), French mathematician and mechanician.[↩︎](#fnref37)

38.  Viktor Yakovlevich Bunyakovsky (1804–1889), Russian mathematician and mathematics historian.[↩︎](#fnref38)

39.  Karl Hermann Amandus Schwarz (1843–1921), German mathematician.[↩︎](#fnref39)

40.  Pythagoras of Samos, Πυθαγόρας ὁ Σάμιος (about 570 B.C.—about 495 B.C.), Ancient Greek philosopher and mathematician.[↩︎](#fnref40)

41.  René Descartes (1596–1650), French philosopher, mathematician, physicist and physiologist.[↩︎](#fnref41)

42.  Ludwig Otto Hesse (1811–1874), German mathematician.[↩︎](#fnref42)

43.  James Joseph Sylvester (1814–1897), English mathematician.[↩︎](#fnref43)

44.  Johannes Kepler (1571–1630), German mathematician and astronomer.[↩︎](#fnref44)

45.  An example of self-intersection see on Fig. [12.6](#480021_1_En_12_Chapter.xhtml_Fig6) at page 403. An example of a cusp is shown on Fig. [12.1](#480021_1_En_12_Chapter.xhtml_Fig1)e at page 385.[↩︎](#fnref45)

46.  Pierre de Fermat (1601–1665), French mathematician and lawyer.[↩︎](#fnref46)

47.  Euclid (Εὐκλείδης) (about 325 BC–before 265 BC), Ancient Greek mathematician.[↩︎](#fnref47)